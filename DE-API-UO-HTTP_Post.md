[Українська](API-UO-HTTP_Post) · [Русский](RU-API-UO-HTTP_Post) · [English](EN-API-UO-HTTP_Post) · [Deutsch](DE-API-UO-HTTP_Post) · [Français](FR-API-UO-HTTP_Post) · [Italiano](IT-API-UO-HTTP_Post) · [Español](ES-API-UO-HTTP_Post) · [繁體中文](ZH-TW-API-UO-HTTP_Post) · [日本語](JA-API-UO-HTTP_Post) · [한국어](KO-API-UO-HTTP_Post)

# UO.HTTP_Post

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.HTTP_Post(object? arg0, object? arg1);
```

Sendet mit der Methode POST einen Text an seinen HTTP-Dienst und gibt den Antworttext zurück. Beispielsweise kann ein Skript einen Routenstopp melden. Dies ist kein vorgefertigter Telegram-/Discord-Befehl: Ihr Protokoll, ihre Autorisierung und ihr Anfrageformat erfordern separate Unterstützung.

## Parameter

- `URL` – Erforderlich string: vollständige Adresse http:// oder https://. Ersetzen Sie example.com durch die Adresse Ihres Dienstes. Das Spiel und der Spieleserver werden für diese Anfrage nicht benötigt; Es wird die normale Netzwerkverbindung des Prozesses verwendet und nicht das Spiel-Proxy-Profil.
- `PostData` – Obligatorisch string mit Anforderungstext. Gesendet von UTF-8 mit Content-Type: text/plain; charset=utf-8. Es gibt keine automatische Formularkodierung und Umstellung auf application/json. System.Text.Json.JsonSerializer.Serialize generiert nur Text: Der Beispielserver sollte JSON genau als Text/Plain akzeptieren. Mit diesen Befehlen können Sie keine benutzerdefinierten Header konfigurieren.

## Rückgabewert

string – Antworttext; es ist auch über HTTP_Body() zugänglich. Dies ist nicht bool und nicht der Code HTTP. Eine leere Zeichenfolge weist nicht auf einen Fehler hin, eine nicht leere Zeichenfolge weist jedoch nicht auf den Erfolg des Vorgangs auf dem Server hin.

## Verhalten

- Die letzte Antwort wird nur in der aktuellen Laufzeit des Skripts gespeichert. Das nächste GET/POST dieser Laufzeit ersetzt es; Andere gleichzeitig laufende Skripte ändern daran nichts. Die Antwort wird nicht im Profil gespeichert. Wenn Sie es nach der nächsten Anfrage benötigen, kopieren Sie den Text und die Header vorab in Variablen.
- GET/POST Warten Sie auf eine Antwort im laufenden Skript-Thread. Die Gesamtzeit für das Anfordern und Lesen des Körpers beträgt 20 Sekunden. Durch Stoppen des Skripts wird die Wartezeit abgebrochen. HTTP_Body/HTTP_Header erwarte nichts. Der gesamte Körper wird in den Speicher geladen, auch wenn FileStream übertragen wird; Dies ist kein Streaming-Download großer Dateien.
- Der Text wird entsprechend dem Zeichensatz der Antwort dekodiert, bei fehlender/unbekannter Kodierung - UTF-8. Antworten HTTP 4xx/5xx werden ebenfalls gelesen. Wenn ein Netzwerkfehler oder eine Zeitüberschreitung auftritt, schreibt der Client einen Fehler, der Textkörper und die Header werden leer; Try/Catch ersetzt nicht die Prüfung auf die erwartete Antwort. Die Skriptstornierung erstreckt sich noch weiter. Ein Fehler beim Schreiben einer lokalen Datei oder aufgrund eines ungültigen Arguments kann mit Try/Catch abgefangen werden.
- POST aktualisiert den Text und die Header und gibt denselben Text als Zeichenfolge zurück. Wiederholen Sie POST nicht automatisch, nur weil die Antwort leer ist: Der Server hat die Aktion möglicherweise bereits ausgeführt. Die Akzeptanz-/Statusprüfung in den Beispielen ist eine Vereinbarung mit Ihrem Dienst und kein eingebautes Zeichen für den HTTP-Erfolg.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Überprüfen Sie die vereinbarte Antwort des Dienstes – Direktskript

**Parameter und Ablauf:**

- Der Dienst akzeptiert den Text „Route gestoppt“ und antwortet nach Vereinbarung mit „Akzeptiert“. Main gibt true nur mit diesem Text zurück; Dies ist eine Überprüfung des Protokolls Ihres Dienstes, keine Überprüfung des HTTP-Codes.
- Die example.com-Adressen dienen der Veranschaulichung und bieten keinen solchen Dienst. Ersetzen Sie sie durch Ihre eigenen; Das Ausführen des Beispiels führt zu einer echten HTTP-Abfrage. Das Beispiel führt keine Spielaktionen aus.

```csharp
var reply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
return Truth(TrimText(reply) == "accepted");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 2. Serialisierte JSON-Antwort senden und JSON-Antwort analysieren – Skriptfunktion

**Parameter und Ablauf:**

- System.Text.Json.JsonSerializer maskiert Wörterbuchzeichenfolgen. Der Statuswert wird nach Prüfung von JSON gelesen; Ersetzen Sie die Demo-Adresse durch Ihre.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var report = new Dictionary<string, string>
    {
        ["event"] = "route-stopped",
        ["text"] = "line one\nline two"
    };
    string payload = System.Text.Json.JsonSerializer.Serialize(report);
    string reply = Convert.ToString(UO.HTTP_Post("https://example.com/csharp-report", payload)) ?? "";
    try
    {
        using (var document = System.Text.Json.JsonDocument.Parse(reply))
        {
            return document.RootElement.TryGetProperty("status", out var value) ? value.GetString() : "unknown";
        }
    }
    catch (System.Text.Json.JsonException)
    {
        return "invalid response";
    }

    return null;
}
```

### 3. Antwort bis zur nächsten Anfrage speichern – Skriptklasse

**Parameter und Ablauf:**

- firstReply und firstHeaders speichern die Antwort POST. Das anschließende GET ersetzt die internen Puffer, die lokalen Variablen enthalten jedoch weiterhin die erste Antwort.
- Die example.com-Adressen dienen der Veranschaulichung und bieten keinen solchen Dienst. Ersetzen Sie sie durch Ihre eigenen; Das Ausführen des Beispiels führt zu einer echten HTTP-Abfrage. Das Beispiel führt keine Spielaktionen aus.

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
        var firstReply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
        var firstHeaders = UO.HTTP_Header();
        UO.HTTP_Get("https://example.com/C#-status");
        return firstReply + "|" + firstHeaders;
        return null;
    }
}
```
