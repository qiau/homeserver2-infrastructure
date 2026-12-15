<div align="center">

# 🏠 Homeserver Infrastructure

**Kumpulan stack Docker Compose untuk kebutuhan self-hosting harian — monitoring, akses aman, dan frontend alternatif.**

[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Docker Compose](https://img.shields.io/badge/Compose-v2-1D63ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Self-Hosted](https://img.shields.io/badge/Self--Hosted-Yes-2ea44f?style=for-the-badge&logo=homeassistant&logoColor=white)](https://github.com/topics/self-hosted)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20NAS-6e7681?style=for-the-badge&logo=linux&logoColor=white)](#)

</div>

---

> [!IMPORTANT]
> **Semua nilai sensitif di README ini sudah disamarkan.**
> Hostname internal, token, key, dan kredensial ditulis sebagai placeholder
> (`<HUB_HOST>`, `********`, `xxx`). Nilai asli **hanya** disimpan di file
> `.env` lokal yang tidak ikut ter-commit.

## 📑 Daftar Isi

- [Gambaran Umum](#-gambaran-umum)
- [Arsitektur](#-arsitektur)
- [Layanan](#-layanan)
- [Struktur Repo](#-struktur-repo)
- [Prasyarat](#-prasyarat)
- [Quick Start](#-quick-start)
- [Konfigurasi Environment](#-konfigurasi-environment)
- [Setup Nitter](#-setup-nitter)
- [Hardening & Keamanan](#-hardening--keamanan)
- [Operasional Harian](#-operasional-harian)
- [Troubleshooting](#-troubleshooting)

---

## 🎯 Gambaran Umum

Repo ini berisi definisi infrastruktur yang **deklaratif dan modular** — setiap
layanan berdiri sendiri dalam foldernya masing-masing, sehingga bisa di-`up`
atau di-`down` tanpa mengganggu stack lain.

Prinsip yang dipakai:

| Prinsip | Implementasi |
| :-- | :-- |
| **Modular** | Satu folder = satu stack Compose |
| **Aman by default** | Container `read_only`, `cap_drop: ALL`, `no-new-privileges` |
| **Tanpa eksposur langsung** | Akses publik lewat Cloudflare Tunnel, bukan port forwarding |
| **Observable** | Semua container memakai log rotation `20m × 5` |
| **Rahasia tidak di-commit** | Kredensial via `.env` + `.gitignore` |

---

## 🗺 Arsitektur

```mermaid
flowchart LR
    U([👤 Internet]) -->|HTTPS| CF["☁️ cloudflared<br/>tunnel: prod-multi"]

    subgraph HOST["🖥️ Homeserver"]
        direction TB
        CF --> NET{{"network: prod-multi"}}

        subgraph MON["📊 Monitoring"]
            AG["beszel-agent<br/>:45876"]
        end

        subgraph SOC["🐦 Nitter"]
            NIT["nitter<br/>:8080"]
            RED[("redis<br/>:6379")]
            NIT <--> RED
        end

        AG -->|heartbeat| HUB["beszel-hub<br/>&lt;HUB_HOST&gt;:8090"]
    end

    NET -.-> NIT
```

> Diagram bersifat konseptual. Nama network, host, dan port produksi sudah
> diganti placeholder.

---

## 📦 Layanan

| Stack | Service | Image | Port | Akses | Keterangan |
| :-- | :-- | :-- | :-- | :-- | :-- |
| [`beszel/`](./beszel) | `beszel-agent` | `henrygd/beszel-agent` | `45876` | internal | Agent monitoring resource & Docker |
| [`cloudflared/`](./cloudflared) | `cloudflared-multi` | `cloudflare/cloudflared` | — | outbound | Tunnel aman ke layanan internal |
| [`nitter/`](./nitter) | `nitter` | `zedeus/nitter` | `8080` → `8082` | Tailscale | Frontend alternatif + RSS |
| [`nitter/`](./nitter) | `nitter-redis` | `redis:6-alpine` | `6379` | internal | Cache sesi & timeline |

---

## 🗂 Struktur Repo

```text
homeserver-infrastructure/
├── beszel/
│   ├── .env.example          # template kredensial agent
│   └── compose.yaml          # agent monitoring (host network)
├── cloudflared/
│   ├── .env.example          # template tunnel token
│   └── compose.yaml          # cloudflare tunnel
├── nitter/
│   ├── compose.yaml          # nitter + redis (hardened)
│   ├── nitter.example.conf   # template konfigurasi nitter
│   └── README.md             # panduan self-host nitter
├── .gitignore                # mengecualikan .env & nitter.conf
└── README.md
```

---

## ✅ Prasyarat

- **Docker Engine** ≥ 24 dan **Docker Compose v2** (`docker compose`)
- Linux host / NAS (x86_64 atau ARM64)
- Akses ke network eksternal yang dipakai stack:
  - `prod-multi` (untuk cloudflared)
  - `backend` (untuk nitter)
- (Opsional) Cloudflare account + tunnel, dan Tailscale untuk akses privat

Buat network eksternal sekali saja:

```bash
docker network create prod-multi
docker network create backend
```

---

## 🚀 Quick Start

```bash
# 1. Clone repo
git clone <REPO_URL> homeserver-infrastructure
cd homeserver-infrastructure

# 2. Siapkan environment tiap stack
cp beszel/.env.example      beszel/.env
cp cloudflared/.env.example cloudflared/.env
# lalu isi nilai aslinya (jangan commit!)

# 3. Jalankan
docker compose -f beszel/compose.yaml      up -d
docker compose -f cloudflared/compose.yaml up -d

# 4. Cek status
docker compose -f beszel/compose.yaml ps
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

---

## 🔐 Konfigurasi Environment

### `beszel/.env`

| Variable | Wajib | Contoh (disamarkan) | Fungsi |
| :-- | :--: | :-- | :-- |
| `BESZEL_KEY` | ✅ | `ssh-ed25519 AAAA...<REDACTED>` | Public key agent, dibuat dari dashboard Hub |
| `BESZEL_TOKEN` | ✅ | `********` | Token registrasi agent |
| `HUB_URL` *(di compose)* | ✅ | `http://<HUB_HOST>:8090` | Alamat Beszel Hub internal |

### `cloudflared/.env`

| Variable | Wajib | Contoh (disamarkan) | Fungsi |
| :-- | :--: | :-- | :-- |
| `TUNNEL_TOKEN_MULTI` | ✅ | `eyJhIjoi...<REDACTED>` | Token tunnel dari Cloudflare Zero Trust |

> [!WARNING]
> File `.env` dan `nitter.conf` sudah masuk `.gitignore`. Jangan pernah
> hardcode token ke `compose.yaml` atau men-commit hasil copy-nya.

---

## 🐦 Setup Nitter

Ringkasan langkah (detail lengkap ada di [`nitter/README.md`](./nitter/README.md)):

1. **Salin konfigurasi**
   ```bash
   cp nitter/nitter.example.conf nitter/nitter.conf
   ```
2. **Sesuaikan `nitter.conf`**
   - `redisHost = "nitter-redis"`
   - `hmacKey` → generate acak: `openssl rand -hex 32`
   - `hostname` → domain/IP instance kamu
3. **Buat sesi Twitter** (akun burner, tanpa 2FA) mengikuti
   [panduan resmi](https://github.com/zedeus/nitter/wiki/Creating-session-tokens),
   lalu simpan sebagai `nitter/sessions.jsonl`.
4. **Jalankan**
   ```bash
   docker compose -f nitter/compose.yaml up -d
   ```
5. **Verifikasi**
   - Web: `http://<HOST>:8082`
   - RSS: `http://<HOST>:8082/<username>/rss`

---

## 🛡 Hardening & Keamanan

Stack **nitter** sudah dikonfigurasi cukup ketat:

```yaml
read_only: true              # root filesystem tidak bisa ditulis
security_opt:
  - no-new-privileges:true   # cegah eskalasi privilege
cap_drop:
  - ALL                      # buang semua Linux capabilities
user: "998:998"              # non-root
```

Checklist tambahan:

- [x] `beszel-agent` mount `docker.sock` sebagai **read-only**
- [x] Nitter diakses via Tailscale (host port `8082`), bukan reverse proxy publik
- [x] Akses publik melalui Cloudflare Tunnel (tanpa inbound port)
- [x] Log rotation untuk semua container (`20m`, `5` file)
- [ ] Ganti semua nilai placeholder sebelum deploy
- [ ] Pindahkan `HUB_URL` yang masih hardcoded di `beszel/compose.yaml` ke `.env`
- [ ] Rotasi token/tunnel secara berkala
- [ ] Batasi akses dashboard Hub dengan auth + jaringan privat

---

## 🔧 Operasional Harian

```bash
# Lihat log realtime
docker compose -f nitter/compose.yaml logs -f

# Restart satu stack
docker compose -f cloudflared/compose.yaml restart

# Update image & recreate
docker compose -f beszel/compose.yaml pull
docker compose -f beszel/compose.yaml up -d

# Hentikan stack
docker compose -f nitter/compose.yaml down

# Bersihkan resource tak terpakai
docker system prune -af --volumes
```

---

## 🩺 Troubleshooting

| Gejala | Kemungkinan Penyebab | Solusi |
| :-- | :-- | :-- |
| `network prod-multi not found` | Network eksternal belum dibuat | `docker network create prod-multi` |
| Agent Beszel `offline` | `HUB_URL` / key salah | Cek `.env` dan reachability ke `<HUB_HOST>:8090` |
| Nitter `429 Too Many Requests` | Rate limit Twitter | Kurangi `maxConcurrentReqs`, tambah sesi |
| RSS kosong | `enableRSS` mati / sesi invalid | Cek `nitter.conf`, regenerasi `sessions.jsonl` |
| Tunnel tidak connect | Token kedaluwarsa | Buat ulang token di Cloudflare Zero Trust |
| Permission denied di volume | UID/GID tidak cocok | Sesuaikan `user:` dengan `id -u` / `id -g` |

---

<div align="center">

**Dibuat untuk kebutuhan pribadi · Gunakan dengan bijak · Jangan commit rahasia 🔒**

</div>
