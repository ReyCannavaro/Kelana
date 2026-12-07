# Kelana — Context, Vision & Product Blueprint

> **Status:** Concept & Architecture Blueprint (Pre-Implementation)  
> **Target Repo:** `https://github.com/ReyCannavaro/Kelana`  
> **Primary Goal:** Flagship Mobile Engineering Portfolio — Offline-First Geospatial, Real-Time Convoy Radar & Telemetry Geo-Journal.

---

## 1. Konteks Diskusi & Posisi Portofolio (`ReyCannavaro`)

Dokumen ini merangkum konteks diskusi perencanaan **Kelana** agar menjadi proyek mobile yang melengkapi celah (*engineering gaps*) dari portofolio publik yang sudah ada di GitHub `ReyCannavaro`:

| Repository | Stack | Fokus Engineering yang Sudah Ada |
|---|---|---|
| `dynamics` | Flutter + Cloudflare R2/D1 + Hive | Media/audio streaming, background audio playback, read-heavy offline cache, multi-platform (Android/iOS/Windows). |
| `urbangrow` / `urbangrow-eng` | Expo React Native + FastAPI + ESP32 | IoT dashboard telemetry, sensor history, actuator control, chatbot. |
| `vii` | Flutter + FastAPI + ML | Inspection mobile app + ML backend integration. |
| `BalanceLife` & `VeritasAI` | Expo React Native | AI-assisted student productivity / digital integrity apps. |
| `nusaexplore` | React (Web) | Platform web edukasi budaya Indonesia & mini-games. |

### Celah Engineering yang Ditutup oleh **Kelana**
Agar portofolio mobile terasa lengkap dari sudut pandang *Tech Lead / Recruiter* (bukan sekadar UI/CRUD), **Kelana** secara spesifik dibangun untuk membuktikan penguasaan di 4 area berikut:
1. **Write-Heavy Offline-First & Sync Engine** — Semua perekaman GPS, *geo-pins*, dan foto ditulis ke SQLite lokal dulu, lalu disinkronkan via *Outbox Queue* dengan *idempotency key* & *retry backoff* (berbeda dari `dynamics` yang sifatnya read-cache).
2. **Background Location Service & Motion Filtering** — Foreground Service (Android) / Background Location (iOS), filter *GPS jitter*, dan penyederhanaan path (**Douglas-Peucker**) agar polyline halus dan hemat baterai/storage.
3. **Real-Time Geospatial & Geofencing** — Streaming posisi anggota konvoi via **WebSocket**, *smooth marker interpolation*, deteksi radius *rally point* (geofence), dan ping darurat/regroup.
4. **Open Geospatial Stack** — Menggunakan **MapLibre** + **Vector Tiles** (support offline region caching, bebas ketergantungan billing Google Maps SDK) + standar ekspor/impor **GPX / GeoJSON**.

---

## 2. Visi Aplikasi: Ke Mana & Bagaimana Kelana Berkembang

### Visi Besar
> **"Menjadi pendamping perjalanan dan eksplorasi darat (*offline-first travel & convoy companion*) yang tetap andal saat sinyal hilang, dan menjaga rombongan tetap terhubung secara real-time saat sinyal ada."**

Di Indonesia—baik saat *touring* motor lintas kota, *road trip* jalur selatan/pegunungan, maupun *hiking* di jalur tanpa sinyal—masalah klasiknya selalu sama:
- Google Maps/WhatsApp Live Location mati kutu begitu masuk *blank spot*.
- Rombongan touring gampang terpecah di persimpangan tanpa tahu siapa yang tertinggal atau HP siapa yang baterainya kritis.
- Dokumentasi rute, foto momen di tengah jalan, dan statistik perjalanan tersebar di aplikasi terpisah (Strava, WA, Galeri, Maps).

**Kelana menyatukan ketiganya dalam satu sistem yang didesain dari awal untuk kondisi jaringan tidak stabil (*network-resilient*).**

### Tahapan Evolusi (3 Horizon)

#### Horizon 1 — Portfolio Flagship & Core Utility (MVP, 4 Minggu)
Fokus membuktikan eksekusi teknis yang tajam dan bisa langsung dicoba siapa saja lewat APK di GitHub Releases:
- Perekaman rute GPS akurat (background-safe) dengan **Telemetry Cockpit HUD**.
- **Live Convoy Room** berbasis kode/QR untuk pantau teman serombongan di peta.
- **Offline-First Geo-Journal** (foto + catatan tertambat ke koordinat) + **Outbox Sync Engine**.
- **Built-in GPX Route Simulator** supaya reviewer/recruiter bisa menguji seluruh fitur tracking, geofence, dan trip recap langsung dari kamar tanpa harus berkendara keluar rumah.

