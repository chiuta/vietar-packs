# VietAR Packs

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versioni: 0.2.1 · Përditësimi i fundit: 2026-11-22

🌐 https://vietar-packs.chiuta.ro

> Pako rajonale llojesh për VietAR: emra, foto dhe tinguj të faunës dhe florës vendase.

Pa tregti: pa gjurmim, pa reklama, pa llogari, funksionon pa internet.

## Gjendja

Alfa, e përdorshme: `index.html` i vetëm shfleton, importon, kontrollon dhe krijon pako rajonale llojesh: emra në disa gjuhë, një shenjë toksiciteti, ngjashmëri të rrezikshme, foto me licencë dhe lidhje me tingujt e xeno-canto. Përmban pesë pako fillestare të integruara me 71 lloje gjithsej (Rumani: 19 bimë dhe kërpudha, 17 zogj dhe 15 gjitarë; Bullgari dhe Moldavi: nga të njëjtat 10 lloje të përhapura, si skelete). Çdo pako e integruar është skicë ose skelet: emrat dhe shënimet u shkruan me një asistent të IA-së dhe u kontrolluan vetëm pjesërisht, asnjë biolog, mikolog ose folës amtar nuk i ka shqyrtuar, dhe nuk përmbajnë ende foto as lidhje me tinguj. Faqja nuk identifikon asgjë dhe nuk është udhëzues terreni: etiketa “Nuk është shënuar toksik” nuk do të thotë kurrë i sigurt për t'u ngrënë ose prekur. Aplikacioni VietAR nuk mund t'i importojë ende këto pako.

## Çfarë bën

- “Shfleto”: zgjidhni një pako, kërkoni sipas emrit në çdo gjuhë ose sipas emrit latin (shkronjat e mëdha dhe diakritikët nuk kanë rëndësi), filtroni sipas grupit dhe sipas shenjës së toksicitetit, dhe hapni një lloj: emrat e tij (në gjuhën e faqes, me anglishten si zëvendësim), shenjën e toksicitetit dhe shënimin e toksicitetit, shënimet, burimin, llojet me të cilat ngatërrohet shpesh (secili një lidhje), fotot dhe lidhjet me tingujt. Një kuti e kuqe sigurie mbetet e dukshme në çdo skedë dhe thotë çfarë nuk është faqja.
- “Pako”: pakot e integruara dhe ato që importoni (ngjitni JSON-in ose zgjidhni një skedar; deri në 12 njëherësh), secila me rajonin, versionin, licencën, autorët, një distinktiv të ndershëm statusi (“Skelet”, “Skicë”, “Shqyrtuar”) dhe numrat sipas grupit; shkarkoni cilëndo pako ose hiqni ato që keni importuar. Një pako kontrollohet plotësisht para se të shtohet: nëse ka ndonjë gabim, nuk importohet asgjë dhe shihni çfarë duhet rregulluar.
- “Krijo”: bëni një pako për një klasë shkolle, një klub natyre ose një rajon: plotësoni pakon, shtoni llojet një nga një (deri në 400), lidhni ngjashmëritë në të dy drejtimet, kontrolloni pakon me të njëjtat rregulla si depoja dhe shkarkoni skedarin. Skica ruhet në këtë shfletues gjatë punës. Një pako e bërë këtu nuk shënohet kurrë si e shqyrtuar; fotot dhe tingujt shtohen përmes JSON-it të llojit.
- “Udhëzuesi”: si ta përdorni faqen dhe një shembull i një lloji me foto dhe tingull.
- Formati: një skedar JSON për lloj te `data/species/`, një manifest për pako te `data/packs/`, të ndërtuara në pako të plota (formati `vietar-pack`) te `data/dist/`; përshkruar nga `schema.json` dhe `pack.schema.json` dhe shpjeguar te `docs/pack-format.md`.
- Mjete për kontribuesit: `scripts/pack.mjs` (ndërton pakot dhe e ndan një pako të shkarkuar në skedarë), `scripts/validate.py`, `scripts/optimize.py` (një foto në WebP deri në 640 px, pa metadata), `scripts/check_licences.mjs` (licencat e fotove, në linjë me `--online`). Ndërfaqja është në tetë gjuhë dhe funksionon me tastierë dhe me lexues ekrani.
- Instalohet si aplikacion dhe është i disponueshëm pa internet pas vizitës së parë kur shërbehet përmes HTTPS (një service worker e ruan faqen; asgjë tjetër nuk ruhet ose dërgohet). I hapur nga një skedar i shkarkuar funksionon njësoj, pa instalim.

## Si funksionon

