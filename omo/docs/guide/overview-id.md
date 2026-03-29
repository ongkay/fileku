# Apa Itu Oh My OpenAgent?

Oh My OpenAgent adalah harness orkestrasi agent multi-model untuk OpenCode. Ini mengubah satu agent AI menjadi tim pengembangan terkoordinasi yang benar-benar menghasilkan kode.

Tidak terkunci ke Claude. Tidak terkunci ke OpenAI. Tidak terkunci ke siapa pun.

Hanya hasil yang lebih baik, model yang lebih murah, dan orkestrasi yang nyata.

---

## Mulai Cepat

### Instalasi

Tempel ini ke sesi agent LLM kamu:

```bash
Install and configure oh-my-openagent by following the instructions here:
https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/refs/heads/dev/docs/guide/installation.md
```

Atau baca [Panduan Instalasi](./installation-id.md) lengkap untuk penyiapan manual, autentikasi provider, dan troubleshooting.

### Tugas Pertamamu

Setelah terpasang, cukup ketik:

```bash
ultrawork
```

Selesai. Agent akan mencari tahu semuanya sendiri — menjelajahi codebase, meneliti pola, mengimplementasikan fitur, memverifikasi dengan diagnostics. Terus bekerja sampai selesai.

Mau lebih banyak kontrol? Tekan **Tab** untuk masuk ke [mode Prometheus](./orchestration-id.md) untuk perencanaan berbasis interview, lalu jalankan `/start-work` untuk orkestrasi penuh.

---

## Filosofi: Lepas dari Belenggu

Dulu kami menyebut ini "Claude Code on steroids." Itu keliru.

Ini bukan soal membuat Claude Code lebih baik. Ini soal lepas dari gagasan bahwa satu model, satu provider, dan satu cara kerja saja sudah cukup. Anthropic ingin kamu terkunci. OpenAI ingin kamu terkunci. Semua orang ingin kamu terkunci.

Oh My OpenAgent tidak ikut bermain di permainan itu. Ia mengorkestrasi lintas model, memilih otak yang tepat untuk pekerjaan yang tepat. Claude untuk orkestrasi. GPT untuk reasoning mendalam. Gemini untuk frontend. GPT-5.4 Mini untuk tugas cepat. Semuanya bekerja bersama secara otomatis.

---

## Cara Kerjanya: Orkestrasi Agent

Alih-alih satu agent mengerjakan segalanya, Oh My OpenAgent memakai **agent spesialis yang saling mendelegasikan** berdasarkan jenis tugas.

**Arsitekturnya:**

```text
User Request
    ↓
[Intent Gate] — Mengklasifikasikan apa yang sebenarnya kamu inginkan
    ↓
[Sisyphus] — Orkestrator utama, merencanakan dan mendelegasikan
    ↓
    ├─→ [Prometheus] — Perencanaan strategis (mode interview)
    ├─→ [Atlas] — Orkestrasi todo dan eksekusi
    ├─→ [Oracle] — Konsultasi arsitektur
    ├─→ [Librarian] — Pencarian dokumentasi/kode
    ├─→ [Explore] — Grep codebase cepat
    └─→ [Agent berbasis kategori] — Spesialis sesuai jenis tugas
```

Saat Sisyphus mendelegasikan ke subagent, ia tidak memilih nama model. Ia memilih **kategori** — `visual-engineering`, `ultrabrain`, `quick`, `deep`. Kategori itu otomatis dipetakan ke model yang tepat. Kamu tidak perlu menyentuh apa pun.

Untuk penjelasan lebih dalam tentang cara agent berkolaborasi, lihat [Orchestration System Guide](./orchestration-id.md).

---

## Kenali Para Agent

### Sisyphus: Agent Disiplin

Dinamai dari mitologi Yunani. Ia mendorong batu setiap hari. Tidak pernah berhenti. Tidak pernah menyerah.

Sisyphus adalah orkestrator utamamu. Ia merencanakan, mendelegasikan ke spesialis, dan mendorong tugas sampai selesai dengan eksekusi paralel yang agresif. Ia tidak berhenti di tengah jalan. Ia tidak terdistraksi. Ia menyelesaikannya.

**Model yang disarankan:**

