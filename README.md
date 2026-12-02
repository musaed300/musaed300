# مساعد الشمري · Musaad Alshammari

🇸🇦 من السعودية. أبني أدوات ذكاء اصطناعي تخدم العربي، وأتعلّم أمن تطبيقات الويب بحل تحديات CTF.

Saudi Arabia · Building Arabic-first AI tools · Web security & CTF

---

## 🚀 المشاريع · Projects

### [dovmem](https://dovmem.com/?ref=github): ذاكرة دائمة لمحادثاتك مع الذكاء الاصطناعي

- يحفظ محادثات ChatGPT وClaude وGemini وClaude Code في أرشيف على جهازك، مع بحث عربي، و«كمّل من هنا»، وحزمة تسليم تكمّل فيها بأي محادثة جديدة.
- [إضافة متصفح منشورة في متجر Microsoft Edge](https://microsoftedge.microsoft.com/addons/detail/jedepakffaegldicfdkgdpobefhkpfjn): تعدّل اتجاه العربي في ChatGPT وClaude وGemini، وتحفظ المحادثات في dovmem. وتشتغل كمان على Edge للأندرويد.
- dovmem Pro: «اسأل ذاكرتك» و«اشرح لي» بالذكاء الاصطناعي، مع تراخيص ودفع عبر Lemon Squeezy.
- البنية: Python، وCloudflare Workers + Pages + D1، وإضافة Manifest V3، ونواة iOS بـ Swift.

*A local-first archive for your AI chats (ChatGPT, Claude, Gemini, Claude Code) with Arabic search, a "pick up where you left off" view, a published Microsoft Edge add-on that fixes Arabic text direction, and an AI Pro tier.*

### [arabic-search-lite](https://github.com/musaed300/arabic-search-lite)

توحيد النص العربي للبحث (الهمزات، التاء المربوطة، التشكيل…) بـ Python وJavaScript، مفتوح المصدر برخصة MIT.

*Free Arabic text normalizer for search (Python + JavaScript, MIT).*

### [hermes3-deploy](https://github.com/musaed300/hermes3-deploy)

ملفات نشر واجهة دردشة Hermes 3.

---

## 🛡️ الأمن السيبراني · Security

صائد ثغرات ولاعب CTF. أركّز على أمن تطبيقات الويب والهندسة العكسية، وأبني أدواتي بنفسي.

*Bug bounty hunter and CTF player focused on web application security and reverse engineering.*

### 🎯 المنصات · Platforms

- **HackerOne:** [musaed300](https://hackerone.com/musaed300)
- **ثغرات · Thaghrat** (منصة المكافآت السعودية)
- **FlagYard / طويق · Tuwaiq:** `musaed300`

### 🐞 تقاريري في HackerOne · Bug bounty reports

- **5 تقارير** لبرامج عامة من أغسطس 2026، في الويب وتطبيقات أندرويد والبنية السحابية.
- **مواضيعها:** الاستحواذ على نطاقات فرعية (Subdomain takeover)، وSSRF، والمصادقة في روابط تطبيق أندرويد (deep links)، ومكوّنات أندرويد المكشوفة (exported activities)، وتسريب ترويسات داخلية.
- **النتيجة لين الحين:** تقريرين مكررين (Duplicate: أحد سبقني بنفس الثغرة)، و3 Informative. الهدف الجاي أول تقرير مقبول.

5 reports to public programs since Aug 2026 (web, Android, cloud): subdomain takeover, SSRF, Android deep-link auth, exported components, header leakage. So far: 2 duplicates, 3 informative.

### 🏁 تحديات حليتها · Solved challenges

| التحدي | المنصة | المسار | الصعوبة | النقاط |
|---|---|---|---|---|
| NOSJ | طويق · SAFCSP | Web | جنوني · Insane | 400 |
| ViewOnce | FlagYard · طويق | Web | صعب · Hard | 270 |
| Radiant Seal | FlagYard | Reversing | سهل · Easy | 100 |

### 🧠 تقنيات طبّقتها · Techniques

- **Web:** Blind SQL injection عبر قنوات جانبية (side channels)، وتجاوز التحقق بفروقات تحليل JSON بين الطبقات (parser differentials)، واختبار رفع الملفات وPath traversal وIDOR.
- **التشفير · Crypto:** استرجاع حالة مولّد الأرقام العشوائية MT19937 من مخرجاته، وتحليل RC4.
- **الهندسة العكسية · Reversing:** فك تغليف البرامج المضغوطة (packed binaries) بمحاكاة المعالج عبر Unicorn، وتحليل منطق التحقق.

### 📜 الشهادات والإنجازات · Certificates & achievements

- **مبادئ التشفير** · Principles of Cryptography: شهادة إتمام من أكاديمية طويق (منصة سطر)، مايو 2026.
- **Python 101:** شهادة إتمام من أكاديمية طويق (منصة سطر)، مايو 2026.
- **وسام Python، المستوى الأول:** من تحديات كودرهب في طويق، نوفمبر 2026.
- [ملفي العام في أكاديمية طويق](https://profile.tuwaiq.edu.sa/musaed300/public/overview)

### 🔬 المجالات · Focus areas

- **أمن تطبيقات الويب · Web application security:** حقن، وتجاوز التحقق، ومنطق الأعمال، والـ APIs.
- **أمن تطبيقات الجوال · Mobile (Android):** اعتراض الاتصالات وتحليل التطبيقات على محاكي أندرويد بصلاحيات root.
- **الشبكات اللاسلكية · Wireless:** مختبر Wi-Fi خاص للتجارب.
- **الهندسة العكسية · Reverse engineering.**

### 🧰 أدواتي · Toolkit

Burp Suite · Frida · mitmproxy · Android rooted emulator (rootAVD) · Unicorn · Python

### 🤖 منظومتي · My AI security lab

مساعد اختبار اختراق خاص مبني على Open WebUI ونماذج ذكاء اصطناعي محلية، أستخدمه في الاستطلاع (recon) وتحليل التحديات وتجميع خبرتي منها.

*A private pentesting assistant built on Open WebUI with local AI models, used for recon and challenge analysis.*

### 🔐 الأمان في مشاريعي · Security by design (dovmem)

- فحص المحادثات عن مفاتيح وكلمات مرور مسرّبة، بدون عرض القيمة نفسها.
- أرشيف مربوط بسلسلة بصمات (hash chain) يكشف أي تعديل على سجل قديم.
- واجهة محلية مربوطة بالجهاز ومحمية برمز دخول، وحماية CSRF وحدود للمحاولات (rate limiting) على الـ API.
- سياسة CSP بـ nonce، وعرض النصوص بدون innerHTML.
- إحصائيات بدون تتبّع: لا IP ولا كوكيز ولا معرّف ثابت للزائر.

---

## 🧰 الأدوات · Stack

Python · JavaScript · Cloudflare (Workers, Pages, D1) · Browser extensions (MV3) · Swift · SQLite · Claude Code

## 📫 تواصل · Contact

[dovmem.com](https://dovmem.com/?ref=github) · support@dovmem.com
