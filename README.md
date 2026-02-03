# 📝 Web Bloger Pribadi — Sistem Blog Berbasis Web

**Web Bloger Pribadi** adalah aplikasi web untuk membuat dan mengelola blog pribadi secara dinamis melalui panel admin. Aplikasi ini dibuat menggunakan:

* **Laravel (PHP Framework)**
* **Docker & Docker Compose** untuk environment terisolasi
* **Filament** sebagai admin panel untuk manajemen konten
* **MySQL** sebagai basis data

Aplikasi ini memungkinkan pengelolaan **artikel, kategori, dan konten blog** secara efisien melalui dashboard admin yang mudah digunakan.

---

## 🚀 Fitur Utama

### 🧑‍💻 Fitur Pengguna

* Menampilkan daftar artikel blog
* Melihat artikel beserta kontennya
* Filter berdasarkan kategori

### 👩‍💼 Fitur Admin (Filament)

* CRUD artikel (Create / Read / Update / Delete)
* CRUD kategori
* Upload gambar & konten blog
* Dashboard admin panel untuk pengelolaan konten

✨ Filament menyediakan UI admin siap pakai sehingga kamu bisa langsung fokus ke logic aplikasi. ([Ruang Developer][1])

---

## 🛠️ Tools & Teknologi

| Kategori    | Teknologi               |
| ----------- | ----------------------- |
| Backend     | Laravel (PHP Framework) |
| Admin Panel | Filament Admin          |
| Database    | MySQL                   |
| Environment | Docker & Docker Compose |
| Server      | Nginx (via Docker)      |

---

## 📦 Cara Instalasi

Pastikan sudah terinstal:

✔ Docker & Docker Compose
✔ Git

Lalu ikuti langkah berikut:

1. **Clone repositori**

   ```bash
   git clone https://github.com/piowarior/my_bloger_web.git
   cd my_bloger_web
   ```

2. **Copy file environment**

   ```bash
   cp .env.example .env
   ```

3. **Sesuaikan konfigurasi `.env`**
   Contoh:

   ```
   DB_CONNECTION=mysql
   DB_HOST=db
   DB_PORT=3306
   DB_DATABASE=bloger
   DB_USERNAME=root
   DB_PASSWORD=secret
   ```

4. **Jalankan Docker Compose**

   ```bash
   docker compose up -d
   ```

5. **Install dependencies**

   ```bash
   docker compose exec app composer install
   ```

6. **Generate key aplikasi**

   ```bash
   docker compose exec app php artisan key:generate
   ```

7. **Migrasi database**

   ```bash
   docker compose exec app php artisan migrate
   ```

8. **Akses aplikasi**

   * Frontend blog: `http://localhost:8000`
   * Admin panel Filament: `http://localhost:8000/admin`

---

## 🧱 Arsitektur Sistem (Diagram)

```mermaid
flowchart LR
    U[User / Pembaca Blog]
    A[Admin]

    subgraph Docker
      N[Nginx]
      FE[Frontend Laravel]
      BE[Laravel Backend]
      DB[(MySQL)]
    end

    U -->|Baca artikel| FE
    A -->|Login & kelola konten| FE

    FE -->|REST API / HTTP| BE
    BE -->|Query data| DB

    N --> FE
```

---

## 📂 Struktur Folder Utama

```
/app
/config
/database
/public
/resources
/routes
/tests
.Dockerfile
docker-compose.yml
```

---

## 📌 Catatan

* Filament menyediakan **admin panel siap pakai** yang mempercepat pembuatan CRUD untuk artikel dan kategori. ([GitHub][2])
* Sistem sudah menggunakan **Docker Compose** sehingga mudah disebarkan atau dipindah ke environment lain.
* Anda dapat menambahkan fitur seperti komentar, tag, atau author profile untuk pengembangan selanjutnya.

---

## 📜 Lisensi

Project ini open-source dan dapat dimodifikasi sesuai kebutuhan.

---


### 🎮
<p align="center">
  <img width="200px" src="https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExaWNsOWo3N3RpbHJ0cTl3cjE1NHg2ajhsbjlvamcwb29veTlwOXJ4aSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/11lxCeKo6cHkJy/giphy.gif">
</p>

