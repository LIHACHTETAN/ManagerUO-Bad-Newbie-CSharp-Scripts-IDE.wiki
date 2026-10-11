[Українська](API-UO-SetEasyUO) · [Русский](RU-API-UO-SetEasyUO) · [English](EN-API-UO-SetEasyUO) · [Deutsch](DE-API-UO-SetEasyUO) · [Français](FR-API-UO-SetEasyUO) · [Italiano](IT-API-UO-SetEasyUO) · [Español](ES-API-UO-SetEasyUO) · [繁體中文](ZH-TW-API-UO-SetEasyUO) · [日本語](JA-API-UO-SetEasyUO) · [한국어](KO-API-UO-SetEasyUO)

# UO.SetEasyUO

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetEasyUO(object? arg0, object? arg1);
```

Schreibt einen Zeichenfolgenwert in die Windows-Registrierung EasyUO.

## Parameter

- `number` — int Wertnummer, formatiert double ohne *-Präfix.
- `value` – Text bis ToString; als übermittelt gespeichert.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Öffnet/erstellt unter Windows HKCU\Software\EasyUO mit Schreibberechtigung, SetValue(decimalNumber,Wert,RegistryValueKind.string). Auf anderen Betriebssystemen wird eine Meldung angezeigt und nicht aufgezeichnet.
- Dies ist ein externer permanenter Eintrag in der Registrierung des aktuellen Benutzers, keine bereichsbezogene globale Laufzeit und kein Spiel serial. Registry-Zugriffsfehler werden durch diese Funktion nicht ausgeblendet.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Schreibt einen Zeichenfolgenwert in die Windows-Registrierung EasyUO.

```csharp
UO.SetEasyUO(9001, "manual-example");
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Öffnet/erstellt unter Windows HKCU\Software\EasyUO mit Schreibberechtigung, SetValue(decimalNumber,Wert,RegistryValueKind.String). Auf anderen Betriebssystemen wird eine Meldung angezeigt und nicht aufgezeichnet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetEasyUO(9001, "");
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Dies ist ein externer permanenter Eintrag in der Registrierung des aktuellen Benutzers, keine bereichsbezogene globale Laufzeit und kein Spiel serial. Registry-Zugriffsfehler werden durch diese Funktion nicht ausgeblendet.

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
        UO.SetEasyUO(9001, "manual-example");
        UO.Print(UO.GetEasyUO(9001));
        return null;
    }
}
```
