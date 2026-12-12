# UO.MoveXYZ

[Interne Funktionen und Quellcode](DE-Runtime-Movement-Internals#script-move)

[Українська](UO-Topic-movement#uo-movexyz) · [Русский](RU-UO-Topic-movement#uo-movexyz) · [English](EN-UO-Topic-movement#uo-movexyz) · [Deutsch](DE-UO-Topic-movement#uo-movexyz) · [Français](FR-UO-Topic-movement#uo-movexyz) · [Italiano](IT-UO-Topic-movement#uo-movexyz) · [Español](ES-UO-Topic-movement#uo-movexyz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexyz) · [日本語](JA-UO-Topic-movement#uo-movexyz) · [한국어](KO-UO-Topic-movement#uo-movexyz)

<a name="uo-movexyz-c-signaturen"></a>
## C#-Signaturen

```csharp
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles);
int UO.MoveXYZ(object? x, object? y, object? z, object? accuracyXY, object? accuracyZ, object? running, object? timeout, object? maxSteps, object? avoidMobiles, object? openDoors);
```

Verschiebt den Charakter an einen Punkt in der Welt mit separaten horizontalen und vertikalen Toleranzen.

<a name="uo-movexyz-parameter"></a>
## Parameter

- `x` – Erforderlicher int: die Welt-X-Koordinate des Ziels, 0..65535, auf der aktuellen Karte. Nicht die Gumpkoordinate.
- `y` – Erforderlicher int: die Welt-Y-Koordinate des Ziels, 0..65535, auf der aktuellen Karte.
- `z` – Erforderlicher int: Zielwelthöhe -128..127. Dies ist die Oberflächenhöhe, nicht die Stockwerksnummer.
- `accuracyXY` – Erforderlicher int. Toleranz für X und Y in Zellen: Beide Abweichungen müssen hineinpassen. Der Wert ist auf den Bereich 0..20 begrenzt; 0 erfordert präzises X/Y.
- `accuracyZ` – Erforderlicher int. Höhentoleranz: abs (tatsächliches Z – erforderliches Z), begrenzt durch 0..255. Null erfordert eine genaue Höhe; 255 deaktiviert praktisch die Z-Grenze.
- `running` – Obligatorisches boolesches Flag. true/1 – Anforderung ausführen, false/0 – Schritt. Es bestehen weiterhin Verzögerungen bei der Serverbewegung. Es ist kein Geschwindigkeitsmultiplikator.
- `timeout` – Optionales Wartelimit in Millisekunden; ein fehlendes Argument, 0 und ein negativer Wert weisen auf das Fehlen dieser zusätzlichen Grenze hin. Der Countdown beginnt, nachdem die Route zur Ausführung angenommen wurde; Dies stellt keine feste Begrenzung der Dauer des gesamten Anrufs sowie der Routenvorbereitung dar.
- `maxSteps` – Optionaler Grenzwert der beobachteten Positionsänderungen, nicht der Netzwerkpakete. 0/negativ/abwesend – ohne diese Begrenzung. Zwischen den Umfragen können mehrere Schritte liegen, daher handelt es sich hierbei nicht um einen genauen Zellenzähler.
- `avoidMobiles` – Optionales Flag: true verhindert die Weitergabe der berücksichtigten Zeichen; false erlaubt den Versuch. Ohne Argument wird moveThroughNPC verwendet. Der Server verweigert möglicherweise weiterhin den Zugriff.
- `openDoors` – Optionale Flagge zum Öffnen von Türen unterwegs. Ohne Argument wird moveOpenDoor verwendet; true bietet keinen Zugang zu verschlossenen Türen.

<a name="uo-movexyz-rückgabewert"></a>
## Rückgabewert

int 1 – am Ende der Prüfung befindet sich der Charakter in der vorgegebenen Toleranz X/Y/Z, auch wenn er bereits vor der Herausforderung dort war. int 0 – ungültige Koordinaten, Startfehler, nicht erreichter Punkt oder ausgelöste Stoppbedingung. Es kommt nicht auf die Anzahl der Schritte oder serial an; Im Falle einer Notfallstornierung wird der Vorgang abgebrochen, anstatt normal zurückzukehren 0.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-movexyz-verhalten"></a>
## Verhalten

- So funktioniert es, Schritt 1: prüft Koordinaten, konfigurierte Verbindung und Ausdauerbedingungen. Wenn sich das Zeichen bereits innerhalb von accuracyXY und accuracyZ befindet, wird sofort 1 ohne neue Route zurückgegeben.
- Schritt 2: Erstellt eine Route auf der aktuellen Karte unter Berücksichtigung der Oberflächenhöhe, Hindernisse und ausgewählter Durchgangsbedingungen. Der optimierte Modus wird hier im Befehl aktiviert; Es ist nicht erforderlich, einen solchen Parameter an MoveXYZ zu übergeben.
- Schritt 3: Beginnt mit dem Gehen oder Laufen entlang der Route und wartet auf das Ergebnis im aktuellen Vorgang. Die Zeile nach dem Aufruf wird nach Abschluss ausgeführt. Die Client-Schnittstelle funktioniert weiterhin.
- Schritt 4: Wenn ein Schritt fehlschlägt oder ein neues Hindernis auftritt, kann der Client die Route von der aktuellen Position aus neu berechnen. Die Versuche sind begrenzt. Wenn eine Zeitüberschreitung auftritt oder die Grenze der beobachtbaren Bewegungen über das Ziel hinaus erreicht wird, stoppt die Bewegung mit 0.
- Schritt 5: Nachdem die Bewegung beendet ist, wird das tatsächliche X/Y/Z des Kunden mit dem Ziel verglichen. Sowohl abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY als auch abs(Z-z)<=accuracyZ sind erforderlich. Beispielsweise sind für das Ziel 1279/540/20 mit den Toleranzen 1 und 2 X=1278..1280, Y=539..541 geeignet, Z=18..22.
- Die Minimalform enthält sechs Argumente: UO.MoveXYZ(1279,540,20,1,2,true). Weitere Argumente werden rechts im Bestell-Timeout hinzugefügt, maxSteps, avoidMobiles, openDoors. Um openDoors anzugeben, müssen auch die vorherigen Positionen übergeben werden; Leerzeichen zwischen Kommas werden nicht unterstützt.
- Die Route gehört zu der Prozedur, die sie gestartet hat: Ihr Notstopp bricht den verbleibenden automatischen Pfad ab. Wenn die Route bereits durch einen anderen Lauf oder Benutzer ersetzt wurde, hat die Stornierung des vorherigen Eigentümers keine Auswirkungen auf die neue Route. Bereits gesendete Schritte werden nicht zurückgerufen.
- SetBadLocation und SetBadObject werden beim Start der Route als Momentaufnahme der Verbote der aktuellen Laufzeit verwendet. Sie werden bei der internen Neuberechnung gespeichert. Das Ändern oder Löschen von Listen wirkt sich auf die nächste Route aus, anstatt eine bereits laufende Route zu überschreiben.
- UO.LimitMove begrenzt die Zielentfernung: Standard 2000, Null unbegrenzt. Versteckte Grenzen von 4096 Schritten/Knoten oder 10000 Knoten entfallen. Die Arbeit erfolgt in abbrechbaren Abschnitten. GetPathArray berücksichtigt moveThroughNPC als Ausdauerschwelle sowie moveOpenDoor.
- Die Zeitüberschreitung wird gezählt, nachdem die Anfrage angenommen wurde, und umfasst nachfolgende Teile der Suche und Neuberechnung. Das abschließende 1/0 überprüft die tatsächlichen Koordinaten, nicht nur die Bereitschaft des Pfades.
- Das Ergebnis berücksichtigt die lokale Position des Kunden; Eine nachträgliche Serverkorrektur ist weiterhin möglich. Das Ausführen konkurrierender Bewegungsbefehle aus verschiedenen Routinen verändert die Gesamtroute des Charakters.
- Die Einstellungen moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost und moveBetweenTwoCorners wirken sich auf die Leistung aus. Explizites avoidMobiles/openDoors überschreibt die entsprechenden Werte für diesen Aufruf.
- Das Ergebnis 0 gibt keinen Aufschluss über die genaue Ursache. Überprüfen Sie Koordinaten, Verbindung, Ausdauer und Protokoll. Wiederholen Sie die Bewegung nicht endlos ohne UO.Wait und eine Begrenzung der Versuche.
- Die Hauptbrücke zeichnet die Anfragenummer, Spieler-/Pathfinder-/Karteninstanzen und den Kartenindex auf. Eine neue Anfrage, Kontextänderung oder endgültige Ablehnung ergibt 0; Die Prüfung wird nach dem Auslesen der Koordinaten wiederholt. Timeout und maxSteps stoppen nur die gespeicherte Anfrage, keine neue fremde Route. Vorübergehend gesperrt, während die Wiederherstellung noch aktiv ist, der Ballbesitz nicht verloren geht: Das Warten geht weiter. Für externe Legacy-Bridges ohne IApiMovementOwnershipBridge bleibt der bisherige kompatible Mechanismus erhalten.
- Wenn die Route zum angegebenen Punkt noch Schritte enthält und das Ziel noch aussteht, erfasst der Client die Zeit, in der er einen Schritt senden kann. Gelangt während 2 Sekunden in diesem Zustand kein Schritt in die Ausgangswarteschlange, berechnet der Client die Route von der aktuellen Position zum selben Ziel neu. Die Zeit zählt, sobald der Bewegungsrhythmus einen Schritt zulässt und weder eine Pause, eine erneute Synchronisierung, eine Wegsuche, eine ausstehende Bewegungsanfrage noch eine Schrittanimation läuft. Nur eine tatsächliche Serverantwort bestätigt einen gesendeten Schritt oder lehnt ihn ab. Ein eingestelltes `timeout`, das Limit `maxSteps` oder ein manueller Stopp können den Befehl früher beenden.
- Der allgemeine Pathfinder speichert bis zu 8 temporäre X/Y/Z-Richtungsverbote für 2000 ms, nur bei abgelehnter Bewegung der entsprechenden aktiven Anfrage. Rotation, unbekannte Reihenfolge, Resynchronisation und Alt-/Fremdanfrage begründen kein solches Verbot. Durch eine neue externe Anfrage und den Verlust des Karten-/Spielerkontexts werden sie gelöscht. Die Suche nach geladener Geometrie versucht, den Übergang zu umgehen; Es geht darum, nicht alle Serverhindernisse zu kennen. Ohne die X/Y/Z des Spielers zu ändern, sind bis zu 8 interne Neuberechnungen mit einer Pause von mindestens 40 ms zulässig. Es gibt keinen vollständigen Weg oder dieses Budget ist erschöpft – die Route endet. Die Koordinatenaufgabe wird dann abgeschlossen, nachdem die übermittelten Schritte verarbeitet wurden. mobile-Follow versucht es aufgrund der Verzögerung möglicherweise erneut.

<a name="uo-movexyz-eigenständige-c-skripte"></a>
## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-movexyz-einfaches-beispiel"></a>
### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print("MoveXYZ: " + Convert.ToString(result));
```

<a name="uo-movexyz-1-nachbarzelle-auf-gleicher-höhe--direktschrift"></a>
### 1. Nachbarzelle auf gleicher Höhe – Direktschrift

**Parameter und Ablauf:**

- x/y/z ist der Zielpunkt. accuracyXY=0 und accuracyZ=0 erfordern eine genaue Position.
- running=false – Gehen. Wenn die angrenzende Fläche eine andere Höhe hat, kann das Ergebnis 0 sein.

```csharp
var ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexyz-2-einen-punkt-in-der-gewünschten-höhe-anfahren-und-das-ergebnis-überprüfen--skriptfunktion"></a>
### 2. Einen Punkt in der gewünschten Höhe anfahren und das Ergebnis überprüfen – Skriptfunktion

**Parameter und Ablauf:**

- Vorbereitung: Der Charakter muss im Spiel sein und der Punkt muss auf der aktuellen Karte vorhanden sein. 1279/540/20 sind Trainingskoordinaten: Ersetzen Sie sie durch Ihren verfügbaren Punkt, einschließlich der tatsächlichen Höhe der Oberfläche.
- 1. destinationX=1279 ist das erste Argument, die X-Weltkoordinate des Ziels.
- 2. destinationY=540 ist das zweite Argument, die Y-Weltkoordinate des Ziels.
- 3. destinationZ=20 – drittes Argument, Höhe. Das Team muss einen Durchgang oder eine Treppe finden; Der Wert 20 allein überträgt sich nicht auf den Boden.
- 4. Mit accuracyXY=1 können Sie innerhalb einer Zelle entlang jeder horizontalen Koordinate enden. Auch die diagonal angrenzende Zelle ist geeignet.
- 5. accuracyZ=2 ermöglicht Höhen von 18 bis einschließlich 22. Ein X/Y-Match auf einer anderen Etage reicht für den Erfolg nicht aus.
- 6. running=true Anfragen werden ausgeführt. Ersetzen Sie zum Gehen „true“ durch „false“.
- 7. timeout=8000 begrenzt die Wartezeit nach dem Start der Route auf acht Sekunden. Nach dieser Zeit, während die Bewegung noch läuft, stoppt der Befehl sie und gibt 0 zurück.
- 8. maxSteps=100 begrenzt die Anzahl der beobachteten Positionsänderungen. Dies ist nicht die genaue Anzahl der durchquerten Quadrate; Zwischen den Umfragen können mehrere Schritte erfolgen.
- 9. avoidMobiles=true verbietet das Durchlaufen der bei der Routenberechnung berücksichtigten Zeichen.
- 10. openDoors=true ermöglicht Versuche, unterwegs Türen zu öffnen. Dieses Flag umgeht weder eine verschlossene Tür noch Serverbeschränkungen.
- Der erreichte Teilnehmer erhält nach Gesprächsende int 1 oder 0. wenn erreicht == 1 führt den Erfolgszweig aus; else behandelt das Scheitern des Ziels, ohne den Befehl endlos zu wiederholen.
- In der letzten Zeile werden die aktuellen X/Y/Z-Werte zur Überprüfung ausgedruckt. Wenn die Prozedur abbricht, werden keine weiteren Zeilen, einschließlich dieser Ausgabe, ausgeführt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destinationX = 1279;
    var destinationY = 540;
    var destinationZ = 20;
    var accuracyXY = 1;
    var accuracyZ = 2;
    dynamic running = true;
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(destinationX, destinationY, destinationZ, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    if (Truth(reached == 1))
    {
        UO.Print("Destination reached");
    }
    else
    {
        UO.Print("Destination not reached; check the path and limits");
    }

    UO.Print("Position: " + Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()) + "," + Convert.ToString(UO.GetZ()));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexyz-3-laufen-mit-limits-und-türöffnungsverbot--szenarioklasse"></a>
### 3. Laufen mit Limits und Türöffnungsverbot – Szenarioklasse

**Parameter und Ablauf:**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=true.
- Timeout=5000, maxSteps=60 der beobachteten Bewegungen, avoidMobiles=true und openDoors=false.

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
        var ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, true, 5000, 60, true, false);
        UO.Print("Result: " + Convert.ToString(ok));
        return null;
    }
}
```

<a name="uo-movexyz-4-vorgefertigte-funktion-mit-kommentaren-im-skript--direktes-skript"></a>
### 4. Vorgefertigte Funktion mit Kommentaren im Skript – direktes Skript

**Parameter und Ablauf:**

- Zeilen mit # sind C#-Kommentare: Sie werden beim Kopieren gespeichert und nicht ausgeführt. Das Beispiel enthält beide notwendigen Teile: die Funktion GoToPoint und die ausführbare Prozedur Main.
- Alle sechs Parameter GoToPoint werden ohne Änderung an MoveXYZ übergeben. Innerhalb der Funktion werden vier zusätzliche Parameter angegeben: 8000 ms, 100 beobachtete Positionsänderungen, Zeichendurchquerung und Türöffnung.
- Zweckmäßig 1279/540/20 mit Toleranzen 1/2 fit X=1278..1280, Y=539..541, Z=18..22. Ein Punkt auf einer anderen Höhe draußen 18..22 gilt als nicht erreicht.
- Dies ist ein Wrapper um den eigentlichen Befehl und keine zweite Implementierung der Pfadfindung im Skript. Es ruft kein zusätzliches GetPathArray auf und löst keine endlosen Wiederholungsversuche aus. Wenn dies nicht erreicht wird, erhält die aufrufende Prozedur 0 und wählt die weitere Aktion aus.

<a name="uo-movexyz-standardfahrgeschwindigkeit"></a>
## Standardfahrgeschwindigkeit

Mindestschrittintervall: Gehen – Gehen 400 ms, Laufen 200 ms; Reiten - Gehen 200 ms, Laufen 100 ms.

Hierbei handelt es sich um Standard-Client-Limits und nicht um automatisch definierte Einstellungen für Ihren Shard. Servergeschwindigkeit und Flugmodi werden separat gezählt. Skript-Timer können die Bewegung verlangsamen, verringern diese Grenzwerte jedoch nicht.

Schritte, Routen, Follow, Maus-/Tastensteuerung und Karte nutzen die gemeinsame Warteschlange des Charakters. Durch das Ersetzen der Route, das Abbiegen oder das Anpassen der Position durch den Server wird die verbleibende Pause nach der Schrittanforderung nicht aufgehoben. Nach der Verzögerung gibt es keinen schnellen Burst, um die verlorenen Frames auszugleichen. Das Warten auf eine Bestätigung, Hindernisse und schlechte Kommunikation können die Bewegung verlangsamen.

```csharp
var reached = GoToPoint(1279, 540, 20, 1, 2, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic z, dynamic accuracyXY, dynamic accuracyZ, dynamic running)
{
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-movexyz-implementierung-des-befehls"></a>
## Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running--uomovexyzanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](DE-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout--uomovexyzanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](DE-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps--uomovexyzanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](DE-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles--uomovexyzanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](DE-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<a name="uo-movexyz-uomovexyzx-y-z-accuracyxy-accuracyz-running-timeout-maxsteps-avoidmobiles-opendoors--uomovexyzanyanyanyanyanyanyanyanyanyany"></a>
### `UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors)` — `UO.MoveXYZ(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `z` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `running` (Any), `timeout` (Any), `maxSteps` (Any), `avoidMobiles` (Any), `openDoors` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveXYZ]`](Runtime-Helpers-B.md#helper-bb7dda23b47abaf0).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveXYZ`](DE-Runtime-Helpers-B#helper-b40f5eed552902c1): `CompactMoveXYZ(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveXYZ(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moverstop"></a>
