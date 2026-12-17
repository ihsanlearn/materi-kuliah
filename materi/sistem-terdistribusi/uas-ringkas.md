---
title: "Ringkasan Cepat UAS Sistem Terdistribusi"
description: "Versi singkat, mudah diingat, dan berorientasi ujian untuk seluruh kisi-kisi UAS Sistem Terdistribusi."
order: 4
date: 2026-12-17
---

# Ringkasan Cepat UAS — Sistem Terdistribusi

> **Fungsi dokumen:** ringkasan untuk mengulang konsep dengan cepat. Dokumen ini melengkapi, bukan menggantikan, [materi lengkap UAS](./uas.md). Jika baru mempelajari suatu topik, pahami penjelasan dan contoh di materi lengkap terlebih dahulu.

## Peta besar: ingat 4 pertanyaan ini

| Bab | Pertanyaan utama | Kata kunci |
|---|---|---|
| **Coordination** | Bagaimana proses bekerja sama? | Waktu, urutan, izin, leader, kesepakatan |
| **Naming** | Bagaimana resource dikenali dan ditemukan? | Nama, identitas, alamat, lookup |
| **Consistency & Replication** | Bagaimana salinan data tetap dapat dipercaya? | Replika, urutan write, sinkronisasi, konflik |
| **Fault Tolerance** | Bagaimana layanan tetap berjalan saat ada kegagalan? | Deteksi, redundansi, failover, recovery |

---

# 1. Coordination — Mengatur kerja sama proses

**Ingat:** banyak komputer bekerja sendiri-sendiri, tetapi harus bertindak selaras. Mereka tidak berbagi memori dan tidak punya jam global yang sempurna; komunikasi lewat pesan bisa terlambat dan node bisa gagal.

## 1.1 Clock Synchronization

Tujuan: menyelaraskan **waktu fisik** beberapa komputer.

- **Clock drift:** perbedaan *kecepatan/laju* clock.
- **Clock skew:** perbedaan *nilai waktu* yang ditunjukkan clock pada saat dibandingkan.
- Drift yang terus berlangsung dapat membuat skew membesar.
- **Physical clock:** jam yang berusaha menunjukkan waktu nyata (misalnya UTC).

### Tiga pendekatan yang wajib dibedakan

| Metode | Cara mengingat | Mekanisme inti |
|---|---|---|
| **Cristian** | “Minta waktu” | Client meminta timestamp ke time server; estimasi delay satu arah ≈ RTT/2 jika simetris |
| **Berkeley** | “Rata-ratakan jam” | Coordinator mengumpulkan waktu anggota, menghitung rata-rata offset, lalu mengirim koreksi |
| **NTP** | “Jaringan waktu bertingkat” | Protokol sinkronisasi jaringan dengan pertukaran timestamp, estimasi offset/delay, dan hierarki stratum |

**NTP stratum:** Stratum 0 = referensi waktu presisi; Stratum 1 = server yang terhubung langsung ke referensi; Stratum 2 dan seterusnya = tingkat yang memperoleh waktu dari tingkat di atasnya. Nomor stratum bukan jaminan mutlak akurasi.

**Jangan tertukar:** sinkronisasi clock fisik tidak otomatis memberi urutan kausal kejadian.

## 1.2 Logical Clock dan Happened-Before

Tujuan: mengetahui **urutan logis/kausal**, bukan pukul berapa kejadian terjadi.

Happened-before ditulis **a → b** (“a terjadi sebelum b”), dengan tiga aturan:

1. **Urutan lokal:** jika a lebih dulu dari b pada proses yang sama, a → b.
2. **Pesan:** send(m) → receive(m).
3. **Transitif:** jika a → b dan b → c, maka a → c.

Jika a tidak mendahului b dan b tidak mendahului a, keduanya **concurrent**. Concurrent bukan berarti harus terjadi pada milidetik yang sama; artinya tidak ada hubungan kausal yang diketahui.

### Lamport Clock

**Ingat: satu angka per proses.**

