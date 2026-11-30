# Cărți de joc fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.3.3 · **Naposledy aktualizováno:** 22. listopadu 2026

**Stav:** stabilní; revize z 27. 10. 2026 byla zapracována (viz CHANGELOG.md); sjednocená místní hra pro více hráčů je **plánována**, dosud neimplementována · **Offline:** úplně (žádné síťové požadavky)

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Atlas karetních her s osmi hratelnými hrami v jediném souboru HTML.

**Živá aplikace:** https://chiuta.github.io/Carti-de-joc-fara-frontiere/

![Snímek obrazovky](screenshot.en.png)

## Co to je

Interaktivní atlas karetních her, od pasiáns a Popa Prostul (Černý Petr) až po poker, který aplikace popisuje jako „hratelnou encyklopedii, offline, bez reklam a bez sledování“. Katalog seskupuje hry podle rodin; každá hra má kartu s informacemi a pravidly a některé z nich lze hrát přímo na stránce. Je to společník atlasu „Șah fără frontiere“ (Šachy bez hranic).

## Funkce

- Katalog 17 her seskupených do rodin: Pro děti a rychlé hry, Rumunské hry, Hry na zbavování se karet, Hry na zdvihy, Kombinace a rummy, Rodina pokeru, Kasino a sázky, Trpělivost (pasiáns).
- Osm hratelných her (podle poznámky v zápatí): Pasiáns (Klondike), Válka, Popa Prostul, Macao, Crazy Eights (Opt nebun, jeden na jednoho proti počítači), Septică, Blackjack a Texas Hold'em. Ostatní jsou zdokumentovány.
- Vyhledávání v názvech, popisech, štítcích a pravidlech („Hledejte hru, rodinu, pravidlo…“).
- Řazení: seskupeně podle rodin, abecedně A→Z, podle rostoucí obtížnosti, nejdříve hratelné.
- Filtry podle rodiny a filtr „★ Pouze hratelné“.
- Karta hry s počtem hráčů, érou, obtížností; označení jako oblíbené (★).
- Hra dne a počitadlo statistik (hry, hratelné, rodiny, odehraná kola).
- **Místní statistiky jednotlivých her** proti počítači (výhry / remízy / prohry) pro Septică, Macao, Popa Prostul, Válku, Crazy Eights a Texas Hold'em (za zápas), zobrazené v liště tabulky. Ukládají se pouze do `localStorage` na tomto zařízení (try/catch). Blackjack (bank nemá konec hry) a Klondike takové statistiky nemají; online hry pro dva hráče se nezapočítávají.
- **Úrovně obtížnosti AI: ŽÁDNÉ** (enginy karetních her nemají parametry síly, jako je hloubka nebo nastavitelná náhodnost), proto nebyly přidány žádné neověřené úrovně. **Cruce**: nepřidáno, pravidla nebyla potvrzena nejméně ze 2 zdrojů.
- Přístupnost u stolu: názvy karet v rumunštině a oznamování herních zpráv pro čtečky obrazovky.
- Tlačítko **▶ Hrát** na kartě každé hratelné hry; **Zavřít** / ✕ / **Esc** pro ukončení.

## Uživatelská příručka

1. Otevřete stránku; nahoře uvidíte statistiky a hru dne.
2. Hledejte v poli vyhledávání nebo vyberte rodinu z čipů; pořadí změníte v seznamu řazení.
3. Kliknutím na hru otevřete její kartu s pravidly. Stisknutím ★ na kartě ji označíte jako oblíbenou.
4. Je-li hra označena „Hratelná“, stiskněte **▶ Hrát** a postupujte podle pokynů u stolu.
5. Kartu nebo herní stůl zavřete tlačítkem **Zavřít**, ✕ nebo klávesou **Esc**.
6. Počitadlo „▶ N kol“ v horním rohu ukazuje, kolik kol jste zahájili.

## Upozornění

