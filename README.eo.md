# VietAR Packs

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

Versio: 0.2.1 · Laste ĝisdatigita: 2026-11-22

🌐 https://vietar-packs.chiuta.ro

> Regionaj pakaĵoj de specioj por VietAR: nomoj, fotoj kaj sonoj de loka faŭno kaj flaŭro.

Sen komerco: sen spurado, sen reklamoj, sen kontoj, funkcias senrete.

## Stato

Alfa, uzebla: la sola `index.html` foliumas, importas, kontrolas kaj kreas regionajn pakaĵojn de specioj: nomoj en pluraj lingvoj, indikilo de toksozeco, danĝeraj similaj specioj, fotoj kun permesilo kaj ligiloj al sonoj de xeno-canto. Ĝi enhavas kvin enkonstruitajn startajn pakaĵojn kun entute 71 specioj (Rumanio: 19 plantoj kaj fungoj, 17 birdoj kaj 15 mamuloj; Bulgario kaj Moldavio: po la samaj 10 ĝeneralaj specioj, kiel skeletoj). Ĉiu enkonstruita pakaĵo estas malneto aŭ skeleto: la nomoj kaj notoj estis verkitaj helpe de AI-asistanto kaj nur parte kontrolitaj, neniu biologo, mikologo aŭ denaska parolanto reviziis ilin, kaj ili ankoraŭ enhavas neniujn fotojn nek ligilojn al sonoj. La paĝo nenion identigas kaj ne estas kampa gvidlibro: la etikedo “Ne markita kiel toksa” neniam signifas sendanĝera por manĝi aŭ tuŝi. La aplikaĵo VietAR ankoraŭ ne povas importi tiujn pakaĵojn.

## Kion ĝi faras

- “Foliumi”: elektu pakaĵon, serĉu laŭ nomo en iu ajn lingvo aŭ laŭ la latina nomo (majuskloj kaj supersignoj ne gravas), filtru laŭ grupo kaj laŭ indikilo de toksozeco, kaj malfermu specion: ĝiajn nomojn (en la lingvo de la paĝo, kun la angla kiel rezerva), indikilon kaj noton pri toksozeco, notojn, fonton, la speciojn kun kiuj ĝi ofte konfuziĝas (ĉiu estas ligilo), fotojn kaj ligilojn al sonoj. Ruĝa sekureca skatolo restas videbla en ĉiu langeto kaj diras kio la paĝo ne estas.
- “Pakaĵoj”: la enkonstruitaj pakaĵoj kaj tiuj, kiujn vi importas (algluu JSON aŭ elektu dosieron; maksimume 12 samtempe), ĉiu kun sia regiono, versio, permesilo, aŭtoroj, honesta stata insigno (“Skeleto”, “Malneto”, “Reviziita”) kaj nombroj laŭ grupo; elŝutu iun ajn pakaĵon aŭ forigu la importitajn. Pakaĵo estas tute kontrolita antaŭ ol esti aldonita: se io estas malĝusta, nenio estas importita kaj vi vidas kion ripari.
- “Krei”: faru pakaĵon por lerneja klaso, naturklubo aŭ regiono: plenigu la pakaĵon, aldonu speciojn unu post la alia (ĝis 400), ligu similajn speciojn en ambaŭ direktoj, kontrolu la pakaĵon per la samaj reguloj kiel la deponejo kaj elŝutu la dosieron. La malneto estas konservata en ĉi tiu retumilo dum vi laboras. Pakaĵo farita ĉi tie neniam estas markita kiel reviziita; fotoj kaj sonoj estas aldonataj per la JSON de la specio.
- “Gvido”: kiel uzi la paĝon, kaj ekzemplo de specio kun foto kaj sono.
- Formato: unu JSON-dosiero por specio en `data/species/`, unu manifesto por pakaĵo en `data/packs/`, kunmetitaj en kompletajn pakaĵojn (formato `vietar-pack`) en `data/dist/`; priskribitaj de `schema.json` kaj `pack.schema.json` kaj klarigitaj en `docs/pack-format.md`.
- Iloj por kontribuantoj: `scripts/pack.mjs` (konstruas la pakaĵojn kaj dividas elŝutitan en dosierojn), `scripts/validate.py`, `scripts/optimize.py` (foto al WebP de maksimume 640 px, sen metadatenoj), `scripts/check_licences.mjs` (permesiloj de fotoj, enrete per `--online`). La interfaco estas en ok lingvoj kaj funkcias per klavaro kaj per ekranlegilo.
- Instalebla kiel aplikaĵo kaj disponebla senrete post la unua vizito kiam servata per HTTPS (service worker konservas la paĝon; nenio alia estas konservata aŭ sendata). Malfermita el elŝutita dosiero ĝi funkcias same, sen instalo.

## Kiel ĝi funkcias