- Event lokal/send: naikkan counter sebelum memberi timestamp.
- Pesan membawa timestamp pengirim.
- Receive: **C := max(C, T_pesan) + 1**.

Properti penting:
- a → b berarti L(a) < L(b).
- Kebalikannya tidak selalu benar: L(a) < L(b) **tidak membuktikan** a → b.
- Lamport Clock tidak dapat mendeteksi concurrency hanya dari perbandingan timestamp.

### Vector Clock

**Ingat: satu vector, satu elemen per proses.**

- Event lokal/send: naikkan elemen proses sendiri.
- Send: lampirkan seluruh vector ke pesan.
- Receive: ambil maksimum setiap elemen antara vector lokal dan pesan, lalu naikkan elemen proses penerima.

Contoh receive di P2:
- Lokal = [0,1,0], pesan = [2,0,1]
- Maksimum per elemen = [2,1,1]
- Naikkan elemen P2 → **[2,2,1]**

Perbandingan vector:
- A mendahului B jika semua A[i] ≤ B[i] dan minimal satu lebih kecil.
- Jika A dan B tidak dapat dibandingkan dengan aturan itu, keduanya concurrent.

| Lamport | Vector |
|---|---|
| Satu angka | Array/vector |
| Ringan | Metadata lebih besar |
| Menjaga implikasi urutan kausal | Dapat mendeteksi concurrency |
| Timestamp kecil tidak membuktikan sebab-akibat | Perbandingan vector memberi informasi kausal lebih kuat |

## 1.3 Mutual Exclusion

Tujuan: hanya **satu proses** boleh berada di critical section untuk resource yang sama pada satu waktu.

Ingat tiga kualitas:
- **Safety:** tidak ada dua proses masuk bersamaan.
- **Liveness:** permintaan pada akhirnya mendapat kesempatan (dengan asumsi sistem terpenuhi).
- **Fairness:** tidak ada proses yang terus-menerus dirugikan.

| Algoritma | Cara mengingat | Alur ringkas | Risiko utama |
|---|---|---|---|
| **Centralized** | Satu penjaga | Request → grant → critical section → release | Coordinator gagal/bottleneck |
| **Ricart–Agrawala** | Minta izin semua | Request bertimestamp ke semua; masuk setelah semua reply | Banyak pesan; proses/pesan gagal dapat menghambat |
| **Token-based** | Token = izin | Hanya pemegang token boleh masuk; token diteruskan | Token hilang atau ganda |

Pada Ricart–Agrawala, timestamp terkecil mendapat prioritas; process ID menjadi pemecah seri.

## 1.4 Election Algorithms

Tujuan: memilih **satu coordinator/leader**.

- **Bully:** proses menghubungi proses dengan ID lebih tinggi. Proses ber-ID tertinggi yang masih aktif akhirnya menjadi coordinator.
- **Ring:** pesan election beredar sepanjang ring; ID tertinggi dalam putaran dipilih.

**Ingat:** Bully = “naik ke ID lebih tinggi”; Ring = “keliling ring”. Keduanya bergantung pada asumsi ID dan deteksi kegagalan.

## 1.5 Consensus dan Agreement

Tujuan: beberapa proses menyepakati **nilai/keputusan yang sama**.

Tiga properti:
- **Agreement:** keputusan proses yang memutuskan harus sama.
- **Validity:** nilai yang diputuskan harus memenuhi aturan validitas.
- **Termination:** proses benar pada akhirnya memutuskan, berdasarkan asumsi model.

**Election ≠ Consensus:** election memilih siapa pemimpin; consensus menyepakati nilai/keputusan.

**FLP:** deterministic consensus tidak dapat dijamin selalu selesai dalam sistem asynchronous murni dengan kemungkinan satu crash, tanpa asumsi tambahan.

**Quorum:** jumlah minimum dukungan/respons yang dibutuhkan. Untuk N replika:
- Read-write quorum beririsan jika **R + W > N**.
- Dua write quorum beririsan jika **2W > N**.
- Intersection saja belum otomatis menjamin seluruh properti konsistensi.

## 1.6 Group Communication

Komunikasi sebagai anggota sebuah kelompok proses.

