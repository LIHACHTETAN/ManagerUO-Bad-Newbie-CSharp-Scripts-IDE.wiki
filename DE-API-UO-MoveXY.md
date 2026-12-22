# UO.MoveXY

[Interne Funktionen und Quellcode](DE-Runtime-Movement-Internals#script-move)

[Quellcode des Befehls und seiner Hilfsmethoden](DE-Runtime-Rev3-MoveXY)

[Українська](UO-Topic-movement#uo-movexy) · [Русский](RU-UO-Topic-movement#uo-movexy) · [English](EN-UO-Topic-movement#uo-movexy) · [Deutsch](DE-UO-Topic-movement#uo-movexy) · [Français](FR-UO-Topic-movement#uo-movexy) · [Italiano](IT-UO-Topic-movement#uo-movexy) · [Español](ES-UO-Topic-movement#uo-movexy) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexy) · [日本語](JA-UO-Topic-movement#uo-movexy) · [한국어](KO-UO-Topic-movement#uo-movexy)

<a name="uo-movexy-c-signaturen"></a>
## C#-Signaturen

```csharp
dynamic UO.MoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running);
int UO.MoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback);
int UO.MoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout);
int UO.MoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps);
int UO.MoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance);
int UO.MoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ);
int UO.MoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ, object? avoidMobiles);
int UO.MoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ, object? avoidMobiles, object? openDoors);
int UO.MoveXY(object? xdst, object? ydst, object? optimized, object? accuracy, object? running, object? stepCallback, object? timeout, object? maxSteps, object? maxDistance, object? accuracyZ, object? avoidMobiles, object? openDoors, object? stopOnStuck);
```

Verschiebt das Zeichen mit fünf erforderlichen Parametern nach X/Y und wartet auf das Ergebnis. Nach den fünf Pflichtargumenten können bis zu acht optionale Argumente in der angegebenen Reihenfolge folgen.

<a name="uo-movexy-parameter"></a>
## Parameter

- `xdst` – Weltkoordinate X des Ziels, 0..65535. Dies ist nicht serial oder eine Position innerhalb eines Gumps.
- `ydst` – Welt-Y-Koordinate des Ziels, 0..65535.
- `optimized` - true – normaler Such- und Überprüfungsmodus für den Weg vorwärts; false – reduzierte Heuristik und Überprüfung des nächsten Schritts. false deaktiviert die Hindernisvermeidung nicht.
- `accuracy` – Toleranz für X und Y in Zellen: Beide Abweichungen müssen hineinpassen. Der Wert ist auf den Bereich 0..20 begrenzt; 0 erfordert präzises X/Y.
- `running` – true/1 – Anforderung ausführen, false/0 – Schritt. Es bestehen weiterhin Verzögerungen bei der Serverbewegung. Es ist kein Geschwindigkeitsmultiplikator.
- `stepCallback` — Name einer registrierten Funktion, die nach einer Positionsänderung aufgerufen wird. Mit 0, null oder einem fehlenden Argument bleibt der Rückruf deaktiviert.
- `timeout` – Optionales Wartelimit in Millisekunden; ein fehlendes Argument, 0 und ein negativer Wert weisen auf das Fehlen dieser zusätzlichen Grenze hin.
- `maxSteps` – Optionaler Grenzwert der beobachteten Positionsänderungen, nicht der Netzwerkpakete. 0/negativ/abwesend – ohne diese Begrenzung. Zwischen den Umfragen können mehrere Schritte liegen, daher handelt es sich hierbei nicht um einen genauen Zellenzähler.
- `maxDistance` – Optionale Begrenzung der anfänglichen Entfernung max(abs(dx),abs(dy)) zum Ziel. 0/Abwesenheit deaktiviert es. Dies ist nicht die erlaubte Abweichung während der Durchquerung und nicht die Länge des gefundenen Pfades.
- `accuracyZ` – Höhentoleranz: abs (tatsächliches Z – erforderliches Z), begrenzt durch 0..255. Null erfordert eine genaue Höhe; 255 deaktiviert im Wesentlichen die Z-Grenze. Für MoveXY ist das Ziel-Z gleich dem Z des Charakters, wenn es beschworen wird; Die Standardtoleranz ist 255.
- `avoidMobiles` – Optionales Flag: true verhindert die Weitergabe der berücksichtigten Zeichen; false erlaubt den Versuch. Ohne Argument wird moveThroughNPC verwendet. Der Server verweigert möglicherweise weiterhin den Zugriff.
- `openDoors` – Optionale Flagge zum Öffnen von Türen unterwegs. Ohne Argument wird moveOpenDoor verwendet; true bietet keinen Zugang zu verschlossenen Türen.
- `stopOnStuck` - true schließt die Bewegung mit 0 ab, wenn sich nach der Planung ca. 1000 ms X/Y/Z nicht geändert haben. Aktive Such- und Neuberechnungsabschnitte setzen diesen Timer zurück; das separate Timeout läuft weiter. Der Standardwert ist false.

<a name="uo-movexy-rückgabewert"></a>
## Rückgabewert

int 1 – am Ende der Prüfung befindet sich der Charakter in der vorgegebenen Toleranz X/Y/Z, auch wenn er bereits vor der Herausforderung dort war. int 0 – ungültige Koordinaten, Startfehler, nicht erreichter Punkt oder ausgelöste Stoppbedingung. Es kommt nicht auf die Anzahl der Schritte oder serial an; Im Falle einer Notfallstornierung wird der Vorgang abgebrochen, anstatt normal zurückzukehren 0.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-movexy-verhalten"></a>
## Verhalten

- Die vollständige A*-Route wird vor dem ersten Schritt in kurzen Abschnitten zwischen Client-Updates erstellt. Bei Optimized=true werden die nächsten 4 Zellen des Pfades überprüft; wenn false der nächste Schritt ist. Hierbei handelt es sich um eine Überprüfung des bereits berechneten Pfades und nicht der Entfernung der gesamten Route und nicht der Umleitungsregler beim Bewegen der Maus.
- Serverausfall DenyWalk oder ein neues Hindernis erfordert eine Neuberechnung von der aktuellen Position nach Abschluss der Schrittwarteschlange. Die Anzahl der Wiederholungen und die Häufigkeit der Neuberechnung sind begrenzt; Kein Weg darf die Bewegung mit 0 beenden.
- Die Route gehört zu der Prozedur, die sie gestartet hat: Ihr Notstopp bricht den verbleibenden automatischen Pfad ab. Wenn die Route bereits durch einen anderen Lauf oder Benutzer ersetzt wurde, hat die Stornierung des vorherigen Eigentümers keine Auswirkungen auf die neue Route. Bereits gesendete Schritte werden nicht zurückgerufen.
- SetBadLocation und SetBadObject werden beim Start der Route als Momentaufnahme der Verbote der aktuellen Laufzeit verwendet. Sie werden bei der internen Neuberechnung gespeichert. Das Ändern oder Löschen von Listen wirkt sich auf die nächste Route aus, anstatt eine bereits laufende Route zu überschreiben.
- UO.LimitMove begrenzt die Zielentfernung: Standard 2000, Null unbegrenzt. Versteckte Grenzen von 4096 Schritten/Knoten oder 10000 Knoten entfallen. Die Arbeit erfolgt in abbrechbaren Abschnitten. GetPathArray berücksichtigt moveThroughNPC als Ausdauerschwelle sowie moveOpenDoor.
- Die Zeit für `timeout` läuft ab Annahme der Anfrage und wird auch bei der Pfadsuche und Neuberechnung weitergezählt. Mit `stopOnStuck: true` setzen veränderte X/Y/Z-Koordinaten oder eine laufende Planung den Stillstandszähler zurück. Bleiben die Koordinaten außerhalb der Planung etwa 1000 ms unverändert, bricht der Befehl seine Bewegung ab und gibt `0` zurück. Nach dem Ende der Bewegung bedeutet `1`, dass die tatsächlichen Koordinaten innerhalb der Zieltoleranzen liegen.
- Das Ergebnis berücksichtigt die lokale Position des Kunden; Eine nachträgliche Serverkorrektur ist weiterhin möglich. Das Ausführen konkurrierender Bewegungsbefehle aus verschiedenen Routinen verändert die Gesamtroute des Charakters.
- Die Einstellungen moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost und moveBetweenTwoCorners wirken sich auf die Leistung aus. Explizites avoidMobiles/openDoors überschreibt die entsprechenden Werte für diesen Aufruf.
- Das Ergebnis 0 gibt keinen Aufschluss über die genaue Ursache. Überprüfen Sie Koordinaten, Verbindung, Ausdauer und Protokoll. Wiederholen Sie die Bewegung nicht endlos ohne UO.Wait und eine Begrenzung der Versuche.
- Die Hauptbrücke zeichnet die Anfragenummer, Spieler-/Pathfinder-/Karteninstanzen und den Kartenindex auf. Eine neue Anfrage, Kontextänderung oder endgültige Ablehnung ergibt 0; Die Prüfung wird nach dem Auslesen der Koordinaten und dem letzten Rückruf wiederholt. Timeout, maxSteps und Callback=0 stoppen nur die gespeicherte Anfrage, keine neue fremde Route. Vorübergehend gesperrt, während die Wiederherstellung noch aktiv ist, der Ballbesitz nicht verloren geht: Das Warten geht weiter. Für externe Legacy-Bridges ohne IApiMovementOwnershipBridge bleibt der bisherige kompatible Mechanismus erhalten.
- Wenn die Route zum angegebenen Punkt noch Schritte enthält und das Ziel noch aussteht, erfasst der Client die Zeit, in der er einen Schritt senden kann. Gelangt während 2 Sekunden in diesem Zustand kein Schritt in die Ausgangswarteschlange, berechnet der Client die Route von der aktuellen Position zum selben Ziel neu. Die Zeit zählt, sobald der Bewegungsrhythmus einen Schritt zulässt und weder eine Pause, eine erneute Synchronisierung, eine Wegsuche, eine ausstehende Bewegungsanfrage noch eine Schrittanimation läuft. Nur eine tatsächliche Serverantwort bestätigt einen gesendeten Schritt oder lehnt ihn ab. Ein eingestelltes `timeout`, das Limit `maxSteps` oder ein manueller Stopp können den Befehl früher beenden. Bei `UO.MoveXY` können auch ein `stepCallback` mit Rückgabewert `0` oder ein aktiviertes `stopOnStuck` den Befehl früher beenden.
- Der allgemeine Pathfinder speichert bis zu 8 temporäre X/Y/Z-Richtungsverbote für 2000 ms, nur bei abgelehnter Bewegung der entsprechenden aktiven Anfrage. Rotation, unbekannte Reihenfolge, Resynchronisation und Alt-/Fremdanfrage begründen kein solches Verbot. Durch eine neue externe Anfrage und den Verlust des Karten-/Spielerkontexts werden sie gelöscht. Die Suche nach geladener Geometrie versucht, den Übergang zu umgehen; Es geht darum, nicht alle Serverhindernisse zu kennen. Ohne die X/Y/Z des Spielers zu ändern, sind bis zu 8 interne Neuberechnungen mit einer Pause von mindestens 40 ms zulässig. Es gibt keinen vollständigen Weg oder dieses Budget ist erschöpft – die Route endet. Die Koordinatenaufgabe wird dann abgeschlossen, nachdem die übermittelten Schritte verarbeitet wurden. mobile-Follow versucht es aufgrund der Verzögerung möglicherweise erneut.

Der Schritt-Callback in C# wird explizit über RegisterStepCallback(Name, Func<int,int,int,bool>) oder Func<int,int,int,int> registriert. Die x/y/z-Koordinaten werden als int übertragen; false/0 stoppt die Route, true/Zahl ungleich Null fährt fort. Die Registrierung ist in der aktuellen Ausführung gültig und wird damit freigegeben.

<a name="uo-movexy-eigenständige-c-skripte"></a>
## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-movexy-einfaches-beispiel"></a>
### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.MoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movexy-1-genauer-punkt-zu-fuß--direktes-drehbuch"></a>
### 1. Genauer Punkt zu Fuß – direktes Drehbuch

**Parameter und Ablauf:**

- Xdst – zwei Zellen östlich; Ydst ändert sich nicht.
- Optimiert=true, Genauigkeit=0, Betrieb=false. Der Aufruf gibt das Ergebnis zurück, wenn er abgeschlossen ist.

```csharp
var ok = UO.MoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexy-2-objekt-anfahren--skriptfunktion"></a>
### 2. Objekt anfahren – Skriptfunktion

**Parameter und Ablauf:**

- Xdst/Ydst werden vom ausgewählten Objekt gelesen; Es muss ein Objekt der Welt sein, kein Objekt innerhalb des Containers.
- Genauigkeit=1 ermöglicht es Ihnen, näher heranzukommen; Laufen=true. Höhen sind nicht auf diese Herausforderung beschränkt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var ok = UO.MoveXY(UO.GetX("lasttarget"), UO.GetY("lasttarget"), true, 1, true);
        UO.Print("Approach result: " + Convert.ToString(ok));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexy-3-vorübergehend-festgelegte-mindestausdauer--szenarioklasse"></a>
### 3. Vorübergehend festgelegte Mindestausdauer – Szenarioklasse

**Parameter und Ablauf:**

- Ersetzen Sie das Ziel 1445/1690 durch Ihr eigenes. Der Ausdauerschwellenwert wird durch eine separate Einstellung festgelegt, nicht durch den sechsten MoveXY-Parameter.
- Nach einer normalen Rückgabe wird der ursprüngliche Wert wiederhergestellt. Bei einem Abbruch werden keine weiteren Zeilen ausgeführt.

<a name="uo-movexy-standardfahrgeschwindigkeit"></a>
## Standardfahrgeschwindigkeit

Mindestschrittintervall: Gehen – Gehen 400 ms, Laufen 200 ms; Reiten - Gehen 200 ms, Laufen 100 ms.

Hierbei handelt es sich um Standard-Client-Limits und nicht um automatisch definierte Einstellungen für Ihren Shard. Servergeschwindigkeit und Flugmodi werden separat gezählt. Skript-Timer können die Bewegung verlangsamen, verringern diese Grenzwerte jedoch nicht.

Schritte, Routen, Follow, Maus-/Tastensteuerung und Karte nutzen die gemeinsame Warteschlange des Charakters. Durch das Ersetzen der Route, das Abbiegen oder das Anpassen der Position durch den Server wird die verbleibende Pause nach der Schrittanforderung nicht aufgehoben. Nach der Verzögerung gibt es keinen schnellen Burst, um die verlorenen Frames auszugleichen. Das Warten auf eine Bestätigung, Hindernisse und schlechte Kommunikation können die Bewegung verlangsamen.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        var previous = UO.moveCheckStamina();
        UO.moveCheckStamina(15);
        var ok = UO.MoveXY(1445, 1690, true, 0, false);
        UO.moveCheckStamina(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

<a name="uo-movexy-stamina-timeout-example"></a>
### Beispiel mit Ausdauerprüfung und Zeitlimit

```csharp
using (global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(
    "AfterStep", (int x, int y, int z) => UO.Stamina() > 10))
{
    int arrived = UO.MoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, "AfterStep", 5000);
    UO.Print("MoveXY: " + Convert.ToString(arrived));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movexy-implementierung-des-befehls"></a>
## Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-movexy-uomovexyxdst-ydst-optimized-accuracy-running--uomovexyanyanyanyanyany"></a>
### `UO.MoveXY(xdst, ydst, optimized, accuracy, running)` — `UO.MoveXY(Any,Any,Any,Any,Any)`

**Parameter:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any), `running` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-1#helper-1d551c3e6f81d380).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::MoveTo`](DE-Runtime-Helpers-1#helper-199391bf84b8bf39): `MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0, 255, Arg(2) != 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "movexy":

                    return new InjectionValue(MoveTo(Arg(0), Arg(1), bridge.GetZ(bridge.Self), Arg(3), Arg(4) != 0, 255, Arg(2) != 0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-movexyz"></a>
