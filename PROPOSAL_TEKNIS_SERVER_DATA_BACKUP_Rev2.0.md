# PROPOSAL TEKNIS PENGADAAN SERVER DATA BACKUP

## PT ASURANSI SAMSUNG TUGU

**Dokumen Revisi 2.0 | Mei 2026**

Diajukan oleh:
**PT DIMENSI MANDIRI TEKNOLOGI**

---

## DAFTAR ISI

1. [Kontrol Dokumen](#1-kontrol-dokumen)
2. [Ringkasan Eksekutif](#2-ringkasan-eksekutif)
3. [Latar Belakang & Analisis Kebutuhan](#3-latar-belakang--analisis-kebutuhan)
4. [Tujuan Pengadaan](#4-tujuan-pengadaan)
5. [Solusi yang Ditawarkan](#5-solusi-yang-ditawarkan)
6. [Spesifikasi Teknis Server](#6-spesifikasi-teknis-server)
7. [Desain Arsitektur & Topologi](#7-desain-arsitektur--topologi)
8. [Use Case & Skenario Implementasi](#8-use-case--skenario-implementasi)
9. [Kapasitas & Sizing](#9-kapasitas--sizing)
10. [Ruang Lingkup Pekerjaan](#10-ruang-lingkup-pekerjaan)
11. [Timeline Implementasi](#11-timeline-implementasi)
12. [Bill of Material](#12-bill-of-material)
13. [Dokumentasi Deliverables](#13-dokumentasi-deliverables)
14. [Garansi & Support](#14-garansi--support)
15. [Penutup](#15-penutup)

---

## 1. KONTROL DOKUMEN

| Item | Detail |
|------|--------|
| **Nama Klien** | PT Asuransi Samsung Tugu |
| **Nama Dokumen** | Proposal Teknis Pengadaan Server Data Backup |
| **Versi** | 2.0 |
| **Tanggal** | Mei 2026 |
| **Disiapkan Oleh** | PT Dimensi Mandiri Teknologi |
| **Klasifikasi** | Rahasia / Confidential |

| Versi | Tanggal | Keterangan |
|-------|---------|------------|
| 1.0 | April 2026 | Draft awal proposal |
| 1.1 | April 2026 | Revisi spesifikasi & BoM |
| 2.0 | Mei 2026 | Revisi berdasarkan hasil meeting 08 Mei 2026 - Dokumen dipisah (Server & Software) |

---


## 2. RINGKASAN EKSEKUTIF

### Tantangan Bisnis

PT Asuransi Samsung Tugu saat ini mengoperasikan infrastruktur IT yang mendukung kegiatan bisnis asuransi dengan tingkat ketergantungan data yang sangat tinggi. Lingkungan existing terdiri dari:

- **±68 PC/Endpoint** yang digunakan oleh seluruh karyawan
- **Server IBM** sebagai infrastruktur utama (physical & virtual workload)
- **NAS 20 TB** untuk penyimpanan file dan data operasional
- **Tape Library LTO-9** dengan kapasitas 15 TB untuk backup archival
- **Koneksi SAS** antara server dan tape library untuk proses backup

Saat ini, proses backup dilakukan secara **manual** — khususnya backup endpoint ke NAS — yang menimbulkan beberapa risiko kritis:

| Risiko | Dampak Bisnis |
|--------|---------------|
| Human error pada proses backup manual | Data tidak ter-backup secara konsisten |
| Tidak ada reporting otomatis | Tidak dapat memverifikasi keberhasilan backup |
| Recovery time yang panjang | Downtime berkepanjangan saat terjadi insiden |
| Kapasitas storage yang terbatas | Tidak dapat mengakomodasi pertumbuhan data |
| Single point of failure pada tape | Risiko kehilangan data jika tape rusak |

### Solusi yang Diusulkan

Kami mengusulkan pengadaan **Server Data Backup xFusion FusionServer 2288H V7** sebagai fondasi hardware untuk sistem backup terpusat yang mampu:

- Menyediakan **kapasitas usable ±80 TB** untuk repository backup
- Mendukung **throughput tinggi** untuk backup concurrent dari seluruh workload
- Terintegrasi dengan **NAS existing, Tape Library LTO-9**, dan **NetApp Storage**
- Menjadi platform untuk **Veeam Backup & Replication** (dibahas dalam dokumen terpisah)
- Mendukung **pertumbuhan data 3-5 tahun** ke depan

### Nilai Investasi

Pengadaan server backup ini merupakan investasi strategis yang memberikan:

- **Eliminasi risiko** kehilangan data akibat proses manual
- **Pengurangan downtime** hingga 90% dengan recovery yang lebih cepat
- **Skalabilitas** untuk mengakomodasi pertumbuhan bisnis
- **Compliance** terhadap standar regulasi industri asuransi (OJK)

---

## 3. LATAR BELAKANG & ANALISIS KEBUTUHAN

### 3.1 Kondisi Existing

```
┌─────────────────────────────────────────────────────────────────┐
│                    EXISTING ENVIRONMENT                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  [68 Endpoint/PC] ──── Manual Copy ────► [NAS 20 TB]           │
│                                                                 │
│  [IBM Server] ──── SAS Cable (±3m) ────► [Tape LTO-9 15 TB]   │
│                                                                 │
│  [Virtual Machines] ──── No Automated Backup ────► ???          │
│                                                                 │
│  [NetApp Storage] ──── Snapshot Only ────► Local               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 3.2 Gap Analysis

| Aspek | Kondisi Saat Ini | Kebutuhan |
|-------|-----------------|-----------|
| **Metode Backup** | Manual copy ke NAS | Otomatis & terjadwal |
| **Kapasitas** | NAS 20 TB (hampir penuh) | ±80 TB untuk repository + retention |
| **Endpoint Protection** | Tidak ada | Backup otomatis 68 endpoint |
| **VM Backup** | Tidak ada dedicated backup | Backup VM ke repository |
| **Retention** | Tidak terdefinisi | Full + Incremental dengan retention policy |
| **Disaster Recovery** | Bergantung pada tape saja | Multi-tier: Disk → NAS → Tape |
| **Reporting** | Tidak ada | Dashboard & alert otomatis |
| **Konektivitas** | SAS only | 10GbE + SAS untuk throughput optimal |

### 3.3 Kebutuhan Kapasitas

Berdasarkan hasil analisis pada meeting 08 Mei 2026:

| Komponen | Estimasi Ukuran | Keterangan |
|----------|----------------|------------|
| VM Backup (Full + Incremental) | ±25 TB | Seluruh VM production |
| Physical Server Backup | ±15 TB | IBM Server existing |
| Endpoint/User Backup (68 PC) | ±20 TB | Data user & system image |
| NAS File Backup | ±15 TB | Existing NAS 20 TB (deduplicated) |
| Overhead & Growth Buffer | ±5 TB | Pertumbuhan 1 tahun |
| **Total Kebutuhan** | **±80 TB** | **Usable capacity** |

---

## 4. TUJUAN PENGADAAN

Pengadaan Server Data Backup ini bertujuan untuk:

1. **Menyediakan platform hardware** yang andal sebagai repository backup terpusat
2. **Memenuhi kapasitas ±80 TB usable** untuk seluruh workload backup
3. **Mendukung throughput tinggi** untuk proses backup concurrent (VM, physical, endpoint, NAS)
4. **Menjamin ketersediaan data** melalui konfigurasi RAID yang redundan
5. **Menyediakan konektivitas berkecepatan tinggi** (10GbE) untuk integrasi dengan seluruh infrastruktur
6. **Mengakomodasi pertumbuhan data** 3-5 tahun ke depan tanpa perlu penggantian hardware
7. **Mendukung integrasi** dengan Tape Library LTO-9, NAS, dan NetApp Storage

---


## 5. SOLUSI YANG DITAWARKAN

### xFusion FusionServer 2288H V7

#### Overview

xFusion FusionServer 2288H V7 adalah server rack 2U dual-socket yang dirancang untuk workload enterprise intensif. Server ini merupakan pilihan optimal untuk **dedicated backup server** karena:

| Keunggulan | Deskripsi |
|------------|-----------|
| **High Density Storage** | Mendukung hingga 12x 3.5" HDD bay dalam form factor 2U |
| **Enterprise Performance** | Dual Intel Xeon Scalable 4th Gen untuk processing backup concurrent |
| **Massive Memory** | Hingga 32 DIMM slot DDR5 untuk caching metadata backup |
| **Flexible I/O** | PCIe 5.0 + OCP 3.0 untuk konektivitas 10GbE/25GbE |
| **Enterprise Reliability** | Redundant PSU, advanced cooling, 99.999% uptime design |
| **Management** | iBMC untuk remote management & monitoring 24/7 |

#### Mengapa xFusion FusionServer 2288H V7?

Dibandingkan dengan mempertahankan server IBM existing untuk backup, xFusion 2288H V7 memberikan keunggulan:

| Aspek | IBM Existing | xFusion 2288H V7 |
|-------|-------------|-------------------|
| Kapasitas Disk | Terbatas | 12x 3.5" bay (expandable) |
| Konektivitas | SAS only | 10GbE + SAS + PCIe 5.0 |
| CPU Generation | Older Gen | Intel Xeon 4th Gen (Sapphire Rapids) |
| Memory Bandwidth | DDR4 | DDR5 6400 MHz |
| Power Efficiency | Higher TDP/Perf | Optimized 270W per socket |
| Garansi | Expired/Limited | 3 Tahun Co-Care Standard |

---

## 6. SPESIFIKASI TEKNIS SERVER

### 6.1 Konfigurasi Hardware

| Komponen | Spesifikasi | Qty | Justifikasi |
|----------|-------------|-----|-------------|
| **Chassis** | 2288H V7 (12x3.5" HDD EXP Chassis) | 1 | Form factor optimal untuk high-density storage |
| **Power Supply** | Platinum 1500W AC (Redundant) | 2 | Redundansi power, efisiensi >94% |
| **CPU** | Intel Xeon Gold 6430 (2.1GHz/32-core/60MB/270W) | 2 | 64 cores total untuk processing backup concurrent |
| **Memory** | DDR5 RDIMM 32GB 6400MHz ECC 2Rank | 4 | 128GB total untuk Veeam metadata caching |
| **HDD (Data)** | 20TB SATA 7.2K RPM 3.5" | 6 | Raw 120TB, RAID-6 usable ±80TB |
| **SSD (OS/Cache)** | 960GB SATA SSD 2.5" | 2 | RAID-1 untuk OS + Veeam catalog/cache |
| **RAID Controller** | XC470C-M-8i 4GB Cache + SuperCap | 1 | RAID 6 protection + battery-backed cache |
| **NIC (10GbE)** | OCP 3.0 Dual 10GE SFP+ (BCM57412) | 2 | 4x 10GbE ports untuk backup traffic |
| **NIC (1GbE)** | PCIe 4-Port 1Gb RJ45 (Intel I350) | 1 | Management + monitoring traffic |
| **Optical Module** | SFP+ 10Gb 850nm MM LC 0.3km | 4 | Koneksi ke switch 10GbE |

### 6.2 Storage Design

```
┌─────────────────────────────────────────────────────────┐
│              STORAGE CONFIGURATION                        │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  RAID-1 (OS & Cache):                                   │
│  ├── SSD 960GB #1 ─┐                                   │
│  └── SSD 960GB #2 ─┘── Usable: 960GB                   │
│      └── OS: Windows Server 2022                        │
│      └── Veeam Catalog & Fast Clone Cache               │
│                                                          │
│  RAID-6 (Backup Repository):                            │
│  ├── HDD 20TB #1 ─┐                                    │
│  ├── HDD 20TB #2  │                                    │
│  ├── HDD 20TB #3  │── Raw: 120TB                       │
│  ├── HDD 20TB #4  │── Usable: ±80TB (RAID-6)           │
│  ├── HDD 20TB #5  │── Dapat toleransi 2 disk failure   │
│  └── HDD 20TB #6 ─┘                                    │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 6.3 Network Design

```
┌─────────────────────────────────────────────────────────┐
│              NETWORK CONNECTIVITY                         │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  10GbE Port 1 ──── Backup LAN (VM & Server Backup)      │
│  10GbE Port 2 ──── NAS Integration (File Backup)        │
│  10GbE Port 3 ──── NetApp Integration (Snapshot)        │
│  10GbE Port 4 ──── Redundancy / Failover                │
│                                                          │
│  1GbE Port 1 ───── Management Network (iBMC)            │
│  1GbE Port 2 ───── Monitoring & Alerting                │
│  1GbE Port 3 ───── Backup Endpoint (User PC)            │
│  1GbE Port 4 ───── Spare / Future Use                   │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## 7. DESAIN ARSITEKTUR & TOPOLOGI

### 7.1 Arsitektur Backup Terintegrasi

```
┌──────────────────────────────────────────────────────────────────────────┐
│                    ARSITEKTUR BACKUP - PT SAMSUNG TUGU                     │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────────────────┐    │
│  │  68 Endpoint │     │  VM (ESXi/  │     │  Physical Server (IBM)  │    │
│  │  (PC/User)  │     │  Hyper-V)   │     │  + NetApp Storage       │    │
│  └──────┬──────┘     └──────┬──────┘     └────────────┬────────────┘    │
│         │ 1GbE              │ 10GbE                   │ 10GbE            │
│         │                   │                         │                  │
│  ═══════╪═══════════════════╪═════════════════════════╪══════════════    │
│         │           BACKUP NETWORK                    │                  │
│  ═══════╪═══════════════════╪═════════════════════════╪══════════════    │
│         │                   │                         │                  │
│         ▼                   ▼                         ▼                  │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │            xFUSION SERVER 2288H V7 (BACKUP SERVER)               │   │
│  │                                                                   │   │
│  │  ┌──────────┐  ┌───────────────┐  ┌─────────────────────────┐   │   │
│  │  │ Veeam B&R│  │ Backup Repo   │  │ Tape Gateway            │   │   │
│  │  │ Console  │  │ RAID-6 ~80TB  │  │ File-to-Tape Engine     │   │   │
│  │  └──────────┘  └───────────────┘  └────────────┬────────────┘   │   │
│  └─────────────────────────────────────────────────┼────────────────┘   │
│                                                     │ SAS                │
│                                                     ▼                    │
│                                          ┌──────────────────┐           │
│                                          │ Tape Library      │           │
│                                          │ LTO-9 (15 TB)    │           │
│                                          │ Archival Storage  │           │
│                                          └──────────────────┘           │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                     NAS EXISTING (20 TB)                         │    │
│  │              Intermediate Storage / File Repository              │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Data Flow

| Tier | Source | Destination | Metode | Koneksi |
|------|--------|-------------|--------|---------|
| **Tier 1** | VM & Physical Server | xFusion Backup Repo (80TB) | Automated via Veeam | 10GbE |
| **Tier 2** | Endpoint/User PC | NAS 20TB → xFusion Repo | Automated via Veeam Agent | 1GbE |
| **Tier 3** | xFusion Backup Repo | Tape Library LTO-9 | File-to-Tape (Archival) | SAS |
| **Snapshot** | NetApp Storage | xFusion (Snapshot Integration) | Storage Snapshot | 10GbE |

---


## 8. USE CASE & SKENARIO IMPLEMENTASI

### Use Case 1: Ransomware Attack Recovery

**Skenario:** Serangan ransomware mengenkripsi data di 15 endpoint dan 2 VM production pada jam kerja.

| Fase | Tanpa Solusi Ini | Dengan Solusi Ini |
|------|-----------------|-------------------|
| **Deteksi** | Baru diketahui saat user lapor | Alert otomatis dari Veeam monitoring |
| **Assessment** | 2-4 jam identifikasi scope | <30 menit via backup job report |
| **Recovery Endpoint** | Re-image manual (2-3 hari) | Restore dari backup (2-4 jam) |
| **Recovery VM** | Tidak ada backup, data hilang | Instant VM Recovery (<15 menit RTO) |
| **Data Loss** | Seluruh data sejak backup terakhir | Maksimal kehilangan data 1 hari (RPO 24 jam) |
| **Total Downtime** | 3-7 hari kerja | <1 hari kerja |
| **Estimasi Kerugian** | Rp 500 juta - 2 miliar | < Rp 50 juta |

### Use Case 2: Hardware Failure pada Server Production

**Skenario:** Hard disk pada server IBM production mengalami failure, menyebabkan corruption pada database aplikasi core insurance.

| Langkah | Proses Recovery |
|---------|----------------|
| 1 | Veeam mendeteksi last successful backup (point-in-time) |
| 2 | Administrator memilih restore point (granular recovery) |
| 3 | Data di-restore ke server pengganti atau VM temporary |
| 4 | Aplikasi kembali online dalam hitungan jam, bukan hari |
| 5 | Tape archive tetap tersedia sebagai secondary recovery point |

**Benefit:** RTO berkurang dari **48-72 jam** menjadi **2-4 jam**.

### Use Case 3: Compliance Audit & Data Retention (OJK)

**Skenario:** OJK melakukan audit dan meminta data transaksi 2 tahun ke belakang yang harus dipresentasikan dalam 24 jam.

| Tanpa Solusi | Dengan Solusi |
|-------------|---------------|
| Cari di tape manual (butuh hari) | Search via Veeam catalog (menit) |
| Tidak yakin data lengkap | Retention policy memastikan data tersedia |
| Tidak ada audit trail | Full reporting & compliance dashboard |
| Risiko sanksi regulasi | Compliance terjamin |

### Use Case 4: Endpoint Recovery untuk User Baru / Pergantian PC

**Skenario:** 5 karyawan baru bergabung, perlu setup PC dengan konfigurasi standard + data dari karyawan sebelumnya.

| Metode Lama | Metode Baru |
|------------|-------------|
| Install OS dari scratch | Restore image standard dari backup |
| Copy data manual via USB | Otomatis restore data dari Veeam repo |
| Setup aplikasi satu per satu | Image sudah include semua aplikasi |
| Waktu: 1-2 hari per PC | Waktu: 1-2 jam per PC |
| IT staff harus onsite | Dapat dilakukan remote |

### Use Case 5: Disaster Recovery Site Planning

**Skenario:** Kebakaran atau bencana alam merusak data center utama.

```
┌─────────────────────────────────────────────────────────┐
│              3-2-1 BACKUP RULE                            │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  3 Copies:                                              │
│  ├── Copy 1: Production Data (Server/NAS)               │
│  ├── Copy 2: Backup Repository (xFusion 80TB)           │
│  └── Copy 3: Tape Archive (LTO-9 Offsite)              │
│                                                          │
│  2 Different Media:                                     │
│  ├── Media 1: Hard Disk (xFusion RAID-6)               │
│  └── Media 2: Tape (LTO-9)                             │
│                                                          │
│  1 Offsite Copy:                                        │
│  └── Tape LTO-9 dapat disimpan offsite                  │
│      (brankas tahan api / vault)                        │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## 9. KAPASITAS & SIZING

### 9.1 Perhitungan Kapasitas Storage

| Workload | Data Size | Backup Method | Retention | Space Required |
|----------|-----------|---------------|-----------|----------------|
| VM Production (10 VM) | 5 TB | Full Weekly + Inc. Daily | 4 minggu | ±25 TB |
| Physical Server (IBM) | 8 TB | Full Weekly + Inc. Daily | 4 minggu | ±15 TB |
| Endpoint (68 PC x 300GB avg) | 20 TB | Full Monthly + Inc. Daily | 2 minggu | ±20 TB |
| NAS File Share | 15 TB | Full Weekly + Inc. Daily | 4 minggu | ±15 TB |
| Overhead (metadata, catalog) | - | - | - | ±5 TB |
| **TOTAL** | | | | **±80 TB** |

### 9.2 Efisiensi dengan Deduplication & Compression

| Fitur | Rasio Tipikal | Space Saving |
|-------|---------------|--------------|
| Inline Deduplication | 2:1 | 50% pengurangan |
| Compression (LZ4) | 1.5:1 | 33% pengurangan |
| **Combined** | **~2.5:1** | **Effective capacity ±200 TB** |

> **Catatan:** Dengan deduplication dan compression, kapasitas efektif 80 TB RAID-6 dapat menampung data setara ±200 TB, memberikan ruang pertumbuhan yang signifikan.

### 9.3 Performance Sizing

| Metrik | Target | Kapabilitas Server |
|--------|--------|-------------------|
| Backup Throughput | >500 MB/s sustained | 10GbE x4 = 5 GB/s max theoretical |
| Concurrent Backup Jobs | 10+ jobs simultaneous | 64 cores + 128GB RAM |
| Backup Window (Full) | <8 jam (overnight) | Achievable with 10GbE |
| Restore Speed (VM) | <15 menit untuk 500GB VM | Instant VM Recovery via SSD cache |

---

## 10. RUANG LINGKUP PEKERJAAN

### Fase 1: Planning & Design (Minggu 1-2)

| No | Aktivitas | Deliverable |
|----|-----------|-------------|
| 1 | Site Survey & Assessment | Site Survey Report |
| 2 | Topology Design | Logical & Physical Topology Document |
| 3 | Capacity Planning Validation | Sizing Confirmation Report |
| 4 | Network Requirement Analysis | Network Readiness Report |

### Fase 2: Procurement & Staging (Minggu 3-6)

| No | Aktivitas | Deliverable |
|----|-----------|-------------|
| 5 | Hardware Procurement (Indent) | Purchase Order & Delivery Schedule |
| 6 | Device Delivery & Inspection | Delivery Acceptance Report |
| 7 | Pre-staging & Burn-in Test | Hardware Health Report |

### Fase 3: Implementation (Minggu 7-10)

| No | Aktivitas | Deliverable |
|----|-----------|-------------|
| 8 | Rack Mounting & Cabling | Physical Installation Photo Report |
| 9 | OS Installation (Windows Server 2022) | OS Configuration Report |
| 10 | Storage Configuration (RAID-6 + RAID-1) | Storage Configuration Report |
| 11 | Network Configuration (10GbE + 1GbE) | Network Connectivity Test Report |
| 12 | Integration Test (NAS, Tape, NetApp) | Integration Test Report |

### Fase 4: Testing & Handover (Minggu 11-12)

| No | Aktivitas | Deliverable |
|----|-----------|-------------|
| 13 | Performance Testing | Performance Benchmark Report |
| 14 | UAT (User Acceptance Test) | UAT Sign-off Document |
| 15 | Documentation & Knowledge Transfer | Technical Documentation |
| 16 | BAST (Berita Acara Serah Terima) | BAST Document |

---

## 11. TIMELINE IMPLEMENTASI

```
Minggu:  1   2   3   4   5   6   7   8   9  10  11  12
         ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤
Phase 1  ████████
         Planning & Design
         
Phase 2          ████████████████
                 Procurement & Staging
                 
Phase 3                          ████████████████
                                 Implementation
                                 
Phase 4                                          ████████
                                                 Testing & Handover
```

| No | Aktivitas | Bulan 1 | Bulan 2 | Bulan 3 |
|----|-----------|---------|---------|---------|
| 1 | Topology Design | ██░░ | ░░░░ | ░░░░ |
| 2 | Indent Device | ░██░ | ░░░░ | ░░░░ |
| 3 | Device Delivery | ░░██ | ██░░ | ░░░░ |
| 4 | Staging & Burn-in | ░░░░ | ░██░ | ░░░░ |
| 5 | Mounting & Cabling | ░░░░ | ░░██ | ░░░░ |
| 6 | Installation & Config | ░░░░ | ░░░█ | ██░░ |
| 7 | Testing & Monitoring | ░░░░ | ░░░░ | ░██░ |
| 8 | Documentation | ░░░░ | ░░░░ | ░░██ |
| 9 | UAT & BAST | ░░░░ | ░░░░ | ░░░█ |
| 10 | Knowledge Sharing | ░░░░ | ░░░░ | ░░░█ |

---


## 12. BILL OF MATERIAL

### Server Hardware

| No | Komponen | Deskripsi | Qty |
|----|----------|-----------|-----|
| 1 | Base Chassis | 2288H V7 (12x3.5" HDD EXP Chassis) H22H-07 | 1 |
| 2 | Power Supply | Platinum 1500W AC PSU (Redundant) | 2 |
| 3 | CPU | Intel Xeon Gold 6430 (2.1GHz/32C/60MB/270W) Sapphire Rapids + 2U Heatsink | 2 |
| 4 | Memory | DDR5 RDIMM 32GB 6400MHz ECC 2Rank | 4 |
| 5 | HDD (Data) | 20TB SATA 6Gb/s 7.2K RPM 3.5" | 6 |
| 6 | SSD (OS/Cache) | 960GB SATA 6Gb/s SSD 2.5" (3.5" bay) | 2 |
| 7 | RAID Controller | XC470C-M-8i 4GB Cache (SAS3908) RAID 0/1/5/6/10/50/60 | 1 |
| 8 | RAID SuperCap | Battery Backup for RAID Cache | 1 |
| 9 | OCP NIC (10GbE) | XC333 OCP3.0 Dual 10GE SFP+ (BCM57412) | 2 |
| 10 | Riser Card | 1x16X PCIe 5.0 + 2x8X PCIe 4.0 IO Module | 1 |
| 11 | PCIe NIC (1GbE) | XP212 4-Port 1Gb RJ45 (Intel I350) PCIe 2.0 x4 | 1 |
| 12 | Cooling | Air Duct (2U) + 8038+ Fan Module x4 + Extended Radiator Bracket | 1 set |
| 13 | Internal Cable | BTB Connector UBC 8X 700mm | 1 |
| 14 | Optical Module | SFP+ 10Gb 850nm MM LC 0.3km | 4 |
| 15 | Panel | 2U Front Panel | 1 |
| 16 | Rail Kit | Ball Bearing Slide Rail | 1 |
| 17 | Power Cord (Wall) | Europe AC 250V 10A 3.0m C13 | 2 |
| 18 | Power Cord (PDU) | Europe AC 250V 10A 1.8m C14-C13 | 2 |
| 19 | Warranty | Co-Care Standard 36 Months | 1 |

---

## 13. DOKUMENTASI DELIVERABLES

Setelah implementasi selesai, kami akan menyerahkan dokumentasi berikut:

| No | Dokumen | Deskripsi |
|----|---------|-----------|
| 1 | **Site Survey Report** | Hasil survei lapangan dan pemetaan infrastruktur |
| 2 | **Logical & Physical Topology** | Diagram arsitektur lengkap |
| 3 | **System Configuration Report** | Detail konfigurasi hardware, OS, storage, network |
| 4 | **Performance Test Report** | Hasil benchmark throughput dan IOPS |
| 5 | **Integration Test Report** | Hasil pengujian integrasi dengan NAS, Tape, NetApp |
| 6 | **UAT Document** | Berita acara User Acceptance Test |
| 7 | **BAST** | Berita Acara Serah Terima Pekerjaan |
| 8 | **Operations Manual** | Panduan operasional harian untuk tim IT |
| 9 | **Troubleshooting Guide** | Panduan penanganan masalah umum |

---

## 14. GARANSI & SUPPORT

| Item | Detail |
|------|--------|
| **Garansi Hardware** | 3 Tahun Co-Care Standard (xFusion) |
| **Response Time** | Next Business Day (NBD) Onsite |
| **Spare Parts** | Termasuk dalam garansi |
| **Technical Support** | Email & Phone support dari DIMIGI |
| **Preventive Maintenance** | 2x per tahun (semester) |
| **Escalation Path** | DIMIGI → xFusion TAC → xFusion HQ |

---

## 15. PENUTUP

Demikian Proposal Teknis Pengadaan Server Data Backup ini kami sampaikan sebagai solusi komprehensif untuk mendukung modernisasi sistem proteksi data di PT Asuransi Samsung Tugu.

Server xFusion FusionServer 2288H V7 yang kami usulkan dirancang khusus sebagai **dedicated backup infrastructure** yang mampu:

- ✅ Menyediakan kapasitas **±80 TB usable** (efektif ±200 TB dengan deduplasi)
- ✅ Mendukung backup **concurrent** dari seluruh workload (VM, Physical, Endpoint, NAS)
- ✅ Terintegrasi dengan **infrastruktur existing** (NAS, Tape LTO-9, NetApp)
- ✅ Memberikan **performa tinggi** melalui konektivitas 10GbE
- ✅ Menjamin **ketersediaan data** dengan RAID-6 (toleransi 2 disk failure)
- ✅ Dilindungi **garansi 3 tahun** dengan preventive maintenance berkala

Kami yakin solusi ini merupakan investasi strategis yang akan melindungi aset data Samsung Tugu dan mendukung kelangsungan bisnis di era digital.

---

**PT Dimensi Mandiri Teknologi**

*"Your Trusted IT Solutions Partner"*

---

> **Catatan:** Dokumen ini merupakan bagian dari paket proposal yang terdiri dari:
> 1. **Proposal Teknis Server Data Backup** (dokumen ini)
> 2. **Proposal Teknis Veeam Backup & Replication Software** (dokumen terpisah)
