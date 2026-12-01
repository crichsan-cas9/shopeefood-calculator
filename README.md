# Kalkulator Pendapatan Merchant

Aplikasi kalkulator statis (HTML/CSS/JavaScript), siap deploy ke Vercel.

## Deploy
1. Ekstrak ZIP ini.
2. Upload folder/repository ke GitHub.
3. Di Vercel pilih **Add New → Project**, import repository.
4. Framework Preset: **Other**.
5. Build Command: kosongkan.
6. Output Directory: `.` (root).
7. Klik Deploy.

Alternatif: gunakan Vercel CLI dari folder proyek dengan `vercel` lalu ikuti instruksi.

## Rumus yang digunakan
- Diskon merchant = harga jual × persentase diskon merchant.
- Potongan tambahan diterapkan jika subtotal >= minimum pembelian.
- Dasar komisi default = harga setelah diskon merchant dan potongan tambahan.
- Komisi = (dasar komisi × tarif komisi) / ((1 + pajak) × (1 + biaya tambahan merchant)).
- Estimasi diterima = harga setelah diskon merchant dan potongan tambahan − komisi.

Pajak dan biaya tambahan merchant default 0%, karena tidak ada angka yang ditentukan. Sesuaikan jika tarif aktual diketahui.

## Catatan
Aplikasi ini merupakan estimasi berdasarkan asumsi yang dipilih. Cocokkan kembali dengan rincian settlement pada dashboard merchant karena setiap platform dapat memiliki aturan pembulatan, subsidi, pajak, dan komponen promo yang berbeda.
