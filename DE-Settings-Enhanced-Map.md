[Українська](Settings-Enhanced-Map) · [Русский](RU-Settings-Enhanced-Map) · [English](EN-Settings-Enhanced-Map) · [Deutsch](DE-Settings-Enhanced-Map) · [Français](FR-Settings-Enhanced-Map) · [Italiano](IT-Settings-Enhanced-Map) · [Español](ES-Settings-Enhanced-Map) · [繁體中文](ZH-TW-Settings-Enhanced-Map) · [日本語](JA-Settings-Enhanced-Map) · [한국어](KO-Settings-Enhanced-Map)

# EnhancedMap: Server, Teilnehmer und gemeinsame Karte

Die Karten in Manager und Full Client verbinden sich mit einem kompatiblen EnhancedMap-Server. Beide Programme nutzen dieselben Serverprofile, Kartendaten und dieselbe Verbindung zum Kartenserver.

Ist Manager das aktive Fenster, überträgt EnhancedMap die Koordinaten der Spielfigur des ausgewählten Profils. Ist ein Spielfenster des Full Client aktiv, überträgt EnhancedMap die Koordinaten der Spielfigur in diesem Fenster. Beim Wechsel der Quelle bleibt die bestehende Verbindung zum Kartenserver erhalten. In Manager können Sie eine verbundene Spielfigur auch bei geschlossenem Spielfenster auswählen.

## Verbinden

1. Öffnen Sie in Manager den Verbindungsbereich der Karte. Klicken Sie im Full Client mit der rechten Maustaste auf die Karte und wählen Sie **EnhancedMap-Server**. Die Verbindungseinstellungen, die Profilliste und die Untermenüs im Full Client verwenden das dunkle, halbtransparente Design des Kontextmenüs. Fügen Sie ein Serverprofil hinzu.
2. Tragen Sie Profilname, Adresse, Port und Benutzername des Kartenservers ein und speichern Sie. Ein üblicher Port ist 8887; verwenden Sie den Port Ihres Servers.
3. Geben Sie das Passwort ein und verbinden Sie sich. Die Zugangsdaten erhalten Sie vom Administrator des Kartenservers.
4. Aktivieren Sie bei Bedarf Passwortspeicherung, automatische Verbindung und Wiederverbindung mit dem gewünschten Intervall.

Die EnhancedMap-Einstellungen können Sie während des Spiels öffnen. Beim Lesen des gespeicherten Passworts prüft Manager die aktuellen Daten des ausgewählten Serverprofils.

## Teilnehmer, Kamera und Nachrichten

- Die Liste zeigt Benutzer desselben Serverraums. Empfangene Lebenspunkte, Ausdauer und Mana werden getrennt angezeigt.
- Auf Karte anzeigen zentriert die Ansicht; Verfolgen bewegt die Kartenkamera mit einem Teilnehmer. Die Bewegungsaktion der Karte steuert den Charakter.
- Klicken Sie mit der rechten Maustaste auf die Karte und wählen Sie **Zum Standort gehen**. Das dunkle, halbtransparente Fenster akzeptiert `X,Y`, `X,Y,Z` oder Sextantenkoordinaten. **Koordinaten anzeigen** zentriert die Karte. **Zu Koordinaten gehen** und **Zu Koordinaten laufen** bewegen den Charakter.
- Der Chat sendet Text an Serverteilnehmer. Gemeinsame Markierungen enthalten Koordinaten, Karte und Beschreibung; eigene Markierungen können entfernt werden.
- Ein Signal sendet Koordinaten. Panic setzt das Hilfeflag in den Charakterdaten bis zum Ausschalten, Spielaustritt oder Verbindungswechsel.
- Ein Benutzer kann nach dem Spielaustritt am Kartenserver angemeldet bleiben. Die zurückgesetzte Position 0,0 erhält keine Markierung.

## Speicherung und Kompatibilität

Die Servereinstellungen liegen in `Game Manager/Enhanced Map/connections.json`. Verbindungspasswörter werden für den aktuellen Windows-Benutzer geschützt im gleichen portablen Ordner gespeichert. Auf einem anderen Computer müssen sie erneut eingegeben werden. Serverprofile sind gemeinsam; die Serverauswahl gehört zum jeweiligen Charakterprofil.

