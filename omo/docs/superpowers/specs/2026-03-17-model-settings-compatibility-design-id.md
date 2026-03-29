# Desain Resolver Kompatibilitas Pengaturan Model

## Tujuan

Memperkenalkan resolver pusat yang menerima model yang sudah dipilih dan sekumpulan pengaturan model yang diinginkan, lalu mengembalikan konfigurasi kompatibel terbaik untuk model tersebut.

Ini secara eksplisit dipisahkan dari model fallback.

## Masalah

Saat ini, logika kompatibilitas untuk `variant` dan `reasoningEffort` tersebar di banyak tempat:
- `hooks/anthropic-effort`
- `plugin/chat-params`
- lapisan config agent/category/fallback
- alur prompt delegate/background

Hal itu menimbulkan perilaku yang tidak konsisten:
- beberapa jalur menurunkan level yang tidak didukung
- beberapa jalur meneruskannya apa adanya
- beberapa jalur diam-diam menghapusnya
- beberapa jalur memakai asumsi khusus keluarga model yang tidak bisa digeneralisasi

Akibatnya, perilaku request menjadi rapuh meskipun model yang dipilih sebenarnya valid.

## Cakupan

Phase 1 hanya mencakup:
- `variant`
- `reasoningEffort`

Di luar cakupan untuk Phase 1:
- model fallback itu sendiri
- `thinking`
- `maxTokens`
- `temperature`
- `top_p`
- pemetaan naik otomatis untuk pengaturan

## Perilaku yang Diinginkan

Diberikan model yang tetap dan pengaturan yang diinginkan:
1. Jika nilai yang diinginkan didukung, pertahankan.
2. Jika tidak didukung, turunkan ke nilai kompatibel terdekat yang lebih rendah.
3. Jika tidak ada nilai kompatibel, hapus field tersebut.
4. Jangan ganti model.
5. Jangan otomatis menaikkan pengaturan pada Phase 1.

## Arsitektur

Tambahkan modul pusat:
- `src/shared/model-settings-compatibility.ts`

API intinya:

```ts
type DesiredModelSettings = {
  variant?: string
  reasoningEffort?: string
}

type ModelSettingsCompatibilityInput = {
  providerID: string
  modelID: string
  desired: DesiredModelSettings
}

type ModelSettingsCompatibilityChange = {
  field: "variant" | "reasoningEffort"
  from: string
  to?: string
  reason: string
}

type ModelSettingsCompatibilityResult = {
  variant?: string
  reasoningEffort?: string
  changes: ModelSettingsCompatibilityChange[]
}
```

## Model Kompatibilitas

Phase 1 harus **mengutamakan metadata jika platform menyediakan data kemampuan yang andal**, dan hanya fallback ke aturan berbasis keluarga model ketika metadata tersebut tidak ada.

### Kompatibilitas Variant

Sumber kebenaran yang diutamakan:
- metadata model OpenCode/provider (`variants`)

Fallback saat metadata tidak tersedia:
- ladder berbasis keluarga model

Contoh ladder fallback:
- keluarga Claude Opus: `low`, `medium`, `high`, `max`
- keluarga Claude Sonnet/Haiku: `low`, `medium`, `high`
- keluarga OpenAI GPT: fallback berbasis keluarga yang konservatif hanya jika metadata tidak ada
- keluarga yang tidak dikenal: hapus nilai yang tidak didukung secara konservatif

### Kompatibilitas Reasoning Effort

Sumber kebenaran Phase 1 saat ini:
- heuristik konservatif berbasis keluarga model/provider

Alasannya:
- metadata OpenCode SDK/provider yang saat ini tersedia memang menampilkan `variants` model, tetapi belum menyediakan daftar kemampuan per-model yang setara untuk level `reasoningEffort`

Contoh:
- model gaya GPT/OpenAI: `low`, `medium`, `high`, `xhigh` jika didukung oleh heuristik keluarga model
- keluarga Claude lewat jalur OpenCode saat ini: perlakukan `reasoningEffort` sebagai tidak didukung pada Phase 1 dan hapus field itu

Resolver ini harus tetap murni hanya mengurus logika model/pengaturan. Pembatasan transport tetap menjadi tanggung jawab jalur pembentukan request.

## Pemisahan Tanggung Jawab

Desain ini secara sengaja memisahkan:
- pemilihan model (`resolveModel...`, fallback chains)
- kompatibilitas pengaturan (resolver ini)
- kompatibilitas request transport (`chat.params`, constraint pada body prompt)

Dengan begitu, tanggung jawabnya tetap jelas:
- pilih model terlebih dahulu
- normalkan pengaturan setelahnya
- bangun request di langkah ketiga

## Titik Integrasi Pertama

Phase 1 sebaiknya pertama kali diintegrasikan ke `chat.params`.

Alasannya:
- di sana sudah ada jalur terpusat untuk penyesuaian saat request dibuat
- bisa memengaruhi opsi yang menghadap provider tanpa membocorkan field yang tidak didukung ke body payload prompt
- menghindari upaya menambal setiap pembangun prompt sekaligus

## Rencana Peluncuran

### Phase 1
- tambahkan modul resolver dan test
- integrasikan ke `chat.params`
- migrasikan `anthropic-effort` agar memakai resolver ini atau menjadi pelengkap tipis khusus Claude di sekelilingnya

### Phase 2
- perluas ke `thinking`, `maxTokens`, `temperature`, `top_p`
- formalkan tabel kemampuan jalur request jika diperlukan

### Phase 3
- pusatkan semua normalisasi variant/reasoning agar tidak lagi tersebar di hook dan pemanggil ad hoc

## Risiko

- Terlalu menyesuaikan aturan keluarga model dengan konvensi penamaan model saat ini
- Tidak sengaja mengubah semantik request pada jalur yang saat ini bergantung pada perilaku implisit
- Mencampur keterbatasan transport provider dengan logika kemampuan model

## Mitigasi

- Jaga resolver tetap murni dan sempit cakupannya pada Phase 1
- Tambahkan regression test eksplisit untuk keputusan keep/downgrade/drop
- Integrasikan dulu di satu titik pusat (`chat.params`)
- Pertahankan perilaku yang ada saat nilai yang diinginkan memang sudah valid

## Rekomendasi

Lanjutkan dengan resolver pusat sebagai implementasi baru yang terisolasi di branch/worktree khusus.
Ini adalah jalur jangka panjang yang paling bersih dan lebih mudah direview daripada terus menambahkan clamp kasus-khusus di hook.
