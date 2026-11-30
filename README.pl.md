# VietAR Packs

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Wersja: 0.2.1 · Ostatnia aktualizacja: 22 listopada 2026

🌐 https://vietar-packs.chiuta.ro

> Regionalne pakiety gatunków dla VietAR: nazwy, zdjęcia i dźwięki lokalnych dzikich zwierząt i roślin.

Bez handlu: bez śledzenia, bez reklam, bez kont, działa offline.

## Stan

Alfa, nadająca się do użytku: pojedynczy plik `index.html` przegląda, importuje, sprawdza i tworzy regionalne pakiety gatunków: nazwy w kilku językach, oznaczenie toksyczności, niebezpieczne gatunki podobne, zdjęcia z licencjami i odnośniki do dźwięków z xeno-canto. Zawiera pięć wbudowanych pakietów startowych z łącznie 71 gatunkami (Rumunia: 19 roślin i grzybów, 17 ptaków i 15 ssaków; Bułgaria i Mołdawia: po tych samych 10 szeroko rozpowszechnionych gatunkach, jako szkielety). Każdy wbudowany pakiet jest wersją roboczą lub szkieletem: nazwy i uwagi napisano z pomocą asystenta AI i sprawdzono tylko częściowo, żaden biolog, mykolog ani native speaker ich nie zrecenzował, a zdjęć i odnośników do dźwięków jeszcze w nich nie ma. Strona niczego nie identyfikuje i nie jest przewodnikiem terenowym: etykieta „Nie oznaczono jako toksyczny” nigdy nie oznacza, że jest bezpieczne do jedzenia lub dotykania. Aplikacja VietAR nie potrafi jeszcze importować tych pakietów.

## Co robi

- „Przeglądaj”: wybierz pakiet, szukaj po nazwie w dowolnym języku lub po nazwie łacińskiej (wielkie litery i znaki diakrytyczne nie mają znaczenia), filtruj według grupy i oznaczenia toksyczności, i otwórz gatunek: jego nazwy (w języku strony, z angielskim jako zapasowym), oznaczenie toksyczności i uwagę o toksyczności, uwagi, źródło, gatunki, z którymi bywa często mylony (każdy jest odnośnikiem), zdjęcia i odnośniki do dźwięków. Czerwone pole bezpieczeństwa pozostaje widoczne na każdej karcie i mówi, czym strona nie jest.
- „Pakiety”: pakiety wbudowane i te, które zaimportujesz (wklej JSON lub wybierz plik; najwyżej 12 naraz), każdy z regionem, wersją, licencją, autorami, uczciwą odznaką stanu („Szkielet”, „Wersja robocza”, „Zrecenzowany”) i liczbami według grup; pobierz dowolny pakiet lub usuń te zaimportowane. Pakiet jest sprawdzany w całości, zanim zostanie dodany: jeśli coś jest nie tak, nic nie zostaje zaimportowane i widzisz, co poprawić.
- „Utwórz”: stwórz pakiet dla klasy szkolnej, klubu przyrodniczego lub regionu: wypełnij pakiet, dodawaj gatunki jeden po drugim (do 400), łącz gatunki podobne w obu kierunkach, sprawdź pakiet tymi samymi regułami co w repozytorium i pobierz plik. Wersja robocza jest przechowywana w tej przeglądarce podczas pracy. Pakiet utworzony tutaj nigdy nie jest oznaczony jako zrecenzowany; zdjęcia i dźwięki dodaje się przez JSON gatunku.
- „Przewodnik”: jak korzystać ze strony oraz przykład gatunku ze zdjęciem i dźwiękiem.
- Format: jeden plik JSON na gatunek w `data/species/`, jeden manifest na pakiet w `data/packs/`, budowane w kompletne pakiety (format `vietar-pack`) w `data/dist/`; opisany przez `schema.json` i `pack.schema.json` oraz wyjaśniony w `docs/pack-format.md`.
- Narzędzia dla współtwórców: `scripts/pack.mjs` (buduje pakiety i dzieli pobrany na pliki), `scripts/validate.py`, `scripts/optimize.py` (zdjęcie do WebP o rozmiarze najwyżej 640 px, bez metadanych), `scripts/check_licences.mjs` (licencje zdjęć, online z `--online`). Interfejs jest w ośmiu językach i działa z klawiaturą oraz czytnikiem ekranu.
- Instalowalna jako aplikacja i dostępna offline po pierwszej wizycie, gdy jest serwowana przez HTTPS (service worker przechowuje stronę; nic więcej nie jest zapisywane ani wysyłane). Otwarta z pobranego pliku działa tak samo, bez instalacji.

## Jak to działa

