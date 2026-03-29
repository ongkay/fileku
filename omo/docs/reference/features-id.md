# Referensi Fitur Oh-My-OpenAgent

## Agents

Oh-My-OpenAgent menyediakan 11 agent AI spesialis. Masing-masing punya keahlian, model optimal, dan izin tool yang berbeda.

### Agent Inti

Perputaran tab agent inti bersifat deterministik lewat field order runtime yang disuntikkan. Urutan prioritas tetap adalah Sisyphus (order: 1), Hephaestus (order: 2), Prometheus (order: 3), dan Atlas (order: 4). Agent lainnya mengikuti setelah urutan inti yang stabil itu.

| Agent                 | Model              | Tujuan |
| --------------------- | ------------------ | ------ |
| **Sisyphus**          | `claude-opus-4-6`  | Orkestrator bawaan. Merencanakan, mendelegasikan, dan mengeksekusi tugas kompleks dengan subagent spesialis melalui eksekusi paralel yang agresif. Alur kerja berbasis todo dengan extended thinking (budget 32k). Fallback: `glm-5` → `big-pickle`. |
| **Hephaestus**        | `gpt-5.4`          | Sang Tukang yang Sah. Pekerja mendalam yang otonom dan terinspirasi dari deep mode milik AmpCode. Eksekusi berorientasi tujuan dengan riset menyeluruh sebelum bertindak. Menjelajahi pola codebase, menyelesaikan tugas end-to-end tanpa berhenti terlalu cepat. Dinamai dari dewa pandai besi dan kerajinan dalam mitologi Yunani. Butuh provider yang mendukung GPT. |
| **Oracle**            | `gpt-5.4`          | Untuk keputusan arsitektur, code review, dan debugging. Konsultasi baca-saja dengan reasoning logis yang sangat kuat dan analisis mendalam. Terinspirasi dari AmpCode. Fallback: `gemini-3.1-pro` → `claude-opus-4-6`. |
| **Librarian**         | `minimax-m2.7`     | Analisis multi-repo, pencarian dokumentasi, dan contoh implementasi OSS. Pemahaman codebase yang mendalam dengan jawaban berbasis bukti. Jalur utama OpenCode Go memakai MiniMax M2.7. Katalog provider lain bisa fallback ke MiniMax M2.5, lalu `claude-haiku-4-5` dan `gpt-5-nano`. |
| **Explore**           | `grok-code-fast-1` | Eksplorasi codebase yang cepat dan grep kontekstual. Jalur utama tetap memakai Grok Code Fast 1. MiniMax M2.7 sekarang dipakai saat katalog provider menyediakannya, sementara beberapa jalur fallback OpenCode masih memakai MiniMax M2.5 demi kompatibilitas katalog. |
| **Multimodal-Looker** | `gpt-5.4`          | Spesialis konten visual. Menganalisis PDF, gambar, dan diagram untuk mengambil informasi. Fallback: `k2p5` → `glm-4.6v` → `gpt-5-nano`. |

### Agent Perencanaan

| Agent          | Model             | Tujuan |
| -------------- | ----------------- | ------ |
| **Prometheus** | `claude-opus-4-6` | Perencana strategis dengan mode interview. Menyusun rencana kerja terperinci lewat tanya jawab bertahap. Fallback: `gpt-5.4` → `gemini-3.1-pro`. |
| **Metis**      | `claude-opus-4-6` | Konsultan rencana — analisis sebelum perencanaan. Mengidentifikasi intent tersembunyi, ambiguitas, dan titik rawan kegagalan AI. Fallback: `gpt-5.4` → `gemini-3.1-pro`. |
| **Momus**      | `gpt-5.4`         | Peninjau rencana — memvalidasi rencana terhadap standar kejelasan, keterverifikasian, dan kelengkapan. Fallback: `claude-opus-4-6` → `gemini-3.1-pro`. |

### Agent Orkestrasi

| Agent               | Model                  | Tujuan |
| ------------------- | ---------------------- | ------ |
| **Atlas**           | `claude-sonnet-4-6`    | Orkestrator todo-list. Menjalankan tugas yang telah direncanakan secara sistematis, mengelola item todo dan koordinasi kerja. Fallback: `gpt-5.4` (medium). |
| **Sisyphus-Junior** | _(bergantung kategori)_ | Eksekutor yang muncul dari kategori. Model dipilih otomatis berdasarkan kategori tugas (`visual-engineering`, `quick`, `deep`, dll). Dipakai saat agent utama mendelegasikan kerja lewat tool `task`. |

### Memanggil Agent

Agent utama memanggil mereka secara otomatis, tetapi kamu juga bisa memanggilnya secara eksplisit:

```text
Ask @oracle to review this design and propose an architecture
Ask @librarian how this is implemented - why does the behavior keep changing?
Ask @explore for the policy on this feature
```

### Pembatasan Tool

| Agent             | Pembatasan |
| ----------------- | ---------- |
| oracle            | Hanya-baca: tidak bisa write, edit, atau delegate (blocked: write, edit, task, call_omo_agent) |
| librarian         | Tidak bisa write, edit, atau delegate (blocked: write, edit, task, call_omo_agent) |
| explore           | Tidak bisa write, edit, atau delegate (blocked: write, edit, task, call_omo_agent) |
| multimodal-looker | Allowlist: hanya `read` |
| atlas             | Tidak bisa delegate (blocked: task, call_omo_agent) |
| momus             | Tidak bisa write, edit, atau delegate (blocked: write, edit, task) |

### Background Agents

Jalankan agent di background sambil terus bekerja:

- Biarkan GPT men-debug sementara Claude mencoba pendekatan lain
- Gemini menulis frontend sementara Claude menangani backend
- Jalankan pencarian paralel besar, lanjutkan implementasi, lalu pakai hasilnya saat siap

```text
# Jalankan di background
task(subagent_type="explore", load_skills=[], prompt="Find auth implementations", run_in_background=true)

# Lanjutkan bekerja...
# Sistem akan memberi notifikasi saat selesai

# Ambil hasil saat diperlukan
background_output(task_id="bg_abc123")
```

