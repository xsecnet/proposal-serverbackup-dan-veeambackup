# PROPOSAL TEKNIS VEEAM BACKUP & REPLICATION SOFTWARE

## PT ASURANSI SAMSUNG TUGU

**Dokumen Revisi 2.0 | Mei 2026**

Diajukan oleh:
**PT DIMENSI MANDIRI TEKNOLOGI**

---

## DAFTAR ISI

1. [Kontrol Dokumen](#1-kontrol-dokumen)
2. [Ringkasan Eksekutif](#2-ringkasan-eksekutif)
3. [Latar Belakang & Analisis Kebutuhan](#3-latar-belakang--analisis-kebutuhan)
4. [Tujuan Pengadaan Software](#4-tujuan-pengadaan-software)
5. [Solusi Veeam Backup & Replication](#5-solusi-veeam-backup--replication)
6. [Arsitektur & Komponen Veeam](#6-arsitektur--komponen-veeam)
7. [Perhitungan Lisensi & Instance](#7-perhitungan-lisensi--instance)
8. [Backup Policy & Retention Strategy](#8-backup-policy--retention-strategy)
9. [Use Case & Skenario Operasional](#9-use-case--skenario-operasional)
10. [Integrasi dengan Infrastruktur Existing](#10-integrasi-dengan-infrastruktur-existing)
11. [Endpoint Backup & Management](#11-endpoint-backup--management)
12. [Monitoring, Reporting & Alerting](#12-monitoring-reporting--alerting)
13. [Ruang Lingkup Implementasi](#13-ruang-lingkup-implementasi)
14. [Timeline](#14-timeline)
15. [Bill of Material (Lisensi)](#15-bill-of-material-lisensi)
16. [Support & Maintenance](#16-support--maintenance)
17. [Penutup](#17-penutup)

---

## 1. KONTROL DOKUMEN

| Item | Detail |
|------|--------|
| **Nama Klien** | PT Asuransi Samsung Tugu |
| **Nama Dokumen** | Proposal Teknis Veeam Backup & Replication Software |
| **Versi** | 2.0 |
| **Tanggal** | Mei 2026 |
| **Disiapkan Oleh** | PT Dimensi Mandiri Teknologi |
| **Klasifikasi** | Rahasia / Confidential |

| Versi | Tanggal | Keterangan |
|-------|---------|------------|
| 1.0 | April 2026 | Draft awal (gabung dengan proposal server) |
| 1.1 | April 2026 | Revisi BoM lisensi |
| 2.0 | Mei 2026 | Dokumen dipisah, detail lisensi & policy berdasarkan meeting 08 Mei 2026 |

---


## 2. RINGKASAN EKSEKUTIF

### Mengapa Veeam?

Dalam lanskap ancaman siber dan regulasi yang semakin ketat, PT Asuransi Samsung Tugu membutuhkan solusi backup software yang tidak hanya melakukan pencadangan, tetapi juga menjamin **pemulihan data yang cepat, terverifikasi, dan terdokumentasi**.

**Veeam Backup & Replication** adalah solusi #1 dunia untuk Modern Data Protection yang telah dipercaya oleh **450.000+ pelanggan** termasuk 82% dari Fortune 500 companies. Veeam secara konsisten dinobatkan sebagai **Leader** di Gartner Magic Quadrant untuk Enterprise Backup & Recovery Software.

### Tantangan Utama Samsung Tugu

| No | Tantangan | Dampak |
|----|-----------|--------|
| 1 | Backup endpoint dilakukan **manual** oleh user | Data tidak konsisten, tidak ter-backup |
| 2 | Tidak ada **reporting & monitoring** backup | Tidak tahu status backup berhasil/gagal |
| 3 | Tidak ada **retention policy** terdefinisi | Risiko compliance (OJK) & data loss |
| 4 | **Recovery belum teruji** | Tidak ada jaminan data bisa di-restore |
| 5 | **Beragam workload** (VM, Physical, Endpoint, NAS) tanpa solusi terpadu | Kompleksitas management |
| 6 | Backup ke tape via **SAS tanpa automasi** | Proses lambat & rentan error |

### Solusi yang Ditawarkan

Kami mengusulkan implementasi **Veeam Data Platform Advanced** dengan total **40 Universal Instances** yang mencakup:

```
┌────────────────────────────────────────────────────────────────┐
│           VEEAM DATA PLATFORM ADVANCED - COVERAGE              │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  ✅ Virtual Machine Backup         (VMware/Hyper-V)           │
│  ✅ Physical Server Backup         (Windows/Linux)            │
│  ✅ NAS/File Share Backup          (SMB/NFS)                  │
│  ✅ Endpoint/Workstation Backup    (68 PC via Veeam Agent)    │
│  ✅ Tape Archival                  (File-to-Tape LTO-9)       │
│  ✅ NetApp Storage Integration     (Snapshot Orchestration)   │
│  ✅ Automated Reporting            (Compliance & Operations)  │
│  ✅ Instant Recovery               (RTO < 15 menit)           │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### Return on Investment (ROI)

| Metrik | Sebelum Veeam | Setelah Veeam | Improvement |
|--------|--------------|---------------|-------------|
| Backup Success Rate | ~60% (manual) | >99% (automated) | +39% |
| Recovery Time (VM) | 48-72 jam | <15 menit | **99% faster** |
| Recovery Time (Endpoint) | 1-2 hari | 1-2 jam | **95% faster** |
| Admin Time untuk Backup | 4-6 jam/hari | <30 menit/hari | **90% reduction** |
| Compliance Readiness | Tidak ada | Full audit trail | **100% compliant** |
| Data Loss Risk | Tinggi | Minimal (RPO 24 jam) | **Drastically reduced** |

---

## 3. LATAR BELAKANG & ANALISIS KEBUTUHAN

### 3.1 Existing Environment

| Komponen | Spesifikasi | Status Backup |
|----------|-------------|---------------|
| **Endpoint/PC** | ±68 unit | ❌ Manual copy ke NAS |
| **Server IBM (Physical)** | Production workload | ⚠️ Backup via SAS ke Tape (manual) |
| **Virtual Machines** | Multiple VM | ❌ Tidak ada automated backup |
| **NAS** | 20 TB | ⚠️ Digunakan sebagai target manual copy |
| **Tape Library** | LTO-9, 15 TB | ⚠️ Manual operation |
| **NetApp Storage** | Production data | ⚠️ Snapshot only (lokal) |

### 3.2 Kebutuhan Berdasarkan Meeting 08 Mei 2026

Berdasarkan hasil diskusi pada meeting tanggal 08 Mei 2026, kebutuhan software backup mencakup:

**A. Cakupan Proteksi:**
- Virtual Machine (seluruh VM production)
- Physical Server (IBM existing)
- NAS/File Share (20 TB existing)
- Endpoint/User (±68 PC)

**B. Mekanisme Backup:**
- Full Backup (baseline)
- Incremental Backup (daily changes)
- Differential Backup (opsional untuk workload tertentu)
- File-to-Tape archival

**C. Retention & Recovery:**
- Retention policy yang terdefinisi jelas
- Total repository requirement ±80 TB
- Kemampuan restore granular (file, folder, application item)

**D. Endpoint Automation:**
- Otomasi backup endpoint ke NAS/repository
- Reporting & dashboard
- Alternatif dari instalasi image manual

**E. Instance Calculation:**
- Backup ≤500 GB → belum dihitung 1 instance
- Backup >500 GB → dihitung 1 instance

---

## 4. TUJUAN PENGADAAN SOFTWARE

Pengadaan Veeam Backup & Replication ini bertujuan untuk:

1. **Mengotomasi** seluruh proses backup dari manual menjadi terjadwal & terpusat
2. **Memproteksi** seluruh workload (VM, Physical, Endpoint, NAS) dalam satu platform
3. **Menetapkan retention policy** yang jelas dan sesuai regulasi
4. **Menyediakan reporting & monitoring** untuk visibility operasional
5. **Mempercepat recovery** dengan fitur Instant VM Recovery & file-level restore
6. **Mengintegrasikan** backup dengan Tape Library LTO-9 dan NetApp Storage
7. **Memenuhi compliance** terhadap regulasi OJK terkait perlindungan data

---


## 5. SOLUSI VEEAM BACKUP & REPLICATION

### 5.1 Veeam Data Platform Advanced

Kami mengusulkan **Veeam Data Platform Advanced** edition yang mencakup:

| Fitur | Deskripsi | Manfaat untuk Samsung Tugu |
|-------|-----------|---------------------------|
| **Veeam Backup & Replication** | Engine backup utama | Backup & restore seluruh workload |
| **Veeam ONE** | Monitoring & reporting | Dashboard real-time, compliance report |
| **Veeam Agent** | Endpoint/physical backup | Proteksi 68 PC + server physical |
| **Universal License** | Flexible licensing | 1 license untuk semua workload type |
| **Enterprise Plus Features** | Advanced capabilities | Dedup, WAN Accel, Storage Integration |

### 5.2 Keunggulan Veeam vs Kompetitor

| Fitur | Veeam | Veritas NetBackup | Commvault | Acronis |
|-------|-------|-------------------|-----------|---------|
| Instant VM Recovery | ✅ <15 min | ❌ Hours | ⚠️ Complex | ❌ N/A |
| Agentless VM Backup | ✅ | ⚠️ Limited | ✅ | ❌ |
| NAS Backup (Unstructured) | ✅ Native | ✅ | ✅ | ⚠️ Limited |
| Tape Integration | ✅ Native | ✅ | ✅ | ❌ |
| NetApp Integration | ✅ Native Snapshot | ⚠️ Plugin | ⚠️ Plugin | ❌ |
| Endpoint Protection | ✅ Veeam Agent | ❌ Separate SKU | ⚠️ Add-on | ✅ |
| Ease of Deployment | ✅ Hours | ❌ Days/Weeks | ❌ Days | ✅ |
| Universal License | ✅ Any workload | ❌ Per-type | ❌ Per-type | ❌ |
| TCO (3 Year) | $$$ | $$$$$ | $$$$$ | $$$ |
| Gartner Leader | ✅ | ✅ | ✅ | ❌ |

### 5.3 Fitur Utama untuk Samsung Tugu

#### A. Instant VM Recovery
Menjalankan VM langsung dari backup file tanpa perlu restore penuh — RTO < 15 menit.

#### B. SureBackup (Automated Recovery Verification)
Secara otomatis menguji apakah backup dapat di-restore, memberikan **jaminan** bahwa data benar-benar recoverable.

#### C. Veeam Agent for Workstations
Proteksi endpoint dengan:
- Backup otomatis terjadwal
- Image-level backup (full system)
- File-level backup (selected folders)
- Bare-metal restore capability
- Central management dari Veeam console

#### D. NAS Backup
- Backup NAS/File Share via SMB/NFS
- Change File Tracking (CFT) untuk incremental cepat
- File-level restore tanpa perlu restore seluruh NAS

#### E. Tape Integration (File-to-Tape)
- Backup repository → Tape LTO-9
- Media rotation & vault tracking
- Archival untuk long-term retention

#### F. NetApp Storage Integration
- Storage snapshot orchestration
- Backup from storage snapshot (zero-impact)
- Veeam Explorer for Storage Snapshots

---

## 6. ARSITEKTUR & KOMPONEN VEEAM

### 6.1 Komponen Veeam

```
┌──────────────────────────────────────────────────────────────────────────┐
│              ARSITEKTUR VEEAM - PT SAMSUNG TUGU                           │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌───────────────────────────────────────────────────────────────────┐   │
│  │                    VEEAM BACKUP SERVER                             │   │
│  │              (Installed on xFusion 2288H V7)                       │   │
│  │                                                                    │   │
│  │  ┌──────────────┐ ┌──────────────┐ ┌────────────────────────┐    │   │
│  │  │ Veeam B&R    │ │ Veeam ONE    │ │ Veeam Enterprise       │    │   │
│  │  │ Server       │ │ Server       │ │ Manager                │    │   │
│  │  │ (Job Engine) │ │ (Monitoring) │ │ (Central Management)   │    │   │
│  │  └──────────────┘ └──────────────┘ └────────────────────────┘    │   │
│  └───────────────────────────────────────────────────────────────────┘   │
│                                                                           │
│  ┌─────────────────────────────────────┐                                 │
│  │        BACKUP PROXY                  │                                 │
│  │  (Data mover - dapat multiple)       │                                 │
│  │  • VMware: Virtual Appliance mode    │                                 │
│  │  • Physical: Direct SAN / Network    │                                 │
│  └─────────────────────────────────────┘                                 │
│                                                                           │
│  ┌─────────────────────────────────────┐                                 │
│  │        BACKUP REPOSITORY             │                                 │
│  │  • Primary: xFusion RAID-6 (80 TB)  │                                 │
│  │  • Secondary: Tape LTO-9 (15 TB)    │                                 │
│  │  • Intermediate: NAS 20 TB          │                                 │
│  └─────────────────────────────────────┘                                 │
│                                                                           │
│  ┌─────────────────────────────────────┐                                 │
│  │        VEEAM AGENTS                  │                                 │
│  │  • 68 PC/Endpoint (Workstation)      │                                 │
│  │  • IBM Server (Physical Server)      │                                 │
│  │  • Managed centrally via console     │                                 │
│  └─────────────────────────────────────┘                                 │
│                                                                           │
└──────────────────────────────────────────────────────────────────────────┘
```

### 6.2 System Requirements Veeam Server

| Komponen | Minimum | Rekomendasi (Samsung Tugu) | Status |
|----------|---------|---------------------------|--------|
| **CPU** | 4 cores | 64 cores (Xeon Gold 6430 x2) | ✅ Exceed |
| **RAM** | 8 GB | 128 GB DDR5 | ✅ Exceed |
| **OS Disk** | 100 GB SSD | 960 GB SSD (RAID-1) | ✅ Exceed |
| **Repository** | - | 80 TB RAID-6 | ✅ Sized |
| **Network** | 1 Gbps | 10 Gbps (4 port) | ✅ Exceed |
| **OS** | Windows Server 2019+ | Windows Server 2022 | ✅ Compatible |

### 6.3 Data Flow per Workload

```
┌─────────────────────────────────────────────────────────────┐
│                    BACKUP DATA FLOW                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  VM (VMware/Hyper-V)                                        │
│  └──► Veeam Proxy ──► Dedup+Compress ──► Repository (80TB) │
│                                              │               │
│  Physical Server (IBM)                       │               │
│  └──► Veeam Agent ──► Dedup+Compress ──► Repository (80TB) │
│                                              │               │
│  Endpoint (68 PC)                            │               │
│  └──► Veeam Agent ──► NAS (20TB) ─────► Repository (80TB) │
│                                              │               │
│  NAS File Share                              │               │
│  └──► Veeam NAS Backup ──────────────► Repository (80TB)   │
│                                              │               │
│  NetApp Storage                              ▼               │
│  └──► Snapshot Integration ──────────► Repository (80TB)   │
│                                              │               │
│                                              ▼               │
│                                    ┌─────────────────┐      │
│                                    │ TAPE LTO-9      │      │
│                                    │ (Archival Copy) │      │
│                                    │ Long-term       │      │
│                                    └─────────────────┘      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. PERHITUNGAN LISENSI & INSTANCE

### 7.1 Model Lisensi Veeam Universal License (VUL)

Veeam Universal License menggunakan model **per-instance** yang fleksibel:

| Workload Type | Aturan Perhitungan Instance |
|---------------|----------------------------|
| **Virtual Machine** | 1 VM = 1 Instance |
| **Physical Server (Agent)** | 1 Server = 1 Instance |
| **NAS/File Share** | Per 500 GB source data = 1 Instance |
| **Endpoint/Workstation** | 3 Workstation = 1 Instance |
| **Cloud VM** | 1 Cloud VM = 1 Instance |

> **Catatan penting dari meeting:** Backup ≤500 GB belum dihitung 1 instance. Backup >500 GB dihitung 1 instance.

### 7.2 Kalkulasi Instance untuk Samsung Tugu

| No | Workload | Jumlah | Perhitungan | Instance |
|----|----------|--------|-------------|----------|
| 1 | **Virtual Machines** | 10 VM (estimasi) | 10 x 1 instance | **10** |
| 2 | **Physical Server (IBM)** | 3 server (estimasi) | 3 x 1 instance | **3** |
| 3 | **NAS/File Share** | 20 TB | 20.000 GB ÷ 500 GB = 40 | **40** |*
| 4 | **Endpoint/Workstation** | 68 PC | 68 ÷ 3 = 22.67 → 23 | **23** |
| | | | **SUBTOTAL** | **76** |

> *Catatan: NAS instance dihitung per 500GB data source yang di-backup. Jika tidak seluruh NAS di-backup, jumlah instance akan lebih rendah.

### 7.3 Rekomendasi Lisensi

Mempertimbangkan kebutuhan aktual dan ruang pertumbuhan:

| Paket | Jumlah Instance | Keterangan |
|-------|----------------|------------|
| Veeam Data Platform Advanced Universal | 10 instance/pack | Per pack |
| **Jumlah pack yang dibutuhkan** | **4 pack** | **= 40 instances** |

**Justifikasi 40 instance (4 pack x 10):**

| Prioritas | Alokasi Instance | Workload |
|-----------|-----------------|----------|
| **P1 - Critical** | 10 instance | VM Production (10 VM) |
| **P2 - High** | 3 instance | Physical Server IBM |
| **P3 - Medium** | 23 instance | Endpoint (68 PC ÷ 3) |
| **P4 - Flexible** | 4 instance | NAS partial / growth buffer |
| **TOTAL** | **40 instance** | |

> **Catatan:** Untuk NAS 20 TB yang membutuhkan 40 instance jika full backup, dapat dioptimalkan dengan:
> - Backup hanya folder critical (bukan seluruh 20 TB)
> - Menggunakan File-to-Tape untuk archival data lama
> - Penambahan lisensi di tahun berikutnya sesuai kebutuhan

---



## 8. BACKUP POLICY & RETENTION STRATEGY

### 8.1 Strategi Backup Multi-Tier

```
┌─────────────────────────────────────────────────────────────────────┐
│                  BACKUP STRATEGY - SAMSUNG TUGU                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─── TIER 1: DISK (Primary) ────────────────────────────────────┐  │
│  │  Target: xFusion Repository (80 TB RAID-6)                     │  │
│  │  Method: Full + Incremental Forever                            │  │
│  │  Retention: 4 minggu (28 restore points)                       │  │
│  │  RTO: < 15 menit (Instant Recovery)                            │  │
│  │  RPO: 24 jam (daily backup)                                    │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                              │                                       │
│                              ▼                                       │
│  ┌─── TIER 2: NAS (Secondary/Staging) ───────────────────────────┐  │
│  │  Target: NAS Existing (20 TB)                                  │  │
│  │  Use: Endpoint staging + file-level copies                     │  │
│  │  Retention: 2 minggu                                           │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                              │                                       │
│                              ▼                                       │
│  ┌─── TIER 3: TAPE (Archival) ───────────────────────────────────┐  │
│  │  Target: Tape Library LTO-9 (15 TB)                            │  │
│  │  Method: File-to-Tape (monthly archival)                       │  │
│  │  Retention: 12 bulan+ (long-term compliance)                   │  │
│  │  Use: Regulatory retention, disaster recovery                  │  │
│  └────────────────────────────────────────────────────────────────┘  │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### 8.2 Backup Schedule per Workload

| Workload | Full Backup | Incremental | Waktu Eksekusi | Window |
|----------|-------------|-------------|----------------|--------|
| **VM Production** | Minggu 00:00 | Setiap hari 22:00 | ~3-4 jam | Off-peak |
| **Physical Server** | Minggu 02:00 | Setiap hari 23:00 | ~2-3 jam | Off-peak |
| **Endpoint (68 PC)** | Sabtu 01:00 | Setiap hari 12:00 | ~4-6 jam | Lunch break |
| **NAS File Share** | Minggu 04:00 | Setiap hari 01:00 | ~2-3 jam | Off-peak |
| **Tape Archival** | 1x/bulan (Sabtu) | - | ~6-8 jam | Weekend |

### 8.3 Retention Policy Matrix

| Workload | On-Disk (Tier 1) | On-NAS (Tier 2) | On-Tape (Tier 3) |
|----------|-----------------|-----------------|------------------|
| **VM Production** | 4 minggu | - | 12 bulan |
| **Physical Server** | 4 minggu | - | 12 bulan |
| **Endpoint** | 2 minggu | 1 minggu (staging) | 6 bulan |
| **NAS File Share** | 4 minggu | - | 12 bulan |

### 8.4 Backup Method Explained

| Metode | Deskripsi | Kapan Digunakan |
|--------|-----------|-----------------|
| **Full Backup** | Backup seluruh data dari awal | Baseline mingguan/bulanan |
| **Incremental** | Hanya perubahan sejak backup terakhir | Harian (hemat space & waktu) |
| **Synthetic Full** | Membuat full backup dari chain incremental | Menggantikan active full (zero-impact) |
| **File-to-Tape** | Copy backup ke tape untuk archival | Monthly untuk long-term retention |

---

## 9. USE CASE & SKENARIO OPERASIONAL

### Use Case 1: Automated Daily Backup - Zero Touch

**Skenario:** Setiap hari, seluruh workload harus ter-backup tanpa intervensi manual.

```
┌─────────────────────────────────────────────────────────────┐
│              DAILY BACKUP AUTOMATION FLOW                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  22:00  ──► VM Incremental Backup Job mulai                 │
│  22:30  ──► Physical Server Incremental mulai               │
│  23:00  ──► NAS Incremental Backup mulai                    │
│  01:00  ──► Semua job selesai                               │
│  01:05  ──► Veeam ONE kirim email report ke IT Admin        │
│  07:00  ──► IT Admin review dashboard (green = sukses)      │
│                                                              │
│  RESULT: Zero manual intervention, full visibility          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**Benefit:**
- IT Admin tidak perlu lagi menjalankan backup manual
- Waktu yang dihemat: **4-6 jam/hari** → dialokasikan untuk tugas lain
- Konsistensi backup 100% terjamin

### Use Case 2: Instant VM Recovery - Database Corruption

**Skenario:** Aplikasi core insurance mengalami database corruption pada Selasa jam 10:00. Data terakhir yang valid adalah backup Senin malam.

| Langkah | Waktu | Aktivitas |
|---------|-------|-----------|
| 1 | 10:00 | Insiden terdeteksi - aplikasi error |
| 2 | 10:05 | Admin buka Veeam Console |
| 3 | 10:07 | Pilih restore point Senin 22:00 |
| 4 | 10:08 | Klik "Instant VM Recovery" |
| 5 | 10:10 | VM berjalan langsung dari backup file |
| 6 | 10:12 | Aplikasi kembali online (RTO: 12 menit) |
| 7 | Background | Storage vMotion memigrasikan VM ke production storage |

**Tanpa Veeam:** Restore manual dari tape → 24-48 jam downtime.
**Dengan Veeam:** Instant Recovery → **12 menit** downtime.

### Use Case 3: Endpoint Self-Service Restore

**Skenario:** User accounting secara tidak sengaja menghapus file Excel laporan keuangan Q1 2026 yang sudah final.

| Metode Lama | Metode Baru (Veeam) |
|------------|---------------------|
| User lapor ke IT | User bisa self-service restore via Veeam Agent |
| IT cari file di NAS manual | Atau IT restore via central console |
| Tidak pasti file ada | Veeam catalog menjamin file tersedia |
| Waktu: 1-4 jam | Waktu: **< 5 menit** |
| Risiko file hilang permanen | File selalu ada di backup repository |

### Use Case 4: SureBackup - Jaminan Recoverability

**Skenario:** Audit internal meminta bukti bahwa sistem backup benar-benar berfungsi dan data dapat dipulihkan.

```
┌─────────────────────────────────────────────────────────────┐
│              SUREBACKUP VERIFICATION                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Veeam otomatis membuat Virtual Lab (isolated network)   │
│  2. VM di-restore dalam lab tanpa affect production         │
│  3. Automated tests dijalankan:                             │
│     ✅ VM boots successfully                                │
│     ✅ OS responds to ping                                  │
│     ✅ Application port responds                            │
│     ✅ Database consistency check                           │
│     ✅ Custom scripts (opsional)                            │
│  4. Report generated → audit evidence                       │
│  5. Lab otomatis di-cleanup                                 │
│                                                              │
│  RESULT: Bukti terverifikasi bahwa backup = recoverable     │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Use Case 5: NAS-to-Tape Archival untuk Compliance OJK

**Skenario:** Regulasi OJK mengharuskan data polis dan klaim disimpan minimal 5 tahun.

| Fase | Proses |
|------|--------|
| Daily | Data polis masuk ke NAS via aplikasi |
| Weekly | Veeam backup NAS ke repository (incremental) |
| Monthly | Veeam File-to-Tape job copy ke LTO-9 |
| Yearly | Tape dirotasi, disimpan di vault/brankas |
| Saat Audit | IT search via Veeam catalog → restore file spesifik |

**Benefit:** Compliance terjamin, data retrieval dalam **hitungan menit** bukan hari.

### Use Case 6: Endpoint Image Deployment untuk 68 PC

**Skenario:** Samsung Tugu ingin standardisasi PC dengan Golden Image + personalized data per user.

```
┌─────────────────────────────────────────────────────────────┐
│              ENDPOINT IMAGE MANAGEMENT                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  PREPARE:                                                    │
│  1. IT buat 1 PC dengan OS + Apps standard (Golden Image)   │
│  2. Veeam Agent backup Golden Image ke repository           │
│                                                              │
│  DEPLOY (New PC / PC Replacement):                          │
│  3. Boot dari Veeam Recovery Media (USB/PXE)                │
│  4. Restore Golden Image ke PC baru                         │
│  5. Restore user data dari backup endpoint lama             │
│  6. PC siap pakai dalam 1-2 jam                             │
│                                                              │
│  ONGOING:                                                    │
│  7. Setiap PC di-backup otomatis setiap hari               │
│  8. Dashboard menunjukkan status 68 PC                      │
│  9. Alert jika ada PC yang gagal backup                     │
│                                                              │
│  RESULT: Standardisasi + proteksi tanpa effort manual       │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 10. INTEGRASI DENGAN INFRASTRUKTUR EXISTING

### 10.1 Integrasi dengan NAS Existing (20 TB)

| Aspek | Konfigurasi |
|-------|-------------|
| **Protokol** | SMB/NFS via 10GbE |
| **Fungsi** | Intermediate repository untuk endpoint staging |
| **Backup Policy** | NAS di-backup ke xFusion repository (weekly full + daily incremental) |
| **Retention di NAS** | 1 minggu (staging only) |
| **Flow** | Endpoint → NAS → xFusion Repo → Tape |

### 10.2 Integrasi dengan Tape Library LTO-9

| Aspek | Konfigurasi |
|-------|-------------|
| **Koneksi** | SAS (existing cable ±3 meter) |
| **Fungsi** | Long-term archival (Tier 3) |
| **Job Type** | File-to-Tape (monthly) |
| **Media Pool** | GFS (Grandfather-Father-Son) rotation |
| **Retention** | 12 bulan on-tape |
| **Management** | Veeam Tape Management (media tracking, vault) |

### 10.3 Integrasi dengan NetApp Storage

| Aspek | Konfigurasi |
|-------|-------------|
| **Koneksi** | 10GbE (iSCSI/NFS) |
| **Fungsi** | Backup from storage snapshot |
| **Benefit** | Zero-impact backup (no load on production) |
| **Feature** | Veeam Explorer for Storage Snapshots |
| **Policy** | Snapshot orchestration via Veeam scheduler |

### 10.4 Integrasi dengan Server IBM Existing

| Aspek | Konfigurasi |
|-------|-------------|
| **Agent** | Veeam Agent for Windows/Linux |
| **Koneksi** | 10GbE / 1GbE (tergantung NIC available) |
| **Backup Level** | Image-level (full system) + application-aware |
| **Application** | SQL Server, Oracle, AD, File Server (jika ada) |
| **Restore** | Bare-metal restore, file-level, application item |

---

## 11. ENDPOINT BACKUP & MANAGEMENT

### 11.1 Deployment Strategy untuk 68 PC

```
┌─────────────────────────────────────────────────────────────┐
│              ENDPOINT DEPLOYMENT PHASES                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Phase 1 (Week 1): Pilot Group - 10 PC                     │
│  ├── Install Veeam Agent via GPO/SCCM/Manual               │
│  ├── Configure backup policy (file-level daily)             │
│  ├── Test restore functionality                             │
│  └── Validate reporting & monitoring                        │
│                                                              │
│  Phase 2 (Week 2-3): Rollout - 30 PC                       │
│  ├── Mass deployment via GPO/Script                         │
│  ├── Monitor backup success rate                            │
│  └── Adjust policy berdasarkan feedback                     │
│                                                              │
│  Phase 3 (Week 3-4): Complete - 28 PC remaining            │
│  ├── Final rollout ke seluruh endpoint                      │
│  ├── Full monitoring active                                 │
│  └── Handover ke IT Samsung Tugu                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### 11.2 Backup Configuration per Endpoint

| Parameter | Konfigurasi |
|-----------|-------------|
| **Backup Mode** | File-level (selected folders: Documents, Desktop, AppData) |
| **Schedule** | Daily at 12:00 (lunch break) |
| **Retention** | 14 restore points (2 minggu) |
| **Target** | NAS (primary) → Repository (secondary copy) |
| **Bandwidth Throttle** | 50 Mbps per endpoint (tidak mengganggu kerja) |
| **Notification** | Alert ke admin jika gagal 2x berturut-turut |
| **Encryption** | AES-256 (data at rest) |

### 11.3 Keunggulan vs Manual Backup

| Aspek | Manual (Saat Ini) | Veeam Agent (Proposed) |
|-------|-------------------|------------------------|
| **Konsistensi** | Bergantung pada user | 100% automated |
| **Coverage** | Hanya user yang rajin | Seluruh 68 PC |
| **Reporting** | Tidak ada | Dashboard real-time |
| **Recovery** | Cari file di NAS | Point-in-time restore |
| **Image Restore** | Tidak bisa | Full bare-metal restore |
| **Management** | Per-PC manual | Central console |
| **Effort** | User + IT manual | Zero-touch setelah setup |

---

## 12. MONITORING, REPORTING & ALERTING

### 12.1 Veeam ONE Dashboard

Veeam ONE menyediakan **single-pane-of-glass** monitoring untuk seluruh backup infrastructure:

| Dashboard | Informasi |
|-----------|-----------|
| **Backup Infrastructure** | Status semua backup job, repository utilization |
| **Protected VMs** | Daftar VM yang ter-proteksi vs unprotected |
| **Endpoint Status** | Status 68 PC (last backup, success/fail) |
| **Storage Utilization** | Pemakaian repository, trending, forecast |
| **Alarm Summary** | Active alerts yang perlu perhatian |

### 12.2 Automated Reports

| Report | Frekuensi | Penerima | Konten |
|--------|-----------|----------|--------|
| **Daily Backup Summary** | Harian (07:00) | IT Admin | Job status, failed jobs |
| **Weekly Capacity Report** | Mingguan (Senin) | IT Manager | Storage trending, forecast |
| **Monthly Compliance Report** | Bulanan | Management | SLA compliance, statistics |
| **SureBackup Verification** | Mingguan | IT Admin | Recovery test results |
| **Endpoint Protection Status** | Harian | IT Admin | PC backup coverage |

### 12.3 Alert & Notification

| Alert Level | Trigger | Aksi |
|-------------|---------|------|
| **Critical** | Job gagal 2x berturut-turut | Email + SMS ke IT Admin |
| **Warning** | Repository >80% capacity | Email ke IT Admin + Manager |
| **Warning** | Endpoint tidak backup >48 jam | Email ke IT Admin |
| **Info** | Job berhasil | Log only (dashboard) |
| **Critical** | Tape library error | Email + SMS ke IT Admin |

---

## 13. RUANG LINGKUP IMPLEMENTASI

### Fase 1: Planning & Licensing (Minggu 1-2)

| No | Aktivitas | Deliverable |
|----|-----------|-------------|
| 1 | Finalisasi instance calculation | License Requirement Document |
| 2 | Backup policy design | Backup Policy Document |
| 3 | Retention strategy approval | Signed Retention Matrix |
| 4 | Network & firewall preparation | Port & Protocol List |

### Fase 2: Installation & Configuration (Minggu 3-4)

| No | Aktivitas | Deliverable |
|----|-----------|-------------|
| 5 | Install Veeam B&R + Veeam ONE | Installation Report |
| 6 | Configure backup repository | Repository Configuration Report |
| 7 | Configure tape integration | Tape Media Pool Configuration |
| 8 | Configure NetApp integration | Storage Integration Report |
| 9 | Setup backup proxy | Proxy Configuration Report |

### Fase 3: Job Configuration (Minggu 5-6)

| No | Aktivitas | Deliverable |
|----|-----------|-------------|
| 10 | Create VM backup jobs | Job Configuration Document |
| 11 | Create physical server backup jobs | Job Configuration Document |
| 12 | Create NAS backup jobs | Job Configuration Document |
| 13 | Create tape backup jobs | Tape Job Configuration |
| 14 | Configure retention policies | Retention Policy Report |

### Fase 4: Endpoint Deployment (Minggu 7-8)

| No | Aktivitas | Deliverable |
|----|-----------|-------------|
| 15 | Pilot deployment (10 PC) | Pilot Test Report |
| 16 | Mass rollout (58 PC) | Deployment Status Report |
| 17 | Configure endpoint policies | Endpoint Policy Document |
| 18 | Validate endpoint backup | Endpoint Backup Verification |

### Fase 5: Testing & Handover (Minggu 9-10)

| No | Aktivitas | Deliverable |
|----|-----------|-------------|
| 19 | Full backup cycle test | Backup Test Report |
| 20 | Restore test (VM, file, endpoint) | Restore Test Report |
| 21 | SureBackup verification | SureBackup Report |
| 22 | Monitoring & reporting setup | Veeam ONE Configuration |
| 23 | Knowledge transfer | Training Documentation |
| 24 | UAT & BAST | Signed UAT + BAST |

---

## 14. TIMELINE

```
Minggu:  1   2   3   4   5   6   7   8   9  10
         ├───┼───┼───┼───┼───┼───┼───┼───┼───┤
Phase 1  ████████
         Planning & Licensing
         
Phase 2          ████████
                 Installation & Config
                 
Phase 3                  ████████
                         Job Configuration
                         
Phase 4                          ████████
                                 Endpoint Deployment
                                 
Phase 5                                  ████████
                                         Testing & Handover
```

---

## 15. BILL OF MATERIAL (LISENSI)

| No | Product | Deskripsi | Qty | Subscription |
|----|---------|-----------|-----|--------------|
| 1 | **Veeam Data Platform Advanced Universal** | Subscription License, Enterprise Plus Edition features, 10 instance pack | 4 pack | 1 Year |
| 2 | **Production Support (24/7)** | Included in subscription - 24/7 phone & email support | 4 pack | 1 Year |

**Total: 40 Universal Instances** dengan Production (24/7) Support selama 1 tahun.

### Catatan Lisensi:
- **Subscription model**: Renewal tahunan (bukan perpetual)
- **Upgrade**: Termasuk semua major & minor version updates selama subscription aktif
- **Support**: Production 24/7 → response time 30 menit untuk critical issues
- **Portability**: Instance dapat dipindahkan antar workload type kapan saja
- **Scalability**: Penambahan instance di masa depan cukup beli pack tambahan

---

## 16. SUPPORT & MAINTENANCE

### 16.1 Veeam Official Support

| Level | Detail |
|-------|--------|
| **Support Tier** | Production (24/7) |
| **Response Time** | Severity 1: 30 menit, Severity 2: 2 jam |
| **Channel** | Phone + Web Portal + Email |
| **Coverage** | 24 jam x 7 hari x 365 hari |
| **Updates** | Semua version updates termasuk |

### 16.2 DIMIGI Support

| Level | Detail |
|-------|--------|
| **L1 Support** | Email & phone (jam kerja) - DIMIGI engineer |
| **L2 Support** | Remote session - Senior engineer |
| **L3 Support** | Onsite + escalation ke Veeam TAC |
| **Preventive Maintenance** | 2x per tahun (check health, update patch) |
| **Knowledge Transfer** | 1 sesi training (4 jam) untuk IT Samsung Tugu |
| **Response Time** | NBD (Next Business Day) untuk non-critical |

### 16.3 Escalation Path

```
┌─────────────────────────────────────────────────────────────┐
│              ESCALATION PATH                                 │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Level 1: IT Samsung Tugu (Self-service via Veeam Console)  │
│      │                                                       │
│      ▼ (jika tidak resolve dalam 2 jam)                     │
│  Level 2: DIMIGI Engineer (Remote/Phone)                    │
│      │                                                       │
│      ▼ (jika tidak resolve dalam 4 jam)                     │
│  Level 3: DIMIGI Senior Engineer (Onsite)                   │
│      │                                                       │
│      ▼ (jika product bug/critical issue)                    │
│  Level 4: Veeam Technical Support (24/7)                    │
│      │                                                       │
│      ▼ (jika escalation required)                           │
│  Level 5: Veeam R&D Engineering                             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 17. PENUTUP

Demikian Proposal Teknis Veeam Backup & Replication Software ini kami sampaikan sebagai solusi **modern data protection** yang komprehensif untuk PT Asuransi Samsung Tugu.

Implementasi Veeam Data Platform Advanced dengan **40 Universal Instances** akan mentransformasi operasional backup Samsung Tugu dari proses manual yang berisiko menjadi **sistem otomatis, termonitor, dan terverifikasi**:

| Aspek | Transformasi |
|-------|-------------|
| **Proses** | Manual → Fully Automated |
| **Visibility** | Blind → Real-time Dashboard |
| **Recovery** | Hari → Menit |
| **Compliance** | Tidak ada → Full Audit Trail |
| **Coverage** | Parsial → Seluruh Workload |
| **Verification** | Tidak pernah diuji → SureBackup otomatis |

### Mengapa Memilih DIMIGI sebagai Implementation Partner?

| Keunggulan | Detail |
|------------|--------|
| **Veeam Certified Partner** | Resmi dan berpengalaman implementasi Veeam |
| **Track Record** | Puluhan client enterprise dengan solusi serupa |
| **Local Support** | Tim engineer lokal di Jakarta, response cepat |
| **End-to-End** | Hardware + Software + Implementasi + Support dalam 1 vendor |
| **Flexibility** | Pola kerja menyesuaikan kebutuhan klien |
| **Post-Implementation** | PM berkala + knowledge transfer + on-call support |

---

**PT Dimensi Mandiri Teknologi**

*"Your Trusted IT Solutions Partner"*

---

> **Catatan:** Dokumen ini merupakan bagian dari paket proposal yang terdiri dari:
> 1. **Proposal Teknis Server Data Backup** (dokumen terpisah - hardware)
> 2. **Proposal Teknis Veeam Backup & Replication Software** (dokumen ini - software & lisensi)
