# Prispievanie — VietAR Packs

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · **Slovenčina** · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verzia: 0.2.1 · Naposledy aktualizované: 2026-11-20

1. Forknite tento repozitár.
2. Vytvorte alebo rozšírte balík: na stránke použite kartu „Create“ a stiahnite súbor, alebo napíšte súbory `data/species/<latin-name>.json` ručne (pozri `docs/pack-format.md`).
3. Zmeňte stiahnutý balík na súbory pomocou `node scripts/pack.mjs --split vietar-pack-<id>.json`, alebo uveďte id nových druhov v manifeste balíka v `data/packs/`.
4. Spustite `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` a `node scripts/build.mjs`.
5. Otvorte pull request — dátové príspevky nevyžadujú programovanie. Uveďte zdroj pre každý názov, poznámku a príznak jedovatosti a nikdy sami neoznačujte balík ako skontrolovaný (pozri `docs/review-guide.md`).

## Pravidlá

- Jeden druh = jeden súbor v `data/species/`, pomenovaný podľa svojho id (latinský názov malými písmenami so spojovníkmi).
- Vždy uveďte zdroj.
- Prispievajte iba materiálom, ktorý môžete legálne zdieľať (žiadny skopírovaný text chránený autorským právom).
- Buďte láskaví: pozri Kódex správania.

## Pridávanie druhov a balíkov

1. Začnite zo zdroja, ktorý smiete použiť: vlastné znalosti a pozorovania, alebo verejné stránky, ktorých licencia umožňuje opätovné použitie (zapíšte si adresu a dátum). Nekopírujte text z atlasov, aplikácií ani webových stránok, pokiaľ to licencia nepovoľuje: napíšte poznámku vlastnými slovami a uveďte to v `source`.
2. Názov píšte iba v jazyku, ktorý poznáte alebo ho môžete skontrolovať s rodeným hovoriacim či spoľahlivým slovníkom. Angličtina je povinná; stránka zobrazí najprv jazyk čitateľa a angličtinu ako záložnú možnosť.
3. Pre rastliny a huby je `toxic` povinné. Uveďte `true`, keď je známe, že akákoľvek časť druhu je jedovatá, a napíšte poznámku o toxicite, ktorá povie, aké je nebezpečenstvo. `false` znamená iba to, že tu nikto druh neoznačil za jedovatý: nikdy to neznamená jedlý. Keď máte pochybnosti, opýtajte sa miestneho odborníka skôr, než napíšete `false`.
4. Nebezpečnú dvojicu podobných druhov uveďte pri oboch druhoch s varovnou poznámkou, napríklad „The leaves can be mistaken for each other; confusing them has caused serious poisonings“. Povedzte, že sa zamieňajú, nikdy nie ako ich rozlíšiť: zlá rada môže zabiť.
5. Fotografie: vlastné, vo verejnej doméne alebo s licenciou uvedenou v `docs/pack-format.md`, každá s autorom, licenciou a odkazom na zdroj; zmenšite ich pomocou `python3 scripts/optimize.py` (WebP, najviac 640 px, bez údajov o polohe) a fotografie z Wikimedia Commons skontrolujte pomocou `node scripts/check_licences.mjs --online`. Zvuky: iba odkazy na xeno-canto.org, ktoré ste si vypočuli, s nahrávateľom a licenciou.
6. Nový balík je `draft` (alebo `skeleton`, keď iba ukazuje formát). Iba recenzent, ktorý skontroloval každý druh, smie nastaviť `reviewed`, so svojím menom a dátumom: pozri `docs/review-guide.md`.
7. Viac: `docs/contributor-guide.md` (príkazy, súbory, kontroly), `docs/school-class-guide.md` (trieda alebo krúžok vytvorí balík) a `docs/pack-format.md` (každé pole a limit).
