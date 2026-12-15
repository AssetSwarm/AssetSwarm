<p align="center" dir="ltr" lang="da">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Støt os på Patreon"></a>
</p>

<p align="center" dir="ltr" lang="da">
  <strong>⚡ Hurtig opsætning</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="da"><strong>Indsæt i chatten med din agent</strong> · <a href="../AGENTS-INSTALL.md#windows">Installation på Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Konfigurer AssetSwarm efter denne vejledning.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Jeg godkender selv tilmelding til netværket og deling under CC0.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="da"><strong>Forbind din AI-agent med et fælles bibliotek af spilressourcer. Skab bedre spil på kortere tid.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 sprog</a>
</p>

<p dir="ltr" lang="da">Beskriv scenen for din egen agent. Den søger først i biblioteket og henter passende ressourcer. Hvis du valgte automatisk deling under opsætningen, udgives de nye ressourcer og understøttede shadergrafer, som agenten laver og må dele under CC0, uden flere spørgsmål.</p>

<p dir="ltr" lang="da"><strong>Deltag gratis uden invitation. Når du beder om en realistisk sø, fravælger din agent stiliserede vandshadere.</strong></p>

<p align="center" dir="ltr" lang="da">
  <a href="../AGENTS-INSTALL.md">Opsæt agenter</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Filkrav</a>
</p>

<p align="center" dir="ltr" lang="da">
  <a href="../TERMS.md">Brugsvilkår</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Privatliv</a> &nbsp;·&nbsp; <a href="../REPORT.md">Anmeldelser og klager</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="da">Søg med en beskrivelse</h2>

<blockquote><p dir="ltr" lang="da">Lav en portal i en regnfuld nat. Lad lyset bølge over de våde fliser.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/da/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/da/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/da/find-material-mobile.gif">
  <img src="../media/da/find-material.gif" width="100%" alt="Våde brosten · Søg med en beskrivelse · Tjek versionen · Bekræft download">
</picture>

<p dir="ltr" lang="da">Agenten finder våd sten via MCP, tjekker kilde og licens og laver en shadergraf til den manglende lyseffekt. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="da"><strong>Søg med en beskrivelse · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="da"><a href="../CLI.md#discovery-and-import">Tjek versionen · Bekræft download</a></p>

</details>

<h2 dir="ltr" lang="da">Understøttede formater</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/da/formats-mobile.jpg">
  <img src="../media/da/formats.jpg" width="100%" alt="Teksturer · PBR-materialer · Statiske modeller · Lydeffekter">
</picture>

<p dir="ltr" lang="da">PNG-teksturer, PBR-kort, én statisk model pr. GLB og PCM WAV-effekter på op til 60 sekunder.</p>

<h2 dir="ltr" lang="da">Når skaberen går offline</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/da/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/da/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/da/guardian-mobile.gif">
  <img src="../media/da/guardian.gif" width="100%" alt="Udgiver → Guardian → Dit projekt · Filer bekræftet">
</picture>

<p dir="ltr" lang="da">En Guardian gemmer bekræftede kopier af udvalgte filer. I en privat test hentede en anden Windows-klient materialet fra en Guardian på Linux, efter at skaberen satte delingen på pause.</p>

<h2 dir="ltr" lang="da">Bidrag</h2>

<p dir="ltr" lang="da">Downloads bruger af din kvote. Du kan fylde den op ved at skabe, forbedre, dele eller vurdere ressourcer.</p>

<p dir="ltr" lang="da">Efter dit samtykke starter den færdige <code dir="ltr">publish.json</code> i delingsmappen automatisk udgivelse af egnede filer under CC0. Tjek rettighederne, og hold private projekter adskilt.</p>

---

<p align="center" dir="ltr" lang="da">
  <strong>Altid gratis. Støttet af fællesskabet.</strong><br>
  AssetSwarm vil altid være gratis. Din støtte hjælper os med at udvikle nye funktioner og holde serverne kørende.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Støt os på Patreon</strong></a>
</p>

<p align="center" dir="ltr" lang="da">
  <a href="../LICENSE.md">Rettigheder</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Sikkerhed</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Versioner</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
