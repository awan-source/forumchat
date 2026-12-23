# DevForum AI — Forum Chat Multi-Agent Konsultasi Aplikasi & Web

Aplikasi web forum chat interaktif yang mempertemukan **Pelanggan** dengan **3 Agent AI** spesialis dalam satu ruang diskusi:

1. **Nadia — AI Konsultan & CS (`@cs`)**
   - Mengumpulkan data kebutuhan proyek (nama proyek, platform Web/Mobile, target pengguna, timeline/anggaran).
   - Merespon chat pelanggan secara interaktif.
   - Mendeteksi fitur yang belum disebutkan dan menyarankan fitur penting yang kurang.
2. **Raka — UI/UX Designer (`@uiux`)**
   - Memberikan rekomendasi tema visual, palet warna (beserta kode Hex), tipografi, dan tata letak UX yang sesuai dengan domain bisnis pelanggan.
3. **Bima — System Analyst (`@analyst`)**
   - Menganalisis seluruh data dan kebutuhan sistem yang terkumpul.
   - Menghasilkan **Flowchart** visual otomatis menggunakan **Mermaid.js** yang dapat diunduh sebagai file `.svg` maupun disalin kodenya.

## Cara Menjalankan

1. Buka file `index.html` langsung di browser modern (Chrome, Edge, Firefox, Safari) — **tidak memerlukan instalasi dependency**.
   - Atau jalankan menggunakan server lokal agar lebih optimal:
     ```bash
     npx serve .
     ```
     atau dengan Python:
     ```bash
     python -m http.server 8080
     ```
2. Secara bawaan aplikasi menggunakan **Mesin Analisis Lokal** (langsung jalan tanpa API key).
3. *(Opsional)* Jika ingin menghubungkan ke LLM sungguhan (OpenAI / OpenRouter / API kompatibel), klik tombol **⚙️ Pengaturan AI (Opsional)** di sidebar kiri bawah dan masukkan API Key Anda.