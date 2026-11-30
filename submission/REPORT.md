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
  "DeletionDate": "2026-12-07T20:56:59.039000+07:00"
}
```

## L4 · Thử phát hành và quay lui (tự chọn)

Đã deploy và verify theo thứ tự `v1 → v2 → v1`. Cả ba lượt có `status: ok`; sau rollback, trường `version` trở lại `v1`. Hai tag dùng cùng image digest vì mã ứng dụng không đổi giữa các lượt.

| Bước | Kết quả verify | `request_id` |
| --- | --- | --- |
| `v1` đầu | `status: ok`, `version: v1` | `efd6c09d739047e9aae0053fa6bf2a5f` |
| `v2` | `status: ok`, `version: v2` | `fe854a274c4b474c85c6205976521db4` |
| Rollback về `v1` | `status: ok`, `version: v1` | `9f17d03621064f7b93fc366b9b64765c` |

CloudWatch `chat_ok` cho ba lượt:

```text
2026-11-30T13:45:27.289000+00:00 ecs/chatbot/843b919709e548ffa3c5c029a745645f INFO:     chat_ok request_id=efd6c09d739047e9aae0053fa6bf2a5f version=v1 latency_ms=5381 tool_calls=2
2026-11-30T13:48:54.104000+00:00 ecs/chatbot/6627d80af70a45f8bc4dc331b9f75e1b INFO:     chat_ok request_id=fe854a274c4b474c85c6205976521db4 version=v2 latency_ms=2944 tool_calls=2
2026-11-30T13:53:09.316000+00:00 ecs/chatbot/7a6f03df4cef4afbbee12c27f92d5ea7 INFO:     chat_ok request_id=9f17d03621064f7b93fc366b9b64765c version=v1 latency_ms=2891 tool_calls=2
```

## Phần lỗi còn gặp

Model `gemini-3.5-flash` ban đầu trả 503; đổi sang `gemini-3.5-flash-lite` và các lượt verify sau đó thành công. Bài được chạy trên AWS account cá nhân.
