<div align="center">

<img src="./assets/banner.svg" alt="PR.SOCIAL v3.5 — XyraaCode Cyber Anime" width="100%"/>

<br/>

# PR.SOCIAL CLI

**Multi-platform command toolkit built with Python.**

<img alt="Version 3.5" src="https://img.shields.io/badge/version-3.5-A78BFA?style=flat-square"/>
<img alt="Python" src="https://img.shields.io/badge/Python-3-8BE9FD?style=flat-square&logo=python&logoColor=white"/>
<img alt="Termux" src="https://img.shields.io/badge/Environment-Termux-161526?style=flat-square&logo=android&logoColor=white"/>
<img alt="License activation" src="https://img.shields.io/badge/Access-License%20Required-B39AFF?style=flat-square"/>

[Overview](#overview) · [Features](#features) · [Architecture](#architecture) · [Security](#security) · [Developer](#developer)

</div>

<img src="./assets/signal.svg" alt="" width="100%"/>

## Overview

**PR.SOCIAL CLI** adalah project berbasis Python dari **XyraaCode Collaboration** untuk pengelolaan akun, pemantauan tugas, dan informasi wallet melalui antarmuka terminal interaktif.

Project ini menggunakan Rich untuk dashboard terminal, Prompt Toolkit untuk navigasi perintah, serta modul terpisah secara logis untuk integrasi Instagram, TikTok, GitHub, dan X.

> Project independen. Tidak berafiliasi dengan PR.SOCIAL maupun platform sosial yang didukung.

## Features

| Modul | Deskripsi |
| :--- | :--- |
| **Interactive CLI** | Dashboard terminal, command completion, progress indicator, dan status aktivitas. |
| **Account Manager** | Pengelolaan profil dan konfigurasi beberapa akun. |
| **Multi-platform integration** | Modul koneksi untuk Instagram, TikTok, GitHub, dan X. |
| **Task Overview** | Ringkasan tugas, status pengerjaan, dan riwayat lokal. |
| **Wallet Overview** | Informasi saldo, riwayat pencairan, dan konfigurasi wallet. |
| **License System** | Pemeriksaan aktivasi berbasis perangkat dan masa berlaku lisensi. |
| **Termux Support** | Dirancang untuk lingkungan terminal Android; tersedia pengelolaan wake lock. |

## Architecture

```text
                     PR.SOCIAL CLI
                           │
            ┌──────────────┴──────────────┐
            │                             │
      Terminal interface           License validation
            │
      Account & settings
            │
     ┌──────┴──────┐
     │             │
 Task overview   Wallet overview
     │             │
     └──────┬──────┘
            │
      Local data & logs
```

<div align="center">

<img alt="Instagram" src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white"/>
<img alt="TikTok" src="https://img.shields.io/badge/TikTok-211B32?style=for-the-badge&logo=tiktok&logoColor=white"/>
<img alt="GitHub" src="https://img.shields.io/badge/GitHub-24292F?style=for-the-badge&logo=github&logoColor=white"/>
<img alt="X" src="https://img.shields.io/badge/X-161526?style=for-the-badge&logo=x&logoColor=white"/>

</div>

## Tech stack

| Teknologi | Peran |
| :--- | :--- |
| Python 3 | Core runtime |
| Requests | HTTP client |
| Rich | Terminal rendering |
| Prompt Toolkit | Interactive prompt |
| J4useragent | User-agent utility |
| JSON | Penyimpanan konfigurasi lokal |

## Interface

| Command | Fungsi |
| :--- | :--- |
| `help` | Menampilkan daftar perintah yang tersedia. |
| `info` | Menampilkan informasi akun. |
| `tugas` | Membuka ringkasan tugas. |
| `wallet` | Menampilkan saldo dan riwayat pencairan. |
| `license` | Melihat status aktivasi dan masa berlaku. |
| `exit` | Keluar dari aplikasi. |

Perintah dan tampilan dapat berubah pada versi berikutnya.

<img src="./assets/signal.svg" alt="" width="100%"/>

## Security

- Gunakan hanya akun milik sendiri dengan izin yang sesuai dan patuhi ketentuan setiap layanan.
- Jangan gunakan modul otomatisasi untuk spam, engagement palsu, manipulasi reward, atau pelanggaran batas penggunaan platform.
- Jangan commit cookie, token sesi, kunci lisensi, alamat wallet pribadi, maupun log yang berisi informasi sensitif.
- File seperti `config.json`, `accounts.json`, `license.key`, dan log lokal harus tetap privat.
- Audit source dan endpoint lisensi sebelum menjadikan repository publik. Jangan mengekspos daftar lisensi atau identitas perangkat pelanggan.
- Integrasi layanan pihak ketiga dapat berubah sewaktu-waktu. Tidak ada jaminan kompatibilitas, keamanan sesi, reward, atau pencairan.

## Developer

<div align="center">

**XyraaCode Collaboration**

[![GitHub](https://img.shields.io/badge/GitHub-nexacodeid-111827?style=for-the-badge&logo=github&logoColor=white)](https://github.com/nexacodeid)

*Created with logic. Refined by code.*

<img src="./assets/signal.svg" alt="" width="100%"/>

<sub>Copyright © 2026 XyraaCode.</sub>

</div>
