# PROJE.md — Blöf Ruleti (Rus Ruleti PWA)

> **YAPAY ZEKA İÇİN ZORUNLU KURAL (en üstte, ilk bunu oku):**
> Bu dosya projenin "hafızasıdır". Projede **her değişiklik yapıldığında** (özellik ekleme, hata düzeltme, kural değişikliği, dosya ekleme/silme, ağ/protokol değişikliği, sürüm artışı) **bu dosya da aynı cevapta güncellenmelidir.**
> 1. Kodu baştan analiz etmeden önce bu dosyayı oku; sadece değişen yerlere bak.
> 2. Değişiklik yaptıysan: ilgili bölümü düzelt, **§12 Değişiklik Günlüğü**'ne tarihli satır ekle, `sw.js` içindeki cache sürümünü artırdıysan **§2**'deki sürüm numarasını güncelle.
> 3. Güncellenmiş `PROJE.md`'yi her zaman diğer dosyalarla birlikte kullanıcıya ver.
> 4. Kodla bu dosya çelişirse **kod doğrudur**; dosyayı koda göre düzelt ve günlüğe not düş.
> 5. Bu dosyaya sadece gerçekten kodda olan şeyleri yaz; tahmin yazma. Planlanan ama yapılmamış işler yalnızca **§11**'e girer.

_Son güncelleme: 2026-12-23 — Blackjack, skor, bağlantı ve oda düzeltmeleri_

---

## 1. Proje özeti

- **Ad:** Blöf Ruleti (kısa ad: "Rus Ruleti" / iOS başlığı "Rus Ruleti").
- **Ne:** İki kişilik, **ayrı telefonlardan internet üzerinden** oynanan, yatay (landscape) çalışan bir **PWA** (ana ekrana eklenen web uygulaması). Sunucu yok; eşleşme oda koduyla yapılır.
- **Oyunlar (lobide seçilir):**
  - 🔫 **Blöf Ruleti** (varsayılan, mod `b`) — Liar's Bar tarzı kart blöfü + her kayıpta tabanca tetiği.
  - 🃏 **Gin Rummy** (mod `g`) — 2 kişilik, sürükle-bırak arayüzlü.
  - ♠ **Blackjack** (mod `j`) — iki oyuncu karşılıklı (§6b).
- **Temalar:** Klasik, Yılbaşı, Halloween, Yaz (renk + dekor + canvas parçacık/hayvan animasyonları).
- **Dil:** Arayüz tamamen Türkçe (`<html lang="tr">`).
- **Hedef cihaz:** Kullanıcının iPhone'u (Safari → "Ana Ekrana Ekle"). Kullanıcı sadece telefon/tabletten çalışıyor, bilgisayar yok. Arkadaşlarıyla GitHub (Pages) üzerinden yayınlayıp oynuyor.
- **Geliştirme tarzı:** "Vibe coding" — kullanıcı kod yazmıyor, yapay zekadan **dosya olarak** teslim alıyor.

## 2. Dosyalar

| Dosya | Boyut (yakl.) | Görev |
|---|---|---|
| `index.html` | ~62 KB, 497 satır | **Tüm uygulama**: CSS + HTML + JS tek dosyada. Bağımlılık/derleme yok. |
| `sw.js` | <1 KB | Service worker. Önbellek adı **`rus-ruleti-v13`**. Strateji: önce ağ (`cache:'no-cache'`), olmazsa önbellek. Sadece aynı origin GET istekleri. |
| `manifest.webmanifest` | <1 KB | PWA bildirimi: `display: standalone`, `orientation: landscape`, renkler `#100d0b`, 3 ikon. |
| `icon.png` | 512×512 | Ana ikon + `apple-touch-icon`. |
| `icon-192.png` | 192×192 | Favicon + manifest. |
| `icon-maskable.png` | 512×512 | Manifest maskable ikon. |
| `PROJE.md` | — | Bu dosya. |

İkon görseli: koyu kahve zemin, üç oyun kartı (♥ / ♠ As / ♠) ve önünde 6 yuvalı gri tabanca silindiri (altın halkalı).

