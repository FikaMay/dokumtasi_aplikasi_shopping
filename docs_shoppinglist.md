# Shopping List Documentation

# Fika Mayanti 221240001299
# Nadia Milla Dunka Rohmmah 221240001340

## 1. Product Requirements Document (PRD)

### 1.1. Tujuan Produk
Aplikasi **Simple Shopping List** membantu pengguna mencatat, mengelola, dan menandai daftar belanja secara sederhana.  
Versi pengembangan mendukung **multi-user**, **kategori item**, dan **riwayat belanja**.

### 1.2. Fitur Utama
- **User Management**
  - Setiap user memiliki akun dengan daftar belanja pribadi.
- **Shopping List**
  - Tambah, ubah, hapus item belanja.
  - Tandai item sudah dibeli/belum dibeli.
- **Category**
  - Item bisa diberi kategori (contoh: makanan, minuman, kebersihan).
- **History**
  - Item yang sudah dibeli dapat dipindahkan ke riwayat dengan timestamp.

### 1.3. Target Pengguna
- Individu yang ingin mencatat daftar belanja pribadi.  
- Keluarga atau pasangan yang ingin berbagi daftar belanja.  

---

## 2. Entity Relationship Diagram (ERD)

```  
+-------------------+  
|     User          |  
+-------------------+  
| id (PK)           |  
| name              |  
| email             |  
| created_at        |  
+-------------------+  

+-------------------+  
|    Category       |  
+-------------------+  
| id (PK)           |  
| name              |  
+-------------------+  

+-------------------+  
|  ShoppingItems    |  
+-------------------+  
| id (PK)           |  
| user_id (FK)      | → User.id  
| category_id (FK)  | → Category.id  
| name              |  
| is_bought         |  
| created_at        |  
+-------------------+  

+-------------------+  
|     History       |  
+-------------------+  
| id (PK)           |  
| shopping_item_id  | → ShoppingItems.id  
| bought_at         |  
+-------------------+  
```  

---

## 3. Software Requirements Specification (SRS)

### 3.1. Functional Requirements
1. User dapat mendaftar dan login.  
2. User dapat menambahkan item ke daftar belanja.  
3. User dapat memberi kategori pada item.  
4. User dapat menandai item sebagai sudah dibeli.  
5. User dapat melihat riwayat item yang sudah dibeli.  

### 3.2. Non-Functional Requirements
- **Portabilitas:** Berjalan di Android (Flutter).  
- **Kinerja:** Operasi CRUD harus instan untuk ≤ 1000 item.  
- **Keamanan:** Setiap user hanya dapat mengakses datanya sendiri.  

---

## 4. Software Design Document (SDD)

### 4.1. Arsitektur
- **Client-side:** Flutter  
- **Database:** Drift (SQLite lokal)  
- **State Management:** Riverpod Generator  
- **Utilities:** Freezed, Fpdart, Go_Router, Logger  

### 4.2. Modul
1. **User Module** → Autentikasi user.  
2. **Category Module** → CRUD kategori item.  
3. **Shopping List Module** → CRUD daftar belanja.  
4. **History Module** → Pencatatan item yang sudah dibeli.  
5. **Repository Module** → Abstraksi akses data.  
6. **Provider Module** → State management dengan Riverpod.  
7. **UI Module** → Halaman daftar & widget item belanja.  

### 4.3. UI Mockup (sketsa sederhana)
- **Login / Register Page**  
- **Shopping List Page** → Input item + tombol tambah.  
- **Category Page** → Daftar kategori.  
- **History Page** → Riwayat belanja.  

---

## 5. Checklist Timeline Sprint MVP  

| Sprint  | Task                                                                 | Deliverable |  
|---------|----------------------------------------------------------------------|-------------|  
| Sprint 1 (1 minggu) | Setup project Flutter, Setup database Drift (SQLite), Struktur proyek | Project setup dengan DB siap |  
| Sprint 2 (1 minggu) | Implementasi User & Category Module | Login/Register, CRUD kategori |  
| Sprint 3 (1 minggu) | Implementasi Shopping List Module | CRUD item belanja |  
| Sprint 4 (1 minggu) | Implementasi History Module, Integrasi semua modul | Fitur history + integrasi |  
| Sprint 5 (opsional) | Testing end-to-end, Dokumentasi, Polish UI/UX | Aplikasi stabil siap demo |  
