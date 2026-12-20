# Kebijakan Privasi

Versi 11 — berlaku mulai 15 Desember 2026

> Dokumen ini ditulis oleh pengembang dengan mengacu pada kebijakan-kebijakan berlisensi terbuka. Dokumen ini belum diperiksa oleh pengacara.

> Dokumen ini adalah terjemahan dari Kebijakan Privasi berbahasa Inggris. Terjemahan ini disediakan untuk membantu Anda; jika terjemahan ini berbeda dari teks bahasa Inggris, yang berlaku adalah teks bahasa Inggris.

## 1. Ringkasan

ChoirNote tidak memiliki akun dan tidak mengumpulkan profil pribadi. Partitur Anda tetap berada di perangkat Anda. Foto, atau halaman PDF, hanya keluar dari perangkat Anda untuk dibaca atau diperiksa oleh server pengenalan, yang menghapusnya segera setelah memberikan jawaban. Untuk memeriksa apakah ada dua lagu yang tercampur dalam satu foto, foto dikirim ke server segera setelah Anda menambahkannya. Foto tidak disimpan. Server pengenalan dijalankan oleh pengembang. Aplikasi ini menampilkan iklan yang disediakan oleh Google, dan untuk itu Google mengumpulkan sejumlah informasi dari perangkat Anda (bagian 7). Jika aplikasi mengalami kesalahan, laporan kesalahan singkat, tanpa partitur atau foto Anda, dikirim ke pengembang melalui Google (bagian 5). Pengembang tidak menjalankan analitik sendiri dan tidak menjual data Anda.

## 2. Siapa yang bertanggung jawab

ChoirNote dibuat dan dijalankan oleh satu orang, seorang pengembang perorangan, bukan perusahaan. Pengembang bertanggung jawab atas data yang dijelaskan di sini.

Kontak: jay.lee.public@gmail.com

## 3. Apa yang disimpan di perangkat Anda

- Lagu yang dihasilkan dari foto Anda, dan koreksi Anda.
- Foto aslinya, agar Anda dapat membandingkannya saat mengoreksi.
- Lagu Pustaka yang Anda salin ke partitur Anda sendiri, dan perubahan Anda pada lagu tersebut.
- Sebuah nomor yang dibuat aplikasi secara acak, yang dipakai server untuk menghitung foto Anda (lihat bagian 5).
- Pengaturan Anda (bahasa, warna, suara, koleksi, getar saat disentuh, kunci putar layar).
- Pilihan Anda untuk setiap lagu, seperti tempo.
- File suara dan video yang Anda pilih untuk disimpan, di folder Download perangkat Anda.
- Fakta, tanggal, dan versi persetujuan Anda terhadap ketentuan.

Data ini tetap berada di penyimpanan pribadi aplikasi, kecuali file yang Anda simpan ke folder Download. Pengembang tidak dapat melihat data ini sama sekali. Aplikasi tidak menyalinnya ke pengembang atau ke layanan cloud.

File cadangan hanya dibuat jika Anda memintanya dan hanya dikirim ke tempat yang Anda tuju. File cadangan berisi lagu dan foto Anda.

## 4. Apa yang dikirim ke server pengenalan, dan mengapa

Saat Anda menambahkan partitur, setiap foto, atau setiap halaman PDF yang diubah menjadi gambar, dikirim melalui sambungan terenkripsi ke server pengenalan. Tujuannya adalah mengubahnya menjadi not dan lirik untuk Anda, dan memeriksa apakah sebuah foto memuat lagu kedua (lihat di bawah). Gambar yang besar diperkecil ukurannya terlebih dahulu. Gambar yang sudah kecil dikirim apa adanya, sehingga keterangan yang disimpan ponsel atau kamera Anda di dalam file, seperti tanggal, model perangkat, atau, jika kamera Anda mencatatnya, tempat pengambilan, ikut terkirim; server tidak membaca atau menyimpannya.

Untuk memeriksa apakah ada dua lagu yang tercampur dalam satu foto, setiap foto dikirim ke server segera setelah Anda menambahkannya (beberapa detik kemudian), sebelum Anda meminta foto itu dibaca, bahkan jika kemudian Anda tidak memintanya. Server hanya mencari letak judul lagu di halaman, seperti nomor kidung dan judul, memberi jawaban, lalu langsung menghapus foto. Foto tidak disimpan.

