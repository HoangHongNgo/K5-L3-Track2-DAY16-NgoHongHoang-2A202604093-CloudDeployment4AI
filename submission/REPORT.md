# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Họ tên và MSSV | Ngô Hồng Hoàng · 2A202604093 |
| Cloud và cách triển khai | AWS · Terraform (`./aws/lab.sh deploy-tf v1`) |
| Tên lab và Region | `day16-2a202604093-tf` · `ap-southeast-2` (Sydney) |
| Release, provider và model | `v1` · `claude` · `claude-haiku-5-5` |
| Image digest | `sha256:cd02eb2bf1ae022b73edce3a8cb56f71d6a5af4978219ad87ce70c887588df39` |

## Deploy và kiểm chứng API

Dịch vụ chạy trên **ECS Fargate** (cluster và service `chatbot`, task `awsvpc`, 256 CPU / 512 MB). Image nằm trong ECR của account, tag `v1`.

```
Apply complete! Resources: 15 added ... (hạ tầng nền)
Apply complete! Resources: 3 added, 0 changed, 0 destroyed. (ECS service)
Deployed v1 (sha256:cd02eb2bf1ae022b73edce3a8cb56f71d6a5af4978219ad87ce70c887588df39).
```

Kết quả `./aws/lab.sh verify` (health `/healthz`, `/version`, `/chat`):

```
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "claude-haiku-5-5", "provider": "claude",
"request_id": "fd4a6f95ee8148f2aadc837737b503d2",
"reply": "Theo ghi chú Day 16, việc triển khai chatbot lên cloud gồm các thành phần sau: AWS: ECR lưu trữ image container, ECS lập lịch chạy service, Fargate cung cấp tài nguyên tính toán, CloudWatch nhận log. Google Cloud: Artifact Registry, Cloud Run, Cloud Logging ..."}
```

Lần chạy `verify` đầu tiên đã gọi được API nhưng lỗi khi in (`UnicodeEncodeError`, terminal cp1252). Mình chạy lại với `PYTHONUTF8=1` thì có kết quả như trên. Dòng log của lần chạy đầu cũng có trong CloudWatch (`request_id=202d0d9e…`).

## Đối chiếu log

Lấy bằng `./aws/lab.sh logs` (CloudWatch log group `/ecs/day16-2a202604093-tf`). Dòng khớp `request_id` ở trên:

```
2026-11-30T18:32:11Z ecs/chatbot/512cf849... INFO: chat_ok request_id=fd4a6f95ee8148f2aadc837737b503d2 version=v1 latency_ms=3850 tool_calls=2
```

Release `v1`, `tool_calls=2`, `latency_ms=3850`.

## Danh tính, đường request và secret

- **Danh tính deploy:** tôi deploy bằng phiên `aws login` (profile `lab16`), role `AccountFullAccessRole` của account lab. Terraform và script `lab.sh` chạy bằng quyền này để tạo VPC, ECR, ECS, IAM role và CloudWatch.
- **Danh tính runtime:** task chạy bằng **execution role** `day16-2a202604093-tf-execution`, chỉ để ECS kéo image từ ECR, ghi log vào CloudWatch và đọc secret để đưa vào container. Task **không có task role** (`taskRoleArn` rỗng), nên code trong container không có quyền AWS nào khác.
- **Đường request:** máy gọi (IP `/32` của tôi) → IP công cộng của task Fargate (`http://<ip>:8080`) → security group chỉ mở cổng 8080 cho đúng IPv4 `/32` đó → container chatbot → gọi ra Anthropic API qua HTTPS (egress chỉ mở cổng 443). Không có load balancer.
- **Secret:** key LLM do tôi tự tạo bằng `./aws/lab.sh create-secret` trong AWS Secrets Manager (`day16/day16-2a202604093-tf/llm-api-key/claude`). Task definition tham chiếu secret đó, và ECS tiêm giá trị vào container dưới tên biến `LLM_API_KEY` lúc khởi động. Key không nằm trong image, Terraform state (chỉ giữ ARN) hay repo.

## Dọn tài nguyên

Lệnh: `./aws/lab.sh destroy-tf` (từ cùng thư mục clone, cùng `LAB_NAME`, Region và account).

```
Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-2a202604093-tf
```

Xóa secret tự tạo:

```
aws secretsmanager delete-secret --region ap-southeast-2 --secret-id <ARN secret>
"Name": "day16/day16-2a202604093-tf/llm-api-key/claude",
"DeletionDate": "2026-12-31T01:36:20.157000+07:00"
```

Sau khi dọn, không còn ECR repository hay ECS cluster nào có tên `day16` trong Region.

## Phần tự chọn hoặc lỗi còn gặp

### L4 · Phát hành và quay lui `v1 → v2 → v1`

Làm ở một lượt chạy riêng sau khi dọn lượt chính, cùng `LAB_NAME`, account và Region. Secret được khôi phục bằng `restore-secret` (cùng ARN) để tái sử dụng. Mỗi lần deploy đều chạy `verify`; bằng chứng gốc nằm ở `submission/l4.txt` và `submission/logs_l4.txt`.

| Bước | Lệnh | `version` trong `verify` | `request_id` | `chat_ok` trong log |
| --- | --- | --- | --- | --- |
| 1 | `./aws/lab.sh deploy-tf v1` | `v1` | `86f600be268741f0a115b9e612024dc1` | `version=v1 latency_ms=5077 tool_calls=2` |
| 2 | `./aws/lab.sh deploy-tf v2` | `v2` | `9e9f97df0a744ad28547921f379a8658` | `version=v2 latency_ms=4090 tool_calls=2` |
| 3 | `./aws/lab.sh deploy-tf v1` (quay lui) | `v1` | `52d6f590334f481e8a482048ec1c8eac` | `version=v1 latency_ms=4506 tool_calls=2` |

Terraform báo `1 added, 1 changed, 1 destroyed` ở mỗi lần đổi release (đổi task definition và thay task). Lưu ý: image `v2` có digest giống `v1` (`sha256:cd02eb2b…`) vì mã nguồn không đổi; chỉ nhãn release khác nên không phải một bản build khác.

Dọn lượt L4:

```
Destroy complete! Resources: 18 destroyed.
cleanup_ok lab=day16-2a202604093-tf
"DeletionDate": "2026-12-31T01:52:15.886000+07:00"   (delete-secret)
```

## Ghi chú môi trường

- Gặp và xử lý ba lỗi môi trường Windows, không ảnh hưởng kết quả lab:
  1. `create-secret` lỗi vì `aws.exe` không đọc được đường dẫn `/tmp` của Git Bash. Đặt `TMPDIR` về thư mục Windows.
  2. `docker login` ECR lỗi `error saving credentials ... The stub received bad data` (Docker credential helper). Chạy với `DOCKER_CONFIG` riêng và bỏ helper khỏi PATH trong phiên đó. Sau đó đăng nhập, build và push thành công.
  3. `verify` lỗi mã hóa khi in tiếng Việt. Dùng `PYTHONUTF8=1`. Lệnh `logs` cần `MSYS_NO_PATHCONV=1` để không đổi `/ecs/...` thành đường dẫn Windows.
