[Українська](API-UO-Random) · [Русский](RU-API-UO-Random) · [English](EN-API-UO-Random) · [Deutsch](DE-API-UO-Random) · [Français](FR-API-UO-Random) · [Italiano](IT-API-UO-Random) · [Español](ES-API-UO-Random) · [繁體中文](ZH-TW-API-UO-Random) · [日本語](JA-API-UO-Random) · [한국어](KO-API-UO-Random)

# UO.Random

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.Random(object? arg0);
int UO.Random(object? arg0, object? arg1);
```

Gibt eine zufällige Ganzzahl zurück. Die neue Form UO.Random(min, max) wählt die Zahl VON min BIS max. einschließlich aus. Die bisherige Form UO.Random(max) bleibt erhalten: Es wird von 0 bis max−1 ausgewählt. Das Ergebnis kann in einer Variablen gespeichert und als Verzögerung, Koordinate, Index oder Bedingung verwendet werden.

## Parameter

- `min` – Das erste Argument der Zwei-Argument-Form ist NUR die untere Grenze, eine ganze Zahl von −2147483648 bis 2147483647. Kann negativ, null oder positiv sein. Sollte nicht mehr als max. In der Ein-Argument-Form gibt es kein Minimum und die übergebene Zahl bedeutet Maximum.
- `max` – In Form mit zwei Argumenten das zweite Argument, die enthaltene Obergrenze int von −2147483648 bis 2147483647. In der früheren Ein-Argument-Form ein einzelnes Argument, AUSGESCHLOSSENE Obergrenze, eine ganze Zahl von 0 bis 2147483647; Random(0) gibt 0 zurück. Ein negatives Maximum in Ein-Argument-Form ist nicht zulässig.

## Rückgabewert

int ist eine pseudozufällige Ganzzahl. Mit zwei Argumenten min ≤ result ≤ max; beide Ränder können herausfallen. Mit einem positiven Argument 0 ≤ Ergebnis < max. Die Wiederholung einer zuvor gezogenen Zahl ist akzeptabel: Das Team wählt keine Zahlen ohne Wiederholungen aus.

## Verhalten

- Es werden genau zwei Formen unterstützt: UO.Random(max) und UO.Random(min, max). Ein Anruf ohne Argumente wird nicht registriert. Verwenden Sie für einen „von“- und „bis“-Bereich zwei Argumente.
- Random(5, 5) gibt immer 5 zurück. Random(10, 1) meldet einen Bereichsfehler: Grenzen werden nicht stillschweigend ausgetauscht. Random(-10, -1) ist korrekt, da −10 kleiner als −1 ist.
- Beide Grenzen sind ganze Zahlen int; Für Dezimalbrüche können Sie ganze Einheiten der gewünschten Skala auswählen und dann dividieren. Beispielsweise gibt Random(0, 100) / 100.0 diskrete Werte von 0 bis 1 in Schritten von 0,01 an.
- Der gesamte Bereich von Random(-2147483648, 2147483647) ist akzeptabel. Die Implementierung fügt 1 nicht zu max in int hinzu und führt daher nicht zu einem Überlauf an der Obergrenze. Bei großen Bereichen werden zusätzliche Werte verworfen, damit der Rest der Division die Auswahl nicht verzerrt.
- Der Anruf berechnet die Nummer lokal, sendet keine Pakete und pausiert selbst nicht. Für eine zufällige Pause übergeben Sie das Ergebnis an UO.Wait. Ihr Skript sollte die vom Server geforderte Mindestlatenz einhalten.
- Speichern Sie das Ergebnis in var, wenn Sie dieselbe Zahl mehrmals benötigen. Zwei separate Aufrufe von Random können unterschiedliche Werte zurückgeben. Der Befehl prüft nicht, ob das ausgewählte Feld für Bewegung oder Transfer gültig ist: Dies wird durch den entsprechenden Spielbefehl überprüft.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Zufallszahl von 1 bis 6 – direktes Skript

**Parameter und Ablauf:**

- Min wird niedriger =1, Max wird höher =6. Es gibt genau sechs mögliche Werte: 1, 2, 3, 4, 5 und 6.
- Roll speichert eine empfangene Nummer. Print zeigt genau dies an; Convert.ToString konvertiert int in einen String. Wenn Sie es erneut ausführen, wird möglicherweise dieselbe Nummer angezeigt.

```csharp
var lower = 1;
var upper = 6;
var roll = UO.Random(lower, upper);
UO.Print("Roll: " + Convert.ToString(roll));
```

### 2. Zufällige Pause zwischen 350 und 700 Millisekunden – Skriptfunktion

**Parameter und Ablauf:**

- min=350 und max=700 definieren die aktivierten Verzögerungsgrenzen. Das Ergebnis, beispielsweise 350, 512 oder 700, wird in die Verzögerung geschrieben.
- UO.Wait empfängt ein Verzögerungsargument in Millisekunden. Die Pause erfolgt in UO.Wait; Random berechnet nur die Zahl.
- Wählen Sie die Untergrenze basierend auf den Aktionen und Anforderungen Ihres Servers. Die zufällige Verzögerung ersetzt nicht das Warten auf die Antwort des Servers, wenn die nächste Aktion diese Antwort erfordert.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var delay = UO.Random(350, 700);
    UO.Print("Waiting " + Convert.ToString(delay) + " ms");
    UO.Wait(delay);
    UO.Print("Wait finished");
    return null;
}
```

