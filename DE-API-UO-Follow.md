[Українська](API-UO-Follow) · [Русский](RU-API-UO-Follow) · [English](EN-API-UO-Follow) · [Deutsch](DE-API-UO-Follow) · [Français](FR-API-UO-Follow) · [Italiano](IT-API-UO-Follow) · [Español](ES-API-UO-Follow) · [繁體中文](ZH-TW-API-UO-Follow) · [日本語](JA-API-UO-Follow) · [한국어](KO-API-UO-Follow)

# UO.Follow

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.Follow();
int UO.Follow(object? arg0);
int UO.Follow(object? arg0, object? arg1);
int UO.Follow(object? arg0, object? arg1, object? arg2);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Ermöglicht die Hintergrundverfolgung des geladenen Zeichens/NPC oder die Bewegung zu den Punkten X, Y, Z. Während der Bewegung prüft der Client die übermittelten Stoppbedingungen; Das Skript setzt die Ausführung unmittelbar nach dem Aufruf fort.

## Parameter

- `target` – Zeichenserie/NPC: int, Hexadezimal-/Dezimalzeichenfolge, lasttarget oder Name, der zuvor über AddObject gespeichert wurde. Dabei handelt es sich nicht um graphic/type oder Koordinaten. Sie können weder sich selbst noch einem Objekt folgen. 0 folgt nicht mehr. Ohne Argumente stoppt Follow() es auch; der Anblick erscheint nicht.
- `distance` – X/Y-Toleranz in Zellen: maximal |dx| und |dy|. Für Zeichen int 1..18, Standard 1; Z-Unterschiede bis zu 16 sind akzeptabel. Für den Punkt int 0..18 ist das Argument erforderlich: 0 erfordert exaktes X/Y, 2 ermöglicht das Anhalten innerhalb von zwei Zellen; Z muss genau übereinstimmen. Ein ungültiger Wert ersetzt nicht das bisherige Verhalten.
- `running` – bool-kompatibler Wert: true/1 – Laufen, false/0 – Gehen; Der Standardwert ist true. Geschwindigkeitsbegrenzungen, Ausdauer, Lähmungen und Hindernisse des Servers bleiben bestehen. Das Flag beschleunigt die Serverschritte nicht.
- `stopConditions` – Optionales Array von Stoppbedingungen: viertes Argument für Zeichen, sechstes für Koordinaten. Jedes Element ist ein Array aus genau drei Werten [Feld, Vergleich, Schwellenwert]. Feld und Vergleich sind Zeichenfolgen, Schwellenwert ist int/double; für Fahnen sind true/false (1/0) geeignet. Das Auslösen JEDER Bedingung beendet Follow (OR). Ein leeres Array fügt keine Bedingungen hinzu. Die Anzahl der Elemente ist nicht auf feste 3/5/10-Elemente beschränkt, sondern wird durch den Speicher begrenzt; Große Listen werden in Blöcken überprüft. Zulässige Felder und Einheiten sind unten aufgeführt; Ein unbekanntes Feld, ein unbekannter Operator oder eine ungültige Array-Form verursacht einen Fehler, bevor das frühere Follow ersetzt wird.
- `x` – Nur Formulare mit 5/6-Argumenten: ganzzahlige Weltkoordinaten auf der aktuellen Karte, 0..65535 und innerhalb geladener Kartengrenzen. Dies sind keine Fenster-/Gump-Koordinaten oder serial. Eine Übertragung auf eine andere Karte erfolgt nicht.
- `y` – Nur Formulare mit 5/6-Argumenten: ganzzahlige Weltkoordinaten auf der aktuellen Karte, 0..65535 und innerhalb geladener Kartengrenzen. Dies sind keine Fenster-/Gump-Koordinaten oder serial. Eine Übertragung auf eine andere Karte erfolgt nicht.
- `z` – Nur Formulare mit 5/6-Argumenten: ganzzahlige Welthöhe -128..127. Diese Höhe ist für die Fertigstellung erforderlich. Geben Sie daher den Z-Wert der verfügbaren Oberfläche des gewünschten Bodens an. Es gibt keine separaten „beliebigen Z“-Werte oder eine automatische Höhenauswahl.

