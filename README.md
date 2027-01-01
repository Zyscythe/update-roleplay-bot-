# update-roleplay-bot-
update menggunakan RX 6600 XT
# Local Offline AI Roleplay Setup (AMD RX 6600 XT)

Blueprint instalasi dan konfigurasi environment AI roleplay lokal secara offline di Windows menggunakan akselerasi GPU AMD (Vulkan), **KoboldCpp**, dan **SillyTavern**.

---

## 1. Spesifikasi & Arsitektur Sistem
* **GPU:** AMD Radeon RX 6600 XT (8GB VRAM)
* **Backend (AI Engine):** KoboldCpp (v1.126.2) via **Vulkan API** (`http://localhost:5001`)
* **Model AI:** `L3-8B-Stheno-v3.2-Q4_K_M.gguf` (~4.92 GB, arsitektur Llama-3 8B)
* **Runtime:** Node.js (Windows x64)
* **Frontend (UI):** SillyTavern (`http://127.0.0.1:8000`)
* **Performa:** ~37.33 tokens/detik (Context Size `8192` tokens)

---

## 2. Tahap 1 Setup Backend & Model AI (KoboldCpp)
1. **Download KoboldCpp & Model:**
   * Unduh `koboldcpp.exe` versi terbaru untuk Windows.
   * Unduh file model **`L3-8B-Stheno-v3.2-Q4_K_M.gguf`** dari Hugging Face.
2. **Konfigurasi Akselerasi GPU AMD:**
   * Buka `koboldcpp.exe`, pilih preset **`Use Vulkan`** agar pemrosesan dialihkan ke VRAM RX 6600 XT.
   * Atur **GPU Layers** hingga seluruh layer model termuat penuh ke VRAM (8GB).
   * Atur **Context Size** ke **`8192`**.
   * *(Opsional)* Centang **Quiet Mode** jika tidak ingin log teks chat tampil di jendela terminal.
3. **Jalankan Backend:**
   * Klik **Launch** dan tunggu hingga terminal menampilkan server aktif di `http://localhost:5001`.

---

## 3. Tahap 2 Instalasi Runtime & UI (Node.js + SillyTavern)
1. **Install Node.js:**
   * Unduh installer Node.js Windows (`.msi`) dari `nodejs.org`.
   * Jalankan instalasi dengan opsi **Add to PATH** aktif.
   * **Catatan Penting:** Biarkan kotak centang opsional *Tools for Native Modules* tetap **kosong** agar installer tidak mengunduh Visual Studio Build Tools yang berukuran besar.
2. **Download & Ekstrak SillyTavern:**
   * Unduh source code ZIP dari repositori resmi `SillyTavern/SillyTavern` di GitHub.
   * Ekstrak ke folder lokal non-sistem (contoh: `C:\Users\<Username>\SillyTavern-release`).
3. **Instalasi Paket & Troubleshooting (`node_modules`):**
   * Jalankan file **`Start`** (*Windows Batch File* / `Start.bat`).
   * **Solusi jika proses instalasi terputus atau muncul error `ERR_MODULE_NOT_FOUND`:**
     Buka Command Prompt (`cmd`), masuk ke direktori SillyTavern, bersihkan cache, hapus folder `node_modules` yang rusak, lalu install ulang paket secara bersih:
     ```bat
     cd /d C:\Users\<Username>\SillyTavern-release\SillyTavern-release
     npm cache clean --force
     rmdir /s /q node_modules
     npm install --omit=dev --loglevel=info
     node server.js
     ```
   * Setelah selesai, buka browser di alamat **`http://127.0.0.1:8000`**.

---

## 4. Tahap 3 Konfigurasi SillyTavern & Sinkronisasi Llama-3
1. **API Connections (Ikon Colokan Listrik):**
   * **API:** `Text Completion` *(hindari KoboldAI Classic agar streaming & format token berjalan optimal)*
   * **API Type:** `KoboldCpp`
   * **API URL:** `http://localhost:5001`
   * Centang **`Derive context size from backend`** dan **`Auto-connect to Last Server`**, lalu klik **Connect** hingga muncul indikator titik hijau.
