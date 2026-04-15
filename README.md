# 📱 Panduan Lengkap: Membuat Game Roblox untuk Pemula
## "Crystal Collector" - Game Obby Sederhana yang Menyenangkan

---

## 1️⃣ KONSEP & NAMA GAME

### 🎮 Nama Game: **CRYSTAL COLLECTOR**

### 📖 Penjelasan Singkat:
**Crystal Collector** adalah game petualangan sederhana di mana pemain harus melalui serangkaian rintangan (*Obby* = Obstacle Course) sambil mengumpulkan kristal berwarna-warni. Setiap kristal yang dikumpulkan memberikan poin, dan pemain dapat bersaing dengan pemain lain untuk mendapatkan poin tertinggi di Leaderboard.

### 🎯 Tujuan Utama Pemain:
1. **Navigasi**: Selesaikan semua rintangan dengan lolos ke akhir map
2. **Koleksi**: Kumpulkan kristal sebanyak mungkin di sepanjang jalan
3. **Kompetisi**: Dapatkan skor tertinggi dan tampil di leaderboard
4. **Restart**: Mulai ulang dari checkpoint jika jatuh ke void

### 💡 Mengapa Game Ini Cocok untuk Pemula?
- ✅ Konsep mudah dipahami (kumpulkan item + hindari jebakan)
- ✅ Tidak membutuhkan script yang terlalu kompleks
- ✅ Menggunakan mekanik Roblox yang fundamental (Parts, TouchInterest, Leaderboard)
- ✅ Mudah dikembangkan (tambah level, kristal, efek visual)

---

## 2️⃣ MEKANISME PERMAINAN (CORE LOOPS)

### 🔄 Loop Permainan Utama:

```
┌─────────────────────────────────────────────────────┐
│         PEMAIN MASUK KE GAME                        │
└────────┬────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────┐
│  SPAWN DI POSISI AWAL (Lobby/Starting Point)       │
│  - Leaderboard ditampilkan                         │
│  - Petunjuk kontrol diberikan                       │
└────────┬────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────┐
│  MULAI BERLARI MELALUI RINTANGAN (Obby)            │
│  - Melompat di platform yang sempit                │
│  - Menghindari spike dan lava                       │
│  - Mengumpulkan kristal di sepanjang jalan          │
│  - Setiap kristal: +10 poin                         │
└────────┬────────────────────────────────────────────┘
         │
    ┌────┴──────────────────────────┐
    │                               │
    ▼ (Jatuh)                  ▼ (Lolos)
┌──────────────────┐      ┌──────────────────┐
│ RESPAWN DI LAST  │      │ SELESAI LEVEL    │
│ CHECKPOINT       │      │ (Finish Zone)    │
│                  │      │                  │
│ Kehilangan 5     │      │ Bonus 50 poin    │
│ poin (penalty)   │      │ Total skor       │
│                  │      │ dikirim ke       │
│ KEMBALI LOOP ────┼──────┤ LEADERBOARD      │
│ DI CHECKPOINT    │      │                  │
└──────────────────┘      │ PILIHAN:         │
                          │ ▢ Cek leaderboard│
                          │ ▢ Ulang level    │
                          │ ▢ Keluar game    │
                          └──────────────────┘
```

### 📊 Detail Mekanisme:

| Elemen | Fungsi | Reward/Penalty |
|--------|--------|-----------------|
| **Kristal Biru** | Dikumpulkan saat berlari | +10 poin |
| **Kristal Merah** | Kristal spesial | +25 poin |
| **Platform** | Untuk berlari dan melompat | - |
| **Spike/Lava** | Rintangan | Respawn, -5 poin |
| **Finish Zone** | Garis finish | +50 poin bonus |
| **Checkpoint** | Tempat respawn | Reset posisi |

---

## 3️⃣ PANDUAN LANGKAH-DEMI-LANGKAH (BUILDING)

### 🛠️ PERSIAPAN AWAL

