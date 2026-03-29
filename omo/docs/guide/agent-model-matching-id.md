# Panduan Pencocokan Agent-Model

> **Untuk agent dan user**: Kenapa tiap agent butuh model tertentu — dan bagaimana mengkustomisasinya tanpa merusak sistem.

## Inti Utama: Model Itu Seperti Developer

Bayangkan model AI sebagai developer dalam satu tim. Masing-masing punya otak, kepribadian, dan kekuatan yang berbeda. **Sebuah model bukan sekadar "lebih pintar" atau "lebih bodoh." Ia berpikir dengan cara yang berbeda.** Beri instruksi yang sama ke Claude dan GPT, mereka akan menafsirkannya secara sangat berbeda.

Ini bukan bug. Inilah fondasi dari seluruh sistem.

Oh My OpenAgent menetapkan model untuk tiap agent agar cocok dengan _gaya kerjanya_ — seperti membangun tim di mana setiap orang berada di peran yang paling sesuai dengan kepribadiannya.

### Sisyphus: Sang Pemimpin yang Sosial

Sisyphus adalah developer yang kenal semua orang, aktif ke sana kemari, dan menyelesaikan banyak hal lewat komunikasi dan koordinasi. Ia berbicara dengan agent lain, memahami konteks seluruh codebase, mendelegasikan pekerjaan dengan cerdas, dan juga cukup bagus dalam coding. Tapi untuk masalah teknis yang sangat dalam dan murni teknis? Ia agak kesulitan.

**Inilah kenapa Sisyphus memakai Claude / Kimi / GLM.** Model ini unggul dalam:

- Mengikuti instruksi kompleks bertahap (prompt Sisyphus sekitar ~1.100 baris)
- Menjaga alur percakapan lewat banyak pemanggilan tool
- Memahami delegasi yang bernuansa dan pola orkestrasi
- Menghasilkan output yang terstruktur dan komunikatif

Memakai Sisyphus dengan model GPT lama akan seperti menempatkan project manager terbaikmu — yang mengoordinasikan semua orang, memimpin standup, dan menjaga tim tetap sinkron — sendirian di ruangan untuk men-debug race condition. Salah tempat. GPT-5.4 sekarang punya jalur prompt khusus untuk Sisyphus, tetapi GPT tetap bukan rekomendasi bawaan untuk orkestrator.

### Hephaestus: Spesialis Mendalam

Hephaestus adalah developer yang diam-diam ngoding seharian. Tidak banyak bicara. Mungkin terlihat canggung secara sosial. Tapi beri dia masalah teknis yang sulit dan ia akan muncul tiga jam kemudian dengan solusi yang tidak bisa ditemukan orang lain.

**Inilah kenapa Hephaestus memakai GPT-5.4.** GPT-5.4 memang dibuat untuk hal ini:

- Eksplorasi otonom yang dalam tanpa dipandu terus-menerus
- Reasoning lintas banyak file dalam codebase kompleks
- Eksekusi berbasis prinsip (beri tujuan, bukan resep)
- Bekerja mandiri dalam waktu lama

Memakai Hephaestus dengan GLM atau Kimi ibarat menugaskan developer paling komunikatif dan sosial untuk duduk sendirian dan hanya mengerjakan pekerjaan teknis yang sangat dalam. Pekerjaan selesai pada akhirnya, tapi ia tidak akan bersinar — kamu membuang tepat keahlian yang membuat mereka berharga.

### Intinya

Prompt setiap agent disetel agar cocok dengan kepribadian modelnya. **Saat kamu mengubah model, kamu mengubah otaknya — dan instruksi yang sama akan dipahami sangat berbeda.** Pencocokan model bukan soal "lebih baik" atau "lebih buruk." Ini soal kecocokan yang tepat.

---

## Cara Claude dan GPT Berpikir Secara Berbeda

Ini penting untuk memahami kenapa sebagian agent mendukung dua keluarga model, sementara yang lain tidak.

**Claude** merespons dengan baik pada prompt **berorientasi mekanik** — checklist detail, template, prosedur langkah demi langkah. Makin banyak aturan = makin patuh. Kamu bisa menulis prompt 1.100 baris dengan alur kerja bertingkat dan Claude akan mengikuti setiap langkah.