## Rückgabewert

int 1 (true) – der folgende Modus wurde vom Client akzeptiert oder eine Stoppanforderung wurde abgeschlossen; int 0 (false) – Es ist kein passender Charakter geladen, der Spieler ist nicht verfügbar/tot, das Ziel ist außer Sichtweite, die Entfernung ist falsch oder der Client unterstützt das Team nicht. Dies ist nicht das Ergebnis der Ankunft, nicht serial und nicht der Anzahl der Schritte. Verwenden Sie in C# if (result != 0) oder if (result == 1); Das Ergebnis ist vom Typ int, nicht bool. Typfehler/unbekannter Objektname können einen Skriptfehler verursachen. Bei Koordinaten bedeutet 0 auch ungültige X/Y/Z oder Toleranz. 1 bedeutet, nur die Hintergrundaufgabe zu akzeptieren; Ankunft und zukünftige Belegung müssen noch bestätigt werden.

## Verhalten

- Genau ein Follow-Modus pro Client: Zeichen oder Koordinaten. Ein erfolgreicher Aufruf ersetzt erneut das Ziel und die Parameter. Eine erfolglose Herausforderung hebt das vorherige Ziel nicht auf. Um einem Charakter zu folgen, muss er sich bereits in der geladenen Mobiles-Liste innerhalb von ClientViewRange befinden; Der Koordinatenpunkt liegt möglicherweise weiter als die Ansicht.
- Wenn die Figur in die Nähe des Ziels gelangt, stoppt das Gehen, der Modus bleibt jedoch aktiviert und setzt die Bewegung fort, wenn sich das Ziel entfernt. In der Nähe des Bezugspunkts wird die Aufgabe abgeschlossen, wenn die X/Y-Toleranz und das exakte Z eingehalten werden. Der Befehl meldet beim Start keine garantierte Erreichbarkeit der Route.
- Follow(), Follow(0), MoverStop(), manuelle Maus-/Pfeilbewegung, eine neue Skriptroute oder Standard-Client-Folgen beenden diesen Modus. TerminateAll/Terminate("all") stoppt es ebenfalls. Wenn Sie ein noch laufendes Eigentümerskript abbrechen, wird es gestoppt Follow.
- Beide Modi enden, wenn sich die Karte oder der Charakter ändert, der Spieler stirbt oder die Verbindung unterbrochen wird. Das Verfolgen des Charakters stoppt außerdem, wenn das Ziel aus dem Speicher/der Ansicht verschwindet. Das spätere Erscheinen eines Ziels löst den Modus nicht automatisch aus: Es ist ein neues Follow erforderlich.
- Das Schließen von IDE beendet den Modus nicht. Bei normaler Beendigung eines laufenden Skripts bleibt Follow aktiviert. Eine Skriptpause ist selbst keine Pause für diesen Clientmodus; Verwenden Sie vor dem Anhalten Follow(0), wenn die Bewegung angehalten werden muss.
- Pathfinder berechnet den Pfad in Blöcken im Spielstream; Eine unvollständige Suche wird nicht erneut gestartet. Für mobile ist die normale Routenaktualisierung auf 500 ms begrenzt. Nach einem Ausfall oder Abbruch einer Route ohne Annäherung betragen die ersten drei Wiederholungsverzögerungen 1000 ms, dann 2000, 4000 und maximal 5000 ms. Der Absprungzähler wird zurückgesetzt, wenn der X/Y/Z Spieler oder das Ziel wechselt; Durch Ändern des Ziels kann die Wartezeit um bis zu 500 ms verkürzt werden. Es gibt keine allgemeine Begrenzung für die Anzahl der Wiederholungen für ein verfügbares mobile-Ziel: Der Modus kann aktiv bleiben, ohne sich zu bewegen, also stellen Sie ihn auf „verstrichen“ oder stoppen Sie ihn explizit. Die Koordinatenaufgabe endet, wenn der Pfad vollständig ausfällt.
- Entfernungs-/Zeitfelder: Entfernung – aktuelle Entfernung zum Ziel in Zellen max(abs(dx),abs(dy)); Höhe – absolute Differenz Z in Welteinheiten; verstrichen – Millisekunden seit der Annahme dieses Follow. Distanz > 12 stoppt, wenn man sich weiter als 12 Zellen bewegt, verstrichen >= 30000 - nach 30 Sekunden. Ein wiederholtes erfolgreiches Follow startet den Countdown erneut.
- Der Zustand deines Charakters: self.hp / self.mana / self.stam – aktuelle Werte; self.hppercent / self.manapercent / self.stampercent – ​​Prozentsätze 0..100 vom entsprechenden Maximum. Unbekanntes Maximum (<=0) bedeutet unbekannten Wert: Die Bedingung für dieses Merkmal wird nicht ausgelöst, anstatt den fiktiven 0 zu erhalten.
- Logische Felder für deinen Charakter: self.poisoned (vergiftet), self.paralyzed (gelähmt), self.hidden (versteckt). Werte 1/0. Im Bedingungsarray Follow folgt die Regel für das Feld „self.paralyzed“ mit dem Operator „=" und dem Wert true nicht mehr, wenn sie paralysiert ist. Dies ist der Stringname des Regelfelds, nicht die C#-Variable self.
- Zielfelder: target.dead – tot mobile, target.hidden – ausgeblendet, target.visible – für den Client sichtbar (nicht CheckLOS), target.hp / target.hppercent – ​​geladen HP/percent. Wenn HP max unbekannt ist, schlägt die HP-Bedingung fehl. Der Server kann die relative Skala HP des Charakters einer anderen Person senden, daher ist hppercent für ihn bequemer.
- Zusätzliche Zielfelder: target.notoriety – Status 0..7 (0 unbekannt, 1 unschuldig, 2 Verbündeter, 3 grau, 4 kriminell, 5 Feind, 6 Mörder, 7 Unverwundbar); Ziel.body – numerischer graphic des Körpers. Es handelt sich hierbei nicht um type-Kleidung. Beispielsweise stoppt target.notoriety != 2 die Verfolgung, wenn der Verbündetenstatus verloren geht.
- Beim Aufruf wird eine Kopie der Bedingungen erfasst, einschließlich numerischer Schwellenwerte. Durch das Ändern des Quellarrays/der Quellvariablen wird der Modus nicht aktualisiert; Wiederholen Sie Follow mit dem neuen Array. Der abgebrochene Modus wird nicht selbst wieder aufgenommen, wenn die Bedingung nicht mehr erfüllt ist.
- Die Bedingungen werden sowohl während der Bewegung als auch dann überprüft, wenn der Charakter bereits in der Nähe des Ziels steht. Eine reguläre Liste von bis zu 64 Elementen wird in einem Spielrahmen überprüft, die nächste Überprüfung erfolgt nicht früher als nach 250 ms. Eine größere Liste – 64 Elemente pro Frame, dann eine Pause 250 ms. Das abgelaufene Feld stoppt möglicherweise später als der Schwellenwert für die Dauer der Prüfung/des Frames: Es handelt sich nicht um einen genauen Timer.
- Bis die erste Prüfung der gesamten Liste abgeschlossen ist, beginnt keine neue Route. Wenn die Bedingung bereits erfüllt ist, gibt Follow 1 für die akzeptierte Anfrage zurück und stoppt dann die Aktualisierung ohne den ersten Schritt. Möglicherweise wurden bereits Pakete mit Schritten aus der vorherigen Bewegung gesendet.
- Durch die neuen Bedingungen werden obligatorische Stoppgründe nicht deaktiviert: Verlust von Ziel/Spieler/Karte/Link, Spielertod, Löschung des Besitzers, Terminate alle und manuelle/sonstige Bewegung. Skriptcode wird im Spielthread nicht ausgeführt; Es werden nur die aufgeführten lokalen Werte überprüft.
- Koordinatenformen: Follow(x,y,z,distance,running) und Follow(x,y,z,distance,running,stopConditions). Die ersten fünf Argumente sind erforderlich. Follow(x,y,z) ist keine Abkürzung für Koordinaten: Die drei Argumente bedeuten immer noch Ziel, Entfernung, Laufen.
- Im Koordinatenmodus bedeutet „Abstand“ in der Bedingung den verbleibenden X/Y-Abstand zum Punkt, die Höhe ist die absolute Differenz von seinem Z-Wert; abgelaufen und alle self.* funktionieren wie gewohnt. Die Felder „target.*“ sind ungültig: Der Punkt hat keinen HP, Körper oder Status. Der Versuch, sie zu übergeben, führt zu einem Skriptfehler, bis der alte Modus ersetzt wird.
- Die Bedingungen werden vor der ersten Route, während ihrer Berechnung und während der Bewegung des Charakters überprüft. Das Auslösen einer beliebigen Bedingung entfernt die Aufgabe und bricht den zugehörigen Pfad ab. Die Häufigkeit und Verarbeitung großer Listen entspricht dem Verfolgen eines Zeichens. Schritte, die bereits an den Server gesendet wurden, werden möglicherweise abgeschlossen.
- Die Koordinatenaufgabe endet, wenn der Punkt erreicht ist oder die Suche und Bewegung fehlschlägt bzw. endet, ohne ihn zu erreichen. Unendliche Wiederholungsversuche zu einem nicht erreichbaren Punkt werden nicht ausgelöst. Die normalen internen Neuberechnungen von Pathfinder für Hindernisse bleiben erhalten. Sobald der Vorgang abgeschlossen ist, wird die Aufgabe durch das Verlassen des Standorts nicht fortgesetzt.
- Wenn Pathfinder die letzten Schritte bereits gesendet und den Pfad abgeschlossen hat, diese Schritte jedoch noch ausgeführt werden/auf Bestätigung warten, prüft die Aufgabe weiterhin die Bedingungen. Die Warteschlange der gesendeten Schritte selbst wird nicht gelöscht: Sie muss vom normalen Serverbewegungs- und Bestätigungsmechanismus verarbeitet werden.
- Die Liste kann über List.Add am DO ... Ende der Schleife oder FOR zusammengestellt und dann einmal an checks.ToArray() als letztes Argument der entsprechenden Form übergeben werden. Es ist nicht erforderlich, Follow bei jeder Iteration erneut aufzurufen: Dadurch wird der Modus ersetzt und die verstrichenen Werte zurückgesetzt. Die Anzahl der Zeilen ist nicht auf eine geringe Anzahl beschränkt, der Satz unterstützter Felder ist jedoch auf die oben aufgeführten Felder beschränkt.
- Nach 2000 ms ohne Änderung von X/Y/Z können Spieler mobile-Follow erneut einen Pfad zu einem stationären Ziel anfordern. Die Prüfung wird nur durchgeführt, wenn der nächste Termin außerhalb der Suche eintritt, nachdem Player.Steps und die Walker-Warteschlange freigegeben wurden und der nächste Schritt zulässig ist. Es entstehen keine Kosten, langsam voranzukommen und auf Bestätigungen zu warten; Gesendete Schritte werden nicht gelöscht. Die Koordinate Follow löst keine solche externe unendliche Wiederholung aus: Die Wiederherstellung ihres Pfades wird vom eingeschränkten Pathfinder übernommen.
- Der allgemeine Pathfinder speichert bis zu 8 temporäre X/Y/Z-Richtungsverbote für 2000 ms, nur bei abgelehnter Bewegung der entsprechenden aktiven Anfrage. Rotation, unbekannte Reihenfolge, Resynchronisation und Alt-/Fremdanfrage begründen kein solches Verbot. Durch eine neue externe Anfrage und den Verlust des Karten-/Spielerkontexts werden sie gelöscht. Die Suche nach geladener Geometrie versucht, den Übergang zu umgehen; Es geht darum, nicht alle Serverhindernisse zu kennen. Ohne die X/Y/Z des Spielers zu ändern, sind bis zu 8 interne Neuberechnungen mit einer Pause von mindestens 40 ms zulässig. Es gibt keinen vollständigen Weg oder dieses Budget ist erschöpft – die Route endet. Die Koordinatenaufgabe wird dann abgeschlossen, nachdem die übermittelten Schritte verarbeitet wurden. mobile-Follow versucht es aufgrund der Verzögerung möglicherweise erneut.
- Der Controller vergleicht die Nummer seiner eigenen Bewegungsanforderung, nicht die Tatsache AutoWalking: Das natürliche Ende des Pfades wird nicht als Fremdbefehl betrachtet. StopOwnedPath überträgt die gespeicherte Nummer an StopAutoWalkIfRequestGeneration. Die neue externe Anfrage beendet das alte Follow; Durch das Stoppen wird die neue Route einer anderen Person nicht gelöscht.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Nach dem letzten Ziel ausführen – direktes Skript

