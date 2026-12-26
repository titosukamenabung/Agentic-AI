# Laporan Praktikum Agentic AI: LibFlow AI

| | |
|---|---|
| **Nama** | Ezra Tito Saleh |
| **NIM** | 24090076 |
| **Mata kuliah** | Machine Learning, D4 Teknik Informatika UHN |
| **Repo rujukan** | https://github.com/kucingcoder/Agentic-AI |

**Penggunaan AI:** perapian struktur laporan dan catatan verifikasi lokal dibantu asisten AI, sesuai ketentuan integritas akademik.

**Cara pengambilan data:** verifikasi dijalankan langsung di lokal (Windows 11, Python 3.11.9, `.venv`) menggunakan `pytest` dan server FastAPI `http://127.0.0.1:8000`. Pengujian *live chat* DeepSeek/SumoPod belum dijalankan karena tidak memiliki `SUMOPOD_API_KEY`, sehingga pengamatan difokuskan pada hasil *unit test*, struktur kode, serta tangkapan layar tab **Katalog** dan **Kontrol**.

Diambil pada 27-12-2026 (lingkungan lokal tanpa API key).

## Praktikum 1: Menjalankan dan Mengamati Agen

### Lembar pengamatan

| Skenario / Komponen | Hasil Verifikasi Lokal | Status |
|---|---|---|
| Instalasi dependensi | `pip install -e ".[dev]"` di `.venv` Python 3.11.9 | Berhasil |
| Server lokal FastAPI | `python -m app.main` berjalan di `http://127.0.0.1:8000` | Berhasil |
| Tab **Katalog** | Data buku `BK-001`–`BK-010` tampil otomatis dari SQLite | Terverifikasi |
| Tab **Kontrol** | Panel metrik, **Persetujuan Pustakawan**, dan **Alur Terakhir** tampil normal | Kosong (belum ada chat *live*) |
| Chat *live* Skenario A–D | Membutuhkan `SUMOPOD_API_KEY` | Belum diuji lokal |

**Bukti Tangkapan Layar:**
- Tab Katalog: `docs/screenshot/` (menampilkan stok buku *AI Engineering*, *Clean Code*, *Deep Learning*, dll.)
- Tab Kontrol: `docs/screenshot/` (menampilkan indikator Latensi `—`, Token `—`, Tool MCP, Retry, dan antrian *"Tidak ada antrian."*)

### Diskusi

**1. Mengapa tab Kontrol masih kosong (`—`, *"Tidak ada antrian."*, *"Belum ada aktivitas."*)?**
Metrik dan log di tab **Kontrol** baru terisi setelah ada eksekusi agen (*live chat* atau pemanggilan *tool* ke SQLite). Karena `SUMOPOD_API_KEY` belum tersedia, tidak ada sesi chat agen yang dijalankan di server lokal.

**2. Bagaimana sistem memastikan stok tidak berkurang dua kali (idempotensi)?**
Di luar kesadaran LLM, pencegah yang pasti adalah *idempotency key* (hash dari kombinasi identitas transaksi yang disimpan unik di database). Saat diuji tanpa LLM melalui `pytest` (`test_borrow_book_updates_stock_and_is_idempotent`), dua panggilan identik menghasilkan transaksi yang sama dan stok hanya berkurang satu kali.

## Praktikum 2: Membedah Otak Agen dan Menambah Tool

### Telaah Kode & Alur Kerja
- **Koneksi LLM:** diatur di `app/agent/llm.py` menggunakan antarmuka OpenAI-compatible.
- **Orkestrasi Graph:** siklus `retrieve_policy → llm_reason → execute_tools` diatur di `app/agent/graph.py` dengan penyimpanan riwayat di SQLite.
- **MCP Tooling:** *tool* perpustakaan (pencarian buku, status anggota, peminjaman, perpanjangan, ketersediaan ruang, dan booking ruang) diekspos melalui `app/mcp_server/server.py`.

### Hasil Unit Test Bawaan (`pytest`)

```text
platform win32 -- Python 3.11.9, pytest-9.2.0, pluggy-1.7.0
collected 10 items

tests\test_guardrails.py ....       [ 40%]
tests\test_library_service.py ...... [100%]

10 passed in 3.10s
