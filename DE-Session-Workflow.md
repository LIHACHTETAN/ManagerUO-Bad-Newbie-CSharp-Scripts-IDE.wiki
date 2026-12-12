[Українська](Session-Workflow) · [Русский](RU-Session-Workflow) · [English](EN-Session-Workflow) · [Deutsch](DE-Session-Workflow) · [Français](FR-Session-Workflow) · [Italiano](IT-Session-Workflow) · [Español](ES-Session-Workflow) · [繁體中文](ZH-TW-Session-Workflow) · [日本語](JA-Session-Workflow) · [한국어](KO-Session-Workflow)

# Mit einer Manager-Sitzung arbeiten

V70.0.2 Rev 10

Sie können das gewählte Skript in Manager vor dem Verbinden starten. Aktionen in der Spielwelt brauchen eine Verbindung. `UO.Connect()` startet den Verbindungsaufbau mit den gespeicherten Profileinstellungen asynchron. Prüfen Sie zuvor `UO.Connected()`.

Das Spielfenster läuft in einem eigenen Prozess. Wird es geschlossen oder reagiert es nicht mehr, bleiben Verbindung und Skripte in der Sitzung bestehen. Ein neues Fenster erhält den aktuellen Zustand der Spielwelt und der Container. Serverdialoge müssen gegebenenfalls neu geöffnet werden.

Bei einem Verbindungsabbruch pausiert `UO.SetPauseScriptOnDisconnectStatus(1)` den aktuellen Lauf an einem kontrollierten Punkt. Nach der erneuten Verbindung wird er fortgesetzt. Beim Beenden der Sitzung in Manager werden ihre Skripte ebenfalls gestoppt.

Profilkatalog, Einstellungen und Skriptlisten liegen in der Regel in `Game Manager` neben dem Programm. Verwaltete Grafikeinstellungen und Profile verwenden `Data/Client` und `Data/Profiles`. Sichern Sie eigene Skriptdateien getrennt.

<!-- MANAGER-WORKFLOW-REV10 -->

## ManagerUO-Instanzen und Sitzungen

Jede geöffnete ManagerUO-Instanz hat einen eigenen SessionHost für die von ihr gestarteten Profile. Instanzen mit demselben Datenverzeichnis verwenden denselben gespeicherten Profilkatalog und dieselben Einstellungen. Verbindungen, Spielzustand und laufende Skripte gehören zu der Instanz, die sie gestartet hat. Beim Schließen des Spielfensters bleibt die Sitzung aktiv. Beim Beenden eines Profils werden seine Sitzung und seine Skripte beendet.

## Gruppe verbinden und Verbindung wiederherstellen

„Gesamte Gruppe verbinden“ berücksichtigt auch Profile, die der aktuelle Filter ausblendet. ManagerUO überspringt aktive Profile, verbindet die übrigen Profile und zeigt eine Zusammenfassung. Schlägt ein Profil fehl, laufen die übrigen Anfragen weiter.

Aktivieren Sie die automatische Wiederverbindung für jedes gewünschte Profil. Die Wartezeit beträgt 1–3600 Sekunden. Der Server kann eine längere Wartezeit vorgeben. Nach einem vorübergehenden Fehler oder Verbindungsabbruch kann die Verbindung erneut aufgebaut werden. Korrigieren Sie Konto- oder Protokollfehler vor einem neuen Verbindungsversuch. „Trennen“ bricht einen ausstehenden Versuch ab.

Verbindung und Skriptpause werden getrennt gesteuert. `UO.SetPauseScriptOnDisconnectStatus(1)` pausiert die aktuelle Ausführung an einem Prüfpunkt, bis die Verbindung zurückkehrt. Bei deaktivierter Pause kann die Offline-Verarbeitung weiterlaufen. Prüfen Sie vor Aktionen in der Spielwelt `UO.Connected()`.

[Einstellungen und Profile](DE-Settings-and-Profiles) · [IDE-Fehlerbehebung](DE-Troubleshooting)

[Errors](DE-Errors) · [API](DE-Runtime-API-Manual)
