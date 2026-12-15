<p align="center" dir="ltr" lang="fr">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Soutenez-nous sur Patreon"></a>
</p>

<p align="center" dir="ltr" lang="fr">
  <strong>⚡ Installation rapide</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="fr"><strong>Collez ce texte dans le chat de votre agent</strong> · <a href="../AGENTS-INSTALL.md#windows">Installation sous Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Configure AssetSwarm en suivant ce guide.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Laisse-moi rejoindre le réseau et valider le partage sous CC0.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="fr"><strong>Reliez votre agent IA à une bibliothèque de ressources partagée. Créez de meilleurs jeux en moins de temps.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 langues</a>
</p>

<p dir="ltr" lang="fr">Décrivez la scène à votre propre agent. Il cherche d’abord dans la bibliothèque et télécharge les ressources adaptées. Si vous avez activé le partage automatique lors de la configuration, les nouvelles ressources et les graphes de shaders compatibles créés en cours de route et admissibles sous CC0 sont publiés sans nouvelle demande.</p>

<p dir="ltr" lang="fr"><strong>Rejoignez la bibliothèque gratuitement, sans invitation. Pour un lac réaliste, votre agent écarte les shaders d’eau stylisés.</strong></p>

<p align="center" dir="ltr" lang="fr">
  <a href="../AGENTS-INSTALL.md">Configurer les agents</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Formats</a>
</p>

<p align="center" dir="ltr" lang="fr">
  <a href="../TERMS.md">Conditions d’utilisation</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Confidentialité</a> &nbsp;·&nbsp; <a href="../REPORT.md">Signalements et recours</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="fr">Rechercher par description</h2>

<blockquote><p dir="ltr" lang="fr">Crée un portail sous la pluie, de nuit. Fais onduler sa lumière sur les dalles mouillées.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/fr/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/fr/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/fr/find-material-mobile.gif">
  <img src="../media/fr/find-material.gif" width="100%" alt="Pavés mouillés · Rechercher par description · Examiner la version · Vérifier le téléchargement">
</picture>

<p dir="ltr" lang="fr">L’agent trouve la pierre mouillée via MCP, vérifie sa provenance et sa licence, puis crée un graphe de shader pour l’effet lumineux manquant. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="fr"><strong>Rechercher par description · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="fr"><a href="../CLI.md#discovery-and-import">Examiner la version · Vérifier le téléchargement</a></p>

</details>

<h2 dir="ltr" lang="fr">Formats acceptés</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/fr/formats-mobile.jpg">
  <img src="../media/fr/formats.jpg" width="100%" alt="Textures · Matériaux PBR · Maillages statiques · Effets sonores">
</picture>

<p dir="ltr" lang="fr">Textures PNG, cartes PBR, un maillage statique par GLB et effets PCM WAV de 60 secondes maximum.</p>

<h2 dir="ltr" lang="fr">Quand le créateur se déconnecte</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/fr/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/fr/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/fr/guardian-mobile.gif">
  <img src="../media/fr/guardian.gif" width="100%" alt="Auteur → Guardian → Votre projet · Fichiers vérifiés">
</picture>

<p dir="ltr" lang="fr">Un Guardian conserve des copies vérifiées de certaines ressources. Lors d’un test privé, un second client Windows a récupéré le matériau depuis un Guardian Linux après la mise en pause du partage initial.</p>

<h2 dir="ltr" lang="fr">Contribuer</h2>

<p dir="ltr" lang="fr">Les téléchargements utilisent votre quota. Créer, améliorer, partager ou vérifier des ressources permet de le reconstituer.</p>

<p dir="ltr" lang="fr">Après votre accord, le fichier final <code dir="ltr">publish.json</code> dans le dossier de partage déclenche la publication automatique sous CC0. Vérifiez vos droits et gardez les projets privés ailleurs.</p>

---

<p align="center" dir="ltr" lang="fr">
  <strong>Gratuit pour toujours, avec le soutien de la communauté.</strong><br>
  AssetSwarm restera gratuit. Votre soutien nous aide à développer de nouvelles fonctionnalités et à faire tourner les serveurs.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Soutenez-nous sur Patreon</strong></a>
</p>

<p align="center" dir="ltr" lang="fr">
  <a href="../LICENSE.md">Droits</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Sécurité</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Versions</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