- **Membership:** siapa anggota grup.
- **Join/leave:** anggota masuk/keluar.
- **Multicast:** satu pesan ke banyak anggota.
- **Reliable multicast:** jaminan pengiriman sesuai protokol.
- **FIFO order:** urutan pesan dari pengirim yang sama dipertahankan.
- **Causal order:** sebab dikirim/diproses sebelum akibat.
- **Total order:** semua anggota yang menerima pesan memprosesnya dalam urutan global yang sama.

### Jangan tertukar pada Coordination

- Physical clock = waktu nyata; logical clock = urutan logis.
- Drift = laju; skew = selisih nilai waktu.
- Mutual exclusion = izin akses; election = memilih leader; consensus = menyepakati nilai.
- Timeout = kecurigaan gagal, bukan bukti pasti crash.
- Lamport timestamp lebih kecil tidak otomatis berarti kausal.

---

# 2. Naming — Mengenali dan menemukan resource

**Ingat:** nama menyebut, identifier membedakan, address menunjukkan tempat/cara menghubungi.

## 2.1 Name, Identifier, Address

| Istilah | Pertanyaan | Contoh |
|---|---|---|
| **Name** | Disebut apa? | payment-service |
| **Identifier** | Entitas yang mana secara unik dalam scope? | UUID transaksi |
| **Address** | Di mana/cara menghubungi? | 10.0.0.8:8080 |

Identifier tidak harus mengungkap lokasi. Address dapat berubah saat resource berpindah.

## 2.2 Name Resolution dan Naming Service

- **Name resolution:** menerjemahkan nama menjadi informasi untuk menemukan/mengakses resource.
- **Naming service:** mengelola pemetaan nama ke atribut/lokasi.
- **Name space:** ruang nama dan aturan penamaannya.
- **Binding:** hubungan antara nama dan resource/informasi tentang resource.

**Contoh DNS:** client meminta record domain → resolver cek cache → jika perlu bertanya ke DNS → memperoleh record → hasil dapat di-cache sesuai TTL.

## 2.3 Flat Naming

**Flat name:** nama opaque/tidak memiliki struktur hierarki yang menunjukkan lokasi. Karena nama tidak memberi petunjuk lokasi, sistem perlu mekanisme lookup.

| Teknik | Cara mengingat | Kelebihan | Kekurangan |
|---|---|---|---|
| **Broadcasting** | Teriak ke semua node | Sederhana | Boros pesan, tidak scalable |
| **Forwarding pointers** | Ikuti alamat lama ke baru | Mendukung perpindahan | Rantai panjang/putus |
| **Home-based** | Tanya rumah asal | Referensi lokasi stabil | Home node bisa bottleneck/titik gagal |
| **DHT** | Hash key, cari lewat overlay | Lookup terdistribusi dan scalable | Perlu routing, membership, dan penanganan churn |

### DHT dan Chord

- **DHT (Distributed Hash Table):** memetakan key ke node yang bertanggung jawab.
- Hash menempatkan key/node pada ruang identifier.
- Routing table membantu meneruskan lookup tanpa menanyakan semua node.
- **Chord:** contoh DHT berbentuk ring; lookup bergerak melalui successor/finger table menuju node yang bertanggung jawab atas key.

## 2.4 Hierarchical dan Attribute-Based Naming

- **Hierarchical naming:** nama bertingkat, misalnya www.example.com atau path direktori; tiap bagian membantu navigasi namespace.
- **Attribute-based naming:** mencari resource berdasarkan sifat/atribut, misalnya “server dengan region Jakarta dan kapasitas tertentu”.

### Jangan tertukar pada Naming

- Name ≠ identifier ≠ address.
- Flat bukan berarti tidak punya mekanisme pencarian; justru perlu lookup.
- DNS adalah contoh naming hierarkis, bukan satu-satunya jenis naming service.
- Identifier yang stabil memungkinkan resource pindah tanpa mengganti identitas.

---

# 3. Consistency and Replication — Menjaga salinan data

