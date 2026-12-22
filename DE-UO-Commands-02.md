# UO-Befehle 2

<a name="entry-api-uo-attacknearest"></a>

[Українська](UO-Commands-02#entry-api-uo-attacknearest) · [Русский](RU-UO-Commands-02#entry-api-uo-attacknearest) · [English](EN-UO-Commands-01#entry-api-uo-attacknearest) · [Deutsch](DE-UO-Commands-02#entry-api-uo-attacknearest) · [Français](FR-UO-Commands-02#entry-api-uo-attacknearest) · [Italiano](IT-UO-Commands-02#entry-api-uo-attacknearest) · [Español](ES-UO-Commands-02#entry-api-uo-attacknearest) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-attacknearest) · [日本語](JA-UO-Commands-02#entry-api-uo-attacknearest) · [한국어](KO-UO-Commands-02#entry-api-uo-attacknearest)

<a name="entry-api-uo-attacknearest-uoattacknearest"></a>
## UO.AttackNearest

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-attacknearest-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.AttackNearest(object? notoriety);
int UO.AttackNearest(object? notoriety, object? distance);
int UO.AttackNearest(object? notoriety, object? distance, object? body);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask, object? aliveOnly);
int UO.AttackNearest(object? notoriety, object? distance, object? body, object? maxZ, object? nearest, object? color, object? classMask, object? aliveOnly, object? visibleOnly);
```

Wählt ein geeignetes Kampfziel aus und übergibt es an den Angriffsführer. Filter begrenzen die zulässigen Zeichen. benutzerdefiniert classMask legt die Ausrüstungs- und Klassenpriorität fest, am nächsten – Auswahl innerhalb einer Klasse.

<a name="entry-api-uo-attacknearest-parameter"></a>
### Parameter

- `notoriety` – Beziehungsstatus zum vom Server empfangenen Charakter: 0 – unbekannt, 1 – unschuldig, 2 – Verbündeter, 3 – grau, 4 – kriminell, 5 – Feind, 6 – Mörder, 7 – Unverwundbar. Die Zahl bedeutet einen Status; „5|6“ oder eine Reihe von Zahlen – eine der oben genannten. Es liegt nicht an der Farbe der Kleidung oder der Klasse. Eine negative Zahl (normalerweise -1), 0xFFFF, „beliebig“, eine leere Zeichenfolge oder ein leeres Array deaktiviert diesen Filter separat. Eine ungültige Zeichenfolge ohne gültige Zahlen findet niemanden. Die Reihenfolge der Status legt keine Priorität fest. Der 5-Filter wählt den Feind aus, anstatt automatisch ein beliebiges NPC/Monster auszuwählen. Die tatsächlichen Werte hängen vom Server ab.
- `distance` – Horizontaler Radius in Zellen einschließlich: 5 ermöglicht den Abstand 0..5. Der Abstand beträgt max(abs(dx),abs(dy)), daher ist die angrenzende Diagonale ebenfalls 1. Standardmäßig oder wenn die Zahl negativ ist, wird UO.FindDistance() anstelle einer unbegrenzten Suche verwendet. 0 verlässt dieselbe X/Y-Zelle. Nicht die Länge der Strecke; Hindernisse und Böden werden von diesem Parameter nicht überprüft.
- `body` – Grafik des Körpers des Charakters/NPC, nicht ID eines bestimmten Charakters und nicht type der getragenen Rüstung. Eine Zahl, eine Hex-Zeichenfolge, die Zeichenfolge „0x0190|0x0191“ oder ein Array von Zahlen. 0x0190 (400) – männlicher Mensch; 0x0191 (401) – weiblicher Mensch. Die Maske vereint beide Körper. Die Liste umfasst nicht automatisch andere Rassen, Geister oder Transformationen; Tabelle der Standard-Grafikkörpertypen. Eine negative Zahl (standardmäßig -1), 0xFFFF, „beliebig“, eine leere Zeichenfolge oder ein leeres Array allein – ein beliebiger Körper. Unbekannter Text ohne gültige Nummer führt zu einem leeren Ergebnis.
- `maxZ` – Maximale Bauchmuskeln (Z des Ziels – Z des eigenen Charakters), einschließlich, in Welt-Z-Einheiten. Dabei handelt es sich nicht um die Anzahl der Stockwerke oder X/Y-Zellen. maxZ=4 mit Z-Spieler 10 erlaubt Z-Ziel 6..14; 0 erfordert genau die gleiche Höhe. Standardmäßig/für eine negative Zahl wird UO.FindVertical() verwendet. Auf der Treppe kann ein gleiches Z das gewünschte Ziel eliminieren. Selbst ein kleiner Unterschied in Z beweist nicht die Zugänglichkeit des Bodens.
- `nearest` - true/1 wählt standardmäßig das am besten passende Zeichen aus; Gleicher Abstand ist durch kleinere serial zulässig. false/0 behält das erste übereinstimmende Objekt in der Client-Listenreihenfolge bei und wählt nicht das am weitesten entfernte Objekt aus. Bei classMask gilt zuerst die Klassenpriorität, dann der klasseninterne Abstand.
- `color` – Farbton von mobile selbst: int oder numerische/hexadezimale Zeichenfolge. Negative Zahl (standardmäßig -1) und 0xFFFF – jedes hue; 0 ist genau hue 0 und kein beliebiger Wert. Nicht die Farbe des Berühmtheitsstreifens oder der Farbton der Kleidung. Dieser Parameter überprüft nicht die Farbe des getragenen Artikels.
- `classMask` – Namen von Regeln, die von UO.SetClassMask in derselben Skriptlaufzeit vordefiniert wurden. Beispiel: „DTMH|hunter|spare“ – Priorität von links nach rechts; Ein Array von Strings ist ebenfalls zulässig. Irgendwelche Namen, Groß- und Kleinschreibung ist nicht wichtig. Zeilentrennzeichen: |, Komma oder ;. Jeder unbekannte Name/leere Element in der Liste hebt die Auswahl der gesamten Auswahl auf: Ergebnis 0, kein Angriff. Dies ist keine numerische Bitmaske: 7 bedeutet nicht drei Klassen. Ein fehlendes Argument, -1, „-1“, „any“, „all“ oder die leere Zeichenfolge deaktiviert den Klassenfilter separat. Magier/Tank/Bogenschütze sind nicht integriert: Ohne die Registrierung solcher Regeln wird es keine Matches geben.
- `aliveOnly` – true/1 schließt Mobiltelefone mit IsDead != 0 aus; false/0 fügt diese Bedingung standardmäßig nicht hinzu. Kein Vergleich von HP mit Null, keine Suche nach Leichengegenständen und keine Garantie, dass das Ziel nach der Beschwörung am Leben bleibt.
- `visibleOnly` - true/1 erfordert IsVisible=1 entsprechend dem aktuellen Stand ClassicUO; false/0 fügt standardmäßig keine Bedingung hinzu. Hierbei handelt es sich um die Sichtbarkeit des geladenen Objekts für den Kunden, nicht um eine Wand-/Sichtlinienprüfung. Zur geometrischen Prüfung gibt es ein eigenes UO.CheckLOS mit Koordinaten; Der Server kann die Aktion dennoch ablehnen.

<a name="entry-api-uo-attacknearest-rückgabewert"></a>
### Rückgabewert

int - serial ausgewählt mobile oder 0, wenn kein geeignetes Ziel vorhanden ist oder classMask ungültig ist. Dies ist keine 1/0-Flagge, kein body/type, keine Entfernung oder Bestätigung eines Angriffs. Feind überprüfen != 0; Feind == true ist in C# nicht gültig: int lässt sich nicht mit bool vergleichen. Wenn ID ungleich Null ist, kann der ClassicUO-Handler immer noch eine Bestätigung des Innocent-Angriffs anzeigen; Der Server kann die Aktion ablehnen.

<a name="entry-api-uo-attacknearest-verhalten"></a>
### Verhalten

- Lokale Suche: nur bereits heruntergeladene Handys. Ignore wird berücksichtigt; self ist ausgeschlossen, mit Ausnahme des expliziten includeSelf=true in den Befehlen, die es unterstützen. Behälter und Gegenstände sind keine Mobilgeräte.
- Die Bedingungen gelten gemeinsam (AND). Gültige Alternativen innerhalb von body/bekanntheit werden durch OR kombiniert. Die Suche ändert FindItem, FindCount und GetFoundItems nicht.
- In body/bekanntheit verwendet eine Maske mit gültigen Zahlen genau diese: „any|5“ begrenzt sie immer noch auf den Wert 5. Leere/ungültige Elemente neben gültigen Zahlen werden ignoriert. Für keine Einschränkung übergeben Sie -1 separat. Übertragen Sie diese Regel nicht auf classMask: Unbekannter Klassenname lehnt die gesamte Liste ab.
- Die Teams öffnen keinen Bereich der Welt, laufen nicht zum Ziel und prüfen nicht die Passierbarkeit der Route. Zwischen der Auswahl und der Verarbeitung durch den Server kann sich der Zustand der Welt ändern.
- Die Übertragung von true und 1 ist für die Flags false und 0 gleichwertig. Andere Zahlen ungleich Null werden ebenfalls in true umgewandelt, aber 8/9 sind keine separaten Modi; Verwenden Sie klar true/false.
- Der Name ist eine individuelle Bezeichnung, kein Serverberuf. Sie können die Regel DTMH, my_group oder jedes andere Wort nennen. Die Engine bestimmt Fertigkeiten/Klassen auf dem Server nicht anhand des Charakternamens.
- Bei Bedarf bedeutet ein type oder flaches Array mindestens eine Sache aus der Liste. Eine Reihe von Gruppen bedeutet: Sie benötigen mindestens eine Sache aus JEDER Gruppe. Zum Beispiel erfordert [Leder, Stäbe] Leder UND einen Stab. Hierbei handelt es sich um eine Reihe von Alternativen und nicht um die Verpflichtung, die gesamte aufgeführte Garderobe zu tragen.
- Jeder Gegenstand, der aus dem Verbotenen Bereich getragen wird, schließt den Charakter von dieser Regel aus, auch wenn die erforderlichen Voraussetzungen erfüllt sind. Leder und eine verbotene Kette erfüllen nicht die Lederregel. Andere Regeln werden weiterhin getestet.
- Es werden nur beladene Gegenstände gezählt, die auf den Schichten 1..24 getragen werden, mit Ausnahme des Rucksacks 21. Der Inhalt von Rucksack/Truhe, Reittier 25, Magazin 26..28 und Bank 29 gilt nicht als Kleidung. Vergleicht graphic/type; Die Dinge serial, Name und hue werden hier nicht verwendet.
- Ohne die entsprechende geladene Ausrüstung stimmt die Liste nicht überein. Das Fehlen eines verbotenen Elements in den lokalen Daten beweist nicht, dass es auf dem Server nicht vorhanden ist, sofern der Server das Gerät noch nicht gesendet hat. Der Client errät keine versteckten Daten.
- Die Regeln gehören zu einem Laufzeitskript, einschließlich seiner Funktionen und Includes; werden nicht auf andere unabhängige Starts übertragen und nicht im Profil gespeichert. Definieren Sie diese bei einem erneuten Start erneut, beispielsweise durch die allgemeine Einrichtungsprozedur. Ein wiederholtes SetClassMask ersetzt die gleichnamige Regel erst, nachdem die neuen Daten vollständig überprüft wurden.
- Arrays werden bei der Registrierung kopiert. Das Ändern des ursprünglichen Arrays ändert nichts an der Regel: Wiederholen Sie SetClassMask. Mehrere Übereinstimmungsregeln werden durch die Reihenfolge der Namen in classMask aufgelöst. Es gibt keine Standard-Bekleidungstische für Kellner.
- 1..9 Positionsargumente werden unterstützt. Sie können den Schwanz weglassen; Um classMask zu setzen, müssen die ersten sechs Argumente übergeben werden. Verwenden Sie den Namen var, um die Bedeutung jeder Position anzuzeigen.
- Ein Ziel wird ausgewählt und der Angriff wird einmal gesendet. Dies ist kein automatischer Kampfzyklus. Ohne classMask werden der Gerätefilter und die Artikelauslesung nicht durchgeführt.
- Zuerst die allgemeinen Filter, dann die Priorität von links nach rechts, dann die nächstgelegene. nearest=false behält weiterhin die Klassenpriorität, wählt jedoch innerhalb der ersten passenden Klasse das erste mobile in der Liste des Clients aus.
- Der alte Versuch, in einem Namen/Titel nach einer Teilzeichenfolge zu suchen, wurde durch Geräteregeln ersetzt. Verschieben Sie solche Skripte in ein explizites SetClassMask; Der Name des Charakters identifiziert ihn nicht mehr als eine bestimmte Klasse.

<a name="entry-api-uo-attacknearest-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-attacknearest-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.AttackNearest(5, 5);
UO.Print("AttackNearest: " + Convert.ToString(result));
```

<a name="entry-api-uo-attacknearest-1-nächster-feind-in-fünf-zellen-kurzform--direkte-schrift"></a>
#### 1. Nächster Feind in fünf Zellen: Kurzform – direkte Schrift

**Parameter und Ablauf:**

- body=-1, maxZ=FindVertical(), near=true, color=-1, classMask deaktiviert, aliveOnly=false, visibleOnly=false. Um sicherzustellen, dass tote Personen ausgeschlossen werden, verwenden Sie das vollständige Formular unten.

```csharp
var enemy = UO.AttackNearest(5, 5);
if (Truth(enemy == 0))
{
    return null;
}
UO.AddObject("combat_target", enemy);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attacknearest-2-nur-gegebene-körper-und-gleiche-höhe-alle-flags-ohne-klassen--skriptfunktion"></a>
#### 2. Nur gegebene Körper und gleiche Höhe: alle Flags ohne Klassen – Skriptfunktion

**Parameter und Ablauf:**

- maxZ=0 ist für strenge Höhenvergleiche nützlich, kann aber das Ziel an der Stufe abschneiden. visibleOnly prüft die Wand nicht. Alle neun Argumente sind signiert; gibt ID zurück, nicht true.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "5|6";
    var radius = 8;
    var bodies = "0x0190|0x0191";
    var heightTolerance = 0;
    dynamic chooseNearest = true;
    var bodyHue = -1;
    var equipmentClasses = -1;
    dynamic requireAlive = true;
    dynamic requireVisible = true;
    var enemy = UO.AttackNearest(status, radius, bodies, heightTolerance, chooseNearest, bodyHue, equipmentClasses, requireAlive, requireVisible);
    if (Truth(enemy != 0))
    {
        UO.AddObject("enemy_same_height", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attacknearest-3-eigene-namen-eigene-sachen-und-angriffsreihenfolge--szenarioklasse"></a>
#### 3. Eigene Namen, eigene Sachen und Angriffsreihenfolge – Szenarioklasse

**Parameter und Ablauf:**

- DTMH wird zuerst ausgewählt; nur wenn es kein passendes DTMH gibt – schwer, dann Jäger. DTMH auf 10-Zellen hat Vorrang vor Heavy auf 2-Zellen. Um die Reihenfolge umzukehren, ändern Sie die Zeile classMask. Von den beiden DTMH wird das nächstgelegene ausgewählt.
- Gear ist eine vollständig reduzierte Benutzerfunktion C#, kein separater Befehl UO. Die beiden Arrays in Gear (Leder, Dauben) bilden zwei erforderliche Gruppen. Das Hinzufügen einer Art zu Leder erweitert die Alternativen; erfordert nicht das Tragen von zwei Lederartikeln.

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
        var leather = Gear(0x13C4, 0x13C7);
        var staves = Gear(0x0DF0, 0x0E81);
        var chain = Gear(0x13BF, 0x13C0);
        var plate = Gear(0x1415, 0x1411);
        var bows = Gear(0x13B2, 0x0F50);
        UO.SetClassMask("DTMH", Gear(leather, staves), chain);
        UO.SetClassMask("охотник", bows);
        UO.SetClassMask("тяжёлый", plate);
        var notoriety = "5|6";
        var distance = 12;
        var body = -1;
        var maxZ = 8;
        dynamic nearest = true;
        var color = -1;
        var classMask = "DTMH|тяжёлый|охотник";
        dynamic aliveOnly = true;
        dynamic visibleOnly = true;
        var enemy = UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly);
        if (Truth(enemy == 0))
        {
            UO.Print("No matching enemy; no attack sent");
            return null;
        }

        UO.AddObject("selected_enemy", enemy);
        return null;
    }

    dynamic Gear(params dynamic[] values)
    {
        return values;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-attacknearest-4-nearfalse-zuerst-in-der-liste-nicht-am-weitesten-entfernt--direktes-skript"></a>
#### 4. near=false: zuerst in der Liste, nicht am weitesten entfernt – direktes Skript

**Parameter und Ablauf:**

- 10 ist der Radius, 4 ist die zulässige Differenz Z, sowohl -1 nach der Flag-Disable-Farbe als auch classMask. Die Reihenfolge der Kundenliste zwischen Weltaktualisierungen ist nicht garantiert. Für vorhersehbare Nähe verwenden Sie „true“.

```csharp
dynamic sortByDistance = false;
var target = UO.AttackNearest(5, 10, -1, 4, sortByDistance, -1, -1, true, true);
if (Truth(target == 0))
{
    return null;
}
UO.AddObject("current_enemy", target);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attacknearest-5-benutzergruppen-neu-anordnen--skriptfunktion"></a>
#### 5. Benutzergruppen neu anordnen – Skriptfunktion

