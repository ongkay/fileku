# Manifesto

Prinsip dan filosofi di balik Oh My OpenAgent.

---

## Intervensi Manusia Adalah Sinyal Kegagalan

**HUMAN IN THE LOOP = BOTTLENECK**

Pikirkan tentang mobil otonom. Saat manusia harus mengambil alih kemudi, itu bukan fitur. Itu kegagalan sistem. Mobil tidak mampu menangani situasi itu sendiri.

**Mengapa coding berbeda?**

Saat kamu mendapati dirimu:
- Memperbaiki kode AI yang setengah jadi
- Memperbaiki manual kesalahan yang jelas
- Memandu agent langkah demi langkah melalui sebuah tugas
- Berulang kali mengklarifikasi requirement yang sama

Itu bukan "kolaborasi manusia-AI." Itu berarti AI gagal menjalankan tugasnya.

**Oh My OpenAgent dibangun di atas premis ini**: intervensi manusia selama kerja agentic pada dasarnya adalah sinyal yang salah. Jika sistem dirancang dengan benar, agent seharusnya menyelesaikan pekerjaan tanpa perlu kamu awasi terus-menerus.

---

## Kode yang Tidak Bisa Dibedakan

**Tujuan: kode yang ditulis agent harus tidak bisa dibedakan dari kode yang ditulis senior engineer.**

Bukan "kode hasil AI yang masih perlu dibersihkan." Bukan "titik awal yang bagus." Yang dituju adalah kode final yang benar dan siap produksi.

Artinya:
- Mengikuti pola codebase yang ada secara persis
- Menangani error dengan benar tanpa diminta
- Test yang benar-benar menguji hal yang tepat
- Tidak ada AI slop (over-engineering, abstraksi yang tidak perlu, scope creep)
- Komentar hanya jika benar-benar menambah nilai

Jika kamu masih bisa tahu apakah sebuah commit dibuat manusia atau agent, berarti agent gagal.

---

## Biaya Token vs Produktivitas

**Pemakaian token yang lebih tinggi dapat diterima jika secara signifikan meningkatkan produktivitas.**

Memakai lebih banyak token untuk:
- Membuat beberapa agent spesialis riset secara paralel
- Menyelesaikan pekerjaan sepenuhnya tanpa intervensi manusia
- Memverifikasi pekerjaan dengan menyeluruh sebelum selesai
- Mengakumulasi pengetahuan lintas tugas

Itu investasi yang layak kalau hasilnya adalah produktivitas 10x, 20x, atau 100x.

**Namun:**

Pemborosan token yang tidak perlu tidak dikejar. Sistem dioptimalkan untuk:
- Memakai model yang lebih murah (Haiku, Flash) untuk tugas sederhana
- Menghindari eksplorasi berulang
- Menyimpan pembelajaran lintas sesi
- Berhenti riset saat konteks sudah cukup

Efisiensi token itu penting. Tapi bukan dengan mengorbankan kualitas kerja atau beban kognitif manusia.

---

## Minimalkan Beban Kognitif Manusia

**Manusia seharusnya hanya perlu mengatakan apa yang mereka mau. Semuanya selain itu adalah tugas agent.**

Ada dua pendekatan untuk mencapai ini:

### Pendekatan 1: Prometheus (Mode Interview)

Kamu bilang: "Saya ingin menambahkan autentikasi."

Prometheus:
- Meneliti codebase untuk memahami pola yang ada
- Mengajukan pertanyaan klarifikasi berdasarkan temuan nyata
- Menampilkan edge case yang belum kamu pertimbangkan
- Mendokumentasikan keputusan saat kamu membuatnya
- Menghasilkan rencana kerja yang lengkap

**Kamu menyediakan intent. Agent menyediakan struktur.**

### Pendekatan 2: Ultrawork (Mode Langsung Kerjakan)

Kamu bilang: "ulw add authentication"

Agent:
- Mencari pendekatan yang tepat
- Meneliti best practice
- Mengimplementasikan sambil mengikuti konvensi
- Memverifikasi semuanya berjalan
- Terus jalan sampai selesai