Untuk PDF, teks yang tercetak di halamannya, seperti judul, lirik, dan nama komponis serta penulis lirik, juga dikirim, karena hal itu membantu server membaca lirik dengan benar.

Selain itu dan kode akses milik aplikasi sendiri, tidak ada yang dikirim: tidak ada nama, akun, atau kontak. Server:

- menyimpan foto hanya selama foto sedang dibaca atau diperiksa, lalu menghapusnya,
- mengembalikan not dan lirik yang dikenali ke aplikasi,
- tidak menyimpan salinan foto maupun hasilnya,
- tidak menggunakan foto Anda untuk melatih sistem AI.

Foto hanya dibaca oleh perangkat lunak; tidak ada orang yang melihatnya.

Foto partitur biasanya tidak berisi informasi pribadi. Mohon jangan mengirim foto yang memperlihatkan orang, atau halaman dengan catatan tulisan tangan pribadi yang tidak ingin Anda keluarkan dari perangkat Anda.

Pustaka sudah tersimpan di dalam aplikasi. Membuka, memutar, menyalin, atau mengedit lagu Pustaka tidak mengirim apa pun ke server.

Saat dibuka, aplikasi juga membaca pemberitahuan publik singkat dari GitHub, sebuah layanan penyimpanan file. Pemberitahuan itu mencantumkan lagu Pustaka yang telah ditarik dan versi aplikasi tertua yang masih boleh digunakan. Tidak ada apa pun tentang Anda atau lagu Anda yang dikirim untuk membacanya; seperti pada setiap unduhan, GitHub melihat alamat IP dari permintaan tersebut.

## 5. Rincian teknis permintaan

Seperti pada setiap layanan internet, server dan jaringan di depannya melihat rincian teknis setiap permintaan, seperti waktu dan alamat IP. Server tidak mencatatnya. Server hanya mengingat, selama sekitar satu jam dan di memori kerjanya, berapa banyak foto yang datang dari suatu alamat, agar tidak ada yang dapat membebaninya secara berlebihan. Catatan yang dibuatnya untuk mencari kesalahan tidak berisi alamat maupun bagian apa pun dari foto Anda. Bersama setiap foto, aplikasi juga mengirim sebuah nomor yang dibuatnya secara acak di perangkat Anda. Nomor itu tidak mengatakan apa pun tentang Anda atau perangkat Anda. Server memakainya hanya untuk menghitung foto setiap perangkat secara terpisah, agar orang-orang yang berbagi satu sambungan internet tidak saling menghabiskan jatah, dan server juga melupakan nomor itu setelah sekitar satu jam.

Sambungan mencapai server melalui Cloudflare, sebuah perusahaan jaringan yang melindungi server dari serangan dan beban berlebih. Sambungan terenkripsi dari perangkat Anda berakhir di Cloudflare, yang meneruskan setiap permintaan, termasuk foto, ke server. Karena itu, sistem Cloudflare menangani foto selama dalam perjalanan dan melihat rincian teknis permintaan. Cloudflare melakukan ini berdasarkan kebijakan privasinya sendiri: https://www.cloudflare.com/privacypolicy/

Hal ini digunakan hanya untuk menjaga layanan tetap berjalan dan untuk mencegah penyalahgunaan. Hal ini tidak digunakan untuk mengenali siapa Anda, tidak digabungkan dengan data lain, dan tidak dijual. Perusahaan internet yang mengalirkan sambungan dapat menyimpan catatan mereka sendiri berdasarkan aturan mereka sendiri.

### Laporan kesalahan

Jika terjadi masalah di aplikasi, aplikasi mengirim laporan kesalahan singkat ke pengembang melalui Firebase Crashlytics, sebuah layanan Google, agar kesalahan itu dapat ditemukan dan diperbaiki. Laporan menyebutkan apa yang salah dan di mana dalam kode aplikasi itu sendiri, versi aplikasi, dan layar yang sedang terbuka. Laporan juga menyebutkan beberapa hal tentang perangkat: modelnya, versi sistem, bahasa, memori dan ruang penyimpanan yang masih kosong, serta ke arah mana perangkat diputar. Crashlytics memberi setiap pemasangan aplikasi sebuah nomor acak, agar laporan dari ponsel yang sama dapat dihitung bersama; nomor ini bukan nama Anda dan bukan ID iklan Anda.

