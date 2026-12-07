# SWU Card Manager

**Lokal gehostete Sammlungs-Verwaltung für Star Wars: Unlimited TCG-Karten (Deutsch + Englisch) mit kamerabasierter KI-Erkennung, Preisen, Ablageorten, Decks und PWA — im produktiven Betrieb (Go-Live v1.0.0).**

Alle Daten und Bilder bleiben auf dem eigenen Rechner; die Erkennung läuft komplett lokal auf der GPU. Keine Cloud, keine externen KI-Dienste.

---

## Features

### Scannen & Erkennung
- 📷 **Karten scannen** — iPhone-/Handy-Kamera über HTTPS (PWA), automatische Erkennung mit Bestätigungs-Popup (Ja / Nein / Abbrechen, Foil-Haken, Mengenauswahl +/−, Haptik/Vibration)
- 🧠 **CLIP Deep-Learning-Erkennung** — fine-getuntes CLIP ViT-B/32 + FAISS-Vektorindex über **9.381 Referenzkarten**, robust gegen Perspektive, Beleuchtung und Hintergrund (GPU, ~0,6–1 s pro Scan)
- 🔎 **Cascade-Scoring** — CLIP dominant, Re-Ranking über perceptual Hash (phash) + OCR-Fuzzy-Match bilingual; Auto-Accept ab Konfidenz 0,70, darunter Kandidatenliste zur manuellen Bestätigung
- 🇩🇪 **Zweisprachig** — deutsche + englische Kartennamen (OCR `deu+eng`, Matching gegen beide Sprachen); DE-Namen für **11.282 von 11.643** Karten hinterlegt
- 🎓 **Learning-from-Corrections** — falsche Erkennungen werden als Trainingsdaten nutzbar; bestätigte Fotos speichern sich unter `data/scans/` (und lassen sich im Training verwenden). Scan-Korrekturen verbessern das Modell über das Fine-Tuning
- ⚙️ **Scan-Einstellungen** — Auto-Accept-Schwelle, Kandidaten-Anzahl, Kamera (Rück/Front), Vibrationsmuster, Auflösung, JPEG-Qualität, Auto-Verteilung (optional)

### Sammlung & Organisation
- 🗂️ **Sammlung** — Cardmarket-artige Filterung (Name, Set, Seltenheit, Typ, Aspekt, Trait, Sprache, Foil, Sortierung); eine Kachel pro Karte (nicht pro Bestandszeile), mit ✦-Foil-Badge und Varianten-Tag
- 📊 **Dashboard** — Statistiken ausschließlich über die eigene Sammlung (Wert, Verteilungen, zuletzt hinzugefügt)
- 📍 **Ablageorte & Verteilungsregeln** — Ordner / Playsets / Bulk mit regelbasierter Auto-Verteilung: 1 Kopie → Ordner, 2–4 → Ordner + Playset, >4 → Ordner + Playset + Bulk (Bänder konfigurierbar, SWU-Playset = 3). **Sprachpriorität**: Deutsch füllt zuerst Ordner und Playsets, Englisch nur Restplätze; Umlagern/Aufteilen arbeiten auf ganzen Bestandsgruppen
- 🃏 **Decks** — Deck-Verwaltung mit Kartenliste und Preis-Kalkulation
- ⭐ **Merkliste (Wishlist)** — Wunschlisten mit Zielpreisen, Preis-Alerts (E-Mail optional), Restkategorien (Foil/Normal getrennt)
- 💰 **Preise** — TCGplayer-Marktpreise (automatischer täglicher Sync über `tcgplayerId`) plus optionaler Cardmarket-Preis-Import; jede Preis-Anzeige nennt Quelle und Währung (TCG = USD)

### Kommunikation & Mehrbenutzer
- 👥 **Multi-User mit Haushalten** — Registrierung mit Benutzername+Passwort (E-Mail optional), Haushalt-Sharing der Sammlung, rollenbasierte Rechte, Admin-Fläche (System-Seite)
- ✉️ **Postfach** — interne Nachrichten: 1:1-DMs + Admin-Broadcasts mit Empfangsbestätigung („Verstanden“), Filter (Alle/Ungelesen/Gelesen/Archiv), Swipe-Gesten (iOS-tauglich: links löschen, rechts archivieren). **Nachrichten-Inhalte liegen AES-256-GCM-verschlüsselt in der DB** (HKDF-Schlüssel aus dem App-Secret) — ein Datenbank-Dump zeigt niemals Klartext
- 📱 **PWA** — installierbar auf dem iPhone/Android-Heim-Bildschirm (manifest + Service Worker mit versioniertem Cache-Busting)

