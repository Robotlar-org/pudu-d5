# 6. Devriye ve Inspection Platform

## Kumandadan devriye

Devriye görevleri kumanda uygulamasındaki **Functions** bölümünden başlatılır ve durdurulur. Görev başlamadan önce:

- robotun konumu **Normal** olmalı (bkz. [Konum durumları](05-konum-ve-hata-kodlari.md)),
- kullanımdaki harita, devriye noktalarının bulunduğu harita olmalı,
- acil durdurma serbest olmalı.

Devriye sırasında kumanda çubuklarına dokunmayın; dokunmak görevi keser (`SC_OS_009`).

## Bilgisayardan yönetim: Inspection Platform

Inspection Platform, D5 serisi için web tabanlı denetim ve devriye yönetim platformudur. Plan oluşturmadan robotun yürütmesine, canlı takipten istisna bildirimine ve sonuç doğrulamasına kadar kapalı bir iş akışı sunar. Ortak kanal, enerji dağıtım odası, fabrika ve kampüs gibi sık, uzun mesafeli ve çok noktalı denetim gereken sahalar için tasarlanmıştır.

| Özellik | Ne sağlar |
|---|---|
| Denetim planı yönetimi | Plan adı, harita, kontrol noktaları, başlangıç saatleri, takvim, bekleme süresi ve şarj eşiği tanımlı, tekrar kullanılabilir planlar |
| Rota ve kontrol noktaları | Haritaya göre gruplanmış noktalar, toplu seçim, sıralama |
| Elle sıralama ve rota optimizasyonu | Sabit sıra gerektiren prosedürler ya da tahmini yol süresine göre otomatik en kısa rota |
| Süre ve batarya tahmini | Plan yayınlanmadan önce süre ve tüketim hesabı |
| Takvim | Günde birden çok başlangıç saati, haftanın günlerine göre tekrar |
| Robot bağlama ve durum | Robot adı, MAC, çevrimiçi durumu, pil, konum durumu, kullanımdaki harita, atanmış plan |
| Harita ve konum doğrulaması | Plan atanırken robotun haritası, harita sürümü ve konum durumu kontrol edilir; uyumsuzlukta uyarı verilir |
| Hızlı gönderim | Konumu bulunmuş robotu bir noktaya gönderme ya da en yakın şarj istasyonuna döndürme |
| Otonom yürütme ve devam | Takvim ve batarya koşulu sağlanınca otomatik başlama; pil düşünce şarj olup kalan rotaya devam |
| Ulaşılamayan nokta stratejisi | Noktayı atlama, rotayı yeniden planlama ya da denemeye devam etme; kesintide istisna kaydı |
| Canlı ilerleme | Canlı harita, robot konumu, rota, tamamlanan, istisnalı ve bekleyen nokta sayıları, pil |
| Cihaz ve eylem entegrasyonu | Kontrol noktasında görüntü, termal veri, gaz ölçümü, kayıt ya da yapay zeka tanıma tetikleme |
| İstisna bildirimleri | Robot arızası, görev kesintisi, konum sorunu ve ölçüm istisnaları; geçmiş ve işlem kaydı |
| Veri paneli ve sonuç görünümü | Zaman, plan, robot, nokta ve sonuca göre filtreleme; ham görüntü, termal görüntü, okuma, eşik ve karar kuralı |
| Geçmiş ve yapılandırma anlık görüntüsü | Yürütme anındaki harita sürümü, nokta ve alarm kuralları saklanır |
| Dağıtım | Çok dilli arayüz; özel sunucu ya da genel bulut kurulumu |

Platform kurulumu ve hesap açılışı Robotlar.org teknik ekibiyle birlikte yapılır: sunucu (yerel ya da bulut), robotların platforma bağlanması, haritaların ve kontrol noktalarının aktarılması, ilk planların kurulması ve operatör eğitimi.

## Kumandayı bilgisayar ekranından kullanmak

Saha ofisinde kumanda ekranını bir bilgisayara yansıtmak için kumandanın kablosuz hata ayıklama bağlantısı ve açık kaynak `scrcpy` aracı kullanılabilir. Bu yöntemde kumanda açık ve robotun menzilinde kalmalıdır; robotla iletişim yine kumanda üzerinden yürür. Kalıcı ve çok robotlu yönetim için Inspection Platform önerilir.