**Yeni dosya eklenirse:** `sw.js` içindeki `A` (önbellek listesi) dizisine ekle ve `C` sürümünü artır.

## 3. Mimari

- Saf **ES5 tarzı JavaScript** (`var`, `function`, `.forEach`; ok fonksiyonu/`let` kullanılmıyor — bu stile uy). Frameworks yok.
- Kısa yardımcılar: `$(id)` = `getElementById`, `sh(a)` = karıştır, `rnd(a,b)`.
- **Ev sahibi (host) otoriter model:**
  - `seat===0` = oda kuran (host). Oyun durumu `G` **sadece onda** tutulur, tüm kurallar onda çalışır (`act`, `gact`).
  - `seat===1` = katılan. Sadece host'tan gelen **görünüm (view)** alır (`V`), eylemlerini `send()` ile host'a yollar.
  - `view(s)` / `gv(s)` her oyuncuya **sadece kendi elini** + rakibin kart sayısını gönderir. Silahın mermi yeri (`b`) görünümlere **konmaz** (hile engeli).
  - Host kendi görünümünü yerelde `render(view(0))` / `grender(gv(0))` ile çizer; `G.v` sürüm sayacı artar, eski sürüm görünümler (`m.view.v > V.v` kontrolü) yok sayılır.
- Mesaj türleri (`m.t`): `join`, `sync` (katılan yeniden senkron ister), `a` (eylem), `v` (görünüm, `to:1`), `sig` (WebRTC sinyali). Her mesajda `mi` (benzersiz id, tekrar engeli `seen[]`) ve `fr` (gönderen `cid`, kendi mesajını yok sayma) vardır.
- Oda kodu: 5 karakter büyük harf/rakam (`go(0)`); katılma kutusu `maxlength=6`.

## 4. Ağ katmanı (tek oyun için çok kanallı yedekli)

`tx(m)` mesajı aynı anda birden fazla yoldan yollar; `rx(s)` hepsinden gelenleri tekilleştirir:

1. **WebRTC DataChannel** (`dcOpen`) — host, bağlantı kurulunca teklif (`offer()`) başlatır; STUN: Google + Cloudflare. Açık olsa da mesajlar yedek olarak BroadcastChannel + MQTT'den de gider (`mi` ile tekilleşir); oyun mesajları MQTT yoksa ntfy'ye de yollanır. `send()` görünüm değişmezse açık DC olsa da 3 kez yeniden dener. Sinyalleşme diğer kanallardan geçer. Arayüzde "⚡ Direkt bağlantı" yazar.
2. **BroadcastChannel** (`rr-<oda>`) — aynı cihazdaki sekmeler (test için).
3. **MQTT over WSS** — elle yazılmış minimal MQTT 3.1.1 istemcisi (`mcon`, `mparse`, `mpk`, `mst`, `mev`). Konu: `rrg/<oda>`. Brokerlar: `broker.emqx.io:8084`, `broker.hivemq.com:8884`, `test.mosquitto.org:8081`, `mqtt.eclipseprojects.io:443`. Kopunca üstel geri çekilmeyle yeniden bağlanır.
4. **ntfy.sh** — `rr-<oda>` konusu; SSE (`sse()`), WebSocket (`wsn()`) ile dinleme, **HTTP POST** (`post()`/`pump()`) yalnızca hiçbir MQTT bağlı değilse yedek gönderim.
5. Durum etiketi `#net` (üstte küçük): "⚡ Direkt bağlantı" / "🌐 Bağlı (n kanal)" / "⏳ Bağlanıyor…". `setInterval(net,2000)`.

Dayanıklılık: katılan taraf `sync` ile periyodik (9–12 sn) ve sekme görünür olunca yeniden görünüm ister; `send()` başarısızsa 3 kez yeniden dener.
**Dikkat:** Bu halka açık ücretsiz servislere bağlı; biri kapanırsa diğerleri yedek olur. Oda "gizliliği" sadece kodun tahmin edilemezliğine dayanır.

