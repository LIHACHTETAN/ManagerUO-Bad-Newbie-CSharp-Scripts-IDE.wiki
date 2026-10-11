[Українська](API-UO-HTTP_Get) · [Русский](RU-API-UO-HTTP_Get) · [English](EN-API-UO-HTTP_Get) · [Deutsch](DE-API-UO-HTTP_Get) · [Français](FR-API-UO-HTTP_Get) · [Italiano](IT-API-UO-HTTP_Get) · [Español](ES-API-UO-HTTP_Get) · [繁體中文](ZH-TW-API-UO-HTTP_Get) · [日本語](JA-API-UO-HTTP_Get) · [한국어](KO-API-UO-HTTP_Get)

# UO.HTTP_Get

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.HTTP_Get(object? arg0);
void UO.HTTP_Get(object? arg0, object? arg1);
```

Lädt Daten auf HTTP/HTTPS. Geeignet zum Lesen von Einstellungen aus Ihrem Dienst oder zum Empfangen einer Datei; verwaltet die Spielverbindung nicht und führt den heruntergeladenen Code nicht aus.

## Parameter

- `URL` – Erforderlich string: vollständige Adresse http:// oder https://. Ersetzen Sie example.com durch die Adresse Ihres Dienstes. Das Spiel und der Spieleserver werden für diese Anfrage nicht benötigt; Es wird die normale Netzwerkverbindung des Prozesses verwendet und nicht das Spiel-Proxy-Profil.
- `LStream` ist ein optionaler Standard .NET System.IO.Stream, beschreibbar: zum Beispiel neues System.IO.MemoryStream() oder System.IO.File.Create(path). Ohne oder mit 0/null lautet der Text HTTP_Body(). Der Thread erhält die ursprünglichen Bytes. Bei einem durchsuchbaren Stream wird der vorherige Inhalt auf Null zurückgesetzt und die Position vor und nach dem Schreibvorgang wird zu 0; Der nicht suchbare Thread erhält einen Schreibvorgang an der aktuellen Position. Durch das Erstellen von FileStream über File.Create wird die Datei sofort ungültig. Das übergeordnete Verzeichnis muss vorhanden sein. Ein ungeeignetes Argument oder ein schreibgeschützter Stream wird vor der Anfrage abgelehnt.

## Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Das Ergebnis kann nicht als bool, ID oder Anzahl der Bytes verwendet werden. Der Text nach einer normalen Anfrage wird von HTTP_Body() gelesen, die Binärdaten werden aus dem übertragenen Stream gelesen.

## Verhalten

- Die letzte Antwort wird nur in der aktuellen Laufzeit des Skripts gespeichert. Das nächste GET/POST dieser Laufzeit ersetzt es; Andere gleichzeitig laufende Skripte ändern daran nichts. Die Antwort wird nicht im Profil gespeichert. Wenn Sie es nach der nächsten Anfrage benötigen, kopieren Sie den Text und die Header vorab in Variablen.
- GET/POST Warten Sie auf eine Antwort im laufenden Skript-Thread. Die Gesamtzeit für das Anfordern und Lesen des Körpers beträgt 20 Sekunden. Durch Stoppen des Skripts wird die Wartezeit abgebrochen. HTTP_Body/HTTP_Header erwarte nichts. Der gesamte Körper wird in den Speicher geladen, auch wenn FileStream übertragen wird; Dies ist kein Streaming-Download großer Dateien.
- Der Text wird entsprechend dem Zeichensatz der Antwort dekodiert, bei fehlender/unbekannter Kodierung - UTF-8. Antworten HTTP 4xx/5xx werden ebenfalls gelesen. Wenn ein Netzwerkfehler oder eine Zeitüberschreitung auftritt, schreibt der Client einen Fehler, der Textkörper und die Header werden leer; Try/Catch ersetzt nicht die Prüfung auf die erwartete Antwort. Die Skriptstornierung erstreckt sich noch weiter. Ein Fehler beim Schreiben einer lokalen Datei oder aufgrund eines ungültigen Arguments kann mit Try/Catch abgefangen werden.
- GET ohne Thread-Updates, Text und Überschriften. GET mit Stream schreibt Bytes, löscht HTTP_Body und speichert Header. Selbst eine leere Antwort/ein Netzwerkfehler ersetzt den Inhalt des Streams durch leere Daten: Um die alte Datei zu speichern, laden Sie sie zunächst auf MemoryStream herunter und überprüfen Sie die Daten.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. JSON-Konfiguration mit Bereichsprüfung lesen – direktes Skript

**Parameter und Ablauf:**

- example.com – Demoadresse; Ersetze es durch deins. System.Text.Json liest den Antworttext und akzeptiert nur die Ganzzahl minMana von 0 bis 100. Ein leeres/ungültiges JSON ergibt den Standardwert 30.

```csharp
UO.HTTP_Get("https://example.com/csharp-config.json");
try
{
    string body = Convert.ToString(UO.HTTP_Body()) ?? "";
    using (var document = System.Text.Json.JsonDocument.Parse(body))
    {
        if (document.RootElement.TryGetProperty("minMana", out var value) &&
            value.TryGetInt32(out int threshold) && threshold is >= 0 and <= 100)
            return threshold;
    }
}
catch (System.Text.Json.JsonException)
{
    UO.Print("Response is not a valid configuration; using the default.");
}
return 30;
```

### 2. Überprüfen Sie die Binärbytes vor dem Speichern der Datei – Skriptfunktion

**Parameter und Ablauf:**

- Es wird der Standard System.IO.MemoryStream übertragen. Es empfängt die Originalbytes der Antwort; HTTP_Body wird leer. Die vorhandene download.bin wird erst ersetzt, nachdem nicht leere Daten empfangen wurden. Die Überprüfung der Länge beweist nicht, dass der Inhalt korrekt ist.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    using (var data = new System.IO.MemoryStream())
    {
        UO.HTTP_Get("https://example.com/route-data.bin", data);
        if (data.Length == 0)
        {
            UO.Print("The response is empty; no file was written.");
            return false;
        }

        System.IO.File.WriteAllBytes("download.bin", data.ToArray());
        return true;
    }

    return null;
}
```

### 3. Laden Sie die binäre Antwort direkt in die Skriptklasse FileStream herunter

**Parameter und Ablauf:**

- System.IO.File.Create erstellt eine Datei oder setzt sie sofort auf Null; GET schreibt die Originalbytes. Wenn die Antwort leer ist, bleibt die Datei leer. Um die vorherige Version zu speichern, verwenden Sie zunächst MemoryStream wie im vorherigen Skript. using schließt den Stream.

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
        using (var output = System.IO.File.Create("http-download.bin"))
        {
            UO.HTTP_Get("https://example.com/route-data.bin", output);
        }

        return UO.HTTP_Header();
        return null;
    }
}
```
