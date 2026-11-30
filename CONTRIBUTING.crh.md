# İştirak — VietAR Packs

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · **Qırımtatarca** · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versiya: 0.2.1 · Soñki yañılanuv: 2026-11-20

1. Bu depositoriyni fork et.
2. Paket yarat yaki kenişlet: saifede “Create” sekmesini qullan ve dosyeni yükle, yaki `data/species/<latin-name>.json` dosyelerini qol ile yaz (`docs/pack-format.md`'ge baq).
3. Yüklengen paketni `node scripts/pack.mjs --split vietar-pack-<id>.json` ile dosyelerge çevir, yaki yañı tür id'lerini `data/packs/` içindeki paketniñ manifestinde sana.
4. `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` ve `node scripts/build.mjs` çalıştır.
5. Pull request aç — malümat iştiraki kodlamağa muhtac degil. Er ad, not ve zeherli işaret içün çeşme ber, ve paketni aslâ özüñ reviewed olaraq işaretleme (`docs/review-guide.md`'ge baq).

## Qaideler

- Bir tür = `data/species/` içinde öz id'si ile adlanğan bir dosye (latin adı kiçik ariflerle ve tireler ile).
- Daima bir çeşme keltir.
- Yalıñız qanunen paylaşqanıñıznı iştirak ettiriñiz (köçürilgen avtor aqqı bar metin yoq).
- Meraametli ol: Code of Conduct'ke baq.

## Tür ve paket qoşmaq

1. Qullanabilgeniñ çeşmeden başla: öz bilgiñ ve közetüvleriñ, yaki lisenziyası tekrar qullanuvğa ruhsat bergen açıq saifeler (adresni ve tarihnı yaz). Lisenziya ruhsat bermese, saha qılavuzlarından, ilâvelerden yaki veb saifelerden metin köçürme: notnı öz sözleriñ ile yaz ve bunı `source` içinde ayt.
2. Adnı yalıñız bilgeniñ yaki ana tilli konuşuvcı yaki ışanılır lüğat ile tekşere bilgeniñ tilde yaz. İngilizce mecburiy; saife evel oqıycınıñ tilini, soñra yedek olaraq ingilizceni köstere.
3. Ösümlikler ve mantarlar içün `toxic` mecburiy. Türniñ er hangi qısmı zeherli olğanı belli olsa `true` yaz, ve tehlikeniñ ne olğanını ayttıran zeherlilik notunı yaz. `false` yalıñız bu yerde kimse türni zeherli olaraq işaretlemegenini añlata: o aslâ yeyilebilir demek degil. Şübe olsa, `false` yazmazdan evel yerli bir uzmandan sora.
4. Tehlikeli beñzer çiftni er eki türde sana, “Yapraqlar bir-biri ile qarıştırıla bile; olarnı qarıştırmaq ağır zeherlenmelerge sebep olğan” kibi ihtar notu ile. Olarnıñ qarıştırılğanını ayt, aslâ olarnı nasıl ayırmaqnı degil: yañlış ima öldürebile.
5. Fotolar: öz fotoñ, kamu malı yaki `docs/pack-format.md` içinde sanalğan lisenziya ile, er biri müellifi, lisenziyası ve çeşmesine bağlantı ile; olarnı `python3 scripts/optimize.py` ile qısqart (WebP, en çoq 640 px, yer malümatsız) ve Wikimedia Commons fotolarını `node scripts/check_licences.mjs --online` ile tekşer. Sesler: yalıñız tıñlağanıñ xeno-canto.org bağlantıları, yazuvcı ve lisenziya ile.
6. Yañı paket `draft` (yaki yalıñız formatnı köstergende `skeleton`) ola. Yalıñız er türni tekşergen bir tekşerici `reviewed` qoy bile, öz adı ve tarihı ile: `docs/review-guide.md`'ge baq.
7. Daa çoq: `docs/contributor-guide.md` (komandalar, dosyeler, tekşerüvler), `docs/school-class-guide.md` (sınıf yaki kulüp paket yasay) ve `docs/pack-format.md` (er saa ve çek).
