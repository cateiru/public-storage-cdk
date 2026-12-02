# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 概要

AWS CDK (TypeScript) で管理する、単一スタック構成のパブリック公開用ファイルストレージ基盤（`storage.cateiru.dev`）。S3 + CloudFront (OAC) + ACM + GitHub Actions 用 OIDC ロールを1つの CDK スタックで作成する。

パッケージマネージャは pnpm、Node.js バージョンは `.node-version` (`nodenv` 管理) に従う。

## コマンド

- `pnpm install` : 依存関係インストール
- `pnpm run build` : `tsc` による型チェック（`noEmit: true` のためファイル出力はしない）
- `pnpm run watch` : 型チェックのウォッチ
- `pnpm test` : Vitest でユニットテストを実行（`{bin,lib}/**/*.test.ts`）
- `pnpm run test:watch` : Vitest ウォッチモード
- `pnpm test -- -t "<テスト名>"` : 特定のテストのみ実行
- `pnpm exec cdk synth` : CloudFormation テンプレート生成
- `pnpm exec cdk diff` : デプロイ済みスタックとの差分表示
- `pnpm exec cdk deploy` : スタックをデプロイ（実際の AWS リソースに影響するため、ユーザーの明示的な指示がない限り実行しない）

CI (`.github/workflows/ci.yml`) は `pnpm install --frozen-lockfile` → `pnpm run build` → `pnpm test` → `pnpm exec cdk synth` の順に実行する。変更後はローカルでも同じ順序で確認する。

## アーキテクチャ

すべてのインフラ定義は `lib/public-storage-cdk-stack.ts` の `PublicStorageCdkStack` 1クラスに集約されている。`bin/public-storage-cdk.ts` がこのスタックを **`us-east-1` 固定**でインスタンス化する（CloudFront にアタッチする ACM 証明書が `us-east-1` 必須のため）。

スタック内のリソースと依存関係:

1. **S3 バケット** (`cateiru-public-storage`)
   - `BlockPublicAccess.BLOCK_ALL` で直接公開はブロックし、CloudFront (Origin Access Control) 経由のみ読み取りを許可。
   - `removalPolicy: RETAIN`（実データ保持のため誤削除防止）。
   - ライフサイクルルール（どれも180日 (`AUTO_EXPIRE_AFTER_DAYS`) で自動削除）:
     - プレフィックス条件 (`AUTO_EXPIRE_PREFIXES`): 他リポジトリのCIがコミットごとに `<プレフィックス><コミットSHA>/...` へ置くVRTレポート・Storybookの置き場。配下はタグに関係なくすべて削除対象。S3のプレフィックス条件は単純な前方一致のため、`canshi/vrt/` が `canshi/vrt-admin/` にまでマッチしないよう末尾に `/` を付けている。
     - タグ条件 (`ExpireTaggedObjects`): `auto-expire=true` タグが付いたオブジェクト。S3のライフサイクルルールは「特定のタグが無いオブジェクト」を条件にできないため、`index.html`など残したいオブジェクトには何もタグを付けない（＝タグが無いオブジェクトは自動では削除されない）。プレフィックス条件へ移行する前にタグ運用でアップロードされたオブジェクトのため当面残している。
     - タグ付けは `PutObjectTagging` のリクエスト料金とタグの保管料金がかかる（2026年11月はS3費用の約45%がこれだった）。新しくまとまった置き場を自動削除したい場合は、タグ運用ではなく `AUTO_EXPIRE_PREFIXES` にプレフィックスを追加する。
2. **ACM 証明書** (`storage.cateiru.dev` 用、DNS 検証)
   - Hosted Zone はこのスタックで管理しない。DNS はスタック利用者側で別途管理する前提のため、検証用 CNAME はデプロイ時に手動で追加する運用（詳細は README のデプロイ手順を参照）。
3. **CloudFront Distribution**
   - S3 バケットをオリジンとし、`storage.cateiru.dev` を代替ドメイン名として設定。認証なし（誰でもアクセス可能）。
   - キャッシュポリシーは `CACHING_OPTIMIZED` のため、S3 更新後は CloudFront のキャッシュ無効化が必要。
