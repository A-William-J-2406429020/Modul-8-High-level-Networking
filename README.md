# Refleksi Modul-8-High-level-Networking

**1. What are the key differences between unary, server streaming, and bi-directional streaming RPC methods, and in what scenarios would each be most suitable?**
* Unary RPC: Klien mengirim satu request dan menerima satu response. Cocok untuk operasi CRUD standar, sinkronisasi data tunggal, atau pengiriman form.
* Server Streaming RPC: Klien mengirim satu request, server merespons dengan aliran (stream) data yang berkelanjutan. Cocok untuk live feed data saham, mengunduh file besar secara chunk, atau membaca log sistem.
* Bi-directional Streaming RPC: Klien dan server mengirim banyak pesan secara independen melalui satu koneksi yang sama. Cocok untuk aplikasi chat, game online multiplayer, atau kolaborasi dokumen real-time.

**2. What are the potential security considerations involved in implementing a gRPC service in Rust, particularly regarding authentication, authorization, and data encryption?**
* Data Encryption: Penggunaan TLS/mTLS wajib untuk mengenkripsi data di jaringan. Di Rust, ini dikonfigurasi melalui library seperti rustls atau native-tls.
* Authentication & Authorization: Diimplementasikan menggunakan fitur Interceptor pada tonic. Interceptor bertugas mencegat request, mengekstrak token (misal: JWT) dari metadata/header, dan memvalidasi hak akses sebelum meneruskan request.

**3. What are the potential challenges or issues that may arise when handling bidirectional streaming in Rust gRPC, especially in scenarios like chat applications?**
* State Management: Melacak klien yang terhubung membutuhkan sinkronisasi state global yang aman, seperti penggunaan Arc<RwLock<T>> atau Arc<Mutex<T>>.
* Concurrency & Deadlocks: Mempertahankan memory safety berarti harus berhati-hati saat menahan lock selama operasi asinkron (await) agar tidak memicu deadlock pada Tokio runtime.
* Resource Management: Server harus memiliki mekanisme mendeteksi dropped connections dan segera membersihkan memori klien untuk mencegah memory leak.

**4. What are the advantages and disadvantages of using the tokio_stream::wrappers::ReceiverStream for streaming responses in Rust gRPC services?**
* Kelebihan: Memudahkan integrasi antara channel asinkron Tokio (mpsc::channel) dengan antarmuka stream gRPC. Memungkinkan pelemparan data dari berbagai proses background ke dalam transmitter, yang otomatis diteruskan ke klien.
* Kekurangan: Menambah sedikit overhead untuk sinkronisasi. Manajemen kapasitas buffer antrean harus ditangani dengan hati-hati untuk mencegah tersendatnya proses jika consumer terlalu lambat (backpressure).

**5. In what ways could the Rust gRPC code be structured to facilitate code reuse and modularity, promoting maintainability and extensibility over time?**
* Separation of Concerns: Memisahkan controller gRPC dari logika bisnis. Menggunakan arsitektur berlapis seperti layer Delivery (gRPC), Service/Usecase, dan Repository (Database).
* Trait-based Design: Menggunakan trait (abstraksi antarmuka) untuk repository eksternal agar mudah di-mock saat unit testing.
* Cargo Workspace: Untuk proyek skala besar, pecah kode menjadi beberapa crates dalam satu workspace (misal: crate khusus .proto, server, dan client).

**6. In the MyPaymentService implementation, what additional steps might be necessary to handle more complex payment processing logic?**
* Database Integration: Penggunaan transaksi database (ACID) untuk mencegah race condition saat memodifikasi saldo.
* Idempotency Mechanisms: Validasi idempotency_key unik untuk setiap request guna mencegah tagihan ganda (double charge) saat terjadi retry jaringan.
* Robust Error Handling: Menggunakan kode tonic::Status yang deskriptif (seperti invalid_argument atau internal) alih-alih sekadar boolean.

**7. What impact does the adoption of gRPC as a communication protocol have on the overall architecture and design of distributed systems, particularly in terms of interoperability with other technologies and platforms?**
gRPC mendorong adopsi pola Microservices yang lebih terstruktur dengan kontrak (Protobuf) yang kuat. Terkait interoperabilitas, klien frontend (seperti web browser) belum memiliki dukungan native gRPC secara penuh, sehingga membutuhkan proxy (seperti Envoy atau gRPC-Web) sebagai jembatan untuk bisa berkomunikasi dengan server gRPC.

**8. What are the advantages and disadvantages of using HTTP/2, the underlying protocol for gRPC, compared to HTTP/1.1 or HTTP/1.1 with WebSocket for REST APIs?**
* Kelebihan: Mendukung Multiplexing (banyak request/response paralel dalam satu koneksi TCP), kompresi header (HPACK) yang efisien, serta format transfer biner yang hemat bandwidth.
* Kekurangan: Format biner membuatnya tidak human-readable, sehingga sulit di-debug menggunakan tools sederhana seperti telnet atau network tab browser biasa tanpa proses decoding.

**9. How does the request-response model of REST APIs contrast with the bidirectional streaming capabilities of gRPC in terms of real-time communication and responsiveness?**
REST (HTTP/1.1) bersifat stateless dan searah; pembaruan real-time memerlukan Long Polling yang membebani jaringan dan memori. Sebaliknya, gRPC bidirectional streaming mempertahankan satu koneksi persisten yang memungkinkan server langsung melakukan push data ke klien seketika, menghasilkan latensi jauh lebih rendah dan responsivitas tinggi.

**10. What are the implications of the schema-based approach of gRPC, using Protocol Buffers, compared to the more flexible, schema-less nature of JSON in REST API payloads?**
* Protobuf (Schema-based): Menjamin type-safety, ukuran payload biner yang sangat kecil, dan backward/forward compatibility yang terstruktur. Namun, membutuhkan overhead di proses kompilasi kode (build.rs).
* JSON (Schema-less): Lebih fleksibel, tidak butuh kompilasi, dan mudah dibaca manusia. Kekurangannya adalah ukuran payload yang jauh lebih besar (bloated) dan rentan terhadap runtime errors akibat ketidakcocokan tipe data antar layanan.