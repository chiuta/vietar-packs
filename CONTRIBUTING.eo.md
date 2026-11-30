# Kontribui — VietAR Packs

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · **Esperanto** · [Latina](CONTRIBUTING.la.md)

Versio: 0.2.1 · Laste ĝisdatigita: 2026-11-20

1. Forku ĉi tiun deponejon.
2. Kreu aŭ etendu pakon: sur la paĝo uzu la langeton “Create” kaj elŝutu la dosieron, aŭ skribu dosierojn `data/species/<latin-name>.json` permane (vidu `docs/pack-format.md`).
3. Konvertu elŝutitan pakon en dosierojn per `node scripts/pack.mjs --split vietar-pack-<id>.json`, aŭ listigu la novajn identigilojn de specioj en la manifesto de la pako en `data/packs/`.
4. Ruligu `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` kaj `node scripts/build.mjs`.
5. Malfermu tirpeton (pull request) — datumaj kontribuoj ne bezonas programadon. Donu fonton por ĉiu nomo, noto kaj toksa flago, kaj neniam markku pakon kiel reviziitan mem (vidu `docs/review-guide.md`).

## Reguloj

- Unu specio = unu dosiero en `data/species/`, nomita laŭ ĝia identigilo (la latina nomo en minuskloj kun streketoj).
- Ĉiam citu fonton.
- Kontribuu nur materialon, kiun vi laŭleĝe rajtas kunhavigi (neniu kopiita kopirajtigita teksto).
- Estu afabla: vidu la Konduto-Kodon.

## Aldono de specioj kaj pakoj

1. Komencu el fonto, kiun vi rajtas uzi: via propra scio kaj observoj, aŭ publikaj paĝoj, kies licenco permesas reuzon (notu la adreson kaj la daton). Ne kopiu tekston el naturgvidiloj, aplikaĵoj aŭ retejoj, krom se la licenco permesas: skribu la noton per viaj propraj vortoj kaj diru tion en `source`.
2. Skribu nomon nur en lingvo, kiun vi konas aŭ povas kontroli kun denaska parolanto aŭ fidinda vortaro. La angla estas postulata; la paĝo montras unue la lingvon de la leganto kaj la anglan kiel rezervon.
3. Por plantoj kaj fungoj `toxic` estas postulata. Diru `true`, kiam ajna parto de la specio estas konata kiel venena, kaj skribu toksecan noton, kiu diras, kio estas la danĝero. `false` signifas nur, ke neniu markis la specion ĉi tie kiel toksa: ĝi neniam signifas manĝebla. Kiam vi dubas, demandu lokan fakulon antaŭ ol skribi `false`.
4. Listigu danĝeran paron de similaĵoj ĉe ambaŭ specioj, kun avertnoto kiel “La folioj povas esti konfuzataj inter si; konfuzo kaŭzis gravajn venenigojn”. Diru, ke ili estas konfuzataj, neniam kiel distingi ilin: malĝusta konsilo povas mortigi.
5. Fotoj: viaj propraj, publikhavaj aŭ kun licenco listigita en `docs/pack-format.md`, ĉiu kun sia aŭtoro, licenco kaj ligilo al sia fonto; malgrandigu ilin per `python3 scripts/optimize.py` (WebP, maksimume 640 px, sen lokaj datumoj) kaj kontrolu fotojn de Wikimedia Commons per `node scripts/check_licences.mjs --online`. Sonoj: nur ligiloj al xeno-canto.org, kiujn vi aŭskultis, kun la registranto kaj la licenco.
6. Nova pako estas `draft` (aŭ `skeleton`, kiam ĝi nur montras la formaton). Nur reviziisto, kiu kontrolis ĉiun specion, rajtas agordi `reviewed`, kun sia nomo kaj la dato: vidu `docs/review-guide.md`.
7. Pli: `docs/contributor-guide.md` (komandoj, dosieroj, kontroloj), `docs/school-class-guide.md` (klaso aŭ klubo faras pakon) kaj `docs/pack-format.md` (ĉiu kampo kaj limo).
