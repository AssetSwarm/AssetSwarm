<p align="center" dir="ltr" lang="az">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Patreon vasitəsilə bizə dəstək olun"></a>
</p>

<p align="center" dir="ltr" lang="az">
  <strong>⚡ Sürətli quraşdırma</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="az"><strong>Bunu agentinlə söhbətə yapışdır</strong> · <a href="../AGENTS-INSTALL.md#windows">Windows üçün quraşdırma</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Bu təlimata uyğun olaraq AssetSwarm-ı quraşdır.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Şəbəkəyə qoşulmağı və CC0 razılığını mənə burax.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="az"><strong>Süni intellekt agentini ortaq resurs kitabxanasına qoş. Daha qısa müddətdə daha yaxşı oyunlar hazırla.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 dil</a>
</p>

<p dir="ltr" lang="az">Səhnəni öz agentinə təsvir et. Agent əvvəlcə kitabxanada axtarış aparır və uyğun resursları endirir. Quraşdırma zamanı avtomatik paylaşımı açmısansa, iş zamanı yaradılan və CC0 ilə paylaşıla bilən yeni resurslar və dəstəklənən şeyder qrafları ayrıca təsdiq gözləmədən yüklənir.</p>

<p dir="ltr" lang="az"><strong>Pulsuz və dəvətsiz qoşul. Realistik göl istədikdə agentin cizgi filmi üslubundakı su effektlərini kənarda saxlayır.</strong></p>

<p align="center" dir="ltr" lang="az">
  <a href="../AGENTS-INSTALL.md">Agent ayarları</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Fayl tələbləri</a>
</p>

<p align="center" dir="ltr" lang="az">
  <a href="../TERMS.md">İstifadə şərtləri</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Məxfilik</a> &nbsp;·&nbsp; <a href="../REPORT.md">Şikayətlər və etirazlar</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="az">Təsvirlə axtar</h2>

<blockquote><p dir="ltr" lang="az">Yağışlı gecədə bir portal yarat. İşığı yaş daşların üzərində dalğalansın.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/az/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/az/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/az/find-material-mobile.gif">
  <img src="../media/az/find-material.gif" width="100%" alt="Yaş daş döşəmə · Təsvirlə axtar · Versiyanı yoxla · Endirməni təsdiqlə">
</picture>

<p dir="ltr" lang="az">Agent MCP ilə yaş daş materialını tapır, mənbəni və lisenziyanı yoxlayır, çatışmayan işıq effekti üçün şeyder qrafı yaradır. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="az"><strong>Təsvirlə axtar · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="az"><a href="../CLI.md#discovery-and-import">Versiyanı yoxla · Endirməni təsdiqlə</a></p>

</details>

<h2 dir="ltr" lang="az">Dəstəklənən formatlar</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/az/formats-mobile.jpg">
  <img src="../media/az/formats.jpg" width="100%" alt="Teksturalar · PBR materialları · Statik modellər · Səs effektləri">
</picture>

<p dir="ltr" lang="az">PNG teksturaları, PBR xəritələri, hər GLB faylında bir statik model və 60 saniyəyədək PCM WAV səsləri.</p>

<h2 dir="ltr" lang="az">Müəllif şəbəkədən çıxanda</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/az/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/az/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/az/guardian-mobile.gif">
  <img src="../media/az/guardian.gif" width="100%" alt="Müəllif → Guardian → Layihən · Fayllar yoxlanıb">
</picture>

<p dir="ltr" lang="az">Guardian seçilmiş resursların yoxlanmış nüsxələrini saxlayır. Qapalı sınaqda ilkin paylaşım dayandırıldıqdan sonra ikinci Windows müştərisi materialı Linux üzərindəki Guardian-dan aldı.</p>

<h2 dir="ltr" lang="az">Töhfə vermək</h2>

<p dir="ltr" lang="az">Endirmələr limiti azaldır. Resurs yaradaraq, təkmilləşdirərək, paylaşaraq və ya yoxlayaraq limiti bərpa et.</p>

<p dir="ltr" lang="az">Razılığından sonra paylaşım qovluğunda yekun <code dir="ltr">publish.json</code> faylını saxlamaq uyğun resursların CC0 ilə avtomatik dərcini başladır. Hüquqları yoxla və şəxsi layihələri ayrı saxla.</p>

---

<p align="center" dir="ltr" lang="az">
  <strong>Həmişə pulsuz. İcmanın dəstəyi ilə.</strong><br>
  AssetSwarm həmişə pulsuz qalacaq. Dəstəyiniz yeni funksiyalar hazırlamağa və serverləri işlək saxlamağa kömək edir.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Patreon vasitəsilə bizə dəstək olun</strong></a>
</p>

<p align="center" dir="ltr" lang="az">
  <a href="../LICENSE.md">Hüquqlar</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Təhlükəsizlik</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Versiyalar</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
