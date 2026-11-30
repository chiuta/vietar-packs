# VietAR Packs

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

Versio: 0.2.1 · Ultima renovatio: 2026-11-22

🌐 https://vietar-packs.chiuta.ro

> Fasciculi specierum regionales pro VietAR: nomina, imagines et soni animalium plantarumque localium.

Sine mercatura: sine vestigatione, sine publicitate, sine rationibus, sine rete operatur.

## Status

Alpha, usui aptum: unicum `index.html` fasciculos specierum regionales percurrit, importat, examinat et creat: nomina pluribus linguis, signum venenosum, species similes periculosas, imagines licentia instructas et nexus ad sonos xeno-canto. Quinque fasciculos initiales inclusos continet, summa 71 specierum (Romania: 19 plantae et fungi, 17 aves et 15 mammalia; Bulgaria et Moldavia: utraque easdem 10 species vulgatas, ut sceleta). Omnis fasciculus inclusus est adumbratio vel sceletum: nomina et notae cum adiutore AI scripta sunt et ex parte tantum examinata, nullus biologus, mycologus nec locutor nativus ea recensuit, et nondum imagines nec nexus ad sonos continent. Pagina nihil dignoscit nec est liber ad campum: titulus “Non venenosum notatum” numquam significat tutum esse ad edendum vel tangendum. Applicatio VietAR hos fasciculos nondum importare potest.

## Quid faciat

- “Percurrere”: fasciculum elige, quaere nomine in quavis lingua vel nomine Latino (litterae maiusculae et signa diacritica nihil referunt), per coetum et per signum venenosum cola, et speciem aperi: eius nomina (lingua paginae, cum Anglica pro subsidio), signum venenosum et notam de veneno, notas, fontem, species cum quibus saepe confunditur (quaeque nexus est), imagines et nexus ad sonos. Arca rubra securitatis in omni tabula conspicua manet et dicit quid pagina non sit.
- “Fasciculi”: fasciculi inclusi et quos importas (JSON inglutina vel fasciculum elige; summum 12 simul), quisque cum regione, versione, licentia, auctoribus, insigni status sincero (“Sceletum”, “Adumbratio”, “Recensitum”) et numeris per coetus; quemvis fasciculum descende vel importatos remove. Fasciculus penitus examinatur antequam adiciatur: si quid erratum est, nihil importatur et vides quid corrigendum sit.
- “Creare”: fasciculum fac pro schola, sodalicio naturae vel regione: fasciculum imple, species singulas adde (usque ad 400), species similes in utramque partem coniunge, fasciculum eisdem regulis quibus repositorium examina et fasciculum descende. Adumbratio in hoc navigatro servatur dum laboras. Fasciculus hic factus numquam ut recensitus notatur; imagines et soni per JSON speciei adduntur.
- “Ductor”: quomodo pagina utenda sit, et exemplum speciei cum imagine et sono.
- Forma: unum fasciculum JSON pro specie in `data/species/`, unum manifestum pro fasciculo in `data/packs/`, in fasciculos perfectos (forma `vietar-pack`) in `data/dist/` compositum; a `schema.json` et `pack.schema.json` descriptum et in `docs/pack-format.md` explicatum.
- Instrumenta pro conferentibus: `scripts/pack.mjs` (fasciculos aedificat et descensum in fasciculos dividit), `scripts/validate.py`, `scripts/optimize.py` (imago in WebP ad summum 640 px, sine metadatis), `scripts/check_licences.mjs` (licentiae imaginum, in rete cum `--online`). Interfacies octo linguis constat et cum claviatura et lectore scaenae operatur.
- Ut applicatio institui potest et post primam visitationem sine rete praesto est cum per HTTPS praebetur (service worker paginam servat; nihil aliud servatur vel mittitur). Ex fasciculo descenso apertum eodem modo operatur, sine institutione.

## Quomodo operetur

