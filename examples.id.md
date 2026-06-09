# Contoh

Contoh nyata: diberi sebuah perubahan, inilah **3 pilihan commit message** yang sebaiknya dihasilkan AI. Gunakan ini untuk mengkalibrasi output AI.

*(Versi bahasa Inggris: [`examples.md`](./examples.md))*

---

## Contoh 1 — Fitur baru

**Perubahan:** Menambahkan komponen `ProjectPage` yang merender data project dari `portfolio.json`.

```
1. feat: tambah komponen ProjectPage dari JSON
2. feat(portfolio): render project dinamis dari portfolio.json
3. feat: petakan portfolio.json ke halaman per-project
```

---

## Contoh 2 — Perbaikan bug

**Perubahan:** Footer menimpa konten saat print A4 landscape; CSS print diperbaiki.

```
1. fix: perbaiki layout footer saat print A4 landscape
2. fix(print): cegah footer menimpa konten saat export
3. style: sesuaikan spasi @media print untuk footer
```

*Catatan: opsi 3 memakai type berbeda karena perubahannya murni CSS — pilih `fix` jika menyelesaikan bug yang terlihat, `style` jika hanya kosmetik.*

---

## Contoh 3 — Dokumentasi

**Perubahan:** Menambah bagian di README tentang cara export PDF lewat print dialog browser.

```
1. docs: tambah instruksi export PDF
2. docs(readme): jelaskan alur print-to-PDF
3. docs: dokumentasikan langkah Ctrl+P simpan sebagai PDF
```

---

## Contoh 4 — Refactor

**Perubahan:** Memecah komponen besar menjadi `ProjectPage` dan `Field` yang reusable. Tanpa perubahan perilaku.

```
1. refactor: pisahkan komponen Field
2. refactor(portfolio): pecah ProjectPage jadi bagian lebih kecil
3. refactor: pisahkan rendering field dari layout halaman
```

---

## Contoh 5 — Pemeliharaan

**Perubahan:** Update `next` dan beberapa dev dependency di `package.json`.

```
1. chore: update dependency
2. chore(deps): update next dan dev dependency
3. build: upgrade next ke versi terbaru
```

---

## Contoh 6 — Perubahan campur (sebaiknya dipecah)

**Perubahan:** Menambah form kontak baru DAN memperbaiki typo tak berkaitan di footer.

```
⚠️ Ini terlihat seperti dua perubahan terpisah. Sebaiknya dipecah jadi dua commit.

Untuk form kontak:
1. feat: tambah form kontak
2. feat(contact): tambah form dengan validasi
3. feat: implementasi pengiriman form kontak

Untuk typo:
1. fix: perbaiki typo di footer
2. docs: perbaiki kata di footer
3. style: perbaiki typo teks footer
```