Hry (včetně Blackjacku a Texas Hold'em z rodiny „Kasino a sázky“) jsou vzdělávací simulace s virtuálními žetony; nesází se žádné skutečné peníze. Hazardní hry o peníze mohou způsobovat závislost a jsou určeny dospělým. Soupeři v hratelných hrách jsou místní programy (aplikace je nazývá „místní AI“); aplikace zobrazuje upozornění v zápatí.

## Soukromí a síť

- **Místní úložiště (localStorage):** dva klíče s předponou `carti-de-joc.`, `carti-de-joc.fav` (oblíbené hry) a `carti-de-joc.played` (počet kol). Nikam se neodesílají.
- **Síť:** nejsou žádné požadavky `fetch`, skripty, písma ani externí obrázky. Stránka obsahuje pouze odkazy, které se otevřou po kliknutí: Șah fără frontiere (alexio.tf), Buy Me a Coffee. Stránka má restriktivní politiku CSP (`default-src 'self'`). Neexistuje žádná telemetrie.

## Spuštění lokálně / offline

Stáhněte `index.html` a otevřete jej v prohlížeči; internet nepotřebuje (externí odkazy ano).

## Licence

Licence MIT — viz soubor `LICENSE`. Hlavička v `index.html` a text v rozhraní uvádějí stejnou licenci (dřívější zmínka o „CC-BY-SA 4.0“ v rozhraní byla při auditu 11. 10. 2026 odstraněna, aby se odstranil rozpor).

## Ochranné známky

Názvy her jsou obchodní názvy jejich vlastníků, používané popisně; projekt s nimi není nijak spojen.

## Audit

Audit: 10. 10. 2026 — ověřeno pomocí Playwright a axe-core (katalog, karty a stoly sedmi her v té době); ověřeno v kódu: žádný `fetch`, CSP `default-src 'self'`. Opraveno: dekorativní zaostřitelné zaškrtávací políčko (axe serious); přidáno upozornění na hazardní hry.

## Autor

Alexio — Alexandru-Ionuț Chiuță, Centrul StrING (jak je uvedeno v aplikaci). Kontakt: alexio@trom.tf

## Shrnutí

Cărți de joc fără frontiere je atlas 17 karetních her v jediném souboru, seskupených podle rodin, s vyhledáváním, řazením, oblíbenými a osmi hratelnými hrami (pasiáns Klondike, Válka, Popa Prostul, Macao, Crazy Eights, Septică, Blackjack, Texas Hold'em). Do localStorage ukládá pouze oblíbené a počitadlo odehraných her a nenačítá žádné externí zdroje. Rozhraní je v rumunštině. Licence MIT (viz LICENSE).

## Novinky (v1.1.0)

- **Hra pro dva hráče po síti** (tlačítko „Hrát ve dvou po síti“ na kartě Crazy Eights): zápas mezi dvěma lidmi, stejné rozdání pro oba (sdílený seed), soupeřova ruka zůstává skrytá, tahy mimo pořadí jsou odmítnuty. Spojení se vytváří přímo mezi dvěma prohlížeči (WebRTC), bez našeho serveru: vyměníte si dva texty (offer/answer), jako text nebo QR kód, libovolným kanálem podle vlastní volby. Ve výchozím nastavení se nekontaktuje žádný server STUN; lze jej ručně zadat v okně připojení, jen pokud si to přejete. Pokud je spojení přerušeno, aplikace to oznámí a může hru obnovit ze záznamu tahů.
- **Místní vyhledávání** v katalogu her (FFF.search): najde výsledky i bez diakritiky nebo s drobnými překlepy, v textu pravidel a popisů; bez sítě.
- **Hlasové čtení** pravidel (tlačítko „Poslouchat“, FFF.tts) s výběrem hlasu.
- Sdílená sada (core, label, bundle, qr, p2p, tts, search): štítek verze, záloha .fff.json.
- Nové texty jsou ve všech jazycích aplikace (včetně hu/de tam, kde existuje systém i18n); automatické překlady nebyly ověřeny rodilými mluvčími.
- Testy: `tests/fff-r8.test.mjs` (síť zablokována, dva kontexty spojené skutečným dialogem, axe 0 porušení při 1280 a 360 px).

## Historie / Changelog

- 1.2.9 — 2026-10-23: Oprava: v síťové hře Crazy Eights je nyní odmítnut tah s neplatnou barvou (např. 1.5) po osmičce (dříve byl přijat); přepočítán hash CSP.
- 1.2.8 — 2026-10-23: Klíče úložiště nyní nesou předponu aplikace (`carti-de-joc.lang`, `carti-de-joc.fav`, `carti-de-joc.played`); stávající data (jazyk, oblíbené, odehraná kola) se při spuštění automaticky migrují a staré kopie `.fff.json` lze stále importovat. fff-kit 1.2.0: opraveno úložiště bez předpony
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: dotykové cíle a minimální velikost textu
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iterací, ochrana proti clickjackingu
- 1.2.4 — 2026-10-22: vylepšení mobilního zobrazení a přístupnosti: text nejméně 12 px a dotykové cíle nejméně 24 px. viditelné klávesové zaměření na každém ovládacím prvku.
- 1.2.3 — 2026-10-22: Oprava překladu: popis (a název) v panelu transparentnosti nyní následují jazyk rozhraní.
- 1.2.2 — 2026-10-22: **oprava**: titulek stránky a hlavní nadpis nyní následují zvolený jazyk.
### 14. října 2026 (v1.1.0)
- Nové: síťová hra pro dva hráče v Crazy Eights, místní vyhledávání tolerantní k diakritice a překlepům, hlasové čtení pravidel, sdílená sada, testy.

### 12. října 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: verze a datum poslední aktualizace se zobrazují v aplikaci

### 11. října 2026
- Karty na stole mají nyní přístupný název v rumunštině („dáma srdcová“, „3 kárové“, „Karta lícem dolů“) místo opakovaného textu v rohu; karty, na které lze kliknout, jsou tlačítka (role `button`, Enter/mezerník), ostatní obrázky (role `img`).
- Zprávy herního stolu („Jste na tahu.“, „Zvolte sázku…“) jsou oznamovány čtečkám obrazovky prostřednictvím živé oblasti (ověřeno u Pasiáns, Macao, Blackjacku, Septică).
- Nová hratelná hra: **Crazy Eights (Opt nebun)**, jeden na jednoho proti počítači (7 karet, 8 = žolík s volbou barvy, líznutí, dokud se nenajde platná karta); testováno 40 automatickými hrami (52 karet zachováno, každá hra skončila). Nyní je hratelných 8 ze 17 her.
- CSP: `script-src` podle hashe SHA-256 (dva skripty), bez `'unsafe-inline'`.
- Blackjack: přidáno **rozdělení** (pouze jednou, karty stejné hodnoty; rozdělené eso dostane jen jednu kartu), **pojištění** 2:1, když krupiér ukazuje eso, a zdvojení na jakékoli ruce; ověřeno s pevnými rozdáními (výplaty, bank, remízy).
- Na mobilu je tlačítko pro příspěvek ve výchozím stavu malé tlačítko ♥ (rozbalí se dotykem) a stránka má dolní okraj, aby nezakrývalo obsah; jeho ovládací prvky jsou nyní přístupné z klávesnice.
- Obsah je zabalen do `<main>`/`<header>`; okna (karta, stůl) mají roli dialogu; opraveno pořadí nadpisů (axe: 0 porušení).
