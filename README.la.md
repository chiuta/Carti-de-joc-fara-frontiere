# Cărți de joc fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.3.3 · **Postremo renovatum:** 22 Novembris 2026

**Status:** stabilis; recensio diei 27 Octobris 2026 adhibita (vide CHANGELOG.md); lusus localis plurium lusorum unificatus **in animo est**, nondum perfectus · **Sine rete:** plene (nullae petitiones retis)

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Atlas lusuum chartarum cum octo lusibus ludibilibus, in uno fasciculo HTML.

**Applicatio viva:** https://chiuta.github.io/Carti-de-joc-fara-frontiere/

![Imago tabulae](screenshot.en.png)

## Quid sit

Atlas interactivus lusuum chartarum, a Patientia et Popa Prostul (Petrus Niger) usque ad pokerum, in applicatione descriptus ut „encyclopaedia ludibilis, sine rete, sine publicationibus et sine vestigiis“. Catalogus lusus per familias congregat; omnis lusus paginam cum notitiis et regulis habet, et quidam in ipsa pagina ludi possunt. Comes est atlantis „Șah fără frontiere“ (Scacchi sine finibus).

## Facultates

- Catalogus XVII lusuum, in familias digestorum: Pro pueris et lusus celeres, Lusus Romanici (Dacici), Lusus chartas deponendi, Lusus tollendi (plagarum), Combinationes et rummy, Familia pokeri, Casino et pignora, Patientiae (solitaria).
- Octo lusus ludibiles (secundum notam in pede paginae): Patientia (Klondike), Bellum, Popa Prostul, Macao, Crazy Eights (Opt nebun, unus contra unum adversus computatrum), Septică, Blackjack et Texas Hold'em. Ceteri tantum describuntur.
- Quaestio in titulis, descriptionibus, notis et regulis („Quaere lusum, familiam, regulam…“).
- Ordinatio: per familias congregata, ordine alphabetico A→Z, difficultate crescente, ludibiles primi.
- Filtra per familiam, et filtrum „★ Solum ludibiles“.
- Pagina lusus cum numero lusorum, aetate, difficultate; notatio ut dilectus (★).
- Lusus diei et numerator statisticarum (lusus, ludibiles, familiae, circuitus lusi).
- **Statisticae locales pro singulis lusibus** adversus computatrum (victoriae / paria / clades) pro Septică, Macao, Popa Prostul, Bello, Crazy Eights et Texas Hold'em (per certamen), in vecte mensae ostensae. Solum in `localStorage` huius instrumenti servantur (try/catch). Blackjack (argentaria finem lusus non habet) et Klondike tales statisticas non habent; lusus duorum lusorum per rete non numerantur.
- **Gradus difficultatis AI: NULLI** (machinae lusuum chartarum parametros virium non habent, ut profunditatem vel fortuitum temperabile), itaque nulli gradus non probati additi sunt. **Cruce**: non additum, regulae ex minimum duobus fontibus non confirmatae.
- Accessibilitas ad mensam: nomina chartarum Romanice et nuntiatio nuntiorum lusus pro lectoribus tabulae.
- Bulla **▶ Ludere** in pagina cuiusque lusus ludibilis; **Claudere** / ✕ / **Esc** ad exeundum.

## Manuale usoris

1. Aperi paginam; in summo statisticas et lusum diei vides.
2. Quaere in campo quaestionis vel familiam ex chipis elige; ordinem ex indice ordinationis muta.
3. Lusum preme ut paginam eius cum regulis aperias. Preme ★ in pagina ut eum dilectum notes.
4. Si lusus „Ludibilis“ notatus est, preme **▶ Ludere** et instructiones in mensa sequere.
5. Paginam vel mensam lusus claude per **Claudere**, ✕ vel **Esc**.
6. Numerator „▶ N circuitus“ in angulo superiore ostendit quot circuitus incepisti.

## Monitum

