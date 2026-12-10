# AWS Emulator — Thực hành trên Windows (Docker + PowerShell)

| Thông tin | Chi tiết |
|---|---|
| Ngày cập nhật | 10/12/2026 |
| Môi trường đã kiểm chứng | Windows 11, PowerShell 5.1, Docker Desktop 29.10.1, AWS CLI 2.43.5 |
| Trạng thái | Đã thực hành thành công: 2 container emulator với bucket S3 riêng biệt + 1 tab AWS production |
| Phạm vi | Cách chạy AWS Emulator bằng Docker, trỏ AWS CLI vào emulator, chạy nhiều emulator song song, tách biệt với AWS production |

Mục lục: 1. Tổng quan; 2. Bốn cách bắt đầu; 3. Kiến trúc và luồng hoạt động; 4. Chuẩn bị; 5. Các bước thực hiện theo từng tab; 6. Troubleshooting; 7. Dọn dẹp; 8. Cheatsheet; 9. Tham khảo.

---

## 1. Tổng quan

AWS Emulator là chương trình giả lập AWS API chạy local, cho phép thao tác với các service AWS (S3, DynamoDB, SQS, RDS...) mà không cần tài khoản AWS, không tốn phí.

- Docs: https://docs.aws.amazon.com/emulator/
- Source: https://github.com/aws/aws-emulator

Đặc tính cần nhớ:

| Đặc tính | Ý nghĩa |
|---|---|
| Không GUI | Chỉ là một HTTPS endpoint; trỏ CLI/SDK vào bằng biến môi trường, code không phải sửa |
| Data trong RAM | Tắt emulator là mất sạch bucket/table/item, chỉ dành cho dev/test |
| 1 region / 1 account | Account giả cố định 000000000000; muốn nhiều region thì chạy nhiều emulator, mỗi con một port |
| Không evaluate IAM | Không dùng để test security, không dùng cho production |
| Không có image dựng sẵn | Phải tự build image từ Dockerfile AWS cung cấp |
| Xác thực SigV4 | Mỗi lần start tự sinh access key riêng; request phải ký bằng key đó (key AWS thật bị từ chối và ngược lại) |
| Telemetry | Mặc định BẬT: thu thống kê sử dụng ẩn danh gửi về AWS (không chứa nội dung tài nguyên, credentials); có thể tắt, xem mục 3.4 |

## 2. Bốn cách bắt đầu
Tham khảo: https://docs.aws.amazon.com/emulator/latest/userguide/getting-started.html
1. With an AI coding agent
2. Linux package
3. Docker — chọn cách này
4. Embedded mode (Rust)

Lý do chọn Docker: emulator chỉ chạy native trên Linux; Windows/macOS bắt buộc qua Docker. Cài Docker Desktop: https://docs.docker.com/desktop/setup/install/windows-install/

## 3. Kiến trúc và luồng hoạt động

### 3.1. Chuỗi Docker

```
Dockerfile (công thức) --docker build--> Image (khuôn) --docker run--> Container (chương trình đang chạy)
```

- `ENTRYPOINT ["aws-emulator"]`: lệnh tự chạy khi container khởi động; tham số gõ sau tên image (`-p 9297`) được nối vào lệnh này.
- `ENV EMULATOR_BIND_ADDRESS=0.0.0.0`: emulator nghe mọi IP trong container, Docker mới forward cổng vào được (mặc định nó chỉ nghe loopback riêng của container).
- `-p 127.0.0.1:9297:9297` của Docker là "đăng ký" luật chuyển tiếp IP-máy : cổng-máy : cổng-container. Thiếu nó, cổng trong container là cổng đóng kín, máy host không thấy. Giữ `127.0.0.1:` để chỉ máy mình truy cập được.

Lưu ý hai chữ `-p` khác nhau: `-p` của Docker (mở cổng) so với `-p` cuối lệnh của chương trình aws-emulator (chọn cổng nghe). Ba số port phải trùng nhau.

