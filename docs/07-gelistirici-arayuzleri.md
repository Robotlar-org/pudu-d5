# 7. Geliştirici arayüzleri

D5 serisine üç yoldan yazılım bağlanır. Hangisinin seçileceği projenin nerede çalışacağına bağlıdır. SDK paketleri ve ayrıntılı belgeler PUDU ve Robotlar.org üzerinden proje kapsamında teslim edilir.

| Yol | Nerede çalışır | Ne için |
|---|---|---|
| D5W SDK (C++) | Robotun ağına bağlı harici bilgisayar (ör. genişletme portundaki bir Jetson ya da endüstriyel PC) | Sensör verisi, hareket, navigasyon, kendi otonomi ve filo yazılımınız |
| Robot üstü Android SDK | Robotun PuduOS Android tarafında çalışan uygulama | Harita, nokta, konum, navigasyon ve şarj görevleri; ekran ve kullanıcı arayüzü |
| Inspection Platform | Web | Devriye planı ve raporlama (kod gerekmez). Bkz. [Devriye ve Inspection Platform](06-devriye-inspection-platform.md) |

## D5W SDK (C++)

Önceden derlenmiş bir istemci kütüphanesi (`libpudu_d5w_sdk_client.so`), başlık dosyaları, CMake yapılandırması ve CycloneDDS yapılandırmasıyla gelir. CMake projesine `find_package(pudu_d5w_sdk)` ve `pudu_d5w_sdk::client` bağlantısıyla eklenir. İletişim CycloneDDS üzerinden yürür; DDS ortamının ağa doğru yapılandırılması gerekir.

| Modül | Kapsam |
|---|---|
| Kamera | Kamera değiştirme (ön, arka, sol, sağ, çevre görünüm), görüntü kalitesi, çözünürlük, bitrate, kare hızı, durum sorgusu |
| IMU | Açma/kapama, kuaterniyon, jiroskop ve ivmeölçer verisi aboneliği |
| LiDAR | Ham ya da bozulması giderilmiş nokta bulutu, ön ve arka LiDAR ayrı abonelik |
| Konum | Konum durumu ve seviyesi aboneliği (Normal, Uyarı, Hata; NO_INIT, LASER_LOCATE_LOSE, ODOM_SLIP ve diğerleri) |
| Hareket | Durum geçişleri, duruş, hareket modları, hız yayını, hareket gösterileri |
| Navigasyon | Relocalize, duraklat, devam, durdur, hedef noktaya git (x, y, z, yaw); navigasyon durumu aboneliği |

### Hareket kuralları

- Açılıştan sonra ilk komut **`INITIALIZATION`** olmalıdır; diğer bütün durumlara buradan geçilir.
- Hız komutları yalnız **tüm arazi (yüksüz ya da yüklü) modunda** geçerlidir. Hız 0-1 aralığında oransal verilir ve **30 Hz** ile sürekli yayınlanmalıdır; yayın durunca robot durur. Bu, bağlantı kopmasında robotun kendiliğinden durmasını sağlar.
- `EMERGENCY_STOP` motor gücünü keser ve **robot olduğu yere düşer**; `DAMPPING_MODE` tüm motorları sönümlemeye alır. İkisinden sonra yeniden `INITIALIZATION` gerekir.
- Navigasyon durumu: boşta, hareket ediyor, duraklatıldı, tamamlandı, planlama hatası, geçersiz poz, yükseklik haritası eksik, görev sırada.

### Güvenli geliştirme

- İlk denemeleri robot yatarken ya da sönümleme modundayken salt okuma (sensör, konum ve navigasyon durumu aboneliği) ile yapın.
- Hareket kodunu açık, engelsiz ve gözetimli bir alanda, düşük hızla deneyin; yanınızda kumandada acil durdurma hazır olsun.
- Kumandadan elle sürüş ile SDK hareket komutlarını aynı anda göndermeyin; iki kaynak birlikte robotu kararsız hale getirebilir.

## Robot üstü Android SDK

Robotun PuduOS Android tarafında çalışan üçüncü taraf uygulamalar için AAR paketleri halinde gelir. Kapsam: harita listesi ve harita değiştirme, noktalar ve şarj istasyonları, konum durumu ve konum kontrolü, hedef noktaya navigasyon görevleri, otomatik şarj ve şarj durumu, batarya bilgileri, kamera görüntü kaynağı ve RTSP, ses, Wi-Fi ve mobil veri ayarları. Uygulama, PuduOS açılış kontrolü bittikten sonra sistem tarafından başlatılan bir servis olarak çalışabilir.

Navigasyon görevi göndermeden önce robotun konumu Normal olmalı, hedef nokta kullanımdaki haritaya ait olmalı ve hareket kontrolcüsü tüm arazi moduna alınmış olmalıdır.

## Durum kanalı

Robot, yerel ağda kumanda ve yetkili istemciler için bir durum ve hizmet kanalı açar. Bu kanal üzerinden konum durumu, hata olayları, çalışma durumu, batarya ve navigasyon görev durumu anlık izlenebilir. Filo panosu ve izleme entegrasyonlarında kullanılır; erişim bilgileri proje kapsamında verilir.

## Donanım genişletme portları

Robotun arka yük alanında yük montaj delikleri ve elektrik arayüzleri bulunur:

| Port | Tür | Özellik |
|---|---|---|
| U5, U6, U7 | Gigabit Ethernet genişletme | Ethernet ve besleme (40 W'a kadar) |
| U1 | 24 V güç çıkışı | 24 V, 5 A |
| U2 | 48 V güç çıkışı | 42-58,4 V, 10 A |
| U4 | Genişletme hata ayıklama portu | RK3588, Orin ve MCU seri portları ile RS485 |
| U8 | Orin genişletme USB-C (USB 3.0) | 10 W ile sınırlı |

D5W SDK'yı çalıştıracak harici bilgisayar ya da ek sensörler Ethernet genişletme portlarına bağlanır; güç ihtiyacı 24 V ya da 48 V çıkışlardan karşılanır. Montaj ve bağlantıdan önce yükün ağırlığını ve ağırlık merkezini robotun taşıma sınırlarına göre kontrol edin. IP67 korumanın sürmesi için kullanılmayan portların kapaklarını kapalı tutun.
