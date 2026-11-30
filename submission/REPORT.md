# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Giáp Mạnh Tuyên · `2A202603648` |
| Cloud và cách triển khai | AWS ECS Fargate qua AWS CLI |
| Tên lab và Region | `day16-tuyen-2a202603648` · `ap-southeast-2` · AWS account cá nhân |
| Release, provider và model | `v1` · `gemini` · `gemini-3.5-flash-lite` |
| Image digest | `sha256:08d77faaf6f374ed5a3b8b509005c263f16185f43d07445304ca6e3a9939ff6e` |

## Deploy và kiểm chứng API

```text
Deployed v1 (sha256:08d77faaf6f374ed5a3b8b509005c263f16185f43d07445304ca6e3a9939ff6e).
```

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "gemini-3.5-flash-lite", "provider": "gemini", "request_id": "31fbc3fffc884df9a2aee826bff13034", "reply": "Theo ghi chú Day 16, việc triển khai chatbot lên cloud thường bao gồm các bước chính sau:\n\n1. **Chuẩn bị ứng dụng và Docker hóa đóng gói container:** Đảm bảo ứng dụng chatbot hoạt động ổn định và được đóng gói thành container (Docker image).\n2. **Quản lý bảo mật (Secrets):** Cung cấp các thông tin xác thực (credentials/API keys) khi container khởi động, đồng thời giữ giá trị của chúng tránh xa khỏi image và nhật ký (logs) của ứng dụng.\n3. **Cấu hình môi trường Cloud:** Thiết lập các dịch vụ trên cloud (như AWS hoặc GCP) để chạy container, cấu hình mạng và quyền truy cập cần thiết.\n4. **Triển khai và kiểm thử:** Đưa container lên môi trường cloud và tiến hành kiểm tra hoạt động thực tế của chatbot."}
```

CloudWatch cũng ghi nhận `/healthz` trả về `200 OK`.

## Đối chiếu log

```text
2026-11-30T13:24:39.381000+00:00 ecs/chatbot/e51d3415a81042cf9961552f61eb3af7 INFO:     chat_ok request_id=31fbc3fffc884df9a2aee826bff13034 version=v1 latency_ms=2555 tool_calls=1
```

`request_id` khớp phản hồi smoke; log ghi `version=v1` và `tool_calls=1`.

## Danh tính, đường request và secret

- **Deploy:** AWS CLI profile `day16-personal`, dùng assumed role `AccountFullAccessRole` trong AWS account cá nhân.
- **Runtime:** Container không có ECS task role. ECS agent dùng `TaskExecutionRole`, được cấp `secretsmanager:GetSecretValue` trên ARN của secret này để lấy key lúc khởi động và ghi CloudWatch Logs.
- **Đường request:** Client IPv4 được giới hạn theo `/32` trong security group, gọi TCP 8080 tới task Fargate; ứng dụng gọi Gemini qua HTTPS.
- **Secret:** Trước deploy, tự tạo secret `day16/day16-tuyen-2a202603648/llm-api-key/gemini` bằng `./aws/lab.sh create-secret`. ECS inject key vào `LLM_API_KEY` qua trường `Secrets` của task definition. Giá trị key không nằm trong image, báo cáo hoặc log.

## Dọn tài nguyên

- Lệnh cleanup: `./aws/lab.sh destroy`
- Tên lab: `day16-tuyen-2a202603648`
- Kết quả: `cleanup_ok lab=day16-tuyen-2a202603648`; CloudFormation `DELETE_COMPLETE`.
- Lệnh xóa secret: `aws secretsmanager delete-secret --secret-id day16/day16-tuyen-2a202603648/llm-api-key/gemini --profile day16-personal --region ap-southeast-2`
- Phản hồi xóa (lược ARN có account ID):

```json
{
  "Name": "day16/day16-tuyen-2a202603648/llm-api-key/gemini",
  "DeletionDate": "2026-11-30T20:27:38.822000+07:00"
}
```

## Phần tự chọn hoặc lỗi còn gặp

Model `gemini-3.5-flash` ban đầu trả 503; đổi sang `gemini-3.5-flash-lite` và lượt verify mới trả thành công. Bài được chạy trên AWS account cá nhân.
