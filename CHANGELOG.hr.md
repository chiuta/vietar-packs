# Dnevnik promjena

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · **Hrvatski** · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Added
- `scripts/check_licences.mjs --api URL`: drugi MediaWiki krajnji URL umjesto Commonsa; CLI test „bez mreže” sada koristi zatvoreni lokalni port, pa više ne ovisi o tome ima li računalo pristup internetu ili ga nema.

### Changed
- fff-kit 1.8.1: kada preglednik blokira pohranu ili je nema (`localStorage`/`sessionStorage` bacaju iznimku ili nedostaju), stranica sada počinje s privremenom pohranom u memoriji umjesto da stane; podaci se ne čuvaju nakon zatvaranja stranice.
- fff-kit 1.8.1: vodič koji povećava male kontrole na 44 px sada mjeri i širinu tijela stranice i roditelja, pa red gumba više ne može iskliznuti sa zaslona (skupina se ne dira kada bi povećanje bilo preširoko).

## [0.2.0] - 2026-11-17

### Added
- Stranica: kartice „Browse”, „Packs”, „Create” i „Guide” na osam jezika, s crvenim sigurnosnim okvirom koji ostaje vidljiv na svakoj kartici, tipkovničkim prečacima i podrškom za čitače zaslona.
- Preglednik: pretraga na bilo kojem jeziku (velika slova i naglasci se ignoriraju), filtri po skupini i oznaci otrovnosti, stranice vrsta s nazivima, oznakom otrovnosti i bilješkom, bilješke, izvor, slične vrste (kao poveznice), fotografije i poveznice na zvuk; „Not marked toxic” nikada se ne prikazuje zeleno i uvijek nosi upozorenje.
- Paketi: uvoz (lijepljenjem ili datotekom, potpuno provjeren prije nego što se išta doda), preuzimanje, uklanjanje i zamjena po id-u; brojevi po skupinama; iskrene značke statusa („Skeleton”, „Draft”, „Reviewed”) s objašnjenjem što svaka znači.
- Stvaralac: obrazac paketa, obrazac vrste s nazivima na više jezika, oznakom otrovnosti i bilješkama, poveznice sličnih vrsta u oba smjera, JSON uređivač za fotografije i zvukove, provjera, preuzimanje i skica koja se čuva u pregledniku (s upozorenjem kada preglednik nema mjesta).
- Format paketa: `schema.json` (vrsta), `pack.schema.json` (manifest), izgrađeni paketi u `data/dist/` (format `vietar-pack`, verzija 1) i `data/dist/example.json` kao primjer formata.
- Pet ugrađenih početnih paketa sa 71 vrstom: Rumunjska (19 biljaka i gljiva, 17 ptica, 15 sisavaca) i kosturi za Bugarsku i Moldaviju (istih 10 vrsta svaki); skice napisane uz AI asistenta i provjerene samo djelomično, bez fotografija i poveznica na zvuk.
- `scripts/pack.mjs` (izgradnja, `--check`, `--split`), `scripts/validate.py` (ista pravila kao stranica, za svaku datoteku i svaki izgrađeni paket), `scripts/optimize.py` (fotografije) i `scripts/check_licences.mjs` (licenca i autor fotografija; `--online` pita Wikimedia Commons).
- Vodiči na engleskom i rumunjskom: `docs/pack-format.md`, `docs/school-class-guide.md`, `docs/contributor-guide.md` i `docs/review-guide.md`.
- `src/` i `scripts/build.mjs`: jedinstveni `index.html` sada se gradi iz izvora s ugrađenim paketima iz `data/dist/`, a `--check` ga provjerava.
- Testovi: `npm test` i testovi preglednika u hubu.
- ISSUES_GOOD_FIRST i CODE_OF_CONDUCT prevedeni na svih osam jezika.
- README na engleskom, rumunjskom, francuskom, talijanskom, španjolskom, portugalskom, njemačkom i mađarskom: odjeljci o statusu i planiranom opsegu (izvedeni iz `ISSUES_GOOD_FIRST.md`).
- Instalabilno (PWA): `manifest.webmanifest`, `sw.js` i ikone koje generira zajednički komplet (`fff-kit/pwa`); stranica radi izvan mreže nakon prvog posjeta preko HTTPS-a.

### Changed
- Tijek rada radi na Ubuntu 26.04 i Node.js 26 te pokreće provjeru paketa, validator, testove i provjeru izgradnje.
- Podaci su sada jedna datoteka po vrsti i jedan manifest po paketu (`data/species/`, `data/packs/`), izgrađeni u `data/dist/`; `data/species/example.json` zamijenjen je s `data/dist/example.json`, a `scripts/validate.py`, koraci u README-u i predlošci promijenjeni su zajedno s tim.
- Popis „dobrih prvih zadataka” sada sadrži ono što je još za učiniti (više vrsta, stručni pregled, fotografije, zvukovi, prijevodi); specifikacija formata, polje sličnih vrsta, optimizator fotografija, provjeravatelj licenci i vodič za školski razred koje je prije navodio postoje.

## [0.1.0] - 2026-11-13

### Added
- Početni kostur: struktura, shema podataka ili prvi primjeri, vodiči za doprinos na osam jezika.