- Specia dosiero kaj manifesto (la listo de specioj-identigiloj kaj ilia nombro) fariĝas kompleta pakaĵo: `node scripts/pack.mjs` skribas ĝin al `data/dist/<id>.json`. La paĝo enkonstruas `data/dist/`, do tio, kion vi foliumas, estas ĝuste tio, kion vi elŝutas.
- `schema.json` kaj `pack.schema.json` priskribas la dosierojn; `scripts/validate.py` aplikas ilin kaj la regulojn, kiujn skemo ne povas diri: la dosiernomo, la identigilo kaj la latina nomo konsentas, la grupo konformas al la regno, plantoj kaj fungoj diras ĉu ili estas toksaj, toksa specio havas noton pri toksozeco, similaj specioj montras reciproke unu al la alia, fotoj restas ene de 3 MB, reviziita pakaĵo nomas la revizianton kaj la daton. `src/engine.mjs` aplikas la samajn regulojn en la paĝo; la testoj komparas la du.
- Sekura laŭ konstruo: teksto el pakaĵo ĉiam aperas kiel teksto, neniam kiel HTML; ligiloj malfermas nur adresojn `https://`; la paĝo faras neniun retan peton (fotoj estas enkonstruitaj, sonoj estas ligiloj, kiuj malfermas xeno-canto.org en nova langeto); importita pakaĵo kaj la konservita stato estas kontrolataj denove kiam la paĝo ŝargiĝas, do difektita aŭ malamika estas rifuzita, ne fidata.
- `src/ui.js`, `src/i18n.mjs` kaj `src/app.css` estas la interfaco; `scripts/build.mjs` konstruas la solan `index.html` el `src/` kaj enkonstruas la pakaĵojn de `data/dist/`; `node scripts/build.mjs --check` malsukcesas kiam la paĝo estas malaktuala.
- Testoj: `npm test` (motoro, egaleco de la validigilo, skriptoj, kontrolilo de permesiloj, foto-optimumigilo, dokumentaro) kaj retumilaj testoj en la hub (ok lingvoj, alirebleco, malamikaj importoj, limoj, plena konservejo). La disvolvo bezonas Node.js 24 aŭ pli novan kaj Python 3 kun `jsonschema` (Pillow nur por la foto-optimumigilo); la paĝo mem bezonas retumilon, kiu konas ES2017.
- `manifest.webmanifest`, `sw.js` kaj la piktogramoj estas produktataj de `node scripts/build.mjs` per la komuna ilaro (`pwa` en `src/app.json`); `--check` kontrolas ankaŭ ilin, kaj `npm test` kontrolas, ke la manifesto, la versio de la service worker kaj la CSP kongruas kun la paĝo.

## Honestaj limoj

- La enkonstruitaj pakaĵoj estas malnetoj: nomoj kaj notoj estis verkitaj helpe de AI-asistanto laŭ ĝenerala scio kaj nur parte kontrolitaj kontraŭ publikaj paĝoj. Neniu biologo, mikologo aŭ denaska parolanto reviziis ilin. La bulgara kaj moldava pakaĵoj estas skeletoj de po 10 specioj.
- «Ne markita kiel toksa» signifas nur, ke neniu markis la specion kiel toksa en ĉi tiu pakaĵo. Ĝi neniam estas aserto, ke planto aŭ fungo estas manĝebla aŭ sendanĝera, kaj la pakaĵoj ne instruas kiel distingi similajn speciojn. Neniam manĝu sovaĝan planton aŭ fungon pro ĉi tiu paĝo.
- La enkonstruitaj pakaĵoj enhavas neniujn fotojn nek ligilojn al sonoj, ĉar permesiloj kaj registraĵaj numeroj ne povis esti kontrolitaj senrete. La formato subtenas ambaŭ, kun aŭtoro, permesilo kaj fonto.
- Pakaĵoj importitaj ĉi tie estas konservataj nur en ĉi tiu retumilo; forviŝo de la retejaj datenoj forigas ilin. Elŝutu tiujn, kiujn vi ŝatas.
- La aplikaĵo VietAR ankoraŭ ne povas importi tiujn pakaĵojn. Nuntempe la pakaĵoj estas legataj kaj kontrolataj en ĉi tiu paĝo kaj per la skriptoj de la deponejo.
- La tradukoj de la interfaco estis verkitaj de maŝino kaj ne estis reviziitaj de denaskaj parolantoj. Nomoj kaj notoj de specioj aperas en la lingvo de la pakaĵo, kun la angla kiel rezerva.

## Kontribuu en 5 minutoj

1. Forku ĉi tiun deponejon.
2. Faru aŭ plivastigu pakaĵon: en la paĝo uzu la langeton “Krei” kaj elŝutu la dosieron, aŭ skribu mane dosierojn `data/species/<latin-name>.json` (vidu `docs/pack-format.md`).
3. Transformu elŝutitan pakaĵon en dosierojn per `node scripts/pack.mjs --split vietar-pack-<id>.json`, aŭ listigu la identigilojn de la novaj specioj en la manifesto de la pakaĵo en `data/packs/`.
4. Rulu `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` kaj `node scripts/build.mjs`.
5. Malfermu pull request — datenaj kontribuoj ne bezonas programadon. Donu fonton por ĉiu nomo, noto kaj indikilo de toksozeco, kaj neniam mem markadu pakaĵon kiel reviziitan (vidu `docs/review-guide.md`).

## Bonaj unuaj taskoj

Vidu `ISSUES_GOOD_FIRST.md` por pretaj taskoj.

## Permesilo

Kodo: MIT. Datenoj: ĉiu pakaĵo deklaras sian propran permesilon (CC0-1.0, CC-BY-4.0 aŭ CC-BY-SA-4.0); la enkonstruitaj pakaĵoj estas CC0-1.0. Fotoj kaj sonoj konservas siajn proprajn permesilojn: ĉiu nomas sian aŭtoron, permesilon kaj fonton. Kontribuitaj datenoj: deklaru ilian fonton; ili estas publikigataj sub la permesilo de la pakaĵo, al kiu ili aliĝas.

## Subteno

Se ĉi tiu projekto estas utila, vi povas [aĉeti kafon al mi](https://buymeacoffee.com/echo.of.the.strings).

## Kontribuantoj

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Aldonu vin per `@all-contributors please add @you for data` en via pull request.
