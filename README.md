# rayan-backup

بکاپ خودکار دیتابیس مدرسه رایان (`rayan_school`).

- **زمان اجرا:** هر ۱۵ روز — روزهای ۱ و ۱۶ هر ماه، ساعت ۰۱:۰۰ به وقت تهران (`30 21 1,16 * *` در UTC).
- **نگهداری:** فقط بکاپ‌های ۳۰ روز گذشته می‌مانند؛ فایل‌های قدیمی‌تر در همان اجرا خودکار حذف می‌شوند.
- **رمزنگاری:** همهٔ فایل‌ها با `AES-256-CBC` (PBKDF2) رمز می‌شوند. مخزن عمومی است تا Actions رایگان بماند، ولی محتوای بکاپ بدون کلید قابل خواندن نیست.

## فایل‌ها

```
db/rayan-YYYY-MM-DD.sql.gz.enc
```

## کلیدها (در Settings → Secrets and variables → Actions)

| نام | کاربرد |
| --- | --- |
| `SERVER_SSH_KEY` | کلید خصوصی SSH برای ورود به سرور |
| `SERVER_HOST` | آدرس سرور |
| `BACKUP_KEY` | کلید رمزگشایی بکاپ — نسخه‌ای از آن را در Vault نگه دارید |

## بازیابی

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 \
  -in db/rayan-YYYY-MM-DD.sql.gz.enc -pass env:BACKUP_KEY \
  | gunzip \
  | psql "postgresql://USER:PASSWORD@HOST:5432/rayan_school"
```
