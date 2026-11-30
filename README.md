# Royal Hold'em 3D

🇹🇷 Tarayıcıda çalışan, 3 boyutlu, tek oyunculu **No-Limit Texas Hold'em** poker oyunu.
🇬🇧 A single-player, 3D **No-Limit Texas Hold'em** poker game that runs in the browser.

Kurulum gerekmez: tek bir `index.html` dosyası. · No install: just one `index.html` file.

---

## 🇹🇷 Türkçe

### Özellikler
- **4 kumarhane, 8 masa:** Harbor Club, Emerald Palace, Golden Palace ve Royal Riviera. Her masanın kör seviyesi, buy-in'i ve giriş ücreti farklı. Kasan büyüdükçe pahalı masalar açılır.
- **Yapay zekâ rakipler:** Her karar Monte Carlo simülasyonuyla hesaplanan kazanma şansına, pot oranlarına ve oyuncunun kişiliğine (sıkı/gevşek, agresif, blöfçü) göre veriliyor. Üst kumarhanelerde rakipler daha az hata yapar.
- **Adil dağıtım:** Her elde tek bir 52 kartlık deste, tarayıcının kriptografik rastgele sayı üreticisi (`crypto.getRandomValues`) ve Fisher–Yates algoritmasıyla karıştırılır. Ana pot ve yan potlar kurallara uygun dağıtılır.
- **Birinci şahıs 3D görünüm:** Masaya eğilip ortadaki kartlara bakabilir, elindeki kartları kaldırabilir, bileğindeki saate bakabilirsin.
- **Saat mağazası:** Kazandığın parayla yedi farklı saat alıp bileğine takabilirsin.
- **Prosedürel müzik:** Her masanın kendi müziği var; masanın riski arttıkça ve elde gerilim yükseldikçe müzik de gerginleşir.
- **Kolaylıklar:** Pas verince eli atla, sıran gelene kadar hızlandır.
- **TR / EN dil desteği.**

### Nasıl oynanır?
1. `index.html` dosyasını çift tıklayarak tarayıcıda (Chrome, Edge, Firefox) aç.
2. Lobiden bir masa seç ve **Otur**'a bas.
3. Kontroller:

| Tuş | İşlev |
|---|---|
| F | Pas |
| C | Kontrol / Gör |
| R | Yükselt |
| B | Masaya eğil (ortadaki kartlar) |
| Space | Elindeki kartları kaldır / bırak |
| W | Saate bak |
| N | Eli atla / sırama atla |

İlerlemen tarayıcının yerel hafızasında (`localStorage`) saklanır. Tarayıcı verilerini silersen ilerleme de silinir.

> İlk açılışta internet bağlantısı gerekir: 3D motoru (three.js), yazı tipleri ve karakter modelleri internetten yüklenir.
> Dosyayı çift tıklayınca açılmazsa klasörde bir yerel sunucu başlat: `python -m http.server 8000`, sonra `http://localhost:8000` adresini aç.

### İnternette yayınlama (GitHub Pages)
1. Bu dosyaları bir GitHub deposuna yükle.
2. Depoda **Settings → Pages** bölümüne git.
3. **Source** olarak `Deploy from a branch`, dal olarak `main` ve klasör olarak `/ (root)` seç, **Save**'e bas.
4. Bir dakika içinde oyun `https://KULLANICI-ADIN.github.io/DEPO-ADI/` adresinde oynanabilir olur.

---

## 🇬🇧 English

### Features
- **4 casinos, 8 tables:** Harbor Club, Emerald Palace, Golden Palace and Royal Riviera, each table with its own blinds, buy-in and entry fee. Pricier tables unlock as your bank grows.
- **AI opponents:** Each decision is based on Monte Carlo win-probability estimates, pot odds and the player's personality (tight/loose, aggressive, bluffer). Opponents make fewer mistakes at higher casinos.
- **Fair dealing:** Every hand uses a single 52-card deck shuffled with the browser's cryptographic RNG (`crypto.getRandomValues`) and Fisher–Yates. Main and side pots are split correctly.
- **First-person 3D view:** Lean over the board, lift your hole cards, check the watch on your wrist.
- **Watch shop:** Spend your winnings on seven different watches and wear them.
- **Procedural music:** Each table has its own music that grows tenser with the stakes and with the action in the hand.
- **Quality of life:** Skip the hand after folding, fast-forward to your turn.
- **TR / EN language support.**

### How to play
1. Open `index.html` in your browser (Chrome, Edge, Firefox).
2. Pick a table in the lobby and press **Sit**.
3. Controls: **F** fold · **C** check/call · **R** raise · **B** lean over the board · **Space** lift/drop cards · **W** check watch · **N** skip.

Progress is stored in the browser's `localStorage`.

> An internet connection is needed: three.js, fonts and character models are loaded from public CDNs.
> If double-clicking doesn't work, run a local server in the folder: `python -m http.server 8000` and open `http://localhost:8000`.

### Publishing (GitHub Pages)
**Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.** The game will be live at `https://YOUR-USERNAME.github.io/REPO-NAME/`.

---

## Üçüncü taraf içerikler / Third-party assets
Bu dosyalar depoya dahil değildir; oyun çalışırken herkese açık CDN'lerden yüklenir.
These are not included in the repository; they are loaded from public CDNs at runtime.

| İçerik / Asset | Kaynak / Source | Lisans / License |
|---|---|---|
| three.js (3D motoru / engine) | [threejs.org](https://threejs.org) | MIT |
| Cinzel, Outfit (yazı tipleri / fonts) | [Google Fonts](https://fonts.google.com) | SIL Open Font License |
| Karakter modelleri / Character models (`readyplayer.me.glb`, `Michelle.glb`) | [three.js örnek modelleri / examples](https://github.com/mrdoob/three.js/tree/dev/examples/models/gltf) | Ready Player Me ve / and Mixamo kullanım şartları / terms |

Oyundaki saatler, kumarhaneler ve oyuncu isimleri kurgusaldır; gerçek bir marka veya kişiyle bağlantısı yoktur. Oyunda gerçek para kullanılmaz.
All watches, casinos and player names are fictional and not affiliated with any real brand or person. No real money is involved.

## Lisans / License
Oyunun kodu MIT lisansıyla paylaşılmıştır, ayrıntılar için [LICENSE](LICENSE) dosyasına bak.
The game code is released under the MIT License, see [LICENSE](LICENSE).