2. **Advanced Formatting (Ikon Huruf `A`):**
   * **Context Template:** `Llama 3 Instruct`
   * **Instruct Template:** `Llama 3 Instruct` (pastikan tombol **Power** di header kolom ini dalam keadaan menyala/aktif)
   * **System Prompt:** `Neutral - Chat`
3. **AI Response Configuration (Ikon Tiga Garis Pengatur):**
   * Pastikan **Context Size (tokens)** berada di angka **`8192`**.
   * Atur sampler (seperti **Temperature** di kisaran `0.85–1.0` dan **Min P** di `0.05–0.1`) untuk respons yang luwes dan tidak repetitif.

---

## 5. Tahap 4 Setup User Persona & Character Card
1. **User Persona (Ikon Wajah Tersenyum):**
   * Buat profil pengguna (**Avi**) dan set sebagai **Default** agar variabel `{{user}}` otomatis merujuk ke identitas pengguna.
2. **Character Card (Ikon Kartu Kontak):**
   * Buat karakter baru (**Jessica Cruz**).
   * **Best Practice Prompting:**
     * Isi kolom **`Description`** menggunakan bahasa Inggris terstruktur (Appearance, Personality, Powers, Setting, Writing Style) agar model membaca konsistensi karakter secara akurat.
     * Isi kolom **`First message`** menggunakan bahasa Indonesia santai dengan format narasi `*aksi*` dan `"dialog"` agar seluruh balasan berikutnya otomatis mengikuti gaya bahasa yang sama.
   * Klik **Create Character** untuk menyimpan.

---

## 6. Daily Workflow (Cara Menjalankan Sehari-hari)
1. Buka **KoboldCpp** → muat model Stheno (Vulkan) → klik **Launch** → *minimize* jendela terminal.
2. Buka folder **SillyTavern** → klik dua kali **`Start`** (`Start.bat`) → *minimize* jendela terminal.
3. Chat langsung di browser pada alamat **`http://127.0.0.1:8000`**.


<img width="465" height="924" alt="image" src="https://github.com/user-attachments/assets/78372793-8d6c-4ec2-b46c-43914d0197ea" />

<img width="462" height="901" alt="image" src="https://github.com/user-attachments/assets/a97fc57b-fe32-4581-b3dc-7100bbc78e72" />


# Setup Visual Novel Mode & Character Expressions di SillyTavern

Panduan konfigurasi untuk menampilkan perubahan ekspresi karakter secara otomatis dan mengaktifkan tampilan ala game *visual novel* di SillyTavern.

## 1. Siapkan Aset Gambar Ekspresi (Sprites)
Siapkan minimal 5–6 gambar karakter dengan gaya ilustrasi dan wajah yang seragam. Prioritaskan emosi utama berikut agar transisi ekspresi terasa hidup:
* **`neutral`** *(wajib — berfungsi sebagai ekspresi dasar sekaligus cadangan)*
* **`joy`** *(senyum hangat / senang)*
* **`love`** *(tatapan lembut / romantis)*
* **`caring`** *(perhatian / peduli)*
* **`nervousness` / `embarrassment`** *(tersipu / salah tingkah)*
* **`desire`** *(tatapan intens / menggoda)*

## 2. Aktifkan Ekstensi Character Expressions
1. Klik ikon **Extensions** (ikon tumpukan balok di bar atas SillyTavern).
2. Buka bagian **Character Expressions**, lalu centang **Enable Expressions** dan **Show expression**.
3. Pada **Classifier API**, pilih **`Local`** agar deteksi emosi berjalan cepat di browser tanpa memakan jatah VRAM GPU (atau pilih **`LLM`** jika ingin model lokal membaca konteks emosi secara langsung dengan tambahan jeda 1–2 detik).
4. Ubah **Default / Fallback Expression** dari `[ No fallback ]` menjadi **`neutral`** supaya sprite tetap tampil memakai ekspresi netral ketika AI memunculkan emosi yang slotnya masih kosong.

## 3. Pasang Sprite ke Profil Karakter
Pilih salah satu metode berikut:

