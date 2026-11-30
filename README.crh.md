# Cărți de joc fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.3.3 · **Soñki yañartma:** 2026-11-22

**Vaziyet:** sabit; 2026-10-27 teşkerüvi tatbiq etildi (CHANGELOG.md’ge baqıñız); birleşik yerli çoq oyunjılı oyun **planlaştırılğan**, ama alâ ğayrı kerçekleştirilmegen · **Oflayn:** tam (tarmaqqa soraw yoq)

Interfeys tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Bir HTML dosyasında sekiz oynalğan oyunlı qart oyunları atlası.

**Canlı ilova:** https://chiuta.github.io/Carti-de-joc-fara-frontiere/

![Screenshot](screenshot.en.png)

## Bu nedir

Pasyans ve Popa Prostul’den (Old Maid) pokerge qadar qart oyunlarınıñ interaktiv atlası; ilovada «oynalğan ensiklopediya, oflayn, reklamasız ve izlenmesiz» dep tarif etilgen. Katalog oyunlarnı âile boyunca toparlay; er bir oyunnıñ malümat ve qaideler berilgen kartı bar, bazıları ise sayfanıñ özünde oynalabilir. Bu «Șah fără frontiere» (Sınırsız Şaxmat) atlasınıñ yoldaşıdır.

## İmkânlar

- 17 oyunlıq katalog, âilelerge toparlanğan: Balalar ve tez oyunlar, Romen oyunları, Qart töküv oyunları, Hile alıv oyunları, Kombinatsiyalar ve rummy, Poker âilesi, Kazino ve bahis oyunları, Pasyans (solitaire).
- Sekiz oynalğan oyun (altbilgidäki nota boyunca): Pasyans (Klondike), Cenk (War), Popa Prostul, Macao, Crazy Eights (Opt nebun, kompyuterge qarşı bire bir), Septică, Blackjack ve Texas Hold'em. Qalğanları tasvirlengen.
- Adlarda, tasvirlerde, etiketlerde ve qaidelerde qıdırıv («Oyunnı, âilenı, qaideni qıdırıñız…»).
- Tertiplev: âile boyunca toparlanğan, alfavit A→Z, zorlıq artuvı boyunca, evel oynalabilirler.
- Âile boyunca süzgüçler ve «★ Faqat oynalabilirler» süzgüçi.
- Oyuncı sayısı, devir, zorlıq körsetilgen oyun kartı; sevimli olaraq işaretlev (★).
- Künniñ oyunı ve statistika sayğıçı (oyunlar, oynalabilirler, âileler, oynalğan raundlar).
- Septica, Macao, Popa Prostul, War, Crazy Eights ve Texas Hold'em (er maç içün) kompyuterge qarşı **yerli oyun başına statistika** (ğalebe / beraberlik / meğlübiyet), cedvel çubuğında köstergilir. Faqat bu cihazda `localStorage`’da saqlana (try/catch). Blackjack’te (bankanıñ oyun soñu yoq) ve Klondike’de bu kibi statistika yoq; tarmaq üzerinden eki oyunjılı oyunlar sayılmay.
- **Süni zeka zorluq seviyeleri: YOQ** (qart oyunlarınıñ motorlarında derinlik yahut sazlanabilir tesadüfilik kibi küç parametrleri yoq), onıñ içün doğrulanmağan seviyeler eklenmedi. **Cruce**: eklenmedi, qaideler eñ az 2 menbadan tasdıqlanmadı.
- Masa başında erişilebilirlik: Romence qart adları ve ekran oquvcılar içün oyun mesajlarınıñ ilân etilüvi.
- Er bir oynalabilir oyunnıñ kartında **▶ Oyna** düğmesi; çıqmaq içün **Qapat** / ✕ / **Esc**.

## Qullanıcı rehberi

1. Sayfanı açıñız; yuqarıda statistika ve künniñ oyunını körersiñiz.
2. Qıdırıv qutusında qıdırıñız yahut çiplerden âile saylañız; tertipni tertiplev tizimesinden deñiştiriñiz.
3. Qaideleri ile kartnı açmaq içün oyunğa çertiñiz. Sevimli olaraq işaretlemek içün kartta ★ basıñız.
4. Oyun «Oynalabilir» dep işaretlengen ise, **▶ Oyna** basıñız ve masadaki talimatlarğa uyuñız.
5. Kartnı yahut oyun masasını **Qapat**, ✕ yahut **Esc** ile qapatıñız.
6. Yuqarı bucaqtaki «▶ N raund» sayğıçı qaç raund başlağanıñıznı köstere.

