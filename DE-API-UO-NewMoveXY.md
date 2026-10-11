[Українська](API-UO-NewMoveXY) · [Русский](RU-API-UO-NewMoveXY) · [English](EN-API-UO-NewMoveXY) · [Deutsch](DE-API-UO-NewMoveXY) · [Français](FR-API-UO-NewMoveXY) · [Italiano](IT-API-UO-NewMoveXY) · [Español](ES-API-UO-NewMoveXY) · [繁體中文](ZH-TW-API-UO-NewMoveXY) · [日本語](JA-API-UO-NewMoveXY) · [한국어](KO-API-UO-NewMoveXY)

# UO.NewMoveXY

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
```

Bewegt die Figur nach X/Y, wartet auf das Ende und prüft die Zielerreichung; unterstützt zusätzliche Einschränkungen und Rückrufe.

## Parameter

- `Xdst` – Weltkoordinate X des Ziels, 0..65535. Dies ist nicht serial oder eine Position innerhalb eines Gumps.
- `x` – Weltkoordinate X des Ziels, 0..65535. Dies ist nicht serial oder eine Position innerhalb eines Gumps.
- `Ydst` – Welt-Y-Koordinate des Ziels, 0..65535.
- `y` – Welt-Y-Koordinate des Ziels, 0..65535.
- `Optimized` - true – normaler Such- und Überprüfungsmodus für den Weg vorwärts; false – reduzierte Heuristik und Überprüfung des nächsten Schritts. false deaktiviert die Hindernisvermeidung nicht.
- `Accuracy` – Toleranz für X und Y in Zellen: Beide Abweichungen müssen hineinpassen. Der Wert ist auf den Bereich 0..20 begrenzt; 0 erfordert präzises X/Y.
- `Running` – true/1 – Anforderung ausführen, false/0 – Schritt. Es bestehen weiterhin Verzögerungen bei der Serverbewegung. Es ist kein Geschwindigkeitsmultiplikator.
- `timeout` – Optionales Wartelimit in Millisekunden; ein fehlendes Argument, 0 und ein negativer Wert weisen auf das Fehlen dieser zusätzlichen Grenze hin.
- `maxSteps` – Optionaler Grenzwert der beobachteten Positionsänderungen, nicht der Netzwerkpakete. 0/negativ/abwesend – ohne diese Begrenzung. Zwischen den Umfragen können mehrere Schritte liegen, daher handelt es sich hierbei nicht um einen genauen Zellenzähler.
- `maxDistance` – Optionale Begrenzung der anfänglichen Entfernung max(abs(dx),abs(dy)) zum Ziel. 0/Abwesenheit deaktiviert es. Dies ist nicht die erlaubte Abweichung während der Durchquerung und nicht die Länge des gefundenen Pfades.
- `AccuracyZ` – Höhentoleranz: abs (tatsächliches Z – erforderliches Z), begrenzt durch 0..255. Null erfordert eine genaue Höhe; 255 deaktiviert im Wesentlichen die Z-Grenze. Für NewMoveXY ist das Ziel-Z gleich dem Z des Charakters, wenn es beschworen wird; Die Standardtoleranz ist 255.
- `avoidMobiles` – Optionales Flag: true verhindert die Weitergabe der berücksichtigten Zeichen; false erlaubt den Versuch. Ohne Argument wird moveThroughNPC verwendet. Der Server verweigert möglicherweise weiterhin den Zugriff.
- `openDoors` – Optionale Flagge zum Öffnen von Türen unterwegs. Ohne Argument wird moveOpenDoor verwendet; true bietet keinen Zugang zu verschlossenen Türen.
- `stopOnStuck` - true schließt die Bewegung mit 0 ab, wenn sich nach der Planung ca. 1000 ms X/Y/Z nicht geändert haben. Aktive Such- und Neuberechnungsabschnitte setzen diesen Timer zurück; das separate Timeout läuft weiter. Der Standardwert ist false.

## Rückgabewert

int 1 – am Ende der Prüfung befindet sich der Charakter in der vorgegebenen Toleranz X/Y/Z, auch wenn er bereits vor der Herausforderung dort war. int 0 – ungültige Koordinaten, Startfehler, nicht erreichter Punkt oder ausgelöste Stoppbedingung. Es kommt nicht auf die Anzahl der Schritte oder serial an; Im Falle einer Notfallstornierung wird der Vorgang abgebrochen, anstatt normal zurückzukehren 0.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

## Verhalten

- Die vollständige A*-Route wird vor dem ersten Schritt in kurzen Abschnitten zwischen Client-Updates erstellt. Bei Optimized=true werden die nächsten 4 Zellen des Pfades überprüft; wenn false der nächste Schritt ist. Hierbei handelt es sich um eine Überprüfung des bereits berechneten Pfades und nicht der Entfernung der gesamten Route und nicht der Umleitungsregler beim Bewegen der Maus.
- Serverausfall DenyWalk oder ein neues Hindernis erfordert eine Neuberechnung von der aktuellen Position nach Abschluss der Schrittwarteschlange. Die Anzahl der Wiederholungen und die Häufigkeit der Neuberechnung sind begrenzt; Kein Weg darf die Bewegung mit 0 beenden.
- Die Route gehört zu der Prozedur, die sie gestartet hat: Ihr Notstopp bricht den verbleibenden automatischen Pfad ab. Wenn die Route bereits durch einen anderen Lauf oder Benutzer ersetzt wurde, hat die Stornierung des vorherigen Eigentümers keine Auswirkungen auf die neue Route. Bereits gesendete Schritte werden nicht zurückgerufen.
- SetBadLocation und SetBadObject werden beim Start der Route als Momentaufnahme der Verbote der aktuellen Laufzeit verwendet. Sie werden bei der internen Neuberechnung gespeichert. Das Ändern oder Löschen von Listen wirkt sich auf die nächste Route aus, anstatt eine bereits laufende Route zu überschreiben.
- Nach Annahme der Anfrage wartet der Aufruf auf den Skript-Thread. Die anfängliche Suche und Neuberechnung werden für den Spielstream in Blöcken durchgeführt: maximal 32 Knotenerweiterung und ein weiches Budget von etwa 1 ms pro Block. Eine aufwändige Zellenkontrolle oder Kartenlesung kann dieses Budget sprengen. Zwischen den einzelnen Abschnitten führt der Client weiterhin Aktualisierungen durch. Das Gesamtsuchlimit beträgt weiterhin 10000 Knoten.
- Die Zeitüberschreitung wird gezählt, nachdem die Anfrage angenommen wurde, und umfasst nachfolgende Teile der Suche und Neuberechnung. stopOnStuck betrachtet eine laufende Suche nicht als steckengebliebenes Zeichen; Nach Abschluss der Planung werden keine Positionsänderungen mehr berücksichtigt. Das abschließende 1/0 überprüft die tatsächlichen Koordinaten, nicht nur die Bereitschaft des Pfades.
- Das Ergebnis berücksichtigt die lokale Position des Kunden; Eine nachträgliche Serverkorrektur ist weiterhin möglich. Das Ausführen konkurrierender Bewegungsbefehle aus verschiedenen Routinen verändert die Gesamtroute des Charakters.
- Die Einstellungen moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost und moveBetweenTwoCorners wirken sich auf die Leistung aus. Explizites avoidMobiles/openDoors überschreibt die entsprechenden Werte für diesen Aufruf.
- Das Ergebnis 0 gibt keinen Aufschluss über die genaue Ursache. Überprüfen Sie Koordinaten, Verbindung, Ausdauer und Protokoll. Wiederholen Sie die Bewegung nicht endlos ohne UO.Wait und eine Begrenzung der Versuche.
- Die Hauptbrücke zeichnet die Anfragenummer, Spieler-/Pathfinder-/Karteninstanzen und den Kartenindex auf. Eine neue Anfrage, Kontextänderung oder endgültige Ablehnung ergibt 0; Die Prüfung wird nach dem Auslesen der Koordinaten und dem letzten Rückruf wiederholt. Timeout, maxSteps und Callback=0 stoppen nur die gespeicherte Anfrage, keine neue fremde Route. Vorübergehend gesperrt, während die Wiederherstellung noch aktiv ist, der Ballbesitz nicht verloren geht: Das Warten geht weiter. Für externe Legacy-Bridges ohne IApiMovementOwnershipBridge bleibt der bisherige kompatible Mechanismus erhalten.
- Der allgemeine Pathfinder speichert bis zu 8 temporäre X/Y/Z-Richtungsverbote für 2000 ms, nur bei abgelehnter Bewegung der entsprechenden aktiven Anfrage. Rotation, unbekannte Reihenfolge, Resynchronisation und Alt-/Fremdanfrage begründen kein solches Verbot. Durch eine neue externe Anfrage und den Verlust des Karten-/Spielerkontexts werden sie gelöscht. Die Suche nach geladener Geometrie versucht, den Übergang zu umgehen; Es geht darum, nicht alle Serverhindernisse zu kennen. Ohne die X/Y/Z des Spielers zu ändern, sind bis zu 8 interne Neuberechnungen mit einer Pause von mindestens 40 ms zulässig. Es gibt keinen vollständigen Weg oder dieses Budget ist erschöpft – die Route endet. Die Koordinatenaufgabe wird dann abgeschlossen, nachdem die übermittelten Schritte verarbeitet wurden. mobile-Follow versucht es aufgrund der Verzögerung möglicherweise erneut.

Der Schritt-Callback in C# wird explizit über RegisterStepCallback(Name, Func<int,int,int,bool>) oder Func<int,int,int,int> registriert. Die x/y/z-Koordinaten werden als int übertragen; false/0 stoppt die Route, true/Zahl ungleich Null fährt fort. Die Registrierung ist in der aktuellen Ausführung gültig und wird damit freigegeben.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Erreichen Sie den nächsten Punkt und überprüfen Sie das Ergebnis – direktes Skript

**Parameter und Ablauf:**

- x/y – Weltziel; Optimized=true, Accuracy=0 erfordern präzises X/Y, Running=false spezifiziert Gehen.
- ok – int 1 oder 0, nicht die Anzahl der übergebenen Zellen. Das Ziel muss auf der aktuellen Karte verfügbar sein.

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var ok = UO.NewMoveXY(x, y, true, 0, false);
if (Truth(ok))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Laufen mit Zeit- und Distanzlimit – Skriptfunktion

**Parameter und Ablauf:**

- 1445/1690 – Beispiel eines Ziels; Genauigkeit=1 ermöglicht das Parken in der Nähe. Laufen=true. StepCallback=0 deaktiviert den Rückruf.
- timeout=5000 ms; maxSteps=100 beobachtete Bewegungen; maxDistance=30 wird vom Ursprung aus überprüft.
- AccuracyZ=255 erfordert keinen Boden; avoidMobiles=true, openDoors=true, stopOnStuck=true umfassen diese Bedingungen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NewMoveXY(1445, 1690, true, 1, true, 0, 5000, 100, 30, 255, true, true, true);
    UO.Print("Move result: " + Convert.ToString(ok));
    return null;
}
```

