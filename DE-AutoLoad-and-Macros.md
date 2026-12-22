[Українська](AutoLoad-and-Macros) · [Русский](RU-AutoLoad-and-Macros) · [English](EN-AutoLoad-and-Macros) · [Deutsch](DE-AutoLoad-and-Macros) · [Français](FR-AutoLoad-and-Macros) · [Italiano](IT-AutoLoad-and-Macros) · [Español](ES-AutoLoad-and-Macros) · [繁體中文](ZH-TW-AutoLoad-and-Macros) · [日本語](JA-AutoLoad-and-Macros) · [한국어](KO-AutoLoad-and-Macros)

# AutoLoad und Manager

Arbeitsskripte haben die Erweiterung `.csx`.

```text
Full_Client/
  Autoload/
    Autoload.csx
    Scripts/
      Hello.csx
      Position.csx
```

Im Standalone-Full-Client wird der ausgewählte AutoLoad im Charakterprofil gespeichert. Im Manager wird die Liste der Skripte in einem bestimmten Profil gespeichert. Durch das Hinzufügen einer Datei zum Editor wird diese nicht automatisch in den nächsten Ausführungssatz geschrieben.

Das Skript wird in der Sitzung ausgeführt, zu der das Profil gehört. Das Schließen der Spielansicht oder IDE sollte den Status verschiedener Charaktere nicht verwechseln.

<a name="autoload-launch-rules"></a>
## Startregeln für AutoLoad

Normale Starts und AutoLoad können eine geprüfte kompilierte Version wiederverwenden, wenn Code und Abhängigkeiten gleich geblieben sind. Speichere Änderungen, damit beim nächsten Start von der Festplatte der neue Code verwendet wird.

Die drei Kontrollkästchen im Manager-Profil und in den Optionen von C# Scripts IDE des Full-Clients steuern AutoLoad-Starts für den ausgewählten Charakter. Reguläre Starts im Bereich „Skripte“ oder über Run im Editor verwenden ihre eigenen Ausführungseinstellungen.

- **Nur eine AutoLoad-Prozedur gleichzeitig.** Während eine AutoLoad-Prozedur des Charakters vorbereitet wird, läuft, pausiert oder beendet wird, werden neue AutoLoad-Starts übersprungen.
- **Nur eine benannte AutoLoad-Prozedur pro Datei.** Während eine benannte Prozedur einer Datei vorbereitet wird, läuft, pausiert oder beendet wird, wird ein weiterer benannter AutoLoad-Start aus dieser Datei übersprungen. Bei ausgeschaltetem ersten Kontrollkästchen können Prozeduren aus verschiedenen Dateien gleichzeitig laufen.
- **Wiederholte Starts derselben Prozedur überspringen.** Diese Option ist standardmäßig aktiviert. Während der Vorbereitung werden erneute Anfragen für dieselbe Datei und Prozedur übersprungen. Ein paralleler erneuter Start einer laufenden, pausierten oder gerade beendeten Prozedur wird bei jeder Einstellung dieses Kontrollkästchens übersprungen.

Sind die ersten beiden Kontrollkästchen ausgeschaltet, können verschiedene benannte Prozeduren derselben Datei gleichzeitig laufen. Übersprungene Anfragen werden sofort verworfen. Drücken Sie die Taste oder Schaltfläche erneut, sobald die Prozedur oder Datei frei ist. Zum gezielten Beenden verwenden Sie Stop oder [`UO.Terminate`](DE-UO-Commands-24#entry-api-uo-terminate).

## Beispiel AutoLoad

```csharp
UO.Print("AutoLoad started");
await WaitAsync(100);
```

Das Skript endet nach der letzten Anweisung. Um die Hintergrundausführung zu sparen, schreiben Sie eine Schleife mit Warte- und Beendigungsbedingungen. Durch Stoppen eines Profils und Stoppen wird dessen Ausführung abgebrochen.

## Speichern und neu laden

Speichern startet ein laufendes Skript nicht neu. Der nächste Dateistart in Manager und Befehle des ausgewählten AutoLoad lesen den gespeicherten Code von der Festplatte. Run im Editor verwendet den aktuellen Dokumenttext.

Reload beendet nur frühere Ausführungen des ausgewählten AutoLoad und wartet auf deren Bereinigung. Spielfenster und Manager bleiben bedienbar. Ein weiterer Klick meldet die laufende Operation. Andere Dateien und Profile laufen weiter.

Ist der vorherige Code nach 15 Sekunden nicht beendet, erscheint statt dauerhaftem Loading ein Fehler. Übergeben Sie Cancellation an asynchrone Warteoperationen, lassen Sie die Bereinigung abschließen und wiederholen Sie Reload. Die neue Ausführung überlappt die alte nicht. Compilerfehler enthalten Diagnosen; nach der Korrektur speichern und Reload wiederholen.

```csharp
await Task.Delay(100, Cancellation);
```
