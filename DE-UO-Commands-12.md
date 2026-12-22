# UO-Befehle 12

<a name="entry-api-uo-getname"></a>

[Українська](UO-Commands-14#entry-api-uo-getname) · [Русский](RU-UO-Commands-14#entry-api-uo-getname) · [English](EN-UO-Commands-11#entry-api-uo-getname) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getname) · [Français](FR-UO-Commands-12#entry-api-uo-getname) · [Italiano](IT-UO-Commands-11#entry-api-uo-getname) · [Español](ES-UO-Commands-11#entry-api-uo-getname) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getname) · [日本語](JA-UO-Commands-13#entry-api-uo-getname) · [한국어](KO-UO-Commands-12#entry-api-uo-getname)

<a name="entry-api-uo-getname-uogetname"></a>
## UO.GetName

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getname-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GetName();
string UO.GetName(object? id);
```

Liest den Namen eines dem Client bekannten Gegenstands oder Charakters.

<a name="entry-api-uo-getname-parameter"></a>
### Parameter

- `id` ist die Seriennummer/ID des Objekts, nicht graphic/type. Zahl, Hex-String, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird durch Exists überprüft. Das registrierte Formular ohne Argumente verwendet self.

<a name="entry-api-uo-getname-rückgabewert"></a>
### Rückgabewert

string – Objektname. Ein unbekanntes Objekt oder ein noch nicht ermittelter Name führt zu der leeren Zeichenfolge „“. Dies ist nicht serial, nicht type oder die vollständige Liste der Eigenschaften aus dem Tooltip.

<a name="entry-api-uo-getname-verhalten"></a>
### Verhalten

- Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.
- Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.

<a name="entry-api-uo-getname-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getname-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetName();
UO.Print("GetName: " + Convert.ToString(result));
```

<a name="entry-api-uo-getname-1-charakternamen-drucken--direktes-skript"></a>
#### 1. Charakternamen drucken – direktes Skript

**Parameter und Ablauf:**

- Ohne Argument wird self verwendet.
- Das Ergebnis ist der Text des Namens, dieser kann direkt angezeigt werden.

```csharp
var name = UO.GetName();
UO.Print(name);
```

<a name="entry-api-uo-getname-2-unbekannter-zielname-verarbeiten--skriptfunktion"></a>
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

<a name="entry-api-uo-getname-3-vergleichen-sie-namen-ohne-berücksichtigung-der-groß--und-kleinschreibung--skriptklasse"></a>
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
<a name="entry-api-uo-getname-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getname-uogetname--uogetname"></a>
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

<a name="entry-api-uo-getname-uogetnameid--uogetnameany"></a>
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

<a name="entry-api-uo-getname-uogetnameid--uogetnameinteger"></a>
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

<a name="entry-api-uo-getname-uogetnameid--uogetnamestring"></a>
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


<a name="entry-api-uo-getnextstepz"></a>

[Українська](UO-Commands-14#entry-api-uo-getnextstepz) · [Русский](RU-UO-Commands-14#entry-api-uo-getnextstepz) · [English](EN-UO-Commands-11#entry-api-uo-getnextstepz) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getnextstepz) · [Français](FR-UO-Commands-12#entry-api-uo-getnextstepz) · [Italiano](IT-UO-Commands-11#entry-api-uo-getnextstepz) · [Español](ES-UO-Commands-12#entry-api-uo-getnextstepz) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getnextstepz) · [日本語](JA-UO-Commands-13#entry-api-uo-getnextstepz) · [한국어](KO-UO-Commands-12#entry-api-uo-getnextstepz)

<a name="entry-api-uo-getnextstepz-uogetnextstepz"></a>
## UO.GetNextStepZ

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getnextstepz-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetNextStepZ(object? currX, object? currY, object? destX, object? destY, object? worldNum, object? currZ);
```

Berechnet die geschätzte Höhe der nächsten Stufe in der angegebenen Richtung.

<a name="entry-api-uo-getnextstepz-parameter"></a>
### Parameter

- `currX` – Anfangswelt X, normalerweise UO.GetX().
- `currY` – Anfangswelt Y, normalerweise UO.GetY().
- `destX` – X-Ziel. Um einen bestimmten Schritt zu überprüfen, übergeben Sie eine angrenzende Zelle.
- `destY` – Y-Ziel; Zusammen mit DestX legt es die Richtung eines Schritts fest und nicht die gesamte Route.
- `worldNum` – Karten-/Facettennummer; Verwenden Sie UO.WorldNum(). Es wird nur die aktuell geladene Karte gelesen.
- `currZ` – Anfangshöhe Z, normalerweise UO.GetZ(); Die geometrische Berechnung verwendet den Bereich -128..127.

<a name="entry-api-uo-getnextstepz-rückgabewert"></a>
### Rückgabewert

int – berechnetes Z des nächsten Schritts; 0 und negative Zahlen sind gültige Höhen. Wenn ein Charakter oder eine andere Karte 0 deaktiviert ist. Die Methode gibt die Z-Komponente der Prüfung zurück, auch wenn diese fehlschlägt; Die Nummer selbst ist keine Bestätigung der Passage. Für Flagge und Höhe zusammen verwenden Sie IsWorldCellPassable und lesen Sie [0]/[1].

<a name="entry-api-uo-getnextstepz-verhalten"></a>
### Verhalten

- Der Befehl liest die lokale Karte und löst keine Bewegung oder ein Ziel aus. Eine Zelle außerhalb der Kartengröße wird nicht durch eine Zelle in einer angrenzenden Spalte ersetzt.
- Die Höhe von Z, graphic/type, die Farbe von hue, Flaggen und Ausrüstungsebene haben unterschiedliche Bedeutungen. Null graphic oder Z=0 können gültige Daten sein; Überprüfen Sie das Ergebnisformular.
- Die Berechnung macht keinen Schritt und öffnet keine Tür. Es prüft die lokale Geometrie; Der Server kann die tatsächliche Bewegung ablehnen. Wenn die Brücke Z nicht zurückgibt, wird CurrZ verwendet.

<a name="entry-api-uo-getnextstepz-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getnextstepz-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetNextStepZ(UO.GetX(), UO.GetY(), UO.GetX() + 1, UO.GetY(), UO.WorldNum(), UO.GetZ());
UO.Print("GetNextStepZ: " + Convert.ToString(result));
```

<a name="entry-api-uo-getnextstepz-1-finden-sie-die-geschätzte-höhe-der-östlichen-stufe-heraus--direktes-skript"></a>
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

<a name="entry-api-uo-getnextstepz-2-reise-von-der-tatsächlichen-höhe-trennen-0--skriptfunktion"></a>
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

<a name="entry-api-uo-getnextstepz-3-überprüfen-sie-den-nächsten-schritt-aus-der-aktuellen-höhe--skriptklasse"></a>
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
<a name="entry-api-uo-getnextstepz-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getnextstepz-uogetnextstepzcurrx-curry-destx-desty-worldnum-currz--uogetnextstepzanyanyanyanyanyany"></a>
#### `UO.GetNextStepZ(currX, currY, destX, destY, worldNum, currZ)` — `UO.GetNextStepZ(Any,Any,Any,Any,Any,Any)`

**Parameter:** `currX` (Any), `currY` (Any), `destX` (Any), `destY` (Any), `worldNum` (Any), `currZ` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-036932991082b973).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](DE-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(4)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CheckWorldStep`](DE-Runtime-Helpers-3#helper-3c55a22e7586f433): `bridge.CheckWorldStep(Arg(0), Arg(1), Arg(5), Arg(2), Arg(3), Arg(4))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](DE-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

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


<a name="entry-api-uo-getnotoriety"></a>

[Українська](UO-Commands-14#entry-api-uo-getnotoriety) · [Русский](RU-UO-Commands-14#entry-api-uo-getnotoriety) · [English](EN-UO-Commands-11#entry-api-uo-getnotoriety) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getnotoriety) · [Français](FR-UO-Commands-12#entry-api-uo-getnotoriety) · [Italiano](IT-UO-Commands-11#entry-api-uo-getnotoriety) · [Español](ES-UO-Commands-12#entry-api-uo-getnotoriety) · [繁體中文](ZH-TW-UO-Commands-10#entry-api-uo-getnotoriety) · [日本語](JA-UO-Commands-13#entry-api-uo-getnotoriety) · [한국어](KO-UO-Commands-12#entry-api-uo-getnotoriety)

<a name="entry-api-uo-getnotoriety-uogetnotoriety"></a>
## UO.GetNotoriety

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getnotoriety-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetNotoriety();
int UO.GetNotoriety(object? id);
```

Liest den Ruf des Charakters aus dem Clientmodell.

<a name="entry-api-uo-getnotoriety-parameter"></a>
### Parameter

- `id` – Optionales Objekt nur in den angegebenen Einzelparameterformen: serial Zahl/Hex-Zeichenfolge, „self“, „lasttarget“ oder Name AddObject. Dies ist nicht graphic/type. Ohne Argumente wird der eigene Charakter gelesen. Bevor Sie ein anderes Objekt lesen, überprüfen Sie UO.Exists; Ein unbekannter Name öffnet den Bereich nicht.

<a name="entry-api-uo-getnotoriety-rückgabewert"></a>
### Rückgabewert

int – 0=unbekannt, 1=unschuldig, 2=Verbündeter, 3=grau, 4=kriminell, 5=Feind, 6=Mörder, 7=unverwundbar. Dies ist ein Statuscode, nicht hue, Karma oder Ruhm. Unbekannt mobile ergibt 0.

<a name="entry-api-uo-getnotoriety-verhalten"></a>
### Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getnotoriety-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getnotoriety-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(result));
```

<a name="entry-api-uo-getnotoriety-1-zeigen-sie-den-aktuellen-wert-ihres-charakters-an--direktes-skript"></a>
#### 1. Zeigen Sie den aktuellen Wert Ihres Charakters an – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente bezieht sich auf self. Der Ruf des Charakters wird im Wert gespeichert.
- Convert.ToString wandelt die auszugebende Zahl um und ändert die Bedeutung des Ergebnisses nicht.

```csharp
var value = UO.GetNotoriety();
UO.Print("GetNotoriety: " + Convert.ToString(value));
```

<a name="entry-api-uo-getnotoriety-2-wert-in-der-anwendungsvalidierung-verwenden--skriptfunktion"></a>
#### 2. Wert in der Anwendungsvalidierung verwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der Wert wird einmal ohne Argumente gelesen. Der Ruf des Charakters wird in der Berechnung oder der angezeigten Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetNotoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getnotoriety-3-eigenschaft-des-ausgewählten-objekts-lesen--skriptklasse"></a>
#### 3. Eigenschaft des ausgewählten Objekts lesen – Skriptklasse

**Parameter und Ablauf:**

- Das einzelne Argument wählt das Objekt lasttarget; sein serial muss dem Client bekannt sein. Grafik/type wird hier nicht übertragen.
- Die Daten eines anderen Objekts können auch bei positiven Exists unbekannt sein. Für die Koordinaten eines Gegenstands in einer Tasche wird die Position des Behälters ermittelt, nicht der Weltpunkt.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var targetValue = UO.GetNotoriety("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getnotoriety-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getnotoriety-uogetnotoriety--uogetnotoriety"></a>
#### `UO.GetNotoriety()` — `UO.GetNotoriety()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetNotoriety]`](DE-Runtime-Helpers-4#helper-417c2f66cdb83cef).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](DE-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<a name="entry-api-uo-getnotoriety-uogetnotorietyid--uogetnotorietyany"></a>
#### `UO.GetNotoriety(id)` — `UO.GetNotoriety(Any)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `int` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-e3a4bb53caaf97e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](DE-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getnotoriety": return new InjectionValue(bridge.GetNotoriety(Arg(0)));
```

<a name="entry-api-uo-getnotoriety-uogetnotorietyid--uogetnotorietyinteger"></a>
#### `UO.GetNotoriety(id)` — `UO.GetNotoriety(Integer)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetNotoriety`](DE-Runtime-Helpers-2#helper-233922806957f2b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](DE-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(int id) => bridge.GetNotoriety(id);
```

<a name="entry-api-uo-getnotoriety-uogetnotorietyid--uogetnotorietystring"></a>
#### `UO.GetNotoriety(id)` — `UO.GetNotoriety(String)`

**Parameter:** `id` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetNotoriety`](DE-Runtime-Helpers-3#helper-3d1ad995edb94a90).
- [`InjectionScript.Runtime.InjectionApiUO.GetNotoriety`](DE-Runtime-Helpers-2#helper-233922806957f2b4): `GetNotoriety(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetNotoriety(string id) => GetNotoriety(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getparalisa"></a>

[Українська](UO-Commands-14#entry-api-uo-getparalisa) · [Русский](RU-UO-Commands-14#entry-api-uo-getparalisa) · [English](EN-UO-Commands-11#entry-api-uo-getparalisa) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getparalisa) · [Français](FR-UO-Commands-12#entry-api-uo-getparalisa) · [Italiano](IT-UO-Commands-12#entry-api-uo-getparalisa) · [Español](ES-UO-Commands-12#entry-api-uo-getparalisa) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getparalisa) · [日本語](JA-UO-Commands-13#entry-api-uo-getparalisa) · [한국어](KO-UO-Commands-12#entry-api-uo-getparalisa)

<a name="entry-api-uo-getparalisa-uogetparalisa"></a>
## UO.GetParalisa

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getparalisa-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetParalisa();
int UO.GetParalisa(object? value);
```

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.

<a name="entry-api-uo-getparalisa-parameter"></a>
### Parameter

- `value` – Optional serial/ID mobile: Zahl, Hexadezimalzeichenfolge, self, lasttarget oder ein anderer Standardobjektname oder AddObject-Name. Dies ist nicht graphic/type. Ohne Argument wird self verwendet. Unbekannter Name wird in 0 aufgelöst; Ziel öffnet sich nicht.

<a name="entry-api-uo-getparalisa-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – geladen mobile hat Flag IsParalyzed; 0 (Bedingung nicht erfüllt) – kein Flag, mobile unbekannt, gelöscht oder das Objekt ist ein Element. Dies ist keine Zeit der Lähmung und garantiert nicht die Bewegungsfähigkeit mit dem Ergebnis 0.

<a name="entry-api-uo-getparalisa-verhalten"></a>
### Verhalten

- Verwenden Sie Paralyzed, um die Lähmungsflagge zu überprüfen. Die Varianten Is/Get, GetParalisa, Frozen und GetLocked lesen das gleiche Flag.
- Der Befehl liest nur lokale Daten. Es wendet keine Lähmung an oder entfernt sie, wartet nicht auf deren Ende und sendet keine Aktualisierungsanforderung an den Server.
- Das Ergebnis dieses Befehls ist vom Typ int: Verwenden Sie if (Wert != 0) oder if (Wert == 0). Direkte Vergleiche mit true/false und if (value) in C# sind nicht zulässig. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

<a name="entry-api-uo-getparalisa-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getparalisa-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetParalisa();
UO.Print("GetParalisa: " + Convert.ToString(result));
```

<a name="entry-api-uo-getparalisa-1-testen-sie-sich-selbst-über-true--direktskript"></a>
#### 1. Testen Sie sich selbst über true – Direktskript

**Parameter und Ablauf:**

- Leere Klammern wählen self. Der Staat speichert einen Schnappschuss der Flagge. true ist die numerische Konstante 1.
- Ein Ergebnis von false schließt eine Wand, mangelnde Ausdauer oder einen anderen Grund für das Anhalten nicht aus.

```csharp
var state = UO.GetParalisa();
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

<a name="entry-api-uo-getparalisa-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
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
        var state = UO.GetParalisa(target);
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

<a name="entry-api-uo-getparalisa-3-begrenzte-wartezeit-bis-zur-beseitigung-der-lähmung--szenarioklasse"></a>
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
        while (Truth(Truth(UO.GetParalisa()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetParalisa()) == false))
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
<a name="entry-api-uo-getparalisa-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getparalisa-uogetparalisa--uogetparalisa"></a>
#### `UO.GetParalisa()` — `UO.GetParalisa()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalisa]`](DE-Runtime-Helpers-5#helper-5137dcb9f66364db).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-D#helper-d7ecc654c635a9e4).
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

<a name="entry-api-uo-getparalisa-uogetparalisavalue--uogetparalisaany"></a>
#### `UO.GetParalisa(value)` — `UO.GetParalisa(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalisa]`](DE-Runtime-Helpers-5#helper-5137dcb9f66364db).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-3#helper-38bcdd043d862343).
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


<a name="entry-api-uo-getparalysed"></a>

[Українська](UO-Commands-14#entry-api-uo-getparalysed) · [Русский](RU-UO-Commands-14#entry-api-uo-getparalysed) · [English](EN-UO-Commands-11#entry-api-uo-getparalysed) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getparalysed) · [Français](FR-UO-Commands-12#entry-api-uo-getparalysed) · [Italiano](IT-UO-Commands-12#entry-api-uo-getparalysed) · [Español](ES-UO-Commands-12#entry-api-uo-getparalysed) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getparalysed) · [日本語](JA-UO-Commands-13#entry-api-uo-getparalysed) · [한국어](KO-UO-Commands-12#entry-api-uo-getparalysed)

<a name="entry-api-uo-getparalysed-uogetparalysed"></a>
## UO.GetParalysed

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getparalysed-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetParalysed();
int UO.GetParalysed(object? value);
```

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.

<a name="entry-api-uo-getparalysed-parameter"></a>
### Parameter

- `value` – Optional serial/ID mobile: Zahl, Hexadezimalzeichenfolge, self, lasttarget oder ein anderer Standardobjektname oder AddObject-Name. Dies ist nicht graphic/type. Ohne Argument wird self verwendet. Unbekannter Name wird in 0 aufgelöst; Ziel öffnet sich nicht.

<a name="entry-api-uo-getparalysed-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – geladen mobile hat Flag IsParalyzed; 0 (Bedingung nicht erfüllt) – kein Flag, mobile unbekannt, gelöscht oder das Objekt ist ein Element. Dies ist keine Zeit der Lähmung und garantiert nicht die Bewegungsfähigkeit mit dem Ergebnis 0.

<a name="entry-api-uo-getparalysed-verhalten"></a>
### Verhalten

- Verwenden Sie Paralyzed, um die Lähmungsflagge zu überprüfen. Die Varianten Is/Get, GetParalisa, Frozen und GetLocked lesen das gleiche Flag.
- Der Befehl liest nur lokale Daten. Es wendet keine Lähmung an oder entfernt sie, wartet nicht auf deren Ende und sendet keine Aktualisierungsanforderung an den Server.
- Das Ergebnis dieses Befehls ist vom Typ int: Verwenden Sie if (Wert != 0) oder if (Wert == 0). Direkte Vergleiche mit true/false und if (value) in C# sind nicht zulässig. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

<a name="entry-api-uo-getparalysed-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getparalysed-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetParalysed();
UO.Print("GetParalysed: " + Convert.ToString(result));
```

<a name="entry-api-uo-getparalysed-1-testen-sie-sich-selbst-über-true--direktskript"></a>
#### 1. Testen Sie sich selbst über true – Direktskript

**Parameter und Ablauf:**

- Leere Klammern wählen self. Der Staat speichert einen Schnappschuss der Flagge. true ist die numerische Konstante 1.
- Ein Ergebnis von false schließt eine Wand, mangelnde Ausdauer oder einen anderen Grund für das Anhalten nicht aus.

```csharp
var state = UO.GetParalysed();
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

<a name="entry-api-uo-getparalysed-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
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
        var state = UO.GetParalysed(target);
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

<a name="entry-api-uo-getparalysed-3-begrenzte-wartezeit-bis-zur-beseitigung-der-lähmung--szenarioklasse"></a>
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
        while (Truth(Truth(UO.GetParalysed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetParalysed()) == false))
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
<a name="entry-api-uo-getparalysed-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getparalysed-uogetparalysed--uogetparalysed"></a>
#### `UO.GetParalysed()` — `UO.GetParalysed()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalysed]`](DE-Runtime-Helpers-3#helper-32bc987b795fa389).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-F#helper-f64d4e0e7c936176).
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

<a name="entry-api-uo-getparalysed-uogetparalysedvalue--uogetparalysedany"></a>
#### `UO.GetParalysed(value)` — `UO.GetParalysed(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalysed]`](DE-Runtime-Helpers-3#helper-32bc987b795fa389).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-C#helper-c7460e4e98ab99f7).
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


<a name="entry-api-uo-getparalyzed"></a>

[Українська](UO-Commands-14#entry-api-uo-getparalyzed) · [Русский](RU-UO-Commands-14#entry-api-uo-getparalyzed) · [English](EN-UO-Commands-11#entry-api-uo-getparalyzed) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getparalyzed) · [Français](FR-UO-Commands-12#entry-api-uo-getparalyzed) · [Italiano](IT-UO-Commands-12#entry-api-uo-getparalyzed) · [Español](ES-UO-Commands-12#entry-api-uo-getparalyzed) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getparalyzed) · [日本語](JA-UO-Commands-13#entry-api-uo-getparalyzed) · [한국어](KO-UO-Commands-12#entry-api-uo-getparalyzed)

<a name="entry-api-uo-getparalyzed-uogetparalyzed"></a>
## UO.GetParalyzed

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getparalyzed-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetParalyzed();
int UO.GetParalyzed(object? value);
```

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.

<a name="entry-api-uo-getparalyzed-parameter"></a>
### Parameter

- `value` – Optional serial/ID mobile: Zahl, Hexadezimalzeichenfolge, self, lasttarget oder ein anderer Standardobjektname oder AddObject-Name. Dies ist nicht graphic/type. Ohne Argument wird self verwendet. Unbekannter Name wird in 0 aufgelöst; Ziel öffnet sich nicht.

<a name="entry-api-uo-getparalyzed-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – geladen mobile hat Flag IsParalyzed; 0 (Bedingung nicht erfüllt) – kein Flag, mobile unbekannt, gelöscht oder das Objekt ist ein Element. Dies ist keine Zeit der Lähmung und garantiert nicht die Bewegungsfähigkeit mit dem Ergebnis 0.

<a name="entry-api-uo-getparalyzed-verhalten"></a>
### Verhalten

- Verwenden Sie Paralyzed, um die Lähmungsflagge zu überprüfen. Die Varianten Is/Get, GetParalisa, Frozen und GetLocked lesen das gleiche Flag.
- Der Befehl liest nur lokale Daten. Es wendet keine Lähmung an oder entfernt sie, wartet nicht auf deren Ende und sendet keine Aktualisierungsanforderung an den Server.
- Das Ergebnis dieses Befehls ist vom Typ int: Verwenden Sie if (Wert != 0) oder if (Wert == 0). Direkte Vergleiche mit true/false und if (value) in C# sind nicht zulässig. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

<a name="entry-api-uo-getparalyzed-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getparalyzed-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetParalyzed();
UO.Print("GetParalyzed: " + Convert.ToString(result));
```

<a name="entry-api-uo-getparalyzed-1-testen-sie-sich-selbst-über-true--direktskript"></a>
#### 1. Testen Sie sich selbst über true – Direktskript

**Parameter und Ablauf:**

- Leere Klammern wählen self. Der Staat speichert einen Schnappschuss der Flagge. true ist die numerische Konstante 1.
- Ein Ergebnis von false schließt eine Wand, mangelnde Ausdauer oder einen anderen Grund für das Anhalten nicht aus.

```csharp
var state = UO.GetParalyzed();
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

<a name="entry-api-uo-getparalyzed-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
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
        var state = UO.GetParalyzed(target);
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

<a name="entry-api-uo-getparalyzed-3-begrenzte-wartezeit-bis-zur-beseitigung-der-lähmung--szenarioklasse"></a>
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
        while (Truth(Truth(UO.GetParalyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.GetParalyzed()) == false))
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
<a name="entry-api-uo-getparalyzed-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getparalyzed-uogetparalyzed--uogetparalyzed"></a>
#### `UO.GetParalyzed()` — `UO.GetParalyzed()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalyzed]`](DE-Runtime-Helpers-4#helper-4dfec3eef4a41a42).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-A#helper-aa28816391286f39).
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

<a name="entry-api-uo-getparalyzed-uogetparalyzedvalue--uogetparalyzedany"></a>
#### `UO.GetParalyzed(value)` — `UO.GetParalyzed(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetParalyzed]`](DE-Runtime-Helpers-4#helper-4dfec3eef4a41a42).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-5#helper-5f691f2bc8284b4e).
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


<a name="entry-api-uo-getparent"></a>

[Українська](UO-Commands-14#entry-api-uo-getparent) · [Русский](RU-UO-Commands-14#entry-api-uo-getparent) · [English](EN-UO-Commands-11#entry-api-uo-getparent) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getparent) · [Français](FR-UO-Commands-12#entry-api-uo-getparent) · [Italiano](IT-UO-Commands-12#entry-api-uo-getparent) · [Español](ES-UO-Commands-12#entry-api-uo-getparent) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getparent) · [日本語](JA-UO-Commands-13#entry-api-uo-getparent) · [한국어](KO-UO-Commands-12#entry-api-uo-getparent)

<a name="entry-api-uo-getparent-uogetparent"></a>
## UO.GetParent

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getparent-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetParent(object? objID);
```

Liest das unmittelbare übergeordnete Element des Elements.

<a name="entry-api-uo-getparent-parameter"></a>
### Parameter

- `objID` – Seriell/ID eines bestimmten Objekts: int, Dezimal-/Hex-Zeichenfolge oder Set-Alias ​​self, backpack, lasttarget, lastobject oder Name AddObject. Dies ist nicht graphic/type.

<a name="entry-api-uo-getparent-rückgabewert"></a>
### Rückgabewert

int – serial Container-/Charakterbesitzer. Für einen Gegenstand am Boden ist es 0 oder -1 (Bits 0xFFFFFFFF), je nach Eingabe des Kunden. Für ein unbekanntes Objekt oder Mobilgerät – 0. Es ist nicht das graphic des Containers, nicht das ID des Elements selbst und nicht der Root-Besitzer des verschachtelten Beutels.

<a name="entry-api-uo-getparent-verhalten"></a>
### Verhalten

- Das Containerfeld eines lokalen Elements wird ohne rekursives Durchlaufen und Aufrufen des Servers gelesen. Überprüfen Sie „Exists“, bevor Sie ein Nullergebnis interpretieren. Ground verwendet zwei gültige Darstellungen.

<a name="entry-api-uo-getparent-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getparent-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetParent("backpack");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getparent-1-finden-sie-den-container-eines-elements-heraus--direktes-skript"></a>
#### 1. Finden Sie den Container eines Elements heraus – direktes Skript

**Parameter und Ablauf:**

- Element ist serial des gefundenen Stapels. type=0x0EED wird nur von FindType übertragen.
- Das übergeordnete Element bezeichnet den tatsächlichen Rucksack, nicht das Zeichen, das den Rucksack enthält.

```csharp
var item = UO.FindType(0x0EED, -1, "backpack");
if (Truth(item != ""))
{
    var parent = UO.GetParent(item);
    UO.Print(Convert.ToString(parent));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getparent-2-finden-sie-den-besitzer-des-rucksacks-heraus--skriptfunktion"></a>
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
        UO.Print(Convert.ToString(UO.GetParent(bag)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getparent-3-element-vor-ort-prüfen--skriptklasse"></a>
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
                UO.Print(Convert.ToString(UO.GetParent(item)));
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getparent-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getparent-uogetparentobjid--uogetparentany"></a>
#### `UO.GetParent(objID)` — `UO.GetParent(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-cdfc110d7103dbb3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ContainerOf`](DE-Runtime-Helpers-6#helper-63d13feedcdef39f): `bridge.ContainerOf(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getparent": return new InjectionValue(bridge.ContainerOf(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getpatharray"></a>

<a name="entry-api-uo-getpatharray-uogetpatharray"></a>
## UO.GetPathArray

[Українська](UO-Topic-movement#uo-getpatharray) · [Русский](RU-UO-Topic-movement#uo-getpatharray) · [English](EN-UO-Topic-movement#uo-getpatharray) · [Deutsch](DE-UO-Topic-movement#uo-getpatharray) · [Français](FR-UO-Topic-movement#uo-getpatharray) · [Italiano](IT-UO-Topic-movement#uo-getpatharray) · [Español](ES-UO-Topic-movement#uo-getpatharray) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getpatharray) · [日本語](JA-UO-Topic-movement#uo-getpatharray) · [한국어](KO-UO-Topic-movement#uo-getpatharray)

<a name="entry-api-uo-getpatharray-uo-getpatharray-c-signaturen"></a>
<a name="entry-api-uo-getpatharray-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetPathArray(object? xdst, object? ydst, object? optimized, object? accuracy);
```

Gibt den Pfad von der aktuellen Position des Charakters zu X/Y zurück, ohne eine Bewegung auszuführen.

<a name="entry-api-uo-getpatharray-uo-getpatharray-parameter"></a>
<a name="entry-api-uo-getpatharray-parameter"></a>
### Parameter

- `xdst` – Weltkoordinate X des Ziels, 0..65535. Dies ist nicht serial oder eine Position innerhalb eines Gumps.
- `ydst` – Welt-Y-Koordinate des Ziels, 0..65535.
- `optimized` - true ermöglicht diagonale Übergänge; false hinterlässt in dieser kompatiblen Form vier gerade Richtungen. Dies unterscheidet sich von der optimierten Bedeutung von MoveXY.
- `accuracy` – Toleranz für X und Y in Zellen: Beide Abweichungen müssen hineinpassen. Der Wert ist auf den Bereich 0..20 begrenzt; 0 erfordert präzises X/Y.

<a name="entry-api-uo-getpatharray-uo-getpatharray-rückgabewert"></a>
<a name="entry-api-uo-getpatharray-rückgabewert"></a>
### Rückgabewert

Array von `[x,y,z]`-Datensätzen, jedes Feld ist ein int. `[0]` des äußeren Arrays ist der Startpunkt; der letzte Eintrag liegt innerhalb der vorgegebenen Solltoleranz. Die Anzahl der Schritte beträgt ArrayLength(Pfad)-1 nur für ein nicht leeres Array. Ein leeres Array `[]` bedeutet, dass der vollständige gültige Pfad nicht erhalten wurde (Ziel/Karte nicht erreichbar, Einschränkungen oder Suchbeschränkung). Wenn der Startpunkt bereits geeignet ist, wird ein Datensatz zurückgegeben und die Anzahl der Schritte beträgt 0. Der Teilpfad wird nicht zurückgegeben.

<a name="entry-api-uo-getpatharray-uo-getpatharray-verhalten"></a>
<a name="entry-api-uo-getpatharray-verhalten"></a>
### Verhalten

- Das Team berechnet nur die Route; Es startet keine Bewegung und öffnet keine Türen. Verwenden Sie zum Ausführen MoveXYZ und überprüfen Sie das eigene Ergebnis.
- Die Suche vermeidet Hindernisse, indem benachbarte Züge als gleich teuer angesehen werden. Auf einer konstanten Karte wird der Weg mit der geringsten Anzahl von Schritten gesucht. Die tatsächliche Durchgängigkeit jeder Rippe wird überprüft, einschließlich der Höhe und Einschränkungen der Diagonalen des Kunden.
- UO.LimitMove begrenzt die Zielentfernung: Standard 2000, Null unbegrenzt. Versteckte Grenzen von 4096 Schritten/Knoten oder 10000 Knoten entfallen. Die Arbeit erfolgt in abbrechbaren Abschnitten. GetPathArray berücksichtigt moveThroughNPC als Ausdauerschwelle sowie moveOpenDoor.
- Im Client wird die Berechnung in Abschnitte von bis zu 32 Knoten aufgeteilt, mit einer Budgetprüfung von etwa 1 ms zwischen den Knoten. Die Stornierung wird zwischen den Portionen überprüft. Das Lesen der Karte bleibt im Spielthread; Es ist kein Versprechen einer festen Lesezeit für einzelne Festplatten.
- Die Karte kann sich nach der Überprüfung ändern: Charaktere bewegen sich, Türen schließen sich, der Server korrigiert die Situation. Das resultierende Array ist ein Plan für verfügbare lokale Daten, keine Serverbestätigung.
- SetBadLocation schließt Zellen aus, SetBadObject schließt Bereiche um geeignete geladene Weltobjekte aus. Es wird ein Snapshot Ihrer Laufzeitlisten zum Zeitpunkt der Anfrage verwendet; Verbote von einem anderen Start werden nicht vererbt. Die Startzelle wird nicht auf Status überprüft: Sie wird durch den aufrufenden Code angegeben. Sie können kein beliebiges Z innerhalb einer Wand als gültige Startposition verwenden.
- Aktuelle Karte und Start-X/Y/Z stammen von der Figur; Z-Toleranz 255. moveThroughNPC legt die Ausdauerschwelle fest, moveOpenDoor erlaubt die Planung durch Türen. GetPathArray öffnet keine Türen und bewegt die Figur nicht.

<a name="entry-api-uo-getpatharray-uo-getpatharray-eigenständige-c-skripte"></a>
<a name="entry-api-uo-getpatharray-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getpatharray-uo-getpatharray-einfaches-beispiel"></a>
<a name="entry-api-uo-getpatharray-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getpatharray-uo-getpatharray-1-finden-sie-die-anzahl-der-schritte-heraus--direktes-skript"></a>
<a name="entry-api-uo-getpatharray-1-finden-sie-die-anzahl-der-schritte-heraus--direktes-skript"></a>
#### 1. Finden Sie die Anzahl der Schritte heraus – direktes Skript

**Parameter und Ablauf:**

- Xdst – fünf Zellen östlich; Ydst ehemaliger; Optimiert=true; Genauigkeit=0.
- count umfasst den Startpunkt. Die Subtraktion 1 wird erst durchgeführt, nachdem nach einem nicht leeren Array gesucht wurde.

```csharp
var path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
var count = ArrayLength(path);
if (Truth(count > 0))
{
    UO.Print("Steps: " + Convert.ToString(count - 1));
}
else
{
    UO.Print("Complete path is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpatharray-uo-getpatharray-2-routenkoordinaten-aufzählen--skriptfunktion"></a>
<a name="entry-api-uo-getpatharray-2-routenkoordinaten-aufzählen--skriptfunktion"></a>
#### 2. Routenkoordinaten aufzählen – Skriptfunktion

**Parameter und Ablauf:**

- Ziel 1445/1690; Optimized=false schließt Diagonalen aus; Accuracy=1 löst die nächstgelegene Zelle im Toleranzquadrat auf.
- Punkt[0]/[1]/[2] - X/Y/Z. Es handelt sich nicht um graphic, serial oder Oberflächentyp.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var path = UO.GetPathArray(1445, 1690, false, 1);
    var i = 0;
    while (Truth(i < ArrayLength(path)))
    {
        var point = path[i];
        UO.Print(Convert.ToString(point[0]) + "," + Convert.ToString(point[1]) + "," + Convert.ToString(point[2]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpatharray-uo-getpatharray-implementierung-des-befehls"></a>
<a name="entry-api-uo-getpatharray-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getpatharray-uo-getpatharray-uogetpatharrayxdst-ydst-optimized-accuracy--uogetpatharrayanyanyanyany"></a>
<a name="entry-api-uo-getpatharray-uogetpatharrayxdst-ydst-optimized-accuracy--uogetpatharrayanyanyanyany"></a>
#### `UO.GetPathArray(xdst, ydst, optimized, accuracy)` — `UO.GetPathArray(Any,Any,Any,Any)`

**Parameter:** `xdst` (Any), `ydst` (Any), `optimized` (Any), `accuracy` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-084436625bc54921).
- Aktuelle Karte und Start-X/Y/Z stammen von der Figur; Z-Toleranz 255. moveThroughNPC legt die Ausdauerschwelle fest, moveOpenDoor erlaubt die Planung durch Türen. GetPathArray öffnet keine Türen und bewegt die Figur nicht.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](DE-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getpatharray":

                    return BuildPortablePath(bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self),

                        Arg(0), Arg(1), bridge.GetZ(bridge.Self), bridge.WorldNumber, Arg(3), 255, Arg(2) != 0, false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getpatharray-uo-getpatharray3d"></a>


<a name="entry-api-uo-getpatharray3d"></a>

<a name="entry-api-uo-getpatharray3d-uogetpatharray3d"></a>
## UO.GetPathArray3D

[Українська](UO-Topic-movement#uo-getpatharray3d) · [Русский](RU-UO-Topic-movement#uo-getpatharray3d) · [English](EN-UO-Topic-movement#uo-getpatharray3d) · [Deutsch](DE-UO-Topic-movement#uo-getpatharray3d) · [Français](FR-UO-Topic-movement#uo-getpatharray3d) · [Italiano](IT-UO-Topic-movement#uo-getpatharray3d) · [Español](ES-UO-Topic-movement#uo-getpatharray3d) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getpatharray3d) · [日本語](JA-UO-Topic-movement#uo-getpatharray3d) · [한국어](KO-UO-Topic-movement#uo-getpatharray3d)

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-c-signaturen"></a>
<a name="entry-api-uo-getpatharray3d-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles, object? avoidStatics);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles, object? avoidStatics, object? allowDoors);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles, object? avoidStatics, object? allowDoors, object? allowDiagonal);
dynamic UO.GetPathArray3D(object? startX, object? startY, object? startZ, object? finishX, object? finishY, object? finishZ, object? map, object? accuracyXY, object? accuracyZ, object? run, object? maxSteps, object? maxDistance, object? avoidMobiles, object? avoidStatics, object? allowDoors, object? allowDiagonal, object? deniedSteps);
```

Berechnet ein Array des vollständigen Pfads zwischen zwei Punkten auf der Welt mit Höhenkontrolle und zusätzlichen Filtern.

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-parameter"></a>
<a name="entry-api-uo-getpatharray3d-parameter"></a>
### Parameter

- `startX` – Anfangswelt X, 0..65535.
- `startY` – Anfangswelt Y, 0..65535.
- `startZ` – Anfangshöhe -128..127.
- `finishX` – Zielwelt X, 0..65535.
- `finishY` – Zielwelt Y, 0..65535.
- `finishZ` – Zielhöhe -128..127.
- `map` – Nummer der aktuell geladenen Karte, zum Beispiel UO.WorldNum(). Die andere Karte ergibt ein leeres Array einschließlich passender X/Y/Z.
- `accuracyXY` – Toleranz für X und Y in Zellen: Beide Abweichungen müssen hineinpassen. Der Wert ist auf den Bereich 0..20 begrenzt; 0 erfordert präzises X/Y.
- `accuracyZ` – Höhentoleranz: abs (tatsächliches Z – erforderliches Z), begrenzt durch 0..255. Null erfordert eine genaue Höhe; 255 deaktiviert praktisch die Z-Grenze.
- `run` – Erforderliches kompatibles Laufflag. Die Anfrage bewegt nichts; In dieser Form ist „Optimiert“ immer true, sodass sich bei „Ausführen“ weder die Reihenfolge der Zellen noch die Anzahl der Schritte ändert.
- UO.LimitMove begrenzt die Zielentfernung: Standard 2000, Null unbegrenzt. Versteckte Grenzen von 4096 Schritten/Knoten oder 10000 Knoten entfallen. Die Arbeit erfolgt in abbrechbaren Abschnitten. GetPathArray berücksichtigt moveThroughNPC als Ausdauerschwelle sowie moveOpenDoor.
- `maxSteps` — Optionale Anzahl der Wegkanten ohne Startpunkt. maxSteps > 0 begrenzt sie; null, negativ oder nicht angegeben bedeutet keine Schrittzahlgrenze. UO.LimitMove prüft unabhängig die Zielentfernung.
- `maxDistance` – Optionale Begrenzung der anfänglichen Entfernung max(abs(dx),abs(dy)) zum Ziel. 0/Abwesenheit deaktiviert es. Dies ist nicht die erlaubte Abweichung während der Durchquerung und nicht die Länge des gefundenen Pfades.
- `avoidMobiles` – true schließt X/Y geladene Zeichen aus, außer self, durch Snapshot zu Beginn des Anrufs; Die Höhe dieses Filters wird nicht berücksichtigt. Der Standardwert ist false. Die normale Kundenfreigabeprüfung gilt weiterhin.
- `avoidStatics` - true schließt eine Zelle mit statischem Eintrag aus, auch wenn dieser befahrbar ist oder sich auf einer anderen Höhe befindet. Der Standardwert ist false. Dabei handelt es sich um einen strengen Filter und nicht nur um ein Verbot unpassierbarer Mauern.
- `allowDoors` – true ermöglicht einen vorläufigen Pfad durch eine gefundene Türkachel, auch wenn die geschlossene Tür die normale Prüfung nicht besteht. Der Standardwert ist false. Die Tür öffnet sich nicht; Zugang, Z und Durchlässigkeit müssen bei der Ausführung erneut überprüft werden.
- `allowDiagonal` - true/absent ermöglicht acht Richtungen mit Winkelprüfung; false – nur vier Vorwärtsrichtungen.
- `deniedSteps` — Gerichtete Schritte, die bei dieser Berechnung ausgeschlossen werden. Jede Zeile enthält fünf Ganzzahlen: `[x, y, z, nextX, nextY]`. X/Y liegen zwischen 0 und 65535, Z zwischen −128 und 127. Das Ziel muss ein Nachbarfeld sein. Der Rückschritt bleibt möglich, sofern die Karte ihn erlaubt. Ein leeres Array fügt keine Einschränkungen hinzu.

```csharp
var deniedSteps = new[] { new[] { 100, 100, 0, 101, 100 } };
object? path = UO.GetPathArray3D(100, 100, 0, 102, 100, 0, 0, 0, 0, false,
    32, 12, false, true, false, true, deniedSteps);
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-rückgabewert"></a>
<a name="entry-api-uo-getpatharray3d-rückgabewert"></a>
### Rückgabewert

Array von `[x,y,z]`-Datensätzen, jedes Feld ist ein int. `[0]` des äußeren Arrays ist der Startpunkt; der letzte Eintrag liegt innerhalb der vorgegebenen Solltoleranz. Die Anzahl der Schritte beträgt ArrayLength(Pfad)-1 nur für ein nicht leeres Array. Ein leeres Array `[]` bedeutet, dass der vollständige gültige Pfad nicht erhalten wurde (Ziel/Karte nicht erreichbar, Einschränkungen oder Suchbeschränkung). Wenn der Startpunkt bereits geeignet ist, wird ein Datensatz zurückgegeben und die Anzahl der Schritte beträgt 0. Der Teilpfad wird nicht zurückgegeben.

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-verhalten"></a>
<a name="entry-api-uo-getpatharray3d-verhalten"></a>
### Verhalten

- Das Team berechnet nur die Route; Es startet keine Bewegung und öffnet keine Türen. Verwenden Sie zum Ausführen MoveXYZ und überprüfen Sie das eigene Ergebnis.
- Die Suche vermeidet Hindernisse, indem benachbarte Züge als gleich teuer angesehen werden. Auf einer konstanten Karte wird der Weg mit der geringsten Anzahl von Schritten gesucht. Die tatsächliche Durchgängigkeit jeder Rippe wird überprüft, einschließlich der Höhe und Einschränkungen der Diagonalen des Kunden.
- UO.LimitMove begrenzt die Zielentfernung: Standard 2000, Null unbegrenzt. Versteckte Grenzen von 4096 Schritten/Knoten oder 10000 Knoten entfallen. Die Arbeit erfolgt in abbrechbaren Abschnitten. GetPathArray berücksichtigt moveThroughNPC als Ausdauerschwelle sowie moveOpenDoor.
- Im Client wird die Berechnung in Abschnitte von bis zu 32 Knoten aufgeteilt, mit einer Budgetprüfung von etwa 1 ms zwischen den Knoten. Die Stornierung wird zwischen den Portionen überprüft. Das Lesen der Karte bleibt im Spielthread; Es ist kein Versprechen einer festen Lesezeit für einzelne Festplatten.
- Die Karte kann sich nach der Überprüfung ändern: Charaktere bewegen sich, Türen schließen sich, der Server korrigiert die Situation. Das resultierende Array ist ein Plan für verfügbare lokale Daten, keine Serverbestätigung.
- SetBadLocation schließt Zellen aus, SetBadObject schließt Bereiche um geeignete geladene Weltobjekte aus. Es wird ein Snapshot Ihrer Laufzeitlisten zum Zeitpunkt der Anfrage verwendet; Verbote von einem anderen Start werden nicht vererbt. Die Startzelle wird nicht auf Status überprüft: Sie wird durch den aufrufenden Code angegeben. Sie können kein beliebiges Z innerhalb einer Wand als gültige Startposition verwenden.

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-eigenständige-c-skripte"></a>
<a name="entry-api-uo-getpatharray3d-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-einfaches-beispiel"></a>
<a name="entry-api-uo-getpatharray3d-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 4, UO.GetY(), UO.GetZ(), UO.WorldNum(), 0, 0, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-1-pfad-auf-gleicher-höhe-mit-präziser-toleranz--direktschrift"></a>
<a name="entry-api-uo-getpatharray3d-1-pfad-auf-gleicher-höhe-mit-präziser-toleranz--direktschrift"></a>
#### 1. Pfad auf gleicher Höhe mit präziser Toleranz – Direktschrift

**Parameter und Ablauf:**

- Die ersten drei Werte sind die ursprünglichen X/Y/Z-Werte; Die nächsten drei sind der Zweck.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 erfordern eine genaue Position. run=false löst kein Gehen aus.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-2-alle-parameter-mit-filtern-sind-eine-skriptfunktion"></a>
<a name="entry-api-uo-getpatharray3d-2-alle-parameter-mit-filtern-sind-eine-skriptfunktion"></a>
#### 2. Alle Parameter mit Filtern sind eine Skriptfunktion

**Parameter und Ablauf:**

- Ziel 1445/1690/20; accuracyXY=1, accuracyZ=2; run=true bleibt ein Kompatibilitätsflag.
- maxSteps=80, maxDistance=30; avoidMobiles=true, avoidStatics=false, allowDoors=true, allowDiagonal=false. Das Array ist möglicherweise leer.
- Der Türabstand ist eine Planungsannahme; Es gibt keine Garantie für Öffnung und Durchgang.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, true, 80, 30, true, false, true, false);
    UO.Print("Points: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-3-lesen-sie-den-letzten-erreichten-punkt--skriptklasse"></a>
<a name="entry-api-uo-getpatharray3d-3-lesen-sie-den-letzten-erreichten-punkt--skriptklasse"></a>
#### 3. Lesen Sie den letzten erreichten Punkt – Skriptklasse

**Parameter und Ablauf:**

- accuracyXY=2/accuracyZ=5 löst den nächstgelegenen geeigneten Punkt auf; maxSteps=100.
- last ist der letzte Eintrag im Plan, nicht die aktuelle Position des Charakters. Das Team bewegt ihn nicht.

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
        var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, false, 100);
        var count = ArrayLength(path);
        if (Truth(count > 0))
        {
            var last = path[count - 1];
            UO.Print("X=" + Convert.ToString(last[0]) + " Y=" + Convert.ToString(last[1]) + " Z=" + Convert.ToString(last[2]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-execution"></a>
<a name="entry-api-uo-getpatharray3d-ausführung-in-der-engine"></a>
### Ausführung in der Engine

- [`CompactGetPathArray3D`](DE-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3). Wandelt die Argumente in interne Werte um. Falls `deniedSteps` übergeben wurde, wird das Array geprüft und an die Wegsuche weitergegeben.
- [`ReadDeniedPathSteps`](DE-Runtime-Helpers-F#helper-denied-path-steps). Bildet eine Menge gerichteter Schritte ohne Duplikate. Jeder Schritt verbindet einen Startpunkt mit einem Nachbarfeld. Ungültige Zeilen oder Koordinaten lösen eine Ausnahme aus.
- [`BuildPortablePath`](DE-Runtime-Helpers-B#helper-be0df3cfc7b5aefb). Prüft Koordinaten, Karte und Reichweite und berechnet einen Weg aus zulässigen Schritten. Dabei gelten Ausschlüsse für Felder, Gegenstände und gerichtete Schritte. Bei Bedarf laufen die Prüfungen abschnittsweise im Spielfaden.

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-implementierung-des-befehls"></a>
<a name="entry-api-uo-getpatharray3d-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run--uogetpatharray3danyanyanyanyanyanyanyanyanyany"></a>
<a name="entry-api-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run--uogetpatharray3danyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any)

**Ergebnis:** `dynamic` / `Array`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](DE-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](DE-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps--uogetpatharray3danyanyanyanyanyanyanyanyanyanyany"></a>
<a name="entry-api-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps--uogetpatharray3danyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any)

**Ergebnis:** `dynamic` / `Array`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](DE-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](DE-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyany"></a>
<a name="entry-api-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any)

**Ergebnis:** `dynamic` / `Array`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](DE-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](DE-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyany"></a>
<a name="entry-api-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any)

**Ergebnis:** `dynamic` / `Array`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](DE-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](DE-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
<a name="entry-api-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles, avoidStatics)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any), `avoidStatics` (Any)

**Ergebnis:** `dynamic` / `Array`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](DE-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](DE-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics-allowdoors--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
<a name="entry-api-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics-allowdoors--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles, avoidStatics, allowDoors)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any), `avoidStatics` (Any), `allowDoors` (Any)

**Ergebnis:** `dynamic` / `Array`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](DE-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](DE-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="entry-api-uo-getpatharray3d-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics-allowdoors-allowdiagonal--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
<a name="entry-api-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics-allowdoors-allowdiagonal--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles, avoidStatics, allowDoors, allowDiagonal)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any), `avoidStatics` (Any), `allowDoors` (Any), `allowDiagonal` (Any)

**Ergebnis:** `dynamic` / `Array`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](DE-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](DE-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<a name="entry-api-uo-getpatharray3d-uogetpatharray3dstartx-starty-startz-finishx-finishy-finishz-map-accuracyxy-accuracyz-run-maxsteps-maxdistance-avoidmobiles-avoidstatics-allowdoors-allowdiagonal-deniedsteps--uogetpatharray3danyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.GetPathArray3D(startX, startY, startZ, finishX, finishY, finishZ, map, accuracyXY, accuracyZ, run, maxSteps, maxDistance, avoidMobiles, avoidStatics, allowDoors, allowDiagonal, deniedSteps)` — `UO.GetPathArray3D(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `startX` (Any), `startY` (Any), `startZ` (Any), `finishX` (Any), `finishY` (Any), `finishZ` (Any), `map` (Any), `accuracyXY` (Any), `accuracyZ` (Any), `run` (Any), `maxSteps` (Any), `maxDistance` (Any), `avoidMobiles` (Any), `avoidStatics` (Any), `allowDoors` (Any), `allowDiagonal` (Any), `deniedSteps` (Any)

**Ergebnis:** `dynamic` / `Array`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [GetPathArray3D]`](DE-Runtime-Helpers-3#helper-3745760ae2b1009d).
- [`InjectionScript.Runtime.InjectionApiUO.CompactGetPathArray3D`](DE-Runtime-Helpers-F#helper-f5c9f31e1c9de2e3): `CompactGetPathArray3D(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => CompactGetPathArray3D(values)
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-getpatharray3d-uo-getrun"></a>


<a name="entry-api-uo-getpausescriptondisconnectstatus"></a>

[Українська](UO-Commands-14#entry-api-uo-getpausescriptondisconnectstatus) · [Русский](RU-UO-Commands-14#entry-api-uo-getpausescriptondisconnectstatus) · [English](EN-UO-Commands-11#entry-api-uo-getpausescriptondisconnectstatus) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getpausescriptondisconnectstatus) · [Français](FR-UO-Commands-12#entry-api-uo-getpausescriptondisconnectstatus) · [Italiano](IT-UO-Commands-12#entry-api-uo-getpausescriptondisconnectstatus) · [Español](ES-UO-Commands-12#entry-api-uo-getpausescriptondisconnectstatus) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getpausescriptondisconnectstatus) · [日本語](JA-UO-Commands-13#entry-api-uo-getpausescriptondisconnectstatus) · [한국어](KO-UO-Commands-12#entry-api-uo-getpausescriptondisconnectstatus)

<a name="entry-api-uo-getpausescriptondisconnectstatus-uogetpausescriptondisconnectstatus"></a>
## UO.GetPauseScriptOnDisconnectStatus

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getpausescriptondisconnectstatus-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetPauseScriptOnDisconnectStatus();
```

Liest die Trennungs-Pausenrichtlinie des aktuellen C#-Ausführungseigentümers.

<a name="entry-api-uo-getpausescriptondisconnectstatus-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-getpausescriptondisconnectstatus-rückgabewert"></a>
### Rückgabewert


1 bedeutet: Die Trennungs-Pausenrichtlinie des aktuellen Eigentümers ist aktiv; 0 bedeutet: inaktiv.

<a name="entry-api-uo-getpausescriptondisconnectstatus-verhalten"></a>
### Verhalten


- Liest dasselbe lokale Ausführungsflag wie UO.PauseScriptsOnDisconnect(). Es beschreibt das Verhalten bei Verbindungsabbruch, nicht den aktuellen Pausenzustand oder ein GUI-Flag. Das Lesen pausiert oder startet nichts.

<a name="entry-api-uo-getpausescriptondisconnectstatus-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getpausescriptondisconnectstatus-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetPauseScriptOnDisconnectStatus();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getpausescriptondisconnectstatus-1-leseeinstellung--direktskript"></a>
#### 1. Leseeinstellung – Direktskript

**Parameter und Ablauf:**

- Liest die Trennungs-Pausenrichtlinie des aktuellen C#-Ausführungseigentümers.

```csharp
var enabled = UO.GetPauseScriptOnDisconnectStatus();
UO.Print(Convert.ToString(enabled));
```

<a name="entry-api-uo-getpausescriptondisconnectstatus-2-überprüfen-sie-separat-die-verbindung---skriptfunktion"></a>
#### 2. Überprüfen Sie separat die Verbindung - Skriptfunktion

**Parameter und Ablauf:**

- Das Konfigurationsflag und die Verbindung werden unabhängig voneinander gelesen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var pauseOnDisconnect = UO.GetPauseScriptOnDisconnectStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(pauseOnDisconnect) + " " + Convert.ToString(online));
    return null;
}
```

<a name="entry-api-uo-getpausescriptondisconnectstatus-3-wert-speichern--skriptklasse"></a>
#### 3. Wert speichern – Skriptklasse

**Parameter und Ablauf:**

- Die Variable enthält eine Momentaufnahme der Einstellung zum Zeitpunkt des Lesens.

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
        var saved = UO.GetPauseScriptOnDisconnectStatus();
        await Delay(100);
        UO.Print(Convert.ToString(saved));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getpausescriptondisconnectstatus-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getpausescriptondisconnectstatus-uogetpausescriptondisconnectstatus--uogetpausescriptondisconnectstatus"></a>
#### `UO.GetPauseScriptOnDisconnectStatus()` — `UO.GetPauseScriptOnDisconnectStatus()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-ab4f4e8aec086a7e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPauseScriptOnDisconnectStatus`](DE-Runtime-Helpers-9#helper-91a6521675ace3d8): `bridge.GetPauseScriptOnDisconnectStatus()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getpausescriptondisconnectstatus": return new InjectionValue(bridge.GetPauseScriptOnDisconnectStatus());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getpetscurrent"></a>

[Українська](UO-Commands-14#entry-api-uo-getpetscurrent) · [Русский](RU-UO-Commands-15#entry-api-uo-getpetscurrent) · [English](EN-UO-Commands-11#entry-api-uo-getpetscurrent) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getpetscurrent) · [Français](FR-UO-Commands-12#entry-api-uo-getpetscurrent) · [Italiano](IT-UO-Commands-12#entry-api-uo-getpetscurrent) · [Español](ES-UO-Commands-12#entry-api-uo-getpetscurrent) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getpetscurrent) · [日本語](JA-UO-Commands-13#entry-api-uo-getpetscurrent) · [한국어](KO-UO-Commands-12#entry-api-uo-getpetscurrent)

<a name="entry-api-uo-getpetscurrent-uogetpetscurrent"></a>
## UO.GetPetsCurrent

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getpetscurrent-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetPetsCurrent();
```

Hilft im Voraus zu entscheiden, ob der Charakter genug Platz für die nächste gezähmte oder beschworene Kreatur hat. Followers zeigt die belegten Kontrollplätze, FollowersMax ist deren Gesamtlimit. Hierbei handelt es sich nicht um die Anzahl der Tiere in der Nähe oder um den Bewegungsbefehl Follow.
Liest den Statuszähler deines Charakters: belegte Haustierkontrollplätze.

<a name="entry-api-uo-getpetscurrent-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-getpetscurrent-rückgabewert"></a>
### Rückgabewert

int – besetzte Haustierkontrollslots, 0..255 im Client-Modell. 0 kann ein echter Wert, keine Daten oder ein fehlender/zerstörter Player sein. Dies ist eine Menge, nicht bool, ID oder type: 1 bedeutet eine Einheit, nicht Erfolg. Der Befehl iteriert nicht über Objekte und gibt kein Array zurück.

<a name="entry-api-uo-getpetscurrent-verhalten"></a>
### Verhalten

- Beispielsweise ist 3 von 5 belegt – Steckplatz 2 ist frei. Der Wert 4 kann vier Kreaturen für einen Slot, eine für vier oder eine andere Kombination bedeuten. Für eine Kreatur bei 2 reicht der Check-Slot „Beschäftigt < Maximum“ nicht aus: Sie benötigen Maximum – Aktuell >= 2. Die Kosten einer bestimmten Kreatur und das Limit werden vom Server bestimmt; Ersetzen Sie FollowersMax nicht durch die Konstante 5.
- 0 beweist nicht, dass das Haustier verloren gegangen ist, gestorben ist oder freigelassen wurde: Es kann leer sein oder der Status wurde noch nicht aktualisiert. Ein Anstieg des Zählers ist nur ein zusätzliches Zeichen für einen Kontrollwechsel; Es bestimmt nicht, welche Kreatur gezähmt wird. Überprüfen Sie auch die Nachrichten vom Server und vom Haustier selbst. Diese Plätze sind nicht gleichbedeutend mit Plätzen im Stall.
- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.Followers, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- PetsCurrent/Followers meldet belegte Steuerplätze aus seinem Status type >= 3. Ein Haustier kann mehrere Plätze belegen; Die Regeln für beschworene und gezähmte Kreaturen werden vom Server festgelegt. Dies ist nicht die Anzahl der sichtbaren mobile, nicht die Liste der ID Haustiere und nicht die Anzahl der Tiere in der Nähe.
- CharacterStatus prüft vor der Aktualisierung den erforderlichen Text. Weight ist in seinem eigenen erweiterten Status verfügbar, Slots – ab type 3, Luck – ab type 4, Server WeightMax – ab type 5. Ein kompaktes/altes Paket ohne optionalen Zähler verlässt seinen vorherigen Cache. Der neue Spieler beginnt bei Null; Der Anruf beweist nicht den Erhalt eines neuen Status.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.

<a name="entry-api-uo-getpetscurrent-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getpetscurrent-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetPetsCurrent();
UO.Print("GetPetsCurrent: " + Convert.ToString(result));
```

<a name="entry-api-uo-getpetscurrent-1-berechnen-sie-die-verfügbaren-slots-vor-dem-beenden--direktes-skript"></a>
#### 1. Berechnen Sie die verfügbaren Slots vor dem Beenden – direktes Skript

**Parameter und Ablauf:**

- Strom – Besetzt, Maximum – Grenze, freeSlots – Differenz. Bei einem unbekannten/Null-Limit oder inkonsistenten Daten wird das Beispiel beendet, ohne zu bestätigen, dass der Speicherplatz frei ist. Der Befehl liest nur den neuesten Status, fordert kein neues Update an.

```csharp
var current = UO.GetPetsCurrent();
var maximum = UO.FollowersMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpetscurrent-2-überprüfen-sie-die-kapazität-vor-der-tierzähmung--skriptfunktion"></a>
#### 2. Überprüfen Sie die Kapazität vor der Tierzähmung – Skriptfunktion

**Parameter und Ablauf:**

- Wählen Sie zunächst das gewünschte Tier aus, sodass dessen ID in lasttarget liegt. requiredSlots=2 – Beispieleinstellung, ersetzen Sie sie durch die tatsächlichen Kosten dieser Kreatur auf Ihrem Server. Wenn nicht genügend Platz vorhanden ist, wird das Ziel nicht festgelegt und die Fertigkeit nicht aufgerufen. Andernfalls wird die Warteschlange des Ziels VOR dem einzelnen Argument UseSkill(„Animal Taming“) vorbereitet. Das Starten eines Versuchs garantiert keinen Erfolg: Geschicklichkeit, Reichweite, Zähmbarkeit und Serverreaktion sind wichtig.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.GetPetsCurrent();
    var maximum = UO.FollowersMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpetscurrent-3-wiederverwendungsprüfung-für-kreaturen-mit-unterschiedlichen-kosten--szenarioklasse"></a>
#### 3. Wiederverwendungsprüfung für Kreaturen mit unterschiedlichen Kosten – Szenarioklasse

**Parameter und Ablauf:**

- CanAddFollower ist ein vollständig deklarierter Benutzerhelfer, kein neuer UO-Befehl. Es gibt 1/true zurück, wenn ein ausreichendes Cache-Limit vorhanden ist, andernfalls 0/false. Der extraSlots-Parameter sind die Kosten der Kreatur, die HINZUGEFÜGT wird, nicht ihr type/ID. 2 – Beispiel; Die Funktion zähmt oder beschwört nicht. Die Prüfung sollte unmittelbar vor der Maßnahme wiederholt werden.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.GetPetsCurrent();
        var maximum = UO.PetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getpetscurrent-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getpetscurrent-uogetpetscurrent--uogetpetscurrent"></a>
#### `UO.GetPetsCurrent()` — `UO.GetPetsCurrent()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsCurrent]`](DE-Runtime-Helpers-D#helper-de42215e00170610).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Followers`](DE-Runtime-Helpers-E#helper-ed45f403e8e17b24): `bridge.Followers`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Followers
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getpetsmax"></a>

[Українська](UO-Commands-14#entry-api-uo-getpetsmax) · [Русский](RU-UO-Commands-15#entry-api-uo-getpetsmax) · [English](EN-UO-Commands-11#entry-api-uo-getpetsmax) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getpetsmax) · [Français](FR-UO-Commands-12#entry-api-uo-getpetsmax) · [Italiano](IT-UO-Commands-12#entry-api-uo-getpetsmax) · [Español](ES-UO-Commands-12#entry-api-uo-getpetsmax) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getpetsmax) · [日本語](JA-UO-Commands-13#entry-api-uo-getpetsmax) · [한국어](KO-UO-Commands-12#entry-api-uo-getpetsmax)

<a name="entry-api-uo-getpetsmax-uogetpetsmax"></a>
## UO.GetPetsMax

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getpetsmax-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetPetsMax();
```

Hilft im Voraus zu entscheiden, ob der Charakter genug Platz für die nächste gezähmte oder beschworene Kreatur hat. Followers zeigt die belegten Kontrollplätze, FollowersMax ist deren Gesamtlimit. Hierbei handelt es sich nicht um die Anzahl der Tiere in der Nähe oder um den Bewegungsbefehl Follow.
Liest den Statuszähler deines Charakters: maximale Anzahl an Haustierkontrollslots.

<a name="entry-api-uo-getpetsmax-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-getpetsmax-rückgabewert"></a>
### Rückgabewert

int – maximale Haustierkontrollslots, 0..255 im Client-Modell. 0 kann ein echter Wert, keine Daten oder ein fehlender/zerstörter Player sein. Dies ist eine Menge, nicht bool, ID oder type: 1 bedeutet eine Einheit, nicht Erfolg. Der Befehl iteriert nicht über Objekte und gibt kein Array zurück.

<a name="entry-api-uo-getpetsmax-verhalten"></a>
### Verhalten

- Beispielsweise ist 3 von 5 belegt – Steckplatz 2 ist frei. Der Wert 4 kann vier Kreaturen für einen Slot, eine für vier oder eine andere Kombination bedeuten. Für eine Kreatur bei 2 reicht der Check-Slot „Beschäftigt < Maximum“ nicht aus: Sie benötigen Maximum – Aktuell >= 2. Die Kosten einer bestimmten Kreatur und das Limit werden vom Server bestimmt; Ersetzen Sie FollowersMax nicht durch die Konstante 5.
- 0 beweist nicht, dass das Haustier verloren gegangen ist, gestorben ist oder freigelassen wurde: Es kann leer sein oder der Status wurde noch nicht aktualisiert. Ein Anstieg des Zählers ist nur ein zusätzliches Zeichen für einen Kontrollwechsel; Es bestimmt nicht, welche Kreatur gezähmt wird. Überprüfen Sie auch die Nachrichten vom Server und vom Haustier selbst. Diese Plätze sind nicht gleichbedeutend mit Plätzen im Stall.
- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.FollowersMax, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- PetsMax/FollowersMax meldet das gesamte Slot-Limit, das der Server ab dem Status type >= 3 zulässt, nicht freie Slots. Möglicherweise sind mehr Slots als das Limit belegt. Betrachten Sie die freie Kapazität als Maximum – Strom, und ersetzen Sie das negative Ergebnis durch 0. Das Team gibt nichts frei, zähmt nichts und ruft nichts auf.
- CharacterStatus prüft vor der Aktualisierung den erforderlichen Text. Weight ist in seinem eigenen erweiterten Status verfügbar, Slots – ab type 3, Luck – ab type 4, Server WeightMax – ab type 5. Ein kompaktes/altes Paket ohne optionalen Zähler verlässt seinen vorherigen Cache. Der neue Spieler beginnt bei Null; Der Anruf beweist nicht den Erhalt eines neuen Status.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.

<a name="entry-api-uo-getpetsmax-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getpetsmax-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetPetsMax();
UO.Print("GetPetsMax: " + Convert.ToString(result));
```

<a name="entry-api-uo-getpetsmax-1-berechnen-sie-die-verfügbaren-slots-vor-dem-beenden--direktes-skript"></a>
#### 1. Berechnen Sie die verfügbaren Slots vor dem Beenden – direktes Skript

**Parameter und Ablauf:**

- Strom – Besetzt, Maximum – Grenze, freeSlots – Differenz. Bei einem unbekannten/Null-Limit oder inkonsistenten Daten wird das Beispiel beendet, ohne zu bestätigen, dass der Speicherplatz frei ist. Der Befehl liest nur den neuesten Status, fordert kein neues Update an.

```csharp
var current = UO.Followers();
var maximum = UO.GetPetsMax();
if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(current > maximum))
{
    UO.Print("Follower status is unavailable or inconsistent");
    return null;
}
var freeSlots = maximum - current;
UO.Print("Control slots: " + Convert.ToString(current) + "/" + Convert.ToString(maximum));
UO.Print("Free slots: " + Convert.ToString(freeSlots));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpetsmax-2-überprüfen-sie-die-kapazität-vor-der-tierzähmung--skriptfunktion"></a>
#### 2. Überprüfen Sie die Kapazität vor der Tierzähmung – Skriptfunktion

**Parameter und Ablauf:**

- Wählen Sie zunächst das gewünschte Tier aus, sodass dessen ID in lasttarget liegt. requiredSlots=2 – Beispieleinstellung, ersetzen Sie sie durch die tatsächlichen Kosten dieser Kreatur auf Ihrem Server. Wenn nicht genügend Platz vorhanden ist, wird das Ziel nicht festgelegt und die Fertigkeit nicht aufgerufen. Andernfalls wird die Warteschlange des Ziels VOR dem einzelnen Argument UseSkill(„Animal Taming“) vorbereitet. Das Starten eines Versuchs garantiert keinen Erfolg: Geschicklichkeit, Reichweite, Zähmbarkeit und Serverreaktion sind wichtig.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var requiredSlots = 2;
    var current = UO.Followers();
    var maximum = UO.GetPetsMax();
    if (Truth(UO.Self() == 0) || Truth(maximum <= 0) || Truth(maximum - current < requiredSlots))
    {
        UO.Print("Not enough known control slots");
        return null;
    }

    var animal = UO.LastTarget();
    if (Truth(animal == 0))
    {
        UO.Print("Select the animal first");
        return null;
    }

    UO.WaitTargetObject(animal);
    UO.UseSkill("Animal Taming");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpetsmax-3-wiederverwendungsprüfung-für-kreaturen-mit-unterschiedlichen-kosten--szenarioklasse"></a>
#### 3. Wiederverwendungsprüfung für Kreaturen mit unterschiedlichen Kosten – Szenarioklasse

**Parameter und Ablauf:**

- CanAddFollower ist ein vollständig deklarierter Benutzerhelfer, kein neuer UO-Befehl. Es gibt 1/true zurück, wenn ein ausreichendes Cache-Limit vorhanden ist, andernfalls 0/false. Der extraSlots-Parameter sind die Kosten der Kreatur, die HINZUGEFÜGT wird, nicht ihr type/ID. 2 – Beispiel; Die Funktion zähmt oder beschwört nicht. Die Prüfung sollte unmittelbar vor der Maßnahme wiederholt werden.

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
        if (Truth(CanAddFollower(2)))
        {
            UO.Print("Capacity check passed; verify the creature cost before acting");
        }
        else
        {
            UO.Print("Insufficient capacity or unavailable status");
        }

        return null;
    }

    dynamic CanAddFollower(dynamic extraSlots)
    {
        if (Truth(extraSlots < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.PetsCurrent();
        var maximum = UO.GetPetsMax();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extraSlots <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getpetsmax-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getpetsmax-uogetpetsmax--uogetpetsmax"></a>
#### `UO.GetPetsMax()` — `UO.GetPetsMax()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPetsMax]`](DE-Runtime-Helpers-2#helper-285bed8c2820be8d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FollowersMax`](DE-Runtime-Helpers-1#helper-1c8085a541f4961e): `bridge.FollowersMax`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.FollowersMax
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getphysicalresist"></a>

[Українська](UO-Commands-14#entry-api-uo-getphysicalresist) · [Русский](RU-UO-Commands-15#entry-api-uo-getphysicalresist) · [English](EN-UO-Commands-11#entry-api-uo-getphysicalresist) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getphysicalresist) · [Français](FR-UO-Commands-13#entry-api-uo-getphysicalresist) · [Italiano](IT-UO-Commands-12#entry-api-uo-getphysicalresist) · [Español](ES-UO-Commands-12#entry-api-uo-getphysicalresist) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getphysicalresist) · [日本語](JA-UO-Commands-13#entry-api-uo-getphysicalresist) · [한국어](KO-UO-Commands-13#entry-api-uo-getphysicalresist)

<a name="entry-api-uo-getphysicalresist-uogetphysicalresist"></a>
## UO.GetPhysicalResist

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getphysicalresist-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetPhysicalResist();
```

Liest das Widerstandsfeld des aktuellen Charakters: physische Rüstung/Widerstand.

<a name="entry-api-uo-getphysicalresist-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-getphysicalresist-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="entry-api-uo-getphysicalresist-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.PhysicalResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- PhysicalResistance – Server-Rüstungs-/Statusfeld: Der klassische Server kann die Rüstungsbewertung übertragen, und Regeln mit Widerständen können physischen Widerstand übertragen. API konvertiert nicht von einem zum anderen und berechnet nicht den Prozentsatz der Schadensreduzierung. Armor und physische Aliase lesen dasselbe Feld.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getphysicalresist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getphysicalresist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetPhysicalResist();
UO.Print("GetPhysicalResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-getphysicalresist-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.GetPhysicalResist();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getphysicalresist-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetPhysicalResist();
    await Delay(500);
    var after = UO.GetPhysicalResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getphysicalresist-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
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

        var value = UO.GetPhysicalResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getphysicalresist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getphysicalresist-uogetphysicalresist--uogetphysicalresist"></a>
#### `UO.GetPhysicalResist()` — `UO.GetPhysicalResist()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPhysicalResist]`](DE-Runtime-Helpers-B#helper-be8376b48fd93853).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](DE-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Armor
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getping"></a>

[Українська](UO-Commands-15#entry-api-uo-getping) · [Русский](RU-UO-Commands-15#entry-api-uo-getping) · [English](EN-UO-Commands-11#entry-api-uo-getping) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getping) · [Français](FR-UO-Commands-13#entry-api-uo-getping) · [Italiano](IT-UO-Commands-12#entry-api-uo-getping) · [Español](ES-UO-Commands-12#entry-api-uo-getping) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getping) · [日本語](JA-UO-Commands-13#entry-api-uo-getping) · [한국어](KO-UO-Commands-13#entry-api-uo-getping)

<a name="entry-api-uo-getping-uogetping"></a>
## UO.GetPing

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getping-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetPing();
int UO.GetPing(object? timeout);
```

Liest die Antwortverzögerung des Spielservers. Ohne Argument wird die letzte Dimension verwendet; mit einer Zeitüberschreitung fordert eine neue Antwort an.

<a name="entry-api-uo-getping-parameter"></a>
### Parameter

- `timeout` – Timeout / timeoutMS – Wartezeit für einen Versuch in Millisekunden, konvertiert in int. Ein negativer Wert ist auf Null begrenzt. Mit 0 kann die Anfrage gesendet werden, es wird jedoch keine Antwort erwartet; Es ist keine unendliche Auszeit.

<a name="entry-api-uo-getping-rückgabewert"></a>
### Rückgabewert

int, Millisekunden. Wert >= 0 – Messung; 0 ms sind ebenfalls akzeptabel. -1 – keine Messung: Bei einem Formular mit einem Argument wurde die Anfrage nicht abgeschlossen oder die Antwort kam nicht rechtzeitig an. Das ist NICHT bool; 0 kann nicht als Misserfolg und -1 als Erfolg gewertet werden.

<a name="entry-api-uo-getping-verhalten"></a>
### Verhalten

- GetPing() sendet nichts und liest sofort das letzte ServerPing. Der alte Wert allein beweist nicht, dass die Verbindung jetzt funktioniert. Dies ist die letzte Serverechomessung, nicht der geglättete/Backup-TCP-Indikator-Ping und nicht der ICMP-Ping (Host). GetPing(Timeout) wartet auf eine neue Antwort und liest dann die letzte Servermessung.
- Durch Warten wird das aufrufende Skript verzögert, anstatt die Spielaktion zu bestätigen. Der Befehl stellt keine erneute Verbindung her und ändert die Netzwerkeinstellungen nicht. Der Server antwortet möglicherweise nicht auf Echo: Ein Fehler allein beweist nicht, dass die Verbindung unterbrochen wurde. Der Zeitpunkt hängt auch von der Ablaufplanung ab; Rufen Sie nicht für jeden Frame eine aktive Prüfung auf. Das Anhalten des Skripts unterbricht die Wartezeit.
- [UO.GetPing](DE-UO-Commands-12#entry-api-uo-getping) · [UO.CheckLag](DE-UO-Commands-03#entry-api-uo-checklag) · [UO.IsOnline](DE-UO-Commands-17#entry-api-uo-isonline)

<a name="entry-api-uo-getping-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getping-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetPing();
UO.Print("GetPing: " + Convert.ToString(result));
```

<a name="entry-api-uo-getping-1-getping--1--direktes-skript"></a>
#### 1. GetPing – 1 – direktes Skript

**Parameter und Ablauf:**

- Cache ohne neue Netzwerkanfrage lesen. Das Beispiel wählt 50 oder 200 ms aus, um bei einem Schwellenwert von 250 ms auf das Skript selbst zu warten. Die unbekannte Dimension wird separat verarbeitet. Bei diesen Zahlen handelt es sich um eine Beispieleinstellung und nicht um einen universellen Servergrenzwert.

```csharp
var pingMs = UO.GetPing();
if (Truth(pingMs < 0))
{
    UO.Print("No server latency sample");
    return null;
}
var delayMs = 50;
if (Truth(pingMs > 250))
{
    delayMs = 200;
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getping-2-getping--2--skriptfunktion"></a>
#### 2. GetPing — 2 — Skriptfunktion

**Parameter und Ablauf:**

- 1000 – maximale Wartezeit auf eine neue Antwort in Millisekunden. Bei -1 endet der Vorgang. Bei erfolgreicher Messung wird das Ausblenden angefordert; Eine Echoantwort ist kein Beweis für den erfolgreichen Einsatz der Fertigkeit.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var pingMs = UO.GetPing(1000);
    if (Truth(pingMs == -1))
    {
        UO.Print("No fresh server response");
        return null;
    }

    UO.UseSkill("Hiding");
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getping-3-getping--3--szenarioklasse"></a>
#### 3. GetPing – 3 – Szenarioklasse

**Parameter und Ablauf:**

- MeanPing(Samples, timeoutMs) vollständig angezeigt: 3 Versuche bei 500 ms; erfolglose Messungen werden aus der Mittelung ausgeschlossen. Wenn es keine erfolgreichen gibt, wird -1 zurückgegeben. Proben begrenzt auf 1–10; UO.Wait(100) reduziert die Anfragerate zwischen Versuchen.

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
        var meanMs = await MeanPing(3, 500);
        if (Truth(meanMs < 0))
        {
            UO.Print("No successful samples");
        }
        else
        {
            UO.Print("Measured mean, ms: " + Convert.ToString(meanMs));
        }

        return null;
    }

    async Task<dynamic> MeanPing(dynamic samples, dynamic timeoutMs)
    {
        if (Truth(samples < 1) || Truth(samples > 10))
        {
            return -1;
        }

        var total = 0;
        var count = 0;
        for (int i = (int)(1); i <= samples; i += (int)(1))
        {
            var current = UO.GetPing(timeoutMs);
            if (Truth(current >= 0))
            {
                total = total + current;
                count = count + 1;
            }

            await Delay(100);
        }

        if (Truth(count == 0))
        {
            return -1;
        }

        return total / count;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getping-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getping-uogetping--uogetping"></a>
#### `UO.GetPing()` — `UO.GetPing()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](DE-Runtime-Helpers-3#helper-3bb5c75fbeec5653).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](DE-Runtime-Helpers-7#helper-7899f3921eaa1062): `bridge.GetPing()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetPing() => bridge.GetPing();
```

<a name="entry-api-uo-getping-uogetpingtimeout--uogetpingany"></a>
#### `UO.GetPing(timeout)` — `UO.GetPing(Any)`

**Parameter:** `timeout` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetPing`](DE-Runtime-Helpers-D#helper-d7cf481b45ce31a1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPing`](DE-Runtime-Helpers-F#helper-fb7713c0209f6d32): `bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(timeout)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int GetPing(InjectionValue timeout) => bridge.GetPing(Math.Max(0, NumberConversions.ToInt(timeout)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getplayerstatustext"></a>

[Українська](UO-Commands-15#entry-api-uo-getplayerstatustext) · [Русский](RU-UO-Commands-15#entry-api-uo-getplayerstatustext) · [English](EN-UO-Commands-11#entry-api-uo-getplayerstatustext) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getplayerstatustext) · [Français](FR-UO-Commands-13#entry-api-uo-getplayerstatustext) · [Italiano](IT-UO-Commands-12#entry-api-uo-getplayerstatustext) · [Español](ES-UO-Commands-12#entry-api-uo-getplayerstatustext) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getplayerstatustext) · [日本語](JA-UO-Commands-13#entry-api-uo-getplayerstatustext) · [한국어](KO-UO-Commands-13#entry-api-uo-getplayerstatustext)

<a name="entry-api-uo-getplayerstatustext-uogetplayerstatustext"></a>
## UO.GetPlayerStatusText

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getplayerstatustext-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetPlayerStatusText(object? objID);
```

Erzeugt einen kurzen Text mit dem Namen und dem Zustand des Objekts.

<a name="entry-api-uo-getplayerstatustext-parameter"></a>
### Parameter

- `objID` – Seriell/ID eines bestimmten Objekts: int, Dezimal-/Hex-Zeichenfolge oder Set-Alias ​​self, backpack, lasttarget, lastobject oder Name AddObject. Dies ist nicht graphic/type.

<a name="entry-api-uo-getplayerstatustext-rückgabewert"></a>
### Rückgabewert

string im Format „Name HP/MaxHP“. Zum Beispiel „Rabe 75/100“. Für ein unbekanntes Objekt normalerweise „0/0“ mit einem führenden Leerzeichen. Dies ist Text, keine Struktur, bool oder ein offener Status-Gump.

<a name="entry-api-uo-getplayerstatustext-verhalten"></a>
### Verhalten

- GetName/GetHP/GetMaxHP werden gelesen, ohne nach einem Update zu fragen. Analysieren Sie Text nicht nach Leerzeichen, um ID oder HP zu erhalten: Der Name kann Leerzeichen enthalten. Verwenden Sie separate Getter-Befehle für Zahlen.

<a name="entry-api-uo-getplayerstatustext-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getplayerstatustext-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetPlayerStatusText("self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getplayerstatustext-1-zeigen-sie-ihre-gesundheit--direktes-drehbuch"></a>
#### 1. Zeigen Sie Ihre Gesundheit – direktes Drehbuch

**Parameter und Ablauf:**

- ObjID=self – aktuelles Zeichen.
- Print zeigt den fertigen Text im Journal.

```csharp
UO.Print(UO.GetPlayerStatusText("self"));
```

<a name="entry-api-uo-getplayerstatustext-2-überprüfen-sie-das-ziel-bevor-sie-es-anzeigen--skriptfunktion"></a>
#### 2. Überprüfen Sie das Ziel, bevor Sie es anzeigen – Skriptfunktion

**Parameter und Ablauf:**

- ObjID=serial des letzten Ziels.
- Exists verhindert die Ausgabe eines unbekannten Objekts wie 0/0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetPlayerStatusText(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getplayerstatustext-3-zwei-schnappschüsse-speichern--skriptklasse"></a>
#### 3. Zwei Schnappschüsse speichern – Skriptklasse

**Parameter und Ablauf:**

- 500 – Millisekunden zwischen den Messwerten.
- Der Text des Namens/HP wird verglichen, nicht alle Eigenschaften des Charakters.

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
        var before = UO.GetPlayerStatusText("self");
        await Delay(500);
        var after = UO.GetPlayerStatusText("self");
        if (Truth(before != after))
        {
            UO.Print(after);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getplayerstatustext-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getplayerstatustext-uogetplayerstatustextobjid--uogetplayerstatustextany"></a>
#### `UO.GetPlayerStatusText(objID)` — `UO.GetPlayerStatusText(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-423bfec096c42647).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](DE-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetHP`](DE-Runtime-Helpers-7#helper-7b13f416bc6d88d7): `bridge.GetHP(Arg(0))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](DE-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(Arg(0))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getplayerstatustext": return new InjectionValue(bridge.GetName(Arg(0)) + " " + bridge.GetHP(Arg(0)) + "/" + bridge.GetMaxHP(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getpoisonresist"></a>

[Українська](UO-Commands-15#entry-api-uo-getpoisonresist) · [Русский](RU-UO-Commands-15#entry-api-uo-getpoisonresist) · [English](EN-UO-Commands-11#entry-api-uo-getpoisonresist) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getpoisonresist) · [Français](FR-UO-Commands-13#entry-api-uo-getpoisonresist) · [Italiano](IT-UO-Commands-12#entry-api-uo-getpoisonresist) · [Español](ES-UO-Commands-12#entry-api-uo-getpoisonresist) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getpoisonresist) · [日本語](JA-UO-Commands-13#entry-api-uo-getpoisonresist) · [한국어](KO-UO-Commands-13#entry-api-uo-getpoisonresist)

<a name="entry-api-uo-getpoisonresist-uogetpoisonresist"></a>
## UO.GetPoisonResist

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getpoisonresist-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetPoisonResist();
```

Liest das Widerstandsfeld des aktuellen Charakters: Gift.

<a name="entry-api-uo-getpoisonresist-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-getpoisonresist-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="entry-api-uo-getpoisonresist-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.PoisonResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- Elementare Felder gibt es in den erweiterten Formen CharacterStatus (0x11), type >= 4. Der Befehl selbst prüft nicht die Server-Epoche. Der kompakte/alte Status ohne diese Felder verlässt den vorherigen Cache; Der neue Spieler ist zunächst 0. Giftresistenz ist keine Poisoned-Flagge; Es handelt sich auch nicht um eine Fertigkeit zur Abwehr von Zaubersprüchen.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getpoisonresist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getpoisonresist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetPoisonResist();
UO.Print("GetPoisonResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-getpoisonresist-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.GetPoisonResist();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getpoisonresist-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.GetPoisonResist();
    await Delay(500);
    var after = UO.GetPoisonResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-getpoisonresist-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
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

        var value = UO.GetPoisonResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getpoisonresist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getpoisonresist-uogetpoisonresist--uogetpoisonresist"></a>
#### `UO.GetPoisonResist()` — `UO.GetPoisonResist()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisonResist]`](DE-Runtime-Helpers-4#helper-4d4178d005117dde).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](DE-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.PoisonResistance
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getpoisoned"></a>

[Українська](UO-Commands-15#entry-api-uo-getpoisoned) · [Русский](RU-UO-Commands-15#entry-api-uo-getpoisoned) · [English](EN-UO-Commands-11#entry-api-uo-getpoisoned) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getpoisoned) · [Français](FR-UO-Commands-13#entry-api-uo-getpoisoned) · [Italiano](IT-UO-Commands-12#entry-api-uo-getpoisoned) · [Español](ES-UO-Commands-12#entry-api-uo-getpoisoned) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getpoisoned) · [日本語](JA-UO-Commands-13#entry-api-uo-getpoisoned) · [한국어](KO-UO-Commands-13#entry-api-uo-getpoisoned)

<a name="entry-api-uo-getpoisoned-uogetpoisoned"></a>
## UO.GetPoisoned

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getpoisoned-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetPoisoned();
int UO.GetPoisoned(object? value);
```

Überprüft die Vergiftung des Charakters.

<a name="entry-api-uo-getpoisoned-parameter"></a>
### Parameter

- `value` – Optionales Objekt in den gezeigten Formen: serial nach Nummer/Hex-Zeichenfolge, self, lasttarget oder registrierter Name AddObject. Das ist nicht type. Lesen Sie ohne Argument self. Unbekannter Text führt in manchen Formularen zu einem Konvertierungsfehler; Überprüfen Sie den Namen, bevor Sie anrufen.

<a name="entry-api-uo-getpoisoned-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Prüfergebnis != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig. 1 - mobile hat IsPoisoned, 0 hat keine Flagge oder mobile fehlt. Der Giftgrad und die verbleibende Zeit werden nicht zurückgegeben.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-getpoisoned-verhalten"></a>
### Verhalten

- Liest das lokale Modell: öffnet das Ziel nicht, fordert keinen Status an, ändert das Flag nicht und sendet das Paket nicht. Ein zerstörtes Objekt gilt bereits als fehlend, bevor der Eintrag aus dem Wörterbuch gelöscht wird.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Für Poisoned/Flying wird die Protokollversion berücksichtigt: bis 7.0.0.0 Bit 0x04 bedeutet Poison; beginnend mit 7.0.0.0 bedeutet es Flucht und das Gift wird separat gelagert. Der Flug wird nicht von Z aus berechnet.

<a name="entry-api-uo-getpoisoned-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getpoisoned-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetPoisoned();
UO.Print("GetPoisoned: " + Convert.ToString(result));
```

<a name="entry-api-uo-getpoisoned-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv speichert das Ergebnis einmal; true und false definieren zwei Zweige. Print zeigt nur eine Beispielnachricht an.

```csharp
var active = UO.GetPoisoned();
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

<a name="entry-api-uo-getpoisoned-2-ausgewähltes-objekt-und-volle-funktion-readstate--skriptfunktion"></a>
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
    return UO.GetPoisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getpoisoned-3-beachten-sie-eine-änderung-in-einer-halben-sekunde--skriptklasse"></a>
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
        var before = UO.GetPoisoned();
        await Delay(500);
        var after = UO.GetPoisoned();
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
<a name="entry-api-uo-getpoisoned-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getpoisoned-uogetpoisoned--uogetpoisoned"></a>
#### `UO.GetPoisoned()` — `UO.GetPoisoned()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisoned]`](DE-Runtime-Helpers-D#helper-d5cdfc18df78e077).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-5#helper-5da24316ddecfc1e).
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

<a name="entry-api-uo-getpoisoned-uogetpoisonedvalue--uogetpoisonedany"></a>
#### `UO.GetPoisoned(value)` — `UO.GetPoisoned(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetPoisoned]`](DE-Runtime-Helpers-D#helper-d5cdfc18df78e077).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-2#helper-2d0fa617d0df9666).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Poisoned`](DE-Runtime-Helpers-0#helper-09f03662cd669bce): `bridge.Poisoned(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
serial => bridge.Poisoned(serial)
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](DE-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getprice"></a>

[Українська](UO-Commands-15#entry-api-uo-getprice) · [Русский](RU-UO-Commands-15#entry-api-uo-getprice) · [English](EN-UO-Commands-11#entry-api-uo-getprice) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getprice) · [Français](FR-UO-Commands-13#entry-api-uo-getprice) · [Italiano](IT-UO-Commands-12#entry-api-uo-getprice) · [Español](ES-UO-Commands-12#entry-api-uo-getprice) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getprice) · [日本語](JA-UO-Commands-13#entry-api-uo-getprice) · [한국어](KO-UO-Commands-13#entry-api-uo-getprice)

<a name="entry-api-uo-getprice-uogetprice"></a>
## UO.GetPrice

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getprice-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetPrice(object? objID);
```

Liest den Item.Price, der dem Kunden für den serial-Artikel bekannt ist.

<a name="entry-api-uo-getprice-parameter"></a>
### Parameter

- `objID` – Seriennummer des Objekts oder unterstützter Name von self/backpack/lasttarget/saved object; Numerische Zeichenfolgen und 0x-Zeichenfolgen werden zur Laufzeit aufgelöst.

<a name="entry-api-uo-getprice-rückgabewert"></a>
### Rückgabewert

int – ungeprüfte Konvertierung von uint Item.Price in int. Ein fehlendes Element ergibt 0; Preise über 2147483647 werden als negative int angezeigt.

<a name="entry-api-uo-getprice-verhalten"></a>
### Verhalten

- Das Team fordert keinen Anbietervorschlag an. Der Wert hängt von den zuvor vom Client empfangenen Daten ab. Null kann auf einen unbekannten/Null-Preis oder das Fehlen eines Artikels hinweisen; Um ein Objekt zu überprüfen, verwenden Sie Exists.

<a name="entry-api-uo-getprice-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getprice-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetPrice(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getprice-1-preis-des-ausgewählten-artikels--direktes-skript"></a>
#### 1. Preis des ausgewählten Artikels – direktes Skript

**Parameter und Ablauf:**

- Das Ergebnis ist ein zwischengespeicherter Item.Price.

```csharp
var item = UO.LastTarget();
if (Truth(UO.Exists(item)))
{
    var price = UO.GetPrice(item);
    UO.Print(Convert.ToString(price));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getprice-2-null-serial--skriptfunktion"></a>
#### 2. Null serial – Skriptfunktion

**Parameter und Ablauf:**

- Ein fehlendes Element ergibt 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var price = UO.GetPrice(0);
    UO.Print(Convert.ToString(price));
    return null;
}
```

<a name="entry-api-uo-getprice-3-preisschnappschuss--skriptklasse"></a>
#### 3. Preisschnappschuss – Skriptklasse

**Parameter und Ablauf:**

- Nur ein neuer Aufruf liest das Modell erneut; Die Pause selbst verlangt keinen Preis.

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
        var item = UO.LastTarget();
        var before = UO.GetPrice(item);
        await Delay(500);
        var after = UO.GetPrice(item);
        UO.Print(Convert.ToString(before) + " " + Convert.ToString(after));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getprice-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getprice-uogetpriceobjid--uogetpriceany"></a>
#### `UO.GetPrice(objID)` — `UO.GetPrice(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-e2ce8e4784b7520d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetPrice`](DE-Runtime-Helpers-E#helper-e858867fe568fe87): `bridge.GetPrice(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getprice":

                    return new InjectionValue(bridge.GetPrice(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getprofile"></a>

[Українська](UO-Commands-15#entry-api-uo-getprofile) · [Русский](RU-UO-Commands-15#entry-api-uo-getprofile) · [English](EN-UO-Commands-12#entry-api-uo-getprofile) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getprofile) · [Français](FR-UO-Commands-13#entry-api-uo-getprofile) · [Italiano](IT-UO-Commands-12#entry-api-uo-getprofile) · [Español](ES-UO-Commands-12#entry-api-uo-getprofile) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getprofile) · [日本語](JA-UO-Commands-13#entry-api-uo-getprofile) · [한국어](KO-UO-Commands-13#entry-api-uo-getprofile)

<a name="entry-api-uo-getprofile-uogetprofile"></a>
## UO.GetProfile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getprofile-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.GetProfile(object? serial);
```

Liest die öffentliche Zeichenbeschreibung, die der Server für das Profilfenster sendet. Nützlich zum Lesen von Notizen oder zum Suchen nach Text in der Beschreibung des ausgewählten Charakters. Hierbei handelt es sich nicht um Managerprofileinstellungen.

<a name="entry-api-uo-getprofile-parameter"></a>
### Parameter

- `serial` – Zeichenserie: eine Zahl, eine Zeichenfolge mit ID 0x... oder ein Objektselektor wie „self“ oder „lasttarget“. Dies ist kein Körpertyp, kein Dateiname oder ein Managerprofil.

<a name="entry-api-uo-getprofile-rückgabewert"></a>
### Rückgabewert

string – Text der Hauptbeschreibung, ohne Titel und Unterschrift. Eine leere Beschreibung ist zulässig; Ein leeres Ergebnis ist auch möglich, wenn innerhalb von 3 Sekunden keine Antwort erfolgt. Dies ist nicht true/false. Bei jedem Anruf wird eine Anfrage gesendet; Wenn die Beschreibung bereits in der Sitzung gespeichert ist, wird sie sofort zurückgegeben, einschließlich eines Entwurfs des geöffneten Fensters. Dies ist keine Garantie für eine neue Serverantwort.

<a name="entry-api-uo-getprofile-verhalten"></a>
### Verhalten

- Die Beschreibung und ihr Entwurf gehören zur Sitzung. Wenn Sie das Spielfenster schließen, werden sie gespeichert, ohne sie zu veröffentlichen. Wenn Sie sie öffnen, wird das Profilfenster wiederhergestellt. Durch das explizite Schließen Ihres eigenen Profils wird der geänderte Text einmal gesendet. Der Text einer anderen Person wird nicht gesendet. Die neue Serverantwort ersetzt die alten Daten, durch Trennen der Verbindung werden diese gelöscht. GetProfile bearbeitet selbst nichts.

<a name="entry-api-uo-getprofile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getprofile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetProfile("self");
UO.Print("GetProfile: " + Convert.ToString(result));
```

<a name="entry-api-uo-getprofile-1-direkte-bewerbung--direktes-skript"></a>
#### 1. Direkte Bewerbung – direktes Skript

**Parameter und Ablauf:**

- „self“ – Beschreibung Ihres Charakters; keine Kontokonfiguration. Der vom Server empfangene oder bereits in der Sitzung gespeicherte Text wird angezeigt.

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getprofile-2-spielzustand--szenariofunktion"></a>
#### 2. Spielzustand – Szenariofunktion

**Parameter und Ablauf:**

- Erfordert vorhandenes lasttarget. FindText sucht im Freitext nach dem Wort „Healer“ (Groß-/Kleinschreibung beachten). Bei einer Übereinstimmung speichert AddObject das ausgewählte serial unter dem Namen healerNote. Dies ist eine Benutzernotiz, kein Berufsnachweis NPC.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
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

<a name="entry-api-uo-getprofile-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die gesamte Funktion HasPublicNote ist unten angegeben. Überprüft die Existenz eines Objekts und eines Teilstrings und gibt true/false zurück. „Gilde“ – Demotext; Eine leere Antwort bestätigt nicht das Fehlen eines solchen Datensatzes auf dem Server.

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
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getprofile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getprofile-uogetprofileserial--uogetprofileany"></a>
#### `UO.GetProfile(serial)` — `UO.GetProfile(Any)`

**Parameter:** `serial` (Any)

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetProfile`](DE-Runtime-Helpers-B#helper-b2188aa159bbcf8f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetProfile`](DE-Runtime-Helpers-5#helper-5990082e102ee666): `bridge.GetProfile(GetObject(serial))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(serial)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public string GetProfile(InjectionValue serial) => bridge.GetProfile(GetObject(serial));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getquantity"></a>

[Українська](UO-Commands-15#entry-api-uo-getquantity) · [Русский](RU-UO-Commands-15#entry-api-uo-getquantity) · [English](EN-UO-Commands-12#entry-api-uo-getquantity) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getquantity) · [Français](FR-UO-Commands-13#entry-api-uo-getquantity) · [Italiano](IT-UO-Commands-12#entry-api-uo-getquantity) · [Español](ES-UO-Commands-12#entry-api-uo-getquantity) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getquantity) · [日本語](JA-UO-Commands-13#entry-api-uo-getquantity) · [한국어](KO-UO-Commands-13#entry-api-uo-getquantity)

<a name="entry-api-uo-getquantity-uogetquantity"></a>
## UO.GetQuantity

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getquantity-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetQuantity(object? id);
```

Liest die Anzahl der Einheiten in einem Artikelstapel.

<a name="entry-api-uo-getquantity-parameter"></a>
### Parameter

- `id` ist die Seriennummer/ID des Objekts, nicht graphic/type. Zahl, Hex-String, Standardname self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse oder Name AddObject. Der Alias ​​muss festgelegt werden; Die Existenz wird durch Exists überprüft. Das registrierte Formular ohne Argumente verwendet self. Für diesen Befehl ist die ID erforderlich.

<a name="entry-api-uo-getquantity-rückgabewert"></a>
### Rückgabewert

int – Betragsfeld eines bestimmten Artikels. Ein Stapel von 1000-Einheiten gibt normalerweise 1000 zurück; Einzelstück - 1. Für das unbekannte serial und für das Zeichen wird 0 zurückgegeben. Dies ist nicht die Anzahl der untergeordneten Gegenstände der Truhe und nicht die Gegenstandsgrenze des Befehls MassMove.

<a name="entry-api-uo-getquantity-verhalten"></a>
### Verhalten

- Es werden die aktuellsten, dem Client bereits bekannten Daten gelesen; Die Update-Anfrage wird nicht an den Server gesendet.
- Ein unbekanntes Objekt und eine Eigenschaft, die noch nicht abgerufen wurde, können einen Null-/leeren Wert haben. Überprüfen Sie Exists und die Bedingungen einer bestimmten Aktion.

<a name="entry-api-uo-getquantity-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getquantity-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetQuantity("lastobject");
UO.Print("GetQuantity: " + Convert.ToString(result));
```

<a name="entry-api-uo-getquantity-1-zeigen-sie-die-größe-des-gefundenen-stapels-an--direktes-skript"></a>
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

<a name="entry-api-uo-getquantity-2-mindestmenge-prüfen--script-funktion"></a>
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

<a name="entry-api-uo-getquantity-3-unterscheiden-sie-die-anzahl-der-stapel-von-einsen--szenarioklasse"></a>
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
<a name="entry-api-uo-getquantity-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getquantity-uogetquantityid--uogetquantityany"></a>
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

<a name="entry-api-uo-getquantity-uogetquantityid--uogetquantityinteger"></a>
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

<a name="entry-api-uo-getquantity-uogetquantityid--uogetquantitystring"></a>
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


<a name="entry-api-uo-getquestarrow"></a>

[Українська](UO-Commands-15#entry-api-uo-getquestarrow) · [Русский](RU-UO-Commands-15#entry-api-uo-getquestarrow) · [English](EN-UO-Commands-12#entry-api-uo-getquestarrow) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getquestarrow) · [Français](FR-UO-Commands-13#entry-api-uo-getquestarrow) · [Italiano](IT-UO-Commands-12#entry-api-uo-getquestarrow) · [Español](ES-UO-Commands-12#entry-api-uo-getquestarrow) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getquestarrow) · [日本語](JA-UO-Commands-13#entry-api-uo-getquestarrow) · [한국어](KO-UO-Commands-13#entry-api-uo-getquestarrow)

<a name="entry-api-uo-getquestarrow-uogetquestarrow"></a>
## UO.GetQuestArrow

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getquestarrow-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetQuestArrow();
dynamic UO.GetQuestArrow(object? point);
```

Liest die Position des Server-Task-Pfeils. Ermöglicht dem Skript zu wissen, wohin der vom Server empfangene Pfeil zeigt; Sie liest den Track-Befehl nicht.

<a name="entry-api-uo-getquestarrow-parameter"></a>
### Parameter

- `point` – Veralteter optionaler Platzhalter. Aus Kompatibilitätsgründen wird die Form UO.GetQuestArrow(point) beibehalten; Das Argument wird nicht gelesen oder geändert. Verwenden Sie UO.GetQuestArrow() und sein Rückgabearray.

<a name="entry-api-uo-getquestarrow-rückgabewert"></a>
### Rückgabewert

Array [existiert, x, y], genau drei ganze Zahlen. [0] - 1 (true), wenn ein Serverpfeil vorhanden ist, andernfalls 0 (false); [1] – X, [2] – Y. Ohne Pfeil [0, 0, 0]. Nur das Feld [0] ist ein boolesches Attribut; das gesamte Array ist nicht bool. Bei mehreren Pfeilen wird der erste gespeicherte gelesen, eine Auswahl durch ID gibt es nicht.

<a name="entry-api-uo-getquestarrow-verhalten"></a>
### Verhalten

- Server- und lokale Pfeile werden getrennt gespeichert. Track(0) entfernt den Serverpfeil nicht. Ohne Grafik wird der Marker gespeichert und erscheint beim Öffnen des Fensters. Durch das Schließen des Spielfensters werden keine Markierungen entfernt; Durch das Unterbrechen der Verbindung werden sie gelöscht. Der Server kann seinen Pfeil bewegen oder entfernen. Koordinaten beweisen nicht, dass das Ziel erreichbar ist.
- Zellenkoordinaten auf der aktuellen Karte, keine Fensterpixel. Z und Kartennummer werden nicht akzeptiert. Wählen Sie einen vorhandenen Punkt auf Ihrer Karte aus. Das Team prüft nicht das Gelände, plant keine Route und verfolgt kein sich bewegendes Ziel.
- Veralteter optionaler Platzhalter. Aus Kompatibilitätsgründen wird die Form UO.GetQuestArrow(point) beibehalten; Das Argument wird nicht gelesen oder geändert. Verwenden Sie UO.GetQuestArrow() und sein Rückgabearray.

<a name="entry-api-uo-getquestarrow-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getquestarrow-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetQuestArrow();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-getquestarrow-1-direkte-bewerbung--direktes-skript"></a>
#### 1. Direkte Bewerbung – direktes Skript

**Parameter und Ablauf:**

- Zuerst wird [0] geprüft; dann kann [1]/[2] als X/Y gelesen werden. Übergeben Sie nicht das gesamte Array als serial oder bool.

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getquestarrow-2-spielzustand--szenariofunktion"></a>
#### 2. Spielzustand – Szenariofunktion

**Parameter und Ablauf:**

- Kopiert die Koordinaten des Serverpfeils auf den lokalen Track-Marker. Das ist keine Bewegung. Wenn der Server später den Pfeil verschiebt, bleibt der lokale an der gleichen Stelle.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var arrow = UO.GetQuestArrow();
    if (Truth(arrow[0] == 1))
    {
        UO.Track(1, arrow[1], arrow[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getquestarrow-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- ArrowDistance gibt die Entfernung UO.GetDistance(x,y) zum Serverpunkt zurück oder −1, wenn kein Pfeil vorhanden ist. Bei einem Abstand von bis zu zwei Zellen wird nur der lokale Track entfernt, der Serverpfeil bleibt erhalten.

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
        var distance = ArrowDistance();
        if (Truth(distance >= 0) && Truth(distance <= 2))
        {
            UO.Track(0);
        }

        return null;
    }

    dynamic ArrowDistance()
    {
        var arrow = UO.GetQuestArrow();
        if (Truth(arrow[0] == 0))
        {
            return -1;
        }

        return UO.GetDistance(arrow[1], arrow[2]);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getquestarrow-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getquestarrow-uogetquestarrow--uogetquestarrow"></a>
#### `UO.GetQuestArrow()` — `UO.GetQuestArrow()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Array`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-55dc4f0a1c9aac86).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`](DE-Runtime-Helpers-2#helper-27b53088f3dd3320): `bridge.GetQuestArrow()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getquestarrow":

                    return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());
```

<a name="entry-api-uo-getquestarrow-uogetquestarrowpoint--uogetquestarrowany"></a>
#### `UO.GetQuestArrow(point)` — `UO.GetQuestArrow(Any)`

**Parameter:** `point` (Any)

**Ergebnis:** `dynamic` / `Array`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-55dc4f0a1c9aac86).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`](DE-Runtime-Helpers-2#helper-27b53088f3dd3320): `bridge.GetQuestArrow()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getquestarrow":

                    return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getrace"></a>

[Українська](UO-Commands-15#entry-api-uo-getrace) · [Русский](RU-UO-Commands-15#entry-api-uo-getrace) · [English](EN-UO-Commands-12#entry-api-uo-getrace) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getrace) · [Français](FR-UO-Commands-13#entry-api-uo-getrace) · [Italiano](IT-UO-Commands-12#entry-api-uo-getrace) · [Español](ES-UO-Commands-12#entry-api-uo-getrace) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getrace) · [日本語](JA-UO-Commands-14#entry-api-uo-getrace) · [한국어](KO-UO-Commands-13#entry-api-uo-getrace)

<a name="entry-api-uo-getrace-uogetrace"></a>
## UO.GetRace

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getrace-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetRace();
```

Liest die Rasse des Charakters aus dem Clientmodell.

<a name="entry-api-uo-getrace-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-getrace-rückgabewert"></a>
### Rückgabewert

int – 1=Mensch, 2=Elf, 3=Wasserspeier entsprechend dem Kundenmodell. 0 bedeutet, dass kein Zeichen geladen ist. Es ist nicht body/graphic und nicht serial.

<a name="entry-api-uo-getrace-verhalten"></a>
### Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getrace-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getrace-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetRace();
UO.Print("GetRace: " + Convert.ToString(result));
```

<a name="entry-api-uo-getrace-1-zeigen-sie-den-aktuellen-wert-ihres-charakters-an--direktes-skript"></a>
#### 1. Zeigen Sie den aktuellen Wert Ihres Charakters an – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente bezieht sich auf self. Die Rasse des Charakters wird im Wert gespeichert.
- Convert.ToString wandelt die auszugebende Zahl um und ändert die Bedeutung des Ergebnisses nicht.

```csharp
var value = UO.GetRace();
UO.Print("GetRace: " + Convert.ToString(value));
```

<a name="entry-api-uo-getrace-2-wert-in-der-anwendungsvalidierung-verwenden--skriptfunktion"></a>
#### 2. Wert in der Anwendungsvalidierung verwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der Wert wird einmal ohne Argumente gelesen. Die Rasse des Charakters wird in der angezeigten Berechnung oder Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.GetRace();
    if (Truth(value == 3))
    {
        UO.Print("Player race is gargoyle");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getrace-3-sehen-sie-sich-die-veränderung-in-einer-sekunde-an--skriptunterricht"></a>
#### 3. Sehen Sie sich die Veränderung in einer Sekunde an – Skriptunterricht

**Parameter und Ablauf:**

- Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. UO.Wait(1000) gibt eine Pause in Millisekunden zwischen den Aufnahmen.
- Änderung im Vergleich: Charakterrasse. Ein Beispiel ändert nichts auf der Welt und wartet nicht endlos. Ereignisse innerhalb dieser Sekunde können übersehen werden.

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
        var before = UO.GetRace();
        await Delay(1000);
        var after = UO.GetRace();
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
<a name="entry-api-uo-getrace-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getrace-uogetrace--uogetrace"></a>
#### `UO.GetRace()` — `UO.GetRace()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [GetRace]`](DE-Runtime-Helpers-0#helper-022aa6993b293706).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Race`](DE-Runtime-Helpers-7#helper-7b5a3501085f9747): `bridge.Race`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.Race
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-getresist"></a>

[Українська](UO-Commands-15#entry-api-uo-getresist) · [Русский](RU-UO-Commands-15#entry-api-uo-getresist) · [English](EN-UO-Commands-12#entry-api-uo-getresist) · [Deutsch](DE-UO-Commands-12#entry-api-uo-getresist) · [Français](FR-UO-Commands-13#entry-api-uo-getresist) · [Italiano](IT-UO-Commands-12#entry-api-uo-getresist) · [Español](ES-UO-Commands-12#entry-api-uo-getresist) · [繁體中文](ZH-TW-UO-Commands-11#entry-api-uo-getresist) · [日本語](JA-UO-Commands-14#entry-api-uo-getresist) · [한국어](KO-UO-Commands-13#entry-api-uo-getresist)

<a name="entry-api-uo-getresist-uogetresist"></a>
## UO.GetResist

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-getresist-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetResist(object? resistance);
```

Liest einen der Widerstände Ihres Charakters mithilfe eines numerischen oder String-Selektors.

<a name="entry-api-uo-getresist-parameter"></a>
### Parameter

- `resistance` – Widerstand ist erforderlich. Zahlen: 0=physisch, 1=Feuer, 2=Kälte, 3=Gift, 4=Energie. Linien: physisch/physisch/Rüstung, Feuer, Kälte, Gift, Energie. Groß- und Kleinschreibung sowie nachfolgende Leerzeichen werden ignoriert. Es gibt kein serial, type, hue, kein Sicht- oder zweites Argument.

<a name="entry-api-uo-getresist-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="entry-api-uo-getresist-verhalten"></a>
### Verhalten

- GetResistance unterscheidet zunächst den Werttyp: Die Zeichenfolgen „1“ und „0“ sind unbekannte Namen, ergeben 0 und sind keine numerischen Selektoren. Ein Nicht-String double verwirft den Bruch auf Null: 1.9 -> Feuer, -0.9 -> physisch. true=1 wählt Feuer, false=0 wählt physisch; Array/null wird ebenfalls in 0 konvertiert. Verwenden Sie eine explizite Ganzzahl oder einen gültigen Namen. Die Namen AddObject sind nicht erlaubt.
- GetResistance wählt genau ein Brückenfeld aus. Unbekannte Nummern/Namen geben int 0 aus, ohne das Feld zu lesen. Der Befehl entfernt fünf Werte nicht atomar und verändert den Widerstand nicht.
- PhysicalResistance – Server-Rüstungs-/Statusfeld: Der klassische Server kann die Rüstungsbewertung übertragen, und Regeln mit Widerständen können physischen Widerstand übertragen. API konvertiert nicht von einem zum anderen und berechnet nicht den Prozentsatz der Schadensreduzierung. Armor und physische Aliase lesen dasselbe Feld.
- Elementare Felder gibt es in den erweiterten Formen CharacterStatus (0x11), type >= 4. Der Befehl selbst prüft nicht die Server-Epoche. Der kompakte/alte Status ohne diese Felder verlässt den vorherigen Cache; Der neue Spieler ist zunächst 0. Giftresistenz ist keine Poisoned-Flagge; Es handelt sich auch nicht um eine Fertigkeit zur Abwehr von Zaubersprüchen.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Aufrufen von Lesevorgängen im Spielstream mit der Möglichkeit, das Warten per Skript abzubrechen. Fragt den Status nicht ab, öffnet kein Ziel, sendet kein Paket, ändert die Eigenschaften nicht und fügt keine Verzögerung hinzu.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.

<a name="entry-api-uo-getresist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-getresist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetResist("fire");
UO.Print("GetResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-getresist-1-nach-namen-mit-unterschiedlicher-groß--und-kleinschreibung-auswählen--direktes-skript"></a>
#### 1. Nach Namen mit unterschiedlicher Groß- und Kleinschreibung auswählen – direktes Skript

**Parameter und Ablauf:**

- Resistance=" FiRe " wählt Feuer nach dem Entfernen nachfolgender Leerzeichen aus und unterscheidet nicht zwischen Groß- und Kleinschreibung. Der Wert bleibt eine vorzeichenbehaftete Zahl. der Anblick erscheint nicht.

```csharp
var value = UO.GetResist(" FiRe ");
UO.Print("Fire resistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-getresist-2-vergleichen-sie-numerische-und-string-selektoren--skriptfunktion"></a>
#### 2. Vergleichen Sie numerische und String-Selektoren – Skriptfunktion

**Parameter und Ablauf:**

- 2 wählt kalt; "Gift" - Gift. Dies sind Selektoren, nicht serial. Der Vergleich zweier Snapshots ergibt bool; Giftresistenz sagt nicht aus, ob ein Charakter vergiftet ist.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cold = UO.GetResist(2);
    var poison = UO.GetResist("poison");
    if (Truth(cold < poison))
    {
        UO.Print("Cold resistance is lower");
    }
    else
    {
        UO.Print("Cold resistance is equal or higher");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-getresist-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
#### 3. Vollständige Funktion zum Testen des minimalen Widerstands – Skriptklasse

**Parameter und Ablauf:**

- Minimum=50 ist ein Beispiel für eine Anforderung, kein Client-Limit. ResistanceAtLeast lehnt den fehlenden Player ab, liest einen Wert und gibt bool zurück: true oder false, wenn Wert >= Minimum. Der Widerstand selbst beträgt nicht bool. Die Funktion wird unten vollständig deklariert.
- Selektor wird ohne Änderungen von der Funktion an GetResist übergeben; Das Beispiel verwendet „Feuer“. Die Funktion prüft, ob der Player vorhanden ist, validiert jedoch nicht den willkürlichen Selektor und bestätigt nicht die Aktualität des Status. Verwenden Sie den Selektor aus der Liste oben.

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
        if (Truth(Truth(ResistanceAtLeast("fire", 50)) == true))
        {
            UO.Print("Local fire resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic selector, dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.GetResist(selector);
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-getresist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-getresist-uogetresistresistance--uogetresistany"></a>
#### `UO.GetResist(resistance)` — `UO.GetResist(Any)`

**Parameter:** `resistance` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.GetResistance`](DE-Runtime-Helpers-5#helper-500232323ccbf448).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(resistance)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](DE-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FireResistance`](DE-Runtime-Helpers-5#helper-5f7dd6e1f7fb49cb): `bridge.FireResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ColdResistance`](DE-Runtime-Helpers-7#helper-7be00ad6a37ef491): `bridge.ColdResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PoisonResistance`](DE-Runtime-Helpers-C#helper-c53f0f7e6b12691c): `bridge.PoisonResistance`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](DE-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private int GetResistance(InjectionValue resistance)

        {

            if (resistance.Kind != InjectionValueKind.String)

            {

                switch (NumberConversions.ToInt(resistance))

                {

                    case 0: return bridge.Armor;

                    case 1: return bridge.FireResistance;

                    case 2: return bridge.ColdResistance;

                    case 3: return bridge.PoisonResistance;

                    case 4: return bridge.EnergyResistance;

                    default: return 0;

                }

            }



            switch ((resistance.String ?? string.Empty).Trim().ToLowerInvariant())

            {

                case "physical":

                case "phys":

                case "armor": return bridge.Armor;

                case "fire": return bridge.FireResistance;

                case "cold": return bridge.ColdResistance;

                case "poison": return bridge.PoisonResistance;

                case "energy": return bridge.EnergyResistance;

                default: return 0;

            }

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