#### **Langkah 1: Buka Roblox Studio**
1. Buka Roblox Studio (https://www.roblox.com/studio)
2. Pilih **"New"** → **"Create"**
3. Pilih template **"Baseplate"** (paling simple)
4. Tunggu studio terbuka

---

### 🏗️ LANGKAH 2: SETUP DASAR MAP

#### **2.1 - Hapus Baseplate dan Buat Terrain Dasar**

**Apa yang perlu dilakukan:**
- Baseplate otomatis ada saat kita mulai
- Kita akan menggunakannya sebagai lobby/spawn area

**Cara:**
1. Di **Explorer** (sebelah kanan), cari **"Baseplate"**
2. Jangan dihapus dulu - kita gunakan sebagai lobby
3. Ubah ukurannya menjadi lebih kecil agar lebih cocok untuk spawn area

#### **2.2 - Buat Spawn Area (Lobby)**

**Persiapan:**
- Di Explorer, klik kanan di **Workspace**
- Pilih **Insert Object** → **Part**

**Membuat Area Spawn:**
1. Insert bagian-bagian berikut di Workspace:
   - Part untuk "Spawn Plate" (tempat pemain muncul) - Warna: Hijau
   - Part untuk "Start Line" (awal rintangan) - Warna: Biru
   
2. Setting ukuran dan posisi:
   - **Spawn Plate**: Size (30, 1, 30), Position (0, 0, 0)
   - Ubah nama jadi "SpawnPlate" di Properties
   - Warna hijau di Material properties

---

### 🎯 LANGKAH 3: BUAT RINTANGAN (OBBY)

#### **3.1 - Buat Platform Jalan Pertama**

**Instruksi:**
1. Insert → Part baru (ukuran: 5, 1, 5)
2. Posisikan di depan Start Line (sekitar X=20, Y=3, Z=0)
3. Nama: "Platform1"
4. Warna: Abu-abu (Grey)
5. Ulangi untuk 5 platform pertama, posisi secara berjenjang ke depan

**Tips Posisi Platform:**
```
Platform 1: (20, 3, 0)   - Level mudah
Platform 2: (25, 4, 5)   - Sedikit lebih tinggi
Platform 3: (30, 5, 10)  - Makin tinggi
Platform 4: (35, 4, 15)  - Turun sedikit
Platform 5: (40, 6, 20)  - Naik lagi (variasi)
```

**Mengapa ini memudahkan pemain baru:**
- Kurva kesulitan yang gradual
- Pemain punya waktu belajar mekanik

---

#### **3.2 - Tambah Rintangan (Hazard)**

**Buat Spike/Lava:**
1. Insert → Part baru
2. Ukuran: (2, 0.5, 2) - Kecil dan datar
3. Posisi di bawah beberapa platform (Y = 0, jadi "void")
4. Warna: Merah (untuk visual warning)
5. Nama: "Spike1", "Spike2", dll
6. **PENTING**: Di Properties → CustomProperties, **set "CanCollide" = false** (opsional) atau biarkan true jika ingin pemain terpental

**Alternatif Void/Lava:**
- Buat Part besar di bawah (posisi Y = -10)
- Nama: "VoidKillerZone"
- Warna: Merah/Orange
- Ini akan menjadi "kill zone" yang menghapus pemain jika jatuh

---

#### **3.3 - Buat Kristal (Collectibles)**

**Buat Kristal Biru:**
1. Insert → Part baru
2. Ukuran: (1, 1, 1)
3. Shape: **Sphere** (ubah di Properties → Shape)
4. Warna: Cyan/Biru
5. Posisi di atas beberapa platform (Y = 4-5)
6. Nama: "Crystal1", "Crystal2", dst
7. **PENTING**: Di Properties → Physics → **set "CanCollide" = false** (agar pemain bisa melewati tanpa terganggu)

**Tambah Efek Visual (Opsional):**
- Insert → SurfaceGui ke dalam Crystal1
- Ini membuat kristal berkilau

---

#### **3.4 - Buat Finish Zone**

**Garis Finish:**
1. Insert → Part baru
2. Ukuran: (10, 1, 10)
3. Posisi di akhir level (X=60, Y=6, Z=50)
4. Warna: Gold/Kuning
5. Nama: "FinishZone"
6. Set **CanCollide = false**

---

### 📋 CHECKLIST STRUKTUR MAP SAAT INI:

```
Workspace/
├── SpawnPlate (Hijau, tempat spawn)
├── StartLine (Biru, mulai obby)
├── Platform1-5 (Abu-abu, jalur utama)
├── Spike1-3 (Merah, rintangan)
├── VoidKillerZone (Merah gelap, void di bawah)
├── Crystal1-8 (Biru/Cyan, collectibles)
└── FinishZone (Gold, garis finish)
```

---

## 4️⃣ CONTOH SCRIPT DASAR (LUAU)

### 📝 SCRIPT 1: KILL PART (Void/Hazard)

**Lokasi**: Insert ini ke dalam **VoidKillerZone** Part sebagai **LocalScript** atau **Script**

```lua
-- Script: VoidKillerZone (Kill Part Script)
-- Fungsi: Mengirim pemain kembali ke spawn saat menyentuh void

local killZone = script.Parent  -- Mengambil part ini sendiri
local spawnLocation = workspace:FindFirstChild("SpawnPlate")  -- Cari spawn plate

-- Koneksi ke event Touched
killZone.Touched:Connect(function(hit)
    -- hit adalah part yang menyentuh kill zone
    -- Cari humanoid pemain (orang yang dipegang part yang terkena)
    local humanoid = hit.Parent:FindFirstChild("Humanoid")
    
    if humanoid then
        -- Humanoid ditemukan = ini adalah pemain/character
        
        -- Kurangi 5 poin dari leaderboard pemain
        local player = game.Players:FindFirstChildOfClass("Player")
        if player and player.Character == hit.Parent then
            local stats = player:FindFirstChild("leaderstats")
            if stats then
                stats.Points.Value = stats.Points.Value - 5
            end
        end
        
        -- Teleport pemain kembali ke spawn
        if spawnLocation then
            hit.Parent:MoveTo(spawnLocation.Position + Vector3.new(0, 3, 0))
        end
    end
end)

print("Kill Zone Script Loaded!")  -- Pesan debug
```

**Penjelasan Baris Demi Baris:**

| Baris | Penjelasan |
|-------|-----------|
| `local killZone = script.Parent` | Menyimpan referensi ke part tempat script berada |
| `local spawnLocation = workspace:FindFirstChild("SpawnPlate")` | Mencari part bernama "SpawnPlate" di Workspace |
| `killZone.Touched:Connect(function(hit)` | Mendengarkan event "Touched" dan jalankan fungsi saat ada yang menyentuh |
| `local humanoid = hit.Parent:FindFirstChild("Humanoid")` | Cari komponen "Humanoid" (ada di setiap character pemain) |
| `if humanoid then` | Jika humanoid ditemukan (berarti ini pemain), lanjutkan |
| `stats.Points.Value = stats.Points.Value - 5` | Kurangi poin sebesar 5 |
| `hit.Parent:MoveTo(spawnLocation.Position + Vector3.new(0, 3, 0))` | Pindahkan character ke posisi spawn (+ 3 stud ke atas) |

---

### 📝 SCRIPT 2: CRYSTAL COLLECTOR (Koleksi Kristal)

**Lokasi**: Insert ini ke dalam **SETIAP Crystal Part** sebagai **Script**

```lua
-- Script: Crystal Collector
-- Fungsi: Memberikan poin saat pemain mengumpulkan kristal

local crystal = script.Parent  -- Part kristal ini
local pointsPerCrystal = 10    -- Setiap kristal = 10 poin

-- Track kristal yang sudah diambil (agar tidak double-count)
local alreadyTaken = false

-- Dengarkan event Touched
crystal.Touched:Connect(function(hit)
    -- Pastikan ini hanya dijalankan sekali
    if alreadyTaken then
        return  -- Keluar dari fungsi jika sudah diambil
    end
    
    -- Cari humanoid dari character yang menyentuh
    local humanoid = hit.Parent:FindFirstChild("Humanoid")
    
    if humanoid then
        -- Cari pemain yang correspond dengan character ini
        local player = game.Players:GetPlayerFromCharacter(hit.Parent)
        
        if player then
            -- Cari leaderstats milik pemain
            local stats = player:FindFirstChild("leaderstats")
            
            if stats and stats:FindFirstChild("Points") then
                -- Tambah poin
                stats.Points.Value = stats.Points.Value + pointsPerCrystal
                
                -- Debug pesan
                print(player.Name .. " mengumpulkan kristal! Points: " .. stats.Points.Value)
            end
            
            -- Tandai sudah diambil dan hilangkan kristal dari tampilan
            alreadyTaken = true
            crystal.Transparency = 1        -- Buat transparan (tidak terlihat)
            crystal.CanCollide = false      -- Matikan collision
            crystal.CanQuery = false        -- Jangan tampil di query
            
            -- Opsional: Destroy part setelah 0.5 detik
            game:GetService("Debris"):AddItem(crystal, 0.5)
        end
    end
end)
```

**Penjelasan Baris Demi Baris:**

| Baris | Penjelasan |
|-------|-----------|
| `local pointsPerCrystal = 10` | Variabel yang menyimpan nilai 10 (mudah diubah nanti) |
| `local alreadyTaken = false` | Flag untuk cek apakah kristal sudah diambil |
| `if alreadyTaken then return end` | Jika sudah diambil, stop fungsi (jangan jalankan lagi) |
| `local player = game.Players:GetPlayerFromCharacter(hit.Parent)` | Dapatkan object Player dari character |
| `stats.Points.Value = stats.Points.Value + pointsPerCrystal` | Tambah poin pemain sebesar 10 |
| `alreadyTaken = true` | Tandai kristal sudah diambil |
| `crystal.Transparency = 1` | Buat kristal transparan (tidak terlihat) |
| `game:GetService("Debris"):AddItem(crystal, 0.5)` | Hapus kristal dari game setelah 0.5 detik |

---

### 📝 SCRIPT 3: SETUP LEADERBOARD (Di ServerScriptService)

**Lokasi**: Insert ke **ServerScriptService** sebagai **Script** (BUKAN LocalScript)

```lua
-- Script: Leaderboard Setup
-- Fungsi: Membuat leaderboard untuk setiap pemain baru

local function setupLeaderboard(player)
    -- Buat folder "leaderstats" 
    local leaderstats = Instance.new("Folder")
    leaderstats.Name = "leaderstats"
    leaderstats.Parent = player
    
    -- Buat nilai "Points" di dalam leaderstats
    local points = Instance.new("IntValue")
    points.Name = "Points"
    points.Value = 0  -- Mulai dari 0
    points.Parent = leaderstats
    
    -- Debug
    print(player.Name .. " joined! Leaderstats created.")
end

-- Dengarkan pemain baru masuk ke game
game.Players.PlayerAdded:Connect(setupLeaderboard)

-- Setup untuk pemain yang sudah ada (jika script di-reload)
for _, player in pairs(game.Players:GetPlayers()) do
    setupLeaderboard(player)
end

print("Leaderboard System Ready!")
```

**Penjelasan:**
- Saat pemain masuk, script otomatis membuat "leaderstats" folder
- Di dalam folder tersebut ada "Points" dengan nilai awal 0
- Leaderboard di Roblox otomatis menampilkan nilai ini jika ada "leaderstats"

---

### 📝 SCRIPT 4: FINISH ZONE (Bonus Poin & UI)

**Lokasi**: Insert ke **FinishZone** Part sebagai **Script**

```lua
-- Script: Finish Zone
-- Fungsi: Memberikan bonus poin saat pemain mencapai garis finish

local finishZone = script.Parent
local finishBonus = 50  -- Bonus 50 poin
local touchDebounce = 0.5  -- Debounce 0.5 detik (jangan double-trigger)

finishZone.Touched:Connect(function(hit)
    local humanoid = hit.Parent:FindFirstChild("Humanoid")
    
    if humanoid then
        local player = game.Players:GetPlayerFromCharacter(hit.Parent)
        
        if player then
            local stats = player:FindFirstChild("leaderstats")
            
            if stats and stats:FindFirstChild("Points") then
                -- Cek apakah debounce masih aktif (pake tick() untuk timestamp)
                if not player:GetAttribute("finishCooldown") then
                    -- Tambah bonus poin
                    stats.Points.Value = stats.Points.Value + finishBonus
                    
                    -- Set cooldown
                    player:SetAttribute("finishCooldown", true)
                    
                    -- Print message
                    print(player.Name .. " SELESAI LEVEL! +50 bonus points!")
                    print("Total Points: " .. stats.Points.Value)
                    
                    -- Reset cooldown setelah 2 detik
                    task.wait(2)
                    player:SetAttribute("finishCooldown", false)
                end
            end
        end
    end
end)
```

---

## 5️⃣ LANGKAH-LANGKAH SETUP SCRIPT DI STUDIO

### 🎮 Cara Memasukkan Script dengan Benar:

#### **Setup Script Kill Zone:**
1. Di Explorer, klik kanan pada **VoidKillerZone**
2. Pilih **Insert Object** → **Script**
3. Double-click script yang baru dibuat
4. Hapus semua isi yang ada
5. Copy-paste code dari "SCRIPT 1: KILL PART"
6. Klik **Save**

#### **Setup Script Crystal:**
1. **UNTUK SETIAP CRYSTAL**, klik kanan pada Crystal part
2. Pilih **Insert Object** → **Script**
3. Copy-paste code dari "SCRIPT 2: CRYSTAL COLLECTOR"
4. **TIP**: Daripada buat satu-satu, buat di Crystal1 dulu, lalu copy-paste ke crystal lainnya

#### **Setup Leaderboard:**
1. Di Explorer, klik **ServerScriptService** (folder abu-abu)
2. Klik kanan → **Insert Object** → **Script**
3. Copy-paste code dari "SCRIPT 3: SETUP LEADERBOARD"
4. **PENTING**: Ini harus **Script** (bukan LocalScript), di **ServerScriptService**

#### **Setup Finish Zone:**
1. Klik kanan pada **FinishZone** part
2. Insert Object → Script
3. Copy-paste code dari "SCRIPT 4: FINISH ZONE"

---

## ⚙️ TESTING DI STUDIO

### 🧪 Cara Test Game:

1. **Klik tombol "▶ Play"** di toolbar atas (atau tekan F5)
2. Character akan muncul di SpawnPlate
3. **Coba fitur:**
   - ✅ Coba jalan dan loncat ke platform
   - ✅ Coba kumpulkan kristal (poin harus bertambah)
   - ✅ Coba jatuh ke void (harus respawn, poin kurang 5)
   - ✅ Coba capai finish zone (poin +50)
4. Buka **Output window** (View → Output) untuk lihat debug messages
5. **Klik "⏹ Stop"** untuk berhenti testing

### 🐛 Troubleshooting Umum:

| Problem | Solusi |
|---------|--------|
| Poin tidak bertambah | Pastikan Crystal punya script, dan `leaderstats` sudah dibuat |
| Pemain tidak bisa loncat | Pastikan platform punya `CanCollide = true` |
| Kristal hilang tapi tidak dapat poin | Lihat bagian "Transparency" di script, mungkin Crystal sudah transparent |
| Leaderboard tidak muncul | Pastikan script di ServerScriptService, dan folder bernama "leaderstats" |

---

## 6️⃣ TIPS PUBLIKASI & RELEASE

### 📤 Langkah Publikasi Game:

#### **Langkah 1: Selesaikan & Polish Game**
- Pastikan semua script bekerja dengan baik (test minimal 3x)
- Tambah deskripsi level yang jelas (title, tutorial)
- Set difficulty yang wajar (tidak terlalu sulit untuk pemula)

#### **Langkah 2: Konfigurasi Game Settings**

1. Di Studio, klik **File** → **Game Settings**
2. Isi form:
   - **Name**: "Crystal Collector"
   - **Description**: "Kumpulkan kristal dan selesaikan obby! Bersaing di leaderboard untuk poin tertinggi."
   - **Genre**: Adventure
   - **Max Players**: 20 (mulai dari jumlah kecil, bisa nambah nanti)

#### **Langkah 3: Publish ke Roblox**

1. Klik **File** → **Publish to Roblox As...**
2. Jika belum login, login dengan akun Roblox Anda
3. Pilih "Create a new game" (jika belum ada)
4. Isi:
   - Game title: "Crystal Collector [Your Name]"
   - Deskripsi yang menarik
5. Pilih **Access Level**: "Public" (agar teman bisa main)
6. Klik **Create** atau **Update**
7. Tunggu hingga selesai (biasanya 1-2 menit)

#### **Langkah 4: Share Link dengan Teman**

1. Publish selesai → Akan muncul notification
2. Copy link game Anda
3. Share via:
   - WhatsApp / Discord
   - Roblox message
   - Link langsung: `https://www.roblox.com/games/[GAME_ID]`

---

### 🎨 Tips Membuat Game Lebih Menarik:

**Visual Improvements:**
- ✨ Tambah warna-warna cerah di platform
- ✨ Gunakan terrain untuk landscape (bukan hanya part)
- ✨ Tambah lighting effects dengan SpotLights
- ✨ Buat kristal berputar dengan script animasi sederhana

**Gameplay Improvements:**
- 🎮 Tambah lebih banyak level/section
- 🎮 Buat kristal spesial dengan poin lebih besar
- 🎮 Tambah leaderboard visual di spawn area
- 🎮 Buat checkpoint di setiap section penting

**Script Improvements:**
- 🔧 Tambah sound effects saat kumpul kristal
- 🔧 Tambah UI peringatan saat mendekati kill zone
- 🔧 Buat respawn time yang lebih cepat
- 🔧 Tambah chat system sederhana untuk pemain

---

### 💡 Idea Pengembangan Selanjutnya:

1. **Multiple Levels**: Buat Level 2, Level 3, dst
2. **Different Difficulties**: Easy, Medium, Hard
3. **Cosmetics**: Pilih warna character, trails, effects
4. **Daily Challenges**: Quest harian untuk bonus poin
5. **Multiplayer Races**: Race melawan pemain lain

---

## 🎓 RINGKASAN CHECKLIST AKHIR

### ✅ Sebelum Publish:

- [ ] Map sudah selesai (platforms, hazards, crystals, finish zone)
- [ ] Semua script sudah diinput (Kill Zone, Crystals, Leaderboard, Finish Zone)
- [ ] Testing di Play mode minimal 3x tanpa error
- [ ] Leaderboard berfungsi (poin bertambah/berkurang)
- [ ] Kristal bisa dikumpulkan
- [ ] Pemain bisa respawn saat jatuh
- [ ] Finish zone memberikan bonus poin
- [ ] Game settings sudah diisi (nama, deskripsi, genre)
- [ ] Max players set ke angka yang wajar (10-20)
- [ ] Game settings "Access" = Public

### 🚀 Setelah Publish:

- [ ] Bagikan link ke minimal 3 teman
- [ ] Minta feedback (apa yang susah? apa yang seru?)
- [ ] Update game berdasarkan feedback
- [ ] Monitor leaderboard (siapa top player?)
- [ ] Plan improvement untuk v2.0

---

## 📚 RESOURCE PEMBELAJARAN TAMBAHAN

### Website Dokumentasi Resmi:
- **Roblox Creator Hub**: https://developer.roblox.com/
- **Luau Script Reference**: https://developer.roblox.com/en-us/docs/reference/engine
- **Building Basics**: https://developer.roblox.com/en-us/docs/building

### YouTube Channels (English):
- "Alvinblox" - Tutorial Roblox untuk pemula
- "Code King" - Scripting guides
- "brackeys" - Game design basics

### Tips Belajar Script:
1. Mulai dari copy-paste code yang ada
2. Modifikasi value kecil (ubah poin dari 10 jadi 20)
3. Pahami apa yang setiap baris lakukan
4. Coba tambah fitur baru (misal: kristal merah = 25 poin)
5. Jangan malu untuk eksperimen dan error (error itu normal!)

---

## 🎉 PENUTUP

Selamat! Anda sudah mempelajari:
✅ Konsep game yang sederhana tapi menarik
✅ Cara building map di Roblox Studio
✅ Script dasar dalam bahasa Luau
✅ Cara setup leaderboard dan sistem poin
✅ Cara publish game untuk dimainkan teman

**Next Step:**
1. Buka Roblox Studio sekarang
2. Ikuti tutorial ini step-by-step
3. Jangan takut untuk eksperimen
4. Share game Anda ke komunitas!

Semoga berhasil dan selamat membuat game Roblox pertama Anda! 🎮✨

---

*Panduan ini ditulis khusus untuk pemula. Jika ada yang kurang jelas, jangan ragu untuk bertanya atau lihat documentation resmi Roblox.*

**Versi**: 1.0 | **Last Updated**: 2026
