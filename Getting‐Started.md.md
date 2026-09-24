# Getting Started

## Instalasi

```bash
go get github.com/xenvoid404/gogor
```

## Request pertama

```go
package main

import (
	"log"

	"github.com/xenvoid404/gogor"
)

type User struct {
	ID   int    `json:"id"`
	Name string `json:"name"`
}

func main() {
	resp, err := gogor.New().
		URL("https://api.example.com/users/1").
		Get()
	if err != nil {
		log.Fatal(err)
	}

	var user User
	if err := resp.JSON(&user); err != nil {
		log.Fatal(err)
	}

	log.Println(user.Name)
}
```

## Mengirim data (POST/PUT/PATCH)

```go
resp, err := gogor.New().
	URL("https://api.example.com/users").
	Body(User{Name: "Castella"}).
	Post()
```

`Body` otomatis meng-encode data sesuai tipenya. Lihat halaman [Body Encoding](Body-Encoding) untuk detail lengkap semua tipe yang didukung.

## Header, query parameter, dan Bearer token

```go
resp, err := gogor.New().
	URL("https://api.example.com/me").
	Bearer("token123").
	Header("X-Request-Id", "abc-123").
	Query("include", "profile").
	Get()
```

## Mengecek status dan menangani error

`gogor` hanya mengembalikan `error` untuk kegagalan level request/jaringan (URL tidak valid, gagal konek, timeout, gagal baca body). Status code `4xx`/`5xx` **bukan** error — cek manual lewat `resp.Status`:

```go
resp, err := gogor.New().URL("https://api.example.com/users/999").Get()
if err != nil {
	// URL salah, timeout, koneksi gagal, dll.
	log.Fatal(err)
}

if resp.Status >= 400 {
	log.Printf("request gagal: %d %s", resp.Status, resp.StatusText)
	return
}

var user User
if err := resp.JSON(&user); err != nil {
	log.Fatal(err)
}
```

## Mengatur timeout

Default timeout adalah 15 detik (`gogor.DefaultTimeout`). Override per-request lewat `Timeout`:

```go
resp, err := gogor.New().
	URL("https://api.example.com/slow-endpoint").
	Timeout(30 * time.Second).
	Get()
```

Timeout nol atau negatif berarti request mengikuti `Context` apa adanya, tanpa batas waktu tambahan dari gogor.

## Menggunakan context sendiri

```go
ctx, cancel := context.WithCancel(context.Background())
defer cancel()

resp, err := gogor.New().
	URL("https://api.example.com/users").
	Context(ctx).
	Get()
```
