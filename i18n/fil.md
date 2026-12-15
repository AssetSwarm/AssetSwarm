<p align="center" dir="ltr" lang="fil">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Suportahan kami sa Patreon"></a>
</p>

<p align="center" dir="ltr" lang="fil">
  <strong>⚡ Mabilis na pag-setup</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="fil"><strong>I-paste sa chat ng iyong agent</strong> · <a href="../AGENTS-INSTALL.md#windows">Pag-install sa Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
I-set up ang AssetSwarm ayon sa gabay na ito.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Ako ang magpapasya sa pagsali sa network at pagbabahagi sa ilalim ng CC0.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="fil"><strong>Ikonekta ang AI agent mo sa iisang library ng mga game asset. Gumawa ng mas magagandang laro sa mas maikling panahon.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 wika</a>
</p>

<p dir="ltr" lang="fil">Ilarawan ang eksena sa sarili mong agent. Maghahanap muna ito sa library at magda-download ng mga angkop na asset. Kapag pinili mo ang awtomatikong pagbabahagi sa pag-setup, kusang maa-upload ang mga bagong asset at suportadong shader graph na ginawa nito at maaaring ibahagi sa ilalim ng CC0.</p>

<p dir="ltr" lang="fil"><strong>Sumali nang libre kahit walang imbitasyon. Kapag humiling ka ng makatotohanang lawa, lalaktawan ng agent mo ang mga water shader na mukhang cartoon.</strong></p>

<p align="center" dir="ltr" lang="fil">
  <a href="../AGENTS-INSTALL.md">I-set up ang agent</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Mga kinakailangan</a>
</p>

<p align="center" dir="ltr" lang="fil">
  <a href="../TERMS.md">Mga tuntunin ng paggamit</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Pagkapribado</a> &nbsp;·&nbsp; <a href="../REPORT.md">Mga ulat at apela</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="fil">Maghanap ayon sa paglalarawan</h2>

<blockquote><p dir="ltr" lang="fil">Gumawa ng portal sa isang maulang gabi. Hayaan mong umalon ang liwanag sa basang bato.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/fil/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/fil/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/fil/find-material-mobile.gif">
  <img src="../media/fil/find-material.gif" width="100%" alt="Basang daang bato · Maghanap ayon sa paglalarawan · Suriin ang bersyon · Tiyakin ang na-download">
</picture>

<p dir="ltr" lang="fil">Hahanapin ng agent ang materyal na basang bato gamit ang MCP, susuriin ang pinagmulan at lisensiya, at gagawa ng shader graph para sa kulang na epekto ng liwanag. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="fil"><strong>Maghanap ayon sa paglalarawan · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="fil"><a href="../CLI.md#discovery-and-import">Suriin ang bersyon · Tiyakin ang na-download</a></p>

</details>

<h2 dir="ltr" lang="fil">Mga suportadong format</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/fil/formats-mobile.jpg">
  <img src="../media/fil/formats.jpg" width="100%" alt="Mga texture · Materyal na PBR · Mga static mesh · Epektong tunog">
</picture>

<p dir="ltr" lang="fil">Mga PNG texture, PBR map, isang static mesh bawat GLB at PCM WAV na tunog hanggang 60 segundo.</p>

<h2 dir="ltr" lang="fil">Kapag offline ang gumawa</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/fil/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/fil/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/fil/guardian-mobile.gif">
  <img src="../media/fil/guardian.gif" width="100%" alt="Tagalikha → Guardian → Proyekto mo · Beripikado ang mga file">
</picture>

<p dir="ltr" lang="fil">Nag-iingat ang Guardian ng mga beripikadong kopya ng piling asset. Sa pribadong pagsubok, nakuha ng pangalawang Windows client ang materyal sa Guardian sa Linux matapos ihinto ng gumawa ang pagbabahagi.</p>

<h2 dir="ltr" lang="fil">Paano mag-ambag</h2>

<p dir="ltr" lang="fil">Gumagamit ng quota ang pag-download. Maaari itong madagdagan sa paggawa, pagpapahusay, pagbabahagi o pagsusuri ng mga asset.</p>

<p dir="ltr" lang="fil">Kapag pumayag ka na, ang pag-save ng pinal na <code dir="ltr">publish.json</code> sa nakalaang folder ay awtomatikong maglalathala ng mga kwalipikadong asset sa ilalim ng CC0. Suriin ang mga karapatan at ihiwalay ang pribadong proyekto.</p>

---

<p align="center" dir="ltr" lang="fil">
  <strong>Laging libre, sa tulong ng komunidad.</strong><br>
  Mananatiling libre ang AssetSwarm. Dahil sa suporta mo, nakakagawa kami ng mga bagong feature at napapanatili naming gumagana ang mga server.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Suportahan kami sa Patreon</strong></a>
</p>

<p align="center" dir="ltr" lang="fil">
  <a href="../LICENSE.md">Mga karapatan</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Seguridad</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Mga bersyon</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
