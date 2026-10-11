[Українська](API-UO-AddGate) · [Русский](RU-API-UO-AddGate) · [English](EN-API-UO-AddGate) · [Deutsch](DE-API-UO-AddGate) · [Français](FR-API-UO-AddGate) · [Italiano](IT-API-UO-AddGate) · [Español](ES-API-UO-AddGate) · [繁體中文](ZH-TW-API-UO-AddGate) · [日本語](JA-API-UO-AddGate) · [한국어](KO-API-UO-AddGate)

# UO.AddGate

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.AddGate(object? arg0);
```

## Parameter

- `bookSerial` ist ein Bezeichnerwert, den das kompatible Skript als Legacy-Listeneintrag speichert. Zur aktuellen Laufzeit wird der Wert in eine Zeichenfolge serialisiert; Der Befehl prüft nicht, ob ein Objekt in der Welt existiert.

## Rückgabewert

`void`. Das Team bestätigt weder die Verfügbarkeit des Buches noch die Erstellung des Spieleportals.

## Verhalten

- Der Wert wird zur Liste `AddGate` des aktuellen Laufzeitstatus hinzugefügt. In ClassicUO löst diese Kompatibilitätsliste keine Spielaktion aus und es gibt keinen dokumentierten öffentlichen Getter zum Lesen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Speichern Sie die ID als Altdaten, ohne das Tor zu öffnen. - direktes Drehbuch

**Parameter und Ablauf:**

- Speichern Sie die ID als Altdaten, ohne das Tor zu öffnen.

```csharp
UO.AddGate("0x40012345");
```

### 2. Verwenden Sie den Wert aus der Zeichenfolge, die an ein kompatibles Skript übergeben wurde. - Skriptfunktion

**Parameter und Ablauf:**

- Verwenden Sie den Wert aus der Zeichenfolge, die an ein kompatibles Skript übergeben wurde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddGate(bookSerial);
    return null;
}
```

### 3. Schreiben Sie den Wert in die Laufzeitliste AddGate. - Skriptklasse

**Parameter und Ablauf:**

- Schreiben Sie den Wert in die Laufzeitliste AddGate.
- Der Anruf speichert Kompatibilitätsdaten; Er benutzt das Buch nicht auf der Welt.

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
        RememberGateBook("0x40012345");
        return null;
    }

    void RememberGateBook(dynamic bookSerial)
    {
        UO.AddGate(bookSerial);
    }
}
```
