# Laporan Pengujian Tahap 8

- Mode jawaban: **templat offline (GEMINI_API_KEY belum diisi)**
- Jumlah pertanyaan: 87 (termasuk 9 dialog berantai)
- Lulus pemeriksaan otomatis: **87/87 (100.0%)**

## Hasil per kategori

| Kategori | Jumlah | Lulus | % |
|---|---|---|---|
| 1_bahan_tersedia | 12 | 12 | 100.0 |
| 2_cuisine | 10 | 10 | 100.0 |
| 3_preferensi | 16 | 16 | 100.0 |
| 4_bahan_alternatif | 11 | 11 | 100.0 |
| 5_pertanyaan_lanjutan | 28 | 28 | 100.0 |
| 6_pengaman_dan_edge | 10 | 10 | 100.0 |

## Kualitas rekomendasi

- Rekomendasi berbasis bahan (12 pertanyaan): rata-rata cakupan bahan pengguna pada resep teratas **0.933**, rata-rata top-3 **0.879** (1.0 = semua bahan pengguna terpakai).
- Kepatuhan filter (negara, diet, preferensi, pantangan): **100.0%** resep yang ditampilkan memenuhi seluruh filter (35 pertanyaan berfilter).

## Kesesuaian jawaban dengan konteks resep

- Jawaban yang dicek: 76; tanpa masalah: **72/76**.
- Sumber jawaban: {'templat': 76, 'baku': 11}.
- **Catatan:** mode offline memakai templat dari hasil retrieval, sehingga pemeriksaan ini belum menguji Gemini. Jalankan ulang dengan GEMINI_API_KEY untuk menilai Gemini.

Jawaban yang ditandai:

- T039 "pengganti santan apa ya?": {"bahan_tidak_ada_di_konteks": ["minyak goreng"]}
- T050 "yang kedua cara bikinnya gimana?": {"bahan_tidak_ada_di_konteks": ["minyak goreng", "bawang bombay"]}
- T059 "kalau tidak ada santan gantinya apa?": {"bahan_tidak_ada_di_konteks": ["minyak goreng"]}
- T078 "gak ada santan, gantinya apa?": {"bahan_tidak_ada_di_konteks": ["minyak goreng"]}

## Pertanyaan yang gagal

Tidak ada.

## Penilaian manual

20 sampel offline telah dinilai oleh satu reviewer. Rata-rata: relevansi **3.50/5**, keakuratan **3.35/5**, kelengkapan **3.20/5**, dan bahasa **3.90/5**. Sampel ini tidak representatif dan bukan ukuran akurasi AI. Lihat `backend/evaluasi/laporan_audit.md` untuk batasan, status mock/live Gemini, serta catatan kualitas.