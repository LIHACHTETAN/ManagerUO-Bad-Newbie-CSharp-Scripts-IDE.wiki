[Українська](API-UO-GetArrayLength) · [Русский](RU-API-UO-GetArrayLength) · [English](EN-API-UO-GetArrayLength) · [Deutsch](DE-API-UO-GetArrayLength) · [Français](FR-API-UO-GetArrayLength) · [Italiano](IT-API-UO-GetArrayLength) · [Español](ES-API-UO-GetArrayLength) · [繁體中文](ZH-TW-API-UO-GetArrayLength) · [日本語](JA-API-UO-GetArrayLength) · [한국어](KO-API-UO-GetArrayLength)

# UO.GetArrayLength

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetArrayLength(object? arg0);
```

Zählt unmittelbare Array-Zellen für begrenzte Iteration und sicheres Lesen des Index.

## Parameter

## Rückgabewert

int >= 0. Ein leeres Array und ein Wert einer anderen Art ergeben 0: Das Ergebnis allein kann den Typ nicht überprüfen. Dies ist eine Größe, nicht bool und nicht der letzte Index.

## Verhalten

- Lokale Prüfung: sendet keine Anfrage an den Server, verschiebt keine Elemente und ändert das Array nicht. Die Beispiele enthalten Trainingsdaten, kein Live-Inventar.
- Überprüft den Werttyp und liest Array.Length ohne Durchlaufen oder Summieren. Durch die Deklaration der Variablenwerte (2) werden drei Zellen mit den Indizes 0..2 erstellt, einschließlich leerer Zellen.
- Verschachtelte Elemente werden nicht rekursiv gezählt. Für einen String gibt es Len, für List/Dictionary gibt es deren Count. UO.GetArrayLength ist ein kompatibler Name für dieselbe lokale Prüfung.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Mengen aus einer begrenzten Liste hinzufügen – direktes Skript

**Parameter und Ablauf:**

- Durch die Deklaration der variablen Beträge (2) werden drei Einträge erstellt. Die Schleife iteriert über die Indizes 0..2 und gibt 150 zurück. Die Mengen werden zyklusweise addiert, nicht per ArrayLength.
- Lokale Prüfung: sendet keine Anfrage an den Server, verschiebt keine Elemente und ändert das Array nicht. Die Beispiele enthalten Trainingsdaten, kein Live-Inventar.

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

### 2. Punkte und Koordinatenfelder getrennt zählen – Script-Funktion

**Parameter und Ablauf:**

- Es gibt zwei Array-Punkte in der Route mit jeweils drei Koordinatenzellen. Das Ergebnis ist 2|3, nicht sechs. Der Charakter bewegt sich nicht.
- Lokale Prüfung: sendet keine Anfrage an den Server, verschiebt keine Elemente und ändert das Array nicht. Die Beispiele enthalten Trainingsdaten, kein Live-Inventar.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] first = new dynamic[checked((int)(2) + 1)];
    first[0] = 100;
    first[1] = 200;
    first[2] = 0;
    dynamic[] second = new dynamic[checked((int)(2) + 1)];
    second[0] = 101;
    second[1] = 200;
    second[2] = 0;
    dynamic[] route = new dynamic[checked((int)(1) + 1)];
    route[0] = first;
    route[1] = second;
    return Convert.ToString(UO.GetArrayLength(route)) + "|" + Convert.ToString(UO.GetArrayLength(route[0]));
    return null;
}
```

### 3. Überprüfen Sie den ersten Index – Skriptklasse

**Parameter und Ablauf:**

- Die Zeile ergibt 0; Main gibt keine Route zurück, bevor auf den Index zugegriffen wird. Die Prüfung eignet sich auch für ein leeres Array, unterscheidet jedoch nicht zwischen diesen Fällen.
- Lokale Prüfung: sendet keine Anfrage an den Server, verschiebt keine Elemente und ändert das Array nicht. Die Beispiele enthalten Trainingsdaten, kein Live-Inventar.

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
        var route = "not an array";
        if (Truth(UO.GetArrayLength(route) == 0))
        {
            return "no route";
        }

        return route[0];
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