#### Horizon 2 — Community Touring & Trail Companion (Post-MVP)
Fokus memperkaya pengalaman eksplorasi nyata:
- **Offline Map Region Packs:** Download paket peta vektor per area/provinsi/gunung sebelum berangkat.
- **Smart Checkpoints & Hazard Pins:** Anggota konvoi bisa menandai titik di peta (*"Jalan Rusak"*, *"Tambal Ban"*, *"Warung/Rest Area"*, *"Spot Foto"*) yang langsung muncul di layar seluruh squad.
- **Convoy Leader Controls & ETA:** Pemimpin konvoi (*Road Captain*) bisa menentukan *Rally Point* (geofence tujuan); app otomatis menghitung jarak & perkiraan kedatangan tiap anggota ke titik kumpul.

#### Horizon 3 — Hardware/IoT & Edge Intelligence Bridge (Signature `ReyCannavaro`)
Menghubungkan Kelana dengan kekuatan lo di sistem IoT/ESP32 & AI:
- **BLE Hardware Companion:** Koneksi Bluetooth Low Energy ke modul **ESP32 LoRa / GPS Tracker** eksternal (atau *smart handlebar button*) supaya rombongan tetap bisa kirim ping posisi jarak dekat/menengah bahkan tanpa jaringan seluler sama sekali.
- **On-Device Route Insights:** Ringkasan perjalanan dan deteksi anomali kecepatan/berhenti terlalu lama (*auto-idle safety check*) secara lokal di perangkat.

---

## 3. Pengembangan Konsep Produk & Pengalaman Pengguna (UX)

### Target Persona Utama
1. **The Squad Rider / Road Tripper:** Komunitas motor/mobil yang butuh radar konvoi real-time, status baterai teman, dan tombol *Regroup* saat ada yang tertinggal.
2. **The Solo Explorer / Hiker:** Pendaki atau solo traveler yang butuh perekam trek `.gpx`, peta offline, dan jurnal foto berkoordinat tanpa menguras baterai.
3. **The Engineering Reviewer (Meta-Persona):** CTO/Tech Lead/Recruiter yang membuka repo `Kelana` dan menguji arsitektur kode, test suite, serta APK lewat mode simulasi GPX.

### Konsep Fitur Kunci yang Dikembangkan

#### 1. **Telemetry Cockpit HUD (Active Ride Mode)**
Mengadopsi estetika *dark tactical/telemetry* yang kontras tinggi (aman dilihat sekilas di luar ruangan / holder motor):
- **Live Metrics:** Kecepatan saat ini (`km/h`), *Average Speed*, *Total Distance*, *Elevation Gain*, dan *Elapsed Time*.
- **Signal & Sensor Strip:** Indikator akurasi GPS (`±4m`), status koneksi (`ONLINE / OFFLINE QUEUE: 3`), dan status baterai.
- **One-Thumb Action Bar:** Tombol besar *Pause/Resume*, *Drop Geo-Pin* (ambil foto/catatan cepat), dan *Regroup Ping*.

#### 2. **Squad Convoy Radar & Geofence Rally Point**
- **Ephemeral Room:** Buat room perjalanan dengan kode 6 karakter (mis. `KLN-482`) atau scan QR—tanpa wajib registrasi ribet untuk sekadar ikut konvoi.
- **Live Member Pills:** Di atas peta tampil daftar anggota beserta status: jarak dari kita (`1.2 km di belakang`), kecepatan, dan baterai (`18% ⚠`).
- **Rally Point Geofence:** Set titik kumpul dengan radius (mis. `150m`). Saat anggota masuk radius, status berubah jadi *Arrived* dan memicu notifikasi lokal.
- **Regroup / Tertinggal Ping:** 1 tap untuk memancarkan pulse merah di peta seluruh anggota dengan koordinat + timestamp terakhir.

