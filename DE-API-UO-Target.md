[Українська](API-UO-Target) · [Русский](RU-API-UO-Target) · [English](EN-API-UO-Target) · [Deutsch](DE-API-UO-Target) · [Français](FR-API-UO-Target) · [Italiano](IT-API-UO-Target) · [Español](ES-API-UO-Target) · [繁體中文](ZH-TW-API-UO-Target) · [日本語](JA-API-UO-Target) · [한국어](KO-API-UO-Target)

# UO.Target

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Target();
void UO.Target(object? arg0);
void UO.Target(object? arg0, object? arg1);
void UO.Target(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Storniert/setzt das erwartete Ziel oder sendet ein explizites Zielpaket.

## Parameter

- `object` – Ein Argument: serial/alias wird durch WaitTargetObject platziert. Ohne Argumente - CancelTarget.
- `targetKey` – In den 2/7-Formen der int-Argumente der ID-Zielabfrage, normalerweise UO.TargetID(). Es wird direkt an das Paket übergeben und ist kein Tastendruck.
- `target` – Form 2: serial/alias oder „lasttile“. Form 7: serial Objekt; „ground“ hinterlässt serial=0.
- `targetType` – 7-Formular nur: Protokolltypziel, normalerweise 0-Objekt, 1-Kachel. Reduzierbar auf byte.
- `type` - 7 nur Form: graphic und Weltkoordinaten für Kachel/unbekanntes Objekt; graphic/X/Y werden auf ushort, Z auf sbyte reduziert. Ersetzt diese bei einer bekannten Entitätsbrücke durch die tatsächlichen Entitätsfelder.
- `x` - 7 nur Form: graphic und Weltkoordinaten für Kachel/unbekanntes Objekt; graphic/X/Y werden auf ushort, Z auf sbyte reduziert. Ersetzt diese bei einer bekannten Entitätsbrücke durch die tatsächlichen Entitätsfelder.
- `y` - 7 nur Form: graphic und Weltkoordinaten für Kachel/unbekanntes Objekt; graphic/X/Y werden auf ushort, Z auf sbyte reduziert. Ersetzt diese bei einer bekannten Entitätsbrücke durch die tatsächlichen Entitätsfelder.
- `z` - 7 nur Form: graphic und Weltkoordinaten für Kachel/unbekanntes Objekt; graphic/X/Y werden auf ushort, Z auf sbyte reduziert. Ersetzt diese bei einer bekannten Entitätsbrücke durch die tatsächlichen Entitätsfelder.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Formulare ohne/eins-Argumente gehen entlang ExecuteLegacyManualAlias und steuern die Warteschlange. Formulare 2/7 rufen Target direkt auf und senden Send_TargetObject, nicht die Warteschlange des nächsten Ziels.
- In der Form 2 übernimmt „lasttile“ das graphic/X/Y/Z der gespeicherten Zielkachel; Bei Abwesenheit wird eine Meldung angezeigt. Bei einem unbekannten Objektalias wird ebenfalls eine Meldung angezeigt. Die Form 7 mit targetType=0 versucht serial aufzulösen; andere Typen lassen serial=0.
- Bridge.Target überprüft den aktiven Cursor/die Übereinstimmung mit targetKey nicht; Übergeben Sie den Strom ID. Verwenden Sie nicht den alten Schlüssel aus der vorherigen Anfrage. Der Anruf wartet nicht darauf, vom Server angenommen zu werden.
- Explizite Formen der 2/7-Argumente senden das Paket direkt: negatives serial wird zu 0, targetKey wird zu uint reduziert; Dieser Zweig löscht nicht den lokalen Cursor/die lokale Warteschlange oder aktualisiert TicksTarget. TargetToObject/TargetToTile verwenden Sie einen anderen Weg für das aktive Ziel des Klienten.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Storniert/setzt das erwartete Ziel oder sendet ein explizites Zielpaket.

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Formulare ohne/eins-Argumente gehen entlang ExecuteLegacyManualAlias und steuern die Warteschlange. Formulare 2/7 rufen Target direkt auf und senden Send_TargetObject, nicht die Warteschlange des nächsten Ziels.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bridge.Target überprüft den aktiven Cursor/die Übereinstimmung mit targetKey nicht; Übergeben Sie den Strom ID. Verwenden Sie nicht den alten Schlüssel aus der vorherigen Anfrage. Der Anruf wartet nicht darauf, vom Server angenommen zu werden.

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
