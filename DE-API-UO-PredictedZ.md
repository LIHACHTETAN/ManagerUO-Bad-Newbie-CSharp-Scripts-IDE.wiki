[Українська](API-UO-PredictedZ) · [Русский](RU-API-UO-PredictedZ) · [English](EN-API-UO-PredictedZ) · [Deutsch](DE-API-UO-PredictedZ) · [Français](FR-API-UO-PredictedZ) · [Italiano](IT-API-UO-PredictedZ) · [Español](ES-API-UO-PredictedZ) · [繁體中文](ZH-TW-API-UO-PredictedZ) · [日本語](JA-API-UO-PredictedZ) · [한국어](KO-API-UO-PredictedZ)

# UO.PredictedZ

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.PredictedZ();
```

Liest die vorhergesagte Z-Höhe nach den bereits in der Warteschlange befindlichen Schritten des Charakters.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int Z, vorzeichenbehaftete Höhe -128..127; ein negativer Wert bleibt erhalten. 0 – akzeptable Größe oder Fehlen des Zeichens.

## Verhalten

- Nur die in der Syntax dargestellte Funktion ist UO ohne Argumente. Es gibt keine Ziel-, serial-, type-, Ziel-, Distanz- oder Timeout-Parameter. Die Zahl nicht bool, ID oder die Kachelnotation: 1 bedeutet nicht das Erreichen des Ziels.
- GetEndPosition liest die X/Y/Z/Richtung des letzten bereits hinzugefügten Mobile.Step. Wenn die Warteschlange leer ist, wird die aktuelle Position/Richtung des Charakters gelesen. Dies ist ein O(1)-Lesevorgang: Der Schritt wird nicht abgerufen, die Bewegung und das Paket werden nicht gesendet, die Route wird nicht berechnet, der Befehl wartet nicht auf einen Erfolg.
- X und Y sind Welt-/Kartenkoordinaten, keine Container-Gump-Pixel. Z ist die Höhe, nicht die Stockwerksnummer. Es wird eine einzelne Komponente zurückgegeben, kein Array oder das endgültige Ziel der gesamten Route.
- Dies ist eine lokale Vorhersage, keine bestätigte Ankunft. Neue/abgeschlossene Schritte, Serverausfall, Löschen der Warteschlange oder Teleport können es ändern. Einzelne Komponentenaufrufe sind nicht atomar; Eine X-Übereinstimmung ist kein Beweis für eine Y/Z-Übereinstimmung oder Serverbestätigung.
- Invoke führt einen Lesevorgang im Spielthread durch; Der Arbeitsthread wartet darauf, dass der Manager die Anfrage verarbeitet. Durch Abbrechen des Skripts wird die Wartezeit unterbrochen. Pausen und zusätzliche Netzwerkanfragen werden nicht hinzugefügt.
- Externe Implementierungen von IApiBridge ohne IPredictedMovementBridge behalten einen Fallback-Wert der aktuellen Koordinaten/Richtung bei. Classic UO implementiert eine warteschlangenfähige Schnittstelle.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Lesen Sie eine Komponente – das direkte Skript

**Parameter und Ablauf:**

- vorhergesagt speichert einen Aufruf ohne Argumente; Convert.ToString formatiert die Zahl für das Protokoll.

```csharp
var predicted = UO.PredictedZ();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

### 2. Prognoseänderung beobachten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait(100) pausiert das Beispiel für 100 ms. Vorher und Nachher können sogar mit einer Zwischenbewegung zusammenfallen; Diese Lesungen lösen keine Bewegung aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedZ();
    await Delay(100);
    var after = UO.PredictedZ();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Vergleichsfunktion – Skriptklasse

**Parameter und Ablauf:**

- erwartet – ein Beispiel für Koordinaten/Höhe/Richtung, kein Argument für den nativen Befehl. PredictionEquals prüft UO.Self(), liest den Wert einmal und gibt bei Gleichheit 1 (Bedingung erfüllt) zurück, andernfalls 0 (Bedingung nicht erfüllt). Der gesamte Funktionscode wird unter „Main“ angezeigt. Das Zusammentreffen einer Komponente bedeutet nicht das Eintreffen.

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
        if (Truth(Truth(PredictionEquals(-4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedZ();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
