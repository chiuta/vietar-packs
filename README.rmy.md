# VietAR Packs

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versia: 0.2.1 · Ultimo nevipe: 2026-11-22

🌐 https://vietar-packs.chiuta.ro

> Regionale pachete le speciengere pala VietAR: anava, fotografie thaj glasura le lokale zivutrengere thaj le phuvjakere luludengere.

Trade-free: bi dikhipnasko, bi reklame, bi contura, kerel buti offline.

## Stare

Alfa, ker-pe te chal: o korkoro `index.html` dikhel, anel andre, dikhel te si thik thaj kerel regionale pachete le speciengere: anava ande but chhiba, markipen kana si o zivutro vaj o luludi otrávitorno, periculose speciji save si sar lende, fotografie le licencenca thaj linkuri ke glasura anda xeno-canto. Si lesa pansh ando-ghera startutne pachete, but 71 speciji (Romania: 19 luludja thaj ciuperke, 17 chiriklya thaj 15 sisavtura; Bulgaria thaj Moldova: o ekh-ekh 10 isto xarne-sprashime speciji, sar skeleturi). Sa o ando-ghero pachet si ciornă vaj skeleto: o anava thaj o notiji sas lekhle ek AI asistentosa thaj dikhle-pe numa ando kotor, khonik biolog, miculog vaj manush kai vorbil-pe-e chhib na dikhlas len, thaj nai len ni fotografie ni linkuri ke glasura. I patrin ni resel khanchi thaj nai ghid anda dromo: o semnu «Na si markime sar otrávitorno» khonikhar na vakjarel kai si sigurno te xas vaj te pes-tangas. I aplikatsia VietAR nashti anel andre akala pachete akana.

## So kerel

- «Dikh» («Browse»): zgjedh ek pachet, rodel pala ek anav ande ceste chhib vaj pala o latinsko anav (bare lilje thaj akcentura na si-len importantsa), filtrul pala grupa thaj pala o semnu kana si otrávitorno, thaj putrel ek speciji: lako anava (ande chhib la patrinake, le englezikane sar rezerva), o semnu kana si otrávitorno thaj i nota palal otrava, notiji, o izvoro, le speciji save si sar lende (saki si link), fotografie thaj linkuri ke glasura. Ek lolo sigurantsako kuti ristol dikhlo pe sako tab thaj phenel so nai i patrin.
- «Pachete» («Packs»): le ando-ghere pachete thaj kala save anes andre (nakh-ke JSON vaj zgjedh ek fisho; maximum 12 ande-ek-data), sako lesa regiuni, versia, licenca, autorurya, ek chacho semnu le stareskoro («Skeleto», «Ciornă», «Dikhlo») thaj but pala grupe; delo-tele ceste pachet vaj nashav kala save anes andre. Ek pachet dikhel-pe sa-sa angla te del-pe: te si calo-ceste ghalo, khanchi na anel-pe andre thaj dikhes so si te thol-pe thik.
- «Ker» («Create»): ker ek pachet vaj ek shkola, ek klub le prirodako vaj ek regiuni: pherde o pachet, thov speciji ek-pe-ek (maximum 400), phandel le speciji save si sar lende pe duj rjatura, dikh o pachet le isto regulenca sar o repozitoro thaj delo-tele o fisho. I ciornă del-pe ando akava browseri sar-kames buti. Ek pachet kerdo kathe ni markil-pe katar-dikhlo; i fotografie thaj o glasura thon-pe prik o JSON le speciaki.
- «Ghid» («Guide»): sar te xasnol i patrin, thaj ek misal anda ek speciji fotografiasa thaj glasosa.
- Formato: ek JSON fisho pala speciji ando `data/species/`, ek manifesto pala pachet ando `data/packs/`, kerde ande kompleto pachete (formato `vietar-pack`) ando `data/dist/`; sikavde ando `schema.json` thaj `pack.schema.json` thaj iklarde ando `docs/pack-format.md`.
- Instrumentura le kontribuitorenge: `scripts/pack.mjs` (kerel pachete thaj phagel ek delo-tele pachet ande fishi), `scripts/validate.py`, `scripts/optimize.py` (ek fotografia ande WebP maximum 640 px, bi metadate), `scripts/check_licences.mjs` (licence le fotografienge, online le `--online`). I interfaca si ande ochto chhiba thaj kerel buti klavieratar thaj ekran-citimasa.
- Instalil-pe sar aplikatsia thaj si offline palal o paluno dikhlo kana del-pe prik HTTPS (ek service worker rakhel i patrin; khanchi aver na rakhel-pe vaj na bichhalel-pe). Putrdo anda ek delo-tele fisho kerel buti isto, bi instalarimasko.

## Sar kerel buti