**Parameter und Ablauf:**

- Anführer – serial des letzten Ziels. Die Einheit bestätigt die Annahme des Regimes, nicht die Ankunft. Nach Beendigung der Methode arbeitet der Modus weiter, bis das Ziel stoppt/verliert.

```csharp
var leader = UO.GetSerial("lasttarget");
var accepted = UO.Follow(leader);
if (Truth(Truth(accepted) == true))
{
    UO.Print("Following is enabled; script continues");
}
else
{
    UO.Print("Select a loaded nearby character");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Drei Quadrate weit gehen und dann anhalten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait wird in Millisekunden gemessen. Follow(0) schaltet den allgemeinen Folgemodus aus; Nachfolgende Bewegungen des Ziels verursachen keine Bewegung mehr.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leader = UO.GetSerial("lasttarget");
    if (Truth(UO.Follow(leader, 3, false) == 1))
    {
        await Delay(10000);
        UO.Follow(0);
        UO.Print("Following stopped");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Begrenzen Sie die Reisezeit und garantieren Sie die Abschaltung – Szenarioklasse

**Parameter und Ablauf:**

- Distanz=2, Laufen=true; maximale 20-Erwartungen über 500 ms. Exists prüft die Anwesenheit eines Objekts, nicht jedoch die Erreichbarkeit des Pfades. `finally` stoppt den Modus während des normalen Beendens/Fehlers; Die Notfallstornierung durch den Eigentümer erfolgt zusätzlich durch den Kunden.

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
        var leader = UO.GetSerial("leader");
        if (Truth(UO.Follow(leader, 2, true) == 0))
        {
            UO.Print("Cannot start following");
            return null;
        }

        try
        {
            var attempts = 0;
            while (Truth(attempts < 20) && Truth(UO.Exists(leader)))
            {
                await Delay(500);
                attempts = attempts + 1;
            }
        }
        finally
        {
            UO.Follow();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Stoppen Sie nach Entfernung, Ihrem HP oder Ihrer Zeit – direktes Skript

**Parameter und Ablauf:**

- Anhalten unter JEDER Bedingung: Das Ziel ist weiter als 12 Zellen ODER unser HP nicht mehr als 40% ODER 30 Sekunden sind vergangen. Das ist nicht AND. StopWhen ist vollständig angegeben, es kann in Include eingebunden werden. Eins bedeutet Akzeptanz, nicht Ankunft.

```csharp
var leader = UO.GetSerial("lasttarget");
dynamic[] conditions = new dynamic[checked((int)(2) + 1)];
conditions[0] = StopWhen("distance", ">", 12);
conditions[1] = StopWhen("self.hppercent", "<=", 40);
conditions[2] = StopWhen("elapsed", ">=", 30000);
var accepted = UO.Follow(leader, 2, true, conditions);
if (Truth(accepted == 0))
{
    UO.Print("Cannot follow this target");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Bedingungen über eine Liste ohne vordefinierte Größe hinzufügen – Skriptfunktion

**Parameter und Ablauf:**

- Wir hören auf, wenn das Ziel verschwunden ist/gestorben ist/kein Verbündeter mehr ist, nicht mehr als 5 Ausdauer übrig ist oder die Differenz in Z 16 überschritten hat. false bedeutet gehen. ToArray übergibt eine Liste von Bedingungszeilen; Die Größe wird nicht im Voraus angegeben. Wenn das Ziel kein Verbündeter mehr ist, beginnt die Bewegung nicht.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("target.hidden", "=", true));
    checks.Add(StopWhen("target.dead", "=", true));
    checks.Add(StopWhen("target.notoriety", "<>", 2));
    checks.Add(StopWhen("self.stam", "<=", 5));
    checks.Add(StopWhen("height", ">", 16));
    var leader = UO.GetSerial("lasttarget");
    var conditions = checks.ToArray();
    UO.Follow(leader, 2, false, conditions);
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

