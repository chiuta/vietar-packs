# VietAR Packs

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzija: 0.2.1 · Zadnje ažuriranje: 22. studenoga 2026.

🌐 https://vietar-packs.chiuta.ro

> Regionalni paketi vrsta za VietAR: nazivi, fotografije i zvukovi lokalnih divljih životinja i biljaka.

Bez trgovine: bez praćenja, bez oglasa, bez računa, radi izvan mreže.

## Stanje

Alfa, upotrebljiva: jedna datoteka `index.html` omogućuje pregledavanje, uvoz, provjeru i izradu regionalnih paketa vrsta: nazivi na nekoliko jezika, oznaka otrovnosti, opasne slične vrste, fotografije s licencijama i poveznice na zvukove s xeno-canto. Sadrži pet ugrađenih početnih paketa sa ukupno 71 vrstom (Rumunjska: 19 biljaka i gljiva, 17 ptica i 15 sisavaca; Bugarska i Moldavija: po 10 istih široko rasprostranjenih vrsta, kao kosturi). Svaki ugrađeni paket je nacrt ili kostur: nazivi i bilješke napisani su uz pomoć AI asistenta i provjereni samo djelomično, nijedan biolog, mikolog ni izvorni govornik nije ih recenzirao i još ne sadrže fotografije ni poveznice na zvukove. Stranica ništa ne prepoznaje i nije terenski priručnik: oznaka „Nije označeno kao otrovno” nikada ne znači da je sigurno za jelo ili dodirivanje. Aplikacija VietAR još ne može uvoziti ove pakete.

## Što radi

- „Pregled”: odaberite paket, pretražujte po nazivu na bilo kojem jeziku ili po latinskom nazivu (velika slova i dijakritici nisu važni), filtrirajte po skupini i po oznaci otrovnosti i otvorite vrstu: njezine nazive (na jeziku stranice, s engleskim kao zamjenskim), oznaku otrovnosti i napomenu o otrovnosti, bilješke, izvor, vrste s kojima se često miješa (svaka je poveznica), fotografije i poveznice na zvukove. Crveni sigurnosni okvir ostaje vidljiv na svakoj kartici i kaže što stranica nije.
- „Paketi”: ugrađeni paketi i oni koje uvezete (zalijepite JSON ili odaberite datoteku; najviše 12 odjednom), svaki sa svojom regijom, verzijom, licencijom, autorima, poštenom oznakom stanja („Kostur”, „Nacrt”, „Recenzirano”) i brojem po skupinama; preuzmite bilo koji paket ili uklonite one koje ste uvezli. Paket se prije dodavanja provjerava u cijelosti: ako nešto nije u redu, ništa se ne uvozi i vidite što treba ispraviti.
- „Izradi”: izradite paket za školski razred, prirodoslovni klub ili regiju: ispunite paket, dodajte vrste jednu po jednu (do 400), povežite slične vrste u oba smjera, provjerite paket istim pravilima kao u repozitoriju i preuzmite datoteku. Nacrt se čuva u ovom pregledniku dok radite. Paket izrađen ovdje nikada nije označen kao recenziran; fotografije i zvukovi dodaju se putem JSON-a vrste.
- „Vodič”: kako se koristi stranica i primjer vrste s fotografijom i zvukom.
- Format: jedna JSON datoteka po vrsti u `data/species/`, jedan manifest po paketu u `data/packs/`, izgrađeni u potpune pakete (format `vietar-pack`) u `data/dist/`; opisano datotekama `schema.json` i `pack.schema.json` i objašnjeno u `docs/pack-format.md`.
- Alati za suradnike: `scripts/pack.mjs` (gradi pakete i razdvaja preuzeti na datoteke), `scripts/validate.py`, `scripts/optimize.py` (fotografija u WebP od najviše 640 px, bez metapodataka), `scripts/check_licences.mjs` (licencije fotografija, na mreži s `--online`). Sučelje je na osam jezika i radi s tipkovnicom i čitačem zaslona.
- Može se instalirati kao aplikacija i dostupna je izvan mreže nakon prvog posjeta kada se poslužuje preko HTTPS-a (service worker čuva stranicu; ništa drugo se ne pohranjuje niti šalje). Otvorena iz preuzete datoteke radi jednako, bez instalacije.

## Kako radi

