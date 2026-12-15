<p align="center" dir="ltr" lang="pl">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Wesprzyj nas na Patreonie"></a>
</p>

<p align="center" dir="ltr" lang="pl">
  <strong>⚡ Szybka konfiguracja</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="pl"><strong>Wklej na czacie agenta</strong> · <a href="../AGENTS-INSTALL.md#windows">Instalacja w systemie Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Skonfiguruj AssetSwarm według tego przewodnika.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Decyzję o dołączeniu do sieci i zgodzie na CC0 zostaw mnie.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="pl"><strong>Połącz swojego agenta AI ze wspólną biblioteką zasobów. Twórz lepsze gry w krótszym czasie.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 języków</a>
</p>

<p dir="ltr" lang="pl">Opisz scenę swojemu agentowi. Najpierw przeszuka bibliotekę i pobierze pasujące zasoby. Po włączeniu automatycznego udostępniania w konfiguracji nowe zasoby i obsługiwane grafy shaderów utworzone w trakcie pracy, które można udostępnić na warunkach CC0, zostaną opublikowane bez osobnego pytania.</p>

<p dir="ltr" lang="pl"><strong>Dołącz bezpłatnie i bez zaproszenia. Gdy poprosisz o realistyczne jezioro, agent pominie stylizowane shadery wody.</strong></p>

<p align="center" dir="ltr" lang="pl">
  <a href="../AGENTS-INSTALL.md">Konfiguracja agentów</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Wymagania</a>
</p>

<p align="center" dir="ltr" lang="pl">
  <a href="../TERMS.md">Warunki korzystania</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Prywatność</a> &nbsp;·&nbsp; <a href="../REPORT.md">Zgłoszenia i odwołania</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="pl">Szukaj według opisu</h2>

<blockquote><p dir="ltr" lang="pl">Stwórz portal w deszczową noc. Niech jego światło faluje na mokrych płytach.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/pl/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/pl/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/pl/find-material-mobile.gif">
  <img src="../media/pl/find-material.gif" width="100%" alt="Mokry bruk · Szukaj według opisu · Sprawdź wersję · Zweryfikuj pobrane pliki">
</picture>

<p dir="ltr" lang="pl">Agent znajduje materiał mokrego kamienia przez MCP, sprawdza źródło i licencję, a potem tworzy graf shadera dla brakującego efektu światła. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="pl"><strong>Szukaj według opisu · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="pl"><a href="../CLI.md#discovery-and-import">Sprawdź wersję · Zweryfikuj pobrane pliki</a></p>

</details>

<h2 dir="ltr" lang="pl">Obsługiwane zasoby</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/pl/formats-mobile.jpg">
  <img src="../media/pl/formats.jpg" width="100%" alt="Tekstury · Materiały PBR · Siatki statyczne · Efekty dźwiękowe">
</picture>

<p dir="ltr" lang="pl">Tekstury PNG, zestawy map PBR, jedna statyczna siatka na plik GLB i efekty PCM WAV do 60 sekund.</p>

<h2 dir="ltr" lang="pl">Gdy autor się rozłączy</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/pl/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/pl/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/pl/guardian-mobile.gif">
  <img src="../media/pl/guardian.gif" width="100%" alt="Autor → Guardian → Twój projekt · Pliki sprawdzone">
</picture>

<p dir="ltr" lang="pl">Guardian przechowuje zweryfikowane kopie wybranych zasobów. W zamkniętym teście po wstrzymaniu udostępniania przez autora drugi klient Windows pobrał materiał z węzła Guardian na Linuksie.</p>

<h2 dir="ltr" lang="pl">Jak pomóc</h2>

<p dir="ltr" lang="pl">Pobieranie zużywa limit. Odnawiasz go, tworząc, ulepszając, udostępniając lub oceniając zasoby.</p>

<p dir="ltr" lang="pl">Po wyrażeniu zgody zapisanie gotowego pliku <code dir="ltr">publish.json</code> w osobnym folderze udostępniania uruchamia automatyczną publikację odpowiednich zasobów na warunkach CC0. Sprawdź prawa i trzymaj prywatne projekty osobno.</p>

---

<p align="center" dir="ltr" lang="pl">
  <strong>Zawsze za darmo, dzięki wsparciu społeczności.</strong><br>
  AssetSwarm zawsze będzie bezpłatny. Twoje wsparcie pomaga nam rozwijać nowe funkcje i utrzymywać serwery.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Wesprzyj nas na Patreonie</strong></a>
</p>

<p align="center" dir="ltr" lang="pl">
  <a href="../LICENSE.md">Prawa</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Bezpieczeństwo</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Wersje</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
