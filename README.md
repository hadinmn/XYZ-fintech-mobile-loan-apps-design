# XYZ-fintech-mobile-loan-apps-design

# 1 High Level Design Architecture

## 1.1 Ringkasan Kebutuhan Sistem

PT. XYZ membutuhkan aplikasi mobile pinjaman online untuk memperluas jangkauan pengguna. Kebutuhan utama sistem meliputi:
- Registrasi pengguna dengan identitas, email, nomor telepon, foto, dan KTP.
- Login menggunakan password atau biometrik jika tersedia pada perangkat.
- Dashboard untuk melihat sisa hutang dan tagihan bulanan; pengajuan pinjaman dengan nilai maksimum Rp12.000.000 dan tenor maksimum 12 bulan.
- Proses keputusan pinjaman diterima atau ditolak.
- Notifikasi keputusan melalui email dan nomor telepon.
- Pembatasan agar pengguna tidak dapat mengajukan pinjaman baru ketika masih memiliki proses pinjaman aktif atau belum lunas.

| Kode  | Kebutuhan Bisnis                                                                      | Implikasi Teknis                                                                                                                       |
| ----- | ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| BR-01 | Pengguna dapat registrasi menggunakan data diri, email, nomor telepon, foto, dan KTP. | Diperlukan User Management Service, KYC Management, validasi unik email/nomor telepon, serta Object Storage untuk penyimpanan dokumen. |
| BR-02 | Pengguna dapat login dengan password atau biometrik.                                  | Diperlukan Authentication Service, JWT Token, Refresh Token, serta biometric binding pada perangkat.                                   |
| BR-03 | Pengguna dapat melihat sisa hutang dan tagihan bulanan.                               | Diperlukan Payment Service untuk menghitung outstanding balance, installment schedule, dan dashboard API.                              |
| BR-04 | Pengguna dapat meminjam uang maksimum Rp12.000.000 dengan tenor maksimum 1 tahun.     | Diperlukan validasi business rule pada Loan Application Service.                                                                       |
| BR-05 | Pengajuan pinjaman diproses dengan hasil diterima atau ditolak.                       | Diperlukan workflow decisioning, integrasi Credit Scoring Engine, dan Audit Log Service.                                               |
| BR-06 | Keputusan pinjaman dikirim melalui email, SMS, push notification, dan in-app notification.       | Diperlukan Notification Service yang terintegrasi dengan Email Gateway dan SMS Gateway.                                                |
| BR-07 | Pengguna tidak dapat meminjam ketika masih memiliki pinjaman aktif atau belum lunas.  | Diperlukan validasi active loan sebelum pengajuan pinjaman diproses.                                                                   |

## 1.2 High Level Design Architecture

Arsitektur dirancang dengan pemisahan tanggung jawab yang jelas: mobile apps sebagai presentation layer, API gateway sebagai pintu masuk, service backend sebagai application layer, database dan object storage sebagai data layer, serta integrasi eksternal untuk scoring, notifikasi, dan pembayaran. Pola ini mengurangi coupling, memudahkan scaling, dan menjaga keamanan data pengguna.

```mermaid
flowchart TB

    subgraph CLIENT["Client Layer"]
        MOBILE["Mobile App<br/>Flutter - Android and iOS"]
    end

    subgraph EDGE["Edge and Security Layer"]
        GATEWAY["API Gateway<br/>Kong"]
        AUTH["Authentication Service<br/>JWT - OTP - Biometric"]
    end

    subgraph APP["Application Service Layer"]
        USERSVC["User Management Service<br/>Profile - KYC - Account"]
        LOANSVC["Loan Application Service<br/>Eligibility - Scoring - Decision"]
        PAYSVC["Payment Service<br/>Disbursement - Installment - Debt Tracking"]
        NOTIFSVC["Notification Service<br/>Email - SMS - Push - In-App"]
        AUDITSVC["Audit Log Service<br/>Activity and Compliance Trail"]
    end

    subgraph DATA["Data Layer"]
        PG[("PostgreSQL")]
        REDIS[("Redis Cache")]
        STORAGE[("Object Storage<br/>Amazon S3")]
        MQ[("RabbitMQ")]
    end

    subgraph EXTERNAL["External Integration Layer"]
        SCORING["Credit Scoring Engine"]
        PAYGW["Payment Gateway"]
        SMSGW["SMS Gateway"]
        EMAILGW["Email Gateway"]
    end

    MOBILE -->|HTTPS| GATEWAY
    GATEWAY --> AUTH
    GATEWAY --> USERSVC
    GATEWAY --> LOANSVC
    GATEWAY --> PAYSVC
    GATEWAY --> NOTIFSVC

    AUTH --> PG
    AUTH --> REDIS
    USERSVC --> PG
    USERSVC --> STORAGE
    LOANSVC --> PG
    LOANSVC --> SCORING
    LOANSVC --> AUDITSVC
    PAYSVC --> PG
    PAYSVC --> PAYGW
    PAYSVC --> AUDITSVC
    AUDITSVC --> PG

    LOANSVC -.->|async event| MQ
    PAYSVC -.->|async event| MQ
    MQ -.-> NOTIFSVC

    NOTIFSVC --> SMSGW
    NOTIFSVC --> EMAILGW
```


<p align="center">
  <b>Gambar 1.</b> High Level Architecture Aplikasi Pinjaman Online PT XYZ
</p>

