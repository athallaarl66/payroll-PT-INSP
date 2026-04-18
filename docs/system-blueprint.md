# 🏭 System Blueprint — Enterprise Payroll Engine PT INSP

> **Dokumen ini mencakup:** BRD · ERD · Infrastructure Diagram · System Architecture · Data Flow
>
> **Stack:** Go (Golang) · PostgreSQL · React.js · Docker · On-Premise Server
>
> **Last Updated:** 2026-04-18

---

## 📑 Table of Contents

1. [Business Requirement Document (BRD)](#1-business-requirement-document-brd)
2. [Entity Relationship Diagram (ERD)](#2-entity-relationship-diagram-erd)
3. [Infrastructure Diagram](#3-infrastructure-diagram)
4. [System Architecture](#4-system-architecture)
5. [Data Flow Diagram](#5-data-flow-diagram)
6. [Shift & Overtime Logic](#6-shift--overtime-logic)
7. [Tax & BPJS Calculation Flow](#7-tax--bpjs-calculation-flow)
8. [API Endpoint Map](#8-api-endpoint-map)

---

## 1. Business Requirement Document (BRD)

### 1.1 Executive Summary

| Field         | Detail                                                          |
| ------------- | --------------------------------------------------------------- |
| **Project**   | Enterprise Payroll Engine                                       |
| **Client**    | PT INSP (Perusahaan Industri Skala Besar)                       |
| **Scope**     | Full-cycle payroll automation: absensi → hitung gaji → laporan  |
| **Compliance** | UU Ketenagakerjaan No. 13/2003, PMK-168/2023 (TER PPh 21)     |
| **Delivery**  | On-Premise + Docker, zero cloud dependency                      |

---

### 1.2 Functional Requirements

#### 📦 Modul 1 — Manajemen Karyawan

| ID     | Requirement                                              | Priority |
| ------ | -------------------------------------------------------- | -------- |
| KAR-01 | CRUD profil karyawan (NIK, nama, jabatan, department)    | High     |
| KAR-02 | Manajemen riwayat jabatan & salary history               | High     |
| KAR-03 | Konfigurasi status PTKP (TK/0, K/1, K/2, K/3, dll)      | High     |
| KAR-04 | Integrasi informasi rekening bank untuk transfer gaji    | Medium   |
| KAR-05 | Upload & manajemen dokumen karyawan (KTP, NPWP, BPJS)   | Low      |

#### ⏰ Modul 2 — Engine 3-Shift & Absensi

| ID     | Requirement                                                             | Priority |
| ------ | ----------------------------------------------------------------------- | -------- |
| ABS-01 | Input absensi via fingerprint / manual override oleh HRD               | High     |
| ABS-02 | Logika shift crossing-day (Shift 3: 23:00–07:00 tanpa double-count)    | High     |
| ABS-03 | Deteksi keterlambatan dan pulang cepat dengan toleransi configurable    | High     |
| ABS-04 | Flag otomatis hari libur nasional berdasarkan kalender                  | High     |
| ABS-05 | Rekap kehadiran bulanan per karyawan                                    | Medium   |

#### 🕐 Modul 3 — Lembur & Holiday Engine

| ID     | Requirement                                                             | Priority |
| ------ | ----------------------------------------------------------------------- | -------- |
| LMB-01 | Kalkulasi lembur hari kerja: 1.5x (jam ke-1), 2x (jam berikutnya)      | High     |
| LMB-02 | Kalkulasi lembur hari Minggu: 2x (7 jam pertama), 3x (selebihnya)      | High     |
| LMB-03 | Kalkulasi lembur hari libur nasional: tarif khusus Depnaker             | High     |
| LMB-04 | Batas maksimum lembur 4 jam/hari (PP No. 35/2021)                      | Medium   |
| LMB-05 | Approval flow lembur (supervisor → HRD)                                 | Medium   |

#### 💰 Modul 4 — Payroll Engine

| ID     | Requirement                                                             | Priority |
| ------ | ----------------------------------------------------------------------- | -------- |
| PAY-01 | Kalkulasi gaji pokok + tunjangan tetap & tidak tetap                    | High     |
| PAY-02 | PPh 21 skema TER (Tarif Efektif Rata-rata) PMK-168/2023                 | High     |
| PAY-03 | Potongan BPJS Kesehatan: 1% karyawan, 4% perusahaan (plafon 12jt)      | High     |
| PAY-04 | Potongan BPJS Ketenagakerjaan: JHT 2%, JP 1%, JKK, JKM                 | High     |
| PAY-05 | Kalkulasi Take-Home Pay (THP) final                                     | High     |
| PAY-06 | Lock payroll periode (tidak bisa edit setelah approved)                 | High     |

#### 📊 Modul 5 — Reporting & Export

| ID     | Requirement                                                             | Priority |
| ------ | ----------------------------------------------------------------------- | -------- |
| RPT-01 | Generate Slip Gaji PDF per karyawan                                     | High     |
| RPT-02 | Bank Transfer File (CSV format BCA/Mandiri)                             | High     |
| RPT-03 | Rekap Gaji Bulanan (Excel)                                              | Medium   |
| RPT-04 | Laporan PPh 21 (e-SPT format)                                           | Medium   |
| RPT-05 | Dashboard ringkasan payroll periode berjalan                            | Low      |

---

### 1.3 Non-Functional Requirements

| Category        | Requirement                                                       |
| --------------- | ----------------------------------------------------------------- |
| **Performance** | Proses payroll 1.000 karyawan < 30 detik                         |
| **Security**    | Role-based access (Admin HRD, Finance, SuperAdmin)                |
| **Audit Trail** | Semua mutasi data tercatat: `created_by`, `updated_by`, `deleted_at` |
| **Availability**| 99.5% uptime selama jam kerja (07:00–17:00 WIB)                  |
| **Data Backup** | Automated daily backup ke NAS on-premise                          |

---

## 2. Entity Relationship Diagram (ERD)

> ERD lengkap dengan Audit Trail, tabel referensi, dan semua relasi.

```mermaid
erDiagram
    %% ── MASTER DATA ──────────────────────────────────────────
    M_KARYAWAN {
        uuid     id              PK
        string   nik             "Nomor Induk Karyawan - UNIQUE"
        string   nama_lengkap
        string   jabatan
        string   department
        string   status_kerja    "AKTIF | RESIGN | SUSPEND"
        decimal  gaji_pokok
        string   status_ptkp     "TK0 | K0 | K1 | K2 | K3"
        string   npwp
        string   no_bpjs_kes
        string   no_bpjs_tk
        string   bank_name
        string   bank_account
        date     tanggal_masuk
        string   created_by
        string   updated_by
        timestamp deleted_at
    }

    M_SHIFT {
        int      id              PK
        string   nama_shift      "Shift 1 | Shift 2 | Shift 3"
        time     jam_masuk
        time     jam_keluar
        boolean  crossing_day    "true jika lintas tengah malam"
        int      toleransi_menit "Toleransi keterlambatan"
    }

    M_JABATAN {
        int      id              PK
        string   kode_jabatan
        string   nama_jabatan
        string   level           "Staff | SPV | Manager | Director"
        decimal  tunjangan_jabatan
    }

    M_HARI_LIBUR {
        int      id              PK
        date     tanggal
        string   keterangan
        string   tipe            "NASIONAL | CUTI_BERSAMA"
    }

    M_TUNJANGAN {
        int      id              PK
        string   nama_tunjangan
        string   tipe            "TETAP | TIDAK_TETAP"
        decimal  nominal
        boolean  kena_pajak
    }

    %% ── TRANSAKSIONAL ────────────────────────────────────────
    T_ABSENSI {
        uuid     id              PK
        uuid     karyawan_id     FK
        int      shift_id        FK
        datetime check_in
        datetime check_out
        date     work_date
        int      terlambat_menit
        string   status          "HADIR | SAKIT | ALPHA | IZIN | CUTI"
        string   keterangan
        string   created_by
        timestamp deleted_at
    }

    T_LEMBUR {
        uuid     id              PK
        uuid     absensi_id      FK
        uuid     karyawan_id     FK
        date     tanggal
        float    jam_lembur
        string   tipe_hari       "KERJA | MINGGU | LIBUR_NASIONAL"
        decimal  upah_lembur
        string   status_approval "PENDING | APPROVED | REJECTED"
        string   approved_by
        string   created_by
        timestamp deleted_at
    }

    T_PAYROLL {
        uuid     id              PK
        uuid     karyawan_id     FK
        string   periode         "MM-YYYY"
        decimal  gaji_pokok
        decimal  total_tunjangan
        decimal  total_lembur
        decimal  bruto
        decimal  potongan_bpjs_kes
        decimal  potongan_bpjs_tk
        decimal  potongan_pph21
        decimal  total_potongan
        decimal  total_thp
        string   status          "DRAFT | APPROVED | PAID"
        string   approved_by
        timestamp paid_at
        string   created_by
        string   updated_by
        timestamp deleted_at
    }

    T_PAYROLL_ITEM {
        uuid     id              PK
        uuid     payroll_id      FK
        string   tipe            "PENDAPATAN | POTONGAN"
        string   nama_item
        decimal  nominal
        string   keterangan
    }

    T_RIWAYAT_JABATAN {
        uuid     id              PK
        uuid     karyawan_id     FK
        string   jabatan_lama
        string   jabatan_baru
        decimal  gaji_lama
        decimal  gaji_baru
        date     tanggal_efektif
        string   keterangan
        string   created_by
    }

    T_SLIP_GAJI {
        uuid     id              PK
        uuid     payroll_id      FK
        string   file_path
        timestamp generated_at
        string   generated_by
    }

    %% ── RELASI ───────────────────────────────────────────────
    M_KARYAWAN    ||--o{ T_ABSENSI        : "melakukan"
    M_KARYAWAN    ||--o{ T_PAYROLL        : "menerima"
    M_KARYAWAN    ||--o{ T_LEMBUR         : "mengajukan"
    M_KARYAWAN    ||--o{ T_RIWAYAT_JABATAN: "memiliki"
    M_SHIFT       ||--o{ T_ABSENSI        : "digunakan oleh"
    T_ABSENSI     ||--o{ T_LEMBUR         : "menjadi dasar"
    T_PAYROLL     ||--|{ T_PAYROLL_ITEM   : "terdiri dari"
    T_PAYROLL     ||--o| T_SLIP_GAJI      : "menghasilkan"
```

---

## 3. Infrastructure Diagram

> On-premise deployment menggunakan Docker Compose. Tidak ada ketergantungan cloud.

```mermaid
graph TB
    subgraph CLIENT["🖥️ Client Layer"]
        BR[Web Browser]
    end

    subgraph ONPREMISE["🏭 On-Premise Server — PT INSP"]
        subgraph DOCKER["Docker Engine"]
            subgraph FE_SVC["Frontend Service"]
                NGINX[NGINX\nPort: 80 / 443]
                REACT[React.js App\nStatic Files]
                NGINX --> REACT
            end

            subgraph BE_SVC["Backend Services"]
                API[Go API Server\nGin Framework\nPort: 8080]
                WORKER[Go Background Worker\nPayroll Calculator\nGoroutine Pool]
            end

            subgraph DATA_SVC["Data Layer"]
                PG[(PostgreSQL 16\nPort: 5432\nMain Database)]
                REDIS[(Redis\nPort: 6379\nSession & Cache)]
            end

            subgraph UTIL_SVC["Utility Services"]
                PDF[PDF Generator\nwkhtmltopdf]
                MINIO[MinIO\nPort: 9000\nFile Storage]
            end
        end

        subgraph STORAGE["Physical Storage"]
            NAS[NAS Drive\nDaily Backup\n90 days retention]
        end
    end

    subgraph FINGERPRINT["🔌 Peripheral"]
        FP[Fingerprint Machine\nZKTeco / Realtime]
    end

    %% Connections
    BR -- "HTTPS Port 443" --> NGINX
    NGINX -- "Reverse Proxy\n/api/*" --> API
    API -- "SQL Query" --> PG
    API -- "Cache/Session" --> REDIS
    API -- "Spawn Job" --> WORKER
    WORKER -- "SQL Write" --> PG
    WORKER -- "Generate PDF" --> PDF
    PDF -- "Store File" --> MINIO
    FP -- "REST API Push\natau CSV Import" --> API
    PG -- "pg_dump CronJob" --> NAS
    MINIO -- "Backup Sync" --> NAS
```

### 3.1 Docker Compose Services

```mermaid
graph LR
    subgraph COMPOSE["docker-compose.yaml"]
        direction TB
        A[nginx:alpine\nPort 80:80, 443:443]
        B[payroll-api:latest\nPort 8080:8080]
        C[payroll-worker:latest\nInternal only]
        D[postgres:16-alpine\nPort 5432:5432]
        E[redis:7-alpine\nPort 6379:6379]
        F[minio/minio\nPort 9000:9000]
    end

    NET[payroll_net\nBridge Network]
    VOL_PG[Volume: postgres_data]
    VOL_MINIO[Volume: minio_data]

    A --- NET
    B --- NET
    C --- NET
    D --- NET
    E --- NET
    F --- NET
    D -.->|persists| VOL_PG
    F -.->|persists| VOL_MINIO
```

### 3.2 Server Specification (Recommended)

| Component | Minimum Spec                        | Recommended Spec                     |
| --------- | ----------------------------------- | ------------------------------------ |
| **CPU**   | Intel Xeon E-2200 (4 Core)         | Intel Xeon Silver (8 Core)           |
| **RAM**   | 16 GB DDR4 ECC                      | 32 GB DDR4 ECC                       |
| **Storage** | 500 GB SSD SATA (OS + Docker)     | 1 TB NVMe SSD (OS) + 4 TB HDD (Data) |
| **Network** | 100 Mbps LAN                      | 1 Gbps managed switch                |
| **OS**    | Ubuntu Server 22.04 LTS             | Ubuntu Server 22.04 LTS              |
| **NAS**   | 4 TB (90-day backup retention)      | 8 TB RAID-1 (redundant)              |

---

## 4. System Architecture

> Menggunakan **Clean Architecture** pattern. Setiap layer memiliki dependency hanya ke dalam (inward).

```mermaid
graph TB
    subgraph DELIVERY["🌐 Delivery Layer (HTTP)"]
        direction LR
        H_KAR[KaryawanHandler]
        H_ABS[AbsensiHandler]
        H_LMB[LemburHandler]
        H_PAY[PayrollHandler]
        H_RPT[ReportHandler]
        MW[Middleware\nAuth · RateLimit · Logger]
    end

    subgraph USECASE["⚙️ UseCase Layer (Business Logic)"]
        direction LR
        UC_KAR[KaryawanUseCase]
        UC_ABS[AbsensiUseCase]
        UC_LMB[LemburUseCase]
        UC_PAY[PayrollUseCase]
        UC_RPT[ReportUseCase]
    end

    subgraph DOMAIN["📐 Domain Layer (Core)"]
        direction LR
        ENT[Entities\nKaryawan · Payroll\nAbsensi · Lembur]
        IFACE[Repository Interfaces\nIKaryawanRepo\nIPayrollRepo · ...]
        SVC[Domain Services\nShiftCalculator\nOvertimeEngine\nTaxCalculator]
    end

    subgraph REPO["🗄️ Repository Layer (Data)"]
        direction LR
        R_KAR[KaryawanRepository]
        R_ABS[AbsensiRepository]
        R_PAY[PayrollRepository]
        R_RPT[ReportRepository]
    end

    subgraph INFRA["🔧 Infrastructure Layer"]
        direction LR
        PG[(PostgreSQL)]
        REDIS[(Redis)]
        MINIO[(MinIO)]
        PDF_GEN[PDF Generator]
    end

    %% Flow
    DELIVERY --> USECASE
    USECASE --> DOMAIN
    USECASE --> REPO
    REPO --> INFRA
    DOMAIN -.->|implement| REPO

    style DELIVERY fill:#1e3a5f,color:#fff
    style USECASE fill:#1a4731,color:#fff
    style DOMAIN  fill:#4a1942,color:#fff
    style REPO    fill:#4a3200,color:#fff
    style INFRA   fill:#1a1a1a,color:#fff
```

### 4.1 Request Flow (HTTP Lifecycle)

```mermaid
sequenceDiagram
    actor User as 👤 HRD User
    participant NGINX as NGINX
    participant MW as Middleware
    participant Handler as Handler
    participant UC as UseCase
    participant DS as Domain Service
    participant Repo as Repository
    participant DB as PostgreSQL
    participant Cache as Redis

    User->>NGINX: POST /api/payroll/run {periode}
    NGINX->>MW: Forward Request
    MW->>MW: JWT Validate + Role Check
    MW->>Handler: Authorized Request
    Handler->>UC: RunPayroll(periode)
    UC->>Cache: Check cache(karyawan_aktif)
    Cache-->>UC: Cache Miss
    UC->>Repo: GetAllActiveKaryawan()
    Repo->>DB: SELECT * FROM m_karyawan WHERE status='AKTIF'
    DB-->>Repo: []Karyawan
    Repo-->>UC: []Karyawan
    loop Setiap Karyawan
        UC->>DS: CalculateSalary(karyawan, periode)
        DS->>DS: HitungGajiPokok()
        DS->>DS: HitungLembur()
        DS->>DS: HitungPPh21TER()
        DS->>DS: HitungBPJS()
        DS-->>UC: PayrollResult
        UC->>Repo: SavePayroll(PayrollResult)
        Repo->>DB: INSERT INTO t_payroll ...
    end
    UC->>Cache: Set cache(payroll_summary, periode)
    UC-->>Handler: Success{total_karyawan, total_biaya}
    Handler-->>User: 200 OK {summary}
```

---

## 5. Data Flow Diagram

### 5.1 Alur Data Input Absensi → Payroll

```mermaid
flowchart TD
    A([🔌 Fingerprint Machine]) -->|Push API / CSV Upload| B[Absensi Ingestion Service]
    B --> C{Validasi Data}
    C -->|Invalid| D[❌ Error Log & Notifikasi HRD]
    C -->|Valid| E[Simpan T_ABSENSI]
    E --> F[Deteksi Shift & Crossing-Day Logic]
    F --> G{Hari Libur?}
    G -->|Ya| H[Flag: LIBUR_NASIONAL / MINGGU]
    G -->|Tidak| I[Flag: HARI_KERJA]
    H --> J[Overtime Engine]
    I --> J
    J --> K{Ada Lembur?}
    K -->|Ya - Kerja| L[1.5x jam ke-1\n2x jam berikutnya]
    K -->|Ya - Minggu| M[2x 7 jam pertama\n3x jam berikutnya]
    K -->|Ya - Libur Nasional| N[Tarif Depnaker\nKhusus]
    K -->|Tidak| O[Simpan T_ABSENSI tanpa lembur]
    L --> P[Simpan T_LEMBUR]
    M --> P
    N --> P
    O --> Q
    P --> Q[Rekap Absensi Bulanan]
    Q --> R([▶️ Trigger Payroll Run])
```

### 5.2 Alur Kalkulasi Payroll

```mermaid
flowchart TD
    START([▶️ Payroll Run — MM-YYYY]) --> A[Ambil Data Karyawan Aktif]
    A --> B[Loop: Per Karyawan]
    B --> C[Hitung Komponen Pendapatan]
    C --> C1[Gaji Pokok]
    C --> C2[Tunjangan Tetap\nMakan · Transport · dll]
    C --> C3[Total Upah Lembur\ndari T_LEMBUR]
    C1 & C2 & C3 --> D[∑ BRUTO]
    D --> E[Hitung Potongan BPJS]
    E --> E1[BPJS Kesehatan 1%\nPlafon gaji Rp 12 juta]
    E --> E2[BPJS JHT 2%]
    E --> E3[BPJS JP 1%]
    E1 & E2 & E3 --> F[∑ Total Potongan BPJS]
    D --> G[Hitung PPh 21 TER]
    G --> G1{Cek Status PTKP}
    G1 -->|TK/0| G2[Tarif TER Kategori A]
    G1 -->|K/0–K/3| G3[Tarif TER Kategori B]
    G2 & G3 --> G4[PPh 21 = Bruto × TER Rate]
    F & G4 --> H[∑ Total Potongan]
    D --> I[THP = BRUTO − Total Potongan]
    H --> I
    I --> J[Simpan T_PAYROLL + T_PAYROLL_ITEM]
    J --> K{Semua karyawan selesai?}
    K -->|Tidak| B
    K -->|Ya| L[Generate Payroll Summary]
    L --> M[Status: DRAFT → Menunggu Approval]
    M --> N{Finance Approval?}
    N -->|Reject| O[Revisi → kembali ke B]
    N -->|Approve| P[Status: APPROVED]
    P --> Q[Generate Slip Gaji PDF]
    P --> R[Generate Bank Transfer File CSV]
    Q & R --> S([✅ Payroll Selesai])
```

---

## 6. Shift & Overtime Logic

### 6.1 Konfigurasi 3 Shift

```mermaid
gantt
    title Jadwal 3 Shift Harian (24 Jam)
    dateFormat HH:mm
    axisFormat %H:%M

    section Shift 1
    Aktif          :s1, 07:00, 8h
    Lembur         :crit, s1o, 15:00, 4h

    section Shift 2
    Aktif          :s2, 15:00, 8h
    Lembur         :crit, s2o, 23:00, 4h

    section Shift 3 (Crossing Day)
    Aktif Malam    :s3a, 23:00, 1h
    Aktif Dini Hari:s3b, 00:00, 7h
    Lembur         :crit, s3o, 07:00, 4h
```

### 6.2 Crossing-Day Detection Logic

```mermaid
flowchart LR
    IN[Check-in Datetime] --> A{shift.crossing_day == true?}
    A -->|Ya| B{check_in >= shift.jam_masuk?}
    B -->|Ya| C[work_date = tanggal check_in]
    B -->|Tidak| D[work_date = tanggal check_in - 1 hari]
    A -->|Tidak| E[work_date = DATE check_in]
    C & D & E --> F[Simpan T_ABSENSI.work_date]
```

### 6.3 Tarif Lembur (Depnaker)

| Kondisi                | Jam Lembur   | Multiplier       |
| ---------------------- | ------------ | ---------------- |
| **Hari Kerja**         | Jam ke-1     | 1.5× upah/jam    |
| **Hari Kerja**         | Jam ke-2 dst | 2× upah/jam      |
| **Hari Minggu**        | Jam 1–7      | 2× upah/jam      |
| **Hari Minggu**        | Jam ke-8     | 3× upah/jam      |
| **Hari Minggu**        | Jam ke-9 dst | 4× upah/jam      |
| **Libur Nasional**     | Jam 1–7      | 2× upah/jam      |
| **Libur Nasional**     | Jam ke-8     | 3× upah/jam      |
| **Libur Nasional**     | Jam ke-9 dst | 4× upah/jam      |

> **Formula Upah Lembur per Jam:** `Gaji Pokok / 173`
> *(173 = rata-rata jam kerja per bulan menurut Depnaker)*

---

## 7. Tax & BPJS Calculation Flow

### 7.1 PPh 21 Skema TER (PMK-168/2023)

```mermaid
flowchart TD
    START([Mulai Hitung PPh 21]) --> A[Hitung BRUTO Bulanan]
    A --> B{Status PTKP Karyawan}
    B -->|TK/0 TK/1 TK/2 TK/3| C[Kategori TER: A]
    B -->|K/0| D[Kategori TER: B]
    B -->|K/1 K/2 K/3| E[Kategori TER: B atau C]
    C & D & E --> F[Lookup Tarif TER\nBerdasarkan Rentang Penghasilan]

    subgraph TER_TABLE["Tabel TER Kategori A (TK/0) — Contoh"]
        T1["≤ Rp 5.400.000 → 0%"]
        T2["Rp 5.400.001 – 5.650.000 → 0.25%"]
        T3["Rp 5.650.001 – 5.950.000 → 0.5%"]
        T4["Rp 5.950.001 – 6.300.000 → 0.75%"]
        T5["Rp 6.300.001 – 6.750.000 → 1%"]
        T6["... dst sesuai PMK-168/2023"]
    end

    F --> TER_TABLE
    TER_TABLE --> G[PPh 21 = BRUTO × TER Rate]
    G --> H[Potong dari THP Karyawan]
    H --> DONE([Selesai])
```

### 7.2 Potongan BPJS

| Komponen               | Tanggungan Karyawan | Tanggungan Perusahaan | Plafon Gaji   |
| ---------------------- | ------------------- | --------------------- | ------------- |
| **BPJS Kesehatan**     | 1%                  | 4%                    | Rp 12.000.000 |
| **BPJS JHT**           | 2%                  | 3.7%                  | Tidak ada     |
| **BPJS JP (Pensiun)**  | 1%                  | 2%                    | Rp 9.559.600  |
| **BPJS JKK**           | —                   | 0.24% – 1.74%         | Tidak ada     |
| **BPJS JKM**           | —                   | 0.3%                  | Tidak ada     |

---

## 8. API Endpoint Map

```mermaid
mindmap
  root((🔌 API\n/api/v1))
    Karyawan\n/karyawan
      GET /
      POST /
      GET /:id
      PUT /:id
      DELETE /:id
      GET /:id/riwayat-jabatan
    Absensi\n/absensi
      GET /
      POST /
      POST /import-csv
      GET /rekap/:periode
    Lembur\n/lembur
      GET /
      POST /
      PUT /:id/approve
      PUT /:id/reject
    Payroll\n/payroll
      POST /run
      GET /:periode
      PUT /:periode/approve
      GET /:periode/slip/:karyawan_id
      GET /:periode/transfer-file
    Laporan\n/laporan
      GET /rekap-bulanan
      GET /pph21/:tahun
      GET /bpjs/:periode
    Auth\n/auth
      POST /login
      POST /logout
      POST /refresh-token
```

### 8.1 HTTP Response Standard

Semua endpoint menggunakan response envelope berikut:

```json
{
  "success": true,
  "message": "Payroll berhasil diproses",
  "data": { ... },
  "meta": {
    "page": 1,
    "per_page": 20,
    "total": 450
  }
}
```

---

## 9. Folder Structure (Full)

```text
payroll_PT_INSP/
├── cmd/
│   └── api/
│       └── main.go                 # Entry point, init server
│
├── internal/
│   ├── delivery/
│   │   └── http/
│   │       ├── handler/
│   │       │   ├── karyawan_handler.go
│   │       │   ├── absensi_handler.go
│   │       │   ├── lembur_handler.go
│   │       │   └── payroll_handler.go
│   │       ├── middleware/
│   │       │   ├── auth.go         # JWT validation
│   │       │   └── logger.go       # Request logger
│   │       └── router.go           # Route registration
│   │
│   ├── usecase/
│   │   ├── karyawan_usecase.go
│   │   ├── absensi_usecase.go
│   │   ├── lembur_usecase.go
│   │   └── payroll_usecase.go
│   │
│   ├── repository/
│   │   ├── postgres/
│   │   │   ├── karyawan_repo.go
│   │   │   ├── absensi_repo.go
│   │   │   ├── lembur_repo.go
│   │   │   └── payroll_repo.go
│   │   └── interfaces.go           # Repository interfaces (IKaryawanRepo, etc.)
│   │
│   ├── entity/
│   │   ├── karyawan.go
│   │   ├── absensi.go
│   │   ├── lembur.go
│   │   └── payroll.go
│   │
│   └── domain/
│       ├── service/
│       │   ├── shift_calculator.go     # Logika crossing-day
│       │   ├── overtime_engine.go      # Rumus lembur Depnaker
│       │   └── tax_calculator.go       # PPh 21 TER + BPJS
│       └── errors/
│           └── domain_errors.go
│
├── pkg/
│   ├── pdf/                        # Slip gaji PDF generator
│   ├── excel/                      # Export rekap Excel
│   ├── crypto/                     # Enkripsi data sensitif
│   └── response/                   # HTTP response helpers
│
├── migrations/
│   ├── 001_create_m_karyawan.sql
│   ├── 002_create_m_shift.sql
│   ├── 003_create_t_absensi.sql
│   ├── 004_create_t_lembur.sql
│   └── 005_create_t_payroll.sql
│
├── docs/
│   ├── konteks.md
│   └── system-blueprint.md         # ← FILE INI
│
├── docker-compose.yaml
├── Dockerfile
├── .env.example
└── go.mod
```

---

*Generated for PT INSP Payroll Engine — Enterprise Grade · Clean Architecture · Compliance-First*
