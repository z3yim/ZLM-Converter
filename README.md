<div align="center">

<img src="docs/screenshots/app-icon.png" width="112" alt="ZLM Converter icon">

# ZLM Converter

**Any audio or video file to WAV, MP3 or AAC, on your PC.**

<p dir="rtl" lang="ar"><b>حوّل أي ملف صوت أو فيديو إلى WAV أو MP3 أو AAC على جهازك.</b></p>

[![Version](https://img.shields.io/github/v/release/z3yim/ZLM-Converter?style=flat-square&label=version&color=0E7C86)](https://github.com/z3yim/ZLM-Converter/releases/latest)
[![License](https://img.shields.io/badge/license-©_ZLM_Software-555555?style=flat-square)](legal/en/TERMS_OF_USE.md)
[![Windows](https://img.shields.io/badge/Windows-11_x64-0078D4?style=flat-square&logo=windows&logoColor=white)](#requirements)
[![Updates](https://img.shields.io/badge/updates-signed_%2B_SHA--256-2EA44F?style=flat-square)](#security)

[![Download](https://img.shields.io/badge/⬇_Download_for_Windows-1.0.2-0E7C86?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/z3yim/ZLM-Converter/releases/download/v1.0.2/ZLM-Converter-Setup-1.0.2.exe)
[![Get it from Microsoft Store](https://img.shields.io/badge/⬇_Get_it_from-Microsoft_Store-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://apps.microsoft.com/detail/9MTPNP3563KF)

[English](#english) · [العربية](#arabic) · [Security](#security)

</div>

![ZLM Converter converting ten files](docs/screenshots/halo-converting-en.png)

---

<a id="english"></a>
## English

### Overview
ZLM Converter turns audio files, and the sound of video files, into WAV, MP3 or AAC. It works entirely on your PC, never changes the original, and is free: no price, no ads, no subscriptions, no account and no telemetry.

### Features
| Feature | What it does |
|---|---|
| Three formats | WAV, uncompressed at the precision of the source. MP3 at 320 kbps. AAC-LC at high quality in an M4A file. |
| Copies when it can | MP3 to MP3 and AAC to AAC are copied without re-encoding, so nothing is lost. |
| Wide input support | Reads what FFmpeg can decode, and recognises a file by its content, not by its name. |
| Originals stay | Each result is saved beside the original as `ZLM_<name>`. Nothing is replaced: a taken name gets a number. |
| Right-click menu | Select files or folders in Explorer, choose **ZLM Converter**, then a format. |
| Many files at once | Progress, time left, cancel one or all, and a clear reason for any file that could not be converted. |
| Two designs | Sonic Halo and Obsidian, each light and dark. Switch at any time, even during a conversion. |
| Arabic and English | Full right-to-left Arabic and English interface. |
| Signed updates | Looks for updates once a day (you can turn this off). It installs only when you choose to, and only an update signed by ZLM Software. |

### Screenshots
| English | العربية |
|---|---|
| ![Sonic Halo](docs/screenshots/halo-home-en.png)<br>Sonic Halo | ![تصميم Sonic Halo](docs/screenshots/halo-ready-ar.png)<br>تصميم Sonic Halo |
| ![Obsidian](docs/screenshots/obsidian-home-en.png)<br>Obsidian | ![تصميم Obsidian](docs/screenshots/obsidian-done-ar.png)<br>تصميم Obsidian |
| ![Settings in Sonic Halo](docs/screenshots/settings-en.png)<br>Settings, Sonic Halo | ![الواجهة الرئيسية، المظهر النهاري](docs/screenshots/halo-home-ar.png)<br>الواجهة الرئيسية، المظهر النهاري |
| ![Quick window after a right-click](docs/screenshots/quick-en.png)<br>Quick window after a right-click | ![النافذة السريعة](docs/screenshots/quick-ar.png)<br>النافذة السريعة بعد كليك يمين |

### ⬇️ Install (new users)
1. Download [ZLM-Converter-Setup-1.0.2.exe](https://github.com/z3yim/ZLM-Converter/releases/download/v1.0.2/ZLM-Converter-Setup-1.0.2.exe).
2. Run it and choose **Install**. It installs for your Windows account only and needs no administrator rights.
3. Open ZLM Converter from the Start menu, or right-click files and choose **Show more options → ZLM Converter**.

> [!NOTE]
> The installer has no code-signing certificate, so Windows SmartScreen may show "Windows protected your PC". Check the SHA-256 first, as described under [Security](#security). For the same reason this edition's right-click entry is under **Show more options** (shortcut: hold Shift while you right-click): Windows 11 shows only apps with a trusted signature in its first menu. It is the only difference in use between this edition and the one for the Microsoft Store, which is in the first menu.

### 🔄 Update (existing users)
ZLM Converter looks for a new version once a day when you open it, or when you press **Check now** in Settings. Press **Install** to download it. It runs only if its ZLM signature and SHA-256 match, keeps your settings and opens again. If anything fails, the previous version is restored. You can also run the new setup over the installed version.

### Two editions, one program
| | GitHub | [Microsoft Store](https://apps.microsoft.com/detail/9MTPNP3563KF) |
|---|---|---|
| Version, engine, features, designs | The same | The same |
| Windows 11 right-click menu | Under **Show more options** | In the first menu |
| Updates | By the app: signed, checked once a day | By the Microsoft Store |
| Signature | None; check the SHA-256 | Signed by the Microsoft Store |

One edition is enough. If both are installed they do not disturb each other, and the right-click menu shows one entry.

<a id="requirements"></a>
### 📋 Requirements
| | |
|---|---|
| System | Windows 11, 64-bit (x64). Not tested on Windows 10. |
| Disk space | About 180 MB |
| Rights | A normal user account; no administrator rights |
| Internet | Only to check for and download updates |

### Privacy
Your files are converted on your PC and never sent anywhere. ZLM Converter connects to the internet only to check for and download its own updates from GitHub, and you can turn the daily check off. Read the full [privacy policy](legal/en/PRIVACY_POLICY.md), also online at [z3yim.github.io/zlm-converter/privacy-policy.html](https://z3yim.github.io/zlm-converter/privacy-policy.html).

### Legal disclaimer
ZLM Converter is provided "as is", without warranties, to the extent the law allows. MP3 and AAC are lossy formats, and converting to WAV does not bring back detail that was already lost. Listen to important results before you delete an original yourself, and convert only files you have the right to copy. Protected (DRM) files are not converted. Read the full [Disclaimer](legal/en/DISCLAIMER.md).

### ⚖️ License and credits
ZLM Converter is free: no price, no ads, no subscriptions. Copyright © 2026 ZLM Software. Use is governed by the [Terms of Use](legal/en/TERMS_OF_USE.md).

Conversion is done by [FFmpeg](https://ffmpeg.org), an unmodified build under the GNU LGPL version 3 or later, installed as separate programs and libraries that you may replace. Its complete source code, with that of every library in it, is the file `ffmpeg-source-n9.1-54-gc04ebf51dc.zip` on the [release page](https://github.com/z3yim/ZLM-Converter/releases/latest). All components are listed in [Third-party licences](legal/en/THIRD_PARTY_LICENSES.md) and [Credits](legal/en/CREDITS.md). ZLM Software claims no ownership of third-party components.

---

<div dir="rtl" lang="ar">

<h2 id="arabic">العربية</h2>

### نظرة عامة
يحوّل ZLM Converter ملفات الصوت، وصوت ملفات الفيديو، إلى WAV أو MP3 أو AAC. يعمل بالكامل على جهازك، ولا يغيّر الملف الأصلي أبداً، وهو مجاني: بلا سعر ولا إعلانات ولا اشتراكات ولا حساب ولا قياس عن بُعد.

### المميزات
| الميزة | ماذا تفعل |
|---|---|
| ثلاث صيغ | صيغة WAV غير مضغوطة بدقة المصدر، وصيغة MP3 بجودة 320 kbps، وصيغة AAC-LC عالية الجودة في ملف M4A. |
| نسخ دون فقد | التحويل من MP3 إلى MP3 ومن AAC إلى AAC نسخ للصوت كما هو دون إعادة ترميز. |
| دعم واسع للملفات | يقرأ ما يستطيع FFmpeg فك ترميزه، ويتعرّف على الملف من محتواه لا من اسمه. |
| الأصل يبقى | تُحفظ كل نتيجة بجانب الأصل باسم يبدأ بـ `ZLM_`. لا يُستبدل أي ملف، والاسم المأخوذ يُضاف إليه رقم. |
| قائمة كليك يمين | حدّد ملفات أو مجلدات في المستكشف، واختر **ZLM Converter** ثم الصيغة. |
| ملفات كثيرة معاً | النسبة والوقت المتبقي، وإلغاء ملف واحد أو الكل، وسبب واضح لأي ملف تعذّر تحويله. |
| تصميمان | تصميما Sonic Halo وObsidian، ولكل منهما مظهر ليلي ونهاري. بدّل بينهما في أي وقت، حتى أثناء التحويل. |
| عربي وإنجليزي | واجهة عربية كاملة من اليمين إلى اليسار وواجهة إنجليزية. |
| تحديثات موقّعة | يبحث عن التحديثات مرة يومياً (ويمكنك إيقاف ذلك)، ولا يثبّت إلا باختيارك، ولا يقبل إلا تحديثاً موقّعاً من ZLM Software. |

### الصور
الصور في جدول القسم الإنجليزي أعلاه، بالعربية والإنجليزية جنباً إلى جنب.

### ⬇️ التثبيت للمستخدم الجديد
1. نزّل [ZLM-Converter-Setup-1.0.2.exe](https://github.com/z3yim/ZLM-Converter/releases/download/v1.0.2/ZLM-Converter-Setup-1.0.2.exe).
2. شغّله واختر **تثبيت**. يُثبَّت لحسابك في Windows فقط، ولا يحتاج صلاحيات المسؤول.
3. افتح ZLM Converter من قائمة ابدأ، أو انقر بزر الفأرة الأيمن على الملفات واختر **إظهار المزيد من الخيارات ← ZLM Converter**.

> **ملاحظة:** المثبت بلا شهادة توقيع برمجي، لذلك قد يعرض Windows SmartScreen رسالة "حمى Windows جهاز الكمبيوتر". تحقّق أولاً من بصمة SHA-256 كما في قسم [الأمان](#security). ولهذا السبب نفسه يظهر التطبيق في هذه النسخة ضمن **إظهار المزيد من الخيارات** (الاختصار: اضغط Shift مع النقر الأيمن)، فالقائمة الأولى في Windows 11 لا تعرض إلا التطبيقات ذات التوقيع الموثوق. وهذا هو الفرق الوحيد في الاستخدام بين هذه النسخة ونسخة Microsoft Store التي تظهر في القائمة الأولى.

### 🔄 التحديث للمستخدم الحالي
يبحث ZLM Converter عن إصدار جديد مرة يومياً عند فتحه، أو عندما تضغط **تحقّق الآن** في الإعدادات. اضغط **تثبيت** لتنزيله. لا يعمل التحديث إلا إذا طابق توقيع ZLM وبصمة SHA-256، وتبقى إعداداتك ثم يُفتح التطبيق من جديد. وإذا فشل أي شيء عاد الإصدار السابق. ويمكنك أيضاً تشغيل المثبت الجديد فوق الإصدار المثبت.

### نسختان لبرنامج واحد
| | GitHub | [Microsoft Store](https://apps.microsoft.com/detail/9MTPNP3563KF) |
|---|---|---|
| الإصدار والمحرك والميزات والتصاميم | نفسها | نفسها |
| قائمة كليك يمين في Windows 11 | ضمن **إظهار المزيد من الخيارات** | في القائمة الأولى |
| التحديثات | من التطبيق: موقّعة، والتحقق مرة يومياً | من Microsoft Store |
| التوقيع | لا يوجد؛ تحقّق من بصمة SHA-256 | موقّعة من Microsoft Store |

نسخة واحدة تكفي. وإذا ثُبّتت النسختان فلا تتعارضان، ويظهر في قائمة كليك يمين مدخل واحد.

### 📋 المتطلبات
| | |
|---|---|
| النظام | نظام Windows 11 بمعمارية 64 بت (x64). لم يُختبر على Windows 10. |
| المساحة | نحو 180 ميغابايت |
| الصلاحيات | حساب مستخدم عادي، دون صلاحيات المسؤول |
| الإنترنت | للتحقق من التحديثات وتنزيلها فقط |

### الخصوصية
تُحوَّل ملفاتك على جهازك ولا تُرسل إلى أي مكان. لا يتصل ZLM Converter بالإنترنت إلا للتحقق من تحديثاته وتنزيلها من GitHub، ويمكنك إيقاف التحقق اليومي. اقرأ [سياسة الخصوصية](legal/ar/PRIVACY_POLICY.md) كاملة، وهي أيضاً على [z3yim.github.io/zlm-converter/privacy-policy.html](https://z3yim.github.io/zlm-converter/privacy-policy.html#ar).

### إخلاء المسؤولية القانونية
يُقدَّم ZLM Converter "كما هو" دون ضمانات، في الحدود التي يسمح بها القانون. صيغتا MP3 وAAC تضغطان الصوت مع فقد، والتحويل إلى WAV لا يعيد ما فُقد سابقاً. استمع إلى النتائج المهمة قبل أن تحذف الأصل بنفسك، وحوّل فقط ما يحق لك نسخه. ولا تُحوَّل الملفات المحمية (DRM). اقرأ [إخلاء المسؤولية](legal/ar/DISCLAIMER.md) كاملاً.

### ⚖️ الترخيص والحقوق
التطبيق ZLM Converter مجاني: بلا سعر ولا إعلانات ولا اشتراكات. حقوق النشر © 2026 ZLM Software. يخضع الاستخدام لـ [شروط الاستخدام](legal/ar/TERMS_OF_USE.md).

يقوم بالتحويل [FFmpeg](https://ffmpeg.org) بنسخة غير معدّلة وفق رخصة GNU LGPL الإصدار 3 أو أحدث، ويُثبَّت كبرامج ومكتبات منفصلة يمكنك استبدالها. كوده المصدري الكامل مع كل مكتباته في الملف `ffmpeg-source-n9.1-54-gc04ebf51dc.zip` في [صفحة الإصدار](https://github.com/z3yim/ZLM-Converter/releases/latest). كل المكوّنات مذكورة في [تراخيص الأطراف الثالثة](legal/ar/THIRD_PARTY_LICENSES.md) و[الشكر والتقدير](legal/ar/CREDITS.md). لا تدّعي ZLM Software ملكية أي مكوّن من أطراف ثالثة.

</div>

---

<a id="security"></a>
## 🛡️ Security and verification

<div dir="rtl" lang="ar"><b>الأمان والتحقق:</b> كل تحديث موقّع بمفتاح ZLM Software، ولكل ملف بصمة SHA-256 منشورة في صفحة الإصدار.</div>

- **Signed updates:** every release has `ZLM-Converter-Setup-<version>.exe.zlmsig`, an ECDSA P-256 signature (key `zlm-update-2026-01`, app id `ZLM.Converter`) over the setup's SHA-256. The in-app updater runs nothing without a valid signature and never installs an older version.
- **Check a download yourself** in PowerShell; the result must equal the SHA-256 on the [release page](https://github.com/z3yim/ZLM-Converter/releases/latest):
  ```powershell
  Get-FileHash .\ZLM-Converter-Setup-1.0.2.exe -Algorithm SHA256
  ```
- **No telemetry, no uploads:** the only network use is the update check and download, over HTTPS to GitHub.
- **Report a vulnerability privately:** [security policy](https://github.com/z3yim/.github/blob/main/SECURITY.md).

© 2026 ZLM Software
