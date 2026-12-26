# Je'icst Store: Toko Top-Up Robux Otomatis

Website top-up Robux bertema pink dan kawaii, dibuat khusus untuk klien. Prosesnya berjalan otomatis dari pemesanan, pembayaran QRIS, sampai pengiriman.

**Live:** [jeicst.store](https://jeicst.store)

> Repositori ini hanya berisi hasil kerja. Source code bersifat privat. Semua data pada screenshot adalah data contoh.

![Halaman pemesanan](screenshots/toko.png)

## Fitur

### Pembeli
- Pesan cukup dengan username, tanpa password akun
- Avatar, username, dan ID tampil langsung saat diketik
- Stok terbaru tampil di halaman pemesanan
- QRIS dengan nominal pasti dan batas waktu pembayaran
- Pembayaran terdeteksi otomatis
- Riwayat transaksi dan bukti transfer yang bisa disimpan
- Maskot interaktif yang berubah ekspresi saat ditekan
- Tampilan menyesuaikan HP, tablet, dan desktop

### Admin
- Dashboard pendapatan, pesanan, dan stok
- Kelola pesanan, paket, harga, QRIS, dan FAQ
- Mode uji coba sebelum pengiriman sungguhan
- Notifikasi dan perintah lewat bot WhatsApp
- Verifikasi 2 langkah (opsional) dan catatan aktivitas
- Unduh data pesanan dalam format CSV

## Alur

```mermaid
flowchart LR
    A[Isi username dan jumlah] --> B[Bayar lewat QRIS]
    B --> C[Pembayaran terdeteksi]
    C --> D[Robux dikirim otomatis]
    D --> E[Simpan bukti transfer]
```

## Teknologi

| Bagian | Teknologi |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, SQLite |
| Aplikasi pendeteksi pembayaran | Android (Kotlin) |
| Bot WhatsApp | Node.js |
| Server | Ubuntu VPS, systemd, Cloudflare |

## Screenshot

| Pembayaran | Versi HP |
|---|---|
| ![Halaman pembayaran](screenshots/pembayaran.png) | <img src="screenshots/toko-hp.png" alt="Halaman pemesanan di HP" width="280"> |

**Dashboard admin**

![Dashboard admin](screenshots/admin-dashboard.png)

**Daftar pesanan**

![Daftar pesanan](screenshots/admin-pesanan.png)

## Pembuat

Dibuat oleh [RhaDar12](https://github.com/RhaDar12) untuk Je'icst Store.

© 2026 RhaDar12. Seluruh hak cipta dilindungi.