#### Visual Multi-Agent dengan Tmux

Aktifkan `tmux.enabled` untuk melihat background agent di pane tmux terpisah:

```json
{
  "tmux": {
    "enabled": true,
    "layout": "main-vertical"
  }
}
```

Saat berjalan di dalam tmux:

- Background agent muncul di pane baru
- Kamu bisa melihat banyak agent bekerja real-time
- Setiap pane menampilkan output agent secara langsung
- Pembersihan otomatis saat agent selesai
- **Urutan agent stabil**: perputaran tab agent inti bersifat deterministik lewat field order runtime yang disuntikkan (Sisyphus: 1, Hephaestus: 2, Prometheus: 3, Atlas: 4)

Kamu bisa mengkustomisasi model, prompt, dan izin agent di `oh-my-opencode.jsonc`.

## Sistem Kategori

Category adalah preset konfigurasi agent yang dioptimalkan untuk domain tertentu. Daripada mendelegasikan semuanya ke satu agent AI, jauh lebih efisien memanggil spesialis yang sesuai dengan jenis tugasnya.

### Apa Itu Category dan Kenapa Penting

- **Category**: "Jenis pekerjaan apa ini?" (menentukan model, temperature, dan pola pikir prompt)
- **Skill**: "Tool dan pengetahuan apa yang dibutuhkan?" (menyuntikkan pengetahuan khusus, tool MCP, dan alur kerja)

Dengan menggabungkan dua konsep ini, kamu bisa menghasilkan agent optimal lewat `task`.

### Kategori Bawaan

| Category             | Model Default                   | Use case |
| -------------------- | ------------------------------- | -------- |
| `visual-engineering` | `google/gemini-3.1-pro`         | Frontend, UI/UX, desain, styling, animasi |
| `ultrabrain`         | `openai/gpt-5.4` (xhigh)        | Reasoning logis mendalam, keputusan arsitektur kompleks yang butuh analisis luas |
| `deep`               | `openai/gpt-5.3-codex` (medium) | Problem-solving otonom berorientasi tujuan. Riset menyeluruh sebelum bertindak. Cocok untuk masalah pelik yang butuh pemahaman mendalam. |
| `artistry`           | `google/gemini-3.1-pro` (high)  | Tugas sangat kreatif/artistik, ide baru |
| `quick`              | `openai/gpt-5.4-mini`           | Tugas sepele — perubahan satu file, typo, modifikasi sederhana |
| `unspecified-low`    | `anthropic/claude-sonnet-4-6`   | Tugas yang tidak cocok dengan kategori lain, effort rendah |
| `unspecified-high`   | `anthropic/claude-opus-4-6` (max) | Tugas yang tidak cocok dengan kategori lain, effort tinggi |
| `writing`            | `google/gemini-3-flash`         | Dokumentasi, prosa, penulisan teknis |

### Penggunaan

Tentukan parameter `category` saat memanggil tool `task`.

```typescript
task({
  category: "visual-engineering",
  prompt: "Add a responsive chart component to the dashboard page",
});
```

### Kategori Kustom

Kamu bisa mendefinisikan category kustom di file config plugin. Selama masa transisi rename, basename `oh-my-openagent.json[c]` dan legacy `oh-my-opencode.json[c]` sama-sama dikenali.

#### Schema Konfigurasi Category

| Field               | Type    | Deskripsi |
| ------------------- | ------- | --------- |
| `description`       | string  | Deskripsi kategori yang bisa dibaca manusia. Ditampilkan di prompt task. |
| `model`             | string  | ID model AI yang dipakai (mis. `anthropic/claude-opus-4-6`) |
| `variant`           | string  | Variant model (mis. `max`, `xhigh`) |
| `temperature`       | number  | Tingkat kreativitas (0.0 ~ 2.0). Makin rendah makin deterministik. |
| `top_p`             | number  | Parameter nucleus sampling (0.0 ~ 1.0) |
| `prompt_append`     | string  | Konten tambahan untuk system prompt saat category dipilih |
| `thinking`          | object  | Konfigurasi thinking model (`{ type: "enabled", budgetTokens: 16000 }`) |
| `reasoningEffort`   | string  | Tingkat effort reasoning (`low`, `medium`, `high`) |
| `textVerbosity`     | string  | Tingkat verbosity teks (`low`, `medium`, `high`) |
| `tools`             | object  | Kontrol penggunaan tool (nonaktifkan dengan `{ "tool_name": false }`) |
| `maxTokens`         | number  | Jumlah token respons maksimum |
| `is_unstable_agent` | boolean | Tandai agent sebagai tidak stabil — memaksa mode background untuk pemantauan |

#### Contoh Konfigurasi

```jsonc
{
  "categories": {
    // 1. Define new custom category
    "korean-writer": {
      "model": "google/gemini-3-flash",
      "temperature": 0.5,
      "prompt_append": "You are a Korean technical writer. Maintain a friendly and clear tone.",
    },

    // 2. Override existing category (change model)
    "visual-engineering": {
      "model": "openai/gpt-5.4",
      "temperature": 0.8,
    },

    // 3. Configure thinking model and restrict tools
    "deep-reasoning": {
      "model": "anthropic/claude-opus-4-6",
      "thinking": {
        "type": "enabled",
        "budgetTokens": 32000,
      },
      "tools": {
        "websearch_web_search_exa": false,
      },
    },
  },
}
```

### Sisyphus-Junior sebagai Eksekutor Delegasi

Saat kamu memakai Category, agent khusus bernama **Sisyphus-Junior** yang akan mengerjakan tugasnya.

- **Karakteristik**: Tidak bisa **mendelegasikan ulang** tugas ke agent lain.
- **Tujuan**: Mencegah loop delegasi tak berujung dan menjaga fokus pada tugas yang diberikan.

## Konfigurasi Lanjutan

### Kompatibilitas Rename