- Fasciculus speciei et manifestum (index identificatorum specierum et numerus earum) fiunt fasciculus perfectus: `node scripts/pack.mjs` eum in `data/dist/<id>.json` scribit. Pagina `data/dist/` inserit, itaque id quod percurris est exacte id quod descendis.
- `schema.json` et `pack.schema.json` fasciculos describunt; `scripts/validate.py` eas applicat et regulas quas schema dicere non potest: nomen fasciculi, identificator et nomen Latinum congruunt, coetus regno convenit, plantae et fungi dicunt utrum venenosi sint, species venenosa notam veneni habet, species similes inter se monstrant, imagines intra 3 MB manent, fasciculus recensitus recensorem et diem nominat. `src/engine.mjs` easdem regulas in pagina applicat; probationes utrumque comparant.
- Tutus ex constructione: textus ex fasciculo semper ut textus ostenditur, numquam ut HTML; nexus tantum inscriptiones `https://` aperiunt; pagina nullam petitionem retialem facit (imagines insertae sunt, soni nexus sunt qui xeno-canto.org in nova tabula aperiunt); fasciculus importatus et status servatus iterum examinantur cum pagina oneratur, itaque laesus vel hostilis respuitur, non creditur.
- `src/ui.js`, `src/i18n.mjs` et `src/app.css` interfaciem constituunt; `scripts/build.mjs` unicum `index.html` ex `src/` aedificat et fasciculos ex `data/dist/` inserit; `node scripts/build.mjs --check` deficit cum pagina obsoleta est.
- Probationes: `npm test` (machina, paritas validatoris, scripta, examinator licentiarum, optimizator imaginum, documentatio) et probationes in navigatro in hub (octo linguae, accessibilitas, importationes hostiles, limites, repositorium plenum). Evolutio Node.js 24 vel recentius et Python 3 cum `jsonschema` requirit (Pillow solum pro optimizatore imaginum); pagina ipsa navigatrum requirit qui ES2017 intellegat.
- `manifest.webmanifest`, `sw.js` et icones a `node scripts/build.mjs` per instrumentarium commune (`pwa` in `src/app.json`) producuntur; `--check` etiam ea verificat, et `npm test` examinat ut manifestum, versio service worker et CSP cum pagina congruant.

## Fines sinceri

- Fasciculi inclusi sunt adumbrationes: nomina et notae cum adiutore AI ex cognitione generali scripta sunt et ex parte tantum cum paginis publicis comparata. Nullus biologus, mycologus nec locutor nativus ea recensuit. Fasciculi Bulgariae et Moldaviae sunt sceleta denarum specierum.
- «Non venenosum notatum» solum significat neminem speciem in hoc fasciculo ut venenosam notavisse. Numquam est adfirmatio plantam vel fungum esse edulem vel tutum, et fasciculi non docent quomodo species similes distinguantur. Numquam plantam vel fungum silvestrem propter hanc paginam edas.
- Fasciculi inclusi nec imagines nec nexus ad sonos continent, quia licentiae et numeri registrorum sine rete verificari non potuerunt. Forma utrumque sustinet, cum auctore, licentia et fonte.
- Fasciculi hic importati in hoc navigatro tantum servantur; data paginae delere eos removet. Eos quos curas descende.
- Applicatio VietAR hos fasciculos nondum importare potest. In praesentia fasciculi in hac pagina et scriptis repositorii leguntur et examinantur.
- Interfaciei translationes a machina scriptae sunt nec a locutoribus nativis recensitae. Nomina et notae specierum lingua fasciculi apparent, cum Anglica pro subsidio.

## Confer intra 5 minuta

1. Hoc repositorium furca (fork).
2. Fasciculum fac vel auge: in pagina tabula “Creare” utere et fasciculum descende, vel fasciculos `data/species/<latin-name>.json` manu scribe (vide `docs/pack-format.md`).
3. Fasciculum descensum in fasciculos converte cum `node scripts/pack.mjs --split vietar-pack-<id>.json`, vel identificatores specierum novarum in manifesto fasciculi in `data/packs/` enumera.
4. Curre `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` et `node scripts/build.mjs`.
5. Pull request aperi — collationes datorum programmationem non requirunt. Fontem pro omni nomine, nota et signo venenoso praebe, et numquam ipse fasciculum ut recensitum nota (vide `docs/review-guide.md`).

## Primae quaestiones bonae

Vide `ISSUES_GOOD_FIRST.md` pro muneribus paratis.

## Licentia

Codex: MIT. Data: quisque fasciculus suam licentiam declarat (CC0-1.0, CC-BY-4.0 vel CC-BY-SA-4.0); fasciculi inclusi sunt CC0-1.0. Imagines et soni suas licentias servant: quisque auctorem, licentiam et fontem nominat. Data collata: fontem declara; sub licentia fasciculi cui accedunt eduntur.

## Auxilium

Si hoc propositum utile est, potes [mihi capulum emere](https://buymeacoffee.com/echo.of.the.strings).

## Conferentes

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Te adde cum `@all-contributors please add @you for data` in pull request tuo.
