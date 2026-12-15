<p align="center" dir="ltr" lang="nl">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Steun ons op Patreon"></a>
</p>

<p align="center" dir="ltr" lang="nl">
  <strong>⚡ Snel aan de slag</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="nl"><strong>Plak dit in de chat van je agent</strong> · <a href="../AGENTS-INSTALL.md#windows">Installeren op Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Stel AssetSwarm in volgens deze handleiding.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Ik beslis zelf over deelname aan het netwerk en delen onder CC0.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="nl"><strong>Koppel je AI-agent aan een gedeelde bibliotheek met game-assets. Maak betere games in minder tijd.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 talen</a>
</p>

<p dir="ltr" lang="nl">Beschrijf de scène aan je eigen agent. Die doorzoekt eerst de bibliotheek en downloadt passende assets. Als je bij de installatie automatisch delen hebt aangezet, worden nieuwe assets en ondersteunde shadergrafen die je agent tijdens het werk maakt en onder CC0 mag delen zonder extra bevestiging gepubliceerd.</p>

<p dir="ltr" lang="nl"><strong>Doe gratis mee zonder uitnodiging. Voor een realistisch meer laat je agent gestileerde watershaders weg.</strong></p>

<p align="center" dir="ltr" lang="nl">
  <a href="../AGENTS-INSTALL.md">Agenten instellen</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Bestandseisen</a>
</p>

<p align="center" dir="ltr" lang="nl">
  <a href="../TERMS.md">Gebruiksvoorwaarden</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Privacy</a> &nbsp;·&nbsp; <a href="../REPORT.md">Meldingen en bezwaar</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="nl">Zoeken op beschrijving</h2>

<blockquote><p dir="ltr" lang="nl">Maak een portaal in een regenachtige nacht. Laat het licht golven over de natte stenen.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/nl/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/nl/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/nl/find-material-mobile.gif">
  <img src="../media/nl/find-material.gif" width="100%" alt="Natte klinkers · Zoeken op beschrijving · Versie bekijken · Download controleren">
</picture>

<p dir="ltr" lang="nl">De agent vindt via MCP natte steen, controleert de herkomst en licentie en maakt een shadergraaf voor het ontbrekende lichteffect. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="nl"><strong>Zoeken op beschrijving · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="nl"><a href="../CLI.md#discovery-and-import">Versie bekijken · Download controleren</a></p>

</details>

<h2 dir="ltr" lang="nl">Wat je kunt delen</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/nl/formats-mobile.jpg">
  <img src="../media/nl/formats.jpg" width="100%" alt="Texturen · PBR-materialen · Statische meshes · Geluidseffecten">
</picture>

<p dir="ltr" lang="nl">PNG-texturen, PBR-maps, één statische mesh per GLB en PCM WAV-geluiden tot 60 seconden.</p>

<h2 dir="ltr" lang="nl">Als de maker offline gaat</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/nl/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/nl/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/nl/guardian-mobile.gif">
  <img src="../media/nl/guardian.gif" width="100%" alt="Maker → Guardian → Je project · Bestanden geverifieerd">
</picture>

<p dir="ltr" lang="nl">Een Guardian bewaart geverifieerde kopieën van geselecteerde assets. In een besloten test haalde een tweede Windows-client het materiaal op bij een Linux-Guardian nadat de maker het delen had gepauzeerd.</p>

<h2 dir="ltr" lang="nl">Bijdragen</h2>

<p dir="ltr" lang="nl">Downloads kosten ruimte binnen je quotum. Vul het aan door assets te maken, verbeteren, delen of beoordelen.</p>

<p dir="ltr" lang="nl">Na je toestemming start het opslaan van de definitieve <code dir="ltr">publish.json</code> in de deelmap automatisch de publicatie van geschikte assets onder CC0. Controleer de rechten en houd privéprojecten apart.</p>

---

<p align="center" dir="ltr" lang="nl">
  <strong>Altijd gratis, met steun van de community.</strong><br>
  AssetSwarm blijft gratis. Met jouw steun kunnen we nieuwe functies ontwikkelen en de servers draaiende houden.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Steun ons op Patreon</strong></a>
</p>

<p align="center" dir="ltr" lang="nl">
  <a href="../LICENSE.md">Rechten</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Beveiliging</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Versies</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
