[Українська](API-UO-UOSayColor) · [Русский](RU-API-UO-UOSayColor) · [English](EN-API-UO-UOSayColor) · [Deutsch](DE-API-UO-UOSayColor) · [Français](FR-API-UO-UOSayColor) · [Italiano](IT-API-UO-UOSayColor) · [Español](ES-API-UO-UOSayColor) · [繁體中文](ZH-TW-API-UO-UOSayColor) · [日本語](JA-API-UO-UOSayColor) · [한국어](KO-API-UO-UOSayColor)

# UO.UOSayColor

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.UOSayColor(object? arg0, object? arg1);
```

Sendet die normale Sprache des Charakters an den Server: zum Beispiel eine Adresse an einen Bankier oder einen Befehl an ein Haustier.

## Parameter

- `Color` - UO hue, nicht RGB. Zahl oder Hexadezimalzeichenfolge; Die Brücke verwendet die niedrigen 16-Bits. Nicht zu verwechseln mit graphic/type. 0x0044 ist im Beispiel das ausgewählte hue. Für die Protokollversion 2.0.0 und höher sendet der Client Unicode-Sprache; für den Älteren - ASCII Rede. Der Name SayU zwingt das alte Protokoll nicht zu Unicode. Ohne eine offensichtliche Farbe wird SpeechHue des Profils genommen; 0xFFFF in UO.UOSayColor wählt ebenfalls diese Farbe aus. Der Text wird an den Server gesendet, das Skript führt ihn jedoch nicht als Code aus.

## Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

## Verhalten

- Für die Protokollversion 2.0.0 und höher sendet der Client Unicode-Sprache; für den Älteren - ASCII Rede. Der Name SayU zwingt das alte Protokoll nicht zu Unicode. Ohne explizite Farbe wird SpeechHue des Profils genommen; 0xFFFF in UO.UOSayColor wählt ebenfalls diese Farbe aus. Der Text wird an den Server gesendet, das Skript führt ihn jedoch nicht als Code aus.
- [UO.Print](DE-API-UO-Print) · [UO.CharPrint](DE-API-UO-CharPrint) · [UO.Say](DE-API-UO-Say) · [UO.ConColor](DE-API-UO-ConColor)

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Kontaktieren Sie einen Bankier – direktes Drehbuch

**Parameter und Ablauf:**

- Connected wird vor dem Versand geprüft. Bank ist eine Redewendung, nicht der Name API. Um eine Bank zu eröffnen, benötigen Sie in der Regel einen geeigneten NPC in der Nähe; Wenn der Server eine andere Phrase verwendet, ersetzen Sie diese.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSayColor("bank", 0x0044);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Befehl an ein namentlich ausgewähltes Haustier – Skriptfunktion

**Parameter und Ablauf:**

- petName ist der Name deines Haustiers, hier Shadow. Es ergibt eine Zeile: Shadow folgt mir. Dies ist ein Befehl an Ihr Haustier, Ihnen zu folgen, und nicht UO.Follow, das Ihren Charakter bewegt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSayColor(petName + " follow me", 0x0044);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Fragen Sie die Bank nur, wenn sie überlastet ist – Skriptklasse

**Parameter und Ablauf:**

- RequestBankIfHeavy prüft die Verbindung und das zuverlässig positive Maximalgewicht. Nur wenn es überlastet ist, sendet es Bank und gibt 1 als Zeichen einer gesendeten Anfrage zurück. 0 – Anfrage nicht gesendet. Dieses Ergebnis gehört dem Assistenten, nicht dem Sprachbefehl.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
