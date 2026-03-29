# Panduan Sistem Orkestrasi

Sistem orkestrasi Oh My OpenAgent mengubah agent AI sederhana menjadi tim pengembangan terkoordinasi melalui **pemisahan antara perencanaan dan eksekusi**.

---

## Ringkasan Cepat - Kapan Pakai Apa

| Kompleksitas          | Pendekatan               | Kapan Dipakai                                                                            |
| --------------------- | ------------------------ | ---------------------------------------------------------------------------------------- |
| **Sederhana**         | Cukup prompt             | Tugas sederhana, perbaikan cepat, perubahan satu file                                    |
| **Kompleks + Malas**  | Ketik `ulw` atau `ultrawork` | Tugas kompleks saat menjelaskan konteks terasa ribet. Agent akan mencari tahu sendiri.  |
| **Kompleks + Presisi** | `@plan` → `/start-work`  | Pekerjaan bertahap yang butuh orkestrasi nyata. Prometheus merencanakan, Atlas mengeksekusi. |

**Alur Keputusan:**

```text
Apakah ini perbaikan cepat atau tugas sederhana?
  └─ YA → Cukup prompt seperti biasa
  └─ TIDAK → Apakah menjelaskan konteks lengkap terasa merepotkan?
              └─ YA → Ketik "ulw" dan biarkan agent mencari tahu
              └─ TIDAK → Apakah kamu butuh eksekusi yang presisi dan bisa diverifikasi?
                         └─ YA → Pakai @plan untuk perencanaan Prometheus, lalu /start-work
                         └─ TIDAK → Cukup gunakan "ulw"
```

---

## Arsitektur

Sistem orkestrasi memakai arsitektur tiga lapis yang mengatasi kelebihan beban konteks, cognitive drift, dan celah verifikasi lewat spesialisasi dan delegasi.

```mermaid
flowchart TB
    subgraph Planning["Planning Layer (Human + Prometheus)"]
        User[(" User")]
        Prometheus[" Prometheus<br/>(Planner)<br/>Claude Opus 4.6"]
        Metis[" Metis<br/>(Consultant)<br/>Claude Opus 4.6"]
        Momus[" Momus<br/>(Reviewer)<br/>GPT-5.4"]
    end

    subgraph Execution["Execution Layer (Orchestrator)"]
        Orchestrator[" Atlas<br/>(Conductor)<br/>Claude Sonnet 4.6"]
    end

    subgraph Workers["Worker Layer (Specialized Agents)"]
        Junior[" Sisyphus-Junior<br/>(Task Executor)<br/>Claude Sonnet 4.6"]
        Oracle[" Oracle<br/>(Architecture)<br/>GPT-5.4"]
        Explore[" Explore<br/>(Codebase Grep)<br/>Grok Code"]
        Librarian[" Librarian<br/>(Docs/OSS)<br/>Gemini 3 Flash"]
        Frontend[" Frontend<br/>(UI/UX)<br/>Gemini 3.1 Pro"]
    end

    User -->|"Describe work"| Prometheus
    Prometheus -->|"Consult"| Metis
    Prometheus -->|"Interview"| User
    Prometheus -->|"Generate plan"| Plan[".sisyphus/plans/*.md"]
    Plan -->|"High accuracy?"| Momus
    Momus -->|"OKAY / REJECT"| Prometheus

    User -->|"/start-work"| Orchestrator
    Plan -->|"Read"| Orchestrator

    Orchestrator -->|"task(category)"| Junior
    Orchestrator -->|"task(agent)"| Oracle
    Orchestrator -->|"task(agent)"| Explore
    Orchestrator -->|"task(agent)"| Librarian
    Orchestrator -->|"task(agent)"| Frontend

    Junior -->|"Results + Learnings"| Orchestrator
    Oracle -->|"Advice"| Orchestrator
    Explore -->|"Code patterns"| Orchestrator
    Librarian -->|"Documentation"| Orchestrator
    Frontend -->|"UI code"| Orchestrator
```

