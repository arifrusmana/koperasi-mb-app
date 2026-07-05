# Koperasi Digital - Aplikasi Mobile Koperasi

Aplikasi mobile koperasi berbasis Flutter dengan arsitektur Clean Architecture, mendukung offline-first, dan dilengkapi fitur lengkap untuk Account Officer (Collector) dan Anggota.

## Fitur Utama

### Role 1: Account Officer (Collector)
- **Login** dengan JWT dan Biometrik (Fingerprint/Face ID)
- **Dashboard** dengan KPI real-time (target, pencapaian, jumlah nasabah)
- **Registrasi Anggota Baru** dengan KTP, selfie, alamat, foto rumah/usaha, GPS
- **Collection**:
  - Simpanan
  - Penarikan simpanan
  - Pencairan pinjaman
  - Angsuran pinjaman
  - Transfer
  - Cek saldo
- **Riwayat Transaksi** lengkap dengan filter
- **Jadwal Kunjungan** harian
- **Daftar Nasabah** dengan pencarian
- **Peta Lokasi Anggota** (Google Maps)
- **Tanda Tangan Digital**
- **Upload Foto Bukti Transaksi**
- **Cetak/Share Bukti Transaksi PDF** dengan QR Code
- **Notifikasi** real-time
- **Sinkronisasi Offline-Online**
- **GPS dan Timestamp** otomatis pada setiap transaksi

### Role 2: Member (Anggota)
- **Login** aman
- **Dashboard** dengan informasi saldo dan pinjaman
- **Pengajuan Pinjaman** dengan tracking status
- **Penarikan Dana**
- **Informasi Saldo** real-time
- **Mutasi & Riwayat Transaksi**
- **Ubah PIN/Password**
- **Notifikasi** transaksi

### Laporan & Export PDF
- **Bukti Transaksi** dengan QR Code verifikasi
- **Laporan Harian** Collector (A4 format)
- **Mutasi Rekening** Anggota (A4 format)
- **Print & Share** via WhatsApp, Email, dll

## Arsitektur

```
lib/
├── core/
│   ├── constants/         # AppConstants
│   ├── errors/            # Failure & Exception classes
│   ├── network/           # ApiClient (Dio + JWT auto-refresh)
│   ├── services/          # SecureStorage, Connectivity, Sync, Notification
│   ├── theme/             # Material 3 Theme (light/dark)
│   ├── usecases/          # Base UseCase
│   ├── utils/             # FormatUtils, ValidationUtils
│   └── widgets/           # Loading, Error, Empty widgets
├── features/
│   ├── auth/              # Authentication (complete)
│   │   ├── data/
│   │   ├── domain/
│   │   └── presentation/
│   ├── collector/         # Collector dashboard & widgets
│   ├── member/            # Member dashboard
│   ├── transaction/       # Transaction domain + data
│   ├── report/            # PDF Generation & Receipt
│   └── map/               # Google Maps integration
```

## Teknologi

- **Flutter 3.x** dengan Material 3
- **Riverpod** untuk State Management
- **Dio** untuk HTTP Client dengan interceptors
- **Hive + SQLite** untuk Local Storage (offline-first)
- **Google Maps Flutter** untuk peta lokasi
- **PDF + Printing** untuk generate dan cetak PDF
- **QR Flutter** untuk QR Code pada bukti transaksi
- **Firebase** (FCM, Analytics, Crashlytics)
- **Local Auth** untuk Biometrik
- **Image Picker + Camera** untuk foto
- **Geolocator** untuk GPS tracking
- **Signature** untuk tanda tangan digital

## Cara Menjalankan

```bash
# 1. Clone repository
git clone <repository-url>
cd koperasi_app

# 2. Install dependencies
flutter pub get

# 3. Generate code (freezed, json_serializable, etc)
flutter pub run build_runner build --delete-conflicting-outputs

# 4. Run app
flutter run

# 5. Build APK release
flutter build apk --release

# 6. Build iOS release
flutter build ios --release
```

## Konfigurasi

### Android (`android/app/build.gradle`)
```gradle
android {
    defaultConfig {
        minSdkVersion 21
        targetSdkVersion 34
    }
}
```

### iOS (`ios/Runner/Info.plist`)
```xml
<key>NSCameraUsageDescription</key>
<string>Camera untuk scan KTP dan foto bukti transaksi</string>
<key>NSLocationWhenInUseUsageDescription</key>
<string>Lokasi untuk mencatat posisi transaksi</string>
<key>NSFaceIDUsageDescription</key>
<string>Face ID untuk login aman</string>
```

### Firebase Setup
1. Buat project di [Firebase Console](https://console.firebase.google.com)
2. Download `google-services.json` (Android) dan `GoogleService-Info.plist` (iOS)
3. Enable Authentication, Firestore, Cloud Messaging, Crashlytics

## Struktur PDF Receipt

Bukti transaksi PDF mencakup:
- Header dengan nama koperasi dan cabang
- Jenis transaksi dan label "BUKTI TRANSAKSI"
- Jumlah transaksi yang jelas
- Detail: No. Transaksi, Tanggal, Nama Anggota, ID, Petugas, Keterangan
- QR Code untuk verifikasi digital
- Koordinat GPS (jika tersedia)
- Footer dengan ucapan terima kasih

## Testing

```bash
# Unit tests
flutter test

# Widget tests
flutter test test/widget

# Integration tests
flutter test integration_test
```

## Deployment

### Android (APK/AAB)
```bash
flutter build apk --release
flutter build appbundle --release
```

### iOS (IPA)
```bash
flutter build ios --release
```

## Kontribusi

1. Fork repository
2. Buat branch fitur (`git checkout -b feature/nama-fitur`)
3. Commit perubahan (`git commit -m 'Tambah fitur'`)
4. Push ke branch (`git push origin feature/nama-fitur`)
5. Buat Pull Request

## Lisensi

MIT License - lihat [LICENSE](LICENSE) untuk detail.

## Kontak

- Email: dev@koperasi.digital
- Website: [www.koperasi.digital](https://www.koperasi.digital)
