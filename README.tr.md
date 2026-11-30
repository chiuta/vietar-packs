# VietAR Packs

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Sürüm: 0.2.1 · Son güncelleme: 2026-11-22

🌐 https://vietar-packs.chiuta.ro

> VietAR için bölgesel tür paketleri: yerel yaban hayatının ve bitkilerin adları, fotoğrafları ve sesleri.

Ticarete konu olmayan (trade-free): izleme yok, reklam yok, hesap yok, çevrimdışı çalışır.

## Durum

Alfa, kullanılabilir: tek `index.html` bölgesel tür paketlerine göz atar, bunları içe aktarır, denetler ve oluşturur: birden fazla dilde adlar, bir zehirlilik işareti, tehlikeli benzer türler, lisanslı fotoğraflar ve xeno-canto seslerine bağlantılar. Toplam 71 türlük beş yerleşik başlangıç paketi içerir (Romanya: 19 bitki ve mantar, 17 kuş ve 15 memeli; Bulgaristan ve Moldova: her biri aynı 10 yaygın tür, iskelet olarak). Her yerleşik paket bir taslak ya da iskelettir: adlar ve notlar bir yapay zekâ asistanıyla yazıldı ve yalnızca kısmen denetlendi, hiçbir biyolog, mikolog veya anadili konuşan kişi bunları gözden geçirmedi ve henüz fotoğraf ya da ses bağlantısı içermiyorlar. Sayfa hiçbir şeyi teşhis etmez ve bir saha rehberi değildir: «Zehirli olarak işaretlenmedi» etiketi asla yemek ya da dokunmak için güvenli anlamına gelmez. VietAR uygulaması bu paketleri henüz içe aktaramaz.

## Ne yapar

