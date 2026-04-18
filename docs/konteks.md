Siap, men. Ini rincian lengkap ala **EDP Engineer GITS.id** yang bisa lo langsung _copas_ ke Notion. Gue bikin strukturnya modular supaya lo bisa pakai tiap bagian sebagai **Master Prompt** buat AI lo (Cursor/Claude).

---

## 📑 Project: Enterprise Payroll Engine (PT INSP)

### 1. Business Requirement Document (BRD)

Fokus pada **compliance** dan **automation** untuk operasional pabrik skala besar.

- **Modul Karyawan:** Manajemen profil, riwayat jabatan, status pajak (PTKP), dan integrasi rekening bank.
- **Engine 3-Shift:** Logika otomatis untuk Shift 1, 2, dan 3. Harus bisa handle _crossing day_ (masuk jam 11 malam, pulang jam 7 pagi) tanpa _double counting_ hari.
- **Overtime & Holiday Engine:** \* Otomatisasi rumus lembur Depnaker (1.5x jam pertama, 2x jam berikutnya).
  - Logika tarif khusus untuk **Libur Nasional** dan **Hari Minggu**.
- **Compliance Pajak & BPJS:**
  - Perhitungan **PPh 21 skema TER (Tarif Efektif Rata-rata)** terbaru 2024.
  - Potongan BPJS Kesehatan & Ketenagakerjaan sesuai plafon gaji terbaru.
- **Reporting:** Generate Slip Gaji PDF, Bank Transfer File (CSV/Excel), dan Rekap Gaji Bulanan.

---

### 2. Tech Stack & Infrastructure

Gue kasih opsi **Go (Golang)** buat performa tinggi, tapi tetep _enterprise-ready_.

- **Backend:** **Go (Golang)** dengan Framework **Gin** atau **Echo**.
  - _Kenapa:_ Super cepat untuk _processing_ ribuan data absen secara _concurrent_.
- **Frontend:** **React.js + Tailwind CSS + ShadcnUI**.
  - _Kenapa:_ Standar modern, UI bersih, dan komponen tabelnya kuat buat data banyak.
- **Database:** **PostgreSQL**.
  - _Kenapa:_ Relasional, gratis, dan sangat kuat untuk urusan integritas data finansial.
- **Infra:** **Docker + On-Premise Server**.
  - _Kenapa:_ Data pabrik sensitif, lebih aman ditaruh di server lokal mereka sendiri.

---

### 3. Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    M_KARYAWAN ||--o{ T_ABSENSI : "logs"
    M_KARYAWAN ||--o{ T_PAYROLL : "receives"
    M_SHIFT ||--o{ T_ABSENSI : "refers"
    T_ABSENSI ||--o{ T_LEMBUR : "calculates"
    T_PAYROLL ||--|{ T_PAYROLL_ITEM : "details"

    M_KARYAWAN {
        string nik PK
        string nama
        decimal gaji_pokok
        string status_ptkp
    }
    T_ABSENSI {
        int id PK
        string nik FK
        datetime check_in
        datetime check_out
        date work_date
    }
    T_LEMBUR {
        int id PK
        int absensi_id FK
        float jam_lembur
        string tipe_hari "Kerja/Libur"
    }
    T_PAYROLL {
        int id PK
        string nik FK
        string periode "MM-YYYY"
        decimal total_thp
    }
```

---

### 4. Folder Structure (Project Architecture)

Pakai pola **Clean Architecture** (Standard GITS/Enterprise):

```text
/cmd/api            # Entry point aplikasi
/internal
  /delivery         # Layer Transport (HTTP Handlers)
  /usecase          # Layer Business Logic (Hitung Gaji, Lembur)
  /repository       # Layer Data Access (SQL Queries)
  /entity           # Layer Domain Models (Structs)
/pkg                # Shared libraries (PDF generator, Hash, dll)
/migrations         # SQL migration files
docker-compose.yaml
```

---

### 5. Master Prompt for Cursor/Claude

> _"Act as a Senior Backend Engineer. I'm building a Payroll System for PT INSP using Go (Golang) and PostgreSQL. Follow Clean Architecture. Create a domain entity for 'Karyawan' and 'Payroll' including logic for PPh 21 TER 2024. The system must handle 3 shifts and overtime calculations. Generate the database schema and a sample use case for calculating monthly take-home pay."_

---

**Tips Terakhir:**
Karena ini PT besar, biasanya mereka rewel soal **Audit Trail**. Di tiap tabel, pastiin lo kasih kolom `created_by`, `updated_by`, dan `deleted_at`. Jadi kalau ada angka yang berubah, ketahuan siapa admin yang "mainin" gajinya.

Gimana, rincian ini udah cukup rapi buat masuk Notion lo, atau ada bagian teknis yang mau di-_deep dive_ lagi?
