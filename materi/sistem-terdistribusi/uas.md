---
title: "Persiapan UAS Sistem Terdistribusi"
description: "Panduan lengkap UAS berdasarkan kisi-kisi: Coordination, Naming, Consistency and Replication, serta Fault Tolerance."
order: 3
date: 2026-12-17
---

# Persiapan UAS — Sistem Terdistribusi

Materi ini disusun mengikuti empat kelompok topik pada kisi-kisi UAS. Setiap bab menjelaskan konsep, alasan konsep dibutuhkan, mekanisme kerja, contoh, trade-off, dan hal yang perlu mampu dijelaskan saat ujian.

> **Catatan cakupan:** daftar pada gambar kisi-kisi hanya menyebut nama topik dan beberapa subtopik. Penjabaran di bawah melengkapi topik tersebut menggunakan konsep standar dalam literatur sistem terdistribusi. Istilah atau algoritma yang ditekankan dosen dapat berbeda; cocokkan kembali dengan slide perkuliahan.

## Peta Materi

1. [Coordination](#1-coordination)
2. [Naming](#2-naming)
3. [Consistency and Replication](#3-consistency-and-replication)
4. [Fault Tolerance](#4-fault-tolerance)
5. [Ringkasan Perbandingan](#5-ringkasan-perbandingan)
6. [Latihan UAS](#6-latihan-uas)
7. [Strategi Belajar](#7-strategi-belajar)

---

# 1. Coordination

## 1.1 Mengapa koordinasi dibutuhkan?

**Coordination (koordinasi)** adalah mekanisme yang memungkinkan beberapa proses atau node dalam sistem terdistribusi bekerja sama, menyelaraskan tindakan, dan mengambil keputusan bersama.

Pada sistem terdistribusi, setiap proses dapat:
- berjalan pada mesin berbeda;
- memiliki memori lokal yang tidak dibagikan secara langsung;
- menerima pesan dengan keterlambatan yang tidak pasti;
- memiliki pandangan waktu yang berbeda;
- mengalami crash atau terputus dari jaringan sementara proses lain tetap berjalan.

Karena tidak ada memori bersama dan jam global sempurna, proses harus berkoordinasi melalui pertukaran pesan.

### Contoh kebutuhan koordinasi

1. **Mutual exclusion:** dua pengguna tidak boleh mengubah satu rekening atau satu stok terakhir secara bersamaan tanpa pengaturan.
2. **Election:** node perlu memilih satu coordinator atau leader.
3. **Event ordering:** layanan perlu mengetahui hubungan urutan kejadian.
4. **Group membership:** node perlu mengetahui anggota kelompok yang aktif.
5. **Distributed agreement:** beberapa node perlu menyepakati nilai atau keputusan.
6. **Resource allocation:** beberapa proses bersaing memperoleh resource terbatas.

Koordinasi penting karena tindakan yang aman pada satu komputer belum tentu aman ketika beberapa komputer bertindak secara bersamaan.

## 1.2 Clock Synchronization

Setiap komputer memiliki clock lokal. Clock lokal tidak selalu menunjukkan waktu yang sama karena perbedaan waktu mulai, drift, dan karakteristik perangkat keras.

### Clock drift dan clock skew

- **Clock drift:** perbedaan laju berjalannya clock dibanding waktu ideal atau clock lain.
- **Clock skew:** perbedaan nilai waktu yang ditunjukkan dua clock pada saat yang dibandingkan.

Misalnya, dua server sama-sama disetel pukul 10.00, tetapi beberapa waktu kemudian server A menunjukkan 10.05.00 dan server B menunjukkan 10.05.03. Perbedaan tersebut dapat memengaruhi log, timeout, dan penentuan urutan kejadian.

### Physical clock

Physical clock berusaha mendekati waktu nyata (wall-clock time). Sinkronisasi dilakukan dengan membandingkan clock lokal terhadap sumber waktu lain.

**Network Time Protocol (NTP)** digunakan untuk sinkronisasi waktu melalui jaringan. NTP memperhitungkan estimasi delay dan offset, serta dapat menggunakan hierarki server waktu.

Keterbatasan:
- delay jaringan tidak selalu simetris;
- waktu tempuh pesan berubah-ubah;
- sumber waktu bisa gagal atau tidak akurat;
- sinkronisasi tidak menjadikan semua clock identik secara sempurna.

### Cristian's Algorithm

Algoritma Cristian menyinkronkan clock client menggunakan time server.

Alur:
1. Client mengirim request waktu ke time server.
2. Server mengirim timestamp waktu saat response dibuat.
3. Client mengukur round-trip time (RTT).
4. Client memperkirakan waktu saat ini dengan menambahkan estimasi one-way delay ke timestamp server.
5. Client menyesuaikan clock lokal secara bertahap atau sesuai kebijakan.

Jika delay diasumsikan simetris, estimasi one-way delay kira-kira RTT/2. Asumsi ini tidak selalu benar, sehingga hasilnya merupakan estimasi, bukan waktu absolut sempurna.

### Berkeley Algorithm

Berkeley Algorithm cocok ketika kelompok mesin ingin menyamakan waktu relatif satu sama lain tanpa mengandalkan satu sumber UTC sebagai acuan utama.

Alur:
1. Coordinator menanyakan waktu kepada anggota.
2. Coordinator menghitung offset masing-masing clock terhadap waktunya.
3. Nilai yang terlalu menyimpang dapat diabaikan.
4. Coordinator menghitung rata-rata offset.
5. Coordinator mengirim penyesuaian kepada setiap anggota.
6. Anggota menyesuaikan clock lokalnya.

Perbedaan utama:
- Cristian: client meminta waktu dari time server.
- Berkeley: coordinator mengumpulkan waktu anggota dan mengirim koreksi relatif.

## 1.3 Logical Clock

Physical clock menjawab perkiraan "jam berapa?". Logical clock membantu menjawab "kejadian mana yang terjadi lebih dahulu menurut hubungan kausal?".

Dalam sistem terdistribusi, timestamp fisik saja tidak cukup untuk menentukan urutan sebab-akibat karena clock dapat berbeda dan pesan mengalami delay.

### Happened-before relation

Notasi: (a \rightarrow b), dibaca "a happened before b".

Aturannya:
1. Jika a dan b terjadi pada proses yang sama dan a terjadi lebih dahulu, maka (a \rightarrow b).
2. Jika a adalah pengiriman pesan dan b adalah penerimaan pesan tersebut, maka (a \rightarrow b).
3. Relasi ini transitif: jika (a \rightarrow b) dan (b \rightarrow c), maka (a \rightarrow c).

Jika dua kejadian tidak memenuhi hubungan happened-before satu sama lain, keduanya disebut **concurrent events**.

### Lamport Clock

Setiap proses menyimpan counter logis.

Aturan:
1. Sebelum setiap kejadian lokal, proses menaikkan counter.
2. Saat mengirim pesan, timestamp Lamport disertakan.
3. Saat menerima pesan dengan timestamp (T_m), penerima memperbarui counter menjadi:
   (C := \max(C, T_m) + 1).
4. Kejadian lokal berikutnya menaikkan counter sesuai aturan.

Properti penting:
- Jika (a \rightarrow b), maka (L(a) < L(b)).
- Kebalikannya tidak selalu benar. (L(a) < L(b)) tidak membuktikan bahwa a menyebabkan b.

Untuk membuat urutan total, timestamp dapat dipasangkan dengan process ID sebagai tie-breaker, misalnya ((L(a), processID)).

### Vector Clock

Vector clock menyimpan vector counter, satu elemen untuk setiap proses yang diketahui.

Pada proses Pi:
- kejadian lokal: naikkan elemen milik Pi;
- pengiriman pesan: sertakan vector clock;
- penerimaan: ambil maksimum setiap elemen antara vector lokal dan vector pesan, lalu naikkan elemen milik proses penerima.

Vector clock dapat membedakan hubungan kausal dan kejadian concurrent:
- (V(a) < V(b)) jika setiap komponen V(a) tidak lebih besar dari V(b), dan setidaknya satu komponen lebih kecil. Ini menunjukkan a mendahului b.
- Jika dua vector tidak dapat dibandingkan dengan aturan tersebut, kejadian terkait bersifat concurrent.

Perbandingan:
| Lamport Clock | Vector Clock |
|---|---|
| Satu counter per proses | Vector counter per proses |
| Lebih hemat metadata | Metadata lebih besar |
| Menjamin urutan timestamp untuk happened-before | Dapat mendeteksi concurrency |
| Tidak dapat memastikan kausalitas hanya dari perbandingan timestamp | Memberi informasi kausalitas lebih kuat |

## 1.4 Mutual Exclusion

**Distributed mutual exclusion** memastikan hanya satu proses pada satu waktu yang memasuki critical section untuk resource tertentu.

Critical section adalah bagian program yang mengakses atau mengubah resource bersama, misalnya saldo rekening, stok produk, atau file bersama.

Tujuan algoritma mutual exclusion:
- **Safety:** tidak ada dua proses berada di critical section yang sama secara bersamaan.
- **Liveness:** permintaan yang valid pada akhirnya memperoleh kesempatan, dengan asumsi sistem dan komunikasi memenuhi kondisi algoritma.
- **Fairness:** permintaan tidak terus-menerus didahului secara tidak adil oleh proses lain.
- **No deadlock:** sistem tidak berhenti selamanya karena proses saling menunggu.
- **No starvation:** proses tertentu tidak diabaikan tanpa batas.

### Centralized algorithm

Satu coordinator mengelola izin masuk critical section.

Alur:
1. Proses mengirim request kepada coordinator.
2. Jika resource bebas, coordinator mengirim grant.
3. Proses memasuki critical section.
4. Setelah selesai, proses mengirim release.
5. Coordinator memberikan izin kepada proses berikutnya.

Kelebihan:
- sederhana;
- jumlah pesan relatif sedikit;
- keputusan terpusat dan mudah dipahami.

Kekurangan:
- coordinator menjadi single point of failure;
- coordinator dapat menjadi bottleneck;
- perlu mekanisme memilih coordinator pengganti jika gagal.

### Distributed permission-based algorithm (Ricart–Agrawala)

Setiap proses mengirim request kepada semua proses lain. Timestamp Lamport dan process ID digunakan untuk mengurutkan prioritas request.

Alur:
1. Proses yang ingin masuk critical section menaikkan logical clock.
2. Proses mengirim pesan REQUEST(timestamp, process ID) ke semua proses.
3. Penerima mengirim REPLY jika tidak sedang memakai critical section dan tidak memiliki request dengan prioritas lebih tinggi.
4. Jika penerima sedang di critical section atau request-nya berprioritas lebih tinggi, REPLY ditunda.
5. Peminta masuk critical section setelah menerima REPLY dari semua proses lain.
6. Setelah keluar, proses mengirim REPLY yang sebelumnya ditunda.

Prioritas dibandingkan secara leksikografis: timestamp lebih kecil menang; jika sama, process ID menjadi tie-breaker.

Kelebihan:
- tidak membutuhkan coordinator tetap;
- urutan permintaan dapat ditentukan dengan timestamp.

Kekurangan:
- jumlah pesan meningkat seiring jumlah proses;
- satu proses gagal atau pesan tidak sampai dapat menghambat proses lain jika tidak ada mekanisme failure handling;
- membership kelompok harus dikelola dengan benar.

### Token-based algorithm

Sebuah token unik menjadi bukti hak untuk memasuki critical section.

Alur umum:
1. Hanya proses pemegang token yang boleh masuk critical section.
2. Proses memakai resource.
3. Setelah selesai, token diteruskan ke proses berikutnya sesuai algoritma.

Kelebihan:
- tidak perlu meminta izin dari semua proses setiap kali jika token sudah tersedia;
- tidak ada dua pemegang token yang sah jika invariant token tunggal terjaga.

Kekurangan:
- token hilang dapat menghentikan akses;
- token ganda dapat melanggar mutual exclusion;
- perlu prosedur pemulihan dan regenerasi token yang aman.

### Perbandingan algoritma

| Aspek | Centralized | Ricart–Agrawala | Token-based |
|---|---|---|---|
| Pengatur | Coordinator | Semua proses memberi izin | Pemegang token |
| Pesan | Request, grant, release | Request ke semua dan reply | Permintaan/transfer token |
| Bottleneck | Coordinator | Beban komunikasi semua proses | Perjalanan token |
| Risiko utama | Coordinator gagal | Proses/pesan gagal menghambat | Token hilang atau ganda |
| Kompleksitas | Rendah | Lebih tinggi | Bergantung topologi dan recovery |

## 1.5 Election Algorithms

Election algorithm memilih satu proses sebagai coordinator/leader ketika coordinator sebelumnya gagal atau tidak tersedia.

Asumsi sederhana pada algoritma klasik:
- setiap proses memiliki ID unik;
- proses mengetahui sebagian atau seluruh ID proses lain;
- proses dapat mendeteksi dugaan kegagalan;
- proses yang hidup dapat berkomunikasi.

### Bully Algorithm

Proses dengan ID tertinggi di antara proses yang aktif akan menjadi coordinator.

Alur:
1. Proses mendeteksi coordinator tidak merespons.
2. Proses mengirim pesan ELECTION kepada semua proses dengan ID lebih tinggi.
3. Jika tidak ada jawaban, proses mengumumkan dirinya sebagai coordinator.
4. Jika ada proses ber-ID lebih tinggi menjawab OK, proses tersebut mengambil alih proses election.
5. Proses tertinggi yang masih aktif pada akhirnya mengumumkan coordinator baru.
6. Coordinator mengirim pesan COORDINATOR kepada proses lain.

Kelebihan:
- proses dengan ID tertinggi yang aktif akan menang;
- proses yang kembali aktif dapat memulai election dan mengambil alih jika ID-nya lebih tinggi.

Kekurangan:
- dapat menghasilkan banyak pesan;
- bergantung pada informasi ID dan deteksi kegagalan;
- deteksi timeout yang salah dapat memicu election yang tidak perlu.

### Ring Algorithm

Proses disusun secara logis membentuk ring. Pesan election diteruskan ke proses berikutnya.

Alur konseptual:
1. Proses yang mendeteksi kegagalan mengirim pesan election ke tetangga berikutnya.
2. Pesan mengumpulkan ID proses yang berpartisipasi.
3. Setelah pesan kembali atau proses menyelesaikan putaran, ID tertinggi dipilih.
4. Pesan coordinator diedarkan untuk mengumumkan leader baru.

Kelebihan:
- struktur komunikasi teratur;
- tidak perlu mengirim pesan ke seluruh proses sekaligus.

Kekurangan:
- pesan dapat melewati banyak proses;
- kegagalan node pada ring perlu ditangani agar ring tetap dapat digunakan.

| Bully Algorithm | Ring Algorithm |
|---|---|
| Menghubungi proses ber-ID lebih tinggi | Meneruskan pesan sepanjang ring |
| ID tertinggi yang aktif menang | ID tertinggi dalam putaran menang |
| Dapat banyak pesan paralel | Alur pesan mengikuti ring |
| Membutuhkan daftar proses/ID | Membutuhkan struktur ring yang dapat dipulihkan |

## 1.6 Consensus dan Agreement

**Consensus** adalah masalah ketika beberapa proses harus menyepakati satu nilai meskipun sebagian proses atau komunikasi dapat mengalami kegagalan.

Properti consensus yang umum:
- **Agreement:** proses yang memutuskan harus memutuskan nilai yang sama.
- **Validity:** nilai yang diputuskan harus memenuhi aturan validitas, misalnya berasal dari nilai yang diusulkan.
- **Termination:** setiap proses yang benar pada akhirnya memutuskan, berdasarkan asumsi model kegagalan dan sinkronisasi algoritma.

Consensus lebih kuat daripada sekadar memilih coordinator. Election memilih siapa pemimpin; consensus menyepakati nilai/keputusan.

### Mengapa sulit?

Dalam sistem asynchronous murni dengan kemungkinan crash, tidak ada batas atas waktu pesan atau kecepatan proses yang diketahui. Timeout tidak dapat membedakan secara pasti apakah proses crash atau hanya sangat lambat.

Hasil FLP menyatakan bahwa deterministic consensus tidak dapat dijamin selalu selesai dalam sistem asynchronous dengan bahkan satu kemungkinan crash, tanpa asumsi tambahan.

Sistem praktis menggunakan asumsi seperti:
- eventual synchrony (setelah suatu waktu, delay memiliki batas);
- failure detector;
- quorum;
- leader dan term/epoch;
- mekanisme recovery.

### Quorum

Quorum adalah jumlah minimum anggota yang harus memberikan respons/dukungan agar operasi dapat dilanjutkan.

Untuk N replika, sistem dapat memilih quorum baca dan tulis (R) dan (W). Agar setiap quorum baca beririsan dengan quorum tulis, syarat umum:
(R + W > N).

Agar dua quorum tulis selalu beririsan:
(2W > N).

Ini adalah syarat intersection, bukan jaminan lengkap konsistensi. Sistem juga membutuhkan aturan versi, konflik, dan protokol yang sesuai.

## 1.7 Group Communication

Group communication memungkinkan proses berkomunikasi sebagai anggota suatu kelompok.

Konsep penting:
- **Group membership:** daftar anggota kelompok pada suatu waktu.
- **Join/leave:** proses masuk atau keluar.
- **Failure detection:** menduga anggota gagal.
- **Multicast:** satu pesan dikirim ke banyak anggota.
- **Reliable multicast:** pesan dikirim dengan jaminan pengiriman tertentu kepada anggota yang relevan.
- **Atomic/total-order multicast:** pesan yang diterima beberapa anggota diproses dengan urutan global yang sama, sesuai definisi protokol.

Perlu membedakan:
- **Reliable delivery:** anggota yang benar menerima pesan sesuai jaminan protokol.
- **FIFO ordering:** pesan dari satu pengirim diterima sesuai urutan pengirimannya.
- **Causal ordering:** jika pengiriman pesan A menyebabkan pengiriman B, penerima memproses A sebelum B.
- **Total ordering:** semua anggota yang menerima pesan memproses pesan dalam urutan yang sama.

## 1.8 Hal yang sering tertukar pada Coordination

1. Physical clock mengukur perkiraan waktu nyata; logical clock mengurutkan kejadian.
2. Lamport clock tidak dapat membuktikan dua event concurrent hanya dari timestamp; vector clock dapat mendeteksi ketidak-terbandingan.
3. Mutual exclusion mengatur akses resource; election memilih coordinator; consensus menyepakati nilai.
4. Coordinator terpilih belum otomatis menjamin sistem aman jika terdapat split-brain atau dua leader yang sama-sama merasa aktif.
5. Timeout adalah indikasi kecurigaan, bukan bukti mutlak bahwa proses gagal.

---

# 2. Naming

## 2.1 Apa itu Naming?

**Naming** adalah mekanisme memberikan dan menggunakan nama untuk mengidentifikasi resource dalam sistem terdistribusi.

Resource dapat berupa:
- komputer atau server;
- layanan/API;
- file dan direktori;
- pengguna;
- objek terdistribusi;
- proses;
- perangkat jaringan.

Nama membuat resource dapat dirujuk tanpa pengguna harus mengetahui seluruh detail implementasi internalnya.

Contoh:
- nama domain `example.com`;
- path file `/home/user/report.pdf`;
- nama service `payment-service`;
- alamat IP `192.0.2.10`.

## 2.2 Name, Identifier, dan Address

Ketiganya berkaitan, tetapi tidak sama.

### Name

**Name** adalah simbol atau rangkaian karakter yang digunakan untuk merujuk suatu resource.

Nama dapat memiliki makna bagi manusia dan dapat diubah atau memiliki alias.

Contoh: `api.example.com`, `payment-service`, atau `dokumen-tugas`.

### Identifier

**Identifier** adalah nama yang dirancang untuk mengidentifikasi satu entitas secara unik dalam scope tertentu.

Sifat yang diharapkan:
- mengacu pada satu entitas dalam scope yang didefinisikan;
- satu entitas tidak ambigu dengan entitas lain pada scope tersebut;
- idealnya stabil selama identitas entitas berlaku.

Contoh: UUID untuk suatu record, user ID, atau object ID.

Identifier tidak harus memberi tahu lokasi entitas. UUID dapat tetap sama meskipun data dipindah ke server lain.

### Address

**Address** menunjukkan lokasi atau titik akses tempat resource dapat ditemukan atau dihubungi.

Contoh:
- alamat IP untuk interface jaringan;
- port TCP/UDP;
- endpoint URL;
- alamat node pada jaringan.

Address dapat berubah ketika resource berpindah lokasi atau infrastrukturnya berubah.

### Perbandingan

| Konsep | Menjawab pertanyaan | Contoh |
|---|---|---|
| Name | Resource ini disebut apa? | `payment-service` |
| Identifier | Entitas yang mana secara unik? | UUID transaksi |
| Address | Di mana/cara menghubunginya? | `10.0.0.8:8080` |

Satu resource dapat memiliki beberapa name, identifier, atau address sesuai konteks. Jangan menyamakan nama domain dengan alamat IP: DNS menerjemahkan nama domain ke record alamat, tetapi DNS juga dapat menyimpan jenis record lain.

## 2.3 Name Resolution

**Name resolution** adalah proses menerjemahkan nama menjadi informasi yang dapat digunakan untuk menemukan atau mengakses resource.

Alur sederhana DNS:
1. Aplikasi meminta alamat untuk `www.example.com`.
2. Resolver memeriksa cache.
3. Jika belum tersedia, resolver menanyakan server DNS sesuai mekanisme hierarki.
4. Resolver memperoleh record yang relevan.
5. Hasil dikembalikan dan dapat di-cache sesuai TTL.
6. Client menggunakan alamat hasil resolusi untuk membuat koneksi.

DNS adalah contoh naming service hierarkis. Hasil resolusi dapat berubah dari waktu ke waktu karena load balancing, failover, atau perubahan konfigurasi.

## 2.4 Naming Service dan Name Space

**Name space** adalah himpunan nama yang valid beserta aturan struktur dan interpretasinya.

**Naming service** mengelola pemetaan nama ke atribut atau informasi lokasi resource.

Komponen konsep:
- **Name space:** ruang nama dan aturan penamaan.
- **Name server:** server yang menyimpan atau menjawab informasi nama.
- **Directory service:** layanan untuk mencari resource berdasarkan atribut.
- **Lookup:** operasi mencari informasi berdasarkan nama.
- **Binding:** hubungan antara nama dan resource/informasi tertentu.
- **Context:** ruang atau lingkungan tempat nama diinterpretasikan.

### Flat namespace dan hierarchical namespace

- **Flat namespace:** nama tidak disusun berdasarkan struktur hierarki. Nama biasanya berupa identifier yang tidak mengandung informasi lokasi atau hubungan parent-child.
- **Hierarchical namespace:** nama tersusun dalam komponen bertingkat, misalnya `/kampus/fakultas/informatika` atau `www.example.com`.

## 2.5 Flat Naming

**Flat naming** menggunakan nama yang tidak mengungkap struktur hierarki atau lokasi resource. Nama dapat berupa identifier acak atau opaque identifier.

Contoh:
- UUID: `550e8400-e29b-41d4-a716-446655440000`;
- object ID;
- hash konten;
- identifier numerik unik.

Keuntungan:
- nama tidak perlu berubah ketika lokasi resource berubah;
- identifier dapat dibuat tanpa menyematkan lokasi;
- memisahkan identitas resource dari lokasi fisiknya.

Tantangan:
- nama tidak mudah diingat manusia;
- sistem perlu mekanisme untuk menemukan lokasi resource;
- pencarian dapat mahal jika tidak ada struktur lookup yang efisien.

### Teknik menemukan resource dengan flat name

#### 1. Broadcasting

Client mengirim query ke semua node atau seluruh domain broadcast yang relevan.

Alur:
1. Client memiliki identifier resource.
2. Client menyebarkan query.
3. Node yang mengenali resource merespons lokasinya.
4. Client memilih respons yang valid.

Kelebihan: sederhana dan tidak membutuhkan directory pusat.

Kekurangan: menghasilkan traffic besar, tidak cocok untuk jaringan sangat luas, dan pencarian dapat lambat.

#### 2. Forwarding Pointers

Ketika resource berpindah, lokasi lama menyimpan pointer ke lokasi baru.

Alur:
1. Resource awal berada di node A.
2. Resource berpindah ke node B.
3. Node A menyimpan pointer ke B.
4. Jika client mencari ke A, A meneruskan ke B.
5. Jika berpindah lagi, rantai pointer dapat berlanjut.

Kelebihan: perpindahan resource tidak mengharuskan semua client langsung mengetahui lokasi baru.

Kekurangan:
- rantai pointer bisa semakin panjang;
- pointer yang putus membuat resource sulit ditemukan;
- perlu mekanisme memperpendek rantai dan menghapus pointer lama.

#### 3. Home-Based Approach

Setiap resource memiliki home location yang menjadi titik referensi tetap. Home menyimpan lokasi resource saat ini.

Alur:
1. Client mencari identifier ke home node.
2. Home node mengembalikan lokasi terkini.
3. Client menghubungi lokasi resource.

Kelebihan:
- lookup relatif sederhana;
- lokasi terbaru dapat diperbarui pada satu titik referensi.

Kekurangan:
- home node dapat menjadi bottleneck;
- home node menjadi titik ketergantungan;
- resource yang jauh dari home dapat menambah latency.

#### 4. Distributed Hash Table (DHT)

DHT mendistribusikan pemetaan key-value ke banyak node. Hash digunakan untuk menentukan node yang bertanggung jawab atas key tertentu.

Contoh sistem/algoritma terkait: Chord, Pastry, dan Kademlia.

Konsep:
- **Key:** identifier yang dicari.
- **Hash function:** memetakan key ke ruang identifier.
- **Node ID:** identitas node dalam ruang hash.
- **Routing table:** informasi node lain untuk mempercepat pencarian.
- **Successor/owner:** node yang bertanggung jawab atas rentang key tertentu, sesuai desain DHT.

#### Contoh Chord secara konseptual

Chord menempatkan node dan key pada identifier ring. Key disimpan pada successor yang ditentukan oleh aturan ring.

Lookup dilakukan dengan memanfaatkan finger table agar pencarian tidak perlu melewati semua node satu per satu. Dalam kondisi ideal, jumlah hop lookup tumbuh secara logaritmik terhadap jumlah node.

Kelebihan DHT:
- tidak bergantung pada satu directory pusat;
- lookup dapat diskalakan;
- pemetaan key tersebar di banyak node.

Tantangan:
- node join/leave memerlukan penyesuaian;
- churn dapat mengganggu routing;
- replikasi dan recovery dibutuhkan untuk menjaga ketersediaan;
- lookup tetap membutuhkan komunikasi jaringan.

### Perbandingan flat naming resolution

| Teknik | Cara menemukan | Kelebihan | Kekurangan |
|---|---|---|---|
| Broadcasting | Query disebar ke banyak node | Sederhana | Traffic besar |
| Forwarding pointers | Mengikuti pointer lokasi | Mendukung perpindahan | Rantai dapat panjang |
| Home-based | Bertanya ke home node | Lookup mudah dikelola | Home bottleneck/failure |
| DHT | Routing berdasarkan key/hash | Terdistribusi dan scalable | Perlu routing dan membership management |

## 2.6 Structured dan Attribute-Based Naming

Selain flat naming, pencarian dapat menggunakan struktur atau atribut.

### Hierarchical naming

Nama disusun dalam komponen bertingkat. Setiap komponen menunjuk context atau bagian dari name space.

Contoh path:
`/universitas/uns/informatika/materi`.

Kelebihan:
- mudah dikelompokkan;
- mudah dipahami manusia;
- pencarian dapat diarahkan melalui context.

Kekurangan:
- perubahan struktur dapat memengaruhi nama;
- nama hierarkis dapat mengungkap organisasi atau lokasi logis.

### Attribute-based naming

Resource dicari berdasarkan atribut, bukan hanya identifier yang sudah diketahui.

Contoh query:
- semua server dengan region = Asia;
- service dengan role = payment;
- file dengan owner = Ihsan dan type = PDF.

Directory service dapat mengindeks atribut dan menyediakan pencarian berdasarkan kriteria.

## 2.7 DNS sebagai Contoh Naming Terdistribusi

DNS menerjemahkan domain ke record, antara lain:
- **A:** alamat IPv4;
- **AAAA:** alamat IPv6;
- **CNAME:** alias ke nama kanonis;
- **MX:** mail exchanger;
- **NS:** name server;
- **TXT:** informasi teks;
- **PTR:** reverse lookup.

Konsep:
- domain name disusun secara hierarkis;
- resolver melakukan lookup;
- caching mengurangi query berulang;
- TTL menentukan lama record layak disimpan di cache;
- authoritative name server menjadi sumber otoritatif untuk zona terkait.

DNS tidak selalu mengembalikan satu alamat IP dan tidak menjamin alamat yang sama selamanya.

## 2.8 Kesalahan Pemahaman Naming

1. Name tidak selalu identifier unik.
2. Identifier tidak harus mengandung lokasi.
3. Address menunjukkan cara/lokasi akses dan dapat berubah.
4. Flat naming tidak berarti pencarian harus dilakukan dengan broadcast; broadcast hanya salah satu teknik resolusi.
5. DHT bukan hash table yang berada pada satu komputer; key-value dan tanggung jawab lookup tersebar pada node.
6. DNS adalah contoh naming hierarkis, bukan contoh flat naming.

---

# 3. Consistency and Replication

## 3.1 Mengapa replication dibutuhkan?

**Replication** adalah penyimpanan atau pemeliharaan beberapa salinan data/resource pada node berbeda.

Tujuan:
- meningkatkan availability;
- mengurangi latency dengan mendekatkan data ke client;
- meningkatkan throughput pembacaan;
- menyediakan redundansi saat node gagal;
- membantu distribusi beban.

Contoh: layanan e-commerce menyimpan salinan katalog produk di beberapa server agar pengguna dari wilayah berbeda dapat membaca data lebih cepat.

### Masalah replication

Jika satu salinan diperbarui, salinan lain mungkin belum menerima perubahan tersebut. Akibatnya, client berbeda dapat melihat nilai yang berbeda.

**Consistency** menjelaskan aturan tentang nilai atau urutan operasi yang boleh diamati oleh proses/client ketika data direplikasi atau diakses bersamaan.

Tujuan desain bukan sekadar membuat semua replika selalu identik pada setiap saat; sistem harus menentukan jaminan konsistensi yang dibutuhkan dan biaya untuk mencapainya.

## 3.2 Data-Centric Consistency Models

Model konsistensi data menjelaskan kontrak yang diberikan sistem terhadap urutan operasi baca/tulis pada data bersama.

### Strict consistency

Setiap read mengembalikan hasil dari write terbaru menurut waktu absolut.

Model ini membutuhkan konsep waktu global yang sempurna dan sulit diwujudkan pada sistem terdistribusi nyata. Biasanya dipakai sebagai model teoritis pembanding.

### Linearizability

Setiap operasi seolah-olah terjadi secara atomik pada satu titik waktu di antara pemanggilan dan responsnya, dan urutan tersebut menghormati urutan real-time operasi yang tidak overlap.

Makna:
- jika write selesai sebelum read dimulai, read berikutnya harus melihat write tersebut;
- operasi concurrent dapat diurutkan dengan satu urutan global yang valid.

Linearizability kuat dan berguna untuk objek seperti saldo atau koordinasi lock, tetapi membutuhkan koordinasi yang dapat menambah latency dan membatasi availability ketika komunikasi terputus.

### Sequential consistency

Hasil operasi seolah-olah berasal dari satu urutan global yang konsisten dengan urutan program masing-masing proses.

Perbedaan dari linearizability: sequential consistency tidak harus mempertahankan urutan real-time antar-operasi dari proses berbeda.

### Causal consistency

Operasi yang memiliki hubungan sebab-akibat harus terlihat dalam urutan yang sama oleh semua proses.

Operasi yang concurrent boleh terlihat dalam urutan berbeda pada replica berbeda.

Contoh:
- A menulis komentar.
- B membaca komentar A lalu membalasnya.
- Pembaca lain tidak boleh melihat balasan B sebelum komentar A jika hubungan kausal harus dipertahankan.

### FIFO / PRAM consistency

Write dari satu proses harus dilihat oleh proses lain dalam urutan yang sama dengan urutan write yang dibuat oleh proses tersebut. Write dari proses berbeda dapat terlihat dalam urutan berbeda.

### Eventual consistency

Jika tidak ada update baru dan komunikasi akhirnya pulih, semua replika pada akhirnya akan konvergen ke nilai yang sama.

Karakteristik:
- read dapat mengembalikan data lama (stale);
- update dapat tersebar secara asynchronous;
- sistem dapat tetap melayani sebagian request ketika replika belum sinkron;
- konflik perlu diselesaikan jika beberapa replica menerima update bersamaan.

Eventual consistency bukan berarti data selalu salah atau tidak pernah konsisten. Ia memberi jaminan konvergensi dengan asumsi update berhenti dan propagasi berhasil.

### Perbandingan model

| Model | Jaminan utama | Catatan |
|---|---|---|
| Strict | Read melihat write terbaru menurut waktu absolut | Model teoritis yang sangat kuat |
| Linearizability | Urutan global menghormati real-time | Kuat, koordinasi dapat mahal |
| Sequential | Satu urutan global menghormati urutan program tiap proses | Tidak harus real-time |
| Causal | Urutan sebab-akibat dipertahankan | Event concurrent boleh berbeda urutan |
| FIFO/PRAM | Urutan write satu proses dipertahankan | Antarproses dapat berbeda |
| Eventual | Replika akhirnya konvergen | Read dapat stale sementara |

## 3.3 Client-Centric Consistency Models

Client-centric consistency menjelaskan jaminan yang dilihat dari perspektif satu client, terutama saat client berpindah replica.

### Monotonic Reads

Jika client pernah membaca nilai tertentu, pembacaan berikutnya tidak boleh mundur ke versi yang lebih lama.

Contoh: pengguna melihat profil sudah diperbarui. Saat berpindah server, pengguna tidak boleh kembali melihat profil versi sebelum pembaruan.

### Monotonic Writes

Write dari client yang sama harus diterapkan dalam urutan yang benar.

Contoh: client mengirim update nama lalu update alamat. Sistem tidak boleh menerapkan update alamat lebih dulu lalu menimpa dengan state lama yang berasal dari update sebelumnya.

### Read Your Writes

Setelah client melakukan write, pembacaan berikutnya oleh client tersebut harus melihat hasil write-nya.

Contoh: setelah mengubah foto profil, pengguna langsung melihat foto baru meskipun request berikutnya dilayani replica lain.

### Writes Follow Reads

Write yang dilakukan client setelah membaca suatu nilai harus diterapkan pada state yang setidaknya mencerminkan nilai yang dibaca sebelumnya.

Contoh: pengguna membaca versi dokumen 5, lalu mengeditnya. Write harus diterapkan pada konteks yang tidak lebih lama dari versi 5.

### Ringkasan

| Model | Inti jaminan |
|---|---|
| Monotonic Reads | Read berikutnya tidak mundur ke versi lebih lama |
| Monotonic Writes | Write satu client diterapkan sesuai urutannya |
| Read Your Writes | Client melihat write miliknya sendiri |
| Writes Follow Reads | Write mengikuti konteks data yang sudah dibaca |

Client-centric consistency tidak selalu berarti semua client di seluruh sistem melihat nilai identik pada saat yang sama.

## 3.4 Replica Management

Manajemen replika menjawab tiga pertanyaan:
1. **Where to place replicas?** Di mana replika ditempatkan?
2. **How to keep replicas consistent?** Bagaimana perubahan disebarkan dan diselaraskan?
3. **Which replicas serve requests?** Replika mana yang melayani read/write?

### Replica placement

- **Permanent replicas:** replika yang selalu menjadi bagian dari infrastruktur.
- **Server-initiated replicas:** replika tambahan dibuat oleh server untuk mengurangi beban atau mendekatkan data.
- **Client-initiated replicas / caches:** salinan dibuat di sisi client atau proxy untuk mempercepat akses.

Penempatan replika mempertimbangkan latency, bandwidth, beban, biaya penyimpanan, serta kebutuhan availability.

### Content distribution network (CDN)

CDN menempatkan salinan konten di edge/location yang lebih dekat dengan pengguna. Konten statis atau cacheable dapat disajikan tanpa selalu kembali ke origin server.

Tantangan:
- cache invalidation;
- TTL dan freshness;
- konten personal/private tidak boleh salah dibagikan;
- origin failure dan cache miss.

## 3.5 Update Propagation

### Synchronous replication

Update dianggap selesai setelah replika yang disyaratkan mengakui atau menerapkan update.

Kelebihan:
- read dari replica yang sudah mengakui update dapat memperoleh jaminan lebih kuat;
- mengurangi jendela data stale sesuai protokol.

Kekurangan:
- latency lebih tinggi;
- write dapat gagal/tertunda jika replica penting tidak tersedia;
- koordinasi lebih kompleks.

### Asynchronous replication

Primary mengakui update sebelum seluruh replica menerima perubahan.

Kelebihan:
- latency write dapat lebih rendah;
- sistem dapat tetap menerima update saat replica sekunder sementara tidak tersedia.

Kekurangan:
- replica dapat tertinggal;
- failover berisiko kehilangan update yang belum direplikasi;
- read dapat stale.

### Push vs. Pull

- **Push-based:** perubahan dikirim oleh node sumber kepada replica/subscriber.
- **Pull-based:** replica meminta update secara berkala atau saat diperlukan.

Push dapat memberi propagasi cepat tetapi menghasilkan pesan meskipun replica jarang membaca data. Pull mengurangi update yang tidak diperlukan tetapi dapat meningkatkan stale window.

## 3.6 Replica Consistency Protocols

### Primary-based protocol

Satu replica bertindak sebagai primary/leader untuk mengatur write.

Alur:
1. Client mengirim write ke primary.
2. Primary menentukan urutan write.
3. Primary menyebarkan update ke secondary.
4. Secondary menerapkan update.
5. Acknowledgement dikirim sesuai aturan protokol.
6. Read dapat dilayani primary atau secondary sesuai consistency guarantee.

Kelebihan:
- urutan write lebih mudah dikelola;
- konflik write dapat dikurangi karena satu pemimpin.

Kekurangan:
- primary dapat menjadi bottleneck;
- failover membutuhkan pemilihan primary baru;
- jika primary dan secondary tidak sinkron, failover dapat menimbulkan kehilangan update atau split-brain jika protokol buruk.

### Active replication / state machine replication

Semua replica menjalankan operasi yang sama dalam urutan yang sama.

Syarat konseptual:
- replica memulai dari state yang sama;
- operasi deterministik;
- semua replica menerima urutan operasi yang konsisten.

Jika syarat dipenuhi, replica menghasilkan state yang sama. Dalam praktik, nondeterminism seperti waktu lokal, random number, dan external side effect harus dikendalikan.

### Quorum-based protocol

Read/write harus memperoleh persetujuan atau respons dari jumlah replica minimum.

Untuk N replica, R read quorum, dan W write quorum:
- (R + W > N) membuat read quorum dan write quorum beririsan;
- (2W > N) membuat dua write quorum saling beririsan.

Contoh N=3:
- R=2, W=2.
- Setiap read quorum beririsan dengan setiap write quorum.
- Dua write quorum juga beririsan.

Tetapi quorum saja tidak otomatis menyelesaikan semua konflik. Sistem tetap perlu versioning, timestamp/version vector, leader, atau aturan resolusi yang benar.

## 3.7 Conflict Resolution

Dalam sistem multi-writer, dua replica dapat menerima update bersamaan.

Strategi resolusi:
- **Last-write-wins (LWW):** memilih update dengan timestamp/version tertinggi. Sederhana, tetapi update dapat hilang jika timestamp tidak akurat atau tie-breaker tidak tepat.
- **Application-level merge:** aturan bisnis menggabungkan perubahan, misalnya menggabungkan item keranjang.
- **Version vector:** mendeteksi apakah update saling mendahului atau concurrent.
- **CRDT:** struktur data yang dirancang agar update dapat digabungkan dan mencapai konvergensi dengan aturan matematis tertentu.

CRDT berguna untuk beberapa jenis data kolaboratif, tetapi tidak semua aturan bisnis dapat direpresentasikan dengan CRDT sederhana.

## 3.8 CAP Theorem

CAP membahas trade-off ketika terjadi network partition pada sistem yang direplikasi.

- **Consistency (C):** dalam konteks CAP, operasi seolah-olah linearizable.
- **Availability (A):** setiap request ke node yang tidak gagal memperoleh response, meskipun response tidak harus berisi data terbaru.
- **Partition tolerance (P):** sistem tetap beroperasi meskipun pesan antarbagian jaringan hilang atau tertunda akibat partition.

Ketika partition terjadi, sistem terdistribusi harus memilih apakah menolak/menunda sebagian operasi agar konsistensi kuat dipertahankan, atau tetap merespons dengan kemungkinan data berbeda.

Penting:
- CAP bukan berarti sistem normal hanya boleh memiliki dua dari tiga sifat selamanya.
- Saat tidak ada partition, sistem dapat menyediakan consistency dan availability sesuai desain.
- CAP membahas pilihan saat partition terjadi.
- Istilah consistency CAP tidak sama dengan seluruh definisi consistency pada semua model data.

### CP dan AP secara konseptual

- **CP:** memilih mempertahankan consistency kuat saat partition dengan menolak atau menunda operasi tertentu.
- **AP:** tetap merespons saat partition, tetapi sebagian response dapat stale atau konflik harus diselesaikan kemudian.

## 3.9 Replication vs. Caching vs. Backup

| Konsep | Tujuan | Karakteristik |
|---|---|---|
| Replication | Availability, throughput, locality | Salinan aktif dapat melayani request |
| Caching | Mengurangi latency dan beban | Salinan sementara, dapat stale dan dihapus |
| Backup | Pemulihan data setelah kehilangan/kerusakan | Salinan untuk restore, bukan selalu melayani request normal |

Ketiganya bukan hal yang sama. Replica yang ikut menghapus data akibat kesalahan aplikasi tidak otomatis menggantikan backup historis.

## 3.10 Contoh Kasus

Sebuah aplikasi kampus memiliki tiga replica database: A, B, dan C.

1. Mahasiswa memperbarui alamat di A.
2. A mengakui write sebelum B dan C menerima update (asynchronous replication).
3. Request berikutnya diarahkan ke B.
4. B mungkin masih mengembalikan alamat lama.
5. Setelah propagasi selesai, A, B, dan C konvergen.

Masalah yang muncul:
- stale read;
- failover sebelum update tersebar;
- konflik jika write lain terjadi pada B;
- urutan update dan resolusi konflik.

Solusi bergantung kebutuhan:
- read-your-writes session;
- synchronous/quorum write;
- routing read ke primary;
- version check;
- conflict resolution.

---

# 4. Fault Tolerance

## 4.1 Konsep Dasar

**Fault tolerance** adalah kemampuan sistem untuk tetap menyediakan layanan yang benar atau menurun secara terkendali meskipun sebagian komponen mengalami fault.

Istilah penting:
- **Fault:** penyebab potensial kesalahan, misalnya bug, kerusakan disk, atau putus jaringan.
- **Error:** keadaan internal sistem yang menyimpang dari keadaan benar.
- **Failure:** layanan tidak memenuhi spesifikasi yang diharapkan oleh pengguna atau komponen lain.

Hubungan umum: fault dapat memicu error, lalu error dapat menyebabkan failure. Tidak semua fault langsung terlihat sebagai failure.

### Dependability attributes

- **Availability:** kesiapan layanan untuk digunakan.
- **Reliability:** peluang layanan berjalan tanpa failure selama interval waktu tertentu.
- **Safety:** tidak menghasilkan konsekuensi yang merusak atau berbahaya.
- **Maintainability:** kemudahan sistem diperbaiki dan dipulihkan.

### Failure model

- **Crash failure:** proses berhenti dan tidak melanjutkan operasi.
- **Omission failure:** pesan atau operasi tidak dikirim/diterima.
- **Timing failure:** respons terjadi di luar batas waktu yang ditentukan.
- **Response failure:** proses memberi respons yang salah; dapat berupa value failure atau state transition failure.
- **Arbitrary/Byzantine failure:** proses dapat berperilaku sewenang-wenang, termasuk mengirim nilai berbeda kepada pihak berbeda.

## 4.2 Halting Failures

**Halting failure** terjadi ketika proses berhenti dan tidak melakukan langkah komputasi lebih lanjut. Dalam model sederhana, proses yang mengalami halting tidak kembali mengirim pesan.

Istilah ini dekat dengan crash failure.

Contoh:
- server mati karena listrik terputus;
- proses backend crash karena bug;
- mesin virtual berhenti;
- node kehilangan daya dan tidak kembali aktif.

### Fail-stop vs. crash/halting

- **Crash failure:** proses berhenti, tetapi proses lain mungkin tidak dapat membedakan apakah proses benar-benar mati atau hanya sangat lambat/terputus.
- **Fail-stop failure:** model yang lebih kuat; ketika proses gagal, kegagalannya dapat dideteksi dengan benar oleh proses lain.

Fail-stop adalah asumsi model, bukan sesuatu yang selalu dapat dijamin jaringan nyata.

### Mengapa deteksi kegagalan sulit?

Jika node tidak merespons, penyebabnya bisa:
- node crash;
- jaringan putus;
- packet loss;
- overload;
- proses terlalu lambat;
- response terlambat.

Karena itu, timeout hanya memberi **failure suspicion**, bukan bukti mutlak crash.

### Heartbeat

Node mengirim pesan berkala untuk menyatakan bahwa ia masih hidup.

Jika heartbeat tidak diterima dalam jangka waktu tertentu, detector menandai node sebagai suspected failed.

Parameter:
- interval heartbeat;
- timeout;
- jumlah heartbeat yang boleh hilang;
- strategi retry;
- kondisi jaringan.

Timeout terlalu pendek meningkatkan false positive. Timeout terlalu panjang memperlambat deteksi kegagalan.

## 4.3 Redundancy

Redundancy menyediakan komponen/sumber daya cadangan agar sistem tidak bergantung pada satu komponen.

Jenis:
- **Hardware redundancy:** server, disk, network path, power supply cadangan.
- **Software redundancy:** beberapa instance atau implementasi alternatif.
- **Information redundancy:** checksum, parity, error-correcting code.
- **Time redundancy:** mengulang operasi atau komputasi untuk menangani kegagalan sementara.

Redundancy meningkatkan peluang layanan bertahan, tetapi menambah biaya dan kompleksitas koordinasi.

## 4.4 Process Resilience

Process resilience adalah kemampuan layanan berbasis beberapa proses untuk tetap berfungsi ketika sebagian proses gagal.

Pendekatan utama adalah process replication dan pengelompokan proses.

### Process groups

Beberapa proses membentuk group dan menyediakan layanan yang sama atau saling melengkapi.

Konsep:
- group membership;
- anggota yang bergabung/keluar;
- failure detection;
- message delivery;
- coordinator/leader;
- reconfiguration setelah anggota gagal.

### Flat groups vs. hierarchical groups

- **Flat group:** anggota memiliki kedudukan setara; koordinasi dapat dilakukan secara kolektif.
- **Hierarchical group:** ada coordinator/leader yang mengatur operasi kelompok.

Flat group dapat menghindari ketergantungan pada satu pemimpin, tetapi koordinasi lebih kompleks. Hierarchical group lebih sederhana untuk beberapa tugas, tetapi leader menjadi titik penting yang perlu dipulihkan jika gagal.

## 4.5 Replication for Fault Tolerance

### Active replication

Semua replica memproses request yang sama dan menjaga urutan operasi yang sama.

Jika satu replica gagal, replica lain masih dapat melayani.

Kelebihan:
- hasil tersedia dari beberapa replica;
- failover layanan dapat cepat jika replica telah sinkron.

Kekurangan:
- semua replica harus menerima urutan operasi konsisten;
- operasi harus deterministik atau nondeterminism dikendalikan;
- biaya komputasi dan koordinasi lebih besar.

### Passive replication / Primary-backup

Satu primary memproses request dan mengirim perubahan state ke backup.

Alur:
1. Client mengirim request ke primary.
2. Primary memproses request.
3. Primary mengirim update/checkpoint ke backup.
4. Backup menyimpan state terbaru.
5. Jika primary gagal, sistem memilih backup untuk menjadi primary baru.
6. Client diarahkan ke primary baru.

Kelebihan:
- desain lebih sederhana daripada active replication;
- backup tidak perlu memproses semua request secara aktif.

Kekurangan:
- primary menjadi bottleneck;
- backup mungkin tertinggal;
- failover dan fencing diperlukan untuk mencegah dua primary aktif sekaligus.

### Perbandingan

| Active replication | Passive replication |
|---|---|
| Semua replica memproses operasi | Primary memproses, backup menerima state/update |
| Membutuhkan urutan operasi sama | Membutuhkan replikasi state yang benar |
| Dapat menghindari waktu promosi backup untuk layanan tertentu | Perlu promosi backup saat primary gagal |
| Biaya komputasi lebih tinggi | Beban utama berada di primary |

## 4.6 Quorum dan Replicated Services

Quorum dapat membantu mencegah keputusan yang saling bertentangan pada kelompok replica.

Misalnya, dalam kelompok 5 node, sistem dapat mensyaratkan mayoritas 3 node untuk menyetujui perubahan tertentu.

Mayoritas dua kelompok berbeda selalu beririsan jika ukuran kelompok dan quorum disusun dengan benar. Intersection membantu mencegah dua keputusan yang saling bertentangan disetujui oleh kelompok yang sepenuhnya terpisah.

Namun, quorum bukan sekadar menghitung node hidup. Sistem harus menentukan:
- membership dan konfigurasi epoch;
- siapa yang boleh memutuskan;
- bagaimana log/versi dibandingkan;
- bagaimana node lama dicegah menulis setelah kehilangan kepemimpinan;
- bagaimana anggota baru bergabung dengan aman.

## 4.7 Byzantine Fault Tolerance (Pengayaan)

Byzantine failure adalah kegagalan ketika node dapat berperilaku arbitrer, bukan hanya berhenti.

Contoh:
- node mengirim nilai berbeda kepada dua node lain;
- node mengirim pesan palsu;
- node mengirim data yang tidak sesuai protokol.

Byzantine fault lebih sulit daripada crash failure karena node yang tampak aktif belum tentu berperilaku benar.

Pada model klasik Byzantine Generals Problem, untuk menoleransi f Byzantine faults dengan asumsi tertentu, diperlukan setidaknya (3f+1) replica dalam protokol BFT klasik berbasis pesan.

Contoh: untuk toleransi 1 Byzantine fault, diperlukan setidaknya 4 replica pada model tersebut.

Catatan: angka ini bukan aturan universal semua protokol; kebutuhan bergantung pada model jaringan, autentikasi, sinkronisasi, dan protokol yang digunakan.

## 4.8 Recovery

Setelah kegagalan, sistem perlu mengembalikan layanan dan state ke kondisi yang valid.

Teknik:
- **Checkpointing:** menyimpan snapshot state pada titik tertentu.
- **Rollback recovery:** mengembalikan proses ke checkpoint sebelumnya.
- **Message logging:** menyimpan informasi pesan/kejadian agar state dapat direkonstruksi.
- **Replay:** menjalankan kembali operasi atau pesan yang tercatat.
- **Failover:** mengalihkan layanan ke replica/komponen cadangan.
- **Reconfiguration:** mengubah membership atau topologi setelah kegagalan.

Tantangan recovery:
- operasi eksternal mungkin sudah terjadi sebelum crash;
- pesan dapat diproses dua kali saat replay;
- checkpoint antarproses harus konsisten;
- data yang direplikasi mungkin belum lengkap.

## 4.9 Resilience Methods: Pola yang Perlu Dikenali

Berikut metode umum untuk meningkatkan resilience. Pahami tujuan, mekanisme, dan trade-off-nya.

### 1. Replication

Menyediakan beberapa salinan layanan/data agar kegagalan satu salinan tidak langsung menghentikan sistem.

### 2. Failover

Mengalihkan request ke komponen cadangan ketika komponen utama gagal.

Failover dapat otomatis atau manual. Perlu health check, leader election, routing update, dan perlindungan split-brain.

### 3. Retry with backoff

Mencoba ulang operasi setelah kegagalan sementara.

Gunakan:
- batas jumlah retry;
- exponential backoff;
- jitter agar client tidak retry serempak;
- timeout keseluruhan;
- idempotency untuk operasi yang efeknya tidak boleh ganda.

Retry tanpa batas dapat memperburuk overload.

### 4. Circuit breaker

Menghentikan sementara request ke dependency yang terus gagal.

State umum:
- **Closed:** request diteruskan.
- **Open:** request langsung ditolak/gagal cepat selama cooldown.
- **Half-open:** sejumlah kecil request percobaan diizinkan untuk menguji pemulihan.

Circuit breaker mencegah kegagalan satu dependency menyebar menjadi overload berantai.

### 5. Timeout

Menetapkan batas waktu tunggu untuk operasi jaringan atau dependency.

Timeout mencegah thread/request menunggu tanpa batas, tetapi timeout tidak membuktikan operasi di sisi server gagal. Operasi mungkin sudah berhasil sementara response terlambat atau hilang.

### 6. Bulkhead

Mengisolasi resource pool agar kegagalan atau overload satu komponen tidak menghabiskan semua resource sistem.

Contoh: pool koneksi terpisah untuk layanan pembayaran dan layanan laporan.

### 7. Graceful degradation

Saat sebagian fitur gagal, sistem tetap menyediakan fungsi inti.

Contoh: rekomendasi produk dinonaktifkan sementara, tetapi pengguna tetap dapat mencari dan membeli produk.

### 8. Health check dan monitoring

Memeriksa kesiapan komponen dan mendeteksi anomali melalui metrik, log, dan trace.

Bedakan:
- **Liveness:** apakah proses masih hidup?
- **Readiness:** apakah proses siap menerima traffic?
- **Startup probe:** apakah proses sudah selesai memulai layanan?

Proses yang hidup belum tentu siap menerima request.

### 9. Idempotency dan deduplication

Idempotency memastikan operasi yang sama diulang tidak menggandakan efek bisnis.

Contoh: client mengirim permintaan pembayaran, server memproses pembayaran, tetapi response hilang. Client retry dengan idempotency key yang sama. Server mengembalikan hasil sebelumnya, bukan membuat charge baru.

### 10. Quorum

Membutuhkan dukungan sejumlah node untuk read/write/keputusan sehingga satu node tidak dapat bertindak sendirian di luar aturan konsensus.

### 11. Checkpointing dan recovery

Menyimpan state berkala agar pemulihan tidak harus memulai seluruh komputasi dari awal.

## 4.10 Split-Brain

**Split-brain** terjadi ketika dua bagian sistem sama-sama percaya bahwa mereka adalah primary/leader yang sah.

Penyebab umum:
- network partition;
- failure detector salah;
- mekanisme election tidak memiliki term/epoch atau fencing yang memadai.

Dampak:
- dua node menerima write;
- data bercabang;
- konflik dan kehilangan update;
- sulit menentukan state yang benar.

Mitigasi:
- quorum;
- leader election dengan term/epoch;
- fencing token;
- lease dengan asumsi waktu yang jelas;
- memastikan node lama tidak dapat terus menulis setelah kehilangan kepemimpinan.

## 4.11 Contoh Skenario Halting Failure

Sistem pemesanan memiliki satu primary dan dua backup.

1. Client mengirim order ke primary.
2. Primary menyimpan order.
3. Sebelum update sampai ke backup, primary mengalami halting failure.
4. Detector menduga primary gagal.
5. Proses election/quorum memilih backup yang memenuhi syarat sebagai primary baru.
6. Client diarahkan ke primary baru.
7. Sistem memeriksa log/replication state untuk memastikan order yang sudah diakui tidak hilang atau diproses ganda.

Pertanyaan penting:
- Apakah primary sudah mengirim acknowledgement sebelum backup menyimpan update?
- Apakah client melakukan retry?
- Apakah order memiliki idempotency key?
- Bagaimana sistem mencegah primary lama menulis lagi ketika pulih?
- Bagaimana menentukan replica yang memiliki state paling lengkap?

Inilah sebabnya fault tolerance tidak cukup hanya dengan "menambah server cadangan". Protokol koordinasi, konsistensi, dan recovery harus saling cocok.

---

# 5. Ringkasan Perbandingan

## Coordination

| Konsep | Tujuan |
|---|---|
| Physical clock | Mendekati waktu nyata |
| Logical clock | Mengurutkan kejadian secara logis |
| Lamport clock | Menjaga urutan happened-before dalam timestamp |
| Vector clock | Melacak kausalitas dan mendeteksi concurrency |
| Mutual exclusion | Mengatur akses eksklusif ke critical section |
| Election | Memilih coordinator/leader |
| Consensus | Menyetujui nilai/keputusan bersama |
| Group communication | Mengelola komunikasi dan membership kelompok |

## Naming

| Konsep | Pembeda |
|---|---|
| Name | Nama untuk merujuk resource |
| Identifier | Identitas unik dalam scope |
| Address | Lokasi/titik akses |
| Flat naming | Nama opaque tanpa hierarki lokasi |
| Hierarchical naming | Nama bertingkat |
| Broadcasting | Mencari dengan menyebar query |
| Forwarding pointer | Mengikuti pointer lokasi |
| Home-based | Mencari lokasi melalui home node |
| DHT | Lookup key-value terdistribusi |

## Consistency and Replication

| Konsep | Pembeda |
|---|---|
| Replication | Menyimpan salinan pada beberapa node |
| Linearizability | Urutan global menghormati real-time |
| Sequential consistency | Satu urutan global menghormati urutan program |
| Causal consistency | Hubungan sebab-akibat dipertahankan |
| Eventual consistency | Replika akhirnya konvergen |
| Read-your-writes | Client melihat write miliknya |
| Synchronous replication | Update menunggu acknowledgement sesuai kebijakan |
| Asynchronous replication | Update menyebar setelah write diakui |
| Primary-based | Primary mengatur write |
| Active replication | Semua replica menjalankan operasi |
| Quorum | Operasi membutuhkan jumlah dukungan minimum |

## Fault Tolerance

| Konsep | Pembeda |
|---|---|
| Fault | Penyebab potensial kesalahan |
| Error | State internal yang salah |
| Failure | Layanan menyimpang dari spesifikasi |
| Crash/halting | Proses berhenti |
| Fail-stop | Crash dapat dideteksi dengan benar dalam model |
| Active replication | Semua replica memproses operasi |
| Passive replication | Primary memproses, backup mengikuti |
| Failover | Mengalihkan layanan ke cadangan |
| Checkpoint | Snapshot state untuk recovery |
| Circuit breaker | Menghentikan sementara request ke dependency gagal |
| Bulkhead | Mengisolasi resource pool |
| Split-brain | Dua pihak mengira dirinya leader |

---

# 6. Latihan UAS

Kerjakan tanpa melihat materi. Untuk soal uraian, gunakan pola: definisi → mekanisme → contoh → kelebihan/kekurangan atau trade-off.

## A. Coordination

1. Mengapa koordinasi lebih sulit pada sistem terdistribusi dibandingkan sistem satu komputer?
2. Jelaskan perbedaan clock drift dan clock skew.
3. Bandingkan Cristian's Algorithm dengan Berkeley Algorithm.
4. Apa perbedaan physical clock dan logical clock?
5. Jelaskan tiga aturan happened-before relation.
6. Bagaimana Lamport Clock diperbarui ketika menerima pesan?
7. Mengapa Lamport Clock tidak cukup untuk mendeteksi concurrent events?
8. Bagaimana Vector Clock membedakan kejadian kausal dan concurrent?
9. Apa tujuan mutual exclusion? Jelaskan safety dan liveness.
10. Jelaskan alur centralized mutual exclusion.
11. Jelaskan cara kerja Ricart–Agrawala dan mengapa timestamp diperlukan.
12. Apa kelebihan dan risiko token-based mutual exclusion?
13. Jelaskan langkah Bully Algorithm ketika coordinator gagal.
14. Bagaimana Ring Election Algorithm memilih coordinator?
15. Bedakan election dengan consensus.
16. Apa arti agreement, validity, dan termination dalam consensus?
17. Mengapa timeout tidak selalu membuktikan proses gagal?
18. Bedakan FIFO, causal, dan total-order multicast.

## B. Naming

19. Jelaskan perbedaan name, identifier, dan address menggunakan satu contoh resource.
20. Apa itu name resolution dan naming service?
21. Apa perbedaan flat naming dan hierarchical naming?
22. Mengapa flat identifier tetap memerlukan mekanisme lookup?
23. Jelaskan broadcasting untuk menemukan resource.
24. Jelaskan forwarding pointers dan masalah rantai pointer.
25. Apa fungsi home location dalam home-based approach?
26. Jelaskan cara kerja DHT secara konseptual.
27. Apa fungsi hash dan routing table pada DHT?
28. Mengapa DHT lebih scalable dibanding broadcast untuk pencarian berskala besar?
29. Mengapa identifier sebaiknya tidak selalu mengandung lokasi?
30. Jelaskan alur DNS lookup secara ringkas.

## C. Consistency and Replication

31. Apa tujuan replication? Sebutkan manfaat dan risikonya.
32. Mengapa replika dapat memiliki data yang berbeda?
33. Bandingkan linearizability dengan sequential consistency.
34. Apa perbedaan causal consistency dan eventual consistency?
35. Jelaskan empat client-centric consistency models.
36. Apa perbedaan permanent replica, server-initiated replica, dan client-initiated replica?
37. Bandingkan synchronous dan asynchronous replication.
38. Bandingkan push-based dan pull-based update propagation.
39. Jelaskan primary-based replication.
40. Apa syarat konseptual active/state-machine replication?
41. Untuk N=5, R=3, W=3, apakah read quorum dan write quorum pasti beririsan? Jelaskan dengan syarat quorum.
42. Apa risiko last-write-wins?
43. Jelaskan CAP theorem ketika terjadi network partition.
44. Mengapa CAP consistency tidak boleh disamakan begitu saja dengan semua model konsistensi?
45. Bedakan replication, caching, dan backup.

## D. Fault Tolerance

46. Bedakan fault, error, dan failure.
47. Jelaskan crash/halting, omission, timing, response, dan Byzantine failure.
48. Apa perbedaan crash failure dan fail-stop failure?
49. Mengapa failure detector menggunakan timeout dapat menghasilkan false suspicion?
50. Apa fungsi heartbeat?
51. Apa itu process group dan group membership?
52. Bandingkan flat group dan hierarchical group.
53. Bandingkan active replication dan passive replication.
54. Jelaskan alur primary-backup failover.
55. Apa fungsi quorum dalam replicated service?
56. Apa itu checkpointing dan rollback recovery?
57. Jelaskan retry with exponential backoff dan jitter.
58. Apa fungsi circuit breaker?
59. Apa perbedaan liveness dan readiness check?
60. Apa itu split-brain dan bagaimana mencegahnya?
61. Mengapa idempotency penting ketika client melakukan retry?
62. Berikan contoh graceful degradation.

## E. Studi Kasus

63. Tiga server menyimpan data akun yang sama. Server A menerima update, tetapi server B belum menerimanya. Pengguna berpindah ke B dan melihat data lama. Jelaskan penyebab dan beberapa solusi berdasarkan consistency model.
64. Dua node sama-sama menganggap dirinya primary setelah network partition. Apa nama masalahnya, apa dampaknya, dan bagaimana mitigasinya?
65. Sebuah proses meminta akses critical section tetapi coordinator tidak merespons. Jelaskan kemungkinan penyebab dan bagaimana desain mutual exclusion dapat menangani kegagalan coordinator.
66. Sebuah file memiliki UUID yang tetap sama meskipun dipindahkan ke server lain. Jelaskan konsep naming yang digunakan dan bagaimana client menemukan alamat terbarunya.
67. Client mengirim pembayaran. Server berhasil memprosesnya, tetapi response hilang. Client retry dan pembayaran terduplikasi. Jelaskan hubungan timeout, retry, dan idempotency.
68. Sebuah layanan ingin tetap menerima read ketika satu replica tidak tersedia. Jelaskan trade-off consistency, availability, quorum, dan stale read yang mungkin muncul.
69. Mengapa menambah backup server saja belum cukup untuk menjamin fault tolerance?
70. Rancang secara konseptual layanan order dengan primary-backup, heartbeat, failover, quorum/replication policy, dan idempotency.

## Kunci Jawaban Ringkas

1. Tidak ada shared memory/jam global sempurna; komunikasi memiliki delay dan node dapat gagal parsial.
2. Drift adalah perbedaan laju clock; skew adalah perbedaan nilai waktu antar-clock.
3. Cristian meminta waktu dari time server; Berkeley mengumpulkan waktu anggota dan mengirim koreksi rata-rata.
4. Physical mendekati waktu nyata; logical mengurutkan kejadian.
5. Urutan lokal proses, send-before-receive, dan transitivitas.
6. (C := \max(C,T_m)+1).
7. Timestamp yang berbeda tidak membuktikan kausalitas; dua event concurrent dapat memperoleh timestamp berbeda.
8. Vector yang dapat dibandingkan menunjukkan urutan kausal; vector yang tidak dapat dibandingkan menunjukkan concurrency.
9. Menjaga hanya satu proses masuk critical section; safety mencegah overlap dan liveness menjamin progres.
10. Request ke coordinator, grant, masuk critical section, release.
11. Request dikirim ke semua; prioritas timestamp menentukan apakah reply diberikan atau ditunda.
12. Token tunggal memberi hak akses; token hilang/ganda perlu recovery.
13. Proses menghubungi ID lebih tinggi; proses tertinggi yang aktif mengumumkan diri.
14. Pesan election beredar dalam ring, ID tertinggi dipilih.
15. Election memilih leader; consensus menyepakati nilai/keputusan.
16. Agreement: keputusan sama; validity: nilai sah; termination: proses benar akhirnya memutuskan dengan asumsi model terpenuhi.
17. Node mungkin lambat atau terisolasi, bukan crash.
18. FIFO: urutan dari pengirim; causal: urutan sebab-akibat; total: urutan global sama.
19. Name menyebut, identifier mengidentifikasi unik, address menunjukkan lokasi/titik akses.
20. Resolusi nama menerjemahkan nama ke informasi resource; naming service mengelola pemetaan.
21. Flat tidak hierarkis; hierarchical bertingkat.
22. Identifier opaque tidak mengungkap lokasi.
23. Query disebarkan ke banyak node; sederhana tetapi mahal.
24. Lokasi lama meneruskan ke baru; rantai dapat panjang/putus.
25. Menjadi titik referensi untuk mencari lokasi terkini.
26. Key di-hash dan tanggung jawabnya dibagi ke node; routing table membantu lookup.
27. Hash memetakan key; routing table mengarahkan query.
28. Lookup diarahkan melalui overlay/routing, tidak broadcast ke semua node.
29. Lokasi dapat berubah tanpa mengubah identitas.
30. Resolver memeriksa cache dan meminta record ke DNS hingga mendapat jawaban.
31. Meningkatkan availability, locality, throughput; risiko stale data dan konflik.
32. Update propagation tidak serentak atau ada write concurrent.
33. Linearizability menghormati real-time; sequential consistency hanya harus menghormati urutan program tiap proses.
34. Causal menjaga sebab-akibat; eventual menjamin konvergensi akhirnya.
35. Monotonic reads, monotonic writes, read-your-writes, writes-follow-reads.
36. Replika permanen; tambahan dari server; salinan/cache dari client/proxy.
37. Synchronous menunggu acknowledgement sesuai kebijakan; asynchronous mengakui lebih awal dan berisiko tertinggal.
38. Push mengirim update; pull meminta update.
39. Primary mengurutkan write lalu menyebarkan ke secondary.
40. State awal sama, operasi deterministik, urutan operasi sama.
41. Ya, R+W=6>5 dan 2W=6>5; kedua jenis quorum beririsan.
42. Update dapat tertimpa; timestamp bisa tidak akurat.
43. Saat partition, sistem memilih konsistensi kuat dengan membatasi respons atau tetap merespons dengan potensi data berbeda.
44. CAP memakai consistency yang mendekati linearizability; model lain punya definisi berbeda.
45. Replication untuk salinan aktif; cache untuk akses cepat sementara; backup untuk restore.
46. Fault penyebab; error state salah; failure layanan menyimpang.
47. Berhenti; pesan hilang; terlambat; respons salah; perilaku arbitrer.
48. Crash berhenti tetapi tidak selalu terdeteksi pasti; fail-stop mengasumsikan kegagalan terdeteksi benar.
49. Delay jaringan/overload bisa menyerupai crash.
50. Sinyal berkala bahwa node masih hidup.
51. Kelompok proses dan pengelolaan anggotanya.
52. Flat setara; hierarchical memiliki coordinator.
53. Active semua replica memproses; passive primary memproses dan backup mengikuti.
54. Deteksi, pilih backup sah, fencing/promosi, arahkan client, recovery state.
55. Menentukan jumlah dukungan minimum dan intersection.
56. Snapshot state dan pemulihan ke snapshot sebelumnya.
57. Jeda retry meningkat bertahap; jitter mengacak waktu retry.
58. Menghentikan sementara request ke dependency yang gagal.
59. Liveness mengecek proses hidup; readiness mengecek siap menerima traffic.
60. Dua primary; mitigasi quorum, term/epoch, fencing.
61. Retry tidak boleh menggandakan efek bisnis.
62. Fitur noninti dimatikan sementara fungsi utama tetap tersedia.
63. Replica B stale; gunakan read-your-writes, read primary, synchronous/quorum write, atau version-aware routing.
64. Split-brain; konflik write; gunakan quorum, fencing, epoch, dan leader lease yang benar.
65. Coordinator bisa crash atau jaringan terputus; gunakan election/failover atau protokol terdistribusi yang sesuai.
66. Flat identifier; lookup service/DHT/home node memetakan UUID ke lokasi.
67. Timeout tidak membatalkan operasi; retry dapat menggandakan; gunakan idempotency key/deduplication.
68. Read dari replica yang tersedia meningkatkan availability tetapi dapat stale; quorum dan consistency policy menentukan trade-off.
69. Perlu replikasi state, deteksi, pemilihan, fencing, recovery, dan penanganan retry/duplikasi.
70. Jawaban harus menjelaskan alur normal, failure detection, promosi backup, perlindungan split-brain, dan pemulihan operasi.

---

# 7. Strategi Belajar

## Urutan prioritas

1. **Coordination:** kuasai clock, happened-before, Lamport/Vector Clock, mutual exclusion, election, consensus.
2. **Naming:** pastikan dapat membedakan name/identifier/address dan menjelaskan empat teknik flat-name resolution.
3. **Consistency and Replication:** kuasai perbedaan consistency model, client-centric guarantees, update propagation, primary-based, active replication, quorum, dan CAP.
4. **Fault Tolerance:** kuasai failure model, halting/fail-stop, process resilience, active/passive replication, dan metode resilience.

## Checklist penguasaan

- [ ] Dapat menjelaskan setiap istilah dengan bahasa sendiri.
- [ ] Dapat menggambar alur Cristian, Berkeley, Lamport, dan Vector Clock.
- [ ] Dapat membandingkan centralized, Ricart–Agrawala, dan token-based mutual exclusion.
- [ ] Dapat menggambar Bully dan Ring Election.
- [ ] Dapat membedakan election, mutual exclusion, dan consensus.
- [ ] Dapat membedakan name, identifier, dan address.
- [ ] Dapat menjelaskan broadcasting, forwarding pointers, home-based, dan DHT.
- [ ] Dapat membandingkan linearizability, sequential, causal, dan eventual consistency.
- [ ] Hafal empat client-centric consistency models beserta contoh.
- [ ] Dapat menjelaskan synchronous/asynchronous replication dan push/pull propagation.
- [ ] Dapat menghitung syarat intersection quorum.
- [ ] Dapat menjelaskan CAP ketika terjadi partition.
- [ ] Dapat membedakan fault, error, failure, crash, fail-stop, dan Byzantine.
- [ ] Dapat membandingkan active dan passive replication.
- [ ] Dapat menjelaskan heartbeat, failover, checkpoint, circuit breaker, bulkhead, dan idempotency.
- [ ] Dapat menganalisis skenario split-brain dan stale read.

## Pola menjawab soal uraian

Gunakan struktur berikut agar jawaban tidak berhenti pada hafalan definisi:

1. **Definisi:** apa konsepnya?
2. **Tujuan:** masalah apa yang diselesaikan?
3. **Mekanisme:** bagaimana urutan kerjanya?
4. **Contoh:** berikan skenario sederhana.
5. **Trade-off:** apa kelebihan, kekurangan, atau asumsi yang dibutuhkan?

## Referensi untuk pendalaman

- George Coulouris, Jean Dollimore, Tim Kindberg, dan Gordon Blair, *Distributed Systems: Concepts and Design*, edisi ke-5. Referensi utama untuk naming, coordination, consistency/replication, dan fault tolerance.
- Andrew S. Tanenbaum dan Maarten van Steen, *Distributed Systems*, edisi ke-3. Referensi tambahan untuk arsitektur, komunikasi, koordinasi, konsistensi, dan toleransi kesalahan.
- Leslie Lamport, “Time, Clocks, and the Ordering of Events in a Distributed System” (1978), untuk logical clock dan happened-before.
- Michael J. Fischer, Nancy A. Lynch, dan Michael S. Paterson, “Impossibility of Distributed Consensus with One Faulty Process” (1985), untuk hasil FLP.

> **Pengingat:** kisi-kisi dosen adalah batas cakupan ujian yang paling penting. Materi pengayaan di sini membantu memahami hubungan antarkonsep, tetapi jangan menganggap setiap contoh algoritma pasti keluar. Cocokkan nama algoritma, notasi, dan penekanan dengan materi kelas.