Package dan binary yang dipublikasikan tetap `oh-my-opencode`. Di dalam `opencode.json`, compatibility layer sekarang lebih memprioritaskan plugin entry `oh-my-openagent`, sementara entry lama `oh-my-opencode` masih dimuat dengan peringatan. File config plugin (`oh-my-openagent.json[c]` atau legacy `oh-my-opencode.json[c]`) dikenali selama masa transisi. Jalankan `bunx oh-my-opencode doctor` untuk memeriksa peringatan nama package lama.

### Fallback Models

Konfigurasikan fallback chain per-agent dengan array yang bisa mencampur string model biasa dan object per-model:

```jsonc
{
  "agents": {
    "sisyphus": {
      "fallback_models": [
        "opencode/glm-5",
        { "model": "openai/gpt-5.4", "variant": "high" },
        { "model": "anthropic/claude-sonnet-4-6", "thinking": { "type": "enabled", "budgetTokens": 64000 } }
      ]
    }
  }
}
```

Saat model gagal, runtime bisa berpindah melalui array fallback yang sudah dikonfigurasi. Entry object memungkinkan kamu menyetel model cadangan itu sendiri, bukan cuma mengganti nama modelnya.

### File-Based Prompts

Muat system prompt agent dari file eksternal menggunakan URL `file://` di field `prompt`, atau tambahkan konten dengan `prompt_append`. Field `prompt_append` juga bekerja pada category.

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

Mendukung ekspansi `~` untuk home directory dan path relatif `file://`.

Berguna untuk:
- Menyimpan prompt di version control terpisah dari config
- Berbagi prompt lintas project
- Menjaga file config tetap ringkas
- Menambahkan konteks khusus category tanpa menduplikasi prompt dasar

Isi file dimuat saat runtime dan disuntikkan ke system prompt agent.

### Session Recovery

Sistem secara otomatis memulihkan kegagalan sesi yang umum tanpa campur tangan user:

- **Missing tool results**: merekonstruksi state tool yang masih bisa dipulihkan dan melewati tool-part ID yang tidak valid alih-alih menggagalkan seluruh proses recovery
- **Thinking block violations**: memulihkan dari ketidaksesuaian thinking block API
- **Empty messages**: merekonstruksi riwayat pesan saat konten hilang
- **Context window limits**: menangani error context window Claude yang terlampaui dengan pemadatan cerdas
- **JSON parse errors**: memulihkan dari output tool yang tidak valid

Pemulihan terjadi secara transparan saat agent berjalan. Kamu melihat hasilnya, bukan kegagalannya.

## Skills

Skills menyediakan alur kerja khusus dengan MCP server tertanam dan instruksi terperinci. Skill adalah mekanisme yang menyuntikkan **pengetahuan khusus (Context)** dan **tools (MCP)** untuk domain tertentu ke dalam agent.

### Skills Bawaan

| Skill              | Trigger                                                 | Deskripsi |
| ------------------ | ------------------------------------------------------- | --------- |
| **git-master**     | commit, rebase, squash, "who wrote", "when was X added" | Ahli Git. Mendeteksi gaya commit, memecah commit atomik, dan menyusun strategi rebase. Tiga spesialisasi: Commit Architect (commit atomik, urutan dependency, deteksi gaya), Rebase Surgeon (penulisan ulang history, resolusi konflik, pembersihan branch), History Archaeologist (mencari kapan/di mana perubahan tertentu diperkenalkan). |
| **playwright**     | Tugas browser, testing, screenshot                     | Otomasi browser lewat Playwright MCP. WAJIB DIPAKAI untuk verifikasi browser, browsing, web scraping, testing, dan screenshot. |
| **playwright-cli** | Tugas browser di Playwright CLI                         | Otomasi browser melalui integrasi Playwright CLI. Berguna saat skrip CLI langsung lebih disukai daripada MCP. |
| **agent-browser**  | Tugas browser di agent-browser                          | Otomasi browser lewat CLI `agent-browser`. Mencakup navigasi, snapshot, screenshot, inspeksi network, dan interaksi terskrip. |
| **dev-browser**    | Browser scripting yang stateful                         | Otomasi browser dengan state halaman yang tetap tersimpan untuk alur kerja iteratif dan sesi terautentikasi. |
| **frontend-ui-ux** | Tugas UI/UX, styling                                    | Persona desainer yang menjadi developer. Membuat UI/UX yang menonjol bahkan tanpa mockup desain. Menekankan arah estetika yang berani, tipografi khas, dan palet warna yang padu. |

#### Prinsip Inti `git-master`

**Banyak Commit sebagai Default**:

```text
3+ files -> MUST be 2+ commits
5+ files -> MUST be 3+ commits
10+ files -> MUST be 5+ commits
```

**Deteksi Gaya Otomatis**:

- Menganalisis 30 commit terakhir untuk bahasa (Korea/Inggris) dan gaya (semantic/plain/short)
- Otomatis mencocokkan konvensi commit repo kamu

**Penggunaan**:

```text
/git-master commit these changes
/git-master rebase onto main
/git-master who wrote this authentication code?
```

#### Proses Desain `frontend-ui-ux`

- **Proses Desain**: Tujuan, nada, constraint, pembeda
- **Arah Estetika**: Pilih yang ekstrem — brutalist, maksimalis, retro-futuristic, luxury, playful
- **Tipografi**: Font yang khas, hindari yang generik (Inter, Roboto, Arial)
- **Warna**: Palet yang padu dengan aksen tajam, hindari AI slop ungu-di-atas-putih
- **Gerakan**: Reveal bertahap yang kuat, trigger saat scroll, hover state yang mengejutkan
- **Anti-Pattern**: Font generik, layout yang mudah ditebak, desain template-an

### Opsi Otomasi Browser

Oh-My-OpenAgent menyediakan dua provider otomasi browser, dapat dikonfigurasi lewat `browser_automation_engine.provider`.

#### Opsi 1: Playwright MCP (Default)

```yaml
mcp:
  playwright:
    command: npx
    args: ["@playwright/mcp@latest"]
```

**Penggunaan**:

```text
/playwright Navigate to example.com and take a screenshot
```