**Oda kilidi ve skor:** Her cihazın kalıcı kimliği `pid` (`localStorage['rr-pid']`), her mesajda `m.pid`. Host ilk katılanın kimliğini `opid`'e yazar; `allow()` başkasının mesajlarını reddeder ve `full` yollar ("Oda dolu"). Katılan yalnızca kendi `pid`'ini taşıyan mesajları kabul eder. Güvenlik sınırı: halka açık kanalları dinleyen biri mesajları yine okuyabilir.
Skor `SC=[0,0]` host bellekte tutar (kazanılan el sayısı; berabere skor vermez). Host sayfayı yenilerse sıfırlanır.

## 5. Blöf Ruleti — kurallar ve durum makinesi

**Desteler/kartlar:** 18 kart, id 0–17. `face(id)`: 0–3 = K (Kral), 4–7 = Q (Kraliçe), 8–11 = J (Vale), 12–15 = A (As), 16–17 = **X (Joker)**. Renk/sembol: `SU=['♠','♥','♦','♣']`, `id%4`. Her oyuncuya **5 kart** dağıtılır (kalan 8 kart kullanılmaz).

**Masa kartı:** her el rastgele K/Q/J/A (`G.table`). Ortadaki "MASA" kartında gösterilir.

**Faz (`G.phase`):** `wait` → `play` → `shoot` → `after` (güvenli) / `over` (ölüm).

**Sıra (`play`):** Sıradaki oyuncu ya
- **AT:** 1–3 kart seçip yüzü kapalı orta alana atar (`a:'play'`), sıra rakibe geçer; ya da
- **BLÖF!:** rakibin son attığı kartlara itiraz eder (`a:'call'`; yalnızca `G.last` varken).
- **Zorunlu blöf (`forced()`):** sıradaki oyuncunun eli boşsa **veya** son atan oyuncunun eli boşsa AT kapanır, BLÖF demek zorunludur.

**Çözüm:** Atılan kartların **hepsi** masa kartı **veya Joker** ise "doğru söylemiş" (`ok`). Tetiği çekecek kişi (`G.sh`): doğruysa **blöf diyen**, blöfse **atan** (`okk ? s : G.last.by`).

**Tabanca (`nG()`):** `{b: rastgele 0–5 (mermi yuvası), p: 0 (sayaç)}`. `fire`: `p===b` ise **ölür** (oyun biter, `G.w` = diğeri), değilse `p++` (risk 1/6 → 1/5 → 1/4…, arayüzde `1/(6-p)`). Güvenliyse 3.9 sn sonra **tetiği çeken başlayarak** yeni el (`newRound(s)`). Mermi sayıları el boyunca korunur.

**Diğer eylemler:** `redeal` (⟳ düğmesi; yalnızca `play` fazında; `G.rq` ile istek açılır, rakip **Kabul** ederse yeni dağıtım, tabanca durumu aynı, `G.rd++`; `rno` reddeder/vazgeçer; hamle yapılırsa istek düşer), `again` (oyun bitince `startGame()`).

**Arayüz ritmi (istemci tarafı zamanlayıcılar):** `hold=1` → "BLÖF!" afişi ~1.5 sn, kartlar açılır; `hold=2` → silindir dönüş animasyonu + ses ~1.7 sn. Ölümde: `BANG` ses, ekran sarsıntısı, flaş, titreşim, tema metinleri (`TX`), `burst()` parçacıkları.

**Ekran düzeni (yatay, 3 satır grid):** üst = rakip (isim, mermi göstergesi, kapalı kartlar); orta = DESTE / MASA kartı / ORTA (atılanlar), durum yazısı (`#st`), silindir + ATEŞ ET; alt = kendi elin + `AT` / `BLÖF!` düğmeleri. Sağ üstte: ✕ çık, 🔊 ses, ⟳ eli yenile. Dikey tutulursa `#rot` "Telefonu yatay çevir" örtüsü çıkar.

## 6. Gin Rummy

