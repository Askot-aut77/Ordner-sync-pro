# Ordner sync pro

Kompaktes Windows-Desktop-Tool in Python (`tkinter`) zum Synchronisieren von zwei Ordnern mit dunkler Benutzeroberfläche, Dateivorschau, Zeitplan, Auto-Shutdown, CSV-Export und Desktop-Schnellstart.

## Funktionen

* **Ordnerauswahl über Dialog:** Quell- und Zielordner bequem über den Windows-Ordnerdialog wählen.
* **Sync-Modi (inkl. Info per Mouseover):**
  * **Standard (voreingestellt):** Kopiert neue und geänderte Dateien von *Quelle → Ziel*, kopiert *neue* Dateien aus dem *Ziel → Quelle* und **löscht nirgendwo Dateien**.
  * **Einweg:** Kopiert nur neue/geänderte Dateien von *Quelle → Ziel*, ohne etwas zu löschen.
  * **Spiegeln (`/MIR`):** Gleicht das Ziel exakt mit der Quelle ab und entfernt dort überzählige Dateien sowie leere Unterordner.
  * **Bidirektional:** Aktualisiert Dateien in beide Richtungen (neueste Änderung gewinnt).
* **Vorschau, Filter & Suche:** Zeigt vorab *Neue*, *Geänderte* und *Zu löschende* Dateien inklusive Richtung, Größe und Änderungsdatum – filterbar nach Status und durchsuchbar.
* **Zwei Fortschrittsbalken:** Zeigt sowohl den Gesamtfortschritt als auch den Fortschritt der jeweils aktuellen Einzeldatei an.
* **CSV-Export:** Exportiert die gescannte Dateivorschau als `.csv`-Datei.
* **Zeitplan & Auto-Shutdown:** Startet Synchronisierungen automatisch zu hinterlegten Uhrzeiten (`HH:MM`) und fährt den PC auf Wunsch nach Abschluss herunter (inkl. Abbruch-Button).
* **Desktop-Schnellstart & Autosave:** Speichert Einstellungen automatisch in `folder_sync_config.json` und legt auf Wunsch eine Desktop-Verknüpfung (`--quick-sync`) an, die synchronisiert und das Programm danach automatisch schließt.

## Projektstruktur

* `folder_sync.py` – Hauptprogramm (GUI, Sync-Logik, Scheduler, Export, Schnellstart)
* `build_exe.bat` – Erzeugt `sync.ico` und baut mit PyInstaller `dist\OrdnerSync.exe`
* `folder_sync_config.json` – Automatisch erzeugte Konfigurationsdatei (lokal)

## EXE bauen

1. `build_exe.bat` im Projektordner ausführen.
2. PyInstaller erstellt die fertige Datei unter `dist\OrdnerSync.exe`.
