# CI Sentinel

[Tiếng Việt](README.md) | [日本語](README.ja.md)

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

CircleCI không có trigger riêng cho PR và không quét diff: job `security` báo **mọi** lỗ hổng hiện có. Lỗ hổng cũ chưa xử lý sẽ làm mọi branch fail, hãy dùng `osv-scanner.toml` (bên dưới) để ignore.

## Cấu hình

| Mục | GitHub Actions | CircleCI |
| --- | --- | --- |
| Allowlist license (SPDX, cách nhau bằng dấu phẩy) | `env.ALLOWED_LICENSES` | parameter `allowed_licenses` |
| Version osv-scanner | `env.OSV_SCANNER_VERSION` **và** `@v2.7.1` trong `uses:` của job `security` | parameter `osv_scanner_version` |

Mặc định allowlist chỉ có `MIT,Apache-2.0`. Dependency dùng BSD, ISC... sẽ bị báo vi phạm, hãy bổ sung nếu policy cho phép.

Trên GitHub Actions, `uses:` không nhận biến, nên khi nâng version phải sửa cả hai chỗ.

## Ngoại lệ (tuỳ chọn): `osv-scanner.toml`

Không bắt buộc. Nếu cần, đặt file `osv-scanner.toml` ở root repo, osv-scanner tự đọc. Không cần sửa file CI.

```toml
# Bỏ qua một lỗ hổng, có hạn và lý do
[[IgnoredVulns]]
id = "GHSA-xxxx-xxxx-xxxx"
ignoreUntil = 2027-03-01
reason = "Không reachable; chờ bản vá upstream"

# License không tra được từ deps.dev: ghi đè thủ công
[[PackageOverrides]]
name = "some-lib"
ecosystem = "npm"
license.override = ["MIT"]
reason = "Đã kiểm tra thủ công"

# Bỏ qua license của package nội bộ
[[PackageOverrides]]
name = "@your-org/internal-lib"
ecosystem = "npm"
license.ignore = true
reason = "Internal"
```

## Lưu ý

- **Exit code của license chưa được kiểm chứng.** Tài liệu OSV-Scanner không nêu rõ exit code khi vi phạm license. Trước khi dựa vào job `license`, chạy thử local với một license ngoài allowlist rồi kiểm tra `echo $?`. Nếu là `0`, job sẽ không fail khi vi phạm.
- Dữ liệu license lấy từ deps.dev, nên cần truy cập mạng khi chạy.
- GitHub Actions chỉ quét khi có PR. Lỗ hổng mới công bố cho dependency đã có sẵn sẽ chỉ bị phát hiện ở PR kế tiếp.
- Chưa có thử nghiệm chạy thật trên GitHub/CircleCI. Hãy thử trên một repo nhỏ trước khi áp dụng rộng.

## Tham khảo

- [OSV-Scanner](https://github.com/google/osv-scanner)
- [Tài liệu GitHub Action](https://google.github.io/osv-scanner/github-action/)
- [Tài liệu License scanning](https://google.github.io/osv-scanner/usage/license-scanning/)
