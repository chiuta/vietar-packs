# Seznam změn

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · **Čeština** · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formát: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Added
- `scripts/check_licences.mjs --api URL`: jiný koncový bod MediaWiki místo Commons; test CLI „bez sítě“ nyní používá zavřený místní port, takže už nezávisí na tom, zda má stroj přístup k internetu.

### Changed
- fff-kit 1.8.1: když prohlížeč úložiště blokuje nebo nemá (`localStorage`/`sessionStorage` vyvolají chybu nebo chybí), stránka se nyní spustí s dočasným úložištěm v paměti místo zastavení; data se po zavření stránky neuchovají.
- fff-kit 1.8.1: pomůcka, která zvětšuje malé ovládací prvky na 44 px, nyní měří také šířku těla stránky a rodiče, takže řada tlačítek už nemůže přesáhnout obrazovku (skupina se nechá beze změny, pokud by zvětšení způsobilo, že by byla příliš široká).

## [0.2.0] - 2026-11-17

### Added
- Stránka: karty „Procházet“, „Balíčky“, „Vytvořit“ a „Průvodce“ v osmi jazycích, s červeným bezpečnostním polem, které zůstává viditelné na každé kartě, klávesovými zkratkami a podporou čteček obrazovky.
- Prohlížeč: vyhledávání v libovolném jazyce (velká písmena a diakritika se ignorují), filtry podle skupiny a příznaku toxicity, stránky druhů se jmény, příznakem toxicity a poznámkou, poznámky, zdroj, zaměnitelné druhy (jako odkazy), fotografie a odkazy na zvuk; „Neoznačeno jako toxické“ se nikdy nezobrazuje zeleně a vždy nese varování.
- Balíčky: import (vložením nebo souborem, před přidáním čehokoli zcela zkontrolovaný), stažení, odstranění a nahrazení podle id; počty podle skupin; poctivé stavové odznaky („Kostra“, „Koncept“, „Zkontrolováno“) s vysvětlením, co každý znamená.
- Tvůrce: formulář balíčku, formulář druhu se jmény v několika jazycích, příznakem toxicity a poznámkami, odkazy na zaměnitelné druhy v obou směrech, editor JSON pro fotografie a zvuky, kontrola, stažení a koncept uchovaný v prohlížeči (s varováním, když prohlížeč nemá místo).
- Formát balíčku: `schema.json` (druh), `pack.schema.json` (manifest), sestavené balíčky v `data/dist/` (formát `vietar-pack`, verze 1) a `data/dist/example.json` jako ukázka formátu.
- Pět vestavěných úvodních balíčků se 71 druhy: Rumunsko (19 rostlin a hub, 17 ptáků, 15 savců) a kostry pro Bulharsko a Moldavsko (stejných 10 druhů každá); koncepty napsané s pomocí AI asistenta a zkontrolované jen částečně, bez fotografií a bez odkazů na zvuk.
- `scripts/pack.mjs` (sestavení, `--check`, `--split`), `scripts/validate.py` (stejná pravidla jako stránka, pro každý soubor a každý sestavený balíček), `scripts/optimize.py` (fotografie) a `scripts/check_licences.mjs` (licence a autor fotografií; `--online` se ptá Wikimedia Commons).
- Příručky v angličtině a rumunštině: `docs/pack-format.md`, `docs/school-class-guide.md`, `docs/contributor-guide.md` a `docs/review-guide.md`.
- `src/` a `scripts/build.mjs`: jediný `index.html` se nyní sestavuje ze zdrojů s vloženými balíčky z `data/dist/` a `--check` ho ověřuje.
- Testy: `npm test` a testy v prohlížeči v hubu.
- ISSUES_GOOD_FIRST a CODE_OF_CONDUCT přeloženy do všech osmi jazyků.
- README v angličtině, rumunštině, francouzštině, italštině, španělštině, portugalštině, němčině a maďarštině: sekce o stavu a plánovaném rozsahu (odvozené z `ISSUES_GOOD_FIRST.md`).
- Instalovatelné (PWA): `manifest.webmanifest`, `sw.js` a ikony generované sdílenou sadou (`fff-kit/pwa`); stránka po první návštěvě přes HTTPS funguje offline.

### Changed
- Workflow běží na Ubuntu 26.04 a Node.js 26 a spouští kontrolu balíčků, validátor, testy a kontrolu sestavení.
- Data jsou nyní jeden soubor na druh a jeden manifest na balíček (`data/species/`, `data/packs/`), sestavené do `data/dist/`; `data/species/example.json` je nahrazen souborem `data/dist/example.json` a `scripts/validate.py`, kroky v README a šablony se podle toho změnily.
- Seznam „úloh vhodných pro začátek“ nyní obsahuje, co ještě zbývá udělat (více druhů, odborná revize, fotografie, zvuky, překlady); specifikace formátu, pole zaměnitelných druhů, optimalizátor fotografií, kontrola licencí a příručka pro školní třídu, které dříve uváděl, existují.

## [0.1.0] - 2026-11-13

### Added
- Úvodní kostra: struktura, datové schéma nebo první příklady, příručky pro přispěvatele v osmi jazycích.
