# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS ECS Fargate qua AWS CLI |
| Tên lab và Region | `day16-tuyen-2a202603648` · `ap-southeast-2` · AWS account cá nhân |
| Release, provider và model | `v1` · `gemini` · `gemini-3.5-flash-lite` |
| Image digest | `sha256:08d77faaf6f374ed5a3b8b509005c263f16185f43d07445304ca6e3a9939ff6e` |

## Deploy và kiểm chứng API

```text
Deployed v1 (sha256:08d77faaf6f374ed5a3b8b509005c263f16185f43d07445304ca6e3a9939ff6e).
```

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.5-flash-lite", "provider": "gemini", "request_id": "709bae549f57494490f7a575a12776ac", "reply": "Theo ghi chú Day 16, việc triển khai chatbot trên cloud bao gồm các bước chính sau:\n\n1. **Lưu trữ Image:** Đẩy Docker image của chatbot lên **ECR** (Elastic Container Registry).\n2. **Cấu hình Compute & Orchestration:** Sử dụng **ECS** (Elastic Container Service) để lập lịch cho dịch vụ và **Fargate** để cung cấp tài nguyên tính toán (compute) mà không cần quản lý máy chủ.\n3. **Quản lý Secret (Bảo mật):** Cung cấp thông tin xác thực (credentials/API keys) khi container khởi động, đảm bảo giấu giá trị của chúng khỏi image và không để lộ trong nhật ký ứng dụng (logs).\n4. **Giám sát:** Sử dụng **CloudWatch** để nhận và theo dõi nhật ký (logs)."}
```

## Đối chiếu log

```text
2026-11-30T12:08:51.004000+00:00 ecs/chatbot/cc7a3946293947c3917b3aa043c6dbaf INFO:     chat_ok request_id=709bae549f57494490f7a575a12776ac version=v1 latency_ms=2272 tool_calls=2
```

Release trong log khớp `v1`; `request_id` trùng với kết quả smoke; `tool_calls=2`.

## Danh tính, đường request và secret

- **Deploy:** AWS CLI profile `day16-personal`, dùng phiên assumed role `AccountFullAccessRole` trong AWS account cá nhân.
- **Runtime:** Container không gắn ECS task role nên mã chatbot không có quyền gọi AWS API. ECS agent dùng `TaskExecutionRole` để kéo image từ ECR, lấy đúng SSM parameter khi khởi động và ghi CloudWatch Logs.
- **Đường request:** Client từ IPv4 `/32` được cho phép gọi TCP 8080 qua security group đến public IP của task Fargate; ứng dụng gọi Gemini qua HTTPS.
- **Secret:** API key nằm trong SSM Parameter Store dưới dạng `SecureString`, được ECS inject vào biến `LLM_API_KEY` lúc container khởi động. Key không được ghi trong báo cáo hoặc log.

## Dọn tài nguyên

- Lệnh: `./aws/lab.sh destroy`
- Tên lab: `day16-tuyen-2a202603648`
- Kết quả: `cleanup_ok lab=day16-tuyen-2a202603648`

## Phần tự chọn hoặc lỗi còn gặp

Model `gemini-3.5-flash` tạm thời trả 503 do nhu cầu cao; đổi sang `gemini-3.5-flash-lite`, sau đó smoke verify và đối chiếu CloudWatch thành công. AWS dùng account cá nhân thay vì sandbox lớp.
