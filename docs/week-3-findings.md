# Tuần 3 — Bảng tổng hợp lỗi phát hiện

## Phạm vi kiểm thử

Em chạy `cfn-lint` 1.62.0, `cfn-guard` 3.4.0 và Checkov 3.4.15 trên AWS CloudShell. Bộ kiểm thử gồm 1 mẫu chuẩn, 2 mẫu đạt theo từng nhóm quy tắc, 1 mẫu sai thuộc tính CloudFormation và 13 mẫu cố ý vi phạm chính sách. Tổng cộng có 17 mẫu và 51 lượt kiểm tra.

Guard chạy toàn bộ 10 quy tắc trong `rules/`. Checkov chạy các kiểm tra CloudFormation áp dụng được. Trong GitHub Actions và pre-commit, Checkov dùng riêng `CKV_AWS_53` để tái lập ca kiểm thử chặn ACL công khai ở tuần 2.

## Kết quả theo từng mẫu

Trong cột Guard, các mục được liệt kê là quy tắc FAIL. Ba quy tắc lặp lại được viết tắt để bảng dễ đọc:

- **L1** — `s3_abort_incomplete_uploads_enabled`
- **L2** — `s3_expire_noncurrent_versions_enabled`
- **H** — `s3_demo_bucket_deny_insecure_transport`

| Mẫu | cfn-lint | cfn-guard | Checkov |
| --- | --- | --- | --- |
| `s3-week2-compliant.yaml` | PASS | PASS 10/10 | `CKV_AWS_18` |
| `s3-acl-private.yaml` | `W3045` | L1, L2, H | `CKV_AWS_18` |
| `s3-lifecycle-baseline.yaml` | PASS | H | `CKV_AWS_18` |
| `s3-invalid-property.yaml` | `E3002` | L1, L2, H, `s3_versioning_enabled` | `CKV_AWS_18`, `CKV_AWS_21` |
| `s3-acl-violation.yaml` | `E3045`, `W3045` | L1, L2, H, `s3_acl_private_or_omitted` | `CKV_AWS_18` |
| `s3-encryption-violation.yaml` | PASS | L1, L2, H, `s3_default_encryption_uses_sse_s3` | `CKV_AWS_18` |
| `s3-https-missing-object-arn.yaml` | PASS | H | `CKV_AWS_18` |
| `s3-https-wrong-condition.yaml` | PASS | H | `CKV_AWS_18` |
| `s3-lifecycle-abort-disabled.yaml` | PASS | L1, H | `CKV_AWS_18` |
| `s3-lifecycle-expiration-disabled.yaml` | PASS | L2, H | `CKV_AWS_18` |
| `s3-ownership-violation.yaml` | PASS | L1, L2, H, `s3_bucket_owner_enforced` | `CKV_AWS_18` |
| `s3-owner-tag-empty.yaml` | `W2001` | L1, L2, H, `s3_owner_tag_nonempty` | `CKV_AWS_18` |
| `s3-owner-tag-missing.yaml` | `W2001` | L1, L2, H, `s3_owner_tag_nonempty` | `CKV_AWS_18` |
| `s3-project-tag-empty.yaml` | PASS | L1, L2, H, `s3_project_tag_nonempty` | `CKV_AWS_18` |
| `s3-project-tag-missing.yaml` | PASS | L1, L2, H, `s3_project_tag_nonempty` | `CKV_AWS_18` |
| `s3-public-access-violation.yaml` | PASS | L1, L2, H, `s3_public_access_block_enabled` | `CKV_AWS_18`, `CKV_AWS_53` |
| `s3-versioning-suspended.yaml` | PASS | L1, L2, H, `s3_versioning_enabled` | `CKV_AWS_18`, `CKV_AWS_21` |

## Nhận xét

- **cfn-lint** phát hiện thuộc tính sai `VersioningConfig` với mã `E3002` tại dòng 26, cột 7. Các mã `W3045` và `W2001` là cảnh báo. `E3045` là lỗi liên quan đến cấu hình ACL và S3 Object Ownership.
- **cfn-guard** phát hiện đúng quy tắc mục tiêu trên cả 13 mẫu cố ý vi phạm. Một số mẫu được xây dựng từ mẫu tuần 1 hoặc phiên bản trung gian, nên khi chạy toàn bộ bộ quy tắc, chúng còn báo thêm các vi phạm về Lifecycle hoặc HTTPS.
- **Checkov** phát hiện `CKV_AWS_18` trên cả 17 mẫu vì các mẫu chưa bật S3 Server Access Logging. Mẫu chuẩn vẫn đạt đủ 10 quy tắc Guard vì bộ quy tắc tùy chỉnh hiện chưa kiểm tra cấu hình này. Checkov cũng phát hiện `CKV_AWS_53` ở mẫu tắt `BlockPublicAcls` và `CKV_AWS_21` ở hai mẫu có cấu hình versioning bị lỗi hoặc bị tạm ngưng.

[Minh chứng Checkov phát hiện CKV_AWS_18](../evidence/week-3/02-checkov-detected-CKV_AWS_18.png) · [Minh chứng kiểm thử trên GitHub Actions](../evidence/week-3/03-github-actions-validation.png) · [Minh chứng pre-commit chặn mẫu lỗi](../evidence/week-3/08-pre-commit-blocks-invalid-templates.png)