Lusus (inclusis Blackjack et Texas Hold'em, ex familia „Casino et pignora“) sunt simulationes eruditivae cum tesseris virtualibus; nulla pecunia vera ponitur. Alea pro pecunia addictionem gignere potest et adultis destinata est. Adversarii in lusibus ludibilibus sunt programmata localia (applicatio ea „AI locales“ vocat); applicatio notam in pede paginae ostendit.

## Secretum et rete

- **Repositorium locale (localStorage):** duae claves cum praefixo `carti-de-joc.`, `carti-de-joc.fav` (lusus dilecti) et `carti-de-joc.played` (numerus circuituum). Nusquam mittuntur.
- **Rete:** nullae sunt petitiones `fetch`, scripta, litterarum formae vel imagines externae. Pagina solum nexus continet qui clic aperiuntur: Șah fără frontiere (alexio.tf), Buy Me a Coffee. Pagina politicam CSP restrictivam habet (`default-src 'self'`). Nulla telemetria est.

## Localiter / sine rete currere

Pone `index.html` et aperi in navigatro; rete non eget (nexus externi egent).

## Licentia

Licentia MIT — vide fasciculum `LICENSE`. Caput in `index.html` et textus in interfacia eandem licentiam indicant (prior mentio „CC-BY-SA 4.0“ in interfacia in recognitione diei 11 Octobris 2026 remota est, ut repugnantia tolleretur).

## Notae mercaturae

Nomina lusuum sunt nomina commercialia dominorum suorum, descriptive usurpata; consilium cum eis coniunctum non est.

## Recognitio

Recognitio: 10 Octobris 2026 — probata per Playwright et axe-core (catalogus, paginae et mensae septem lusuum tunc exstantium); probata in codice: nullum `fetch`, CSP `default-src 'self'`. Correctum: capsula selectionis decorativa focalis (axe serious); monitum de lusibus aleatoriis additum.

## Auctor

Alexio — Alexandru-Ionuț Chiuță, Centrul StrING (ut in applicatione commemoratur). Contactus: alexio@trom.tf

## Summarium

Cărți de joc fără frontiere est atlas unius fasciculi XVII lusuum chartarum per familias congregatorum, cum quaestione, ordinatione, dilectis et octo lusibus ludibilibus (Patientia Klondike, Bellum, Popa Prostul, Macao, Crazy Eights, Septică, Blackjack, Texas Hold'em). In localStorage solum dilectos et numeratorem lusorum servat nec ullas res externas onerat. Interfacies Romanice est. Sub licentia MIT (vide LICENSE).

## Novae facultates (v1.1.0)

- **Lusus duorum lusorum per rete** (bulla „Ludere duo, per rete“ in pagina Crazy Eights): certamen inter duos homines, eadem distributio utrique (semen commune), manus adversarii occulta manet, motus extra ordinem reiciuntur. Coniunctio directe inter duos navigatra fit (WebRTC), sine servo nostro: duos textus (offer/answer) permutatis, ut textum vel codicem QR, per quemlibet canalem a vobis electum. Per defaltam nullus servus STUN contingitur; unus manu in fenestra coniunctionis inscribi potest, solum si vis. Si nexus interrumpitur, applicatio id ostendit et lusum ex acta motuum resumere potest.
- **Quaestio localis** in catalogo lusuum (FFF.search): eventus invenit etiam sine signis diacriticis vel cum parvis erroribus scribendi, in textu regularum et descriptionum; sine rete.
- **Lectio vocalis** regularum (bulla „Audire“, FFF.tts), cum electione vocis.
- Instrumentum commune (core, label, bundle, qr, p2p, tts, search): titulus versionis, exemplar subsidiarium .fff.json.
- Novi textus in omnibus linguis applicationis sunt (inclusis hu/de ubi systema i18n exstat); translationes automaticae a locutoribus nativis non probatae sunt.
- Probationes: `tests/fff-r8.test.mjs` (rete clausum, duo contextus per veram fenestram dialogi coniuncti, axe 0 violationes ad 1280 et 360 px).

## Historia / Changelog

- 1.2.9 — 2026-10-23: Correctio: in Crazy Eights per rete, motus cum colore invalido (e.g. 1.5) post octonarium nunc reicitur (antea accipiebatur); hash CSP recomputatum.
- 1.2.8 — 2026-10-23: Claves repositorii nunc praefixum applicationis gerunt (`carti-de-joc.lang`, `carti-de-joc.fav`, `carti-de-joc.played`); data exstantia (lingua, dilecti, circuitus lusi) in initio automatice migrantur, et exemplaria vetera `.fff.json` adhuc importari possunt. fff-kit 1.2.0: repositorium sine praefixo correctum
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: areae tactus et magnitudo textus minima
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iterationes, tutela contra clickjacking
- 1.2.4 — 2026-10-22: expolitio pro telephonis mobilibus et accessibilitas: textus minimum 12 px et areae tactus minimum 24 px. focus tabulae clavium visibilis in omni instrumento regendi.
- 1.2.3 — 2026-10-22: Correctio translationis: descriptio (et nomen) in tabula perspicuitatis nunc linguam interfaciei sequuntur.
- 1.2.2 — 2026-10-22: **correctio**: titulus paginae et caput principale nunc linguam electam sequuntur.
### 14 Octobris 2026 (v1.1.0)
- Novum: lusus duorum lusorum per rete in Crazy Eights, quaestio localis diacriticorum et errorum scribendi tolerans, lectio vocalis regularum, instrumentum commune, probationes.

### 12 Octobris 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: versio et dies ultimae renovationis in applicatione ostenduntur

### 11 Octobris 2026
- Chartae in mensa nunc nomen accessibile Romanice habent („regina cordium“, „3 quadratorum“, „Charta aversa“) pro textu angulari repetito; chartae quae premi possunt sunt bullae (munus `button`, Enter/Spatium), ceterae imagines (munus `img`).
- Nuntii mensae lusus („Tua vice.“, „Elige pignus…“) lectoribus tabulae per regionem vivam nuntiantur (probatum in Patientia, Macao, Blackjack, Septică).
- Novus lusus ludibilis: **Crazy Eights (Opt nebun)**, unus contra unum adversus computatrum (7 chartae, 8 = iocosa cum electione coloris, trahere donec charta valida inveniatur); probatus XL lusibus automaticis (52 chartae conservatae, omnis lusus finitus). Nunc 8 ex 17 lusibus ludibiles sunt.
- CSP: `script-src` per hash SHA-256 (duo scripta), sine `'unsafe-inline'`.
- Blackjack: additum **divisio** (semel tantum, chartae aequalis valoris; as divisus unam chartam tantum accipit), **assecuratio** 2:1 cum distributor Asem ostendit, et duplicatio in qualibet manu; probatum cum manibus fixis (solutiones, argentaria, paria).
- In telephonis mobilibus pilula donationis per defaltam est parva bulla ♥ (tactu expanditur) et pagina marginem inferiorem habet ne contentum tegat; eius instrumenta regendi nunc per tabulam clavium accessibilia sunt.
- Contentum in `<main>`/`<header>` involutum est; fenestrae (pagina, mensa) munus dialogi habent; ordo titulorum correctus (axe: 0 violationes).
