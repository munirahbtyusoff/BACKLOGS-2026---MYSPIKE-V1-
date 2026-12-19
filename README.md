# Dashboard Backlogs 2026 – MySPIKE V1

Dashboard live yang membaca data terus daripada Google Sheet. Ia dihoskan di GitHub Pages dan tidak bergantung pada Claude.

## Cara ia berfungsi

- Data asal ialah fail **01–05** dalam folder Drive *Backlogs 2026 - MySPIKE V1*. Fail peribadi `_SUMBER LIVE (PERIBADI)` menarik data itu secara live (IMPORTRANGE) dan membuang lajur sensitif; Google Sheet *Tanpa Data Sensitif* pula menarik hasilnya. Tiada salinan manual atau jadual sync lagi — edit data terus dalam fail 01–05.

- `index.html` ialah satu fail sahaja yang mengandungi rupa, carta dan kiraan.
- Setiap kali halaman dibuka (atau butang **Muat semula data** ditekan), pelayar membaca 6 tab Google Sheet sebagai CSV:
  `01 USER TEST V1`, `02 BELUM TERAMPIL`, `03 TERAMPIL MOHON PPL`, `04 PP BELUM NILAI`, `04B PP TERIMA TUGASAN`, `05 SAH BAYAR`.
- Carta dilukis dengan [d3](https://d3js.org) yang dimuat daripada cdn.jsdelivr.net.

## Syarat penting

Google Sheet mesti dikongsi sebagai **Anyone with the link → Viewer**.
Ini bermakna sesiapa yang ada pautan Sheet atau dashboard boleh membaca isi tab tersebut, termasuk nama pemohon. Pastikan tiada No. KP, emel, telefon atau data sensitif lain dalam Sheet ini.

## Pasang di GitHub Pages (sekali sahaja)

1. Upload `index.html` dan `README.md` ke repo ini (branch `main`).
2. Pergi ke **Settings → Pages**.
3. Di bawah *Build and deployment*, pilih **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, kemudian tekan **Save**.
4. Selepas 1–2 minit, dashboard boleh dibuka di:
   `https://munirahbtyusoff.github.io/BACKLOGS-2026---MYSPIKE-V1-/`

## Cara edit

| Mahu ubah | Di mana |
|---|---|
| Data / rekod | Edit terus dalam fail 01–05 di Drive. Sheet dan dashboard ikut berubah dalam beberapa minit. |
| Tajuk, teks, kad, susun atur | `index.html` → bahagian HTML (selepas `<div class="gh-wrap">`) |
| Kiraan (KPI, blok, peratus) | `index.html` → `dash.calc('...')` dalam `<script>` pertama selepas HTML |
| Rupa carta / jadual | `index.html` → `dash.draw('...')` |
| Warna, fon, mod gelap | `index.html` → `<style>` di bahagian atas (`:root{...}`) |
| Sheet atau tab lain | `index.html` → `window.CONFIG` (`sheetId`, `gid` setiap tab) |
| Muat semula automatik | `CONFIG.autoRefreshMinutes` (kini `5`) |

Untuk edit di GitHub: buka `index.html` → ikon pensel ✏️ → ubah → **Commit changes**. Laman akan dikemas kini dalam 1–2 minit.

## Jika data tidak keluar

- Mesej merah di atas dashboard → semak perkongsian Sheet (Anyone with the link – Viewer).
- Nama tab atau tajuk lajur ditukar dalam Sheet → kemas kini `CONFIG.sources` atau nama lajur dalam kod.
- Tekan F12 → *Console* untuk lihat ralat.
