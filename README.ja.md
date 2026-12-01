# CI Sentinel

[Tiếng Việt](README.md) | [日本語](README.ja.md)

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

CircleCI には PR 専用のトリガーがなく、差分スキャンもありません。`security` ジョブは既存の脆弱性を**すべて**報告します。未対応の古い脆弱性があると全ブランチが失敗するため、下記の `osv-scanner.toml` で除外してください。

## 設定

| 項目 | GitHub Actions | CircleCI |
| --- | --- | --- |
| ライセンス許可リスト（SPDX、カンマ区切り） | `env.ALLOWED_LICENSES` | パラメータ `allowed_licenses` |
| osv-scanner のバージョン | `env.OSV_SCANNER_VERSION` **および** `security` ジョブの `uses:` 内 `@v2.7.1` | パラメータ `osv_scanner_version` |

既定の許可リストは `MIT,Apache-2.0` のみです。BSD や ISC などを使う依存ライブラリは違反として報告されるため、ポリシーが許す範囲で追加してください。

GitHub Actions の `uses:` には変数を使えないため、バージョンを上げる際は 2 か所を修正する必要があります。

## 例外設定（任意）: `osv-scanner.toml`

必須ではありません。必要な場合はリポジトリのルートに `osv-scanner.toml` を置くと、osv-scanner が自動で読み込みます。CI ファイルの修正は不要です。

```toml
# 特定の脆弱性を、期限と理由付きで無視する
[[IgnoredVulns]]
id = "GHSA-xxxx-xxxx-xxxx"
ignoreUntil = 2027-03-01
reason = "到達不能。上流の修正待ち"

# deps.dev でライセンスを取得できない場合は手動で上書きする
[[PackageOverrides]]
name = "some-lib"
ecosystem = "npm"
license.override = ["MIT"]
reason = "手動で確認済み"

# 社内パッケージのライセンス検査をスキップする
[[PackageOverrides]]
name = "@your-org/internal-lib"
ecosystem = "npm"
license.ignore = true
reason = "社内製"
```

## 注意事項

- **ライセンス違反時の終了コードは未検証です。** OSV-Scanner のドキュメントには、ライセンス違反時の終了コードが明記されていません。`license` ジョブに頼る前に、許可リスト外のライセンスを含む状態でローカル実行し、`echo $?` を確認してください。`0` の場合、違反してもジョブは失敗しません。
- ライセンス情報は deps.dev から取得するため、実行時にネットワークアクセスが必要です。
- GitHub Actions は PR 時のみスキャンします。既存の依存ライブラリに対して新しく公開された脆弱性は、次の PR まで検出されません。
- GitHub / CircleCI での実機検証は未実施です。広く導入する前に、小さなリポジトリで試してください。

## 参考

- [OSV-Scanner](https://github.com/google/osv-scanner)
- [GitHub Action ドキュメント](https://google.github.io/osv-scanner/github-action/)
- [License scanning ドキュメント](https://google.github.io/osv-scanner/usage/license-scanning/)
