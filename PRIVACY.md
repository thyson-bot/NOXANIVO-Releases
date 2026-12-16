# NOXANIVO — Gizlilik ve veri kullanımı

Teknik bilgilendirme taslağı • 16 Aralık 2026

Bu belge önceki kaynak kodu incelemesine dayanır; marka adı ve güncel destek adresi yenilenmiştir. Yayımlanan ECLIPSE 1.0.2 APK'sının içeriği ve imzası bu inceleme kapsamında ayrıca doğrulanmamıştır. Destek e-postaları için veri sorumlusunun hukuki kimliği, işleme şartları, saklama süreleri ve olası yurt dışı aktarım koşulları kesinleştirildiğinde nihai KVKK aydınlatma metni ayrıca tamamlanacaktır.

## Cihazdaki kayıtlar
Görev adları, notlar, hatırlatma tarihleri, tekrarlar, tamamlanma geçmişi, istatistikler, başarımlar ve uygulama tercihleri uygulamanın işlevlerini yerine getirmek için cihazda tutulur. İncelenen Android manifestinde INTERNET izni bulunmaz ve WebView ağ yüklemeleri engellenir. Uygulamanın temel işlevleri hesap veya sunucu bağlantısı gerektirmez.

## Bildirimler ve izinler
Android bildirim izni ve kesin alarm izni, zamanlanmış hatırlatmalar için kullanılır. Cihaz yeniden başladığında, uygulama güncellendiğinde veya sistem saati değiştiğinde bildirim planı yeniden hesaplanabilir. Bildirim içeriği cihazın kilit ekranı ayarlarına göre görülebilir.

## Yedekleme
Manuel ve isteğe bağlı otomatik yedekleme, kullanıcının seçtiği dosya veya klasörde çalışır. Yedekler şifresiz JSON biçimindedir; görev adlarını, notları, geçmişi, başarımları ve henüz süresi dolmamış çöp kutusu kayıtlarını içerebilir. Seçilen konum bir bulut sağlayıcısıysa onun koşulları da geçerli olabilir. Otomatik yedeklemeyi kapatmak, uygulamayı kaldırmak veya uygulama verilerini silmek daha önce dışarıya kaydedilmiş yedekleri silmez.

## Tanılama ve isteğe bağlı destek
Uygulama; açılış, arka plana geçiş, belirli işlem olayları, hata sınıfları, uygulamaya ait sınıf/metot ve satır bilgileri gibi teknik olayları yerel tanılama kayıtlarında tutabilir. İncelenen kodda kayıtlar AES-GCM ile şifrelenmekte ve anahtarlar destek için RSA ile şifrelenerek korunmaktadır. Yerel olay kayıtları 7 günlük saklama penceresi ve yaklaşık 5 MiB boyut sınırına göre temizlenir; hazırlanan geçici raporlar 24 saatlik geçerlilik süresine tabidir ve temizlik işlemlerinde kaldırılır. Kullanıcı tanılama kayıtlarını temizleyebilir.

Hata raporu gönderme isteğe bağlıdır. Rapor oluşturulduğunda seçilen e-posta uygulamasına taslak ve .nxlog eki aktarılır; gönderim kullanıcı tarafından yapılır. Kullanıcı isterse rapora cihaz markası/modeli, Android sürümü, RAM, ekran çözünürlüğü, dil, pil tasarrufu ve bildirim/alarm izinlerinin durumu eklenir. Yazılan açıklama e-posta gövdesinde yer alır; gönderen e-posta adresi ve e-posta servisinin olağan iletişim verileri de destek iletişiminin parçası olabilir. Hassas kişisel bilgileri açıklamaya eklemeyin.

Güncel destek adresi: [noxanivo@gmail.com](mailto:noxanivo@gmail.com). İletilen raporlar hata inceleme ve destek amacıyla kullanılır. Yerel kayıtların silinmesi, daha önce e-posta ile gönderilmiş kopyaları silmez. E-posta sağlayıcısının kendi gizlilik koşulları geçerlidir.

## Silme ve başvuru
Uygulama içindeki silme ve çöp kutusu işlevlerini kullanabilir veya Android ayarlarından uygulama verilerini temizleyebilirsiniz. Haricî yedekleri ayrıca silmeniz gerekir. Destek yoluyla ilettiğiniz kişisel veriler hakkında bilgi, düzeltme veya silme taleplerinizi noxanivo@gmail.com adresine iletebilirsiniz; uygulanabilir kanuni haklar saklıdır.

## İndirme sitesi
GitHub ve NOXALVETH blogu, Android uygulamasından ayrı hizmetlerdir. Bu belge onların çerezlerini, erişim günlüklerini veya diğer web sitesi veri işlemlerini kapsamaz.
