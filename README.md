# PAB Perpustakaan Mini - Quiz Application

Aplikasi Perpustakaan Mini dikembangkan menggunakan **Jetpack Compose**, **ViewModel**, dan **Repository Pattern** sesuai dengan kriteria tugas/kuiz Pengembangan Aplikasi Bergerak (PAB).

---

## Bagian I: Jawaban Singkat
1. Aplikasi menggunakan arsitektur MVVM dengan Repository Pattern untuk memisahkan logika data, state, dan UI secara bersih.
2. Navigasi antar layar dilakukan secara deklaratif menggunakan Jetpack Navigation Compose (`list` → `detail/{bookId}`).
3. Operasi pengambilan data asynchronous ditangani menggunakan Coroutine `suspend` function dan `viewModelScope`.

---


---

## Screenshot Aplikasi

| State Loading (T2) | Daftar Buku (T1 & Bonus) | Detail Buku (T1) |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/1fb36afb-0cb3-4b39-b69b-d9c0317ba2b8" width="200" alt="State Loading" /> | <img src="https://github.com/user-attachments/assets/f3cdf565-489a-40f0-a59a-15ed5bf1e426" width="200" alt="Daftar Buku" /> | <img src="https://github.com/user-attachments/assets/2dcb39f9-9d30-4e99-85c2-f2601f219498" width="200" alt="Detail Buku" /> |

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
