# Deploy & Manage Many Services on One VPS (Docker + Reverse Proxy)

## Prasyarat

- VPS dengan akses root / user yang memiliki sudo
- Domain (atau beberapa) yang bisa mengubah DNS A record
- Port 80 & 443 terbuka di firewall (HTTP/HTTPS)

## Langkah-Langkah Instalasi

### 1. Update Package VPS

Update package VPS ke versi terbaru.

### 2. Install Docker & Docker Compose (Plugin)

**Verifikasi instalasi:**

```bash
docker version
docker compose version
```

### 3. Buat Network Docker Global

Jalankan sekali untuk seluruh VPS:

```bash
docker network create flexeet-network
```

> **Catatan:** Gunakan nama lain jika mau, tapi konsisten di semua `docker-compose.yml`.

### 4. Deploy Reverse Proxy (Pertama Kali)

Buat folder `/home/ubuntu/services/reverse-proxy` dan file `docker-compose.yml`.

**Jalankan:**

```bash
cd /home/ubuntu/services/reverse-proxy
docker compose up -d
docker ps -a  # pastikan nginx-proxy dan acme-companion up
```

### 5. DNS: Siapkan Domain/Subdomain

Sebelum menambahkan service, siapkan DNS terlebih dahulu.

Untuk setiap subdomain yang ingin dipakai (mis. `pma.flexeet.com`, `8.flexeet.com`, `data.flexeet.com`):

1. Tambahkan A record yang mengarah ke IP VPS
2. Tunggu propagasi (umumnya cepat, cek dengan `dig` atau `nslookup`)

**Contoh verifikasi:**

```bash
dig +short pma.flexeet.com
```

### 6. Tambah Service: Pola Folder dan Docker-Compose

**Prinsip:** 1 folder = 1 service = 1 `docker-compose.yml`

**Contoh struktur:**

```
/home/ubuntu/services/
├── reverse-proxy/
├── mariadb/
├── pma/
├── n8n/
├── nocodb/
├── php-site/
├── html-site/
└── ...
```

**Jalankan per-service:**

```bash
cd /home/ubuntu/services/mariadb
docker compose up -d

cd /home/ubuntu/services/pma
docker compose up -d
```

### 7. Ketentuan VIRTUAL_HOST dan SSL Otomatis

Untuk membuat domain otomatis ter-route + mendapat SSL, tambahkan environment di service:

```yaml
environment:
  VIRTUAL_HOST: 8.flexeet.com # sesuaikan dengan service
  LETSENCRYPT_HOST: 8.flexeet.com
  LETSENCRYPT_EMAIL: flexeet@mangprangstore.com
```

**Alur otomatis:**

1. Pastikan DNS sudah mengarah
2. ACME-companion akan memproses challenge dan menyimpan cert ke volume `./certs`
3. Proxy reload otomatis setelah cert terpasang

### 8. Best Practice Jaringan & Port

**Port mapping:**

- Jangan pakai `ports: "host:container"` kecuali perlu akses langsung dari luar
- Bila tidak perlu akses publik, tulis `ports` hanya sebagai internal port (contoh `- "5678"` tanpa host) atau hapus sama sekali
- Proxy tidak memerlukan host port

**Semua container harus bergabung ke satu network:**

```yaml
networks:
  flexeet-network:
    external: true
```

### 9. Volume & Permission

**Storage data persistent:**

1. Simpan data di host (mis. `/home/ubuntu/services/mariadb/data/mariadb`)
2. Pastikan permission sesuai user di container

**Contoh set owner (jika container pakai UID 1000):**

```bash
sudo chown -R 1000:1000 /path/to/volume
```

### 10. Menambah Service Baru — Langkah Ringkas

1. Buat folder `/home/ubuntu/services/<service-name>`
2. Tambah `docker-compose.yml` dengan:
   - `networks: flexeet-network`
   - `VIRTUAL_HOST` + `LETSENCRYPT_HOST` (jika ingin publik)
3. Pastikan DNS subdomain sudah mengarah ke VPS
4. Deploy:
   ```bash
   cd /home/ubuntu/services/<service-name>
   docker compose up -d
   ```
5. Cek log jika ada error:
   ```bash
   docker logs <container>
   ```

## Operasional Sehari-hari

| Operasi                   | Command                                                      |
| ------------------------- | ------------------------------------------------------------ |
| **Start service**         | `cd /home/ubuntu/services/<service> && docker compose up -d` |
| **Stop service**          | `docker compose down`                                        |
| **Update image**          | `docker compose pull && docker compose up -d`                |
| **Lihat logs**            | `docker compose logs -f`                                     |
| **Lihat semua container** | `docker ps -a`                                               |
