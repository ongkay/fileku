# Referensi CLI

Referensi lengkap untuk CLI `oh-my-opencode` yang dipublikasikan. Selama masa rename, pendaftaran plugin OpenCode sekarang lebih memprioritaskan `oh-my-openagent` di dalam `opencode.json`.

## Penggunaan Dasar

```bash
# Tampilkan bantuan
bunx oh-my-opencode

# Atau dengan npx
npx oh-my-opencode
```

## Perintah

| Command                       | Deskripsi                                             |
| ----------------------------- | ----------------------------------------------------- |
| `install`                     | Wizard penyiapan interaktif                           |
| `doctor`                      | Diagnostik environment dan pemeriksaan kesehatan      |
| `run`                         | Runner sesi OpenCode dengan penegakan penyelesaian tugas |
| `get-local-version`           | Tampilkan info versi lokal dan cek update             |
| `refresh-model-capabilities`  | Pembaruan kemampuan model berbasis models.dev yang di-cache |
| `version`                     | Tampilkan info versi                                  |
| `mcp oauth`                   | Manajemen autentikasi OAuth untuk MCP                 |

---

## `install`

Tool instalasi interaktif untuk penyiapan awal Oh My OpenCode. Menyediakan TUI berbasis `@clack/prompts`.

### Penggunaan

```bash
bunx oh-my-opencode install
```

### Proses Instalasi

1. **Pemilihan Subscription**: Pilih provider dan subscription yang benar-benar kamu punya
2. **Pendaftaran Plugin**: Mendaftarkan `oh-my-openagent` di pengaturan OpenCode, atau memperbarui entry lama `oh-my-opencode` selama masa kompatibilitas
3. **Pembuatan File Konfigurasi**: Menulis config OmO yang dihasilkan ke `oh-my-opencode.json` di direktori config OpenCode yang aktif
4. **Petunjuk Autentikasi**: Menampilkan langkah `opencode auth login` untuk provider yang kamu pilih, kecuali `--skip-auth` diset

### Opsi

| Opsi | Deskripsi |
| ------ | ----------- |
| `--no-tui` | Jalankan mode non-interaktif tanpa TUI |
| `--claude <no\|yes\|max20>` | Mode subscription Claude |
| `--openai <no\|yes>` | Subscription OpenAI / ChatGPT |
| `--gemini <no\|yes>` | Integrasi Gemini |
| `--copilot <no\|yes>` | Subscription GitHub Copilot |
| `--opencode-zen <no\|yes>` | Akses OpenCode Zen |
| `--zai-coding-plan <no\|yes>` | Subscription Z.ai Coding Plan |
| `--kimi-for-coding <no\|yes>` | Subscription Kimi for Coding |
| `--opencode-go <no\|yes>` | Subscription OpenCode Go |
| `--skip-auth` | Lewati petunjuk penyiapan autentikasi |

---

## `doctor`

Mendiagnosis environment untuk memastikan Oh My OpenCode bekerja dengan benar. Pemeriksaan saat ini dikelompokkan ke system, config, tools, dan models.

Command doctor mendeteksi masalah umum, termasuk:
- Referensi entry plugin lama di `opencode.json` (memberi peringatan saat `oh-my-opencode` masih dipakai daripada `oh-my-openagent`)
- Validitas file konfigurasi dan error parsing JSONC
- Verifikasi resolusi model dan fallback chain
- MCP server yang hilang atau salah konfigurasi
### Penggunaan

```bash
bunx oh-my-opencode doctor
```

### Kategori Diagnostik

| Kategori          | Item pemeriksaan                                                                         |
| ----------------- | ---------------------------------------------------------------------------------------- |
| **System**        | Binary OpenCode, versi (>= 1.0.150), pendaftaran plugin, peringatan nama package lama |
| **Config**        | Validitas file konfigurasi, parsing JSONC, validasi schema Zod                          |
| **Tools**         | AST-Grep, LSP servers, GitHub CLI, MCP servers                                          |
| **Models**        | Cache kemampuan model, resolusi model, penggantian agent/category, ketersediaan         |

### Opsi

| Opsi       | Deskripsi                               |
| ---------- | --------------------------------------- |
| `--status` | Tampilkan ringkasan sistem      |
| `--verbose`| Tampilkan info diagnostik detail        |
| `--json`   | Keluarkan hasil dalam format JSON       |

### Contoh Output

