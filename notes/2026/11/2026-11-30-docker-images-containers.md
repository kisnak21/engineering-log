---
date: "2026-11-30"
track: "homelab"
topic: "docker-images-containers"
cycle: 3
generated: true
reviewed: false
review_status: "pending"
generator: "curriculum-fallback"
model: "none"
evidence_count: 0
---

# Daily Study Brief: Docker image dan container

> Draf ini dibuat otomatis dari kurikulum dan aktivitas GitHub publik. Status pending berarti isinya belum dikonfirmasi sebagai pengalaman belajar pribadi.

## Fokus

Perbedaan image dan container membantu memahami proses build, runtime, pembaruan, serta penyimpanan data aplikasi. Ini putaran ke-3; cari perbedaan dari pemahaman pada putaran sebelumnya.

## Konsep inti

### Immutable image

Image berisi layer aplikasi yang digunakan sebagai template untuk membuat container.

### Container lifecycle

Container dapat dibuat, dijalankan, dihentikan, dan dihapus tanpa mengubah image asalnya.

## Latihan

1. Jalankan image ringan lalu periksa container yang terbentuk.

2. Bandingkan daftar image dengan daftar container.

3. Hapus container latihan dan pastikan image masih tersedia.

## Aktivitas GitHub publik

Tidak ada aktivitas publik GitHub yang terdeteksi pada tanggal ini. Aktivitas privat atau aktivitas di luar GitHub tidak disimpulkan.

## Pertanyaan review

- [ ] Apa perbedaan image dan container?
- [ ] Mengapa data penting tidak sebaiknya hanya disimpan pada writable layer container?

## Langkah berikutnya

Catat jawaban review dan satu hal yang masih belum jelas sebelum melanjutkan topik berikutnya.

## Referensi

- [Docker container concepts](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/)

## Review manual

Setelah membaca atau mencoba latihan, ubah metadata `reviewed` menjadi `true`, ubah `review_status` menjadi `approved`, lalu koreksi bagian yang tidak sesuai.