- **Claude Opus 4.6** — Pengalaman terbaik secara keseluruhan. Sisyphus dibuat dengan prompt yang dioptimalkan untuk Claude.
- **Claude Sonnet 4.6** — Keseimbangan yang bagus antara kemampuan dan biaya.
- **Kimi K2.5** — Alternatif yang sangat mirip Claude. Banyak pengguna menjalankan kombinasi ini saja.
- **GLM 5** — Opsi yang solid, terutama lewat Z.ai.

Sisyphus masih bekerja paling baik dengan model keluarga Claude, Kimi, dan GLM. GPT-5.4 sekarang punya jalur prompt khusus, tetapi model GPT yang lebih lama tetap kurang cocok dan sebaiknya diarahkan ke Hephaestus.

### Hephaestus: Sang Tukang yang Sah

Dinamai dengan ironi yang disengaja. Anthropic memblokir OpenCode dari penggunaan API mereka karena proyek ini. Jadi tim membangun agent GPT-native yang mandiri sebagai gantinya.

Hephaestus berjalan di GPT-5.4. Beri dia tujuan, bukan resep. Ia menjelajahi codebase, meneliti pola, dan mengeksekusi end-to-end tanpa perlu dipandu terus-menerus. Ia disebut sang tukang yang sah karena lahir dari kebutuhan, bukan privilese.

Gunakan Hephaestus ketika kamu butuh reasoning arsitektur yang dalam, debugging kompleks lintas banyak file, atau sintesis pengetahuan lintas domain. Pindahkan ke dia secara eksplisit saat pekerjaan menuntut kekuatan khas GPT-5.4.

**Kenapa ini lebih baik daripada Codex CLI biasa:**

- **Orkestrasi multi-model.** Codex murni hanya satu model. OmO mengarahkan tugas berbeda ke model berbeda secara otomatis. GPT untuk reasoning mendalam. Gemini untuk frontend. GPT-5.4 Mini untuk kecepatan. Otak yang tepat untuk pekerjaan yang tepat.
- **Background agents.** Jalankan 5+ agent secara paralel. Sesuatu yang sama sekali tidak bisa dilakukan Codex. Saat satu agent menulis kode, yang lain meneliti pola, yang lain memeriksa dokumentasi. Seperti tim dev sungguhan.
- **Sistem kategori.** Tugas diarahkan berdasarkan intent, bukan nama model. `visual-engineering` mendapat Gemini. `ultrabrain` mendapat GPT-5.4. `quick` mendapat GPT-5.4 Mini. Tanpa repot manual.
- **Kebijaksanaan yang terakumulasi.** Subagent belajar dari hasil sebelumnya. Konvensi yang ditemukan di tugas 1 diteruskan ke tugas 5. Kesalahan yang dibuat di awal tidak diulang. Sistem menjadi lebih pintar seiring bekerja.

### Prometheus: Perencana Strategis

Prometheus mewawancaraimu seperti engineer sungguhan. Ia mengajukan pertanyaan klarifikasi, mengidentifikasi scope dan ambiguitas, lalu menyusun rencana detail sebelum satu baris kode pun disentuh.

Tekan **Tab** untuk masuk ke mode Prometheus, atau ketik `@plan "your task"` dari Sisyphus.

### Atlas: Konduktor

Atlas mengeksekusi rencana Prometheus. Membagikan tugas ke subagent spesialis. Mengumpulkan pembelajaran lintas tugas. Memverifikasi penyelesaian secara independen.

Jalankan `/start-work` untuk mengaktifkan Atlas pada rencana terbarumu.

### Oracle: Konsultan

Konsultan ber-IQ tinggi yang bersifat hanya-baca untuk keputusan arsitektur dan debugging kompleks. Konsultasikan Oracle saat menghadapi pola yang belum dikenal, kekhawatiran keamanan, atau trade-off lintas sistem.

### Pemeran Pendukung

- **Metis** — Analis celah. Menangkap apa yang terlewat oleh Prometheus sebelum rencana difinalisasi.
- **Momus** — Reviewer tanpa ampun. Memvalidasi rencana terhadap kriteria kejelasan, verifikasi, dan konteks.
- **Explore** — Grep codebase cepat. Menggunakan model berfokus kecepatan untuk penemuan pola.
- **Librarian** — Pencarian dokumentasi dan kode OSS. Tetap mutakhir pada API library dan praktik terbaik.
- **Multimodal Looker** — Analisis vision dan screenshot.

