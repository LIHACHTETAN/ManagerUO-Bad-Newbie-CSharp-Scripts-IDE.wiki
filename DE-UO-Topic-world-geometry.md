[Українська](UO-Topic-world-geometry) · [Русский](RU-UO-Topic-world-geometry) · [English](EN-UO-Topic-world-geometry) · [Deutsch](DE-UO-Topic-world-geometry) · [Français](FR-UO-Topic-world-geometry) · [Italiano](IT-UO-Topic-world-geometry) · [Español](ES-UO-Topic-world-geometry) · [繁體中文](ZH-TW-UO-Topic-world-geometry) · [日本語](JA-UO-Topic-world-geometry) · [한국어](KO-UO-Topic-world-geometry)

# Welt & Geometrie

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Koordinaten, Entfernungen, Sichtlinie, Geländegängigkeit und Kartendaten. Das Abrufen einer Route wird separat in Bewegung beschrieben.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| X / Y / Z | [UO.GetX](DE-UO-Topic-world-geometry#uogetx) · [UO.GetY](DE-UO-Topic-world-geometry#uogety) · [UO.GetZ](DE-UO-Topic-world-geometry-Part-2#uogetz) |
| Distance | [UO.GetDistance](DE-UO-Topic-world-geometry#uogetdistance-1) · [UO.Dist](DE-UO-Topic-world-geometry#uodist) |
| LOS | [UO.CheckLOS](DE-UO-Topic-world-geometry#uochecklos) · [UO.LOSOptions](DE-UO-Topic-world-geometry-Part-2#uolosoptions) |
| World Number | [UO.WorldNum](DE-UO-Topic-world-geometry-Part-2#uoworldnum) |
| World Cells | [UO.GetWorldCell](DE-UO-Topic-world-geometry#uogetworldcell) · [UO.GetWorldTilesArray](DE-UO-Topic-world-geometry#uogetworldtilesarray) |
| Passability | [UO.IsWorldCellPassable](DE-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [UO.GetNextStepZ](DE-UO-Topic-world-geometry#uogetnextstepz) |
| Surface Z | [UO.GetSurfaceZ](DE-UO-Topic-world-geometry#uogetsurfacez) |
| Map Cells | [UO.GetMapCell](DE-UO-Topic-world-geometry#uogetmapcell) |
| Land Tiles | [UO.GetLandTileAt](DE-UO-Topic-world-geometry#uogetlandtileat) · [UO.GetLandTileData](DE-UO-Topic-world-geometry#uogetlandtiledata) · [UO.GetLandTilesArray](DE-UO-Topic-world-geometry#uogetlandtilesarray) · [UO.GetLandTilesArrayEx](DE-UO-Topic-world-geometry#uogetlandtilesarrayex) |
| Static Tiles | [UO.GetStaticTileAt](DE-UO-Topic-world-geometry#uogetstatictileat) · [UO.GetStaticTileData](DE-UO-Topic-world-geometry#uogetstatictiledata) · [UO.GetStaticTiles](DE-UO-Topic-world-geometry#uogetstatictiles) · [UO.GetStaticTilesArray](DE-UO-Topic-world-geometry#uogetstatictilesarray) · [UO.GetStaticTilesArrayEx](DE-UO-Topic-world-geometry#uogetstatictilesarrayex) |
| Tile Flags | [UO.GetTileFlags](DE-UO-Topic-world-geometry#uogettileflags) · [UO.ConvertIntegerToFlags](DE-UO-Topic-world-geometry#uoconvertintegertoflags) |
| Tile Height | [UO.GetTileHeight](DE-UO-Topic-world-geometry#uogettileheight) |
| Tile Layer | [UO.GetTileLayer](DE-UO-Topic-world-geometry#uogettilelayer) |
| Tile Name | [UO.GetTileName](DE-UO-Topic-world-geometry#uogettilename) |
| Water Tiles | [UO.IsWaterTile](DE-UO-Topic-world-geometry-Part-2#uoiswatertile) |
| Tree Tiles | [UO.IsTreeTile](DE-UO-Topic-world-geometry-Part-2#uoistreetile) |
| Mine Tiles | [UO.IsMineTile](DE-UO-Topic-world-geometry-Part-2#uoisminetile) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### X / Y / Z

[UO.X](DE-UO-Topic-world-geometry-Part-2#uox) · [UO.Y](DE-UO-Topic-world-geometry-Part-2#uoy) · [UO.Z](DE-UO-Topic-world-geometry-Part-2#uoz) · [UO.GetX](DE-UO-Topic-world-geometry#uogetx) · [UO.GetY](DE-UO-Topic-world-geometry#uogety) · [UO.GetZ](DE-UO-Topic-world-geometry-Part-2#uogetz)

### Distanz

[UO.Dist](DE-UO-Topic-world-geometry#uodist) · [UO.GetDistance](DE-UO-Topic-world-geometry#uogetdistance-1)

### LOS

[UO.CheckLOS](DE-UO-Topic-world-geometry#uochecklos) · [UO.LOSOptions](DE-UO-Topic-world-geometry-Part-2#uolosoptions)

### Weltnummer

[UO.WorldNum](DE-UO-Topic-world-geometry-Part-2#uoworldnum) · [UO.GetWorldNum](DE-UO-Topic-world-geometry#uogetworldnum)

### Weltzellen / Passierbarkeit

[UO.GetWorldCell](DE-UO-Topic-world-geometry#uogetworldcell) · [UO.GetMapCell](DE-UO-Topic-world-geometry#uogetmapcell) · [UO.IsWorldCellPassable](DE-UO-Topic-world-geometry-Part-2#uoisworldcellpassable) · [UO.GetSurfaceZ](DE-UO-Topic-world-geometry#uogetsurfacez) · [UO.GetNextStepZ](DE-UO-Topic-world-geometry#uogetnextstepz) · [UO.GetWorldTilesArray](DE-UO-Topic-world-geometry#uogetworldtilesarray)

### Landplättchen

[UO.GetLandscapeTile](DE-UO-Topic-world-geometry#uogetlandscapetile) · [UO.GetLandTileAt](DE-UO-Topic-world-geometry#uogetlandtileat) · [UO.GetLandTileData](DE-UO-Topic-world-geometry#uogetlandtiledata) · [UO.GetLandTilesArray](DE-UO-Topic-world-geometry#uogetlandtilesarray) · [UO.GetLandTilesArrayEx](DE-UO-Topic-world-geometry#uogetlandtilesarrayex)

### Statische Kacheln

[UO.GetStaticArt](DE-UO-Topic-world-geometry#uogetstaticart) · [UO.GetStaticTileAt](DE-UO-Topic-world-geometry#uogetstatictileat) · [UO.GetStaticTileData](DE-UO-Topic-world-geometry#uogetstatictiledata) · [UO.GetStaticTiles](DE-UO-Topic-world-geometry#uogetstatictiles) · [UO.GetStaticTilesArray](DE-UO-Topic-world-geometry#uogetstatictilesarray) · [UO.GetStaticTilesArrayEx](DE-UO-Topic-world-geometry#uogetstatictilesarrayex) · [UO.ReadStaticsXY](DE-UO-Topic-world-geometry-Part-2#uoreadstaticsxy) · [UO.PrivateGetTile](DE-UO-Topic-world-geometry-Part-2#uoprivategettile) · [UO.GetTileXYM](DE-UO-Topic-world-geometry#uogettilexym) · [UO.GetLayerCount](DE-UO-Topic-world-geometry#uogetlayercount)

### Kacheleigenschaften

[UO.GetTileFlags](DE-UO-Topic-world-geometry#uogettileflags) · [UO.GetTileHeight](DE-UO-Topic-world-geometry#uogettileheight) · [UO.GetTileLayer](DE-UO-Topic-world-geometry#uogettilelayer) · [UO.GetTileName](DE-UO-Topic-world-geometry#uogettilename) · [UO.IsWaterTile](DE-UO-Topic-world-geometry-Part-2#uoiswatertile) · [UO.IsTreeTile](DE-UO-Topic-world-geometry-Part-2#uoistreetile) · [UO.IsMineTile](DE-UO-Topic-world-geometry-Part-2#uoisminetile) · [UO.ConvertIntegerToFlags](DE-UO-Topic-world-geometry#uoconvertintegertoflags)

### Client-Statik

[UO.AddUserStatic](DE-UO-Topic-world-geometry#uoadduserstatic) · [UO.ClearUserStatics](DE-UO-Topic-world-geometry#uoclearuserstatics) · [UO.GetUserStatic](DE-UO-Topic-world-geometry#uogetuserstatic) · [UO.GetUserStatics](DE-UO-Topic-world-geometry#uogetuserstatics) · [UO.RemoveUserStatic](DE-UO-Topic-world-geometry-Part-2#uoremoveuserstatic) · [UO.UserStaticExists](DE-UO-Topic-world-geometry-Part-2#uouserstaticexists)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.GetDistance

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-world-geometry#uogetdistance-1)

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.IsWorldCellPassable

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-world-geometry-Part-2#uoisworldcellpassable)

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Referenzteile

[1](DE-UO-Topic-world-geometry) · [2](DE-UO-Topic-world-geometry-Part-2)

## Vollständige Befehlsreferenz

---

<a name="uo-adduserstatic"></a>
## UO.AddUserStatic

[Українська](UO-Topic-world-geometry#uoadduserstatic) · [Русский](RU-UO-Topic-world-geometry#uoadduserstatic) · [English](EN-UO-Topic-world-geometry#uoadduserstatic) · [Deutsch](DE-UO-Topic-world-geometry#uoadduserstatic) · [Français](FR-UO-Topic-world-geometry#uoadduserstatic) · [Italiano](IT-UO-Topic-world-geometry#uoadduserstatic) · [Español](ES-UO-Topic-world-geometry#uoadduserstatic) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uoadduserstatic) · [日本語](JA-UO-Topic-world-geometry#uoadduserstatic) · [한국어](KO-UO-Topic-world-geometry#uoadduserstatic)

<a name="uo-adduserstatic-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.AddUserStatic(object? staticItem, object? worldNum);
int UO.AddUserStatic(object? graphic, object? x, object? y, object? z, object? hue, object? map);
```

Fügt einen benutzerdefinierten statischen Eintrag zum lokalen Skriptstatus hinzu. Numerisch graphic wird für die lokale Hindernisprüfung durch den Pathfinder verwendet; Das Objekt wird nicht auf dem Server erstellt. Ein Aufruf mit zwei Argumenten und nicht nummeriertem Text behält alte Werte bei und fügt dem Pathfinder keine statische Aufladung hinzu.

<a name="uo-adduserstatic-parameter"></a>
### Parameter

- `staticItem` – numerischer graphic oder alter Textwert.
- `worldNum` – Index der Karte für die Aufzeichnung oder lokale Statik.
- `graphic` - ID Statik von `0` bis `65535`.
- `z` – Höhe. Beim Hinzufügen zum Pathfinder ist der Wert auf den mit byte gekennzeichneten Bereich begrenzt.
- `hue` - hue; wenn hinzugefügt, begrenzt auf den Bereich von `0` bis `65535`.
- `map` – Kartenindex; Für die Managerverarbeitung ist der Bereich auf `0`–`255` begrenzt.
- `x` – Benutzerdefinierte Statistiken für World X; int. Der Manager akzeptiert Koordinaten innerhalb der aktuell geladenen Karte.
- `y` – Benutzerdefinierte Statistiken für World Y; int. Der Manager akzeptiert Koordinaten innerhalb der aktuell geladenen Karte.

<a name="uo-adduserstatic-rückgabewert"></a>
### Rückgabewert

Positives ID des erstellten Eintrags. Für die Sechs-Parameter-Form führen negative `graphic`, `x`, `y` oder `map` sowie `graphic` über `65535` zu `-1`. ID kann an `UO.UserStaticExists`, `UO.RemoveUserStatic` übergeben oder zum Überprüfen/Löschen eines Legacy-Datensatzes verwendet werden. Das zurückgegebene ID allein bestätigt nicht, dass die statische Aufladung sichtbar ist oder auf dem Server angewendet wird.

<a name="uo-adduserstatic-verhalten"></a>
### Verhalten

- - `UO.AddUserStatic('tree', 0)` – da `tree` keine Zahl ist, speichert ein Paar Originalwerte als Legacy-Datensatz im Laufzeitstatus; Pathfinder verwendet es nicht.
- Ein Zwei-Parameter-Aufruf mit dem numerischen graphic fügt die Statik dieses graphic zu den aktuellen Koordinaten des Zeichens hinzu, wobei `z` und hue des Zeichens `0` sind.
- Der Sechs-Parameter-Aufruf fügt eine Statik mit dem angegebenen graphic, den Koordinaten, der Höhe, hue und der Karte hinzu. Pathfinding berücksichtigt dies nur auf der aktiven Karte und gemäß den graphic-Flags in den Client-Kacheldaten.

Diese Einträge sind lokal für den Skript-Client: Sie erstellen kein Spielobjekt, stellen keine Netzwerkanfrage und ändern keine Shard-Daten.

<a name="uo-adduserstatic-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-adduserstatic-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-adduserstatic-1-speichern-sie-das-paar-als-legacy-daten-text-staticitem-stellt-kein-hindernis-für-den-pfadfinder-dar---direktes-drehbuch"></a>
#### 1. Speichern Sie das Paar als Legacy-Daten. Text StaticItem stellt kein Hindernis für den Pfadfinder dar. - direktes Drehbuch

**Parameter und Ablauf:**

- Speichern Sie das Paar als Legacy-Daten. Text StaticItem stellt kein Hindernis für den Pfadfinder dar.

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

<a name="uo-adduserstatic-2-der-numerische-wert-graphic-wird-zur-position-des-zeichens-auf-der-aktuellen-karte-hinzugefügt---skriptfunktion"></a>
#### 2. Der numerische Wert graphic wird zur Position des Zeichens auf der aktuellen Karte hinzugefügt. - Skriptfunktion

**Parameter und Ablauf:**

- Der numerische Wert graphic wird zur Position des Zeichens auf der aktuellen Karte hinzugefügt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

<a name="uo-adduserstatic-3-fügen-sie-der-angegebenen-position-und-der-angegebenen-karte-explizit-lokales-statisches-graphic-hinzu---skriptklasse"></a>
#### 3. Fügen Sie der angegebenen Position und der angegebenen Karte explizit lokales statisches graphic hinzu. - Skriptklasse

**Parameter und Ablauf:**

- Fügen Sie der angegebenen Position und der angegebenen Karte explizit lokales statisches graphic hinzu.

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-adduserstatic-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-adduserstatic-uoadduserstaticstaticitem-worldnum--uoadduserstaticanyany"></a>
#### `UO.AddUserStatic(staticItem, worldNum)` — `UO.AddUserStatic(Any,Any)`

**Parameter:** `staticItem` (Any), `worldNum` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1, bridge.WorldNumber)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](DE-Runtime-Helpers-F#injectionscriptruntimenumberconversionstrystr2int): `NumberConversions.TryStr2Int(arguments[0].String, out graphic)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](DE-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoadduserstatic): `AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), 0, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "adduserstatic":

                {

                    int map = Arg(1, bridge.WorldNumber);

                    if (arguments[0].Kind != InjectionValueKind.Array)

                    {

                        int graphic = 0;

                        if (arguments[0].Kind == InjectionValueKind.String &&

                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))

                        {

                            int legacyId = state.NextUserStaticId++;

                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);

                            return new InjectionValue(legacyId);

                        }

                        graphic = arguments[0].Kind == InjectionValueKind.String

                            ? graphic

                            : NumberConversions.ToInt(arguments[0]);

                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),

                            bridge.GetZ(bridge.Self), 0, map));

                    }

                    if (arguments[0].Array.Length < 4)

                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");

                    InjectionValue[] item = arguments[0].Array;

                    return new InjectionValue(AddUserStatic(

                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),

                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));

                }
```

<a name="uo-adduserstatic-uoadduserstaticgraphic-x-y-z-hue-map--uoadduserstaticanyanyanyanyanyany"></a>
#### `UO.AddUserStatic(graphic, x, y, z, hue, map)` — `UO.AddUserStatic(Any,Any,Any,Any,Any,Any)`

**Parameter:** `graphic` (Any), `x` (Any), `y` (Any), `z` (Any), `hue` (Any), `map` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [AddUserStatic]`](DE-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoregister-adduserstatic).
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](DE-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoadduserstatic): `AddUserStatic( NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(values[0])`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(AddUserStatic(

                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),

                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-checklos"></a>
## UO.CheckLOS

[Українська](UO-Topic-world-geometry#uochecklos) · [Русский](RU-UO-Topic-world-geometry#uochecklos) · [English](EN-UO-Topic-world-geometry#uochecklos) · [Deutsch](DE-UO-Topic-world-geometry#uochecklos) · [Français](FR-UO-Topic-world-geometry#uochecklos) · [Italiano](IT-UO-Topic-world-geometry#uochecklos) · [Español](ES-UO-Topic-world-geometry#uochecklos) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uochecklos) · [日本語](JA-UO-Topic-world-geometry#uochecklos) · [한국어](KO-UO-Topic-world-geometry#uochecklos)

<a name="uo-checklos-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.CheckLOS(object? xfrom, object? yfrom, object? zfrom, object? xto, object? yto, object? zto, object? worldNum);
```

Überprüft die lokale Passierbarkeit einer Linie zwischen zwei Kartenpunkten über CheckPortableLineOfSight.

<a name="uo-checklos-parameter"></a>
### Parameter

- `xfrom` – Quelle X: 0..65535.
- `yfrom` – Quelle Y: 0..65535.
- `zfrom` – Anfangs-Z, int.
- `xto` - Ende X: 0..65535.
- `yto` - Ende Y: 0..65535.
- `zto` – Finales Z, int.
- `worldNum` — 0..255. Ein Balken mit einer Länge ungleich Null liest nur die aktuell geladene _world.Map/World.Map: via CheckWorldStep benötigt WorldNum == _world.MapIndex und Live Player.Pathfinder. Eine andere Facette ist nicht geladen oder angefordert; Es gibt keine Karte/Charakter/Pfadfinder oder der Schritt ist nicht verfügbar - 0. Durch das Ausschließen von identischem X/Y wird der gesamte Zellzyklus übersprungen: mit X/Y in 0..65535, WorldNum V 0..255 und abs(Zvon-Zto)<=20 kehrt zurück 1 auch ohne geladene Karte oder mit einer anderen Kartennummer. Dies ist kein Beweis für die Geometrie oder Erreichbarkeit. Das Ergebnis ist lokal, keine Lösung LOS Server.

<a name="uo-checklos-rückgabewert"></a>
### Rückgabewert

int 1 – der lokale Strahl hat X/Y erreicht und die endgültige Höhe weicht von Zto um nicht mehr als 20 ab; 0 – ungültige Koordinaten, Hindernisse oder Prüfgrenze.

<a name="uo-checklos-verhalten"></a>
### Verhalten

- Der Strahl bewegt sich nach dem Bresenham-Algorithmus mit maximal 4096 Schritten. In jeder Zelle werden BadLocations, CheckWorldStep und die zurückgegebene Höhe berücksichtigt.
- Bei LosOptions != 0 wird zusätzlich CheckLosCell verwendet; Bit 0x100 prüft beide Seitenquadrate der Diagonale. Die lokale Geometrieprüfung validiert keine serverspezifischen LOS-Regeln und verschiebt nichts.
- Minor byte (Wert & 0xFF) wählt Algorithmus 1..4; andere Werte des Moll-byte in CheckLosCell verwenden den 3-Algorithmus. Die Algorithmen 1/2 blockieren Mauer und unpassierbar, 3 zusätzlich NoShoot und 4 aktiviert NoShoot nur mit 0x200 und erlaubt Fensterhindernisse nur mit 0x400. Bit 0x100 überprüft zusätzlich beide Seitenzellen jedes diagonalen Strahlschritts für jeden ausgewählten Algorithmus. value=0 deaktiviert die zusätzlichen CheckLosCell/Diagonalprüfungen, BadLocations und CheckWorldStep bleiben jedoch bestehen. Zum Beispiel wählt 4+0x100+0x200+0x400 Benutzerdefiniert mit drei Flags aus; Setter behält den ursprünglichen int bei, nicht den normalisierten Algorithmus.
- Ein Balken mit einer Länge ungleich Null liest nur die aktuell geladene _world.Map/World.Map: via CheckWorldStep benötigt WorldNum == _world.MapIndex und Live Player.Pathfinder. Eine andere Facette ist nicht geladen oder angefordert; Es gibt keine Karte/Charakter/Pfadfinder oder der Schritt ist nicht verfügbar - 0. Durch das Ausschließen von identischem X/Y wird der gesamte Zellzyklus übersprungen: mit X/Y in 0..65535, WorldNum V 0..255 und abs(Zvon-Zto)<=20 kehrt zurück 1 auch ohne geladene Karte oder mit einer anderen Kartennummer. Dies ist kein Beweis für die Geometrie oder Erreichbarkeit. Das Ergebnis ist lokal, keine Lösung LOS Server.
- CheckLosCell umgeht das geladene Land/Static/Multi/Item einer Zelle. Unpassierbare Landblöcke mit abs(rayZ-land.Z)<=20. Die Static/Multi/Item-Flags sind nur im Bereich Tile.Z-2 . gültig. Tile.Z+max(1,Height)+2; Das zulässige benutzerdefinierte Fenster wird übersprungen, bis „Wand/Unpassierbar/NoShoot“ aktiviert ist. X/Y-Strahl verwendet Bresenham, maximale 4096 Schritte; Z wird von Flächen CheckWorldStep genommen, nicht auf Zto interpoliert, die endgültige Höhentoleranz beträgt 20.

<a name="uo-checklos-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-checklos-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.CheckLOS(UO.X(), UO.Y(), UO.Z(), UO.X() + 1, UO.Y(), UO.Z(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-checklos-1-zeile-in-der-aktuellen-zelle--direktes-skript"></a>
#### 1. Zeile in der aktuellen Zelle – direktes Skript

**Parameter und Ablauf:**

- Identische Punkte verlaufen innerhalb akzeptabler X/Y/Karte.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum());
UO.Print(Convert.ToString(visible));
```

<a name="uo-checklos-2-angrenzende-zelle-prüfen--skriptfunktion"></a>
#### 2. Angrenzende Zelle prüfen – Skriptfunktion

**Parameter und Ablauf:**

- Die Höhe und Durchlässigkeit der Nachbarzelle werden aus der lokalen Karte abgelesen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var clear = UO.CheckLOS(x, y, z, x + 1, y, z, UO.WorldNum());
    UO.Print(Convert.ToString(clear));
    return null;
}
```

<a name="uo-checklos-3-ungültige-koordinate--skriptklasse"></a>
#### 3. Ungültige Koordinate – Skriptklasse

**Parameter und Ablauf:**

- Ein negatives X wird mit dem Ergebnis 0 abgelehnt, ohne die Karte zu durchlaufen.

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
        var clear = UO.CheckLOS(-1, 0, 0, 0, 0, 0, 0);
        UO.Print(Convert.ToString(clear));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-checklos-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-checklos-uochecklosxfrom-yfrom-zfrom-xto-yto-zto-worldnum--uochecklosanyanyanyanyanyanyany"></a>
#### `UO.CheckLOS(xfrom, yfrom, zfrom, xto, yto, zto, worldNum)` — `UO.CheckLOS(Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `xfrom` (Any), `yfrom` (Any), `zfrom` (Any), `xto` (Any), `yto` (Any), `zto` (Any), `worldNum` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-1).
- [`InjectionScript.Runtime.InjectionApiUO.CheckPortableLineOfSight`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuocheckportablelineofsight): `CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "checklos": return new InjectionValue(CheckPortableLineOfSight(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6)) ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearuserstatics"></a>
## UO.ClearUserStatics

[Українська](UO-Topic-world-geometry#uoclearuserstatics) · [Русский](RU-UO-Topic-world-geometry#uoclearuserstatics) · [English](EN-UO-Topic-world-geometry#uoclearuserstatics) · [Deutsch](DE-UO-Topic-world-geometry#uoclearuserstatics) · [Français](FR-UO-Topic-world-geometry#uoclearuserstatics) · [Italiano](IT-UO-Topic-world-geometry#uoclearuserstatics) · [Español](ES-UO-Topic-world-geometry#uoclearuserstatics) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uoclearuserstatics) · [日本語](JA-UO-Topic-world-geometry#uoclearuserstatics) · [한국어](KO-UO-Topic-world-geometry#uoclearuserstatics)

<a name="uo-clearuserstatics-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClearUserStatics();
```

Entfernt alle statischen Benutzerlaufzeiteinträge und lokalen statischen Managerobjekte.

<a name="uo-clearuserstatics-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-clearuserstatics-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-clearuserstatics-verhalten"></a>
### Verhalten

- State.UserStatics und Managerobjekte werden gelöscht. Hochgeladene Kartendateien und echte Serverelemente werden nicht gelöscht.

<a name="uo-clearuserstatics-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clearuserstatics-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClearUserStatics");
UO.ClearUserStatics();
```

<a name="uo-clearuserstatics-1-status-löschen--direktes-skript"></a>
#### 1. Status löschen – direktes Skript

**Parameter und Ablauf:**

- Entfernt alle statischen Benutzerlaufzeiteinträge und lokalen statischen Managerobjekte.

```csharp
UO.ClearUserStatics();
```

<a name="uo-clearuserstatics-2-nach-dem-setup-löschen--skriptfunktion"></a>
#### 2. Nach dem Setup löschen – Skriptfunktion

**Parameter und Ablauf:**

- Fügen Sie der aktuellen Zelle eine lokale Statik hinzu und entfernen Sie dann alle benutzerdefinierten Statiken.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var localStatic = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.WorldNum());
    UO.ClearUserStatics();
    return null;
}
```

<a name="uo-clearuserstatics-3-re-purge--skriptklasse"></a>
#### 3. Re-Purge – Skriptklasse

**Parameter und Ablauf:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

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
        UO.ClearUserStatics();
        UO.ClearUserStatics();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearuserstatics-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-clearuserstatics-uoclearuserstatics--uoclearuserstatics"></a>
#### `UO.ClearUserStatics()` — `UO.ClearUserStatics()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearUserStatics`](DE-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgeclearuserstatics): `bridge.ClearUserStatics()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-convertintegertoflags"></a>
## UO.ConvertIntegerToFlags

[Українська](UO-Topic-world-geometry#uoconvertintegertoflags) · [Русский](RU-UO-Topic-world-geometry#uoconvertintegertoflags) · [English](EN-UO-Topic-world-geometry#uoconvertintegertoflags) · [Deutsch](DE-UO-Topic-world-geometry#uoconvertintegertoflags) · [Français](FR-UO-Topic-world-geometry#uoconvertintegertoflags) · [Italiano](IT-UO-Topic-world-geometry#uoconvertintegertoflags) · [Español](ES-UO-Topic-world-geometry#uoconvertintegertoflags) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uoconvertintegertoflags) · [日本語](JA-UO-Topic-world-geometry#uoconvertintegertoflags) · [한국어](KO-UO-Topic-world-geometry#uoconvertintegertoflags)

<a name="uo-convertintegertoflags-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ConvertIntegerToFlags(object? group, object? value);
```

Analysiert eine numerische Maske von Kachelflags in ein Array von Aufzählungsnamen TileFlag.

<a name="uo-convertintegertoflags-parameter"></a>
### Parameter

- `group` – int: nur 1 oder 2 ermöglichen die Konvertierung; Jeder andere Wert führt zu einem leeren Array.
- `value` – Eine Maske, die Arg in ein vorzeichenbehaftetes 32-Bit int umwandelt, dann führt die Brücke zu ulong. Für Flags mit hohem 64-Bit behält diese Form nicht die vollständige Maske bei.

<a name="uo-convertintegertoflags-rückgabewert"></a>
### Rückgabewert

Array von Zeichenfolgen mit dem Namen ungleich Null TileFlag, deren Bits vollständig in der Maske vorhanden sind. Die Maske 0 erzeugt ein leeres Array.

<a name="uo-convertintegertoflags-verhalten"></a>
### Verhalten

- Die Gruppen 1 und 2 verwenden dieselbe Enum.GetValues<TileFlag> und nicht unterschiedliche Verzeichnisse. Dies ist eine lokale Maskentransformation; Kacheldaten werden nicht angefordert.
- Die API-Registrierung verwendet object?, aber der Arg(1)-Dispatcher sendet int. Das negative int-Zeichen wird erweitert, wenn es in ulong umgewandelt wird. GetTileFlags gibt außerdem nur die niedrigen 32-Bits mit Vorzeichen zurück. int: Dieses kompatible Paar stellt nicht den vollständigen 64-Bit-Kacheldatenvertrag bereit.

<a name="uo-convertintegertoflags-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-convertintegertoflags-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ConvertIntegerToFlags(1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-convertintegertoflags-1-nullmaske--direktes-skript"></a>
#### 1. Nullmaske – direktes Skript

**Parameter und Ablauf:**

- In der Maske 0 ist kein Flag ungleich Null vorhanden.

```csharp
var flags = UO.ConvertIntegerToFlags(1,0);
UO.Print(Convert.ToString(ArrayLength(flags)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-convertintegertoflags-2-low-bit-maske--skriptfunktion"></a>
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

<a name="uo-convertintegertoflags-3-ungültige-gruppe--skriptklasse"></a>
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
<a name="uo-convertintegertoflags-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-convertintegertoflags-uoconvertintegertoflagsgroup-value--uoconvertintegertoflagsanyany"></a>
#### `UO.ConvertIntegerToFlags(group, value)` — `UO.ConvertIntegerToFlags(Any,Any)`

**Parameter:** `group` (Any), `value` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ConvertTileFlags`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeconverttileflags): `bridge.ConvertTileFlags(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "convertintegertoflags":

                    return new InjectionValue(bridge.ConvertTileFlags(Arg(0), Arg(1))

                        .Select(flag => new InjectionValue(flag)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dist"></a>
## UO.Dist

[Українська](UO-Topic-world-geometry#uodist) · [Русский](RU-UO-Topic-world-geometry#uodist) · [English](EN-UO-Topic-world-geometry#uodist) · [Deutsch](DE-UO-Topic-world-geometry#uodist) · [Français](FR-UO-Topic-world-geometry#uodist) · [Italiano](IT-UO-Topic-world-geometry#uodist) · [Español](ES-UO-Topic-world-geometry#uodist) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uodist) · [日本語](JA-UO-Topic-world-geometry#uodist) · [한국어](KO-UO-Topic-world-geometry#uodist)

<a name="uo-dist-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Dist(object? xfrom, object? yfrom, object? xto, object? yto);
```

Berechnet den Abstand in Zellen zwischen zwei Weltpunkten: der größte der absoluten Unterschiede zwischen X und Y.

<a name="uo-dist-parameter"></a>
### Parameter

- `xfrom` — X-Koordinate des Startpunkts.
- `yfrom` — Y-Koordinate des Startpunkts.
- `xto` – X-Koordinate des Ziels.
- `yto` – Y-Koordinate des Ziels.

<a name="uo-dist-rückgabewert"></a>
### Rückgabewert

int – Abstand in Zellen, nicht negativ für gültige Koordinaten. 0 bedeutet dasselbe XY, 1 – eine Zelle. Dies ist eine Menge, kein Zeichen für Erfolg. Ein separater Vergleichsabstand <= 2 gibt bool true oder false zurück; der Abstand selbst bleibt int.

<a name="uo-dist-verhalten"></a>
### Verhalten

- Nur Koordinaten berechnen: keine Stapel, kein Warten, kein Laden der Karte, keine Hindernisprüfung, kein Z, keine Weltkarte. Das Team sucht nicht nach einer passierbaren Route und übernimmt keine Garantie für das Erreichen des Ziels. Die Punkte müssen zum selben Koordinatensystem gehören; Das Vermeiden von Hindernissen kann den Weg verlängern.
- Alle vier Parameter werden benötigt. Senden Sie Weltkoordinaten int im dokumentierten Bereich 0..65535. object? in der Signatur weist auf einen Universaladapter hin, nicht auf den ID des Artikels. Diese Befehle haben keine Standardwerte, keine Koordinaten innerhalb der Truhe, kein fünftes Z und keine Überladung mit einem Objekt.
- Formel: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Wenn Sie die Punkte neu anordnen, ist das Ergebnis dasselbe. Dabei handelt es sich nicht um die euklidische Distanz, nicht um die Summe der Differenzen und nicht um die Anzahl der Schritte beim Umgehen eines Hindernisses.

<a name="uo-dist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-dist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Dist(100, 100, 103, 104);
UO.Print("Dist: " + Convert.ToString(result));
```

<a name="uo-dist-1-direkte-berechnung--direktes-skript"></a>
#### 1. Direkte Berechnung – direktes Skript

**Parameter und Ablauf:**

- Von (100,100) bis (103,104): Die absoluten Unterschiede betragen 3 und 4, mit einem Maximum von 4. Main gibt int 4 zurück.
- int – Abstand in Zellen, nicht negativ für gültige Koordinaten. 0 bedeutet dasselbe XY, 1 – eine Zelle. Dies ist eine Menge, kein Zeichen für Erfolg. Ein separater Vergleichsabstand <= 2 gibt bool true oder false zurück; der Abstand selbst bleibt int.
- Formel: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Wenn Sie die Punkte neu anordnen, ist das Ergebnis dasselbe. Dabei handelt es sich nicht um die euklidische Distanz, nicht um die Summe der Differenzen und nicht um die Anzahl der Schritte beim Umgehen eines Hindernisses.

```csharp
return UO.Dist(100,100,103,104);
```

<a name="uo-dist-2-die-korrekte-überprüfung-des-ergebnisses-ist-eine-funktion-des-skripts"></a>
#### 2. Die korrekte Überprüfung des Ergebnisses ist eine Funktion des Skripts

**Parameter und Ablauf:**

- Von (100,100) bis (101,99) beträgt der Abstand 1. Ein separater Vergleich der Distanz<=2 ergibt true=1. Main gibt „1:1“ zurück: Die erste Einheit ist die Distanz, die zweite das logische Ergebnis des Vergleichs.
- int – Abstand in Zellen, nicht negativ für gültige Koordinaten. 0 bedeutet dasselbe XY, 1 – eine Zelle. Dies ist eine Menge, kein Zeichen für Erfolg. Ein separater Vergleichsabstand <= 2 gibt bool true oder false zurück; der Abstand selbst bleibt int.
- Formel: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Wenn Sie die Punkte neu anordnen, ist das Ergebnis dasselbe. Dabei handelt es sich nicht um die euklidische Distanz, nicht um die Summe der Differenzen und nicht um die Anzahl der Schritte beim Umgehen eines Hindernisses.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var distance = UO.Dist(100, 100, 101, 99);
    var close = distance <= 2;
    return Convert.ToString(distance) + ":" + Convert.ToString(close);
    return null;
}
```

<a name="uo-dist-3-vollständige-skriptanalyse--skriptklasse"></a>
#### 3. Vollständige Skriptanalyse – Skriptklasse

**Parameter und Ablauf:**

- UO.Dist gibt 4 zurück. RebuildTileDistance berechnet die Differenzen über Abs, vergleicht sie und gibt den größeren zurück, ebenso 4. Main gibt „4:4“ zurück. Der Assistent wird im Beispiel vollständig dargestellt und ist kein weiterer Motorbefehl.
- int – Abstand in Zellen, nicht negativ für gültige Koordinaten. 0 bedeutet dasselbe XY, 1 – eine Zelle. Dies ist eine Menge, kein Zeichen für Erfolg. Ein separater Vergleichsabstand <= 2 gibt bool true oder false zurück; der Abstand selbst bleibt int.
- Formel: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Wenn Sie die Punkte neu anordnen, ist das Ergebnis dasselbe. Dabei handelt es sich nicht um die euklidische Distanz, nicht um die Summe der Differenzen und nicht um die Anzahl der Schritte beim Umgehen eines Hindernisses.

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
        var actual = UO.Dist(100, 100, 103, 104);
        var rebuilt = RebuildTileDistance(100, 100, 103, 104);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildTileDistance(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Math.Abs(Xto - Xfrom);
        var dy = Math.Abs(Yto - Yfrom);
        if (Truth(dx > dy))
        {
            return dx;
        }

        return dy;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-dist-uodistxfrom-yfrom-xto-yto--uodistanyanyanyany"></a>
#### `UO.Dist(xfrom, yfrom, xto, yto)` — `UO.Dist(Any,Any,Any,Any)`

**Parameter:** `xfrom` (Any), `yfrom` (Any), `xto` (Any), `yto` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-4).
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](DE-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuogetdistance): `GetDistance(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetdistance): `bridge.GetDistance(Arg(0))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dist": return new InjectionValue(arguments.Length >= 4

                    ? GetDistance(Arg(0), Arg(1), Arg(2), Arg(3))

                    : bridge.GetDistance(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getdistance"></a>
## UO.GetDistance

[Українська](UO-Topic-world-geometry#uogetdistance-1) · [Русский](RU-UO-Topic-world-geometry#uogetdistance-1) · [English](EN-UO-Topic-world-geometry#uogetdistance-1) · [Deutsch](DE-UO-Topic-world-geometry#uogetdistance-1) · [Français](FR-UO-Topic-world-geometry#uogetdistance-1) · [Italiano](IT-UO-Topic-world-geometry#uogetdistance-1) · [Español](ES-UO-Topic-world-geometry#uogetdistance-1) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetdistance-1) · [日本語](JA-UO-Topic-world-geometry#uogetdistance-1) · [한국어](KO-UO-Topic-world-geometry#uogetdistance-1)

<a name="uo-getdistance-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetDistance(object? id);
int UO.GetDistance(object? x, object? y);
int UO.GetDistance(object? id1, object? x2, object? y2);
int UO.GetDistance(object? x1, object? y1, object? x2, object? y2);
```

Misst den Abstand in Zellen basierend auf den maximalen X/Y-Unterschieden. Dies ist eine geometrische Schätzung ohne Wegfindung.

<a name="uo-getdistance-parameter"></a>
### Parameter

- `id` – Ein Argument: serial oder der Alias ​​des geladenen Objekts, die Entfernung, die Sie erreichen möchten.
- `x` – Zwei Argumente: Weltziel. Der Anfang ist GetX(self), GetY(self).
- `y` – Zwei Argumente: Weltziel. Der Anfang ist GetX(self), GetY(self).
- `id1` – In Form mit drei Argumenten – serial/Alias ​​des Objekts, dessen Koordinaten als Ursprung dienen.
- `x1` – In Form von vier Argumenten die Koordinaten des Ursprungs. Für dieses Formular wird kein Objekt benötigt.
- `y1` – In Form von vier Argumenten die Koordinaten des Ursprungs. Für dieses Formular wird kein Objekt benötigt.
- `x2` – In Formularen mit drei/vier Argumenten die Endkoordinaten. Verwechseln Sie sie nicht mit serial des zweiten Objekts.
- `y2` – In Formularen mit drei/vier Argumenten die Endkoordinaten. Verwechseln Sie sie nicht mit serial des zweiten Objekts.

<a name="uo-getdistance-rückgabewert"></a>
### Rückgabewert

int - max(abs(x2-x1), abs(y2-y1)): Horizontal, vertikal und diagonal zu einer benachbarten Zelle haben einen Abstand 1. Höhe Z und Hindernisse werden nicht berücksichtigt. Für das unbekannte serial gibt die Ein-Argument-Form 0 zurück; für ein vorhandenes Objekt ohne Zeichen - 65535. Für die unbekannte ID1 verwendet das Formular mit drei Argumenten (0,0). Überprüfen Sie daher zuerst Exists(id1).

<a name="uo-getdistance-verhalten"></a>
### Verhalten

- Die Einzelobjektform verwendet das aktuelle World.RangeSize-Bereichszentrum und die letzte Position in der Schrittwarteschlange des sich bewegenden Mobs. Während der Bewegung kann das Ergebnis von der Berechnung über GetX/GetY abweichen.
- Koordinatenformulare funktionieren mit übergebenen Zahlen. Verwenden Sie für Spielkoordinaten den Bereich 0..65535; Extremwerte von int und Differenzüberlauf sind keine unterstützten Koordinaten.
- Das Team verspricht nicht, dass das Ziel erreichbar sein wird. Zum Bewegen benötigen Sie MoveXY/NewMoveXY und die Überprüfung des Ergebnisses; Wände können den eigentlichen Weg verlängern.

<a name="uo-getdistance-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getdistance-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetDistance("lasttarget");
UO.Print("GetDistance: " + Convert.ToString(result));
```

<a name="uo-getdistance-1-bereich-zum-ziel-prüfen--direktes-skript"></a>
#### 1. Bereich zum Ziel prüfen – direktes Skript

**Parameter und Ablauf:**

- Ziel ist serial, nicht type. Die Exists-Prüfung verhindert, dass der Nullpunkt eines unbekannten Objekts mit einem nahen Ziel verwechselt wird.
- distance<=2 prüft den X/Y-Abstand. Sichtbarkeit und Passierbarkeit werden separat geprüft.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getdistance-2-abstand-zwischen-zwei-punkten--skriptfunktion"></a>
#### 2. Abstand zwischen zwei Punkten – Skriptfunktion

**Parameter und Ablauf:**

- x1=100, y1=200, x2=103, y2=204. Die Unterschiede sind 3 und 4.
- Das Ergebnis ist 4, nicht 7 und nicht das euklidische 5.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var distance = UO.GetDistance(100, 200, 103, 204);
    UO.Print(Convert.ToString(distance));
    return null;
}
```

<a name="uo-getdistance-3-beginnen-sie-mit-einem-objekt-und-ihrer-charakter-skriptklasse"></a>
#### 3. Beginnen Sie mit einem Objekt und Ihrer Charakter-Skriptklasse

**Parameter und Ablauf:**

- Die beiden x/y-Argumente verwenden die aktuelle Position von self. Mit den drei Argumenten id1/x2/y2 können Sie das Startobjekt explizit angeben.
- Bei konstanter Position sind beide Größen gleich 3. Die Koordinaten müssen innerhalb der Grenzen der Karte bleiben.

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
        var x = UO.GetX() + 3;
        var y = UO.GetY() + 1;
        var fromSelf = UO.GetDistance(x, y);
        var fromObject = UO.GetDistance("self", x, y);
        UO.Print(Convert.ToString(fromSelf) + " / " + Convert.ToString(fromObject));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getdistance-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getdistance-uogetdistanceid--uogetdistanceany"></a>
#### `UO.GetDistance(id)` — `UO.GetDistance(Any)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `int` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetdistance): `bridge.GetDistance(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getdistance": return new InjectionValue(bridge.GetDistance(Arg(0)));
```

<a name="uo-getdistance-uogetdistanceid--uogetdistanceinteger"></a>
#### `UO.GetDistance(id)` — `UO.GetDistance(Integer)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](DE-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuogetdistance).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDistance`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgegetdistance): `bridge.GetDistance(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int id) => bridge.GetDistance(id);
```

<a name="uo-getdistance-uogetdistanceid--uogetdistancestring"></a>
#### `UO.GetDistance(id)` — `UO.GetDistance(String)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuogetdistance).
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](DE-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuogetdistance): `GetDistance(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(string id) => GetDistance(GetObject(id));
```

<a name="uo-getdistance-uogetdistancex-y--uogetdistanceintegerinteger"></a>
#### `UO.GetDistance(x, y)` — `UO.GetDistance(Integer,Integer)`

**Parameter:** `x` (Integer), `y` (Integer)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](DE-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuogetdistance).
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](DE-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuogetdistance): `GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int x, int y) => GetDistance(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), x, y);
```

<a name="uo-getdistance-uogetdistanceid1-x2-y2--uogetdistanceanyanyany"></a>
#### `UO.GetDistance(id1, x2, y2)` — `UO.GetDistance(Any,Any,Any)`

**Parameter:** `id1` (Any), `x2` (Any), `y2` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](DE-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuogetdistance).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(obj1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(obj1)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](DE-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuogetdistance): `GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x2)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(InjectionValue id1, InjectionValue x2, InjectionValue y2)

        {

            var obj1 = GetObject(id1);

            int x1 = bridge.GetX(obj1);

            int y1 = bridge.GetY(obj1);



            return GetDistance(x1, y1, NumberConversions.ToInt(x2), NumberConversions.ToInt(y2));

        }
```

<a name="uo-getdistance-uogetdistancex1-y1-x2-y2--uogetdistanceintegerintegerintegerinteger"></a>
#### `UO.GetDistance(x1, y1, x2, y2)` — `UO.GetDistance(Integer,Integer,Integer,Integer)`

**Parameter:** `x1` (Integer), `y1` (Integer), `x2` (Integer), `y2` (Integer)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetDistance`](DE-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuogetdistance).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetDistance(int x1, int y1, int x2, int y2)

        {

            int dx = Math.Abs(x1 - x2);

            int dy = Math.Abs(y1 - y2);



            return Math.Max(dx, dy);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlandtileat"></a>
## UO.GetLandTileAt

[Українська](UO-Topic-world-geometry#uogetlandtileat) · [Русский](RU-UO-Topic-world-geometry#uogetlandtileat) · [English](EN-UO-Topic-world-geometry#uogetlandtileat) · [Deutsch](DE-UO-Topic-world-geometry#uogetlandtileat) · [Français](FR-UO-Topic-world-geometry#uogetlandtileat) · [Italiano](IT-UO-Topic-world-geometry#uogetlandtileat) · [Español](ES-UO-Topic-world-geometry#uogetlandtileat) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetlandtileat) · [日本語](JA-UO-Topic-world-geometry#uogetlandtileat) · [한국어](KO-UO-Topic-world-geometry#uogetlandtileat)

<a name="uo-getlandtileat-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetLandTileAt(object? x, object? y);
dynamic UO.GetLandTileAt(object? x, object? y, object? map);
```

Gibt den erweiterten Grundbucheintrag der ausgewählten Zelle zurück.

<a name="uo-getlandtileat-parameter"></a>
### Parameter

- `x` – X-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `y` – Y-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `map` – Kartennummer. Wenn dieses Argument im ausgewählten Formular nicht vorhanden ist, wird die aktuelle Karte verwendet. Der echte Client liest nur Kacheln aus der aktuell geladenen Karte.

<a name="uo-getlandtileat-rückgabewert"></a>
### Rückgabewert

Array von 11-Feldern eines Datensatzes; Indizes beginnen mit 0:

- `[0] kind` — string: „land“, „static“ oder „object“.
- `[1] serial` - int: serial dynamisches Element; für Land/statisch ist 0.
- `[2] graphic` - int: type Grafiken.
- `[3] x`, `[4] y` - int: Weltkoordinaten der Zelle.
- `[5] z` - int: die Höhe der Basis in der Welt.
- `[6] hue` - int: Farbe, in Bodennähe 0.
- `[7] flags` – int: niedrige 32 Bits der Tiledata-Flags.
- `[8] name` - string: Name aus Kacheldaten.
- `[9] layer` - int: Ausrüstungsschicht aus Tiledata, in Bodennähe 0; kein statischer Index.
- `[10] height` - int: Höhe graphic aus Kacheldaten, bodennah 0; nicht die Koordinate Z.

Ein leeres Array `[]` bedeutet keinen Eintrag oder eine unzugängliche Karte/Zelle. Für GetStaticTileAt erzeugt ein negativer/zu großer Index auch `[]`; Der Indexüberlauf wählt nicht den Eintrag einer anderen Person aus.

<a name="uo-getlandtileat-verhalten"></a>
### Verhalten

- Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben sofort ein leeres Array ohne eine solche Meldung zurück.
- Array-Indizes beginnen mit 0. Überprüfen Sie ArrayLength, bevor Sie das Feld lesen. Z steht für Welthöhe; Layer ist die Geräteeigenschaft aus Tiledata und Index ist die Seriennummer des Zelleneintrags.

<a name="uo-getlandtileat-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getlandtileat-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetLandTileAt(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandtileat-1-lesen-sie-type-z-und-schichten-sie-sie-separat--direktes-skript"></a>
#### 1. Lesen Sie type, Z und schichten Sie sie separat – direktes Skript

**Parameter und Ablauf:**

- x/y – Zeichenposition; Die Karte wird automatisch abgesenkt und ausgewählt. Für GetStaticTileAt bedeutet index=0 den ersten Eintrag.
- Die Felder [2], [5], [9] haben unterschiedliche Bedeutungen; Alle sind schreibgeschützt, nachdem die Länge von 11 überprüft wurde.

```csharp
var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtileat-2-name-und-höhe-abrufen-graphic--skriptfunktion"></a>
#### 2. Name und Höhe abrufen graphic – Skriptfunktion

**Parameter und Ablauf:**

- Es werden die gleichen Koordinaten verwendet; GetStaticTileAt liest index=0.
- Tile[8] ist die Titelzeichenfolge, Tile[10] ist die Höhendimension aus Tiledata, nicht die Z-Basis.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtileat-3-ziel-durch-type-und-koordinaten-vorbereiten--szenarioklasse"></a>
#### 3. Ziel durch type und Koordinaten vorbereiten – Szenarioklasse

**Parameter und Ablauf:**

- WaitTargetTile empfängt graphic, x, y, z aus den Feldern 2…5.
- Dies ist nur eine Vorbereitung für das nächste Ziel. Das Beispiel löst kein Werkzeug oder Zauber aus. serial=0 für Statik sollte nicht als ID des Elements übergeben werden.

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
        var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getlandtileat-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getlandtileat-uogetlandtileatx-y--uogetlandtileatanyany"></a>
#### `UO.GetLandTileAt(x, y)` — `UO.GetLandTileAt(Any,Any)`

**Parameter:** `x` (Any), `y` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetlandtileat).
- [`InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuogetlandtileat): `GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y)

            => GetLandTileAt(x, y, new InjectionValue(bridge.WorldNumber));
```

<a name="uo-getlandtileat-uogetlandtileatx-y-map--uogetlandtileatanyanyany"></a>
#### `UO.GetLandTileAt(x, y, map)` — `UO.GetLandTileAt(Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `map` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLandTileAt`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuogetlandtileat).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](DE-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgegetlandscapetile): `bridge.GetLandscapeTile(cellX, cellY, world)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuobuildworldtilerecord): `BuildWorldTileRecord("land", 0, land[0], cellX, cellY, land[1], 0, 0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandTileAt(InjectionValue x, InjectionValue y, InjectionValue map)

        {

            int cellX = NumberConversions.ToInt(x);

            int cellY = NumberConversions.ToInt(y);

            int world = NumberConversions.ToInt(map);

            int[] land = bridge.GetLandscapeTile(cellX, cellY, world) ?? Array.Empty<int>();

            return land.Length >= 2

                ? BuildWorldTileRecord("land", 0, land[0], cellX, cellY, land[1], 0, 0)

                : new InjectionValue(Array.Empty<InjectionValue>());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlandtiledata"></a>
## UO.GetLandTileData

[Українська](UO-Topic-world-geometry#uogetlandtiledata) · [Русский](RU-UO-Topic-world-geometry#uogetlandtiledata) · [English](EN-UO-Topic-world-geometry#uogetlandtiledata) · [Deutsch](DE-UO-Topic-world-geometry#uogetlandtiledata) · [Français](FR-UO-Topic-world-geometry#uogetlandtiledata) · [Italiano](IT-UO-Topic-world-geometry#uogetlandtiledata) · [Español](ES-UO-Topic-world-geometry#uogetlandtiledata) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetlandtiledata) · [日本語](JA-UO-Topic-world-geometry#uogetlandtiledata) · [한국어](KO-UO-Topic-world-geometry#uogetlandtiledata)

<a name="uo-getlandtiledata-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetLandTileData(object? tile);
```

Liest den erweiterten Landreferenzdatensatz aus Tiledata.

<a name="uo-getlandtiledata-parameter"></a>
### Parameter

- `tile` ist ein Grafik-/type-Eintrag, nicht serial und kein Index innerhalb einer Zelle. Die Ländertabelle wird durch den Teamnamen selbst ausgewählt.

<a name="uo-getlandtiledata-rückgabewert"></a>
### Rückgabewert

Array von 7-Feldern für gültiges graphic. Alle Felder int außer Name (string):

- `[0] graphic` — graphic/type Datensätze.
- `[1] flags` – niederwertige 32 Flag-Bits.
- `[2] name` – Name aus Kacheldaten (string).
- `[3] texId` - ID Bodentexturen.
- `[4] wet` — 1 bei Nasseinbau, sonst 0.
- `[5] impassable` — 1 wenn unpassierbar, sonst 0.
- `[6] noDiagonal` — 1 wenn noDiagonal, sonst 0.

Für ein ungültiges graphic gibt es keine Referenzeigenschaften: Es wird ein kurzes Array `[переданный graphic, 0, ""]` zurückgegeben. Überprüfen Sie die vollständige Länge, bevor Sie die Eigenschaften lesen. Dies ist kein Pascal-Datensatz oder eine Liste von Objekten.

<a name="uo-getlandtiledata-verhalten"></a>
### Verhalten

- Der Befehl liest Kacheldaten und erfordert kein Element mit diesem graphic in der Welt. Flags beschreiben die Ressource; Das Ergebnis ersetzt keine vollständige Routenprüfung.

<a name="uo-getlandtiledata-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getlandtiledata-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetLandTileData(0x0003);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandtiledata-1-eintragsnamen-lesen--direktes-skript"></a>
#### 1. Eintragsnamen lesen – direktes Skript

**Parameter und Ablauf:**

- Tile ist der numerische graphic der ausgewählten Tabelle.
- data[2] enthält den Namen. Die Längenprüfung trennt einen vollständigen Eintrag von einem kurzen Eintrag eines ungültigen graphic.

```csharp
var data = UO.GetLandTileData(0x0003);
if (Truth(ArrayLength(data) == 7))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtiledata-2-überprüfen-sie-einzelne-boolesche-flags--skriptfunktion"></a>
#### 2. Überprüfen Sie einzelne boolesche Flags – Skriptfunktion

**Parameter und Ablauf:**

- data[5] ist ein separates unpassierbares Feld: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt).
- Bei dieser Prüfung werden andere Objekte in der Zelle oder die Fähigkeiten des Charakters nicht berücksichtigt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var data = UO.GetLandTileData(0x0003);
    if (Truth(ArrayLength(data) == 7))
    {
        if (Truth(data[5]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtiledata-3-drucken-sie-graphic-und-die-allgemeine-flag-maske--skriptklasse"></a>
#### 3. Drucken Sie graphic und die allgemeine Flag-Maske – Skriptklasse

**Parameter und Ablauf:**

- data[0] wiederholt das übertragene graphic, data[1] ist eine allgemeine Flag-Maske.
- Die Maske kann mehrere Bits gleichzeitig enthalten; sein numerischer Wert ist nicht serial.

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
        var data = UO.GetLandTileData(0x0003);
        if (Truth(ArrayLength(data) == 7))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getlandtiledata-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getlandtiledata-uogetlandtiledatatile--uogetlandtiledataany"></a>
#### `UO.GetLandTileData(tile)` — `UO.GetLandTileData(Any)`

**Parameter:** `tile` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-10).
- [`InjectionScript.Runtime.InjectionApiUO.BuildTileData`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuobuildtiledata): `BuildTileData(0, Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getlandtiledata":

                    return BuildTileData(0, Arg(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlandtilesarray"></a>
## UO.GetLandTilesArray

[Українська](UO-Topic-world-geometry#uogetlandtilesarray) · [Русский](RU-UO-Topic-world-geometry#uogetlandtilesarray) · [English](EN-UO-Topic-world-geometry#uogetlandtilesarray) · [Deutsch](DE-UO-Topic-world-geometry#uogetlandtilesarray) · [Français](FR-UO-Topic-world-geometry#uogetlandtilesarray) · [Italiano](IT-UO-Topic-world-geometry#uogetlandtilesarray) · [Español](ES-UO-Topic-world-geometry#uogetlandtilesarray) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetlandtilesarray) · [日本語](JA-UO-Topic-world-geometry#uogetlandtilesarray) · [한국어](KO-UO-Topic-world-geometry#uogetlandtilesarray)

<a name="uo-getlandtilesarray-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetLandTilesArray(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileType);
```

Sucht nach Landplättchen bei graphic/type in einem Rechteck.

<a name="uo-getlandtilesarray-parameter"></a>
### Parameter

- `xmin` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `ymin` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `xmax` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `ymax` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `worldNum` – Karte/Facette 0..255; Verwenden Sie UO.WorldNum(). Eine andere Karte ergibt ein leeres Array. Wenn sich die Karte zwischen den Blöcken ändert, wird das Teilergebnis verworfen.
- `tileType` – Eine graphic/type-Kachel, normalerweise 0..65535; das ist nicht serial. 0 ist das genaue graphic 0, -1 bedeutet kein type. Ein nicht übereinstimmendes type führt zu einem leeren Ergebnis.

<a name="uo-getlandtilesarray-rückgabewert"></a>
### Rückgabewert

Array von Einträgen [graphic, X, Y, Z]; alle Felder int. graphic – type der Erde, Z – ihr Fundament. Keine Übereinstimmungen: leeres Array. Die Menge ist ArrayLength(Ergebnis), nicht das Ergebnis selbst. Die Indizes beginnen mit 0. Dies ist kein bool-, serial- oder Pascal-Datensatz; Es gibt keinen siebten Ausgabeparameter.

<a name="uo-getlandtilesarray-verhalten"></a>
### Verhalten

- Lokale Daten werden gelesen. Die Suche ändert FindItem/FindCount nicht und führt keinen Verschiebungs-, Ziel- oder Netzwerkbefehl aus.
- Reihenfolge: X aufsteigend, innerhalb von X - Y aufsteigend. Aufzeichnungen einer Zelle bewahren die Reihenfolge der Brücke; Es ist nicht nach Entfernung oder Höhe sortiert.
- Die Suche wird in Blöcken von bis zu 32 Zellen mit einem Softbudget von etwa 1 ms verarbeitet. Die Stornierung wird zwischen den Portionen überprüft. Eine komplexe Zellen- oder Kaltablesung kann das Budget sprengen. Es ist besser, eine große Fläche zu unterteilen; Beim Lesen kann sich die Welt verändern.

<a name="uo-getlandtilesarray-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getlandtilesarray-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetLandTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0003);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandtilesarray-1-suche-in-der-nähe-eines-zeichens--direktes-skript"></a>
#### 1. Suche in der Nähe eines Zeichens – direktes Skript

**Parameter und Ablauf:**

- x/y – Position self, Karte – aktuelle Karte. Die Region 3×3 umfasst die Grenzen. In Ex werden zwei type übertragen, in Normalform eines. Ändern Sie die Beispiele entsprechend Ihren Ressourcen. Dies ist ein graphic-Objekt, kein ID-Objekt.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetLandTilesArray(x, y, x + 2, y + 2, map, 0x0003);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getlandtilesarray-2-winkel-neu-angeordnet-und-ausgabe-aller-felder--script-funktion"></a>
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
    var rows = UO.GetLandTilesArray(x + 1, y + 1, x, y, map, 0x0003);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], 0);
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

<a name="uo-getlandtilesarray-3-erneute-abfrage-mit-wiederholungslimit--skriptklasse"></a>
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
            var rows = UO.GetLandTilesArray(x, y, x, y, map, 0x0003);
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
<a name="uo-getlandtilesarray-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getlandtilesarray-uogetlandtilesarrayxmin-ymin-xmax-ymax-worldnum-tiletype--uogetlandtilesarrayanyanyanyanyanyany"></a>
#### `UO.GetLandTilesArray(xmin, ymin, xmax, ymax, worldNum, tileType)` — `UO.GetLandTilesArray(Any,Any,Any,Any,Any,Any)`

**Parameter:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileType` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-11).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](DE-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuofindportabletiles): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getlandtilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlandtilesarrayex"></a>
## UO.GetLandTilesArrayEx

[Українська](UO-Topic-world-geometry#uogetlandtilesarrayex) · [Русский](RU-UO-Topic-world-geometry#uogetlandtilesarrayex) · [English](EN-UO-Topic-world-geometry#uogetlandtilesarrayex) · [Deutsch](DE-UO-Topic-world-geometry#uogetlandtilesarrayex) · [Français](FR-UO-Topic-world-geometry#uogetlandtilesarrayex) · [Italiano](IT-UO-Topic-world-geometry#uogetlandtilesarrayex) · [Español](ES-UO-Topic-world-geometry#uogetlandtilesarrayex) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetlandtilesarrayex) · [日本語](JA-UO-Topic-world-geometry#uogetlandtilesarrayex) · [한국어](KO-UO-Topic-world-geometry#uogetlandtilesarrayex)

<a name="uo-getlandtilesarrayex-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetLandTilesArrayEx(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileTypes);
```

Sucht nach Landplättchen bei graphic/type in einem Rechteck.

<a name="uo-getlandtilesarrayex-parameter"></a>
### Parameter

- `xmin` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `ymin` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `xmax` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `ymax` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `worldNum` – Karte/Facette 0..255; Verwenden Sie UO.WorldNum(). Eine andere Karte ergibt ein leeres Array. Wenn sich die Karte zwischen den Blöcken ändert, wird das Teilergebnis verworfen.
- `tileTypes` – Array aus numerischen graphic/type; jedes passende type wird eingeschaltet. Durch das Wiederholen von type werden keine Einträge dupliziert. Der Skalar wird auch als eins type angenommen. Leeres Array bedeutet alles type; Ein Array von einem 0 durchsucht nur 0.

<a name="uo-getlandtilesarrayex-rückgabewert"></a>
### Rückgabewert

Array von Einträgen [graphic, X, Y, Z]; alle Felder int. graphic – type der Erde, Z – ihr Fundament. Keine Übereinstimmungen: leeres Array. Die Menge ist ArrayLength(Ergebnis), nicht das Ergebnis selbst. Die Indizes beginnen mit 0. Dies ist kein bool-, serial- oder Pascal-Datensatz; Es gibt keinen siebten Ausgabeparameter.

<a name="uo-getlandtilesarrayex-verhalten"></a>
### Verhalten

- Lokale Daten werden gelesen. Die Suche ändert FindItem/FindCount nicht und führt keinen Verschiebungs-, Ziel- oder Netzwerkbefehl aus.
- Reihenfolge: X aufsteigend, innerhalb von X - Y aufsteigend. Aufzeichnungen einer Zelle bewahren die Reihenfolge der Brücke; Es ist nicht nach Entfernung oder Höhe sortiert.
- Die Suche wird in Blöcken von bis zu 32 Zellen mit einem Softbudget von etwa 1 ms verarbeitet. Die Stornierung wird zwischen den Portionen überprüft. Eine komplexe Zellen- oder Kaltablesung kann das Budget sprengen. Es ist besser, eine große Fläche zu unterteilen; Beim Lesen kann sich die Welt verändern.

<a name="uo-getlandtilesarrayex-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getlandtilesarrayex-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetLandTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0003 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandtilesarrayex-1-suche-in-der-nähe-eines-zeichens--direktes-skript"></a>
#### 1. Suche in der Nähe eines Zeichens – direktes Skript

**Parameter und Ablauf:**

- x/y – Position self, Karte – aktuelle Karte. Die Region 3×3 umfasst die Grenzen. In Ex werden zwei type übertragen, in Normalform eines. Ändern Sie die Beispiele entsprechend Ihren Ressourcen. Dies ist ein graphic-Objekt, kein ID-Objekt.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0003;
types[1] = 0x0004;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetLandTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getlandtilesarrayex-2-winkel-neu-angeordnet-und-ausgabe-aller-felder--script-funktion"></a>
#### 2. Winkel neu angeordnet und Ausgabe aller Felder – Script-Funktion

**Parameter und Ablauf:**

- Der Bereich 2×2 wird vom größeren Winkel auf den kleineren übertragen. Der Algorithmus selbst normalisiert die Grenzen. Zeile – ein Datensatz; PrintTile wird vollständig deklariert und formatiert nur Zahlen, ohne etwas zu verschieben. graphic - type, x/y – Koordinaten, z – Höhe, hue – Farbe. Für Grundstücke wird eine Bedingung hue=0 übergeben: Es gibt kein Farbfeld im Grundstücksdatensatz.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0003;
    types[1] = 0x0004;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetLandTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], 0);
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

<a name="uo-getlandtilesarrayex-3-erneute-abfrage-mit-wiederholungslimit--skriptklasse"></a>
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
        types[0] = 0x0003;
        types[1] = 0x0004;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetLandTilesArrayEx(x, y, x, y, map, types);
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
<a name="uo-getlandtilesarrayex-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getlandtilesarrayex-uogetlandtilesarrayexxmin-ymin-xmax-ymax-worldnum-tiletypes--uogetlandtilesarrayexanyanyanyanyanyany"></a>
#### `UO.GetLandTilesArrayEx(xmin, ymin, xmax, ymax, worldNum, tileTypes)` — `UO.GetLandTilesArrayEx(Any,Any,Any,Any,Any,Any)`

**Parameter:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileTypes` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-13).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](DE-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuofindportabletiles): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](DE-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarrayarg): `ArrayArg(5)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getlandtilesarrayex":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlandscapetile"></a>
## UO.GetLandscapeTile

[Українська](UO-Topic-world-geometry#uogetlandscapetile) · [Русский](RU-UO-Topic-world-geometry#uogetlandscapetile) · [English](EN-UO-Topic-world-geometry#uogetlandscapetile) · [Deutsch](DE-UO-Topic-world-geometry#uogetlandscapetile) · [Français](FR-UO-Topic-world-geometry#uogetlandscapetile) · [Italiano](IT-UO-Topic-world-geometry#uogetlandscapetile) · [Español](ES-UO-Topic-world-geometry#uogetlandscapetile) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetlandscapetile) · [日本語](JA-UO-Topic-world-geometry#uogetlandscapetile) · [한국어](KO-UO-Topic-world-geometry#uogetlandscapetile)

<a name="uo-getlandscapetile-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetLandscapeTile(object? x, object? y, object? map);
```

Liest das Land einer Zelle der aktuellen Karte.

<a name="uo-getlandscapetile-parameter"></a>
### Parameter

- `x` – X-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `y` – Y-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `map` – Kartennummer. Wenn dieses Argument im ausgewählten Formular nicht vorhanden ist, wird die aktuelle Karte verwendet. Der echte Client liest nur Kacheln aus der aktuell geladenen Karte.

<a name="uo-getlandscapetile-rückgabewert"></a>
### Rückgabewert

Array aus drei int: `[0] graphic` - type-Ländern; `[1] z` — Welthöhe der Erde; `[2] flags` – niedrige 32 Bits der Tiledata-Flags. Wenn die Karte/das Plättchen nicht verfügbar ist oder kein Land vorhanden ist, wird ein leeres Array `[]` zurückgegeben. Dies ist eine flache Aufzeichnung, keine Liste mit drei Kacheln.

<a name="uo-getlandscapetile-verhalten"></a>
### Verhalten

- Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben sofort ein leeres Array ohne eine solche Meldung zurück.
- Array-Indizes beginnen mit 0. Überprüfen Sie ArrayLength, bevor Sie das Feld lesen. Z steht für Welthöhe; Layer ist die Geräteeigenschaft aus Tiledata und Index ist die Seriennummer des Zelleneintrags.

<a name="uo-getlandscapetile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getlandscapetile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandscapetile-1-zeigen-sie-den-boden-unter-der-figur--direktes-drehbuch"></a>
#### 1. Zeigen Sie den Boden unter der Figur – direktes Drehbuch

**Parameter und Ablauf:**

- x/y werden von der Position des Zeichens übernommen; map=WorldNum() wählt die aktuelle Karte aus.
- Vor der Indizierung wird das Vorhandensein von drei Feldern überprüft; land[0] - graphic, land[1] - Z.

```csharp
var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(land) >= 3))
{
    UO.Print("Graphic: " + Convert.ToString(land[0]));
    UO.Print("Ground Z: " + Convert.ToString(land[1]));
}
else
{
    UO.Print("Land is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandscapetile-2-höhe-der-nachbarzelle-vergleichen--skriptfunktion"></a>
#### 2. Höhe der Nachbarzelle vergleichen – Skriptfunktion

**Parameter und Ablauf:**

- x+1 ist eine Nachbarzelle, y und Karte bleiben erhalten.
- deltaZ vergleicht Land und Charakter. Hierbei handelt es sich nicht um eine Bestehensprüfung: Brücken und Statik werden getrennt gezählt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        var deltaZ = land[1] - UO.GetZ();
        UO.Print("Ground height difference: " + Convert.ToString(deltaZ));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandscapetile-3-lesen-sie-den-namen-des-gefundenen-landes--szenarioklasse"></a>
#### 3. Lesen Sie den Namen des gefundenen Landes – Szenarioklasse

**Parameter und Ablauf:**

- group=0 wählt Land aus; Land[0] – graphic.
- GetTileName gibt Text zurück, während GetLandscapeTile ein Array zurückgibt.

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
            var name = UO.GetTileName(0, land[0]);
            UO.Print(name);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getlandscapetile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getlandscapetile-uogetlandscapetilex-y-map--uogetlandscapetileanyanyany"></a>
#### `UO.GetLandscapeTile(x, y, map)` — `UO.GetLandscapeTile(Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `map` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLandscapeTile`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuogetlandscapetile).
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](DE-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuotoarray): `ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](DE-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgegetlandscapetile): `bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlayercount"></a>
## UO.GetLayerCount

[Українська](UO-Topic-world-geometry#uogetlayercount) · [Русский](RU-UO-Topic-world-geometry#uogetlayercount) · [English](EN-UO-Topic-world-geometry#uogetlayercount) · [Deutsch](DE-UO-Topic-world-geometry#uogetlayercount) · [Français](FR-UO-Topic-world-geometry#uogetlayercount) · [Italiano](IT-UO-Topic-world-geometry#uogetlayercount) · [Español](ES-UO-Topic-world-geometry#uogetlayercount) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetlayercount) · [日本語](JA-UO-Topic-world-geometry#uogetlayercount) · [한국어](KO-UO-Topic-world-geometry#uogetlayercount)

<a name="uo-getlayercount-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetLayerCount(object? x, object? y, object? worldNum);
```

Zählt Nicht-Erdgeometrie-Datensätze in einer Zelle.

<a name="uo-getlayercount-parameter"></a>
### Parameter

- `x` – Weltkoordinate X der Zelle der aktuellen Karte, nicht die Position im Gump.
- `y` — Welt-Y-Koordinate der aktuellen Kartenzelle.
- `worldNum` – Karten-/Facettennummer; Verwenden Sie UO.WorldNum(). Es wird nur die aktuell geladene Karte gelesen.

<a name="uo-getlayercount-rückgabewert"></a>
### Rückgabewert

int – Anzahl der von GetStaticTiles empfangenen Tripel graphic/Z/hue. Im aktuellen Client werden Static, Multi und Item berücksichtigt: Mehrere Datensätze gleicher Höhe werden separat gezählt. Ein leeres Feld/eine andere Karte ergibt 0. Dabei handelt es sich nicht um die Nummer der Ausstattungsschicht, die Anzahl der Stockwerke, die Anzahl der eindeutigen Höhen oder bool.

<a name="uo-getlayercount-verhalten"></a>
### Verhalten

- Der Befehl liest die lokale Karte und löst keine Bewegung oder ein Ziel aus. Eine Zelle außerhalb der Kartengröße wird nicht durch eine Zelle in einer angrenzenden Spalte ersetzt.
- Die Höhe von Z, graphic/type, die Farbe von hue, Flaggen und Ausrüstungsebene haben unterschiedliche Bedeutungen. Null graphic oder Z=0 können gültige Daten sein; Überprüfen Sie das Ergebnisformular.
- Die Zusammensetzung entspricht ReadStaticsXY, nicht GetLayer oder ObjAtLayer. Dieser Client umfasst dynamische Elemente und mehrere Teile.

<a name="uo-getlayercount-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getlayercount-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlayercount-1-datensätze-unter-einem-zeichen-zählen--direktes-skript"></a>
#### 1. Datensätze unter einem Zeichen zählen – direktes Skript

**Parameter und Ablauf:**

- count – Anzahl der Zelldatensätze; 1 bedeutet einen Eintrag, keinen logischen Erfolg.

```csharp
var count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print("Tile records: " + Convert.ToString(count));
```

<a name="uo-getlayercount-2-nebenzelle-prüfen--skriptfunktion"></a>
#### 2. Nebenzelle prüfen – Skriptfunktion

**Parameter und Ablauf:**

- Das Fehlen von Aufzeichnungen ist kein Beweis für den Landübergang. Auch das Vorhandensein einer Aufnahme beweist nicht, dass es sich um eine Wand handelt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var count = UO.GetLayerCount(x, y, UO.WorldNum());
    if (Truth(count > 0))
    {
        UO.Print("Non-land geometry exists: " + Convert.ToString(count));
    }
    else
    {
        UO.Print("No loaded non-land records");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlayercount-3-inhalte-zweier-kartenebenen-vergleichen--skriptklasse"></a>
#### 3. Inhalte zweier Kartenebenen vergleichen – Skriptklasse

**Parameter und Ablauf:**

- Die aktuellen und benachbarten Zellen in derselben Welt werden überprüft. Die Anzahl der Schichten ist nicht ihre Höhe oder graphic.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int world = UO.WorldNum();
        int land = UO.GetLayerCount(x, y, world);
        int nearby = UO.GetLayerCount(x + 1, y, world);
        UO.Print($"Layers here: {land}; adjacent tile: {nearby}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getlayercount-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getlayercount-uogetlayercountx-y-worldnum--uogetlayercountanyanyany"></a>
#### `UO.GetLayerCount(x, y, worldNum)` — `UO.GetLayerCount(Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `worldNum` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-11).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](DE-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetstatictiles): `bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getlayercount":

                    // Stealth's deprecated GetLayerCount(X,Y,WorldNum) is the

                    // number of static records at a map cell.  The portable

                    // bridge returns each record as Graphic/Z/Hue triples.

                    return new InjectionValue(bridge.GetStaticTiles(Arg(0), Arg(1), Arg(2)).Length / 3);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmapcell"></a>
## UO.GetMapCell

[Українська](UO-Topic-world-geometry#uogetmapcell) · [Русский](RU-UO-Topic-world-geometry#uogetmapcell) · [English](EN-UO-Topic-world-geometry#uogetmapcell) · [Deutsch](DE-UO-Topic-world-geometry#uogetmapcell) · [Français](FR-UO-Topic-world-geometry#uogetmapcell) · [Italiano](IT-UO-Topic-world-geometry#uogetmapcell) · [Español](ES-UO-Topic-world-geometry#uogetmapcell) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetmapcell) · [日本語](JA-UO-Topic-world-geometry#uogetmapcell) · [한국어](KO-UO-Topic-world-geometry#uogetmapcell)

<a name="uo-getmapcell-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetMapCell(object? x, object? y, object? worldNum);
```

Liest graphic, Höhe und Landflaggen in einem Kartenquadrat.

<a name="uo-getmapcell-parameter"></a>
### Parameter

- `x` – Weltkoordinate X der Zelle der aktuellen Karte, nicht die Position im Gump.
- `y` — Welt-Y-Koordinate der aktuellen Kartenzelle.
- `worldNum` – Karten-/Facettennummer; Verwenden Sie UO.WorldNum(). Es wird nur die aktuell geladene Karte gelesen.

<a name="uo-getmapcell-rückgabewert"></a>
### Rückgabewert

Array aus drei int: [0] graphic/type Ländern, [1] Welt Z Basenland, [2] kleinere 32 Bits von Tiledata-Flags. Eine nicht zugängliche Zelle oder andere Karte führt zu einem leeren Array. Dies ist kein serial-, bool- oder Pascal-Datensatz; Verwenden Sie keine .Tile/.Z-Felder. Für die Anzahl der Felder rufen Sie ArrayLength(Zelle) auf.

<a name="uo-getmapcell-verhalten"></a>
### Verhalten

- Der Befehl liest die lokale Karte und löst keine Bewegung oder ein Ziel aus. Eine Zelle außerhalb der Kartengröße wird nicht durch eine Zelle in einer angrenzenden Spalte ersetzt.
- Die Höhe von Z, graphic/type, die Farbe von hue, Flaggen und Ausrüstungsebene haben unterschiedliche Bedeutungen. Null graphic oder Z=0 können gültige Daten sein; Überprüfen Sie das Ergebnisformular.

<a name="uo-getmapcell-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getmapcell-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmapcell-1-lesen-sie-den-boden-unter-der-figur--direktes-drehbuch"></a>
#### 1. Lesen Sie den Boden unter der Figur – direktes Drehbuch

**Parameter und Ablauf:**

- X/Y werden von self übernommen, WorldNum ist die aktuelle Karte. Zelle speichert alle Felder eines Anrufs.
- Die Indizes beginnen mit 0. Zelle[1] ist die Höhe, kein Zeichen einer erfolgreichen Suche; Ein leeres Array wird vor der Indizierung überprüft.

```csharp
var cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(cell) == 3))
{
    UO.Print("Type: " + Convert.ToString(cell[0]));
    UO.Print("Land Z: " + Convert.ToString(cell[1]));
    UO.Print("Flags: " + Convert.ToString(cell[2]));
}
else
{
    UO.Print("Map cell unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmapcell-2-vergleichen-sie-zwei-benachbarte-zellen--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei benachbarte Zellen – Skriptfunktion

**Parameter und Ablauf:**

- Der zweite Anruf liest das Quadrat im Osten vor, beide verwenden dieselbe Karte.
- Der Bodenhöhenunterschied ist kein Beweis für die Passierbarkeit: Wände, Statik und andere Objekte werden gesondert geprüft.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var here = UO.GetMapCell(x, y, map);
    var east = UO.GetMapCell(x + 1, y, map);
    if (Truth(ArrayLength(here) == 3) && Truth(ArrayLength(east) == 3))
    {
        UO.Print("Land difference: " + Convert.ToString(east[1] - here[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmapcell-3-vergleichen-sie-die-erdbasis-mit-der-durchschnittlichen-oberfläche--skriptklasse"></a>
#### 3. Vergleichen Sie die Erdbasis mit der durchschnittlichen Oberfläche – Skriptklasse

**Parameter und Ablauf:**

- GetMapCell liest Land.Z; GetSurfaceZ lautet Land.AverageZ.
- Beide Werte sind Höhe. Auf abschüssigem Gelände können sie variieren; Dies ist nicht die Höhe des Bodens des Hauses.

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
        var cell = UO.GetMapCell(x, y, map);
        if (Truth(ArrayLength(cell) == 3))
        {
            var average = UO.GetSurfaceZ(x, y, map);
            UO.Print("Base: " + Convert.ToString(cell[1]) + ", average: " + Convert.ToString(average));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmapcell-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getmapcell-uogetmapcellx-y-worldnum--uogetmapcellanyanyany"></a>
#### `UO.GetMapCell(x, y, worldNum)` — `UO.GetMapCell(Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `worldNum` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLandscapeTile`](DE-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgegetlandscapetile): `bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getmapcell":

                    return new InjectionValue(bridge.GetLandscapeTile(Arg(0), Arg(1), Arg(2))

                        .Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getnextstepz"></a>
## UO.GetNextStepZ

[Українська](UO-Topic-world-geometry#uogetnextstepz) · [Русский](RU-UO-Topic-world-geometry#uogetnextstepz) · [English](EN-UO-Topic-world-geometry#uogetnextstepz) · [Deutsch](DE-UO-Topic-world-geometry#uogetnextstepz) · [Français](FR-UO-Topic-world-geometry#uogetnextstepz) · [Italiano](IT-UO-Topic-world-geometry#uogetnextstepz) · [Español](ES-UO-Topic-world-geometry#uogetnextstepz) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetnextstepz) · [日本語](JA-UO-Topic-world-geometry#uogetnextstepz) · [한국어](KO-UO-Topic-world-geometry#uogetnextstepz)

<a name="uo-getnextstepz-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetNextStepZ(object? currX, object? currY, object? destX, object? destY, object? worldNum, object? currZ);
```

Berechnet die geschätzte Höhe der nächsten Stufe in der angegebenen Richtung.

<a name="uo-getnextstepz-parameter"></a>
### Parameter

- `currX` – Anfangswelt X, normalerweise UO.GetX().
- `currY` – Anfangswelt Y, normalerweise UO.GetY().
- `destX` – X-Ziel. Um einen bestimmten Schritt zu überprüfen, übergeben Sie eine angrenzende Zelle.
- `destY` – Y-Ziel; Zusammen mit DestX legt es die Richtung eines Schritts fest und nicht die gesamte Route.
- `worldNum` – Karten-/Facettennummer; Verwenden Sie UO.WorldNum(). Es wird nur die aktuell geladene Karte gelesen.
- `currZ` – Anfangshöhe Z, normalerweise UO.GetZ(); Die geometrische Berechnung verwendet den Bereich -128..127.

<a name="uo-getnextstepz-rückgabewert"></a>
### Rückgabewert

int – berechnetes Z des nächsten Schritts; 0 und negative Zahlen sind gültige Höhen. Wenn ein Charakter oder eine andere Karte 0 deaktiviert ist. Die Methode gibt die Z-Komponente der Prüfung zurück, auch wenn diese fehlschlägt; Die Nummer selbst ist keine Bestätigung der Passage. Für Flagge und Höhe zusammen verwenden Sie IsWorldCellPassable und lesen Sie [0]/[1].

<a name="uo-getnextstepz-verhalten"></a>
### Verhalten

- Der Befehl liest die lokale Karte und löst keine Bewegung oder ein Ziel aus. Eine Zelle außerhalb der Kartengröße wird nicht durch eine Zelle in einer angrenzenden Spalte ersetzt.
- Die Höhe von Z, graphic/type, die Farbe von hue, Flaggen und Ausrüstungsebene haben unterschiedliche Bedeutungen. Null graphic oder Z=0 können gültige Daten sein; Überprüfen Sie das Ergebnisformular.
- Die Berechnung macht keinen Schritt und öffnet keine Tür. Es prüft die lokale Geometrie; Der Server kann die tatsächliche Bewegung ablehnen. Wenn die Brücke Z nicht zurückgibt, wird CurrZ verwendet.

<a name="uo-getnextstepz-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getnextstepz-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetNextStepZ(UO.GetX(), UO.GetY(), UO.GetX() + 1, UO.GetY(), UO.WorldNum(), UO.GetZ());
UO.Print("GetNextStepZ: " + Convert.ToString(result));
```

<a name="uo-getnextstepz-1-finden-sie-die-geschätzte-höhe-der-östlichen-stufe-heraus--direktes-skript"></a>
#### 1. Finden Sie die geschätzte Höhe der östlichen Stufe heraus – direktes Skript

**Parameter und Ablauf:**

- Sechs Parameter: Original X/Y, angrenzendes X/Y, Karte und Original Z. nextZ ist die Höhe, nicht true/false.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
UO.Print("Candidate Z: " + Convert.ToString(nextZ));
```

<a name="uo-getnextstepz-2-reise-von-der-tatsächlichen-höhe-trennen-0--skriptfunktion"></a>
#### 2. Reise von der tatsächlichen Höhe trennen 0 – Skriptfunktion

**Parameter und Ablauf:**

- Der Anruf erfolgt nur, wenn eine bekannte Verbindung besteht. Zwischen Prüfen und Lesen kann die Verbindung verloren gehen; Z=0 ist immer noch kein Erfolgscode.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(Truth(UO.Connected()) == true))
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ());
        UO.Print("South candidate Z: " + Convert.ToString(z));
    }
    else
    {
        UO.Print("Character disconnected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getnextstepz-3-überprüfen-sie-den-nächsten-schritt-aus-der-aktuellen-höhe--skriptklasse"></a>
#### 3. Überprüfen Sie den nächsten Schritt aus der aktuellen Höhe – Skriptklasse

**Parameter und Ablauf:**

- Die Koordinaten der Quell- und Zielzellen werden getrennt übertragen. Das Ergebnis ist die erwartete Höhe, auch bei Hindernissen; Das Pass-Flag ergibt separat IsWorldCellPassable.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int z = UO.GetZ();
        int nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
        UO.Print($"Current height: {z}; next-step result: {nextZ}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getnextstepz-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getnextstepz-uogetnextstepzcurrx-curry-destx-desty-worldnum-currz--uogetnextstepzanyanyanyanyanyany"></a>
#### `UO.GetNextStepZ(currX, currY, destX, destY, worldNum, currZ)` — `UO.GetNextStepZ(Any,Any,Any,Any,Any,Any)`

**Parameter:** `currX` (Any), `currY` (Any), `destX` (Any), `destY` (Any), `worldNum` (Any), `currZ` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-12).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](DE-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeisonline): `bridge.IsOnline()`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(4)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](DE-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgecheckworldstep): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(5), Arg(2), Arg(3), Arg(4))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getnextstepz":

                {

                    if (bridge.IsOnline() == 0 || Arg(4) != bridge.WorldNumber)

                        return new InjectionValue(0);

                    int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(5), Arg(2), Arg(3), Arg(4));

                    return new InjectionValue(step.Length > 1 ? step[1] : Arg(5));

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getstaticart"></a>
## UO.GetStaticArt

[Українська](UO-Topic-world-geometry#uogetstaticart) · [Русский](RU-UO-Topic-world-geometry#uogetstaticart) · [English](EN-UO-Topic-world-geometry#uogetstaticart) · [Deutsch](DE-UO-Topic-world-geometry#uogetstaticart) · [Français](FR-UO-Topic-world-geometry#uogetstaticart) · [Italiano](IT-UO-Topic-world-geometry#uogetstaticart) · [Español](ES-UO-Topic-world-geometry#uogetstaticart) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetstaticart) · [日本語](JA-UO-Topic-world-geometry#uogetstaticart) · [한국어](KO-UO-Topic-world-geometry#uogetstaticart)

<a name="uo-getstaticart-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetStaticArt(object? objType, object? hue);
```

Ruft ein einzelnes Grafikbild aus den installierten Ultima Online-Grafikdateien ab und gibt es im BMP-Format im Speicher zurück. Nützlich, um Ihre Spielressourcen und Symbolgrößen zu überprüfen, die Pixelfarbe zu lesen und farbige Versionen eines Gegenstands zu vergleichen. Der Befehl selbst öffnet kein Fenster, speichert keine Datei und sucht nicht nach Elementen in der Welt.

<a name="uo-getstaticart-parameter"></a>
### Parameter

- `objType` – Obligatorische Grafik/type aus dem Abschnitt „Statische Kunst“: Ganzzahl 0..65535, eine Zeichenfolge mit dieser Nummer oder ein gespeicherter Name AddType. Zum Beispiel ist 0x0EED eine Kunst für einen Stapel Gold. Dabei handelt es sich nicht um die serial, die Karten-/Kachelkoordinate oder die Körperanimationsnummer des Elements. Um die Grafik eines geladenen Elements zu erhalten, übergeben Sie UO.GetType(item), wobei das Element sein serial ist. Wenn der numerische Wert type außerhalb des Bereichs liegt, ist das Ergebnis ein leeres Array. Ein unbekannter String-Name führt zu einem Konvertierungsfehler.
- `hue` – Obligatorischer ganzzahliger Farbwert: 0 – Originalfarben des Kunstwerks; Ein positiver Wert ist hue aus den Client-Dateien. Numerische Zeichenfolgen sind akzeptabel, einschließlich des Ergebnisses UO.GetColor(item). Der Wert ist auf den Bereich 0..65535 begrenzt: negativ wird zu 0, zu groß wird zu 65535. Hier bedeutet -1 KEINE Farbe. Die PartialHue-Flaggengrafik verwendet teilweise Farbgebung; für andere - vollständig. Das Ergebnis eines bestimmten hue hängt von der geladenen Farbtabelle ab.

<a name="uo-getstaticart-rückgabewert"></a>
### Rückgabewert

Array ist ein eindimensionales Array int, jedes Element 0..255 repräsentiert ein Byte der vollständigen BMP-Datei, beginnend mit dem Header. Indizierung mit 0. Es ist nicht bool, nicht ID, kein Pfad, kein Bitmap-Objekt und kein Farbarray RGB. Ein leeres Array bedeutet, dass die Zahl type ungültig ist, die Grafik fehlt oder die erforderlichen Spieldateien nicht geladen sind. Bevor Sie den Titel lesen, überprüfen Sie ArrayLength; Das leere Array ist nicht gleich der Zahl 0.

<a name="uo-getstaticart-verhalten"></a>
### Verhalten

- Es sind genau zwei Argumente erforderlich. Das Lesen erfolgt aus den lokalen Ressourcen des Clients, ohne dass eine Anfrage an den Server gestellt wird. Die Existenz eines Objekts in der Welt ist nicht erforderlich. Für mobile bedeutet eine Zahl aus GetType body; Hier adressiert dieselbe Nummer einen anderen Ressourcenabschnitt und liefert kein Bild der Charakteranimation.
- Ergebnisformat: unkomprimiertes 24-Bit BMP. Bytes [0]=66 und [1]=77 - BM; [2..5] – Größe der gesamten Datei; [10..13] – der Anfang der Pixel, jetzt 54; [14..17] – Größe des DIB-Headers, jetzt 40; [18..21] – Breite; [22..25] – positive Höhe; [26..27] - 1 Ebene; [28..29] - 24 Bit. Multibyte-Zahlen werden in Little-Endian geschrieben.
- Jedes Pixel belegt drei Bytes in der Reihenfolge B, G, R. Die Zeilen verlaufen von unten nach oben und werden mit null Bytes bis zu einem Vielfachen von 4 aufgefüllt. Stringlänge = Int((width * 3 + 3) / 4) * 4. Für XY-Koordinaten von der oberen linken Ecke aus gilt: Versatz = 54 + (Höhe – 1 – y) * Schritt + x * 3. Überprüfen Sie vor dem Zugriff die Grenzen und die Größe des Arrays.
- Die Transparenz der Originalgrafik bleibt nicht erhalten: BMP enthält hier kein Alpha. Der transparente Hintergrund wird schwarz und kann durch das Ergebnis nicht mehr vom ursprünglichen schwarzen Pixel unterschieden werden. Screenshot, Skalierung des Spielfensters, Licht, Sichtweite und Objektkoordinaten sind nicht beteiligt.
- Für jeden Aufruf wird ein Bildarray generiert. Wenn Sie Grafiken mehrmals benötigen, speichern Sie das Ergebnis in einer Variablen und verarbeiten Sie es erneut. Rufen Sie nicht das Laden/Färben für jedes Pixel innerhalb der Schleife auf. Die gleichen Parameter und unveränderten Dateien führen zum gleichen Ergebnis; Verschiedene hue sind nicht erforderlich, um jedes Pixel zu ändern, insbesondere bei PartialHue.
- Eine echte .bmp-Datei benötigt eine binäre Ausgabe der genauen Bytes ohne Textkodierung. Eine reguläre Datei.WriteLine oder JsonSave erstellt kein BMP. Die folgenden Beispiele verarbeiten das Array im Speicher und versprechen nicht das Vorhandensein einer nicht vorhandenen Datei.WriteBytes.

<a name="uo-getstaticart-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getstaticart-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetStaticArt(0x0EED, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstaticart-1-überprüfen-sie-die-symbolgröße-bevor-sie-es-selbst-bearbeiten--direktes-skript"></a>
#### 1. Überprüfen Sie die Symbolgröße, bevor Sie es selbst bearbeiten – direktes Skript

**Parameter und Ablauf:**

- ObjType=0x0EED wählt die Ressource aus, Hue=0 belässt die Originalfarben. Das Array wird überprüft, bevor die Offsets 18 und 22 gelesen werden. 64 ist die eigene Grenze des Beispiels, keine Befehlsgrenze.
- ArtSizeField ist eine benutzerdefinierte Funktion C#, kein UO-Befehl. Fügt vier Bytes mit den Gewichtungen 1, 256, 65536, 16777216 hinzu. Das Skript hilft Ihnen bei der Auswahl der Größe Ihrer Zelle. Erzeugt nicht automatisch ein Kaugummi.

```csharp
var bmp = UO.GetStaticArt(0x0EED, 0);
if (Truth(ArrayLength(bmp) < 54))
{
    UO.Print("Gold art is unavailable");
    return null;
}
var width = ArtSizeField(bmp, 18);
var height = ArtSizeField(bmp, 22);
if (Truth(width > 64) || Truth(height > 64))
{
    UO.Print("Use a larger cell for this icon");
    return null;
}
UO.Print("Icon fits: " + Convert.ToString(width) + " x " + Convert.ToString(height));

dynamic ArtSizeField(dynamic bytes, dynamic offset)
{
    return bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstaticart-2-berechnen-sie-rgb-eines-pixels-unter-berücksichtigung-der-invertierten-linien-bmp--skriptfunktion"></a>
#### 2. Berechnen Sie RGB eines Pixels unter Berücksichtigung der invertierten Linien BMP – Skriptfunktion

**Parameter und Ablauf:**

- GetStaticArt gibt BMP zurück; ArtPixelRGB ist eine separate Beispielfunktion für dieses Format. x=0,y=0 bedeutet das obere linke Pixel des Bildes, nicht die Weltkoordinaten. Der Ersatz height-1-y ist aufgrund der Reihenfolge der Zeilen von unten nach oben erforderlich.
- Die Funktion gibt RGB int 0..16777215 zurück und verwendet -1 nur als Indikator für das Fehlen eines Pixels. Schwarz 0 ist eine gültige Farbe, nicht false und kein Fehler. Daher ist der Test für rgb < 0 getrennt vom Test für rgb = 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bmp = UO.GetStaticArt(0x0EED, 0);
    var rgb = ArtPixelRGB(bmp, 0, 0);
    if (Truth(rgb < 0))
    {
        UO.Print("No pixel at this position");
        return null;
    }

    if (Truth(rgb == 0))
    {
        UO.Print("Black pixel: may also be the original transparent background");
    }

    return null;
}

dynamic ArtPixelRGB(dynamic bmp, dynamic x, dynamic y)
{
    if (Truth(ArrayLength(bmp) < 54))
    {
        return -1;
    }

    var width = bmp[18] + bmp[19] * 256 + bmp[20] * 65536 + bmp[21] * 16777216;
    var height = bmp[22] + bmp[23] * 256 + bmp[24] * 65536 + bmp[25] * 16777216;
    if (Truth(x < 0) || Truth(y < 0) || Truth(x >= width) || Truth(y >= height))
    {
        return -1;
    }

    var stride = Math.Floor((width * 3 + 3) / 4) * 4;
    var offset = 54 + (height - 1 - y) * stride + x * 3;
    if (Truth(offset + 2 >= ArrayLength(bmp)))
    {
        return -1;
    }

    return bmp[offset + 2] * 65536 + bmp[offset + 1] * 256 + bmp[offset];
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstaticart-3-vergleichen-sie-original--und-farbversionen-derselben-kunst-skript-klasse"></a>
#### 3. Vergleichen Sie Original- und Farbversionen derselben Kunst-Skript-Klasse

**Parameter und Ablauf:**

- 0x1F03 – Grafische Roben; 0 und 0x0044 sind die ursprünglichen und ausgewählten hue. Die gleiche Grafik ergibt die gleichen Abmessungen. Wenn das Ergebnis leer ist, beginnt der Vergleich nicht.
- Geändert zählt verschiedene Bytes von Farbkanälen, nicht Objekte oder die Anzahl der Pixel. Ein Pixel kann bis zu drei Bytes verändern. PartialHue, Farbtabelle und Originalfarben können Teile oder das gesamte Bild gleich lassen; Dies ist kein Beweis für einen Teamfehler.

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
        var original = UO.GetStaticArt(0x1F03, 0);
        var colored = UO.GetStaticArt(0x1F03, 0x0044);
        var size = ArrayLength(original);
        if (Truth(size < 54) || Truth(size != ArrayLength(colored)))
        {
            UO.Print("Cannot compare these art resources");
            return null;
        }

        var changed = 0;
        for (int offset = (int)(54); offset <= size - 1; offset += (int)(1))
        {
            if (Truth(original[offset] != colored[offset]))
            {
                changed = changed + 1;
            }
        }

        if (Truth(changed == 0))
        {
            UO.Print("This hue did not change the exported bytes");
        }
        else
        {
            UO.Print("Changed color bytes: " + Convert.ToString(changed));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getstaticart-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getstaticart-uogetstaticartobjtype-hue--uogetstaticartanyany"></a>
#### `UO.GetStaticArt(objType, hue)` — `UO.GetStaticArt(Any,Any)`

**Parameter:** `objType` (Any), `hue` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticArt`](DE-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgegetstaticart): `bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getstaticart":

                    return new InjectionValue(bridge.GetStaticArt(ResolveType(arguments[0]), Arg(1)).Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getstatictileat"></a>
## UO.GetStaticTileAt

[Українська](UO-Topic-world-geometry#uogetstatictileat) · [Русский](RU-UO-Topic-world-geometry#uogetstatictileat) · [English](EN-UO-Topic-world-geometry#uogetstatictileat) · [Deutsch](DE-UO-Topic-world-geometry#uogetstatictileat) · [Français](FR-UO-Topic-world-geometry#uogetstatictileat) · [Italiano](IT-UO-Topic-world-geometry#uogetstatictileat) · [Español](ES-UO-Topic-world-geometry#uogetstatictileat) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetstatictileat) · [日本語](JA-UO-Topic-world-geometry#uogetstatictileat) · [한국어](KO-UO-Topic-world-geometry#uogetstatictileat)

<a name="uo-getstatictileat-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetStaticTileAt(object? x, object? y, object? index);
dynamic UO.GetStaticTileAt(object? x, object? y, object? map, object? index);
```

Gibt einen erweiterten Datensatz eines Datensatzes über dem Boden der ausgewählten Zelle zurück.

<a name="uo-getstatictileat-parameter"></a>
### Parameter

- `x` – X-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `y` – Y-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `map` – Kartennummer. Wenn dieses Argument im ausgewählten Formular nicht vorhanden ist, wird die aktuelle Karte verwendet. Der echte Client liest nur Kacheln aus der aktuell geladenen Karte.
- `index` – Die Sequenznummer des Datensatzes in den Ergebnissen GetStaticTiles, beginnend mit 0. Dies ist nicht graphic, nicht Z und keine Ausrüstungsschicht. In der Form von 3-Argumenten kommt der Index an dritter Stelle; in Form von 4 Argumenten, drittes Map, vierter Index.

<a name="uo-getstatictileat-rückgabewert"></a>
### Rückgabewert

Array von 11-Feldern eines Datensatzes; Indizes beginnen mit 0:

- `[0] kind` — string: „land“, „static“ oder „object“.
- `[1] serial` - int: serial dynamisches Element; für Land/statisch ist 0.
- `[2] graphic` - int: type Grafiken.
- `[3] x`, `[4] y` - int: Weltkoordinaten der Zelle.
- `[5] z` - int: die Höhe der Basis in der Welt.
- `[6] hue` - int: Farbe, in Bodennähe 0.
- `[7] flags` – int: niedrige 32 Bits der Tiledata-Flags.
- `[8] name` - string: Name aus Kacheldaten.
- `[9] layer` - int: Ausrüstungsschicht aus Tiledata, in Bodennähe 0; kein statischer Index.
- `[10] height` - int: Höhe graphic aus Kacheldaten, bodennah 0; nicht die Koordinate Z.

Ein leeres Array `[]` bedeutet keinen Eintrag oder eine unzugängliche Karte/Zelle. Für GetStaticTileAt erzeugt ein negativer/zu großer Index auch `[]`; Der Indexüberlauf wählt nicht den Eintrag einer anderen Person aus.

<a name="uo-getstatictileat-verhalten"></a>
### Verhalten

- Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben sofort ein leeres Array ohne eine solche Meldung zurück.
- Array-Indizes beginnen mit 0. Überprüfen Sie ArrayLength, bevor Sie das Feld lesen. Z steht für Welthöhe; Layer ist die Geräteeigenschaft aus Tiledata und Index ist die Seriennummer des Zelleneintrags.

<a name="uo-getstatictileat-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getstatictileat-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictileat-1-lesen-sie-type-z-und-schichten-sie-sie-separat--direktes-skript"></a>
#### 1. Lesen Sie type, Z und schichten Sie sie separat – direktes Skript

**Parameter und Ablauf:**

- x/y – Zeichenposition; Die Karte wird automatisch abgesenkt und ausgewählt. Für GetStaticTileAt bedeutet index=0 den ersten Eintrag.
- Die Felder [2], [5], [9] haben unterschiedliche Bedeutungen; Alle sind schreibgeschützt, nachdem die Länge von 11 überprüft wurde.

```csharp
var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictileat-2-name-und-höhe-abrufen-graphic--skriptfunktion"></a>
#### 2. Name und Höhe abrufen graphic – Skriptfunktion

**Parameter und Ablauf:**

- Es werden die gleichen Koordinaten verwendet; GetStaticTileAt liest index=0.
- Tile[8] ist die Titelzeichenfolge, Tile[10] ist die Höhendimension aus Tiledata, nicht die Z-Basis.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictileat-3-ziel-durch-type-und-koordinaten-vorbereiten--szenarioklasse"></a>
#### 3. Ziel durch type und Koordinaten vorbereiten – Szenarioklasse

**Parameter und Ablauf:**

- WaitTargetTile empfängt graphic, x, y, z aus den Feldern 2…5.
- Dies ist nur eine Vorbereitung für das nächste Ziel. Das Beispiel löst kein Werkzeug oder Zauber aus. serial=0 für Statik sollte nicht als ID des Elements übergeben werden.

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
        var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getstatictileat-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getstatictileat-uogetstatictileatx-y-index--uogetstatictileatanyanyany"></a>
#### `UO.GetStaticTileAt(x, y, index)` — `UO.GetStaticTileAt(Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `index` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](DE-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuogetstatictileat).
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](DE-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuogetstatictileat): `GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue index)

            => GetStaticTileAt(x, y, new InjectionValue(bridge.WorldNumber), index);
```

<a name="uo-getstatictileat-uogetstatictileatx-y-map-index--uogetstatictileatanyanyanyany"></a>
#### `UO.GetStaticTileAt(x, y, map, index)` — `UO.GetStaticTileAt(Any,Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `map` (Any), `index` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTileAt`](DE-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuogetstatictileat).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](DE-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetstatictiles): `bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuobuildworldtilerecord): `BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTileAt(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue index)

        {

            int cellX = NumberConversions.ToInt(x);

            int cellY = NumberConversions.ToInt(y);

            int[] statics = bridge.GetStaticTiles(cellX, cellY, NumberConversions.ToInt(map)) ?? Array.Empty<int>();

            int tileIndex = NumberConversions.ToInt(index);

            if (tileIndex < 0 || tileIndex >= statics.Length / 3)

                return new InjectionValue(Array.Empty<InjectionValue>());

            int offset = tileIndex * 3;

            return offset + 2 < statics.Length

                ? BuildWorldTileRecord("static", 0, statics[offset], cellX, cellY, statics[offset + 1], statics[offset + 2], 1)

                : new InjectionValue(Array.Empty<InjectionValue>());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getstatictiledata"></a>
## UO.GetStaticTileData

[Українська](UO-Topic-world-geometry#uogetstatictiledata) · [Русский](RU-UO-Topic-world-geometry#uogetstatictiledata) · [English](EN-UO-Topic-world-geometry#uogetstatictiledata) · [Deutsch](DE-UO-Topic-world-geometry#uogetstatictiledata) · [Français](FR-UO-Topic-world-geometry#uogetstatictiledata) · [Italiano](IT-UO-Topic-world-geometry#uogetstatictiledata) · [Español](ES-UO-Topic-world-geometry#uogetstatictiledata) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetstatictiledata) · [日本語](JA-UO-Topic-world-geometry#uogetstatictiledata) · [한국어](KO-UO-Topic-world-geometry#uogetstatictiledata)

<a name="uo-getstatictiledata-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetStaticTileData(object? tile);
```

Liest den statischen erweiterten Referenzeintrag graphic aus Tiledata.

<a name="uo-getstatictiledata-parameter"></a>
### Parameter

- `tile` ist ein Grafik-/type-Eintrag, nicht serial und kein Index innerhalb einer Zelle. Die statische Tabelle wird durch den Befehlsnamen selbst ausgewählt.

<a name="uo-getstatictiledata-rückgabewert"></a>
### Rückgabewert

Array von 17-Feldern für gültiges graphic. Alle Felder int außer Name (string):

- `[0] graphic` — graphic/type Datensätze.
- `[1] flags` – niederwertige 32 Flag-Bits.
- `[2] name` – Name aus Kacheldaten (string).
- `[3] weight` – Gewichtung aus Kacheldaten.
- `[4] layer` – Nummer der Ausrüstungsebene.
- `[5] count` ist das Count-Feld aus Tiledata, nicht die Anzahl der Artikel auf der Welt.
- `[6] animId` - ID Animationen.
- `[7] hue` — hue aus Kacheldaten.
- `[8] lightIndex` — Index der Lichtquelle.
- `[9] height` – Höhe graphic, nicht Welthöhe Z.
- `[10] wet` — 1 bei Nasseinbau, sonst 0.
- `[11] impassable` — 1 wenn unpassierbar, sonst 0.
- `[12] surface` — 1 wenn Oberfläche, sonst 0.
- `[13] foliage` — 1 wenn Laub, sonst 0.
- `[14] door` — 1 wenn Tür, sonst 0.
- `[15] wall` — 1 wenn Wand, sonst 0.
- `[16] container` — 1 wenn Container, sonst 0.

Für ein ungültiges graphic gibt es keine Referenzeigenschaften: Es wird ein kurzes Array `[переданный graphic, 0, ""]` zurückgegeben. Überprüfen Sie die vollständige Länge, bevor Sie die Eigenschaften lesen. Dies ist kein Pascal-Datensatz oder eine Liste von Objekten.

<a name="uo-getstatictiledata-verhalten"></a>
### Verhalten

- Der Befehl liest Kacheldaten und erfordert kein Element mit diesem graphic in der Welt. Flags beschreiben die Ressource; Das Ergebnis ersetzt keine vollständige Routenprüfung.

<a name="uo-getstatictiledata-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getstatictiledata-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetStaticTileData(0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictiledata-1-eintragsnamen-lesen--direktes-skript"></a>
#### 1. Eintragsnamen lesen – direktes Skript

**Parameter und Ablauf:**

- Tile ist der numerische graphic der ausgewählten Tabelle.
- data[2] enthält den Namen. Die Längenprüfung trennt einen vollständigen Eintrag von einem kurzen Eintrag eines ungültigen graphic.

```csharp
var data = UO.GetStaticTileData(0x0CCA);
if (Truth(ArrayLength(data) == 17))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictiledata-2-überprüfen-sie-einzelne-boolesche-flags--skriptfunktion"></a>
#### 2. Überprüfen Sie einzelne boolesche Flags – Skriptfunktion

**Parameter und Ablauf:**

- data[11] ist ein separates unpassierbares Feld: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt).
- Bei dieser Prüfung werden andere Objekte in der Zelle oder die Fähigkeiten des Charakters nicht berücksichtigt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var data = UO.GetStaticTileData(0x0CCA);
    if (Truth(ArrayLength(data) == 17))
    {
        if (Truth(data[11]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictiledata-3-drucken-sie-graphic-und-die-allgemeine-flag-maske--skriptklasse"></a>
#### 3. Drucken Sie graphic und die allgemeine Flag-Maske – Skriptklasse

**Parameter und Ablauf:**

- data[0] wiederholt das übertragene graphic, data[1] ist eine allgemeine Flag-Maske.
- Die Maske kann mehrere Bits gleichzeitig enthalten; sein numerischer Wert ist nicht serial.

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
        var data = UO.GetStaticTileData(0x0CCA);
        if (Truth(ArrayLength(data) == 17))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getstatictiledata-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getstatictiledata-uogetstatictiledatatile--uogetstatictiledataany"></a>
#### `UO.GetStaticTileData(tile)` — `UO.GetStaticTileData(Any)`

**Parameter:** `tile` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-12).
- [`InjectionScript.Runtime.InjectionApiUO.BuildTileData`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuobuildtiledata): `BuildTileData(1, Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getstatictiledata":

                    return BuildTileData(1, Arg(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getstatictiles"></a>
## UO.GetStaticTiles

[Українська](UO-Topic-world-geometry#uogetstatictiles) · [Русский](RU-UO-Topic-world-geometry#uogetstatictiles) · [English](EN-UO-Topic-world-geometry#uogetstatictiles) · [Deutsch](DE-UO-Topic-world-geometry#uogetstatictiles) · [Français](FR-UO-Topic-world-geometry#uogetstatictiles) · [Italiano](IT-UO-Topic-world-geometry#uogetstatictiles) · [Español](ES-UO-Topic-world-geometry#uogetstatictiles) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetstatictiles) · [日本語](JA-UO-Topic-world-geometry#uogetstatictiles) · [한국어](KO-UO-Topic-world-geometry#uogetstatictiles)

<a name="uo-getstatictiles-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetStaticTiles(object? x, object? y, object? map);
```

Liest Einträge über dem Boden in einer Zelle der aktuellen Karte.

<a name="uo-getstatictiles-parameter"></a>
### Parameter

- `x` – X-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `y` – Y-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `map` – Kartennummer. Wenn dieses Argument im ausgewählten Formular nicht vorhanden ist, wird die aktuelle Karte verwendet. Der echte Client liest nur Kacheln aus der aktuell geladenen Karte.

<a name="uo-getstatictiles-rückgabewert"></a>
### Rückgabewert

Array ist eine flache Folge von int-Tripeln `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. Die Anzahl der Einträge entspricht der Länge des Arrays / 3. Für die i-Notation steht graphic in `[i*3]`, Z in `[i*3+1]`, hue in `[i*3+2]`. Ein leeres Array bedeutet keine Einträge oder eine unzugängliche Karte/Zelle. Seriennummer und Layernummer werden hier nicht zurückgegeben.

<a name="uo-getstatictiles-verhalten"></a>
### Verhalten

- Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben sofort ein leeres Array ohne eine solche Meldung zurück.
- Array-Indizes beginnen mit 0. Überprüfen Sie ArrayLength, bevor Sie das Feld lesen. Z steht für Welthöhe; Layer ist die Geräteeigenschaft aus Tiledata und Index ist die Seriennummer des Zelleneintrags.
- Die aktuelle Bridge listet statische, Multi- und Weltelemente in der Zellkette auf. Der Name des Befehls beschränkt das Ergebnis nicht ausschließlich auf statics.mul-Einträge. Die Kettenreihenfolge garantiert keine Z-Sortierung.

<a name="uo-getstatictiles-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getstatictiles-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictiles-1-zelldatensätze-zählen--direktes-skript"></a>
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

<a name="uo-getstatictiles-2-schleife-durch-graphic-und-die-höhe-aller-einträge--skriptfunktion"></a>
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

<a name="uo-getstatictiles-3-lesen-sie-hue-des-ersten-eintrags--skriptklasse"></a>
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
<a name="uo-getstatictiles-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getstatictiles-uogetstatictilesx-y-map--uogetstatictilesanyanyany"></a>
#### `UO.GetStaticTiles(x, y, map)` — `UO.GetStaticTiles(Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `map` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetStaticTiles`](DE-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuogetstatictiles).
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](DE-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuotoarray): `ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetStaticTiles`](DE-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegetstatictiles): `bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)

            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getstatictilesarray"></a>
## UO.GetStaticTilesArray

[Українська](UO-Topic-world-geometry#uogetstatictilesarray) · [Русский](RU-UO-Topic-world-geometry#uogetstatictilesarray) · [English](EN-UO-Topic-world-geometry#uogetstatictilesarray) · [Deutsch](DE-UO-Topic-world-geometry#uogetstatictilesarray) · [Français](FR-UO-Topic-world-geometry#uogetstatictilesarray) · [Italiano](IT-UO-Topic-world-geometry#uogetstatictilesarray) · [Español](ES-UO-Topic-world-geometry#uogetstatictilesarray) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetstatictilesarray) · [日本語](JA-UO-Topic-world-geometry#uogetstatictilesarray) · [한국어](KO-UO-Topic-world-geometry#uogetstatictilesarray)

<a name="uo-getstatictilesarray-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetStaticTilesArray(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileType);
```

Sucht nach statischen/Multi-/Item-Einträgen nach graphic/type in einem Rechteck.

<a name="uo-getstatictilesarray-parameter"></a>
### Parameter

- `xmin` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `ymin` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `xmax` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `ymax` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `worldNum` – Karte/Facette 0..255; Verwenden Sie UO.WorldNum(). Eine andere Karte ergibt ein leeres Array. Wenn sich die Karte zwischen den Blöcken ändert, wird das Teilergebnis verworfen.
- `tileType` – Eine graphic/type-Kachel, normalerweise 0..65535; das ist nicht serial. 0 ist das genaue graphic 0, -1 bedeutet kein type. Ein nicht übereinstimmendes type führt zu einem leeren Ergebnis.

<a name="uo-getstatictilesarray-rückgabewert"></a>
### Rückgabewert

Array-Einträge [graphic, X, Y, Z, hue]; alle Felder int. graphic – type, Z – Basis, hue – Farbe. Mehrere Zelleneinträge bleiben getrennt. Keine Übereinstimmungen: leeres Array. Die Menge ist ArrayLength(Ergebnis), nicht das Ergebnis selbst. Indizes beginnen mit 0. Dies ist kein bool-, serial- oder Pascal-Datensatz; Es gibt keinen siebten Ausgabeparameter.

<a name="uo-getstatictilesarray-verhalten"></a>
### Verhalten

- Lokale Daten werden gelesen. Die Suche ändert FindItem/FindCount nicht und führt keinen Verschiebungs-, Ziel- oder Netzwerkbefehl aus.
- Reihenfolge: X aufsteigend, innerhalb von X - Y aufsteigend. Aufzeichnungen einer Zelle bewahren die Reihenfolge der Brücke; Es ist nicht nach Entfernung oder Höhe sortiert.
- Die Suche wird in Blöcken von bis zu 32 Zellen mit einem Softbudget von etwa 1 ms verarbeitet. Die Stornierung wird zwischen den Portionen überprüft. Eine komplexe Zellen- oder Kaltablesung kann das Budget sprengen. Es ist besser, eine große Fläche zu unterteilen; Beim Lesen kann sich die Welt verändern.
- Der Static-Zweig des aktuellen Kunden umfasst Static, Multi und Item aus der Zelle, einschließlich geladener Items auf dem Boden; Land und Mobil sind nicht enthalten. Es ist umfangreicher als die klassische Auswahl nur statischer Dateien.

<a name="uo-getstatictilesarray-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getstatictilesarray-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetStaticTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictilesarray-1-suche-in-der-nähe-eines-zeichens--direktes-skript"></a>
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

<a name="uo-getstatictilesarray-2-winkel-neu-angeordnet-und-ausgabe-aller-felder--script-funktion"></a>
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

<a name="uo-getstatictilesarray-3-erneute-abfrage-mit-wiederholungslimit--skriptklasse"></a>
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
<a name="uo-getstatictilesarray-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getstatictilesarray-uogetstatictilesarrayxmin-ymin-xmax-ymax-worldnum-tiletype--uogetstatictilesarrayanyanyanyanyanyany"></a>
#### `UO.GetStaticTilesArray(xmin, ymin, xmax, ymax, worldNum, tileType)` — `UO.GetStaticTilesArray(Any,Any,Any,Any,Any,Any)`

**Parameter:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileType` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-17).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](DE-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuofindportabletiles): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarray":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }, true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getstatictilesarrayex"></a>
## UO.GetStaticTilesArrayEx

[Українська](UO-Topic-world-geometry#uogetstatictilesarrayex) · [Русский](RU-UO-Topic-world-geometry#uogetstatictilesarrayex) · [English](EN-UO-Topic-world-geometry#uogetstatictilesarrayex) · [Deutsch](DE-UO-Topic-world-geometry#uogetstatictilesarrayex) · [Français](FR-UO-Topic-world-geometry#uogetstatictilesarrayex) · [Italiano](IT-UO-Topic-world-geometry#uogetstatictilesarrayex) · [Español](ES-UO-Topic-world-geometry#uogetstatictilesarrayex) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetstatictilesarrayex) · [日本語](JA-UO-Topic-world-geometry#uogetstatictilesarrayex) · [한국어](KO-UO-Topic-world-geometry#uogetstatictilesarrayex)

<a name="uo-getstatictilesarrayex-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetStaticTilesArrayEx(object? xmin, object? ymin, object? xmax, object? ymax, object? worldNum, object? tileTypes);
```

Sucht nach statischen/Multi-/Item-Einträgen nach graphic/type in einem Rechteck.

<a name="uo-getstatictilesarrayex-parameter"></a>
### Parameter

- `xmin` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `ymin` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `xmax` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `ymax` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `worldNum` – Karte/Facette 0..255; Verwenden Sie UO.WorldNum(). Eine andere Karte ergibt ein leeres Array. Wenn sich die Karte zwischen den Blöcken ändert, wird das Teilergebnis verworfen.
- `tileTypes` – Array aus numerischen graphic/type; jedes passende type wird eingeschaltet. Durch das Wiederholen von type werden keine Einträge dupliziert. Der Skalar wird auch als eins type angenommen. Leeres Array bedeutet alles type; Ein Array von einem 0 durchsucht nur 0.

<a name="uo-getstatictilesarrayex-rückgabewert"></a>
### Rückgabewert

Array-Einträge [graphic, X, Y, Z, hue]; alle Felder int. graphic – type, Z – Basis, hue – Farbe. Mehrere Zelleneinträge bleiben getrennt. Keine Übereinstimmungen: leeres Array. Die Menge ist ArrayLength(Ergebnis), nicht das Ergebnis selbst. Indizes beginnen mit 0. Dies ist kein bool-, serial- oder Pascal-Datensatz; Es gibt keinen siebten Ausgabeparameter.

<a name="uo-getstatictilesarrayex-verhalten"></a>
### Verhalten

- Lokale Daten werden gelesen. Die Suche ändert FindItem/FindCount nicht und führt keinen Verschiebungs-, Ziel- oder Netzwerkbefehl aus.
- Reihenfolge: X aufsteigend, innerhalb von X - Y aufsteigend. Aufzeichnungen einer Zelle bewahren die Reihenfolge der Brücke; Es ist nicht nach Entfernung oder Höhe sortiert.
- Die Suche wird in Blöcken von bis zu 32 Zellen mit einem Softbudget von etwa 1 ms verarbeitet. Die Stornierung wird zwischen den Portionen überprüft. Eine komplexe Zellen- oder Kaltablesung kann das Budget sprengen. Es ist besser, eine große Fläche zu unterteilen; Beim Lesen kann sich die Welt verändern.
- Der Static-Zweig des aktuellen Kunden umfasst Static, Multi und Item aus der Zelle, einschließlich geladener Items auf dem Boden; Land und Mobil sind nicht enthalten. Es ist umfangreicher als die klassische Auswahl nur statischer Dateien.

<a name="uo-getstatictilesarrayex-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getstatictilesarrayex-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetStaticTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0CCA });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictilesarrayex-1-suche-in-der-nähe-eines-zeichens--direktes-skript"></a>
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

<a name="uo-getstatictilesarrayex-2-winkel-neu-angeordnet-und-ausgabe-aller-felder--script-funktion"></a>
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

<a name="uo-getstatictilesarrayex-3-erneute-abfrage-mit-wiederholungslimit--skriptklasse"></a>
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
<a name="uo-getstatictilesarrayex-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getstatictilesarrayex-uogetstatictilesarrayexxmin-ymin-xmax-ymax-worldnum-tiletypes--uogetstatictilesarrayexanyanyanyanyanyany"></a>
#### `UO.GetStaticTilesArrayEx(xmin, ymin, xmax, ymax, worldNum, tileTypes)` — `UO.GetStaticTilesArrayEx(Any,Any,Any,Any,Any,Any)`

**Parameter:** `xmin` (Any), `ymin` (Any), `xmax` (Any), `ymax` (Any), `worldNum` (Any), `tileTypes` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-13).
- [`InjectionScript.Runtime.InjectionApiUO.FindPortableTiles`](DE-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuofindportabletiles): `FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](DE-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarrayarg): `ArrayArg(5)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getstatictilesarrayex":

                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), ArrayArg(5), true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getsurfacez"></a>
## UO.GetSurfaceZ

[Українська](UO-Topic-world-geometry#uogetsurfacez) · [Русский](RU-UO-Topic-world-geometry#uogetsurfacez) · [English](EN-UO-Topic-world-geometry#uogetsurfacez) · [Deutsch](DE-UO-Topic-world-geometry#uogetsurfacez) · [Français](FR-UO-Topic-world-geometry#uogetsurfacez) · [Italiano](IT-UO-Topic-world-geometry#uogetsurfacez) · [Español](ES-UO-Topic-world-geometry#uogetsurfacez) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetsurfacez) · [日本語](JA-UO-Topic-world-geometry#uogetsurfacez) · [한국어](KO-UO-Topic-world-geometry#uogetsurfacez)

<a name="uo-getsurfacez-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetSurfaceZ(object? x, object? y, object? worldNum);
```

Liest die durchschnittliche Höhe der Bodenoberfläche in einer Zelle.

<a name="uo-getsurfacez-parameter"></a>
### Parameter

- `x` – Weltkoordinate X der Zelle der aktuellen Karte, nicht die Position im Gump.
- `y` — Welt-Y-Koordinate der aktuellen Kartenzelle.
- `worldNum` – Karten-/Facettennummer; Verwenden Sie UO.WorldNum(). Es wird nur die aktuell geladene Karte gelesen.

<a name="uo-getsurfacez-rückgabewert"></a>
### Rückgabewert

int – Land.AverageZ, einschließlich negativer Höhe und 0. Wenn keine Karte/Boden vorhanden ist oder die Karte nicht übereinstimmt, wird 0 zurückgegeben, sodass dieser Wert fehlende Daten nicht von der wahren Höhe 0 unterscheidet. Es handelt sich nicht um bool, den Boden oder die Höhe der nächstgelegenen Statik.

<a name="uo-getsurfacez-verhalten"></a>
### Verhalten

- Der Befehl liest die lokale Karte und löst keine Bewegung oder ein Ziel aus. Eine Zelle außerhalb der Kartengröße wird nicht durch eine Zelle in einer angrenzenden Spalte ersetzt.
- Die Höhe von Z, graphic/type, die Farbe von hue, Flaggen und Ausrüstungsebene haben unterschiedliche Bedeutungen. Null graphic oder Z=0 können gültige Daten sein; Überprüfen Sie das Ergebnisformular.

<a name="uo-getsurfacez-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getsurfacez-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetSurfaceZ(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getsurfacez-1-durchschnittliche-höhe-unter-dem-zeichen--direktes-skript"></a>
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

<a name="uo-getsurfacez-2-überprüfen-sie-vor-dem-lesen-die-bodenverfügbarkeit--skriptfunktion"></a>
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

<a name="uo-getsurfacez-3-änderung-der-durchschnittlichen-höhe-nach-osten-anzeigen--szenarioklasse"></a>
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
<a name="uo-getsurfacez-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getsurfacez-uogetsurfacezx-y-worldnum--uogetsurfacezanyanyany"></a>
#### `UO.GetSurfaceZ(x, y, worldNum)` — `UO.GetSurfaceZ(Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `worldNum` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSurfaceZ`](DE-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgegetsurfacez): `bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getsurfacez":

                    return new InjectionValue(bridge.GetSurfaceZ(Arg(0), Arg(1), Arg(2)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gettileflags"></a>
## UO.GetTileFlags

[Українська](UO-Topic-world-geometry#uogettileflags) · [Русский](RU-UO-Topic-world-geometry#uogettileflags) · [English](EN-UO-Topic-world-geometry#uogettileflags) · [Deutsch](DE-UO-Topic-world-geometry#uogettileflags) · [Français](FR-UO-Topic-world-geometry#uogettileflags) · [Italiano](IT-UO-Topic-world-geometry#uogettileflags) · [Español](ES-UO-Topic-world-geometry#uogettileflags) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogettileflags) · [日本語](JA-UO-Topic-world-geometry#uogettileflags) · [한국어](KO-UO-Topic-world-geometry#uogettileflags)

<a name="uo-gettileflags-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetTileFlags(object? group, object? tileId);
```

Liest die Eigenschaftsbitmaske graphic aus dem Tiledata-Eintrag.

<a name="uo-gettileflags-parameter"></a>
### Parameter

- `group` - 0 - Landtabelle; 1 – Tabelle der statischen graphic. Die Implementierung betrachtet jede Gruppe ungleich Null als zweite Tabelle; Verwenden Sie 0 oder 1.
- `tileId` – Grafik-/type-Einträge in Kacheldaten, normalerweise die ganze Zahl 0…65535. Dies ist nicht das serial eines Objekts oder ein Index der Statik innerhalb einer Zelle.

<a name="uo-gettileflags-rückgabewert"></a>
### Rückgabewert

int – niedrige 32 Bits der Tiledata-Flags. Das höchstwertige gesetzte Bit führt zu einer Zahl mit negativem Vorzeichen. 0 bedeutet das Fehlen dieser Flags oder ungültiges tileId; Dies ist kein eigenständiges Fehlerzeichen und kein bool. Es können mehrere Eigenschaften gleichzeitig festgelegt werden.

<a name="uo-gettileflags-verhalten"></a>
### Verhalten

- Dieser Befehl liest den Referenzeintrag graphic; Weltkoordinaten werden nicht benötigt. group=0 und group=1 wählen verschiedene Tabellen aus, auch wenn tileId gleich ist.
- Die Eigenschaft wird aus den graphic-Daten gelesen, nicht aus dem aktuellen Status eines bestimmten Elements.

<a name="uo-gettileflags-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-gettileflags-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetTileFlags(1, 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettileflags-1-eigenschaft-des-bekannten-statischen-graphic-lesen--direktes-skript"></a>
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

<a name="uo-gettileflags-2-eigenschaft-graphic-eines-gefundenen-objekts-lesen--skriptfunktion"></a>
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

<a name="uo-gettileflags-3-lesen-sie-die-eigenschaft-des-bodens-unter-der-charakter-szenario-klasse"></a>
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
<a name="uo-gettileflags-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-gettileflags-uogettileflagsgroup-tileid--uogettileflagsanyany"></a>
#### `UO.GetTileFlags(group, tileId)` — `UO.GetTileFlags(Any,Any)`

**Parameter:** `group` (Any), `tileId` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileFlags`](DE-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuogettileflags).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileFlags`](DE-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgegettileflags): `bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(group)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)

            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gettileheight"></a>
## UO.GetTileHeight

[Українська](UO-Topic-world-geometry#uogettileheight) · [Русский](RU-UO-Topic-world-geometry#uogettileheight) · [English](EN-UO-Topic-world-geometry#uogettileheight) · [Deutsch](DE-UO-Topic-world-geometry#uogettileheight) · [Français](FR-UO-Topic-world-geometry#uogettileheight) · [Italiano](IT-UO-Topic-world-geometry#uogettileheight) · [Español](ES-UO-Topic-world-geometry#uogettileheight) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogettileheight) · [日本語](JA-UO-Topic-world-geometry#uogettileheight) · [한국어](KO-UO-Topic-world-geometry#uogettileheight)

<a name="uo-gettileheight-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetTileHeight(object? group, object? tileId);
```

Liest die Höhe graphic aus dem Tiledata-Eintrag.

<a name="uo-gettileheight-parameter"></a>
### Parameter

- `group` - 0 - Landtabelle; 1 – Tabelle der statischen graphic. Die Implementierung betrachtet jede Gruppe ungleich Null als zweite Tabelle; Verwenden Sie 0 oder 1.
- `tileId` – Grafik-/type-Einträge in Kacheldaten, normalerweise die ganze Zahl 0…65535. Dies ist nicht das serial eines Objekts oder ein Index der Statik innerhalb einer Zelle.

<a name="uo-gettileheight-rückgabewert"></a>
### Rückgabewert

int ist die Höhe der Grafik in Z-Einheiten aus Tiledata. Dies ist die Höhengröße der Grafik, nicht die Weltkoordinate ihrer Basis Z. Für Boden, fehlende Eingabe oder Nullhöhe wird 0 zurückgegeben. Die Höhe allein beweist noch nicht die Geländegängigkeit.

<a name="uo-gettileheight-verhalten"></a>
### Verhalten

- Dieser Befehl liest den Referenzeintrag graphic; Weltkoordinaten werden nicht benötigt. group=0 und group=1 wählen verschiedene Tabellen aus, auch wenn tileId gleich ist.
- Die Eigenschaft wird aus den graphic-Daten gelesen, nicht aus dem aktuellen Status eines bestimmten Elements.

<a name="uo-gettileheight-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-gettileheight-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetTileHeight(1, 0x0CCA);
UO.Print("GetTileHeight: " + Convert.ToString(result));
```

<a name="uo-gettileheight-1-eigenschaft-des-bekannten-statischen-graphic-lesen--direktes-skript"></a>
#### 1. Eigenschaft des bekannten statischen graphic lesen – direktes Skript

**Parameter und Ablauf:**

- group=1 wählt statische Kacheldaten aus; tileId=0x0CCA - graphic Baum.
- Der Wert enthält das im Abschnitt „Rückgaben“ beschriebene Ergebnis. seine Bedeutung stimmt nicht mit serial überein.

```csharp
var value = UO.GetTileHeight(1, 0x0CCA);
UO.Print("Tiledata height: " + Convert.ToString(value));
```

<a name="uo-gettileheight-2-eigenschaft-graphic-eines-gefundenen-objekts-lesen--skriptfunktion"></a>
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

<a name="uo-gettileheight-3-lesen-sie-die-eigenschaft-des-bodens-unter-der-charakter-szenario-klasse"></a>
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
<a name="uo-gettileheight-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-gettileheight-uogettileheightgroup-tileid--uogettileheightanyany"></a>
#### `UO.GetTileHeight(group, tileId)` — `UO.GetTileHeight(Any,Any)`

**Parameter:** `group` (Any), `tileId` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileHeight`](DE-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogettileheight).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(group)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](DE-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegettiledataproperties): `bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId))`.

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

---

<a name="uo-gettilelayer"></a>
## UO.GetTileLayer

[Українська](UO-Topic-world-geometry#uogettilelayer) · [Русский](RU-UO-Topic-world-geometry#uogettilelayer) · [English](EN-UO-Topic-world-geometry#uogettilelayer) · [Deutsch](DE-UO-Topic-world-geometry#uogettilelayer) · [Français](FR-UO-Topic-world-geometry#uogettilelayer) · [Italiano](IT-UO-Topic-world-geometry#uogettilelayer) · [Español](ES-UO-Topic-world-geometry#uogettilelayer) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogettilelayer) · [日本語](JA-UO-Topic-world-geometry#uogettilelayer) · [한국어](KO-UO-Topic-world-geometry#uogettilelayer)

<a name="uo-gettilelayer-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetTileLayer(object? group, object? tileId);
```

Liest die Equipment-Layer-Nummer aus dem Tiledata-Eintrag.

<a name="uo-gettilelayer-parameter"></a>
### Parameter

- `group` - 0 - Landtabelle; 1 – Tabelle der statischen graphic. Die Implementierung betrachtet jede Gruppe ungleich Null als zweite Tabelle; Verwenden Sie 0 oder 1.
- `tileId` – Grafik-/type-Einträge in Kacheldaten, normalerweise die ganze Zahl 0…65535. Dies ist nicht das serial eines Objekts oder ein Index der Statik innerhalb einer Zelle.

<a name="uo-gettilelayer-rückgabewert"></a>
### Rückgabewert

int — Nummer der Ausrüstungsschicht graphic: zum Beispiel 1=Rhand, 2=Lhand, 21=Backpack. Für einen Boden, einen fehlenden Eintrag oder eine Nullschicht wird 0 zurückgegeben. Dies ist nicht die Reihenfolge der Statik in einer Zelle, nicht in einem Boden und nicht Z.

<a name="uo-gettilelayer-verhalten"></a>
### Verhalten

- Dieser Befehl liest den Referenzeintrag graphic; Weltkoordinaten werden nicht benötigt. group=0 und group=1 wählen verschiedene Tabellen aus, auch wenn tileId gleich ist.
- Die Eigenschaft wird aus den graphic-Daten gelesen, nicht aus dem aktuellen Status eines bestimmten Elements.

<a name="uo-gettilelayer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-gettilelayer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetTileLayer(1, 0x0CCA);
UO.Print("GetTileLayer: " + Convert.ToString(result));
```

<a name="uo-gettilelayer-1-eigenschaft-des-bekannten-statischen-graphic-lesen--direktes-skript"></a>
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

<a name="uo-gettilelayer-2-eigenschaft-graphic-eines-gefundenen-objekts-lesen--skriptfunktion"></a>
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

<a name="uo-gettilelayer-3-lesen-sie-die-eigenschaft-des-bodens-unter-der-charakter-szenario-klasse"></a>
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
<a name="uo-gettilelayer-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-gettilelayer-uogettilelayergroup-tileid--uogettilelayeranyany"></a>
#### `UO.GetTileLayer(group, tileId)` — `UO.GetTileLayer(Any,Any)`

**Parameter:** `group` (Any), `tileId` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileLayer`](DE-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuogettilelayer).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(group)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataProperties`](DE-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgegettiledataproperties): `bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId))`.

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

---

<a name="uo-gettilename"></a>
## UO.GetTileName

[Українська](UO-Topic-world-geometry#uogettilename) · [Русский](RU-UO-Topic-world-geometry#uogettilename) · [English](EN-UO-Topic-world-geometry#uogettilename) · [Deutsch](DE-UO-Topic-world-geometry#uogettilename) · [Français](FR-UO-Topic-world-geometry#uogettilename) · [Italiano](IT-UO-Topic-world-geometry#uogettilename) · [Español](ES-UO-Topic-world-geometry#uogettilename) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogettilename) · [日本語](JA-UO-Topic-world-geometry#uogettilename) · [한국어](KO-UO-Topic-world-geometry#uogettilename)

<a name="uo-gettilename-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GetTileName(object? group, object? tileId);
```

Liest den Namen graphic aus dem Tiledata-Eintrag.

<a name="uo-gettilename-parameter"></a>
### Parameter

- `group` - 0 - Landtabelle; 1 – Tabelle der statischen graphic. Die Implementierung betrachtet jede Gruppe ungleich Null als zweite Tabelle; Verwenden Sie 0 oder 1.
- `tileId` – Grafik-/type-Einträge in Kacheldaten, normalerweise die ganze Zahl 0…65535. Dies ist nicht das serial eines Objekts oder ein Index der Statik innerhalb einer Zelle.

<a name="uo-gettilename-rückgabewert"></a>
### Rückgabewert

string – Name aus Spieldateien, Tiledata. Eine leere Zeichenfolge bedeutet einen leeren Namen oder ein ungültiges tileId. Der Name stammt aus den Spielressourcen und wird nicht automatisch in die Oberflächensprache IDE übersetzt. Dies ist nicht der Name eines bestimmten Elements vom Server.

<a name="uo-gettilename-verhalten"></a>
### Verhalten

- Dieser Befehl liest den Referenzeintrag graphic; Weltkoordinaten werden nicht benötigt. group=0 und group=1 wählen verschiedene Tabellen aus, auch wenn tileId gleich ist.
- Die Eigenschaft wird aus den graphic-Daten gelesen, nicht aus dem aktuellen Status eines bestimmten Elements.

<a name="uo-gettilename-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-gettilename-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetTileName(1, 0x0CCA);
UO.Print("GetTileName: " + Convert.ToString(result));
```

<a name="uo-gettilename-1-eigenschaft-des-bekannten-statischen-graphic-lesen--direktes-skript"></a>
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

<a name="uo-gettilename-2-eigenschaft-graphic-eines-gefundenen-objekts-lesen--skriptfunktion"></a>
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

<a name="uo-gettilename-3-lesen-sie-die-eigenschaft-des-bodens-unter-der-charakter-szenario-klasse"></a>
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
<a name="uo-gettilename-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-gettilename-uogettilenamegroup-tileid--uogettilenameanyany"></a>
#### `UO.GetTileName(group, tileId)` — `UO.GetTileName(Any,Any)`

**Parameter:** `group` (Any), `tileId` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileName`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogettilename).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileDataName`](DE-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgegettiledataname): `bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(group)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetTileName(InjectionValue group, InjectionValue tileId)

            => bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gettilexym"></a>
## UO.GetTileXYM

[Українська](UO-Topic-world-geometry#uogettilexym) · [Русский](RU-UO-Topic-world-geometry#uogettilexym) · [English](EN-UO-Topic-world-geometry#uogettilexym) · [Deutsch](DE-UO-Topic-world-geometry#uogettilexym) · [Français](FR-UO-Topic-world-geometry#uogettilexym) · [Italiano](IT-UO-Topic-world-geometry#uogettilexym) · [Español](ES-UO-Topic-world-geometry#uogettilexym) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogettilexym) · [日本語](JA-UO-Topic-world-geometry#uogettilexym) · [한국어](KO-UO-Topic-world-geometry#uogettilexym)

<a name="uo-gettilexym-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetTileXYM(object? x, object? y, object? map, object? tileStart, object? tileEnd, object? uoPath);
```

Liest das übereinstimmende graphic ID aus der Objektkette der Zelle der aktuell geladenen Spielkarte.

<a name="uo-gettilexym-parameter"></a>
### Parameter

- `x` – X-Zellenkoordinate, int.
- `y` – Y-Zellenkoordinate, int.
- `map` – Kartennummer; muss mit World.MapIndex übereinstimmen und World.Map muss vorhanden sein.
- `tileStart` – Unterer aktivierter Grafikrand.
- `tileEnd` – Der obere eingeschlossene Rand der Grafik. Der umgekehrte Bereich wird nicht neu angeordnet und erzeugt keine Übereinstimmungen.
- `uoPath` – Der Kompatibilitätsparameter wird in string umgewandelt, aber die aktuelle Bridge verwendet ihn nicht und lädt den anderen Dateiordner UO nicht.

<a name="uo-gettilexym-rückgabewert"></a>
### Rückgabewert

Array int mit flachen Quadern [graphic,x,y,z,graphic,x,y,z,...]. Der Kartenfehler gibt ein leeres Array und eine Meldung aus; Keine Übereinstimmungen führen ebenfalls zu einem leeren Array.

<a name="uo-gettilexym-verhalten"></a>
### Verhalten

- Folgt World.Map.GetTile(x,y).TNext und prüft tileStart<=Graphic<=tileEnd. Objekttypen werden nicht separat gefiltert: Es handelt sich um eine Zellkette, nicht nur um statische Elemente.
- Der Befehl liest die geladene Geometrie des Clients. Daten von einer anderen Karte/Facette werden nicht geladen. Der Parameter uoPath wird nicht zum Herunterladen von Dateien verwendet; Die Anzahl der Einträge entspricht der Länge des Arrays/4.

<a name="uo-gettilexym-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-gettilexym-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettilexym-1-alle-diagramme-der-aktuellen-zelle-sind-ein-direktes-skript"></a>
#### 1. Alle Diagramme der aktuellen Zelle sind ein direktes Skript

**Parameter und Ablauf:**

- Jeder Eintrag belegt vier int.

```csharp
var tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,"");
UO.Print(Convert.ToString(ArrayLength(tiles)/4));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-gettilexym-2-graphic-und-höhe-drucken--skriptfunktion"></a>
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

<a name="uo-gettilexym-3-reverse-range--skriptklasse"></a>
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
<a name="uo-gettilexym-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-gettilexym-uogettilexymx-y-map-tilestart-tileend-uopath--uogettilexymanyanyanyanyanyany"></a>
#### `UO.GetTileXYM(x, y, map, tileStart, tileEnd, uoPath)` — `UO.GetTileXYM(Any,Any,Any,Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `map` (Any), `tileStart` (Any), `tileEnd` (Any), `uoPath` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetTileXYM`](DE-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuogettilexym).
- [`InjectionScript.Runtime.InjectionApiUO.ToArray`](DE-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuotoarray): `ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTileXYM`](DE-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgegettilexym): `bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `uoPath.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)

            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getuserstatic"></a>
## UO.GetUserStatic

[Українська](UO-Topic-world-geometry#uogetuserstatic) · [Русский](RU-UO-Topic-world-geometry#uogetuserstatic) · [English](EN-UO-Topic-world-geometry#uogetuserstatic) · [Deutsch](DE-UO-Topic-world-geometry#uogetuserstatic) · [Français](FR-UO-Topic-world-geometry#uogetuserstatic) · [Italiano](IT-UO-Topic-world-geometry#uogetuserstatic) · [Español](ES-UO-Topic-world-geometry#uogetuserstatic) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetuserstatic) · [日本語](JA-UO-Topic-world-geometry#uogetuserstatic) · [한국어](KO-UO-Topic-world-geometry#uogetuserstatic)

<a name="uo-getuserstatic-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GetUserStatic(object? id);
```

Liest einen gespeicherten statischen Benutzerdatensatz.

<a name="uo-getuserstatic-parameter"></a>
### Parameter

- `id` - int ID, erhalten durch AddUserStatic; nicht das graphic/type und nicht das serial der Welt.

<a name="uo-getuserstatic-rückgabewert"></a>
### Rückgabewert

string – gespeicherter serialisierter Datensatz; unbekannt ID ergibt eine leere Zeichenfolge.

<a name="uo-getuserstatic-verhalten"></a>
### Verhalten

- state.UserStatics.TryGetValue gibt die Zeichenfolge zurück, ohne sie zu analysieren. Geometrische Notation - „graphic|x|y|z|hue|map“; Bei alten Texteinträgen kann es sich um einen anderen Text handeln.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="uo-getuserstatic-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getuserstatic-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetUserStatic(1);
UO.Print("GetUserStatic: " + Convert.ToString(result));
```

<a name="uo-getuserstatic-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest einen gespeicherten statischen Benutzerdatensatz.

```csharp
UO.Print(UO.GetUserStatic(1));
```

<a name="uo-getuserstatic-2-explizite-option--skriptfunktion"></a>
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

<a name="uo-getuserstatic-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
<a name="uo-getuserstatic-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getuserstatic-uogetuserstaticid--uogetuserstaticany"></a>
#### `UO.GetUserStatic(id)` — `UO.GetUserStatic(Any)`

**Parameter:** `id` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserStatic`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetuserstatic).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetUserStatic(InjectionValue id)

            => state.UserStatics.TryGetValue(NumberConversions.ToInt(id), out string value) ? value : string.Empty;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getuserstatics"></a>
## UO.GetUserStatics

[Українська](UO-Topic-world-geometry#uogetuserstatics) · [Русский](RU-UO-Topic-world-geometry#uogetuserstatics) · [English](EN-UO-Topic-world-geometry#uogetuserstatics) · [Deutsch](DE-UO-Topic-world-geometry#uogetuserstatics) · [Français](FR-UO-Topic-world-geometry#uogetuserstatics) · [Italiano](IT-UO-Topic-world-geometry#uogetuserstatics) · [Español](ES-UO-Topic-world-geometry#uogetuserstatics) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetuserstatics) · [日本語](JA-UO-Topic-world-geometry#uogetuserstatics) · [한국어](KO-UO-Topic-world-geometry#uogetuserstatics)

<a name="uo-getuserstatics-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetUserStatics();
```

Liest den Status.UserStatics.

<a name="uo-getuserstatics-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getuserstatics-rückgabewert"></a>
### Rückgabewert

Array von Strings [id, serializedText], sortiert nach ID. Jede ID ist int, serializedText - string; Ein leeres Wörterbuch ergibt ein leeres Array.

<a name="uo-getuserstatics-verhalten"></a>
### Verhalten

- Liest den Status.UserStatics. Die geometrische Notation wird als „graphic|x|y|z|hue|map“ gespeichert; Ältere Texteinträge AddUserStatic können ein anderes Format haben. Dabei handelt es sich um lokale Benutzereinträge, nicht nur um statische Karten.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="uo-getuserstatics-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getuserstatics-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetUserStatics();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getuserstatics-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest den Status.UserStatics.

```csharp
var records = UO.GetUserStatics();
UO.Print(UO.GetArrayLength(records));
```

<a name="uo-getuserstatics-2-explizite-option--skriptfunktion"></a>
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

<a name="uo-getuserstatics-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
<a name="uo-getuserstatics-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getuserstatics-uogetuserstatics--uogetuserstatics"></a>
#### `UO.GetUserStatics()` — `UO.GetUserStatics()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetUserStatics`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuogetuserstatics).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetUserStatics()

            => new InjectionValue(state.UserStatics.OrderBy(pair => pair.Key)

                .Select(pair => new InjectionValue(new[] { new InjectionValue(pair.Key), new InjectionValue(pair.Value) }))

                .ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getworldcell"></a>
## UO.GetWorldCell

[Українська](UO-Topic-world-geometry#uogetworldcell) · [Русский](RU-UO-Topic-world-geometry#uogetworldcell) · [English](EN-UO-Topic-world-geometry#uogetworldcell) · [Deutsch](DE-UO-Topic-world-geometry#uogetworldcell) · [Français](FR-UO-Topic-world-geometry#uogetworldcell) · [Italiano](IT-UO-Topic-world-geometry#uogetworldcell) · [Español](ES-UO-Topic-world-geometry#uogetworldcell) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetworldcell) · [日本語](JA-UO-Topic-world-geometry#uogetworldcell) · [한국어](KO-UO-Topic-world-geometry#uogetworldcell)

<a name="uo-getworldcell-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetWorldCell(object? x, object? y);
dynamic UO.GetWorldCell(object? x, object? y, object? map);
```

Liest erweiterte Bodenaufzeichnungen, oberirdische Aufzeichnungen und geladene Weltelemente im ausgewählten Bereich.

<a name="uo-getworldcell-parameter"></a>
### Parameter

- `x` – X-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `y` – Y-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `map` – Kartennummer. Wenn dieses Argument im ausgewählten Formular nicht vorhanden ist, wird die aktuelle Karte verwendet. Der echte Client liest nur Kacheln aus der aktuell geladenen Karte.

<a name="uo-getworldcell-rückgabewert"></a>
### Rückgabewert

Array von Datensätzen. Jedes result[i]-Element hat das folgende Format:

Array von 11-Feldern eines Datensatzes; Indizes beginnen mit 0:

- `[0] kind` — string: „land“, „static“ oder „object“.
- `[1] serial` - int: serial dynamisches Element; für Land/statisch ist 0.
- `[2] graphic` - int: type Grafiken.
- `[3] x`, `[4] y` - int: Weltkoordinaten der Zelle.
- `[5] z` - int: die Höhe der Basis in der Welt.
- `[6] hue` - int: Farbe, in Bodennähe 0.
- `[7] flags` – int: niedrige 32 Bits der Tiledata-Flags.
- `[8] name` - string: Name aus Kacheldaten.
- `[9] layer` - int: Ausrüstungsschicht aus Tiledata, in Bodennähe 0; kein statischer Index.
- `[10] height` - int: Höhe graphic aus Kacheldaten, bodennah 0; nicht die Koordinate Z.

ArrayLength(Ergebnis) – die Anzahl der Datensätze, nicht die Anzahl der Zellen und nicht die Anzahl der Routenschritte. Das Ergebnis kann leer sein. Ein x/y kann mehrere Einträge mit unterschiedlichen Z haben. Der Eintrag „object“ hat serial; der Eintrag „statisch“ hat kein verwendbares serial.

<a name="uo-getworldcell-verhalten"></a>
### Verhalten

- Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben sofort ein leeres Array ohne eine solche Meldung zurück.
- Array-Indizes beginnen mit 0. Überprüfen Sie ArrayLength, bevor Sie das Feld lesen. Z steht für Welthöhe; Layer ist die Geräteeigenschaft aus Tiledata und Index ist die Seriennummer des Zelleneintrags.
- Der statische Teil verwendet GetStaticTiles: Seine aktuelle Auswahl umfasst auch Multi/Item. Ein Weltgegenstand kann zusätzlich als „object“ mit serial erscheinen; Behandeln Sie nicht jeden Eintrag als Einzelstück.
- GetWorldTilesArray begrenzt den Bereich der 1 000 000 Zellen. Das Überschreiten von Koordinaten außerhalb von 0…65535/Karte außerhalb von 0…255 führt zu einem Befehlsfehler und nicht zu einem Teilarray. Wählen Sie für häufige Umfragen einen kleinen Bereich.

<a name="uo-getworldcell-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getworldcell-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetWorldCell(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getworldcell-1-datensätze-zählen-und-auflisten--direktes-skript"></a>
#### 1. Datensätze zählen und auflisten – direktes Skript

**Parameter und Ablauf:**

- GetWorldCell liest eine Zelle; GetWorldTilesArray liest in diesem Beispiel das Quadrat 3×3 mit aktivierten Rändern.
- Zellen[i] ist ein verschachteltes Array. Kachel[0] – Kategorie, [2] – graphic, [5] – Z.

```csharp
var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworldcell-2-nur-einträge-mit-punkt-serial-anzeigen---skriptfunktion"></a>
#### 2. Nur Einträge mit Punkt serial anzeigen - Skriptfunktion

**Parameter und Ablauf:**

- Der Bereich wird anhand der Koordinaten und nicht anhand des Containers ausgewählt.
- Die kind="object"-Prüfung trennt Serienartikel von geerdeten/statischen Artikeln; [1] enthält serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworldcell-3-wählen-sie-datensätze-in-zeichenhöhe--skriptklasse-aus"></a>
#### 3. Wählen Sie Datensätze in Zeichenhöhe – Skriptklasse aus

**Parameter und Ablauf:**

- Tile[5] und GetZ() werden in den gleichen Welthöheneinheiten verglichen.
- Gleichheit Z filtert die Basis, bedeutet aber nicht die Passierbarkeit oder Anpassung des gesamten Bodens.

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
        var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getworldcell-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getworldcell-uogetworldcellx-y--uogetworldcellanyany"></a>
#### `UO.GetWorldCell(x, y)` — `UO.GetWorldCell(Any,Any)`

**Parameter:** `x` (Any), `y` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWorldCell`](DE-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuogetworldcell).
- [`InjectionScript.Runtime.InjectionApiUO.GetWorldCell`](DE-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetworldcell): `GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y)

            => GetWorldCell(x, y, new InjectionValue(bridge.WorldNumber));
```

<a name="uo-getworldcell-uogetworldcellx-y-map--uogetworldcellanyanyany"></a>
#### `UO.GetWorldCell(x, y, map)` — `UO.GetWorldCell(Any,Any,Any)`

**Parameter:** `x` (Any), `y` (Any), `map` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWorldCell`](DE-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetworldcell).
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldCell`](DE-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuobuildworldcell): `BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(x)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldCell(InjectionValue x, InjectionValue y, InjectionValue map)

            => BuildWorldCell(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getworldnum"></a>
## UO.GetWorldNum

[Українська](UO-Topic-world-geometry#uogetworldnum) · [Русский](RU-UO-Topic-world-geometry#uogetworldnum) · [English](EN-UO-Topic-world-geometry#uogetworldnum) · [Deutsch](DE-UO-Topic-world-geometry#uogetworldnum) · [Français](FR-UO-Topic-world-geometry#uogetworldnum) · [Italiano](IT-UO-Topic-world-geometry#uogetworldnum) · [Español](ES-UO-Topic-world-geometry#uogetworldnum) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetworldnum) · [日本語](JA-UO-Topic-world-geometry#uogetworldnum) · [한국어](KO-UO-Topic-world-geometry#uogetworldnum)

<a name="uo-getworldnum-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetWorldNum();
```

Liest die aktuelle Kartennummer vom Client-Modell.

<a name="uo-getworldnum-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getworldnum-rückgabewert"></a>
### Rückgabewert

int – Index der aktuellen Karte des Kunden, normalerweise 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. Der Benutzerserver verwendet möglicherweise einen anderen Kartensatz. 0 ist eine vollwertige Karte, kein Anzeichen eines Fehlers.

<a name="uo-getworldnum-verhalten"></a>
### Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getworldnum-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getworldnum-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetWorldNum();
UO.Print("GetWorldNum: " + Convert.ToString(result));
```

<a name="uo-getworldnum-1-zeigen-sie-den-aktuellen-wert-ihres-charakters-an--direktes-skript"></a>
#### 1. Zeigen Sie den aktuellen Wert Ihres Charakters an – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente bezieht sich auf self. Im Wert wird die aktuelle Kartennummer gespeichert.
- Convert.ToString wandelt die auszugebende Zahl um und ändert die Bedeutung des Ergebnisses nicht.

```csharp
var value = UO.GetWorldNum();
UO.Print("GetWorldNum: " + Convert.ToString(value));
```

<a name="uo-getworldnum-2-wert-in-der-anwendungsvalidierung-verwenden--skriptfunktion"></a>
#### 2. Wert in der Anwendungsvalidierung verwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der Wert wird einmal ohne Argumente gelesen. Die aktuelle Kartennummer wird in der angezeigten Berechnung bzw. Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetWorldNum();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value);
    UO.Print("Land record length: " + Convert.ToString(ArrayLength(land)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getworldnum-3-sehen-sie-sich-die-veränderung-in-einer-sekunde-an--skriptunterricht"></a>
#### 3. Sehen Sie sich die Veränderung in einer Sekunde an – Skriptunterricht

**Parameter und Ablauf:**

- Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. UO.Wait(1000) gibt eine Pause in Millisekunden zwischen den Aufnahmen.
- Die verglichene Änderung ist die Nummer der aktuellen Karte. Ein Beispiel ändert nichts auf der Welt und wartet nicht endlos. Ereignisse innerhalb dieser Sekunde können übersehen werden.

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
        var before = UO.GetWorldNum();
        await Delay(1000);
        var after = UO.GetWorldNum();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getworldnum-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getworldnum-uogetworldnum--uogetworldnum"></a>
#### `UO.GetWorldNum()` — `UO.GetWorldNum()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetWorldNum]`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoregistercharactergetteraliases-getworldnum).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.WorldNumber
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoregistercharactergetteraliasesaddinteger).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getworldtilesarray"></a>
## UO.GetWorldTilesArray

[Українська](UO-Topic-world-geometry#uogetworldtilesarray) · [Русский](RU-UO-Topic-world-geometry#uogetworldtilesarray) · [English](EN-UO-Topic-world-geometry#uogetworldtilesarray) · [Deutsch](DE-UO-Topic-world-geometry#uogetworldtilesarray) · [Français](FR-UO-Topic-world-geometry#uogetworldtilesarray) · [Italiano](IT-UO-Topic-world-geometry#uogetworldtilesarray) · [Español](ES-UO-Topic-world-geometry#uogetworldtilesarray) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetworldtilesarray) · [日本語](JA-UO-Topic-world-geometry#uogetworldtilesarray) · [한국어](KO-UO-Topic-world-geometry#uogetworldtilesarray)

<a name="uo-getworldtilesarray-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetWorldTilesArray(object? minX, object? minY, object? maxX, object? maxY, object? map);
```

Liest erweiterte Bodenaufzeichnungen, oberirdische Aufzeichnungen und geladene Weltelemente im ausgewählten Bereich.

<a name="uo-getworldtilesarray-parameter"></a>
### Parameter

- `minX` – Der erste X-Rand des Rechtecks, einschließlich; 0…65535.
- `minY` – Der erste Y-Rand des Rechtecks, einschließlich; 0…65535.
- `maxX` – Zweite eingeschlossene Grenze X; das kleinere/größere der beiden X wird automatisch ausgewählt.
- `maxY` – Zweite eingeschlossene Grenze Y; das kleinere/größere der beiden Y wird automatisch ausgewählt.
- `map` – Kartennummer. Wenn dieses Argument im ausgewählten Formular nicht vorhanden ist, wird die aktuelle Karte verwendet. Der echte Client liest nur Kacheln aus der aktuell geladenen Karte.

<a name="uo-getworldtilesarray-rückgabewert"></a>
### Rückgabewert

Array von Datensätzen. Jedes result[i]-Element hat das folgende Format:

Array von 11-Feldern eines Datensatzes; Indizes beginnen mit 0:

- `[0] kind` — string: „land“, „static“ oder „object“.
- `[1] serial` - int: serial dynamisches Element; für Land/statisch ist 0.
- `[2] graphic` - int: type Grafiken.
- `[3] x`, `[4] y` - int: Weltkoordinaten der Zelle.
- `[5] z` - int: die Höhe der Basis in der Welt.
- `[6] hue` - int: Farbe, in Bodennähe 0.
- `[7] flags` – int: niedrige 32 Bits der Tiledata-Flags.
- `[8] name` - string: Name aus Kacheldaten.
- `[9] layer` - int: Ausrüstungsschicht aus Tiledata, in Bodennähe 0; kein statischer Index.
- `[10] height` - int: Höhe graphic aus Kacheldaten, bodennah 0; nicht die Koordinate Z.

ArrayLength(Ergebnis) – die Anzahl der Datensätze, nicht die Anzahl der Zellen und nicht die Anzahl der Routenschritte. Das Ergebnis kann leer sein. Ein x/y kann mehrere Einträge mit unterschiedlichen Z haben. Der Eintrag „object“ hat serial; der Eintrag „statisch“ hat kein verwendbares serial.

<a name="uo-getworldtilesarray-verhalten"></a>
### Verhalten

- Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben sofort ein leeres Array ohne eine solche Meldung zurück.
- Array-Indizes beginnen mit 0. Überprüfen Sie ArrayLength, bevor Sie das Feld lesen. Z steht für Welthöhe; Layer ist die Geräteeigenschaft aus Tiledata und Index ist die Seriennummer des Zelleneintrags.
- Der statische Teil verwendet GetStaticTiles: Seine aktuelle Auswahl umfasst auch Multi/Item. Ein Weltgegenstand kann zusätzlich als „object“ mit serial erscheinen; Behandeln Sie nicht jeden Eintrag als Einzelstück.
- GetWorldTilesArray begrenzt den Bereich der 1 000 000 Zellen. Das Überschreiten von Koordinaten außerhalb von 0…65535/Karte außerhalb von 0…255 führt zu einem Befehlsfehler und nicht zu einem Teilarray. Wählen Sie für häufige Umfragen einen kleinen Bereich.

<a name="uo-getworldtilesarray-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getworldtilesarray-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getworldtilesarray-1-datensätze-zählen-und-auflisten--direktes-skript"></a>
#### 1. Datensätze zählen und auflisten – direktes Skript

**Parameter und Ablauf:**

- GetWorldCell liest eine Zelle; GetWorldTilesArray liest in diesem Beispiel das Quadrat 3×3 mit aktivierten Rändern.
- Zellen[i] ist ein verschachteltes Array. Kachel[0] – Kategorie, [2] – graphic, [5] – Z.

```csharp
var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworldtilesarray-2-nur-einträge-mit-punkt-serial-anzeigen---skriptfunktion"></a>
#### 2. Nur Einträge mit Punkt serial anzeigen - Skriptfunktion

**Parameter und Ablauf:**

- Der Bereich wird anhand der Koordinaten und nicht anhand des Containers ausgewählt.
- Die kind="object"-Prüfung trennt Serienartikel von geerdeten/statischen Artikeln; [1] enthält serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworldtilesarray-3-wählen-sie-datensätze-in-zeichenhöhe--skriptklasse-aus"></a>
#### 3. Wählen Sie Datensätze in Zeichenhöhe – Skriptklasse aus

**Parameter und Ablauf:**

- Tile[5] und GetZ() werden in den gleichen Welthöheneinheiten verglichen.
- Gleichheit Z filtert die Basis, bedeutet aber nicht die Passierbarkeit oder Anpassung des gesamten Bodens.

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
        var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getworldtilesarray-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getworldtilesarray-uogetworldtilesarrayminx-miny-maxx-maxy-map--uogetworldtilesarrayanyanyanyanyany"></a>
#### `UO.GetWorldTilesArray(minX, minY, maxX, maxY, map)` — `UO.GetWorldTilesArray(Any,Any,Any,Any,Any)`

**Parameter:** `minX` (Any), `minY` (Any), `maxX` (Any), `maxY` (Any), `map` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetWorldTilesArray`](DE-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuogetworldtilesarray).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(minX)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldCell`](DE-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuobuildworldcell): `BuildWorldCell(cellX, cellY, world, false)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](DE-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetworlditems): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.BuildWorldTileRecord`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuobuildworldtilerecord): `BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY, bridge.GetZ(serial), bridge.GetColor(serial), 1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](DE-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetgraphics): `bridge.GetGraphics(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgegetz): `bridge.GetZ(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](DE-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgegetcolor): `bridge.GetColor(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeworldnumber): `bridge.WorldNumber`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue GetWorldTilesArray(InjectionValue minX, InjectionValue minY, InjectionValue maxX, InjectionValue maxY, InjectionValue map)

        {

            int firstX = Math.Min(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));

            int lastX = Math.Max(NumberConversions.ToInt(minX), NumberConversions.ToInt(maxX));

            int firstY = Math.Min(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));

            int lastY = Math.Max(NumberConversions.ToInt(minY), NumberConversions.ToInt(maxY));

            int world = NumberConversions.ToInt(map);

            if (firstX < 0 || firstY < 0 || lastX > ushort.MaxValue || lastY > ushort.MaxValue

                || world < 0 || world > byte.MaxValue)

                throw new NativeSubrutineException("World tile coordinates must be 0..65535 and the map must be 0..255.");

            if (((long)lastX - firstX + 1) * ((long)lastY - firstY + 1) > 1_000_000L)

                throw new NativeSubrutineException("World tile array is limited to 1,000,000 cells per call.");

            // Live world items have no per-result map field. Never combine the

            // current world's items with a request for a different map, or scan

            // every cell only to report the same unloaded-map failure repeatedly.

            if (world != bridge.WorldNumber)

                return new InjectionValue(Array.Empty<InjectionValue>());



            var result = new List<InjectionValue>();

            for (int cellX = firstX; cellX <= lastX; cellX++)

            for (int cellY = firstY; cellY <= lastY; cellY++)

            {

                InjectionValue cell = BuildWorldCell(cellX, cellY, world, false);

                if (cell.Kind == InjectionValueKind.Array)

                    result.AddRange(cell.Array);

            }



            foreach (int serial in bridge.GetWorldItems() ?? Array.Empty<int>())

            {

                int objectX = bridge.GetX(serial);

                int objectY = bridge.GetY(serial);

                if (objectX >= firstX && objectX <= lastX && objectY >= firstY && objectY <= lastY)

                    result.Add(BuildWorldTileRecord("object", serial, bridge.GetGraphics(serial), objectX, objectY,

                        bridge.GetZ(serial), bridge.GetColor(serial), 1));

            }

            return new InjectionValue(result.ToArray());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getx"></a>
## UO.GetX

[Українська](UO-Topic-world-geometry#uogetx) · [Русский](RU-UO-Topic-world-geometry#uogetx) · [English](EN-UO-Topic-world-geometry#uogetx) · [Deutsch](DE-UO-Topic-world-geometry#uogetx) · [Français](FR-UO-Topic-world-geometry#uogetx) · [Italiano](IT-UO-Topic-world-geometry#uogetx) · [Español](ES-UO-Topic-world-geometry#uogetx) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogetx) · [日本語](JA-UO-Topic-world-geometry#uogetx) · [한국어](KO-UO-Topic-world-geometry#uogetx)

<a name="uo-getx-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetX();
int UO.GetX(object? id);
```

Liest das X-Feld des geladenen Objekts oder des aktuellen Zeichens.

<a name="uo-getx-parameter"></a>
### Parameter

- `id` ist die Seriennummer/ID des Objekts, nicht graphic/type. Zahl, Hex-String, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird durch Exists überprüft. Das registrierte Formular ohne Argumente verwendet self.

<a name="uo-getx-rückgabewert"></a>
### Rückgabewert

int ist die X-Koordinate. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch eine gültige Koordinate. Gemessen in Zellen für Weltobjekte; Dies sind keine Bildschirmpixel.

<a name="uo-getx-verhalten"></a>
### Verhalten

- Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.
- Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.
- Für eine Figur oder ein Objekt auf dem Boden ist dies die Weltkoordinate. Der Gegenstand im Behälter hat eine X/Y-Position innerhalb des Gummis; Der Befehl übersetzt sie nicht in die Weltkoordinaten des Besitzers.
- Die aktuelle Koordinate des Objekts wird gelesen. Ausstehende Schritte werden durch diesen Befehl nicht in Routenberechnungen umgewandelt.

<a name="uo-getx-beispiel-csx"></a>
### Beispiel .csx

```csharp
int x = UO.GetX();
UO.Print($"X = {x}");
```

<a name="uo-getx-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getx-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetX();
UO.Print("GetX: " + Convert.ToString(result));
```

<a name="uo-getx-1-lesen-sie-ihr-koordinaten-direktskript"></a>
#### 1. Lesen Sie Ihr Koordinaten-Direktskript

**Parameter und Ablauf:**

- Das Formular ohne Argument wählt self, das aktuelle Zeichen.
- Position enthält die Koordinate X, nicht serial.

```csharp
var position = UO.GetX();
UO.Print("X: " + Convert.ToString(position));
```

<a name="uo-getx-2-mit-ausgewähltem-zeichen-vergleichen--skriptfunktion"></a>
#### 2. Mit ausgewähltem Zeichen vergleichen – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget sollte auf den geladenen Charakter oder Gegenstand auf dem Boden zeigen.
- Delta – Differenz entlang einer Achse. Es kommt nicht auf die Länge der Strecke an; Der Wert kann negativ sein.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetX(other) - UO.GetX();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getx-3-merken-sie-sich-den-punkt-und-vergleichen-sie-ihn-später--skriptklasse"></a>
#### 3. Merken Sie sich den Punkt und vergleichen Sie ihn später – Skriptklasse

**Parameter und Ablauf:**

- id="self" ist eine explizite Form der Zeichenauswahl. UO.Wait=500 Millisekunden.
- Der Vergleich zeigt nur die Änderung in der X-Achse. Änderungen in der anderen Achse oder Drehung werden hier nicht berücksichtigt.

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
        var before = UO.GetX("self");
        await Delay(500);
        var after = UO.GetX("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getx-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getx-uogetx--uogetx"></a>
#### `UO.GetX()` — `UO.GetX()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuogetx).
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](DE-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuogetx): `GetX("self")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetX() => GetX("self");
```

<a name="uo-getx-uogetxid--uogetxany"></a>
#### `UO.GetX(id)` — `UO.GetX(Any)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `int` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-16).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getx": return new InjectionValue(bridge.GetX(Arg(0, bridge.Self)));
```

<a name="uo-getx-uogetxid--uogetxinteger"></a>
#### `UO.GetX(id)` — `UO.GetX(Integer)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](DE-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuogetx).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#classicuogamemanagersclassicuoinjectionapibridgegetx): `bridge.GetX(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetX(int id) => bridge.GetX(id);
```

<a name="uo-getx-uogetxid--uogetxstring"></a>
#### `UO.GetX(id)` — `UO.GetX(String)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](DE-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuogetx).
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](DE-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuogetx): `GetX(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetX(string id) => GetX(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gety"></a>
## UO.GetY

[Українська](UO-Topic-world-geometry#uogety) · [Русский](RU-UO-Topic-world-geometry#uogety) · [English](EN-UO-Topic-world-geometry#uogety) · [Deutsch](DE-UO-Topic-world-geometry#uogety) · [Français](FR-UO-Topic-world-geometry#uogety) · [Italiano](IT-UO-Topic-world-geometry#uogety) · [Español](ES-UO-Topic-world-geometry#uogety) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uogety) · [日本語](JA-UO-Topic-world-geometry#uogety) · [한국어](KO-UO-Topic-world-geometry#uogety)

<a name="uo-gety-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetY();
int UO.GetY(object? id);
```

Liest das Y-Feld des geladenen Objekts oder des aktuellen Zeichens.

<a name="uo-gety-parameter"></a>
### Parameter

- `id` ist die Seriennummer/ID des Objekts, nicht graphic/type. Zahl, Hex-String, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird durch Exists überprüft. Das registrierte Formular ohne Argumente verwendet self.

<a name="uo-gety-rückgabewert"></a>
### Rückgabewert

int ist die Y-Koordinate. Für ein unbekanntes Objekt wird 0 zurückgegeben. Null ist auch eine gültige Koordinate. Gemessen in Zellen für Weltobjekte; Dies sind keine Bildschirmpixel.

<a name="uo-gety-verhalten"></a>
### Verhalten

- Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.
- Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.
- Für eine Figur oder ein Objekt auf dem Boden ist dies die Weltkoordinate. Der Gegenstand im Behälter hat eine X/Y-Position innerhalb des Gummis; Der Befehl übersetzt sie nicht in die Weltkoordinaten des Besitzers.
- Die aktuelle Koordinate des Objekts wird gelesen. Ausstehende Schritte werden durch diesen Befehl nicht in Routenberechnungen umgewandelt.

<a name="uo-gety-beispiel-csx"></a>
### Beispiel .csx

```csharp
int y = UO.GetY();
UO.Print($"Y = {y}");
```

<a name="uo-gety-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-gety-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetY();
UO.Print("GetY: " + Convert.ToString(result));
```

<a name="uo-gety-1-lesen-sie-ihr-koordinaten-direktskript"></a>
#### 1. Lesen Sie Ihr Koordinaten-Direktskript

**Parameter und Ablauf:**

- Das Formular ohne Argument wählt self, das aktuelle Zeichen.
- Position enthält die Koordinate Y, nicht serial.

```csharp
var position = UO.GetY();
UO.Print("Y: " + Convert.ToString(position));
```

<a name="uo-gety-2-mit-ausgewähltem-zeichen-vergleichen--skriptfunktion"></a>
#### 2. Mit ausgewähltem Zeichen vergleichen – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget sollte auf den geladenen Charakter oder Gegenstand auf dem Boden zeigen.
- Delta – Differenz entlang einer Achse. Es kommt nicht auf die Länge der Strecke an; Der Wert kann negativ sein.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetY(other) - UO.GetY();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gety-3-merken-sie-sich-den-punkt-und-vergleichen-sie-ihn-später--skriptklasse"></a>
#### 3. Merken Sie sich den Punkt und vergleichen Sie ihn später – Skriptklasse

**Parameter und Ablauf:**

- id="self" ist eine explizite Form der Zeichenauswahl. UO.Wait=500 Millisekunden.
- Der Vergleich zeigt nur die Änderung in der Y-Achse. Änderungen in der anderen Achse oder Drehung werden hier nicht berücksichtigt.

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
        var before = UO.GetY("self");
        await Delay(500);
        var after = UO.GetY("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-gety-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-gety-uogety--uogety"></a>
#### `UO.GetY()` — `UO.GetY()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](DE-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuogety).
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogety): `GetY("self")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetY() => GetY("self");
```

<a name="uo-gety-uogetyid--uogetyany"></a>
#### `UO.GetY(id)` — `UO.GetY(Any)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `int` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-10).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "gety": return new InjectionValue(bridge.GetY(Arg(0, bridge.Self)));
```

<a name="uo-gety-uogetyid--uogetyinteger"></a>
#### `UO.GetY(id)` — `UO.GetY(Integer)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](DE-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuogety).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgegety): `bridge.GetY(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetY(int id) => bridge.GetY(id);
```

<a name="uo-gety-uogetyid--uogetystring"></a>
#### `UO.GetY(id)` — `UO.GetY(String)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogety).
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](DE-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuogety): `GetY(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetY(string id) => GetY(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
