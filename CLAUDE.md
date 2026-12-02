# gemasSTUDIO — instruksi proyek untuk Claude Code

Proyek ini membangun **gemasSTUDIO**: kalkulator dimensi & simulator ruang inventory (gudang + container) untuk komoditas kelapa, plus **R&D Lab** untuk pencatatan batch produk turunan kelapa.

Semua riset, data, desain, skema database, dan kontrak uji **sudah selesai dan tervalidasi** di folder `architecture/`. Jangan riset ulang dan jangan mengarang angka.

## Wajib dibaca sebelum menulis kode
1. `architecture/HANDOFF.md` — status, batasan data, keputusan terbuka
2. `architecture/CLAUDE.md` — aturan kerja lengkap (ikuti selama proyek)
3. Dokumen lain sesuai urutan di `architecture/CLAUDE.md`

## Aturan singkat
- Sumber angka satu-satunya: `architecture/00-research/data/coconut_inventory_dataset.json`.
- `architecture/tests/fixtures/golden_cases.json` adalah kontrak: 17/17 harus lulus. Jangan diedit manual.
- Gaya visual wajib dari `architecture/06-design/` (**Lab Futuristik**, ADR-011). Punk Skate Lab sudah tidak dipakai.
- Parameter R&D adalah DATA di `rnd_param_def`, jangan pernah di-hardcode.
- Kerjakan per fase M1 → M5. Selesai tiap fase: perbarui `architecture/logs/`, jalankan `bash architecture/scripts/run_all_checks.sh`, lalu berhenti dan laporkan.

## Memori bersama (otak kedua)
- `brain/` adalah memori lintas agent: baca `brain/plan.md` + entri terakhir `brain/sessions.md` di awal sesi, catat temuan di `brain/findings.md`, tutup sesi dengan entri di `brain/sessions.md`. Protokol: `brain/README.md`.

## Perintah validasi
```bash
pnpm test        # golden 17/17 + unit test engine & dataset
pnpm typecheck
```

```bash
bash architecture/scripts/run_all_checks.sh
PGURL=postgresql://postgres@localhost:5432/postgres bash architecture/scripts/run_all_checks.sh   # + uji database
```
Di Windows jalankan lewat Git Bash atau WSL (butuh Python 3; uji database butuh PostgreSQL 16 + psql).

## Second brain owner: MADYS (permintaan owner 2026-12-02)
- `D:/MADYS` adalah second brain lintas proyek (aturan di `~/.claude/CLAUDE.md`, skill global `madys`). Ia mengindeks `brain/`, `architecture/logs/`, riset, dan skill repo ini langsung.
- Tetap tulis FND/DEC di repo ini; temuan/riset/skill yang berguna lintas proyek → juga `python D:/MADYS/06-rag/madys.py add …`. Cari dulu dengan `madys.py search` sebelum riset.

## Checkpoint & skill (permintaan owner 2026-10-21)
- **Setiap tugas selesai → jalankan skill `gnd-checkpoint`** (`.claude/skills/gnd-checkpoint/SKILL.md`): log DEC, temuan FND di `brain/findings.md`, entri `brain/sessions.md`, perbarui/buat skill bila ada prosedur yang bisa diulang, `run_all_checks`, lalu commit sebagai checkpoint.
- Skill proyek lain: `gnd-pptx-design` (laporan PPTX/DOCX), `gnd-e2e-verify` (Playwright port 3210), `gnd-voice-ai` (suara & Lab AI).
