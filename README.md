# resimkene

Yatay şeritlere bölünmüş iki görselin PNG parçalarını barındıran depo. Kod içermez; dosyalar numara sırasıyla
alt alta dizildiğinde görselin tamamı ortaya çıkar.

## İçerik

| Konum | Dosyalar | Parça boyutu | Birleşince |
| --- | --- | --- | --- |
| Kök dizin | `0.png` … `15.png` (16 parça) | 500 × 30 piksel | 500 × 480 piksellik sarı, geometrik logo |
| `b/` | `0.png` … `5.png` (6 parça) | 500 × 26 piksel | 500 × 156 piksellik pembe zeminli "HELIOS YETKİLİ" afişi |

Tüm parçalar saydam arka plan destekli (RGBA) PNG dosyalarıdır. `b/b`, klasörü GitHub arayüzünden oluşturmak
için eklenmiş yer tutucu dosyadır.

## Kullanım

Parçalar 0'dan başlayarak sırayla, aralarında boşluk bırakmadan alt alta yerleştirilir. Nerede kullanıldıkları
depoda belirtilmemiştir. Bütün görseli yeniden elde etmek için (ImageMagick ile):

```bash
magick $(seq -f '%g.png' 0 15) -append logo.png
magick $(seq -f 'b/%g.png' 0 5) -append afis.png
```