#### 3. **Offline-First Geo-Journal & Outbox Sync**
- Saat user memotret atau menulis catatan di tengah perjalanan, data langsung masuk ke SQLite lokal dengan status `PENDING_SYNC`.
- Foto dikompres secara lokal (menghemat kuota dan mempercepat upload saat sinyal 4G/Edge muncul kembali).
- **Sync Inspector Drawer:** Layar kecil transparan yang memperlihatkan antrean sinkronisasi (`Synced`, `Pending`, `Retrying`), membuktikan secara visual bahwa engine *offline-first* benar-benar bekerja.

#### 4. **Shareable Trip Recap Card**
Setelah menekan *Finish Trip*, Kelana otomatis merender kartu statistik berdesain editorial (mini vector polyline rute + tanggal + jarak + durasi + top speed + jumlah foto pin) yang dapat di-export ke PNG untuk dibagikan ke Instagram Story atau WhatsApp.

#### 5. **GPX Replay Simulator (Developer & Reviewer Mode)**
Di menu *Settings > Developer Simulator*, tersedia beberapa preset rute `.gpx` (mis. *Surabaya → Bromo*, *Looping Jalur Pendakian*) yang bisa di-play dengan kecepatan `1x`, `5x`, atau `20x`. Simulator menyuntikkan koordinat mock ke pipeline GPS asli sehingga seluruh sistem (polyline, geofence, kalkulasi metrik, dan convoy broadcast) bisa diuji secara nyata dari dalam ruangan.

---

## 4. Arsitektur Teknis & Desain Sistem

### Arsitektur High-Level

```mermaid
flowchart LR
    subgraph Mobile["Mobile Client (Flutter + MapLibre)"]
        GPS["Background GPS & Simulator"] --> Filter["Accuracy Filter & Douglas-Peucker"]
        Filter --> LocalDB[("SQLite / Drift")]
        UI["Telemetry HUD & Map UI"] <--> LocalDB
        LocalDB --> Outbox["Outbox Sync Engine"]
        UI <--> WSClient["WebSocket Convoy Client"]
    end

    subgraph Edge["Cloudflare Edge Backend (Optional/Zero-Idle)"]
        WSClient <--> DO["Durable Object (Convoy Room Hub)"]
        Outbox --> Worker["Cloudflare Worker API"]
        Worker --> D1[("D1 / PostgreSQL PostGIS")]
        Worker --> R2[("Cloudflare R2 (Photos & GPX)")]
    end
```

### Rekomendasi Tech Stack
- **Mobile Framework:** **Flutter** (melanjutkan & memperdalam kekuatan dari `dynamics` dan `vii`) dengan arsitektur **Feature-First Clean Architecture** + **Riverpod**.
- **Map & Geospatial:** `maplibre_gl` (Vector Tiles via OpenFreeMap/Protomaps) + algoritma kalkulasi Haversine & Douglas-Peucker di Dart Isolate.
- **Local Storage:** `drift` (SQLite reactive & type-safe) + file system lokal untuk cache gambar terkompresi.
- **Background Execution:** `geolocator` + `flutter_background_service` (Android Foreground Service notification).
- **Backend Convoy & Sync:** **Cloudflare Workers + Durable Objects** (1 Convoy Room = 1 Durable Object WebSocket hub) + **Cloudflare R2** (media/GPX) + **D1** (metadata). *Catatan: Sangat konsisten dengan stack backend `dynamics` yang sudah terbukti.*

### Rancangan Skema Database Lokal (SQLite / Drift)

