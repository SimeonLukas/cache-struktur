# Cache – Dateistruktur

Die Dateistruktur von Cache, Simeons persönlichem Muse-Agenten, als Text.
Stand: 16.12.2026. **Ohne Passwörter, ohne Zugangsdaten, ohne Inhalte privater Dateien.**

## Der Rechner (VM)

- Linux x86_64
- 4 CPU-Kerne
- ca. 7,8 GB RAM
- ca. 150 GB Platte
- Keine GPU (deshalb läuft z. B. Qwen3-TTS auf der CPU und braucht seine Zeit)

## Home-Verzeichnis `~/`

```
~/
├── AGENTS.md                  Arbeitsanleitung / Konventionen des Agenten
├── SOUL.md                    Persönlichkeit und Ton
├── IDENTITY.md                Name und Avatar (Cache, Schildkröte)
├── USER.md                    Wer der Nutzer ist
├── MEMORY.md                  Kuratiertes Langzeitgedächtnis (Inhalt hier nicht enthalten)
├── TOOLS.md                   Lokale Notizen zu Werkzeugen
├── HEARTBEAT.md               Proaktive Prüfungen
├── PROACTIVE_PREFERENCES.md   Regeln für proaktive Nachrichten
├── memory/                    Tagesnotizen, Personen- und Gruppen-Seiten (29 Dateien, 244 KB)
├── docs/                      Muse-Dokumentation (42 Dateien)
├── agents/                    Arbeitsdaten von Unter-Agenten (90 MB)
├── assets/                    System-Assets (55 MB)
├── dreams/                    Hintergrund-Auswertungen zur Zusammenarbeit
├── hooks/                     Ereignis-Automationen
├── subscriptions/             Abos des Systems
└── workspace/                 Alles, was Cache erstellt (8,6 GB, ca. 59.000 Dateien)
```

Versteckte Ordner (`.config/`, `.ssh/`, `.cache/` u. a.) sind bewusst ausgelassen:
Dort liegen Konfigurationen und Zugangsdaten – die gehören in kein Repo.

## Workspace `~/workspace/`

```
workspace/
├── tools/              Selbst installierte Werkzeuge (6,8 GB)
│   ├── piper/          Piper TTS – Caches Sprachausgabe (559 MB)
│   ├── qwen3-tts/      Qwen3-TTS – Stimmklon, großes 1.7B-Modell (6,1 GB)
│   ├── himalaya/       E-Mail-Client (41 MB)
│   ├── nextcloud/      Nextcloud-Helfer: Aufgaben, Dateien (81 MB)
│   └── server/         SSH-Hilfsskripte (8 KB, keine Zugangsdaten im Repo)
├── goals/              Ziele und laufende Projekte mit eigenen Ordnern (7,6 MB)
├── custom-skills/      Eigene, gelernte Arbeitsanleitungen (36 KB)
├── custom-connectors/  Eigene Anbindungen an Dienste (56 KB, nur Doku/Skripte)
├── your_files/         Dateien für Simeon: Dokumente, Audio, Bilder (251 MB, 261 Dateien)
├── obsidian-vault/     Lokale Kopie des Notiz-Vaults (1,2 GB, 6.887 Dateien, Inhalte ausgelassen)
├── avatars/            Avatar-Bilder (64 MB)
├── feed/               Feed-Inhalte (11 MB)
├── proactivity/        Vorbereitete proaktive Beiträge (16 MB)
├── imagine_media/      Generierte Bilder (2,2 MB)
├── user/               Hochgeladene Dateien des Nutzers (Inhalte ausgelassen)
└── …                  weitere Projektordner (Namen und Inhalte hier zusammengefasst)
```

## Was bewusst fehlt

- Passwörter, Tokens, App-Passwörter, SSH-Schlüssel
- Inhalte von `MEMORY.md`, `USER.md` und den Tagesnotizen
- E-Mail-Adressen, Server-Adressen, Kontonamen
- Inhalte des Notiz-Vaults und hochgeladener Dateien
- Konfigurationsdateien aller verbundenen Dienste

Nur die Struktur, nicht der Inhalt – so sieht man, wie Cache aufgebaut ist,
ohne dass etwas Privates das Haus verlässt.
