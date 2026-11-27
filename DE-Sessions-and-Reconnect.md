[Українська](Sessions-and-Reconnect) · [Русский](RU-Sessions-and-Reconnect) · [English](EN-Sessions-and-Reconnect) · [Deutsch](DE-Sessions-and-Reconnect) · [Français](FR-Sessions-and-Reconnect) · [Italiano](IT-Sessions-and-Reconnect) · [Español](ES-Sessions-and-Reconnect) · [繁體中文](ZH-TW-Sessions-and-Reconnect) · [日本語](JA-Sessions-and-Reconnect) · [한국어](KO-Sessions-and-Reconnect)

# Spielsitzung und Wiederverbindung

Neuerungen in V65.0.3.

## Offline ausführen

Wählen Sie ein Profil mit aktiviertem C# und laden Sie die Datei in seine Skriptliste. Klicken Sie in der Dateizeile auf **Play**. Der Anfang des Skripts kann in einer Offline-Sitzung laufen. Für Befehle mit aktiver Spielwelt verbinden Sie das Profil oder rufen im Skript `UO.Connect()` auf. Die Verbindung wird asynchron aufgebaut. Prüfen Sie vor Spielaktionen `UO.Connected()`.

## Spielfenster

**Spielclient öffnen** zeigt die aktuelle Spielwelt des verbundenen Charakters in einem eigenen Grafikprozess. Beim Schließen oder Hängen des Fensters bleiben Verbindung und Skripte in der Sitzung erhalten. Beim erneuten Öffnen entsteht die Ansicht aus dem aktuellen Weltzustand ohne gespeichertes Wiedergabeprotokoll. Einzelne Serverdialoge müssen Sie gegebenenfalls erneut öffnen.

## Verbindungsabbruch

Bei aktivierter automatischer Wiederverbindung gilt die Verzögerung des Profils. Der Skriptlauf bleibt erhalten. Hat ein Skript `UO.SetPauseScriptOnDisconnectStatus(1)` gesetzt, wartet es auf die Verbindung und setzt danach seine Ausführung fort. Die manuelle Trennung vom Server lässt die Sitzung offline und beendet Wiederholungsversuche. **Sitzung beenden** stoppt Sitzung und Skripte.

## Charakter wählen oder erstellen

Bei manueller Anmeldung wählen Sie den Charakter in Manager aus. Erlaubt der Server die Erstellung, zeigt **Charakter erstellen** die angebotenen Optionen. Manager wartet auf die Bestätigung des Servers.

## Fehlernummern

Schlagen Sie die Nummer aus der Meldung im Fehlerverzeichnis nach. Die Diagnose-ID identifiziert das betreffende Ereignis im lokalen Bericht.

## Wo Daten gespeichert werden

Profilkatalog, Einstellungen und Skriptlisten liegen in der Regel in `Game Manager` neben dem Programm. Verwaltete Grafikeinstellungen und Profile verwenden `Data/Client` und `Data/Profiles`. Sichern Sie eigene Skriptdateien getrennt.

[Fehlernummern und Fehlerbehebung](DE-Errors)
