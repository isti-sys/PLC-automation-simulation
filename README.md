# PLC Automation Simulation

Kumpulan project simulasi PLC & Automation yang saya buat selama belajar dan magang di bidang otomasi industri.

Fokus utama: **Logika kontrol, Timer, Latching, dan Sequencing** menggunakan Siemens LOGO! Soft Comfort.

## 🛠️ Tools yang Dipakai

- Siemens LOGO! Soft Comfort V8.4
- Siemens LOGO! 8 (Simulasi)
- GitHub untuk dokumentasi project

## 📁 Daftar Project

| No | Project | Deskripsi | Folder |
| --- | --- | --- | --- |
| 1 | **Start-Stop Timer** | Motor start/stop pakai tombol I1/I2 + timer On-Delay, lampu mati otomatis setelah 5 detik | [Start-Stop-Timer](./Start-Stop-Timer) |
| 2 | **Traffic Light** | Lampu lalu lintas 3 warna, Merah 5s -> Kuning 2s -> Hijau 5s, berulang otomatis | [Traffic Light](./Traffic%20Light) |

> Project akan terus ditambah. Next: Star-Delta Starter, Conveyor, dan Palletizing.

## ▶️ Cara Menjalankan Simulasi

1. Buka file `.lsc` 
2. Buka di **LOGO! Soft Comfort V8.4**
3. Tekan **Ctrl + F3** untuk mode simulasi
4. Klik **I1** untuk Start, **I2** untuk Stop
5. Perhatikan output Q1, Q2, Q3

## 🎯 Yang Saya Pelajari

- Konsep **RS (Latching Relay)** - Set & Reset
- Konsep **On-Delay Timer**
- Trik menghindari error feedback loop dengan melewatkan sinyal lewat Output (Q)
- Sequencing antar state: Merah -> Kuning -> Hijau -> Kembali ke Merah
- Dokumentasi project teknik di GitHub

## 👤 Author

**isti-sys**
- Fokus: PLC, HMI, Robotik

---
*Repo ini dibuat untuk portofolio & dokumentasi belajar. Semua program dibuat dari nol dan diuji lewat simulasi.*