* **Cara A — Unggah via UI SillyTavern:**
  1. Buka kartu karakter di panel kanan, lalu klik ikon **wajah tersenyum (Expressions / Sprites)** (atau gulir ke bagian `Sprite set: [Nama Karakter]` di dalam menu **Extensions → Character Expressions**).
  2. Klik ikon **Upload** (panah ke atas) pada tiap slot emosi yang sudah disiapkan dan pilih file gambarnya hingga label berubah hijau.

* **Cara B — Salin Langsung ke Folder Lokal:**
  1. Buka folder `SillyTavern-release/public/characters/[Nama_Karakter]/` (buat folder baru sesuai nama kartu karakter jika belum tersedia).
  2. Masukkan file gambar (`.png`, `.jpg`, atau `.webp`) dan namai sesuai label emosinya, misalnya `neutral.png`, `joy.png`, `love.png`, `caring.png`, dan `nervousness.png`.

## 4. Aktifkan Visual Novel Mode & Sesuaikan Posisi
1. Klik ikon **User Settings** (ikon roda gigi di bar paling atas SillyTavern).
2. Centang **Visual Novel Mode** untuk memunculkan sprite karakter berukuran besar di sisi layar chat.
3. Seret gambar karakter langsung menggunakan mouse di layar untuk mengatur posisi yang nyaman agar tidak menutupi teks percakapan.
4. *(Opsional)* Centang **Use expression as avatar** di menu **Extensions → Character Expressions** apabila ingin foto profil bulat kecil di samping nama karakter ikut berubah mengikuti ekspresi.


##  "Server AI Roleplay Pribadi" (PC ke HP)

**Tanggal:** 24 Desember 2026 (Sesi Dini Hari ~02:17 - 02:50 WIB)  
**Target:** Akses **SillyTavern** + **KoboldCpp** secara lokal dari HP agar pengalaman chat ringan, *full-screen*, dan privasi tetap terjaga (mirip aplikasi *Poly AI*, tapi 100% *offline/local*).

---

##  Spesifikasi & Setup
- **PC (Server):** Windows 10, AMD Ryzen 5 2600, RX 6600 XT (8GB VRAM), 16GB RAM.
- **Client (Layar Chat):** HP Infinix Hot 11 (Brave Browser).
- **Software:** KoboldCpp (Model: Gemma 2 9B) + SillyTavern 1.19.1.
- **Jaringan:** Wi-Fi Lokal (IPv4 PC: `[IP_LOKAL_PC]`, Port: `8000`).

---

##  Konsep Utama yang Dipelajari
1. **Kenapa Aplikasi AI di HP Ringan?**
   - Aplikasi komersial (seperti Poly AI/Chai) hanya menjadikan HP sebagai "layar chat". Pemrosesan AI dilakukan di server data center mereka.
   - Dalam setup lokal, **PC berperan sebagai server** (menanggung beban VRAM GPU 8GB untuk model), sedangkan **HP hanya menjadi antarmuka web ringan**.
2. **1 Model untuk Banyak Karakter:**
   - Perbedaan sifat karakter bukan berasal dari model AI yang berbeda-beda, melainkan dari teks *System Prompt / Character Card* (berukuran hanya beberapa KB) yang disisipkan di balik layar.
3. **Alasan Mengapa IP Lokal Aman:**
   - Alamat IP lokal (`192.168.x.x`) hanya berlaku di dalam jaringan Wi-Fi rumah (LAN), tidak bisa diakses dari internet publik tanpa *tunneling/port forwarding*.

---

##  Langkah Eksekusi & Konfigurasi

### 1. Membuka Akses Lokal di SillyTavern (`config.yaml`)
- Mengubah `listen: false` menjadi `listen: true`.
- Mengubah `whitelistMode: true` menjadi `false` agar perangkat lain di jaringan Wi-Fi yang sama bisa terhubung.
- Mengaktifkan **Basic Authentication** untuk keamanan:

<img width="220" height="310" alt="image" src="https://github.com/user-attachments/assets/4854b2d7-7459-4c4b-9249-333f42b9d3bc" />

  ```
  basicAuthMode: true
  basicAuthUser:
    username: "[USERNAME_KAMU]"
    password: "[PASSWORD_KAMU]"
```





   ##  Log: 1 Januari 2027 Eksperimen Local AI Roleplay & Kendala Integrasi API

