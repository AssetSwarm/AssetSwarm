<p align="center" dir="ltr" lang="ms">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Sokong kami di Patreon"></a>
</p>

<p align="center" dir="ltr" lang="ms">
  <strong>⚡ Persediaan pantas</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="ms"><strong>Tampal dalam sembang ejen anda</strong> · <a href="../AGENTS-INSTALL.md#windows">Pemasangan pada Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Sediakan AssetSwarm mengikut panduan ini.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Biar saya sendiri mengesahkan penyertaan rangkaian dan perkongsian di bawah CC0.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="ms"><strong>Hubungkan ejen AI anda dengan pustaka aset bersama. Hasilkan permainan yang lebih baik dalam masa yang lebih singkat.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 bahasa</a>
</p>

<p dir="ltr" lang="ms">Terangkan babak kepada ejen anda. Ejen mencari dalam pustaka dahulu dan memuat turun aset yang sesuai. Jika perkongsian automatik diaktifkan semasa persediaan, aset baharu dan graf shader yang disokong yang dihasilkan dan layak dikongsi di bawah CC0 akan dimuat naik tanpa pengesahan lagi.</p>

<p dir="ltr" lang="ms"><strong>Sertai secara percuma tanpa jemputan. Jika anda meminta tasik yang realistik, ejen anda akan mengetepikan shader air bergaya kartun.</strong></p>

<p align="center" dir="ltr" lang="ms">
  <a href="../AGENTS-INSTALL.md">Tetapan ejen</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Syarat fail</a>
</p>

<p align="center" dir="ltr" lang="ms">
  <a href="../TERMS.md">Syarat penggunaan</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Privasi</a> &nbsp;·&nbsp; <a href="../REPORT.md">Laporan dan rayuan</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="ms">Cari melalui penerangan</h2>

<blockquote><p dir="ltr" lang="ms">Bina portal pada malam hujan. Biarkan cahayanya beralun di atas batu basah.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/ms/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/ms/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/ms/find-material-mobile.gif">
  <img src="../media/ms/find-material.gif" width="100%" alt="Turapan batu basah · Cari melalui penerangan · Semak versi · Sahkan muat turun">
</picture>

<p dir="ltr" lang="ms">Ejen mencari bahan batu basah melalui MCP, menyemak sumber dan lesen, kemudian membina graf shader untuk kesan cahaya yang diperlukan. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="ms"><strong>Cari melalui penerangan · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="ms"><a href="../CLI.md#discovery-and-import">Semak versi · Sahkan muat turun</a></p>

</details>

<h2 dir="ltr" lang="ms">Format yang disokong</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/ms/formats-mobile.jpg">
  <img src="../media/ms/formats.jpg" width="100%" alt="Tekstur · Bahan PBR · Model statik · Kesan bunyi">
</picture>

<p dir="ltr" lang="ms">Tekstur PNG, set peta PBR, satu jejaring statik bagi setiap GLB dan kesan PCM WAV sehingga 60 saat.</p>

<h2 dir="ltr" lang="ms">Apabila pencipta di luar talian</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/ms/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/ms/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/ms/guardian-mobile.gif">
  <img src="../media/ms/guardian.gif" width="100%" alt="Penerbit → Guardian → Projek anda · Fail disahkan">
</picture>

<p dir="ltr" lang="ms">Guardian menyimpan salinan aset terpilih yang disahkan. Dalam ujian tertutup, klien Windows kedua menerima bahan daripada Guardian di Linux selepas perkongsian asal dijeda.</p>

<h2 dir="ltr" lang="ms">Cara menyumbang</h2>

<p dir="ltr" lang="ms">Muat turun menggunakan kuota. Tambah semula dengan mencipta, menambah baik, berkongsi atau menyemak aset.</p>

<p dir="ltr" lang="ms">Selepas persetujuan anda, menyimpan <code dir="ltr">publish.json</code> muktamad dalam folder perkongsian mencetuskan penerbitan automatik aset yang layak di bawah CC0. Semak hak dan asingkan projek peribadi.</p>

---

<p align="center" dir="ltr" lang="ms">
  <strong>Percuma selamanya dengan sokongan komuniti.</strong><br>
  AssetSwarm akan sentiasa percuma. Sokongan anda membantu kami membangunkan ciri baharu dan memastikan pelayan terus beroperasi.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Sokong kami di Patreon</strong></a>
</p>

<p align="center" dir="ltr" lang="ms">
  <a href="../LICENSE.md">Hak</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Keselamatan</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Keluaran</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
