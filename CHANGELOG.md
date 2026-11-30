# Versions-Historie

- 1.28 @ 30.11.2026 13:18
  - Neu: Thread-Überwachung gibt beim Sender (Log-Meldung) Name und ID des Objekts aus
  - Fix: Timer beim Systemstart nur noch bei aktiver Instanz gesetzt (nicht bei deaktivierter oder fehlerhaft konfigurierter)
  - Fix: Thread-Überwachung und -Prüfung brechen nicht mehr ab, wenn ein beteiligtes Objekt inzwischen gelöscht ist
  - Fix: Absicherung gegen ungültige Einstellungen bei den zu ignorierenden Objekten/Scripten
  - Änderung: Versions-Historie aus README.md nach CHANGELOG.md verschoben
  - interne Änderungen
    - GitHub-Action (Style-Check) entfernt
  - update submodule CommonStubs
    - GetArrayElem() korrigiert
    - GitHub-Action und Submodul .style entfernt

- 1.27 @ 24.09.2026 16:40
  - Fix: IPS 9 - Ereignis-Aktionen können nun auch den Verweis von eine Script-ID enthalten anstelle des Scriptes selber

- 1.26 @ 09.05.2026 11:36
  - Fix: Änderung von deprecated php code
  - update submodule CommonStubs

- 1.25 @ 30.04.2026 18:10
  - Verbesserung: ab IPS 9 wird bei den Threads auch eine "SenderID" ausgewiesen, die im Rahmen der Thread-Überwachung ausgewiesen wird

- 1.24 @ 27.03.2026 14:12
  - Verbesserung: Funktion "Übersicht anzeigen" im Aktionsbereich zur Anzeige der aktuelle Ergebnisse als Popup
  - Fix: Anpassung für IPS 9
  - interne Änderung
  - update submodule CommonStubs

- 1.23 @ 28.10.2025 12:11
  - Fix: Objekte und Dateien ignorieren, die von "Sync Remote" angelegt wurden

- 1.22 @ 02.01.2025 14:28
  - Fix: Link zur Dokumentation korrigiert
  - update submodule CommonStubs

- 1.21 @ 26.07.2024 18:11
  - Fix: gültige Objekt-ID's habe nur Werte von >= 10000 bis <= 59999
  - Änderung: "IPSWorkflow" in "Logikplan" umbenannt
  - update submodule CommonStubs

- 1.20 @ 15.04.2024 11:28
  - Fix: Schreibfehler korrigiert
  - update submodule CommonStubs

- 1.19.2 @ 07.02.2024 14:52
  - Fix: weitere Absicherung zu 1.19.1

- 1.19.1 @ 06.02.2024 09:53
  - Fix: Fehler aus 1.19 korrigiert

- 1.19 @ 05.02.2024 17:27
  - Neu: Anpassung für den neuen ScriptType "IPSWorkflow"
  - update submodule CommonStubs

- 1.18 @ 05.01.2024 16:57
  - Fix: Korrektur zu 1.14 (Ausschluss von Scripten aus der Überwachung der Thread-Laufzeit)
  - update submodule CommonStubs

- 1.17 @ 12.12.2023 10:38
  - Neu: Angabe von Dateien im Script-Ordner, die nicht daraufhin geprüft werden, ob sie überflüssig sind ("__generated.inc.php", "__autoload.php")
  - Neu: PHP-Dateien unterhalb vom Script-Ordner werde nicht mehr als fehlend gekennzeichnet, wenn sie da sind. Grundsätzlich werden nur Dateien betrachtet, die sich im Script-Ordner befinden

- 1.16.2 @ 12.12.2023 09:15
  - Fix: diverse interne Flüchtigkeitsfehler korrigiert

- 1.16.1 @ 11.12.2023 17:08
  - Fix: Anzahl der ignorierten Instanzen war falsch

- 1.16 @ 10.12.2023 17:19
  - Neu: Ermittlung der Anzahl der zu ignorierenden Objekte nach Typ
  - Neu: Einstellung "Objekte unterhalb der Kategorie ignorieren" wird im Rahmen des Update in "zu ignorierenden Objekte" überführt

- 1.15 @ 09.12.2023 16:59
  - Neu: optional können die Kinder von zu ignorierenden Onjekten ebenfalls ausgeschlossen werden

- 1.14 @ 03.11.2023 11:06
  - Neu: optionaler Ausschluss bestimmter Script aus der Überwachung der Thread-Laufzeit
  - Neu: Ermittlung von Speicherbedarf und Laufzeit (aktuell und für 31 Tage) und Anzeige im Panel "Information"
  - update submodule CommonStubs

- 1.13.1 @ 13.07.2023 14:39
  - Fix: HTML korrigiert

- 1.13 @ 04.07.2023 14:44
  - Vorbereitung auf IPS 7 / PHP 8.2
  - update submodule CommonStubs
    - Absicherung bei Zugriff auf Objekte und Inhalte

