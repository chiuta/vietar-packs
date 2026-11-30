# Deñişiklikler jurnalı

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · **Qırımtatarca** · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Biçim: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Added
- `scripts/check_licences.mjs --api URL`: Commons yerine başqa bir MediaWiki nöqtası; “ağ yoq” CLI sınavı endi yabıq yerli portnı qullana, şuña köre maşinanıñ internetke ulaşqanına (yaki ulaşmağanına) bağlı degil.

### Changed
- fff-kit 1.8.1: brauzer saqlavnı bloklağanda yaki saqlav olmağanda (`localStorage`/`sessionStorage` hata ata yaki yoq), saife endi toqtamaq yerine vaqtlıq hafıza içi saqlav ile başlay; malümat saife qapatılğanda saqlanmay.
- fff-kit 1.8.1: kiçik idare elementlerini 44 px'ge büyütken qılavuz endi saife bedeniniñ ve ata elementniñ kenişligini de ölçey, şuña köre töşmeler sırası ekrandan çıqa almay (büyütüv grupnı pek keñ yapacaq olsa, grupa tiyilmey).

## [0.2.0] - 2026-11-17

### Added
- Saife: sekiz tilde “Browse”, “Packs”, “Create” ve “Guide” sekmeleri, er sekmede körünür qalğan qırmızı emniyet qutusı, klaviatura qısqa yolları ve ekran oquvcı desteği ile.
- Körüvçi: er tilde qıdıruv (büyük arifler ve aksentler es etile), grup ve zeherli işaret boyunca süzgeçler, adlar, zeherli işaret ve not ile türler saifeleri, notlar, çeşme, beñzerler (bağlantı olaraq), fotolar ve ses bağlantıları; “Not marked toxic” aslâ yeşil körünmey ve daima ihtar ile kele.
- Paketler: ithal (yapıştırma yaki dosye, bir şey qoşulmazdan evel tamamen tekşerile), yüklev, çıqarmaq ve id boyunca almaştırmaq; grup boyunca sanlar; dürüst hal nışanları (“Skeleton”, “Draft”, “Reviewed”) er birisiniñ manası ile.
- Yaratıcı: paket formı, bir qaç tilde adlar, zeherli işaret ve notlar ile tür formı, er eki taraflı beñzer bağlantıları, fotolar ve sesler içün JSON redaktorı, tekşerüv, yüklev ve brauzerde saqlanğan taslaq (brauzerde yer olmasa ihtar ile).
- Paket formatı: `schema.json` (bir tür), `pack.schema.json` (manifest), `data/dist/` içinde qurulğan paketler (format `vietar-pack`, versiya 1) ve format nümunesi olaraq `data/dist/example.json`.
- 71 türli beş ic qurulğan başlanğıç paketi: Romaniya (19 ösümlik ve mantar, 17 quş, 15 sütemizgen) ve Bulğariya ile Moldova içün iskeletler (er biri aynı 10 tür); suni aqıl yardımcısı ile yazılğan taslaqlar ve yalıñız qısmen tekşerilgen, fotosız ve sessiz bağlantısız.
- `scripts/pack.mjs` (qurma, `--check`, `--split`), `scripts/validate.py` (saife ile aynı qaideler, er dosye ve er qurulğan paket içün), `scripts/optimize.py` (fotolar) ve `scripts/check_licences.mjs` (fotolarnıñ lisenziyası ve müellifi; `--online` Wikimedia Commons'tan soray).
- İngilizce ve romence qılavuzlar: `docs/pack-format.md`, `docs/school-class-guide.md`, `docs/contributor-guide.md` ve `docs/review-guide.md`.
- `src/` ve `scripts/build.mjs`: yalğız `index.html` endi `data/dist/` paketleri ic qoyulıp çeşmelerden qurula, ve `--check` onı tekşere.
- Sınavlar: `npm test` ve hub'daki brauzer sınavları.
- ISSUES_GOOD_FIRST ve CODE_OF_CONDUCT sekiz tilge tercime etildi.
- İngiliz, romen, fransız, italyan, ispan, portugal, alman ve macar tillerinde README: hal ve planlaştırılğan çevre bölükleri (`ISSUES_GOOD_FIRST.md`'den alınğan).
- Quralabile (PWA): `manifest.webmanifest`, `sw.js` ve ortaq qıt (`fff-kit/pwa`) tarafından yaratılğan işaretler; saife HTTPS üzerinden ilk ziyaretten soñra ofline çalışa.

### Changed
- Workflow Ubuntu 26.04'te ve Node.js 26'da çalışa, ve paket tekşerüvini, doğrulayıcını, sınavlarnı ve qurma tekşerüvini çalıştıra.
- Malümat endi er tür içün bir dosye ve er paket içün bir manifest (`data/species/`, `data/packs/`), `data/dist/` içine qurulğan; `data/species/example.json`'nı `data/dist/example.json` almaştıra, ve `scripts/validate.py`, README adımları ve şablonlar onıñ bilen deñişti.
- “Yahşı ilk issue'ler” cedveli endi daa yapılacaq işlerni tuta (daa çoq tür, uzman tekşerüvi, fotolar, sesler, tercimeler); evelce sanalağan format şartnamesi, beñzer saası, foto optimizatorı, lisenziya tekşericisi ve mektep sınıfı qılavuzı endi bar.

## [0.1.0] - 2026-11-13

### Added
- İptidaiy iskelet: qurulış, malümat şeması yaki ilk nümuneler, sekiz tilde iştirak qılavuzları.
