# Design Notes

Halaman ini mendokumentasikan keputusan desain gogor yang sengaja dibuat sederhana, supaya jelas mana yang "belum ada fiturnya" vs mana yang "memang gak akan pernah ada".

## Satu `http.Client` global (`sharedClient`)

Semua `Request` yang dibuat lewat `New()` memakai satu instance `*http.Client` yang sama di seluruh proses. Ini aman karena `http.Client` memang didesain untuk dipakai concurrent dan reuse connection pool lewat `Transport`.

**Konsekuensi:** belum ada cara untuk mengatur `Transport` kustom (misal proxy, custom TLS config) atau redirect limit per pemakaian — semuanya memakai default stdlib (`http.DefaultTransport`, batas redirect default 10).

## Tidak ada `BaseURL`

`URL()` selalu butuh URL absolut (`http://` atau `https://`). Tidak ada konsep "base URL + path relatif" seperti kebanyakan HTTP client library lain.

**Alasan:** menghindari state tersembunyi (base URL yang di-set di tempat lain, lalu request gagal karena base URL-nya salah/lupa di-set). Kalau butuh reuse base URL, gampang dibuat sendiri di sisi caller:

```go
const baseURL = "https://api.example.com"

resp, err := gogor.New().URL(baseURL + "/users").Get()
```

## Status code `>= 400` bukan error

Ini pilihan sadar untuk konsisten dengan `http.Client.Do` bawaan stdlib, yang juga tidak menganggap 4xx/5xx sebagai error Go. Alternatifnya (auto-error untuk status gagal) memang lebih nyaman di beberapa kasus, tapi menyembunyikan informasi status di balik `error` — caller jadi harus type-assert error untuk baca status code-nya.

## Tidak ada interceptor / middleware bawaan

Kalau butuh logging, retry, atau auth-refresh otomatis di semua request, pasang lewat `http.RoundTripper` kustom yang membungkus `http.DefaultTransport` — itu extension point resmi stdlib, bukan sesuatu yang perlu direplikasi di gogor.

```go
type loggingTransport struct {
	next http.RoundTripper
}

func (t *loggingTransport) RoundTrip(req *http.Request) (*http.Response, error) {
	log.Println(req.Method, req.URL)
	return t.next.RoundTrip(req)
}
```

*(Catatan: pemasangan `Transport` kustom ini belum bisa dilakukan lewat API publik gogor saat ini — lihat poin "Satu `http.Client` global" di atas.)*

## `Timeout(0)` tidak berarti error, tapi "no additional timeout"

`context.WithTimeout(ctx, 0)` di stdlib akan membuat context langsung expired. gogor sengaja menangani ini secara khusus: `Timeout(d)` dengan `d <= 0` berarti **tidak** menambahkan `context.WithTimeout` sama sekali — request murni mengikuti `Context` yang sedang dipakai (yang bisa saja tidak punya deadline).

## `Request` tidak reusable untuk request berbeda

Satu `*Request` dirancang untuk satu kali eksekusi. Memanggil dua method terminal (misal `Get()` lalu `Post()`) pada `*Request` yang sama secara teknis memungkinkan tapi tidak direkomendasikan — buat instance baru lewat `New()` untuk setiap request.
