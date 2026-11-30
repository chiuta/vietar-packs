# Changelog

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · **Romani čhib** · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formato: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Thodo
- `scripts/check_licences.mjs --api URL`: jekh aver MediaWiki endpoint ando than le Commons; o “bi rjeta” CLI test akana folosinel jekh phandlo lokalo port, aleske maj na dependinel te si vaj te na si le mašinake internet.

### Paruvdo
- fff-kit 1.8.1: kana o browseri phandel vaj na si les than te thovel (`localStorage`/`sessionStorage` den greša vaj na si), e phurd akana startinel le jekh temporaro storage ande memorie ando than te ačhel; e data na ačhen pale sar phandes e phurd.
- fff-kit 1.8.1: o ghido save bariarel e tikne kontroluri dži ke 44 px akana ćhinel ni e phariba le phurdako body thaj le dadeskoro, aleske jekh rindo butonura maj na šaj te nikjalel avri katar o ekrano (e grupa na si parudi te o bariaripe ka kerel la but phari).

## [0.2.0] - 2026-11-17

### Thodo
- E phurd: e tab-ura “Browse”, “Packs”, “Create” thaj “Guide” ande oxto čhiba, le jekh lalo siguranca blok save ačhel dikhlo pe sako tab, tastaturake sig-drumura thaj screen-reader ažutipe.
- O dikhitori: rodipe ande sako čhib (bare literi thaj akcenturi na dikhenpe), filturi pala grupa thaj toxic flag, phurde le speciengere le anavenca, toxic flag thaj notica, notici, sursa, look-alikes (sar linkura), fotografie thaj glasoskere linkura; “Not marked toxic” ni kana na sikavelpe zeleno thaj sagda lel jekh sikhavipe.
- Pakete: import (čhiv vaj fișieri, dikhlo sasto angla te thovelpe khanči), telejaribe, ćhidipe avri thaj ćhivipe ando than pala id; ginavipa pala grupa; ćaće status badge-ura (“Skeleton”, “Draft”, “Reviewed”) le so phenel sako.
- O kerditori: jekh formo le paketoske, jekh formo le speciake le anavenca ande but čhiba, toxic flag thaj notici, look-alike linkura ande duj rigi, jekh JSON editori pala fotografie thaj glasura, jekh dikhiben, jekh telejaribe, thaj jekh draft ačhado ando browseri (le jekh sikhavipe kana o browseri na si les than).
- O formato le paketoskoro: `schema.json` (jekh specia), `pack.schema.json` (jekh manifesto), kerde pakete ande `data/dist/` (formato `vietar-pack`, versia 1) thaj `data/dist/example.json` sar misal le formatoske.
- Panč andre-kerde angluna pakete le 71 specie: Romania (19 rukhe thaj ćirkandura, 17 čiriklja, 15 sisakoske ćirdende), thaj skeletura pala Bulgaria thaj Moldova (e isti 10 specie sakone); draft-ura ramome le jekh AI ažutitoriha thaj dikhle numa pe kotor, bi fotografie thaj bi glasoskere linkura.
- `scripts/pack.mjs` (build, `--check`, `--split`), `scripts/validate.py` (e isti rukha sar e phurd, pala sako fișieri thaj sako kerdo paketo), `scripts/optimize.py` (fotografie) thaj `scripts/check_licences.mjs` (licenca thaj autori le fotografiengoro; `--online` pučel e Wikimedia Commons).
- Ghidura ande Angleziko thaj Romanes: `docs/pack-format.md`, `docs/school-class-guide.md`, `docs/contributor-guide.md` thaj `docs/review-guide.md`.
- `src/` thaj `scripts/build.mjs`: o korkoro `index.html` akana kerelpe katar e sursi le paketenca katar `data/dist/` andre, thaj `--check` dikhel les.
- Testi: `npm test` thaj browser testi ando hub.
- ISSUES_GOOD_FIRST thaj CODE_OF_CONDUCT prevodime ande sa e oxto čhiba.
- README ande Angleziko, Romanes, Fransuzeste, Italianeste, Spanioleste, Portugaleste, Nemcike thaj Ungrike: e sekcie pala status thaj pala o planuimo scop (kerde katar `ISSUES_GOOD_FIRST.md`).
- Šaj te instalinelpe (PWA): `manifest.webmanifest`, `sw.js` thaj ikoni kerde katar o shared kit (`fff-kit/pwa`); e phurd kerel buti offline palo angluno dikhiben prin HTTPS.

### Paruvdo
- O workflow ćelel pe Ubuntu 26.04 thaj Node.js 26, thaj ćelel o pack check, o validator, e testi thaj o build check.
- E data akana si jekh fișieri pala sako specia thaj jekh manifesto pala sako paketo (`data/species/`, `data/packs/`), kerde ande `data/dist/`; `data/species/example.json` si ćhivdo pale le `data/dist/example.json`, thaj `scripts/validate.py`, e README stepi thaj e šablonura paruvde lesa.
- E lista “good first issues” akana ačhavel so si te kerelpe (maj but specie, review katar ekspertura, fotografie, glasura, prevodura); e specifikacia le formatoski, o look-alike ćhando, o fotografiengoro optimizeri, o licencako dikhitori thaj o ghido le školakere klasake save sas ande lista maj anglal akana si.

## [0.1.0] - 2026-11-13

### Thodo
- Angluno skeleto: struktura, schema le datenge vaj e angluna misali, ghidura pala kontribucie ande oxto čhiba.