Unterstützt werden die binären EnhancedMap-Protokolle 2 und 3. Bei inkompatiblen Servern erscheinen Ursache und Lösung. Protokolltext verwendet Latin-1; nicht unterstützte Zeichen müssen ersetzt werden. Importieren Sie Definitions, Icon und Maps im Kartendatenbereich; ungültige Bilder erhalten eigene Diagnosen.

## Serverbefehle

Die Mindestrolle ist 1 für Raumadministratoren und 2 für Serveradministratoren. Passwörter für adduser, addroom, setpassword und setroompassword gehören in das separate verdeckte Feld und fehlen deshalb in der Parametertabelle. Der Server prüft die Berechtigung.

| Befehl | Textparameter | Mindestrolle |
| --- | --- | --- |
| `adduser` | Benutzer Raum Stufe | 1 |
| `removeuser` | Benutzer | 1 |
| `addroom` | Raum | 2 |
| `removeroom` | Raum | 2 |
| `setpassword` | Benutzer | 1 |
| `setroom` | Benutzer Raum | 2 |
| `allusersonline` | — | 2 |
| `userinfo` | Benutzer | 2 |
| `kick` | Benutzer | 1 |
| `ban` | Benutzer | 1 |
| `enableuser` | Benutzer | 1 |
| `allusersinroom` | Raum (optional) | 1 |
| `allusers` | — | 2 |
| `statistics` | — | 2 |
| `setprivileges` | Benutzer Stufe | 2 |
| `setloginsys` | 0 oder 1 | 2 |
| `setroompassword` | Raum | 2 |
| `getroompassword` | Raum | 2 |
| `allrooms` | — | 2 |
| `getport` | — | 2 |
| `setkicktime` | Sekunden | 2 |
| `setmaxusersconnection` | Anzahl | 2 |
| `sendmsg` | Nachricht | 2 |

sendmsg hängt von der Serverversion ab. Raumregeln, Konten und verfügbare Befehle bestimmt der Server.

## Koordinaten in C#

Vollständiges kurzes .csx-Beispiel für einen verbundenen Charakter. Eine Main-Deklaration ist nicht erforderlich.

```csharp
var characterX = UO.GetX("self");
var characterY = UO.GetY("self");
UO.Print($"X={characterX}; Y={characterY}");
```

[UO.GetX](DE-UO-Commands-15#entry-api-uo-getx) · [UO.GetY](DE-UO-Commands-15#entry-api-uo-gety) · [C# Scripts IDE](DE-CSharp-IDE)

## Kartensteuerung in Manager

Schaltflächen, Optionen, Verbindungen, Markierungen, Koordinaten und Entfernungen stehen über der Karte. Die Kartenfläche beginnt darunter. Schmale Fenster umbrechen die Bedienelemente; bei geringer Höhe lässt sich die obere Leiste scrollen. Menüs und Bereiche bleiben innerhalb der sichtbaren Kartengrenzen, sowohl im Manager-Tab als auch im abgetrennten Fenster.


<!-- ENHANCEDMAP-CONTEXT-ENTRY -->
## EnhancedMap im grafischen Client öffnen

Klicken Sie in Full_Client mit der rechten Maustaste in die Karte und wählen Sie **EnhancedMap-Server** im mittleren Teil des Kontextmenüs. Das bekannte Fenster für Verbindungen, Teilnehmer, Chat, Markierungen und Befehle öffnet sich; erneutes Wählen holt es nach vorne. Die separate Schaltfläche über der Karte wurde entfernt. Die oberen Kartensteuerungen von Manager funktionieren wie zuvor.

<!-- OPTIONS-PAGE-HELP -->
In Options setzt Default die ausgewählte Seite zurück, Apply übernimmt Änderungen bei geöffneter aktueller Seite und Cancel verwirft noch nicht übernommene Änderungen. Lange Inhalte werden innerhalb der Seite gescrollt; Bedienelemente bleiben in ihren Grenzen. Wurde das Spielfenster bei geöffnetem Options verändert, schließen und öffnen Sie Options bei Bedarf erneut, um das Layout zu aktualisieren.
<!-- /OPTIONS-PAGE-HELP -->
<!-- /ENHANCEDMAP-CONTEXT-ENTRY -->

## Kartenbereich

Klicken Sie mit der rechten Maustaste auf die Karte und öffnen Sie **Kartenbereich**. Wählen Sie 32, 64, 128, 256, 512 oder 1024 Felder pro Seite oder **Gesamte Karte**. Zoomen Sie mit dem Mausrad über der Karte. Die Kamera folgt der Spielfigur weiterhin.