## Ihtar

Oyunlar (Kazino ve bahis âilesindeki Blackjack ve Texas Hold'em de dail) sanal fişkalarlı talim simulâtsiyalarıdır; hakiqiy pul oynalmay. Pul içün qumar bağımlılıq yaratabilir ve büyüklerge mahsustır. Oynalabilir oyunlardaki raqiplär yerli programmalardır (ilova olarnı «yerli SZ» dep atay); ilova altbilgide bir nota köstere.

## Mahremiyet ve tarmaq

- **Yerli saqlav (localStorage):** `carti-de-joc.` ögü ile eki açar, `carti-de-joc.fav` (sevimli oyunlar) ve `carti-de-joc.played` (raund sayısı). Olar hiç bir yerge yiberilmey.
- **Tarmaq:** `fetch` soravları, skriptler, şriftler yahut tış resimler yoq. Sayfada faqat çertkende açılğan bağlantılar bar: Șah fără frontiere (alexio.tf), Buy Me a Coffee. Sayfada qatı CSP siyaseti bar (`default-src 'self'`). Telemetriya yoq.

## Yerli / oflayn çalıştırmaq

`index.html` yükleñiz ve brauzerde açıñız; internet kerek degil (tış bağlantılar kerek).

## Lisenziya

MIT Lisenziyası — `LICENSE` dosyasına baqıñız. `index.html`’deki başlıq ve interfeystäki metin añı lisenziyanı köstere (interfeystäki evelki «CC-BY-SA 4.0» qayd etüvi, zıddiyetni ortadan qaldırmaq içün, 2026-10-11 tarihlı audit vaqtında çıqarıldı).

## Ticaret markaları

Oyun adları sahiplerinıñ ticaret adlarıdır, tasvir maqsadında qullanıla; proyekt olarğa bağlı degil.

## Audit

Audit: 2026-10-10 — Playwright ve axe-core ile tekşerildi (katalog, kartlar ve o vaqıttaki yedi oyunnıñ masaları); kodta tekşerildi: `fetch` yoq, CSP `default-src 'self'`. Tüzetildi: bezekli fokuslanabilir bir checkbox (axe ciddiy); qumar oyunları aqqında ihtar eklendi.

## Müellif

Alexio — Alexandru-Ionuț Chiuță, Centrul StrING (ilovada körsetilgeni kibi). Bağlantı: alexio@trom.tf

## Hulâsa

Cărți de joc fără frontiere — âile boyunca toparlanğan 17 qart oyunınıñ bir dosyalı atlasıdır; qıdırıv, tertiplev, sevimliler ve sekiz oynalabilir oyunı bar (Klondike Pasyansı, War, Popa Prostul, Macao, Crazy Eights, Septică, Blackjack, Texas Hold'em). `localStorage`’da faqat sevimlilerni ve oynalğan raundlar sayğıçını saqlay ve hiç bir tış resurs yüklemey. Interfeys Romence. MIT lisenziyası (LICENSE’ge baqıñız).

## Yañı imkânlar (v1.1.0)

- **Tarmaq üzerinden eki oyunjılı oyun** (Crazy Eights kartındaki «Eki oyunjılı oyna, tarmaq üzerinden» düğmesi): eki kişi arasında maç, ikisi içün de añı pay (ortaq seed), raqipniñ eli gizli qala, sırasız ögeler red etile. Bağlantı eki brauzer arasında toğrudan toğru qurula (WebRTC), bizim serverimiz olmadan: siz eki metin (offer/answer) alıp-berip turasıñız, metin yahut QR kod olaraq, saylağanıñız er hangi kanal ile. Ögürlük boyunca hiç bir STUN serveri ile bağlantı qurulmay; istese, faqat isteseñiz, bağlantı penceresinde qolnen kirsetmek mümkün. Bağlantı üzülse, ilova onı köstere ve oyunnı ögelerniñ jurnalından devam ettirebile.
- Oyun katalogında **yerli qıdırıv** (FFF.search): diakritikasız yahut kiçkene yañlışlarlı da netice tapa, qaideler ve tasvirler metininde; tarmaq yoq.
- Qaidelerniñ **sesli oquvı** («Dinle» düğmesi, FFF.tts), ses saylav ile.
- Ortaq küt (core, label, bundle, qr, p2p, tts, search): versiya etiketi, .fff.json yedek nusha.
- Yañı metinler ilovanıñ bütün tillerinde (i18n sistemi bar yerde hu/de de dail); avtomatik tercimeler ana til sahipleri tarafından tekşerilmedi.
- Testler: `tests/fff-r8.test.mjs` (tarmaq bloklanğan, aqiqiy pencere vasıtasınen bağlanğan eki kontekst, 1280 ve 360 px’te axe 0 qayd etüv).

## Tarih / Değişiklikler jurnalı

- 1.2.9 — 2026-10-23: Tüzetildi: tarmaq üzerinden Crazy Eights’te 8’den soñ yaramaz mast (meselâ 1.5) ile ögü endi red etile (evel qabul etile edi); CSP hashı yañıdan esaplandı.
- 1.2.8 — 2026-10-23: Saqlav açarları endi ilova ögünü taşıy (`carti-de-joc.lang`, `carti-de-joc.fav`, `carti-de-joc.played`); mevcut malümat (til, sevimliler, oynalğan raundlar) başlanğanda avtomatik köçürile, eski `.fff.json` nushaları ise alâ da içeri alına bile. fff-kit 1.2.0: ögüsiz saqlav tüzetildi
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: tuvuş nişanları ve eñ az metin ölçüsi
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iteratsiya, clickjacking’ge qarşı qorçalav
- 1.2.4 — 2026-10-22: mobil ve erişilebilirlik cilâsı: metin eñ az 12 px, tuvuş nişanları eñ az 24 px. er bir idare elementinde körünüvli klaviatura fokusı.
- 1.2.3 — 2026-10-22: Tercime tüzetüvi: şeffaflıq panelindeki tasvir (ve ad) endi interfeys tilini ögey.
- 1.2.2 — 2026-10-22: **tüzetüv**: sayfa başlığı ve baş başlıq endi saylanğan tilni ögey.
### 14 Oktâbr 2026 (v1.1.0)
- Yañı: Crazy Eights’te tarmaq üzerinden eki oyunjılı oyun, diakritika ve yañlışlarğa dayanıqlı yerli qıdırıv, qaidelerniñ sesli oquvı, ortaq küt, testler.

### 12 Oktâbr 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: versiya ve soñki yañartma tarihı ilovada köstere

### 11 Oktâbr 2026
- Masadaki qartlarnıñ endi tekrarlanğan bucaq metni yerine Romence erişilebilir adı bar («qız kupası», «3 karo», «Yüzü aşağı qart»); çertilebilir qartlar düğmelerdir (role `button`, Enter/Space), qalğan resimler (role `img`).
- Oyun masası mesajları («Siziñ sıranız.», «Stavkanı saylañız…») ekran oquvcılarına live region vasıtasınen ilân etile (Pasyans, Macao, Blackjack, Septică’de tekşerildi).
- Yañı oynalabilir oyun: **Crazy Eights (Opt nebun)**, kompyuterge qarşı bire bir (7 qart, 8 = rengi saylavlı joker, yaraşqan qart tapqanğa qadar çek); 40 avtomatik oyun ile sınaldı (52 qart saqlandı, er oyun tamamlandı). Endi 17 oyundan 8’i oynalabilir.
- CSP: `script-src` SHA-256 hash ile (eki skript), `'unsafe-inline'` olmadan.
- Blackjack: **split** eklendi (faqat bir kere, deñ qıymetli qartlar; bölünğen tüz yalıñız bir qart ala), satıcı Tüz körsetkende **insurance** 2:1 ve er el içün dublâj; sabit ellerle tekşerildi (töleviler, banka, beraberlikler).
- Mobilde bağış tuşı ög qabulında küçük ♥ düğmesi (tuvuşta kenişley) ve sayfanıñ altında boşluq bar, mazmunnı örtmesin; idare elementleri endi klaviatura ile erişilebilir.
- Mazmun `<main>`/`<header>` ile oralğan; pencereler (kart, masa) dialog rolüne malik; başlıq tertibi tüzetildi (axe: 0 qayd etüv).