**Kamu menyediakan intent. Agent mengurus semuanya.**

Dalam kedua pendekatan itu, tugas manusia adalah **menyatakan apa yang mereka inginkan**, bukan mengelola bagaimana itu dikerjakan.

---

## Prediktabel, Berkelanjutan, Bisa Didelegasikan

**Agent ideal harus bekerja seperti compiler**: dokumen markdown masuk, kode yang bekerja keluar.

### Prediktabel

Dengan input yang sama:
- Pola codebase yang sama
- Requirement yang sama
- Constraint yang sama

Output harus konsisten. Tidak acak, tidak mengejutkan, tidak "kreatif" dalam cara yang tidak kamu minta.

### Berkelanjutan

Pekerjaan harus bertahan dari interupsi:
- Sesi crash? Lanjutkan dengan `/start-work`
- Perlu pergi sebentar? Progres dilacak
- Proyek beberapa hari? Context dipertahankan

Agent menjaga state. Kamu tidak perlu.

### Bisa Didelegasikan

Sama seperti kamu bisa memberi tugas ke anggota tim yang kompeten dan mempercayainya, kamu juga harus bisa mendelegasikan ke agent.

Artinya:
- Acceptance criteria jelas, diverifikasi secara independen
- Perilaku self-correcting saat ada masalah
- Eskalasi (ke Oracle, ke user) hanya bila benar-benar perlu
- Pekerjaan selesai, bukan "hampir selesai"

---

## Core Loop

```text
Human Intent → Agent Execution → Verified Result
       ↑                              ↓
       └──────── Minimum ─────────────┘
          (intervensi hanya saat benar-benar gagal)
```

Semuanya dalam Oh My OpenAgent dirancang untuk membuat loop ini berjalan:

| Fitur | Tujuan |
|------|--------|
| Prometheus | Mengambil intent lewat interview cerdas |
| Metis | Menangkap ambiguitas sebelum jadi bug |
| Momus | Memverifikasi rencana lengkap sebelum eksekusi |
| Orchestrator | Mengoordinasikan kerja tanpa micromanagement manusia |
| Todo Continuation | Memaksa penyelesaian, mencegah kebohongan "sudah selesai" |
| Category System | Mengarahkan ke model optimal tanpa keputusan manusia |
| Background Agents | Riset paralel tanpa memblokir user |
| Wisdom Accumulation | Belajar dari pekerjaan, jangan ulangi kesalahan |

---

## Apa Artinya dalam Praktik

**Kamu seharusnya bisa:**

1. Menjelaskan apa yang kamu inginkan (tingkat tinggi atau detail, terserah kamu)
2. Membiarkan agent mewawancaraimu jika perlu
3. Mengonfirmasi rencana (atau biarkan ultrawork yang menangani)
4. Pergi
5. Kembali ke pekerjaan yang selesai, terverifikasi, dan siap produksi

**Kalau kamu tidak bisa melakukan ini, berarti ada sesuatu dalam sistem yang perlu diperbaiki.**

---

## Masa Depan yang Kami Bangun

Dunia di mana:
- Developer manusia fokus pada **apa** yang dibangun, bukan **bagaimana** membuat AI membangunnya
- Kualitas kode tidak bergantung pada siapa (atau apa) yang menulisnya
- Proyek kompleks semudah proyek sederhana (hanya butuh waktu lebih lama)
- "Prompt engineering" menjadi setua dan se-usang "compiler debugging"

**Agent seharusnya tidak terlihat.** Bukan dalam arti disembunyikan, tetapi dalam arti ia tinggal bekerja. Seperti listrik, seperti air mengalir, seperti internet.

Kamu menekan sakelar. Lampu menyala. Kamu tidak memikirkan jaringan listrik.

Itulah tujuannya.

---

## Baca Selanjutnya

- [Overview](./guide/overview-id.md)
- [Orchestration Guide](./guide/orchestration-id.md)
