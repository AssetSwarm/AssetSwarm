<p align="center" dir="ltr" lang="sr">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Подржите нас на Патреону"></a>
</p>

<p align="center" dir="ltr" lang="sr">
  <strong>⚡ Брзо подешавање</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="sr"><strong>Налепите ово у разговор са агентом</strong> · <a href="../AGENTS-INSTALL.md#windows">Инсталација на Windows-у</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Подеси AssetSwarm према овом упутству.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Препусти мени приступање мрежи и пристанак на дељење под CC0.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="sr"><strong>Повежи свог АИ агента са заједничком библиотеком ресурса. Прави боље игре за мање времена.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 језика</a>
</p>

<p dir="ltr" lang="sr">Опиши сцену свом агенту. Он прво претражује библиотеку и преузима одговарајуће ресурсе. Ако при подешавању укључиш аутоматско дељење, нови ресурси и подржани графови шејдера које агент направи и сме да дели под CC0 биће објављени без нове потврде.</p>

<p dir="ltr" lang="sr"><strong>Придружи се бесплатно, без позивнице. За реалистично језеро твој агент прескаче стилизоване шејдере за воду.</strong></p>

<p align="center" dir="ltr" lang="sr">
  <a href="../AGENTS-INSTALL.md">Подешавање агената</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Услови</a>
</p>

<p align="center" dir="ltr" lang="sr">
  <a href="../TERMS.md">Услови коришћења</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Приватност</a> &nbsp;·&nbsp; <a href="../REPORT.md">Пријаве и жалбе</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="sr">Претрага по опису</h2>

<blockquote><p dir="ltr" lang="sr">Направи портал у кишној ноћи. Нека светлост таласа преко мокрих плоча.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/sr/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/sr/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/sr/find-material-mobile.gif">
  <img src="../media/sr/find-material.gif" width="100%" alt="Мокра калдрма · Претрага по опису · Преглед верзије · Провера преузимања">
</picture>

<p dir="ltr" lang="sr">Агент налази материјал мокрог камена преко MCP-а, проверава извор и лиценцу и прави граф шејдера за светлосни ефекат који недостаје. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="sr"><strong>Претрага по опису · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="sr"><a href="../CLI.md#discovery-and-import">Преглед верзије · Провера преузимања</a></p>

</details>

<h2 dir="ltr" lang="sr">Подржани формати</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/sr/formats-mobile.jpg">
  <img src="../media/sr/formats.jpg" width="100%" alt="Текстуре · PBR материјали · Статични модели · Звучни ефекти">
</picture>

<p dir="ltr" lang="sr">PNG текстуре, PBR мапе, једна статична мрежа по GLB датотеци и PCM WAV звуци до 60 секунди.</p>

<h2 dir="ltr" lang="sr">Кад се аутор искључи</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/sr/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/sr/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/sr/guardian-mobile.gif">
  <img src="../media/sr/guardian.gif" width="100%" alt="Аутор → Guardian → Твој пројекат · Датотеке проверене">
</picture>

<p dir="ltr" lang="sr">Guardian чува проверене копије одабраних ресурса. У затвореном тесту други Windows клијент преузео је материјал од чвора Guardian на Линуксу након паузирања првобитног дељења.</p>

<h2 dir="ltr" lang="sr">Допринос</h2>

<p dir="ltr" lang="sr">Преузимања троше квоту. Обнови је израдом, побољшањем, дељењем или провером ресурса.</p>

<p dir="ltr" lang="sr">Након пристанка, чување завршног <code dir="ltr">publish.json</code> у фасцикли за дељење покреће аутоматско објављивање одговарајућих ресурса под CC0. Провери права и чувај приватне пројекте засебно.</p>

---

<p align="center" dir="ltr" lang="sr">
  <strong>Заувек бесплатно уз подршку заједнице.</strong><br>
  AssetSwarm ће увек бити бесплатан. Ваша подршка нам помаже да развијамо нове функције и одржавамо сервере.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Подржите нас на Патреону</strong></a>
</p>

<p align="center" dir="ltr" lang="sr">
  <a href="../LICENSE.md">Права</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Безбедност</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Верзије</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
