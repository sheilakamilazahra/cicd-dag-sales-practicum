# Praktikum CI/CD & Deployment Workflow

Studi kasus: otomatisasi validasi dan deployment definisi DAG pemrosesan data penjualan.

## Isi proyek
- `dags/`: definisi DAG Python demonstrasi.
- `src/`: fungsi transformasi data.
- `data/`: dataset CSV latihan.
- `tests/`: unit test menggunakan `unittest`.
- `.github/workflows/ci-cd.yml`: pipeline GitHub Actions.
- `scripts/deploy.sh`: deployment dengan release directory dan symlink `current`.
- `scripts/rollback.sh`: rollback ke release sebelumnya.

Ikuti panduan lengkap pada `PANDUAN_PRAKTIKUM_CICD.md` (file MD terpisah dalam paket unduhan).

> Catatan: DAG di proyek ini adalah representasi Python yang netral-platform, bukan DAG Apache Airflow. Tujuannya mempraktikkan alur CI/CD dan pemindahan file. Integrasi dengan platform orkestrasi tertentu memerlukan penyesuaian.

## Fitur Ringkasan Penjualan Harian

Proyek ini menyediakan fitur untuk menghasilkan ringkasan data penjualan berdasarkan tanggal. Informasi yang ditampilkan meliputi:

- Jumlah pesanan pada setiap tanggal.
- Total pendapatan dari seluruh pesanan pada tanggal tersebut.
- Rekapitulasi data penjualan dari dataset CSV.

Untuk menjalankan proses ringkasan penjualan, gunakan perintah:

```bash
python -m dags.sales_daily_dag
```

Fitur ini membantu proses pemantauan dan analisis data penjualan secara sederhana melalui hasil agregasi harian.
