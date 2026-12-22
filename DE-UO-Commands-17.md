# UO-Befehle 17

<a name="entry-api-uo-ishouse"></a>

[Українська](UO-Commands-20#entry-api-uo-ishouse) · [Русский](RU-UO-Commands-20#entry-api-uo-ishouse) · [English](EN-UO-Commands-16#entry-api-uo-ishouse) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ishouse) · [Français](FR-UO-Commands-17#entry-api-uo-ishouse) · [Italiano](IT-UO-Commands-16#entry-api-uo-ishouse) · [Español](ES-UO-Commands-16#entry-api-uo-ishouse) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ishouse) · [日本語](JA-UO-Commands-18#entry-api-uo-ishouse) · [한국어](KO-UO-Commands-17#entry-api-uo-ishouse)

<a name="entry-api-uo-ishouse-uoishouse"></a>
## UO.IsHouse

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-ishouse-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsHouse(object? objID);
```

Überprüft das Multi-Flag für ein geladenes Objekt: ein Haus, ein Schiff oder eine andere Struktur mit mehreren Kacheln.

<a name="entry-api-uo-ishouse-parameter"></a>
### Parameter

- `objID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel.

<a name="entry-api-uo-ishouse-rückgabewert"></a>
### Rückgabewert

int 1 – ein Artikel mit dem Attribut IsMulti. int 0 – ein gewöhnliches Objekt, mobile, ein unbekanntes oder entferntes Objekt. Der Name beschränkt das Ergebnis nicht auf Häuser: Ein Schiff kann auch 1 geben. Das Team gibt keinen Hausbesitzer, keine Region oder kein Gebiet zurück.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-ishouse-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

<a name="entry-api-uo-ishouse-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-ishouse-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsHouse(UO.GetSerial("lasttarget"));
UO.Print("IsHouse: " + Convert.ToString(result));
```

<a name="entry-api-uo-ishouse-1-überprüfen-sie-das-ausgewählte-design--direktes-skript"></a>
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

<a name="entry-api-uo-ishouse-2-trennen-sie-multi-von-regulären-elementen--skriptfunktion"></a>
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

<a name="entry-api-uo-ishouse-3-verwechseln-sie-die-position-des-charakters-nicht-mit-der-hausobjekt-szenarioklasse"></a>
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
<a name="entry-api-uo-ishouse-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-ishouse-uoishouseobjid--uoishouseany"></a>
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


<a name="entry-api-uo-isminetile"></a>

[Українська](UO-Commands-20#entry-api-uo-isminetile) · [Русский](RU-UO-Commands-20#entry-api-uo-isminetile) · [English](EN-UO-Commands-16#entry-api-uo-isminetile) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isminetile) · [Français](FR-UO-Commands-17#entry-api-uo-isminetile) · [Italiano](IT-UO-Commands-16#entry-api-uo-isminetile) · [Español](ES-UO-Commands-16#entry-api-uo-isminetile) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isminetile) · [日本語](JA-UO-Commands-18#entry-api-uo-isminetile) · [한국어](KO-UO-Commands-17#entry-api-uo-isminetile)

<a name="entry-api-uo-isminetile-uoisminetile"></a>
## UO.IsMineTile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isminetile-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsMineTile(object? x, object? y);
```

Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.

<a name="entry-api-uo-isminetile-parameter"></a>
### Parameter

- `x` — int X Zellen der aktuellen Karte; Weltkoordinate, kein Bildschirmpixel.
- `y` — int Y Zellen der aktuellen Karte; Weltkoordinate, kein Bildschirmpixel.

<a name="entry-api-uo-isminetile-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – ein der Bedingung entsprechendes Objekt wurde gefunden; 0 - Es gibt kein solches Objekt oder die Zelle/Karte ist nicht zugänglich.

<a name="entry-api-uo-isminetile-verhalten"></a>
### Verhalten

- AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsMineTile: Statisch/Multi mit StaticFilters.IsRock oder einem Namen, der Höhle, Berg oder Felsen enthält, Groß- und Kleinschreibung wird nicht berücksichtigt.
- Die Prüfung beschreibt lokale Kacheldaten/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

<a name="entry-api-uo-isminetile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isminetile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsMineTile(UO.GetX(), UO.GetY());
UO.Print("IsMineTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-isminetile-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.

```csharp
UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()));
```

<a name="entry-api-uo-isminetile-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsMineTile: Statisch/Multi mit StaticFilters.IsRock oder einem Namen, der Höhle, Berg oder Felsen enthält, Groß- und Kleinschreibung wird nicht berücksichtigt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsMineTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isminetile-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die Prüfung beschreibt lokale Kacheldaten/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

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
        var before = UO.IsMineTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsMineTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isminetile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isminetile-uoisminetilex-y--uoisminetileanyany"></a>
#### `UO.IsMineTile(x, y)` — `UO.IsMineTile(Any,Any)`

**Parameter:** `x` (Any), `y` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.IsMineTile`](DE-Runtime-Helpers-3#helper-3488b2e2badf1f09).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMineTile`](DE-Runtime-Helpers-5#helper-51970045b9265b56): `bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsMineTile(InjectionValue x, InjectionValue y) => bridge.IsMineTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ismovable"></a>

[Українська](UO-Commands-20#entry-api-uo-ismovable) · [Русский](RU-UO-Commands-20#entry-api-uo-ismovable) · [English](EN-UO-Commands-16#entry-api-uo-ismovable) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ismovable) · [Français](FR-UO-Commands-17#entry-api-uo-ismovable) · [Italiano](IT-UO-Commands-16#entry-api-uo-ismovable) · [Español](ES-UO-Commands-17#entry-api-uo-ismovable) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ismovable) · [日本語](JA-UO-Commands-18#entry-api-uo-ismovable) · [한국어](KO-UO-Commands-17#entry-api-uo-ismovable)

<a name="entry-api-uo-ismovable-uoismovable"></a>
## UO.IsMovable

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-ismovable-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsMovable(object? objID);
```

Überprüft lokale Anzeichen der Tragbarkeit eines bekannten Artikels mithilfe der klassischen UO-Auswahlregeln.

<a name="entry-api-uo-ismovable-parameter"></a>
### Parameter

- `objID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel.

<a name="entry-api-uo-ismovable-rückgabewert"></a>
### Rückgabewert

int 1 – Der Gegenstand wird nicht entfernt, nicht mehrfach und nicht durch die lokale Gewichts-/Beweglichkeitsregel für Gegenstände auf dem Boden blockiert. int 0 - mobile, mehrfach, unbekanntes/entferntes Objekt oder blockiertes Objekt am Boden. 1 garantiert keinen erfolgreichen Drag/MoveItem: Bereich, Zugriff, Cursorstatus und endgültige Serverentscheidung werden separat geprüft.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-ismovable-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Am Boden gilt ein Gegenstand als gesperrt, wenn das Gewicht seines Kacheldateneintrags größer als 90 ist und das Flag „Movable server“ fehlt. Für Gewichte 90 und kleiner ist dieses Flag nicht erforderlich.
- Innerhalb eines Containers gilt die Regel, einen Gegenstand auf dem Boden zu blockieren, nicht. Die Gewichtung der Kacheldaten ist hier ein Dienstattribut, nicht GetQuantity und nicht die aktuelle Gewichtung des Zeichens.
- Andere Kundendokumentationen können abweichende Gewichtsbeschreibungen enthalten. Dies beschreibt die eigentliche Regel GameActions.PickUp dieses Clients.

<a name="entry-api-uo-ismovable-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-ismovable-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsMovable(UO.GetSerial("lastobject"));
UO.Print("IsMovable: " + Convert.ToString(result));
```

<a name="entry-api-uo-ismovable-1-überprüfen-sie-das-letzte-element-ohne-es-zu-verschieben--direktes-skript"></a>
#### 1. Überprüfen Sie das letzte Element, ohne es zu verschieben – direktes Skript

**Parameter und Ablauf:**

- Artikel – serial des zuletzt verwendeten Artikels. Die Anzahl der beweglichen Dinge ist nicht ihre Menge.
- Das Beispiel holt nichts ab und sendet nichts an den Server.

```csharp
var item = UO.GetSerial("lastobject");
var movable = UO.IsMovable(item);
UO.Print("Locally movable 1/0: " + Convert.ToString(movable));
```

<a name="entry-api-uo-ismovable-2-schätzen-sie-das-vorzeichen-und-den-abstand-getrennt-ab--eine-skriptfunktion"></a>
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

<a name="entry-api-uo-ismovable-3-überprüfen-sie-den-gesamten-gefundenen-stack--skriptklasse"></a>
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
<a name="entry-api-uo-ismovable-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-ismovable-uoismovableobjid--uoismovableany"></a>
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


<a name="entry-api-uo-ismoving"></a>

<a name="entry-api-uo-ismoving-uoismoving"></a>
## UO.IsMoving

[Українська](UO-Topic-movement#uo-ismoving) · [Русский](RU-UO-Topic-movement#uo-ismoving) · [English](EN-UO-Topic-movement#uo-ismoving) · [Deutsch](DE-UO-Topic-movement#uo-ismoving) · [Français](FR-UO-Topic-movement#uo-ismoving) · [Italiano](IT-UO-Topic-movement#uo-ismoving) · [Español](ES-UO-Topic-movement#uo-ismoving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-ismoving) · [日本語](JA-UO-Topic-movement#uo-ismoving) · [한국어](KO-UO-Topic-movement#uo-ismoving)

<a name="entry-api-uo-ismoving-uo-ismoving-c-signaturen"></a>
<a name="entry-api-uo-ismoving-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsMoving();
```

Liest die aktuelle Bewegung der Spielfigur auf der Client-Karte.

<a name="entry-api-uo-ismoving-uo-ismoving-parameter"></a>
<a name="entry-api-uo-ismoving-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-ismoving-uo-ismoving-rückgabewert"></a>
<a name="entry-api-uo-ismoving-rückgabewert"></a>
### Rückgabewert

Gibt eine Ganzzahl zurück. `1` steht für einen Schritt zu einem anderen Feld. `0` steht für Stillstand, Drehen auf der Stelle oder Warten auf die Routenberechnung.

Im Skripteditor sind `UO.IsMoving() == 1` und `UO.IsMoving() == true` gleichwertig. Das gilt auch für `UO.IsMoving() == 0` und `UO.IsMoving() == false`.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-ismoving-uo-ismoving-verhalten"></a>
<a name="entry-api-uo-ismoving-verhalten"></a>
### Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-ismoving-uo-ismoving-eigenständige-c-skripte"></a>
<a name="entry-api-uo-ismoving-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-ismoving-uo-ismoving-einfaches-beispiel"></a>
<a name="entry-api-uo-ismoving-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsMoving();
UO.Print("IsMoving: " + Convert.ToString(result));
```

<a name="entry-api-uo-ismoving-uo-ismoving-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
<a name="entry-api-uo-ismoving-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv – Nummer 1 oder 0; Der Nachrichtentext dient als Beispiel für die Verzweigungsverarbeitung.
- Gibt eine Ganzzahl zurück. `1` steht für einen Schritt zu einem anderen Feld. `0` steht für Stillstand, Drehen auf der Stelle oder Warten auf die Routenberechnung.

```csharp
var active = UO.IsMoving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ismoving-uo-ismoving-2-die-überprüfung-der-anwesenheit-eines-zeichens-ist-eine-funktion-des-skripts"></a>
<a name="entry-api-uo-ismoving-2-die-überprüfung-der-anwesenheit-eines-zeichens-ist-eine-funktion-des-skripts"></a>
#### 2. Die Überprüfung der Anwesenheit eines Zeichens ist eine Funktion des Skripts

**Parameter und Ablauf:**

- Der Befehl hat kein Objektargument: Auch nach Exists(self) liest er nur seinen eigenen Zustand.
- Exists(self) prüft die Auslastung des Spielers getrennt von der angeforderten Flagge. Zwischen den Schecks kann sich die Welt verändern.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.IsMoving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ismoving-uo-ismoving-3-bemerken-sie-zustandsänderungen-ohne-endlos-warten-zu-müssen--skriptklasse"></a>
<a name="entry-api-uo-ismoving-3-bemerken-sie-zustandsänderungen-ohne-endlos-warten-zu-müssen--skriptklasse"></a>
#### 3. Bemerken Sie Zustandsänderungen, ohne endlos warten zu müssen – Skriptklasse

**Parameter und Ablauf:**

- Die beiden Aufrufe ohne Argumente lauten self; UO.Wait(500) – eine halbe Sekunde pausieren.
- Es werden zwei Flag-Snapshots verglichen. Übergänge zwischen den Aufnahmen können übersprungen werden; Es handelt sich nicht um ein Abonnement für alle Serverereignisse.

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
        var before = UO.IsMoving();
        await Delay(500);
        var after = UO.IsMoving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ismoving-uo-ismoving-implementierung-des-befehls"></a>
<a name="entry-api-uo-ismoving-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-ismoving-uo-ismoving-uoismoving--uoismoving"></a>
<a name="entry-api-uo-ismoving-uoismoving--uoismoving"></a>
#### `UO.IsMoving()` — `UO.IsMoving()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.IsMoving`](DE-Runtime-Helpers-3#helper-3926f7f50155d8c9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](DE-Runtime-Helpers-F#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsMoving() => bridge.IsMoving();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-ismoving-uo-isrunning"></a>


<a name="entry-api-uo-isnpc-explicit"></a>

[Українська](UO-Commands-20#entry-api-uo-isnpc-explicit) · [Русский](RU-UO-Commands-20#entry-api-uo-isnpc-explicit) · [English](EN-UO-Commands-16#entry-api-uo-isnpc-explicit) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isnpc-explicit) · [Français](FR-UO-Commands-17#entry-api-uo-isnpc-explicit) · [Italiano](IT-UO-Commands-17#entry-api-uo-isnpc-explicit) · [Español](ES-UO-Commands-17#entry-api-uo-isnpc-explicit) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isnpc-explicit) · [日本語](JA-UO-Commands-18#entry-api-uo-isnpc-explicit) · [한국어](KO-UO-Commands-17#entry-api-uo-isnpc-explicit)

<a name="entry-api-uo-isnpc-explicit-uoisnpc"></a>
## UO.IsNPC

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isnpc-explicit-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsNPC(object? objID);
```

Prüft den geladenen mobile gegen den explizit übergebenen serial.

<a name="entry-api-uo-isnpc-explicit-parameter"></a>
### Parameter

- `objID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, Laststatus, Finditem, Lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Nur bei IsNpc ist auch eine Form ohne Argumente registriert: self wird verwendet.

<a name="entry-api-uo-isnpc-explicit-rückgabewert"></a>
### Rückgabewert

int 1 - geladen, nicht gelöscht mobile. int 0 – ein unbekanntes Objekt serial oder ein entferntes Objekt. Der Name IsNPC bedeutet nicht „nur Nicht-Spieler-Charakter“: Auch der eigene Charakter und andere Spieler geben 1.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-isnpc-explicit-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Der Spielmanager behandelt IsNpc und IsNPC als gleichnamige Varianten; Verwenden Sie im C#-Quellcode die genaue Schreibweise der öffentlichen Form. Dieses Ergebnis kann den Spieler nicht zuverlässig von NPC unterscheiden; Die Regeln für diese Unterscheidung hängen vom Server ab.

In C# wird bei den Zeichen des Namens die Groß-/Kleinschreibung beachtet: UO.IsNPC erfordert ein Argument; die Form UO.IsNpc() ohne Argumente wählt self aus. Beide Namen suchen nach mobile, einschließlich Spielern, und nicht ausschließlich nach NPC.

<a name="entry-api-uo-isnpc-explicit-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isnpc-explicit-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsNPC(UO.Self());
UO.Print("IsNPC: " + Convert.ToString(result));
```

<a name="entry-api-uo-isnpc-explicit-1-überprüfen-sie-serial-ihres-eigenen-charakters--direktes-skript"></a>
#### 1. Überprüfen Sie serial Ihres eigenen Charakters – direktes Skript

**Parameter und Ablauf:**

- Diese C#-Form erfordert ein Argument. Eigener Charakter gibt auch 1; Dies ist ein Test von mobile und nicht ausschließlich von NPC.

```csharp
int mobile = UO.IsNPC(UO.Self());
UO.Print($"Self is a loaded mobile: {mobile != 0}");
```

<a name="entry-api-uo-isnpc-explicit-2-vor-dem-auslesen-der-koordinaten-das-geladene-ziel-auswählen--skriptfunktion"></a>
#### 2. Vor dem Auslesen der Koordinaten das geladene Ziel auswählen – Skriptfunktion

**Parameter und Ablauf:**

- Die Seriennummer wird von lasttarget übernommen. Koordinaten werden nur gelesen, wenn dem Client mobile bekannt ist.

```csharp
return  RunScenario();
 object? RunScenario()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.IsNPC(target) == 0)
        return false;
    UO.Print($"Mobile coordinates: {UO.GetX(target)}, {UO.GetY(target)}, {UO.GetZ(target)}");
    return true;
    return null;
}
```

<a name="entry-api-uo-isnpc-explicit-3-vergleichen-sie-charakter-und-rucksack--szenarioklasse"></a>
#### 3. Vergleichen Sie Charakter und Rucksack – Szenarioklasse

**Parameter und Ablauf:**

- Der Charakter, der die Welt betritt, ist mobile und der Rucksack ist ein Gegenstand. Das Ergebnis bezieht sich auf den Moment der lokalen Lektüre.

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
        int character = UO.IsNPC(UO.Self());
        int bag = UO.IsNPC(UO.Backpack());
        UO.Print($"Character mobile flag: {character}; backpack mobile flag: {bag}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isnpc-explicit-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isnpc-explicit-uoisnpcobjid--uoisnpcany"></a>
#### `UO.IsNPC(objID)` — `UO.IsNPC(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-4f9734a5644faf2e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](DE-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "isnpc": return new InjectionValue(bridge.IsNpc(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isnpc"></a>

[Українська](UO-Commands-20#entry-api-uo-isnpc) · [Русский](RU-UO-Commands-20#entry-api-uo-isnpc) · [English](EN-UO-Commands-16#entry-api-uo-isnpc) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isnpc) · [Français](FR-UO-Commands-17#entry-api-uo-isnpc) · [Italiano](IT-UO-Commands-17#entry-api-uo-isnpc) · [Español](ES-UO-Commands-17#entry-api-uo-isnpc) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isnpc) · [日本語](JA-UO-Commands-18#entry-api-uo-isnpc) · [한국어](KO-UO-Commands-17#entry-api-uo-isnpc)

<a name="entry-api-uo-isnpc-uoisnpc"></a>
## UO.IsNpc

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isnpc-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsNpc();
int UO.IsNpc(object? id);
int UO.IsNPC(object? objID);
```

<a name="entry-api-uo-isnpc-parameter"></a>
### Parameter

- `id` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, Laststatus, Finditem, Lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Nur bei IsNpc ist auch eine Form ohne Argumente registriert: self wird verwendet.

<a name="entry-api-uo-isnpc-rückgabewert"></a>
### Rückgabewert

int 1 - geladen, nicht gelöscht mobile. int 0 – ein unbekanntes Objekt serial oder ein entferntes Objekt. Der Name IsNPC bedeutet nicht „nur Nicht-Spieler-Charakter“: Auch der eigene Charakter und andere Spieler geben 1.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-isnpc-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Der Spielmanager behandelt IsNpc und IsNPC als gleichnamige Varianten; Verwenden Sie im C#-Quellcode die genaue Schreibweise der öffentlichen Form. Dieses Ergebnis kann den Spieler nicht zuverlässig von NPC unterscheiden; Die Regeln für diese Unterscheidung hängen vom Server ab.

<a name="entry-api-uo-isnpc-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isnpc-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsNpc();
UO.Print("IsNpc: " + Convert.ToString(result));
```

<a name="entry-api-uo-isnpc-1-testen-sie-ihren-eigenen-charakter--direktes-drehbuch"></a>
#### 1. Testen Sie Ihren eigenen Charakter – direktes Drehbuch

**Parameter und Ablauf:**

- Die Form ohne Argumente wählt self aus. Das Ergebnis 1/0 ist nicht serial und unterscheidet NPC nicht vom Spieler.

```csharp
int mobile = UO.IsNpc();
if (mobile != 0) UO.Print("Self is a loaded mobile");
```

<a name="entry-api-uo-isnpc-2-die-unterscheidung-zwischen-mobile-objekt-und-unbekanntem-ziel-ist-eine-funktion-des-skripts"></a>
#### 2. Die Unterscheidung zwischen mobile, Objekt und unbekanntem Ziel ist eine Funktion des Skripts

**Parameter und Ablauf:**

- lasttarget vorwählen. Zunächst wird die Beladung des Objekts überprüft; Die mobile-Klassifizierung definiert nicht seine Feindseligkeit.

```csharp
return  RunScenario();
 object? RunScenario()
{
    string target = UO.GetSerial("lasttarget");
    if (UO.Exists(target) == 0)
        UO.Print("Target is not loaded");
    else
        UO.Print(UO.IsNpc(target) != 0 ? "Mobile: NPC or player" : "Loaded item");
    return null;
}
```

<a name="entry-api-uo-isnpc-3-lesetreffer-die-dem-client-nur-aus-der-skriptklasse-mobile-bekannt-sind"></a>
#### 3. Lesetreffer, die dem Client nur aus der Skriptklasse mobile bekannt sind

**Parameter und Ablauf:**

- Die Treffer anderer Personen können vom Server normalisiert werden. Bei der Prüfung wird nicht nach dem vollständigen Status gefragt.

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
        string target = UO.GetSerial("lasttarget");
        if (UO.IsNpc(target) != 0)
            UO.Print($"Known hits: {UO.GetHP(target)}/{UO.GetMaxHP(target)}");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isnpc-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isnpc-uoisnpc--uoisnpc"></a>
#### `UO.IsNpc()` — `UO.IsNpc()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](DE-Runtime-Helpers-C#helper-cced734cec54aba1).
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](DE-Runtime-Helpers-1#helper-1c54dea33128cbd9): `IsNpc(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsNpc() => IsNpc(bridge.Self);
```

<a name="entry-api-uo-isnpc-uoisnpcid--uoisnpcinteger"></a>
#### `UO.IsNpc(id)` — `UO.IsNpc(Integer)`

**Parameter:** `id` (Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](DE-Runtime-Helpers-1#helper-1c54dea33128cbd9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsNpc`](DE-Runtime-Helpers-0#helper-00a76c3e63d68c20): `bridge.IsNpc(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(int id) => bridge.IsNpc(id);
```

<a name="entry-api-uo-isnpc-uoisnpcid--uoisnpcstring"></a>
#### `UO.IsNpc(id)` — `UO.IsNpc(String)`

**Parameter:** `id` (Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](DE-Runtime-Helpers-9#helper-98435102d41d37e9).
- [`InjectionScript.Runtime.InjectionApiUO.IsNpc`](DE-Runtime-Helpers-1#helper-1c54dea33128cbd9): `IsNpc(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsNpc(string id) => IsNpc(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isobjectexists"></a>

[Українська](UO-Commands-20#entry-api-uo-isobjectexists) · [Русский](RU-UO-Commands-20#entry-api-uo-isobjectexists) · [English](EN-UO-Commands-16#entry-api-uo-isobjectexists) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isobjectexists) · [Français](FR-UO-Commands-17#entry-api-uo-isobjectexists) · [Italiano](IT-UO-Commands-17#entry-api-uo-isobjectexists) · [Español](ES-UO-Commands-17#entry-api-uo-isobjectexists) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isobjectexists) · [日本語](JA-UO-Commands-18#entry-api-uo-isobjectexists) · [한국어](KO-UO-Commands-17#entry-api-uo-isobjectexists)

<a name="entry-api-uo-isobjectexists-uoisobjectexists"></a>
## UO.IsObjectExists

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isobjectexists-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsObjectExists(object? objID);
```

Überprüft das Vorhandensein eines nicht gelöschten Objekts in der lokalen Welt des Clients.

<a name="entry-api-uo-isobjectexists-parameter"></a>
### Parameter

- `objID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel.

<a name="entry-api-uo-isobjectexists-rückgabewert"></a>
### Rückgabewert

int 1 - serial löst sich jetzt in geladenes Element oder mobile auf. int 0 – Das Objekt ist dem Client unbekannt, gelöscht oder der Alias ​​ist nicht festgelegt. Dies ist keine Serverantwort über die Existenz eines Objekts: Ein Element außerhalb des sichtbaren Bereichs kann auf dem Server vorhanden sein und hier 0 geben.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-isobjectexists-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

<a name="entry-api-uo-isobjectexists-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isobjectexists-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsObjectExists("backpack");
UO.Print("IsObjectExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-isobjectexists-1-überprüfen-sie-ob-ein-rucksack-verfügbar-ist--direktes-skript"></a>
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

<a name="entry-api-uo-isobjectexists-2-gespeicherte-serial-erneut-prüfen--skriptfunktion"></a>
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

<a name="entry-api-uo-isobjectexists-3-unterscheiden-sie-die-id-formatierung-von-der-objektpräsenz--skriptklasse"></a>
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
<a name="entry-api-uo-isobjectexists-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isobjectexists-uoisobjectexistsobjid--uoisobjectexistsany"></a>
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


<a name="entry-api-uo-isonline"></a>

[Українська](UO-Commands-20#entry-api-uo-isonline) · [Русский](RU-UO-Commands-20#entry-api-uo-isonline) · [English](EN-UO-Commands-16#entry-api-uo-isonline) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isonline) · [Français](FR-UO-Commands-17#entry-api-uo-isonline) · [Italiano](IT-UO-Commands-17#entry-api-uo-isonline) · [Español](ES-UO-Commands-17#entry-api-uo-isonline) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isonline) · [日本語](JA-UO-Commands-18#entry-api-uo-isonline) · [한국어](KO-UO-Commands-17#entry-api-uo-isonline)

<a name="entry-api-uo-isonline-uoisonline"></a>
## UO.IsOnline

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isonline-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsOnline();
```

Überprüft, ob sich die aktuelle Sitzung in der Spielwelt befindet und ob ihre Spielverbindung geöffnet ist. Verwenden Sie es vor einer Charakteraktion oder während Sie auf den Eintritt warten.

<a name="entry-api-uo-isonline-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-isonline-rückgabewert"></a>
### Rückgabewert

int. 1 - es gibt gleichzeitig einen Spieler, eine geladene Karte und einen aktiven Spielsockel; sonst 0. Ein geöffnetes Client-Fenster, eine Zeichenliste oder eine TCP-Verbindung in der Anmeldephase bedeuten nicht 1. Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Ergebnis prüfen != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-isonline-verhalten"></a>
### Verhalten

- Es gibt keine Parameter: serial, type, Charaktername und IP können nicht übertragen werden. UO.Online(), UO.Connected() und UO.IsOnline() überprüfen dasselbe. Dies ist der Status des jeweiligen Sitzungseigentümers, nicht eines anderen Managerprofils.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

<a name="entry-api-uo-isonline-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isonline-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsOnline();
UO.Print("IsOnline: " + Convert.ToString(result));
```

<a name="entry-api-uo-isonline-1-führe-die-spielfertigkeit-nicht-offline-aus--direktes-skript"></a>
#### 1. Führe die Spielfertigkeit nicht offline aus – direktes Skript

**Parameter und Ablauf:**

- false entspricht 0. Return beendet Main zu UseSkill. Verstecken ist der einzige Parameter von UseSkill, dem Namen der Fertigkeit. Bei 1 fordert das Skript nur zur Nutzung des Skills auf; Das Ergebnis hängt vom Status des Charakters und des Servers ab.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

```csharp
if (Truth(Truth(UO.IsOnline()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isonline-2-verbindung-anfordern-wenn-keine-verbindung-besteht--skriptfunktion"></a>
#### 2. Verbindung anfordern, wenn keine Verbindung besteht – Skriptfunktion

**Parameter und Ablauf:**

- Beim Vergleich mit 0 wird die aktuelle Verbindung überprüft, nicht die Einstellung für die automatische Wiederverbindung. Connect ohne Argumente verwendet die gespeicherten Einstellungen und wartet nicht, bis die Anmeldung abgeschlossen ist. Das Wiederholen eines Befehls während einer bereits gestarteten Anmeldung sollte keine zweite Sitzung erzeugen.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isonline-3-warten-sie-bis-die-welt-mit-zeitlimit-bereit-ist--szenarioklasse"></a>
#### 3. Warten Sie, bis die Welt mit Zeitlimit bereit ist – Szenarioklasse

**Parameter und Ablauf:**

- WaitForWorld(timeoutMs) ist eine vollständig angezeigte benutzerdefinierte Funktion, kein integrierter Befehl. 5000 – Budget in ms, UO.Wait(50) – Prüfintervall. Ein negativer Wert ergibt false; 0 erlaubt nur eine vorgefertigte Welt. Timer misst Sekunden, daher wird die Differenz mit 1000 multipliziert. Autopause muss vorher ausgeschaltet werden, andernfalls wird Main beendet. Die Funktion ruft Connect nicht auf und bricht die gestartete Eingabe nicht ab, wenn die Zeit abgelaufen ist.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.IsOnline())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isonline-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isonline-uoisonline--uoisonline"></a>
#### `UO.IsOnline()` — `UO.IsOnline()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.IsOnline`](DE-Runtime-Helpers-E#helper-e487a1d4bacc6e0f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](DE-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsOnline() => bridge.IsOnline();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isparalysed"></a>

[Українська](UO-Commands-20#entry-api-uo-isparalysed) · [Русский](RU-UO-Commands-20#entry-api-uo-isparalysed) · [English](EN-UO-Commands-16#entry-api-uo-isparalysed) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isparalysed) · [Français](FR-UO-Commands-17#entry-api-uo-isparalysed) · [Italiano](IT-UO-Commands-17#entry-api-uo-isparalysed) · [Español](ES-UO-Commands-17#entry-api-uo-isparalysed) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isparalysed) · [日本語](JA-UO-Commands-18#entry-api-uo-isparalysed) · [한국어](KO-UO-Commands-17#entry-api-uo-isparalysed)

<a name="entry-api-uo-isparalysed-uoisparalysed"></a>
## UO.IsParalysed

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isparalysed-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsParalysed();
int UO.IsParalysed(object? value);
```

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.

<a name="entry-api-uo-isparalysed-parameter"></a>
### Parameter

- `value` – Optional serial/ID mobile: Zahl, Hexadezimalzeichenfolge, self, lasttarget oder ein anderer Standardobjektname oder AddObject-Name. Dies ist nicht graphic/type. Ohne Argument wird self verwendet. Unbekannter Name wird in 0 aufgelöst; Ziel öffnet sich nicht.

<a name="entry-api-uo-isparalysed-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – geladen mobile hat Flag IsParalyzed; 0 (Bedingung nicht erfüllt) – kein Flag, mobile unbekannt, gelöscht oder das Objekt ist ein Element. Dies ist keine Zeit der Lähmung und garantiert nicht die Bewegungsfähigkeit mit dem Ergebnis 0.

<a name="entry-api-uo-isparalysed-verhalten"></a>
### Verhalten

- Verwenden Sie Paralyzed, um die Lähmungsflagge zu überprüfen. Die Varianten Is/Get, GetParalisa, Frozen und GetLocked lesen das gleiche Flag.
- Der Befehl liest nur lokale Daten. Es wendet keine Lähmung an oder entfernt sie, wartet nicht auf deren Ende und sendet keine Aktualisierungsanforderung an den Server.
- Das Ergebnis dieses Befehls ist vom Typ int: Verwenden Sie if (Wert != 0) oder if (Wert == 0). Direkte Vergleiche mit true/false und if (value) in C# sind nicht zulässig. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

<a name="entry-api-uo-isparalysed-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isparalysed-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsParalysed();
UO.Print("IsParalysed: " + Convert.ToString(result));
```

<a name="entry-api-uo-isparalysed-1-testen-sie-sich-selbst-über-true--direktskript"></a>
#### 1. Testen Sie sich selbst über true – Direktskript

**Parameter und Ablauf:**

- Leere Klammern wählen self. Der Staat speichert einen Schnappschuss der Flagge. true ist die numerische Konstante 1.
- Ein Ergebnis von false schließt eine Wand, mangelnde Ausdauer oder einen anderen Grund für das Anhalten nicht aus.

```csharp
var state = UO.IsParalysed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isparalysed-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- target speichert die Hex-Zeichenfolge serial des letzten Ziels. IsNpc prüft, ob es sich um den geladenen mobile handelt, einschließlich der Spieler.
- Der Befehl mit dem Argument lautet Ziel. Sie wählt keinen neuen Charakter und ändert auch nicht lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsParalysed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isparalysed-3-begrenzte-wartezeit-bis-zur-beseitigung-der-lähmung--szenarioklasse"></a>
#### 3. Begrenzte Wartezeit bis zur Beseitigung der Lähmung – Szenarioklasse

**Parameter und Ablauf:**

- Nicht mehr als 10 Pausen für 100 ms. Jeder Aufruf ohne Argument liest self erneut.
- Nach der Schleife wird die Anwesenheit von self separat überprüft. Dies ist eine Beobachtung für etwa eine Sekunde plus die Ausführung von Befehlen und keine garantierte Beseitigung der Lähmung.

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
        var attempts = 0;
        while (Truth(Truth(UO.IsParalysed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsParalysed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isparalysed-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isparalysed-uoisparalysed--uoisparalysed"></a>
#### `UO.IsParalysed()` — `UO.IsParalysed()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalysed]`](DE-Runtime-Helpers-A#helper-a91c321795602930).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-1#helper-1fb103c9689c01b3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](DE-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](DE-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isparalysed-uoisparalysedvalue--uoisparalysedany"></a>
#### `UO.IsParalysed(value)` — `UO.IsParalysed(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalysed]`](DE-Runtime-Helpers-A#helper-a91c321795602930).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-B#helper-bcd8eec7928b096b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](DE-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](DE-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isparalyzed"></a>

[Українська](UO-Commands-20#entry-api-uo-isparalyzed) · [Русский](RU-UO-Commands-20#entry-api-uo-isparalyzed) · [English](EN-UO-Commands-16#entry-api-uo-isparalyzed) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isparalyzed) · [Français](FR-UO-Commands-17#entry-api-uo-isparalyzed) · [Italiano](IT-UO-Commands-17#entry-api-uo-isparalyzed) · [Español](ES-UO-Commands-17#entry-api-uo-isparalyzed) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isparalyzed) · [日本語](JA-UO-Commands-18#entry-api-uo-isparalyzed) · [한국어](KO-UO-Commands-17#entry-api-uo-isparalyzed)

<a name="entry-api-uo-isparalyzed-uoisparalyzed"></a>
## UO.IsParalyzed

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isparalyzed-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsParalyzed();
int UO.IsParalyzed(object? objID);
```

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.

<a name="entry-api-uo-isparalyzed-parameter"></a>
### Parameter

- `objID` – Optional serial/ID mobile: Zahl, Hexadezimalzeichenfolge, self, lasttarget oder ein anderer Standardobjektname oder AddObject-Name. Dies ist nicht graphic/type. Ohne Argument wird self verwendet. Unbekannter Name wird in 0 aufgelöst; Ziel öffnet sich nicht.

<a name="entry-api-uo-isparalyzed-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – geladen mobile hat Flag IsParalyzed; 0 (Bedingung nicht erfüllt) – kein Flag, mobile unbekannt, gelöscht oder das Objekt ist ein Element. Dies ist keine Zeit der Lähmung und garantiert nicht die Bewegungsfähigkeit mit dem Ergebnis 0.

<a name="entry-api-uo-isparalyzed-verhalten"></a>
### Verhalten

- Verwenden Sie Paralyzed, um die Lähmungsflagge zu überprüfen. Die Varianten Is/Get, GetParalisa, Frozen und GetLocked lesen das gleiche Flag.
- Der Befehl liest nur lokale Daten. Es wendet keine Lähmung an oder entfernt sie, wartet nicht auf deren Ende und sendet keine Aktualisierungsanforderung an den Server.
- Das Ergebnis dieses Befehls ist vom Typ int: Verwenden Sie if (Wert != 0) oder if (Wert == 0). Direkte Vergleiche mit true/false und if (value) in C# sind nicht zulässig. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

<a name="entry-api-uo-isparalyzed-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isparalyzed-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsParalyzed();
UO.Print("IsParalyzed: " + Convert.ToString(result));
```

<a name="entry-api-uo-isparalyzed-1-testen-sie-sich-selbst-über-true--direktskript"></a>
#### 1. Testen Sie sich selbst über true – Direktskript

**Parameter und Ablauf:**

- Leere Klammern wählen self. Der Staat speichert einen Schnappschuss der Flagge. true ist die numerische Konstante 1.
- Ein Ergebnis von false schließt eine Wand, mangelnde Ausdauer oder einen anderen Grund für das Anhalten nicht aus.

```csharp
var state = UO.IsParalyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isparalyzed-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- target speichert die Hex-Zeichenfolge serial des letzten Ziels. IsNpc prüft, ob es sich um den geladenen mobile handelt, einschließlich der Spieler.
- Der Befehl mit dem Argument lautet Ziel. Sie wählt keinen neuen Charakter und ändert auch nicht lasttarget.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsParalyzed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isparalyzed-3-begrenzte-wartezeit-bis-zur-beseitigung-der-lähmung--szenarioklasse"></a>
#### 3. Begrenzte Wartezeit bis zur Beseitigung der Lähmung – Szenarioklasse

**Parameter und Ablauf:**

- Nicht mehr als 10 Pausen für 100 ms. Jeder Aufruf ohne Argument liest self erneut.
- Nach der Schleife wird die Anwesenheit von self separat überprüft. Dies ist eine Beobachtung für etwa eine Sekunde plus die Ausführung von Befehlen und keine garantierte Beseitigung der Lähmung.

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
        var attempts = 0;
        while (Truth(Truth(UO.IsParalyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsParalyzed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isparalyzed-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isparalyzed-uoisparalyzed--uoisparalyzed"></a>
#### `UO.IsParalyzed()` — `UO.IsParalyzed()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsParalyzed]`](DE-Runtime-Helpers-1#helper-17490af25722c9a0).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-B#helper-b3451cd307baea21).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](DE-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
serial => bridge.GetLocked(serial)
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](DE-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-isparalyzed-uoisparalyzedobjid--uoisparalyzedany"></a>
#### `UO.IsParalyzed(objID)` — `UO.IsParalyzed(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-f92edbe70ba8eb0f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetLocked`](DE-Runtime-Helpers-7#helper-7a1aaaf8940159a3): `bridge.GetLocked(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "isparalyzed": return new InjectionValue(bridge.GetLocked(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ispoisoned"></a>

[Українська](UO-Commands-20#entry-api-uo-ispoisoned) · [Русский](RU-UO-Commands-20#entry-api-uo-ispoisoned) · [English](EN-UO-Commands-16#entry-api-uo-ispoisoned) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ispoisoned) · [Français](FR-UO-Commands-17#entry-api-uo-ispoisoned) · [Italiano](IT-UO-Commands-17#entry-api-uo-ispoisoned) · [Español](ES-UO-Commands-17#entry-api-uo-ispoisoned) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-ispoisoned) · [日本語](JA-UO-Commands-18#entry-api-uo-ispoisoned) · [한국어](KO-UO-Commands-17#entry-api-uo-ispoisoned)

<a name="entry-api-uo-ispoisoned-uoispoisoned"></a>
## UO.IsPoisoned

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-ispoisoned-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsPoisoned();
dynamic UO.IsPoisoned(object? objID);
```

Überprüft die Vergiftung des Charakters.

<a name="entry-api-uo-ispoisoned-parameter"></a>
### Parameter

- `objID` – Optionales Objekt in den gezeigten Formen: serial nach Nummer/Hex-Zeichenfolge, self, lasttarget oder registrierter Name AddObject. Das ist nicht type. Lesen Sie ohne Argument self. Unbekannter Text führt in manchen Formularen zu einem Konvertierungsfehler; Überprüfen Sie den Namen, bevor Sie anrufen.

<a name="entry-api-uo-ispoisoned-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Prüfergebnis != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig. 1 - mobile hat IsPoisoned, 0 hat keine Flagge oder mobile fehlt. Der Giftgrad und die verbleibende Zeit werden nicht zurückgegeben.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-ispoisoned-verhalten"></a>
### Verhalten

- Liest das lokale Modell: öffnet das Ziel nicht, fordert keinen Status an, ändert das Flag nicht und sendet das Paket nicht. Ein zerstörtes Objekt gilt bereits als fehlend, bevor der Eintrag aus dem Wörterbuch gelöscht wird.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Für Poisoned/Flying wird die Protokollversion berücksichtigt: bis 7.0.0.0 Bit 0x04 bedeutet Poison; beginnend mit 7.0.0.0 bedeutet es Flucht und das Gift wird separat gelagert. Der Flug wird nicht von Z aus berechnet.

<a name="entry-api-uo-ispoisoned-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-ispoisoned-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsPoisoned();
UO.Print("IsPoisoned: " + Convert.ToString(result));
```

<a name="entry-api-uo-ispoisoned-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv speichert das Ergebnis einmal; true und false definieren zwei Zweige. Print zeigt nur eine Beispielnachricht an.

```csharp
var active = UO.IsPoisoned();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ispoisoned-2-ausgewähltes-objekt-und-volle-funktion-readstate--skriptfunktion"></a>
#### 2. Ausgewähltes Objekt und volle Funktion ReadState – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget – zuvor ausgewähltes Objekt. Exists prüft, ob es vorhanden ist. obj ist der einzige Parameter ReadState; Die Funktion gibt das Ergebnis des Befehls ohne Änderung zurück. Seine Definition ist im kopierten Code enthalten.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.IsPoisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ispoisoned-3-beachten-sie-eine-änderung-in-einer-halben-sekunde--skriptklasse"></a>
#### 3. Beachten Sie eine Änderung in einer halben Sekunde – Skriptklasse

**Parameter und Ablauf:**

- Zwei Aufrufe ohne Argumente lesen self, UO.Wait(500) setzt 500 Millisekunden. Zwei Bilder werden verglichen; Zwischenübergänge können übersprungen werden. Es gibt kein endloses Warten.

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
        var before = UO.IsPoisoned();
        await Delay(500);
        var after = UO.IsPoisoned();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ispoisoned-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-ispoisoned-uoispoisoned--uoispoisoned"></a>
#### `UO.IsPoisoned()` — `UO.IsPoisoned()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [IsPoisoned]`](DE-Runtime-Helpers-1#helper-18776c6d5ec0923c).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-7#helper-77179be6b00a1085).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](DE-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](DE-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-ispoisoned-uoispoisonedobjid--uoispoisonedany"></a>
#### `UO.IsPoisoned(objID)` — `UO.IsPoisoned(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-2#helper-26170c6b86d7e983).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](DE-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "ispoisoned": return new InjectionValue(bridge.Poisoned(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isrunning"></a>

<a name="entry-api-uo-isrunning-uoisrunning"></a>
## UO.IsRunning

[Українська](UO-Topic-movement#uo-isrunning) · [Русский](RU-UO-Topic-movement#uo-isrunning) · [English](EN-UO-Topic-movement#uo-isrunning) · [Deutsch](DE-UO-Topic-movement#uo-isrunning) · [Français](FR-UO-Topic-movement#uo-isrunning) · [Italiano](IT-UO-Topic-movement#uo-isrunning) · [Español](ES-UO-Topic-movement#uo-isrunning) · [繁體中文](ZH-TW-UO-Topic-movement#uo-isrunning) · [日本語](JA-UO-Topic-movement#uo-isrunning) · [한국어](KO-UO-Topic-movement#uo-isrunning)

<a name="entry-api-uo-isrunning-uo-isrunning-c-signaturen"></a>
<a name="entry-api-uo-isrunning-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsRunning(object? objID);
```

Überprüft die Laufflagge in der letzten bekannten Richtung mobile.

<a name="entry-api-uo-isrunning-uo-isrunning-parameter"></a>
<a name="entry-api-uo-isrunning-parameter"></a>
### Parameter

- `objID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Das Argument ist erforderlich; Bestehen Sie für sich selbst self.

<a name="entry-api-uo-isrunning-uo-isrunning-rückgabewert"></a>
<a name="entry-api-uo-isrunning-rückgabewert"></a>
### Rückgabewert

int 1 – geladen mobile hat das Direction.Running-Attribut. int 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Die letzte laufende Flagge kann nach dem Stoppen beibehalten werden. Hierbei handelt es sich nicht um die Aktivität der Route, nicht um die Geschwindigkeit oder die Anzahl der verbleibenden Schritte. Um self zu verschieben, verwenden Sie auch Moving().

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-isrunning-uo-isrunning-verhalten"></a>
<a name="entry-api-uo-isrunning-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Die letzte laufende Flagge kann nach dem Stoppen beibehalten werden. Hierbei handelt es sich nicht um die Aktivität der Route, nicht um die Geschwindigkeit oder die Anzahl der verbleibenden Schritte. Um self zu verschieben, verwenden Sie auch Moving().

<a name="entry-api-uo-isrunning-uo-isrunning-eigenständige-c-skripte"></a>
<a name="entry-api-uo-isrunning-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isrunning-uo-isrunning-einfaches-beispiel"></a>
<a name="entry-api-uo-isrunning-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsRunning("self");
UO.Print("IsRunning: " + Convert.ToString(result));
```

<a name="entry-api-uo-isrunning-uo-isrunning-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
<a name="entry-api-uo-isrunning-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Das Argument self wählt explizit seinen Charakter aus. Zustand – nur 1/0.
- Die letzte laufende Flagge kann nach dem Stoppen beibehalten werden. Hierbei handelt es sich nicht um die Aktivität der Route, nicht um die Geschwindigkeit oder die Anzahl der verbleibenden Schritte. Um self zu verschieben, verwenden Sie auch Moving().

```csharp
var state = UO.IsRunning("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="entry-api-uo-isrunning-uo-isrunning-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
<a name="entry-api-uo-isrunning-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- IsNpc schließt Subjekt und unbekanntes Objekt aus. Das Ziel speichert ein einzelnes serial und keinen Live-Verweis auf ein sich änderndes lasttarget.
- Das Ergebnis bezieht sich auf das Feld Direction.Running. Die Daten werden erst aktualisiert, nachdem der Client den entsprechenden Status erhält.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsRunning(target);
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

<a name="entry-api-uo-isrunning-uo-isrunning-3-vergleichen-sie-den-zustand-vor-und-nach-der-pause--skriptklasse"></a>
<a name="entry-api-uo-isrunning-3-vergleichen-sie-den-zustand-vor-und-nach-der-pause--skriptklasse"></a>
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
            var before = UO.IsRunning(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsRunning(target);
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
<a name="entry-api-uo-isrunning-uo-isrunning-implementierung-des-befehls"></a>
<a name="entry-api-uo-isrunning-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isrunning-uo-isrunning-uoisrunningobjid--uoisrunningany"></a>
<a name="entry-api-uo-isrunning-uoisrunningobjid--uoisrunningany"></a>
#### `UO.IsRunning(objID)` — `UO.IsRunning(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-5e617299a76d225d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetRun`](DE-Runtime-Helpers-A#helper-a10a815b62b6f713): `bridge.GetRun(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "isrunning": return new InjectionValue(bridge.GetRun(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-isrunning-uo-laststepquseddoor"></a>


<a name="entry-api-uo-istrade"></a>

[Українська](UO-Commands-20#entry-api-uo-istrade) · [Русский](RU-UO-Commands-21#entry-api-uo-istrade) · [English](EN-UO-Commands-16#entry-api-uo-istrade) · [Deutsch](DE-UO-Commands-17#entry-api-uo-istrade) · [Français](FR-UO-Commands-17#entry-api-uo-istrade) · [Italiano](IT-UO-Commands-17#entry-api-uo-istrade) · [Español](ES-UO-Commands-17#entry-api-uo-istrade) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-istrade) · [日本語](JA-UO-Commands-19#entry-api-uo-istrade) · [한국어](KO-UO-Commands-18#entry-api-uo-istrade)

<a name="entry-api-uo-istrade-uoistrade"></a>
## UO.IsTrade

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-istrade-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsTrade();
```

Prüft, ob ein sicheres Austauschfenster geöffnet ist.

<a name="entry-api-uo-istrade-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-istrade-rückgabewert"></a>
### Rückgabewert

int: 1 (Bedingung erfüllt) – es liegt ein offener Austausch vor; 0 (Bedingung nicht erfüllt) – nein.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-istrade-verhalten"></a>
### Verhalten

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade Zahlenfenster mit 1; TradeContainer/TradeOpponent/TradeName und alle Formen von TradeCheck – ab 0. Dies ist eine offensichtliche Kompatibilität dieses Clients: Externe Nachschlagewerke für verschiedene Engines verwenden unterschiedliche Referenzpunkte.
- Das Lesen erfolgt im Spielthread unter Verwendung von Live-Fenstern der aktuellen Welt. Geschlossene Fenster zählen nicht. Leseaufrufe senden keine Pakete und warten nicht auf eine Antwort. Die Reihenfolge von UI kann sich beim Öffnen, Schließen und Verschieben des Fensters nach oben ändern; Die Nummer ist keine dauerhafte Kennung.
- ConfirmTrade und sein TradeCheck-Datensatz senden das Paket nur, wenn sich die Zustimmung ändert. Die Zustimmung einer anderen Person wird vom Server bestimmt. CancelTrade sendet die Stornierung einmalig. 1/true ist der örtliche Status/die Verarbeitung und keine Garantie für den Abschluss des Austauschs. Namen und beide Vereinbarungen beweisen nicht, dass sich die Zusammensetzung der Gegenstände nicht geändert hat.

<a name="entry-api-uo-istrade-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-istrade-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsTrade();
UO.Print("IsTrade: " + Convert.ToString(result));
```

<a name="entry-api-uo-istrade-1-direktes-lesen-oder-handeln--direktes-drehbuch"></a>
#### 1. Direktes Lesen oder Handeln – direktes Drehbuch

**Parameter und Ablauf:**

- Der Aufruf erfolgt einmalig, das Ergebnis wird in value/result gespeichert. 0 ist der erste Index, 1 ist die erste Zahl (siehe Syntax dieses Befehls). HEX zeigt numerisches serial; Konvertieren.ToString – Zahl oder Zeichenfolge.

```csharp
var value = UO.IsTrade();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-istrade-2-andere-skripte-und-optionen--skriptfunktion"></a>
#### 2. Andere Skripte und Optionen – Skriptfunktion

**Parameter und Ablauf:**

- Vorher/Nachher – zwei separate Schnappschüsse mit einem Intervall von 500 Millisekunden. Die Pause wartet nicht auf einen bestimmten Austausch; Zwischen den Lesungen kann sich der Zustand mehrmals ändern.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.IsTrade();
    await Delay(500);
    var after = UO.IsTrade();
    UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-istrade-3-vollständiger-helfer-mit-allen-funktionen--skriptklasse"></a>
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
        return UO.IsTrade();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-istrade-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-istrade-uoistrade--uoistrade"></a>
#### `UO.IsTrade()` — `UO.IsTrade()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-0ccdc1949a57d12c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTrade`](DE-Runtime-Helpers-E#helper-eff247e972bae18d): `bridge.IsTrade()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "istrade": return new InjectionValue(bridge.IsTrade());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-istreetile"></a>

[Українська](UO-Commands-20#entry-api-uo-istreetile) · [Русский](RU-UO-Commands-21#entry-api-uo-istreetile) · [English](EN-UO-Commands-16#entry-api-uo-istreetile) · [Deutsch](DE-UO-Commands-17#entry-api-uo-istreetile) · [Français](FR-UO-Commands-17#entry-api-uo-istreetile) · [Italiano](IT-UO-Commands-17#entry-api-uo-istreetile) · [Español](ES-UO-Commands-17#entry-api-uo-istreetile) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-istreetile) · [日本語](JA-UO-Commands-19#entry-api-uo-istreetile) · [한국어](KO-UO-Commands-18#entry-api-uo-istreetile)

<a name="entry-api-uo-istreetile-uoistreetile"></a>
## UO.IsTreeTile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-istreetile-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsTreeTile(object? x, object? y);
```

Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.

<a name="entry-api-uo-istreetile-parameter"></a>
### Parameter

- `x` — int X Zellen der aktuellen Karte; Weltkoordinate, kein Bildschirmpixel.
- `y` — int Y Zellen der aktuellen Karte; Weltkoordinate, kein Bildschirmpixel.

<a name="entry-api-uo-istreetile-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – ein der Bedingung entsprechendes Objekt wurde gefunden; 0 - Es gibt kein solches Objekt oder die Zelle/Karte ist nicht zugänglich.

<a name="entry-api-uo-istreetile-verhalten"></a>
### Verhalten

- AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsTreeTile: Statisch/Multi erkannt durch StaticFilters.IsTree.
- Die Prüfung beschreibt lokale Kacheldaten/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

<a name="entry-api-uo-istreetile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-istreetile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsTreeTile(UO.GetX(), UO.GetY());
UO.Print("IsTreeTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-istreetile-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.

```csharp
UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()));
```

<a name="entry-api-uo-istreetile-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsTreeTile: Statisch/Multi erkannt durch StaticFilters.IsTree.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsTreeTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-istreetile-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die Prüfung beschreibt lokale Kacheldaten/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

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
        var before = UO.IsTreeTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsTreeTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-istreetile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-istreetile-uoistreetilex-y--uoistreetileanyany"></a>
#### `UO.IsTreeTile(x, y)` — `UO.IsTreeTile(Any,Any)`

**Parameter:** `x` (Any), `y` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTreeTile`](DE-Runtime-Helpers-6#helper-6dcd41d0b81b99cc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTreeTile`](DE-Runtime-Helpers-8#helper-8578db0117182c4c): `bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsTreeTile(InjectionValue x, InjectionValue y) => bridge.IsTreeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iswaittargetactive"></a>

[Українська](UO-Commands-20#entry-api-uo-iswaittargetactive) · [Русский](RU-UO-Commands-21#entry-api-uo-iswaittargetactive) · [English](EN-UO-Commands-16#entry-api-uo-iswaittargetactive) · [Deutsch](DE-UO-Commands-17#entry-api-uo-iswaittargetactive) · [Français](FR-UO-Commands-18#entry-api-uo-iswaittargetactive) · [Italiano](IT-UO-Commands-17#entry-api-uo-iswaittargetactive) · [Español](ES-UO-Commands-17#entry-api-uo-iswaittargetactive) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iswaittargetactive) · [日本語](JA-UO-Commands-19#entry-api-uo-iswaittargetactive) · [한국어](KO-UO-Commands-18#entry-api-uo-iswaittargetactive)

<a name="entry-api-uo-iswaittargetactive-uoiswaittargetactive"></a>
## UO.IsWaitTargetActive

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-iswaittargetactive-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.IsWaitTargetActive();
```

Prüft, ob vorbereitete Antworten in der Zielwarteschlange verbleiben.

<a name="entry-api-uo-iswaittargetactive-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-iswaittargetactive-rückgabewert"></a>
### Rückgabewert

int 1 – es liegt ein nicht aufgehobenes aufgeschobenes Ziel eines Objekts, einer Kachel oder eine Aufhebung der nächsten Sicht vor; 0 – Warteschlange ist leer. Es liegt daran, dass der Cursor nicht geöffnet ist. Verwenden Sie für den Cursor TargetPresent/Targeting.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-iswaittargetactive-verhalten"></a>
### Verhalten

- Die gesamte Warteschlange des Clients wird gelesen. Wenn mehrere Prozeduren gleichzeitig laufen, werden die Reaktionen jedes einzelnen berücksichtigt.
- Null bedeutet nur, dass keine Antwort aussteht. Es bestätigt nicht den erfolgreichen Einsatz einer Fertigkeit oder eines Zaubers auf dem Server.

<a name="entry-api-uo-iswaittargetactive-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-iswaittargetactive-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.IsWaitTargetActive();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-iswaittargetactive-1-vorbereitung-prüfen--direktskript"></a>
#### 1. Vorbereitung prüfen – Direktskript

**Parameter und Ablauf:**

- Nach WaitTargetSelf und vor dem Serverziel 1 wird erwartet.
- CancelWaitTarget löscht die Warteschlange; Der nächste Test ergibt 0.

```csharp
UO.WaitTargetSelf();
UO.Print(Convert.ToString(UO.IsWaitTargetActive()));
UO.CancelWaitTarget();
```

<a name="entry-api-uo-iswaittargetactive-2-warten-sie-bis-die-antwort-ausgegeben-wird--skriptfunktion"></a>
#### 2. Warten Sie, bis die Antwort ausgegeben wird – Skriptfunktion

**Parameter und Ablauf:**

- Die Prüfung hat keine Parameter. UO.Wait=50 ms, maximale 20 Erwartungen.
- Bleibt die Antwort bestehen, wird sie abgebrochen. Fügen Sie separat eine Prüfung für das Ergebnis der Serveraktion hinzu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.IsWaitTargetActive()) && Truth(attempts < 20))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    if (Truth(UO.IsWaitTargetActive()))
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iswaittargetactive-3-unterschied-zwischen-warteschlange-und-sicht-anzeigen--skriptklasse"></a>
#### 3. Unterschied zwischen Warteschlange und Sicht anzeigen – Skriptklasse

**Parameter und Ablauf:**

- Die erste Zeile zeigt die verzögerten Reaktionen, die zweite den Sehzustand.
- Eine Warteschlange ohne Cursor und ein Cursor ohne Warteschlange sind möglich; diese Werte sind nicht austauschbar.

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
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        UO.Print("Cursor: " + Convert.ToString(UO.TargetPresent()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iswaittargetactive-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-iswaittargetactive-uoiswaittargetactive--uoiswaittargetactive"></a>
#### `UO.IsWaitTargetActive()` — `UO.IsWaitTargetActive()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-78ff6b4281589647).
- [`InjectionScript.Runtime.InjectionApiUO.Waiting`](DE-Runtime-Helpers-E#helper-e1bada92fcb5c152): `Waiting()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "iswaittargetactive": return new InjectionValue(Waiting());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iswarmode"></a>

[Українська](UO-Commands-21#entry-api-uo-iswarmode) · [Русский](RU-UO-Commands-21#entry-api-uo-iswarmode) · [English](EN-UO-Commands-16#entry-api-uo-iswarmode) · [Deutsch](DE-UO-Commands-17#entry-api-uo-iswarmode) · [Français](FR-UO-Commands-18#entry-api-uo-iswarmode) · [Italiano](IT-UO-Commands-17#entry-api-uo-iswarmode) · [Español](ES-UO-Commands-17#entry-api-uo-iswarmode) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iswarmode) · [日本語](JA-UO-Commands-19#entry-api-uo-iswarmode) · [한국어](KO-UO-Commands-18#entry-api-uo-iswarmode)

<a name="entry-api-uo-iswarmode-uoiswarmode"></a>
## UO.IsWarMode

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-iswarmode-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsWarMode(object? objID);
```

Überprüft die Kampfhaltung mobile.

<a name="entry-api-uo-iswarmode-parameter"></a>
### Parameter

- `objID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Das Argument ist erforderlich; Bestehen Sie für sich selbst self.

<a name="entry-api-uo-iswarmode-rückgabewert"></a>
### Rückgabewert

int 1 - geladen mobile hat das Attribut InWarMode. int 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Zeigt Ihnen nicht an, wen der Charakter angreift, und aktiviert auch nicht den Kampfmodus. Das Auslesen des Fremdmodus ist auf die vom Server empfangenen Daten beschränkt.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-iswarmode-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Zeigt Ihnen nicht an, wen der Charakter angreift, und aktiviert auch nicht den Kampfmodus. Das Auslesen des Fremdmodus ist auf die vom Server empfangenen Daten beschränkt.

<a name="entry-api-uo-iswarmode-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-iswarmode-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsWarMode("self");
UO.Print("IsWarMode: " + Convert.ToString(result));
```

<a name="entry-api-uo-iswarmode-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Das Argument self wählt explizit seinen Charakter aus. Zustand – nur 1/0.
- Zeigt Ihnen nicht an, wen der Charakter angreift, und aktiviert auch nicht den Kampfmodus. Das Auslesen des Fremdmodus ist auf die vom Server empfangenen Daten beschränkt.

```csharp
var state = UO.IsWarMode("self");
if (Truth(state))
{
    UO.Print("Combat stance is active");
}
else
{
    UO.Print("Combat stance is inactive");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iswarmode-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- IsNpc schließt Subjekt und unbekanntes Objekt aus. Das Ziel speichert ein einzelnes serial und keinen Live-Verweis auf ein sich änderndes lasttarget.
- Das Ergebnis bezieht sich auf das Feld InWarMode. Die Daten werden erst aktualisiert, nachdem der Client den entsprechenden Status erhält.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsWarMode(target);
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

<a name="entry-api-uo-iswarmode-3-vergleichen-sie-den-zustand-vor-und-nach-der-pause--skriptklasse"></a>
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
            var before = UO.IsWarMode(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsWarMode(target);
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
<a name="entry-api-uo-iswarmode-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-iswarmode-uoiswarmodeobjid--uoiswarmodeany"></a>
#### `UO.IsWarMode(objID)` — `UO.IsWarMode(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#helper-9a336a317d3ff622).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWarMode`](DE-Runtime-Helpers-8#helper-873267b0dfd86703): `bridge.IsWarMode(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.WarMode`](DE-Runtime-Helpers-2#helper-2663962ee080d5f2): `WarMode()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "iswarmode": return new InjectionValue(arguments.Length > 0 ? bridge.IsWarMode(Arg(0)) : WarMode());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-iswatertile"></a>

[Українська](UO-Commands-21#entry-api-uo-iswatertile) · [Русский](RU-UO-Commands-21#entry-api-uo-iswatertile) · [English](EN-UO-Commands-16#entry-api-uo-iswatertile) · [Deutsch](DE-UO-Commands-17#entry-api-uo-iswatertile) · [Français](FR-UO-Commands-18#entry-api-uo-iswatertile) · [Italiano](IT-UO-Commands-17#entry-api-uo-iswatertile) · [Español](ES-UO-Commands-17#entry-api-uo-iswatertile) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-iswatertile) · [日本語](JA-UO-Commands-19#entry-api-uo-iswatertile) · [한국어](KO-UO-Commands-18#entry-api-uo-iswatertile)

<a name="entry-api-uo-iswatertile-uoiswatertile"></a>
## UO.IsWaterTile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-iswatertile-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsWaterTile(object? x, object? y);
```

Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.

<a name="entry-api-uo-iswatertile-parameter"></a>
### Parameter

- `x` — int X Zellen der aktuellen Karte; Weltkoordinate, kein Bildschirmpixel.
- `y` — int Y Zellen der aktuellen Karte; Weltkoordinate, kein Bildschirmpixel.

<a name="entry-api-uo-iswatertile-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – ein der Bedingung entsprechendes Objekt wurde gefunden; 0 - Es gibt kein solches Objekt oder die Zelle/Karte ist nicht zugänglich.

<a name="entry-api-uo-iswatertile-verhalten"></a>
### Verhalten

- AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsWaterTile: Landen Sie mit TileData.IsWet oder einem Objekt mit gültiger Statik graphic und Flagge IsWet.
- Die Prüfung beschreibt lokale Kacheldaten/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

<a name="entry-api-uo-iswatertile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-iswatertile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsWaterTile(UO.GetX(), UO.GetY());
UO.Print("IsWaterTile: " + Convert.ToString(result));
```

<a name="entry-api-uo-iswatertile-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Überprüft die Eigenschaften einer Zelle anhand lokaler Kartendaten.

```csharp
UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()));
```

<a name="entry-api-uo-iswatertile-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- AnyTileAt umgeht die TNext-Kette der geladenen Zelle. Bedingung IsWaterTile: Landen Sie mit TileData.IsWet oder einem Objekt mit gültiger Statik graphic und Flagge IsWet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsWaterTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-iswatertile-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die Prüfung beschreibt lokale Kacheldaten/Filter. Es verspricht nicht die Verfügbarkeit einer abgebauten Ressource, Geländegängigkeit, Reichweite oder Servererlaubnis für den Abbau.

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
        var before = UO.IsWaterTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsWaterTile(x, y));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-iswatertile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-iswatertile-uoiswatertilex-y--uoiswatertileanyany"></a>
#### `UO.IsWaterTile(x, y)` — `UO.IsWaterTile(Any,Any)`

**Parameter:** `x` (Any), `y` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.IsWaterTile`](DE-Runtime-Helpers-1#helper-174e3f1711c255a3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsWaterTile`](DE-Runtime-Helpers-7#helper-7c40fe2ad071ff48): `bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(x)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int IsWaterTile(InjectionValue x, InjectionValue y) => bridge.IsWaterTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isworldcellpassable"></a>

[Українська](UO-Commands-21#entry-api-uo-isworldcellpassable) · [Русский](RU-UO-Commands-21#entry-api-uo-isworldcellpassable) · [English](EN-UO-Commands-16#entry-api-uo-isworldcellpassable) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isworldcellpassable) · [Français](FR-UO-Commands-18#entry-api-uo-isworldcellpassable) · [Italiano](IT-UO-Commands-17#entry-api-uo-isworldcellpassable) · [Español](ES-UO-Commands-17#entry-api-uo-isworldcellpassable) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isworldcellpassable) · [日本語](JA-UO-Commands-19#entry-api-uo-isworldcellpassable) · [한국어](KO-UO-Commands-18#entry-api-uo-isworldcellpassable)

<a name="entry-api-uo-isworldcellpassable-uoisworldcellpassable"></a>
## UO.IsWorldCellPassable

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isworldcellpassable-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.IsWorldCellPassable(object? currX, object? currY, object? currZ, object? destX, object? destY, object? destZ, object? worldNum);
```

Überprüft einen Übergang zu einer angrenzenden Weltzelle und gibt die passable Flagge zusammen mit der Höhe zurück.

<a name="entry-api-uo-isworldcellpassable-parameter"></a>
### Parameter

- `currX` – Obligatorische Welt-X-Koordinate der Quellzelle. Ganzzahl 0..65535 innerhalb der geladenen Karte; Dies ist keine Gump-Koordinate.
- `currY` – Obligatorische Welt-Y-Koordinate der Quellzelle. Ganzzahl 0..65535 innerhalb der geladenen Karte; Dies ist keine Gump-Koordinate.
- `currZ` – Obligatorische Anfangshöhe −128..127. Dies ist die Höhe der Welt, nicht die Stockwerksnummer. Ungültige Höhe wird abgelehnt und nicht gekürzt.
- `destX` – Obligatorische Welt-X-Koordinate der Zielzelle. Ganzzahl 0..65535 innerhalb der geladenen Karte; Dies ist keine Gump-Koordinate.
- `destY` – Obligatorische Welt-Y-Koordinate der Zielzelle. Ganzzahl 0..65535 innerhalb der geladenen Karte; Dies ist keine Gump-Koordinate.
- `destZ` – Erforderlicher Eingangsspeicher Z, normalerweise CurrZ. Dies ist nicht var: Die Variable ändert sich nicht und legt nicht die erforderliche Untergrenze fest. Lesen Sie die berechnete Höhe aus dem Ergebnis ab [1]. Diese Brücke gibt immer ihre Höhe zurück; Das Argument wird für die Kompatibilität mit der Pascal-Form benötigt.
- `worldNum` – Obligatorische Kartennummer: UO.WorldNum(). Es wird nur die aktuelle Karte mit bekannten Abmessungen überprüft; Die andere Karte wird nicht geladen.

<a name="entry-api-uo-isworldcellpassable-rückgabewert"></a>
### Rückgabewert

Array aus zwei int: [0] – Passierbarkeit, 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt); [1] – berechnet Z. Nur das erste Element ist logisch. Das Array selbst kann nicht mit true verglichen werden. Höhe 0/negativ ist akzeptabel; für [0]=0 ist die Höhe kein Beweis für die Erreichbarkeit. Das Ablehnen von Argumenten gibt [0, CurrZ] zurück.

<a name="entry-api-uo-isworldcellpassable-verhalten"></a>
### Verhalten

- Keine Bewegung, keine Türöffnung, kein Fadenkreuz oder keine Netzwerkpakete. Die vorhandene lokale Geometrie wird gelesen; Der Server kann den Schritt später ablehnen. Bei zwei Anfragen können unterschiedliche Zustände angezeigt werden.
- Die angrenzende Zelle wird akzeptiert (der X/Y-Unterschied beträgt nicht mehr als 1). Ein weiter entferntes Ziel, das über die Karte hinausgeht, das Fehlen eines Charakters/einer Karte und IsDestroyed führen zu einer Ablehnung vor der Berechnung. Für eine vollständige Route verwenden Sie GetPathArray.
- Das gleiche gültige X/Y ergibt [1, CurrZ] ohne Kollisionsprüfung: kein Schritt erforderlich. Dies ist kein Test der Fähigkeit, aus dem Käfig zu entkommen. Der Zustand des Charakters und die aktuellen Pathfinder-Regeln wirken sich auf den nächsten Schritt aus; Ohne geladene Geometrie kann es abgelehnt werden.

<a name="entry-api-uo-isworldcellpassable-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isworldcellpassable-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.IsWorldCellPassable(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 1, UO.GetY(), UO.GetZ(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-isworldcellpassable-1-überprüfen-sie-die-zelle-im-osten--direktes-skript"></a>
#### 1. Überprüfen Sie die Zelle im Osten – direktes Skript

**Parameter und Ablauf:**

- x/y/z ist die Startposition, x+1/y ist die angrenzende Zelle, der sechste Parameter z ist das Ersatz-Z, der letzte ist die aktuelle Karte. result[0] wird vor der Verwendung von result[1] überprüft.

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

<a name="entry-api-uo-isworldcellpassable-2-lesen-sie-z-ohne-das-eingabeargument-zu-ändern--skriptfunktion"></a>
#### 2. Lesen Sie Z, ohne das Eingabeargument zu ändern – Skriptfunktion

**Parameter und Ablauf:**

- proposedZ bleibt nach dem Aufruf 0. targetZ wird aus result[1] entnommen, nicht aus dem Argument. Im Fehlerfall werden aus dem Beispiel keine Rückschlüsse auf die Höhe gezogen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-isworldcellpassable-3-vollständige-funktion-iscellopen--skriptklasse"></a>
#### 3. Vollständige Funktion IsCellOpen – Skriptklasse

**Parameter und Ablauf:**

- Der vollständige Helfer unter Main akzeptiert Quelle X/Y/Z, Ziel X/Y und Karte. Es fügt das erforderliche sechste Argument hinzu und gibt nur int 1/0 zurück, kein Array. Daher kann das Ergebnis von IsCellOpen mit true verglichen werden. Der Code verschiebt das Zeichen nicht.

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
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-isworldcellpassable-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isworldcellpassable-uoisworldcellpassablecurrx-curry-currz-destx-desty-destz-worldnum--uoisworldcellpassableanyanyanyanyanyanyany"></a>
#### `UO.IsWorldCellPassable(currX, currY, currZ, destX, destY, destZ, worldNum)` — `UO.IsWorldCellPassable(Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `currX` (Any), `currY` (Any), `currZ` (Any), `destX` (Any), `destY` (Any), `destZ` (Any), `worldNum` (Any)

**Ergebnis:** `dynamic` / `Array`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a658a6365e8b74ee).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(5)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](DE-Runtime-Helpers-3#helper-3c55a22e7586f433): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "isworldcellpassable":

                {

                    int destinationZFallback = Arg(5);

                    int[] step = bridge.CheckWorldStep(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), Arg(6));

                    int passable = step.Length > 0 ? step[0] : 0;

                    int destinationZ = step.Length > 1 ? step[1] : destinationZFallback;

                    return new InjectionValue(new[] { new InjectionValue(passable), new InjectionValue(destinationZ) });

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-isyellowhits"></a>

[Українська](UO-Commands-21#entry-api-uo-isyellowhits) · [Русский](RU-UO-Commands-21#entry-api-uo-isyellowhits) · [English](EN-UO-Commands-16#entry-api-uo-isyellowhits) · [Deutsch](DE-UO-Commands-17#entry-api-uo-isyellowhits) · [Français](FR-UO-Commands-18#entry-api-uo-isyellowhits) · [Italiano](IT-UO-Commands-17#entry-api-uo-isyellowhits) · [Español](ES-UO-Commands-17#entry-api-uo-isyellowhits) · [繁體中文](ZH-TW-UO-Commands-15#entry-api-uo-isyellowhits) · [日本語](JA-UO-Commands-19#entry-api-uo-isyellowhits) · [한국어](KO-UO-Commands-18#entry-api-uo-isyellowhits)

<a name="entry-api-uo-isyellowhits-uoisyellowhits"></a>
## UO.IsYellowHits

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-isyellowhits-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsYellowHits(object? objID);
```

Überprüft die gelbe Gesundheitsbalkenflagge mobile.

<a name="entry-api-uo-isyellowhits-parameter"></a>
### Parameter

- `objID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Das Argument ist erforderlich; Bestehen Sie für sich selbst self.

<a name="entry-api-uo-isyellowhits-rückgabewert"></a>
### Rückgabewert

int 1 - geladen mobile hat das Attribut IsYellowHits. int 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Dies ist eine Server-/kompatible Flagge, keine Themenfarbe IDE oder eine Menge HP. Das Fehlen einer Flagge ist kein Beweis für eine Sicherheitslücke: Der Server zeigt den Schutz möglicherweise anders an.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-isyellowhits-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Dies ist eine Server-/kompatible Flagge, nicht die Designfarbe IDE oder die Menge HP. Das Fehlen einer Flagge ist kein Beweis für eine Sicherheitslücke: Der Server zeigt den Schutz möglicherweise anders an.

<a name="entry-api-uo-isyellowhits-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-isyellowhits-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsYellowHits("self");
UO.Print("IsYellowHits: " + Convert.ToString(result));
```

<a name="entry-api-uo-isyellowhits-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Das Argument self wählt explizit seinen Charakter aus. Zustand – nur 1/0.
- Dies ist eine Server-/kompatible Flagge, nicht die Designfarbe IDE oder die Menge HP. Das Fehlen einer Flagge ist kein Beweis für eine Sicherheitslücke: Der Server zeigt den Schutz möglicherweise anders an.

```csharp
var state = UO.IsYellowHits("self");
var hp = UO.GetHP("self");
UO.Print("Yellow flag: " + Convert.ToString(state));
UO.Print("Known HP: " + Convert.ToString(hp));
```

<a name="entry-api-uo-isyellowhits-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- IsNpc schließt Subjekt und unbekanntes Objekt aus. Das Ziel speichert ein einzelnes serial und keinen Live-Verweis auf ein sich änderndes lasttarget.
- Das Ergebnis bezieht sich auf das Feld IsYellowHits. Die Daten werden erst aktualisiert, nachdem der Client den entsprechenden Status erhält.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsYellowHits(target);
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

<a name="entry-api-uo-isyellowhits-3-vergleichen-sie-den-zustand-vor-und-nach-der-pause--skriptklasse"></a>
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
            var before = UO.IsYellowHits(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsYellowHits(target);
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
<a name="entry-api-uo-isyellowhits-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-isyellowhits-uoisyellowhitsobjid--uoisyellowhitsany"></a>
#### `UO.IsYellowHits(objID)` — `UO.IsYellowHits(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#helper-91ca3b3a37424af8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetYellowBar`](DE-Runtime-Helpers-4#helper-4df1b57a54e32332): `bridge.GetYellowBar(Arg(0, bridge.Self))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0, bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "isyellowhits": return new InjectionValue(bridge.GetYellowBar(Arg(0, bridge.Self)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journal"></a>

[Українська](UO-Commands-21#entry-api-uo-journal) · [Русский](RU-UO-Commands-21#entry-api-uo-journal) · [English](EN-UO-Commands-16#entry-api-uo-journal) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journal) · [Français](FR-UO-Commands-18#entry-api-uo-journal) · [Italiano](IT-UO-Commands-17#entry-api-uo-journal) · [Español](ES-UO-Commands-17#entry-api-uo-journal) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journal) · [日本語](JA-UO-Commands-19#entry-api-uo-journal) · [한국어](KO-UO-Commands-18#entry-api-uo-journal)

<a name="entry-api-uo-journal-uojournal"></a>
## UO.Journal

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-journal-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.Journal(object? index);
```

Liest den Text einer Zeile am aktuellen Index und wählt diesen Eintrag für GetFoundedText/Zeile* aus.

<a name="entry-api-uo-journal-parameter"></a>
### Parameter

- `index` – Obligatorisch int – aktueller Index: 0 bedeutet die neueste Zeile, 1 – die vorherige. Indizes werden verschoben, wenn Nachrichten eintreffen. Dies ist keine serial-, keine ID-Variante des Musters und kein positives Ergebnis von InJournal.

<a name="entry-api-uo-journal-rückgabewert"></a>
### Rückgabewert

string – Text der Zeichenfolge oder eine leere Zeichenfolge, wenn der Index falsch ist/das Journal leer ist. Eine bestehende Zeile kann auch leeren Text enthalten: Nach dem Lesen bestätigt LineIndex >= 0, dass der Eintrag ausgewählt wurde. Es ist nicht die Anzahl der Zeilen.

<a name="entry-api-uo-journal-verhalten"></a>
### Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Direkte Lese-Resets ID Alternativen; Auf GetFoundedTextID/FoundedParamId folgt 0. Das Journal selbst berechnet LineCount nicht neu.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  .

<a name="entry-api-uo-journal-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-journal-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Journal(0);
UO.Print("Journal: " + Convert.ToString(result));
```

<a name="entry-api-uo-journal-1-die-letzte-zeile-und-ihr-autor-sind-ein-direktes-skript"></a>
#### 1. Die letzte Zeile und ihr Autor sind ein direktes Skript

**Parameter und Ablauf:**

- 0 ist die neueste Zeile. Zuerst werden Text und Autor gelesen, dann wird das Ergebnis angezeigt.
- Print kann eine Nachricht hinzufügen; Der gespeicherte Text/Autor bezieht sich auf den zuvor ausgewählten Eintrag.

```csharp
var text = UO.Journal(0);
var author = UO.LineName();
UO.Print(author + ": " + text);
```

<a name="entry-api-uo-journal-2-die-vorherige-zeile-sofern-vorhanden-ist-eine-skriptfunktion"></a>
#### 2. Die vorherige Zeile, sofern vorhanden, ist eine Skriptfunktion

**Parameter und Ablauf:**

- 1 ist der vorherige Eintrag, HighJournal ist der maximal verfügbare Index.
- Das Protokoll kann sich zwischen Anrufen ändern. Für Daten einer bereits gefundenen Zeile verwenden Sie GetFoundedText.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var text = UO.Journal(1);
        UO.Print(text);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journal-3-unterscheiden-sie-leeren-text-von-keinem-string--skriptklasse"></a>
#### 3. Unterscheiden Sie leeren Text von keinem String – Skriptklasse

**Parameter und Ablauf:**

- LineIndex=-1 bedeutet, dass der ausgewählte Eintrag fehlt/gelöscht ist. Len(text)=0 allein bedeutet dies nicht.
- Speichern Sie das Testergebnis, bis die Diagnoseausgabe zum Protokoll hinzugefügt wird.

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
        var text = UO.Journal(0);
        var index = UO.LineIndex();
        if (Truth(index < 0))
        {
            UO.Print("No record");
        }
        else
        {
            UO.Print("Text length: " + Convert.ToString(Len(text)));
        }

        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journal-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-journal-uojournalindex--uojournalany"></a>
#### `UO.Journal(index)` — `UO.Journal(Any)`

**Parameter:** `index` (Any/Integer)

**Ergebnis:** `string` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-3168d49df456227a).
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](DE-Runtime-Helpers-0#helper-06acf6150c9a526d): `GetJournalText(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "journal": return new InjectionValue(GetJournalText(Arg(0)));
```

<a name="entry-api-uo-journal-uojournalindex--uojournalinteger"></a>
#### `UO.Journal(index)` — `UO.Journal(Integer)`

**Parameter:** `index` (Any/Integer)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](DE-Runtime-Helpers-0#helper-06acf6150c9a526d).
- [`InjectionScript.Runtime.InjectionApiUO.SelectJournalEntry`](DE-Runtime-Helpers-F#helper-f235666fb4823fd4): `SelectJournalEntry(ReadJournalSnapshot(index))`.
- [`InjectionScript.Runtime.InjectionApiUO.ReadJournalSnapshot`](DE-Runtime-Helpers-F#helper-f57873b3e2886c31): `ReadJournalSnapshot(index)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetJournalText(int index)

        {

            SelectJournalEntry(ReadJournalSnapshot(index));

            return selectedJournalEntry?.Text ?? string.Empty;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journalcolor"></a>

[Українська](UO-Commands-21#entry-api-uo-journalcolor) · [Русский](RU-UO-Commands-21#entry-api-uo-journalcolor) · [English](EN-UO-Commands-16#entry-api-uo-journalcolor) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journalcolor) · [Français](FR-UO-Commands-18#entry-api-uo-journalcolor) · [Italiano](IT-UO-Commands-17#entry-api-uo-journalcolor) · [Español](ES-UO-Commands-17#entry-api-uo-journalcolor) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journalcolor) · [日本語](JA-UO-Commands-19#entry-api-uo-journalcolor) · [한국어](KO-UO-Commands-18#entry-api-uo-journalcolor)

<a name="entry-api-uo-journalcolor-uojournalcolor"></a>
## UO.JournalColor

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-journalcolor-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.JournalColor(object? index);
```

Liest das hue-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.

<a name="entry-api-uo-journalcolor-parameter"></a>
### Parameter

- `index` – Obligatorisch int – aktueller Index: 0 bedeutet die neueste Zeile, 1 – die vorherige. Indizes werden verschoben, wenn Nachrichten eintreffen. Dies ist keine serial-, keine ID-Variante des Musters und kein positives Ergebnis von InJournal.

<a name="entry-api-uo-journalcolor-rückgabewert"></a>
### Rückgabewert

string - UO hue als 0x0044; wenn der Index 0x0000 falsch ist. Das ist nicht RGB.

<a name="entry-api-uo-journalcolor-verhalten"></a>
### Verhalten

- Bei jedem Aufruf wird die aktuelle Position ausgelesen. Für konsistenten Text und Felder desselben Datensatzes zuerst Journal(index), dann GetFoundedText/Line*. Nullwerte können echte Daten sein.

<a name="entry-api-uo-journalcolor-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-journalcolor-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.JournalColor(0);
UO.Print("JournalColor: " + Convert.ToString(result));
```

<a name="entry-api-uo-journalcolor-1-neues-datensatzfeld--direktskript"></a>
#### 1. Neues Datensatzfeld – Direktskript

**Parameter und Ablauf:**

- 0 ist der Index der neuen Zeile. Das Vorhandensein eines Puffers wird überprüft.
- string - UO hue als 0x0044; wenn der Index 0x0000 falsch ist. Das ist nicht RGB.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalColor(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalcolor-2-feld-vorheriger-datensatz--skriptfunktion"></a>
#### 2. Feld „Vorheriger Datensatz“ – Skriptfunktion

**Parameter und Ablauf:**

- 1 ist die vorherige Zeile, nicht serial=1.
- Der durch die Suche ausgewählte Eintrag GetFoundedText/Line* wird nicht verändert.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalColor(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalcolor-3-wert-vor-der-nächsten-aktion-speichern--skriptklasse"></a>
#### 3. Wert vor der nächsten Aktion speichern – Skriptklasse

**Parameter und Ablauf:**

- value kopiert das Feld zum Zeitpunkt des Aufrufs. Beim Warten wird die Variable nicht aktualisiert.
- Um die aktuelle Zeile 0 erneut zu lesen, rufen Sie den Befehl erneut auf; Dies kann bereits ein weiterer Eintrag sein.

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
        var value = UO.JournalColor(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journalcolor-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-journalcolor-uojournalcolorindex--uojournalcolorinteger"></a>
#### `UO.JournalColor(index)` — `UO.JournalColor(Integer)`

**Parameter:** `index` (Integer)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalColor`](DE-Runtime-Helpers-8#helper-83a282b59164d61f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalColor`](DE-Runtime-Helpers-D#helper-d9a8be7a6f1f9354): `bridge.JournalColor(index)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string JournalColor(int index) => bridge.JournalColor(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journalserial"></a>

[Українська](UO-Commands-21#entry-api-uo-journalserial) · [Русский](RU-UO-Commands-21#entry-api-uo-journalserial) · [English](EN-UO-Commands-16#entry-api-uo-journalserial) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journalserial) · [Français](FR-UO-Commands-18#entry-api-uo-journalserial) · [Italiano](IT-UO-Commands-17#entry-api-uo-journalserial) · [Español](ES-UO-Commands-17#entry-api-uo-journalserial) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journalserial) · [日本語](JA-UO-Commands-19#entry-api-uo-journalserial) · [한국어](KO-UO-Commands-18#entry-api-uo-journalserial)

<a name="entry-api-uo-journalserial-uojournalserial"></a>
## UO.JournalSerial

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-journalserial-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.JournalSerial(object? index);
```

Liest das serial-Feld der Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.

<a name="entry-api-uo-journalserial-parameter"></a>
### Parameter

- `index` – Obligatorisch int – aktueller Index: 0 bedeutet die neueste Zeile, 1 – die vorherige. Indizes werden verschoben, wenn Nachrichten eintreffen. Dies ist keine serial-, keine ID-Variante des Musters und kein positives Ergebnis von InJournal.

<a name="entry-api-uo-journalserial-rückgabewert"></a>
### Rückgabewert

string - serial des Autors als 0x00001234; wenn der Index 0x00000000 falsch ist.

<a name="entry-api-uo-journalserial-verhalten"></a>
### Verhalten

- Bei jedem Aufruf wird die aktuelle Position ausgelesen. Für konsistenten Text und Felder desselben Datensatzes zuerst Journal(index), dann GetFoundedText/Line*. Nullwerte können echte Daten sein.

<a name="entry-api-uo-journalserial-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-journalserial-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.JournalSerial(0);
UO.Print("JournalSerial: " + Convert.ToString(result));
```

<a name="entry-api-uo-journalserial-1-neues-datensatzfeld--direktskript"></a>
#### 1. Neues Datensatzfeld – Direktskript

**Parameter und Ablauf:**

- 0 ist der Index der neuen Zeile. Das Vorhandensein eines Puffers wird überprüft.
- string - serial des Autors als 0x00001234; wenn der Index 0x00000000 falsch ist.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalSerial(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalserial-2-feld-vorheriger-datensatz--skriptfunktion"></a>
#### 2. Feld „Vorheriger Datensatz“ – Skriptfunktion

**Parameter und Ablauf:**

- 1 ist die vorherige Zeile, nicht serial=1.
- Der durch die Suche ausgewählte Eintrag GetFoundedText/Line* wird nicht verändert.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalSerial(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journalserial-3-wert-vor-der-nächsten-aktion-speichern--skriptklasse"></a>
#### 3. Wert vor der nächsten Aktion speichern – Skriptklasse

**Parameter und Ablauf:**

- value kopiert das Feld zum Zeitpunkt des Aufrufs. Beim Warten wird die Variable nicht aktualisiert.
- Um die aktuelle Zeile 0 erneut zu lesen, rufen Sie den Befehl erneut auf; Dies kann bereits ein weiterer Eintrag sein.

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
        var value = UO.JournalSerial(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journalserial-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-journalserial-uojournalserialindex--uojournalserialinteger"></a>
#### `UO.JournalSerial(index)` — `UO.JournalSerial(Integer)`

**Parameter:** `index` (Integer)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalSerial`](DE-Runtime-Helpers-1#helper-14f838d465e5408e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.JournalSerial`](DE-Runtime-Helpers-D#helper-d1c5e4d2e9f5248f): `bridge.JournalSerial(index)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string JournalSerial(int index) => bridge.JournalSerial(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-journaltimer"></a>

[Українська](UO-Commands-21#entry-api-uo-journaltimer) · [Русский](RU-UO-Commands-21#entry-api-uo-journaltimer) · [English](EN-UO-Commands-16#entry-api-uo-journaltimer) · [Deutsch](DE-UO-Commands-17#entry-api-uo-journaltimer) · [Français](FR-UO-Commands-18#entry-api-uo-journaltimer) · [Italiano](IT-UO-Commands-17#entry-api-uo-journaltimer) · [Español](ES-UO-Commands-17#entry-api-uo-journaltimer) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-journaltimer) · [日本語](JA-UO-Commands-19#entry-api-uo-journaltimer) · [한국어](KO-UO-Commands-18#entry-api-uo-journaltimer)

<a name="entry-api-uo-journaltimer-uojournaltimer"></a>
## UO.JournalTimer

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-journaltimer-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.JournalTimer(object? index);
```

Liest das Zeitstempelfeld einer Zeile am aktuellen Index, ohne den ausgewählten Eintrag zu ändern.

<a name="entry-api-uo-journaltimer-parameter"></a>
### Parameter

- `index` – Obligatorisch int – aktueller Index: 0 bedeutet die neueste Zeile, 1 – die vorherige. Indizes werden verschoben, wenn Nachrichten eintreffen. Dies ist keine serial-, keine ID-Variante des Musters und kein positives Ergebnis von InJournal.

<a name="entry-api-uo-journaltimer-rückgabewert"></a>
### Rückgabewert

int – Aufnahmebezeichnung in Millisekunden ab dem Start der Laufzeit, kompatibel mit Now(). 0 für die Aufnahme vor der Laufzeit; -1 für ungültigen Index/Zeit. Dies ist nicht das Alter des Rekords oder Zehntelsekunden UO.Timer().

<a name="entry-api-uo-journaltimer-verhalten"></a>
### Verhalten

- Bei jedem Aufruf wird die aktuelle Position ausgelesen. Für konsistenten Text und Felder desselben Datensatzes zuerst Journal(index), dann GetFoundedText/Line*. Nullwerte können echte Daten sein.

<a name="entry-api-uo-journaltimer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-journaltimer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.JournalTimer(0);
UO.Print("JournalTimer: " + Convert.ToString(result));
```

<a name="entry-api-uo-journaltimer-1-neues-datensatzfeld--direktskript"></a>
#### 1. Neues Datensatzfeld – Direktskript

**Parameter und Ablauf:**

- 0 ist der Index der neuen Zeile. Das Vorhandensein eines Puffers wird überprüft.
- int – Aufnahmebezeichnung in Millisekunden ab dem Start der Laufzeit, kompatibel mit Now(). 0 für die Aufnahme vor der Laufzeit; -1 für ungültigen Index/Zeit. Dies ist nicht das Alter des Rekords oder Zehntelsekunden UO.Timer().

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.JournalTimer(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journaltimer-2-feld-vorheriger-datensatz--skriptfunktion"></a>
#### 2. Feld „Vorheriger Datensatz“ – Skriptfunktion

**Parameter und Ablauf:**

- 1 ist die vorherige Zeile, nicht serial=1.
- Der durch die Suche ausgewählte Eintrag GetFoundedText/Line* wird nicht verändert.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.JournalTimer(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-journaltimer-3-wert-vor-der-nächsten-aktion-speichern--skriptklasse"></a>
#### 3. Wert vor der nächsten Aktion speichern – Skriptklasse

**Parameter und Ablauf:**

- value kopiert das Feld zum Zeitpunkt des Aufrufs. Beim Warten wird die Variable nicht aktualisiert.
- Um die aktuelle Zeile 0 erneut zu lesen, rufen Sie den Befehl erneut auf; Dies kann bereits ein weiterer Eintrag sein.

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
        var value = UO.JournalTimer(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-journaltimer-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-journaltimer-uojournaltimerindex--uojournaltimerinteger"></a>
#### `UO.JournalTimer(index)` — `UO.JournalTimer(Integer)`

**Parameter:** `index` (Integer)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.JournalTimer`](DE-Runtime-Helpers-0#helper-0c35a47d75a68f4f).
- [`InjectionScript.Runtime.InjectionApiUO.JournalEntryTime`](DE-Runtime-Helpers-6#helper-6f9bab2b0df7c587): `JournalEntryTime(index)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int JournalTimer(int index) => JournalEntryTime(index);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-keepgumpopen"></a>

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen"></a>
<a name="entry-api-uo-keepgumpopen-uokeepgumpopen"></a>
## UO.KeepGumpOpen

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-keepgumpopen)

[Українська](UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-keepgumpopen)

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-signatures"></a>
<a name="entry-api-uo-keepgumpopen-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.KeepGumpOpen();
void UO.KeepGumpOpen(object selector);
void UO.KeepGumpOpen(object selector, bool enabled);
```

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-purpose"></a>
<a name="entry-api-uo-keepgumpopen-zweck"></a>
### Zweck

Spielfenster geöffnet halten.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-parameters"></a>
<a name="entry-api-uo-keepgumpopen-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `selector` | `object` | `"last"` wählt den letzten Server-Gump oder, falls keiner besteht, den letzten logischen Behälter. `"all"` gilt für alle passenden Fenster; eine Zahl ungleich null bezeichnet eine Gump-ID oder Behälter-Serial. Ein unbekanntes Fenster führt zu einem Fehler. |
| `enabled` | `bool` | `true` verhindert nur das lokale automatische Schließen wegen Entfernung; `false` stellt es wieder her. Ohne dieses Argument gilt `true`. |

`KeepGumpOpen()` = `KeepGumpOpen("last", true)`.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-returns"></a>
<a name="entry-api-uo-keepgumpopen-rückgabewert"></a>
### Rückgabewert

`void`.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-ownership"></a>
<a name="entry-api-uo-keepgumpopen-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Richtlinie gehört zur Spielsitzung und zu konkreten Serverfenstern, nicht zum grafischen Profile. Sie bleibt nach Skriptende und beim Trennen der Oberfläche bestehen. Der passende Befehl, das Schließen des Fensters oder ein Zurücksetzen der Welt entfernt sie.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-behavior"></a>
<a name="entry-api-uo-keepgumpopen-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Die logische Fensterrichtlinie der Sitzung steuert die echten lokalen Entfernungsprüfungen. `all` gilt auch für spätere passende Fenster; false für ein Fenster kann eine Ausnahme zu all bilden.

`GumpRetentionPolicy → PlayerMobile.CloseRangedGumps / SessionContainers / SessionServerGumps`.

Serverseitiges Schließen, Objektlöschung und ausdrückliches Schließen durch den Benutzer bleiben wirksam. Ein behaltenes Fenster erlaubt keine Serveraktionen oder aktuellen Inhalte außerhalb der Serverregeln.

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-examples"></a>
<a name="entry-api-uo-keepgumpopen-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
UO.KeepGumpOpen("last", true);
UO.Print("The last server window is protected from local distance auto-close.");
```

```csharp
UO.KeepGumpOpen("all", true);
UO.Wait(2000);
UO.KeepGumpOpen("all", false);
UO.Print("Normal local distance auto-close is restored.");
```

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-chat"></a>
<a name="entry-api-uo-keepgumpopen-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,KeepGumpOpen last true
,KeepGumpOpen all false
,KeepGumpOpen 0x40001234 true
```

<a name="entry-api-uo-keepgumpopen-uo-keepgumpopen-related"></a>
<a name="entry-api-uo-keepgumpopen-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings)


<a name="entry-api-uo-keypress"></a>

[Українська](UO-Commands-21#entry-api-uo-keypress) · [Русский](RU-UO-Commands-21#entry-api-uo-keypress) · [English](EN-UO-Commands-16#entry-api-uo-keypress) · [Deutsch](DE-UO-Commands-17#entry-api-uo-keypress) · [Français](FR-UO-Commands-18#entry-api-uo-keypress) · [Italiano](IT-UO-Commands-17#entry-api-uo-keypress) · [Español](ES-UO-Commands-17#entry-api-uo-keypress) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-keypress) · [日本語](JA-UO-Commands-19#entry-api-uo-keypress) · [한국어](KO-UO-Commands-18#entry-api-uo-keypress)

<a name="entry-api-uo-keypress-uokeypress"></a>
## UO.KeyPress

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-keypress-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.KeyPress(object? key);
void UO.KeyPress(object? key, object? count);
void UO.KeyPress(object? key, object? count, object? delay);
```

Synthetisiert einen oder mehrere virtuelle Tastendrücke.

<a name="entry-api-uo-keypress-parameter"></a>
### Parameter

- `key` – int virtuelle Windows-Taste, reduziert auf byte. Es handelt sich weder um eine Zeichenfolge noch um ein ID-Ziel.
- `count` – Optionale Anzahl von Wiederholungen, Standard 1. 0/negativ – kein Drücken oder Warten.
- `delay` – Optionale Pause von Millisekunden nach jedem Drücken, einschließlich des letzten; Der Standardwert ist 105. Übertragen durch Bridge.Wait ohne weitere Einschränkung durch diese Funktion.

<a name="entry-api-uo-keypress-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-keypress-verhalten"></a>
### Verhalten

- Press leitet alle Formulare an KeyPress weiter. KeyPress führt eine Schleife aus count>0: Brücke.KeyPress(Taste), Brücke.Wait(Verzögerung), Anzahl--. Bridge sendet user32 keybd_event nach unten/oben.
- Erfordert offenes Graphics ClassicUO mit Eingabefokus; andernfalls gibt RequireGameInput einen Fehler aus. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls wird nicht zurückgegeben.

<a name="entry-api-uo-keypress-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-keypress-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.KeyPress");
UO.KeyPress(0x70);
```

<a name="entry-api-uo-keypress-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Synthetisiert einen oder mehrere virtuelle Tastendrücke.

```csharp
UO.KeyPress(0x70);
```

<a name="entry-api-uo-keypress-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Press leitet alle Formulare an KeyPress weiter. KeyPress führt eine Schleife aus count>0: Brücke.KeyPress(Taste), Brücke.Wait(Verzögerung), Anzahl--. Bridge sendet user32 keybd_event nach unten/oben.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.KeyPress(0x70, 2, 250);
    return null;
}
```

<a name="entry-api-uo-keypress-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Erfordert offenes Graphics ClassicUO mit Eingabefokus; andernfalls gibt RequireGameInput einen Fehler aus. Der Klick verarbeitet die aktuelle Schnittstelle/das aktuelle Makro, das Ergebnis des Serverbefehls wird nicht zurückgegeben.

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
        UO.KeyPress(0x70, 0);
        UO.Print("Zero count sends no key");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-keypress-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-keypress-uokeypresskey--uokeypressinteger"></a>
#### `UO.KeyPress(key)` — `UO.KeyPress(Integer)`

**Parameter:** `key` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](DE-Runtime-Helpers-B#helper-bf13ca12b8aed727).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](DE-Runtime-Helpers-E#helper-e08ad21e0d20a63d): `KeyPress(key, 1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key) => KeyPress(key, 1);
```

<a name="entry-api-uo-keypress-uokeypresskey-count--uokeypressintegerinteger"></a>
#### `UO.KeyPress(key, count)` — `UO.KeyPress(Integer,Integer)`

**Parameter:** `key` (Integer), `count` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](DE-Runtime-Helpers-E#helper-e08ad21e0d20a63d).
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](DE-Runtime-Helpers-4#helper-40017d6d528c3ba6): `KeyPress(key, count, 105)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count) => KeyPress(key, count, 105);
```

<a name="entry-api-uo-keypress-uokeypresskey-count-delay--uokeypressintegerintegerinteger"></a>
#### `UO.KeyPress(key, count, delay)` — `UO.KeyPress(Integer,Integer,Integer)`

**Parameter:** `key` (Integer), `count` (Integer), `delay` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.KeyPress`](DE-Runtime-Helpers-4#helper-40017d6d528c3ba6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.KeyPress`](DE-Runtime-Helpers-F#helper-f2bbd82ff5829c85): `bridge.KeyPress(key)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Wait`](DE-Runtime-Helpers-1#helper-1cb3a0d87fe32793): `bridge.Wait(delay)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void KeyPress(int key, int count, int delay)

        {

            while (count > 0)

            {

                bridge.KeyPress(key);

                bridge.Wait(delay);

                count--;

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lclick"></a>

[Українська](UO-Commands-21#entry-api-uo-lclick) · [Русский](RU-UO-Commands-21#entry-api-uo-lclick) · [English](EN-UO-Commands-16#entry-api-uo-lclick) · [Deutsch](DE-UO-Commands-17#entry-api-uo-lclick) · [Français](FR-UO-Commands-18#entry-api-uo-lclick) · [Italiano](IT-UO-Commands-17#entry-api-uo-lclick) · [Español](ES-UO-Commands-17#entry-api-uo-lclick) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lclick) · [日本語](JA-UO-Commands-19#entry-api-uo-lclick) · [한국어](KO-UO-Commands-18#entry-api-uo-lclick)

<a name="entry-api-uo-lclick-uolclick"></a>
## UO.LClick

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-lclick-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.LClick(object? x, object? y);
```

Synthetisiert einen einzelnen Mausklick: linke Taste.

<a name="entry-api-uo-lclick-parameter"></a>
### Parameter

- `x` – int X in ClassicUO-Fensterpixeln, nicht in Weltkoordinaten.
- `y` – int Y in ClassicUO-Fensterpixeln, nicht in Weltkoordinaten.

<a name="entry-api-uo-lclick-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-lclick-verhalten"></a>
### Verhalten

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow und dann MouseButton einmal nach unten/oben. Zwischen Doppelklicks gibt es keine Pause.
- Erfordert ein geöffnetes ClassicUO-Grafikfenster mit Eingabefokus; andernfalls wirft RequireGameInput InvalidOperationException. user32 mouse_event ist unter Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

<a name="entry-api-uo-lclick-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-lclick-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.LClick");
UO.LClick(100, 100);
```

<a name="entry-api-uo-lclick-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Synthetisiert einen einzelnen Mausklick: linke Taste.

```csharp
UO.LClick(100, 100);
```

<a name="entry-api-uo-lclick-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow und dann MouseButton einmal nach unten/oben. Zwischen Doppelklicks gibt es keine Pause.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LClick(x, y);
    return null;
}
```

<a name="entry-api-uo-lclick-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Erfordert ein geöffnetes ClassicUO-Grafikfenster mit Eingabefokus; andernfalls wirft RequireGameInput InvalidOperationException. user32 mouse_event ist unter Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lclick-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-lclick-uolclickx-y--uolclickintegerinteger"></a>
#### `UO.LClick(x, y)` — `UO.LClick(Integer,Integer)`

**Parameter:** `x` (Integer), `y` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.LClick`](DE-Runtime-Helpers-B#helper-b2a0be5ea5699171).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LClick`](DE-Runtime-Helpers-E#helper-ee3bc2e231659a50): `bridge.LClick(x, y)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void LClick(int x, int y) => bridge.LClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ldblclick"></a>

[Українська](UO-Commands-21#entry-api-uo-ldblclick) · [Русский](RU-UO-Commands-21#entry-api-uo-ldblclick) · [English](EN-UO-Commands-16#entry-api-uo-ldblclick) · [Deutsch](DE-UO-Commands-17#entry-api-uo-ldblclick) · [Français](FR-UO-Commands-18#entry-api-uo-ldblclick) · [Italiano](IT-UO-Commands-17#entry-api-uo-ldblclick) · [Español](ES-UO-Commands-17#entry-api-uo-ldblclick) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-ldblclick) · [日本語](JA-UO-Commands-19#entry-api-uo-ldblclick) · [한국어](KO-UO-Commands-18#entry-api-uo-ldblclick)

<a name="entry-api-uo-ldblclick-uoldblclick"></a>
## UO.LDblClick

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-ldblclick-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.LDblClick(object? x, object? y);
```

Synthetisiert einen doppelten Mausklick: linke Taste.

<a name="entry-api-uo-ldblclick-parameter"></a>
### Parameter

- `x` – int X in ClassicUO-Fensterpixeln, nicht in Weltkoordinaten.
- `y` – int Y in ClassicUO-Fensterpixeln, nicht in Weltkoordinaten.

<a name="entry-api-uo-ldblclick-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-ldblclick-verhalten"></a>
### Verhalten

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann MouseButton zweimal nach unten/oben. Zwischen Doppelklicks gibt es keine Pause.
- Erfordert ein geöffnetes ClassicUO-Grafikfenster mit Eingabefokus; andernfalls wirft RequireGameInput InvalidOperationException. user32 mouse_event ist unter Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

<a name="entry-api-uo-ldblclick-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-ldblclick-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.LDblClick");
UO.LDblClick(100, 100);
```

<a name="entry-api-uo-ldblclick-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Synthetisiert einen doppelten Mausklick: linke Taste.

```csharp
UO.LDblClick(100, 100);
```

<a name="entry-api-uo-ldblclick-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge ruft WarpMouse(x,y) auf, aktualisiert Mouse.Position und SDL_WarpMouseInWindow, dann MouseButton zweimal nach unten/oben. Zwischen Doppelklicks gibt es keine Pause.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 120;
    var y = 140;
    UO.LDblClick(x, y);
    return null;
}
```

<a name="entry-api-uo-ldblclick-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Erfordert ein geöffnetes ClassicUO-Grafikfenster mit Eingabefokus; andernfalls wirft RequireGameInput InvalidOperationException. user32 mouse_event ist unter Windows verfügbar. Die Schaltfläche/das Objekt unter dem Punkt hängt von der aktuellen Schnittstelle ab.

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
        ClickAt(100, 100);
        return null;
    }

    void ClickAt(dynamic x, dynamic y)
    {
        UO.LDblClick(x, y);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ldblclick-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-ldblclick-uoldblclickx-y--uoldblclickintegerinteger"></a>
#### `UO.LDblClick(x, y)` — `UO.LDblClick(Integer,Integer)`

**Parameter:** `x` (Integer), `y` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.LDblClick`](DE-Runtime-Helpers-B#helper-bf2a627e05e1d679).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LDblClick`](DE-Runtime-Helpers-5#helper-5e8a900043d0a164): `bridge.LDblClick(x, y)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void LDblClick(int x, int y) => bridge.LDblClick(x, y);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-losoptions"></a>

[Українська](UO-Commands-21#entry-api-uo-losoptions) · [Русский](RU-UO-Commands-21#entry-api-uo-losoptions) · [English](EN-UO-Commands-16#entry-api-uo-losoptions) · [Deutsch](DE-UO-Commands-17#entry-api-uo-losoptions) · [Français](FR-UO-Commands-18#entry-api-uo-losoptions) · [Italiano](IT-UO-Commands-17#entry-api-uo-losoptions) · [Español](ES-UO-Commands-17#entry-api-uo-losoptions) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-losoptions) · [日本語](JA-UO-Commands-19#entry-api-uo-losoptions) · [한국어](KO-UO-Commands-18#entry-api-uo-losoptions)

<a name="entry-api-uo-losoptions-uolosoptions"></a>
## UO.LOSOptions

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-losoptions-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LOSOptions();
dynamic UO.LOSOptions(object? value);
```

Liest oder speichert die lokale Parametermaske LOS Laufzeit.

<a name="entry-api-uo-losoptions-parameter"></a>
### Parameter

- `value` – Optional int; Kein Argument, schreibgeschützt. In diesem Thread werden der Bereich und einzelne Bits nicht überprüft. Der Moll byte (Wert & 0xFF) wählt den Algorithmus 1..4; andere Werte des Moll-byte in CheckLosCell verwenden den 3-Algorithmus. Die Algorithmen 1/2 blockieren Wände und unpassierbar, 3 blockieren zusätzlich NoShoot und 4 aktivieren NoShoot nur mit 0x200 und erlauben Fensterhindernisse nur mit 0x400. Bit 0x100 überprüft zusätzlich beide Seitenzellen jedes diagonalen Strahlschritts für jeden ausgewählten Algorithmus. value=0 deaktiviert die zusätzlichen CheckLosCell/Diagonalprüfungen, BadLocations und CheckWorldStep bleiben jedoch bestehen. Zum Beispiel wählt 4+0x100+0x200+0x400 Benutzerdefiniert mit drei Flags aus; Setter behält den ursprünglichen int bei, nicht den normalisierten Algorithmus.

<a name="entry-api-uo-losoptions-rückgabewert"></a>
### Rückgabewert

int - Zustand.LosOptions nach möglicher Aufnahme. Dies ist ein Parametercode/eine Parametermaske, nicht bool und nicht das Ergebnis einer Sichtbarkeitsprüfung.

<a name="entry-api-uo-losoptions-verhalten"></a>
### Verhalten

- ExecuteClientApiCompatibility weist den Status zu. LosOptions hat ein Argument angegeben und gibt dasselbe Feld zurück. Der Aufruf führt CheckLOS nicht aus und prüft keine Wände.
- Die Einstellung gehört zur Laufzeit. Es garantiert keine Serversichtbarkeit und ist keine Möglichkeit, durch Hindernisse zu navigieren.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.
- Minor byte (Wert & 0xFF) wählt Algorithmus 1..4; andere Werte des Moll-byte in CheckLosCell verwenden den 3-Algorithmus. Die Algorithmen 1/2 blockieren Mauer und unpassierbar, 3 zusätzlich NoShoot und 4 aktiviert NoShoot nur mit 0x200 und erlaubt Fensterhindernisse nur mit 0x400. Bit 0x100 überprüft zusätzlich beide Seitenzellen jedes diagonalen Strahlschritts für jeden ausgewählten Algorithmus. value=0 deaktiviert die zusätzlichen CheckLosCell/Diagonalprüfungen, BadLocations und CheckWorldStep bleiben jedoch bestehen. Zum Beispiel wählt 4+0x100+0x200+0x400 Benutzerdefiniert mit drei Flags aus; Setter behält den ursprünglichen int bei, nicht den normalisierten Algorithmus.
- Ein Balken mit einer Länge ungleich Null liest nur die aktuell geladene _world.Map/World.Map: via CheckWorldStep benötigt WorldNum == _world.MapIndex und Live Player.Pathfinder. Eine andere Facette ist nicht geladen oder angefordert; Es gibt keine Karte/Charakter/Pfadfinder oder der Schritt ist nicht verfügbar - 0. Durch das Ausschließen von identischem X/Y wird der gesamte Zellzyklus übersprungen: mit X/Y in 0..65535, WorldNum V 0..255 und abs(Zvon-Zto)<=20 kehrt zurück 1 auch ohne geladene Karte oder mit einer anderen Kartennummer. Dies ist kein Beweis für die Geometrie oder Erreichbarkeit. Das Ergebnis ist lokal, keine Lösung LOS Server.
- CheckLosCell umgeht das geladene Land/Static/Multi/Item einer Zelle. Unpassierbare Landblöcke mit abs(rayZ-land.Z)<=20. Die Static/Multi/Item-Flags sind nur im Bereich Tile.Z-2 . gültig. Tile.Z+max(1,Height)+2; Das zulässige benutzerdefinierte Fenster wird übersprungen, bis „Wand/Unpassierbar/NoShoot“ aktiviert ist. X/Y-Strahl verwendet Bresenham, maximale 4096 Schritte; Z wird von Flächen CheckWorldStep genommen, nicht auf Zto interpoliert, die endgültige Höhentoleranz beträgt 20.

<a name="entry-api-uo-losoptions-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-losoptions-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LOSOptions();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-losoptions-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest oder speichert die lokale Parametermaske LOS Laufzeit.

```csharp
UO.Print(UO.LOSOptions());
```

<a name="entry-api-uo-losoptions-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteClientApiCompatibility weist den Status zu. LosOptions hat ein Argument angegeben und gibt dasselbe Feld zurück. Der Aufruf führt CheckLOS nicht aus und prüft keine Wände.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var before = UO.LOSOptions();
    UO.Print(UO.LOSOptions(0));
    UO.LOSOptions(before);
    return null;
}
```

<a name="entry-api-uo-losoptions-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die Einstellung gehört zur Laufzeit. Es garantiert keine Serversichtbarkeit und ist keine Möglichkeit, durch Hindernisse zu navigieren.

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
        var original = UO.LOSOptions();
        UO.LOSOptions(original);
        UO.Print(Convert.ToString(UO.LOSOptions() == original));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-losoptions-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-losoptions-uolosoptions--uolosoptions"></a>
#### `UO.LOSOptions()` — `UO.LOSOptions()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-e5ca073e2ccb7f25).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<a name="entry-api-uo-losoptions-uolosoptionsvalue--uolosoptionsany"></a>
#### `UO.LOSOptions(value)` — `UO.LOSOptions(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-e5ca073e2ccb7f25).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "losoptions": if (arguments.Length > 0) state.LosOptions = Arg(0); return new InjectionValue(state.LosOptions);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lastgump"></a>

[Українська](UO-Commands-21#entry-api-uo-lastgump) · [Русский](RU-UO-Commands-21#entry-api-uo-lastgump) · [English](EN-UO-Commands-16#entry-api-uo-lastgump) · [Deutsch](DE-UO-Commands-17#entry-api-uo-lastgump) · [Français](FR-UO-Commands-18#entry-api-uo-lastgump) · [Italiano](IT-UO-Commands-17#entry-api-uo-lastgump) · [Español](ES-UO-Commands-17#entry-api-uo-lastgump) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lastgump) · [日本語](JA-UO-Commands-19#entry-api-uo-lastgump) · [한국어](KO-UO-Commands-18#entry-api-uo-lastgump)

<a name="entry-api-uo-lastgump-uolastgump"></a>
## UO.LastGump

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-lastgump-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LastGump(object? identifier);
dynamic UO.LastGump(object? identifier, object? key);
```

Liest ein Feld des ausgewählten Server-Gumps. Verwendet das von diesem Skript ausgewählte Fenster oder das letzte Element der aktuellen Liste.

<a name="entry-api-uo-lastgump-parameter"></a>
### Parameter

- `identifier` - string Groß- und Kleinschreibung wird nicht beachtet. Alle unterstützten Werte und Ergebnistypen werden im Abschnitt „Rückgaben“ aufgeführt. Unbekannter Name gibt eine leere Zeichenfolge zurück.
- `key` – Optional int, Standard – 1. Index mit 0 für Schaltfläche/Text/object/Befehl; Dies ist keine ID-Steuerung. Ein negativer Index und außerhalb der Grenzen führen zu 0 für Schaltflächen oder einer leeren Zeichenfolge für Textfelder. Andere Bezeichner verwenden keinen Schlüssel.

<a name="entry-api-uo-lastgump-rückgabewert"></a>
### Rückgabewert

Die Art des Ergebnisses hängt vom Identifikator ab. int: buttonlen – Anzahl der regulären Tasten; button – ButtonID nach Indexschlüssel; textlen – Anzahl der verfügbaren Textelemente; injid – aktueller Fensterindex; antwortete – 0 (Antwortverlauf wird nicht gespeichert); inclient – ​​1 für ein gefundenes Live-Fenster, 0 falls nicht vorhanden; objectcount – Anzahl der Live-Steuerelemente, einschließlich verschachtelter. string: serial und Gumpid – Hex-Strings 0xXXXXXXXX; text – Elementtext am Indexschlüssel; object – Name des Steuerungstyps; Befehl – ​​Beschreibung des Steuerelements (Typ, Seite, ID, Koordinaten, Abmessungen und unterstützte Felder). Wenn kein Fenster vorhanden ist, ergeben numerische Bezeichner 0, Zeichenfolgenbezeichner eine leere Zeichenfolge. injid=0 ist ebenfalls ein gültiger erster Index: 0 allein beweist nicht das Fehlen eines Fensters. Dies ist kein Array oder Pascal TGumpInfo.

<a name="entry-api-uo-lastgump-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- SelectGump/InfoGump gibt das ausgewählte Fenster nur in der aktuellen Laufzeit an. Wenn das ausgewählte Fenster geschlossen ist, wird das letzte Element in der aktuellen Liste verwendet, das nicht unbedingt das aktuellste Element ist.
- textlen/text beziehen sich auf die verfügbaren Textsteuerelemente, nicht auf den ursprünglichen String-Pool des Serverpakets. object/Befehl bezieht sich auf den gesamten Baum der Live-Steuerelemente. Indizes aus verschiedenen Listen können nicht gemischt werden.
- Jeder Aufruf liest den aktuellen Zustand separat aus. Für übereinstimmende serial, GumpID und Listen verwenden Sie GetGumpInfo.

<a name="entry-api-uo-lastgump-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-lastgump-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LastGump("gumpid");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lastgump-1-id-des-ausgewählten-fensters-lesen--direktskript"></a>
#### 1. ID des ausgewählten Fensters lesen – Direktskript

**Parameter und Ablauf:**

- gumpid und serial geben Strings zurück, die bereits hexadezimal formatiert sind; kein zusätzliches Hex erforderlich. Leere Zeilen bedeuten, dass beim Lesen kein Fenster vorhanden ist.

```csharp
var id = UO.LastGump("gumpid");
var serial = UO.LastGump("serial");
UO.Print(id + " / " + serial);
```

<a name="entry-api-uo-lastgump-2-buttonid-aufzählen--skriptfunktion"></a>
#### 2. ButtonID aufzählen – Skriptfunktion

**Parameter und Ablauf:**

- buttonlen – Anzahl der Knöpfe; i ist der Index der Zeile von 0 bis count-1. Schaltfläche – ID für Antwort, nicht für Grafiken oder Index. Wenn Sie das Fenster wechseln, lesen Sie die Liste erneut.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var count = UO.LastGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.LastGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-lastgump-3-text-nach-der-auswahl-lesen--skriptklasse"></a>
#### 3. Text nach der Auswahl lesen – Skriptklasse

**Parameter und Ablauf:**

- 0x12345678 ist ein Beispiel für GumpID/serial, ersetzen Sie ID durch die gewünschte Form. text mit key=0 liest das erste verfügbare Textsteuerelement; Dies ist eine andere Liste als die Schaltfläche.
- SelectGump meldet das Fehlen des angegebenen Fensters, blockiert jedoch nicht das nachfolgende Lesen: Überprüfen Sie das zurückgegebene Gumpid bei Bedarf separat.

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.LastGump("inclient")))
        {
            var count = UO.LastGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.LastGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lastgump-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-lastgump-uolastgumpidentifier--uolastgumpstring"></a>
#### `UO.LastGump(identifier)` — `UO.LastGump(String)`

**Parameter:** `identifier` (String)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](DE-Runtime-Helpers-4#helper-401e20bd202fb9a7).
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](DE-Runtime-Helpers-7#helper-7961ca739090ec56): `LastGump(identifier, -1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier) => LastGump(identifier, -1);
```

<a name="entry-api-uo-lastgump-uolastgumpidentifier-key--uolastgumpstringinteger"></a>
#### `UO.LastGump(identifier, key)` — `UO.LastGump(String,Integer)`

**Parameter:** `identifier` (String), `key` (Integer)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.LastGump`](DE-Runtime-Helpers-7#helper-7961ca739090ec56).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertGumpValue`](DE-Runtime-Helpers-B#helper-b45c2c620d345f06): `ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetGumpValue`](DE-Runtime-Helpers-1#helper-194482a749b7eca4): `bridge.GetGumpValue(-1, identifier, key)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public InjectionValue LastGump(string identifier, int key) => ConvertGumpValue(identifier, bridge.GetGumpValue(-1, identifier, key));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-lastjournalmessage"></a>

[Українська](UO-Commands-21#entry-api-uo-lastjournalmessage) · [Русский](RU-UO-Commands-21#entry-api-uo-lastjournalmessage) · [English](EN-UO-Commands-16#entry-api-uo-lastjournalmessage) · [Deutsch](DE-UO-Commands-17#entry-api-uo-lastjournalmessage) · [Français](FR-UO-Commands-18#entry-api-uo-lastjournalmessage) · [Italiano](IT-UO-Commands-17#entry-api-uo-lastjournalmessage) · [Español](ES-UO-Commands-17#entry-api-uo-lastjournalmessage) · [繁體中文](ZH-TW-UO-Commands-16#entry-api-uo-lastjournalmessage) · [日本語](JA-UO-Commands-19#entry-api-uo-lastjournalmessage) · [한국어](KO-UO-Commands-18#entry-api-uo-lastjournalmessage)

<a name="entry-api-uo-lastjournalmessage-uolastjournalmessage"></a>
## UO.LastJournalMessage

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-lastjournalmessage-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LastJournalMessage();
```

Liest den Text des neuesten lokalen Protokolleintrags.

<a name="entry-api-uo-lastjournalmessage-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-lastjournalmessage-rückgabewert"></a>
### Rückgabewert

string – Text des neuen Eintrags; leere Zeichenfolge, wenn kein Protokoll vorhanden ist oder der Eintrag selbst leeren Text enthält.

<a name="entry-api-uo-lastjournalmessage-verhalten"></a>
### Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Aktualisiert die Zeilen*-Auswahl und die Felder auf die gleiche Weise wie Journal(0).

<a name="entry-api-uo-lastjournalmessage-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-lastjournalmessage-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LastJournalMessage();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-lastjournalmessage-1-text-lesen-und-speichern--direktskript"></a>
#### 1. Text lesen und speichern – Direktskript

**Parameter und Ablauf:**

- Es gibt keine Argumente; text kopiert die aktuelle letzte Zeile.
- Der Ausdruck nach dem Lesen kann selbst zur letzten Nachricht werden.

```csharp
var text = UO.LastJournalMessage();
UO.Print(text);
```

<a name="entry-api-uo-lastjournalmessage-2-teilzeichenfolge-prüfen--skriptfunktion"></a>
#### 2. Teilzeichenfolge prüfen – Skriptfunktion

**Parameter und Ablauf:**

- FindText gibt die Position von 1 oder 0 zurück. Es wird nur die letzte Zeile überprüft.
- Um das gesamte Protokoll zu durchsuchen, verwenden Sie InJournal.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.LastJournalMessage();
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

<a name="entry-api-uo-lastjournalmessage-3-mit-suchergebnis-vergleichen--skriptklasse"></a>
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
        var latest = UO.LastJournalMessage();
        UO.Print("Found: " + matched);
        UO.Print("Latest: " + latest);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-lastjournalmessage-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-lastjournalmessage-uolastjournalmessage--uolastjournalmessage"></a>
#### `UO.LastJournalMessage()` — `UO.LastJournalMessage()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#helper-9262b63927d260f2).
- [`InjectionScript.Runtime.InjectionApiUO.GetJournalText`](DE-Runtime-Helpers-0#helper-06acf6150c9a526d): `GetJournalText(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "lastjournalmessage": return new InjectionValue(GetJournalText(0));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