Laporan tidak pernah berisi partitur, foto, judul lagu, lirik, atau nama file Anda, maupun jawaban dari server. Teks yang dikutip dalam pesan kesalahan dihapus sebelum laporan dikirim.

Laporan hanya dikirim setelah Anda menyetujui ketentuan ini. Anda dapat menonaktifkannya kapan saja di pengaturan aplikasi, pada Laporan kesalahan; laporan yang belum terkirim lalu dihapus. Google menyimpan laporan selama 90 hari dan menanganinya berdasarkan kebijakan privasinya sendiri: https://policies.google.com/privacy  Cara Firebase menangani data: https://firebase.google.com/support/privacy

## 6. Email yang Anda kirim

Jika Anda menulis kepada pengembang, misalnya untuk bertanya atau melaporkan masalah hak cipta, pengembang menerima alamat email Anda dan apa pun yang Anda tulis. Ini digunakan hanya untuk menjawab Anda dan menangani permintaan Anda. Laporan hak cipta disimpan selama mungkin diperlukan untuk menunjukkan apa yang dilaporkan dan apa yang dilakukan. Pesan lain dihapus jika sudah tidak diperlukan. Anda dapat meminta agar pesan Anda dihapus.

Inti laporan hak cipta dapat diteruskan kepada sumber materi tersebut, sebagaimana dijelaskan dalam Kebijakan Hak Cipta. Data kontak Anda hanya diteruskan jika Anda setuju.

## 7. Iklan

Aplikasi ini menampilkan iklan yang disediakan oleh Google AdMob, sebuah layanan Google. Iklan layar penuh dapat muncul saat Anda membuka aplikasi dan sesekali saat Anda kembali ke daftar partitur Anda, tetapi tidak saat aplikasi sedang membaca partitur dan tidak pada layar tempat Anda membaca dan memainkan partitur. Jika Anda ingin lebih banyak halaman gratis, Anda dapat memilih untuk menonton satu iklan sampai selesai, dan sebagai gantinya aplikasi membaca lebih banyak halaman untuk Anda secara gratis dan sebagian iklan tidak muncul selama beberapa jam. Aplikasi menghitung, hanya di perangkat Anda, berapa halaman yang telah dibacanya untuk Anda hari ini, berapa halaman yang akan dibacanya secara gratis, dan kapan iklan terakhir ditampilkan; hitungan ini tidak dikirim ke mana pun. Partitur, foto, dan judul lagu Anda tidak pernah diberikan kepada Google.

Untuk menampilkan dan menghitung iklan, serta untuk mencegah penipuan, perangkat lunak Google di dalam aplikasi dapat mengumpulkan:

- ID iklan perangkat Anda,
- alamat IP Anda, yang dapat digunakan untuk memperkirakan lokasi kasar (negara atau kota),
- informasi tentang perangkat Anda, seperti model, versi sistem, bahasa, dan ukuran layar,
- iklan mana yang ditampilkan dan apakah Anda menyentuhnya,
- informasi teknis tentang cara kerja perangkat lunak iklan, termasuk kerusakan (crash).

Google menerima informasi ini secara langsung; pengembang tidak melihatnya dan hanya menerima angka total, seperti berapa banyak iklan yang ditampilkan dan berapa penghasilannya. Google menggunakannya berdasarkan kebijakan privasinya sendiri: https://policies.google.com/privacy  Cara Google menggunakan informasi dari aplikasi yang menampilkan iklannya: https://policies.google.com/technologies/partner-sites

Pilihan Anda:

- Jika diwajibkan oleh hukum, aplikasi meminta pilihan Anda sebelum iklan ditampilkan, dan Anda dapat mengubahnya nanti di pengaturan aplikasi.
- Di pengaturan perangkat Anda (Google, lalu Iklan), Anda dapat menyetel ulang atau menghapus ID iklan Anda. Tanpa ID tersebut, iklan tidak didasarkan pada minat Anda.
- Tergantung pada pilihan dan wilayah Anda, iklan dapat didasarkan pada minat Anda atau hanya pada hal-hal umum seperti aplikasi yang sedang Anda gunakan dan lokasi kasar Anda.

Sebagian undang-undang menyebut penyerahan data kepada layanan iklan sebagai "penjualan" atau "berbagi". Pengembang tidak menerima uang untuk data Anda itu sendiri, hanya untuk iklan yang ditampilkan. Jika hukum yang berlaku bagi Anda memberi Anda hak untuk menolak berbagi semacam itu, gunakan pilihan di atas atau tulis kepada pengembang.

