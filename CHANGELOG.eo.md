# Ŝanĝaro

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · **Esperanto** · [Latina](CHANGELOG.la.md)

Formato: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Added
- `scripts/check_licences.mjs --api URL`: alia MediaWiki-finpunkto anstataŭ Commons; la CLI-testo “sen reto” nun uzas fermitan lokan pordon, do ĝi ne plu dependas de tio, ĉu la maŝino havas (aŭ ne havas) interretan aliron.

### Changed
- fff-kit 1.8.1: kiam la retumilo blokas aŭ mankas konservejon (`localStorage`/`sessionStorage` ĵetas eraron aŭ mankas), la paĝo nun startas per provizora konservejo en memoro anstataŭ halti; datumoj ne restas post la fermo de la paĝo.
- fff-kit 1.8.1: la gvidilo, kiu pligrandigas malgrandajn kontrolojn al 44 px, nun mezuras ankaŭ la larĝon de la paĝa korpo kaj de la gepatro, tiel ke vico de butonoj ne plu povas elflui el la ekrano (la grupo restas netuŝita, kiam pligrandigo igus ĝin tro larĝa).

## [0.2.0] - 2026-11-17

### Added
- La paĝo: la langetoj “Browse”, “Packs”, “Create” kaj “Guide” en ok lingvoj, kun ruĝa sekureca skatolo, kiu restas videbla sur ĉiu langeto, klavaraj ŝparvojoj kaj subteno de ekranlegilo.
- La rigardilo: serĉo en ajna lingvo (majuskloj kaj supersignoj ignoritaj), filtriloj laŭ grupo kaj toksa flago, paĝoj de specioj kun nomoj, toksa flago kaj noto, notoj, fonto, similaĵoj (kiel ligiloj), fotoj kaj sonaj ligiloj; “Not marked toxic” neniam estas montrata verde kaj ĉiam portas averton.
- Pakoj: importo (algluo aŭ dosiero, plene kontrolita antaŭ ol io estas aldonita), elŝuto, forigo kaj anstataŭigo laŭ identigilo; nombroj laŭ grupo; honestaj statoinsignoj (“Skeleton”, “Draft”, “Reviewed”) kun la signifo de ĉiu.
- La kreilo: pako-formularo, specio-formularo kun nomoj en pluraj lingvoj, toksa flago kaj notoj, similaĵaj ligiloj en ambaŭ direktoj, JSON-redaktilo por fotoj kaj sonoj, kontrolo, elŝuto, kaj malneto konservita en la retumilo (kun averto, kiam la retumilo ne havas spacon).
- La pakformato: `schema.json` (specio), `pack.schema.json` (manifesto), konstruitaj pakoj en `data/dist/` (formato `vietar-pack`, versio 1) kaj `data/dist/example.json` kiel formata ekzemplo.
- Kvin enkonstruitaj komencaj pakoj kun 71 specioj: Rumanio (19 plantoj kaj fungoj, 17 birdoj, 15 mamuloj) kaj skeletoj por Bulgario kaj Moldavio (la samaj 10 specioj ĉiu); malnetoj skribitaj kun AI-asistanto kaj kontrolitaj nur parte, sen fotoj kaj sen sonaj ligiloj.
- `scripts/pack.mjs` (konstruo, `--check`, `--split`), `scripts/validate.py` (la samaj reguloj kiel la paĝo, por ĉiu dosiero kaj ĉiu konstruita pako), `scripts/optimize.py` (fotoj) kaj `scripts/check_licences.mjs` (licenco kaj aŭtoro de fotoj; `--online` demandas Wikimedia Commons).
- Gvidiloj en la angla kaj rumana: `docs/pack-format.md`, `docs/school-class-guide.md`, `docs/contributor-guide.md` kaj `docs/review-guide.md`.
- `src/` kaj `scripts/build.mjs`: la unuopa `index.html` nun estas konstruita el la fontoj kun la pakoj de `data/dist/` enigitaj, kaj `--check` kontrolas ĝin.
- Testoj: `npm test` kaj retumilaj testoj en la hub.
- ISSUES_GOOD_FIRST kaj CODE_OF_CONDUCT tradukitaj en ĉiujn ok lingvojn.
- README en la angla, rumana, franca, itala, hispana, portugala, germana kaj hungara: sekcioj pri stato kaj planita amplekso (derivitaj el `ISSUES_GOOD_FIRST.md`).
- Instalebla (PWA): `manifest.webmanifest`, `sw.js` kaj piktogramoj generitaj de la komuna ilaro (`fff-kit/pwa`); la paĝo funkcias senrete post la unua vizito per HTTPS.

### Changed
- La laborfluo funkcias sur Ubuntu 26.04 kaj Node.js 26, kaj ruligas la pakokontrolon, la validigilon, la testojn kaj la konstrukontrolon.
- La datumoj nun estas unu dosiero por specio kaj unu manifesto por pako (`data/species/`, `data/packs/`), konstruitaj en `data/dist/`; `data/species/example.json` estas anstataŭita de `data/dist/example.json`, kaj `scripts/validate.py`, la paŝoj de la README kaj la ŝablonoj ŝanĝiĝis kune kun ĝi.
- La listo de “bonaj unuaj problemoj” nun enhavas tion, kio ankoraŭ restas farenda (pli da specioj, fakula revizio, fotoj, sonoj, tradukoj); la formata specifo, la kampo de similaĵoj, la foto-optimumigilo, la licenca kontrolilo kaj la gvidilo por lerneja klaso, kiujn ĝi antaŭe listigis, ekzistas.

## [0.1.0] - 2026-11-13

### Added
- Komenca skeleto: strukturo, datuma skemo aŭ unuaj ekzemploj, kontribuaj gvidiloj en ok lingvoj.
