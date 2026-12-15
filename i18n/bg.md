<p align="center" dir="ltr" lang="bg">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Подкрепете ни в Patreon"></a>
</p>

<p align="center" dir="ltr" lang="bg">
  <strong>⚡ Бърза настройка</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="bg"><strong>Поставете това в чата с агента</strong> · <a href="../AGENTS-INSTALL.md#windows">Инсталиране за Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Настрой AssetSwarm според това ръководство.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Остави на мен присъединяването към мрежата и съгласието за споделяне под CC0.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="bg"><strong>Свържи своя AI агент със споделена библиотека от ресурси и създавай по-добри игри за по-кратко време.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 езика</a>
</p>

<p dir="ltr" lang="bg">Опиши сцената на своя агент. Той първо търси в библиотеката и изтегля подходящи ресурси. Ако при настройката си включил автоматично споделяне, новите ресурси и поддържаните шейдърни графи, създадени по време на работа и допустими за CC0, се публикуват без ново потвърждение.</p>

<p dir="ltr" lang="bg"><strong>Включи се безплатно и без покана. За реалистично езеро агентът ти пропуска стилизираните водни шейдъри.</strong></p>

<p align="center" dir="ltr" lang="bg">
  <a href="../AGENTS-INSTALL.md">Настройки на агенти</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Изисквания</a>
</p>

<p align="center" dir="ltr" lang="bg">
  <a href="../TERMS.md">Условия за ползване</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Поверителност</a> &nbsp;·&nbsp; <a href="../REPORT.md">Сигнали и обжалване</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="bg">Търсене по описание</h2>

<blockquote><p dir="ltr" lang="bg">Създай портал в дъждовна нощ. Нека светлината му трепти по мокрите плочи.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/bg/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/bg/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/bg/find-material-mobile.gif">
  <img src="../media/bg/find-material.gif" width="100%" alt="Мокър паваж · Търсене по описание · Преглед на версията · Проверка на файловете">
</picture>

<p dir="ltr" lang="bg">Агентът намира материал за мокър камък чрез MCP, проверява източника и лиценза и създава шейдърен граф за липсващия светлинен ефект. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="bg"><strong>Търсене по описание · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="bg"><a href="../CLI.md#discovery-and-import">Преглед на версията · Проверка на файловете</a></p>

</details>

<h2 dir="ltr" lang="bg">Поддържани формати</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/bg/formats-mobile.jpg">
  <img src="../media/bg/formats.jpg" width="100%" alt="Текстури · PBR материали · Статични модели · Звукови ефекти">
</picture>

<p dir="ltr" lang="bg">PNG текстури, PBR карти, един статичен модел на GLB файл и PCM WAV ефекти до 60 секунди.</p>

<h2 dir="ltr" lang="bg">Когато авторът е офлайн</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/bg/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/bg/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/bg/guardian-mobile.gif">
  <img src="../media/bg/guardian.gif" width="100%" alt="Автор → Guardian → Твоят проект · Проверени файлове">
</picture>

<p dir="ltr" lang="bg">Guardian пази проверени копия на избрани ресурси. В затворен тест втори клиент на Windows получи материала от Guardian на Linux след спиране на първоначалното споделяне.</p>

<h2 dir="ltr" lang="bg">Как да допринесеш</h2>

<p dir="ltr" lang="bg">Изтеглянията намаляват квотата. Възстанови я чрез създаване, подобряване, споделяне или оценяване на ресурси.</p>

<p dir="ltr" lang="bg">След съгласие записването на готовия <code dir="ltr">publish.json</code> в папката за споделяне задейства автоматично публикуване на допустимите ресурси под CC0. Провери правата и пази личните проекти отделно.</p>

---

<p align="center" dir="ltr" lang="bg">
  <strong>Безплатно завинаги. С подкрепата на общността.</strong><br>
  AssetSwarm винаги ще бъде безплатен. Подкрепата ви ни помага да разработваме нови функции и да поддържаме сървърите.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Подкрепете ни в Patreon</strong></a>
</p>

<p align="center" dir="ltr" lang="bg">
  <a href="../LICENSE.md">Права</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Сигурност</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Версии</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
