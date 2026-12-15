<p align="center" dir="ltr" lang="ru">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Поддержать нас на Patreon"></a>
</p>

<p align="center" dir="ltr" lang="ru">
  <strong>⚡ Быстрая настройка</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="ru"><strong>Вставьте в чат с агентом</strong> · <a href="../AGENTS-INSTALL.md#windows">Установка в Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Настрой AssetSwarm по этой инструкции.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Оставь подключение к сети и согласие на CC0 мне.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="ru"><strong>Подключите своего ИИ-агента к общей библиотеке игровых ресурсов. Создавайте более качественные игры за меньшее время.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <strong lang="ru" dir="ltr">Русский</strong> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 языков</a>
</p>

<p dir="ltr" lang="ru">Опишите сцену своему агенту. Он сначала ищет подходящие материалы в библиотеке и загружает их в проект. Если при настройке вы включили автоматический обмен, новые ресурсы и поддерживаемые графы шейдеров, которые агент создаёт для сцены и вправе передать под CC0, публикуются без повторного запроса.</p>

<p dir="ltr" lang="ru"><strong>Подключайтесь бесплатно и без приглашения. Если вы попросите создать реалистичное озеро, агент исключит стилизованные шейдеры воды.</strong></p>

<p align="center" dir="ltr" lang="ru">
  <a href="../AGENTS-INSTALL.md">Настройка агентов</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Требования к файлам</a>
</p>

<p align="center" dir="ltr" lang="ru">
  <a href="../TERMS.md">Условия использования</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Конфиденциальность</a> &nbsp;·&nbsp; <a href="../REPORT.md">Жалобы и апелляции</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="ru">Поиск по описанию</h2>

<blockquote><p dir="ltr" lang="ru">Создай портал под ночным дождём. Пусть его свет дрожит на мокрых плитах.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/ru/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/ru/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/ru/find-material-mobile.gif">
  <img src="../media/ru/find-material.gif" width="100%" alt="Мокрая брусчатка · Поиск по описанию · Проверка версии · Проверка загрузки">
</picture>

<p dir="ltr" lang="ru">Агент находит мокрый камень через MCP, проверяет источник и лицензию, а для недостающего эффекта создаёт граф шейдера. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="ru"><strong>Поиск по описанию · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="ru"><a href="../CLI.md#discovery-and-import">Проверка версии · Проверка загрузки</a></p>

</details>

<h2 dir="ltr" lang="ru">Чем можно делиться</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/ru/formats-mobile.jpg">
  <img src="../media/ru/formats.jpg" width="100%" alt="Текстуры · PBR-материалы · Статичные модели · Звуковые эффекты">
</picture>

<p dir="ltr" lang="ru">Текстуры PNG, наборы карт PBR, один статичный меш в GLB и звуковые эффекты PCM WAV до 60 секунд. На иллюстрации показаны примеры форматов.</p>

<h2 dir="ltr" lang="ru">Если автор отключится</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/ru/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/ru/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/ru/guardian-mobile.gif">
  <img src="../media/ru/guardian.gif" width="100%" alt="Автор → Guardian → Ваш проект · Файлы проверены">
</picture>

<p dir="ltr" lang="ru">Guardian — узел с разрешением хранить проверенные копии отдельных ресурсов. В закрытом тесте мы приостановили раздачу у автора. Второй клиент Windows получил материал от Guardian на Linux. Хеши SHA-256 всех карт совпали.</p>

<h2 dir="ltr" lang="ru">Как пополнять лимит</h2>

<p dir="ltr" lang="ru">Скачивание новых версий расходует лимит. Его можно пополнять, создавая и улучшая материалы, раздавая файлы и участвуя в проверках. Баланс не имеет денежной стоимости.</p>

<p dir="ltr" lang="ru">При регистрации выберите отдельную папку для публикаций. После согласия на автоматическую публикацию сохранение готового <code dir="ltr">publish.json</code> запускает размещение подходящих файлов на условиях CC0. Проверьте права и храните личные проекты отдельно.</p>

---

<p align="center" dir="ltr" lang="ru">
  <strong>Всегда бесплатно. При поддержке сообщества.</strong><br>
  AssetSwarm навсегда останется бесплатным. Ваша поддержка помогает нам разрабатывать новые функции и поддерживать работу серверов.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Поддержать нас на Patreon</strong></a>
</p>

<p align="center" dir="ltr" lang="ru">
  <a href="../LICENSE.md">Права</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Безопасность</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Версии</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
