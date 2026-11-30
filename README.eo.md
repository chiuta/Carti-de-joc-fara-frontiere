# Cărți de joc fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.3.3 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila; revizio de 2026-10-27 aplikita (vidu CHANGELOG.md); unuigita loka plurludanta reĝimo estas **planata**, ankoraŭ ne realigita · **Senrete:** plene (neniuj retaj petoj)

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Atlaso de kartludoj kun ok ludeblaj ludoj, en unu HTML-dosiero.

**Vivanta aplikaĵo:** https://chiuta.github.io/Carti-de-joc-fara-frontiere/

![Ekrankopio](screenshot.en.png)

## Kio ĝi estas

Interaktiva atlaso de kartludoj, de Pasienco kaj Popa Prostul (Nigra Petro) ĝis pokero, priskribita en la aplikaĵo kiel „ludebla enciklopedio, senrete, sen reklamoj kaj sen spurado“. La katalogo grupigas la ludojn laŭ familioj; ĉiu ludo havas folion kun informoj kaj reguloj, kaj kelkaj el ili povas esti luditaj rekte en la paĝo. Ĝi estas kunulo de la atlaso „Șah fără frontiere“ (Ŝako sen landlimoj).

## Funkcioj

- Katalogo de 17 ludoj, grupigitaj en familiojn: Por infanoj kaj rapidaj ludoj, Rumanaj ludoj, Ludoj de forigado de kartoj, Ludoj de preno de ludrondoj, Kombinoj kaj remio, La pokera familio, Kazino kaj vetado, Pasiencoj.
- Ok ludeblaj ludoj (laŭ la piednoto): Pasienco (Klondike), Milito, Popa Prostul, Macao, Crazy Eights (Opt nebun, unu kontraŭ unu kontraŭ la komputilo), Septică, Blackjack kaj Texas Hold'em. La ceteraj estas dokumentitaj.
- Serĉo en titoloj, priskriboj, etikedoj kaj reguloj („Serĉu ludon, familion, regulon…“).
- Ordigo: grupigite laŭ familio, alfabete A→Z, laŭ kreskanta malfacileco, ludeblaj unue.
- Filtriloj laŭ familio, plus la filtrilo „★ Nur ludeblaj“.
- Luda folio kun nombro de ludantoj, epoko, malfacileco; markado kiel ŝatata (★).
- Ludo de la tago kaj statistika kalkulilo (ludoj, ludeblaj, familioj, ludataj raŭndoj).
- **Lokaj statistikoj laŭ ludo** kontraŭ la komputilo (venkoj / remizoj / malvenkoj) por Septică, Macao, Popa Prostul, Milito, Crazy Eights kaj Texas Hold'em (por matĉo), montrataj en la tabla breto. Konservataj nur en `localStorage` sur ĉi tiu aparato (try/catch). Blackjack (la banko ne havas finon de ludo) kaj Klondike ne havas tiajn statistikojn; interretaj duludantaj ludoj ne estas kalkulataj.
- **Malfacilecaj niveloj de AI: NENIUJ** (la motoroj de la kartludoj ne havas fortajn parametrojn kiel profundo aŭ agordebla hazardo), tial neniuj nekontrolitaj niveloj estis aldonitaj. **Cruce**: ne aldonita, reguloj ne konfirmitaj el almenaŭ 2 fontoj.
- Alirebleco ĉe la tablo: nomoj de kartoj en la rumana kaj anoncado de ludaj mesaĝoj por ekranlegiloj.
- Butono **▶ Ludi** sur la folio de ĉiu ludebla ludo; **Fermi** / ✕ / **Esc** por eliri.

## Uzgvidilo

1. Malfermu la paĝon; supre vi vidas la statistikojn kaj la ludon de la tago.
2. Serĉu en la serĉkampo aŭ elektu familion el la ĉipoj; ŝanĝu la ordon el la ordiga listo.
3. Klaku ludon por malfermi ĝian folion kun la reguloj. Premu ★ en la folio por marki ĝin kiel ŝatatan.
4. Se la ludo estas markita „Ludebla“, premu **▶ Ludi** kaj sekvu la instrukciojn sur la tablo.
5. Fermu la folion aŭ la ludotablon per **Fermi**, ✕ aŭ **Esc**.
6. La kalkulilo „▶ N raŭndoj“ en la supra angulo montras kiom da raŭndoj vi komencis.

