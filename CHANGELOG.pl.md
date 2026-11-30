# Dziennik zmian

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · **Polski** · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Dodano
- `scripts/check_licences.mjs --api URL`: inny punkt końcowy MediaWiki zamiast Commons; test CLI „brak sieci" używa teraz zamkniętego portu lokalnego, więc nie zależy już od tego, czy maszyna ma (lub nie ma) dostępu do internetu.

### Zmieniono
- fff-kit 1.8.1: gdy przeglądarka blokuje pamięć lub jej nie ma (`localStorage`/`sessionStorage` zgłaszają błąd lub nie istnieją), strona startuje teraz z tymczasową pamięcią w RAM zamiast się zatrzymać; dane nie są zachowywane po zamknięciu strony.
- fff-kit 1.8.1: przewodnik powiększający małe kontrolki do 44 px mierzy teraz także szerokość treści strony i elementu nadrzędnego, więc rząd przycisków nie może już wyjść poza ekran (grupa pozostaje nietknięta, gdy powiększenie uczyniłoby ją zbyt szeroką).

## [0.2.0] - 2026-11-17

### Dodano
- Strona: karty „Przeglądaj", „Paczki", „Twórz" i „Przewodnik" w ośmiu językach, z czerwonym polem bezpieczeństwa widocznym na każdej karcie, skrótami klawiszowymi i obsługą czytników ekranu.
- Przeglądarka: wyszukiwanie w dowolnym języku (wielkie litery i akcenty ignorowane), filtry według grupy i flagi toksyczności, strony gatunków z nazwami, flagą toksyczności i notatką, notatki, źródło, gatunki podobne (jako linki), zdjęcia i linki do dźwięków; „Nie oznaczono jako toksyczny" nigdy nie jest pokazywane na zielono i zawsze niesie ostrzeżenie.
- Paczki: import (wklejenie lub plik, sprawdzany w całości przed dodaniem czegokolwiek), pobieranie, usuwanie i zastępowanie według identyfikatora; liczby według grup; uczciwe odznaki stanu („Szkielet", „Szkic", „Zrecenzowane") z wyjaśnieniem, co każda oznacza.
- Kreator: formularz paczki, formularz gatunku z nazwami w kilku językach, flagą toksyczności i notatkami, linki do gatunków podobnych w obu kierunkach, edytor JSON dla zdjęć i dźwięków, sprawdzanie, pobieranie i szkic zachowywany w przeglądarce (z ostrzeżeniem, gdy przeglądarka nie ma miejsca).
- Format paczki: `schema.json` (gatunek), `pack.schema.json` (manifest), zbudowane paczki w `data/dist/` (format `vietar-pack`, wersja 1) i `data/dist/example.json` jako przykład formatu.
- Pięć wbudowanych paczek startowych z 71 gatunkami: Rumunia (19 roślin i grzybów, 17 ptaków, 15 ssaków) oraz szkielety dla Bułgarii i Mołdawii (po tych samych 10 gatunków); szkice napisane z asystentem AI i sprawdzone tylko częściowo, bez zdjęć i bez linków do dźwięków.
- `scripts/pack.mjs` (budowanie, `--check`, `--split`), `scripts/validate.py` (te same reguły co strona, dla każdego pliku i każdej zbudowanej paczki), `scripts/optimize.py` (zdjęcia) i `scripts/check_licences.mjs` (licencja i autor zdjęć; `--online` pyta Wikimedia Commons).
- Przewodniki po angielsku i rumuńsku: `docs/pack-format.md`, `docs/school-class-guide.md`, `docs/contributor-guide.md` i `docs/review-guide.md`.
- `src/` i `scripts/build.mjs`: pojedynczy `index.html` jest teraz budowany ze źródeł z osadzonymi paczkami z `data/dist/`, a `--check` go weryfikuje.
- Testy: `npm test` i testy przeglądarkowe w hubie.
- ISSUES_GOOD_FIRST i CODE_OF_CONDUCT przetłumaczone na wszystkie osiem języków.
- README po angielsku, rumuńsku, francusku, włosku, hiszpańsku, portugalsku, niemiecku i węgiersku: sekcje stanu i planowanego zakresu (wywiedzione z `ISSUES_GOOD_FIRST.md`).
- Możliwość instalacji (PWA): `manifest.webmanifest`, `sw.js` i ikony wygenerowane przez wspólny zestaw (`fff-kit/pwa`); strona działa offline po pierwszej wizycie przez HTTPS.

### Zmieniono
- Workflow działa na Ubuntu 26.04 i Node.js 26 oraz uruchamia sprawdzenie paczek, walidator, testy i sprawdzenie budowy.
- Dane są teraz jednym plikiem na gatunek i jednym manifestem na paczkę (`data/species/`, `data/packs/`), budowanymi do `data/dist/`; `data/species/example.json` zastąpiono przez `data/dist/example.json`, a wraz z tym zmieniły się `scripts/validate.py`, kroki w README i szablony.
- Lista „dobrych pierwszych zadań" zawiera teraz to, co jeszcze zostało do zrobienia (więcej gatunków, przegląd ekspertów, zdjęcia, dźwięki, tłumaczenia); specyfikacja formatu, pole gatunków podobnych, optymalizator zdjęć, sprawdzanie licencji i przewodnik dla klasy szkolnej, które wcześniej wymieniała, już istnieją.

## [0.1.0] - 2026-11-13

### Dodano
- Początkowy szkielet: struktura, schemat danych lub pierwsze przykłady, przewodniki dla współtwórców w ośmiu językach.
