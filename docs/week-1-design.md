# Thiết kế tuần 1

## Kiến trúc dự kiến

```mermaid
flowchart LR
    A["Viết mẫu CloudFormation"] --> B["Kiểm tra bằng pre-commit"]
    B --> C["Đưa mã lên GitHub"]
    C --> D["GitHub Actions chạy cfn-lint, cfn-guard và Checkov"]
    D -->|Mẫu đạt kiểm tra| E["Sinh viên triển khai từ CloudShell"]
    E --> F["CloudFormation tạo bucket S3 trên Learner Lab"]
```

## Danh sách quy tắc cfn-guard dự kiến

1. Bật cả bốn thiết lập S3 Block Public Access.
2. Đặt Object Ownership là `BucketOwnerEnforced`.
3. Bỏ thuộc tính `AccessControl` hoặc đặt giá trị `Private`.
4. Khai báo mã hóa mặc định bằng SSE-S3 (`AES256`).
5. Bật versioning cho bucket.
6. Dùng bucket policy để từ chối truy cập qua HTTP cho bucket và đối tượng.
7. Có thẻ `Project` với giá trị khác rỗng.
8. Có thẻ `Owner` với giá trị khác rỗng.
9. Có lifecycle rule đang bật để hủy multipart upload chưa hoàn tất.
10. Có lifecycle rule đang bật để hết hạn các phiên bản đối tượng cũ.

## Kết quả kiểm tra ban đầu

| Mẫu | Kết quả thực tế với cfn-lint 1.62.0 |
| --- | --- |
| `templates/s3-baseline.yaml` | Kiểm tra đạt. |
| `fixtures/invalid/s3-invalid-property.yaml` | Báo lỗi `E3002` tại dòng 26 vì thuộc tính `VersioningConfig` không hợp lệ. |
