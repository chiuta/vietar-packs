# Jak přispívat — VietAR Packs

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · **Čeština** · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verze: 0.2.1 · Naposledy aktualizováno: 2026-11-20

1. Forkněte tento repozitář.
2. Vytvořte nebo rozšiřte balíček: na stránce použijte kartu „Vytvořit“ a stáhněte soubor, nebo ručně napište soubory `data/species/<latin-name>.json` (viz `docs/pack-format.md`).
3. Stažený balíček převeďte na soubory pomocí `node scripts/pack.mjs --split vietar-pack-<id>.json`, nebo uveďte id nových druhů v manifestu balíčku v `data/packs/`.
4. Spusťte `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` a `node scripts/build.mjs`.
5. Otevřete pull request — datové příspěvky nevyžadují programování. U každého jména, poznámky a příznaku toxicity uveďte zdroj a nikdy sami neoznačujte balíček jako zkontrolovaný (viz `docs/review-guide.md`).

## Pravidla

- Jeden druh = jeden soubor v `data/species/`, pojmenovaný podle svého id (latinský název malými písmeny s pomlčkami).
- Vždy uveďte zdroj.
- Přispívejte jen materiálem, který smíte legálně sdílet (žádný zkopírovaný text chráněný autorským právem).
- Buďte laskaví: viz Kodex chování.

## Přidávání druhů a balíčků

1. Začněte ze zdroje, který smíte použít: vlastní znalosti a pozorování, nebo veřejné stránky, jejichž licence dovoluje opětovné použití (zapište si adresu a datum). Nekopírujte text z atlasů, aplikací ani webů, pokud to licence nedovoluje: napište poznámku vlastními slovy a uveďte to ve `source`.
2. Jméno pište jen v jazyce, který znáte nebo který můžete ověřit u rodilého mluvčího či ve spolehlivém slovníku. Angličtina je povinná; stránka ukazuje nejdřív jazyk čtenáře a angličtinu jako záložní.
3. U rostlin a hub je `toxic` povinné. Uveďte `true`, když je známo, že jakákoli část druhu je jedovatá, a napište poznámku o toxicitě, která říká, v čem je nebezpečí. `false` znamená jen to, že zde nikdo druh neoznačil jako toxický: nikdy neznamená jedlý. Máte-li pochybnosti, zeptejte se místního odborníka, než napíšete `false`.
4. Nebezpečnou dvojici zaměnitelných druhů uveďte u obou druhů, s varovnou poznámkou, například „Listy lze zaměnit; záměna způsobila vážné otravy“. Napište, že se zaměňují, nikdy ne jak je rozlišit: špatná rada může zabít.
5. Fotografie: vlastní, ve veřejné doméně nebo s licencí uvedenou v `docs/pack-format.md`, každá s autorem, licencí a odkazem na zdroj; zmenšete je pomocí `python3 scripts/optimize.py` (WebP, nejvýše 640 px, bez údajů o poloze) a fotografie z Wikimedia Commons zkontrolujte pomocí `node scripts/check_licences.mjs --online`. Zvuky: jen odkazy na xeno-canto.org, které jste si poslechli, s nahrávajícím a licencí.
6. Nový balíček je `draft` (nebo `skeleton`, když jen ukazuje formát). `reviewed` smí nastavit jen recenzent, který zkontroloval každý druh, s uvedením svého jména a data: viz `docs/review-guide.md`.
7. Více: `docs/contributor-guide.md` (příkazy, soubory, kontroly), `docs/school-class-guide.md` (třída nebo kroužek vytvoří balíček) a `docs/pack-format.md` (každé pole a limit).
