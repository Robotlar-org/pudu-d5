# 3. Uzaktan kumanda

## Tuşlar

| Tuş | İşlev |
|---|---|
| U/D (kısa bas) | Yatar pozisyondan kalk / ayaktayken yat |
| L / M / H | İleri-geri hızı düşük / normal / yüksek kademe |
| Sol çubuk yukarı / aşağı | İleri / geri |
| Sol çubuk sola / sağa | Sola / sağa yan kayma |
| Sağ çubuk sola / sağa | Sola / sağa dönüş |
| FN + R1 | Acil durdurma: motorlar sönümlemeye geçer, robot olduğu yere çöker |

**FN + R1 yalnız arıza ve tehlike anında kullanılır.** Normal durdurma için çubuğu bırakın ya da U/D ile robotu yatırın.

## Ana ekran

- **Bağlantı ve pil:** sol üstte robotun pil yüzdesi ve bağlantı durumu.
- **Exception:** sağ üstteki sayı, robotta bekleyen hata sayısıdır. Dokununca hata ayrıntısı, belirtisi ve çözüm adımı açılır. Konum kaybında bu ekranda **Relocalize** düğmesi bulunur.
- **Functions:** devriye, takip, hareket modları ve diğer işlevler.
- **Settings:** dil, bölge ve saat dilimi, robot yapılandırması, harita ayarları (harita yönetimi ve harita değiştirme), sistem güncelleme, robot hakkında.
- **Charge:** şarj istasyonuna dönüş.
- **Video Transmission:** robot kameralarından canlı görüntü.

## Elle sürüş ve otonom görev birlikte kullanılmaz

Robot otonom bir görevdeyken (devriye, noktaya gitme) çubuklara dokunmak robotu elle kontrole alır ve görev kesilir. Kumanda bunu `SC_OS_009` hatası olarak gösterir: "robot elle kontrole geçtiği için devriye görevi kesildi". Bu bir arıza değildir; görevi yeniden başlatmak yeterlidir. Ayrıntı: [Konum durumları ve hata kodları](05-konum-ve-hata-kodlari.md).

## Kumandayı şarj etmek

Kumandayı kendi adaptörüyle şarj edin. USB-C ile bir bilgisayara takıldığında kumanda bilgisayarı besleyebilir ve kendi pilini harcar.