| Layer                          | Tanggung Jawab                                                                                                                                                         | Komponen                                                                                                    |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Client Layer**               | Menyediakan antarmuka pengguna untuk registrasi, login, pengajuan pinjaman, melihat tagihan, autentikasi biometrik, upload dokumen, dan penyimpanan token secara aman. | Mobile App, Device Biometric                                                                                |
| **Edge & Security Layer**      | Menangani autentikasi dan otorisasi pengguna, routing request, rate limiting, API versioning, serta pengelolaan JWT dan session.                                       | API Gateway, Authentication Service                                                                         |
| **Application Service Layer**  | Menjalankan proses bisnis utama seperti manajemen pengguna, verifikasi KYC, pengajuan pinjaman, pembayaran, notifikasi, dan audit log.                                 | User Management Service, Loan Application Service, Payment Service, Notification Service, Audit Log Service |
| **Data Layer**                 | Menyimpan data transaksi, dokumen pengguna, cache aplikasi, session, serta mendukung komunikasi asynchronous antar service menggunakan message broker.                 | PostgreSQL, Redis Cache, Object Storage, RabbitMQ                                                           |
| **External Integration Layer** | Terintegrasi dengan layanan pihak ketiga seperti Credit Scoring Engine, Payment Gateway, SMS Gateway, dan Email Gateway.                                               | Credit Scoring Engine, Payment Gateway, SMS Gateway, Email Gateway                                          |


## 1.3 Service Decomposition
| Service                  | Module                   | Fungsi Utama                                                                                             |
| ------------------------ | ------------------------ | -------------------------------------------------------------------------------------------------------- |
| Authentication Service   | User Registration        |  Registrasi pengguna baru, verifikasi email, dan verifikasi nomor telepon (OTP).           |
| Authentication Service   | Login Management         | Login menggunakan password, autentikasi biometrik, dan refresh token.                                    |
| Authentication Service   | Session Management       | Mengelola lifecycle JWT token, session pengguna, dan logout.                                             |
| User Management Service  | Profile Management       | Mengelola data profil pengguna, informasi kontak, dan dokumen pengguna.                                  |
| User Management Service  | KYC Management           | Verifikasi identitas pengguna berdasarkan KTP dan dokumen pendukung.                                     |
| User Management Service  | Account Management       | Mengelola status akun pengguna (active, suspended, closed).                                              |
| Loan Application Service | Loan Application         | Validasi jumlah pinjaman (maks. Rp12.000.000), tenor (maks. 12 bulan), dan pengajuan pinjaman.           |
| Loan Application Service | Eligibility Check        | Memastikan pengguna memenuhi syarat dan tidak memiliki pinjaman aktif.                                   |
| Loan Application Service | Application Processing   | Proses verifikasi otomatis, manual review, dan perhitungan risiko.                                       |
| Loan Application Service | Approval / Rejection     | Menentukan hasil pengajuan pinjaman dan alasan keputusan.                                                |
| Loan Application Service | Active Loan Management   | Membatasi satu pinjaman aktif dalam satu waktu.                                                          |
| Payment Service          | Payment Processing       | Mengelola pencairan dana pinjaman (loan disbursement), pembayaran cicilan, verifikasi pembayaran, dan proses transaksi. |
| Payment Service          | Debt Tracking            | Menghitung sisa hutang, tagihan bulanan, histori pembayaran, dan keterlambatan pembayaran.               |
| Notification Service     | Email Notifications      | Mengirim notifikasi status pinjaman, reminder pembayaran, dan informasi akun melalui email.              |
| Notification Service     | SMS Notifications        | Mengirim notifikasi status pinjaman, reminder pembayaran, dan alert keamanan melalui SMS.                |
| Notification Service     | Notification Preferences | Mengelola preferensi notifikasi pengguna.                                                                |
| Notification Service     | Push Notifications       | Mengirim notifikasi aplikasi melalui push notification. |
| Notification Service     | In-App Notifications     | Mengelola dan menampilkan notifikasi di dalam aplikasi (in-app notification center).                    |
| Audit Log Service        | User Activity Logging    | Mencatat aktivitas pengguna seperti login, logout, dan perubahan profil.                                 |
| Audit Log Service        | Loan Activity Logging    | Mencatat aktivitas pengajuan, approval, dan rejection pinjaman.                                          |
| Audit Log Service        | Payment Activity Logging | Mencatat aktivitas pembayaran dan perubahan status tagihan.                                              |
| Audit Log Service        | Compliance Audit Trail   | Menyediakan histori aktivitas untuk kebutuhan audit dan compliance.                                      |

## 1.4 Non Functional Requirements

| Requirement | Target |
|------------|--------|
| Availability | 99.9% |
| Response Time | < 3 detik |
| Security | JWT + HTTPS |
| Scalability | Horizontal Scaling melalui Kubernetes |
| Auditability | Semua transaksi dicatat pada Audit Log |

## 1.5 Technology Stack
### Backend

| Komponen       | Teknologi            |
| -------------- | -------------------- |
| Framework      | ASP.NET Core Web API |
| Database       | PostgreSQL           |
| Cache          | Redis                |
| Authentication | JWT Authentication   |
| Object Storage | Amazon S3            |
| Message Broker | RabbitMQ             |
| Logging        | ELK Stack            |

### Mobile Application

| Komponen                 | Teknologi                                 |
| ------------------------ | ----------------------------------------- |
| Platform                 | Android & iOS                             |
| Framework                | Flutter                                   |
| State Management         | BLoC                                      |
| Authentication           | JWT                                       |
| Biometric Authentication | Face ID / Fingerprint (Native Device API) |

### DevOps & Infrastructure

| Komponen          | Teknologi            |
| ----------------- | -------------------- |
| Containerization  | Docker               |
| Orchestration     | Kubernetes           |
| CI/CD             | Jenkins              |
| API Documentation | Swagger / OpenAPI    |
| Monitoring        | Prometheus + Grafana |
| API Gateway       | Kong API Gateway     |

# 2 Screen Flow

## 2.1 Main Screen Flow