**Parameter und Ablauf:**

- Lediglich die Reihenfolge der Beschriftungen ändert sich: Dem Client müssen keine neuen Bekleidungstabellen oder Namen hinzugefügt werden. Um zu verhindern, dass auf einen schweren Fehler zurückgegriffen wird, entfernen Sie ihn aus der Priorität.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var leather = Gear(0x13C4, 0x13C7);
    var staves = Gear(0x0DF0, 0x0E81);
    var chain = Gear(0x13BF, 0x13C0);
    var plate = Gear(0x1415, 0x1411);
    var bows = Gear(0x13B2, 0x0F50);
    UO.SetClassMask("DTMH", Gear(leather, staves), chain);
    UO.SetClassMask("охотник", bows);
    UO.SetClassMask("тяжёлый", plate);
    var priority = "охотник|DTMH|тяжёлый";
    var enemy = UO.AttackNearest(5, 12, -1, 8, true, -1, priority, true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("priority_enemy", enemy);
    }

    return null;
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-attacknearest-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety--uoattacknearestany"></a>
#### `UO.AttackNearest(notoriety)` — `UO.AttackNearest(Any)`

**Parameter:** `notoriety` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](DE-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](DE-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance--uoattacknearestanyany"></a>
#### `UO.AttackNearest(notoriety, distance)` — `UO.AttackNearest(Any,Any)`

**Parameter:** `notoriety` (Any), `distance` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](DE-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](DE-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body--uoattacknearestanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body)` — `UO.AttackNearest(Any,Any,Any)`

**Parameter:** `notoriety` (Any), `distance` (Any), `body` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](DE-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](DE-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz--uoattacknearestanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ)` — `UO.AttackNearest(Any,Any,Any,Any)`

**Parameter:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](DE-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](DE-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest--uoattacknearestanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest)` — `UO.AttackNearest(Any,Any,Any,Any,Any)`

**Parameter:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](DE-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](DE-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color--uoattacknearestanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any)`

**Parameter:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](DE-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](DE-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask--uoattacknearestanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](DE-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](DE-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask-aliveonly--uoattacknearestanyanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any), `aliveOnly` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](DE-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](DE-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<a name="entry-api-uo-attacknearest-uoattacknearestnotoriety-distance-body-maxz-nearest-color-classmask-aliveonly-visibleonly--uoattacknearestanyanyanyanyanyanyanyanyany"></a>
#### `UO.AttackNearest(notoriety, distance, body, maxZ, nearest, color, classMask, aliveOnly, visibleOnly)` — `UO.AttackNearest(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `notoriety` (Any), `distance` (Any), `body` (Any), `maxZ` (Any), `nearest` (Any), `color` (Any), `classMask` (Any), `aliveOnly` (Any), `visibleOnly` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [AttackNearest]`](DE-Runtime-Helpers-E#helper-e61359b64229721f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactAttackNearest`](DE-Runtime-Helpers-6#helper-6a29afe700d3139b): `CompactAttackNearest(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactAttackNearest(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-autobuy"></a>

<a name="entry-api-uo-autobuy-uo-autobuy"></a>
<a name="entry-api-uo-autobuy-uoautobuy"></a>
## UO.AutoBuy

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autobuy)

[Українська](UO-Topic-shops-vendors#uo-autobuy) · [English](EN-UO-Topic-shops-vendors#uo-autobuy) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuy) · [Français](FR-UO-Topic-shops-vendors#uo-autobuy) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuy) · [Español](ES-UO-Topic-shops-vendors#uo-autobuy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuy) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuy) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuy)

<a name="entry-api-uo-autobuy-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AutoBuy(object? itemType, object? itemColor, object? quantity);
```

<a name="entry-api-uo-autobuy-zweck"></a>
### Zweck

Erstellt, ersetzt oder entfernt eine Regel in der default-Liste dieser Ausführung. Eine neue Regel ist aktiv, eine deaktivierte Liste wird jedoch nicht automatisch aktiviert. Das grafische Profil bleibt unverändert.

<a name="entry-api-uo-autobuy-parameter"></a>
### Parameter

- `type` / `itemType` — Exakte Gegenstandsgrafik bzw. Typ 0…65535, keine Serial.
- `color` / `itemColor` — -1 oder 65535 bedeutet jede Farbe;0 bedeutet ungefärbt. Für exakte Farben 0…65534 verwenden.
- `quantity` — Positives Einheitenlimit pro Angebot, höchstens 65535. Null oder negative Werte entfernen die Regel, anders als Amount=0 im typisierten DTO. Kein gewünschter Rucksackbestand.

<a name="entry-api-uo-autobuy-rückgabewert"></a>
### Rückgabewert

`void`. Lesen fragt nur den Zustand ab. Setzen konfiguriert spätere passende Aktionen und bestätigt kein Serverergebnis.

<a name="entry-api-uo-autobuy-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-autobuy-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

Die Skriptautomatik arbeitet während der aktiven Ausführung; Abschluss oder Stop entfernt ihren Controller. Im Beispiel ist 5000 die Wartezeit in Millisekunden, während der Sie das gewünschte NPC-Angebot manuell öffnen. Eine Regel öffnet keinen Handel und bestätigt keinen Kauf.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuy-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
```

```csharp
UO.AutoBuy(0x0E21, -1, 10);
UO.Wait(5000);
UO.AutoBuy(0x0E21, -1, 0);
```

<a name="entry-api-uo-autobuy-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoBuy 0x0E21 -1 10
```

[Kauf und Verkauf: Regelbesitzer und Händlerangebote](DE-Shop-Lists)


<a name="entry-api-uo-autobuydelay"></a>

<a name="entry-api-uo-autobuydelay-uo-autobuydelay"></a>
<a name="entry-api-uo-autobuydelay-uoautobuydelay"></a>
## UO.AutoBuyDelay

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autobuydelay)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay)

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-signatures"></a>
<a name="entry-api-uo-autobuydelay-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.AutoBuyDelay();
void UO.AutoBuyDelay(int value);
```

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-purpose"></a>
<a name="entry-api-uo-autobuydelay-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Verzögerung automatischer Käufe.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-parameters"></a>
<a name="entry-api-uo-autobuydelay-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `int` | Verzögerung automatischer Käufe. Millisekunden. Der Wert wird auf 0…65535 begrenzt. |

Keine Parameter. → getter.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-returns"></a>
<a name="entry-api-uo-autobuydelay-rückgabewert"></a>
### Rückgabewert

`int` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `3`.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-ownership"></a>
<a name="entry-api-uo-autobuydelay-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-behavior"></a>
<a name="entry-api-uo-autobuydelay-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-examples"></a>
<a name="entry-api-uo-autobuydelay-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int current = UO.AutoBuyDelay();
UO.Print("AutoBuyDelay: " + current);
```

```csharp
UO.AutoBuyDelay(70000);
UO.Print("Effective buy delay: " + UO.GetAutoBuyDelay());
```

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-chat"></a>
<a name="entry-api-uo-autobuydelay-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoBuyDelay
,AutoBuyDelay 250
```

<a name="entry-api-uo-autobuydelay-uo-autobuydelay-related"></a>
<a name="entry-api-uo-autobuydelay-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)


<a name="entry-api-uo-autobuyenabled"></a>

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled"></a>
<a name="entry-api-uo-autobuyenabled-uoautobuyenabled"></a>
## UO.AutoBuyEnabled

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autobuyenabled)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled)

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-signatures"></a>
<a name="entry-api-uo-autobuyenabled-c-signaturen"></a>
### C#-Signaturen

```csharp
bool UO.AutoBuyEnabled();
void UO.AutoBuyEnabled(bool value);
```

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-purpose"></a>
<a name="entry-api-uo-autobuyenabled-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — automatisches Kaufen.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-parameters"></a>
<a name="entry-api-uo-autobuyenabled-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-returns"></a>
<a name="entry-api-uo-autobuyenabled-rückgabewert"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-ownership"></a>
<a name="entry-api-uo-autobuyenabled-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-behavior"></a>
<a name="entry-api-uo-autobuyenabled-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoBuy`.

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-examples"></a>
<a name="entry-api-uo-autobuyenabled-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.AutoBuyEnabled();
UO.Print("AutoBuyEnabled: " + current);
```

```csharp
UO.AutoBuyRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 } });
UO.AutoBuyEnabled(true);
UO.Print("Buy automation is active for this run.");
UO.Wait(5000);
```

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-chat"></a>
<a name="entry-api-uo-autobuyenabled-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoBuyEnabled
,AutoBuyEnabled true
```

<a name="entry-api-uo-autobuyenabled-uo-autobuyenabled-related"></a>
<a name="entry-api-uo-autobuyenabled-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [UO.AutoBuyLists](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)


<a name="entry-api-uo-autobuyex"></a>

<a name="entry-api-uo-autobuyex-uo-autobuyex"></a>
<a name="entry-api-uo-autobuyex-uoautobuyex"></a>
## UO.AutoBuyEx

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autobuyex)

[Українська](UO-Topic-shops-vendors#uo-autobuyex) · [English](EN-UO-Topic-shops-vendors#uo-autobuyex) · [Русский](RU-UO-Topic-shops-vendors#uo-autobuyex) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autobuyex) · [Français](FR-UO-Topic-shops-vendors#uo-autobuyex) · [Italiano](IT-UO-Topic-shops-vendors#uo-autobuyex) · [Español](ES-UO-Topic-shops-vendors#uo-autobuyex) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autobuyex) · [日本語](JA-UO-Topic-shops-vendors#uo-autobuyex) · [한국어](KO-UO-Topic-shops-vendors#uo-autobuyex)

<a name="entry-api-uo-autobuyex-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AutoBuyEx(object? itemType, object? itemColor, object? quantity, object? price, object? name);
```

<a name="entry-api-uo-autobuyex-zweck"></a>
### Zweck

Erstellt, ersetzt oder entfernt eine Regel in der default-Liste dieser Ausführung. Eine neue Regel ist aktiv, eine deaktivierte Liste wird jedoch nicht automatisch aktiviert. Das grafische Profil bleibt unverändert.

<a name="entry-api-uo-autobuyex-parameter"></a>
### Parameter

- `type` / `itemType` — Exakte Gegenstandsgrafik bzw. Typ 0…65535, keine Serial.
- `color` / `itemColor` — -1 oder 65535 bedeutet jede Farbe;0 bedeutet ungefärbt. Für exakte Farben 0…65534 verwenden.
- `quantity` — Positives Einheitenlimit pro Angebot, höchstens 65535. Null oder negative Werte entfernen die Regel, anders als Amount=0 im typisierten DTO. Kein gewünschter Rucksackbestand.
- `maxPrice` / `price` — Maximaler Stückpreis eines Händlerangebots; 0 ist unbegrenzt. Für Beute unbenutzt.
- `name` — Optionaler Namensteil ohne Beachtung der Großschreibung; leer erlaubt jeden Namen.

<a name="entry-api-uo-autobuyex-rückgabewert"></a>
### Rückgabewert

`void`. Lesen fragt nur den Zustand ab. Setzen konfiguriert spätere passende Aktionen und bestätigt kein Serverergebnis.

<a name="entry-api-uo-autobuyex-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-autobuyex-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

Die Skriptautomatik arbeitet während der aktiven Ausführung; Abschluss oder Stop entfernt ihren Controller. Im Beispiel ist 5000 die Wartezeit in Millisekunden, während der Sie das gewünschte NPC-Angebot manuell öffnen. Eine Regel öffnet keinen Handel und bestätigt keinen Kauf.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuyex-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
UO.AutoBuyEx(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
```

```csharp
UO.AutoBuyEx(0x0E21, 0, 5, 4, "bandage");
UO.Wait(5000);
UO.AutoBuyEx(0x0E21, 0, 0, 0, "");
```

<a name="entry-api-uo-autobuyex-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoBuyEx 0x0E21 -1 10 4 ""
```

[Kauf und Verkauf: Regelbesitzer und Händlerangebote](DE-Shop-Lists)


<a name="entry-api-uo-autobuylists"></a>

<a name="entry-api-uo-autobuylists-uo-autobuylists"></a>
<a name="entry-api-uo-autobuylists-uoautobuylists"></a>
## UO.AutoBuyLists

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autobuylists)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuylists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)

<a name="entry-api-uo-autobuylists-uo-autobuylists-signatures"></a>
<a name="entry-api-uo-autobuylists-c-signaturen"></a>
### C#-Signaturen

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoBuyLists();
void UO.AutoBuyLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="entry-api-uo-autobuylists-uo-autobuylists-purpose"></a>
<a name="entry-api-uo-autobuylists-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Listen mit Kaufregeln.

<a name="entry-api-uo-autobuylists-uo-autobuylists-parameters"></a>
<a name="entry-api-uo-autobuylists-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben. |

Keine Parameter. → getter.

<a name="entry-api-uo-autobuylists-uo-autobuylists-returns"></a>
<a name="entry-api-uo-autobuylists-rückgabewert"></a>
### Rückgabewert

`GameplayRuleList[]` — C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben.

Standardwert: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="entry-api-uo-autobuylists-uo-autobuylists-ownership"></a>
<a name="entry-api-uo-autobuylists-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuylists-uo-autobuylists-behavior"></a>
<a name="entry-api-uo-autobuylists-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

<a name="entry-api-uo-autobuylists-uo-autobuylists-fields"></a>
<a name="entry-api-uo-autobuylists-felder-eines-elements"></a>
### Felder eines Elements

| C# / JSON | Typ | Bedeutung |
| --- | --- | --- |
| `Id` / `id` | `string` | Listen-ID; anfangs default. |
| `Name` / `name` | `string` | Anzeigetext, kein Namensfilter. |
| `Enabled` / `enabled` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |


<a name="entry-api-uo-autobuylists-uo-autobuylists-examples"></a>
<a name="entry-api-uo-autobuylists-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
foreach (var list in UO.AutoBuyLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoBuyLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoBuyLists().Length);
```

<a name="entry-api-uo-autobuylists-uo-autobuylists-chat"></a>
<a name="entry-api-uo-autobuylists-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoBuyLists
,AutoBuyLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="entry-api-uo-autobuylists-uo-autobuylists-related"></a>
<a name="entry-api-uo-autobuylists-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autobuyrules"></a>

<a name="entry-api-uo-autobuyrules-uo-autobuyrules"></a>
<a name="entry-api-uo-autobuyrules-uoautobuyrules"></a>
## UO.AutoBuyRules

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autobuyrules)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-signatures"></a>
<a name="entry-api-uo-autobuyrules-c-signaturen"></a>
### C#-Signaturen

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoBuyRules();
void UO.AutoBuyRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-purpose"></a>
<a name="entry-api-uo-autobuyrules-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Kaufregeln.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-parameters"></a>
<a name="entry-api-uo-autobuyrules-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben. |

Keine Parameter. → getter.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-returns"></a>
<a name="entry-api-uo-autobuyrules-rückgabewert"></a>
### Rückgabewert

`GameplayItemRule[]` — C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben.

Standardwert: `[]`.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-ownership"></a>
<a name="entry-api-uo-autobuyrules-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-behavior"></a>
<a name="entry-api-uo-autobuyrules-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-fields"></a>
<a name="entry-api-uo-autobuyrules-felder-eines-elements"></a>
### Felder eines Elements