### 6. Folgen Sie bis zur Annäherung und schalten Sie den Modus dann vollständig aus – Szenarioklasse

**Parameter und Ablauf:**

- Eingehaltener Abstand 1, Stoppbedingung <=3; Bei der Überprüfung alle 250 ms kann es zu einer verzögerten Leistung kommen. Das 15000 ms-Timeout ermöglicht keine Verfolgung auf unbestimmte Zeit. Die Rückgabe von Follow bedeutet immer noch Akzeptanz und nicht das Erreichen von drei Feldern.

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
        dynamic[] conditions = new dynamic[checked((int)(1) + 1)];
        conditions[0] = StopWhen("distance", "<=", 3);
        conditions[1] = StopWhen("elapsed", ">=", 15000);
        UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions);
        return null;
    }

    dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
    {
        dynamic[] rule = new dynamic[checked((int)(2) + 1)];
        rule[0] = field;
        rule[1] = comparison;
        rule[2] = threshold;
        return rule;
    }
}
```

### 7. Bedingungen in DO sammeln ... Ende des Zyklus: Stopp bei Status 5 oder 6 – direktes Skript

**Parameter und Ablauf:**

- while sammelt eine separate Bedingung für jedes Statuselement. Stoppen Sie bei Status 5 ODER 6, besitzen Sie HP <=40% ODER nach 30000 ms. Leere Status überspringen die Schleife, die nächsten beiden Bedingungen bleiben jedoch bestehen. Neue Zeilen bis Follow hinzufügen; Eine spätere Änderung an List ändert nichts an der bereits installierten Kopie. Für Hintergrundüberprüfungen muss der Schleifenkörper nicht wiederholt werden.

```csharp
var statuses = new List<object?>();
statuses.Add(5);
statuses.Add(6);
var checks = new List<object?>();
var index = 0;
while (index < statuses.Count)
{
checks.Add(StopWhen("target.notoriety", "=", statuses[index]));
index += 1;
}
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("elapsed", ">=", 30000));
var accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray());
if (Truth(accepted == 0))
{
    UO.Print("Select a loaded nearby character");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 8. Eigene Ausdrücke am Ende der Schleife UNTIL und ein obligatorischer Stopp bei „Endlich“ – Skriptfunktion

**Parameter und Ablauf:**

- StopEscort(Leader, startedAt) gibt bool-kompatibel 1/0 zurück: Ziel über 12 Zellen hinaus ODER eigene HP <=30 ODER 30 Sekunden sind vergangen. || hinzufügen (another_condition); Für eine obligatorische Kombination aus zwei Prüfungen verwenden Sie (BedingungA && BedingungB). Unbekannt HP kann als 0 gelesen werden; Das Beispiel weigert sich dann zu starten. Während das Skript ausgeführt wird, überprüft es Ausdrücke ungefähr alle 250 ms; Durch das Anhalten des Skripts werden diese Prüfungen angehalten. Löst schließlich einen Stopp bei normalem Exit/Fehler aus; Die Stornierung durch den Eigentümer wird zusätzlich vom Kunden verfolgt. Wenn das Ziel verschwunden ist und der Client bereits gestoppt wurde Follow, endet diese Schleife zu ihren eigenen Bedingungen, spätestens bei der Timeout-Prüfung. Um nach dem Ende der Methode zu arbeiten, verwenden Sie das vierte Argument, wie in den vorherigen Beispielen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leader = UO.GetSerial("lasttarget");
    var startedAt = Now();
    if (Truth(leader == "0x00000000") || Truth(StopEscort(leader, startedAt)))
    {
        return null;
    }

    if (Truth(UO.Follow(leader, 2, true) == 0))
    {
        return null;
    }

    try
    {
        do
        {
            UO.Wait(250);
        }
        while (!StopEscort(leader, startedAt));
    }
    finally
    {
        UO.Follow(0);
    }

    return null;
}

