# Topic
### Pertemuan 1
_" ARSITEKTUR APLIKASI FLUTTER "_

# Time
Started at: 08:00

Ended   at: 12.00

# Key concepts


###  Apa itu Mobile Development?
Mobile development adalah proses pembuatan aplikasi yang berjalan di perangkat mobile seperti
smartphone dan tablet. Ada beberapa pendekatan yang bisa digunakan:
1. Native Development
Membuat aplikasi khusus untuk platform tertentu menggunakan bahasa dan tools resmi platform
tersebut.
Android Native:
• Bahasa: Java, Kotlin
• IDE: Android Studio
• Framework: Android SDK
iOS Native:
• Bahasa: Swift, Objective-C
• IDE: Xcode
• Framework: iOS SDK
2. Cross-Platform Development
Membuat satu aplikasi yang bisa berjalan di multiple platform.

Popular Cross-Platform Solutions:
• Flutter (Google) - Dart
• React Native (Meta) - JavaScript
• Xamarin (Microsoft) - C#
• Ionic - HTML/CSS/JS

Native vs Cross-Platform Comparison
Aspek Native Cross-Platform
Performance Optimal Sangat baik
Development Speed Lambat Cepat
Code Reusability Tidak ada Tinggi
Platform Features Full access Hampir semua
Team Size Butuh 2 tim 1 tim
Maintenance Sulit Mudah
App Store Approval Mudah Mudah

Mengapa Memilih Flutter?
Keunggulan Flutter:
1. Single Codebase
Note:
MaterialApp → rangka aplikasi Flutter.
HomePage() → halaman utama.
Kode ini sama persis bisa dijalankan di Android, iOS, Web, Desktop tanpa ubah logika → hemat waktu & usaha.

2. Hot Reload
• Melihat perubahan code secara real-time
• Tidak perlu rebuild aplikasi
• Debugging lebih cepat
3. Performance Tinggi
• Kompilasi ke native ARM code
• Custom rendering engine (Skia)
• 60fps smooth animations
4. Rich Widget Library
• Material Design (Android)
• Cupertino (iOS)
• Custom widgets mudah dibuat
5. Growing Ecosystem
• Pub.dev: 30,000+ packages
• Strong community support
• Backed by Google

Flutter memiliki arsitektur berlapis: kode aplikasi ditulis dengan Dart di lapisan atas, lalu dikelola oleh
Flutter Framework yang menyediakan widget dan interaksi. Flutter Engine (C/C++) menggambar UI
dengan Skia, sementara Platform Embedder menyesuaikan aplikasi ke Android, iOS, atau Web. Struktur
ini memungkinkan performa mendekati native di semua platform.

Arsitektur – MVVM Pattern

UI Layer
• Menampilkan tampilan kepada pengguna (View)
• Menerima interaksi user (klik, scroll, input)
• Mengirim command ke ViewModel
ViewModel Layer
• Mengatur logika UI
• Mengubah state berdasarkan interaksi user
• Memanggil repository di data layer
• Memberi data balik ke View
Data Layer
• Memisahkan logika data dari UI
• Berisi Repository (mengatur alur data)
• Mengakses Service (misal API, database lokal)
Key Components:
1. Dart Language
• Modern, object-oriented
• Strong typing dengan type inference
• Garbage collection
• Async/await support
2. Flutter Framework
• Widget-based UI
• Reactive programming model
• Rich animation support

3. Flutter Engine
• Skia graphics library
• Dart runtime
• Platform channels

Flutter vs Competitors
Flutter vs React Native
Feature Flutter React Native
Language Dart JavaScript
Performance Native

performance Near-native
UI Components Custom widgets Native components
Hot Reload Excellent Good
Community Growing Mature
Learning Curve Moderate Easy (if know JS)
Flutter vs Xamarin
Feature Flutter Xamarin
Backing Company Google Microsoft
Language Dart C#
UI Approach Custom rendering Native UI
Performance Excellent Good
File Size Smaller Larger

Kapan Menggunakan Flutter?
Ideal untuk:
• Startup/MVP: Cepat launch ke multiple platform
• Budget terbatas: Satu tim untuk semua platform
• UI custom: Butuh design yang unique
• Performance critical: Game, animasi complex
• Rapid prototyping: Testing ide dengan cepat

Pertimbangan ulang jika:
• Platform-specific features heavy: AR, ML intensif
• Team sudah expert Native: ROI mungkin tidak worth it
• App sangat simple: Web app mungkin cukup
• Real-time intensive: Game AAA, video editing