- «Göz at» («Browse»): bir paket seçin, herhangi bir dildeki bir adla veya Latince adla arayın (büyük harfler ve aksanlar önemli değildir), gruba ve zehirlilik işaretine göre süzün ve bir türü açın: adları (sayfanın dilinde, yedek olarak İngilizce), zehirlilik işareti ve zehirlilik notu, notlar, kaynak, sıkça karıştırıldığı türler (her biri bir bağlantı), fotoğraflar ve ses bağlantıları. Kırmızı bir güvenlik kutusu her sekmede görünür kalır ve sayfanın ne olmadığını söyler.
- «Paketler» («Packs»): yerleşik paketler ve sizin içe aktardıklarınız (JSON'u yapıştırın veya bir dosya seçin; aynı anda en fazla 12), her biri bölgesi, sürümü, lisansı, yazarları, dürüst bir durum rozeti («İskelet», «Taslak», «Gözden geçirildi») ve gruplara göre sayılarla; herhangi bir paketi indirin ya da içe aktardıklarınızı kaldırın. Bir paket eklenmeden önce tamamen denetlenir: bir şey yanlışsa hiçbir şey içe aktarılmaz ve neyin düzeltileceğini görürsünüz.
- «Oluştur» («Create»): bir okul sınıfı, bir doğa kulübü veya bir bölge için paket hazırlayın: paketi doldurun, türleri tek tek ekleyin (en fazla 400), benzer türleri iki yönde bağlayın, paketi depoyla aynı kurallarla denetleyin ve dosyayı indirin. Siz çalışırken taslak bu tarayıcıda tutulur. Burada hazırlanan bir paket asla gözden geçirilmiş olarak işaretlenmez; fotoğraflar ve sesler türün JSON'u aracılığıyla eklenir.
- «Kılavuz» («Guide»): sayfanın nasıl kullanılacağı ve fotoğraflı ve sesli bir tür örneği.
- Biçim: `data/species/` içinde tür başına bir JSON dosyası, `data/packs/` içinde paket başına bir manifest, `data/dist/` içinde tam paketler (biçim `vietar-pack`) olarak derlenir; `schema.json` ve `pack.schema.json` ile tanımlanır ve `docs/pack-format.md` içinde açıklanır.
- Katkıda bulunanlar için araçlar: `scripts/pack.mjs` (paketleri derler ve indirilen bir paketi dosyalara böler), `scripts/validate.py`, `scripts/optimize.py` (bir fotoğrafı en fazla 640 px'lik, üstverisiz WebP'ye dönüştürür), `scripts/check_licences.mjs` (fotoğraf lisansları, `--online` ile çevrimiçi). Arayüz sekiz dildedir ve klavyeyle ve ekran okuyucuyla çalışır.
- Bir uygulama olarak kurulabilir ve HTTPS üzerinden sunulduğunda ilk ziyaretten sonra çevrimdışı kullanılabilir (bir service worker sayfayı saklar; başka hiçbir şey saklanmaz veya gönderilmez). İndirilmiş bir dosyadan açıldığında kurulum olmadan aynı şekilde çalışır.

## Nasıl çalışır

- Bir tür dosyası ve bir manifest (tür kimliklerinin listesi ve sayısı) tam bir paket olur: `node scripts/pack.mjs` bunu `data/dist/<id>.json` içine yazar. Sayfa `data/dist/` içeriğini gömer, dolayısıyla göz attığınız şey tam olarak indirdiğiniz şeydir.
- `schema.json` ve `pack.schema.json` dosyaları tanımlar; `scripts/validate.py` bunları ve bir şemanın ifade edemediği kuralları uygular: dosya adı, kimlik ve Latince ad uyumludur, grup âlemle uyumludur, bitkiler ve mantarlar zehirli olup olmadıklarını belirtir, zehirli bir türün zehirlilik notu vardır, benzer türler birbirine işaret eder, fotoğraflar 3 MB içinde kalır, gözden geçirilmiş bir paket gözden geçireni ve tarihi belirtir. `src/engine.mjs` aynı kuralları sayfada uygular; testler ikisini karşılaştırır.
- Tasarımdan güvenli: bir paketteki metin her zaman metin olarak gösterilir, asla HTML olarak; bağlantılar yalnızca `https://` adreslerini açar; sayfa hiçbir ağ isteği yapmaz (fotoğraflar gömülüdür, sesler xeno-canto.org'u yeni sekmede açan bağlantılardır); içe aktarılan bir paket ve kayıtlı durum sayfa yüklenirken yeniden denetlenir, böylece hasarlı veya düşmanca olan reddedilir, güvenilmez.
- `src/ui.js`, `src/i18n.mjs` ve `src/app.css` arayüzdür; `scripts/build.mjs` tek `index.html` dosyasını `src/` içinden derler ve `data/dist/` paketlerini gömer; sayfa güncel değilse `node scripts/build.mjs --check` başarısız olur.
- Testler: `npm test` (motor, doğrulayıcı eşdeğerliği, betikler, lisans denetleyicisi, fotoğraf iyileştirici, belgeler) ve merkezdeki tarayıcı testleri (sekiz dil, erişilebilirlik, düşmanca içe aktarmalar, sınırlar, dolu depolama). Geliştirme için Node.js 24 veya daha yenisi ile `jsonschema` kurulu Python 3 gerekir (Pillow yalnızca fotoğraf iyileştirici için); sayfanın kendisi ES2017'yi bilen bir tarayıcı gerektirir.
- `manifest.webmanifest`, `sw.js` ve simgeler, ortak kit aracılığıyla `node scripts/build.mjs` tarafından üretilir (`src/app.json` içindeki `pwa`); `--check` bunları da doğrular ve `npm test` manifestin, service worker sürümünün ve CSP'nin sayfayla eşleştiğini denetler.

## Dürüst sınırlar

- Yerleşik paketler taslaktır: adlar ve notlar bir yapay zekâ asistanıyla genel bilgiden yazıldı ve yalnızca kısmen herkese açık sayfalarla karşılaştırıldı. Hiçbir biyolog, mikolog veya anadili konuşan kişi bunları gözden geçirmedi. Bulgar ve Moldova paketleri 10'ar türlük iskeletlerdir.
- «Zehirli olarak işaretlenmedi» yalnızca bu pakette kimsenin türü zehirli olarak işaretlemediği anlamına gelir. Bir bitkinin veya mantarın yenilebilir ya da güvenli olduğuna dair asla bir beyan değildir ve paketler benzer türlerin nasıl ayırt edileceğini öğretmez. Bu sayfaya dayanarak asla yabani bir bitki veya mantar yemeyin.
- Yerleşik paketler hiçbir fotoğraf ve ses bağlantısı içermez, çünkü lisanslar ve kayıt numaraları çevrimdışı doğrulanamadı. Biçim her ikisini de yazar, lisans ve kaynakla birlikte destekler.
- Burada içe aktarılan paketler yalnızca bu tarayıcıda saklanır; site verilerini temizlemek bunları kaldırır. Önem verdiklerinizi indirin.
- VietAR uygulaması bu paketleri henüz içe aktaramaz. Şimdilik paketler bu sayfada ve depodaki betiklerle okunur ve denetlenir.
- Arayüz çevirileri makine tarafından yazıldı ve anadili konuşanlarca gözden geçirilmedi. Tür adları ve notlar paketin dilinde görünür, yedek olarak İngilizce kullanılır.

## 5 dakikada katkıda bulunun

1. Bu depoyu çatallayın (fork).
2. Bir paket hazırlayın veya genişletin: sayfada «Create» sekmesini kullanıp dosyayı indirin ya da `data/species/<latin-name>.json` dosyalarını elle yazın (bkz. `docs/pack-format.md`).
3. İndirilen bir paketi `node scripts/pack.mjs --split vietar-pack-<id>.json` ile dosyalara çevirin ya da yeni tür kimliklerini `data/packs/` içindeki paketin manifestine ekleyin.
4. `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` ve `node scripts/build.mjs` komutlarını çalıştırın.
5. Bir pull request açın — veri katkıları kodlama gerektirmez. Her ad, not ve zehirlilik işareti için bir kaynak verin ve bir paketi asla kendiniz gözden geçirilmiş olarak işaretlemeyin (bkz. `docs/review-guide.md`).

## İyi ilk görevler

Hazır görevler için `ISSUES_GOOD_FIRST.md` dosyasına bakın.

## Lisans

Kod: MIT. Veri: her paket kendi lisansını belirtir (CC0-1.0, CC-BY-4.0 veya CC-BY-SA-4.0); yerleşik paketler CC0-1.0'dır. Fotoğraflar ve sesler kendi lisanslarını korur: her biri yazarını, lisansını ve kaynağını belirtir. Katkıda bulunulan veri: kaynağını belirtin; katıldığı paketin lisansı altında yayımlanır.

## Destek

Bu proje işinize yarıyorsa [bana bir kahve ısmarlayabilirsiniz](https://buymeacoffee.com/echo.of.the.strings).

## Katkıda bulunanlar

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pull request'inizde `@all-contributors please add @you for data` yazarak kendinizi ekleyin.