#### Opsi 2: Agent Browser CLI (Vercel)

```json
{
  "browser_automation_engine": {
    "provider": "agent-browser"
  }
}
```

**Butuh instalasi**:

```bash
bun add -g agent-browser
```

**Penggunaan**:

```text
Use agent-browser to navigate to example.com and extract the main heading
```

**Kemampuan (Kedua Provider)**:

- Navigasi dan interaksi dengan halaman web
- Mengambil screenshot dan PDF
- Mengisi form dan klik elemen
- Menunggu network request
- Scrape konten

### Membuat Skill Kustom (`SKILL.md`)

Kamu bisa menambahkan skill kustom langsung ke `.opencode/skills/` di root project atau `~/.claude/skills/` di home directory.

**Contoh: `.opencode/skills/my-skill/SKILL.md`**

```markdown
---
name: my-skill
description: My special custom skill
mcp:
  my-mcp:
    command: npx
    args: ["-y", "my-mcp-server"]
---

# Prompt Skill Saya

This content will be injected into the agent's system prompt.
...
```

**Lokasi Pemuatan Skill** (urutan prioritas, tertinggi dulu):

- `.opencode/skills/*/SKILL.md` (project, bawaan OpenCode)
- `~/.config/opencode/skills/*/SKILL.md` (user, bawaan OpenCode)
- `.claude/skills/*/SKILL.md` (project, kompat Claude Code)
- `.agents/skills/*/SKILL.md` (project, konvensi Agents)
- `~/.agents/skills/*/SKILL.md` (user, konvensi Agents)

Skill dengan nama sama di prioritas yang lebih tinggi akan menimpa yang lebih rendah.

Nonaktifkan skill bawaan lewat `disabled_skills: ["playwright"]` di config.

### Strategi Kombinasi Category + Skill

Kamu bisa membuat agent spesialis yang kuat dengan menggabungkan Category dan Skill.

#### The Designer (Implementasi UI)

- **Category**: `visual-engineering`
- **load_skills**: `["frontend-ui-ux", "playwright"]`
- **Efek**: Mengimplementasikan UI yang estetis dan memverifikasi hasil render langsung di browser.

#### The Architect (Review Desain)

- **Category**: `ultrabrain`
- **load_skills**: `[]` (reasoning murni)
- **Efek**: Memanfaatkan reasoning GPT-5.4 xhigh untuk analisis arsitektur sistem yang mendalam.

#### The Maintainer (Perbaikan Cepat)

- **Category**: `quick`
- **load_skills**: `["git-master"]`
- **Efek**: Memakai model hemat biaya untuk memperbaiki kode dengan cepat dan membuat commit yang bersih.

### Panduan Prompt `task`

Saat mendelegasikan, prompt yang **jelas dan spesifik** itu penting. Sertakan 7 elemen ini:

1. **TASK**: Apa yang harus dikerjakan? (satu tujuan)
2. **EXPECTED OUTCOME**: Apa deliverable-nya?
3. **REQUIRED SKILLS**: Skill apa yang harus dimuat lewat `load_skills`?
4. **REQUIRED TOOLS**: Tool apa yang wajib dipakai? (whitelist)
5. **MUST DO**: Apa yang wajib dilakukan (constraint)
6. **MUST NOT DO**: Apa yang tidak boleh dilakukan
7. **CONTEXT**: Path file, pola yang sudah ada, materi referensi

**Contoh Buruk**:

> "Fix this"

**Contoh Baik**:

> **TASK**: Fix mobile layout breaking issue in `LoginButton.tsx`
> **CONTEXT**: `src/components/LoginButton.tsx`, using Tailwind CSS
> **MUST DO**: Change flex-direction at `md:` breakpoint
> **MUST NOT DO**: Modify existing desktop layout
> **EXPECTED**: Buttons align vertically on mobile

## Commands

Commands adalah alur kerja yang dipicu dengan slash dan menjalankan template yang sudah ditentukan.

### Command Bawaan

| Command              | Deskripsi |
| -------------------- | --------- |
| `/init-deep`         | Menginisialisasi knowledge base `AGENTS.md` yang hierarkis |
| `/ralph-loop`        | Memulai loop development yang mereferensikan dirinya sendiri sampai selesai |
| `/ulw-loop`          | Memulai ultrawork loop — lanjut terus dengan mode ultrawork |
| `/cancel-ralph`      | Membatalkan Ralph Loop yang aktif |
| `/refactor`          | Refactoring cerdas dengan LSP, AST-grep, analisis arsitektur, dan verifikasi TDD |
| `/start-work`        | Memulai sesi kerja Sisyphus dari rencana Prometheus |
| `/stop-continuation` | Menghentikan semua mekanisme continuation (ralph loop, todo continuation, boulder) untuk sesi ini |
| `/handoff`           | Membuat ringkasan konteks detail untuk melanjutkan kerja di sesi baru |

### `/init-deep`

**Tujuan**: Membuat file `AGENTS.md` hierarkis di seluruh project

**Penggunaan**:

```text
/init-deep [--create-new] [--max-depth=N]
```

Membuat file konteks khusus direktori yang otomatis dibaca agent:

```text
project/
├── AGENTS.md              # Konteks seluruh project
├── src/
│   ├── AGENTS.md          # Konteks khusus src
│   └── components/
│       └── AGENTS.md      # Konteks khusus komponen
```

### `/ralph-loop`

**Tujuan**: Loop development yang berjalan sendiri sampai tugas selesai

**Dinamai dari**: plugin Ralph Wiggum milik Anthropic

**Penggunaan**:

```text
/ralph-loop "Build a REST API with authentication"
/ralph-loop "Refactor the payment module" --max-iterations=50
```

**Perilaku**:

- Agent terus bekerja menuju tujuan
- Mendeteksi `<promise>DONE</promise>` untuk tahu kapan selesai
- Auto-continue jika agent berhenti tanpa menyelesaikan tugas
- Berakhir saat: completion terdeteksi, batas iterasi tercapai (default 100), atau `/cancel-ralph`

