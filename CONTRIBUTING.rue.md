# Прінос — VietAR Packs

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · **Русиньскый язык** · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версія: 0.2.1 · Остатня актуалізація: 2026-11-20

1. Зробте fork того репозиторію.
2. Зробте або розшырте пакет: на сторінці хасновайте картку „Create“ і звантажте датотеку, або напишіте рукамі датотекы `data/species/<latin-name>.json` (видзте `docs/pack-format.md`).
3. Переробте звантажены пакет на датотекы з `node scripts/pack.mjs --split vietar-pack-<id>.json`, або выпішіте id нових видів до маніфеста пакета у `data/packs/`.
4. Пустіть `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` і `node scripts/build.mjs`.
5. Отворте pull request — прінос даных не потребує кодованя. Наведьте жрідло про кажде мено, замітку і познаку токсічности, і николи сами не означуйте пакет як переглядненый (видзте `docs/review-guide.md`).

## Правила

- Єден вид = єдна датотека у `data/species/`, названа по свойім id (латінске мено малыма буквами з дефісами).
- Все наведьте жрідло.
- Присперавайте лем матеріал, котры можете правно ділити (ніч скопірованого текст под авторскым правом).
- Будьте добры: видзте Кодекс поведіня.

## Додаваня видів і пакетів

1. Початьте з жрідла, котре можете хасновати: ваше властне знаня і спостереженя, або публічны сторінкы, чія ліценція дозвоює реюз (запишіте адресу і датум). Не копіруйте текст з атласів, апликацій або веб-сторінок, кідь ліценція не дозвоює: напишіте замітку власныма словами і повійте то у `source`.
2. Мено пишіте лем у языку, котры знате або можете провірити з рідным ґоворячім або певным словніком. Англійскій є потребный; сторінка указує найперше язык чітателя, а англійскій як запас.
3. Про росливины і ґрибы є `toxic` потребне. Напишіте `true`, кідь ся знате, же кажда часть вида є юдова, і напишіте замітку о токсічности, котра повіда, яка є небезпека. `false` значі лем тото, же нихто тот вид ту не означів як токсічный: николи не значі, же є їдзчый. Кідь сомнівате, спытайте ся місцевого експерта, перше як напішете `false`.
4. Небезпечну двойку подобных видів выпішіте на обидвох видах, зо ґрожачов замітков як „The leaves can be mistaken for each other; confusing them has caused serious poisonings“. Повійте, же ся міняют, николи як ся розликують: злый совіт може забити.
5. Фотоґрафії: ваші властны, публічнодоменны або з ліценціов выпісаном у `docs/pack-format.md`, кажда зо свойім автором, ліценціов і одказом на жрідло; зменшіте їх з `python3 scripts/optimize.py` (WebP, найвеце 640 px, без даных о місцю) і провірте фотоґрафії з Wikimedia Commons з `node scripts/check_licences.mjs --online`. Звукы: лем одказы на xeno-canto.org, котры сте слухали, зо записовачом і ліценціов.
6. Новый пакет є `draft` (або `skeleton`, кідь лем указує формат). Лем рецензент, котры провірив кажды вид, може наставити `reviewed`, зо свойім меном і датумом: видзте `docs/review-guide.md`.
7. Вецей: `docs/contributor-guide.md` (команды, датотекы, провіркы), `docs/school-class-guide.md` (класа або клуб зробя пакет) і `docs/pack-format.md` (кажде поле і ліміт).
