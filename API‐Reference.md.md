# API Reference

## `gogor.New() *Request`

Membuat `Request` baru dengan `context.Background()` dan timeout default (`DefaultTimeout`, 15 detik).

```go
req := gogor.New()
```

Setiap `New()` menghasilkan instance independen — aman dipanggil berulang kali, tapi satu `*Request` **tidak** aman dipakai concurrent dari banyak goroutine sekaligus.

---

## Method Set (chaining)

Semua method di bawah mengembalikan `*Request` yang sama, sehingga bisa dirangkai (chained).

### `URL(url string) *Request`

Mengatur URL tujuan. **Wajib** berupa URL absolut, diawali `http://` atau `https://`. Tanpa `URL`, semua method eksekusi (`Get`, `Post`, dll.) akan mengembalikan error.

```go
gogor.New().URL("https://api.example.com/users")
```

### `Context(ctx context.Context) *Request`

Mengganti context dasar request. Kalau `ctx` bernilai `nil`, otomatis fallback ke `context.Background()`.

### `Timeout(d time.Duration) *Request`

Mengatur batas waktu request, diterapkan lewat `context.WithTimeout` di atas `Context`. Nilai `<= 0` berarti tidak ada batas waktu tambahan — request murni mengikuti `Context` yang sedang dipakai.

### `Header(key, value string) *Request`

Menambahkan satu header. Pemanggilan berulang dengan `key` yang sama menimpa nilai sebelumnya.

```go
gogor.New().Header("X-Api-Key", "secret")
```

### `Bearer(token string) *Request`

Alias singkat untuk `Header("Authorization", "Bearer "+token)`.

### `Query(key, value string) *Request`

Menambahkan satu query parameter. Pemanggilan berulang dengan `key` yang sama menimpa nilai sebelumnya.

```go
gogor.New().Query("page", "2").Query("limit", "20")
// -> ?page=2&limit=20
```

### `Body(v any) *Request`

Mengatur body request. Lihat [Body Encoding](Body-Encoding) untuk aturan encoding per tipe `v`.

---

## Method Eksekusi (terminal)

Method-method ini menjalankan HTTP request dan mengembalikan `(*Response, error)`. Ini adalah pemanggilan **terakhir** dalam sebuah chain.

| Method | HTTP Method |
|---|---|
| `Get()` | `GET` |
| `Post()` | `POST` |
| `Put()` | `PUT` |
| `Patch()` | `PATCH` |
| `Delete()` | `DELETE` |
| `Head()` | `HEAD` |

`error` yang dikembalikan hanya untuk kegagalan level request/jaringan:
- URL kosong atau tidak diawali `http://`/`https://`
- URL tidak bisa di-parse (misal salah format saat menambahkan query parameter)
- Body gagal di-encode (misal `json.Marshal` gagal untuk tipe yang gak bisa di-serialize)
- Gagal membuat `*http.Request`
- Request gagal dieksekusi (DNS error, connection refused, timeout, context canceled, dll.)
- Gagal membaca response body

Status code `>= 400` **bukan** error — cek manual lewat `Response.Status`.

---

## `Response`

```go
type Response struct {
	Status     int         // Kode status HTTP, contoh: 200
	StatusText string      // Baris status HTTP, contoh: "200 OK"
	Headers    http.Header // Header response
	Body       []byte      // Body response mentah
}
```

### `(*Response).JSON(v any) error`

Men-decode `Body` ke dalam `v` (harus pointer), mengikuti aturan `encoding/json.Unmarshal`. Tidak melakukan pengecekan status code, jadi bisa dipakai untuk body sukses maupun body error — tinggal sesuaikan struct `v` dengan bentuk response masing-masing kasus.

```go
var user User
if err := resp.JSON(&user); err != nil {
	log.Fatal(err)
}
```

---

## Konstanta

### `gogor.DefaultTimeout`

`time.Duration` — nilai default: `15 * time.Second`. Dipakai kalau `Timeout` tidak diatur secara eksplisit.
