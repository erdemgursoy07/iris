<p align="center">
  <img src="assets/icon-512.png" width="112" alt="iris logosu">
</p>

<h1 align="center">iris</h1>
<p align="center"><b>Her kare, en güzel hâliyle.</b><br>Tarayıcıda çalışan, kurulum gerektirmeyen fotoğraf düzenleyici.</p>

<p align="center">
  <img src="assets/ekran-ana.png" width="240" alt="Ana ekran">
  <img src="assets/ekran-duzenleyici.png" width="240" alt="Düzenleyici">
  <img src="assets/ekran-filtreler.png" width="240" alt="Filtreler">
</p>

## Özellikler

- **Ayarla:** Pozlama, kontrast, açık ve koyu tonlar, sıcaklık, canlılık, netlik, eğriler, renk (HSL), renk tonlama, vinyet ve grenli doku
- **Filtreler:** Hazır görünümler; kendi filtreni kaydedip başka fotoğraflara uygulama
- **Kırp:** Oranlar, döndürme, düzeltme, perspektif
- **Rötuş:**
  - Nesne ve kişi silme (cihazda çalışan PatchMatch doldurma)
  - Leke giderme
  - Portre modu (cilt yumuşatma, arka plan bulanıklaştırma)
  - Maskeler (daire, doğrusal, fırça, renk)
- **iris AI:** "Daha sinematik yap" gibi yazarak düzenleme, otomatik özne ve nesne bulma *(aşağıdaki nota bak)*
- **Kolaj stüdyosu:** 1–9 fotoğraf, hazır düzenler, arka plan, gölge ve başlık
- **Dışa aktarma:** Instagram gönderisi ve hikâyesi, WhatsApp, baskı ya da özel boyut. JPG/PNG, önce/sonra görseli, toplu ZIP
- **Geçmiş ve sürümler:** Adım adım geri alma, anlık görüntüler
- **Gizlilik:** Fotoğraflar hiçbir sunucuya yüklenmez, tarayıcıda (IndexedDB) saklanır

## Çalıştırma

Tek bir `index.html` dosyası; derleme ya da kurulum gerekmez.

- **Yerelde:** `index.html` dosyasını tarayıcıda aç. Ya da klasörde `python3 -m http.server` çalıştırıp `http://localhost:8000` adresine git.
- **GitHub Pages ile yayınlama:** Depoda **Settings → Pages → Branch: `main` / `(root)`** seç ve kaydet. Birkaç dakika sonra uygulama `https://<kullanıcı-adın>.github.io/<depo-adı>/` adresinde açılır. Telefonda "Ana ekrana ekle" dersen uygulama simgesiyle açılır.

## Not: iris AI özellikleri

Yazarak düzenleme, otomatik analiz, özne bulma ve nesneyi otomatik bulma özellikleri claude.ai'nin uygulama içi yapay zekâ bağlantısını kullanır. Bu yüzden yalnızca uygulama claude.ai içinde açıldığında çalışır. GitHub Pages ya da yerel kopyada bu düğmeler nazik bir uyarı gösterir. Diğer tüm araçlar (ayarlar, filtreler, kırpma, fırçayla nesne silme, leke giderme, maskeler, kolaj, dışa aktarma) her yerde çalışır.

## Teknik

- Saf HTML, CSS ve JavaScript; çatı (framework) yok
- Canvas 2D piksel hattı, Web Worker'da PatchMatch doldurma
- Yazı tipleri Google Fonts'tan, ZIP için JSZip cdnjs'den yüklenir (internet yoksa sistem yazı tipine geçer)

## Dosyalar

```
index.html             Uygulamanın tamamı
manifest.webmanifest   Ana ekrana ekleme bilgileri
assets/                Simgeler ve ekran görüntüleri
```