**Ingat:** replication membuat salinan; consistency menentukan perilaku/aturan yang dilihat client ketika salinan diperbarui dan dibaca.

## 3.1 Mengapa Replication?

Manfaat:
- **Availability:** layanan tetap tersedia saat sebagian node gagal.
- **Performance:** read dapat dilayani lebih dekat/lebih cepat.
- **Scalability:** beban dapat dibagi.

Risiko: replika bisa tertinggal, write bersamaan bisa konflik, dan pemulihan bisa rumit.

## 3.2 Data-Centric Consistency Models

Urutan intuisi dari tuntutan kuat ke lebih longgar (bukan semua model selalu membentuk satu rantai total):

| Model | Ingat sebagai | Makna singkat |
|---|---|---|
| **Strict consistency** | Waktu absolut | Read selalu melihat write terakhir menurut global real-time; ideal teoretis yang sulit diwujudkan |
| **Linearizability** | Seolah satu salinan real-time | Operasi tampak atomik dalam satu urutan global yang menghormati real-time |
| **Sequential consistency** | Satu urutan global | Hasil sama dengan suatu urutan operasi yang menghormati urutan program tiap proses, tidak wajib real-time |
| **Causal consistency** | Sebab sebelum akibat | Operasi yang berhubungan kausal dilihat dalam urutan yang sama |
| **FIFO/PRAM** | Urutan per pengirim | Write dari satu proses dilihat sesuai urutan pengirimannya |
| **Eventual consistency** | Akhirnya sama | Jika update berhenti dan komunikasi pulih, replika akhirnya konvergen |

**Linearizability vs Sequential:** linearizability juga menghormati urutan real-time; sequential consistency tidak mensyaratkan itu.

## 3.3 Client-Centric Consistency

Jaminan yang berfokus pada pengalaman satu client saat berpindah replica.

| Model | Hafalan | Makna |
|---|---|---|
| **Monotonic Reads** | Baca tidak mundur | Setelah melihat versi tertentu, client tidak melihat versi lebih lama |
| **Monotonic Writes** | Tulis berurutan | Write client diproses sesuai urutannya |
| **Read Your Writes** | Lihat tulisan sendiri | Setelah write, client dapat membaca hasil write itu |
| **Writes Follow Reads** | Tulis setelah baca | Write dilakukan pada versi yang sudah dilihat/menjadi dasar read |

## 3.4 Replica Management

- **Replica placement:** menentukan di mana replika ditempatkan.
- **Permanent replica:** replika inti yang relatif tetap.
- **Server-initiated replica:** server membuat replika tambahan, misalnya untuk beban/lokasi.
- **Client-initiated replica/cache:** salinan dibuat dekat client atau proxy untuk akses lebih cepat.
- **CDN:** menempatkan konten di edge agar dekat pengguna.

## 3.5 Update Propagation

| Pilihan | Makna |
|---|---|
| **Synchronous** | Operasi menunggu acknowledgement sesuai kebijakan replikasi sebelum dianggap selesai |
| **Asynchronous** | Update disebarkan setelah operasi diakui; replica dapat tertinggal |
| **Push** | Sumber mengirim update ke replica |
| **Pull** | Replica meminta update dari sumber |

Synchronous bukan berarti semua replica di dunia selalu langsung identik; definisi acknowledgement dan jumlah replica yang ditunggu bergantung protokol.

## 3.6 Replica Consistency Protocols

- **Primary-based:** primary mengatur/menserialisasi write lalu menyebarkannya ke secondary.
- **Active replication / state machine:** semua replica memproses operasi yang sama dalam urutan yang sama; perlu state awal sama dan operasi deterministik (atau efek nondeterministik dikendalikan).
- **Quorum-based:** read/write membutuhkan sejumlah replica. Intersection membantu memastikan operasi bertemu pada replica yang sama, tetapi aturan versi dan protokol tetap diperlukan.

## 3.7 Conflict Resolution

Konflik terjadi saat update berbeda dibuat bersamaan atau pada replica yang belum menerima update lain.

