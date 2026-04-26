# Reflection

1. What is amqp
Amqp adalah protokol standar terbuka untuk mengirim pesan antar aplikasi atau microservices.

2. What does it mean? guest:guest@localhost:5672 , what is the first guest, and what is the second guest, and what is localhost:5672 is for?

- `amqp://`: memberitahu sistem bahwa kita kaan berkomunikasi menggunakan protokol AMQP.
- `guest (first)`: Nama pengguna untuk masuk ke server RabbitMQ
- `guest (second)`: Kata sandi untuk pengguna tersebut
- `@ (separator)`: Pemisah antara kredensial (user:pass) dengan alamat server
- `localhost:5672`: Lokasi server RabbitMQ berada untuk mendengarkan koneksi AMQP di komputer sendiri.