```mermaid
flowchart TD

    SPLASH[Splash Screen]
    SPLASH --> CHECK{Has Valid Session?}

    CHECK -->|Yes| DASH[Dashboard]
    CHECK -->|No| LANDING[Landing Screen]

    LANDING --> LOGIN[Login]
    LANDING --> REGISTER[Register]

    REGISTER --> PROFILE[Input Personal Data]
    PROFILE --> DOC[Upload KTP & Selfie]
    DOC --> OTP[OTP Verification]
    OTP --> REGSUCCESS[Registration Success]
    REGSUCCESS --> LOGIN

    LOGIN --> AUTHMETHOD{Login Method}

    AUTHMETHOD -->|Password| PASSWORD[Password Login]
    AUTHMETHOD -->|Biometric| BIOMETRIC[Biometric Login]

    PASSWORD --> DASH
    BIOMETRIC --> DASH

    PASSWORD -->|Invalid Credential| LOGINERROR[Login Error]
    BIOMETRIC -->|Failed| PASSWORD

    DASH --> LOANDETAIL[Outstanding Loan Detail]
    DASH --> BILLING[Monthly Installment Detail]
    DASH --> APPLY[Loan Application]
    DASH --> PROFILEMENU[Profile & Settings]

    LOANDETAIL --> DASH
    BILLING --> DASH
    PROFILEMENU --> DASH

    APPLY --> ELIGIBLE{Has Active or Pending Loan?}

    ELIGIBLE -->|Yes| BLOCKED[Application Blocked]
    BLOCKED --> DASH

    ELIGIBLE -->|No| LOANFORM[Loan Amount & Tenor]

    LOANFORM --> REVIEW[Review Application]
    REVIEW --> SUBMIT[Submit Application]

    SUBMIT --> PROCESSING[Application Processing]

    PROCESSING --> RESULT{Decision}

    RESULT -->|Approved| APPROVED[Loan Approved]
    RESULT -->|Rejected| REJECTED[Loan Rejected]

    APPROVED --> DASH
    REJECTED --> DASH
```
## 2.2 Screen Description

| Screen                     | Tujuan                                                                          | Navigasi Utama                                                         |
| -------------------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Splash Screen              | Menampilkan identitas aplikasi dan melakukan pengecekan session/token pengguna. | Jika session valid menuju Dashboard, jika tidak menuju Landing Screen. |
| Landing Screen             | Menyediakan pilihan Login atau Registrasi.                                      | Menuju Login atau Register.                                            |
| Register                   | Mengumpulkan data diri, email, nomor telepon, dan password pengguna.            | Menuju Upload Dokumen.                                                 |
| Upload KTP & Selfie        | Mengunggah dokumen KTP dan foto selfie untuk kebutuhan KYC.                     | Menuju Verifikasi OTP.                                                 |
| OTP Verification           | Memverifikasi nomor telepon pengguna.                                           | Menuju Registrasi Berhasil.                                            |
| Registration Success       | Menampilkan informasi bahwa registrasi berhasil.                                | Menuju Login.                                                          |
| Login                      | Mengautentikasi pengguna menggunakan password atau biometrik.                   | Menuju Dashboard jika berhasil.                                        |
| Dashboard                  | Menampilkan ringkasan akun, status pinjaman, sisa hutang, dan tagihan bulanan.  | Menuju Loan Application, Loan Detail, Billing Detail, atau Profile.    |
| Outstanding Loan Detail    | Menampilkan detail pinjaman aktif dan sisa hutang pengguna.                     | Kembali ke Dashboard.                                                  |
| Monthly Installment Detail | Menampilkan rincian tagihan dan histori pembayaran.                             | Kembali ke Dashboard.                                                  |
| Loan Application           | Mengisi nominal pinjaman dan tenor pinjaman.                                    | Menuju Review Application.                                             |
| Review Application         | Menampilkan ringkasan data pinjaman sebelum dikirim.                            | Submit Application atau kembali ke Loan Application.                   |
| Application Processing     | Menampilkan status bahwa pengajuan sedang diproses.                             | Menunggu hasil keputusan.                                              |
| Loan Result (Approved)     | Menampilkan informasi pinjaman disetujui dan detail pinjaman aktif.             | Kembali ke Dashboard.                                                  |
| Loan Result (Rejected)     | Menampilkan informasi pinjaman ditolak beserta alasannya.                       | Kembali ke Dashboard.                                                  |
| Profile & Settings         | Mengelola profil pengguna, preferensi aplikasi, dan logout.                     | Kembali ke Dashboard atau Logout.                                       |

# 3 Business Process Flow
## 3.1 Loan Application Business Flow
Flowchart berikut menjelaskan proses validasi dan pengambilan keputusan pengajuan pinjaman. Sistem melakukan validasi autentikasi, verifikasi KYC, pengecekan pinjaman aktif, validasi nominal dan tenor pinjaman, proses credit scoring, hingga pengiriman notifikasi hasil pengajuan kepada pengguna.

```mermaid
flowchart TD

    START([Start])

    START --> SUBMIT[User Submit Loan Application]

    SUBMIT --> JWT{JWT Valid?}

    JWT -->|No| ERR[Return Error Response]
    JWT -->|Yes| KYC{KYC Approved?}

    KYC -->|No| ERR
    KYC -->|Yes| ACTIVE{Has Active Loan?}

    ACTIVE -->|Yes| ERR
    ACTIVE -->|No| LIMIT{Amount ≤ Rp12.000.000<br/>Tenor ≤ 12 Months?}

    LIMIT -->|No| ERR
    LIMIT -->|Yes| SCORE[Run Credit Scoring]

    SCORE --> DECISION{Approved?}

    DECISION -->|No| REJECT[Save Rejected Application]

    DECISION -->|Yes| APPROVE[Create Loan]

    APPROVE --> SCHEDULE[Generate Installment Schedule]

    SCHEDULE --> APPROVED_EVENT[Publish Loan Approved Event]

    REJECT --> REJECT_EVENT[Publish Loan Rejected Event]

    APPROVED_EVENT --> NOTIF1[Send User Notification]

    REJECT_EVENT --> NOTIF2[Send User Notification]

    ERR --> END([End])

    NOTIF1 --> END
    NOTIF2 --> END
```

