# Ordner sync pro (v6.2.31)

Ein leichtgewichtiges, modernes Windows-Tool zur automatischen und manuellen Synchronisierung sowie Sicherung beliebig vieler Ordnerpaare – ohne komplizierte Einrichtung.

---

## ✨ Features & Vorteile

### 📁 Mehrere Ordnerpaare flexibel verwalten
* **Beliebig viele Paare:** Quelle und Ziel übersichtlich in einer eigenen Verwaltung anlegen, benennen, aktivieren/deaktivieren und per Pfeiltasten (`↑` / `↓`) sortieren.
* **Individuelle Einstellungen pro Paar:** Jedes Ordnerpaar kann einen eigenen Sync-Modus, eigene Ausschlussfilter und eine eigene Zeit-Toleranz nutzen.
* **Leere Ordner mitnehmen:** Optional werden auch leere Verzeichnisstrukturen synchronisiert.
* **Intervall-Steuerung (Cooldown):** Lege fest, ob ein Paar bei jedem Sync oder nur bei jedem *X-ten* Durchlauf geprüft wird (inkl. Anzeige, wie viele Läufe noch verbleiben).
* **ZIP-Backup vor dem Sync:** Erstellt optional vor dem Abgleich automatisch ein zeitgestempeltes ZIP-Archiv im Quellordner und kopiert es ins Ziel – die Quell-ZIP kann auf Wunsch anschließend automatisch gelöscht werden.

### 🔄 Vier durchdachte Sync-Modi
* **Standard (Merge):** Kopiert neue und geänderte Dateien von Quelle → Ziel sowie neue Dateien von Ziel → Quelle. *Löscht niemals Dateien.*
* **Einweg:** Überträgt nur neue/geänderte Dateien von Quelle → Ziel, ohne etwas zu löschen.
* **Spiegeln (`/MIR`):** Hält das Ziel exakt identisch zur Quelle (entfernt überzählige Dateien und leere Ordner im Ziel).
* **Bidirektional:** Aktualisiert Dateien in beide Richtungen – die jeweils neueste Änderung gewinnt.

### 🕒 Automatisierung, Zeitpläne & Shutdown
* **Zeitplan- & Kalender-Regeln:** Synchronisationen einmalig, stündlich (alle 1–20 Std.), täglich, wöchentlich, monatlich, jährlich oder alle *X* Tage automatisch starten.
* **Benennbare Zeitpläne:** Jeder Zeitplan lässt sich frei beschriften und einzelnen Ordnerpaaren gezielt zuordnen.
* **Erzwungenes Nachholen:** Verpasste Zeitpläne (z. B. wenn der PC ausgeschaltet war) werden beim nächsten Start automatisch nachgeholt.
* **Shutdown-Option (`SD`):** Den PC nach einem abgeschlossenen Sync (oder gezielt nach einem bestimmten Zeitplan) mit Countdown herunterfahren.
* **USB Auto-Sync:** Startet die Synchronisierung automatisch, sobald ein konfiguriertes externes Laufwerk bzw. ein USB-Stick angeschlossen wird.
* **Sync nach Programmschluss:** Überwacht eine ausgewählte `.exe` und startet das Backup automatisch, sobald das Programm beendet wird (optional ebenfalls mit Intervall).

### 📊 Live-Überwachung, Filter & Protokoll
* **Vorschau-Scan vor dem Sync:** Zeigt alle geplanten Aktionen (`NEU`, `GEÄNDERT`, `LÖSCHEN`) mit Paar, Richtung, Größe und Änderungsdatum vorab in einer Tabelle an.
* **Suchen & Filtern:** Schnelle Filterbuttons (`ALLE`, `NEU`, `GEÄNDERT`, `LÖSCHEN`) und Live-Suche.
* **Eigene Ausschlussmuster:** Temporärdateien, Systemdateien oder ganze Ordner ausschließen (z. B. `*.tmp, ~*, Thumbs.db, .git`) und eigene Filter-Presets speichern.
* **Zeit-Toleranz:** Konfigurierbare Abweichung in Sekunden (ideal für USB-Sticks, FAT32/exFAT oder Netzlaufwerke).
* **Detaillierte Fortschrittsanzeige:** Getrennte Balken für Gesamtfortschritt und aktuelle Einzeldatei plus Live-Prüfzeile.
* **CSV-Export & Fehlerlog:** Vorschau als CSV-Datei exportieren; Warnungen und Fehler werden automatisch in `error_log.txt` protokolliert.

### 🖥️ Komfort & Design
* **6 Farbdesigns:** Tiefblau & Cyan, Sehr Schwarz (OLED), Dunkelgrau, Dunkel & Amber, Hell (Frost & Blau) sowie Hell (Sand & Graphit).
* **System-Tray (Infoleiste):** Minimiert sauber in den Windows-Infobereich (Pfeil `^` neben der Uhr) und kann optional direkt minimiert starten.
* **Autostart & Immer im Vordergrund:** Mit einem Klick im Menü (`☰`) aktivierbar.
* **Desktop-Schnellstart:** Erstellt eine Desktop-Verknüpfung mit eigenem scharfen Ordner-Icon (`--quick-sync`), die alle aktiven Paare abgleicht und das Programm danach wieder schließt.
* **GitHub Auto-Update:** Prüft automatisch auf neue Releases und kann Updates inklusive Backup-/Rollback-Schutz einspielen.
* **Dauerhafte Speicherung:** Alle Einstellungen, Fenstergrößen und Zähler bleiben lokal in `folder_sync_config.json` erhalten.

---

## 🛠️ Was du damit machen kannst (Beispiele)
* **Wichtige Dokumente & Arbeitsordner** automatisch auf ein NAS, einen Home-Server oder eine externe Festplatte sichern.
* **Spielstände & Konfigurationsprofile** (z. B. nach dem Schließen eines Spiels oder Tools) automatisch als ZIP archivieren.
* **USB-Sticks beim Einstecken** ohne manuelles Kopieren direkt auf den neuesten Stand bringen.
* **Abends nach dem Backup** den PC automatisch herunterfahren lassen.

---

## ☕ Unterstützen
Wenn dir **Ordner sync pro** Zeit und Nerven spart, freue ich mich über einen kleinen Kaffee:  
👉 [https://ko-fi.com/askot98294](https://ko-fi.com/askot98294)
```[cite: 53]
