# AssetSwarm kişisel veriler hakkında aydınlatma

**Sürüm 2026-12-14 · 14 Aralık 2026**
[English](PRIVACY.md) · [Kullanım şartları](TERMS.tr.md) · [Başvuru kanalı](REPORT.tr.md)

AssetSwarm ağının veri sorumlusu **Uğur Anlar**, Bayrampaşa, İstanbul, Türkiye’de yerleşik bir gerçek kişidir. Kişisel veriler, bilgi talepleri ve hesap kapatma için [media@fableworlds.com](mailto:media@fableworlds.com) adresine yazabilirsin.

Bu bilgilendirme açık rıza talebi değildir. Otomatik paylaşım tercihi kişisel verilerin her amaçla işlenmesine veya yurt dışına aktarımına izin vermez.

## Hangi veriler, hangi amaçla?

İstemci ve ağ düğümleri kayıt, arama, indirme, paylaşım ve raporlama sırasında elektronik olarak veri iletir. Başvurularda kişinin gönderdiği yazışmalar da işlenebilir. Açık anahtar veya özet gibi tanımlayıcılar bir kişiyle ilişkilendirilebildiğinde kişisel veri olabilir.

Tekrarlanan kayıtları sınırlamak için hizmet, başarılı kayıtları IPv4 adresi veya IPv6 ağ önekiyle bellekte gruplar. Sınır son bir saat üzerinden hesaplanır. Kayıt günlüğüne ayrıca açık anahtar, zaman ve paylaşım kurallarının sürümü yazılır. Mağaza istemcisi katılım şartlarının sürümünü, kabul zamanını ve paylaşım tercihini cihazında kaydeder.

Report asset ile gönderilen imzalı bildirimde cihaz tanımlayıcın, içerik sürümü, dosya özeti, seçtiğin neden ve zaman işletmeciye iletilir. Proje dosyaları bildirime eklenmez.

| Veri grubu | Amaç | 6698 sayılı Kanun’a (KVKK) göre hukuki sebep |
| --- | --- | --- |
| Cihazın açık anahtarı, kayıt tarihi, paylaşım kurallarının sürümü ve oturum bilgileri | Yetkili erişim ve hesap işlemleri | Sözleşmenin kurulması veya ifası için zorunlu kısımlar, KVKK m. 5/2-c |
| Bağlantı verileri, eş adresleri, aktiflik, kapasite ve envanter bilgileri, arama sorgusu ve filtreler | Arama, uygun kaynağı bulma, aktarım ve kullanılabilirlik | Hizmetin ifası için gerekli kısımlar, m. 5/2-c |
| Sürüm kimliği, etiketler, kaynak ve hak beyanları, imzalar, önizlemeler ve doğrulama kopyaları | İzinli sürümleri doğrulamak ve ortak katalog üzerinden dağıtmak | Sözleşmenin ifası için gerekli kısımlar, m. 5/2-c |
| Aktarım kanıtları, katkı bakiyesi ve kotalar | İndirme hakkını ve katkı karşılığını hesaplamak | Sözleşmenin ifası için gerekli kısımlar, m. 5/2-c |
| Ağ adresi grupları, güvenlik uyarıları ve işlem kayıtları | Kötüye kullanımı sınırlamak ve katılımcıları korumak | Temel hak ve özgürlüklere zarar vermeden hizmet güvenliği için zorunlu olan meşru menfaat, m. 5/2-f |
| Bildirimler, itirazlar, yazışmalar ve kanıtlar | İtirazları incelemek, hakları tesis etmek, kullanmak veya korumak | Bir hakkın tesisi, kullanılması veya korunması için zorunluluk, m. 5/2-e |
| İletişim bilgileri, başvuru ve ilgili kayıtlar | Kanuni talepleri ve bağlayıcı kararları karşılamak | Hukuki yükümlülükleri yerine getirme zorunluluğu, m. 5/2-ç |

Katkılara, arama sorgularına ve uygulama içi bildirimlere özel nitelikli kişisel veri, müşteri bilgisi, kimlik belgesi veya parola ekleme.

## Kimler erişebilir?

