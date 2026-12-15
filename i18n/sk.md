<p align="center" dir="ltr" lang="sk">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Podporte nás na Patreone"></a>
</p>

<p align="center" dir="ltr" lang="sk">
  <strong>⚡ Rýchle nastavenie</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="sk"><strong>Vložte do chatu s agentom</strong> · <a href="../AGENTS-INSTALL.md#windows">Inštalácia vo Windowse</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Nastav AssetSwarm podľa tohto návodu.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Pripojenie k sieti a súhlas so zdieľaním pod CC0 nechaj na mňa.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="sk"><strong>Pripoj svojho AI agenta k zdieľanej knižnici herných prvkov. Vytváraj lepšie hry za kratší čas.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 jazykov</a>
</p>

<p dir="ltr" lang="sk">Opíš scénu svojmu agentovi. Najskôr prehľadá knižnicu a stiahne vhodné podklady. Ak si pri nastavení zapol automatické zdieľanie, nové podklady a podporované grafy shaderov, ktoré agent vytvorí a smie zdieľať pod CC0, sa zverejnia bez ďalšieho potvrdenia.</p>

<p dir="ltr" lang="sk"><strong>Pripoj sa zadarmo a bez pozvánky. Pri tvorbe realistického jazera tvoj agent vynechá štylizované vodné shadery.</strong></p>

<p align="center" dir="ltr" lang="sk">
  <a href="../AGENTS-INSTALL.md">Nastavenie agentov</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Požiadavky</a>
</p>

<p align="center" dir="ltr" lang="sk">
  <a href="../TERMS.md">Podmienky používania</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Súkromie</a> &nbsp;·&nbsp; <a href="../REPORT.md">Hlásenia a odvolania</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="sk">Hľadať podľa opisu</h2>

<blockquote><p dir="ltr" lang="sk">Vytvor portál počas daždivej noci. Jeho svetlo nech sa vlní na mokrej dlažbe.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/sk/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/sk/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/sk/find-material-mobile.gif">
  <img src="../media/sk/find-material.gif" width="100%" alt="Mokrá dlažba · Hľadať podľa opisu · Preskúmať verziu · Overiť stiahnutie">
</picture>

<p dir="ltr" lang="sk">Agent cez MCP nájde materiál mokrého kameňa, skontroluje zdroj a licenciu a vytvorí graf shadera pre chýbajúci svetelný efekt. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="sk"><strong>Hľadať podľa opisu · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="sk"><a href="../CLI.md#discovery-and-import">Preskúmať verziu · Overiť stiahnutie</a></p>

</details>

<h2 dir="ltr" lang="sk">Podporované formáty</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/sk/formats-mobile.jpg">
  <img src="../media/sk/formats.jpg" width="100%" alt="Textúry · PBR materiály · Statické modely · Zvukové efekty">
</picture>

<p dir="ltr" lang="sk">Textúry PNG, súbory máp PBR, jedna statická sieť na súbor GLB a zvuky PCM WAV do 60 sekúnd.</p>

<h2 dir="ltr" lang="sk">Keď sa autor odpojí</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/sk/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/sk/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/sk/guardian-mobile.gif">
  <img src="../media/sk/guardian.gif" width="100%" alt="Autor → Guardian → Váš projekt · Súbory overené">
</picture>

<p dir="ltr" lang="sk">Guardian uchováva overené kópie vybraných podkladov. V uzavretom teste druhý klient Windows získal materiál od uzla Guardian na Linuxe po pozastavení pôvodného zdieľania.</p>

<h2 dir="ltr" lang="sk">Ako prispieť</h2>

<p dir="ltr" lang="sk">Sťahovanie čerpá limit. Doplníte ho tvorbou, vylepšovaním, zdieľaním alebo hodnotením podkladov.</p>

<p dir="ltr" lang="sk">Po vašom súhlase uloženie konečného <code dir="ltr">publish.json</code> v priečinku na zdieľanie spustí automatické zverejnenie vhodných súborov pod CC0. Overte práva a súkromné projekty uchovávajte oddelene.</p>

---

<p align="center" dir="ltr" lang="sk">
  <strong>Navždy zadarmo vďaka podpore komunity.</strong><br>
  AssetSwarm zostane vždy zadarmo. Vaša podpora nám pomáha vyvíjať nové funkcie a udržiavať servery v prevádzke.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Podporte nás na Patreone</strong></a>
</p>

<p align="center" dir="ltr" lang="sk">
  <a href="../LICENSE.md">Práva</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Bezpečnosť</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Verzie</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
