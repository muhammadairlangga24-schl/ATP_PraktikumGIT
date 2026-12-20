# Pemformat tanggal

Aplikasi CLI untuk latihan branch, pull request, dan code review IF13AT13.

## Prasyarat

- Node.js dan npm sudah terpasang (cek dengan `node --version` dan `npm --version`).
- Git dan akses ke repository GitHub.

## Instalasi

```bash
git clone git@github.com:PEMILIK/REPO-LATIHAN.git atp-w09
cd atp-w09
npm ci --offline --no-audit --no-fund
```

## Menjalankan

```bash
npm start
```

Keluaran awal yang diharapkan: `18/11/2026`.


---

## Bukti Praktikum — Role B (IF13AT13 W09)

- **NIM:** 3012410047
- **Akun GitHub:** ythStevin0
- **Akun LXC:** student12@uisi-k1-g04
- **Peran & Branch:** Role B (`feat/label-tanggal`)
- **Repository:** https://github.com/muhammadairlangga24-schl/ATP_PraktikumGIT

### Tautan Pull Request & Status

- **PR Role B (`feat/label-tanggal` → `main`):** https://github.com/muhammadairlangga24-schl/ATP_PraktikumGIT/pull/2
- **Status:** Merged (commit merge `dbb7122`, digabungkan bersama PR #1 `docs/petunjuk-jalankan` di `main`)

### Keluaran `git log --oneline -5` (dari `main` lokal)

```text
595f817 (HEAD -> main, origin/main, origin/HEAD) Merge pull request #1 from muhammadairlangga24-schl/docs/petunjuk-jalankan
dbb7122 Merge pull request #2 from muhammadairlangga24-schl/feat/label-tanggal
bd52e15 (origin/feat/label-tanggal, feat/label-tanggal) feat: menambahkan label tanggal pada keluaran index.js
b7d6085 (origin/docs/petunjuk-jalankan) Jelaskan cara menjalankan aplikasi
dd15e45 first commit
```

### Keluaran `git status --short --branch` (dari `main` lokal)

```text
## main...origin/main
```

### Keluaran `npm start` (dari `main` lokal)

```text
> atp-w09-tanggal@1.0.0 start
> node index.js

Tanggal: 18/11/2026
```

### Cek Pemahaman

- **Posisi commit setelah dibuat:** tersimpan secara lokal pada branch `feat/label-tanggal` di LXC `student12`, lalu ikut tersalin ke branch remote yang sama di GitHub setelah `git push`.
- **Waktu perubahan masuk ke `main` di GitHub:** saat Pull Request di-*merge* ke `main`, bukan ketika `git commit` atau `git push` dijalankan.
- **Cara rekan tim mendapatkannya:** berpindah ke branch `main` lalu menarik pembaruan terbaru dengan `git switch main` dan `git pull --ff-only`.

## Hasil
<img width="1600" height="1000" alt="WhatsApp Image 2026-12-20 at 22 46 46" src="https://github.com/user-attachments/assets/29c6b9f7-a8c9-4a1f-8798-b4cd5bf1d165" />
<img width="1917" height="768" alt="image" src="https://github.com/user-attachments/assets/7daf9b4a-80f7-4c1b-8256-1d41a52080af" />
