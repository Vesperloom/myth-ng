<p align="center">
  <img src="icon-512.png" width="180" alt="Myth NG icon">
</p>

<h1 align="center">Myth NG</h1>

<p align="center">کلاینت VPN سریع و سبک برای اندروید، ویندوز، مک و لینوکس — مثل Happ و v2rayNG، با تم آبی روشن مینیمال و فلت، بدون گرادینت، فونت وزیرمتن و فارسی راست‌چین.</p>

<p align="center">A fast, light VPN client for Android, Windows, macOS and Linux — like Happ / v2rayNG — with a flat minimal light-blue UI, no gradients, Vazirmatn font and Persian RTL.</p>


<p align="center"><b>یه استار به ما نمیرسه؟ ⭐</b></p>
<p align="center">اگه Myth NG به کارت اومد، با یه استار حمایتمون کن.</p>
<p align="center">کانال تلگرام: <a href="https://t.me/logic_sec">https://t.me/logic_sec</a></p>

## تصاویر برنامه / Screenshots

<p align="center">
  <img src="docs/screenshots/01-home-dark.png" width="260" alt="Home dark">
  <img src="docs/screenshots/02-home-light.png" width="260" alt="Home light">
  <img src="docs/screenshots/03-config-list.png" width="260" alt="Config list">
</p>
<p align="center">
  <img src="docs/screenshots/04-import.png" width="260" alt="Import">
  <img src="docs/screenshots/05-subscription.png" width="260" alt="Subscription">
  <img src="docs/screenshots/06-settings.png" width="260" alt="Settings">
</p>

## امکانات / Features

- پروتکل‌ها: **VLESS** (TCP/WS/gRPC/XHTTP/HTTPUpgrade/KCP + TLS/Reality + flow)، **VMess**، **Trojan**، **Shadowsocks**، **SOCKS**، **Hysteria2** (با obfs salamander)، **WireGuard**
- وارد کردن کانفیگ: چسباندن لینک، کلیپ‌بورد، اسکن QR (دوربین/گالری)، فایل، لینک اشتراک (Subscription) با آپدیت دستی، نمایش مصرف/حجم کل/آخرین آپدیت از هدر `subscription-userinfo`
- دکمه اتصال بزرگ با انیمیشن، تایمر اتصال، ترافیک بالا/پایین زنده
- لیست کانفیگ با بج پروتکل، پینگ TCP همه، پینگ واقعی از داخل کانفیگ (measureOutboundDelay هسته)، مرتب‌سازی با پینگ، جستجو
- ویرایش نام/لینک، تکثیر، کپی، نمایش QR، اشتراک‌گذاری، حذف
- تنظیمات: تم تیره/روشن، فارسی/English، مسیریابی Global یا Bypass LAN، DNS دلخواه، Allow Insecure
- هسته واقعی **Xray** از طریق AndroidLibXrayLite (libv2ray) و تونل واقعی `VpnService` — بدون شبیه‌سازی
- حجم APK حدود ۵۰ مگابایت (arm64-v8a + armeabi-v7a + x86 + x86_64 — سازگار با همه دستگاه‌ها)، اندروید ۸ به بالا

## نصب / Install

فایل `MythNG-v1.0.1.apk` را از بخش Releases دانلود و نصب کنید.

Download `MythNG-v1.0.1.apk` from Releases and install it.

SHA-256 (v1.0.1): `0690518cf8f87019dd80ae41c500e79bf6cc7bce815e114120a022d1bd58c97f`

## ساخت / Build

با Gradle (روی سیستم معمولی):

```bash
./gradlew assembleRelease
```

بدون Gradle (اسکریپت دستی aapt2 → kotlinc → d8 → zipalign → apksigner، شامل اجرای تست‌ها):

```bash
./build-manual.sh
```

امضا با `keystore.properties` + `mythng-release.jks` در ریشه پروژه انجام می‌شود (در گیت نیست؛ برای ساخت خودتان یک keystore بسازید).

تست‌های واحد پارسر لینک‌ها:

```bash
./gradlew testReleaseUnitTest
```

## لایسنس / License

- کد اپ Myth NG: MIT
- هسته Xray / AndroidLibXrayLite (`app/libs/libv2ray.aar`، نسخه v26.12.11 از
  [2dust/AndroidLibXrayLite](https://github.com/2dust/AndroidLibXrayLite)،
  بر پایه [XTLS/Xray-core](https://github.com/XTLS/Xray-core)): **GPL-3.0** —
  متن کامل در فایل [LICENSE-GPL-3.0.txt](LICENSE-GPL-3.0.txt)
- فونت وزیرمتن: SIL Open Font License 1.1 — [rastikerdar/vazirmatn](https://github.com/rastikerdar/vazirmatn)
- ZXing: Apache-2.0
