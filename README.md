<p align="center">
  <img src="https://nexoraif.com/favicon.svg" alt="Nexora Portal" width="64" height="64" />
</p>

<h1 align="center">Nexora Portal</h1>

<p align="center">
  <strong>WordPress Multisite Orchestrator &amp; Portfolio Hub — Informatika '25</strong>
</p>

---

## Tentang Aplikasi

**Nexora Portal** adalah platform terpusat berbasis **ASP.NET Core Razor Pages (.NET 10)** yang dirancang untuk mengelola ekosistem situs portofolio WordPress Multisite mahasiswa, sekaligus berfungsi sebagai hub kolaborasi dan direktori bidang minat angkatan.

### Fitur Utama

- **Galeri Situs & Sticky Note (`/`, `/dashboard/community/sites`)**: Kanvas interaktif berisi kartu situs portofolio seluruh mahasiswa dengan kustomisasi warna, bentuk kertas, preferensi animasi, dan efek suara.
- **Direktori Kolaborator (`/collaborators`, `/dashboard/community/directory`)**: Katalog publik & internal berdasarkan bidang minat, dilengkapi kartu profil interaktif, modal detail, dan tautan langsung ke portofolio WordPress.
- **Tampilan Portal (`/dashboard/account/appearance`)**: Pengaturan Sticky Note, Profil & Minat, unggah & crop foto profil (Cloudinary), serta preferensi interaksi dengan *Live Preview*.
- **WP Manager (`/dashboard/wp-manager`)**: Pemantauan status situs secara *live*, pengelolaan kredensial terenkripsi, unggah theme `.zip`, serta import konten XML secara *real-time* (SignalR).
- **Content & Identity Management (`/dashboard/cms`, `/dashboard/administration`)**: Pengelolaan pengumuman/berita internal, kategori minat beserta ilustrasi SVG, peran pengguna, dan kontrol hak akses granular (*permission-based*).
- **Observability & Keamanan**: Endpoint metrik OpenTelemetry Prometheus (`/metrics`), audit log, 2FA, rate limiting, sanitasi input (`PlainTextOnly`, `SvgSanitizer`, `UriHelper`), dan Outbox pattern.

---

## Struktur Asli Proyek

```text
Nexora-Portal/
├── src/Web/
│   ├── Attributes/          # Custom DataAnnotation validators (e.g. PlainTextOnly)
│   ├── Configurations/      # Application options & binding
│   ├── Extensions/          # DI, middleware pipeline, & DB initialization
│   ├── Infrastructures/     # EF Core (PostgreSQL), Identity, Storage (Cloudinary),
│   │                        # WordPress bridge, Outbox, Auditing, Observability
│   ├── Middlewares/         # Request logging & feature gate
│   ├── Modules/
│   │   ├── ContentManager/        # Berita internal & pengumuman
│   │   ├── UserPersonalization/   # Profil, minat, sticky note, & preferensi
│   │   └── WPManager/             # Monitoring situs, upload theme, & import XML
│   ├── Pages/               # Razor Pages (Public, Dashboard, Identity, Shared)
│   ├── SharedKernel/        # Abstractions, ValueObjects, Validators, Helpers
│   ├── Styles/              # Modular SCSS (compiled via SassCompiler)
│   └── wwwroot/             # Static assets, compiled CSS, JS, & SVG illustrations
├── scripts/                 # Utilitas pemeliharaan & backup
├── Directory.Packages.props # Central Package Management (NuGet)
└── LICENSE                  # Proprietary Source-Available License
```

---

## Lisensi

Hak Cipta © 2026 **Muhammad Althaf Mulya — Nexora Portal**. Seluruh hak dilindungi.  
Kode sumber ini hanya diizinkan untuk dibaca dan dianalisis; segala bentuk distribusi ulang, modifikasi, atau penggunaan komersial dilarang keras. Lihat [LICENSE](LICENSE) untuk ketentuan lengkap.
