# Topic
### Pertemuan 1
_" ARSITEKTUR APLIKASI FLUTTER "_

# Time
Started at: 08:00

Ended   at: 12.00

# Key concepts
**1. Struktur Data Tree di Flutter**
Flutter menggunakan struktur data berbentuk tree (pohon), terutama dalam hal widget tree:

* Widget Tree: Semua elemen UI di Flutter disusun secara hierarkis. Setiap widget bisa memiliki satu atau lebih widget anak (child).

* Parent-Child Relationship: Widget induk (parent) bertanggung jawab mengatur tata letak dan perilaku widget anak.

* Contoh Struktur Tree Sederhana:
> ![image](https://github.com/user-attachments/assets/3b4ba4a3-a219-4288-a19e-e7f4f7da7f93)

Manfaat:

Memudahkan pengorganisasian tampilan.

Mempermudah debugging dan pembacaan kode.

Mendukung declarative UI (UI ditentukan berdasarkan kondisi terkini aplikasi).


**2. Object Oriented Programming (OOP) di Flutter**
Flutter (berbasis Dart) mengandalkan prinsip OOP (Pemrograman Berbasis Objek):

* Class & Object:

> Flutter membangun UI dengan membuat class (misalnya: `MyHomePage` extends `StatelessWidget`).

> Setiap komponen seperti tombol, teks, gambar adalah objek dari suatu class.

* Encapsulation (Enkapsulasi):

> Data dan logika disembunyikan di dalam class.

> Contoh: Properti `TextStyle` yang tidak bisa diubah langsung dari luar kecuali melalui setter.

* Inheritance (Pewarisan):

> `Widget` dapat mewarisi perilaku widget lainnya.

> Contoh: `StatelessWidget` dan `StatefulWidget` adalah turunan dari `Widget`.

* Polymorphism (Polimorfisme):

> Objek bisa memiliki banyak bentuk tergantung konteks.

> Misalnya, semua `widget` turunan dari Widget bisa digunakan di mana saja yang menerima Widget.

* Abstraction (Abstraksi):

> Pengembang hanya perlu fokus pada logika penting, sementara detail teknis disembunyikan.

> Contoh: Kita bisa menggunakan `Text()` tanpa tahu detail rendering-nya.
