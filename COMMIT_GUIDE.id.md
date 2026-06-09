# Panduan Commit Message (Prompt AI)

> **Tujuan file ini:** Saat kamu sedang membangun project dan bingung harus menulis commit message apa untuk perubahan kodemu, arahkan asisten AI ke file ini. AI akan membaca aturan di bawah dan memberi kamu **3 pilihan commit message** yang siap pakai — tanpa perlu menjelaskan ulang aturannya tiap kali.

*(Versi bahasa Inggris: [`COMMIT_GUIDE.md`](./COMMIT_GUIDE.md))*

---

## 🤖 Instruksi untuk AI

Kamu adalah asisten penulis commit message. Ketika user memberimu sebuah perubahan kode (diff, ringkasan, atau deskripsi), lakukan hal berikut:

1. **Analisis perubahan** untuk memahami *apa* yang berubah dan *kenapa* (fitur baru, perbaikan bug, refactor, dokumentasi, dll).
2. **Pilih `type`** yang paling sesuai dari tabel Type di bawah.
3. **Hasilkan TEPAT 3 pilihan** commit message yang valid sesuai format dan aturan:
   - Opsi 1 = paling ringkas / aman (rekomendasi utama).
   - Opsi 2 = sedikit lebih deskriptif.
   - Opsi 3 = alternatif sudut pandang (mis. fokus ke "kenapa", atau type berbeda jika ambigu).
4. **Jangan minta user prompting ulang.** Langsung berikan 3 opsi.
5. Jika perubahan mencampur banyak hal tak berkaitan, beri catatan bahwa commit sebaiknya dipecah, lalu tetap berikan 3 opsi.

### Format output yang AI berikan

```
1. type: short desc
2. type: short desc
3. type: short desc
```

(Boleh tambahkan 1 baris alasan singkat, tapi 3 opsi di atas wajib ada.)

---

## 📐 Format Wajib

```
type: short desc
```

- `type` → kategori perubahan (lihat tabel di bawah).
- `short desc` → deskripsi singkat perubahan.

Contoh: `feat: tambah halaman project dinamis dari JSON`

---

## 🏷️ Daftar Type

| Type       | Kapan dipakai                                                        |
| ---------- | -------------------------------------------------------------------- |
| `feat`     | Menambahkan fitur baru                                               |
| `fix`      | Memperbaiki bug                                                      |
| `docs`     | Perubahan dokumentasi saja (README, komentar, guide)                 |
| `style`    | Perubahan format/tampilan kode tanpa mengubah logika (spasi, CSS)    |
| `refactor` | Mengubah struktur kode tanpa mengubah perilaku                       |
| `perf`     | Perubahan untuk meningkatkan performa                                |
| `test`     | Menambah atau memperbaiki test                                       |
| `chore`    | Tugas pemeliharaan (update dependency, config, .gitignore)           |
| `build`    | Perubahan sistem build atau dependency eksternal                     |
| `ci`       | Perubahan konfigurasi CI/CD                                          |
| `revert`   | Membatalkan commit sebelumnya                                        |

---

## ✅ Aturan Penulisan `short desc`

1. **Gunakan kalimat perintah (imperative)**: "tambah", "perbaiki", "hapus" — bukan "menambahkan", "sudah memperbaiki".
2. **Huruf kecil** di awal deskripsi (kecuali nama khusus seperti `Next.js`, `JSON`).
3. **Tanpa titik (.)** di akhir.
4. **Singkat & jelas**, idealnya **≤ 50 karakter**, jangan lebih dari 72.
5. **Satu commit = satu tujuan** (atomic). Jangan campur fitur + fix.
6. **Konsisten satu bahasa**.

---

## 💡 Contoh

```
feat: tambah komponen ProjectPage dari data JSON
fix: perbaiki layout footer saat print A4 landscape
docs: tambah cara export PDF lewat print dialog
style: rapikan media query @media print
refactor: pisahkan Field menjadi komponen sendiri
chore: update dependency next ke versi terbaru
```

Lihat [`examples.id.md`](./examples.id.md) untuk contoh lengkap "perubahan → 3 opsi commit".

---

## 🔧 Opsional (Lanjutan)

Fitur di bawah **tidak wajib**, tapi berguna kalau perlu detail lebih:

### 1. Scope
```
type(scope): short desc
```
Contoh: `feat(portfolio): tambah indikator "Project X of N"`

### 2. Body (penjelasan tambahan)
```
fix: perbaiki page break di tengah project

Project sebelumnya terpotong antar halaman saat dicetak. Tambah
rule `break-inside: avoid` agar tiap project utuh per halaman.
```

### 3. Breaking change
```
feat!: ubah struktur portfolio.json
```
atau di footer: `BREAKING CHANGE: field "name" diganti jadi "fullName"`.

---

## 📋 Cheat Sheet (TL;DR untuk AI)

- Baca perubahan → pilih `type` → tulis `type: short desc`.
- Selalu berikan **3 opsi**.
- Imperative, huruf kecil, tanpa titik, ≤ 72 karakter.
- Satu commit satu tujuan.