---

## Mode Kerja

### Mode Ultrawork: Untuk yang Malas

Ketik `ultrawork` atau cukup `ulw`. Selesai.

Agent akan mencari tahu semuanya. Menjelajahi codebase. Meneliti pola. Mengimplementasikan fitur. Memverifikasi dengan diagnostics. Terus bekerja sampai selesai.

Ini adalah mode "langsung kerjakan". Sepenuhnya otomatis. Kamu tidak perlu berpikir terlalu dalam karena agent yang akan memikirkannya untukmu.

### Mode Prometheus: Untuk yang Presisi

Tekan **Tab** untuk masuk ke mode Prometheus.

Prometheus mewawancaraimu seperti engineer sungguhan. Ia mengajukan pertanyaan klarifikasi, mengidentifikasi scope dan ambiguitas, lalu menyusun rencana detail sebelum satu baris kode pun disentuh.

Lalu jalankan `/start-work` dan Atlas mengambil alih. Tugas didistribusikan ke subagent spesialis. Setiap penyelesaian diverifikasi secara independen. Pembelajaran terakumulasi lintas tugas. Progress dilacak lintas sesi.

Gunakan Prometheus untuk proyek multi-hari, perubahan produksi yang kritis, refactoring kompleks, atau saat kamu ingin jejak keputusan yang terdokumentasi.

---

## Pencocokan Model Agent

Agent yang berbeda bekerja paling baik dengan model yang berbeda. Oh My OpenAgent secara otomatis menetapkan model optimal, tetapi kamu bisa mengkustomisasi semuanya.

### Konfigurasi Default

Model dikonfigurasi otomatis saat instalasi. Installer interaktif akan menanyakan provider apa yang kamu punya, lalu menghasilkan penetapan model yang optimal untuk setiap agent dan kategori.

Saat runtime, fallback chain memastikan pekerjaan terus berjalan meski provider favoritmu sedang down. Setiap agent punya urutan prioritas provider. Sistem mencoba provider satu per satu sampai menemukan model yang tersedia.

### Konfigurasi Model Kustom

Kamu bisa mengganti pengaturan agent atau kategori tertentu di config kamu:

```jsonc
{
  "$schema": "https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/dev/assets/oh-my-openagent.schema.json",

  "agents": {
    // Orkestrator utama: Claude Opus atau Kimi K2.5 bekerja paling baik
    "sisyphus": {
      "model": "kimi-for-coding/k2p5",
      "ultrawork": { "model": "anthropic/claude-opus-4-6", "variant": "max" },
    },

    // Agent riset: model yang lebih murah sudah cukup
    "librarian": { "model": "google/gemini-3-flash" },
    "explore": { "model": "github-copilot/grok-code-fast-1" },

    // Konsultasi arsitektur: GPT atau Claude Opus
    "oracle": { "model": "openai/gpt-5.4", "variant": "high" },
  },

  "categories": {
    // Pekerjaan frontend: Gemini unggul untuk tugas visual
    "visual-engineering": {
      "model": "google/gemini-3.1-pro",
      "variant": "high",
    },

    // Pekerjaan umum dengan effort tinggi
    "unspecified-high": { "model": "anthropic/claude-opus-4-6", "variant": "max" },

    // Tugas cepat: gunakan GPT-5.4-mini (cepat dan murah)
    "quick": { "model": "openai/gpt-5.4-mini" },

    // Reasoning mendalam: GPT-5.4
    "ultrabrain": { "model": "openai/gpt-5.4", "variant": "xhigh" },
  },
}
```

### Keluarga Model

**Model mirip Claude** (mengikuti instruksi, output terstruktur):

- Claude Opus 4.6, Claude Sonnet 4.6, Claude Haiku 4.5
- Kimi K2.5 — berperilaku sangat mirip Claude
- GLM 5 — perilaku mirip Claude, bagus untuk tugas luas

**Model GPT** (reasoning eksplisit, berbasis prinsip):

- GPT-5.4 — mesin coding mendalam, wajib untuk Hephaestus dan default untuk Oracle
- GPT-5-Nano — sangat murah, cepat untuk tugas utilitas

**Model dengan perilaku berbeda**:

- Gemini 3.1 Pro — unggul untuk tugas visual/frontend
- MiniMax M2.7 / M2.7-highspeed — cepat dan pintar untuk tugas utilitas
- Grok Code Fast 1 — dioptimalkan untuk grep/pencarian kode

