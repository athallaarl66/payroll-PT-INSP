# 💰 Sistem Penggajian PT INSP

Sistem penggajian enterprise untuk PT INSP — dibangun dengan **Go (Golang)**, Clean Architecture, compliant dengan regulasi **PPh 21 TER 2024**, dan siap produksi di server on-premise.

## 🚀 Tech Stack

| Layer | Teknologi |
|-------|-----------|
| Backend | **Go (Golang)** — Framework **Gin** / **Echo** |
| Frontend | **React.js** + **Tailwind CSS** + **ShadcnUI** |
| Database | **PostgreSQL** |
| Infra | **Docker** + On-Premise Server |
| Auth | JWT Bearer |
| Docs | OpenAPI / Swagger |

> **Kenapa Go?** Super cepat untuk processing ribuan data absensi secara concurrent — cocok untuk skala pabrik besar.

## 📁 Struktur Proyek (Clean Architecture)

```
payroll_PT_INSP/
├── cmd/
│   └── api/                # Entry point aplikasi
├── internal/
│   ├── delivery/           # Transport layer — HTTP Handlers (Gin/Echo)
│   ├── usecase/            # Business logic — hitung gaji, lembur, PPh 21
│   ├── repository/         # Data access — SQL queries ke PostgreSQL
│   └── entity/             # Domain models — structs
├── pkg/                    # Shared libs — PDF generator, JWT, helpers
├── migrations/             # SQL migration files
├── docs/                   # Dokumentasi sistem (BRD, ERD, Blueprint)
├── docker-compose.yaml
└── .gitignore
```

## 🧠 Fitur Utama

- **Engine 3-Shift** — Handle crossing day (masuk jam 11 malam, pulang jam 7 pagi) tanpa double counting
- **Overtime Engine** — Rumus lembur Depnaker: 1.5x jam pertama, 2x jam berikutnya; tarif khusus hari libur nasional & Minggu
- **Compliance PPh 21 TER** — Skema Tarif Efektif Rata-rata 2024
- **BPJS Otomatis** — Kesehatan & Ketenagakerjaan sesuai plafon terbaru
- **Reporting** — Slip gaji PDF, Bank Transfer File (CSV/Excel), Rekap bulanan
- **Audit Trail** — Setiap record tercatat `created_by`, `updated_by`, `deleted_at`

## 📄 Dokumentasi

Lihat folder [`docs/`](./docs/) untuk:
- System Blueprint
- Business Requirement Document (BRD)
- Entity Relationship Diagram (ERD)

## 📋 Status

🚧 **In Development** — Fase arsitektur & perencanaan.

---

> © 2026 PT INSP — Internal Use Only