4. **GitHub Actions 用 OIDC**
   - `token.actions.githubusercontent.com` の OIDC プロバイダーと IAM ロール (`github-actions-public-storage`) を作成。
   - 信頼ポリシーは `repo:cateiru/*`（StringLike）で、`github.com/cateiru` 配下の全リポジトリ・全ブランチ・全 environment から AssumeRole 可能。
   - 権限は S3 バケットへの読み書きと、対象 CloudFront Distribution への `cloudfront:CreateInvalidation` のみ（最小権限）。
   - **注意**: 同一 AWS アカウントに OIDC プロバイダーが既に存在する場合、`new iam.OpenIdConnectProvider` は `EntityAlreadyExists` で失敗する。その場合は既存プロバイダーの ARN を使った `fromOpenIdConnectProviderArn` に置き換える（README に手順あり）。

`DOMAIN_NAME` と `GITHUB_OWNER` はスタック先頭の定数で定義されており、対象ドメインやリポジトリオーナーを変える場合はここを変更する。

## 公開コンテンツと自動デプロイ

`public/` ディレクトリの中身がS3バケット (`cateiru-public-storage`) にそのまま同期され、`storage.cateiru.dev` として公開される。ファイルを追加・変更する場合はこのディレクトリを編集する。

`.github/workflows/deploy.yml` が `main` へのpush毎に実行され、GitHub Actions用 OIDC ロールを使って `aws s3 sync ./public s3://cateiru-public-storage/` → `aws cloudfront create-invalidation` を行う。ロールARNとCloudFront Distribution IDは単一アカウント・単一環境向けの個人インフラであるため、このワークフローファイルに直接ハードコードしている。再デプロイ等でDistribution IDが変わった場合はこのファイルの値も更新が必要。

**注意（`--delete` を付けない理由）**: `cateiru-public-storage` バケットは、このリポジトリの `public/` 以外に、他リポジトリ（`canshi`, `yomikiri-manga-database` など）のCIが同じ `github-actions-public-storage` ロール（`repo:cateiru/*` に対して発行）を使って直接書き込む共有バケットでもある。そのため `aws s3 sync` に `--delete` を付けると、このリポジトリと無関係な他リポジトリのオブジェクトまで、このリポジトリへのpush毎に全削除されてしまう（実際に一度事故が起きている）。`public/` からファイルを削除してもS3側には残り続けるため、意図的に消したい場合は手動で `aws s3 rm` するか、`auto-expire=true` タグを付ける・`AUTO_EXPIRE_PREFIXES` のプレフィックス配下に置くなどしてライフサイクルルールに任せる。

**注意（セッションタグ）**: `aws-actions/configure-aws-credentials@v4` はデフォルトでリポジトリ名等のセッションタグを付与して `AssumeRoleWithWebIdentity` を呼ぶが、CDKの `WebIdentityPrincipal` が生成する信頼ポリシーのActionは `sts:AssumeRoleWithWebIdentity` のみで `sts:TagSession` を許可していないため、そのままだと `Not authorized to perform sts:AssumeRoleWithWebIdentity` で失敗する（ログに `role session tags are being used.` と出るのが目印）。信頼ポリシーを変更してIAMを再デプロイする代わりに、ワークフロー側で `role-skip-session-tagging: true` を指定してセッションタグ付けを無効化して回避している。

**注意（immutable subject claims）**: このリポジトリはGitHub側の `use_immutable_subject: true`（`gh api repos/<owner>/<repo>/actions/oidc/customization/sub` で確認可能）が有効なため、OIDCトークンの `sub` が `repo:cateiru/*` ではなく `repo:cateiru@<owner_id>/<repo>@<repo_id>:...` の形式になる。そのため `lib/public-storage-cdk-stack.ts` の信頼ポリシー条件は `repo:cateiru/*` と `repo:cateiru@${GITHUB_OWNER_ID}/*`（`GITHUB_OWNER_ID` はGitHubアカウントの数値ID）の両方をStringLikeの配列で許可している。この不一致も同じ `Not authorized to perform sts:AssumeRoleWithWebIdentity` エラーとして現れるため切り分けに注意（実際のclaimを確認するにはワークフローに一時的なデバッグステップを追加してOIDCトークンをデコードするとよい）。

## テスト方針

`lib/public-storage-cdk-stack.test.ts` は `Template.fromStack()` で synth した CloudFormation テンプレートに対して `aws-cdk-lib/assertions` の `Template` API でリソースプロパティを検証するスタイル。新しいリソースやプロパティを追加した場合は、同様のパターンでテストを追加する。

`vitest.setup.ts` で CDK synth 時に作られる一時ディレクトリのクリーンアップ（`CloudAssembly.cleanupTemporaryDirectories()`）を行っている。
