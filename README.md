# Adversaria — release channel

Public auto-update channel for **Adversaria** (privacy-first meeting notetaker). The application source is in a private repository; this repo only hosts release artifacts.

Each release contains:
- `latest.json` — the Tauri updater manifest (consumed at `/releases/latest/download/latest.json`)
- `Adversaria.app.tar.gz` — the signed macOS app bundle (verified via minisign)