**Konfigurasi**: `{ "ralph_loop": { "enabled": true, "default_max_iterations": 100 } }`

### `/ulw-loop`

**Tujuan**: Sama seperti ralph-loop tetapi dengan mode ultrawork aktif

Semua berjalan pada intensitas maksimum — agent paralel, background task, dan eksplorasi agresif.

### `/refactor`

**Tujuan**: Refactoring cerdas dengan toolchain lengkap

**Penggunaan**:

```text
/refactor <target> [--scope=<file|module|project>] [--strategy=<safe|aggressive>]
```

**Fitur**:

- Rename dan navigasi berbasis LSP
- AST-grep untuk pattern matching
- Analisis arsitektur sebelum perubahan
- Verifikasi TDD setelah perubahan
- Pembuatan codemap

### `/start-work`

**Tujuan**: Memulai eksekusi dari rencana yang dibuat Prometheus

**Penggunaan**:

```text
/start-work [plan-name]
```

Memakai agent Atlas untuk mengeksekusi tugas yang sudah direncanakan secara sistematis.

### `/stop-continuation`

**Tujuan**: Menghentikan semua mekanisme continuation untuk sesi ini

Menghentikan ralph loop, todo continuation, dan state boulder. Gunakan saat kamu ingin agent menghentikan alur kerja multi-langkah yang sedang berjalan.

### `/handoff`

**Tujuan**: Membuat ringkasan konteks detail untuk melanjutkan kerja di sesi baru

Menghasilkan dokumen handoff terstruktur yang menangkap state saat ini, apa yang sudah dilakukan, apa yang tersisa, dan path file yang relevan — sehingga kelanjutan kerja di sesi baru terasa mulus.

### Command Kustom

Muat command kustom dari:

- `.opencode/command/*.md` (project, bawaan OpenCode)
- `~/.config/opencode/command/*.md` (user, bawaan OpenCode)
- `.claude/commands/*.md` (project, kompat Claude Code)
- `~/.config/opencode/commands/*.md` (user, kompat Claude Code)

## Tools

### Tool Pencarian Kode

| Tool     | Deskripsi |
| -------- | --------- |
| **grep** | Pencarian isi menggunakan regular expression. Bisa difilter dengan pola file. |
| **glob** | Pencocokan pola file yang cepat. Mencari file berdasarkan pola nama. |

### Tool Edit

| Tool     | Deskripsi |
| -------- | --------- |
| **edit** | Tool edit dengan hash-anchor. Memakai format `LINE#ID` untuk modifikasi yang presisi dan aman. Memvalidasi hash konten sebelum perubahan diterapkan — tanpa stale-line error. |

### Tool LSP (Fitur IDE untuk Agent)

| Tool                    | Deskripsi |
| ----------------------- | --------- |
| **lsp_diagnostics**     | Mendapatkan error/peringatan sebelum proses build |
| **lsp_prepare_rename**  | Memvalidasi operasi rename |
| **lsp_rename**          | Rename simbol di seluruh workspace |
| **lsp_goto_definition** | Lompat ke definisi simbol |
| **lsp_find_references** | Cari semua penggunaan di seluruh workspace |
| **lsp_symbols**         | Dapatkan outline file atau pencarian simbol workspace |

### Tool AST-Grep

| Tool                 | Deskripsi |
| -------------------- | --------- |
| **ast_grep_search**  | Pencarian pola kode yang paham AST (25 bahasa) |
| **ast_grep_replace** | Penggantian kode yang paham AST |

### Tool Delegasi

| Tool                  | Deskripsi |
| --------------------- | --------- |
| **call_omo_agent**    | Menjalankan agent explore/librarian. Mendukung `run_in_background`. |
| **task**              | Delegasi tugas berbasis kategori. Mendukung kategori bawaan seperti `visual-engineering`, `ultrabrain`, `deep`, `artistry`, `quick`, `unspecified-low`, `unspecified-high`, dan `writing`, atau penargetan agent langsung via `subagent_type`. |
| **background_output** | Mengambil hasil background task |
| **background_cancel** | Membatalkan background task yang sedang berjalan |

### Tool Analisis Visual

| Tool        | Deskripsi |
| ----------- | --------- |
| **look_at** | Menganalisis file media (PDF, gambar, diagram) lewat agent Multimodal-Looker. Mengambil informasi spesifik atau ringkasan dari dokumen, menjelaskan konten visual. |

### Tool Skill

| Tool          | Deskripsi |
| ------------- | --------- |
| **skill**     | Memuat dan menjalankan skill atau slash command berdasarkan nama. Mengembalikan instruksi detail dengan konteks yang sudah diterapkan. |
| **skill_mcp** | Memanggil operasi MCP server dari MCP yang tertanam dalam skill. |

### Tool Session

| Tool               | Deskripsi |
| ------------------ | --------- |
| **session_list**   | Menampilkan semua sesi OpenCode |
| **session_read**   | Membaca pesan dan riwayat dari satu sesi |
| **session_search** | Pencarian full-text di seluruh pesan sesi |
| **session_info**   | Mendapatkan metadata dan statistik sesi |

### Tool Manajemen Tugas

Butuh `experimental.task_system: true` di config.

| Tool            | Deskripsi |
| --------------- | --------- |
| **task_create** | Membuat tugas baru dengan ID otomatis |
| **task_get**    | Mengambil tugas berdasarkan ID |
| **task_list**   | Menampilkan semua tugas aktif |
| **task_update** | Mengubah tugas yang sudah ada |

#### Detail Task System

**Catatan soal keselarasan dengan Claude Code**: Implementasi ini mengikuti signature internal tool Task milik Claude Code (`TaskCreate`, `TaskUpdate`, `TaskList`, `TaskGet`) dan konvensi penamaan field (`subject`, `blockedBy`, `blocks`, dll). Namun, Anthropic belum menerbitkan dokumentasi resmi untuk tool ini. Ini adalah implementasi milik Oh My OpenAgent sendiri berdasarkan perilaku Claude Code yang diamati dan spesifikasi internal.

**Schema Task**:

