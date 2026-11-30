# Zoznam zmien

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · **Slovenčina** · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formát: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Added
- `scripts/check_licences.mjs --api URL`: iný koncový bod MediaWiki namiesto Commons; test CLI „bez siete“ teraz používa uzavretý lokálny port, takže už nezávisí od toho, či stroj má alebo nemá prístup na internet.

### Changed
- fff-kit 1.8.1: keď prehliadač blokuje úložisko alebo ho nemá (`localStorage`/`sessionStorage` vyhadzujú chybu alebo chýbajú), stránka sa teraz spustí s dočasným úložiskom v pamäti namiesto zastavenia; dáta sa po zatvorení stránky neuchovajú.
- fff-kit 1.8.1: sprievodca, ktorý zväčšuje malé ovládacie prvky na 44 px, teraz meria aj šírku tela stránky a rodičovského prvku, takže rad tlačidiel už nemôže vybehnúť mimo obrazovky (skupina sa nechá nedotknutá, keď by zväčšenie spôsobilo príliš veľkú šírku).

## [0.2.0] - 2026-11-17

### Added
- Stránka: karty „Browse“, „Packs“, „Create“ a „Guide“ v ôsmich jazykoch, s červeným bezpečnostným rámčekom, ktorý zostáva viditeľný na každej karte, klávesovými skratkami a podporou čítačiek obrazovky.
- Prehliadač: vyhľadávanie v ľubovoľnom jazyku (veľké písmená a akcenty sa ignorujú), filtre podľa skupiny a príznaku jedovatosti, stránky druhov s názvami, príznakom jedovatosti a poznámkou, poznámky, zdroj, podobné druhy (ako odkazy), fotografie a odkazy na zvuky; „Not marked toxic“ sa nikdy nezobrazuje zelenou a vždy nesie varovanie.
- Balíky: import (vložením alebo súborom, úplne skontrolovaný pred pridaním čohokoľvek), sťahovanie, odstránenie a nahradenie podľa id; počty podľa skupiny; úprimné odznaky stavu („Skeleton“, „Draft“, „Reviewed“) s vysvetlením, čo každý znamená.
- Tvorca: formulár balíka, formulár druhu s názvami vo viacerých jazykoch, príznakom jedovatosti a poznámkami, odkazy na podobné druhy v oboch smeroch, editor JSON pre fotografie a zvuky, kontrola, stiahnutie a koncept uchovávaný v prehliadači (s varovaním, keď prehliadač nemá miesto).
- Formát balíka: `schema.json` (druh), `pack.schema.json` (manifest), zostavené balíky v `data/dist/` (formát `vietar-pack`, verzia 1) a `data/dist/example.json` ako ukážka formátu.
- Päť vstavaných úvodných balíkov so 71 druhmi: Rumunsko (19 rastlín a húb, 17 vtákov, 15 cicavcov) a kostry pre Bulharsko a Moldavsko (po rovnakých 10 druhoch); koncepty napísané s pomocou AI asistenta a skontrolované iba čiastočne, bez fotografií a bez odkazov na zvuky.
- `scripts/pack.mjs` (zostavenie, `--check`, `--split`), `scripts/validate.py` (rovnaké pravidlá ako stránka, pre každý súbor a každý zostavený balík), `scripts/optimize.py` (fotografie) a `scripts/check_licences.mjs` (licencia a autor fotografií; `--online` sa pýta Wikimedia Commons).
- Príručky v angličtine a rumunčine: `docs/pack-format.md`, `docs/school-class-guide.md`, `docs/contributor-guide.md` a `docs/review-guide.md`.
- `src/` a `scripts/build.mjs`: jediný `index.html` sa teraz zostavuje zo zdrojov s vloženými balíkmi z `data/dist/` a `--check` ho overuje.
- Testy: `npm test` a testy v prehliadači v hube.
- ISSUES_GOOD_FIRST a CODE_OF_CONDUCT preložené do všetkých ôsmich jazykov.
- README v angličtine, rumunčine, francúzštine, taliančine, španielčine, portugalčine, nemčine a maďarčine: sekcie o stave a plánovanom rozsahu (odvodené z `ISSUES_GOOD_FIRST.md`).
- Inštalovateľné (PWA): `manifest.webmanifest`, `sw.js` a ikony generované zdieľanou súpravou (`fff-kit/pwa`); stránka po prvej návšteve cez HTTPS funguje offline.

### Changed
- Workflow beží na Ubuntu 26.04 a Node.js 26 a spúšťa kontrolu balíkov, validátor, testy a kontrolu zostavenia.
- Dáta sú teraz jeden súbor na druh a jeden manifest na balík (`data/species/`, `data/packs/`), zostavené do `data/dist/`; `data/species/example.json` je nahradený `data/dist/example.json` a `scripts/validate.py`, kroky v README a šablóny sa zodpovedajúco zmenili.
- Zoznam „dobrých prvých úloh“ teraz obsahuje to, čo ešte zostáva (viac druhov, odborná recenzia, fotografie, zvuky, preklady); špecifikácia formátu, pole podobných druhov, optimalizátor fotografií, kontrola licencií a príručka pre školskú triedu, ktoré predtým uvádzal, existujú.

## [0.1.0] - 2026-11-13

### Added
- Úvodná kostra: štruktúra, dátová schéma alebo prvé príklady, príručky pre prispievateľov v ôsmich jazykoch.
