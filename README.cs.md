# VietAR Packs

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verze: 0.2.1 · Poslední aktualizace: 22. listopadu 2026

🌐 https://vietar-packs.chiuta.ro

> Regionální balíčky druhů pro VietAR: jména, fotografie a zvuky místních volně žijících živočichů a rostlin.

Bez obchodu: bez sledování, bez reklam, bez účtů, funguje offline.

## Stav

Alfa, použitelná: jediný soubor `index.html` umožňuje procházet, importovat, kontrolovat a vytvářet regionální balíčky druhů: jména v několika jazycích, příznak toxicity, nebezpečné podobné druhy, licencované fotografie a odkazy na zvuky z xeno-canto. Obsahuje pět vestavěných startovních balíčků se 71 druhy dohromady (Rumunsko: 19 rostlin a hub, 17 ptáků a 15 savců; Bulharsko a Moldavsko: po 10 týchž rozšířených druzích, jako kostry). Každý vestavěný balíček je koncept nebo kostra: jména a poznámky vznikly s pomocí AI asistenta a byly zkontrolovány jen částečně, žádný biolog, mykolog ani rodilý mluvčí je nerecenzoval a zatím neobsahují žádné fotografie ani odkazy na zvuky. Stránka nic neurčuje a není terénní příručkou: označení „Neoznačeno jako toxické“ nikdy neznamená, že je bezpečné to jíst nebo se toho dotýkat. Aplikace VietAR tyto balíčky zatím neumí importovat.

## Co umí

- „Procházet“: vyberte balíček, vyhledávejte podle jména v libovolném jazyce nebo podle latinského jména (velká písmena a diakritika nehrají roli), filtrujte podle skupiny a podle příznaku toxicity a otevřete druh: jeho jména (v jazyce stránky, s angličtinou jako záložním jazykem), příznak toxicity a poznámku o toxicitě, poznámky, zdroj, druhy, se kterými se často zaměňuje (každý je odkaz), fotografie a odkazy na zvuky. Červený bezpečnostní rámeček zůstává viditelný na každé kartě a říká, čím stránka není.
- „Balíčky“: vestavěné balíčky a ty, které importujete (vložte JSON nebo vyberte soubor; nejvýše 12 najednou), každý s regionem, verzí, licencí, autory, poctivým štítkem stavu („Kostra“, „Koncept“, „Recenzováno“) a počty podle skupin; stáhněte libovolný balíček nebo odstraňte ty, které jste importovali. Balíček se před přidáním zkontroluje celý: pokud je cokoli špatně, nic se neimportuje a uvidíte, co je třeba opravit.
- „Vytvořit“: vytvořte balíček pro školní třídu, přírodovědný kroužek nebo region: vyplňte balíček, přidávejte druhy po jednom (až 400), propojujte podobné druhy v obou směrech, zkontrolujte balíček stejnými pravidly jako v repozitáři a stáhněte soubor. Koncept se během práce uchovává v tomto prohlížeči. Balíček vytvořený zde není nikdy označen jako recenzovaný; fotografie a zvuky se přidávají přes JSON druhu.
- „Průvodce“: jak stránku používat a příklad druhu s fotografií a zvukem.
- Formát: jeden soubor JSON na druh v `data/species/`, jeden manifest na balíček v `data/packs/`, sestavené do úplných balíčků (formát `vietar-pack`) v `data/dist/`; popsáno soubory `schema.json` a `pack.schema.json` a vysvětleno v `docs/pack-format.md`.
- Nástroje pro přispěvatele: `scripts/pack.mjs` (sestavuje balíčky a rozděluje stažený na soubory), `scripts/validate.py`, `scripts/optimize.py` (fotografie do WebP o nejvýše 640 px, bez metadat), `scripts/check_licences.mjs` (licence fotografií, online s `--online`). Rozhraní je v osmi jazycích a funguje s klávesnicí i čtečkou obrazovky.
- Instalovatelná jako aplikace a po první návštěvě dostupná offline, pokud je poskytována přes HTTPS (service worker uchovává stránku; nic jiného se neukládá ani neodesílá). Otevřená ze staženého souboru funguje stejně, bez instalace.

## Jak to funguje

