[Українська](UO-Topic-http) · [Русский](RU-UO-Topic-http) · [English](EN-UO-Topic-http) · [Deutsch](DE-UO-Topic-http) · [Français](FR-UO-Topic-http) · [Italiano](IT-UO-Topic-http) · [Español](ES-UO-Topic-http) · [繁體中文](ZH-TW-UO-Topic-http) · [日本語](JA-UO-Topic-http) · [한국어](KO-UO-Topic-http)

# HTTP

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

HTTP-Abfragen und Lesen der Antwort. Der Statuscode, der Header und der Antworttext sind separate Daten.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| HTTP_Get | [UO.HTTP_Get](DE-UO-Topic-http#uo-http_get) |
| HTTP_Post | [UO.HTTP_Post](DE-UO-Topic-http#uo-http_post) |
| HTTP_Header | [UO.HTTP_Header](DE-UO-Topic-http#uo-http_header) |
| HTTP_Body | [UO.HTTP_Body](DE-UO-Topic-http#uo-http_body) |
| Externe Nachrichten | [UO.Messenger](DE-UO-Topic-http#uo-messenger) – Telegram, Discord und Viber |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### HTTP Anfragen

[UO.HTTP_Get](DE-UO-Topic-http#uo-http_get) · [UO.HTTP_Post](DE-UO-Topic-http#uo-http_post) · [UO.HTTP_Header](DE-UO-Topic-http#uo-http_header) · [UO.HTTP_Body](DE-UO-Topic-http#uo-http_body)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.HTTP_Get

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-http#uo-http_get)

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

### UO.HTTP_Body

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-http#uo-http_body)

```csharp
UO.HTTP_Get("https://example.com/C#-permission");
var permission = TrimText(UO.HTTP_Body());
return Truth(permission == "allow");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

## Vollständige Befehlsreferenz

---

<a name="uo-http_body"></a>
## UO.HTTP_Body

[Українська](UO-Topic-http#uo-http_body) · [Русский](RU-UO-Topic-http#uo-http_body) · [English](EN-UO-Topic-http#uo-http_body) · [Deutsch](DE-UO-Topic-http#uo-http_body) · [Français](FR-UO-Topic-http#uo-http_body) · [Italiano](IT-UO-Topic-http#uo-http_body) · [Español](ES-UO-Topic-http#uo-http_body) · [繁體中文](ZH-TW-UO-Topic-http#uo-http_body) · [日本語](JA-UO-Topic-http#uo-http_body) · [한국어](KO-UO-Topic-http#uo-http_body)

<a name="uo-http_body-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.HTTP_Body();
```

Liest den Text der letzten HTTP-Antwort dieses Skripts. Nach HTTP_Get können Sie beispielsweise JSON mit Einstellungen analysieren oder die Antwort Ihres Dienstes mit der erwarteten Zeichenfolge vergleichen. Die Lesung selbst geht nicht ins Netzwerk.

<a name="uo-http_body-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-http_body-rückgabewert"></a>
### Rückgabewert

string – gespeicherter Text. Vor der ersten Anfrage in dieser Laufzeit, nach GET im Stream und nach dem Netzwerkfehler – eine Leerzeile. Eine normale Antwort hat auch einen leeren Textkörper, zum Beispiel HTTP 204. Vergleichen Sie das Ergebnis nicht mit true/false als Hinweis auf die Lieferung.

<a name="uo-http_body-verhalten"></a>
### Verhalten

- Die letzte Antwort wird nur in der aktuellen Laufzeit des Skripts gespeichert. Das nächste GET/POST dieser Laufzeit ersetzt es; Andere gleichzeitig laufende Skripte ändern daran nichts. Die Antwort wird nicht im Profil gespeichert. Wenn Sie es nach der nächsten Anfrage benötigen, kopieren Sie den Text und die Header vorab in Variablen.
- GET/POST Warten Sie auf eine Antwort im laufenden Skript-Thread. Die Gesamtzeit für das Anfordern und Lesen des Körpers beträgt 20 Sekunden. Durch Stoppen des Skripts wird die Wartezeit abgebrochen. HTTP_Body/HTTP_Header erwarte nichts. Der gesamte Körper wird in den Speicher geladen, auch wenn FileStream übertragen wird; Dies ist kein Streaming-Download großer Dateien.
- Der Text wird entsprechend dem Zeichensatz der Antwort dekodiert, bei fehlender/unbekannter Kodierung - UTF-8. Antworten HTTP 4xx/5xx werden ebenfalls gelesen. Wenn ein Netzwerkfehler oder eine Zeitüberschreitung auftritt, schreibt der Client einen Fehler, der Textkörper und die Header werden leer; Try/Catch ersetzt nicht die Prüfung auf die erwartete Antwort. Die Skriptstornierung erstreckt sich noch weiter. Ein Fehler beim Schreiben einer lokalen Datei oder aufgrund eines ungültigen Arguments kann mit Try/Catch abgefangen werden.
- HTTP_Body liest nur den letzten Puffer: Es wiederholt die Anfrage nicht, löscht die Antwort nicht und gibt keine Daten von einem anderen Skript zurück. Verwenden Sie nach dem binären GET MemoryStream.ToArray() oder eine gespeicherte Datei, nicht diesen Textpuffer.

<a name="uo-http_body-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-http_body-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
UO.HTTP_Get("https://example.com/");
object? result = UO.HTTP_Body();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-http_body-1-aktion-nur-mit-erwartetem-text-zulassen--direktes-skript"></a>
#### 1. Aktion nur mit erwartetem Text zulassen – direktes Skript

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

<a name="uo-http_body-2-sammeln-sie-eine-beschreibung-aus-zwei-antworten--skriptfunktion"></a>
#### 2. Sammeln Sie eine Beschreibung aus zwei Antworten – Skriptfunktion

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

<a name="uo-http_body-3-trennen-sie-den-binärstrom-vom-textpuffer--skriptklasse"></a>
#### 3. Trennen Sie den Binärstrom vom Textpuffer – Skriptklasse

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

---

<a name="uo-http_get"></a>
## UO.HTTP_Get

[Українська](UO-Topic-http#uo-http_get) · [Русский](RU-UO-Topic-http#uo-http_get) · [English](EN-UO-Topic-http#uo-http_get) · [Deutsch](DE-UO-Topic-http#uo-http_get) · [Français](FR-UO-Topic-http#uo-http_get) · [Italiano](IT-UO-Topic-http#uo-http_get) · [Español](ES-UO-Topic-http#uo-http_get) · [繁體中文](ZH-TW-UO-Topic-http#uo-http_get) · [日本語](JA-UO-Topic-http#uo-http_get) · [한국어](KO-UO-Topic-http#uo-http_get)

<a name="uo-http_get-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.HTTP_Get(object? arg0);
void UO.HTTP_Get(object? arg0, object? arg1);
```

Lädt Daten auf HTTP/HTTPS. Geeignet zum Lesen von Einstellungen aus Ihrem Dienst oder zum Empfangen einer Datei; verwaltet die Spielverbindung nicht und führt den heruntergeladenen Code nicht aus.

<a name="uo-http_get-parameter"></a>
### Parameter

- `URL` – Erforderlich string: vollständige Adresse http:// oder https://. Ersetzen Sie example.com durch die Adresse Ihres Dienstes. Das Spiel und der Spieleserver werden für diese Anfrage nicht benötigt; Es wird die normale Netzwerkverbindung des Prozesses verwendet und nicht das Spiel-Proxy-Profil.
- `LStream` ist ein optionaler Standard .NET System.IO.Stream, beschreibbar: zum Beispiel neues System.IO.MemoryStream() oder System.IO.File.Create(path). Ohne oder mit 0/null lautet der Text HTTP_Body(). Der Thread erhält die ursprünglichen Bytes. Bei einem durchsuchbaren Stream wird der vorherige Inhalt auf Null zurückgesetzt und die Position vor und nach dem Schreibvorgang wird zu 0; Der nicht suchbare Thread erhält einen Schreibvorgang an der aktuellen Position. Durch das Erstellen von FileStream über File.Create wird die Datei sofort ungültig. Das übergeordnete Verzeichnis muss vorhanden sein. Ein ungeeignetes Argument oder ein schreibgeschützter Stream wird vor der Anfrage abgelehnt.

<a name="uo-http_get-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Das Ergebnis kann nicht als bool, ID oder Anzahl der Bytes verwendet werden. Der Text nach einer normalen Anfrage wird von HTTP_Body() gelesen, die Binärdaten werden aus dem übertragenen Stream gelesen.

<a name="uo-http_get-verhalten"></a>
### Verhalten

- Die letzte Antwort wird nur in der aktuellen Laufzeit des Skripts gespeichert. Das nächste GET/POST dieser Laufzeit ersetzt es; Andere gleichzeitig laufende Skripte ändern daran nichts. Die Antwort wird nicht im Profil gespeichert. Wenn Sie es nach der nächsten Anfrage benötigen, kopieren Sie den Text und die Header vorab in Variablen.
- GET/POST Warten Sie auf eine Antwort im laufenden Skript-Thread. Die Gesamtzeit für das Anfordern und Lesen des Körpers beträgt 20 Sekunden. Durch Stoppen des Skripts wird die Wartezeit abgebrochen. HTTP_Body/HTTP_Header erwarte nichts. Der gesamte Körper wird in den Speicher geladen, auch wenn FileStream übertragen wird; Dies ist kein Streaming-Download großer Dateien.
- Der Text wird entsprechend dem Zeichensatz der Antwort dekodiert, bei fehlender/unbekannter Kodierung - UTF-8. Antworten HTTP 4xx/5xx werden ebenfalls gelesen. Wenn ein Netzwerkfehler oder eine Zeitüberschreitung auftritt, schreibt der Client einen Fehler, der Textkörper und die Header werden leer; Try/Catch ersetzt nicht die Prüfung auf die erwartete Antwort. Die Skriptstornierung erstreckt sich noch weiter. Ein Fehler beim Schreiben einer lokalen Datei oder aufgrund eines ungültigen Arguments kann mit Try/Catch abgefangen werden.
- GET ohne Thread-Updates, Text und Überschriften. GET mit Stream schreibt Bytes, löscht HTTP_Body und speichert Header. Selbst eine leere Antwort/ein Netzwerkfehler ersetzt den Inhalt des Streams durch leere Daten: Um die alte Datei zu speichern, laden Sie sie zunächst auf MemoryStream herunter und überprüfen Sie die Daten.

<a name="uo-http_get-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-http_get-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.HTTP_Get");
UO.HTTP_Get("https://example.com/");
```

<a name="uo-http_get-1-json-konfiguration-mit-bereichsprüfung-lesen--direktes-skript"></a>
#### 1. JSON-Konfiguration mit Bereichsprüfung lesen – direktes Skript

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

<a name="uo-http_get-2-überprüfen-sie-die-binärbytes-vor-dem-speichern-der-datei--skriptfunktion"></a>
#### 2. Überprüfen Sie die Binärbytes vor dem Speichern der Datei – Skriptfunktion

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

<a name="uo-http_get-3-laden-sie-die-binäre-antwort-direkt-in-die-skriptklasse-filestream-herunter"></a>
#### 3. Laden Sie die binäre Antwort direkt in die Skriptklasse FileStream herunter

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

---

<a name="uo-http_header"></a>
## UO.HTTP_Header

[Українська](UO-Topic-http#uo-http_header) · [Русский](RU-UO-Topic-http#uo-http_header) · [English](EN-UO-Topic-http#uo-http_header) · [Deutsch](DE-UO-Topic-http#uo-http_header) · [Français](FR-UO-Topic-http#uo-http_header) · [Italiano](IT-UO-Topic-http#uo-http_header) · [Español](ES-UO-Topic-http#uo-http_header) · [繁體中文](ZH-TW-UO-Topic-http#uo-http_header) · [日本語](JA-UO-Topic-http#uo-http_header) · [한국어](KO-UO-Topic-http#uo-http_header)

<a name="uo-http_header-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.HTTP_Header();
```

Liest die Header der letzten HTTP-Antwort dieses Skripts: zum Beispiel Content-Type, um das deklarierte Datenformat herauszufinden. Dabei handelt es sich nicht um den Antworttext, die Anforderungsheader oder den numerischen Code HTTP.

<a name="uo-http_header-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-http_header-rückgabewert"></a>
### Rückgabewert

string – Zeichenfolgen der Form Name: Wert, getrennt durch CRLF. Vor der ersten Anfrage und nach dem Netzwerkfehler - eine Leerzeile. Die Zeilen HTTP/1.1 200 OK sind nicht hier; Der Statuscode wird nicht durch einen separaten Befehl dargestellt. Die Reihenfolge und Groß-/Kleinschreibung der Namen kann nicht garantiert werden.

<a name="uo-http_header-verhalten"></a>
### Verhalten

- Die letzte Antwort wird nur in der aktuellen Laufzeit des Skripts gespeichert. Das nächste GET/POST dieser Laufzeit ersetzt es; Andere gleichzeitig laufende Skripte ändern daran nichts. Die Antwort wird nicht im Profil gespeichert. Wenn Sie es nach der nächsten Anfrage benötigen, kopieren Sie den Text und die Header vorab in Variablen.
- GET/POST Warten Sie auf eine Antwort im laufenden Skript-Thread. Die Gesamtzeit für das Anfordern und Lesen des Körpers beträgt 20 Sekunden. Durch Stoppen des Skripts wird die Wartezeit abgebrochen. HTTP_Body/HTTP_Header erwarte nichts. Der gesamte Körper wird in den Speicher geladen, auch wenn FileStream übertragen wird; Dies ist kein Streaming-Download großer Dateien.
- Der Text wird entsprechend dem Zeichensatz der Antwort dekodiert, bei fehlender/unbekannter Kodierung - UTF-8. Antworten HTTP 4xx/5xx werden ebenfalls gelesen. Wenn ein Netzwerkfehler oder eine Zeitüberschreitung auftritt, schreibt der Client einen Fehler, der Textkörper und die Header werden leer; Try/Catch ersetzt nicht die Prüfung auf die erwartete Antwort. Die Skriptstornierung erstreckt sich noch weiter. Ein Fehler beim Schreiben einer lokalen Datei oder aufgrund eines ungültigen Arguments kann mit Try/Catch abgefangen werden.
- HTTP_Header kombiniert die Header der Antwort und deren Inhalt. Nach dem binären GET stehen sie ebenfalls zur Verfügung. Der Name sollte ohne Berücksichtigung der Groß-/Kleinschreibung geprüft werden. Content-Type ist eine Serveranweisung, keine Inhaltsprüfung; Führen Sie den heruntergeladenen Text nicht als Code aus.

<a name="uo-http_header-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-http_header-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
UO.HTTP_Get("https://example.com/");
object? result = UO.HTTP_Header();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-http_header-1-antwortheader-ohne-berücksichtigung-der-groß-kleinschreibung-lesen--direktes-skript"></a>
#### 1. Antwortheader ohne Berücksichtigung der Groß-/Kleinschreibung lesen – direktes Skript

**Parameter und Ablauf:**

- Überschriften werden Zeile für Zeile analysiert. Beim Vergleich des Namens des Inhaltstyps wird die Groß-/Kleinschreibung nicht beachtet. Wenn keine Zeichenfolge vorhanden ist, wird eine leere Zeichenfolge zurückgegeben.

```csharp
UO.HTTP_Get("https://example.com/csharp-status");
return ReadHeader(Convert.ToString(UO.HTTP_Header()) ?? "", "Content-Type");

string ReadHeader(string headers, string name)
{
    foreach (string line in headers.Split(new[] { "\r\n", "\n" }, StringSplitOptions.RemoveEmptyEntries))
    {
        int separator = line.IndexOf(':');
        if (separator > 0 && line[..separator].Trim().Equals(name, StringComparison.OrdinalIgnoreCase))
            return line[(separator + 1)..].Trim();
    }
    return "";
}
```

<a name="uo-http_header-2-überprüfen-sie-die-deklarierte-json-content-type--skriptfunktion"></a>
#### 2. Überprüfen Sie die deklarierte JSON Content-Type – Skriptfunktion

**Parameter und Ablauf:**

- Der lokal gespeicherte Headertext wird überprüft. Content-Type selbst garantiert nicht die Richtigkeit von JSON; Überprüfen Sie den Inhalt separat in System.Text.Json.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.HTTP_Get("https://example.com/csharp-status");
    string headers = Convert.ToString(UO.HTTP_Header()) ?? "";
    return headers.Contains("application/json", StringComparison.OrdinalIgnoreCase);
    return null;
}
```

<a name="uo-http_header-3-binäre-antwortheader-speichern--skriptklasse"></a>
#### 3. Binäre Antwortheader speichern – Skriptklasse

**Parameter und Ablauf:**

- GET leitet die Quellbytes an System.IO.MemoryStream weiter. Die letzten Antwortheader lauten immer noch HTTP_Header; Text HTTP_Body für dieses Formular ist leer. Nur die Header werden in der Datei gespeichert.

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
            string headers = Convert.ToString(UO.HTTP_Header()) ?? "";
            System.IO.File.WriteAllText("http-response-headers.txt", headers);
            UO.Print($"Saved response headers; downloaded {data.Length} binary bytes.");
            return headers;
        }

        return null;
    }
}
```

---

<a name="uo-http_post"></a>
## UO.HTTP_Post

[Українська](UO-Topic-http#uo-http_post) · [Русский](RU-UO-Topic-http#uo-http_post) · [English](EN-UO-Topic-http#uo-http_post) · [Deutsch](DE-UO-Topic-http#uo-http_post) · [Français](FR-UO-Topic-http#uo-http_post) · [Italiano](IT-UO-Topic-http#uo-http_post) · [Español](ES-UO-Topic-http#uo-http_post) · [繁體中文](ZH-TW-UO-Topic-http#uo-http_post) · [日本語](JA-UO-Topic-http#uo-http_post) · [한국어](KO-UO-Topic-http#uo-http_post)

<a name="uo-http_post-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.HTTP_Post(object? arg0, object? arg1);
```

Sendet mit der Methode POST einen Text an seinen HTTP-Dienst und gibt den Antworttext zurück. Beispielsweise kann ein Skript einen Routenstopp melden. Dies ist kein vorgefertigter Telegram-/Discord-Befehl: Ihr Protokoll, ihre Autorisierung und ihr Anfrageformat erfordern separate Unterstützung.

<a name="uo-http_post-parameter"></a>
### Parameter

- `URL` – Erforderlich string: vollständige Adresse http:// oder https://. Ersetzen Sie example.com durch die Adresse Ihres Dienstes. Das Spiel und der Spieleserver werden für diese Anfrage nicht benötigt; Es wird die normale Netzwerkverbindung des Prozesses verwendet und nicht das Spiel-Proxy-Profil.
- `PostData` – Obligatorisch string mit Anforderungstext. Gesendet von UTF-8 mit Content-Type: text/plain; charset=utf-8. Es gibt keine automatische Formularkodierung und Umstellung auf application/json. System.Text.Json.JsonSerializer.Serialize generiert nur Text: Der Beispielserver sollte JSON genau als Text/Plain akzeptieren. Mit diesen Befehlen können Sie keine benutzerdefinierten Header konfigurieren.

<a name="uo-http_post-rückgabewert"></a>
### Rückgabewert

string – Antworttext; es ist auch über HTTP_Body() zugänglich. Dies ist nicht bool und nicht der Code HTTP. Eine leere Zeichenfolge weist nicht auf einen Fehler hin, eine nicht leere Zeichenfolge weist jedoch nicht auf den Erfolg des Vorgangs auf dem Server hin.

<a name="uo-http_post-verhalten"></a>
### Verhalten

- Die letzte Antwort wird nur in der aktuellen Laufzeit des Skripts gespeichert. Das nächste GET/POST dieser Laufzeit ersetzt es; Andere gleichzeitig laufende Skripte ändern daran nichts. Die Antwort wird nicht im Profil gespeichert. Wenn Sie es nach der nächsten Anfrage benötigen, kopieren Sie den Text und die Header vorab in Variablen.
- GET/POST Warten Sie auf eine Antwort im laufenden Skript-Thread. Die Gesamtzeit für das Anfordern und Lesen des Körpers beträgt 20 Sekunden. Durch Stoppen des Skripts wird die Wartezeit abgebrochen. HTTP_Body/HTTP_Header erwarte nichts. Der gesamte Körper wird in den Speicher geladen, auch wenn FileStream übertragen wird; Dies ist kein Streaming-Download großer Dateien.
- Der Text wird entsprechend dem Zeichensatz der Antwort dekodiert, bei fehlender/unbekannter Kodierung - UTF-8. Antworten HTTP 4xx/5xx werden ebenfalls gelesen. Wenn ein Netzwerkfehler oder eine Zeitüberschreitung auftritt, schreibt der Client einen Fehler, der Textkörper und die Header werden leer; Try/Catch ersetzt nicht die Prüfung auf die erwartete Antwort. Die Skriptstornierung erstreckt sich noch weiter. Ein Fehler beim Schreiben einer lokalen Datei oder aufgrund eines ungültigen Arguments kann mit Try/Catch abgefangen werden.
- POST aktualisiert den Text und die Header und gibt denselben Text als Zeichenfolge zurück. Wiederholen Sie POST nicht automatisch, nur weil die Antwort leer ist: Der Server hat die Aktion möglicherweise bereits ausgeführt. Die Akzeptanz-/Statusprüfung in den Beispielen ist eine Vereinbarung mit Ihrem Dienst und kein eingebautes Zeichen für den HTTP-Erfolg.

<a name="uo-http_post-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-http_post-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.HTTP_Post("https://example.com/", "Hello from C#");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-http_post-1-überprüfen-sie-die-vereinbarte-antwort-des-dienstes--direktskript"></a>
#### 1. Überprüfen Sie die vereinbarte Antwort des Dienstes – Direktskript

**Parameter und Ablauf:**

- Der Dienst akzeptiert den Text „Route gestoppt“ und antwortet nach Vereinbarung mit „Akzeptiert“. Main gibt true nur mit diesem Text zurück; Dies ist eine Überprüfung des Protokolls Ihres Dienstes, keine Überprüfung des HTTP-Codes.
- Die example.com-Adressen dienen der Veranschaulichung und bieten keinen solchen Dienst. Ersetzen Sie sie durch Ihre eigenen; Das Ausführen des Beispiels führt zu einer echten HTTP-Abfrage. Das Beispiel führt keine Spielaktionen aus.

```csharp
var reply = UO.HTTP_Post("https://example.com/C#-event", "Route stopped");
return Truth(TrimText(reply) == "accepted");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

<a name="uo-http_post-2-serialisierte-json-antwort-senden-und-json-antwort-analysieren--skriptfunktion"></a>
#### 2. Serialisierte JSON-Antwort senden und JSON-Antwort analysieren – Skriptfunktion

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

<a name="uo-http_post-3-antwort-bis-zur-nächsten-anfrage-speichern--skriptklasse"></a>
#### 3. Antwort bis zur nächsten Anfrage speichern – Skriptklasse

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

---

<a name="uo-messenger"></a>
## UO.Messenger

[Українська](UO-Topic-http#uo-messenger) · [Русский](RU-UO-Topic-http#uo-messenger) · [English](EN-UO-Topic-http#uo-messenger) · [Deutsch](DE-UO-Topic-http#uo-messenger) · [Français](FR-UO-Topic-http#uo-messenger) · [Italiano](IT-UO-Topic-http#uo-messenger) · [Español](ES-UO-Topic-http#uo-messenger) · [繁體中文](ZH-TW-UO-Topic-http#uo-messenger) · [日本語](JA-UO-Topic-http#uo-messenger) · [한국어](KO-UO-Topic-http#uo-messenger)

<a name="uo-messenger-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.Messenger(object? arg0);
```

Erstellt ein Objekt für Textbenachrichtigungen und den Empfang von Telegram-, Discord- oder Viber-Nachrichten. Beispielsweise könnte das Skript das Ende der Ressourcensammlung signalisieren oder nach einer Stoppanforderung eines vorab festgelegten Benutzers suchen. Durch das Erstellen eines Objekts wird der Bot noch nicht verbunden und es wird nichts gesendet.

<a name="uo-messenger-parameter"></a>
### Parameter

- `provider` - string: „Telegram“, „Discord“ oder „Viber“; Der Fall ist nicht wichtig. Andere Werte verursachen einen Fehler.

<a name="uo-messenger-rückgabewert"></a>
### Rückgabewert

Objekt Messenger. Dies ist nicht bool und nicht ID. ID Nachrichten, Absender und Chats in diesem Objekt sind immer string: mit Strings vergleichen, nicht über Convert.ToInt32/Convert.ToDouble konvertieren.

<a name="uo-messenger-verhalten"></a>
### Verhalten

- `Provider() → string`; `Connected() → 1/0` (true/false): Anbieter und Ergebnis der letzten Autorisierungsprüfung. Connected garantiert derzeit keine Internetverfügbarkeit.
- `Connect(token) → null`: prüft den Bot-Token; `ConnectFromFile(path) → null`: Liest UTF-8-Token aus der Datei bis zu 1024 Bytes. Der relative Pfad wird aus dem aktuellen Skriptordner berechnet. Für die erneute Verbindung ist Disconnect erforderlich. Fehler können mit Try/Catch abgefangen werden.
- `Disconnect() → null`: stoppt den lokalen Empfang, löscht Token und Cursor; Das Objekt kann wieder verbunden werden. `Dispose() → null`: Schließt das Objekt vollständig.
- `SendMessage(text, recipient) → string`: ID Nachricht empfangen. Parameter - Text- und String-Chat ID Telegram, Kanal ID Discord oder ID Viber-Abonnent. Längenbegrenzungen: jeweils 4096/2000/7000; auch Viber JSON ≤30000 Bytes. Leertext ist verboten. Discord erstellt keine Erwähnungen aller Personen/Rollen.
- `WatchChannel(channelId) → null`: Discord, merkt sich die aktuell letzte Nachricht und liest nur die nachfolgenden. `WatchChannel(channelId, afterMessageId) → null`: beginnt nach der angegebenen Zeichenfolge ID; „0“ beinhaltet den Verlauf. Bis zu 32 Kanäle pro Objekt.
- `Receive(timeoutSeconds) → Array`; `Receive()`: 0 Zeitüberschreitung. Bereich 0..20 Sekunden; Ein leeres Array bedeutet, dass keine Textnachrichten verfügbar sind. Telegram verwendet long-Polling, Discord fragt ausgewählte Kanäle ab, Viber liest die Webhook-Warteschlange. Die Netzwerkanfrage kann bis zu 30 Sekunden dauern.
- Jeweils MessengerMessage: `Id()`, `SenderId()`, `SenderName()`, `ChatId()`, `Text()` → string. Ein Telegram-Beitrag von einem Kanal darf nicht SenderId haben. Anhänge, Nicht-Text-Ereignisse und Discord-Nachrichten von Bots werden nicht zurückgegeben.
- `RetryAfter() → int`: wie viele Sekunden nach der Einschränkung des Dienstes gewartet werden soll. Vor Ablauf dieser Frist werden neue HTTP-Anfragen nicht ausgeführt. Das Senden nach einem Fehler wird nicht automatisch wiederholt: Möglicherweise hat der Server die Nachricht bereits empfangen.
- `StartReceiver(localPort, publicHttpsUrl) → int`: Nur Viber; Port 1..65535, gibt den belegten lokalen Port zurück. Die öffentliche HTTPS-Adresse muss mit /viber/ enden und POST an 127.0.0.1:port/viber/ mit dem Originaltext und dem Signaturheader im Voraus weiterleiten. Die Methode registriert einen Webhook bei Viber.
- Sie benötigen ein Bot-Token, kein persönliches Kontopasswort. Telegramm mit einem vorhandenen Webhook wird abgelehnt, ohne ihn zu entfernen. Discord erfordert Lese-/Sendeberechtigungen für den Kanal und MESSAGE_CONTENT für barrierefreien Text; Viber sendet an abonnierte Benutzer.
- Empfangen speichert den Cursor erst, nachdem der gesamte Stapel analysiert wurde. Telegram/Discord gibt bis zu 100 Einträge pro Anfrage zurück; Rufen Sie „Receive“ für nachfolgende Pakete erneut auf. Discord ohne das zweite Argument WatchChannel überspringt die alte Geschichte.
- Viber prüft den HMAC-SHA256 des Quellkörpers. Warteschlange – 100-Nachrichten, wiederholt ID werden für die letzten 2048-Zustellungen gespeichert; Überlauf ergibt HTTP 503 für einen erneuten Versuch durch den Dienst. Sie benötigen einen HTTPS-Proxy mit Content-Length; Chunked-Anfragen bei lokaler Eingabe werden abgelehnt.
- Das Token wird nicht im Connect-Profil, im Fehlertext oder im Argumentverlauf aufgezeichnet. Verwenden Sie ConnectFromFile, um zu vermeiden, dass es in Skriptvariablen gespeichert wird, die für den Debugger sichtbar sind. Veröffentlichen Sie keine Tokendateien.
- Erstellen Sie ein Objekt innerhalb einer Prozedur. Nicht mehr als 32 gleichzeitig; Mit/Entsorgen wird es früher freigegeben. Wenn ein Skript abgeschlossen wird, fehlschlägt oder stoppt, werden alle seine Messenger-Objekte geschlossen. Durch das Schließen des Viber-Receivers wird der Webhook nicht aus dem Dienst gelöscht.
- Dies ist eine Textschnittstelle: Sie führt den empfangenen Text nicht als Code aus und verbindet keine Spielkonten. Die Bedingungen für das Vertrauen des Absenders werden vom Skript selbst festgelegt.

<a name="uo-messenger-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-messenger-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

```csharp
dynamic messenger = UO.Messenger("telegram");
UO.Print(messenger.Provider());
messenger.Dispose();
```

<a name="uo-messenger-1-telegramm-benachrichtigung-nach-abschluss-der-arbeiten--direktskript"></a>
#### 1. Telegramm: Benachrichtigung nach Abschluss der Arbeiten – Direktskript

**Parameter und Ablauf:**

- Platzieren Sie telegram-token.txt neben dem Skript und ersetzen Sie 12345678 durch Ihren Chat ID. Das Beispiel sendet eine Benachrichtigung und gibt die Zeichenfolge ID zurück; Der Empfang einer Serverantwort bestätigt nicht das menschliche Lesen.
- Sie benötigen Ihre eigenen Bot-Einstellungen. Beispiele werden mit lokalen Testantworten getestet; Sie wurden nicht an echte Benutzer gesendet.

```csharp
var bot = UO.Messenger("telegram");
using (var resource = bot)
{
    bot.ConnectFromFile("telegram-token.txt");
    var messageId = bot.SendMessage("Harvest finished", "12345678");
    return messageId;
}
```

<a name="uo-messenger-2-discord-anforderung-des-ausgewählten-benutzers-stoppen--skriptfunktion"></a>
#### 2. Discord: Anforderung des ausgewählten Benutzers stoppen – Skriptfunktion

**Parameter und Ablauf:**

- Geben Sie Ihren Kanal und den zulässigen Absender ID ein. true bedeutet, dass dieser Scheck den Textstopp von ihm erhalten hat; Das Beispiel selbst stoppt die Bewegung nicht. Dieses Ergebnis kann in Ihrer eigenen Arbeitszyklusbedingung verwendet werden.
- Sie benötigen Ihre eigenen Bot-Einstellungen. Beispiele werden mit lokalen Testantworten getestet; Sie wurden nicht an echte Benutzer gesendet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bot = UO.Messenger("discord");
    using (var resource = bot)
    {
        bot.ConnectFromFile("discord-token.txt");
        bot.WatchChannel("123456789012345678");
        var messages = bot.Receive(5);
        foreach (var message in messages)
        {
            if (Truth(message.SenderId() == "987654321098765432") && Truth(Convert.ToString(TrimText(message.Text())) == "stop"))
            {
                return true;
            }
        }

        return false;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

<a name="uo-messenger-3-empfängereinstellungen-aus-der-json-datei-laden--skriptklasse"></a>
#### 3. Empfängereinstellungen aus der JSON-Datei laden – Skriptklasse

**Parameter und Ablauf:**

- System.Text.Json liest den lokalen Port/publicUrl. Das Token wird in einer separaten lokalen Datei gespeichert; Tatsächliche Versendungen werden in diesem Beispiel nicht durchgeführt. Es wird auf vertrauenswürdiges SenderId geprüft, nicht auf beliebigen eingehenden Text.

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
        var settingsDocument = System.Text.Json.JsonDocument.Parse(System.IO.File.ReadAllText("viber-settings.json"));
        using (settingsDocument)
        {
            var settings = settingsDocument.RootElement;
            var bot = UO.Messenger("viber");
            using (var resource = bot)
            {
                bot.ConnectFromFile("viber-token.txt");
                bot.StartReceiver(settings.GetProperty("port").GetInt32(), settings.GetProperty("publicUrl").GetString());
                var messages = bot.Receive(5);
                foreach (var message in messages)
                {
                    if (Truth(message.SenderId() == "trusted-subscriber-id"))
                    {
                        return message.Text();
                    }
                }

                return "";
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
