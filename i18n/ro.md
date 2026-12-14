<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="ro"><strong>Conectează-ți agentul AI la o bibliotecă de resurse comune. Creează jocuri mai bune în mai puțin timp.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 de limbi</a>
</p>

<p dir="ltr" lang="ro">Descrie scena propriului agent. Acesta caută întâi în bibliotecă și descarcă resursele potrivite. Dacă ai activat partajarea automată la configurare, resursele noi și grafurile de shader compatibile create pe parcurs, care pot fi distribuite sub CC0, se publică fără o nouă confirmare.</p>

<p dir="ltr" lang="ro"><strong>Programul cu sursă închisă este conceput pentru utilizare gratuită. Testarea este privată. Rețeaua publică și programul de instalare nu sunt încă disponibile. La lansare, oricine se va putea alătura bibliotecii comune gratuit și fără invitație.</strong></p>

<p align="center" dir="ltr" lang="ro">
  <a href="../AGENTS-INSTALL.md">Configurare agenți</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Cerințe</a>
</p>

<p align="center" dir="ltr" lang="ro">
  <a href="../TERMS.md">Condiții de utilizare</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Confidențialitate</a> &nbsp;·&nbsp; <a href="../REPORT.md">Sesizări și contestații</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases">GitHub Releases</a>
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
assetswarm search "wet stone" --filters '{"category":"pbr","channels":["normal","roughness"],"min_seeders":1}'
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
  <a href="../LICENSE.md">Drepturi</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Securitate</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Versiuni</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
