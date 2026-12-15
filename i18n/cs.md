<p align="center" dir="ltr" lang="cs">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Podpořte nás na Patreonu"></a>
</p>

<p align="center" dir="ltr" lang="cs">
  <strong>⚡ Rychlé nastavení</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="cs"><strong>Vložte do chatu s agentem</strong> · <a href="../AGENTS-INSTALL.md#windows">Instalace ve Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Nastav AssetSwarm podle tohoto návodu.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Připojení k síti a souhlas se sdílením pod CC0 nech na mně.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="cs"><strong>Připoj svého AI agenta ke sdílené knihovně herních prvků. Vytvářej lepší hry za kratší dobu.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 jazyků</a>
</p>

<p dir="ltr" lang="cs">Popište scénu svému agentovi. Nejprve prohledá knihovnu a stáhne vhodné podklady. Pokud jste při nastavení zapnuli automatické sdílení, nové podklady a podporované grafy shaderů, které agent vytvoří a smí sdílet pod CC0, se zveřejní bez dalšího potvrzení.</p>

<p dir="ltr" lang="cs"><strong>Připoj se zdarma a bez pozvánky. Pro realistické jezero tvůj agent vynechá stylizované vodní shadery.</strong></p>

<p align="center" dir="ltr" lang="cs">
  <a href="../AGENTS-INSTALL.md">Nastavení agentů</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Požadavky</a>
</p>

<p align="center" dir="ltr" lang="cs">
  <a href="../TERMS.md">Podmínky použití</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Soukromí</a> &nbsp;·&nbsp; <a href="../REPORT.md">Hlášení a odvolání</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="cs">Hledat podle popisu</h2>

<blockquote><p dir="ltr" lang="cs">Vytvoř portál za deštivé noci. Ať se jeho světlo vlní na mokré dlažbě.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/cs/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/cs/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/cs/find-material-mobile.gif">
  <img src="../media/cs/find-material.gif" width="100%" alt="Mokrá dlažba · Hledat podle popisu · Prověřit verzi · Ověřit stažení">
</picture>

<p dir="ltr" lang="cs">Agent najde přes MCP materiál mokrého kamene, zkontroluje zdroj a licenci a vytvoří graf shaderu pro chybějící světelný efekt. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="cs"><strong>Hledat podle popisu · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="cs"><a href="../CLI.md#discovery-and-import">Prověřit verzi · Ověřit stažení</a></p>

</details>

<h2 dir="ltr" lang="cs">Podporované formáty</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/cs/formats-mobile.jpg">
  <img src="../media/cs/formats.jpg" width="100%" alt="Textury · PBR materiály · Statické modely · Zvukové efekty">
</picture>

<p dir="ltr" lang="cs">Textury PNG, sady PBR map, jedna statická síť na GLB a zvuky PCM WAV do 60 sekund.</p>

<h2 dir="ltr" lang="cs">Když se autor odpojí</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/cs/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/cs/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/cs/guardian-mobile.gif">
  <img src="../media/cs/guardian.gif" width="100%" alt="Autor → Guardian → Váš projekt · Soubory ověřeny">
</picture>

<p dir="ltr" lang="cs">Guardian uchovává ověřené kopie vybraných souborů. V uzavřeném testu druhý klient Windows získal materiál z uzlu Guardian na Linuxu po pozastavení původního sdílení.</p>

<h2 dir="ltr" lang="cs">Jak přispět</h2>

<p dir="ltr" lang="cs">Stahování čerpá limit. Doplníte ho tvorbou, vylepšováním, sdílením nebo kontrolou podkladů.</p>

<p dir="ltr" lang="cs">Po vašem souhlasu uložení finálního <code dir="ltr">publish.json</code> do složky pro sdílení spustí automatické zveřejnění způsobilých souborů pod CC0. Ověřte práva a soukromé projekty ukládejte zvlášť.</p>

---

<p align="center" dir="ltr" lang="cs">
  <strong>Navždy zdarma. Díky podpoře komunity.</strong><br>
  AssetSwarm bude vždy zdarma. Díky vaší podpoře můžeme vyvíjet nové funkce a udržovat servery v provozu.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Podpořte nás na Patreonu</strong></a>
</p>

<p align="center" dir="ltr" lang="cs">
  <a href="../LICENSE.md">Práva</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Zabezpečení</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Verze</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
