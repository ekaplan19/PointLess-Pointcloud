# PointLess Pointcloud

PointLess Pointcloud, LAS, LAZ ve COPC nokta bulutlarında kesit, ölçüm ve sınıflandırma için Windows masaüstü yazılımıdır; temel sürümü ücretsizdir.

**[Windows için indir](https://indir.3dpointcloud.online/PointLess-1.1.0-Setup.exe)** (sürüm 1.1.0, 168 MB) | [Web sitesi](https://3dpointcloud.online/PointLess/tr/) | [Araç rehberi](https://3dpointcloud.online/PointLess/tr/araclar/) | [English](README.md)

![Havadan LiDAR nokta bulutu açık PointLess Pointcloud ana penceresi](images/overview.jpg)

## Neler yapar

- **Görüntüleme:** LAS, LAZ ve COPC dosyalarını açar. Noktalar dosyadaki renge, yoğunluğa, sınıfa, yüksekliğe, dönüş türü ve numarasına, uçuş hattına ya da GPS zamanına göre renklendirilir. Ekran bir, iki ya da üç görünüme bölünür. Ortofoto, vektör altlık ve dokulu OBJ model katman olarak eklenir.
- **Kesit ve ölçüm:** Görünüm 1'de üç tıkla bir kesit kutusu çizilir; kesit tıklanan pencerede (Görünüm 2 ya da 3) tam çözünürlükte gösterilir. Mesafe, alan ve yükseklik ölçümü, kontrol noktası raporu.
- **Elle sınıflandırma:** çit (fence), fırça ve çizginin üstü / altı araçları, geri alma ile. Kaynak dosya yalnız Kaydet ile değişir.
- **AI sınıflandırma:** genel model (G262) bulutu tek seferde sınıflar: zemin, alçak / orta / yüksek bitki, bina, duvar, alçak ve yüksek hat, ince direk, direk ve gürültü. Ağaç, Araba ve Noise görevleri yalnız kendi sınıflarını bulur. Model her çalıştırmada sunucudan gelir; nokta bulutunuz gönderilmez.
- **Yüzey ve analiz:** GeoTIFF olarak DTM ve DSM, eş yükselti eğrileri, hacim hesabı, seyreltme ve zeminden yükseklik.
- **İşleme:** gürültü süzgeçleri, geometri araçları, alt-örnekleme, ICP ile hizalama ve yüzey ağları.
- **GIS kipi:** OpenStreetMap'ten binalar, yollar, su ve enerji hatları buluta giydirilir; buluttan bina, direk ve tel çıkarılır; yağmur suyunun akışı ve birikmesi; 3B şehir maketi; vektör dışa aktarım.

![Üç görünümde kesit: Görünüm 1 ve 2'de veri, Görünüm 3'te kesit](images/sections.jpg)

## Desteklenen biçimler

| | Girdi | Çıktı |
|---|---|---|
| Nokta bulutu | .las .laz .copc.laz | .las .laz .xyz .csv .ply |
| Ortofoto | .tif .ecw .jp2 (ECW ve JP2 için bilgisayarda GDAL kurulu olmalı) | |
| Vektör altlık | .dxf .shp .geojson .kml .kmz | |
| 3B model | .obj (dokulu, .mtl ile) | |
| Yükseklik modeli | | .tif (GeoTIFF, DTM ve DSM) |
| Eş yükselti ve profil | | .dxf .csv |
| Yüzey ağı | | .ply .obj .dxf |
| GIS vektör | | .gpkg .shp .geojson .kml .dxf .xlsx |
| Görüntü | | .png .jpg (en çok 8192 px) |

Kaynak dosya yalnız Kaydet ile değişir; çıktılar her zaman yeni dosyadır.

## Sistem gereksinimleri

- Windows 10 ve 11, 64 bit
- OpenGL destekli ekran kartı; varsa ayrık GPU kullanılır
- Program Files'a, tüm kullanıcılar için kurulur; yönetici izni ister
- Önbellek açılan dosyanın yanındaki `PointLess_cache` klasörüne yazılır ve bulut başına birkaç GB yer tutabilir; Ayarlar → Performans'tan sabit klasör seçilebilir
- Arayüz dili: Türkçe, English

## Sürümler ve lisans

| | Temel (ücretsiz) | Genel AI (lisanslı) |
|---|:---:|:---:|
| Görüntüleme, katmanlar, ortofoto, vektör altlık, OBJ model | ✓ | ✓ |
| Kesit, ölçüm ve kontrol noktaları | ✓ | ✓ |
| Elle sınıflandırma, geri al ve Kaydet | ✓ | ✓ |
| İşleme: gürültü, geometri, alt-örnekleme, hizalama, yüzey ağları | ✓ | ✓ |
| DTM, DSM, eş yükselti, hacim, seyreltme | ✓ | ✓ |
| GIS: OpenStreetMap, bina, direk, tel, yağmur suyu, 3B şehir maketi, vektör dışa aktarım | ✓ | ✓ |
| AI: Ağaç, Araba ve Noise görevleri | ✓ | ✓ |
| Genel AI modeli G262 (G261 seçilebilir) | | ✓ |

Genel AI modelinin lisansı da bugün ücretsizdir. Uygulamanın sağ üstündeki Lisans düğmesinden talep edilir. Lisans tek bilgisayara bağlıdır ve sürelidir.

## İnternet ve gizlilik

Temel özellikler, ilk açılıştaki kayıttan sonra internetsiz çalışır. İnternet yalnız kayıt (e-postanıza 6 haneli kod gelir), her AI çalıştırması ve GIS kipindeki OpenStreetMap verisi için gerekir. Nokta bulutunuz gönderilmez. Ayrıntılar: [Aydınlatma Metni](https://3dpointcloud.online/PointLess/hukuk/aydinlatma-metni/1.0/tr/).

![OpenStreetMap verisi ve nesne çıkarma ile GIS paneli](images/gis.jpg)

## Kurulum

1. [PointLess-1.1.0-Setup.exe](https://indir.3dpointcloud.online/PointLess-1.1.0-Setup.exe) dosyasını indirip çalıştırın.
2. Kurulum dosyası henüz kod imzalı olmadığı için Windows ilk çalıştırmada "Windows kişisel bilgisayarınızı korudu" uyarısını gösterebilir. Ek bilgi'ye, ardından Yine de çalıştır'a tıklayın.
3. Dosyayı SHA-256 özetiyle karşılaştırabilirsiniz:
   `967266f5f05cd1eb4591dce9e07855cd9161aca659011af3cf65b47d57e9b419`

## Belgeler

- Araç rehberi, her araç için bir sayfa: [Türkçe](https://3dpointcloud.online/PointLess/tr/araclar/) | [English](https://3dpointcloud.online/PointLess/tools/)
- [Sık sorulan sorular](https://3dpointcloud.online/PointLess/tr/#sss)
- [Sürüm notları](CHANGELOG.tr.md)

## Bu depo hakkında

PointLess Pointcloud kapalı kaynaklı bir yazılımdır; bu depoda tanıtımı, ekran görüntüleri ve sürüm notları bulunur. Yazılımın kullanımı [Kullanım Koşulları](https://3dpointcloud.online/PointLess/hukuk/kullanim-kosullari/1.0/tr/)'na tabidir. Kullandığı açık kaynak bileşenler ve lisansları [açık kaynak sayfasında](https://3dpointcloud.online/PointLess/tr/hukuk/acik-kaynak/) listelenir.

## İletişim

Lisans ve destek soruları: pointless.g261@gmail.com ya da [iletişim formu](https://3dpointcloud.online/PointLess/tr/iletisim/).

© 2026 Enes Kaplan
