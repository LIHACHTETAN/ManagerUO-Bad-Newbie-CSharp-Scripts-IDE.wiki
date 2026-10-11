[Українська](API-UO-FontColor) · [Русский](RU-API-UO-FontColor) · [English](EN-API-UO-FontColor) · [Deutsch](DE-API-UO-FontColor) · [Français](FR-API-UO-FontColor) · [Italiano](IT-API-UO-FontColor) · [Español](ES-API-UO-FontColor) · [繁體中文](ZH-TW-API-UO-FontColor) · [日本語](JA-API-UO-FontColor) · [한국어](KO-API-UO-FontColor)

# UO.FontColor

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.FontColor(object? arg0);
```

Setzt hue auf das nachfolgende lokale UO.UOAMessage dieses Skripts. Ändert nicht die Sprachfarbe des Charakters, das normale UO.Print-, InfoFindList- oder IDE-Thema.

## Parameter

- `color` – Obligatorischer numerischer Index hue 0..65535, zum Beispiel 0x0044. Das ist nicht RGB. int wird im Inneren gespeichert und wenn die Ausgabe auf ushort reduziert wird; -1 bedeutet NICHT Zurücksetzen und wird zu 65535. Der Anfangswert der neuen Laufzeit ist 0x03B2. Es gibt keine Form ohne Argument.

## Rückgabewert

void: kein Ergebnis, alte Farbe oder Erfolgszeichen. Um Ihre Einstellung später zurückzusetzen, speichern Sie den ausgewählten hue in einer Skriptvariablen.

## Verhalten

- Ändert nur den Status.FontColor, druckt keine Nachricht und sendet kein Netzwerkpaket.
- Gültig bis zum nächsten FontColor in derselben Laufzeit. Ein anderes unabhängiges Skript hat seinen eigenen Status. UO.Print(text,color) stellt die Farbe direkt ein und liest FontColor nicht.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Markieren Sie den Inventaralarm – Direktes Skript

**Parameter und Ablauf:**

- 0x0021 – Index hue; Der endgültige Farbton hängt von den Farbtondateien des Kunden ab. Die Nachricht ist lokal sichtbar; es wird nicht von der Figur gesprochen.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Allgemeines Farbbenachrichtigungsverfahren – Skriptfunktion

**Parameter und Ablauf:**

- Vollständige Mitteilung akzeptiert Text und hue. Der zuletzt installierte hue bleibt für den nächsten UOAMessage dieser Laufzeit erhalten. Es gibt hier kein eingebautes FontColor() zum Lesen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

### 3. Zurück zur bekannten Grundfarbe – Skriptklasse

**Parameter und Ablauf:**

- 0x03B2 – Anfangswert FontColor der neuen Laufzeit. Gibt bei normaler Abschluss-/Fehlerbehandlung schließlich genau die ausgewählte Basis zurück; Der unbekannte vorherige Wert wird nicht wiederhergestellt.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```
