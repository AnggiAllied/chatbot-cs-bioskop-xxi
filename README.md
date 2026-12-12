# Sore: Chatbot Layanan Pelanggan Bioskop

Chatbot tanya-jawab sederhana untuk layanan pelanggan bioskop, bernama **Sore**.

## Cara kerja
- Pertanyaan pengguna diubah menjadi vektor dengan **TF-IDF** (scikit-learn)
- Dicocokkan dengan daftar tanya-jawab memakai **cosine similarity**
- Jika skor kemiripan di bawah ambang (0,3), chatbot menyatakan tidak mengerti

## Menjalankan
Buka notebook di Google Colab, jalankan sel kodenya, lalu ketik pertanyaan. Ketik `keluar` untuk berhenti.

## Catatan
Proyek latihan, tidak berafiliasi dengan Cinema XXI. Jadwal, harga, dan promo di dalamnya hanyalah data contoh.