**GPT** (terutama 5.2+) merespons lebih baik pada prompt **berorientasi prinsip** — prinsip singkat, struktur XML, kriteria keputusan yang eksplisit. Makin banyak aturan = makin banyak permukaan kontradiksi = makin banyak drift. GPT bekerja paling baik ketika kamu menyatakan tujuan dan membiarkannya mencari mekanismenya sendiri.

Contoh nyata: prompt Claude untuk Prometheus sekitar ~1.100 baris di 7 file. Prompt GPT mencapai perilaku yang sama dengan 3 prinsip dalam ~121 baris. Hasil sama, pendekatannya sangat berbeda.

Agent yang mendukung kedua keluarga (Prometheus, Atlas) akan mendeteksi model kamu secara otomatis saat runtime dan mengganti prompt lewat `isGptModel()`. Kamu tidak perlu memikirkannya.

---

## Profil Agent

### Communicators → Claude / Kimi / GLM

Agent ini memakai prompt yang dioptimalkan untuk Claude — panjang, detail, berorientasi mekanik. Mereka butuh model yang bisa mengikuti instruksi kompleks dan bertingkat secara andal.

| Agent        | Peran              | Fallback Chain                         | Catatan                                                                                             |
| ------------ | ----------------- | -------------------------------------- | --------------------------------------------------------------------------------------------------- |
| **Sisyphus** | Orkestrator utama  | Claude Opus → opencode-go/kimi-k2.5 → K2P5 → Kimi K2.5 → GPT-5.4 → GLM-5 → Big Pickle | Claude-family dulu. GPT-5.4 punya dukungan prompt khusus. Kimi tersedia lewat banyak provider. |
| **Metis**    | Analis celah rencana | Claude Opus → GPT-5.4 → opencode-go/glm-5 → K2P5 | Claude lebih diprioritaskan. GPT-5.4 sebagai opsi kedua sebelum fallback GLM-5.                  |

### Agent Dual-Prompt → Claude diprioritaskan, GPT didukung

Agent ini membawa prompt terpisah untuk keluarga Claude dan GPT. Mereka mendeteksi model kamu secara otomatis dan mengganti prompt saat runtime.

| Agent          | Peran              | Fallback Chain                         | Catatan                                                                |
| -------------- | ----------------- | -------------------------------------- | ---------------------------------------------------------------------- |
| **Prometheus** | Perencana strategis | Claude Opus → GPT-5.4 → opencode-go/glm-5 → Gemini 3.1 Pro | Mode perencanaan berbasis interview. Prompt GPT ringkas dan berbasis prinsip. |
| **Atlas**      | Orkestrator todo   | Claude Sonnet → opencode-go/kimi-k2.5 → GPT-5.4 | Claude dulu, opencode-go sebagai perantara, GPT-5.4 sebagai opsi terakhir.   |

### Spesialis Mendalam → GPT

Agent ini dibuat untuk gaya GPT yang berbasis prinsip. Prompt mereka mengasumsikan eksekusi yang otonom dan berorientasi tujuan. Jangan ganti ke Claude.

| Agent          | Peran                    | Fallback Chain                         | Catatan                                            |
| -------------- | ----------------------- | -------------------------------------- | -------------------------------------------------- |
| **Hephaestus** | Autonomous deep worker  | GPT-5.4 (medium)                      | Butuh akses GPT. Sang tukang. |
| **Oracle**     | Konsultan arsitektur     | GPT-5.4 → Gemini 3.1 Pro → Claude Opus → opencode-go/glm-5 | Konsultasi high-IQ yang hanya baca.                  |
| **Momus**      | Peninjau tanpa ampun     | GPT-5.4 → Claude Opus → Gemini 3.1 Pro → opencode-go/glm-5 | Verifikasi dan review rencana. GPT-5.4 memakai variant xhigh. |

### Runner Utilitas → Kecepatan di Atas Kecerdasan

Agent ini melakukan grep, search, dan retrieval. Mereka sengaja memakai model tercepat dan termurah yang tersedia. **Jangan "upgrade" mereka ke Opus** — itu seperti mempekerjakan senior engineer untuk mengurus administrasi.

