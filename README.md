# Animarawr

Channel animasi **horor misteri** Indonesia — [@Animarawrr](https://www.youtube.com/@Animarawrr) di YouTube.

Animasi pendek vertikal (Shorts 9:16) tayang **3x sehari** (15.00 / 19.30 / 21.30 WIB), plus siaran langsung **Radio Horor** tiap malam **19.00–04.00 WIB**.

## Gaya visual (terkunci)

- Tokoh = bayangan **siluet polos** tanpa detail (tanpa wajah/fitur) — hidup lewat gerak tubuh
- Latar = **detail dan hidup**: bangunan berjendela berbingkai cahaya, atap genteng, pohon, awan, kabut, kunang-kunang — semua bergerak halus
- **Subtitle verbatim** mengikuti voice-over di semua video
- Watermark **logo bulat R2** (monogram A-lentera) di setiap video
- Caption konteks di adegan pembuka (tempat/tokoh kunci)

## Alat & teknologi

| Bagian | Yang dipakai |
|---|---|
| Visual | Canvas 2D prosedural di halaman HTML, dirender deterministik frame demi frame (Chromium headless) |
| Encode video | FFmpeg (libx264, preset veryfast, sub-chunk 240 frame) |
| Voice-over | Gemini TTS — model `gemini-3.8-flash-tts`, suara **Riko** |
| QC | ffprobe, blackdetect, freezedetect, silencedetect, cek volume & ekor audio |
| Upload & jadwal | YouTube Data API v3 — upload privat terjadwal via sistem antrean |
| Cerminan sosmed | Meta Graph API — Facebook (jadwal native) & Instagram Reels (host video Cloudflare Worker) |
| Livestream | Mesin Altare: engine + watchdog Python, FFmpeg RTMP; gudang Cloudflare Worker + KV; Cue sebagai dapur render kedua |
| Bot Telegram | Python (Bot API) — notifikasi project & bot kiriman cerita penonton |
| Bahasa/stack | Python, JavaScript (Canvas), Bash |

## Struktur repo

- `naskah/` — naskah episode
- `prompt/` — paket prompt produksi
- `scripts/` — script & pipeline produksi
- `docs/` — dokumentasi, setting produksi, catatan QC
- `livestream/` — konfigurasi & dokumentasi mesin live Radio Horor

## Catatan

File video (MP4) tidak disimpan di repo ini — ukurannya terlalu besar untuk GitHub. Repo ini khusus teks: naskah, prompt, kode, dan dokumentasi project.
