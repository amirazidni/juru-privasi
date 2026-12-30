# Jupri (Juru Privasi)

**Bahasa Indonesia** | [English](#english)

Jupri ada untuk bantu developer mengikuti aturan perlindungan data pribadi di Indonesia.

> **Disclaimer:** `jupri` bukan nasihat hukum (not a legal advice), tetapi hanya alat untuk bantu pengembangan workflow dan compliance-as-code tool.

## Fitur

- [x] Basis data regulasi (`sources/parsed/`) dan ekstrasi informasi legal untuk developer (`docs/legal-to-engineering-rules.md`).
- [ ] **CLI single-binary** — tanpa dependensi runtime, mudah dijalankan secara lokal maupun di CI/CD.
- [ ] **Manifestasi `pdp.yaml`** — deklarasi berbasis *version control* untuk aset data (`general` vs `specific`), aktivitas pemrosesan (RoPA), dukungan DSR, DPIA, pihak ketiga, dan transfer lintas negara.
- [ ] **Aturan validasi deterministik** — memeriksa metadata wajib, enkripsi/masking untuk data spesifik, dasar hukum, masa retensi, kewajiban DPIA (AI/ML, IoT, keputusan otomatis, skala besar, atau data spesifik), perlindungan transfer lintas negara, penunjukan DPO/PPDP, serta SLA notifikasi kebocoran data 3×24 jam.
- [ ] **Laporan siap audit** — menghasilkan laporan RoPA & DPIA dalam format Markdown atau JSON.
- [ ] **Skill Agen AI** — membantu agen *coding* memindai repositori, menyusun draf `pdp.yaml`, menjalankan `jupri validate`, dan menyoroti celah kepatuhan.


## English

### Features (MVP)

- [x] Regulatory database (`sources/parsed/`) and extraction of legal information for developers (`docs/legal-to-engineering-rules.md`).
- [ ] **Single-binary CLI** — zero runtime dependencies, easy to run locally and in CI/CD.
- [ ] **`pdp.yaml` manifest** — version-controlled declaration of data assets (`general` vs `specific`), processing activities (RoPA), DSR support, DPIAs, third-party processors, and cross-border transfers.
- [ ] **Deterministic validation rules** — checks required metadata, encryption/masking for specific data, lawful basis, retention periods, mandatory DPIAs (AI/ML, IoT, automated decisions, large-scale, or specific data), cross-border safeguards, DPO appointment, and 3×24h breach notification SLA.
- [ ] **Audit-ready reporting** — generates Markdown or JSON RoPA & DPIA reports.
- [ ] **AI Agent Skill** — teaches coding agents how to scan a repo, draft `pdp.yaml`, run `jupri validate`, and surface gaps.
