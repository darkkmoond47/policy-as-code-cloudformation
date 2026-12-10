# Policy-as-Code cho AWS CloudFormation

## Mục tiêu

Phát hiện lỗi cấu hình trong mẫu AWS CloudFormation trước khi triển khai.
Đề tài dùng Amazon S3 làm ca kiểm thử chính trên AWS Learner Lab.

## Luồng dự kiến

1. Viết mẫu CloudFormation và lưu mã trên GitHub.
2. Dùng cfn-lint để kiểm tra cấu trúc mẫu, cfn-guard để kiểm tra
   các quy tắc tự viết và Checkov để kiểm tra bảo mật.
3. Tích hợp kiểm tra vào pre-commit và GitHub Actions.
4. Triển khai mẫu đạt kiểm tra từ AWS CloudShell, rồi xác minh cấu hình S3.

## Tiến độ tuần 1

- Đã tạo repo GitHub.
- Đã xác minh tài khoản AWS Learner Lab qua CloudShell ở vùng `us-east-1`.