- 52 kart, id 0–51: rütbe `id>>2` (0=As … 12=K), takım `id&3`. Kart değeri `dwv()` (As=1, 10/J/Q/K=10). Her oyuncuya **10 kart**, açık desteye 1 kart, kalan `stock`.
- Fazlar `G.ph`: `draw` (desteden `ds` veya açık desteden `dd` çek) → `disc` (kart at `dc` ya da **GİN** `kn`) → `show` (el sonu, kartlar açılır; `nx` ile yeni dağıtım, başlama sırası dönüşümlü).
- **GİN:** yalnızca atıştan sonra kalan **9 kartın deadwood değeri 0** ise (`bm(r).d>0` ise reddedilir). Knock/deadwood farkı puanlaması **yok**.
- `stock.length<3` olursa el **berabere** biter (`gDraw`).
- Per bulma: `ml()` (tüm olası setler/diziler), `bm()` (en iyi eşleşme, minimum deadwood, özyinelemeli), `ar()` (gösterim için dizilim).
- **UI:** `#gz` bir serbest masa alanı; kartlar sürüklenebilir (pointer events), konumları normalize `gp[id]` içinde tutulur, kart `gel[id]` DOM elemanları. Kart atmak = açık desteye (`#gdp`) bırakmak. Çekmek = desteden/açık desteden masaya sürüklemek (`gpd`). GİN! düğmesi (`#gKn`) "silahlanır", sonra bitirme kartı açık desteye sürüklenir.
- Skor `SC`'de tutulur (`gEnd`); `over` kullanılmıyor. Sağ üstte ses düğmesi `#gsnd`. `lay()` ve `fit()` yazılmış ama **kullanılmıyor** (ölü kod).

## 6b. Blackjack (ikili düello)

- Krupiye, fiş, bahis, bölme, sigorta **yok** (kullanıcı böyle istedi). Yalnızca **Kart çek** / **Dur**.
- Her elde karılmış 52 kart, oyuncu başına 2 kart. A = 1 ya da 11. Sıra sırayla: başlayan duruncaya kadar çeker, sonra diğeri; başlayan her el değişir.
- 21'i geçen anında kaybeder; 21 olan otomatik durur; ikisi de durunca 21'e yakın olan kazanır, eşitlik berabere. Kazanana +1 skor.
- Rakibin kartları el bitene kadar kapalı (görünüme gönderilmez).
- Kod: `jStart, jdeal, jadv, jact` (host), `jrender` (UI), DOM `#jk`. `G.k` eski hamleyi reddeder.

## 7. Arayüz, tema ve efektler

- **Tema:** `<html data-theme="xmas|hallo|summer">` (klasik = nitelik yok). Renkler CSS değişkenleri (`--bg --bone --steel --brass --line --g1 --g2 --b1 --b2 --d1 --d2 --w1 --w2 --flash --hot --tap`). `TC` tema → `theme-color` meta eşlemesi. Seçim `localStorage['rr-theme']`.
- **Dekor katmanları:** `.deco.d-xmas/.d-hallo/.d-summer` (ışık zinciri, örümcek ağı+sis, güneş ışınları+dalga).
- **Canvas `#fx`:** tema parçacıkları (kar, ateşböceği, kabarcık), tema hayvanları (`spawn()`: yarasa, hayalet, balık, denizanası, kirpi balığı, köpek balığı, balina, kaplumbağa, ahtapot, vatoz, denizatı, kayan yıldız) ve ölüm `burst()`. `prefers-reduced-motion` ve `still` ile kapanır.
- **Ses:** Web Audio sentezi (`tone`, `noise`, `SF`: card, ban, click, bang, beat) — ses dosyası yok. Sessiz modu `rr-mute`.
- **His:** `navigator.vibrate`, ekran uyanık kalsın diye `wakeLock` (ilk tıklamada).
- **Kart çizimi:** `mkc()` (Blöf), `gc()` (Gin); Joker mor/altın. Kart sırtı `.cb` (çapraz çizgili bordo).
- **localStorage anahtarları:** `rr-theme`, `rr-mode`, `rr-name`, `rr-mute`. Hepsi `try/catch` içinde.

## 8. PWA / dağıtım notları

