# Laundry Express Hokos: GUI (JavaFX + PostgreSQL)

Aplikasi desktop manajemen laundry berbasis **JavaFX** dengan database **PostgreSQL** (JDBC).
Merupakan pengembangan dari proyek CLI Laundry Hokos. Password kasir disimpan sebagai hash
**BCrypt** (TM14), bukan plaintext.

## Fitur
- Login kasir (BCrypt) dan registrasi kasir pertama
- CRUD: Customer, Kasir, Layanan (Kiloan, Satuan, Handuk, Sepatu), Nota, Detail Nota
- Cetak struk (tampil di dialog dan disimpan ke `nota/Nota_<noNota>.txt`)

## Prasyarat
| Kebutuhan | Versi |
|---|---|
| JDK | 25 atau lebih baru (JavaFX 27 membutuhkan Java 25) |
| JavaFX SDK | 27.x: https://gluonhq.com/products/javafx/ |
| PostgreSQL | 14 atau lebih baru |
| Driver JDBC | `postgresql-42.x.x.jar`: https://jdbc.postgresql.org/download/ |

> Jika memakai JavaFX versi lain, sesuaikan versi JDK dengan yang disyaratkan JavaFX tersebut.

## Struktur
```
src/model        Model: Person, Customer, Kasir, Layanan, Kiloan, Satuan, Handuk, Sepatu,
                 DetailNota, Nota + interface Login & Cetak
src/dao          Data Access Object (JDBC) untuk setiap concrete class
src/controller   Controller JavaFX (termasuk Login & Main)
src/view         Layout FXML
src/css          style.css
src/util         DBConnection, Alerts, Session
src/app          MainApp (entry point)
src/org/...      BCrypt (implementasi mandiri, API kompatibel jBCrypt 0.4)
sql/schema.sql   Skema database
sql/seed.sql     Data awal layanan & customer (opsional)
lib/             Letakkan driver JDBC PostgreSQL di sini (tidak di-commit)
```
`Person` dan `Layanan` bersifat `abstract` sehingga tidak punya DAO/FXML/Controller sendiri;
begitu pula interface `Login` dan `Cetak`.

## Cara menjalankan
1. **Siapkan database** (pgAdmin 4 atau `psql`):
   ```sql
   CREATE DATABASE laundry_hokos_gui;
   ```
   Lalu jalankan `sql/schema.sql` (dan opsional `sql/seed.sql`) pada database tersebut.
   > `schema.sql` diawali `DROP TABLE ...`, jadi menjalankannya ulang akan menghapus data lama.
2. **Konfigurasi koneksi**: salin `config.properties.example` menjadi `config.properties`
   lalu isi user/password PostgreSQL Anda. File ini di-ignore oleh Git.
   Alternatif: set environment variable `DB_URL`, `DB_USER`, `DB_PASSWORD`.
3. **Driver JDBC**: letakkan `postgresql-42.x.x.jar` di folder `lib/`.
4. **JavaFX**: set environment variable `PATH_TO_FX` ke folder `lib` milik JavaFX SDK,
   contoh Windows: `C:\javafx-sdk-27.0.1\lib`.
5. **Jalankan**
   - *VS Code*: salin `.vscode/settings.example.json` menjadi `.vscode/settings.json`
     (sesuaikan path JavaFX), lalu jalankan konfigurasi **Laundry Hokos GUI**.
   - *Terminal*:
     ```bash
     javac -d out --module-path "$PATH_TO_FX" --add-modules javafx.controls,javafx.fxml \
           -cp lib/postgresql-42.7.14.jar $(find src -name "*.java")
     cp -r src/view src/css out/
     java --module-path "$PATH_TO_FX" --add-modules javafx.controls,javafx.fxml \
          -cp "out:lib/postgresql-42.7.14.jar" app.MainApp
     ```
     (Windows: ganti pemisah classpath `:` dengan `;` dan gunakan `dir /s /b *.java`.)
6. Pada login pertama klik **Registrasi Kasir Pertama** untuk membuat kasir
   (password disimpan sebagai hash BCrypt, minimal 6 karakter).

## Membuat ERD dari pgAdmin 4
Klik kanan database `laundry_hokos_gui` → **ERD For Database** → *Download image* untuk menyimpan PNG.

## Catatan keamanan
- Jangan pernah meng-commit `config.properties` atau password database.
- Jika password database pernah tertulis di source code / history Git, ganti password tersebut.
