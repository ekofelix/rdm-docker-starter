# RDM Docker Starter (Rapor Digital Madrasah v4)

Template **Docker Compose siap pakai** untuk menjalankan **Rapor Digital Madrasah (RDM) v4** secara stabil, cepat, dan aman di VPS Linux — disusun oleh tim infrastruktur **[RajaTransform](https://rajatransform.com/)**.

## Fitur Utama
- **PHP 8.2 + IonCube Loader terbaru** yang kompatibel dengan RDM v4 resmi Kemenag / HD Madrasah.
- **Perbaikan HTTPS Reverse Proxy (`mod_remoteip` & `HTTPS=on`)** agar bebas kendala *"Gagal menghubungi server"* di belakang Traefik / Nginx / Cloudflare.
- **MySQL 8.4 terisolasi** (port database tertutup dari internet publik).
- **Skrip Backup Otomatis** dengan rotasi file terbaru untuk mencegah kehilangan data nilai siswa.

## Cara Menjalankan Cepat
```bash
cp .env.example .env
# Edit password database pada .env
docker compose up -d --build
```
Lalu letakkan file aplikasi RDM resmi (unduh dari `rdm.hdmadrasah.id`) di folder `./rdm-app`.

## Butuh Hosting RDM Terima Beres & Anti-Down?
Jika madrasah Anda tidak ingin repot mengurus VPS, migrasi database `.sql`/`.rdmdb`, SSL HTTPS, atau backup otomatis, cek layanan resmi kami:
- **[Managed Hosting RDM Anti-Down — RajaTransform](https://rajatransform.com/products/hosting-rdm/)**
- **[Panduan Lengkap Hosting RDM Madrasah](https://rajatransform.com/blog/hosting-rdm-rapor-digital-madrasah-anti-down-murah/)**
- **[CMS Sekolah, Website Resmi & PPDB Online](https://rajatransform.com/products/cms-sekolah/)**
- **[RajaPlay — Game Edukasi 3D Gratis untuk Siswa SD–SMP](https://game.rajatransform.com/)**

---
Dikembangkan & dipelihara oleh **[RajaTransform](https://rajatransform.com/)** · Mojokerto, Jawa Timur, Indonesia.
