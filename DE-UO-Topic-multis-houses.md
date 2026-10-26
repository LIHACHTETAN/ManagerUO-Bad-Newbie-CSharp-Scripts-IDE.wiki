[Українська](UO-Topic-multis-houses) · [Русский](RU-UO-Topic-multis-houses) · [English](EN-UO-Topic-multis-houses) · [Deutsch](DE-UO-Topic-multis-houses) · [Français](FR-UO-Topic-multis-houses) · [Italiano](IT-UO-Topic-multis-houses) · [Español](ES-UO-Topic-multis-houses) · [繁體中文](ZH-TW-UO-Topic-multis-houses) · [日本語](JA-UO-Topic-multis-houses) · [한국어](KO-UO-Topic-multis-houses)

# Multis & Häuser

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Zusammengesetzte Objekte der Welt: Häuser und andere Multis, ihre Teile und Position auf der Karte.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| GetMultis | [UO.GetMultis](DE-UO-Topic-multis-houses#uogetmultis-1) |
| Multi Parts | [UO.GetMultiAllParts](DE-UO-Topic-multis-houses#uogetmultiallparts-1) |
| Parts at Position | [UO.GetMultiPartsAtPosition](DE-UO-Topic-multis-houses#uogetmultipartsatposition) |
| IsHouse | [UO.IsHouse](DE-UO-Topic-multis-houses#uoishouse) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Multis / Häuser

[UO.GetMultis](DE-UO-Topic-multis-houses#uogetmultis-1) · [UO.GetMultiAllParts](DE-UO-Topic-multis-houses#uogetmultiallparts-1) · [UO.GetMultiPartsAtPosition](DE-UO-Topic-multis-houses#uogetmultipartsatposition) · [UO.IsHouse](DE-UO-Topic-multis-houses#uoishouse)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.GetMultis

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-multis-houses#uogetmultis-1)

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.GetMultiAllParts

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-multis-houses#uogetmultiallparts-1)

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Vollständige Befehlsreferenz

---

<a name="uo-getmultiallparts"></a>
## UO.GetMultiAllParts

[Українська](UO-Topic-multis-houses#uogetmultiallparts-1) · [Русский](RU-UO-Topic-multis-houses#uogetmultiallparts-1) · [English](EN-UO-Topic-multis-houses#uogetmultiallparts-1) · [Deutsch](DE-UO-Topic-multis-houses#uogetmultiallparts-1) · [Français](FR-UO-Topic-multis-houses#uogetmultiallparts-1) · [Italiano](IT-UO-Topic-multis-houses#uogetmultiallparts-1) · [Español](ES-UO-Topic-multis-houses#uogetmultiallparts-1) · [繁體中文](ZH-TW-UO-Topic-multis-houses#uogetmultiallparts-1) · [日本語](JA-UO-Topic-multis-houses#uogetmultiallparts-1) · [한국어](KO-UO-Topic-multis-houses#uogetmultiallparts-1)

<a name="uo-getmultiallparts-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetMultiAllParts(object? multiID);
```

Liest Aufzeichnungen einer Komponente eines Hauses.

<a name="uo-getmultiallparts-parameter"></a>
### Parameter

- `multiID` – Seriell/ID eines bestimmten Objekts: int, Dezimal-/Hex-Zeichenfolge oder Set-Alias ​​self, backpack, lasttarget, lastobject oder Name AddObject. Dies ist nicht graphic/type. Es sollte ID zu Hause in HouseManager geladen sein.

<a name="uo-getmultiallparts-rückgabewert"></a>
### Rückgabewert

Array<Array<int>>. Jede Zeile enthält 9 Felder: [0] graphic/type Komponenten, [1] hue, [2] Welt X, [3] Welt Y, [4] Welt Z, [5] multiOffsetX – Offset X von Multi, [6] multiOffsetY – Offset Y, [7] multiOffsetZ – Offset Z, [8] multiSerial - serial zu Hause. Keine Komponenten – leeres Array. Grafik ist nicht ID; Die einzelnen statischen Komponenten haben hier keine eigene serial.

<a name="uo-getmultiallparts-verhalten"></a>
### Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array – Array mit Indizes beginnend bei 0. Speichern Sie es in var, überprüfen Sie ArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie „Exists(serial)“, bevor Sie Maßnahmen ergreifen.
- Es werden die bekannten, nicht gelöschten Komponenten HouseManager zurückgegeben. Separate statische Karten und Grundstücke sind in dieser Liste nicht enthalten. Zeilen sind eine Momentaufnahme; Eine feste Reihenfolge oder Z-Sortierung wird nicht versprochen.

<a name="uo-getmultiallparts-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getmultiallparts-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

```csharp
var multis = (object?[])UO.GetMultis();
if (multis.Length > 0) {
    var parts = (object?[])UO.GetMultiAllParts(multis[0]);
    UO.Print("Parts: " + parts.Length);
}
```

<a name="uo-getmultiallparts-1-komponenten-zählen--direktes-skript"></a>
#### 1. Komponenten zählen – direktes Skript

**Parameter und Ablauf:**

- Zunächst wird ein beladenes Haus ausgewählt.
- Die Länge ist die Anzahl der Komponenten, nicht deren Höhe oder die Anzahl der Häuser.

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmultiallparts-2-lesen-sie-graphic-und-position-der-ersten-komponente--skriptfunktion"></a>
#### 2. Lesen Sie graphic und Position der ersten Komponente – Skriptfunktion

**Parameter und Ablauf:**

- parts[0] ist die erste Zeile des Arrays. Ihr [0] – type, [2]/[3]/[4] – Welt X/Y/Z.
- Die Indizes [5]/[6]/[7] enthalten stattdessen relative Offsets.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var houses = UO.GetMultis();
    if (Truth(ArrayLength(houses) == 0))
    {
        return null;
    }

    var parts = UO.GetMultiAllParts(houses[0]);
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmultiallparts-3-traverse-komponenten-und-ausgabebesitzer--skriptklasse"></a>
#### 3. Traverse-Komponenten und Ausgabebesitzer – Skriptklasse

**Parameter und Ablauf:**

- [8] ist serial zu Hause, [7] ist der Offset von Z Komponenten.
- Übergeben Sie Teil[0] nicht an einen Befehl, der zu Hause serial erwartet: Das ist graphic einer separaten Komponente.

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
        var houses = UO.GetMultis();
        if (Truth(ArrayLength(houses) == 0))
        {
            return null;
        }

        var parts = UO.GetMultiAllParts(houses[0]);
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmultiallparts-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getmultiallparts-uogetmultiallpartsmultiid--uogetmultiallpartsany"></a>
#### `UO.GetMultiAllParts(multiID)` — `UO.GetMultiAllParts(Any)`

**Parameter:** `multiID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a77295c6341adaf1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiAllParts`](DE-Runtime-Helpers-B#helper-b43c0e81f545fcfc): `bridge.GetMultiAllParts(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getmultiallparts":

                    return new InjectionValue((bridge.GetMultiAllParts(Arg(0)) ?? Array.Empty<int[]>())

                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmultipartsatposition"></a>
## UO.GetMultiPartsAtPosition

[Українська](UO-Topic-multis-houses#uogetmultipartsatposition) · [Русский](RU-UO-Topic-multis-houses#uogetmultipartsatposition) · [English](EN-UO-Topic-multis-houses#uogetmultipartsatposition) · [Deutsch](DE-UO-Topic-multis-houses#uogetmultipartsatposition) · [Français](FR-UO-Topic-multis-houses#uogetmultipartsatposition) · [Italiano](IT-UO-Topic-multis-houses#uogetmultipartsatposition) · [Español](ES-UO-Topic-multis-houses#uogetmultipartsatposition) · [繁體中文](ZH-TW-UO-Topic-multis-houses#uogetmultipartsatposition) · [日本語](JA-UO-Topic-multis-houses#uogetmultipartsatposition) · [한국어](KO-UO-Topic-multis-houses#uogetmultipartsatposition)

<a name="uo-getmultipartsatposition-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetMultiPartsAtPosition(object? x, object? y);
```

Liest die Komponenten von Häusern in der angegebenen Weltzelle.

<a name="uo-getmultipartsatposition-parameter"></a>
### Parameter

- `x` – Welt-X-Koordinate der aktuellen Kartenzelle, nicht der Versatz innerhalb des Hauses.
- `y` — Weltkoordinate Y der Zelle. Die Komponenten aller beladenen Häuser in dieser Zelle werden auf allen Z-Höhen zurückgegeben.

<a name="uo-getmultipartsatposition-rückgabewert"></a>
### Rückgabewert

Array<Array<int>>. Jede Zeile enthält 9 Felder: [0] graphic/type Komponenten, [1] hue, [2] Welt X, [3] Welt Y, [4] Welt Z, [5] multiOffsetX – Offset X von Multi, [6] multiOffsetY – Offset Y, [7] multiOffsetZ – Offset Z, [8] multiSerial - serial zu Hause. Keine Komponenten – leeres Array. Grafik ist nicht ID; Die einzelnen statischen Komponenten haben hier keine eigene serial.

<a name="uo-getmultipartsatposition-verhalten"></a>
### Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array – Array mit Indizes beginnend bei 0. Speichern Sie es in var, überprüfen Sie ArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie „Exists(serial)“, bevor Sie Maßnahmen ergreifen.
- Es werden die bekannten, nicht gelöschten Komponenten HouseManager zurückgegeben. Separate statische Karten und Grundstücke sind in dieser Liste nicht enthalten. Zeilen sind eine Momentaufnahme; Eine feste Reihenfolge oder Z-Sortierung wird nicht versprochen.

<a name="uo-getmultipartsatposition-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getmultipartsatposition-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmultipartsatposition-1-komponenten-zählen--direktes-skript"></a>
#### 1. Komponenten zählen – direktes Skript

**Parameter und Ablauf:**

- X/Y – die aktuelle Position des Charakters.
- Die Länge ist die Anzahl der Komponenten, nicht deren Höhe oder die Anzahl der Häuser.

```csharp
var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmultipartsatposition-2-lesen-sie-graphic-und-position-der-ersten-komponente--skriptfunktion"></a>
#### 2. Lesen Sie graphic und Position der ersten Komponente – Skriptfunktion

**Parameter und Ablauf:**

- parts[0] ist die erste Zeile des Arrays. Ihr [0] – type, [2]/[3]/[4] – Welt X/Y/Z.
- Die Indizes [5]/[6]/[7] enthalten stattdessen relative Offsets.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmultipartsatposition-3-traverse-komponenten-und-ausgabebesitzer--skriptklasse"></a>
#### 3. Traverse-Komponenten und Ausgabebesitzer – Skriptklasse

**Parameter und Ablauf:**

- [8] ist serial zu Hause, [7] ist der Offset von Z Komponenten.
- Übergeben Sie Teil[0] nicht an einen Befehl, der zu Hause serial erwartet: Das ist graphic einer separaten Komponente.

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
        var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmultipartsatposition-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getmultipartsatposition-uogetmultipartsatpositionx-y--uogetmultipartsatpositionanyany"></a>
#### `UO.GetMultiPartsAtPosition(x, y)` — `UO.GetMultiPartsAtPosition(Any,Any)`

**Parameter:** `x` (Any), `y` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a5a455f20bc891e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiPartsAtPosition`](DE-Runtime-Helpers-D#helper-db7518b811eda830): `bridge.GetMultiPartsAtPosition(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getmultipartsatposition":

                    return new InjectionValue((bridge.GetMultiPartsAtPosition(Arg(0), Arg(1)) ?? Array.Empty<int[]>())

                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmultis"></a>
## UO.GetMultis

[Українська](UO-Topic-multis-houses#uogetmultis-1) · [Русский](RU-UO-Topic-multis-houses#uogetmultis-1) · [English](EN-UO-Topic-multis-houses#uogetmultis-1) · [Deutsch](DE-UO-Topic-multis-houses#uogetmultis-1) · [Français](FR-UO-Topic-multis-houses#uogetmultis-1) · [Italiano](IT-UO-Topic-multis-houses#uogetmultis-1) · [Español](ES-UO-Topic-multis-houses#uogetmultis-1) · [繁體中文](ZH-TW-UO-Topic-multis-houses#uogetmultis-1) · [日本語](JA-UO-Topic-multis-houses#uogetmultis-1) · [한국어](KO-UO-Topic-multis-houses#uogetmultis-1)

<a name="uo-getmultis-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetMultis();
```

Liste der geladenen Objekte, die vom Client als Home/Multi erkannt wurden.

<a name="uo-getmultis-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getmultis-rückgabewert"></a>
### Rückgabewert

Array<int> ist serial von Weltelementen, für die IsHouse 1 zurückgibt. Ein leeres Array, wenn keine solchen Objekte vorhanden sind. Dies sind ID Häuser, keine Liste von Grafikkomponenten, keine Koordinaten und keine Liste aller Häuser auf dem Server.

<a name="uo-getmultis-verhalten"></a>
### Verhalten

- Vom Client bereits heruntergeladene Daten werden gelesen. Der Befehl öffnet nicht den Container, verschiebt keine Elemente und lädt keine Objekte vom gesamten Server herunter.
- Array – Array mit Indizes beginnend bei 0. Speichern Sie es in var, überprüfen Sie ArrayLength, bevor Sie darauf zugreifen. Nach der Aufnahme eines Schnappschusses können Elemente aus der Welt verschwinden: Überprüfen Sie „Exists(serial)“, bevor Sie Maßnahmen ergreifen.
- Daten werden von geladenen Weltelementen gelesen. Für Komponenten eines Hauses verwenden Sie GetMultiAllParts(serial).

<a name="uo-getmultis-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getmultis-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetMultis();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmultis-1-listengröße-abrufen--direktes-skript"></a>
#### 1. Listengröße abrufen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Parameter; Beladene Haus-/Mehrfachartikel sind ausgewählt.
- Länge – Anzahl der Datensätze/ID. Dies ist nicht die Anzahl der Stapel. Die leere Liste ergibt 0.

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmultis-2-alle-gefundenen-id-durchlaufen--skriptfunktion"></a>
#### 2. Alle gefundenen ID durchlaufen – Skriptfunktion

**Parameter und Ablauf:**

- Es gibt keine Parameter; Beladene Haus-/Mehrfachartikel sind ausgewählt.
- items[i] – numerisch serial. Hex wird nur für die Ausgabe verwendet. Die Schleife greift nicht auf den letzten Index zu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMultis();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmultis-3-überprüfen-sie-den-ersten-datensatz-vor-dem-lesen--skriptklasse"></a>
#### 3. Überprüfen Sie den ersten Datensatz vor dem Lesen – Skriptklasse

**Parameter und Ablauf:**

- Es gibt keine Parameter; Beladene Haus-/Mehrfachartikel sind ausgewählt.
- Es werden zwei verschiedene Dinge überprüft: der Datensatz im Snapshot und die aktuelle Existenz des Objekts. Ordnung ohne explizite Sortierung bedeutet nicht Nähe.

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
        var items = UO.GetMultis();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmultis-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getmultis-uogetmultis--uogetmultis"></a>
#### `UO.GetMultis()` — `UO.GetMultis()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-B#helper-b365aecac816c8c2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](DE-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](DE-Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getmultis":

                    return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ishouse"></a>
## UO.IsHouse

[Українська](UO-Topic-multis-houses#uoishouse) · [Русский](RU-UO-Topic-multis-houses#uoishouse) · [English](EN-UO-Topic-multis-houses#uoishouse) · [Deutsch](DE-UO-Topic-multis-houses#uoishouse) · [Français](FR-UO-Topic-multis-houses#uoishouse) · [Italiano](IT-UO-Topic-multis-houses#uoishouse) · [Español](ES-UO-Topic-multis-houses#uoishouse) · [繁體中文](ZH-TW-UO-Topic-multis-houses#uoishouse) · [日本語](JA-UO-Topic-multis-houses#uoishouse) · [한국어](KO-UO-Topic-multis-houses#uoishouse)

<a name="uo-ishouse-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsHouse(object? objID);
```

Überprüft das Multi-Flag für ein geladenes Objekt: ein Haus, ein Schiff oder eine andere Struktur mit mehreren Kacheln.

<a name="uo-ishouse-parameter"></a>
### Parameter

- `objID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel.

<a name="uo-ishouse-rückgabewert"></a>
### Rückgabewert

int 1 – ein Artikel mit dem Attribut IsMulti. int 0 – ein gewöhnliches Objekt, mobile, ein unbekanntes oder entferntes Objekt. Der Name beschränkt das Ergebnis nicht auf Häuser: Ein Schiff kann auch 1 geben. Das Team gibt keinen Hausbesitzer, keine Region oder kein Gebiet zurück.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-ishouse-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

<a name="uo-ishouse-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-ishouse-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsHouse(UO.GetSerial("lasttarget"));
UO.Print("IsHouse: " + Convert.ToString(result));
```

<a name="uo-ishouse-1-überprüfen-sie-das-ausgewählte-design--direktes-skript"></a>
#### 1. Überprüfen Sie das ausgewählte Design – direktes Skript

**Parameter und Ablauf:**

- Das Ziel sollte den serial des Mehrfachobjekts enthalten, nicht den graphic der einzelnen Wand.
- 1 bedeutet Klasse Multi; Dies ist kein Beweis dafür, dass es sich bei dem Bauwerk um ein Wohngebäude handelt.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.IsHouse(target)))
{
    UO.Print("Loaded multi structure");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ishouse-2-trennen-sie-multi-von-regulären-elementen--skriptfunktion"></a>
#### 2. Trennen Sie Multi von regulären Elementen – Skriptfunktion

**Parameter und Ablauf:**

- Zuerst wird die Anwesenheit geprüft, dann wird mobile eliminiert.
- „Zero without Exists“ könnte das Fehlen eines Objekts und nicht eines gewöhnlichen Objekts bedeuten.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        if (Truth(UO.IsNPC(target) == 0))
        {
            if (Truth(UO.IsHouse(target)))
            {
                UO.Print("Multi");
            }
            else
            {
                UO.Print("Ordinary item");
            }
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ishouse-3-verwechseln-sie-die-position-des-charakters-nicht-mit-der-hausobjekt-szenarioklasse"></a>
#### 3. Verwechseln Sie die Position des Charakters nicht mit der Hausobjekt-Szenarioklasse

**Parameter und Ablauf:**

- self ist mobile, also ist das erste Ergebnis 0, sogar innerhalb des Hauses.
- Um ein Konstrukt zu testen, übergeben Sie sein eigenes serial; Das Team sucht nicht nach einem Haus rund um den Charakter.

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
        var selfIsMulti = UO.IsHouse("self");
        var selectedIsMulti = UO.IsHouse("lasttarget");
        UO.Print("Self: " + Convert.ToString(selfIsMulti));
        UO.Print("Selected object: " + Convert.ToString(selectedIsMulti));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ishouse-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-ishouse-uoishouseobjid--uoishouseany"></a>
#### `UO.IsHouse(objID)` — `UO.IsHouse(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-31ceefd5d2745d00).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](DE-Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
