**4. Konfigurasi Koneksi Database**

Atur koneksi database yang diperlukan melalui konfigurasi environment aplikasi.

Aplikasi menggunakan koneksi database terpisah untuk data operasional dan telemetri IoT. Pastikan seluruh kredensial database dikonfigurasi secara aman pada server.

**5. Persiapan Database**

Pastikan seluruh database, tabel, dan data pendukung yang diperlukan telah tersedia sebelum aplikasi dijalankan.

Repository dapat menyediakan file referensi database untuk kebutuhan pengembangan. Periksa struktur database dan kebutuhan impor sebelum melakukan perubahan.

**Catatan Keamanan:**
- Jangan pernah mengunggah file `.env` atau kredensial database ke repository.
- Jangan menampilkan hostname, username, password, maupun konfigurasi koneksi internal database dalam dokumentasi publik.
- Gunakan kredensial berbeda untuk setiap environment.
- Batasi akses database hanya untuk server aplikasi yang berwenang.
- Pastikan `.env` tercantum dalam `.gitignore`.
- Segera rotasi kredensial apabila pernah terekspos.
