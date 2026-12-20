# KohaStaff — web sitesi

**KohaStaff**, Koha kütüphane otomasyonu için Android personel uygulamasının tanıtım sayfası.

🌐 **Site:** https://erenoncu0.github.io/KohaStaff-Site/

## İçerik

| Yol | Açıklama |
|---|---|
| `index.html` | Tek dosyalık tanıtım sayfası (CSS gömülü, harici bağımlılık yok) |
| `img/*.png` | Arayüz ekran görüntüleri |
| `.nojekyll` | GitHub Pages'in Jekyll işlemesini kapatır |

## APK

Uygulama dosyası bu deponun **[Releases](https://github.com/ErenOncu0/KohaStaff-Site/releases)** bölümünde yayınlanır
(80 MB olduğu için depo geçmişine değil, sürüm eki olarak eklenir).

Son APK'yı doğrudan indirme bağlantısı:
<https://github.com/ErenOncu0/KohaStaff-Site/releases/latest/download/app-debug.apk>

## Kaynak kod

Kaynak depo (`KohaStaff`) şu an **özel**. Site bu depodaki `docs/index.html` dosyasından üretilir;
kod paylaşıma açıldığında bağlantı buradan verilecektir.

## Notlar

- Sayfa tamamen statiktir: sunucu, takip kodu, harici font veya CDN yok.
- Ekran görüntüleri uygulamanın gerçek Android ekranlarından (emülatör + yerel Koha test sunucusu, örnek veri) alınmıştır.
- Koha, [koha-community.org](https://koha-community.org/) tarafından geliştirilen özgür bir kütüphane
  otomasyon sistemidir; KohaStaff bağımsız bir istemcidir.
