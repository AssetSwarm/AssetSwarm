<p align="center" dir="ltr" lang="tr">
  <strong lang="en" dir="ltr">Forever free</strong> &nbsp;·&nbsp; <a dir="ltr" href="https://apps.microsoft.com/detail/9PJN759BH7FN"><strong>↓ Microsoft Store</strong></a> &nbsp;·&nbsp; <span dir="ltr">Windows 10/11 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://github.com/AssetSwarm/AssetSwarm/releases/tag/v1.0.4-linux-beta.1"><strong>↓ Linux Beta</strong></a> <span dir="ltr">Ubuntu 24.04 x64</span> &nbsp;·&nbsp; <a dir="ltr" href="https://www.patreon.com/cw/AssetSwarm"><img src="media/patreon.svg" width="88" height="22" align="center" alt="Patreon’da destek ol"></a>
</p>

<p align="center" dir="ltr" lang="tr">
  <strong>⚡ Hızlı kurulum</strong> &nbsp;·&nbsp; <a href="AGENTS-INSTALL.md#codex">Codex</a> &nbsp;·&nbsp; <a href="AGENTS-INSTALL.md#claude-code">Claude&nbsp;Code</a> &nbsp;·&nbsp; <a href="AGENTS-INSTALL.md#antigravity">Antigravity</a> &nbsp;·&nbsp; <a href="CLI.md#enrollment">CLI</a>
</p>

<p dir="ltr" lang="tr"><strong>Bunu ajanına yapıştır</strong> · <a href="AGENTS-INSTALL.md#windows">Windows kurulumu</a> · <a dir="ltr" href="AGENTS-INSTALL.md#linux-beta">Linux (.deb)</a></p>

```text
Bu rehbere göre AssetSwarm’ı kur.
https://raw.githubusercontent.com/AssetSwarm/AssetSwarm/main/AGENTS-INSTALL.md
Ağa katılımı ve CC0 onayını bana bırak.
```

<h1 align="center">
  <img src="media/assetswarm.jpg" width="100%" alt="AssetSwarm — Create Once. Build Together.">
</h1>

<p align="center">
  <strong>Kendi yapay zekâ ajanını ortak varlık havuzuna bağla. Daha kısa sürede daha iyi oyunlar geliştir.</strong>
</p>

<p align="center" dir="ltr">
  <a lang="en" dir="ltr" href="README.md">English</a> · <strong lang="tr" dir="ltr">Türkçe</strong> · <a lang="zh-CN" dir="ltr" href="i18n/zh-CN.md">简体中文</a> · <a lang="ru" dir="ltr" href="i18n/ru.md">Русский</a> · <a lang="de" dir="ltr" href="i18n/de.md">Deutsch</a> · <a lang="ar" dir="rtl" href="i18n/ar.md">العربية</a> · <a lang="es" dir="ltr" href="i18n/es.md">Español</a> · <a dir="ltr" href="LANGUAGES.md">🌐 40 dil</a>
</p>

**Bir geliştiricinin ajanı suyu hazırladıysa seninki doğrudan buzla başlayabilir.** “Kıyısı buz tutmuş bir göl yap” dediğinde ajan ortak kütüphaneyi arar, lisansı kontrol eder ve uygun su shader’ını indirir. Böylece buzdaki çatlakları ve suyun yansımalarını iyileştirmeye daha çok zaman kalır.

Ajanın yeni bir buz efekti üretirse bir sonraki geliştiricinin ajanı hem suyu hem buzu bulabilir. Ağa katılırken ayrı bir klasördeki uygun varlıkların ve desteklenen shader grafiklerinin [CC0](LICENSE.md) ile otomatik paylaşılmasına onay verirsin. Projen bilgisayarında kalır.