### 3.2. Hành trình một lệnh CLI

```
Tab làm việc: aws s3 mb s3://xinchaothegioi
  (1) SDK đọc AWS_ENDPOINT_URL, gửi tới https://127.0.0.1:9297 (thay vì amazonaws.com)
  (2) Ký SigV4 bằng key trong file emulator_credentials
  (3) HTTPS, tin cert tự ký nhờ AWS_CA_BUNDLE=ca.pem
      |
  127.0.0.1:9297 (loopback Windows) -> Docker Desktop (WSL2) tra luật -p -> NAT vào container
      |
  Emulator: TLS ok -> kiểm chữ ký ok -> đọc tên service trong chữ ký ("s3") -> handler S3
      |
  Tạo bucket trong RAM container -> trả response đúng format AWS
```

Mọi service dùng chung một cổng 9297; emulator phân loại qua chữ ký. Ngoại lệ: resource có endpoint riêng như RDS MySQL mở cổng TCP riêng, cần dải port `EMULATOR_LISTENER_PORT_RANGE`, ngoài phạm vi bài này.

### 3.3. File sinh ra trên máy

Mỗi emulator ghi 4 file vào `C:\Users\<user>\.aws\emulator\<port>\`; xóa khi tắt sạch sẽ (Ctrl+C):

```
C:\Users\mypc\.aws\emulator\
  telemetry\             <- ID cài đặt + hàng đợi (chỉ khi telemetry bật)
  9297\                  <- emulator A: emulator_credentials, config, ca.pem, truststore.p12
  9298\                  <- emulator B: 4 file tương ứng, key/cert RIÊNG
