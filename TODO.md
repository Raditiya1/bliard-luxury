# Imperial Cue Society - Website Project Plan

## 📋 PROJECT OVERVIEW

- **Project Name**: Imperial Cue Society Website
- **Type**: Company Profile / Landing Page
- **Goal**: Membuat website billiard lounge premium yang terlihat luxury, elite, eksklusif, dan profesional
- **Target**: Eksekutif, pebisnis, komunitas elite

## 🎨 DESIGN SPECIFICATIONS

### Color Palette

- Primary: Matte Black / Dark Charcoal (#1a1a1a, #2d2d2d)
- Secondary: Deep Emerald Green (#0d3d2e, #1a5c42)
- Accent: Gold (#C6A75E, #d4b76a)
- Text: White (#ffffff), Light Gray (#cccccc)
- Background: Dark themes dengan accent gold

### Typography

- Heading: Playfair Display (elegant serif)
- Body: Poppins (modern sans-serif)
- Sizes:
  - H1: 3.5-4rem
  - H2: 2.5-3rem
  - H3: 1.5-2rem
  - Body: 1rem

### Visual Style

- Minimalis tapi mewah
- Banyak whitespace
- Soft shadow
- Subtle gold border
- Smooth hover transition
- Vibe hotel bintang 5

## 📁 FILE STRUCTURE

```
├── index.html
├── style.css
└── images/
    ├── hero.jpg
    ├── interior.jpg
    ├── vip-room.jpg
    ├── gallery1.jpg
    ├── gallery2.jpg
    ├── gallery3.jpg
    ├── gallery4.jpg
    ├── gallery5.jpg
    └── gallery6.jpg
```

## 📌 SECTIONS TO BUILD

### 1. Navigation (Sticky Navbar)

- Transparent di hero section
- Berubah warna saat scroll (CSS only)
- Logo + menu links
- Responsive hamburger menu

### 2. Luxury Hero Section

- Fullscreen background image
- Overlay gelap transparan
- Headline: "Where Prestige Meets Precision"
- Subheadline: "An exclusive billiard lounge crafted for those who value excellence."
- 2 Buttons: "Reserve a Private Table" & "Explore Our Lounge"
- Hover effect: gold glow

### 3. About The Society

- Title: "About The Society"
- Deskripsi tentang:
  - Private members lounge
  - Premium imported tables
  - Exclusive ambiance
  - Personalized service
- 1 Interior image

### 4. Exclusive Services (5 Cards)

- Private VIP Suites
- Executive Meeting Lounge
- Professional Tournament Hosting
- Premium Beverage & Cigar Lounge
- Personalized Table Service
- Layout: card dengan border tipis gold

### 5. Elite Facilities Section

- 6 items dalam grid:
  - 12 International Standard Tables
  - Italian Slate Surfaces
  - Luxury Leather Seating
  - Premium Lighting System
  - Climate Controlled Rooms
  - High-Speed Private WiFi

### 6. Gallery Showcase

- 6 gambar dalam grid elegan
- Hover effect: zoom + gold overlay tipis
- Spacing rapi

### 7. Membership & Pricing (3 Cards)

- Silver Membership
- Gold Membership (middle, lebih menonjol/scale besar)
- Platinum Elite
- Border gold + shadow elegan

### 8. Private Reservation Section

- Background: dark emerald
- Form fields:
  - Name
  - Email
  - Phone
  - Preferred Date
  - Message

### 9. Footer

- Logo text elegan
- Quick links
- Contact info
- Social icons
- Copyright

## ✅ TECHNICAL REQUIREMENTS

- HTML5
- CSS3 (Flexbox & Grid)
- Responsive (desktop & mobile)
- Tanpa JavaScript (CSS only untuk scroll effects)
- Smooth scroll
- Clean & professional code
- Komentar di CSS

## 🚀 IMPLEMENTATION STEPS

1. [ ] Buat struktur folder images/
2. [ ] Buat index.html dengan semua sections
3. [ ] Buat style.css dengan semua styling
4. [ ] Verifikasi semua requirements terpenuhi
5. [ ] Test responsive design

## 📝 NOTES

- Gambar akan menggunakan placeholder URLs (picsum.photos atau Unsplash)
- CSS saja untuk scroll detection (menggunakan :has() selector atau trick lain)
- Mobile-first approach untuk responsive design
