# Deploy Excalidraw — repo config-only, build di GitHub Actions

Repo ini **tidak menyimpan source Excalidraw**. Isinya hanya:

```
.github/workflows/build-excalidraw.yml   # clone upstream + build + push GHCR
docker-compose.yml                       # menjalankan image
nginx.conf                               # dipasang ke image: /files/ dan /d/<path>
DEPLOYMENT.md                            # dokumen ini
```

Saat workflow berjalan, runner GitHub:

1. checkout repo config ini,
2. `git clone` upstream `excalidraw/excalidraw` **di dalam runner**,
3. build `Dockerfile` upstream,
4. push ke `ghcr.io/ilhamsj/excalidraw:latest` + `sha-<upstream>`.

Tidak perlu `GH_PAT`, tidak perlu sync branch, dan tidak perlu build di lokal.

---

## 1. Build pertama

Workflow jalan otomatis saat push ke `master`, atau manual:

```bash
gh workflow run build-excalidraw.yml --repo ilhamsj/excalidraw
```

Pantau:

```bash
gh run list --repo ilhamsj/excalidraw --limit 5
gh run watch <RUN_ID> --repo ilhamsj/excalidraw --exit-status
```

Build pertama lama (±5–15 menit) karena `pnpm install` + build frontend.
Build berikutnya lebih cepat berkat cache `type=gha`.

## 2. Verifikasi image di GHCR

```bash
docker pull ghcr.io/ilhamsj/excalidraw:latest
docker image inspect ghcr.io/ilhamsj/excalidraw:latest --format '{{.Id}}'
```

Cek di GitHub: **Packages** → `excalidraw` → tag `latest` dan `sha-xxxxxxx`.
Jika repo/package publik dan ingin pull tanpa login:
**Package settings → Change visibility → Public**.

## 3. Jalankan lokal

```bash
mkdir -p /opt/excalidraw
cd /opt/excalidraw
# salin docker-compose.yml ke sini
docker compose pull
docker compose up -d
```

`docker-compose.yml`:

```yaml
services:
  excalidraw:
    image: ghcr.io/ilhamsj/excalidraw:latest
    container_name: excalidraw
    ports:
      - "8080:80"
    restart: unless-stopped
    volumes:
      - ./files:/usr/share/nginx/html/files:ro
```

Buka <http://localhost:8080>.

## 3a. Auto-load file `.excalidraw` lokal

Letakkan file scene di folder `./files`, lalu buka URL dengan hash `#url=`:
Image memakai `nginx.conf` dari repo ini (dipasang saat build). Mount folder berisi file
`.excalidraw` ke `/usr/share/nginx/html/files` (read-only), lalu buka:

- `http://localhost:8080/d/<path>`: langsung membuka `files/<path>.excalidraw`
  (redirect ke `/#url=/files/<path>.excalidraw`), mis. `/d/gambar` atau `/d/rt/menu-admin`.
- `http://localhost:8080/files/`: daftar file.

```bash
mkdir -p files
cp ~/Downloads/gambar.excalidraw files/
xdg-open 'http://localhost:8080/#url=%2Ffiles%2Fgambar.excalidraw'
xdg-open http://localhost:8080/d/gambar
```

- Kunjungan pertama pada browser yang masih kosong akan langsung memuat scene.
- Jika sudah ada scene lain, muncul konfirmasi untuk mengganti.
- Setelah dimuat, scene tersimpan di browser (local-first); edit di browser
  **tidak** menulis balik ke file di `./files` — simpan via **Export**.
- Compose tidak bisa membuka browser otomatis. Untuk kiosk:
  `chromium --kiosk 'http://localhost:8080/#url=%2Ffiles%2Fgambar.excalidraw'`.
  **tidak** menulis balik ke file di `./files`, simpan via **Export**.
- Compose tidak bisa membuka browser otomatis; pakai `xdg-open` atau
  `chromium --kiosk http://localhost:8080/d/gambar`.

## 4. Auto-update

Upstream dicek **seminggu sekali** oleh cron workflow (setiap Senin 02:00 UTC).
Di mesin lokal, tarik image baru secara berkala:

```cron
*/15 * * * * cd /opt/excalidraw && docker compose pull -q && docker compose up -d --force-recreate >> /var/log/excalidraw-update.log 2>&1
```

Atau hanya recreate jika image berubah:

```cron
*/15 * * * * cd /opt/excalidraw && old=$(docker inspect -f '{{.Image}}' excalidraw 2>/dev/null); docker pull -q ghcr.io/ilhamsj/excalidraw:latest >/dev/null 2>&1; new=$(docker image inspect -f '{{.Id}}' ghcr.io/ilhamsj/excalidraw:latest); [ "$old" != "$new" ] && docker compose up -d --force-recreate >> /var/log/excalidraw-update.log 2>&1
```

## 5. Catatan

- Image adalah **frontend statis** Excalidraw (nginx). Data gambar tersimpan di
  browser (local-first), bukan di container.
- Ini **bukan** server kolaborasi real-time. Live collaboration / share link
  membutuhkan backend terpisah (`excalidraw-room`) dan build dengan
  `VITE_APP_WS_SERVER_URL`.
- Workflow upstream lain (Tests, Lint, dll.) tidak ikut jalan karena source-nya
  tidak ada di repo ini.
- Untuk build versi tertentu secara manual:
  ```bash
  gh workflow run build-excalidraw.yml --repo ilhamsj/excalidraw -f ref=v0.18.0
  ```