- Soubor druhu a manifest (seznam identifikátorů druhů a jejich počet) se stanou úplným balíčkem: `node scripts/pack.mjs` jej zapíše do `data/dist/<id>.json`. Stránka vkládá `data/dist/`, takže to, co procházíte, je přesně to, co stahujete.
- `schema.json` a `pack.schema.json` popisují soubory; `scripts/validate.py` je uplatňuje spolu s pravidly, která schéma nevyjádří: název souboru, identifikátor a latinské jméno se shodují, skupina odpovídá říši, rostliny a houby uvádějí, zda jsou toxické, toxický druh má poznámku o toxicitě, podobné druhy na sebe odkazují, fotografie zůstávají do 3 MB, recenzovaný balíček uvádí recenzenta a datum. `src/engine.mjs` uplatňuje tatáž pravidla na stránce; testy je porovnávají.
- Bezpečné už konstrukcí: text z balíčku se vždy zobrazuje jako text, nikdy jako HTML; odkazy otevírají jen adresy `https://`; stránka neprovádí žádné síťové požadavky (fotografie jsou vložené, zvuky jsou odkazy, které otevírají xeno-canto.org v nové kartě); importovaný balíček a uložený stav se při načtení stránky znovu zkontrolují, takže poškozený nebo nepřátelský balíček je odmítnut, a ne mu důvěřováno.
- `src/ui.js`, `src/i18n.mjs` a `src/app.css` tvoří rozhraní; `scripts/build.mjs` sestavuje jediný `index.html` ze `src/` a vkládá balíčky z `data/dist/`; `node scripts/build.mjs --check` selže, když je stránka zastaralá.
- Testy: `npm test` (engine, shoda validátoru, skripty, kontrola licencí, optimalizátor fotografií, dokumentace) a testy v prohlížeči v hubu (osm jazyků, přístupnost, nepřátelské importy, limity, plné úložiště). Vývoj vyžaduje Node.js 24 nebo novější a Python 3 s `jsonschema` (Pillow jen pro optimalizátor fotografií); samotná stránka vyžaduje prohlížeč, který zná ES2017.
- `manifest.webmanifest`, `sw.js` a ikony vytváří `node scripts/build.mjs` prostřednictvím společné sady (`pwa` v `src/app.json`); `--check` je také ověřuje a `npm test` kontroluje, zda manifest, verze service workeru a CSP odpovídají stránce.

## Upřímná omezení

- Vestavěné balíčky jsou koncepty: jména a poznámky vznikly s pomocí AI asistenta z obecných znalostí a jen částečně se ověřily podle veřejných stránek. Žádný biolog, mykolog ani rodilý mluvčí je nerecenzoval. Bulharský a moldavský balíček jsou kostry po 10 druzích.
- „Neoznačeno jako toxické“ znamená pouze to, že v tomto balíčku druh nikdo neoznačil jako toxický. Nikdy to není tvrzení, že rostlina nebo houba je jedlá či bezpečná, a balíčky neučí rozlišovat podobné druhy. Nikdy nejezte divokou rostlinu ani houbu na základě této stránky.
- Vestavěné balíčky neobsahují žádné fotografie ani odkazy na zvuky, protože licence a čísla nahrávek nešlo ověřit offline. Formát podporuje obojí, s autorem, licencí a zdrojem.
- Balíčky importované sem se ukládají jen v tomto prohlížeči; vymazání dat webu je odstraní. Stáhněte si ty, na kterých vám záleží.
- Aplikace VietAR tyto balíčky zatím neumí importovat. Prozatím se balíčky čtou a kontrolují na této stránce a skripty v repozitáři.
- Překlady rozhraní napsal stroj a rodilí mluvčí je nerecenzovali. Jména druhů a poznámky se zobrazují v jazyce balíčku, s angličtinou jako záložním jazykem.

## Přispějte za 5 minut

1. Vytvořte fork tohoto repozitáře.
2. Vytvořte nebo rozšiřte balíček: na stránce použijte kartu „Vytvořit“ a stáhněte soubor, nebo napište soubory `data/species/<latin-name>.json` ručně (viz `docs/pack-format.md`).
3. Stažený balíček změňte na soubory příkazem `node scripts/pack.mjs --split vietar-pack-<id>.json`, nebo uveďte identifikátory nových druhů v manifestu balíčku v `data/packs/`.
4. Spusťte `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` a `node scripts/build.mjs`.
5. Otevřete pull request — příspěvky s daty nevyžadují programování. Uveďte zdroj každého jména, poznámky a příznaku toxicity a nikdy sami neoznačujte balíček jako recenzovaný (viz `docs/review-guide.md`).

## Dobré první úkoly

Hotové úkoly najdete v `ISSUES_GOOD_FIRST.md`.

## Licence

Kód: MIT. Data: každý balíček uvádí vlastní licenci (CC0-1.0, CC-BY-4.0 nebo CC-BY-SA-4.0); vestavěné balíčky jsou pod CC0-1.0. Fotografie a zvuky si ponechávají vlastní licence: každá uvádí svého autora, licenci a zdroj. Přispívaná data: uveďte jejich zdroj; vydávají se pod licencí balíčku, ke kterému se připojují.

## Podpora

Pokud je tento projekt užitečný, můžete mi [koupit kávu](https://buymeacoffee.com/echo.of.the.strings).

## Přispěvatelé

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Přidejte se příkazem `@all-contributors please add @you for data` ve svém pull requestu.
