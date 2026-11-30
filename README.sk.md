# VietAR Packs

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzia: 0.2.1 · Posledná aktualizácia: 22. novembra 2026

🌐 https://vietar-packs.chiuta.ro

> Regionálne balíky druhov pre VietAR: názvy, fotografie a zvuky miestnych voľne žijúcich živočíchov a rastlín.

Bez obchodovania: bez sledovania, bez reklám, bez účtov, funguje offline.

## Stav

Alfa, použiteľná: jediný súbor `index.html` umožňuje prehliadať, importovať, kontrolovať a vytvárať regionálne balíky druhov: názvy vo viacerých jazykoch, príznak toxicity, nebezpečné podobné druhy, licencované fotografie a odkazy na zvuky z xeno-canto. Obsahuje päť vstavaných štartovacích balíkov so 71 druhmi dokopy (Rumunsko: 19 rastlín a húb, 17 vtákov a 15 cicavcov; Bulharsko a Moldavsko: po 10 tých istých rozšírených druhov, ako kostry). Každý vstavaný balík je návrh alebo kostra: názvy a poznámky vznikli s pomocou AI asistenta a boli skontrolované len čiastočne, žiaden biológ, mykológ ani rodený hovorca ich nerecenzoval a zatiaľ neobsahujú žiadne fotografie ani odkazy na zvuky. Stránka nič neurčuje a nie je terénnou príručkou: označenie „Neoznačené ako toxické“ nikdy neznamená, že je bezpečné jesť to alebo sa toho dotýkať. Aplikácia VietAR tieto balíky zatiaľ nevie importovať.

## Čo robí

- „Prehliadať“: vyberte balík, vyhľadávajte podľa názvu v ľubovoľnom jazyku alebo podľa latinského názvu (veľké písmená a diakritika nehrajú rolu), filtrujte podľa skupiny a podľa príznaku toxicity a otvorte druh: jeho názvy (v jazyku stránky, s angličtinou ako záložným jazykom), príznak toxicity a poznámku o toxicite, poznámky, zdroj, druhy, s ktorými sa často zamieňa (každý je odkaz), fotografie a odkazy na zvuky. Červené bezpečnostné okno zostáva viditeľné na každej karte a hovorí, čím stránka nie je.
- „Balíky“: vstavané balíky a tie, ktoré importujete (vložte JSON alebo vyberte súbor; najviac 12 naraz), každý s regiónom, verziou, licenciou, autormi, čestným označením stavu („Kostra“, „Návrh“, „Recenzované“) a počtami podľa skupín; stiahnite ľubovoľný balík alebo odstráňte tie, ktoré ste importovali. Balík sa pred pridaním skontroluje celý: ak je niečo zle, nič sa neimportuje a uvidíte, čo treba opraviť.
- „Vytvoriť“: vytvorte balík pre školskú triedu, prírodovedný krúžok alebo región: vyplňte balík, pridávajte druhy po jednom (až 400), prepájajte podobné druhy v oboch smeroch, skontrolujte balík rovnakými pravidlami ako v repozitári a stiahnite súbor. Návrh sa počas práce uchováva v tomto prehliadači. Balík vytvorený tu nie je nikdy označený ako recenzovaný; fotografie a zvuky sa pridávajú cez JSON druhu.
- „Sprievodca“: ako stránku používať a príklad druhu s fotografiou a zvukom.
- Formát: jeden súbor JSON na druh v `data/species/`, jeden manifest na balík v `data/packs/`, zostavené do úplných balíkov (formát `vietar-pack`) v `data/dist/`; opísané súbormi `schema.json` a `pack.schema.json` a vysvetlené v `docs/pack-format.md`.
- Nástroje pre prispievateľov: `scripts/pack.mjs` (zostavuje balíky a rozdeľuje stiahnutý na súbory), `scripts/validate.py`, `scripts/optimize.py` (fotografia do WebP s najviac 640 px, bez metadát), `scripts/check_licences.mjs` (licencie fotografií, online s `--online`). Rozhranie je v ôsmich jazykoch a funguje s klávesnicou aj čítačkou obrazovky.
- Inštalovateľná ako aplikácia a po prvej návšteve dostupná offline, ak sa poskytuje cez HTTPS (service worker uchováva stránku; nič iné sa neukladá ani neodosiela). Otvorená zo stiahnutého súboru funguje rovnako, bez inštalácie.

## Ako to funguje

