<h1 align="center">CI Sentinel</h1>

<p align="center">
  <a href="README.md">Tiếng Việt</a> | <a href="README.ja.md">日本語</a>
</p>

[OSV-Scanner](https://github.com/google/osv-scanner) を使い、利用中のライブラリの**セキュリティ**（脆弱性）と**ライセンス**を検査する、1 ファイル完結の CI テンプレートです。ファイルを 1 つコピーするだけで動作します。

| プラットフォーム | コピーするファイル | 配置先 |
| --- | --- | --- |
| GitHub Actions | `.github/workflows/ci-sentinel.yml` | `.github/workflows/ci-sentinel.yml` |
| CircleCI | `.circleci/config.yml` | `.circleci/config.yml` |

## 2 つのジョブ

| ジョブ | 内容 | 失敗する条件 |
| --- | --- | --- |
| `security` | OSV データベースを使い、依存ライブラリの既知の脆弱性を検査 | 脆弱性が見つかった場合 |
| `license` | 依存ライブラリのライセンスを SPDX 許可リストと照合 | 許可リスト外のライセンスがある場合 |

`license` ジョブはレポートやアーティファクトを作成しません。エラーがあれば通知し、その場で停止します。

## 使い方

### GitHub Actions

1. `.github/workflows/ci-sentinel.yml` をリポジトリにコピーします。
2. `env` の `ALLOWED_LICENSES` を自社ポリシーに合わせて編集します。
3. コミットして PR を作成します。ワークフローは `pull_request` で、すべてのブランチを対象に実行されます。

`security` ジョブは公式の再利用可能ワークフロー `google/osv-scanner-action` を使い、**PR で新たに追加された脆弱性のみ**を報告します（差分スキャン）。既定では `upload-sarif: false` なので、GitHub Advanced Security のない private リポジトリでも動作します。Code scanning が使える場合は `true` に変更すると、結果が Security > Code scanning に表示されます。

### CircleCI

1. `.circleci/config.yml` をリポジトリにコピーします。
2. パラメータ `allowed_licenses` を自社ポリシーに合わせて編集します。
3. push します。ワークフロー `ci-sentinel` がすべてのブランチで実行されます。

CircleCI には PR 専用のトリガーがなく、差分スキャンもありません。`security` ジョブは既存の脆弱性を**すべて**報告します。未対応の古い脆弱性があると全ブランチが失敗するため、リポジトリのルートに `osv-scanner.toml` を置いて除外してください（osv-scanner が自動で読み込みます）。

## 設定

| 項目 | GitHub Actions | CircleCI |
| --- | --- | --- |
| ライセンス許可リスト（SPDX、カンマ区切り） | `env.ALLOWED_LICENSES` | パラメータ `allowed_licenses` |
| osv-scanner のバージョン | `env.OSV_SCANNER_VERSION` **および** `security` ジョブの `uses:` 内 `@v2.7.1` | パラメータ `osv_scanner_version` |

既定の許可リストは `MIT,Apache-2.0` のみです。BSD や ISC などを使う依存ライブラリは違反として報告されるため、ポリシーが許す範囲で追加してください。

GitHub Actions の `uses:` には変数を使えないため、バージョンを上げる際は 2 か所を修正する必要があります。

## 参考

- [OSV-Scanner](https://github.com/google/osv-scanner)
- [GitHub Action ドキュメント](https://google.github.io/osv-scanner/github-action/)
- [License scanning ドキュメント](https://google.github.io/osv-scanner/usage/license-scanning/)