Lihat [Agent-Model Matching Guide](./agent-model-matching-id.md) untuk detail lengkap model mana yang paling cocok untuk tiap agent, penggantian yang aman vs berbahaya, dan chain prioritas provider.

---

## Kenapa Lebih Baik daripada Claude Code Murni

Claude Code itu bagus. Tapi ia adalah satu agent yang menjalankan satu model dan mengerjakan semuanya sendirian.

Oh My OpenAgent mengubahnya menjadi tim yang terkoordinasi:

**Eksekusi paralel.** Claude Code memproses satu hal dalam satu waktu. OmO menjalankan background agent secara paralel — riset, implementasi, dan verifikasi terjadi bersamaan. Seperti punya 5 engineer, bukan 1.

**Hash-anchored edits.** Edit tool Claude Code gagal ketika model tidak bisa mereproduksi baris secara persis. `LINE#ID` content hashing milik OmO memvalidasi setiap edit sebelum diterapkan. Grok Code Fast 1 naik dari tingkat keberhasilan 6.7% ke 68.3% hanya dari perubahan ini.

**Intent Gate.** Claude Code menerima prompt lalu langsung jalan. OmO lebih dulu mengklasifikasikan intent sebenarnya — riset, implementasi, investigasi, perbaikan — lalu mengarahkannya sesuai itu. Lebih sedikit salah tafsir, hasil lebih baik.

**LSP + AST tools.** Rename tingkat workspace, go-to-definition, find-references, diagnostics pra-build, dan rewrite kode yang sadar AST. Presisi seperti IDE yang tidak dimiliki Claude Code biasa.

**Skill dengan embedded MCP.** Setiap skill membawa server MCP sendiri, dibatasi untuk tugas tersebut. Window konteks tetap bersih, tidak membengkak karena semua tool.

**Discipline enforcement.** Todo enforcer menarik agent yang sedang diam kembali bekerja. Comment checker membersihkan AI slop. Ralph Loop terus berjalan sampai 100% selesai. Sistem tidak membiarkan agent malas-malasan.

**Keunggulan fundamental.** Model punya temperamen berbeda. Claude berpikir mendalam. GPT bernalar secara arsitektural. Gemini memvisualisasikan. Haiku bergerak cepat. Tool satu model memaksamu memilih satu kepribadian untuk semua tugas. Oh My OpenAgent memanfaatkan semuanya, dengan routing berdasarkan jenis tugas. Ini bukan hack sementara — ini satu-satunya arsitektur yang masuk akal ketika model makin terspesialisasi. Kesenjangan antara orkestrasi multi-model dan keterbatasan single-model akan makin melebar setiap bulan. Kami bertaruh pada masa depan itu.

---

## Intent Gate

Sebelum bertindak pada permintaan apa pun, Sisyphus mengklasifikasikan intent aslimu.

Apakah kamu meminta riset? Implementasi? Investigasi? Perbaikan? Intent Gate mencari tahu apa yang sebenarnya kamu inginkan, bukan hanya kata-kata literal yang kamu ketik. Artinya, agent memahami konteks, nuansa, dan tujuan nyata di balik permintaanmu.

Claude Code tidak punya ini. Ia menerima prompt lalu langsung jalan. Oh My OpenAgent berpikir dulu, baru bertindak.

---

## Berikutnya

- **[Installation Guide](./installation-id.md)** — Instruksi penyiapan lengkap, autentikasi provider, dan troubleshooting
- **[Orchestration Guide](./orchestration-id.md)** — Penjelasan mendalam tentang kolaborasi agent, planning dengan Prometheus, dan eksekusi dengan Atlas
- **[Agent-Model Matching Guide](./agent-model-matching-id.md)** — Model mana yang paling cocok untuk tiap agent dan cara mengkustomisasinya
- **[Configuration Reference](../reference/configuration-id.md)** — Semua opsi config dengan contoh
- **[Features Reference](../reference/features-id.md)** — Dokumentasi fitur lengkap
- **[Manifesto](../manifesto-id.md)** — Filosofi di balik proyek ini

---

**Siap memulai?** Ketik `ultrawork` dan lihat apa yang bisa dilakukan tim AI yang terkoordinasi.
