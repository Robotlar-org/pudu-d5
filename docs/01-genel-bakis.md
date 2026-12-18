# 1. D5 serisine genel bakış

PUDU D5 serisi, endüstriyel denetim, güvenlik devriyesi ve saha içi teslimat için geliştirilmiş otonom dört ayaklı robot ailesidir. İki form vardır:

| | PUDU D5 | PUDU D5-W |
|---|---|---|
| Ayak | Yürüyen (nokta temaslı ayak) | Tekerlekli bacak |
| Azami basamak | 30 cm | 25 cm |
| Çalışma süresi | 2-2,5 saat | 2-3 saat |
| Ortak | NVIDIA Jetson Orin AGX 64 GB + RK3588 (275 TOPS'a kadar), iki 3D LiDAR, dört balık gözü kamera, 1000 Wh batarya, 20-30 kg yük, IP67, -10°C altında soğuk çalıştırma | |

D5 merdiven ve engebeli arazide, D5-W uzun düz rotalarda (kampüs yolu, tesis koridoru, depo içi) öne çıkar. Haritalama, devriye, kumanda ve yazılım akışı iki formda ortaktır; bu rehberdeki adımlar ikisi için de geçerlidir.

Ürün verileri: [PUDU D5 ürün sayfası](https://www.pudurobotics.com/en/products/d5), [D5 serisi ürün föyü](https://cdn.pudutech.com/PUDU_D5_Product_Flyer_20251203_EN_fb3c3bd97a.pdf).

## Sistem bileşenleri

Sahada üç parça birlikte çalışır:

1. **Robot.** İçinde iki işlemci kartı bulunur: navigasyon, algılama ve hareket kontrolü robotun kendi bilgisayarında çalışır. Haritalar ve Power-on point'ler robotta saklanır.
2. **Uzaktan kumanda (RCOS).** Android tabanlı, ekranlı bir kumandadır. Robota kendi kablosuz bağlantısıyla bağlanır; canlı video, durum, harita, devriye ve ayarlar buradan yönetilir. Kumandada iki uygulama vardır:
   - **Kumanda uygulaması:** sürüş, video, şarj, devriye, hata ekranları, ayarlar.
   - **Harita aracı:** harita çıkarma, düzenleme, nokta ve Power-on point ekleme.
3. **Inspection Platform (isteğe bağlı).** Bilgisayardan devriye planlama, takvim, canlı takip ve raporlama için web platformu. Ayrıntı: [Devriye ve Inspection Platform](06-devriye-inspection-platform.md).

## Eklentiler

- Şarj istasyonu: otomatik şarj ve görev sonunda şarja dönüş.
- Metal teslimat kasası: 30 kg'a ve 50 × 29 × 40 cm'ye kadar yük.
- Çift spektrumlu denetim gimbali: termal ve optik görüntüleme.
- Arka gövdedeki genişletme portları: Ethernet, 24 V ve 48 V güç, RS485 ve seri hata ayıklama. Ayrıntı: [Geliştirici arayüzleri](07-gelistirici-arayuzleri.md).
