# Traffic Light - LOGO! Soft Comfort V8.4

## Deskripsi
Simulasi traffic light 3 lampu menggunakan Siemens LOGO! 8.

## Urutan Kerja
- Merah (Q1) nyala 5 detik
- Kuning (Q3) nyala 2 detik
- Hijau (Q2) nyala 5 detik
- Kembali ke Merah, berulang

## Input / Output
- I1: Start
- I2: Stop
- Q1: Lampu Merah
- Q2: Lampu Hijau
- Q3: Lampu Kuning

## Blok yang Digunakan
- 3x RS (Latching Relay)
- 3x On-Delay Timer
- 1x OR (untuk Stop)

## Cara Simulasi
1. Buka di LOGO! Soft Comfort V8.4
2. Tekan Ctrl + F3
3. Klik I1, klik I1 lagi untuk melepas
4. Perhatikan Q1 -> Q3 -> Q2 menyala bergantian
