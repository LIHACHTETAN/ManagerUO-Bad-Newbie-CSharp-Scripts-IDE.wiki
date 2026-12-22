# UO-Befehle 25

<a name="entry-api-uo-tradecount"></a>

[Українська](UO-Commands-30#entry-api-uo-tradecount) · [Русский](RU-UO-Commands-30#entry-api-uo-tradecount) · [English](EN-UO-Commands-23#entry-api-uo-tradecount) · [Deutsch](DE-UO-Commands-25#entry-api-uo-tradecount) · [Français](FR-UO-Commands-25#entry-api-uo-tradecount) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradecount) · [Español](ES-UO-Commands-24#entry-api-uo-tradecount) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradecount) · [日本語](JA-UO-Commands-27#entry-api-uo-tradecount) · [한국어](KO-UO-Commands-25#entry-api-uo-tradecount)

<a name="entry-api-uo-tradecount-uotradecount"></a>
## UO.TradeCount

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-tradecount-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.TradeCount();
```

Gibt die Anzahl der offenen Austauschfenster zurück.

<a name="entry-api-uo-tradecount-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-tradecount-rückgabewert"></a>
### Rückgabewert

int: Anzahl der Fenster ab 0. Dies ist eine Größe, nicht bool; Um die Verfügbarkeit zu prüfen, verwenden Sie > 0.

<a name="entry-api-uo-tradecount-verhalten"></a>
### Verhalten

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade Zahlenfenster mit 1; TradeContainer/TradeOpponent/TradeName und alle Formen von TradeCheck – ab 0. Dies ist eine offensichtliche Kompatibilität dieses Clients: Externe Nachschlagewerke für verschiedene Engines verwenden unterschiedliche Referenzpunkte.
- Das Lesen erfolgt im Spielthread unter Verwendung von Live-Fenstern der aktuellen Welt. Geschlossene Fenster zählen nicht. Leseaufrufe senden keine Pakete und warten nicht auf eine Antwort. Die Reihenfolge von UI kann sich beim Öffnen, Schließen und Verschieben des Fensters nach oben ändern; Die Nummer ist keine dauerhafte Kennung.
- ConfirmTrade und sein TradeCheck-Datensatz senden das Paket nur, wenn sich die Zustimmung ändert. Die Zustimmung einer anderen Person wird vom Server bestimmt. CancelTrade sendet die Stornierung einmalig. 1/true ist der örtliche Status/die Verarbeitung und keine Garantie für den Abschluss des Austauschs. Namen und beide Vereinbarungen beweisen nicht, dass sich die Zusammensetzung der Gegenstände nicht geändert hat.

<a name="entry-api-uo-tradecount-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-tradecount-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.TradeCount();
UO.Print("TradeCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradecount-1-direktes-lesen-oder-handeln--direktes-drehbuch"></a>
#### 1. Direktes Lesen oder Handeln – direktes Drehbuch

**Parameter und Ablauf:**

- Der Aufruf erfolgt einmalig, das Ergebnis wird in value/result gespeichert. 0 ist der erste Index, 1 ist die erste Zahl (siehe Syntax dieses Befehls). HEX zeigt numerisches serial; Konvertieren.ToString – Zahl oder Zeichenfolge.

```csharp
var value = UO.TradeCount();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradecount-2-andere-skripte-und-optionen--skriptfunktion"></a>
#### 2. Andere Skripte und Optionen – Skriptfunktion

**Parameter und Ablauf:**

- Vorher/Nachher – zwei separate Schnappschüsse mit einem Intervall von 500 Millisekunden. Die Pause wartet nicht auf einen bestimmten Austausch; Zwischen den Lesungen kann sich der Zustand mehrmals ändern.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.TradeCount();
    await Delay(500);
    var after = UO.TradeCount();
    UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-tradecount-3-vollständiger-helfer-mit-allen-funktionen--skriptklasse"></a>
#### 3. Vollständiger Helfer mit allen Funktionen – Skriptklasse

**Parameter und Ablauf:**

- Der Helfer ist vollständig angegeben und wird tatsächlich vom Main aus angerufen. Bereichs-/ID-Prüfungen verringern das Fehlerrisiko, aber mehrere Aufrufe sind nicht atomar: Das Fenster kann sich zwischen ihnen ändern. Für Aktion expectedPartner – gespeichertes serial-Zeichen; Dies ist keine Überprüfung des Preises oder Inhalts der Börse.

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
        var value = ReadTradeState();
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeState()
    {
        return UO.TradeCount();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradecount-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-tradecount-uotradecount--uotradecount"></a>
#### `UO.TradeCount()` — `UO.TradeCount()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeCount`](DE-Runtime-Helpers-4#helper-4e892098d58c7d3b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCount`](DE-Runtime-Helpers-0#helper-097b3d17d421b097): `bridge.TradeCount()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int TradeCount() => bridge.TradeCount();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradename"></a>

[Українська](UO-Commands-30#entry-api-uo-tradename) · [Русский](RU-UO-Commands-30#entry-api-uo-tradename) · [English](EN-UO-Commands-23#entry-api-uo-tradename) · [Deutsch](DE-UO-Commands-25#entry-api-uo-tradename) · [Français](FR-UO-Commands-25#entry-api-uo-tradename) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradename) · [Español](ES-UO-Commands-24#entry-api-uo-tradename) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradename) · [日本語](JA-UO-Commands-27#entry-api-uo-tradename) · [한국어](KO-UO-Commands-25#entry-api-uo-tradename)

<a name="entry-api-uo-tradename-uotradename"></a>
## UO.TradeName

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-tradename-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.TradeName(object? windowIndex);
```

Gibt den Namen des Partners aus dem Austauschfenster nach Index von Null zurück.

<a name="entry-api-uo-tradename-parameter"></a>
### Parameter

- `windowIndex` – Ganzzahl: aktueller Fensterindex von 0 bis TradeCount()-1. Ein negativer oder fehlender Index führt zu einem leeren Ergebnis. Das ist nicht serial.

<a name="entry-api-uo-tradename-rückgabewert"></a>
### Rückgabewert

string: gespeicherter Partnername; leere Zeichenfolge, wenn kein Fenster/Name vorhanden ist. Der Name des Containerelements wird nicht verwendet.

<a name="entry-api-uo-tradename-verhalten"></a>
### Verhalten

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade Zahlenfenster mit 1; TradeContainer/TradeOpponent/TradeName und alle Formen von TradeCheck – ab 0. Dies ist eine offensichtliche Kompatibilität dieses Clients: Externe Nachschlagewerke für verschiedene Engines verwenden unterschiedliche Referenzpunkte.
- Das Lesen erfolgt im Spielthread unter Verwendung von Live-Fenstern der aktuellen Welt. Geschlossene Fenster zählen nicht. Leseaufrufe senden keine Pakete und warten nicht auf eine Antwort. Die Reihenfolge von UI kann sich beim Öffnen, Schließen und Verschieben des Fensters nach oben ändern; Die Nummer ist keine dauerhafte Kennung.
- ConfirmTrade und sein TradeCheck-Datensatz senden das Paket nur, wenn sich die Zustimmung ändert. Die Zustimmung einer anderen Person wird vom Server bestimmt. CancelTrade sendet die Stornierung einmalig. 1/true ist der örtliche Status/die Verarbeitung und keine Garantie für den Abschluss des Austauschs. Namen und beide Vereinbarungen beweisen nicht, dass sich die Zusammensetzung der Gegenstände nicht geändert hat.

<a name="entry-api-uo-tradename-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-tradename-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.TradeName(0);
UO.Print("TradeName: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradename-1-direktes-lesen-oder-handeln--direktes-drehbuch"></a>
#### 1. Direktes Lesen oder Handeln – direktes Drehbuch

**Parameter und Ablauf:**

- Der Aufruf erfolgt einmalig, das Ergebnis wird in value/result gespeichert. 0 ist der erste Index, 1 ist die erste Zahl (siehe Syntax dieses Befehls). HEX zeigt numerisches serial; Konvertieren.ToString – Zahl oder Zeichenfolge.

```csharp
var value = UO.TradeName(0);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradename-2-andere-skripte-und-optionen--skriptfunktion"></a>
#### 2. Andere Skripte und Optionen – Skriptfunktion

**Parameter und Ablauf:**

- total – Momentaufnahme der Anzahl der Fenster; index – aktueller Index/Nummer. Das Aufzählungsbeispiel bestätigt nichts. In GetTradeContainer lesen zwei Aufrufe ihren Container (1) und den eines anderen (2) des ersten Fensters (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeName(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-tradename-3-vollständiger-helfer-mit-allen-funktionen--skriptklasse"></a>
#### 3. Vollständiger Helfer mit allen Funktionen – Skriptklasse

**Parameter und Ablauf:**

- Der Helfer ist vollständig angegeben und wird tatsächlich vom Main aus angerufen. Bereichs-/ID-Prüfungen verringern das Fehlerrisiko, aber mehrere Aufrufe sind nicht atomar: Das Fenster kann sich zwischen ihnen ändern. Für Aktion expectedPartner – gespeichertes serial-Zeichen; Dies ist keine Überprüfung des Preises oder Inhalts der Börse.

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
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "";
        }

        return UO.TradeName(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradename-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-tradename-uotradenamewindowindex--uotradenameany"></a>
#### `UO.TradeName(windowIndex)` — `UO.TradeName(Any)`

**Parameter:** `windowIndex` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeName`](DE-Runtime-Helpers-A#helper-a38dd701b305e764).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeName`](DE-Runtime-Helpers-3#helper-30d163f0a3f82410): `bridge.TradeName(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string TradeName(InjectionValue windowIndex) => bridge.TradeName(NumberConversions.ToInt(windowIndex));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradeopponent"></a>

[Українська](UO-Commands-30#entry-api-uo-tradeopponent) · [Русский](RU-UO-Commands-30#entry-api-uo-tradeopponent) · [English](EN-UO-Commands-23#entry-api-uo-tradeopponent) · [Deutsch](DE-UO-Commands-25#entry-api-uo-tradeopponent) · [Français](FR-UO-Commands-25#entry-api-uo-tradeopponent) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradeopponent) · [Español](ES-UO-Commands-24#entry-api-uo-tradeopponent) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradeopponent) · [日本語](JA-UO-Commands-27#entry-api-uo-tradeopponent) · [한국어](KO-UO-Commands-25#entry-api-uo-tradeopponent)

<a name="entry-api-uo-tradeopponent-uotradeopponent"></a>
## UO.TradeOpponent

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-tradeopponent-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.TradeOpponent(object? windowIndex);
```

Gibt serial des Partnercontainers als Hex-String zurück; Dies ist kein ID-Zeichen.

<a name="entry-api-uo-tradeopponent-parameter"></a>
### Parameter

- `windowIndex` – Ganzzahl: aktueller Fensterindex von 0 bis TradeCount()-1. Ein negativer oder fehlender Index führt zu einem leeren Ergebnis. Das ist nicht serial.

<a name="entry-api-uo-tradeopponent-rückgabewert"></a>
### Rückgabewert

string: Hex serial der Container-ID2 einer anderen Person; „0x00000000“, wenn kein Fenster vorhanden ist. Für ein ID-Zeichen verwenden Sie GetTradeOpponent(Index + 1).

<a name="entry-api-uo-tradeopponent-verhalten"></a>
### Verhalten

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade Zahlenfenster mit 1; TradeContainer/TradeOpponent/TradeName und alle Formen von TradeCheck – ab 0. Dies ist eine offensichtliche Kompatibilität dieses Clients: Externe Nachschlagewerke für verschiedene Engines verwenden unterschiedliche Referenzpunkte.
- Das Lesen erfolgt im Spielthread unter Verwendung von Live-Fenstern der aktuellen Welt. Geschlossene Fenster zählen nicht. Leseaufrufe senden keine Pakete und warten nicht auf eine Antwort. Die Reihenfolge von UI kann sich beim Öffnen, Schließen und Verschieben des Fensters nach oben ändern; Die Nummer ist keine dauerhafte Kennung.
- ConfirmTrade und sein TradeCheck-Datensatz senden das Paket nur, wenn sich die Zustimmung ändert. Die Zustimmung einer anderen Person wird vom Server bestimmt. CancelTrade sendet die Stornierung einmalig. 1/true ist der örtliche Status/die Verarbeitung und keine Garantie für den Abschluss des Austauschs. Namen und beide Vereinbarungen beweisen nicht, dass sich die Zusammensetzung der Gegenstände nicht geändert hat.

<a name="entry-api-uo-tradeopponent-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-tradeopponent-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.TradeOpponent(0);
UO.Print("TradeOpponent: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradeopponent-1-direktes-lesen-oder-handeln--direktes-drehbuch"></a>
#### 1. Direktes Lesen oder Handeln – direktes Drehbuch

**Parameter und Ablauf:**

- Der Aufruf erfolgt einmalig, das Ergebnis wird in value/result gespeichert. 0 ist der erste Index, 1 ist die erste Zahl (siehe Syntax dieses Befehls). HEX zeigt numerisches serial; Konvertieren.ToString – Zahl oder Zeichenfolge.

```csharp
var value = UO.TradeOpponent(0);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradeopponent-2-andere-skripte-und-optionen--skriptfunktion"></a>
#### 2. Andere Skripte und Optionen – Skriptfunktion

**Parameter und Ablauf:**

- total – Momentaufnahme der Anzahl der Fenster; index – aktueller Index/Nummer. Das Aufzählungsbeispiel bestätigt nichts. In GetTradeContainer lesen zwei Aufrufe ihren Container (1) und den eines anderen (2) des ersten Fensters (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeOpponent(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-tradeopponent-3-vollständiger-helfer-mit-allen-funktionen--skriptklasse"></a>
#### 3. Vollständiger Helfer mit allen Funktionen – Skriptklasse

**Parameter und Ablauf:**

- Der Helfer ist vollständig angegeben und wird tatsächlich vom Main aus angerufen. Bereichs-/ID-Prüfungen verringern das Fehlerrisiko, aber mehrere Aufrufe sind nicht atomar: Das Fenster kann sich zwischen ihnen ändern. Für Aktion expectedPartner – gespeichertes serial-Zeichen; Dies ist keine Überprüfung des Preises oder Inhalts der Börse.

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
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "0x00000000";
        }

        return UO.TradeOpponent(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradeopponent-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-tradeopponent-uotradeopponentwindowindex--uotradeopponentany"></a>
#### `UO.TradeOpponent(windowIndex)` — `UO.TradeOpponent(Any)`

**Parameter:** `windowIndex` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeOpponent`](DE-Runtime-Helpers-E#helper-e3e25cb332a4d5d1).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](DE-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeOpponent`](DE-Runtime-Helpers-F#helper-fdd0547985e4bde3): `bridge.TradeOpponent(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string TradeOpponent(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-uoamessage"></a>

[Українська](UO-Commands-30#entry-api-uo-uoamessage) · [Русский](RU-UO-Commands-30#entry-api-uo-uoamessage) · [English](EN-UO-Commands-23#entry-api-uo-uoamessage) · [Deutsch](DE-UO-Commands-25#entry-api-uo-uoamessage) · [Français](FR-UO-Commands-25#entry-api-uo-uoamessage) · [Italiano](IT-UO-Commands-24#entry-api-uo-uoamessage) · [Español](ES-UO-Commands-24#entry-api-uo-uoamessage) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-uoamessage) · [日本語](JA-UO-Commands-27#entry-api-uo-uoamessage) · [한국어](KO-UO-Commands-25#entry-api-uo-uoamessage)

<a name="entry-api-uo-uoamessage-uouoamessage"></a>
## UO.UOAMessage

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-uoamessage-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UOAMessage(object? text);
```

Druckt eine lokale Nachricht bei ClassicUO, wobei hue auf UO.FontColor gesetzt ist. Geeignet für Skriptbenachrichtigungen über Inventar, Routenstatus oder Etappenabschluss.

<a name="entry-api-uo-uoamessage-parameter"></a>
### Parameter

<a name="entry-api-uo-uoamessage-rückgabewert"></a>
### Rückgabewert

void: Gibt keinen Text, keinen Protokollindex oder true/false zurück. Der Aufruf führt eine lokale Ausgabe durch; Es wird keine Anzeigebestätigung zurückgegeben.

<a name="entry-api-uo-uoamessage-verhalten"></a>
### Verhalten

- Verwendet state.FontColor der aktuellen Laufzeit, ursprünglich 0x03B2. Die Aufzeichnung erfolgt über den unteren Nachrichtenbereich und das Client-Protokoll sowie die IDE-Ausgabe.
- Sendet keine Sprache an den Server, verursacht kein Popup-Fenster und sendet keine Nachricht an einen anderen Spieler. Das reguläre UO.Print hat eine eigene Farbe.
- Für die Farbe einer Nachricht ohne Statusänderung.FontColor können Sie UO.Print(text,color) verwenden.

<a name="entry-api-uo-uoamessage-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-uoamessage-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung und hat keinen Rückgabewert (`void`). Der Meldungstext steht direkt im Aufruf.

```csharp
UO.UOAMessage("Hello from C#");
```

<a name="entry-api-uo-uoamessage-1-markieren-sie-den-inventaralarm--direktes-skript"></a>
#### 1. Markieren Sie den Inventaralarm – Direktes Skript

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

<a name="entry-api-uo-uoamessage-2-allgemeines-farbbenachrichtigungsverfahren--skriptfunktion"></a>
#### 2. Allgemeines Farbbenachrichtigungsverfahren – Skriptfunktion

**Parameter und Ablauf:**

- Vollständige Mitteilung akzeptiert Text und hue. Der zuletzt installierte hue bleibt für den nächsten UOAMessage dieser Laufzeit erhalten. Es gibt hier kein eingebautes FontColor() zum Lesen.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-uoamessage-3-zurück-zur-bekannten-grundfarbe--skriptklasse"></a>
#### 3. Zurück zur bekannten Grundfarbe – Skriptklasse

**Parameter und Ablauf:**

- 0x03B2 – Anfangswert FontColor der neuen Laufzeit. Gibt bei normaler Abschluss-/Fehlerbehandlung schließlich genau die ausgewählte Basis zurück; Der unbekannte vorherige Wert wird nicht wiederhergestellt.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-uoamessage-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-uoamessage-uouoamessagetext--uouoamessageany"></a>
#### `UO.UOAMessage(text)` — `UO.UOAMessage(Any)`

**Parameter:** `text` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-9#helper-9d04d05271e2912b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](DE-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(state.FontColor, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "uoamessage": bridge.Print(state.FontColor, Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-uosay"></a>

[Українська](UO-Commands-30#entry-api-uo-uosay) · [Русский](RU-UO-Commands-30#entry-api-uo-uosay) · [English](EN-UO-Commands-23#entry-api-uo-uosay) · [Deutsch](DE-UO-Commands-25#entry-api-uo-uosay) · [Français](FR-UO-Commands-25#entry-api-uo-uosay) · [Italiano](IT-UO-Commands-24#entry-api-uo-uosay) · [Español](ES-UO-Commands-25#entry-api-uo-uosay) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-uosay) · [日本語](JA-UO-Commands-27#entry-api-uo-uosay) · [한국어](KO-UO-Commands-25#entry-api-uo-uosay)

<a name="entry-api-uo-uosay-uouosay"></a>
## UO.UOSay

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-uosay-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UOSay(object? text);
```

Sendet die normale Sprache des Charakters an den Server: zum Beispiel eine Adresse an einen Bankier oder einen Befehl an ein Haustier.

<a name="entry-api-uo-uosay-parameter"></a>
### Parameter

<a name="entry-api-uo-uosay-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="entry-api-uo-uosay-verhalten"></a>
### Verhalten

- Für die Protokollversion 2.0.0 und höher sendet der Client Unicode-Sprache; für den Älteren - ASCII Rede. Der Name SayU zwingt das alte Protokoll nicht zu Unicode. Ohne explizite Farbe wird SpeechHue des Profils genommen; 0xFFFF in UO.UOSayColor wählt ebenfalls diese Farbe aus. Der Text wird an den Server gesendet, das Skript führt ihn jedoch nicht als Code aus.
- [UO.Print](DE-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](DE-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](DE-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](DE-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-uosay-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-uosay-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.UOSay");
UO.UOSay("bank");
```

<a name="entry-api-uo-uosay-1-kontaktieren-sie-einen-bankier--direktes-drehbuch"></a>
#### 1. Kontaktieren Sie einen Bankier – direktes Drehbuch

**Parameter und Ablauf:**

- Connected wird vor dem Versand geprüft. Bank ist eine Redewendung, nicht der Name API. Um eine Bank zu eröffnen, benötigen Sie in der Regel einen geeigneten NPC in der Nähe; Wenn der Server eine andere Phrase verwendet, ersetzen Sie diese.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSay("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uosay-2-befehl-an-ein-namentlich-ausgewähltes-haustier--skriptfunktion"></a>
#### 2. Befehl an ein namentlich ausgewähltes Haustier – Skriptfunktion

**Parameter und Ablauf:**

- petName ist der Name deines Haustiers, hier Shadow. Es ergibt eine Zeile: Shadow folgt mir. Dies ist ein Befehl an Ihr Haustier, Ihnen zu folgen, und nicht UO.Follow, das Ihren Charakter bewegt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSay(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uosay-3-fragen-sie-die-bank-nur-wenn-sie-überlastet-ist--skriptklasse"></a>
#### 3. Fragen Sie die Bank nur, wenn sie überlastet ist – Skriptklasse

**Parameter und Ablauf:**

- RequestBankIfHeavy prüft die Verbindung und das zuverlässig positive Maximalgewicht. Nur wenn es überlastet ist, sendet es Bank und gibt 1 als Zeichen einer gesendeten Anfrage zurück. 0 – Anfrage nicht gesendet. Dieses Ergebnis gehört dem Assistenten, nicht dem Sprachbefehl.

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

        UO.UOSay("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-uosay-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-uosay-uouosaytext--uouosayany"></a>
#### `UO.UOSay(text)` — `UO.UOSay(Any)`

**Parameter:** `text` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-582011eed19aca09).
- [`InjectionScript.Runtime.InjectionApiUO.Say`](DE-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "uosay": Say(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-uosaycolor"></a>

[Українська](UO-Commands-30#entry-api-uo-uosaycolor) · [Русский](RU-UO-Commands-30#entry-api-uo-uosaycolor) · [English](EN-UO-Commands-23#entry-api-uo-uosaycolor) · [Deutsch](DE-UO-Commands-25#entry-api-uo-uosaycolor) · [Français](FR-UO-Commands-25#entry-api-uo-uosaycolor) · [Italiano](IT-UO-Commands-24#entry-api-uo-uosaycolor) · [Español](ES-UO-Commands-25#entry-api-uo-uosaycolor) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-uosaycolor) · [日本語](JA-UO-Commands-27#entry-api-uo-uosaycolor) · [한국어](KO-UO-Commands-25#entry-api-uo-uosaycolor)

<a name="entry-api-uo-uosaycolor-uouosaycolor"></a>
## UO.UOSayColor

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-uosaycolor-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UOSayColor(object? text, object? color);
```

Sendet die normale Sprache des Charakters an den Server: zum Beispiel eine Adresse an einen Bankier oder einen Befehl an ein Haustier.

<a name="entry-api-uo-uosaycolor-parameter"></a>
### Parameter

- `color` - UO hue, nicht RGB. Zahl oder Hexadezimalzeichenfolge; Die Brücke verwendet die niedrigen 16-Bits. Nicht zu verwechseln mit graphic/type. 0x0044 ist im Beispiel das ausgewählte hue. Für die Protokollversion 2.0.0 und höher sendet der Client Unicode-Sprache; für den Älteren - ASCII Rede. Der Name SayU zwingt das alte Protokoll nicht zu Unicode. Ohne eine offensichtliche Farbe wird SpeechHue des Profils genommen; 0xFFFF in UO.UOSayColor wählt ebenfalls diese Farbe aus. Der Text wird an den Server gesendet, das Skript führt ihn jedoch nicht als Code aus.

<a name="entry-api-uo-uosaycolor-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="entry-api-uo-uosaycolor-verhalten"></a>
### Verhalten

- Für die Protokollversion 2.0.0 und höher sendet der Client Unicode-Sprache; für den Älteren - ASCII Rede. Der Name SayU zwingt das alte Protokoll nicht zu Unicode. Ohne explizite Farbe wird SpeechHue des Profils genommen; 0xFFFF in UO.UOSayColor wählt ebenfalls diese Farbe aus. Der Text wird an den Server gesendet, das Skript führt ihn jedoch nicht als Code aus.
- [UO.Print](DE-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](DE-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](DE-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](DE-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-uosaycolor-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-uosaycolor-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.UOSayColor");
UO.UOSayColor("bank", 0x0044);
```

<a name="entry-api-uo-uosaycolor-1-kontaktieren-sie-einen-bankier--direktes-drehbuch"></a>
#### 1. Kontaktieren Sie einen Bankier – direktes Drehbuch

**Parameter und Ablauf:**

- Connected wird vor dem Versand geprüft. Bank ist eine Redewendung, nicht der Name API. Um eine Bank zu eröffnen, benötigen Sie in der Regel einen geeigneten NPC in der Nähe; Wenn der Server eine andere Phrase verwendet, ersetzen Sie diese.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSayColor("bank", 0x0044);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uosaycolor-2-befehl-an-ein-namentlich-ausgewähltes-haustier--skriptfunktion"></a>
#### 2. Befehl an ein namentlich ausgewähltes Haustier – Skriptfunktion

**Parameter und Ablauf:**

- petName ist der Name deines Haustiers, hier Shadow. Es ergibt eine Zeile: Shadow folgt mir. Dies ist ein Befehl an Ihr Haustier, Ihnen zu folgen, und nicht UO.Follow, das Ihren Charakter bewegt.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-uosaycolor-3-fragen-sie-die-bank-nur-wenn-sie-überlastet-ist--skriptklasse"></a>
#### 3. Fragen Sie die Bank nur, wenn sie überlastet ist – Skriptklasse

**Parameter und Ablauf:**

- RequestBankIfHeavy prüft die Verbindung und das zuverlässig positive Maximalgewicht. Nur wenn es überlastet ist, sendet es Bank und gibt 1 als Zeichen einer gesendeten Anfrage zurück. 0 – Anfrage nicht gesendet. Dieses Ergebnis gehört dem Assistenten, nicht dem Sprachbefehl.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-uosaycolor-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-uosaycolor-uouosaycolortext-color--uouosaycoloranyany"></a>
#### `UO.UOSayColor(text, color)` — `UO.UOSayColor(Any,Any)`

**Parameter:** `text` (Any), `color` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-B#helper-b6f1a0b6298c4afc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](DE-Runtime-Helpers-F#helper-f3521d4999bb4b41): `bridge.Say(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "uosaycolor": bridge.Say(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-undress"></a>

[Українська](UO-Commands-30#entry-api-uo-undress) · [Русский](RU-UO-Commands-30#entry-api-uo-undress) · [English](EN-UO-Commands-23#entry-api-uo-undress) · [Deutsch](DE-UO-Commands-25#entry-api-uo-undress) · [Français](FR-UO-Commands-25#entry-api-uo-undress) · [Italiano](IT-UO-Commands-24#entry-api-uo-undress) · [Español](ES-UO-Commands-25#entry-api-uo-undress) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-undress) · [日本語](JA-UO-Commands-27#entry-api-uo-undress) · [한국어](KO-UO-Commands-25#entry-api-uo-undress)

<a name="entry-api-uo-undress-uoundress"></a>
## UO.Undress

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-undress-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Undress();
```

Entfernt Kleidung und Rüstung aus den Schichten 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Hände, Haare, Bart, Rucksack, Reittier und Bank werden nicht beeinträchtigt.

<a name="entry-api-uo-undress-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-undress-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – lokaler Vorgang akzeptiert, 0 (Bedingung nicht erfüllt) – Ablehnung. Dies ist keine Serverbestätigung, kein ID und keine Menge. Der Server kann später ausfallen. Überprüfen Sie nach der Beantwortung die tatsächliche Ausrüstung.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-undress-verhalten"></a>
### Verhalten

- Benötigt geladene Elemente und freies Ziehen mit der Hand. Beim Entfernen ist der eigentliche Rucksack self erforderlich; der Ersatzrucksack GrabBag wird nicht verwendet. Unbekannte, zerstörte und ungeeignete Artikel werden zurückgewiesen. Gegenstände anderer Personen können nicht über UnequipItems entfernt werden. Ein Set ist keine atomare Transaktion.
- EquipItems/UnequipItems gilt DressSpeed nach der akzeptierten Operation vor dem nächsten Element; Disarm/Undress - nach jeder belegten Ebene. Die Auszahlung respektiert zusätzlich DropDelay, wenn der Übertrag akzeptiert wird. Die gleichen Einstellungen anderer Laufzeiten ändern sich nicht; Die Beschleunigung setzt Servereinschränkungen nicht außer Kraft.
- Ein falsches Aufrufformular, ein unbekannter Layername oder ein Wert, der nicht in eine Zahl konvertierbar ist, können zu einem Skriptfehler anstelle von 0 führen. Der Geräte-Snapshot enthält nur bereits geladene Daten. Im Assistenten ist ChangeAndConfirm Layer=1 die rechte Hand: Übergeben Sie zum anderen die eigentliche Ebene.
- Für ein Array bedeutet 1, dass alle aufgelisteten Operationen akzeptiert werden; im Falle einer Ablehnung wird 0 zurückgegeben. Die restlichen Elemente werden weiterhin verarbeitet, es erfolgt kein Rollback. Ein leeres Array erzeugt 1 ohne Aktion. Disarm/Undress geben 1 auch dann, wenn die erforderlichen Ebenen bereits leer sind; Teilausfall ergibt 0.
- [UO.EquipItems](DE-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](DE-UO-Commands-25#entry-api-uo-unequipitems) · [UO.DressSpeed](DE-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](DE-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](DE-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-undress-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-undress-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Undress();
UO.Print("Undress: " + Convert.ToString(result));
```

<a name="entry-api-uo-undress-1-undress--ein-ausgewähltes-element-oder-eine-ausgewählte-ebene--direktes-skript"></a>
#### 1. Undress – Ein ausgewähltes Element oder eine ausgewählte Ebene – direktes Skript

**Parameter und Ablauf:**

- Wählen Sie zunächst den entsprechenden Gegenstand im Spiel aus: lasttarget – es ist ID. Im Beispiel Equip/WearItem erfordert die Ebene 1 eine Nebenhandwaffe. Unequip(1) entfernt die rechte Hand; Disarm/Undress arbeiten mit ihren eigenen festen Ebenen. Es gibt keine automatischen Wiederholungen nach einer Ablehnung.

```csharp
return UO.Undress();
```

<a name="entry-api-uo-undress-2-undress--zwei-elemente-und-gespeichert-id--skriptfunktion"></a>
#### 2. Undress – Zwei Elemente und gespeichert ID – Skriptfunktion

**Parameter und Ablauf:**

- Zum Ausrüsten ist 0x0F5E ein Beispiel für ein Schwert, 0x1B76 ein Beispiel für einen Schild. FindType sucht sie unter den geladenen Gegenständen des Rucksacks, ASC wandelt das zurückgegebene Hex-ID um. Zum Entfernen werden die eigenen aktuellen Layer gelesen. Wenn das erforderliche Element nicht verfügbar ist, wird das Skript beendet. Das Array speichert zwei ID; Jeder Artikel wird vollständig übertragen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(5, UO.Self());
    var second = UO.ObjAtLayerEx(4, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    return UO.Undress();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-undress-3-undress--volle-funktion-mit-begrenzter-wartezeit--skriptklasse"></a>
#### 3. Undress – Volle Funktion mit begrenzter Wartezeit – Skriptklasse

**Parameter und Ablauf:**

- ChangeAndConfirm führt den Befehl einmal aus. Anschließend wird der Ist-Zustand bis zu 20 Mal mit einer Pause von 100 ms überprüft. 1 – die Prüfung hat den erwarteten Zustand festgestellt, 0 – Fehler oder abgelaufene Wartezeit. Dies ist das Ergebnis unseres Helfers, kein neuer integrierter Befehl. Auch der Aufruf des Vorgangs selbst kann einige Zeit in Anspruch nehmen.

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
        return ChangeAndConfirm();
        return null;
    }

    dynamic ChangeAndConfirm()
    {
        if (!(Truth(UO.Undress())))
        {
            return 0;
        }

        dynamic[] layers = new dynamic[checked((int)(16) + 1)];
        layers[0] = 3;
        layers[1] = 4;
        layers[2] = 5;
        layers[3] = 6;
        layers[4] = 7;
        layers[5] = 8;
        layers[6] = 10;
        layers[7] = 12;
        layers[8] = 13;
        layers[9] = 14;
        layers[10] = 17;
        layers[11] = 18;
        layers[12] = 19;
        layers[13] = 20;
        layers[14] = 22;
        layers[15] = 23;
        layers[16] = 24;
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            dynamic empty = true;
            for (int i = (int)(0); i <= ArrayLength(layers) - 1; i += (int)(1))
            {
                if (Truth(UO.ObjAtLayerEx(layers[i], UO.Self()) != 0))
                {
                    empty = false;
                }
            }

            if (Truth(empty))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-undress-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-undress-uoundress--uoundress"></a>
#### `UO.Undress()` — `UO.Undress()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Undress`](DE-Runtime-Helpers-F#helper-f0d77fe7952b4f1e).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](DE-Runtime-Helpers-6#helper-656f4979bb61a402): `Unequip(dressLayers, "Clothing removed.")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Undress()

            => Unequip(dressLayers, "Clothing removed.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unequip"></a>

[Українська](UO-Commands-30#entry-api-uo-unequip) · [Русский](RU-UO-Commands-30#entry-api-uo-unequip) · [English](EN-UO-Commands-23#entry-api-uo-unequip) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unequip) · [Français](FR-UO-Commands-25#entry-api-uo-unequip) · [Italiano](IT-UO-Commands-25#entry-api-uo-unequip) · [Español](ES-UO-Commands-25#entry-api-uo-unequip) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unequip) · [日本語](JA-UO-Commands-27#entry-api-uo-unequip) · [한국어](KO-UO-Commands-25#entry-api-uo-unequip)

<a name="entry-api-uo-unequip-uounequip"></a>
## UO.Unequip

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-unequip-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Unequip(object? layer);
```

Entfernt seinen Gegenstand aus der angegebenen Ebene in seinen eigenen Rucksack.

<a name="entry-api-uo-unequip-parameter"></a>
### Parameter

- `layer` – Layer-Nummer, zum Beispiel 1 – rechts, 2 – links. Equip und Unequip akzeptieren auch einen Ebenennamen, wie zum Beispiel „Rhand“. WearItem verwendet eine Zahlenebene. Die Schicht muss zur tragbaren Schicht des Artikels passen; es ist nicht graphic und nicht ID.

<a name="entry-api-uo-unequip-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – lokaler Vorgang akzeptiert, 0 (Bedingung nicht erfüllt) – Ablehnung. Dies ist keine Serverbestätigung, kein ID und keine Menge. Der Server kann später ausfallen. Überprüfen Sie nach der Beantwortung die tatsächliche Ausrüstung.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-unequip-verhalten"></a>
### Verhalten

- Benötigt geladene Elemente und freies Ziehen mit der Hand. Beim Entfernen ist der eigentliche Rucksack self erforderlich; der Ersatzrucksack GrabBag wird nicht verwendet. Unbekannte, zerstörte und ungeeignete Artikel werden zurückgewiesen. Gegenstände anderer Personen können nicht über UnequipItems entfernt werden. Ein Set ist keine atomare Transaktion.
- EquipItems/UnequipItems gilt DressSpeed nach der akzeptierten Operation vor dem nächsten Element; Disarm/Undress - nach jeder belegten Ebene. Die Auszahlung respektiert zusätzlich DropDelay, wenn der Übertrag akzeptiert wird. Die gleichen Einstellungen anderer Laufzeiten ändern sich nicht; Die Beschleunigung setzt Servereinschränkungen nicht außer Kraft.
- Ein falsches Aufrufformular, ein unbekannter Layername oder ein Wert, der nicht in eine Zahl konvertierbar ist, können zu einem Skriptfehler anstelle von 0 führen. Der Geräte-Snapshot enthält nur bereits geladene Daten. Im Assistenten ist ChangeAndConfirm Layer=1 die rechte Hand: Übergeben Sie zum anderen die eigentliche Ebene.
- [UO.EquipItems](DE-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](DE-UO-Commands-25#entry-api-uo-unequipitems) · [UO.DressSpeed](DE-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](DE-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](DE-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-unequip-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-unequip-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Unequip(1);
UO.Print("Unequip: " + Convert.ToString(result));
```

<a name="entry-api-uo-unequip-1-unequip--ein-ausgewähltes-element-oder-eine-ausgewählte-ebene--direktes-skript"></a>
#### 1. Unequip – Ein ausgewähltes Element oder eine ausgewählte Ebene – direktes Skript

**Parameter und Ablauf:**

- Wählen Sie zunächst den entsprechenden Gegenstand im Spiel aus: lasttarget – es ist ID. Im Beispiel Equip/WearItem erfordert die Ebene 1 eine Nebenhandwaffe. Unequip(1) entfernt die rechte Hand; Disarm/Undress arbeiten mit ihren eigenen festen Ebenen. Es gibt keine automatischen Wiederholungen nach einer Ablehnung.

```csharp
return UO.Unequip(1);
```

<a name="entry-api-uo-unequip-2-unequip--zwei-elemente-und-gespeichert-id--skriptfunktion"></a>
#### 2. Unequip – Zwei Elemente und gespeichert ID – Skriptfunktion

**Parameter und Ablauf:**

- Zum Ausrüsten ist 0x0F5E ein Beispiel für ein Schwert, 0x1B76 ein Beispiel für einen Schild. FindType sucht sie unter den geladenen Gegenständen des Rucksacks, ASC wandelt das zurückgegebene Hex-ID um. Zum Entfernen werden die eigenen aktuellen Layer gelesen. Wenn das erforderliche Element nicht verfügbar ist, wird das Skript beendet. Das Array speichert zwei ID; Jeder Artikel wird vollständig übertragen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.Unequip(1);
    var secondOk = UO.Unequip(2);
    return firstOk != 0 && secondOk != 0;
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-unequip-3-unequip--volle-funktion-mit-begrenzter-wartezeit--skriptklasse"></a>
#### 3. Unequip – Volle Funktion mit begrenzter Wartezeit – Skriptklasse

**Parameter und Ablauf:**

- ChangeAndConfirm führt den Befehl einmal aus. Anschließend wird der Ist-Zustand bis zu 20 Mal mit einer Pause von 100 ms überprüft. 1 – die Prüfung hat den erwarteten Zustand festgestellt, 0 – Fehler oder abgelaufene Wartezeit. Dies ist das Ergebnis unseres Helfers, kein neuer integrierter Befehl. Auch der Aufruf des Vorgangs selbst kann einige Zeit in Anspruch nehmen.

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
        var item = UO.ObjAtLayerEx(1, UO.Self());
        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) != item))
        {
            return 0;
        }

        if (!(Truth(UO.Unequip(layer))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == 0))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unequip-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-unequip-uounequiplayer--uounequipany"></a>
#### `UO.Unequip(layer)` — `UO.Unequip(Any)`

**Parameter:** `layer` (Any/String)

**Ergebnis:** `int` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-5d39f42d4dfb3cb8).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](DE-Runtime-Helpers-A#helper-a5cd17d603d3b216): `Unequip(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](DE-Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "unequip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Unequip(Text(0)) : bridge.Unequip(Arg(0)));
```

<a name="entry-api-uo-unequip-uounequiplayer--uounequipstring"></a>
#### `UO.Unequip(layer)` — `UO.Unequip(String)`

**Parameter:** `layer` (Any/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](DE-Runtime-Helpers-A#helper-a5cd17d603d3b216).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Unequip`](DE-Runtime-Helpers-F#helper-f94cf662ee168973): `bridge.Unequip(ConvertLayer(layer))`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](DE-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Unequip(string layer) => bridge.Unequip(ConvertLayer(layer));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unequipitems"></a>

[Українська](UO-Commands-30#entry-api-uo-unequipitems) · [Русский](RU-UO-Commands-30#entry-api-uo-unequipitems) · [English](EN-UO-Commands-23#entry-api-uo-unequipitems) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unequipitems) · [Français](FR-UO-Commands-25#entry-api-uo-unequipitems) · [Italiano](IT-UO-Commands-25#entry-api-uo-unequipitems) · [Español](ES-UO-Commands-25#entry-api-uo-unequipitems) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unequipitems) · [日本語](JA-UO-Commands-27#entry-api-uo-unequipitems) · [한국어](KO-UO-Commands-26#entry-api-uo-unequipitems)

<a name="entry-api-uo-unequipitems-uounequipitems"></a>
## UO.UnequipItems

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-unequipitems-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.UnequipItems(object? items);
```

Nimmt die aufgeführten persönlichen Gegenstände in den Rucksack auf. ID des Artikels einer anderen Person entfernt Ihren Artikel nicht aus derselben Ebene.

<a name="entry-api-uo-unequipitems-parameter"></a>
### Parameter

- `items` – Erforderlich ID oder Array ID von Elementen. Array-Elemente sind Zahlen oder numerische Hex-Strings. Das einzelne Argument akzeptiert auch „lasttarget“/Name AddObject. Verwenden Sie für ein Array die Variablendeklaration items[1] für zwei Elemente an den Indizes 0 und 1. Es werden Dinge übertragen, keine Schichtnummern und nicht type.

<a name="entry-api-uo-unequipitems-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – lokaler Vorgang akzeptiert, 0 (Bedingung nicht erfüllt) – Ablehnung. Dies ist keine Serverbestätigung, kein ID und keine Menge. Der Server kann später ausfallen. Überprüfen Sie nach der Beantwortung die tatsächliche Ausrüstung.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-unequipitems-verhalten"></a>
### Verhalten

- Benötigt geladene Elemente und freies Ziehen mit der Hand. Beim Entfernen ist der eigentliche Rucksack self erforderlich; der Ersatzrucksack GrabBag wird nicht verwendet. Unbekannte, zerstörte und ungeeignete Artikel werden zurückgewiesen. Gegenstände anderer Personen können nicht über UnequipItems entfernt werden. Ein Set ist keine atomare Transaktion.
- EquipItems/UnequipItems gilt DressSpeed nach der akzeptierten Operation vor dem nächsten Element; Disarm/Undress - nach jeder belegten Ebene. Die Auszahlung respektiert zusätzlich DropDelay, wenn der Übertrag akzeptiert wird. Die gleichen Einstellungen anderer Laufzeiten ändern sich nicht; Die Beschleunigung setzt Servereinschränkungen nicht außer Kraft.
- Ein falsches Aufrufformular, ein unbekannter Layername oder ein Wert, der nicht in eine Zahl konvertierbar ist, können zu einem Skriptfehler anstelle von 0 führen. Der Geräte-Snapshot enthält nur bereits geladene Daten. Im Assistenten ist ChangeAndConfirm Layer=1 die rechte Hand: Übergeben Sie zum anderen die eigentliche Ebene.
- Für ein Array bedeutet 1, dass alle aufgelisteten Operationen akzeptiert werden; im Falle einer Ablehnung wird 0 zurückgegeben. Die restlichen Elemente werden weiterhin verarbeitet, es erfolgt kein Rollback. Ein leeres Array erzeugt 1 ohne Aktion. Disarm/Undress geben 1 auch dann, wenn die erforderlichen Ebenen bereits leer sind; Teilausfall ergibt 0.
- [UO.EquipItems](DE-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](DE-UO-Commands-25#entry-api-uo-unequipitems) · [UO.DressSpeed](DE-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](DE-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](DE-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-unequipitems-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-unequipitems-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.UnequipItems(UO.ObjAtLayerEx(1, "self"));
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-unequipitems-1-unequipitems--ein-ausgewähltes-element-oder-eine-ausgewählte-ebene--direktes-skript"></a>
#### 1. UnequipItems – Ein ausgewähltes Element oder eine ausgewählte Ebene – direktes Skript

**Parameter und Ablauf:**

- Wählen Sie zunächst den entsprechenden Gegenstand im Spiel aus: lasttarget – es ist ID. Im Beispiel Equip/WearItem erfordert die Ebene 1 eine Nebenhandwaffe. Unequip(1) entfernt die rechte Hand; Disarm/Undress arbeiten mit ihren eigenen festen Ebenen. Es gibt keine automatischen Wiederholungen nach einer Ablehnung.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.UnequipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-unequipitems-2-unequipitems--zwei-elemente-und-gespeichert-id--skriptfunktion"></a>
#### 2. UnequipItems – Zwei Elemente und gespeichert ID – Skriptfunktion

**Parameter und Ablauf:**

- Zum Ausrüsten ist 0x0F5E ein Beispiel für ein Schwert, 0x1B76 ein Beispiel für einen Schild. FindType sucht sie unter den geladenen Gegenständen des Rucksacks, ASC wandelt das zurückgegebene Hex-ID um. Zum Entfernen werden die eigenen aktuellen Layer gelesen. Wenn das erforderliche Element nicht verfügbar ist, wird das Skript beendet. Das Array speichert zwei ID; Jeder Artikel wird vollständig übertragen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.UnequipItems(items);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-unequipitems-3-unequipitems--volle-funktion-mit-begrenzter-wartezeit--skriptklasse"></a>
#### 3. UnequipItems – Volle Funktion mit begrenzter Wartezeit – Skriptklasse

**Parameter und Ablauf:**

- ChangeAndConfirm führt den Befehl einmal aus. Anschließend wird der Ist-Zustand bis zu 20 Mal mit einer Pause von 100 ms überprüft. 1 – die Prüfung hat den erwarteten Zustand festgestellt, 0 – Fehler oder abgelaufene Wartezeit. Dies ist das Ergebnis unseres Helfers, kein neuer integrierter Befehl. Auch der Aufruf des Vorgangs selbst kann einige Zeit in Anspruch nehmen.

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
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) != item))
        {
            return 0;
        }

        if (!(Truth(UO.UnequipItems(item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == 0))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unequipitems-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-unequipitems-uounequipitemsitems--uounequipitemsany"></a>
#### `UO.UnequipItems(items)` — `UO.UnequipItems(Any)`

**Parameter:** `items` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-3681766f89a6de1f).
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](DE-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](DE-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "unequipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unsetarm"></a>

[Українська](UO-Commands-30#entry-api-uo-unsetarm) · [Русский](RU-UO-Commands-30#entry-api-uo-unsetarm) · [English](EN-UO-Commands-23#entry-api-uo-unsetarm) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unsetarm) · [Français](FR-UO-Commands-25#entry-api-uo-unsetarm) · [Italiano](IT-UO-Commands-25#entry-api-uo-unsetarm) · [Español](ES-UO-Commands-25#entry-api-uo-unsetarm) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unsetarm) · [日本語](JA-UO-Commands-27#entry-api-uo-unsetarm) · [한국어](KO-UO-Commands-26#entry-api-uo-unsetarm)

<a name="entry-api-uo-unsetarm-uounsetarm"></a>
## UO.UnsetArm

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-unsetarm-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UnsetArm(object? name);
```

Entfernt einen Eintrag für ein benanntes Waffenset, ohne den Charakter zu entwaffnen.

<a name="entry-api-uo-unsetarm-parameter"></a>
### Parameter

- `name` – String-Name des Sets, z. B. „travel“ oder „battle“. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Kleidungsstücke und Waffen werden getrennt aufbewahrt, in beiden ist der gleiche Name erlaubt. Dies ist kein ID-Ding oder Dateiname. Nur SetDress erlaubt das Fehlen eines Namens: Dann wird für DressSavedSet/EquipDressSet ein separater Satz aufgezeichnet.

<a name="entry-api-uo-unsetarm-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Ordnen Sie das Ergebnis nicht zu und vergleichen Sie es nicht mit true. Durch das Speichern und Löschen wird der Eintrag verändert, nicht das Gerät.

<a name="entry-api-uo-unsetarm-verhalten"></a>
### Verhalten

- Kleidung: Schichten 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Waffen: nur 1 und 2. Haare, Bart, Rucksack, Tier und Bank sind in diesen Sets nicht enthalten.
- Bestimmte serial bereits geladene Dinge werden in eigenen Ebenen aufgezeichnet. Durch erneutes Speichern desselben Namens wird der Eintrag ersetzt. Auch leere Schichten machen Sinn: Bei der Wiederherstellung wird die entsprechende belegte Schicht in einen eigenen Rucksack freigegeben. Daher entfernt ein gespeicherter, vollständig leerer Satz Dinge aus seinen Ebenen.
- Der Satz wird im Laufzeitzustand gespeichert. Der Aufruf selbst erstellt keine Datei und garantiert nicht, dass der Satz in ein anderes Profil oder eine neue Laufzeit übertragen wird. Speichern Sie zunächst das gewünschte Set im gebrauchten Zustand. Das Laden/Speichern des allgemeinen Zustands des Clients ist ein separater Mechanismus.
- Die Löschung betrifft nur die Eingabe des ausgewählten Namens. Gegenstände bleiben auf dem Charakter, andere Namen und andere Arten von Sets sind davon nicht betroffen. Das erneute Löschen eines fehlenden Eintrags ist akzeptabel. Für UnsetDress und UnsetArm ist ein Name erforderlich.
- [UO.SetDress](DE-UO-Commands-22#entry-api-uo-setdress) · [UO.Dress](DE-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](DE-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](DE-UO-Commands-22#entry-api-uo-setarm) · [UO.Arm](DE-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](DE-UO-Commands-05#entry-api-uo-dressspeed)
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-unsetarm-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-unsetarm-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.UnsetArm");
UO.UnsetArm("battle");
```

<a name="entry-api-uo-unsetarm-1-direkte-nutzung--direktes-skript"></a>
#### 1. Direkte Nutzung – direktes Skript

**Parameter und Ablauf:**

- Nur der angegebene Eintrag wird gelöscht. Kleidung/Waffen können nicht entfernt werden.

```csharp
UO.UnsetArm("battle");
```

<a name="entry-api-uo-unsetarm-2-namen-und-abfragemodus--skriptfunktion"></a>
#### 2. Namen und Abfragemodus – Skriptfunktion

**Parameter und Ablauf:**

- Die Namen Reisen und Kampf werden separat gelöscht. Der gleiche Name eines anderen Satztyps bleibt erhalten.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.UnsetArm("travel");
    UO.UnsetArm("battle");
    return null;
}
```

<a name="entry-api-uo-unsetarm-3-vollständiges-hilfsskript--skriptklasse"></a>
#### 3. Vollständiges Hilfsskript – Skriptklasse

**Parameter und Ablauf:**

- CleanupSets ist eine vollständig deklarierte Prozedur zum Bereinigen zweier Eigennamen. Präfix generiert Eintragsnamen, keine Dateipfade.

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
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetArm(prefix + "travel");
        UO.UnsetArm(prefix + "battle");
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unsetarm-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-unsetarm-uounsetarmname--uounsetarmstring"></a>
#### `UO.UnsetArm(name)` — `UO.UnsetArm(String)`

**Parameter:** `name` (String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetArm`](DE-Runtime-Helpers-E#helper-e9e9969b9c5d6118).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](DE-Runtime-Helpers-C#helper-c398e54996674988): `armSets.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Arm set removed.")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void UnsetArm(string name)

        {

            armSets.Remove(name);

            SystemMessage("Arm set removed.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unsetcatchbag"></a>

[Українська](UO-Commands-30#entry-api-uo-unsetcatchbag) · [Русский](RU-UO-Commands-30#entry-api-uo-unsetcatchbag) · [English](EN-UO-Commands-23#entry-api-uo-unsetcatchbag) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unsetcatchbag) · [Français](FR-UO-Commands-25#entry-api-uo-unsetcatchbag) · [Italiano](IT-UO-Commands-25#entry-api-uo-unsetcatchbag) · [Español](ES-UO-Commands-25#entry-api-uo-unsetcatchbag) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unsetcatchbag) · [日本語](JA-UO-Commands-27#entry-api-uo-unsetcatchbag) · [한국어](KO-UO-Commands-26#entry-api-uo-unsetcatchbag)

<a name="entry-api-uo-unsetcatchbag-uounsetcatchbag"></a>
## UO.UnsetCatchBag

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-unsetcatchbag-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UnsetCatchBag();
```

Löscht den Empfangscontainer für Grab.

<a name="entry-api-uo-unsetcatchbag-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-unsetcatchbag-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-unsetcatchbag-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias ruft UnsetReceivingContainer auf; Bridge weist ReceivingContainer=0 zu. Nachfolgendes Grab verwendet einen Rucksack. Dies ist keine Beutelentfernung.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-unsetcatchbag-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-unsetcatchbag-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.UnsetCatchBag");
UO.UnsetCatchBag();
```

<a name="entry-api-uo-unsetcatchbag-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Löscht den Empfangscontainer für Grab.

```csharp
UO.UnsetCatchBag();
```

<a name="entry-api-uo-unsetcatchbag-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias ruft UnsetReceivingContainer auf; Bridge weist ReceivingContainer=0 zu. Nachfolgendes Grab verwendet einen Rucksack. Dies ist keine Beutelentfernung.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetCatchBag("backpack");
    UO.UnsetCatchBag();
    return null;
}
```

<a name="entry-api-uo-unsetcatchbag-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        UO.UnsetCatchBag();
        UO.Print(UO.Backpack());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unsetcatchbag-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-unsetcatchbag-uounsetcatchbag--uounsetcatchbag"></a>
#### `UO.UnsetCatchBag()` — `UO.UnsetCatchBag()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-1#helper-19d7a64d56d60a30).
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](DE-Runtime-Helpers-6#helper-6e1579df57826268): `UnsetReceivingContainer()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "unsetcatchbag": UnsetReceivingContainer(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unsetdress"></a>

[Українська](UO-Commands-30#entry-api-uo-unsetdress) · [Русский](RU-UO-Commands-30#entry-api-uo-unsetdress) · [English](EN-UO-Commands-23#entry-api-uo-unsetdress) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unsetdress) · [Français](FR-UO-Commands-26#entry-api-uo-unsetdress) · [Italiano](IT-UO-Commands-25#entry-api-uo-unsetdress) · [Español](ES-UO-Commands-25#entry-api-uo-unsetdress) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unsetdress) · [日本語](JA-UO-Commands-27#entry-api-uo-unsetdress) · [한국어](KO-UO-Commands-26#entry-api-uo-unsetdress)

<a name="entry-api-uo-unsetdress-uounsetdress"></a>
## UO.UnsetDress

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-unsetdress-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UnsetDress(object? name);
```

Löscht einen Eintrag für ein benanntes Kleidungsstück, ohne die Artikel zu entfernen.

<a name="entry-api-uo-unsetdress-parameter"></a>
### Parameter

- `name` – String-Name des Sets, z. B. „travel“ oder „battle“. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Kleidungsstücke und Waffen werden getrennt aufbewahrt, in beiden ist der gleiche Name erlaubt. Dies ist kein ID-Ding oder Dateiname. Nur SetDress erlaubt das Fehlen eines Namens: Dann wird für DressSavedSet/EquipDressSet ein separater Satz aufgezeichnet.

<a name="entry-api-uo-unsetdress-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Ordnen Sie das Ergebnis nicht zu und vergleichen Sie es nicht mit true. Durch das Speichern und Löschen wird der Eintrag verändert, nicht das Gerät.

<a name="entry-api-uo-unsetdress-verhalten"></a>
### Verhalten

- Kleidung: Schichten 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Waffen: nur 1 und 2. Haare, Bart, Rucksack, Tier und Bank sind in diesen Sets nicht enthalten.
- Bestimmte serial bereits geladene Dinge werden in eigenen Ebenen aufgezeichnet. Durch erneutes Speichern desselben Namens wird der Eintrag ersetzt. Auch leere Schichten machen Sinn: Bei der Wiederherstellung wird die entsprechende belegte Schicht in einen eigenen Rucksack freigegeben. Daher entfernt ein gespeicherter, vollständig leerer Satz Dinge aus seinen Ebenen.
- Der Satz wird im Laufzeitzustand gespeichert. Der Aufruf selbst erstellt keine Datei und garantiert nicht, dass der Satz in ein anderes Profil oder eine neue Laufzeit übertragen wird. Speichern Sie zunächst das gewünschte Set im gebrauchten Zustand. Das Laden/Speichern des allgemeinen Zustands des Clients ist ein separater Mechanismus.
- Die Löschung betrifft nur die Eingabe des ausgewählten Namens. Gegenstände bleiben auf dem Charakter, andere Namen und andere Arten von Sets sind davon nicht betroffen. Das erneute Löschen eines fehlenden Eintrags ist akzeptabel. Für UnsetDress und UnsetArm ist ein Name erforderlich.
- [UO.SetDress](DE-UO-Commands-22#entry-api-uo-setdress) · [UO.Dress](DE-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](DE-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](DE-UO-Commands-22#entry-api-uo-setarm) · [UO.Arm](DE-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](DE-UO-Commands-05#entry-api-uo-dressspeed)
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-unsetdress-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-unsetdress-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.UnsetDress");
UO.UnsetDress("travel");
```

<a name="entry-api-uo-unsetdress-1-direkte-nutzung--direktes-skript"></a>
#### 1. Direkte Nutzung – direktes Skript

**Parameter und Ablauf:**

- Nur der angegebene Eintrag wird gelöscht. Kleidung/Waffen können nicht entfernt werden.

```csharp
UO.UnsetDress("travel");
```

<a name="entry-api-uo-unsetdress-2-namen-und-abfragemodus--skriptfunktion"></a>
#### 2. Namen und Abfragemodus – Skriptfunktion

**Parameter und Ablauf:**

- Die Namen Reisen und Kampf werden separat gelöscht. Der gleiche Name eines anderen Satztyps bleibt erhalten.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.UnsetDress("travel");
    UO.UnsetDress("battle");
    return null;
}
```

<a name="entry-api-uo-unsetdress-3-vollständiges-hilfsskript--skriptklasse"></a>
#### 3. Vollständiges Hilfsskript – Skriptklasse

**Parameter und Ablauf:**

- CleanupSets ist eine vollständig deklarierte Prozedur zum Bereinigen zweier Eigennamen. Präfix generiert Eintragsnamen, keine Dateipfade.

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
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetDress(prefix + "travel");
        UO.UnsetDress(prefix + "battle");
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unsetdress-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-unsetdress-uounsetdressname--uounsetdressstring"></a>
#### `UO.UnsetDress(name)` — `UO.UnsetDress(String)`

**Parameter:** `name` (String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetDress`](DE-Runtime-Helpers-4#helper-49cbd857b7f6fb4b).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](DE-Runtime-Helpers-C#helper-c398e54996674988): `dressSets.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("Dress set removed.")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void UnsetDress(string name)

        {

            dressSets.Remove(name);

            SystemMessage("Dress set removed.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-unsetreceivingcontainer"></a>

[Українська](UO-Commands-30#entry-api-uo-unsetreceivingcontainer) · [Русский](RU-UO-Commands-30#entry-api-uo-unsetreceivingcontainer) · [English](EN-UO-Commands-23#entry-api-uo-unsetreceivingcontainer) · [Deutsch](DE-UO-Commands-25#entry-api-uo-unsetreceivingcontainer) · [Français](FR-UO-Commands-26#entry-api-uo-unsetreceivingcontainer) · [Italiano](IT-UO-Commands-25#entry-api-uo-unsetreceivingcontainer) · [Español](ES-UO-Commands-25#entry-api-uo-unsetreceivingcontainer) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-unsetreceivingcontainer) · [日本語](JA-UO-Commands-27#entry-api-uo-unsetreceivingcontainer) · [한국어](KO-UO-Commands-26#entry-api-uo-unsetreceivingcontainer)

<a name="entry-api-uo-unsetreceivingcontainer-uounsetreceivingcontainer"></a>
## UO.UnsetReceivingContainer

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-unsetreceivingcontainer-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UnsetReceivingContainer();
```

Löscht den gespeicherten Empfangscontainer.

<a name="entry-api-uo-unsetreceivingcontainer-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-unsetreceivingcontainer-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-unsetreceivingcontainer-verhalten"></a>
### Verhalten

- UnsetReceivingContainer weist ReceivingContainer=0 zu. Nachfolgendes Grab verwendet einen Rucksack ohne expliziten Zweck. Artikel werden nicht übertragen.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-unsetreceivingcontainer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-unsetreceivingcontainer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.UnsetReceivingContainer");
UO.UnsetReceivingContainer();
```

<a name="entry-api-uo-unsetreceivingcontainer-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Löscht den gespeicherten Empfangscontainer.

```csharp
UO.UnsetReceivingContainer();
```

<a name="entry-api-uo-unsetreceivingcontainer-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- UnsetReceivingContainer weist ReceivingContainer=0 zu. Nachfolgendes Grab verwendet einen Rucksack ohne expliziten Zweck. Artikel werden nicht übertragen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer("backpack");
    UO.UnsetReceivingContainer();
    return null;
}
```

<a name="entry-api-uo-unsetreceivingcontainer-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        UO.UnsetReceivingContainer();
        UO.Print(UO.Backpack());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-unsetreceivingcontainer-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-unsetreceivingcontainer-uounsetreceivingcontainer--uounsetreceivingcontainer"></a>
#### `UO.UnsetReceivingContainer()` — `UO.UnsetReceivingContainer()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UnsetReceivingContainer`](DE-Runtime-Helpers-6#helper-6e1579df57826268).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UnsetReceivingContainer`](DE-Runtime-Helpers-7#helper-77f7bed12f84aed1): `bridge.UnsetReceivingContainer()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void UnsetReceivingContainer() => bridge.UnsetReceivingContainer();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-updatefigure"></a>

[Українська](UO-Commands-30#entry-api-uo-updatefigure) · [Русский](RU-UO-Commands-30#entry-api-uo-updatefigure) · [English](EN-UO-Commands-23#entry-api-uo-updatefigure) · [Deutsch](DE-UO-Commands-25#entry-api-uo-updatefigure) · [Français](FR-UO-Commands-26#entry-api-uo-updatefigure) · [Italiano](IT-UO-Commands-25#entry-api-uo-updatefigure) · [Español](ES-UO-Commands-25#entry-api-uo-updatefigure) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-updatefigure) · [日本語](JA-UO-Commands-27#entry-api-uo-updatefigure) · [한국어](KO-UO-Commands-26#entry-api-uo-updatefigure)

<a name="entry-api-uo-updatefigure-uoupdatefigure"></a>
## UO.UpdateFigure

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-updatefigure-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.UpdateFigure(object? figureID, object? figure);
```

Ersetzt die Beschreibung einer vorhandenen lokalen Kartenfigur.

<a name="entry-api-uo-updatefigure-parameter"></a>
### Parameter

- `figureID` - int ID im Zustand. MapFigures wurde von AddFigure empfangen. Unbekannt ID ergibt 0.
- `figure` – Array oder String mit |: [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]. Mindestens erste 9 numerische Felder; worldNum ist standardmäßig die aktuelle Karte, der Text ist standardmäßig leer.
- `figure[0] (kind)` – Art sollte 0..4 sein, Koordinate – 0..1, FigureID – positiv. WorldMapGump.SetBadNewbieMapFigure gibt 0 zurück, wenn diese Grenzen verletzt werden.
- `figure[1] (coord)` – Art sollte 0..4 sein, Koordinate – 0..1, FigureID – positiv. WorldMapGump.SetBadNewbieMapFigure gibt 0 zurück, wenn diese Grenzen verletzt werden.

<a name="entry-api-uo-updatefigure-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – Parsing war erfolgreich und Bridge. SetMapFigure gab ein Ergebnis ungleich Null zurück, woraufhin der Datensatz aktualisiert wurde; 0 – nein ID, Struktur-/numerischer Textfeldfehler oder Brücke fehlgeschlagen.

<a name="entry-api-uo-updatefigure-verhalten"></a>
### Verhalten

- TryMapFigureArg akzeptiert Array oder |string. Die ersten 9-Felder werden konvertiert; Numerischer Text wird durch TryStr2Int geprüft. Nicht unterstützte Ansicht/Kurznotation – 0, andere Ansichtskonvertierungsfehler können das Skript beschädigen.
- Bei einem Ausfall der Bridge wird der vorhandene Laufzeiteintrag nicht ersetzt. Bei Erfolg werden SerializeMapFigure mit 10 numerischen Feldern und Text gespeichert. Die Figur ist nur lokal, kein Serverelement.
- Art: 0 Linie, 1 Ellipse (32 Kontursegment), 2 Rechteckkontur, 3 Pfeil, 4 Text. coord=0 – Weltkoordinaten mit Konvertierung in die Karte, coord=1 – Pixel relativ zum Kartenzeichnungsbereich. x1/y1 und x2/y2 – Enden/Grenzen; für den Weltpfeil legt x2=y2=0 den Anfang des Spielers und das Ziel von x1/y1 fest. Farbe – 0x00BBGGRR (Moll byte Rot), Umrissfarbe. brushColor/brushStyle werden gespeichert, aber beim Rendern werden sie nicht gelesen: Es gibt keine Füllung. worldNum<0 wird auf jeder Karte angezeigt, ansonsten nur auf der angegebenen. Der Text wird am ersten Punkt (+3 Pixel für Nicht-Text-Formen) in der Kartenschriftart gezeichnet, nicht in der Umrissfarbe.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-updatefigure-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-updatefigure-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

```csharp
object?[] figure = { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 };
var id = UO.AddFigure(figure);
figure[8] = 65280;
UO.Print("Updated flag: " + Convert.ToString(UO.UpdateFigure(id, figure)));
```

<a name="entry-api-uo-updatefigure-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ersetzt die Beschreibung einer vorhandenen lokalen Kartenfigur.

```csharp
dynamic[] figure = new dynamic[checked((int)(8) + 1)];
figure[0] = 0;
figure[1] = 0;
figure[2] = 100;
figure[3] = 100;
figure[4] = 101;
figure[5] = 101;
figure[6] = 0;
figure[7] = 0;
figure[8] = 0;
UO.Print(UO.UpdateFigure(1, figure));
```

<a name="entry-api-uo-updatefigure-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- TryMapFigureArg akzeptiert Array oder |string. Die ersten 9-Felder werden konvertiert; Numerischer Text wird durch TryStr2Int geprüft. Nicht unterstützte Ansicht/Kurznotation – 0, andere Ansichtskonvertierungsfehler können das Skript beschädigen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.UpdateFigure(id, figure));
        UO.RemoveFigure(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-updatefigure-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bei einem Ausfall der Bridge wird der vorhandene Laufzeiteintrag nicht ersetzt. Bei Erfolg werden SerializeMapFigure mit 10 numerischen Feldern und Text gespeichert. Die Figur ist nur lokal, kein Serverelement.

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
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-updatefigure-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-updatefigure-uoupdatefigurefigureid-figure--uoupdatefigureanyany"></a>
#### `UO.UpdateFigure(figureID, figure)` — `UO.UpdateFigure(Any,Any)`

**Parameter:** `figureID` (Any), `figure` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-8#helper-8bc5c88d4cb43eac).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](DE-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(1, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](DE-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](DE-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "updatefigure":

                {

                    int id = Arg(0);

                    if (!state.MapFigures.ContainsKey(id) || !TryMapFigureArg(1, out int[] figure, out string figureText))

                        return InjectionValue.False;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.False;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return InjectionValue.True;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-updateobject"></a>

[Українська](UO-Commands-30#entry-api-uo-updateobject) · [Русский](RU-UO-Commands-30#entry-api-uo-updateobject) · [English](EN-UO-Commands-23#entry-api-uo-updateobject) · [Deutsch](DE-UO-Commands-25#entry-api-uo-updateobject) · [Français](FR-UO-Commands-26#entry-api-uo-updateobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-updateobject) · [Español](ES-UO-Commands-25#entry-api-uo-updateobject) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-updateobject) · [日本語](JA-UO-Commands-27#entry-api-uo-updateobject) · [한국어](KO-UO-Commands-26#entry-api-uo-updateobject)

<a name="entry-api-uo-updateobject-uoupdateobject"></a>
## UO.UpdateObject

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-updateobject-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UpdateObject(object? id);
```

Fordert eine Aktualisierung eines bereits geladenen Objekts an.

<a name="entry-api-uo-updateobject-parameter"></a>
### Parameter

- `id` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

<a name="entry-api-uo-updateobject-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-updateobject-verhalten"></a>
### Verhalten

- Für Mobilgeräte heißt es RequestMobileStatus(..., true), für Artikel - SingleClick. Wenn serial nicht in beiden lokalen Tabellen vorhanden ist, gibt es keine Aktion. Dabei handelt es sich weder um das Herunterladen eines unbekannten Objekts noch um die Bestätigung eines Updates.
- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

<a name="entry-api-uo-updateobject-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-updateobject-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.UpdateObject");
UO.UpdateObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-updateobject-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert eine Aktualisierung eines bereits geladenen Objekts an.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UpdateObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-updateobject-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Für Mobilgeräte heißt es RequestMobileStatus(..., true), für Artikel - SingleClick. Wenn serial nicht in beiden lokalen Tabellen vorhanden ist, gibt es keine Aktion. Dabei handelt es sich weder um das Herunterladen eines unbekannten Objekts noch um die Bestätigung eines Updates.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UpdateObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-updateobject-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UpdateObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-updateobject-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-updateobject-uoupdateobjectid--uoupdateobjectany"></a>
#### `UO.UpdateObject(id)` — `UO.UpdateObject(Any)`

**Parameter:** `id` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UpdateObject`](DE-Runtime-Helpers-0#helper-0d345d055a27ec35).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UpdateObject`](DE-Runtime-Helpers-9#helper-92590b11e4e0afa5): `bridge.UpdateObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void UpdateObject(InjectionValue id) => bridge.UpdateObject(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useability"></a>

[Українська](UO-Commands-30#entry-api-uo-useability) · [Русский](RU-UO-Commands-30#entry-api-uo-useability) · [English](EN-UO-Commands-23#entry-api-uo-useability) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useability) · [Français](FR-UO-Commands-26#entry-api-uo-useability) · [Italiano](IT-UO-Commands-25#entry-api-uo-useability) · [Español](ES-UO-Commands-25#entry-api-uo-useability) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useability) · [日本語](JA-UO-Commands-28#entry-api-uo-useability) · [한국어](KO-UO-Commands-26#entry-api-uo-useability)

<a name="entry-api-uo-useability-uouseability"></a>
## UO.UseAbility

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-useability-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.UseAbility(object? abilityId);
```

Fordert die für die aktuelle Waffe verfügbare Fähigkeit an.

<a name="entry-api-uo-useability-parameter"></a>
### Parameter

- `abilityId` – Fähigkeitsname oder int ID 1..AbilityData.Abilities.Length. Namen werden normalisiert: Es werden nur Buchstaben/Zahlen in Großbuchstaben gespeichert und verglichen. Numerischer Text bedeutet ID.

<a name="entry-api-uo-useability-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – ID entspricht der primären/sekundären Fähigkeit des aktuellen Spielers und das entsprechende GameActions wird aufgerufen; 0 – kein Spieler, unbekannt ID/Name oder Fähigkeit gehört nicht zur aktuellen Waffe.

<a name="entry-api-uo-useability-verhalten"></a>
### Verhalten

- Die Zeichenfolgenform verwendet ResolveAbility; Numerisch sofort Brücke.UseAbility. Bridge maskiert 0x80 aus zwei aktuellen Fähigkeiten und passt ID und ruft dann UsePrimaryAbility oder UseSecondaryAbility auf.
- Dabei handelt es sich um die Annahme einer lokalen Anfrage, nicht um die Bestätigung eines Treffers, einer Manaausgabe oder einer Aktivierung durch den Server. Verfügbare ID werden gelesen GetWeaponAbilities, aktiver Name ist GetActiveAbility.
- GameActions schaltet das Fähigkeitsauswahlbit 0x80 um. Eine bereits ausgewählte Fähigkeit sendet ID 0 und deaktiviert sie; andernfalls werden beide Auswahlbits gelöscht, der ausgewählte ID wird gesendet und dann wird sein Bit lokal gesetzt. Daher kann ein erneuter Aufruf die Fähigkeit deaktivieren. Eine lokale Änderung bedeutet keinen erfolgreichen Treffer oder eine Serverbestätigung.

<a name="entry-api-uo-useability-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-useability-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.UseAbility("Armor Ignore");
UO.Print("UseAbility: " + Convert.ToString(result));
```

<a name="entry-api-uo-useability-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert die für die aktuelle Waffe verfügbare Fähigkeit an.

```csharp
UO.Print(UO.UseAbility("Armor Ignore"));
```

<a name="entry-api-uo-useability-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Die Zeichenfolgenform verwendet ResolveAbility; Numerisch sofort Brücke.UseAbility. Bridge maskiert 0x80 aus zwei aktuellen Fähigkeiten und passt ID und ruft dann UsePrimaryAbility oder UseSecondaryAbility auf.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.UseAbility(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useability-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Dabei handelt es sich um die Annahme einer lokalen Anfrage, nicht um die Bestätigung eines Treffers, einer Manaausgabe oder einer Aktivierung durch den Server. Verfügbare ID werden gelesen GetWeaponAbilities, aktiver Name ist GetActiveAbility.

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
        var id = UO.GetAbilityID("Armor Ignore");
        if (Truth(id > 0))
        {
            var accepted = UO.UseAbility(id);
            UO.Print(accepted);
            UO.Print(UO.GetActiveAbility());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useability-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-useability-uouseabilityabilityid--uouseabilityinteger"></a>
#### `UO.UseAbility(abilityId)` — `UO.UseAbility(Integer)`

**Parameter:** `abilityId` (Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](DE-Runtime-Helpers-4#helper-44a32e59a82edc3f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](DE-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

<a name="entry-api-uo-useability-uouseabilityabilityid--uouseabilitystring"></a>
#### `UO.UseAbility(abilityId)` — `UO.UseAbility(String)`

**Parameter:** `abilityId` (Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](DE-Runtime-Helpers-1#helper-1fe1ff4b641f859e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](DE-Runtime-Helpers-3#helper-3d375a1f8be97ca8): `bridge.ResolveAbility(abilityName)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](DE-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(string abilityName)

        {

            int abilityId = bridge.ResolveAbility(abilityName);

            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usefromground"></a>

[Українська](UO-Commands-30#entry-api-uo-usefromground) · [Русский](RU-UO-Commands-31#entry-api-uo-usefromground) · [English](EN-UO-Commands-24#entry-api-uo-usefromground) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usefromground) · [Français](FR-UO-Commands-26#entry-api-uo-usefromground) · [Italiano](IT-UO-Commands-25#entry-api-uo-usefromground) · [Español](ES-UO-Commands-25#entry-api-uo-usefromground) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usefromground) · [日本語](JA-UO-Commands-28#entry-api-uo-usefromground) · [한국어](KO-UO-Commands-26#entry-api-uo-usefromground)

<a name="entry-api-uo-usefromground-uousefromground"></a>
## UO.UseFromGround

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-usefromground-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.UseFromGround(object? @type);
int UO.UseFromGround(object? @type, object? color);
```

Sucht nach einem Objekt des gegebenen graphic am Boden/in der Welt und ruft sofort dessen Anwendung auf. Wird normalerweise für in der Nähe befindliche Objekte verwendet, z. B. zum Öffnen eines Rucksacks. Ein wichtiges Merkmal dieser Laufzeit: Die Suche basiert auf FindType und kann auch mobile mit demselben body finden; Hierbei handelt es sich nicht unbedingt um eine reine Artikelauswahl. Für Elemente mit explizitem Radius und engster Auswahl verwenden Sie UseType(..., ground, ...).

<a name="entry-api-uo-usefromground-parameter"></a>
### Parameter

- `type` – Obligatorisch graphic. 0x0E75 ist beispielsweise ein Rucksack. Zahl oder numerischer Hex-String; negative Zahl/0xFFFF – beliebig graphic. Körperwerte wie 0x0190 (männlich) und 0x0191 (weiblich) können mobile auswählen; Ersetzen Sie sie nicht durch das Element type. Mit diesem Formular werden nicht zwei Typen gleichzeitig übertragen.
- `color` – Optional hue, Standard – 1 (beliebig). Negative Zahl/0xFFFF – beliebig, 0 – nur hue 0. Es gibt keine weiteren Parameter: Container, Entfernung, nächstgelegene und maxZ werden diesem Befehl nicht hinzugefügt.

<a name="entry-api-uo-usefromground-rückgabewert"></a>
### Rückgabewert

int - serial des ersten gefundenen Objekts, übergeben an UseObject oder 0. Dies ist nicht die Anzahl der Objekte, nicht graphic und nicht true/false. Das Objekt wurde möglicherweise gefunden, aber der Server lässt möglicherweise nicht zu, dass es verwendet wird. Überprüfen Sie die ID != 0 und den erwarteten Spieleffekt separat.

<a name="entry-api-uo-usefromground-verhalten"></a>
### Verhalten

- Verwendet die aktuellen FindDistance und FindVertical, berücksichtigt Ignore. Der Suchcontainer ist auf ground festgelegt, verschachtelte Inhalte werden nicht durchsucht. Mobiltelefone schließen self aus; Es gibt keine gesonderte Einschränkung in Bezug auf Leben/Sichtbarkeit/Berühmtheit.
- Aktualisiert FindItem/FindCount/GetFoundItems mit allen Suchtreffern, wendet jedoch nur das erste Ergebnis an. Die nächstgelegene ist nicht garantiert; Weltobjekte werden vor Mobiltelefonen überprüft.
- Nimmt keinen Gegenstand im Rucksack auf, bewegt den Charakter nicht, wartet nicht auf eine Serverantwort oder das Ende des Ziels. Wenn es keine Übereinstimmung gibt, wird eine Nachricht gedruckt. Um ohne Aktion zu suchen, verwenden Sie [UO.FindType](DE-UO-Commands-08#entry-api-uo-findtype).

<a name="entry-api-uo-usefromground-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-usefromground-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.UseFromGround(0x0E75);
UO.Print("UseFromGround: " + Convert.ToString(result));
```

<a name="entry-api-uo-usefromground-1-öffnen-sie-einen-liegenden-rucksack-eines-standardtyps--direktes-skript"></a>
#### 1. Öffnen Sie einen liegenden Rucksack eines Standardtyps – direktes Skript

**Parameter und Ablauf:**

- nur type; irgendein hue. Es werden die aktuellen FindDistance/FindVertical verwendet. Tasche – ID des ersten Ergebnisses, nicht unbedingt das nächstgelegene. Der Inhalt wird nur geöffnet, wenn der Server dies zulässt.

```csharp
var bag = UO.UseFromGround(0x0E75);
if (Truth(bag != 0))
{
    UO.AddObject("ground_bag", bag);
}
else
{
    UO.Print("No loaded ground backpack matches the search settings");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usefromground-2-tragen-sie-einen-rucksack-der-gewünschten-farbe-in-der-nähe-auf-gleicher-höhe-auf--skriptfunktion"></a>
#### 2. Tragen Sie einen Rucksack der gewünschten Farbe in der Nähe auf gleicher Höhe auf – Skriptfunktion

**Parameter und Ablauf:**

- Die Suche ist auf zwei Zellen und das gleiche Z beschränkt. Die Farbe 0x0044 dient als Beispiel: Ersetzen Sie sie durch hue Ihres Artikels. Die Einstellungen werden auch im Fehlerfall wiederhergestellt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var oldDistance = UO.FindDistance();
    var oldZ = UO.FindVertical();
    try
    {
        UO.FindDistance(2);
        UO.FindVertical(0);
        var bag = UO.UseFromGround(0x0E75, 0x0044);
        if (Truth(bag != 0))
        {
            UO.AddObject("colored_ground_bag", bag);
        }
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldZ);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usefromground-3-vollständige-funktion-mit-explizitem-suchradius--skriptklasse"></a>
#### 3. Vollständige Funktion mit explizitem Suchradius – Skriptklasse

**Parameter und Ablauf:**

- radius gibt FindDistance anstelle des dritten Arguments UseFromGround an. 3000 ms – Zeit zum Betrachten des Beispiels, nicht zur Bestätigung des Öffnens; Fenstertyp 3 – Container. Die Ergebnisse dieser Suche verbleiben in Suchen*.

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
        var selected = OpenGroundBagWithin(2);
        if (Truth(selected != 0))
        {
            await Delay(3000);
            UO.CloseClientUIWindow(3, selected);
        }

        return null;
    }

    dynamic OpenGroundBagWithin(dynamic radius)
    {
        var previous = UO.FindDistance();
        try
        {
            UO.FindDistance(radius);
            return UO.UseFromGround(0x0E75, -1);
        }
        finally
        {
            UO.FindDistance(previous);
        }
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usefromground-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-usefromground-uousefromgroundtype--uousefromgroundany"></a>
#### `UO.UseFromGround(type)` — `UO.UseFromGround(Any)`

**Parameter:** `type` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](DE-Runtime-Helpers-7#helper-7c3322fdf58085fd).
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](DE-Runtime-Helpers-E#helper-e10d286d9d9c23d5): `UseFromGround(type, new InjectionValue(-1))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type) => UseFromGround(type, new InjectionValue(-1));
```

<a name="entry-api-uo-usefromground-uousefromgroundtype-color--uousefromgroundanyany"></a>
#### `UO.UseFromGround(type, color)` — `UO.UseFromGround(Any,Any)`

**Parameter:** `type` (Any), `color` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UseFromGround`](DE-Runtime-Helpers-E#helper-e10d286d9d9c23d5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](DE-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](DE-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No matching item found on ground.")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int UseFromGround(InjectionValue type, InjectionValue color)

        {

            int id = bridge.FindType(ResolveType(type), NumberConversions.ToInt(color), 1, -1, false);

            if (id != 0)

                UseObject(id);

            else

                SystemMessage("No matching item found on ground.");

            return id;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useitemonmobile"></a>

[Українська](UO-Commands-30#entry-api-uo-useitemonmobile) · [Русский](RU-UO-Commands-31#entry-api-uo-useitemonmobile) · [English](EN-UO-Commands-24#entry-api-uo-useitemonmobile) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useitemonmobile) · [Français](FR-UO-Commands-26#entry-api-uo-useitemonmobile) · [Italiano](IT-UO-Commands-25#entry-api-uo-useitemonmobile) · [Español](ES-UO-Commands-25#entry-api-uo-useitemonmobile) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useitemonmobile) · [日本語](JA-UO-Commands-28#entry-api-uo-useitemonmobile) · [한국어](KO-UO-Commands-26#entry-api-uo-useitemonmobile)

<a name="entry-api-uo-useitemonmobile-uouseitemonmobile"></a>
## UO.UseItemOnMobile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-useitemonmobile-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UseItemOnMobile(object? itemSerial, object? targetSerial);
```

Bereitet das Ziel des Charakters vor und verwendet den Gegenstand.

<a name="entry-api-uo-useitemonmobile-parameter"></a>
### Parameter

- `itemSerial` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `targetSerial` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

<a name="entry-api-uo-useitemonmobile-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-useitemonmobile-verhalten"></a>
### Verhalten

- ExecuteClientApiCompatibility ruft zuerst Bridge.WaitTargetObject(TargetSerial) auf, dann Bridge.UseObject(ItemSerial). Argumente werden nicht vertauscht. Diese direkten Bridge-Aufrufe aktualisieren die TicksTarget/TicksUse-Laufzeit nicht.
- Überprüft den Ziel-/Elementtyp nicht und wartet nicht auf den Cursor. Durch die Vorbereitung des Ziels vor der Verwendung wird verhindert, dass ein schnell eintreffendes Ziel verfehlt wird. Der Server bestimmt jedoch dennoch, ob die Aktion gültig ist.

<a name="entry-api-uo-useitemonmobile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-useitemonmobile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.UseItemOnMobile");
UO.UseItemOnMobile("0x40001234", "self");
```

<a name="entry-api-uo-useitemonmobile-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Bereitet das Ziel des Charakters vor und verwendet den Gegenstand.

```csharp
UO.UseItemOnMobile("0x40001234", "self");
```

<a name="entry-api-uo-useitemonmobile-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteClientApiCompatibility ruft zuerst Bridge.WaitTargetObject(TargetSerial) auf, dann Bridge.UseObject(ItemSerial). Argumente werden nicht vertauscht. Diese direkten Bridge-Aufrufe aktualisieren die TicksTarget/TicksUse-Laufzeit nicht.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.GetSerial("lastobject");
    var mobile = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)) && Truth(UO.Exists(mobile)))
    {
        UO.UseItemOnMobile(item, mobile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useitemonmobile-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Überprüft den Ziel-/Elementtyp nicht und wartet nicht auf den Cursor. Durch die Vorbereitung des Ziels vor der Verwendung wird verhindert, dass ein schnell eintreffendes Ziel verfehlt wird. Der Server bestimmt jedoch dennoch, ob die Aktion gültig ist.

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
        var item = UO.GetSerial("lastobject");
        if (Truth(UO.Exists(item)))
        {
            UO.UseItemOnMobile(item, "self");
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useitemonmobile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-useitemonmobile-uouseitemonmobileitemserial-targetserial--uouseitemonmobileanyany"></a>
#### `UO.UseItemOnMobile(itemSerial, targetSerial)` — `UO.UseItemOnMobile(Any,Any)`

**Parameter:** `itemSerial` (Any), `targetSerial` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-cf55c9559afdaa21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](DE-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](DE-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "useitemonmobile": bridge.WaitTargetObject(Arg(1)); bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useobject"></a>

[Українська](UO-Commands-30#entry-api-uo-useobject) · [Русский](RU-UO-Commands-31#entry-api-uo-useobject) · [English](EN-UO-Commands-24#entry-api-uo-useobject) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useobject) · [Français](FR-UO-Commands-26#entry-api-uo-useobject) · [Italiano](IT-UO-Commands-25#entry-api-uo-useobject) · [Español](ES-UO-Commands-25#entry-api-uo-useobject) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useobject) · [日本語](JA-UO-Commands-28#entry-api-uo-useobject) · [한국어](KO-UO-Commands-26#entry-api-uo-useobject)

<a name="entry-api-uo-useobject-uouseobject"></a>
## UO.UseObject

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-useobject-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UseObject(object? objID);
```

Fordert die Verwendung eines Objekts durch serial an. Bridge-Aufrufe GameActions.DoubleClick; Der Artikel wird nicht nach type gesucht.

<a name="entry-api-uo-useobject-parameter"></a>
### Parameter

- `objID` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

<a name="entry-api-uo-useobject-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-useobject-verhalten"></a>
### Verhalten

- GetObject erlaubt Alias; unbekannter Name ergibt -1. Nach dem Aufruf aktualisiert die Laufzeit TicksUse mit dem Wert von UO.Timer; Dies ist der Zeitpunkt der Anfrage, nicht die Bestätigung des Servers.
- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

<a name="entry-api-uo-useobject-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-useobject-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.UseObject");
UO.UseObject(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-useobject-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert die Verwendung eines Objekts durch serial an. Bridge-Aufrufe GameActions.DoubleClick; Der Artikel wird nicht nach type gesucht.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseObject(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useobject-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- GetObject erlaubt Alias; unbekannter Name ergibt -1. Nach dem Aufruf aktualisiert die Laufzeit TicksUse mit dem Wert von UO.Timer; Dies ist der Zeitpunkt der Anfrage, nicht die Bestätigung des Servers.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseObject(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useobject-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseObject(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useobject-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-useobject-uouseobjectobjid--uouseobjectany"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(Any)`

**Parameter:** `objID` (Any/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-6#helper-6bae7e7fb796a47e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](DE-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "useobject": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-useobject-uouseobjectobjid--uouseobjectinteger"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(Integer)`

**Parameter:** `objID` (Any/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](DE-Runtime-Helpers-9#helper-90cb4c05306cf655).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](DE-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(id)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](DE-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void UseObject(int id)

        {

            bridge.UseObject(id);

            ticksUse = Timer();

        }
```

<a name="entry-api-uo-useobject-uouseobjectobjid--uouseobjectstring"></a>
#### `UO.UseObject(objID)` — `UO.UseObject(String)`

**Parameter:** `objID` (Any/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](DE-Runtime-Helpers-6#helper-61f77dc98822ac2d).
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](DE-Runtime-Helpers-9#helper-90cb4c05306cf655): `UseObject(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void UseObject(string id) => UseObject(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useotherpaperdollscroll"></a>

[Українська](UO-Commands-30#entry-api-uo-useotherpaperdollscroll) · [Русский](RU-UO-Commands-31#entry-api-uo-useotherpaperdollscroll) · [English](EN-UO-Commands-24#entry-api-uo-useotherpaperdollscroll) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) · [Français](FR-UO-Commands-26#entry-api-uo-useotherpaperdollscroll) · [Italiano](IT-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) · [Español](ES-UO-Commands-25#entry-api-uo-useotherpaperdollscroll) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useotherpaperdollscroll) · [日本語](JA-UO-Commands-28#entry-api-uo-useotherpaperdollscroll) · [한국어](KO-UO-Commands-26#entry-api-uo-useotherpaperdollscroll)

<a name="entry-api-uo-useotherpaperdollscroll-uouseotherpaperdollscroll"></a>
## UO.UseOtherPaperdollScroll

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-useotherpaperdollscroll-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UseOtherPaperdollScroll(object? objID);
```

Verwendet das angegebene serial via Bridge.UseObject und öffnet normalerweise die Paperdoll des Charakters.

<a name="entry-api-uo-useotherpaperdollscroll-parameter"></a>
### Parameter

- `objID` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

<a name="entry-api-uo-useotherpaperdollscroll-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-useotherpaperdollscroll-verhalten"></a>
### Verhalten

- ObjID bezieht sich auf das Zeichen, nicht auf die Scroll-Schaltfläche ID. Der Aufruf liest die Paperdoll-Struktur nicht und wartet nicht darauf, dass sie geöffnet wird.
- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

<a name="entry-api-uo-useotherpaperdollscroll-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-useotherpaperdollscroll-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.UseOtherPaperdollScroll");
UO.UseOtherPaperdollScroll(UO.GetSerial("lasttarget"));
```

<a name="entry-api-uo-useotherpaperdollscroll-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Verwendet das angegebene serial via Bridge.UseObject und öffnet normalerweise die Paperdoll des Charakters.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseOtherPaperdollScroll(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useotherpaperdollscroll-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ObjID bezieht sich auf das Zeichen, nicht auf die Scroll-Schaltfläche ID. Der Aufruf liest die Paperdoll-Struktur nicht und wartet nicht darauf, dass sie geöffnet wird.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseOtherPaperdollScroll(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useotherpaperdollscroll-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseOtherPaperdollScroll(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useotherpaperdollscroll-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-useotherpaperdollscroll-uouseotherpaperdollscrollobjid--uouseotherpaperdollscrollany"></a>
#### `UO.UseOtherPaperdollScroll(objID)` — `UO.UseOtherPaperdollScroll(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-e26a29101106942c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](DE-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "useotherpaperdollscroll": bridge.UseObject(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useprimaryability"></a>

[Українська](UO-Commands-30#entry-api-uo-useprimaryability) · [Русский](RU-UO-Commands-31#entry-api-uo-useprimaryability) · [English](EN-UO-Commands-24#entry-api-uo-useprimaryability) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useprimaryability) · [Français](FR-UO-Commands-26#entry-api-uo-useprimaryability) · [Italiano](IT-UO-Commands-25#entry-api-uo-useprimaryability) · [Español](ES-UO-Commands-25#entry-api-uo-useprimaryability) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useprimaryability) · [日本語](JA-UO-Commands-28#entry-api-uo-useprimaryability) · [한국어](KO-UO-Commands-26#entry-api-uo-useprimaryability)

<a name="entry-api-uo-useprimaryability-uouseprimaryability"></a>
## UO.UsePrimaryAbility

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-useprimaryability-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UsePrimaryAbility();
```

Beschwört die Hauptfähigkeit der Waffe.

<a name="entry-api-uo-useprimaryability-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-useprimaryability-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-useprimaryability-verhalten"></a>
### Verhalten

- UsePrimaryAbility überträgt GameActions.UsePrimaryAbility(_world) über Invoke. Es wird kein Annahmeschild zurückgegeben; Die aktive Fähigkeit wird gesondert geprüft.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
- GameActions schaltet das Fähigkeitsauswahlbit 0x80 um. Eine bereits ausgewählte Fähigkeit sendet ID 0 und deaktiviert sie; andernfalls werden beide Auswahlbits gelöscht, der ausgewählte ID wird gesendet und dann wird sein Bit lokal gesetzt. Daher kann ein erneuter Aufruf die Fähigkeit deaktivieren. Eine lokale Änderung bedeutet keinen erfolgreichen Treffer oder eine Serverbestätigung.

<a name="entry-api-uo-useprimaryability-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-useprimaryability-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.UsePrimaryAbility");
UO.UsePrimaryAbility();
```

<a name="entry-api-uo-useprimaryability-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Beschwört die Hauptfähigkeit der Waffe.

```csharp
UO.UsePrimaryAbility();
```

<a name="entry-api-uo-useprimaryability-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- UsePrimaryAbility überträgt GameActions.UsePrimaryAbility(_world) über Invoke. Es wird kein Annahmeschild zurückgegeben; Die aktive Fähigkeit wird gesondert geprüft.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UsePrimaryAbility();
    return null;
}
```

<a name="entry-api-uo-useprimaryability-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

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
        UO.UsePrimaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useprimaryability-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-useprimaryability-uouseprimaryability--uouseprimaryability"></a>
#### `UO.UsePrimaryAbility()` — `UO.UsePrimaryAbility()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-47b70857e0a94d46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UsePrimaryAbility`](DE-Runtime-Helpers-3#helper-300738f8b2e1d3f3): `bridge.UsePrimaryAbility()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "useprimaryability": bridge.UsePrimaryAbility(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useproxy"></a>

[Українська](UO-Commands-30#entry-api-uo-useproxy) · [Русский](RU-UO-Commands-31#entry-api-uo-useproxy) · [English](EN-UO-Commands-24#entry-api-uo-useproxy) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useproxy) · [Français](FR-UO-Commands-26#entry-api-uo-useproxy) · [Italiano](IT-UO-Commands-25#entry-api-uo-useproxy) · [Español](ES-UO-Commands-25#entry-api-uo-useproxy) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useproxy) · [日本語](JA-UO-Commands-28#entry-api-uo-useproxy) · [한국어](KO-UO-Commands-26#entry-api-uo-useproxy)

<a name="entry-api-uo-useproxy-uouseproxy"></a>
## UO.UseProxy

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-useproxy-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.UseProxy();
```

Überprüft, ob diese Sitzung für die Verbindung über einen Proxy konfiguriert ist.

<a name="entry-api-uo-useproxy-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-useproxy-rückgabewert"></a>
### Rückgabewert

int 1 (true) wenn Proxy konfiguriert ist, andernfalls 0 (false). Überprüfen Sie in C#, ob (Ergebnis != 0) oder ob (Ergebnis == 1); Das Ergebnis ist vom Typ int, daher sind if (Ergebnis) und ein Vergleich mit true nicht zulässig. Das Gerät bestätigt weder die Proxy-Verfügbarkeit noch die erfolgreiche Autorisierung.

<a name="entry-api-uo-useproxy-verhalten"></a>
### Verhalten

- Es gibt keine Parameter. Liest die Einstellungen des Besitzers dieser Sitzung, auch ohne Verbindung. Aktiviert oder deaktiviert den Proxy nicht, greift nicht darauf zu, stellt keine erneute Verbindung her und gibt das Passwort nicht preis. Ein regulärer Full ohne verwalteten Proxy gibt direkte Verbindungswerte zurück. Um Verbindungsänderungen zu übernehmen, ändern Sie das Profil und starten Sie die Sitzung neu. Das Profil wird sowohl für die Anmeldung als auch für die Spieleverbindung verwendet.

<a name="entry-api-uo-useproxy-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-useproxy-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.UseProxy();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-useproxy-1-uouseproxy--1--direktes-skript"></a>
#### 1. UO.UseProxy – 1 – direktes Skript

**Parameter und Ablauf:**

- Main gibt die aktuelle Einstellung zurück. Für Proxy.example.invalid:1080 lautet die Adresse „proxy.example.invalid“, Port 1080, UseProxy == 1. Für Direktverbindung jeweils „“, 0, 0. Die Beispieldomäne ist ein Stub, kein funktionierender Proxy.

```csharp
return UO.UseProxy();
```

<a name="entry-api-uo-useproxy-2-uouseproxy--2--skriptfunktion"></a>
#### 2. UO.UseProxy — 2 — Skriptfunktion

**Parameter und Ablauf:**

- RouteLabel erstellt die Signatur der konfigurierten Route: Adresse:Port oder „direkt“ für eine direkte Verbindung. Login und Passwort sind nicht lesbar.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return RouteLabel();
    return null;
}

dynamic RouteLabel()
{
    if (Truth(UO.UseProxy()))
    {
        return UO.ProxyIP() + ":" + Convert.ToString(UO.ProxyPort());
    }

    return "direct";
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useproxy-3-uouseproxy--3--szenarioklasse"></a>
#### 3. UO.UseProxy – 3 – Szenarioklasse

**Parameter und Ablauf:**

- RequireRoute erhält die Adresse = „proxy.example.invalid“, Port = 1080. Überprüft alle drei Einstellungen bis UO.Connect. Eine Nichtübereinstimmung ergibt 0 ohne Verbindung. Das Match bittet um eine Verbindung und gibt 1; Dies ist eine Anfrage, keine Bestätigung der Teilnahme am Spiel. Ersetzen Sie beide Stecker. UO.Connected separat prüfen.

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
        return RequireRoute("proxy.example.invalid", 1080);
        return null;
    }

    dynamic RequireRoute(dynamic address, dynamic port)
    {
        if (!(Truth(UO.UseProxy())))
        {
            return 0;
        }

        if (Truth(UO.ProxyIP() != address) || Truth(UO.ProxyPort() != port))
        {
            return 0;
        }

        UO.Connect();
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useproxy-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-useproxy-uouseproxy--uouseproxy"></a>
#### `UO.UseProxy()` — `UO.UseProxy()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-D#helper-d6e629239f63f115).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "useproxy": return new InjectionValue((bridge as IProxyMetadataBridge)?.UsesProxy == true ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-userec"></a>

[Українська](UO-Commands-31#entry-api-uo-userec) · [Русский](RU-UO-Commands-31#entry-api-uo-userec) · [English](EN-UO-Commands-24#entry-api-uo-userec) · [Deutsch](DE-UO-Commands-25#entry-api-uo-userec) · [Français](FR-UO-Commands-26#entry-api-uo-userec) · [Italiano](IT-UO-Commands-25#entry-api-uo-userec) · [Español](ES-UO-Commands-25#entry-api-uo-userec) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-userec) · [日本語](JA-UO-Commands-28#entry-api-uo-userec) · [한국어](KO-UO-Commands-26#entry-api-uo-userec)

<a name="entry-api-uo-userec-uouserec"></a>
## UO.UseRec

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-userec-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UseRec();
```

Wiederholt den gespeicherten Legacy-Befehl UO.

<a name="entry-api-uo-userec-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-userec-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-userec-verhalten"></a>
### Verhalten

- TryDeserializeRecordedLegacyAction prüft das YOKOREC1-Präfix und die typisierten Argumente. Kein/ungültiger Eintrag – lokale Meldung, keine Aktion. Ein gültiger Eintrag ruft ExecuteLegacyManualAlias mit dem gespeicherten Namen und den Argumenten auf.
- Das Flag replayingLegacyAction schützt die Wiedergabe davor, sich selbst zu schreiben, und wird auch bei einem Fehler gelöscht `finally`. Der Eintrag wird nach Wiederholung nicht gelöscht: UseRec kann erneut aufgerufen werden. Namen/serial werden nach gespeicherten Typen und der aktuellen Welt aufgelöst.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.
- Der Eintrag behält die Argumenttypen int, double, string, recursive Array und void bei. Andere Objekte werden als Text ToString geschrieben; Das Live-Objekt/Handle wird bei Wiederholung nicht wiederhergestellt.
- RecordedAction ist der allgemeine Status des Profils und recordNextLegacyAction/replayingLegacyAction sind die privaten Felder dieses InjectionApiUO. Nur diese Instanz zeichnet ihren nächsten Legacy-Aufruf auf. Ein anderes Skript kann einen gemeinsamen Schreibvorgang löschen oder wiederholen, verbraucht jedoch nicht das Schreibwarteflag dieser Instanz.

<a name="entry-api-uo-userec-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-userec-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.UseRec");
UO.UseRec();
```

<a name="entry-api-uo-userec-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Wiederholt den gespeicherten Legacy-Befehl UO.

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

<a name="entry-api-uo-userec-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- TryDeserializeRecordedLegacyAction prüft das YOKOREC1-Präfix und die typisierten Argumente. Kein/ungültiger Eintrag – lokale Meldung, keine Aktion. Ein gültiger Eintrag ruft ExecuteLegacyManualAlias mit dem gespeicherten Namen und den Argumenten auf.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.Wait(250);
    UO.UseRec();
    return null;
}
```

<a name="entry-api-uo-userec-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Das Flag replayingLegacyAction schützt die Wiedergabe davor, sich selbst zu schreiben, und wird auch bei einem Fehler gelöscht `finally`. Der Eintrag wird nach Wiederholung nicht gelöscht: UseRec kann erneut aufgerufen werden. Namen/serial werden nach gespeicherten Typen und der aktuellen Welt aufgelöst.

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
        UO.SetRec();
        UO.Light(15);
        UO.UseRec();
        UO.Wait(250);
        UO.UseRec();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-userec-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-userec-uouserec--uouserec"></a>
#### `UO.UseRec()` — `UO.UseRec()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-A#helper-a8f7074a0b563cc9).
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`](DE-Runtime-Helpers-7#helper-7815ddb7b91c6fe1): `TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-E#helper-e61e45c2b595e6b9): `ExecuteLegacyManualAlias(recordedName, recordedArguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "userec":

                    if (!TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments))

                    {

                        if (bridge != null) SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.");

                        break;

                    }

                    replayingLegacyAction = true;

                    try

                    {

                        ExecuteLegacyManualAlias(recordedName, recordedArguments);

                    }

                    finally

                    {

                        replayingLegacyAction = false;

                    }

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usesecondaryability"></a>

[Українська](UO-Commands-31#entry-api-uo-usesecondaryability) · [Русский](RU-UO-Commands-31#entry-api-uo-usesecondaryability) · [English](EN-UO-Commands-24#entry-api-uo-usesecondaryability) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usesecondaryability) · [Français](FR-UO-Commands-26#entry-api-uo-usesecondaryability) · [Italiano](IT-UO-Commands-25#entry-api-uo-usesecondaryability) · [Español](ES-UO-Commands-25#entry-api-uo-usesecondaryability) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usesecondaryability) · [日本語](JA-UO-Commands-28#entry-api-uo-usesecondaryability) · [한국어](KO-UO-Commands-26#entry-api-uo-usesecondaryability)

<a name="entry-api-uo-usesecondaryability-uousesecondaryability"></a>
## UO.UseSecondaryAbility

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-usesecondaryability-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UseSecondaryAbility();
```

Beschwört eine zusätzliche Waffenfähigkeit.

<a name="entry-api-uo-usesecondaryability-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-usesecondaryability-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-usesecondaryability-verhalten"></a>
### Verhalten

- UseSecondaryAbility überträgt GameActions.UseSecondaryAbility(_world) über Invoke. Es wird kein Annahmeschild zurückgegeben; Die aktive Fähigkeit wird gesondert geprüft.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.
- GameActions schaltet das Fähigkeitsauswahlbit 0x80 um. Eine bereits ausgewählte Fähigkeit sendet ID 0 und deaktiviert sie; andernfalls werden beide Auswahlbits gelöscht, der ausgewählte ID wird gesendet und dann wird sein Bit lokal gesetzt. Daher kann ein erneuter Aufruf die Fähigkeit deaktivieren. Eine lokale Änderung bedeutet keinen erfolgreichen Treffer oder eine Serverbestätigung.

<a name="entry-api-uo-usesecondaryability-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-usesecondaryability-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.UseSecondaryAbility");
UO.UseSecondaryAbility();
```

<a name="entry-api-uo-usesecondaryability-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Beschwört eine zusätzliche Waffenfähigkeit.

```csharp
UO.UseSecondaryAbility();
```

<a name="entry-api-uo-usesecondaryability-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- UseSecondaryAbility überträgt GameActions.UseSecondaryAbility(_world) über Invoke. Es wird kein Annahmeschild zurückgegeben; Die aktive Fähigkeit wird gesondert geprüft.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UseSecondaryAbility();
    return null;
}
```

<a name="entry-api-uo-usesecondaryability-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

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
        UO.UseSecondaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usesecondaryability-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-usesecondaryability-uousesecondaryability--uousesecondaryability"></a>
#### `UO.UseSecondaryAbility()` — `UO.UseSecondaryAbility()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-6#helper-6861951d616d7bd1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseSecondaryAbility`](DE-Runtime-Helpers-4#helper-4686b5dd3eb62057): `bridge.UseSecondaryAbility()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "usesecondaryability": bridge.UseSecondaryAbility(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useselfpaperdollscroll"></a>

[Українська](UO-Commands-31#entry-api-uo-useselfpaperdollscroll) · [Русский](RU-UO-Commands-31#entry-api-uo-useselfpaperdollscroll) · [English](EN-UO-Commands-24#entry-api-uo-useselfpaperdollscroll) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) · [Français](FR-UO-Commands-26#entry-api-uo-useselfpaperdollscroll) · [Italiano](IT-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) · [Español](ES-UO-Commands-25#entry-api-uo-useselfpaperdollscroll) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useselfpaperdollscroll) · [日本語](JA-UO-Commands-28#entry-api-uo-useselfpaperdollscroll) · [한국어](KO-UO-Commands-26#entry-api-uo-useselfpaperdollscroll)

<a name="entry-api-uo-useselfpaperdollscroll-uouseselfpaperdollscroll"></a>
## UO.UseSelfPaperdollScroll

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-useselfpaperdollscroll-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UseSelfPaperdollScroll();
```

Verwendet den aktuellen Charakter und öffnet normalerweise eine Paperdoll.

<a name="entry-api-uo-useselfpaperdollscroll-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-useselfpaperdollscroll-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-useselfpaperdollscroll-verhalten"></a>
### Verhalten

- ExecuteClientApiCompatibility ruft Brücke.UseObject(Brücke.Self) auf. Es gibt kein separates Lesen oder Klicken des Paperdoll-Elements; Dies ist die normale Anfrage UseObject für self.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

<a name="entry-api-uo-useselfpaperdollscroll-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-useselfpaperdollscroll-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.UseSelfPaperdollScroll");
UO.UseSelfPaperdollScroll();
```

<a name="entry-api-uo-useselfpaperdollscroll-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Verwendet den aktuellen Charakter und öffnet normalerweise eine Paperdoll.

```csharp
UO.UseSelfPaperdollScroll();
```

<a name="entry-api-uo-useselfpaperdollscroll-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteClientApiCompatibility ruft Brücke.UseObject(Brücke.Self) auf. Es gibt kein separates Lesen oder Klicken des Paperdoll-Elements; Dies ist die normale Anfrage UseObject für self.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Self() != 0))
    {
        UO.UseSelfPaperdollScroll();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useselfpaperdollscroll-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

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
        UO.UseSelfPaperdollScroll();
        UO.Wait(500);
        UO.Print(UO.Name());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useselfpaperdollscroll-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-useselfpaperdollscroll-uouseselfpaperdollscroll--uouseselfpaperdollscroll"></a>
#### `UO.UseSelfPaperdollScroll()` — `UO.UseSelfPaperdollScroll()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-2#helper-2ac8d003e9261d3a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](DE-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "useselfpaperdollscroll": bridge.UseObject(bridge.Self); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-useskill"></a>

[Українська](UO-Commands-31#entry-api-uo-useskill) · [Русский](RU-UO-Commands-31#entry-api-uo-useskill) · [English](EN-UO-Commands-24#entry-api-uo-useskill) · [Deutsch](DE-UO-Commands-25#entry-api-uo-useskill) · [Français](FR-UO-Commands-26#entry-api-uo-useskill) · [Italiano](IT-UO-Commands-25#entry-api-uo-useskill) · [Español](ES-UO-Commands-25#entry-api-uo-useskill) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-useskill) · [日本語](JA-UO-Commands-28#entry-api-uo-useskill) · [한국어](KO-UO-Commands-26#entry-api-uo-useskill)

<a name="entry-api-uo-useskill-uouseskill"></a>
## UO.UseSkill

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-useskill-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.UseSkill(object? skillName);
```

Fordert den Server auf, den Skill namentlich zu verwenden. Genau ein Parameter: skillName. UO.UseSkill("Hiding") versucht, seinen eigenen Charakter zu verbergen. Wenn die Fertigkeit ein Ziel benötigt, wählen Sie es mit dem Visier oder im Voraus mit einem separaten Befehl WaitTargetObject aus.

<a name="entry-api-uo-useskill-parameter"></a>
### Parameter

- `skillName` – Erforderliche Zeichenfolge – der genaue englische Name der Fertigkeit, z. B. „Hiding“, „Anatomy“ oder „Meditation“. Der Fall ist nicht wichtig; Leerzeichen und Unterstriche werden nicht automatisch korrigiert. Skillnummer, serial, self, Distanz, Bekanntheit, maxZ und Warten werden hier nicht übertragen. [Alle Namen](DE-Skill-Catalog).

<a name="entry-api-uo-useskill-rückgabewert"></a>
### Rückgabewert

int: 1/true – der Client hat die Anfrage angenommen; 0/false – unbekannter Name oder lokaler Fehler. Dies ist kein Fähigkeitserfolg, keine Fähigkeitsentwicklung oder ein Zeichen von Heimlichkeit. Für Stealth lesen Sie Hidden(). Sie können if UO.UseSkill("Hiding") { ... } schreiben oder mit 1/true vergleichen. Ein fehlendes oder zusätzliches Argument ist ein Aufruffehler.

<a name="entry-api-uo-useskill-verhalten"></a>
### Verhalten

- Einzelform: UO.UseSkill(skillName). Es gibt keine zweiten oder nachfolgenden Parameter. Suchen, Zielen und Warten werden von anderen Befehlen ausgeführt.
- Beim Verstecken und Meditieren muss kein weiteres Objekt ausgewählt werden. Bereiten Sie WaitTargetObject nicht auf sie vor: Der verbleibende Ausbruch könnte auf den Anblick des nächsten Außenstehenden reagieren.
- Anatomie verwendet ein Zielfernrohr. Rufen Sie UseSkill("Anatomy") auf und wählen Sie den Charakter mit der Maus aus. Um automatisch zu antworten, führen Sie zuerst WaitTargetObject und dann UseSkill aus: Auf diese Weise verpassen Sie die schnelle Antwort des Servers nicht.
- UseSkill erstellt oder löscht die Zielwarteschlange nicht. Wenn Sie eine Antwort vorbereitet haben, löschen Sie diese bei Fehler/Zeitüberschreitung CancelWaitTarget. Führen Sie keine anderen Sichtungsszenarien gleichzeitig durch.
- Vergiftung, Provokation und andere mehrstufige Fertigkeiten erfordern eine separate Verarbeitung zusätzlicher Ziele/Werkzeuge. Ein vorausgewähltes Objekt vervollständigt keine Fertigkeit.
- Der Name im Wörterbuch garantiert keine Verwendung ohne Werkzeug. Für den Bergbau ist ein Werkzeug erforderlich. Zauber werden von Cast gewirkt. Die Regeln und der Erfolg werden vom Server bestimmt.
- Eine akzeptierte Anfrage aktualisiert TicksSkill. Das Team erwartet keine Stealth-, Effekt-, Fertigkeitssteigerung oder Warteschlangenverbrauch.

<a name="entry-api-uo-useskill-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-useskill-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.UseSkill("Hiding");
UO.Print("UseSkill: " + Convert.ToString(result));
```

<a name="entry-api-uo-useskill-1-ausblenden-über-ausblenden--direktes-skript"></a>
#### 1. Ausblenden über Ausblenden – direktes Skript

**Parameter und Ablauf:**

- Verstecken ist das einzige Argument. UO.Wait(1000) gibt Zeit zum Antworten; Hidden liest das Empfangsflag. Die Rückkehr zu 1 von UseSkill bedeutet nicht, dass Sie entkommen sind.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useskill-2-anatomie-mit-separat-vorbereiteter-ziel-skriptfunktion"></a>
#### 2. Anatomie mit separat vorbereiteter Ziel-Skriptfunktion

**Parameter und Ablauf:**

- Anatomie ist der einzige Parameter UseSkill; mobile bezieht sich auf WaitTargetObject. ASC wandelt die Hex-Zeichenfolge GetSerial zur Bereichsprüfung in eine Zahl um. 1500 – im Beispiel zu wartende Millisekunden. Löscht schließlich die verbleibende Warteschlange. Sehen Sie sich das Anatomie-Ergebnis im Spiel an.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mobile = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(mobile <= 0) || Truth(mobile >= 0x40000000) || !(Truth(UO.Exists(mobile))))
    {
        return null;
    }

    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject(mobile);
        if (Truth(UO.UseSkill("Anatomy")))
        {
            await Delay(1500);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-useskill-3-meditation-und-mana-beobachtung--skriptkurs"></a>
#### 3. Meditation und Mana-Beobachtung – Skriptkurs

**Parameter und Ablauf:**

- Meditation wird ohne Zweck aufgerufen. Bevor das vorherige Mana gespeichert wird, ist 2000 der Beobachtungszeitraum. Manawachstum kann andere Gründe haben; Dies ist kein Beweis für Meditation oder ein Versprechen einer festen Genesungsrate.

<a name="entry-api-uo-useskill-fähigkeiten"></a>
### Fähigkeiten

[Fähigkeiten](DE-Skill-Catalog)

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
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return null;
        }

        var before = UO.Mana();
        if (!(Truth(UO.UseSkill("Meditation"))))
        {
            UO.Print("Meditation request rejected");
            return null;
        }

        await Delay(2000);
        if (Truth(UO.Mana() > before))
        {
            UO.Print("Mana increased");
        }
        else
        {
            UO.Print("No mana increase observed yet");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-useskill-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-useskill-uouseskillskillname--uouseskillstring"></a>
#### `UO.UseSkill(skillName)` — `UO.UseSkill(String)`

**Parameter:** `skillName` (String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](DE-Runtime-Helpers-3#helper-3ebd18055033b48c).
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillCore`](DE-Runtime-Helpers-F#helper-fdd3c128357cc5f2): `UseSkillCore(skillName)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int UseSkill(string skillName)

        {

            return UseSkillCore(skillName) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usetype"></a>

[Українська](UO-Commands-31#entry-api-uo-usetype) · [Русский](RU-UO-Commands-31#entry-api-uo-usetype) · [English](EN-UO-Commands-24#entry-api-uo-usetype) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usetype) · [Français](FR-UO-Commands-26#entry-api-uo-usetype) · [Italiano](IT-UO-Commands-25#entry-api-uo-usetype) · [Español](ES-UO-Commands-25#entry-api-uo-usetype) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usetype) · [日本語](JA-UO-Commands-28#entry-api-uo-usetype) · [한국어](KO-UO-Commands-26#entry-api-uo-usetype)

<a name="entry-api-uo-usetype-uousetype"></a>
## UO.UseType

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-usetype-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.UseType(object? @type);
int UO.UseType(object? @type, object? color);
int UO.UseType(object? @type, object? color, object? container);
int UO.UseType(object? @type, object? color, object? container, object? distance);
int UO.UseType(object? @type, object? color, object? container, object? distance, object? nearest);
int UO.UseType(object? @type, object? color, object? container, object? distance, object? nearest, object? maxZ);
```

Findet ein Element des gewünschten graphic/type und wendet es an. Trinken Sie beispielsweise einen Trank aus einem Rucksack, öffnen Sie einen Rucksack in der Nähe oder verwenden Sie einen Gegenstand aus einem ausgewählten Behälter. Dieser Befehl sucht nicht nach dem Zeichen und verschiebt es auch nicht. Wenn für ein Element ein Umfang erforderlich ist, muss das Ziel separat vorbereitet werden.

<a name="entry-api-uo-usetype-parameter"></a>
### Parameter

- `type` – Grafik des Artikels: Zahl oder Hexadezimalzeichenfolge; 0x0F0C ist beispielsweise eine Art Heiltrank, 0x0E75 ist ein Rucksack. Dies ist kein serial- oder body-Zeichen. Eine negative Zahl oder 0xFFFF ermöglicht jedes type; Für eine sinnvolle Aktion ist genaues graphic besser.
- `color` – Farbton des Elements, Standard – 1 (beliebig). Jede negative Zahl oder 0xFFFF entfernt den Filter; 0 wählt den unbemalten Gegenstand. Keine Bekanntheit und nicht die Farbe des Textes.
- `container` – Standard -1: Ihr Rucksack und geladene Untercontainer. „my“ bedeutet dasselbe. „backpack“ oder das explizite serial des Containers gibt die Wurzel der rekursiven Durchquerung an. ground/"ground"/UO.Ground(), numerische 0/1 bezeichnen nur Objekte der Welt. Self ist kein Synonym für backpack; Verwenden Sie einen speziellen Rucksack. Ein unbekannter/null-Objektalias kann als Rucksack aufgelöst werden: Überprüfen Sie zunächst den übertragenen Container mit Exists.
- `distance` – Maximaler geometrischer X/Y-Bereich, nicht Pfadlänge. Das Standard- oder negative Argument ist FindDistance. 0 bedeutet dieselbe Zelle. Bei Gegenständen in einem Container berücksichtigt der Auftraggeber die Entfernung zum Eigentümer.
- `nearest` – Standard true: Wählen Sie das nächstgelegene Objekt aus, wenn es gleich ist, das kleinere serial. false: Zuerst beim Durchlaufen ohne Sortieren gefunden. Nicht die Anzahl der Artikel oder der Laufmodus.
- `maxZ` – Maximaler absoluter Unterschied zwischen der Welthöhe Z und dem Zeichen. Das Standard- oder negative Argument ist FindVertical. 0 erfordert das gleiche Z. Für den Gegenstand im Beutel wird die Höhe des äußeren Behälters auf dem Boden oder der Charakter des Besitzers verwendet; Interne Gump-Koordinaten gelten nicht als Weltkoordinaten. Hierbei handelt es sich um einen Höhenfilter, nicht um eine Überprüfung der Gehbarkeit oder Sichtlinie.

<a name="entry-api-uo-usetype-rückgabewert"></a>
### Rückgabewert

int - serial des Artikels, für den UseObject aufgerufen wird; 0, wenn es keine Übereinstimmungen gibt. Sogar die Registrierung mit ReturnKind object? gibt tatsächlich eine Zahl zurück. Dabei handelt es sich nicht um true/false oder eine Nutzungsbestätigung durch den Server: Prüfen Sie used != 0 statt used == true. Damit der Effekt erfolgreich ist, ist eine separate Prüfung auf Status, Inhalt oder Protokoll erforderlich.

<a name="entry-api-uo-usetype-verhalten"></a>
### Verhalten

- Von 1 bis 6 Argumenten. Um den Bereich festzulegen, geben Sie auch Farbe und Behälter an. Um maxZ anzugeben, füllen Sie alle sechs Positionen aus. Array type, Maske über | und zusätzliche Ziele werden von diesem Befehl nicht akzeptiert.
- Reguläre Formen mit int/string und erweiterte Formen verwenden CompactUseType: nur Elemente, Ignore, Abstand und Höhe; Container werden rekursiv über bereits geladene Inhalte durchlaufen. Der Ladebehälter öffnet sich nicht automatisch. FindItem/FindCount/GetFoundItems werden von diesem Zweig nicht aktualisiert.
- Die Höhe gemeinsam genutzter Eigentümer und Container wird einmal pro Aufruf berechnet, um eine Wiederholung des Durchlaufs für jeden Stapel zu vermeiden. Eine kreisförmige oder zu tiefe Containerkette (128-Links ohne gefundene Wurzel) wird nicht als Höhenübereinstimmung verwendet.
- Behielt eine gemeinsame kompatible Registrierung von zwei object? bei: Es leitet einen Anruf an Bridge.UseType weiter, indem es FindType über den Rucksack verwendet, Find* aktualisiert und das erste Ergebnis auswählt. Für eine vorhersehbare kompakte Form verwenden Sie int/string anstelle impliziter Konvertierungen ungeeigneter Werttypen.
- UseObject sendet eine Zauberaktion, aber der Befehl wartet nicht auf Ziel, Heilung, Trinken, Öffnen eines Fensters oder Serverausfall. Der Suchbereich erweitert nicht den vom Server zugelassenen Nutzungsbereich.
- Wenn es keine Übereinstimmung gibt, druckt das kompakte Formular die Nachricht und gibt 0 zurück. Liegt kein Charakter/Verbindung vor, ist das Ergebnis nicht als Handlungserlaubnis zu werten. Für präzises ID verwenden Sie [UO.UseObject](DE-UO-Commands-25#entry-api-uo-useobject).

<a name="entry-api-uo-usetype-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-usetype-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.UseType(0x0F0C);
UO.Print("UseType: " + Convert.ToString(result));
```

<a name="entry-api-uo-usetype-1-einen-heiltrank-aus-einem-rucksack-anwenden--direktes-skript"></a>
#### 1. Einen Heiltrank aus einem Rucksack anwenden – direktes Skript

**Parameter und Ablauf:**

- 0x0F0C ist ein Beispiel für einen Standard-Heiltrank. Der Server lehnt die Aktion möglicherweise aufgrund des Charakterzustands, der Latenz oder seiner eigenen Regeln ab. Farbe und Bereich werden nicht separat angegeben: Es gelten die Standardwerte.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
{
    return null;
}
var used = UO.UseType(0x0F0C);
if (Truth(used == 0))
{
    UO.Print("No matching healing potion in the loaded backpack");
}
else
{
    UO.Print("Potion use requested; check health and the game message");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usetype-2-den-nächstgelegenen-rucksack-auf-dem-boden-innerhalb-von-zwei-zellen-öffnen--skriptfunktion"></a>
#### 2. Den nächstgelegenen Rucksack auf dem Boden innerhalb von zwei Zellen öffnen – Skriptfunktion

**Parameter und Ablauf:**

- 0x0E75 – type eines Rucksacks, -1 – beliebige hue, ground – Objekte der Welt. 2 – Zellen X/Y, true – am nächsten, 4 – Differenz Z. Rücksendetasche – ID. Der Zugriff auf Inhalte wird vom Server bestimmt; Das Team holt den Rucksack nicht ab.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.UseType(0x0E75, -1, "ground", 2, true, 4);
    if (Truth(bag != 0))
    {
        UO.AddObject("nearby_bag", bag);
    }
    else
    {
        UO.Print("No suitable ground backpack within the selected bounds");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-usetype-3-verwenden-sie-einen-artikel-aus-einer-vorab-ausgewählten-container-szenarioklasse"></a>
#### 3. Verwenden Sie einen Artikel aus einer vorab ausgewählten Container-Szenarioklasse

**Parameter und Ablauf:**

- itemType – graphic Dinge, Quelle – separater serial Container. Der Helfer gibt serial/0 zurück, genau wie UseType. Sogar ein gefundener Gegenstand kann vom Server daran gehindert werden, aus einem anderen oder einem entfernten Container verwendet zu werden.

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
        var source = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return null;
        }

        UO.AddObject("supply", source);
        var used = UseFromNamedSupply(0x0F0C);
        if (Truth(used == 0))
        {
            UO.Print("Supply item was not found with these filters");
        }

        return null;
    }

    dynamic UseFromNamedSupply(dynamic itemType)
    {
        var source = Asc(UO.GetSerial("supply"), 0);
        if (Truth(source == 0) || !(Truth(UO.Exists(source))))
        {
            return 0;
        }

        return UO.UseType(itemType, 0, source, 2, false, 16);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usetype-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-usetype-uousetypetype--uousetypeinteger"></a>
#### `UO.UseType(type)` — `UO.UseType(Integer)`

**Parameter:** `type` (Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](DE-Runtime-Helpers-D#helper-d554c24c718b2f64).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](DE-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(type, -1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type) => UseType(type, -1);
```

<a name="entry-api-uo-usetype-uousetypetype--uousetypestring"></a>
#### `UO.UseType(type)` — `UO.UseType(String)`

**Parameter:** `type` (Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](DE-Runtime-Helpers-C#helper-cad298ba9bb0c0ae).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](DE-Runtime-Helpers-D#helper-d554c24c718b2f64): `UseType(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type) => UseType(ResolveType(type));
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypeanyany"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Any,Any)`

**Parameter:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Ergebnis:** `int` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-8#helper-810b98a09b752bc9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseType`](DE-Runtime-Helpers-4#helper-4cef1158a04f6ad1): `bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "usetype": return new InjectionValue(bridge.UseType(ResolveType(arguments[0]), arguments.Length > 1 ? Arg(1) : -1));
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypeintegerinteger"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Integer,Integer)`

**Parameter:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](DE-Runtime-Helpers-6#helper-6a4068436c7d1372).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](DE-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(new[] { new InjectionValue(type), new InjectionValue(color) })`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, int color) => CompactUseType(new[]

        {

            new InjectionValue(type),

            new InjectionValue(color)

        });
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypeintegerstring"></a>
#### `UO.UseType(type, color)` — `UO.UseType(Integer,String)`

**Parameter:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](DE-Runtime-Helpers-F#helper-f2568455b9f36ecf).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](DE-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(type, NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int UseType(int type, string color) => UseType(type, NumberConversions.ToInt(color));
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypestringinteger"></a>
#### `UO.UseType(type, color)` — `UO.UseType(String,Integer)`

**Parameter:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](DE-Runtime-Helpers-4#helper-4664712bde2ea54b).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](DE-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(ResolveType(type), color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, int color) => UseType(ResolveType(type), color);
```

<a name="entry-api-uo-usetype-uousetypetype-color--uousetypestringstring"></a>
#### `UO.UseType(type, color)` — `UO.UseType(String,String)`

**Parameter:** `type` (Any/Integer/String), `color` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](DE-Runtime-Helpers-8#helper-8a0726e6499cc3df).
- [`InjectionScript.Runtime.InjectionApiUO.UseType`](DE-Runtime-Helpers-6#helper-6a4068436c7d1372): `UseType(ResolveType(type), NumberConversions.ToInt(color))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int UseType(string type, string color) => UseType(ResolveType(type), NumberConversions.ToInt(color));
```

<a name="entry-api-uo-usetype-uousetypetype-color-container--uousetypeanyanyany"></a>
#### `UO.UseType(type, color, container)` — `UO.UseType(Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](DE-Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](DE-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="entry-api-uo-usetype-uousetypetype-color-container-distance--uousetypeanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance)` — `UO.UseType(Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](DE-Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](DE-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="entry-api-uo-usetype-uousetypetype-color-container-distance-nearest--uousetypeanyanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance, nearest)` — `UO.UseType(Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `nearest` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](DE-Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](DE-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<a name="entry-api-uo-usetype-uousetypetype-color-container-distance-nearest-maxz--uousetypeanyanyanyanyanyany"></a>
#### `UO.UseType(type, color, container, distance, nearest, maxZ)` — `UO.UseType(Any,Any,Any,Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any), `distance` (Any), `nearest` (Any), `maxZ` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [UseType]`](DE-Runtime-Helpers-E#helper-ebea2d5b757b78bc).
- [`InjectionScript.Runtime.InjectionApiUO.CompactUseType`](DE-Runtime-Helpers-F#helper-fe13ff5d3dc984d4): `CompactUseType(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactUseType(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-usevirtue"></a>

[Українська](UO-Commands-31#entry-api-uo-usevirtue) · [Русский](RU-UO-Commands-31#entry-api-uo-usevirtue) · [English](EN-UO-Commands-24#entry-api-uo-usevirtue) · [Deutsch](DE-UO-Commands-25#entry-api-uo-usevirtue) · [Français](FR-UO-Commands-26#entry-api-uo-usevirtue) · [Italiano](IT-UO-Commands-25#entry-api-uo-usevirtue) · [Español](ES-UO-Commands-25#entry-api-uo-usevirtue) · [繁體中文](ZH-TW-UO-Commands-23#entry-api-uo-usevirtue) · [日本語](JA-UO-Commands-28#entry-api-uo-usevirtue) · [한국어](KO-UO-Commands-26#entry-api-uo-usevirtue)

<a name="entry-api-uo-usevirtue-uousevirtue"></a>
## UO.UseVirtue

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-usevirtue-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.UseVirtue(object? virtueName);
```

Fordert die Anwendung der Tugend.

<a name="entry-api-uo-usevirtue-parameter"></a>
### Parameter

- `virtueName` – Name Ehre/Opfer/Tapferkeit/Mitgefühl/Ehrlichkeit/Demut/Gerechtigkeit/Spiritualität ohne Berücksichtigung der Groß-/Kleinschreibung, ohne Leerzeichen, oder double-Text ID 1..8.

<a name="entry-api-uo-usevirtue-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – gültig ID 1..8 gesendet über Send_InvokeVirtueRequest; 0 – unbekannter Name/ungültiger ID. Dies ist keine Bestätigung des Servereffekts.

<a name="entry-api-uo-usevirtue-verhalten"></a>
### Verhalten

- Die Namen entsprechen ID: Ehre=1, Opfer=2, Tapferkeit=3, Mitgefühl=4, Ehrlichkeit=5, Demut=6, Gerechtigkeit=7, Spiritualität=8. Die numerische Analyse dieser Funktion verwendet int.TryParse, keine 0x-Konvertierung.
- Das Team selbst legt kein Folgeziel fest und prüft auch nicht die Tugendpunkte/Verfügbarkeit; Dies wird vom Server bestimmt.

<a name="entry-api-uo-usevirtue-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-usevirtue-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.UseVirtue("Honor");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-usevirtue-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert die Anwendung der Tugend.

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

<a name="entry-api-uo-usevirtue-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Die Namen entsprechen ID: Ehre=1, Opfer=2, Tapferkeit=3, Mitgefühl=4, Ehrlichkeit=5, Demut=6, Gerechtigkeit=7, Spiritualität=8. Die numerische Analyse dieser Funktion verwendet int.TryParse, keine 0x-Konvertierung.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.UseVirtue("1"));
    return null;
}
```

<a name="entry-api-uo-usevirtue-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Das Team selbst legt kein Folgeziel fest und prüft auch nicht die Tugendpunkte/Verfügbarkeit; Dies wird vom Server bestimmt.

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
        var accepted = UO.UseVirtue("Honor");
        if (Truth(accepted))
        {
            UO.Print("Virtue request sent");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-usevirtue-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-usevirtue-uousevirtuevirtuename--uousevirtueany"></a>
#### `UO.UseVirtue(virtueName)` — `UO.UseVirtue(Any)`

**Parameter:** `virtueName` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-4b1bdd32ce5382e1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`](DE-Runtime-Helpers-F#helper-fc4696da57854248): `bridge.UseVirtue(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "usevirtue": return new InjectionValue(bridge.UseVirtue(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


