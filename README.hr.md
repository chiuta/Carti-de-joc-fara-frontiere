# Cărți de joc fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.3.3 · **Posljednje ažuriranje:** 2026-11-22

**Status:** stabilna; pregled od 2026-10-27 primijenjen (vidi CHANGELOG.md); jedinstveni lokalni multiplayer je **planiran**, još nije implementiran · **Izvan mreže:** potpuno (bez mrežnih zahtjeva)

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Atlas igara s kartama s osam igrivih igara u jednoj HTML datoteci.

**Aplikacija uživo:** https://chiuta.github.io/Carti-de-joc-fara-frontiere/

![Screenshot](screenshot.en.png)

## Što je to

Interaktivni atlas igara s kartama, od pasijansa i Popa Prostul (Old Maid, „Crni Petar”) do pokera, opisan u aplikaciji kao „igriva enciklopedija, izvan mreže, bez oglasa i bez praćenja”. Katalog grupira igre po obiteljima; svaka igra ima karticu s informacijama i pravilima, a neke se mogu igrati izravno na stranici. To je pratitelj atlasa „Șah fără frontiere” („Šah bez granica”).

## Značajke

- Katalog od 17 igara grupiranih u obitelji: Dječje i brze igre, Rumunjske igre, Igre odbacivanja, Igre s štihovima, Kombinacije i remi, Obitelj pokera, Kasino i klađenje, Pasijansi (solitaire).
- Osam igrivih igara (prema napomeni u podnožju): Pasijans (Klondike), Rat, Popa Prostul, Macao, Crazy Eights (Opt nebun, jedan na jedan protiv računala), Septică, Blackjack i Texas Hold'em. Ostale su dokumentirane.
- Pretraživanje u naslovima, opisima, oznakama i pravilima („Pretraži igru, obitelj, pravilo…”).
- Sortiranje: grupirano po obitelji, abecedno A→Ž, po rastućoj težini, prvo igrive.
- Filtri po obitelji te filtar „★ Samo igrive”.
- Kartica igre s brojem igrača, erom, težinom; označavanje kao favorita (★).
- Igra dana i brojač statistike (igre, igrive, obitelji, odigrane runde).
- **Lokalna statistika po igri** protiv računala (pobjede / neriješeno / porazi) za Septica, Macao, Popa Prostul, Rat, Crazy Eights i Texas Hold'em (po meču), prikazana u traci tablice. Pohranjuje se samo u `localStorage` na ovom uređaju (try/catch). Blackjack (banka nema kraj igre) i Klondike nemaju takvu statistiku; online igre za dva igrača ne broje se.
- **Razine težine umjetne inteligencije: NEMA** (strojevi kartaških igara nemaju parametre snage poput dubine ili podesive nasumičnosti), pa nisu dodane neprovjerene razine. **Cruce**: nije dodana, pravila nisu potvrđena iz najmanje 2 izvora.
- Pristupačnost za stolom: nazivi karata na rumunjskom i najava poruka igre čitačima zaslona.
- Gumb **▶ Igraj** na kartici svake igrive igre; **Zatvori** / ✕ / **Esc** za izlaz.

## Korisnički vodič

1. Otvorite stranicu; na vrhu vidite statistiku i igru dana.
2. Pretražujte u polju za pretraživanje ili odaberite obitelj među čipovima; redoslijed mijenjajte na popisu za sortiranje.
3. Kliknite igru da otvorite njezinu karticu s pravilima. Pritisnite ★ na kartici da je označite kao favorita.
4. Ako je igra označena kao „Igriva”, pritisnite **▶ Igraj** i slijedite upute na stolu.
5. Zatvorite karticu ili stol za igru s **Zatvori**, ✕ ili **Esc**.
6. Brojač „▶ N rundi” u gornjem kutu pokazuje koliko ste rundi započeli.

## Upozorenje

