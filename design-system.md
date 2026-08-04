# Design System Documentation: Industrial GHG SaaS Platform

Dokumentasi Design System ini dirancang khusus untuk memastikan konsistensi visual, aksesibilitas, dan skalabilitas pengembang aplikasi **Industrial GHG Platform** baik pada tema **Dark Mode** maupun **Light Mode**.

---

## 1. Design Tokens & Color Palette

Design token dikelola menggunakan CSS Custom Properties untuk mendukung alih tema (*theme switching*) yang mulus.

### 1.1 Color Tokens

| Token | Dark Mode Value | Light Mode Value | Kegunaan Utama |
| :--- | :--- | :--- | :--- |
| `--bg-color` | `#070c18` | `#f4f7fb` | Background utama aplikasi |
| `--surface-bg` | `#0b1426` | `#ffffff` | Background elemen kontainer sekunder |
| `--card-bg` | `rgba(13, 22, 41, 0.75)` | `rgba(255, 255, 255, 0.85)` | Glassmorphism card background |
| `--card-border` | `rgba(255, 255, 255, 0.08)`| `rgba(226, 232, 240, 0.8)`| Border tipis pembatas elemen |
| `--input-bg` | `rgba(15, 27, 51, 0.6)` | `#f8fafc` | Latar belakang field input |
| `--input-border` | `rgba(255, 255, 255, 0.12)`| `#cbd5e1` | Border status default input |
| `--input-focus` | `#10b981` | `#10b981` | Accent border saat input aktif |
| `--text-main` | `#f3f4f6` | `#0f172a` | Judul & Teks utama |
| `--text-muted` | `#9ca3af` | `#475569` | Teks sekunder / deskripsi |
| `--text-light` | `#6b7280` | `#64748b` | Sub-label & placeholder |
| `--brand-green` | `#10b981` | `#059669` | Brand primary accent & status sukses |
| `--brand-blue` | `#2563eb` | `#2563eb` | Brand secondary accent & link |

---

## 2. Tipografi (Typography)

Sistem menggunakan font **Plus Jakarta Sans** yang diimpor langsung via Google Fonts.

* **Font Family**: `'Plus Jakarta Sans', sans-serif`
* **Font Weights**:
  * `Light`: 300
  * `Regular`: 400
  * `Medium`: 500
  * `Semi-Bold`: 600
  * `Bold`: 700

### Hirarki Tipografi

```css
h1.hero-title  { font-size: 2.75rem; font-weight: 700; line-height: 1.2; }
h2.auth-title  { font-size: 1.85rem; font-weight: 700; }
.form-label    { font-size: 0.85rem; font-weight: 600; }
.hero-desc     { font-size: 1.00rem; line-height: 1.6; }
.btn-text      { font-size: 0.95rem; font-weight: 600; }
footer-text    { font-size: 0.80rem; }
```

## 3. Komponen UI Utama (UI Components)

### 3.1 Auth Card (Glassmorphism Container)
Menggunakan teknik backdrop blur untuk menciptakan kedalaman visual (depth).

```css
.auth-card {
    background: var(--card-bg);
    border: 1px solid var(--card-border);
    border-radius: 20px;
    padding: 40px;
    backdrop-filter: blur(20px);
    box-shadow: var(--shadow-card);
}
```

### 3.2 3.2 Form Input Fields
Dilengkapi dengan ikon internal dan instruksi status fokus (focus ring).

```css
<div class="form-group">
    <label class="form-label">Username or email</label>
    <div class="input-wrapper">
        <svg class="field-icon">...</svg>
        <input type="text" class="form-control" placeholder="...">
    </div>
</div>
```

### 3.3 Primary Action Button (Gradient Fill)
Aksi utama menggunakan gradien kombinasi --brand-blue ke --brand-green dengan efek hover naik (elevation effect).

```css
.btn-primary {
    background: linear-gradient(135deg, #2563eb 0%, #10b981 100%);
    border: none;
    border-radius: 10px;
    padding: 14px;
    color: #ffffff;
    font-weight: 600;
    box-shadow: 0 4px 15px rgba(16, 185, 129, 0.25);
    transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.btn-primary:hover {
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(16, 185, 129, 0.4);
}
```

## 4. 4. Sistem Tema & Transisi (Dark/Light Switcher)
Mekanisme pergantian tema bekerja melalui manipulasi atribut data-theme pada tag <html>.

```
function setTheme(theme) {
    document.documentElement.setAttribute('data-theme', theme);
    // Update active UI state pada switcher pill
}
```

Semua properti visual dikonfigurasi menggunakan transisi halus sebesar 0.3s ease:

```css
* {
    transition: background-color 0.3s ease, border-color 0.3s ease, color 0.3s ease;
}
```

## 5. Efek Visual & Animasi Spesial
### 5.1 Floating Canvas Particles:

- Partikel interaktif digambar menggunakan Canvas 2D engine.

- Jumlah partikel diprioritaskan adaptif berdasarkan lebar layar pengguna (window.innerWidth / 15).

### 5.2 Ambient Glow Spheres:

- Lingkaran gradien radial dengan filter blur sebesar 60px di pojok kiri atas dan kanan bawah layar untuk efek kedalaman latar belakang.

## 6. Grid Responsif & Breakpoints
- Desktop Super-wide (>1200px): 2 Kolom seimbang (Grid 1fr 1fr), ilustrasi kota aktif.

- Tablet / Small Laptop (≤992px): Stack 1 kolom berurutan, teks berada di posisi tengah (center alignment), elemen ilustrasi disembunyikan.

- Mobile (≤576px): Fitur mini-card berubah menjadi 2 kolom, padding internal kartu berkurang menjadi 24px.