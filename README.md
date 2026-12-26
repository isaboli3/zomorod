<div dir="rtl" align="right">

# 💎 زمرد — قالب اشتراک فارسی برای PasarGuard 5.6

قالب فارسی زمرد یک صفحهٔ اشتراک زیبا و حرفه‌ای برای پنل **PasarGuard 5.6+** است. با این قالب می‌توانید اشتراک‌های کاربران خود را در یک رابط کاربری فارسی با ظاهری مدرن نمایش دهید.

## ویژگی‌ها

- **رابط کاربری فارسی** با طراحی مدرن سبز و طلایی
- **نمای دو ستونه** برای دسکتاپ و چیدمان اختصاصی موبایل
- **کارت خلاصهٔ سرویس** و راهنمای اتصال سه‌مرحله‌ای
- **جستجوی کانفیگ** با نام، سرور و فیلتر پروتکل
- **QR Code** برای تمام پروتکل‌ها شامل پشتیبانی از UTF-8 فارسی
- **حالت روشن/تاریک** با انتخاب رنگ اختصاصی
- **پشتیبانی از PWA** (نصب اپلیکیشن روی گوشی)
- **نصب کاملاً خودکار** فقط با یک دستور

## سازگاری

- PasarGuard 5.6.0 و بالاتر
- تمام سیستم‌عامل‌های لینوکسی (Ubuntu, Debian, CentOS)

## نصب

### دستور نصب تک‌خطی

```bash
curl -fL --show-error -H 'Cache-Control: no-cache' -H 'Pragma: no-cache' \
  "https://raw.githubusercontent.com/isaboli3/zomorod/main/install.sh?install=$(date +%s)" \
  -o /tmp/zomorod-install.sh && sudo bash /tmp/zomorod-install.sh
```

### نصب بدون ری‌استارت خودکار پنل (بعداً خودتان ری‌استارت کنید)

```bash
sudo bash /tmp/zomorod-install.sh --no-restart
```

## مدیریت پس از نصب

بررسی نسخه و وضعیت:
```bash
zomorod version
zomorod status
```

بروزرسانی به آخرین نسخه:
```bash
sudo zomorod update
```

ری‌استارت پنل:
```bash
sudo pasarguard restart
```

## حذف

```bash
sudo bash uninstall.sh
```

## ساختار فایل‌ها

| فایل/پوشه | توضیح |
|---|---|
| `install.sh` | اسکریپت نصب یک‌خطی |
| `uninstall.sh` | اسکریپت حذف کامل |
| `cli/zomorod` | ابزار خط فرمان مدیریت |
| `index.html` | قالب صفحهٔ اشتراک (فشرده و آماده) |
| `prebuilt/` | فایل‌های پیش‌ساختهٔ قالب |
| `plugin/` | پلاگین‌های پنل |
| `backend/` | افزونه‌های بک‌اند |
| `systemd/` | سرویس‌های پایداری پس از ری‌استارت |

## مجوز

MIT License

</div>