---

## Perencanaan: Prometheus + Metis + Momus

### Prometheus: Konsultan Strategis Kamu

Prometheus bukan sekadar planner, melainkan interviewer cerdas yang membantu kamu memikirkan apa yang benar-benar dibutuhkan. Ia **HANYA-READ** - hanya bisa membuat atau mengubah file markdown di dalam direktori `.sisyphus/`.

**Proses Interview:**

```mermaid
stateDiagram-v2
    [*] --> Interview: User menjelaskan pekerjaan
    Interview --> Research: Jalankan agent explore/librarian
    Research --> Interview: Kumpulkan konteks codebase
    Interview --> ClearanceCheck: Setelah setiap respons

    ClearanceCheck --> Interview: Requirement belum jelas
    ClearanceCheck --> PlanGeneration: Semua requirement jelas

    state ClearanceCheck {
        [*] --> Check
        Check: Tujuan inti sudah terdefinisi?
        Check: Batas scope sudah jelas?
        Check: Tidak ada ambiguitas kritis?
        Check: Pendekatan teknis sudah dipilih?
        Check: Strategi pengujian sudah dikonfirmasi?
    }

    PlanGeneration --> MetisConsult: Analisis gap wajib
    MetisConsult --> WritePlan: Masukkan temuan
    WritePlan --> HighAccuracyChoice: Tampilkan ke user

    HighAccuracyChoice --> MomusLoop: User ingin akurasi tinggi
    HighAccuracyChoice --> Done: User menerima plan

    MomusLoop --> WritePlan: DITOLAK - perbaiki masalah
    MomusLoop --> Done: OKAY - plan disetujui

    Done --> [*]: Panduan ke /start-work
```

**Strategi Berdasarkan Intent:**

Prometheus menyesuaikan gaya interview sesuai jenis pekerjaan:

| Intent                | Fokus Prometheus           | Contoh Pertanyaan                                           |
| --------------------- | -------------------------- | ----------------------------------------------------------- |
| **Refactoring**       | Keamanan - menjaga perilaku | "Tes apa yang memverifikasi perilaku saat ini?" "Strategi rollback?" |
| **Bangun dari Nol**   | Discovery - pola dulu       | "Aku menemukan pola X di codebase. Ikuti atau beda?"       |
| **Tugas Menengah**    | Guardrail - batas jelas     | "Apa yang TIDAK boleh disertakan? Batas kerasnya apa?"     |
| **Arsitektur**        | Strategis - dampak jangka panjang | "Perkiraan umur pakai? Kebutuhan skala?"              |

### Metis: Analis Celah

Sebelum Prometheus menulis rencana, Metis menangkap hal-hal yang terlewat:

- Intent tersembunyi dalam permintaan user
- Ambiguitas yang bisa menggagalkan implementasi
- Pola AI-slop (over-engineering, scope creep)
- Acceptance criteria yang hilang
- Edge case yang belum dibahas

**Kenapa Metis Ada:**

Pembuat rencana (Prometheus) punya "ADHD working memory" - ia membuat koneksi yang tidak selalu muncul di halaman. Metis memaksa pengetahuan implisit menjadi eksplisit.

### Momus: Reviewer Tanpa Ampun

Untuk mode akurasi tinggi, Momus memvalidasi rencana terhadap empat kriteria inti:

1. **Kejelasan**: Apakah setiap tugas menjelaskan DI MANA detail implementasi bisa ditemukan?
2. **Verifikasi**: Apakah acceptance criteria konkret dan terukur?
3. **Konteks**: Apakah konteksnya cukup untuk melanjutkan dengan tebakan <10%?
4. **Gambaran Besar**: Apakah tujuan, latar belakang, dan alur kerja sudah jelas?

**Loop Momus:**

Momus hanya akan berkata "OKAY" bila:

- 100% referensi file terverifikasi
- ≥80% tugas punya sumber referensi yang jelas
- ≥90% tugas punya acceptance criteria konkret
- Tidak ada tugas yang butuh asumsi bisnis
- Tidak ada red flag kritis