- 1.12 @ 07.11.2022 09:04
  - Fix: bei der Überprüfung von Referenzen wurde der Wert der ID nicht auf Gültigkeit sondern nur auf Existenz überprüft
  - Fix: Übersetzungsfehler korrigiert
  - Fix: ungenutzte Scripte wurden so ausgegeben, als wenn sie im Wurzelverzeichnis (ID #0 - _IP-Symcon_) liegen
  - update submodule CommonStubs

- 1.10 @ 15.10.2022 14:46
  - Neu: Überprüfung der Aktionen in Ereignissen und Wochenplänen (Variablen-ID, PHP-Code)
  - Fix: in Ablaufplänen wurde die ID der Variable in Ablaufplänen nicht geprüft
  - Fix: Schreibfehler in einer Fehlermeldung
  - update submodule CommonStubs

- 1.9.1 @ 07.10.2022 13:59
  - update submodule CommonStubs
    Fix: Update-Prüfung wieder funktionsfähig

- 1.9 @ 17.09.2022 11:12
  - Fix: "Objekte unterhalb der Kategorie ignorieren" berücksichtigt nun auch Kind-Objekte unterhalb anderer Objekt-Typen als Kategorie
  - Fix: zu ignorierende Objekte werden nun auch bei der Prüfung von Links berücksichtigt
  - update submodule CommonStubs

- 1.8.2 @ 01.08.2022 18:09
  - Fix: fehlende Übersetzung ergänzt
  - update submodule CommonStubs

- 1.8.1 @ 26.07.2022 10:28
  - update submodule CommonStubs
    Fix: CheckModuleUpdate() nicht mehr aufrufen, wenn das erstmalig installiert wird

- 1.8 @ 08.07.2022 09:23
  - einige Funktionen (GetFormElements, GetFormActions) waren fehlerhafterweise "protected" und nicht "private"
  - interne Funktionen sind nun private und ggfs nur noch via IPS_RequestAction() erreichbar
  - IPS-KernelRunlevel korrekt beachten
  - Fix: Angabe der Kompatibilität auf 6.2 korrigiert
  - Verbesserung: IPS-Status wird nur noch gesetzt, wenn er sich ändert
  - update submodule CommonStubs

- 1.7.5 @ 18.05.2022 14:51
  - optional Modul-spezifische Status (>= 200) als Fehler melden

- 1.7.4 @ 18.05.2022 11:18
  - Update-Funktion um der in IPS-Version 6.2 geänderten ID-Bedeutung Rechnung zu tragen
    'ignore_category' von 0 auf 1 korrigieren
  - Default für property 'ignore_category' ist nun 1 (= keine Auswahl)

- 1.7.3 @ 17.05.2022 15:38
  - update submodule CommonStubs
    Fix: Absicherung gegen fehlende Objekte

- 1.7.2 @ 10.05.2022 15:06
  - update submodule CommonStubs
  - SetLocation() -> GetConfiguratorLocation()
  - weitere Absicherung ungültiger ID's

- 1.7.1 @ 29.04.2022 18:10
  - Überlagerung von Translate und Aufteilung von locale.json in 3 translation.json (Modul, libs und CommonStubs)

- 1.7 @ 26.04.2022 15:41
  - Implememtierung einer Update-Logik
  - IPS-Version ist nun minimal 6.0
  - Übersetzung vervollständigt
  - diverse interne Änderungen

- 1.6.8 @ 16.04.2022 11:57
  - potentieller Namenskonflikt behoben (trait CommonStubs)
  - Aktualisierung von submodule CommonStubs

- 1.6.7 @ 21.03.2022 17:05
  - Fix in CommonStub
  - Anzeige referenzierten Statusvariablen

- 1.6.6 @ 01.03.2022 21:55
  - Anzeige der Referenzen der Instanz

- 1.6.5 @ 26.02.2022 12:19
  - Fix

- 1.6.5 @ 21.02.2022 15:37
  - Überprüfung von Ablaufplänen
    Es werden überprüft: die referenzierten Variablen, Ziele, eingebettete Skripte sowie die Bedingungen

- 1.6.4 @ 20.02.2022 18:15
  - Überprüfung der Aktions-Scripte von Ereignissen auf ungültige Objekt-ID's
  - Anpassungen an IPS 6.2 (Prüfung auf ungültige ID's)
  - libs/common.php -> submodule CommonStubs

- 1.6.3 @ 13.02.2022 12:06
  - Thread-Monitoring: nur Warnung nur ab einer bestimmten AUsnutzung des Thread-Pools

- 1.6.2 @ 06.02.2022 14:08
  - Thread-Monitoring: nur optional benachrichtigen

- 1.6.1 @ 06.02.2022 14:08
  - Threads überwachen (Langläufer)

- 1.6 @ 20.01.2022 11:57
  - Ausgabe der ungenutzen Variablen

- 1.5 @ 17.12.2021 14:21
  - Korrektur der Breite der zu ignorierenden Objekte

- 1.4 @ 16.12.2021 13:53
  - Absicherung der Anzeige der Modul/Bibliotheks-Informationen

- 1.3 @ 10.12.2021 12:00
  - geänderte Behandlung von "*.inc.php"

- 1.2 @ 13.08.2021 18:05
  - alle ID's in einer Zeile im PHP-Code eines Scriptes werden geprüft
  - Abfangen eines Fehlers bei ungültigen Instanzen

- 1.1 @ 25.07.2021 18:19
  - IPS 6.0: define SCRIPTTYPE_FLOW existiert nun standardmässig
  - Fix für zu großen Debug ("Outputbuffer exceeds limits")

- 1.0 @ 18.07.2021 15:36
  - Initiale Version
