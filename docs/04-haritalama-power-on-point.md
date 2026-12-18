# 4. Haritalama ve Power-on point

## Harita nasıl çıkarılır

D5 serisi 3B lazer haritası kullanır. Harita, robotu kumandayla sahada gezdirerek çıkarılır: robot dolaşırken iki 3D LiDAR çevreyi tarar ve haritayı oluşturur. Tek harita 100.000 m²'ye kadar alan kapsar; haritalar birleştirilebilir.

İyi bir harita için:

- Yavaş sürün, ani dönüşlerden kaçının. Kaygan zeminde dönüşler odometri kaymasına yol açar.
- Rotayı kapalı döngü olarak gezin: başladığınız noktaya geri dönün.
- Devriye yapılacak her koridoru ve alanı en az bir kez gezin.
- Haritalama sırasında robotun çevresinde kalabalık olmasın; hareketli insan ve araçlar haritada gürültü bırakır.

## Power-on point nedir, neden zorunludur

Power-on point (harita aracında "Boot point" ya da "Power-on point" olarak geçer), robotun **açılışta ve Relocalize komutunda konumunu bulduğu başlangıç noktasıdır.** Robot konumunu ararken haritadaki Power-on point'lerde eşleşme yapar.

**Haritalamaya başladığınız nokta kendiliğinden Power-on point olmaz.** Harita, Power-on point eklenmeden de kaydedilebilir; ancak bu durumda robot açılışta konumunu bulamaz ve:

- kumanda `SC_LOC_001 Localization Lost` hatası gösterir,
- Relocalize düğmesi "Relocalization failed" ile sonuçlanır,
- yeni harita çıkarmak sorunu çözmez, çünkü yeni haritada da Power-on point yoktur.

D5 harita yapılandırmasında Power-on point zorunlu öğe olarak tanımlıdır; şarj istasyonu noktası isteğe bağlıdır.

## Power-on point ekleme

1. Harita aracında haritayı açın (Edit Map / 3D düzenleyici).
2. Robotu kumandayla Power-on point olacak yere sürün. Uygun nokta:
   - **eşyası, duvarı, köşesi bol, kapalı bir yer** olsun (açık alan ya da uzun, tekdüze koridor eşleşmeyi zorlaştırır),
   - düz zeminde olsun,
   - robotun her gün açılacağı ve kolayca götürülebileceği bir yer olsun (şarj istasyonunun yakını iyi bir seçimdir).
3. **Laser / 3D Power-on point** ekleyin.
4. Birden fazla Power-on point ekleyecekseniz aralarında **en az 1 m** mesafe bırakın.
5. Haritayı kaydedin ve robota senkronlayın.
6. Haritanın robotta **kullanımda (In Use)** olduğunu kontrol edin. Relocalize, robotun o an yüklü olan haritasına göre çalışır.

Nokta eklenirken harita aracı şu nedenlerle reddedebilir: sensör hatası, eşleşme başarısız (ortam haritalamadan bu yana değişmiş olabilir), konum hassas değil, ortam başka bir noktaya çok benziyor, ortamda yeterli özellik yok, başka bir Power-on point'e çok yakın. Böyle bir uyarıda robotu daha özellikli bir noktaya alın.

## Relocalize

1. Robotu Power-on point'in **tam üstüne, kaydedildiği yöne bakacak şekilde** koyun.
2. Robot ayakta ve sabit olsun; OS açılışının bitmiş olmasını bekleyin.
3. Kumandada **Exception > Localization Lost > Relocalize**'a **bir kez** basın.
4. Sonuç yaklaşık 10 saniye içinde gelir.

| Kumanda mesajı | Anlamı |
|---|---|
| (hata kapanır) | Robot konumunu buldu |
| Relocalization failed | Robot denedi, Power-on point'lerde eşleşme bulamadı |
| Command failed | Robot isteği kabul etmedi |
| Response timed out | 10 saniye içinde sonuç gelmedi |
| Unable to get the current map | Robotun yüklü haritası okunamadı |

"Relocalization failed" görürseniz sırasıyla kontrol edin: haritada Power-on point var mı, robot noktanın üstünde ve doğru yönde mi, kullanımdaki harita doğru harita mı, ortam haritalamadan bu yana değişti mi.

Hata ekranındaki ikinci yol da geçerlidir: güvenli, boş bir alanda robotu mevcut harita üzerinde kısa bir mesafe sürmek konumun yeniden bulunmasını sağlayabilir.

## Sahadan örnek (Aralık 2026)

Bir D5-W teslimatında robot, aynı yerde iki kez yeniden harita çıkarılmasına rağmen her açılışta `SC_LOC_001` verdi. Robotun durum kanalı "first init, relocalization not successful" (NoInit) bildiriyordu. Haritalarda Power-on point yoktu. Harita aracında Laser Power-on point eklendi, robot noktaya kondu, Relocalize'a basıldı ve konum durumu birkaç saniyede **Normal**'e döndü. Ardından devriye görevi otonom olarak çalıştı.
