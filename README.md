# football-apps

GIBOL: halaman web latihan akses public REST API. Menampilkan daftar tim, klasemen, dan jadwal pertandingan Liga Primer Inggris dari football-data.org, dengan detail tim ditampilkan secara sederhana lewat modal.

Dibuat oleh Mochamad Yusuf (1818046).

## Stack

- HTML, JavaScript (fetch API)
- Materialize CSS
- API football-data.org v2 (kompetisi id `2021`)

## Menjalankan

Tidak ada proses build. Buka `index.html` di browser, atau sajikan foldernya dengan server statis apa saja. Permintaan ke football-data.org butuh API key yang diisi di `js/script.js` (konstanta `ApiKey`); pakai key milikmu sendiri.

## Struktur

- `index.html`: navigasi Daftar Tim, Klasemen, Jadwal Pertandingan, dan struktur modal
- `js/script.js`: pemanggilan API dan render konten
- `css/`, `js/materialize*`: pustaka Materialize

Sebelumnya bernama `public-rest--football-apps--master-main`.