## Averto

La ludoj (inkluzive de Blackjack kaj Texas Hold'em, el la familio „Kazino kaj vetado“) estas edukaj simulaĵoj kun virtualaj ĵetonoj; neniu reala mono estas veta. Hazardludado pri mono povas esti dependiga kaj estas destinita al plenkreskuloj. La kontraŭuloj en la ludeblaj ludoj estas lokaj programoj (la aplikaĵo nomas ilin „lokaj AI“); la aplikaĵo montras noton en la piedo.

## Privateco kaj reto

- **Loka konservejo (localStorage):** du ŝlosiloj kun la prefikso `carti-de-joc.`, `carti-de-joc.fav` (ŝatataj ludoj) kaj `carti-de-joc.played` (la nombro de raŭndoj). Ili ne estas sendataj ien.
- **Reto:** ne ekzistas petoj `fetch`, skriptoj, tiparoj aŭ eksteraj bildoj. La paĝo inkluzivas nur ligilojn, kiuj malfermiĝas per klako: Șah fără frontiere (alexio.tf), Buy Me a Coffee. La paĝo havas restriktan CSP-politikon (`default-src 'self'`). Ne ekzistas telemetrio.

## Loka / senreta ruligo

Elŝutu `index.html` kaj malfermu ĝin en la foliumilo; ĝi ne bezonas interreton (la eksteraj ligiloj bezonas).

## Licenco

Licenco MIT — vidu la dosieron `LICENSE`. La kapo en `index.html` kaj la teksto en la interfaco indikas la saman licencon (pli frua mencio de „CC-BY-SA 4.0“ en la interfaco estis forigita dum la revizio de 2026-10-11, por forigi la kontraŭdiron).

## Varmarkoj

La nomoj de la ludoj estas komercaj nomoj de iliaj posedantoj, uzataj priskribe; la projekto ne estas ligita kun ili.

## Revizio

Revizio: 2026-10-10 — kontrolita per Playwright kaj axe-core (katalogo, folioj kaj tabloj de la tiama sep ludoj); kontrolita en la kodo: neniu `fetch`, CSP `default-src 'self'`. Riparita: dekora fokusebla markobutono (axe serious); aldonita averto pri hazardludoj.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, Centrul StrING (kiel menciite en la aplikaĵo). Kontakto: alexio@trom.tf

## Resumo

Cărți de joc fără frontiere estas unudosiera atlaso de 17 kartludoj grupigitaj laŭ familioj, kun serĉo, ordigo, ŝatataj kaj ok ludeblaj ludoj (Pasienco Klondike, Milito, Popa Prostul, Macao, Crazy Eights, Septică, Blackjack, Texas Hold'em). Ĝi konservas en localStorage nur la ŝatatojn kaj kalkulilon de ludataj ludoj kaj ŝargas neniujn eksterajn rimedojn. La interfaco estas en la rumana. Licencita MIT (vidu LICENSE).

## Novaj funkcioj (v1.1.0)

- **Duludanta ludo tra la reto** (butono „Ludi duope, tra la reto“ en la folio de Crazy Eights): matĉo inter du homoj, la sama disdonado por ambaŭ (komuna semo), la mano de la kontraŭulo restas kaŝita, ekster-vicaj movoj estas rifuzataj. La konekto estas farita rekte inter la du foliumiloj (WebRTC), sen nia servilo: vi interŝanĝas du tekstojn (offer/answer), kiel tekston aŭ QR-kodon, tra ajna kanalo de via elekto. Defaŭlte neniu STUN-servilo estas kontaktata; oni povas mane enigi unu en la konekta fenestro, nur se vi volas. Se la ligo interrompiĝas, la aplikaĵo montras tion kaj povas rekomenci la ludon el la movo-protokolo.
- **Loka serĉo** en la ludkatalogo (FFF.search): trovas rezultojn eĉ sen diakritaj signoj aŭ kun malgrandaj tajperaroj, en la teksto de la reguloj kaj priskriboj; sen reto.
- **Voĉa legado** de la reguloj (butono „Aŭskulti“, FFF.tts), kun elekto de voĉo.
- Komuna ilaro (core, label, bundle, qr, p2p, tts, search): versia etikedo, sekurkopio .fff.json.
- La novaj tekstoj estas en ĉiuj lingvoj de la aplikaĵo (inkluzive de hu/de kie ekzistas i18n-sistemo); la aŭtomataj tradukoj ne estas kontrolitaj de denaskaj parolantoj.
- Testoj: `tests/fff-r8.test.mjs` (reto blokita, du kuntekstoj konektitaj per la vera dialogo, axe 0 malobservoj ĉe 1280 kaj 360 px).

## Historio / Changelog

- 1.2.9 — 2026-10-23: Riparo: en reta Crazy Eights, movo kun nevalida koloro (ekz. 1.5) post 8 nun estas rifuzata (antaŭe ĝi estis akceptata); CSP-haŝo rekalkulita.
- 1.2.8 — 2026-10-23: Konservejaj ŝlosiloj nun portas la prefiksan de la aplikaĵo (`carti-de-joc.lang`, `carti-de-joc.fav`, `carti-de-joc.played`); ekzistantaj datumoj (lingvo, ŝatataj, ludataj raŭndoj) estas aŭtomate migrataj ĉe starto, kaj malnovaj kopioj `.fff.json` ankoraŭ povas esti importataj. fff-kit 1.2.0: riparita konservejo sen prefikso
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: tuŝcelaj areoj kaj minimuma teksta grandeco
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 ripetoj, protekto kontraŭ clickjacking
- 1.2.4 — 2026-10-22: poluro por poŝtelefonoj kaj alirebleco: teksto almenaŭ 12 px kaj tuŝcelaj areoj almenaŭ 24 px. videbla klavara fokuso sur ĉiu stirilo.
- 1.2.3 — 2026-10-22: Riparo de traduko: la priskribo (kaj nomo) en la travidebla panelo nun sekvas la interfacan lingvon.
- 1.2.2 — 2026-10-22: **riparo**: la paĝa titolo kaj la ĉefa titolo nun sekvas la elektitan lingvon.
### 14-a de oktobro 2026 (v1.1.0)
- Nova: duludanta reta ludo en Crazy Eights, loka serĉo tolerema pri diakritaj signoj kaj tajperaroj, voĉa legado de la reguloj, komuna ilaro, testoj.

### 12-a de oktobro 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: la versio kaj la dato de la lasta ĝisdatigo estas montrataj en la aplikaĵo

### 11-a de oktobro 2026
- La kartoj sur la tablo nun havas alireblan nomon en la rumana („damo de koroj“, „3 de karoj“, „Karto kun la dorso supre“) anstataŭ la ripetita angula teksto; kartoj, kiujn oni povas klaki, estas butonoj (rolo `button`, Enter/Spacetklavo), la aliaj bildoj (rolo `img`).
- La mesaĝoj de la ludotablo („Via vico.“, „Elektu la veton…“) estas anoncataj al ekranlegiloj per viva regiono (kontrolita en Pasienco, Macao, Blackjack, Septică).
- Nova ludebla ludo: **Crazy Eights (Opt nebun)**, unu kontraŭ unu kontraŭ la komputilo (7 kartoj, 8 = ĵokero kun kolora elekto, preni ĝis troviĝas valida karto); testita per 40 aŭtomataj ludoj (52 kartoj konservitaj, ĉiu ludo finiĝis). Nun 8 el la 17 ludoj estas ludeblaj.
- CSP: `script-src` per SHA-256-haŝo (du skriptoj), sen `'unsafe-inline'`.
- Blackjack: aldonita **disigo** (nur unufoje, kartoj de egala valoro; disigita aso ricevas nur unu karton), **asekuro** 2:1 kiam la disdonanto montras Ason, kaj duobligo sur ajna mano; kontrolita per fiksaj manoj (pagoj, banko, remizoj).
- Sur poŝtelefono la donaca pilolo estas defaŭlte malgranda butono ♥ (ĝi etendiĝas per tuŝo) kaj la paĝo havas malsupran marĝenon por ke ĝi ne kovru la enhavon; ĝiaj stiriloj nun estas klavare alireblaj.
- La enhavo estas envolvita en `<main>`/`<header>`; la fenestroj (folio, tablo) havas la rolon dialogo; ordo de titoloj korektita (axe: 0 malobservoj).
