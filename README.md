# kasif-ayar

Kâşif uygulamasının internetten okuduğu ayar dosyası.

- `ayar_kaynak.json`: elle düzenlenen ayarlar.
- `ayar.json`: uygulamanın okuduğu imzalı dosya. Elle düzenlenmez; imzası bozulur ve uygulama onu yok sayar.

## Ayar değiştirmek

1. `ayar_kaynak.json` dosyasını düzenleyin.
2. Uygulama klasöründe (`kasif`) çalıştırın: `dart run tool/ayar_yayinla.dart`
3. Bu klasörde: `git add -A; git commit -m "ayar"; git push`

Değişiklik birkaç dakika içinde yayılır; kullanıcılar uygulamayı bir sonraki açışlarında alır.

## Alanlar

| Alan | Örnek | Açıklama |
|---|---|---|
| `kisaKodlar` | `{"haritapati": "kasif_premium_indirim15"}` | Kısa indirim kodu ve satışa sunduğu mağaza ürünü. Kod küçük harf ve rakamla yazılır. `{}` bütün kısa kodları kapatır. |
| `iptalKodlar` | `[3, 7]` | Geçersiz kılınan imzalı kodların numaraları. |
| `ucretsizAdet` | `2` | Her kategoride ücretsiz açık harita kartı sayısı. |
| `bildirimSaat` | `"19:30"` | Hatırlatma bildirimi saati. |
| `bildirimler` | `[["Başlık", "Metin"]]` | Hatırlatma cümleleri. Boşsa uygulamadakiler kullanılır. |

Yazılmayan alan uygulamadaki varsayılanla çalışır.