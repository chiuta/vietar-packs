# VietAR Packs

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versiya: 0.2.1 · Soñki yañartma: 2026-11-22

🌐 https://vietar-packs.chiuta.ro

> VietAR içün bölgeviy tür paketleri: yerli yabanıy hayatnıñ ve ösümliklerniñ adları, fotoğrafları ve sesleri.

Trade-free: közetüv yoq, reklama yoq, hesap yoq, oflayn çalışa.

## Vaziyet

Alfa, qullanuvğa yaraqlı: yekâne `index.html` bölgeviy tür paketlerine baqa, olarnı ögüne ala, teşkerá ve yarata: bir qaç tilde adlar, zeherlilik işareti, tehlikeli beñzer türler, lisenziyalı fotoğraflar ve xeno-canto seslerine bağlantılar. İçinde cemi 71 türlü beş ögüne qurulğan başlanğıç paketi bar (Romaniya: 19 ösümlik ve mantar, 17 quş ve 15 sütemizgen; Bulğaristan ve Moldova: er biri aynı 10 keñ yayılğan tür, iskelet olaraq). Er ögüne qurulğan paket taslaq yaki iskelettir: adlar ve notlar bir AI yardımcı ile yazıldı ve ancaq qısmen teşkerildi, hiç bir biolog, mikolog yaki ana tilini bilgen kişi olarnı közden keçirmedi ve olarda daa fotoğraf yaki ses bağlantıları yoq. Sayfa hiç bir şeyni belgilemey ve saha rehberi degil: «Zeherli olaraq belgilenmedi» yazısı asla yemek yaki toqunmaq içün emin demek degildir. VietAR ilovası bu paketlerni daa ögüne ala bilmey.

## Ne yapa

