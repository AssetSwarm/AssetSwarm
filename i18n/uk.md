<p align="center" dir="ltr" lang="uk">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Підтримати нас на Patreon"></a>
</p>

<p align="center" dir="ltr" lang="uk">
  <strong>⚡ Швидке налаштування</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="uk"><strong>Вставте в чат з агентом</strong> · <a href="../AGENTS-INSTALL.md#windows">Встановлення у Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Налаштуй AssetSwarm за цим посібником.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Залиш мені приєднання до мережі та згоду на поширення за CC0.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="uk"><strong>Під’єднайте свого ШІ-агента до спільної бібліотеки ігрових ресурсів. Створюйте кращі ігри за менший час.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 мов</a>
</p>

<p dir="ltr" lang="uk">Опишіть сцену своєму агенту. Він спершу шукає в бібліотеці та завантажує потрібні ресурси. Якщо під час налаштування ви ввімкнули автоматичний обмін, нові ресурси та підтримувані графи шейдерів, створені під час роботи й дозволені для поширення за CC0, публікуються без повторного запиту.</p>

<p dir="ltr" lang="uk"><strong>Приєднуйтеся безкоштовно й без запрошення. Якщо ви попросите створити реалістичне озеро, агент відкине стилізовані шейдери води.</strong></p>

<p align="center" dir="ltr" lang="uk">
  <a href="../AGENTS-INSTALL.md">Налаштування агентів</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Вимоги</a>
</p>

<p align="center" dir="ltr" lang="uk">
  <a href="../TERMS.md">Умови використання</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Конфіденційність</a> &nbsp;·&nbsp; <a href="../REPORT.md">Скарги й оскарження</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="uk">Пошук за описом</h2>

<blockquote><p dir="ltr" lang="uk">Створи портал дощової ночі. Нехай його світло мерехтить на мокрих плитах.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/uk/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/uk/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/uk/find-material-mobile.gif">
  <img src="../media/uk/find-material.gif" width="100%" alt="Мокра бруківка · Пошук за описом · Перегляд версії · Перевірка завантаження">
</picture>

<p dir="ltr" lang="uk">Агент знаходить матеріал мокрого каменю через MCP, перевіряє джерело й ліцензію та створює граф шейдера для потрібного ефекту світла. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="uk"><strong>Пошук за описом · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="uk"><a href="../CLI.md#discovery-and-import">Перегляд версії · Перевірка завантаження</a></p>

</details>

<h2 dir="ltr" lang="uk">Що можна поширювати</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/uk/formats-mobile.jpg">
  <img src="../media/uk/formats.jpg" width="100%" alt="Текстури · PBR-матеріали · Статичні моделі · Звукові ефекти">
</picture>

<p dir="ltr" lang="uk">Текстури PNG, набори карт PBR, одна статична модель у GLB та ефекти PCM WAV до 60 секунд.</p>

<h2 dir="ltr" lang="uk">Коли автор виходить із мережі</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/uk/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/uk/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/uk/guardian-mobile.gif">
  <img src="../media/uk/guardian.gif" width="100%" alt="Автор → Guardian → Ваш проєкт · Файли перевірено">
</picture>

<p dir="ltr" lang="uk">Guardian зберігає перевірені копії вибраних ресурсів. Під час закритого тесту після зупинки початкової роздачі другий клієнт Windows отримав матеріал від Guardian на Linux.</p>

<h2 dir="ltr" lang="uk">Як долучитися</h2>

<p dir="ltr" lang="uk">Завантаження витрачають ліміт. Його можна поповнити, створюючи, покращуючи, поширюючи й перевіряючи ресурси.</p>

<p dir="ltr" lang="uk">Після вашої згоди збереження готового <code dir="ltr">publish.json</code> у папці спільного доступу запускає автоматичну публікацію відповідних матеріалів за CC0. Перевірте права й тримайте приватні проєкти окремо.</p>

---

<p align="center" dir="ltr" lang="uk">
  <strong>Завжди безкоштовно. За підтримки спільноти.</strong><br>
  AssetSwarm завжди буде безкоштовним. Ваша підтримка допомагає нам розробляти нові функції та підтримувати роботу серверів.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Підтримати нас на Patreon</strong></a>
</p>

<p align="center" dir="ltr" lang="uk">
  <a href="../LICENSE.md">Права</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Безпека</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Версії</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
