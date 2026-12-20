# Pemformat tanggal

Aplikasi CLI untuk latihan branch, pull request, dan code review IF13AT13.

## Prasyarat

- Node.js dan npm sudah terpasang (cek dengan `node --version` dan `npm --version`).
- Git dan akses ke repository GitHub.

## Instalasi

```bash
git clone git@github.com:muhammadairlangga24-schl/ATP_PraktikumGIT.git atp-w09
cd atp-w09
npm ci --offline --no-audit --no-fund
```

## Menjalankan

```bash
npm start
```

Keluaran awal sebelum perubahan Role B adalah `18/11/2026`. Setelah seluruh PR digabungkan ke `main`, keluaran yang ditampilkan adalah `Tanggal: 18/11/2026`.

---

## Bukti Praktikum — Role B (IF13AT13 W09)

- **NIM:** 3012410047
- **Akun GitHub:** ythStevin0
- **Akun LXC:** student12@uisi-k1-g04
- **Peran & Branch:** Role B (`feat/label-tanggal`)
- **Repository:** https://github.com/muhammadairlangga24-schl/ATP_PraktikumGIT

### Tautan Pull Request & Status

- **PR Role B (`feat/label-tanggal` → `main`):** https://github.com/muhammadairlangga24-schl/ATP_PraktikumGIT/pull/2
  - **Status:** Merged (commit `bd52e15`, merge commit `dbb7122`, perubahan pada `index.js` baris 11)
- **PR Role A (`docs/petunjuk-jalankan` → `main`):** https://github.com/muhammadairlangga24-schl/ATP_PraktikumGIT/pull/1
  - **Status:** Merged (commit `b7d6085`, merge commit `595f817`, perubahan pada `README.md`)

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

- **Keberadaan commit setelah dibuat:** Saat `git commit` selesai, commit tersimpan di repositori lokal pada branch `feat/label-tanggal` di LXC `student12` dan belum berada di `main`. Salinannya baru muncul di branch yang sama di GitHub setelah `git push`.
- **Waktu perubahan masuk ke `main` di GitHub:** Perubahan masuk ke `main` di GitHub saat Pull Request di-*merge*, bukan ketika `git commit` atau `git push` dilakukan.
- **Cara rekan tim mendapatkannya:** Rekan tim berpindah ke branch `main` lalu menarik pembaruan terbaru dengan menjalankan `git switch main` dan `git pull --ff-only`.

### Hasil
<img width="1600" height="641" alt="WhatsApp Image 2026-12-20 at 22 45 14" src="https://github.com/user-attachments/assets/8b461c40-1a36-48ef-8d69-dc267ef73e44" />



<img width="1896" height="892" alt="image" src="https://github.com/user-attachments/assets/14489700-a495-4a07-b492-75e34773de2a" />

<img width="1897" height="902" alt="image" src="https://github.com/user-attachments/assets/aeaa66f3-39b6-4105-acc8-35c4f1dcd3d2" />

<img width="1892" height="898" alt="image" src="https://github.com/user-attachments/assets/c69316c7-a606-4c7a-9ec7-8e6e0b2e732a" />

<img width="1600" height="1000" alt="image" src="https://github.com/user-attachments/assets/85d7c78b-75cc-4622-8dcb-5adc8c1737e5" />