Jika DITOLAK, Prometheus memperbaiki masalah dan mengirim ulang. Tidak ada batas retry maksimum.

---

## Eksekusi: Atlas

### Pola Pikir Konduktor

Atlas seperti konduktor orkestra: ia tidak memainkan instrumen, melainkan memastikan semuanya selaras.

```mermaid
flowchart LR
    subgraph Orchestrator["Atlas"]
        Read["1. Baca Plan"]
        Analyze["2. Analisis Tugas"]
        Wisdom["3. Akumulasi Kebijaksanaan"]
        Delegate["4. Delegasikan Tugas"]
        Verify["5. Verifikasi Hasil"]
        Report["6. Laporan Akhir"]
    end

    Read --> Analyze
    Analyze --> Wisdom
    Wisdom --> Delegate
    Delegate --> Verify
    Verify -->|"Lebih banyak tugas"| Delegate
    Verify -->|"Semua selesai"| Report

    Delegate -->|"background=false"| Workers["Workers"]
    Workers -->|"Hasil + Pembelajaran"| Verify
```

**Apa yang BISA dilakukan Atlas:**

- Membaca file untuk memahami konteks
- Menjalankan command untuk memverifikasi hasil
- Menggunakan `lsp_diagnostics` untuk memeriksa error
- Mencari pola dengan `grep/glob/ast-grep`

**Apa yang WAJIB didelegasikan Atlas:**

- Menulis atau mengedit file kode
- Memperbaiki bug
- Membuat test
- Commit Git

### Akumulasi Kebijaksanaan

Kekuatan orkestrasi adalah pembelajaran kumulatif. Setelah setiap tugas:

1. Ekstrak pembelajaran dari respons subagent
2. Kategorikan menjadi: Conventions, Successes, Failures, Gotchas, Commands
3. Teruskan ke SEMUA subagent berikutnya

Ini mencegah pengulangan kesalahan dan memastikan pola yang konsisten.

**Sistem Notepad:**

```text
.sisyphus/notepads/{plan-name}/
├── learnings.md      # Pola, konvensi, pendekatan yang berhasil
├── decisions.md      # Pilihan arsitektur dan alasannya
├── issues.md         # Masalah, blocker, gotcha yang ditemui
├── verification.md   # Hasil test, outcome validasi
└── problems.md       # Masalah belum selesai, technical debt
```

---

## Worker: Sisyphus-Junior dan Spesialis

### Sisyphus-Junior: Eksekutor Tugas

Junior adalah pekerja keras yang benar-benar menulis kode. Karakter utamanya:

- **Fokus**: Tidak bisa mendelegasikan (dibatasi dari task tool)
- **Disiplin**: Sangat obsesif soal tracking todo
- **Terverifikasi**: Harus lolos `lsp_diagnostics` sebelum selesai
- **Terkendali**: Tidak bisa memodifikasi file rencana (HANYA-BACA)

**Kenapa Sonnet Cukup:**

Junior tidak harus yang paling pintar - yang dibutuhkan adalah yang paling andal. Dengan:

1. Prompt detail dari Atlas (50-200 baris)
2. Kebijaksanaan terakumulasi yang diteruskan
3. Batasan MUST DO / MUST NOT DO yang jelas
4. Persyaratan verifikasi

Bahkan model kelas menengah bisa mengeksekusi dengan presisi. Kecerdasan ada di **sistem**, bukan di agent individu.

### Mekanisme Pengingat Sistem

Sistem hook memastikan Junior tidak berhenti di tengah jalan:

```text
[SYSTEM REMINDER - TODO CONTINUATION]

You have incomplete todos! Complete ALL before responding:
- [ ] Implement user service ← IN PROGRESS
- [ ] Add validation
- [ ] Write tests

DO NOT respond until all todos are marked completed.
```

Mekanisme "mendorong batu" ini adalah alasan sistem dinamai Sisyphus.