- Plik gatunku i manifest (lista identyfikatorów gatunków i ich liczba) stają się kompletnym pakietem: `node scripts/pack.mjs` zapisuje go w `data/dist/<id>.json`. Strona osadza `data/dist/`, więc to, co przeglądasz, jest dokładnie tym, co pobierasz.
- `schema.json` i `pack.schema.json` opisują pliki; `scripts/validate.py` stosuje je wraz z regułami, których schemat nie potrafi wyrazić: nazwa pliku, identyfikator i nazwa łacińska są zgodne, grupa pasuje do królestwa, rośliny i grzyby podają, czy są toksyczne, gatunek toksyczny ma uwagę o toksyczności, gatunki podobne wskazują na siebie nawzajem, zdjęcia mieszczą się w 3 MB, zrecenzowany pakiet podaje recenzenta i datę. `src/engine.mjs` stosuje te same reguły na stronie; testy je porównują.
- Bezpieczne z założenia: tekst z pakietu jest zawsze pokazywany jako tekst, nigdy jako HTML; odnośniki otwierają tylko adresy `https://`; strona nie wykonuje żadnych żądań sieciowych (zdjęcia są osadzone, dźwięki to odnośniki otwierające xeno-canto.org w nowej karcie); zaimportowany pakiet i zapisany stan są sprawdzane ponownie przy ładowaniu strony, więc uszkodzony lub wrogi jest odrzucany, a nie darzony zaufaniem.
- `src/ui.js`, `src/i18n.mjs` i `src/app.css` to interfejs; `scripts/build.mjs` buduje pojedynczy `index.html` z `src/` i osadza pakiety z `data/dist/`; `node scripts/build.mjs --check` kończy się błędem, gdy strona jest nieaktualna.
- Testy: `npm test` (silnik, zgodność walidatora, skrypty, sprawdzanie licencji, optymalizator zdjęć, dokumentacja) oraz testy w przeglądarce w hubie (osiem języków, dostępność, wrogie importy, limity, pełna pamięć). Rozwój wymaga Node.js 24 lub nowszego i Pythona 3 z `jsonschema` (Pillow tylko dla optymalizatora zdjęć); sama strona wymaga przeglądarki znającej ES2017.
- `manifest.webmanifest`, `sw.js` i ikony są tworzone przez `node scripts/build.mjs` za pomocą wspólnego zestawu (`pwa` w `src/app.json`); `--check` weryfikuje je także, a `npm test` sprawdza, czy manifest, wersja service workera i CSP zgadzają się ze stroną.

## Uczciwe ograniczenia

- Wbudowane pakiety są wersjami roboczymi: nazwy i uwagi napisano z pomocą asystenta AI na podstawie ogólnej wiedzy i sprawdzono tylko częściowo z publicznymi stronami. Żaden biolog, mykolog ani native speaker ich nie zrecenzował. Pakiety bułgarski i mołdawski to szkielety po 10 gatunków.
- „Nie oznaczono jako toksyczny” oznacza tylko, że nikt nie oznaczył gatunku jako toksycznego w tym pakiecie. To nigdy nie jest stwierdzenie, że roślina lub grzyb jest jadalny albo bezpieczny, a pakiety nie uczą, jak odróżniać gatunki podobne. Nigdy nie jedz dzikiej rośliny ani grzyba na podstawie tej strony.
- Wbudowane pakiety nie zawierają zdjęć ani odnośników do dźwięków, ponieważ licencji i numerów nagrań nie dało się zweryfikować offline. Format obsługuje jedno i drugie, z autorem, licencją i źródłem.
- Pakiety zaimportowane tutaj są przechowywane tylko w tej przeglądarce; wyczyszczenie danych witryny je usuwa. Pobierz te, na których ci zależy.
- Aplikacja VietAR nie potrafi jeszcze importować tych pakietów. Na razie pakiety są czytane i sprawdzane na tej stronie oraz skryptami z repozytorium.
- Tłumaczenia interfejsu napisała maszyna i nie zrecenzowali ich native speakerzy. Nazwy gatunków i uwagi pojawiają się w języku pakietu, z angielskim jako zapasowym.

## Wnieś wkład w 5 minut

1. Zrób fork tego repozytorium.
2. Utwórz lub rozszerz pakiet: na stronie użyj karty „Utwórz” i pobierz plik, albo napisz ręcznie pliki `data/species/<latin-name>.json` (zob. `docs/pack-format.md`).
3. Zamień pobrany pakiet na pliki poleceniem `node scripts/pack.mjs --split vietar-pack-<id>.json` albo wypisz identyfikatory nowych gatunków w manifeście pakietu w `data/packs/`.
4. Uruchom `node scripts/pack.mjs`, `python3 scripts/validate.py`, `npm test` i `node scripts/build.mjs`.
5. Otwórz pull request — wkład w postaci danych nie wymaga programowania. Podaj źródło każdej nazwy, uwagi i oznaczenia toksyczności i nigdy sam nie oznaczaj pakietu jako zrecenzowanego (zob. `docs/review-guide.md`).

## Dobre pierwsze zadania

Gotowe zadania znajdziesz w `ISSUES_GOOD_FIRST.md`.

## Licencja

Kod: MIT. Dane: każdy pakiet podaje własną licencję (CC0-1.0, CC-BY-4.0 lub CC-BY-SA-4.0); pakiety wbudowane są na CC0-1.0. Zdjęcia i dźwięki zachowują własne licencje: każde podaje swojego autora, licencję i źródło. Dane wnoszone: podaj ich źródło; są wydawane na licencji pakietu, do którego dołączają.

## Wsparcie

Jeśli ten projekt jest przydatny, możesz [postawić mi kawę](https://buymeacoffee.com/echo.of.the.strings).

## Współtwórcy

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Dodaj siebie poleceniem `@all-contributors please add @you for data` w swoim pull requeście.
