# Cărți de joc fără frontiere

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.3.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı; 2026-10-27 incelemesi uygulandı (bkz. CHANGELOG.md); birleşik yerel çok oyunculu mod **planlanmıştır**, henüz uygulanmamıştır · **Çevrimdışı:** tam (ağ isteği yok)

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Tek bir HTML dosyasında, oynanabilir sekiz oyunlu bir iskambil oyunları atlası.

**Canlı uygulama:** https://chiuta.github.io/Carti-de-joc-fara-frontiere/

![Screenshot](screenshot.en.png)

## Nedir

Solitaire ve Popa Prostul'dan (Old Maid, Kız Kurusu) pokere kadar iskambil oyunlarının etkileşimli bir atlasıdır; uygulamada "oynanabilir ansiklopedi, çevrimdışı, reklamsız ve izlemesiz" olarak tanımlanır. Katalog oyunları ailelere göre gruplar; her oyunun bilgi ve kurallar içeren bir kartı vardır ve bazıları doğrudan sayfada oynanabilir. "Șah fără frontiere" (Sınırsız Satranç) atlasının eşlikçisidir.

## Özellikler

- Ailelere göre gruplanmış 17 oyunluk bir katalog: Çocuklar için ve hızlı oyunlar, Romen oyunları, Elden çıkarma oyunları, El kazanma oyunları, Kombinasyonlar ve rummy, Poker ailesi, Kumarhane ve bahis, Patience (solitaire).
- Oynanabilir sekiz oyun (alt bilgi notuna göre): Solitaire (Klondike), War, Popa Prostul, Macao, Crazy Eights (Opt nebun, bilgisayara karşı bire bir), Septică, Blackjack ve Texas Hold'em. Geri kalanlar belgelenmiştir.
- Başlıklarda, açıklamalarda, etiketlerde ve kurallarda arama ("Search for a game, a family, a rule…").
- Sıralama: aileye göre gruplu, alfabetik A→Z, artan zorluk, önce oynanabilirler.
- Ailelere göre filtreler ve "★ Playable only" filtresi.
- Oyuncu sayısı, dönem, zorluk içeren oyun kartı; favori olarak işaretleme (★).
- Günün oyunu ve bir istatistik sayacı (oyunlar, oynanabilir olanlar, aileler, oynanan eller).
- Bilgisayara karşı Septica, Macao, Popa Prostul, War, Crazy Eights ve Texas Hold'em için **oyun başına yerel istatistikler** (galibiyet / beraberlik / mağlubiyet; Texas Hold'em'de maç başına), masa çubuğunda gösterilir. Yalnızca bu aygıtta `localStorage` içinde saklanır (try/catch). Blackjack (bankanın oyun sonu yoktur) ve Klondike'de böyle istatistikler yoktur; çevrimiçi iki kişilik oyunlar sayılmaz.
- **Yapay zekâ zorluk düzeyleri: YOK** (iskambil oyunu motorlarında derinlik veya ayarlanabilir rastgelelik gibi güç parametreleri yoktur), bu nedenle doğrulanmamış düzeyler eklenmedi. **Cruce**: eklenmedi, kurallar en az 2 kaynaktan doğrulanmadı.
- Masada erişilebilirlik: kart adları Romence ve oyun mesajlarının ekran okuyuculara duyurulması.
- Oynanabilir her oyunun kartında bir **▶ Play** düğmesi; çıkmak için **Close** / ✕ / **Esc**.

## Kullanım kılavuzu

1. Sayfayı açın; üstte istatistikleri ve günün oyununu görürsünüz.
2. Arama alanında arayın veya çiplerden bir aile seçin; sıralama listesinden sırayı değiştirin.
3. Kurallarını içeren kartı açmak için bir oyuna tıklayın. Favori olarak işaretlemek için kartta ★ düğmesine basın.
4. Oyun "Playable" olarak işaretliyse **▶ Play** düğmesine basın ve masadaki yönergeleri izleyin.
5. Kartı veya oyun masasını **Close**, ✕ veya **Esc** ile kapatın.
6. Üst köşedeki "▶ N rounds" sayacı kaç el başlattığınızı gösterir.

