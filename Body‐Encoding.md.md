# Body Encoding

`Body(v any)` menentukan cara encoding berdasarkan tipe `v` saat request dieksekusi. Berikut aturan lengkapnya:

| Tipe `v` | Diperlakukan sebagai | `Content-Type` otomatis |
|---|---|---|
| `nil` | Tidak ada body | — |
| `io.Reader` | Dikirim apa adanya (streaming) | Tidak diset |
| `[]byte` | Dikirim apa adanya | `application/octet-stream` |
| `string` | Dikirim apa adanya | `text/plain` |
| `url.Values` | Di-encode sebagai form | `application/x-www-form-urlencoded` |
| Tipe lain (struct, map, slice, dll.) | Di-encode sebagai JSON lewat `encoding/json.Marshal` | `application/json` |

## Catatan penting

- **Urutan prioritas Content-Type**: kalau kamu set `Content-Type` secara manual lewat `.Header("Content-Type", "...")`, nilai itu **selalu menang** — dipasang setelah Content-Type otomatis, jadi otomatis menimpa.
- **`io.Reader` tidak dapat Content-Type otomatis** — kalau body kamu berupa stream (misal file upload), set `Content-Type` manual sesuai kebutuhan.
- **Struct/map yang gagal di-marshal JSON** (misal mengandung `chan`, `func`, atau `complex`) akan membuat method eksekusi (`Post()`, `Put()`, dll.) mengembalikan error sebelum request benar-benar dikirim.

## Contoh tiap tipe

**JSON (default untuk struct/map):**
```go
gogor.New().URL(url).Body(User{Name: "John"}).Post()
```

**Form-urlencoded:**
```go
form := url.Values{}
form.Set("username", "john")
form.Set("password", "secret")

gogor.New().URL(url).Body(form).Post()
```

**Raw bytes:**
```go
data, _ := os.ReadFile("payload.bin")
gogor.New().URL(url).Body(data).Post()
```

**Streaming dari file (io.Reader):**
```go
f, _ := os.Open("large-file.zip")
defer f.Close()

gogor.New().
	URL(url).
	Header("Content-Type", "application/zip").
	Body(f).
	Post()
```