```text
oh-my-opencode doctor

┌──────────────────────────────────────────────────┐
│  Oh-My-OpenAgent Doctor                           │
└──────────────────────────────────────────────────┘

System
  ✓ OpenCode version: 1.0.155 (>= 1.0.150)
  ✓ Plugin registered in opencode.json

Config
  ✓ oh-my-opencode.jsonc is valid
  ✓ Model resolution: all agents have valid fallback chains
  ⚠ categories.visual-engineering: using default model

Tools
  ✓ AST-Grep available
  ✓ LSP servers configured

Models
  ✓ 11 agents, 8 categories, 0 overrides
  ⚠ Some configured models rely on compatibility fallback

Summary: 10 passed, 1 warning, 0 failed
```
---

## `run`

Menjalankan opencode dengan penegakan penyelesaian todo/background task. Berbeda dari `opencode run`, command ini menunggu sampai semua todo selesai atau dibatalkan, dan semua sesi turunan (background task) tidak lagi aktif.

### Penggunaan

```bash
bunx oh-my-opencode run <message>
```

### Opsi

| Opsi                | Deskripsi                                                         |
| ------------------- | ----------------------------------------------------------------- |
| `-a, --agent <name>`| Agent yang dipakai (default: dari CLI/env/config, fallback: Sisyphus) |
| `-m, --model <provider/model>` | Override model (mis. anthropic/claude-sonnet-4)           |
| `-d, --directory <path>` | Working directory                                              |
| `-p, --port <port>` | Port server (attach jika port sudah dipakai)                       |
| `--attach <url>`    | Attach ke URL server opencode yang sudah ada                        |
| `--on-complete <command>` | Shell command yang dijalankan setelah selesai               |
| `--json`            | Keluarkan hasil JSON terstruktur ke stdout                          |
| `--no-timestamp`    | Nonaktifkan prefix timestamp pada output run                         |
| `--verbose`         | Tampilkan full event stream (default: messages/tools saja)         |
| `--session-id <id>` | Resume sesi yang sudah ada alih-alih membuat baru                   |

---

## `get-local-version`

Menampilkan versi yang saat ini terpasang dan memeriksa update.

### Penggunaan

```bash
bunx oh-my-opencode get-local-version
```

### Opsi

| Opsi              | Deskripsi                                    |
| ----------------- | -------------------------------------------- |
| `-d, --directory` | Working directory untuk mengecek config      |
| `--json`          | Output JSON untuk skrip                      |

### Output

Menampilkan:
- Versi yang sedang terpasang
- Versi terbaru yang tersedia di npm
- Apakah kamu sudah up to date
- Mode khusus (local dev, pinned version)

---

## `version`

Menampilkan informasi versi.

### Penggunaan

```bash
bunx oh-my-opencode version
```

`--on-complete` berjalan lewat shell yang sedang kamu pakai bila memungkinkan: `sh` untuk Unix shells, `pwsh` untuk PowerShell di non-Windows, `powershell.exe` untuk PowerShell di Windows, dan `cmd.exe` sebagai fallback Windows.

---

## `mcp oauth`

Mengelola autentikasi OAuth 2.1 untuk remote MCP server.

### Penggunaan

```bash
# Login ke server MCP yang dilindungi OAuth
bunx oh-my-opencode mcp oauth login <server-name> --server-url https://api.example.com

# Login dengan client ID dan scope yang eksplisit
bunx oh-my-opencode mcp oauth login my-api --server-url https://api.example.com --client-id my-client --scopes "read,write"

# Hapus token OAuth yang tersimpan
bunx oh-my-opencode mcp oauth logout <server-name>

# Cek status token OAuth
bunx oh-my-opencode mcp oauth status [server-name]
```

### Opsi

| Opsi               | Deskripsi                                                               |
| ------------------ | ----------------------------------------------------------------------- |
| `--server-url <url>` | URL server MCP (wajib untuk login)                                     |
| `--client-id <id>`   | OAuth client ID (opsional jika server mendukung Dynamic Client Registration) |
| `--scopes <scopes>`  | Scope OAuth dipisahkan koma                                             |

### Penyimpanan Token

Token disimpan di `~/.config/opencode/mcp-oauth.json` dengan permission `0600` (hanya owner yang bisa read/write). Format key: `{serverHost}/{resource}`.

---

## File Konfigurasi

Runtime memuat config user sebagai config dasar, lalu menggabungkan config project di atasnya:

1. **Level Project**: `.opencode/oh-my-openagent.jsonc`, `.opencode/oh-my-openagent.json`, `.opencode/oh-my-opencode.jsonc`, atau `.opencode/oh-my-opencode.json`
2. **Level User**: `~/.config/opencode/oh-my-openagent.jsonc`, `~/.config/opencode/oh-my-openagent.json`, `~/.config/opencode/oh-my-opencode.jsonc`, atau `~/.config/opencode/oh-my-opencode.json`

