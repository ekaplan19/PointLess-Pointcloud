# Sürüm notları

[English](CHANGELOG.md)

## 1.1.0 (Kasım 2026)

[İndir](https://indir.3dpointcloud.online/PointLess-1.1.0-Setup.exe) | SHA-256 `967266f5f05cd1eb4591dce9e07855cd9161aca659011af3cf65b47d57e9b419`

### Yenilikler ve değişiklikler

- AI modelleri artık bilgisayara kurulmaz; model her çalıştırmada sunucudan gelir.
- Yeni genel model G262 varsayılan oldu; G261 seçilebilir.
- AI Sınıflandırma'da üç hız var: Çok hızlı (varsayılan), Hızlı ve En iyi sonuç.
- Model adımı, sonuçları değiştirmeden yaklaşık iki kat hızlı.
- Ağaç, Araba ve Noise görevleri lisans istemez.
- GIS kipi artık lisans istemez; lisans yalnız genel AI modeli içindir.
- Her AI çalıştırması sayılır. Genel modelde dosyaların tam yolları 2 yıl saklanır; Ağaç, Araba ve Noise görevlerinde dosya yolu gönderilmez.
- Önbellek, açılan dosyanın yanındaki `PointLess_cache` klasörüne yazılır. İsterseniz Ayarlar'dan sabit bir klasör seçebilirsiniz.
- Tools menüsünün adı İşleme oldu.
- Araç pencereleri temel ayarları gösterir; diğerleri Daha fazla seçenek ile açılır.
- Üst çubuğun sırası değişti; Tuş modu menüsünün adı Fare modu oldu. Son açılan dosyalarda klasör de görünür.
- Nokta bulutları ve OBJ modeller daha hızlı açılır.
- Kayıtta e-posta adresi 6 haneli kodla doğrulanır; Kullanım Koşulları ve Aydınlatma Metni gösterilir.
- 1.0.0'dan yükseltenler ilk açılışta Kullanım Koşulları'nı kabul eder ve e-posta adreslerini bir kez doğrular.
- Kayıt ve lisans başvurusunda telefon alanı kaldırıldı.
- Üst çubuğun sağındaki yeni Lisans düğmesi kalan günü gösterir; lisans yoksa "Lisans talep et" yazar. Lisans penceresinden süre uzatımı da talep edilir ve bitişe 7 gün kala açılışta uyarı çıkar.
- OpenStreetMap verisinde atıf gösterilir ve adil kullanım sınırlarına uyulur.
- Koordinat sistemi: dosyada tanımlı değilse tüm dünyadaki EPSG koordinat sistemleri arasından aranıp seçilebilir.

### Düzeltmeler

- Kurulu sürümde sınıflandırma araçları
- Menüden ortofoto, vektör altlık ve OBJ model ekleme
- Blok yöneticisi
- Disk meşgulken düzenlemeleri kaydetme
- Okunamayan bir dosya varken birden çok dosya açma
