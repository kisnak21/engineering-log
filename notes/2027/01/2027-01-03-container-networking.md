---
date: "2027-01-03"
track: "homelab"
topic: "container-networking"
cycle: 4
generated: true
reviewed: false
review_status: "pending"
generator: "curriculum-fallback"
model: "none"
evidence_count: 0
---

# Daily Study Brief: Docker network dan komunikasi service

> Draf ini dibuat otomatis dari kurikulum dan aktivitas GitHub publik. Status pending berarti isinya belum dikonfirmasi sebagai pengalaman belajar pribadi.

## Fokus

Network yang terpisah membantu service saling menemukan sekaligus membatasi port yang perlu diekspos ke host. Ini putaran ke-4; cari perbedaan dari pemahaman pada putaran sebelumnya.

## Konsep inti

### Service discovery

Container pada network Compose yang sama dapat menggunakan nama service sebagai hostname.

### Published port

Port hanya perlu dipublikasikan ketika koneksi harus datang dari luar network container.

## Latihan

1. Buat dua service pada network Compose yang sama.

2. Uji komunikasi menggunakan nama service.

3. Identifikasi port yang dapat tetap internal dan tidak perlu dipublikasikan.

## Aktivitas GitHub publik

Tidak ada aktivitas publik GitHub yang terdeteksi pada tanggal ini. Aktivitas privat atau aktivitas di luar GitHub tidak disimpulkan.

## Pertanyaan review

- [ ] Apa beda expose dan publish port?
- [ ] Mengapa database sering tidak perlu dipublikasikan ke seluruh jaringan?

## Langkah berikutnya

Catat jawaban review dan satu hal yang masih belum jelas sebelum melanjutkan topik berikutnya.

## Referensi

- [Docker networking overview](https://docs.docker.com/engine/network/)

## Review manual

Setelah membaca atau mencoba latihan, ubah metadata `reviewed` menjadi `true`, ubah `review_status` menjadi `approved`, lalu koreksi bagian yang tidak sesuai.
