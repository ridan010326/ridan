# Vite React Modular Template (JSX)

Template React dengan arsitektur modular menggunakan Vite. Cocok untuk memulai proyek skala kecil-menengah dengan struktur yang rapi.

## Fitur

- React 18 + Vite 5
- Routing dengan `react-router-dom`
- Struktur modular: `components`, `layouts`, `pages`, `modules`
- Styling sederhana dengan CSS global + variabel
- Toggle tema Light/Dark (persist ke localStorage, deteksi system default)
- Desain Dashboard responsif: sidebar, topbar, statistik, chart SVG, tabel, aktivitas
- Halaman Components untuk katalog UI dan contoh penggunaan
  - Akses cepat via tombol “Components” di header sebagai overlay fullscreen (tanpa pindah halaman)

## Struktur

```
src/
  assets/           # gambar/icon
  components/       # komponen reusable (Header, Footer, Link)
  layouts/          # layout
    MainLayout.jsx  # layout situs (header + footer)
    DashboardLayout.jsx # layout dashboard (sidebar + topbar)
  modules/          # fitur terisolasi (contoh: counter)
    dashboard/      # komponen dashboard (Sidebar, TopBar, Stat, Chart, Table)
  pages/            # halaman (Home, About, NotFound)
    Components.jsx  # katalog komponen
  routes/           # konfigurasi routing
  styles/           # CSS global & variables
  main.jsx          # entry client
  App.jsx           # mounting routes
```

## Menjalankan

1. Instal dependencies:

   ```bash
   npm install
   ```

2. Jalankan pengembangan:

   ```bash
   npm run dev
   ```

3. Build produksi:

   ```bash
   npm run build
   npm run preview
   ```

## Kustomisasi Cepat

- Tambah halaman: buat file di `src/pages`, lalu daftarkan route di `src/routes/index.jsx`.
- Tambah modul: buat folder di `src/modules/<nama-modul>` berisi `components/`, `hooks/`, dll.
- Ubah tema: sesuaikan variabel di `src/styles/variables.css`.
- Dashboard: gaya di `src/styles/dashboard.css`, komponen di `src/modules/dashboard/components`.
 - Components: buka `/components` untuk melihat katalog; gaya tambahan di `src/styles/guide.css`.

### Tentang Tema

- Atribut `data-theme` pada elemen `<html>` mengontrol tema (`light`/`dark`).
- Variabel CSS untuk kedua tema didefinisikan di `src/styles/variables.css`.
- Toggle ada di header melalui `src/components/ThemeToggle.jsx` dan hook `src/theme/useTheme.js`.
"# ridan" 
