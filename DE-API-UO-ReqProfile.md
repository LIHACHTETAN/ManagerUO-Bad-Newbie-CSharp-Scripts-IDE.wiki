[Українська](API-UO-ReqProfile) · [Русский](RU-API-UO-ReqProfile) · [English](EN-API-UO-ReqProfile) · [Deutsch](DE-API-UO-ReqProfile) · [Français](FR-API-UO-ReqProfile) · [Italiano](IT-API-UO-ReqProfile) · [Español](ES-API-UO-ReqProfile) · [繁體中文](ZH-TW-API-UO-ReqProfile) · [日本語](JA-API-UO-ReqProfile) · [한국어](KO-API-UO-ReqProfile)

# UO.ReqProfile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? arg0);
```

Druckt den bekannten Profiltext des Charakters.

## Parameter

- `mobile` – Optional serial/Alias. Ohne Argument - „lasttarget“. Dies ist kein lokales Einstellungsprofil ClassicUO.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- ExecuteLegacyManualAlias ruft GetProfile auf, dann SystemMessage. Bridge.GetProfile sendet RequestProfile, dann prüft bis zu 3 Sekunden CharacterPanels.Profile.CurrentText mit Pausen 25 ms. Bereits vorhandener Text kann sofort zurückgegeben werden; Bei Timeout wird eine Meldung angezeigt und eine leere Zeile ausgegeben. Dieser Befehl gibt den Text aus, gibt ihn jedoch nicht zurück.
- Für den string-Wert verwenden Sie UO.GetProfile. Das Vorhandensein von Text ist kein Beweis für eine erfolgreiche Umbenennung oder einen Zeichenstatus.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Druckt den bekannten Profiltext des Charakters.

```csharp
UO.ReqProfile();
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias ruft GetProfile auf, dann SystemMessage. Bridge.GetProfile sendet RequestProfile, dann prüft bis zu 3 Sekunden CharacterPanels.Profile.CurrentText mit Pausen 25 ms. Bereits vorhandener Text kann sofort zurückgegeben werden; Bei Timeout wird eine Meldung angezeigt und eine leere Zeile ausgegeben. Dieser Befehl gibt den Text aus, gibt ihn jedoch nicht zurück.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ReqProfile("self");
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Für den string-Wert verwenden Sie UO.GetProfile. Das Vorhandensein von Text ist kein Beweis für eine erfolgreiche Umbenennung oder einen Zeichenstatus.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReqProfile(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
