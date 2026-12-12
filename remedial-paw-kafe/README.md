# Aplikasi Full-Stack Manajemen Menu & Stok Kafe

Proyek Remedial Praktikum Pengembangan Aplikasi Web (PAW) — Sistem Katalog Menu & Manajemen Stok Kafe menggunakan **Express 5 + TypeORM + PostgreSQL 16 + Auth JWT + SvelteKit 3 (Svelte 5 Runes)**.

## Struktur Folder

```text
remedial-paw-kafe/
├── remedial-api-kafe/   # Backend REST API (Express 5 + TypeORM + PostgreSQL + JWT)
└── remedial-web-kafe/   # Frontend SPA (SvelteKit 3 + Svelte 5 Runes + Vite 8)
```

## Cara Menjalankan Proyek

### 1. Persiapan Database PostgreSQL 16
Buat database kosong bernama `kafe_db`:
```sql
CREATE DATABASE kafe_db;
```
*(Tabel `user` dan `menu` akan di-generate otomatis oleh TypeORM saat backend dijalankan).*

### 2. Menjalankan Backend (`remedial-api-kafe`)
```bash
cd remedial-api-kafe
cp .env.example .env
# Sesuaikan DB_PASSWORD di dalam file .env dengan password PostgreSQL lokal
npm install
npm run dev
```
Server API berjalan di `http://localhost:4000`.

### 3. Menjalankan Frontend (`remedial-web-kafe`)
Buka terminal kedua:
```bash
cd remedial-web-kafe
cp .env.example .env
npm install
npm run dev
```
Aplikasi SPA berjalan di `http://localhost:5173`.
