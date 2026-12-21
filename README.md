# agiletech.com.tr

Agiletech Yazılım ve Danışmanlık Limited Şirketi kurumsal web sitesi.
Jekyll ile yazılmıştır ve GitHub Pages tarafından otomatik derlenir. Bilgisayara bir şey kurmak gerekmez.
Çıktı yalnızca HTML ve CSS'tir: JavaScript, dış font, çerez veya takip yoktur.

## Nereyi düzenlemeliyim?

| Ne | Dosya |
|---|---|
| Şirket bilgileri (unvan, adres, e-posta, MERSİS, vergi, hizmetler, hakkımızda) | `_data/sirket.yml` |
| Üst menü | `_data/menu.yml` |
| Sayfa metinleri | `index.html`, `hakkimizda.html`, `iletisim.html`, `kunye.html`, `kvkk.html`, `cerez-politikasi.html`, `404.html` |
| Ortak üst/alt bölüm ve ana sayfa girişi | `_layouts/default.html` |
| Görünüm | `assets/css/site.css` |
| Logo | `assets/img/logo-yazi.png` / `logo-yazi-koyu.png` (kelime logosu), `logo-monogram.svg` / `logo-monogram-koyu.svg` (AT), `favicon.svg` |

## Sayfalar

| Sayfa | Adres |
|---|---|
| Ana sayfa | `/` |
| Hakkımızda | `/hakkimizda/` |
| İletişim | `/iletisim/` |
| Şirket bilgileri (künye) | `/kunye/` |
| KVKK aydınlatma metni | `/kvkk/` |
| Çerez politikası | `/cerez-politikasi/` |
| 404 | `/404.html` |

`/kunye` gibi sonunda eğik çizgi olmayan adresler, GitHub Pages tarafından `/kunye/` adresine yönlendirilir.

Yayına alma için `YAYINA-ALMA.md`, kalan işler için `KALAN-ISLER.md` dosyasına bakın.
