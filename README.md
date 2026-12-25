<div align="center">

  <img src="assets/logo.png" alt="TrackBits Logo" width="112" />

  <h1>TrackBits</h1>

  <p>
    <strong>Know where every gigabyte goes — and who owes what.</strong>
  </p>

  <p>
    A Windows desktop network monitor and shared-internet cost manager with per-app tracking,
    smart billing in EGP, automatic admin data limits, and a built-in AI assistant.
  </p>

  <p>
    <a href="https://github.com/AbdulRahman-Whale/TrackBits-Releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/AbdulRahman-Whale/TrackBits-Releases?style=flat-square&color=FF5A5F&label=Latest%20Release" alt="Latest Release" />
    </a>
    <a href="https://github.com/AbdulRahman-Whale/TrackBits-Releases/releases">
      <img src="https://img.shields.io/github/downloads/AbdulRahman-Whale/TrackBits-Releases/total?style=flat-square&color=2DD4BF&label=Downloads" alt="Total Downloads" />
    </a>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows 10/11 x64" />
    <img src="https://img.shields.io/badge/Language-English%20%7C%20العربية-6366F1?style=flat-square" alt="English and Arabic" />
    <img src="https://img.shields.io/badge/Installer-~60%20MB-475569?style=flat-square" alt="Installer Size" />
  </p>

  <p>
    <a href="#-download"><strong>Download</strong></a> ·
    <a href="#-features"><strong>Features</strong></a> ·
    <a href="#-screenshots"><strong>Screenshots</strong></a> ·
    <a href="#-installation--windows-smartscreen"><strong>Install Guide</strong></a> ·
    <a href="#-faq"><strong>FAQ</strong></a> ·
    <a href="#-النسخة-العربية"><strong>اقرأ بالعربية 🌐</strong></a>
  </p>

</div>

---

## About TrackBits

When multiple people share one Wi-Fi router — roommates, families, or student dorms — the router and ISP only show **one combined total**. Nobody knows who consumed how much, or how to split the bill fairly.

**TrackBits-Releases** is the official distribution repository for compiled **TrackBits** Windows installers and automatic updates. TrackBits runs silently in the background on Windows, tracks real external internet consumption per network and per application, calculates each person's fair share in **EGP**, and gives network admins real enforcement tools with date-range data limits and automatic blocking.

---

## Download

