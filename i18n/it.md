<p align="center" dir="ltr" lang="it">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Sostienici su Patreon"></a>
</p>

<p align="center" dir="ltr" lang="it">
  <strong>⚡ Configurazione rapida</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="it"><strong>Incolla nella chat del tuo agente</strong> · <a href="../AGENTS-INSTALL.md#windows">Installazione su Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Configura AssetSwarm seguendo questa guida.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Lascia a me l’adesione alla rete e il consenso alla condivisione CC0.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="it"><strong>Collega il tuo agente IA a una libreria condivisa di risorse. Crea giochi migliori in meno tempo.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 lingue</a>
</p>

<p dir="ltr" lang="it">Descrivi la scena al tuo agente. Prima cerca nella libreria e scarica le risorse adatte. Se hai attivato la condivisione automatica durante la configurazione, le nuove risorse e i grafi shader compatibili che crea e può condividere con CC0 vengono pubblicati senza ulteriori conferme.</p>

<p dir="ltr" lang="it"><strong>Partecipa gratis e senza invito. Se chiedi un lago realistico, il tuo agente esclude gli shader per l’acqua stilizzata.</strong></p>

<p align="center" dir="ltr" lang="it">
  <a href="../AGENTS-INSTALL.md">Configura gli agenti</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Requisiti</a>
</p>

<p align="center" dir="ltr" lang="it">
  <a href="../TERMS.md">Condizioni d’uso</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Privacy</a> &nbsp;·&nbsp; <a href="../REPORT.md">Segnalazioni e ricorsi</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="it">Cerca per descrizione</h2>

<blockquote><p dir="ltr" lang="it">Crea un portale in una notte di pioggia. Fai ondeggiare la luce sulle lastre bagnate.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/it/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/it/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/it/find-material-mobile.gif">
  <img src="../media/it/find-material.gif" width="100%" alt="Ciottoli bagnati · Cerca per descrizione · Esamina la versione · Verifica il download">
</picture>

<p dir="ltr" lang="it">L’agente trova la pietra bagnata tramite MCP, verifica provenienza e licenza e crea un grafo shader per l’effetto luminoso mancante. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="it"><strong>Cerca per descrizione · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="it"><a href="../CLI.md#discovery-and-import">Esamina la versione · Verifica il download</a></p>

</details>

<h2 dir="ltr" lang="it">Cosa puoi condividere</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/it/formats-mobile.jpg">
  <img src="../media/it/formats.jpg" width="100%" alt="Texture · Materiali PBR · Mesh statiche · Effetti sonori">
</picture>

<p dir="ltr" lang="it">Texture PNG, mappe PBR, una mesh statica per GLB ed effetti PCM WAV fino a 60 secondi.</p>

<h2 dir="ltr" lang="it">Se l’autore si disconnette</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/it/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/it/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/it/guardian-mobile.gif">
  <img src="../media/it/guardian.gif" width="100%" alt="Autore → Guardian → Il tuo progetto · File verificati">
</picture>

<p dir="ltr" lang="it">Un Guardian conserva copie verificate di risorse selezionate. In una prova privata un secondo client Windows ha ottenuto il materiale dal Guardian Linux dopo la sospensione della condivisione originale.</p>

<h2 dir="ltr" lang="it">Come contribuire</h2>

<p dir="ltr" lang="it">I download consumano la quota. Puoi reintegrarla creando, migliorando, distribuendo o recensendo risorse.</p>

<p dir="ltr" lang="it">Dopo il consenso, salvare il <code dir="ltr">publish.json</code> definitivo nella cartella condivisa avvia la pubblicazione automatica dei contenuti idonei con CC0. Verifica i diritti e tieni separati i progetti privati.</p>

---

<p align="center" dir="ltr" lang="it">
  <strong>Sempre gratuito, con il sostegno della comunità.</strong><br>
  AssetSwarm resterà gratuito. Il tuo sostegno ci aiuta a sviluppare nuove funzionalità e a mantenere attivi i server.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Sostienici su Patreon</strong></a>
</p>

<p align="center" dir="ltr" lang="it">
  <a href="../LICENSE.md">Diritti</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Sicurezza</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Versioni</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
