# Doprinos — VietAR Packs

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · **Hrvatski** · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verzija: 0.2.1 · Zadnje ažuriranje: 2026-11-20

1. Forkajte ovaj repozitorij.
2. Izradite ili proširite paket: na stranici upotrijebite karticu „Create” i preuzmite datoteku ili ručno pišite datoteke `data/species/<latin-name>.json` (vidi `docs/pack-format.md`).
3. Pretvorite preuzeti paket u datoteke pomoću `node scripts/pack.mjs --split vietar-pack-<id>.json` ili navedite id-ove novih vrsta u manifestu paketa u `data/packs/`.
4. Pokrenite `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` i `node scripts/build.mjs`.
5. Otvorite pull request — doprinosi podacima ne zahtijevaju programiranje. Navedite izvor za svaki naziv, bilješku i oznaku otrovnosti i nikada sami ne označavajte paket kao pregledan (vidi `docs/review-guide.md`).

## Pravila

- Jedna vrsta = jedna datoteka u `data/species/`, nazvana prema svojem id-u (latinski naziv malim slovima s crticama).
- Uvijek navedite izvor.
- Doprinosite samo građom koju smijete zakonito dijeliti (bez kopiranog teksta zaštićenog autorskim pravom).
- Budite ljubazni: vidi Kodeks ponašanja.

## Dodavanje vrsta i paketa

1. Krenite od izvora koji smijete koristiti: vlastitog znanja i opažanja ili javnih stranica čija licenca dopušta ponovnu uporabu (zapišite adresu i datum). Ne kopirajte tekst iz terenskih vodiča, aplikacija ili web-stranica osim ako licenca to dopušta: bilješku napišite vlastitim riječima i recite to u `source`.
2. Naziv pišite samo na jeziku koji znate ili možete provjeriti s izvornim govornikom ili pouzdanim rječnikom. Engleski je obavezan; stranica prvo prikazuje jezik čitatelja, a engleski kao zamjenu.
3. Za biljke i gljive `toxic` je obavezan. Recite `true` kada je poznato da je bilo koji dio vrste otrovan i napišite bilješku o toksičnosti koja kaže u čemu je opasnost. `false` znači samo da nitko ovdje nije označio vrstu kao otrovnu: nikada ne znači jestivo. U slučaju sumnje pitajte lokalnog stručnjaka prije nego što napišete `false`.
4. Opasan par sličnih vrsta navedite na objema vrstama, s bilješkom upozorenja poput „The leaves can be mistaken for each other; confusing them has caused serious poisonings”. Recite da se miješaju, nikada kako ih razlikovati: pogrešan savjet može ubiti.
5. Fotografije: vlastite, u javnoj domeni ili s licencom navedenom u `docs/pack-format.md`, svaka s autorom, licencom i poveznicom na izvor; smanjite ih pomoću `python3 scripts/optimize.py` (WebP, najviše 640 px, bez podataka o lokaciji) i provjerite fotografije s Wikimedia Commonsa pomoću `node scripts/check_licences.mjs --online`. Zvukovi: samo poveznice na xeno-canto.org koje ste preslušali, s autorom snimke i licencom.
6. Novi paket je `draft` (ili `skeleton` kada samo prikazuje format). Samo recenzent koji je provjerio svaku vrstu smije postaviti `reviewed`, sa svojim imenom i datumom: vidi `docs/review-guide.md`.
7. Više: `docs/contributor-guide.md` (naredbe, datoteke, provjere), `docs/school-class-guide.md` (razred ili klub izrađuje paket) i `docs/pack-format.md` (svako polje i ograničenje).