- «Baq» («Browse»): paket sayla, er hangi tilde bir ad ile yaki latin adı ile qıdır (büyük arifler ve aksentler ehemiyetsiz), grup ve zeherlilik işareti boyunca süz ve bir türni aç: onıñ adları (sayfanıñ tilinde, yedek olaraq inglizce), zeherlilik işareti ve zeherlilik notu, notlar, menba, onıñ ile sıq qarıştırılğan türler (er biri bir bağlantı), fotoğraflar ve ses bağlantıları. Qırmızı bir emniyet qutusı er sekmede körünip qala ve sayfanıñ ne olmağanını ayta.
- «Paketler» («Packs»): ögüne qurulğan paketler ve siz ögüne alğanlar (JSON'nı yapıştırıñ yaki fayl saylañ; bir keçede en çoq 12), er biri öz bölgesi, versiyası, lisenziyası, müelliflerı, dürüst bir vaziyet nişanı («İskelet», «Taslaq», «Közden keçirilgen») ve gruplar boyunca sayılar ile; er hangi paketni indirıñ yaki ögüne alğanlarıñıznı çıqarıñ. Paket qoşulmazdan evel tamamen teşkerile: bir şey yañlış olsa, hiç bir şey ögüne alınmay ve neniñ tüzetilecegini körersiñiz.
- «Yarat» («Create»): mektep sınıfı, tabiat kulübi yaki bölge içün paket yapıñ: paketni toldurıñ, türlerni bir-birler ile qoşuñ (en çoq 400), beñzer türlerni eki yöne bağlañ, paketni repozitoriy ile aynı qaideler boyunca teşkeriñiz ve faylnı indiriñiz. Siz çalışqan vaqıtta taslaq bu brauzerde saqlana. Bu yerde yapılğan paket asla közden keçirilgen olaraq belgilenmey; fotoğraflar ve sesler türniñ JSON'ı vasıtasıle qoşula.
- «Rehber» («Guide»): sayfadan nasıl faydalanmaq kerek, ve fotoğraflı ve sesli bir tür misali.
- Format: `data/species/` içinde er tür içün bir JSON fayl, `data/packs/` içinde er paket içün bir manifest, `data/dist/` içinde tam paketlerge (format `vietar-pack`) yığılğan; `schema.json` ve `pack.schema.json` ile tasvirlengen ve `docs/pack-format.md` içinde añlatılğan.
- Qatılıcılar içün aletler: `scripts/pack.mjs` (paketlerni yığa ve indirilgen paketni faylğa böle), `scripts/validate.py`, `scripts/optimize.py` (fotoğrafnı en çoq 640 px WebP'ge çevire, metaveriler olmadan), `scripts/check_licences.mjs` (fotoğraf lisenziyaları, `--online` ile onlayn). İnterfeys sekiz tilde ve klaviatura ile ve ekran oqucı ile çalışa.
- İlova olaraq qurulmaq mümkün ve HTTPS üstünden berilgende ilk ziyaretten soñ oflayn mevcuttır (service worker sayfanı saqlay; başqa hiç bir şey saqlanmay yaki yiberilmey). İndirilgen faylden açılsa, qurulmasız aynı çalışa.

## Nasıl çalışa

- Bir tür faylı ve bir manifest (tür kimliklerniñ cedveli ve olarnıñ sayısı) tam paket ola: `node scripts/pack.mjs` onı `data/dist/<id>.json` içine yaza. Sayfa `data/dist/`ni içine qoşa, onıñ içün baqqanıñız tam indirgeniñizdir.
- `schema.json` ve `pack.schema.json` fayllarnı tasvirley; `scripts/validate.py` olarnı ve şemanıñ ayta bilmegen qaidelerini qollay: fayl adı, kimlik ve latin adı uyğundır, grup âlemge uyğun, ösümlikler ve mantarlar zeherli olğanını yaki olmağanını aytalar, zeherli türde zeherlilik notu bar, beñzer türler biri-birine işaret etelep, fotoğraflar 3 MB içinde qala, közden keçirilgen paket közden keçirgenni ve tarihni ayta. `src/engine.mjs` aynı qaidelerni sayfada qollay; testler ikisini muqayese ete.
- Quruluşından emin: paketten metin er vaqıt metin olaraq körsetile, asla HTML olaraq degil; bağlantılar ancaq `https://` adreslerini aça; sayfa hiç bir ağ talebi yapmay (fotoğraflar ögüne qurulğan, sesler xeno-canto.org'nı yañı sekmede açqan bağlantılardır); ögüne alınğan paket ve saqlanğan vaziyet sayfa yüklengende tekrar teşkerile, onıñ içün zarar körgen yaki düşmanlıq olğanı reddetile, ışanılmay.
- `src/ui.js`, `src/i18n.mjs` ve `src/app.css` — interfeystir; `scripts/build.mjs` yekâne `index.html`ni `src/` içinden yığa ve `data/dist/` paketlerini içine qoşa; sayfa eskirgende `node scripts/build.mjs --check` muvaffaqiyetsiz ola.
- Testler: `npm test` (motor, validator muvafıqlığı, skriptler, lisenziya teşkerüvçisi, fotoğraf optimizatorı, vesiqalar) ve hubdaki brauzer testleri (sekiz til, erişilebilirlik, düşmanlıq ögüne almalar, limitler, tolu saqlama). İnkişaf içün Node.js 24 yaki daa yañı ve `jsonschema` ile Python 3 kerek (Pillow ancaq fotoğraf optimizatorı içün); sayfanıñ özü ES2017'ni bilgen brauzerni talap ete.
- `manifest.webmanifest`, `sw.js` ve işaretler ortaq kit vasıtasıle `node scripts/build.mjs` tarafından yapıla (`src/app.json` içinde `pwa`); `--check` olarnı da teşkere, ve `npm test` manifestniñ, service worker versiyasınıñ ve CSP'niñ sayfa ile mutabıq olğanını teşkere.

## Dürüst sıñırlar

- Ögüne qurulğan paketler taslaqtır: adlar ve notlar bir AI yardımcı ile umumiy bilgiden yazıldı ve ancaq qısmen açıq sayfalar boyunca teşkerildi. Hiç bir biolog, mikolog yaki ana tilini bilgen kişi olarnı közden keçirmedi. Bulğar ve moldova paketleri er biri 10 türlük iskelettir.
- «Zeherli olaraq belgilenmedi» ancaq bu pakette hiç kimse türni zeherli olaraq belgilemegenini añlata. Bu hiç bir vaqıt ösümlik yaki mantarnıñ yenilir yaki emin olğanı aqqında bir beyanat degil, ve paketler beñzer türlerni nasıl ayırmaq kerekligini oyretmey. Bu sayfa sebebinden hiç bir vaqıt yabanıy ösümlik yaki mantar yemeñiz.
- Ögüne qurulğan paketlerde fotoğraf ve ses bağlantıları yoq, çünki lisenziyalar ve yazı numaraları oflayn teşkerilip olmadı. Format ekisini de destekley, müellif, lisenziya ve menba ile.
- Bu yerde ögüne alınğan paketler ancaq bu brauzerde saqlana; sayt malümatını temizlemek olarnı çıqara. Siz içün ehemiyetli olğanlarnı indiriñiz.
- VietAR ilovası bu paketlerni daa ögüne ala bilmey. Şimdilik paketler bu sayfada ve repozitoriydeki skriptler ile oqula ve teşkerile.
- İnterfeys tercimeleri maşina tarafından yazıldı ve ana tilini bilgen kişiler tarafından közden keçirilmedi. Tür adları ve notlar paketniñ tilinde körüne, yedek olaraq inglizce.

## 5 daqiqada qatılıñ

1. Bu repozitoriyni fork yapıñ.
2. Paket yapıñ yaki kenişletiñ: sayfada «Create» sekmesini qullanıñ ve faylnı indiriñ, yaki `data/species/<latin-name>.json` fayllarnı qolnen yazıñ (qarañ `docs/pack-format.md`).
3. İndirilgen paketni `node scripts/pack.mjs --split vietar-pack-<id>.json` ile fayllarğa çeviriñ, yaki yañı tür kimliklerini `data/packs/` içindeki paketniñ manifestine yazıñ.
4. `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` ve `node scripts/build.mjs` komandalarını işletiñ.
5. Pull request açıñ — malümat qatqıları programmalama talap etmey. Er ad, not ve zeherlilik işareti içün menba kösteriñ ve paketni hiç bir vaqıt öz-özüñiz közden keçirilgen olaraq belgilemeñ (qarañ `docs/review-guide.md`).

## Yahşı ilk işler

Azır işler içün `ISSUES_GOOD_FIRST.md` faylına qarañ.

## Lisenziya

Kod: MIT. Malümat: er paket öz lisenziyasını köstere (CC0-1.0, CC-BY-4.0 yaki CC-BY-SA-4.0); ögüne qurulğan paketler CC0-1.0. Fotoğraflar ve sesler öz lisenziyalarını saqlay: er biri müellifini, lisenziyasını ve menbasını köstere. Qatılğan malümat: menbasını kösteriñ; qoşulğan paketniñ lisenziyası altında yayımlana.

## Destek

Bu proyekt faydalı olsa, [maña bir qave alıp bere bilesiñiz](https://buymeacoffee.com/echo.of.the.strings).

## Qatılıcılar

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pull request'iñizde `@all-contributors please add @you for data` yazıp özüñizni qoşuñ.
