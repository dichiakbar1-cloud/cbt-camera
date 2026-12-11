[README_GitHub_Pages.md](https://github.com/user-attachments/files/36241191/README_GitHub_Pages.md)
# Halaman Kamera CBT

Unggah `camera.html` ke root repository GitHub publik, lalu aktifkan GitHub Pages dari branch `main` dan folder `/(root)`.

URL akhir umumnya berbentuk:

`https://USERNAME.github.io/REPOSITORY/camera.html`

Salin URL tersebut ke konstanta `CBT_CAMERA_BRIDGE_URL` di file `Index.html` proyek Apps Script.

Halaman ini menjalankan izin kamera dan deteksi wajah di halaman HTTPS teratas, kemudian mengirim status ke jendela pembuka menggunakan `window.opener.postMessage()` dengan validasi origin dan nonce sesi. Tidak ada frame video yang dikirim ke Apps Script.
