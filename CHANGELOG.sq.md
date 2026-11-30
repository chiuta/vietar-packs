# Ditari i ndryshimeve

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · **Shqip** · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formati: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Added
- `scripts/check_licences.mjs --api URL`: një endpoint tjetër MediaWiki në vend të Commons; testi CLI “pa rrjet” tani përdor një portë lokale të mbyllur, kështu që nuk varet më nga fakti që makina ka (ose nuk ka) qasje në internet.

### Changed
- fff-kit 1.8.1: kur shfletuesi bllokon ose nuk ka ruajtje (`localStorage`/`sessionStorage` hedhin gabim ose mungojnë), faqja tani niset me ruajtje të përkohshme në memorie në vend që të ndalojë; të dhënat nuk mbahen pasi faqja mbyllet.
- fff-kit 1.8.1: udhëzuesi që zmadhon kontrollet e vogla në 44 px tani mat edhe gjerësinë e trupit të faqes dhe të prindit, kështu që një rresht butonash nuk mund të dalë më jashtë ekranit (grupi lihet i paprekur kur zmadhimi do ta bënte shumë të gjerë).

## [0.2.0] - 2026-11-17

### Added
- Faqja: skedat “Shfleto”, “Paketa”, “Krijo” dhe “Udhëzues” në tetë gjuhë, me një kuti të kuqe sigurie që mbetet e dukshme në çdo skedë, shkurtore tastiere dhe mbështetje për lexuesit e ekranit.
- Shikuesi: kërkim në çdo gjuhë (shkronjat e mëdha dhe theksat shpërfillen), filtra sipas grupit dhe shenjës toksike, faqe llojesh me emra, shenjë toksike dhe shënim, shënime, burim, lloje të ngjashme (si lidhje), fotografi dhe lidhje zanore; “Jo e shënuar toksike” nuk shfaqet kurrë me të gjelbër dhe mban gjithmonë një paralajmërim.
- Paketa: import (ngjitje ose skedar, kontrolluar plotësisht para se të shtohet çfarëdo), shkarkim, heqje dhe zëvendësim sipas identifikuesit; numërime sipas grupit; distinktivë të ndershëm statusi (“Skelet”, “Draft”, “Rishikuar”) me çfarë do të thotë secili.
- Krijuesi: një formular pakete, një formular lloji me emra në disa gjuhë, shenjë toksike dhe shënime, lidhje llojesh të ngjashme në të dyja drejtimet, një redaktues JSON për fotografi dhe tinguj, një kontroll, një shkarkim, dhe një draft i mbajtur në shfletues (me paralajmërim kur shfletuesi nuk ka vend).
- Formati i paketës: `schema.json` (një lloj), `pack.schema.json` (një manifest), paketa të ndërtuara te `data/dist/` (formati `vietar-pack`, versioni 1) dhe `data/dist/example.json` si shembull formati.
- Pesë paketa fillestare të brendshme me 71 lloje: Rumania (19 bimë dhe kërpudha, 17 zogj, 15 gjitarë) dhe skelete për Bullgarinë dhe Moldavinë (të njëjtat 10 lloje secila); drafte të shkruara me një asistent AI dhe të kontrolluara vetëm pjesërisht, pa fotografi dhe pa lidhje zanore.
- `scripts/pack.mjs` (ndërtim, `--check`, `--split`), `scripts/validate.py` (të njëjtat rregulla si faqja, për çdo skedar dhe çdo paketë të ndërtuar), `scripts/optimize.py` (fotografi) dhe `scripts/check_licences.mjs` (licenca dhe autori i fotografive; `--online` pyet Wikimedia Commons).
- Udhëzues në anglisht dhe rumanisht: `docs/pack-format.md`, `docs/school-class-guide.md`, `docs/contributor-guide.md` dhe `docs/review-guide.md`.
- `src/` dhe `scripts/build.mjs`: `index.html` i vetëm tani ndërtohet nga burimet me paketat e `data/dist/` të ngulitura, dhe `--check` e verifikon.
- Teste: `npm test` dhe teste shfletuesi në hub.
- ISSUES_GOOD_FIRST dhe CODE_OF_CONDUCT u përkthyen në të tetë gjuhët.
- README në anglisht, rumanisht, frëngjisht, italisht, spanjisht, portugalisht, gjermanisht dhe hungarisht: seksionet e gjendjes dhe të shtrirjes së planifikuar (nga `ISSUES_GOOD_FIRST.md`).
- I instalueshëm (PWA): `manifest.webmanifest`, `sw.js` dhe ikona të gjeneruara nga kiti i përbashkët (`fff-kit/pwa`); faqja funksionon jashtë linje pas vizitës së parë mbi HTTPS.

### Changed
- Workflow-ja ekzekutohet në Ubuntu 26.04 dhe Node.js 26, dhe ekzekuton kontrollin e paketave, validuesin, testet dhe kontrollin e ndërtimit.
- Të dhënat tani janë një skedar për lloj dhe një manifest për paketë (`data/species/`, `data/packs/`), të ndërtuara te `data/dist/`; `data/species/example.json` zëvendësohet nga `data/dist/example.json`, dhe `scripts/validate.py`, hapat e README dhe shabllonet ndryshuan bashkë me të.
- Lista “çështje të mira për fillim” tani përmban çfarë mbetet për t'u bërë (më shumë lloje, rishikim nga ekspertë, fotografi, tinguj, përkthime); specifikimi i formatit, fusha e llojeve të ngjashme, optimizuesi i fotografive, kontrolluesi i licencave dhe udhëzuesi i klasës shkollore që listoheshin më parë ekzistojnë.

## [0.1.0] - 2026-11-13

### Added
- Skeleti fillestar: struktura, skema e të dhënave ose shembujt e parë, udhëzues kontributi në tetë gjuhë.
