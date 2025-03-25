Welcome to the Menggunakan-model-kecerdasan-Dokumen-bawaan wiki!

Banyak formulir dan dokumen yang ditangani bisnis Anda umum di berbagai perusahaan di berbagai sektor. Misalnya, sebagian besar perusahaan menggunakan faktur dan tanda terima. Microsoft Azure AI Document Intelligence menyertakan model bawaan sehingga Anda dapat menangani jenis dokumen umum dengan mudah.

Anda bekerja untuk perusahaan yang melakukan jajak pendapat untuk perusahaan swasta dan partai politik. Peserta mengirimkan tanggapan mereka sebagai formulir kertas atau sebagai PDF online. Anda telah memutuskan untuk menyebarkan Azure AI Document Intelligence untuk menyederhanakan entri data dan Anda perlu tahu apakah Anda dapat menggunakan model bawaan untuk menghasilkan data yang bermakna dari formulir Anda.

Dalam modul ini, Anda akan mempelajari tentang kemampuan model bawaan di Azure AI Document Intelligence dan cara menggunakannya.

# Tujuan pembelajaran

Di akhir modul ini, Anda akan dapat:

* Identifikasi masalah bisnis yang dapat Anda selesaikan dengan menggunakan model bawaan di Azure AI Document Intelligence.
* Analisis formulir dengan menggunakan model Dokumen Umum, Baca, dan Tata Letak.
* Analisis formulir dengan menggunakan model bawaan keuangan, ID, dan pajak.

# Memahami model bawaan

Model bawaan di Azure AI Document Intelligence memungkinkan Anda mengekstrak data dari formulir dan dokumen umum tanpa melatih model Anda sendiri.

Di perusahaan jajak pendapat Anda, formulir jajak pendapat unik untuk setiap proyek survei, tetapi Anda juga menggunakan faktur dan tanda terima untuk mencatat transaksi keuangan dan Anda memiliki banyak dokumen yang tidak terstruktur. Anda ingin tahu berapa banyak pekerjaan yang diperlukan untuk mengekstrak nama, alamat, jumlah, dan informasi lain dari dokumen ini.

Di sini, Anda mempelajari bagaimana model bawaan dapat membantu Anda menganalisis jenis dokumen umum.

## Apa itu model bawaan?

Pendekatan umum yang digunakan dalam solusi AI adalah menyediakan data sampel dalam jumlah besar dan kemudian melatih model yang dioptimalkan dengan mencoba berbagai fitur data, parameter, dan perlakuan statistik. Kombinasi yang paling memprediksi nilai yang menarik bagi Anda merupakan model terlatih, dan Anda dapat menggunakan model ini untuk memprediksi nilai dari data baru.

Banyak bentuk yang digunakan bisnis dari hari ke hari adalah beberapa jenis yang umum. Misalnya, sebagian besar bisnis menerbitkan atau menerima faktur dan tanda terima. Setiap bisnis yang memiliki karyawan di Amerika Serikat harus menggunakan formulir deklarasi pajak W-2. Anda juga sering memiliki dokumen yang lebih umum yang mungkin ingin Anda ekstrak datanya. Untuk kasus ini, Microsoft membantu Anda dengan menyediakan model bawaan. Model bawaan sudah dilatih pada sejumlah besar jenis bentuk targetnya.

Jika Anda ingin menggunakan Kecerdasan Dokumen untuk mengekstrak data dari salah satu formulir atau dokumen umum ini, Anda dapat memilih untuk menggunakan model bawaan dan Anda tidak perlu melatih model Anda sendiri. Karena Microsoft melatih model ini pada korpus besar contoh, Anda dapat mengharapkannya untuk memberikan hasil yang akurat dan andal saat berhadapan dengan bentuk yang dimaksudkan.

Beberapa model bawaan dilatih pada jenis formulir tertentu:

* Model faktur. Mengekstrak bidang umum dan nilainya dari faktur.
* Model tanda terima. Mengekstrak bidang umum dan nilainya dari tanda terima.
* Model Pajak AS. Model pajak AS terpadu yang dapat diekstrak dari formulir seperti W-2, 1098, 1099, dan 1040.
* Model dokumen ID. Mengekstrak bidang umum dan nilainya dari SIM AS, ID Uni Eropa dan SIM, dan paspor internasional.
* Model kartu nama. Mengekstrak bidang umum dan nilainya dari kartu nama.
* Model kartu asuransi kesehatan. Mengekstrak bidang umum dan nilainya dari kartu asuransi kesehatan.
* Akta nikah. Mengekstrak informasi dari akta nikah.
* Model kartu kredit/debit. Mengekstrak informasi umum dari kartu bank.
* Dokumen hipotek. Mengekstrak informasi dari pengungkapan penutupan hipotek, Aplikasi Pinjaman Perumahan Seragam (Formulir 1003), Penilaian (Formulir 1004), Validasi Pekerjaan (Formulir 1005), dan Ringkasan Penjaminan dan Transmisi Seragam (Formulir 1008).
* Model laporan bank. Mengekstrak informasi rekening termasuk saldo awal dan akhir, detail transaksi dari laporan bank.
* Model Pay Stub. Mengekstrak upah, jam, potongan, gaji bersih, dan bidang rintisan gaji umum lainnya.
* Periksa model. Mengekstrak penerima pembayaran, jumlah, tanggal, dan informasi relevan lainnya dari cek.

Model lain dirancang untuk mengekstrak nilai dari dokumen dengan struktur yang kurang spesifik:

* Baca model. Mengekstrak teks dan bahasa dari dokumen.
* Model dokumen umum. Ekstrak teks, kunci, nilai, entitas, dan tanda pilihan dari dokumen.
* Model tata letak. Mengekstrak informasi teks dan struktur dari dokumen.

## Fitur model bawaan

Model bawaan dirancang untuk mengekstrak berbagai jenis data dari dokumen dan formulir yang dikirimkan pengguna. Untuk memilih model yang tepat untuk kebutuhan Anda, Anda harus memahami fitur-fitur berikut:

* Ekstraksi teks. Semua model bawaan mengekstrak baris teks dan kata-kata dari teks tulisan tangan dan cetak.
* Pasangan nilai kunci. Banyak model mengekstrak rentang teks dalam dokumen yang mengidentifikasi label atau kunci dan respons atau nilainya sebagai pasangan nilai kunci. Misalnya, kunci tipikal mungkin Berat dan nilainya mungkin 31 kg.
* Entitas. Teks yang menyertakan struktur data umum dan lebih kompleks dapat diekstraksi sebagai entitas. Jenis entitas mencakup orang, lokasi, dan tanggal.
* Tanda seleksi. Beberapa model mengekstrak rentang teks yang menunjukkan pilihan sebagai tanda pilihan. Tanda-tanda ini termasuk tombol radio dan kotak centang.
* Tabel. Banyak model dapat mengekstrak tabel dalam bentuk yang dipindai termasuk data yang terkandung dalam sel, jumlah kolom dan baris, serta judul kolom dan baris. Tabel dengan sel gabungan didukung.
* Bidang. Model yang dilatih untuk jenis formulir tertentu mengidentifikasi nilai sekumpulan bidang tetap. Misalnya, model Faktur menyertakan bidang CustomerName dan InvoiceTotal.

Pertimbangkan juga bahwa model bawaan dirancang untuk dan dilatih pada jenis dokumen dan formulir generik. Jika Anda memiliki jenis formulir khusus industri atau unik yang sering Anda gunakan, Anda mungkin dapat memperoleh hasil yang lebih andal dan dapat diprediksi dengan menggunakan model khusus. Namun, model kustom membutuhkan waktu untuk dikembangkan karena Anda harus menginvestasikan waktu dan sumber daya untuk melatihnya pada contoh formulir sebelum Anda dapat menggunakannya. Semakin besar jumlah contoh formulir yang Anda berikan untuk pelatihan, semakin baik model dalam memprediksi konten formulir secara akurat.