```

2 container = 8 file port + vài file chung, vài KB mỗi file. Đây chỉ là chìa khóa + cert; data không nằm ở đây (trong RAM). Hai container cùng port sẽ giẫm đạp file của nhau, mỗi con một port là bắt buộc.

### 3.4. Telemetry (thu thập dữ liệu sử dụng)

Mặc định telemetry BẬT. Mỗi lần khởi động, log in dòng thông báo (đã thấy ở Tab 1):

```
This emulator collects usage and error telemetry: enabled (on by default; opt out any time); disable with EMULATOR_TELEMETRY=off or [telemetry] enabled = false in /home/emulator/.aws/emulator/config.toml
```

Dữ liệu gửi về AWS và dữ liệu KHÔNG gửi:

| Có gửi | Không bao giờ gửi |
|---|---|
| ID cài đặt/chạy ngẫu nhiên (không dính tài khoản, phần cứng) | Nội dung request/response |
| OS, loại CPU, tên + phiên bản SDK/tool, region | Tên tài nguyên, ARN, key, đường dẫn file |
| Số lần gọi từng operation + loại kết quả + thời gian phản hồi (min/max/tổng) | Biến môi trường, config, credentials, code |
| RAM đỉnh, throughput, loại crash | Message lỗi thô, account ID, dữ liệu cá nhân |

Gửi qua TLS mỗi 5 phút + 1 lần khi tắt, lưu tối đa 90 ngày phía AWS; không gửi được thì xếp hàng local tối đa 14 ngày trong folder `telemetry\`.

Vì sao nhiều người chọn TẮT: thói quen ưu tiên riêng tư, hệ thống CI không cần thống kê, hoặc mạng công ty hạn chế tool dev gọi ra ngoài. Đây là lựa chọn, không bắt buộc: AWS công bố chỉ thu dữ liệu ẩn danh tổng hợp, không chia sẻ bên thứ ba; tắt hay bật không ảnh hưởng chức năng emulator. Tắt xong emulator còn xoá luôn install ID và hàng đợi chưa gửi.

Ba cách tắt (chọn 1 là đủ; bất kỳ nguồn nào đặt off là thắng):

Cách 1 (ƯU TIÊN) — biến môi trường cho container (khuyến nghị với Docker). Lưu ý: set trong shell của máy KHÔNG có tác dụng trong container, bắt buộc truyền bằng `-e`:

```powershell
$port = 9297; docker run --rm --memory=1g --memory-swap=1g -e EMULATOR_TELEMETRY=off -p "127.0.0.1:${port}:${port}" -v "$env:USERPROFILE\.aws\emulator:/home/emulator/.aws/emulator" aws-emulator -p $port
```

Cách 2 — cờ dòng lệnh, chỉ áp dụng lần chạy đó (thêm SAU tên image):

```powershell
... aws-emulator -p $port --telemetry off
```

Cách 3 — file config.toml nếu có, tắt vĩnh viễn cho mọi lần chạy trên máy. Sửa file `C:\Users\mypc\.aws\emulator\config.toml` (nhờ mount `-v`, sửa ngoài host là container đọc được):

```toml
[telemetry]
enabled = false
```

Sau khi tắt, lần chạy kế tiếp dòng thông báo startup sẽ báo telemetry disabled thay vì enabled.

## 4. Chuẩn bị

| Món | Số lượng | Ghi chú |
|---|---|---|
| Docker Desktop | 1 | đang chạy |
| AWS CLI v2 | 1 | Từ 2.13.0 trở lên (bản đầu tiên hiểu AWS_ENDPOINT_URL); nên cài mới nhất, xem mục 6 |
| Folder làm việc | 1 | Máy này: `C:\Users\mypc\Desktop\aws_emulator` |
| Dockerfile + setup-emulator.ps1 | 2 file | Nội dung ở mục 5 |
| Image aws-emulator | 1 | Build 1 lần, nhiều container xài chung |
| Container | 2 | Port 9297 và 9298 |
| Tab PowerShell | 5 | Xem bảng dưới |

Tổ chức các tab theo thực tế đã chạy:

| Tab | Vai trò |
|---|---|
| Tab 1 | Server emulator A (9297) — đứng chạy, không gõ lệnh aws |
| Tab 2 | Server emulator B (9298) — đứng chạy |
| Tab 3 | Shell làm việc với emulator A (9297) |
| Tab 4 | Shell làm việc với emulator B (9298) |
| Tab 5 | AWS production thật |

Folder thực tế sau khi hoàn thành:

```
PS C:\Users\mypc\Desktop\aws_emulator> ls
Mode    LastWriteTime       Length Name
----    -------------       ------ ----
d-----  12/9/2026 3:56 PM          .idea
-a----  12/9/2026 1:54 PM      399 Dockerfile
-a----  12/9/2026 3:56 PM      635 setup-emulator.ps1
```

## 5. Các bước thực hiện

### Bước 1 — Tạo Dockerfile

```dockerfile
FROM public.ecr.aws/amazonlinux/amazonlinux:2023-minimal
ADD https://downloads.aws.com/aws-emulator/packages/aws-emulator/LTS/latest/aws-emulator-x86_64.rpm /tmp/aws-emulator.rpm
RUN rpm -i /tmp/aws-emulator.rpm && rm /tmp/aws-emulator.rpm \
    && mkdir -p /home/emulator && chown 1000 /home/emulator