| C# / JSON | Typ | Bedeutung |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | Listen-ID; anfangs default. |
| `Name` / `name` | `string` | Anzeigetext, kein Namensfilter. |
| `Graphic` / `graphic` | `ushort` | Exakte Gegenstandsgrafik bzw. Typ 0…65535, keine Serial. |
| `Hue` / `hue` | `ushort` | Exakte Farbe 0…65535 bei AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true akzeptiert jede Farbe. |
| `Amount` / `amount` | `ushort` | 0 bedeutet den ganzen verfügbaren Stapel, sonst Mengenlimit. Beim Händler gilt es für alle passenden Zeilen dieser Regel in einem Angebot. |
| `MaxPrice` / `max_price` | `uint` | Maximaler Stückpreis eines Händlerangebots; 0 ist unbegrenzt. Für Beute unbenutzt. |
| `MatchName` / `match_name` | `string` | Optionaler Namensteil ohne Beachtung der Großschreibung; leer erlaubt jeden Namen. |
| `Enabled` / `enabled` | `bool` | Die Regel gilt nur bei true und wenn ihre Liste ebenfalls Enabled=true hat. |


<a name="entry-api-uo-autobuyrules-uo-autobuyrules-examples"></a>
<a name="entry-api-uo-autobuyrules-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoBuyRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoBuyRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10, MaxPrice = 4 }
});
UO.Print("Rules: " + UO.AutoBuyRules().Length);
```

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-chat"></a>
<a name="entry-api-uo-autobuyrules-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoBuyRules
,AutoBuyRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":4,"match_name":"","enabled":true}]'
```

<a name="entry-api-uo-autobuyrules-uo-autobuyrules-related"></a>
<a name="entry-api-uo-autobuyrules-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyLists](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuylists)


<a name="entry-api-uo-autoclosedoordelayms"></a>

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms"></a>
<a name="entry-api-uo-autoclosedoordelayms-uoautoclosedoordelayms"></a>
## UO.AutoCloseDoorDelayMs

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autoclosedoordelayms)

[Українська](UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [English](EN-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Русский](RU-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Français](FR-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [Español](ES-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [日本語](JA-UO-Topic-gameplay-settings#uo-autoclosedoordelayms) · [한국어](KO-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-signatures"></a>
<a name="entry-api-uo-autoclosedoordelayms-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.AutoCloseDoorDelayMs();
void UO.AutoCloseDoorDelayMs(int value);
```

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-purpose"></a>
<a name="entry-api-uo-autoclosedoordelayms-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Verzögerung beim Türschließen.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-parameters"></a>
<a name="entry-api-uo-autoclosedoordelayms-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `int` | Verzögerung beim Türschließen. Millisekunden. Der Wert wird auf 0…5000 begrenzt. |

Keine Parameter. → getter.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-returns"></a>
<a name="entry-api-uo-autoclosedoordelayms-rückgabewert"></a>
### Rückgabewert

`int` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `0`.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-ownership"></a>
<a name="entry-api-uo-autoclosedoordelayms-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-behavior"></a>
<a name="entry-api-uo-autoclosedoordelayms-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Der Controller merkt sich eine durchquerte Tür und die Einstellungen ihres Besitzers. Er schließt nur eine beobachtete offene Tür aus erreichbarer Position. Stop verwirft ausstehende Aktionen; die Verzögerung ändert keine Serverregeln.

`InjectionRuntimeState.AutoCloseDoorDelayMs → PendingAutoCloseDoor owner → PlayerMobile.TryCloseTrackedDoor`.

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-examples"></a>
<a name="entry-api-uo-autoclosedoordelayms-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int current = UO.AutoCloseDoorDelayMs();
UO.Print("AutoCloseDoorDelayMs: " + current);
```

```csharp
UO.AutoCloseDoorDelayMs(7000);
int applied = UO.AutoCloseDoorDelayMs();
UO.Print("Clamped delay: " + applied);
```

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-chat"></a>
<a name="entry-api-uo-autoclosedoordelayms-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoCloseDoorDelayMs
,AutoCloseDoorDelayMs 250
```

<a name="entry-api-uo-autoclosedoordelayms-uo-autoclosedoordelayms-related"></a>
<a name="entry-api-uo-autoclosedoordelayms-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoCloseDoors](DE-UO-Topic-gameplay-settings#uo-autoclosedoors)


<a name="entry-api-uo-autoclosedoors"></a>

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors"></a>
<a name="entry-api-uo-autoclosedoors-uoautoclosedoors"></a>
## UO.AutoCloseDoors

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autoclosedoors)

[Українська](UO-Topic-gameplay-settings#uo-autoclosedoors) · [English](EN-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Русский](RU-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Français](FR-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autoclosedoors) · [Español](ES-UO-Topic-gameplay-settings#uo-autoclosedoors) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autoclosedoors) · [日本語](JA-UO-Topic-gameplay-settings#uo-autoclosedoors) · [한국어](KO-UO-Topic-gameplay-settings#uo-autoclosedoors)

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-signatures"></a>
<a name="entry-api-uo-autoclosedoors-c-signaturen"></a>
### C#-Signaturen

```csharp
bool UO.AutoCloseDoors();
void UO.AutoCloseDoors(bool value);
```

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-purpose"></a>
<a name="entry-api-uo-autoclosedoors-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Türen hinter dem Spieler schließen.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-parameters"></a>
<a name="entry-api-uo-autoclosedoors-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-returns"></a>
<a name="entry-api-uo-autoclosedoors-rückgabewert"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-ownership"></a>
<a name="entry-api-uo-autoclosedoors-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-behavior"></a>
<a name="entry-api-uo-autoclosedoors-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Der Controller merkt sich eine durchquerte Tür und die Einstellungen ihres Besitzers. Er schließt nur eine beobachtete offene Tür aus erreichbarer Position. Stop verwirft ausstehende Aktionen; die Verzögerung ändert keine Serverregeln.

`PlayerMobile.TrackDoorForAutoClose / UpdateTrackedDoorMovement / TryCloseTrackedDoor`.

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-examples"></a>
<a name="entry-api-uo-autoclosedoors-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.AutoCloseDoors();
UO.Print("AutoCloseDoors: " + current);
```

```csharp
UO.AutoCloseDoors(true);
UO.AutoCloseDoorDelayMs(250);
UO.Print("Doors close behind this script after " + UO.AutoCloseDoorDelayMs() + " ms.");
```

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-chat"></a>
<a name="entry-api-uo-autoclosedoors-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoCloseDoors
,AutoCloseDoors true
```

<a name="entry-api-uo-autoclosedoors-uo-autoclosedoors-related"></a>
<a name="entry-api-uo-autoclosedoors-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoCloseDoorDelayMs](DE-UO-Topic-gameplay-settings#uo-autoclosedoordelayms)


<a name="entry-api-uo-autolootbagserial"></a>

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial"></a>
<a name="entry-api-uo-autolootbagserial-uoautolootbagserial"></a>
## UO.AutoLootBagSerial

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autolootbagserial)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootbagserial)

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-signatures"></a>
<a name="entry-api-uo-autolootbagserial-c-signaturen"></a>
### C#-Signaturen

```csharp
uint UO.AutoLootBagSerial();
void UO.AutoLootBagSerial(uint value);
```

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-purpose"></a>
<a name="entry-api-uo-autolootbagserial-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Zieltasche für Beute.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-parameters"></a>
<a name="entry-api-uo-autolootbagserial-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `uint` | Serial eines geladenen Behälters; `0` bezeichnet den aktuellen Rucksack. Ein unbekannter oder ungeeigneter Behälter wird durch Setzen nicht zugänglich. |

Keine Parameter. → getter.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-returns"></a>
<a name="entry-api-uo-autolootbagserial-rückgabewert"></a>
### Rückgabewert

`uint` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `0`.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-ownership"></a>
<a name="entry-api-uo-autolootbagserial-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-behavior"></a>
<a name="entry-api-uo-autolootbagserial-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Ein eigener Sitzungscontroller prüft bereits geladene Gegenstände und aktivierte Regeln. Er benötigt zugängliche Behälter/Leichen oder erlaubte Bodenbeute und einen geeigneten Rucksack. Lesen lädt keinen verborgenen Inhalt; der Server bestätigt das Verschieben. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`BackNewbieAutomationManager.ResolveLootBag → script pickup/drop request`.

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-examples"></a>
<a name="entry-api-uo-autolootbagserial-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
uint current = UO.AutoLootBagSerial();
UO.Print("AutoLootBagSerial: " + current);
```

```csharp
UO.AutoLootBagSerial(0u);
uint configuredBag = UO.AutoLootBagSerial();
UO.Print(configuredBag == 0 ? "Destination: current backpack" : "Bag: 0x" + configuredBag.ToString("X8"));
```

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-chat"></a>
<a name="entry-api-uo-autolootbagserial-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoLootBagSerial
,AutoLootBagSerial 0u
```

<a name="entry-api-uo-autolootbagserial-uo-autolootbagserial-related"></a>
<a name="entry-api-uo-autolootbagserial-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoLootEnabled](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootdelay"></a>

<a name="entry-api-uo-autolootdelay-uo-autolootdelay"></a>
<a name="entry-api-uo-autolootdelay-uoautolootdelay"></a>
## UO.AutoLootDelay

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autolootdelay)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay)

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-signatures"></a>
<a name="entry-api-uo-autolootdelay-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.AutoLootDelay();
void UO.AutoLootDelay(int value);
```

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-purpose"></a>
<a name="entry-api-uo-autolootdelay-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Verzögerung beim Beutesammeln.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-parameters"></a>
<a name="entry-api-uo-autolootdelay-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `int` | Verzögerung beim Beutesammeln. Millisekunden. Der Wert wird auf 0…10000 begrenzt. |

Keine Parameter. → getter.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-returns"></a>
<a name="entry-api-uo-autolootdelay-rückgabewert"></a>
### Rückgabewert

`int` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `600`.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-ownership"></a>
<a name="entry-api-uo-autolootdelay-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-behavior"></a>
<a name="entry-api-uo-autolootdelay-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Ein eigener Sitzungscontroller prüft bereits geladene Gegenstände und aktivierte Regeln. Er benötigt zugängliche Behälter/Leichen oder erlaubte Bodenbeute und einen geeigneten Rucksack. Lesen lädt keinen verborgenen Inhalt; der Server bestätigt das Verschieben. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-examples"></a>
<a name="entry-api-uo-autolootdelay-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int current = UO.AutoLootDelay();
UO.Print("AutoLootDelay: " + current);
```

```csharp
UO.AutoLootDelay(750);
UO.Print("Applied: " + UO.AutoLootDelay());
```

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-chat"></a>
<a name="entry-api-uo-autolootdelay-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoLootDelay
,AutoLootDelay 750
```

<a name="entry-api-uo-autolootdelay-uo-autolootdelay-related"></a>
<a name="entry-api-uo-autolootdelay-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoLootEnabled](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootRules](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)


<a name="entry-api-uo-autolootenabled"></a>

<a name="entry-api-uo-autolootenabled-uo-autolootenabled"></a>
<a name="entry-api-uo-autolootenabled-uoautolootenabled"></a>
## UO.AutoLootEnabled

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autolootenabled)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled)

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-signatures"></a>
<a name="entry-api-uo-autolootenabled-c-signaturen"></a>
### C#-Signaturen

```csharp
bool UO.AutoLootEnabled();
void UO.AutoLootEnabled(bool value);
```

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-purpose"></a>
<a name="entry-api-uo-autolootenabled-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — automatisches Beutesammeln.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-parameters"></a>
<a name="entry-api-uo-autolootenabled-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-returns"></a>
<a name="entry-api-uo-autolootenabled-rückgabewert"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-ownership"></a>
<a name="entry-api-uo-autolootenabled-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-behavior"></a>
<a name="entry-api-uo-autolootenabled-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Ein eigener Sitzungscontroller prüft bereits geladene Gegenstände und aktivierte Regeln. Er benötigt zugängliche Behälter/Leichen oder erlaubte Bodenbeute und einen geeigneten Rucksack. Lesen lädt keinen verborgenen Inhalt; der Server bestätigt das Verschieben. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.Update`.

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-examples"></a>
<a name="entry-api-uo-autolootenabled-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.AutoLootEnabled();
UO.Print("AutoLootEnabled: " + current);
```

```csharp
UO.AutoLootRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 } });
UO.AutoLootEnabled(true);
UO.Print("Loot automation is active for this run.");
UO.Wait(5000);
```

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-chat"></a>
<a name="entry-api-uo-autolootenabled-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoLootEnabled
,AutoLootEnabled true
```

<a name="entry-api-uo-autolootenabled-uo-autolootenabled-related"></a>
<a name="entry-api-uo-autolootenabled-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoLootDelay](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [UO.AutoLootLists](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)


<a name="entry-api-uo-autolootfromground"></a>

<a name="entry-api-uo-autolootfromground-uo-autolootfromground"></a>
<a name="entry-api-uo-autolootfromground-uoautolootfromground"></a>
## UO.AutoLootFromGround

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autolootfromground)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootfromground)

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-signatures"></a>
<a name="entry-api-uo-autolootfromground-c-signaturen"></a>
### C#-Signaturen

```csharp
bool UO.AutoLootFromGround();
void UO.AutoLootFromGround(bool value);
```

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-purpose"></a>
<a name="entry-api-uo-autolootfromground-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Beute vom Boden aufnehmen.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-parameters"></a>
<a name="entry-api-uo-autolootfromground-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-returns"></a>
<a name="entry-api-uo-autolootfromground-rückgabewert"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-ownership"></a>
<a name="entry-api-uo-autolootfromground-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-behavior"></a>
<a name="entry-api-uo-autolootfromground-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Ein eigener Sitzungscontroller prüft bereits geladene Gegenstände und aktivierte Regeln. Er benötigt zugängliche Behälter/Leichen oder erlaubte Bodenbeute und einen geeigneten Rucksack. Lesen lädt keinen verborgenen Inhalt; der Server bestätigt das Verschieben. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-examples"></a>
<a name="entry-api-uo-autolootfromground-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.AutoLootFromGround();
UO.Print("AutoLootFromGround: " + current);
```

```csharp
UO.AutoLootFromGround(true);
UO.AutoLootRange(2);
UO.Print("Ground sources: " + UO.AutoLootFromGround());
```

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-chat"></a>
<a name="entry-api-uo-autolootfromground-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoLootFromGround
,AutoLootFromGround true
```

<a name="entry-api-uo-autolootfromground-uo-autolootfromground-related"></a>
<a name="entry-api-uo-autolootfromground-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoLootEnabled](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootlists"></a>

<a name="entry-api-uo-autolootlists-uo-autolootlists"></a>
<a name="entry-api-uo-autolootlists-uoautolootlists"></a>
## UO.AutoLootLists

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autolootlists)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootlists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)

<a name="entry-api-uo-autolootlists-uo-autolootlists-signatures"></a>
<a name="entry-api-uo-autolootlists-c-signaturen"></a>
### C#-Signaturen

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoLootLists();
void UO.AutoLootLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="entry-api-uo-autolootlists-uo-autolootlists-purpose"></a>
<a name="entry-api-uo-autolootlists-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Listen mit Beuteregeln.

<a name="entry-api-uo-autolootlists-uo-autolootlists-parameters"></a>
<a name="entry-api-uo-autolootlists-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben. |

Keine Parameter. → getter.

<a name="entry-api-uo-autolootlists-uo-autolootlists-returns"></a>
<a name="entry-api-uo-autolootlists-rückgabewert"></a>
### Rückgabewert

`GameplayRuleList[]` — C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben.

Standardwert: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="entry-api-uo-autolootlists-uo-autolootlists-ownership"></a>
<a name="entry-api-uo-autolootlists-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootlists-uo-autolootlists-behavior"></a>
<a name="entry-api-uo-autolootlists-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Ein eigener Sitzungscontroller prüft bereits geladene Gegenstände und aktivierte Regeln. Er benötigt zugängliche Behälter/Leichen oder erlaubte Bodenbeute und einen geeigneten Rucksack. Lesen lädt keinen verborgenen Inhalt; der Server bestätigt das Verschieben. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

<a name="entry-api-uo-autolootlists-uo-autolootlists-fields"></a>
<a name="entry-api-uo-autolootlists-felder-eines-elements"></a>
### Felder eines Elements

| C# / JSON | Typ | Bedeutung |
| --- | --- | --- |
| `Id` / `id` | `string` | Listen-ID; anfangs default. |
| `Name` / `name` | `string` | Anzeigetext, kein Namensfilter. |
| `Enabled` / `enabled` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |


<a name="entry-api-uo-autolootlists-uo-autolootlists-examples"></a>
<a name="entry-api-uo-autolootlists-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
foreach (var list in UO.AutoLootLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoLootLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoLootLists().Length);
```

<a name="entry-api-uo-autolootlists-uo-autolootlists-chat"></a>
<a name="entry-api-uo-autolootlists-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoLootLists
,AutoLootLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="entry-api-uo-autolootlists-uo-autolootlists-related"></a>
<a name="entry-api-uo-autolootlists-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoLootEnabled](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootrange"></a>

<a name="entry-api-uo-autolootrange-uo-autolootrange"></a>
<a name="entry-api-uo-autolootrange-uoautolootrange"></a>
## UO.AutoLootRange

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autolootrange)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrange) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrange)

<a name="entry-api-uo-autolootrange-uo-autolootrange-signatures"></a>
<a name="entry-api-uo-autolootrange-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.AutoLootRange();
void UO.AutoLootRange(int value);
```

<a name="entry-api-uo-autolootrange-uo-autolootrange-purpose"></a>
<a name="entry-api-uo-autolootrange-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Suchradius für Beute.

<a name="entry-api-uo-autolootrange-uo-autolootrange-parameters"></a>
<a name="entry-api-uo-autolootrange-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `int` | Suchradius für Beute. Weltkacheln. Der Wert wird auf 0…30 begrenzt. |

Keine Parameter. → getter.

<a name="entry-api-uo-autolootrange-uo-autolootrange-returns"></a>
<a name="entry-api-uo-autolootrange-rückgabewert"></a>
### Rückgabewert

`int` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `2`.

<a name="entry-api-uo-autolootrange-uo-autolootrange-ownership"></a>
<a name="entry-api-uo-autolootrange-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootrange-uo-autolootrange-behavior"></a>
<a name="entry-api-uo-autolootrange-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Ein eigener Sitzungscontroller prüft bereits geladene Gegenstände und aktivierte Regeln. Er benötigt zugängliche Behälter/Leichen oder erlaubte Bodenbeute und einen geeigneten Rucksack. Lesen lädt keinen verborgenen Inhalt; der Server bestätigt das Verschieben. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`BackNewbieAutomationManager.IsLootSourceAllowed`.

<a name="entry-api-uo-autolootrange-uo-autolootrange-examples"></a>
<a name="entry-api-uo-autolootrange-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int current = UO.AutoLootRange();
UO.Print("AutoLootRange: " + current);
```

```csharp
UO.AutoLootRange(3);
UO.Print("Applied: " + UO.AutoLootRange());
```

<a name="entry-api-uo-autolootrange-uo-autolootrange-chat"></a>
<a name="entry-api-uo-autolootrange-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoLootRange
,AutoLootRange 3
```

<a name="entry-api-uo-autolootrange-uo-autolootrange-related"></a>
<a name="entry-api-uo-autolootrange-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoLootEnabled](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootRules](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)


<a name="entry-api-uo-autolootrules"></a>

<a name="entry-api-uo-autolootrules-uo-autolootrules"></a>
<a name="entry-api-uo-autolootrules-uoautolootrules"></a>
## UO.AutoLootRules

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autolootrules)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autolootrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autolootrules)

<a name="entry-api-uo-autolootrules-uo-autolootrules-signatures"></a>
<a name="entry-api-uo-autolootrules-c-signaturen"></a>
### C#-Signaturen

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoLootRules();
void UO.AutoLootRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="entry-api-uo-autolootrules-uo-autolootrules-purpose"></a>
<a name="entry-api-uo-autolootrules-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Beuteregeln.

<a name="entry-api-uo-autolootrules-uo-autolootrules-parameters"></a>
<a name="entry-api-uo-autolootrules-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben. |

Keine Parameter. → getter.

<a name="entry-api-uo-autolootrules-uo-autolootrules-returns"></a>
<a name="entry-api-uo-autolootrules-rückgabewert"></a>
### Rückgabewert

`GameplayItemRule[]` — C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben.

Standardwert: `[]`.

<a name="entry-api-uo-autolootrules-uo-autolootrules-ownership"></a>
<a name="entry-api-uo-autolootrules-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autolootrules-uo-autolootrules-behavior"></a>
<a name="entry-api-uo-autolootrules-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Ein eigener Sitzungscontroller prüft bereits geladene Gegenstände und aktivierte Regeln. Er benötigt zugängliche Behälter/Leichen oder erlaubte Bodenbeute und einen geeigneten Rucksack. Lesen lädt keinen verborgenen Inhalt; der Server bestätigt das Verschieben. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

<a name="entry-api-uo-autolootrules-uo-autolootrules-fields"></a>
<a name="entry-api-uo-autolootrules-felder-eines-elements"></a>
### Felder eines Elements

| C# / JSON | Typ | Bedeutung |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | Listen-ID; anfangs default. |
| `Name` / `name` | `string` | Anzeigetext, kein Namensfilter. |
| `Graphic` / `graphic` | `ushort` | Exakte Gegenstandsgrafik bzw. Typ 0…65535, keine Serial. |
| `Hue` / `hue` | `ushort` | Exakte Farbe 0…65535 bei AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true akzeptiert jede Farbe. |
| `Amount` / `amount` | `ushort` | 0 bedeutet den ganzen verfügbaren Stapel, sonst Mengenlimit. Beim Händler gilt es für alle passenden Zeilen dieser Regel in einem Angebot. |
| `MaxPrice` / `max_price` | `uint` | Maximaler Stückpreis eines Händlerangebots; 0 ist unbegrenzt. Für Beute unbenutzt. |
| `MatchName` / `match_name` | `string` | Optionaler Namensteil ohne Beachtung der Großschreibung; leer erlaubt jeden Namen. |
| `Enabled` / `enabled` | `bool` | Die Regel gilt nur bei true und wenn ihre Liste ebenfalls Enabled=true hat. |


<a name="entry-api-uo-autolootrules-uo-autolootrules-examples"></a>
<a name="entry-api-uo-autolootrules-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoLootRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoLootRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Gold", Graphic = 0x0EED, AnyHue = true, Amount = 0 }
});
UO.Print("Rules: " + UO.AutoLootRules().Length);
```

<a name="entry-api-uo-autolootrules-uo-autolootrules-chat"></a>
<a name="entry-api-uo-autolootrules-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoLootRules
,AutoLootRules '[{"list_id":"default","name":"Gold","graphic":3821,"hue":0,"any_hue":true,"amount":0,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="entry-api-uo-autolootrules-uo-autolootrules-related"></a>
<a name="entry-api-uo-autolootrules-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoLootEnabled](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootenabled) · [UO.AutoLootDelay](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootdelay) · [UO.AutoLootLists](DE-UO-Topic-gameplay-settings-Part-2#uo-autolootlists)


<a name="entry-api-uo-automenu"></a>

[Українська](UO-Commands-02#entry-api-uo-automenu) · [Русский](RU-UO-Commands-02#entry-api-uo-automenu) · [English](EN-UO-Commands-02#entry-api-uo-automenu) · [Deutsch](DE-UO-Commands-02#entry-api-uo-automenu) · [Français](FR-UO-Commands-02#entry-api-uo-automenu) · [Italiano](IT-UO-Commands-02#entry-api-uo-automenu) · [Español](ES-UO-Commands-02#entry-api-uo-automenu) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-automenu) · [日本語](JA-UO-Commands-02#entry-api-uo-automenu) · [한국어](KO-UO-Commands-02#entry-api-uo-automenu)

<a name="entry-api-uo-automenu-uoautomenu"></a>
## UO.AutoMenu

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-automenu-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AutoMenu(object? prompt, object? choice);
```

Bei der Aktualisierung sucht der Client ein offenes Menü mit `prompt` im Titel und einen Eintrag mit `choice`, ohne Beachtung der Großschreibung. Die Regel kann erneut antworten, solange ihr Besitzer aktiv ist oder bis sie ausdrücklich aufgehoben wird.

<a name="entry-api-uo-automenu-parameter"></a>
### Parameter

- `prompt` – Teilzeichenfolge des Servermenütitels.
- `choice` – Teilzeichenfolge der Menüpunktsignatur.

<a name="entry-api-uo-automenu-rückgabewert"></a>
### Rückgabewert

`void`. Der Aufruf registriert nur einen Hook und meldet nicht, ob das Menü gefunden wurde oder ob der Eintrag erfolgreich ausgewählt wurde.

<a name="entry-api-uo-automenu-verhalten"></a>
### Verhalten

- Bei der Aktualisierung sucht der Client ein offenes Menü mit `prompt` im Titel und einen Eintrag mit `choice`, ohne Beachtung der Großschreibung. Die Regel kann erneut antworten, solange ihr Besitzer aktiv ist oder bis sie ausdrücklich aufgehoben wird.


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-automenu-lebensdauer-automatischer-menüantworten"></a>
### Lebensdauer automatischer Menüantworten

Eine Skriptregel gehört zum aktuellen Skriptlauf und zum aktuellen Aufruf einer benannten Hintergrundprozedur. Stop, reguläres Ende oder eine unbehandelte Ausnahme des Besitzers deaktivieren dessen Regeln automatisch.

`UO.WaitMenu` verbraucht jede Regel nach erfolgreicher Auswahl. `UO.AutoMenu` und `UO.VendorMenu` mit zwei Argumenten können nur antworten, solange ihr Besitzer aktiv ist. „Dauerhaft“ bedeutet innerhalb dieser Lebensdauer wiederholbar.

Das Beenden einer Hintergrundprozedur erhält die Regeln der Hauptprozedur, anderer Skripte und manuelle Konsoleneinstellungen. `UO.CancelMenu()` löscht weiterhin ausdrücklich alle automatischen Antworten dieses Clients; verwenden Sie es nicht in `finally` zur Besitzerbereinigung.

`UO.MenuHookPresent()` entfernt abgelaufene Registrierungen und liefert `1`, wenn der Client eine aktive Regel eines beliebigen Besitzers besitzt, sonst `0`.

In Beispielen mit Registrierung hält `UO.Wait(10000)` den Besitzer während einer Wartezeit von 10 Sekunden aktiv. Dies öffnet kein Menü: Öffnen Sie in dieser Zeit das passende Spielobjekt. Nicht verwendete Regeln verfallen beim Ende ihres Besitzers.

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-automenu-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-automenu-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AutoMenu");
UO.AutoMenu("Choose material", "Copper");
// Den Besitzer während des Wartens auf das Menü aktiv halten.
UO.Wait(10000);
```

<a name="entry-api-uo-automenu-1-warten-sie-auf-ein-menü-mit-dem-titel-material-auswählen-und-wählen-sie-den-eintrag-mit-dem-text-kupfer-aus---direktes-drehbuch"></a>
#### 1. Warten Sie auf ein Menü mit dem Titel „Material auswählen“ und wählen Sie den Eintrag mit dem Text „Kupfer“ aus. - direktes Drehbuch

**Parameter und Ablauf:**

- Warten Sie auf ein Menü mit dem Titel „Material auswählen“ und wählen Sie den Eintrag mit dem Text „Kupfer“ aus.

```csharp
UO.AutoMenu("Choose material", "Copper");
// Den Besitzer während des Wartens auf das Menü aktiv halten.
UO.Wait(10000);
```

<a name="entry-api-uo-automenu-2-teilzeichenfolgen-werden-ohne-berücksichtigung-der-groß--und-kleinschreibung-verglichen-hook-wirkt-sich-auch-auf-nachfolgende-übereinstimmende-menüs-aus---skriptfunktion"></a>
#### 2. Teilzeichenfolgen werden ohne Berücksichtigung der Groß- und Kleinschreibung verglichen. Hook wirkt sich auch auf nachfolgende übereinstimmende Menüs aus. - Skriptfunktion

**Parameter und Ablauf:**

- Teilzeichenfolgen werden ohne Berücksichtigung der Groß- und Kleinschreibung verglichen. Hook wirkt sich auch auf nachfolgende übereinstimmende Menüs aus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    // Den Besitzer während des Wartens auf das Menü aktiv halten.
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-automenu-3-die-regel-gehört-zu-diesem-lauf--szenarioklasse"></a>
#### 3. Die Regel gehört zu diesem Lauf — Szenarioklasse

**Parameter und Ablauf:**

- Diese Regel verfällt automatisch beim Ende ihres Besitzers; die Regeln anderer Besitzer bleiben aktiv.
- Bevor das Menü angezeigt wird, können weitere Skriptaktionen ausgeführt werden.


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
        UO.AutoMenu("Choose material", "Iron");
        // Den Besitzer während des Wartens auf das Menü aktiv halten.
        UO.Wait(10000);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-automenu-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-automenu-uoautomenuprompt-choice--uoautomenuanyany"></a>
#### `UO.AutoMenu(prompt, choice)` — `UO.AutoMenu(Any,Any)`

**Parameter:** `prompt` (Any), `choice` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-B#helper-b5a1aaeac4db1917).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddMenuHook`](DE-Runtime-Helpers-6#helper-62800ff204dc86e1): `bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "automenu":

                    if (arguments.Length >= 2) bridge.AddMenuHook(arguments[0].ToString(), arguments[1].ToString(), true);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-autonavigatearoundobstacles"></a>

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-uoautonavigatearoundobstacles"></a>
## UO.AutoNavigateAroundObstacles

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autonavigatearoundobstacles)