# 4 UML Sequence Diagram
## 4.1 Registration Flow
Sequence diagram menggambarkan proses registrasi pengguna mulai dari pembuatan akun, upload dokumen KYC, verifikasi OTP, hingga aktivasi akun. Seluruh dokumen KTP dan selfie disimpan pada Object Storage untuk mendukung proses verifikasi identitas pengguna.

```mermaid
sequenceDiagram
    actor User
    participant App as Mobile App
    participant API as API Gateway
    participant Auth as Authentication Service
    participant UserSvc as User Management Service
    participant Store as Object Storage

    User->>App: Input personal data, email, phone number
    App->>API: POST /auth/register
    API->>Auth: Create account
    Auth-->>API: userId created
    API-->>App: Registration draft created

    User->>App: Upload KTP & Selfie
    App->>API: POST /users/documents
    API->>UserSvc: Validate document metadata
    UserSvc->>Store: Save KTP & Selfie
    Store-->>UserSvc: File reference
    UserSvc-->>API: Documents saved

    User->>App: Verify OTP
    App->>API: POST /auth/verify-otp
    API->>Auth: Verify OTP
    Auth-->>API: Account Activated

    API-->>App: Registration Completed
```
## 4.2 Loan Application Flow
Sequence diagram menggambarkan proses pengajuan pinjaman mulai dari pengecekan eligibility, validasi business rule, pencatatan audit trail, pembuatan jadwal cicilan, integrasi dengan Payment Gateway, hingga pengiriman notifikasi hasil keputusan melalui event asynchronous menggunakan RabbitMQ.

```mermaid
sequenceDiagram
    actor User
    participant App as Mobile App
    participant API as API Gateway
    participant Loan as Loan Application Service
    participant Audit as Audit Log Service
    participant Payment as Payment Service
    participant Gateway as Payment Gateway
    participant MQ as RabbitMQ
    participant Notif as Notification Service

    User->>App: Open Loan Application
    App->>API: GET /loans/eligibility

    API->>Loan: Check active or pending loan
    Loan-->>API: Eligible

    API-->>App: Eligible

    User->>App: Input loan amount & tenor
    App->>API: POST /loan-applications

    API->>Loan: Validate business rules
    Loan->>Loan: Calculate risk & decision

    Loan->>Audit: Record Application Submission

    Loan-->>API: Application Processing
    API-->>App: Show Processing Screen

    alt Approved
        Loan->>Payment: Create Loan & Installment Schedule
        Payment->>Gateway: Register Loan Payment Schedule
        Gateway-->>Payment: Schedule Created

        Loan->>Audit: Record Loan Approval
        Loan->>MQ: Publish LoanApproved Event

    else Rejected

        Loan->>Audit: Record Loan Rejection
        Loan->>MQ: Publish LoanRejected Event

    end

    MQ->>Notif: Consume Event
    Notif->>User: Send Email Notification
    Notif->>User: Send SMS Notification
    Notif->>User: Send Push Notification
    Notif->>User: Save In-App Notification
```
# 5 Entity Relationship Diagram (ERD)

```mermaid
erDiagram

    USERS ||--o{ DOCUMENTS : uploads
    USERS ||--o{ BIOMETRIC_SETTINGS : owns
    USERS ||--o{ REFRESH_TOKENS : owns
    USERS ||--o{ LOAN_APPLICATIONS : submits
    USERS ||--o{ LOANS : has
    USERS ||--o{ PAYMENTS : makes
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ AUDIT_LOGS : generates

    LOAN_APPLICATIONS ||--o| LOANS : approved_as

    LOANS ||--o{ LOAN_SCHEDULES : contains
    LOANS ||--o{ PAYMENTS : paid_by

    LOAN_SCHEDULES ||--o{ PAYMENTS : settled_by

    USERS {
        UUID id PK
        VARCHAR email
        VARCHAR phone
        VARCHAR full_name
        ENUM kyc_status
        ENUM account_status
    }

    DOCUMENTS {
        UUID id PK
        UUID user_id FK
        ENUM document_type
        VARCHAR file_url
        ENUM verification_status
    }

    BIOMETRIC_SETTINGS {
        UUID id PK
        UUID user_id FK
        VARCHAR device_id
        ENUM biometric_type
        BOOLEAN is_enabled
    }

    REFRESH_TOKENS {
        UUID id PK
        UUID user_id FK
        VARCHAR refresh_token
        TIMESTAMP expires_at
    }

    LOAN_APPLICATIONS {
        UUID id PK
        UUID user_id FK
        DECIMAL loan_amount
        INT tenor_months
        ENUM application_status
        INT risk_score
    }

    LOANS {
        UUID id PK
        UUID application_id FK
        UUID user_id FK
        DECIMAL principal_amount
        DECIMAL remaining_balance
        ENUM loan_status
    }

    LOAN_SCHEDULES {
        UUID id PK
        UUID loan_id FK
        INT installment_no
        DATE due_date
        DECIMAL total_due
        ENUM payment_status
    }

    PAYMENTS {
        UUID id PK
        UUID loan_id FK
        UUID schedule_id FK
        UUID user_id FK
        DECIMAL amount
        ENUM payment_status
    }

    NOTIFICATIONS {
        UUID id PK
        UUID user_id FK
        ENUM notification_type
        ENUM channel
        ENUM status
    }

    AUDIT_LOGS {
        UUID id PK
        UUID user_id FK
        VARCHAR action_type
        VARCHAR entity_type
        TIMESTAMP created_at
    }
```


## 5.1 Database Schema Overview

### USERS