```sql
-- 1. Sesi Perjalanan
CREATE TABLE trips (
  id TEXT PRIMARY KEY,              -- UUID v4
  title TEXT NOT NULL,
  mode TEXT NOT NULL,               -- 'SOLO' | 'CONVOY'
  status TEXT NOT NULL,             -- 'RECORDING' | 'PAUSED' | 'COMPLETED'
  started_at INTEGER NOT NULL,
  ended_at INTEGER,
  distance_meters REAL DEFAULT 0,
  elevation_gain REAL DEFAULT 0,
  max_speed_mps REAL DEFAULT 0,
  sync_status TEXT DEFAULT 'LOCAL'  -- 'LOCAL' | 'PENDING' | 'SYNCED'
);

-- 2. Titik Koordinat (Raw / Simplified)
CREATE TABLE track_points (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  trip_id TEXT NOT NULL REFERENCES trips(id) ON DELETE CASCADE,
  lat REAL NOT NULL,
  lng REAL NOT NULL,
  altitude REAL,
  speed_mps REAL,
  accuracy_meters REAL,
  recorded_at INTEGER NOT NULL
);

-- 3. Geo-Journal Pins (Foto & Catatan di Rute)
CREATE TABLE geo_pins (
  id TEXT PRIMARY KEY,
  trip_id TEXT NOT NULL REFERENCES trips(id) ON DELETE CASCADE,
  lat REAL NOT NULL,
  lng REAL NOT NULL,
  category TEXT NOT NULL,           -- 'NOTE' | 'PHOTO' | 'HAZARD' | 'RALLY'
  caption TEXT,
  local_media_path TEXT,
  remote_media_url TEXT,
  created_at INTEGER NOT NULL,
  sync_status TEXT DEFAULT 'PENDING'
);

-- 4. Outbox Sync Queue (Idempotent Background Upload)
CREATE TABLE sync_outbox (
  id TEXT PRIMARY KEY,
  entity_type TEXT NOT NULL,        -- 'TRIP' | 'GEO_PIN' | 'MEDIA'
  entity_id TEXT NOT NULL,
  idempotency_key TEXT NOT NULL UNIQUE,
  retry_count INTEGER DEFAULT 0,
  next_retry_at INTEGER NOT NULL,
  last_error TEXT
);
```

### Kontrak WebSocket Convoy (`Durable Object Room`)

```json
// Client -> Server: Telemetry Heartbeat (tiap 3-5 detik atau tiap perpindahan > 10m)
{
  "type": "LOCATION_UPDATE",
  "payload": {
    "memberId": "usr_9a2f",
    "name": "Rey",
    "lat": -7.4478,
    "lng": 112.7183,
    "speedMps": 14.5,
    "heading": 182.0,
    "batteryPct": 74,
    "timestamp": 1796649600
  }
}

// Client -> Server: Regroup / Tertinggal Ping
{
  "type": "REGROUP_PING",
  "payload": {
    "memberId": "usr_9a2f",
    "lat": -7.4510,
    "lng": 112.7190,
    "message": "Tertinggal di persimpangan, tunggu sebentar!"
  }
}
```

---

## 5. Struktur Direktori Proyek (Target Monorepo)

```text
Kelana/
├── apps/
│   └── mobile/                 # Flutter app (Feature-first Clean Architecture)
│       ├── lib/
│       │   ├── core/           # Drift DB, Sync Engine, GPS Filter, Theme
│       │   └── features/
│       │       ├── map_tracker/
│       │       ├── convoy/
│       │       ├── geo_journal/
│       │       ├── trip_recap/
│       │       └── simulator/  # GPX Mock Playback
├── services/
│   └── convoy-worker/          # Cloudflare Workers + Durable Objects (WebSocket & R2 Sync)
├── docs/                       # ADR, API/WS contracts, diagrams
├── assets/                     # Brand assets, sample GPX files, map styles
├── CONTEXT.md                  # Dokumen konteks & blueprint utama (file ini)
└── README.md                   # Showcase repository GitHub
```

---

## 6. Roadmap Eksekusi MVP (4 Minggu)

- **Week 1 — Foundation & Local Map Tracker**
  - Init Flutter project di `apps/mobile`, setup `drift`, `riverpod`, dan `maplibre_gl` (dark custom style).
  - Implementasi Start/Pause/Stop trip + accuracy filter + kalkulasi metrik (jarak, durasi, kecepatan).
- **Week 2 — Background Service, GPX & Simulator**
  - Android Foreground Service agar tracking tetap hidup saat layar mati.
  - Implementasi Douglas-Peucker simplification + Export/Import `.gpx`.
  - Buat **GPX Replay Simulator** + minimal 2 sample file `.gpx` di `assets/`.
- **Week 3 — Live Convoy Mode & Geofencing**
  - Deploy `services/convoy-worker` dengan Cloudflare Durable Objects (WebSocket hub per room code).
  - Implementasi Join/Create Room, *smooth marker interpolation*, battery telemetry badge, *Rally Point* geofence alert, dan tombol *Regroup Ping*.
- **Week 4 — Offline Sync Engine, Recap Card & Release**
  - Implementasi `geo_pins` + kompresi gambar lokal + `sync_outbox` background worker ke Cloudflare R2/D1.
  - Implementasi generator **Shareable Trip Recap Card** (PNG).
  - Setup GitHub Actions untuk auto-build APK + unit/widget tests + tulis `README.md` lengkap dengan video/GIF demo.