USER 1000
ENV HOME=/home/emulator EMULATOR_BIND_ADDRESS=0.0.0.0
ENTRYPOINT ["aws-emulator"]
```

Ý nghĩa từng dòng:

| Dòng | Ý nghĩa |
|---|---|
| FROM | OS nền: Amazon Linux 2023 tối giản |
| ADD | Tải gói cài emulator (máy ARM: đổi x86_64 thành aarch64) |
| RUN | Cài gói -> xóa file cài -> tạo home cho user 1000 |
| USER 1000 | Chạy bằng user thường, không phải root |
| ENV | Home + cho emulator nghe mọi IP trong container |
| ENTRYPOINT | Lệnh mặc định khi container start |

### Bước 2 — Tạo setup-emulator.ps1 (remote chọn kênh)

```powershell
param([int]$Port = 9297)
$base = "$env:USERPROFILE\.aws\emulator\$Port"
$env:AWS_ENDPOINT_URL = "https://127.0.0.1:$Port"
$env:AWS_SHARED_CREDENTIALS_FILE = "$base\emulator_credentials"
$env:AWS_CONFIG_FILE = "$base\config"
$env:AWS_CA_BUNDLE = "$base\ca.pem"
$env:AWS_EC2_METADATA_DISABLED = "true"
$env:AWS_DISABLE_HOST_PREFIX_INJECTION = "true"
$env:AWS_REGION = "us-east-1"
$env:AWS_DEFAULT_REGION = "us-east-1"
Remove-Item Env:AWS_ACCESS_KEY_ID, Env:AWS_SECRET_ACCESS_KEY, Env:AWS_SESSION_TOKEN, Env:AWS_PROFILE -ErrorAction SilentlyContinue
Write-Host ">> Shell nay dang tro EMULATOR cong $Port" -ForegroundColor Green
```

Ý nghĩa từng biến:

| Biến | Vai trò |
|---|---|
| AWS_ENDPOINT_URL | Đổi địa chỉ: mọi request gửi vào emulator thay vì AWS thật |
| AWS_SHARED_CREDENTIALS_FILE | Ký request bằng key emulator tự sinh (key thật bị từ chối) |
| AWS_CONFIG_FILE | Config của emulator cho phiên này |
| AWS_CA_BUNDLE | Tin cert HTTPS tự ký của emulator (thiếu thì lỗi SSL) |
| AWS_EC2_METADATA_DISABLED | Chặn SDK tìm credentials từ EC2 metadata |
| AWS_DISABLE_HOST_PREFIX_INJECTION | Chặn SDK tự chế hostname kiểu data-127.0.0.1 |
| AWS_REGION / AWS_DEFAULT_REGION | Thống nhất 1 region |
| Remove-Item Env:... | Dọn key thật, vì biến môi trường ưu tiên cao hơn file, sót là hỏng |

Lưu ý: Biến `$env:` chỉ sống trong tab hiện tại (+ tiến trình con). Mở tab mới = phải chạy lại script. Đổi emulator = chạy script với port khác, biến tự ghi đè. Không bao giờ set mấy biến này ở mức hệ thống (setx).

### Bước 3 — Folder share + build image

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.aws\emulator"
docker build -t aws-emulator .
docker image ls
```

Kết quả thực tế:

```
aws-emulator:latest   9b5503657b90   2.44GB   705MB
```

`-t` = đặt tên image; `.` = build từ thư mục hiện tại.

### Bước 4 — TAB 1: Bật server emulator A (port 9297)

```powershell
$port = 9297; docker run --rm --memory=1g --memory-swap=1g -p "127.0.0.1:${port}:${port}" -v "$env:USERPROFILE\.aws\emulator:/home/emulator/.aws/emulator" aws-emulator -p $port
```

Nếu muốn tắt telemetry, thêm `-e EMULATOR_TELEMETRY=off` vào lệnh trên (xem mục 3.4). Nhớ đặt `-e` TRƯỚC tên image; đặt trong shell host sẽ không có tác dụng với container.

| Option | Ý nghĩa |
|---|---|
| --rm | Dừng là tự xóa container |
| --memory=1g --memory-swap=1g | Giới hạn 1 GiB RAM, cấm swap. Tràn RAM thì exit 137, mất data |
| -p "127.0.0.1:${port}:${port}" | Mở đường hầm cổng, chỉ máy mình vào được |
| -v "...:/home/emulator/.aws/emulator" | Share folder credentials/cert ra máy host |
| -e EMULATOR_TELEMETRY=off | (Tuỳ chọn) Tắt telemetry cho container này |
| aws-emulator | Tên image |
| -p $port (cuối) | Tham số của emulator: cổng nghe bên trong |

Tab này đứng yên từ đây. Log JSON output thực tế:

```
{"timestamp":"2026-12-10T02:11:41.504178Z","level":"INFO","fields":{"message":"aws-emulator emulator starting"},"target":"aws_emulator"}
This emulator collects usage and error telemetry: enabled (on by default; opt out any time); disable with EMULATOR_TELEMETRY=off or [telemetry] enabled = false in /home/emulator/.aws/emulator/config.toml
{"timestamp":"2026-12-10T02:11:41.934545Z","level":"INFO","fields":{"message":"request authentication enabled","credentials_file":"/home/emulator/.aws/emulator/9297/emulator_credentials"},"target":"aws_emulator_server"}
{"timestamp":"2026-12-10T02:11:41.960714Z","level":"INFO","fields":{"message":"emulator server information","endpoint_url":"https://127.0.0.1:9297","health_check_url":"https://127.0.0.1:9297/__admin/health","config_file":"/home/emulator/.aws/emulator/9297/config","ca_file":"/home/emulator/.aws/emulator/9297/ca.pem","java_truststore_file":"/home/emulator/.aws/emulator/9297/truststore.p12"},"target":"aws_emulator_server"}
{"timestamp":"2026-12-10T02:11:41.960812Z","level":"WARN","fields":{"message":"the emulator listens on 0.0.0.0, port 9297, so other machines on your network can reach it, and the ports it opens for resource endpoints, which check no request signature. This is expected in a container. Otherwise, bind 127.0.0.1 (-b 127.0.0.1) unless other machines should reach it","bind_address":"0.0.0.0"},"target":"aws_emulator_server"}
```

Thấy dòng có message là "emulator server information" và endpoint_url `https://127.0.0.1:9297` là server sống. Dòng WARN là bình thường khi chạy trong container, `-p 127.0.0.1:9297:9297` của Docker đã hạn chế truy cập từ bên ngoài rồi.

### Bước 5 — TAB 2: Bật server emulator B (port 9298)

Mở tab mới, chỉ đổi port:

```powershell
$port = 9298; docker run --rm --memory=1g --memory-swap=1g -p "127.0.0.1:${port}:${port}" -v "$env:USERPROFILE\.aws\emulator:/home/emulator/.aws/emulator" aws-emulator -p $port
```

Log JSON output thực tế (tương tự tab 1, chỉ khác port):

```
{"timestamp":"2026-12-10T02:12:09.831990Z","level":"INFO","fields":{"message":"aws-emulator emulator starting"},"target":"aws_emulator"}
This emulator collects usage and error telemetry: enabled (on by default; opt out any time); disable with EMULATOR_TELEMETRY=off or [telemetry] enabled = false in /home/emulator/.aws/emulator/config.toml
{"timestamp":"2026-12-10T02:12:09.926792Z","level":"INFO","fields":{"message":"request authentication enabled","credentials_file":"/home/emulator/.aws/emulator/9298/emulator_credentials"},"target":"aws_emulator_server"}
{"timestamp":"2026-12-10T02:12:09.957139Z","level":"INFO","fields":{"message":"emulator server information","endpoint_url":"https://127.0.0.1:9298","health_check_url":"https://127.0.0.1:9298/__admin/health","config_file":"/home/emulator/.aws/emulator/9298/config","ca_file":"/home/emulator/.aws/emulator/9298/ca.pem","java_truststore_file":"/home/emulator/.aws/emulator/9298/truststore.p12"},"target":"aws_emulator_server"}
{"timestamp":"2026-12-10T02:12:09.957257Z","level":"WARN","fields":{"message":"the emulator listens on 0.0.0.0, port 9298, so other machines on your network can reach it, and the ports it opens for resource endpoints, which check no request signature. This is expected in a container. Otherwise, bind 127.0.0.1 (-b 127.0.0.1) unless other machines should reach it","bind_address":"0.0.0.0"},"target":"aws_emulator_server"}
```

Kiểm tra cả 2 container:

```
PS> docker container ls
CONTAINER ID   IMAGE          COMMAND                  STATUS         PORTS                      NAMES
22bb6e1c2101   aws-emulator   "aws-emulator -p 9298"   Up             127.0.0.1:9298->9298/tcp   eloquent_noether
e32bac636bea   aws-emulator   "aws-emulator -p 9297"   Up             127.0.0.1:9297->9297/tcp   trusting_nightingale
```

### Bước 6 — TAB 3: Shell làm việc với emulator A (9297)

```powershell
cd C:\Users\mypc\Desktop\aws_emulator
Set-ExecutionPolicy -Scope Process Bypass -Force (Không cần cũng được, nếu lỗi thì tra cứu bảng lỗi)
.\setup-emulator.ps1 9297
aws sts get-caller-identity
```

Kết quả thực tế:

```
PS> .\setup-emulator.ps1 9297
>> Shell nay dang tro EMULATOR cong 9297

PS> aws sts get-caller-identity
{
    "UserId": "AIDAH5I7GEMO7ADXNFAZU",
    "Account": "000000000000",
    "Arn": "arn:aws:iam::000000000000:user/emulator"
}
```

Account 000000000000 xác nhận đang nói chuyện với emulator. Tạo bucket S3 riêng cho emulator A:

```
PS> aws s3 mb s3://xinchaothegioi
make_bucket: xinchaothegioi

PS> aws s3 ls
2026-12-10 09:14:58 xinchaothegioi
```

### Bước 7 — TAB 4: Shell làm việc với emulator B (9298)

Mở tab mới tinh, chạy script với port khác:

```powershell
cd C:\Users\mypc\Desktop\aws_emulator
Set-ExecutionPolicy -Scope Process Bypass -Force (Không cần cũng được, nếu lỗi thì tra cứu bảng lỗi)
.\setup-emulator.ps1 9298
aws sts get-caller-identity
```

Kết quả thực tế:

```
PS> .\setup-emulator.ps1 9298
>> Shell nay dang tro EMULATOR cong 9298

PS> aws sts get-caller-identity
{
    "UserId": "AIDAH5I7GEMO7ADXNFAZU",
    "Account": "000000000000",
    "Arn": "arn:aws:iam::000000000000:user/emulator"
}
```

Tạo bucket riêng cho emulator B:

```
PS> aws s3 mb s3://helloworld
make_bucket: helloworld

PS> aws s3 ls
2026-12-10 09:15:18 helloworld
```

Lưu ý: Chỉ thấy bucket "helloworld" mà không thấy "xinchaothegioi" của emulator A. Chứng tỏ 2 emulator là 2 thế giới tách biệt, mỗi con có RAM riêng, data không nhìn thấy nhau.

Kiểm tra ngược lại: Quay lại tab 3, chạy `aws s3 ls` thì chỉ thấy "xinchaothegioi", không thấy "helloworld".

### Bước 8 — TAB 5: AWS production thật

Mở tab mới tinh. KHÔNG chạy setup-emulator.ps1 ở đây.
`aws sts get-caller-identity` dùng hẳn lệnh này nếu có lỗi thì mới config thêm như bên dưới:
```powershell
aws configure --profile prod
# nhập Access Key ID thật, Secret Access Key thật, region ap-southeast-1, output json

$env:AWS_PROFILE = "prod"
Get-ChildItem Env:AWS_*
# phải KHÔNG có AWS_ENDPOINT_URL

aws sts get-caller-identity
# phải ra ACCOUNT THẬT

aws s3 ls
```

Kết quả thực tế:

```
PS> aws sts get-caller-identity
{
    "UserId": "AxxxxxxxxxxxxxxxxB",
    "Account": "1xxxxxxxxxxx9",
    "Arn": "axxxxxxxxxxxxxxn"
}

PS> aws s3 ls
2026-10-12 09:33:26 bucket_production1
2026-10-12 09:23:19 bucket_production2
```

Account thật, danh sách bucket thật. Không thấy "xinchaothegioi" hay "helloworld" vì chúng chỉ nằm trong RAM của 2 emulator, không tồn tại trên AWS thật.

