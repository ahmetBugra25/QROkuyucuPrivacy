QR Okuyucu
Modern ve kullanıcı dostu QR kod tarama ve oluşturma uygulaması.

Özellikler

QR Kod Tarama - ML Kit ile hızlı ve doğru tarama
QR Kod Oluşturma - Metin/URL'den QR kod üretimi
Geçmiş Yönetimi - Arama, filtreleme ve kategorileme
Favori Sistemi - Önemli QR'ları yıldızlama
Detaylı Görünüm - Tam içerik, kopyalama ve paylaşma
Widget Desteği - 1x1 hızlı erişim widget'ı
Reklam Entegrasyonu - Google AdMob banner ve interstitial
Premium Özellik - Reklamsız deneyim için uygulama içi satın alma

Kullanılan Teknolojiler

Core

Kotlin
Jetpack Compose
Material 3
Coroutines & Flow

Jetpack Components

Navigation Compose
ViewModel
Room Database
Hilt (Dependency Injection)
CameraX
Splash Screen API

Kütüphaneler

ML Kit (Barcode Scanning) - QR tarama
ZXing - QR oluşturma
Google AdMob - Reklam yönetimi
Google Play Billing - Uygulama içi satın alma
Coil - Resim yükleme
Accompanist Permissions - İzin yönetimi

Mimari

Clean Architecture + MVVM pattern
app/
├── data/           # Repository, Room Database, DAO
├── domain/         # Business logic, Models
├── presentation/   # UI, ViewModel, Screens
├── di/             # Hilt Modules
├── util/           # Utility sınıfları
└── widget/         # App Widget

Gereksinimler

Android Studio Hedgehog veya üzeri
JDK 17
Android SDK 24+
Kotlin 1.9+