Cara umum:
- memilih versi berdasarkan timestamp (mis. last-write-wins; sederhana tetapi bisa membuang update);
- merge berdasarkan aturan aplikasi;
- menyimpan beberapa versi lalu meminta resolusi;
- memakai operasi/struktur data yang dirancang untuk merge.

## 3.8 CAP Theorem

Saat **network partition** terjadi, sistem terdistribusi harus memilih trade-off antara:

- **Consistency (C):** operasi baca mendapat hasil yang konsisten/linearizable sesuai definisi CAP.
- **Availability (A):** setiap request ke node yang tidak gagal mendapat respons.
- **Partition tolerance (P):** sistem tetap beroperasi meski pesan antarbagian jaringan terputus.

Hafalan ujian: **ketika partition terjadi, CP cenderung menolak/menunda sebagian request demi konsistensi; AP tetap merespons dengan kemungkinan data sementara berbeda.**

CAP bukan berarti sistem normal hanya boleh punya dua dari tiga sifat selamanya. Trade-off C/A menjadi nyata ketika partition terjadi. CAP consistency juga jangan disamakan dengan semua consistency model lain.

## 3.9 Replication vs Caching vs Backup

| Istilah | Tujuan utama |
|---|---|
| **Replication** | Salinan untuk availability, kinerja, atau skalabilitas layanan |
| **Caching** | Salinan sementara untuk mempercepat akses |
| **Backup** | Salinan pemulihan setelah kehilangan/kerusakan data |

### Jangan tertukar pada Consistency & Replication

- Replication = membuat salinan; consistency = aturan hasil yang diamati.
- Linearizability lebih kuat dari sequential karena menghormati real-time.
- Eventual consistency bukan berarti data selalu sama saat ini; konvergen jika kondisi pemulihan terpenuhi.
- Synchronous/asynchronous berbeda dari push/pull: yang pertama soal kapan operasi diakui, yang kedua soal siapa memulai pengiriman update.
- CAP dibahas saat partition, bukan slogan “pilih dua kapan saja”.

---

# 4. Fault Tolerance — Tetap melayani saat ada kegagalan

**Ingat:** fault tolerance bukan mencegah semua kegagalan; tujuannya menjaga layanan tetap memenuhi spesifikasi atau pulih dengan benar saat komponen gagal.

## 4.1 Fault, Error, Failure

Urutan sebab-akibat:
- **Fault:** penyebab potensial masalah.
- **Error:** state internal menjadi salah akibat fault.
- **Failure:** layanan menyimpang dari perilaku yang dijanjikan.

Dependability sering dibahas melalui availability, reliability, safety, dan maintainability.

## 4.2 Failure Models dan Halting Failures

| Jenis | Hafalan |
|---|---|
| **Crash/halting** | Proses berhenti dan tidak melanjutkan operasi |
| **Fail-stop** | Crash dengan asumsi kegagalan dapat dideteksi secara benar oleh proses lain |
| **Omission** | Pesan/aksi tidak terjadi atau tidak sampai |
| **Timing** | Respons di luar batas waktu |
| **Response** | Respons salah |
| **Byzantine** | Perilaku arbitrer/berubah-ubah, termasuk mengirim informasi yang bertentangan |

**Crash vs fail-stop:** fail-stop adalah model lebih kuat karena crash diasumsikan dapat diketahui dengan benar. Dalam sistem nyata, timeout tidak otomatis membuktikan crash.

### Heartbeat

Pesan berkala untuk menunjukkan node masih aktif. Jika heartbeat tidak diterima dalam batas waktu, node dicurigai gagal (**suspected**), bukan pasti gagal.

## 4.3 Redundancy

Menyediakan komponen/sumber daya cadangan agar satu kegagalan tidak langsung menghentikan layanan.

Bentuk umum:
- hardware redundancy;
- software/process redundancy;
- data redundancy;
- network/path redundancy.

Redundansi harus disertai mekanisme deteksi, pemilihan, sinkronisasi state, dan pencegahan dua komponen aktif secara tidak sah.

## 4.4 Process Resilience

