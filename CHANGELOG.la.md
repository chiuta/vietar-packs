# Acta mutationum

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · **Latina**

Forma: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Added
- `scripts/check_licences.mjs --api URL`: alius terminus MediaWiki pro Commons; probatio CLI “no network” nunc portam localem clausam adhibet, itaque non iam pendet ab eo utrum machina aditum interretialem habeat necne.

### Changed
- fff-kit 1.8.1: cum navigatrum repositorium impedit vel non habet (`localStorage`/`sessionStorage` errorem iaciunt vel desunt), pagina nunc cum repositorio temporario in memoria incipit pro eo quod sisteretur; data post paginam clausam non servantur.
- fff-kit 1.8.1: ductus qui parva instrumenta regendi ad 44 px amplificat nunc etiam latitudinem corporis paginae et parentis metitur, ita ut series pulsatorum e screen excurrere iam non possit (grex intactus relinquitur cum amplificatio eum nimis latum faceret).

## [0.2.0] - 2026-11-17

### Added
- Pagina: tabulae “Browse”, “Packs”, “Create” et “Guide” in octo linguis, cum capsa securitatis rubra quae in omni tabula visibilis manet, compendiis tabulati et sustentatione lectoris screen.
- Spectator: quaestio in quavis lingua (maiusculae et accentus neglecti), filtra per gregem et notam toxicam, paginae specierum cum nominibus, nota toxica et nota, notae, fons, similes (ut nexus), photographiae et nexus soni; “Not marked toxic” numquam viridi colore ostenditur et semper monitum fert.
- Fasciculi: importatio (insertio vel fasciculus, penitus inspecta antequam quidquam additur), depositio, remotio et substitutio per id; numeri per gregem; insignia status sincera (“Skeleton”, “Draft”, “Reviewed”) cum eo quod quodque significat.
- Creator: forma fasciculi, forma speciei cum nominibus in pluribus linguis, nota toxica et notae, nexus similium in utramque partem, editor JSON pro photographiis et sonis, inspectio, depositio, et exemplar in navigatro servatum (cum monito cum navigatrum spatium non habet).
- Forma fasciculi: `schema.json` (species), `pack.schema.json` (manifestum), fasciculi aedificati in `data/dist/` (forma `vietar-pack`, versio 1) et `data/dist/example.json` ut exemplum formae.
- Quinque fasciculi initiales inserti cum 71 speciebus: Romania (19 plantae et fungi, 17 aves, 15 mammalia) et skeleta pro Bulgaria et Moldova (eaedem 10 species utrique); exemplaria cum adiutore AI scripta et tantum ex parte inspecta, sine photographiis et sine nexibus soni.
- `scripts/pack.mjs` (aedificare, `--check`, `--split`), `scripts/validate.py` (eaedem regulae ac pagina, pro omni fasciculo et omni fasciculo aedificato), `scripts/optimize.py` (photographiae) et `scripts/check_licences.mjs` (licentia et auctor photographiarum; `--online` Wikimedia Commons rogat).
- Ductus Anglice et Romanice: `docs/pack-format.md`, `docs/school-class-guide.md`, `docs/contributor-guide.md` et `docs/review-guide.md`.
- `src/` et `scripts/build.mjs`: unicum `index.html` nunc ex fontibus cum fasciculis ex `data/dist/` insertis aedificatur, et `--check` id verificat.
- Probationes: `npm test` et probationes navigatri in hub.
- ISSUES_GOOD_FIRST et CODE_OF_CONDUCT in omnes octo linguas translata.
- README Anglice, Romanice, Gallice, Italice, Hispanice, Lusitane, Theodisce et Hungarice: sectiones de statu et ambitu disposito (ex `ISSUES_GOOD_FIRST.md` derivatae).
- Installabile (PWA): `manifest.webmanifest`, `sw.js` et icones a kit communi generatae (`fff-kit/pwa`); pagina post primam visitationem per HTTPS offline operatur.

### Changed
- Fluxus operis in Ubuntu 26.04 et Node.js 26 currit, et inspectionem fasciculorum, validatorem, probationes et inspectionem aedificationis currit.
- Data nunc sunt unus fasciculus per speciem et unum manifestum per fasciculum (`data/species/`, `data/packs/`), in `data/dist/` aedificata; `data/species/example.json` per `data/dist/example.json` reponitur, et `scripts/validate.py`, gradus README et exemplaria cum eo mutata sunt.
- Index “good first issues” nunc tenet quod adhuc faciendum est (plures species, recognitio peritorum, photographiae, soni, translationes); specificatio formae, campus similium, optimizator photographiarum, inspector licentiarum et ductus classis scholaris quae antea enumerabat exstant.

## [0.1.0] - 2026-11-13

### Added
- Schema initiale: structura, schema datorum vel primae exempla, ductus contributionis in octo linguis.