## 8. Siapa lagi yang terlibat

- **Hosting dan jaringan.** Server pengenalan berjalan di komputer milik pengembang sendiri, bukan di perusahaan hosting. Perusahaan internet yang menghubungkannya, termasuk Cloudflare, mengalirkan permintaan dan melihat rincian teknis yang dijelaskan di bagian 5.
- **Email.** Alamat kontak adalah alamat Gmail, sehingga pesan yang Anda kirim ditangani oleh Google sebagai penyedia email.
- **Toko aplikasi.** Toko tempat Anda memasang aplikasi menyimpan catatannya sendiri tentang pemasangan dan pembaruan berdasarkan kebijakan privasinya sendiri. Pengembang dapat melihat angka total dari toko, seperti jumlah pemasangan dan laporan kerusakan (crash), tetapi tidak dapat melihat siapa Anda.
- **Pihak berwenang.** Informasi diberikan kepada pihak berwenang hanya jika diwajibkan oleh hukum. Pengembang hanya menyimpan sangat sedikit yang dapat diberikan.

- **Iklan.** Google, sebagaimana dijelaskan di bagian 7.
- **Laporan kesalahan.** Google, melalui Firebase Crashlytics, sebagaimana dijelaskan di bagian 5.
- **Pemberitahuan.** GitHub, yang menyimpan pemberitahuan publik singkat yang dijelaskan di bagian 4.

Selain itu, pengembang tidak menjual, menyewakan, atau membagikan data kepada siapa pun.

## 9. Di mana server berada

Server pengenalan mungkin berada di negara yang berbeda dari negara Anda. Anda dapat menanyakan kepada pengembang di mana server berada saat ini.

ChoirNote digunakan di seluruh dunia. Saat Anda menambahkan partitur, foto Anda dikirim ke server untuk diperiksa dan dibaca, dan setiap kali langsung dihapus di sana sesudahnya. Negara tempat server berada mungkin memiliki aturan perlindungan data yang berbeda dari negara Anda. Karena foto tidak disimpan dan tidak ada profil pribadi yang dibuat, pengembang meyakini bahwa risikonya kecil. Jika Anda tidak ingin foto keluar dari negara Anda, jangan menambahkan partitur melalui foto; Pustaka dan lagu yang sudah ada di perangkat Anda dapat digunakan tanpa server.

## 10. Apa yang tidak dikumpulkan

Aplikasi tidak meminta nama, alamat email, kontak, atau lokasi Anda. Pengembang tidak menjalankan analitik sendiri. Satu-satunya perangkat lunak pihak luar yang mengumpulkan informasi adalah perangkat lunak iklan yang dijelaskan di bagian 7 dan laporan kesalahan yang dijelaskan di bagian 5.

## 11. Izin dan fitur perangkat

- **Kamera dan foto:** aplikasi menggunakan kamera bawaan perangkat Anda atau pemilih gambar. Aplikasi hanya menerima gambar partitur yang Anda pilih.
- **Jaringan:** untuk menghubungi server pengenalan, membaca pemberitahuan, dan memuat iklan.
- **ID iklan:** digunakan oleh perangkat lunak iklan, sebagaimana dijelaskan di bagian 7.
- **Getar:** untuk getar singkat saat disentuh. Anda dapat mematikannya di pengaturan. Tidak ada data yang dikumpulkan.
- **Tetap bekerja di latar belakang:** agar pembacaan foto Anda tidak terputus saat Anda meninggalkan layar. Tidak ada data yang dikumpulkan.
- **Kunci putar layar:** mencegah layar berputar saat Anda berlatih. Tidak ada data yang dikumpulkan.

## 12. File yang Anda bagikan

File lagu, file suara, video, dan file cadangan hanya keluar dari aplikasi saat Anda mengekspor atau membagikannya, melalui fungsi berbagi di perangkat Anda, ke tujuan yang Anda pilih. Apa yang terjadi pada file tersebut di sana diatur oleh layanan itu dan oleh orang yang menerimanya. File lagu yang Anda bagikan hanya berisi not dan lirik; foto Anda tidak dimasukkan ke dalamnya. File cadangan berisi lagu Anda dan foto Anda.

## 13. Berapa lama data disimpan

