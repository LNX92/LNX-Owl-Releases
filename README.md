# LNX Owl

Windows 10 ve 11 için bildirim alanında duran performans bekçisi. Bu depoda yalnız kurulum dosyaları durur; uygulama yeni sürümleri buradan denetler.

**[Son sürümü indir](https://github.com/LNX92/LNX-Owl-Releases/releases/latest)**

Her sürümün notlarında dosyanın SHA-256 değeri yazar. Uygulama, indirdiği kurulum dosyasını GitHub'daki özetle karşılaştırmadan çalıştırmaz.

## Ne yapar

- **İşlemci dengesi:** yük artınca arka plandaki ağır programı geri çeker, yük bitince eski hâline getirir
- **Takılan program:** boşa dönen hizmeti sınırlar, takılan programı haber verir
- **Bellek:** bellek dolunca boşta duran programlardan bellek geri alır
- **Temizlik:** bilgisayar boştayken 3 günden eski geçici dosyaları siler
- **Başlangıç:** Windows ile başlayan yeni programı haber verir
- **Güncellemeler:** yeni sürümü altı saatte bir denetler, siz tıklayınca kurar; pencereden kapatılabilir

Hiçbir programı kapatmaz. İlk kurulumda yalnız gözler ve ne yapacağını günlüğe yazar; korumaları siz başlatırsınız.

## Sınırlar

Tam koruma yönetici hesabı ister. Standart hesapta yalnız o kullanıcının programlarına ve geçici dosyalarına dokunur, güncellemeyi de kendisi kuramaz: kurulum dosyasını bu sayfadan indirip çalıştırın.

## Gereksinimler

Windows 10 (1809 ve sonrası) veya 11, 64 bit. Kurulum yönetici izni ister. Dosyalar imzalı değildir; SmartScreen ilk açılışta uyarabilir.