**Catatan Penamaan**: Package dan binary yang dipublikasikan masih `oh-my-opencode`. Di dalam `opencode.json`, compatibility layer sekarang lebih memprioritaskan entry plugin `oh-my-openagent`. Pemuatan config plugin mengenali basename `oh-my-openagent.*` dan legacy `oh-my-opencode.*`. Jika kedua basename ada di direktori yang sama, file legacy `oh-my-opencode.*` saat ini yang dipakai.

### Kompatibilitas Nama File

Ekstensi `.jsonc` dan `.json` keduanya didukung. JSONC (JSON dengan komentar) lebih disarankan karena mengizinkan:
- Komentar (baik gaya `//` maupun `/* */`)
- Trailing comma di array dan object

Jika `.jsonc` dan `.json` sama-sama ada di direktori yang sama, file `.jsonc` yang dipakai.

### Dukungan JSONC

File konfigurasi mendukung format **JSONC (JSON with Comments)**. Kamu bisa memakai komentar dan trailing comma.

```jsonc
{
  // Konfigurasi agent
  "sisyphus_agent": {
    "disabled": false,
    "planner_enabled": true,
  },

  /* Kustomisasi kategori */
  "categories": {
    "visual-engineering": {
      "model": "google/gemini-3.1-pro",
    },
  }
}
```

---

## Troubleshooting

### Error "OpenCode version too old"

```bash
# Perbarui OpenCode
npm install -g opencode@latest
# atau
bun install -g opencode@latest
```

### Error "Plugin not registered"

```bash
# Pasang ulang plugin
bunx oh-my-opencode install
```

### Gagal Check Doctor

```bash
# Diagnostik detail
bunx oh-my-opencode doctor --verbose

# Ringkasan sistem
bunx oh-my-opencode doctor --status

# Output JSON untuk skrip
bunx oh-my-opencode doctor --json
```

### Peringatan "Using legacy package name"

Doctor akan memberi peringatan jika menemukan entry plugin lama `oh-my-opencode` di `opencode.json`. Perbarui array plugin ke entry kanonis `oh-my-openagent`:

```bash
# Ganti entry plugin lama di config user
jq '.plugin = (.plugin // [] | map(if . == "oh-my-opencode" then "oh-my-openagent" else . end))' \
  ~/.config/opencode/opencode.json > /tmp/opencode.json && mv /tmp/opencode.json ~/.config/opencode/opencode.json
```
---

## `refresh-model-capabilities`

Memperbarui snapshot kemampuan model yang di-cache dari models.dev. Ini memperbarui cache lokal yang dipakai untuk resolusi kemampuan dan diagnostik kompatibilitas.

### Penggunaan

```bash
bunx oh-my-opencode refresh-model-capabilities
```

### Opsi

| Opsi            | Deskripsi                                         |
| ---------------- | ------------------------------------------------- |
| `-d, --directory` | Working directory untuk membaca config oh-my-opencode |
| `--source-url <url>` | Mengganti URL sumber models.dev              |
| `--json`          | Output ringkasan pembaruan dalam JSON        |

### Konfigurasi

Atur perilaku pembaruan otomatis di config plugin kamu:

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

---

## Mode Non-Interaktif

Gunakan output JSON untuk CI atau diagnostik terotomatisasi.

```bash
# Jalankan doctor di environment CI
bunx oh-my-opencode doctor --json

# Simpan hasil ke file
bunx oh-my-opencode doctor --json > doctor-report.json
```

---

## Informasi Developer

### Struktur CLI

```text
src/cli/
├── cli-program.ts        # Entry utama berbasis Commander.js
├── install.ts            # Installer TUI berbasis @clack/prompts
├── config-manager/       # Parsing JSONC, manajemen config multi-sumber
│   └── *.ts
├── doctor/               # Sistem health check
│   ├── index.ts          # Entry command doctor
│   └── checks/           # 17+ modul check individual
├── run/                  # Session runner
│   └── *.ts
└── mcp-oauth/            # Command manajemen OAuth
    └── *.ts
```

### Menambah Doctor Check Baru

Buat `src/cli/doctor/checks/my-check.ts`:

```typescript
import type { DoctorCheck } from "../types";

export const myCheck: DoctorCheck = {
  name: "my-check",
  category: "environment",
  check: async () => {
    // Logika pemeriksaan
    const isOk = await someValidation();

    return {
      status: isOk ? "pass" : "fail",
      message: isOk ? "Everything looks good" : "Something is wrong",
    };
  },
};
```

Daftarkan di `src/cli/doctor/checks/index.ts`:

```typescript
export { myCheck } from "./my-check";
```
