# BrightFee

> **Transparent school billing for modern classrooms.**

[![Status](https://img.shields.io/badge/Status-In_Development-amber?style=flat-square)](#)
[![Architecture](https://img.shields.io/badge/Architecture-Monorepo-blue?style=flat-square)](#)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?style=flat-square&logo=typescript&logoColor=white)](#)

> **Catatan Tahap Pengembangan:** Repository ini sedang dalam tahap pengerjaan awal (*active development*). Struktur proyek, skema database, dan antarmuka pengguna masih terus dikembangkan dan dapat berubah sewaktu-waktu.

---

## Tentang Proyek

**BrightFee** *(codename)* adalah platform pencatatan SPP dan manajemen administrasi siswa yang dirancang dengan arsitektur siap pakai untuk lingkungan sekolah nyata, sekaligus menjadi proyek *showcase* pengembangan *full-stack* modern dengan penekanan pada antarmuka frontend yang dinamis, responsif, dan terstruktur.

---

## Pengalaman Platform & Modul Utama

1. **Web App Responsif (Browser):**
   * *Landing Page* informatif untuk profil sekolah dan akses cepat.
   * Dashboard terpisah sesuai peran: **Admin**, **Bendahara**, dan **Guru**.
2. **Mobile App Native Khusus Guru (Expo / React Native):**
   * Aplikasi mobile terpisah yang dirancang khusus untuk alur kerja harian guru (bukan sekadar tampilan web yang diperkecil).
3. **Halaman Verifikasi Publik (Tanpa Login):**
   * Portal publik bagi orang tua/wali murid untuk memeriksa status tagihan SPP dan memvalidasi keaslian kwitansi pembayaran secara langsung.

---

## Tech Stack

| Lapisan | Teknologi |
| :--- | :--- |
| **Backend API** | Hono, TypeScript, Cloudflare Workers |
| **Database & ORM** | Cloudflare D1 (SQLite), Drizzle ORM |
| **Web Frontend** | React, Vite, Tailwind CSS |
| **Mobile App** | Expo, React Native |
| **Monorepo & Package Manager** | `pnpm` Workspaces |

---

## Rencana Struktur Repository

```text
brightfee/
├── apps/
│   ├── web/        # React + Vite + Tailwind CSS (Web App & Halaman Publik)
│   ├── mobile/     # Expo / React Native (Aplikasi Mobile Khusus Guru)
│   └── api/        # Hono + TypeScript (Cloudflare Workers REST API)
├── packages/
│   └── shared/     # Tipe TypeScript, skema validasi, dan utilitas bersama
├── pnpm-workspace.yaml
└── package.json
```

---

## Roadmap Awal

- [x] Perencanaan arsitektur, pemilihan *tech stack*, dan desain pengalaman lintas platform
- [ ] Inisialisasi struktur monorepo (`pnpm` workspaces)
- [ ] Perancangan skema database & migrasi awal (Cloudflare D1 + Drizzle ORM)
- [ ] Pengembangan Backend API inti (Autentikasi, Manajemen Siswa, Tagihan & Pembayaran SPP)
- [ ] Pengembangan Web App (Dashboard Admin, Bendahara, Guru, & Halaman Verifikasi Publik)
- [ ] Pengembangan Mobile App khusus Guru (Expo / React Native)
- [ ] Pengujian menyeluruh, dokumentasi API, dan *deployment*

---

## Lisensi

Belum ditentukan / *Private Development Preview* (akan diperbarui menjelang rilis publik pertama).