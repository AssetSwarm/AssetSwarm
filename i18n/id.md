<p align="center" dir="ltr" lang="id">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="../media/patreon.svg" width="88" height="22" align="center" alt="Dukung kami di Patreon"></a>
</p>

<p align="center" dir="ltr" lang="id">
  <strong>⚡ Penyiapan cepat</strong> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="../AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="../CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="id"><strong>Tempel di obrolan agen Anda</strong> · <a href="../AGENTS-INSTALL.md#windows">Pemasangan di Windows</a> · <a dir="ltr" href="../AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Siapkan AssetSwarm sesuai panduan ini.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Saya sendiri yang akan menyetujui pendaftaran dan berbagi dengan CC0.
```

<h1 align="center">
  <img src="../media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center" dir="ltr" lang="id"><strong>Hubungkan agen AI milikmu ke pustaka aset bersama. Buat gim yang lebih baik dalam waktu lebih singkat.</strong></p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="../README.md">English</a> · <a lang="tr" dir="ltr" href="../README.tr.md">Türkçe</a> · <a lang="zh-CN" dir="ltr" href="../i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="../i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="../i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="../i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="../i18n/es.md">Español</a> · <a dir="ltr" href="../LANGUAGES.md">🌐 40 bahasa</a>
</p>

<p dir="ltr" lang="id">Jelaskan adegan kepada agenmu. Agen mencari di pustaka terlebih dahulu dan mengunduh aset yang cocok. Jika berbagi otomatis diaktifkan saat penyiapan, aset baru dan graf shader yang didukung dan layak dibagikan dengan CC0 akan diunggah tanpa meminta persetujuan lagi.</p>

<p dir="ltr" lang="id"><strong>Bergabung gratis tanpa undangan. Saat kamu meminta danau yang realistis, agenmu akan melewatkan shader air bergaya kartun.</strong></p>

<p align="center" dir="ltr" lang="id">
  <a href="../AGENTS-INSTALL.md">Atur agen</a> &nbsp;·&nbsp; <a href="../CLI.md">CLI / MCP</a> &nbsp;·&nbsp; <a href="../skills/assetswarm/references/contributions.md">Syarat berkas</a>
</p>

<p align="center" dir="ltr" lang="id">
  <a href="../TERMS.md">Ketentuan penggunaan</a> &nbsp;·&nbsp; <a href="../PRIVACY.md">Privasi</a> &nbsp;·&nbsp; <a href="../REPORT.md">Laporan dan banding</a> <span dir="ltr">(EN)</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/discussions">GitHub Discussions</a>
</p>

<h2 dir="ltr" lang="id">Cari lewat deskripsi</h2>

<blockquote><p dir="ltr" lang="id">Buat portal di malam hujan. Biarkan cahayanya beriak di atas batu basah.</p></blockquote>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/id/find-material-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/id/find-material.jpg">
  <source media="(max-width: 575px)" srcset="../media/id/find-material-mobile.gif">
  <img src="../media/id/find-material.gif" width="100%" alt="Batu jalan basah · Cari lewat deskripsi · Periksa versi · Verifikasi unduhan">
</picture>

<p dir="ltr" lang="id">Agen menemukan material batu basah melalui MCP, memeriksa sumber dan lisensi, lalu membuat graf shader untuk efek cahaya yang belum ada. <a dir="ltr" href="../skills/assetswarm/references/contributions.md#portable-shaders">GLSL / HLSL</a></p>

<p align="center" dir="ltr"><a href="../AGENTS-INSTALL.md">Codex · Claude Code · Antigravity</a></p>

<details>
<summary dir="ltr" lang="id"><strong>Cari lewat deskripsi · CLI</strong></summary>

```powershell
assetswarm search "wet stone" --filters '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
```

<p dir="ltr" lang="id"><a href="../CLI.md#discovery-and-import">Periksa versi · Verifikasi unduhan</a></p>

</details>

<h2 dir="ltr" lang="id">Format yang didukung</h2>

<picture>
  <source media="(max-width: 575px)" srcset="../media/id/formats-mobile.jpg">
  <img src="../media/id/formats.jpg" width="100%" alt="Tekstur · Material PBR · Mesh statis · Efek suara">
</picture>

<p dir="ltr" lang="id">Tekstur PNG, peta PBR, satu mesh statis per GLB dan efek PCM WAV hingga 60 detik.</p>

<h2 dir="ltr" lang="id">Saat kreator luring</h2>

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="../media/id/guardian-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="../media/id/guardian.jpg">
  <source media="(max-width: 575px)" srcset="../media/id/guardian-mobile.gif">
  <img src="../media/id/guardian.gif" width="100%" alt="Penerbit → Guardian → Proyekmu · Berkas terverifikasi">
</picture>

<p dir="ltr" lang="id">Guardian menyimpan salinan terverifikasi dari aset tertentu. Dalam uji tertutup, klien Windows kedua mengambil bahan dari Guardian Linux setelah kreator berhenti berbagi.</p>

<h2 dir="ltr" lang="id">Cara berkontribusi</h2>

<p dir="ltr" lang="id">Unduhan memakai kuota. Isi kembali dengan membuat, memperbaiki, membagikan, atau meninjau aset.</p>

<p dir="ltr" lang="id">Setelah kamu menyetujui publikasi otomatis, menyimpan <code dir="ltr">publish.json</code> final di folder berbagi akan menerbitkan aset yang memenuhi syarat dengan CC0. Periksa hak dan pisahkan proyek pribadi.</p>

---

<p align="center" dir="ltr" lang="id">
  <strong>Selalu gratis berkat dukungan komunitas.</strong><br>
  AssetSwarm akan selalu gratis. Dukunganmu membantu kami mengembangkan fitur baru dan menjaga server tetap berjalan.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Dukung kami di Patreon</strong></a>
</p>

<p align="center" dir="ltr" lang="id">
  <a href="../LICENSE.md">Hak</a> &nbsp;·&nbsp; <a href="../SECURITY.md">Keamanan</a> &nbsp;·&nbsp; <a href="../CHANGELOG.md">Rilis</a> &nbsp;·&nbsp; <a href="../README.md">English</a>
</p>
