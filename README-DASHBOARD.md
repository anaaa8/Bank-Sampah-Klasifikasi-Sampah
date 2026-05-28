# Bank Sampah AI - Dashboard

Dashboard untuk aplikasi manajemen sampah dan daur ulang terpadu dengan teknologi AI.

## 🎯 Fitur Utama

- **Dashboard User**: Menampilkan profil, poin, dan statistik daur ulang
- **Counter Sampah**: Visualisasi total sampah yang telah didaur ulang dalam TON
- **Action Buttons**: Menu navigasi dengan 4 fitur utama (Location, C5, Lapor, Jempul)
- **Statistik Mingguan**: Grafik visual performa daur ulang per minggu
- **Detail Setoran**: Tabel detail setoran sampah per hari
- **Bottom Navigation**: Menu navigasi bawah untuk akses cepat

## 🛠️ Teknologi

- **Framework**: Next.js 16 dengan TypeScript
- **Styling**: Tailwind CSS 4
- **Mobile First**: Desain responsif untuk perangkat mobile
- **Client Side**: Components menggunakan 'use client' untuk interaktivitas

## 📦 Struktur Folder

```
app/
├── components/
│   ├── ActionButtons.tsx      # Menu navigasi dengan 4 tombol aksi
│   ├── BottomNavigation.tsx  # Navigasi bawah aplikasi
│   ├── Header.tsx            # Header dengan profile user
│   ├── PointsCard.tsx        # Kartu poin user
│   ├── StatisticsChart.tsx   # Grafik statistik mingguan
│   ├── WasteCounter.tsx      # Counter total sampah
│   └── WeeklyDetails.tsx     # Detail setoran harian
├── layout.tsx                # Layout utama aplikasi
├── page.tsx                  # Halaman dashboard
├── globals.css               # Global styles
└── favicon.ico
```

## 🚀 Instalasi & Setup

1. **Navigate ke folder project**:
   ```bash
   cd bank-sampah-ai
   ```

2. **Install dependencies** (jika belum):
   ```bash
   npm install
   ```

3. **Jalankan development server**:
   ```bash
   npm run dev
   ```

4. **Buka browser**:
   - Akses `http://localhost:3000`
   - Dashboard akan terlihat dalam frame mobile

## 🎨 Komponen Utama

### Header
- Menampilkan nama pengguna
- ID user
- Avatar profile (initial atau gambar)

### PointsCard
- Menampilkan total poin user (BSPOINT)
- Default: 500.000 poin

### WasteCounter
- Menampilkan total sampah dalam TON
- Default: 230.786 TON
- Pesan motivasi "Sampah berhasil di daur ulang!"

### ActionButtons
- **Location** (Kuning): Cari lokasi terdekat
- **C5** (Teal): C5/Customer Service
- **Lapor** (Hijau): Laporkan sampah
- **Jempul** (Merah): Minta penjemputan

### StatisticsChart
- Grafik batang vertikal
- 7 data points untuk 7 hari
- Visualisasi performa mingguan

### BottomNavigation
- 5 menu: Home, Menu, Center, Alert, Profile
- Active state dengan warna hijau

## 📊 Data Default

Aplikasi menggunakan data mock untuk demonstrasi:

```typescript
// User Data
- Name: Abiq
- ID: 123456
- Points: 500,000
- Total Waste: 230,786 TON

// Weekly Chart Data
- 7 bars dengan nilai 25-75

// Weekly Details
- 7 hari dengan jumlah setoran berbeda
```

## 🔧 Kustomisasi

### Mengubah Data User
Edit di `app/page.tsx`:
```typescript
<Header userName="Nama Anda" userId="ID-Anda" />
```

### Mengubah Poin
```typescript
<PointsCard points={500000} />
```

### Mengubah Data Sampah
```typescript
<WasteCounter tons={230786} />
```

### Mengubah Data Grafik
Update array `chartData` di halaman utama.

### Mengubah Data Detail Setoran
Update array `weeklyDetails` di halaman utama.

## 🎯 Next Steps

1. **Integrasi Backend**: Hubungkan dengan API untuk data real-time
2. **Firebase Integration**: Setup Firebase untuk authentication & database
3. **Push Notifications**: Tambahkan push notification untuk alerts
4. **Image Upload**: Fitur upload foto proof daur ulang
5. **Location Services**: Integrasi maps & location tracking
6. **Analytics**: Tambahkan analytics tracking

## 📱 Responsive Design

- Designed untuk mobile-first (max-width: 428px)
- Scrollable content area
- Fixed bottom navigation
- Touch-friendly buttons

## 🚀 Build & Deploy

### Build untuk Production:
```bash
npm run build
```

### Start Production Server:
```bash
npm run start
```

## 📝 Notes

- Aplikasi menggunakan Tailwind CSS untuk styling
- Semua icons custom-built dengan SVG
- Data chart menggunakan simple bar visualization (bukan library eksternal)
- Responsive dan mobile-optimized

## 👤 Support

Untuk pertanyaan atau bantuan, hubungi tim pengembang.

---

**Version**: 0.1.0  
**Last Updated**: 2026-05-18