- **Di perangkat Anda:** sampai Anda menghapus lagu, menghapus data aplikasi, atau mencopot pemasangan aplikasi. File di folder Download dan file cadangan tetap ada sampai Anda sendiri menghapusnya.
- **Foto di server:** hanya selama foto sedang dibaca atau diperiksa.
- **Rincian teknis permintaan:** sekitar satu jam, hanya di memori kerja; lihat bagian 5.
- **Email:** lihat bagian 6.
- **Laporan kesalahan:** disimpan oleh Google selama 90 hari; lihat bagian 5.
- **Informasi iklan:** disimpan oleh Google berdasarkan aturannya sendiri; lihat bagian 7.

## 14. Keamanan

- Foto dikirim melalui sambungan terenkripsi ke Cloudflare, yang meneruskannya ke server (bagian 5).
- Server tidak menyimpan foto atau hasil, sehingga tidak ada simpanan partitur pengguna yang dapat bocor.
- Data di perangkat Anda berada di penyimpanan pribadi aplikasi, yang dilindungi oleh perangkat Anda. Gunakan kunci layar untuk melindunginya.
- File cadangan dan file yang diekspor tidak dienkripsi oleh aplikasi. Simpanlah di tempat yang aman.

Tidak ada sistem yang aman secara sempurna. Jika pengembang mengetahui adanya masalah yang memengaruhi data pengguna, pengembang akan memperbaikinya dan memberi tahu pengguna dengan cara yang sesuai, misalnya di dalam aplikasi atau di halaman kode sumber.

## 15. Pilihan dan hak Anda

Sebagian besar data Anda ada di tangan Anda sendiri:

- **Melihat dan mengubah:** lagu, foto, dan pengaturan Anda ada di aplikasi, tempat Anda dapat melihat dan mengeditnya.
- **Membawa:** buat file cadangan atau bagikan file lagu.
- **Menghapus:** hapus lagu di aplikasi, atau copot pemasangan aplikasi untuk menghapus semua yang tersimpan di dalamnya.

Untuk sedikit data yang mungkin disimpan pengembang (email yang Anda kirim, dan laporan kesalahan), Anda dapat meminta hal-hal berikut kepada pengembang. Untuk informasi yang disimpan Google untuk iklan, gunakan pilihan di bagian 7 atau alat milik Google sendiri.

- keterangan tentang data apa yang disimpan tentang Anda,
- salinan dari data tersebut,
- agar data tersebut diperbaiki,
- agar data tersebut dihapus,
- agar penggunaannya dihentikan atau dibatasi.

Tulis ke jay.lee.public@gmail.com. Pengembang menjawab secepat mungkin, biasanya dalam beberapa hari dan paling lambat dalam satu bulan. Server tidak menyimpan catatan permintaan, sehingga biasanya tidak ada apa pun tentang penggunaan aplikasi oleh Anda yang dapat dicari oleh pengembang.

Menggunakan hak-hak ini tidak dikenakan biaya, dan Anda tidak akan diperlakukan berbeda karena menggunakannya. Tergantung pada tempat tinggal Anda, Anda mungkin juga berhak mengajukan keluhan kepada otoritas perlindungan data setempat.

## 16. Anak-anak

Aplikasi ini dibuat untuk orang dewasa dan tidak ditujukan untuk anak-anak. Iklan dibatasi pada konten yang cocok untuk khalayak umum. Pengembang tidak meminta data pribadi dari siapa pun. Anak-anak sebaiknya menggunakan aplikasi dengan persetujuan orang tua atau wali, sebagaimana dinyatakan dalam Ketentuan Penggunaan. Jika Anda yakin seorang anak telah mengirimkan informasi pribadi kepada pengembang melalui email, tulislah kepada pengembang dan informasi itu akan dihapus.

## 17. Perubahan

Kebijakan ini dapat diperbarui. Nomor versi dan tanggal di bagian atas menunjukkan versi mana yang berlaku. Jika analitik, akun, pencadangan online, server yang menyimpan data, atau layanan iklan lain ditambahkan, kebijakan ini akan diperbarui sebelum versi-versi tersebut dirilis, dan aplikasi akan meminta persetujuan lagi jika perubahannya penting.

## 18. Kontak

Pertanyaan, permintaan, dan keluhan tentang privasi: jay.lee.public@gmail.com

Sebagian diadaptasi dari kebijakan sumber terbuka Basecamp (https://github.com/basecamp/policies) / CC BY 4.0