```ts
interface Task {
  id: string; // T-{uuid}
  subject: string; // Imperative: "Run tests"
  description: string;
  status: "pending" | "in_progress" | "completed" | "deleted";
  activeForm?: string; // Present continuous: "Running tests"
  blocks: string[]; // Tasks this blocks
  blockedBy: string[]; // Tasks blocking this
  owner?: string; // Agent name
  metadata?: Record<string, unknown>;
  threadID: string; // Session ID (auto-set)
}
```

**Dependency dan Eksekusi Paralel**:

```text
[Build Frontend]    ──┐
                      ├──→ [Integration Tests] ──→ [Deploy]
[Build Backend]     ──┘
```

- Tugas dengan `blockedBy` kosong berjalan paralel
- Tugas yang bergantung menunggu sampai blocker selesai

**Contoh Workflow**:

```ts
TaskCreate({ subject: "Build frontend" }); // T-001
TaskCreate({ subject: "Build backend" }); // T-002
TaskCreate({ subject: "Run integration tests", blockedBy: ["T-001", "T-002"] }); // T-003

TaskList();
// T-001 [pending] Bangun frontend       blockedBy: []
// T-002 [pending] Bangun backend        blockedBy: []
// T-003 [pending] Tes integrasi         blockedBy: [T-001, T-002]

TaskUpdate({ id: "T-001", status: "completed" });
TaskUpdate({ id: "T-002", status: "completed" });
// T-003 sekarang tidak lagi terblokir
```

**Penyimpanan**: Task disimpan sebagai file JSON di `.sisyphus/tasks/`.

**Perbedaan dari TodoWrite**:

| Fitur            | TodoWrite      | Task System                |
| ---------------- | -------------- | -------------------------- |
| Penyimpanan      | Memori sesi    | File system                |
| Persistensi      | Hilang saat ditutup | Bertahan setelah restart |
| Dependency       | Tidak ada      | Dukungan penuh (`blockedBy`) |
| Eksekusi paralel | Manual         | Optimisasi otomatis        |

**Kapan Dipakai**: Gunakan Tasks saat pekerjaan punya banyak langkah dengan dependency, banyak subagent akan berkolaborasi, atau progres harus bertahan lintas sesi.

### Tool Terminal Interaktif

| Tool                 | Deskripsi |
| -------------------- | --------- |
| **interactive_bash** | Terminal berbasis tmux untuk aplikasi TUI (vim, htop, pudb). Kirim subcommand tmux langsung tanpa prefix. |

**Contoh Penggunaan**:

```bash
# Buat sesi baru
interactive_bash(tmux_command="new-session -d -s dev-app")

# Kirim penekanan tombol ke sesi
interactive_bash(tmux_command="send-keys -t dev-app 'vim main.py' Enter")

# Ambil output pane
interactive_bash(tmux_command="capture-pane -p -t dev-app")
```

**Poin Penting**:

- Command adalah subcommand tmux (tanpa prefix `tmux`)
- Gunakan untuk aplikasi interaktif yang butuh sesi persisten
- Command sekali jalan sebaiknya memakai tool `Bash` biasa dengan `&`

## Hooks

Hooks mencegat dan memodifikasi perilaku pada titik penting di lifecycle agent, meliputi pipeline sesi, pesan, tool, dan parameter.

### Event Hook

| Event           | Kapan                         | Bisa melakukan |
| --------------- | ----------------------------- | -------------- |
| **PreToolUse**  | Sebelum eksekusi tool         | Memblokir, memodifikasi input, menyuntikkan konteks |
| **PostToolUse** | Setelah eksekusi tool         | Menambah peringatan, memodifikasi output, menyuntikkan pesan |
| **Message**     | Saat pemrosesan pesan         | Mengubah konten, mendeteksi keyword, mengaktifkan mode |
| **Event**       | Saat perubahan lifecycle sesi | Recovery, fallback, notifikasi |
| **Transform**   | Saat transformasi konteks     | Menyuntikkan konteks, memvalidasi block |
| **Params**      | Saat mengatur parameter API   | Menyesuaikan setting model, tingkat effort |

### Hook Bawaan

#### Context & Injection

| Hook                            | Event                    | Deskripsi |
| ------------------------------- | ------------------------ | --------- |
| **directory-agents-injector**   | PreToolUse + PostToolUse | Menyuntikkan `AGENTS.md` secara otomatis saat membaca file. Menelusuri dari file ke root project, mengumpulkan semua `AGENTS.md`. Deprecated untuk OpenCode 1.1.37+ — otomatis nonaktif saat penyuntikan bawaan `AGENTS.md` tersedia. |
| **directory-readme-injector**   | PreToolUse + PostToolUse | Menyuntikkan `README.md` secara otomatis untuk konteks direktori. |
| **rules-injector**              | PreToolUse + PostToolUse | Menyuntikkan aturan dari `.claude/rules/` saat kondisi cocok. Mendukung glob dan `alwaysApply`. |
| **compaction-context-injector** | Event                    | Menjaga konteks penting saat sesi dipadatkan. |
| **context-window-monitor**      | Event                    | Memantau pemakaian context window dan konsumsi token. |
| **preemptive-compaction**       | Event                    | Memadatkan sesi secara proaktif sebelum mencapai batas token. |

#### Produktivitas & Kontrol

| Hook                        | Event               | Deskripsi |
| --------------------------- | ------------------- | --------- |
| **keyword-detector**        | Message + Transform | Mendeteksi keyword dan mengaktifkan mode: `ultrawork`/`ulw` (performa maksimum), `search`/`find` (eksplorasi paralel), `analyze`/`investigate` (analisis mendalam). |
| **think-mode**              | Params              | Mendeteksi otomatis kebutuhan extended thinking. Menangkap frasa seperti "think deeply", "ultrathink" dan menyesuaikan setting model. |
| **ralph-loop**              | Event + Message     | Mengelola kelanjutan loop yang mereferensikan dirinya sendiri. |
| **start-work**              | Message             | Menangani eksekusi command `/start-work`. |
| **auto-slash-command**      | Message             | Menjalankan slash command dari prompt secara otomatis. |
| **stop-continuation-guard** | Event + Message     | Menjaga mekanisme stop-continuation. |
| **category-skill-reminder** | Event + PostToolUse | Mengingatkan agent tentang skill kategori yang tersedia untuk delegasi. |
| **anthropic-effort**        | Params              | Menyesuaikan level effort API Anthropic berdasarkan konteks. |

