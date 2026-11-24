---
date: "2026-11-24"
track: "homelab"
topic: "linux-users-permissions"
cycle: 3
generated: true
reviewed: false
review_status: "pending"
generator: "curriculum-fallback"
model: "none"
evidence_count: 0
---

# Daily Study Brief: User, group, dan permission Linux

> Draf ini dibuat otomatis dari kurikulum dan aktivitas GitHub publik. Status pending berarti isinya belum dikonfirmasi sebagai pengalaman belajar pribadi.

## Fokus

Permission yang tepat membatasi dampak kesalahan dan mencegah service memperoleh akses lebih luas dari kebutuhannya. Ini putaran ke-3; cari perbedaan dari pemahaman pada putaran sebelumnya.

## Konsep inti

### Owner, group, other

Setiap berkas memiliki pemilik dan grup, lalu permission dibagi untuk pemilik, grup, dan pengguna lain.

### Least privilege

Service sebaiknya berjalan dengan hak minimum yang cukup untuk menyelesaikan tugasnya.

## Latihan

1. Periksa owner dan permission beberapa berkas dengan ls -l.

2. Buat berkas latihan lalu ubah permission baca dan tulisnya.

3. Jelaskan risiko menjalankan aplikasi biasa sebagai root.

## Aktivitas GitHub publik

Tidak ada aktivitas publik GitHub yang terdeteksi pada tanggal ini. Aktivitas privat atau aktivitas di luar GitHub tidak disimpulkan.

## Pertanyaan review

- [ ] Apa perbedaan chmod dan chown?
- [ ] Mengapa permission 777 jarang menjadi solusi yang tepat?

## Langkah berikutnya

Catat jawaban review dan satu hal yang masih belum jelas sebelum melanjutkan topik berikutnya.

## Referensi

- [GNU Coreutils chmod](https://www.gnu.org/software/coreutils/manual/html_node/chmod-invocation.html)

## Review manual

Setelah membaca atau mencoba latihan, ubah metadata `reviewed` menjadi `true`, ubah `review_status` menjadi `approved`, lalu koreksi bagian yang tidak sesuai.
