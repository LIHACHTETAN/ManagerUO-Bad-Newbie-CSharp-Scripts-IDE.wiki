[Українська](API-UO-Press) · [Русский](RU-API-UO-Press) · [English](EN-API-UO-Press) · [Deutsch](DE-API-UO-Press) · [Français](FR-API-UO-Press) · [Italiano](IT-API-UO-Press) · [Español](ES-API-UO-Press) · [繁體中文](ZH-TW-API-UO-Press) · [日本語](JA-API-UO-Press) · [한국어](KO-API-UO-Press)

# UO.Press

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Press(object? arg0);
void UO.Press(object? arg0, object? arg1);
void UO.Press(object? arg0, object? arg1, object? arg2);
```

Synthetisiert einen oder mehrere virtuelle Tastendrücke.

## Parameter

- `key` – int virtuelle Windows-Taste, reduziert auf byte. Es handelt sich weder um eine Zeichenfolge noch um ein ID-Ziel.
- `count` – Optionale Anzahl von Wiederholungen, Standard 1. 0/negativ – kein Drücken oder Warten.
- `delay` – Optionale Pause von Millisekunden nach jedem Drücken, einschließlich des letzten; Der Standardwert ist 105. Übertragen durch Bridge.Wait ohne weitere Einschränkung durch diese Funktion.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Press leitet alle Formulare an KeyPress weiter. KeyPress führt eine Schleife aus count>0: Brücke.KeyPress(Taste), Brücke.Wait(Verzögerung), Anzahl--. Bridge sendet user32 keybd_event nach unten/oben.
- Erfordert offenes Graphics ClassicUO mit Eingabefokus; andernfalls gibt RequireGameInput einen Fehler aus. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls wird nicht zurückgegeben.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Synthetisiert einen oder mehrere virtuelle Tastendrücke.

```csharp
UO.Press(0x70);
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Press leitet alle Formulare an KeyPress weiter. KeyPress führt eine Schleife aus count>0: Brücke.KeyPress(Taste), Brücke.Wait(Verzögerung), Anzahl--. Bridge sendet user32 keybd_event nach unten/oben.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Press(0x70, 2, 250);
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Erfordert offenes Graphics ClassicUO mit Eingabefokus; andernfalls gibt RequireGameInput einen Fehler aus. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls wird nicht zurückgegeben.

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
        UO.Press(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```
