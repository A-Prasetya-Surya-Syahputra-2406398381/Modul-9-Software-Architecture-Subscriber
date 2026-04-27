# Reflection

1. What is amqp
Amqp adalah protokol standar terbuka untuk mengirim pesan antar aplikasi atau microservices.

2. What does it mean? guest:guest@localhost:5672 , what is the first guest, and what is the second guest, and what is localhost:5672 is for?

- `amqp://`: memberitahu sistem bahwa kita kaan berkomunikasi menggunakan protokol AMQP.
- `guest (first)`: Nama pengguna untuk masuk ke server RabbitMQ
- `guest (second)`: Kata sandi untuk pengguna tersebut
- `@ (separator)`: Pemisah antara kredensial (user:pass) dengan alamat server
- `localhost:5672`: Lokasi server RabbitMQ berada untuk mendengarkan koneksi AMQP di komputer sendiri.

# RABBITMQ SCREENSHOTS

![alt text](image.png)

## Explanation

1. Lonjakan antrean berkurang lebih cepat karena kita memiliki lebih dari satu Subscriber yang bekerja secara paralel pada antrean yang sama. RabbitMQ menggunakan mekanisme Round-Robin untuk membagi beban pesan.

Jika ada 1 subscriber, dia harus memproses 5 pesan sendirian (dengan delay thread::sleep 1 detik per pesan). Total waktu: ~5 detik.

Jika ada 3 subscriber, pesan akan dibagi (misal: Sub1 dapat 2 pesan, Sub2 dapat 2 pesan, Sub3 dapat 1 pesan). Karena mereka bekerja bersamaan, total waktu proses menyusut drastis menjadi hanya ~2 detik.

2. Apa yang bisa diperbaiki dari kode Publisher & Subscriber?

Subscriber (Efficiency): Saat ini handler menggunakan thread::sleep. Dalam aplikasi nyata, ini memblokir thread. Sebaiknya gunakan tokio::time::sleep agar bersifat asinkron dan tidak memakan resource CPU secara sia-sia.

Publisher (Robustness): Publisher saat ini langsung menutup koneksi setelah mengirim. Untuk pengiriman masif, sebaiknya menggunakan connection pooling agar tidak membebani broker dengan proses handshake berulang kali.