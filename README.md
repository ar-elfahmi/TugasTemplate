# Purple Admin – Blank Page Template

Template halaman kosong berbasis **Purple React Admin**, siap digunakan untuk membangun halaman baru dengan struktur lengkap.

## Fitur Utama

* **Page Title** jelas di bagian atas.
* **Breadcrumb**: Beranda > Halaman > Modern Dashboard.
* **Card Component**: batas konten rapi, responsif, mudah dikustomisasi.

## Struktur

```
blankpage/
├── index.html
└── README.md
```

## Aset

Menggunakan aset dari build Purple React Admin:

* CSS utama & plugin
* Logo dan avatar
* JavaScript minimal untuk dropdown

## Cara Pakai

1. Buka `index.html`.
2. Pastikan folder `template/demo_1/preview` tersedia.
3. Tambahkan konten di dalam `<div class="card-body">`.

## Responsivitas

* Tampilan adaptif untuk desktop & mobile.
* Sidebar dapat di-toggle.
* Card otomatis menyesuaikan ukuran layar.

## Komponen

* **Navbar**: logo, search bar, user dropdown.
* **Sidebar**: profil, menu navigasi.
* **Content Area**: header + breadcrumb, grid layout, cards.
* **Footer**: copyright.

## Kustomisasi

**Menambah Menu Sidebar**

```html
<li class="nav-item">
  <a class="nav-link" href="#">
    <span class="menu-title">Menu Baru</span>
    <i class="mdi mdi-icon-name menu-icon"></i>
  </a>
</li>
```

**Menambah Card**

```html
<div class="col-md-6 grid-margin stretch-card">
  <div class="card">
    <div class="card-body">
      <h4 class="card-title">Judul Kartu</h4>
      <p class="card-description">Konten Anda</p>
    </div>
  </div>
</div>
```

## Browser Support

Chrome, Firefox, Safari, Edge (versi terbaru).

---

Jika ingin versi **lebih pendek lagi**, tinggal beri instruksi.

