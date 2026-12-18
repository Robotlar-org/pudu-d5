# 8. Sorun giderme

## Robot açılmıyor ya da ayağa kalkmıyor

1. Bataryanın tam takılı ve şarjlı olduğunu kontrol edin.
2. Güç düğmesine kısa basıp ardından 3 saniyeden fazla basılı tuttuğunuzdan emin olun.
3. Robot 2 dakikada kalkmazsa bacak yerleşimini kontrol edin: üst ya da alt bacak dışa açık, alt bacak içe basılı olmamalı.
4. Robotu yeniden kapatıp açın.

## Kumanda "Disconnected" gösteriyor

1. Robotun açılışını (2 dakika) bekleyin.
2. Kumandada **Connect**'e dokunun.
3. Kumandanın pilini kontrol edin.

## "OS not ready" / "Waiting for OS startup"

Açılışın normal bir aşamasıdır. Yüzde ilerlemesi bitene kadar bekleyin; bu sırada Relocalize ya da görev komutu vermeyin. Bkz. [Konum durumları ve hata kodları](05-konum-ve-hata-kodlari.md).

## `SC_LOC_001 Localization Lost` / "Relocalization failed"

1. Harita aracında kullanımdaki haritayı açın ve **Power-on point** olup olmadığına bakın. Yoksa ekleyin. Bkz. [Haritalama ve Power-on point](04-haritalama-power-on-point.md).
2. Kumandada Settings > Map Settings'ten doğru haritanın kullanımda olduğunu kontrol edin.
3. Robotu Power-on point'in tam üstüne, kayıtlı yöne bakacak şekilde koyun; robot ayakta ve sabit olsun.
4. Relocalize'a bir kez basın ve 10 saniye bekleyin.
5. Olmazsa güvenli bir alanda robotu mevcut harita üzerinde kısa mesafe sürüp tekrar deneyin.
6. Ortam haritalamadan bu yana çok değiştiyse (eşya yerleşimi, bölmeler) haritayı ya da Power-on point'i güncelleyin.

Yeniden harita çıkarmak, Power-on point eklenmediği sürece sonucu değiştirmez.

## Sık `ODOM_SLIP` uyarısı

Dönüşte ve kaygan zeminde kısa süreli kayma uyarısıdır. Hızı düşürün, ani dönüşlerden kaçının; cilalı ya da ıslak zeminde rota hızını azaltın. Uyarı sürekli tekrarlayıp konum kaybına (`LASER_LOCATE_LOSE`) dönüşüyorsa tekerlek ve zemin durumunu kontrol edin.

## Devriye kendiliğinden duruyor (`SC_OS_009`)

Görev sırasında kumanda çubuğuna dokunulmuştur. Devriyeyi yeniden başlatın ve görev bitene kadar çubuklara dokunmayın.

## Destek talebi açarken

Şunları hazırlayın:

- Kumandadaki hata ayrıntısı ekranının görüntüsü (hata kodu, zaman, MAC ve seri numarası görünür).
- Robotun ve kumandanın yazılım sürümleri (Settings > About Robot).
- Kullanımdaki harita adı ve haritada Power-on point olup olmadığı.
- Sorunun oluştuğu andaki robot pozisyonu ve zemin bilgisi.

Robotlar.org 7/24 teknik destek: 0532 400 6 777 · robot@robotlar.org · [Teknik servis](https://www.robotlar.org/tr/hizmetlerimiz/teknik-servis)