#### Kualitas & Keamanan

| Hook                            | Event                    | Deskripsi |
| ------------------------------- | ------------------------ | --------- |
| **comment-checker**             | PostToolUse              | Mengingatkan agent agar mengurangi komentar berlebihan. Secara cerdas mengabaikan BDD, directive, dan docstring. |
| **thinking-block-validator**    | Transform                | Memvalidasi thinking block untuk mencegah error API. |
| **edit-error-recovery**         | PostToolUse + Event      | Memulihkan kegagalan pada tool edit. |
| **write-existing-file-guard**   | PreToolUse               | Mencegah file yang sudah ada tertimpa tanpa dibaca dulu. |
| **hashline-read-enhancer**      | PostToolUse              | Memperkaya output Read dengan penanda baris hash-anchor untuk tool edit hashline. |
| **hashline-edit-diff-enhancer** | PreToolUse + PostToolUse | Memperkaya operasi edit dengan penanda diff untuk tool edit hashline. |

#### Recovery & Stabilitas

| Hook                                        | Event           | Deskripsi |
| ------------------------------------------- | --------------- | --------- |
| **session-recovery**                        | Event           | Memulihkan error sesi — hasil tool yang hilang, masalah thinking block, pesan kosong. |
| **anthropic-context-window-limit-recovery** | Event           | Menangani batas context window Claude dengan halus. |
| **runtime-fallback**                        | Event + Message | Otomatis berpindah ke model cadangan saat terjadi API error yang bisa diulang (mis. 429, 503, 529), error salah konfigurasi provider key (mis. API key hilang), dan sinyal auto-retry (saat `timeout_seconds > 0`). Logika retry bisa dikonfigurasi dengan cooldown per-model. |
| **model-fallback**                          | Event + Message | Mengelola fallback chain saat model utama tidak tersedia. |
| **json-error-recovery**                     | PostToolUse     | Memulihkan error JSON parse pada output tool. |

#### Truncation & Context Management

| Hook                      | Event       | Deskripsi |
| ------------------------- | ----------- | --------- |
| **tool-output-truncator** | PostToolUse | Memotong output dari tool Grep, Glob, LSP, dan AST-grep. Menyesuaikan secara dinamis berdasarkan context window. |

#### Notifications & UX

| Hook                         | Event               | Deskripsi |
| ---------------------------- | ------------------- | --------- |
| **auto-update-checker**      | Event               | Memeriksa versi baru saat pembuatan sesi, menampilkan toast awal dengan versi dan status Sisyphus. |
| **background-notification**  | Event               | Memberi notifikasi saat tugas background agent selesai. |
| **session-notification**     | Event               | Notifikasi OS saat agent tidak lagi aktif. Bekerja di macOS, Linux, dan Windows. |
| **agent-usage-reminder**     | PostToolUse + Event | Mengingatkan agar memanfaatkan agent spesialis untuk hasil yang lebih baik. |
| **question-label-truncator** | PreToolUse          | Memotong label pertanyaan yang terlalu panjang di UI tool Question. |

#### Manajemen Tugas

| Hook                             | Event               | Deskripsi |
| -------------------------------- | ------------------- | --------- |
| **task-resume-info**             | PostToolUse         | Menyediakan informasi resume task untuk kelanjutan kerja. |
| **delegate-task-retry**          | PostToolUse + Event | Mengulang pemanggilan delegasi task yang gagal. |
| **empty-task-response-detector** | PostToolUse         | Mendeteksi respons kosong dari task yang didelegasikan. |
| **tasks-todowrite-disabler**     | PreToolUse          | Menonaktifkan tool TodoWrite saat task system aktif. |

#### Continuation

| Hook                           | Event | Deskripsi |
| ------------------------------ | ----- | --------- |
| **todo-continuation-enforcer** | Event | Memaksa penyelesaian todo — menarik agent yang berhenti bekerja kembali aktif. |
| **compaction-todo-preserver**  | Event | Menjaga state todo saat sesi dipadatkan. |
| **unstable-agent-babysitter**  | Event | Menangani perilaku agent yang tidak stabil dengan strategi pemulihan. |

#### Integration

| Hook                         | Event               | Deskripsi |
| ---------------------------- | ------------------- | --------- |
| **claude-code-hooks**        | All                 | Menjalankan hook dari `settings.json` milik Claude Code. |
| **atlas**                    | Multiple            | Logika orkestrasi utama untuk sesi kerja berbasis todo. |
| **interactive-bash-session** | PostToolUse + Event | Mengelola sesi tmux untuk CLI interaktif. |
| **non-interactive-env**      | PreToolUse          | Menangani keterbatasan environment non-interaktif. |

#### Specialized

| Hook                        | Event      | Deskripsi |
| --------------------------- | ---------- | --------- |
| **prometheus-md-only**      | PreToolUse | Memaksa output hanya markdown untuk perencana Prometheus. |
| **no-sisyphus-gpt**         | Message    | Mencegah Sisyphus berjalan di model GPT yang tidak kompatibel. |
| **no-hephaestus-non-gpt**   | Message    | Mencegah Hephaestus berjalan di model non-GPT. |
| **sisyphus-junior-notepad** | PreToolUse | Mengelola state notepad untuk agent Sisyphus-Junior. |

### Integrasi Hook Claude Code

