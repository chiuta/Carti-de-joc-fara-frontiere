# Cărți de joc fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.3.3 · **Posledná aktualizácia:** 2026-11-22

**Stav:** stabilná; revízia z 2026-10-27 zapracovaná (pozri CHANGELOG.md); jednotný lokálny multiplayer je **plánovaný**, zatiaľ nie je implementovaný · **Offline:** úplne (žiadne sieťové požiadavky)

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Atlas kartových hier s ôsmimi hrateľnými hrami v jedinom súbore HTML.

**Živá aplikácia:** https://chiuta.github.io/Carti-de-joc-fara-frontiere/

![Screenshot](screenshot.en.png)

## Čo to je

Interaktívny atlas kartových hier, od solitaire a Popa Prostul (Old Maid, „Čierny Peter”) až po poker, ktorý aplikácia opisuje ako „hrateľnú encyklopédiu, offline, bez reklám a bez sledovania”. Katalóg zoskupuje hry podľa rodín; každá hra má kartu s informáciami a pravidlami a niektoré z nich sa dajú hrať priamo na stránke. Je to spoločník atlasu „Șah fără frontiere” („Šach bez hraníc”).

## Funkcie

- Katalóg 17 hier zoskupených do rodín: Pre deti a rýchle hry, Rumunské hry, Hry na zbavovanie sa kariet, Hry so štichmi, Kombinácie a rummy, Rodina pokra, Kasíno a stávkovanie, Patiencie (solitaire).
- Osem hrateľných hier (podľa poznámky v päte): Solitaire (Klondike), Vojna, Popa Prostul, Macao, Crazy Eights (Opt nebun, jeden na jedného proti počítaču), Septică, Blackjack a Texas Hold'em. Ostatné sú zdokumentované.
- Vyhľadávanie v názvoch, popisoch, štítkoch a pravidlách („Hľadať hru, rodinu, pravidlo…”).
- Triedenie: zoskupené podľa rodiny, abecedne A→Z, podľa rastúcej obtiažnosti, najprv hrateľné.
- Filtre podľa rodiny a filter „★ Iba hrateľné”.
- Karta hry s počtom hráčov, érou, obtiažnosťou; označenie ako obľúbenej (★).
- Hra dňa a počítadlo štatistík (hry, hrateľné, rodiny, odohrané kolá).
- **Lokálne štatistiky podľa hry** proti počítaču (výhry / remízy / prehry) pre Septica, Macao, Popa Prostul, Vojnu, Crazy Eights a Texas Hold'em (za zápas), zobrazené v lište tabuľky. Ukladajú sa iba do `localStorage` na tomto zariadení (try/catch). Blackjack (banka nemá koniec hry) a Klondike takéto štatistiky nemajú; online hry pre dvoch hráčov sa nepočítajú.
- **Úrovne obtiažnosti AI: ŽIADNE** (motory kartových hier nemajú parametre sily, ako je hĺbka alebo nastaviteľná náhodnosť), preto neboli pridané žiadne neoverené úrovne. **Cruce**: nepridaná, pravidlá nie sú potvrdené aspoň z 2 zdrojov.
- Prístupnosť pri stole: názvy kariet v rumunčine a oznamovanie herných správ čítačkám obrazovky.
- Tlačidlo **▶ Hrať** na karte každej hrateľnej hry; **Zavrieť** / ✕ / **Esc** na ukončenie.

## Používateľská príručka

1. Otvorte stránku; navrchu uvidíte štatistiky a hru dňa.
2. Hľadajte v poli vyhľadávania alebo vyberte rodinu z čipov; poradie zmeníte v zozname triedenia.
3. Kliknutím na hru otvoríte jej kartu s pravidlami. Stlačením ★ na karte ju označíte ako obľúbenú.
4. Ak je hra označená ako „Hrateľná”, stlačte **▶ Hrať** a riaďte sa pokynmi na stole.
5. Kartu alebo herný stôl zatvoríte tlačidlom **Zavrieť**, ✕ alebo klávesom **Esc**.
6. Počítadlo „▶ N kôl” v hornom rohu ukazuje, koľko kôl ste začali.