| Column         | Type                                      | Notes                 |
| -------------- | ----------------------------------------- | --------------------- |
| id             | UUID (PK)                                 | User identifier       |
| email          | VARCHAR(255) UNIQUE                       | Email pengguna        |
| phone          | VARCHAR(20) UNIQUE                        | Nomor telepon         |
| password_hash  | VARCHAR(255)                              | Password terenkripsi  |
| full_name      | VARCHAR(255)                              | Nama lengkap          |
| date_of_birth  | DATE                                      | Tanggal lahir         |
| ktp_number     | VARCHAR(50) UNIQUE                        | Nomor KTP             |
| ktp_verified   | BOOLEAN                                   | Status verifikasi KTP |
| kyc_status     | ENUM(pending, approved, rejected)         | Status KYC            |
| account_status | ENUM(active, inactive, suspended, closed) | Status akun           |
| created_at     | TIMESTAMP                                 | Tanggal dibuat        |
| updated_at     | TIMESTAMP                                 | Tanggal diperbarui    |
| last_login     | TIMESTAMP                                 | Login terakhir        |

---

### DOCUMENTS

| Column              | Type                              | Notes             |
| ------------------- | --------------------------------- | ----------------- |
| id                  | UUID (PK)                         | Identifier        |
| user_id             | UUID (FK → USERS.id)              | Pemilik dokumen   |
| document_type       | ENUM(ktp, selfie, other)          | Jenis dokumen     |
| file_url            | VARCHAR(500)                      | Lokasi file       |
| verification_status | ENUM(pending, approved, rejected) | Status verifikasi |
| verified_at         | TIMESTAMP                         | Waktu verifikasi  |
| created_at          | TIMESTAMP                         | Tanggal upload    |

---

### BIOMETRIC_SETTINGS

| Column         | Type                       | Notes              |
| -------------- | -------------------------- | ------------------ |
| id             | UUID (PK)                  | Identifier         |
| user_id        | UUID (FK → USERS.id)       | Pemilik data       |
| device_id      | VARCHAR(255)               | Device identifier  |
| biometric_type | ENUM(fingerprint, face_id) | Jenis biometrik    |
| is_enabled     | BOOLEAN                    | Status aktivasi    |
| created_at     | TIMESTAMP                  | Tanggal dibuat     |
| updated_at     | TIMESTAMP                  | Tanggal diperbarui |

---

### REFRESH_TOKENS

| Column        | Type                 | Notes            |
| ------------- | -------------------- | ---------------- |
| id            | UUID (PK)            | Identifier       |
| user_id       | UUID (FK → USERS.id) | Pemilik token    |
| refresh_token | VARCHAR(500)         | Refresh token    |
| expires_at    | TIMESTAMP            | Masa berlaku     |
| revoked_at    | TIMESTAMP NULL       | Waktu pencabutan |
| created_at    | TIMESTAMP            | Tanggal dibuat   |

---

### LOAN_APPLICATIONS

| Column             | Type                                       | Notes              |
| ------------------ | ------------------------------------------ | ------------------ |
| id                 | UUID (PK)                                  | Identifier         |
| application_id     | VARCHAR(50) UNIQUE                         | Nomor aplikasi     |
| user_id            | UUID (FK → USERS.id)                       | Pemohon            |
| loan_amount        | DECIMAL(15,2)                              | Nominal pinjaman   |
| tenor_months       | INT                                        | Maksimum 12 bulan  |
| purpose            | VARCHAR(255)                               | Tujuan pinjaman    |
| application_status | ENUM(pending, approved, rejected, expired) | Status aplikasi    |
| risk_score         | INT                                        | Nilai risiko       |
| interest_rate      | DECIMAL(5,2)                               | Bunga              |
| monthly_payment    | DECIMAL(15,2)                              | Cicilan bulanan    |
| total_payment      | DECIMAL(15,2)                              | Total pembayaran   |
| decision_date      | TIMESTAMP                                  | Tanggal keputusan  |
| decision_source    | ENUM(auto, manual)                         | Sumber keputusan   |
| rejection_reason   | TEXT                                       | Alasan penolakan   |
| created_at         | TIMESTAMP                                  | Tanggal dibuat     |
| updated_at         | TIMESTAMP                                  | Tanggal diperbarui |

---

### LOANS

| Column            | Type                                         | Notes              |
| ----------------- | -------------------------------------------- | ------------------ |
| id                | UUID (PK)                                    | Identifier         |
| loan_id           | VARCHAR(50) UNIQUE                           | Nomor pinjaman     |
| application_id    | UUID (FK → LOAN_APPLICATIONS.id)             | Referensi aplikasi |
| user_id           | UUID (FK → USERS.id)                         | Peminjam           |
| principal_amount  | DECIMAL(15,2)                                | Pokok pinjaman     |
| interest_rate     | DECIMAL(5,2)                                 | Bunga              |
| tenor_months      | INT                                          | Lama pinjaman      |
| monthly_payment   | DECIMAL(15,2)                                | Cicilan bulanan    |
| remaining_balance | DECIMAL(15,2)                                | Sisa hutang        |
| loan_status       | ENUM(active, paid_off, defaulted, cancelled) | Status pinjaman    |
| disbursement_date | TIMESTAMP                                    | Tanggal pencairan  |
| maturity_date     | DATE                                         | Jatuh tempo        |
| created_at        | TIMESTAMP                                    | Tanggal dibuat     |
| updated_at        | TIMESTAMP                                    | Tanggal diperbarui |

---

### LOAN_SCHEDULES

| Column           | Type                                         | Notes              |
| ---------------- | -------------------------------------------- | ------------------ |
| id               | UUID (PK)                                    | Identifier         |
| loan_id          | UUID (FK → LOANS.id)                         | Referensi pinjaman |
| installment_no   | INT                                          | Nomor cicilan      |
| due_date         | DATE                                         | Jatuh tempo        |
| principal_amount | DECIMAL(15,2)                                | Pokok              |
| interest_amount  | DECIMAL(15,2)                                | Bunga              |
| total_due        | DECIMAL(15,2)                                | Total tagihan      |
| payment_status   | ENUM(pending, paid, overdue, partially_paid) | Status pembayaran  |
| paid_date        | TIMESTAMP                                    | Tanggal bayar      |
| paid_amount      | DECIMAL(15,2)                                | Nominal dibayar    |
| created_at       | TIMESTAMP                                    | Tanggal dibuat     |

