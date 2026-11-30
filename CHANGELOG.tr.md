# Değişiklik günlüğü

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · **Türkçe** · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Biçim: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Eklendi
- `scripts/check_licences.mjs --api URL`: Commons yerine başka bir MediaWiki uç noktası; “ağ yok” CLI testi artık kapalı bir yerel bağlantı noktası kullanır, bu yüzden makinenin internet erişimine sahip olup olmamasına bağlı değildir.

### Değişti
- fff-kit 1.8.1: tarayıcı depolamayı engellediğinde ya da depolama bulunmadığında (`localStorage`/`sessionStorage` hata verir ya da yoktur), sayfa artık durmak yerine geçici bellek içi depolamayla başlar; sayfa kapatıldıktan sonra veriler saklanmaz.
- fff-kit 1.8.1: küçük denetimleri 44 px'e büyüten kılavuz artık sayfa gövdesinin ve üst öğenin genişliğini de ölçer; böylece bir düğme sırası ekranın dışına taşamaz (büyütme grubu çok genişletecekse grup olduğu gibi bırakılır).

## [0.2.0] - 2026-11-17

### Eklendi
- Sayfa: sekiz dilde “Browse”, “Packs”, “Create” ve “Guide” sekmeleri; her sekmede görünür kalan kırmızı bir güvenlik kutusu, klavye kısayolları ve ekran okuyucu desteğiyle.
- Görüntüleyici: herhangi bir dilde arama (büyük harfler ve aksanlar yok sayılır), gruba ve zehirli işaretine göre süzgeçler, adları, zehirli işaretini ve notu içeren tür sayfaları, notlar, kaynak, benzer türler (bağlantı olarak), fotoğraflar ve ses bağlantıları; “Not marked toxic” asla yeşil gösterilmez ve her zaman bir uyarı taşır.
- Paketler: içe aktarma (yapıştırma ya da dosya, bir şey eklenmeden önce tamamen denetlenir), indirme, kaldırma ve kimliğe göre değiştirme; gruba göre sayımlar; her birinin ne anlama geldiğini söyleyen dürüst durum rozetleri (“Skeleton”, “Draft”, “Reviewed”).
- Oluşturucu: bir paket formu, birkaç dilde adlar, zehirli işareti ve notlarla bir tür formu, iki yönde benzer tür bağlantıları, fotoğraflar ve sesler için bir JSON düzenleyicisi, bir denetim, bir indirme ve tarayıcıda tutulan bir taslak (tarayıcıda yer yoksa bir uyarıyla).
- Paket biçimi: `schema.json` (bir tür), `pack.schema.json` (bir bildirim), `data/dist/` içinde derlenmiş paketler (biçim `vietar-pack`, sürüm 1) ve bir biçim örneği olarak `data/dist/example.json`.
- 71 türlü beş yerleşik başlangıç paketi: Romanya (19 bitki ve mantar, 17 kuş, 15 memeli) ve Bulgaristan ile Moldova için iskeletler (her biri aynı 10 tür); bir yapay zekâ yardımcısıyla yazılmış, yalnızca kısmen denetlenmiş taslaklar; fotoğraf ve ses bağlantısı yok.
- `scripts/pack.mjs` (derleme, `--check`, `--split`), `scripts/validate.py` (sayfayla aynı kurallar, her dosya ve her derlenmiş paket için), `scripts/optimize.py` (fotoğraflar) ve `scripts/check_licences.mjs` (fotoğrafların lisansı ve yazarı; `--online` Wikimedia Commons'a sorar).
- İngilizce ve Rumence kılavuzlar: `docs/pack-format.md`, `docs/school-class-guide.md`, `docs/contributor-guide.md` ve `docs/review-guide.md`.
- `src/` ve `scripts/build.mjs`: tek `index.html` artık `data/dist/` paketleri gömülü olarak kaynaklardan derlenir ve `--check` bunu doğrular.
- Testler: `npm test` ve merkezde tarayıcı testleri.
- ISSUES_GOOD_FIRST ve CODE_OF_CONDUCT sekiz dilin hepsine çevrildi.
- İngilizce, Rumence, Fransızca, İtalyanca, İspanyolca, Portekizce, Almanca ve Macarca README: durum ve planlanan kapsam bölümleri (`ISSUES_GOOD_FIRST.md` dosyasından türetildi).
- Kurulabilir (PWA): `manifest.webmanifest`, `sw.js` ve paylaşılan kit (`fff-kit/pwa`) tarafından üretilen simgeler; sayfa HTTPS üzerinden ilk ziyaretten sonra çevrimdışı çalışır.

### Değişti
- İş akışı Ubuntu 26.04 ve Node.js 26 üzerinde çalışır ve paket denetimini, doğrulayıcıyı, testleri ve derleme denetimini çalıştırır.
- Veriler artık tür başına bir dosya ve paket başına bir bildirimdir (`data/species/`, `data/packs/`) ve `data/dist/` içine derlenir; `data/species/example.json` dosyasının yerini `data/dist/example.json` alır ve `scripts/validate.py`, README adımları ve şablonlar onunla birlikte değişti.
- “İlk katkı için uygun sorunlar” listesi artık yapılması gerekenleri içerir (daha fazla tür, uzman incelemesi, fotoğraflar, sesler, çeviriler); eskiden listelediği biçim belirtimi, benzer tür alanı, fotoğraf iyileştiricisi, lisans denetleyicisi ve okul sınıfı kılavuzu artık mevcuttur.

## [0.1.0] - 2026-11-13

### Eklendi
- İlk iskelet: yapı, veri şeması ya da ilk örnekler, sekiz dilde katkı rehberleri.
