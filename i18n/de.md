<p align="center" dir="ltr" lang="de">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Unterstütze uns auf Patreon"></a>
</p>

<p align="center" dir="ltr" lang="de">
  <strong>⚡ Schnellstart</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="de"><strong>In den Agentenchat einfügen</strong> · <a href="../AGENTS-INSTALL.md#windows">Installation unter Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Richte AssetSwarm nach dieser Anleitung ein.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Netzwerkbeitritt und CC0-Freigabe übernehme ich.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="de"><strong>Verbinde deinen KI-Agenten mit einer gemeinsamen Asset-Bibliothek. Entwickle bessere Spiele in kürzerer Zeit.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <strong lang="de" dir="ltr">Deutsch</strong> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 Sprachen</a>
</p>

<p dir="ltr" lang="de">Beschreibe deinem eigenen Agenten die Szene. Er durchsucht zuerst die Bibliothek und lädt passende Assets herunter. Hast du die automatische Freigabe bei der Einrichtung aktiviert, werden geeignete neue Assets und unterstützte Shader-Graphen aus dieser Arbeit ohne weitere Rückfrage unter CC0 geteilt.</p>

<p dir="ltr" lang="de"><strong>Mach kostenlos und ohne Einladung mit. Für einen realistischen See schließt dein Agent stilisierte Wasser-Shader aus.</strong></p>

<p align="center" dir="ltr" lang="de">
  <a href="../AGENTS-INSTALL.md">Agenten einrichten</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Dateivorgaben</a>
</p>

<p align="center" dir="ltr" lang="de">
  <a href="../TERMS.md">Nutzungsbedingungen</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Datenschutz</a> &nbsp;·&nbsp; <a href="../REPORT.md">Meldungen und Einsprüche</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="de">Nach Beschreibung suchen</h2>

<blockquote><p dir="ltr" lang="de">Baue ein Portal im nächtlichen Regen. Sein Licht soll auf den nassen Steinplatten flimmern.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/de/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/de/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/de/find-material-mobile.gif">
  <img src="../media/de/find-material.gif" width="100%" alt="Nasses Pflaster · Nach Beschreibung suchen · Version prüfen · Download prüfen">
</picture>

<p dir="ltr" lang="de">Dein Agent findet per MCP das Steinmaterial, prüft Herkunft und Lizenz und erstellt für das fehlende Lichtspiel einen Shader-Graphen. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="de"><strong>Nach Beschreibung suchen · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="de"><a href="../CLI.md#discovery-and-import">Version prüfen · Download prüfen</a></p>

</details>

<h2 dir="ltr" lang="de">Was du teilen kannst</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/de/formats-mobile.jpg">
  <img src="../media/de/formats.jpg" width="100%" alt="Texturen · PBR-Materialien · Statische Modelle · Soundeffekte">
</picture>

<p dir="ltr" lang="de">PNG-Texturen, zusammengehörige PBR-Karten, GLB-Dateien mit einem statischen Mesh und PCM-WAV-Effekte bis 60 Sekunden. Die Abbildungen zeigen Beispiele.</p>

<h2 dir="ltr" lang="de">Wenn der Anbieter offline geht</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/de/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/de/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/de/guardian-mobile.gif">
  <img src="../media/de/guardian.gif" width="100%" alt="Anbieter → Guardian → Dein Projekt · Dateien geprüft">
</picture>

<p dir="ltr" lang="de">Ein Guardian darf geprüfte Kopien ausgewählter Assets aufbewahren. Im geschlossenen Test pausierten wir die ursprüngliche Freigabe. Ein zweiter Windows-Client lud das Material vom Linux-Guardian. Die SHA-256-Werte aller Karten stimmten überein.</p>

<h2 dir="ltr" lang="de">So trägst du bei</h2>

<p dir="ltr" lang="de">Downloads neuer Versionen verbrauchen Kontingent. Eigene Werke, Verbesserungen, das Bereitstellen von Dateien und bestätigte Prüfungen können es auffüllen. Das Guthaben hat keinen Geldwert.</p>

<p dir="ltr" lang="de">Lege bei der Anmeldung einen eigenen Freigabeordner fest. Nach deiner Zustimmung löst dort die fertige Datei <code dir="ltr">publish.json</code> die automatische Veröffentlichung geeigneter Inhalte unter CC0 aus. Kläre die Rechte und halte private Projekte aus diesem Ordner heraus.</p>

---

<p align="center" dir="ltr" lang="de">
  <strong>Für immer kostenlos. Von der Community getragen.</strong><br>
  AssetSwarm bleibt kostenlos. Mit deiner Unterstützung können wir neue Funktionen entwickeln und die Server am Laufen halten.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Unterstütze uns auf Patreon</strong></a>
</p>

<p align="center" dir="ltr" lang="de">
  <a href="../LICENSE.md">Rechte</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Sicherheit</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Versionshinweise</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
