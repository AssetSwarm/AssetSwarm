<p align="center" dir="rtl" lang="fa">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="در Patreon از ما حمایت کنید"></a>
</p>

<p align="center" dir="rtl" lang="fa">
  <strong>⚡ راه‌اندازی سریع</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="rtl" lang="fa"><strong>این متن را در گفت‌وگو با عامل خود جای‌گذاری کنید</strong> · <a href="../AGENTS-INSTALL.md#windows">نصب در ویندوز</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
طبق این راهنما AssetSwarm را راه‌اندازی کن.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
پیوستن به شبکه و تأیید اشتراک‌گذاری با CC0 را به خودم بسپار.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="rtl" lang="fa"><strong>عامل هوش مصنوعی خود را به کتابخانهٔ مشترک منابع بازی متصل کنید. در زمان کمتر بازی‌های بهتری بسازید.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="rtl" href="../LANGUAGES.md">🌐 ۴۰ زبان</a>
</p>

<p dir="rtl" lang="fa">صحنه را برای عامل هوش مصنوعی خودتان توصیف کنید. عامل ابتدا کتابخانه را جست‌وجو می‌کند و موارد مناسب را دانلود می‌کند. اگر هنگام راه‌اندازی اشتراک‌گذاری خودکار را فعال کنید، دارایی‌های جدید و گراف‌های شیدر پشتیبانی‌شده‌ای که عامل می‌سازد و امکان انتشار آن‌ها تحت CC0 وجود دارد، بدون تأیید دوباره بارگذاری می‌شوند.</p>

<p dir="rtl" lang="fa"><strong>رایگان و بدون دعوت‌نامه عضو شوید. اگر یک دریاچهٔ واقع‌گرایانه بخواهید، عامل شما شیدرهای آب با سبک کارتونی را کنار می‌گذارد.</strong></p>

<p align="center" dir="rtl" lang="fa">
  <a href="../AGENTS-INSTALL.md">تنظیم عامل‌ها</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">شرایط فایل</a>
</p>

<p align="center" dir="rtl" lang="fa">
  <a href="../TERMS.md">شرایط استفاده</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">حریم خصوصی</a> &nbsp;·&nbsp; <a href="../REPORT.md">گزارش و اعتراض</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="rtl" lang="fa">جست‌وجو با توضیح</h2>

<blockquote><p dir="rtl" lang="fa">در یک شب بارانی دروازه‌ای بساز که نورش روی سنگ‌فرش خیس موج بزند.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/fa/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/fa/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/fa/find-material-mobile.gif">
  <img src="../media/fa/find-material.gif" width="100%" alt="سنگ‌فرش خیس · جست‌وجو با توضیح · بررسی نسخه · تأیید دانلود">
</picture>

<p dir="rtl" lang="fa">عامل از طریق MCP متریال سنگ خیس را پیدا می‌کند، منبع و مجوز را بررسی می‌کند و برای جلوهٔ نور یک گراف شیدر می‌سازد. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="rtl" lang="fa"><strong>جست‌وجو با توضیح · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="rtl" lang="fa"><a href="../CLI.md#discovery-and-import">بررسی نسخه · تأیید دانلود</a></p>

</details>

<h2 dir="rtl" lang="fa">قالب‌های پشتیبانی‌شده</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/fa/formats-mobile.jpg">
  <img src="../media/fa/formats.jpg" width="100%" alt="بافت‌ها · متریال‌های PBR · مش‌های ثابت · جلوه‌های صوتی">
</picture>

<p dir="rtl" lang="fa">بافت PNG، مجموعهٔ نقشه‌های PBR، یک مش ثابت در هر GLB و افکت صوتی PCM WAV تا ۶۰ ثانیه.</p>

<h2 dir="rtl" lang="fa">وقتی سازنده آفلاین می‌شود</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/fa/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/fa/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/fa/guardian-mobile.gif">
  <img src="../media/fa/guardian.gif" width="100%" alt="ناشر → Guardian → پروژهٔ شما · فایل‌ها تأیید شدند">
</picture>

<p dir="rtl" lang="fa">Guardian نسخه‌های تأییدشدهٔ برخی دارایی‌ها را نگه می‌دارد. در آزمایش خصوصی پس از توقف اشتراک اولیه، کارخواه دوم ویندوز فایل را از Guardian روی لینوکس گرفت.</p>

<h2 dir="rtl" lang="fa">مشارکت</h2>

<p dir="rtl" lang="fa">دانلود از سهمیه کم می‌کند. با ساخت، بهبود، اشتراک یا بازبینی دارایی‌ها سهمیه را افزایش دهید.</p>

<p dir="rtl" lang="fa">پس از رضایت شما، ذخیرهٔ <code dir="ltr">publish.json</code> نهایی در پوشهٔ اشتراک باعث انتشار خودکار موارد واجد شرایط تحت CC0 می‌شود. حقوق اثر را بررسی و پروژه‌های خصوصی را جدا نگه دارید.</p>

---

<p align="center" dir="rtl" lang="fa">
  <strong>همیشه رایگان، با حمایت جامعهٔ کاربران</strong><br>
  AssetSwarm همیشه رایگان خواهد ماند. حمایت شما به ما کمک می‌کند قابلیت‌های تازه بسازیم و سرورها را فعال نگه داریم.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ در Patreon از ما حمایت کنید</strong></a>
</p>

<p align="center" dir="rtl" lang="fa">
  <a href="../LICENSE.md">حقوق</a> &nbsp;·&nbsp; <a href="../SECURITY.md">امنیت</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">نسخه‌ها</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