- Súbor druhu a manifest (zoznam identifikátorov druhov a ich počet) sa stanú úplným balíkom: `node scripts/pack.mjs` ho zapíše do `data/dist/<id>.json`. Stránka vkladá `data/dist/`, takže to, čo prehliadate, je presne to, čo sťahujete.
- `schema.json` a `pack.schema.json` opisujú súbory; `scripts/validate.py` ich uplatňuje spolu s pravidlami, ktoré schéma nevie vyjadriť: názov súboru, identifikátor a latinský názov sa zhodujú, skupina zodpovedá ríši, rastliny a huby uvádzajú, či sú toxické, toxický druh má poznámku o toxicite, podobné druhy na seba odkazujú, fotografie ostávajú do 3 MB, recenzovaný balík uvádza recenzenta a dátum. `src/engine.mjs` uplatňuje tie isté pravidlá na stránke; testy ich porovnávajú.
- Bezpečné už konštrukciou: text z balíka sa vždy zobrazuje ako text, nikdy ako HTML; odkazy otvárajú iba adresy `https://`; stránka nevykonáva žiadne sieťové požiadavky (fotografie sú vložené, zvuky sú odkazy, ktoré otvárajú xeno-canto.org v novej karte); importovaný balík a uložený stav sa pri načítaní stránky skontrolujú znova, takže poškodený alebo nepriateľský balík sa odmietne, nie je mu dôverované.
- `src/ui.js`, `src/i18n.mjs` a `src/app.css` tvoria rozhranie; `scripts/build.mjs` zostavuje jediný `index.html` zo `src/` a vkladá balíky z `data/dist/`; `node scripts/build.mjs --check` zlyhá, keď je stránka zastaraná.
- Testy: `npm test` (engine, zhoda validátora, skripty, kontrola licencií, optimalizátor fotografií, dokumentácia) a testy v prehliadači v hube (osem jazykov, prístupnosť, nepriateľské importy, limity, plné úložisko). Vývoj vyžaduje Node.js 24 alebo novší a Python 3 s `jsonschema` (Pillow iba pre optimalizátor fotografií); samotná stránka vyžaduje prehliadač, ktorý pozná ES2017.
- `manifest.webmanifest`, `sw.js` a ikony vytvára `node scripts/build.mjs` prostredníctvom spoločnej súpravy (`pwa` v `src/app.json`); `--check` ich tiež overuje a `npm test` kontroluje, či manifest, verzia service workera a CSP zodpovedajú stránke.

## Úprimné obmedzenia

- Vstavané balíky sú návrhy: názvy a poznámky vznikli s pomocou AI asistenta zo všeobecných znalostí a len čiastočne sa overili podľa verejných stránok. Žiaden biológ, mykológ ani rodený hovorca ich nerecenzoval. Bulharský a moldavský balík sú kostry po 10 druhov.
- „Neoznačené ako toxické“ znamená iba to, že v tomto balíku druh nikto neoznačil ako toxický. Nikdy to nie je vyhlásenie, že rastlina alebo huba je jedlá či bezpečná, a balíky neučia rozlišovať podobné druhy. Nikdy nejedzte voľne rastúcu rastlinu ani hubu na základe tejto stránky.
- Vstavané balíky neobsahujú žiadne fotografie ani odkazy na zvuky, pretože licencie a čísla nahrávok sa nedali overiť offline. Formát podporuje oboje, s autorom, licenciou a zdrojom.
- Balíky importované sem sa ukladajú iba v tomto prehliadači; vymazanie údajov stránky ich odstráni. Stiahnite si tie, na ktorých vám záleží.
- Aplikácia VietAR tieto balíky zatiaľ nevie importovať. Zatiaľ sa balíky čítajú a kontrolujú na tejto stránke a skriptami v repozitári.
- Preklady rozhrania napísal stroj a rodení hovorcovia ich nerecenzovali. Názvy druhov a poznámky sa zobrazujú v jazyku balíka, s angličtinou ako záložným jazykom.

## Prispejte za 5 minút

1. Vytvorte fork tohto repozitára.
2. Vytvorte alebo rozšírte balík: na stránke použite kartu „Vytvoriť“ a stiahnite súbor, alebo napíšte súbory `data/species/<latin-name>.json` ručne (pozri `docs/pack-format.md`).
3. Stiahnutý balík zmeňte na súbory príkazom `node scripts/pack.mjs --split vietar-pack-<id>.json`, alebo uveďte identifikátory nových druhov v manifeste balíka v `data/packs/`.
4. Spustite `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` a `node scripts/build.mjs`.
5. Otvorte pull request — príspevky s dátami nevyžadujú programovanie. Uveďte zdroj každého názvu, poznámky a príznaku toxicity a nikdy sami neoznačujte balík ako recenzovaný (pozri `docs/review-guide.md`).

## Dobré prvé úlohy

Hotové úlohy nájdete v `ISSUES_GOOD_FIRST.md`.

## Licencia

Kód: MIT. Dáta: každý balík uvádza vlastnú licenciu (CC0-1.0, CC-BY-4.0 alebo CC-BY-SA-4.0); vstavané balíky sú pod CC0-1.0. Fotografie a zvuky si ponechávajú vlastné licencie: každá uvádza svojho autora, licenciu a zdroj. Prispievané dáta: uveďte ich zdroj; vydávajú sa pod licenciou balíka, ku ktorému sa pripájajú.

## Podpora

Ak je tento projekt užitočný, môžete mi [kúpiť kávu](https://buymeacoffee.com/echo.of.the.strings).

## Prispievatelia

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pridajte sa príkazom `@all-contributors please add @you for data` vo svojom pull requeste.
