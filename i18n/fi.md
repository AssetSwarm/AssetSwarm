<p align="center" dir="ltr" lang="fi">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Tue meitä Patreonissa"></a>
</p>

<p align="center" dir="ltr" lang="fi">
  <strong>⚡ Pika-asennus</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="fi"><strong>Liitä tämä agenttisi keskusteluun</strong> · <a href="../AGENTS-INSTALL.md#windows">Asennus Windowsiin</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Määritä AssetSwarm tämän ohjeen mukaan.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Hyväksyn itse verkkoon liittymisen ja CC0-jakamisen.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="fi"><strong>Yhdistä tekoälyagenttisi yhteiseen peliaineistokirjastoon. Tee parempia pelejä nopeammin.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 kieltä</a>
</p>

<p dir="ltr" lang="fi">Kuvaile kohtaus omalle agentillesi. Se etsii ensin kirjastosta sopivat resurssit ja lataa ne. Jos otit automaattisen jakamisen käyttöön asennuksessa, agentin luomat uudet resurssit ja tuetut varjostingraafit julkaistaan ilman erillistä vahvistusta, kun ne voi jakaa CC0-ehdoin.</p>

<p dir="ltr" lang="fi"><strong>Liity maksutta ilman kutsua. Kun pyydät realistista järveä, agenttisi jättää tyylitellyt vesivarjostimet pois.</strong></p>

<p align="center" dir="ltr" lang="fi">
  <a href="../AGENTS-INSTALL.md">Agenttien asetukset</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Tiedostovaatimukset</a>
</p>

<p align="center" dir="ltr" lang="fi">
  <a href="../TERMS.md">Käyttöehdot</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Tietosuoja</a> &nbsp;·&nbsp; <a href="../REPORT.md">Ilmoitukset ja valitukset</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="fi">Hae kuvauksella</h2>

<blockquote><p dir="ltr" lang="fi">Luo portaali sateiseen yöhön. Anna sen valon väreillä märillä kivilaatoilla.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/fi/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/fi/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/fi/find-material-mobile.gif">
  <img src="../media/fi/find-material.gif" width="100%" alt="Märkä katukiveys · Hae kuvauksella · Tarkista versio · Vahvista lataus">
</picture>

<p dir="ltr" lang="fi">Agentti löytää märän kivimateriaalin MCP:n avulla, tarkistaa alkuperän ja lisenssin ja luo puuttuvaan valotehosteeseen varjostingraafin. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="fi"><strong>Hae kuvauksella · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="fi"><a href="../CLI.md#discovery-and-import">Tarkista versio · Vahvista lataus</a></p>

</details>

<h2 dir="ltr" lang="fi">Tuetut tiedostot</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/fi/formats-mobile.jpg">
  <img src="../media/fi/formats.jpg" width="100%" alt="Tekstuurit · PBR-materiaalit · Staattiset mallit · Äänitehosteet">
</picture>

<p dir="ltr" lang="fi">PNG-tekstuurit, PBR-kartat, yksi staattinen verkkomalli GLB-tiedostoa kohti ja enintään 60 sekunnin PCM WAV -äänet.</p>

<h2 dir="ltr" lang="fi">Kun tekijä poistuu verkosta</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/fi/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/fi/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/fi/guardian-mobile.gif">
  <img src="../media/fi/guardian.gif" width="100%" alt="Julkaisija → Guardian → Projektisi · Tiedostot vahvistettu">
</picture>

<p dir="ltr" lang="fi">Guardian säilyttää tarkistettuja kopioita valituista aineistoista. Suljetussa testissä toinen Windows-asiakas latasi materiaalin Linuxin Guardianilta alkuperäisen jakelun keskeydyttyä.</p>

<h2 dir="ltr" lang="fi">Osallistuminen</h2>

<p dir="ltr" lang="fi">Lataukset kuluttavat kiintiötä. Sitä voi kasvattaa luomalla, parantamalla, jakamalla tai arvioimalla aineistoja.</p>

<p dir="ltr" lang="fi">Kun olet hyväksynyt automaattisen julkaisun, valmis <code dir="ltr">publish.json</code> jakokansiossa käynnistää soveltuvien tiedostojen julkaisun CC0-ehdoin. Tarkista oikeudet ja pidä yksityiset projektit erillään.</p>

---

<p align="center" dir="ltr" lang="fi">
  <strong>Aina ilmainen yhteisön tuella.</strong><br>
  AssetSwarm pysyy aina ilmaisena. Tukesi auttaa meitä kehittämään uusia ominaisuuksia ja pitämään palvelimet käynnissä.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Tue meitä Patreonissa</strong></a>
</p>

<p align="center" dir="ltr" lang="fi">
  <a href="../LICENSE.md">Oikeudet</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Tietoturva</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Versiot</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
