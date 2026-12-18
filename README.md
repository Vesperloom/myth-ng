# Myth NG

کلاینت VPN اندروید سریع و سبک — مثل Happ و v2rayNG، با رابط شیشه‌ای مات (Liquid Matte)، فونت وزیرمتن، فارسی راست‌چین و تم تیره/روشن.

A fast, light Android VPN client — like Happ / v2rayNG — with a liquid-matte frosted-glass UI, Vazirmatn font, Persian RTL and dark/light themes.

![icon](icon-512.png)

## امکانات / Features

- پروتکل‌ها: **VLESS** (TCP/WS/gRPC/XHTTP/HTTPUpgrade/KCP + TLS/Reality + flow)، **VMess**، **Trojan**، **Shadowsocks**، **SOCKS**، **Hysteria2** (با obfs salamander)، **WireGuard**
- وارد کردن کانفیگ: چسباندن لینک، کلیپ‌بورد، اسکن QR (دوربین/گالری)، فایل، لینک اشتراک (Subscription) با آپدیت دستی، نمایش مصرف/حجم کل/آخرین آپدیت از هدر `subscription-userinfo`
- دکمه اتصال بزرگ با انیمیشن، تایمر اتصال، ترافیک بالا/پایین زنده
- لیست کانفیگ با بج پروتکل، پینگ TCP همه، پینگ واقعی از داخل کانفیگ (measureOutboundDelay هسته)، مرتب‌سازی با پینگ، جستجو
- ویرایش نام/لینک، تکثیر، کپی، نمایش QR، اشتراک‌گذاری، حذف
- تنظیمات: تم تیره/روشن، فارسی/English، مسیریابی Global یا Bypass LAN، DNS دلخواه، Allow Insecure
- هسته واقعی **Xray** از طریق AndroidLibXrayLite (libv2ray) و تونل واقعی `VpnService` — بدون شبیه‌سازی
- حجم APK حدود ۲۵ مگابایت (arm64-v8a + armeabi-v7a)، اندروید ۸ به بالا

## نصب / Install

فایل `MythNG-v1.0.0.apk` را از بخش Releases دانلود و نصب کنید.

Download `MythNG-v1.0.0.apk` from Releases and install it.

SHA-256 (v1.0.0): `629ba2ef8e72bff278b5c1af12a7741a84952c974c6d256bf1ed24b81b2c007c`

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