## Upozornenie

Hry (vrátane Blackjacku a Texas Hold'em z rodiny „Kasíno a stávkovanie”) sú vzdelávacie simulácie s virtuálnymi žetónmi; nevsádzajú sa skutočné peniaze. Hazardné hry o peniaze môžu vyvolať závislosť a sú určené dospelým. Súperi v hrateľných hrách sú lokálne programy (aplikácia ich nazýva „lokálne AI”); aplikácia zobrazuje poznámku v päte.

## Súkromie a sieť

- **Lokálne úložisko (localStorage):** dva kľúče s predponou `carti-de-joc.`, `carti-de-joc.fav` (obľúbené hry) a `carti-de-joc.played` (počet kôl). Nikam sa neodosielajú.
- **Sieť:** žiadne požiadavky `fetch`, skripty, písma ani externé obrázky. Stránka obsahuje iba odkazy, ktoré sa otvoria po kliknutí: Șah fără frontiere (alexio.tf), Buy Me a Coffee. Stránka má reštriktívnu politiku CSP (`default-src 'self'`). Žiadna telemetria.

## Spustenie lokálne / offline

Stiahnite `index.html` a otvorte ho v prehliadači; nepotrebuje internet (externé odkazy áno).

## Licencia

Licencia MIT — pozri súbor `LICENSE`. Hlavička v `index.html` a text v rozhraní uvádzajú rovnakú licenciu (skoršia zmienka „CC-BY-SA 4.0” v rozhraní bola odstránená pri audite 2026-10-11, aby sa odstránil rozpor).

## Ochranné známky

Názvy hier sú obchodné názvy ich vlastníkov, použité opisne; projekt s nimi nie je nijako spojený.

## Audit

Audit: 2026-10-10 — overené pomocou Playwright a axe-core (katalóg, karty a stoly siedmich hier v tom čase); overené v kóde: žiadny `fetch`, CSP `default-src 'self'`. Opravené: dekoratívne zaostriteľné políčko (axe závažné); pridané upozornenie na hazardné hry.

## Autor

Alexio — Alexandru-Ionuț Chiuță, Centrul StrING (ako je uvedené v aplikácii). Kontakt: alexio@trom.tf

## Zhrnutie

Cărți de joc fără frontiere je atlas v jedinom súbore s 17 kartovými hrami zoskupenými podľa rodín, s vyhľadávaním, triedením, obľúbenými a ôsmimi hrateľnými hrami (Klondike solitaire, Vojna, Popa Prostul, Macao, Crazy Eights, Septică, Blackjack, Texas Hold'em). V localStorage ukladá iba obľúbené a počítadlo odohraných hier a nenačítava žiadne externé zdroje. Rozhranie je v rumunčine. Licencia MIT (pozri LICENSE).

## Nové funkcie (v1.1.0)

- **Hra pre dvoch cez sieť** (tlačidlo „Hrať vo dvojici, cez sieť” na karte Crazy Eights): zápas medzi dvoma ľuďmi, rovnaké rozdanie pre oboch (spoločný seed), súperova ruka zostáva skrytá, ťahy mimo poradia sa zamietajú. Spojenie sa nadväzuje priamo medzi dvoma prehliadačmi (WebRTC), bez nášho servera: vymieňate si dva texty (offer/answer), ako text alebo QR kód, cez ľubovoľný kanál podľa vlastného výberu. Predvolene sa nekontaktuje žiadny server STUN; dá sa zadať ručne v okne spojenia, iba ak chcete. Ak sa spojenie preruší, aplikácia to zobrazí a vie obnoviť hru zo záznamu ťahov.
- **Lokálne vyhľadávanie** v katalógu hier (FFF.search): nájde výsledky aj bez diakritiky alebo s malými preklepmi, v texte pravidiel a popisov; bez siete.
- **Hlasové čítanie** pravidiel (tlačidlo „Počúvať”, FFF.tts) s výberom hlasu.
- Spoločná sada (core, label, bundle, qr, p2p, tts, search): označenie verzie, záloha .fff.json.
- Nové texty sú vo všetkých jazykoch aplikácie (vrátane hu/de tam, kde existuje systém i18n); automatické preklady neoverili rodení hovoriaci.
- Testy: `tests/fff-r8.test.mjs` (sieť zablokovaná, dva kontexty prepojené cez skutočné dialógové okno, axe 0 porušení pri 1280 a 360 px).

## História / Zoznam zmien

- 1.2.9 — 2026-10-23: Oprava: v sieťovej hre Crazy Eights sa ťah s neplatnou farbou (napr. 1.5) po osmičke teraz zamietne (predtým sa prijal); hash CSP prepočítaný.
- 1.2.8 — 2026-10-23: Kľúče úložiska teraz nesú predponu aplikácie (`carti-de-joc.lang`, `carti-de-joc.fav`, `carti-de-joc.played`); existujúce údaje (jazyk, obľúbené, odohrané kolá) sa pri spustení automaticky migrujú a staré kópie `.fff.json` sa stále dajú importovať. fff-kit 1.2.0: opravené úložisko bez predpony
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iterácií, ochrana proti clickjackingu
- 1.2.4 — 2026-10-22: vylepšenie mobilnej verzie a prístupnosti: text aspoň 12 px a dotykové plochy aspoň 24 px. viditeľné zaostrenie klávesnicou na každom ovládacom prvku.
- 1.2.3 — 2026-10-22: Oprava prekladu: popis (a názov) v paneli transparentnosti teraz sleduje jazyk rozhrania.
- 1.2.2 — 2026-10-22: **oprava**: názov stránky a hlavný nadpis teraz sledujú zvolený jazyk.
### 14. októbra 2026 (v1.1.0)
- Nové: sieťová hra pre dvoch v Crazy Eights, lokálne vyhľadávanie tolerantné voči diakritike a preklepom, hlasové čítanie pravidiel, spoločná sada, testy.

### 12. októbra 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii

### 11. októbra 2026
- Karty na stole majú teraz prístupný názov v rumunčine („srdcová dáma”, „3 káro”, „Karta lícom nadol”) namiesto opakovaného textu v rohu; karty, na ktoré sa dá kliknúť, sú tlačidlá (rola `button`, Enter/Space), ostatné obrázky (rola `img`).
- Správy herného stola („Ste na ťahu.”, „Vyberte stávku…”) sa oznamujú čítačkám obrazovky cez live region (overené na Solitaire, Macao, Blackjacku, Septică).
- Nová hrateľná hra: **Crazy Eights (Opt nebun)**, jeden na jedného proti počítaču (7 kariet, 8 = žolík s výberom farby, ťahanie, kým sa nenájde platná karta); testované 40 automatickými hrami (52 kariet zachovaných, každá hra skončila). Teraz je hrateľných 8 zo 17 hier.
- CSP: `script-src` podľa hashu SHA-256 (dva skripty), bez `'unsafe-inline'`.
- Blackjack: pridaný **split** (iba raz, karty rovnakej hodnoty; rozdelené eso dostane iba jednu kartu), **poistenie** 2:1, keď krupiér ukazuje eso, a zdvojenie na akejkoľvek ruke; overené s pevnými rukami (výplaty, banka, remízy).
- Na mobile je tlačidlo na darovanie predvolene malé tlačidlo ♥ (po dotyku sa rozbalí) a stránka má dolný okraj, aby neprekrývalo obsah; jeho ovládacie prvky sú teraz dostupné z klávesnice.
- Obsah je obalený v `<main>`/`<header>`; okná (karta, stôl) majú rolu dialog; poradie nadpisov opravené (axe: 0 porušení).