- **Process group:** beberapa proses bekerja sebagai satu kelompok layanan.
- **Flat group:** anggota relatif setara; koordinasi lebih terdistribusi.
- **Hierarchical group:** ada coordinator/leader; pengelolaan lebih terpusat tetapi leader perlu dilindungi dari kegagalan.

## 4.5 Replication for Fault Tolerance

| Metode | Cara mengingat | Trade-off |
|---|---|---|
| **Active replication** | Semua replica menjalankan operasi | Respons cepat/tahan kegagalan, tetapi butuh urutan operasi dan determinisme |
| **Passive / primary-backup** | Primary bekerja, backup mengikuti | Lebih sederhana, tetapi failover dan state backup harus dikelola |

**Failover:** mengalihkan layanan ke komponen cadangan setelah kegagalan terdeteksi dan cadangan yang sah dipilih.

## 4.6 Quorum dan Replicated Services

Quorum mensyaratkan dukungan sejumlah node sebelum operasi/keputusan dilakukan. Tujuannya menghindari keputusan sepihak dan membantu memastikan kelompok yang beroperasi memiliki irisan anggota.

Ingat syarat umum:
- R + W > N → read quorum beririsan dengan write quorum.
- 2W > N → dua write quorum beririsan.

Syarat ini perlu dipadukan dengan protokol versi, term/epoch, dan aturan pemulihan.

## 4.7 Byzantine Fault Tolerance

Byzantine failure berarti node dapat bertindak arbitrer atau mengirim informasi yang saling bertentangan. Ini lebih sulit daripada crash karena node masih dapat merespons tetapi tidak jujur/benar.

Dalam model klasik dengan N = 3f + 1, sistem BFT tertentu dapat menoleransi hingga f Byzantine faults dengan asumsi protokol dan jaringan terpenuhi. Jangan menggeneralisasi angka ini ke semua sistem tanpa melihat modelnya.

## 4.8 Recovery

- **Checkpointing:** menyimpan snapshot state secara berkala.
- **Rollback recovery:** kembali ke checkpoint yang valid lalu melanjutkan.
- **Log-based recovery:** menggunakan log operasi untuk membangun ulang state.
- **Failover recovery:** mengalihkan layanan ke replica/cadangan yang layak.

Recovery harus mempertimbangkan update yang sudah diakui, update yang belum direplikasi, dan request yang mungkin diulang client.

## 4.9 Resilience Methods — Hafalan fungsi

| Metode | Fungsi satu kalimat |
|---|---|
| **Replication** | Menyediakan salinan layanan/data |
| **Failover** | Mengalihkan ke cadangan |
| **Retry with backoff** | Mengulang kegagalan sementara dengan jeda meningkat |
| **Jitter** | Mengacak jeda retry agar client tidak menyerbu bersamaan |
| **Timeout** | Membatasi lama menunggu |
| **Circuit breaker** | Menghentikan sementara request ke dependency yang terus gagal |
| **Bulkhead** | Mengisolasi resource agar satu bagian tidak menghabiskan semuanya |
| **Graceful degradation** | Mematikan fitur noninti, menjaga fungsi utama |
| **Health check** | Memeriksa kondisi komponen |
| **Idempotency** | Retry tidak menggandakan efek operasi |
| **Deduplication** | Mengenali dan menahan request/event duplikat |
| **Quorum** | Meminta dukungan minimum sejumlah node |
| **Checkpointing** | Menyimpan state untuk pemulihan |

### Circuit Breaker: 3 state

1. **Closed:** request normal diteruskan.
2. **Open:** request langsung ditolak/gagal cepat selama masa cooldown.
3. **Half-open:** beberapa request percobaan diizinkan untuk mengecek apakah dependency pulih.

### Health check: jangan tertukar

- **Liveness:** proses masih hidup?
- **Readiness:** siap menerima traffic?
- **Startup:** sudah selesai memulai layanan?

### Idempotency dan timeout

Timeout tidak berarti operasi di server batal. Server mungkin sudah memproses operasi tetapi response hilang. Retry tanpa idempotency key dapat menggandakan efek, misalnya pembayaran dua kali.

## 4.10 Split-Brain