Bảng so sánh các tab:

| Tab | Endpoint | Key | HTTPS | Chi phí |
|---|---|---|---|---|
| Tab 3 (emulator A) | AWS_ENDPOINT_URL -> 127.0.0.1:9297 | emulator_credentials | ca.pem tự ký | Free, data phù du |
| Tab 4 (emulator B) | AWS_ENDPOINT_URL -> 127.0.0.1:9298 | emulator_credentials | ca.pem tự ký | Free, data phù du |
| Tab 5 (production) | Không set, SDK tự ghép *.amazonaws.com | ~/.aws/credentials, profile prod | CA hệ thống | Tiền thật |

Lưu ý: Lỡ chạy nhầm script emulator trong tab prod thì đóng tab mở tab mới là sạch nhất.

## 6. Troubleshooting

### 6.1. Case thực tế đã gặp: SSL CERTIFICATE_VERIFY_FAILED

Triệu chứng (env đúng nhưng vẫn lỗi):

```
PS> .\setup-emulator.ps1 9297
>> Shell nay dang tro EMULATOR cong 9297

PS> aws sts get-caller-identity
SSL validation failed for https://sts.us-east-1.amazonaws.com/ [SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: unable to get local issuer certificate

PS> $env:AWS_ENDPOINT_URL
https://127.0.0.1:9297
```

Chẩn đoán: Để ý URL trong lỗi là `sts.us-east-1.amazonaws.com`, là AWS thật, không phải 127.0.0.1. Env đúng mà CLI vẫn gọi AWS thật, tức CLI phớt lờ `AWS_ENDPOINT_URL`. Kiểm tra version:

```
PS> aws --version
aws-cli/2.0.30 Python/3.7.7 Windows/10 botocore/2.0.0dev34
```

Nguyên nhân: `AWS_ENDPOINT_URL` chỉ được CLI v2 hiểu từ bản 2.13.0 (tháng 7/2023). Bản 2.0.30 (năm 2020) bỏ qua biến này, tự ghép endpoint thật; nhưng vẫn đọc `AWS_CA_BUNDLE` (tính năng cũ), chỉ tin cert emulator, gặp cert thật của Amazon thì fail SSL. Chính ca.pem đã phanh request kịp thời.

Xử lý thành công — dùng script cài chính thức của AWS (khuyến nghị hiện nay, cài per-user không cần admin):

```powershell
irm https://awscli.amazonaws.com/v2/install.ps1 | iex
```

Output thực tế:

```
Installing AWS CLI 2.43.5
Downloading AWS CLI installer from https://awscli.amazonaws.com/AWSCLIV2-User-2.43.5.msi?src=script-exe
MSI Authenticode signature verified (signed by AWS).
Running MSI installer...
AWS CLI 2.43.5 installed to C:\Users\mypc\AppData\Local\Programs\Amazon\AWSCLIV2
When multiple installs exist, PATH order determines which 'aws' runs.
```

Mở tab mới và xác minh:

```
PS> aws --version
aws-cli/2.43.5 Python/3.14.10 Windows/11 script-exe/AMD64
```

Chạy lại script + sts thì ra 000000000000.

Bài học rút ra:

- Cài all-users (AWSCLIV2.msi vào Program Files) cần quyền admin; chạy `msiexec /quiet` không admin sẽ fail im lặng. Script install.ps1 tránh được vì cài per-user.
- Muốn cài all-users thì tải script rồi chạy với `-System` trong PowerShell Administrator: `irm 'https://awscli.amazonaws.com/v2/install.ps1' -OutFile install.ps1; try { .\install.ps1 -System } finally { Remove-Item install.ps1 }`
- Nhiều bản cùng tồn tại thì `where.exe aws` để xem con nào đứng đầu PATH; gỡ bản cũ nếu bị che.
- Từ bản 2.36.0, cập nhật về sau chỉ cần: `aws update`

### 6.2. Bảng lỗi thường gặp

