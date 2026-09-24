# gogor Wiki

**gogor** — HTTP client minimalis untuk Go. Hanya memakai standard library, tanpa dependensi eksternal. Didesain dengan gaya **fluent interface** supaya request disusun secara eksplisit dan mudah dibaca.

## Daftar Isi

- [Getting Started](Getting-Started) — instalasi dan contoh pemakaian dasar
- [API Reference](API-Reference) — dokumentasi lengkap setiap method
- [Body Encoding](Body-Encoding) — aturan encoding body per tipe data
- [Design Notes](Design-Notes) — keputusan desain dan batasan yang disengaja
- [FAQ](FAQ) — pertanyaan umum

## Filosofi

gogor sengaja dibuat kecil. Setiap fitur yang mau ditambahkan harus lolos satu pertanyaan: **apakah ini masih minimalis?**

Kalau sebuah fitur bisa dilakukan pemanggil dengan beberapa baris kode sendiri, fitur itu tidak akan masuk ke gogor. Kalau fitur itu butuh implementasi yang kompleks dan rawan salah — barulah masuk akal untuk dipertimbangkan.

Saat ini gogor **tidak** menyertakan:

- Retry otomatis
- Middleware/interceptor
- Circuit breaker
- Response caching

Semua itu bisa dibangun di atas gogor sesuai kebutuhan aplikasimu masing-masing — misalnya lewat `http.RoundTripper` kustom — atau pakai library yang lebih lengkap seperti [resty](https://github.com/go-resty/resty) kalau memang dibutuhkan.