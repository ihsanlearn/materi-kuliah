---
title: "Kunci Ingatan UAS Sistem Terdistribusi"
description: "Pemicu ingatan super singkat untuk mengingat kembali penjelasan setiap topik UAS."
order: 4
date: 2026-12-17
---

# Kunci Ingatan UAS — Sistem Terdistribusi

> **Cara pakai:** baca kata kuncinya, berhenti, lalu jelaskan sendiri dengan bahasamu. Ini bukan rangkuman penjelasan—hanya pemantik ingatan. Kalau lupa, buka [materi lengkap](./uas.md).

## 1. Coordination
*Bagaimana proses-proses berbeda bisa bekerja sama?*

| Topik | Key yang perlu diingat |
|---|---|
| Coordination | Banyak node, tanpa shared memory, komunikasi lewat message. |
| Clock drift vs skew | **Drift = beda laju** · **Skew = beda waktu** |
| Physical clock | Waktu nyata / wall-clock. |
| Cristian | Client tanya server waktu · RTT/2. |
| Berkeley | Coordinator kumpulkan waktu · rata-rata offset · kirim koreksi. |
| NTP | Sinkronisasi waktu jaringan · stratum. |
| Happened-before | **Lokal → send/receive → transitif**. |
| Concurrent events | Tidak ada hubungan kausal dua arah. |
| Lamport clock | **Satu angka** · receive = max(local, pesan) + 1. |
| Vector clock | **Satu counter per proses** · max tiap elemen + increment penerima. |
| Lamport vs Vector | Lamport urutkan; Vector bisa tunjukkan concurrent. |
| Mutual exclusion | Satu proses di critical section. |
| Safety / Liveness / Fairness | Tidak bersamaan / akhirnya jalan / tidak dianaktirikan. |
| Centralized | Satu coordinator memberi izin. |
| Ricart–Agrawala | Request ke semua · tunggu semua reply · timestamp prioritas. |
| Token-based | Pemegang token = pemegang izin. |
| Bully election | ID tertinggi yang hidup jadi leader. |
| Ring election | Pesan keliling ring · pilih ID tertinggi. |
| Consensus | **Agreement · Validity · Termination**. |
| Election vs consensus | Pilih leader vs sepakati nilai. |
| FLP | Async + kemungkinan crash: termination deterministic tak bisa dijamin tanpa asumsi tambahan. |
| Quorum | **R + W > N** · **2W > N** (irisan). |
| Group communication | Membership · multicast · reliable delivery. |
| Message ordering | FIFO = per pengirim · Causal = sebab-akibat · Total = urutan global. |

## 2. Naming
*Bagaimana resource diberi nama dan ditemukan?*

| Topik | Key yang perlu diingat |
|---|---|
| Name | Sebutan resource. |
| Identifier | Identitas unik dalam scope. |
| Address | Lokasi / cara menghubungi. |
| Name resolution | Nama → informasi lokasi/alamat. |
| Naming service | Layanan pemetaan nama dan atribut. |
| Namespace | Ruang dan aturan nama. |
| Binding | Hubungan nama dengan resource. |
| Flat vs hierarchical | Opaque/tanpa struktur vs bertingkat. |
| Broadcasting | Tanya semua node. |
| Forwarding pointers | Ikuti petunjuk dari lokasi lama. |
| Home-based | Tanya node rumah/origin. |
| DHT | Hash key → node pemilik. |
| Chord | DHT berbentuk ring · successor/finger table. |
| Hierarchical naming | Telusuri level nama, seperti DNS/path. |
| Attribute-based | Cari berdasarkan sifat/kriteria. |
| DNS | Resolver · cache · hierarchy · TTL · record. |

## 3. Consistency and Replication
*Bagaimana banyak salinan data tetap masuk akal?*

