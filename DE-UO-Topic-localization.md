[Українська](UO-Topic-localization) · [Русский](RU-UO-Topic-localization) · [English](EN-UO-Topic-localization) · [Deutsch](DE-UO-Topic-localization) · [Français](FR-UO-Topic-localization) · [Italiano](IT-UO-Topic-localization) · [Español](ES-UO-Topic-localization) · [繁體中文](ZH-TW-UO-Topic-localization) · [日本語](JA-UO-Topic-localization) · [한국어](KO-UO-Topic-localization)

# Lokalisierung

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Abrufen lokalisierter Cliloc-Text- und Codierungsinformationen. Die Befehlsnamen API werden beim Wechsel der Sprache nicht übersetzt.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Cliloc | [UO.GetCliloc](DE-UO-Topic-localization#uogetcliloc-1) |
| Cliloc by ID | [UO.GetClilocByID](DE-UO-Topic-localization#uogetclilocbyid-1) |
| Codepage | [UO.GetUserCodepage](DE-UO-Topic-localization#uogetusercodepage) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Lokalisierung

[UO.GetCliloc](DE-UO-Topic-localization#uogetcliloc-1) · [UO.GetClilocByID](DE-UO-Topic-localization#uogetclilocbyid-1) · [UO.GetUserCodepage](DE-UO-Topic-localization#uogetusercodepage)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.GetCliloc

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-localization#uogetcliloc-1)

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetClilocByID

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-localization#uogetclilocbyid-1)

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

## Vollständige Befehlsreferenz

---

<a name="uo-getcliloc"></a>
## UO.GetCliloc

[Українська](UO-Topic-localization#uogetcliloc-1) · [Русский](RU-UO-Topic-localization#uogetcliloc-1) · [English](EN-UO-Topic-localization#uogetcliloc-1) · [Deutsch](DE-UO-Topic-localization#uogetcliloc-1) · [Français](FR-UO-Topic-localization#uogetcliloc-1) · [Italiano](IT-UO-Topic-localization#uogetcliloc-1) · [Español](ES-UO-Topic-localization#uogetcliloc-1) · [繁體中文](ZH-TW-UO-Topic-localization#uogetcliloc-1) · [日本語](JA-UO-Topic-localization#uogetcliloc-1) · [한국어](KO-UO-Topic-localization#uogetcliloc-1)

<a name="uo-getcliloc-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetCliloc(object? objID);
```

Liest den fertigen Objekteigenschaftentext aus OPL. GetTooltip und GetCliloc sind Synonyme.

<a name="uo-getcliloc-parameter"></a>
### Parameter

- `objID` – Erforderliches serial/ID-Objekt, nicht type und nicht cliloc. Akzeptiert int, Dezimal-/Hex-Zeichenfolge, self, backpack, lasttarget, finditem oder den Namen AddObject. 0 bedeutet kein Objekt.

<a name="uo-getcliloc-rückgabewert"></a>
### Rückgabewert

string – der Name und der Text der Eigenschaften, getrennt durch eine neue Zeile, oder nur der nicht leere Teil. Leerer String, wenn ObjID=0 oder wenn Eigenschaften nicht empfangen werden. Dies ist ein vorgefertigter Text; Numerisch ID cliloc und Parameter werden von GetTooltipRec zurückgegeben.

<a name="uo-getcliloc-verhalten"></a>
### Verhalten

- Wenn der Eintrag bereits in OPL vorhanden ist, wird sein Text sofort zurückgegeben. Wenn kein Eintrag vorhanden ist, wird eine Eigenschaftsanforderung gesendet und eine Antwort wird bis zu 200 ms mit einer Überprüfung alle 10 ms erwartet. Eine Pause garantiert keine Antwort.
- Wir benötigen ein zugängliches Objekt und Unterstützung für Eigenschaften durch den Server. Ein leeres Ergebnis ist kein Beweis dafür, dass das Objekt nicht existiert: Verwenden Sie Exists separat.
- Der Text kann Server-Markup enthalten. Analysieren Sie numerische Eigenschaften nicht nach Zeilenposition. Verwenden Sie dazu GetTooltipRec.

<a name="uo-getcliloc-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getcliloc-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetCliloc("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getcliloc-1-eigenschaften-eines-gegenstands-in-einem-rucksack--direktes-skript"></a>
#### 1. Eigenschaften eines Gegenstands in einem Rucksack – direktes Skript

**Parameter und Ablauf:**

- FindType: Gold 0x0EED, beliebig hue=-1, direkter Inhalt backpack. ObjID=Artikel – gefunden serial.
- Das Getter-Ergebnis ist Text, nicht die Goldmenge. Für die Menge verwenden Sie FindCount(item).

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetCliloc(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcliloc-2-keine-antwort-verarbeiten--skriptfunktion"></a>
#### 2. Keine Antwort verarbeiten – Skriptfunktion

**Parameter und Ablauf:**

- ObjID=lasttarget muss auf das gewünschte Objekt zeigen.
- Eine leere Zeichenfolge wird separat verarbeitet; Es ist nicht erforderlich, die Anfrage automatisch in einer Endlosschleife zu wiederholen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.GetCliloc("lasttarget");
    if (Truth(text == ""))
    {
        UO.Print("No properties received");
    }
    else
    {
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcliloc-3-text-bis-zur-nächsten-aktion-speichern--skriptklasse"></a>
#### 3. Text bis zur nächsten Aktion speichern – Skriptklasse

**Parameter und Ablauf:**

- „id“ und „saveed“ sind separate Variablen: das eindeutige ID des Objekts und eine Momentaufnahme seines Textes.
- Die gespeicherten Werte ändern sich nicht automatisch, wenn sich die Eigenschaften auf dem Server später ändern.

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
        var id = UO.GetSerial("lasttarget");
        var saved = UO.GetCliloc(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcliloc-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getcliloc-uogetclilocobjid--uogetclilocany"></a>
#### `UO.GetCliloc(objID)` — `UO.GetCliloc(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-c73e33b424a5fa35).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](DE-Runtime-Helpers-A#helper-a6274cedb9841759): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getclilocbyid"></a>
## UO.GetClilocByID

[Українська](UO-Topic-localization#uogetclilocbyid-1) · [Русский](RU-UO-Topic-localization#uogetclilocbyid-1) · [English](EN-UO-Topic-localization#uogetclilocbyid-1) · [Deutsch](DE-UO-Topic-localization#uogetclilocbyid-1) · [Français](FR-UO-Topic-localization#uogetclilocbyid-1) · [Italiano](IT-UO-Topic-localization#uogetclilocbyid-1) · [Español](ES-UO-Topic-localization#uogetclilocbyid-1) · [繁體中文](ZH-TW-UO-Topic-localization#uogetclilocbyid-1) · [日本語](JA-UO-Topic-localization#uogetclilocbyid-1) · [한국어](KO-UO-Topic-localization#uogetclilocbyid-1)

<a name="uo-getclilocbyid-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetClilocByID(object? clilocID, object? @params);
```

Übersetzt die Cliloc-Vorlage aus Spieldateien und ersetzt die übergebenen Parameter.

<a name="uo-getclilocbyid-parameter"></a>
### Parameter

- `clilocID` – Obligatorisch int – ID einer lokalisierten Nachricht, nicht serial eines Objekts und nicht graphic. Zum Beispiel die Zahl aus Zeile[0] des Ergebnisses GetTooltipRec.
- `params` – Obligatorisches Array<string> von Ersetzungen in der Reihenfolge ~1_...~, ~2_...~. Ein Skalarwert ist zulässig: Er wird zu einem Array aus einer Zeichenfolge. Für eine Vorlage ohne Parameter können Sie eine leere Zeichenfolge übergeben. Das Element #number verweist auf einen anderen Cliloc. Elemente werden in Strings umgewandelt; Es ist vorzuziehen, Zeichenfolgen explizit zu übergeben.

<a name="uo-getclilocbyid-rückgabewert"></a>
### Rückgabewert

string – übersetzte Vorlage mit Ersetzungen aus Params. Wenn kein Cliloc-Loader vorhanden ist, wird eine leere Zeichenfolge zurückgegeben. Wenn ID unbekannt ist, gibt das geladene ClilocLoader den Diagnosetext MegaCliloc: fehlt mit dieser Nummer und ersetzten Parametern zurück. Gibt kein Cliloc ID oder ein Erfolgszeichen zurück.

<a name="uo-getclilocbyid-verhalten"></a>
### Verhalten

- Für Objekteigenschaften zuerst GetTooltipRec(ObjID): Nachrichtennummer und Objekt sind unterschiedlich ID. Für vorgefertigten Text aller Eigenschaften verwenden Sie GetTooltip(ObjID).

<a name="uo-getclilocbyid-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getclilocbyid-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetClilocByID(1042971, "");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getclilocbyid-1-vorlage-ohne-platzhalter--direktes-skript"></a>
#### 1. Vorlage ohne Platzhalter – direktes Skript

**Parameter und Ablauf:**

- ClilocID=1042971 – Beispielnummer; Ersetzen Sie es durch das, was Sie benötigen. Params ist eine leere Zeichenfolge, die als einzelner leerer Wert übergeben wird.
- Bei einem Muster ohne Platzhaltermarkierungen ändert ein leerer Parameter den Text nicht. Wenn die Vorlage Daten erwartet, übergeben Sie ein Array wie im folgenden Beispiel.

```csharp
var text = UO.GetClilocByID(1042971, "");
UO.Print(text);
```

<a name="uo-getclilocbyid-2-übergeben-sie-zwei-werte--skriptfunktion"></a>
#### 2. Übergeben Sie zwei Werte – Skriptfunktion

**Parameter und Ablauf:**

- ClilocID=1042971 ist ein Beispiel für eine Vorlage. args[0] und args[1] belegen die Positionen des ersten und zweiten Parameters.
- Die Indexvariablendeklaration[1] erstellt zwei Elemente: 0 bis 1. Verwenden Sie die Vorlage ID, die entsprechende Parameter erwartet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] args = new dynamic[checked((int)(1) + 1)];
    args[0] = "iron";
    args[1] = "ingot";
    UO.Print(UO.GetClilocByID(1042971, args));
    return null;
}
```

<a name="uo-getclilocbyid-3-übersetzen-sie-die-erste-immobilieneigenschaft--skriptklasse"></a>
#### 3. Übersetzen Sie die erste Immobilieneigenschaft – Skriptklasse

**Parameter und Ablauf:**

- Das erste Argument sind clilocID-Eigenschaften; Das zweite ist das vorgefertigte Params-Array.
- Es wird geprüft, ob mindestens ein Datensatz vorhanden ist. Alle Parameter werden vom Server empfangen und zusammen mit ihrem ID übertragen.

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
        var rows = UO.GetTooltipRec("lasttarget");
        if (Truth(ArrayLength(rows) > 0))
        {
            var row = rows[0];
            UO.Print(UO.GetClilocByID(row[0], row[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getclilocbyid-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getclilocbyid-uogetclilocbyidclilocid-params--uogetclilocbyidanyany"></a>
#### `UO.GetClilocByID(clilocID, params)` — `UO.GetClilocByID(Any,Any)`

**Parameter:** `clilocID` (Any), `params` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#helper-95f80075846420fe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetClilocById`](DE-Runtime-Helpers-D#helper-d453afc01b0c4f48): `bridge.GetClilocById(Arg(0), StringArrayArg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StringArrayArg`](DE-Runtime-Helpers-F#helper-f89f9eff6553a20c): `StringArrayArg(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getclilocbyid":

                    return new InjectionValue(bridge.GetClilocById(Arg(0), StringArrayArg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getusercodepage"></a>
## UO.GetUserCodepage

[Українська](UO-Topic-localization#uogetusercodepage) · [Русский](RU-UO-Topic-localization#uogetusercodepage) · [English](EN-UO-Topic-localization#uogetusercodepage) · [Deutsch](DE-UO-Topic-localization#uogetusercodepage) · [Français](FR-UO-Topic-localization#uogetusercodepage) · [Italiano](IT-UO-Topic-localization#uogetusercodepage) · [Español](ES-UO-Topic-localization#uogetusercodepage) · [繁體中文](ZH-TW-UO-Topic-localization#uogetusercodepage) · [日本語](JA-UO-Topic-localization#uogetusercodepage) · [한국어](KO-UO-Topic-localization#uogetusercodepage)

<a name="uo-getusercodepage-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetUserCodepage();
```

Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen.

<a name="uo-getusercodepage-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getusercodepage-rückgabewert"></a>
### Rückgabewert

int – Encoding.Default.CodePage des aktuellen Prozesses. Dies ist die Kodierung .NET, nicht die ausgewählte Sprachkodierung UO.

<a name="uo-getusercodepage-verhalten"></a>
### Verhalten

- Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen. Der Wert hängt von der Umgebung ab.NET; Es kann nicht als garantiertes Windows ANSI angesehen werden.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

<a name="uo-getusercodepage-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getusercodepage-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetUserCodepage();
UO.Print("GetUserCodepage: " + Convert.ToString(result));
```

<a name="uo-getusercodepage-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen.

```csharp
UO.Print(UO.GetUserCodepage());
```

<a name="uo-getusercodepage-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen. Der Wert hängt von der Umgebung ab.NET; Es kann nicht als garantiertes Windows ANSI angesehen werden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var codepage = UO.GetUserCodepage();
    if (Truth(codepage == 65001))
    {
        UO.Print("UTF-8");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getusercodepage-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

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
        var before = UO.GetUserCodepage();
        UO.Wait(500);
        var after = UO.GetUserCodepage();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getusercodepage-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getusercodepage-uogetusercodepage--uogetusercodepage"></a>
#### `UO.GetUserCodepage()` — `UO.GetUserCodepage()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserCodepage`](DE-Runtime-Helpers-5#helper-5ad8f0934b2d1581).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetUserCodepage() => Encoding.Default.CodePage;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