---

## Sistem Kategori + Skill

### Kenapa Kategori Itu Revolusioner

**Masalah dengan Nama Model:**

```typescript
// LAMA: Nama model menciptakan bias distribusi
task({ agent: "gpt-5.4", prompt: "..." }); // Model tahu keterbatasannya sendiri
task({ agent: "claude-opus-4.6", prompt: "..." }); // Persepsi diri yang berbeda
```

**Solusi: Kategori Semantik:**

```typescript
// BARU: Kategori menjelaskan INTENT, bukan implementasi
task({ category: "ultrabrain", prompt: "..." }); // "Pikirkan secara strategis"
task({ category: "visual-engineering", prompt: "..." }); // "Desain dengan indah"
task({ category: "quick", prompt: "..." }); // "Selesaikan cepat"
```

### Kategori Bawaan

| Kategori             | Model                  | Kapan Dipakai                                              |
| -------------------- | ---------------------- | ---------------------------------------------------------- |
| `visual-engineering` | Gemini 3.1 Pro         | Frontend, UI/UX, desain, styling, animasi                 |
| `ultrabrain`         | GPT-5.4 (xhigh)        | Reasoning logis mendalam, keputusan arsitektur kompleks   |
| `artistry`           | Gemini 3.1 Pro (high)  | Tugas sangat kreatif atau artistik, ide baru              |
| `quick`              | GPT-5.4 Mini           | Tugas remeh - perubahan satu file, perbaikan typo         |
| `deep`               | GPT-5.3 Codex (medium) | Problem solving otonom yang berorientasi tujuan, riset mendalam |
| `unspecified-low`    | Claude Sonnet 4.6      | Tugas yang tidak cocok dengan kategori lain, effort rendah |
| `unspecified-high`   | Claude Opus 4.6 (max)  | Tugas yang tidak cocok dengan kategori lain, effort tinggi |
| `writing`            | Gemini 3 Flash         | Dokumentasi, prosa, penulisan teknis                       |

### Skills: Instruksi Spesifik Domain

Skills menambahkan instruksi spesialis ke prompt subagent:

```typescript
// Kombinasi kategori + skill
task(
  (category = "visual-engineering"),
  (load_skills = ["frontend-ui-ux"]), // Menambah keahlian UI/UX
  (prompt = "..."),
);

task(
  (category = "general"),
  (load_skills = ["playwright"]), // Menambah keahlian otomasi browser
  (prompt = "..."),
);
```

---

## Pola Penggunaan

### Cara Memanggil Prometheus

**Metode 1: Pindah ke Agent Prometheus (Tab → Pilih Prometheus)**

```text
1. Tekan Tab di prompt
2. Pilih "Prometheus" dari daftar agent
3. Jelaskan pekerjaanmu: "Saya ingin refactor sistem auth"
4. Jawab pertanyaan interview
5. Prometheus membuat rencana di .sisyphus/plans/{name}.md
```

**Metode 2: Pakai Command @plan (di Sisyphus)**

```text
1. Tetap di Sisyphus (agent default)
2. Ketik: @plan "Saya ingin refactor sistem auth"
3. Command @plan otomatis berpindah ke Prometheus
4. Jawab pertanyaan interview
5. Prometheus membuat rencana di .sisyphus/plans/{name}.md
```

**Mana yang Harus Dipakai?**

| Skenario                         | Metode yang Disarankan  | Alasannya                                              |
| -------------------------------- | ----------------------- | ------------------------------------------------------ |
| **Sesi baru, mulai dari nol**    | Pindah ke agent Prometheus | Model mental lebih bersih - kamu masuk ke "planning mode" |
| **Sudah di Sisyphus, sedang kerja** | Pakai `@plan`           | Praktis, tidak perlu ganti agent                        |
| **Mau kontrol eksplisit**        | Pindah ke agent Prometheus | Pemisahan jelas antara konteks planning dan eksekusi    |
| **Interrupt planning cepat**     | Pakai `@plan`           | Jalur tercepat dari konteks saat ini                    |

