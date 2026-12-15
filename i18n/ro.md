<p align="center" dir="ltr" lang="ro">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Susține-ne pe Patreon"></a>
</p>

<p align="center" dir="ltr" lang="ro">
  <strong>⚡ Configurare rapidă</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="ro"><strong>Lipește în conversația cu agentul tău</strong> · <a href="../AGENTS-INSTALL.md#windows">Instalare pe Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Configurează AssetSwarm conform acestui ghid.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Lasă-mi mie înscrierea în rețea și acordul pentru partajare sub CC0.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="ro"><strong>Conectează-ți agentul AI la o bibliotecă de resurse comune. Creează jocuri mai bune în mai puțin timp.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 de limbi</a>
</p>

<p dir="ltr" lang="ro">Descrie scena propriului agent. Acesta caută întâi în bibliotecă și descarcă resursele potrivite. Dacă ai activat partajarea automată la configurare, resursele noi și grafurile de shader compatibile create pe parcurs, care pot fi distribuite sub CC0, se publică fără o nouă confirmare.</p>

<p dir="ltr" lang="ro"><strong>Intră gratuit, fără invitație. Dacă vrei un lac realist, agentul tău exclude efectele de apă stilizate.</strong></p>

<p align="center" dir="ltr" lang="ro">
  <a href="../AGENTS-INSTALL.md">Configurare agenți</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Cerințe</a>
</p>

<p align="center" dir="ltr" lang="ro">
  <a href="../TERMS.md">Condiții de utilizare</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Confidențialitate</a> &nbsp;·&nbsp; <a href="../REPORT.md">Sesizări și contestații</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="ro">Caută după descriere</h2>

<blockquote><p dir="ltr" lang="ro">Creează un portal într-o noapte ploioasă. Lumina lui să unduiască pe dalele ude.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/ro/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/ro/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/ro/find-material-mobile.gif">
  <img src="../media/ro/find-material.gif" width="100%" alt="Pavaj umed · Caută după descriere · Examinează versiunea · Verifică descărcarea">
</picture>

<p dir="ltr" lang="ro">Agentul găsește materialul de piatră udă prin MCP, verifică sursa și licența și creează un graf de shader pentru efectul luminos care lipsește. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="ro"><strong>Caută după descriere · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="ro"><a href="../CLI.md#discovery-and-import">Examinează versiunea · Verifică descărcarea</a></p>

</details>

<h2 dir="ltr" lang="ro">Formate acceptate</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/ro/formats-mobile.jpg">
  <img src="../media/ro/formats.jpg" width="100%" alt="Texturi · Materiale PBR · Modele statice · Efecte sonore">
</picture>

<p dir="ltr" lang="ro">Texturi PNG, hărți PBR, o singură plasă statică per GLB și efecte PCM WAV de maximum 60 de secunde.</p>

<h2 dir="ltr" lang="ro">Când autorul se deconectează</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/ro/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/ro/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/ro/guardian-mobile.gif">
  <img src="../media/ro/guardian.gif" width="100%" alt="Autor → Guardian → Proiectul tău · Fișiere verificate">
</picture>

<p dir="ltr" lang="ro">Un Guardian păstrează copii verificate ale unor resurse. Într-un test privat, un al doilea client Windows a descărcat materialul de la un Guardian pe Linux după oprirea distribuirii inițiale.</p>

<h2 dir="ltr" lang="ro">Cum contribui</h2>

<p dir="ltr" lang="ro">Descărcările consumă cota. O poți reface creând, îmbunătățind, distribuind sau evaluând resurse.</p>

<p dir="ltr" lang="ro">După acordul tău, salvarea fișierului final <code dir="ltr">publish.json</code> în dosarul de partajare declanșează publicarea automată sub CC0 a resurselor eligibile. Verifică drepturile și păstrează proiectele private separat.</p>

---

<p align="center" dir="ltr" lang="ro">
  <strong>Mereu gratuit, cu sprijinul comunității.</strong><br>
  AssetSwarm va rămâne gratuit. Sprijinul tău ne ajută să dezvoltăm funcții noi și să menținem serverele în funcțiune.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Susține-ne pe Patreon</strong></a>
</p>

<p align="center" dir="ltr" lang="ro">
  <a href="../LICENSE.md">Drepturi</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Securitate</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Versiuni</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
