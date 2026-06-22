Tugas 10 Android AdvancedRV

> App: TrackMySleepQuality (RecyclerView Headers) ## 1. Identitas
- Nama: Andika Kurniawan Yulianto
- NIM: 452024611046
- Kelas: TI 5 A1

## 2. Deskripsi Aplikasi
TrackMySleepQuality adalah aplikasi pencatat kualitas tidur. Pengguna menekan tombol
**Start** lalu **Stop** untuk merekam satu sesi tidur, kemudian memilih rating kualitas
tidur (0–5). Seluruh riwayat tidur ditampilkan dalam bentuk **Grid (3 kolom)** lengkap
dengan **Header** di baris pertama yang melebar penuh, dan setiap item grid bisa ditekan
untuk membuka halaman detail.

### Fitur yang tersedia
| Instruksi | Lokasi pada proyek |
|---|---|
| `ListAdapter` + `DiffUtil.ItemCallback` | `sleeptracker/SleepNightAdapter.kt` → class `SleepNightAdapter : ListAdapter<DataItem, RecyclerView.ViewHolder>(SleepNightDiffCallback())` |
| `areItemsTheSame` & `areContentsTheSame` | `sleeptracker/SleepNightAdapter.kt` → class `SleepNightDiffCallback` |
| ViewHolder dengan companion object factory | `sleeptracker/SleepNightAdapter.kt` → `ViewHolder.from()` dan `TextViewHolder.from()` |
| Custom `@BindingAdapter` | `sleeptracker/BindingUtils.kt` → `setSleepDurationFormatted`, `setSleepQualityString`, `setSleepImage` |
| `getItemViewType()` (multiple view type: Header vs Item) | `sleeptracker/SleepNightAdapter.kt` → `ITEM_VIEW_TYPE_HEADER` / `ITEM_VIEW_TYPE_ITEM` + sealed class `DataItem` |
| `GridLayoutManager` + `SpanSizeLookup` | `sleeptracker/SleepTrackerFragment.kt` → `GridLayoutManager(activity, 3)` dengan `spanSizeLookup` (Header = 3 span, Item = 1 span) |

## 3. Demo aplikasi
 https://drive.google.com/file/d/1P7kiq_nL9e67J_XAzW5zZNnVoA62uOLU/view?usp=drive_link

Kesimpulan: `RecyclerView.Adapter` standar yang memanggil `notifyDataSetChanged()` membuang
seluruh cache ViewHolder yang sedang tampil dan memaksa semuanya di-bind ulang — *costly and
wasteful* khususnya untuk grid besar. `ListAdapter` dengan `DiffUtil` menghindari ini dengan
menghitung **himpunan perubahan minimum** (insert/remove/move/change) antara list lama dan
baru di **background thread**, sehingga jumlah operasi render pada main thread sebanding
dengan **jumlah perubahan**, bukan **ukuran seluruh list**. Ini terlihat langsung pada fungsi
`addHeaderAndSubmitList()` di `SleepNightAdapter.kt`, yang menjalankan pembuatan list baru di
`Dispatchers.Default` sebelum berpindah ke `Dispatchers.Main` hanya untuk memanggil `submitList()`.

5. Struktur Proyek (singkat)

app/src/main/java/com/example/android/trackmysleepquality/
├── database/                # Entity, DAO, Room Database (SleepNight)
├── sleepquality/            # Fragment + ViewModel pemilihan rating
├── sleepdetail/             # Fragment + ViewModel halaman detail
└── sleeptracker/
    ├── SleepTrackerFragment.kt   # GridLayoutManager + SpanSizeLookup
    ├── SleepTrackerViewModel.kt
    ├── SleepNightAdapter.kt      # ListAdapter, DiffUtil, multiple ViewHolder + factory
    └── BindingUtils.kt           # Custom @BindingAdapter
```
