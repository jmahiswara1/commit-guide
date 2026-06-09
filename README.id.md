![Banner Commit Guide](./assets/banner.png)

# Commit Guide 🧞

[![Lisensi: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![PR Diterima](https://img.shields.io/badge/PR-diterima-brightgreen.svg)](./CONTRIBUTING.id.md)
[![Untuk asisten AI](https://img.shields.io/badge/dibuat%20untuk-asisten%20AI-blueviolet.svg)](#)
[![Format](https://img.shields.io/badge/format-type%3A%20short%20desc-blue.svg)](#-format-wajib)

Panduan commit message bertenaga AI. Berhenti ragu soal commit message — arahkan asisten AI ke panduan ini dan dapatkan **3 pilihan yang rapi & sesuai aturan** setiap saat.

> Format: `type: short desc`

🇬🇧 **English version:** [`README.md`](./README.md)

---

## ✨ Ini apa?

Saat sedang fokus ngoding, menulis commit message yang baik sering jadi gangguan kecil tapi berulang: *"Ini `feat` atau `refactor`? Nulisnya gimana?"*

Repo ini adalah satu **file prompt AI** ([`COMMIT_GUIDE.id.md`](./COMMIT_GUIDE.id.md)) yang mengajari asisten AI mana pun aturan commit kamu. Kamu beri perubahan kode, AI memberi **3 pilihan commit message**. Tanpa menjelaskan ulang aturannya tiap kali.

## 🧠 Cara kerjanya

Commit guide pada dasarnya cuma **file teks berisi aturan yang dibaca AI**. Alurnya:

1. Selesai ngoding → `git add` perubahanmu.
2. Ambil ringkasan perubahan: `git diff --staged`.
3. Beri perubahan itu ke AI **bersama panduan ini** → keluar **3 opsi**.
4. Pilih satu → `git commit -m "..."`.

Tool AI coding modern **otomatis membaca** file aturan tertentu, jadi begitu file-nya ada di project, AI langsung mengikutinya.

```mermaid
flowchart LR
    A["git add perubahan"] --> B["git diff --staged"]
    B --> C["AI baca diff + COMMIT_GUIDE"]
    C --> D["3 opsi commit"]
    D --> E["Pilih satu -> git commit"]
```

## 🚀 Mulai cepat

### Opsi A — Tempel panduannya
Salin [`COMMIT_GUIDE.id.md`](./COMMIT_GUIDE.id.md) (atau versi Inggris) ke root project, lalu bilang ke AI: *"Ikuti COMMIT_GUIDE dan sarankan commit message untuk perubahan staged saya."*

### Opsi B — Pakai file rules yang auto-load
Kebanyakan tool AI membaca file tertentu secara otomatis. Salin template yang sesuai dari [`templates/`](./templates):

| Tool            | File yang auto-load                      | Template                                            |
| --------------- | ---------------------------------------- | --------------------------------------------------- |
| Cursor          | `.cursorrules`                           | [`templates/.cursorrules`](./templates/.cursorrules) |
| Claude / Claude Code | `CLAUDE.md`                         | [`templates/CLAUDE.md`](./templates/CLAUDE.md)       |
| GitHub Copilot  | `.github/copilot-instructions.md`        | [`templates/copilot-instructions.md`](./templates/copilot-instructions.md) |

## 🏷️ Daftar type

`feat` · `fix` · `docs` · `style` · `refactor` · `perf` · `test` · `chore` · `build` · `ci` · `revert`

Tabel lengkap & aturan ada di [`COMMIT_GUIDE.id.md`](./COMMIT_GUIDE.id.md).

## 📖 Contoh

Lihat [`examples.id.md`](./examples.id.md) untuk contoh nyata "perubahan → 3 opsi commit".

## 🪝 Tegakkan lewat Git (opsional)

Mau Git ikut membantu? Repo ini menyertakan dua helper opsional.

### 1. Commit template ([`.gitmessage`](./.gitmessage))
Mengisi otomatis editor dengan format + cheat sheet type setiap kali kamu `git commit`:

```bash
git config commit.template .gitmessage
```

### 2. Hook `commit-msg` ([`git-hooks/commit-msg`](./git-hooks/commit-msg))
Memvalidasi setiap commit message cocok dengan `type: short desc` dan memberi peringatan kalau subjek terlalu panjang:

```bash
# dari root repo
cp git-hooks/commit-msg .git/hooks/commit-msg
chmod +x .git/hooks/commit-msg

# ...atau bagikan hook lewat version control
git config core.hooksPath git-hooks
```

## 🤝 Kontribusi

Kontribusi sangat diterima! Lihat [`CONTRIBUTING.id.md`](./CONTRIBUTING.id.md).

## 📄 Lisensi

[MIT](./LICENSE)