---

### PAYMENTS

| Column          | Type                                        | Notes              |
| --------------- | ------------------------------------------- | ------------------ |
| id              | UUID (PK)                                   | Identifier         |
| payment_id      | VARCHAR(50) UNIQUE                          | Nomor pembayaran   |
| loan_id         | UUID (FK → LOANS.id)                        | Referensi pinjaman |
| schedule_id     | UUID (FK → LOAN_SCHEDULES.id)               | Referensi cicilan  |
| user_id         | UUID (FK → USERS.id)                        | Pemilik pembayaran |
| amount          | DECIMAL(15,2)                               | Nominal pembayaran |
| payment_method  | ENUM(bank_transfer, e_wallet, card)         | Metode pembayaran  |
| payment_status  | ENUM(pending, completed, failed, cancelled) | Status pembayaran  |
| transaction_ref | VARCHAR(100) UNIQUE                         | Referensi gateway  |
| payment_date    | TIMESTAMP                                   | Waktu pembayaran   |
| verified_date   | TIMESTAMP                                   | Waktu verifikasi   |
| created_at      | TIMESTAMP                                   | Tanggal dibuat     |

---

### NOTIFICATIONS

| Column            | Type                                                           | Notes            |
| ----------------- | -------------------------------------------------------------- | ---------------- |
| id                | UUID (PK)                                                      | Identifier       |
| user_id           | UUID (FK → USERS.id)                                           | Penerima         |
| notification_type | ENUM(loan_status, payment_due, payment_confirm, account_alert) | Jenis notifikasi |
| title             | VARCHAR(255)                                                   | Judul            |
| message           | TEXT                                                           | Isi notifikasi   |
| channel           | ENUM(email, sms, push, in_app)                                 | Kanal pengiriman |
| status            | ENUM(pending, sent, failed, read)                              | Status           |
| sent_date         | TIMESTAMP                                                      | Waktu kirim      |
| read_date         | TIMESTAMP                                                      | Waktu dibaca     |
| created_at        | TIMESTAMP                                                      | Tanggal dibuat   |

---

### AUDIT_LOGS

| Column      | Type                      | Notes                   |
| ----------- | ------------------------- | ----------------------- |
| id          | UUID (PK)                 | Identifier              |
| user_id     | UUID (FK → USERS.id) NULL | Pengguna terkait        |
| action_type | VARCHAR(100)              | Jenis aksi              |
| entity_type | VARCHAR(100)              | Nama entitas            |
| entity_id   | VARCHAR(100)              | Identifier entitas      |
| old_values  | JSONB                     | Nilai sebelum perubahan |
| new_values  | JSONB                     | Nilai sesudah perubahan |
| ip_address  | VARCHAR(50)               | IP pengguna             |
| user_agent  | TEXT                      | Browser / Device        |
| created_at  | TIMESTAMP                 | Waktu pencatatan        |

## 5.2 Database Constraints

* `users.email` harus unik.
* `users.phone` harus unik.
* `users.ktp_number` harus unik.
* `loan_applications.loan_amount <= 12000000`.
* `loan_applications.tenor_months BETWEEN 1 AND 12`.
* Satu pengguna hanya boleh memiliki satu `loan_applications.application_status = 'pending'`.
* Satu pengguna hanya boleh memiliki satu `loans.loan_status = 'active'`.
* `loan_schedules.installment_no` harus unik dalam satu pinjaman.
* `payments.transaction_ref` harus unik.
* `refresh_tokens.refresh_token` harus unik.

# 6 API Design

## 6.1 API Principles

* API menggunakan arsitektur RESTful.
* Seluruh request dan response menggunakan format JSON.
* Upload dokumen menggunakan `multipart/form-data`.
* Endpoint menggunakan prefix `/api/v1` untuk mendukung versioning.
* Autentikasi menggunakan JWT Bearer Token.
* Seluruh komunikasi dilakukan melalui HTTPS.
* Setiap response menyertakan `requestId` untuk kebutuhan tracing dan troubleshooting.
* Error response menggunakan format yang konsisten agar mudah ditangani oleh aplikasi mobile.

### Authentication Header

```http
Authorization: Bearer <access_token>
```
## 6.2 Endpoints
### Authentication Service

| Method | Endpoint                       | Deskripsi             |
| ------ | -----------------------------  | --------------------- |
| POST   | /api/v1/auth/register          | Registrasi pengguna   |
| POST   | /api/v1/auth/verify-otp        | Verifikasi OTP        |
| POST   | /api/v1/auth/login             | Login                 |
| POST   | /api/v1/auth/biometric-login   | Login biometrik       |
| POST   | /api/v1/auth/refresh           | Refresh access token  |
| POST   | /api/v1/auth/logout            | Logout                |

### User Management Service

| Method | Endpoint                           | Deskripsi                  |
| ------ | ---------------------------------- | -------------------------- |
| GET    | /api/v1/users/profile              | Get data profil pengguna   |
| PUT    | /api/v1/users/profile              | Update data profil         |
| POST   | /api/v1/users/documents            | Upload KTP dan selfie      |
| GET    | /api/v1/users/documents            | Get status verifikasi KYC  |
| POST   | /api/v1/users/biometric/register   | Daftarkan biometrik        |
| PUT    | /api/v1/users/biometric/settings   | Update setting biometrik   |
| GET    | /api/v1/users/account-status       | Get status akun            |


### Loan Application Service

