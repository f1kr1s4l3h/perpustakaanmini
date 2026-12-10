# PAB Perpustakaan Mini - Quiz Application

Aplikasi Perpustakaan Mini dikembangkan menggunakan **Jetpack Compose**, **ViewModel**, dan **Repository Pattern** sesuai dengan kriteria tugas/kuiz Pengembangan Aplikasi Bergerak (PAB).

---

## Bagian I: Jawaban Singkat
1. Aplikasi menggunakan arsitektur MVVM dengan Repository Pattern untuk memisahkan logika data, state, dan UI secara bersih.
2. Navigasi antar layar dilakukan secara deklaratif menggunakan Jetpack Navigation Compose (`list` → `detail/{bookId}`).
3. Operasi pengambilan data asynchronous ditangani menggunakan Coroutine `suspend` function dan `viewModelScope`.

---

## Rubrik Penilaian & Ringkasan Fitur

| Komponen | Poin | Status | Deskripsi |
| :--- | :---: | :---: | :--- |
| **T1 — Data Sendiri, Dua Layar, Argumen Navigasi, Tombol Kembali** | 30 | ✅ | Data class `Book`, 2 layar (`BookListScreen` & `BookDetailScreen`), argumen navigasi `bookId`, dan tombol `← Kembali`. |
| **T2 — Suspend, Indikator Loading, Daftar Terisi** | 30 | ✅ | Fungsi `suspend getBooks()` dengan `delay(1000L)`, `CircularProgressIndicator()`, dan daftar terisi 5 buku buatan sendiri. |
| **T3 — Repository Dipakai, ViewModel Bersih, Sumber Data Bisa Ditukar** | 30 | ✅ | Memisahkan data ke `BookRepository`, ViewModel bersih tanpa logika async langsung di UI. |
| **Bonus — Tombol "Muat Ulang"** | +10 | ✅ | Tombol "Muat Ulang" pada `BookListScreen` yang memicu pemuatan ulang data melalui `viewModel.loadBooks()`. |
| **README + 3 Screenshot Lengkap** | 10 | ✅ | `README.md` lengkap dengan dokumentasi & 3 screenshot UI. |
| **Total** | **100 + 10** | **Lengkap** | |

---

## Screenshot Aplikasi

| State Loading (T2) | Daftar Buku (T1 & Bonus) | Detail Buku (T1) |
| :---: | :---: | :---: |
| <img width="198" height="442" alt="State Loading" src="https://github.com/user-attachments/assets/1fb36afb-0cb3-4b39-b69b-d9c0317ba2b8" /> | <img width="200" height="434" alt="Daftar Buku" src="https://github.com/user-attachments/assets/f3cdf565-489a-40f0-a59a-15ed5bf1e426" /> | <img width="203" height="412" alt="Detail Buku" src="https://github.com/user-attachments/assets/2dcb39f9-9d30-4e99-85c2-f2601f219498" /> |

---

## Struktur Proyek

```text
id/uii/pab/perpustakaanmini/
├── MainActivity.kt                # Menangani NavHost & ViewModel
├── model/
│   └── Book.kt                    # Data class Book(id, title, author, year, synopsis)
├── data/
│   ├── BookData.kt                # Koleksi dummyBooks (5 buku buatan sendiri)
│   └── BookRepository.kt          # Suspend function getBooks() dengan delay(1000L)
└── ui/
    ├── BookViewModel.kt           # ViewModel mengelola state books & isLoading
    ├── BookListScreen.kt          # Layar 1 (Daftar Buku, Loading Indicator, Tombol Muat Ulang)
    ├── BookDetailScreen.kt        # Layar 2 (Detail Buku, Tombol Kembali)
    └── theme/                     # Tema Material3 (Color, Type, Theme)
```

---

## Cara Menjalankan Aplikasi
1. Buka proyek di **Android Studio**.
2. Tunggu hingga Gradle Sync selesai.
3. Jalankan aplikasi pada **Emulator Android** atau **Device Fisik** (API 24+).