- `manifest`: `start_url "./"`, `scope "./"` → alt klasörde (GitHub Pages `/repo/`) çalışır, tüm yollar **göreli**.
- iOS: `apple-mobile-web-app-capable`, `black-translucent` durum çubuğu, `viewport-fit=cover`, güvenli alan (`env(safe-area-inset-*)`) kullanılıyor.
- **Güncelleme davranışı:** SW "önce ağ" olduğu için çevrimiçiyken sayfa her açılışta taze çekilir; `skipWaiting` + `clients.claim` var. Yine de dosya listesi değişirse `sw.js`'deki `C` sürümünü artır.
- Oyun **internet gerektirir** (WebRTC/MQTT/ntfy). Çevrimdışı sadece arayüz açılır; tek telefondan oynama yok.
- HTML notu: `<head>` içinde `</head>` kapanışı yok (`</style>`'dan sonra doğrudan `<body>`); tarayıcılar tolere ediyor, istenirse düzeltilebilir.

## 9. Kod haritası (index.html içinde aranacak yerler)

| Ne aranır | Nerede |
|---|---|
| CSS (ortak, tema, Gin, efekt) | `<style>` blokları, en üst |
| Blöf Ruleti HTML iskeleti | `#app`, lobi `#lobby` |
| Gin HTML iskeleti | `#gr` |
| Tema/parçacık/hayvan | `mk, spawn, bat, fish… burst, frame, initFx, setTheme` |
| Ağ | `net, mcon, mparse, wsn, sse, post, pump, tx, rx, conn, offer, sig, mkpc` |
| Blöf kuralları (host) | `forced, view, push, newRound, startGame, act` |
| Mesaj yönlendirme | `onMsg, send` |
| Gin kuralları (host) | `gv, gpush, gDeal, gStart, gDraw, gEnd, gact` |
| Gin per hesabı | `dwv, ml, bm, fit, lay, ar` |
| Gin UI | `gc, gput, grender, gdown, gpd` |
| Ses/his | `ac, tone, noise, SF, sfx, vib` |
| Blöf UI | `mkc, backs, gun, updBtn, render, ban, spin, drawCyl` |
| Lobi akışı | `go`, düğmeler `#mk` `#jn` |

## 10. Bilinen sınırlar / dikkat edilecekler

- Blöf Ruleti'nde hostun tarafı bağlantıyı kaybederse oyun biter (durum yalnızca hostta).
- Brokerlar genel/ücretsiz; erişilemezse bağlantı gecikebilir.
- Skor oda ömrü boyunca geçerli (host yenilerse sıfırlanır).
- Kullanıcı tercihi: **önce test hali**, onaylayınca dosyalar; kullanıcı onaylamadan canlı dosyaları değiştirmek istemiyor.

## 11. Yapılacaklar / fikirler (henüz kodlanmadı)

> Sadece kullanıcının istediği ama kodda olmayan şeyler. Yapıldığında buradan silip §12'ye taşı.

- _(Şu an planlanan iş yok.)_

## 12. Değişiklik günlüğü

> En yenisi en üstte. Biçim: `AAAA-AA-GG — ne değişti — etkilenen dosyalar — sw sürümü`

- 2026-12-23 — Blackjack sadeleştirildi: krupiye/fiş/bölme kaldırıldı, ikili düello — `index.html`, `PROJE.md` — sw: `rus-ruleti-v13`
- 2026-12-23 — Blackjack eklendi; iki eski oyuna skor; kopma dayanıklılığı; oda kilidi; eli yenilemeye rakip onayı; Gin ses düğmesi — `index.html`, `sw.js`, `PROJE.md` — sw: `rus-ruleti-v13`

- 2026-12-02 — Planlanan iş listesi ve ilgili sınır notları kullanıcı isteğiyle temizlendi — `PROJE.md` — sw: `rus-ruleti-v12`
- 2026-12-02 — `PROJE.md` oluşturuldu; mevcut kod (Blöf Ruleti + Gin Rummy, 4 tema, çok kanallı ağ) analiz edilip belgelendi, kodda değişiklik yok — `PROJE.md` — sw: `rus-ruleti-v12`
