# Cărți de joc fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.3.3 · **Përditësuar së fundi:** 22 nëntor 2026

**Statusi:** i qëndrueshëm; rishikimi i 27.10.2026 u zbatua (shih CHANGELOG.md); loja e unifikuar lokale me shumë lojtarë është **e planifikuar**, ende e pazbatuar · **Offline:** i plotë (pa kërkesa rrjeti)

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Një atlas lojërash me letra me tetë lojëra të luajtshme, në një skedar të vetëm HTML.

**Aplikacioni live:** https://chiuta.github.io/Carti-de-joc-fara-frontiere/

![Pamje ekrani](screenshot.en.png)

## Çfarë është

Një atlas interaktiv i lojërave me letra, nga Pasjansi dhe Popa Prostul (Pjetri i Zi) deri te pokeri, i përshkruar në aplikacion si „enciklopedi e luajtshme, offline, pa reklama dhe pa gjurmim“. Katalogu i grupon lojërat sipas familjeve; çdo lojë ka një fletë me informacione dhe rregulla, dhe disa prej tyre mund të luhen drejtpërdrejt në faqe. Është shoqëruesi i atlasit „Șah fără frontiere“ (Shahu pa kufij).

## Veçoritë

- Një katalog me 17 lojëra, të grupuara në familje: Për fëmijë dhe lojëra të shpejta, Lojëra rumune, Lojëra heqjeje të letrave, Lojëra marrjeje të raundeve, Kombinime dhe remi, Familja e pokerit, Kazino dhe basteve, Pasjanse (solitare).
- Tetë lojëra të luajtshme (sipas shënimit në fund të faqes): Pasjansi (Klondike), Lufta, Popa Prostul, Macao, Crazy Eights (Opt nebun, një kundër një ndaj kompjuterit), Septică, Blackjack dhe Texas Hold'em. Të tjerat janë të dokumentuara.
- Kërkim në tituj, përshkrime, etiketa dhe rregulla („Kërko një lojë, një familje, një rregull…“).
- Renditje: e grupuar sipas familjes, alfabetike A→Z, sipas vështirësisë në rritje, të luajtshmet së pari.
- Filtra sipas familjes, plus filtri „★ Vetëm të luajtshmet“.
- Fleta e lojës me numrin e lojtarëve, epokën, vështirësinë; shënimi si i preferuar (★).
- Loja e ditës dhe një numërues statistikash (lojëra, të luajtshme, familje, raunde të luajtura).
- **Statistika lokale për çdo lojë** kundër kompjuterit (fitore / barazime / humbje) për Septică, Macao, Popa Prostul, Luftën, Crazy Eights dhe Texas Hold'em (për ndeshje), shfaqur në shiritin e tavolinës. Ruhen vetëm në `localStorage` në këtë pajisje (try/catch). Blackjack (banka nuk ka fund loje) dhe Klondike nuk kanë statistika të tilla; lojërat online me dy lojtarë nuk numërohen.
- **Nivelet e vështirësisë së AI: ASNJË** (motorët e lojërave me letra nuk kanë parametra force si thellësia ose rastësia e rregullueshme), prandaj nuk u shtuan nivele të paverifikuara. **Cruce**: nuk u shtua, rregullat nuk u konfirmuan nga të paktën 2 burime.
- Qasshmëria në tavolinë: emrat e letrave në rumanisht dhe njoftimi i mesazheve të lojës për lexuesit e ekranit.
- Një buton **▶ Luaj** në fletën e çdo loje të luajtshme; **Mbyll** / ✕ / **Esc** për të dalë.

## Udhëzues përdorimi

1. Hap faqen; lart shikon statistikat dhe lojën e ditës.
2. Kërko në fushën e kërkimit ose zgjidh një familje nga çipat; ndrysho renditjen nga lista e renditjes.
3. Kliko një lojë për të hapur fletën e saj me rregullat. Shtyp ★ në fletë për ta shënuar si të preferuar.
4. Nëse loja është shënuar „E luajtshme“, shtyp **▶ Luaj** dhe ndiq udhëzimet në tavolinë.
5. Mbyll fletën ose tavolinën e lojës me **Mbyll**, ✕ ose **Esc**.
6. Numëruesi „▶ N raunde“ në cep të sipërm tregon sa raunde ke nisur.