### Betrieb
- 💾 **Backups** — automatische tägliche VACUUM-INTO-Snapshots mit Integritätsprüfung (`quick_check` + Foreign-Key-Check), GFS-Rotation (7 täglich / 4 wöchentlich / 6 monatlich) und 3-2-1-Kopie auf ein zweites Laufwerk; Restore-Drill testweise jeden Sonntag
- 🩺 **Selbstdiagnose** — `python -m app doctor` (14 Checks: Pfade, DB, Modelle, Konfiguration)
- 🚀 **Release-Pipeline** — Deploy ausschließlich über Git-Tags mit Test-Gates, Pre-Deploy-Backup, Wartungsmodus und **Auto-Rollback** bei Health-Fail
- 📡 **Internet-Betrieb** — optional hinter Caddy (TLS 1.3, Let's Encrypt, HSTS + Security-Header) mit DuckDNS-Domain

---

## Architektur

### Drei Umgebungen (eine Codebasis, eine Maschine)

| Instanz | Env-Var | Bind | Zweck |
|---|---|---|---|
| **Main/Test** | `SWU_ENV=test` (Default) | `0.0.0.0:8765` | Alltags-App mit Sammlung + **GPU-Scanner**, iPhone-Zugang im Heimnetz (HTTPS, selbstsigniert) |
| **Prod** | `SWU_ENV=prod` | `127.0.0.1:8443` (hinter Caddy 80/443) | Öffentliche URL `https://swu-cardscanner.duckdns.org`; **kein Scanner** (bewusst, spart GPU/RAM), eigener Code-Stand über Git-Worktree auf Release-Tag gepinnt |
| **Dev** | `SWU_ENV=dev` | `127.0.0.1:8766` | Entwicklung mit separater Wegwerf-DB (`data_dev/`), kein Dienst |

Konfiguration pro Umgebung über Overlays (`config/test.yaml`, `config/production_env.yaml`, `config/development_env.yaml`); **vor jedem Config-Zugriff in Skripten: `SWU_ENV` setzen UND `AppConfig.reset()`** (Config ist prozessgecached).

### Infrastruktur (Windows)

- **NSSM-Windows-Dienste** (`SWU-App-Test`, `SWU-App-Prod`, `SWU-Caddy`) mit Auto-Restart und Log-Rotation — `tools/nssm.exe`
- **Supervisor** (`scripts/supervisor.py`) — fensterlos im Monitor-Modus: Health-Poll beider Instanzen, Alarme bei wiederholten Fehlern (stoppt nie etwas selbst; Lifecycle macht NSSM)
- **Geplante Tasks** — Backup (täglich 03:00/03:30), DuckDNS-IP-Update (alle 5 Min), TCG-Preis-Sync (täglich 04:30)
- **Caddy** — einziger Internet-Eingang: TLS 1.3, Let's Encrypt, gzip, Body-Limit 15 MB, Reverse-Proxy auf die Flask-App

### Code-Struktur

```
swu_card_manager/
├── app/
│   ├── core/            # Config, Logging, State/Checkpoint, Backup, Jobs, Doctor
│   ├── db/              # SQLite-Schema (WAL, Migrations), Repository-Layer
│   ├── providers/       # SWU-DB-API + offizielle FFG-API (bilingual), Update-Manager
│   ├── vision/          # Kartenerkennung/Preprocessing, phash, OCR (Tesseract deu+eng)
│   ├── recognition/     # CLIP-Engine (clip_engine.py) + klassische Cascade-Engine
│   ├── ml/              # CLIP-Fine-Tuning (GPU), Dataset-Verwaltung, phash-Backfill
│   ├── integrations/    # TCGplayer-CSV-Sync, Cardmarket-Struktur
│   ├── nachrichten.py   # Postfach (DMs + Broadcasts, AES-256-GCM at rest)
│   ├── verteilung.py    # Verteilungsregeln-Engine (Auto-Verteilung, Splits)
│   ├── storage.py       # Ablageorte
│   └── web/             # Flask-Backend (REST-API) + Templates/Static (PWA)
├── config/              # config.yaml + Umgebungs-Overlays + Caddyfile
├── data/                # SQLite-DB, Kartenbilder (51 Sets), Modelle (nicht im Repo)
├── docs/                # Konzepte & Betrieb (siehe unten)
├── installer/           # geführter Installer (setup.ps1)
├── scripts/             # Backup/Restore, Deploy, DuckDNS, Preis-Sync, Supervisor, UI-Selftest
├── tessdata/            # Tesseract-Sprachdaten (deu+eng)
├── tests/               # Unit-/API-Tests + E2E-Suite (Playwright)
└── tools/               # nssm.exe, caddy.exe
```

---

## Schnellstart

### Variante 1: Geführter Installer (empfohlen)

Doppelklick auf **`installer.bat`**:

- **[1] LOKAL** (~2 Min): App im Heimnetz, iPhone im WLAN. Kein Admin, keine Konten.
- **[2] INTERNET** (~30–45 Min): Erreichbar unter `https://swu-cardscanner.duckdns.org` — mit Gmail-Konto (E-Mail-Versand), DuckDNS-Domain, Router-Freigabe, Caddy mit Let's-Encrypt-Zertifikat.

Abbruch jederzeit möglich (STRG+C) — der Installer merkt sich den Fortschritt (`config/setup_state.json`) und macht beim nächsten Start weiter. Details: `docs/OPERATIONS.md`.

### Variante 2: Direktstart

```bat
:: Windows: Doppelklick auf start_web.bat, oder:
cd swu_card_manager
.venv\Scripts\activate
python -m app web --host 0.0.0.0 --port 8765
```

Dann im Browser öffnen:
- Am PC: `https://localhost:8765`
- Am Handy (gleiches WLAN): `https://<PC-IP>:8765` — **wichtig:** mit `https://` (die App spricht nur TLS), Zertifikats-Warnung einmalig bestätigen (iOS: „Details“ → „Diese Website besuchen“)

### Abhängigkeiten (Windows)

- Python **3.11** (CV/ML-Pakete haben hier die breiteste Wheel-Verfügbarkeit), venv unter `.venv/`
- **Tesseract OCR** (winget: `UB-Mannheim.TesseractOCR`), MSVC C++ Redistributable (für PyTorch-DLLs)
- NVIDIA-GPU + CUDA-fähiges PyTorch für Scan-Geschwindigkeit <1 s (CPU funktioniert, aber langsam)
- Alle Python-Pakete: `pip install -r requirements.txt`

**Betriebsmodi:** `config/production.yaml` → `server.deployment_mode` (`local` = Heimnetz, Standard | `internet` = nur localhost hinter Caddy). Umschalten ausschließlich über `python scripts/switch_mode.py internet|local` (prüft Voraussetzungen: DuckDNS-Token, SMTP, Caddy, DNS).

---

## Erkennungs-Pipeline

1. **Preprocessing** — Kartenerkennung, Normalisierung auf 750×1050 (Hochformat), Perspektivkorrektur
2. **CLIP-Embedding** des Kamerabilds (512-dim, L2-normalisiert, GPU via CUDA)
3. **FAISS-Cosine-Suche** über vorberechnete Referenz-Embeddings (**9.381 Karten**, Index-Rebuild ~7 Min auf RTX A2000)
4. **OCR** (Tesseract `deu+eng`) — Titel + Kartennummer als Zusatzsignal
5. **Re-Ranking** — perceptual Hash (dHash über alle Referenzkarten) + OCR-Fuzzy-Match bilingual
6. **Cascade-Scoring** — CLIP dominant, phash als Tiebreaker gegen ähnliche Varianten-Art; Auto-Accept ab 0,70
7. **Popup** — beste Karte + Kandidaten, Nutzer bestätigt (Ja / Nein / Abbrechen, Foil, Menge)

Nach jedem Set-Import gilt die Pflichtreihenfolge: **Bilder → phash-Backfill → FAISS-Rebuild (`force=True`) → App-Neustart** — erst danach sind neue Karten scanbar (der laufende Prozess hält den alten Index im Speicher).

## Set-Import (neue Sets)

Importiert sind aktuell **51 Sets / 11.643 Karten** (inkl. Bilder; zuletzt *Icons 2027*). Neue Sets laufen über die etablierte Pipeline:

`Backup → Meta-Sync → Import + EN-Bilder → DE-Backfill (Strapi-API, ≥99 % Abdeckung) → Nachbar-Abgleich → TCG-Preise (≥99 %) → phash-Backfill → FAISS-Rebuild → App-Restart → Live-Verifikation → Commit`

Manuell: `python -m app sync` (Set-Metadaten) bzw. `python -m app import-all` (alles). Details zur Update-Logik: `app/providers/update_manager.py`.

---

## Betrieb

### Backups & Restore

```bash
python scripts/backup_daily.py --env test --now    # Sofort-Backup (Gate: VACUUM-Snapshot OK + quick_check + fk ok)
python scripts/backup_daily.py --env prod          # geplanter Lauf inkl. Restore-Drill (sonntags)
python scripts/restore_backup.py --env prod --from "<zip>"   # Ernstfall (setzt Stop-Flag, prüft Manifest)
```

### Release / Deploy (Prod)

```powershell
git tag -a v1.2.0 -m "Kurzbeschreibung"
git push origin master --tags
powershell -File scripts\deploy_prod.ps1 -Tag v1.2.0 -DryRun   # erst trocken üben
powershell -File scripts\deploy_prod.ps1 -Tag v1.2.0           # Gates -> Backup -> Wartung -> Health-Gate -> Auto-Rollback bei Fail
```

Prod läuft aus einem eigenen Git-Worktree auf dem Release-Tag; der Haupt-Tree bleibt auf `master`. **DB-Notfall = Restore, niemals Git.**

### Befehle

```bash
python -m app web          # Web-UI starten (HTTPS)
python -m app doctor      # Systemdiagnose (14 Checks)
python -m app sync        # Set-Metadaten synchronisieren
python -m app import-all  # alle Sets importieren
python -m app backup      # Backup erstellen
python -m app scan        # Einzelscan über CLI (Test)
```

### Monitoring & Diagnose

- `scripts/supervisor.py` — Watchdog-Alerting (Monitor-Modus)
- `scripts/healthcheck.py` — Health-Poll für Deploy-Gates (PS 5.1-kompatibel)
- Health-Endpunkte: `/api/health` (Liveness) und `/api/health/ready` (Readiness, DB-Check)
- Störungs-Schnelldiagnose: Tabelle in `docs/OPERATIONS.md` §8

---

## Tests

```bash
.venv/Scripts/python.exe -m pytest tests/ --ignore=tests/test_recognition_accuracy.py -q   # Unit-/API-Suite (294 Tests)
.venv/Scripts/python.exe -m pytest tests/e2e -m e2e -q                                    # E2E-Suite (Playwright, 34 Tests, eigener Server auf 8790)
.venv/Scripts/python.exe -m pytest tests/test_recognition_accuracy.py                     # Top-1/Top-5-Accuracy (langsamer, GPU)
```

Vor jedem Commit müssen die ersten beiden Suiten vollständig grün sein. Die E2E-Suite fährt einen eigenen Server mit Wegwerf-DB — nie gegen die Live-DB laufen lassen.

---

## Tech Stack

| Bereich | Technologie |
|---|---|
| Backend | Python 3.11, Flask, flask-cors, pywsgi (HTTPS) |
| ML | PyTorch + CUDA (RTX A2000 8GB), open-clip-torch (ViT-B/32 fine-getuned), FAISS |
| CV | OpenCV, Tesseract OCR (`deu+eng`, lokale tessdata) |
| DB | SQLite im WAL-Modus (Schema v6, Migrationen in `app/db/`) |
| Frontend | Vanilla HTML/CSS/JS, mobile-first, dunkles Star-Wars-Theme, PWA (manifest + Service Worker) |
| E2E | Playwright (fixture-Server, iOS-Viewport-Tests) |
| Datenquellen | SWU-DB-API (`api.swu-db.com`, Katalog + EN-Bilder + TCGplayer-IDs), offizielle FFG-API (`admin.starwarsunlimited.com`, DE-Namen/-Bilder) |
| Infra | NSSM-Windows-Dienste, Caddy (TLS 1.3/LE), DuckDNS, geplante Windows-Tasks |

---

## Sicherheit & Datenschutz

- **Alle Bilder und Daten bleiben lokal.** Netzwerkzugriffe nur für Kartendaten-/Preis-Import von öffentlichen APIs. Keine Cloud, keine externen KI-Dienste bei der Erkennung.
- Nachrichten **AES-256-GCM-verschlüsselt at rest**; Session-Cookies signiert; Rate-Limiting (30 Scans/min) und Login-Versuch-Deckelung.
- Secret-Key, DuckDNS-Token, SSL-Schlüssel und SMTP-Passwörter sind **gitignored und landen niemals im Repo** (das Remote ist öffentlich). SMTP-Passwort nur als Env-Variable (`SWU_SMTP_PASSWORD`).
- Penetrationstest-Report: `docs/PENTEST_REPORT.md`
- Reverse-Proxy-Warnung: Der App-Port 8443 ist nur über Caddy erreichbar; 8765 ist bewusst nur fürs Heimnetz gedacht.

---

## Dokumentation

| Dokument | Inhalt |
|---|---|
| `docs/OPERATIONS.md` | Betriebshandbuch: Dienste, Deploy, Backups, Störungen |
| `docs/ABLAGEORTE_DECKS_KONZEPT.md` | Konzept Ablageorte/Decks/Verteilungsregeln |
| `docs/NACHRICHTEN_KONZEPT.md` | Postfach-Konzept (Broadcasts, Verschlüsselung) |
| `docs/WISHLIST_KONZEPT.md` | Merkliste-Konzept (Zielpreise, Alerts) |
| `docs/INFRASTRUKTUR_KONZEPT.md` | Zwei-Instanzen-Betrieb, Caddy, Go-Live |
| `docs/PENTEST_REPORT.md` | Pentest-Ergebnisse und Remediation |
| `docs/VERTEILUNGSREGELN_RECHERCHE.md` | Recherche-Grundlage der Verteilungslogik |
