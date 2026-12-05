# Cărți de joc fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versia:** 2.3.3 · **Ultimo nevipelo:** 2026-11-22

**Statusi:** stabilo; kontrola 2026-10-27 aplikimi (dikh CHANGELOG.md); jekh lokalo multiplayer sa e ekipa si **planuime**, na ko ćhido ande butea · **Offline:** sa (bi rețea te mangel)

Čhiba e interfațoski: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Jekh atlaso e kărțengo xelimata e ohto xelimatença save šaj xelel, ande jekh HTML-file.

**Phirdo aplikația:** https://chiuta.github.io/Carti-de-joc-fara-frontiere/

![Screenshot](screenshot.en.png)

## So si

Jekh interaktivo atlaso e kărțengo xelimata, katar Solitaire thaj Popa Prostul (Old Maid) dži ko poker, sar si phendo ande aplikația "xelimasqi enciklopedia, offline, bi reklame thaj bi dikhipe pala tute". O katalogo ramol e xelimata pe familie; sa xelimasqe si lila e informacienca thaj e regulenca, thaj varesave šaj xelen ando than ande pagina. Si o amal e atlasosqo "Șah fără frontiere" (Šahi bi granice).

## Funkcie

- Jekh katalogo e 17 xelimatenqo, ramome pe familie: E ćhavengo thaj zuralo xelimata, Rumunikane xelimata, Xelimata kaj ćhivel tele, Xelimata pe levați, Kombinacie thaj rummy, E pokerosqi familia, Casino thaj ćhivipe, Patience (solitaire).
- Ohto xelimata save šaj xelel (pala e note tele ando pagina): Solitaire (Klondike), War, Popa Prostul, Macao, Crazy Eights (Opt nebun, jekh pe jekh ko kompjuteri), Septica, Blackjack thaj Texas Hold'em. Averen si dokumentuime numai.
- Rodipe ando anava, ando fenimata, ando etichete thaj ando regule ("Search for a game, a family, a rule…").
- Rromardipe: pe familie, alfabetosqo A→Z, pe zurakipe e šarimasqo, avgo save šaj xelel.
- Filtre pe familie, thaj o filtro "★ Playable only".
- Lil e xelimasqo e numaresa e xelnenqo, e epohasa, e šarimasa; markuipe sar kamlo (★).
- O xelimo e dive thaj jekh numaritori e statistikasqo (xelimata, save šaj xelel, familie, xelde rundi).
- **Lokalo statistika pe xelimata** keta o kompjuteri (zuralipe / egal / xasaripe) ke Septica, Macao, Popa Prostul, War, Crazy Eights thaj Texas Hold'em (pe meči), sikado ando rândo e stolosqo. Ćhido numai ando `localStorage` pe kava device (try/catch). Blackjack (e bankaqe naj agor e xelimasqo) thaj Klondike naj lenge kala statistike; e xelimata e duje manušenqe online na ginan.
- **Nivelurile e AI-sqe: KANA** (e motorura e kărțengo xelimata naj len parametre e zuralipnasqe sar adâncimea ja e rromardi nesigurimata), vaś kodo na ćhivdam nivelurile bi verificime. **Cruce**: na ćhivdo, regulile na sas confirmime kathar pala 2 surse.
- Accesibilitate ko stolo: e anava e kărțengo ande rumunikani čhib thaj e anunciuri e xelimasqe pe screen readers.
- Jekh buton **▶ Play** pe lil e sarkone xelimasqo save šaj xelel; **Close** / ✕ / **Esc** te nikljol.

## Ghid e xasnaripnasqo

1. Putrav i pagina; opral dikhes e statistikasqo thaj o xelimo e dive.
2. Rode ando than e rodimasqo ja alo jekh familia katar e čipuri; ruslav o rromardipe katar i lista e rromardimasqi.
3. Kliknis pe jekh xelimo te putres lesko lil e regulenca. Mukh ★ ando lil te markuis les sar kamlo.
4. Te o xelimo si markuime "Playable", mukh **▶ Play** thaj kerel pala e instrukcie pe stolo.
5. Phanda o lil ja o stolo e xelimasqo e **Close**, ✕ ja **Esc**.
6. O numaritori "▶ N rounds" ando opralo konj sikavel kitne rundi ĵan ankerdan.

