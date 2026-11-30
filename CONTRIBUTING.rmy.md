# Kontribucia — VietAR Packs

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · **Romani čhib** · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versia: 0.2.1 · Palutno paruvipe: 2026-11-20

1. Fork-in kaja repozitorie.
2. Kere vaj bariar jekh paketo: ando phurd folosin o tab “Create” thaj telejar o fișieri, vaj ramo `data/species/<latin-name>.json` fișierura le vastenca (dikh `docs/pack-format.md`).
3. Kere katar jekh telejardo paketo fișierura le `node scripts/pack.mjs --split vietar-pack-<id>.json`, vaj ramo e nevo specienge id-ura ando manifesto le paketosko ande `data/packs/`.
4. Ćel `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` thaj `node scripts/build.mjs`.
5. Putr jekh pull request — e kontribucie le datenge na kamen programiba. De jekh sursa pala sako anav, notica thaj toxic flag, thaj ni kana na markin korkoro jekh paketo sar reviewed (dikh `docs/review-guide.md`).

## Rukha

- Jekh specia = jekh fișieri ande `data/species/`, le anavesa pala lesko id (o Latinsko anav le tikne literenca thaj hyphen-enca).
- Sagda ćhin jekh sursa.
- Del numa material save šaj te des legalo (bi kopiime lilvara le autoreskere zakonenca).
- Av lašo: dikh o Code of Conduct.

## Te thos specie thaj pakete

1. Startin katar jekh sursa save šaj te folosines: tiro korkoro džanipe thaj dikhiben, vaj publike phurde save lengiri licenca mukhel o folosiba pale (ramo e adresa thaj e data). Ma kopiin lilvaro katar field ghidura, aplikacie vaj web phurde te na mukhel la e licenca: ramo e notica tire korkore lavenca thaj phen kodo ando `source`.
2. Ramo jekh anav numa ande jekh čhib save džanes vaj šaj te dikhes le jekh themutno vorbitori vaj jekh pačivalo lavustik. O Angleziko si mangle; e phurd sikavel angluno e čhib le genitoreskiri thaj o Angleziko sar o aver drom.
3. Pala rukhe thaj ćirkandura `toxic` si mangle. Phen `true` kana jekh kotor katar e specia si džanlo sar ladžo, thaj ramo jekh notica pala toxicitate save phenel so si o than. `false` phenel numa ke khonik na markisardas e specia sar toxic adaj: ni kana na phenel ke si xaibasko. Kana si tut dubija, puč jekh lokalo ekspertos angla te ramos `false`.
4. Ramo jekh dangerous pari look-alikes pe duj e specie, le jekh sikhavipaskoro notica sar “E patrina šaj te si ćhide jekh pala aver; o pharaipe lengoro kerda bare otravi”. Phen ke si pharade, ni kana sar te dikhes e diferenca: jekh nalašo sfato šaj te mudarel.
5. Fotografie: tire korkore, publiko-domeniu vaj le jekh licenca ramome ande `docs/pack-format.md`, sakone le peskro autori, licenca thaj jekh link ke peskri sursa; tiknar len le `python3 scripts/optimize.py` (WebP, dži ke 640 px, bi data le thanoske) thaj dikh e Wikimedia Commons fotografie le `node scripts/check_licences.mjs --online`. Glasura: numa linkura ke xeno-canto.org save šundan, le ramitoresa thaj e licenca.
6. Jekh nevo paketo si jekh `draft` (vaj jekh `skeleton` kana sikavel numa o formato). Numa jekh reviewer save dikhlas sakone specia šaj te ćhivel `reviewed`, le peskro anav thaj e data: dikh `docs/review-guide.md`.
7. Maj but: `docs/contributor-guide.md` (komandi, fișierura, dikhiba), `docs/school-class-guide.md` (jekh klasa vaj jekh klubo kerel jekh paketo) thaj `docs/pack-format.md` (sako ćhando thaj limita).
