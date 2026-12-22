[Українська](UO-Topic-items) · [Русский](RU-UO-Topic-items) · [English](EN-UO-Topic-items) · [Deutsch](DE-UO-Topic-items) · [Français](FR-UO-Topic-items) · [Italiano](IT-UO-Topic-items) · [Español](ES-UO-Topic-items) · [繁體中文](ZH-TW-UO-Topic-items) · [日本語](JA-UO-Topic-items) · [한국어](KO-UO-Topic-items)

# Gegenstände

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Eigenschaften, Nutzung und Überlassung von Gegenständen. Serial wählt einen bestimmten Artikel aus; type/graphic wählt die Ansicht aus. Die Übergabe der Stapeleinheiten und die Anzahl der überführten Artikel haben unterschiedliche Parameter.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Item Properties | [UO.GetSerial](DE-UO-Topic-items#uo-getserial) · [UO.GetType](DE-UO-Topic-items#uo-gettype) · [UO.GetGraphic](DE-UO-Topic-items#uo-getgraphic) · [UO.GetColor](DE-UO-Topic-items#uo-getcolor) · [UO.GetQuantity](DE-UO-Topic-items#uo-getquantity) · [UO.GetName](DE-UO-Topic-items#uo-getname) · [UO.GetTooltip](DE-UO-Topic-items#uo-gettooltip) · [UO.ContainerOf](DE-UO-Topic-containers#uo-containerof) · [UO.GetParent](DE-UO-Topic-containers#uo-getparent) · [UO.GetLayer](DE-UO-Topic-items#uo-getlayer) · [UO.IsMovable](DE-UO-Topic-items#uo-ismovable) · [UO.GetX](DE-UO-Topic-world-geometry#uo-getx) · [UO.GetY](DE-UO-Topic-world-geometry#uo-gety) · [UO.GetZ](DE-UO-Topic-world-geometry-Part-2#uo-getz) |
| Artikel finden | [UO.FindType](DE-UO-Topic-search-Part-2#uo-findtype) · [UO.FindTypeEx](DE-UO-Topic-search-Part-2#uo-findtypeex) · [UO.FindTypesArrayEx](DE-UO-Topic-search-Part-2#uo-findtypesarrayex) · [UO.FindItem](DE-UO-Topic-search#uo-finditem) · [UO.FindAnyType](DE-UO-Topic-search#uo-findanytype) · [UO.FindAtCoord](DE-UO-Topic-search#uo-findatcoord) · [UO.FindList](DE-UO-Topic-search#uo-findlist) · [UO.FindDistance](DE-UO-Topic-search#uo-finddistance) · [UO.FindVertical](DE-UO-Topic-search-Part-2#uo-findvertical) |
| Elemente verwenden | [UO.UseObject](DE-UO-Topic-items-Part-2#uo-useobject) · [UO.UseType](DE-UO-Topic-items-Part-2#uo-usetype) · [UO.UseFromGround](DE-UO-Topic-items-Part-2#uo-usefromground) · [UO.UseWorldObject](DE-UO-Topic-items-Part-2#uo-useworldobject) · [UO.UseItemOnMobile](DE-UO-Topic-items-Part-2#uo-useitemonmobile) |
| Moving Artikel | [UO.Grab](DE-UO-Topic-items#uo-grab) · [UO.Drag](DE-UO-Topic-items#uo-drag) · [UO.Drop](DE-UO-Topic-items#uo-drop) · [UO.MoveItem](DE-UO-Topic-items-Part-2#uo-moveitem) · [UO.MoveItems](DE-UO-Topic-items-Part-2#uo-moveitems) · [UO.MassMove](DE-UO-Topic-items#uo-massmove) · [UO.EmptyContainer](DE-UO-Topic-items#uo-emptycontainer) |
| Ground Artikel | [UO.GetWorldItems](DE-UO-Topic-search-Part-2#uo-getworlditems) · [UO.FindType](DE-UO-Topic-search-Part-2#uo-findtype) · [UO.CountGround](DE-UO-Topic-search#uo-countground) · [UO.MoveItem](DE-UO-Topic-items-Part-2#uo-moveitem) |
| Containerartikel | [UO.GetContent](DE-UO-Topic-containers#uo-getcontent) · [UO.FindTypeEx](DE-UO-Topic-search-Part-2#uo-findtypeex) · [UO.OpenContainer](DE-UO-Topic-containers#uo-opencontainer) |
| Fake-/Kundenartikel | [UO.MakeFakeItem](DE-UO-Topic-items#uo-makefakeitem) · [UO.DeleteObject](DE-UO-Topic-items#uo-deleteobject) |
| Dye | [UO.Dye](DE-UO-Topic-items#uo-dye) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Artikeleigenschaften

[UO.Exists](DE-UO-Topic-items#uo-exists) · [UO.IsObjectExists](DE-UO-Topic-items#uo-isobjectexists) · [UO.GetSerial](DE-UO-Topic-items#uo-getserial) · [UO.GetType](DE-UO-Topic-items#uo-gettype) · [UO.GetGraphic](DE-UO-Topic-items#uo-getgraphic) · [UO.GetColor](DE-UO-Topic-items#uo-getcolor) · [UO.GetQuantity](DE-UO-Topic-items#uo-getquantity) · [UO.Name](DE-UO-Topic-items-Part-2#uo-name) · [UO.GetName](DE-UO-Topic-items#uo-getname) · [UO.GetAltName](DE-UO-Topic-items#uo-getaltname) · [UO.GetTooltip](DE-UO-Topic-items#uo-gettooltip) · [UO.GetTooltipRec](DE-UO-Topic-items#uo-gettooltiprec) · [UO.GetLayer](DE-UO-Topic-items#uo-getlayer) · [UO.GetLocked](DE-UO-Topic-items#uo-getlocked) · [UO.IsMovable](DE-UO-Topic-items#uo-ismovable) · [UO.GetFlags](DE-UO-Topic-items#uo-getflags) · [UO.ReceiveObjectName](DE-UO-Topic-items-Part-2#uo-receiveobjectname) · [UO.UpdateObject](DE-UO-Topic-items-Part-2#uo-updateobject)

### Elemente verwenden

[UO.UseObject](DE-UO-Topic-items-Part-2#uo-useobject) · [UO.UseType](DE-UO-Topic-items-Part-2#uo-usetype) · [UO.UseFromGround](DE-UO-Topic-items-Part-2#uo-usefromground) · [UO.UseWorldObject](DE-UO-Topic-items-Part-2#uo-useworldobject) · [UO.UseItemOnMobile](DE-UO-Topic-items-Part-2#uo-useitemonmobile) · [UO.ClickOnObject](DE-UO-Topic-items#uo-clickonobject) · [UO.TicksUse](DE-UO-Topic-items-Part-2#uo-ticksuse)

### Moving Artikel

[UO.Grab](DE-UO-Topic-items#uo-grab) · [UO.Drag](DE-UO-Topic-items#uo-drag) · [UO.DragItem](DE-UO-Topic-items#uo-dragitem) · [UO.Drop](DE-UO-Topic-items#uo-drop) · [UO.DropHere](DE-UO-Topic-items#uo-drophere) · [UO.DropItem](DE-UO-Topic-items#uo-dropitem) · [UO.MoveItem](DE-UO-Topic-items-Part-2#uo-moveitem) · [UO.MoveItems](DE-UO-Topic-items-Part-2#uo-moveitems) · [UO.MassMove](DE-UO-Topic-items#uo-massmove) · [UO.EmptyContainer](DE-UO-Topic-items#uo-emptycontainer) · [UO.DropDelay](DE-UO-Topic-items#uo-dropdelay) · [UO.DropCheckCoord](DE-UO-Topic-items#uo-dropcheckcoord) · [UO.Picking](DE-UO-Topic-items-Part-2#uo-picking)

### Gefälschte/Kundenartikel

[UO.MakeFakeItem](DE-UO-Topic-items#uo-makefakeitem) · [UO.DeleteObject](DE-UO-Topic-items#uo-deleteobject)

### Dye

[UO.Dye](DE-UO-Topic-items#uo-dye)

### Gespeicherte Objekte

[UO.AddObject](DE-UO-Topic-items#uo-addobject) · [UO.AddType](DE-UO-Topic-items#uo-addtype) · [UO.EasyObject](DE-UO-Topic-items#uo-easyobject) · [UO.UserObject](DE-UO-Topic-items-Part-2#uo-userobject) · [UO.LastObject](DE-UO-Topic-items#uo-lastobject) · [UO.Forget](DE-UO-Topic-items#uo-forget)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.MoveItem

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-items-Part-2#uo-moveitem)

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

### UO.MassMove

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-items#uo-massmove)

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

## Referenzteile

[1](DE-UO-Topic-items) · [2](DE-UO-Topic-items-Part-2)

## Vollständige Befehlsreferenz

---

<a name="uo-addobject"></a>
## UO.AddObject

[Українська](UO-Topic-items#uo-addobject) · [Русский](RU-UO-Topic-items#uo-addobject) · [English](EN-UO-Topic-items#uo-addobject) · [Deutsch](DE-UO-Topic-items#uo-addobject) · [Français](FR-UO-Topic-items#uo-addobject) · [Italiano](IT-UO-Topic-items#uo-addobject) · [Español](ES-UO-Topic-items#uo-addobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-addobject) · [日本語](JA-UO-Topic-items#uo-addobject) · [한국어](KO-UO-Topic-items#uo-addobject)

<a name="uo-addobject-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddObject(object? name);
void UO.AddObject(object? name, object? objectRawId);
```

Speichert ein benanntes serial-Objekt zur späteren Verwendung durch Skripte. Die Form mit zwei Argumenten gibt das Objekt sofort an; Ein Argument löst die Auswahl eines Objekts durch den Cursor aus.

<a name="uo-addobject-parameter"></a>
### Parameter

- `name` ist ein nicht leerer Name, unter dem das Objekt zur Laufzeit verfügbar ist.
- `objectRawId` - serial oder ein bereits gespeicherter Objektname. Die Ein-Argument-Überladung akzeptiert diesen Parameter nicht, sondern fordert stattdessen die Auswahl eines Objekts an.

<a name="uo-addobject-rückgabewert"></a>
### Rückgabewert

`void`. Überprüfen Sie die gespeicherte Bindung, indem Sie das Objekt anhand seines Namens lesen. Der Anruf gibt nicht serial zurück.

<a name="uo-addobject-verhalten"></a>
### Verhalten

- Bei zwei Argumenten löst die Laufzeit `objectRawId` auf und speichert serial unter `name`. Mit einem Argument fordert der Client eine Objektauswahl an: Das Element oder mobile wird ausgewählt, nicht jedoch die Kartenzelle. Vor der Auswahl wird die vorherige Bindung mit demselben Namen gelöscht; Durch Abbrechen/Verlieren des Cursors wird dieser nicht wiederhergestellt.

<a name="uo-addobject-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-addobject-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddObject");
UO.AddObject("target");
```

<a name="uo-addobject-1-speichern-sie-serial-eines-bekannten-artikels-unter-einem-passenden-namen---direktes-drehbuch"></a>
#### 1. Speichern Sie serial eines bekannten Artikels unter einem passenden Namen. - direktes Drehbuch

**Parameter und Ablauf:**

- Speichern Sie serial eines bekannten Artikels unter einem passenden Namen.

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

<a name="uo-addobject-2-fordern-sie-die-auswahl-eines-elements-an-oder-mobile-mit-dem-cursor-und-nennen-sie-es-ziel---skriptfunktion"></a>
#### 2. Fordern Sie die Auswahl eines Elements an oder mobile mit dem Cursor und nennen Sie es Ziel. - Skriptfunktion

**Parameter und Ablauf:**

- Fordern Sie die Auswahl eines Elements an oder mobile mit dem Cursor und nennen Sie es Ziel.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("target");
    return null;
}
```

<a name="uo-addobject-3-durch-erneutes-speichern-des-namens-wird-die-bindung-durch-ein-neues-serial-ersetzt---skriptklasse"></a>
#### 3. Durch erneutes Speichern des Namens wird die Bindung durch ein neues serial ersetzt. - Skriptklasse

**Parameter und Ablauf:**

- Durch erneutes Speichern des Namens wird die Bindung durch ein neues serial ersetzt.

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addobject-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-addobject-uoaddobjectname--uoaddobjectstring"></a>
#### `UO.AddObject(name)` — `UO.AddObject(String)`

**Parameter:** `name` (String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](DE-Runtime-Helpers-8#helper-812cbe9bfc200785).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"What is {name}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddObject`](DE-Runtime-Helpers-B#helper-bae4387b6e5cc548): `bridge.AddObject(name)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void AddObject(string name)

        {

            SystemMessage($"What is {name}");

            bridge.AddObject(name);

        }
```

<a name="uo-addobject-uoaddobjectname-objectrawid--uoaddobjectanyany"></a>
#### `UO.AddObject(name, objectRawId)` — `UO.AddObject(Any,Any)`

**Parameter:** `name` (Any), `objectRawId` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](DE-Runtime-Helpers-C#helper-c27bb2a862356f8d).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](DE-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(objectRawId, id => AddObject((string)name, id))`.
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](DE-Runtime-Helpers-9#helper-9d48ce1df5038f82): `AddObject((string)name, id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void AddObject(InjectionValue name, InjectionValue objectRawId) 

            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-addtype"></a>
## UO.AddType

[Українська](UO-Topic-items#uo-addtype) · [Русский](RU-UO-Topic-items#uo-addtype) · [English](EN-UO-Topic-items#uo-addtype) · [Deutsch](DE-UO-Topic-items#uo-addtype) · [Français](FR-UO-Topic-items#uo-addtype) · [Italiano](IT-UO-Topic-items#uo-addtype) · [Español](ES-UO-Topic-items#uo-addtype) · [繁體中文](ZH-TW-UO-Topic-items#uo-addtype) · [日本語](JA-UO-Topic-items#uo-addtype) · [한국어](KO-UO-Topic-items#uo-addtype)

<a name="uo-addtype-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddType(object? name);
void UO.AddType(object? name, object? @type);
```

Speichert einen Anzeigenamen für den Element- oder Körpergrafiktyp mobile. Beispielsweise können Sie nach UO.AddType("bandage", 0x0E21) über den Namen „Bandage“ nach Bandagen suchen oder diese verwenden, ohne die Ziffer type in jeder Zeile zu wiederholen. Dabei wird ein Name → grafische Zuordnung eingerichtet, kein Element erstellt oder ein bestimmtes ID gespeichert.

<a name="uo-addtype-parameter"></a>
### Parameter

- `name` – Erforderliche Zeichenfolge in Anführungszeichen – Ihr Typname. Randabstände werden entfernt, Groß- und Kleinschreibung spielt keine Rolle: „Bandage“ und „bandage“ sind ein Eintrag. Leere Zeichenfolge, numerischer Name, beliebiges Wort, Symbol | und Steuerzeichen sind verboten. Dies ist der Parameterwert, keine neue Variable oder kein UO-Befehl: Nachfolgende Aufrufe erfordern ebenfalls Anführungszeichen.
- `type` – Optional int 0..65535: Grafik/type, wie 0x0E21 oder 3617. Eine Zeichenfolge mit einer Dezimal-/Hexadezimalzahl oder dem Namen eines bereits gespeicherten Typs ist akzeptabel. Letzterer kopiert seine aktuelle Nummer, stellt keine Verbindung zwischen Namen her. ID der Form 0x40001001, negative Zahlen, Brüche und unbekannte Namen werden nicht akzeptiert. Wenn kein Argument vorhanden ist, erscheint ein Auswahlcursor: Klicken Sie auf das geladene Element, auch innerhalb des Containers, oder mobile. Die Grafik des ausgewählten Objekts wird gespeichert; Bodenbelag und statische Fliesen sind nicht geeignet.

<a name="uo-addtype-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Schreiben Sie in eine separate Zeile, ohne var Ergebnis = und ohne Vergleich mit true/1. Der Befehl gibt nicht das ausgewählte type, serial oder Erfolgsflag zurück. Beim Abbrechen mit der Maus bleibt die alte Eingabe erhalten; wenn vorher kein Name vorhanden war, bleibt er undefiniert. Die nächste Skriptzeile wird nach einem normalen Abbruch ausgeführt. Lösen Sie die Aktion also nicht automatisch aus, vorausgesetzt, der Benutzer hat definitiv ein neues Element ausgewählt.

<a name="uo-addtype-verhalten"></a>
### Verhalten

- Die Form AddType(Name, type) speichert die Nummer sofort, ohne Cursor und ohne Netzwerkaktion. Eine Wiederholung mit demselben Namen ersetzt ihren Typ. Ein fehlerhafter Wert zerstört den vorherigen Eintrag nicht. Das Formular AddType(Name) wartet auf Auswahl; Esc, das Ersetzen des Cursors durch eine andere Aktion oder ein ungeeignetes Ziel lässt den Eintrag unverändert. Durch das erzwungene Anhalten des Skripts wird die Wartezeit unterbrochen und nur der dazugehörige Cursor freigegeben.
- Typnamen werden von AddObject getrennt gehalten: Das gleiche Wort könnte type in FindType und serial in UseObject darstellen. AddType("supply", 0x0E21) allein macht UseObject("supply") nicht gültig. Verwenden Sie für einen bestimmten Artikel AddObject/GetSerial; für eine Artikelfamilie - AddType und Parameter type.
- Namen werden in den Parametern type FindType (alle Formen), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, aufgelöst. CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround und WaitTargetObjectType. In Masken der Typen GetMobiles/FindAnyType/WaitTarget können Sie Namen über | kombinieren oder Array; Die Regeln der Bekanntheit bleiben getrennt. Die Wörter menschlich/nah und andere FindMobile-Filter werden nicht überschrieben.
- Es wird nur die Grafik gespeichert, keine Farbe, Menge, Behälter, Artikelname, Ebene oder Eigenschaften. Zwei Artikel desselben Typs mit unterschiedlichen Farben erfordern bei der Suche eine separate Farbe. Der Eintrag bestätigt nicht, dass das Element derzeit vorhanden ist, verfügbar ist oder dass der Server die Aktion zulässt.

<a name="uo-addtype-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-addtype-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddType");
UO.AddType("my_tool");
```

<a name="uo-addtype-1-einen-gefundenen-goldstapel-hochheben--direktes-skript"></a>
#### 1. Einen gefundenen Goldstapel hochheben – direktes Skript

**Parameter und Ablauf:**

- gold_stack – Name; 0x0EED – Grafisches Gold. FindType: -1 – jede Farbe, ground – Erde, 2 – Suchradius. Es wird der String serial oder ein leerer String zurückgegeben.
- MoveItem erhält das gefundene serial, 0 für den gesamten Stapel und backpack als Ziel. Dies ist ein Stapel, nicht alle Stapel im Umkreis. Die Verfügbarkeit der Übertragung und das tatsächliche Ergebnis hängen vom Server ab; Die Typdefinition selbst trägt nichts.

```csharp
UO.AddType("gold_stack", 0x0EED);
var item = UO.FindType("gold_stack", -1, "ground", 2);
if (Truth(item == ""))
{
    UO.Print("No loaded gold stack within 2 tiles");
    return null;
}
var moved = UO.MoveItem(item, 0, "backpack");
if (Truth(moved == 0))
{
    UO.Print("Move request failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addtype-2-verwenden-sie-einen-verband-nur-wenn-die-gesundheit-niedrig-ist--skriptfunktion"></a>
#### 2. Verwenden Sie einen Verband nur, wenn die Gesundheit niedrig ist – Skriptfunktion

**Parameter und Ablauf:**

- Die Zeichenfolgennummer 0x0E21 wird als int Grafik gespeichert. Life/MaxHP vergleiche HP Zeichen. FindType sucht rekursiv nach einer beliebigen Farbe im Rucksack; -1 in der Ferne verwendet das Standardsuchverhalten.
- self ist der Anwendungszweck, Verband nach FindType ist eine Variable mit serial. Die Warteschlange des Ziels wird vorbereitet, bevor der Gegenstand verwendet wird. Das Skript sendet die Verwendung und behauptet nicht, dass die Behandlung bereits abgeschlossen ist; Der Behandlungstimer/die Regeln hängen vom Server ab.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddType("bandage", "0x0E21");
    if (Truth(UO.Life() >= UO.MaxHP()))
    {
        return null;
    }

    var bandage = UO.FindType("bandage", -1, "backpack", -1, true);
    if (Truth(bandage == ""))
    {
        UO.Print("No loaded bandages in backpack");
        return null;
    }

    UO.WaitTargetObject("self");
    UO.UseObject(bandage);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addtype-3-weisen-sie-ihr-werkzeug-der-maus-zu-und-wenden-sie-es-als-separate-prozedur-an--skriptklasse"></a>
#### 3. Weisen Sie Ihr Werkzeug der Maus zu und wenden Sie es als separate Prozedur an – Skriptklasse

**Parameter und Ablauf:**

- Main enthält nur den Namen, daher wird der Cursor geöffnet. Der Werkzeugtyp wird gespeichert, nicht sein ID und nicht seine Farbe. UseSavedTool ist eine normale eigenständige Prozedur C#, kein integrierter Befehl.
- UseType sucht im Rucksack nach einer Instanz eines gespeicherten Typs einer beliebigen Farbe und verwendet sie; gibt int serial oder 0 zurück, wenn es fehlt. Wenn der Name nie definiert wurde, handelt es sich um einen Argumentfehler und nicht um das Ergebnis von 0. Nach der Aufhebung der Zuweisung ruft Main UseSavedTool nicht auf.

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
        UO.AddType("my_tool");
        return null;
    }

    void UseSavedTool()
    {
        var used = UO.UseType("my_tool", -1, "backpack");
        if (Truth(used == 0))
        {
            UO.Print("No matching loaded tool in backpack");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addtype-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-addtype-uoaddtypename--uoaddtypeany"></a>
#### `UO.AddType(name)` — `UO.AddType(Any)`

**Parameter:** `name` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-8#helper-8cca1ac7e21731cf).
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](DE-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<a name="uo-addtype-uoaddtypename-type--uoaddtypeanyany"></a>
#### `UO.AddType(name, type)` — `UO.AddType(Any,Any)`

**Parameter:** `name` (Any), `type` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-8#helper-8cca1ac7e21731cf).
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](DE-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clickonobject"></a>
## UO.ClickOnObject

[Українська](UO-Topic-items#uo-clickonobject) · [Русский](RU-UO-Topic-items#uo-clickonobject) · [English](EN-UO-Topic-items#uo-clickonobject) · [Deutsch](DE-UO-Topic-items#uo-clickonobject) · [Français](FR-UO-Topic-items#uo-clickonobject) · [Italiano](IT-UO-Topic-items#uo-clickonobject) · [Español](ES-UO-Topic-items#uo-clickonobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-clickonobject) · [日本語](JA-UO-Topic-items#uo-clickonobject) · [한국어](KO-UO-Topic-items#uo-clickonobject)

<a name="uo-clickonobject-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClickOnObject(object? objID);
```

Sendet einen einzelnen Klick auf ein Objekt über GameActions.SingleClick.

<a name="uo-clickonobject-parameter"></a>
### Parameter

- `objID` – Seriennummer des Objekts oder unterstützter Name von self/backpack/lasttarget/saved object; Numerische Zeichenfolgen und 0x-Zeichenfolgen werden zur Laufzeit aufgelöst.

<a name="uo-clickonobject-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-clickonobject-verhalten"></a>
### Verhalten

- Click löst die Verbindung durch ObjectChecked auf. ClickOnObject verwendet zunächst Arg für serial und ruft Click(int) auf. Hierbei handelt es sich um eine Bitte um die Unterschrift/Informationen des Artikels, nicht um DoubleClick oder die Verwendung des Artikels. Die Serverantwort kommt asynchron.

<a name="uo-clickonobject-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clickonobject-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClickOnObject");
UO.ClickOnObject("self");
```

<a name="uo-clickonobject-1-klicken-sie-auf-zeichen--direktes-skript"></a>
#### 1. Klicken Sie auf Zeichen – direktes Skript

**Parameter und Ablauf:**

- Ein einzelner Klick wird an self gesendet.

```csharp
UO.ClickOnObject("self");
```

<a name="uo-clickonobject-2-klicken-sie-auf-das-letzte-ziel--skriptfunktion"></a>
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

<a name="uo-clickonobject-3-sie-klicken-auf-den-rucksack--skriptklasse"></a>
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
<a name="uo-clickonobject-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-clickonobject-uoclickonobjectobjid--uoclickonobjectany"></a>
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

---

<a name="uo-deleteobject"></a>
## UO.DeleteObject

[Українська](UO-Topic-items#uo-deleteobject) · [Русский](RU-UO-Topic-items#uo-deleteobject) · [English](EN-UO-Topic-items#uo-deleteobject) · [Deutsch](DE-UO-Topic-items#uo-deleteobject) · [Français](FR-UO-Topic-items#uo-deleteobject) · [Italiano](IT-UO-Topic-items#uo-deleteobject) · [Español](ES-UO-Topic-items#uo-deleteobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-deleteobject) · [日本語](JA-UO-Topic-items#uo-deleteobject) · [한국어](KO-UO-Topic-items#uo-deleteobject)

<a name="uo-deleteobject-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.DeleteObject(object? name);
```

Entfernt den gespeicherten Objektnamen aus der Laufzeittabelle.

<a name="uo-deleteobject-parameter"></a>
### Parameter

- `name` – string Name in der Objekttabelle; Nur dieser Eintrag wird gelöscht.

<a name="uo-deleteobject-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-deleteobject-verhalten"></a>
### Verhalten

- Wenn ein Name gefunden wird, wird der Eintrag gelöscht und eine Bestätigung gedruckt. Wenn kein Name vorhanden ist, wird die Meldung „nicht gefunden“ ausgegeben. Das Serverobjekt und sein Inhalt werden nicht gelöscht.

<a name="uo-deleteobject-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-deleteobject-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.DeleteObject");
UO.DeleteObject("temporary");
```

<a name="uo-deleteobject-1-erstellten-namen-löschen--direktes-skript"></a>
#### 1. Erstellten Namen löschen – direktes Skript

**Parameter und Ablauf:**

- Es wird nur die temporäre Verbindung mit dem serial des Charakters entfernt.

```csharp
UO.AddObject("temporary",UO.Self());
UO.DeleteObject("temporary");
```

<a name="uo-deleteobject-2-fehlender-name--skriptfunktion"></a>
#### 2. Fehlender Name – Skriptfunktion

**Parameter und Ablauf:**

- Ein fehlender Name führt zu einer Diagnosemeldung.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DeleteObject("missing-example-name");
    return null;
}
```

<a name="uo-deleteobject-3-namen-in-variable-speichern--skriptklasse"></a>
#### 3. Namen in Variable speichern – Skriptklasse

**Parameter und Ablauf:**

- Die string-Variable gibt den genauen Eintrag an, der gelöscht werden soll.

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
        var name = "temporary";
        UO.AddObject(name, UO.Self());
        UO.DeleteObject(name);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-deleteobject-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-deleteobject-uodeleteobjectname--uodeleteobjectstring"></a>
#### `UO.DeleteObject(name)` — `UO.DeleteObject(String)`

**Parameter:** `name` (String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.DeleteObject`](DE-Runtime-Helpers-6#helper-685209be526cb232).
- [`InjectionScript.Runtime.State.RuntimeDictionary.TryGet`](DE-Runtime-Helpers-1#helper-13a639ed21dbbdd3): `objects.TryGet(name, out int value)`.
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](DE-Runtime-Helpers-C#helper-c398e54996674988): `objects.Remove(name)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"Object {name} has been deleted")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void DeleteObject(string name)

        {

            if (objects.TryGet(name, out int value))

            {

                objects.Remove(name);

                SystemMessage($"Object {name} has been deleted");

            }

            else

                SystemMessage($"Object {name} not found");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-drag"></a>
## UO.Drag

[Українська](UO-Topic-items#uo-drag) · [Русский](RU-UO-Topic-items#uo-drag) · [English](EN-UO-Topic-items#uo-drag) · [Deutsch](DE-UO-Topic-items#uo-drag) · [Français](FR-UO-Topic-items#uo-drag) · [Italiano](IT-UO-Topic-items#uo-drag) · [Español](ES-UO-Topic-items#uo-drag) · [繁體中文](ZH-TW-UO-Topic-items#uo-drag) · [日本語](JA-UO-Topic-items#uo-drag) · [한국어](KO-UO-Topic-items#uo-drag)

<a name="uo-drag-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Drag(object? id);
int UO.Drag(object? id, object? amount);
int UO.Drag(object? id, object? amount, object? timeout);
void UO.Drag(object? fromX, object? fromY, object? toX, object? toY);
```

Bringt ein bestimmtes Element zum Cursor; Ein separates Formular mit vier Argumenten zieht die Maus in einem Windows-Fenster.

<a name="uo-drag-parameter"></a>
### Parameter

- `id` – Seriennummer eines bestimmten Elements/Zeichens: Zahl, Hexadezimal-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Das ist nicht type. Das Objekt muss geladen sein; Überprüfen Sie vor der Aktion Exists.
- `amount` – Anzahl der Einheiten in einem Stapel. 0 oder ein negativer Wert bedeutet den gesamten Stapel; Das Positive wird durch die verfügbare Menge begrenzt. Es ist NICHT die Anzahl der Stapel, die MassMove begrenzt. Wenn nicht vorhanden, entspricht 0.
- `timeout` – Optionales drittes Argument: auf beobachtbares Picking warten, bis die angegebene Anzahl von Millisekunden erreicht ist; Der Standardwert ist 0. Ein negativer Wert entspricht 0.
- `fromX` – Nur vier int-Formulare: das anfängliche X der Maus in Client-Fensterpixeln.
- `fromY` – Ursprüngliches Maus-Y in den Pixeln des Client-Fensters.
- `toX` – Das End-X der Maus in Pixel.
- `toY` – Das End-Y der Maus in Pixel.

<a name="uo-drag-rückgabewert"></a>
### Rückgabewert

Mit 1..3 int-Argumenten: 1 — die Lift-Anfrage wurde vom Client akzeptiert (mit Timeout>0 wurde auch ein beschäftigter Cursor beobachtet); 0 – Aufzug abgelehnt oder Zeitüberschreitung abgelaufen. Wenn vier Argumente null sind: Es gibt keinen Rückgabewert. Dies ist kein ID-Artikel.

<a name="uo-drag-verhalten"></a>
### Verhalten

- Für die Spielübertragung ist die bevorzugte Form id[,amount[,timeout]] gefolgt von DropItem oder einem einzelnen MoveItem.
- Das Formular fromX/fromY/toX/toY verwendet Windows-Mausereignisse: Bewegen, Drücken, Bewegen, Loslassen. Es gibt keine Serverbestätigung und hängt vom tatsächlichen Inhalt/Fokus des Fensters ab.
- Ein besetzter Cursor ist nicht gleichbedeutend mit einer erfolgreichen Übertragung zum Ziel. Erfassung und Freigabe sind separate Aktionen.

<a name="uo-drag-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-drag-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Drag("lasttarget");
UO.Print("Drag: " + Convert.ToString(result));
```

<a name="uo-drag-1-nehmen-sie-den-gesamten-stapel-und-stecken-sie-ihn-in-ihren-rucksack--direktes-skript"></a>
#### 1. Nehmen Sie den gesamten Stapel und stecken Sie ihn in Ihren Rucksack – direktes Skript

**Parameter und Ablauf:**

- Beute – serial bis AddObject. amount=0 bedeutet den gesamten Stapel; -1/-1 legt den automatischen Platz im Gump fest.
- DropItem beendet die Erfassung derselben Laufzeit. Eins bedeutet, dass die Anfrage gesendet wurde, nicht die Bestätigung des Servers.

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-drag-2-mit-begrenzter-wartezeit-am-stack-teilnehmen--skriptfunktion"></a>
#### 2. Mit begrenzter Wartezeit am Stack teilnehmen – Skriptfunktion

**Parameter und Ablauf:**

- Menge=10 — bis zu zehn Einheiten eines Stapels; Timeout=500 ms.
- 44/55 – Koordinaten im Rucksack, nicht auf der Karte. Wenn der Gegenstand nicht genommen werden kann, wird DropItem nicht aufgerufen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-drag-3-überprüfen-sie-die-beschäftigten-hände-bevor-sie-greifen--skriptunterricht"></a>
#### 3. Überprüfen Sie die beschäftigten Hände, bevor Sie greifen – Skriptunterricht

**Parameter und Ablauf:**

- Ein Drag-Argument bedeutet den gesamten Stapel und Timeout=0.
- Picking prüft den freigegebenen Cursor des Clients. Führen Sie nicht zwei unabhängige Migrationen gleichzeitig durch.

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
        if (Truth(UO.Picking() == 0))
        {
            if (Truth(UO.Drag("loot")))
            {
                var dropped = UO.DropItem("backpack", -1, -1, 0);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-drag-4-vier-mauskoordinaten--direktes-skript"></a>
#### 4. Vier Mauskoordinaten – direktes Skript

**Parameter und Ablauf:**

- Dies sind die Fensterpixel: Start (100,120), Ende (260,180). Es gibt keinen serial, Betrag oder Timeout.
- Nur verwenden, wenn sich die gewünschten Elemente an diesen Stellen befinden; Bei Objekten ist die Adressierung über serial zuverlässiger.

```csharp
UO.Drag(100, 120, 260, 180);
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-drag-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-drag-uodragid--uodragany"></a>
#### `UO.Drag(id)` — `UO.Drag(Any)`

**Parameter:** `id` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](DE-Runtime-Helpers-0#helper-0022a330bcac4c5c).
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](DE-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, InjectionValue.Zero, InjectionValue.Zero)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id) => Drag(id, InjectionValue.Zero, InjectionValue.Zero);
```

<a name="uo-drag-uodragid-amount--uodraganyany"></a>
#### `UO.Drag(id, amount)` — `UO.Drag(Any,Any)`

**Parameter:** `id` (Any), `amount` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](DE-Runtime-Helpers-5#helper-550a8aec63d29d04).
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](DE-Runtime-Helpers-F#helper-f319dd5066d7e4f9): `Drag(id, amount, InjectionValue.Zero)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount) => Drag(id, amount, InjectionValue.Zero);
```

<a name="uo-drag-uodragid-amount-timeout--uodraganyanyany"></a>
#### `UO.Drag(id, amount, timeout)` — `UO.Drag(Any,Any,Any)`

**Parameter:** `id` (Any), `amount` (Any), `timeout` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](DE-Runtime-Helpers-F#helper-f319dd5066d7e4f9).
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(amount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](DE-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(serial, requestedAmount)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Picking`](DE-Runtime-Helpers-A#helper-a3ba5525b22895dd): `bridge.Picking()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](DE-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(10)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Drag(InjectionValue id, InjectionValue amount, InjectionValue timeout)

        {

            int serial = GetObject(id);

            if (serial == 0)

                return 0;

            int requestedAmount = NumberConversions.ToInt(amount);

            int timeoutMs = Math.Max(0, NumberConversions.ToInt(timeout));

            int result = bridge.DragItem(serial, requestedAmount);

            if (result == 0 || timeoutMs <= 0)

                return result;



            DateTime deadline = DateTime.UtcNow.AddMilliseconds(timeoutMs);

            do

            {

                if (bridge.Picking() != 0)

                    return 1;

                if (DateTime.UtcNow >= deadline)

                    break;

                bridge.Wait(10);

            }

            while (true);



            SystemMessage($"UO.Drag: item pickup was not observable within {timeoutMs} ms.");

            return 0;

        }
```

<a name="uo-drag-uodragfromx-fromy-tox-toy--uodragintegerintegerintegerinteger"></a>
#### `UO.Drag(fromX, fromY, toX, toY)` — `UO.Drag(Integer,Integer,Integer,Integer)`

**Parameter:** `fromX` (Integer), `fromY` (Integer), `toX` (Integer), `toY` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Drag`](DE-Runtime-Helpers-1#helper-17fa6cdb215a19e2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Drag`](DE-Runtime-Helpers-A#helper-ae6f7f3f0ae62883): `bridge.Drag(fromX, fromY, toX, toY)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Drag(int fromX, int fromY, int toX, int toY) => bridge.Drag(fromX, fromY, toX, toY);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dragitem"></a>
## UO.DragItem

[Українська](UO-Topic-items#uo-dragitem) · [Русский](RU-UO-Topic-items#uo-dragitem) · [English](EN-UO-Topic-items#uo-dragitem) · [Deutsch](DE-UO-Topic-items#uo-dragitem) · [Français](FR-UO-Topic-items#uo-dragitem) · [Italiano](IT-UO-Topic-items#uo-dragitem) · [Español](ES-UO-Topic-items#uo-dragitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-dragitem) · [日本語](JA-UO-Topic-items#uo-dragitem) · [한국어](KO-UO-Topic-items#uo-dragitem)

<a name="uo-dragitem-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.DragItem(object? objID, object? count);
```

Nimmt einen bestimmten Gegenstand auf und merkt sich ihn für DropItem dieser Laufzeit.

<a name="uo-dragitem-parameter"></a>
### Parameter

- `objID` – Seriennummer eines bestimmten Elements/Zeichens: Zahl, Hexadezimal-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Das ist nicht type. Das Objekt muss geladen sein; Überprüfen Sie vor der Aktion Exists.
- `count` – Anzahl der Einheiten in einem Stapel. 0 oder ein negativer Wert bedeutet den gesamten Stapel; Das Positive wird durch die verfügbare Menge begrenzt. Es ist NICHT die Anzahl der Stapel, die MassMove begrenzt.

<a name="uo-dragitem-rückgabewert"></a>
### Rückgabewert

int 1 – der Kunde hat den Anstieg akzeptiert; 0 – Artikel nicht gefunden oder PickUp abgelehnt. Kompatibilitätsmetadaten object? bedeutet nicht, dass es sich um einen beliebigen Ergebnistyp handelt. Das ist nicht serial.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-dragitem-verhalten"></a>
### Verhalten

- Beide Argumente sind erforderlich. Es gibt kein eingebautes Warten auf Bestätigung; Die Form Drag(id,amount,timeout) fügt eine Wartezeit für das lokale Picking hinzu.
- Führen Sie nach einer erfolgreichen Erfassung die Aktion DropItem aus. Ein manuell mit der Maus aufgenommenes Element setzt nicht den DragItem-Speicher dieser Laufzeit.

<a name="uo-dragitem-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-dragitem-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.DragItem("lasttarget", 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dragitem-1-erhöhen-sie-den-gesamten-stapel--direktes-skript"></a>
#### 1. Erhöhen Sie den gesamten Stapel – direktes Skript

**Parameter und Ablauf:**

- ObjID=Loot über AddObject, Count=0 ist der gesamte Stapel.
- Das zweite Team lässt den gleichen aufgenommenen Gegenstand fallen.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dragitem-2-fünf-einheiten-erhöhen--skriptfunktion"></a>
#### 2. Fünf Einheiten erhöhen – Skriptfunktion

**Parameter und Ablauf:**

- Ersetzen Sie ObjID durch Ihr serial. Count=5 bezieht sich auf Einheiten desselben Stapels.
- Der Standort 44/55 befindet sich im Rucksack-Gummi.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.DragItem(0x40001234, 5)))
    {
        var ok = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dragitem-3-fehlgeschlagene-erfassung-anzeigen--skriptklasse"></a>
#### 3. Fehlgeschlagene Erfassung anzeigen – Skriptklasse

**Parameter und Ablauf:**

- picked — int 1/0.
- Rufen Sie DropItem nicht nach einer fehlgeschlagenen Erfassung auf: Der Cursor gehört möglicherweise zu einer anderen Aktivität.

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
        var picked = UO.DragItem("loot", 0);
        if (Truth(picked == 0))
        {
            UO.Print("Item was not picked up");
        }
        else
        {
            var ok = UO.DropItem("backpack", -1, -1, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dragitem-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-dragitem-uodragitemobjid-count--uodragitemanyany"></a>
#### `UO.DragItem(objID, count)` — `UO.DragItem(Any,Any)`

**Parameter:** `objID` (Any), `count` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-302da9162eb9d8ad).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DragItem`](DE-Runtime-Helpers-A#helper-a70cca2f6104a730): `bridge.DragItem(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dragitem": return new InjectionValue(bridge.DragItem(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-drop"></a>
## UO.Drop

[Українська](UO-Topic-items#uo-drop) · [Русский](RU-UO-Topic-items#uo-drop) · [English](EN-UO-Topic-items#uo-drop) · [Deutsch](DE-UO-Topic-items#uo-drop) · [Français](FR-UO-Topic-items#uo-drop) · [Italiano](IT-UO-Topic-items#uo-drop) · [Español](ES-UO-Topic-items#uo-drop) · [繁體中文](ZH-TW-UO-Topic-items#uo-drop) · [日本語](JA-UO-Topic-items#uo-drop) · [한국어](KO-UO-Topic-items#uo-drop)

<a name="uo-drop-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Drop(object? @object);
int UO.Drop(object? @object, object? count);
int UO.Drop(object? @object, object? count, object? destination);
dynamic UO.Drop(object? objID, object? count, object? x, object? y, object? z);
```

Führt eine vollständige Übertragung des angegebenen Gegenstands durch, standardmäßig auf den Boden unter dem Charakter.

<a name="uo-drop-parameter"></a>
### Parameter

- `object` – Seriennummer eines bestimmten Elements/Zeichens: Zahl, Hexadezimal-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Das ist nicht type. Das Objekt muss geladen sein; Überprüfen Sie vor der Aktion Exists.
- `objID` – Seriennummer eines bestimmten Elements/Zeichens: Zahl, Hexadezimal-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Das ist nicht type. Das Objekt muss geladen sein; Überprüfen Sie vor der Aktion Exists.
- `count` – Anzahl der Einheiten in einem Stapel. 0 oder ein negativer Wert bedeutet den gesamten Stapel; Das Positive wird durch die verfügbare Menge begrenzt. Es ist NICHT die Anzahl der Stapel, die MassMove begrenzt. In der Kurzform ohne Zählung lautet es 0.
- `destination` – Nur in der Form mit drei Argumenten: Seriennummer des Containers oder Setname AddObject; backpack/self/my wähle einen Rucksack, receiving/catchbag - SetCatchBag, und ohne einen Rucksack. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sind gültig, wenn sie in den richtigen Container aufgelöst werden. ground oder 0 wählt explizit Land aus; -1 – der gleiche Rucksackwähler. Ein unbekannter oder nicht angegebener Name verursacht einen Fehler, bevor das Element erfasst wird. Ohne Zielargument wird der Rucksack verwendet.
- `x` – Nur in Form mit fünf Argumenten: Welt-X-Ziel auf der Erde.
- `y` – Welt Y für die Form mit fünf Argumenten.
- `z` – Welthöhe für die Form mit fünf Argumenten.

<a name="uo-drop-rückgabewert"></a>
### Rückgabewert

int 1 – vollständige Übertragungsanforderung vom Kunden akzeptiert; 0 – fehlgeschlagen. Das mit fünf Argumenten kompatible Formular hat die Metadaten object?, gibt aber tatsächlich auch int 1/0 zurück. Dies ist kein Zurücksetzen des zuvor genommenen DragItem: Verwenden Sie dafür DropItem.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-drop-verhalten"></a>
### Verhalten

- Formulare mit den Argumenten 1, 2, 3 und 5 werden registriert. Es gibt kein Formular mit vier Argumenten.
- Drop(item) überträgt den gesamten Stapel auf den Boden darunter; Drop(item,count) gibt Einheiten an; Drop(item,count,destination) ermöglicht den Container.
- Drop(item,count,X,Y,Z) bedeutet immer Land. Für einen Container mit Gump-Koordinaten verwenden Sie MoveItem.
- Es gelten Hebe-, DropCheckCoord- und Server-Check-Einschränkungen. Das Team wartet nicht auf eine gesonderte Lieferbestätigung.

<a name="uo-drop-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-drop-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Drop("lasttarget");
UO.Print("Drop: " + Convert.ToString(result));
```

<a name="uo-drop-1-der-ganze-stapel-liegt-unter-ihren-füßen--ein-direktes-drehbuch"></a>
#### 1. Der ganze Stapel liegt unter Ihren Füßen – ein direktes Drehbuch

**Parameter und Ablauf:**

- object=loot über AddObject, count=0 standardmäßig.
- Ziel – der aktuelle Punkt des Charakters auf dem Boden.

```csharp
var ok = UO.Drop("loot");
```

<a name="uo-drop-2-fünf-einheiten-in-einem-rucksack--skriptfunktion"></a>
#### 2. Fünf Einheiten in einem Rucksack – Skriptfunktion

**Parameter und Ablauf:**

- count=5 Einheiten eines Stapels; Ziel=backpack.
- Das dritte Argument hier ist ein Container, nicht X.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

<a name="uo-drop-3-expliziter-punkt-am-boden--szenarioklasse"></a>
#### 3. Expliziter Punkt am Boden – Szenarioklasse

**Parameter und Ablauf:**

- Ersetzen Sie ObjID durch Ihr serial; Count=0 gesamter Stapel; X/Y/Z=1445/1690/0.
- Für dieses Formular ist der dritte Wert X. Vorläufiges Drag ist nicht erforderlich.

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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-drop-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-drop-uodropobject--uodropany"></a>
#### `UO.Drop(object)` — `UO.Drop(Any)`

**Parameter:** `object` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](DE-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="uo-drop-uodropobject-count--uodropanyany"></a>
#### `UO.Drop(object, count)` — `UO.Drop(Any,Any)`

**Parameter:** `object` (Any), `count` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](DE-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="uo-drop-uodropobject-count-destination--uodropanyanyany"></a>
#### `UO.Drop(object, count, destination)` — `UO.Drop(Any,Any,Any)`

**Parameter:** `object` (Any), `count` (Any), `destination` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-A#helper-a6261e0cd4f823c2).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](DE-Runtime-Helpers-8#helper-8a3ec2864d6ecb61): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground"))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "drop":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, arguments.Length > 2 ? arguments[2] : new InjectionValue("ground")));

                    return InjectionValue.False;
```

<a name="uo-drop-uodropobjid-count-x-y-z--uodropanyanyanyanyany"></a>
#### `UO.Drop(objID, count, x, y, z)` — `UO.Drop(Any,Any,Any,Any,Any)`

**Parameter:** `objID` (Any), `count` (Any), `x` (Any), `y` (Any), `z` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-ab2cb9723154b58e).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItemChecked`](DE-Runtime-Helpers-6#helper-657b552e86f9f9cf): `MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "drop": return new InjectionValue(MoveItemChecked(Arg(0), Arg(1), 0, Arg(2), Arg(3), Arg(4)) ? 1 : 0);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dropcheckcoord"></a>
## UO.DropCheckCoord

[Українська](UO-Topic-items#uo-dropcheckcoord) · [Русский](RU-UO-Topic-items#uo-dropcheckcoord) · [English](EN-UO-Topic-items#uo-dropcheckcoord) · [Deutsch](DE-UO-Topic-items#uo-dropcheckcoord) · [Français](FR-UO-Topic-items#uo-dropcheckcoord) · [Italiano](IT-UO-Topic-items#uo-dropcheckcoord) · [Español](ES-UO-Topic-items#uo-dropcheckcoord) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropcheckcoord) · [日本語](JA-UO-Topic-items#uo-dropcheckcoord) · [한국어](KO-UO-Topic-items#uo-dropcheckcoord)

<a name="uo-dropcheckcoord-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.DropCheckCoord();
dynamic UO.DropCheckCoord(object? value);
```

Liest oder ändert die Koordinatenbereichsprüfung, wenn Gegenstände auf den Boden fallen gelassen werden.

<a name="uo-dropcheckcoord-parameter"></a>
### Parameter

- `value` – Optionaler Wert: 0 deaktiviert, int ungleich Null aktiviert. Ohne Argument wird der Zustand nur gelesen.

<a name="uo-dropcheckcoord-rückgabewert"></a>
### Rückgabewert

int 0/1 — aktueller Zustand nach möglicher Aufzeichnung; beide Formen geben eine Zahl zurück.

<a name="uo-dropcheckcoord-verhalten"></a>
### Verhalten

- Wenn MoveItemChecked einem Boden zugewiesen ist und die Flagge aktiviert ist, wird der Tschebyscheff-X/Y-Abstand zurückgewiesen, der größer als 2 Zellen vom Charakter ist. Bei der Prüfung werden die Koordinaten nicht geändert und die Serverberechtigung zur Übertragung wird nicht überprüft. Containerzuweisungen sind nicht auf dieses Flag beschränkt.

<a name="uo-dropcheckcoord-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-dropcheckcoord-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.DropCheckCoord();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dropcheckcoord-1-leseflag--direktes-skript"></a>
#### 1. Leseflag – direktes Skript

**Parameter und Ablauf:**

- Read gibt die aktuelle normalisierte Einstellung zurück.

```csharp
var enabled = UO.DropCheckCoord();
UO.Print(Convert.ToString(enabled));
```

<a name="uo-dropcheckcoord-2-bereichsschutz-aktivieren--skriptfunktion"></a>
#### 2. Bereichsschutz aktivieren – Skriptfunktion

**Parameter und Ablauf:**

- Bodentransfers über MoveItemChecked sind jetzt auf zwei Felder beschränkt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enabled = UO.DropCheckCoord(1);
    UO.Print(Convert.ToString(enabled));
    return null;
}
```

<a name="uo-dropcheckcoord-3-wiederherstellungseinstellung--skriptklasse"></a>
#### 3. Wiederherstellungseinstellung – Skriptklasse

**Parameter und Ablauf:**

- Der ursprüngliche Wert wird gespeichert und explizit wiederhergestellt.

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
        var old = UO.DropCheckCoord();
        var temporary = UO.DropCheckCoord(0);
        var restored = UO.DropCheckCoord(old);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dropcheckcoord-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-dropcheckcoord-uodropcheckcoord--uodropcheckcoord"></a>
#### `UO.DropCheckCoord()` — `UO.DropCheckCoord()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#helper-960c8b7162dd468f).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<a name="uo-dropcheckcoord-uodropcheckcoordvalue--uodropcheckcoordany"></a>
#### `UO.DropCheckCoord(value)` — `UO.DropCheckCoord(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#helper-960c8b7162dd468f).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dropcheckcoord":

                    if (arguments.Length > 0) state.DropCheckCoord = Arg(0) != 0 ? 1 : 0;

                    return new InjectionValue(state.DropCheckCoord);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dropdelay"></a>
## UO.DropDelay

[Українська](UO-Topic-items#uo-dropdelay) · [Русский](RU-UO-Topic-items#uo-dropdelay) · [English](EN-UO-Topic-items#uo-dropdelay) · [Deutsch](DE-UO-Topic-items#uo-dropdelay) · [Français](FR-UO-Topic-items#uo-dropdelay) · [Italiano](IT-UO-Topic-items#uo-dropdelay) · [Español](ES-UO-Topic-items#uo-dropdelay) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropdelay) · [日本語](JA-UO-Topic-items#uo-dropdelay) · [한국어](KO-UO-Topic-items#uo-dropdelay)

<a name="uo-dropdelay-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.DropDelay();
dynamic UO.DropDelay(object? value);
```

Liest oder ändert die GrabDelay-Laufzeitverzögerung, die von Elementübertragungen verwendet wird.

<a name="uo-dropdelay-parameter"></a>
### Parameter

- `value` – Optionale Verzögerung in Millisekunden; Brückengrenzen auf 50..10000.

<a name="uo-dropdelay-rückgabewert"></a>
### Rückgabewert

Ohne int-Argument mit aktuellem GrabDelay. Das Eingabeformular gibt null zurück, obwohl die Metadaten beider Formulare „object?“ enthalten.

<a name="uo-dropdelay-verhalten"></a>
### Verhalten

- SetDropDelay und GetDropDelay verwenden State. GrabDelay. Die Einstellung gibt die Client-Verzögerung von Übertragungen an und nicht die Bestätigung ihres Abschlusses durch den Server.

<a name="uo-dropdelay-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-dropdelay-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.DropDelay();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dropdelay-1-leseverzögerung--direktes-skript"></a>
#### 1. Leseverzögerung – direktes Skript

**Parameter und Ablauf:**

- Read gibt Millisekunden zurück.

```csharp
var ms = UO.DropDelay();
UO.Print(Convert.ToString(ms));
```

<a name="uo-dropdelay-2-verzögerung-einstellen--skriptfunktion"></a>
#### 2. Verzögerung einstellen – Skriptfunktion

**Parameter und Ablauf:**

- Der Eintrag setzt 250 ms.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.DropDelay(250);
    return null;
}
```

<a name="uo-dropdelay-3-border-bottom--skriptklasse"></a>
#### 3. Border Bottom – Skriptklasse

**Parameter und Ablauf:**

- Der Nullwert ist auf 50 ms begrenzt und wird danach auf den vorherigen Wert zurückgesetzt.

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
        var previous = UO.DropDelay();
        UO.DropDelay(0);
        UO.Print(Convert.ToString(UO.DropDelay()));
        UO.DropDelay(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dropdelay-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-dropdelay-uodropdelay--uodropdelay"></a>
#### `UO.DropDelay()` — `UO.DropDelay()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-D#helper-df1c1690ada1d527).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](DE-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](DE-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<a name="uo-dropdelay-uodropdelayvalue--uodropdelayany"></a>
#### `UO.DropDelay(value)` — `UO.DropDelay(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-D#helper-df1c1690ada1d527).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetDropDelay`](DE-Runtime-Helpers-A#helper-accff4580fc00941): `bridge.SetDropDelay(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetDropDelay`](DE-Runtime-Helpers-6#helper-6cb9ba66923a2017): `bridge.GetDropDelay()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dropdelay":

                    if (arguments.Length > 0) { bridge.SetDropDelay(Arg(0)); return InjectionValue.Unit; }

                    return new InjectionValue(bridge.GetDropDelay());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-drophere"></a>
## UO.DropHere

[Українська](UO-Topic-items#uo-drophere) · [Русский](RU-UO-Topic-items#uo-drophere) · [English](EN-UO-Topic-items#uo-drophere) · [Deutsch](DE-UO-Topic-items#uo-drophere) · [Français](FR-UO-Topic-items#uo-drophere) · [Italiano](IT-UO-Topic-items#uo-drophere) · [Español](ES-UO-Topic-items#uo-drophere) · [繁體中文](ZH-TW-UO-Topic-items#uo-drophere) · [日本語](JA-UO-Topic-items#uo-drophere) · [한국어](KO-UO-Topic-items#uo-drophere)

<a name="uo-drophere-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.DropHere(object? @object);
```

Überträgt den gesamten angegebenen Gegenstand/Stapel am aktuellen Punkt des Charakters auf den Boden.

<a name="uo-drophere-parameter"></a>
### Parameter

- `object` – Seriennummer eines bestimmten Elements/Zeichens: Zahl, Hexadezimal-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Das ist nicht type. Das Objekt muss geladen sein; Überprüfen Sie vor der Aktion Exists.

<a name="uo-drophere-rückgabewert"></a>
### Rückgabewert

int 1 – die Übertragungsanfrage wurde vom Kunden angenommen; 0 – nicht abgeschlossen. Dies ist keine serial oder Serverbestätigung.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-drophere-verhalten"></a>
### Verhalten

- Es wurde ein Formular mit genau einem Argument registriert. Für einen Teil des Stapels verwenden Sie Drop(item,count) oder MoveItem.
- X/Y/Z werden während des Aufrufs vom Zeichen übernommen. Es ist kein vorheriges DragItem erforderlich.

<a name="uo-drophere-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-drophere-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.DropHere(UO.LastTarget());
UO.Print("DropHere: " + Convert.ToString(result));
```

<a name="uo-drophere-1-einen-bekannten-gegenstand-werfen--direktes-skript"></a>
#### 1. Einen bekannten Gegenstand werfen – direktes Skript

**Parameter und Ablauf:**

- object - serial, durch real ersetzen.
- Der gesamte Stapel wird auf den Charakter übertragen.

```csharp
var ok = UO.DropHere(0x40001234);
```

<a name="uo-drophere-2-gespeicherten-namen-verwenden--skriptfunktion"></a>
#### 2. Gespeicherten Namen verwenden – Skriptfunktion

**Parameter und Ablauf:**

- Beute wird über AddObject angegeben.
- Exists prüft die Verfügbarkeit, nicht die Migrationsberechtigung des Servers.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("loot")))
    {
        var ok = UO.DropHere("loot");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-drophere-3-behandeln-von-clientfehlern--skriptklasse"></a>
#### 3. Behandeln von Clientfehlern – Skriptklasse

**Parameter und Ablauf:**

- ok — int 1/0.
- Um das Serverergebnis zu bestätigen, überprüfen Sie separat die Position und den Container des Artikels.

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
        var ok = UO.DropHere("loot");
        if (Truth(ok == 0))
        {
            UO.Print("Drop request was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-drophere-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-drophere-uodrophereobject--uodrophereany"></a>
#### `UO.DropHere(object)` — `UO.DropHere(Any)`

**Parameter:** `object` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-9#helper-9209528cf2afebe5).
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](DE-Runtime-Helpers-C#helper-c6ff602978ef5c0f): `MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ()))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](DE-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](DE-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetZ`](DE-Runtime-Helpers-7#helper-7c2c437d03dd3523): `GetZ()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "drophere":

                    if (arguments.Length > 0)

                        return new InjectionValue(MoveItem(arguments[0], arguments.Length > 1 ? arguments[1] : InjectionValue.Zero, new InjectionValue("ground"), new InjectionValue(GetX()), new InjectionValue(GetY()), new InjectionValue(GetZ())));

                    return InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dropitem"></a>
## UO.DropItem

[Українська](UO-Topic-items#uo-dropitem) · [Русский](RU-UO-Topic-items#uo-dropitem) · [English](EN-UO-Topic-items#uo-dropitem) · [Deutsch](DE-UO-Topic-items#uo-dropitem) · [Français](FR-UO-Topic-items#uo-dropitem) · [Italiano](IT-UO-Topic-items#uo-dropitem) · [Español](ES-UO-Topic-items#uo-dropitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-dropitem) · [日本語](JA-UO-Topic-items#uo-dropitem) · [한국어](KO-UO-Topic-items#uo-dropitem)

<a name="uo-dropitem-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.DropItem(object? moveIntoID, object? x, object? y, object? z);
```

Setzt einen zuvor erfolgreich per Drag/DragItem aufgenommenen Gegenstand in derselben Laufzeit zurück.

<a name="uo-dropitem-parameter"></a>
### Parameter

- `moveIntoID` – Serielles Ziel, backpack oder Name des Sets AddObject. Die Zahl 0 bedeutet Erde. Verwenden Sie backpack anstelle von self: Dieses Argument auf niedriger Ebene löst self in das serial eines Zeichens auf.
- `x` – Für einen Behälter – in den Gummi stellen (-1/65535 automatisch); für die Erde - Welt X.
- `y` – Für einen Behälter – in den Gummi stellen (-1/65535 automatisch); für die Erde - Welt Y.
- `z` – Höhe zurücksetzen; im Container normalerweise 0, am Boden der tatsächliche Z-Punkt.

<a name="uo-dropitem-rückgabewert"></a>
### Rückgabewert

int 1 – der Reset wurde gesendet und der Cursor ist als Dropped markiert; 0 - Es gab kein erfolgreiches DragItem, der Cursor hat sich geändert/nicht erreichbar oder die Zuweisung ist ungültig. Metadaten object? Die Kompatibilität ändert an diesem Ergebnis nichts. Es ist keine Menge oder serial.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-dropitem-verhalten"></a>
### Verhalten

- Alle vier Argumente sind erforderlich. Bei dieser Option wird der Gegenstand nicht erneut eingenommen; Drop und MoveItem führen eine vollständige Übertragung durch serial.
- Es wird überprüft, ob das von dieser Laufzeit gespeicherte Element gehalten wird. Ein von jemand anderem oder mit der Hand genommener Gegenstand darf nicht versehentlich fallen gelassen werden.
- Nach dem Senden wird der Aufnahmespeicher gelöscht. Die Einstellung GrabDelay fügt dem Skriptfluss eine Pause hinzu. Nach Rückkehr ist ein Serverausfall möglich.

<a name="uo-dropitem-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-dropitem-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.DropItem("backpack", -1, -1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-dropitem-1-automatischer-rucksackplatz--direktes-skript"></a>
#### 1. Automatischer Rucksackplatz – direktes Skript

**Parameter und Ablauf:**

- MoveIntoID=backpack, X/Y=-1, Z=0.
- Die erfolgreiche Erfassung wird vor der Freigabe überprüft.

```csharp
if (Truth(UO.DragItem("loot", 0)))
{
    var ok = UO.DropItem("backpack", -1, -1, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dropitem-2-platz-in-der-truhe--skriptfunktion"></a>
#### 2. Platz in der Truhe – Skriptfunktion

**Parameter und Ablauf:**

- Brust wird über AddObject angegeben. X=60/Y=70 – Koordinaten in seinem Gaumen.
- amount=10 bezieht sich auf Drag, DropItem hat keinen eigenen Betrag.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Drag("loot", 10)))
    {
        var ok = UO.DropItem("chest", 60, 70, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dropitem-3-auf-dem-boden-unter-dem-charakter-platzieren--szenarioklasse"></a>
#### 3. Auf dem Boden unter dem Charakter platzieren – Szenarioklasse

**Parameter und Ablauf:**

- MoveIntoID=0 wählt eindeutig Land aus.
- X/Y/Z ist der Weltpunkt, nicht die Koordinaten des Containers.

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
        var z = UO.GetZ();
        if (Truth(UO.DragItem("loot", 0)))
        {
            var ok = UO.DropItem(0, x, y, z);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dropitem-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-dropitem-uodropitemmoveintoid-x-y-z--uodropitemanyanyanyany"></a>
#### `UO.DropItem(moveIntoID, x, y, z)` — `UO.DropItem(Any,Any,Any,Any)`

**Parameter:** `moveIntoID` (Any), `x` (Any), `y` (Any), `z` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-37f9ac3837ce0734).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DropDraggedItem`](DE-Runtime-Helpers-C#helper-c21f36c9e1bc73f4): `bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dropitem": return new InjectionValue(bridge.DropDraggedItem(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-dye"></a>
## UO.Dye

[Українська](UO-Topic-items#uo-dye) · [Русский](RU-UO-Topic-items#uo-dye) · [English](EN-UO-Topic-items#uo-dye) · [Deutsch](DE-UO-Topic-items#uo-dye) · [Français](FR-UO-Topic-items#uo-dye) · [Italiano](IT-UO-Topic-items#uo-dye) · [Español](ES-UO-Topic-items#uo-dye) · [繁體中文](ZH-TW-UO-Topic-items#uo-dye) · [日本語](JA-UO-Topic-items#uo-dye) · [한국어](KO-UO-Topic-items#uo-dye)

<a name="uo-dye-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Dye(object? dyeObject);
void UO.Dye(object? dyeObject, object? target);
```

Verwendet den übertragenen Farbgegenstand; Das zweite Argument gibt das Objekt UO.Wait-target vor.

<a name="uo-dye-parameter"></a>
### Parameter

- `dyeObject` – Seriennummer des Objekts oder unterstützter Name von self/backpack/lasttarget/saved object; Numerische Zeichenfolgen und 0x-Zeichenfolgen werden zur Laufzeit aufgelöst.
- `target` – Optionales Objekt/serial nächstes Ziel. Ohne das zweite Argument wird kein neues Ziel gesetzt.

<a name="uo-dye-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-dye-verhalten"></a>
### Verhalten

- Das Formular mit zwei Argumenten ruft zuerst WaitTargetObject(Ziel) und dann UseObject(dyeObject) auf. Die Ein-Argument-Formular verwendet nur das Subjekt. Dies ist das Senden von Aktionen; Farbe, Färberecht und Gesamtmenge werden vom Server bestimmt.

<a name="uo-dye-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-dye-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Dye");
UO.Dye(UO.LastObject());
```

<a name="uo-dye-1-verwenden-sie-dye-item--direct-script"></a>
#### 1. Verwenden Sie „Dye Item – Direct Script“.

**Parameter und Ablauf:**

- Ein Aufruf mit einem Argument gibt kein Ziel an.

```csharp
var dye = UO.LastObject();
if (Truth(UO.Exists(dye)))
{
    UO.Dye(dye);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dye-2-ausgewähltes-ziel-färben--skriptfunktion"></a>
#### 2. Ausgewähltes Ziel färben – Skriptfunktion

**Parameter und Ablauf:**

- Target wird vor dem Doppelklick auf Farbstoff platziert.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var dye = UO.LastObject();
    var target = UO.LastTarget();
    if (Truth(UO.Exists(dye)) && Truth(UO.Exists(target)))
    {
        UO.Dye(dye, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dye-3-gespeicherte-namen--skriptklasse"></a>
#### 3. Gespeicherte Namen – Skriptklasse

**Parameter und Ablauf:**

- Das Beispiel verwendet die zuvor gespeicherten Namen Farbstoff und Stoff.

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
        if (Truth(UO.Exists("dye")) && Truth(UO.Exists("cloth")))
        {
            UO.Dye("dye", "cloth");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-dye-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-dye-uodyedyeobject--uodyeany"></a>
#### `UO.Dye(dyeObject)` — `UO.Dye(Any)`

**Parameter:** `dyeObject` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-2#helper-2425c091fcb37c46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](DE-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](DE-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](DE-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<a name="uo-dye-uodyedyeobject-target--uodyeanyany"></a>
#### `UO.Dye(dyeObject, target)` — `UO.Dye(Any,Any)`

**Parameter:** `dyeObject` (Any), `target` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-2#helper-2425c091fcb37c46).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](DE-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](DE-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.GetLastObject()))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](DE-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dye":

                    if (arguments.Length > 1) bridge.WaitTargetObject(Arg(1));

                    bridge.UseObject(Arg(0, bridge.GetLastObject()));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-easyobject"></a>
## UO.EasyObject

[Українська](UO-Topic-items#uo-easyobject) · [Русский](RU-UO-Topic-items#uo-easyobject) · [English](EN-UO-Topic-items#uo-easyobject) · [Deutsch](DE-UO-Topic-items#uo-easyobject) · [Français](FR-UO-Topic-items#uo-easyobject) · [Italiano](IT-UO-Topic-items#uo-easyobject) · [Español](ES-UO-Topic-items#uo-easyobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-easyobject) · [日本語](JA-UO-Topic-items#uo-easyobject) · [한국어](KO-UO-Topic-items#uo-easyobject)

<a name="uo-easyobject-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.EasyObject(object? name);
void UO.EasyObject(object? name, object? @object);
```

Speichert den Objektnamen ohne interaktive Zielabfrage.

<a name="uo-easyobject-parameter"></a>
### Parameter

- `name` – Der Name des Laufzeitobjekteintrags, der in string aufgelöst wird.
- `object` – Optional serial/Link. Ohne sie bleibt GetLastObject erhalten.

<a name="uo-easyobject-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-easyobject-verhalten"></a>
### Verhalten

- State.Objects.Set ersetzt den Namenseintrag. Das Ein-Argument-Formular verwendet das zuletzt verwendete Objekt und nicht LastTarget. Die Anwesenheit eines Objekts in der Welt wird von diesem Zweig nicht separat überprüft.

<a name="uo-easyobject-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-easyobject-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.EasyObject");
UO.EasyObject("last-used");
```

<a name="uo-easyobject-1-letztes-objekt-speichern--direktes-skript"></a>
#### 1. Letztes Objekt speichern – direktes Skript

**Parameter und Ablauf:**

- Der Name wird dem aktuellen LastObject gegeben.

```csharp
UO.EasyObject("last-used");
```

<a name="uo-easyobject-2-sparen-sie-sich-selbst--skriptfunktion"></a>
#### 2. Sparen Sie sich selbst – Skriptfunktion

**Parameter und Ablauf:**

- Die Form mit zwei Argumenten behält das übergebene serial bei.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EasyObject("me", UO.Self());
    return null;
}
```

<a name="uo-easyobject-3-temporären-eintrag-löschen--skriptklasse"></a>
#### 3. Temporären Eintrag löschen – Skriptklasse

**Parameter und Ablauf:**

- Forget löscht nur die gespeicherte Namenszuordnung.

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
        UO.EasyObject("temporary", UO.Self());
        UO.Forget("temporary");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-easyobject-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-easyobject-uoeasyobjectname--uoeasyobjectany"></a>
#### `UO.EasyObject(name)` — `UO.EasyObject(Any)`

**Parameter:** `name` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](DE-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](DE-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<a name="uo-easyobject-uoeasyobjectname-object--uoeasyobjectanyany"></a>
#### `UO.EasyObject(name, object)` — `UO.EasyObject(Any,Any)`

**Parameter:** `name` (Any), `object` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-D#helper-dd4b65ede3d144f8).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Set`](DE-Runtime-Helpers-7#helper-7a1287893d4f497e): `state.Objects.Set(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](DE-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "easyobject":

                    if (arguments.Length > 1) state.Objects.Set(Text(0), Arg(1));

                    else if (arguments.Length > 0) state.Objects.Set(Text(0), bridge.GetLastObject());

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-emptycontainer"></a>
## UO.EmptyContainer

[Українська](UO-Topic-items#uo-emptycontainer) · [Русский](RU-UO-Topic-items#uo-emptycontainer) · [English](EN-UO-Topic-items#uo-emptycontainer) · [Deutsch](DE-UO-Topic-items#uo-emptycontainer) · [Français](FR-UO-Topic-items#uo-emptycontainer) · [Italiano](IT-UO-Topic-items#uo-emptycontainer) · [Español](ES-UO-Topic-items#uo-emptycontainer) · [繁體中文](ZH-TW-UO-Topic-items#uo-emptycontainer) · [日本語](JA-UO-Topic-items#uo-emptycontainer) · [한국어](KO-UO-Topic-items#uo-emptycontainer)

<a name="uo-emptycontainer-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.EmptyContainer(object? delay);
int UO.EmptyContainer(object? delay, object? source);
int UO.EmptyContainer(object? delay, object? source, object? destination);
```

Überträgt den gesamten direkten Inhalt einer Truhe, Tasche oder Leiche in den angegebenen Behälter. Der erste Parameter ist immer die Verzögerung in Millisekunden. Wenn keine Quelle angegeben ist, wird ein lokaler Bereich angezeigt: Wählen Sie den Quellcontainer aus. Das Standardziel ist der Rucksack des aktuellen Charakters.

<a name="uo-emptycontainer-parameter"></a>
### Parameter

- `delay` – Erster erforderlicher Parameter: Verzögerung zwischen Übertragungen, in Millisekunden. Zum Beispiel 350 - 0,35 Sekunden. Es werden ganzzahlige Werte verwendet; negative werden auf 0 reduziert. GrabDelay wird dieser Verzögerung nicht separat hinzugefügt. Die letzte Pause wird gespeichert, damit die nächste Zeile die letzte Anfrage nicht überholt.
- `source` – Zweiter optionaler Parameter: serial des Quellcontainers, eine numerische/hexadezimale Zeichenfolge oder ein gespeicherter Objektname. lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my werden unterstützt. Wenn der Parameter fehlt oder gleich 0 ist, erscheint ein Fadenkreuz. Wählen Sie einen Containergegenstand oder eine Leiche aus; Esc bricht die Aktion ab.
- `destination` – Der dritte optionale Parameter ist serial oder der gespeicherte Name des Zielcontainers. backpack/self/my wähle den Rucksack des Charakters aus. receiving/catchbag wählen Sie den installierten SetCatchBag Container (oder Rucksack, falls nicht installiert) aus. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sind gültig, wenn sie in einen zugänglichen Container aufgelöst werden. Ein unbekannter oder nicht festgelegter Alias ​​führt zu einem Fehler. Wenn der Parameter nicht angegeben ist, wird der Rucksack verwendet. Die Containereinstellung receiving ändert diese Auswahl nicht. Das Ziel muss vorhanden sein und sich von der Quelle unterscheiden. Ground/0 ist hier kein gültiger Zielcontainer.

<a name="uo-emptycontainer-rückgabewert"></a>
### Rückgabewert

int: 1 wenn die Quelle nicht leer war und für jedes ausgewählte direkte Element eine Übertragungsanforderung gesendet werden konnte; 0 wenn die Quelle leer ist, der Bereich abgebrochen ist, das Ziel falsch ist, das Download-Timeout oder ein teilweiser/vollständiger Sendefehler vorliegt. Dies ist das Ergebnis von Client-Anfragen und keine Garantie für eine vom Server bestätigte Entleerung.

<a name="uo-emptycontainer-verhalten"></a>
### Verhalten

- Genaue Formen: EmptyContainer(Verzögerung), EmptyContainer(Verzögerung, Quelle), EmptyContainer(Verzögerung, Quelle, Ziel). Im Spielchat mit dem Standardpräfix: ,emptycontainer 350; aus dem Skript: UO.EmptyContainer(350).
- Beim Zielen wartet der Befehl auf Auswahl, Abbruch oder Notstopp. Der Client aktualisiert weiterhin das Image und das Netzwerk. Esc sendet keine Überträge, verwendet nicht das alte Objekt und gibt 0 zurück. Wenn diese Auswahl durch eine andere Sehenswürdigkeit ersetzt wird, wird die Aktion ebenfalls abgebrochen.
- Wenn der Inhalt noch nicht heruntergeladen wurde, öffnet der Client die Quelle und wartet bis 3000 ms auf die Antwort des Servers. Inhalte, die dem Client verborgen bleiben, können nicht ohne Einholung der Serverdaten übertragen werden. Eine unzugängliche/zu weit entfernte Truhe oder ein Serververbot führt eher zu einem Fehler als zur Auswahl eines anderen Containers.
- Nach Erhalt der Daten wird eine Liste der direkten Artikel erstellt. Jeder Stapel wird vollständig migriert, mit jeweils einer Erfassungs- und Rücksetzanforderung. Die beiliegende Tasche wird komplett getragen; Der Inhalt wird nicht separat durchsucht. Später hinzugefügte neue Elemente werden nicht in die aktuelle Liste aufgenommen.
- Vor jeder Anfrage wird erneut überprüft, ob sich der Artikel noch im Originalbehälter befindet. Sie können einen Container nicht in sich selbst oder in seinem eigenen untergeordneten Element verschachteln. Wenn der Cursor von einem anderen Element belegt ist, wird er durch den Befehl nicht in Ihrem Namen zurückgesetzt.
- Ein fehlender Zielbehälter wird nicht durch einen Rucksack ersetzt. Ein Ergebnis von 1 bedeutet nicht, dass der Server alle Aktionen akzeptiert hat: Überprüfen Sie ggf. den Inhalt nach der Aktualisierung des Servers. Ein Notstopp unterbricht das Warten; Bereits gesendete Aktionen werden nicht zurückgesetzt.
- Ein unbekannter gespeicherter Name oder ein ungültiges Argumentformat führt zu einem API-Fehler und nicht zu einer 0-Rückgabe. Unterscheiden Sie dies von einem gültigen serial fehlenden Objekt: Dafür gibt die Operation 0 zurück.

<a name="uo-emptycontainer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-emptycontainer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.EmptyContainer(350);
UO.Print("EmptyContainer: " + Convert.ToString(result));
```

<a name="uo-emptycontainer-1-wählen-sie-eine-truhe-oder-leiche-mit-einem-visier-aus-und-übertragen-sie-sie-in-den-rucksack--direktes-skript"></a>
#### 1. Wählen Sie eine Truhe oder Leiche mit einem Visier aus und übertragen Sie sie in den Rucksack – direktes Skript

**Parameter und Ablauf:**

- Der einzige Parameter „delay=350“ gibt das Intervall 350 ms an. Die Quelle fehlt, daher erscheint das Fadenkreuz.
- Auch das Ziel fehlt: Der Inhalt wandert in den Rucksack des Charakters. Wählen Sie den Behälter/die Leiche selbst, nicht nur einen Gegenstand darin.
- gesendet empfängt 1 oder 0. Die Bedeutung von 0 vereint Aufhebung, Leere und Scheitern; Weitere Informationen finden Sie auch im Magazin.

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-emptycontainer-2-von-einer-berühmten-truhe-bis-zu-einem-rucksack-ohne-zielfernrohr--skriptfunktion"></a>
#### 2. Von einer berühmten Truhe bis zu einem Rucksack ohne Zielfernrohr – Skriptfunktion

**Parameter und Ablauf:**

- Verzögerung=350; Quelle ist das tatsächliche serial der Brust, ersetzen Sie das ungefähre ID durch Ihr eigenes. Der Anblick erscheint nicht.
- Der dritte Parameter ist nicht angegeben, daher ist „destination=backpack“. Im Übertrag sind alle Arten von Direktartikeln und Vollstapeln enthalten.
- Print zeigt das Übermittlungsergebnis des Clients an, nicht die Anzahl der Elemente oder die Bestätigung des Servers.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

<a name="uo-emptycontainer-3-zwischen-zwei-ausgewählten-containern--skriptklasse"></a>
#### 3. Zwischen zwei ausgewählten Containern – Skriptklasse

**Parameter und Ablauf:**

- AddObject mit einem Parameter fordert Sie auf, ein Objekt auszuwählen und speichert seinen Namen. Die beiden Auswahlen werden nacheinander durchgeführt.
- U EmptyContainer delay=350; source=source_bag; ziel=destination_bag. Der dritte Parameter gibt eine bestimmte Tasche anstelle eines Rucksacks an.
- Die Namen müssen sich auf verschiedene Container beziehen. Das gestrichene AddObject entfernt die bisherige Bedeutung seines Namens, sodass die alte Tasche nicht versehentlich verwendet wird.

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
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

<a name="uo-emptycontainer-4-vom-zuletzt-geöffneten-container-bis-zu-einer-bestimmten-truhe--direktes-skript"></a>
#### 4. Vom zuletzt geöffneten Container bis zu einer bestimmten Truhe – direktes Skript

**Parameter und Ablauf:**

- Verzögerung=500 – Halbsekundenintervall. source=lastcontainer – der letzte vom Server in diesem Client geöffnete Container.
- Ziel – explizites ID Ihrer Brust; Beispiel ersetzen. lastcontainer und lastobject haben unterschiedliche Bedeutungen: der zuletzt geöffnete Container und das zuletzt verwendete Objekt.
- Bevor Sie beginnen, stellen Sie sicher, dass die zuletzt geöffnete Quelle diejenige war, die Sie benötigen. Der Carry öffnet seine verschachtelten Taschen nicht rekursiv.

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

<a name="uo-emptycontainer-5-wählen-sie-eine-quelle-anhand-der-sicht-aus-geben-sie-das-ziel-im-voraus-an--skriptfunktion"></a>
#### 5. Wählen Sie eine Quelle anhand der Sicht aus, geben Sie das Ziel im Voraus an – Skriptfunktion

**Parameter und Ablauf:**

- Verzögerung=350; source=0 ruft gezielt den Bereich auf, behält aber die Möglichkeit, einen dritten Parameter zu übergeben.
- „destination=storage“ verweist auf eine zuvor gespeicherte Truhe. Sobald Sie eine Quelle auswählen, werden die Inhalte dorthin übertragen.
- Esc gibt „send=0“ ohne Umbruch zurück. Wenn der Speicher unbekannt ist oder nicht vorhanden ist, wird nicht automatisch ein anderer Container ausgewählt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-emptycontainer-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-emptycontainer-uoemptycontainerdelay--uoemptycontainerany"></a>
#### `UO.EmptyContainer(delay)` — `UO.EmptyContainer(Any)`

**Parameter:** `delay` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](DE-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="uo-emptycontainer-uoemptycontainerdelay-source--uoemptycontaineranyany"></a>
#### `UO.EmptyContainer(delay, source)` — `UO.EmptyContainer(Any,Any)`

**Parameter:** `delay` (Any), `source` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](DE-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="uo-emptycontainer-uoemptycontainerdelay-source-destination--uoemptycontaineranyanyany"></a>
#### `UO.EmptyContainer(delay, source, destination)` — `UO.EmptyContainer(Any,Any,Any)`

**Parameter:** `delay` (Any), `source` (Any), `destination` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](DE-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-exists"></a>
## UO.Exists

[Українська](UO-Topic-items#uo-exists) · [Русский](RU-UO-Topic-items#uo-exists) · [English](EN-UO-Topic-items#uo-exists) · [Deutsch](DE-UO-Topic-items#uo-exists) · [Français](FR-UO-Topic-items#uo-exists) · [Italiano](IT-UO-Topic-items#uo-exists) · [Español](ES-UO-Topic-items#uo-exists) · [繁體中文](ZH-TW-UO-Topic-items#uo-exists) · [日本語](JA-UO-Topic-items#uo-exists) · [한국어](KO-UO-Topic-items#uo-exists)

<a name="uo-exists-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Exists(object? id);
```

Überprüft das Vorhandensein eines nicht gelöschten Objekts in der lokalen Welt des Clients.

<a name="uo-exists-parameter"></a>
### Parameter

- `id` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel.

<a name="uo-exists-rückgabewert"></a>
### Rückgabewert

int 1 - serial löst sich jetzt in geladenes Element oder mobile auf. int 0 – Das Objekt ist dem Client unbekannt, gelöscht oder der Alias ​​ist nicht festgelegt. Dies ist keine Serverantwort über die Existenz eines Objekts: Ein Element außerhalb des sichtbaren Bereichs kann auf dem Server vorhanden sein und hier 0 geben.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-exists-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

<a name="uo-exists-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-exists-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Exists("backpack");
UO.Print("Exists: " + Convert.ToString(result));
```

<a name="uo-exists-1-überprüfen-sie-ob-ein-rucksack-verfügbar-ist--direktes-skript"></a>
#### 1. Überprüfen Sie, ob ein Rucksack verfügbar ist – direktes Skript

**Parameter und Ablauf:**

- Argument backpack ist ein Alias ​​serial des Rucksacks Ihres eigenen Charakters.
- 1 bedeutet nicht, dass der Inhalt des Rucksacks bereits vollständig erhalten oder geöffnet wurde.

```csharp
var present = UO.Exists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-exists-2-gespeicherte-serial-erneut-prüfen--skriptfunktion"></a>
#### 2. Gespeicherte serial erneut prüfen – Skriptfunktion

**Parameter und Ablauf:**

- Das Ziel speichert das spezifische serial. Der neue Wert lasttarget wird ihn nicht ersetzen.
- Nach der Pause 500 ms könnte das Objekt außer Sichtweite geraten sein, daher wird die Prüfung erneut durchgeführt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-exists-3-unterscheiden-sie-die-id-formatierung-von-der-objektpräsenz--skriptklasse"></a>
#### 3. Unterscheiden Sie die ID-Formatierung von der Objektpräsenz – Skriptklasse

**Parameter und Ablauf:**

- GetSerial formatiert die Zahl 1073746484 als 0x40001234, auch wenn kein Objekt vorhanden ist.
- Erst die nächste Prüfung meldet die Anwesenheit dieses serial in der aktuellen lokalen Welt.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.Exists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-exists-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-exists-uoexistsid--uoexistsinteger"></a>
#### `UO.Exists(id)` — `UO.Exists(Integer)`

**Parameter:** `id` (Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](DE-Runtime-Helpers-6#helper-6fc26f41fe0801c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](DE-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Exists(int id) => bridge.Exists(id);
```

<a name="uo-exists-uoexistsid--uoexistsstring"></a>
#### `UO.Exists(id)` — `UO.Exists(String)`

**Parameter:** `id` (Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](DE-Runtime-Helpers-9#helper-9b01f9bd1963d6a2).
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](DE-Runtime-Helpers-6#helper-6fc26f41fe0801c4): `Exists(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Exists(string id) => Exists(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-forget"></a>
## UO.Forget

[Українська](UO-Topic-items#uo-forget) · [Русский](RU-UO-Topic-items#uo-forget) · [English](EN-UO-Topic-items#uo-forget) · [Deutsch](DE-UO-Topic-items#uo-forget) · [Français](FR-UO-Topic-items#uo-forget) · [Italiano](IT-UO-Topic-items#uo-forget) · [Español](ES-UO-Topic-items#uo-forget) · [繁體中文](ZH-TW-UO-Topic-items#uo-forget) · [日本語](JA-UO-Topic-items#uo-forget) · [한국어](KO-UO-Topic-items#uo-forget)

<a name="uo-forget-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Forget(object? name);
```

Entfernt ohne Meldung den gespeicherten Namen aus Laufzeitobjekten.

<a name="uo-forget-parameter"></a>
### Parameter

- `name` – Der Eintragsname, der in string konvertiert wird.

<a name="uo-forget-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-forget-verhalten"></a>
### Verhalten

- Der Zweig ruft state.Objects.Remove auf. Im Gegensatz zu DeleteObject druckt dieses Formular keine Bestätigung aus und meldet auch keinen fehlenden Namen. Das Spielweltobjekt wird nicht gelöscht.

<a name="uo-forget-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-forget-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Forget");
UO.Forget("temporary");
```

<a name="uo-forget-1-temporären-namen-löschen--direktes-skript"></a>
#### 1. Temporären Namen löschen – direktes Skript

**Parameter und Ablauf:**

- Lediglich die Zuordnung des Namens zu serial wird entfernt.

```csharp
UO.EasyObject("temporary",UO.Self());
UO.Forget("temporary");
```

<a name="uo-forget-2-fehlender-name--skriptfunktion"></a>
#### 2. Fehlender Name – Skriptfunktion

**Parameter und Ablauf:**

- Ein fehlender Name ist ohne Nachricht zulässig.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Forget("missing-example-name");
    return null;
}
```

<a name="uo-forget-3-name-aus-variable--skriptklasse"></a>
#### 3. Name aus Variable – Skriptklasse

**Parameter und Ablauf:**

- Die Löschung bezieht sich auf die genaue Namenszeichenfolge.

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
        var name = "temporary";
        UO.EasyObject(name, UO.Self());
        UO.Forget(name);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-forget-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-forget-uoforgetname--uoforgetany"></a>
#### `UO.Forget(name)` — `UO.Forget(Any)`

**Parameter:** `name` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-D#helper-d3a33f11dfa9fd9d).
- [`InjectionScript.Runtime.State.RuntimeDictionary.Remove`](DE-Runtime-Helpers-C#helper-c398e54996674988): `state.Objects.Remove(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "forget": if (arguments.Length > 0) state.Objects.Remove(Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getaltname"></a>
## UO.GetAltName

[Українська](UO-Topic-items#uo-getaltname) · [Русский](RU-UO-Topic-items#uo-getaltname) · [English](EN-UO-Topic-items#uo-getaltname) · [Deutsch](DE-UO-Topic-items#uo-getaltname) · [Français](FR-UO-Topic-items#uo-getaltname) · [Italiano](IT-UO-Topic-items#uo-getaltname) · [Español](ES-UO-Topic-items#uo-getaltname) · [繁體中文](ZH-TW-UO-Topic-items#uo-getaltname) · [日本語](JA-UO-Topic-items#uo-getaltname) · [한국어](KO-UO-Topic-items#uo-getaltname)

<a name="uo-getaltname-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetAltName(object? objID);
```

Liest den dem Kunden bekannten Titel des Charakters: zum Beispiel Beruf oder Unterschrift nach dem Namen.

<a name="uo-getaltname-parameter"></a>
### Parameter

- `objID` – Erforderliches serial/ID-Objekt, nicht type und nicht cliloc. Akzeptiert int, Dezimal-/Hex-Zeichenfolge, self, backpack, lasttarget, finditem oder den Namen AddObject. 0 bedeutet kein Objekt.

<a name="uo-getaltname-rückgabewert"></a>
### Rückgabewert

string – Text des Titelfelds für Mobilgeräte. Leere Zeichenfolge, wenn der Titel unbekannt ist, das Objekt kein Zeichen ist oder ID fehlt. Es handelt sich nicht um serial, einen vollständigen Namen oder eine Reihe von Eigenschaften. GetAltName verwendet das gleiche Feld wie GetTitle.

<a name="uo-getaltname-verhalten"></a>
### Verhalten

- Der Aufruf selbst liest lokale Daten, wartet nicht auf den Server und sendet keinen einzigen Klick. Um einen Namen/Titel anzufordern, verwenden Sie nur ClickOnObject; Die Antwort kommt asynchron.
- Für ein vorhandenes Zeichen ist auch eine leere Zeichenfolge akzeptabel. Die Exists-Prüfung beantwortet eine weitere Frage: ob das Objekt geladen ist.
- In dieser Implementierung wird der alternative Name dem Titelfeld des Charakters zugeordnet.

<a name="uo-getaltname-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getaltname-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetAltName("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getaltname-1-titel-ihres-charakters--direktes-drehbuch"></a>
#### 1. Titel Ihres Charakters – direktes Drehbuch

**Parameter und Ablauf:**

- ObjID=self – Charakter des aktuellen Clients.
- title enthält nur den Titel; Ein leeres Feld bedeutet keinen Skriptfehler.

```csharp
var title = UO.GetAltName("self");
UO.Print(title);
```

<a name="uo-getaltname-2-ausgewähltes-zeichen-prüfen--skriptfunktion"></a>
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
        var title = UO.GetAltName(id);
        if (Truth(title != ""))
        {
            UO.Print(UO.GetName(id) + " " + title);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getaltname-3-vor-dem-lesen-nach-namen-fragen--skriptklasse"></a>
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
            UO.Print(UO.GetAltName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getaltname-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getaltname-uogetaltnameobjid--uogetaltnameany"></a>
#### `UO.GetAltName(objID)` — `UO.GetAltName(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-05c7e88d15fedf6b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetAltName`](DE-Runtime-Helpers-2#helper-2fc6d2aa3b88d988): `bridge.GetAltName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getaltname": return new InjectionValue(bridge.GetAltName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getcolor"></a>
## UO.GetColor

[Українська](UO-Topic-items#uo-getcolor) · [Русский](RU-UO-Topic-items#uo-getcolor) · [English](EN-UO-Topic-items#uo-getcolor) · [Deutsch](DE-UO-Topic-items#uo-getcolor) · [Français](FR-UO-Topic-items#uo-getcolor) · [Italiano](IT-UO-Topic-items#uo-getcolor) · [Español](ES-UO-Topic-items#uo-getcolor) · [繁體中文](ZH-TW-UO-Topic-items#uo-getcolor) · [日本語](JA-UO-Topic-items#uo-getcolor) · [한국어](KO-UO-Topic-items#uo-getcolor)

<a name="uo-getcolor-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GetColor();
string UO.GetColor(object? id);
```

Liest das hue-Objekt und formatiert es als hexadezimale Zeichenfolge.

<a name="uo-getcolor-parameter"></a>
### Parameter

- `id` ist die Seriennummer/ID des Objekts, nicht graphic/type. Zahl, Hex-String, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird durch Exists überprüft. Das registrierte Formular ohne Argumente verwendet self.

<a name="uo-getcolor-rückgabewert"></a>
### Rückgabewert

string der Form „0x0481“ – Code hue/Farbe, vier Hexadezimalziffern nach 0x. Für ein fehlendes Objekt wird „0x0000“ zurückgegeben; Der gleiche Code tritt für einen unbemalten Artikel auf. Die Farbe ist nicht graphic/type oder eindeutig serial.

<a name="uo-getcolor-verhalten"></a>
### Verhalten

- Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.
- Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.

<a name="uo-getcolor-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getcolor-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetColor("lastobject");
UO.Print("GetColor: " + Convert.ToString(result));
```

<a name="uo-getcolor-1-finden-sie-die-farbe-des-letzten-elements-heraus---direktes-skript"></a>
#### 1. Finden Sie die Farbe des letzten Elements heraus - direktes Skript

**Parameter und Ablauf:**

- id=lastobject – zuletzt verwendetes Objekt.
- Das Ergebnis ist bereits eine Hex-Zeichenfolge und erfordert kein Int2Hex.

```csharp
var hue = UO.GetColor("lastobject");
UO.Print(hue);
```

<a name="uo-getcolor-2-nach-einem-objekt-derselben-farbe-suchen--skriptfunktion"></a>
#### 2. Nach einem Objekt derselben Farbe suchen – Skriptfunktion

**Parameter und Ablauf:**

- type und hue sind unterschiedliche Merkmale der Probe; FindType akzeptiert beide Hex-Darstellungen.
- Übereinstimmung – serial oder eine leere Zeichenfolge gefunden. Farbe ersetzt nicht type.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        var type = UO.GetGraphic(sample);
        var hue = UO.GetColor(sample);
        var match = UO.FindType(type, hue, "backpack");
        UO.Print(match);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getcolor-3-konvertieren-sie-hue-zum-vergleich-in-eine-ganzzahl--skriptklasse"></a>
#### 3. Konvertieren Sie hue zum Vergleich in eine Ganzzahl – Skriptklasse

**Parameter und Ablauf:**

- GetColor liest self; Hex2Int wandelt Hex-Text in int um.
- Die Null hue allein sagt nicht aus, ob ein Zeichen in der Welt vorhanden ist.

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
        var hue = UO.Hex2Int(UO.GetColor("self"));
        if (Truth(hue == 0))
        {
            UO.Print("Hue is zero");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getcolor-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getcolor-uogetcolor--uogetcolor"></a>
#### `UO.GetColor()` — `UO.GetColor()`

**Parameter:** Keine Parameter.

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetColor`](DE-Runtime-Helpers-A#helper-a117d7a67f05eab0).
- [`InjectionScript.Runtime.InjectionApiUO.GetColor`](DE-Runtime-Helpers-4#helper-49b7f200a40f5edb): `GetColor(new InjectionValue(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetColor() => GetColor(new InjectionValue(bridge.Self));
```

<a name="uo-getcolor-uogetcolorid--uogetcolorany"></a>
#### `UO.GetColor(id)` — `UO.GetColor(Any)`

**Parameter:** `id` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetColor`](DE-Runtime-Helpers-4#helper-49b7f200a40f5edb).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](DE-Runtime-Helpers-6#helper-622a4c7af2221548): `NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetColor`](DE-Runtime-Helpers-1#helper-1ed7aa08d9d714bb): `bridge.GetColor(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetColor(InjectionValue id) => NumberConversions.ToHex((short)bridge.GetColor(GetObject(id)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getflags"></a>
## UO.GetFlags

[Українська](UO-Topic-items#uo-getflags) · [Русский](RU-UO-Topic-items#uo-getflags) · [English](EN-UO-Topic-items#uo-getflags) · [Deutsch](DE-UO-Topic-items#uo-getflags) · [Français](FR-UO-Topic-items#uo-getflags) · [Italiano](IT-UO-Topic-items#uo-getflags) · [Español](ES-UO-Topic-items#uo-getflags) · [繁體中文](ZH-TW-UO-Topic-items#uo-getflags) · [日本語](JA-UO-Topic-items#uo-getflags) · [한국어](KO-UO-Topic-items#uo-getflags)

<a name="uo-getflags-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetFlags(object? id);
```

Liest die Entity.Flags-Bitmaske aus einem lokal bekannten Objekt.

<a name="uo-getflags-parameter"></a>
### Parameter

- `id` – Seriennummer des Objekts oder unterstützter Name von self/backpack/lasttarget/saved object; Numerische Zeichenfolgen und 0x-Zeichenfolgen werden zur Laufzeit aufgelöst.

<a name="uo-getflags-rückgabewert"></a>
### Rückgabewert

int – ursprüngliche Entity.Flags. Unbekannte/fehlende Entität gibt 0 zurück; es ist eine Maske, kein logisches Ergebnis.

<a name="uo-getflags-verhalten"></a>
### Verhalten

- GetObject löst den Link auf, dann liest bridge.World.Get Entity.Flags im Spielstream. Ein Nullwert könnte ein Objekt ohne Flags oder ohne Modell bedeuten; Exists trennt diese Fälle. Der Befehl fordert keine Statusaktualisierung an.

<a name="uo-getflags-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getflags-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetFlags("self");
UO.Print("GetFlags: " + Convert.ToString(result));
```

<a name="uo-getflags-1-markiert-dich-selbst--direktes-skript"></a>
#### 1. Markiert dich selbst – direktes Skript

**Parameter und Ablauf:**

- Die Maske des aktuellen Zeichens wird angezeigt.

```csharp
var flags = UO.GetFlags("self");
UO.Print(Convert.ToString(flags));
```

<a name="uo-getflags-2-bekannte-zielflags--skriptfunktion"></a>
#### 2. Bekannte Zielflags – Skriptfunktion

**Parameter und Ablauf:**

- Die Exists-Prüfung erkennt ein fehlendes Modell.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastTarget();
    if (Truth(UO.Exists(id)))
    {
        var flags = UO.GetFlags(id);
        UO.Print(Convert.ToString(flags));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getflags-3-fehlende-serial--skriptklasse"></a>
#### 3. Fehlende serial – Skriptklasse

**Parameter und Ablauf:**

- Ein Nullwert serial stimmt normalerweise nicht mit einer Entität überein und gibt 0 zurück.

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
        var flags = UO.GetFlags(0);
        UO.Print(Convert.ToString(flags));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getflags-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getflags-uogetflagsid--uogetflagsany"></a>
#### `UO.GetFlags(id)` — `UO.GetFlags(Any)`

**Parameter:** `id` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetFlags`](DE-Runtime-Helpers-3#helper-3927ec42cdd5cad2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetFlags`](DE-Runtime-Helpers-6#helper-6bd5b8fe6baef9ce): `bridge.GetFlags(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetFlags(InjectionValue id) => bridge.GetFlags(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getgraphic"></a>
## UO.GetGraphic

[Українська](UO-Topic-items#uo-getgraphic) · [Русский](RU-UO-Topic-items#uo-getgraphic) · [English](EN-UO-Topic-items#uo-getgraphic) · [Deutsch](DE-UO-Topic-items#uo-getgraphic) · [Français](FR-UO-Topic-items#uo-getgraphic) · [Italiano](IT-UO-Topic-items#uo-getgraphic) · [Español](ES-UO-Topic-items#uo-getgraphic) · [繁體中文](ZH-TW-UO-Topic-items#uo-getgraphic) · [日本語](JA-UO-Topic-items#uo-getgraphic) · [한국어](KO-UO-Topic-items#uo-getgraphic)

<a name="uo-getgraphic-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GetGraphic();
string UO.GetGraphic(object? id);
```

Liest den graphic eines Elements oder den body eines Zeichens und gibt ihn in hexadezimalem Text zurück.

<a name="uo-getgraphic-parameter"></a>
### Parameter

- `id` – Seriennummer eines bestimmten Objekts oder ein auflösbarer Alias, zum Beispiel „self“, „backpack“, „lasttarget“ oder der von AddObject gespeicherte Name. Grafik/type wird hier nicht übertragen. Die Form ohne Argumente verwendet self.

<a name="uo-getgraphic-rückgabewert"></a>
### Rückgabewert

string der Form „0x0EED“ – grafisches type/body-Objekt. Dies ist kein eindeutiges ID/serial. Für ein unbekanntes Objekt gibt Bridge graphic 0 zurück, das als „0x0000“ formatiert ist. Der Befehl gibt nicht true/false zurück.

<a name="uo-getgraphic-verhalten"></a>
### Verhalten

- Der Befehl liest die lokalen Daten des Clients. Es sendet kein Ziel und ändert das Objekt auf dem Server nicht.
- Die Zahl 0 kann ein gültiger Datenwert sein. Überprüfen Sie das Fehlen eines Objekts anhand von Exists(serial) und nicht nur anhand des Werts seiner Eigenschaft.

<a name="uo-getgraphic-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getgraphic-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetGraphic();
UO.Print("GetGraphic: " + Convert.ToString(result));
```

<a name="uo-getgraphic-1-überprüfen-sie-type-eines-gefundenen-elements--direktes-skript"></a>
#### 1. Überprüfen Sie type eines gefundenen Elements – direktes Skript

**Parameter und Ablauf:**

- FindType erhält type Gold und gibt serial zurück.
- GetGraphic(serial) gibt den Text „0x0EED“ zurück; Die Variablen item und graphic haben unterschiedliche Bedeutungen.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var graphic = UO.GetGraphic(item);
    UO.Print("Graphic: " + graphic);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgraphic-2-lesen-sie-die-body-skriptfunktion-ihres-charakters"></a>
#### 2. Lesen Sie die body-Skriptfunktion Ihres Charakters

**Parameter und Ablauf:**

- Die Form ohne Argumente verwendet self.
- body ist der Code für das Aussehen des Charakters, nicht sein serial.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var body = UO.GetGraphic();
    UO.Print("Body graphic: " + body);
    return null;
}
```

<a name="uo-getgraphic-3-übergeben-sie-read-graphic-an-die-neue-such-skriptklasse"></a>
#### 3. Übergeben Sie read graphic an die neue Such-Skriptklasse

**Parameter und Ablauf:**

- lastobject – Probe; graphic ist eine Hex-Zeichenfolge, die FindType als type akzeptiert.
- -1 erlaubt jede Farbe, backpack gibt den Suchbereich an. sameType ist wieder serial.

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
        var graphic = UO.GetGraphic("lastobject");
        var sameType = UO.FindType(graphic, -1, "backpack");
        if (Truth(sameType != ""))
        {
            UO.Print("Matching serial: " + sameType);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getgraphic-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getgraphic-uogetgraphic--uogetgraphic"></a>
#### `UO.GetGraphic()` — `UO.GetGraphic()`

**Parameter:** Keine Parameter.

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](DE-Runtime-Helpers-F#helper-f963441b411eda08).
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](DE-Runtime-Helpers-3#helper-3a7f7a6a10f3a52f): `GetGraphics(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics() => GetGraphics(bridge.Self);
```

<a name="uo-getgraphic-uogetgraphicid--uogetgraphicinteger"></a>
#### `UO.GetGraphic(id)` — `UO.GetGraphic(Integer)`

**Parameter:** `id` (Integer/String)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](DE-Runtime-Helpers-3#helper-3a7f7a6a10f3a52f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGraphics`](DE-Runtime-Helpers-2#helper-25bd7917ecaf6417): `bridge.GetGraphics(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(int id) => $"0x{bridge.GetGraphics(id):X4}";
```

<a name="uo-getgraphic-uogetgraphicid--uogetgraphicstring"></a>
#### `UO.GetGraphic(id)` — `UO.GetGraphic(String)`

**Parameter:** `id` (Integer/String)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](DE-Runtime-Helpers-7#helper-721b1565cbfbcc77).
- [`InjectionScript.Runtime.InjectionApiUO.GetGraphics`](DE-Runtime-Helpers-3#helper-3a7f7a6a10f3a52f): `GetGraphics(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetGraphics(string id) => GetGraphics(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlayer"></a>
## UO.GetLayer

[Українська](UO-Topic-items#uo-getlayer) · [Русский](RU-UO-Topic-items#uo-getlayer) · [English](EN-UO-Topic-items#uo-getlayer) · [Deutsch](DE-UO-Topic-items#uo-getlayer) · [Français](FR-UO-Topic-items#uo-getlayer) · [Italiano](IT-UO-Topic-items#uo-getlayer) · [Español](ES-UO-Topic-items#uo-getlayer) · [繁體中文](ZH-TW-UO-Topic-items#uo-getlayer) · [日本語](JA-UO-Topic-items#uo-getlayer) · [한국어](KO-UO-Topic-items#uo-getlayer)

<a name="uo-getlayer-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GetLayer();
string UO.GetLayer(object? id);
```

<a name="uo-getlayer-parameter"></a>
### Parameter

- `id` – Seriennummer eines bestimmten Objekts oder ein auflösbarer Alias, zum Beispiel „self“, „backpack“, „lasttarget“ oder der von AddObject gespeicherte Name. Grafik/type wird hier nicht übertragen. Die Form ohne Argumente verwendet self.

<a name="uo-getlayer-rückgabewert"></a>
### Rückgabewert

string ist der Name der Ebene, z. B. „Rhand“, „Lhand“, „Hat“, „Bpack“ oder „Mount“. Der erste kanonische Name für die Layer-Nummer wird zurückgegeben, sodass Helmet als „Hat“ und Backpack als „Bpack“ ausgegeben wird. Ebene 0, unbekanntes Element oder self geben „Ungültig“ aus. Eine unbekannte Zahl ungleich Null wird als „0xNN“ formatiert. Es ist nicht serial, nicht graphic und nicht die Höhe Z.

<a name="uo-getlayer-verhalten"></a>
### Verhalten

- Der Befehl liest die lokalen Daten des Clients. Es sendet kein Ziel und ändert das Objekt auf dem Server nicht.
- Die Zahl 0 kann ein gültiger Datenwert sein. Überprüfen Sie das Fehlen eines Objekts anhand von Exists(serial) und nicht nur anhand des Werts seiner Eigenschaft.

<a name="uo-getlayer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getlayer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetLayer("backpack");
UO.Print("GetLayer: " + Convert.ToString(result));
```

<a name="uo-getlayer-1-bestimmen-sie-die-ebene-eines-objekts-in-der-rechten-hand--direktes-skript"></a>
#### 1. Bestimmen Sie die Ebene eines Objekts in der rechten Hand – direktes Skript

**Parameter und Ablauf:**

- ObjAtLayer("Rhand") wählt ein Element auf der rechten Seite aus; 0 bedeutet leerer Steckplatz.
- GetLayer empfängt serial des gefundenen Gegenstands und gibt die Zeichenfolge „Rhand“ zurück.

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial)
{
    var layer = UO.GetLayer(serial);
    UO.Print(layer);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlayer-2-überprüfen-sie-den-namen-der-rucksackebene--skriptfunktion"></a>
#### 2. Überprüfen Sie den Namen der Rucksackebene – Skriptfunktion

**Parameter und Ablauf:**

- id="backpack" — serial des Rucksacks des aktuellen Charakters.
- Der kanonische Name Bpack wird überprüft, nicht der Alias ​​Backpack.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var layer = UO.GetLayer("backpack");
    if (Truth(layer == "Bpack"))
    {
        UO.Print("Player backpack layer");
    }
    else
    {
        UO.Print("Layer: " + layer);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlayer-3-bewältigen-sie-den-mangel-an-ausrüstung--skriptklasse"></a>
#### 3. Bewältigen Sie den Mangel an Ausrüstung – Skriptklasse

**Parameter und Ablauf:**

- lastobject muss ein tatsächlicher Alias ​​des Elements sein.
- Ungültig bedeutet Schicht Null. Dies allein beweist nicht, dass der Gegenstand fehlt: Der Gegenstand in der Tasche ist ebenfalls nicht ausgerüstet.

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
        var layer = UO.GetLayer("lastobject");
        if (Truth(layer == "Invalid"))
        {
            UO.Print("No equipment layer");
        }
        else
        {
            UO.Print("Equipment layer: " + layer);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getlayer-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getlayer-uogetlayer--uogetlayer"></a>
#### `UO.GetLayer()` — `UO.GetLayer()`

**Parameter:** Keine Parameter.

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](DE-Runtime-Helpers-5#helper-5a8ffc9d0e17bfde).
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](DE-Runtime-Helpers-7#helper-731645e8f7334e3c): `GetLayer(new InjectionValue(bridge.Self))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetLayer() => GetLayer(new InjectionValue(bridge.Self));
```

<a name="uo-getlayer-uogetlayerid--uogetlayerany"></a>
#### `UO.GetLayer(id)` — `UO.GetLayer(Any)`

**Parameter:** `id` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLayer`](DE-Runtime-Helpers-7#helper-731645e8f7334e3c).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](DE-Runtime-Helpers-F#helper-f2f5e82fcd56a770): `ConvertLayer(bridge.GetLayer(GetObject(id)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLayer`](DE-Runtime-Helpers-A#helper-a622243a4c42b56c): `bridge.GetLayer(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetLayer(InjectionValue id) => ConvertLayer(bridge.GetLayer(GetObject(id)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getlocked"></a>
## UO.GetLocked

[Українська](UO-Topic-items#uo-getlocked) · [Русский](RU-UO-Topic-items#uo-getlocked) · [English](EN-UO-Topic-items#uo-getlocked) · [Deutsch](DE-UO-Topic-items#uo-getlocked) · [Français](FR-UO-Topic-items#uo-getlocked) · [Italiano](IT-UO-Topic-items#uo-getlocked) · [Español](ES-UO-Topic-items#uo-getlocked) · [繁體中文](ZH-TW-UO-Topic-items#uo-getlocked) · [日本語](JA-UO-Topic-items#uo-getlocked) · [한국어](KO-UO-Topic-items#uo-getlocked)

<a name="uo-getlocked-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetLocked(object? id);
```

Überprüft mobile Lähmung.

<a name="uo-getlocked-parameter"></a>
### Parameter

- `id` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Das Argument ist erforderlich; Bestehen Sie für sich selbst self.

<a name="uo-getlocked-rückgabewert"></a>
### Rückgabewert

int 1 - geladen mobile hat das Attribut IsParalyzed. int 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Trotz des Namens „Gesperrt“ handelt es sich nicht um ein Truhenschloss, einen zu sichernden Gegenstand oder einen Grund dafür, dass man sich nicht bewegen kann. Das gleiche Flag wird als Paralyzed gelesen.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-getlocked-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Trotz des Namens „Gesperrt“ handelt es sich nicht um ein Truhenschloss, einen zu sichernden Gegenstand oder einen Grund dafür, dass man sich nicht bewegen kann. Es wird das gleiche Flag wie Paralyzed gelesen.

<a name="uo-getlocked-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getlocked-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetLocked("self");
UO.Print("GetLocked: " + Convert.ToString(result));
```

<a name="uo-getlocked-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Das Argument self wählt explizit seinen Charakter aus. Zustand – nur 1/0.
- Trotz des Namens „Gesperrt“ handelt es sich nicht um ein Truhenschloss, einen zu sichernden Gegenstand oder einen Grund dafür, dass man sich nicht bewegen kann. Es wird das gleiche Flag wie Paralyzed gelesen.

```csharp
var state = UO.GetLocked("self");
var paralyzed = UO.Paralyzed();
UO.Print("GetLocked: " + Convert.ToString(state));
UO.Print("Paralyzed: " + Convert.ToString(paralyzed));
```

<a name="uo-getlocked-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- IsNpc schließt Subjekt und unbekanntes Objekt aus. Das Ziel speichert ein einzelnes serial und keinen Live-Verweis auf ein sich änderndes lasttarget.
- Das Ergebnis bezieht sich auf das Feld IsParalyzed. Die Daten werden erst aktualisiert, nachdem der Client den entsprechenden Status erhält.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetLocked(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlocked-3-vergleichen-sie-den-zustand-vor-und-nach-der-pause--skriptklasse"></a>
#### 3. Vergleichen Sie den Zustand vor und nach der Pause – Skriptklasse

**Parameter und Ablauf:**

- UO.Wait(500) – Pause in Millisekunden. Anschließend wird separat geprüft, ob mobile noch vorhanden ist.
- Zwei Fotos werden verglichen. Zwischenänderungen können unter Umständen übersehen werden und es handelt sich hierbei nicht um ein fortlaufendes Abonnement von Serverereignissen.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.GetLocked(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetLocked(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getlocked-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getlocked-uogetlockedid--uogetlockedany"></a>
#### `UO.GetLocked(id)` — `UO.GetLocked(Any)`

**Parameter:** `id` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetLocked`](DE-Runtime-Helpers-4#helper-44f0788249c91f56).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](DE-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetLocked(InjectionValue id) => bridge.GetLocked(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getname"></a>
## UO.GetName

[Українська](UO-Topic-items#uo-getname) · [Русский](RU-UO-Topic-items#uo-getname) · [English](EN-UO-Topic-items#uo-getname) · [Deutsch](DE-UO-Topic-items#uo-getname) · [Français](FR-UO-Topic-items#uo-getname) · [Italiano](IT-UO-Topic-items#uo-getname) · [Español](ES-UO-Topic-items#uo-getname) · [繁體中文](ZH-TW-UO-Topic-items#uo-getname) · [日本語](JA-UO-Topic-items#uo-getname) · [한국어](KO-UO-Topic-items#uo-getname)

<a name="uo-getname-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GetName();
string UO.GetName(object? id);
```

Liest den Namen eines dem Client bekannten Gegenstands oder Charakters.

<a name="uo-getname-parameter"></a>
### Parameter

- `id` ist die Seriennummer/ID des Objekts, nicht graphic/type. Zahl, Hex-String, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird durch Exists überprüft. Das registrierte Formular ohne Argumente verwendet self.

<a name="uo-getname-rückgabewert"></a>
### Rückgabewert

string – Objektname. Ein unbekanntes Objekt oder ein noch nicht ermittelter Name führt zu der leeren Zeichenfolge „“. Dies ist nicht serial, nicht type oder die vollständige Liste der Eigenschaften aus dem Tooltip.

<a name="uo-getname-verhalten"></a>
### Verhalten

- Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.
- Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.

<a name="uo-getname-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getname-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetName();
UO.Print("GetName: " + Convert.ToString(result));
```

<a name="uo-getname-1-charakternamen-drucken--direktes-skript"></a>
#### 1. Charakternamen drucken – direktes Skript

**Parameter und Ablauf:**

- Ohne Argument wird self verwendet.
- Das Ergebnis ist der Text des Namens, dieser kann direkt angezeigt werden.

```csharp
var name = UO.GetName();
UO.Print(name);
```

<a name="uo-getname-2-unbekannter-zielname-verarbeiten--skriptfunktion"></a>
#### 2. Unbekannter Zielname verarbeiten – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget – Objektalias. GetName öffnet kein neues Ziel.
- Ein leerer Name beweist nicht die Abwesenheit eines Objekts: Informationen über serial ohne Namen hätten an erster Stelle stehen können.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = UO.GetName("lasttarget");
    if (Truth(name == ""))
    {
        UO.Print("Name is not available");
    }
    else
    {
        UO.Print("Target: " + name);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getname-3-vergleichen-sie-namen-ohne-berücksichtigung-der-groß--und-kleinschreibung--skriptklasse"></a>
#### 3. Vergleichen Sie Namen ohne Berücksichtigung der Groß- und Kleinschreibung – Skriptklasse

**Parameter und Ablauf:**

- ToLowerInvariant wandelt die Zeichenfolge zum Vergleich in Kleinbuchstaben um.
- Der Name wird vom Server festgelegt und kann lokalisiert werden. Um nach Grafiktyp zu filtern, verwenden Sie FindType/GetGraphic.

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
        var name = UO.GetName("lastobject");
        if (Truth(Convert.ToString(name) == "gold"))
        {
            UO.Print("Known name matches");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getname-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getname-uogetname--uogetname"></a>
#### `UO.GetName()` — `UO.GetName()`

**Parameter:** Keine Parameter.

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](DE-Runtime-Helpers-9#helper-9170ed8d05c0fee2).
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](DE-Runtime-Helpers-B#helper-b0effe3373382b8d): `GetName("self")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetName() => GetName("self");
```

<a name="uo-getname-uogetnameid--uogetnameany"></a>
#### `UO.GetName(id)` — `UO.GetName(Any)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `string` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#helper-91dd5170c7dc3a97).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](DE-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getname":

                case "charname": return new InjectionValue(bridge.GetName(Arg(0, bridge.Self)));
```

<a name="uo-getname-uogetnameid--uogetnameinteger"></a>
#### `UO.GetName(id)` — `UO.GetName(Integer)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](DE-Runtime-Helpers-C#helper-c7c70e739cf45b1d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](DE-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetName(int id) => bridge.GetName(id);
```

<a name="uo-getname-uogetnameid--uogetnamestring"></a>
#### `UO.GetName(id)` — `UO.GetName(String)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](DE-Runtime-Helpers-B#helper-b0effe3373382b8d).
- [`InjectionScript.Runtime.InjectionApiUO.GetName`](DE-Runtime-Helpers-C#helper-c7c70e739cf45b1d): `GetName(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetName(string id) => GetName(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getquantity"></a>
## UO.GetQuantity

[Українська](UO-Topic-items#uo-getquantity) · [Русский](RU-UO-Topic-items#uo-getquantity) · [English](EN-UO-Topic-items#uo-getquantity) · [Deutsch](DE-UO-Topic-items#uo-getquantity) · [Français](FR-UO-Topic-items#uo-getquantity) · [Italiano](IT-UO-Topic-items#uo-getquantity) · [Español](ES-UO-Topic-items#uo-getquantity) · [繁體中文](ZH-TW-UO-Topic-items#uo-getquantity) · [日本語](JA-UO-Topic-items#uo-getquantity) · [한국어](KO-UO-Topic-items#uo-getquantity)

<a name="uo-getquantity-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetQuantity(object? id);
```

Liest die Anzahl der Einheiten in einem Artikelstapel.

<a name="uo-getquantity-parameter"></a>
### Parameter

- `id` ist die Seriennummer/ID des Objekts, nicht graphic/type. Zahl, Hex-String, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird durch Exists überprüft. Das registrierte Formular ohne Argumente verwendet self. Für diesen Befehl ist die ID erforderlich.

<a name="uo-getquantity-rückgabewert"></a>
### Rückgabewert

int – Betragsfeld eines bestimmten Artikels. Ein Stapel von 1000-Einheiten gibt normalerweise 1000 zurück; Einzelstück - 1. Für das unbekannte serial und für das Zeichen wird 0 zurückgegeben. Dies ist nicht die Anzahl der untergeordneten Gegenstände der Truhe und nicht die Gegenstandsgrenze des Befehls MassMove.

<a name="uo-getquantity-verhalten"></a>
### Verhalten

- Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.
- Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.

<a name="uo-getquantity-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getquantity-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetQuantity("lastobject");
UO.Print("GetQuantity: " + Convert.ToString(result));
```

<a name="uo-getquantity-1-zeigen-sie-die-größe-des-gefundenen-stapels-an--direktes-skript"></a>
#### 1. Zeigen Sie die Größe des gefundenen Stapels an – direktes Skript

**Parameter und Ablauf:**

- FindType sucht im Rucksack nach type Gold beliebiger Farbe.
- Gold enthält ein serial, daher gilt der Betrag nur für einen gefundenen Stapel.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold != ""))
{
    var amount = UO.GetQuantity(gold);
    UO.Print("Units in this stack: " + Convert.ToString(amount));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getquantity-2-mindestmenge-prüfen--script-funktion"></a>
#### 2. Mindestmenge prüfen – Script-Funktion

**Parameter und Ablauf:**

- id=sample – zuletzt verwendeter Artikel.
- 50 bedeutet diejenigen im angegebenen Stapel. 50 einzelne Artikel werden hier nicht gezählt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        if (Truth(UO.GetQuantity(sample) >= 50))
        {
            UO.Print("At least 50 units in this item");
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getquantity-3-unterscheiden-sie-die-anzahl-der-stapel-von-einsen--szenarioklasse"></a>
#### 3. Unterscheiden Sie die Anzahl der Stapel von Einsen – Szenarioklasse

**Parameter und Ablauf:**

- FindCount bezieht sich auf die Ergebnisse der letzten Suche; GetQuantity - zu einem serial.
- Zahlen können stark variieren. MassMove Die Menge begrenzt ganze Artikel, einschließlich Stapel.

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
        var stacks = UO.FindCount();
        if (Truth(item != ""))
        {
            var units = UO.GetQuantity(item);
            UO.Print("Matching items: " + Convert.ToString(stacks));
            UO.Print("Units in selected item: " + Convert.ToString(units));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getquantity-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getquantity-uogetquantityid--uogetquantityany"></a>
#### `UO.GetQuantity(id)` — `UO.GetQuantity(Any)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `int` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-58cc05a6e2682fcf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](DE-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getquantity": return new InjectionValue(bridge.GetQuantity(Arg(0)));
```

<a name="uo-getquantity-uogetquantityid--uogetquantityinteger"></a>
#### `UO.GetQuantity(id)` — `UO.GetQuantity(Integer)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetQuantity`](DE-Runtime-Helpers-D#helper-db36dc7962fed657).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuantity`](DE-Runtime-Helpers-0#helper-0d54b184a9e6f7a0): `bridge.GetQuantity(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(int id) => bridge.GetQuantity(id);
```

<a name="uo-getquantity-uogetquantityid--uogetquantitystring"></a>
#### `UO.GetQuantity(id)` — `UO.GetQuantity(String)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetQuantity`](DE-Runtime-Helpers-0#helper-0218717cf47a5805).
- [`InjectionScript.Runtime.InjectionApiUO.GetQuantity`](DE-Runtime-Helpers-D#helper-db36dc7962fed657): `GetQuantity(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetQuantity(string id) => GetQuantity(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getserial"></a>
## UO.GetSerial

[Українська](UO-Topic-items#uo-getserial) · [Русский](RU-UO-Topic-items#uo-getserial) · [English](EN-UO-Topic-items#uo-getserial) · [Deutsch](DE-UO-Topic-items#uo-getserial) · [Français](FR-UO-Topic-items#uo-getserial) · [Italiano](IT-UO-Topic-items#uo-getserial) · [Español](ES-UO-Topic-items#uo-getserial) · [繁體中文](ZH-TW-UO-Topic-items#uo-getserial) · [日本語](JA-UO-Topic-items#uo-getserial) · [한국어](KO-UO-Topic-items#uo-getserial)

<a name="uo-getserial-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GetSerial();
string UO.GetSerial(object? id);
```

Löst den Objektnamen in seinen serial auf und formatiert serial als Hex-String.

<a name="uo-getserial-parameter"></a>
### Parameter

- `id` – Optionale Zeichenfolge: Standardalias, Name AddObject oder numerischer Text (dezimal/hex). Ohne Argument wird das serial des aktuellen Zeichens verwendet.

<a name="uo-getserial-rückgabewert"></a>
### Rückgabewert

string der Form „0x40001234“ ist ein eindeutiges serial/ID-Objekt, acht Hexadezimalziffern nach 0x. Der nicht aufgelöste Name lautet „0x00000000“. Das ist nicht type. Numerischer Text wird auch dann formatiert, wenn kein solches Objekt geladen ist; GetSerial prüft Exists nicht selbst.

<a name="uo-getserial-verhalten"></a>
### Verhalten

- Aliasnamen werden aus dem aktuellen Skript-/Client-Status gelesen. Die gespeicherte Zeichenfolge serial ändert sich nicht automatisch, wenn der Alias ​​später auf ein anderes Objekt verweist.

<a name="uo-getserial-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getserial-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetSerial();
UO.Print("GetSerial: " + Convert.ToString(result));
```

<a name="uo-getserial-1-holen-sie-sich-id-ihres-charakters--direktes-skript"></a>
#### 1. Holen Sie sich ID Ihres Charakters – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Parameter, self ist ausgewählt.
- serial – Hex-Zeichenfolge. Der Wert 0x00000000 bedeutet kein serial-Zeichen.

```csharp
var serial = UO.GetSerial();
UO.Print(serial);
```

<a name="uo-getserial-2-ausgewählten-nachnamen-sicher-verwenden--skriptfunktion"></a>
#### 2. Ausgewählten Nachnamen sicher verwenden – Skriptfunktion

**Parameter und Ablauf:**

- id="lasttarget" wird in serial letztes Ziel aufgelöst.
- Exists prüft die Existenz eines Objekts, GetName liest seinen dem Client bekannten Namen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var serial = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(serial)))
    {
        UO.Print(UO.GetName(serial));
    }
    else
    {
        UO.Print("Target is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getserial-3-vergleichen-sie-numerische-darstellungen--skriptklasse"></a>
#### 3. Vergleichen Sie numerische Darstellungen – Skriptklasse

**Parameter und Ablauf:**

- id ist eine Zeichenfolge mit der Dezimalzahl serial 1073746484.
- Das Ergebnis 0x40001234 zeigt die Formatierung. Dies ist ein Beispiel für eine Zahl, sie erstellt kein Objekt und garantiert nicht dessen Existenz.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print(serial);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getserial-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getserial-uogetserial--uogetserial"></a>
#### `UO.GetSerial()` — `UO.GetSerial()`

**Parameter:** Keine Parameter.

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetSerial`](DE-Runtime-Helpers-0#helper-07f22fdbc32123e6).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](DE-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetSerial() => NumberConversions.ToHex(bridge.Self);
```

<a name="uo-getserial-uogetserialid--uogetserialstring"></a>
#### `UO.GetSerial(id)` — `UO.GetSerial(String)`

**Parameter:** `id` (String)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetSerial`](DE-Runtime-Helpers-F#helper-f6aaa9b12f9ebb7d).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](DE-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetSerial(string id) => NumberConversions.ToHex(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-gettooltip"></a>
## UO.GetTooltip

[Українська](UO-Topic-items#uo-gettooltip) · [Русский](RU-UO-Topic-items#uo-gettooltip) · [English](EN-UO-Topic-items#uo-gettooltip) · [Deutsch](DE-UO-Topic-items#uo-gettooltip) · [Français](FR-UO-Topic-items#uo-gettooltip) · [Italiano](IT-UO-Topic-items#uo-gettooltip) · [Español](ES-UO-Topic-items#uo-gettooltip) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettooltip) · [日本語](JA-UO-Topic-items#uo-gettooltip) · [한국어](KO-UO-Topic-items#uo-gettooltip)

<a name="uo-gettooltip-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetTooltip(object? objID);
```

Liest den fertigen Objekteigenschaftentext aus OPL. GetTooltip und GetCliloc sind Synonyme.

<a name="uo-gettooltip-parameter"></a>
### Parameter

- `objID` – Erforderliches serial/ID-Objekt, nicht type und nicht cliloc. Akzeptiert int, Dezimal-/Hex-Zeichenfolge, self, backpack, lasttarget, finditem oder den Namen AddObject. 0 bedeutet kein Objekt.

<a name="uo-gettooltip-rückgabewert"></a>
### Rückgabewert

string – der Name und der Text der Eigenschaften, getrennt durch eine neue Zeile, oder nur der nicht leere Teil. Leerer String, wenn ObjID=0 oder wenn Eigenschaften nicht empfangen werden. Dies ist ein vorgefertigter Text; Numerisch ID cliloc und Parameter werden von GetTooltipRec zurückgegeben.

<a name="uo-gettooltip-verhalten"></a>
### Verhalten

- Wenn der Eintrag bereits in OPL vorhanden ist, wird sein Text sofort zurückgegeben. Wenn kein Eintrag vorhanden ist, wird eine Eigenschaftsanforderung gesendet und eine Antwort wird bis zu 200 ms mit einer Überprüfung alle 10 ms erwartet. Eine Pause garantiert keine Antwort.
- Wir benötigen ein zugängliches Objekt und Unterstützung für Eigenschaften durch den Server. Ein leeres Ergebnis ist kein Beweis dafür, dass das Objekt nicht existiert: Verwenden Sie Exists separat.
- Der Text kann Server-Markup enthalten. Analysieren Sie numerische Eigenschaften nicht nach Zeilenposition. Verwenden Sie dazu GetTooltipRec.

<a name="uo-gettooltip-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-gettooltip-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetTooltip("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettooltip-1-eigenschaften-eines-gegenstands-in-einem-rucksack--direktes-skript"></a>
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

<a name="uo-gettooltip-2-keine-antwort-verarbeiten--skriptfunktion"></a>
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

<a name="uo-gettooltip-3-text-bis-zur-nächsten-aktion-speichern--skriptklasse"></a>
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
<a name="uo-gettooltip-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-gettooltip-uogettooltipobjid--uogettooltipany"></a>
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

---

<a name="uo-gettooltiprec"></a>
## UO.GetTooltipRec

[Українська](UO-Topic-items#uo-gettooltiprec) · [Русский](RU-UO-Topic-items#uo-gettooltiprec) · [English](EN-UO-Topic-items#uo-gettooltiprec) · [Deutsch](DE-UO-Topic-items#uo-gettooltiprec) · [Français](FR-UO-Topic-items#uo-gettooltiprec) · [Italiano](IT-UO-Topic-items#uo-gettooltiprec) · [Español](ES-UO-Topic-items#uo-gettooltiprec) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettooltiprec) · [日本語](JA-UO-Topic-items#uo-gettooltiprec) · [한국어](KO-UO-Topic-items#uo-gettooltiprec)

<a name="uo-gettooltiprec-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetTooltipRec(object? objID);
```

Liest strukturierte Eigenschaften: Cliloc ID und Parameter jedes Eintrags OPL.

<a name="uo-gettooltiprec-parameter"></a>
### Parameter

- `objID` – Erforderliches serial/ID-Objekt, nicht type und nicht cliloc. Akzeptiert int, Dezimal-/Hex-Zeichenfolge, self, backpack, lasttarget, finditem oder den Namen AddObject. 0 bedeutet kein Objekt.

<a name="uo-gettooltiprec-rückgabewert"></a>
### Rückgabewert

Array<Array> ist eine einzelne Momentaufnahme von Eigenschaftszeilen. Jede Zeile ist gleich [clilocID:int, Parameter:Array<string>]. rows[i][0] ist die Nummer der lokalisierten Nachricht, rows[i][1] ist ein Array von Parametern. ArrayLength(Zeilen) – Anzahl der Eigenschaften; ArrayLength(Parameter) – die Anzahl der Parameter für eine Eigenschaft. Ein leeres Array, wenn ObjID=0 oder keine Datensätze empfangen wurden. Dies ist keine Liste von ID-Elementen oder ein fertiger Text.

<a name="uo-gettooltiprec-verhalten"></a>
### Verhalten

- Der Cache-Eintrag wird sofort zurückgegeben. Wenn OPL fehlt, werden Eigenschaften mit einer Wartezeit von bis zu 120 ms abgefragt; Durch den Abbruch des Vorgangs wird die Wartezeit unterbrochen. Das bekannte leere OPL löst keine Vorfreude aus.
- Die anfänglichen Service-Registerkarten werden wie in ClilocLoader übersprungen. Leere interne Parameter speichern Positionen; #Die Nummer wird zur späteren Lokalisierung als Zeichenfolge gespeichert. Unbekannte Parameter erzeugen ein leeres Array.
- Durch das Ändern des zurückgegebenen Arrays wird der Cache des Clients nicht geändert. Für Text verwenden Sie GetTooltip/GetCliloc; um eine Zeile zu übersetzen - GetClilocByID(clilocID, Parameter).

<a name="uo-gettooltiprec-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-gettooltiprec-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetTooltipRec("lasttarget");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettooltiprec-1-alle-objektnummern-anzeigen--direktes-skript"></a>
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

<a name="uo-gettooltiprec-2-übersetzen-sie-jeden-datensatz-mit-seinen-parametern--skriptfunktion"></a>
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

<a name="uo-gettooltiprec-3-rufen-sie-den-numerischen-parameter-einer-bekannten-eigenschaft-ab--skriptklasse"></a>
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
<a name="uo-gettooltiprec-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-gettooltiprec-uogettooltiprecobjid--uogettooltiprecany"></a>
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

---

<a name="uo-gettype"></a>
## UO.GetType

[Українська](UO-Topic-items#uo-gettype) · [Русский](RU-UO-Topic-items#uo-gettype) · [English](EN-UO-Topic-items#uo-gettype) · [Deutsch](DE-UO-Topic-items#uo-gettype) · [Français](FR-UO-Topic-items#uo-gettype) · [Italiano](IT-UO-Topic-items#uo-gettype) · [Español](ES-UO-Topic-items#uo-gettype) · [繁體中文](ZH-TW-UO-Topic-items#uo-gettype) · [日本語](JA-UO-Topic-items#uo-gettype) · [한국어](KO-UO-Topic-items#uo-gettype)

<a name="uo-gettype-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetType(object? objID);
```

Liest den numerischen graphic eines Elements oder body eines Zeichens.

<a name="uo-gettype-parameter"></a>
### Parameter

<a name="uo-gettype-rückgabewert"></a>
### Rückgabewert

int - graphic/type eines Gegenstands oder body eines Charakters, zum Beispiel 0x0EED (3821) für Gold. Der Wert 0 wird zurückgegeben, wenn das Objekt nicht gefunden wird. GetType gibt weder serial noch den Text „0x...“ zurück; die Stringform ist durch GetGraphic gegeben.

<a name="uo-gettype-verhalten"></a>
### Verhalten

- Der Befehl liest die lokalen Daten des Clients. Es sendet kein Ziel und ändert das Objekt auf dem Server nicht.
- Die Zahl 0 kann ein gültiger Datenwert sein. Überprüfen Sie das Fehlen eines Objekts anhand von Exists(serial) und nicht nur anhand des Werts seiner Eigenschaft.

<a name="uo-gettype-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-gettype-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetType("lastobject");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettype-1-vergleichen-sie-numerisches-type-mit-einer-konstante--direktes-skript"></a>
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

<a name="uo-gettype-2-holen-sie-sich-type-eigenen-rucksack--skriptfunktion"></a>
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

<a name="uo-gettype-3-überprüfen-sie-die-objektexistenz-bevor-sie-type--skriptklasse-lesen"></a>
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
<a name="uo-gettype-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-gettype-uogettypeobjid--uogettypeany"></a>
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

---

<a name="uo-grab"></a>
## UO.Grab

[Українська](UO-Topic-items#uo-grab) · [Русский](RU-UO-Topic-items#uo-grab) · [English](EN-UO-Topic-items#uo-grab) · [Deutsch](DE-UO-Topic-items#uo-grab) · [Français](FR-UO-Topic-items#uo-grab) · [Italiano](IT-UO-Topic-items#uo-grab) · [Español](ES-UO-Topic-items#uo-grab) · [繁體中文](ZH-TW-UO-Topic-items#uo-grab) · [日本語](JA-UO-Topic-items#uo-grab) · [한국어](KO-UO-Topic-items#uo-grab)

<a name="uo-grab-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Grab();
int UO.Grab(object? id);
int UO.Grab(object? amount, object? id);
int UO.Grab(object? amount, object? item, object? container);
int UO.Grab(object? amount, object? item, object? container, object? timeout);
```

Überträgt einen Artikel in den angegebenen/empfangenden Behälter oder öffnet die Artikelauswahl.

<a name="uo-grab-parameter"></a>
### Parameter

- `id` – Seriennummer/Alias ​​des Artikels. Ohne Argumente beginnt die interaktive Auswahl; mit einem Argument genau 1 wird die Einheit dieses Items übernommen.
- `item` – Seriennummer/Alias ​​des Artikels. Ohne Argumente beginnt die interaktive Auswahl; mit einem Argument genau 1 wird die Einheit dieses Items übernommen.
- `id / item` – Seriennummer/Alias ​​des Artikels. Ohne Argumente beginnt die interaktive Auswahl; mit einem Argument genau 1 wird die Einheit dieses Items übernommen.
- `amount` – In den Formen 2..4 – Menge als erstes Argument, dann Artikel. 0 bedeutet den gesamten Stapel gemäß den Regeln MoveItem; Ändern Sie die Bestellung nicht mit dem Grab(item)-Formular.
- `container` – Nur Formen 3/4: Explizite Zuordnung. Ohne es - Zustand.ReceivingContainer, wenn >0, sonst backpack. Die Zeilen self/my/backpack im Ziel bedeuten Rucksack; ground - Boden.
- Nur Form `timeout` - 4, Millisekunden. Wird an CompactMoveItem gesendet und wartet auf Bestätigung; Koordinaten ground werden von self übernommen, Container - 0xFFFF/0xFFFF/0.

<a name="uo-grab-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – interaktive Auswahl akzeptiert oder Übertragung akzeptiert/bestätigt gemäß der ausgewählten Form; 0 – Fehler/kein passender Artikel. Ein Ergebnis ohne Argument bedeutet nicht, dass das Element bereits übertragen wurde.

<a name="uo-grab-verhalten"></a>
### Verhalten

- CompactGrab behält die historische Form Grab(item)=1 Einheit. Formulare ohne Timeout verwenden CompactMoveItem, ohne eine Bestätigungswartezeit zu erzwingen; Das Formular mit Timeout gibt UO.Wait=true an.
- Serielles 0 ergibt sofort 0. Nicht aufgelöste/unangemessene Objekte werden von MoveItem weiter geprüft. Serverregeln, Stapelmenge und aktueller Container beeinflussen das Ergebnis. Drei/vier Argumente sind keine Drop-Koordinaten.
- amount<=0 fordert den gesamten Stapel an. In einem Formular mit Timeout wird eine negative Pause zu 0, es wird jedoch mindestens eine lokale Prüfung durchgeführt; zwischen den Kontrollen UO.Wait(10). Eine teilweise Übertragung wird durch eine Verringerung der Anfangsmenge bestätigt, eine vollständige Übertragung wird durch die Zuordnung und für ground X/Y/Z bestätigt. Dies ist eine Beobachtung des Zustands der Welt, keine neue Protokollantwort auf die ID-Anfrage; ein bereits geeigneter Zustand kann sofort 1 geben. Timeout gibt 0 aus, obwohl die Anfrage möglicherweise bereits gesendet wurde.

<a name="uo-grab-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-grab-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Grab();
UO.Print("Grab: " + Convert.ToString(result));
```

<a name="uo-grab-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Überträgt einen Artikel in den angegebenen/empfangenden Behälter oder öffnet die Artikelauswahl.

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

<a name="uo-grab-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- CompactGrab behält die historische Form Grab(item)=1 Einheit. Formulare ohne Timeout verwenden CompactMoveItem, ohne eine Bestätigungswartezeit zu erzwingen; Das Formular mit Timeout gibt UO.Wait=true an.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-grab-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Serielles 0 ergibt sofort 0. Nicht aufgelöste/unangemessene Objekte werden von MoveItem weiter geprüft. Serverregeln, Stapelmenge und aktueller Container beeinflussen das Ergebnis. Drei/vier Argumente sind keine Drop-Koordinaten.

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-grab-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-grab-uograb--uograb"></a>
#### `UO.Grab()` — `UO.Grab()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](DE-Runtime-Helpers-1#helper-1f5633265a73bcf9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveGrabTarget`](DE-Runtime-Helpers-9#helper-94efdc1846dbdcf6): `bridge.RequestInteractiveGrabTarget()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Grab() => bridge.RequestInteractiveGrabTarget();
```

<a name="uo-grab-uograbid--uograbany"></a>
#### `UO.Grab(id)` — `UO.Grab(Any)`

**Parameter:** `id` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](DE-Runtime-Helpers-7#helper-788f5e1f7de35554).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](DE-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { id })`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Grab(InjectionValue id) => CompactGrab(new[] { id });
```

<a name="uo-grab-uograbamount-id--uograbanyany"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Any,Any)`

**Parameter:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Ergebnis:** `int` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-1#helper-122342286e4d804c).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](DE-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "grab": return new InjectionValue(CompactGrab(arguments));
```

<a name="uo-grab-uograbamount-id--uograbintegerinteger"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Integer,Integer)`

**Parameter:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](DE-Runtime-Helpers-9#helper-9de25da214ad407a).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](DE-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, int id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="uo-grab-uograbamount-id--uograbintegerstring"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(Integer,String)`

**Parameter:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](DE-Runtime-Helpers-2#helper-2a5f4d88b41ec552).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](DE-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Grab(int amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="uo-grab-uograbamount-id--uograbstringstring"></a>
#### `UO.Grab(amount, id)` — `UO.Grab(String,String)`

**Parameter:** `amount` (Any/Integer/String), `id` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Grab`](DE-Runtime-Helpers-C#helper-cb7addcb2c79b773).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](DE-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) })`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Grab(string amount, string id) => CompactGrab(new[] { new InjectionValue(amount), new InjectionValue(id) });
```

<a name="uo-grab-uograbamount-item-container--uograbanyanyany"></a>
#### `UO.Grab(amount, item, container)` — `UO.Grab(Any,Any,Any)`

**Parameter:** `amount` (Any), `item` (Any), `container` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Grab]`](DE-Runtime-Helpers-A#helper-aecfe80af7fdacd9).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](DE-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<a name="uo-grab-uograbamount-item-container-timeout--uograbanyanyanyany"></a>
#### `UO.Grab(amount, item, container, timeout)` — `UO.Grab(Any,Any,Any,Any)`

**Parameter:** `amount` (Any), `item` (Any), `container` (Any), `timeout` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Grab]`](DE-Runtime-Helpers-A#helper-aecfe80af7fdacd9).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGrab`](DE-Runtime-Helpers-9#helper-9a437a5b5760ecd5): `CompactGrab(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactGrab(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ismovable"></a>
## UO.IsMovable

[Українська](UO-Topic-items#uo-ismovable) · [Русский](RU-UO-Topic-items#uo-ismovable) · [English](EN-UO-Topic-items#uo-ismovable) · [Deutsch](DE-UO-Topic-items#uo-ismovable) · [Français](FR-UO-Topic-items#uo-ismovable) · [Italiano](IT-UO-Topic-items#uo-ismovable) · [Español](ES-UO-Topic-items#uo-ismovable) · [繁體中文](ZH-TW-UO-Topic-items#uo-ismovable) · [日本語](JA-UO-Topic-items#uo-ismovable) · [한국어](KO-UO-Topic-items#uo-ismovable)

<a name="uo-ismovable-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsMovable(object? objID);
```

Überprüft lokale Anzeichen der Tragbarkeit eines bekannten Artikels mithilfe der klassischen UO-Auswahlregeln.

<a name="uo-ismovable-parameter"></a>
### Parameter

- `objID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel.

<a name="uo-ismovable-rückgabewert"></a>
### Rückgabewert

int 1 – Der Gegenstand wird nicht entfernt, nicht mehrfach und nicht durch die lokale Gewichts-/Beweglichkeitsregel für Gegenstände auf dem Boden blockiert. int 0 - mobile, mehrfach, unbekanntes/entferntes Objekt oder blockiertes Objekt am Boden. 1 garantiert keinen erfolgreichen Drag/MoveItem: Bereich, Zugriff, Cursorstatus und endgültige Serverentscheidung werden separat geprüft.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-ismovable-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Am Boden gilt ein Gegenstand als gesperrt, wenn das Gewicht seines Kacheldateneintrags größer als 90 ist und das Flag „Movable server“ fehlt. Für Gewichte 90 und kleiner ist dieses Flag nicht erforderlich.
- Innerhalb eines Containers gilt die Regel, einen Gegenstand auf dem Boden zu blockieren, nicht. Die Gewichtung der Kacheldaten ist hier ein Dienstattribut, nicht GetQuantity und nicht die aktuelle Gewichtung des Zeichens.
- Andere Kundendokumentationen können abweichende Gewichtsbeschreibungen enthalten. Dies beschreibt die eigentliche Regel GameActions.PickUp dieses Clients.

<a name="uo-ismovable-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-ismovable-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsMovable(UO.GetSerial("lastobject"));
UO.Print("IsMovable: " + Convert.ToString(result));
```

<a name="uo-ismovable-1-überprüfen-sie-das-letzte-element-ohne-es-zu-verschieben--direktes-skript"></a>
#### 1. Überprüfen Sie das letzte Element, ohne es zu verschieben – direktes Skript

**Parameter und Ablauf:**

- Artikel – serial des zuletzt verwendeten Artikels. Die Anzahl der beweglichen Dinge ist nicht ihre Menge.
- Das Beispiel holt nichts ab und sendet nichts an den Server.

```csharp
var item = UO.GetSerial("lastobject");
var movable = UO.IsMovable(item);
UO.Print("Locally movable 1/0: " + Convert.ToString(movable));
```

<a name="uo-ismovable-2-schätzen-sie-das-vorzeichen-und-den-abstand-getrennt-ab--eine-skriptfunktion"></a>
#### 2. Schätzen Sie das Vorzeichen und den Abstand getrennt ab – eine Skriptfunktion

**Parameter und Ablauf:**

- Für einen Gegenstand am Boden zeigt GetDistance die bekannte Reichweite des Kunden an.
- Selbst mit beweglichen =1 kann es sein, dass der Gegenstand zu weit entfernt ist. Ein positives Ergebnis bedeutet nicht, dass der Server die Erlaubnis zur Übertragung erteilt hat.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)))
    {
        var movable = UO.IsMovable(item);
        var distance = UO.GetDistance(item);
        UO.Print("Movable: " + Convert.ToString(movable));
        UO.Print("Distance: " + Convert.ToString(distance));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ismovable-3-überprüfen-sie-den-gesamten-gefundenen-stack--skriptklasse"></a>
#### 3. Überprüfen Sie den gesamten gefundenen Stack – Skriptklasse

**Parameter und Ablauf:**

- FindType wählt ein serial Gold einer beliebigen Farbe im Rucksack aus.
- IsMovable prüft den gesamten Artikel. GetQuantity liest die Anzahl der Einheiten separat; das Ergebnis IsMovable ersetzt diesen Zähler nicht.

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
            if (Truth(UO.IsMovable(item)))
            {
                var units = UO.GetQuantity(item);
                UO.Print("Selected stack units: " + Convert.ToString(units));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ismovable-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-ismovable-uoismovableobjid--uoismovableany"></a>
#### `UO.IsMovable(objID)` — `UO.IsMovable(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-002b01986a2e192e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMovable`](DE-Runtime-Helpers-A#helper-afe81d0015a0c741): `bridge.IsMovable(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "ismovable": return new InjectionValue(bridge.IsMovable(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isobjectexists"></a>
## UO.IsObjectExists

[Українська](UO-Topic-items#uo-isobjectexists) · [Русский](RU-UO-Topic-items#uo-isobjectexists) · [English](EN-UO-Topic-items#uo-isobjectexists) · [Deutsch](DE-UO-Topic-items#uo-isobjectexists) · [Français](FR-UO-Topic-items#uo-isobjectexists) · [Italiano](IT-UO-Topic-items#uo-isobjectexists) · [Español](ES-UO-Topic-items#uo-isobjectexists) · [繁體中文](ZH-TW-UO-Topic-items#uo-isobjectexists) · [日本語](JA-UO-Topic-items#uo-isobjectexists) · [한국어](KO-UO-Topic-items#uo-isobjectexists)

<a name="uo-isobjectexists-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsObjectExists(object? objID);
```

Überprüft das Vorhandensein eines nicht gelöschten Objekts in der lokalen Welt des Clients.

<a name="uo-isobjectexists-parameter"></a>
### Parameter

- `objID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel.

<a name="uo-isobjectexists-rückgabewert"></a>
### Rückgabewert

int 1 - serial löst sich jetzt in geladenes Element oder mobile auf. int 0 – Das Objekt ist dem Client unbekannt, gelöscht oder der Alias ​​ist nicht festgelegt. Dies ist keine Serverantwort über die Existenz eines Objekts: Ein Element außerhalb des sichtbaren Bereichs kann auf dem Server vorhanden sein und hier 0 geben.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-isobjectexists-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

<a name="uo-isobjectexists-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-isobjectexists-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsObjectExists("backpack");
UO.Print("IsObjectExists: " + Convert.ToString(result));
```

<a name="uo-isobjectexists-1-überprüfen-sie-ob-ein-rucksack-verfügbar-ist--direktes-skript"></a>
#### 1. Überprüfen Sie, ob ein Rucksack verfügbar ist – direktes Skript

**Parameter und Ablauf:**

- Argument backpack ist ein Alias ​​serial des Rucksacks Ihres eigenen Charakters.
- 1 bedeutet nicht, dass der Inhalt des Rucksacks bereits vollständig erhalten oder geöffnet wurde.

```csharp
var present = UO.IsObjectExists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isobjectexists-2-gespeicherte-serial-erneut-prüfen--skriptfunktion"></a>
#### 2. Gespeicherte serial erneut prüfen – Skriptfunktion

**Parameter und Ablauf:**

- Das Ziel speichert das spezifische serial. Der neue Wert lasttarget wird ihn nicht ersetzen.
- Nach der Pause 500 ms könnte das Objekt außer Sichtweite geraten sein, daher wird die Prüfung erneut durchgeführt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.IsObjectExists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isobjectexists-3-unterscheiden-sie-die-id-formatierung-von-der-objektpräsenz--skriptklasse"></a>
#### 3. Unterscheiden Sie die ID-Formatierung von der Objektpräsenz – Skriptklasse

**Parameter und Ablauf:**

- GetSerial formatiert die Zahl 1073746484 als 0x40001234, auch wenn kein Objekt vorhanden ist.
- Erst die nächste Prüfung meldet die Anwesenheit dieses serial in der aktuellen lokalen Welt.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.IsObjectExists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isobjectexists-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-isobjectexists-uoisobjectexistsobjid--uoisobjectexistsany"></a>
#### `UO.IsObjectExists(objID)` — `UO.IsObjectExists(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-77c6b6b10f4b9960).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](DE-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "isobjectexists": return new InjectionValue(bridge.Exists(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-lastobject"></a>
## UO.LastObject

[Українська](UO-Topic-items#uo-lastobject) · [Русский](RU-UO-Topic-items#uo-lastobject) · [English](EN-UO-Topic-items#uo-lastobject) · [Deutsch](DE-UO-Topic-items#uo-lastobject) · [Français](FR-UO-Topic-items#uo-lastobject) · [Italiano](IT-UO-Topic-items#uo-lastobject) · [Español](ES-UO-Topic-items#uo-lastobject) · [繁體中文](ZH-TW-UO-Topic-items#uo-lastobject) · [日本語](JA-UO-Topic-items#uo-lastobject) · [한국어](KO-UO-Topic-items#uo-lastobject)

<a name="uo-lastobject-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LastObject();
```

Liest serial des zuletzt verwendeten Objekts.

<a name="uo-lastobject-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-lastobject-rückgabewert"></a>
### Rückgabewert

int – gespeichert serial; 0 bedeutet, dass serial nicht installiert ist. Es ist nicht bool und nicht graphic/type; ein ID ungleich Null existiert möglicherweise nicht mehr auf der Welt.

<a name="uo-lastobject-verhalten"></a>
### Verhalten

- Feldquelle: _world.LastObject. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

<a name="uo-lastobject-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-lastobject-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LastObject();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-lastobject-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest serial des zuletzt verwendeten Objekts.

```csharp
var id = UO.LastObject();
UO.Print(Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-lastobject-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Feldquelle: _world.LastObject. Der Befehl wählt das Objekt nicht aus, verwendet es nicht und greift es auch nicht an.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var id = UO.LastObject();
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print(UO.GetName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lastobject-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        var before = UO.LastObject();
        UO.Wait(500);
        var after = UO.LastObject();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-lastobject-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-lastobject-uolastobject--uolastobject"></a>
#### `UO.LastObject()` — `UO.LastObject()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-e28fdf8994b49265).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLastObject`](DE-Runtime-Helpers-9#helper-90260f15826fa88b): `bridge.GetLastObject()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "lastobject": return new InjectionValue(bridge.GetLastObject());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-makefakeitem"></a>
## UO.MakeFakeItem

[Українська](UO-Topic-items#uo-makefakeitem) · [Русский](RU-UO-Topic-items#uo-makefakeitem) · [English](EN-UO-Topic-items#uo-makefakeitem) · [Deutsch](DE-UO-Topic-items#uo-makefakeitem) · [Français](FR-UO-Topic-items#uo-makefakeitem) · [Italiano](IT-UO-Topic-items#uo-makefakeitem) · [Español](ES-UO-Topic-items#uo-makefakeitem) · [繁體中文](ZH-TW-UO-Topic-items#uo-makefakeitem) · [日本語](JA-UO-Topic-items#uo-makefakeitem) · [한국어](KO-UO-Topic-items#uo-makefakeitem)

<a name="uo-makefakeitem-c-signaturen"></a>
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

<a name="uo-makefakeitem-parameter"></a>
### Parameter

- `type` – Pflicht graphic 1..65535; Unbenannt type bis ResolveType: Dieser Legacy-Zweig verwendet Arg/int.
- `serial` – Optionaler serial-Artikel. 0 (Standard) weist ein freies ID aus dem lokalen Bereich um 0x7FFEFFFF zu; Ein explizites Element serial kann mit einem bereits geladenen Element übereinstimmen und sein lokales Modell ändern.
- `count` – Optionale Menge, Standard 1. Das Kraftschluss wird zu 1; maximal 65535.
- `color` – Optional hue, Standard 0; begrenzt auf 0..65535.
- `x` – Optionale Weltkoordinaten, Standard self; Negative verwenden self und beschränken sich dann auf 0..65535. Z ist immer der aktuelle Spieler.Z.
- `y` – Optionale Weltkoordinaten, Standard self; Negative verwenden self und beschränken sich dann auf 0..65535. Z ist immer der aktuelle Spieler.Z.

<a name="uo-makefakeitem-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-makefakeitem-verhalten"></a>
### Verhalten

- CreateFakeItem erfordert Spieler und gültiges graphic/Gegenstand serial. GetOrCreateItem gibt das lokale Modell zurück; Wenn es sich in einem Container befindet, wird die Verbindung gelöscht. Weist ground Container 0xFFFFFFFF, graphic/amount/hue/X/Y/Z, Layer.Invalid, AllowedToDraw=true zu, IsDamageable=false und IsMulti=false.
- Der Legacy-Befehl verwirft das zurückgegebene serial. Wenn 0 eine Fehlermeldung anzeigt. Der Server erstellt den Gegenstand nicht: Die Aktion stellt keinen echten Gegenstand, keine Beute oder Übertragungsrechte bereit. Belassen Sie beispielsweise serial=0.

<a name="uo-makefakeitem-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-makefakeitem-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.MakeFakeItem");
UO.MakeFakeItem(0x0E21);
```

<a name="uo-makefakeitem-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Erstellt oder ändert nur ein lokales Clientelement.

```csharp
UO.MakeFakeItem(0x0E21);
```

<a name="uo-makefakeitem-2-explizite-option--skriptfunktion"></a>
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

<a name="uo-makefakeitem-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
<a name="uo-makefakeitem-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-makefakeitem-uomakefakeitemtype--uomakefakeitemany"></a>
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

<a name="uo-makefakeitem-uomakefakeitemtype-serial--uomakefakeitemanyany"></a>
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

<a name="uo-makefakeitem-uomakefakeitemtype-serial-count--uomakefakeitemanyanyany"></a>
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

<a name="uo-makefakeitem-uomakefakeitemtype-serial-count-color--uomakefakeitemanyanyanyany"></a>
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

<a name="uo-makefakeitem-uomakefakeitemtype-serial-count-color-x--uomakefakeitemanyanyanyanyany"></a>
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

<a name="uo-makefakeitem-uomakefakeitemtype-serial-count-color-x-y--uomakefakeitemanyanyanyanyanyany"></a>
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

---

<a name="uo-massmove"></a>
## UO.MassMove

[Українська](UO-Topic-items#uo-massmove) · [Русский](RU-UO-Topic-items#uo-massmove) · [English](EN-UO-Topic-items#uo-massmove) · [Deutsch](DE-UO-Topic-items#uo-massmove) · [Français](FR-UO-Topic-items#uo-massmove) · [Italiano](IT-UO-Topic-items#uo-massmove) · [Español](ES-UO-Topic-items#uo-massmove) · [繁體中文](ZH-TW-UO-Topic-items#uo-massmove) · [日本語](JA-UO-Topic-items#uo-massmove) · [한국어](KO-UO-Topic-items#uo-massmove)

<a name="uo-massmove-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.MassMove();
void UO.MassMove(object? delay);
void UO.MassMove(object? delay, object? quantity);
void UO.MassMove(object? delay, object? quantity, object? @type);
void UO.MassMove(object? delay, object? quantity, object? @type, object? destination);
void UO.MassMove(object? delay, object? quantity, object? @type, object? destination, object? x, object? y, object? z);
```

Ermöglicht eine einmalige Massenübertragung von Artikeln des ausgewählten Typs. Ziehen Sie nach dem Aktivieren von MassMove ein passendes Element mit der Maus: Der Quellcontainer wird daraus ermittelt. Weitere Artikel dieser Art aus derselben Quelle folgen automatisch. Der dritte Parameter ist TYPE/Grafik, nicht der ID des Elements. Alle Formulare beinhalten das Warten auf die erste manuelle Übertragung; Das explizite Ziel gibt an, wohin es gehen soll.

<a name="uo-massmove-parameter"></a>
### Parameter

- `delay` – Der erste Parameter ist die Verzögerung zwischen Übertragungsanforderungen in Millisekunden, eine Ganzzahl von 0 bis 2147483647. 350 bedeutet 0,35 Sekunden. Mit 0 wird pro Spielframe nicht mehr als ein nächster Carry gesendet. Zu GrabDelay wird keine Verzögerung hinzugefügt. Ein negativer Wert deaktiviert den Modus und löscht die Warteschlange. zum Ausschalten ist eine eindeutige UO.MassMove()-Notation zu bevorzugen.
- `quantity` – Der zweite Parameter ist das TOTAL-Limit einzelner Artikel (Artikel), einschließlich der ersten manuellen Übertragung. Ein Stapel gilt als ein Artikel, unabhängig von der Menge darin. 50 bedeutet bis zu 50 ganze Stapel oder 50 einzelne Artikel. Der Stapel wird bei diesem Limit NICHT geteilt. 0 oder kein Parameter – alle geeigneten Elemente. Negative Werte sind nicht zulässig.
- `type` – Der dritte Parameter ist der Artikeltypcode (Grafik/Typ), die Ganzzahl 0..65535, zum Beispiel 0x0EED oder die Zeichenfolge „0x0EED“ für Gold. Dies ist NICHT serial/ID und NICHT der Name AddObject. 0 oder Abwesenheit bestimmt den Typ bei der ersten manuellen Übertragung. Bei einem expliziten Typ wird die Warteschlange durch Ziehen eines anderen Typs nicht aktiviert; Der Modus wartet weiterhin auf ein passendes Element.
- `destination` – Der vierte Parameter ist der Zweck. Seriennummer der Truhe (Nummer/Hex-String) oder gespeicherter Name AddObject wählt den Behälter aus; X/Y ist ein Ort innerhalb seines Fensters. backpack, self und my wählen den Rucksack des aktuellen Charakters aus, auch mit Koordinaten im Rucksack. ground oder 0 wählt Land aus: X/Y/Z – absolute Position auf der Karte, alle drei Parameter sind erforderlich. lastcontainer – zuletzt geöffneter Behälter; lastobject, lasttarget, lastcorpse, finditem, laststatus sind gültig, wenn sie auf einen verfügbaren Container verweisen. receiving und catchbag wählen den installierten SetCatchBag-Container und, falls nicht installiert, den Rucksack aus. self/my bedeutet hier den Rucksack, obwohl GetX(self) die Position des Charakters anzeigt. Beim Vergleich der Namen wird die Groß-/Kleinschreibung nicht beachtet. Ein unbekannter oder noch nicht festgelegter Name führt zu einer Fehlermeldung, anstatt den Gegenstand auf den Boden fallen zu lassen. Ohne Ziel wird der Standort vom ersten manuellen Zurücksetzen an gespeichert: Sie können die Probe entweder in den Behälter oder auf den Boden legen. Für die Erde wird an die Welt X/Y/Z des ersten Resets erinnert.
- `x` – Fünfter Parameter. Bei einem Container die Koordinate innerhalb des Containers; -1 oder 65535 bedeutet automatische Platzierung. Für Land die absolute Kartenkoordinate, von 0 bis 65535. Für ein Formular ohne X/Y/Z wird -1 in einem expliziten Container verwendet.
- `y` – Sechster Parameter. Für einen Container – die Koordinate innerhalb des Containers, -1/65535 für die automatische Platzierung; für den Boden - die absolute Kartenkoordinate 0..65535. Für ein Formular ohne Koordinaten in einem expliziten Container verwenden Sie -1.
- `z` – Der siebte Parameter ist die Zielhöhe, Ganzzahl -128..127. Der Behälter enthält normalerweise 0; am Boden zeigen die tatsächliche Höhe an. In der Kurzform werden Höhe und X/Y aus der manuellen Übertragung übernommen.

<a name="uo-massmove-rückgabewert"></a>
### Rückgabewert

void: kein Wert. MassMove aktivieren bedeutet, das manuelle Warten auf Übertragungen zu aktivieren. Die Gesamtzeile gibt die Anzahl der einzelnen Artikel an, für die Anfragen gesendet wurden, einschließlich des ersten Artikels. Ein Stapel gilt als ein Gegenstand; Das Ergebnis bestätigt nicht die Annahme jeder Anfrage durch den Server.

<a name="uo-massmove-verhalten"></a>
### Verhalten

- Formulare mit den Argumenten 0, 1, 2, 3, 4 und 7 werden registriert. X/Y/Z werden nur gemeinsam angegeben. Formulare mit den Argumenten 5, 6 oder 8 werden nicht unterstützt. Reihenfolge: Verzögerung, Menge, type, Ziel, x, y, z.
- Aktivieren Sie den VOR-Mauserfassungsmodus. Die erste manuelle Übertragung gilt als ein Element: Der Stapel von 1000 wird vollständig übertragen und belegt nur einen Platz ab dem Limit 50. Der aktivierte Modus nimmt vollständige Stapel ohne einen geteilten Dialog auf. Wenn ein Teil des Stapels vor der Aufnahme genommen wurde, wird die Übertragung abgelehnt: Legen Sie den Teil zurück und beginnen Sie erneut.
- Eine Aktivierung bezieht sich auf eine manuelle Übertragung. Nach der Auswahl einer Probe wird der Auswahlmodus ausgeschaltet; Die verbleibende Warteschlange wird automatisch verarbeitet. Ein normaler Aufruf von MoveItem aus einem anderen Skript zählt nicht als manuelle Probenauswahl.
- Der Grafiktyp wird verglichen. Die Farbe wird in diesem Befehl nicht gefiltert. Es werden nur die direkten Inhalte des Quellcontainers verarbeitet; Die beiliegenden Beutel lassen sich nicht öffnen. Neue Elemente, die nach dem Erstellen der Warteschlange angezeigt werden, werden dieser nicht hinzugefügt. Wenn die Probe auf dem Boden lag, werden geladene Objekte gleicher Art im Einfangradius berücksichtigt.
- Die Menge ist die Obergrenze der Anfragen. Der Befehl wiederholt nicht automatisch Übertragungen, die vom Server abgelehnt wurden. Wenn der Server ausfällt, das Ziel nicht verfügbar ist, der Charakter stirbt oder der nächste Gegenstand nicht genommen werden kann, wird der Vorgang abgebrochen. Wenn der Cursor beschäftigt ist, wartet die Warteschlange bis zu 5 Sekunden, bis sie frei wird.
- UO.MassMove() schaltet den Modus aus und löscht die verbleibende Warteschlange. UO.TerminateAll() und das Verlassen des Zeichens brechen es ebenfalls ab. Eine bereits gesendete Anfrage wird durch einen Abbruch nicht zurückgesetzt. Die Warteschlange wird vom Client ausgeführt, nachdem der Befehl zurückgegeben wurde. Die nächste Zeile des Skripts bedeutet nicht, dass der Server die Übertragung bereits abgeschlossen hat.
- Um verschiedene Arten von Inhalten vollständig zu migrieren, verwenden Sie EmptyContainer. Um einen bestimmten Gegenstand zu tragen – MoveItem. Die acht Argumente Quelle, type, Farbe, Ziel, x, y, z, Verzögerung beziehen sich auf MoveItems, nicht auf MassMove.
- Wiederholtes korrektes Aufrufen desselben Befehls, während der Modus noch auf das erste Ziehen mit der Maus wartet, schaltet das Warten ab: Deaktivieren MassMove/MassPriceMove erscheint direkt im Spielfenster. Beim nächsten Anruf wird der Modus wieder aktiviert. Verwenden Sie nach der ersten Übertragung das Formular ohne Argumente, um die verbleibende Warteschlange zu stoppen. Bereits gesendete Anfragen werden nicht zurückgesetzt.

<a name="uo-massmove-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-massmove-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.MassMove");
UO.MassMove(350, 0);
```

<a name="uo-massmove-1-mausübertragung-ohne-beschränkung-der-anzahl-aktivieren--direktes-skript"></a>
#### 1. Mausübertragung ohne Beschränkung der Anzahl aktivieren – direktes Skript

**Parameter und Ablauf:**

- Verzögerung=350: Die nächsten Anfragen liegen mindestens 350 ms auseinander. Menge=0: Es gibt keine obere Benutzergrenze.
- type, Ziel und X/Y/Z werden nicht übertragen. Nachdem Sie MassMove aktiviert haben, ziehen Sie die Probe aus dem Beutel zur Truhe: Der Typ und die Quelle werden ihr entnommen, das Ziel ist der Ablageort.
- Wenn es sich bei der Probe um Gold handelt, werden die geladenen Goldstapel desselben Originalbehälters verschoben. Elemente anderer Art bleiben erhalten. Print erläutert nur die anschließende manuelle Aktion.

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

<a name="uo-massmove-2-50-ganze-stapel-von-100-übertragen--skriptfunktion"></a>
#### 2. 50 ganze Stapel von 100 übertragen – Skriptfunktion

**Parameter und Ablauf:**

- Verzögerung setzt 350 ms. total wird an den zweiten Mengenparameter übergeben und beschränkt den GESAMTEN Vorgang 50 auf einzelne Artikel.
- Wenn die Quelle 100 Stacks desselben Typs enthält, werden 50 ganze Stacks übertragen: der erste manuelle und ein weiterer 49. Each stack may contain a different amount; it does not affect the counter. Handelt es sich um Einzelposten, werden 50 Einzelposten übertragen.
- Es gibt keine weiteren Möglichkeiten: Die erste Erfassung und Zuordnung werden nach dem Aufruf mit der Maus ausgewählt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var delay = 350;
    var total = 50;
    UO.MassMove(delay, total);
    return null;
}
```

<a name="uo-massmove-3-wählen-sie-die-goldsorte-aus-und-stellen-sie-die-truhe-im-voraus-ein--szenarioklasse"></a>
#### 3. Wählen Sie die Goldsorte aus und stellen Sie die Truhe im Voraus ein – Szenarioklasse

**Parameter und Ablauf:**

- goldType – TYPE Gold, nicht ID ein separater Stapel. AddObject speichert serial der Truhe in der Truhe; Ersetzen Sie 0x40005678 durch Ihr ID.
- Verzögerung=350 ms, Menge=50 einzelne Artikel, type=0x0EED, Ziel=Truhe. Das Limit umfasst den ersten Stapel und nicht mehr als 49; das Ganze.
- x=-1 und y=-1 legen die automatische Platzierung in der Brust fest, z=0. Dies sind alles sieben Parameter.
- Die Warteschlange beginnt, nachdem Sie das Gold manuell gezogen haben. Seine Originaltasche wird zur Quelle. Eine explizite Truhe ersetzt den Ort zum Zurücksetzen der Maus; Ein Element eines anderen Typs startet die Warteschlange nicht.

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
        var goldType = "0x0EED";
        UO.AddObject("chest", "0x40005678");
        UO.MassMove(350, 50, goldType, "chest", -1, -1, 0);
        UO.Print("Now drag one gold stack from the source bag");
        return null;
    }
}
```

<a name="uo-massmove-4-wählen-sie-eine-probe-mit-der-maus-aus-aber-legen-sie-den-grund-im-voraus-fest--direktes-skript"></a>
#### 4. Wählen Sie eine Probe mit der Maus aus, aber legen Sie den Grund im Voraus fest – direktes Skript

**Parameter und Ablauf:**

- Verzögerung=350 ms, Menge=0 – alle geeigneten Elemente. type=0 übernimmt den Typ aus der zukünftigen manuellen Übertragung.
- Destination=0 bedeutet Land, daher ist das vollständige Tripel x,y,z gegeben. GetX/GetY/GetZ gibt hier die aktuelle Position des Zeichens zurück.
- Nach dem Aufruf können Sie die Probe mit der Maus aufnehmen und ablegen. Der Befehl sendet es und andere passende Elemente an die angegebenen Koordinaten, auch wenn sich die Maus über dem Container befindet. Der Server prüft die Verfügbarkeit von Grundstücken.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
UO.MassMove(350, 0, 0, 0, x, y, z);
```

<a name="uo-massmove-5-verschieben-sie-bis-zu-zehn-gegenstände-eines-bekannten-typs-in-einen-rucksack--skriptfunktion"></a>
#### 5. Verschieben Sie bis zu zehn Gegenstände eines bekannten Typs in einen Rucksack – Skriptfunktion

**Parameter und Ablauf:**

- Verzögerung=500 — eine halbe Sekunde; Menge=10 – zehn einzelne Artikel/Stapel für den gesamten Vorgang.
- type=0x0F7A – Grafiktyp des Elements. Bitte geben Sie Ihren Typ an; Seriennummer der Form 0x40001234 ist hier nicht zulässig.
- Ziel=backpack – Rucksack des Charakters. Die Koordinaten werden nicht übertragen, daher werden darin x=-1, y=-1, z=0 verwendet.
- Die Quelle wird ausgewählt, indem zunächst manuell ein passender Artikel übertragen wird. Wenn es sich bei der Quelle bereits um einen Rucksack handelt, wählen Sie für den praktischen Transport eine andere Quellentasche.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MassMove(500, 10, "0x0F7A", "backpack");
    UO.Print("Drag one matching item from the source chest");
    return null;
}
```

<a name="uo-massmove-6-wählen-sie-einen-platz-in-einer-truhe-basierend-auf-einem-bereits-liegenden-gegenstand-aus--szenarioklasse"></a>
#### 6. Wählen Sie einen Platz in einer Truhe basierend auf einem bereits liegenden Gegenstand aus – Szenarioklasse

**Parameter und Ablauf:**

- Platzieren Sie den Gegenstand zunächst manuell an der gewünschten Stelle in der Truhe. Der erste AddObject wählt die Truhe selbst aus und speichert sie ID in der Truhe. Der zweite wählt das darin enthaltene Element aus und speichert ID in position_sample.
- GetX/GetY für ein Element in einem Container gibt seine Koordinaten innerhalb dieses Containers zurück. Sie hängen nicht davon ab, wo sich das Brustfenster auf dem Bildschirm befindet.
- Verzögerung=350 ms, Menge=50 ganzzahlige Elemente, type=0 bestimmt durch zukünftige manuelle Übertragung von der Quelle, Ziel=Truhe.
- x und y definieren den ausgewählten Ort innerhalb der Truhe, das letzte z=0. Das position_sample-Objekt dient nur zum Lesen von Koordinaten; Die zu migrierende Quelle und der Typ werden durch die anschließende manuelle Migration bestimmt.
- Ersetzen Sie bei einem Rucksack die Truhe durch backpack oder self. Verwenden Sie für Land ground und Kartenkoordinaten wie UO.GetX(), UO.GetY(), UO.GetZ() ohne Argumente für die aktuelle Position des Charakters.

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
        UO.Print("Select the destination chest");
        UO.AddObject("chest");
        UO.Print("Select an item already at the desired position inside that chest");
        UO.AddObject("position_sample");
        var x = UO.GetX("position_sample");
        var y = UO.GetY("position_sample");
        UO.MassMove(350, 50, 0, "chest", x, y, 0);
        UO.Print("Drag one source item to start the transfer");
        return null;
    }
}
```

<a name="uo-massmove-7-von-der-truhe-bis-zum-boden-mit-der-maus-einen-ort-auswählen--direktes-skript"></a>
#### 7. Von der Truhe bis zum Boden: Mit der Maus einen Ort auswählen – direktes Skript

**Parameter und Ablauf:**

- Verzögerung=350 – mindestens 350 ms zwischen aufeinanderfolgenden Anfragen. Menge=50 – bis zu 50 einzelne Artikel/ganze Stapel, einschließlich einer Probe; Dies sind keine 50-Einheiten aus demselben Stapel.
- Nachdem Sie MassMove aktiviert haben, nehmen Sie den Gegenstand in der offenen Truhe auf und legen Sie ihn mit der Maus auf den Boden. Sein Typ und die ursprüngliche Truhe werden durch das Muster bestimmt; Weltweite X/Y/Z-Ziele werden an der Position dieser Zurücksetzung gespeichert.
- Die restlichen geladenen Gegenstände derselben Art aus dieser Truhe werden an denselben Punkt auf dem Boden geschickt. Der Inhalt von verschachtelten Beuteln und anderen Beuteltypen ist davon nicht betroffen. Ersetzen Sie für alle passenden Artikel 50 durch 0.
- MassMove hat keinen Rückgabewert. Der Vorgang endet nach der Aktivierung des Modus, die Warteschlange arbeitet im Client weiter. Die letzte Nachricht zählt die gesendeten Anfragen, nicht die Serverbestätigungen. Um die verbleibende Warteschlange zu löschen, rufen Sie UO.MassMove() auf.

```csharp
UO.MassMove(350, 50);
UO.Print("Drag one item from the chest onto the ground");
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-massmove-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-massmove-uomassmove--uomassmove"></a>
#### `UO.MassMove()` — `UO.MassMove()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](DE-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="uo-massmove-uomassmovedelay--uomassmoveany"></a>
#### `UO.MassMove(delay)` — `UO.MassMove(Any)`

**Parameter:** `delay` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](DE-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="uo-massmove-uomassmovedelay-quantity--uomassmoveanyany"></a>
#### `UO.MassMove(delay, quantity)` — `UO.MassMove(Any,Any)`

**Parameter:** `delay` (Any), `quantity` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](DE-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="uo-massmove-uomassmovedelay-quantity-type--uomassmoveanyanyany"></a>
#### `UO.MassMove(delay, quantity, type)` — `UO.MassMove(Any,Any,Any)`

**Parameter:** `delay` (Any), `quantity` (Any), `type` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](DE-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="uo-massmove-uomassmovedelay-quantity-type-destination--uomassmoveanyanyanyany"></a>
#### `UO.MassMove(delay, quantity, type, destination)` — `UO.MassMove(Any,Any,Any,Any)`

**Parameter:** `delay` (Any), `quantity` (Any), `type` (Any), `destination` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](DE-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="uo-massmove-uomassmovedelay-quantity-type-destination-x-y-z--uomassmoveanyanyanyanyanyanyany"></a>
#### `UO.MassMove(delay, quantity, type, destination, x, y, z)` — `UO.MassMove(Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `delay` (Any), `quantity` (Any), `type` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](DE-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