[Українська](UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [English](EN-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Русский](RU-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Deutsch](DE-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Français](FR-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Italiano](IT-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [Español](ES-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [日本語](JA-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles) · [한국어](KO-UO-Topic-gameplay-settings#uo-autonavigatearoundobstacles)

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-signatures"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-c-signaturen"></a>
### C#-Signaturen

```csharp
bool UO.AutoNavigateAroundObstacles();
void UO.AutoNavigateAroundObstacles(bool value);
```

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-purpose"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Hindernisse bei Step-Befehlen umgehen.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-parameters"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-returns"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-rückgabewert"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-ownership"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-behavior"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Step-Befehle verwenden den lokalen begrenzten Umgehungsplaner. Die Suche arbeitet in kleinen Abschnitten; Budget 0 deaktiviert Umwege. Auch bei Vorausschau 0 wird die nächste Kachel geprüft. MoveTo-Routen besitzen eigene explizite Parameter.

`ClassicUOInjectionApiBridge.SelectScriptStep → BackNewbieObstaclePlanner.BeginAhead / Advance`.

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-examples"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.AutoNavigateAroundObstacles();
UO.Print("AutoNavigateAroundObstacles: " + current);
```

```csharp
UO.AutoNavigateAroundObstacles(true);
UO.ObstacleScanDistance(3);
UO.ObstacleLookAhead(4);
UO.Print("Step result: " + UO.Step(0, false));
```

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-chat"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoNavigateAroundObstacles
,AutoNavigateAroundObstacles true
```

<a name="entry-api-uo-autonavigatearoundobstacles-uo-autonavigatearoundobstacles-related"></a>
<a name="entry-api-uo-autonavigatearoundobstacles-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.ObstacleScanDistance](DE-UO-Topic-gameplay-settings#uo-obstaclescandistance) · [UO.ObstacleLookAhead](DE-UO-Topic-gameplay-settings#uo-obstaclelookahead)


<a name="entry-api-uo-autosell"></a>

<a name="entry-api-uo-autosell-uo-autosell"></a>
<a name="entry-api-uo-autosell-uoautosell"></a>
## UO.AutoSell

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autosell)

[Українська](UO-Topic-shops-vendors#uo-autosell) · [English](EN-UO-Topic-shops-vendors#uo-autosell) · [Русский](RU-UO-Topic-shops-vendors#uo-autosell) · [Deutsch](DE-UO-Topic-shops-vendors#uo-autosell) · [Français](FR-UO-Topic-shops-vendors#uo-autosell) · [Italiano](IT-UO-Topic-shops-vendors#uo-autosell) · [Español](ES-UO-Topic-shops-vendors#uo-autosell) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-autosell) · [日本語](JA-UO-Topic-shops-vendors#uo-autosell) · [한국어](KO-UO-Topic-shops-vendors#uo-autosell)

<a name="entry-api-uo-autosell-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AutoSell(object? itemType, object? itemColor, object? quantity);
```

<a name="entry-api-uo-autosell-zweck"></a>
### Zweck

Erstellt, ersetzt oder entfernt eine Regel in der default-Liste dieser Ausführung. Eine neue Regel ist aktiv, eine deaktivierte Liste wird jedoch nicht automatisch aktiviert. Das grafische Profil bleibt unverändert.

<a name="entry-api-uo-autosell-parameter"></a>
### Parameter

- `type` / `itemType` — Exakte Gegenstandsgrafik bzw. Typ 0…65535, keine Serial.
- `color` / `itemColor` — -1 oder 65535 bedeutet jede Farbe;0 bedeutet ungefärbt. Für exakte Farben 0…65534 verwenden.
- `quantity` — Positives Einheitenlimit pro Angebot, höchstens 65535. Null oder negative Werte entfernen die Regel, anders als Amount=0 im typisierten DTO. Kein gewünschter Rucksackbestand.

<a name="entry-api-uo-autosell-rückgabewert"></a>
### Rückgabewert

`void`. Lesen fragt nur den Zustand ab. Setzen konfiguriert spätere passende Aktionen und bestätigt kein Serverergebnis.

<a name="entry-api-uo-autosell-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-autosell-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

Die Skriptautomatik arbeitet während der aktiven Ausführung; Abschluss oder Stop entfernt ihren Controller. Im Beispiel ist 5000 die Wartezeit in Millisekunden, während der Sie das gewünschte NPC-Angebot manuell öffnen. Eine Regel öffnet keinen Handel und bestätigt keinen Kauf.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autosell-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
```

```csharp
UO.AutoSell(0x0F51, -1, 3);
UO.Wait(5000);
UO.AutoSell(0x0F51, -1, 0);
```

<a name="entry-api-uo-autosell-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoSell 0x0F51 -1 3
```

[Kauf und Verkauf: Regelbesitzer und Händlerangebote](DE-Shop-Lists)


<a name="entry-api-uo-autoselldelay"></a>

<a name="entry-api-uo-autoselldelay-uo-autoselldelay"></a>
<a name="entry-api-uo-autoselldelay-uoautoselldelay"></a>
## UO.AutoSellDelay

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autoselldelay)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselldelay)

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-signatures"></a>
<a name="entry-api-uo-autoselldelay-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.AutoSellDelay();
void UO.AutoSellDelay(int value);
```

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-purpose"></a>
<a name="entry-api-uo-autoselldelay-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Verzögerung automatischer Verkäufe.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-parameters"></a>
<a name="entry-api-uo-autoselldelay-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `int` | Verzögerung automatischer Verkäufe. Millisekunden. Der Wert wird auf 0…65535 begrenzt. |

Keine Parameter. → getter.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-returns"></a>
<a name="entry-api-uo-autoselldelay-rückgabewert"></a>
### Rückgabewert

`int` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `3`.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-ownership"></a>
<a name="entry-api-uo-autoselldelay-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-behavior"></a>
<a name="entry-api-uo-autoselldelay-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`BackNewbieAutomationManager → per-owner next-operation deadline`.

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-examples"></a>
<a name="entry-api-uo-autoselldelay-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int current = UO.AutoSellDelay();
UO.Print("AutoSellDelay: " + current);
```

```csharp
UO.AutoSellDelay(0);
UO.Print("No additional sell delay: " + UO.GetAutoSellDelay());
```

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-chat"></a>
<a name="entry-api-uo-autoselldelay-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoSellDelay
,AutoSellDelay 250
```

<a name="entry-api-uo-autoselldelay-uo-autoselldelay-related"></a>
<a name="entry-api-uo-autoselldelay-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autosellenabled"></a>

<a name="entry-api-uo-autosellenabled-uo-autosellenabled"></a>
<a name="entry-api-uo-autosellenabled-uoautosellenabled"></a>
## UO.AutoSellEnabled

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autosellenabled)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellenabled)

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-signatures"></a>
<a name="entry-api-uo-autosellenabled-c-signaturen"></a>
### C#-Signaturen

```csharp
bool UO.AutoSellEnabled();
void UO.AutoSellEnabled(bool value);
```

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-purpose"></a>
<a name="entry-api-uo-autosellenabled-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — automatisches Verkaufen.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-parameters"></a>
<a name="entry-api-uo-autosellenabled-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |

Keine Parameter. → getter.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-returns"></a>
<a name="entry-api-uo-autosellenabled-rückgabewert"></a>
### Rückgabewert

`bool` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `false`.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-ownership"></a>
<a name="entry-api-uo-autosellenabled-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-behavior"></a>
<a name="entry-api-uo-autosellenabled-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`BadNewbieGameplayContexts → BackNewbieAutomationManager.TryAutoSell`.

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-examples"></a>
<a name="entry-api-uo-autosellenabled-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
bool current = UO.AutoSellEnabled();
UO.Print("AutoSellEnabled: " + current);
```

```csharp
UO.AutoSellRules(new[] { new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 } });
UO.AutoSellEnabled(true);
UO.Print("Sell automation is active for this run.");
UO.Wait(5000);
```

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-chat"></a>
<a name="entry-api-uo-autosellenabled-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoSellEnabled
,AutoSellEnabled true
```

<a name="entry-api-uo-autosellenabled-uo-autosellenabled-related"></a>
<a name="entry-api-uo-autosellenabled-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autoselllists"></a>

<a name="entry-api-uo-autoselllists-uo-autoselllists"></a>
<a name="entry-api-uo-autoselllists-uoautoselllists"></a>
## UO.AutoSellLists

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autoselllists)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autoselllists) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autoselllists)

<a name="entry-api-uo-autoselllists-uo-autoselllists-signatures"></a>
<a name="entry-api-uo-autoselllists-c-signaturen"></a>
### C#-Signaturen

```csharp
ClassicUO.CSharp.GameplayRuleList[] UO.AutoSellLists();
void UO.AutoSellLists(ClassicUO.CSharp.GameplayRuleList[] value);
```

<a name="entry-api-uo-autoselllists-uo-autoselllists-purpose"></a>
<a name="entry-api-uo-autoselllists-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Listen mit Verkaufsregeln.

<a name="entry-api-uo-autoselllists-uo-autoselllists-parameters"></a>
<a name="entry-api-uo-autoselllists-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `GameplayRuleList[]` | C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben. |

Keine Parameter. → getter.

<a name="entry-api-uo-autoselllists-uo-autoselllists-returns"></a>
<a name="entry-api-uo-autoselllists-rückgabewert"></a>
### Rückgabewert

`GameplayRuleList[]` — C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben.

Standardwert: `[{"Id":"default","Name":"Default","Enabled":true}]`.

<a name="entry-api-uo-autoselllists-uo-autoselllists-ownership"></a>
<a name="entry-api-uo-autoselllists-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autoselllists-uo-autoselllists-behavior"></a>
<a name="entry-api-uo-autoselllists-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`typed C# DTO[] ↔ JSON native value → BackNewbieRuleLists.IsEnabled`.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

<a name="entry-api-uo-autoselllists-uo-autoselllists-fields"></a>
<a name="entry-api-uo-autoselllists-felder-eines-elements"></a>
### Felder eines Elements

| C# / JSON | Typ | Bedeutung |
| --- | --- | --- |
| `Id` / `id` | `string` | Listen-ID; anfangs default. |
| `Name` / `name` | `string` | Anzeigetext, kein Namensfilter. |
| `Enabled` / `enabled` | `bool` | `true` aktiviert die genannte Richtlinie; `false` deaktiviert sie. |


<a name="entry-api-uo-autoselllists-uo-autoselllists-examples"></a>
<a name="entry-api-uo-autoselllists-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
foreach (var list in UO.AutoSellLists())
    UO.Print(list.Id + ": " + list.Name + " enabled=" + list.Enabled);
```

```csharp
UO.AutoSellLists(new[]
{
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "default", Name = "Default", Enabled = true },
    new global::ClassicUO.CSharp.GameplayRuleList { Id = "supplies", Name = "Supplies", Enabled = false }
});
UO.Print("Lists: " + UO.AutoSellLists().Length);
```

<a name="entry-api-uo-autoselllists-uo-autoselllists-chat"></a>
<a name="entry-api-uo-autoselllists-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoSellLists
,AutoSellLists '[{"id":"default","name":"Default","enabled":true}]'
```

<a name="entry-api-uo-autoselllists-uo-autoselllists-related"></a>
<a name="entry-api-uo-autoselllists-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autosellrules"></a>

<a name="entry-api-uo-autosellrules-uo-autosellrules"></a>
<a name="entry-api-uo-autosellrules-uoautosellrules"></a>
## UO.AutoSellRules

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autosellrules)

