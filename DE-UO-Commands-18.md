# UO-Befehle 18

<a name="entry-api-uo-lastmessage"></a>

[Українська](UO-Commands-21#entry-api-uo-lastmessage) · [Русский](RU-UO-Commands-21#entry-api-uo-lastmessage) · [English](EN-UO-Commands-16#entry-api-uo-lastmessage) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lastmessage) · [Français](FR-UO-Commands-18#entry-api-uo-lastmessage) · [Italiano](IT-UO-Commands-17#entry-api-uo-lastmessage) · [Español](ES-UO-Commands-17#entry-api-uo-lastmessage) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lastmessage) · [日本語](JA-UO-Commands-19#entry-api-uo-lastmessage) · [한국어](KO-UO-Commands-18#entry-api-uo-lastmessage)

<a name="entry-api-uo-lastmessage-uolastmessage"></a>
## UO.LastMessage

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-lastmessage-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.LastMessage();
```

Liest den Text des neuesten lokalen Protokolleintrags.

<a name="entry-api-uo-lastmessage-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-lastmessage-rückgabewert"></a>
### Rückgabewert

string – Text des neuen Eintrags; leere Zeichenfolge, wenn kein Protokoll vorhanden ist oder der Eintrag selbst leeren Text enthält.

<a name="entry-api-uo-lastmessage-verhalten"></a>
### Verhalten

- Dieser Getter liest den neuen Eintrag, behält aber die alte Auswahl GetFoundedText/Line* bei. Um den neuesten Eintrag auszuwählen, verwenden Sie LastJournalMessage oder Journal (0).
- Primärverzeichnis: https://forum.yoko.com.ua/viewtopic.php?p=27633.

<a name="entry-api-uo-lastmessage-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-lastmessage-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.LastMessage();
UO.Print("LastMessage: " + Convert.ToString(result));
```

<a name="entry-api-uo-lastmessage-1-text-lesen-und-speichern--direktskript"></a>
#### 1. Text lesen und speichern – Direktskript

**Parameter und Ablauf:**

- Es gibt keine Argumente; text kopiert die aktuelle letzte Zeile.
- Der Ausdruck nach dem Lesen kann selbst zur letzten Nachricht werden.

```csharp
var text = UO.LastMessage();
UO.Print(text);
```

<a name="entry-api-uo-lastmessage-2-teilzeichenfolge-prüfen--skriptfunktion"></a>
#### 2. Teilzeichenfolge prüfen – Skriptfunktion

**Parameter und Ablauf:**

- FindText gibt die Position von 1 oder 0 zurück. Es wird nur die letzte Zeile überprüft.
- Um das gesamte Protokoll zu durchsuchen, verwenden Sie InJournal.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.LastMessage();
    if (Truth(FindText(text, "bank") > 0))
    {
        UO.Print("Text contains bank");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

<a name="entry-api-uo-lastmessage-3-mit-suchergebnis-vergleichen--skriptklasse"></a>
#### 3. Mit Suchergebnis vergleichen – Skriptklasse

**Parameter und Ablauf:**

- Der übereinstimmende Wert wird gespeichert, bis der letzte gelesen wird, sodass er sich bei einer neuen Auswahl nicht ändert.
- Die letzte Nachricht kann sich von der gefundenen unterscheiden; gefunden > 0 bedeutet erfolgreiche Suche.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var found = UO.InJournal("needle");
        var matched = UO.GetFoundedText();
        var latest = UO.LastMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lastmessage-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-lastmessage-uolastmessage--uolastmessage"></a>
#### `UO.LastMessage()` — `UO.LastMessage()`

**Parameter:** Keine Parameter.

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.LastMessage`](DE-Runtime-Helpers-F#helper-fee22eee2bf104fb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastMessage`](DE-Runtime-Helpers-1#helper-11649e9542d02552): `bridge.LastMessage()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string LastMessage() => bridge.LastMessage();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststatus"></a>

[Українська](UO-Commands-21#entry-api-uo-laststatus) · [Русский](RU-UO-Commands-21#entry-api-uo-laststatus) · [English](EN-UO-Commands-16#entry-api-uo-laststatus) · [Deutsch](DE-UO-Commands-18#entry-api-uo-laststatus) · [Français](FR-UO-Commands-18#entry-api-uo-laststatus) · [Italiano](IT-UO-Commands-17#entry-api-uo-laststatus) · [Español](ES-UO-Commands-17#entry-api-uo-laststatus) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-laststatus) · [日本語](JA-UO-Commands-19#entry-api-uo-laststatus) · [한국어](KO-UO-Commands-18#entry-api-uo-laststatus)

<a name="entry-api-uo-laststatus-uolaststatus"></a>
## UO.LastStatus

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-laststatus-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.LastStatus();
```

Gibt serial des letzten Objekts zurück, für das der Client den Status akzeptiert hat.

<a name="entry-api-uo-laststatus-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-laststatus-rückgabewert"></a>
### Rückgabewert

int ist 32 Bit serial, nicht type und nicht das logische Ergebnis. 0: Noch kein akzeptierter Status oder die Welt wurde gelöscht. Das höchstwertige Bit bleibt erhalten; eine negative Zahl kann auch serial darstellen. Überprüfen Sie != 0, nicht > 0 und nicht == true.

<a name="entry-api-uo-laststatus-verhalten"></a>
### Verhalten

- Keine Parameter. Beim Lesen werden keine Pakete gesendet, kein Fenster geöffnet und es wird nicht auf eine Antwort gewartet. UO.GetStatus(id), RequestStats und UpdateObject fordern nur Daten an: Senden ändert sich nicht LastStatus.
- Das empfangene Paket 0x11 speichert serial und das vom Client bekannte X/Y zusammen in World für alle Skripte. Ein unbekanntes/zerstörtes Objekt und ein unvollständiges Basispaket ersetzen den Eintrag nicht. Nachfolgende Pakete anderer Objekte können es ersetzen.
- X/Y ist eine Momentaufnahme der Entität zum Zeitpunkt des Empfangs, nicht die aktuelle Position. Für mobile sind dies Weltzellen; Bei einem Gegenstand in einem Container könnten dies die Koordinaten des Inhalts sein. Das Statuspaket selbst übermittelt nicht X/Y. Das Verschieben/Entfernen eines Objekts nach dem Empfang verändert das Bild nicht; World.Clear setzt es zurück. Für die aktuellen Koordinaten eines vorhandenen Features verwenden Sie GetX/GetY.
- Einzelne Aufrufe bilden keinen atomaren Snapshot; Der Server kann den Datensatz zwischen ihnen aktualisieren. Die Gleichheit serial beweist keine neue Antwort speziell auf Ihre Frage. laststatus ohne Klammern ist ein integrierter Live-Wert, wenn das Skript ihn nicht mit einer Variablen überschrieben hat; UO.LastStatus() ist eine registrierte Funktion.

<a name="entry-api-uo-laststatus-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-laststatus-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.LastStatus();
UO.Print("LastStatus: " + Convert.ToString(result));
```

<a name="entry-api-uo-laststatus-1-letzten-wert-lesen--direktes-skript"></a>
#### 1. Letzten Wert lesen – direktes Skript

**Parameter und Ablauf:**

- Der Wert wird einmal gelesen. Für serial behält HEX die praktische Hexadezimalschreibweise bei; für die Koordinate Convert.ToString gibt die Zahl aus. Der Aufruf wählt kein Objekt aus.

```csharp
var value = UO.LastStatus();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-laststatus-2-status-abfragen-und-bekannte-daten-auslesen--script-funktion"></a>
#### 2. Status abfragen und bekannte Daten auslesen – Script-Funktion

**Parameter und Ablauf:**

- Betreff – serial self. 500 ist eine Pause in Millisekunden, die nur als Beispiel ausgewählt wird. Eine Antwort ist nicht garantiert: Es wird der aktuelle Datensatz angezeigt, der alt bleiben oder zu einem anderen Objekt gehören könnte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatus();
        UO.Print("Known value: " + Hex(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-laststatus-3-vollständiger-helfer-readsavedstatus--skriptklasse"></a>
#### 3. Vollständiger Helfer ReadSavedStatus – Skriptklasse

**Parameter und Ablauf:**

- expectedId - serial, gespeichert im Hauptmenü. Der Helfer wird unten vollständig definiert; -1 bedeutet, dass der ausgewählte Eintrag nicht mehr existiert und nicht das Ergebnis des Befehls selbst ist. Vorher/Nachher-Prüfung reduziert das Risiko der Vermischung von Objekten, garantiert jedoch keine Atomizität bei der Aktualisierung derselben serial.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatus();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststatus-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-laststatus-uolaststatus--uolaststatus"></a>
#### `UO.LastStatus()` — `UO.LastStatus()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-4229dc78479af25d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](DE-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "laststatus": return new InjectionValue(bridge.LastStatus);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststatusx"></a>

[Українська](UO-Commands-21#entry-api-uo-laststatusx) · [Русский](RU-UO-Commands-21#entry-api-uo-laststatusx) · [English](EN-UO-Commands-17#entry-api-uo-laststatusx) · [Deutsch](DE-UO-Commands-18#entry-api-uo-laststatusx) · [Français](FR-UO-Commands-18#entry-api-uo-laststatusx) · [Italiano](IT-UO-Commands-17#entry-api-uo-laststatusx) · [Español](ES-UO-Commands-18#entry-api-uo-laststatusx) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-laststatusx) · [日本語](JA-UO-Commands-19#entry-api-uo-laststatusx) · [한국어](KO-UO-Commands-18#entry-api-uo-laststatusx)

<a name="entry-api-uo-laststatusx-uolaststatusx"></a>
## UO.LastStatusX

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-laststatusx-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.LastStatusX();
```

Gibt die gespeicherte X-Koordinate des zuletzt akzeptierten Statusobjekts zurück.

<a name="entry-api-uo-laststatusx-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-laststatusx-rückgabewert"></a>
### Rückgabewert

int ist die gespeicherte Koordinate von X, kein Pixel des Statusfensters und nicht bool. Vor dem ersten Status oder nach dem Löschen der Welt – 0; Die Koordinate 0 selbst ist ebenfalls akzeptabel. Markieren Sie UO.LastStatus(), um zwischen fehlenden Einträgen zu unterscheiden.

<a name="entry-api-uo-laststatusx-verhalten"></a>
### Verhalten

- Keine Parameter. Beim Lesen werden keine Pakete gesendet, kein Fenster geöffnet und es wird nicht auf eine Antwort gewartet. UO.GetStatus(id), RequestStats und UpdateObject fordern nur Daten an: Senden ändert sich nicht LastStatus.
- Das empfangene Paket 0x11 speichert serial und das vom Client bekannte X/Y zusammen in World für alle Skripte. Ein unbekanntes/zerstörtes Objekt und ein unvollständiges Basispaket ersetzen den Eintrag nicht. Nachfolgende Pakete anderer Objekte können es ersetzen.
- X/Y ist eine Momentaufnahme der Entität zum Zeitpunkt des Empfangs, nicht die aktuelle Position. Für mobile sind dies Weltzellen; Bei einem Gegenstand in einem Container könnten dies die Koordinaten des Inhalts sein. Das Statuspaket selbst übermittelt nicht X/Y. Das Verschieben/Entfernen eines Objekts nach dem Empfang verändert das Bild nicht; World.Clear setzt es zurück. Für die aktuellen Koordinaten eines vorhandenen Features verwenden Sie GetX/GetY.
- Einzelne Aufrufe bilden keinen atomaren Snapshot; Der Server kann den Datensatz zwischen ihnen aktualisieren. Die Gleichheit serial beweist keine neue Antwort speziell auf Ihre Frage. laststatus ohne Klammern ist ein integrierter Live-Wert, wenn das Skript ihn nicht mit einer Variablen überschrieben hat; UO.LastStatus() ist eine registrierte Funktion.

<a name="entry-api-uo-laststatusx-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-laststatusx-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.LastStatusX();
UO.Print("LastStatusX: " + Convert.ToString(result));
```

<a name="entry-api-uo-laststatusx-1-letzten-wert-lesen--direktes-skript"></a>
#### 1. Letzten Wert lesen – direktes Skript

**Parameter und Ablauf:**

- Der Wert wird einmal gelesen. Für serial behält HEX die praktische Hexadezimalschreibweise bei; für die Koordinate Convert.ToString gibt die Zahl aus. Der Aufruf wählt kein Objekt aus.

```csharp
var value = UO.LastStatusX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-laststatusx-2-status-abfragen-und-bekannte-daten-auslesen--script-funktion"></a>
#### 2. Status abfragen und bekannte Daten auslesen – Script-Funktion

**Parameter und Ablauf:**

- Betreff – serial self. 500 ist eine Pause in Millisekunden, die nur als Beispiel ausgewählt wird. Eine Antwort ist nicht garantiert: Es wird der aktuelle Datensatz angezeigt, der alt bleiben oder zu einem anderen Objekt gehören könnte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusX();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-laststatusx-3-vollständiger-helfer-readsavedstatus--skriptklasse"></a>
#### 3. Vollständiger Helfer ReadSavedStatus – Skriptklasse

**Parameter und Ablauf:**

- expectedId - serial, gespeichert im Hauptmenü. Der Helfer wird unten vollständig definiert; -1 bedeutet, dass der ausgewählte Eintrag nicht mehr existiert und nicht das Ergebnis des Befehls selbst ist. Vorher/Nachher-Prüfung reduziert das Risiko der Vermischung von Objekten, garantiert jedoch keine Atomizität bei der Aktualisierung derselben serial.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusX();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststatusx-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-laststatusx-uolaststatusx--uolaststatusx"></a>
#### `UO.LastStatusX()` — `UO.LastStatusX()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.LastStatusX`](DE-Runtime-Helpers-5#helper-5a7c58019c9a3e56).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.LastStatus)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](DE-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int LastStatusX() => bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusX : bridge.GetX(bridge.LastStatus);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststatusy"></a>

[Українська](UO-Commands-21#entry-api-uo-laststatusy) · [Русский](RU-UO-Commands-21#entry-api-uo-laststatusy) · [English](EN-UO-Commands-17#entry-api-uo-laststatusy) · [Deutsch](DE-UO-Commands-18#entry-api-uo-laststatusy) · [Français](FR-UO-Commands-18#entry-api-uo-laststatusy) · [Italiano](IT-UO-Commands-17#entry-api-uo-laststatusy) · [Español](ES-UO-Commands-18#entry-api-uo-laststatusy) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-laststatusy) · [日本語](JA-UO-Commands-19#entry-api-uo-laststatusy) · [한국어](KO-UO-Commands-18#entry-api-uo-laststatusy)

<a name="entry-api-uo-laststatusy-uolaststatusy"></a>
## UO.LastStatusY

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-laststatusy-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.LastStatusY();
```

Gibt die gespeicherte Y-Koordinate des zuletzt akzeptierten Statusobjekts zurück.

<a name="entry-api-uo-laststatusy-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-laststatusy-rückgabewert"></a>
### Rückgabewert

int ist die gespeicherte Koordinate von Y, kein Pixel des Statusfensters und nicht bool. Vor dem ersten Status oder nach dem Löschen der Welt – 0; Die Koordinate 0 selbst ist ebenfalls akzeptabel. Markieren Sie UO.LastStatus(), um zwischen fehlenden Einträgen zu unterscheiden.

<a name="entry-api-uo-laststatusy-verhalten"></a>
### Verhalten

- Keine Parameter. Beim Lesen werden keine Pakete gesendet, kein Fenster geöffnet und es wird nicht auf eine Antwort gewartet. UO.GetStatus(id), RequestStats und UpdateObject fordern nur Daten an: Senden ändert sich nicht LastStatus.
- Das empfangene Paket 0x11 speichert serial und das vom Client bekannte X/Y zusammen in World für alle Skripte. Ein unbekanntes/zerstörtes Objekt und ein unvollständiges Basispaket ersetzen den Eintrag nicht. Nachfolgende Pakete anderer Objekte können es ersetzen.
- X/Y ist eine Momentaufnahme der Entität zum Zeitpunkt des Empfangs, nicht die aktuelle Position. Für mobile sind dies Weltzellen; Bei einem Gegenstand in einem Container könnten dies die Koordinaten des Inhalts sein. Das Statuspaket selbst übermittelt nicht X/Y. Das Verschieben/Entfernen eines Objekts nach dem Empfang verändert das Bild nicht; World.Clear setzt es zurück. Für die aktuellen Koordinaten eines vorhandenen Features verwenden Sie GetX/GetY.
- Einzelne Aufrufe bilden keinen atomaren Snapshot; Der Server kann den Datensatz zwischen ihnen aktualisieren. Die Gleichheit serial beweist keine neue Antwort speziell auf Ihre Frage. laststatus ohne Klammern ist ein integrierter Live-Wert, wenn das Skript ihn nicht mit einer Variablen überschrieben hat; UO.LastStatus() ist eine registrierte Funktion.

<a name="entry-api-uo-laststatusy-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-laststatusy-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.LastStatusY();
UO.Print("LastStatusY: " + Convert.ToString(result));
```

<a name="entry-api-uo-laststatusy-1-letzten-wert-lesen--direktes-skript"></a>
#### 1. Letzten Wert lesen – direktes Skript

**Parameter und Ablauf:**

- Der Wert wird einmal gelesen. Für serial behält HEX die praktische Hexadezimalschreibweise bei; für die Koordinate Convert.ToString gibt die Zahl aus. Der Aufruf wählt kein Objekt aus.

```csharp
var value = UO.LastStatusY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-laststatusy-2-status-abfragen-und-bekannte-daten-auslesen--script-funktion"></a>
#### 2. Status abfragen und bekannte Daten auslesen – Script-Funktion

**Parameter und Ablauf:**

- Betreff – serial self. 500 ist eine Pause in Millisekunden, die nur als Beispiel ausgewählt wird. Eine Antwort ist nicht garantiert: Es wird der aktuelle Datensatz angezeigt, der alt bleiben oder zu einem anderen Objekt gehören könnte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusY();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-laststatusy-3-vollständiger-helfer-readsavedstatus--skriptklasse"></a>
#### 3. Vollständiger Helfer ReadSavedStatus – Skriptklasse

**Parameter und Ablauf:**

- expectedId - serial, gespeichert im Hauptmenü. Der Helfer wird unten vollständig definiert; -1 bedeutet, dass der ausgewählte Eintrag nicht mehr existiert und nicht das Ergebnis des Befehls selbst ist. Vorher/Nachher-Prüfung reduziert das Risiko der Vermischung von Objekten, garantiert jedoch keine Atomizität bei der Aktualisierung derselben serial.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusY();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststatusy-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-laststatusy-uolaststatusy--uolaststatusy"></a>
#### `UO.LastStatusY()` — `UO.LastStatusY()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.LastStatusY`](DE-Runtime-Helpers-B#helper-b61438d97552e9e3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.LastStatus)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastStatus`](DE-Runtime-Helpers-3#helper-39519c232bd67abc): `bridge.LastStatus`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int LastStatusY() => bridge is IStatusSnapshotBridge snapshot ? snapshot.LastStatusY : bridge.GetY(bridge.LastStatus);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-laststepquseddoor"></a>

<a name="entry-api-uo-laststepquseddoor-uolaststepquseddoor"></a>
## UO.LastStepQUsedDoor

[Українська](UO-Topic-movement#uo-laststepquseddoor) · [Русский](RU-UO-Topic-movement#uo-laststepquseddoor) · [English](EN-UO-Topic-movement#uo-laststepquseddoor) · [Deutsch](DE-UO-Topic-movement#uo-laststepquseddoor) · [Français](FR-UO-Topic-movement#uo-laststepquseddoor) · [Italiano](IT-UO-Topic-movement#uo-laststepquseddoor) · [Español](ES-UO-Topic-movement#uo-laststepquseddoor) · [繁體中文](ZH-TW-UO-Topic-movement#uo-laststepquseddoor) · [日本語](JA-UO-Topic-movement#uo-laststepquseddoor) · [한국어](KO-UO-Topic-movement#uo-laststepquseddoor)

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-c-signaturen"></a>
<a name="entry-api-uo-laststepquseddoor-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LastStepQUsedDoor();
dynamic UO.LastStepQUsedDoor(object? value);
```

Liest oder ändert manuell das Flag für den Türöffnungsversuch des letzten StepQ-Befehls.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-parameter"></a>
<a name="entry-api-uo-laststepquseddoor-parameter"></a>
### Parameter

- `value` – Optionale Ganzzahl. Genau diese Zahl wird mit dem Argument gespeichert; Ohne Argument wird der Lesevorgang durchgeführt.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-rückgabewert"></a>
<a name="entry-api-uo-laststepquseddoor-rückgabewert"></a>
### Rückgabewert

int – gespeicherte Markierung. Das übliche StepQ setzt es auf 0 zurück und zeichnet, wenn moveOpenDoor aktiviert ist, das Ergebnis von TryOpenDoorForStep auf: 1, wenn ein Versuch erkannt wird, andernfalls 0. Das manuelle Formular erlaubt andere Nummern. Dies ist keine serial-Tür oder Bestätigung ihrer Öffnung.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-verhalten"></a>
<a name="entry-api-uo-laststepquseddoor-verhalten"></a>
### Verhalten

- Die Prüfung liest den Türstatus nicht vom Server. Der Fallback-Aufruf OpenDoor verändert die Nullmarke nicht.
- Wenn StepQ aufgrund der Verbindung/Ausdauer vorzeitig fehlschlägt, ist der Reset noch nicht durchgeführt, sodass der vorherige Wert möglicherweise bestehen bleibt.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-eigenständige-c-skripte"></a>
<a name="entry-api-uo-laststepquseddoor-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-einfaches-beispiel"></a>
<a name="entry-api-uo-laststepquseddoor-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LastStepQUsedDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-1-lesemarkierung--direktes-skript"></a>
<a name="entry-api-uo-laststepquseddoor-1-lesemarkierung--direktes-skript"></a>
#### 1. Lesemarkierung – direktes Skript

**Parameter und Ablauf:**

- Ohne Argumente wird die gespeicherte Nummer gelesen.
- Verwenden Sie es nicht wie ID für UseObject.

```csharp
UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-2-vor-dem-ausführen-eines-schrittes-zurücksetzen--skriptfunktion"></a>
<a name="entry-api-uo-laststepquseddoor-2-vor-dem-ausführen-eines-schrittes-zurücksetzen--skriptfunktion"></a>
#### 2. Vor dem Ausführen eines Schrittes zurücksetzen – Skriptfunktion

**Parameter und Ablauf:**

- value=0 löscht die vorherige Markierung. Richtung=2 — E; run=false.
- Das StepQ-Ergebnis und die Türmarke haben unterschiedliche Bedeutungen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.LastStepQUsedDoor(0);
    var status = UO.StepQ(2, false);
    UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
    return null;
}
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-3-markierung-speichern-und-wiederherstellen--skriptklasse"></a>
<a name="entry-api-uo-laststepquseddoor-3-markierung-speichern-und-wiederherstellen--skriptklasse"></a>
#### 3. Markierung speichern und wiederherstellen – Skriptklasse

**Parameter und Ablauf:**

- previous – gespeicherter Wert.
- Bei der manuellen Wiederherstellung wird keine Aktion an der Tür ausgeführt.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.LastStepQUsedDoor();
        UO.LastStepQUsedDoor(0);
        UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
        UO.LastStepQUsedDoor(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-implementierung-des-befehls"></a>
<a name="entry-api-uo-laststepquseddoor-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-uolaststepquseddoor--uolaststepquseddoor"></a>
<a name="entry-api-uo-laststepquseddoor-uolaststepquseddoor--uolaststepquseddoor"></a>
#### `UO.LastStepQUsedDoor()` — `UO.LastStepQUsedDoor()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-f6f5f16c273c671c).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<a name="entry-api-uo-laststepquseddoor-uo-laststepquseddoor-uolaststepquseddoorvalue--uolaststepquseddoorany"></a>
<a name="entry-api-uo-laststepquseddoor-uolaststepquseddoorvalue--uolaststepquseddoorany"></a>
#### `UO.LastStepQUsedDoor(value)` — `UO.LastStepQUsedDoor(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-f6f5f16c273c671c).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "laststepquseddoor":

                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);

                    return new InjectionValue(state.LastStepUsedDoor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-laststepquseddoor-uo-move"></a>


<a name="entry-api-uo-lasttarget"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttarget) · [Русский](RU-UO-Commands-21#entry-api-uo-lasttarget) · [English](EN-UO-Commands-17#entry-api-uo-lasttarget) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttarget) · [Français](FR-UO-Commands-18#entry-api-uo-lasttarget) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttarget) · [Español](ES-UO-Commands-18#entry-api-uo-lasttarget) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttarget) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttarget) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttarget)

<a name="entry-api-uo-lasttarget-uolasttarget"></a>
## UO.LastTarget

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-lasttarget-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.LastTarget();
```

Liest serial des zuletzt gespeicherten Zielobjekts.

<a name="entry-api-uo-lasttarget-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-lasttarget-rückgabewert"></a>
### Rückgabewert

int - serial/ID, nicht type und nicht bool. 0 bedeutet das Fehlen eines Zielobjekts; Boden und statisch haben auch serial 0, obwohl Koordinaten gespeichert werden können. Alle 32-Bits bleiben erhalten. Um nach einem ID ungleich Null zu suchen, verwenden Sie != 0, nicht > 0, oder == true.

<a name="entry-api-uo-lasttarget-verhalten"></a>
### Verhalten

- Keine Parameter. Schaltet das Visier nicht ein, wählt kein neues Ziel aus, greift nicht an und sendet keine Pakete. LastTarget unterscheidet sich von LastAttack und LastStatus. Die normale Wahl self ersetzt nicht das letzte Ziel; ein explizites ClientMarkChar kann es ändern.
- Bei SetEntity bleibt die bekannte Entity.X/Y erhalten; Bei einem Artikel in einem Container könnten dies die Koordinaten des Inhalts sein. SetLand/SetStatic speichert die Welt X/Y des ausgewählten Punktes. Eine spätere Bewegung/Entfernung des Objekts verändert die gespeicherten Koordinaten nicht. Für die aktuelle Position verwenden Sie GetX/GetY(serial).
- Klare und klare Aufzeichnung, auch beim Speichern von Skripten. Das unbekannte serial erbt in einer expliziten Einstellung nicht das vorherige X/Y: Sie werden zu 0. Dies garantiert nicht, dass das Ziel auf dem Server vorhanden ist.
- Das Lesen von serial und X/Y durch separate Befehle ist nicht atomar. Für das Zielobjekt LastTile speichert das Netzwerk X/Y=65535; Dies ist keine gespeicherte Objektposition. Für Erde/statisch LastTile(1)/(2) lesen Sie die ausgewählten X/Y. lasttarget ohne Klammern ist ein integrierter Live-Wert, sofern er nicht durch eine Variable überschrieben wird.
- World.Clear-Anrufe ClearWorldState: Setzt den aktiven Rückruf, das gespeicherte Ziel und das Wiedergabepaket zurück. Ein normaler Reset speichert den Verlauf. Intern TargetLast sendet das gespeicherte Paket nur an das aktive Serverziel; Ohne Verlauf oder für einen lokalen Rückruf sendet es nichts und speichert das Ziel. Ein aktiver Client-Rückruf erhält einmal null als Stornierung: ClientTargetResponsePresent wird zu 1, wenn die Antwort leer ist. Eine abgeschlossene Auswahl wird nicht erneut benachrichtigt.

<a name="entry-api-uo-lasttarget-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-lasttarget-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.LastTarget();
UO.Print("LastTarget: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttarget-1-gespeicherten-wert-lesen--direktes-skript"></a>
#### 1. Gespeicherten Wert lesen – direktes Skript

**Parameter und Ablauf:**

- value ist das einzige Ergebnis des Befehls; HEX zeigt ID, Konvertieren.ToString ist die Koordinate. Der Anruf wählt nichts aus.

```csharp
var value = UO.LastTarget();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-lasttarget-2-gespeicherte-und-aktuelle-position-vergleichen--script-funktion"></a>
#### 2. Gespeicherte und aktuelle Position vergleichen – Script-Funktion

**Parameter und Ablauf:**

- id – gespeichert serial. Exists prüft vor GetX/GetY, ob ein Objekt vorhanden ist. Gespeicherte und aktuelle Koordinaten können abweichen. Mit serial=0 gibt das Beispiel den ausgewählten Punkt aus, aber 0 selbst beweist nicht, dass der Punkt ausgewählt wurde.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lasttarget-3-vollständiger-helfer-readtargetvalue--skriptklasse"></a>
#### 3. Vollständiger Helfer ReadTargetValue – Skriptklasse

**Parameter und Ablauf:**

- Minimum/Maximum gibt den akzeptablen Bereich des Assistentenergebnisses an, nicht die API-Parameter. Der Assistent ist vollständig definiert; -1 ist ein eigenes Zeichen dafür, dass der Wert außerhalb des Bereichs liegt. Für ID speichert die Prüfung alle serial ungleich Null, einschließlich des höchstwertigen Bits, anstelle des Bereichs.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = ReadTargetValue();
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue()
    {
        var value = UO.LastTarget();
        if (Truth(value == 0))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttarget-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-lasttarget-uolasttarget--uolasttarget"></a>
#### `UO.LastTarget()` — `UO.LastTarget()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#helper-943919f6cf2f615d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "lasttarget": return new InjectionValue(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lasttargetx"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttargetx) · [Русский](RU-UO-Commands-22#entry-api-uo-lasttargetx) · [English](EN-UO-Commands-17#entry-api-uo-lasttargetx) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttargetx) · [Français](FR-UO-Commands-18#entry-api-uo-lasttargetx) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttargetx) · [Español](ES-UO-Commands-18#entry-api-uo-lasttargetx) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttargetx) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttargetx) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttargetx)

<a name="entry-api-uo-lasttargetx-uolasttargetx"></a>
## UO.LastTargetX

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-lasttargetx-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.LastTargetX();
```

Liest die X-Koordinate, die bei der letzten Auswahl des Ziels gespeichert wurde.

<a name="entry-api-uo-lasttargetx-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-lasttargetx-rückgabewert"></a>
### Rückgabewert

int ist die gespeicherte X-Koordinate, kein Bildschirmpixel. Vorher/nachher Löschen oder für ein unbekanntes Objekt – 0; die reale Koordinate 0 ist ebenfalls akzeptabel. Ist nicht bool. Für Erde/Statik funktioniert es auch mit LastTarget()=0.

<a name="entry-api-uo-lasttargetx-verhalten"></a>
### Verhalten

- Keine Parameter. Schaltet das Visier nicht ein, wählt kein neues Ziel aus, greift nicht an und sendet keine Pakete. LastTarget unterscheidet sich von LastAttack und LastStatus. Die normale Wahl self ersetzt nicht das letzte Ziel; ein explizites ClientMarkChar kann es ändern.
- Bei SetEntity bleibt die bekannte Entity.X/Y erhalten; Bei einem Artikel in einem Container könnten dies die Koordinaten des Inhalts sein. SetLand/SetStatic speichert die Welt X/Y des ausgewählten Punktes. Eine spätere Bewegung/Entfernung des Objekts verändert die gespeicherten Koordinaten nicht. Für die aktuelle Position verwenden Sie GetX/GetY(serial).
- Klare und klare Aufzeichnung, auch beim Speichern von Skripten. Das unbekannte serial erbt in einer expliziten Einstellung nicht das vorherige X/Y: Sie werden zu 0. Dies garantiert nicht, dass das Ziel auf dem Server vorhanden ist.
- Das Lesen von serial und X/Y durch separate Befehle ist nicht atomar. Für das Zielobjekt LastTile speichert das Netzwerk X/Y=65535; Dies ist keine gespeicherte Objektposition. Für Erde/statisch LastTile(1)/(2) lesen Sie die ausgewählten X/Y. lasttarget ohne Klammern ist ein integrierter Live-Wert, sofern er nicht durch eine Variable überschrieben wird.
- World.Clear-Anrufe ClearWorldState: Setzt den aktiven Rückruf, das gespeicherte Ziel und das Wiedergabepaket zurück. Ein normaler Reset speichert den Verlauf. Intern TargetLast sendet das gespeicherte Paket nur an das aktive Serverziel; Ohne Verlauf oder für einen lokalen Rückruf sendet es nichts und speichert das Ziel. Ein aktiver Client-Rückruf erhält einmal null als Stornierung: ClientTargetResponsePresent wird zu 1, wenn die Antwort leer ist. Eine abgeschlossene Auswahl wird nicht erneut benachrichtigt.

<a name="entry-api-uo-lasttargetx-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-lasttargetx-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.LastTargetX();
UO.Print("LastTargetX: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttargetx-1-gespeicherten-wert-lesen--direktes-skript"></a>
#### 1. Gespeicherten Wert lesen – direktes Skript

**Parameter und Ablauf:**

- value ist das einzige Ergebnis des Befehls; HEX zeigt ID, Konvertieren.ToString ist die Koordinate. Der Anruf wählt nichts aus.

```csharp
var value = UO.LastTargetX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-lasttargetx-2-gespeicherte-und-aktuelle-position-vergleichen--script-funktion"></a>
#### 2. Gespeicherte und aktuelle Position vergleichen – Script-Funktion

**Parameter und Ablauf:**

- id – gespeichert serial. Exists prüft vor GetX/GetY, ob ein Objekt vorhanden ist. Gespeicherte und aktuelle Koordinaten können abweichen. Mit serial=0 gibt das Beispiel den ausgewählten Punkt aus, aber 0 selbst beweist nicht, dass der Punkt ausgewählt wurde.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lasttargetx-3-vollständiger-helfer-readtargetvalue--skriptklasse"></a>
#### 3. Vollständiger Helfer ReadTargetValue – Skriptklasse

**Parameter und Ablauf:**

- Minimum/Maximum gibt den akzeptablen Bereich des Assistentenergebnisses an, nicht die API-Parameter. Der Assistent ist vollständig definiert; -1 ist ein eigenes Zeichen dafür, dass der Wert außerhalb des Bereichs liegt. Für ID speichert die Prüfung alle serial ungleich Null, einschließlich des höchstwertigen Bits, anstelle des Bereichs.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetX();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttargetx-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-lasttargetx-uolasttargetx--uolasttargetx"></a>
#### `UO.LastTargetX()` — `UO.LastTargetX()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTargetX`](DE-Runtime-Helpers-A#helper-a7aa0244cda16d72).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int LastTargetX() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetX : bridge.GetX(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lasttargety"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttargety) · [Русский](RU-UO-Commands-22#entry-api-uo-lasttargety) · [English](EN-UO-Commands-17#entry-api-uo-lasttargety) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttargety) · [Français](FR-UO-Commands-18#entry-api-uo-lasttargety) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttargety) · [Español](ES-UO-Commands-18#entry-api-uo-lasttargety) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttargety) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttargety) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttargety)

<a name="entry-api-uo-lasttargety-uolasttargety"></a>
## UO.LastTargetY

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-lasttargety-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.LastTargetY();
```

Liest die Y-Koordinate, die bei der letzten Auswahl des Ziels gespeichert wurde.

<a name="entry-api-uo-lasttargety-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-lasttargety-rückgabewert"></a>
### Rückgabewert

int ist die gespeicherte Y-Koordinate, kein Bildschirmpixel. Vorher/nachher Löschen oder für ein unbekanntes Objekt – 0; die reale Koordinate 0 ist ebenfalls akzeptabel. Ist nicht bool. Für Erde/Statik funktioniert es auch mit LastTarget()=0.

<a name="entry-api-uo-lasttargety-verhalten"></a>
### Verhalten

- Keine Parameter. Schaltet das Visier nicht ein, wählt kein neues Ziel aus, greift nicht an und sendet keine Pakete. LastTarget unterscheidet sich von LastAttack und LastStatus. Die normale Wahl self ersetzt nicht das letzte Ziel; ein explizites ClientMarkChar kann es ändern.
- Bei SetEntity bleibt die bekannte Entity.X/Y erhalten; Bei einem Artikel in einem Container könnten dies die Koordinaten des Inhalts sein. SetLand/SetStatic speichert die Welt X/Y des ausgewählten Punktes. Eine spätere Bewegung/Entfernung des Objekts verändert die gespeicherten Koordinaten nicht. Für die aktuelle Position verwenden Sie GetX/GetY(serial).
- Klare und klare Aufzeichnung, auch beim Speichern von Skripten. Das unbekannte serial erbt in einer expliziten Einstellung nicht das vorherige X/Y: Sie werden zu 0. Dies garantiert nicht, dass das Ziel auf dem Server vorhanden ist.
- Das Lesen von serial und X/Y durch separate Befehle ist nicht atomar. Für das Zielobjekt LastTile speichert das Netzwerk X/Y=65535; Dies ist keine gespeicherte Objektposition. Für Erde/statisch LastTile(1)/(2) lesen Sie die ausgewählten X/Y. lasttarget ohne Klammern ist ein integrierter Live-Wert, sofern er nicht durch eine Variable überschrieben wird.
- World.Clear-Anrufe ClearWorldState: Setzt den aktiven Rückruf, das gespeicherte Ziel und das Wiedergabepaket zurück. Ein normaler Reset speichert den Verlauf. Intern TargetLast sendet das gespeicherte Paket nur an das aktive Serverziel; Ohne Verlauf oder für einen lokalen Rückruf sendet es nichts und speichert das Ziel. Ein aktiver Client-Rückruf erhält einmal null als Stornierung: ClientTargetResponsePresent wird zu 1, wenn die Antwort leer ist. Eine abgeschlossene Auswahl wird nicht erneut benachrichtigt.

<a name="entry-api-uo-lasttargety-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-lasttargety-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.LastTargetY();
UO.Print("LastTargetY: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttargety-1-gespeicherten-wert-lesen--direktes-skript"></a>
#### 1. Gespeicherten Wert lesen – direktes Skript

**Parameter und Ablauf:**

- value ist das einzige Ergebnis des Befehls; HEX zeigt ID, Konvertieren.ToString ist die Koordinate. Der Anruf wählt nichts aus.

```csharp
var value = UO.LastTargetY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="entry-api-uo-lasttargety-2-gespeicherte-und-aktuelle-position-vergleichen--script-funktion"></a>
#### 2. Gespeicherte und aktuelle Position vergleichen – Script-Funktion

**Parameter und Ablauf:**

- id – gespeichert serial. Exists prüft vor GetX/GetY, ob ein Objekt vorhanden ist. Gespeicherte und aktuelle Koordinaten können abweichen. Mit serial=0 gibt das Beispiel den ausgewählten Punkt aus, aber 0 selbst beweist nicht, dass der Punkt ausgewählt wurde.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lasttargety-3-vollständiger-helfer-readtargetvalue--skriptklasse"></a>
#### 3. Vollständiger Helfer ReadTargetValue – Skriptklasse

**Parameter und Ablauf:**

- Minimum/Maximum gibt den akzeptablen Bereich des Assistentenergebnisses an, nicht die API-Parameter. Der Assistent ist vollständig definiert; -1 ist ein eigenes Zeichen dafür, dass der Wert außerhalb des Bereichs liegt. Für ID speichert die Prüfung alle serial ungleich Null, einschließlich des höchstwertigen Bits, anstelle des Bereichs.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetY();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttargety-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-lasttargety-uolasttargety--uolasttargety"></a>
#### `UO.LastTargetY()` — `UO.LastTargetY()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTargetY`](DE-Runtime-Helpers-1#helper-15518b60f8a79430).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int LastTargetY() => bridge is ITargetSnapshotBridge snapshot ? snapshot.LastTargetY : bridge.GetY(bridge.LastTarget);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lasttile"></a>

[Українська](UO-Commands-21#entry-api-uo-lasttile) · [Русский](RU-UO-Commands-22#entry-api-uo-lasttile) · [English](EN-UO-Commands-17#entry-api-uo-lasttile) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lasttile) · [Français](FR-UO-Commands-18#entry-api-uo-lasttile) · [Italiano](IT-UO-Commands-18#entry-api-uo-lasttile) · [Español](ES-UO-Commands-18#entry-api-uo-lasttile) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lasttile) · [日本語](JA-UO-Commands-19#entry-api-uo-lasttile) · [한국어](KO-UO-Commands-18#entry-api-uo-lasttile)

<a name="entry-api-uo-lasttile-uolasttile"></a>
## UO.LastTile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-lasttile-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.LastTile();
int UO.LastTile(object? index);
```

Liest das zuletzt gespeicherte Kachelziel.

<a name="entry-api-uo-lasttile-parameter"></a>
### Parameter

- `index` - Optional int 0..3: 0=graphic, 1=X, 2=Y, 3=Z. Außerhalb des Bereichs – 0. Ohne Index wird die Zeile des gesamten Datensatzes zurückgegeben.

<a name="entry-api-uo-lasttile-rückgabewert"></a>
### Rückgabewert

Ohne Argumente string „graphic X Y Z“ mit Dezimalfeldern; mit Index - int eines Feldes. Der fehlende/kurze Eintrag wird mit Nullen aufgefüllt.

<a name="entry-api-uo-lasttile-verhalten"></a>
### Verhalten

- NormalizeLastTile ergänzt die fehlenden Felder auf vier. Die Zeile enthält nicht map/hue/serial. Der Wert 0 kann ein echtes graphic/Koordinate oder kein Feld bedeuten.
- Der Befehl liest nur das gespeicherte Kachelziel; erstellt kein Ziel und wählt keine neue Zelle aus. WaitTargetTile("lasttile") verwendet eine separate Datensatzpräsenzprüfung.

<a name="entry-api-uo-lasttile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-lasttile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.LastTile();
UO.Print("LastTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-lasttile-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest das zuletzt gespeicherte Kachelziel.

```csharp
UO.Print(UO.LastTile());
```

<a name="entry-api-uo-lasttile-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- NormalizeLastTile ergänzt die fehlenden Felder auf vier. Die Zeile enthält nicht map/hue/serial. Der Wert 0 kann ein echtes graphic/Koordinate oder kein Feld bedeuten.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.LastTile(1));
    UO.Print(UO.LastTile(2));
    UO.Print(UO.LastTile(3));
    return null;
}
```

<a name="entry-api-uo-lasttile-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der Befehl liest nur das gespeicherte Kachelziel; erstellt kein Ziel und wählt keine neue Zelle aus. WaitTargetTile("lasttile") verwendet eine separate Datensatzpräsenzprüfung.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var graphic = UO.LastTile(0);
        var x = UO.LastTile(1);
        var y = UO.LastTile(2);
        var z = UO.LastTile(3);
        UO.Print(Convert.ToString(graphic) + " " + Convert.ToString(x) + " " + Convert.ToString(y) + " " + Convert.ToString(z));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lasttile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-lasttile-uolasttile--uolasttile"></a>
#### `UO.LastTile()` — `UO.LastTile()`

**Parameter:** Keine Parameter.

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTile`](DE-Runtime-Helpers-E#helper-ef038c5ed03de882).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](DE-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge.LastTile())`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](DE-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string LastTile()

        {

            int[] tileInfo = NormalizeLastTile(bridge.LastTile());



            return $"{tileInfo[0]} {tileInfo[1]} {tileInfo[2]} {tileInfo[3]}";

        }
```

<a name="entry-api-uo-lasttile-uolasttileindex--uolasttileany"></a>
#### `UO.LastTile(index)` — `UO.LastTile(Any)`

**Parameter:** `index` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.LastTile`](DE-Runtime-Helpers-A#helper-a1e741a1e7ef9294).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(index)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeLastTile`](DE-Runtime-Helpers-9#helper-9d362ea67928a55f): `NormalizeLastTile(bridge?.LastTile())`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int LastTile(InjectionValue index)

        {

            var i = NumberConversions.ToInt(index);

            if (i < 0 || i > 3)

                return 0;



            return NormalizeLastTile(bridge?.LastTile())[i];



        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-launch"></a>

[Українська](UO-Commands-22#entry-api-uo-launch) · [Русский](RU-UO-Commands-22#entry-api-uo-launch) · [English](EN-UO-Commands-17#entry-api-uo-launch) · [Deutsch](DE-UO-Commands-18#entry-api-uo-launch) · [Français](FR-UO-Commands-18#entry-api-uo-launch) · [Italiano](IT-UO-Commands-18#entry-api-uo-launch) · [Español](ES-UO-Commands-18#entry-api-uo-launch) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-launch) · [日本語](JA-UO-Commands-20#entry-api-uo-launch) · [한국어](KO-UO-Commands-18#entry-api-uo-launch)

<a name="entry-api-uo-launch-uolaunch"></a>
## UO.Launch

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-launch-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Launch(object? file);
int UO.Launch(object? file, object? parameters);
int UO.Launch(object? file, object? parameters, object? workingDirectory);
int UO.Launch(object? file, object? parameters, object? workingDirectory, object? hidden);
```

<a name="entry-api-uo-launch-parameter"></a>
### Parameter

- `file` – Obligatorischer Pfad/Name des Programms oder Dokuments; in Text umgewandelt, Leerzeichen werden entfernt. Ein leerer Wert ergibt 0 und eine Fehlermeldung. Um das genaue Programm auszuwählen, verwenden Sie den vollständigen Pfad. Es ist nicht erforderlich, der Datei selbst äußere Anführungszeichen hinzuzufügen.
- `workingDirectory` – Optionaler Arbeitsordner des Prozesses. Bei einer Auslassung oder Leerzeile wird der Ordner des aktuellen Skripts übernommen. Wenn die Laufzeit keinen solchen Ordner hat, verwendet Bridge den aktuellen Arbeitsordner des Clients. Dies ist nicht immer der Spielordner oder der EXE-Client-Ordner.
- `hidden` – Optionaler boolescher Wert, Standard false. true deaktiviert das Öffnen über die Betriebssystem-Shell und fordert den Start ohne Konsolenfenster an; Sie benötigen eine ausführbare Datei. false ermöglicht Dokumentzuordnungen. Das GUI-Programm selbst kann weiterhin sein Fenster anzeigen.

<a name="entry-api-uo-launch-rückgabewert"></a>
### Rückgabewert

int: 1 (true) wenn Process.Start ein Prozessobjekt zurückgegeben hat; andernfalls 0 (false). In C# Ergebnis == 1 oder Ergebnis != 0 prüfen; int kann nicht direkt mit true verglichen werden. Dies ist kein PID, kein Exit-Code oder keine Bestätigung des Abschlusses der Arbeit. Tritt eine Ausnahme auf, wird ein Fehler ausgegeben und 0 zurückgegeben. Beim Öffnen eines Dokuments über ein bereits laufendes Programm gibt das Betriebssystem manchmal keinen neuen Prozess zurück: 0 beweist in diesem Fall nicht, dass das Dokument nicht geöffnet wurde.

<a name="entry-api-uo-launch-verhalten"></a>
### Verhalten

- Es sind nur Überladungen von ein bis vier Argumenten in der angegebenen Reihenfolge zulässig. Um „hidden“ anzugeben und den Standardarbeitsordner beizubehalten, übergeben Sie eine leere Zeichenfolge als drittes Argument. Bei Konvertierungen von file/parameters/workingDirectory in Text wird nicht vorab geprüft, ob die Datei vorhanden ist.
- Der Standardordner wird durch das aktuell ausgeführte Skript bestimmt. Bei versteckt=true wird zunächst der relative Programmpfad gegen workingDirectory geprüft. Die teilweise Suche nach Betriebssystemnamen und deren Zuordnungen sind systemspezifisch. Der vollständige Pfad beseitigt Mehrdeutigkeiten. Wenn der Arbeitsordner oder das Programm nicht verfügbar ist, schlägt der Start möglicherweise fehl.
- Der externe Prozess läuft unabhängig ab. Launch wartet nicht auf den Abschluss, liest stdout/stderr nicht und beendet es nicht, wenn das Skript gestoppt wird. true für „versteckt“ ist eine Anforderung für eine Startmethode und keine Garantie für die Unsichtbarkeit von Fenstern. Das Process-Objekt wird nach der Anfrage freigegeben; das laufende Programm selbst läuft weiter.

<a name="entry-api-uo-launch-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-launch-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Launch("loot-report.txt");
UO.Print("Launch: " + Convert.ToString(result));
```

<a name="entry-api-uo-launch-1-öffnen-sie-einen-vorgefertigten-mining-bericht--direktes-skript"></a>
#### 1. Öffnen Sie einen vorgefertigten Mining-Bericht – direktes Skript

**Parameter und Ablauf:**

- Platzieren Sie die vorhandene loot-report.txt neben dem Skript. Das Betriebssystem öffnet es mit der der TXT-Datei zugewiesenen Anwendung. Main gibt das Ergebnis der Launch-Anfrage zurück, nicht den Inhalt des Berichts und keine Bestätigung, dass er gelesen wurde.

```csharp
var started = UO.Launch("loot-report.txt");
return started;
```

<a name="entry-api-uo-launch-2-übergeben-sie-den-pfad-mit-leerzeichen-an-den-editor--skriptfunktion"></a>
#### 2. Übergeben Sie den Pfad mit Leerzeichen an den Editor – Skriptfunktion

**Parameter und Ablauf:**

- Der Ordner und der Bericht müssen vorhanden sein; Ersetzen Sie sie durch Ihre eigenen. Chr(34) schließt den vollständigen Pfad des Berichts in doppelte Anführungszeichen innerhalb von Argumenten ein. notepad.exe muss für das System zugänglich sein. false aktiviert das normale Editorfenster.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var report = "C:\\UO Scripts\\loot report.txt";
    var arguments = Chr(34) + report + Chr(34);
    return UO.Launch("notepad.exe", arguments, "C:\\UO Scripts", false);
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-launch-3-bereiten-sie-eine-liste-lokaler-protokolle-ohne-konsolenfenster-vor--skriptklasse"></a>
#### 3. Bereiten Sie eine Liste lokaler Protokolle ohne Konsolenfenster vor – Skriptklasse

**Parameter und Ablauf:**

- Im Windows-Beispiel wird die integrierte cmd.exe ausgeführt. Im Skriptordner wird log-files.txt mit einer Liste von *.logs erstellt oder überschrieben. Ein leeres drittes Argument speichert den Skriptordner, true versteckt die Konsole. true von Main bedeutet nur Start: Die Datei ist möglicherweise noch nicht fertig, und das Fehlen von *.log oder ein Dienstprogrammfehler ändert nichts am bereits erhaltenen Ergebnis Launch.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var started = UO.Launch("cmd.exe", "/d /c dir /b *.log > log-files.txt", "", true);
        if (Truth(started == 0))
        {
            return false;
        }

        return true;
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-launch-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-launch-uolaunchfile--uolaunchany"></a>
#### `UO.Launch(file)` — `UO.Launch(Any)`

**Parameter:** `file` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](DE-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](DE-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters--uolaunchanyany"></a>
#### `UO.Launch(file, parameters)` — `UO.Launch(Any,Any)`

**Parameter:** `file` (Any), `parameters` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](DE-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](DE-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters-workingdirectory--uolaunchanyanyany"></a>
#### `UO.Launch(file, parameters, workingDirectory)` — `UO.Launch(Any,Any,Any)`

**Parameter:** `file` (Any), `parameters` (Any), `workingDirectory` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](DE-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](DE-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<a name="entry-api-uo-launch-uolaunchfile-parameters-workingdirectory-hidden--uolaunchanyanyanyany"></a>
#### `UO.Launch(file, parameters, workingDirectory, hidden)` — `UO.Launch(Any,Any,Any,Any)`

**Parameter:** `file` (Any), `parameters` (Any), `workingDirectory` (Any), `hidden` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Launch]`](DE-Runtime-Helpers-E#helper-e1a8f663e10dc80e).
- [`InjectionScript.Runtime.InjectionApiUO.CompactLaunch`](DE-Runtime-Helpers-5#helper-53221c21b967e319): `CompactLaunch(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactLaunch(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-life"></a>

[Українська](UO-Commands-22#entry-api-uo-life) · [Русский](RU-UO-Commands-22#entry-api-uo-life) · [English](EN-UO-Commands-17#entry-api-uo-life) · [Deutsch](DE-UO-Commands-18#entry-api-uo-life) · [Français](FR-UO-Commands-18#entry-api-uo-life) · [Italiano](IT-UO-Commands-18#entry-api-uo-life) · [Español](ES-UO-Commands-18#entry-api-uo-life) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-life) · [日本語](JA-UO-Commands-20#entry-api-uo-life) · [한국어](KO-UO-Commands-18#entry-api-uo-life)

<a name="entry-api-uo-life-uolife"></a>
## UO.Life

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-life-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.Life();
```

Liest den aktuellen Zustand aus dem lokalen Modell.

<a name="entry-api-uo-life-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-life-rückgabewert"></a>
### Rückgabewert

int ist der Wert des Feldes Treffer, nicht der Prozentsatz und nicht bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

<a name="entry-api-uo-life-verhalten"></a>
### Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

<a name="entry-api-uo-life-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-life-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.Life();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-life-1-drucken-sie-den-wert-ihres-charakters-aus--direktes-skript"></a>
#### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.Life();
UO.Print("Life: " + Convert.ToString(value));
```

<a name="entry-api-uo-life-2-wert-in-prüfung-oder-berechnung-anwenden--skriptfunktion"></a>
#### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Life();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-life-3-vollständige-hilfsfunktion-readvalue--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion ReadValue – Skriptklasse

**Parameter und Ablauf:**

- Dieser Name hat keine Form mit ID. ReadValue ohne Parameter liest self; Die beiden Anrufe werden durch UO.Wait(1000) getrennt. Beim Vergleich zweier Snapshots können Zwischenänderungen übersehen werden.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Life();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-life-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-life-uolife--uolife"></a>
#### `UO.Life()` — `UO.Life()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a186b54dc25a72ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](DE-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "life": return new InjectionValue(bridge.GetHP(bridge.Self));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-light"></a>

[Українська](UO-Commands-22#entry-api-uo-light) · [Русский](RU-UO-Commands-22#entry-api-uo-light) · [English](EN-UO-Commands-17#entry-api-uo-light) · [Deutsch](DE-UO-Commands-18#entry-api-uo-light) · [Français](FR-UO-Commands-18#entry-api-uo-light) · [Italiano](IT-UO-Commands-18#entry-api-uo-light) · [Español](ES-UO-Commands-18#entry-api-uo-light) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-light) · [日本語](JA-UO-Commands-20#entry-api-uo-light) · [한국어](KO-UO-Commands-18#entry-api-uo-light)

<a name="entry-api-uo-light-uolight"></a>
## UO.Light

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-light-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Light();
void UO.Light(object? value);
```

Legt lokal die Gesamtbeleuchtung des Clients fest.

<a name="entry-api-uo-light-parameter"></a>
### Parameter

- `value` – Optionale Ganzzahl: 0..30, begrenzt auf diesen Bereich. Die Form ohne Argumente verwendet 0; Dies ist ein Schreibvorgang, kein Lesevorgang.

<a name="entry-api-uo-light-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-light-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias übergibt Arg(0), wobei das fehlende Argument 0 ist. SetLight weist Light.Overall und Light.RealOverall den begrenzten Wert von byte zu.
- Ändert die Beleuchtung anderer Spieler nicht und fordert sie nicht vom Server an. Das folgende Beleuchtungsserverpaket kann den Wert ersetzen.

<a name="entry-api-uo-light-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-light-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Light");
UO.Light();
```

<a name="entry-api-uo-light-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Legt lokal die Gesamtbeleuchtung des Clients fest.

```csharp
UO.Light();
```

<a name="entry-api-uo-light-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias übergibt Arg(0), wobei das fehlende Argument 0 ist. SetLight weist Light.Overall und Light.RealOverall den begrenzten Wert von byte zu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Light(15);
    return null;
}
```

<a name="entry-api-uo-light-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ändert die Beleuchtung anderer Spieler nicht und fordert sie nicht vom Server an. Das folgende Beleuchtungsserverpaket kann den Wert ersetzen.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-light-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-light-uolight--uolight"></a>
#### `UO.Light()` — `UO.Light()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](DE-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<a name="entry-api-uo-light-uolightvalue--uolightany"></a>
#### `UO.Light(value)` — `UO.Light(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-F#helper-f39840976ee8ced2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetLight`](DE-Runtime-Helpers-1#helper-152c5cffc72a9404): `bridge.SetLight(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "light": bridge.SetLight(Arg(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linecount"></a>

[Українська](UO-Commands-22#entry-api-uo-linecount) · [Русский](RU-UO-Commands-22#entry-api-uo-linecount) · [English](EN-UO-Commands-17#entry-api-uo-linecount) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linecount) · [Français](FR-UO-Commands-18#entry-api-uo-linecount) · [Italiano](IT-UO-Commands-18#entry-api-uo-linecount) · [Español](ES-UO-Commands-18#entry-api-uo-linecount) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linecount) · [日本語](JA-UO-Commands-20#entry-api-uo-linecount) · [한국어](KO-UO-Commands-19#entry-api-uo-linecount)

<a name="entry-api-uo-linecount-uolinecount"></a>
## UO.LineCount

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-linecount-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LineCount();
```

Liest die Anzahl der übereinstimmenden Zeilen aus der letzten Suche.

<a name="entry-api-uo-linecount-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-linecount-rückgabewert"></a>
### Rückgabewert

int ist die Anzahl der übereinstimmenden Datensätze im zuletzt überprüften Bereich. 0 wenn es keine Übereinstimmungen gibt; für newestOnly=true nicht mehr als 1. Dabei handelt es sich nicht um die Anzahl der Zeilen im gesamten Protokoll, noch um die Anzahl des Vorkommens einer Teilzeichenfolge in einer Nachricht, noch um die Position des gefundenen Textes.

<a name="entry-api-uo-linecount-verhalten"></a>
### Verhalten

- Die Suche berücksichtigt Grenzwert, Zeit, serial, hue und ein Argument SetJournalLine. Direkt Journal/GetJournal berechnet den Zähler nicht neu. Durch die Reinigung wird es zurückgesetzt. Der Zähler gehört zur Bridge des aktuellen Skripts.

<a name="entry-api-uo-linecount-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-linecount-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LineCount();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linecount-1-alle-übereinstimmungen-sind-direkte-skripte"></a>
#### 1. Alle Übereinstimmungen sind direkte Skripte

**Parameter und Ablauf:**

- Unbegrenzt suchen und registrieren. Es werden die Linien gezählt, nicht die Anzahl der Erze innerhalb der Linie.
- Ergebnis – Position plus 1; Streichhölzer - eine separate Menge.

```csharp
var result = UO.InJournal("ore", -1);
var matches = UO.LineCount();
UO.Print(Convert.ToString(matches));
```

<a name="entry-api-uo-linecount-2-übereinstimmungen-zwischen-den-letzten-zehn-zeilen-sind-eine-funktion-des-skripts"></a>
#### 2. Übereinstimmungen zwischen den letzten zehn Zeilen sind eine Funktion des Skripts

**Parameter und Ablauf:**

- 10 – maximale Anzahl der zu prüfenden Zeilen; Fall berücksichtigt wird.
- Die Anzahl kann von 0 bis 10 reichen, auch wenn es noch viel mehr ältere Übereinstimmungen gibt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var result = UO.InJournal("ore", 10);
    UO.Print(Convert.ToString(UO.LineCount()));
    return null;
}
```

<a name="entry-api-uo-linecount-3-frühe-abschlusssuche--skriptklasse"></a>
#### 3. Frühe Abschlusssuche – Skriptklasse

**Parameter und Ablauf:**

- serial/Farbe=-1, Zeit=0/0 – Filter sind deaktiviert. true stoppt die Suche bei der ersten passenden Zeile.
- checkedMatches ist gleich 0 oder 1 und gibt nicht die Gesamtzahl der Übereinstimmungen im gesamten Protokoll an.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var result = UO.InJournal("ore", -1, -1, 0, 0, true, false);
        var checkedMatches = UO.LineCount();
        UO.Print(Convert.ToString(checkedMatches));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linecount-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-linecount-uolinecount--uolinecount"></a>
#### `UO.LineCount()` — `UO.LineCount()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-72b8d5fc64d5e7f5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalMatchCount`](DE-Runtime-Helpers-6#helper-65c6654762b535b4): `bridge.JournalMatchCount()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "linecount": return new InjectionValue(bridge.JournalMatchCount());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lineid"></a>

[Українська](UO-Commands-22#entry-api-uo-lineid) · [Русский](RU-UO-Commands-22#entry-api-uo-lineid) · [English](EN-UO-Commands-17#entry-api-uo-lineid) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lineid) · [Français](FR-UO-Commands-18#entry-api-uo-lineid) · [Italiano](IT-UO-Commands-18#entry-api-uo-lineid) · [Español](ES-UO-Commands-18#entry-api-uo-lineid) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lineid) · [日本語](JA-UO-Commands-20#entry-api-uo-lineid) · [한국어](KO-UO-Commands-19#entry-api-uo-lineid)

<a name="entry-api-uo-lineid-uolineid"></a>
## UO.LineID

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-lineid-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LineID();
```

Gibt den numerischen serial des Autors des ausgewählten Journaleintrags zurück.

<a name="entry-api-uo-lineid-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-lineid-rückgabewert"></a>
### Rückgabewert

int - 32-Bit serial des Autors. Keine Wahl – 0. Das höchstwertige Bit kann aufgrund des vorzeichenbehafteten int zu einer negativen Zahl führen; GetFoundedTextSerial behält die vollständige Hex-Darstellung bei. Dies ist nicht graphic/type.

<a name="entry-api-uo-lineid-verhalten"></a>
### Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Getter führt keine Suche durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis.

<a name="entry-api-uo-lineid-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-lineid-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LineID();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lineid-1-feld-nach-der-suche-lesen--direktes-skript"></a>
#### 1. Feld nach der Suche lesen – direktes Skript

**Parameter und Ablauf:**

- hinweis – ein Beispiel des gesuchten Textes. Der Getter wird ohne Parameter erst nach erfolgreicher Suche aufgerufen.
- int - 32-Bit serial des Autors. Keine Wahl – 0. Das höchstwertige Bit kann aufgrund des vorzeichenbehafteten int zu einer negativen Zahl führen; GetFoundedTextSerial behält die vollständige Hex-Darstellung bei. Dies ist nicht graphic/type.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineID();
    UO.Print("Speaker serial: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineid-2-feld-einer-bestimmten-zeile-lesen--skriptfunktion"></a>
#### 2. Feld einer bestimmten Zeile lesen – Skriptfunktion

**Parameter und Ablauf:**

- Journal(0) wählt einen neuen Eintrag aus. Index und Wert werden bis Print gelesen.
- Mit der Indexprüfung können Sie zwischen dem Fehlen eines Datensatzes und einem gültigen Null- oder Leerfeld unterscheiden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineID();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineid-3-feld-vor-nächster-suche-speichern--skriptklasse"></a>
#### 3. Feld vor nächster Suche speichern – Skriptklasse

**Parameter und Ablauf:**

- Die erste Suche wählt erfolgreich aus, die zweite ersetzt oder setzt die Auswahl zurück. Das gespeicherte Feld enthält bereits eine Kopie des erforderlichen Felds.
- Der gespeicherte var ändert sich bei einer erneuten Suche, dem Löschen oder Empfangen von Nachrichten nicht.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineID();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lineid-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-lineid-uolineid--uolineid"></a>
#### `UO.LineID()` — `UO.LineID()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-B#helper-bb547dc37a78e6a8).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "lineid": return new InjectionValue(selectedJournalEntry?.Serial ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lineindex"></a>

[Українська](UO-Commands-22#entry-api-uo-lineindex) · [Русский](RU-UO-Commands-22#entry-api-uo-lineindex) · [English](EN-UO-Commands-17#entry-api-uo-lineindex) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lineindex) · [Français](FR-UO-Commands-19#entry-api-uo-lineindex) · [Italiano](IT-UO-Commands-18#entry-api-uo-lineindex) · [Español](ES-UO-Commands-18#entry-api-uo-lineindex) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lineindex) · [日本語](JA-UO-Commands-20#entry-api-uo-lineindex) · [한국어](KO-UO-Commands-19#entry-api-uo-lineindex)

<a name="entry-api-uo-lineindex-uolineindex"></a>
## UO.LineIndex

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-lineindex-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LineIndex();
```

Gibt den aktuellen Index des ausgewählten Eintrags zurück, sofern dieser noch im Protokoll gespeichert ist.

<a name="entry-api-uo-lineindex-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-lineindex-rückgabewert"></a>
### Rückgabewert

int ist der aktuelle Index von 0 (neueste Zeile). -1 bedeutet, dass es keine Auswahl gibt oder der ausgewählte Eintrag bereits gelöscht/vorbelegt wurde. Dies ist nicht das Ergebnis von InJournal: 1 muss nicht vom Index abgezogen werden.

<a name="entry-api-uo-lineindex-verhalten"></a>
### Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Der Index wird basierend auf der Identität des Datensatzes neu berechnet. Neue Nachrichten erhöhen es. Der alte gespeicherte Index ist nicht konstant ID; Für Text ist GetFoundedText sicherer.

<a name="entry-api-uo-lineindex-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-lineindex-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LineIndex();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lineindex-1-index-des-gefundenen-datensatzes--direktes-skript"></a>
#### 1. Index des gefundenen Datensatzes – direktes Skript

**Parameter und Ablauf:**

- Getter ohne Argumente liest die Auswahl des aktuellen Skripts. 0 – neue Zeile, -1 – keine Zeile im aktuellen Puffer.
- Der Text wird aus dem gespeicherten Eintrag übernommen, sodass er nicht durch neue Nachrichten ersetzt wird.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var index = UO.LineIndex();
    var text = UO.GetFoundedText();
    UO.Print(Convert.ToString(index) + ": " + text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineindex-2-aktivieren-sie-vorwärtslesen--skriptfunktion"></a>
#### 2. Aktivieren Sie „Vorwärtslesen – Skriptfunktion“.

**Parameter und Ablauf:**

- Journal(0) wählt den letzten Eintrag aus; Die Prüfung schließt ein leeres Protokoll aus.
- Für einen gültigen Eintrag ist leerer Text zulässig.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    if (Truth(UO.LineIndex() >= 0))
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lineindex-3-index-nach-warten-aktualisieren--skriptklasse"></a>
#### 3. Index nach Warten aktualisieren – Skriptklasse

**Parameter und Ablauf:**

- Das Warten auf 100 ms ermöglicht den Eingang neuer Nachrichten. after findet den gleichen Eintrag wieder.
- nach kann zunehmen oder zu -1 werden, wenn es entfernt wird; GetFoundedText enthält noch den gespeicherten Text.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("needle") > 0))
        {
            var before = UO.LineIndex();
            UO.Wait(100);
            var after = UO.LineIndex();
            UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lineindex-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-lineindex-uolineindex--uolineindex"></a>
#### `UO.LineIndex()` — `UO.LineIndex()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-e2d002807cd83e19).
- [`InjectionScript.Runtime.InjectionApiUO.GetFoundedTextIndex`](DE-Runtime-Helpers-7#helper-79dc02fd3f22786f): `GetFoundedTextIndex()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "lineindex": return new InjectionValue(GetFoundedTextIndex());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linemsgtype"></a>

[Українська](UO-Commands-22#entry-api-uo-linemsgtype) · [Русский](RU-UO-Commands-22#entry-api-uo-linemsgtype) · [English](EN-UO-Commands-17#entry-api-uo-linemsgtype) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linemsgtype) · [Français](FR-UO-Commands-19#entry-api-uo-linemsgtype) · [Italiano](IT-UO-Commands-18#entry-api-uo-linemsgtype) · [Español](ES-UO-Commands-18#entry-api-uo-linemsgtype) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linemsgtype) · [日本語](JA-UO-Commands-20#entry-api-uo-linemsgtype) · [한국어](KO-UO-Commands-19#entry-api-uo-linemsgtype)

<a name="entry-api-uo-linemsgtype-uolinemsgtype"></a>
## UO.LineMsgType

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-linemsgtype-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LineMsgType();
```

Gibt den Netzwerknachrichtentyp des ausgewählten Protokolleintrags zurück.

<a name="entry-api-uo-linemsgtype-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-linemsgtype-rückgabewert"></a>
### Rückgabewert

int - Code MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Zauber, 13 Gilde, 14 Allianz, 15 Kommando, 16 GmChat, 192 Verschlüsselt, 255 Gruppe. Keine Wahl 0. Dies sind die Classic-Codes UO; Ersetzen Sie sie nicht durch andere Nummern aus Beispielen von Drittanbietern.

<a name="entry-api-uo-linemsgtype-verhalten"></a>
### Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Getter führt keine Suche durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis.

<a name="entry-api-uo-linemsgtype-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-linemsgtype-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LineMsgType();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linemsgtype-1-feld-nach-der-suche-lesen--direktes-skript"></a>
#### 1. Feld nach der Suche lesen – direktes Skript

**Parameter und Ablauf:**

- hinweis – ein Beispiel des gesuchten Textes. Der Getter wird ohne Parameter erst nach erfolgreicher Suche aufgerufen.
- int - Code MessageType: 0 Regular, 1 System, 2 Emote, 3 Limit3Spell, 6 Label, 7 Focus, 8 Whisper, 9 Yell, 10 Zauber, 13 Gilde, 14 Allianz, 15 Kommando, 16 GmChat, 192 Verschlüsselt, 255 Gruppe. Keine Wahl 0. Dies sind die Classic-Codes UO; Ersetzen Sie sie nicht durch andere Nummern aus Beispielen von Drittanbietern.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineMsgType();
    UO.Print("Message type: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linemsgtype-2-feld-einer-bestimmten-zeile-lesen--skriptfunktion"></a>
#### 2. Feld einer bestimmten Zeile lesen – Skriptfunktion

**Parameter und Ablauf:**

- Journal(0) wählt einen neuen Eintrag aus. Index und Wert werden bis Print gelesen.
- Mit der Indexprüfung können Sie zwischen dem Fehlen eines Datensatzes und einem gültigen Null- oder Leerfeld unterscheiden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineMsgType();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linemsgtype-3-feld-vor-nächster-suche-speichern--skriptklasse"></a>
#### 3. Feld vor nächster Suche speichern – Skriptklasse

**Parameter und Ablauf:**

- Die erste Suche wählt erfolgreich aus, die zweite ersetzt oder setzt die Auswahl zurück. Das gespeicherte Feld enthält bereits eine Kopie des erforderlichen Felds.
- Der gespeicherte var ändert sich bei einer erneuten Suche, dem Löschen oder Empfangen von Nachrichten nicht.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineMsgType();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linemsgtype-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-linemsgtype-uolinemsgtype--uolinemsgtype"></a>
#### `UO.LineMsgType()` — `UO.LineMsgType()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a7a56a0cf5b45d41).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "linemsgtype": return new InjectionValue(selectedJournalEntry?.MessageType ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linename"></a>

[Українська](UO-Commands-22#entry-api-uo-linename) · [Русский](RU-UO-Commands-22#entry-api-uo-linename) · [English](EN-UO-Commands-17#entry-api-uo-linename) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linename) · [Français](FR-UO-Commands-19#entry-api-uo-linename) · [Italiano](IT-UO-Commands-18#entry-api-uo-linename) · [Español](ES-UO-Commands-18#entry-api-uo-linename) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linename) · [日本語](JA-UO-Commands-20#entry-api-uo-linename) · [한국어](KO-UO-Commands-19#entry-api-uo-linename)

<a name="entry-api-uo-linename-uolinename"></a>
## UO.LineName

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-linename-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LineName();
```

Gibt den Autorennamen des ausgewählten Journaleintrags zurück.

<a name="entry-api-uo-linename-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-linename-rückgabewert"></a>
### Rückgabewert

string – der Name des Autors des ausgewählten Eintrags, zum Beispiel System oder der Name des Charakters; leere Zeichenfolge ohne Auswahl/ohne Namen. Ein Name garantiert nicht die Einzigartigkeit eines Charakters.

<a name="entry-api-uo-linename-verhalten"></a>
### Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Getter führt keine Suche durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis.

<a name="entry-api-uo-linename-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-linename-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LineName();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linename-1-feld-nach-der-suche-lesen--direktes-skript"></a>
#### 1. Feld nach der Suche lesen – direktes Skript

**Parameter und Ablauf:**

- hinweis – ein Beispiel des gesuchten Textes. Der Getter wird ohne Parameter erst nach erfolgreicher Suche aufgerufen.
- string – der Name des Autors des ausgewählten Eintrags, zum Beispiel System oder der Name des Charakters; leere Zeichenfolge ohne Auswahl/ohne Namen. Ein Name garantiert nicht die Einzigartigkeit eines Charakters.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineName();
    UO.Print("Speaker: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linename-2-feld-einer-bestimmten-zeile-lesen--skriptfunktion"></a>
#### 2. Feld einer bestimmten Zeile lesen – Skriptfunktion

**Parameter und Ablauf:**

- Journal(0) wählt einen neuen Eintrag aus. Index und Wert werden bis Print gelesen.
- Mit der Indexprüfung können Sie zwischen dem Fehlen eines Datensatzes und einem gültigen Null- oder Leerfeld unterscheiden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineName();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linename-3-feld-vor-nächster-suche-speichern--skriptklasse"></a>
#### 3. Feld vor nächster Suche speichern – Skriptklasse

**Parameter und Ablauf:**

- Die erste Suche wählt erfolgreich aus, die zweite ersetzt oder setzt die Auswahl zurück. Das gespeicherte Feld enthält bereits eine Kopie des erforderlichen Felds.
- Der gespeicherte var ändert sich bei einer erneuten Suche, dem Löschen oder Empfangen von Nachrichten nicht.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineName();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linename-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-linename-uolinename--uolinename"></a>
#### `UO.LineName()` — `UO.LineName()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-593d5eb131733ee0).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "linename": return new InjectionValue(selectedJournalEntry?.Name ?? string.Empty);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linetextcolor"></a>

[Українська](UO-Commands-22#entry-api-uo-linetextcolor) · [Русский](RU-UO-Commands-22#entry-api-uo-linetextcolor) · [English](EN-UO-Commands-17#entry-api-uo-linetextcolor) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linetextcolor) · [Français](FR-UO-Commands-19#entry-api-uo-linetextcolor) · [Italiano](IT-UO-Commands-18#entry-api-uo-linetextcolor) · [Español](ES-UO-Commands-18#entry-api-uo-linetextcolor) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linetextcolor) · [日本語](JA-UO-Commands-20#entry-api-uo-linetextcolor) · [한국어](KO-UO-Commands-19#entry-api-uo-linetextcolor)

<a name="entry-api-uo-linetextcolor-uolinetextcolor"></a>
## UO.LineTextColor

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-linetextcolor-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LineTextColor();
```

Gibt die numerische Farbe des ausgewählten Protokolleintrags zurück.

<a name="entry-api-uo-linetextcolor-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-linetextcolor-rückgabewert"></a>
### Rückgabewert

int - UO hue des ausgewählten Eintrags (0…65535); keine Wahl 0. Als Farbe ist Null akzeptabel. Dies ist nicht das RGB oder ID des Autors.

<a name="entry-api-uo-linetextcolor-verhalten"></a>
### Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Getter führt keine Suche durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis.

<a name="entry-api-uo-linetextcolor-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-linetextcolor-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LineTextColor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linetextcolor-1-feld-nach-der-suche-lesen--direktes-skript"></a>
#### 1. Feld nach der Suche lesen – direktes Skript

**Parameter und Ablauf:**

- hinweis – ein Beispiel des gesuchten Textes. Der Getter wird ohne Parameter erst nach erfolgreicher Suche aufgerufen.
- int - UO hue des ausgewählten Eintrags (0…65535); keine Wahl 0. Als Farbe ist Null akzeptabel. Dies ist nicht das RGB oder ID des Autors.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineTextColor();
    UO.Print("Hue: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetextcolor-2-feld-einer-bestimmten-zeile-lesen--skriptfunktion"></a>
#### 2. Feld einer bestimmten Zeile lesen – Skriptfunktion

**Parameter und Ablauf:**

- Journal(0) wählt einen neuen Eintrag aus. Index und Wert werden bis Print gelesen.
- Mit der Indexprüfung können Sie zwischen dem Fehlen eines Datensatzes und einem gültigen Null- oder Leerfeld unterscheiden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineTextColor();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetextcolor-3-feld-vor-nächster-suche-speichern--skriptklasse"></a>
#### 3. Feld vor nächster Suche speichern – Skriptklasse

**Parameter und Ablauf:**

- Die erste Suche wählt erfolgreich aus, die zweite ersetzt oder setzt die Auswahl zurück. Das gespeicherte Feld enthält bereits eine Kopie des erforderlichen Felds.
- Der gespeicherte var ändert sich bei einer erneuten Suche, dem Löschen oder Empfangen von Nachrichten nicht.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineTextColor();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linetextcolor-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-linetextcolor-uolinetextcolor--uolinetextcolor"></a>
#### `UO.LineTextColor()` — `UO.LineTextColor()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-6#helper-6d0780633fdeb8be).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "linetextcolor":

                    return new InjectionValue(selectedJournalEntry?.Color ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linetextfont"></a>

[Українська](UO-Commands-22#entry-api-uo-linetextfont) · [Русский](RU-UO-Commands-22#entry-api-uo-linetextfont) · [English](EN-UO-Commands-17#entry-api-uo-linetextfont) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linetextfont) · [Français](FR-UO-Commands-19#entry-api-uo-linetextfont) · [Italiano](IT-UO-Commands-18#entry-api-uo-linetextfont) · [Español](ES-UO-Commands-18#entry-api-uo-linetextfont) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linetextfont) · [日本語](JA-UO-Commands-20#entry-api-uo-linetextfont) · [한국어](KO-UO-Commands-19#entry-api-uo-linetextfont)

<a name="entry-api-uo-linetextfont-uolinetextfont"></a>
## UO.LineTextFont

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-linetextfont-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LineTextFont();
```

Gibt die Schriftart des ausgewählten Protokolleintrags zurück.

<a name="entry-api-uo-linetextfont-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-linetextfont-rückgabewert"></a>
### Rückgabewert

int — UO Schriftart ID des ausgewählten Datensatzes (0…255 im Client); keine Wahl 0. Dies ist die ID-Spielschriftart, nicht die IDE-Schriftgröße.

<a name="entry-api-uo-linetextfont-verhalten"></a>
### Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Getter führt keine Suche durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis.

<a name="entry-api-uo-linetextfont-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-linetextfont-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LineTextFont();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linetextfont-1-feld-nach-der-suche-lesen--direktes-skript"></a>
#### 1. Feld nach der Suche lesen – direktes Skript

**Parameter und Ablauf:**

- hinweis – ein Beispiel des gesuchten Textes. Der Getter wird ohne Parameter erst nach erfolgreicher Suche aufgerufen.
- int — UO Schriftart ID des ausgewählten Datensatzes (0…255 im Client); keine Wahl 0. Dies ist die ID-Spielschriftart, nicht die IDE-Schriftgröße.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineTextFont();
    UO.Print("Font ID: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetextfont-2-feld-einer-bestimmten-zeile-lesen--skriptfunktion"></a>
#### 2. Feld einer bestimmten Zeile lesen – Skriptfunktion

**Parameter und Ablauf:**

- Journal(0) wählt einen neuen Eintrag aus. Index und Wert werden bis Print gelesen.
- Mit der Indexprüfung können Sie zwischen dem Fehlen eines Datensatzes und einem gültigen Null- oder Leerfeld unterscheiden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineTextFont();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetextfont-3-feld-vor-nächster-suche-speichern--skriptklasse"></a>
#### 3. Feld vor nächster Suche speichern – Skriptklasse

**Parameter und Ablauf:**

- Die erste Suche wählt erfolgreich aus, die zweite ersetzt oder setzt die Auswahl zurück. Das gespeicherte Feld enthält bereits eine Kopie des erforderlichen Felds.
- Der gespeicherte var ändert sich bei einer erneuten Suche, dem Löschen oder Empfangen von Nachrichten nicht.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineTextFont();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linetextfont-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-linetextfont-uolinetextfont--uolinetextfont"></a>
#### `UO.LineTextFont()` — `UO.LineTextFont()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-8#helper-8a3e7a99e0656c67).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "linetextfont": return new InjectionValue(selectedJournalEntry?.Font ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linetime"></a>

[Українська](UO-Commands-22#entry-api-uo-linetime) · [Русский](RU-UO-Commands-22#entry-api-uo-linetime) · [English](EN-UO-Commands-17#entry-api-uo-linetime) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linetime) · [Français](FR-UO-Commands-19#entry-api-uo-linetime) · [Italiano](IT-UO-Commands-18#entry-api-uo-linetime) · [Español](ES-UO-Commands-18#entry-api-uo-linetime) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linetime) · [日本語](JA-UO-Commands-20#entry-api-uo-linetime) · [한국어](KO-UO-Commands-19#entry-api-uo-linetime)

<a name="entry-api-uo-linetime-uolinetime"></a>
## UO.LineTime

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-linetime-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LineTime();
```

Gibt den Kalenderzeitstempel des ausgewählten Protokolleintrags zurück.

<a name="entry-api-uo-linetime-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-linetime-rückgabewert"></a>
### Rückgabewert

double — OLE Automatisierung Date, Anzahl der Tage ab 30.12.1899, der Nachkommateil gibt die Tageszeit an. Keine Wahl 0. Es handelt sich nicht um Now()-Millisekunden oder einen ganzen Unix-Zeitstempel. Die Differenz zweier solcher Markierungen wird für Millisekunden mit 86400000 multipliziert.

<a name="entry-api-uo-linetime-verhalten"></a>
### Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Getter führt keine Suche durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis.

<a name="entry-api-uo-linetime-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-linetime-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LineTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linetime-1-feld-nach-der-suche-lesen--direktes-skript"></a>
#### 1. Feld nach der Suche lesen – direktes Skript

**Parameter und Ablauf:**

- hinweis – ein Beispiel des gesuchten Textes. Der Getter wird ohne Parameter erst nach erfolgreicher Suche aufgerufen.
- double — OLE Automatisierung Date, Anzahl der Tage ab 30.12.1899, der Nachkommateil gibt die Tageszeit an. Keine Wahl 0. Es handelt sich nicht um Now()-Millisekunden oder einen ganzen Unix-Zeitstempel. Die Differenz zweier solcher Markierungen wird für Millisekunden mit 86400000 multipliziert.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineTime();
    UO.Print("OLE date: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetime-2-feld-einer-bestimmten-zeile-lesen--skriptfunktion"></a>
#### 2. Feld einer bestimmten Zeile lesen – Skriptfunktion

**Parameter und Ablauf:**

- Journal(0) wählt einen neuen Eintrag aus. Index und Wert werden bis Print gelesen.
- Mit der Indexprüfung können Sie zwischen dem Fehlen eines Datensatzes und einem gültigen Null- oder Leerfeld unterscheiden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineTime();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetime-3-feld-vor-nächster-suche-speichern--skriptklasse"></a>
#### 3. Feld vor nächster Suche speichern – Skriptklasse

**Parameter und Ablauf:**

- Die erste Suche wählt erfolgreich aus, die zweite ersetzt oder setzt die Auswahl zurück. Das gespeicherte Feld enthält bereits eine Kopie des erforderlichen Felds.
- Der gespeicherte var ändert sich bei einer erneuten Suche, dem Löschen oder Empfangen von Nachrichten nicht.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineTime();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linetime-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-linetime-uolinetime--uolinetime"></a>
#### `UO.LineTime()` — `UO.LineTime()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-0255997a1657c575).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "linetime": return new InjectionValue(selectedJournalEntry?.Timestamp ?? 0d);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-linetype"></a>

[Українська](UO-Commands-22#entry-api-uo-linetype) · [Русский](RU-UO-Commands-22#entry-api-uo-linetype) · [English](EN-UO-Commands-17#entry-api-uo-linetype) · [Deutsch](DE-UO-Commands-18#entry-api-uo-linetype) · [Français](FR-UO-Commands-19#entry-api-uo-linetype) · [Italiano](IT-UO-Commands-18#entry-api-uo-linetype) · [Español](ES-UO-Commands-18#entry-api-uo-linetype) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-linetype) · [日本語](JA-UO-Commands-20#entry-api-uo-linetype) · [한국어](KO-UO-Commands-19#entry-api-uo-linetype)

<a name="entry-api-uo-linetype-uolinetype"></a>
## UO.LineType

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-linetype-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LineType();
```

Gibt die Textkategorie des ausgewählten Protokolleintrags zurück.

<a name="entry-api-uo-linetype-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-linetype-rückgabewert"></a>
### Rückgabewert

int - Kategorie TextType des Kunden: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Keine Wahl 0. Dies ist eine Anzeigekategorie, nicht serial, nicht graphic und nicht MessageType.

<a name="entry-api-uo-linetype-verhalten"></a>
### Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Getter führt keine Suche durch und wählt nicht die neueste Zeile aus. Null-/Leerwerte können gültige Daten sein; Betrachten Sie das Suchergebnis.

<a name="entry-api-uo-linetype-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-linetype-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LineType();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-linetype-1-feld-nach-der-suche-lesen--direktes-skript"></a>
#### 1. Feld nach der Suche lesen – direktes Skript

**Parameter und Ablauf:**

- hinweis – ein Beispiel des gesuchten Textes. Der Getter wird ohne Parameter erst nach erfolgreicher Suche aufgerufen.
- int - Kategorie TextType des Kunden: 0 CLIENT, 1 SYSTEM, 2 OBJECT, 3 GUILD_ALLY. Keine Wahl 0. Dies ist eine Anzeigekategorie, nicht serial, nicht graphic und nicht MessageType.

```csharp
if (Truth(UO.InJournal("notice") > 0))
{
    var value = UO.LineType();
    UO.Print("Text category: " + Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetype-2-feld-einer-bestimmten-zeile-lesen--skriptfunktion"></a>
#### 2. Feld einer bestimmten Zeile lesen – Skriptfunktion

**Parameter und Ablauf:**

- Journal(0) wählt einen neuen Eintrag aus. Index und Wert werden bis Print gelesen.
- Mit der Indexprüfung können Sie zwischen dem Fehlen eines Datensatzes und einem gültigen Null- oder Leerfeld unterscheiden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Journal(0);
    var index = UO.LineIndex();
    var value = UO.LineType();
    if (Truth(index >= 0))
    {
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-linetype-3-feld-vor-nächster-suche-speichern--skriptklasse"></a>
#### 3. Feld vor nächster Suche speichern – Skriptklasse

**Parameter und Ablauf:**

- Die erste Suche wählt erfolgreich aus, die zweite ersetzt oder setzt die Auswahl zurück. Das gespeicherte Feld enthält bereits eine Kopie des erforderlichen Felds.
- Der gespeicherte var ändert sich bei einer erneuten Suche, dem Löschen oder Empfangen von Nachrichten nicht.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.InJournal("success") > 0))
        {
            var saved = UO.LineType();
            var nextMatch = UO.InJournal("failed");
            UO.Print("Saved: " + Convert.ToString(saved));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-linetype-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-linetype-uolinetype--uolinetype"></a>
#### `UO.LineType()` — `UO.LineType()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#helper-96546328b6a7f779).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "linetype": return new InjectionValue(selectedJournalEntry?.TextType ?? 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-loadhotkeys"></a>

[Українська](UO-Commands-22#entry-api-uo-loadhotkeys) · [Русский](RU-UO-Commands-22#entry-api-uo-loadhotkeys) · [English](EN-UO-Commands-17#entry-api-uo-loadhotkeys) · [Deutsch](DE-UO-Commands-18#entry-api-uo-loadhotkeys) · [Français](FR-UO-Commands-19#entry-api-uo-loadhotkeys) · [Italiano](IT-UO-Commands-18#entry-api-uo-loadhotkeys) · [Español](ES-UO-Commands-18#entry-api-uo-loadhotkeys) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-loadhotkeys) · [日本語](JA-UO-Commands-20#entry-api-uo-loadhotkeys) · [한국어](KO-UO-Commands-19#entry-api-uo-loadhotkeys)

<a name="entry-api-uo-loadhotkeys-uoloadhotkeys"></a>
## UO.LoadHotkeys

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-loadhotkeys-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.LoadHotkeys();
```

Lädt gespeicherte Makros und Hotkeys.

<a name="entry-api-uo-loadhotkeys-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-loadhotkeys-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-loadhotkeys-verhalten"></a>
### Verhalten

- LoadHotkeys ruft _world.Macros.Load über Invoke auf. Die aktuelle Makrotabelle wird durch lokale Profildaten ersetzt.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

<a name="entry-api-uo-loadhotkeys-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-loadhotkeys-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.LoadHotkeys");
UO.LoadHotkeys();
```

<a name="entry-api-uo-loadhotkeys-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Lädt gespeicherte Makros und Hotkeys.

```csharp
UO.LoadHotkeys();
```

<a name="entry-api-uo-loadhotkeys-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- LoadHotkeys ruft _world.Macros.Load über Invoke auf. Die aktuelle Makrotabelle wird durch lokale Profildaten ersetzt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.ProfileName());
    UO.LoadHotkeys();
    return null;
}
```

<a name="entry-api-uo-loadhotkeys-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.LoadHotkeys();
        UO.Print("Macros loaded");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-loadhotkeys-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-loadhotkeys-uoloadhotkeys--uoloadhotkeys"></a>
#### `UO.LoadHotkeys()` — `UO.LoadHotkeys()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-2#helper-28cf5f8d3d289284).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LoadHotkeys`](DE-Runtime-Helpers-F#helper-f64758d6b573bfc5): `bridge.LoadHotkeys()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "loadhotkeys": bridge.LoadHotkeys(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lowjournal"></a>

[Українська](UO-Commands-22#entry-api-uo-lowjournal) · [Русский](RU-UO-Commands-22#entry-api-uo-lowjournal) · [English](EN-UO-Commands-17#entry-api-uo-lowjournal) · [Deutsch](DE-UO-Commands-18#entry-api-uo-lowjournal) · [Français](FR-UO-Commands-19#entry-api-uo-lowjournal) · [Italiano](IT-UO-Commands-18#entry-api-uo-lowjournal) · [Español](ES-UO-Commands-18#entry-api-uo-lowjournal) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lowjournal) · [日本語](JA-UO-Commands-20#entry-api-uo-lowjournal) · [한국어](KO-UO-Commands-19#entry-api-uo-lowjournal)

<a name="entry-api-uo-lowjournal-uolowjournal"></a>
## UO.LowJournal

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-lowjournal-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LowJournal();
```

Gibt den minimal verfügbaren Protokollindex zurück.

<a name="entry-api-uo-lowjournal-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-lowjournal-rückgabewert"></a>
### Rückgabewert
int: -1 wenn das Magazin leer ist; andernfalls ist 0 der Index des neuesten verfügbaren Datensatzes. Journal/GetJournal verwenden Nullindizes vom neuen zum alten Datensatz; ein positives Ergebnis InJournal verwendet eine andere Einzelzählung.

<a name="entry-api-uo-lowjournal-verhalten"></a>
### Verhalten

- Neue Nachrichten und Aufräumarbeiten verändern die Grenzen. Die Reihenfolge hier ist Journal(0) vom neuen Eintrag zum alten Eintrag.

<a name="entry-api-uo-lowjournal-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-lowjournal-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LowJournal();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lowjournal-1-auf-einträge-prüfen--direktes-skript"></a>
#### 1. Auf Einträge prüfen – direktes Skript

**Parameter und Ablauf:**

- Eine negative Grenze bedeutet einen leeren Puffer.
- Wenn der Puffer nicht leer ist, liest Journal(0) einen neuen Eintrag.

```csharp
if (Truth(UO.LowJournal() >= 0))
{
    var text = UO.Journal(0);
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lowjournal-2-zeile-an-der-grenze-lesen--skriptfunktion"></a>
#### 2. Zeile an der Grenze lesen – Skriptfunktion

**Parameter und Ablauf:**

- Der Index wird direkt an Journal übergeben, ohne dass eins abgezogen wird.
- Der Index kann sich mit eingehenden Nachrichten verschieben; Der Puffer wird zwischen Aufrufen nicht eingefroren.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var index = UO.LowJournal();
    if (Truth(index >= 0))
    {
        var text = UO.Journal(index);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lowjournal-3-aktuellen-protokollbereich-lesen--skriptklasse"></a>
#### 3. Aktuellen Protokollbereich lesen – Skriptklasse

**Parameter und Ablauf:**

- LowJournal und HighJournal bilden die Grenzen der Indizes. Es ist nicht die Anzahl der Zeilen; Der Protokollinhalt kann sich zwischen den Anrufen ändern.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        int first = UO.LowJournal();
        int last = UO.HighJournal();
        if (first > last)
            return null;
        for (int index = first; index <= last; index++)
            UO.Print($"{index}: {UO.Journal(index)}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lowjournal-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-lowjournal-uolowjournal--uolowjournal"></a>
#### `UO.LowJournal()` — `UO.LowJournal()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a21f1e736cd3677b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalEntryCount`](DE-Runtime-Helpers-6#helper-6a5f444900d40366): `bridge.JournalEntryCount()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "lowjournal": return new InjectionValue(bridge.JournalEntryCount() == 0 ? -1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-luck"></a>

[Українська](UO-Commands-22#entry-api-uo-luck) · [Русский](RU-UO-Commands-22#entry-api-uo-luck) · [English](EN-UO-Commands-17#entry-api-uo-luck) · [Deutsch](DE-UO-Commands-18#entry-api-uo-luck) · [Français](FR-UO-Commands-19#entry-api-uo-luck) · [Italiano](IT-UO-Commands-18#entry-api-uo-luck) · [Español](ES-UO-Commands-18#entry-api-uo-luck) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-luck) · [日本語](JA-UO-Commands-20#entry-api-uo-luck) · [한국어](KO-UO-Commands-19#entry-api-uo-luck)

<a name="entry-api-uo-luck-uoluck"></a>
## UO.Luck

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-luck-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Luck();
```

Liest den Statuszähler deines Charakters: Glückspunkte.

<a name="entry-api-uo-luck-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-luck-rückgabewert"></a>
### Rückgabewert

int – Glückspunkte, 0..65535 im Kundenmodell. 0 kann ein echter Wert, keine Daten oder ein fehlender/zerstörter Player sein. Dies ist eine Menge, nicht bool, ID oder type: 1 bedeutet eine Einheit, nicht Erfolg. Der Befehl iteriert nicht über Objekte und gibt kein Array zurück.

<a name="entry-api-uo-luck-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.Luck, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- Luck liest als UInt16 gespeicherte Server-Glückspunkte aus dem Status type >= 4. Dabei handelt es sich nicht um einen Prozentsatz, keine Zufallszahl oder eine Garantie für die Qualität der Beute. Beim Lesen berechnet der Kunde nicht die Droprate und fügt keine Ausrüstungsboni hinzu.
- CharacterStatus prüft vor der Aktualisierung den erforderlichen Text. Weight ist in seinem eigenen erweiterten Status verfügbar, Slots – ab type 3, Luck – ab type 4, Server WeightMax – ab type 5. Ein kompaktes/altes Paket ohne optionalen Zähler verlässt seinen vorherigen Cache. Der neue Spieler beginnt bei Null; Der Anruf beweist nicht den Erhalt eines neuen Status.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.

<a name="entry-api-uo-luck-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-luck-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Luck();
UO.Print("Luck: " + Convert.ToString(result));
```

<a name="entry-api-uo-luck-1-gespeicherten-zähler-anzeigen--direktes-skript"></a>
#### 1. Gespeicherten Zähler anzeigen – direktes Skript

**Parameter und Ablauf:**

- value speichert einen Aufruf ohne Argumente für sein eigenes Zeichen; Convert.ToString formatiert die Zahl für das Protokoll, ohne ihre Bedeutung zu ändern.

```csharp
var value = UO.Luck();
UO.Print("Luck: " + Convert.ToString(value));
```

<a name="entry-api-uo-luck-2-änderung-beobachten--skriptfunktion"></a>
#### 2. Änderung beobachten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait(500) trennt Vorher und Nachher um 500 Millisekunden. Die Differenz kann positiv, null oder negativ sein; Zwischenaktualisierungen und Charakteränderungen können übersprungen werden. Pause ist ein Beispiel.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Luck();
    await Delay(500);
    var after = UO.Luck();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-luck-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- LuckAtLeast(Minimum) erhält eine numerische Anforderung; 1000 ist ein Beispiel, kein Grenzwert oder Prozentsatz. Lehnt die Abwesenheit eines Spielers ab, liest Glück einmal und gibt bool: true oder false nach Wert >= Minimum zurück. Glück selbst ist nicht bool. Zwischengespeicherte Punkte werden verglichen und Beuteverluste werden nicht vorhergesagt.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(Truth(LuckAtLeast(1000)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic LuckAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Luck();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-luck-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-luck-uoluck--uoluck"></a>
#### `UO.Luck()` — `UO.Luck()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-cfa7193494159889).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Luck`](DE-Runtime-Helpers-E#helper-e85e223d751ec801): `bridge.Luck`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "luck": return new InjectionValue(bridge.Luck);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-mfgi"></a>

[Українська](UO-Commands-22#entry-api-uo-mfgi) · [Русский](RU-UO-Commands-22#entry-api-uo-mfgi) · [English](EN-UO-Commands-17#entry-api-uo-mfgi) · [Deutsch](DE-UO-Commands-18#entry-api-uo-mfgi) · [Français](FR-UO-Commands-19#entry-api-uo-mfgi) · [Italiano](IT-UO-Commands-18#entry-api-uo-mfgi) · [Español](ES-UO-Commands-18#entry-api-uo-mfgi) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-mfgi) · [日本語](JA-UO-Commands-20#entry-api-uo-mfgi) · [한국어](KO-UO-Commands-19#entry-api-uo-mfgi)

<a name="entry-api-uo-mfgi-uomfgi"></a>
## UO.MFGI

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-mfgi-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.MFGI();
```

Druckt die aktuelle Liste der Suchergebnisse.

<a name="entry-api-uo-mfgi-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-mfgi-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-mfgi-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias liest GetFoundItems, formatiert jedes serial als 0xXXXXXXXX und verkettet die Zeilen mit einem „|“ Trennzeichen. Es wird keine neue Suche durchgeführt; Eine leere Liste ergibt eine leere Zeichenfolge.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

<a name="entry-api-uo-mfgi-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-mfgi-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.MFGI");
UO.MFGI();
```

<a name="entry-api-uo-mfgi-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Druckt die aktuelle Liste der Suchergebnisse.

```csharp
UO.MFGI();
```

<a name="entry-api-uo-mfgi-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias liest GetFoundItems, formatiert jedes serial als 0xXXXXXXXX und verkettet die Zeilen mit einem „|“ Trennzeichen. Es wird keine neue Suche durchgeführt; Eine leere Liste ergibt eine leere Zeichenfolge.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FindType("0x0E21");
    UO.MFGI();
    return null;
}
```

<a name="entry-api-uo-mfgi-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.MFGI();
        UO.Print(UO.GetArrayLength(UO.GetFoundItems()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-mfgi-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-mfgi-uomfgi--uomfgi"></a>
#### `UO.MFGI()` — `UO.MFGI()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-5#helper-545117d72a8959d0).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFoundItems`](DE-Runtime-Helpers-5#helper-5b5b73bb7c444dbf): `bridge.GetFoundItems()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "mfgi":

                    SystemMessage(string.Join(" | ", bridge.GetFoundItems().Select(id => $"0x{id:X8}")));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-makefakeitem"></a>

[Українська](UO-Commands-22#entry-api-uo-makefakeitem) · [Русский](RU-UO-Commands-22#entry-api-uo-makefakeitem) · [English](EN-UO-Commands-17#entry-api-uo-makefakeitem) · [Deutsch](DE-UO-Commands-18#entry-api-uo-makefakeitem) · [Français](FR-UO-Commands-19#entry-api-uo-makefakeitem) · [Italiano](IT-UO-Commands-18#entry-api-uo-makefakeitem) · [Español](ES-UO-Commands-18#entry-api-uo-makefakeitem) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-makefakeitem) · [日本語](JA-UO-Commands-20#entry-api-uo-makefakeitem) · [한국어](KO-UO-Commands-19#entry-api-uo-makefakeitem)

<a name="entry-api-uo-makefakeitem-uomakefakeitem"></a>
## UO.MakeFakeItem

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-makefakeitem-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.MakeFakeItem(object? @type);
void UO.MakeFakeItem(object? @type, object? serial);
void UO.MakeFakeItem(object? @type, object? serial, object? count);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color, object? x);
void UO.MakeFakeItem(object? @type, object? serial, object? count, object? color, object? x, object? y);
```

Erstellt oder ändert nur ein lokales Clientelement.

<a name="entry-api-uo-makefakeitem-parameter"></a>
### Parameter

- `type` – Pflicht graphic 1..65535; Unbenannt type bis ResolveType: Dieser Legacy-Zweig verwendet Arg/int.
- `serial` – Optionaler serial-Artikel. 0 (Standard) weist ein freies ID aus dem lokalen Bereich um 0x7FFEFFFF zu; Ein explizites Element serial kann mit einem bereits geladenen Element übereinstimmen und sein lokales Modell ändern.
- `count` – Optionale Menge, Standard 1. Das Kraftschluss wird zu 1; maximal 65535.
- `color` – Optional hue, Standard 0; begrenzt auf 0..65535.
- `x` – Optionale Weltkoordinaten, Standard self; Negative verwenden self und beschränken sich dann auf 0..65535. Z ist immer der aktuelle Spieler.Z.
- `y` – Optionale Weltkoordinaten, Standard self; Negative verwenden self und beschränken sich dann auf 0..65535. Z ist immer der aktuelle Spieler.Z.

<a name="entry-api-uo-makefakeitem-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-makefakeitem-verhalten"></a>
### Verhalten

- CreateFakeItem erfordert Spieler und gültiges graphic/Gegenstand serial. GetOrCreateItem gibt das lokale Modell zurück; Wenn es sich in einem Container befindet, wird die Verbindung gelöscht. Weist ground Container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true zu, IsDamageable=false und IsMulti=false.
- Der Legacy-Befehl verwirft das zurückgegebene serial. Wenn 0 eine Fehlermeldung anzeigt. Der Server erstellt den Gegenstand nicht: Die Aktion stellt keinen echten Gegenstand, keine Beute oder Übertragungsrechte bereit. Belassen Sie beispielsweise serial=0.

<a name="entry-api-uo-makefakeitem-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-makefakeitem-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.MakeFakeItem");
UO.MakeFakeItem(0x0E21);
```

<a name="entry-api-uo-makefakeitem-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Erstellt oder ändert nur ein lokales Clientelement.

```csharp
UO.MakeFakeItem(0x0E21);
```

<a name="entry-api-uo-makefakeitem-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- CreateFakeItem erfordert Spieler und gültiges graphic/Gegenstand serial. GetOrCreateItem gibt das lokale Modell zurück; Wenn es sich in einem Container befindet, wird die Verbindung gelöscht. Weist ground Container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true zu, IsDamageable=false und IsMulti=false.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MakeFakeItem(0x0E21, 0, 5, 0);
    return null;
}
```

<a name="entry-api-uo-makefakeitem-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der Legacy-Befehl verwirft das zurückgegebene serial. Wenn 0 eine Fehlermeldung anzeigt. Der Server erstellt den Gegenstand nicht: Die Aktion stellt keinen echten Gegenstand, keine Beute oder Übertragungsrechte bereit. Belassen Sie beispielsweise serial=0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.MakeFakeItem(0x0E21, 0, 1, 0, UO.GetX(), UO.GetY());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-makefakeitem-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype--uomakefakeitemany"></a>
#### `UO.MakeFakeItem(type)` — `UO.MakeFakeItem(Any)`

**Parameter:** `type` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](DE-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial--uomakefakeitemanyany"></a>
#### `UO.MakeFakeItem(type, serial)` — `UO.MakeFakeItem(Any,Any)`

**Parameter:** `type` (Any), `serial` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](DE-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial-count--uomakefakeitemanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count)` — `UO.MakeFakeItem(Any,Any,Any)`

**Parameter:** `type` (Any), `serial` (Any), `count` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](DE-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial-count-color--uomakefakeitemanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color)` — `UO.MakeFakeItem(Any,Any,Any,Any)`

**Parameter:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](DE-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial-count-color-x--uomakefakeitemanyanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color, x)` — `UO.MakeFakeItem(Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any), `x` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](DE-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<a name="entry-api-uo-makefakeitem-uomakefakeitemtype-serial-count-color-x-y--uomakefakeitemanyanyanyanyanyany"></a>
#### `UO.MakeFakeItem(type, serial, count, color, x, y)` — `UO.MakeFakeItem(Any,Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `serial` (Any), `count` (Any), `color` (Any), `x` (Any), `y` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-0#helper-06f9a7d81282d353).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CreateFakeItem`](DE-Runtime-Helpers-E#helper-eb0d0dbf66ecd61d): `bridge.CreateFakeItem(graphic, serial, amount, hue, x, y)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "makefakeitem":

                {

                    int graphic = Arg(0);

                    int serial = Arg(1, 0);

                    int amount = Arg(2, 1);

                    int hue = Arg(3, 0);

                    int x = Arg(4, bridge.GetX(bridge.Self));

                    int y = Arg(5, bridge.GetY(bridge.Self));

                    int createdSerial = bridge.CreateFakeItem(graphic, serial, amount, hue, x, y);

                    if (createdSerial == 0)

                        SystemMessage("MakeFakeItem: invalid graphic/serial or no active player.");

                    break;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-mana"></a>

[Українська](UO-Commands-22#entry-api-uo-mana) · [Русский](RU-UO-Commands-22#entry-api-uo-mana) · [English](EN-UO-Commands-17#entry-api-uo-mana) · [Deutsch](DE-UO-Commands-18#entry-api-uo-mana) · [Français](FR-UO-Commands-19#entry-api-uo-mana) · [Italiano](IT-UO-Commands-18#entry-api-uo-mana) · [Español](ES-UO-Commands-18#entry-api-uo-mana) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-mana) · [日本語](JA-UO-Commands-20#entry-api-uo-mana) · [한국어](KO-UO-Commands-19#entry-api-uo-mana)

<a name="entry-api-uo-mana-uomana"></a>
## UO.Mana

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-mana-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.Mana();
```

Liest das aktuelle Mana aus dem lokalen Modell.

<a name="entry-api-uo-mana-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-mana-rückgabewert"></a>
### Rückgabewert

int ist der Wert des Feldes Mana, kein Prozentsatz oder bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

<a name="entry-api-uo-mana-verhalten"></a>
### Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

<a name="entry-api-uo-mana-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-mana-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.Mana();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-mana-1-drucken-sie-den-wert-ihres-charakters-aus--direktes-skript"></a>
#### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.Mana();
UO.Print("Mana: " + Convert.ToString(value));
```

<a name="entry-api-uo-mana-2-wert-in-prüfung-oder-berechnung-anwenden--skriptfunktion"></a>
#### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Mana();
    if (Truth(value >= 10))
    {
        UO.Print("At least ten mana points are known");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-mana-3-vollständige-hilfsfunktion-readvalue--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion ReadValue – Skriptklasse

**Parameter und Ablauf:**

- Dieser Name hat keine Form mit ID. ReadValue ohne Parameter liest self; Die beiden Anrufe werden durch UO.Wait(1000) getrennt. Beim Vergleich zweier Snapshots können Zwischenänderungen übersehen werden.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Mana();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-mana-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-mana-uomana--uomana"></a>
#### `UO.Mana()` — `UO.Mana()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-D#helper-d046fb270cdbc90f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Mana`](DE-Runtime-Helpers-3#helper-3233fd8bd13bf59f): `bridge.Mana`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "mana": return new InjectionValue(bridge.Mana);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


