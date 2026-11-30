# Cărți de joc fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.3.3 · **Ostatnia aktualizacja:** 22 listopada 2026

**Status:** stabilny; przegląd z 27.10.2026 uwzględniony (zob. CHANGELOG.md); ujednolicona lokalna gra wieloosobowa jest **planowana**, jeszcze niezaimplementowana · **Offline:** pełny (brak żądań sieciowych)

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Atlas gier karcianych z ośmioma grywalnymi grami w jednym pliku HTML.

**Działająca aplikacja:** https://chiuta.github.io/Carti-de-joc-fara-frontiere/

![Zrzut ekranu](screenshot.en.png)

## Czym jest

Interaktywny atlas gier karcianych, od pasjansa i Popa Prostul (Czarny Piotruś) po pokera, opisany w aplikacji jako „grywalna encyklopedia, offline, bez reklam i bez śledzenia”. Katalog grupuje gry według rodzin; każda gra ma kartę z informacjami i zasadami, a w niektóre można grać bezpośrednio na stronie. Jest towarzyszem atlasu „Șah fără frontiere” (Szachy bez granic).

## Funkcje

- Katalog 17 gier pogrupowanych w rodziny: Dla dzieci i gry szybkie, Gry rumuńskie, Gry z pozbywaniem się kart, Gry lewarowe, Kombinacje i remik, Rodzina pokera, Kasyno i zakłady, Cierpliwość (pasjans).
- Osiem grywalnych gier (według noty w stopce): Pasjans (Klondike), Wojna, Popa Prostul, Macao, Crazy Eights (Opt nebun, jeden na jednego z komputerem), Septică, Blackjack i Texas Hold'em. Pozostałe są udokumentowane.
- Wyszukiwanie w tytułach, opisach, tagach i zasadach („Szukaj gry, rodziny, zasady…”).
- Sortowanie: pogrupowane według rodzin, alfabetycznie A→Z, według rosnącej trudności, najpierw grywalne.
- Filtry według rodziny oraz filtr „★ Tylko grywalne”.
- Karta gry z liczbą graczy, epoką, trudnością; oznaczanie jako ulubiona (★).
- Gra dnia i licznik statystyk (gry, grywalne, rodziny, rozegrane rundy).
- **Lokalne statystyki poszczególnych gier** przeciwko komputerowi (wygrane / remisy / porażki) dla Septică, Macao, Popa Prostul, Wojny, Crazy Eights i Texas Hold'em (za mecz), wyświetlane w pasku stołu. Przechowywane wyłącznie w `localStorage` na tym urządzeniu (try/catch). Blackjack (bank nie ma końca gry) i Klondike nie mają takich statystyk; gry online dla dwóch graczy nie są liczone.
- **Poziomy trudności AI: BRAK** (silniki gier karcianych nie mają parametrów siły, takich jak głębokość czy regulowana losowość), dlatego nie dodano żadnych niezweryfikowanych poziomów. **Cruce**: nie dodano, zasady nie zostały potwierdzone w co najmniej 2 źródłach.
- Dostępność przy stole: nazwy kart po rumuńsku i odczytywanie komunikatów gry dla czytników ekranu.
- Przycisk **▶ Graj** na karcie każdej grywalnej gry; **Zamknij** / ✕ / **Esc**, aby wyjść.

## Instrukcja użytkownika

1. Otwórz stronę; u góry zobaczysz statystyki i grę dnia.
2. Szukaj w polu wyszukiwania lub wybierz rodzinę z chipów; kolejność zmienisz na liście sortowania.
3. Kliknij grę, aby otworzyć jej kartę z zasadami. Naciśnij ★ na karcie, aby oznaczyć ją jako ulubioną.
4. Jeśli gra jest oznaczona „Grywalna”, naciśnij **▶ Graj** i postępuj zgodnie z instrukcjami przy stole.
5. Zamknij kartę lub stół do gry przyciskiem **Zamknij**, ✕ lub klawiszem **Esc**.
6. Licznik „▶ N rund” w górnym rogu pokazuje, ile rund rozpocząłeś.

