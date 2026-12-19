# Dashboard Backlogs 2026 – MySPIKE V1

Dashboard live yang membaca data terus daripada Google Sheet. Ia dihoskan di GitHub Pages dan tidak bergantung pada Claude.

## Cara ia berfungsi

- Data dibaca **terus** daripada fail **01–05** dalam folder Drive *Backlogs 2026 - MySPIKE V1*, melalui satu web app Google Apps Script (`CONFIG.apiUrl` dalam `index.html`).
- Skrip itu membuang No. KP, emel, telefon, username dan password sebelum data dihantar ke pelayar. Data paling lewat 1 minit berbanding fail sumber.
- `index.html` ialah satu fail sahaja yang mengandungi rupa, carta dan kiraan. Ia memuat semula data setiap kali dibuka, setiap 5 minit, atau bila **Muat semula data** ditekan.
- Carta dilukis dengan [d3](https://d3js.org) yang dimuat daripada cdn.jsdelivr.net.
- Kod Apps Script **tidak** disimpan dalam repo ini kerana ia mengandungi ID fail sumber.

## Syarat penting

- Web app Apps Script mesti di-deploy dengan *Execute as: Me* dan *Who has access: Anyone*.
- Jika tajuk lajur dalam fail 01–05 ditukar nama, lajur itu akan kosong di dashboard sehingga skrip dikemas kini.
- Selepas mengubah skrip, buat **Deploy → Manage deployments → Edit → New version** supaya URL kekal sama.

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
| Fail / tab sumber, lajur yang dibuang | Apps Script (`SOURCES`, `OUT`) |
| Muat semula automatik | `CONFIG.autoRefreshMinutes` (kini `5`) |

Untuk edit di GitHub: buka `index.html` → ikon pensel ✏️ → ubah → **Commit changes**. Laman akan dikemas kini dalam 1–2 minit.

## Jika data tidak keluar

- Mesej merah di atas dashboard → buka URL Apps Script dengan `?tab=s01` dan semak ralat; pastikan deployment masih *Anyone*.
- Nama tab atau tajuk lajur ditukar dalam fail 01–05 → kemas kini `SOURCES` / `OUT` dalam Apps Script.
- Tekan F12 → *Console* untuk lihat ralat.