## Persyaratan masukan

Model bawaan fleksibel tetapi Anda dapat membantu mereka mengembalikan hasil yang akurat dan bermanfaat dengan mengirimkan satu foto yang jelas atau pemindaian berkualitas tinggi untuk setiap dokumen.

Anda juga harus mematuhi persyaratan ini saat mengirimkan formulir untuk dianalisis:

* File harus dalam format JPEG, PNG, BMP, TIFF, atau PDF. Selain itu, model Baca dapat menerima file Microsoft Office.
* File harus lebih kecil dari 500 MB untuk tingkat standar, dan 4 MB untuk tingkat gratis.
* Gambar harus memiliki dimensi antara 50 x 50 piksel dan 10.000 x 10.000 piksel.
* Dokumen PDF harus memiliki dimensi kurang dari 17 x 17 inci atau ukuran kertas A3.
* Dokumen PDF tidak boleh dilindungi dengan kata sandi.

File PDF dan TIFF dapat memiliki sejumlah halaman, tetapi, di tingkat standar, hanya 2.000 halaman pertama yang dianalisis. Di tingkat gratis, hanya dua halaman pertama yang dianalisis.


# Coba model bawaan dengan Azure AI Document Intelligence Studio

Azure AI Document Intelligence dirancang sebagai layanan web yang dapat Anda panggil menggunakan kode dalam aplikasi kustom Anda. Namun, seringkali membantu untuk menjelajahi model dan bagaimana mereka berperilaku dengan formulir Anda secara visual. Anda dapat melakukan eksperimen tersebut dengan menggunakan [Azure AI Document Intelligence Studio](https://formrecognizer.appliedai.azure.com/studio) dan menggunakan pengalaman untuk membantu merancang dan menulis kode Anda.

Anda dapat memilih salah satu model bawaan di Azure AI Document Intelligence Studio. Microsoft menyediakan beberapa dokumen sampel untuk digunakan dengan setiap model atau Anda dapat menambahkan dokumen Anda sendiri dan menganalisisnya.

![image](https://github.com/user-attachments/assets/5885cb9d-ceb5-4de1-be23-2042aa2b8f28)

# Memanggil model bawaan dengan menggunakan API

Karena Azure AI Document Intelligence mengimplementasikan layanan web RESTful, Anda dapat menggunakan panggilan layanan web dari bahasa apa pun yang mendukungnya. Namun, saat Anda menggunakan Azure AI Document Intelligence API Microsoft, keamanan dan manajemen sesi disederhanakan dan Anda harus menulis lebih sedikit kode.

Azure AI Document Intelligence tersedia untuk:
* C# dan bahasa .NET lainnya.
* Jawa.
* Ular sawah.
* JavaScript.

Setiap kali Anda ingin memanggil Azure AI Document Intelligence, Anda harus mulai dengan menghubungkan dan mengautentikasi dengan layanan di langganan Azure Anda. Untuk membuat koneksi itu, Anda memerlukan:

* Titik akhir layanan. Nilai ini adalah URL tempat layanan dipublikasikan.
* Kunci API. Nilai ini adalah kunci unik yang memberikan akses.

Anda memperoleh kedua nilai ini dari portal Microsoft Azure.

Karena layanan dapat memakan waktu beberapa detik untuk merespons, sebaiknya gunakan panggilan asinkron untuk mengirimkan formulir dan kemudian mendapatkan hasil dari analisis:

```
poller = document_analysis_client.begin_analyze_document(
        "prebuilt-layout", AnalyzeDocumentRequest(url_source=docUrl
    ))
result: AnalyzeResult = poller.result()
```

Detail yang dapat Anda ekstrak dari hasil ini tergantung pada model yang Anda gunakan.

## Pelajari lebih lanjut

* [Apa itu Azure AI Document Intelligence?](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview)
* [Model Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept-model-overview)


# Menggunakan model Dokumen Umum, Baca, dan Tata Letak

Jika Anda ingin mengekstrak teks, bahasa, dan informasi lain dari dokumen dengan struktur yang tidak dapat diprediksi, Anda dapat menggunakan model baca, dokumen umum, atau tata letak.

Di perusahaan polling Anda, pelanggan dan mitra sering mengirimkan spesifikasi, tender, pernyataan kerja, dan dokumen lain dengan struktur yang tidak dapat diprediksi. Anda ingin tahu apakah Azure AI Document Intelligence dapat menganalisis dan mengekstrak nilai dari dokumen ini.

Di sini, Anda akan mempelajari tentang model bawaan yang disediakan Microsoft untuk dokumen umum.

## Menggunakan model baca

Model baca Azure AI Document Intelligence mengekstrak teks cetak dan tulisan tangan dari dokumen dan gambar. Ini digunakan untuk menyediakan ekstraksi teks di semua model bawaan lainnya.

Model baca juga dapat mendeteksi bahasa yang digunakan untuk menulis baris teks dan mengklasifikasikan apakah itu teks tulisan tangan atau cetak.

Model baca mendukung lebih banyak bahasa untuk teks cetak daripada teks tulisan tangan. Periksa [dokumentasi](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/language-support-ocr#read-model) untuk melihat daftar bahasa yang didukung saat ini.

Untuk file PDF atau TIFF multi-halaman, Anda dapat menggunakan parameter dalam permintaan Anda untuk memperbaiki rentang halaman untuk analisis.pages

Model baca sangat ideal jika Anda ingin mengekstrak kata dan baris dari dokumen tanpa struktur tetap atau dapat diprediksi.

## Menggunakan model dokumen umum

Model dokumen umum memperluas fungsionalitas model baca dengan menambahkan deteksi pasangan nilai kunci, entitas, tanda pilihan, dan tabel. Model ini dapat mengekstrak nilai-nilai ini dari dokumen terstruktur, semi-terstruktur, dan tidak terstruktur.

Model dokumen umum adalah satu-satunya model bawaan yang mendukung ekstraksi entitas. Itu dapat mengenali entitas seperti orang, organisasi, dan tanggal dan berjalan melawan seluruh dokumen, bukan hanya pasangan kunci-nilai. Pendekatan ini memastikan bahwa, ketika kompleksitas struktural telah mencegah model mengekstrak pasangan nilai kunci, entitas dapat diekstraksi sebagai gantinya. Namun, ingatlah bahwa terkadang satu bagian teks mungkin mengembalikan pasangan nilai kunci dan entitas.

Jenis entitas yang dapat Anda deteksi meliputi:

* Person. Nama seseorang.
* PersonType. Jabatan atau peran.
* Location. Bangunan, fitur geografis, entitas geopolitik.
* Organization. Perusahaan, badan pemerintah, klub olahraga, band musik, dan kelompok lainnya.
* Event. Pertemuan sosial, peristiwa bersejarah, hari jadi.
* Product. Benda yang dibeli dan dijual.
* Skill. Kemampuan milik seseorang.
* Address. Alamat surat untuk lokasi fisik.
* Phone number. Kode panggilan dan nomor untuk ponsel dan telepon rumah.
* Email. Alamat email.
* URL. Alamat halaman web.
* IP Address. Alamat jaringan untuk perangkat keras komputer.
* DateTime. Tanggal dan waktu kalender.
* Quantity. Pengukuran numerik dengan satuannya.

## Menggunakan model tata letak

Selain mengekstrak teks, model tata letak mengembalikan tanda pilihan dan tabel dari gambar input atau file PDF. Ini adalah model yang bagus untuk digunakan ketika Anda membutuhkan informasi yang kaya tentang struktur dokumen.

Saat Anda mendigitalkan dokumen, itu bisa berada pada sudut yang aneh. Tabel dapat memiliki struktur rumit dengan atau tanpa header, sel yang menjangkau kolom atau baris, dan kolom atau baris yang tidak lengkap. Model tata letak dapat menangani semua kesulitan ini untuk mengekstrak struktur dokumen yang lengkap.

Misalnya, setiap sel tabel diekstraksi dengan:

* Teks isinya.
* Ukuran dan posisi kotak pembatasnya.
* Jika itu adalah bagian dari kolom header.
* Indeks untuk menunjukkan posisi baris dan kolomnya dalam tabel.

Tanda seleksi diekstraksi dengan kotak pembatasnya, indikator keyakinan, dan apakah mereka dipilih atau tidak.

## Pelajari lebih lanjut

* [Dukungan bahasa untuk Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/language-support)
* [Model baca Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept-read)
* [Model dokumen umum Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept-general-document)
* [Model tata letak Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept-layout)

# Menggunakan model keuangan, ID, dan pajak

Azure AI Document Intelligence mencakup beberapa model bawaan yang dilatih pada jenis formulir umum. Anda dapat menggunakan model ini untuk mendapatkan nilai bidang umum dari faktur, tanda terima, kartu nama, dan lainnya.

Di perusahaan jajak pendapat Anda, faktur dan tanda terima sering dikirimkan sebagai foto atau pindaian dokumen kertas. Terkadang pemindaiannya buruk dan kertas kusut atau rusak. Anda ingin tahu apakah Azure AI Document Intelligence dapat memasukkan informasi ini ke dalam database Anda dengan lebih efisien daripada entri data manual.

Di sini, Anda akan mempelajari tentang model bawaan yang menangani dokumen keuangan, identitas, dan pajak.

## Menggunakan model faktur

Bisnis Anda menerbitkan faktur dan menerimanya dari organisasi mitra. Mungkin ada banyak format berbeda di atas kertas atau dalam bentuk digital dan beberapa akan dipindai dengan buruk pada sudut yang aneh atau dari kertas kusut.

Model faktur di Azure AI Document Intelligence dapat menangani tantangan ini dan menggunakan fitur model baca untuk mengekstrak teks dari pemindaian faktur. Selain itu, ini mengekstrak bidang tertentu yang biasa digunakan pada faktur termasuk:

* Nama pelanggan dan ID referensi
* Nomor pesanan pembelian
* Faktur dan tanggal jatuh tempo
* Detail tentang vendor, seperti nama, nomor pajak, alamat fisik.
* Detail serupa tentang pelanggan.
* Alamat penagihan dan pengiriman.
* Jumlah seperti total pajak, total faktur, dan jumlah yang harus dibayar.

Faktur juga menampilkan baris, biasanya dalam tabel, yang masing-masing merupakan satu item yang dibeli. Untuk setiap baris, model faktur mengidentifikasi detail termasuk:

* Deskripsi dan kode produk produk atau layanan yang ditagih.
* Jumlah seperti harga satuan, jumlah item, pajak yang dikenakan, dan total baris.

## Menggunakan model tanda terima

Tanda terima memiliki bidang dan struktur yang mirip dengan faktur, tetapi mencatat jumlah yang dibayarkan, bukan jumlah yang dibebankan. Azure AI Document Intelligence menghadapi tantangan yang sama dengan pemindaian atau digitalisasi yang buruk tetapi dapat mengidentifikasi bidang dengan andal termasuk:

* Detail pedagang seperti nama, nomor telepon, dan alamat.
* Jumlah seperti total tanda terima, pajak, dan tip.
* Tanggal dan waktu transaksi.

Sedangkan untuk faktur, struk sering kali menyertakan tabel barang, yang masing-masing merupakan produk atau jasa yang dibeli. Untuk masing-masing garis ini, model mengenali:

* Nama item.
* Jumlah barang yang dibeli.
* Harga satuan barang.
* Harga total untuk jumlah itu.

> Di Azure AI Document Intelligence v3.0 dan yang lebih baru, model tanda terima mendukung pemrosesan tanda terima hotel satu halaman. Jika tanda terima diklasifikasikan sebagai tanda terima hotel, model mengekstrak bidang tambahan yang relevan seperti tanggal kedatangan dan keberangkatan.

## Menggunakan model dokumen ID

Model dokumen ID dilatih untuk menganalisis dua jenis dokumen identitas:

* SIM Amerika Serikat.
* Paspor internasional.

Model dokumen ID dapat mengekstrak bidang termasuk:

* Nama depan dan belakang.
* Informasi pribadi seperti jenis kelamin, tanggal lahir, dan kewarganegaraan.
* Negara dan wilayah tempat dokumen itu diterbitkan.
* Nomor unik seperti nomor dokumen dan zona yang dapat dibaca mesin.
* Dukungan, pembatasan, dan klasifikasi kendaraan.

> Karena sebagian besar data yang diekstraksi oleh model dokumen ID bersifat pribadi, itu bersifat sensitif dan tercakup dalam undang-undang perlindungan data di sebagian besar yurisdiksi. Pastikan Anda memiliki izin dari individu tersebut untuk menyimpan data mereka dan mematuhi semua persyaratan hukum dalam cara Anda menangani informasi ini.

## Menggunakan model kartu nama

Kartu nama adalah cara populer untuk bertukar informasi kontak dengan cepat dan sering kali menyertakan branding, font yang tidak biasa, dan elemen desain grafis. Bidang yang dapat diekstrak oleh model kartu nama meliputi:

* Nama depan dan belakang.
* Alamat pos.
* Alamat email dan situs web.
* Berbagai nomor telepon

## Menggunakan model bawaan lainnya

Azure AI Document Intelligence menawarkan beberapa model bawaan, dengan model baru yang dirilis secara teratur. Sebelum melatih model kustom, ada baiknya memverifikasi apakah kasus penggunaan Anda dapat dianalisis secara akurat dengan salah satu model bawaan ini. Menggunakan model bawaan akan mendapat manfaat dari pengujian yang ketat, versi model yang diperbarui, dan pengurangan biaya dibandingkan dengan model kustom.

## Pelajari lebih lanjut
* [Gambaran umum model Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept-model-overview)

# Latihan - Menganalisis dokumen menggunakan Azure AI Document Intelligence

Unit ini termasuk lab untuk diselesaikan.

![image](https://github.com/user-attachments/assets/e3f15f7f-5f20-4f3a-9523-d49d3a278f18)

## Ringkasan

Ada banyak jenis dokumen yang umum untuk sebagian besar bisnis dan Azure AI Document Intelligence menyertakan model bawaan untuk menanganinya. Jika Anda memiliki kumpulan formulir yang ingin dianalisis, Anda dapat mengekstrak data dengan menggunakan model bawaan ini dan Anda tidak perlu melatih model Anda sendiri. Anda dapat memulai dan menjalankan dengan sangat cepat dengan mengirimkan foto dan pindaian ke model bawaan yang paling sesuai.

Sekarang setelah Anda menyelesaikan modul ini, Anda dapat:

* Identifikasi masalah bisnis yang dapat Anda selesaikan dengan menggunakan model bawaan di Azure AI Document Intelligence.
* Analisis formulir dengan menggunakan model Dokumen Umum, Baca, dan Tata Letak.
* Analisis formulir dengan menggunakan model bawaan keuangan, ID, dan pajak.

Pelajari lebih lanjut

* [Apa itu Azure AI Document Intelligence?](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/overview)
* [Model Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/concept-model-overview)
* [Dukungan bahasa untuk Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/language-support)
* [Model baca Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/concept-read)
* [Model dokumen umum Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/concept-general-document)
* [Model tata letak Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/concept-layout)
* [Model faktur Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/concept-invoice)
* [Model tanda terima Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/concept-receipt)
* [Model dokumen ID Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/concept-id-document)
* [Model kartu nama Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/concept-business-card)
* [Model Azure AI Document Intelligence W-2](https://learn.microsoft.com/en-us/azure/applied-ai-services/form-recognizer/concept-w2)