### 3. Wählen Sie eine von drei Aktionen als Bedingung – Szenarioklasse

**Parameter und Ablauf:**

- min=1, max=3: Auswahl ist 1, 2 oder 3. Jeder Zweig entspricht einer der gültigen Nummern.
- Der Aufruf von Random wird einmal vor dem if ausgeführt. Wenn Sie es in jeder Bedingung erneut aufrufen, handelt es sich um unterschiedliche Wahlen.
- Ersetzen Sie Print durch die gewünschten Aktionen in Ihrem Skript und behalten Sie die Bedingung, den Bereich und die Serverantwortprüfungen für diese Aktionen bei.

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
        var choice = UO.Random(1, 3);
        if (Truth(choice == 1))
        {
            UO.Print("First action");
        }
        else
        {
            if (Truth(choice == 2))
            {
                UO.Print("Second action");
            }
            else
            {
                UO.Print("Third action");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Wählen Sie einen Platz für MassMove im Rucksack – direktes Skript

**Parameter und Ablauf:**

- Erstes Random: min=50, max=90, Ergebnis x. Zweitens: min=60, max=100, Ergebnis y. Dies sind zwei unabhängige Koordinaten innerhalb des Containers, keine Bildschirmkoordinaten oder Kartenkoordinaten.
- In MassMove Verzögerung=350 ms, Menge=10 ganzzahlige Elemente, type=0 wird durch die erste manuelle Übertragung bestimmt, Ziel=backpack, x/y werden aus den Variablen übernommen, z=0.
- Ziehen Sie nach dem Befehl das Sample mit der Maus aus dem Originalcontainer. Diese gesamte Einbeziehung von MassMove verwendet eine ausgewählte Position. Das Randomisieren der Position jedes einzelnen Elements erfordert eine Schleife mit separatem MoveItem und nicht einen einzelnen Aufruf von MassMove.
- Wählen Sie den X/Y-Bereich innerhalb des verfügbaren Bereichs Ihres Rucksacks. Der Server kann die Platzierung von Elementen ändern.

```csharp
var x = UO.Random(50, 90);
var y = UO.Random(60, 100);
UO.MassMove(350, 10, 0, "backpack", x, y, 0);
UO.Print("Drag a source item; position: " + Convert.ToString(x) + ", " + Convert.ToString(y));
```

### 5. Negativer Offset relativ zur Originalkoordinate – Skriptfunktion

**Parameter und Ablauf:**

- In beiden Aufrufen sind min=−2 und max=2: −2, −1, 0, 1, 2 möglich. GetX/GetY liest die Koordinaten des Zeichens ohne Argumente.
- x/y ist nur eine berechnete Zelle in einem Quadrat um das Zeichen. In diesem Beispiel werden keine Objekte bewegt oder geworfen.
- Eine zufällige Zelle kann unpassierbar sein oder sich außerhalb der Kartengrenze befinden. Führen Sie vor Spielhandlungen entsprechende Koordinaten- und Streckenkontrollen durch.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var offsetX = UO.Random(-2, 2);
    var offsetY = UO.Random(-2, 2);
    var x = UO.GetX() + offsetX;
    var y = UO.GetY() + offsetY;
    UO.Print("Candidate tile: " + Convert.ToString(x) + ", " + Convert.ToString(y));
    return null;
}
```

### 6. Kompatibilität mit Random(max) – Szenarioklasse beibehalten

**Parameter und Ablauf:**

- In Random(count) gibt es nur max=10: keine Obergrenze, 0..9 möglich. Die Nummer 10 erscheint nicht.
- In Random(0, count−1) min=0 und max=9 einschließlich: Der gültige Bereich ist derselbe, aber der Aufruf trifft eine neue unabhängige Auswahl.
- count muss für die Indexauswahl positiv sein. Der spezielle kompatible Fall Random(0)=0 bedeutet nicht, dass die leere Sammlung ein Element am Index 0 hat.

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
        var count = 10;
        var index = UO.Random(count);
        var equivalent = UO.Random(0, count - 1);
        UO.Print("Index 0..9: " + Convert.ToString(index));
        UO.Print("Another independent index: " + Convert.ToString(equivalent));
        return null;
    }
}
```

### 7. Gleiche Grenzen und volle Reichweite int – direktes Skript

**Parameter und Ablauf:**

- min=7 und max=7 ergeben ein einzelnes Ergebnis 7.
- min=−100 und max=−50 ergeben nur negative Zahlen, einschließlich beider Grenzen.
- Der letzte Aufruf deckt das gesamte vorzeichenbehaftete 32-Bit int ab. Das Ergebnis kann positiv, negativ oder Null sein.
- Grenzen werden vom Kleinen zum Größeren weitergegeben. Der fehlerhafte Aufruf von Random(10, 1) stoppt mit der Meldung min darf max nicht überschreiten; Es muss nicht für einen invertierten Bereich verwendet werden.

```csharp
var fixedValue = UO.Random(7, 7);
var negative = UO.Random(-100, -50);
var signedValue = UO.Random(-2147483648, 2147483647);
UO.Print("Fixed: " + Convert.ToString(fixedValue));
UO.Print("Negative: " + Convert.ToString(negative));
UO.Print("Signed Integer: " + Convert.ToString(signedValue));
```