| Topik | Key yang perlu diingat |
|---|---|
| Replication | Banyak salinan · availability · performance · scalability. |
| Risiko replication | Replica tertinggal · concurrent writes · conflict. |
| Strict consistency | Selalu nilai write terakhir menurut waktu global ideal. |
| Linearizability | Seolah satu salinan · **menghormati real-time**. |
| Sequential consistency | Satu urutan global · **menghormati urutan program**, bukan wajib real-time. |
| Causal consistency | Sebab terlihat sebelum akibat. |
| FIFO / PRAM | Urutan write dari satu proses dipertahankan. |
| Eventual consistency | Jika update berhenti, replica akhirnya konvergen. |
| Monotonic Reads | Tidak membaca versi yang makin mundur. |
| Monotonic Writes | Write sendiri tetap berurutan. |
| Read Your Writes | Bisa melihat write sendiri. |
| Writes Follow Reads | Write mengikuti versi yang sudah dibaca. |
| Replica placement | Tentukan lokasi salinan. |
| CDN | Konten disalin ke edge dekat pengguna. |
| Synchronous vs asynchronous | Menunggu acknowledgement vs update menyusul. |
| Push vs pull | Sumber mengirim vs replica meminta. |
| Primary-based | Primary mengatur write. |
| Active / state machine | Semua replica jalankan operasi dalam urutan sama. |
| Quorum-based | Read/write perlu sejumlah replica. |
| Conflict resolution | Pilih versi · merge · simpan versi · aturan aplikasi. |
| CAP | Saat **partition**: konsistensi atau tetap merespons. |
| CP vs AP | CP dapat menolak/menunda · AP tetap jawab, data bisa berbeda sementara. |
| Replication / cache / backup | Ketersediaan · kecepatan · pemulihan. |

## 4. Fault Tolerance
*Bagaimana sistem bertahan dan pulih dari kegagalan?*

| Topik | Key yang perlu diingat |
|---|---|
| Fault → Error → Failure | Penyebab → state salah → layanan menyimpang. |
| Dependability | Availability · reliability · safety · maintainability. |
| Crash / halting | Proses berhenti. |
| Fail-stop | Crash yang diasumsikan dapat dideteksi dengan benar. |
| Omission | Pesan/aksi hilang. |
| Timing | Terlambat / di luar batas waktu. |
| Response | Jawaban salah. |
| Byzantine | Perilaku arbitrer / saling bertentangan. |
| Failure detection | Timeout = suspicion, bukan bukti crash. |
| Heartbeat | Sinyal hidup berkala. |
| Redundancy | Sediakan cadangan. |
| Process group | Beberapa proses = satu layanan. |
| Flat vs hierarchical group | Setara vs ada coordinator. |
| Active replication | Semua replica memproses. |
| Passive / primary-backup | Primary bekerja · backup mengikuti. |
| Failover | Pindah ke cadangan. |
| Quorum | Dukungan minimum · pastikan irisan. |
| Byzantine tolerance | Model klasik: **N = 3f + 1**. |
| Checkpoint | Simpan snapshot state. |
| Rollback recovery | Kembali ke checkpoint. |
| Log-based recovery | Bangun ulang dari log. |
| Retry + backoff | Coba lagi dengan jeda meningkat. |
| Jitter | Acak jeda retry. |
| Circuit breaker | Closed · Open · Half-open. |
| Timeout | Batas waktu tunggu. |
| Bulkhead | Isolasi resource. |
| Graceful degradation | Matikan fitur noninti, jaga inti. |
| Health check | Liveness = hidup · Readiness = siap · Startup = mulai selesai. |
| Idempotency | Retry tidak menggandakan efek. |
| Deduplication | Tolak proses event/request duplikat. |
| Split-brain | Dua node merasa primary. |
| Split-brain prevention | Quorum · epoch/term · fencing token. |

---

## Rumus / aturan pemicu

- **Lamport receive:** `max(clock lokal, timestamp pesan) + 1`
- **Vector receive:** `max per elemen → increment elemen penerima`
- **Vector causal order:** semua komponen ≤ dan minimal satu <.
- **Cristian:** estimasi one-way delay ≈ RTT/2 (jika simetris).
- **Read-write quorum:** `R + W > N`.
- **Write-write quorum:** `2W > N`.
- **BFT klasik:** `N = 3f + 1`.

## Pasangan yang wajib langsung teringat

- Drift / skew → **laju / nilai waktu**.
- Physical / logical clock → **waktu nyata / urutan kausal**.
- Lamport / Vector → **angka / vector**.
- Mutual exclusion / election / consensus → **izin / pemimpin / kesepakatan**.
- Name / identifier / address → **sebutan / identitas / lokasi**.
- Linearizability / sequential → **real-time / urutan program**.
- Sync / async → **waktu acknowledgement**.
- Push / pull → **siapa memulai update**.
- Crash / fail-stop → **berhenti / berhenti dan terdeteksi dalam model**.
- Active / passive → **semua bekerja / primary dan backup**.
- Liveness / readiness → **hidup / siap menerima traffic**.
- Timeout / failure → **batas tunggu / kegagalan layanan**.

**Tes diri:** tutup kolom key, baca nama topiknya, lalu jelaskan konsep, cara kerja, dan satu trade-off dengan kata-katamu sendiri. Jika macet, buka [materi lengkap](./uas.md).