dynamic StopEscort(dynamic leader, dynamic startedAt)
{
    return (UO.GetDistance(leader) > 12) || (UO.GetHP("self") <= 30) || (Now() - startedAt >= 30000);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 9. Auf exaktes X, Y, Z ausführen – Skriptklasse

**Parameter und Ablauf:**

- Fünf Argumente: X=1445, Y=1690, Z=0, Toleranz X/Y=0, Lauf. Rückgabe 1 bedeutet Annahme, nicht bereits abgeschlossene Ankunft. Sobald Sie dort angekommen sind, wird die Aufgabe vollständig deaktiviert. Um manuell vorzeitig anzuhalten, rufen Sie UO.Follow(0) auf.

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
        var accepted = UO.Follow(1445, 1690, 0, 0, true);
        if (Truth(accepted == 0))
        {
            UO.Print("Coordinate task was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 10. Bis zu einem Punkt mit Stopp nach Ihrem HP, Lähmung oder Zeit – direktes Skript

**Parameter und Ablauf:**

- Bei HP <=40%, Lähmung oder nach 30 Sekunden stoppt der Client seinen aktuellen Pfad. Andernfalls endet die Aufgabe innerhalb von zwei X/Y-Zellen von (1445,1690), genau genommen bei Z=0. Die Kontrollen werden sowohl während der Wegfindung als auch während der Bewegung fortgesetzt. Dies ist keine einmalige Kontrolle vor dem Start. target.* gilt hier nicht.

```csharp
var checks = new List<object?>();
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("self.paralyzed", "=", true));
checks.Add(StopWhen("elapsed", ">=", 30000));
UO.Follow(1445, 1690, 0, 2, true, checks.ToArray());

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

### 11. Um auf den Punkt zu kommen, aber die Eskorte drei Zellen davor zu beenden, ist eine Funktion des Skripts

**Parameter und Ablauf:**

- distance=0 im Aufruf gibt eine genaue Ankunft an, aber die Bedingung distance<=3 beendet die Aufgabe früher, wenn die nächste Prüfung eine solche Entfernung feststellt. false bedeutet Gehen. Der Unterschied Z>16 oder 20000 ms stoppt die Aufgabe ebenfalls. Die Richtung garantiert keine Passierbarkeit; Ersetzen Sie den Offset durch Ihren Routenpunkt.

## Standardfahrgeschwindigkeit

Mindestschrittintervall: Gehen – Gehen 400 ms, Laufen 200 ms; Reiten - Gehen 200 ms, Laufen 100 ms.

Hierbei handelt es sich um Standard-Client-Limits und nicht um automatisch definierte Einstellungen für Ihren Shard. Servergeschwindigkeit und Flugmodi werden separat gezählt. Skript-Timer können die Bewegung verlangsamen, verringern diese Grenzwerte jedoch nicht.

Schritte, Routen, Follow, Maus-/Tastensteuerung und Karte nutzen die gemeinsame Warteschlange des Charakters. Durch das Ersetzen der Route, das Abbiegen oder das Anpassen der Position durch den Server wird die verbleibende Pause nach der Schrittanforderung nicht aufgehoben. Nach der Verzögerung gibt es keinen schnellen Burst, um die verlorenen Frames auszugleichen. Das Warten auf eine Bestätigung, Hindernisse und schlechte Kommunikation können die Bewegung verlangsamen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("distance", "<=", 3));
    checks.Add(StopWhen("height", ">", 16));
    checks.Add(StopWhen("elapsed", ">=", 20000));
    var x = UO.GetX("self") + 10;
    var y = UO.GetY("self");
    var z = UO.GetZ("self");
    UO.Follow(x, y, z, 0, false, checks.ToArray());
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```
