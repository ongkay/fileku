# Rencana Implementasi Resolver Kompatibilitas Pengaturan Model

> **Untuk agent worker:** WAJIB: Gunakan superpowers:subagent-driven-development (jika subagent tersedia) atau superpowers:executing-plans untuk mengimplementasikan rencana ini. Langkah-langkah memakai sintaks checkbox (`- [ ]`) untuk pelacakan.

**Tujuan:** Memusatkan penanganan kompatibilitas untuk `variant` dan `reasoningEffort` agar model yang sudah dipilih menerima pengaturan valid terbaik untuk model tersebut.

**Arsitektur:** Perkenalkan resolver bersama yang murni di `src/shared/` yang menghitung pengaturan kompatibel dan mencatat penurunan/penghapusan. Integrasikan dulu di `chat.params`, lalu pertahankan logika effort khusus Claude sebagai lapisan tipis, bukan lagi pemilik kebijakan kasus-khusus.

**Tech Stack:** TypeScript, Bun test, utilitas/normalisasi model bersama yang sudah ada, jalur `chat.params` pada plugin OpenCode.

---

### Task 1: Buat resolver kompatibilitas yang murni

**Files:**
- Create: `src/shared/model-settings-compatibility.ts`
- Create: `src/shared/model-settings-compatibility.test.ts`
- Modify: `src/shared/index.ts`

- [ ] **Step 1: Tulis failing test untuk perilaku exact keep**
- [ ] **Step 2: Tulis failing test untuk perilaku downgrade (`max` -> `high`, `xhigh` -> `high` bila diperlukan)**
- [ ] **Step 3: Tulis failing test untuk penghapusan nilai yang tidak didukung**
- [ ] **Step 4: Tulis failing test untuk perbedaan keluarga model (Opus vs Sonnet/Haiku, variant keluarga GPT)**
- [ ] **Step 5: Implementasikan resolver murni dengan ladder kemampuan yang eksplisit**
- [ ] **Step 6: Ekspor resolver dari `src/shared/index.ts`**
- [ ] **Step 7: Jalankan `bun test src/shared/model-settings-compatibility.test.ts`**
- [ ] **Step 8: Commit**

### Task 2: Integrasikan resolver ke `chat.params`

**Files:**
- Modify: `src/plugin/chat-params.ts`
- Modify: `src/plugin/chat-params.test.ts`

- [ ] **Step 1: Tulis failing test yang menunjukkan `chat.params` menerapkan output resolver ke pengaturan runtime**
- [ ] **Step 2: Pastikan test mencakup keputusan untuk `variant` dan `reasoningEffort`**
- [ ] **Step 3: Perbarui `chat-params.ts` agar memanggil resolver bersama sebelum penyesuaian khusus hook**
- [ ] **Step 4: Pertahankan perilaku merge prompt-param-store yang sudah ada**
- [ ] **Step 5: Jalankan `bun test src/plugin/chat-params.test.ts`**
- [ ] **Step 6: Commit**

### Task 3: Ubah cakupan `anthropic-effort` di sekitar resolver

**Files:**
- Modify: `src/hooks/anthropic-effort/hook.ts`
- Modify: `src/hooks/anthropic-effort/index.test.ts`

- [ ] **Step 1: Tulis failing test yang mengunci perilaku khusus Anthropic yang memang masih diinginkan setelah sentralisasi**
- [ ] **Step 2: Sederhanakan `anthropic-effort` menjadi injeksi effort khusus Claude/Anthropic jika masih diperlukan**
- [ ] **Step 3: Hapus kebijakan kompatibilitas yang duplikat dari hook jika sekarang sudah dimiliki resolver bersama**
- [ ] **Step 4: Jalankan `bun test src/hooks/anthropic-effort/index.test.ts`**
- [ ] **Step 5: Commit**

### Task 4: Tambahkan cakupan integrasi/regresi di jalur request nyata

**Files:**
- Modify: `src/plugin/chat-params.test.ts`
- Modify: `src/hooks/anthropic-effort/index.test.ts`
- Tambahkan test hanya bila diperlukan di suite terdekat

- [ ] **Step 1: Tambahkan regression test untuk Claude non-Opus dengan `variant=max` yang di-resolve ke pengaturan kompatibel tanpa logika ad hoc khusus jalur**
- [ ] **Step 2: Tambahkan regression test untuk kompatibilitas `reasoningEffort` gaya GPT**
- [ ] **Step 3: Tambahkan regression test yang menunjukkan nilai yang didukung tetap tidak berubah**
- [ ] **Step 4: Jalankan set test yang terfokus**
- [ ] **Step 5: Commit**

### Task 5: Verifikasi standar kualitas penuh

**Files:**
- Tidak ada perubahan kode yang direncanakan

- [ ] **Step 1: Jalankan `bun run typecheck`**
- [ ] **Step 2: Jalankan suite terfokus untuk file yang disentuh**
- [ ] **Step 3: Jika bersih, jalankan `bun test`**
- [ ] **Step 4: Tinjau diff untuk memastikan tidak ada scope creep yang tidak disengaja**
- [ ] **Step 5: Commit pembersihan akhir jika ada**

### Task 6: Siapkan metadata PR

**Files:**
- Tidak perlu perubahan file repo kecuali dokumentasi diperbarui lebih lanjut

- [ ] **Step 1: Tulis ringkasan untuk manusia yang menjelaskan bahwa ini adalah kompatibilitas pengaturan, bukan model fallback**
- [ ] **Step 2: Dokumentasikan cakupan: Phase 1 hanya mencakup `variant` dan `reasoningEffort`**
- [ ] **Step 3: Dokumentasikan tujuan yang secara eksplisit tidak dikejar: tidak ada pergantian model, tidak ada upscaling otomatis pada Phase 1**
- [ ] **Step 4: Minta peninjauan**