### 1. Stack & Setup Lokal
* **OS / Hardware:** Nobara Linux | AMD Radeon RX 6600 XT (8GB VRAM)
* **Backend & Frontend:** KoboldCpp (Vulkan) + SillyTavern (dijalankan via `~/AI/start-rp.sh`)
* **Model AI:** **Mag-Mell** (upgrade satu tingkat di atas **Stheno** — lebih baik dalam menjaga alur cerita, nuansa dialog, dan *character adherence*)
* **Karakter Roleplay:** **Sadie Adler** (Red Dead Redemption 2)

### 2. Hasil Pengujian
* Berhasil menjalankan sesi *roleplay* lokal **100% offline** dengan respons konsisten dan *in-character* untuk Sadie Adler.
* Transisi dari **Stheno** ke **Mag-Mell** terasa lebih matang secara gaya penulisan dan tetap lancar di VRAM 8GB (RX 6600 XT).

### 3. Kendala yang Dihadapi Hari Ini
* **Biaya & Kurs Stripe (OpenRouter):** Top-up $5 kredit berubah menjadi **$6.44** (Rp 123.242,48 jika pakai kurs konversi Stripe `1 USD = Rp 19.137` + biaya admin $0.80 + PPN 11%). Solusi: pilih mata uang **USD** saat checkout agar ikut kurs bank yang jauh lebih murah.
* **Kartu Debit BCA Mastercard:** Transaksi ditolak oleh *Mastercard Identity Check* karena nomor HP belum terdaftar di e-Banking BCA. Saat mencoba aktivasi lewat aplikasi **myBCA**, muncul peringatan wajib mendaftarkan nomor HP dulu melalui menu *"Daftar e-Banking"* di mesin ATM BCA.
* **SeaBank (Alternatif):** Akun berhasil dibuat dan di-top-up lewat HP adik, tetapi saat dibuka di HP **Infinix** tetap meminta verifikasi wajah ulang (*device change*). Kendala utama: kamera depan HP Infinix rusak dan adik enggan meminjamkan HP-nya.
* **ShopeePay:** Saldo sudah terlanjur di-top-up ke ShopeePay, sehingga tidak bisa langsung dipakai di OpenRouter (yang tidak mendukung pembayaran lokal QRIS/E-wallet secara langsung).
* **Evaluasi CiptaRouterAI (Alternatif Sementara):** Menemukan layanan API aggregator lokal dengan paket Unlimited (Rp 7.000/hari, ada trial gratis 2 jam) yang mendukung ShopeePay/QRIS, namun diputuskan **tidak dijadikan pilihan utama** karena stabilitas dan kualitas respons di bawah standar serta berisiko *timeout* saat jam ramai.

### 4. Next Step
1. Besok daftarkan nomor HP di menu *Daftar e-Banking* di **ATM BCA**, lalu aktifkan fitur **Debit Online** di aplikasi **myBCA / BCA mobile**.
2. Selesaikan top-up **$5 OpenRouter** (pastikan pilih mata uang **`US$6,44`**) dan buat API Key (`sk-or-v1-...`).
3. Mulai bangun **asisten pribadi offline dengan fitur Vision** (baca screenshot & *problem solving*) menggunakan **Ollama + Open WebUI** atau **LM Studio / Jan AI**.

---

## Akses SillyTavern dari HP (via LAN / Wi-Fi Lokal)

**Tanggal:** 2 Januari 2027  
**Perangkat:** PC Nobara Linux (`192.168.18.21`) ↔ HP Infinix (jaringan Wi-Fi yang sama)

### 1. Cek IP Lokal PC
Menjalankan perintah di terminal Nobara Linux:
```bash
ip -4 addr show | grep inet```


**listen: true
port: 8000

whitelistMode: false

basicAuthMode: true
basicAuthUser:
  username: "[USERNAME_KAMU]"
  password: "[PASSWORD_KAMU]"**


sudo firewall-cmd --add-port=8000/tcp --permanent
sudo firewall-cmd --reload