### 3. Testen Sie die Ausdauer im Rückruf – Skriptklasse

**Parameter und Ablauf:**

- StepCallback="AfterStep" erhält drei Koordinaten. Die RegisterStepCallback-Registrierung ordnet den Namen dem bool-Delegierten zu. Wenn Stamina <= 10, kehrt es zu false zurück und stoppt die Bewegung; true setzt die Route fort.
- timeout=5000 ms begrenzt die Wartezeit. Der Rückruf wird aufgerufen, nachdem eine Änderung festgestellt wurde, und ist nicht für jeden Netzwerkschritt garantiert. Machen Sie keine lange Wartezeit oder eine neue Route.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        var stepRegistration = RegisterStepCallback("AfterStep", AfterStep);
        var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, "AfterStep", 5000);
        UO.Print("Move result: " + Convert.ToString(ok));
        return null;
    }

    bool AfterStep(int x, int y, int z)
    {
        UO.Print("Position: " + Convert.ToString(x) + "," + Convert.ToString(y) + "," + Convert.ToString(z));
        return UO.Stamina() > 10;
    }

    private IDisposable RegisterStepCallback(string name, Func<int, int, int, bool> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
    private IDisposable RegisterStepCallback(string name, Func<int, int, int, int> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
}
```

### 4. GoToPoint: vollständiger Hilfsfunktionscode und Haupt-Direktskript

**Parameter und Ablauf:**

- GoToPoint ist nur für dieses Beispiel eine Hilfsfunktion. Seine vier Parameter x/y/accuracy/running werden oberhalb der Funktionsdeklaration beschrieben; Der gesamte Funktionskörper befindet sich im selben kopierten Block.
- Main wertet das Ziel aus und ruft GoToPoint auf. Es fügt Optimized=true, Callback=0, Timeout=8000 und maxSteps=100 hinzu, ruft NewMoveXY einmal auf und übergibt das zurückgegebene int zurück an Main.
- NewMoveXY ist ein integrierter Client-Befehl. Seine A*-Suche, die Durchgängigkeitsprüfung und die Verarbeitung von Serverschritten werden im Client implementiert und nicht in zusätzlichen versteckten Prozeduren dieses Skripts.
- In diesem Beispiel ist der Rückruf deaktiviert. Wenn ein anderes Beispiel einen Callback-Namen angibt oder eine zusätzliche Skriptfunktion aufruft, muss auch deren Definition vollständig angegeben werden.
- In C# prüfen, ob (erreicht != 0); Ein numerisches Ergebnis von 0 weist auf einen Fehler hin. Ein direkter Vergleich von int mit bool ist nicht akzeptabel. Bei einem Notfallabbruch wird die Ausführung unterbrochen und es ist nicht erforderlich, false zurückzugeben.

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var reached = GoToPoint(x, y, 0, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic accuracy, dynamic running)
{
    dynamic optimized = true;
    var callback = 0;
    var timeout = 8000;
    var maxSteps = 100;
    var reached = UO.NewMoveXY(x, y, optimized, accuracy, running, callback, timeout, maxSteps);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
