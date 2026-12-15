<p align="center" dir="ltr" lang="ca">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Dona’ns suport a Patreon"></a>
</p>

<p align="center" dir="ltr" lang="ca">
  <strong>⚡ Configuració ràpida</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="ca"><strong>Enganxa-ho al xat de l’agent</strong> · <a href="../AGENTS-INSTALL.md#windows">Instal·lació al Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Configura AssetSwarm seguint aquesta guia.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Deixa’m a mi la incorporació a la xarxa i el consentiment per compartir amb CC0.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="ca"><strong>Connecta el teu agent d’IA a una biblioteca compartida de recursos. Crea jocs millors en menys temps.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 idiomes</a>
</p>

<p dir="ltr" lang="ca">Descriu l’escena al teu agent. Primer cerca a la biblioteca i descarrega els recursos adequats. Si has activat la compartició automàtica en configurar el client, els recursos nous i els grafs d’ombreig compatibles que creï i que es puguin compartir amb CC0 es publiquen sense demanar confirmació per a cada fitxer.</p>

<p dir="ltr" lang="ca"><strong>Uneix-t’hi de franc i sense invitació. Si demanes un llac realista, el teu agent descarta els shaders d’aigua estilitzada.</strong></p>

<p align="center" dir="ltr" lang="ca">
  <a href="../AGENTS-INSTALL.md">Configura els agents</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Requisits</a>
</p>

<p align="center" dir="ltr" lang="ca">
  <a href="../TERMS.md">Condicions d’ús</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Privadesa</a> &nbsp;·&nbsp; <a href="../REPORT.md">Denúncies i recursos</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="ca">Cerca per descripció</h2>

<blockquote><p dir="ltr" lang="ca">Crea un portal en una nit de pluja. Fes que la llum onduli sobre les lloses molles.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/ca/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/ca/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/ca/find-material-mobile.gif">
  <img src="../media/ca/find-material.gif" width="100%" alt="Llambordes mullades · Cerca per descripció · Revisa la versió · Verifica la baixada">
</picture>

<p dir="ltr" lang="ca">L’agent troba el material de pedra molla amb MCP, en comprova l’origen i la llicència i crea un graf d’ombreig per a l’efecte de llum que falta. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="ca"><strong>Cerca per descripció · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="ca"><a href="../CLI.md#discovery-and-import">Revisa la versió · Verifica la baixada</a></p>

</details>

<h2 dir="ltr" lang="ca">Formats admesos</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/ca/formats-mobile.jpg">
  <img src="../media/ca/formats.jpg" width="100%" alt="Textures · Materials PBR · Malles estàtiques · Efectes de so">
</picture>

<p dir="ltr" lang="ca">Textures PNG, mapes PBR, una malla estàtica per GLB i efectes PCM WAV de fins a 60 segons.</p>

<h2 dir="ltr" lang="ca">Quan l’autor es desconnecta</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/ca/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/ca/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/ca/guardian-mobile.gif">
  <img src="../media/ca/guardian.gif" width="100%" alt="Autor → Guardian → El teu projecte · Fitxers verificats">
</picture>

<p dir="ltr" lang="ca">Un Guardian conserva còpies verificades de recursos seleccionats. En una prova privada un segon client de Windows va baixar el material d’un Guardian a Linux després de pausar la distribució original.</p>

<h2 dir="ltr" lang="ca">Com hi pots contribuir</h2>

<p dir="ltr" lang="ca">Les baixades consumeixen quota. Pots recuperar-la creant, millorant, compartint o revisant recursos.</p>

<p dir="ltr" lang="ca">Un cop hi dones el consentiment, desar el <code dir="ltr">publish.json</code> definitiu a la carpeta compartida inicia la publicació automàtica dels recursos aptes amb CC0. Comprova els drets i separa els projectes privats.</p>

---

<p align="center" dir="ltr" lang="ca">
  <strong>Sempre gratuït, amb el suport de la comunitat.</strong><br>
  AssetSwarm sempre serà gratuït. El teu suport ens ajuda a desenvolupar noves funcions i a mantenir els servidors en marxa.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Dona’ns suport a Patreon</strong></a>
</p>

<p align="center" dir="ltr" lang="ca">
  <a href="../LICENSE.md">Drets</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Seguretat</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Versions</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
