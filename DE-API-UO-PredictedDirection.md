[Українська](API-UO-PredictedDirection) · [Русский](RU-API-UO-PredictedDirection) · [English](EN-API-UO-PredictedDirection) · [Deutsch](DE-API-UO-PredictedDirection) · [Français](FR-API-UO-PredictedDirection) · [Italiano](IT-API-UO-PredictedDirection) · [Español](ES-API-UO-PredictedDirection) · [繁體中文](ZH-TW-API-UO-PredictedDirection) · [日本語](JA-API-UO-PredictedDirection) · [한국어](KO-API-UO-PredictedDirection)

# UO.PredictedDirection

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.PredictedDirection();
```

Liest die vorhergesagte Richtungsseite nach den bereits in der Warteschlange befindlichen Schritten des Charakters.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int Richtung 0..7, ohne Laufbit. 0 – Norden oder Fehlen von Zeichen.

## Verhalten

- Nur die in der Syntax dargestellte Funktion ist UO ohne Argumente. Es gibt keine Ziel-, serial-, type-, Ziel-, Distanz- oder Timeout-Parameter. Die Zahl nicht bool, ID oder die Kachelnotation: 1 bedeutet nicht das Erreichen des Ziels.
- GetEndPosition liest die X/Y/Z/Richtung des letzten bereits hinzugefügten Mobile.Step. Wenn die Warteschlange leer ist, wird die aktuelle Position/Richtung des Charakters gelesen. Dies ist ein O(1)-Lesevorgang: Der Schritt wird nicht abgerufen, die Bewegung und das Paket werden nicht gesendet, die Route wird nicht berechnet, der Befehl wartet nicht auf einen Erfolg.
- Weltrichtungen: 0 Norden, 1 Nordosten, 2 Osten, 3 Südosten, 4 Süden, 5 Südwesten, 6 Westen, 7 Nordwesten. Der Bildschirm ist isometrisch. Direction.Mask entfernt die Laufflagge; Geschwindigkeit kehrt nicht zurück.
- Dies ist eine lokale Vorhersage, keine bestätigte Ankunft. Neue/abgeschlossene Schritte, Serverausfall, Löschen der Warteschlange oder Teleport können es ändern. Einzelne Komponentenaufrufe sind nicht atomar; Eine X-Übereinstimmung ist kein Beweis für eine Y/Z-Übereinstimmung oder Serverbestätigung.
- Invoke führt einen Lesevorgang im Spielthread durch; Der Arbeitsthread wartet darauf, dass der Manager die Anfrage verarbeitet. Durch Abbrechen des Skripts wird die Wartezeit unterbrochen. Pausen und zusätzliche Netzwerkanfragen werden nicht hinzugefügt.
- Externe Implementierungen von IApiBridge ohne IPredictedMovementBridge behalten einen Fallback-Wert der aktuellen Koordinaten/Richtung bei. Classic UO implementiert eine warteschlangenfähige Schnittstelle.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Lesen Sie eine Komponente – das direkte Skript

**Parameter und Ablauf:**

- vorhergesagt speichert einen Aufruf ohne Argumente; Convert.ToString formatiert die Zahl für das Protokoll.

```csharp
var predicted = UO.PredictedDirection();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

### 2. Prognoseänderung beobachten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait(100) pausiert das Beispiel für 100 ms. Vorher und Nachher können sogar mit einer Zwischenbewegung zusammenfallen; Diese Lesungen lösen keine Bewegung aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedDirection();
    await Delay(100);
    var after = UO.PredictedDirection();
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
        if (Truth(Truth(PredictionEquals(4)) == true))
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

        var predicted = UO.PredictedDirection();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