- Ek fisho le speciaki thaj ek manifesto (i lista le id-nengi le speciengere thaj lengo numaro) ginjon ek kompleto pachet: `node scripts/pack.mjs` lekhel les ando `data/dist/<id>.json`. I patrin ingerel andre o `data/dist/`, avke so dikhes si chachipnasa so delo-tele.
- O `schema.json` thaj o `pack.schema.json` sikaven le fishen; o `scripts/validate.py` lel len thaj le regulen save ek schema na dumo te phenel: o anav le fishesko, o id thaj o latinsko anav si-ekhe, i grupa lel pe le kraljutsiya, le luludja thaj le ciuperke phenen te si otrávitorne, ek otrávitorno speciji si-les nota palal otrava, le speciji save si sar lende sikaven ek-pe-aver, le fotografie ristol-pe tele 3 MB, ek dikhlo pachet phenel ko dikhlas thaj kana. O `src/engine.mjs` lel le isto regulen ande patrin; le testuri ekhetanen le duen.
- Sigurno katar kerdipen: o lekhipen anda ek pachet sikavel-pe sakodata sar lekhipen, nikana sar HTML; le linkuri putren numa adrese `https://`; i patrin ni kerel khonik mrezhako cerdipen (le fotografie si ingerde andre, o glasura si linkuri save putren xeno-canto.org ande nevi tab); ek pachet anlo andre thaj i garuvdi stare dikhen-pe pale kana zhal-pe i patrin, avke ek phagado vaj dushmanikano ristol-pe, na patyal-pe.
- O `src/ui.js`, `src/i18n.mjs` thaj `src/app.css` si i interfaca; o `scripts/build.mjs` kerel o korkoro `index.html` anda `src/` thaj ingerel andre le pachete anda `data/dist/`; o `node scripts/build.mjs --check` na kerel-pe kana i patrin si purani.
- Testuri: `npm test` (o motoro, paritetosko validatoris, scripturi, dikhipen le licencengo, optimizatori le fotografiengo, dokumentatsia) thaj browser testuri ando hub (ochto chhiba, ajutipnasko-asaripen, dushmanikane importuri, limiti, pherdo garuvdo). Te kes buti trebul Node.js 24 vaj neviko thaj Python 3 le `jsonschema` (Pillow numa pala optimizatori le fotografiengo); i patrin korkoro trebul ek browseri save zhanel ES2017.
- O `manifest.webmanifest`, `sw.js` thaj le ikoni kerde si katar `node scripts/build.mjs` prik o ekhetano kit (`pwa` ando `src/app.json`); o `--check` dikhel-le te; thaj o `npm test` dikhel te o manifesto, i versia le service worker thaj o CSP si-ekhe la patrinasa.

## Chache limiti

- Le ando-ghere pachete si ciorne: o anava thaj o notiji sas lekhle ek AI asistentosa anda generalo djanipen thaj dikhle-pe numa ando kotor pe publike patrin. Khonik biolog, miculog vaj manush kai vorbil-pe-e chhib na dikhlas len. O bulgarikano thaj o moldavikano pachet si skeleturi anda 10 speciji o ekh-ekh.
- «Na si markime sar otrávitorno» phenel numa kai khonik na markisardas i speciji sar otrávitorno ando akava pachet. Nikana nai ek phenipen kai ek lulugi vaj ciuperka si xabeskiri vaj sigurni, thaj le pachete na sikaven sar te alosardes le speciji save si sar lende. Nikana na xa ek phuvjaki lulugi vaj ciuperka pala akaya patrin.
- Le ando-ghere pachete ni-len fotografie ni linkuri ke glasura, kaj le licence thaj le numera le zapisenge na sas te dikhen-pe offline. O formato dikhel o duj, autoros, licenca thaj izvoro.
- Le pachete anle andre kathe garuvon-pe numa ando akava browseri; te chindes le datele le saitosko, nashavel len. Delo-tele kala save si-tut but.
- I aplikatsia VietAR nashti anel andre akala pachete akana. Akana le pachete citin-pe thaj dikhen-pe pe akaya patrin thaj le scripturenca ando repozitoro.
- O targumi le interfacako sas kerde mashinaha thaj ni dikhle len manush kai vorbin-pe-e chhib. O anava le speciengere thaj o notiji sikaven-pe ande chhib le pachetosko, le englezikane sar rezerva.

## Ker buti ande 5 minute

1. Ker fork le akale repozitoresko.
2. Ker vaj baredar ek pachet: pe patrin kam o tab «Create» thaj delo-tele o fisho, vaj lekh le fishen `data/species/<latin-name>.json` vas-ke (dikh `docs/pack-format.md`).
3. Ker ek delo-tele pachet ande fishi le `node scripts/pack.mjs --split vietar-pack-<id>.json`, vaj lekh le neve id-ya le speciengere ando manifesto le pachetosko ando `data/packs/`.
4. Chal `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` thaj `node scripts/build.mjs`.
5. Putr ek pull request — le kontribuitsie le datenge ni mangen programarimos. Del ek izvoro pala sako anav, nota thaj semnu kana si otrávitorno, thaj nikana korkoro na markisar ek pachet sar dikhlo (dikh `docs/review-guide.md`).

## Lashe angluni buti

Dikh `ISSUES_GOOD_FIRST.md` pala gata buti.

## Licenca

Kodo: MIT. Datele: sako pachet phenel peski licenca (CC0-1.0, CC-BY-4.0 vaj CC-BY-SA-4.0); le ando-ghere pachete si CC0-1.0. Le fotografie thaj o glasura rakhen peski licenca: sako phenel pesko autoros, licenca thaj izvoro. Kontribuime date: phen lengo izvoro; si pushle prik i licenca le pachetosko ka save ekhetanon.

## Ajutor

Te si akava proekto xasnaripnasko, ashal te [kinesa mange ek kafe](https://buymeacoffee.com/echo.of.the.strings).

## Kontribuitorurya

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Thov tut korkoro le `@all-contributors please add @you for data` ando pull request.
