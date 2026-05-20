# Dokumentasi Sistem Cross-Language Object Access
## Java → PHP menggunakan Bridge Pattern + Web Service (REST API)

---

## Daftar Isi

1. [Gambaran Umum](#1-gambaran-umum)
2. [Arsitektur Sistem](#2-arsitektur-sistem)
3. [Bridge Pattern](#3-bridge-pattern)
4. [Struktur Proyek](#4-struktur-proyek)
5. [PHP Server — Laravel](#5-php-server--laravel)
6. [Java Client — Maven](#6-java-client--maven)
7. [Alur Data CRUD](#7-alur-data-crud)
8. [REST API Reference](#8-rest-api-reference)
9. [Cara Menjalankan](#9-cara-menjalankan)

---

## 1. Gambaran Umum

Sistem ini mendemonstrasikan bagaimana dua bahasa pemrograman yang berbeda — **Java** dan **PHP** — dapat saling mengakses objek satu sama lain melalui perantara **Web Service (REST API)**.

| Komponen | Teknologi | Peran |
|---|---|---|
| **PHP Server** | Laravel 12 + MySQL | Menyimpan dan mengelola data Produk |
| **Java Client** | Java 19 + Maven | Mengakses dan memanipulasi data Produk dari PHP |
| **Komunikasi** | HTTP + JSON | Protokol pertukaran data antar bahasa |
| **Design Pattern** | Bridge Pattern | Memisahkan abstraksi dari implementasi |

### Mengapa perlu Bridge?

Tanpa Bridge, Java harus tahu detail teknis HTTP secara langsung di logika bisnis. Dengan Bridge:
- Logika bisnis (operasi CRUD) **terpisah** dari teknis komunikasi (HTTP/REST)
- Implementasi komunikasi bisa diganti (misal dari REST ke SOAP) **tanpa mengubah** kode logika bisnis
- Kode lebih mudah diuji, dipelihara, dan dikembangkan

---

## 2. Arsitektur Sistem

```
┌─────────────────────────────────────────────────────────────────┐
│                         JAVA CLIENT                             │
│                                                                 │
│   Main.java                                                     │
│      │  memanggil via interface                                 │
│      ▼                                                          │
│   ProdukService (interface)  ←── Abstraction Layer              │
│      │  diimplementasi oleh                                     │
│      ▼                                                          │
│   ProdukManager              ←── Refined Abstraction            │
│      │  memegang referensi                                      │
│      ▼                                                          │
│   WebServiceBridge (interface) ←── Implementor Layer            │
│      │  diimplementasi oleh                                     │
│      ▼                                                          │
│   RestApiBridge              ←── Concrete Implementor           │
│      │  mengirim HTTP Request                                   │
└──────┼──────────────────────────────────────────────────────────┘
       │  HTTP / JSON (port 8000)
┌──────┼──────────────────────────────────────────────────────────┐
│      ▼                      PHP SERVER                          │
│   Laravel Router (routes/api.php)                               │
│      │                                                          │
│      ▼                                                          │
│   ProdukController           ←── Request Handler                │
│      │  berinteraksi dengan                                     │
│      ▼                                                          │
│   Produk (Eloquent Model)    ←── ORM / Database Layer           │
│      │                                                          │
│      ▼                                                          │
│   MySQL Database (tabel: produks)                               │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Bridge Pattern

Bridge Pattern memisahkan **abstraksi** dari **implementasi** sehingga keduanya dapat berkembang secara independen.

### Komponen dalam Sistem ini

```
«interface»                        «interface»
ProdukService    ←── dipegang ──   WebServiceBridge
(Abstraction)                      (Implementor)
      ↑                                  ↑
ProdukManager    ──── uses ────►   RestApiBridge
(Refined Abstraction)              (Concrete Implementor)
```

| Peran Bridge | Kelas/Interface | Tanggung Jawab |
|---|---|---|
| **Abstraction** | `ProdukService` | Mendefinisikan operasi CRUD (kontrak bisnis) |
| **Refined Abstraction** | `ProdukManager` | Mengimplementasi CRUD + parsing JSON |
| **Implementor** | `WebServiceBridge` | Mendefinisikan kontrak komunikasi HTTP |
| **Concrete Implementor** | `RestApiBridge` | Eksekusi nyata HTTP GET/POST/PUT/DELETE |

### Keuntungan

- `Main.java` hanya tahu `ProdukService` — tidak tahu HTTP sama sekali
- Ingin ganti REST ke SOAP? Cukup buat `SoapBridge implements WebServiceBridge`, tidak perlu ubah `ProdukManager` atau `Main`
- Ingin tambah operasi baru (misal `searchProduk`)? Tambah di `ProdukService` dan implementasi di `ProdukManager`, tanpa sentuh layer HTTP

---

## 4. Struktur Proyek

```
Tugas/
├── DOKUMENTASI.md                          ← File ini
│
├── php-server/                             ← Laravel Project (Server)
│   ├── app/
│   │   ├── Http/Controllers/
│   │   │   └── ProdukController.php        ← Handler CRUD (5 method)
│   │   └── Models/
│   │       └── Produk.php                  ← Eloquent Model
│   ├── bootstrap/
│   │   └── app.php                         ← Registrasi route api.php
│   ├── database/migrations/
│   │   └── ..._create_produks_table.php    ← Schema tabel database
│   └── routes/
│       └── api.php                         ← Definisi endpoint REST
│
└── java-client/                            ← Maven Project (Client)
    ├── pom.xml                             ← Konfigurasi Maven + dependency Gson
    ├── run.bat                             ← Script shortcut untuk menjalankan
    └── src/main/java/com/tugas/pbol/
        ├── Main.java                       ← Entry point + demo CRUD
        ├── model/
        │   └── ProdukModel.java            ← Representasi objek Produk di Java
        ├── bridge/
        │   ├── WebServiceBridge.java       ← Interface Implementor (Bridge)
        │   └── RestApiBridge.java          ← Concrete Implementor (HTTP)
        ├── service/
        │   └── ProdukService.java          ← Interface Abstraction (Bridge)
        └── manager/
            └── ProdukManager.java          ← Refined Abstraction + JSON Parser
```

---

## 5. PHP Server — Laravel

### 5.1 Produk Model

**File:** `app/Models/Produk.php`

Merepresentasikan tabel `produks` di database menggunakan Eloquent ORM.

| Field | Tipe | Keterangan |
|---|---|---|
| `id` | `bigint` (auto) | Primary key |
| `nama_produk` | `string(255)` | Nama produk |
| `harga` | `decimal(15,2)` | Harga produk (cast ke `float`) |
| `stok` | `integer` | Jumlah stok (cast ke `integer`) |
| `deskripsi` | `text` (nullable) | Keterangan produk |
| `created_at` | `timestamp` | Dibuat otomatis Laravel |
| `updated_at` | `timestamp` | Diperbarui otomatis Laravel |

```php
// Field yang boleh diisi massal (mass assignment)
protected $fillable = ['nama_produk', 'harga', 'stok', 'deskripsi'];

// Casting tipe data otomatis
protected $casts = ['harga' => 'float', 'stok' => 'integer'];
```

### 5.2 ProdukController

**File:** `app/Http/Controllers/ProdukController.php`

Menangani semua request HTTP dan mengembalikan response JSON.

| Method | HTTP | Endpoint | Deskripsi |
|---|---|---|---|
| `index()` | GET | `/api/produk` | Ambil semua produk |
| `show($id)` | GET | `/api/produk/{id}` | Ambil produk by ID |
| `store($request)` | POST | `/api/produk` | Buat produk baru |
| `update($request, $id)` | PUT | `/api/produk/{id}` | Update produk |
| `destroy($id)` | DELETE | `/api/produk/{id}` | Hapus produk |

**Validasi request `store()`:**
```
nama_produk : required, string, max 255 karakter
harga       : required, numeric, min 0
stok        : required, integer, min 0
deskripsi   : opsional, string
```

**Validasi request `update()`:**
```
nama_produk : opsional (sometimes), string, max 255 karakter
harga       : opsional (sometimes), numeric, min 0
stok        : opsional (sometimes), integer, min 0
deskripsi   : opsional, string
```

**Format response sukses:**
```json
{
    "status": "success",
    "message": "...",
    "data": { ... }
}
```

**Format response error:**
```json
{
    "status": "error",
    "message": "Produk tidak ditemukan"
}
```

### 5.3 Routes

**File:** `routes/api.php`

```php
Route::apiResource('produk', ProdukController::class);
```

Satu baris ini menghasilkan 5 endpoint REST secara otomatis.

**File:** `bootstrap/app.php`

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    api: __DIR__.'/../routes/api.php',   // ← wajib ditambahkan di Laravel 11/12
    ...
)
```

> Di Laravel 11 ke atas, `routes/api.php` tidak otomatis dimuat. Harus didaftarkan secara eksplisit di `bootstrap/app.php`.

---

## 6. Java Client — Maven

### 6.1 Dependency (pom.xml)

| Library | Versi | Kegunaan |
|---|---|---|
| `com.google.code.gson` | 2.10.1 | Serialize/deserialize JSON dari/ke objek Java |

Kompilasi target: **Java 11** (kompatibel dengan Java 19 yang terinstall).

### 6.2 ProdukModel

**File:** `model/ProdukModel.java`

Representasi objek PHP `Produk` di sisi Java. Menggunakan `@SerializedName` dari Gson untuk memetakan nama field JSON (snake_case dari PHP) ke nama field Java (camelCase).

```java
@SerializedName("nama_produk")   // JSON key dari PHP
private String namaProduk;       // Java field name

@SerializedName("created_at")
private String createdAt;
```

**Constructor yang tersedia:**
```java
// Kosong — untuk parsing JSON oleh Gson
ProdukModel()

// Untuk membuat objek baru sebelum dikirim ke PHP
ProdukModel(String namaProduk, Double harga, Integer stok, String deskripsi)
```

### 6.3 WebServiceBridge (Interface Implementor)

**File:** `bridge/WebServiceBridge.java`

Kontrak yang harus dipenuhi oleh semua implementasi komunikasi HTTP.

```java
String get(String endpoint)                    throws Exception;
String post(String endpoint, String jsonBody)  throws Exception;
String put(String endpoint, String jsonBody)   throws Exception;
String delete(String endpoint)                 throws Exception;
```

- Semua method menerima `endpoint` relatif (contoh: `/produk`, `/produk/1`)
- Semua method mengembalikan body response sebagai `String` (raw JSON)
- `baseUrl` dikelola oleh implementasi, bukan oleh interface

### 6.4 RestApiBridge (Concrete Implementor)

**File:** `bridge/RestApiBridge.java`

Implementasi `WebServiceBridge` menggunakan `java.net.http.HttpClient` (Java 11+ built-in, tidak perlu library tambahan).

**Konfigurasi:**
```java
HttpClient.newBuilder()
    .connectTimeout(Duration.ofSeconds(10))
    .build();
```

**Header yang selalu dikirim:**
```
Accept: application/json
Content-Type: application/json
```

Setiap request mencetak log ke console:
```
[GET] http://localhost:8000/api/produk → HTTP 200
```

**Konstruktor:**
```java
new RestApiBridge("http://localhost:8000/api");
```

### 6.5 ProdukService (Interface Abstraction)

**File:** `service/ProdukService.java`

Kontrak operasi CRUD yang digunakan oleh `Main.java`. Interface ini tidak tahu apapun tentang HTTP.

```java
List<ProdukModel> getAllProduk()                          throws Exception;
ProdukModel       getProdukById(Long id)                  throws Exception;
ProdukModel       createProduk(ProdukModel produk)        throws Exception;
ProdukModel       updateProduk(Long id, ProdukModel p)    throws Exception;
boolean           deleteProduk(Long id)                   throws Exception;
```

### 6.6 ProdukManager (Refined Abstraction)

**File:** `manager/ProdukManager.java`

Kelas inti yang menghubungkan kedua sisi Bridge. Menerima `WebServiceBridge` via constructor injection, lalu:

1. Memanggil `bridge.get/post/put/delete()` untuk komunikasi HTTP
2. Memparsing response JSON menggunakan Gson
3. Mengecek field `status` dari response PHP — jika `"error"` maka lempar `RuntimeException`
4. Mengembalikan objek `ProdukModel` yang sudah terparsing

```java
// Dependency Injection implementor via constructor
public ProdukManager(WebServiceBridge bridge) {
    this.bridge = bridge;
    this.gson   = new GsonBuilder().setPrettyPrinting().create();
}
```

**Pengecekan error dari PHP:**
```java
private void checkError(JsonObject json) {
    if ("error".equals(json.get("status").getAsString())) {
        throw new RuntimeException("[PHP Error] " + json.get("message").getAsString());
    }
}
```

### 6.7 Main.java (Entry Point)

**File:** `Main.java`

Mendemonstrasikan seluruh siklus CRUD dalam satu eksekusi. Hanya berinteraksi dengan `ProdukService` — tidak tahu HTTP, Laravel, atau JSON.

```java
// Setup Bridge (satu-satunya tempat implementasi ditentukan)
WebServiceBridge bridge       = new RestApiBridge("http://localhost:8000/api");
ProdukService    produkService = new ProdukManager(bridge);

// Selanjutnya cukup pakai produkService tanpa tahu detail teknis
produkService.createProduk(...);
produkService.getAllProduk();
produkService.getProdukById(id);
produkService.updateProduk(id, ...);
produkService.deleteProduk(id);
```

---

## 7. Alur Data CRUD

### CREATE (POST)

```
Main.java
  │  new ProdukModel("Laptop...", 15_000_000.0, 10, "...")
  ▼
ProdukManager.createProduk(produk)
  │  gson.toJson(produk) → {"nama_produk":"Laptop...","harga":15000000.0,...}
  ▼
RestApiBridge.post("/produk", jsonBody)
  │  HTTP POST http://localhost:8000/api/produk
  │  Body: {"nama_produk":"Laptop...","harga":15000000.0,"stok":10,...}
  ▼
ProdukController@store()
  │  Validasi → Produk::create() → INSERT INTO produks
  │  Response: {"status":"success","data":{"id":1,"nama_produk":"Laptop...",...}}
  ▼
ProdukManager  ← parse JSON → ProdukModel(id=1, ...)
  ▼
Main.java  ← produk dengan ID yang baru dibuat
```

### READ ALL (GET)

```
Main.java
  ▼
ProdukManager.getAllProduk()
  ▼
RestApiBridge.get("/produk")
  │  HTTP GET http://localhost:8000/api/produk
  ▼
ProdukController@index()
  │  Produk::all() → SELECT * FROM produks
  │  Response: {"status":"success","data":[{...},{...}]}
  ▼
ProdukManager  ← parse JsonArray → List<ProdukModel>
  ▼
Main.java  ← List berisi semua produk
```

### READ BY ID (GET)

```
Main.java
  ▼
ProdukManager.getProdukById(1L)
  ▼
RestApiBridge.get("/produk/1")
  │  HTTP GET http://localhost:8000/api/produk/1
  ▼
ProdukController@show("1")
  │  Produk::find(1) → SELECT * FROM produks WHERE id=1
  │  Response: {"status":"success","data":{...}} atau 404
  ▼
ProdukManager  ← checkError() → parse JSON → ProdukModel
  ▼
Main.java  ← satu objek ProdukModel
```

### UPDATE (PUT)

```
Main.java
  │  new ProdukModel("Laptop Updated", 17_500_000.0, 8, "...")
  ▼
ProdukManager.updateProduk(1L, produkUpdate)
  │  gson.toJson(produkUpdate) → JSON body
  ▼
RestApiBridge.put("/produk/1", jsonBody)
  │  HTTP PUT http://localhost:8000/api/produk/1
  ▼
ProdukController@update()
  │  Produk::find(1) → $produk->update($validated) → UPDATE produks SET ...
  │  Response: {"status":"success","data":{...updated...}}
  ▼
ProdukManager  ← parse JSON → ProdukModel (data terbaru)
  ▼
Main.java  ← ProdukModel dengan data yang sudah diupdate
```

### DELETE (DELETE)

```
Main.java
  ▼
ProdukManager.deleteProduk(1L)
  ▼
RestApiBridge.delete("/produk/1")
  │  HTTP DELETE http://localhost:8000/api/produk/1
  ▼
ProdukController@destroy("1")
  │  Produk::find(1) → $produk->delete() → DELETE FROM produks WHERE id=1
  │  Response: {"status":"success","message":"Produk berhasil dihapus"}
  ▼
ProdukManager  ← cek status == "success" → return true
  ▼
Main.java  ← boolean: true (berhasil) / false (gagal)
```

---

## 8. REST API Reference

**Base URL:** `http://localhost:8000/api`

### GET /produk

Mengambil semua produk.

**Response 200:**
```json
{
    "status": "success",
    "data": [
        {
            "id": 1,
            "nama_produk": "Laptop Gaming Asus ROG",
            "harga": 15000000.0,
            "stok": 10,
            "deskripsi": "Laptop gaming high-end dengan RTX 4060",
            "created_at": "2026-05-20T00:00:00.000000Z",
            "updated_at": "2026-05-20T00:00:00.000000Z"
        }
    ]
}
```

---

### GET /produk/{id}

Mengambil satu produk berdasarkan ID.

**Response 200:**
```json
{
    "status": "success",
    "data": {
        "id": 1,
        "nama_produk": "Laptop Gaming Asus ROG",
        "harga": 15000000.0,
        "stok": 10,
        "deskripsi": "Laptop gaming high-end dengan RTX 4060",
        "created_at": "2026-05-20T00:00:00.000000Z",
        "updated_at": "2026-05-20T00:00:00.000000Z"
    }
}
```

**Response 404:**
```json
{
    "status": "error",
    "message": "Produk tidak ditemukan"
}
```

---

### POST /produk

Membuat produk baru.

**Request Body:**
```json
{
    "nama_produk": "Laptop Gaming Asus ROG",
    "harga": 15000000,
    "stok": 10,
    "deskripsi": "Laptop gaming high-end dengan RTX 4060"
}
```

**Response 201:**
```json
{
    "status": "success",
    "message": "Produk berhasil ditambahkan",
    "data": {
        "id": 1,
        "nama_produk": "Laptop Gaming Asus ROG",
        "harga": 15000000.0,
        "stok": 10,
        "deskripsi": "Laptop gaming high-end dengan RTX 4060",
        "created_at": "2026-05-20T00:00:00.000000Z",
        "updated_at": "2026-05-20T00:00:00.000000Z"
    }
}
```

**Response 422 (validasi gagal):**
```json
{
    "message": "The nama produk field is required.",
    "errors": {
        "nama_produk": ["The nama produk field is required."]
    }
}
```

---

### PUT /produk/{id}

Mengupdate produk. Semua field bersifat opsional.

**Request Body:**
```json
{
    "nama_produk": "Laptop Gaming Asus ROG Zephyrus G14",
    "harga": 17500000,
    "stok": 8,
    "deskripsi": "Versi terbaru dengan layar OLED 120Hz"
}
```

**Response 200:**
```json
{
    "status": "success",
    "message": "Produk berhasil diupdate",
    "data": {
        "id": 1,
        "nama_produk": "Laptop Gaming Asus ROG Zephyrus G14",
        "harga": 17500000.0,
        "stok": 8,
        "deskripsi": "Versi terbaru dengan layar OLED 120Hz",
        "created_at": "2026-05-20T00:00:00.000000Z",
        "updated_at": "2026-05-20T00:05:00.000000Z"
    }
}
```

---

### DELETE /produk/{id}

Menghapus produk berdasarkan ID.

**Response 200:**
```json
{
    "status": "success",
    "message": "Produk berhasil dihapus"
}
```

**Response 404:**
```json
{
    "status": "error",
    "message": "Produk tidak ditemukan"
}
```

---

## 9. Cara Menjalankan

### Prasyarat

| Software | Versi Minimum | Cek |
|---|---|---|
| PHP | 8.1 | `php -v` |
| Composer | 2.x | `composer --version` |
| MySQL | 5.7 / MariaDB 10.x | (via XAMPP) |
| Java JDK | 11 | `java --version` |
| Apache Maven | 3.x | `mvn --version` |

### Langkah 1 — Siapkan Database

```sql
CREATE DATABASE pbol_produk CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### Langkah 2 — Konfigurasi Laravel

Edit file `php-server/.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=pbol_produk
DB_USERNAME=root
DB_PASSWORD=
```

### Langkah 3 — Jalankan Migrasi

```bash
cd php-server
php artisan migrate
```

### Langkah 4 — Jalankan Laravel Server

```bash
# Biarkan terminal ini tetap terbuka
php artisan serve
# Server berjalan di: http://127.0.0.1:8000
```

### Langkah 5 — Jalankan Java Client

Buka terminal baru:

```bash
cd java-client

# Compile
mvn compile

# Build JAR
mvn package -DskipTests

# Jalankan (pilih salah satu)
.\run.bat
# atau:
mvn exec:java "-Dexec.mainClass=com.tugas.pbol.Main"
```

### Output yang Diharapkan

```
============================================================
  DEMO CRUD PRODUK  —  Java → PHP Laravel via Bridge + REST API
============================================================

============================================================
  1. CREATE — Tambah produk baru
============================================================
  [POST] http://localhost:8000/api/produk → HTTP 201
Berhasil dibuat:
  Produk { id=1, nama='Laptop Gaming Asus ROG', harga=Rp15000000.00, stok=10, deskripsi='...' }

============================================================
  2. READ ALL — Semua produk
============================================================
  [GET] http://localhost:8000/api/produk → HTTP 200
Total produk: 1
  Produk { id=1, nama='Laptop Gaming Asus ROG', harga=Rp15000000.00, stok=10, ... }

============================================================
  3. READ BY ID — Produk ID=1
============================================================
  [GET] http://localhost:8000/api/produk/1 → HTTP 200
Ditemukan:
  Produk { id=1, nama='Laptop Gaming Asus ROG', harga=Rp15000000.00, stok=10, ... }

============================================================
  4. UPDATE — Update produk ID=1
============================================================
  [PUT] http://localhost:8000/api/produk/1 → HTTP 200
Setelah update:
  Produk { id=1, nama='Laptop Gaming Asus ROG Zephyrus G14', harga=Rp17500000.00, stok=8, ... }

============================================================
  5. DELETE — Hapus produk ID=1
============================================================
  [DELETE] http://localhost:8000/api/produk/1 → HTTP 200
Status hapus: BERHASIL
Total produk tersisa: 0

============================================================
  SELESAI
============================================================
```

### Troubleshooting

| Error | Penyebab | Solusi |
|---|---|---|
| `Connection refused` | Laravel belum jalan | Jalankan `php artisan serve` |
| `Unknown database` | Database belum dibuat | Buat database di phpMyAdmin/MySQL |
| `Route not found` | `api.php` belum terdaftar | Tambahkan `api:` di `bootstrap/app.php` |
| `422 Unprocessable Entity` | Validasi gagal | Cek field JSON yang dikirim |
| `BUILD FAILURE` Maven | Syntax error / dependency | Jalankan `mvn dependency:resolve` ulang |
| `[PHP Error] Produk tidak ditemukan` | ID tidak ada di database | Pastikan ID yang diakses valid |

---

*Dokumentasi dibuat untuk tugas mata kuliah Pemrograman Berorientasi Layanan (PBOL) — Semester 6*