[Українська](UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [English](EN-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Русский](RU-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Français](FR-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Italiano](IT-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [Español](ES-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [日本語](JA-UO-Topic-gameplay-settings-Part-2#uo-autosellrules) · [한국어](KO-UO-Topic-gameplay-settings-Part-2#uo-autosellrules)

<a name="entry-api-uo-autosellrules-uo-autosellrules-signatures"></a>
<a name="entry-api-uo-autosellrules-c-signaturen"></a>
### C#-Signaturen

```csharp
ClassicUO.CSharp.GameplayItemRule[] UO.AutoSellRules();
void UO.AutoSellRules(ClassicUO.CSharp.GameplayItemRule[] value);
```

<a name="entry-api-uo-autosellrules-uo-autosellrules-purpose"></a>
<a name="entry-api-uo-autosellrules-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Verkaufsregeln.

<a name="entry-api-uo-autosellrules-uo-autosellrules-parameters"></a>
<a name="entry-api-uo-autosellrules-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `value` | `GameplayItemRule[]` | C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben. |

Keine Parameter. → getter.

<a name="entry-api-uo-autosellrules-uo-autosellrules-returns"></a>
<a name="entry-api-uo-autosellrules-rückgabewert"></a>
### Rückgabewert

`GameplayItemRule[]` — C# verwendet ein typisiertes Array. Lesen liefert eine eigene Kopie, Setzen ersetzt das gesamte Array. Das Ändern eines zurückgegebenen Objekts allein ändert die Automatisierung nicht. Im Chat wird JSON mit Feldnamen in snake_case übergeben.

Standardwert: `[]`.

<a name="entry-api-uo-autosellrules-uo-autosellrules-ownership"></a>
<a name="entry-api-uo-autosellrules-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autosellrules-uo-autosellrules-behavior"></a>
<a name="entry-api-uo-autosellrules-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

`typed C# DTO[] ↔ JSON native value → owner Profile data → BackNewbieAutomationManager`.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

<a name="entry-api-uo-autosellrules-uo-autosellrules-fields"></a>
<a name="entry-api-uo-autosellrules-felder-eines-elements"></a>
### Felder eines Elements

| C# / JSON | Typ | Bedeutung |
| --- | --- | --- |
| `ListId` / `list_id` | `string` | Listen-ID; anfangs default. |
| `Name` / `name` | `string` | Anzeigetext, kein Namensfilter. |
| `Graphic` / `graphic` | `ushort` | Exakte Gegenstandsgrafik bzw. Typ 0…65535, keine Serial. |
| `Hue` / `hue` | `ushort` | Exakte Farbe 0…65535 bei AnyHue=false. |
| `AnyHue` / `any_hue` | `bool` | true akzeptiert jede Farbe. |
| `Amount` / `amount` | `ushort` | 0 bedeutet den ganzen verfügbaren Stapel, sonst Mengenlimit. Beim Händler gilt es für alle passenden Zeilen dieser Regel in einem Angebot. |
| `MaxPrice` / `max_price` | `uint` | Maximaler Stückpreis eines Händlerangebots; 0 ist unbegrenzt. Für Beute unbenutzt. |
| `MatchName` / `match_name` | `string` | Optionaler Namensteil ohne Beachtung der Großschreibung; leer erlaubt jeden Namen. |
| `Enabled` / `enabled` | `bool` | Die Regel gilt nur bei true und wenn ihre Liste ebenfalls Enabled=true hat. |


<a name="entry-api-uo-autosellrules-uo-autosellrules-examples"></a>
<a name="entry-api-uo-autosellrules-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
global::ClassicUO.CSharp.GameplayItemRule[] rules = UO.AutoSellRules();
foreach (var rule in rules)
    UO.Print(rule.Name + " type=0x" + rule.Graphic.ToString("X4") + " enabled=" + rule.Enabled);
```

```csharp
UO.AutoSellRules(new[]
{
    new global::ClassicUO.CSharp.GameplayItemRule { Name = "Bandages", Graphic = 0x0E21, AnyHue = true, Amount = 10 }
});
UO.Print("Rules: " + UO.AutoSellRules().Length);
```

<a name="entry-api-uo-autosellrules-uo-autosellrules-chat"></a>
<a name="entry-api-uo-autosellrules-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoSellRules
,AutoSellRules '[{"list_id":"default","name":"Bandages","graphic":3617,"hue":0,"any_hue":true,"amount":10,"max_price":0,"match_name":"","enabled":true}]'
```

<a name="entry-api-uo-autosellrules-uo-autosellrules-related"></a>
<a name="entry-api-uo-autosellrules-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoBuyEnabled](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyenabled) · [UO.AutoBuyDelay](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuydelay) · [UO.AutoBuyRules](DE-UO-Topic-gameplay-settings-Part-2#uo-autobuyrules)


<a name="entry-api-uo-autoloadfile"></a>

<a name="entry-api-uo-autoloadfile-uo-autoloadfile"></a>
<a name="entry-api-uo-autoloadfile-uoautoloadfile"></a>
## UO.AutoloadFile

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-autoloadfile)

[Українська](UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [English](EN-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Русский](RU-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Deutsch](DE-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Français](FR-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Italiano](IT-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [Español](ES-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [繁體中文](ZH-TW-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [日本語](JA-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile) · [한국어](KO-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-signatures"></a>
<a name="entry-api-uo-autoloadfile-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.AutoloadFile();
void UO.AutoloadFile(string path);
```

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-purpose"></a>
<a name="entry-api-uo-autoloadfile-zweck"></a>
### Zweck

Ohne Argument lesen; mit einem Argument ändern — Auswahl der Startdatei.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-parameters"></a>
<a name="entry-api-uo-autoloadfile-parameter"></a>
### Parameter

| Parameter | Typ | Bedeutung |
| --- | --- | --- |
| `path` | `string` | Name einer vorhandenen unterstützten Datei im Autoload-Verzeichnis dieser Sitzung. Prüfung und Speicherung übernimmt die vorhandene Manager-Auswahl. Die Auswahl startet oder wiederholt keine Ausführung. |

Keine Parameter. → getter.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-returns"></a>
<a name="entry-api-uo-autoloadfile-rückgabewert"></a>
### Rückgabewert

`string` — Der aktuelle Wert; Lesen startet keine Aktion. Der Setter gibt nichts zurück.

Standardwert: `"autoload.csx"`.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-ownership"></a>
<a name="entry-api-uo-autoloadfile-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Dies ist eine gemeinsame Host-Einstellung des aktuellen Charakters bzw. der Sitzung und eine ausdrückliche Ausnahme von lokalen Lauf-Einstellungen. Skript und Chat ändern dieselbe geprüfte Host-Konfiguration.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-behavior"></a>
<a name="entry-api-uo-autoloadfile-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Vorhandene `.csx`, `.cs`, `.csproj`, `.cse`, `.dll`, `.exe` im Autoload-Namensraum des Managers werden unterstützt. Die Auswahl speichert den Startwert, ohne laufende Skripte neu zu starten. Eine fehlende Datei führt zu einem Fehler.

`BadNewbieInjectionManager.SelectAutoloadFileName → SetSelectedAutoloadFile`.

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-examples"></a>
<a name="entry-api-uo-autoloadfile-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
string selected = UO.AutoloadFile();
UO.Print(string.IsNullOrEmpty(selected) ? "No available startup file is selected." : selected);
```

```csharp
string existing = UO.AutoloadFile();
if (!string.IsNullOrEmpty(existing))
{
    UO.AutoloadFile(existing);
    UO.Print("Selection saved without running: " + UO.AutoloadFile());
}
```

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-chat"></a>
<a name="entry-api-uo-autoloadfile-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AutoloadFile
,AutoloadFile "Autoload.csx"
```

<a name="entry-api-uo-autoloadfile-uo-autoloadfile-related"></a>
<a name="entry-api-uo-autoloadfile-verwandte-befehle"></a>
### Verwandte Befehle

[Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings) · [UO.AutoloadFile](DE-UO-Topic-gameplay-settings-Part-3#uo-autoloadfile)


<a name="entry-api-uo-backpack"></a>

[Українська](UO-Commands-03#entry-api-uo-backpack) · [Русский](RU-UO-Commands-03#entry-api-uo-backpack) · [English](EN-UO-Commands-02#entry-api-uo-backpack) · [Deutsch](DE-UO-Commands-02#entry-api-uo-backpack) · [Français](FR-UO-Commands-02#entry-api-uo-backpack) · [Italiano](IT-UO-Commands-02#entry-api-uo-backpack) · [Español](ES-UO-Commands-02#entry-api-uo-backpack) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-backpack) · [日本語](JA-UO-Commands-02#entry-api-uo-backpack) · [한국어](KO-UO-Commands-02#entry-api-uo-backpack)

<a name="entry-api-uo-backpack-uobackpack"></a>
## UO.Backpack

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-backpack-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Backpack();
```

Gibt den ID des ausgerüsteten Rucksacks des aktuellen Charakters zurück.

<a name="entry-api-uo-backpack-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-backpack-rückgabewert"></a>
### Rückgabewert

int - serial/ID, nicht graphic/type, Schicht, Anzahl der Elemente oder bool. 0 – es gibt kein aktuelles Objekt. Alle 32 Bits serial werden gespeichert; check != 0, nicht == true oder > 0. Das gespeicherte Ergebnis wird nicht selbst aktualisiert. Sucht nach einem wiederhergestellten Element auf Ebene Backpack des aktuellen Players. Kein/zerstörter Spieler, kein Rucksack oder Tasche entfernt – 0. Gibt den Container zurück, nicht den Inhalt; erstellt keine neue Tasche.

<a name="entry-api-uo-backpack-verhalten"></a>
### Verhalten

- Es gibt keine Parameter. Liest lokale Daten über Invoke im Spielstream; Das Abbrechen des Skripts unterbricht das Warten auf diesen Thread. Versendet das Paket nicht, öffnet den Container/das Ziel nicht und überträgt den Artikel nicht.
- Das eingebaute self/backpack ohne Klammern wird erneut gelesen, sofern es nicht durch eine Skriptvariable überschrieben wird. String-Namen werden vom empfangenden Befehl verarbeitet. Im Trageziel bedeutet „self“ den Rucksack und UO.Self() gibt das serial des Charakters zurück. Verwenden Sie für den ID-Container explizit UO.Backpack().
- World.Clear entfernt Player; Nachfolgende Messungen ergeben 0. Das Betreten der Welt oder das Wechseln der ausgerüsteten Tasche kann ID verändern. Einzelne Lesevorgänge sind nicht atomar. Ein ID ungleich Null ist kein Beweis für die Verbindung, die Serverauflösung oder das Laden von Inhalten.

<a name="entry-api-uo-backpack-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-backpack-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Backpack();
UO.Print("Backpack: " + Convert.ToString(result));
```

<a name="entry-api-uo-backpack-1-id-lesen-und-ausgeben--direktes-skript"></a>
#### 1. ID lesen und ausgeben – direktes Skript

**Parameter und Ablauf:**

- id speichert das Ergebnis eines Aufrufs; HEX formatiert serial für Protokoll. Das Beispiel wählt oder verwendet nichts.

```csharp
var id = UO.Backpack();
UO.Print("ID: " + Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-backpack-2-änderung-erkennen-id--skriptfunktion"></a>
#### 2. Änderung erkennen ID – Skriptfunktion

**Parameter und Ablauf:**

- Vorher/Nachher werden in Abständen von 250 ms gelesen. UO.Wait wurde nur als Beispiel hinzugefügt. Gleichheit bedeutet identisches Endergebnis ID; Zwischenänderungen können übersehen werden.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Backpack();
    await Delay(250);
    var after = UO.Backpack();
    if (Truth(before != after))
    {
        UO.Print("ID changed: " + Hex(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-backpack-3-vollständige-funktion-isownserial--skriptklasse"></a>
#### 3. Vollständige Funktion IsOwnSerial – Skriptklasse

**Parameter und Ablauf:**

- Kandidat - gespeichert ID LastTarget. IsOwnSerial(Kandidat) nimmt ein serial und gibt bool zurück: true für den aktuellen eigenen Nicht-Null-Wert ID, andernfalls false. Die Funktionsdefinition ist vollständig angegeben; Ziel ändert sich nicht.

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
        var candidate = UO.LastTarget();
        if (Truth(Truth(IsOwnSerial(candidate)) == true))
        {
            UO.Print("Own object selected");
        }
        else
        {
            UO.Print("Different object or no own object");
        }

        return null;
    }

    dynamic IsOwnSerial(dynamic candidate)
    {
        var current = UO.Backpack();
        return Truth(current != 0) && Truth(current == candidate);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-backpack-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-backpack-uobackpack--uobackpack"></a>
#### `UO.Backpack()` — `UO.Backpack()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a66c65e9431dafe7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](DE-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "backpack": return new InjectionValue(bridge.Backpack);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bandageself"></a>

[Українська](UO-Commands-03#entry-api-uo-bandageself) · [Русский](RU-UO-Commands-03#entry-api-uo-bandageself) · [English](EN-UO-Commands-02#entry-api-uo-bandageself) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bandageself) · [Français](FR-UO-Commands-02#entry-api-uo-bandageself) · [Italiano](IT-UO-Commands-02#entry-api-uo-bandageself) · [Español](ES-UO-Commands-02#entry-api-uo-bandageself) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bandageself) · [日本語](JA-UO-Commands-02#entry-api-uo-bandageself) · [한국어](KO-UO-Commands-02#entry-api-uo-bandageself)

<a name="entry-api-uo-bandageself-uobandageself"></a>
## UO.BandageSelf

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-bandageself-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.BandageSelf();
```

Platziert den Charakter als UO.Wait-Ziel und verwendet einen aus dem Rucksack ausgewählten Verband vom Typ `0x0E21`. Der Vorgang wird vom Client gesendet und vom Server asynchron ausgeführt.

<a name="entry-api-uo-bandageself-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-bandageself-rückgabewert"></a>
### Rückgabewert

`void`. Die Methode gibt den Behandlungsstatus nicht zurück und wartet nicht, bis der Verband abgeschlossen ist.

<a name="entry-api-uo-bandageself-verhalten"></a>
### Verhalten

- Die Laufzeit legt das Ziel `Self` fest, durchsucht dann den Rucksack nach dem am besten passenden Element des Typs `0x0E21` mit einem beliebigen hue und verwendet es. Wird der Verband nicht gefunden, meldet die Suche dies an das Systemprotokoll; Das Suchergebnis wird nicht an das aufrufende Skript zurückgegeben. Die Möglichkeit und das Ergebnis der Behandlung hängen vom Serverstatus des Charakters ab.

<a name="entry-api-uo-bandageself-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-bandageself-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.BandageSelf");
UO.BandageSelf();
```

<a name="entry-api-uo-bandageself-1-benutzen-sie-einmal-den-verband-aus-dem-rucksack-für-sich-selbst---direktes-drehbuch"></a>
#### 1. Benutzen Sie einmal den Verband aus dem Rucksack für sich selbst. - direktes Drehbuch

**Parameter und Ablauf:**

- Benutzen Sie einmal den Verband aus dem Rucksack für sich selbst.

```csharp
UO.BandageSelf();
```

<a name="entry-api-uo-bandageself-2-überprüfen-sie-zunächst-die-verbindung-und-lösen-sie-dann-die-aktion-aus-der-anruf-wartet-nicht-auf-das-ende-der-behandlung---skriptfunktion"></a>
#### 2. Überprüfen Sie zunächst die Verbindung und lösen Sie dann die Aktion aus. Der Anruf wartet nicht auf das Ende der Behandlung. - Skriptfunktion

**Parameter und Ablauf:**

- Überprüfen Sie zunächst die Verbindung und lösen Sie dann die Aktion aus. Der Anruf wartet nicht auf das Ende der Behandlung.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.BandageSelf();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bandageself-3-das-verfahren-meldet-nur-die-verwendung-des-verbandes-und-nicht-den-erfolg-der-behandlung---skriptklasse"></a>
#### 3. Das Verfahren meldet nur die Verwendung des Verbandes und nicht den Erfolg der Behandlung. - Skriptklasse

**Parameter und Ablauf:**

- Das Verfahren meldet nur die Verwendung des Verbandes und nicht den Erfolg der Behandlung.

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
        ApplyBandage();
        return null;
    }

    void ApplyBandage()
    {
        UO.BandageSelf();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bandageself-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-bandageself-uobandageself--uobandageself"></a>
#### `UO.BandageSelf()` — `UO.BandageSelf()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.BandageSelf`](DE-Runtime-Helpers-2#helper-257a7a7130e3fa8e).
- [`InjectionScript.Runtime.InjectionApiUO.FindType`](DE-Runtime-Helpers-8#helper-8060738c230a8785): `FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"))`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetSelf`](DE-Runtime-Helpers-D#helper-d4c5fc651b84da08): `WaitTargetSelf()`.
- [`InjectionScript.Runtime.InjectionApiUO.UseObject`](DE-Runtime-Helpers-6#helper-61f77dc98822ac2d): `UseObject(foundBandages)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No bandages found.")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void BandageSelf()

        {

            var foundBandages = FindType(new InjectionValue(0x0e21), new InjectionValue(0), new InjectionValue("my"));

            if (foundBandages != string.Empty)

            {

                WaitTargetSelf();

                UseObject(foundBandages);

            }

            else

                SystemMessage("No bandages found.");

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bookcleartext"></a>

[Українська](UO-Commands-03#entry-api-uo-bookcleartext) · [Русский](RU-UO-Commands-03#entry-api-uo-bookcleartext) · [English](EN-UO-Commands-02#entry-api-uo-bookcleartext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bookcleartext) · [Français](FR-UO-Commands-02#entry-api-uo-bookcleartext) · [Italiano](IT-UO-Commands-02#entry-api-uo-bookcleartext) · [Español](ES-UO-Commands-02#entry-api-uo-bookcleartext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bookcleartext) · [日本語](JA-UO-Commands-02#entry-api-uo-bookcleartext) · [한국어](KO-UO-Commands-02#entry-api-uo-bookcleartext)

<a name="entry-api-uo-bookcleartext-uobookcleartext"></a>
## UO.BookClearText

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-bookcleartext-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.BookClearText();
```

Entfernt Text von allen Seiten eines geöffneten, bearbeitbaren Buchs und behält dabei Titel und Autor bei.

<a name="entry-api-uo-bookcleartext-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-bookcleartext-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Dies ist eine Schreibanforderung, nicht true/false oder eine Serverbestätigung. Der Server verbietet möglicherweise die Bearbeitung.

<a name="entry-api-uo-bookcleartext-verhalten"></a>
### Verhalten

- Öffnen Sie zunächst das gewünschte Buch mit einer Spielaktion. Die Befehle verwenden das zuletzt geöffnete Buch: ID Buch wird nicht akzeptiert. Wenn Sie mehrere Bücher haben, stellen Sie sicher, dass Sie das richtige auswählen. Get liest bereits geladene Seiten und fordert nicht selbst die fehlende Seite an.
- Im Manager werden die Inhalte des Buches in der Sitzung gespeichert und stehen ohne Grafiken zur Verfügung. Durch das Schließen des Spielfensters werden das Buch und den Entwurf gespeichert, beim erneuten Öffnen werden sie wiederhergestellt. Durch das Schließen einer Arbeitsmappe wird diese aus den geöffneten Arbeitsmappen entfernt. Durch das Unterbrechen der Verbindung werden die Serverbücher zurückgesetzt.
- Änderungen sind nur für das Buch verfügbar, das Sie bearbeiten. Ungültige Seiten oder zu lange Texte werden abgelehnt. BookSetText prüft alle Seiten vor der ersten Übermittlung: Eine fehlerhafte verspätete Seite führt nicht zu einem teilweisen Schreiben.
- BookClearText sendet leeren Text für jede Seite. Dadurch wird der bisherige Text des Buches zerstört; Verwendung auf Ihrer bearbeiteten Kopie. Titel und Autor bleiben gleich.

<a name="entry-api-uo-bookcleartext-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-bookcleartext-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.BookClearText");
UO.BookClearText();
```

<a name="entry-api-uo-bookcleartext-1-direkte-bewerbung--direktes-skript"></a>
#### 1. Direkte Bewerbung – direktes Skript

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.

```csharp
UO.BookClearText();
```

<a name="entry-api-uo-bookcleartext-2-übungsszenario--szenariofunktion"></a>
#### 2. Übungsszenario – Szenariofunktion

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookClearText();
    UO.BookSetHeader("New expedition", "Alice");
    UO.BookSetPageText(1, "Bring bandages");
    return null;
}
```

<a name="entry-api-uo-bookcleartext-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.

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
        ResetNotebook("Supply list", "Alice", "Bandages" + Chr(10) + "Food");
        return null;
    }

    void ResetNotebook(dynamic title, dynamic author, dynamic firstPage)
    {
        UO.BookClearText();
        UO.BookSetHeader(title, author);
        UO.BookSetPageText(1, firstPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bookcleartext-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-bookcleartext-uobookcleartext--uobookcleartext"></a>
#### `UO.BookClearText()` — `UO.BookClearText()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-e3eab5e7c1bde597).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookClearText`](DE-Runtime-Helpers-4#helper-4db928076a593dac): `bridge.BookClearText()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "bookcleartext":

                    state.BookPages.Clear();

                    bridge.BookClearText();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bookgetpagetext"></a>

[Українська](UO-Commands-03#entry-api-uo-bookgetpagetext) · [Русский](RU-UO-Commands-03#entry-api-uo-bookgetpagetext) · [English](EN-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Français](FR-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Italiano](IT-UO-Commands-02#entry-api-uo-bookgetpagetext) · [Español](ES-UO-Commands-02#entry-api-uo-bookgetpagetext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bookgetpagetext) · [日本語](JA-UO-Commands-02#entry-api-uo-bookgetpagetext) · [한국어](KO-UO-Commands-02#entry-api-uo-bookgetpagetext)

<a name="entry-api-uo-bookgetpagetext-uobookgetpagetext"></a>
## UO.BookGetPageText

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-bookgetpagetext-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.BookGetPageText(object? page);
```

Liest den Text einer Seite des zuletzt geöffneten Buches.

<a name="entry-api-uo-bookgetpagetext-parameter"></a>
### Parameter

- `page` – Seitenzahl von 1, nicht serial Buch. Die Obergrenze ist die Anzahl der vom Server gemeldeten Seiten.

<a name="entry-api-uo-bookgetpagetext-rückgabewert"></a>
### Rückgabewert

string – Seitenzeilen, getrennt durch ein Zeilenumbruchzeichen, ohne Leerzeilen am Ende. Eine leere Zeichenfolge wird auch zurückgegeben, wenn die Arbeitsmappe nicht geöffnet ist, die Seite noch nicht empfangen wurde oder die Nummer falsch ist. Dies ist kein Hinweis darauf, dass die Seite existiert oder beschreibbar ist.

<a name="entry-api-uo-bookgetpagetext-verhalten"></a>
### Verhalten

- Öffnen Sie zunächst das gewünschte Buch mit einer Spielaktion. Die Befehle verwenden das zuletzt geöffnete Buch: ID Buch wird nicht akzeptiert. Wenn Sie mehrere Bücher haben, stellen Sie sicher, dass Sie das richtige auswählen. Get liest bereits geladene Seiten und fordert nicht selbst die fehlende Seite an.
- Im Manager werden die Inhalte des Buches in der Sitzung gespeichert und stehen ohne Grafiken zur Verfügung. Durch das Schließen des Spielfensters werden das Buch und den Entwurf gespeichert, beim erneuten Öffnen werden sie wiederhergestellt. Durch das Schließen einer Arbeitsmappe wird diese aus den geöffneten Arbeitsmappen entfernt. Durch das Unterbrechen der Verbindung werden die Serverbücher zurückgesetzt.
- Änderungen sind nur für das Buch verfügbar, das Sie bearbeiten. Ungültige Seiten oder zu lange Texte werden abgelehnt. BookSetText prüft alle Seiten vor der ersten Übermittlung: Eine fehlerhafte verspätete Seite führt nicht zu einem teilweisen Schreiben.

<a name="entry-api-uo-bookgetpagetext-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-bookgetpagetext-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.BookGetPageText(1);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-bookgetpagetext-1-direkte-bewerbung--direktes-skript"></a>
#### 1. Direkte Bewerbung – direktes Skript

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.

```csharp
var text = UO.BookGetPageText(1);
if (Truth(text != ""))
{
    UO.Print(text);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bookgetpagetext-2-übungsszenario--szenariofunktion"></a>
#### 2. Übungsszenario – Szenariofunktion

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var firstPage = UO.BookGetPageText(1);
    if (Truth(firstPage != ""))
    {
        UO.BookSetPageText(3, firstPage);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bookgetpagetext-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.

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
        ReplaceCampNote(2);
        return null;
    }

    void ReplaceCampNote(dynamic page)
    {
        var text = UO.BookGetPageText(page);
        if (Truth(text == "Camp A"))
        {
            UO.BookSetPageText(page, "Camp B");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bookgetpagetext-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-bookgetpagetext-uobookgetpagetextpage--uobookgetpagetextany"></a>
#### `UO.BookGetPageText(page)` — `UO.BookGetPageText(Any)`

**Parameter:** `page` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-465000504b0a8abf).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookGetPageText`](DE-Runtime-Helpers-B#helper-b3e14f363e684ee9): `bridge.BookGetPageText(pageNumber)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "bookgetpagetext":

                {

                    int pageNumber = Math.Max(1, Arg(0));

                    string liveText = bridge.BookGetPageText(pageNumber);

                    if (!string.IsNullOrEmpty(liveText))

                        return new InjectionValue(liveText);

                    int page = pageNumber - 1;

                    return new InjectionValue(page < state.BookPages.Count ? state.BookPages[page] : string.Empty);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksetheader"></a>

[Українська](UO-Commands-03#entry-api-uo-booksetheader) · [Русский](RU-UO-Commands-03#entry-api-uo-booksetheader) · [English](EN-UO-Commands-02#entry-api-uo-booksetheader) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksetheader) · [Français](FR-UO-Commands-02#entry-api-uo-booksetheader) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksetheader) · [Español](ES-UO-Commands-02#entry-api-uo-booksetheader) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksetheader) · [日本語](JA-UO-Commands-02#entry-api-uo-booksetheader) · [한국어](KO-UO-Commands-02#entry-api-uo-booksetheader)

<a name="entry-api-uo-booksetheader-uobooksetheader"></a>
## UO.BookSetHeader

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-booksetheader-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.BookSetHeader(object? title, object? author);
```

Gibt den Titel und den Autor des geöffneten bearbeitbaren Buchs an.

<a name="entry-api-uo-booksetheader-parameter"></a>
### Parameter

- `title` – Titel; Der Grafikeditor und der Befehl speichern die ersten 47-Zeichen.
- `author` – Autor; Die ersten 29-Zeichen werden gespeichert.

<a name="entry-api-uo-booksetheader-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Dies ist eine Schreibanforderung, nicht true/false oder eine Serverbestätigung. Der Server verbietet möglicherweise die Bearbeitung.

<a name="entry-api-uo-booksetheader-verhalten"></a>
### Verhalten

- Öffnen Sie zunächst das gewünschte Buch mit einer Spielaktion. Die Befehle verwenden das zuletzt geöffnete Buch: ID Buch wird nicht akzeptiert. Wenn Sie mehrere Bücher haben, stellen Sie sicher, dass Sie das richtige auswählen. Get liest bereits geladene Seiten und fordert nicht selbst die fehlende Seite an.
- Im Manager werden die Inhalte des Buches in der Sitzung gespeichert und stehen ohne Grafiken zur Verfügung. Durch das Schließen des Spielfensters werden das Buch und den Entwurf gespeichert, beim erneuten Öffnen werden sie wiederhergestellt. Durch das Schließen einer Arbeitsmappe wird diese aus den geöffneten Arbeitsmappen entfernt. Durch das Unterbrechen der Verbindung werden die Serverbücher zurückgesetzt.
- Änderungen sind nur für das Buch verfügbar, das Sie bearbeiten. Ungültige Seiten oder zu lange Texte werden abgelehnt. BookSetText prüft alle Seiten vor der ersten Übermittlung: Eine fehlerhafte verspätete Seite führt nicht zu einem teilweisen Schreiben.

<a name="entry-api-uo-booksetheader-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-booksetheader-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.BookSetHeader");
UO.BookSetHeader("Mining route", "Alice");
```

<a name="entry-api-uo-booksetheader-1-direkte-bewerbung--direktes-skript"></a>
#### 1. Direkte Bewerbung – direktes Skript

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.

```csharp
UO.BookSetHeader("Mining route", "Alice");
```

<a name="entry-api-uo-booksetheader-2-übungsszenario--szenariofunktion"></a>
#### 2. Übungsszenario – Szenariofunktion

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var route = "Northern mine";
    var author = "Alice";
    UO.BookSetHeader("Route: " + route, author);
    return null;
}
```

<a name="entry-api-uo-booksetheader-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.
- Die Hilfsfunktion ist vollständig angegeben. Sein true bedeutet, dass nur eine lokale Prüfung und ein Anruf durchgeführt werden; Es erfolgt keine Bestätigung der Aufzeichnung durch den Server.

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
        var requested = SetNotebookHeader("Supply list", "Alice");
        return null;
    }

    dynamic SetNotebookHeader(dynamic title, dynamic author)
    {
        if (Truth(Len(title) > 47) || Truth(Len(author) > 29))
        {
            return false;
        }

        UO.BookSetHeader(title, author);
        return true;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksetheader-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-booksetheader-uobooksetheadertitle-author--uobooksetheaderanyany"></a>
#### `UO.BookSetHeader(title, author)` — `UO.BookSetHeader(Any,Any)`

**Parameter:** `title` (Any), `author` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-579aec939d22a9b8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetHeader`](DE-Runtime-Helpers-4#helper-49eba810446d32e3): `bridge.BookSetHeader(state.BookTitle, state.BookAuthor)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "booksetheader":

                    state.BookTitle = Text(0);

                    state.BookAuthor = Text(1);

                    bridge.BookSetHeader(state.BookTitle, state.BookAuthor);

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksetpagetext"></a>

[Українська](UO-Commands-03#entry-api-uo-booksetpagetext) · [Русский](RU-UO-Commands-03#entry-api-uo-booksetpagetext) · [English](EN-UO-Commands-02#entry-api-uo-booksetpagetext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksetpagetext) · [Français](FR-UO-Commands-02#entry-api-uo-booksetpagetext) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksetpagetext) · [Español](ES-UO-Commands-02#entry-api-uo-booksetpagetext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksetpagetext) · [日本語](JA-UO-Commands-02#entry-api-uo-booksetpagetext) · [한국어](KO-UO-Commands-02#entry-api-uo-booksetpagetext)

<a name="entry-api-uo-booksetpagetext-uobooksetpagetext"></a>
## UO.BookSetPageText

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-booksetpagetext-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.BookSetPageText(object? page, object? text);
```

Ersetzt den Text einer Seite eines geöffneten, bearbeitbaren Buchs.

<a name="entry-api-uo-booksetpagetext-parameter"></a>
### Parameter

- `page` – Seitenzahl von 1, nicht serial Buch. Die Obergrenze ist die Anzahl der vom Server gemeldeten Seiten.
- `text` – Text. Die Zeilen werden durch Chr(10) getrennt; Chr(13) wird entfernt. Bis zu 10 Zeilen pro Seite und 53 Zeichen pro Zeile. Das Nullzeichen ist verboten.

<a name="entry-api-uo-booksetpagetext-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Dies ist eine Schreibanforderung, nicht true/false oder eine Serverbestätigung. Der Server verbietet möglicherweise die Bearbeitung.

<a name="entry-api-uo-booksetpagetext-verhalten"></a>
### Verhalten

- Öffnen Sie zunächst das gewünschte Buch mit einer Spielaktion. Die Befehle verwenden das zuletzt geöffnete Buch: ID Buch wird nicht akzeptiert. Wenn Sie mehrere Bücher haben, stellen Sie sicher, dass Sie das richtige auswählen. Get liest bereits geladene Seiten und fordert nicht selbst die fehlende Seite an.
- Im Manager werden die Inhalte des Buches in der Sitzung gespeichert und stehen ohne Grafiken zur Verfügung. Durch das Schließen des Spielfensters werden das Buch und den Entwurf gespeichert, beim erneuten Öffnen werden sie wiederhergestellt. Durch das Schließen einer Arbeitsmappe wird diese aus den geöffneten Arbeitsmappen entfernt. Durch das Unterbrechen der Verbindung werden die Serverbücher zurückgesetzt.
- Änderungen sind nur für das Buch verfügbar, das Sie bearbeiten. Ungültige Seiten oder zu lange Texte werden abgelehnt. BookSetText prüft alle Seiten vor der ersten Übermittlung: Eine fehlerhafte verspätete Seite führt nicht zu einem teilweisen Schreiben.

<a name="entry-api-uo-booksetpagetext-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-booksetpagetext-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.BookSetPageText");
UO.BookSetPageText(2, "Camp A");
```

<a name="entry-api-uo-booksetpagetext-1-direkte-bewerbung--direktes-skript"></a>
#### 1. Direkte Bewerbung – direktes Skript

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.

```csharp
UO.BookSetPageText(2, "Camp A");
```

<a name="entry-api-uo-booksetpagetext-2-übungsszenario--szenariofunktion"></a>
#### 2. Übungsszenario – Szenariofunktion

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetPageText(1, "Supplies" + Chr(10) + "Bandages" + Chr(10) + "Food");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksetpagetext-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.
- Die Hilfsfunktion ist vollständig angegeben. Sein true bedeutet, dass nur eine lokale Prüfung und ein Anruf durchgeführt werden; Es erfolgt keine Bestätigung der Aufzeichnung durch den Server.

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
        var requested = AppendNote(1, "Return before night");
        return null;
    }

    dynamic AppendNote(dynamic page, dynamic line)
    {
        if (Truth(Len(line) > 53))
        {
            return false;
        }

        var previous = UO.BookGetPageText(page);
        if (Truth(previous == ""))
        {
            UO.BookSetPageText(page, line);
            return true;
        }

        var lineCount = 1;
        for (int index = (int)(1); index <= Len(previous); index += (int)(1))
        {
            if (Truth(Mid(previous, index, 1) == Chr(10)))
            {
                lineCount = lineCount + 1;
            }
        }

        if (Truth(lineCount >= 10))
        {
            return false;
        }

        UO.BookSetPageText(page, previous + Chr(10) + line);
        return true;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
    string Mid(object? value, int start, int length = int.MaxValue)
    {
        string text = Convert.ToString(value) ?? "";
        int offset = Math.Clamp(start - 1, 0, text.Length);
        return text.Substring(offset, Math.Min(Math.Max(0, length), text.Length - offset));
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksetpagetext-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-booksetpagetext-uobooksetpagetextpage-text--uobooksetpagetextanyany"></a>
#### `UO.BookSetPageText(page, text)` — `UO.BookSetPageText(Any,Any)`

**Parameter:** `page` (Any), `text` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-1#helper-1e19e43953f9ca87).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetPageText`](DE-Runtime-Helpers-7#helper-73460fb3f74c0e45): `bridge.BookSetPageText(page + 1, state.BookPages[page])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "booksetpagetext":

                {

                    int page = Math.Max(0, Arg(0) - 1);

                    while (state.BookPages.Count <= page) state.BookPages.Add(string.Empty);

                    state.BookPages[page] = Text(1);

                    bridge.BookSetPageText(page + 1, state.BookPages[page]);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-booksettext"></a>

[Українська](UO-Commands-03#entry-api-uo-booksettext) · [Русский](RU-UO-Commands-03#entry-api-uo-booksettext) · [English](EN-UO-Commands-02#entry-api-uo-booksettext) · [Deutsch](DE-UO-Commands-02#entry-api-uo-booksettext) · [Français](FR-UO-Commands-02#entry-api-uo-booksettext) · [Italiano](IT-UO-Commands-02#entry-api-uo-booksettext) · [Español](ES-UO-Commands-02#entry-api-uo-booksettext) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-booksettext) · [日本語](JA-UO-Commands-03#entry-api-uo-booksettext) · [한국어](KO-UO-Commands-02#entry-api-uo-booksettext)

<a name="entry-api-uo-booksettext-uobooksettext"></a>
## UO.BookSetText

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-booksettext-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.BookSetText(object? text);
```

Schreibt Text von der ersten Seite eines geöffneten, bearbeitbaren Buches.

<a name="entry-api-uo-booksettext-parameter"></a>
### Parameter

- `text` – Text. Die Zeilen werden durch Chr(10) getrennt; Chr(13) wird entfernt. Bis zu 10 Zeilen pro Seite und 53 Zeichen pro Zeile. Das Nullzeichen ist verboten.

<a name="entry-api-uo-booksettext-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Dies ist eine Schreibanforderung, nicht true/false oder eine Serverbestätigung. Der Server verbietet möglicherweise die Bearbeitung.

<a name="entry-api-uo-booksettext-verhalten"></a>
### Verhalten

- Öffnen Sie zunächst das gewünschte Buch mit einer Spielaktion. Die Befehle verwenden das zuletzt geöffnete Buch: ID Buch wird nicht akzeptiert. Wenn Sie mehrere Bücher haben, stellen Sie sicher, dass Sie das richtige auswählen. Get liest bereits geladene Seiten und fordert nicht selbst die fehlende Seite an.
- Im Manager werden die Inhalte des Buches in der Sitzung gespeichert und stehen ohne Grafiken zur Verfügung. Durch das Schließen des Spielfensters werden das Buch und den Entwurf gespeichert, beim erneuten Öffnen werden sie wiederhergestellt. Durch das Schließen einer Arbeitsmappe wird diese aus den geöffneten Arbeitsmappen entfernt. Durch das Unterbrechen der Verbindung werden die Serverbücher zurückgesetzt.
- Änderungen sind nur für das Buch verfügbar, das Sie bearbeiten. Ungültige Seiten oder zu lange Texte werden abgelehnt. BookSetText prüft alle Seiten vor der ersten Übermittlung: Eine fehlerhafte verspätete Seite führt nicht zu einem teilweisen Schreiben.
- BookSetText: Chr(12) trennt Seiten explizit. Wenn Chr(12) nicht vorhanden ist, bilden alle 10-Zeilen eine Seite. Die verbleibenden alten Seiten werden nicht gelöscht: Um sie vollständig zu ersetzen, rufen Sie zunächst BookClearText separat auf. Leerer Text ersetzt nur die erste Seite.

<a name="entry-api-uo-booksettext-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-booksettext-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.BookSetText");
UO.BookSetText("Camp A\nReturn home");
```

<a name="entry-api-uo-booksettext-1-direkte-bewerbung--direktes-skript"></a>
#### 1. Direkte Bewerbung – direktes Skript

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.

```csharp
UO.BookSetText("Mining route" + Chr(10) + "Start at camp");

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksettext-2-übungsszenario--szenariofunktion"></a>
#### 2. Übungsszenario – Szenariofunktion

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.BookSetText("Camp A" + Chr(12) + "Camp B" + Chr(12) + "Return home");
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

<a name="entry-api-uo-booksettext-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bei allen Beispielen wird davon ausgegangen, dass das erforderliche Buch bereits geöffnet ist, die erforderlichen Seiten empfangen wurden und das Buch zur Aufnahme bearbeitet wird. Die Zahlen 1, 2 und 3 sind Seitenzahlen; Stellen Sie sicher, dass sie existieren. Texte/Namen dienen zu Demonstrationszwecken.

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
        WriteRoute("Northern mine", "Bring bandages");
        return null;
    }

    void WriteRoute(dynamic destination, dynamic supplies)
    {
        var firstPage = "Destination" + Chr(10) + destination;
        var secondPage = "Supplies" + Chr(10) + supplies;
        UO.BookSetText(firstPage + Chr(12) + secondPage);
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-booksettext-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-booksettext-uobooksettexttext--uobooksettextany"></a>
#### `UO.BookSetText(text)` — `UO.BookSetText(Any)`

**Parameter:** `text` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-B#helper-b2e2c2aba8883238).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.BookSetText`](DE-Runtime-Helpers-0#helper-0c15188c1ae2b350): `bridge.BookSetText(bookText)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "booksettext":

                {

                    string bookText = Text(0) ?? string.Empty;

                    state.BookPages.Clear();

                    state.BookPages.AddRange(bookText.Split(new[] { '\f' }, StringSplitOptions.None));

                    bridge.BookSetText(bookText);

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-bow"></a>

[Українська](UO-Commands-03#entry-api-uo-bow) · [Русский](RU-UO-Commands-03#entry-api-uo-bow) · [English](EN-UO-Commands-02#entry-api-uo-bow) · [Deutsch](DE-UO-Commands-02#entry-api-uo-bow) · [Français](FR-UO-Commands-02#entry-api-uo-bow) · [Italiano](IT-UO-Commands-02#entry-api-uo-bow) · [Español](ES-UO-Commands-02#entry-api-uo-bow) · [繁體中文](ZH-TW-UO-Commands-02#entry-api-uo-bow) · [日本語](JA-UO-Commands-03#entry-api-uo-bow) · [한국어](KO-UO-Commands-02#entry-api-uo-bow)

<a name="entry-api-uo-bow-uobow"></a>
## UO.Bow

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-bow-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Bow();
```

Sendet die Aktion des Bogencharakters über GameActions.EmoteAction.

<a name="entry-api-uo-bow-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-bow-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-bow-verhalten"></a>
### Verhalten

- Dies ist die Animation/Aktion des Charakters. Der Befehl gibt keine Serverbestätigung zurück und wartet nicht auf den Abschluss der Animation.

<a name="entry-api-uo-bow-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-bow-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Bow");
UO.Bow();
```

<a name="entry-api-uo-bow-1-bow--direktes-drehbuch"></a>
#### 1. Bow – direktes Drehbuch

**Parameter und Ablauf:**

- Schicken Sie eine Verbeugung.

```csharp
UO.Bow();
```

<a name="entry-api-uo-bow-2-verbeugen-sie-sich-beim-verbinden--skriptfunktion"></a>
#### 2. Verbeugen Sie sich beim Verbinden – Skriptfunktion

**Parameter und Ablauf:**

- Vor dem Absenden der Aktion wird die Verbindung überprüft.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.Bow();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-bow-3-hallo-prozedur--skriptklasse"></a>
#### 3. Hallo Prozedur – Skriptklasse

**Parameter und Ablauf:**

- Die vollständig deklarierte Prozedur löst dieselbe Aktion aus.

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
        Greet();
        return null;
    }

    void Greet()
    {
        UO.Bow();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-bow-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-bow-uobow--uobow"></a>
#### `UO.Bow()` — `UO.Bow()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-B#helper-b5c49ece93be294e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Bow`](DE-Runtime-Helpers-7#helper-7e1c42317e683b25): `bridge.Bow()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "bow": bridge.Bow(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-buy"></a>

<a name="entry-api-uo-buy-uo-buy"></a>
<a name="entry-api-uo-buy-uobuy"></a>
## UO.Buy

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-buy)

[Українська](UO-Topic-shops-vendors#uo-buy) · [English](EN-UO-Topic-shops-vendors#uo-buy) · [Русский](RU-UO-Topic-shops-vendors#uo-buy) · [Deutsch](DE-UO-Topic-shops-vendors#uo-buy) · [Français](FR-UO-Topic-shops-vendors#uo-buy) · [Italiano](IT-UO-Topic-shops-vendors#uo-buy) · [Español](ES-UO-Topic-shops-vendors#uo-buy) · [繁體中文](ZH-TW-UO-Topic-shops-vendors#uo-buy) · [日本語](JA-UO-Topic-shops-vendors#uo-buy) · [한국어](KO-UO-Topic-shops-vendors#uo-buy)

<a name="entry-api-uo-buy-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Buy(object? type);
void UO.Buy(object? type, object? color);
void UO.Buy(object? type, object? color, object? quantity);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice);
void UO.Buy(object? type, object? color, object? quantity, object? maxPrice, object? name);
```

<a name="entry-api-uo-buy-zweck"></a>
### Zweck

Erstellt, ersetzt oder entfernt eine Regel in der default-Liste dieser Ausführung. Eine neue Regel ist aktiv, eine deaktivierte Liste wird jedoch nicht automatisch aktiviert. Das grafische Profil bleibt unverändert.

<a name="entry-api-uo-buy-parameter"></a>
### Parameter

- `type` / `itemType` — Exakte Gegenstandsgrafik bzw. Typ 0…65535, keine Serial.
- `color` / `itemColor` — -1 oder 65535 bedeutet jede Farbe;0 bedeutet ungefärbt. Für exakte Farben 0…65534 verwenden.
- `quantity` — Positives Einheitenlimit pro Angebot, höchstens 65535. Null oder negative Werte entfernen die Regel, anders als Amount=0 im typisierten DTO. Kein gewünschter Rucksackbestand.
- `maxPrice` / `price` — Maximaler Stückpreis eines Händlerangebots; 0 ist unbegrenzt. Für Beute unbenutzt.
- `name` — Optionaler Namensteil ohne Beachtung der Großschreibung; leer erlaubt jeden Namen.

Standardwert: `color=-1`, `quantity=1`, `maxPrice=0`, `name=""`.

<a name="entry-api-uo-buy-rückgabewert"></a>
### Rückgabewert

`void`. Lesen fragt nur den Zustand ab. Setzen konfiguriert spätere passende Aktionen und bestätigt kein Serverergebnis.

<a name="entry-api-uo-buy-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-buy-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

Der Controller verarbeitet ein tatsächlich vom Server empfangenes Händlerangebot, begrenzt Menge/Preis und sendet Kauf-/Verkaufsanfragen. Lesen öffnet keinen Handel. Die Verzögerung wird nach der Anfrage geplant, ist kein Wait und verschiebt keinen bestehenden Termin. Die Skriptautomatik endet bei Abschluss der Ausführung oder Stop. Halten Sie die Ausführung für die gewünschten Aktionen aktiv; ein Skript, das nur Regeln setzt und zurückkehrt, hinterlässt keinen Hintergrundcontroller.

Die Skriptautomatik arbeitet während der aktiven Ausführung; Abschluss oder Stop entfernt ihren Controller. Im Beispiel ist 5000 die Wartezeit in Millisekunden, während der Sie das gewünschte NPC-Angebot manuell öffnen. Eine Regel öffnet keinen Handel und bestätigt keinen Kauf.

Regeln aller aktivierten Listen (`Enabled=true`) werden verarbeitet, unabhängig von der im GUI-Editor angezeigten Liste. Die Liste `default` bleibt erhalten; verwaiste Verweise werden als deaktivierte Listen wiederhergestellt.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-buy-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
UO.Buy(0x0E21);
UO.Wait(5000);
```

```csharp
UO.Buy(0x0E21, -1, 10, 4, "");
UO.Wait(5000);
UO.Buy(0x0E21, -1, 0);
```

<a name="entry-api-uo-buy-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,Buy 0x0E21 -1 10 4 ""
```

[Kauf und Verkauf: Regelbesitzer und Händlerangebote](DE-Shop-Lists)


<a name="entry-api-uo-calcdir"></a>

<a name="entry-api-uo-calcdir-uocalcdir"></a>
## UO.CalcDir

[Українська](UO-Topic-movement#uo-calcdir) · [Русский](RU-UO-Topic-movement#uo-calcdir) · [English](EN-UO-Topic-movement#uo-calcdir) · [Deutsch](DE-UO-Topic-movement#uo-calcdir) · [Français](FR-UO-Topic-movement#uo-calcdir) · [Italiano](IT-UO-Topic-movement#uo-calcdir) · [Español](ES-UO-Topic-movement#uo-calcdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-calcdir) · [日本語](JA-UO-Topic-movement#uo-calcdir) · [한국어](KO-UO-Topic-movement#uo-calcdir)

<a name="entry-api-uo-calcdir-uo-calcdir-c-signaturen"></a>
<a name="entry-api-uo-calcdir-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.CalcDir(object? xfrom, object? yfrom, object? xto, object? yto);
```

Berechnet die Richtung von einem Weltpunkt zum anderen. Der Charakter bewegt sich nicht.

<a name="entry-api-uo-calcdir-uo-calcdir-parameter"></a>
<a name="entry-api-uo-calcdir-parameter"></a>
### Parameter

- `xfrom` — X-Koordinate des Startpunkts.
- `yfrom` — Y-Koordinate des Startpunkts.
- `xto` – X-Koordinate des Ziels.
- `yto` – Y-Koordinate des Ziels.

<a name="entry-api-uo-calcdir-uo-calcdir-rückgabewert"></a>
<a name="entry-api-uo-calcdir-rückgabewert"></a>
### Rückgabewert

int – Richtungscode: 0=Norden, 1=Nordosten, 2=Osten, 3=Südosten, 4=Süden, 5=Südwesten, 6=Westen, 7=Nordwesten. Passende Punkte ergeben 100. Es ist nicht bool: 0 bedeutet Norden, nicht Scheitern; 1 bedeutet Nordosten, nicht Erfolg. Übergeben Sie 100 nicht als Richtung an den Schrittbefehl.

<a name="entry-api-uo-calcdir-uo-calcdir-verhalten"></a>
<a name="entry-api-uo-calcdir-verhalten"></a>
### Verhalten

- Nur Koordinaten berechnen: keine Stapel, kein Warten, kein Laden der Karte, keine Hindernisprüfung, kein Z, keine Weltkarte. Das Team sucht nicht nach einer passierbaren Route und übernimmt keine Garantie für das Erreichen des Ziels. Die Punkte müssen zum selben Koordinatensystem gehören; Das Vermeiden von Hindernissen kann den Weg verlängern.
- Alle vier Parameter werden benötigt. Senden Sie Weltkoordinaten int im dokumentierten Bereich 0..65535. object? in der Signatur weist auf einen Universaladapter hin, nicht auf den ID des Artikels. Diese Befehle haben keine Standardwerte, keine Koordinaten innerhalb der Truhe, kein fünftes Z und keine Überladung mit einem Objekt.
- Die ursprünglichen Koordinaten werden von den Zielkoordinaten subtrahiert und anschließend werden die Vorzeichen der Differenzen überprüft. Abnehmendes Y bedeutet Norden, zunehmendes X bedeutet Osten. Ändern sich beide Koordinaten, wird unabhängig von der Größe der Unterschiede die Diagonale gewählt. Wenn beide Differenzen Null sind – 100.

<a name="entry-api-uo-calcdir-uo-calcdir-eigenständige-c-skripte"></a>
<a name="entry-api-uo-calcdir-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-calcdir-uo-calcdir-einfaches-beispiel"></a>
<a name="entry-api-uo-calcdir-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.CalcDir(100, 100, 101, 100);
UO.Print("CalcDir: " + Convert.ToString(result));
```

<a name="entry-api-uo-calcdir-uo-calcdir-1-direkte-berechnung--direktes-skript"></a>
<a name="entry-api-uo-calcdir-1-direkte-berechnung--direktes-skript"></a>
#### 1. Direkte Berechnung – direktes Skript

**Parameter und Ablauf:**

- Ursprung (100,100), Ziel (101,100): X erhöht sich, Y ändert sich nicht. Hauptrückführung int 2 – Osten. Der Bewegungsbefehl wird nicht aufgerufen.
- int – Richtungscode: 0=Norden, 1=Nordosten, 2=Osten, 3=Südosten, 4=Süden, 5=Südwesten, 6=Westen, 7=Nordwesten. Passende Punkte ergeben 100. Es ist nicht bool: 0 bedeutet Norden, nicht Scheitern; 1 bedeutet Nordosten, nicht Erfolg. Übergeben Sie 100 nicht als Richtung an den Schrittbefehl.
- Die ursprünglichen Koordinaten werden von den Zielkoordinaten subtrahiert und anschließend werden die Vorzeichen der Differenzen überprüft. Abnehmendes Y bedeutet Norden, zunehmendes X bedeutet Osten. Ändern sich beide Koordinaten, wird unabhängig von der Größe der Unterschiede die Diagonale gewählt. Wenn beide Differenzen Null sind – 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

<a name="entry-api-uo-calcdir-uo-calcdir-2-die-korrekte-überprüfung-des-ergebnisses-ist-eine-funktion-des-skripts"></a>
<a name="entry-api-uo-calcdir-2-die-korrekte-überprüfung-des-ergebnisses-ist-eine-funktion-des-skripts"></a>
#### 2. Die korrekte Überprüfung des Ergebnisses ist eine Funktion des Skripts

**Parameter und Ablauf:**

- Beide Punkte sind gleich (100,100). Direction=100 bedeutet eine Übereinstimmung, daher gibt Main string „already there“ zurück. An verschiedenen Stellen funktioniert eine andere Verzweigung. Es wird 100 überprüft, nicht true.
- int – Richtungscode: 0=Norden, 1=Nordosten, 2=Osten, 3=Südosten, 4=Süden, 5=Südwesten, 6=Westen, 7=Nordwesten. Passende Punkte ergeben 100. Es ist nicht bool: 0 bedeutet Norden, nicht Scheitern; 1 bedeutet Nordosten, nicht Erfolg. Übergeben Sie 100 nicht als Richtung an den Schrittbefehl.
- Die ursprünglichen Koordinaten werden von den Zielkoordinaten subtrahiert und anschließend werden die Vorzeichen der Differenzen überprüft. Abnehmendes Y bedeutet Norden, zunehmendes X bedeutet Osten. Ändern sich beide Koordinaten, wird unabhängig von der Größe der Unterschiede die Diagonale gewählt. Wenn beide Differenzen Null sind – 100.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var direction = UO.CalcDir(100, 100, 100, 100);
    if (Truth(direction == 100))
    {
        return "already there";
    }

    return "different point";
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-calcdir-uo-calcdir-3-vollständige-skriptanalyse--skriptklasse"></a>
<a name="entry-api-uo-calcdir-3-vollständige-skriptanalyse--skriptklasse"></a>
#### 3. Vollständige Skriptanalyse – Skriptklasse

**Parameter und Ablauf:**

- Beim Übergang von (20,20) zu (19,21) nimmt X ab und Y zu: UO.CalcDir gibt 5 zurück. RebuildDirection zeigt alle Zweige dieses Algorithmus und gibt auch 5 aus. Main gibt „5:5“ zurück. Alle vier Assistentenparameter haben die gleiche Koordinatenbedeutung.
- int – Richtungscode: 0=Norden, 1=Nordosten, 2=Osten, 3=Südosten, 4=Süden, 5=Südwesten, 6=Westen, 7=Nordwesten. Passende Punkte ergeben 100. Es ist nicht bool: 0 bedeutet Norden, nicht Scheitern; 1 bedeutet Nordosten, nicht Erfolg. Übergeben Sie 100 nicht als Richtung an den Schrittbefehl.
- Die ursprünglichen Koordinaten werden von den Zielkoordinaten subtrahiert und anschließend werden die Vorzeichen der Differenzen überprüft. Abnehmendes Y bedeutet Norden, zunehmendes X bedeutet Osten. Ändern sich beide Koordinaten, wird unabhängig von der Größe der Unterschiede die Diagonale gewählt. Wenn beide Differenzen Null sind – 100.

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
        var actual = UO.CalcDir(20, 20, 19, 21);
        var rebuilt = RebuildDirection(20, 20, 19, 21);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildDirection(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Xto - Xfrom;
        var dy = Yto - Yfrom;
        if (Truth(dx == 0) && Truth(dy == 0))
        {
            return 100;
        }

        if (Truth(dx == 0))
        {
            if (Truth(dy < 0))
            {
                return 0;
            }

            return 4;
        }

        if (Truth(dy == 0))
        {
            if (Truth(dx > 0))
            {
                return 2;
            }

            return 6;
        }

        if (Truth(dx > 0))
        {
            if (Truth(dy < 0))
            {
                return 1;
            }

            return 3;
        }

        if (Truth(dy > 0))
        {
            return 5;
        }

        return 7;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-calcdir-uo-calcdir-implementierung-des-befehls"></a>
<a name="entry-api-uo-calcdir-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-calcdir-uo-calcdir-uocalcdirxfrom-yfrom-xto-yto--uocalcdiranyanyanyany"></a>
<a name="entry-api-uo-calcdir-uocalcdirxfrom-yfrom-xto-yto--uocalcdiranyanyanyany"></a>
#### `UO.CalcDir(xfrom, yfrom, xto, yto)` — `UO.CalcDir(Any,Any,Any,Any)`

**Parameter:** `xfrom` (Any), `yfrom` (Any), `xto` (Any), `yto` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-32ffd4a835a5d606).
- [`InjectionScript.Runtime.InjectionApiUO.CalculateDirection`](DE-Runtime-Helpers-6#helper-6ae8d30e9c9f4c69): `CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "calcdir": return new InjectionValue(CalculateDirection(Arg(0), Arg(1), Arg(2), Arg(3)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-calcdir-uo-cancelmove"></a>