## Ažukerdipe

E xelimata (zumavdes Blackjack thaj Texas Hold'em, katar i familia "Casino & betting") si edukativa simulații e virtualone žetonenca; naj ćhido ni jekh realo love. O xelimata pe love šaj kerel xasarimata thaj si pen baxtale numai e baredenqe. E contra-xelnenqe ando xelimata save šaj xelel si lokalo programe (i aplikația vakerel lenge "local AIs"); i aplikația sikavel jekh note tele ando pagina.

## Privatnost thaj rețea

- **Lokalo ćhidipe (localStorage):** duj čavi e prefikso `carti-de-joc.`, `carti-de-joc.fav` (kamle xelimata) thaj `carti-de-joc.played` (numero e rundenqo). Na bićhaven pe ni jekh than.
- **Rețea:** naj `fetch` rodimata, scripturi, fonturi ja avri imagini. I pagina si numai linkuri save putren pe klik: Șah fără frontiere (alexio.tf), Buy Me a Coffee. I pagina si e restriktivo CSP politika (`default-src 'self'`). Naj telemetria.

## Te chal lokalo / offline

Ikal `index.html` thaj putrav les ande browser; naj lesqe trebuinca internet (e avrijale linkure si lenge).

## Licenca

MIT Licenca — dikh o file `LICENSE`. O header ando `index.html` thaj o ramomos ando interfața sikavel i ekh licenca (jekh purani mențiune "CC-BY-SA 4.0" ando interfața sas avri-thodi ando audit, 2026-10-11, te nakhavel i contradicția).

## Marke

E anava e xelimatenqe si komerciala anava e len-e sikavne, xasnaime pe sikavipe; o proiekti naj phandlo lenca.

## Audit

Audit: 2026-10-10 — verificime e Playwright thaj axe-core (katalogo, lila thaj e stolura e efta xelimatenqe ande kodi vrema); verificime ando kod: naj `fetch`, CSP `default-src 'self'`. Pherado: jekh dekorativo checkbox so lelas fokus (axe serious); ćhido jekh ažukerdipe pe xelimata pe love.

## Autoro

Alexio — Alexandru-Ionuț Chiuță, Centrul StrING (sar si phendo ando aplikația). Kontakto: alexio@trom.tf

## Rezumo

Cărți de joc fără frontiere si jekh atlaso ande jekh file e 17 kărțengo xelimatenqo ramome pe familie, e rodipnasa, e rromardipnasa, e kamle xelimatenca thaj ohto xelimata save šaj xelel (Klondike Solitaire, War, Popa Prostul, Macao, Crazy Eights, Septica, Blackjack, Texas Hold'em). Ćhivel numai e kamle thaj jekh numaritori e xelde xelimatenqo ando localStorage thaj na ladel ni jekh avrijali resursa. UI si ande rumunikani čhib. Licenca MIT (dikh LICENSE).

## Neve funkcie (v1.1.0)

- **Xelimo e dujenqo pe rețea** (o buton "Play two-player, over the network" ando lil e Crazy Eights): jekh meči maškar duj manuša, e ekhe kărți e dujenqe (maškaruno seed), e kărți e protivniko ačhen garude, e ćhidimata avri e rândo si na lime. E phandipe kerelpe direkt maškar o duj browsera (WebRTC), bi amaro server: ćhiven duj texturi (offer/answer), sar text ja QR kod, prin sar kanali kamen. Sar si, naj kontaktuime ni jekh STUN server; šaj ćhives jekh pe vast ande fereastra e phandipnasqi, numai te kames. Te phagel o phandipe, i aplikația sikavel les thaj šaj ćhivel palpale o xelimo katar o jurnalo e ćhidimatenqo.
- **Lokalo rodipe** ando katalogo e xelimatenqo (FFF.search): arakhel rezultate vi bi diakritice ja e cikne greșale, ando text e regulengo thaj e fenimatenqo; bi rețea.
- **Glaso čitipe** e regulengo (buton "Listen", FFF.tts), e alosaripe e glasosqo.
- Maškaruno kit (core, label, bundle, qr, p2p, tts, search): etiketa e versiasqi, backup .fff.json.
- E neve texturi si ande sa e čhiba e aplikațiasqe (zumavdes hu/de kaj si i18n sistema); e automatice traduceri na si verificime katar e manuša save vakeren len sar dajake čhib.
- Teste: `tests/fff-r8.test.mjs` (rețea phandlo, duj contexte phandle prin o čačo dialog, axe 0 violații ko 1280 thaj 360 px).

## Istoria / Changelog

- 1.2.9 — 2026-10-23: Fix: ande Crazy Eights pe rețea, jekh ćhidipe e jekh invalido suit (sar 1.5) palal jekh 8 akana si na lime (sas lime); CSP hash vazdino palpale.
- 1.2.8 — 2026-10-23: E čavia e ćhidipnasqe akana si len e prefikso e aplikațiasqo (`carti-de-joc.lang`, `carti-de-joc.fav`, `carti-de-joc.played`); e datura save si (čhib, kamle, xelde rundi) migruin korkoro ko start, thaj e phurane kopii `.fff.json` šaj ćhiven pe nevo. fff-kit 1.2.0: unprefixed-storage fixime
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: touch targets thaj minimo text size
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iterații, protecție contra clickjacking
- 1.2.4 — 2026-10-22: mobil thaj accesibilitate polish: text sar cikno 12 px thaj touch targets sar cikno 24 px. vizibilo keyboard focus pe sa o controluri.
- 1.2.3 — 2026-10-22: Traducerea fix: o fenipe (thaj o anav) ando panel e transparencijasqo akana ĵan pala i čhib e interfațasqi.
- 1.2.2 — 2026-10-22: **fix**: o titlu e paginasqo thaj o baro titlu akana ĵan pala i alosardi čhib.
### 14 oktombro 2026 (v1.1.0)
- Neve: xelimo e dujenqo pe rețea ando Crazy Eights, lokalo rodipe so lel bi diakritice thaj e cikne greșale, glaso čitipe e regulengo, maškaruno kit, teste.

### 12 oktombro 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: i versia thaj o dives e ultimo nevipnasqo si sikavde ande aplikația

### 11 oktombro 2026
- E kărți pe stolo akana si len jekh accesibilo anav ande rumunikani čhib ("dama e kuči", "3 e karo", "Kart pe fața tele") ando than e pale-ćhidimasqo text katar o koltuk; e kărți pe save šaj klikines si butoane (role `button`, Enter/Space), e avre imagini (role `img`).
- E mesaje e stolosqe e xelimasqo ("Your turn.", "Choose the stake…") si anunciuime e screen readers prin jekh live region (verificime pe Solitaire, Macao, Blackjack, Septica).
- Neve xelimo save šaj xelel: **Crazy Eights (Opt nebun)**, jekh pe jekh ko kompjuteri (7 kărți, 8 = joker e alosaripnasa e ranginasqo, lel dži kaj arakhel jekh validno kart); testuime e 40 automatice xelimatenca (52 kărți conservime, sar xelimo agorisardo). Akana 8 katar o 17 xelimata šaj xelen.
- CSP: `script-src` e SHA-256 hash (duj scripturi), bi `'unsafe-inline'`.
- Blackjack: ćhido **split** (numai jekh data, kărți e ekhe valoriasqe; jekh split ace lel numai jekh kart), **insurance** 2:1 kana o dealer sikavel jekh Ace, thaj doublinipe pe sarkone vasta; verificime e fixe vasta (plati, banka, egal).
- Pe mobil o buton e donațiasqo si sar si jekh cikno ♥ buton (barol pe touch) thaj i pagina si la jekh tele margine te na pokrol o conținut; leskere controluri akana si accesibile katar tastatura.
- O conținut si ande `<main>`/`<header>`; e fereștri (lil, stolo) si len o rolo dialog; o rromardipe e titlurengo ispravime (axe: 0 violații).
