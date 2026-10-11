[Українська](API-UO-HTTP_Body) · [Русский](RU-API-UO-HTTP_Body) · [English](EN-API-UO-HTTP_Body) · [Deutsch](DE-API-UO-HTTP_Body) · [Français](FR-API-UO-HTTP_Body) · [Italiano](IT-API-UO-HTTP_Body) · [Español](ES-API-UO-HTTP_Body) · [繁體中文](ZH-TW-API-UO-HTTP_Body) · [日本語](JA-API-UO-HTTP_Body) · [한국어](KO-API-UO-HTTP_Body)

# UO.HTTP_Body

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.HTTP_Body();
```

Liest den Text der letzten HTTP-Antwort dieses Skripts. Nach HTTP_Get können Sie beispielsweise JSON mit Einstellungen analysieren oder die Antwort Ihres Dienstes mit der erwarteten Zeichenfolge vergleichen. Die Lesung selbst geht nicht ins Netzwerk.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

string – gespeicherter Text. Vor der ersten Anfrage in dieser Laufzeit, nach GET im Stream und nach dem Netzwerkfehler – eine Leerzeile. Eine normale Antwort hat auch einen leeren Textkörper, zum Beispiel HTTP 204. Vergleichen Sie das Ergebnis nicht mit true/false als Hinweis auf die Lieferung.

## Verhalten

- Die letzte Antwort wird nur in der aktuellen Laufzeit des Skripts gespeichert. Das nächste GET/POST dieser Laufzeit ersetzt es; Andere gleichzeitig laufende Skripte ändern daran nichts. Die Antwort wird nicht im Profil gespeichert. Wenn Sie es nach der nächsten Anfrage benötigen, kopieren Sie den Text und die Header vorab in Variablen.
- GET/POST Warten Sie auf eine Antwort im laufenden Skript-Thread. Die Gesamtzeit für das Anfordern und Lesen des Körpers beträgt 20 Sekunden. Durch Stoppen des Skripts wird die Wartezeit abgebrochen. HTTP_Body/HTTP_Header erwarte nichts. Der gesamte Körper wird in den Speicher geladen, auch wenn FileStream übertragen wird; Dies ist kein Streaming-Download großer Dateien.
- Der Text wird entsprechend dem Zeichensatz der Antwort dekodiert, bei fehlender/unbekannter Kodierung - UTF-8. Antworten HTTP 4xx/5xx werden ebenfalls gelesen. Wenn ein Netzwerkfehler oder eine Zeitüberschreitung auftritt, schreibt der Client einen Fehler, der Textkörper und die Header werden leer; Try/Catch ersetzt nicht die Prüfung auf die erwartete Antwort. Die Skriptstornierung erstreckt sich noch weiter. Ein Fehler beim Schreiben einer lokalen Datei oder aufgrund eines ungültigen Arguments kann mit Try/Catch abgefangen werden.
- HTTP_Body liest nur den letzten Puffer: Es wiederholt die Anfrage nicht, löscht die Antwort nicht und gibt keine Daten von einem anderen Skript zurück. Verwenden Sie nach dem binären GET MemoryStream.ToArray() oder eine gespeicherte Datei, nicht diesen Textpuffer.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Aktion nur mit erwartetem Text zulassen – direktes Skript

**Parameter und Ablauf:**

- Der Dienst muss die Rückgabe zulassen. Eine andere Antwort, auch eine leere, ergibt false. Das Beispiel berechnet lediglich die Auflösung; löst weder Bewegung noch Kampf aus.
- Die example.com-Adressen dienen der Veranschaulichung und bieten keinen solchen Dienst. Ersetzen Sie sie durch Ihre eigenen; Das Ausführen des Beispiels führt zu einer echten HTTP-Abfrage. Das Beispiel führt keine Spielaktionen aus.

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

### 2. Sammeln Sie eine Beschreibung aus zwei Antworten – Skriptfunktion

**Parameter und Ablauf:**

- Zunächst wird der Routenname gespeichert, anschließend wird eine Beschreibung abgefragt. Ohne routeName würde das zweite GET die erste Antwort ersetzen.
- Die example.com-Adressen dienen der Veranschaulichung und bieten keinen solchen Dienst. Ersetzen Sie sie durch Ihre eigenen; Das Ausführen des Beispiels führt zu einer echten HTTP-Abfrage. Das Beispiel führt keine Spielaktionen aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.HTTP_Get("https://example.com/route-name");
    var routeName = UO.HTTP_Body();
    UO.HTTP_Get("https://example.com/route-description");
    return routeName + ": " + UO.HTTP_Body();
    return null;
}
```

### 3. Trennen Sie den Binärstrom vom Textpuffer – Skriptklasse

**Parameter und Ablauf:**

- Nach GET mit System.IO.MemoryStream sind die Bytes im Stream und HTTP_Body ist leer. Diese Regel gilt auch für eine korrekte binäre Antwort; leerer Text bedeutet nicht, dass es keine Bytes gibt.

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
        using (var data = new System.IO.MemoryStream())
        {
            UO.HTTP_Get("https://example.com/route-data.bin", data);
            string body = Convert.ToString(UO.HTTP_Body()) ?? "";
            UO.Print($"Binary bytes: {data.Length}; text-body characters: {body.Length}");
            return body;
        }

        return null;
    }
}
```