- İşletmeci ve yetkili sistemleri, kontrol ve doğrulama için gerekli verileri işler. Katalog ve arama dizini yayımlanan sürüm bilgilerini, önizlemeleri ve arama için türetilen verileri içerebilir.
- Yetkili eşler ve Guardian düğümleri paylaşım için gereken içeriği ve teknik kimlikleri alabilir. Doğrudan bağlantıda IP adresi karşı tarafa görünebilir. Aktarıcılar bağlantı ve trafik bilgilerini işleyebilir.
- Cloudflare, HTTPS ve WebSocket trafiğini iletirken IP adreslerini, istek bilgilerini ve vekil sunucu üzerinden geçen verileri işleyebilir. İletişim adresine gönderilen e-postaları Google iletir. Microsoft uygulamayı mağaza üzerinden dağıtır. GitHub belgeleri barındırır ve sayfaları açtığında erişim isteğini alır. Sağlayıcılar kendi işlemlerini gizlilik bildirimlerinde açıklar.
- Bağlayıcı talepleri karşılamak için gerekli kayıtlar kanunen yetkili mercilerle paylaşılabilir. Bildirimler inceleme için işletmeciye gider. Konuyla ilgisiz kişisel bilgileri ekleme.
- Proje klasörü paylaşım alanından ayrıdır. İmzalama için kullanılan gizli anahtar cihazda korunmalıdır. Bağlanan üçüncü taraf yapay zekâ aracının gördüğü istem, araç sonucu veya dosya yolu, o aracın ayar ve koşullarına da tabidir.

Ajanın arama için sahnenin tamamı yerine genel terimler göndermesi önerilir. İstemci arama sorgusunu kontrol sunucusuna iletir. Ajanın `assetswarm_prepare` çağrısı yerel hedef klasörünü, `assetswarm_download` çağrısı içe aktarma yolunu ajana gösterebilir. Bu yollar kullanıcı veya proje adını içerebilir. Paylaşım taraması proje dizinini kapsamaz.

**Yurt dışına aktarım.** Ağ ve posta hizmeti sağlayıcıları, eşler ve Guardian düğümleri verileri yurt dışında işleyebilir. Açık katkılar ve teknik kimlikleri başka ülkelerdeki alıcılara ulaşabilir. Yurt dışı aktarımında, uygulanabildiği ölçüde [KVKK m. 9 şartlarından birinin](https://www.kvkk.gov.tr/Icerik/2053/Yurtdisina-Aktarim) ayrıca karşılanması gerekir. CC0 tercihin ve katılım şartları bu aktarımlara genel bir izin vermez.

## Saklama ve kararlar

Bir kaynağın erişilebilirlik ilanı yenilenmezse normalde 90 saniyede sona erer. İndirme izni 15 dakikada biter. Süre dolduğunda izin veya aktif ilan geçerliliğini yitirir. İlgili kayıtlar saklanmaya devam edebilir. Cihazın açık anahtarı ve hesap kayıtları üyeliği, yayımlanan sürümler, imzalar ve aktarım kanıtları ise dağıtımı ve katkı hesabını destekler.

Aşağıdaki yoldan hesap kapatma, listeden çıkarma veya silme talep edebilirsin. Hesap veya ilan etkin olduğu sürece, bir uyuşmazlığın çözümü için ya da kanuni saklama süresi boyunca kayıtlara ihtiyaç duyulabilir. İşleme sebepleri ortadan kalktığında mevzuata göre silme, yok etme veya anonimleştirme gerekir. Yedekler dahil bazı işlemler elle inceleme gerektirir. Tüm verileri kapsayan sabit bir otomatik silme takvimi yoktur. Bir ilanın kaldırılması başkalarının sakladığı kopyaları geri çağırmaz. İstemciyi durdurduğunda veya kaldırdığında bazı yerel dosyalar ve proje içine aktarılan içerikler cihazında kalabilir.

Otomatik denetimler kullanım hakkını, görünürlüğü ve erişimi etkileyebilir. Hatalı bir karar olduğunu düşünüyorsanız insan incelemesi isteyebilirsiniz.

## Haklar ve iletişim

Uygulanabilir koşullarda verilerin işlenip işlenmediğini öğrenme, bilgi isteme, amacı ve amaca uygunluğu öğrenme, yurt içi ve dışındaki alıcıları öğrenme, düzeltme, silme veya yok etme ve ilgili işlemlerin alıcılara bildirilmesini isteme haklarınız vardır. Yalnızca otomatik analizle aleyhinize oluşan sonuca itiraz edebilir ve hukuka aykırı işleme nedeniyle zararınızın giderilmesini isteyebilirsiniz.

[Özel başvuru kılavuzunu](REPORT.tr.md) kullanın. Sıradan bir e-posta her durumda resmi başvuru şartlarını karşılamayabilir. KVKK kapsamındaki usulüne uygun başvurular en kısa sürede ve en geç 30 gün içinde sonuçlandırılmalıdır. Kanuni şikâyet yollarınız saklıdır. [Kurumun aydınlatma rehberi](https://www.kvkk.gov.tr/Icerik/2033/Aydinlatma-Yukumlulugu-) ve [başvuru yanıtları duyurusu](https://www.kvkk.gov.tr/Icerik/9024/ilgili-kisilerin-basvurularina-verilecek-cevabin-bildirim-usulune-iliskin-kamuoyu-duyurusu) ayrıntı sunar.
