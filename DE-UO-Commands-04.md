# UO-Befehle 4

<a name="entry-api-uo-click"></a>

[Українська](UO-Commands-04#entry-api-uo-click) · [Русский](RU-UO-Commands-04#entry-api-uo-click) · [English](EN-UO-Commands-03#entry-api-uo-click) · [Deutsch](DE-UO-Commands-04#entry-api-uo-click) · [Français](FR-UO-Commands-04#entry-api-uo-click) · [Italiano](IT-UO-Commands-04#entry-api-uo-click) · [Español](ES-UO-Commands-04#entry-api-uo-click) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-click) · [日本語](JA-UO-Commands-04#entry-api-uo-click) · [한국어](KO-UO-Commands-04#entry-api-uo-click)

<a name="entry-api-uo-click-uoclick"></a>
## UO.Click

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-click-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Click(object? name);
```

Sendet einen einzelnen Klick auf ein Objekt über GameActions.SingleClick.

<a name="entry-api-uo-click-parameter"></a>
### Parameter

- `name` – Seriennummer des Objekts oder unterstützter Name von self/backpack/lasttarget/saved object; Numerische Zeichenfolgen und 0x-Zeichenfolgen werden zur Laufzeit aufgelöst.

<a name="entry-api-uo-click-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-click-verhalten"></a>
### Verhalten

- Click löst die Verbindung durch ObjectChecked auf. ClickOnObject verwendet zunächst Arg für serial und ruft Click(int) auf. Hierbei handelt es sich um eine Bitte um die Unterschrift/Informationen des Artikels, nicht um DoubleClick oder die Verwendung des Artikels. Die Serverantwort kommt asynchron.

<a name="entry-api-uo-click-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-click-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Click");
UO.Click("self");
```

<a name="entry-api-uo-click-1-klicken-sie-auf-zeichen--direktes-skript"></a>
#### 1. Klicken Sie auf Zeichen – direktes Skript

**Parameter und Ablauf:**

- Ein einzelner Klick wird an self gesendet.

```csharp
UO.Click("self");
```

<a name="entry-api-uo-click-2-klicken-sie-auf-das-letzte-ziel--skriptfunktion"></a>
#### 2. Klicken Sie auf das letzte Ziel – Skriptfunktion

**Parameter und Ablauf:**

- Vor dem Senden wird die lokale Existenz des Ziels überprüft.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.Click(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-click-3-sie-klicken-auf-den-rucksack--skriptklasse"></a>
#### 3. Sie klicken auf den Rucksack – Skriptklasse

**Parameter und Ablauf:**

- Ein einzelner Klick auf einen Rucksack öffnet ihn nicht wie ein Doppelklick.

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.Click(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-click-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-click-uoclickname--uoclickany"></a>
#### `UO.Click(name)` — `UO.Click(Any)`

**Parameter:** `name` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Click`](DE-Runtime-Helpers-4#helper-49dc839cfccb5dba).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](DE-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(name, id => Click(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.Click`](DE-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Click(InjectionValue name) => ObjectChecked(name, id => Click(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clickonobject"></a>

[Українська](UO-Commands-04#entry-api-uo-clickonobject) · [Русский](RU-UO-Commands-04#entry-api-uo-clickonobject) · [English](EN-UO-Commands-03#entry-api-uo-clickonobject) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clickonobject) · [Français](FR-UO-Commands-04#entry-api-uo-clickonobject) · [Italiano](IT-UO-Commands-04#entry-api-uo-clickonobject) · [Español](ES-UO-Commands-04#entry-api-uo-clickonobject) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clickonobject) · [日本語](JA-UO-Commands-04#entry-api-uo-clickonobject) · [한국어](KO-UO-Commands-04#entry-api-uo-clickonobject)

<a name="entry-api-uo-clickonobject-uoclickonobject"></a>
## UO.ClickOnObject

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-clickonobject-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClickOnObject(object? objID);
```

Sendet einen einzelnen Klick auf ein Objekt über GameActions.SingleClick.

<a name="entry-api-uo-clickonobject-parameter"></a>
### Parameter

- `objID` – Seriennummer des Objekts oder unterstützter Name von self/backpack/lasttarget/saved object; Numerische Zeichenfolgen und 0x-Zeichenfolgen werden zur Laufzeit aufgelöst.

<a name="entry-api-uo-clickonobject-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-clickonobject-verhalten"></a>
### Verhalten

- Click löst die Verbindung durch ObjectChecked auf. ClickOnObject verwendet zunächst Arg für serial und ruft Click(int) auf. Hierbei handelt es sich um eine Bitte um die Unterschrift/Informationen des Artikels, nicht um DoubleClick oder die Verwendung des Artikels. Die Serverantwort kommt asynchron.

<a name="entry-api-uo-clickonobject-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-clickonobject-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClickOnObject");
UO.ClickOnObject("self");
```

<a name="entry-api-uo-clickonobject-1-klicken-sie-auf-zeichen--direktes-skript"></a>
#### 1. Klicken Sie auf Zeichen – direktes Skript

**Parameter und Ablauf:**

- Ein einzelner Klick wird an self gesendet.

```csharp
UO.ClickOnObject("self");
```

<a name="entry-api-uo-clickonobject-2-klicken-sie-auf-das-letzte-ziel--skriptfunktion"></a>
#### 2. Klicken Sie auf das letzte Ziel – Skriptfunktion

**Parameter und Ablauf:**

- Vor dem Senden wird die lokale Existenz des Ziels überprüft.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClickOnObject(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clickonobject-3-sie-klicken-auf-den-rucksack--skriptklasse"></a>
#### 3. Sie klicken auf den Rucksack – Skriptklasse

**Parameter und Ablauf:**

- Ein einzelner Klick auf einen Rucksack öffnet ihn nicht wie ein Doppelklick.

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.ClickOnObject(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clickonobject-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-clickonobject-uoclickonobjectobjid--uoclickonobjectany"></a>
#### `UO.ClickOnObject(objID)` — `UO.ClickOnObject(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-e06e1aab57c89ed6).
- [`InjectionScript.Runtime.InjectionApiUO.Click`](DE-Runtime-Helpers-C#helper-c3c0e744ec0ddecc): `Click(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clickonobject": Click(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clienthide"></a>

[Українська](UO-Commands-04#entry-api-uo-clienthide) · [Русский](RU-UO-Commands-04#entry-api-uo-clienthide) · [English](EN-UO-Commands-03#entry-api-uo-clienthide) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clienthide) · [Français](FR-UO-Commands-04#entry-api-uo-clienthide) · [Italiano](IT-UO-Commands-04#entry-api-uo-clienthide) · [Español](ES-UO-Commands-04#entry-api-uo-clienthide) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clienthide) · [日本語](JA-UO-Commands-04#entry-api-uo-clienthide) · [한국어](KO-UO-Commands-04#entry-api-uo-clienthide)

<a name="entry-api-uo-clienthide-uoclienthide"></a>
## UO.ClientHide

Hide blendet geladene Objekte lokal aus, ohne Hiding zu verwenden. Resend/Resync hebt dieses Ausblenden auf und stellt den vorherigen Zeichenstatus wieder her, auch nach mehrfachem Hide. Objektdaten und das serverseitige Hidden bleiben unverändert.


[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-clienthide-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ClientHide(object? objID);
```

Versteckt serial einen geladenen Gegenstand oder einen anderen Charakter nur in der ClassicUO-Anzeige, einschließlich Containern, Papierpuppen und ausgerüsteten Gegenständen.

<a name="entry-api-uo-clienthide-parameter"></a>
### Parameter

- `objID` – Seriennummer des spezifischen geladenen Objekts: int oder Hexadezimal-/Dezimalzeichenfolge. Dies ist nicht graphic/type. Für einen gespeicherten Namen verwenden Sie GetSerial(Name). Der Parameter ist erforderlich; der Anblick erscheint nicht.

<a name="entry-api-uo-clienthide-rückgabewert"></a>
### Rückgabewert

int 1 nach der Übertragung des Bridge-Befehls. Das historische Ergebnis bestätigt nicht das Vorhandensein des Objekts: Selbst für ein unbekanntes serial oder self gibt die Brücke einen Fehler aus und die Laufzeit gibt 1 zurück. Verwenden Sie diesen Wert nicht als Test für das erfolgreiche Ausblenden. Die Kompatibilitätsmetadaten zeigen object?.

<a name="entry-api-uo-clienthide-verhalten"></a>
### Verhalten

- Es ist genau ein Argument erforderlich. Um mit der Maus auszuwählen, verwenden Sie UO.Hide().
- Hide(serial) wirkt sofort auf ein bekanntes geladenes Objekt. Übergeben Sie serial eines bestimmten Stapels/Gegenstands anstelle von graphic/type. Der ausgewählte Stapel wird unabhängig von der Menge vollständig ausgeblendet.
- Der Artikel bleibt im Container: Menge, Eigentümer, Inhalt und Serverstatus ändern sich nicht. FindType/GetContent kann es immer noch finden. Beim Verstecken handelt es sich nicht um einen Suchfilter, eine Übertragung, ein Löschen, eine Fähigkeit zum Verstecken oder eine serverseitige Unsichtbarkeit.
- Der normale Container, das Handelsfenster und das Beutegitter zeichnen den versteckten Gegenstand nicht und akzeptieren keine Klicks/Ziehungen darauf. Das Flag bleibt bestehen, wenn das Fenster neu erstellt und erneut geöffnet wird, während dasselbe geladene Objekt verwendet wird.
- Der ausgerüstete Gegenstand verschwindet von der Paperdoll, vom kleinen Slot und vom Charakterbild. Es bleibt ausgerüstet: Die Ebene, die Panzerung und der Status auf dem Server ändern sich nicht. Das versteckte Gewand überlappt nicht mehr die Unterwäsche. Das Charakterbild im Manager wird mit demselben Flag aktualisiert; Die Liste der tatsächlichen Geräte bleibt verfügbar.
- Hide verbirgt seinen eigenen Charakter, sein Land und seine Statik nicht. Das nicht vorhandene serial gibt eine Nachricht. Durch das Ausblenden der Tasche selbst wird weder das bereits geöffnete Inhaltsfenster geschlossen, noch werden automatisch alle darin enthaltenen Artikel ausgeblendet.
- Im aktuellen API gibt es keinen separaten Befehl zum Einblenden. Das Ausblenden gehört zur geladenen Objektinstanz: Wenn Sie sie aus der Client-Welt entfernen und erneut laden (z. B. beim erneuten Verbinden), wird das Flag zurückgesetzt. Das einfache Schließen/Öffnen einer Truhe ist keine garantierte Möglichkeit, einen Artikel zurückzugeben.

<a name="entry-api-uo-clienthide-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-clienthide-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ClientHide(0x40001234);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clienthide-1-element-durch-bekanntes-id-ausblenden--direktes-skript"></a>
#### 1. Element durch bekanntes ID ausblenden – direktes Skript

**Parameter und Ablauf:**

- ObjID ist ein bestimmtes Element, nicht sein type. Es verschwindet von der Anzeige und verbleibt in seinem Behälter.

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienthide-2-gefundenen-stapel-ausblenden--skriptfunktion"></a>
#### 2. Gefundenen Stapel ausblenden – Skriptfunktion

**Parameter und Ablauf:**

- FindType sucht nach graphic 0x0EED einer beliebigen Farbe in backpack. Das zurückgegebene serial wird an ClientHide übertragen; Der gesamte Stapel ist vollständig ausgeblendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienthide-3-benanntes-objekt-verwenden--skriptklasse"></a>
#### 3. Benanntes Objekt verwenden – Skriptklasse

**Parameter und Ablauf:**

- GetSerial löst den zuvor gespeicherten Dekorationsnamen auf. Der Artikel muss zunächst geladen werden, beispielsweise durch Öffnen seines Behälters.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clienthide-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-clienthide-uoclienthideobjid--uoclienthideany"></a>
#### `UO.ClientHide(objID)` — `UO.ClientHide(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-7c38c5d10758ead5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](DE-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientinfo"></a>

[Українська](UO-Commands-04#entry-api-uo-clientinfo) · [Русский](RU-UO-Commands-04#entry-api-uo-clientinfo) · [English](EN-UO-Commands-03#entry-api-uo-clientinfo) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientinfo) · [Français](FR-UO-Commands-04#entry-api-uo-clientinfo) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientinfo) · [Español](ES-UO-Commands-04#entry-api-uo-clientinfo) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientinfo) · [日本語](JA-UO-Commands-04#entry-api-uo-clientinfo) · [한국어](KO-UO-Commands-04#entry-api-uo-clientinfo)

<a name="entry-api-uo-clientinfo-uoclientinfo"></a>
## UO.ClientInfo

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-clientinfo-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ClientInfo();
```

Liest kurze Informationen über den laufenden Client.

<a name="entry-api-uo-clientinfo-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-clientinfo-rückgabewert"></a>
### Rückgabewert

Array aus drei string: [0] – Produktname, [1] – Version des laufenden Clients, [2] – Client-Verzeichnis. Die Indizes beginnen mit 0. Dies ist weder die Zeichenfolge JSON noch ein Wörterbuch.

<a name="entry-api-uo-clientinfo-verhalten"></a>
### Verhalten

- Daten werden von RuntimeProductName, RuntimeProductVersion und ClientPath gelesen. Der Befehl ändert nichts und sendet nichts an den Server.
- Verwenden Sie ArrayLength vor der Indizierung in einer allgemeinen Hilfsfunktion. Verwechseln Sie Client-Informationen nicht mit Charakterstatistiken oder Serverversionen.
- Liest Informationen über den aktuellen ClassicUO-Client.

<a name="entry-api-uo-clientinfo-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-clientinfo-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ClientInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clientinfo-1-lesen-sie-alle-drei-felder--direktes-skript"></a>
#### 1. Lesen Sie alle drei Felder – direktes Skript

**Parameter und Ablauf:**

- 0 – Produkt, 1 – Version, 2 – Katalog. Der Versionswert wird beim Start übernommen; im Beispiel ist es nicht behoben.

```csharp
var info = UO.ClientInfo();
UO.Print("Product: " + info[0]);
UO.Print("Client version: " + info[1]);
UO.Print("Client folder: " + info[2]);
```

<a name="entry-api-uo-clientinfo-2-schleife-durch-array--skriptfunktion"></a>
#### 2. Schleife durch Array – Skriptfunktion

**Parameter und Ablauf:**

- ArrayLength gibt die Anzahl der Felder zurück. Der letzte gültige Index ist gleich der Länge minus 1.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var info = UO.ClientInfo();
    var i = 0;
    while (Truth(i < ArrayLength(info)))
    {
        UO.Print(Convert.ToString(i) + ": " + info[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientinfo-3-komplette-client-signatur-abruffunktion--skriptklasse"></a>
#### 3. Komplette Client-Signatur-Abruffunktion – Skriptklasse

**Parameter und Ablauf:**

- ClientCaption gibt eine Zeichenfolge mit Titel und Version zurück. Das ursprüngliche Array wird nicht verändert.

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
        UO.Print(ClientCaption());
        return null;
    }

    dynamic ClientCaption()
    {
        var info = UO.ClientInfo();
        if (Truth(ArrayLength(info) < 2))
        {
            return "Client information unavailable";
        }

        return info[0] + " / " + info[1];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientinfo-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-clientinfo-uoclientinfo--uoclientinfo"></a>
#### `UO.ClientInfo()` — `UO.ClientInfo()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Array`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-f163501b231ae31c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductName`](DE-Runtime-Helpers-A#helper-a0531e710e3c33a8): `bridge.RuntimeProductName`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RuntimeProductVersion`](DE-Runtime-Helpers-0#helper-0582d841b89f6032): `bridge.RuntimeProductVersion`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](DE-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clientinfo":

                    return new InjectionValue(new[]

                    {

                        new InjectionValue(bridge.RuntimeProductName),

                        new InjectionValue(bridge.RuntimeProductVersion),

                        new InjectionValue(bridge.ClientPath)

                    });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientmarkchar"></a>

[Українська](UO-Commands-04#entry-api-uo-clientmarkchar) · [Русский](RU-UO-Commands-04#entry-api-uo-clientmarkchar) · [English](EN-UO-Commands-03#entry-api-uo-clientmarkchar) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientmarkchar) · [Français](FR-UO-Commands-04#entry-api-uo-clientmarkchar) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientmarkchar) · [Español](ES-UO-Commands-04#entry-api-uo-clientmarkchar) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientmarkchar) · [日本語](JA-UO-Commands-04#entry-api-uo-clientmarkchar) · [한국어](KO-UO-Commands-04#entry-api-uo-clientmarkchar)

<a name="entry-api-uo-clientmarkchar-uoclientmarkchar"></a>
## UO.ClientMarkChar

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-clientmarkchar-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClientMarkChar(object? actionIndex, object? id);
```

Aktualisiert die Client-Beschriftungen LastTarget und/oder LastAttack.

<a name="entry-api-uo-clientmarkchar-parameter"></a>
### Parameter

- `actionIndex` - int: 1 - LastTarget; 2 - LastAttack; 3 – beides. Andere Werte geben einen Fehler aus.
- `id` – Seriennummer des Objekts oder unterstützter Name von self/backpack/lasttarget/saved object; Numerische Zeichenfolgen und 0x-Zeichenfolgen werden zur Laufzeit aufgelöst.

<a name="entry-api-uo-clientmarkchar-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-clientmarkchar-verhalten"></a>
### Verhalten

- ClientMarkChar modifiziert gespeicherte Ziele, ohne einen Angriff zu senden oder auf das Serverziel zu reagieren. Nachfolgende Befehle können die neue Bezeichnung verwenden.

<a name="entry-api-uo-clientmarkchar-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-clientmarkchar-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClientMarkChar");
UO.ClientMarkChar(1, "self");
```

<a name="entry-api-uo-clientmarkchar-1-update-lasttarget--direktes-skript"></a>
#### 1. Update LastTarget – direktes Skript

**Parameter und Ablauf:**

- Das gespeicherte Ziel wird zu Ihrem eigenen Charakter.

```csharp
UO.ClientMarkChar(1,"self");
```

<a name="entry-api-uo-clientmarkchar-2-aktualisieren-sie-beide-beschriftungen--skriptfunktion"></a>
#### 2. Aktualisieren Sie beide Beschriftungen – Skriptfunktion

**Parameter und Ablauf:**

- Letzteres Ziel wird für beide Client-Tags verwendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientmarkchar-3-falsche-aktion--skriptklasse"></a>
#### 3. Falsche Aktion – Skriptklasse

**Parameter und Ablauf:**

- Null ist nicht Teil des Aktionssatzes und führt zu einer Fehlermeldung.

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
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientmarkchar-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-clientmarkchar-uoclientmarkcharactionindex-id--uoclientmarkcharanyany"></a>
#### `UO.ClientMarkChar(actionIndex, id)` — `UO.ClientMarkChar(Any,Any)`

**Parameter:** `actionIndex` (Any), `id` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ClientMarkChar`](DE-Runtime-Helpers-C#helper-c93867236dc9ea37).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`](DE-Runtime-Helpers-3#helper-385eb9360b147d46): `bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(actionIndex)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)

            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientpath"></a>

[Українська](UO-Commands-04#entry-api-uo-clientpath) · [Русский](RU-UO-Commands-04#entry-api-uo-clientpath) · [English](EN-UO-Commands-03#entry-api-uo-clientpath) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientpath) · [Français](FR-UO-Commands-04#entry-api-uo-clientpath) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientpath) · [Español](ES-UO-Commands-04#entry-api-uo-clientpath) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientpath) · [日本語](JA-UO-Commands-04#entry-api-uo-clientpath) · [한국어](KO-UO-Commands-04#entry-api-uo-clientpath)

<a name="entry-api-uo-clientpath-uoclientpath"></a>
## UO.ClientPath

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-clientpath-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.ClientPath();
```

Gibt das Installations-/ausführbare Verzeichnis des Clients zurück.

<a name="entry-api-uo-clientpath-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-clientpath-rückgabewert"></a>
### Rückgabewert

string – Pfad zum Verzeichnis. Es ist nicht bool, kein Array und nicht ID. Ein leerer Pfad bedeutet, dass der Wert nicht verfügbar ist; Verwenden Sie es nicht als Ihren aktuellen Standardarbeitsordner.

<a name="entry-api-uo-clientpath-verhalten"></a>
### Verhalten

- Lesen Sie CUOEnviroment.ExecutablePath. Dabei handelt es sich nicht um eine Fahrtroute, eine Liste von Wegpunkten, einen Skriptordner oder einen Pfad zu Spieldaten.
- Der Befehl liest nur den Pfad, öffnet, erstellt oder speichert nichts. Das nachgestellte Trennzeichen sollte nicht angenommen werden; Das Hilfsbeispiel fügt es bei Bedarf hinzu.
- Der Name ist der Spiel-/Clientname API und wird mit UO geschrieben. ClientPath gibt das Client-Verzeichnis zurück, ClientProfilePath gibt das aktive Profilverzeichnis zurück.

<a name="entry-api-uo-clientpath-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-clientpath-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ClientPath();
UO.Print("ClientPath: " + Convert.ToString(result));
```

<a name="entry-api-uo-clientpath-1-lesepfad--direktes-skript"></a>
#### 1. Lesepfad – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente. Ordner - Zeichenfolge; ein leerer Wert wird separat verarbeitet.

```csharp
var folder = UO.ClientPath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientpath-2-client-ordner-mit-profilordner-vergleichen--skriptfunktion"></a>
#### 2. Client-Ordner mit Profilordner vergleichen – Skriptfunktion

**Parameter und Ablauf:**

- Diese Ordner haben unterschiedliche Zwecke. Das Skript gibt beide Zeilen aus, ohne die Konfiguration oder das Profil zu ändern.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientpath-3-vollständige-funktion-zum-erstellen-des-pfads-zu-ihrer-datei--skriptklasse"></a>
#### 3. Vollständige Funktion zum Erstellen des Pfads zu Ihrer Datei – Skriptklasse

**Parameter und Ablauf:**

- ChildPath wird vollständig angezeigt: Ordner ist das resultierende Verzeichnis, Blatt ist der Dateiname. Dies ist eine Zeichenfolgenverkettung für einen bestimmten Namen, kein universeller Pfadnormalisierer.
- Die Datei wird nicht erstellt oder gelesen; Zuerst können Sie die resultierende Zeichenfolge überprüfen.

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
        var folder = UO.ClientPath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientpath-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-clientpath-uoclientpath--uoclientpath"></a>
#### `UO.ClientPath()` — `UO.ClientPath()`

**Parameter:** Keine Parameter.

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-cd6115196f08b7e0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](DE-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clientpath": return new InjectionValue(bridge.ClientPath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientprint"></a>

[Українська](UO-Commands-04#entry-api-uo-clientprint) · [Русский](RU-UO-Commands-04#entry-api-uo-clientprint) · [English](EN-UO-Commands-03#entry-api-uo-clientprint) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientprint) · [Français](FR-UO-Commands-04#entry-api-uo-clientprint) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientprint) · [Español](ES-UO-Commands-04#entry-api-uo-clientprint) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientprint) · [日本語](JA-UO-Commands-04#entry-api-uo-clientprint) · [한국어](KO-UO-Commands-04#entry-api-uo-clientprint)

<a name="entry-api-uo-clientprint-uoclientprint"></a>
## UO.ClientPrint

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-clientprint-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClientPrint(object? text);
```

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.

<a name="entry-api-uo-clientprint-parameter"></a>
### Parameter

<a name="entry-api-uo-clientprint-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="entry-api-uo-clientprint-verhalten"></a>
### Verhalten

- Die Nachricht wird im unteren linken Bereich des Spielfensters und im lokalen Protokoll angezeigt. Eine Kopie ist im Ausgang IDE verfügbar. Aktivieren Sie im allgemeinen Protokoll des Managers den Skriptnachrichtenfilter: Der Eintrag ist ohne das Spielfenster verfügbar. Der Nachrichtenfilter des Serversystems wählt solche Datensätze nicht aus. Das Netzwerk-Sprachpaket wird nicht gesendet. Für die Inschrift über dem Kopf steht UO.CharPrint.
- `UO.Print` fügt einen neuen Eintrag zum Spielnachrichtenprotokoll hinzu: Lesen oder speichern Sie zuerst die gewünschte Suchzeichenfolge/das gewünschte Suchergebnis und zeichnen Sie dann die Diagnosemeldung auf. Zeichnen Sie in einer schnellen Schleife Nachrichten auf, wenn Änderungen auftreten, und nicht bei jeder Iteration.
- Die Farbe der Systemmeldungen dieser Skriptlaufzeit wird verwendet: zunächst 0x0440, geändert UO.ConColor. Dies ist ein lokaler Eintrag; Der Befehlsname bedeutet nicht, dass er an den Server gesendet wird.
- [UO.Print](DE-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](DE-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](DE-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](DE-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-clientprint-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-clientprint-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung und hat keinen Rückgabewert (`void`). Der Meldungstext steht direkt im Aufruf.

```csharp
UO.ClientPrint("Hello from C#");
```

<a name="entry-api-uo-clientprint-1-kurzbericht--direktes-drehbuch"></a>
#### 1. Kurzbericht – direktes Drehbuch

**Parameter und Ablauf:**

- verarbeitet=12 — Demo-Anzahl der bereits verarbeiteten Elemente. Convert.ToString wandelt es in einen String um. In diesem Beispiel wird nur eine Zahl gemeldet. Die Objekte selbst werden nicht übertragen.

```csharp
var processed = 12;
UO.ClientPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-clientprint-2-überlastungswarnung--skriptfunktion"></a>
#### 2. Überlastungswarnung – Skriptfunktion

**Parameter und Ablauf:**

- Das Gewicht und das Maximum des Zeichens werden gelesen. Ein Null-/unbekanntes Maximum gilt nicht als Überlastung. Wenn Gewicht >= Maximum, wird eine Zeile gedruckt und Main endet; Gegenstände werden nicht weggeworfen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ClientPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprint-3-nur-gewichtungsänderungen-melden--skriptklasse"></a>
#### 3. Nur Gewichtungsänderungen melden – Skriptklasse

**Parameter und Ablauf:**

- Main merkt sich das Gewicht, wartet 1000 Millisekunden und ruft das vollständig deklarierte ReportWeight auf. Der Assistent druckt nur, wenn sich das Gewicht geändert hat, und gibt das neue Gewicht für die nächste Überprüfung zurück. Es erzeugt selbst keine Endlosschleife.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ClientPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientprint-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-clientprint-uoclientprinttext--uoclientprintany"></a>
#### `UO.ClientPrint(text)` — `UO.ClientPrint(Any)`

**Parameter:** `text` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-fb3378221a657d3f).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientprintex"></a>

[Українська](UO-Commands-04#entry-api-uo-clientprintex) · [Русский](RU-UO-Commands-04#entry-api-uo-clientprintex) · [English](EN-UO-Commands-03#entry-api-uo-clientprintex) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientprintex) · [Français](FR-UO-Commands-04#entry-api-uo-clientprintex) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientprintex) · [Español](ES-UO-Commands-04#entry-api-uo-clientprintex) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientprintex) · [日本語](JA-UO-Commands-04#entry-api-uo-clientprintex) · [한국어](KO-UO-Commands-04#entry-api-uo-clientprintex)

<a name="entry-api-uo-clientprintex-uoclientprintex"></a>
## UO.ClientPrintEx

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-clientprintex-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClientPrintEx(object? senderID, object? color, object? font, object? text);
```

Erstellt eine nur für Sie sichtbare Inschrift über dem geladenen Objekt: zum Beispiel eine Markierung des ausgewählten Ziels oder eine Warnung über Ihrem Charakter. Dies ist weder die Rede des Charakters noch die Nachricht am unteren Rand des Spielfensters.

<a name="entry-api-uo-clientprintex-parameter"></a>
### Parameter

- `senderID` ist die Seriennummer des Objekts, nicht graphic/type oder eine Koordinate. UO.CharPrint in der Form mit drei Argumenten versteht auch self, lasttarget und gespeicherte Objektnamen. Verwenden Sie für SenderID in UO.ClientPrintEx eine Zahl, z. B. UO.Hex2Int(UO.GetSerial("self")); String-Aliase werden dort nicht als Objekte aufgelöst.
- `color` ist UO hue, nicht RGB. Die niedrigstwertigen 16 Bits der Zahl werden genommen; 0x0044 ist ein Beispiel. -1 wird zu 0xFFFF und bedeutet nicht „jede Farbe“. Die Farbe ConColor wird hier nicht verwendet.
- `font` – Schriftartnummer UO, nicht die Punktgröße oder der Windows-Schriftartname. Die Anzahl ist auf den Bereich 0..255 beschränkt; Die Verfügbarkeit einer bestimmten Schriftart hängt von den Spieldateien ab. Im Beispiel ist 3 die normale Schriftartnummer.

<a name="entry-api-uo-clientprintex-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="entry-api-uo-clientprintex-verhalten"></a>
### Verhalten

- Das Objekt muss in der geladenen Welt vorhanden sein und darf nicht gelöscht werden; Leerer Text oder fehlendes Ziel werden nicht gezeichnet. Der Befehl lädt das Objekt nicht vom Server herunter. Der Server und andere Spieler erhalten diese Nachricht nicht. Ohne das Spielfenster ist die Inschrift in der Welt nicht zu sehen; Es ist kein Ersatz für das Syslog des Managers.
- UO.CharPrint(color, msg) wählt seinen Charakter aus. UO.CharPrint(id, color, msg) wählt das angegebene Objekt aus. Beide Formulare verwenden die Schriftart 3. UO.ClientPrintEx erfordert alle vier Argumente in der Reihenfolge SenderID, Farbe, Schriftart, Text.
- Die Schriftartnummer ist UO, nicht die Punktgröße oder der Windows-Schriftartname. Die Anzahl ist auf den Bereich 0..255 beschränkt; Die Verfügbarkeit einer bestimmten Schriftart hängt von den Spieldateien ab. Im Beispiel ist 3 die normale Schriftartnummer.
- GetSerial gibt eine Hex-Zeichenfolge zurück. Hex2Int wandelt es in ein int um, bevor es mit der Zahl 0 verglichen wird; Die Zeichenfolge „0x00000000“ kann nicht als Zahl 0 überprüft werden.
- [UO.Print](DE-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](DE-UO-Commands-03#entry-api-uo-charprint) · [UO.ClientPrintEx](DE-UO-Commands-04#entry-api-uo-clientprintex) · [UO.AddToSystemJournalEx](DE-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-clientprintex-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-clientprintex-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClientPrintEx");
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="entry-api-uo-clientprintex-1-uoclientprintex--1--direktes-skript"></a>
#### 1. UO.ClientPrintEx – 1 – direktes Skript

**Parameter und Ablauf:**

- Die erste Form CharPrint platziert „Ready“ über ihrem Zeichen. ClientPrintEx empfängt es serial über UO.Hex2Int(UO.GetSerial("self")) und übergibt die Schriftart explizit an 3. Die Aufschrift beinhaltet keinen Spielmodus.
- GetSerial gibt eine Hex-Zeichenfolge zurück. Hex2Int wandelt es in ein int um, bevor es mit der Zahl 0 verglichen wird; Die Zeichenfolge „0x00000000“ kann nicht als Zahl 0 überprüft werden.

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="entry-api-uo-clientprintex-2-uoclientprintex--2--skriptfunktion"></a>
#### 2. UO.ClientPrintEx — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Ziel – serial des letzten Ziels. Null bedeutet, dass in diesem Beispiel niemand markiert werden kann. Ausgewähltes Ziel – nur lokale Signatur: Das Ziel wird nicht angegriffen und das aktive Serverziel wird nicht gefüllt.
- GetSerial gibt eine Hex-Zeichenfolge zurück. Hex2Int wandelt es in ein int um, bevor es mit der Zahl 0 verglichen wird; Die Zeichenfolge „0x00000000“ kann nicht als Zahl 0 überprüft werden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprintex-3-uoclientprintex--3--szenarioklasse"></a>
#### 3. UO.ClientPrintEx – 3 – Szenarioklasse

**Parameter und Ablauf:**

- ShowWeightWarning wird im Folgenden vollständig deklariert. Sie vergleicht das Gewicht mit einem positiven bekannten Grenzwert und überschreibt ihre Figur nur, wenn sie überlastet ist; wirft nichts weg. Convert.ToString wandelt die Gewichtung in Text um.
- GetSerial gibt eine Hex-Zeichenfolge zurück. Hex2Int wandelt es in ein int um, bevor es mit der Zahl 0 verglichen wird; Die Zeichenfolge „0x00000000“ kann nicht als Zahl 0 überprüft werden.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientprintex-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-clientprintex-uoclientprintexsenderid-color-font-text--uoclientprintexanyanyanyany"></a>
#### `UO.ClientPrintEx(senderID, color, font, text)` — `UO.ClientPrintEx(Any,Any,Any,Any)`

**Parameter:** `senderID` (Any), `color` (Any), `font` (Any), `text` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-70cefee220f133ae).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](DE-Runtime-Helpers-B#helper-bbd923faacaec229): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(3)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientprofilepath"></a>

[Українська](UO-Commands-04#entry-api-uo-clientprofilepath) · [Русский](RU-UO-Commands-04#entry-api-uo-clientprofilepath) · [English](EN-UO-Commands-04#entry-api-uo-clientprofilepath) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientprofilepath) · [Français](FR-UO-Commands-04#entry-api-uo-clientprofilepath) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientprofilepath) · [Español](ES-UO-Commands-04#entry-api-uo-clientprofilepath) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientprofilepath) · [日本語](JA-UO-Commands-04#entry-api-uo-clientprofilepath) · [한국어](KO-UO-Commands-04#entry-api-uo-clientprofilepath)

<a name="entry-api-uo-clientprofilepath-uoclientprofilepath"></a>
## UO.ClientProfilePath

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-clientprofilepath-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.ClientProfilePath();
```

Gibt das aktuelle Clientprofilverzeichnis zurück.

<a name="entry-api-uo-clientprofilepath-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-clientprofilepath-rückgabewert"></a>
### Rückgabewert

string – Pfad zum Verzeichnis. Es ist nicht bool, kein Array und nicht ID. Ein leerer Pfad bedeutet, dass der Wert nicht verfügbar ist; Verwenden Sie es nicht als Ihren aktuellen Standardarbeitsordner.

<a name="entry-api-uo-clientprofilepath-verhalten"></a>
### Verhalten

- Lesen Sie ProfileManager.ProfilePath; Wenn das Profil noch nicht ausgewählt wurde, wird ein leerer String zurückgegeben. Der Anruf selbst erstellt kein Profil und überträgt keine Einstellungen.
- Der Befehl liest nur den Pfad, öffnet, erstellt oder speichert nichts. Das nachgestellte Trennzeichen sollte nicht angenommen werden; Das Hilfsbeispiel fügt es bei Bedarf hinzu.
- Der Name ist der Spiel-/Clientname API und wird mit UO geschrieben. ClientPath gibt das Client-Verzeichnis zurück, ClientProfilePath gibt das aktive Profilverzeichnis zurück.

<a name="entry-api-uo-clientprofilepath-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-clientprofilepath-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ClientProfilePath();
UO.Print("ClientProfilePath: " + Convert.ToString(result));
```

<a name="entry-api-uo-clientprofilepath-1-lesepfad--direktes-skript"></a>
#### 1. Lesepfad – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente. Ordner - Zeichenfolge; ein leerer Wert wird separat verarbeitet.

```csharp
var folder = UO.ClientProfilePath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprofilepath-2-client-ordner-mit-profilordner-vergleichen--skriptfunktion"></a>
#### 2. Client-Ordner mit Profilordner vergleichen – Skriptfunktion

**Parameter und Ablauf:**

- Diese Ordner haben unterschiedliche Zwecke. Das Skript gibt beide Zeilen aus, ohne die Konfiguration oder das Profil zu ändern.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientprofilepath-3-vollständige-funktion-zum-erstellen-des-pfads-zu-ihrer-datei--skriptklasse"></a>
#### 3. Vollständige Funktion zum Erstellen des Pfads zu Ihrer Datei – Skriptklasse

**Parameter und Ablauf:**

- ChildPath wird vollständig angezeigt: Ordner ist das resultierende Verzeichnis, Blatt ist der Dateiname. Dies ist eine Zeichenfolgenverkettung für einen bestimmten Namen, kein universeller Pfadnormalisierer.
- Die Datei wird nicht erstellt oder gelesen; Zuerst können Sie die resultierende Zeichenfolge überprüfen.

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
        var folder = UO.ClientProfilePath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientprofilepath-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-clientprofilepath-uoclientprofilepath--uoclientprofilepath"></a>
#### `UO.ClientProfilePath()` — `UO.ClientProfilePath()`

**Parameter:** Keine Parameter.

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a7ddadfc918f28b2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](DE-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "shardpath":

                case "clientprofilepath": return new InjectionValue(bridge.CurrentProfilePath);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientrequestobjecttarget"></a>

[Українська](UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Русский](RU-UO-Commands-05#entry-api-uo-clientrequestobjecttarget) · [English](EN-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Français](FR-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [Español](ES-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientrequestobjecttarget) · [日本語](JA-UO-Commands-04#entry-api-uo-clientrequestobjecttarget) · [한국어](KO-UO-Commands-04#entry-api-uo-clientrequestobjecttarget)

<a name="entry-api-uo-clientrequestobjecttarget-uoclientrequestobjecttarget"></a>
## UO.ClientRequestObjectTarget

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-clientrequestobjecttarget-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClientRequestObjectTarget();
```

Öffnet ein lokales Fadenkreuz zur manuellen Auswahl eines Gegenstands oder Charakters.

<a name="entry-api-uo-clientrequestobjecttarget-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-clientrequestobjecttarget-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

<a name="entry-api-uo-clientrequestobjecttarget-verhalten"></a>
### Verhalten

- Das vorherige Ergebnis dieser Laufzeit wird zurückgesetzt. Der Befehl kehrt sofort zurück, ohne auf einen Klick zu warten.
- Das Ergebnis wird ClientTargetResponse nach WaitForClientTargetResponse oder ClientTargetResponsePresent gelesen.
- Durch das Stoppen einer laufenden Prozedur wird der zu ihr gehörende Bereich im nächsten Frame entfernt. Wenn der Cursor bereits durch eine andere Anfrage ersetzt wurde, ist der Abbruch davon nicht betroffen.
- Ein Fadenkreuz der Client-Schnittstelle kann nicht gleichzeitig für zwei unabhängige manuelle Auswahlen verwendet werden. Starten Sie keine neue Anfrage, bis die vorherige bearbeitet wurde.

<a name="entry-api-uo-clientrequestobjecttarget-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-clientrequestobjecttarget-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClientRequestObjectTarget");
UO.ClientRequestObjectTarget();
```

<a name="entry-api-uo-clientrequestobjecttarget-1-wählen-sie-einen-gegenstand-oder-charakter-aus--direktes-skript"></a>
#### 1. Wählen Sie einen Gegenstand oder Charakter aus – direktes Skript

**Parameter und Ablauf:**

- 5000 – Klick-Wartezeitüberschreitung in Millisekunden. Die neue Abfrage setzt das vorherige Ergebnis zurück.
- Ein Array aus fünf Feldern zeigt das ausgewählte Objekt an. Ergebnis[0] ist serial, nicht type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientrequestobjecttarget-2-abbrechen-ist-eine-antwort-aber-kein-objekt--eine-skriptfunktion"></a>
#### 2. Abbrechen ist eine Antwort, aber kein Objekt – eine Skriptfunktion

**Parameter und Ablauf:**

- CancelTarget bricht die lokale Auswahl ab; Rückruf gibt leeres Ergebnis zurück.
- ClientTargetResponsePresent ergibt 1, aber die Länge des Arrays beträgt 0. Greifen Sie nicht auf result[0] zu, ohne die Länge zu überprüfen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestObjectTarget();
    UO.CancelTarget();
    if (Truth(UO.ClientTargetResponsePresent()))
    {
        var result = UO.ClientTargetResponse();
        UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientrequestobjecttarget-3-wählen-sie-objekt-und-speichern-sie-benannte-referenz--skriptklasse"></a>
#### 3. Wählen Sie „Objekt“ und speichern Sie „Benannte Referenz – Skriptklasse“.

**Parameter und Ablauf:**

- Die Antwort enthält fünf Felder; serial ist im Ergebnis[0]. Timeout und Abbruch führen zu keinem nutzbaren serial.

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
        UO.ClientRequestObjectTarget();
        if (UO.WaitForClientTargetResponse(5000) == 0)
            return false;
        var result = UO.ClientTargetResponse();
        if (((object? [])result).Length != 5 || Convert.ToInt32(result[0]) == 0)
            return false;
        UO.AddObject("selected_object", result[0]);
        UO.Print($"Saved object: {UO.GetName(result[0])}");
        return true;
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientrequestobjecttarget-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-clientrequestobjecttarget-uoclientrequestobjecttarget--uoclientrequestobjecttarget"></a>
#### `UO.ClientRequestObjectTarget()` — `UO.ClientRequestObjectTarget()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-8#helper-80310dd9ab0dcfee).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](DE-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(false)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clientrequesttiletarget"></a>

[Українська](UO-Commands-05#entry-api-uo-clientrequesttiletarget) · [Русский](RU-UO-Commands-05#entry-api-uo-clientrequesttiletarget) · [English](EN-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Français](FR-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Italiano](IT-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [Español](ES-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clientrequesttiletarget) · [日本語](JA-UO-Commands-04#entry-api-uo-clientrequesttiletarget) · [한국어](KO-UO-Commands-04#entry-api-uo-clientrequesttiletarget)

<a name="entry-api-uo-clientrequesttiletarget-uoclientrequesttiletarget"></a>
## UO.ClientRequestTileTarget

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-clientrequesttiletarget-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClientRequestTileTarget();
```

Öffnet ein lokales Fadenkreuz zur manuellen Auswahl eines Punktes/einer Kachel oder eines Objekts.

<a name="entry-api-uo-clientrequesttiletarget-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-clientrequesttiletarget-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

<a name="entry-api-uo-clientrequesttiletarget-verhalten"></a>
### Verhalten

- Das vorherige Ergebnis dieser Laufzeit wird zurückgesetzt. Der Befehl kehrt sofort zurück, ohne auf einen Klick zu warten.
- Das Ergebnis wird ClientTargetResponse nach WaitForClientTargetResponse oder ClientTargetResponsePresent gelesen.
- Durch das Stoppen einer laufenden Prozedur wird der zu ihr gehörende Bereich im nächsten Frame entfernt. Wenn der Cursor bereits durch eine andere Anfrage ersetzt wurde, ist der Abbruch davon nicht betroffen.
- Ein Fadenkreuz der Client-Schnittstelle kann nicht gleichzeitig für zwei unabhängige manuelle Auswahlen verwendet werden. Starten Sie keine neue Anfrage, bis die vorherige bearbeitet wurde.

<a name="entry-api-uo-clientrequesttiletarget-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-clientrequesttiletarget-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClientRequestTileTarget");
UO.ClientRequestTileTarget();
```

<a name="entry-api-uo-clientrequesttiletarget-1-lesen-sie-die-koordinaten-der-ausgewählten-kachel--direktes-skript"></a>
#### 1. Lesen Sie die Koordinaten der ausgewählten Kachel – direktes Skript

**Parameter und Ablauf:**

- Ergebnis[1] - graphic, Ergebnis[2]/[3]/[4] - X/Y/Z. Das Weltplättchen serial hat ein Ergebnis[0] gleich 0.
- Typ, Koordinaten und serial sind separate Felder. In diesem Array gibt es keinen statischen Layer-Index.

```csharp
UO.ClientRequestTileTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Type: " + UO.Int2Hex(result[1]));
        UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clientrequesttiletarget-2-speichern-sie-die-koordinaten-der-ausgewählten-zelle--skriptfunktion"></a>
#### 2. Speichern Sie die Koordinaten der ausgewählten Zelle – Skriptfunktion

**Parameter und Ablauf:**

- Für die Zelle stehen X/Y/Z in den Feldern 2/3/4. Globale Stores-Strings; graphic und serial ersetzen hier keine Koordinaten.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    var selection = (object? [])UO.ClientTargetResponse();
    if (selection.Length != 5)
        return false;
    UO.SetGlobal("route.x", Convert.ToString(selection[2]));
    UO.SetGlobal("route.y", Convert.ToString(selection[3]));
    UO.SetGlobal("route.z", Convert.ToString(selection[4]));
    return true;
    return null;
}
```

<a name="entry-api-uo-clientrequesttiletarget-3-lokale-zellenauswahl-abbrechen--skriptklasse"></a>
#### 3. Lokale Zellenauswahl abbrechen – Skriptklasse

**Parameter und Ablauf:**

- CancelTarget überschreibt den lokalen Cursor. Das Vorliegen eines Rückrufs nach der Stornierung bedeutet nicht das Vorliegen einer erfolgreichen Auswahl.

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
        UO.ClientRequestTileTarget();
        await WaitAsync(1000);
        UO.CancelTarget();
        if (UO.ClientTargetResponsePresent() != 0)
        {
            var result = (object? [])UO.ClientTargetResponse();
            UO.Print($"Response after cancel: {result.Length} fields");
        }

        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clientrequesttiletarget-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-clientrequesttiletarget-uoclientrequesttiletarget--uoclientrequesttiletarget"></a>
#### `UO.ClientRequestTileTarget()` — `UO.ClientRequestTileTarget()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-D#helper-d4ab0f2e13bebcc3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestClientTarget`](DE-Runtime-Helpers-2#helper-2468e7f368bf3a7c): `bridge.RequestClientTarget(true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clientrequesttiletarget": bridge.RequestClientTarget(true); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clienttargetresponse"></a>

[Українська](UO-Commands-05#entry-api-uo-clienttargetresponse) · [Русский](RU-UO-Commands-05#entry-api-uo-clienttargetresponse) · [English](EN-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Français](FR-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Italiano](IT-UO-Commands-04#entry-api-uo-clienttargetresponse) · [Español](ES-UO-Commands-04#entry-api-uo-clienttargetresponse) · [繁體中文](ZH-TW-UO-Commands-03#entry-api-uo-clienttargetresponse) · [日本語](JA-UO-Commands-04#entry-api-uo-clienttargetresponse) · [한국어](KO-UO-Commands-04#entry-api-uo-clienttargetresponse)

<a name="entry-api-uo-clienttargetresponse-uoclienttargetresponse"></a>
## UO.ClientTargetResponse

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-clienttargetresponse-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ClientTargetResponse();
```

Kopiert das Ergebnis des letzten lokalen ClientRequest* in ein Array.

<a name="entry-api-uo-clienttargetresponse-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-clienttargetresponse-rückgabewert"></a>
### Rückgabewert

Array aus fünf int: [0]=serial Objekt (0 in Bodennähe/statisch), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Vor der Auswahl, nach dem Zurücksetzen durch eine neue Anfrage oder bei Abbruch oder ungeeigneter Auswahl wird ein leeres Array zurückgegeben. Es fehlen hue, Karte, statischer Layer-Index und Land-/statisches Attribut. Dies ist kein Objekt mit benannten Feldern.

<a name="entry-api-uo-clienttargetresponse-verhalten"></a>
### Verhalten

- Beim Lesen wird das Ergebnis nicht verbraucht: Es kann erneut gelesen werden. Das neue ClientRequest* ersetzt es.
- Überprüfen Sie immer ArrayLength(result)=5, bevor Sie auf Indizes zugreifen.

<a name="entry-api-uo-clienttargetresponse-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-clienttargetresponse-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ClientTargetResponse();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clienttargetresponse-1-wählen-sie-einen-gegenstand-oder-charakter-aus--direktes-skript"></a>
#### 1. Wählen Sie einen Gegenstand oder Charakter aus – direktes Skript

**Parameter und Ablauf:**

- 5000 – Klick-Wartezeitüberschreitung in Millisekunden. Die neue Abfrage setzt das vorherige Ergebnis zurück.
- Ein Array aus fünf Feldern zeigt das ausgewählte Objekt an. Ergebnis[0] ist serial, nicht type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienttargetresponse-2-lesen-sie-die-koordinaten-der-ausgewählten-kachel-aus--skriptfunktion"></a>
#### 2. Lesen Sie die Koordinaten der ausgewählten Kachel aus – Skriptfunktion

**Parameter und Ablauf:**

- Ergebnis[1] - graphic, Ergebnis[2]/[3]/[4] - X/Y/Z. Das Weltplättchen serial hat ein Ergebnis[0] gleich 0.
- Typ, Koordinaten und serial sind separate Felder. In diesem Array gibt es keinen statischen Layer-Index.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienttargetresponse-3-abbrechen-ist-eine-antwort-aber-kein-objekt--eine-skriptklasse"></a>
#### 3. Abbrechen ist eine Antwort, aber kein Objekt – eine Skriptklasse

**Parameter und Ablauf:**

- CancelTarget bricht die lokale Auswahl ab; Rückruf gibt leeres Ergebnis zurück.
- ClientTargetResponsePresent ergibt 1, aber die Länge des Arrays beträgt 0. Greifen Sie nicht auf result[0] zu, ohne die Länge zu überprüfen.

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
        UO.ClientRequestObjectTarget();
        UO.CancelTarget();
        if (Truth(UO.ClientTargetResponsePresent()))
        {
            var result = UO.ClientTargetResponse();
            UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clienttargetresponse-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-clienttargetresponse-uoclienttargetresponse--uoclienttargetresponse"></a>
#### `UO.ClientTargetResponse()` — `UO.ClientTargetResponse()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-3c581e99cee5b27f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponse`](DE-Runtime-Helpers-D#helper-d974c43074e2aa90): `bridge.ClientTargetResponse()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponse":

                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-clienttargetresponsepresent"></a>

[Українська](UO-Commands-05#entry-api-uo-clienttargetresponsepresent) · [Русский](RU-UO-Commands-05#entry-api-uo-clienttargetresponsepresent) · [English](EN-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Deutsch](DE-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Français](FR-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Italiano](IT-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [Español](ES-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [日本語](JA-UO-Commands-04#entry-api-uo-clienttargetresponsepresent) · [한국어](KO-UO-Commands-04#entry-api-uo-clienttargetresponsepresent)

<a name="entry-api-uo-clienttargetresponsepresent-uoclienttargetresponsepresent"></a>
## UO.ClientTargetResponsePresent

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-clienttargetresponsepresent-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ClientTargetResponsePresent();
```

Überprüft, ob eine Antwort auf die letzte lokale Auswahlanforderung empfangen wurde.

<a name="entry-api-uo-clienttargetresponsepresent-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-clienttargetresponsepresent-rückgabewert"></a>
### Rückgabewert

int 1 – Rückruf hat bereits geantwortet, einschließlich Stornierung; 0 – die neue Auswahl ist noch nicht abgeschlossen. Der Wert 1 garantiert nicht die Existenz des Objekts: Bei Abbruch gibt ClientTargetResponse ein leeres Array zurück.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-clienttargetresponsepresent-verhalten"></a>
### Verhalten

- Zeigt nicht das Vorhandensein einer Serversicht an und beschreibt nicht die WaitTarget-Warteschlange.
- Das Lesen des Ergebnisses setzt dieses Flag nicht zurück; es wird beim nächsten ClientRequest* zurückgesetzt.

<a name="entry-api-uo-clienttargetresponsepresent-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-clienttargetresponsepresent-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ClientTargetResponsePresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-clienttargetresponsepresent-1-abbrechen-ist-eine-antwort-aber-kein-objekt--ein-reines-skript"></a>
#### 1. Abbrechen ist eine Antwort, aber kein Objekt – ein reines Skript

**Parameter und Ablauf:**

- CancelTarget bricht die lokale Auswahl ab; Rückruf gibt leeres Ergebnis zurück.
- ClientTargetResponsePresent ergibt 1, aber die Länge des Arrays beträgt 0. Greifen Sie nicht auf result[0] zu, ohne die Länge zu überprüfen.

```csharp
UO.ClientRequestObjectTarget();
UO.CancelTarget();
if (Truth(UO.ClientTargetResponsePresent()))
{
    var result = UO.ClientTargetResponse();
    UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-clienttargetresponsepresent-2-überprüfen-sie-die-bereitschaft-nach-der-auswahl-eines-objekts--skriptfunktion"></a>
#### 2. Überprüfen Sie die Bereitschaft nach der Auswahl eines Objekts – Skriptfunktion

**Parameter und Ablauf:**

- Sowohl die Bereitschaft der Antwort als auch ihr Inhalt werden überprüft. Das Attribut 1 ist nicht das serial-Objekt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClientRequestObjectTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    if (UO.ClientTargetResponsePresent() == 0)
        return false;
    var response = (object? [])UO.ClientTargetResponse();
    return response.Length == 5 && Convert.ToInt32(response[0]) != 0;
    return null;
}
```

<a name="entry-api-uo-clienttargetresponsepresent-3-umfrage-zur-zellauswahlbereitschaft--skriptklasse"></a>
#### 3. Umfrage zur Zellauswahlbereitschaft – Skriptklasse

**Parameter und Ablauf:**

- Die Abfrage ist auf fünf Sekunden begrenzt. Erfolgt keine Antwort, wird der Cursor abgebrochen; X/Y/Z-Felder werden nur aus der vollständigen Antwort gelesen.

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
        UO.ClientRequestTileTarget();
        for (int attempt = 0; attempt < 50; attempt++)
        {
            if (UO.ClientTargetResponsePresent() != 0)
            {
                var response = (object? [])UO.ClientTargetResponse();
                if (response.Length == 5)
                    UO.Print($"Selected tile: {response[2]},{response[3]},{response[4]}");
                return null;
            }

            await WaitAsync(100);
        }

        UO.CancelTarget();
        UO.Print("Selection timed out");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-clienttargetresponsepresent-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-clienttargetresponsepresent-uoclienttargetresponsepresent--uoclienttargetresponsepresent"></a>
#### `UO.ClientTargetResponsePresent()` — `UO.ClientTargetResponsePresent()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-03a6165886209873).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientTargetResponsePresent`](DE-Runtime-Helpers-8#helper-8f06eadea671866c): `bridge.ClientTargetResponsePresent()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closeclientgump"></a>

[Українська](UO-Commands-05#entry-api-uo-closeclientgump) · [Русский](RU-UO-Commands-05#entry-api-uo-closeclientgump) · [English](EN-UO-Commands-04#entry-api-uo-closeclientgump) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closeclientgump) · [Français](FR-UO-Commands-04#entry-api-uo-closeclientgump) · [Italiano](IT-UO-Commands-04#entry-api-uo-closeclientgump) · [Español](ES-UO-Commands-04#entry-api-uo-closeclientgump) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closeclientgump) · [日本語](JA-UO-Commands-04#entry-api-uo-closeclientgump) · [한국어](KO-UO-Commands-04#entry-api-uo-closeclientgump)

<a name="entry-api-uo-closeclientgump-uocloseclientgump"></a>
## UO.CloseClientGump

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-closeclientgump-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CloseClientGump(object? id);
```

Entfernt lokale Server-Gumps, deren ServerSerial mit dem übergebenen ID übereinstimmt.

<a name="entry-api-uo-closeclientgump-parameter"></a>
### Parameter

- `id` - int/numerisch ID Gump im Vergleich zu ServerSerial. Dies ist weder ein Listenindex noch ein lokaler serial.

<a name="entry-api-uo-closeclientgump-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-closeclientgump-verhalten"></a>
### Verhalten

- Durchläuft ServerGumpsUnsafe, erstellt einen Snapshot aller Übereinstimmungen und ruft Dispose auf. Sendet die Schaltfläche 0 oder das Formularergebnis nicht an den Server. Wenn es keine Übereinstimmungen gibt, ändert sich nichts.

<a name="entry-api-uo-closeclientgump-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-closeclientgump-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CloseClientGump");
UO.CloseClientGump(UO.GetGumpID(0));
```

<a name="entry-api-uo-closeclientgump-1-schließen-sie-den-ersten-schritt-mit-id--direktes-skript"></a>
#### 1. Schließen Sie den ersten Schritt mit ID – direktes Skript

**Parameter und Ablauf:**

- GetGumpID stellt Server ID bereit; CloseClientGump entfernt übereinstimmende lokale Fenster.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    var id = UO.GetGumpID(0);
    UO.CloseClientGump(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closeclientgump-2-id-aus-variable--skriptfunktion"></a>
#### 2. ID aus Variable – Skriptfunktion

**Parameter und Ablauf:**

- Geben Sie ID des gewünschten Server-Gumps an; Es sind keine Übereinstimmungen akzeptabel.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = 0x12345678;
    UO.CloseClientGump(id);
    return null;
}
```

<a name="entry-api-uo-closeclientgump-3-reclose--skriptklasse"></a>
#### 3. Reclose – Skriptklasse

**Parameter und Ablauf:**

- Nach dem ersten Dispose findet der zweite Close das Fenster meist nicht mehr.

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
        var id = UO.GetGumpID(0);
        if (Truth(id != 0))
        {
            UO.CloseClientGump(id);
            UO.CloseClientGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closeclientgump-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-closeclientgump-uocloseclientgumpid--uocloseclientgumpany"></a>
#### `UO.CloseClientGump(id)` — `UO.CloseClientGump(Any)`

**Parameter:** `id` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-8#helper-85822abf6387f354).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientGump`](DE-Runtime-Helpers-F#helper-fe5fbb7fdda432f9): `bridge.CloseClientGump(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "closeclientgump": bridge.CloseClientGump(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closeclientuiwindow"></a>

[Українська](UO-Commands-05#entry-api-uo-closeclientuiwindow) · [Русский](RU-UO-Commands-05#entry-api-uo-closeclientuiwindow) · [English](EN-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Français](FR-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Italiano](IT-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [Español](ES-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [日本語](JA-UO-Commands-04#entry-api-uo-closeclientuiwindow) · [한국어](KO-UO-Commands-04#entry-api-uo-closeclientuiwindow)

<a name="entry-api-uo-closeclientuiwindow-uocloseclientuiwindow"></a>
## UO.CloseClientUIWindow

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-closeclientuiwindow-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CloseClientUIWindow(object? uiWindowType, object? id);
```

Schließt das lokale Clientfenster des angegebenen Typs für ein bestimmtes Objekt. Sie können beispielsweise die Papierpuppe des Charakters, seinen Status oder das Rucksackfenster entfernen. Der Befehl schließt den Spielclient nicht und reagiert nicht auf Server-Gump-Schaltflächen.

<a name="entry-api-uo-closeclientuiwindow-parameter"></a>
### Parameter

- `uiWindowType` – Obligatorischer numerischer Fenstercode: 0 – Paperdoll (Ausrüstung), 1 – Charakterstatus, 2 – Profil, 3 – Container. Dies ist eine separate Liste mit vier Codes, nicht graphic/type Body und nicht ID Server Gump. Andere Nummern finden das Fenster nicht.
- `id` – Seriennummer des Objekts, zu dem das Fenster gehört: self/serial Zeichen für die Typen 0..2, backpack/serial Container für den Typ 3. Akzeptiert eine Zahl, eine Hexadezimalzeichenfolge oder einen auflösbaren Objektalias. Dies ist nicht die Fensternummer in der Liste InfoGumps. Ein unbekannter Objektalias wird in 0 umgewandelt.

<a name="entry-api-uo-closeclientuiwindow-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Der Aufruf wird in eine separate Zeile geschrieben, ohne var result = und ohne if UO.CloseClientUIWindow(...). Wenn kein passendes offenes Fenster vorhanden ist, passiert nichts; Der Befehl gibt nicht true/false zurück.

<a name="entry-api-uo-closeclientuiwindow-verhalten"></a>
### Verhalten

- Beide Parameter sind erforderlich. Es werden sowohl die Fensterklasse als auch LocalSerial verglichen. Das Aufrufen mit (3, self) bedeutet nicht Rucksack: Der Rucksack erfordert backpack.
- Bypass betrifft offene, noch nicht zerstörte Fenster dieses Typs/serial; Alle passenden Fenster im Spielthread werden geschlossen. Die restlichen Fenster bleiben geöffnet.
- Die Schnittstelle wird geschlossen, Gegenstände werden nicht aus dem Container entfernt und der Charakter verschwindet nicht aus der Welt. Man kann es getrost wiederholen: Wenn das Fenster bereits geschlossen ist, gibt es keine Übereinstimmung.
- Für serverseitige Dialoge studieren Sie [UO.CloseSimpleGump](DE-UO-Commands-04#entry-api-uo-closesimplegump) und [UO.NumGumpButton](DE-UO-Commands-19#entry-api-uo-numgumpbutton); die Codes 0..3 dieses Befehls gelten dort nicht.

<a name="entry-api-uo-closeclientuiwindow-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-closeclientuiwindow-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CloseClientUIWindow");
UO.CloseClientUIWindow(0, "self");
```

<a name="entry-api-uo-closeclientuiwindow-1-entfernen-sie-ihre-papierpuppe--direktes-skript"></a>
#### 1. Entfernen Sie Ihre Papierpuppe – direktes Skript

**Parameter und Ablauf:**

- Nur das Fenster für die Ausrüstung deines Charakters schließt sich; Sein Status, sein Profil und sein Rucksack bleiben separate Fenster.

```csharp
UO.CloseClientUIWindow(0, "self");
```

<a name="entry-api-uo-closeclientuiwindow-2-schließen-sie-das-rucksackfenster-nachdem-sie-mit-dingen-gearbeitet-haben--skriptfunktion"></a>
#### 2. Schließen Sie das Rucksackfenster, nachdem Sie mit Dingen gearbeitet haben – Skriptfunktion

**Parameter und Ablauf:**

- Wenn der Rucksack nicht geöffnet wurde, ändert die Aktion nichts. Dieser Befehl verschiebt keine Elemente und gibt kein Ergebnis zurück.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closeclientuiwindow-3-entfernen-sie-den-status-und-das-profil-der-ausgewählten-charakter-szenarioklasse"></a>
#### 3. Entfernen Sie den Status und das Profil der ausgewählten Charakter-Szenarioklasse

**Parameter und Ablauf:**

- 1 – Status, 2 – Profil. Die ID ist serial des ausgewählten mobile. ASC(text,0) analysiert hier die Zeichenfolge serial in eine Zahl mit einem Ersatz 0. Das Benutzerverfahren verspricht nichts über das Vorhandensein eines Fensters; beide Anrufe haben Unit.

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
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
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
<a name="entry-api-uo-closeclientuiwindow-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-closeclientuiwindow-uocloseclientuiwindowuiwindowtype-id--uocloseclientuiwindowanyany"></a>
#### `UO.CloseClientUIWindow(uiWindowType, id)` — `UO.CloseClientUIWindow(Any,Any)`

**Parameter:** `uiWindowType` (Any), `id` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#helper-90ee0776a55f40f1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`](DE-Runtime-Helpers-6#helper-6b064fd7a70d83c1): `bridge.CloseClientWindow(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "closeclientuiwindow": bridge.CloseClientWindow(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closehandle"></a>

[Українська](UO-Commands-05#entry-api-uo-closehandle) · [Русский](RU-UO-Commands-05#entry-api-uo-closehandle) · [English](EN-UO-Commands-04#entry-api-uo-closehandle) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closehandle) · [Français](FR-UO-Commands-04#entry-api-uo-closehandle) · [Italiano](IT-UO-Commands-04#entry-api-uo-closehandle) · [Español](ES-UO-Commands-04#entry-api-uo-closehandle) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closehandle) · [日本語](JA-UO-Commands-04#entry-api-uo-closehandle) · [한국어](KO-UO-Commands-04#entry-api-uo-closehandle)

<a name="entry-api-uo-closehandle-uoclosehandle"></a>
## UO.CloseHandle

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-closehandle-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CloseHandle();
```

Fordert die aktuelle Clientanwendung zum Beenden über Client.Game.Exit auf.

<a name="entry-api-uo-closehandle-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-closehandle-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-closehandle-verhalten"></a>
### Verhalten

- CloseUO wird an dieselbe Bridge gesendet.CloseHandle. Exit wird im Spielthread ausgeführt; Wenn Client.Game fehlt, gibt es keine Aktion. Der Befehl ist kein Herunterfahren eines separaten Gumps.

<a name="entry-api-uo-closehandle-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-closehandle-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CloseHandle");
UO.CloseHandle();
```

<a name="entry-api-uo-closehandle-1-client-beenden--direktes-skript"></a>
#### 1. Client beenden – Direktes Skript

**Parameter und Ablauf:**

- Der Aufruf fordert die Beendigung der Clientanwendung an.

```csharp
UO.CloseHandle();
```

<a name="entry-api-uo-closehandle-2-explizite-beendigungsbedingung--skriptfunktion"></a>
#### 2. Explizite Beendigungsbedingung – Skriptfunktion

**Parameter und Ablauf:**

- Das Beispiel zeigt einen kontrollierten Zustand; Der Wert 0 hält den Client geöffnet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closehandle-3-abschlussprozedur--skriptklasse"></a>
#### 3. Abschlussprozedur – Skriptklasse

**Parameter und Ablauf:**

- Ein vollständig deklarierter Helfer ermöglicht die explizite Exit-Aktivierung.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseHandle();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closehandle-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-closehandle-uoclosehandle--uoclosehandle"></a>
#### `UO.CloseHandle()` — `UO.CloseHandle()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.CloseHandle`](DE-Runtime-Helpers-C#helper-cd31cbfe4370e6c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](DE-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => bridge.CloseHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closemenu"></a>

[Українська](UO-Commands-05#entry-api-uo-closemenu) · [Русский](RU-UO-Commands-05#entry-api-uo-closemenu) · [English](EN-UO-Commands-04#entry-api-uo-closemenu) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closemenu) · [Français](FR-UO-Commands-04#entry-api-uo-closemenu) · [Italiano](IT-UO-Commands-04#entry-api-uo-closemenu) · [Español](ES-UO-Commands-04#entry-api-uo-closemenu) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closemenu) · [日本語](JA-UO-Commands-04#entry-api-uo-closemenu) · [한국어](KO-UO-Commands-04#entry-api-uo-closemenu)

<a name="entry-api-uo-closemenu-uoclosemenu"></a>
## UO.CloseMenu

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-closemenu-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CloseMenu();
```

Bricht alle aktiven alten Servermenüs über CancelForBadNewbie ab.

<a name="entry-api-uo-closemenu-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-closemenu-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-closemenu-verhalten"></a>
### Verhalten

- Durchläuft Snapshot ServerMenus und verwirft jedes Modell. Entfernt keine automatischen Menü-Hooks und schließt keine beliebigen Gump-/Schnittstellenfenster.

<a name="entry-api-uo-closemenu-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-closemenu-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CloseMenu");
UO.CloseMenu();
```

<a name="entry-api-uo-closemenu-1-offene-menüs-abbrechen--direktes-skript"></a>
#### 1. Offene Menüs abbrechen – direktes Skript

**Parameter und Ablauf:**

- Die Stornierung gilt für alte MenuGump/Server-Menüs.

```csharp
UO.CloseMenu();
```

<a name="entry-api-uo-closemenu-2-haken-entfernen-und-menü-abbrechen--skriptfunktion"></a>
#### 2. Haken entfernen und Menü abbrechen – Skriptfunktion

**Parameter und Ablauf:**

- Die automatische Auswahl und das Öffnen von Menüs werden durch separate Befehle verwaltet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CancelAllMenuHooks();
    UO.CloseMenu();
    return null;
}
```

<a name="entry-api-uo-closemenu-3-nach-ansicht-abbrechen--skriptklasse"></a>
#### 3. Nach Ansicht abbrechen – Skriptklasse

**Parameter und Ablauf:**

- Ein Schnappschuss der Liste wird auch nach dem Abbrechen des Menüs in den Elementen gespeichert.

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
        var items = UO.GetLastMenuItems();
        UO.Print(Convert.ToString(ArrayLength(items)));
        UO.CloseMenu();
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closemenu-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-closemenu-uoclosemenu--uoclosemenu"></a>
#### `UO.CloseMenu()` — `UO.CloseMenu()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-2#helper-2101e20177ad39a6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseMenu`](DE-Runtime-Helpers-7#helper-75da68b15225de74): `bridge.CloseMenu()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closesimplegump"></a>

[Українська](UO-Commands-05#entry-api-uo-closesimplegump) · [Русский](RU-UO-Commands-05#entry-api-uo-closesimplegump) · [English](EN-UO-Commands-04#entry-api-uo-closesimplegump) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closesimplegump) · [Français](FR-UO-Commands-04#entry-api-uo-closesimplegump) · [Italiano](IT-UO-Commands-04#entry-api-uo-closesimplegump) · [Español](ES-UO-Commands-04#entry-api-uo-closesimplegump) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closesimplegump) · [日本語](JA-UO-Commands-04#entry-api-uo-closesimplegump) · [한국어](KO-UO-Commands-04#entry-api-uo-closesimplegump)

<a name="entry-api-uo-closesimplegump-uoclosesimplegump"></a>
## UO.CloseSimpleGump

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-closesimplegump-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CloseSimpleGump(object? gumpIndex);
```

Schließt lokal einen Server-Gump, der durch einen strikten Index geschlossen werden darf.

<a name="entry-api-uo-closesimplegump-parameter"></a>
### Parameter

- `gumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.

<a name="entry-api-uo-closesimplegump-rückgabewert"></a>
### Rückgabewert

void – gibt nichts zurück. Das Ergebnis sollte nicht als Bestätigung des Servers oder bool interpretiert werden.

<a name="entry-api-uo-closesimplegump-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Ungültiger Index und NoClose ändern nichts. Der Befehl sendet die Schaltflächenantwort nicht an den Server. Verwenden Sie für diese Antwort SendGumpSelect.
- Durch das Schließen werden die Liste und die Indizes geändert. Um einen Massenabschluss durchzuführen, durchlaufen Sie die Liste vom letzten Index zum ersten.

<a name="entry-api-uo-closesimplegump-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-closesimplegump-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CloseSimpleGump");
UO.CloseSimpleGump(0);
```

<a name="entry-api-uo-closesimplegump-1-schließen-sie-das-erste-fenster--direktes-skript"></a>
#### 1. Schließen Sie das erste Fenster – direktes Skript

**Parameter und Ablauf:**

- 0 ist ein Index, nicht ID. Wenn das Fenster das Schließen verbietet, bleibt es geöffnet.

```csharp
UO.CloseSimpleGump(0);
```

<a name="entry-api-uo-closesimplegump-2-alle-aktivierten-fenster-schließen--skriptfunktion"></a>
#### 2. Alle aktivierten Fenster schließen – Skriptfunktion

**Parameter und Ablauf:**

- Durch die umgekehrte Durchquerung werden die Auswirkungen von Indexverschiebungen nach dem Börsenschluss reduziert. Überprüfen Sie beim parallelen Öffnen neuer Fenster die Liste erneut.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var i = UO.GetGumpsCount() - 1;
    while (Truth(i >= 0))
    {
        UO.CloseSimpleGump(i);
        i = i - 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closesimplegump-3-speichern-sie-die-informationen-vor-dem-schließen--skriptklasse"></a>
#### 3. Speichern Sie die Informationen vor dem Schließen – Skriptklasse

**Parameter und Ablauf:**

- info[1] – gespeicherte GumpID. Die Aktion gibt nichts zurück, daher wird das Ergebnis nicht der Variablen zugewiesen.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            UO.CloseSimpleGump(0);
            UO.Print(Hex(info[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closesimplegump-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-closesimplegump-uoclosesimplegumpgumpindex--uoclosesimplegumpany"></a>
#### `UO.CloseSimpleGump(gumpIndex)` — `UO.CloseSimpleGump(Any)`

**Parameter:** `gumpIndex` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-306d12871cfc2393).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](DE-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(Arg(0))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "closesimplegump":

                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));

                    else bridge.CloseSimpleGump(Arg(0));

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-closeuo"></a>

[Українська](UO-Commands-05#entry-api-uo-closeuo) · [Русский](RU-UO-Commands-05#entry-api-uo-closeuo) · [English](EN-UO-Commands-04#entry-api-uo-closeuo) · [Deutsch](DE-UO-Commands-04#entry-api-uo-closeuo) · [Français](FR-UO-Commands-04#entry-api-uo-closeuo) · [Italiano](IT-UO-Commands-04#entry-api-uo-closeuo) · [Español](ES-UO-Commands-04#entry-api-uo-closeuo) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-closeuo) · [日本語](JA-UO-Commands-04#entry-api-uo-closeuo) · [한국어](KO-UO-Commands-04#entry-api-uo-closeuo)

<a name="entry-api-uo-closeuo-uocloseuo"></a>
## UO.CloseUO

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-closeuo-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CloseUO();
```

Fordert die aktuelle Clientanwendung zum Beenden über Client.Game.Exit auf.

<a name="entry-api-uo-closeuo-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-closeuo-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-closeuo-verhalten"></a>
### Verhalten

- CloseUO wird an dieselbe Bridge gesendet.CloseHandle. Exit wird im Spielthread ausgeführt; Wenn Client.Game fehlt, gibt es keine Aktion. Der Befehl ist kein Herunterfahren eines separaten Gumps.

<a name="entry-api-uo-closeuo-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-closeuo-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CloseUO");
UO.CloseUO();
```

<a name="entry-api-uo-closeuo-1-client-beenden--direktes-skript"></a>
#### 1. Client beenden – Direktes Skript

**Parameter und Ablauf:**

- Der Aufruf fordert die Beendigung der Clientanwendung an.

```csharp
UO.CloseUO();
```

<a name="entry-api-uo-closeuo-2-explizite-beendigungsbedingung--skriptfunktion"></a>
#### 2. Explizite Beendigungsbedingung – Skriptfunktion

**Parameter und Ablauf:**

- Das Beispiel zeigt einen kontrollierten Zustand; Der Wert 0 hält den Client geöffnet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseUO();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-closeuo-3-abschlussprozedur--skriptklasse"></a>
#### 3. Abschlussprozedur – Skriptklasse

**Parameter und Ablauf:**

- Ein vollständig deklarierter Helfer ermöglicht die explizite Exit-Aktivierung.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseUO();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-closeuo-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-closeuo-uocloseuo--uocloseuo"></a>
#### `UO.CloseUO()` — `UO.CloseUO()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-634d90973f26a75a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](DE-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "closeuo": bridge.CloseHandle(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-coldresist"></a>

[Українська](UO-Commands-05#entry-api-uo-coldresist) · [Русский](RU-UO-Commands-05#entry-api-uo-coldresist) · [English](EN-UO-Commands-04#entry-api-uo-coldresist) · [Deutsch](DE-UO-Commands-04#entry-api-uo-coldresist) · [Français](FR-UO-Commands-04#entry-api-uo-coldresist) · [Italiano](IT-UO-Commands-04#entry-api-uo-coldresist) · [Español](ES-UO-Commands-04#entry-api-uo-coldresist) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-coldresist) · [日本語](JA-UO-Commands-04#entry-api-uo-coldresist) · [한국어](KO-UO-Commands-04#entry-api-uo-coldresist)

<a name="entry-api-uo-coldresist-uocoldresist"></a>
## UO.ColdResist

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-coldresist-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ColdResist();
```

Liest das Widerstandsfeld des aktuellen Charakters: kalt.

<a name="entry-api-uo-coldresist-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-coldresist-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="entry-api-uo-coldresist-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.ColdResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- Elementare Felder gibt es in den erweiterten Formen CharacterStatus (0x11), type >= 4. Der Befehl selbst prüft nicht die Server-Epoche. Der kompakte/alte Status ohne diese Felder verlässt den vorherigen Cache; Der neue Spieler ist zunächst 0. Giftresistenz ist keine Poisoned-Flagge; Es handelt sich auch nicht um eine Fertigkeit zur Abwehr von Zaubersprüchen.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-coldresist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-coldresist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ColdResist();
UO.Print("ColdResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-coldresist-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.ColdResist();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-coldresist-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ColdResist();
    await Delay(500);
    var after = UO.ColdResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-coldresist-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
#### 3. Vollständige Funktion zum Testen des minimalen Widerstands – Skriptklasse

**Parameter und Ablauf:**

- Minimum=50 ist ein Beispiel für eine Anforderung, kein Client-Limit. ResistanceAtLeast lehnt den fehlenden Player ab, liest einen Wert und gibt bool zurück: true oder false, wenn Wert >= Minimum. Der Widerstand selbst beträgt nicht bool. Die Funktion wird unten vollständig deklariert.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ColdResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-coldresist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-coldresist-uocoldresist--uocoldresist"></a>
#### `UO.ColdResist()` — `UO.ColdResist()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-54c7b278180982ba).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](DE-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "coldresist": return new InjectionValue(bridge.ColdResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-colorprint"></a>

[Українська](UO-Commands-05#entry-api-uo-colorprint) · [Русский](RU-UO-Commands-05#entry-api-uo-colorprint) · [English](EN-UO-Commands-04#entry-api-uo-colorprint) · [Deutsch](DE-UO-Commands-04#entry-api-uo-colorprint) · [Français](FR-UO-Commands-04#entry-api-uo-colorprint) · [Italiano](IT-UO-Commands-04#entry-api-uo-colorprint) · [Español](ES-UO-Commands-04#entry-api-uo-colorprint) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-colorprint) · [日本語](JA-UO-Commands-04#entry-api-uo-colorprint) · [한국어](KO-UO-Commands-04#entry-api-uo-colorprint)

<a name="entry-api-uo-colorprint-uocolorprint"></a>
## UO.ColorPrint

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-colorprint-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ColorPrint(object? color, object? msg);
```

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.

<a name="entry-api-uo-colorprint-parameter"></a>
### Parameter

- `color` - UO hue, nicht RGB. Zahl oder Hexadezimalzeichenfolge; Die Brücke verwendet die niedrigen 16-Bits. Nicht zu verwechseln mit graphic/type. 0x0044 ist im Beispiel das ausgewählte hue. Ohne Farbe wird hue 0x03B2 verwendet. UO.Print(text, color) akzeptiert zuerst Text; UO.ColorPrint(color, text) – Farbe zuerst.

<a name="entry-api-uo-colorprint-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="entry-api-uo-colorprint-verhalten"></a>
### Verhalten

- Die Nachricht wird im unteren linken Bereich des Spielfensters und im lokalen Protokoll angezeigt. Eine Kopie ist im Ausgang IDE verfügbar. Aktivieren Sie im allgemeinen Protokoll des Managers den Skriptnachrichtenfilter: Der Eintrag ist ohne das Spielfenster verfügbar. Der Nachrichtenfilter des Serversystems wählt solche Datensätze nicht aus. Das Netzwerk-Sprachpaket wird nicht gesendet. Für die Inschrift über dem Kopf steht UO.CharPrint.
- `UO.Print` fügt einen neuen Eintrag zum Spielnachrichtenprotokoll hinzu: Lesen oder speichern Sie zuerst die gewünschte Suchzeichenfolge/das gewünschte Suchergebnis und zeichnen Sie dann die Diagnosemeldung auf. Zeichnen Sie in einer schnellen Schleife Nachrichten auf, wenn Änderungen auftreten, und nicht bei jeder Iteration.
- Ohne Farbe wird hue 0x03B2 verwendet. UO.Print(text, color) akzeptiert zuerst Text; UO.ColorPrint(color, text) – Farbe zuerst.
- [UO.Print](DE-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](DE-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](DE-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](DE-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-colorprint-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-colorprint-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung und hat keinen Rückgabewert (`void`). Der Meldungstext steht direkt im Aufruf.

```csharp
UO.ColorPrint(0x0044, "Hello from C#");
```

<a name="entry-api-uo-colorprint-1-kurzbericht--direktes-drehbuch"></a>
#### 1. Kurzbericht – direktes Drehbuch

**Parameter und Ablauf:**

- verarbeitet=12 — Demo-Anzahl der bereits verarbeiteten Elemente. Convert.ToString wandelt es in einen String um. In diesem Beispiel wird nur eine Zahl gemeldet. Die Objekte selbst werden nicht übertragen.

```csharp
var processed = 12;
UO.ColorPrint(0x0044, "Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-colorprint-2-überlastungswarnung--skriptfunktion"></a>
#### 2. Überlastungswarnung – Skriptfunktion

**Parameter und Ablauf:**

- Das Gewicht und das Maximum des Zeichens werden gelesen. Ein Null-/unbekanntes Maximum gilt nicht als Überlastung. Wenn Gewicht >= Maximum, wird eine Zeile gedruckt und Main endet; Gegenstände werden nicht weggeworfen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ColorPrint(0x0044, "Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-colorprint-3-nur-gewichtungsänderungen-melden--skriptklasse"></a>
#### 3. Nur Gewichtungsänderungen melden – Skriptklasse

**Parameter und Ablauf:**

- Main merkt sich das Gewicht, wartet 1000 Millisekunden und ruft das vollständig deklarierte ReportWeight auf. Der Assistent druckt nur, wenn sich das Gewicht geändert hat, und gibt das neue Gewicht für die nächste Überprüfung zurück. Es erzeugt selbst keine Endlosschleife.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ColorPrint(0x0044, "Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-colorprint-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-colorprint-uocolorprintcolor-msg--uocolorprintanyany"></a>
#### `UO.ColorPrint(color, msg)` — `UO.ColorPrint(Any,Any)`

**Parameter:** `color` (Any), `msg` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ColorPrint`](DE-Runtime-Helpers-5#helper-5728cbe63315896a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](DE-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ColorPrint(InjectionValue color, InjectionValue msg) => bridge.Print(NumberConversions.ToInt(color), msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-commandprefix"></a>

<a name="entry-api-uo-commandprefix-uo-commandprefix"></a>
<a name="entry-api-uo-commandprefix-uocommandprefix"></a>
## UO.CommandPrefix

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-commandprefix)

[Українська](UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-commandprefix) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-commandprefix)

<a name="entry-api-uo-commandprefix-uo-commandprefix-signatures"></a>
<a name="entry-api-uo-commandprefix-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.CommandPrefix();
void UO.CommandPrefix(string value);
```

<a name="entry-api-uo-commandprefix-uo-commandprefix-purpose"></a>
<a name="entry-api-uo-commandprefix-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Präfix für Chatbefehle.

<a name="entry-api-uo-commandprefix-uo-commandprefix-parameters"></a>
<a name="entry-api-uo-commandprefix-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `string` | 1–8 Zeichen, nicht leer und ohne CR/LF/TAB. Das neue Präfix gilt für die nächste Chateingabe. |

Keine Parameter. → getter.

<a name="entry-api-uo-commandprefix-uo-commandprefix-returns"></a>
<a name="entry-api-uo-commandprefix-rückgabewert"></a>
### Rückgabewert

`string` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `","`.

<a name="entry-api-uo-commandprefix-uo-commandprefix-ownership"></a>
<a name="entry-api-uo-commandprefix-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Dies ist eine gemeinsame Host-Einstellung des aktuellen Charakters bzw. der Sitzung und eine ausdrückliche Ausnahme von lokalen Lauf-Einstellungen. Skript und Chat ändern dieselbe geprüfte Host-Konfiguration.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-commandprefix-uo-commandprefix-behavior"></a>
<a name="entry-api-uo-commandprefix-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Das Präfix wählt die vorhandene Chat-Befehlsauswertung. Eine Änderung sendet keine Sprache an den Server und macht normalen Text nicht zu C#-Code.

`Profile.CommandPrefix → BadNewbieInjectionManager.TryGetPrefixedCommand / ParseChatCommand`.

<a name="entry-api-uo-commandprefix-uo-commandprefix-examples"></a>
<a name="entry-api-uo-commandprefix-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
string prefix = UO.CommandPrefix();
UO.Print("Current chat prefix: " + prefix);
```

```csharp
string previous = UO.CommandPrefix();
try
{
    UO.CommandPrefix("!");
    UO.Print("Temporary host prefix: " + UO.CommandPrefix());
}
finally
{
    UO.CommandPrefix(previous);
}
```

<a name="entry-api-uo-commandprefix-uo-commandprefix-chat"></a>
<a name="entry-api-uo-commandprefix-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,CommandPrefix
,CommandPrefix "!"
```

<a name="entry-api-uo-commandprefix-uo-commandprefix-related"></a>
<a name="entry-api-uo-commandprefix-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)


<a name="entry-api-uo-concolor"></a>

[Українська](UO-Commands-05#entry-api-uo-concolor) · [Русский](RU-UO-Commands-05#entry-api-uo-concolor) · [English](EN-UO-Commands-04#entry-api-uo-concolor) · [Deutsch](DE-UO-Commands-04#entry-api-uo-concolor) · [Français](FR-UO-Commands-04#entry-api-uo-concolor) · [Italiano](IT-UO-Commands-04#entry-api-uo-concolor) · [Español](ES-UO-Commands-04#entry-api-uo-concolor) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-concolor) · [日本語](JA-UO-Commands-05#entry-api-uo-concolor) · [한국어](KO-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-concolor-uoconcolor"></a>
## UO.ConColor

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-concolor-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ConColor(object? color);
```

Setzt UO hue für nachfolgende Systemmeldungen dieser Skriptlaufzeit.

<a name="entry-api-uo-concolor-parameter"></a>
### Parameter

- `color` - UO hue, nicht RGB. Zahl oder Hexadezimalzeichenfolge; Die Brücke verwendet die niedrigen 16-Bits. Nicht zu verwechseln mit graphic/type. 0x0044 ist im Beispiel das ausgewählte hue.

<a name="entry-api-uo-concolor-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="entry-api-uo-concolor-verhalten"></a>
### Verhalten

- Betrifft nachfolgende UO.ClientPrint, UO.AddToJournal und UO.AddToSystemJournal. Färbt vorherige Zeilen nicht neu, ändert nicht das SpeechHue-Profil und ändert nicht die Farbe von UO.Print ohne Farbargument. Der alte Color Getter ist nicht hier: Speichern Sie den ausgewählten regulären hue in seiner Variablen.
- [UO.Print](DE-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](DE-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](DE-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](DE-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-concolor-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-concolor-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ConColor");
UO.ConColor(0x0044);
```

<a name="entry-api-uo-concolor-1-uoconcolor--1--direktes-skript"></a>
#### 1. UO.ConColor – 1 – direktes Skript

**Parameter und Ablauf:**

- 0x0044 wird zur Farbe der nächsten Systemzeile. ConColor selbst druckt nichts.

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

<a name="entry-api-uo-concolor-2-uoconcolor--2--skriptfunktion"></a>
#### 2. UO.ConColor — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Das normale Print behält seine 0x03B2-Farbe und AddToJournal verwendet das angegebene 0x0044. Beide Nachrichten sind lokal.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

<a name="entry-api-uo-concolor-3-uoconcolor--3--szenarioklasse"></a>
#### 3. UO.ConColor – 3 – Szenarioklasse

**Parameter und Ablauf:**

- usualHue=0x0440 ist eindeutig die ausgewählte Normalfarbe, nicht der alte gelesene Wert. Der Versuch verwendet das temporäre 0x0035; `finally` gibt usualHue zurück, dann wird die nächste Zeile wieder in normaler Farbe gedruckt.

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
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-concolor-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-concolor-uoconcolorcolor--uoconcolorany"></a>
#### `UO.ConColor(color)` — `UO.ConColor(Any)`

**Parameter:** `color` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ConColor`](DE-Runtime-Helpers-8#helper-893dcbb12d3c5ddf).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ConColor(InjectionValue color)

        {

            systemMessageColor = NumberConversions.ToInt(color);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-confirmtrade"></a>

[Українська](UO-Commands-05#entry-api-uo-confirmtrade) · [Русский](RU-UO-Commands-05#entry-api-uo-confirmtrade) · [English](EN-UO-Commands-04#entry-api-uo-confirmtrade) · [Deutsch](DE-UO-Commands-04#entry-api-uo-confirmtrade) · [Français](FR-UO-Commands-04#entry-api-uo-confirmtrade) · [Italiano](IT-UO-Commands-04#entry-api-uo-confirmtrade) · [Español](ES-UO-Commands-04#entry-api-uo-confirmtrade) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-confirmtrade) · [日本語](JA-UO-Commands-05#entry-api-uo-confirmtrade) · [한국어](KO-UO-Commands-04#entry-api-uo-confirmtrade)

<a name="entry-api-uo-confirmtrade-uoconfirmtrade"></a>
## UO.ConfirmTrade

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-confirmtrade-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ConfirmTrade(object? tradeNum);
```

Setzt das benutzerdefinierte Zustimmungsflag für die ausgewählte Börse.

<a name="entry-api-uo-confirmtrade-parameter"></a>
### Parameter

- `tradeNum` – Ganzzahl: aktuelle Fensternummer von 1 bis TradeCount(). 0 und negative Werte sind nicht zulässig. Das ist nicht serial.

<a name="entry-api-uo-confirmtrade-rückgabewert"></a>
### Rückgabewert

int: 1 (Bedingung erfüllt) – das Fenster wird gefunden und seine eigene Vereinbarung ist aktiviert (oder wurde bereits aktiviert); 0 (Bedingung nicht erfüllt) – kein Fenster. Bestätigt nicht die Übertragung von Elementen durch den Server. Durch einen erneuten Anruf wird die Einwilligung nicht widerrufen.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-confirmtrade-verhalten"></a>
### Verhalten

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade Zahlenfenster mit 1; TradeContainer/TradeOpponent/TradeName und alle Formen von TradeCheck – ab 0. Dies ist eine offensichtliche Kompatibilität dieses Clients: Externe Nachschlagewerke für verschiedene Engines verwenden unterschiedliche Referenzpunkte.
- Das Lesen erfolgt im Spielthread unter Verwendung von Live-Fenstern der aktuellen Welt. Geschlossene Fenster zählen nicht. Leseaufrufe senden keine Pakete und warten nicht auf eine Antwort. Die Reihenfolge von UI kann sich beim Öffnen, Schließen und Verschieben des Fensters nach oben ändern; Die Nummer ist keine dauerhafte Kennung.
- ConfirmTrade und sein TradeCheck-Datensatz senden das Paket nur, wenn sich die Zustimmung ändert. Die Zustimmung einer anderen Person wird vom Server bestimmt. CancelTrade sendet die Stornierung einmalig. 1/true ist der örtliche Status/die Verarbeitung und keine Garantie für den Abschluss des Austauschs. Namen und beide Vereinbarungen beweisen nicht, dass sich die Zusammensetzung der Gegenstände nicht geändert hat.

<a name="entry-api-uo-confirmtrade-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-confirmtrade-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ConfirmTrade(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-confirmtrade-1-direktes-lesen-oder-handeln--direktes-drehbuch"></a>
#### 1. Direktes Lesen oder Handeln – direktes Drehbuch

**Parameter und Ablauf:**

- Der Aufruf erfolgt einmalig, das Ergebnis wird in value/result gespeichert. 0 ist der erste Index, 1 ist die erste Zahl (siehe Syntax dieses Befehls). HEX zeigt numerisches serial; Konvertieren.ToString – Zahl oder Zeichenfolge.

```csharp
var result = UO.ConfirmTrade(1);
if (Truth(Truth(result) == true))
{
    UO.Print("Local request processed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-confirmtrade-2-andere-skripte-und-optionen--skriptfunktion"></a>
#### 2. Andere Skripte und Optionen – Skriptfunktion

**Parameter und Ablauf:**

- ConfirmTrade und sein TradeCheck-Datensatz senden das Paket nur, wenn sich die Zustimmung ändert. Die Zustimmung einer anderen Person wird vom Server bestimmt. CancelTrade sendet die Stornierung einmalig. 1/true ist der örtliche Status/die Verarbeitung und keine Garantie für den Abschluss des Austauschs. Namen und beide Vereinbarungen beweisen nicht, dass sich die Zusammensetzung der Gegenstände nicht geändert hat.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tradeNumber = 2;
    if (Truth(UO.TradeCount() >= tradeNumber))
    {
        var result = UO.ConfirmTrade(tradeNumber);
        UO.Print(Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-confirmtrade-3-vollständiger-helfer-mit-allen-funktionen--skriptklasse"></a>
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
        var expectedPartner = UO.GetTradeOpponent(1);
        var result = ApplyToPartner(1, expectedPartner);
        UO.Print(Convert.ToString(result));
        return null;
    }

    dynamic ApplyToPartner(dynamic tradeNumber, dynamic expectedPartner)
    {
        if (Truth(expectedPartner == 0))
        {
            return false;
        }

        if (Truth(UO.GetTradeOpponent(tradeNumber) != expectedPartner))
        {
            return false;
        }

        return UO.ConfirmTrade(tradeNumber);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-confirmtrade-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-confirmtrade-uoconfirmtradetradenum--uoconfirmtradeany"></a>
#### `UO.ConfirmTrade(tradeNum)` — `UO.ConfirmTrade(Any)`

**Parameter:** `tradeNum` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-0fe7128190519bb8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConfirmTrade`](DE-Runtime-Helpers-6#helper-62e3ccc8649eaeef): `bridge.ConfirmTrade(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "confirmtrade": return new InjectionValue(bridge.ConfirmTrade(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-connectedtime"></a>

[Українська](UO-Commands-05#entry-api-uo-connectedtime) · [Русский](RU-UO-Commands-05#entry-api-uo-connectedtime) · [English](EN-UO-Commands-04#entry-api-uo-connectedtime) · [Deutsch](DE-UO-Commands-04#entry-api-uo-connectedtime) · [Français](FR-UO-Commands-04#entry-api-uo-connectedtime) · [Italiano](IT-UO-Commands-04#entry-api-uo-connectedtime) · [Español](ES-UO-Commands-04#entry-api-uo-connectedtime) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-connectedtime) · [日本語](JA-UO-Commands-05#entry-api-uo-connectedtime) · [한국어](KO-UO-Commands-04#entry-api-uo-connectedtime)

<a name="entry-api-uo-connectedtime-uoconnectedtime"></a>
## UO.ConnectedTime

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-connectedtime-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ConnectedTime();
```

Gibt den Kalenderstempel des letzten erfolgreichen Eintritts des Charakters in die Welt zurück. Hilft Ihnen zu verstehen, ob sich die Verbindung während des Wartens oder Anhaltens geändert hat, bevor Sie mit der gleichen Aufgabe fortfahren.

<a name="entry-api-uo-connectedtime-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-connectedtime-rückgabewert"></a>
### Rückgabewert

double: Anzahl der Tage von 1899-12-30, Bruchteil – Tageszeit (OLE Automatisierungsdatum). 0 bedeutet, dass dieser Sitzungsbesitzer die Welt noch nicht betreten hat. Nach dem Trennen bleibt die letzte Eingabemarke erhalten. Es ist nicht bool oder die Dauer in Sekunden.

<a name="entry-api-uo-connectedtime-verhalten"></a>
### Verhalten

- Es gibt keine Argumente. Der Verlauf ist für Skripte desselben Sitzungseigentümers gleich: Spätes Starten, Anhalten und Schließen IDE ändern die Markierungen nicht. Ein neuer Sitzungsprozess beginnt eine neue Geschichte; Es handelt sich nicht um ein Protokoll aller Verbindungen.
- Ein fehlgeschlagener Anmeldeversuch, ohne dass der Charakter in der Welt erscheint, gilt nicht als erfolgreiche Anmeldung. Wiederholte Offline-Prüfungen verändern die Abschaltzeit nicht. Verwenden Sie für den aktuellen Status UO.Connected() anstelle eines Datums ungleich Null.
- Die Uhren werden von der lokalen Uhr des Computers übernommen. Die Differenz multipliziert mit 86400 ergibt Kalendersekunden; Das Ändern der Uhr/Zeitzone kann die Ergebnisse verfälschen. Verwenden Sie für Zeitüberschreitungen den monotonen Timer(). Einzelne Aufrufe bilden keinen atomaren Snapshot; Die gleiche Markierung ist keine eindeutige ID-Verbindung.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

<a name="entry-api-uo-connectedtime-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-connectedtime-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ConnectedTime();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-connectedtime-1-fordern-sie-den-allerersten-input-an--direktskript"></a>
#### 1. Fordern Sie den allerersten Input an – Direktskript

**Parameter und Ablauf:**

- 0 prüft, ob in diesem bestimmten Prozess keine Eingaben vorliegen. Connect verwendet das gespeicherte Profil und fragt nur nach einer Anmeldung. In diesem Beispiel wird eine bereits beendete Verbindung absichtlich nicht wiederhergestellt.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

```csharp
if (Truth(UO.ConnectedTime() == 0))
{
    UO.Connect();
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-connectedtime-2-erwartetes-ziel-nach-neuer-anmeldung-zurücksetzen--skriptfunktion"></a>
#### 2. Erwartetes Ziel nach neuer Anmeldung zurücksetzen – Skriptfunktion

**Parameter und Ablauf:**

- 30.0 – Überwachung des Budgets in Timer-Sekunden; 250 – Intervall UO.Wait in ms. Nach dem Ändern der Eingabemarkierung löscht CancelWaitTarget das vorherige verzögerte Ziel. Erfolgt keine neue Eingabe, endet die Schleife ohne diese Aktion.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var login = UO.ConnectedTime();
    var started = Environment.TickCount;
    while (Truth(Environment.TickCount - started < 30.0))
    {
        if (Truth(UO.Connected()) && Truth(UO.ConnectedTime() != login))
        {
            UO.CancelWaitTarget();
            return null;
        }

        await Delay(250);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-connectedtime-3-testen-sie-die-verbindung-bevor-sie-fortfahren--skriptklasse"></a>
#### 3. Testen Sie die Verbindung, bevor Sie fortfahren – Skriptklasse

**Parameter und Ablauf:**

- SameConnection(Anmeldung) gibt bool zurück. Wir speichern die Markierung, warten 500 ms und verbieten dann die Fortsetzung, wenn keine Verbindung besteht oder sich die Eingabe ändert. Dies ist ein erneuter Test und keine Garantie für die zukünftige Serververfügbarkeit.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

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
        var login = UO.ConnectedTime();
        await Delay(500);
        if (!(Truth(SameConnection(login))))
        {
            return null;
        }

        UO.AddToSystemJournal("Same connection; continue this batch");
        return null;
    }

    dynamic SameConnection(dynamic login)
    {
        return Truth(login != 0) && Truth(UO.Connected()) && Truth(UO.ConnectedTime() == login);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-connectedtime-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-connectedtime-uoconnectedtime--uoconnectedtime"></a>
#### `UO.ConnectedTime()` — `UO.ConnectedTime()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-06397325882cc544).
- [`InjectionScript.Runtime.InjectionApiUO.UpdateConnectionState`](DE-Runtime-Helpers-0#helper-08d0c1fed024f5dd): `UpdateConnectionState()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "connectedtime":

                    UpdateConnectionState();

                    return new InjectionValue(state.ConnectedTime == default(DateTime) ? 0d : state.ConnectedTime.ToOADate());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-consoleentryreply"></a>

[Українська](UO-Commands-05#entry-api-uo-consoleentryreply) · [Русский](RU-UO-Commands-05#entry-api-uo-consoleentryreply) · [English](EN-UO-Commands-04#entry-api-uo-consoleentryreply) · [Deutsch](DE-UO-Commands-04#entry-api-uo-consoleentryreply) · [Français](FR-UO-Commands-04#entry-api-uo-consoleentryreply) · [Italiano](IT-UO-Commands-04#entry-api-uo-consoleentryreply) · [Español](ES-UO-Commands-04#entry-api-uo-consoleentryreply) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-consoleentryreply) · [日本語](JA-UO-Commands-05#entry-api-uo-consoleentryreply) · [한국어](KO-UO-Commands-04#entry-api-uo-consoleentryreply)

<a name="entry-api-uo-consoleentryreply-uoconsoleentryreply"></a>
## UO.ConsoleEntryReply

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-consoleentryreply-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ConsoleEntryReply(object? text);
```

Antwortet mit Text auf die Eingabeaufforderung des aktiven Servers über MessageManager.SendServerPromptResponse.

<a name="entry-api-uo-consoleentryreply-parameter"></a>
### Parameter

- `text` – Der Wert, der in eine Zeichenfolge konvertiert werden soll. Als leere Antwort wird ein leerer String gesendet.

<a name="entry-api-uo-consoleentryreply-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-consoleentryreply-verhalten"></a>
### Verhalten

- Beide Teams gehen zu ReplyServerPrompt. Der Pakettyp ASCII/Unicode wird basierend auf dem gespeicherten Server-Prompt-Status ausgewählt; Der Befehlsname erzwingt keine separate Kodierung. Wenn keine aktive Eingabeaufforderung vorliegt, sendet der Manager keine Antwort.

<a name="entry-api-uo-consoleentryreply-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-consoleentryreply-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ConsoleEntryReply");
UO.ConsoleEntryReply("reply");
```

<a name="entry-api-uo-consoleentryreply-1-antwort-auf-die-eingabeaufforderung--direktes-skript"></a>
#### 1. Antwort auf die Eingabeaufforderung – direktes Skript

**Parameter und Ablauf:**

- Das Senden bezieht sich auf die aktuelle Server-Eingabeanforderung.

```csharp
UO.ConsoleEntryReply("reply");
```

<a name="entry-api-uo-consoleentryreply-2-leere-antwort--skriptfunktion"></a>
#### 2. Leere Antwort – Skriptfunktion

**Parameter und Ablauf:**

- Leerer Text wird als leere Antwort an den Manager gesendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConsoleEntryReply("");
    return null;
}
```

<a name="entry-api-uo-consoleentryreply-3-antwort-von-variable--skriptklasse"></a>
#### 3. Antwort von Variable – Skriptklasse

**Parameter und Ablauf:**

- Der Variablenname hat keinen Einfluss auf das ausgewählte Server-Eingabeaufforderungsformat.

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
        var reply = "New item name";
        UO.ConsoleEntryReply(reply);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-consoleentryreply-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-consoleentryreply-uoconsoleentryreplytext--uoconsoleentryreplyany"></a>
#### `UO.ConsoleEntryReply(text)` — `UO.ConsoleEntryReply(Any)`

**Parameter:** `text` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-B#helper-b4d790a925d5619c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](DE-Runtime-Helpers-F#helper-fa1dd6bd15c9fbeb): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-consoleentryunicodereply"></a>

[Українська](UO-Commands-05#entry-api-uo-consoleentryunicodereply) · [Русский](RU-UO-Commands-05#entry-api-uo-consoleentryunicodereply) · [English](EN-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [Deutsch](DE-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [Français](FR-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [Italiano](IT-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [Español](ES-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-consoleentryunicodereply) · [日本語](JA-UO-Commands-05#entry-api-uo-consoleentryunicodereply) · [한국어](KO-UO-Commands-04#entry-api-uo-consoleentryunicodereply)

<a name="entry-api-uo-consoleentryunicodereply-uoconsoleentryunicodereply"></a>
## UO.ConsoleEntryUnicodeReply

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-consoleentryunicodereply-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ConsoleEntryUnicodeReply(object? text);
```

Antwortet mit Text auf die Eingabeaufforderung des aktiven Servers über MessageManager.SendServerPromptResponse.

<a name="entry-api-uo-consoleentryunicodereply-parameter"></a>
### Parameter

- `text` – Der Wert, der in eine Zeichenfolge konvertiert werden soll. Als leere Antwort wird ein leerer String gesendet.

<a name="entry-api-uo-consoleentryunicodereply-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-consoleentryunicodereply-verhalten"></a>
### Verhalten

- Beide Teams gehen zu ReplyServerPrompt. Der Pakettyp ASCII/Unicode wird basierend auf dem gespeicherten Server-Prompt-Status ausgewählt; Der Befehlsname erzwingt keine separate Kodierung. Wenn keine aktive Eingabeaufforderung vorliegt, sendet der Manager keine Antwort.

<a name="entry-api-uo-consoleentryunicodereply-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-consoleentryunicodereply-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ConsoleEntryUnicodeReply");
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="entry-api-uo-consoleentryunicodereply-1-antwort-auf-die-eingabeaufforderung--direktes-skript"></a>
#### 1. Antwort auf die Eingabeaufforderung – direktes Skript

**Parameter und Ablauf:**

- Das Senden bezieht sich auf die aktuelle Server-Eingabeanforderung.

```csharp
UO.ConsoleEntryUnicodeReply("reply");
```

<a name="entry-api-uo-consoleentryunicodereply-2-leere-antwort--skriptfunktion"></a>
#### 2. Leere Antwort – Skriptfunktion

**Parameter und Ablauf:**

- Leerer Text wird als leere Antwort an den Manager gesendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConsoleEntryUnicodeReply("");
    return null;
}
```

<a name="entry-api-uo-consoleentryunicodereply-3-antwort-von-variable--skriptklasse"></a>
#### 3. Antwort von Variable – Skriptklasse

**Parameter und Ablauf:**

- Der Variablenname hat keinen Einfluss auf das ausgewählte Server-Eingabeaufforderungsformat.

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
        var reply = "New item name";
        UO.ConsoleEntryUnicodeReply(reply);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-consoleentryunicodereply-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-consoleentryunicodereply-uoconsoleentryunicodereplytext--uoconsoleentryunicodereplyany"></a>
#### `UO.ConsoleEntryUnicodeReply(text)` — `UO.ConsoleEntryUnicodeReply(Any)`

**Parameter:** `text` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-c42afa26aa1b7747).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ReplyServerPrompt`](DE-Runtime-Helpers-F#helper-fa1dd6bd15c9fbeb): `bridge.ReplyServerPrompt(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "consoleentryreply":

                case "consoleentryunicodereply": bridge.ReplyServerPrompt(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-consoleprint"></a>

[Українська](UO-Commands-05#entry-api-uo-consoleprint) · [Русский](RU-UO-Commands-05#entry-api-uo-consoleprint) · [English](EN-UO-Commands-04#entry-api-uo-consoleprint) · [Deutsch](DE-UO-Commands-04#entry-api-uo-consoleprint) · [Français](FR-UO-Commands-04#entry-api-uo-consoleprint) · [Italiano](IT-UO-Commands-04#entry-api-uo-consoleprint) · [Español](ES-UO-Commands-04#entry-api-uo-consoleprint) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-consoleprint) · [日本語](JA-UO-Commands-05#entry-api-uo-consoleprint) · [한국어](KO-UO-Commands-04#entry-api-uo-consoleprint)

<a name="entry-api-uo-consoleprint-uoconsoleprint"></a>
## UO.ConsolePrint

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-consoleprint-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ConsolePrint(object? msg);
```

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.

<a name="entry-api-uo-consoleprint-parameter"></a>
### Parameter

<a name="entry-api-uo-consoleprint-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="entry-api-uo-consoleprint-verhalten"></a>
### Verhalten

- Die Nachricht wird im unteren linken Bereich des Spielfensters und im lokalen Protokoll angezeigt. Eine Kopie ist im Ausgang IDE verfügbar. Aktivieren Sie im allgemeinen Protokoll des Managers den Skriptnachrichtenfilter: Der Eintrag ist ohne das Spielfenster verfügbar. Der Nachrichtenfilter des Serversystems wählt solche Datensätze nicht aus. Das Netzwerk-Sprachpaket wird nicht gesendet. Für die Inschrift über dem Kopf steht UO.CharPrint.
- `UO.Print` fügt einen neuen Eintrag zum Spielnachrichtenprotokoll hinzu: Lesen oder speichern Sie zuerst die gewünschte Suchzeichenfolge/das gewünschte Suchergebnis und zeichnen Sie dann die Diagnosemeldung auf. Zeichnen Sie in einer schnellen Schleife Nachrichten auf, wenn Änderungen auftreten, und nicht bei jeder Iteration.
- Ohne Farbe wird hue 0x03B2 verwendet. UO.Print(text, color) akzeptiert zuerst Text; UO.ColorPrint(color, text) – Farbe zuerst.
- Trotz der Konsole im Namen handelt es sich hierbei um dieselbe lokale Spielausgabe und nicht um ein separates Windows-Terminal.
- [UO.Print](DE-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](DE-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](DE-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](DE-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-consoleprint-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-consoleprint-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung und hat keinen Rückgabewert (`void`). Der Meldungstext steht direkt im Aufruf.

```csharp
UO.ConsolePrint("Hello from C#");
```

<a name="entry-api-uo-consoleprint-1-kurzbericht--direktes-drehbuch"></a>
#### 1. Kurzbericht – direktes Drehbuch

**Parameter und Ablauf:**

- verarbeitet=12 — Demo-Anzahl der bereits verarbeiteten Elemente. Convert.ToString wandelt es in einen String um. In diesem Beispiel wird nur eine Zahl gemeldet. Die Objekte selbst werden nicht übertragen.

```csharp
var processed = 12;
UO.ConsolePrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-consoleprint-2-überlastungswarnung--skriptfunktion"></a>
#### 2. Überlastungswarnung – Skriptfunktion

**Parameter und Ablauf:**

- Das Gewicht und das Maximum des Zeichens werden gelesen. Ein Null-/unbekanntes Maximum gilt nicht als Überlastung. Wenn Gewicht >= Maximum, wird eine Zeile gedruckt und Main endet; Gegenstände werden nicht weggeworfen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ConsolePrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-consoleprint-3-nur-gewichtungsänderungen-melden--skriptklasse"></a>
#### 3. Nur Gewichtungsänderungen melden – Skriptklasse

**Parameter und Ablauf:**

- Main merkt sich das Gewicht, wartet 1000 Millisekunden und ruft das vollständig deklarierte ReportWeight auf. Der Assistent druckt nur, wenn sich das Gewicht geändert hat, und gibt das neue Gewicht für die nächste Überprüfung zurück. Es erzeugt selbst keine Endlosschleife.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ConsolePrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-consoleprint-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-consoleprint-uoconsoleprintmsg--uoconsoleprintany"></a>
#### `UO.ConsolePrint(msg)` — `UO.ConsolePrint(Any)`

**Parameter:** `msg` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ConsolePrint`](DE-Runtime-Helpers-2#helper-22d94c2148dcd0f6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](DE-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ConsolePrint(InjectionValue msg) => bridge.Print(msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-containerof"></a>

[Українська](UO-Commands-05#entry-api-uo-containerof) · [Русский](RU-UO-Commands-05#entry-api-uo-containerof) · [English](EN-UO-Commands-04#entry-api-uo-containerof) · [Deutsch](DE-UO-Commands-04#entry-api-uo-containerof) · [Français](FR-UO-Commands-04#entry-api-uo-containerof) · [Italiano](IT-UO-Commands-04#entry-api-uo-containerof) · [Español](ES-UO-Commands-04#entry-api-uo-containerof) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-containerof) · [日本語](JA-UO-Commands-05#entry-api-uo-containerof) · [한국어](KO-UO-Commands-04#entry-api-uo-containerof)

<a name="entry-api-uo-containerof-uocontainerof"></a>
## UO.ContainerOf

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-containerof-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.ContainerOf(object? name);
```

Liest das unmittelbare übergeordnete Element des Elements.

<a name="entry-api-uo-containerof-parameter"></a>
### Parameter

- `name` – Seriell/ID eines bestimmten Objekts: int, Dezimal-/Hex-Zeichenfolge oder Set-Alias ​​self, backpack, lasttarget, lastobject oder Name AddObject. Dies ist nicht graphic/type.

<a name="entry-api-uo-containerof-rückgabewert"></a>
### Rückgabewert

string der Form „0x40001234“ – serial des Container-/Charakterbesitzers. Für einen Gegenstand am Boden ist es entweder „0x00000000“ oder „0xFFFFFFFF“. Für unbekannten Namen/Objekt oder Mobil – „0x00000000“. Es ist nicht das graphic des Containers, nicht das ID des Elements selbst und nicht der Root-Besitzer des verschachtelten Beutels.

<a name="entry-api-uo-containerof-verhalten"></a>
### Verhalten

- Das Containerfeld eines lokalen Elements wird ohne rekursives Durchlaufen und Aufrufen des Servers gelesen. Überprüfen Sie „Exists“, bevor Sie ein Nullergebnis interpretieren. Ground verwendet zwei gültige Darstellungen.

<a name="entry-api-uo-containerof-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-containerof-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ContainerOf("backpack");
UO.Print("ContainerOf: " + Convert.ToString(result));
```

<a name="entry-api-uo-containerof-1-finden-sie-den-container-eines-elements-heraus--direktes-skript"></a>
#### 1. Finden Sie den Container eines Elements heraus – direktes Skript

**Parameter und Ablauf:**

- Element ist serial des gefundenen Stapels. type=0x0EED wird nur von FindType übertragen.
- Das übergeordnete Element bezeichnet den tatsächlichen Rucksack, nicht das Zeichen, das den Rucksack enthält.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.ContainerOf(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-containerof-2-finden-sie-den-besitzer-des-rucksacks-heraus--skriptfunktion"></a>
#### 2. Finden Sie den Besitzer des Rucksacks heraus – Skriptfunktion

**Parameter und Ablauf:**

- Das Argument ist der Rucksack selbst.
- Das übergeordnete Element des ausgerüsteten Rucksacks ist der serial des Charakters.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bag = UO.GetSerial("backpack");
    if (Truth(UO.Exists(bag)))
    {
        UO.Print(Convert.ToString(UO.ContainerOf(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-containerof-3-element-vor-ort-prüfen--skriptklasse"></a>
#### 3. Element vor Ort prüfen – Skriptklasse

**Parameter und Ablauf:**

- GetContent("ground") ergibt ID Gegenstände außerhalb von Containern.
- Beide Grundstücksdarstellungen sind gültig. Ein Null-Elternteil ohne Exists reicht nicht aus, um auf die Position eines Elements zu schließen.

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
        var items = UO.GetContent("ground");
        if (Truth(ArrayLength(items) > 0))
        {
            var item = items[0];
            if (Truth(UO.Exists(item)))
            {
                UO.Print(Convert.ToString(UO.ContainerOf(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-containerof-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-containerof-uocontainerofname--uocontainerofany"></a>
#### `UO.ContainerOf(name)` — `UO.ContainerOf(Any)`

**Parameter:** `name` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ContainerOf`](DE-Runtime-Helpers-4#helper-41e73c232bfdd3f0).
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](DE-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(name, out int id)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](DE-Runtime-Helpers-6#helper-63d13feedcdef39f): `bridge.ContainerOf(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string ContainerOf(InjectionValue name)

        {

            if (TryGetObject(name, out int id))

            {

                var containerId = bridge.ContainerOf(id);

                if (containerId < 0)

                    return "0xFFFFFFFF";



                return $"0x{containerId:X8}";

            }



            return "0x00000000";

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-containeroff"></a>

[Українська](UO-Commands-05#entry-api-uo-containeroff) · [Русский](RU-UO-Commands-05#entry-api-uo-containeroff) · [English](EN-UO-Commands-04#entry-api-uo-containeroff) · [Deutsch](DE-UO-Commands-04#entry-api-uo-containeroff) · [Français](FR-UO-Commands-04#entry-api-uo-containeroff) · [Italiano](IT-UO-Commands-04#entry-api-uo-containeroff) · [Español](ES-UO-Commands-04#entry-api-uo-containeroff) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-containeroff) · [日本語](JA-UO-Commands-05#entry-api-uo-containeroff) · [한국어](KO-UO-Commands-04#entry-api-uo-containeroff)

<a name="entry-api-uo-containeroff-uocontaineroff"></a>
## UO.ContainerOff

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-containeroff-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ContainerOff();
```

Setzt den angegebenen empfangenden Laufzeitcontainer zurück.

<a name="entry-api-uo-containeroff-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-containeroff-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-containeroff-verhalten"></a>
### Verhalten

- Ruft UnsetReceivingContainer auf und schreibt State.ReceivingContainer=0. Die folgenden Grab-Vorgänge ohne explizite Zuweisung verwenden den Rucksack, sofern einer verfügbar ist. Elemente werden nicht verschoben und das Containerfenster wird nicht geschlossen.

<a name="entry-api-uo-containeroff-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-containeroff-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ContainerOff");
UO.ContainerOff();
```

<a name="entry-api-uo-containeroff-1-zuweisung-zurücksetzen--direktskript"></a>
#### 1. Zuweisung zurücksetzen – Direktskript

**Parameter und Ablauf:**

- Der Zustand ReceivingContainer wird zu 0.

```csharp
UO.ContainerOff();
```

<a name="entry-api-uo-containeroff-2-nach-zuweisung-zurücksetzen--script-funktion"></a>
#### 2. Nach Zuweisung zurücksetzen – Script-Funktion

**Parameter und Ablauf:**

- Die Zuweisung wird gelöscht; Durch die Aktion wird der Inhalt nicht verschoben.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetReceivingContainer("backpack");
    UO.ContainerOff();
    return null;
}
```

<a name="entry-api-uo-containeroff-3-zurücksetzen--skriptklasse"></a>
#### 3. Zurücksetzen – Skriptklasse

**Parameter und Ablauf:**

- Der Nullzustand ermöglicht ein wiederholtes Zurücksetzen.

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
        UO.ContainerOff();
        UO.ContainerOff();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-containeroff-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-containeroff-uocontaineroff--uocontaineroff"></a>
#### `UO.ContainerOff()` — `UO.ContainerOff()`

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


<a name="entry-api-uo-convertintegertoflags"></a>

[Українська](UO-Commands-05#entry-api-uo-convertintegertoflags) · [Русский](RU-UO-Commands-05#entry-api-uo-convertintegertoflags) · [English](EN-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Deutsch](DE-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Français](FR-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Italiano](IT-UO-Commands-04#entry-api-uo-convertintegertoflags) · [Español](ES-UO-Commands-04#entry-api-uo-convertintegertoflags) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-convertintegertoflags) · [日本語](JA-UO-Commands-05#entry-api-uo-convertintegertoflags) · [한국어](KO-UO-Commands-05#entry-api-uo-convertintegertoflags)

<a name="entry-api-uo-convertintegertoflags-uoconvertintegertoflags"></a>
## UO.ConvertIntegerToFlags

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-convertintegertoflags-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ConvertIntegerToFlags(object? group, object? value);
```

Analysiert eine numerische Maske von Kachelflags in ein Array von Aufzählungsnamen TileFlag.

<a name="entry-api-uo-convertintegertoflags-parameter"></a>
### Parameter

- `group` – int: nur 1 oder 2 ermöglichen die Konvertierung; Jeder andere Wert führt zu einem leeren Array.
- `value` – Eine Maske, die Arg in ein vorzeichenbehaftetes 32-Bit int umwandelt, dann führt die Brücke zu ulong. Für Flags mit hohem 64-Bit behält diese Form nicht die vollständige Maske bei.

<a name="entry-api-uo-convertintegertoflags-rückgabewert"></a>
### Rückgabewert

Array von Zeichenfolgen mit dem Namen ungleich Null TileFlag, deren Bits vollständig in der Maske vorhanden sind. Die Maske 0 erzeugt ein leeres Array.

<a name="entry-api-uo-convertintegertoflags-verhalten"></a>
### Verhalten

- Die Gruppen 1 und 2 verwenden dieselbe Enum.GetValues<TileFlag> und nicht unterschiedliche Verzeichnisse. Dies ist eine lokale Maskentransformation; Kacheldaten werden nicht angefordert.
- Die API-Registrierung verwendet object?, aber der Arg(1)-Dispatcher sendet int. Das negative int-Zeichen wird erweitert, wenn es in ulong umgewandelt wird. GetTileFlags gibt außerdem nur die niedrigen 32-Bits mit Vorzeichen zurück. int: Dieses kompatible Paar stellt nicht den vollständigen 64-Bit-Kacheldatenvertrag bereit.

<a name="entry-api-uo-convertintegertoflags-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-convertintegertoflags-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ConvertIntegerToFlags(1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-convertintegertoflags-1-nullmaske--direktes-skript"></a>
#### 1. Nullmaske – direktes Skript

**Parameter und Ablauf:**

- In der Maske 0 ist kein Flag ungleich Null vorhanden.

```csharp
var flags = UO.ConvertIntegerToFlags(1,0);
UO.Print(Convert.ToString(ArrayLength(flags)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-convertintegertoflags-2-low-bit-maske--skriptfunktion"></a>
#### 2. Low-Bit-Maske – Skriptfunktion

**Parameter und Ablauf:**

- Das Array enthält die echten Namen TileFlag der ausgewählten Maske.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var flags = UO.ConvertIntegerToFlags(2, 1);
    for (int i = (int)(0); i <= ArrayLength(flags) - 1; i += (int)(1))
    {
        UO.Print(flags[i]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-convertintegertoflags-3-ungültige-gruppe--skriptklasse"></a>
#### 3. Ungültige Gruppe – Skriptklasse

**Parameter und Ablauf:**

- Gruppe 0 wird von diesem Befehl nicht akzeptiert und gibt ein leeres Array zurück.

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
        var flags = UO.ConvertIntegerToFlags(0, 1);
        UO.Print(Convert.ToString(ArrayLength(flags)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-convertintegertoflags-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-convertintegertoflags-uoconvertintegertoflagsgroup-value--uoconvertintegertoflagsanyany"></a>
#### `UO.ConvertIntegerToFlags(group, value)` — `UO.ConvertIntegerToFlags(Any,Any)`

**Parameter:** `group` (Any), `value` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-065d99dba11b5a67).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConvertTileFlags`](DE-Runtime-Helpers-4#helper-4f3ffd1ca16b0ca3): `bridge.ConvertTileFlags(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "convertintegertoflags":

                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))

                        .Select(flag => new InjectionValue(flag)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-count"></a>

[Українська](UO-Commands-05#entry-api-uo-count) · [Русский](RU-UO-Commands-05#entry-api-uo-count) · [English](EN-UO-Commands-04#entry-api-uo-count) · [Deutsch](DE-UO-Commands-04#entry-api-uo-count) · [Français](FR-UO-Commands-05#entry-api-uo-count) · [Italiano](IT-UO-Commands-04#entry-api-uo-count) · [Español](ES-UO-Commands-04#entry-api-uo-count) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-count) · [日本語](JA-UO-Commands-05#entry-api-uo-count) · [한국어](KO-UO-Commands-05#entry-api-uo-count)

<a name="entry-api-uo-count-uocount"></a>
## UO.Count

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-count-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Count(object? @type);
int UO.Count(object? @type, object? color);
int UO.Count(object? @type, object? color, object? container);
```

Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.

<a name="entry-api-uo-count-parameter"></a>
### Parameter

- `type` – Grafik/type eines Artikels (z. B. 0x0EED), nicht serial. -1 oder 0xFFFF – jedes type.
- `color` – Farbton des Artikels; -1 oder 0xFFFF – jede Farbe. In Count(type) und CountGround(type) ist der Standardwert 1.
- `container` – In Count(type,Farbe,Container): my oder numerisch -1 – alle Gegenstände, deren Stammbesitzer self ist (einschließlich Ausrüstung und verschachtelte Taschen); backpack/serial – der Inhalt des angegebenen Containers ist rekursiv; UO.Ground(), explizit 0/"0", ground oder 1 – Gegenstände und Mobilgeräte am Boden. In CountEx bedeuten die Ziffern -1 und 0xFFFFFFFF auch Grund, aber das konkrete serial bedeutet nur direkten Inhalt. CountEx nimmt backpack und benennt AddObject; Unbekannter Name verursacht Skriptfehler. Überprüfen Sie das resultierende serial vor dem Aufruf: Eine explizite Null wählt den Boden und nicht den fehlenden Container aus.

<a name="entry-api-uo-count-rückgabewert"></a>
### Rückgabewert

int – Summe max(1, Menge) der gefundenen Elemente; Jedes Mobiltelefon fügt 1 hinzu. 0 keine Übereinstimmungen. Dabei handelt es sich um die Anzahl der Einheiten, nicht um die Anzahl der Stapel. FindItem, FindCount, FindFullQuantity und GetFoundItems werden gleichzeitig aktualisiert.

<a name="entry-api-uo-count-verhalten"></a>
### Verhalten

- Count sucht mit einem oder zwei Argumenten nach Gegenständen, die self gehören, einschließlich Ausrüstung und verschachtelten Taschen. CountGround sucht immer nach Grundstücken, einschließlich passender Mobiles, jedoch ohne self.
- Count(type,Farbe,serial) umgeht verschachtelte Taschen, CountEx(type,Farbe,serial) – nur direkte Inhalte. Die Einschränkungen FindDistance/FindVertical gelten für Land; Ignore gilt für gefundene Objekte.
- Das Ergebnis hängt vom Inhalt der bereits erhaltenen Behälter ab. Es erfolgt keine automatische Öffnung oder Serveranfrage für eine vollständige Inventur.

<a name="entry-api-uo-count-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-count-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Count(0x0EED, -1, "backpack");
UO.Print("Count: " + Convert.ToString(result));
```

<a name="entry-api-uo-count-1-goldeinheiten-berechnen--direktes-skript"></a>
#### 1. Goldeinheiten berechnen – direktes Skript

**Parameter und Ablauf:**

- type=0x0EED, Farbe=-1. Bereich - Rucksack; Berücksichtigen Sie den Rekursivitätsunterschied Count/CountEx.
- Ein Fuß von 1000 Stricheinheiten = 1000, nicht 1.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="entry-api-uo-count-2-einheiten-und-anzahl-der-objekte-getrennt-anzeigen--skriptfunktion"></a>
#### 2. Einheiten und Anzahl der Objekte getrennt anzeigen – Skriptfunktion

**Parameter und Ablauf:**

- FindCount wird unmittelbar nach Count gelesen, vor einer weiteren Suche.
- Zwei Stapel von 50 ergeben 2 Gegenstände und 100 Einheiten.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var units = UO.Count(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="entry-api-uo-count-3-fahren-sie-nur-fort-wenn-genügend-menge-vorhanden-ist--szenarioklasse"></a>
#### 3. Fahren Sie nur fort, wenn genügend Menge vorhanden ist – Szenarioklasse

**Parameter und Ablauf:**

- 100 ist in diesem Beispiel der Einheitenschwellenwert.
- Hierbei handelt es sich um eine Snapshot-Prüfung, nicht um eine Reservierung von Artikeln. Die Mengen können sich zwischen Überprüfung und Übertragung ändern.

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
        var units = UO.Count(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-count-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-count-uocounttype--uocountany"></a>
#### `UO.Count(type)` — `UO.Count(Any)`

**Parameter:** `type` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](DE-Runtime-Helpers-6#helper-65026387df1d63d1).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](DE-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), -1, -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type) 

            => Count(ResolveType(type), -1, -1);
```

<a name="entry-api-uo-count-uocounttype-color--uocountanyany"></a>
#### `UO.Count(type, color)` — `UO.Count(Any,Any)`

**Parameter:** `type` (Any), `color` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](DE-Runtime-Helpers-8#helper-86286c7d9d442e61).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](DE-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), NumberConversions.ToInt(color), 0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color) 

            => Count(ResolveType(type), NumberConversions.ToInt(color), 0);
```

<a name="entry-api-uo-count-uocounttype-color-container--uocountanyanyany"></a>
#### `UO.Count(type, color, container)` — `UO.Count(Any,Any,Any)`

**Parameter:** `type` (Any), `color` (Any), `container` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Count`](DE-Runtime-Helpers-3#helper-3a9452d01780895a).
- [`InjectionScript.Runtime.InjectionApiUO.Count`](DE-Runtime-Helpers-7#helper-73a4608ab82c8f8d): `Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertContainer`](DE-Runtime-Helpers-E#helper-e8f71ea40db7e56e): `ConvertContainer(container)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Count(InjectionValue type, InjectionValue color, InjectionValue container)

            => Count(ResolveType(type), NumberConversions.ToInt(color), ConvertContainer(container));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-countground"></a>

[Українська](UO-Commands-05#entry-api-uo-countground) · [Русский](RU-UO-Commands-05#entry-api-uo-countground) · [English](EN-UO-Commands-04#entry-api-uo-countground) · [Deutsch](DE-UO-Commands-04#entry-api-uo-countground) · [Français](FR-UO-Commands-05#entry-api-uo-countground) · [Italiano](IT-UO-Commands-04#entry-api-uo-countground) · [Español](ES-UO-Commands-04#entry-api-uo-countground) · [繁體中文](ZH-TW-UO-Commands-04#entry-api-uo-countground) · [日本語](JA-UO-Commands-05#entry-api-uo-countground) · [한국어](KO-UO-Commands-05#entry-api-uo-countground)

<a name="entry-api-uo-countground-uocountground"></a>
## UO.CountGround

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-countground-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.CountGround(object? @type);
int UO.CountGround(object? @type, object? color);
```

Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.

<a name="entry-api-uo-countground-parameter"></a>
### Parameter

- `type` – Grafik/type eines Artikels (z. B. 0x0EED), nicht serial. -1 oder 0xFFFF – jedes type.
- `color` – Farbton des Artikels; -1 oder 0xFFFF – jede Farbe. In Count(type) und CountGround(type) ist der Standardwert 1.

<a name="entry-api-uo-countground-rückgabewert"></a>
### Rückgabewert

int – Summe max(1, Menge) der gefundenen Elemente; Jedes Mobiltelefon fügt 1 hinzu. 0 keine Übereinstimmungen. Dabei handelt es sich um die Anzahl der Einheiten, nicht um die Anzahl der Stapel. FindItem, FindCount, FindFullQuantity und GetFoundItems werden gleichzeitig aktualisiert.

<a name="entry-api-uo-countground-verhalten"></a>
### Verhalten

- Count sucht mit einem oder zwei Argumenten nach Gegenständen, die self gehören, einschließlich Ausrüstung und verschachtelten Taschen. CountGround sucht immer nach Grundstücken, einschließlich passender Mobiles, jedoch ohne self.
- Count(type,Farbe,serial) umgeht verschachtelte Taschen, CountEx(type,Farbe,serial) – nur direkte Inhalte. Die Einschränkungen FindDistance/FindVertical gelten für Land; Ignore gilt für gefundene Objekte.
- Das Ergebnis hängt vom Inhalt der bereits erhaltenen Behälter ab. Es erfolgt keine automatische Öffnung oder Serveranfrage für eine vollständige Inventur.

<a name="entry-api-uo-countground-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-countground-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.CountGround(0x0EED, -1);
UO.Print("CountGround: " + Convert.ToString(result));
```

<a name="entry-api-uo-countground-1-goldeinheiten-berechnen--direktes-skript"></a>
#### 1. Goldeinheiten berechnen – direktes Skript

**Parameter und Ablauf:**

- type=0x0EED, Farbe=-1. Fläche ist das Land neben dem Charakter.
- Ein Fuß von 1000 Stricheinheiten = 1000, nicht 1.

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

<a name="entry-api-uo-countground-2-einheiten-und-anzahl-der-objekte-getrennt-anzeigen--skriptfunktion"></a>
#### 2. Einheiten und Anzahl der Objekte getrennt anzeigen – Skriptfunktion

**Parameter und Ablauf:**

- FindCount wird unmittelbar nach Count gelesen, vor einer weiteren Suche.
- Zwei Stapel von 50 ergeben 2 Gegenstände und 100 Einheiten.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var units = UO.CountGround(0x0EED, -1);
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="entry-api-uo-countground-3-fahren-sie-nur-fort-wenn-genügend-menge-vorhanden-ist--szenarioklasse"></a>
#### 3. Fahren Sie nur fort, wenn genügend Menge vorhanden ist – Szenarioklasse

**Parameter und Ablauf:**

- 100 ist in diesem Beispiel der Einheitenschwellenwert.
- Hierbei handelt es sich um eine Snapshot-Prüfung, nicht um eine Reservierung von Artikeln. Die Mengen können sich zwischen Überprüfung und Übertragung ändern.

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
        var units = UO.CountGround(0x0EED, -1);
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-countground-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-countground-uocountgroundtype--uocountgroundany"></a>
#### `UO.CountGround(type)` — `UO.CountGround(Any)`

**Parameter:** `type` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](DE-Runtime-Helpers-E#helper-e0d32a58ab49360d).
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](DE-Runtime-Helpers-E#helper-e87bdd60496176ca): `CountGround(type, new InjectionValue(-1))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type)

            => CountGround(type, new InjectionValue(-1));
```

<a name="entry-api-uo-countground-uocountgroundtype-color--uocountgroundanyany"></a>
#### `UO.CountGround(type, color)` — `UO.CountGround(Any,Any)`

**Parameter:** `type` (Any), `color` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.CountGround`](DE-Runtime-Helpers-E#helper-e87bdd60496176ca).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Count`](DE-Runtime-Helpers-B#helper-b5c773b691289aa8): `bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int CountGround(InjectionValue type, InjectionValue color)

            => bridge.Count(ResolveType(type), NumberConversions.ToInt(color), 1);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


