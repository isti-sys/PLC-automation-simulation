# Simulasi PLC Start-Stop Timer

Proyek ini berisi rangkaian simulasi PLC untuk mengendalikan keluaran dengan
tombol start, tombol stop, dan blok timer.

## Isi folder

- `Circuit Diagram2.lsc` — berkas rangkaian untuk dibuka dengan aplikasi PLC
  yang mendukung format `.lsc`.
- `start-stop-timer.png` — gambar referensi rangkaian.

## Ringkasan rangkaian

Diagram menggunakan input `I1` dan `I2`, blok latch `RS` (`B001`), blok
`B002`, blok timer (`B003`), dan keluaran `Q1`. `I1` berfungsi sebagai start
dan `I2` sebagai stop. Pengaturan timer yang terlihat pada diagram adalah
`05:00 s`.

## Menjalankan simulasi

1. Buka `Circuit Diagram2.lsc` menggunakan aplikasi PLC yang kompatibel.
2. Jalankan mode simulasi.
3. Uji input start (`I1`) dan stop (`I2`), lalu amati respons keluaran `Q1`
   dan blok timer.

## Diagram

![Diagram simulasi PLC Start-Stop Timer](start-stop-timer.png)
