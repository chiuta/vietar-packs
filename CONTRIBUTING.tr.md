# Katkıda bulunma — VietAR Packs

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · **Türkçe** · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Sürüm: 0.2.1 · Son güncelleme: 2026-11-20

1. Bu depoyu çatallayın (fork).
2. Bir paket yapın ya da genişletin: sayfada “Create” sekmesini kullanın ve dosyayı indirin ya da `data/species/<latin-name>.json` dosyalarını elle yazın (bkz. `docs/pack-format.md`).
3. İndirilmiş bir paketi `node scripts/pack.mjs --split vietar-pack-<id>.json` ile dosyalara dönüştürün ya da yeni tür kimliklerini `data/packs/` içindeki paketin bildirimine listeleyin.
4. `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` ve `node scripts/build.mjs` çalıştırın.
5. Bir çekme isteği (pull request) açın — veri katkıları kodlama gerektirmez. Her ad, not ve zehirli işareti için bir kaynak verin ve bir paketi asla kendiniz gözden geçirilmiş olarak işaretlemeyin (bkz. `docs/review-guide.md`).

## Kurallar

- Bir tür = `data/species/` içinde, kimliğinin (küçük harfli, tireli Latince ad) adını taşıyan bir dosya.
- Her zaman bir kaynak belirtin.
- Yalnızca yasal olarak paylaşabileceğiniz malzemeyi katkı olarak verin (telif hakkı korumalı metin kopyalamayın).
- Nazik olun: Davranış Kuralları'na bakın.

## Tür ve paket ekleme

1. Kullanabileceğiniz bir kaynakla başlayın: kendi bilginiz ve gözlemleriniz ya da lisansı yeniden kullanıma izin veren herkese açık sayfalar (adresi ve tarihi not edin). Lisans izin vermedikçe saha rehberlerinden, uygulamalardan ya da web sitelerinden metin kopyalamayın: notu kendi sözlerinizle yazın ve bunu `source` içinde belirtin.
2. Bir adı yalnızca bildiğiniz ya da ana dili konuşan biriyle ya da güvenilir bir sözlükle denetleyebildiğiniz bir dilde yazın. İngilizce zorunludur; sayfa önce okuyucunun dilini, yedek olarak İngilizceyi gösterir.
3. Bitkiler ve mantarlar için `toxic` zorunludur. Türün herhangi bir bölümünün zehirli olduğu biliniyorsa `true` deyin ve tehlikenin ne olduğunu söyleyen bir zehirlilik notu yazın. `false` yalnızca kimsenin türü burada zehirli olarak işaretlemediği anlamına gelir: asla yenebilir anlamına gelmez. Kuşkuda kalırsanız `false` yazmadan önce yerel bir uzmana sorun.
4. Tehlikeli bir benzer tür çiftini her iki türde de listeleyin; “Yapraklar birbiriyle karıştırılabilir; bunları karıştırmak ciddi zehirlenmelere yol açmıştır” gibi bir uyarı notuyla. Karıştırıldıklarını söyleyin, nasıl ayırt edileceklerini asla söylemeyin: yanlış bir ipucu öldürebilir.
5. Fotoğraflar: kendi fotoğraflarınız, kamu malı ya da `docs/pack-format.md` içinde listelenen bir lisansla olanlar; her biri yazarı, lisansı ve kaynağına bir bağlantıyla; onları `python3 scripts/optimize.py` ile küçültün (WebP, en fazla 640 px, konum verisi yok) ve Wikimedia Commons fotoğraflarını `node scripts/check_licences.mjs --online` ile denetleyin. Sesler: yalnızca dinlediğiniz xeno-canto.org bağlantıları, kaydeden kişi ve lisansla birlikte.
6. Yeni bir paket `draft` (ya da yalnızca biçimi gösteriyorsa `skeleton`) olur. Yalnızca her türü denetlemiş bir gözden geçirici, adı ve tarihiyle `reviewed` olarak ayarlayabilir: bkz. `docs/review-guide.md`.
7. Daha fazlası: `docs/contributor-guide.md` (komutlar, dosyalar, denetimler), `docs/school-class-guide.md` (bir sınıf ya da kulüp bir paket yapar) ve `docs/pack-format.md` (her alan ve sınır).
