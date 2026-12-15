<p align="center" dir="ltr" lang="nb">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Støtt oss på Patreon"></a>
</p>

<p align="center" dir="ltr" lang="nb">
  <strong>⚡ Hurtigoppsett</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="nb"><strong>Lim inn i chatten med agenten din</strong> · <a href="../AGENTS-INSTALL.md#windows">Installasjon på Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Sett opp AssetSwarm etter denne veiledningen.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Jeg godkjenner selv nettverkstilknytning og deling under CC0.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="nb"><strong>Koble KI-agenten din til et felles bibliotek med spillressurser. Lag bedre spill på kortere tid.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 språk</a>
</p>

<p dir="ltr" lang="nb">Beskriv scenen for din egen agent. Den søker først i biblioteket og laster ned passende ressurser. Hvis du valgte automatisk deling under oppsettet, publiseres nye ressurser og støttede shadergrafer agenten lager og kan dele under CC0 uten nye spørsmål.</p>

<p dir="ltr" lang="nb"><strong>Bli med gratis uten invitasjon. Når du ber om en realistisk innsjø, velger agenten din bort stiliserte vannshadere.</strong></p>

<p align="center" dir="ltr" lang="nb">
  <a href="../AGENTS-INSTALL.md">Agentoppsett</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Filkrav</a>
</p>

<p align="center" dir="ltr" lang="nb">
  <a href="../TERMS.md">Bruksvilkår</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Personvern</a> &nbsp;·&nbsp; <a href="../REPORT.md">Rapporter og klager</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="nb">Søk med en beskrivelse</h2>

<blockquote><p dir="ltr" lang="nb">Lag en portal i en regnfull natt. La lyset bølge over de våte steinhellene.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/nb/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/nb/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/nb/find-material-mobile.gif">
  <img src="../media/nb/find-material.gif" width="100%" alt="Våt brostein · Søk med en beskrivelse · Sjekk versjonen · Kontroller nedlastingen">
</picture>

<p dir="ltr" lang="nb">Agenten finner våt stein via MCP, sjekker opphav og lisens og lager en shadergraf til lyseffekten som mangler. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="nb"><strong>Søk med en beskrivelse · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="nb"><a href="../CLI.md#discovery-and-import">Sjekk versjonen · Kontroller nedlastingen</a></p>

</details>

<h2 dir="ltr" lang="nb">Støttede formater</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/nb/formats-mobile.jpg">
  <img src="../media/nb/formats.jpg" width="100%" alt="Teksturer · PBR-materialer · Statiske modeller · Lydeffekter">
</picture>

<p dir="ltr" lang="nb">PNG-teksturer, PBR-kart, én statisk modell per GLB og PCM WAV-effekter på opptil 60 sekunder.</p>

<h2 dir="ltr" lang="nb">Når skaperen kobler fra</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/nb/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/nb/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/nb/guardian-mobile.gif">
  <img src="../media/nb/guardian.gif" width="100%" alt="Utgiver → Guardian → Prosjektet ditt · Filer bekreftet">
</picture>

<p dir="ltr" lang="nb">En Guardian lagrer bekreftede kopier av utvalgte ressurser. I en privat test hentet en annen Windows-klient materialet fra en Guardian på Linux etter at skaperen satte delingen på pause.</p>

<h2 dir="ltr" lang="nb">Bidra</h2>

<p dir="ltr" lang="nb">Nedlastinger bruker av kvoten. Fyll den opp ved å lage, forbedre, dele eller vurdere ressurser.</p>

<p dir="ltr" lang="nb">Etter samtykke utløser en ferdig <code dir="ltr">publish.json</code> i delingsmappen automatisk publisering av egnede filer under CC0. Sjekk rettighetene og hold private prosjekter adskilt.</p>

---

<p align="center" dir="ltr" lang="nb">
  <strong>Alltid gratis. Støttet av fellesskapet.</strong><br>
  AssetSwarm vil alltid være gratis. Med din støtte kan vi utvikle nye funksjoner og holde serverne i gang.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Støtt oss på Patreon</strong></a>
</p>

<p align="center" dir="ltr" lang="nb">
  <a href="../LICENSE.md">Rettigheter</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Sikkerhet</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Versjoner</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
