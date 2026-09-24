# FAQ

### Kenapa status 404/500 gak masuk ke `err`?

Ini pilihan desain sengaja — lihat [Design Notes](Design-Notes#status-code-400-bukan-error) untuk alasannya. Cek `resp.Status` secara manual.

### Kenapa gak ada `SetBaseURL`?

Lihat [Design Notes](Design-Notes#tidak-ada-baseurl).

### Bagaimana cara upload file?

Pakai `io.Reader` sebagai body dan set `Content-Type` manual:

```go
f, _ := os.Open("file.pdf")
defer f.Close()

resp, err := gogor.New().
	URL(url).
	Header("Content-Type", "application/pdf").
	Body(f).
	Post()
```

Untuk `multipart/form-data`, encode manual pakai `mime/multipart` dari stdlib, lalu kirim hasilnya (sebuah `*bytes.Buffer`, yang mengimplementasikan `io.Reader`) lewat `Body()`:

```go
var buf bytes.Buffer
w := multipart.NewWriter(&buf)
// ... tulis field/file ke w ...
w.Close()

resp, err := gogor.New().
	URL(url).
	Header("Content-Type", w.FormDataContentType()).
	Body(&buf).
	Post()
```

### Apakah `*Request` aman dipakai concurrent?

Tidak. Buat instance baru lewat `gogor.New()` untuk setiap goroutine/request. `sharedClient` di baliknya memang aman concurrent, tapi `*Request` sebagai builder tidak didesain untuk itu.

### Bagaimana cara membatalkan request yang sedang berjalan?

Pakai `Context()` dengan `context.WithCancel`:

```go
ctx, cancel := context.WithCancel(context.Background())

go func() {
	time.Sleep(2 * time.Second)
	cancel() // batalkan request setelah 2 detik
}()

resp, err := gogor.New().URL(url).Context(ctx).Get()
```

### Kenapa gak ada retry otomatis?

Di luar scope gogor secara sengaja — lihat [Design Notes](Design-Notes#tidak-ada-interceptor--middleware-bawaan). Kalau butuh, bungkus lewat `http.RoundTripper` kustom (belum bisa dipasang lewat API publik saat ini) atau retry manual di sisi caller.
