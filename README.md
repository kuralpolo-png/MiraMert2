# Mira Mert — Android futbol analiz uygulaması

Türkçe arayüzlü, ücretsiz veri kaynağı kullanan Android başlangıç sürümü.

## Bu sürümde bulunanlar
- Open-Matchday'in açık 2026/27 lig indeksinden 75 futbol organizasyonunu listeleme; 1. Lig, Süper Lig ve büyük Avrupa ligleri dahil.
- Open-Matchday CSV fikstür/sonuç dosyalarını, kaynak ulaşılamazsa OpenLigaDB lig listesini kullanma.
- Eski sezonları, farklı sporları ve açıkça test amaçlı ligleri seçim listesinden ayıklama.
- Seçilen ligde gerçek fikstür ve tamamlanmış maç sonuçlarını listeleme.
- Maçları tümü / oynanacak / biten olarak filtreleme.
- İndirilen tamamlanmış maçlardan takımların son 5 maçlık formunu hesaplama (galibiyet, beraberlik, mağlubiyet, atılan/yenen gol).
- Kaynakta ilk yarı skoru mevcutsa ilk yarı atılan/yenen gol özetini de gösterme.
- 1 / X / 2 / KG Var / 2.5 Üst tahminlerini cihazın yerel hafızasına kaydetme.
- Maç sonucu sağlayıcıdan geldiğinde kaydedilmiş tahmini doğru/yanlış olarak değerlendirme.
- Tahmin başarı oranını yalnızca sonuçlanmış tahminler üzerinden gösterme.

## Ücretsiz veri ve sınırlar
- Birincil veri kaynağı: https://github.com/oladeeayo/open-matchday (CSV, günlük güncelleme; API anahtarı/üyelik/ücret yok).
- Yedek lig listesi ve maç kaynağı: https://api.openligadb.de (ücretsiz açık API).
- Open-Matchday kişisel ve ticari olmayan kullanım içindir; uygulama bu kaynağı atıfla gösterir. Kaynakların kullanım şartları geçerlidir.
- Canlı skor, bahis oranı, korner, şut ve ayrıntılı istatistikler garanti edilmez.
- Open-Matchday günlük yenilenir; canlı veri değildir. İstatistik kapsamı liglere göre değişir; boş alan sıfır anlamına gelmez.
- CSV fikstür saatleri sabit CET-1 düzenindedir; yaz döneminde yerel saatten bir saat sapabilir.
- Takım formu yalnızca uygulamada indirilen seçili lig/sezon maçlarına dayanır. Eksik veri varsa bu durum saklanır; tahmin yüzdesi uydurulmaz.
- Tahminler yalnızca bu telefonda saklanır; uygulama kaldırılırsa Android yerel verileri de silinebilir.
- Sosyal sekmesinde herkese açık sosyal medya paylaşımları hesap, maç, tahmin ve bağlantı bilgisiyle elle kaydedilebilir. Uygulama paylaşım içeriğini otomatik taramaz; kaynak linki olmayan sosyal medya konsensüsü üretmez.

## APK derleme
GitHub deposuna bu klasörün içeriğini yükleyip `Actions` sekmesinden **Build Mira Mert APK** akışını çalıştırın. Başarılı çalışmanın `Artifacts` bölümünde `Mira-Mert-debug-apk` bulunur.

## Teknoloji
- Kotlin + Jetpack Compose
- Open-Matchday açık CSV veri kümesi + OpenLigaDB yedek API
- Android SharedPreferences (yerel tahmin kaydı)
- GitHub Actions (debug APK derleme)
