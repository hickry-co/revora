# Revora: Garage & Car Journal

Araç sahipliğini ve araca ait tüm işlemleri tek yerden takip etmek için iPhone uygulaması.
Muayene, periyodik bakım, MTV ve sigorta tarihlerini hatırlatır; araç geçmişini, masrafları ve yakıt tüketimini bir arada tutar.

> **Durum:** TestFlight testi aşamasında. Uygulama kodu henüz bu repoya eklenmedi.
> Gizlilik Politikası ve Destek bilgisi: [index.md](index.md)

## Özellikler
- **Garaj → araç yapısı:** Birden fazla garaj, her garajda bir veya daha fazla araç
- **Araç kaydı:** görsel, plaka (TR doğrulaması), şasi/motor/seri no, marka/model, yıl, tescil ve satın alma bilgileri, lastik ölçüleri
- **Ruhsat okuma:** ruhsat fotoğrafından otomatik doldurma (cihaz içi OCR, kullanıcı onayıyla)
- **Sigorta:** kasko/trafik poliçesi PDF'inden temel bilgilerin okunması
- **Takip ve bildirimler:** muayene, periyodik bakım, MTV (iki taksit), poliçe bitişi, km güncelleme; bildirimden "yapıldı mı?" akışı
- **Olay günlüğü:** kronolojik veya kategoriye göre, fotoğraf/video/belge eki
- **Masraf takibi:** araç bazlı toplamlar ve grafikler, ücretsiz işaretleme, eksik masraf hatırlatması
- **Yakıt takibi:** her alımda km, litre ve tutar; ortalama L/100 km, km başına maliyet, fiş fotoğrafından otomatik okuma
- **Sunucusuz paylaşım:** iCloud (CloudKit) ile garaj paylaşımı, birkaç saniyede eşitleme
- **Araç devri:** satış teklifi uygulama içinden gider, alıcı onaylar ve kendi garajına ekler; satılan araç satıcıda salt okunur arşive geçer
- **Yedekleme:** tüm veri veya tek garaj için dışa/içe aktarma
- **Kişiselleştirme:** tema, dil (TR/EN), araca özel renk ve desen

## Tasarım
Liquid Glass tasarım dili, yalnızca iPhone.

| Renk | HEX | Kullanım |
|---|---|---|
| Grafit | `#111318` | Koyu mod ana zemin |
| Antrasit | `#1C2028` | Araç kartları ve paneller |
| Porselen | `#F5F6F8` | Açık mod ana zemin, koyu mod ana metin |
| Elektrik mavisi | `#246BFD` | Ana butonlar, seçili menü, bağlantılar |
| Buz mavisi | `#78C4F5` | Koyu mod ikonları, küçük vurgular |
| Yarış kırmızısı | `#D93646` | Gecikmiş işlemler, silme eylemleri |
| Amber | `#E9B949` | Yaklaşan bakım, muayene, ödeme uyarıları |
| Yeşil | `#35B786` | Tamamlanan işlemler, güncel durum |

## Teknoloji
SwiftUI, SwiftData, CloudKit (CKSyncEngine + CKShare), Sign in with Apple, Vision ve PDFKit (cihaz içi OCR), Apple Translation, Swift Charts, UserNotifications, LocalAuthentication.

## Yol haritası
- [x] Garaj/araç yapısı, hatırlatıcılar, olay günlüğü, yedekleme
- [x] iCloud ile sunucusuz garaj paylaşımı
- [x] Hesaplar arası araç devri ve arşiv
- [x] Masraf takibi
- [x] Yakıt takibi
- [ ] Akaryakıt istasyonuna yaklaşınca otomatik hatırlatma (konum izni)
- [ ] Gizlilik metninin hukuki incelemesi
- [ ] App Store yayını

## İletişim
revora@hickry.co

Made with love, by hickry.co. Istanbul, 2026
