# Analisis Penjualan Kopi Kawi — Persona Marketing

Dashboard interaktif: [`dashboard/dashboard-marketing.html`](dashboard/dashboard-marketing.html) (buka langsung di browser; mendukung mode offline menggunakan `checkpoints/clean_data.js` dan `vendor/chart.umd.min.js`).

---

## 1. Persona yang Dipilih

- **Persona**: **Marketing**
- **Pertanyaan bisnis**: Produk apa yang penjualannya naik beberapa bulan terakhir?
- **Keputusan yang diusulkan di rapat**: Produk mana yang dipromosikan di awal 2027.
- **Ringkasan isi dashboard**:
  - **3 KPI card**: `produk_terlaris`, `qty` (item terjual), `margin` (margin kotor).
  - **2 grafik**:
    1. Grafik garis: tren item terjual per bulan per produk (`top_seri: 10`).
    2. Grafik bar horizontal: 10 produk dengan item terjual tertinggi.
  - **1 tabel**: performa & margin seluruh 16 produk (`qty`, `pendapatan`, `laba_kotor`, `margin`, urut `qty`).
  - **1 filter**: `kategori` (`Kopi`, `Makanan`, `Non-Kopi`) — memudahkan analisis per kategori sekaligus menampilkan 6 produk di luar top 10 keseluruhan (*V60 Arabika Dampit*, *Teh Tarik*, *Croissant*, *Kopi Tubruk Robusta Dampit*, *Lemon Tea*, dan *Espresso*).

---

## 2. Keputusan (What → So What → Now What)

- **What — apa yang terjadi?**
  1. **[FAKTA]** Total penjualan Jan–Nov 2026 mencapai 4.858 item (Rp 100.825.000, margin kotor 66,3%), dipimpin Kopi Susu Gula Aren sebanyak 772 item namun turun dari 85 item di Okt menjadi 61 item di Nov.
  2. **[FAKTA]** Pada Jun–Nov 2026, penjualan Caffe Latte naik konsisten dari 26 ke 43 item, diikuti Croissant (14 ke 31), Roti Bakar Cokelat Keju (19 ke 33), dan Lemon Tea yang naik dari 18 ke 30 item pada Sep–Nov.

- **So What — kenapa penting?**
  1. **[FAKTA]** Dari keempat produk yang naik tersebut, Lemon Tea (margin 75,0%) dan Caffe Latte (66,0%) memberi ruang margin jauh lebih besar dibanding Croissant (54,5%).
  2. **[DUGAAN]** Pertumbuhan ini kemungkinan mencerminkan pergeseran selera ke menu pendamping dan minuman ringan, namun belum bisa dipastikan apakah bersifat musiman tanpa data 2027 atau umpan balik pelanggan.

- **Now What — apa tindakannya?**
  1. **[DUGAAN]** Untuk promosi awal 2027, prioritaskan bundling Caffe Latte atau Lemon Tea dengan Roti Bakar Cokelat Keju (margin 65,0%) guna mendorong volume sambil menjaga margin kotor.
  2. **[DUGAAN]** Uji promosi Croissant secara terbatas (misalnya dengan minimum pembelian) agar kenaikan volumenya tidak menggerus margin keseluruhan.

---

## 3. Bukti Validasi `kpi-validator`

Validasi dijalankan pada dataset bersih [`checkpoints/clean_data.csv`](checkpoints/clean_data.csv) dengan perintah:

```bash
python .agents/skills/kpi-validator/cek_kpi.py --klaim pendapatan=100825000 laba_kotor=66871000 margin=66.3% qty=4858
```

### Cakupan data
- **Periode**: `2026-01-01` s.d. `2026-11-30` (11 bulan; **data awal 2027 belum ada di data**).
- **Cabang (5)**: Araya (mulai `2026-06-06`), Dinoyo (`2026-01-01`), Kayutangan (`2026-01-01`), Sawojajar (`2026-01-02`), Soekarno Hatta (`2026-01-01`).
- **Jumlah baris bersih**: 4.154 baris (2.295 transaksi unik; AOV Rp 43.932; 2,12 item/transaksi).

### Tabel validasi klaim

| Klaim | Angka resmi | Status | Catatan |
|---|---:|---|---|
| Total pendapatan Jan–Nov 2026 | Rp 100.825.000 | ✅ | Cocok dengan `cek_kpi.py` |
| Laba kotor Jan–Nov 2026 | Rp 66.871.000 | ✅ | Cocok dengan `cek_kpi.py` |
| Margin kotor total | 66.3% | ✅ | Cocok dengan `cek_kpi.py` |
| Total item terjual (`qty`) | 4.858 | ✅ | Cocok dengan `cek_kpi.py` |
| Kopi Susu Gula Aren (total; Okt → Nov) | 772 item (Okt 85, Nov 61) | ✅ | Terhitung dari `clean_data.csv` |
| Caffe Latte (Jun–Nov) | 26, 29, 40, 40, 41, 43 item | ✅ | Terhitung dari `clean_data.csv` |
| Croissant (Jun–Nov) | 14, 19, 22, 26, 21, 31 item | ✅ | Terhitung dari `clean_data.csv` |
| Roti Bakar Cokelat Keju (Jun–Nov) | 19, 25, 13, 30, 30, 33 item | ✅ | Terhitung dari `clean_data.csv` |
| Lemon Tea (Sep–Nov) | 18, 22, 30 item | ✅ | Terhitung dari `clean_data.csv` |
| Margin Lemon Tea | 75.0% | ✅ | `laba_kotor ÷ pendapatan` |
| Margin Caffe Latte | 66.0% | ✅ | `laba_kotor ÷ pendapatan` |
| Margin Roti Bakar Cokelat Keju | 65.0% | ✅ | `laba_kotor ÷ pendapatan` |
| Margin Croissant | 54.5% | ✅ | `laba_kotor ÷ pendapatan` |

### Hasil sanity check (`cek_kpi.py`)
- ✅ Total pendapatan = jumlah per cabang
- ✅ Total pendapatan = jumlah per bulan
- ✅ Tidak ada nilai negatif (`qty`, pendapatan, laba)
- ✅ Tidak ada baris duplikat persis
- ✅ `pendapatan = qty × harga`, `laba = pendapatan − HPP`
- ✅ Nama cabang rapi (tanpa spasi/varian ganda)
- ✅ Semua tanggal format `YYYY-MM-DD`
- ✅ AOV ≥ rata-rata nilai per item (wajar)

### Catatan ketidakpastian & asumsi
- **27 baris `qty` kosong dibuang** sesuai aturan resmi (angka konservatif, hanya penjualan terverifikasi).
- **Rentang dampak**: pendapatan **Rp 100.825.000** (resmi) s.d. **Rp 102.469.000** (jika seluruh `qty` kosong = 3, qty terbesar di data; selisih maks **1,6%**); jumlah transaksi **2.295** s.d. **2.300**.
- **Materialitas**: ✅ Urutan cabang per bulan aktif sama di kedua ujung rentang (`Dinoyo > Soekarno Hatta > Kayutangan > Araya > Sawojajar`).
- **Rekonsiliasi**: Kepastian penuh hanya dapat diperoleh dari sumber independen (laporan tutup kasir POS, mutasi QRIS/debit, atau laporan GrabFood/GoFood). `data/kopi.db` bukan sumber independen karena isinya sama dengan CSV.