| Method | Endpoint                                         | Deskripsi |
| ------ | ------------------------------------------------ | --------- |
| GET    | /api/v1/loans/eligibility                        | Cek eligibility pengajuan pinjaman baru |
| POST   | /api/v1/loan-applications                        | Submit pengajuan pinjaman |
| GET    | /api/v1/loan-applications                        | Get daftar riwayat pengajuan pinjaman |
| GET    | /api/v1/loan-applications/{applicationId}        | Get detail lengkap satu pengajuan pinjaman |
| GET    | /api/v1/loan-applications/{applicationId}/status | Lightweight endpoint untuk polling status pengajuan (digunakan pada Application Processing screen, lihat 7.11) |

### Payment Service

| Method | Endpoint                         |
| ------ | -------------------------------- |
| GET    | /api/v1/loans/active             |
| GET    | /api/v1/loans/{loanId}           |
| GET    | /api/v1/loans/{loanId}/schedules |
| POST   | /api/v1/payments                 |
| GET    | /api/v1/payments                 |
| GET    | /api/v1/payments/{paymentId}     |

### Notification Service
Notification Service digunakan untuk mengelola notifikasi aplikasi. Sistem mendukung pengiriman notifikasi melalui email, SMS, push notification, dan in-app notification.

| Method | Endpoint                                    |
| ------ | ------------------------------------------- |
| GET    | /api/v1/notifications                       |
| PATCH  | /api/v1/notifications/{notificationId}/read |
| PUT    | /api/v1/notifications/preferences           |

## 6.3 Sample Request & Response

### User Registration

```http
POST /api/v1/auth/register
```

Request

```json
{
  "fullName": "Budi Santoso",
  "email": "budi@example.com",
  "phoneNumber": "+6281234567890",
  "dateOfBirth": "1990-01-01",
  "password": "StrongPassword123!"
}
```

Response

```json
{
  "success": true,
  "requestId": "req-001",
  "data": {
    "userId": "usr123",
    "accountStatus": "inactive",
    "kycStatus": "pending"
  }
}
```

---

### Submit Loan Application

```http
POST /api/v1/loan-applications
Authorization: Bearer <access_token>
```

Request

```json
{
  "loanAmount": 8000000,
  "tenorMonths": 8,
  "purpose": "Personal Needs"
}
```

Response

```json
{
  "success": true,
  "requestId": "req-002",
  "data": {
    "applicationId": "app123",
    "loanAmount": 8000000,
    "tenorMonths": 8,
    "applicationStatus": "pending"
  }
}
```

---

### Dashboard Loan Summary

```json
{
  "requestId": "req-003",
  "data": {
    "hasActiveLoan": true,
    "loanId": "loan123",
    "remainingBalance": 6500000,
    "nextInstallment": {
      "installmentNo": 4,
      "dueDate": "2026-07-10",
      "amount": 1000000,
      "status": "PENDING"
    }
  }
}
```

## 6.4 Error Codes & Status Codes

### HTTP Status Codes

| Code | Meaning               |
| ---- | --------------------- |
| 200  | OK                    |
| 201  | Created               |
| 400  | Bad Request           |
| 401  | Unauthorized          |
| 403  | Forbidden             |
| 404  | Not Found             |
| 409  | Conflict              |
| 422  | Unprocessable Entity  |
| 429  | Too Many Requests     |
| 500  | Internal Server Error |
| 503  | Service Unavailable   |

### Business Error Codes

| Error Code                 | HTTP Status | Description                                 |
| -------------------------- | ----------- | ------------------------------------------- |
| INVALID_REQUEST            | 400         | Request validation failed                   |
| INVALID_OTP                | 400         | Invalid or expired OTP                      |
| INVALID_LOAN_AMOUNT        | 400         | Loan amount exceeds maximum limit           |
| INVALID_TENOR              | 400         | Loan tenor exceeds maximum allowed period   |
| KYC_NOT_APPROVED           | 400         | User KYC status is not approved             |
| ACTIVE_LOAN_EXISTS         | 409         | User already has an active loan             |
| PENDING_APPLICATION_EXISTS | 409         | User already has a pending loan application |
| PAYMENT_FAILED             | 400         | Payment processing failed                   |
| UNAUTHORIZED               | 401         | Authentication required                     |
| FORBIDDEN                  | 403         | Access denied                               |
| RESOURCE_NOT_FOUND         | 404         | Requested resource not found                |
| EMAIL_ALREADY_EXISTS       | 409         | Email already registered                    |
| PHONE_ALREADY_EXISTS       | 409         | Phone number already registered             |
| RATE_LIMIT_EXCEEDED        | 429         | Too many requests                           |
| INTERNAL_ERROR             | 500         | Unexpected server error                     |
| SERVICE_UNAVAILABLE        | 503         | Service temporarily unavailable             |

# 7 Screen Behavior

## 7.1 Global Mobile Behavior

* Aplikasi menampilkan loading indicator selama proses request API berlangsung.
* Semua form menampilkan inline validation pada field terkait.
* Jika access token expired, aplikasi mencoba melakukan refresh token secara otomatis.
* Jika refresh token gagal, pengguna diarahkan ke Login Screen.
* Jika terjadi kegagalan koneksi, aplikasi menampilkan opsi retry.
* Seluruh nominal uang ditampilkan menggunakan format Rupiah (Rp).
* Tombol primary dalam keadaan disabled hingga seluruh input minimum valid terpenuhi.

---

## 7.2 Splash Screen

### Tujuan

Menentukan apakah pengguna masuk ke Dashboard atau Landing Screen.

### Behavior

* Membaca access token dan refresh token dari secure storage.
* Jika token masih valid, navigasi ke Dashboard.
* Jika token tidak tersedia atau refresh gagal, navigasi ke Landing Screen.

---

## 7.3 Landing Screen

### Tujuan

Memberikan pilihan Login atau Registrasi.

### Behavior

* Tombol Login menuju Login Screen.
* Tombol Register menuju Register Screen.
* Jika biometric telah diaktifkan sebelumnya, tampilkan shortcut login biometric.

---

## 7.4 Register Screen

### Tujuan