Igre (uključujući Blackjack i Texas Hold'em iz obitelji „Kasino i klađenje”) su edukativne simulacije s virtualnim žetonima; ne ulaže se pravi novac. Kockanje za novac može izazvati ovisnost i namijenjeno je odraslima. Protivnici u igrivim igrama lokalni su programi (aplikacija ih naziva „lokalnim UI-jevima”); aplikacija prikazuje napomenu u podnožju.

## Privatnost i mreža

- **Lokalna pohrana (localStorage):** dva ključa s prefiksom `carti-de-joc.`, `carti-de-joc.fav` (omiljene igre) i `carti-de-joc.played` (broj rundi). Nigdje se ne šalju.
- **Mreža:** nema `fetch` zahtjeva, skripti, fontova ni vanjskih slika. Stranica sadrži samo poveznice koje se otvaraju klikom: Șah fără frontiere (alexio.tf), Buy Me a Coffee. Stranica ima restriktivnu CSP politiku (`default-src 'self'`). Nema telemetrije.

## Pokretanje lokalno / izvan mreže

Preuzmite `index.html` i otvorite ga u pregledniku; ne treba internet (vanjske poveznice trebaju).

## Licenca

MIT licenca — vidi datoteku `LICENSE`. Zaglavlje u `index.html` i tekst u sučelju navode istu licencu (raniji navod „CC-BY-SA 4.0” u sučelju uklonjen je pri reviziji 2026-10-11 kako bi se uklonila proturječnost).

## Zaštitni znakovi

Nazivi igara trgovački su nazivi njihovih vlasnika, korišteni opisno; projekt nije povezan s njima.

## Revizija

Revizija: 2026-10-10 — provjereno pomoću Playwrighta i axe-corea (katalog, kartice i stolovi sedam igara u to vrijeme); provjereno u kodu: nema `fetch`, CSP `default-src 'self'`. Ispravljeno: dekorativni fokusabilni potvrdni okvir (axe ozbiljno); dodano upozorenje o igrama na sreću.

## Autor

Alexio — Alexandru-Ionuț Chiuță, Centrul StrING (kako je navedeno u aplikaciji). Kontakt: alexio@trom.tf

## Sažetak

Cărți de joc fără frontiere atlas je u jednoj datoteci s 17 igara s kartama grupiranih po obiteljima, s pretraživanjem, sortiranjem, favoritima i osam igrivih igara (Klondike pasijans, Rat, Popa Prostul, Macao, Crazy Eights, Septică, Blackjack, Texas Hold'em). U localStorage pohranjuje samo favorite i brojač odigranih igara te ne učitava vanjske resurse. Sučelje je na rumunjskom. Licencirano pod MIT-om (vidi LICENSE).

## Nove značajke (v1.1.0)

- **Igra za dva igrača putem mreže** (gumb „Igraj u dvoje, putem mreže” na kartici Crazy Eights): meč između dvije osobe, isto dijeljenje za obje (zajednički seed), protivnikova ruka ostaje skrivena, potezi izvan reda se odbijaju. Veza se uspostavlja izravno između dvaju preglednika (WebRTC), bez našeg poslužitelja: razmjenjujete dva teksta (offer/answer), kao tekst ili QR kod, putem bilo kojeg kanala po vašem izboru. Prema zadanim postavkama ne kontaktira se nijedan STUN poslužitelj; može se ručno unijeti u prozoru veze, samo ako to želite. Ako se veza prekine, aplikacija to prikazuje i može nastaviti igru iz dnevnika poteza.
- **Lokalno pretraživanje** u katalogu igara (FFF.search): pronalazi rezultate i bez dijakritika ili s malim tipfelerima, u tekstu pravila i opisa; bez mreže.
- **Glasovno čitanje** pravila (gumb „Slušaj”, FFF.tts), uz odabir glasa.
- Zajednički komplet (core, label, bundle, qr, p2p, tts, search): oznaka verzije, .fff.json sigurnosna kopija.
- Novi tekstovi su na svim jezicima aplikacije (uključujući hu/de gdje postoji i18n sustav); automatske prijevode nisu provjerili izvorni govornici.
- Testovi: `tests/fff-r8.test.mjs` (mreža blokirana, dva konteksta povezana kroz pravi dijalog, axe 0 prekršaja na 1280 i 360 px).

## Povijest / Dnevnik promjena

- 1.2.9 — 2026-10-23: Ispravak: u mrežnom Crazy Eights potez s nevažećom bojom (npr. 1.5) nakon osmice sada se odbija (prije se prihvaćao); CSP hash ponovno izračunat.
- 1.2.8 — 2026-10-23: Ključevi pohrane sada nose prefiks aplikacije (`carti-de-joc.lang`, `carti-de-joc.fav`, `carti-de-joc.played`); postojeći podaci (jezik, favoriti, odigrane runde) automatski se migriraju pri pokretanju, a stare `.fff.json` kopije i dalje se mogu uvesti. fff-kit 1.2.0: ispravljena pohrana bez prefiksa
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: mete dodira i minimalna veličina teksta
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600.000 iteracija, zaštita od clickjackinga
- 1.2.4 — 2026-10-22: doradba mobilne verzije i pristupačnosti: tekst najmanje 12 px i mete dodira najmanje 24 px. vidljiv fokus tipkovnice na svakoj kontroli.
- 1.2.3 — 2026-10-22: Ispravak prijevoda: opis (i naziv) u ploči transparentnosti sada prate jezik sučelja.
- 1.2.2 — 2026-10-22: **ispravak**: naslov stranice i glavni naslov sada prate odabrani jezik.
### 14. listopada 2026 (v1.1.0)
- Novo: mrežna igra za dva igrača u Crazy Eights, lokalno pretraživanje tolerantno na dijakritike i tipfelere, glasovno čitanje pravila, zajednički komplet, testovi.

### 12. listopada 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: verzija i datum zadnjeg ažuriranja prikazuju se u aplikaciji

### 11. listopada 2026
- Karte na stolu sada imaju pristupačan naziv na rumunjskom („dama srce”, „3 karo”, „Karta licem prema dolje”) umjesto ponovljenog teksta u kutu; karte na koje se može kliknuti su gumbi (uloga `button`, Enter/Space), ostale slike (uloga `img`).
- Poruke stola za igru („Vi ste na redu.”, „Odaberite ulog…”) najavljuju se čitačima zaslona putem live regije (provjereno na Pasijansu, Macao, Blackjacku, Septică).
- Nova igriva igra: **Crazy Eights (Opt nebun)**, jedan na jedan protiv računala (7 karata, 8 = džoker s odabirom boje, vuče se dok se ne nađe valjana karta); testirano s 40 automatskih igara (52 karte očuvane, svaka igra završena). Sada je 8 od 17 igara igrivo.
- CSP: `script-src` po SHA-256 hashu (dvije skripte), bez `'unsafe-inline'`.
- Blackjack: dodan **split** (samo jednom, karte jednake vrijednosti; razdvojeni as dobiva samo jednu kartu), **osiguranje** 2:1 kad djelitelj pokazuje asa i udvostručenje na bilo kojoj ruci; provjereno s fiksnim rukama (isplate, banka, neriješeno).
- Na mobitelu je gumb za donaciju prema zadanom mali gumb ♥ (proširuje se dodirom), a stranica ima donju marginu da ne prekriva sadržaj; njegove kontrole sada su dostupne tipkovnicom.
- Sadržaj je omotan u `<main>`/`<header>`; prozori (kartica, stol) imaju ulogu dialog; redoslijed naslova ispravljen (axe: 0 prekršaja).