## Paralajmërim

Lojërat (përfshirë Blackjack dhe Texas Hold'em, nga familja „Kazino dhe basteve“) janë simulime edukative me zhetone virtuale; nuk vihen para të vërteta. Bixhozi me para mund të krijojë varësi dhe është i destinuar për të rritur. Kundërshtarët në lojërat e luajtshme janë programe lokale (aplikacioni i quan „AI lokale“); aplikacioni shfaq një shënim në fund të faqes.

## Privatësia dhe rrjeti

- **Ruajtja lokale (localStorage):** dy çelësa me parashtesën `carti-de-joc.`, `carti-de-joc.fav` (lojërat e preferuara) dhe `carti-de-joc.played` (numri i raundeve). Nuk dërgohen askund.
- **Rrjeti:** nuk ka kërkesa `fetch`, skripte, shkronja ose imazhe të jashtme. Faqja përfshin vetëm lidhje që hapen me klikim: Șah fără frontiere (alexio.tf), Buy Me a Coffee. Faqja ka një politikë restriktive CSP (`default-src 'self'`). Nuk ka telemetri.

## Ekzekutimi lokal / offline

Shkarko `index.html` dhe hape në shfletues; nuk ka nevojë për internet (lidhjet e jashtme kanë).

## Licenca

Licenca MIT — shih skedarin `LICENSE`. Titulli në `index.html` dhe teksti në ndërfaqe tregojnë të njëjtën licencë (një përmendje e mëparshme e „CC-BY-SA 4.0“ në ndërfaqe u hoq gjatë auditit të 11.10.2026, për të eliminuar kundërshtinë).

## Markat tregtare

Emrat e lojërave janë emra tregtarë të pronarëve të tyre, të përdorur përshkruese; projekti nuk është i lidhur me ta.

## Auditi

Audit: 10.10.2026 — verifikuar me Playwright dhe axe-core (katalogu, fletët dhe tavolinat e shtatë lojërave të asaj kohe); verifikuar në kod: pa `fetch`, CSP `default-src 'self'`. Rregulluar: një kuti zgjedhjeje dekorative e fokusueshme (axe serious); shtuar një paralajmërim për lojërat e bixhozit.

## Autori

Alexio — Alexandru-Ionuț Chiuță, Centrul StrING (siç përmendet në aplikacion). Kontakti: alexio@trom.tf

## Përmbledhje

Cărți de joc fără frontiere është një atlas me një skedar të vetëm me 17 lojëra me letra të grupuara sipas familjes, me kërkim, renditje, të preferuara dhe tetë lojëra të luajtshme (Pasjansi Klondike, Lufta, Popa Prostul, Macao, Crazy Eights, Septică, Blackjack, Texas Hold'em). Ruan vetëm të preferuarat dhe një numërues të lojërave të luajtura në localStorage dhe nuk ngarkon asnjë burim të jashtëm. Ndërfaqja është në rumanisht. Licencuar MIT (shih LICENSE).

## Veçori të reja (v1.1.0)

- **Lojë me dy lojtarë përmes rrjetit** (butoni „Luaj dyshe, përmes rrjetit“ në fletën e Crazy Eights): një ndeshje mes dy njerëzve, e njëjta shpërndarje për të dy (seed i përbashkët), dora e kundërshtarit mbetet e fshehur, lëvizjet jashtë radhe refuzohen. Lidhja bëhet drejtpërdrejt mes dy shfletuesve (WebRTC), pa server tonin: shkëmbeni dy tekste (offer/answer), si tekst ose kod QR, përmes çdo kanali që zgjidhni. Si parazgjedhje nuk kontaktohet asnjë server STUN; mund të futet një me dorë në dritaren e lidhjes, vetëm nëse e dëshironi. Nëse lidhja ndërpritet, aplikacioni e tregon dhe mund ta rinisë lojën nga regjistri i lëvizjeve.
- **Kërkim lokal** në katalogun e lojërave (FFF.search): gjen rezultate edhe pa diakritikë ose me gabime të vogla shkrimi, në tekstin e rregullave dhe përshkrimeve; pa rrjet.
- **Leximi me zë** i rregullave (butoni „Dëgjo“, FFF.tts), me zgjedhje zëri.
- Paketa e përbashkët (core, label, bundle, qr, p2p, tts, search): etiketa e versionit, kopje rezervë .fff.json.
- Tekstet e reja janë në të gjitha gjuhët e aplikacionit (përfshirë hu/de ku ekziston sistemi i18n); përkthimet automatike nuk janë verifikuar nga folës amtarë.
- Teste: `tests/fff-r8.test.mjs` (rrjeti i bllokuar, dy kontekste të lidhura përmes dialogut real, axe 0 shkelje në 1280 dhe 360 px).

## Historia / Changelog

- 1.2.9 — 2026-10-23: Rregullim: në Crazy Eights përmes rrjetit, një lëvizje me ngjyrë të pavlefshme (p.sh. 1.5) pas një tetëshi tani refuzohet (më parë pranohej); hash-i CSP u rillogarit.
- 1.2.8 — 2026-10-23: Çelësat e ruajtjes tani mbajnë parashtesën e aplikacionit (`carti-de-joc.lang`, `carti-de-joc.fav`, `carti-de-joc.played`); të dhënat ekzistuese (gjuha, të preferuarat, raundet e luajtura) migrohen automatikisht në nisje, dhe kopjet e vjetra `.fff.json` mund të importohen ende. fff-kit 1.2.0: ruajtja pa parashtesë u rregullua
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: objektivat e prekjes dhe madhësia minimale e tekstit
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 përsëritje, mbrojtje kundër clickjacking
- 1.2.4 — 2026-10-22: përmirësime për celular dhe qasshmëri: tekst së paku 12 px dhe objektiva prekjeje së paku 24 px. fokus i dukshëm i tastierës në çdo kontroll.
- 1.2.3 — 2026-10-22: Rregullim përkthimi: përshkrimi (dhe emri) në panelin e transparencës tani ndjekin gjuhën e ndërfaqes.
- 1.2.2 — 2026-10-22: **rregullim**: titulli i faqes dhe titulli kryesor tani ndjekin gjuhën e zgjedhur.
### 14 tetor 2026 (v1.1.0)
- E re: lojë në rrjet me dy lojtarë në Crazy Eights, kërkim lokal tolerant ndaj diakritikëve dhe gabimeve të shkrimit, lexim me zë i rregullave, paketë e përbashkët, teste.

### 12 tetor 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: versioni dhe data e përditësimit të fundit shfaqen në aplikacion

### 11 tetor 2026
- Letrat në tavolinë tani kanë një emër të qasshëm në rumanisht („mbretëresha e zemrave“, „3 e karove“, „Letër me fytyrë poshtë“) në vend të tekstit të përsëritur në cep; letrat që mund të klikohen janë butona (roli `button`, Enter/Space), imazhet e tjera (roli `img`).
- Mesazhet e tavolinës së lojës („Radha jote.“, „Zgjidh bastin…“) njoftohen te lexuesit e ekranit përmes një rajoni live (verifikuar në Pasjans, Macao, Blackjack, Septică).
- Lojë e re e luajtshme: **Crazy Eights (Opt nebun)**, një kundër një ndaj kompjuterit (7 letra, 8 = xhoker me zgjedhje ngjyre, tërhiq derisa të gjesh një letër të vlefshme); testuar me 40 lojëra automatike (52 letra të ruajtura, çdo lojë përfundoi). Tani 8 nga 17 lojërat janë të luajtshme.
- CSP: `script-src` sipas hash-it SHA-256 (dy skripte), pa `'unsafe-inline'`.
- Blackjack: u shtua **ndarja** (vetëm një herë, letra me vlerë të barabartë; një as i ndarë merr vetëm një letër), **sigurimi** 2:1 kur kryesuesi tregon një As dhe dyfishimi në çdo dorë; verifikuar me duar fikse (pagesat, banka, barazimet).
- Në celular pilula e dhurimit është si parazgjedhje një buton i vogël ♥ (zgjerohet me prekje) dhe faqja ka një margjinë poshtë që të mos mbulojë përmbajtjen; kontrollet e saj tani janë të qasshme me tastierë.
- Përmbajtja është e mbështjellë në `<main>`/`<header>`; dritaret (fleta, tavolina) kanë rolin e dialogut; renditja e titujve u korrigjua (axe: 0 shkelje).