| Release | Date | Installer | Size | SHA-256 |
| :--- | :--- | :--- | :--- | :--- |
| **[v1.0.6](https://github.com/AbdulRahman-Whale/TrackBits-Releases/releases/tag/v1.0.6)** *(Latest)* | 2026-11-27 | [`TrackBits_Setup_1.0.6.exe`](https://github.com/AbdulRahman-Whale/TrackBits-Releases/releases/download/v1.0.6/TrackBits_Setup_1.0.6.exe) | 59.96 MB | `f4bfbc8a72476d52f0835d9405f5f287738b2df6cf294f14535191e41812a0e9` |

<details>
<summary><strong>Previous Releases</strong></summary>

| Version | Date | Installer | Size | SHA-256 |
| :--- | :--- | :--- | :--- | :--- |
| [v1.0.5](https://github.com/AbdulRahman-Whale/TrackBits-Releases/releases/tag/v1.0.5) | 2026-11-22 | `TrackBits_Setup_1.0.5.exe` | 59.87 MB | `49e0e74a27f5f399cebd8e97f5312541505b29cc9c7b43d09d2c8b3c153defd9` |
| [v1.0.4](https://github.com/AbdulRahman-Whale/TrackBits-Releases/releases/tag/v1.0.4) | 2026-11-02 | `TrackBits_Setup_1.0.4.exe` | 60.40 MB | `6674a727d34b463f20a9a3e76d8edd07144d1be6463d925c704de84b0e7c6f5a` |
| [v1.0.3](https://github.com/AbdulRahman-Whale/TrackBits-Releases/releases/tag/v1.0.3) | 2026-09-30 | `TrackBits_Setup_1.0.3.exe` | 60.30 MB | `af4ebd55df3a7bbbf34c735c25c22de6573122e07fa585ebf685f8439fc0e5c4` |
| [v1.0.2](https://github.com/AbdulRahman-Whale/TrackBits-Releases/releases/tag/v1.0.2) | 2026-09-20 | `TrackBits_Setup_1.0.2.exe` | 60.29 MB | `9d687d6e716186e590184e6b0f6b5b80b863752953e71fc1d82efdce6b7bfffc` |
| [v1.0.1](https://github.com/AbdulRahman-Whale/TrackBits-Releases/releases/tag/v1.0.1) | 2026-09-13 | `TrackBits_Setup_1.0.1.exe` | 60.30 MB | `66f3819e22160a09a3332a36a2fdc0cd23154f450a15d56ac5413336ee66edc6` |
| [v1.0.0](https://github.com/AbdulRahman-Whale/TrackBits-Releases/releases/tag/v1.0.0) | 2026-09-10 | `TrackBits_Setup_1.0.0.exe` | 60.33 MB | `545c38662cae1ad348b79eba66476bc5d9a175e163dda90b498969e482f3892c` |

</details>

### Verify Installer Integrity (Optional)

Before running the installer, you can verify its SHA-256 hash in PowerShell:

```powershell
Get-FileHash .\TrackBits_Setup_1.0.6.exe -Algorithm SHA256
```

The output should match:

```text
F4BFBC8A72476D52F0835D9405F5F287738B2DF6CF294F14535191E41812A0E9
```

---

## Features

### Monitoring & Accurate Measurement
- **Live Speed Dashboard:** Real-time download/upload rates (Mbps), live speed history graph, built-in speed test, active network status, and IP address display.
- **External vs. LAN Separation:** Counts real external internet traffic separately from local network (LAN) transfers, with proper handling for VPN tunnels and carrier-grade NAT (CGNAT).
- **Per-Network Identification:** Tracks each network by its modem MAC address, not just its SSID name.
- **30-Day First-Start Backfill:** Imports existing Windows network counters on first launch instead of starting from `0 GB`.
- **Per-Application Usage:** Breaks down bandwidth by app (matching Windows Settings numbers), refreshes every 70 seconds, and transparently notes unattributed system usage.
- **Background Worker Service:** Keeps measuring even when the main window is closed and syncs exact totals every 5 minutes.

### Shared Billing & Reports
- **Custom Date-Range Reports:** Inspect daily external usage for any specific network and `From` / `To` period.
- **Smart Cost Calculation (EGP):** Compute total cost, each member's share, **Must Pay** / **Must Get** balances, and over-limit charges.
- **Major Egyptian ISP Support:** Built-in provider profiles for **WE / Telecom Egypt**, **Orange**, **Vodafone**, **E&**, **Noor**, and **Other**.

### Network Admin Controls
- **One Admin Per Network:** Claim or release admin access for a network using the network password — no conflicting admins.
- **Member Visibility:** Load and inspect every TrackBits user connected to your managed network.
- **Date-Range Limits & Auto-Block:** Set a combined **Limit + Block (GB)** over a `From` / `To` period (with confirmation dialog). When a member reaches their limit during that period, TrackBits automatically blocks internet access on their device and unblocks them when the period ends or the limit changes.
- **Manual Controls:** Instantly **Block**, **Unblock**, **Unblock All**, or **Reset Today** from anywhere.

### AI Assistant & Experience
- **AI Network Assistant:** Ask natural-language questions about your own network usage data inside the app.
- **Two Visual Styles × Dark & Light Modes:** Switch live between **Coral** (modern coral & teal) and **Classic** (deep slate & cyan), each with **Dark** and **Light** modes.
- **Full English & Arabic (RTL):** Switch languages instantly with native right-to-left layout and localized dialogs.
- **Built-in Auto-Updater:** Checks this repository for new releases and installs updates directly from the app.

### Security & Tamper Protection
- **Single-Device Licensing:** Serial-number sign-in bound to one device per license.
- **Encrypted Local Storage:** Local SQLite database encrypted with SQLCipher.
- **Tamper-Protected Installation:** Locked installation folder with SHA-256 file integrity verification.
- **Trusted Clock:** NTP-anchored time (Cairo timezone) prevents PC clock changes from shifting usage across days.

---

## Screenshots

<p align="center">
  <img src="assets/screenshots/dashboard-coral-dark.png" alt="TrackBits Dashboard - Coral Dark" width="90%" />
  <br />
  <em>Live Network Speed Dashboard — Coral Dark theme (English)</em>
</p>

| Classic Dark | Coral Light |
| :---: | :---: |
| <img src="assets/screenshots/dashboard-classic-dark.png" alt="Dashboard Classic Dark" /> | <img src="assets/screenshots/dashboard-coral-light.png" alt="Dashboard Coral Light" /> |

| Arabic (RTL) — Coral Light | WiFi & Per-App Usage |
| :---: | :---: |
| <img src="assets/screenshots/dashboard-arabic-rtl.png" alt="Dashboard Arabic RTL" /> | <img src="assets/screenshots/wifi-usage.png" alt="WiFi and App Usage" /> |

| Network Configuration (ISP) | Custom Usage Reports |
| :---: | :---: |
| <img src="assets/screenshots/set-data.png" alt="Network Configuration" /> | <img src="assets/screenshots/custom-usage.png" alt="Custom Usage Reports" /> |

| Cost Calculator (EGP) | AI Network Assistant |
| :---: | :---: |
| <img src="assets/screenshots/display-cost.png" alt="Display Cost Calculator" /> | <img src="assets/screenshots/ai-assistant.png" alt="AI Network Assistant" /> |

<p align="center">
  <img src="assets/screenshots/admin-access.png" alt="Admin Access" width="80%" />
  <br />
  <em>Admin Access — claim or remove network admin rights using the network password</em>
</p>

<p align="center">
  <sub><em>Note: Screenshots were captured on Windows from the v1.0.7 preview UI (network SSID and local IP blurred for privacy). The latest published release is v1.0.6.</em></sub>
</p>

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit / `x64`)
- **Permissions:** Administrator privileges (required to install the background monitoring service and enforce admin limits)
- **Internet Connection:** Required for activation, usage syncing, AI Assistant, and updates (local tracking keeps recording offline)
- **Disk Space:** ~60 MB installer download

---

## Installation & Windows SmartScreen

Because TrackBits is independently published without an expensive EV code-signing certificate, **Windows Defender SmartScreen** may show an *"Unknown app"* warning on first launch. This is standard Windows behavior for unsigned independent installers.

### Option 1: Bypass the SmartScreen prompt
1. Run `TrackBits_Setup_1.0.6.exe`.
2. When **"Windows protected your PC"** appears, click **More info**.
3. Click **Run anyway** to launch the installer.

### Option 2: Unblock the installer first
If **Run anyway** does not appear:
1. Right-click `TrackBits_Setup_1.0.6.exe` and select **Properties**.
2. Under the **General** tab, check **Unblock** next to the Security notice at the bottom.
3. Click **OK**, then run the installer as usual.

### Getting Started
1. Install TrackBits and let it finish setting up its background service.
2. Open TrackBits and sign in with your **Name** and **Serial Number** (one device per license).
   - Need a serial number? Follow the activation and wallet instructions displayed right on the **Login** screen.
3. Go to **Set Data** to select your ISP (`WE`, `Orange`, `Vodafone`, `E&`, `Noor`, or `Other`).
4. Track live speed on **Dashboard**, per-app usage on **WiFi Usage**, date-range reports on **Custom Usage**, and shared bills on **Display Cost**.
5. *(Optional)* Claim network management in **Upgrade** using your network password to manage members and set limits in **Users**.

---

## FAQ

<details>
<summary><strong>Does TrackBits still measure data if I close the window?</strong></summary>
Yes. TrackBits installs a background worker service that keeps measuring usage and syncing periodically even when the main window is closed.
</details>

<details>
<summary><strong>How do updates work?</strong></summary>
TrackBits automatically checks this repository's Releases page. When a newer version is available, an in-app update window lets you download and install it.
</details>

<details>
<summary><strong>Can I use the same serial number on two computers?</strong></summary>
No. Each serial license is bound to a single device.
</details>

<details>
<summary><strong>Does admin blocking modify my Wi-Fi router?</strong></summary>
No. Blocking works on the member's own Windows device when they reach their assigned limit (or are blocked manually by the network admin). It does not change router settings.
</details>

<details>
<summary><strong>Are the WiFi Usage numbers accurate?</strong></summary>
Yes. The WiFi Usage page pulls directly from Windows network usage counters (the same source as Windows Settings) and clearly notes any traffic Windows does not attribute to a specific app.
</details>

---

## Issues & Support

Found a bug or have a question? Please open an issue on the [Issues tab](https://github.com/AbdulRahman-Whale/TrackBits-Releases/issues) with your Windows version, TrackBits version, and steps to reproduce.

## Credits

Developed by **AbdulRahman Mohamed** ([@AbdulRahman-Whale](https://github.com/AbdulRahman-Whale)), **Ahmed Ashraf**, **Ahmed Essam**, and **Mohammed Mustafa**.

## License

This releases repository includes the [Apache License 2.0](LICENSE). Note that TrackBits itself is distributed here as compiled, licensed executables rather than source code.

---
---

<div dir="rtl" id="-النسخة-العربية">

<h1 align="center">
  TrackBits — تتبّع استهلاك الإنترنت بذكاء
</h1>

<p align="center">
  <strong>اعرف أين تذهب كل جيجا — وكم يدفع كل فرد بعدل وشفافية.</strong>
</p>

<p align="center">
  تطبيق سطح مكتب لنظام ويندوز لمراقبة استهلاك الشبكة وإدارة الباقة المشتركة، مع تتبع استهلاك كل تطبيق، وحساب التكلفة بالجنيه المصري، وحدود تلقائية للمسؤول، ومساعد ذكي مدمج.
</p>

<p align="center">
  <a href="https://github.com/AbdulRahman-Whale/TrackBits-Releases/releases/latest"><strong>⬇ تحميل أحدث إصدار (v1.0.6)</strong></a>
</p>

---

## عن TrackBits

عندما يشترك أكثر من شخص في نفس شبكة الواي فاي — في السكن المشترك أو المنزل أو بين الأصدقاء — يعرض الراوتر وشركة الإنترنت **إجمالياً واحداً فقط**. وهنا يأتي دور **TrackBits**.

يُعد مستودع **TrackBits-Releases** المكان الرسمي لتحميل ملفات التثبيت والتحديثات التلقائية لبرنامج **TrackBits**. يعمل البرنامج بهدوء في الخلفية، ويحسب الاستهلاك الخارجي الحقيقي لكل شبكة ولكل تطبيق، ويحسب نصيب كل مستخدم بالجنيه المصري، كما يمنح مسؤول الشبكة أدوات فعلية لتحديد حدود الاستهلاك وتطبيق الحظر التلقائي.

---

## التحميل

| الإصدار | التاريخ | ملف التثبيت | الحجم | SHA-256 |
| :--- | :--- | :--- | :--- | :--- |
| **[v1.0.6](https://github.com/AbdulRahman-Whale/TrackBits-Releases/releases/tag/v1.0.6)** *(الأحدث)* | 2026-11-27 | `TrackBits_Setup_1.0.6.exe` | 59.96 MB | `f4bfbc8a72476d52f0835d9405f5f287738b2df6cf294f14535191e41812a0e9` |

للتحقق من سلامة ملف التثبيت عبر PowerShell قبل التشغيل:

<div dir="ltr">

```powershell
Get-FileHash .\TrackBits_Setup_1.0.6.exe -Algorithm SHA256
```

</div>

---

## أهم المميزات

### المراقبة والدقة في القياس
- **لوحة سرعة مباشرة:** متابعة سرعة التحميل والرفع لحظياً (Mbps)، مع رسم بياني لسجل السرعة، واختبار سرعة مدمج، وعرض الشبكة وعنوان IP.
- **فصل الإنترنت الخارجي عن الشبكة المحلية (LAN):** يحسب الاستهلاك الحقيقي للإنترنت فقط مع التعامل الصحيح مع VPN وCGNAT.
- **تحديد كل شبكة بذكاء:** يتم التمييز بين الشبكات عبر عنوان MAC الخاص بالمودم وليس اسم الشبكة فقط.
- **استرجاع آخر 30 يوماً عند أول تشغيل:** يستورد عدادات ويندوز مباشرةً بدلاً من البدء من الصفر.
- **استهلاك كل تطبيق:** يعرض استهلاك البرامج بنفس أرقام إعدادات ويندوز، ويتحدث تلقائياً كل 70 ثانية، ويوضح أي بيانات لا ينسبها ويندوز لتطبيق محدد.
- **خدمة خلفية مستمرة:** يستمر القياس حتى بعد إغلاق النافذة الرئيسية وتتم المزامنة كل 5 دقائق.

### حساب التكلفة والتقارير
- **تقارير استهلاك مخصصة:** اعرض الاستهلاك اليومي الخارجي لأي شبكة وفترة زمنية (`من` / `إلى`).
- **حساب التكلفة بالجنيه المصري (EGP):** معرفة الإجمالي، والنصيب، وما يجب دفعه أو استحقاقه، وتكلفة تجاوز الحد.
- **دعم كبرى شركات الإنترنت في مصر:** **WE / تليكوم مصر**، **أورانج**، **فودافون**، **اتصالات (E&)**، **نور**، بالإضافة إلى خيار **Other**.

### صلاحيات مسؤول الشبكة
- **مسؤول واحد لكل شبكة:** أخذ أو إزالة صلاحية المسؤول باستخدام كلمة مرور الشبكة لمنع أي تعارض.
- **متابعة جميع الأعضاء:** استعراض المستخدمين المرتبطين بالشبكة التي تديرها.
- **الحد والحظر التلقائي لفترة محددة:** تعيين حد استهلاك بالجيجا لفترة (`من` / `إلى`) مع رسالة تأكيد. عند وصول المستخدم إلى الحد خلال الفترة يُحظر تلقائياً، ويُرفع الحظر عند انتهاء الفترة أو تعديل الحد.
- **تحكم يدوي فوري:** إمكانية **حظر** أو **إلغاء الحظر** لمستخدم محدد أو للجميع، بالإضافة إلى **إعادة تعيين اليوم**.

### المساعد الذكي وتجربة الاستخدام
- **المساعد الذكي (AI Assistant):** اسأل عن بيانات شبكتك باللغة الطبيعية داخل التطبيق.
- **مظهران × الوضع الداكن والفاتح:** بدّل فوراً بين **كورال (Coral)** و**الكلاسيكي (Classic)** مع دعم الوضعين الداكن والفاتح.
- **دعم كامل للعربية (RTL) والإنجليزية:** واجهة عربية أصيلة من اليمين إلى اليسار مع تنبيهات مترجمة بالكامل.
- **تحديث تلقائي مدمج:** يفحص المستودع الرسمي تلقائياً ويثبت التحديثات الجديدة من داخل البرنامج.

### الأمان والحماية
- **ترخيص مرتبط بجهاز واحد:** تسجيل دخول بالاسم والرقم التسلسلي لجهاز واحد لكل ترخيص.
- **قاعدة بيانات محلية مشفرة:** حفظ السجلات باستخدام SQLite مع SQLCipher.
- **حماية ملفات التثبيت:** مجلد تثبيت محمي مع التحقق من سلامة الملفات عبر SHA-256.
- **توقيت موثوق (NTP):** الاعتماد على وقت موثوق لمنع التلاعب بتاريخ الجهاز.

---

## متطلبات التشغيل

- **نظام التشغيل:** Windows 10 أو Windows 11 (نواة 64 بت / `x64`).
- **الصلاحيات:** صلاحيات المسؤول (Administrator) مطلوبة أثناء التثبيت لتشغيل الخدمة الخلفية وتطبيق حدود الإدارة.
- **الاتصال بالإنترنت:** مطلوب لتفعيل الترخيص، ومزامنة البيانات، والمساعد الذكي، والتحديثات (بينما يستمر القياس المحلي بدون إنترنت).
- **المساحة:** حوالي 60 ميجابايت لملف التثبيت.

---

## التثبيت وتجاوز تنبيه Windows SmartScreen

بما أن **TrackBits** مشروع مستقل لا يستخدم شهادة توثيق رقمية مدفوعة (EV Code Signing)، فقد يعرض **Windows Defender SmartScreen** تنبيهاً بأن التطبيق «غير معروف» عند التشغيل الأول. هذا إجراء اعتيادي من ويندوز مع البرامج المستقلة الجديدة.

### الطريقة الأولى: تخطي التنبيه مباشرة
1. شغّل ملف `TrackBits_Setup_1.0.6.exe`.
2. عند ظهور شاشة **"Windows protected your PC"**، اضغط على **More info** (مزيد من المعلومات).
3. اضغط على زر **Run anyway** (تشغيل على أي حال) لبدء التثبيت.

### الطريقة الثانية: إلغاء حظر الملف قبل التشغيل
إذا لم يظهر زر **Run anyway**:
1. اضغط بزر الفأرة الأيمن على ملف `TrackBits_Setup_1.0.6.exe` واختر **Properties** (الخصائص).
2. من تبويب **General** (عام)، فعّل خيار **Unblock** (إلغاء الحظر) بجانب رسالة الأمان.
3. اضغط **OK** (موافق)، ثم شغّل ملف التثبيت بشكل طبيعي.

### البدء السريع
1. ثبّت البرنامج واتركه ينتهي من إعداد الخدمة الخلفية.
2. افتح **TrackBits** وسجّل دخولك باستخدام **الاسم** و**الرقم التسلسلي** (جهاز واحد لكل ترخيص).
   - للحصول على رقم تسلسلي، اتبع تعليمات الاشتراك والمحفظة الظاهرة في شاشة تسجيل الدخول داخل التطبيق.
3. من صفحة **إعداد البيانات**، اختر مزود الخدمة الخاص بشبكتك.
4. تابع السرعة من **لوحة المعلومات**، واستهلاك التطبيقات من **استهلاك الشبكة**، والتكاليف من **حساب التكلفة**.
5. *(اختياري)* فعّل صلاحية المسؤول من صفحة **صلاحيات** لإدارة الأعضاء وتحديد الحدود في صفحة **المستخدمون**.

---

## الأسئلة الشائعة

<details>
<summary><strong>هل يستمر TrackBits في قياس الاستهلاك بعد إغلاق النافذة؟</strong></summary>
نعم. يثبّت البرنامج خدمة خلفية تستمر في القياس والمزامنة الدورية حتى بعد إغلاق الواجهة الرئيسية.
</details>

<details>
<summary><strong>هل يغيّر الحظر إعدادات الراوتر؟</strong></summary>
لا. يعمل الحظر على جهاز العضو نفسه عند بلوغ الحد المحدد أو عند الحظر اليدوي من مسؤول الشبكة، ولا يتدخل في إعدادات الراوتر.
</details>

<details>
<summary><strong>هل يمكن استخدام نفس الرقم التسلسلي على أكثر من جهاز؟</strong></summary>
لا. كل رقم تسلسلي مرتبط بجهاز واحد فقط.
</details>

---

## الدعم والبلاغات

إذا واجهت أي مشكلة أو لديك اقتراح، يرجى فتح بلاغ جديد في صفحة [Issues](https://github.com/AbdulRahman-Whale/TrackBits-Releases/issues) مع ذكر إصدار ويندوز وإصدار TrackBits وخطوات تكرار المشكلة.

</div>
