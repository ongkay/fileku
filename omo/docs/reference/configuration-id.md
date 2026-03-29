# Referensi Konfigurasi

Referensi lengkap untuk konfigurasi plugin Oh My OpenCode. Selama masa transisi rename, runtime mengenali file `oh-my-openagent.json[c]` dan legacy `oh-my-opencode.json[c]`.

---

## Daftar Isi

- [Memulai](#memulai)
  - [Lokasi File](#lokasi-file)
  - [Contoh Mulai Cepat](#contoh-mulai-cepat)
- [Konsep Inti](#konsep-inti)
  - [Agents](#agents)
  - [Categories](#categories)
  - [Model Resolution](#model-resolution)
- [Task System](#task-system)
  - [Background Tasks](#background-tasks)
  - [Sisyphus Agent](#sisyphus-agent)
  - [Sisyphus Tasks](#sisyphus-tasks)
- [Fitur](#fitur)
  - [Skills](#skills)
  - [Hooks](#hooks)
  - [Commands](#commands)
  - [Browser Automation](#browser-automation)
  - [Tmux Integration](#tmux-integration)
  - [Git Master](#git-master)
  - [Comment Checker](#comment-checker)
  - [Notification](#notification)
  - [MCPs](#mcps)
  - [LSP](#lsp)
- [Lanjutan](#lanjutan)
  - [Fallback Runtime](#fallback-runtime)
  - [Model Capabilities](#model-capabilities)
  - [Hashline Edit](#hashline-edit)
  - [Experimental](#experimental)
- [Referensi](#referensi)
  - [Environment Variables](#environment-variables)
  - [Provider-Specific](#provider-specific)

---

## Memulai

### Lokasi File

Config user dimuat lebih dulu, lalu config project akan menimpanya. Di setiap direktori, compatibility layer mengenali basename baru dan basename lama.

1. Config project: `.opencode/oh-my-openagent.json[c]` atau `.opencode/oh-my-opencode.json[c]`
2. Config user (`.jsonc` lebih disarankan daripada `.json`):

| Platform    | Kandidat path |
| ----------- | ------------- |
| macOS/Linux | `~/.config/opencode/oh-my-openagent.json[c]`, `~/.config/opencode/oh-my-opencode.json[c]` |
| Windows     | `%APPDATA%\opencode\oh-my-openagent.json[c]`, `%APPDATA%\opencode\oh-my-opencode.json[c]` |

**Kompatibilitas rename:** Package dan binary CLI yang dipublikasikan tetap `oh-my-opencode`. Pendaftaran plugin OpenCode lebih memprioritaskan `oh-my-openagent`, sementara entry `oh-my-opencode` dan basename config lama masih dimuat selama masa transisi. Deteksi config mengecek `oh-my-opencode` sebelum `oh-my-openagent`, jadi jika kedua basename ada dalam direktori yang sama, file lama `oh-my-opencode.*` saat ini yang dipakai.
JSONC mendukung `// line comments`, `/* block comments */`, dan trailing comma.

Aktifkan schema autocomplete:

```json
{
  "$schema": "https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/dev/assets/oh-my-opencode.schema.json"
}
```

Jalankan `bunx oh-my-opencode install` untuk penyiapan terpandu. Jalankan `opencode models` untuk melihat model yang tersedia.

### Contoh Mulai Cepat

Berikut contoh konfigurasi awal yang praktis:

```jsonc
{
  "$schema": "https://raw.githubusercontent.com/code-yeongyu/oh-my-openagent/dev/assets/oh-my-opencode.schema.json",

  "agents": {
    // Orkestrator utama: Claude Opus atau Kimi K2.5 bekerja paling baik
    "sisyphus": {
      "model": "kimi-for-coding/k2p5",
      "ultrawork": { "model": "anthropic/claude-opus-4-6", "variant": "max" },
    },

    // Agent riset: model cepat dan murah sudah cukup
    "librarian": { "model": "google/gemini-3-flash" },
    "explore": { "model": "github-copilot/grok-code-fast-1" },

    // Konsultasi arsitektur: GPT-5.4 atau Claude Opus
    "oracle": { "model": "openai/gpt-5.4", "variant": "high" },

    // Prometheus mewarisi model sisyphus; cukup tambahkan arahan prompt
    "prometheus": {
      "prompt_append": "Leverage deep & quick agents heavily, always in parallel.",
    },
  },

  "categories": {
    // quick - tugas remeh
    "quick": { "model": "opencode/gpt-5-nano" },

    // unspecified-low - tugas dengan tingkat sedang
    "unspecified-low": { "model": "anthropic/claude-sonnet-4-6" },

    // unspecified-high - pekerjaan kompleks
    "unspecified-high": { "model": "anthropic/claude-opus-4-6", "variant": "max" },

    // writing - dokumentasi/prosa
    "writing": { "model": "google/gemini-3-flash" },

    // visual-engineering - Gemini unggul untuk tugas visual
    "visual-engineering": {
      "model": "google/gemini-3.1-pro",
      "variant": "high",
    },

    // Kategori kustom untuk operasi git
    "git": {
      "model": "opencode/gpt-5-nano",
      "description": "All git operations",
      "prompt_append": "Focus on atomic commits, clear messages, and safe operations.",
    },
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

  "experimental": { "aggressive_truncation": true, "task_system": true },
  "tmux": { "enabled": false },
}
```

---

## Konsep Inti

### Agents

Ganti pengaturan agent bawaan. Agent yang tersedia: `sisyphus`, `hephaestus`, `prometheus`, `oracle`, `librarian`, `explore`, `multimodal-looker`, `metis`, `momus`, `atlas`.

```json
{
  "agents": {
    "explore": { "model": "anthropic/claude-haiku-4-5", "temperature": 0.5 },
    "multimodal-looker": { "disable": true }
  }
}
```

Nonaktifkan agent sepenuhnya: `{ "disabled_agents": ["oracle", "multimodal-looker"] }`

Agent inti menerima field runtime `order` yang disuntikkan untuk perputaran Tab yang deterministik di UI: Sisyphus = 1, Hephaestus = 2, Prometheus = 3, Atlas = 4. Ini bukan key config yang bisa diubah user.

#### Opsi Agent

| Opsi              | Type          | Deskripsi |
| ----------------- | ------------- | --------- |
| `model`           | string        | Menentukan model (`provider/model`) |
| `fallback_models` | string\|array | Model cadangan saat API error. Mendukung string atau array campuran berisi string dan object per-model |
| `temperature`     | number        | Sampling temperature |
| `top_p`           | number        | Top-p sampling |
| `prompt`          | string        | Mengganti system prompt. Mendukung URI `file://` |
| `prompt_append`   | string        | Menambahkan ke system prompt. Mendukung URI `file://` |
| `tools`           | array         | Daftar tool yang diizinkan |
| `disable`         | boolean       | Nonaktifkan agent ini |
| `mode`            | string        | Mode agent |
| `color`           | string        | Warna UI |
| `permission`      | object        | Izin per-tool (lihat di bawah) |
| `category`        | string        | Mewarisi model dari category |
| `variant`         | string        | Variant model: `max`, `high`, `medium`, `low`, `xhigh`. Dinormalisasi ke nilai yang didukung |
| `maxTokens`       | number        | Token respons maksimum |
| `thinking`        | object        | Anthropic extended thinking |
| `reasoningEffort` | string        | Tingkat reasoning OpenAI: `none`, `minimal`, `low`, `medium`, `high`, `xhigh`. Dinormalisasi ke nilai yang didukung |
| `textVerbosity`   | string        | Verbositas teks: `low`, `medium`, `high` |
| `providerOptions` | object        | Opsi khusus provider |

#### Anthropic Extended Thinking

```json
{
  "agents": {
    "oracle": { "thinking": { "type": "enabled", "budgetTokens": 200000 } }
  }
}
```

#### Izin Agent

Kontrol tool yang boleh dipakai agent:

```json
{
  "agents": {
    "explore": {
      "permission": {
        "edit": "deny",
        "bash": "ask",
        "webfetch": "allow"
      }
    }
  }
}
```

| Permission           | Nilai |
| -------------------- | ----- |
| `edit`               | `ask` / `allow` / `deny` |
| `bash`               | `ask` / `allow` / `deny` atau per-command: `{ "git": "allow", "rm": "deny" }` |
| `webfetch`           | `ask` / `allow` / `deny` |
| `doom_loop`          | `ask` / `allow` / `deny` |
| `external_directory` | `ask` / `allow` / `deny` |

#### `fallback_models` dengan Setelan per-Model

`fallback_models` menerima string model tunggal atau array. Entry array bisa berupa string biasa atau object dengan pengaturan model masing-masing:

```jsonc
{
  "agents": {
    "sisyphus": {
      "model": "anthropic/claude-opus-4-6",
      "fallback_models": [
        // Fallback sederhana berbentuk string
        "openai/gpt-5.4",
        // Objek dengan pengaturan per-model
        {
          "model": "google/gemini-3.1-pro",
          "variant": "high",
          "temperature": 0.2
        },
        {
          "model": "anthropic/claude-sonnet-4-6",
          "thinking": { "type": "enabled", "budgetTokens": 64000 }
        }
      ]
    }
  }
}
```

Entry object mendukung: `model`, `variant`, `reasoningEffort`, `temperature`, `top_p`, `maxTokens`, `thinking`.

#### URI File untuk Prompt

`prompt` dan `prompt_append` sama-sama mendukung memuat konten dari file lewat URI `file://`. `prompt_append` di level category juga mendukung bentuk URI yang sama.

```jsonc
{
  "agents": {
    "sisyphus": {
      "prompt_append": "file:///absolute/path/to/prompt.txt"
    },
    "oracle": {
      "prompt": "file://./relative/to/project/prompt.md"
    },
    "explore": {
      "prompt_append": "file://~/home/dir/prompt.txt"
    }
  },
  "categories": {
    "custom": {
      "model": "anthropic/claude-sonnet-4-6",
      "prompt_append": "file://./category-context.md"
    }
  }
}
```

Path bisa berupa absolut (`file:///abs/path`), relatif ke root project (`file://./rel/path`), atau relatif ke home (`file://~/home/path`). Jika URI file tidak bisa didekode, di-resolve, atau dibaca, OmO akan menyisipkan placeholder peringatan ke prompt, bukan gagal total.

### Categories

Delegasi model khusus domain yang dipakai oleh tool `task()`. Saat Sisyphus mendelegasikan kerja, ia memilih category, bukan nama model.

#### Kategori Bawaan

| Category             | Model Default                   | Deskripsi |
| -------------------- | ------------------------------- | --------- |
| `visual-engineering` | `google/gemini-3.1-pro` (high)  | Frontend, UI/UX, desain, animasi |
| `ultrabrain`         | `openai/gpt-5.4` (xhigh)        | Reasoning logis mendalam, arsitektur kompleks |
| `deep`               | `openai/gpt-5.3-codex` (medium) | Problem-solving otonom, riset menyeluruh |
| `artistry`           | `google/gemini-3.1-pro` (high)  | Pendekatan kreatif/tidak konvensional |
| `quick`              | `openai/gpt-5.4-mini`           | Tugas sepele, perbaikan typo, perubahan satu file |
| `unspecified-low`    | `anthropic/claude-sonnet-4-6`   | Tugas umum, effort rendah |
| `unspecified-high`   | `anthropic/claude-opus-4-6` (max) | Tugas umum, effort tinggi |
| `writing`            | `google/gemini-3-flash`         | Dokumentasi, prosa, penulisan teknis |

> **Catatan**: Default bawaan hanya berlaku jika category itu ada di config kamu. Kalau tidak, model default sistem yang dipakai.

#### Opsi Category

| Opsi                | Type          | Default | Deskripsi |
| ------------------- | ------------- | ------- | --------- |
| `model`             | string        | -       | Override model |
| `fallback_models`   | string\|array | -       | Model cadangan saat API error. Mendukung string atau array campuran berisi string dan object per-model |
| `temperature`       | number        | -       | Sampling temperature |
| `top_p`             | number        | -       | Top-p sampling |
| `maxTokens`         | number        | -       | Token respons maksimum |
| `thinking`          | object        | -       | Anthropic extended thinking |
| `reasoningEffort`   | string        | -       | OpenAI reasoning effort. Nilai yang tidak didukung akan dinormalisasi |
| `textVerbosity`     | string        | -       | Verbositas teks |
| `tools`             | array         | -       | Tool yang diizinkan |
| `prompt_append`     | string        | -       | Menambahkan ke system prompt |
| `variant`           | string        | -       | Variant model. Nilai yang tidak didukung akan dinormalisasi |
| `description`       | string        | -       | Ditampilkan di prompt tool `task()` |
| `is_unstable_agent` | boolean       | `false` | Paksa mode background + monitoring. Otomatis aktif untuk model Gemini. |

Nonaktifkan category: `{ "disabled_categories": ["ultrabrain"] }`

### Model Resolution

Prioritas runtime:

1. **Model yang dipilih di UI** - model yang dipilih di UI OpenCode, untuk agent utama
2. **Penggantian user** - model yang disetel di config → dipakai persis apa adanya. Bahkan saat cache masih dingin, konfigurasi eksplisit user didahulukan dari fallback chain hardcoded
3. **Category bawaan** - model yang diwarisi dari config category yang ditetapkan
4. **`fallback_models` user** - daftar cadangan yang dikonfigurasi user dicoba sebelum fallback chain bawaan
5. **Provider fallback chain** - chain provider/model bawaan dari source OmO
6. **System default** - model bawaan yang dikonfigurasi OpenCode

#### Kompatibilitas Setelan Model

Setelan model dinormalisasi terhadap kemampuan model alih-alih langsung gagal.

Field yang dinormalisasi:

- `variant` - diturunkan ke nilai terdekat yang didukung
- `reasoningEffort` - diturunkan ke nilai terdekat yang didukung, atau dihapus jika tidak didukung
- `temperature` - dihapus jika metadata model tidak mendukungnya
- `top_p` - dihapus jika metadata model tidak mendukungnya
- `maxTokens` - dibatasi ke max output limit yang dilaporkan model
- `thinking` - dihapus jika model target tidak mendukung thinking

Contoh:
- Model Claude tidak mendukung `reasoningEffort` - otomatis dihapus
- GPT-4.1 tidak mendukung reasoning - `reasoningEffort` dihapus
- Model seri o mendukung `none` sampai `high` - `xhigh` diturunkan ke `high`
- GPT-5 mendukung `none`, `minimal`, `low`, `medium`, `high`, `xhigh` - semuanya lolos apa adanya

Data kemampuan diambil dari metadata runtime provider terlebih dahulu. OmO juga membawa data kemampuan berbasis models.dev yang dibundel, mendukung cache models.dev lokal yang bisa di-refresh, dan fallback ke deteksi keluarga berbasis heuristik ditambah aturan alias saat metadata yang tepat tidak tersedia. `bunx oh-my-opencode doctor` menampilkan diagnostik kemampuan dan memberi peringatan saat model yang dikonfigurasi bergantung pada compatibility fallback.

#### Chain Provider Agent

| Agent                 | Model Default       | Prioritas Provider |
| --------------------- | ------------------- | ------------------ |
| **Sisyphus**          | `claude-opus-4-6`   | `claude-opus-4-6 (max)` → `kimi-k2.5` via OpenCode Go / provider Kimi → `gpt-5.4 (medium)` → `glm-5` → `big-pickle` |
| **Hephaestus**        | `gpt-5.4`           | `gpt-5.4 (medium)` |
| **oracle**            | `gpt-5.4`           | `gpt-5.4 (high)` → `gemini-3.1-pro (high)` → `claude-opus-4-6 (max)` → `glm-5` |
| **librarian**         | `minimax-m2.7`      | `opencode-go/minimax-m2.7` → `opencode/minimax-m2.5` → `claude-haiku-4-5` → `gpt-5-nano` |
| **explore**           | `grok-code-fast-1`  | `grok-code-fast-1` → `opencode-go/minimax-m2.7` → `opencode/minimax-m2.5` → `claude-haiku-4-5` → `gpt-5-nano` |
| **multimodal-looker** | `gpt-5.4`           | `gpt-5.4 (medium)` → `kimi-k2.5` → `glm-4.6v` → `gpt-5-nano` |
| **Prometheus**        | `claude-opus-4-6`   | `claude-opus-4-6 (max)` → `gpt-5.4 (high)` → `glm-5` → `gemini-3.1-pro` |
| **Metis**             | `claude-opus-4-6`   | `claude-opus-4-6 (max)` → `gpt-5.4 (high)` → `glm-5` → `k2p5` |
| **Momus**             | `gpt-5.4`           | `gpt-5.4 (xhigh)` → `claude-opus-4-6 (max)` → `gemini-3.1-pro (high)` → `glm-5` |
| **Atlas**             | `claude-sonnet-4-6` | `claude-sonnet-4-6` → `kimi-k2.5` → `gpt-5.4 (medium)` → `minimax-m2.7` |

#### Chain Provider Category

| Category               | Model Default       | Prioritas Provider |
| ---------------------- | ------------------- | ------------------ |
| **visual-engineering** | `gemini-3.1-pro`    | `gemini-3.1-pro` → `glm-5` → `claude-opus-4-6` |
| **ultrabrain**         | `gpt-5.4`           | `gpt-5.4` → `gemini-3.1-pro` → `claude-opus-4-6` |
| **deep**               | `gpt-5.3-codex`     | `gpt-5.3-codex` → `claude-opus-4-6` → `gemini-3.1-pro` |
| **artistry**           | `gemini-3.1-pro`    | `gemini-3.1-pro` → `claude-opus-4-6` → `gpt-5.4` |
| **quick**              | `gpt-5.4-mini`      | `gpt-5.4-mini` → `claude-haiku-4-5` → `gemini-3-flash` → `minimax-m2.7` → `gpt-5-nano` |
| **unspecified-low**    | `claude-sonnet-4-6` | `claude-sonnet-4-6` → `gpt-5.3-codex` → `gemini-3-flash` → `minimax-m2.7` |
| **unspecified-high**   | `claude-opus-4-6`   | `claude-opus-4-6` → `gpt-5.4 (high)` → `glm-5` → `k2p5` → `kimi-k2.5` |
| **writing**            | `gemini-3-flash`    | `gemini-3-flash` → `claude-sonnet-4-6` → `minimax-m2.7` |

Jalankan `bunx oh-my-opencode doctor --verbose` untuk melihat resolusi model efektif untuk config kamu.

---

## Task System

### Background Tasks

Kontrol eksekusi agent paralel dan batas concurrency.

```json
{
  "background_task": {
    "defaultConcurrency": 5,
    "staleTimeoutMs": 180000,
    "providerConcurrency": { "anthropic": 3, "openai": 5, "google": 10 },
    "modelConcurrency": { "anthropic/claude-opus-4-6": 2 }
  }
}
```

| Opsi                  | Default  | Deskripsi |
| --------------------- | -------- | --------- |
| `defaultConcurrency`  | -        | Jumlah tugas paralel maksimum (semua provider) |
| `staleTimeoutMs`      | `180000` | Menginterupsi tugas tanpa aktivitas (min: 60000) |
| `providerConcurrency` | -        | Batas per-provider (key = nama provider) |
| `modelConcurrency`    | -        | Batas per-model (key = `provider/model`). Menimpa batas provider. |

Prioritas: `modelConcurrency` > `providerConcurrency` > `defaultConcurrency`

### Sisyphus Agent

Konfigurasikan sistem orkestrasi utama.

```json
{
  "sisyphus_agent": {
    "disabled": false,
    "default_builder_enabled": false,
    "planner_enabled": true,
    "replace_plan": true
  }
}
```

| Opsi                      | Default | Deskripsi |
| ------------------------- | ------- | --------- |
| `disabled`                | `false` | Menonaktifkan seluruh orkestrasi Sisyphus, mengembalikan build/plan asli |
| `default_builder_enabled` | `false` | Mengaktifkan agent OpenCode-Builder (nonaktif secara default) |
| `planner_enabled`         | `true`  | Mengaktifkan agent Prometheus (Planner) |
| `replace_plan`            | `true`  | Menurunkan agent perencana bawaan menjadi mode subagent |

Agent Sisyphus juga bisa dikustomisasi di bawah `agents` dengan nama: `Sisyphus`, `OpenCode-Builder`, `Prometheus (Planner)`, `Metis (Plan Consultant)`.

### Sisyphus Tasks

Aktifkan sistem Sisyphus Tasks untuk pelacakan tugas lintas sesi.

```json
{
  "sisyphus": {
    "tasks": {
      "enabled": false,
      "storage_path": ".sisyphus/tasks",
      "claude_code_compat": false
    }
  }
}
```

| Opsi                 | Default           | Deskripsi |
| -------------------- | ----------------- | --------- |
| `enabled`            | `false`           | Mengaktifkan sistem Sisyphus Tasks |
| `storage_path`       | `.sisyphus/tasks` | Path penyimpanan (relatif ke root project) |
| `claude_code_compat` | `false`           | Mengaktifkan mode kompatibilitas path Claude Code |

---

## Fitur

### Skills

Skills membawa keahlian spesifik domain dan MCP yang tertanam.

Skill bawaan: `playwright`, `playwright-cli`, `agent-browser`, `dev-browser`, `git-master`, `frontend-ui-ux`

Nonaktifkan skill bawaan: `{ "disabled_skills": ["playwright"] }`

#### Konfigurasi Skills

```json
{
  "skills": {
    "sources": [
      { "path": "./my-skills", "recursive": true },
      "https://example.com/skill.yaml"
    ],
    "enable": ["my-skill"],
    "disable": ["other-skill"],
    "my-skill": {
      "description": "What it does",
      "template": "Custom prompt template",
      "from": "source-file.ts",
      "model": "custom/model",
      "agent": "custom-agent",
      "subtask": true,
      "argument-hint": "usage hint",
      "license": "MIT",
      "compatibility": ">= 3.0.0",
      "metadata": { "author": "Your Name" },
      "allowed-tools": ["read", "bash"]
    }
  }
}
```

| Opsi `sources` | Default | Deskripsi |
| -------------- | ------- | --------- |
| `path`         | -       | Path lokal atau URL remote |
| `recursive`    | `false` | Menelusuri subdirektori |
| `glob`         | -       | Pola glob untuk memilih file |

### Hooks

Nonaktifkan hook bawaan lewat `disabled_hooks`:

```json
{ "disabled_hooks": ["comment-checker"] }
```

Hook yang tersedia: `todo-continuation-enforcer`, `context-window-monitor`, `session-recovery`, `session-notification`, `comment-checker`, `grep-output-truncator`, `tool-output-truncator`, `directory-agents-injector`, `directory-readme-injector`, `empty-task-response-detector`, `think-mode`, `anthropic-context-window-limit-recovery`, `rules-injector`, `background-notification`, `auto-update-checker`, `startup-toast`, `keyword-detector`, `agent-usage-reminder`, `non-interactive-env`, `interactive-bash-session`, `compaction-context-injector`, `thinking-block-validator`, `claude-code-hooks`, `ralph-loop`, `preemptive-compaction`, `auto-slash-command`, `sisyphus-junior-notepad`, `no-sisyphus-gpt`, `start-work`, `runtime-fallback`

**Catatan:**

- `directory-agents-injector` - otomatis nonaktif di OpenCode 1.1.37+ (dukungan bawaan `AGENTS.md`)
- `no-sisyphus-gpt` - **jangan dinonaktifkan**. Hook ini memblokir model GPT yang tidak kompatibel untuk Sisyphus sambil tetap mengizinkan jalur prompt GPT-5.4 yang khusus.
- `startup-toast` adalah subfitur dari `auto-update-checker`. Nonaktifkan toast saja dengan menambahkan `startup-toast` ke `disabled_hooks`.
- `session-recovery` - otomatis memulihkan error sesi yang masih bisa dipulihkan (hasil tool hilang, tool tidak tersedia, pelanggaran thinking block). Menampilkan notifikasi toast saat pemulihan. Aktifkan `experimental.auto_resume` untuk percobaan ulang otomatis setelah pemulihan.

### Commands

Nonaktifkan command bawaan lewat `disabled_commands`:

```json
{ "disabled_commands": ["init-deep", "start-work"] }
```

Command yang tersedia: `init-deep`, `ralph-loop`, `ulw-loop`, `cancel-ralph`, `refactor`, `start-work`, `stop-continuation`, `handoff`

### Browser Automation

| Provider               | Interface | Instalasi |
| ---------------------- | --------- | --------- |
| `playwright` (default) | Tool MCP  | Terpasang otomatis via npx |
| `agent-browser`        | Bash CLI  | `bun add -g agent-browser && agent-browser install` |

Ganti provider:

```json
{ "browser_automation_engine": { "provider": "agent-browser" } }
```

### Tmux Integration

Jalankan background subagent di pane tmux terpisah. Perlu berjalan di dalam tmux dengan `opencode --port <port>`.

```json
{
  "tmux": {
    "enabled": true,
    "layout": "main-vertical",
    "main_pane_size": 60,
    "main_pane_min_width": 120,
    "agent_pane_min_width": 40
  }
}
```

| Opsi                   | Default         | Deskripsi |
| ---------------------- | --------------- | --------- |
| `enabled`              | `false`         | Mengaktifkan pembuatan pane tmux |
| `layout`               | `main-vertical` | `main-vertical` / `main-horizontal` / `tiled` / `even-horizontal` / `even-vertical` |
| `main_pane_size`       | `60`            | Persentase pane utama (20–80) |
| `main_pane_min_width`  | `120`           | Jumlah kolom minimum pane utama |
| `agent_pane_min_width` | `40`            | Jumlah kolom minimum pane agent |

### Git Master

Konfigurasikan perilaku commit Git:

```json
{ "git_master": { "commit_footer": true, "include_co_authored_by": true } }
```

### Comment Checker

Kustomisasi pemeriksa kualitas komentar:

```json
{
  "comment_checker": {
    "custom_prompt": "Your message. Use {{comments}} placeholder."
  }
}
```

### Notification

Paksa aktifkan notifikasi sesi:

```json
{ "notification": { "force_enable": true } }
```

`force_enable` (`false`) - memaksa `session-notification` tetap aktif walau plugin notifikasi eksternal terdeteksi.

### MCPs

MCP bawaan (aktif secara default): `websearch` (Exa AI), `context7` (docs library), `grep_app` (pencarian kode GitHub).

```json
{ "disabled_mcps": ["websearch", "context7", "grep_app"] }
```

### LSP

Konfigurasikan integrasi Language Server Protocol:

```json
{
  "lsp": {
    "typescript-language-server": {
      "command": ["typescript-language-server", "--stdio"],
      "extensions": [".ts", ".tsx"],
      "priority": 10,
      "env": { "NODE_OPTIONS": "--max-old-space-size=4096" },
      "initialization": {
        "preferences": { "includeInlayParameterNameHints": "all" }
      }
    },
    "pylsp": { "disabled": true }
  }
}
```

| Opsi             | Type    | Deskripsi |
| ---------------- | ------- | --------- |
| `command`        | array   | Command untuk memulai server LSP |
| `extensions`     | array   | Ekstensi file (mis. `[".ts"]`) |
| `priority`       | number  | Prioritas saat banyak server cocok |
| `env`            | object  | Environment variable |
| `initialization` | object  | Opsi init yang dikirim ke server |
| `disabled`       | boolean | Menonaktifkan server ini |

---

## Lanjutan

### Fallback Runtime

Otomatis berpindah ke model cadangan saat API error.

**Konfigurasi sederhana** (aktif/nonaktif dengan default):

```json
{ "runtime_fallback": true }
{ "runtime_fallback": false }
```

**Konfigurasi lanjutan** (kontrol penuh):

```json
{
  "runtime_fallback": {
    "enabled": true,
    "retry_on_errors": [400, 429, 503, 529],
    "max_fallback_attempts": 3,
    "cooldown_seconds": 60,
    "timeout_seconds": 30,
    "notify_on_fallback": true
  }
}
```

| Opsi                    | Default             | Deskripsi |
| ----------------------- | ------------------- | --------- |
| `enabled`               | `false`             | Mengaktifkan fallback runtime |
| `retry_on_errors`       | `[400,429,503,529]` | Kode HTTP yang memicu fallback. Juga menangani error kunci provider yang diklasifikasikan. |
| `max_fallback_attempts` | `3`                 | Jumlah maksimum percobaan fallback per sesi (1–20) |
| `cooldown_seconds`      | `60`                | Jumlah detik sebelum mencoba ulang model yang gagal |
| `timeout_seconds`       | `30`                | Jumlah detik sebelum memaksa fallback berikutnya. **Set `0` untuk mematikan eskalasi berbasis timeout dan deteksi pesan retry provider.** |
| `notify_on_fallback`    | `true`              | Toast notification saat model berpindah |

Tentukan `fallback_models` per-agent atau per-category:

```json
{
  "agents": {
    "sisyphus": {
      "model": "anthropic/claude-opus-4-6",
      "fallback_models": [
        "openai/gpt-5.4",
        {
          "model": "google/gemini-3.1-pro",
          "variant": "high"
        }
      ]
    }
  }
}
```

`fallback_models` juga mendukung entry object-style supaya kamu bisa menempelkan setelan ke model fallback tertentu:

```json
{
  "agents": {
    "sisyphus": {
      "model": "anthropic/claude-opus-4-6",
      "fallback_models": [
        "openai/gpt-5.4",
        {
          "model": "anthropic/claude-sonnet-4-6",
          "variant": "high",
          "thinking": { "type": "enabled", "budgetTokens": 12000 }
        },
        {
          "model": "openai/gpt-5.3-codex",
          "reasoningEffort": "high",
          "temperature": 0.2,
          "top_p": 0.95,
          "maxTokens": 8192
        }
      ]
    }
  }
}
```

Array campuran diperbolehkan, jadi string dan object bisa muncul bersama dalam satu fallback chain.

#### `fallback_models` gaya object

Entry object memakai bentuk berikut:

| Field | Type | Deskripsi |
| ----- | ---- | --------- |
| `model` | string | ID model cadangan. Prefix provider opsional jika OmO bisa mewarisi provider saat ini/default. |
| `variant` | string | Override variant eksplisit untuk entry fallback ini. |
| `reasoningEffort` | string | Override OpenAI reasoning effort untuk entry fallback ini. |
| `temperature` | number | Temperature yang dipakai jika model fallback ini aktif. |
| `top_p` | number | Top-p yang dipakai jika model fallback ini aktif. |
| `maxTokens` | number | Token respons maksimum yang dipakai jika model fallback ini aktif. |
| `thinking` | object | Konfigurasi Anthropic thinking yang dipakai jika model fallback ini aktif. |

Setelan per-model hanya berlaku untuk fallback. Setelan ini hanya dipromosikan saat model fallback tertentu benar-benar dipilih, sehingga tidak menimpa setelan model utama saat model utama berhasil di-resolve.

`thinking` memakai bentuk yang sama seperti opsi agent/category biasa:

| Field | Type | Deskripsi |
| ----- | ---- | --------- |
| `type` | string | `enabled` atau `disabled` |
| `budgetTokens` | number | Budget thinking Anthropic opsional |

Entry object juga bisa menghilangkan prefix provider saat OmO bisa menyimpulkan dari provider saat ini/default. Jika kamu memberi syntax variant inline di `model` dan field `variant` eksplisit sekaligus, field `variant` eksplisit yang menang.

#### Contoh lengkap

**1. Chain string sederhana**

Gunakan string saat kamu hanya butuh urutan fallback:

```json
{
  "agents": {
    "atlas": {
      "model": "anthropic/claude-sonnet-4-6",
      "fallback_models": [
        "anthropic/claude-haiku-4-5",
        "openai/gpt-5.4",
        "google/gemini-3.1-pro"
      ]
    }
  }
}
```

**2. Shorthand provider yang sama**

Jika model utama sudah menetapkan provider, entry fallback boleh menghilangkan prefix:

```json
{
  "agents": {
    "atlas": {
      "model": "openai/gpt-5.4",
      "fallback_models": [
        "gpt-5.4-mini",
        {
          "model": "gpt-5.3-codex",
          "reasoningEffort": "medium",
          "maxTokens": 4096
        }
      ]
    }
  }
}
```

Dalam contoh ini, OmO memperlakukan `gpt-5.4-mini` dan `gpt-5.3-codex` sebagai entry fallback OpenAI karena provider saat ini/default sudah `openai`.

**3. Chain campuran lintas provider**

Campurkan entry string dan object saat hanya sebagian model fallback yang butuh setelan khusus:

```json
{
  "agents": {
    "sisyphus": {
      "model": "anthropic/claude-opus-4-6",
      "fallback_models": [
        "openai/gpt-5.4",
        {
          "model": "anthropic/claude-sonnet-4-6",
          "variant": "high",
          "thinking": { "type": "enabled", "budgetTokens": 12000 }
        },
        {
          "model": "google/gemini-3.1-pro",
          "variant": "high"
        }
      ]
    }
  }
}
```

**4. Chain fallback level category**

`fallback_models` bekerja dengan cara yang sama di bawah `categories`:

```json
{
  "categories": {
    "deep": {
      "model": "openai/gpt-5.3-codex",
      "fallback_models": [
        {
          "model": "openai/gpt-5.4",
          "reasoningEffort": "xhigh",
          "maxTokens": 12000
        },
        {
          "model": "anthropic/claude-opus-4-6",
          "variant": "max",
          "temperature": 0.2
        },
        "google/gemini-3.1-pro(high)"
      ]
    }
  }
}
```

**5. Entry object lengkap dengan semua field yang didukung**

Ini menunjukkan semua parameter object-style yang didukung di satu tempat:

```json
{
  "agents": {
    "oracle": {
      "model": "openai/gpt-5.4",
      "fallback_models": [
        {
          "model": "openai/gpt-5.3-codex(low)",
          "variant": "xhigh",
          "reasoningEffort": "high",
          "temperature": 0.3,
          "top_p": 0.9,
          "maxTokens": 8192,
          "thinking": {
            "type": "disabled"
          }
        }
      ]
    }
  }
}
```

Dalam contoh ini, `"variant": "xhigh"` yang eksplisit menimpa suffix inline `(low)` di `"model"`.

Contoh terakhir ini adalah **referensi bentuk lengkap**. Dalam config nyata, utamakan setelan yang sesuai provider:

- gunakan `reasoningEffort` untuk model reasoning OpenAI
- gunakan `thinking` untuk model Anthropic yang mendukung thinking
- gunakan `variant`, `temperature`, `top_p`, dan `maxTokens` hanya jika model fallback tersebut mendukungnya

### Model Capabilities

OmO bisa memperbarui snapshot kemampuan models.dev lokal saat startup. Cache ini dikendalikan oleh `model_capabilities`.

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

| Opsi | Perilaku default | Deskripsi |
| ---- | ---------------- | --------- |
| `enabled` | aktif kecuali disetel eksplisit ke `false` | Sakelar utama untuk perilaku pembaruan kemampuan model |
| `auto_refresh_on_start` | pembaruan saat startup kecuali disetel eksplisit ke `false` | Memperbarui cache models.dev lokal saat pemeriksaan startup |
| `refresh_timeout_ms` | `5000` | Batas waktu untuk percobaan pembaruan saat startup |
| `source_url` | `https://models.dev/api.json` | Mengganti URL sumber models.dev |

Catatan:

- Pembaruan saat startup berjalan lewat hook auto-update checker.
- Pembaruan manual tersedia lewat `bunx oh-my-opencode refresh-model-capabilities`.
- Metadata runtime provider tetap diprioritaskan saat OmO menyelesaikan kemampuan untuk compatibility checks.

### Hashline Edit

Mengganti tool `Edit` bawaan dengan versi hash-anchor yang memakai referensi `LINE#ID` untuk mencegah stale-line edit. Nonaktif secara default.

```json
{ "hashline_edit": true }
```

Saat aktif, dua hook pendamping ikut aktif: `hashline-read-enhancer` (memberi anotasi pada output Read) dan `hashline-edit-diff-enhancer` (menampilkan diff). Aktifkan secara opt-in dengan `hashline_edit: true`. Jika perlu, hook pendamping bisa dimatikan satu per satu lewat `disabled_hooks`.

### Experimental

```json
{
  "experimental": {
    "truncate_all_tool_outputs": false,
    "aggressive_truncation": false,
    "auto_resume": false,
    "disable_omo_env": false,
    "task_system": false,
    "dynamic_context_pruning": {
      "enabled": false,
      "notification": "detailed",
      "turn_protection": { "enabled": true, "turns": 3 },
      "protected_tools": [
        "task",
        "todowrite",
        "todoread",
        "lsp_rename",
        "session_read",
        "session_write",
        "session_search"
      ],
      "strategies": {
        "deduplication": { "enabled": true },
        "supersede_writes": { "enabled": true, "aggressive": false },
        "purge_errors": { "enabled": true, "turns": 5 }
      }
    }
  }
}
```

| Opsi                                     | Default    | Deskripsi |
| ---------------------------------------- | ---------- | --------- |
| `truncate_all_tool_outputs`              | `false`    | Memotong semua output tool (bukan hanya yang di-whitelist) |
| `aggressive_truncation`                  | `false`    | Memotong secara agresif saat batas token terlampaui |
| `auto_resume`                            | `false`    | Melanjutkan otomatis setelah pemulihan thinking block |
| `disable_omo_env`                        | `false`    | Menonaktifkan block `<omo-env>` yang disuntikkan otomatis (tanggal/waktu/locale). Meningkatkan cache hit rate. |
| `task_system`                            | `false`    | Mengaktifkan sistem task Sisyphus |
| `dynamic_context_pruning.enabled`        | `false`    | Memangkas output tool lama secara otomatis untuk mengelola context window |
| `dynamic_context_pruning.notification`   | `detailed` | Notifikasi pruning: `off` / `minimal` / `detailed` |
| `turn_protection.turns`                  | `3`        | Turn terbaru yang dilindungi dari pruning (1–10) |
| `strategies.deduplication`               | `true`     | Menghapus pemanggilan tool duplikat |
| `strategies.supersede_writes`            | `true`     | Memangkas input write jika file kemudian dibaca |
| `strategies.supersede_writes.aggressive` | `false`    | Memangkas write apa pun jika ADA subsequent read |
| `strategies.purge_errors.turns`          | `5`        | Jumlah turn sebelum input tool yang error dipangkas |

---

## Referensi

### Environment Variables

| Variable              | Deskripsi |
| --------------------- | --------- |
| `OPENCODE_CONFIG_DIR` | Override direktori config OpenCode (berguna untuk isolasi profile) |

### Provider-Specific

#### Google Auth

Install [`opencode-antigravity-auth`](https://github.com/NoeFabris/opencode-antigravity-auth) untuk Google Gemini. Menyediakan multi-account load balancing, dual quota, dan thinking berbasis variant.

#### Ollama

**Wajib** menonaktifkan streaming untuk menghindari error JSON parse:

```json
{
  "agents": {
    "explore": { "model": "ollama/qwen3-coder", "stream": false }
  }
}
```

Model umum: `ollama/qwen3-coder`, `ollama/ministral-3:14b`, `ollama/lfm2.5-thinking`

Lihat [Ollama Troubleshooting](../troubleshooting/ollama-id.md) untuk masalah `JSON Parse error: Unexpected EOF`.
