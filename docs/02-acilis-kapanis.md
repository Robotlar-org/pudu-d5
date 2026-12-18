# 2. Açılış ve kapanış

## Açmadan önce

- Zemin düz olsun; robotun çevresinde en az 1 m boşluk bırakın.
- Robot yatar pozisyonda, bacakları açılış yerleşimine uygun dursun. Üst ya da alt bacağın dışa açık kalması, alt bacağın içe basılı olması açılışı engelleyebilir.
- Robotu **Power-on point'in tam üstüne, haritaya kaydedildiği yöne bakacak şekilde** koyun. Açılışta konum bulma bu noktaya göre yapılır. Ayrıntı: [Haritalama ve Power-on point](04-haritalama-power-on-point.md).
- Batarya ve batarya bölmesi bağlantılarını kontrol edin.

## Açma

1. Batarya güç düğmesine **kısa bir kez basın, ardından 3 saniyeden fazla basılı tutun.**
2. **Yaklaşık 2 dakika bekleyin.** Bu sürede kumandaya dokunmayın.
3. Durum ışığı sabit yandığında ve açılış zili çaldığında robot hazırdır.
4. Kumandayı açın (güç tuşuna kısa basın, sonra 3 saniye basılı tutun). Kumanda robota kendiliğinden bağlanır; bağlanınca ana ekranda video düğmesi görünür.

Açılışta kumandada bir süre "OS not ready" ya da "Waiting for OS startup" görülebilir. Bu, robot işletim sisteminin kendi kontrolünü bitirmesini beklediği normal aşamadır; yüzde ilerlemesi bitince kaybolur. Bu sırada Relocalize ya da görev komutu vermeyin.

Robot yatar pozisyondan 2 dakika içinde ayağa kalkmazsa açılış testi başarısız olmuştur: robotu "Açmadan önce" maddelerine göre yeniden kontrol edip tekrar açın.

## Kapatma

1. Robotu düz zeminde, sabit ve ayakta durur hale getirin; kumanda çubuklarına dokunmayın.
2. Kumandada **U/D** ile robotu **yatırın** ve tamamen yatmasını bekleyin.
3. Batarya güç düğmesine **kısa bir kez basın, ardından 3 saniyeden fazla basılı tutun.**

Robot ayaktayken güç kesilirse yere düşer; gövde zarar görebilir ve çevredekiler için tehlike oluşur. Kapatmadan önce robotun yattığından (ya da sönümleme modunda olduğundan) emin olun.

Kapattıktan sonra bacak ve kalça eklemlerini bir sonraki açılış yerleşimine göre düzenleyin. Uzun süre kullanmayacaksanız batarya paketini çıkarın.

## Şarj

- İlk kullanımda batarya nakliye ve depolamadaki kendi deşarjı nedeniyle düşük olabilir; kullanmadan önce şarj edin.
- Şarj sırasında batarya göstergesi saniyede bir yanıp sönerek şarj seviyesini gösterir. Tüm göstergeler yandığında batarya doludur.
- Şarj istasyonu kullanılıyorsa robot görev sonunda ve batarya eşiğinde kendi şarjına döner.
