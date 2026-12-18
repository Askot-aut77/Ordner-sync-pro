# Ordner sync pro

**Ordner sync pro** ist eine kompakte Windows-Desktop-Anwendung mit dunkler Tkinter-Oberfläche zum Vergleichen, Synchronisieren, Packen und zeitgesteuerten Verwalten mehrerer Ordnerpaare. Das Tool ist für lokale Laufwerke, externe Datenträger, USB-Sticks und Netzlaufwerke ausgelegt und unterstützt neben klassischem Dateisync auch ZIP-Backups, Intervall-Steuerung, automatisches Herunterfahren, USB-Auto-Sync, CSV-Exporte und GitHub-Updates.

---

## Funktionsumfang

* **Mehrere Ordnerpaare verwalten:** Unbegrenzte Anzahl an Quell-/Ziel-Paaren mit eigener Beschreibung, Reihenfolge (`↑`/`↓`), Aktiv/Inaktiv-Status sowie Live-Übersicht inkl. **Letzter-Sync-Zeitstempel** (`Zuletzt: TT.MM.JJJJ HH:MM` bzw. `Noch nie sync`), Intervall- und Restzähler-Status.
* **USB Auto-Sync beim Anstecken:** Pro Ordnerpaar über **USB Auto-Sync** aktivierbar. Erkennt neu angesteckte Laufwerke unter Windows (`A:–Z:`) automatisch und startet den Sync, sobald ein passendes Quell- oder Zielverzeichnis verfügbar ist.
* **Vier Synchronisationsmodi:**
  * **Standard:** Kopiert neue/geänderte Dateien von Quelle → Ziel und neue Dateien aus dem Ziel → Quelle (löscht nichts).
  * **Einweg:** Kopiert nur neue/geänderte Dateien von Quelle → Ziel.
  * **Spiegeln:** Gleicht das Ziel exakt an die Quelle an und entfernt überzählige Dateien/leere Ordner im Ziel.
  * **Bidirektional:** Aktualisiert Dateien in beide Richtungen (bei Konflikten gewinnt die neuere Änderung).
* **Intervall-Steuerung pro Paar:** Legt fest, bei jedem wievielten Sync-Durchlauf ein Ordnerpaar geprüft wird (`1` = immer, `2` = jeder 2. Sync usw.).
* **ZIP-Backup & schneller Transfer:** Optionales Packen (`Backup_<Paar>_<Zeitstempel>.zip`) **direkt im Quellordner** vor dem Kopieren ins Ziel, um Einzeldatei-Übertragungen zu beschleunigen – inklusive optionalem Löschen der Quell-ZIP nach erfolgreichem Kopieren.
* **Ausschlüsse & Zeittoleranz:** Kommagetrennte Ausschlussmuster (z. B. `*.tmp, ~*, Thumbs.db, desktop.ini, .git, __pycache__`) sowie konfigurierbare Zeitstempel-Toleranz in Sekunden.
* **Zeitplan & Shutdown pro Uhrzeit:** Mehrere tägliche Sync-Zeiten über ein Dropdown-Menü hinzufügen, verwalten und pro Uhrzeit optionales Herunterfahren (`SD`) aktivieren.
* **Vorschau, Filter, Suche & CSV-Export:** Scan-Vorschau mit Badges für `NEU`, `GEÄNDERT` und `LÖSCHEN`, Filter-Buttons, Live-Suche und Export als Semikolon-getrennte CSV-Datei (`UTF-8-BOM`).
* **Fortschritt & Prüf-Anzeige:** Separate Anzeige für aktuelle Prüfphase, geprüfte Dateien, Gesamdfortschritt, Einzeldatei-Fortschritt, Abbruch-Funktion und Protokoll.
* **Automatisierung & Updates:** Windows-Autostart (`.lnk`), „Immer im Vordergrund“, Desktop-Schnellstart (`--quick-sync`, schließt nach Abschluss automatisch) sowie GitHub-Updateprüfung mit `MZ`-Header-/Größenprüfung für `.exe`-Assets und Versions-Nachführung für `.py`-Updates.

---

## Voraussetzungen & Installation

1. **Python 3** (mit `tkinter` – unter Windows in der Standardinstallation enthalten).
2. Repository klonen oder `folder_sync.py` (bzw. `folder_sync-v5.5.0.py`) in einen Ordner legen.
3. Optional `sync.ico` im selben Ordner ablegen, um das Fenster- und Verknüpfungssymbol zu nutzen.

Starten aus der Konsole:

```bash
python folder_sync.py

