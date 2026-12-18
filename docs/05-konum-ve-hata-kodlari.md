# 5. Konum durumları ve hata kodları

## Hata kodu biçimi

Kumanda hataları `SC_<alan>_<kod>` biçiminde gösterir: `LOC` konum, `OS` işletim sistemi ve görev yönetimi. Her hatanın ayrıntı ekranında belirti, çözüm ve varsa hızlı işlem düğmesi bulunur.

| Kod | Başlık | Anlamı | Ne yapılır |
|---|---|---|---|
| `SC_LOC_001` | Localization Lost | Robot haritada konumunu bilmiyor; navigasyon görevleri çalışmaz | Robotu Power-on point'e götürüp Relocalize; olmazsa mevcut harita üzerinde kısa mesafe sürün. Bkz. [Power-on point](04-haritalama-power-on-point.md) |
| `SC_OS_009` | Devriye kesildi | Görev sırasında kumanda çubuğuna dokunuldu; robot elle kontrole geçti | Arıza değildir; devriyeyi yeniden başlatın ve görev bitene kadar çubuklara dokunmayın |

## Konum durumları

Robot konum durumunu seviye ve bilgi alanıyla bildirir. D5W SDK'daki adlarla:

| Durum | Seviye | Anlamı | Ne yapılır |
|---|---|---|---|
| `OK` / Normal | Normal | Robot konumunu biliyor | Görev verilebilir |
| `ODOM_SLIP` | Uyarı | Tekerlek ya da adım hesabı ile lazer konumu kısa süre tutmadı | Dönüşte ve kaygan zeminde sık görülür; konum kaybı değildir. Sık tekrarlıyorsa daha yavaş sürün, ani dönüşten kaçının |
| `NO_INIT` | Hata | Açılıştan sonra ilk konumlanma yapılamadı | Power-on point'e götürüp Relocalize |
| `LASER_LOCATE_LOSE` | Hata | Lazer konumu kayboldu ya da robot yeniden konumlanıyor | Birkaç saniye bekleyin; düzelmezse Relocalize |
| `LASER_LOST_RECOVERING` | Uyarı | Lazer konum kaybından toparlanıyor | Bekleyin |
| `MAP_ERROR` | Hata | Harita yüklenemedi ya da bozuk | Haritayı yeniden seçin; sürerse destek |
| `NO_PARAM` / `PARAM_ERROR` | Hata | Konum parametreleri eksik ya da hatalı | Destek |

Kumanda ana ekranında "Localization lost" uyarısı da bu durumdan beslenir. Konum kayıpken otonom görev başlatılamaz.

## Açılıştaki "osCrash" kaydı

Her açılışta robotun çalışma durumunda kısa süreli bir "osCrash" kontrol kilidi görülür ve "OS self check success" ile kalkar. Bu sürede robot yalnız yatma, sönümleme, sıfırlama ve acil durdurma komutlarını kabul eder; ayağa kalkma ve hareket modu beklemeye alınır. Kumandadaki "OS not ready" mesajı bu aşamadır. Açılış tamamlanınca kilit kendiliğinden kalkar.

## Hata ekranının kullanımı

Kumandada sağ üstteki **Exception** sayısına dokunun. Ekran; hatanın zamanını, robotun MAC ve seri numarasını, belirtiyi ve çözümü gösterir. Destek talebinde bu ekranın görüntüsünü paylaşmak sorunun hızlı çözülmesini sağlar.
