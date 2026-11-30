# Kontribut — VietAR Packs

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · **Shqip** · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versioni: 0.2.1 · Përditësuar së fundi: 2026-11-20

1. Bëni fork të këtij depoje.
2. Bëni ose zgjeroni një paketë: në faqe përdorni skedën “Krijo” dhe shkarkoni skedarin, ose shkruani me dorë skedarë `data/species/<latin-name>.json` (shih `docs/pack-format.md`).
3. Ktheni një paketë të shkarkuar në skedarë me `node scripts/pack.mjs --split vietar-pack-<id>.json`, ose listoni identifikuesit e llojeve të reja te manifesti i paketës te `data/packs/`.
4. Ekzekutoni `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` dhe `node scripts/build.mjs`.
5. Hapni një pull request — kontributet e të dhënave nuk kërkojnë programim. Jepni një burim për çdo emër, shënim dhe shenjë toksike, dhe mos e shënoni kurrë vetë një paketë si të rishikuar (shih `docs/review-guide.md`).

## Rregullat

- Një lloj = një skedar te `data/species/`, me emrin e identifikuesit të tij (emri latin me shkronja të vogla dhe vija ndarëse).
- Citoni gjithmonë një burim.
- Kontribuoni vetëm material që mund ta ndani ligjërisht (pa tekst të kopjuar me të drejta autori).
- Jini të sjellshëm: shihni Kodin e Sjelljes.

## Shtimi i llojeve dhe paketave

1. Filloni nga një burim që mund ta përdorni: dija dhe vëzhgimet tuaja, ose faqe publike licenca e të cilave lejon ripërdorimin (shënoni adresën dhe datën). Mos kopjoni tekst nga udhëzues terreni, aplikacione ose faqe web nëse licenca nuk e lejon: shkruani shënimin me fjalët tuaja dhe thoni këtë te `source`.
2. Shkruani një emër vetëm në një gjuhë që e dini ose që mund ta kontrolloni me një folës amtar ose një fjalor të besueshëm. Anglishtja kërkohet; faqja shfaq së pari gjuhën e lexuesit dhe anglishten si rezervë.
3. Për bimët dhe kërpudhat `toxic` kërkohet. Thoni `true` kur çdo pjesë e llojit dihet të jetë helmuese, dhe shkruani një shënim toksiciteti që thotë cili është rreziku. `false` do të thotë vetëm se askush nuk e ka shënuar llojin toksik këtu: nuk do të thotë kurrë i ngrënshëm. Në dyshim, pyesni një ekspert vendas para se të shkruani `false`.
4. Listoni një çift të rrezikshëm llojesh të ngjashme te të dy llojet, me një shënim paralajmërues si “Gjethet mund të ngatërrohen me njëra-tjetrën; ngatërrimi i tyre ka shkaktuar helmime të rënda”. Thoni se ngatërrohen, kurrë si t'i dalloni: një këshillë e gabuar mund të vrasë.
5. Fotografitë: tuajat, në domenin publik ose me një licencë të listuar te `docs/pack-format.md`, secila me autorin, licencën dhe një lidhje te burimi i saj; zvogëloni ato me `python3 scripts/optimize.py` (WebP, më së shumti 640 px, pa të dhëna vendndodhjeje) dhe kontrolloni fotografitë e Wikimedia Commons me `node scripts/check_licences.mjs --online`. Tingujt: vetëm lidhje te xeno-canto.org që i keni dëgjuar, me regjistruesin dhe licencën.
6. Një paketë e re është `draft` (ose `skeleton` kur tregon vetëm formatin). Vetëm një rishikues që ka kontrolluar çdo lloj mund të vendosë `reviewed`, me emrin e tij dhe datën: shih `docs/review-guide.md`.
7. Më shumë: `docs/contributor-guide.md` (komanda, skedarë, kontrolle), `docs/school-class-guide.md` (një klasë ose klub bën një paketë) dhe `docs/pack-format.md` (çdo fushë dhe kufi).