Kedua metode memicu alur perencanaan Prometheus yang sama. Command `@plan` hanyalah pintasan untuk kenyamanan.

### Perilaku `/start-work` dan Kelangsungan Sesi

**Apa yang Terjadi Saat Kamu Menjalankan `/start-work`:**

```text
User: /start-work
    ↓
[start-work hook aktif]
    ↓
Periksa: Apakah `.sisyphus/boulder.json` ada?
    ↓
    ├─ YA (pekerjaan sudah ada) → MODE RESUME
    │   - Baca status boulder yang ada
    │   - Hitung progres (checkbox dicentang vs belum)
    │   - Sisipkan prompt lanjutan dengan tugas tersisa
    │   - Atlas melanjutkan dari posisi terakhir
    │
    └─ TIDAK (mulai baru) → MODE INIT
        - Temukan rencana terbaru di `.sisyphus/plans/`
        - Buat `boulder.json` baru untuk melacak rencana ini
        - Ganti agent sesi ke Atlas
        - Mulai eksekusi dari tugas 1
```

**Penjelasan tentang Kelangsungan Sesi:**

Isi `boulder.json` mencatat:

- **active_plan**: Path ke file rencana saat ini
- **session_ids**: Semua sesi yang pernah mengerjakan rencana ini
- **started_at**: Kapan pekerjaan dimulai
- **plan_name**: Identifier rencana yang mudah dibaca manusia

**Contoh Timeline:**

```text
Senin 09:00
  └─ @plan "Build user authentication"
  └─ Prometheus melakukan interview dan membuat rencana
  └─ User: /start-work
  └─ Atlas mulai eksekusi, membuat `boulder.json`
  └─ Tugas 1 selesai, Tugas 2 sedang berjalan...
  └─ [Sesi berakhir - komputer crash, user logout, dll]

Senin 14:00 (SESI BARU)
  └─ User membuka sesi baru (agent = Sisyphus secara default)
  └─ User: /start-work
  └─ [start-work hook membaca `boulder.json`]
  └─ "Melanjutkan 'Build user authentication' - 3 dari 8 tugas selesai"
  └─ Atlas lanjut dari Tugas 3 (tanpa context hilang)
```

Atlas aktif otomatis saat kamu menjalankan `/start-work`. Kamu tidak perlu pindah ke Atlas secara manual.

### Hephaestus vs Sisyphus + ultrawork

**Perbandingan Cepat:**

| Aspek           | Hephaestus                              | Sisyphus + `ulw` / `ultrawork`                     |
| --------------- | --------------------------------------- | -------------------------------------------------- |
| **Model**       | GPT-5.4 (medium reasoning)             | Claude Opus 4.6 / GPT-5.4 / GLM 5 tergantung penyiapan |
| **Pendekatan**  | Autonomous deep worker                 | Mode ultrawork yang diaktifkan lewat keyword       |
| **Terbaik untuk** | Pekerjaan arsitektur kompleks, reasoning mendalam | Tugas kompleks umum, skenario "langsung kerjakan" |
| **Planning**    | Merencanakan sendiri saat eksekusi     | Menggunakan rencana Prometheus jika ada            |
| **Delegasi**    | Banyak memakai agent explore/librarian | Delegasi berbasis kategori                          |
| **Temperature** | 0.1                                     | 0.1                                                |

**Kapan Pakai Hephaestus:**

Pindah ke Hephaestus (Tab → Pilih Hephaestus) ketika:

1. **Butuh reasoning arsitektur mendalam**
   - "Rancang sistem plugin baru"
   - "Refactor monolit ini jadi microservices"

2. **Debugging kompleks yang butuh rantai inferensi**
   - "Kenapa race condition ini cuma muncul hari Selasa?"
   - "Lacak memory leak ini melewati 15 file"

