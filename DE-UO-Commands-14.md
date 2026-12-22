# UO-Befehle 14

<a name="entry-api-uo-getstatictiles"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictiles) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictiles) · [English](EN-UO-Commands-13#entry-api-uo-getstatictiles) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictiles) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictiles) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictiles) · [Español](ES-UO-Commands-13#entry-api-uo-getstatictiles) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictiles) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictiles) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictiles)

<a name="entry-api-uo-getstatictiles-uogetstatictiles"></a>
## UO.GetStaticTiles

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getstatictiles-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetStaticTiles(object? x, object? y, object? map);
```

Liest Einträge über dem Boden in einer Zelle der aktuellen Karte.

<a name="entry-api-uo-getstatictiles-parameter"></a>
### Parameter

- `x` – X-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `y` – Y-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `map` – Kartennummer. Wenn dieses Argument im ausgewählten Formular nicht vorhanden ist, wird die aktuelle Karte verwendet. Der echte Client liest nur Kacheln aus der aktuell geladenen Karte.

<a name="entry-api-uo-getstatictiles-rückgabewert"></a>
### Rückgabewert

Array ist eine flache Folge von int-Tripeln `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. Die Anzahl der Einträge entspricht der Länge des Arrays / 3. Für die i-Notation steht graphic in `[i*3]`, Z in `[i*3+1]`, hue in `[i*3+2]`. Ein leeres Array bedeutet keine Einträge oder eine unzugängliche Karte/Zelle. Seriennummer und Layernummer werden hier nicht zurückgegeben.

<a name="entry-api-uo-getstatictiles-verhalten"></a>
### Verhalten

- Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben sofort ein leeres Array ohne eine solche Meldung zurück.
- Array-Indizes beginnen mit 0. Überprüfen Sie ArrayLength, bevor Sie das Feld lesen. Z steht für Welthöhe; Layer ist die Geräteeigenschaft aus Tiledata und Index ist die Seriennummer des Zelleneintrags.
- Die aktuelle Bridge listet statische, Multi- und Weltelemente in der Zellkette auf. Der Name des Befehls beschränkt das Ergebnis nicht ausschließlich auf statics.mul-Einträge. Die Kettenreihenfolge garantiert keine Z-Sortierung.

<a name="entry-api-uo-getstatictiles-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getstatictiles-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictiles-1-zelldatensätze-zählen--direktes-skript"></a>
#### 1. Zelldatensätze zählen – direktes Skript

**Parameter und Ablauf:**

- x/y/map wählt die aktuelle Zelle aus.
- Die Länge des Arrays ist die Anzahl der Felder. Die Division durch 3 ergibt die Anzahl der Einträge.

```csharp
var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
var count = ArrayLength(tiles) / 3;
UO.Print("Tile records: " + Convert.ToString(count));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictiles-2-schleife-durch-graphic-und-die-höhe-aller-einträge--skriptfunktion"></a>
#### 2. Schleife durch graphic und die Höhe aller Einträge – Skriptfunktion

**Parameter und Ablauf:**

- Offset ist der Index des ersten Feldes des nächsten Tripels, erhöht um 3.
- Die Offset+2-Prüfung schützt den gesamten Datensatz vor dem Lesen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
    var offset = 0;
    while (Truth(offset + 2 < ArrayLength(tiles)))
    {
        UO.Print("Type: " + Convert.ToString(tiles[offset]) + ", Z: " + Convert.ToString(tiles[offset + 1]));
        offset = offset + 3;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictiles-3-lesen-sie-hue-des-ersten-eintrags--skriptklasse"></a>
#### 3. Lesen Sie hue des ersten Eintrags – Skriptklasse

**Parameter und Ablauf:**

- x+1 wählt eine benachbarte Zelle aus.
- Tiles[2] – Farbe des ersten Eintrags; Dies ist nicht die dritte Kachel.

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
        var tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(tiles) >= 3))
        {
            var hue = tiles[2];
            UO.Print("First tile hue: " + Convert.ToString(hue));
        }
        else
        {
            UO.Print("No tile records");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictiles-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getstatictiles-uogetstatictilesx-y-map--uogetstatictilesanyanyany"></a>
#### `UO.GetStaticTiles(x, y, map)` — `UO.GetStaticTiles(Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `map` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTiles`](DE-Runtime-Helpers-0#helper-0c0c22656f1f763f).
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](DE-Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](DE-Runtime-Helpers-D#helper-dd71c8c75041b3cd): `bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictilesarray"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictilesarray) · [Русский](RU-UO-Commands-16#entry-api-uo-getstatictilesarray) · [English](EN-UO-Commands-13#entry-api-uo-getstatictilesarray) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictilesarray) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictilesarray) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictilesarray) · [Español](ES-UO-Commands-14#entry-api-uo-getstatictilesarray) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictilesarray) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictilesarray) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictilesarray)

<a name="entry-api-uo-getstatictilesarray-uogetstatictilesarray"></a>
## UO.GetStaticTilesArray

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getstatictilesarray-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetStaticTilesArray(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileType);
```

Sucht nach statischen/Multi-/Item-Einträgen nach graphic/type in einem Rechteck.

<a name="entry-api-uo-getstatictilesarray-parameter"></a>
### Parameter

- `xmin` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `ymin` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `xmax` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `ymax` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `worldNum` – Karte/Facette 0..255; Verwenden Sie UO.WorldNum(). Eine andere Karte ergibt ein leeres Array. Wenn sich die Karte zwischen den Blöcken ändert, wird das Teilergebnis verworfen.
- `tileType` – Eine graphic/type-Kachel, normalerweise 0..65535; das ist nicht serial. 0 ist das genaue graphic 0, -1 bedeutet kein type. Ein nicht übereinstimmendes type führt zu einem leeren Ergebnis.

<a name="entry-api-uo-getstatictilesarray-rückgabewert"></a>
### Rückgabewert

Array-Einträge [graphic, X, Y, Z, hue]; alle Felder int. graphic – type, Z – Basis, hue – Farbe. Mehrere Zelleneinträge bleiben getrennt. Keine Übereinstimmungen: leeres Array. Die Menge ist ArrayLength(Ergebnis), nicht das Ergebnis selbst. Indizes beginnen mit 0. Dies ist kein bool-, serial- oder Pascal-Datensatz; Es gibt keinen siebten Ausgabeparameter.

<a name="entry-api-uo-getstatictilesarray-verhalten"></a>
### Verhalten

- Lokale Daten werden gelesen. Die Suche ändert FindItem/FindCount nicht und führt keinen Verschiebungs-, Ziel- oder Netzwerkbefehl aus.
- Reihenfolge: X aufsteigend, innerhalb von X - Y aufsteigend. Aufzeichnungen einer Zelle bewahren die Reihenfolge der Brücke; Es ist nicht nach Entfernung oder Höhe sortiert.
- Die Suche wird in Blöcken von bis zu 32 Zellen mit einem Softbudget von etwa 1 ms verarbeitet. Die Stornierung wird zwischen den Portionen überprüft. Eine komplexe Zellen- oder Kaltablesung kann das Budget sprengen. Es ist besser, eine große Fläche zu unterteilen; Beim Lesen kann sich die Welt verändern.
- Der Static-Zweig des aktuellen Kunden umfasst Static, Multi und Item aus der Zelle, einschließlich geladener Items auf dem Boden; Land und Mobil sind nicht enthalten. Es ist umfangreicher als die klassische Auswahl nur statischer Dateien.

<a name="entry-api-uo-getstatictilesarray-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getstatictilesarray-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetStaticTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictilesarray-1-suche-in-der-nähe-eines-zeichens--direktes-skript"></a>
#### 1. Suche in der Nähe eines Zeichens – direktes Skript

**Parameter und Ablauf:**

- x/y – Position self, Karte – aktuelle Karte. Die Region 3×3 umfasst die Grenzen. In Ex werden zwei type übertragen, in Normalform eines. Ändern Sie die Beispiele entsprechend Ihren Ressourcen. Dies ist ein graphic-Objekt, kein ID-Objekt.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArray(x, y, x + 2, y + 2, map, 0x0CCA);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictilesarray-2-winkel-neu-angeordnet-und-ausgabe-aller-felder--script-funktion"></a>
#### 2. Winkel neu angeordnet und Ausgabe aller Felder – Script-Funktion

**Parameter und Ablauf:**

- Der Bereich 2×2 wird vom größeren Winkel auf den kleineren übertragen. Der Algorithmus selbst normalisiert die Grenzen. Zeile – ein Datensatz; PrintTile wird vollständig deklariert und formatiert nur Zahlen, ohne etwas zu verschieben. graphic - type, x/y – Koordinaten, z – Höhe, hue – Farbe. Für Grundstücke wird eine Bedingung hue=0 übergeben: Es gibt kein Farbfeld im Grundstücksdatensatz.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArray(x + 1, y + 1, x, y, map, 0x0CCA);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictilesarray-3-erneute-abfrage-mit-wiederholungslimit--skriptklasse"></a>
#### 3. Erneute Abfrage mit Wiederholungslimit – Skriptklasse

**Parameter und Ablauf:**

- Nicht mehr als drei Suchvorgänge für eine Zelle; zwischen Versuchen WaitAsync(250). Jeder Aufruf erzeugt ein neues Ergebnis. Die Länge Null bedeutet, dass es jetzt keine Übereinstimmungen gibt und dass das Objekt nicht dauerhaft auf dem Server fehlt.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArray(x, y, x, y, map, 0x0CCA);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictilesarray-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getstatictilesarray-uogetstatictilesarrayxmin-ymin-xmax-ymax-worldnum-tiletype--uogetstatictilesarrayanyanyanyanyanyany"></a>
#### `UO.GetStaticTilesArray(xmin, ymin, xmax, ymax, worldNum, tileType)` — `UO.GetStaticTilesArray(Any,Any,Any,Any,Any,Any)`

**Parameter:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileType` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-e29857bed1c7116f).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](DE-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatictilesarrayex"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatictilesarrayex) · [Русский](RU-UO-Commands-17#entry-api-uo-getstatictilesarrayex) · [English](EN-UO-Commands-13#entry-api-uo-getstatictilesarrayex) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [Français](FR-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatictilesarrayex) · [Español](ES-UO-Commands-14#entry-api-uo-getstatictilesarrayex) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatictilesarrayex) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatictilesarrayex) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatictilesarrayex)

<a name="entry-api-uo-getstatictilesarrayex-uogetstatictilesarrayex"></a>
## UO.GetStaticTilesArrayEx

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getstatictilesarrayex-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetStaticTilesArrayEx(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileTypes);
```

Sucht nach statischen/Multi-/Item-Einträgen nach graphic/type in einem Rechteck.

<a name="entry-api-uo-getstatictilesarrayex-parameter"></a>
### Parameter

- `xmin` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `ymin` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `xmax` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `ymax` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `worldNum` – Karte/Facette 0..255; Verwenden Sie UO.WorldNum(). Eine andere Karte ergibt ein leeres Array. Wenn sich die Karte zwischen den Blöcken ändert, wird das Teilergebnis verworfen.
- `tileTypes` – Array aus numerischen graphic/type; jedes passende type wird eingeschaltet. Durch das Wiederholen von type werden keine Einträge dupliziert. Der Skalar wird auch als eins type angenommen. Leeres Array bedeutet alles type; Ein Array von einem 0 durchsucht nur 0.

<a name="entry-api-uo-getstatictilesarrayex-rückgabewert"></a>
### Rückgabewert

Array-Einträge [graphic, X, Y, Z, hue]; alle Felder int. graphic – type, Z – Basis, hue – Farbe. Mehrere Zelleneinträge bleiben getrennt. Keine Übereinstimmungen: leeres Array. Die Menge ist ArrayLength(Ergebnis), nicht das Ergebnis selbst. Indizes beginnen mit 0. Dies ist kein bool-, serial- oder Pascal-Datensatz; Es gibt keinen siebten Ausgabeparameter.

<a name="entry-api-uo-getstatictilesarrayex-verhalten"></a>
### Verhalten

- Lokale Daten werden gelesen. Die Suche ändert FindItem/FindCount nicht und führt keinen Verschiebungs-, Ziel- oder Netzwerkbefehl aus.
- Reihenfolge: X aufsteigend, innerhalb von X - Y aufsteigend. Aufzeichnungen einer Zelle bewahren die Reihenfolge der Brücke; Es ist nicht nach Entfernung oder Höhe sortiert.
- Die Suche wird in Blöcken von bis zu 32 Zellen mit einem Softbudget von etwa 1 ms verarbeitet. Die Stornierung wird zwischen den Portionen überprüft. Eine komplexe Zellen- oder Kaltablesung kann das Budget sprengen. Es ist besser, eine große Fläche zu unterteilen; Beim Lesen kann sich die Welt verändern.
- Der Static-Zweig des aktuellen Kunden umfasst Static, Multi und Item aus der Zelle, einschließlich geladener Items auf dem Boden; Land und Mobil sind nicht enthalten. Es ist umfangreicher als die klassische Auswahl nur statischer Dateien.

<a name="entry-api-uo-getstatictilesarrayex-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getstatictilesarrayex-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetStaticTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0CCA });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getstatictilesarrayex-1-suche-in-der-nähe-eines-zeichens--direktes-skript"></a>
#### 1. Suche in der Nähe eines Zeichens – direktes Skript

**Parameter und Ablauf:**

- x/y – Position self, Karte – aktuelle Karte. Die Region 3×3 umfasst die Grenzen. In Ex werden zwei type übertragen, in Normalform eines. Ändern Sie die Beispiele entsprechend Ihren Ressourcen. Dies ist ein graphic-Objekt, kein ID-Objekt.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0CCA;
types[1] = 0x0CCB;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getstatictilesarrayex-2-winkel-neu-angeordnet-und-ausgabe-aller-felder--script-funktion"></a>
#### 2. Winkel neu angeordnet und Ausgabe aller Felder – Script-Funktion

**Parameter und Ablauf:**

- Der Bereich 2×2 wird vom größeren Winkel auf den kleineren übertragen. Der Algorithmus selbst normalisiert die Grenzen. Zeile – ein Datensatz; PrintTile wird vollständig deklariert und formatiert nur Zahlen, ohne etwas zu verschieben. graphic - type, x/y – Koordinaten, z – Höhe, hue – Farbe. Für Grundstücke wird eine Bedingung hue=0 übergeben: Es gibt kein Farbfeld im Grundstücksdatensatz.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0CCA;
    types[1] = 0x0CCB;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getstatictilesarrayex-3-erneute-abfrage-mit-wiederholungslimit--skriptklasse"></a>
#### 3. Erneute Abfrage mit Wiederholungslimit – Skriptklasse

**Parameter und Ablauf:**

- Nicht mehr als drei Suchvorgänge für eine Zelle; zwischen Versuchen WaitAsync(250). Jeder Aufruf erzeugt ein neues Ergebnis. Die Länge Null bedeutet, dass es jetzt keine Übereinstimmungen gibt und dass das Objekt nicht dauerhaft auf dem Server fehlt.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0CCA;
        types[1] = 0x0CCB;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatictilesarrayex-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getstatictilesarrayex-uogetstatictilesarrayexxmin-ymin-xmax-ymax-worldnum-tiletypes--uogetstatictilesarrayexanyanyanyanyanyany"></a>
#### `UO.GetStaticTilesArrayEx(xmin, ymin, xmax, ymax, worldNum, tileTypes)` — `UO.GetStaticTilesArrayEx(Any,Any,Any,Any,Any,Any)`

**Parameter:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileTypes` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a65e60c1ddd251d1).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](DE-Runtime-Helpers-F#helper-fdd414f5fdb81c43): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](DE-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(5)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarrayex":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstatus"></a>

[Українська](UO-Commands-16#entry-api-uo-getstatus) · [Русский](RU-UO-Commands-17#entry-api-uo-getstatus) · [English](EN-UO-Commands-13#entry-api-uo-getstatus) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstatus) · [Français](FR-UO-Commands-14#entry-api-uo-getstatus) · [Italiano](IT-UO-Commands-13#entry-api-uo-getstatus) · [Español](ES-UO-Commands-14#entry-api-uo-getstatus) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstatus) · [日本語](JA-UO-Commands-15#entry-api-uo-getstatus) · [한국어](KO-UO-Commands-14#entry-api-uo-getstatus)

<a name="entry-api-uo-getstatus-uogetstatus"></a>
## UO.GetStatus

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getstatus-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.GetStatus(object? id);
```

Sendet eine Serveranfrage für den Status des angegebenen mobile.

<a name="entry-api-uo-getstatus-parameter"></a>
### Parameter

- `id` – Seriennummer des Objekts oder unterstützter Name von self/backpack/lasttarget/saved object; Numerische Zeichenfolgen und 0x-Zeichenfolgen werden zur Laufzeit aufgelöst.

<a name="entry-api-uo-getstatus-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-getstatus-verhalten"></a>
### Verhalten

- string-Form löst Namen über GetObject auf; Die int-Form gibt serial direkt wieder. Bridge-Aufrufe GameActions.RequestMobileStatus(world,serial,true). Der Befehl gibt keine Daten zurück und wartet nicht auf eine Antwort. Lesen Sie GetHP/GetMaxHP und andere Getter separat nach dem Welt-Update.

<a name="entry-api-uo-getstatus-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getstatus-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.GetStatus");
UO.GetStatus("self");
```

<a name="entry-api-uo-getstatus-1-selbststatus-anfordern--direktes-skript"></a>
#### 1. Selbststatus anfordern – direktes Skript

**Parameter und Ablauf:**

- Eine Statusanfrage wird gesendet, ohne auf eine Antwort zu warten.

```csharp
UO.GetStatus("self");
```

<a name="entry-api-uo-getstatus-2-abfrage-per-serial--skriptfunktion"></a>
#### 2. Abfrage per serial – Skriptfunktion

**Parameter und Ablauf:**

- Das int-Formular sendet dieselbe Anfrage.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.Self();
    UO.GetStatus(id);
    return null;
}
```

<a name="entry-api-uo-getstatus-3-lesen-nach-einer-pause--skriptunterricht"></a>
#### 3. Lesen nach einer Pause – Skriptunterricht

**Parameter und Ablauf:**

- Eine Pause garantiert keine neue Antwort; Getter geben das aktuelle lokale Modell zurück.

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
        UO.GetStatus("self");
        await Delay(500);
        UO.Print(Convert.ToString(UO.GetHP()) + "/" + Convert.ToString(UO.GetMaxHP()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstatus-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getstatus-uogetstatusid--uogetstatusinteger"></a>
#### `UO.GetStatus(id)` — `UO.GetStatus(Integer)`

**Parameter:** `id` (Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](DE-Runtime-Helpers-F#helper-f77c0bca38007aa5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStatus`](DE-Runtime-Helpers-D#helper-d1a8167088abf29b): `bridge.GetStatus(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(int id) => bridge.GetStatus(id);
```

<a name="entry-api-uo-getstatus-uogetstatusid--uogetstatusstring"></a>
#### `UO.GetStatus(id)` — `UO.GetStatus(String)`

**Parameter:** `id` (Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](DE-Runtime-Helpers-8#helper-8148f73a535b4d61).
- [`InjectionScript.Runtime.InjectionApiUO.GetStatus`](DE-Runtime-Helpers-F#helper-f77c0bca38007aa5): `GetStatus(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void GetStatus(string id) => GetStatus(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstr"></a>

[Українська](UO-Commands-16#entry-api-uo-getstr) · [Русский](RU-UO-Commands-17#entry-api-uo-getstr) · [English](EN-UO-Commands-13#entry-api-uo-getstr) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstr) · [Français](FR-UO-Commands-14#entry-api-uo-getstr) · [Italiano](IT-UO-Commands-14#entry-api-uo-getstr) · [Español](ES-UO-Commands-14#entry-api-uo-getstr) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstr) · [日本語](JA-UO-Commands-15#entry-api-uo-getstr) · [한국어](KO-UO-Commands-14#entry-api-uo-getstr)

<a name="entry-api-uo-getstr-uogetstr"></a>
## UO.GetStr

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getstr-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetStr();
int UO.GetStr(object? objID);
```

Liest die aktuelle Leistung (Strength, Konvert.ToString) des Zeichens.

<a name="entry-api-uo-getstr-parameter"></a>
### Parameter

- `objID` – ObjID nur in der gezeigten Form, mit einem Argument: serial Zeichennummer, Dezimal-/0x-Hex-Zeichenfolge, „self“, „lasttarget“ oder Name AddObject. Wählt ein anderes Objekt als graphic/type aus. Ohne Argument wird das aktuelle Zeichen gelesen.

<a name="entry-api-uo-getstr-rückgabewert"></a>
### Rückgabewert

int – aktuelle Statistikpunkte, 0..65535 im Client-Modell; nicht Prozentsatz, ID, Fähigkeit, Sperrmodus oder bool. 0 bedeutet auch fehlendes/gelöschtes Zeichen oder unzugängliches Objekt. Vergleichen Sie mit der numerischen Anforderung, nicht == true. Dies ist keine statistische Obergrenze oder ein garantierter Basiswert ohne Modifikatoren.

<a name="entry-api-uo-getstr-verhalten"></a>
### Verhalten

- Unterstützt werden () für self und (ObjID) für ein explizites Objekt. Es gibt keine weiteren optionalen Argumente.
- Liest Player.Strength, wenn Player existiert und nicht zerstört wurde; andernfalls 0. Ein vorhandener toter Charakter ist kein entferntes Objekt. Der Wert wird nicht aus HP, Mana oder Ausdauer berechnet.
- GetStr/GetInt/GetDex akzeptieren ObjID. PlayerMobile-Daten sind nur für self verfügbar; für ein weiteres serial - 0, auch für geladenes mobile. Die Eigenschaften einer anderen Person werden nicht ersetzt oder erraten.
- Aufrufen von Lesevorgängen im Spielstream mit der Möglichkeit, das Warten per Skript abzubrechen. Fragt den Status nicht ab, öffnet kein Ziel, sendet kein Paket, ändert die Eigenschaften nicht und fügt keine Verzögerung hinzu.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden. `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.
- ExecuteClientApiCompatibility.Arg löst zuerst den Objektnamen auf und konvertiert dann die Nummer. Eine unbekannte nicht-numerische Zeichenfolge verursacht einen Konvertierungsfehler, kein Ziel. double wird auf int reduziert, Array/void wird auf 0 reduziert. Um ein Zeichen auszuwählen, verwenden Sie das richtige serial, nicht solche Transformationen.

<a name="entry-api-uo-getstr-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getstr-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetStr();
UO.Print("GetStr: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstr-1-punkte-lesen-und-anzeigen---direktes-skript"></a>
#### 1. Punkte lesen und anzeigen - direktes Skript

**Parameter und Ablauf:**

- value speichert das numerische Ergebnis; Convert.ToString formatiert es nur für das Magazin. Es gibt keine Argumente oder Charakteraktionen.

```csharp
var value = UO.GetStr();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstr-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- vor und nach separaten 1000 ms; UO.Wait zum Beispiel hinzugefügt. change=after-before kann positiv, null oder negativ sein. An sich unterscheidet es nicht zwischen allen Zwischenaktualisierungen und dem Verlassen der Welt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetStr();
    await Delay(1000);
    var after = UO.GetStr();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getstr-3-vollständige-anforderungsvalidierungsfunktion--skriptklasse"></a>
#### 3. Vollständige Anforderungsvalidierungsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Minimum=80 ist ein Beispiel für eine Anforderung, kein Client-Limit. AttributeAtLeast(Minimum) lehnt das fehlende Zeichen ab, liest das Merkmal einmal und gibt bool zurück: true oder false, wenn >= Minimum. Die logische Bedeutung ergibt sich aus dem Vergleich, nicht aus dem Merkmal selbst.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetStr();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-getstr-4-wählen-sie-das-zeichen-mit-serial-und-dem-objektnamen-aus--direktes-skript"></a>
#### 4. Wählen Sie das Zeichen mit serial und dem Objektnamen aus – direktes Skript

**Parameter und Ablauf:**

- id ist das Ergebnis von UO.Self(), nicht type. AddObject speichert ID als statSubject ohne Gültigkeitsbereich, da das zweite Argument angegeben ist. Bei beiden Aufrufen wird das gleiche Zeichen ausgewählt, die Messwerte sind jedoch nicht atomar.

```csharp
var id = UO.Self();
if (Truth(id != 0))
{
    UO.AddObject("statSubject", id);
    var direct = UO.GetStr(id);
    var byName = UO.GetStr("statSubject");
    UO.Print("Direct: " + Convert.ToString(direct) + "; alias: " + Convert.ToString(byName));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstr-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getstr-uogetstr--uogetstr"></a>
#### `UO.GetStr()` — `UO.GetStr()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStr]`](DE-Runtime-Helpers-7#helper-7d51d3220950c429).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](DE-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getstr-uogetstrobjid--uogetstrany"></a>
#### `UO.GetStr(objID)` — `UO.GetStr(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-033adff8e390a04d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStrength`](DE-Runtime-Helpers-0#helper-08e7ede148fd8f33): `bridge.GetStrength(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](DE-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getstr": return new InjectionValue(arguments.Length > 0 ? bridge.GetStrength(Arg(0)) : bridge.Strength);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getstrength"></a>

[Українська](UO-Commands-16#entry-api-uo-getstrength) · [Русский](RU-UO-Commands-17#entry-api-uo-getstrength) · [English](EN-UO-Commands-13#entry-api-uo-getstrength) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getstrength) · [Français](FR-UO-Commands-14#entry-api-uo-getstrength) · [Italiano](IT-UO-Commands-14#entry-api-uo-getstrength) · [Español](ES-UO-Commands-14#entry-api-uo-getstrength) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getstrength) · [日本語](JA-UO-Commands-15#entry-api-uo-getstrength) · [한국어](KO-UO-Commands-14#entry-api-uo-getstrength)

<a name="entry-api-uo-getstrength-uogetstrength"></a>
## UO.GetStrength

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getstrength-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetStrength();
```

Liest die aktuelle Leistung (Strength, Konvert.ToString) des Zeichens.

<a name="entry-api-uo-getstrength-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-getstrength-rückgabewert"></a>
### Rückgabewert

int – aktuelle Statistikpunkte, 0..65535 im Client-Modell; nicht Prozentsatz, ID, Fähigkeit, Sperrmodus oder bool. 0 bedeutet auch fehlendes/gelöschtes Zeichen oder unzugängliches Objekt. Vergleichen Sie mit der numerischen Anforderung, nicht == true. Dies ist keine statistische Obergrenze oder ein garantierter Basiswert ohne Modifikatoren.

<a name="entry-api-uo-getstrength-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Liest Player.Strength, wenn Player existiert und nicht zerstört wurde; andernfalls 0. Ein vorhandener toter Charakter ist kein entferntes Objekt. Der Wert wird nicht aus HP, Mana oder Ausdauer berechnet.
- GetStr/GetInt/GetDex akzeptieren ObjID. PlayerMobile-Daten sind nur für self verfügbar; für ein weiteres serial - 0, auch für geladenes mobile. Die Eigenschaften einer anderen Person werden nicht ersetzt oder erraten.
- Aufrufen von Lesevorgängen im Spielstream mit der Möglichkeit, das Warten per Skript abzubrechen. Fragt den Status nicht ab, öffnet kein Ziel, sendet kein Paket, ändert die Eigenschaften nicht und fügt keine Verzögerung hinzu.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden. `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.

<a name="entry-api-uo-getstrength-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getstrength-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetStrength();
UO.Print("GetStrength: " + Convert.ToString(result));
```

<a name="entry-api-uo-getstrength-1-punkte-lesen-und-anzeigen---direktes-skript"></a>
#### 1. Punkte lesen und anzeigen - direktes Skript

**Parameter und Ablauf:**

- value speichert das numerische Ergebnis; Convert.ToString formatiert es nur für das Magazin. Es gibt keine Argumente oder Charakteraktionen.

```csharp
var value = UO.GetStrength();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-getstrength-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- vor und nach separaten 1000 ms; UO.Wait zum Beispiel hinzugefügt. change=after-before kann positiv, null oder negativ sein. An sich unterscheidet es nicht zwischen allen Zwischenaktualisierungen und dem Verlassen der Welt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetStrength();
    await Delay(1000);
    var after = UO.GetStrength();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getstrength-3-vollständige-anforderungsvalidierungsfunktion--skriptklasse"></a>
#### 3. Vollständige Anforderungsvalidierungsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Minimum=80 ist ein Beispiel für eine Anforderung, kein Client-Limit. AttributeAtLeast(Minimum) lehnt das fehlende Zeichen ab, liest das Merkmal einmal und gibt bool zurück: true oder false, wenn >= Minimum. Die logische Bedeutung ergibt sich aus dem Vergleich, nicht aus dem Merkmal selbst.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetStrength();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getstrength-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getstrength-uogetstrength--uogetstrength"></a>
#### `UO.GetStrength()` — `UO.GetStrength()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetStrength]`](DE-Runtime-Helpers-0#helper-0410b28080c2b41c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](DE-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getsurfacez"></a>

[Українська](UO-Commands-17#entry-api-uo-getsurfacez) · [Русский](RU-UO-Commands-17#entry-api-uo-getsurfacez) · [English](EN-UO-Commands-13#entry-api-uo-getsurfacez) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getsurfacez) · [Français](FR-UO-Commands-14#entry-api-uo-getsurfacez) · [Italiano](IT-UO-Commands-14#entry-api-uo-getsurfacez) · [Español](ES-UO-Commands-14#entry-api-uo-getsurfacez) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-getsurfacez) · [日本語](JA-UO-Commands-15#entry-api-uo-getsurfacez) · [한국어](KO-UO-Commands-14#entry-api-uo-getsurfacez)

<a name="entry-api-uo-getsurfacez-uogetsurfacez"></a>
## UO.GetSurfaceZ

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getsurfacez-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetSurfaceZ(object? x, object? y, object? worldNum);
```

Liest die durchschnittliche Höhe der Bodenoberfläche in einer Zelle.

<a name="entry-api-uo-getsurfacez-parameter"></a>
### Parameter

- `x` – Weltkoordinate X der Zelle der aktuellen Karte, nicht die Position im Gump.
- `y` — Welt-Y-Koordinate der aktuellen Kartenzelle.
- `worldNum` – Karten-/Facettennummer; Verwenden Sie UO.WorldNum(). Es wird nur die aktuell geladene Karte gelesen.

<a name="entry-api-uo-getsurfacez-rückgabewert"></a>
### Rückgabewert

int – Land.AverageZ, einschließlich negativer Höhe und 0. Wenn keine Karte/Boden vorhanden ist oder die Karte nicht übereinstimmt, wird 0 zurückgegeben, sodass dieser Wert fehlende Daten nicht von der wahren Höhe 0 unterscheidet. Es handelt sich nicht um bool, den Boden oder die Höhe der nächstgelegenen Statik.

<a name="entry-api-uo-getsurfacez-verhalten"></a>
### Verhalten

- Der Befehl liest die lokale Karte und löst keine Bewegung oder ein Ziel aus. Eine Zelle außerhalb der Kartengröße wird nicht durch eine Zelle in einer angrenzenden Spalte ersetzt.
- Die Höhe von Z, graphic/type, die Farbe von hue, Flaggen und Ausrüstungsebene haben unterschiedliche Bedeutungen. Null graphic oder Z=0 können gültige Daten sein; Überprüfen Sie das Ergebnisformular.

<a name="entry-api-uo-getsurfacez-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getsurfacez-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetSurfaceZ(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getsurfacez-1-durchschnittliche-höhe-unter-dem-zeichen--direktes-skript"></a>
#### 1. Durchschnittliche Höhe unter dem Zeichen – direktes Skript

**Parameter und Ablauf:**

- Alle drei Parameter beziehen sich auf die aktuelle Zelle der Karte. z ist eine numerische Höhe, nicht das Ergebnis einer Bewegung.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var z = UO.GetSurfaceZ(x, y, map);
UO.Print("Average land Z: " + Convert.ToString(z));
```

<a name="entry-api-uo-getsurfacez-2-überprüfen-sie-vor-dem-lesen-die-bodenverfügbarkeit--skriptfunktion"></a>
#### 2. Überprüfen Sie vor dem Lesen die Bodenverfügbarkeit – Skriptfunktion

**Parameter und Ablauf:**

- GetMapCell wird benötigt, um fehlende Daten von der Höhe 0 zu unterscheiden. Die Karte kann sich zwischen zwei Anrufen noch ändern.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var map = UO.WorldNum();
    var cell = UO.GetMapCell(x, y, map);
    if (Truth(ArrayLength(cell) == 3))
    {
        UO.Print("Average: " + Convert.ToString(UO.GetSurfaceZ(x, y, map)));
    }
    else
    {
        UO.Print("No land data");
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getsurfacez-3-änderung-der-durchschnittlichen-höhe-nach-osten-anzeigen--szenarioklasse"></a>
#### 3. Änderung der durchschnittlichen Höhe nach Osten anzeigen – Szenarioklasse

**Parameter und Ablauf:**

- Der Unterschied zeigt die Neigung der Erde. In diesem Beispiel wird nichts verschoben und die Route wird nicht berechnet.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var a = UO.GetMapCell(x, y, map);
        var b = UO.GetMapCell(x + 1, y, map);
        if (Truth(ArrayLength(a) == 3) && Truth(ArrayLength(b) == 3))
        {
            var difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map);
            UO.Print("Average difference: " + Convert.ToString(difference));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getsurfacez-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getsurfacez-uogetsurfacezx-y-worldnum--uogetsurfacezanyanyany"></a>
#### `UO.GetSurfaceZ(x, y, worldNum)` — `UO.GetSurfaceZ(Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `worldNum` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-D#helper-dd8d0b18b0a64089).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ`](DE-Runtime-Helpers-3#helper-3063d097ac255001): `bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getsurfacez":

                    return new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettileflags"></a>

[Українська](UO-Commands-17#entry-api-uo-gettileflags) · [Русский](RU-UO-Commands-17#entry-api-uo-gettileflags) · [English](EN-UO-Commands-13#entry-api-uo-gettileflags) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettileflags) · [Français](FR-UO-Commands-14#entry-api-uo-gettileflags) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettileflags) · [Español](ES-UO-Commands-14#entry-api-uo-gettileflags) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-gettileflags) · [日本語](JA-UO-Commands-15#entry-api-uo-gettileflags) · [한국어](KO-UO-Commands-14#entry-api-uo-gettileflags)

<a name="entry-api-uo-gettileflags-uogettileflags"></a>
## UO.GetTileFlags

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-gettileflags-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetTileFlags(object? group, object? tileId);
```

Liest die Eigenschaftsbitmaske graphic aus dem Tiledata-Eintrag.

<a name="entry-api-uo-gettileflags-parameter"></a>
### Parameter

- `group` - 0 - Landtabelle; 1 – Tabelle der statischen graphic. Die Implementierung betrachtet jede Gruppe ungleich Null als zweite Tabelle; Verwenden Sie 0 oder 1.
- `tileId` – Grafik-/type-Einträge in Kacheldaten, normalerweise die ganze Zahl 0…65535. Dies ist nicht das serial eines Objekts oder ein Index der Statik innerhalb einer Zelle.

<a name="entry-api-uo-gettileflags-rückgabewert"></a>
### Rückgabewert

int – niedrige 32 Bits der Tiledata-Flags. Das höchstwertige gesetzte Bit führt zu einer Zahl mit negativem Vorzeichen. 0 bedeutet das Fehlen dieser Flags oder ungültiges tileId; Dies ist kein eigenständiges Fehlerzeichen und kein bool. Es können mehrere Eigenschaften gleichzeitig festgelegt werden.

<a name="entry-api-uo-gettileflags-verhalten"></a>
### Verhalten

- Dieser Befehl liest den Referenzeintrag graphic; Weltkoordinaten werden nicht benötigt. group=0 und group=1 wählen verschiedene Tabellen aus, auch wenn tileId gleich ist.
- Die Eigenschaft wird aus den graphic-Daten gelesen, nicht aus dem aktuellen Status eines bestimmten Elements.

<a name="entry-api-uo-gettileflags-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-gettileflags-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetTileFlags(1, 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettileflags-1-eigenschaft-des-bekannten-statischen-graphic-lesen--direktes-skript"></a>
#### 1. Eigenschaft des bekannten statischen graphic lesen – direktes Skript

**Parameter und Ablauf:**

- group=1 wählt statische Kacheldaten aus; tileId=0x0CCA - graphic Baum.
- Der Wert enthält das im Abschnitt „Rückgaben“ beschriebene Ergebnis. seine Bedeutung stimmt nicht mit serial überein.

```csharp
var value = UO.GetTileFlags(1, 0x0CCA);
if (Truth((Convert.ToUInt64(value) & 0x40UL) != 0))
{
    UO.Print("Impassable flag is set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettileflags-2-eigenschaft-graphic-eines-gefundenen-objekts-lesen--skriptfunktion"></a>
#### 2. Eigenschaft graphic eines gefundenen Objekts lesen – Skriptfunktion

**Parameter und Ablauf:**

- FindType gibt serial zurück. GetType wandelt es in numerisches graphic um.
- group=1 wird für Elemente verwendet; in tileId graphic wird übertragen, nicht Artikel.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileFlags(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettileflags-3-lesen-sie-die-eigenschaft-des-bodens-unter-der-charakter-szenario-klasse"></a>
#### 3. Lesen Sie die Eigenschaft des Bodens unter der Charakter-Szenario-Klasse

**Parameter und Ablauf:**

- Die ersten beiden Argumente GetLandscapeTile sind die aktuelle Welt X/Y; Die dritte ist die aktuelle Karte.
- land[0] enthält graphic Länder. group=0 wählt Landkacheldaten aus. Für GetTileLayer/GetTileHeight gibt der Boden 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileFlags(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettileflags-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-gettileflags-uogettileflagsgroup-tileid--uogettileflagsanyany"></a>
#### `UO.GetTileFlags(group, tileId)` — `UO.GetTileFlags(Any,Any)`

**Parameter:** `group` (Any), `tileId` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileFlags`](DE-Runtime-Helpers-5#helper-5d7a996621ce497d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags`](DE-Runtime-Helpers-E#helper-ee188dc314ab1eb5): `bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)

            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettileheight"></a>

[Українська](UO-Commands-17#entry-api-uo-gettileheight) · [Русский](RU-UO-Commands-17#entry-api-uo-gettileheight) · [English](EN-UO-Commands-13#entry-api-uo-gettileheight) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettileheight) · [Français](FR-UO-Commands-14#entry-api-uo-gettileheight) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettileheight) · [Español](ES-UO-Commands-14#entry-api-uo-gettileheight) · [繁體中文](ZH-TW-UO-Commands-12#entry-api-uo-gettileheight) · [日本語](JA-UO-Commands-15#entry-api-uo-gettileheight) · [한국어](KO-UO-Commands-14#entry-api-uo-gettileheight)

<a name="entry-api-uo-gettileheight-uogettileheight"></a>
## UO.GetTileHeight

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-gettileheight-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetTileHeight(object? group, object? tileId);
```

Liest die Höhe graphic aus dem Tiledata-Eintrag.

<a name="entry-api-uo-gettileheight-parameter"></a>
### Parameter

- `group` - 0 - Landtabelle; 1 – Tabelle der statischen graphic. Die Implementierung betrachtet jede Gruppe ungleich Null als zweite Tabelle; Verwenden Sie 0 oder 1.
- `tileId` – Grafik-/type-Einträge in Kacheldaten, normalerweise die ganze Zahl 0…65535. Dies ist nicht das serial eines Objekts oder ein Index der Statik innerhalb einer Zelle.

<a name="entry-api-uo-gettileheight-rückgabewert"></a>
### Rückgabewert

int ist die Höhe der Grafik in Z-Einheiten aus Tiledata. Dies ist die Höhengröße der Grafik, nicht die Weltkoordinate ihrer Basis Z. Für Boden, fehlende Eingabe oder Nullhöhe wird 0 zurückgegeben. Die Höhe allein beweist noch nicht die Geländegängigkeit.

<a name="entry-api-uo-gettileheight-verhalten"></a>
### Verhalten

- Dieser Befehl liest den Referenzeintrag graphic; Weltkoordinaten werden nicht benötigt. group=0 und group=1 wählen verschiedene Tabellen aus, auch wenn tileId gleich ist.
- Die Eigenschaft wird aus den graphic-Daten gelesen, nicht aus dem aktuellen Status eines bestimmten Elements.

<a name="entry-api-uo-gettileheight-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-gettileheight-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetTileHeight(1, 0x0CCA);
UO.Print("GetTileHeight: " + Convert.ToString(result));
```

<a name="entry-api-uo-gettileheight-1-eigenschaft-des-bekannten-statischen-graphic-lesen--direktes-skript"></a>
#### 1. Eigenschaft des bekannten statischen graphic lesen – direktes Skript

**Parameter und Ablauf:**

- group=1 wählt statische Kacheldaten aus; tileId=0x0CCA - graphic Baum.
- Der Wert enthält das im Abschnitt „Rückgaben“ beschriebene Ergebnis. seine Bedeutung stimmt nicht mit serial überein.

```csharp
var value = UO.GetTileHeight(1, 0x0CCA);
UO.Print("Tiledata height: " + Convert.ToString(value));
```

<a name="entry-api-uo-gettileheight-2-eigenschaft-graphic-eines-gefundenen-objekts-lesen--skriptfunktion"></a>
#### 2. Eigenschaft graphic eines gefundenen Objekts lesen – Skriptfunktion

**Parameter und Ablauf:**

- FindType gibt serial zurück. GetType wandelt es in numerisches graphic um.
- group=1 wird für Elemente verwendet; in tileId graphic wird übertragen, nicht Artikel.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileHeight(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettileheight-3-lesen-sie-die-eigenschaft-des-bodens-unter-der-charakter-szenario-klasse"></a>
#### 3. Lesen Sie die Eigenschaft des Bodens unter der Charakter-Szenario-Klasse

**Parameter und Ablauf:**

- Die ersten beiden Argumente GetLandscapeTile sind die aktuelle Welt X/Y; Die dritte ist die aktuelle Karte.
- land[0] enthält graphic Länder. group=0 wählt Landkacheldaten aus. Für GetTileLayer/GetTileHeight gibt der Boden 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileHeight(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettileheight-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-gettileheight-uogettileheightgroup-tileid--uogettileheightanyany"></a>
#### `UO.GetTileHeight(group, tileId)` — `UO.GetTileHeight(Any,Any)`

**Parameter:** `group` (Any), `tileId` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileHeight`](DE-Runtime-Helpers-9#helper-9984bfa7393e8b91).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](DE-Runtime-Helpers-D#helper-dd27d1460f41acd4): `bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetTileHeight(InjectionValue group, InjectionValue tileId)

        {

            int tileGroup = NumberConversions.ToInt(group);

            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();

            return tileGroup == 0 || properties.Length < 7 ? 0 : properties[6];

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettilelayer"></a>

[Українська](UO-Commands-17#entry-api-uo-gettilelayer) · [Русский](RU-UO-Commands-17#entry-api-uo-gettilelayer) · [English](EN-UO-Commands-13#entry-api-uo-gettilelayer) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettilelayer) · [Français](FR-UO-Commands-14#entry-api-uo-gettilelayer) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettilelayer) · [Español](ES-UO-Commands-14#entry-api-uo-gettilelayer) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettilelayer) · [日本語](JA-UO-Commands-15#entry-api-uo-gettilelayer) · [한국어](KO-UO-Commands-14#entry-api-uo-gettilelayer)

<a name="entry-api-uo-gettilelayer-uogettilelayer"></a>
## UO.GetTileLayer

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-gettilelayer-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetTileLayer(object? group, object? tileId);
```

Liest die Equipment-Layer-Nummer aus dem Tiledata-Eintrag.

<a name="entry-api-uo-gettilelayer-parameter"></a>
### Parameter

- `group` - 0 - Landtabelle; 1 – Tabelle der statischen graphic. Die Implementierung betrachtet jede Gruppe ungleich Null als zweite Tabelle; Verwenden Sie 0 oder 1.
- `tileId` – Grafik-/type-Einträge in Kacheldaten, normalerweise die ganze Zahl 0…65535. Dies ist nicht das serial eines Objekts oder ein Index der Statik innerhalb einer Zelle.

<a name="entry-api-uo-gettilelayer-rückgabewert"></a>
### Rückgabewert

int — Nummer der Ausrüstungsschicht graphic: zum Beispiel 1=Rhand, 2=Lhand, 21=Backpack. Für einen Boden, einen fehlenden Eintrag oder eine Nullschicht wird 0 zurückgegeben. Dies ist nicht die Reihenfolge der Statik in einer Zelle, nicht in einem Boden und nicht Z.

<a name="entry-api-uo-gettilelayer-verhalten"></a>
### Verhalten

- Dieser Befehl liest den Referenzeintrag graphic; Weltkoordinaten werden nicht benötigt. group=0 und group=1 wählen verschiedene Tabellen aus, auch wenn tileId gleich ist.
- Die Eigenschaft wird aus den graphic-Daten gelesen, nicht aus dem aktuellen Status eines bestimmten Elements.

<a name="entry-api-uo-gettilelayer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-gettilelayer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetTileLayer(1, 0x0CCA);
UO.Print("GetTileLayer: " + Convert.ToString(result));
```

<a name="entry-api-uo-gettilelayer-1-eigenschaft-des-bekannten-statischen-graphic-lesen--direktes-skript"></a>
#### 1. Eigenschaft des bekannten statischen graphic lesen – direktes Skript

**Parameter und Ablauf:**

- group=1 wählt statische Kacheldaten aus; tileId=0x0CCA - graphic Baum.
- Der Wert enthält das im Abschnitt „Rückgaben“ beschriebene Ergebnis. seine Bedeutung stimmt nicht mit serial überein.

```csharp
var value = UO.GetTileLayer(1, 0x0CCA);
if (Truth(value == 1))
{
    UO.Print("Right-hand graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilelayer-2-eigenschaft-graphic-eines-gefundenen-objekts-lesen--skriptfunktion"></a>
#### 2. Eigenschaft graphic eines gefundenen Objekts lesen – Skriptfunktion

**Parameter und Ablauf:**

- FindType gibt serial zurück. GetType wandelt es in numerisches graphic um.
- group=1 wird für Elemente verwendet; in tileId graphic wird übertragen, nicht Artikel.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileLayer(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilelayer-3-lesen-sie-die-eigenschaft-des-bodens-unter-der-charakter-szenario-klasse"></a>
#### 3. Lesen Sie die Eigenschaft des Bodens unter der Charakter-Szenario-Klasse

**Parameter und Ablauf:**

- Die ersten beiden Argumente GetLandscapeTile sind die aktuelle Welt X/Y; Die dritte ist die aktuelle Karte.
- land[0] enthält graphic Länder. group=0 wählt Landkacheldaten aus. Für GetTileLayer/GetTileHeight gibt der Boden 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileLayer(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettilelayer-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-gettilelayer-uogettilelayergroup-tileid--uogettilelayeranyany"></a>
#### `UO.GetTileLayer(group, tileId)` — `UO.GetTileLayer(Any,Any)`

**Parameter:** `group` (Any), `tileId` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileLayer`](DE-Runtime-Helpers-E#helper-e8ae529f01cd0d22).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](DE-Runtime-Helpers-D#helper-dd27d1460f41acd4): `bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetTileLayer(InjectionValue group, InjectionValue tileId)

        {

            int tileGroup = NumberConversions.ToInt(group);

            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();

            return tileGroup == 0 || properties.Length < 2 ? 0 : properties[1];

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettilename"></a>

[Українська](UO-Commands-17#entry-api-uo-gettilename) · [Русский](RU-UO-Commands-17#entry-api-uo-gettilename) · [English](EN-UO-Commands-13#entry-api-uo-gettilename) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettilename) · [Français](FR-UO-Commands-14#entry-api-uo-gettilename) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettilename) · [Español](ES-UO-Commands-14#entry-api-uo-gettilename) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettilename) · [日本語](JA-UO-Commands-15#entry-api-uo-gettilename) · [한국어](KO-UO-Commands-14#entry-api-uo-gettilename)

<a name="entry-api-uo-gettilename-uogettilename"></a>
## UO.GetTileName

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-gettilename-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GetTileName(object? group, object? tileId);
```

Liest den Namen graphic aus dem Tiledata-Eintrag.

<a name="entry-api-uo-gettilename-parameter"></a>
### Parameter

- `group` - 0 - Landtabelle; 1 – Tabelle der statischen graphic. Die Implementierung betrachtet jede Gruppe ungleich Null als zweite Tabelle; Verwenden Sie 0 oder 1.
- `tileId` – Grafik-/type-Einträge in Kacheldaten, normalerweise die ganze Zahl 0…65535. Dies ist nicht das serial eines Objekts oder ein Index der Statik innerhalb einer Zelle.

<a name="entry-api-uo-gettilename-rückgabewert"></a>
### Rückgabewert

string – Name aus Spieldateien, Tiledata. Eine leere Zeichenfolge bedeutet einen leeren Namen oder ein ungültiges tileId. Der Name stammt aus den Spielressourcen und wird nicht automatisch in die Oberflächensprache IDE übersetzt. Dies ist nicht der Name eines bestimmten Elements vom Server.

<a name="entry-api-uo-gettilename-verhalten"></a>
### Verhalten

- Dieser Befehl liest den Referenzeintrag graphic; Weltkoordinaten werden nicht benötigt. group=0 und group=1 wählen verschiedene Tabellen aus, auch wenn tileId gleich ist.
- Die Eigenschaft wird aus den graphic-Daten gelesen, nicht aus dem aktuellen Status eines bestimmten Elements.

<a name="entry-api-uo-gettilename-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-gettilename-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetTileName(1, 0x0CCA);
UO.Print("GetTileName: " + Convert.ToString(result));
```

<a name="entry-api-uo-gettilename-1-eigenschaft-des-bekannten-statischen-graphic-lesen--direktes-skript"></a>
#### 1. Eigenschaft des bekannten statischen graphic lesen – direktes Skript

**Parameter und Ablauf:**

- group=1 wählt statische Kacheldaten aus; tileId=0x0CCA - graphic Baum.
- Der Wert enthält das im Abschnitt „Rückgaben“ beschriebene Ergebnis. seine Bedeutung stimmt nicht mit serial überein.

```csharp
var value = UO.GetTileName(1, 0x0CCA);
if (Truth(value != ""))
{
    UO.Print(value);
}
else
{
    UO.Print("No tiledata name");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilename-2-eigenschaft-graphic-eines-gefundenen-objekts-lesen--skriptfunktion"></a>
#### 2. Eigenschaft graphic eines gefundenen Objekts lesen – Skriptfunktion

**Parameter und Ablauf:**

- FindType gibt serial zurück. GetType wandelt es in numerisches graphic um.
- group=1 wird für Elemente verwendet; in tileId graphic wird übertragen, nicht Artikel.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileName(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettilename-3-lesen-sie-die-eigenschaft-des-bodens-unter-der-charakter-szenario-klasse"></a>
#### 3. Lesen Sie die Eigenschaft des Bodens unter der Charakter-Szenario-Klasse

**Parameter und Ablauf:**

- Die ersten beiden Argumente GetLandscapeTile sind die aktuelle Welt X/Y; Die dritte ist die aktuelle Karte.
- land[0] enthält graphic Länder. group=0 wählt Landkacheldaten aus. Für GetTileLayer/GetTileHeight gibt der Boden 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileName(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettilename-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-gettilename-uogettilenamegroup-tileid--uogettilenameanyany"></a>
#### `UO.GetTileName(group, tileId)` — `UO.GetTileName(Any,Any)`

**Parameter:** `group` (Any), `tileId` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileName`](DE-Runtime-Helpers-6#helper-63c78b4a32419299).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataName`](DE-Runtime-Helpers-3#helper-3b3a2e4bb1083701): `bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(group)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetTileName(InjectionValue group, InjectionValue tileId)

            => bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettilexym"></a>

[Українська](UO-Commands-17#entry-api-uo-gettilexym) · [Русский](RU-UO-Commands-17#entry-api-uo-gettilexym) · [English](EN-UO-Commands-13#entry-api-uo-gettilexym) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettilexym) · [Français](FR-UO-Commands-14#entry-api-uo-gettilexym) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettilexym) · [Español](ES-UO-Commands-14#entry-api-uo-gettilexym) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettilexym) · [日本語](JA-UO-Commands-15#entry-api-uo-gettilexym) · [한국어](KO-UO-Commands-14#entry-api-uo-gettilexym)

<a name="entry-api-uo-gettilexym-uogettilexym"></a>
## UO.GetTileXYM

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-gettilexym-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetTileXYM(object? x, object? y, object? map, object? tileStart, object? tileEnd, object? uoPath);
```

Liest das übereinstimmende graphic ID aus der Objektkette der Zelle der aktuell geladenen Spielkarte.

<a name="entry-api-uo-gettilexym-parameter"></a>
### Parameter

- `x` – X-Zellenkoordinate, int.
- `y` – Y-Zellenkoordinate, int.
- `map` – Kartennummer; muss mit World.MapIndex übereinstimmen und World.Map muss vorhanden sein.
- `tileStart` – Unterer aktivierter Grafikrand.
- `tileEnd` – Der obere eingeschlossene Rand der Grafik. Der umgekehrte Bereich wird nicht neu angeordnet und erzeugt keine Übereinstimmungen.
- `uoPath` – Der Kompatibilitätsparameter wird in string umgewandelt, aber die aktuelle Bridge verwendet ihn nicht und lädt den anderen Dateiordner UO nicht.

<a name="entry-api-uo-gettilexym-rückgabewert"></a>
### Rückgabewert

Array int mit flachen Quadern [graphic,x,y,z,graphic,x,y,z,...]. Der Kartenfehler gibt ein leeres Array und eine Meldung aus; Keine Übereinstimmungen führen ebenfalls zu einem leeren Array.

<a name="entry-api-uo-gettilexym-verhalten"></a>
### Verhalten

- Folgt World.Map.GetTile(x,y).TNext und prüft tileStart<=Graphic<=tileEnd. Objekttypen werden nicht separat gefiltert: Es handelt sich um eine Zellkette, nicht nur um statische Elemente.
- Der Befehl liest die geladene Geometrie des Clients. Daten von einer anderen Karte/Facette werden nicht geladen. Der Parameter uoPath wird nicht zum Herunterladen von Dateien verwendet; Die Anzahl der Einträge entspricht der Länge des Arrays/4.

<a name="entry-api-uo-gettilexym-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-gettilexym-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettilexym-1-alle-diagramme-der-aktuellen-zelle-sind-ein-direktes-skript"></a>
#### 1. Alle Diagramme der aktuellen Zelle sind ein direktes Skript

**Parameter und Ablauf:**

- Jeder Eintrag belegt vier int.

```csharp
var tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,"");
UO.Print(Convert.ToString(ArrayLength(tiles)/4));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-gettilexym-2-graphic-und-höhe-drucken--skriptfunktion"></a>
#### 2. graphic und Höhe drucken – Skriptfunktion

**Parameter und Ablauf:**

- Die Indizes i und i+3 entsprechen graphic und z desselben Datensatzes.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
    for (int i = (int)(0); i <= ArrayLength(tiles) - 1; i += (int)(4))
    {
        UO.Print(Convert.ToString(tiles[i]) + " " + Convert.ToString(tiles[i + 3]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-gettilexym-3-reverse-range--skriptklasse"></a>
#### 3. Reverse Range – Skriptklasse

**Parameter und Ablauf:**

- Der Bereich 100..99 enthält kein graphic und erzeugt ein leeres Array.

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
        var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 100, 99, "");
        UO.Print(Convert.ToString(ArrayLength(tiles)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettilexym-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-gettilexym-uogettilexymx-y-map-tilestart-tileend-uopath--uogettilexymanyanyanyanyanyany"></a>
#### `UO.GetTileXYM(x, y, map, tileStart, tileEnd, uoPath)` — `UO.GetTileXYM(Any,Any,Any,Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `map` (Any), `tileStart` (Any), `tileEnd` (Any), `uoPath` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileXYM`](DE-Runtime-Helpers-E#helper-e5ba7598b36efea2).
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](DE-Runtime-Helpers-C#helper-c195d1df47f93812): `ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM`](DE-Runtime-Helpers-3#helper-3381bc5a5da7d9bf): `bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `uoPath.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)

            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettitle"></a>

[Українська](UO-Commands-17#entry-api-uo-gettitle) · [Русский](RU-UO-Commands-17#entry-api-uo-gettitle) · [English](EN-UO-Commands-13#entry-api-uo-gettitle) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettitle) · [Français](FR-UO-Commands-14#entry-api-uo-gettitle) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettitle) · [Español](ES-UO-Commands-14#entry-api-uo-gettitle) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettitle) · [日本語](JA-UO-Commands-15#entry-api-uo-gettitle) · [한국어](KO-UO-Commands-14#entry-api-uo-gettitle)

<a name="entry-api-uo-gettitle-uogettitle"></a>
## UO.GetTitle

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-gettitle-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetTitle(object? objID);
```

Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach dem Namen.

<a name="entry-api-uo-gettitle-parameter"></a>
### Parameter

- `objID` – Erforderliches serial/ID-Objekt, nicht type und nicht cliloc. Akzeptiert int, Dezimal-/Hex-Zeichenfolge, self, backpack, lasttarget, finditem oder den Namen AddObject. 0 bedeutet kein Objekt.

<a name="entry-api-uo-gettitle-rückgabewert"></a>
### Rückgabewert

string – Text des Titelfelds für Mobilgeräte. Leere Zeichenfolge, wenn der Titel unbekannt ist, das Objekt kein Zeichen ist oder ID fehlt. Es handelt sich nicht um serial, einen vollständigen Namen oder eine Reihe von Eigenschaften. GetAltName verwendet das gleiche Feld wie GetTitle.

<a name="entry-api-uo-gettitle-verhalten"></a>
### Verhalten

- Der Aufruf selbst liest lokale Daten, wartet nicht auf den Server und sendet keinen einzigen Klick. Um einen Namen/Titel anzufordern, verwenden Sie nur ClickOnObject; Die Antwort kommt asynchron.
- Für ein vorhandenes Zeichen ist auch eine leere Zeichenfolge akzeptabel. Die Exists-Prüfung beantwortet eine weitere Frage: ob das Objekt geladen ist.
- In dieser Implementierung wird der alternative Name dem Titelfeld des Charakters zugeordnet.

<a name="entry-api-uo-gettitle-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-gettitle-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetTitle("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettitle-1-titel-ihres-charakters--direktes-drehbuch"></a>
#### 1. Titel Ihres Charakters – direktes Drehbuch

**Parameter und Ablauf:**

- ObjID=self – Charakter des aktuellen Clients.
- title enthält nur den Titel; Ein leeres Feld bedeutet keinen Skriptfehler.

```csharp
var title = UO.GetTitle("self");
UO.Print(title);
```

<a name="entry-api-uo-gettitle-2-ausgewähltes-zeichen-prüfen--skriptfunktion"></a>
#### 2. Ausgewähltes Zeichen prüfen – Skriptfunktion

**Parameter und Ablauf:**

- ObjID=id – serial des letzten Ziels. GetName und Titel werden separat gelesen.
- Das Elementziel verfügt über kein Titelfeld und gibt eine leere Zeichenfolge aus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(id)))
    {
        var title = UO.GetTitle(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettitle-3-vor-dem-lesen-nach-namen-fragen--skriptklasse"></a>
#### 3. Vor dem Lesen nach Namen fragen – Skriptklasse

**Parameter und Ablauf:**

- 350 – Beispiel einer Pause in Millisekunden nach einem einzelnen Klick; Dies ist kein Getter-Parameter.
- Der Server antwortet möglicherweise später oder überträgt den Titel nicht. Behalten Sie die Behandlung leerer Zeichenfolgen bei.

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
        if (Truth(UO.Exists(id)))
        {
            UO.ClickOnObject(id);
            UO.Wait(350);
            UO.Print(UO.GetTitle(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettitle-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-gettitle-uogettitleobjid--uogettitleany"></a>
#### `UO.GetTitle(objID)` — `UO.GetTitle(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-360b98374ee0570c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTitle`](DE-Runtime-Helpers-D#helper-d7cc9f79cfb25bbc): `bridge.GetTitle(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "gettitle": return new InjectionValue(bridge.GetTitle(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettooltip"></a>

[Українська](UO-Commands-17#entry-api-uo-gettooltip) · [Русский](RU-UO-Commands-17#entry-api-uo-gettooltip) · [English](EN-UO-Commands-13#entry-api-uo-gettooltip) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettooltip) · [Français](FR-UO-Commands-14#entry-api-uo-gettooltip) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettooltip) · [Español](ES-UO-Commands-14#entry-api-uo-gettooltip) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettooltip) · [日本語](JA-UO-Commands-15#entry-api-uo-gettooltip) · [한국어](KO-UO-Commands-14#entry-api-uo-gettooltip)

<a name="entry-api-uo-gettooltip-uogettooltip"></a>
## UO.GetTooltip

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-gettooltip-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetTooltip(object? objID);
```

Liest den fertigen Objekteigenschaftentext aus OPL. GetTooltip und GetCliloc sind Synonyme.

<a name="entry-api-uo-gettooltip-parameter"></a>
### Parameter

- `objID` – Erforderliches serial/ID-Objekt, nicht type und nicht cliloc. Akzeptiert int, Dezimal-/Hex-Zeichenfolge, self, backpack, lasttarget, finditem oder den Namen AddObject. 0 bedeutet kein Objekt.

<a name="entry-api-uo-gettooltip-rückgabewert"></a>
### Rückgabewert

string – der Name und der Text der Eigenschaften, getrennt durch eine neue Zeile, oder nur der nicht leere Teil. Leerer String, wenn ObjID=0 oder wenn Eigenschaften nicht empfangen werden. Dies ist ein vorgefertigter Text; Numerisch ID cliloc und Parameter werden von GetTooltipRec zurückgegeben.

<a name="entry-api-uo-gettooltip-verhalten"></a>
### Verhalten

- Wenn der Eintrag bereits in OPL vorhanden ist, wird sein Text sofort zurückgegeben. Wenn kein Eintrag vorhanden ist, wird eine Eigenschaftsanforderung gesendet und eine Antwort wird bis zu 200 ms mit einer Überprüfung alle 10 ms erwartet. Eine Pause garantiert keine Antwort.
- Wir benötigen ein zugängliches Objekt und Unterstützung für Eigenschaften durch den Server. Ein leeres Ergebnis ist kein Beweis dafür, dass das Objekt nicht existiert: Verwenden Sie Exists separat.
- Der Text kann Server-Markup enthalten. Analysieren Sie numerische Eigenschaften nicht nach Zeilenposition. Verwenden Sie dazu GetTooltipRec.

<a name="entry-api-uo-gettooltip-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-gettooltip-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetTooltip("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettooltip-1-eigenschaften-eines-gegenstands-in-einem-rucksack--direktes-skript"></a>
#### 1. Eigenschaften eines Gegenstands in einem Rucksack – direktes Skript

**Parameter und Ablauf:**

- FindType: Gold 0x0EED, beliebig hue=-1, direkter Inhalt backpack. ObjID=Artikel – gefunden serial.
- Das Getter-Ergebnis ist Text, nicht die Goldmenge. Für die Menge verwenden Sie FindCount(item).

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    UO.Print(UO.GetTooltip(item));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltip-2-keine-antwort-verarbeiten--skriptfunktion"></a>
#### 2. Keine Antwort verarbeiten – Skriptfunktion

**Parameter und Ablauf:**

- ObjID=lasttarget muss auf das gewünschte Objekt zeigen.
- Eine leere Zeichenfolge wird separat verarbeitet; Es ist nicht erforderlich, die Anfrage automatisch in einer Endlosschleife zu wiederholen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.GetTooltip("lasttarget");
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

<a name="entry-api-uo-gettooltip-3-text-bis-zur-nächsten-aktion-speichern--skriptklasse"></a>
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
        var saved = UO.GetTooltip(id);
        UO.Print("Object: 0x" + Hex(id));
        UO.Print(saved);
        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettooltip-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-gettooltip-uogettooltipobjid--uogettooltipany"></a>
#### `UO.GetTooltip(objID)` — `UO.GetTooltip(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-fcebda33d6606690).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltip`](DE-Runtime-Helpers-A#helper-a6274cedb9841759): `bridge.GetTooltip(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getcliloc":

                case "gettooltip":

                    return new InjectionValue(bridge.GetTooltip(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettooltiprec"></a>

[Українська](UO-Commands-17#entry-api-uo-gettooltiprec) · [Русский](RU-UO-Commands-17#entry-api-uo-gettooltiprec) · [English](EN-UO-Commands-13#entry-api-uo-gettooltiprec) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettooltiprec) · [Français](FR-UO-Commands-14#entry-api-uo-gettooltiprec) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettooltiprec) · [Español](ES-UO-Commands-14#entry-api-uo-gettooltiprec) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettooltiprec) · [日本語](JA-UO-Commands-15#entry-api-uo-gettooltiprec) · [한국어](KO-UO-Commands-14#entry-api-uo-gettooltiprec)

<a name="entry-api-uo-gettooltiprec-uogettooltiprec"></a>
## UO.GetTooltipRec

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-gettooltiprec-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetTooltipRec(object? objID);
```

Liest strukturierte Eigenschaften: Cliloc ID und Parameter jedes Eintrags OPL.

<a name="entry-api-uo-gettooltiprec-parameter"></a>
### Parameter

- `objID` – Erforderliches serial/ID-Objekt, nicht type und nicht cliloc. Akzeptiert int, Dezimal-/Hex-Zeichenfolge, self, backpack, lasttarget, finditem oder den Namen AddObject. 0 bedeutet kein Objekt.

<a name="entry-api-uo-gettooltiprec-rückgabewert"></a>
### Rückgabewert

Array<Array> ist eine einzelne Momentaufnahme von Eigenschaftszeilen. Jede Zeile ist gleich [clilocID:int, Parameter:Array<string>]. rows[i][0] ist die Nummer der lokalisierten Nachricht, rows[i][1] ist ein Array von Parametern. ArrayLength(Zeilen) – Anzahl der Eigenschaften; ArrayLength(Parameter) – die Anzahl der Parameter für eine Eigenschaft. Ein leeres Array, wenn ObjID=0 oder keine Datensätze empfangen wurden. Dies ist keine Liste von ID-Elementen oder ein fertiger Text.

<a name="entry-api-uo-gettooltiprec-verhalten"></a>
### Verhalten

- Der Cache-Eintrag wird sofort zurückgegeben. Wenn OPL fehlt, werden Eigenschaften mit einer Wartezeit von bis zu 120 ms abgefragt; Durch den Abbruch des Vorgangs wird die Wartezeit unterbrochen. Das bekannte leere OPL löst keine Vorfreude aus.
- Die anfänglichen Service-Registerkarten werden wie in ClilocLoader übersprungen. Leere interne Parameter speichern Positionen; #Die Nummer wird zur späteren Lokalisierung als Zeichenfolge gespeichert. Unbekannte Parameter erzeugen ein leeres Array.
- Durch das Ändern des zurückgegebenen Arrays wird der Cache des Clients nicht geändert. Für Text verwenden Sie GetTooltip/GetCliloc; um eine Zeile zu übersetzen - GetClilocByID(clilocID, Parameter).

<a name="entry-api-uo-gettooltiprec-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-gettooltiprec-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetTooltipRec("lasttarget");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettooltiprec-1-alle-objektnummern-anzeigen--direktes-skript"></a>
#### 1. Alle Objektnummern anzeigen – direktes Skript

**Parameter und Ablauf:**

- ObjID=lasttarget – Objekt. rows enthält Eigenschaften, i ist der Index von 0. row[0] ist cliloc, nicht serial.
- Die Schleife schlägt bei einem leeren Array fehl. Jeder Datensatz wird einmal verarbeitet.

```csharp
var rows = UO.GetTooltipRec("lasttarget");
var i = 0;
while (Truth(i < ArrayLength(rows)))
{
    var row = rows[i];
    UO.Print("Cliloc: " + Convert.ToString(row[0]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltiprec-2-übersetzen-sie-jeden-datensatz-mit-seinen-parametern--skriptfunktion"></a>
#### 2. Übersetzen Sie jeden Datensatz mit seinen Parametern – Skriptfunktion

**Parameter und Ablauf:**

- GetClilocByID empfängt clilocID=row[0] und Substitution array=row[1].
- Die Parameter werden in Ordnung gehalten. Übergeben Sie nicht die gesamte Zeile anstelle eines Arrays von Parametern.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var rows = UO.GetTooltipRec("lasttarget");
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        var text = UO.GetClilocByID(row[0], row[1]);
        UO.Print(text);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettooltiprec-3-rufen-sie-den-numerischen-parameter-einer-bekannten-eigenschaft-ab--skriptklasse"></a>
#### 3. Rufen Sie den numerischen Parameter einer bekannten Eigenschaft ab – Skriptklasse

**Parameter und Ablauf:**

- gesucht – Beispiel für ID-Eigenschaften; durch den gewünschten Cliloc ersetzen. args[0] ist der erste Parameter, zunächst ein string.
- Die Anzahl der Parameter und das Zahlenformat werden vor Val überprüft. Der Parameter kann Text oder ein #cliloc-Link sein.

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
        var wanted = 1060401;
        var i = 0;
        while (Truth(i < ArrayLength(rows)))
        {
            var row = rows[i];
            var args = row[1];
            if (Truth(row[0] == wanted) && Truth(ArrayLength(args) > 0))
            {
                if (Truth(IsNumeric(args[0])))
                {
                    UO.Print("Value: " + Convert.ToString(Val(args[0])));
                }
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettooltiprec-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-gettooltiprec-uogettooltiprecobjid--uogettooltiprecany"></a>
#### `UO.GetTooltipRec(objID)` — `UO.GetTooltipRec(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `dynamic` / `Array`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-4d5a2ca7814a1250).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTooltipRecords`](DE-Runtime-Helpers-F#helper-f1fa2dac15e6c48d): `bridge.GetTooltipRecords(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "gettooltiprec":

                    return new InjectionValue(bridge.GetTooltipRecords(Arg(0)).Select(entry =>

                        new InjectionValue(new[]

                        {

                            new InjectionValue(entry.ClilocID),

                            new InjectionValue(entry.Parameters.Select(value => new InjectionValue(value)).ToArray())

                        })).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettradecontainer"></a>

[Українська](UO-Commands-17#entry-api-uo-gettradecontainer) · [Русский](RU-UO-Commands-17#entry-api-uo-gettradecontainer) · [English](EN-UO-Commands-13#entry-api-uo-gettradecontainer) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettradecontainer) · [Français](FR-UO-Commands-15#entry-api-uo-gettradecontainer) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettradecontainer) · [Español](ES-UO-Commands-14#entry-api-uo-gettradecontainer) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettradecontainer) · [日本語](JA-UO-Commands-15#entry-api-uo-gettradecontainer) · [한국어](KO-UO-Commands-15#entry-api-uo-gettradecontainer)

<a name="entry-api-uo-gettradecontainer-uogettradecontainer"></a>
## UO.GetTradeContainer

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-gettradecontainer-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetTradeContainer(object? tradeNum, object? num);
```

Gibt den numerischen serial eines von zwei Austauschcontainern zurück.

<a name="entry-api-uo-gettradecontainer-parameter"></a>
### Parameter

- `tradeNum` – Ganzzahl: aktuelle Fensternummer von 1 bis TradeCount(). 0 und negative Werte sind nicht zulässig. Das ist nicht serial.
- `num` – 1 – eigener Container, 2 – Partner-Container. Die restlichen Werte geben 0 zurück.

<a name="entry-api-uo-gettradecontainer-rückgabewert"></a>
### Rückgabewert

int: 32 Bit serial Container; 0 wenn kein Fenster oder falsche Nummer vorhanden ist. Das ist nicht type. Das höchstwertige Bit bleibt erhalten: prüfen Sie != 0, nicht > 0 oder == true.

<a name="entry-api-uo-gettradecontainer-verhalten"></a>
### Verhalten

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade Zahlenfenster mit 1; TradeContainer/TradeOpponent/TradeName und alle Formen von TradeCheck – ab 0. Dies ist eine offensichtliche Kompatibilität dieses Clients: Externe Nachschlagewerke für verschiedene Engines verwenden unterschiedliche Referenzpunkte.
- Das Lesen erfolgt im Spielthread unter Verwendung von Live-Fenstern der aktuellen Welt. Geschlossene Fenster zählen nicht. Leseaufrufe senden keine Pakete und warten nicht auf eine Antwort. Die Reihenfolge von UI kann sich beim Öffnen, Schließen und Verschieben des Fensters nach oben ändern; Die Nummer ist keine dauerhafte Kennung.
- ConfirmTrade und sein TradeCheck-Datensatz senden das Paket nur, wenn sich die Zustimmung ändert. Die Zustimmung einer anderen Person wird vom Server bestimmt. CancelTrade sendet die Stornierung einmalig. 1/true ist der örtliche Status/die Verarbeitung und keine Garantie für den Abschluss des Austauschs. Namen und beide Vereinbarungen beweisen nicht, dass sich die Zusammensetzung der Gegenstände nicht geändert hat.

<a name="entry-api-uo-gettradecontainer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-gettradecontainer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetTradeContainer(1, 1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettradecontainer-1-direktes-lesen-oder-handeln--direktes-drehbuch"></a>
#### 1. Direktes Lesen oder Handeln – direktes Drehbuch

**Parameter und Ablauf:**

- Der Aufruf erfolgt einmalig, das Ergebnis wird in value/result gespeichert. 0 ist der erste Index, 1 ist die erste Zahl (siehe Syntax dieses Befehls). HEX zeigt numerisches serial; Konvertieren.ToString – Zahl oder Zeichenfolge.

```csharp
var value = UO.GetTradeContainer(1, 1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradecontainer-2-andere-skripte-und-optionen--skriptfunktion"></a>
#### 2. Andere Skripte und Optionen – Skriptfunktion

**Parameter und Ablauf:**

- total – Momentaufnahme der Anzahl der Fenster; index – aktueller Index/Nummer. Das Aufzählungsbeispiel bestätigt nichts. In GetTradeContainer lesen zwei Aufrufe ihren Container (1) und den eines anderen (2) des ersten Fensters (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ours = UO.GetTradeContainer(1, 1);
    var theirs = UO.GetTradeContainer(1, 2);
    UO.Print(Hex(ours) + " / " + Hex(theirs));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradecontainer-3-vollständiger-helfer-mit-allen-funktionen--skriptklasse"></a>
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
        var value = ReadTradeValue(1);
        UO.Print(Hex(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return 0;
        }

        return UO.GetTradeContainer(index, 1);
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettradecontainer-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-gettradecontainer-uogettradecontainertradenum-num--uogettradecontaineranyany"></a>
#### `UO.GetTradeContainer(tradeNum, num)` — `UO.GetTradeContainer(Any,Any)`

**Parameter:** `tradeNum` (Any), `num` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a9168436bca9384f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeContainer`](DE-Runtime-Helpers-4#helper-4f25c3323732446c): `bridge.GetTradeContainer(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "gettradecontainer": return new InjectionValue(bridge.GetTradeContainer(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettradeopponent"></a>

[Українська](UO-Commands-17#entry-api-uo-gettradeopponent) · [Русский](RU-UO-Commands-17#entry-api-uo-gettradeopponent) · [English](EN-UO-Commands-13#entry-api-uo-gettradeopponent) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettradeopponent) · [Français](FR-UO-Commands-15#entry-api-uo-gettradeopponent) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettradeopponent) · [Español](ES-UO-Commands-14#entry-api-uo-gettradeopponent) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettradeopponent) · [日本語](JA-UO-Commands-15#entry-api-uo-gettradeopponent) · [한국어](KO-UO-Commands-15#entry-api-uo-gettradeopponent)

<a name="entry-api-uo-gettradeopponent-uogettradeopponent"></a>
## UO.GetTradeOpponent

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-gettradeopponent-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetTradeOpponent(object? tradeNum);
```

Gibt den numerischen serial des Partnerzeichens zurück.

<a name="entry-api-uo-gettradeopponent-parameter"></a>
### Parameter

- `tradeNum` – Ganzzahl: aktuelle Fensternummer von 1 bis TradeCount(). 0 und negative Werte sind nicht zulässig. Das ist nicht serial.

<a name="entry-api-uo-gettradeopponent-rückgabewert"></a>
### Rückgabewert

int: serial Zeichen aus LocalSerial Fenster; 0 wenn kein Fenster vorhanden ist. Kein Container und kein bool; check != 0.

<a name="entry-api-uo-gettradeopponent-verhalten"></a>
### Verhalten

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade Zahlenfenster mit 1; TradeContainer/TradeOpponent/TradeName und alle Formen von TradeCheck – ab 0. Dies ist eine offensichtliche Kompatibilität dieses Clients: Externe Nachschlagewerke für verschiedene Engines verwenden unterschiedliche Referenzpunkte.
- Das Lesen erfolgt im Spielthread unter Verwendung von Live-Fenstern der aktuellen Welt. Geschlossene Fenster zählen nicht. Leseaufrufe senden keine Pakete und warten nicht auf eine Antwort. Die Reihenfolge von UI kann sich beim Öffnen, Schließen und Verschieben des Fensters nach oben ändern; Die Nummer ist keine dauerhafte Kennung.
- ConfirmTrade und sein TradeCheck-Datensatz senden das Paket nur, wenn sich die Zustimmung ändert. Die Zustimmung einer anderen Person wird vom Server bestimmt. CancelTrade sendet die Stornierung einmalig. 1/true ist der örtliche Status/die Verarbeitung und keine Garantie für den Abschluss des Austauschs. Namen und beide Vereinbarungen beweisen nicht, dass sich die Zusammensetzung der Gegenstände nicht geändert hat.

<a name="entry-api-uo-gettradeopponent-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-gettradeopponent-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetTradeOpponent(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettradeopponent-1-direktes-lesen-oder-handeln--direktes-drehbuch"></a>
#### 1. Direktes Lesen oder Handeln – direktes Drehbuch

**Parameter und Ablauf:**

- Der Aufruf erfolgt einmalig, das Ergebnis wird in value/result gespeichert. 0 ist der erste Index, 1 ist die erste Zahl (siehe Syntax dieses Befehls). HEX zeigt numerisches serial; Konvertieren.ToString – Zahl oder Zeichenfolge.

```csharp
var value = UO.GetTradeOpponent(1);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradeopponent-2-andere-skripte-und-optionen--skriptfunktion"></a>
#### 2. Andere Skripte und Optionen – Skriptfunktion

**Parameter und Ablauf:**

- total – Momentaufnahme der Anzahl der Fenster; index – aktueller Index/Nummer. Das Aufzählungsbeispiel bestätigt nichts. In GetTradeContainer lesen zwei Aufrufe ihren Container (1) und den eines anderen (2) des ersten Fensters (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(1); index <= total - 0; index += (int)(1))
    {
        var value = UO.GetTradeOpponent(index);
        UO.Print(Convert.ToString(index) + ": " + Hex(value));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-gettradeopponent-3-vollständiger-helfer-mit-allen-funktionen--skriptklasse"></a>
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
        var value = ReadTradeValue(1);
        UO.Print(Hex(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return 0;
        }

        return UO.GetTradeOpponent(index);
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettradeopponent-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-gettradeopponent-uogettradeopponenttradenum--uogettradeopponentany"></a>
#### `UO.GetTradeOpponent(tradeNum)` — `UO.GetTradeOpponent(Any)`

**Parameter:** `tradeNum` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-fef7d3a8ed043652).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponent`](DE-Runtime-Helpers-0#helper-0a6d6b7119f461ab): `bridge.GetTradeOpponent(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "gettradeopponent": return new InjectionValue(bridge.GetTradeOpponent(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettradeopponentname"></a>

[Українська](UO-Commands-17#entry-api-uo-gettradeopponentname) · [Русский](RU-UO-Commands-17#entry-api-uo-gettradeopponentname) · [English](EN-UO-Commands-13#entry-api-uo-gettradeopponentname) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettradeopponentname) · [Français](FR-UO-Commands-15#entry-api-uo-gettradeopponentname) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettradeopponentname) · [Español](ES-UO-Commands-14#entry-api-uo-gettradeopponentname) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettradeopponentname) · [日本語](JA-UO-Commands-15#entry-api-uo-gettradeopponentname) · [한국어](KO-UO-Commands-15#entry-api-uo-gettradeopponentname)

<a name="entry-api-uo-gettradeopponentname-uogettradeopponentname"></a>
## UO.GetTradeOpponentName

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-gettradeopponentname-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetTradeOpponentName(object? tradeNum);
```

Gibt den zusammen mit dem Austauschfenster erhaltenen Partnernamen zurück.

<a name="entry-api-uo-gettradeopponentname-parameter"></a>
### Parameter

- `tradeNum` – Ganzzahl: aktuelle Fensternummer von 1 bis TradeCount(). 0 und negative Werte sind nicht zulässig. Das ist nicht serial.

<a name="entry-api-uo-gettradeopponentname-rückgabewert"></a>
### Rückgabewert

string: Name aus dem Exchange-Eröffnungspaket; leere Zeichenfolge, wenn kein Fenster oder Name vorhanden ist. Fragt nicht noch einmal nach dem Namen.

<a name="entry-api-uo-gettradeopponentname-verhalten"></a>
### Verhalten

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade Zahlenfenster mit 1; TradeContainer/TradeOpponent/TradeName und alle Formen von TradeCheck – ab 0. Dies ist eine offensichtliche Kompatibilität dieses Clients: Externe Nachschlagewerke für verschiedene Engines verwenden unterschiedliche Referenzpunkte.
- Das Lesen erfolgt im Spielthread unter Verwendung von Live-Fenstern der aktuellen Welt. Geschlossene Fenster zählen nicht. Leseaufrufe senden keine Pakete und warten nicht auf eine Antwort. Die Reihenfolge von UI kann sich beim Öffnen, Schließen und Verschieben des Fensters nach oben ändern; Die Nummer ist keine dauerhafte Kennung.
- ConfirmTrade und sein TradeCheck-Datensatz senden das Paket nur, wenn sich die Zustimmung ändert. Die Zustimmung einer anderen Person wird vom Server bestimmt. CancelTrade sendet die Stornierung einmalig. 1/true ist der örtliche Status/die Verarbeitung und keine Garantie für den Abschluss des Austauschs. Namen und beide Vereinbarungen beweisen nicht, dass sich die Zusammensetzung der Gegenstände nicht geändert hat.

<a name="entry-api-uo-gettradeopponentname-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-gettradeopponentname-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetTradeOpponentName(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettradeopponentname-1-direktes-lesen-oder-handeln--direktes-drehbuch"></a>
#### 1. Direktes Lesen oder Handeln – direktes Drehbuch

**Parameter und Ablauf:**

- Der Aufruf erfolgt einmalig, das Ergebnis wird in value/result gespeichert. 0 ist der erste Index, 1 ist die erste Zahl (siehe Syntax dieses Befehls). HEX zeigt numerisches serial; Konvertieren.ToString – Zahl oder Zeichenfolge.

```csharp
var value = UO.GetTradeOpponentName(1);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-gettradeopponentname-2-andere-skripte-und-optionen--skriptfunktion"></a>
#### 2. Andere Skripte und Optionen – Skriptfunktion

**Parameter und Ablauf:**

- total – Momentaufnahme der Anzahl der Fenster; index – aktueller Index/Nummer. Das Aufzählungsbeispiel bestätigt nichts. In GetTradeContainer lesen zwei Aufrufe ihren Container (1) und den eines anderen (2) des ersten Fensters (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(1); index <= total - 0; index += (int)(1))
    {
        var value = UO.GetTradeOpponentName(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-gettradeopponentname-3-vollständiger-helfer-mit-allen-funktionen--skriptklasse"></a>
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
        var value = ReadTradeValue(1);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 1) || Truth(index >= total + 1))
        {
            return "";
        }

        return UO.GetTradeOpponentName(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettradeopponentname-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-gettradeopponentname-uogettradeopponentnametradenum--uogettradeopponentnameany"></a>
#### `UO.GetTradeOpponentName(tradeNum)` — `UO.GetTradeOpponentName(Any)`

**Parameter:** `tradeNum` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a422fc033dd56d44).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTradeOpponentName`](DE-Runtime-Helpers-7#helper-7448292fe0f6224a): `bridge.GetTradeOpponentName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "gettradeopponentname": return new InjectionValue(bridge.GetTradeOpponentName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-gettype"></a>

[Українська](UO-Commands-17#entry-api-uo-gettype) · [Русский](RU-UO-Commands-17#entry-api-uo-gettype) · [English](EN-UO-Commands-13#entry-api-uo-gettype) · [Deutsch](DE-UO-Commands-14#entry-api-uo-gettype) · [Français](FR-UO-Commands-15#entry-api-uo-gettype) · [Italiano](IT-UO-Commands-14#entry-api-uo-gettype) · [Español](ES-UO-Commands-14#entry-api-uo-gettype) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-gettype) · [日本語](JA-UO-Commands-15#entry-api-uo-gettype) · [한국어](KO-UO-Commands-15#entry-api-uo-gettype)

<a name="entry-api-uo-gettype-uogettype"></a>
## UO.GetType

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-gettype-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetType(object? objID);
```

Liest den numerischen graphic eines Elements oder body eines Zeichens.

<a name="entry-api-uo-gettype-parameter"></a>
### Parameter

<a name="entry-api-uo-gettype-rückgabewert"></a>
### Rückgabewert

int - graphic/type eines Gegenstands oder body eines Charakters, zum Beispiel 0x0EED (3821) für Gold. Der Wert 0 wird zurückgegeben, wenn das Objekt nicht gefunden wird. GetType gibt weder serial noch den Text „0x...“ zurück; die Stringform ist durch GetGraphic gegeben.

<a name="entry-api-uo-gettype-verhalten"></a>
### Verhalten

- Der Befehl liest die lokalen Daten des Clients. Es sendet kein Ziel und ändert das Objekt auf dem Server nicht.
- Die Zahl 0 kann ein gültiger Datenwert sein. Überprüfen Sie das Fehlen eines Objekts anhand von Exists(serial) und nicht nur anhand des Werts seiner Eigenschaft.

<a name="entry-api-uo-gettype-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-gettype-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetType("lastobject");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-gettype-1-vergleichen-sie-numerisches-type-mit-einer-konstante--direktes-skript"></a>
#### 1. Vergleichen Sie numerisches type mit einer Konstante – direktes Skript

**Parameter und Ablauf:**

- ObjID="lastobject" – Alias ​​eines bestimmten Objekts.
- 0x0EED ist die Anzahl von graphic; Der Vergleich sucht nicht nach einem Objekt mit einem solchen serial.

```csharp
var graphic = UO.GetType("lastobject");
if (Truth(graphic == 0x0EED))
{
    UO.Print("Gold graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-gettype-2-holen-sie-sich-type-eigenen-rucksack--skriptfunktion"></a>
#### 2. Holen Sie sich type eigenen Rucksack – Skriptfunktion

**Parameter und Ablauf:**

- ObjID="backpack" – aktueller Rucksack.
- Convert.ToString formatiert die zurückgegebene Zahl für die Ausgabe.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var graphic = UO.GetType("backpack");
    UO.Print("Backpack type: " + Convert.ToString(graphic));
    return null;
}
```

<a name="entry-api-uo-gettype-3-überprüfen-sie-die-objektexistenz-bevor-sie-type--skriptklasse-lesen"></a>
#### 3. Überprüfen Sie die Objektexistenz, bevor Sie type – Skriptklasse lesen

**Parameter und Ablauf:**

- Die leere Zeichenfolge FindType wird vor Exists überprüft.
- Exists gibt den booleschen Wert 1/0 zurück; GetType gibt die Zahl graphic zurück.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            if (Truth(UO.Exists(item)))
            {
                UO.Print("Type: " + Convert.ToString(UO.GetType(item)));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-gettype-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-gettype-uogettypeobjid--uogettypeany"></a>
#### `UO.GetType(objID)` — `UO.GetType(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-5515e7422f2a4933).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](DE-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "gettype": return new InjectionValue(bridge.GetGraphics(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getusercodepage"></a>

[Українська](UO-Commands-17#entry-api-uo-getusercodepage) · [Русский](RU-UO-Commands-17#entry-api-uo-getusercodepage) · [English](EN-UO-Commands-13#entry-api-uo-getusercodepage) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getusercodepage) · [Français](FR-UO-Commands-15#entry-api-uo-getusercodepage) · [Italiano](IT-UO-Commands-14#entry-api-uo-getusercodepage) · [Español](ES-UO-Commands-14#entry-api-uo-getusercodepage) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getusercodepage) · [日本語](JA-UO-Commands-15#entry-api-uo-getusercodepage) · [한국어](KO-UO-Commands-15#entry-api-uo-getusercodepage)

<a name="entry-api-uo-getusercodepage-uogetusercodepage"></a>
## UO.GetUserCodepage

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getusercodepage-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetUserCodepage();
```

Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen.

<a name="entry-api-uo-getusercodepage-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-getusercodepage-rückgabewert"></a>
### Rückgabewert

int – Encoding.Default.CodePage des aktuellen Prozesses. Dies ist die Kodierung .NET, nicht die ausgewählte Sprachkodierung UO.

<a name="entry-api-uo-getusercodepage-verhalten"></a>
### Verhalten

- Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen. Der Wert hängt von der Umgebung ab.NET; Es kann nicht als garantiertes Windows ANSI angesehen werden.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

<a name="entry-api-uo-getusercodepage-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getusercodepage-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetUserCodepage();
UO.Print("GetUserCodepage: " + Convert.ToString(result));
```

<a name="entry-api-uo-getusercodepage-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Gibt Encoding.Default.CodePage zurück, ohne die Profileinstellungen zu lesen.

```csharp
UO.Print(UO.GetUserCodepage());
```

<a name="entry-api-uo-getusercodepage-2-explizite-option--skriptfunktion"></a>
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

<a name="entry-api-uo-getusercodepage-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
<a name="entry-api-uo-getusercodepage-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getusercodepage-uogetusercodepage--uogetusercodepage"></a>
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


<a name="entry-api-uo-getuserstatic"></a>

[Українська](UO-Commands-17#entry-api-uo-getuserstatic) · [Русский](RU-UO-Commands-17#entry-api-uo-getuserstatic) · [English](EN-UO-Commands-13#entry-api-uo-getuserstatic) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getuserstatic) · [Français](FR-UO-Commands-15#entry-api-uo-getuserstatic) · [Italiano](IT-UO-Commands-14#entry-api-uo-getuserstatic) · [Español](ES-UO-Commands-14#entry-api-uo-getuserstatic) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getuserstatic) · [日本語](JA-UO-Commands-15#entry-api-uo-getuserstatic) · [한국어](KO-UO-Commands-15#entry-api-uo-getuserstatic)

<a name="entry-api-uo-getuserstatic-uogetuserstatic"></a>
## UO.GetUserStatic

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getuserstatic-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GetUserStatic(object? id);
```

Liest einen gespeicherten statischen Benutzerdatensatz.

<a name="entry-api-uo-getuserstatic-parameter"></a>
### Parameter

- `id` - int ID, erhalten durch AddUserStatic; nicht das graphic/type und nicht das serial der Welt.

<a name="entry-api-uo-getuserstatic-rückgabewert"></a>
### Rückgabewert

string – gespeicherter serialisierter Datensatz; unbekannt ID ergibt eine leere Zeichenfolge.

<a name="entry-api-uo-getuserstatic-verhalten"></a>
### Verhalten

- state.UserStatics.TryGetValue gibt die Zeichenfolge zurück, ohne sie zu analysieren. Geometrische Notation - „graphic|x|y|z|hue|map“; Bei alten Texteinträgen kann es sich um einen anderen Text handeln.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-getuserstatic-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getuserstatic-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetUserStatic(1);
UO.Print("GetUserStatic: " + Convert.ToString(result));
```

<a name="entry-api-uo-getuserstatic-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest einen gespeicherten statischen Benutzerdatensatz.

```csharp
UO.Print(UO.GetUserStatic(1));
```

<a name="entry-api-uo-getuserstatic-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- state.UserStatics.TryGetValue gibt die Zeichenfolge zurück, ohne sie zu analysieren. Geometrische Notation - „graphic|x|y|z|hue|map“; Bei alten Texteinträgen kann es sich um einen anderen Text handeln.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getuserstatic-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.GetUserStatic(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getuserstatic-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getuserstatic-uogetuserstaticid--uogetuserstaticany"></a>
#### `UO.GetUserStatic(id)` — `UO.GetUserStatic(Any)`

**Parameter:** `id` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserStatic`](DE-Runtime-Helpers-6#helper-6ca2648abc52b697).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetUserStatic(InjectionValue id)

            => state.UserStatics.TryGetValue(NumberConversions.ToInt(id), out string value) ? value : string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getuserstatics"></a>

[Українська](UO-Commands-17#entry-api-uo-getuserstatics) · [Русский](RU-UO-Commands-17#entry-api-uo-getuserstatics) · [English](EN-UO-Commands-13#entry-api-uo-getuserstatics) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getuserstatics) · [Français](FR-UO-Commands-15#entry-api-uo-getuserstatics) · [Italiano](IT-UO-Commands-14#entry-api-uo-getuserstatics) · [Español](ES-UO-Commands-14#entry-api-uo-getuserstatics) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getuserstatics) · [日本語](JA-UO-Commands-16#entry-api-uo-getuserstatics) · [한국어](KO-UO-Commands-15#entry-api-uo-getuserstatics)

<a name="entry-api-uo-getuserstatics-uogetuserstatics"></a>
## UO.GetUserStatics

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getuserstatics-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetUserStatics();
```

Liest den Status.UserStatics.

<a name="entry-api-uo-getuserstatics-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-getuserstatics-rückgabewert"></a>
### Rückgabewert

Array von Strings [id, serializedText], sortiert nach ID. Jede ID ist int, serializedText - string; Ein leeres Wörterbuch ergibt ein leeres Array.

<a name="entry-api-uo-getuserstatics-verhalten"></a>
### Verhalten

- Liest den Status.UserStatics. Die geometrische Notation wird als „graphic|x|y|z|hue|map“ gespeichert; Ältere Texteinträge AddUserStatic können ein anderes Format haben. Dabei handelt es sich um lokale Benutzereinträge, nicht nur um statische Karten.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-getuserstatics-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getuserstatics-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetUserStatics();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getuserstatics-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest den Status.UserStatics.

```csharp
var records = UO.GetUserStatics();
UO.Print(UO.GetArrayLength(records));
```

<a name="entry-api-uo-getuserstatics-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Liest den Status.UserStatics. Die geometrische Notation wird als „graphic|x|y|z|hue|map“ gespeichert; Ältere Texteinträge AddUserStatic können ein anderes Format haben. Dabei handelt es sich um lokale Benutzereinträge, nicht nur um statische Karten.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var records = UO.GetUserStatics();
    if (Truth(UO.GetArrayLength(records) > 0))
    {
        UO.Print(records[0][0]);
        UO.Print(records[0][1]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getuserstatics-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        var before = UO.GetUserStatics();
        UO.Wait(500);
        var after = UO.GetUserStatics();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getuserstatics-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getuserstatics-uogetuserstatics--uogetuserstatics"></a>
#### `UO.GetUserStatics()` — `UO.GetUserStatics()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserStatics`](DE-Runtime-Helpers-A#helper-a0bf85e9c2a4a7d5).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetUserStatics()

            => new InjectionValue(state.UserStatics.OrderBy(pair => pair.Key)

                .Select(pair => new InjectionValue(new[] { new InjectionValue(pair.Key), new InjectionValue(pair.Value) }))

                .ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getwalkmounttimer"></a>

<a name="entry-api-uo-getwalkmounttimer-uogetwalkmounttimer"></a>
## UO.GetWalkMountTimer

[Українська](UO-Topic-movement#uo-getwalkmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkmounttimer)

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-c-signaturen"></a>
<a name="entry-api-uo-getwalkmounttimer-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetWalkMountTimer();
```

Zeigt das konfigurierte Intervall eines Schrittes beim Pferderücken in Millisekunden an. Nützlich, um den Modus zu überprüfen, das Timing abzuschätzen und die Einstellung zu speichern, bevor Sie vorübergehend langsamer fahren.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-parameter"></a>
<a name="entry-api-uo-getwalkmounttimer-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-rückgabewert"></a>
<a name="entry-api-uo-getwalkmounttimer-rückgabewert"></a>
### Rückgabewert

int von 200 bis einschließlich 2000 – konfiguriertes Intervall in Millisekunden. Der Standardwert ist 200. Dies ist die Anzahl, nicht true/false, nicht ID und nicht die Anzahl der durchlaufenen Zellen.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-verhalten"></a>
<a name="entry-api-uo-getwalkmounttimer-verhalten"></a>
### Verhalten

- Die Einstellung gilt für den Fahrmodus. Der standardmäßige und minimal zulässige Wert beträgt 200 ms; die Obergrenze liegt bei 2000 ms. Die anderen drei Modi haben separate Einstellungen.
- Dies ist das lokale Bewegungsintervall des Charakters, nicht Ping, FPS, Pathfinding-Timeout oder gemessene Serverschrittdauer. Eine Erhöhung der Zahl verlangsamt die Bewegung; Eine Verringerung unter das Standardintervall führt nicht zu einer Beschleunigung des Paketversands.
- Das Team selbst setzt sich nicht in Bewegung, besteigt nicht das Reittier und ändert den Geh-/Laufmodus nicht. Der Modus wird während der Fahrt ausgewählt; Der vom Server vorgegebene Geschwindigkeitsmodus und Flug werden vom Client ebenfalls berücksichtigt.
- Die Einstellung ist allgemein für die Bewegung dieses Clients: Sie kann durch manuelle Steuerung, Kartenroute und andere Skripte verwendet werden. Wenn Sie ihn vorübergehend ändern, behalten Sie den vorherigen Wert bei und stellen ihn nach dem Vorgang wieder her. Ändern Sie nicht gleichzeitig einen Modus aus mehreren Verfahren.
- Wende- und Abweichungsschritte unterscheiden sich von normalen Bewegungen. Serverbestätigungen, Kommunikationsverzögerungen und Hindernisse können die tatsächliche Zeit verlängern. Der Client sendet keine Reihe beschleunigter Schritte, um fehlende Frames nachzuholen.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-eigenständige-c-skripte"></a>
<a name="entry-api-uo-getwalkmounttimer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-einfaches-beispiel"></a>
<a name="entry-api-uo-getwalkmounttimer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetWalkMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-1-überprüfen-sie-das-aktuelle-intervall--direktes-skript"></a>
<a name="entry-api-uo-getwalkmounttimer-1-überprüfen-sie-das-aktuelle-intervall--direktes-skript"></a>
#### 1. Überprüfen Sie das aktuelle Intervall – direktes Skript

**Parameter und Ablauf:**

- UO.GetWalkMountTimer() wird ohne Argumente aufgerufen. delayMs – Intervall des Gehens zu Pferd; andere Modi werden hier nicht gemessen.

```csharp
var delayMs = UO.GetWalkMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-2-schätzen-sie-den-beitrag-von-verzögerungen-zu-einer-kurzen-route--szenariofunktion"></a>
<a name="entry-api-uo-getwalkmounttimer-2-schätzen-sie-den-beitrag-von-verzögerungen-zu-einer-kurzen-route--szenariofunktion"></a>
#### 2. Schätzen Sie den Beitrag von Verzögerungen zu einer kurzen Route – Szenariofunktion

**Parameter und Ablauf:**

- steps=5 ist die Anzahl der auszuwertenden Schritte, kein Befehlsparameter. Die Multiplikation ergibt nur den Beitrag der konfigurierten Verzögerungen; Es handelt sich nicht um eine Zusage der Ankunftszeit oder eine Zeitüberschreitung der Route.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetWalkMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-3-entfernen-sie-die-zuvor-hinzugefügte-verlangsamung--skriptklasse"></a>
<a name="entry-api-uo-getwalkmounttimer-3-entfernen-sie-die-zuvor-hinzugefügte-verlangsamung--skriptklasse"></a>
#### 3. Entfernen Sie die zuvor hinzugefügte Verlangsamung – Skriptklasse

**Parameter und Ablauf:**

- vorherige wird mit 200 ms verglichen. Das Standardintervall ist eingestellt, die anderen drei Modi sind gespeichert. Der Charakter weicht der Herausforderung selbst nicht aus.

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
        var previous = UO.GetWalkMountTimer();
        if (Truth(previous > 200))
        {
            UO.SetWalkMountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-implementierung-des-befehls"></a>
<a name="entry-api-uo-getwalkmounttimer-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkmounttimer-uogetwalkmounttimer--uogetwalkmounttimer"></a>
<a name="entry-api-uo-getwalkmounttimer-uogetwalkmounttimer--uogetwalkmounttimer"></a>
#### `UO.GetWalkMountTimer()` — `UO.GetWalkMountTimer()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#helper-94b3a30973f11448).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getwalkmounttimer": return new InjectionValue(state.WalkMountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getwalkmounttimer-uo-getwalkunmounttimer"></a>


<a name="entry-api-uo-getwalkunmounttimer"></a>

<a name="entry-api-uo-getwalkunmounttimer-uogetwalkunmounttimer"></a>
## UO.GetWalkUnmountTimer

[Українська](UO-Topic-movement#uo-getwalkunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkunmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkunmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkunmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkunmounttimer)

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-c-signaturen"></a>
<a name="entry-api-uo-getwalkunmounttimer-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetWalkUnmountTimer();
```

Zeigt das konfigurierte Intervall eines Gehschritts in Millisekunden an. Nützlich, um den Modus zu überprüfen, das Timing abzuschätzen und die Einstellung zu speichern, bevor Sie vorübergehend langsamer fahren.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-parameter"></a>
<a name="entry-api-uo-getwalkunmounttimer-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-rückgabewert"></a>
<a name="entry-api-uo-getwalkunmounttimer-rückgabewert"></a>
### Rückgabewert

int von 400 bis einschließlich 2000 – konfiguriertes Intervall in Millisekunden. Der Standardwert ist 400. Dies ist die Anzahl, nicht true/false, nicht ID und nicht die Anzahl der durchlaufenen Zellen.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-verhalten"></a>
<a name="entry-api-uo-getwalkunmounttimer-verhalten"></a>
### Verhalten

- Die Einstellung gilt für den Gehmodus. Der standardmäßige und minimal zulässige Wert beträgt 400 ms; die Obergrenze liegt bei 2000 ms. Die anderen drei Modi haben separate Einstellungen.
- Dies ist das lokale Bewegungsintervall des Charakters, nicht Ping, FPS, Pathfinding-Timeout oder gemessene Serverschrittdauer. Eine Erhöhung der Zahl verlangsamt die Bewegung; Eine Verringerung unter das Standardintervall führt nicht zu einer Beschleunigung des Paketversands.
- Das Team selbst setzt sich nicht in Bewegung, besteigt nicht das Reittier und ändert den Geh-/Laufmodus nicht. Der Modus wird während der Fahrt ausgewählt; Der vom Server vorgegebene Geschwindigkeitsmodus und Flug werden vom Client ebenfalls berücksichtigt.
- Die Einstellung ist allgemein für die Bewegung dieses Clients: Sie kann durch manuelle Steuerung, Kartenroute und andere Skripte verwendet werden. Wenn Sie ihn vorübergehend ändern, behalten Sie den vorherigen Wert bei und stellen ihn nach dem Vorgang wieder her. Ändern Sie nicht gleichzeitig einen Modus aus mehreren Verfahren.
- Wende- und Abweichungsschritte unterscheiden sich von normalen Bewegungen. Serverbestätigungen, Kommunikationsverzögerungen und Hindernisse können die tatsächliche Zeit verlängern. Der Client sendet keine Reihe beschleunigter Schritte, um fehlende Frames nachzuholen.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-eigenständige-c-skripte"></a>
<a name="entry-api-uo-getwalkunmounttimer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-einfaches-beispiel"></a>
<a name="entry-api-uo-getwalkunmounttimer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetWalkUnmountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-1-überprüfen-sie-das-aktuelle-intervall--direktes-skript"></a>
<a name="entry-api-uo-getwalkunmounttimer-1-überprüfen-sie-das-aktuelle-intervall--direktes-skript"></a>
#### 1. Überprüfen Sie das aktuelle Intervall – direktes Skript

**Parameter und Ablauf:**

- UO.GetWalkUnmountTimer() wird ohne Argumente aufgerufen. delayMs – Gehintervall; andere Modi werden hier nicht gemessen.

```csharp
var delayMs = UO.GetWalkUnmountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-2-schätzen-sie-den-beitrag-von-verzögerungen-zu-einer-kurzen-route--szenariofunktion"></a>
<a name="entry-api-uo-getwalkunmounttimer-2-schätzen-sie-den-beitrag-von-verzögerungen-zu-einer-kurzen-route--szenariofunktion"></a>
#### 2. Schätzen Sie den Beitrag von Verzögerungen zu einer kurzen Route – Szenariofunktion

**Parameter und Ablauf:**

- steps=5 ist die Anzahl der auszuwertenden Schritte, kein Befehlsparameter. Die Multiplikation ergibt nur den Beitrag der konfigurierten Verzögerungen; Es handelt sich nicht um eine Zusage der Ankunftszeit oder eine Zeitüberschreitung der Route.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var steps = 5;
    var delayMs = UO.GetWalkUnmountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-3-entfernen-sie-die-zuvor-hinzugefügte-verlangsamung--skriptklasse"></a>
<a name="entry-api-uo-getwalkunmounttimer-3-entfernen-sie-die-zuvor-hinzugefügte-verlangsamung--skriptklasse"></a>
#### 3. Entfernen Sie die zuvor hinzugefügte Verlangsamung – Skriptklasse

**Parameter und Ablauf:**

- vorherige wird mit 400 ms verglichen. Das Standardintervall ist eingestellt, die anderen drei Modi sind gespeichert. Der Charakter weicht der Herausforderung selbst nicht aus.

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
        var previous = UO.GetWalkUnmountTimer();
        if (Truth(previous > 400))
        {
            UO.SetWalkUnmountTimer(400);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-implementierung-des-befehls"></a>
<a name="entry-api-uo-getwalkunmounttimer-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getwalkunmounttimer-uo-getwalkunmounttimer-uogetwalkunmounttimer--uogetwalkunmounttimer"></a>
<a name="entry-api-uo-getwalkunmounttimer-uogetwalkunmounttimer--uogetwalkunmounttimer"></a>
#### `UO.GetWalkUnmountTimer()` — `UO.GetWalkUnmountTimer()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-8#helper-8a6f53c3b388b9ba).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getwalkunmounttimer": return new InjectionValue(state.WalkUnmountTimer);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getwalkunmounttimer-uo-ismoving"></a>


<a name="entry-api-uo-getweaponabilities"></a>

[Українська](UO-Commands-17#entry-api-uo-getweaponabilities) · [Русский](RU-UO-Commands-17#entry-api-uo-getweaponabilities) · [English](EN-UO-Commands-13#entry-api-uo-getweaponabilities) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getweaponabilities) · [Français](FR-UO-Commands-15#entry-api-uo-getweaponabilities) · [Italiano](IT-UO-Commands-14#entry-api-uo-getweaponabilities) · [Español](ES-UO-Commands-14#entry-api-uo-getweaponabilities) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getweaponabilities) · [日本語](JA-UO-Commands-16#entry-api-uo-getweaponabilities) · [한국어](KO-UO-Commands-15#entry-api-uo-getweaponabilities)

<a name="entry-api-uo-getweaponabilities-uogetweaponabilities"></a>
## UO.GetWeaponAbilities

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getweaponabilities-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetWeaponAbilities();
```

Bridge liest Player.Abilities, wendet ((byte)Wert & 0x7F an) und speichert positive ID in der ursprünglichen Reihenfolge.

<a name="entry-api-uo-getweaponabilities-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-getweaponabilities-rückgabewert"></a>
### Rückgabewert

Array positiver int ID-Fähigkeiten der aktuellen Waffe. Das High-Flag 0x80 wird entfernt; Nullwerte sind ausgeschlossen. Ohne Player – ein leeres Array.

<a name="entry-api-uo-getweaponabilities-verhalten"></a>
### Verhalten

- Bridge liest Player.Abilities, wendet ((byte)Wert & 0x7F an) und speichert positive ID in der ursprünglichen Reihenfolge. Gibt das verfügbare ID zurück, nicht die Tatsache des aktiven Modus und nicht die Namen.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

<a name="entry-api-uo-getweaponabilities-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getweaponabilities-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetWeaponAbilities();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getweaponabilities-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Bridge liest Player.Abilities, wendet ((byte)Wert & 0x7F an) und speichert positive ID in der ursprünglichen Reihenfolge.

```csharp
var abilities = UO.GetWeaponAbilities();
UO.Print(UO.GetArrayLength(abilities));
```

<a name="entry-api-uo-getweaponabilities-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge liest Player.Abilities, wendet ((byte)Wert & 0x7F an) und speichert positive ID in der ursprünglichen Reihenfolge. Gibt das verfügbare ID zurück, nicht die Tatsache des aktiven Modus und nicht die Namen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.GetAbilityName(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getweaponabilities-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        var before = UO.GetWeaponAbilities();
        UO.Wait(500);
        var after = UO.GetWeaponAbilities();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getweaponabilities-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getweaponabilities-uogetweaponabilities--uogetweaponabilities"></a>
#### `UO.GetWeaponAbilities()` — `UO.GetWeaponAbilities()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWeaponAbilities`](DE-Runtime-Helpers-A#helper-a8c34f17abe1edec).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWeaponAbilities`](DE-Runtime-Helpers-F#helper-f5a53279216a0ff4): `bridge.GetWeaponAbilities()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWeaponAbilities() => new InjectionValue(

            (bridge.GetWeaponAbilities() ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getweight"></a>

[Українська](UO-Commands-17#entry-api-uo-getweight) · [Русский](RU-UO-Commands-17#entry-api-uo-getweight) · [English](EN-UO-Commands-13#entry-api-uo-getweight) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getweight) · [Français](FR-UO-Commands-15#entry-api-uo-getweight) · [Italiano](IT-UO-Commands-14#entry-api-uo-getweight) · [Español](ES-UO-Commands-14#entry-api-uo-getweight) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getweight) · [日本語](JA-UO-Commands-16#entry-api-uo-getweight) · [한국어](KO-UO-Commands-15#entry-api-uo-getweight)

<a name="entry-api-uo-getweight-uogetweight"></a>
## UO.GetWeight

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getweight-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetWeight();
```

Liest den Statuszähler deines Charakters: aktuelles Gewicht in Steinen.

<a name="entry-api-uo-getweight-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-getweight-rückgabewert"></a>
### Rückgabewert

int – aktuelles Gewicht in Steinen, 0..65535 im Client-Modell. 0 kann ein echter Wert, keine Daten oder ein fehlender/zerstörter Player sein. Dies ist eine Menge, nicht bool, ID oder type: 1 bedeutet eine Einheit, nicht Erfolg. Der Befehl iteriert nicht über Objekte und gibt kein Array zurück.

<a name="entry-api-uo-getweight-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.Weight, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- Weight liest das vom Server gemeldete Gesamtgewicht in Steinen. Welche Gewichte von Körper, Ausrüstung und beiliegenden Taschen in der Menge enthalten sind, ergibt sich aus den Regeln der Scherbe. Das Team geht nicht durch die Behälter, addiert die Gewichte der Artikel nicht und aktualisiert auch nicht die geschlossenen Beutel. Dies ist weder die Weight-Eigenschaft eines einzelnen Artikels noch die Anzahl der Artikel.
- CharacterStatus prüft vor der Aktualisierung den erforderlichen Text. Weight ist in seinem eigenen erweiterten Status verfügbar, Slots – ab type 3, Luck – ab type 4, Server WeightMax – ab type 5. Ein kompaktes/altes Paket ohne optionalen Zähler verlässt seinen vorherigen Cache. Der neue Spieler beginnt bei Null; Der Anruf beweist nicht den Erhalt eines neuen Status.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.

<a name="entry-api-uo-getweight-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getweight-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetWeight();
UO.Print("GetWeight: " + Convert.ToString(result));
```

<a name="entry-api-uo-getweight-1-gespeicherten-zähler-anzeigen--direktes-skript"></a>
#### 1. Gespeicherten Zähler anzeigen – direktes Skript

**Parameter und Ablauf:**

- value speichert einen Aufruf ohne Argumente für sein eigenes Zeichen; Convert.ToString formatiert die Zahl für das Protokoll, ohne ihre Bedeutung zu ändern.

```csharp
var value = UO.GetWeight();
UO.Print("Weight: " + Convert.ToString(value));
```

<a name="entry-api-uo-getweight-2-änderung-beobachten--skriptfunktion"></a>
#### 2. Änderung beobachten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait(500) trennt Vorher und Nachher um 500 Millisekunden. Die Differenz kann positiv, null oder negativ sein; Zwischenaktualisierungen und Charakteränderungen können übersprungen werden. Pause ist ein Beispiel.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetWeight();
    await Delay(500);
    var after = UO.GetWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getweight-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- CanCarry(extra) erhält zusätzliches Gewicht in Steinen; 10 ist ein Beispiel, nicht die Anzahl der Stapel. Lehnt negatives Extra, kein Spieler oder Maximum <= 0 ab, liest das aktuelle Gewicht und Limit und gibt dann bool zurück: true oder false durch Extra <= Maximum – aktuell. Durch Subtraktion wird ein aktueller + zusätzlicher Überlauf vermieden. Bei Überladung ist das Ergebnis false, auch für extra=0. Dies ist eine lokale Bewertung, keine Serverlösung; Lesevorgänge sind nicht atomar und die Nullgewichtung ist möglicherweise unbekannt.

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetWeight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getweight-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getweight-uogetweight--uogetweight"></a>
#### `UO.GetWeight()` — `UO.GetWeight()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Weight`](DE-Runtime-Helpers-C#helper-c7580d9a1421cf06).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Weight`](DE-Runtime-Helpers-B#helper-ba8d744b2c98ef05): `bridge.Weight`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Weight() => bridge.Weight;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getword"></a>

[Українська](UO-Commands-17#entry-api-uo-getword) · [Русский](RU-UO-Commands-18#entry-api-uo-getword) · [English](EN-UO-Commands-14#entry-api-uo-getword) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getword) · [Français](FR-UO-Commands-15#entry-api-uo-getword) · [Italiano](IT-UO-Commands-14#entry-api-uo-getword) · [Español](ES-UO-Commands-14#entry-api-uo-getword) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getword) · [日本語](JA-UO-Commands-16#entry-api-uo-getword) · [한국어](KO-UO-Commands-15#entry-api-uo-getword)

<a name="entry-api-uo-getword-uogetword"></a>
## UO.GetWord

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getword-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GetWord(object? value, object? wordIndex);
string UO.GetWord(object? value, object? wordIndex, object? delimiter);
```

Ruft ein einzelnes Wort oder Feld aus Text ab. Nützlich zum Parsen von Koordinaten, einer Prioritätenliste oder gespeicherten Skripteinstellungen.

<a name="entry-api-uo-getword-parameter"></a>
### Parameter

- `value` – Quellzeichenfolge. Die Funktion analysiert genau den übertragenen Text: Sie liest nicht selbstständig das Magazin, die Datei, das Gerät oder die Welt.
- `wordIndex` – Gesamtindex des Wortes aus 0: 0 ist das erste, 1 ist das zweite. Ein negativer Index und ein Index, der nicht kleiner als die Anzahl der Wörter ist, geben eine leere Zeichenfolge zurück.
- `delimiter` – Optionales Trennzeichen. Ohne es, mit „“ oder mit einem einzelnen Leerzeichen „ “ wird der Text durch alle Unicode-Leerzeichen, einschließlich Tabulatoren und Zeilenumbrüche, geteilt. Ein weiteres Trennzeichen ist die genaue Reihenfolge in ihrer Gesamtheit: „::“ bedeutet zwei Doppelpunkte hintereinander, nicht jeder Doppelpunkt. Leere Teile werden entsorgt; Nicht leere Teile werden nicht beschnitten.

<a name="entry-api-uo-getword-rückgabewert"></a>
### Rückgabewert

string – ausgewählter nicht leerer Teil oder „“, wenn kein Index vorhanden ist. Dies ist Text, nicht ID, type oder eine Zahl: Für eine Zahl kreuzen Sie IsNumeric separat an und konvertieren Sie den Wert.

<a name="entry-api-uo-getword-verhalten"></a>
### Verhalten

- Funktioniert lokal, ohne Pakete oder Spielaktionen. GetWord und UO.GetWord rufen denselben Handler auf; GetWordCount und UO.GetWordCount sind ebenfalls gleich. Bei jedem Aufruf wird der gesamte Text neu aufgeteilt. Speichern Sie in der Schleife die Menge im Voraus. Für große wiederholte Parsingvorgänge ist es besser, bereits analysierte Felder in einem Array zu speichern. Dies ist kein CSV-Parser: Anführungszeichen schützen keine Trennzeichen, leere Spalten gehen verloren.
- GetWord · GetWordCount · IsNumeric

<a name="entry-api-uo-getword-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getword-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetWord("red green blue", 1);
UO.Print("GetWord: " + Convert.ToString(result));
```

<a name="entry-api-uo-getword-1-uogetword--1--direktes-skript"></a>
#### 1. UO.GetWord – 1 – direktes Skript

**Parameter und Ablauf:**

- ReadX empfängt die Zeichenfolge „move 1445 1690“. Testet drei Wörter und den Namenszug; Index 1 wählt X aus. IsNumeric prüft den Text, Konvertieren. ToInt32 gibt 1445 zurück. Dies ist nur eine Aufschlüsselung des Setups; Der Charakter bewegt sich nicht. Wenn das Formular falsch ist, wird -1 zurückgegeben.
- ReadX erfordert außerdem das gesamte X im Bereich 0..65535 vor Convert.ToInt32; NaN, Unendlich und gebrochenes X werden abgelehnt. Y wird hier nicht getestet.

```csharp
return ReadX("move   1445 1690");

dynamic ReadX(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return -1;
    }
    if (Truth(UO.GetWord(text, 0) != "move"))
    {
        return -1;
    }
    var xText = UO.GetWord(text, 1);
    if (!(Truth(IsNumeric(xText))))
    {
        return -1;
    }
    var x = Convert.ToDouble(xText);
    if (Truth(Convert.ToString(x) == "NaN") || Truth(x < 0) || Truth(x > 65535))
    {
        return -1;
    }
    if (Truth(x != Math.Truncate(x)))
    {
        return -1;
    }
    return Convert.ToInt32(x);
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getword-2-uogetword--2--skriptfunktion"></a>
#### 2. UO.GetWord — 2 — Skriptfunktion

**Parameter und Ablauf:**

- PriorityAt erhält die Liste „mage||tank|archer|“ and index=1. Separator | verwirft leere Elemente, das Ergebnis ist also tank. Names are arbitrary; hier wird weder ClassMask registriert noch die Kleidung überprüft. Verwenden Sie beim Zählen und Auswählen dieselben Teilungsregeln.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return PriorityAt("mage||tank|archer|", 1);
    return null;
}

dynamic PriorityAt(dynamic names, dynamic index)
{
    return UO.GetWord(names, index, "|");
}
```

<a name="entry-api-uo-getword-3-uogetword--3--szenarioklasse"></a>
#### 3. UO.GetWord – 3 – Szenarioklasse

**Parameter und Ablauf:**

- ReadPlace teilt „Britain::Bank:west“ mit dem genauen Trennzeichen ::. Der Index 1 gibt Bank:west zurück und lässt den inneren einzelnen Doppelpunkt übrig. Wenn es nicht genau zwei nicht leere Teile gibt, gibt der Helfer „“ zurück. Freiräume um Teile herum bleiben erhalten.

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
        return ReadPlace("Britain::Bank:west");
        return null;
    }

    dynamic ReadPlace(dynamic text)
    {
        if (Truth(UO.GetWordCount(text, "::") != 2))
        {
            return "";
        }

        return UO.GetWord(text, 1, "::");
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getword-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getword-uogetwordvalue-wordindex--uogetwordstringinteger"></a>
#### `UO.GetWord(value, wordIndex)` — `UO.GetWord(String,Integer)`

**Parameter:** `value` (String), `wordIndex` (Integer)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApi.GetWord`](DE-Runtime-Helpers-6#helper-62767f59c1ed5eff).
- [`InjectionScript.Runtime.InjectionApi.GetWord`](DE-Runtime-Helpers-4#helper-43a601d890170d61): `GetWord(value,wordIndex," ")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex) => GetWord(value,wordIndex," ");
```

<a name="entry-api-uo-getword-uogetwordvalue-wordindex-delimiter--uogetwordstringintegerstring"></a>
#### `UO.GetWord(value, wordIndex, delimiter)` — `UO.GetWord(String,Integer,String)`

**Parameter:** `value` (String), `wordIndex` (Integer), `delimiter` (String)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApi.GetWord`](DE-Runtime-Helpers-4#helper-43a601d890170d61).
- [`InjectionScript.Runtime.InjectionApi.SplitWords`](DE-Runtime-Helpers-6#helper-64929a41121b2aea): `SplitWords(value,delimiter)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static string GetWord(string value,int wordIndex,string delimiter)
        {
            var words=SplitWords(value,delimiter);return wordIndex>=0&&wordIndex<words.Length?words[wordIndex]:string.Empty;
        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getwordcount"></a>

[Українська](UO-Commands-17#entry-api-uo-getwordcount) · [Русский](RU-UO-Commands-18#entry-api-uo-getwordcount) · [English](EN-UO-Commands-14#entry-api-uo-getwordcount) · [Deutsch](DE-UO-Commands-14#entry-api-uo-getwordcount) · [Français](FR-UO-Commands-15#entry-api-uo-getwordcount) · [Italiano](IT-UO-Commands-14#entry-api-uo-getwordcount) · [Español](ES-UO-Commands-14#entry-api-uo-getwordcount) · [繁體中文](ZH-TW-UO-Commands-13#entry-api-uo-getwordcount) · [日本語](JA-UO-Commands-16#entry-api-uo-getwordcount) · [한국어](KO-UO-Commands-15#entry-api-uo-getwordcount)

<a name="entry-api-uo-getwordcount-uogetwordcount"></a>
## UO.GetWordCount

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getwordcount-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetWordCount(object? value);
int UO.GetWordCount(object? value, object? delimiter);
```

Zählt nicht leere Textfelder. Ermöglicht Ihnen, die Anzahl der Koordinaten vor dem Parsen zu überprüfen und die Grenzen der Aufzählung der Liste zu bestimmen.

<a name="entry-api-uo-getwordcount-parameter"></a>
### Parameter

- `value` – Quellzeichenfolge. Die Funktion analysiert genau den übertragenen Text: Sie liest nicht selbstständig das Magazin, die Datei, das Gerät oder die Welt.
- `delimiter` – Optionales Trennzeichen. Ohne es, mit „“ oder mit einem einzelnen Leerzeichen „ “ wird der Text durch alle Unicode-Leerzeichen, einschließlich Tabulatoren und Zeilenumbrüche, geteilt. Ein weiteres Trennzeichen ist die genaue Reihenfolge in ihrer Gesamtheit: „::“ bedeutet zwei Doppelpunkte hintereinander, nicht jeder Doppelpunkt. Leere Teile werden entsorgt; Nicht leere Teile werden nicht beschnitten.

<a name="entry-api-uo-getwordcount-rückgabewert"></a>
### Rückgabewert

int – Anzahl der nicht leeren Teile. Eine leere Zeichenfolge und eine nur durch Trennzeichen getrennte Zeichenfolge ergeben 0. Dies ist ein Zähler, nicht bool: 2 ist ebenfalls ein gültiges Ergebnis; Überprüfen Sie die Anzahl > 0 oder die genaue Menge, die Sie benötigen.

<a name="entry-api-uo-getwordcount-verhalten"></a>
### Verhalten

- Funktioniert lokal, ohne Pakete oder Spielaktionen. GetWord und UO.GetWord rufen denselben Handler auf; GetWordCount und UO.GetWordCount sind ebenfalls gleich. Bei jedem Aufruf wird der gesamte Text neu aufgeteilt. Speichern Sie in der Schleife die Menge im Voraus. Für große wiederholte Parsingvorgänge ist es besser, bereits analysierte Felder in einem Array zu speichern. Dies ist kein CSV-Parser: Anführungszeichen schützen keine Trennzeichen, leere Spalten gehen verloren.
- GetWord · GetWordCount · IsNumeric

<a name="entry-api-uo-getwordcount-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getwordcount-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetWordCount("red green blue");
UO.Print("GetWordCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-getwordcount-1-uogetwordcount--1--direktes-skript"></a>
#### 1. UO.GetWordCount – 1 – direktes Skript

**Parameter und Ablauf:**

- HasPoint akzeptiert „1445 1690 0“. Erfordert jeweils genau drei Wörter und numerischen Text und gibt dann 1 zurück; andernfalls 0. Dabei handelt es sich lediglich um eine Prüfung der Form, nicht aber der Gültigkeit der Karte, der Koordinatengrenzen oder der Passierbarkeit. GetWordCount gibt hier 3 zurück und bool wird von unserem Helfer zurückgegeben.
- HasPoint lehnt zusätzlich NaN und Unendlichkeiten ab, die IsNumeric selbst akzeptieren kann. Gebrochene endliche Zahlen sind zulässig; Vor der Bewegung ist eine gesonderte Überprüfung der gesamten Spielkoordinaten erforderlich.

```csharp
return HasPoint("1445 1690 0");

dynamic HasPoint(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return 0;
    }
    var i = 0;
    while (Truth(i < 3))
    {
        if (!(Truth(IsNumeric(UO.GetWord(text, i)))))
        {
            return 0;
        }
        var value = Convert.ToString(Convert.ToDouble(UO.GetWord(text, i)));
        if (Truth(value == "NaN") || Truth(value == "Infinity") || Truth(value == "-Infinity"))
        {
            return 0;
        }
        i = i + 1;
    }
    return 1;
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getwordcount-2-uogetwordcount--2--skriptfunktion"></a>
#### 2. UO.GetWordCount — 2 — Skriptfunktion

**Parameter und Ablauf:**

- JoinPriorities erhält „mage||tank|archer|“. Zählt drei nicht leere Elemente einmal, durchläuft die Indizes 0..2 und gibt „Magier > Panzer > Bogenschütze“ zurück. Anfang, Ende und Wiederholung | Erstellen Sie keine separate Priorität.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return JoinPriorities("mage||tank|archer|");
    return null;
}

dynamic JoinPriorities(dynamic names)
{
    var count = UO.GetWordCount(names, "|");
    var i = 0;
    var result = "";
    while (Truth(i < count))
    {
        if (Truth(i > 0))
        {
            result = result + " > ";
        }

        result = result + UO.GetWord(names, i, "|");
        i = i + 1;
    }

    return result;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getwordcount-3-uogetwordcount--3--szenarioklasse"></a>
#### 3. UO.GetWordCount – 3 – Szenarioklasse

**Parameter und Ablauf:**

- CountPlaces erhält „Britain::Bank:west::“. Das ::-Trennzeichen ergibt zwei Felder, das abschließende leere Feld wird entfernt: Das Ergebnis ist 2. Single: Bank:west teilt den Text nicht auf. Dies ist keine Liste der Städte des Clients, sondern ein Beispiel für Ihr Setup-Format.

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
        return CountPlaces("Britain::Bank:west::");
        return null;
    }

    dynamic CountPlaces(dynamic text)
    {
        return UO.GetWordCount(text, "::");
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getwordcount-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getwordcount-uogetwordcountvalue--uogetwordcountstring"></a>
#### `UO.GetWordCount(value)` — `UO.GetWordCount(String)`

**Parameter:** `value` (String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApi.GetWordCount`](DE-Runtime-Helpers-8#helper-8114e5dcdc5389d5).
- [`InjectionScript.Runtime.InjectionApi.GetWordCount`](DE-Runtime-Helpers-F#helper-f9e5e3193e9db113): `GetWordCount(value," ")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static int GetWordCount(string value) => GetWordCount(value," ");
```

<a name="entry-api-uo-getwordcount-uogetwordcountvalue-delimiter--uogetwordcountstringstring"></a>
#### `UO.GetWordCount(value, delimiter)` — `UO.GetWordCount(String,String)`

**Parameter:** `value` (String), `delimiter` (String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApi.GetWordCount`](DE-Runtime-Helpers-F#helper-f9e5e3193e9db113).
- [`InjectionScript.Runtime.InjectionApi.SplitWords`](DE-Runtime-Helpers-6#helper-64929a41121b2aea): `SplitWords(value,delimiter)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private static int GetWordCount(string value,string delimiter) => SplitWords(value,delimiter).Length;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


