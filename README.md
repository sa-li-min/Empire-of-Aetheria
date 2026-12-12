# 🗺️ DIREKTORI CODE - WORLD CONFLICTS / EMPIRE OF AETHERIA

> Cara guna: Cari Kod dalam fail ni -> Buka `index.html` -> Tekan `Ctrl+F` -> Taip Kod tu, contoh `B034` -> Terus lompat ke kod tu.
>
> **Peraturan:** Jangan ubah kod lain. Ubah 1 kod sahaja bila disuruh.

| Kod | Maksud |
| --- | --- |
| **A** | Page / Skrin |
| **B** | Button |
| **F** | Fungsi |
| **D** | Data |

---

## A - PAGE / SKRIN

| Alamat Code | Fungsi / Perkara |
| --- | --- |
| A001 | Home - Page utama, Daily Quest, Latest Reports |
| A002 | Login / Register - Daftar akaun |
| A003 | Map - World Map 100x100, Minimap, Jump, Attack |
| A004 | Village - Resources, Collect, Upgrade Town Hall |
| A005 | Barracks - Train Troops |
| A006 | Market - Exchange Market, Buy / Sell, Order Book |
| A007 | Hero - Hero stats, Train Hero |
| A008 | Craft - Blacksmith, Craft Iron Sword / Leather Armor |
| A009 | Barter - Player-to-Player Barter |
| A010 | Reports - Battle + Market Reports, Filter, Delete |
| A011 | Premium - Premium QoL Only, NOT Pay-to-Win |
| A012 | BottomNav - Menu bawah, icon sahaja, fixed |
| A013 | Header - Atas sticky, nama game + resources + countdown |

---

## B - BUTTON

### B001 - B011 : BottomNav

| Alamat Code | Fungsi / Perkara |
| --- | --- |
| B001 | BottomNav - Home |
| B002 | BottomNav - Login + Home Play Now - Register Free |
| B003 | BottomNav - Map |
| B004 | BottomNav - Village |
| B005 | BottomNav - Army / Barracks |
| B006 | BottomNav - Market |
| B007 | BottomNav - Hero |
| B008 | BottomNav - Craft |
| B009 | BottomNav - Barter |
| B010 | BottomNav - Reports + Home Open All Reports |
| B011 | BottomNav - Premium |

### B012 - B044 : Button Dalam Page

| Alamat Code | Fungsi / Perkara |
| --- | --- |
| B012 | Home - Claim Daily Quest +100 Gold, +50 XP |
| B013 | Home - (Rizab) |
| B014 | Login - Create Account & Play |
| B015 | Map - Jump ke koordinat X,Y |
| B016 | Map - Pan Kiri |
| B017 | Map - Pan Kanan |
| B018 | Map - Pan Atas |
| B019 | Map - Pan Bawah |
| B020 | Map - Center Me |
| B021 | Map - Minimap tap to jump |
| B022 | Map - Attack This Tile |
| B023 | Reports - Filter All |
| B024 | Reports - Filter Battle |
| B025 | Reports - Filter Market |
| B026 | Reports - Mark All As Read |
| B027 | Reports - Delete Read |
| B028 | Reports - Clear All (tekan 2 kali) |
| B029 | Reports - Delete One Report (icon dalam card) |
| B030 | Reports - Open Report (tap card) |
| B031 | Village - Collect Resources (+Weather Bonus) |
| B032 | Village - Upgrade Town Hall - 20s |
| B033 | Barracks - Train Troop (Infantry / Archer / Cavalry / Siege) |
| B034 | Market - Buy Now (Instant Trade) |
| B035 | Market - Sell Now (Instant Trade) |
| B036 | Market - Place Buy Order (Limit Order) |
| B037 | Market - Place Sell Order (Limit Order) |
| B038 | Market - Tap Price dalam Order Book - isi mPrice |
| B039 | Market - Cancel Order (My Orders) |
| B040 | Hero - Train Hero - 10s - +20 XP |
| B041 | Craft - Craft Iron Sword - 15s |
| B042 | Craft - Craft Leather Armor - 12s |
| B043 | Barter - Create Barter Offer |
| B044 | Premium - Activate Premium (Demo) |

---

## F - FUNGSI