| Agent                 | Peran               | Fallback Chain                                 | Catatan                                                 |
| --------------------- | ------------------ | ---------------------------------------------- | ------------------------------------------------------- |
| **Explore**           | Grep codebase cepat | Grok Code Fast → opencode-go/minimax-m2.7 → opencode/minimax-m2.5 → Haiku → GPT-5-Nano | Kecepatan adalah segalanya. Jalankan 10 paralel. Menggunakan opencode-go/minimax-m2.7 jika katalog provider menyediakannya, lalu fallback ke opencode/minimax-m2.5. |
| **Librarian**         | Pencarian docs/kode | opencode-go/minimax-m2.7 → opencode/minimax-m2.5 → Haiku → GPT-5-Nano                  | Pengambilan docs tidak butuh reasoning dalam. Menggunakan opencode-go/minimax-m2.7 jika katalog provider menyediakannya, lalu fallback ke opencode/minimax-m2.5. |
| **Multimodal Looker** | Vision/screenshot  | GPT-5.4 → opencode-go/kimi-k2.5 → GLM-4.6v → GPT-5-Nano                                 | Menggunakan fallback multimodal-capable pertama yang tersedia. |
| **Sisyphus-Junior**   | Eksekutor kategori  | Claude Sonnet → opencode-go/kimi-k2.5 → GPT-5.4 → MiniMax M2.7 → Big Pickle              | Menangani tugas kategori yang didelegasikan. Default-nya setara Sonnet. |

---

## Keluarga Model

### Keluarga Claude

Komunikatif, mengikuti instruksi, output terstruktur. Paling cocok untuk agent yang harus mengikuti prompt bertahap dan kompleks.

| Model                 | Kekuatan                                                                    |
| --------------------- | --------------------------------------------------------------------------- |
| **Claude Opus 4.6**   | Terbaik secara keseluruhan. Kepatuhan tertinggi pada prompt kompleks. Default untuk Sisyphus. |
| **Claude Sonnet 4.6** | Lebih cepat, lebih murah. Keseimbangan bagus untuk tugas sehari-hari.      |
| **Claude Haiku 4.5**  | Cepat dan murah. Bagus untuk tugas cepat dan utilitas.                     |
| **Kimi K2.5**         | Berperilaku sangat mirip Claude. Serba bisa dengan biaya lebih rendah.     |
| **GLM 5**             | Perilaku mirip Claude. Solid untuk tugas orkestrasi.                        |

### Keluarga GPT

Berbasis prinsip, reasoning eksplisit, kemampuan teknis mendalam. Paling cocok untuk agent yang bekerja otonom pada masalah kompleks.

| Model             | Kekuatan                                                                                       |
| ----------------- | ----------------------------------------------------------------------------------------------- |
| **GPT-5.3 Codex** | Mesin coding mendalam. Eksplorasi otonom. Masih tersedia untuk kategori deep dan penggantian eksplisit. |
| **GPT-5.4**       | Intelijensi tinggi, reasoning strategis. Default untuk Oracle, Momus, dan fallback penting untuk Prometheus / Atlas. Memakai variant xhigh untuk Momus. |
| **GPT-5.4 Mini**  | Cepat + reasoning kuat. Cocok untuk tugas otonom ringan. Default untuk kategori quick. |
| **GPT-5-Nano**    | Sangat murah, cepat. Bagus untuk tugas utilitas sederhana.                                    |

### Model Lain

| Model                | Kekuatan                                                                                                    |
| -------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Gemini 3.1 Pro**   | Unggul untuk tugas visual/frontend. Gaya reasoning berbeda. Default untuk `visual-engineering` dan `artistry`. |
| **Gemini 3 Flash**   | Cepat. Bagus untuk pencarian docs dan tugas ringan.                                                         |
| **Grok Code Fast 1** | Grep kode super cepat. Default untuk agent Explore.                                                          |
| **MiniMax M2.7**     | Cepat dan pintar. Dipakai saat katalog provider menampilkan lini MiniMax terbaru, terutama lewat OpenCode Go. |
| **MiniMax M2.5**     | Entry katalog OpenCode lama yang masih dipakai di beberapa fallback chain demi kompatibilitas.              |

### OpenCode Go

Tier subscription premium ($10/bulan) yang memberi akses andal ke model frontier Tiongkok lewat infrastruktur OpenCode.

**Model yang Tersedia:**