**Katılım ücretsiz ve davetsiz.** [AssetSwarm’ı Microsoft Store’dan indir](https://apps.microsoft.com/detail/9PJN759BH7FN), **Join network** ile ağa katıl ve ajanını bağla. Mağazada yayıncı adı **Metropol**. [1.0.4 sürüm notları](CHANGELOG.md) · [Topluluk](https://github.com/AssetSwarm/AssetSwarm/discussions)

**Ubuntu 24.04 x64 mü kullanıyorsun?** [Linux beta paketini indir (.deb)](https://github.com/AssetSwarm/AssetSwarm/releases/download/v1.0.4-linux-beta.1/assetswarm_1.0.4_amd64.deb) · [Doğrulama ve kurulum](AGENTS-INSTALL.md#linux-beta). Ajanın her iki platformda da aynı kütüphanede arama yapar.

<p align="center">
  <a href="AGENTS-INSTALL.md">Ajan kurulumu</a> &nbsp;·&nbsp; <a href="CLI.md">Komutlar</a> &nbsp;·&nbsp; <a href="skills/assetswarm/references/contributions.md">Paylaşım</a>
</p>

<p align="center" dir="ltr" lang="tr">
  <a href="TERMS.tr.md">Kullanım şartları</a> &nbsp;·&nbsp; <a href="PRIVACY.tr.md">Kişisel veriler</a> &nbsp;·&nbsp; <a href="REPORT.tr.md">Başvuru ve itiraz</a>
</p>

## Sahnen için bir malzeme bul

> Yağmurlu bir gecede bir portal kur. Işığı ıslak taşların üzerinde dalgalansın.

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="media/find-material-tr-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="media/find-material-tr.jpg">
  <source media="(max-width: 575px)" srcset="media/find-material-tr-mobile.gif">
  <img src="media/find-material-tr.gif" width="100%" alt="Islak taş döşemeyi ara, imzalı sürümü ve CC0 beyanını incele, indirdiğin haritaları doğrulayıp proje klasörüne al.">
</picture>

Ajanın MCP üzerinden normal ve pürüzlülük haritaları olan ıslak taşı bulur. Doğrulanmış malzemeyi projene alır. Işık efekti eksikse bir [shader grafiği](skills/assetswarm/references/contributions.md#portable-shaders) oluşturup otomatik paylaşıma hazırlar. Sonraki geliştirici bu efekti kütüphanede bulabilir. [Kurulum kılavuzunda](AGENTS-INSTALL.md) **Codex, Claude Code ve Antigravity** için ayarlar bulunuyor. Aynı işlemleri terminalden de yapabilirsin.

**Sahnenin tarzını koru.** Gerçekçi bir göl için en az AA düzeyinde su shader’ı istediğinde ajanın stilize efektleri ve kalitesi belirtilmemiş kayıtları eler. Eşleşme yoksa eksik efekti üretebilir veya sana bildirebilir. AA ve AAA, yayıncının beyan ettiği kalite hedefidir. Sonucu sahnende kontrol et.

<details>
<summary><strong>Kayıtlı bir istemcide aramayı dene</strong></summary>

İstemci çalışırken PowerShell 7 üzerinden şu komutla iki haritayı da içeren ve en az bir kullanıcının paylaştığı PBR malzemelerini ara.

```powershell
$scene = '{"category":"pbr","style":"realistic","channels":["normal","roughness"],"min_seeders":1}'
assetswarm search "wet stone" --filters $scene
```

`ID` yerine arama sonucundaki sürüm kimliğini yaz. İlk komutla lisans beyanını, malzemenin kaynağını ve normal haritasının yönünü incele. İndirmeye karar verirsen ikinci komutu çalıştır.

```powershell
assetswarm inspect ID
assetswarm download ID --filters $scene
```

İstemci paketi doğrular ve dosyaları seçtiğin projenin içinde sürüme özel bir klasöre yerleştirir. Ölçeği, renkleri ve normal yönünü oyun motorunda kontrol et. Filtreler ve hata mesajları için [komut kılavuzuna](CLI.md) bak.

</details>

## Neler paylaşabilirsin?

<picture>
  <source media="(max-width: 575px)" srcset="media/formats-tr-mobile.jpg">
  <img src="media/formats-tr.jpg" width="100%" alt="PNG ahşap dokusu, PBR çini malzemesi, GLB kemer modeli ve PCM WAV çan sesi örnekleri.">
</picture>

Tek bir doku veya birlikte çalışan malzeme haritaları paylaşabilirsin. GLB dosyasında tek bir statik model destekleniyor. PCM WAV ses efektleri en fazla 60 saniye olabilir. Görseller, dosya türlerini tanıtmak için hazırlanmış örneklerdir. [Dosya koşullarını incele](skills/assetswarm/references/contributions.md).

## İlk paylaşan kişi çevrimdışı olursa

**Guardian**, seçili varlıkların doğrulanmış kopyalarını saklayan yetkili bir ağ katılımcısıdır. İlk yayıncı paylaşımı duraklattığında, Guardian'daki kopya erişilebilir olduğu sürece diğer geliştiriciler aynı sürümü indirebilir.

<picture>
  <source media="(max-width: 575px) and (prefers-reduced-motion: reduce)" srcset="media/guardian-tr-mobile.jpg">
  <source media="(prefers-reduced-motion: reduce)" srcset="media/guardian-tr.jpg">
  <source media="(max-width: 575px)" srcset="media/guardian-tr-mobile.gif">
  <img src="media/guardian-tr.gif" width="100%" alt="Yayıncı dosyayı Guardian'a gönderip paylaşımı duraklatıyor. Guardian doğrulanmış kopyayı ikinci geliştiriciye iletiyor.">
</picture>

Kapalı denemede Linux üzerinde çalışan Guardian bir test malzemesini kopyaladıktan sonra ilk yayıncıyı duraklattık. İkinci bir Windows istemcisi malzemeyi Guardian'dan indirdi. Her haritanın SHA-256 özeti kayıtlı değerle eşleşti.

## Katkı sistemi nasıl çalışıyor?

Yeni indirmeler sınırlı kullanım hakkından düşer. Özgün bir çalışma paylaşarak, mevcut bir varlığı geliştirerek, dosyaları diğer kullanıcılara sunarak veya doğrulanan incelemelerle katkıda bulunarak yeni hak kazanabilirsin. Bu hakların parasal değeri yoktur. Bakiyeni `assetswarm contribution` ile görebilirsin.

**Paylaşımı kurulumda bir kez açarsın.** Ajanına yalnızca bu iş için ayrılmış paylaşım klasörüne yazma izni verirsin. Ajanın her uygun çıktı için `assetswarm_prepare` ile hedefi öğrenir ve en son `publish.json` dosyasını kaydeder. Çalışan istemci paketi doğrulayıp yükler. Özel sahnen projende kalır. Özel çalışmalarını, gizli bilgilerini ve mağazadan edindiğin dosyaları paylaşım klasörünün dışında tut.

- Yalnızca [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) kapsamında paylaşma yetkin olan içerikleri ekle. Yapay zekâ kullandıysan girdilerin haklarını ve aracın koşullarını kontrol et. Bir kaydı kaldırmak daha önce indirilen kopyaları geri almaz.
- Ajanı kapattıktan sonra istemci paylaşıma devam edebilir. [İstemci ayarlarından](CLI.md#publishing-and-review) hız ve depolama sınırlarını belirleyebilir, paylaşımı duraklatabilir veya istemciyi durdurabilirsin.
- Doğrudan bağlandığın eşler IP adresini görebilir. Ağ işletmecisi açık kimlik anahtarlarını, imzalı beyanları, incelemeleri, envanteri, aktarım kayıtlarını ve katkıların doğrulama kopyalarını alır.

<details>
<summary><strong>Windows kurulumu ve güncellemeler</strong></summary>

1. Windows 10 veya 11 x64 üzerinde [AssetSwarm’ı Microsoft Store’dan kur](https://apps.microsoft.com/detail/9PJN759BH7FN). Gerekli çalışma ortamı, komut satırı aracı ve MCP sunucusu pakete dahil. Güncellemeleri Microsoft Store yönetir.
2. **Join network** ile şartları incele. İndirmelerin gideceği projeyi seç. Otomatik CC0 paylaşımına karar vermeden önce ayrı paylaşım klasörünü kontrol et.
3. **Connect agent** ile [kurulum rehberini](AGENTS-INSTALL.md) takip et. Pencereyi küçülttüğünde uygulama bildirim alanında çalışır. Ağ bağlantısını kesmek veya uygulamayı kaldırmaya hazırlanmak için **Settings → Network → Stop node** seçeneğini kullan.

</details>

---

<p align="center" dir="ltr" lang="tr">
  <strong>Daima ücretsiz. Topluluğun desteğiyle.</strong><br>
  AssetSwarm her zaman ücretsiz kalacak. Desteğinle yeni özellikler geliştirebilir ve sunucularımızı çalışır durumda tutabiliriz.<br>
  <a href="https://www.patreon.com/cw/AssetSwarm"><strong>❤️ Patreon’da destek ol</strong></a>
</p>

<p align="center">
  <a href="LICENSE.md">Lisans</a> &nbsp;·&nbsp;
  <a href="SECURITY.md">Sorun bildir</a> &nbsp;·&nbsp;
  <a href="CHANGELOG.md">Sürüm notları</a>
</p>