## Ostrzeżenie

Gry (w tym Blackjack i Texas Hold'em z rodziny „Kasyno i zakłady”) są symulacjami edukacyjnymi z wirtualnymi żetonami; nie stawia się prawdziwych pieniędzy. Hazard na pieniądze może uzależniać i jest przeznaczony dla dorosłych. Przeciwnikami w grywalnych grach są programy lokalne (aplikacja nazywa je „lokalnymi AI”); aplikacja wyświetla notę w stopce.

## Prywatność i sieć

- **Pamięć lokalna (localStorage):** dwa klucze z prefiksem `carti-de-joc.`, `carti-de-joc.fav` (ulubione gry) i `carti-de-joc.played` (liczba rund). Nie są nigdzie wysyłane.
- **Sieć:** nie ma żądań `fetch`, skryptów, czcionek ani zewnętrznych obrazów. Strona zawiera tylko odnośniki otwierane po kliknięciu: Șah fără frontiere (alexio.tf), Buy Me a Coffee. Strona ma restrykcyjną politykę CSP (`default-src 'self'`). Nie ma telemetrii.

## Uruchamianie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce; nie potrzebuje internetu (odnośniki zewnętrzne tak).

## Licencja

Licencja MIT — zob. plik `LICENSE`. Nagłówek w `index.html` i tekst w interfejsie wskazują tę samą licencję (wcześniejsza wzmianka o „CC-BY-SA 4.0” w interfejsie została usunięta podczas audytu 11.10.2026, aby wyeliminować sprzeczność).

## Znaki towarowe

Nazwy gier są nazwami handlowymi ich właścicieli, używanymi opisowo; projekt nie jest z nimi powiązany.

## Audyt

Audyt: 10.10.2026 — zweryfikowano za pomocą Playwright i axe-core (katalog, karty i stoły siedmiu gier w tamtym czasie); zweryfikowano w kodzie: brak `fetch`, CSP `default-src 'self'`. Naprawiono: dekoracyjne pole wyboru z fokusem (axe serious); dodano ostrzeżenie o grach hazardowych.

## Autor

Alexio — Alexandru-Ionuț Chiuță, Centrul StrING (jak podano w aplikacji). Kontakt: alexio@trom.tf

## Podsumowanie

Cărți de joc fără frontiere to jednoplikowy atlas 17 gier karcianych pogrupowanych według rodzin, z wyszukiwaniem, sortowaniem, ulubionymi i ośmioma grywalnymi grami (pasjans Klondike, Wojna, Popa Prostul, Macao, Crazy Eights, Septică, Blackjack, Texas Hold'em). Zapisuje w localStorage tylko ulubione i licznik rozegranych gier oraz nie ładuje żadnych zasobów zewnętrznych. Interfejs jest po rumuńsku. Licencja MIT (zob. LICENSE).

## Nowe funkcje (v1.1.0)

- **Gra dla dwóch osób przez sieć** (przycisk „Graj we dwoje przez sieć” na karcie Crazy Eights): mecz między dwiema osobami, to samo rozdanie dla obu (wspólny seed), ręka przeciwnika pozostaje ukryta, ruchy poza kolejnością są odrzucane. Połączenie powstaje bezpośrednio między dwiema przeglądarkami (WebRTC), bez naszego serwera: wymieniacie dwa teksty (offer/answer), jako tekst lub kod QR, dowolnym wybranym kanałem. Domyślnie nie jest kontaktowany żaden serwer STUN; można go wpisać ręcznie w oknie połączenia, tylko jeśli chcesz. Jeśli łącze zostanie przerwane, aplikacja to pokaże i może wznowić grę z dziennika ruchów.
- **Lokalne wyszukiwanie** w katalogu gier (FFF.search): znajduje wyniki nawet bez znaków diakrytycznych lub z drobnymi literówkami, w tekście zasad i opisów; bez sieci.
- **Odczyt głosowy** zasad (przycisk „Słuchaj”, FFF.tts) z wyborem głosu.
- Wspólny zestaw (core, label, bundle, qr, p2p, tts, search): etykieta wersji, kopia zapasowa .fff.json.
- Nowe teksty są we wszystkich językach aplikacji (w tym hu/de tam, gdzie istnieje system i18n); tłumaczenia automatyczne nie zostały zweryfikowane przez native speakerów.
- Testy: `tests/fff-r8.test.mjs` (sieć zablokowana, dwa konteksty połączone prawdziwym oknem dialogowym, axe 0 naruszeń przy 1280 i 360 px).

## Historia / Changelog

- 1.2.9 — 2026-10-23: Poprawka: w sieciowej grze Crazy Eights ruch z nieprawidłowym kolorem (np. 1.5) po ósemce jest teraz odrzucany (wcześniej był akceptowany); przeliczono hash CSP.
- 1.2.8 — 2026-10-23: Klucze pamięci mają teraz prefiks aplikacji (`carti-de-joc.lang`, `carti-de-joc.fav`, `carti-de-joc.played`); istniejące dane (język, ulubione, rozegrane rundy) są automatycznie migrowane przy uruchomieniu, a stare kopie `.fff.json` można nadal importować. fff-kit 1.2.0: naprawiono pamięć bez prefiksu
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: obszary dotykowe i minimalny rozmiar tekstu
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iteracji, ochrona przed clickjackingiem
- 1.2.4 — 2026-10-22: dopracowanie wersji mobilnej i dostępności: tekst co najmniej 12 px i obszary dotykowe co najmniej 24 px. widoczny fokus klawiatury na każdym elemencie sterującym.
- 1.2.3 — 2026-10-22: Poprawka tłumaczenia: opis (i nazwa) w panelu przejrzystości podążają teraz za językiem interfejsu.
- 1.2.2 — 2026-10-22: **poprawka**: tytuł strony i nagłówek główny podążają teraz za wybranym językiem.
### 14 października 2026 (v1.1.0)
- Nowość: sieciowa gra dla dwóch osób w Crazy Eights, lokalne wyszukiwanie tolerujące znaki diakrytyczne i literówki, odczyt głosowy zasad, wspólny zestaw, testy.

### 12 października 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: wersja i data ostatniej aktualizacji są wyświetlane w aplikacji

### 11 października 2026
- Karty na stole mają teraz dostępną nazwę po rumuńsku („dama kier”, „3 karo”, „Karta zakryta”) zamiast powtarzanego tekstu w rogu; karty, które można kliknąć, są przyciskami (rola `button`, Enter/Spacja), pozostałe obrazy (rola `img`).
- Komunikaty stołu do gry („Twoja kolej.”, „Wybierz stawkę…”) są ogłaszane czytnikom ekranu przez region na żywo (zweryfikowano w Pasjansie, Macao, Blackjacku, Septică).
- Nowa grywalna gra: **Crazy Eights (Opt nebun)**, jeden na jednego z komputerem (7 kart, 8 = dzika karta z wyborem koloru, dobieranie do znalezienia prawidłowej karty); przetestowano 40 automatycznymi grami (52 karty zachowane, każda gra zakończona). Teraz grywalnych jest 8 z 17 gier.
- CSP: `script-src` według skrótu SHA-256 (dwa skrypty), bez `'unsafe-inline'`.
- Blackjack: dodano **split** (tylko raz, karty o równej wartości; rozdzielony as otrzymuje tylko jedną kartę), **ubezpieczenie** 2:1, gdy krupier pokazuje asa, oraz podwajanie na dowolnej ręce; zweryfikowano ze stałymi rozdaniami (wypłaty, bank, remisy).
- Na urządzeniach mobilnych przycisk darowizny jest domyślnie małym przyciskiem ♥ (rozwija się po dotknięciu), a strona ma dolny margines, aby nie zasłaniał treści; jego elementy sterujące są teraz dostępne z klawiatury.
- Treść jest opakowana w `<main>`/`<header>`; okna (karta, stół) mają rolę dialogu; poprawiono kolejność nagłówków (axe: 0 naruszeń).