Mengumpulkan data registrasi pengguna.

### Input

* Full Name
* Email
* Phone Number
* Date of Birth
* Password

### Validation

* Email harus valid.
* Nomor telepon menggunakan format Indonesia.
* Password minimal 8 karakter dan mengandung huruf serta angka.

### Behavior

* Tombol Continue disabled sampai seluruh data valid.
* Duplicate email menampilkan pesan error.
* Duplicate phone number menampilkan pesan error.
* Jika berhasil, pengguna diarahkan ke Upload KTP & Selfie.

---

## 7.5 Upload KTP & Selfie

### Tujuan

Melengkapi proses KYC.

### Validation

* Format file JPG atau PNG.
* Maksimum ukuran 5 MB per file.
* KTP dan selfie wajib diunggah.

### Behavior

* Menampilkan progress upload.
* Setelah berhasil, status dokumen menjadi PENDING.
* Pengguna dapat melanjutkan proses registrasi.

---

## 7.6 OTP Verification

### Tujuan

Memverifikasi nomor telepon pengguna.

### Behavior

* Input OTP 6 digit.
* OTP memiliki masa berlaku sesuai kebijakan backend.
* Pengguna dapat meminta OTP ulang.
* Setelah berhasil, akun diaktifkan dan pengguna diarahkan ke Registration Success Screen.

---

## 7.7 Login Screen

### Behavior

* Login menggunakan email atau nomor telepon dan password.
* Jika biometric tersedia, pengguna dapat menggunakan biometric login.
* Token disimpan ke secure storage setelah login berhasil.
* Setelah beberapa kali gagal login, backend dapat menerapkan cooldown policy.

---

## 7.8 Dashboard

### No Active Loan

* Menampilkan informasi bahwa pengguna belum memiliki pinjaman aktif.
* Menampilkan tombol Ajukan Pinjaman.

### Application Processing

* Menampilkan status pengajuan sedang diproses.
* Tombol pengajuan baru disabled.

### Active Loan

* Menampilkan sisa hutang.
* Menampilkan tagihan terdekat.
* Menampilkan shortcut ke Loan Detail.
* Tombol Ajukan Pinjaman disabled.

### Rejected Application

* Menampilkan status penolakan terakhir.
* Pengguna dapat mengajukan pinjaman kembali.

---

## 7.9 Apply Loan

### Input

* Nominal Pinjaman
* Tenor Pinjaman

### Validation

* Maksimum pinjaman Rp12.000.000.
* Minimum tenor 1 bulan.
* Maksimum tenor 12 bulan.
* Pengguna tidak boleh memiliki pinjaman ACTIVE.
* Pengguna tidak boleh memiliki pengajuan PENDING.

### Behavior

* Memanggil endpoint eligibility saat screen dibuka.
* Menampilkan estimasi cicilan secara realtime.
* Tombol Review aktif setelah seluruh data valid.

---

## 7.10 Review Application

### Behavior

* Menampilkan ringkasan nominal pinjaman.
* Menampilkan tenor.
* Menampilkan estimasi cicilan bulanan.
* Menampilkan tanggal jatuh tempo pertama.
* Pengguna wajib mencentang konfirmasi sebelum submit.

---

## 7.11 Application Processing

### Behavior

* Menampilkan Application ID.
* Menampilkan status PENDING.
* Sistem melakukan polling status secara periodik atau menerima push notification.
* Jika approved → Accepted Result.
* Jika rejected → Rejected Result.

---

## 7.12 Accepted Result

### Behavior

* Menampilkan Loan ID.
* Menampilkan nominal pinjaman.
* Menampilkan tenor.
* Menampilkan cicilan bulanan.
* Menampilkan outstanding awal.
* Menampilkan informasi bahwa notifikasi telah dikirim.

---

## 7.13 Rejected Result

### Behavior

* Menampilkan alasan penolakan yang aman untuk pengguna.
* Menampilkan informasi bahwa notifikasi telah dikirim.
* Tombol kembali ke Dashboard.

---

## 7.14 Loan Detail

### Behavior

* Menampilkan principal amount.
* Menampilkan remaining balance.
* Menampilkan status pinjaman.
* Menampilkan tanggal pencairan dan jatuh tempo.
* Menampilkan daftar cicilan.

### Loan Status

* ACTIVE
* PAID_OFF
* DEFAULTED
* CANCELLED

### Installment Status

* PENDING
* PAID
* OVERDUE
* PARTIALLY_PAID

---

## 7.15 Payment

### Behavior

* Menampilkan tagihan yang harus dibayar.
* Menampilkan metode pembayaran yang tersedia.
* Menampilkan nominal pembayaran.
* Menampilkan status transaksi pembayaran.
* Menampilkan bukti pembayaran setelah transaksi berhasil.

### Payment States

* Processing
* Success
* Failed
* Pending

---

## 7.16 Profile & Settings

### Behavior

* Menampilkan informasi profil pengguna.
* Menampilkan status verifikasi KYC.
* Menampilkan status biometric login.
* Mengelola preferensi notifikasi.
* Mengubah password.
* Logout pengguna.

---

## 7.17 Empty, Loading, and Error States

| Screen        | Loading          | Empty State          | Error State |
| ------------- | ---------------- | -------------------- | ----------- |
| Dashboard     | Skeleton summary | No active loan       | Retry       |
| Loan Detail   | Skeleton list    | No installment       | Retry       |
| Notifications | Spinner          | No notification      | Retry       |
| Upload KYC    | Upload progress  | No document selected | Re-upload   |

---

## 7.18 Accessibility

* Semua field memiliki label yang jelas.
* Error tidak hanya ditampilkan menggunakan warna tetapi juga teks.
* Semua tombol memiliki ukuran sentuh yang memadai.
* Nominal uang dibacakan dengan format yang mudah dipahami screen reader.
* Seluruh komponen mendukung text scaling dari sistem operasi.
