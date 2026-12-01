<h1 align="center">CI Sentinel</h1>

<p align="center">
  <a href="README.md">Tiếng Việt</a> | <a href="README.ja.md">日本語</a>
</p>

Template CI một-file để kiểm tra **bảo mật** (lỗ hổng) và **license** của các thư viện đang dùng, dựa trên [OSV-Scanner](https://github.com/google/osv-scanner). Chỉ cần copy một file vào repo là chạy.

| Nền tảng | File cần copy | Đặt vào |
| --- | --- | --- |
| GitHub Actions | `.github/workflows/ci-sentinel.yml` | `.github/workflows/ci-sentinel.yml` |
| CircleCI | `.circleci/config.yml` | `.circleci/config.yml` |

## Hai job

| Job | Việc làm | Khi nào fail |
| --- | --- | --- |
| `security` | Quét lỗ hổng đã biết trong dependency qua cơ sở dữ liệu OSV | Có lỗ hổng |
| `license` | Kiểm tra license của dependency theo allowlist SPDX | Có license ngoài allowlist |

Job `license` không tạo report hay artifact. Có lỗi thì báo và dừng ngay.

## Cách dùng

### GitHub Actions

1. Copy `.github/workflows/ci-sentinel.yml` vào repo.
2. Sửa `ALLOWED_LICENSES` trong phần `env` cho đúng policy.
3. Commit và mở PR. Workflow chạy theo `pull_request`, trên mọi branch.

Job `security` dùng reusable workflow chính thức `google/osv-scanner-action`, chỉ báo lỗ hổng **mới do PR đưa vào** (quét diff). Mặc định `upload-sarif: false` để chạy được cả repo private không có GitHub Advanced Security. Nếu có Code scanning, đổi thành `true` để kết quả hiện ở Security > Code scanning.

### CircleCI

1. Copy `.circleci/config.yml` vào repo.
2. Sửa parameter `allowed_licenses` cho đúng policy.
3. Push. Workflow `ci-sentinel` chạy trên mọi branch.

CircleCI không có trigger riêng cho PR và không quét diff: job `security` báo **mọi** lỗ hổng hiện có. Lỗ hổng cũ chưa xử lý sẽ làm mọi branch fail, hãy thêm `osv-scanner.toml` ở root repo để ignore (osv-scanner tự đọc).

## Cấu hình

| Mục | GitHub Actions | CircleCI |
| --- | --- | --- |
| Allowlist license (SPDX, cách nhau bằng dấu phẩy) | `env.ALLOWED_LICENSES` | parameter `allowed_licenses` |
| Version osv-scanner | `env.OSV_SCANNER_VERSION` **và** `@v2.7.1` trong `uses:` của job `security` | parameter `osv_scanner_version` |

Mặc định allowlist chỉ có `MIT,Apache-2.0`. Dependency dùng BSD, ISC... sẽ bị báo vi phạm, hãy bổ sung nếu policy cho phép.

Trên GitHub Actions, `uses:` không nhận biến, nên khi nâng version phải sửa cả hai chỗ.

## Tham khảo

- [OSV-Scanner](https://github.com/google/osv-scanner)
- [Tài liệu GitHub Action](https://google.github.io/osv-scanner/github-action/)
- [Tài liệu License scanning](https://google.github.io/osv-scanner/usage/license-scanning/)
