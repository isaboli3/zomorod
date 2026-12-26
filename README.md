<div dir="rtl" align="right">

# 💎 زمرد — قالب اشتراک فارسی برای PasarGuard

قالب صفحهٔ اشتراک فارسی برای پنل **PasarGuard 5.6+**، بر پایهٔ **Zomorod Pro 4.10.3** (کامیت `1e09f7c`) با فوتر اختصاصی.

## نصب تک‌خطی

```bash
curl -fL --show-error -H 'Cache-Control: no-cache' -H 'Pragma: no-cache' \
  "https://raw.githubusercontent.com/isaboli3/zomorod-fa/main/install.sh?install=$(date +%s)" \
  -o /tmp/zomorod-install.sh && sudo bash /tmp/zomorod-install.sh
```

این دستور:
- قالب اشتراک زمرد را روی `/var/lib/pasarguard/templates/subscription/index.html` می‌گذارد
- فایل‌های پلاگین و بک‌اند را در `/opt/zomorod` نصب می‌کند
- دستور `zomorod` را در `/usr/local/bin/zomorod` می‌سازد
- پنل PasarGuard را فقط با CLI رسمی خودش (`pasarguard restart`) ری‌استارت می‌کند

## بررسی وضعیت

```bash
zomorod version
zomorod status
sudo zomorod update   # بروزرسانی به آخرین نسخهٔ همین ریپو
sudo zomorod restart  # ری‌استارت پنل
```

## حذف

```bash
sudo bash uninstall.sh
```

## پشتیبانی

- سازگاری هدف: PasarGuard 5.6.0
- منشأ: [PEDIHS/zomorod-template](https://github.com/PEDIHS/zomorod-template) (کامیت 4.10.3)

</div>