## Uyarı

Oyunlar ("Casino & betting" ailesinden Blackjack ve Texas Hold'em dahil) sanal fişlerle eğitsel simülasyonlardır; gerçek para yatırılmaz. Para için kumar bağımlılık yapabilir ve yetişkinlere yöneliktir. Oynanabilir oyunlardaki rakipler yerel programlardır (uygulama bunlara "local AIs" der); uygulama alt bilgide bir not gösterir.

## Gizlilik ve ağ

- **Yerel depolama (localStorage):** `carti-de-joc.` önekli iki anahtar, `carti-de-joc.fav` (favori oyunlar) ve `carti-de-joc.played` (el sayısı). Hiçbir yere gönderilmezler.
- **Ağ:** `fetch` isteği, harici betik, yazı tipi veya görsel yoktur. Sayfa yalnızca tıklamayla açılan bağlantılar içerir: Șah fără frontiere (alexio.tf), Buy Me a Coffee. Sayfada kısıtlayıcı bir CSP ilkesi vardır (`default-src 'self'`). Telemetri yoktur.

## Yerelde / çevrimdışı çalıştırma

`index.html` dosyasını indirin ve tarayıcıda açın; internet gerekmez (harici bağlantılar için gerekir).

## Lisans

MIT Lisansı — bkz. `LICENSE` dosyası. `index.html` içindeki üstbilgi ve arayüzdeki metin aynı lisansı belirtir (arayüzdeki önceki bir "CC-BY-SA 4.0" ibaresi, çelişkiyi gidermek için 2026-10-11 tarihli denetimde kaldırıldı).

## Ticari markalar

Oyun adları sahiplerinin ticari adlarıdır ve betimleyici olarak kullanılmıştır; proje bunlarla bağlantılı değildir.

## Denetim

Denetim: 2026-10-10 — Playwright ve axe-core ile doğrulandı (o sırada yedi oyunun kataloğu, kartları ve masaları); kodda doğrulandı: `fetch` yok, CSP `default-src 'self'`. Düzeltildi: odaklanabilir dekoratif bir onay kutusu (axe serious); kumar oyunları hakkında bir uyarı eklendi.

## Yazar

Alexio — Alexandru-Ionuț Chiuță, Centrul StrING (uygulamada belirtildiği gibi). İletişim: alexio@trom.tf

## Özet

Cărți de joc fără frontiere, ailelere göre gruplanmış 17 iskambil oyunundan oluşan, arama, sıralama, favoriler ve oynanabilir sekiz oyun (Klondike Solitaire, War, Popa Prostul, Macao, Crazy Eights, Septică, Blackjack, Texas Hold'em) içeren tek dosyalık bir atlastır. localStorage içinde yalnızca favorileri ve oynanan oyun sayacını saklar ve hiçbir harici kaynak yüklemez. Arayüz Romencedir. MIT lisanslıdır (bkz. LICENSE).

## Yeni özellikler (v1.1.0)

- **Ağ üzerinden iki kişilik oyun** (Crazy Eights kartındaki "Play two-player, over the network" düğmesi): iki kişi arasında bir maç, ikisi için aynı dağıtım (ortak seed), rakibin eli gizli kalır, sırasız hamleler reddedilir. Bağlantı doğrudan iki tarayıcı arasında kurulur (WebRTC), bize ait sunucu yoktur: seçtiğiniz herhangi bir kanaldan metin veya QR kod olarak iki metin (offer/answer) değiş tokuş edersiniz. Varsayılan olarak hiçbir STUN sunucusuyla iletişim kurulmaz; yalnızca isterseniz bağlantı penceresinde elle bir tane girilebilir. Bağlantı kesilirse uygulama bunu gösterir ve oyunu hamle günlüğünden sürdürebilir.
- Oyun kataloğunda **yerel arama** (FFF.search): kural ve açıklama metinlerinde diakritik işaretler olmadan veya küçük yazım hatalarıyla bile sonuç bulur; ağ yok.
- Kuralların **sesli okunması** ("Listen" düğmesi, FFF.tts), ses seçimiyle.
- Ortak takım (core, label, bundle, qr, p2p, tts, search): sürüm etiketi, .fff.json yedeği.
- Yeni metinler uygulamanın tüm dillerindedir (i18n sisteminin bulunduğu yerde hu/de dahil); otomatik çeviriler anadili konuşanlarca doğrulanmamıştır.
- Testler: `tests/fff-r8.test.mjs` (ağ engelli, gerçek iletişim kutusu üzerinden bağlanan iki bağlam, 1280 ve 360 px'te axe 0 ihlal).

## Geçmiş / Değişiklik günlüğü

- 1.2.9 — 2026-10-23: Düzeltme: ağ üzerindeki Crazy Eights'ta, bir 8'den sonra geçersiz bir takımla (ör. 1.5) yapılan hamle artık reddediliyor (eskiden kabul ediliyordu); CSP karması yeniden hesaplandı.
- 1.2.8 — 2026-10-23: Depolama anahtarları artık uygulama önekini taşıyor (`carti-de-joc.lang`, `carti-de-joc.fav`, `carti-de-joc.played`); mevcut veriler (dil, favoriler, oynanan eller) açılışta otomatik olarak taşınıyor ve eski `.fff.json` kopyaları hâlâ içe aktarılabiliyor. fff-kit 1.2.0: öneksiz depolama düzeltildi
- 1.2.6 — 2026-10-22: fff-kit 1.1.4: dokunma hedefleri ve asgari metin boyutu
- 1.2.5 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600.000 yineleme, tıklama hırsızlığına (clickjacking) karşı koruma
- 1.2.4 — 2026-10-22: mobil ve erişilebilirlik cilası: metin en az 12 px ve dokunma hedefleri en az 24 px. her denetimde görünür klavye odağı.
- 1.2.3 — 2026-10-22: Çeviri düzeltmesi: şeffaflık panelindeki açıklama (ve ad) artık arayüz dilini izliyor.
- 1.2.2 — 2026-10-22: **düzeltme**: sayfa başlığı ve ana başlık artık seçilen dili izliyor.
### 14 Ekim 2026 (v1.1.0)
- Yeni: Crazy Eights'ta ağ üzerinden iki kişilik oyun, diakritik ve yazım hatalarına toleranslı yerel arama, kuralların sesli okunması, ortak takım, testler.

### 12 Ekim 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: sürüm ve son güncelleme tarihi uygulamada gösteriliyor

### 11 Ekim 2026
- Masadaki kartlar artık köşedeki tekrarlanan metin yerine Romence erişilebilir bir ada sahip ("kupa kızı", "3 karo", "Kapalı kart"); tıklanabilen kartlar düğmedir (role `button`, Enter/Space), diğer görseller (role `img`).
- Oyun masası mesajları ("Your turn.", "Choose the stake…") canlı bir bölge (live region) aracılığıyla ekran okuyuculara duyurulur (Solitaire, Macao, Blackjack, Septică üzerinde doğrulandı).
- Yeni oynanabilir oyun: bilgisayara karşı bire bir **Crazy Eights (Opt nebun)** (7 kart, 8 = renk seçimli joker, geçerli bir kart bulana kadar çekme); 40 otomatik oyunla test edildi (52 kart korundu, her oyun bitti). Artık 17 oyunun 8'i oynanabilir.
- CSP: SHA-256 karmasıyla `script-src` (iki betik), `'unsafe-inline'` olmadan.
- Blackjack: **split** eklendi (yalnızca bir kez, eşit değerli kartlar; bölünen as yalnızca bir kart alır), krupiye As gösterdiğinde 2:1 **insurance** ve her ele çift bahis; sabit ellerle doğrulandı (ödemeler, banka, beraberlikler).
- Mobilde bağış hapı varsayılan olarak küçük bir ♥ düğmesidir (dokunulunca genişler) ve sayfa, içeriği örtmemesi için alt boşluğa sahiptir; denetimleri artık klavyeyle erişilebilir.
- İçerik `<main>`/`<header>` içine sarıldı; pencereler (kart, masa) dialog rolüne sahip; başlık sırası düzeltildi (axe: 0 ihlal).
