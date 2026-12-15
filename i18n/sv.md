<p align="center" dir="ltr" lang="sv">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Stöd oss på Patreon"></a>
</p>

<p align="center" dir="ltr" lang="sv">
  <strong>⚡ Snabbstart</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="sv"><strong>Klistra in i agentens chatt</strong> · <a href="../AGENTS-INSTALL.md#windows">Installation i Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Konfigurera AssetSwarm enligt den här guiden.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Jag godkänner själv nätverksanslutning och delning under CC0.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="sv"><strong>Anslut din AI-agent till ett gemensamt bibliotek med spelresurser. Skapa bättre spel på kortare tid.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 språk</a>
</p>

<p dir="ltr" lang="sv">Beskriv scenen för din egen agent. Den söker först i biblioteket och hämtar passande resurser. Om du slog på automatisk delning vid installationen publiceras nya resurser och shadergrafer i format som stöds utan fler frågor när de får delas under CC0.</p>

<p dir="ltr" lang="sv"><strong>Gå med gratis utan inbjudan. När du ber om en realistisk sjö väljer din agent bort stiliserade vattenshaders.</strong></p>

<p align="center" dir="ltr" lang="sv">
  <a href="../AGENTS-INSTALL.md">Agentinställningar</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Filkrav</a>
</p>

<p align="center" dir="ltr" lang="sv">
  <a href="../TERMS.md">Användarvillkor</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Integritet</a> &nbsp;·&nbsp; <a href="../REPORT.md">Anmälningar och överklaganden</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="sv">Sök med en beskrivning</h2>

<blockquote><p dir="ltr" lang="sv">Skapa en portal i nattregnet. Låt ljuset bölja över de våta stenplattorna.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/sv/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/sv/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/sv/find-material-mobile.gif">
  <img src="../media/sv/find-material.gif" width="100%" alt="Våt gatsten · Sök med en beskrivning · Granska versionen · Verifiera hämtningen">
</picture>

<p dir="ltr" lang="sv">Agenten hittar våt sten via MCP, granskar ursprung och licens och skapar en shadergraf för ljuseffekten som saknas. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="sv"><strong>Sök med en beskrivning · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="sv"><a href="../CLI.md#discovery-and-import">Granska versionen · Verifiera hämtningen</a></p>

</details>

<h2 dir="ltr" lang="sv">Format som stöds</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/sv/formats-mobile.jpg">
  <img src="../media/sv/formats.jpg" width="100%" alt="Texturer · PBR-material · Statiska modeller · Ljudeffekter">
</picture>

<p dir="ltr" lang="sv">PNG-texturer, PBR-kartor, en statisk modell per GLB och PCM WAV-ljud upp till 60 sekunder.</p>

<h2 dir="ltr" lang="sv">När skaparen är offline</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/sv/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/sv/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/sv/guardian-mobile.gif">
  <img src="../media/sv/guardian.gif" width="100%" alt="Utgivare → Guardian → Ditt projekt · Filerna verifierade">
</picture>

<p dir="ltr" lang="sv">En Guardian sparar verifierade kopior av utvalda resurser. I ett privat test hämtade en andra Windows-klient materialet från en Guardian på Linux efter att skaparen pausat delningen.</p>

<h2 dir="ltr" lang="sv">Bidra</h2>

<p dir="ltr" lang="sv">Hämtningar dras från din kvot. Fyll på den genom att skapa, förbättra, dela eller granska material.</p>

<p dir="ltr" lang="sv">När du har godkänt automatisk publicering utlöser en färdig <code dir="ltr">publish.json</code> i delningsmappen publicering av godkänt material under CC0. Kontrollera rättigheter och håll privata projekt åtskilda.</p>

---

<p align="center" dir="ltr" lang="sv">
  <strong>Alltid gratis med stöd från gemenskapen.</strong><br>
  AssetSwarm kommer alltid att vara gratis. Ditt stöd hjälper oss att utveckla nya funktioner och hålla servrarna igång.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Stöd oss på Patreon</strong></a>
</p>

<p align="center" dir="ltr" lang="sv">
  <a href="../LICENSE.md">Rättigheter</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Säkerhet</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Versioner</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