| Alamat Code | Fungsi / Perkara |
| --- | --- |
| F001 | show(id) - Tukar page, highlight BottomNav, scroll atas |
| F002 | update() - Update semua paparan resources, hero, troops, weather |
| F003 | setStatus(id,msg) - Tulis statusLine |
| F004 | getTime(base) - Kira masa, Premium -25%, Storm +20% |
| F005 | startTask(name,baseTime,type,extra) - Mula queue Building / Craft / Hero |
| F006 | train(u) - Train askar, tolak Gold, masuk queue |
| F007 | renderMini() - Countdown kecil dalam header + button + attackList |
| F008 | finishTask(q) - Bila queue habis, bagi reward |
| F009 | weatherLeft() - Kira baki masa cuaca, format HH:MM:SS |
| F010 | renderWeather() - Papar cuaca + kesan + quest |
| F011 | renderTroops() - Papar kad askar dalam Barracks |
| F012 | collect() - Collect Wood/Clay/Iron/Crop/Gold, Rain +10% |
| F013 | completeQuest() - Claim Quest +100 Gold, +50 XP |
| F014 | register() - Simpan username, tukar nama village/hero |
| F015 | buyPremium() - Aktifkan Premium |
| F016 | barter() - Buat barter offer, tulis dalam barterLog |
| F017 | buildMap() - Bina grid Map 10x10 + Minimap + dots |
| F018 | terrainFor(x,y) - Tentukan rupa tile kosong |
| F019 | pan(dx,dy) - Gerak view Map |
| F020 | centerMe() - Center Map kat village sendiri |
| F021 | jumpTo() - Lompat Map ke X,Y yang ditaip |
| F022 | minimapJump(e) - Tap Minimap - lompat Map |
| F023 | attackSelected() - Hantar army ke tile yang dipilih |
| F024 | seedMarket() - Isi awal Order Book dengan bot |
| F025 | botTick() - Bot tambah order baru setiap 25s |
| F026 | renderMarket() - Papar Order Book, harga, My Orders |
| F027 | usePrice(p) - Tap harga Order Book - isi mPrice |
| F028 | buyNow() - Beli terus dari Sell Orders, fee 5% |
| F029 | sellNow() - Jual terus ke Buy Orders, fee 5% |
| F030 | placeOrder(side) - Limit Order Buy/Sell, match kalau harga kena |
| F031 | cancelOrder(res,side,id) - Cancel order, refund Gold / Resource |
| F032 | pushReport(r) - Masuk report baru, naik badge, update Home |
| F033 | addReport(q,lootGold,lootXp) - Buat Battle Report |
| F034 | addMarketReport(action,res,amt,goldChange,fee) - Buat Market Report |
| F035 | renderReports() - Papar senarai Reports ikut filter |
| F036 | openReport(i) - Buka detail report, tanda read |
| F037 | setFilter(f) - Tukar filter All / Battle / Market |
| F038 | updateBadge() - Update nombor badge merah kat Reports |
| F039 | deleteOne(i,e,fromDetail) - Padam 1 report |
| F040 | deleteRead() - Padam semua report yang dah dibaca |
| F041 | clearAllReports() - Padam semua report, kena tekan 2 kali |
| F042 | markAllRead() - Tanda semua report dah dibaca |

---

## D - DATA

| Alamat Code | Fungsi / Perkara |
| --- | --- |
| D001 | S - Data Player: resources, troops, xp, lvl, cuaca, premium, posisi |
| D002 | units - Data Askar: atk, def, spd, carry, cost, time, icon |
| D003 | market - Data Market: last price, buys, sells |
| D004 | queues - Data Queue: semua task yang tengah jalan |
| D005 | reports - Data Reports + unread + filter + clearArmed |
| D006 | worldData - Data World 100x100: player + NPC |
| D007 | viewX / viewY - Data Viewport Map: mana Map tengah tunjuk |
| D008 | weatherEnds - Data masa cuaca akan tukar |

---

## Fail Dalam Repo Ni

| Fail | Untuk Apa |
| --- | --- |
| `index.html` | Game penuh + komen direktori dalam kod |
| `README.md` | Fail ni - senarai direktori untuk rujuk |

> Tip: Dalam `index.html`, tekan `Ctrl+F` dan taip `B034`, `F007`, `A006` - dia terus lompat ke tempat tu sebab komen direktori dah diselit dalam kod.
