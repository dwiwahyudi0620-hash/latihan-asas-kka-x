# Latihan ASAS — Koding dan Kecerdasan Artifisial (KKA) Kelas X

Latihan soal paralel ASAS KKA Kelas X: 118 soal, materi ringkas, simulasi 40 soal/90 menit. Soal mirip kisi-kisi, bukan soal ujian.

## Menjalankan lokal

```bash
python3 -m http.server 8824
# buka http://localhost:8824/
```

## Deploy ke GitHub Pages

1. Buat repo publik **kosong** bernama `latihan-asas-kka-x` di GitHub.
2. Push seluruh isi folder ini ke branch `main`.
3. Aktifkan Pages: Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`.
4. Akses di `https://<username>.github.io/latihan-asas-kka-x/`.

**Penting — ikon PNG:** push lewat konektor hanya menerima file teks, jadi
`icon-192.png` dan `icon-512.png` TIDAK ikut ter-push. Unggah kedua PNG itu
manual lewat web GitHub (Add file → Upload files) ke root repo. Manifest juga
mencantumkan `icon.svg` (sizes "any") sehingga PWA tetap bisa diinstal di
GitHub Pages sebelum PNG diunggah.

## Deploy ke server t310

```bash
# dari VM Muse (lihat ~/TOOLS.md untuk resep SSH)
tar czf - -C . . | ssh -i /home/hatch/.ssh/id_ed25519 \
  -o UserKnownHostsFile=/home/hatch/.ssh/known_hosts \
  -o ProxyCommand="python3 ~/workspace/tools/tailscale-ssh-proxy.py %h %p" \
  asistenmuse@100.104.134.77 "mkdir -p /home/asistenmuse/latihan-asas-kka-x && tar xzf - -C /home/asistenmuse/latihan-asas-kka-x"
setsid nohup python3 -m http.server 8824 --directory /home/asistenmuse/latihan-asas-kka-x > /home/asistenmuse/latihan-asas-kka-x.log 2>&1 < /dev/null &
```

## Catatan PWA

Service worker hanya terdaftar di HTTPS (atau localhost). Di t310 via HTTP
(Tailscale/LAN) aplikasi tetap jalan normal sebagai web app, tetapi browser
tidak mendaftarkan service worker dan tidak menampilkan prompt instal.
PWA penuh (instal + offline) aktif di GitHub Pages (HTTPS).
