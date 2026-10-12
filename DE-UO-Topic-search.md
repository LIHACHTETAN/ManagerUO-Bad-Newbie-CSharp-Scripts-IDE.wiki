[Українська](UO-Topic-search) · [Русский](RU-UO-Topic-search) · [English](EN-UO-Topic-search) · [Deutsch](DE-UO-Topic-search) · [Français](FR-UO-Topic-search) · [Italiano](IT-UO-Topic-search) · [Español](ES-UO-Topic-search) · [繁體中文](ZH-TW-UO-Topic-search) · [日本語](JA-UO-Topic-search) · [한국어](KO-UO-Topic-search)

# Suchen

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Auswahl eines Suchbereichs und Filters, Bearbeitung des Ergebnisses, Liste der gefundenen Elemente und Ausnahmen. Überprüfen Sie den Wert „nicht gefunden“ auf der Befehlskarte: serial, Menge und Liste – unterschiedliche Ergebnisse.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Elemente durchsuchen | [UO.FindType](DE-UO-Topic-search-Part-2#uo-findtype) · [UO.FindTypeEx](DE-UO-Topic-search-Part-2#uo-findtypeex) · [UO.FindTypesArrayEx](DE-UO-Topic-search-Part-2#uo-findtypesarrayex) · [UO.FindAnyType](DE-UO-Topic-search#uo-findanytype) |
| Handys suchen | [UO.FindMobile](DE-UO-Topic-search-Part-2#uo-findmobile) · [UO.FindType](DE-UO-Topic-search-Part-2#uo-findtype) |
| Spieler suchen | [UO.FindMobile](DE-UO-Topic-search-Part-2#uo-findmobile) · [UO.FindType](DE-UO-Topic-search-Part-2#uo-findtype) |
| Suche NPC | [UO.FindMobile](DE-UO-Topic-search-Part-2#uo-findmobile) · [UO.FindType](DE-UO-Topic-search-Part-2#uo-findtype) |
| Monster suchen | [UO.FindMobile](DE-UO-Topic-search-Part-2#uo-findmobile) · [UO.FindType](DE-UO-Topic-search-Part-2#uo-findtype) |
| Suche nach Seriennummer | [UO.Exists](DE-UO-Topic-items#uo-exists) · [UO.GetSerial](DE-UO-Topic-items#uo-getserial) |
| Suche nach Typ | [UO.FindType](DE-UO-Topic-search-Part-2#uo-findtype) · [UO.FindTypeEx](DE-UO-Topic-search-Part-2#uo-findtypeex) · [UO.FindTypesArrayEx](DE-UO-Topic-search-Part-2#uo-findtypesarrayex) |
| Suche nach Notoriety | [UO.FindByNotoriety](DE-UO-Topic-search#uo-findbynotoriety) · [UO.FindNotoriety](DE-UO-Topic-search-Part-2#uo-findnotoriety) |
| Suche nach Entfernung | [UO.FindDistance](DE-UO-Topic-search#uo-finddistance) · [UO.FindType](DE-UO-Topic-search-Part-2#uo-findtype) |
| Suche nach Koordinaten | [UO.FindAtCoord](DE-UO-Topic-search#uo-findatcoord) |
| Suche nach Z | [UO.FindVertical](DE-UO-Topic-search-Part-2#uo-findvertical) · [UO.FindType](DE-UO-Topic-search-Part-2#uo-findtype) |
| Suche Ground | [UO.FindType](DE-UO-Topic-search-Part-2#uo-findtype) · [UO.CountGround](DE-UO-Topic-search#uo-countground) |
| Container durchsuchen | [UO.FindTypeEx](DE-UO-Topic-search-Part-2#uo-findtypeex) · [UO.OpenContainer](DE-UO-Topic-containers#uo-opencontainer) |
| FindList | [UO.AddFindList](DE-UO-Topic-search#uo-addfindlist) · [UO.FindList](DE-UO-Topic-search#uo-findlist) · [UO.GetFindedList](DE-UO-Topic-search-Part-2#uo-getfindedlist) · [UO.GetFoundItems](DE-UO-Topic-search-Part-2#uo-getfounditems) · [UO.FindItem](DE-UO-Topic-search#uo-finditem) · [UO.FindCount](DE-UO-Topic-search#uo-findcount) · [UO.FindQuantity](DE-UO-Topic-search-Part-2#uo-findquantity) · [UO.FindFullQuantity](DE-UO-Topic-search#uo-findfullquantity) |
| Ignore Lists | [UO.Ignore](DE-UO-Topic-search-Part-2#uo-ignore) · [UO.IgnoreOff](DE-UO-Topic-search-Part-2#uo-ignoreoff) · [UO.IgnoreReset](DE-UO-Topic-search-Part-2#uo-ignorereset) · [UO.AddIgnoreList](DE-UO-Topic-search#uo-addignorelist) · [UO.SelectIgnoreList](DE-UO-Topic-search-Part-2#uo-selectignorelist) |
| Bad Objects | [UO.SetBadObject](DE-UO-Topic-search-Part-2#uo-setbadobject) · [UO.ClearBadObjectList](DE-UO-Topic-search#uo-clearbadobjectlist) |
| Bad Locations | [UO.SetBadLocation](DE-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.ClearBadLocationList](DE-UO-Topic-search#uo-clearbadlocationlist) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Elemente suchen

[UO.FindType](DE-UO-Topic-search-Part-2#uo-findtype) · [UO.FindTypeEx](DE-UO-Topic-search-Part-2#uo-findtypeex) · [UO.FindTypesArrayEx](DE-UO-Topic-search-Part-2#uo-findtypesarrayex) · [UO.FindAnyType](DE-UO-Topic-search#uo-findanytype) · [UO.FindAtCoord](DE-UO-Topic-search#uo-findatcoord) · [UO.FindItem](DE-UO-Topic-search#uo-finditem) · [UO.FindCount](DE-UO-Topic-search#uo-findcount) · [UO.FindQuantity](DE-UO-Topic-search-Part-2#uo-findquantity) · [UO.FindFullQuantity](DE-UO-Topic-search#uo-findfullquantity) · [UO.Count](DE-UO-Topic-search#uo-count) · [UO.CountEx](DE-UO-Topic-search#uo-countex) · [UO.CountGround](DE-UO-Topic-search#uo-countground) · [UO.GetWorldItems](DE-UO-Topic-search-Part-2#uo-getworlditems) · [UO.GetFoundItems](DE-UO-Topic-search-Part-2#uo-getfounditems) · [UO.GetFindedList](DE-UO-Topic-search-Part-2#uo-getfindedlist)

### Suche nach Handys

[UO.FindMobile](DE-UO-Topic-search-Part-2#uo-findmobile) · [UO.FindMan](DE-UO-Topic-search-Part-2#uo-findman) · [UO.FindByNotoriety](DE-UO-Topic-search#uo-findbynotoriety) · [UO.FindNotoriety](DE-UO-Topic-search-Part-2#uo-findnotoriety)

### Suche nach Entfernung / Z

[UO.FindDistance](DE-UO-Topic-search#uo-finddistance) · [UO.FindVertical](DE-UO-Topic-search-Part-2#uo-findvertical)

### FindList

[UO.AddFindList](DE-UO-Topic-search#uo-addfindlist) · [UO.ClearFindList](DE-UO-Topic-search#uo-clearfindlist) · [UO.DeleteFindList](DE-UO-Topic-search#uo-deletefindlist) · [UO.FindList](DE-UO-Topic-search#uo-findlist) · [UO.InfoFindList](DE-UO-Topic-search-Part-2#uo-infofindlist) · [UO.MFGI](DE-UO-Topic-search-Part-2#uo-mfgi)

### Ignore Listen

[UO.Ignore](DE-UO-Topic-search-Part-2#uo-ignore) · [UO.IgnoreOff](DE-UO-Topic-search-Part-2#uo-ignoreoff) · [UO.IgnoreReset](DE-UO-Topic-search-Part-2#uo-ignorereset) · [UO.AddIgnoreList](DE-UO-Topic-search#uo-addignorelist) · [UO.ClearIgnoreList](DE-UO-Topic-search#uo-clearignorelist) · [UO.DeleteIgnoreList](DE-UO-Topic-search#uo-deleteignorelist) · [UO.SelectIgnoreList](DE-UO-Topic-search-Part-2#uo-selectignorelist) · [UO.GetIgnoreList](DE-UO-Topic-search-Part-2#uo-getignorelist)

### Schlechte Objekte

[UO.SetBadObject](DE-UO-Topic-search-Part-2#uo-setbadobject) · [UO.ClearBadObjectList](DE-UO-Topic-search#uo-clearbadobjectlist)

### Schlechte Standorte

[UO.SetBadLocation](DE-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.ClearBadLocationList](DE-UO-Topic-search#uo-clearbadlocationlist)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.FindType

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-search-Part-2#uo-findtype)

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.FindFullQuantity

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-search#uo-findfullquantity)

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

## Referenzteile

[1](DE-UO-Topic-search) · [2](DE-UO-Topic-search-Part-2)

## Vollständige Befehlsreferenz

---

<a name="uo-addfindlist"></a>
## UO.AddFindList

[Українська](UO-Topic-search#uo-addfindlist) · [Русский](RU-UO-Topic-search#uo-addfindlist) · [English](EN-UO-Topic-search#uo-addfindlist) · [Deutsch](DE-UO-Topic-search#uo-addfindlist) · [Français](FR-UO-Topic-search#uo-addfindlist) · [Italiano](IT-UO-Topic-search#uo-addfindlist) · [Español](ES-UO-Topic-search#uo-addfindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-addfindlist) · [日本語](JA-UO-Topic-search#uo-addfindlist) · [한국어](KO-UO-Topic-search#uo-addfindlist)

<a name="uo-addfindlist-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddFindList(object? list, object? @type);
void UO.AddFindList(object? list, object? @type, object? color);
```

Fügt die Regel type/hue zum benannten Satz für UO.FindList hinzu. Mit dem Set können Sie wiederholt nach mehreren Arten von Objekten oder Mobilgeräten suchen und die Priorität der Typen in der Reihenfolge der Hinzufügung festlegen.

<a name="uo-addfindlist-parameter"></a>
### Parameter

- `list` – Der Name des Regelsatzes, zum Beispiel „loot“. Übergeben Sie die Zeichenfolge ohne |: Dieses Zeichen wird als Trennzeichen innerhalb des Datensatzes verwendet. Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist kein serial-Container oder ein Array gefundener Elemente.
- `type` – Grafik/type eines Artikels oder body mobile, nicht sein serial. Typischerweise int 0..65535, einschließlich 0x0EED; -1 oder 0xFFFF bedeutet jedes type bei der Suche. Geben Sie einen Wert pro Eintrag an. Mehrere Typen werden durch separate Aufrufe hinzugefügt.
- `color` – Farbton eines Objekts/Körpers, nicht RGB. int 0..65535; 0 – normal hue 0, -1 oder 0xFFFF – beliebig. In AddFindList bedeutet das Überspringen von Farben jedes hue bei der Suche.

<a name="uo-addfindlist-rückgabewert"></a>
### Rückgabewert

void: Kein Rückgabewert. Weisen Sie den Aufruf keiner Variablen zu und testen Sie ihn nicht auf true/1. Der Status der Definitionen kann abgeleitet werden UO.InfoFindList(); die Suche selbst wird separat über UO.FindList() gestartet.

<a name="uo-addfindlist-verhalten"></a>
### Verhalten

- Definitionen befinden sich im Status der angegebenen Skriptlaufzeit. Eine unabhängige andere Laufzeit verfügt über einen eigenen Satz. Durch das Schließen des IDE-Fensters werden diese Regeln nicht gelöscht. Dies ist keine Einstellungsdatei oder eine Liste globaler Spielobjekte.
- AddFindList hängt den Eintrag am Ende an; Wiederholungen werden nicht gelöscht. Um Ihr Kit erneut bereitzustellen, rufen Sie zunächst ClearFindList("Name") auf. Durch das Ändern von Definitionen werden bereits empfangene FindItem/FindCount/GetFoundItems nicht gelöscht.
- Der Datensatz speichert Textfelder. Das numerische Literal 0x0EED wird als „3821“ gespeichert, die Zeichenfolge „0x0EED“ wird als „0x0EED“ gespeichert. Die Suche wandelt beide Optionen in eine Zahl um und DeleteFindList vergleicht den gespeicherten Text. Verwenden Sie beim Hinzufügen und Löschen dasselbe Formular.
- Der unbekannte Name in FindList ist kein leerer registrierter Satz: Die Engine versucht, ihn als Liste numerischer Typen zu analysieren. Ein nicht numerischer Name verursacht einen Konvertierungsfehler. Erstellen Sie nach dem Löschen des letzten Eintrags einen neuen Satz, bevor Sie nach diesem Namen suchen.
- Die Argumente werden sofort gespeichert; Die numerische type/hue-Prüfung wird bei FindList durchgeführt. AddFindList sucht nicht nach Gegenständen, trägt diese nicht und fügt serial nicht zu Ignore hinzu.

<a name="uo-addfindlist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-addfindlist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddFindList");
UO.AddFindList("simple_loot", 0x0EED);
```

<a name="uo-addfindlist-1-bereiten-sie-ihr-eigenes-beuteset-vor-und-erhalten-sie-ergebnisse--direktes-skript"></a>
#### 1. Bereiten Sie Ihr eigenes Beuteset vor und erhalten Sie Ergebnisse – direktes Skript

**Parameter und Ablauf:**

- 0x0EED ist Gold, 0x0F7A ist das zweite graphic des Sets. Ersetzen Sie für andere Serverdaten die Grafiken. Das vollständige BuildLoot-Verfahren ist oben angegeben.
- FindCount(item) liest die Anzahl der Einheiten eines bestimmten Stapels; GetFoundItems enthält eindeutiges serial. In diesem Beispiel wird keine Übertragung durchgeführt.

```csharp
BuildLoot();
var first = UO.FindList("loot", "ground", 2, -1, false, 5, false);
if (Truth(first == ""))
{
    UO.Print("No matching loot nearby");
    return null;
}
var items = UO.GetFoundItems();
foreach (var item in items)
{
    UO.Print(UO.GetName(item) + " | stack: " + Convert.ToString(UO.FindCount(item)));
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addfindlist-2-suchen-sie-in-der-rucksack-skriptfunktion-nur-nach-einem-artikel-der-gewünschten-farbe"></a>
#### 2. Suchen Sie in der Rucksack-Skriptfunktion nur nach einem Artikel der gewünschten Farbe

**Parameter und Ablauf:**

- 0x0044 Filter hue; das ist nicht serial. backpack sucht nach dem direkten Inhalt des Rucksacks. AddObject speichert das ausgewählte Objekt unter einem Namen in dieser Laufzeit.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearFindList("colored");
    UO.AddFindList("colored", 0x0EED, 0x0044);
    var first = UO.FindList("colored", "backpack");
    if (Truth(first != ""))
    {
        UO.AddObject("colored_item", first);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addfindlist-3-körpertypen-und-mehrere-bekanntheitswerte--skriptklasse"></a>
#### 3. Körpertypen und mehrere Bekanntheitswerte – Skriptklasse

**Parameter und Ablauf:**

- In jedem Eintrag bedeutet die fehlende Farbe ein beliebiges hue. Die Zeile „5|6“ erlaubt zwei Bekanntheitscodes; Dieser Filter schließt reguläre Artikel aus. Die Suche greift Follow nicht an oder startet es nicht.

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
        UO.ClearFindList("watch");
        UO.AddFindList("watch", 0x0190);
        UO.AddFindList("watch", 0x0191);
        var nearby = UO.FindList("watch", "ground", 12, "5|6", true, 10);
        if (Truth(nearby != ""))
        {
            UO.AddObject("watched_mobile", nearby);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addfindlist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-addfindlist-uoaddfindlistlist-type--uoaddfindlistanyany"></a>
#### `UO.AddFindList(list, type)` — `UO.AddFindList(Any,Any)`

**Parameter:** `list` (Any), `type` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-B#helper-b41c58a2edb04908).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](DE-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<a name="uo-addfindlist-uoaddfindlistlist-type-color--uoaddfindlistanyanyany"></a>
#### `UO.AddFindList(list, type, color)` — `UO.AddFindList(Any,Any,Any)`

**Parameter:** `list` (Any), `type` (Any), `color` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-B#helper-b41c58a2edb04908).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](DE-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-addignorelist"></a>
## UO.AddIgnoreList

[Українська](UO-Topic-search#uo-addignorelist) · [Русский](RU-UO-Topic-search#uo-addignorelist) · [English](EN-UO-Topic-search#uo-addignorelist) · [Deutsch](DE-UO-Topic-search#uo-addignorelist) · [Français](FR-UO-Topic-search#uo-addignorelist) · [Italiano](IT-UO-Topic-search#uo-addignorelist) · [Español](ES-UO-Topic-search#uo-addignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-addignorelist) · [日本語](JA-UO-Topic-search#uo-addignorelist) · [한국어](KO-UO-Topic-search#uo-addignorelist)

<a name="uo-addignorelist-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddIgnoreList(object? list, object? @type);
void UO.AddIgnoreList(object? list, object? @type, object? color);
```

Bereitet einen benannten Satz von Dingen vor, die bei der Suche übersprungen werden sollten: Wählen Sie beispielsweise kein Gold oder keine Dinge einer bestimmten Farbe aus. Die Regel wird durch type und hue spezifiziert und gilt daher für alle geeigneten Objekte, auch für die später erschienenen. Aktivieren Sie nach der Einstellung das Wählen über SelectIgnoreList.

<a name="uo-addignorelist-parameter"></a>
### Parameter

- `list` – Beliebiger, nicht leerer Name, zum Beispiel „loot_skip“. Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist nicht der Name des Elements, nicht des serial-Containers und nicht der Name von FindList.
- `type` – Grafik/type eines Artikels oder body mobile. Zum Beispiel ist 0x0EED Gold, 0x0191 ist ein weiblicher menschlicher Körper. Zahl oder numerische Zeichenfolge („0x0EED“, „3821“); -1/anderes Negativ/0xFFFF - beliebig type. Werte größer als 65535 sind nicht zulässig. Für mehrere type fügen Sie mehrere Regeln hinzu.
- `color` – Farbton: 0 – nur ungefärbt, 0x0044 – Beispiel für eine exakte Farbe; negativ oder 0xFFFF - beliebig. Werte größer als 65535 sind nicht zulässig. In „Hinzufügen“ ist der Standardwert 1. Typ und hue innerhalb einer Regel werden durch eine UND-Bedingung verbunden; andere Regeln - ODER.

<a name="uo-addignorelist-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Verwendung in einer separaten Zeile ohne var Ergebnis = und ohne Ankreuzen von =true. Der Befehl ändert den lokalen Filter; gibt die Anzahl der Elemente nicht zurück und sendet nichts an den Server.

<a name="uo-addignorelist-verhalten"></a>
### Verhalten

- Fügt der durch das FIRST-Argument angegebenen Liste hinzu, unabhängig von der aktuell ausgewählten Liste. Wiederholte numerisch identische Paare werden nicht dupliziert.
- Die benannte Liste enthält die Regeln graphic/type + hue, und die reguläre Ignore enthält die spezifischen serial. Dabei handelt es sich um verschiedene Filter: Sie werden kombiniert, wenn die Suche sie unterstützt. Objekte bleiben sichtbar und für direkte UseObject/MoveItem zugänglich; Dies ist kein Hide oder Handlungsverbot.
- Beim Listennamen wird die Groß-/Kleinschreibung nicht beachtet. Randräume werden entfernt. Eine benannte Liste ist aktiv, zunächst standardmäßig. AddIgnoreList wählt es nicht automatisch aus. SelectIgnoreList("") deaktiviert nur den benannten Filter.
- Die Regeln gelten für neue Suchanfragen, einschließlich der hochgeladenen Elemente, NACHDEM sie hinzugefügt wurden. Das bereits empfangene Array und das vorherige Ergebnis FindCount werden erst bei einer erneuten Suche neu berechnet. Wählen Sie keine Liste mit der Regel -1,-1 aus, es sei denn, Sie möchten alles ausschließen.
- Der Filter berücksichtigt FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx und erweiterte Auswahlen GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, sofern vorhanden, umgeht sowohl serial als auch type/hue. Die vollständige Aufzählung GetContent/GetEquipment, GetWorldItems() ohne Argumente und die verbale Aufzählung FindMobile(human,near,...) verwenden diese Regeln nicht.
- GetIgnoreList gibt nur explizit hinzugefügtes serial zurück; Die Zeilen der benannten Liste sind in diesem Array nicht enthalten. IgnoreReset löscht den gesamten serial-Filter, IgnoreOff(serial) entfernt eine serial-Ausnahme; Die genannten Regeln bleiben erhalten. ClearIgnoreList() ohne Argumente löscht beide Ansichten.
- Der Status gehört zum allgemeinen Status der Client-Profilskripte. Die Änderung wirkt sich auf andere Skripte mit diesem Status aus. Die Einstellungen sind im gespeicherten Snapshot enthalten. Nach der Änderung der Regeln kann ein anderes Skript bereits eine Suche mit dem zuvor erstellten Snapshot durchführen – bei der nächsten Suche wird das Update angezeigt.

<a name="uo-addignorelist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-addignorelist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddIgnoreList");
UO.AddIgnoreList("simple_skip", 0x0EED);
```

<a name="uo-addignorelist-1-überspringen-sie-alle-goldstapel-wenn-sie-auf-dem-boden-suchen--direktes-skript"></a>
#### 1. Überspringen Sie alle Goldstapel, wenn Sie auf dem Boden suchen – direktes Skript

**Parameter und Ablauf:**

- loot_skip – Name festlegen. Die fehlende Farbe bedeutet irgendein hue. FindType gibt den Hex-String ID oder den leeren String zurück; Hier wird das Ergebnis unter next_loot gespeichert und das Element wird nicht verschoben. Bei der Suche nach Land kann man auch mobile finden.

```csharp
UO.AddIgnoreList("loot_skip", 0x0EED);
UO.SelectIgnoreList("loot_skip");
var item = UO.FindType(-1, -1, "ground");
if (Truth(item == ""))
{
    UO.Print("No unignored ground object found");
    return null;
}
UO.AddObject("next_loot", item);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addignorelist-2-schließen-sie-nur-eine-farbe-der-robe-aus--skriptfunktion"></a>
#### 2. Schließen Sie nur eine Farbe der Robe aus – Skriptfunktion

**Parameter und Ablauf:**

- 0x1F03 - graphic Roben; 0x0044 ist ein Beispiel für eine geschützte Farbe. Robu ermöglicht eine weitere hue-Suche. Dies ist ein Schutz vor Auswahl durch Filtersuche, nicht vor direktem MoveItem durch das bekannte ID.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044);
    UO.SelectIgnoreList("keep_colored");
    var robe = UO.FindType(0x1F03, -1, "backpack");
    if (Truth(robe != ""))
    {
        UO.AddObject("candidate_robe", robe);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addignorelist-3-erstellen-sie-zwei-unabhängige-sätze-und-schließen-sie-einen-ein--die-skriptklasse"></a>
#### 3. Erstellen Sie zwei unabhängige Sätze und schließen Sie einen ein – die Skriptklasse

**Parameter und Ablauf:**

- Regeln werden in beiden Listen gespeichert. Um sowohl Gold als auch Roben gleichzeitig auszuschließen, fügen Sie beide type derselben Liste hinzu.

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
        UO.AddIgnoreList("skip_gold", 0x0EED);
        UO.AddIgnoreList("skip_robes", 0x1F03);
        UO.SelectIgnoreList("skip_gold");
        UO.SelectIgnoreList("skip_robes");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addignorelist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-addignorelist-uoaddignorelistlist-type--uoaddignorelistanyany"></a>
#### `UO.AddIgnoreList(list, type)` — `UO.AddIgnoreList(Any,Any)`

**Parameter:** `list` (Any), `type` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-5#helper-5c50aff578bce349).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](DE-Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addignorelist":

                    state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]),

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1);

                    break;
```

<a name="uo-addignorelist-uoaddignorelistlist-type-color--uoaddignorelistanyanyany"></a>
#### `UO.AddIgnoreList(list, type, color)` — `UO.AddIgnoreList(Any,Any,Any)`

**Parameter:** `list` (Any), `type` (Any), `color` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-5#helper-5c50aff578bce349).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](DE-Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addignorelist":

                    state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]),

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearbadlocationlist"></a>
## UO.ClearBadLocationList

[Українська](UO-Topic-search#uo-clearbadlocationlist) · [Русский](RU-UO-Topic-search#uo-clearbadlocationlist) · [English](EN-UO-Topic-search#uo-clearbadlocationlist) · [Deutsch](DE-UO-Topic-search#uo-clearbadlocationlist) · [Français](FR-UO-Topic-search#uo-clearbadlocationlist) · [Italiano](IT-UO-Topic-search#uo-clearbadlocationlist) · [Español](ES-UO-Topic-search#uo-clearbadlocationlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearbadlocationlist) · [日本語](JA-UO-Topic-search#uo-clearbadlocationlist) · [한국어](KO-UO-Topic-search#uo-clearbadlocationlist)

<a name="uo-clearbadlocationlist-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClearBadLocationList();
```

Löscht alle von SetBadLocation gespeicherten Paare.

<a name="uo-clearbadlocationlist-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-clearbadlocationlist-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; es ist nicht true/false oder die Anzahl der Schritte.

<a name="uo-clearbadlocationlist-verhalten"></a>
### Verhalten

- Ändert nicht die Karte, Charaktere oder Hindernisse auf dem Server. Nur die Anwendungslaufzeitliste wird gelöscht.
- Das bereits empfangene Pfadarray und der Snapshot der Verbote der Laufroute werden nicht verändert. Für ein neues Ergebnis wiederholen Sie die Pfadanforderung oder starten die Bewegung erneut. Die Liste SetBadObject wird separat gelöscht.

<a name="uo-clearbadlocationlist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clearbadlocationlist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClearBadLocationList");
UO.ClearBadLocationList();
```

<a name="uo-clearbadlocationlist-1-übersichtliche-liste--direktes-skript"></a>
#### 1. Übersichtliche Liste – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Parameter.
- Es gibt keinen Rückgabewert.

```csharp
UO.ClearBadLocationList();
```

<a name="uo-clearbadlocationlist-2-starten-sie-eine-neue-reihe-von-verboten--skriptfunktion"></a>
#### 2. Starten Sie eine neue Reihe von Verboten – Skriptfunktion

**Parameter und Ablauf:**

- Zuerst werden die vorherigen Paare gelöscht, dann wird ein neues hinzugefügt.
- Dabei handelt es sich weder um ein physisches Hindernis noch um eine Änderung der Kundenkarte.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

<a name="uo-clearbadlocationlist-3-berechnung-nach-reinigung-wiederholen--szenarioklasse"></a>
#### 3. Berechnung nach Reinigung wiederholen – Szenarioklasse

**Parameter und Ablauf:**

- Das Ziel liegt vier Zellen östlich, Optimiert=true, Genauigkeit=0.
- Ein leeres Array nach dem Löschen kann auf ein allgemeines Hindernis oder eine Suchbeschränkung zurückzuführen sein.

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
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearbadlocationlist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-clearbadlocationlist-uoclearbadlocationlist--uoclearbadlocationlist"></a>
#### `UO.ClearBadLocationList()` — `UO.ClearBadLocationList()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-1#helper-14ef9787c740ea3e).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearbadobjectlist"></a>
## UO.ClearBadObjectList

[Українська](UO-Topic-search#uo-clearbadobjectlist) · [Русский](RU-UO-Topic-search#uo-clearbadobjectlist) · [English](EN-UO-Topic-search#uo-clearbadobjectlist) · [Deutsch](DE-UO-Topic-search#uo-clearbadobjectlist) · [Français](FR-UO-Topic-search#uo-clearbadobjectlist) · [Italiano](IT-UO-Topic-search#uo-clearbadobjectlist) · [Español](ES-UO-Topic-search#uo-clearbadobjectlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearbadobjectlist) · [日本語](JA-UO-Topic-search#uo-clearbadobjectlist) · [한국어](KO-UO-Topic-search#uo-clearbadobjectlist)

<a name="uo-clearbadobjectlist-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClearBadObjectList();
```

Entfernt alle type/hue/Radiusregeln, die von SetBadObject in der aktuellen Laufzeit hinzugefügt wurden.

<a name="uo-clearbadobjectlist-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-clearbadobjectlist-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; es ist nicht true/false oder die Anzahl der Schritte.

<a name="uo-clearbadobjectlist-verhalten"></a>
### Verhalten

- Es gibt keine Parameter. Ein erneuter Anruf, wenn die Liste leer ist, ist sicher.
- Reinigt SetBadLocation nicht und entfernt keine natürlichen Hindernisse. Eine neue Bewegungs- oder Pfadanforderung verwendet die gelöschte Liste; Die zuvor gestartete Route speichert einen eigenen Snapshot.

<a name="uo-clearbadobjectlist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clearbadobjectlist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClearBadObjectList");
UO.ClearBadObjectList();
```

<a name="uo-clearbadobjectlist-1-elementregeln-zurücksetzen--direktes-skript"></a>
#### 1. Elementregeln zurücksetzen – Direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente; Der Anruf wird auf einer separaten Leitung aufgezeichnet.
- Es gibt kein Ergebnis true/false und es gibt keine Anzahl gelöschter Regeln.

```csharp
UO.ClearBadObjectList();
```

<a name="uo-clearbadobjectlist-2-regelsatz-ersetzen--skriptfunktion"></a>
#### 2. Regelsatz ersetzen – Skriptfunktion

**Parameter und Ablauf:**

- Nach dem Löschen wird nur type=0x398C einer beliebigen Farbe hinzugefügt.
- Radius=2 schließt ein 5×5-Quadrat um geeignete Elemente in der nächsten Route aus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

<a name="uo-clearbadobjectlist-3-pfad-nach-vollständigem-zurücksetzen-der-anwendungsverbote-neu-berechnen---skriptklasse"></a>
#### 3. Pfad nach vollständigem Zurücksetzen der Anwendungsverbote neu berechnen - Skriptklasse

**Parameter und Ablauf:**

- Die beiden Listen sind unabhängig: Beide Befehle werden aufgerufen, um beide zurückzusetzen.
- Die drei Quadrate im Osten sind ein Beispiel für ein Ziel. Passierbarkeit der Karte, Höhe und Suchlimit bleiben erhalten; Ein leeres Array ist immer noch ein gültiges Ergebnis.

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearbadobjectlist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-clearbadobjectlist-uoclearbadobjectlist--uoclearbadobjectlist"></a>
#### `UO.ClearBadObjectList()` — `UO.ClearBadObjectList()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-8#helper-8c66bd14721298cc).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clearbadobjectlist": state.BadObjects.Clear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearfindlist"></a>
## UO.ClearFindList

[Українська](UO-Topic-search#uo-clearfindlist) · [Русский](RU-UO-Topic-search#uo-clearfindlist) · [English](EN-UO-Topic-search#uo-clearfindlist) · [Deutsch](DE-UO-Topic-search#uo-clearfindlist) · [Français](FR-UO-Topic-search#uo-clearfindlist) · [Italiano](IT-UO-Topic-search#uo-clearfindlist) · [Español](ES-UO-Topic-search#uo-clearfindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearfindlist) · [日本語](JA-UO-Topic-search#uo-clearfindlist) · [한국어](KO-UO-Topic-search#uo-clearfindlist)

<a name="uo-clearfindlist-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClearFindList();
void UO.ClearFindList(object? list);
```

Entfernt die Definitionen eines benannten Suchsatzes oder aller Sätze AddFindList der aktuellen Laufzeit. Wird vor der Neukonfiguration von Filtern verwendet, um eine Anhäufung von Regeln zu verhindern.

<a name="uo-clearfindlist-parameter"></a>
### Parameter

- `list` – Der Name des Regelsatzes, zum Beispiel „loot“. Übergeben Sie die Zeichenfolge ohne |: Dieses Zeichen wird als Trennzeichen innerhalb des Datensatzes verwendet. Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist kein serial-Container oder ein Array gefundener Elemente. Fehlt das Argument, werden ALLE Definitionen von AddFindList in dieser Laufzeit entfernt.

<a name="uo-clearfindlist-rückgabewert"></a>
### Rückgabewert

void: Kein Rückgabewert. Weisen Sie den Aufruf keiner Variablen zu und testen Sie ihn nicht auf true/1. Der Status der Definitionen kann abgeleitet werden UO.InfoFindList(); die Suche selbst wird separat über UO.FindList() gestartet.

<a name="uo-clearfindlist-verhalten"></a>
### Verhalten

- Definitionen befinden sich im Status der angegebenen Skriptlaufzeit. Eine unabhängige andere Laufzeit verfügt über einen eigenen Satz. Durch das Schließen des IDE-Fensters werden diese Regeln nicht gelöscht. Dies ist keine Einstellungsdatei oder eine Liste globaler Spielobjekte.
- AddFindList hängt den Eintrag am Ende an; Wiederholungen werden nicht gelöscht. Um Ihr Kit erneut bereitzustellen, rufen Sie zunächst ClearFindList("Name") auf. Durch das Ändern von Definitionen werden bereits empfangene FindItem/FindCount/GetFoundItems nicht gelöscht.
- Der Datensatz speichert Textfelder. Das numerische Literal 0x0EED wird als „3821“ gespeichert, die Zeichenfolge „0x0EED“ wird als „0x0EED“ gespeichert. Die Suche wandelt beide Optionen in eine Zahl um und DeleteFindList vergleicht den gespeicherten Text. Verwenden Sie beim Hinzufügen und Löschen dasselbe Formular.
- Der unbekannte Name in FindList ist kein leerer registrierter Satz: Die Engine versucht, ihn als Liste numerischer Typen zu analysieren. Ein nicht numerischer Name verursacht einen Konvertierungsfehler. Erstellen Sie nach dem Löschen des letzten Eintrags einen neuen Satz, bevor Sie nach diesem Namen suchen.
- Ein nicht vorhandener Name ist sicher: Es wird nichts gelöscht. Der Befehl entfernt keine Spielgegenstände, löscht Ignore nicht und bricht die Bewegung nicht ab.

<a name="uo-clearfindlist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clearfindlist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClearFindList");
UO.ClearFindList();
```

<a name="uo-clearfindlist-1-einen-satz-neu-konfigurieren--direktes-skript"></a>
#### 1. Einen Satz neu konfigurieren – direktes Skript

**Parameter und Ablauf:**

- Innerhalb von BuildLoot wird nur Beute gelöscht. Andere benannte Sätze dieses Skripts bleiben erhalten.

```csharp
BuildLoot();
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

<a name="uo-clearfindlist-2-saisonales-set-ersetzen-ersatz-behalten--skriptfunktion"></a>
#### 2. Saisonales Set ersetzen, Ersatz behalten – Skriptfunktion

**Parameter und Ablauf:**

- Das SEASON-Register ist nicht wichtig. Reserve bleibt; In der Saison gibt es jetzt nur noch das neue type/hue. Nach der Bereinigung wird zunächst der Datensatz hinzugefügt, anschließend ist die Suche nach Namen möglich.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddFindList("reserve", 0x0EED);
    UO.AddFindList("season", 0x0F7A);
    UO.ClearFindList("SEASON");
    UO.AddFindList("season", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="uo-clearfindlist-3-vollständiger-reset-vor-neuem-skriptmodus--skriptklasse"></a>
#### 3. Vollständiger Reset vor neuem Skriptmodus – Skriptklasse

**Parameter und Ablauf:**

- ClearFindList() wirkt sich auf alle Definitionen der aktuellen Laufzeit aus, daher ist eine selbstbenennende Form normalerweise besser für eine Bibliotheksprozedur.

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
        UO.AddFindList("old_loot", 0x0EED);
        UO.AddFindList("old_watch", 0x0190);
        UO.AddFindList("old_watch", 0x0191);
        UO.ClearFindList();
        UO.AddFindList("current", 0x0F7A, -1);
        var found = UO.FindList("current", "backpack");
        if (Truth(found != ""))
        {
            UO.AddObject("current_supply", found);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearfindlist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-clearfindlist-uoclearfindlist--uoclearfindlist"></a>
#### `UO.ClearFindList()` — `UO.ClearFindList()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-6a92903e09756c67).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](DE-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clearfindlist":

                    if (arguments.Length == 0) LegacyList("AddFindList").Clear();

                    else LegacyList("AddFindList").RemoveAll(value => value.Split('|')[0]

                        .Equals(Text(0), StringComparison.OrdinalIgnoreCase));

                    break;
```

<a name="uo-clearfindlist-uoclearfindlistlist--uoclearfindlistany"></a>
#### `UO.ClearFindList(list)` — `UO.ClearFindList(Any)`

**Parameter:** `list` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-6a92903e09756c67).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](DE-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clearfindlist":

                    if (arguments.Length == 0) LegacyList("AddFindList").Clear();

                    else LegacyList("AddFindList").RemoveAll(value => value.Split('|')[0]

                        .Equals(Text(0), StringComparison.OrdinalIgnoreCase));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearignorelist"></a>
## UO.ClearIgnoreList

[Українська](UO-Topic-search#uo-clearignorelist) · [Русский](RU-UO-Topic-search#uo-clearignorelist) · [English](EN-UO-Topic-search#uo-clearignorelist) · [Deutsch](DE-UO-Topic-search#uo-clearignorelist) · [Français](FR-UO-Topic-search#uo-clearignorelist) · [Italiano](IT-UO-Topic-search#uo-clearignorelist) · [Español](ES-UO-Topic-search#uo-clearignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearignorelist) · [日本語](JA-UO-Topic-search#uo-clearignorelist) · [한국어](KO-UO-Topic-search#uo-clearignorelist)

<a name="uo-clearignorelist-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClearIgnoreList();
void UO.ClearIgnoreList(object? list);
```

Setzt Suchausnahmen zurück. Mit einem Namen – nur ein Satz type/hue. Keine Argumente – alle benannten Mengen und alle serial, die bis Ignore hinzugefügt wurden. Es ist sinnvoll, eine neue Sortierung mit sauberen Regeln zu beginnen.

<a name="uo-clearignorelist-parameter"></a>
### Parameter

- `list` – Beliebiger, nicht leerer Name, zum Beispiel „loot_skip“. Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist nicht der Name des Elements, nicht des serial-Containers und nicht der Name von FindList. Optional. Sein Fehlen bedeutet einen allgemeinen Reset, nicht nur die aktive Liste.

<a name="uo-clearignorelist-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Verwendung in einer separaten Zeile ohne var Ergebnis = und ohne Ankreuzen von =true. Der Befehl ändert den lokalen Filter; gibt die Anzahl der Elemente nicht zurück und sendet nichts an den Server.

<a name="uo-clearignorelist-verhalten"></a>
### Verhalten

- ClearIgnoreList("Name") entspricht im Ergebnis DeleteIgnoreList("Name"). Eine leere Zeichenfolge ist hier nicht zulässig; Zum Deaktivieren ohne Löschen verwenden Sie SelectIgnoreList("").
- Die benannte Liste enthält die Regeln graphic/type + hue, und die reguläre Ignore enthält die spezifischen serial. Dabei handelt es sich um verschiedene Filter: Sie werden kombiniert, wenn die Suche sie unterstützt. Objekte bleiben sichtbar und für direkte UseObject/MoveItem zugänglich; Dies ist kein Hide oder Handlungsverbot.
- Beim Listennamen wird die Groß-/Kleinschreibung nicht beachtet. Randräume werden entfernt. Eine benannte Liste ist aktiv, zunächst standardmäßig. AddIgnoreList wählt es nicht automatisch aus. SelectIgnoreList("") deaktiviert nur den benannten Filter.
- Die Regeln gelten für neue Suchanfragen, einschließlich der hochgeladenen Elemente, NACHDEM sie hinzugefügt wurden. Das bereits empfangene Array und das vorherige Ergebnis FindCount werden erst bei einer erneuten Suche neu berechnet. Wählen Sie keine Liste mit der Regel -1,-1 aus, es sei denn, Sie möchten alles ausschließen.
- Der Filter berücksichtigt FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx und erweiterte Auswahlen GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, sofern vorhanden, umgeht sowohl serial als auch type/hue. Die vollständige Aufzählung GetContent/GetEquipment, GetWorldItems() ohne Argumente und die verbale Aufzählung FindMobile(human,near,...) verwenden diese Regeln nicht.
- GetIgnoreList gibt nur explizit hinzugefügtes serial zurück; Die Zeilen der benannten Liste sind in diesem Array nicht enthalten. IgnoreReset löscht den gesamten serial-Filter, IgnoreOff(serial) entfernt eine serial-Ausnahme; Die genannten Regeln bleiben erhalten. ClearIgnoreList() ohne Argumente löscht beide Ansichten.
- Der Status gehört zum allgemeinen Status der Client-Profilskripte. Die Änderung wirkt sich auf andere Skripte mit diesem Status aus. Die Einstellungen sind im gespeicherten Snapshot enthalten. Nach der Änderung der Regeln kann ein anderes Skript bereits eine Suche mit dem zuvor erstellten Snapshot durchführen – bei der nächsten Suche wird das Update angezeigt.

<a name="uo-clearignorelist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clearignorelist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClearIgnoreList");
UO.ClearIgnoreList();
```

<a name="uo-clearignorelist-1-löschen-sie-den-temporären-satz-und-behalten-sie-den-rest-bei--direktes-skript"></a>
#### 1. Löschen Sie den temporären Satz und behalten Sie den Rest bei – direktes Skript

**Parameter und Ablauf:**

- Vorübergehend entfernt, Roben bleiben weiterhin ausgeschlossen. Die reguläre Liste serial wird nicht gelöscht.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.AddIgnoreList("keep", 0x1F03);
UO.ClearIgnoreList("temporary");
UO.SelectIgnoreList("keep");
```

<a name="uo-clearignorelist-2-suche-ohne-vorherige-ausnahmen-starten--skriptfunktion"></a>
#### 2. Suche ohne vorherige Ausnahmen starten – Skriptfunktion

**Parameter und Ablauf:**

- Ohne Argumente werden beide Arten von Ausnahmen ausgelöst. Alte Variablen/Arrays werden nicht gelöscht. Das neue FindType regeneriert das Ergebnis.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearIgnoreList();
    var item = UO.FindType(0x0EED, -1, "ground");
    if (Truth(item != ""))
    {
        UO.AddObject("fresh_gold", item);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clearignorelist-3-satzinhalte-ersetzen--skriptklasse"></a>
#### 3. Satzinhalte ersetzen – Skriptklasse

**Parameter und Ablauf:**

- Alte Sortierregeln wurden entfernt, bevor neue hinzugefügt wurden: alles Gold und nur die Farbe 0x0044 auf der Robe. Zwischen einzelnen Befehlen kann ein anderes Skript einen Zwischenstatus sehen.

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
        UO.ClearIgnoreList("sorting");
        UO.AddIgnoreList("sorting", 0x0EED);
        UO.AddIgnoreList("sorting", 0x1F03, 0x0044);
        UO.SelectIgnoreList("sorting");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearignorelist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-clearignorelist-uoclearignorelist--uoclearignorelist"></a>
#### `UO.ClearIgnoreList()` — `UO.ClearIgnoreList()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-4#helper-44f2ee4f5c0a76b4).
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](DE-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](DE-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](DE-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clearignorelist":

                    if (arguments.Length == 0)

                    {

                        IgnoreReset();

                        state.IgnoreTypeLists.Clear();

                    }

                    else

                        state.IgnoreTypeLists.Remove(Text(0));

                    break;
```

<a name="uo-clearignorelist-uoclearignorelistlist--uoclearignorelistany"></a>
#### `UO.ClearIgnoreList(list)` — `UO.ClearIgnoreList(Any)`

**Parameter:** `list` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-4#helper-44f2ee4f5c0a76b4).
- [`InjectionScript.Runtime.InjectionApiUO.IgnoreReset`](DE-Runtime-Helpers-5#helper-54efd6ebcecd42b1): `IgnoreReset()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Clear`](DE-Runtime-Helpers-F#helper-f3810679ce130441): `state.IgnoreTypeLists.Clear()`.
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](DE-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clearignorelist":

                    if (arguments.Length == 0)

                    {

                        IgnoreReset();

                        state.IgnoreTypeLists.Clear();

                    }

                    else

                        state.IgnoreTypeLists.Remove(Text(0));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-count"></a>
## UO.Count

[Українська](UO-Topic-search#uo-count) · [Русский](RU-UO-Topic-search#uo-count) · [English](EN-UO-Topic-search#uo-count) · [Deutsch](DE-UO-Topic-search#uo-count) · [Français](FR-UO-Topic-search#uo-count) · [Italiano](IT-UO-Topic-search#uo-count) · [Español](ES-UO-Topic-search#uo-count) · [繁體中文](ZH-TW-UO-Topic-search#uo-count) · [日本語](JA-UO-Topic-search#uo-count) · [한국어](KO-UO-Topic-search#uo-count)

<a name="uo-count-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Count(object? @type);
int UO.Count(object? @type, object? color);
int UO.Count(object? @type, object? color, object? container);
```

Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.

<a name="uo-count-parameter"></a>
### Parameter

- `type` – Grafik/type eines Artikels (z. B. 0x0EED), nicht serial. -1 oder 0xFFFF – jedes type.
- `color` – Farbton des Artikels; -1 oder 0xFFFF – jede Farbe. In Count(type) und CountGround(type) ist der Standardwert 1.
- `container` – In Count(type,Farbe,Container): my oder numerisch -1 – alle Gegenstände, deren Stammbesitzer self ist (einschließlich Ausrüstung und verschachtelte Taschen); backpack/serial – der Inhalt des angegebenen Containers ist rekursiv; UO.Ground(), explizit 0/"0", ground oder 1 – Gegenstände und Mobilgeräte am Boden. In CountEx bedeuten die Ziffern -1 und 0xFFFFFFFF auch Grund, aber das konkrete serial bedeutet nur direkten Inhalt. CountEx nimmt backpack und benennt AddObject; Unbekannter Name verursacht Skriptfehler. Überprüfen Sie das resultierende serial vor dem Aufruf: Eine explizite Null wählt den Boden und nicht den fehlenden Container aus.

<a name="uo-count-rückgabewert"></a>
### Rückgabewert

int – Summe max(1, Menge) der gefundenen Elemente; Jedes Mobiltelefon fügt 1 hinzu. 0 keine Übereinstimmungen. Dabei handelt es sich um die Anzahl der Einheiten, nicht um die Anzahl der Stapel. FindItem, FindCount, FindFullQuantity und GetFoundItems werden gleichzeitig aktualisiert.

<a name="uo-count-verhalten"></a>
### Verhalten

- Count sucht mit einem oder zwei Argumenten nach Gegenständen, die self gehören, einschließlich Ausrüstung und verschachtelten Taschen. CountGround sucht immer nach Grundstücken, einschließlich passender Mobiles, jedoch ohne self.
- Count(type,Farbe,serial) umgeht verschachtelte Taschen, CountEx(type,Farbe,serial) – nur direkte Inhalte. Die Einschränkungen FindDistance/FindVertical gelten für Land; Ignore gilt für gefundene Objekte.
- Das Ergebnis hängt vom Inhalt der bereits erhaltenen Behälter ab. Es erfolgt keine automatische Öffnung oder Serveranfrage für eine vollständige Inventur.

<a name="uo-count-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-count-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Count(0x0EED, -1, "backpack");
UO.Print("Count: " + Convert.ToString(result));
```

<a name="uo-count-1-goldeinheiten-berechnen--direktes-skript"></a>
#### 1. Goldeinheiten berechnen – direktes Skript

**Parameter und Ablauf:**

- type=0x0EED, Farbe=-1. Bereich - Rucksack; Berücksichtigen Sie den Rekursivitätsunterschied Count/CountEx.
- Ein Fuß von 1000 Stricheinheiten = 1000, nicht 1.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-count-2-einheiten-und-anzahl-der-objekte-getrennt-anzeigen--skriptfunktion"></a>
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

<a name="uo-count-3-fahren-sie-nur-fort-wenn-genügend-menge-vorhanden-ist--szenarioklasse"></a>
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
<a name="uo-count-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-count-uocounttype--uocountany"></a>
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

<a name="uo-count-uocounttype-color--uocountanyany"></a>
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

<a name="uo-count-uocounttype-color-container--uocountanyanyany"></a>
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

---

<a name="uo-countex"></a>
## UO.CountEx

[Українська](UO-Topic-search#uo-countex) · [Русский](RU-UO-Topic-search#uo-countex) · [English](EN-UO-Topic-search#uo-countex) · [Deutsch](DE-UO-Topic-search#uo-countex) · [Français](FR-UO-Topic-search#uo-countex) · [Italiano](IT-UO-Topic-search#uo-countex) · [Español](ES-UO-Topic-search#uo-countex) · [繁體中文](ZH-TW-UO-Topic-search#uo-countex) · [日本語](JA-UO-Topic-search#uo-countex) · [한국어](KO-UO-Topic-search#uo-countex)

<a name="uo-countex-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.CountEx(object? objType, object? color, object? container);
```

Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.

<a name="uo-countex-parameter"></a>
### Parameter

- `objType` – Grafik/type eines Artikels (z. B. 0x0EED), nicht serial. -1 oder 0xFFFF – jedes type.
- `color` – Farbton des Artikels; -1 oder 0xFFFF – jede Farbe. In Count(type) und CountGround(type) ist der Standardwert 1.
- `container` – In Count(type,Farbe,Container): my oder numerisch -1 – alle Gegenstände, deren Stammbesitzer self ist (einschließlich Ausrüstung und verschachtelte Taschen); backpack/serial – der Inhalt des angegebenen Containers ist rekursiv; UO.Ground(), explizit 0/"0", ground oder 1 – Gegenstände und Mobilgeräte am Boden. In CountEx bedeuten die Ziffern -1 und 0xFFFFFFFF auch Grund, aber das konkrete serial bedeutet nur direkten Inhalt. CountEx nimmt backpack und benennt AddObject; Unbekannter Name verursacht Skriptfehler. Überprüfen Sie das resultierende serial vor dem Aufruf: Eine explizite Null wählt den Boden und nicht den fehlenden Container aus.

<a name="uo-countex-rückgabewert"></a>
### Rückgabewert

int – Summe max(1, Menge) der gefundenen Elemente; Jedes Mobiltelefon fügt 1 hinzu. 0 keine Übereinstimmungen. Dabei handelt es sich um die Anzahl der Einheiten, nicht um die Anzahl der Stapel. FindItem, FindCount, FindFullQuantity und GetFoundItems werden gleichzeitig aktualisiert.

<a name="uo-countex-verhalten"></a>
### Verhalten

- Count sucht mit einem oder zwei Argumenten nach Gegenständen, die self gehören, einschließlich Ausrüstung und verschachtelten Taschen. CountGround sucht immer nach Grundstücken, einschließlich passender Mobiles, jedoch ohne self.
- Count(type,Farbe,serial) umgeht verschachtelte Taschen, CountEx(type,Farbe,serial) – nur direkte Inhalte. Die Einschränkungen FindDistance/FindVertical gelten für Land; Ignore gilt für gefundene Objekte.
- Das Ergebnis hängt vom Inhalt der bereits erhaltenen Behälter ab. Es erfolgt keine automatische Öffnung oder Serveranfrage für eine vollständige Inventur.

<a name="uo-countex-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-countex-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.CountEx(0x0EED, -1, "backpack");
UO.Print("CountEx: " + Convert.ToString(result));
```

<a name="uo-countex-1-goldeinheiten-berechnen--direktes-skript"></a>
#### 1. Goldeinheiten berechnen – direktes Skript

**Parameter und Ablauf:**

- type=0x0EED, Farbe=-1. Bereich - Rucksack; Berücksichtigen Sie den Rekursivitätsunterschied Count/CountEx.
- Ein Fuß von 1000 Stricheinheiten = 1000, nicht 1.

```csharp
var units = UO.CountEx(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-countex-2-einheiten-und-anzahl-der-objekte-getrennt-anzeigen--skriptfunktion"></a>
#### 2. Einheiten und Anzahl der Objekte getrennt anzeigen – Skriptfunktion

**Parameter und Ablauf:**

- FindCount wird unmittelbar nach Count gelesen, vor einer weiteren Suche.
- Zwei Stapel von 50 ergeben 2 Gegenstände und 100 Einheiten.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var units = UO.CountEx(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-countex-3-fahren-sie-nur-fort-wenn-genügend-menge-vorhanden-ist--szenarioklasse"></a>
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
        var units = UO.CountEx(0x0EED, -1, "backpack");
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
<a name="uo-countex-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-countex-uocountexobjtype-color-container--uocountexanyanyany"></a>
#### `UO.CountEx(objType, color, container)` — `UO.CountEx(Any,Any,Any)`

**Parameter:** `objType` (Any), `color` (Any), `container` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-fcdccc334718ea55).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](DE-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::StealthContainer`](DE-Runtime-Helpers-0#helper-09b9a361f969b594): `StealthContainer(2)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity`](DE-Runtime-Helpers-E#helper-ed35e022d34774c5): `bridge.FindFullQuantity()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "countex":

                    bridge.FindType(ResolveType(arguments[0]), Arg(1), StealthContainer(2), -1, false);

                    return new InjectionValue(bridge.FindFullQuantity());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-countground"></a>
## UO.CountGround

[Українська](UO-Topic-search#uo-countground) · [Русский](RU-UO-Topic-search#uo-countground) · [English](EN-UO-Topic-search#uo-countground) · [Deutsch](DE-UO-Topic-search#uo-countground) · [Français](FR-UO-Topic-search#uo-countground) · [Italiano](IT-UO-Topic-search#uo-countground) · [Español](ES-UO-Topic-search#uo-countground) · [繁體中文](ZH-TW-UO-Topic-search#uo-countground) · [日本語](JA-UO-Topic-search#uo-countground) · [한국어](KO-UO-Topic-search#uo-countground)

<a name="uo-countground-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.CountGround(object? @type);
int UO.CountGround(object? @type, object? color);
```

Führt eine Suche durch und fasst die Einheiten der gefundenen Elemente zusammen.

<a name="uo-countground-parameter"></a>
### Parameter

- `type` – Grafik/type eines Artikels (z. B. 0x0EED), nicht serial. -1 oder 0xFFFF – jedes type.
- `color` – Farbton des Artikels; -1 oder 0xFFFF – jede Farbe. In Count(type) und CountGround(type) ist der Standardwert 1.

<a name="uo-countground-rückgabewert"></a>
### Rückgabewert

int – Summe max(1, Menge) der gefundenen Elemente; Jedes Mobiltelefon fügt 1 hinzu. 0 keine Übereinstimmungen. Dabei handelt es sich um die Anzahl der Einheiten, nicht um die Anzahl der Stapel. FindItem, FindCount, FindFullQuantity und GetFoundItems werden gleichzeitig aktualisiert.

<a name="uo-countground-verhalten"></a>
### Verhalten

- Count sucht mit einem oder zwei Argumenten nach Gegenständen, die self gehören, einschließlich Ausrüstung und verschachtelten Taschen. CountGround sucht immer nach Grundstücken, einschließlich passender Mobiles, jedoch ohne self.
- Count(type,Farbe,serial) umgeht verschachtelte Taschen, CountEx(type,Farbe,serial) – nur direkte Inhalte. Die Einschränkungen FindDistance/FindVertical gelten für Land; Ignore gilt für gefundene Objekte.
- Das Ergebnis hängt vom Inhalt der bereits erhaltenen Behälter ab. Es erfolgt keine automatische Öffnung oder Serveranfrage für eine vollständige Inventur.

<a name="uo-countground-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-countground-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.CountGround(0x0EED, -1);
UO.Print("CountGround: " + Convert.ToString(result));
```

<a name="uo-countground-1-goldeinheiten-berechnen--direktes-skript"></a>
#### 1. Goldeinheiten berechnen – direktes Skript

**Parameter und Ablauf:**

- type=0x0EED, Farbe=-1. Fläche ist das Land neben dem Charakter.
- Ein Fuß von 1000 Stricheinheiten = 1000, nicht 1.

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-countground-2-einheiten-und-anzahl-der-objekte-getrennt-anzeigen--skriptfunktion"></a>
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

<a name="uo-countground-3-fahren-sie-nur-fort-wenn-genügend-menge-vorhanden-ist--szenarioklasse"></a>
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
<a name="uo-countground-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-countground-uocountgroundtype--uocountgroundany"></a>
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

<a name="uo-countground-uocountgroundtype-color--uocountgroundanyany"></a>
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

---

<a name="uo-deletefindlist"></a>
## UO.DeleteFindList

[Українська](UO-Topic-search#uo-deletefindlist) · [Русский](RU-UO-Topic-search#uo-deletefindlist) · [English](EN-UO-Topic-search#uo-deletefindlist) · [Deutsch](DE-UO-Topic-search#uo-deletefindlist) · [Français](FR-UO-Topic-search#uo-deletefindlist) · [Italiano](IT-UO-Topic-search#uo-deletefindlist) · [Español](ES-UO-Topic-search#uo-deletefindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-deletefindlist) · [日本語](JA-UO-Topic-search#uo-deletefindlist) · [한국어](KO-UO-Topic-search#uo-deletefindlist)

<a name="uo-deletefindlist-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.DeleteFindList(object? list);
void UO.DeleteFindList(object? list, object? @type);
void UO.DeleteFindList(object? list, object? @type, object? color);
```

Entfernt alle Definitionen, die mit dem angegebenen Listen-, list/type- oder list/type/color-Präfix übereinstimmen. Ermöglicht das Entfernen eines Elementtyps oder eines bestimmten hue, während die übrigen festgelegten Regeln beibehalten werden.

<a name="uo-deletefindlist-parameter"></a>
### Parameter

- `list` – Der Name des Regelsatzes, zum Beispiel „loot“. Übergeben Sie die Zeichenfolge ohne |: Dieses Zeichen wird als Trennzeichen innerhalb des Datensatzes verwendet. Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist kein serial-Container oder ein Array gefundener Elemente.
- `type` – Grafik/type eines Artikels oder body mobile, nicht sein serial. Typischerweise int 0..65535, einschließlich 0x0EED; -1 oder 0xFFFF bedeutet jedes type bei der Suche. Geben Sie einen Wert pro Eintrag an. Mehrere Typen werden durch separate Aufrufe hinzugefügt. Zum Löschen wird der Feldtext verglichen; Durch Überspringen werden alle Namenseinträge gelöscht.
- `color` – Farbton eines Objekts/Körpers, nicht RGB. int 0..65535; 0 – normal hue 0, -1 oder 0xFFFF – beliebig. In AddFindList bedeutet das Überspringen von Farben jedes hue bei der Suche. Zum Löschen ist dies ein Literalfeld, kein Platzhalter: -1 löscht nur Einträge mit -1 explizit gespeichert. Wenn Sie die Farbe weglassen, werden alle Listen-/type-Einträge unabhängig von hue entfernt.

<a name="uo-deletefindlist-rückgabewert"></a>
### Rückgabewert

void: Kein Rückgabewert. Weisen Sie den Aufruf keiner Variablen zu und testen Sie ihn nicht auf true/1. Der Status der Definitionen kann abgeleitet werden UO.InfoFindList(); die Suche selbst wird separat über UO.FindList() gestartet.

<a name="uo-deletefindlist-verhalten"></a>
### Verhalten

- Definitionen befinden sich im Status der angegebenen Skriptlaufzeit. Eine unabhängige andere Laufzeit verfügt über einen eigenen Satz. Durch das Schließen des IDE-Fensters werden diese Regeln nicht gelöscht. Dies ist keine Einstellungsdatei oder eine Liste globaler Spielobjekte.
- AddFindList hängt den Eintrag am Ende an; Wiederholungen werden nicht gelöscht. Um Ihr Kit erneut bereitzustellen, rufen Sie zunächst ClearFindList("Name") auf. Durch das Ändern von Definitionen werden bereits empfangene FindItem/FindCount/GetFoundItems nicht gelöscht.
- Der Datensatz speichert Textfelder. Das numerische Literal 0x0EED wird als „3821“ gespeichert, die Zeichenfolge „0x0EED“ wird als „0x0EED“ gespeichert. Die Suche wandelt beide Optionen in eine Zahl um und DeleteFindList vergleicht den gespeicherten Text. Verwenden Sie beim Hinzufügen und Löschen dasselbe Formular.
- Der unbekannte Name in FindList ist kein leerer registrierter Satz: Die Engine versucht, ihn als Liste numerischer Typen zu analysieren. Ein nicht numerischer Name verursacht einen Konvertierungsfehler. Erstellen Sie nach dem Löschen des letzten Eintrags einen neuen Satz, bevor Sie nach diesem Namen suchen.
- DeleteFindList(list,type,-1) löscht den Zwei-Parameter-Datensatz AddFindList(list,type) nicht: Er hat kein drittes Feld. Alle übereinstimmenden Duplikate werden gelöscht. Eine nicht vorhandene Übereinstimmung ändert nichts.

<a name="uo-deletefindlist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-deletefindlist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.AddFindList("simple_loot", 0x0EED);
UO.Print("Calling UO.DeleteFindList");
UO.DeleteFindList("simple_loot");
```

<a name="uo-deletefindlist-1-alle-farben-desselben-typs-ausschließen--direktes-skript"></a>
#### 1. Alle Farben desselben Typs ausschließen – direktes Skript

**Parameter und Ablauf:**

- Zwei Argumente entfernen beide Goldeinträge: „any hue“ und „hue 0x0044“.

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-deletefindlist-2-entfernen-sie-nur-eine-hue--skriptfunktion"></a>
#### 2. Entfernen Sie nur eine hue – Skriptfunktion

**Parameter und Ablauf:**

- Drei Argumente: Farben, graphic Gold, spezifisch hue. Übrig bleibt nur noch hue 0. In anderen Sets wird dieses graphic nicht entfernt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="uo-deletefindlist-3-entfernen-sie-den-gesamten-satz-und-erstellen-sie-einen-ersatz--skriptklasse"></a>
#### 3. Entfernen Sie den gesamten Satz und erstellen Sie einen Ersatz – Skriptklasse

**Parameter und Ablauf:**

- Ein Argument entfernt alle alten Einträge. Wenn die Regeln durch die Zeile „0x0190“ angegeben wurden, löschen Sie sie mit derselben Zeile oder löschen Sie den Satz nach Namen.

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-deletefindlist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-deletefindlist-uodeletefindlistlist--uodeletefindlistany"></a>
#### `UO.DeleteFindList(list)` — `UO.DeleteFindList(Any)`

**Parameter:** `list` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](DE-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](DE-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a name="uo-deletefindlist-uodeletefindlistlist-type--uodeletefindlistanyany"></a>
#### `UO.DeleteFindList(list, type)` — `UO.DeleteFindList(Any,Any)`

**Parameter:** `list` (Any), `type` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](DE-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](DE-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<a name="uo-deletefindlist-uodeletefindlistlist-type-color--uodeletefindlistanyanyany"></a>
#### `UO.DeleteFindList(list, type, color)` — `UO.DeleteFindList(Any,Any,Any)`

**Parameter:** `list` (Any), `type` (Any), `color` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-7#helper-7ac371d6ed6165e8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](DE-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList("AddFindList")`.
- [`InjectionScript.Runtime.InjectionApiUO.LegacyListEntryMatches`](DE-Runtime-Helpers-5#helper-5f48c993d7580aa5): `LegacyListEntryMatches(value, arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "deletefindlist":

                    LegacyList("AddFindList").RemoveAll(value => LegacyListEntryMatches(value,

                        arguments));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-deleteignorelist"></a>
## UO.DeleteIgnoreList

[Українська](UO-Topic-search#uo-deleteignorelist) · [Русский](RU-UO-Topic-search#uo-deleteignorelist) · [English](EN-UO-Topic-search#uo-deleteignorelist) · [Deutsch](DE-UO-Topic-search#uo-deleteignorelist) · [Français](FR-UO-Topic-search#uo-deleteignorelist) · [Italiano](IT-UO-Topic-search#uo-deleteignorelist) · [Español](ES-UO-Topic-search#uo-deleteignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-deleteignorelist) · [日本語](JA-UO-Topic-search#uo-deleteignorelist) · [한국어](KO-UO-Topic-search#uo-deleteignorelist)

<a name="uo-deleteignorelist-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.DeleteIgnoreList(object? list);
void UO.DeleteIgnoreList(object? list, object? @type);
void UO.DeleteIgnoreList(object? list, object? @type, object? color);
```

Entfernt den gesamten benannten Filter oder ausgewählte Regeln darin. Wird verwendet, wenn ein bestimmtes type oder hue unter Beibehaltung anderer Ausnahmen wieder in die Suche aufgenommen werden muss.

<a name="uo-deleteignorelist-parameter"></a>
### Parameter

- `list` – Beliebiger, nicht leerer Name, zum Beispiel „loot_skip“. Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist nicht der Name des Elements, nicht des serial-Containers und nicht der Name von FindList.
- `type` – Grafik/type eines Artikels oder body mobile. Zum Beispiel ist 0x0EED Gold, 0x0191 ist ein weiblicher menschlicher Körper. Zahl oder numerische Zeichenfolge („0x0EED“, „3821“); -1/anderes Negativ/0xFFFF - beliebig type. Werte größer als 65535 sind nicht zulässig. Für mehrere type fügen Sie mehrere Regeln hinzu. Wenn nicht übertragen, löschen Sie die gesamte Liste; Wenn es ohne Farbe weitergegeben wird, gelten alle Regeln genau wie folgt: type.
- `color` – Farbton: 0 – nur ungefärbt, 0x0044 – Beispiel für eine exakte Farbe; negativ oder 0xFFFF - beliebig. Werte größer als 65535 sind nicht zulässig. In „Hinzufügen“ ist der Standardwert 1. Typ und hue innerhalb einer Regel werden durch eine UND-Bedingung verbunden; andere Regeln - ODER. Legt beim Löschen die genaue Regelmaske fest; -1 entfernt die Regel „Jede Farbe“ und nicht alle einzelnen Farben.

<a name="uo-deleteignorelist-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Verwendung in einer separaten Zeile ohne var Ergebnis = und ohne Ankreuzen von =true. Der Befehl ändert den lokalen Filter; gibt die Anzahl der Elemente nicht zurück und sendet nichts an den Server.

<a name="uo-deleteignorelist-verhalten"></a>
### Verhalten

- Die Zahl 3821 und die Zeichenfolge „0x0EED“ repräsentieren ein type. Das Löschen einer nicht vorhandenen Regel ändert nichts. Der Name der ausgewählten Liste bleibt auch dann erhalten, wenn die Liste selbst gelöscht wird; es wird leer.
- Die benannte Liste enthält die Regeln graphic/type + hue, und die reguläre Ignore enthält die spezifischen serial. Dabei handelt es sich um verschiedene Filter: Sie werden kombiniert, wenn die Suche sie unterstützt. Objekte bleiben sichtbar und für direkte UseObject/MoveItem zugänglich; Dies ist kein Hide oder Handlungsverbot.
- Beim Listennamen wird die Groß-/Kleinschreibung nicht beachtet. Randräume werden entfernt. Eine benannte Liste ist aktiv, zunächst standardmäßig. AddIgnoreList wählt es nicht automatisch aus. SelectIgnoreList("") deaktiviert nur den benannten Filter.
- Die Regeln gelten für neue Suchanfragen, einschließlich der hochgeladenen Elemente, NACHDEM sie hinzugefügt wurden. Das bereits empfangene Array und das vorherige Ergebnis FindCount werden erst bei einer erneuten Suche neu berechnet. Wählen Sie keine Liste mit der Regel -1,-1 aus, es sei denn, Sie möchten alles ausschließen.
- Der Filter berücksichtigt FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx und erweiterte Auswahlen GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, sofern vorhanden, umgeht sowohl serial als auch type/hue. Die vollständige Aufzählung GetContent/GetEquipment, GetWorldItems() ohne Argumente und die verbale Aufzählung FindMobile(human,near,...) verwenden diese Regeln nicht.
- GetIgnoreList gibt nur explizit hinzugefügtes serial zurück; Die Zeilen der benannten Liste sind in diesem Array nicht enthalten. IgnoreReset löscht den gesamten serial-Filter, IgnoreOff(serial) entfernt eine serial-Ausnahme; Die genannten Regeln bleiben erhalten. ClearIgnoreList() ohne Argumente löscht beide Ansichten.
- Der Status gehört zum allgemeinen Status der Client-Profilskripte. Die Änderung wirkt sich auf andere Skripte mit diesem Status aus. Die Einstellungen sind im gespeicherten Snapshot enthalten. Nach der Änderung der Regeln kann ein anderes Skript bereits eine Suche mit dem zuvor erstellten Snapshot durchführen – bei der nächsten Suche wird das Update angezeigt.

<a name="uo-deleteignorelist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-deleteignorelist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.AddIgnoreList("simple_skip", 0x0EED);
UO.Print("Calling UO.DeleteIgnoreList");
UO.DeleteIgnoreList("simple_skip");
```

<a name="uo-deleteignorelist-1-gesamten-satz-löschen--direktes-skript"></a>
#### 1. Gesamten Satz löschen – direktes Skript

**Parameter und Ablauf:**

- Nur vorübergehend wird gelöscht. Andere Listen und Ignore(serial) bleiben erhalten.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.SelectIgnoreList("temporary");
UO.DeleteIgnoreList("temporary");
var gold = UO.FindType(0x0EED, -1, "ground");
```

<a name="uo-deleteignorelist-2-erlaube-alle-einfärbungen-einer-type---skriptfunktion"></a>
#### 2. Erlaube alle Einfärbungen einer type - Skriptfunktion

**Parameter und Ablauf:**

- Beide Robenregeln wurden entfernt, aber die Goldregel bleibt bestehen. Die allgemeine Regel -1,type-any eines anderen Typs wird, wenn sie hinzugefügt wird, selbst nicht entfernt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddIgnoreList("sort", 0x1F03, 0);
    UO.AddIgnoreList("sort", 0x1F03, 0x0044);
    UO.AddIgnoreList("sort", 0x0EED);
    UO.DeleteIgnoreList("sort", 0x1F03);
    UO.SelectIgnoreList("sort");
    return null;
}
```

<a name="uo-deleteignorelist-3-nur-exakte-farbregel-entfernen--skriptklasse"></a>
#### 3. Nur exakte Farbregel entfernen – Skriptklasse

**Parameter und Ablauf:**

- 68 = 0x0044: Die Zahlenformen sind gleich. Ungefärbte Roben bleiben ausgeschlossen. Gibt es auch für dieses type eine Regel mit hue=-1, wird die Farbe 68 weiterhin ausgeschlossen.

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
        UO.AddIgnoreList("robes", 0x1F03, 0);
        UO.AddIgnoreList("robes", 0x1F03, 0x0044);
        UO.DeleteIgnoreList("robes", "0x1F03", 68);
        UO.SelectIgnoreList("robes");
        var robe = UO.FindType(0x1F03, 0x0044, "backpack");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-deleteignorelist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-deleteignorelist-uodeleteignorelistlist--uodeleteignorelistany"></a>
#### `UO.DeleteIgnoreList(list)` — `UO.DeleteIgnoreList(Any)`

**Parameter:** `list` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-9#helper-9925f5907d19db9c).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](DE-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "deleteignorelist":

                    state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null,

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null);

                    break;
```

<a name="uo-deleteignorelist-uodeleteignorelistlist-type--uodeleteignorelistanyany"></a>
#### `UO.DeleteIgnoreList(list, type)` — `UO.DeleteIgnoreList(Any,Any)`

**Parameter:** `list` (Any), `type` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-9#helper-9925f5907d19db9c).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](DE-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "deleteignorelist":

                    state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null,

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null);

                    break;
```

<a name="uo-deleteignorelist-uodeleteignorelistlist-type-color--uodeleteignorelistanyanyany"></a>
#### `UO.DeleteIgnoreList(list, type, color)` — `UO.DeleteIgnoreList(Any,Any,Any)`

**Parameter:** `list` (Any), `type` (Any), `color` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-9#helper-9925f5907d19db9c).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Remove`](DE-Runtime-Helpers-0#helper-01fdb791c0805bea): `state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null, arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "deleteignorelist":

                    state.IgnoreTypeLists.Remove(Text(0), arguments.Length > 1 ? ResolveType(arguments[1]) : (int?)null,

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : (int?)null);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findanytype"></a>
## UO.FindAnyType

[Українська](UO-Topic-search#uo-findanytype) · [Русский](RU-UO-Topic-search#uo-findanytype) · [English](EN-UO-Topic-search#uo-findanytype) · [Deutsch](DE-UO-Topic-search#uo-findanytype) · [Français](FR-UO-Topic-search#uo-findanytype) · [Italiano](IT-UO-Topic-search#uo-findanytype) · [Español](ES-UO-Topic-search#uo-findanytype) · [繁體中文](ZH-TW-UO-Topic-search#uo-findanytype) · [日本語](JA-UO-Topic-search#uo-findanytype) · [한국어](KO-UO-Topic-search#uo-findanytype)

<a name="uo-findanytype-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.FindAnyType(object? distance, object? @type);
int UO.FindAnyType(object? distance, object? @type, object? type2);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26, object? type27);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26, object? type27, object? type28);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26, object? type27, object? type28, object? type29);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26, object? type27, object? type28, object? type29, object? type30);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26, object? type27, object? type28, object? type29, object? type30, object? type31);
```

Findet den am nächsten geladenen mobile mit einem der angegebenen graphic-Körper. Wird verwendet, um nach einer bestimmten Art von Kreatur zu suchen. Dieses Team sucht nicht nach Gegenständen in der Truhe oder auf dem Boden: Sie benötigen FindType/FindList.

<a name="uo-findanytype-parameter"></a>
### Parameter

- `distance` – Horizontaler Radius in Zellen einschließlich: 5 ermöglicht den Abstand 0..5. Der Abstand beträgt max(abs(dx),abs(dy)), daher ist die angrenzende Diagonale ebenfalls 1. Standardmäßig oder wenn die Zahl negativ ist, wird UO.FindDistance() anstelle einer unbegrenzten Suche verwendet. 0 verlässt dieselbe X/Y-Zelle. Nicht die Länge der Strecke; Hindernisse und Böden werden von diesem Parameter nicht überprüft.
- `type` – Grafik des mobile-Körpers, nicht des serial- und nicht des graphic-Objekts. Zahl 0..65534 oder Hexadezimalzeichenfolge, zum Beispiel 0x003B. Mehrere Werte werden als OR kombiniert: die Zahl 5, die Zeichenfolge „5|6“ oder ein flaches Array aus Zahlen/numerischen Zeichenfolgen. Sie können flache Arrays und einzelne Argumente mischen. Die Reihenfolge der Werte legt keine Priorität fest. Nicht numerische Token sind ausgeschlossen; Eine völlig fehlerhafte Maske findet nichts. Verschachtelte Arrays sind keine Zahlen und werden als ungültige Elemente ignoriert; Mehrdimensionale Masken werden nicht unterstützt.
- `type2` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type3` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type4` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type5` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type6` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type7` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type8` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type9` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type10` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type11` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type12` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type13` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type14` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type15` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type16` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type17` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type18` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type19` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type20` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type21` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type22` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type23` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type24` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type25` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type26` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type27` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type28` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type29` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type30` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type31` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.

<a name="uo-findanytype-rückgabewert"></a>
### Rückgabewert

int - serial des ausgewählten mobile oder 0, wenn es kein passendes gibt. Dies ist ID, nicht graphic/type, die Anzahl der gefundenen Objekte oder true/false: verwenden Sie if (found != 0) { ... }, not found == true. Ein gefundenes ID kann an UO.AddObject, UO.Attack oder UO.Follow übergeben werden, allerdings wird jede Spielaktion separat aufgerufen.

<a name="uo-findanytype-verhalten"></a>
### Verhalten

- Die Suche liest nur Mobiltelefone, die bereits vom Client heruntergeladen wurden; Vernichtete Datensätze und Ignore sind ausgeschlossen. Der Aufruf selbst öffnet kein Ziel, greift nicht an, geht nicht zum Ziel und fordert keine Remote-Objekte vom Server an.
- Die Entfernung ist geometrisch max(abs(dx),abs(dy)), nicht die Routenlänge. Die Nähe garantiert nicht das Fehlen einer Wand oder die Zugänglichkeit einer anderen Etage. Der Zustand kann sich bei der Rückgabe ändern.
- Leben, Tarnung und Sichtlinie werden nicht automatisch überprüft. Wenn sie wichtig sind, verwenden Sie GetMobiles mit aliveOnly/visibleOnly oder Ihre eigenen Schecks. Wenn ein Server den Status „Feind“ hat, ist kein NPC berechtigt.
- Ändert FindItem, FindCount oder GetFoundItems nicht. Diese Felder können die Ergebnisse eines vorherigen anderen Befehls enthalten: Verwenden Sie das zurückgegebene ID direkt.
- Von 2 bis 32 Argumente: Distanz und bis 31 Maske type. Mit einem flachen Array können Sie mehr Werte übergeben. Jeder nachfolgende Wert nach type ist immer noch body/type, nicht hue oder Bekanntheit.
- Für diesen Befehl gibt es keinen Z-, Bekanntheits-, Spielerrassen- oder Kleidungsklassenfilter. Self ist NICHT ausgeschlossen: Wenn Ihr eigenes graphic in der Maske enthalten ist und self nicht in Ignore ist, können Sie Ihr serial in einer Entfernung von 0 erhalten.
- Wählt den nächstgelegenen aus; Gleicher Abstand ist durch kleinere serial zulässig. -1/any/0xFFFF/empty mask ohne konkrete Typen ergibt 0: Der Befehl erfordert mindestens ein explizites type. Nahezu spezifische type-Platzhalter werden ignoriert.

<a name="uo-findanytype-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-findanytype-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.FindAnyType(10, 0x003B);
UO.Print("FindAnyType: " + Convert.ToString(result));
```

<a name="uo-findanytype-1-speichern-sie-die-nächstgelegene-kreatur-des-gewünschten-typs--direktes-skript"></a>
#### 1. Speichern Sie die nächstgelegene Kreatur des gewünschten Typs – direktes Skript

**Parameter und Ablauf:**

- 0x003B - body, nicht ID. Rückkehrkreatur – ID des spezifischen gefundenen mobile. Das Team prüft nicht Z, Gesundheit oder Aggressivität.

```csharp
var creature = UO.FindAnyType(10, 0x003B);
if (Truth(creature != 0))
{
    UO.AddObject("creature", creature);
    UO.Print("Distance: " + Convert.ToString(UO.GetDistance(creature)));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findanytype-2-array-von-ansichten-und-zusätzliche-ansicht--skriptfunktion"></a>
#### 2. Array von Ansichten und zusätzliche Ansicht – Skriptfunktion

**Parameter und Ablauf:**

- Körper und separate 0x000C werden kombiniert. Wenn „self“ gefunden wird, wird in diesem Beispiel die Aktion einfach übersprungen. Er sucht nicht nach dem nächsten Kandidaten. Um self in der Anfrage selbst auszuschließen, verwenden Sie den entsprechenden Filter GetMobiles.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] bodies = new dynamic[checked((int)(0) + 1)];
    bodies[0] = 0x003B;
    var creature = UO.FindAnyType(18, bodies, 0x000C);
    if (Truth(creature != 0) && Truth(creature != Asc(UO.GetSerial("self"), 0)))
    {
        UO.AddObject("observed_creature", creature);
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

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findanytype-3-gibt-den-abstand-zur-nächstgelegenen-gewünschten-ansicht-zurück--skriptklasse"></a>
#### 3. Gibt den Abstand zur nächstgelegenen gewünschten Ansicht zurück – Skriptklasse

**Parameter und Ablauf:**

- body - graphic, Radius - Suchgrenze X/Y. Der Helfer gibt die Entfernung oder seinen eigenen Code zurück -1; UO.FindAnyType selbst gibt serial oder 0 zurück.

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
        var distance = DistanceToBody(0x003B, 8);
        if (Truth(distance >= 0) && Truth(distance <= 3))
        {
            UO.Print("Creature is within three cells");
        }

        return null;
    }

    dynamic DistanceToBody(dynamic body, dynamic radius)
    {
        var found = UO.FindAnyType(radius, body);
        if (Truth(found == 0))
        {
            return -1;
        }

        return UO.GetDistance(found);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findanytype-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-findanytype-uofindanytypedistance-type--uofindanytypeanyany"></a>
#### `UO.FindAnyType(distance, type)` — `UO.FindAnyType(Any,Any)`

**Parameter:** `distance` (Any), `type` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2--uofindanytypeanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2)` — `UO.FindAnyType(Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3--uofindanytypeanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3)` — `UO.FindAnyType(Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4--uofindanytypeanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4)` — `UO.FindAnyType(Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5--uofindanytypeanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6--uofindanytypeanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7--uofindanytypeanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8--uofindanytypeanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9--uofindanytypeanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10--uofindanytypeanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26-type27--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26, type27)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any), `type27` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26-type27-type28--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26, type27, type28)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any), `type27` (Any), `type28` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26-type27-type28-type29--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26, type27, type28, type29)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any), `type27` (Any), `type28` (Any), `type29` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26-type27-type28-type29-type30--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26, type27, type28, type29, type30)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any), `type27` (Any), `type28` (Any), `type29` (Any), `type30` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26-type27-type28-type29-type30-type31--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26, type27, type28, type29, type30, type31)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any), `type27` (Any), `type28` (Any), `type29` (Any), `type30` (Any), `type31` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findatcoord"></a>
## UO.FindAtCoord

[Українська](UO-Topic-search#uo-findatcoord) · [Русский](RU-UO-Topic-search#uo-findatcoord) · [English](EN-UO-Topic-search#uo-findatcoord) · [Deutsch](DE-UO-Topic-search#uo-findatcoord) · [Français](FR-UO-Topic-search#uo-findatcoord) · [Italiano](IT-UO-Topic-search#uo-findatcoord) · [Español](ES-UO-Topic-search#uo-findatcoord) · [繁體中文](ZH-TW-UO-Topic-search#uo-findatcoord) · [日本語](JA-UO-Topic-search#uo-findatcoord) · [한국어](KO-UO-Topic-search#uo-findatcoord)

<a name="uo-findatcoord-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.FindAtCoord(object? x, object? y);
```

Sucht nach geladenen Weltobjekten auf einer exakten X/Y-Kachel der aktuellen Karte.

<a name="uo-findatcoord-parameter"></a>
### Parameter

- `x` – horizontale Weltkoordinate, int 0..65535. Obligatorisch; Dies sind keine Containerfensterpixel.
- `y` ist die vertikale Weltkoordinate, int 0..65535. Erforderlich. Es gibt keine zusätzlichen Optionen für Z, Karte, type oder Radius.

<a name="uo-findatcoord-rückgabewert"></a>
### Rückgabewert

int - serial das erste passende Element in der Ergebnisliste dieses Kunden. 0: keine Übereinstimmungen, Zeichen fehlen/gelöscht oder Koordinaten außerhalb von 0..65535. Dies ist der ID des Objekts, nicht der type, die Menge oder der bool. Alle 32-Bits werden gespeichert; check != 0, nicht == true und nicht > 0. Das gleiche ID wird in FindItem() geschrieben.

<a name="uo-findatcoord-verhalten"></a>
### Verhalten

- Überprüft nicht gelöschte Gegenstände am Boden und auf Mobilgeräten, einschließlich des Charakters selbst in dieser Zelle. Der Inhalt von Behältern und getragenen Gegenständen ist ausgeschlossen: Ihre X/Y können nicht als Weltkoordinaten betrachtet werden. Serien sind aus der Liste Ignore ausgeschlossen.
- Alle Z-Höhen bei gegebenem X/Y sind geeignet. FindDistance und FindVertical beschränken diese Suche nicht auf die genaue Zelle. Es sind nur geladene Objekte der aktuellen Welt sichtbar; Landschafts-, statische und andere Karten werden nicht geladen. Pakete werden nicht gesendet, Ziel wird nicht geöffnet, Elemente werden nicht verschoben.
- Jeder Aufruf löscht zunächst die vorherige Suche. FindCount() zählt Objekte, FindFullQuantity() summiert Einheiten in Stapeln (Mobile fügt eine hinzu), GetFoundItems() gibt die gefundenen zurück serial. Zuerst wird nach dem Artikel gesucht, dann nach dem Mobilgerät. Innerhalb von Sammlungen gilt die aktuelle Aufzählungsreihenfolge. Speichern Sie die Liste für die nächste Suche, die die Ergebnisse ersetzt.
- Die Auswahlreihenfolge und Filter oben beschreiben die Implementierung dieses Clients.

<a name="uo-findatcoord-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-findatcoord-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.FindAtCoord(1445, 1690);
UO.Print("FindAtCoord: " + Convert.ToString(result));
```

<a name="uo-findatcoord-1-holen-sie-sich-ein-id--direktes-skript"></a>
#### 1. Holen Sie sich ein ID – direktes Skript

**Parameter und Ablauf:**

- 1445 und 1690 sind Beispiele für die X/Y der Welt: Ersetzen Sie sie durch Ihre Zelle. id speichert ein serial; HEX gibt es hexadezimal aus. != 0 prüft, ob ein Ergebnis vorhanden ist, nicht die Menge.

```csharp
var id = UO.FindAtCoord(1445, 1690);
if (Truth(id != 0))
{
    UO.Print(Hex(id));
}
else
{
    UO.Print("No loaded object");
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findatcoord-2-alle-objekte-auf-einem-zeichenquadrat-anzeigen--skriptfunktion"></a>
#### 2. Alle Objekte auf einem Zeichenquadrat anzeigen – Skriptfunktion

**Parameter und Ablauf:**

- x/y werden aus dem Zeichen gelesen; ids speichert die Liste der aktuellen Suchen. Jede ID repräsentiert ein Objekt, einschließlich des gesamten Stapels. GetType(id) liest graphic/body. Elemente werden nicht ausgewählt oder verwendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX("self");
    var y = UO.GetY("self");
    UO.FindAtCoord(x, y);
    var ids = UO.GetFoundItems();
    foreach (var id in ids)
    {
        UO.Print(Hex(id) + " type=" + Hex(UO.GetType(id)));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findatcoord-3-vollständige-funktion-countgraphicat--skriptklasse"></a>
#### 3. Vollständige Funktion CountGraphicAt – Skriptklasse

**Parameter und Ablauf:**

- CountGraphicAt(x, y, graphic) sucht einmal nach einer Zelle, iteriert durch die gespeicherten ID und zählt Objekte mit den gewünschten Grafiken. graphic=0x0EED – Gold. Es wird die Anzahl der Objekte/Stapel zurückgegeben, nicht die Summe der Einsen und nicht true/false; Ein Stapel ergibt einen. Die Funktion ist nach Main vollständig definiert.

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
        var count = CountGraphicAt(1445, 1690, 0x0EED);
        UO.Print("Objects/stacks: " + Convert.ToString(count));
        return null;
    }

    dynamic CountGraphicAt(dynamic x, dynamic y, dynamic graphic)
    {
        UO.FindAtCoord(x, y);
        var ids = UO.GetFoundItems();
        var count = 0;
        foreach (var id in ids)
        {
            if (Truth(UO.GetType(id) == graphic))
            {
                count += 1;
            }
        }

        return count;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findatcoord-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-findatcoord-uofindatcoordx-y--uofindatcoordanyany"></a>
#### `UO.FindAtCoord(x, y)` — `UO.FindAtCoord(Any,Any)`

**Parameter:** `x` (Any), `y` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-ec71b0cf54547db2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindAtCoord`](DE-Runtime-Helpers-4#helper-43e7c07e39ca820d): `bridge.FindAtCoord(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "findatcoord": return new InjectionValue(bridge.FindAtCoord(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findbynotoriety"></a>
## UO.FindByNotoriety

[Українська](UO-Topic-search#uo-findbynotoriety) · [Русский](RU-UO-Topic-search#uo-findbynotoriety) · [English](EN-UO-Topic-search#uo-findbynotoriety) · [Deutsch](DE-UO-Topic-search#uo-findbynotoriety) · [Français](FR-UO-Topic-search#uo-findbynotoriety) · [Italiano](IT-UO-Topic-search#uo-findbynotoriety) · [Español](ES-UO-Topic-search#uo-findbynotoriety) · [繁體中文](ZH-TW-UO-Topic-search#uo-findbynotoriety) · [日本語](JA-UO-Topic-search#uo-findbynotoriety) · [한국어](KO-UO-Topic-search#uo-findbynotoriety)

<a name="uo-findbynotoriety-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.FindByNotoriety(object? distance, object? notoriety);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15, object? notoriety16);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15, object? notoriety16, object? notoriety17);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15, object? notoriety16, object? notoriety17, object? notoriety18);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15, object? notoriety16, object? notoriety17, object? notoriety18, object? notoriety19);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15, object? notoriety16, object? notoriety17, object? notoriety18, object? notoriety19, object? notoriety20);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15, object? notoriety16, object? notoriety17, object? notoriety18, object? notoriety19, object? notoriety20, object? notoriety21);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15, object? notoriety16, object? notoriety17, object? notoriety18, object? notoriety19, object? notoriety20, object? notoriety21, object? notoriety22);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15, object? notoriety16, object? notoriety17, object? notoriety18, object? notoriety19, object? notoriety20, object? notoriety21, object? notoriety22, object? notoriety23);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15, object? notoriety16, object? notoriety17, object? notoriety18, object? notoriety19, object? notoriety20, object? notoriety21, object? notoriety22, object? notoriety23, object? notoriety24);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15, object? notoriety16, object? notoriety17, object? notoriety18, object? notoriety19, object? notoriety20, object? notoriety21, object? notoriety22, object? notoriety23, object? notoriety24, object? notoriety25);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15, object? notoriety16, object? notoriety17, object? notoriety18, object? notoriety19, object? notoriety20, object? notoriety21, object? notoriety22, object? notoriety23, object? notoriety24, object? notoriety25, object? notoriety26);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15, object? notoriety16, object? notoriety17, object? notoriety18, object? notoriety19, object? notoriety20, object? notoriety21, object? notoriety22, object? notoriety23, object? notoriety24, object? notoriety25, object? notoriety26, object? notoriety27);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15, object? notoriety16, object? notoriety17, object? notoriety18, object? notoriety19, object? notoriety20, object? notoriety21, object? notoriety22, object? notoriety23, object? notoriety24, object? notoriety25, object? notoriety26, object? notoriety27, object? notoriety28);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15, object? notoriety16, object? notoriety17, object? notoriety18, object? notoriety19, object? notoriety20, object? notoriety21, object? notoriety22, object? notoriety23, object? notoriety24, object? notoriety25, object? notoriety26, object? notoriety27, object? notoriety28, object? notoriety29);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15, object? notoriety16, object? notoriety17, object? notoriety18, object? notoriety19, object? notoriety20, object? notoriety21, object? notoriety22, object? notoriety23, object? notoriety24, object? notoriety25, object? notoriety26, object? notoriety27, object? notoriety28, object? notoriety29, object? notoriety30);
int UO.FindByNotoriety(object? distance, object? notoriety, object? notoriety2, object? notoriety3, object? notoriety4, object? notoriety5, object? notoriety6, object? notoriety7, object? notoriety8, object? notoriety9, object? notoriety10, object? notoriety11, object? notoriety12, object? notoriety13, object? notoriety14, object? notoriety15, object? notoriety16, object? notoriety17, object? notoriety18, object? notoriety19, object? notoriety20, object? notoriety21, object? notoriety22, object? notoriety23, object? notoriety24, object? notoriety25, object? notoriety26, object? notoriety27, object? notoriety28, object? notoriety29, object? notoriety30, object? notoriety31);
```

Findet den nächstgelegenen anderen Charakter/NPC mit einem der angegebenen Bekanntheitsstatus. Nützlich, wenn Sie zunächst einen Feind, Verbündeten oder ein beobachtetes Ziel auswählen und erst dann separat entscheiden müssen, ob Sie es angreifen oder ihm folgen möchten.

<a name="uo-findbynotoriety-parameter"></a>
### Parameter

- `distance` – Horizontaler Radius in Zellen einschließlich: 5 ermöglicht den Abstand 0..5. Der Abstand beträgt max(abs(dx),abs(dy)), daher ist die angrenzende Diagonale ebenfalls 1. Standardmäßig oder wenn die Zahl negativ ist, wird UO.FindDistance() anstelle einer unbegrenzten Suche verwendet. 0 verlässt dieselbe X/Y-Zelle. Nicht die Länge der Strecke; Hindernisse und Böden werden von diesem Parameter nicht überprüft.
- `notoriety` – Beziehungsstatus zum vom Server empfangenen Charakter: 0 – unbekannt, 1 – unschuldig, 2 – Verbündeter, 3 – grau, 4 – kriminell, 5 – Feind, 6 – Mörder, 7 – Unverwundbar. Die Zahl bedeutet einen Status; „5|6“ oder eine Reihe von Zahlen – eine der oben genannten. Es liegt nicht an der Farbe der Kleidung oder der Klasse. Eine negative Zahl (normalerweise -1), 0xFFFF, „beliebig“, eine leere Zeichenfolge oder ein leeres Array deaktiviert diesen Filter separat. Eine ungültige Zeichenfolge ohne gültige Zahlen findet niemanden. Die Reihenfolge der Status legt keine Priorität fest. Der 5-Filter wählt den Feind aus, anstatt automatisch ein beliebiges NPC/Monster auszuwählen. Die tatsächlichen Werte hängen vom Server ab. Mehrere Werte werden als OR kombiniert: die Zahl 5, die Zeichenfolge „5|6“ oder ein flaches Array aus Zahlen/numerischen Zeichenfolgen. Sie können flache Arrays und einzelne Argumente mischen. Die Reihenfolge der Werte legt keine Priorität fest. Nicht numerische Token sind ausgeschlossen; Eine völlig fehlerhafte Maske findet nichts. Verschachtelte Arrays sind keine Zahlen und werden als ungültige Elemente ignoriert; Mehrdimensionale Masken werden nicht unterstützt.
- `notoriety2` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety3` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety4` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety5` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety6` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety7` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety8` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety9` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety10` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety11` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety12` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety13` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety14` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety15` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety16` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety17` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety18` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety19` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety20` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety21` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety22` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety23` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety24` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety25` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety26` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety27` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety28` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety29` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety30` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `notoriety31` – Optionale zusätzliche Bekanntheitsmaske; die gleichen Formen wie Bekanntheit. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.

<a name="uo-findbynotoriety-rückgabewert"></a>
### Rückgabewert

int - serial des ausgewählten mobile oder 0, wenn es kein passendes gibt. Dies ist ID, nicht graphic/type, die Anzahl der gefundenen Objekte oder true/false: verwenden Sie if (found != 0) { ... }, not found == true. Ein gefundenes ID kann an UO.AddObject, UO.Attack oder UO.Follow übergeben werden, allerdings wird jede Spielaktion separat aufgerufen.

<a name="uo-findbynotoriety-verhalten"></a>
### Verhalten

- Die Suche liest nur Mobiltelefone, die bereits vom Client heruntergeladen wurden; Vernichtete Datensätze und Ignore sind ausgeschlossen. Der Aufruf selbst öffnet kein Ziel, greift nicht an, geht nicht zum Ziel und fordert keine Remote-Objekte vom Server an.
- Die Entfernung ist geometrisch max(abs(dx),abs(dy)), nicht die Routenlänge. Die Nähe garantiert nicht das Fehlen einer Wand oder die Zugänglichkeit einer anderen Etage. Der Zustand kann sich bei der Rückgabe ändern.
- Leben, Tarnung und Sichtlinie werden nicht automatisch überprüft. Wenn sie wichtig sind, verwenden Sie GetMobiles mit aliveOnly/visibleOnly oder Ihre eigenen Schecks. Wenn ein Server den Status „Feind“ hat, ist kein NPC berechtigt.
- Ändert FindItem, FindCount oder GetFoundItems nicht. Diese Felder können die Ergebnisse eines vorherigen anderen Befehls enthalten: Verwenden Sie das zurückgegebene ID direkt.
- Mindestens zwei Argumente: Distanz, Bekanntheit. Maximal 32: Radius und bis zu 31 Maske. Für weitere Werte übergeben Sie das flache Array als ein Argument. Filter entfernen: -1/any/0xFFFF/empty string oder empty array separat. Wenn bestimmte Codes nebeneinander aufgeführt sind, bleibt die Einschränkung bestehen.
- Ausgenommen self. Entspricht UO.FindVertical() als Grenze der Differenz Z; In diesem Befehl gibt es keinen Parameter maxZ. Wählt immer den nächstgelegenen, bei Gleichheit den kleineren serial. Das Argument nach Bekanntheit ist immer noch Bekanntheit, nicht am nächsten und nicht body.

<a name="uo-findbynotoriety-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-findbynotoriety-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.FindByNotoriety(12, "5|6");
UO.Print("FindByNotoriety: " + Convert.ToString(result));
```

<a name="uo-findbynotoriety-1-wählen-sie-das-nächstgelegene-ziel-aus-und-speichern-sie-seinen-namen--direktskript"></a>
#### 1. Wählen Sie das nächstgelegene Ziel aus und speichern Sie seinen Namen – Direktskript

**Parameter und Ablauf:**

- Der gespeicherte Gegner kann später verwendet werden; Dieses Beispiel greift nicht an. Der aktuelle FindVertical gilt auch dann, wenn sich das Ziel in X/Y nahe befindet.

```csharp
var found = UO.FindByNotoriety(12, "5|6");
if (Truth(found != 0))
{
    UO.AddObject("opponent", found);
    UO.Print("Selected: " + UO.GetName(found));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findbynotoriety-2-liste-der-status-aus-einem-array-plus-separater-code--skriptfunktion"></a>
#### 2. Liste der Status aus einem Array plus separater Code – Skriptfunktion

**Parameter und Ablauf:**

- erlaubt enthält Feind, ein separates 6 fügt Mörder hinzu. Status werden kombiniert und nicht nach Priorität sortiert. Das Beispiel fordert einen Angriff auf einen lebend aufgefundenen mobile; Serverregeln bestimmen, was akzeptabel ist.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
    allowed[0] = 5;
    var found = UO.FindByNotoriety(8, allowed, 6);
    if (Truth(found != 0) && !(Truth(UO.IsDead(found))))
    {
        UO.Attack(found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findbynotoriety-3-vollständige-suchfunktion-für-gleiche-höhe--skriptklasse"></a>
#### 3. Vollständige Suchfunktion für gleiche Höhe – Skriptklasse

**Parameter und Ablauf:**

- Radius – X/Y-Radius in Zellen. FindVertical(0) erfordert das gleiche Z; Dies ist keine Boden- oder Wandinspektion. Die Funktion gibt ID/0 zurück und speichert schließlich die Einstellungen für andere Teile des Skripts.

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
        var found = FindOpponentAtSameLevel(10);
        if (Truth(found != 0))
        {
            UO.AddObject("same_level", found);
        }

        return null;
    }

    dynamic FindOpponentAtSameLevel(dynamic radius)
    {
        var previous = UO.FindVertical();
        try
        {
            UO.FindVertical(0);
            return UO.FindByNotoriety(radius, "5|6");
        }
        finally
        {
            UO.FindVertical(previous);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findbynotoriety-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety--uofindbynotorietyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety)` — `UO.FindByNotoriety(Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2--uofindbynotorietyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2)` — `UO.FindByNotoriety(Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3--uofindbynotorietyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3)` — `UO.FindByNotoriety(Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4--uofindbynotorietyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5--uofindbynotorietyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6--uofindbynotorietyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7--uofindbynotorietyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8--uofindbynotorietyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9--uofindbynotorietyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15-notoriety16--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15, notoriety16)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any), `notoriety16` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15-notoriety16-notoriety17--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15, notoriety16, notoriety17)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any), `notoriety16` (Any), `notoriety17` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15-notoriety16-notoriety17-notoriety18--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15, notoriety16, notoriety17, notoriety18)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any), `notoriety16` (Any), `notoriety17` (Any), `notoriety18` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15-notoriety16-notoriety17-notoriety18-notoriety19--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15, notoriety16, notoriety17, notoriety18, notoriety19)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any), `notoriety16` (Any), `notoriety17` (Any), `notoriety18` (Any), `notoriety19` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15-notoriety16-notoriety17-notoriety18-notoriety19-notoriety20--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15, notoriety16, notoriety17, notoriety18, notoriety19, notoriety20)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any), `notoriety16` (Any), `notoriety17` (Any), `notoriety18` (Any), `notoriety19` (Any), `notoriety20` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15-notoriety16-notoriety17-notoriety18-notoriety19-notoriety20-notoriety21--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15, notoriety16, notoriety17, notoriety18, notoriety19, notoriety20, notoriety21)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any), `notoriety16` (Any), `notoriety17` (Any), `notoriety18` (Any), `notoriety19` (Any), `notoriety20` (Any), `notoriety21` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15-notoriety16-notoriety17-notoriety18-notoriety19-notoriety20-notoriety21-notoriety22--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15, notoriety16, notoriety17, notoriety18, notoriety19, notoriety20, notoriety21, notoriety22)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any), `notoriety16` (Any), `notoriety17` (Any), `notoriety18` (Any), `notoriety19` (Any), `notoriety20` (Any), `notoriety21` (Any), `notoriety22` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15-notoriety16-notoriety17-notoriety18-notoriety19-notoriety20-notoriety21-notoriety22-notoriety23--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15, notoriety16, notoriety17, notoriety18, notoriety19, notoriety20, notoriety21, notoriety22, notoriety23)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any), `notoriety16` (Any), `notoriety17` (Any), `notoriety18` (Any), `notoriety19` (Any), `notoriety20` (Any), `notoriety21` (Any), `notoriety22` (Any), `notoriety23` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15-notoriety16-notoriety17-notoriety18-notoriety19-notoriety20-notoriety21-notoriety22-notoriety23-notoriety24--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15, notoriety16, notoriety17, notoriety18, notoriety19, notoriety20, notoriety21, notoriety22, notoriety23, notoriety24)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any), `notoriety16` (Any), `notoriety17` (Any), `notoriety18` (Any), `notoriety19` (Any), `notoriety20` (Any), `notoriety21` (Any), `notoriety22` (Any), `notoriety23` (Any), `notoriety24` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15-notoriety16-notoriety17-notoriety18-notoriety19-notoriety20-notoriety21-notoriety22-notoriety23-notoriety24-notoriety25--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15, notoriety16, notoriety17, notoriety18, notoriety19, notoriety20, notoriety21, notoriety22, notoriety23, notoriety24, notoriety25)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any), `notoriety16` (Any), `notoriety17` (Any), `notoriety18` (Any), `notoriety19` (Any), `notoriety20` (Any), `notoriety21` (Any), `notoriety22` (Any), `notoriety23` (Any), `notoriety24` (Any), `notoriety25` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15-notoriety16-notoriety17-notoriety18-notoriety19-notoriety20-notoriety21-notoriety22-notoriety23-notoriety24-notoriety25-notoriety26--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15, notoriety16, notoriety17, notoriety18, notoriety19, notoriety20, notoriety21, notoriety22, notoriety23, notoriety24, notoriety25, notoriety26)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any), `notoriety16` (Any), `notoriety17` (Any), `notoriety18` (Any), `notoriety19` (Any), `notoriety20` (Any), `notoriety21` (Any), `notoriety22` (Any), `notoriety23` (Any), `notoriety24` (Any), `notoriety25` (Any), `notoriety26` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15-notoriety16-notoriety17-notoriety18-notoriety19-notoriety20-notoriety21-notoriety22-notoriety23-notoriety24-notoriety25-notoriety26-notoriety27--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15, notoriety16, notoriety17, notoriety18, notoriety19, notoriety20, notoriety21, notoriety22, notoriety23, notoriety24, notoriety25, notoriety26, notoriety27)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any), `notoriety16` (Any), `notoriety17` (Any), `notoriety18` (Any), `notoriety19` (Any), `notoriety20` (Any), `notoriety21` (Any), `notoriety22` (Any), `notoriety23` (Any), `notoriety24` (Any), `notoriety25` (Any), `notoriety26` (Any), `notoriety27` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15-notoriety16-notoriety17-notoriety18-notoriety19-notoriety20-notoriety21-notoriety22-notoriety23-notoriety24-notoriety25-notoriety26-notoriety27-notoriety28--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15, notoriety16, notoriety17, notoriety18, notoriety19, notoriety20, notoriety21, notoriety22, notoriety23, notoriety24, notoriety25, notoriety26, notoriety27, notoriety28)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any), `notoriety16` (Any), `notoriety17` (Any), `notoriety18` (Any), `notoriety19` (Any), `notoriety20` (Any), `notoriety21` (Any), `notoriety22` (Any), `notoriety23` (Any), `notoriety24` (Any), `notoriety25` (Any), `notoriety26` (Any), `notoriety27` (Any), `notoriety28` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15-notoriety16-notoriety17-notoriety18-notoriety19-notoriety20-notoriety21-notoriety22-notoriety23-notoriety24-notoriety25-notoriety26-notoriety27-notoriety28-notoriety29--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15, notoriety16, notoriety17, notoriety18, notoriety19, notoriety20, notoriety21, notoriety22, notoriety23, notoriety24, notoriety25, notoriety26, notoriety27, notoriety28, notoriety29)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any), `notoriety16` (Any), `notoriety17` (Any), `notoriety18` (Any), `notoriety19` (Any), `notoriety20` (Any), `notoriety21` (Any), `notoriety22` (Any), `notoriety23` (Any), `notoriety24` (Any), `notoriety25` (Any), `notoriety26` (Any), `notoriety27` (Any), `notoriety28` (Any), `notoriety29` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15-notoriety16-notoriety17-notoriety18-notoriety19-notoriety20-notoriety21-notoriety22-notoriety23-notoriety24-notoriety25-notoriety26-notoriety27-notoriety28-notoriety29-notoriety30--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15, notoriety16, notoriety17, notoriety18, notoriety19, notoriety20, notoriety21, notoriety22, notoriety23, notoriety24, notoriety25, notoriety26, notoriety27, notoriety28, notoriety29, notoriety30)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any), `notoriety16` (Any), `notoriety17` (Any), `notoriety18` (Any), `notoriety19` (Any), `notoriety20` (Any), `notoriety21` (Any), `notoriety22` (Any), `notoriety23` (Any), `notoriety24` (Any), `notoriety25` (Any), `notoriety26` (Any), `notoriety27` (Any), `notoriety28` (Any), `notoriety29` (Any), `notoriety30` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<a name="uo-findbynotoriety-uofindbynotorietydistance-notoriety-notoriety2-notoriety3-notoriety4-notoriety5-notoriety6-notoriety7-notoriety8-notoriety9-notoriety10-notoriety11-notoriety12-notoriety13-notoriety14-notoriety15-notoriety16-notoriety17-notoriety18-notoriety19-notoriety20-notoriety21-notoriety22-notoriety23-notoriety24-notoriety25-notoriety26-notoriety27-notoriety28-notoriety29-notoriety30-notoriety31--uofindbynotorietyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindByNotoriety(distance, notoriety, notoriety2, notoriety3, notoriety4, notoriety5, notoriety6, notoriety7, notoriety8, notoriety9, notoriety10, notoriety11, notoriety12, notoriety13, notoriety14, notoriety15, notoriety16, notoriety17, notoriety18, notoriety19, notoriety20, notoriety21, notoriety22, notoriety23, notoriety24, notoriety25, notoriety26, notoriety27, notoriety28, notoriety29, notoriety30, notoriety31)` — `UO.FindByNotoriety(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `notoriety` (Any), `notoriety2` (Any), `notoriety3` (Any), `notoriety4` (Any), `notoriety5` (Any), `notoriety6` (Any), `notoriety7` (Any), `notoriety8` (Any), `notoriety9` (Any), `notoriety10` (Any), `notoriety11` (Any), `notoriety12` (Any), `notoriety13` (Any), `notoriety14` (Any), `notoriety15` (Any), `notoriety16` (Any), `notoriety17` (Any), `notoriety18` (Any), `notoriety19` (Any), `notoriety20` (Any), `notoriety21` (Any), `notoriety22` (Any), `notoriety23` (Any), `notoriety24` (Any), `notoriety25` (Any), `notoriety26` (Any), `notoriety27` (Any), `notoriety28` (Any), `notoriety29` (Any), `notoriety30` (Any), `notoriety31` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindByNotoriety]`](DE-Runtime-Helpers-3#helper-3bed05febef9b825).
- [`InjectionScript.Runtime.InjectionApiUO.FindFilteredMobileSerial`](DE-Runtime-Helpers-1#helper-10f9deb95a1e9e5b): `FindFilteredMobileSerial(-1, CombineMask(values, 1), NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindVertical`](DE-Runtime-Helpers-4#helper-47e84a41a8f0c276): `bridge.GetFindVertical()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindFilteredMobileSerial(-1, CombineMask(values, 1),

                        NumberConversions.ToInt(values[0]), true, bridge.GetFindVertical(), -1, false))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findcount"></a>
## UO.FindCount

[Українська](UO-Topic-search#uo-findcount) · [Русский](RU-UO-Topic-search#uo-findcount) · [English](EN-UO-Topic-search#uo-findcount) · [Deutsch](DE-UO-Topic-search#uo-findcount) · [Français](FR-UO-Topic-search#uo-findcount) · [Italiano](IT-UO-Topic-search#uo-findcount) · [Español](ES-UO-Topic-search#uo-findcount) · [繁體中文](ZH-TW-UO-Topic-search#uo-findcount) · [日本語](JA-UO-Topic-search#uo-findcount) · [한국어](KO-UO-Topic-search#uo-findcount)

<a name="uo-findcount-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.FindCount();
int UO.FindCount(object? id);
```

Liest die Anzahl der Einsen im angegebenen Stapel, wenn ID übergeben wird. Die Form ohne Argumente behält eine eigene Bedeutung: die Anzahl der Objekte der letzten Suche.

<a name="uo-findcount-parameter"></a>
### Parameter

- `id` – Seriell/ID eines bestimmten Objekts: int, Dezimal-/Hex-Zeichenfolge oder Set-Alias ​​self, backpack, lasttarget, lastobject oder Name AddObject. Dies ist nicht graphic/type. Optionales Argument. Wenn ID übergeben wird, wird der aktuelle Betrag dieses bestimmten Artikels gelesen. Der Finditem-Alias ​​wählt explizit das erste Suchergebnis aus. Ohne Argument wird die Anzahl der gefundenen Objekte zurückgegeben.

<a name="uo-findcount-rückgabewert"></a>
### Rückgabewert

int: FindCount(id) – Anzahl der Einheiten im angegebenen Stapel (Amount); Ein normales einzelnes Element ergibt 1, ein unbekanntes/entferntes Element, ein fehlerhafter Alias ​​oder ein Mobilgerät ergibt 0. FindCount() ohne ID ist die Anzahl der Objekte in der letzten Suche: Ein Stapel wird unabhängig von der Menge als ein Objekt betrachtet. Zum Beispiel drei Stapel von 20, 50 und 100: FindCount()=3, FindCount(ID des zweiten Stapels)=50, FindFullQuantity()=170.

<a name="uo-findcount-verhalten"></a>
### Verhalten

- FindCount(id) entspricht dem Lesen von GetQuantity(id), löst keine Suche aus und ändert FindItem/FindCount()/FindFullQuantity/GetFoundItems nicht.
- ID bedeutet serial eines bestimmten Artikels, nicht type. Die Mengenänderung wird beim nächsten Aufruf von FindCount(id) berücksichtigt. Die Menge im entfernten Artikel beträgt 0; Es wird nicht automatisch nach einem anderen Stapel gesucht.
- Die ursprüngliche Kompatibilität ohne Argumente bleibt erhalten: FindCount() zählt Objekte. FindQuantity() liest einen gefundenen Stapel, FindFullQuantity() summiert die Einheiten aus der letzten Suche.
- Die Daten gehören zur letzten normalen Suche dieses Skripts. FindType mit 1–5-Argumenten, FindTypeEx, Count/CountEx/CountGround ersetzen die Ergebnisse. Zum Ändern dieses Snapshots sind keine erweiterten gefilterten Zeichenbefehle erforderlich.
- Eine neue Suche ohne Übereinstimmungen löscht FindItem, FindCount und FindFullQuantity sowie GetFoundItems. Das alleinige Lesen eines Ergebnisses löst keine neue Suche aus.

<a name="uo-findcount-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-findcount-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
UO.FindType(0x0EED, -1, "backpack");
var result = UO.FindCount();
UO.Print("FindCount: " + Convert.ToString(result));
```

<a name="uo-findcount-1-menge-in-einem-bestimmten-stapel-durch-id--direktes-skript"></a>
#### 1. Menge in einem bestimmten Stapel durch ID – direktes Skript

**Parameter und Ablauf:**

- id=0x40001234 ist ein Beispiel für einen serial-Stack. Ersetzen Sie den ID des Artikels durch Ihren.
- Ein Stapel von 50-Einheiten gibt 50 zurück; Einzelstück - 1; unbekannt ID - 0.

```csharp
var amount = UO.FindCount("0x40001234");
UO.Print("Units: " + Convert.ToString(amount));
```

<a name="uo-findcount-2-finden-sie-einen-artikel-und-lesen-sie-seine-menge-ab--skriptfunktion"></a>
#### 2. Finden Sie einen Artikel und lesen Sie seine Menge ab – Skriptfunktion

**Parameter und Ablauf:**

- FindType erhält type Gold 0x0EED, jedes hue=-1, Bereich backpack und gibt serial zurück.
- Das zurückgegebene serial-Element wird an FindCount übergeben. type 0x0EED selbst kann hier nicht übertragen werden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var units = UO.FindCount(item);
        UO.Print(Convert.ToString(units));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findcount-3-die-menge-im-letzten-ziel-und-im-gespeicherten-namen-ist-die-szenarioklasse"></a>
#### 3. Die Menge im letzten Ziel und im gespeicherten Namen ist die Szenarioklasse

**Parameter und Ablauf:**

- lasttarget muss auf ein Objekt hinweisen. AddObject speichert dieses serial unter dem Namen selected_stack.
- FindCount löst den Namen in ID auf und liest den Betrag. Wenn ein Zeichenziel ausgewählt ist, wird 0 zurückgegeben.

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
        var item = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(item)))
        {
            UO.AddObject("selected_stack", item);
            UO.Print(Convert.ToString(UO.FindCount("selected_stack")));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findcount-4-gold-suchergebnisse-messen--direktes-skript"></a>
#### 4. Gold-Suchergebnisse messen – direktes Skript

**Parameter und Ablauf:**

- type=0x0EED – Gold; color=-1 – beliebig hue; backpack – nur der direkte Inhalt des Rucksacks in dieser Form FindType.
- int – Anzahl der gefundenen Elemente/Zeichen, 0 ohne Übereinstimmungen. Ein Stapel von 1000-Einheiten zählt als ein Objekt. Dies ist keine Summe von Einheiten; es erfordert FindFullQuantity.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindCount();
UO.Print(Convert.ToString(value));
```

<a name="uo-findcount-5-artikel-und-einheiten-vergleichen--skriptfunktion"></a>
#### 5. Artikel und Einheiten vergleichen – Skriptfunktion

**Parameter und Ablauf:**

- Alle vier Lesevorgänge gehören zu einer Suche, bis dazwischen eine weitere Suche aufgerufen wird.
- Zum Beispiel zwei Stapel von 50: Artikel=2, Erster Stapel=50, Alle Einheiten=100; Zuerst enthält ID das eindeutige ID eines Stapels.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findcount-6-ergebnis-bis-zur-nächsten-suche-speichern--skriptklasse"></a>
#### 6. Ergebnis bis zur nächsten Suche speichern – Skriptklasse

**Parameter und Ablauf:**

- Das erste type ist Gold, das zweite 0x0F7A ist ein separater Reagenztyp. Das neue Team verändert die Gesamtaufnahme.
- Gespeichert bleibt die Nummer aus der ersten Suche. Der zweite Messwert gilt für das Reagenz, auch wenn keine Übereinstimmung vorliegt.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindCount();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindCount()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findcount-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-findcount-uofindcount--uofindcount"></a>
#### `UO.FindCount()` — `UO.FindCount()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.FindCount`](DE-Runtime-Helpers-4#helper-49efc3e18f25c476).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindCount`](DE-Runtime-Helpers-7#helper-79059a23d493a690): `bridge.FindCount()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int FindCount() => bridge.FindCount();
```

<a name="uo-findcount-uofindcountid--uofindcountany"></a>
#### `UO.FindCount(id)` — `UO.FindCount(Any)`

**Parameter:** `id` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.FindCount`](DE-Runtime-Helpers-2#helper-2992e0807535c40d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](DE-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int FindCount(InjectionValue id) => bridge.GetQuantity(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-finddistance"></a>
## UO.FindDistance

[Українська](UO-Topic-search#uo-finddistance) · [Русский](RU-UO-Topic-search#uo-finddistance) · [English](EN-UO-Topic-search#uo-finddistance) · [Deutsch](DE-UO-Topic-search#uo-finddistance) · [Français](FR-UO-Topic-search#uo-finddistance) · [Italiano](IT-UO-Topic-search#uo-finddistance) · [Español](ES-UO-Topic-search#uo-finddistance) · [繁體中文](ZH-TW-UO-Topic-search#uo-finddistance) · [日本語](JA-UO-Topic-search#uo-finddistance) · [한국어](KO-UO-Topic-search#uo-finddistance)

<a name="uo-finddistance-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.FindDistance();
void UO.FindDistance(object? value);
```

Liest oder ändert den standardmäßigen horizontalen Suchradius.

<a name="uo-finddistance-parameter"></a>
### Parameter

- `value` – Optional int. Ohne Argument - Lesen; Wert – Einstellung. Der Wert ist auf den Bereich 0..255 begrenzt; das Negative wird zu 0 und nicht zu „No-Limit“. In der neuen Laufzeit: 18; Der wiederhergestellte Zustand kann einen anderen Wert enthalten. Die Bruchzahl wird auf Null gekürzt; Numerische Zeichenfolgen double/0x sind ebenfalls akzeptabel. Verwenden Sie int, um eine implizite Konvertierung zu vermeiden.

<a name="uo-finddistance-rückgabewert"></a>
### Rückgabewert

Ohne Argumente: int ist die aktuelle Grenze (Entfernung in Zellen), nicht gefunden ID, Anzahl der Objekte oder bool. 0 bedeutet Nullgrenze, nicht Ausfall. Mit Wert: void – kein Wert; Dies ist nicht true/false oder die alte Einstellung. Lesen Sie nach der Installation FindDistance(), um den gespeicherten Wert herauszufinden.

<a name="uo-finddistance-verhalten"></a>
### Verhalten

- Abstand: max(abs(dx), abs(dy)) vom aktuellen Referenzpunkt des Client-Bereichs; ein diagonales Quadrat zählt als eins. Der Rand ist aktiviert. Für 0 sind nur Objekte auf demselben X/Y geeignet. Beim Bewegen von Mobilgeräten berücksichtigt die Entfernung die endgültige Position der Stufenreihe.
- Die Einstellung wird in der Laufzeit des aktuellen Skripts gespeichert; Seine Prozeduren verwenden einen einzelnen Wert. Unabhängige Laufzeiten haben separate Einstellungen. Lesen und Schreiben lösen keine Suche aus, löschen FindItem/FindCount/GetFoundItems, senden kein Paket, verschieben kein Zeichen und laden keine entfernten Objekte.
- FindTypeEx und FindTypesArrayEx verwenden diese Grenzen bei der Suche am Boden, jedoch nicht im Container. Die restlichen Filter sind type, hue, Ignore und das Vorhandensein eines geladenen Objekts. FindAtCoord ignoriert beide Grenzwerte. In erweiterten Befehlen kann expliziter Abstand/maxZ Einstellungen überschreiben; -1 bedeutet in solchen Parametern, die Einstellung zu übernehmen, im Gegensatz dazu, die Einstellung selbst auf -1 zu setzen. FindList filtert auch Z bei der Suche nach Containern; Die angegebene Containerausnahme gilt nicht für ihn.
- Speichern Sie den Wert vor der vorübergehenden Suche und stellen Sie ihn auf „Endgültig“ wieder her. Die Installation wird nicht automatisch abgebrochen. Funktioniert schließlich bei normaler Fertigstellung und einem abgefangenen Skriptfehler; Der Not-Aus-Schalter kann nicht als Reinigungsmechanismus verwendet werden.

<a name="uo-finddistance-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-finddistance-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.FindDistance();
UO.Print("FindDistance: " + Convert.ToString(result));
```

<a name="uo-finddistance-1-lesen-festlegen-und-bereichsbegrenzung--direktes-skript"></a>
#### 1. Lesen, Festlegen und Bereichsbegrenzung – Direktes Skript

**Parameter und Ablauf:**

- previous speichert die aktuelle Einstellung. value:=5 legt den normalen Grenzwert fest; 1000 zeigt die Grenze zu 255. Print liest das Ergebnis als separaten Aufruf ohne Argument. Stellt endlich das vorherige wieder her.

```csharp
var previous = UO.FindDistance();
try
{
    UO.FindDistance(5);
    UO.Print(Convert.ToString(UO.FindDistance()));
    UO.FindDistance(1000);
    UO.Print(Convert.ToString(UO.FindDistance()));
}
finally
{
    UO.FindDistance(previous);
}
```

<a name="uo-finddistance-2-temporäre-bodensuche--skriptfunktion"></a>
#### 2. Temporäre Bodensuche – Skriptfunktion

**Parameter und Ablauf:**

- previous speichert die Einstellung des aufrufenden Codes. 5 ändert nur FindDistance; die zweite Grenze bleibt gleich. 0x0EED – goldene Grafiken, -1 – jedes hue, Container=-1 – Welt, false – ohne Containerrekursion. id - eins serial; != 0 prüft die Verfügbarkeit. FindCount zählt ganze Objekte/Stapel. Stellt schließlich die Einstellung wieder her, nicht die Ergebnisliste.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(5);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-finddistance-3-vollständige-funktion-countgroundinrange--skriptklasse"></a>
#### 3. Vollständige Funktion CountGroundInRange – Skriptklasse

**Parameter und Ablauf:**

- CountGroundInRange(graphic, Radius, Höhe) speichert beide Grenzen, setzt Radius=5 und Höhe=10, sucht nach graphic=0x0EED und gibt FindCount() zurück. Ein Stapel wird als ein Objekt betrachtet. Die vollständige Funktion ist nach Main angegeben. Stellt endlich beide Limits wieder her, auch wenn das Verlassen per Return erfolgt; Das Suchergebnis bleibt verfügbar.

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-finddistance-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-finddistance-uofinddistance--uofinddistance"></a>
#### `UO.FindDistance()` — `UO.FindDistance()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-2#helper-24336082f7e454b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](DE-Runtime-Helpers-9#helper-9e86f2c1751a8fb7): `bridge.SetFindDistance(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](DE-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "finddistance":

                    if (arguments.Length > 0) { bridge.SetFindDistance(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindDistance());
```

<a name="uo-finddistance-uofinddistancevalue--uofinddistanceany"></a>
#### `UO.FindDistance(value)` — `UO.FindDistance(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-2#helper-24336082f7e454b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetFindDistance`](DE-Runtime-Helpers-9#helper-9e86f2c1751a8fb7): `bridge.SetFindDistance(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFindDistance`](DE-Runtime-Helpers-1#helper-1ba1e391c6a41b97): `bridge.GetFindDistance()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "finddistance":

                    if (arguments.Length > 0) { bridge.SetFindDistance(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetFindDistance());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findfullquantity"></a>
## UO.FindFullQuantity

[Українська](UO-Topic-search#uo-findfullquantity) · [Русский](RU-UO-Topic-search#uo-findfullquantity) · [English](EN-UO-Topic-search#uo-findfullquantity) · [Deutsch](DE-UO-Topic-search#uo-findfullquantity) · [Français](FR-UO-Topic-search#uo-findfullquantity) · [Italiano](IT-UO-Topic-search#uo-findfullquantity) · [Español](ES-UO-Topic-search#uo-findfullquantity) · [繁體中文](ZH-TW-UO-Topic-search#uo-findfullquantity) · [日本語](JA-UO-Topic-search#uo-findfullquantity) · [한국어](KO-UO-Topic-search#uo-findfullquantity)

<a name="uo-findfullquantity-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.FindFullQuantity();
```

Liest die Gesamtzahl der Einheiten im letzten Such-Snapshot.

<a name="uo-findfullquantity-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-findfullquantity-rückgabewert"></a>
### Rückgabewert

int – Summe max(1, Menge) der gefundenen Elemente; Jedes gefundene Zeichen fügt 1 hinzu. 0 keine Übereinstimmungen. Zwei Stapel von 50 ergeben 100 und FindCount ergeben 2. Dabei handelt es sich um eine Momentaufnahme zum Zeitpunkt der Suche, nicht um eine ständig aktualisierte Menge.

<a name="uo-findfullquantity-verhalten"></a>
### Verhalten

- Die Daten gehören zur letzten normalen Suche dieses Skripts. FindType mit 1–5-Argumenten, FindTypeEx, Count/CountEx/CountGround ersetzen die Ergebnisse. Zum Ändern dieses Snapshots sind keine erweiterten gefilterten Zeichenbefehle erforderlich.
- Eine neue Suche ohne Übereinstimmungen löscht FindItem, FindCount und FindFullQuantity sowie GetFoundItems. Das alleinige Lesen eines Ergebnisses löst keine neue Suche aus.

<a name="uo-findfullquantity-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-findfullquantity-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindFullQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findfullquantity-1-gold-suchergebnisse-messen--direktes-skript"></a>
#### 1. Gold-Suchergebnisse messen – direktes Skript

**Parameter und Ablauf:**

- type=0x0EED – Gold; color=-1 – beliebig hue; backpack – nur der direkte Inhalt des Rucksacks in dieser Form FindType.
- int – Summe max(1, Menge) der gefundenen Elemente; Jedes gefundene Zeichen fügt 1 hinzu. 0 keine Übereinstimmungen. Zwei Stapel von 50 ergeben 100 und FindCount ergeben 2. Dabei handelt es sich um eine Momentaufnahme zum Zeitpunkt der Suche, nicht um eine ständig aktualisierte Menge.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

<a name="uo-findfullquantity-2-artikel-und-einheiten-vergleichen--skriptfunktion"></a>
#### 2. Artikel und Einheiten vergleichen – Skriptfunktion

**Parameter und Ablauf:**

- Alle vier Lesevorgänge gehören zu einer Suche, bis dazwischen eine weitere Suche aufgerufen wird.
- Zum Beispiel zwei Stapel von 50: Artikel=2, Erster Stapel=50, Alle Einheiten=100; Zuerst enthält ID das eindeutige ID eines Stapels.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findfullquantity-3-ergebnis-bis-zur-nächsten-suche-speichern--skriptklasse"></a>
#### 3. Ergebnis bis zur nächsten Suche speichern – Skriptklasse

**Parameter und Ablauf:**

- Das erste type ist Gold, das zweite 0x0F7A ist ein separater Reagenztyp. Das neue Team verändert die Gesamtaufnahme.
- Gespeichert bleibt die Nummer aus der ersten Suche. Der zweite Messwert gilt für das Reagenz, auch wenn keine Übereinstimmung vorliegt.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindFullQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindFullQuantity()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findfullquantity-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-findfullquantity-uofindfullquantity--uofindfullquantity"></a>
#### `UO.FindFullQuantity()` — `UO.FindFullQuantity()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-B#helper-ba1c72b51005fa6e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindFullQuantity`](DE-Runtime-Helpers-E#helper-ed35e022d34774c5): `bridge.FindFullQuantity()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "findfullquantity": return new InjectionValue(bridge.FindFullQuantity());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-finditem"></a>
## UO.FindItem

[Українська](UO-Topic-search#uo-finditem) · [Русский](RU-UO-Topic-search#uo-finditem) · [English](EN-UO-Topic-search#uo-finditem) · [Deutsch](DE-UO-Topic-search#uo-finditem) · [Français](FR-UO-Topic-search#uo-finditem) · [Italiano](IT-UO-Topic-search#uo-finditem) · [Español](ES-UO-Topic-search#uo-finditem) · [繁體中文](ZH-TW-UO-Topic-search#uo-finditem) · [日本語](JA-UO-Topic-search#uo-finditem) · [한국어](KO-UO-Topic-search#uo-finditem)

<a name="uo-finditem-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.FindItem();
```

Liest serial des ersten Ergebnisses der letzten regulären Suche.

<a name="uo-finditem-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-finditem-rückgabewert"></a>
### Rückgabewert

int - serial/ID des ersten gefundenen Objekts, 0 wenn kein Ergebnis vorliegt. Dies ist numerisch serial, wohingegen FindType eine Hexadezimalzeichenfolge oder die leere Zeichenfolge zurückgibt. Gibt type nicht zurück.

<a name="uo-finditem-verhalten"></a>
### Verhalten

- Die Daten gehören zur letzten normalen Suche dieses Skripts. FindType mit 1–5-Argumenten, FindTypeEx, Count/CountEx/CountGround ersetzen die Ergebnisse. Zum Ändern dieses Snapshots sind keine erweiterten gefilterten Zeichenbefehle erforderlich.
- Eine neue Suche ohne Übereinstimmungen löscht FindItem, FindCount und FindFullQuantity sowie GetFoundItems. Das alleinige Lesen eines Ergebnisses löst keine neue Suche aus.

<a name="uo-finditem-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-finditem-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindItem();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-finditem-1-gold-suchergebnisse-messen--direktes-skript"></a>
#### 1. Gold-Suchergebnisse messen – direktes Skript

**Parameter und Ablauf:**

- type=0x0EED – Gold; color=-1 – beliebig hue; backpack – nur der direkte Inhalt des Rucksacks in dieser Form FindType.
- int - serial/ID des ersten gefundenen Objekts, 0 wenn kein Ergebnis vorliegt. Dies ist numerisch serial, wohingegen FindType eine Hexadezimalzeichenfolge oder die leere Zeichenfolge zurückgibt. Gibt type nicht zurück.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindItem();
UO.Print(Convert.ToString(value));
```

<a name="uo-finditem-2-artikel-und-einheiten-vergleichen--skriptfunktion"></a>
#### 2. Artikel und Einheiten vergleichen – Skriptfunktion

**Parameter und Ablauf:**

- Alle vier Lesevorgänge gehören zu einer Suche, bis dazwischen eine weitere Suche aufgerufen wird.
- Zum Beispiel zwei Stapel von 50: Artikel=2, Erster Stapel=50, Alle Einheiten=100; Zuerst enthält ID das eindeutige ID eines Stapels.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-finditem-3-ergebnis-bis-zur-nächsten-suche-speichern--skriptklasse"></a>
#### 3. Ergebnis bis zur nächsten Suche speichern – Skriptklasse

**Parameter und Ablauf:**

- Das erste type ist Gold, das zweite 0x0F7A ist ein separater Reagenztyp. Das neue Team verändert die Gesamtaufnahme.
- Gespeichert bleibt die Nummer aus der ersten Suche. Der zweite Messwert gilt für das Reagenz, auch wenn keine Übereinstimmung vorliegt.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindItem();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindItem()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-finditem-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-finditem-uofinditem--uofinditem"></a>
#### `UO.FindItem()` — `UO.FindItem()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-053f9cb9ebb8f14b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindItem`](DE-Runtime-Helpers-7#helper-7a3c45512ac91231): `bridge.FindItem`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "finditem": return new InjectionValue(bridge.FindItem);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-findlist"></a>
## UO.FindList

[Українська](UO-Topic-search#uo-findlist) · [Русский](RU-UO-Topic-search#uo-findlist) · [English](EN-UO-Topic-search#uo-findlist) · [Deutsch](DE-UO-Topic-search#uo-findlist) · [Français](FR-UO-Topic-search#uo-findlist) · [Italiano](IT-UO-Topic-search#uo-findlist) · [Español](ES-UO-Topic-search#uo-findlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-findlist) · [日本語](JA-UO-Topic-search#uo-findlist) · [한국어](KO-UO-Topic-search#uo-findlist)

<a name="uo-findlist-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.FindList(object? list);
string UO.FindList(object? list, object? container);
string UO.FindList(object? list, object? container, object? distance);
string UO.FindList(object? list, object? container, object? distance, object? notoriety);
string UO.FindList(object? list, object? container, object? distance, object? notoriety, object? nearest);
string UO.FindList(object? list, object? container, object? distance, object? notoriety, object? nearest, object? maxZ);
string UO.FindList(object? list, object? container, object? distance, object? notoriety, object? nearest, object? maxZ, object? includeIgnored);
```

Sucht nach heruntergeladenen Artikeln oder Mobiltelefonen in mehreren type/hue. Gibt das erste serial als Zeichenfolge zurück und speichert das gesamte geordnete Ergebnis für FindItem, FindCount und GetFoundItems.

<a name="uo-findlist-parameter"></a>
### Parameter

- `list` – Name der nicht leeren Menge AddFindList; oder ein flaches Array aus numerischen type; oder eine durch |, Komma, Semikolon oder Leerzeichen getrennte Zeichenfolge, z. B. „0x0EED|0x0F7A“. Array-/String-Typen verwenden ein beliebiges hue. [type,hue] Paare innerhalb eines Arrays werden nicht unterstützt; Erstellen Sie für hue eine benannte Menge. Die Reihenfolge der Einträge bestimmt die Priorität. Grafik/type des Artikels entweder body mobile statt seines serial. Typischerweise int 0..65535, einschließlich 0x0EED; -1 oder 0xFFFF bedeutet jedes type bei der Suche. Geben Sie einen Wert pro Eintrag an. Mehrere Typen werden durch separate Aufrufe hinzugefügt.
- `container` – Standard -1: Gegenstände, deren Stammcontainer ein Charakter ist (einschließlich verschachtelter Taschen und Ausrüstung). „my“ = -1. ground, „ground“, UO.Ground(), numerisch 0 oder 1 wählen Sie die Welt aus: Gegenstände am Boden und Mobilgeräte, außer self. „backpack“ oder serial des Containers >1 sucht nur nach direktem Inhalt, ohne Rekursion. Der Objektalias wird in serial aufgelöst; Ein falscher Alias ​​kann 0 ergeben, also überprüfen Sie es im Voraus mit GetSerial.
- `distance` – Nicht negativer Zellradius von max(abs(dx),abs(dy)); diagonal - eine Zelle. Gültig für Suche ground; Der direkte Inhalt des Behälters ist nicht durch die Entfernung begrenzt. Standardmäßig und mit einem negativen Argument wird UO.FindDistance() verwendet. 0 – das gleiche X/Y.
- `notoriety` – Standard – 1, beliebiger Code. Eine einzelne Zahl, die Zeichenfolge „5|6“ oder eine flache Zahlenreihe gibt die zulässigen Mobiltelefoncodes an; Mit diesem Filter werden Artikel ausgeschlossen. Codes: 0 unbekannt, 1 unschuldig, 2 Verbündeter, 3 grau, 4 kriminell, 5 Feind, 6 Mörder, 7 unverwundbar; Die Bedeutung der Beziehung wird vom Server bestimmt. Eine leere Maske /any/-1 ohne spezifische Codes begrenzt nicht. Beim Mischen von Platzhaltern und Codes bleiben die spezifischen Codes eine Einschränkung. Nicht-numerische Token werden neben gültigen ignoriert; Eine Maske nur aus fehlerhaften Token findet nichts.
- `nearest` – Standard false. false/0: Listeneintragspriorität zuerst, dann niedrigere Priorität serial. true/1: Zuerst Distanz, dann Aufnahmepriorität, dann serial. Dies ist eine Bestellung, kein zusätzlicher Filter.
- `maxZ` – Akzeptabler absoluter Unterschied zwischen Z und dem Zeichen, einschließlich. Das Standard- oder negative Argument ist UO.FindVertical(); 0 erlaubt nur das gleiche Z. Für einen expliziten serial-Container >1 nehmen Sie Z des geladenen Containers (wenn keiner vorhanden ist, Z Dinge); für andere Modi – Z Kandidat. Die Koordinaten eines Dinges in Gump entsprechen nicht der Höhe der Welt.
- `includeIgnored` – Standardmäßig sind false: serial von Ignore dieser Laufzeit ausgeschlossen. true/1 bezieht sie nur in diese Suche ein und löscht Ignore nicht.

<a name="uo-findlist-rückgabewert"></a>
### Rückgabewert

string: Hex-serial des ersten Ergebnisses (zum Beispiel „0x40000011“) oder die leere Zeichenfolge „“, wenn es keine Übereinstimmungen gibt. Dies ist ID, nicht type, Menge und nicht bool: Prüfergebnis != "", nicht Ergebnis == true. Bei einer normalen, nicht leeren Abfrage speichert FindItem dieselbe ID-Nummer, FindCount() – die Anzahl unterschiedlicher Objekte, GetFoundItems() – ein Array ihrer numerischen serial.

<a name="uo-findlist-verhalten"></a>
### Verhalten

- 1 bis 7 Positionsargumente; Sie können nur den Schwanz überspringen. Um maxZ anzugeben, übergeben Sie die vorhergehenden Argumente explizit. Die Suche erfolgt synchron basierend auf dem lokal geladenen Zustand: Der Container wird nicht geöffnet, Inhalte werden nicht geladen, die Sichtlinie/Verfügbarkeit wird nicht überprüft und es erfolgt kein Angriff.
- Jedes Objekt wird einmal einbezogen, auch wenn es mehreren Regeln entspricht. Seine Priorität ist der erste übereinstimmende Eintrag. Der unbekannte Name versucht, als Typzeichenfolge analysiert zu werden. unlesbar type/hue führt zu einem Konvertierungsfehler.
- Eine nicht leere Abfrage löscht vorherige FindItem/FindCount/GetFoundItems vor der Auswahl; Keine Übereinstimmungen hinterlassen leere Ergebnisse. Ausnahme: Ein leeres Array oder eine leere String-Liste gibt „“ VOR der Suche zurück und behält die vorherigen Ergebnisse bei. Zählen Sie FindCount nach einem solchen Aufruf nicht als neues Ergebnis.
- Durch das Ändern der Definitionen von AddFindList/ClearFindList/DeleteFindList wird der bereits gefundene Satz nicht geändert. Die andere Suche in dieser Laufzeit ersetzt FindItem und das gesamte Array, also speichern Sie GetFoundItems vor der verschachtelten Suche.
- Definitionen befinden sich im Status der angegebenen Skriptlaufzeit. Eine unabhängige andere Laufzeit verfügt über einen eigenen Satz. Durch das Schließen des IDE-Fensters werden diese Regeln nicht gelöscht. Dies ist keine Einstellungsdatei oder eine Liste globaler Spielobjekte.
- AddFindList hängt den Eintrag am Ende an; Wiederholungen werden nicht gelöscht. Um Ihr Kit erneut bereitzustellen, rufen Sie zunächst ClearFindList("Name") auf. Durch das Ändern von Definitionen werden bereits empfangene FindItem/FindCount/GetFoundItems nicht gelöscht.
- Der Datensatz speichert Textfelder. Das numerische Literal 0x0EED wird als „3821“ gespeichert, die Zeichenfolge „0x0EED“ wird als „0x0EED“ gespeichert. Die Suche wandelt beide Optionen in eine Zahl um und DeleteFindList vergleicht den gespeicherten Text. Verwenden Sie beim Hinzufügen und Löschen dasselbe Formular.
- Der unbekannte Name in FindList ist kein leerer registrierter Satz: Die Engine versucht, ihn als Liste numerischer Typen zu analysieren. Ein nicht numerischer Name verursacht einen Konvertierungsfehler. Erstellen Sie nach dem Löschen des letzten Eintrags einen neuen Satz, bevor Sie nach diesem Namen suchen.

<a name="uo-findlist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-findlist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.FindList(new[] { 0x0EED }, "backpack");
UO.Print("FindList: " + Convert.ToString(result));
```

<a name="uo-findlist-1-wählen-sie-eine-ressource-nach-priorität-aus-und-übertragen-sie-einen-stapel--direktes-skript"></a>
#### 1. Wählen Sie eine Ressource nach Priorität aus und übertragen Sie einen Stapel – direktes Skript

**Parameter und Ablauf:**

- Bei false hat Gold auch bei größeren Entfernungen Vorrang vor dem zweiten type. Radius 2 und maxZ=5 begrenzen die Kandidaten; Sie garantieren nicht das Recht, die Sache abzuholen.
- Dies ist eine echte Spielaktion: Nur der erste gefundene Gegenstand wird übertragen. Das Ergebnis MoveItem bedeutet nicht, dass der Server den gesamten Umzug bestätigt hat.

```csharp
BuildLoot();
var item = UO.FindList("loot", "ground", 2, -1, false, 5);
if (Truth(item == ""))
{
    return null;
}
var accepted = UO.MoveItem(item, 0, "backpack");
if (Truth(accepted == 0))
{
    UO.Print("Move was not accepted");
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findlist-2-speichern-sie-die-nächstgelegene-mobile-von-zwei-bekanntheits-skriptfunktionen"></a>
#### 2. Speichern Sie die nächstgelegene mobile von zwei Bekanntheits-Skriptfunktionen

**Parameter und Ablauf:**

- Sieben Parameter: zwei body, Welt, Radius 12, Codes 5 oder 6, nächster zuerst, Differenz Z nicht größer als 10, ignoriert ausgeschlossen. Es gibt nur Auswahl und Speicherung; Das angreifende Skript muss separat prüfen, ob geeignete Bedingungen vorliegen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.FindList("0x0190|0x0191", "ground", 12, "5|6", true, 10, false);
    if (Truth(target != ""))
    {
        UO.AddObject("candidate", target);
        UO.Print("Candidate: " + UO.GetName(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findlist-3-bestände-mehrerer-typen-aus-einem-array-zählen--skriptklasse"></a>
#### 3. Bestände mehrerer Typen aus einem Array zählen – Skriptklasse

**Parameter und Ablauf:**

- Durch die Deklaration der Variablentypen [1] werden in dieser Engine die Indizes 0 und 1 erstellt. Die Einheiten der beiden Typen werden summiert, nicht die Anzahl der Stapel. backpack beschränkt auf direkte Inhalte; Eingelegte Taschen gehören hier nicht zum Lieferumfang.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0EED;
        types[1] = 0x0F7A;
        var first = UO.FindList(types, "backpack");
        var total = 0;
        if (Truth(first != ""))
        {
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                total += UO.FindCount(item);
            }
        }

        if (Truth(total < 100))
        {
            UO.Print("Stock below limit: " + Convert.ToString(total));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-findlist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-findlist-uofindlistlist--uofindlistany"></a>
#### `UO.FindList(list)` — `UO.FindList(Any)`

**Parameter:** `list` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](DE-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](DE-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="uo-findlist-uofindlistlist-container--uofindlistanyany"></a>
#### `UO.FindList(list, container)` — `UO.FindList(Any,Any)`

**Parameter:** `list` (Any), `container` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](DE-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](DE-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="uo-findlist-uofindlistlist-container-distance--uofindlistanyanyany"></a>
#### `UO.FindList(list, container, distance)` — `UO.FindList(Any,Any,Any)`

**Parameter:** `list` (Any), `container` (Any), `distance` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](DE-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](DE-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="uo-findlist-uofindlistlist-container-distance-notoriety--uofindlistanyanyanyany"></a>
#### `UO.FindList(list, container, distance, notoriety)` — `UO.FindList(Any,Any,Any,Any)`

**Parameter:** `list` (Any), `container` (Any), `distance` (Any), `notoriety` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](DE-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](DE-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="uo-findlist-uofindlistlist-container-distance-notoriety-nearest--uofindlistanyanyanyanyany"></a>
#### `UO.FindList(list, container, distance, notoriety, nearest)` — `UO.FindList(Any,Any,Any,Any,Any)`

**Parameter:** `list` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](DE-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](DE-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="uo-findlist-uofindlistlist-container-distance-notoriety-nearest-maxz--uofindlistanyanyanyanyanyany"></a>
#### `UO.FindList(list, container, distance, notoriety, nearest, maxZ)` — `UO.FindList(Any,Any,Any,Any,Any,Any)`

**Parameter:** `list` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](DE-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](DE-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<a name="uo-findlist-uofindlistlist-container-distance-notoriety-nearest-maxz-includeignored--uofindlistanyanyanyanyanyanyany"></a>
#### `UO.FindList(list, container, distance, notoriety, nearest, maxZ, includeIgnored)` — `UO.FindList(Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `list` (Any), `container` (Any), `distance` (Any), `notoriety` (Any), `nearest` (Any), `maxZ` (Any), `includeIgnored` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [FindList]`](DE-Runtime-Helpers-0#helper-01fb22d147b142b3).
- [`InjectionScript.Runtime.InjectionApiUO.CompactFindList`](DE-Runtime-Helpers-5#helper-55ef4e16209080a1): `CompactFindList(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactFindList(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
