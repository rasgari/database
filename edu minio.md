# edu minio

object store ===>>> attach file


---

توضیح کامل سرویس MinIO و ساختار Docker Compose

در این فایل، یک سرویس MinIO اجرا می‌شود که شامل بخش‌های زیر است:

🔸 1. image
```
image: quay.io/minio/minio:latest
```

تصویر رسمی MinIO از مخزن quay.io

همیشه به‌روز و امن‌تر از نسخه DockerHub

🔸 2. ports
```
ports:
  - "9000:9000"
  - "9001:9001"
```
🔹 پورت 9000 → API (S3 Compatible)

تمام اپلیکیشن‌هایی که می‌خواهند فایل ذخیره کنند (مانند برنامه‌های وب، بکاپ‌ها، ابزارها، Elastic Beats، Logstash، Grafana و …) از طریق این پورت وصل می‌شوند.

🔹 پورت 9001 → کنسول وب (MinIO Console)

آدرس دسترسی:
```
http://localhost:9001
```

مدیریت کامل Bucketها، کاربران، سیاست‌ها (Policies)، بررسی صحت سیستم و مشاهده لاگ‌ها.

🔸 3. متغیرهای محیطی (Credentials)
```
MINIO_ROOT_USER: admin
MINIO_ROOT_PASSWORD: StrongPassword123!
```

این‌ها همان یوزر/پسورد Admin هستند.

⚠️ حتماً در محیط واقعی رمز قوی انتخاب کن!

🔸 4. Command
```
command: server /data --console-address ":9001"
```

مسیر ذخیره داده‌ها: /data

فعال‌سازی داشبورد مدیریت روی پورت 9001

🔸 5. Volumes
```
volumes:
  - minio_data:/data
```

MinIO یک سرویس ذخیره‌سازی است؛ پس باید داده روی دیسک دائمی ذخیره شود.
Volume مدت‌دار است و حتی بعد از حذف کانتینر فایل‌ها حفظ می‌شوند.

🔸 6. restart: always

اگر سیستم یا Docker ریست شود، MinIO به‌صورت خودکار بالا می‌آید.

🎉 نحوه اجرا
```
docker compose up -d
```
🌐 نحوه ورود به کنسول MinIO

در مرورگر وارد شو:
```
http://localhost:9001
```

یوزر و پسورد:
```
admin
StrongPassword123!
```
📦 ساخت Bucket جدید

بعد از ورود:

منو سمت چپ → Buckets

New Bucket

یک اسم وارد کنید

اگر لازم بود Public/Private تنظیم کنید

ایجاد (Create)

🔐 ساخت Access Key / Secret Key برای اپلیکیشن‌ها

در MinIO Console:

Identity → Service Accounts

Create

برنامه‌ات (مثلاً Node.js, Python, backup tools) از این AccessKey/SecretKey استفاده خواهد کرد.

🧲 وصل شدن اپلیکیشن‌ها به MinIO

مثلاً در Python:
```
import boto3

s3 = boto3.client(
    's3',
    endpoint_url='http://localhost:9000',
    aws_access_key_id='ACCESS_KEY',
    aws_secret_access_key='SECRET_KEY'
)

s3.upload_file("file.txt", "mybucket", "file.txt")
```

MinIO کاملاً با S3 آمازون سازگار است.

🔐 فعال‌سازی SSL/TLS برای MinIO (اختیاری اما مهم)

اگر می‌خواهی https داشته باشی:

ساخت گواهی SSL

قرار دادن گواهی‌ها داخل:
```
/root/.minio/certs/public.crt
/root/.minio/certs/private.key
```

تغییر docker-compose:
```
command: server /data --console-address ":9001" --certs-dir /root/.minio/certs
```



⚙️ نسخه پیشرفته با Distributed MinIO نیز قابل ارائه است

```
✔ MinIO Distributed (چند نود – مناسب Production)
✔ MinIO با Traefik / Nginx Reverse Proxy
✔ MinIO + SSL قابل تمدید اتوماتیک با Let's Encrypt
✔ MinIO + Prometheus / Grafana
✔ MinIO + Keycloak (SSO)
```