Market Adoption & Statistics
Companies Using Flutter:
• Google: Google Pay, Google Ads
• Alibaba: Xianyu (50M+ users)
• BMW: My BMW App
• eBay: eBay Motors
• Tencent: Various apps
Growth Statistics:
• 500,000+ apps published
• 1M+ developers using Flutter
• #1 cross-platform framework (Stack Overflow 2023)

Development Workflow
Typical Flutter Development Process:

Alur pengembangan Flutter bergerak dari Design → Code → Hot Reload → Test secara
berulang hingga Build → Deploy. Proses iteratif ini mempermudah perbaikan cepat dan
pengiriman aplikasi.

Tools & Extensions:
• IDE: VS Code, Android Studio, IntelliJ
• Debugging: Flutter Inspector, DevTools
• Testing: Widget testing, Integration testing
• CI/CD: GitHub Actions, Firebase App Distribution

Best Practices dari Awal
1. Project Structure
lib/
├── main.dart
├── models/
├── views/
├── controllers/
├── services/
└── utils/
• main.dart: Titik masuk (entry point) aplikasi Flutter kamu. Biasanya berisi MaterialApp dan routes.
• models/ : Tempat file yang mendefinisikan bentuk data. Misal: User, Product.
• views/ : Semua tampilan (UI halaman atau widget). Misal: LoginPage, HomeScreen.
• controllers/ : Logika yang menghubungkan data dan tampilan. Cocok untuk state management (Provider,
GetX, Bloc).
• services/ : Kode yang akses API, database lokal, Firebase, dll.
• utils/ : Kode pendukung atau helper, misal: format tanggal, validasi form.
2. Code Organization
• Satu widget per file untuk widget complex:
Kalau widgetnya besar atau punya banyak logika, taruh di file sendiri. Contoh:
login_form.dart
custom_button.dart
• Gunakan const constructor untuk performance
Kalau widget isinya tidak berubah (stateless), tambahkan const. Contoh:
const MyWidget();
• Implement proper state management
Pakai cara yang rapi dan terstruktur untuk update UI saat data berubah.
Contoh mudah untuk pemula:
1. Provider
2. Riverpod
3. GetX

3. Design Principles
• Mobile-first approach
Desain dulu untuk layar HP kecil. Jangan langsung mikir tablet.
Misal: teks jangan terlalu besar, tombol jangan terlalu kecil.
• Consider different screen sizes
Flutter jalan di banyak ukuran layar. Gunakan:
MediaQuery.of(context).size
Atau package seperti flutter_screenutil.
• Accessibility (a11y) dari awal
Bikin aplikasi ramah untuk semua orang:
1. Kontras warna cukup
2. Label untuk pembaca layer
3.Ukuran teks bisa diubah
4. Flutter Performance Best Practices

Sumber: Flutter documentation
Loading list items on-demand
Atau berarti muat item daftar hanya saat diperlukan.
Contoh:
Gunakan ListView.builder (bukan ListView biasa).
builder hanya membuat item yang kelihatan di layar.
ListView.builder(
itemCount: items.length,
itemBuilder: (context, index) {
return ListTile(title: Text(items[index]));
},
);

Kenapa?
Menghemat memori dan lebih cepat.
Don't rebuild widgets
Jangan rebuild (bangun ulang) widget yang tidak berubah.
Tips:
- Pisahkan bagian UI yang sering berubah ke widget terpisah.
- Gunakan const jika bisa.
- Gunakan state management supaya hanya bagian yang perlu yang update.
Kenapa?
Rebuild berlebihan bikin performa lambat.

Use Constant Widgets
Gunakan const di konstruktor widget.
Contoh:
const Text('Hello');
Kenapa?
- Flutter tahu widget itu tidak berubah.
- Menghindari rebuild tidak perlu.
- Lebih hemat RAM.

Use Interpolation Techniques
Menghindari operasi berat di setiap build.
Maksud gampangnya:
- Kalau mau bikin teks dinamis, pakai interpolasi string yang ringan.
- Hindari operasi berat dalam metode build.
Contoh buruk:
Text('Total: ${calculateHeavyThing()}')

Contoh lebih baik:
- Hitung sekali, simpan hasilnya di variabel atau state.
- Tampilkan hasilnya di widget.

Mudah diuji (testing)

Mudah dipelihara