**Split-brain:** dua node/kelompok sama-sama merasa menjadi primary/leader yang sah.

Penyebab umum: network partition dan mekanisme leadership/failure detection yang tidak aman.

Dampak: dua pihak menerima write, data bercabang, konflik, dan kehilangan update.

Mitigasi:
- quorum;
- term/epoch;
- fencing token;
- lease dengan asumsi waktu yang jelas;
- mencegah primary lama menulis setelah kehilangan kepemimpinan.

### Jangan tertukar pada Fault Tolerance

- Fault = penyebab; error = state salah; failure = layanan gagal.
- Timeout/heartbeat = indikasi, bukan bukti crash.
- Backup saja tidak cukup: perlu replikasi state, failover, fencing, dan recovery.
- Active = semua replica memproses; passive = primary memproses, backup mengikuti.
- Retry tanpa idempotency dapat menggandakan efek.
- Split-brain = lebih dari satu pihak mengira dirinya leader.

---

# 5. Hafalan kilat sebelum ujian

## Pasangan yang sering tertukar

| Jangan tertukar | Pembeda super singkat |
|---|---|
| Drift vs skew | Laju vs selisih waktu |
| Physical vs logical clock | Waktu nyata vs urutan kejadian |
| Lamport vs Vector | Satu angka vs vector; Vector bisa deteksi concurrency |
| Mutual exclusion vs election | Izin akses vs pilih leader |
| Election vs consensus | Pilih pemimpin vs sepakati nilai |
| Name vs identifier vs address | Sebutan vs identitas vs lokasi |
| Flat vs hierarchical | Opaque vs bertingkat |
| Linearizability vs sequential | Real-time dihormati vs urutan program |
| Causal vs eventual | Sebab-akibat vs akhirnya konvergen |
| Sync vs async replication | Kapan write diakui |
| Push vs pull | Siapa memulai update |
| Replication vs cache vs backup | Salinan layanan vs percepatan vs pemulihan |
| Crash vs fail-stop | Berhenti vs berhenti dan terdeteksi benar dalam model |
| Active vs passive replication | Semua bekerja vs primary dan backup |
| Liveness vs readiness | Hidup vs siap menerima traffic |
| Timeout vs failure | Batas tunggu terlewati vs layanan benar-benar gagal |

## Rumus dan aturan yang perlu diingat

1. **Cristian:** estimasi one-way delay ≈ RTT/2 (asumsi simetris).
2. **Happened-before:** urutan lokal + send→receive + transitif.
3. **Lamport receive:** C := max(C, T_pesan) + 1.
4. **Vector receive:** max per elemen, lalu increment elemen penerima.
5. **Vector kausal:** A < B jika semua komponen A ≤ B dan minimal satu <.
6. **Quorum read-write intersection:** R + W > N.
7. **Write-write intersection:** 2W > N.
8. **BFT klasik:** N = 3f + 1 untuk menoleransi f Byzantine faults pada model/protokol yang sesuai.

## Template jawaban soal uraian

Jawab dengan 4 langkah agar ringkas tetapi lengkap:

1. **Definisi:** konsep ini apa?
2. **Tujuan:** masalah apa yang diselesaikan?
3. **Cara kerja:** sebutkan urutan mekanisme utama.
4. **Contoh/trade-off:** berikan satu contoh dan satu kelebihan atau risiko.

## Cara menggunakan ringkasan ini

- **Sebelum belajar:** baca peta 4 bab untuk mengetahui gambaran besar.
- **Sesudah satu modul:** baca bagian bab terkait dan coba jelaskan ulang tanpa melihat.
- **Menjelang ujian:** fokus pada tabel “jangan tertukar”, rumus, dan latihan soal.
- Jika belum bisa menjelaskan mekanisme atau mengerjakan hitungan, kembali ke [materi lengkap UAS](./uas.md).

> **Prinsip akhir:** hafalkan kata kuncinya, tetapi pahami alasan dan alurnya. Soal uraian dan studi kasus menguji kemampuan menghubungkan konsep, bukan sekadar menyebut definisi.