| Triệu chứng | Nguyên nhân | Xử lý |
|---|---|---|
| running scripts is disabled | Execution policy | `Set-ExecutionPolicy -Scope Process Bypass -Force` |
| Could not connect to the endpoint URL | Container chưa chạy hoặc sai port | Xem `docker container ls`, khớp port với script |
| AccessDenied ... Sign the request with the emulator credentials | Quên chạy script hoặc còn key thật trong env | Chạy lại `.\setup-emulator.ps1 <port>` |
| SSL verify failed với URL 127.0.0.1 | Thiếu AWS_CA_BUNDLE | Chạy script |
| SSL verify failed với URL amazonaws.com | CLI cũ bỏ qua endpoint (mục 6.1) | Nâng cấp CLI |
| Container exit 137 | Tràn RAM giới hạn | Tăng --memory; data đã mất, tạo lại |
| Tab prod ra 000000000000 | Nhiễm biến emulator | Đóng tab mở tab mới |
| Tab emulator ra account thật | Chưa trỏ emulator | Dừng ngay, chạy script, sts lại |
| aws s3 cp/ls cư xử lạ ở một số bản CLI | Bug lịch sử nhóm lệnh s3 cấp cao với AWS_ENDPOINT_URL | Thêm `--endpoint-url $env:AWS_ENDPOINT_URL` hoặc dùng `aws s3api` |

## 7. Dọn dẹp

```powershell
# Tab 1, Tab 2: Ctrl+C -> container tự xóa (--rm), 4 file/port tự xóa, data RAM mất

# Muốn xóa image:
docker image rm aws-emulator

# Muốn xóa sạch dấu vết (CHỈ khi bỏ hẳn emulator):
Remove-Item -Recurse -Force "$env:USERPROFILE\.aws\emulator"
```

Giữ lại `C:\Users\mypc\Desktop\aws_emulator` (Dockerfile + script) để lần sau chỉ cần build lại nếu đã xóa image.

## 8. Cheatsheet

Quy tắc vàng: Trước khi chạy bất kỳ lệnh aws nào, liếc `aws sts get-caller-identity`. Ra 000000000000 là sân chơi free; account thật là tiền thật.

| Việc | Lệnh |
|---|---|
| Trỏ emulator A / B | `.\setup-emulator.ps1 9297` / `9298` |
| Xem container sống | `docker container ls` |
| Xem chìa khóa sinh ra | `ls $env:USERPROFILE\.aws\emulator\9297` |
| Tạo bucket / liệt kê | `aws s3 mb s3://ten-bucket` / `aws s3 ls` |
| Upload / download | `aws s3 cp .\file s3://ten-bucket` / `aws s3 cp s3://ten-bucket/file .\file` |
| Tắt telemetry vĩnh viễn | Sửa `config.toml`: `[telemetry]` + `enabled = false` |
| Cập nhật CLI (từ 2.36) | `aws update` |
| Soi PATH khi sai version | `where.exe aws` |

## 9. Tham khảo

- What is AWS Emulator: https://docs.aws.amazon.com/emulator/latest/userguide/what-is-service.html
- Getting started with Docker: https://docs.aws.amazon.com/emulator/latest/userguide/getting-started-docker.html
- Pointing your AWS SDK at AWS Emulator: https://docs.aws.amazon.com/emulator/latest/userguide/point-sdk-to-emulator.html
- Command reference (options, Local files, credentials): https://docs.aws.amazon.com/emulator/latest/userguide/cli-reference.html
- Telemetry in AWS Emulator: https://docs.aws.amazon.com/emulator/latest/userguide/telemetry.html
- Fidelity (mức độ giống AWS thật): https://docs.aws.amazon.com/emulator/latest/userguide/fidelity.html
- Source code: https://github.com/aws/aws-emulator
- Cài AWS CLI (script install.ps1 chính thức): https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
- Docker Desktop cho Windows: https://docs.docker.com/desktop/setup/install/windows-install/

---