- Datoteka vrste i manifest (popis identifikatora vrsta i njihov broj) postaju potpun paket: `node scripts/pack.mjs` upisuje ga u `data/dist/<id>.json`. Stranica ugrađuje `data/dist/`, pa je ono što pregledavate upravo ono što preuzimate.
- `schema.json` i `pack.schema.json` opisuju datoteke; `scripts/validate.py` ih primjenjuje zajedno s pravilima koja shema ne može izraziti: naziv datoteke, identifikator i latinski naziv podudaraju se, skupina odgovara carstvu, biljke i gljive navode jesu li otrovne, otrovna vrsta ima napomenu o otrovnosti, slične vrste upućuju jedna na drugu, fotografije ostaju do 3 MB, recenzirani paket navodi recenzenta i datum. `src/engine.mjs` primjenjuje ista pravila na stranici; testovi ih uspoređuju.
- Sigurno po konstrukciji: tekst iz paketa uvijek se prikazuje kao tekst, nikada kao HTML; poveznice otvaraju samo adrese `https://`; stranica ne šalje nikakve mrežne zahtjeve (fotografije su ugrađene, zvukovi su poveznice koje otvaraju xeno-canto.org u novoj kartici); uvezeni paket i spremljeno stanje ponovno se provjeravaju pri učitavanju stranice, pa se oštećen ili zlonamjeran odbija, a ne prihvaća na povjerenje.
- `src/ui.js`, `src/i18n.mjs` i `src/app.css` su sučelje; `scripts/build.mjs` gradi jedinstveni `index.html` iz `src/` i ugrađuje pakete iz `data/dist/`; `node scripts/build.mjs --check` pada kada je stranica zastarjela.
- Testovi: `npm test` (mehanizam, podudarnost validatora, skripte, provjera licencija, optimizator fotografija, dokumentacija) i testovi u pregledniku u čvorištu (osam jezika, pristupačnost, zlonamjerni uvozi, ograničenja, puna pohrana). Za razvoj su potrebni Node.js 24 ili noviji i Python 3 s `jsonschema` (Pillow samo za optimizator fotografija); sama stranica treba preglednik koji poznaje ES2017.
- `manifest.webmanifest`, `sw.js` i ikone proizvodi `node scripts/build.mjs` putem zajedničkog kompleta (`pwa` u `src/app.json`); `--check` i njih provjerava, a `npm test` provjerava podudaraju li se manifest, verzija service workera i CSP sa stranicom.

## Iskrena ograničenja

- Ugrađeni paketi su nacrti: nazivi i bilješke napisani su uz pomoć AI asistenta iz općeg znanja i samo djelomično provjereni prema javnim stranicama. Nijedan biolog, mikolog ni izvorni govornik nije ih recenzirao. Bugarski i moldavski paket su kosturi od po 10 vrsta.
- „Nije označeno kao otrovno” znači samo da nitko nije označio vrstu kao otrovnu u ovom paketu. To nikada nije tvrdnja da je biljka ili gljiva jestiva ili sigurna, a paketi ne uče kako razlikovati slične vrste. Nikada ne jedite divlju biljku ili gljivu na temelju ove stranice.
- Ugrađeni paketi ne sadrže fotografije ni poveznice na zvukove, jer se licencije i brojevi snimaka nisu mogli provjeriti izvan mreže. Format podržava oboje, s autorom, licencijom i izvorom.
- Paketi uvezeni ovdje pohranjuju se samo u ovom pregledniku; brisanje podataka web-mjesta uklanja ih. Preuzmite one do kojih vam je stalo.
- Aplikacija VietAR još ne može uvoziti ove pakete. Za sada se paketi čitaju i provjeravaju na ovoj stranici i skriptama u repozitoriju.
- Prijevode sučelja napisao je stroj i izvorni govornici nisu ih recenzirali. Nazivi vrsta i bilješke pojavljuju se na jeziku paketa, s engleskim kao zamjenskim.

## Doprinesite za 5 minuta

1. Napravite fork ovog repozitorija.
2. Izradite ili proširite paket: na stranici upotrijebite karticu „Izradi” i preuzmite datoteku, ili ručno napišite datoteke `data/species/<latin-name>.json` (vidi `docs/pack-format.md`).
3. Preuzeti paket pretvorite u datoteke naredbom `node scripts/pack.mjs --split vietar-pack-<id>.json`, ili navedite identifikatore novih vrsta u manifestu paketa u `data/packs/`.
4. Pokrenite `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` i `node scripts/build.mjs`.
5. Otvorite pull request — doprinosi podacima ne zahtijevaju programiranje. Navedite izvor za svaki naziv, bilješku i oznaku otrovnosti i nikada sami ne označavajte paket kao recenziran (vidi `docs/review-guide.md`).

## Dobri prvi zadaci

Pogledajte `ISSUES_GOOD_FIRST.md` za gotove zadatke.

## Licencija

Kod: MIT. Podaci: svaki paket navodi vlastitu licenciju (CC0-1.0, CC-BY-4.0 ili CC-BY-SA-4.0); ugrađeni paketi su pod CC0-1.0. Fotografije i zvukovi zadržavaju vlastite licencije: svaka navodi svog autora, licenciju i izvor. Doprinoseni podaci: navedite njihov izvor; objavljuju se pod licencijom paketa kojem se pridružuju.

## Podrška

Ako je ovaj projekt koristan, možete mi [kupiti kavu](https://buymeacoffee.com/echo.of.the.strings).

## Suradnici

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Dodajte se naredbom `@all-contributors please add @you for data` u svom pull requestu.