Jalankan skrip kustom lewat `settings.json` milik Claude Code:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [{ "type": "command", "command": "eslint --fix $FILE" }]
      }
    ]
  }
}
```

**Lokasi hook**:

- `~/.claude/settings.json` (user)
- `./.claude/settings.json` (project)
- `./.claude/settings.local.json` (lokal, di-ignore Git)

### Menonaktifkan Hook

Nonaktifkan hook tertentu di config:

```json
{
  "disabled_hooks": ["comment-checker"]
}
```

## MCPs

### MCP Bawaan

| MCP           | Deskripsi |
| ------------- | --------- |
| **websearch** | Pencarian web real-time yang didukung Exa AI |
| **context7**  | Pencarian dokumentasi resmi untuk library/framework apa pun |
| **grep_app**  | Pencarian kode super cepat di repo GitHub publik. Sangat bagus untuk menemukan contoh implementasi. |

### MCP yang Tertanam dalam Skill

Skill bisa membawa MCP server sendiri:

```yaml
---
description: Browser automation skill
mcp:
  playwright:
    command: npx
    args: ["-y", "@anthropic-ai/mcp-playwright"]
---
```

Tool `skill_mcp` memanggil operasi ini dengan penemuan schema penuh.

#### MCP dengan OAuth

Skill dapat mendefinisikan remote MCP server yang dilindungi OAuth. OAuth 2.1 dengan kepatuhan penuh RFC (RFC 9728, 8414, 8707, 7591) didukung:

```yaml
---
description: My API skill
mcp:
  my-api:
    url: https://api.example.com/mcp
    oauth:
      clientId: ${CLIENT_ID}
      scopes: ["read", "write"]
---
```

Saat skill MCP punya konfigurasi `oauth`:

- **Auto-discovery**: Mengambil `/.well-known/oauth-protected-resource` (RFC 9728), fallback ke `/.well-known/oauth-authorization-server` (RFC 8414)
- **Dynamic Client Registration**: Mendaftarkan otomatis ke server yang mendukung RFC 7591 (clientId jadi opsional)
- **PKCE**: Wajib untuk semua alur
- **Resource Indicators**: Dibuat otomatis dari URL MCP sesuai RFC 8707
- **Token Storage**: Disimpan di `~/.config/opencode/mcp-oauth.json` (chmod 0600)
- **Auto-refresh**: Token diperbarui saat 401; step-up authorization saat 403 dengan `WWW-Authenticate`
- **Dynamic Port**: Server callback OAuth memakai port tersedia yang ditemukan otomatis

Lakukan autentikasi lebih dulu lewat CLI:

```bash
bunx oh-my-opencode mcp oauth login <server-name> --server-url https://api.example.com
```

## Kemampuan Model

Kemampuan model berbasis models.dev, dengan cache yang bisa di-refresh dan diagnostik kompatibilitas. Sistem menggabungkan data snapshot models.dev bawaan, data cache yang diperbarui secara opsional, metadata runtime provider, dan heuristik saat metadata yang tepat tidak tersedia.

### Refresh Kemampuan

Perbarui cache lokal dengan informasi model terbaru:

```bash
bunx oh-my-opencode refresh-model-capabilities
```

Atur pembaruan otomatis saat startup:

```jsonc
{
  "model_capabilities": {
    "enabled": true,
    "auto_refresh_on_start": true,
    "refresh_timeout_ms": 5000,
    "source_url": "https://models.dev/api.json"
  }
}
```

### Diagnostik Kemampuan

Jalankan `bunx oh-my-opencode doctor` untuk melihat diagnostik kemampuan, termasuk:
- resolusi model efektif untuk agent dan category
- peringatan saat model yang dikonfigurasi bergantung pada compatibility fallback
- detail kompatibilitas penggantian di samping output resolusi model

## Penyuntikan Konteks

### `AGENTS.md` per Direktori

Menyuntikkan `AGENTS.md` secara otomatis saat membaca file. Menelusuri dari direktori file ke root project:

```text
project/
├── AGENTS.md              # Injected first
├── src/
│   ├── AGENTS.md          # Injected second
│   └── components/
│       ├── AGENTS.md      # Injected third
│       └── Button.tsx     # Reading this injects all 3
```

### Aturan Kondisional

Menyuntikkan aturan dari `.claude/rules/` saat kondisi cocok:

```markdown
---
globs: ["*.ts", "src/**/*.js"]
description: "TypeScript/JavaScript coding rules"
---

- Use PascalCase for interface names
- Use camelCase for function names
```

Mendukung:

- file `.md` dan `.mdc`
- field `globs` untuk pattern matching
- `alwaysApply: true` untuk aturan tanpa syarat
- Menelusuri ke atas dari file ke root project, plus `~/.claude/rules/`

## Kompatibilitas Claude Code

Lapisan kompatibilitas penuh untuk konfigurasi Claude Code.

### Loader Config

| Type         | Lokasi |
| ------------ | ------ |
| **Commands** | `~/.config/opencode/commands/`, `.claude/commands/` |
| **Skills**   | `~/.config/opencode/skills/*/SKILL.md`, `.claude/skills/*/SKILL.md` |
| **Agents**   | `~/.config/opencode/agents/*.md`, `.claude/agents/*.md` |
| **MCPs**     | `~/.claude.json`, `~/.config/opencode/.mcp.json`, `.mcp.json`, `.claude/.mcp.json` |

Config MCP mendukung ekspansi environment variable: `${VAR}`.

### Toggle Kompatibilitas

Nonaktifkan fitur tertentu:

```json
{
  "claude_code": {
    "mcp": false,
    "commands": false,
    "skills": false,
    "agents": false,
    "hooks": false,
    "plugins": false
  }
}
```

| Toggle     | Menonaktifkan |
| ---------- | ------------- |
| `mcp`      | file `.mcp.json` (tetap mempertahankan MCP bawaan) |
| `commands` | pemuatan command dari path Claude Code |
| `skills`   | pemuatan skill dari path Claude Code |
| `agents`   | pemuatan agent dari path Claude Code (tetap mempertahankan agent bawaan) |
| `hooks`    | hook `settings.json` |
| `plugins`  | plugin marketplace Claude Code |

Nonaktifkan plugin tertentu:

```json
{
  "claude_code": {
    "plugins_override": {
      "claude-mem@thedotmack": false
    }
  }
}
```