| Model                    | Kegunaan                                                              |
| ------------------------ | --------------------------------------------------------------------- |
| **opencode-go/kimi-k2.5** | Mendukung vision, reasoning mirip Claude. Dipakai oleh Sisyphus, Atlas, Sisyphus-Junior, Multimodal Looker. |
| **opencode-go/glm-5**     | Model orkestrasi text-only. Dipakai oleh Oracle, Prometheus, Metis, Momus. |
| **opencode-go/minimax-m2.7** | Respons sangat murah dan cepat. Dipakai oleh Librarian, Explore, Atlas, dan Sisyphus-Junior untuk utilitas. |

**Kapan Dipakai:**

Model OpenCode Go muncul di fallback chain sebagai opsi perantara. Mereka menjembatani gap antara akses premium Claude dan alternatif tier gratis. Sistem mencoba model OpenCode Go sebelum fallback ke entry provider yang lebih murah seperti MiniMax atau Big Pickle, lalu alternatif GPT bila relevan.

**Skenario Hanya-Go:**

Beberapa identifier model seperti `k2p5` (Kimi K2.5 berbayar) dan `glm-5` mungkin hanya tersedia lewat subscription OpenCode Go di wilayah tertentu. Saat dikonfigurasi dengan identifier singkat ini, sistem menyelesaikannya lewat provider opencode-go terlebih dahulu.

### Tentang Fallback Tier Gratis

Kamu mungkin akan melihat nama model seperti `kimi-k2.5-free`, `minimax-m2.7`, `minimax-m2.5`, atau `big-pickle` (GLM 4.6) di source code atau log. Ini adalah entry spesifik provider atau entry yang dioptimalkan untuk kecepatan dalam fallback chain. Model MiniMax yang tepat bisa berbeda, tergantung katalog provider.

Kamu tidak perlu mengonfigurasinya. Sistem menyertakannya agar degradasinya halus ketika kamu tidak punya semua subscription berbayar. Kalau kamu punya versi berbayar, versi berbayar selalu diprioritaskan.

---

## Kategori Tugas

Saat agent mendelegasikan pekerjaan, mereka tidak memilih nama model — mereka memilih **kategori**. Kategori otomatis dipetakan ke model yang tepat.

| Kategori             | Kapan Dipakai             | Fallback Chain                               |
| -------------------- | -------------------------- | -------------------------------------------- |
| `visual-engineering` | Frontend, UI, CSS, desain  | Gemini 3.1 Pro → GLM 5 → Claude Opus → opencode-go/glm-5 → K2P5 |
| `ultrabrain`         | Butuh reasoning maksimal   | GPT-5.4 → Gemini 3.1 Pro → Claude Opus → opencode-go/glm-5 |
| `deep`               | Coding mendalam, logika kompleks | GPT-5.3 Codex → Claude Opus → Gemini 3.1 Pro |
| `artistry`           | Kreatif, pendekatan baru    | Gemini 3.1 Pro → Claude Opus → GPT-5.4       |
| `quick`              | Tugas sederhana dan cepat   | GPT-5.4 Mini → Claude Haiku → Gemini Flash → opencode-go/minimax-m2.7 → GPT-5-Nano |
| `unspecified-high`   | Pekerjaan kompleks umum     | Claude Opus → GPT-5.4 → GLM 5 → K2P5 → opencode-go/glm-5 → Kimi K2.5 |
| `unspecified-low`    | Pekerjaan standar umum      | Claude Sonnet → GPT-5.3 Codex → opencode-go/kimi-k2.5 → Gemini Flash |
| `writing`            | Teks, docs, prosa            | Gemini Flash → opencode-go/kimi-k2.5 → Claude Sonnet |

Lihat [Orchestration System Guide](./orchestration-id.md) untuk melihat bagaimana agent membagi tugas ke kategori.

---

## Kustomisasi

### Contoh Konfigurasi

```jsonc
{
  "$schema": "https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/dev/assets/oh-my-opencode.schema.json",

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

    // Prometheus mewarisi model sisyphus; cukup tambahkan arahan prompt
    "prometheus": {
      "prompt_append": "Leverage deep & quick agents heavily, always in parallel.",
    },
  },

  "categories": {
    "quick": { "model": "opencode/gpt-5-nano" },
    "unspecified-low": { "model": "anthropic/claude-sonnet-4-6" },
    "unspecified-high": { "model": "anthropic/claude-opus-4-6", "variant": "max" },
    "visual-engineering": {
      "model": "google/gemini-3.1-pro",
      "variant": "high",
    },
    "writing": { "model": "google/gemini-3-flash" },
  },

  // Batasi provider yang mahal; biarkan yang murah berjalan lebih bebas
  "background_task": {
    "providerConcurrency": {
      "anthropic": 3,
      "openai": 3,
      "opencode": 10,
      "zai-coding-plan": 10,
    },
    "modelConcurrency": {
      "anthropic/claude-opus-4-6": 2,
      "opencode/gpt-5-nano": 20,
    },
  },
}
```

