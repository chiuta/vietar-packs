# Współtworzenie — VietAR Packs

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · **Polski** · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Wersja: 0.2.1 · Ostatnia aktualizacja: 2026-11-20

1. Zrób fork tego repozytorium.
2. Utwórz lub rozszerz paczkę: na stronie użyj karty „Twórz" i pobierz plik albo napisz ręcznie pliki `data/species/<latin-name>.json` (zob. `docs/pack-format.md`).
3. Zamień pobraną paczkę na pliki za pomocą `node scripts/pack.mjs --split vietar-pack-<id>.json` albo wypisz identyfikatory nowych gatunków w manifeście paczki w `data/packs/`.
4. Uruchom `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` i `node scripts/build.mjs`.
5. Otwórz pull request — wkład w dane nie wymaga programowania. Podaj źródło dla każdej nazwy, notatki i flagi toksyczności i nigdy nie oznaczaj paczki jako zrecenzowanej sam (zob. `docs/review-guide.md`).

## Zasady

- Jeden gatunek = jeden plik w `data/species/`, nazwany od jego identyfikatora (łacińska nazwa małymi literami z łącznikami).
- Zawsze podawaj źródło.
- Wnoś tylko materiał, którym wolno Ci legalnie się dzielić (żadnego kopiowanego tekstu chronionego prawem autorskim).
- Bądź uprzejmy: zob. Kodeks postępowania.

## Dodawanie gatunków i paczek

1. Zacznij od źródła, z którego wolno Ci korzystać: własnej wiedzy i obserwacji lub publicznych stron, których licencja pozwala na ponowne użycie (zapisz adres i datę). Nie kopiuj tekstu z atlasów, aplikacji ani stron WWW, chyba że pozwala na to licencja: napisz notatkę własnymi słowami i powiedz o tym w `source`.
2. Wpisz nazwę tylko w języku, który znasz lub który możesz sprawdzić z rodzimym użytkownikiem języka albo w wiarygodnym słowniku. Angielski jest wymagany; strona pokazuje najpierw język czytelnika, a angielski jako zapasowy.
3. Dla roślin i grzybów `toxic` jest wymagane. Wpisz `true`, gdy jakakolwiek część gatunku jest znana jako trująca, i napisz notatkę o toksyczności mówiącą, na czym polega zagrożenie. `false` oznacza tylko, że nikt nie oznaczył tu gatunku jako toksycznego: nigdy nie oznacza, że jest jadalny. W razie wątpliwości zapytaj lokalnego eksperta, zanim wpiszesz `false`.
4. Niebezpieczną parę gatunków podobnych wymień przy obu gatunkach, z notatką ostrzegawczą, taką jak „Liście można ze sobą pomylić; pomylenie ich spowodowało poważne zatrucia". Napisz, że są mylone, nigdy jak je odróżnić: błędna wskazówka może zabić.
5. Zdjęcia: własne, z domeny publicznej lub z licencją wymienioną w `docs/pack-format.md`, każde z autorem, licencją i linkiem do źródła; zmniejsz je za pomocą `python3 scripts/optimize.py` (WebP, najwyżej 640 px, bez danych o lokalizacji) i sprawdź zdjęcia z Wikimedia Commons za pomocą `node scripts/check_licences.mjs --online`. Dźwięki: tylko linki do xeno-canto.org, których wysłuchałeś, z nagrywającym i licencją.
6. Nowa paczka to `draft` (lub `skeleton`, gdy pokazuje tylko format). Tylko recenzent, który sprawdził każdy gatunek, może ustawić `reviewed`, ze swoim imieniem i nazwiskiem oraz datą: zob. `docs/review-guide.md`.
7. Więcej: `docs/contributor-guide.md` (polecenia, pliki, kontrole), `docs/school-class-guide.md` (klasa lub koło tworzy paczkę) i `docs/pack-format.md` (każde pole i limit).