3. **Sintesis pengetahuan lintas domain**
   - "Integrasikan core Rust kita dengan frontend TypeScript"
   - "Migrasi dari MongoDB ke PostgreSQL tanpa downtime"

4. **Kamu memang ingin reasoning GPT-5.4**
   - Beberapa masalah lebih cocok dengan karakteristik training GPT-5.4

**Kapan Pakai Sisyphus + `ulw`:**

Pakai keyword `ulw` di Sisyphus ketika:

1. **Kamu ingin agent mencari tahu sendiri**
   - "ulw fix the failing tests"
   - "ulw add input validation to the API"

2. **Tugas kompleks tapi ruang lingkupnya jelas**
   - "ulw implement JWT authentication following our patterns"
   - "ulw create a new CLI command for deployments"

3. **Kamu lagi malas** (kasus pakai yang resmi didukung)
   - Tidak mau menulis requirement detail
   - Percaya agent untuk mengeksplorasi dan memutuskan

4. **Kamu ingin memanfaatkan rencana yang sudah ada**
- Jika rencana Prometheus ada, mode `ulw` bisa memakainya
- Kalau tidak ada rencana, akan fallback ke eksplorasi otonom

**Rekomendasi:**

- **Untuk kebanyakan pengguna**: Pakai keyword `ulw` di Sisyphus. Ini jalur default dan sangat bagus untuk 90% tugas kompleks.
- **Untuk power user**: Pindah ke Hephaestus saat kamu secara spesifik butuh gaya reasoning GPT-5.4 atau ingin pengalaman "AmpCode deep mode" yang sepenuhnya otonom.

---

## Konfigurasi

Kamu bisa mengatur fitur terkait di `oh-my-openagent.json`:

```jsonc
{
  "sisyphus_agent": {
    "disabled": false, // Aktifkan orkestrasi Atlas (default: false)
    "planner_enabled": true, // Aktifkan Prometheus (default: true)
    "replace_plan": true, // Ganti agent perencana bawaan dengan Prometheus (default: true)
  },

  // Pengaturan hook (tambahkan untuk menonaktifkan)
  "disabled_hooks": [
    // "start-work",             // Nonaktifkan trigger eksekusi
    // "prometheus-md-only"      // Hapus pembatasan tulis Prometheus (tidak disarankan)
  ],
}
```

---

## Troubleshooting

### "Saya pindah ke Prometheus tapi tidak ada yang terjadi"

Prometheus masuk ke mode interview secara default. Ia akan mengajukan pertanyaan tentang requirement kamu. Jawab pertanyaannya, lalu bilang "make it a plan" saat kamu sudah siap.

### "`/start-work` bilang 'no active plan found'"

Kemungkinan:

- Tidak ada rencana di `.sisyphus/plans/` → Buat dulu dengan Prometheus
- Rencana ada tapi `boulder.json` menunjuk ke tempat lain → Hapus `.sisyphus/boulder.json` lalu coba lagi

### "Saya sudah di Atlas tapi ingin kembali ke mode normal"

Ketik `exit` atau mulai sesi baru. Atlas biasanya aktif lewat `/start-work` - kamu umumnya tidak perlu "switch ke Atlas" secara manual.

### "Apa bedanya @plan dan pindah ke Prometheus?"

**Tidak ada bedanya secara fungsional.** Keduanya memanggil Prometheus. `@plan` adalah perintah pintasan, sementara pindah agent adalah kontrol eksplisit. Pakai yang terasa paling natural.

### "Harus pakai Hephaestus atau ketik ulw?"

**Untuk kebanyakan tugas**: Ketik `ulw` di Sisyphus.

**Pakai Hephaestus saat**: Kamu secara spesifik butuh gaya reasoning GPT-5.4 untuk pekerjaan arsitektur mendalam atau debugging kompleks.

---

## Baca Selanjutnya

- [Overview](./overview-id.md)
- [Features Reference](../reference/features-id.md)
- [Configuration Reference](../reference/configuration-id.md)
- [Manifesto](../manifesto-id.md)