Jalankan `opencode models` untuk melihat model yang tersedia, `opencode auth login` untuk autentikasi provider.

### Override Aman vs Berbahaya

**Aman** — tipe kepribadian sama:

- Sisyphus: Opus → Sonnet, Kimi K2.5, GLM 5 (semuanya model komunikatif)
- Prometheus: Opus → GPT-5.4 (otomatis berganti ke prompt GPT)
- Atlas: Claude Sonnet 4.6 → GPT-5.4 (otomatis berganti ke prompt GPT)

**Berbahaya** — mismatch kepribadian:

- Sisyphus → model GPT lama: **Masih cocoknya buruk. GPT-5.4 adalah satu-satunya jalur prompt GPT khusus.**
- Hephaestus → Claude: **Dibangun untuk gaya otonom Codex. Claude tidak bisa meniru ini.**
- Explore → Opus: **Pemborosan biaya besar. Explore butuh kecepatan, bukan kecerdasan.**
- Librarian → Opus: **Sama. Pencarian docs tidak butuh reasoning setingkat Opus.**

### Cara Resolusi Model Bekerja

Setiap agent punya fallback chain. Sistem mencoba model berdasarkan prioritas sampai menemukan yang tersedia lewat provider yang terhubung. Kamu tidak perlu mengonfigurasi provider per model. Cukup lakukan autentikasi (`opencode auth login`) dan sistem akan mencari tahu model mana yang tersedia dan dari mana.

Perputaran tab agent inti bersifat deterministik lewat field order runtime yang disuntikkan. Urutan prioritas tetap adalah Sisyphus (order: 1), Hephaestus (order: 2), Prometheus (order: 3), dan Atlas (order: 4), lalu agent lainnya menyusul.

Kustomisasi eksplisit selalu menang. Jika kamu menetapkan model tertentu untuk sebuah agent, pilihan itu akan diprioritaskan bahkan ketika data resolusi masih dingin.

Penggantian `variant` dan `reasoningEffort` dinormalisasi ke nilai yang didukung model, sehingga penggantian lintas provider tetap berjalan halus alih-alih gagal keras.

Kemampuan model berbasis models.dev, dengan cache yang bisa diperbarui dan diagnostik kemampuan. Gunakan `bunx oh-my-opencode refresh-model-capabilities` untuk memperbarui cache, atau atur `model_capabilities.auto_refresh_on_start` untuk pembaruan saat startup.

Untuk melihat model yang benar-benar akan dipakai agent kamu, jalankan `bunx oh-my-opencode doctor`. Itu menampilkan resolusi model efektif berdasarkan autentikasi dan config saat ini.

```text
Agent Request → User Override (jika dikonfigurasi) → Fallback Chain → System Default
```

### File-Based Prompts

Kamu bisa memuat system prompt agent dari file eksternal menggunakan URL `file://` di field `prompt`, atau menambahkan konten tambahan dengan `prompt_append`. Field `prompt_append` juga bekerja di kategori.

```jsonc
{
  "agents": {
    "sisyphus": {
      "prompt": "file:///path/to/custom-prompt.md"
    },
    "oracle": {
      "prompt_append": "file:///path/to/additional-context.md"
    }
  },
  "categories": {
    "deep": {
      "prompt_append": "file:///path/to/deep-category-append.md"
    }
  }
}
```

Konten file dimuat saat runtime dan disuntikkan ke system prompt agent. Mendukung ekspansi `~` untuk home directory dan path `file://` relatif.

---

## Lihat Juga

- [Installation Guide](./installation-id.md) — Penyiapan dan autentikasi
- [Orchestration System Guide](./orchestration-id.md) — Cara agent membagi tugas ke kategori
- [Configuration Reference](../reference/configuration-id.md) — Opsi konfigurasi lengkap
- [`src/shared/model-requirements.ts`](../../src/shared/model-requirements.ts) — Sumber kebenaran untuk fallback chain
