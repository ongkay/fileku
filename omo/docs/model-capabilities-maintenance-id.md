# Pemeliharaan Kemampuan Model

Proyek ini memperlakukan resolusi kemampuan model sebagai sistem berlapis:

1. metadata runtime dari provider yang terhubung
2. data snapshot `models.dev` bawaan/runtime
3. alias kompatibilitas eksplisit
4. fallback heuristik sebagai jalan terakhir

## Kebijakan Internal

- Model requirement agent/kategori bawaan OmO harus memakai canonical model ID.
- Alias hanya ada untuk menjaga kompatibilitas dengan nama historis OmO atau dekorasi khusus provider.
- Nama terdekorasi baru seperti `-high`, `-low`, atau `-thinking` tidak boleh ditambahkan ke requirement bawaan jika canonical model ID + pengaturan terstruktur bisa mengekspresikan hal yang sama.
- Jika provider atau input config masih memakai alias, normalisasi di edge lalu lanjutkan secara internal dengan canonical ID.

## Saat Menambahkan Alias

- Tambahkan aturan alias ke `src/shared/model-capability-aliases.ts`.
- Sertakan alasan kenapa alias itu ada.
- Tambahkan atau update test agar alias tercakup secara eksplisit.
- Pastikan target canonical alias ada di snapshot `models.dev` yang dibundel.

## Guardrail

`bun run test:model-capabilities` menegakkan invariant berikut:

- target alias yang tepat harus ada di snapshot bundel
- key alias yang tepat tidak boleh diam-diam menjadi canonical ID `models.dev`
- alias pola tidak boleh menulis ulang canonical snapshot ID
- model requirement bawaan harus tetap canonical dan berbasis snapshot

Workflow terjadwal `refresh-model-capabilities` menjalankan guardrail ini sebelum membuka PR refresh snapshot otomatis.