- Një skedar lloji dhe një manifest (lista e identifikuesve të llojeve dhe numri i tyre) bëhen një pako e plotë: `node scripts/pack.mjs` e shkruan te `data/dist/<id>.json`. Faqja ngulit `data/dist/`, kështu që ajo që shfletoni është saktësisht ajo që shkarkoni.
- `schema.json` dhe `pack.schema.json` përshkruajnë skedarët; `scripts/validate.py` i zbaton ato dhe rregullat që një skemë nuk mund t'i shprehë: emri i skedarit, identifikuesi dhe emri latin përputhen, grupi i përshtatet mbretërisë, bimët dhe kërpudhat thonë nëse janë toksike, një lloj toksik ka një shënim toksiciteti, ngjashmëritë tregojnë te njëra-tjetra, fotot mbeten brenda 3 MB, një pako e shqyrtuar emërton shqyrtuesin dhe datën. `src/engine.mjs` zbaton të njëjtat rregulla në faqe; testet i krahasojnë të dyja.
- E sigurt që nga ndërtimi: teksti nga një pako shfaqet gjithmonë si tekst, kurrë si HTML; lidhjet hapin vetëm adresa `https://`; faqja nuk bën asnjë kërkesë rrjeti (fotot janë të ngulitura, tingujt janë lidhje që hapin xeno-canto.org në një skedë të re); një pako e importuar dhe gjendja e ruajtur kontrollohen sërish kur ngarkohet faqja, kështu që një e dëmtuar ose armiqësore refuzohet, jo i besohet.
- `src/ui.js`, `src/i18n.mjs` dhe `src/app.css` janë ndërfaqja; `scripts/build.mjs` ndërton `index.html` të vetëm nga `src/` dhe ngulit pakot e `data/dist/`; `node scripts/build.mjs --check` dështon kur faqja është e vjetruar.
- Teste: `npm test` (motori, barazia e validuesit, skriptet, kontrolluesi i licencave, optimizuesi i fotove, dokumentacioni) dhe teste shfletuesi në hub (tetë gjuhë, aksesueshmëria, importe armiqësore, kufij, ruajtje e plotë). Zhvillimi kërkon Node.js 24 ose më të ri dhe Python 3 me `jsonschema` (Pillow vetëm për optimizuesin e fotove); vetë faqja kërkon një shfletues që njeh ES2017.
- `manifest.webmanifest`, `sw.js` dhe ikonat prodhohen nga `node scripts/build.mjs` përmes kitit të përbashkët (`pwa` te `src/app.json`); `--check` i verifikon edhe ato, dhe `npm test` kontrollon që manifesti, versioni i service worker dhe CSP të përputhen me faqen.

## Kufijtë e ndershëm

- Pakot e integruara janë skica: emrat dhe shënimet u shkruan me një asistent të IA-së nga njohuritë e përgjithshme dhe u kontrolluan vetëm pjesërisht me faqe publike. Asnjë biolog, mikolog ose folës amtar nuk i ka shqyrtuar. Pakot e Bullgarisë dhe të Moldavisë janë skelete me nga 10 lloje.
- «Nuk është shënuar toksik» do të thotë vetëm se askush nuk e ka shënuar llojin si toksik në këtë pako. Nuk është kurrë deklaratë se një bimë ose kërpudhë është e ngrënshme ose e sigurt, dhe pakot nuk mësojnë si të dallohen ngjashmëritë. Mos hani kurrë një bimë ose kërpudhë të egër për shkak të kësaj faqeje.
- Pakot e integruara nuk përmbajnë foto as lidhje me tinguj, sepse licencat dhe numrat e regjistrimeve nuk mund të verifikoheshin pa internet. Formati i mbështet të dyja, me autor, licencë dhe burim.
- Pakot e importuara këtu ruhen vetëm në këtë shfletues; pastrimi i të dhënave të faqes i heq ato. Shkarkoni ato që ju interesojnë.
- Aplikacioni VietAR nuk mund t'i importojë ende këto pako. Për momentin pakot lexohen dhe kontrollohen në këtë faqe dhe me skriptet e depos.
- Përkthimet e ndërfaqes u shkruan nga një makinë dhe nuk janë shqyrtuar nga folës amtarë. Emrat dhe shënimet e llojeve shfaqen në gjuhën e pakos, me anglishten si zëvendësim.

## Kontribuoni në 5 minuta

1. Bëni fork të këtij depoje.
2. Bëni ose zgjeroni një pako: në faqe përdorni skedën “Krijo” dhe shkarkoni skedarin, ose shkruani me dorë skedarë `data/species/<latin-name>.json` (shihni `docs/pack-format.md`).
3. Shndërroni një pako të shkarkuar në skedarë me `node scripts/pack.mjs --split vietar-pack-<id>.json`, ose renditni identifikuesit e llojeve të reja te manifesti i pakos në `data/packs/`.
4. Ekzekutoni `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` dhe `node scripts/build.mjs`.
5. Hapni një pull request — kontributet me të dhëna nuk kërkojnë programim. Jepni një burim për çdo emër, shënim dhe shenjë toksiciteti, dhe mos e shënoni kurrë vetë një pako si të shqyrtuar (shihni `docs/review-guide.md`).

## Detyra të mira për fillim

Shihni `ISSUES_GOOD_FIRST.md` për detyra të gatshme.

## Licenca

Kodi: MIT. Të dhënat: çdo pako deklaron licencën e vet (CC0-1.0, CC-BY-4.0 ose CC-BY-SA-4.0); pakot e integruara janë CC0-1.0. Fotot dhe tingujt ruajnë licencat e tyre: secili emërton autorin, licencën dhe burimin. Të dhënat e kontribuara: deklaroni burimin e tyre; ato publikohen nën licencën e pakos ku bashkohen.

## Mbështetje

Nëse ky projekt është i dobishëm, mund të [më blini një kafe](https://buymeacoffee.com/echo.of.the.strings).

## Kontribuuesit

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Shtoni veten me `@all-contributors please add @you for data` në pull request-in tuaj.
