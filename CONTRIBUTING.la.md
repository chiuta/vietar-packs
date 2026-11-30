# Contribuere — VietAR Packs

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · **Latina**

Versio: 0.2.1 · Ultima renovatio: 2026-11-20

1. Hoc repositorium fork.
2. Fasciculum fac vel extende: in pagina tabula “Create” utere et fasciculum depone, vel fasciculos `data/species/<latin-name>.json` manu scribe (vide `docs/pack-format.md`).
3. Fasciculum depositum in fasciculos verte cum `node scripts/pack.mjs --split vietar-pack-<id>.json`, vel ids specierum novarum in manifesto fasciculi in `data/packs/` enumera.
4. `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` et `node scripts/build.mjs` curre.
5. Pull request aperi — contributiones datorum nullam programmationem requirunt. Fontem da pro omni nomine, nota et nota toxica, et numquam fasciculum ipse ut recognitum signa (vide `docs/review-guide.md`).

## Regulae

- Una species = unus fasciculus in `data/species/`, nomine sui id appellatus (nomen Latinum minusculis cum hyphenibus).
- Semper fontem cita.
- Solum materiam confer quam licite communicare potes (nullus textus sub iure auctoris copiatus).
- Benignus esto: vide Codicem Conduct.

## Species et fasciculos addere

1. A fonte quo uti potes incipe: tua scientia et observationes, vel paginae publicae quarum licentia reutendi permittit (inscriptionem et diem nota). Textum ex libris determinandi, applicationibus vel situs interretialibus ne copies nisi licentia permittit: notam tuis verbis scribe et in `source` dic.
2. Nomen scribe solum in lingua quam nosti vel cum locutore nativo vel dictionario fido inspicere potes. Anglica requiritur; pagina linguam lectoris primum ostendit et Anglicam ut receptum.
3. Pro plantis et fungis `toxic` requiritur. `true` dic cum aliqua pars speciei venenosa nota est, et notam toxicitatis scribe quae dicit quid periculum sit. `false` solum significat neminem speciem hic ut toxicam notavisse: numquam significat edulem. In dubio, peritum localem roga antequam `false` scribis.
4. Par similium periculosum in utraque specie enumera, cum nota monitoria ut “The leaves can be mistaken for each other; confusing them has caused serious poisonings”. Dic eas confundi, numquam quomodo distinguantur: consilium falsum necare potest.
5. Photographiae: tuae, in dominio publico vel cum licentia in `docs/pack-format.md` enumerata, quaeque cum auctore, licentia et nexu ad fontem suum; eas cum `python3 scripts/optimize.py` minue (WebP, non plus 640 px, sine datis loci) et photographias Wikimedia Commons cum `node scripts/check_licences.mjs --online` inspice. Soni: solum nexus ad xeno-canto.org quos audivisti, cum recordatore et licentia.
6. Fasciculus novus est `draft` (vel `skeleton` cum solum formam ostendit). Solus recognitor qui omnem speciem inspexit `reviewed` statuere potest, cum nomine suo et die: vide `docs/review-guide.md`.
7. Plura: `docs/contributor-guide.md` (mandata, fasciculi, inspectiones), `docs/school-class-guide.md` (classis vel circulus fasciculum facit) et `docs/pack-format.md` (omnis campus et limes).
