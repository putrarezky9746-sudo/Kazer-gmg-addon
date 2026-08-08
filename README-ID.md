# KAZER GMG ADDON — Upload Langsung dari Owner Panel

Paket ini menambahkan upload langsung dari `owner.html` ke Firebase Storage.

## File
- `index.html` — website publik
- `owner.html` — login + owner dashboard + upload
- `firebase-config.js` — konfigurasi Firebase Web App
- `firestore.rules` — keamanan database
- `storage.rules` — keamanan Firebase Storage

## Setup
1. Buat project Firebase.
2. Tambahkan Web App dan isi `firebase-config.js`.
3. Aktifkan Authentication → Email/Password.
4. Buat akun owner, lalu salin UID.
5. Ganti `GANTI_OWNER_UID` pada `firestore.rules` dan `storage.rules`.
6. Buat Firestore Database dan pasang `firestore.rules`.
7. Aktifkan Firebase Storage dan pasang `storage.rules`.
8. Upload seluruh folder ke GitHub Pages/hosting statis.

## Upload
Di Owner Panel:
- pilih thumbnail
- pilih file `.mcaddon`, `.mcpack`, `.mcworld`, `.zip`, dll.
- klik SIMPAN FILE
- file diupload ke Storage
- Firebase membuat download URL
- data disimpan ke Firestore
- website publik membaca data tersebut

## Catatan keamanan
Jangan pernah menaruh service-account key/private key Firebase di frontend. `firebase-config.js` hanya berisi konfigurasi Web App; akses tetap dibatasi oleh Authentication dan Security Rules.

## Catatan biaya
Firebase Storage dan penggunaan jaringan dapat menimbulkan biaya sesuai paket dan pemakaian project. Periksa pricing Firebase sebelum mempublikasikan file berukuran besar atau traffic tinggi.
