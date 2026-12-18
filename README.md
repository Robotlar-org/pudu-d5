# PUDU D5 ve D5-W Kurulum, Operasyon ve Geliştirici Rehberi | Robotlar.org

Bu depo, PUDU D5 serisi dört ayaklı robotların (yürüyen **D5** ve tekerlekli bacaklı **D5-W**) sahada kurulumunu, günlük kullanımını, haritalama ve konumlanmasını, devriye yönetimini ve geliştirici arayüzlerini Türkçe anlatır. Rehberi, Pudu Robotics Türkiye Resmi Distribütörü **Robotlar.org** saha ekibi gerçek D5-W teslimatlarında edindiği deneyimle hazırlar ve günceller.

> Bu depo Robotlar.org'un uygulama rehberidir. PUDU'nun kendi belgeleri, yazılımları ve SDK paketleri PUDU ve Robotlar.org üzerinden müşteriye teslim edilir; bu depoda dağıtılmaz.

**Ürün sayfaları:** [PUDU D5-W](https://www.robotlar.org/tr/kopek-robotlar/pudu-d5-w) · [PUDU D5](https://www.robotlar.org/tr/kopek-robotlar/pudu-d5) · [Tüm Pudu robotları](https://www.robotlar.org/tr/pudu)

## İçindekiler

| # | Bölüm | Ne anlatır |
|---|---|---|
| 1 | [D5 serisine genel bakış](docs/01-genel-bakis.md) | D5 ve D5-W farkı, donanım, yazılım bileşenleri |
| 2 | [Açılış ve kapanış](docs/02-acilis-kapanis.md) | Güvenli açma, 2 dakikalık açılış, doğru kapatma sırası |
| 3 | [Uzaktan kumanda](docs/03-kumanda.md) | Tuşlar, hız kademeleri, acil durdurma, ekranlar |
| 4 | [Haritalama ve Power-on point](docs/04-haritalama-power-on-point.md) | Harita çıkarma ve robotun açılışta konumunu bulduğu başlangıç noktası |
| 5 | [Konum durumları ve hata kodları](docs/05-konum-ve-hata-kodlari.md) | `SC_LOC_001`, `SC_OS_009`, NoInit, OdomSlip ve ne yapılacağı |
| 6 | [Devriye ve Inspection Platform](docs/06-devriye-inspection-platform.md) | Bilgisayardan devriye planı, takvim, canlı izleme, raporlama |
| 7 | [Geliştirici arayüzleri](docs/07-gelistirici-arayuzleri.md) | D5W SDK, robot üstü Android SDK, durum kanalı, donanım genişletme portları |
| 8 | [Sorun giderme](docs/08-sorun-giderme.md) | Sahada en sık karşılaşılan durumlar ve kontrol sırası |
| 9 | [Teslim kontrol listesi](docs/09-teslim-kontrol-listesi.md) | Müşteriye teslimden önce yapılacak kontroller |

## En önemli ders: Power-on point

D5 serisinde haritalamaya başladığınız nokta kendiliğinden başlangıç noktası olmaz. Robotun açılışta ve "Relocalize" ile konumunu bulması için haritaya en az bir **Power-on point** (boot point) eklenmelidir. Bu nokta yoksa kumanda `SC_LOC_001 Localization Lost` ve "Relocalization failed" gösterir; yeni harita çıkarmak sorunu çözmez. Adım adım anlatım: [Haritalama ve Power-on point](docs/04-haritalama-power-on-point.md).

## Güvenlik

- D5 serisi ağır ve 5 m/s hıza çıkabilen bir robottur. Hareket komutu verilen her denemede robotun çevresinde en az 1 m boşluk bırakın ve acil durdurmaya yakın durun.
- Kumandadaki **FN+R1** ve SDK'daki `EMERGENCY_STOP` motorları sönümlemeye geçirir ya da gücü keser: robot olduğu yere çöker. Yalnız arıza ve tehlike anında kullanın.
- Robotu kapatmadan önce mutlaka yatırın.

## Satış, kiralama, demo ve servis

Robotlar.org, PUDU D5 ve D5-W için satış, kiralama, demo, saha keşfi, kurulum, operatör eğitimi, yerinde servis ve teknik destek sağlar.

- Teklif: [robotlar.org/tr/teklif-formu](https://www.robotlar.org/tr/teklif-formu?robot=pudu-d5-w)
- Demo: [robotlar.org/tr/demo](https://www.robotlar.org/tr/demo)
- Teknik servis: [robotlar.org/tr/hizmetlerimiz/teknik-servis](https://www.robotlar.org/tr/hizmetlerimiz/teknik-servis)
- Telefon: 0850 532 6 777 · 7/24 teknik destek: 0532 400 6 777 · E-posta: robot@robotlar.org

İlgili depo: Pudu bulut OpenAPI için Türkçe SDK ve örnekler, [Robotlar-org/pudu-turkiye](https://github.com/Robotlar-org/pudu-turkiye).

---

## English summary

This repository is a field guide for the PUDU D5 series quadruped robots (the walking **D5** and the wheeled-leg **D5-W**), written by **Robotlar.org**, the official distributor of Pudu Robotics in Turkey. It covers power-on and shutdown, the remote controller, mapping and the **Power-on point** (the start point the robot uses to localize at boot), localization states and fault codes, patrol management with the Inspection Platform, developer interfaces (D5W SDK, on-robot Android SDK, expansion ports) and a delivery checklist.

Key lesson: the point where you start mapping does not become a start point by itself. Add at least one Power-on point to the map, otherwise the remote shows `SC_LOC_001 Localization Lost` and relocalization fails even on a fresh map.

Product page: [PUDU D5-W at Robotlar.org](https://www.robotlar.org/en/dog-robots/pudu-d5-w). PUDU's own documents, software and SDK packages are delivered to customers through PUDU and Robotlar.org and are not redistributed here.

PUDU, D5 and D5-W are trademarks of Shenzhen Pudu Technology Co., Ltd.
