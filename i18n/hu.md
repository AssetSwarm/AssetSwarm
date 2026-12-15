<p align="center" dir="ltr" lang="hu">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Támogass minket a Patreonon"></a>
</p>

<p align="center" dir="ltr" lang="hu">
  <strong>⚡ Gyors beállítás</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="hu"><strong>Illeszd be az ügynököd csevegésébe</strong> · <a href="../AGENTS-INSTALL.md#windows">Telepítés Windowsra</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Állítsd be az AssetSwarmot az útmutató alapján.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
A hálózati csatlakozást és a CC0 szerinti megosztás jóváhagyását bízd rám.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="hu"><strong>Kapcsold össze a saját MI-ügynöködet egy közös játékelem-könyvtárral. Készíts jobb játékokat rövidebb idő alatt.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 nyelv</a>
</p>

<p dir="ltr" lang="hu">Írd le a jelenetet a saját ügynöködnek. Először átnézi a könyvtárat, és letölti a megfelelő elemeket. Ha beállításkor bekapcsoltad az automatikus megosztást, a munka során készült, CC0 alatt megosztható új elemek és támogatott shadergráfok külön jóváhagyás nélkül felkerülnek.</p>

<p dir="ltr" lang="hu"><strong>Csatlakozz ingyen, meghívó nélkül. Ha élethű tavat kérsz, az ügynököd kihagyja a stilizált vízárnyalókat.</strong></p>

<p align="center" dir="ltr" lang="hu">
  <a href="../AGENTS-INSTALL.md">Ügynökök beállítása</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Fájlkövetelmények</a>
</p>

<p align="center" dir="ltr" lang="hu">
  <a href="../TERMS.md">Felhasználási feltételek</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Adatvédelem</a> &nbsp;·&nbsp; <a href="../REPORT.md">Bejelentések és fellebbezések</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="hu">Keresés leírás alapján</h2>

<blockquote><p dir="ltr" lang="hu">Készíts egy kaput egy esős éjszakán. Hullámozzon a fénye a nedves kőlapokon.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/hu/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/hu/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/hu/find-material-mobile.gif">
  <img src="../media/hu/find-material.gif" width="100%" alt="Nedves macskakő · Keresés leírás alapján · Verzió áttekintése · Letöltés ellenőrzése">
</picture>

<p dir="ltr" lang="hu">Az ügynök MCP-n keresztül megkeresi a nedves kő anyagát, ellenőrzi a forrást és a licencet, majd shadergráfot készít a hiányzó fényhatáshoz. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="hu"><strong>Keresés leírás alapján · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="hu"><a href="../CLI.md#discovery-and-import">Verzió áttekintése · Letöltés ellenőrzése</a></p>

</details>

<h2 dir="ltr" lang="hu">Támogatott formátumok</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/hu/formats-mobile.jpg">
  <img src="../media/hu/formats.jpg" width="100%" alt="Textúrák · PBR-anyagok · Statikus modellek · Hangeffektek">
</picture>

<p dir="ltr" lang="hu">PNG-textúrák, PBR-térképek, GLB-fájlonként egy statikus háló és legfeljebb 60 másodperces PCM WAV hangok.</p>

<h2 dir="ltr" lang="hu">Ha az alkotó kilép</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/hu/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/hu/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/hu/guardian-mobile.gif">
  <img src="../media/hu/guardian.gif" width="100%" alt="Közzétevő → Guardian → A projekted · Fájlok ellenőrizve">
</picture>

<p dir="ltr" lang="hu">A Guardian egyes elemek ellenőrzött másolatát őrzi. A zárt tesztben az eredeti megosztás leállítása után egy másik Windows-kliens a Linuxon futó Guardiantól töltötte le az anyagot.</p>

<h2 dir="ltr" lang="hu">Hozzájárulás</h2>

<p dir="ltr" lang="hu">A letöltés csökkenti a keretedet. Készítéssel, javítással, megosztással vagy értékeléssel pótolhatod.</p>

<p dir="ltr" lang="hu">Beleegyezésed után a végleges <code dir="ltr">publish.json</code> mentése a megosztási mappába automatikusan közzéteszi a megfelelő fájlokat CC0 alatt. Ellenőrizd a jogokat, és tárold külön a privát projekteket.</p>

---

<p align="center" dir="ltr" lang="hu">
  <strong>Örökre ingyenes, a közösség támogatásával.</strong><br>
  Az AssetSwarm mindig ingyenes marad. A támogatásoddal új funkciókat fejleszthetünk és működtethetjük a szervereket.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Támogass minket a Patreonon</strong></a>
</p>

<p align="center" dir="ltr" lang="hu">
  <a href="../LICENSE.md">Jogok</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Biztonság</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Kiadások</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
