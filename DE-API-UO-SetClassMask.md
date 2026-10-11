[Українська](API-UO-SetClassMask) · [Русский](RU-API-UO-SetClassMask) · [English](EN-API-UO-SetClassMask) · [Deutsch](DE-API-UO-SetClassMask) · [Français](FR-API-UO-SetClassMask) · [Italiano](IT-API-UO-SetClassMask) · [Español](ES-API-UO-SetClassMask) · [繁體中文](ZH-TW-API-UO-SetClassMask) · [日本語](JA-API-UO-SetClassMask) · [한국어](KO-API-UO-SetClassMask)

# UO.SetClassMask

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.SetClassMask(object? arg0, object? arg1);
int UO.SetClassMask(object? arg0, object? arg1, object? arg2);
```

Erstellt oder ersetzt eine benutzerdefinierte Geräteklasse für classMask in UO.AttackNearest. Sie wählen einen Namen und graphic/type Dinge; Integrierte Berufsbezeichnungen sind nicht erforderlich.

## Parameter

- `name` – Eine nicht leere Zeichenfolge mit Ihrem Namen, zum Beispiel „DTMH“, „my_group“, „archer_with_shield“. Die Groß-/Kleinschreibung spielt keine Rolle, Leerzeichen an den Rändern werden entfernt. | , ; verboten: Dies sind Prioritätstrennzeichen. any/all/-1 sind für die Deaktivierung des Filters reserviert.
- `required` – Ein type, eine flache Reihe von Alternativen oder eine Reihe obligatorischer Gruppen. Jede Gruppe ist type oder ein flaches Array. Sie benötigen mindestens eine Sache aus jeder Gruppe; Leere erforderliche Gruppen sind nicht zulässig. Jedes type ist eine int/numerische/hex-Zeichenfolge 1..65534. Eine tiefere Verschachtelung als ein Array von Gruppen wird nicht akzeptiert. Dabei handelt es sich um graphic-Dinge, nicht um serial- und nicht um body-Zeichen.
- `forbidden` – Optionales type oder flaches Array unzulässiger Typen. Standardmäßig gibt es keine verbotenen Elemente. Ein leeres Array ist ebenfalls zulässig. Wenn ein solcher Gegenstand getragen wird, gilt die Regel nicht. Die gleichen Grenzen 1..65534; -1/any werden hier nicht akzeptiert. Es ist unmöglich, alle Alternativen zu einer Pflichtgruppe vollständig zu verbieten.

## Rückgabewert

int 1 – die Regel wurde überprüft und protokolliert. Ein ungültiger Typ/Name/eine leere erforderliche Gruppe/Inkonsistenz führt zu einem Skriptfehler, der durch try/CATCH abgefangen werden kann; Die bisherige Regel bleibt bestehen. Gibt kein serial oder gefundene Zeichen zurück und startet keinen Angriff.

## Verhalten

- Der Name ist eine individuelle Bezeichnung, kein Serverberuf. Sie können die Regel DTMH, my_group oder jedes andere Wort nennen. Die Engine bestimmt Fertigkeiten/Klassen auf dem Server nicht anhand des Charakternamens.
- Bei Bedarf bedeutet ein type oder flaches Array mindestens eine Sache aus der Liste. Eine Reihe von Gruppen bedeutet: Sie benötigen mindestens eine Sache aus JEDER Gruppe. Zum Beispiel erfordert [Leder, Stäbe] Leder UND einen Stab. Hierbei handelt es sich um eine Reihe von Alternativen und nicht um die Verpflichtung, die gesamte aufgeführte Garderobe zu tragen.
- Jeder Gegenstand, der aus dem Verbotenen Bereich getragen wird, schließt den Charakter von dieser Regel aus, auch wenn die erforderlichen Voraussetzungen erfüllt sind. Leder und eine verbotene Kette erfüllen nicht die Lederregel. Andere Regeln werden weiterhin getestet.
- Es werden nur beladene Gegenstände gezählt, die auf den Schichten 1..24 getragen werden, mit Ausnahme des Rucksacks 21. Der Inhalt von Rucksack/Truhe, Reittier 25, Magazin 26..28 und Bank 29 gilt nicht als Kleidung. Vergleicht graphic/type; Die Dinge serial, Name und hue werden hier nicht verwendet.
- Ohne die entsprechende geladene Ausrüstung stimmt die Liste nicht überein. Das Fehlen eines verbotenen Elements in den lokalen Daten beweist nicht, dass es auf dem Server nicht vorhanden ist, sofern der Server das Gerät noch nicht gesendet hat. Der Client errät keine versteckten Daten.
- Die Regeln gehören zu einem Laufzeitskript, einschließlich seiner Funktionen und Includes; werden nicht auf andere unabhängige Starts übertragen und nicht im Profil gespeichert. Definieren Sie diese bei einem erneuten Start erneut, beispielsweise durch die allgemeine Einrichtungsprozedur. Ein wiederholtes SetClassMask ersetzt die gleichnamige Regel erst, nachdem die neuen Daten vollständig überprüft wurden.
- Arrays werden bei der Registrierung kopiert. Das Ändern des ursprünglichen Arrays ändert nichts an der Regel: Wiederholen Sie SetClassMask. Mehrere Übereinstimmungsregeln werden durch die Reihenfolge der Namen in classMask aufgelöst. Es gibt keine Standard-Bekleidungstische für Kellner.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. DTMH: Ihr eigener Skin ohne Kette – direktes Skript

**Parameter und Ablauf:**

- DTMH – nur dein Name. Die Werte in myLeather/forbiddenChain sind Beispiele: Ersetzen/ergänzen Sie sie durch den echten graphic Ihres Servers. Eine flache Liste bedeutet OR, kein vollständiger Satz.

```csharp
var myLeather = Gear(0x13C4, 0x13C7);
var forbiddenChain = Gear(0x13BF, 0x13C0);
UO.SetClassMask("DTMH", myLeather, forbiddenChain);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "DTMH", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("leather_enemy", enemy);
}

dynamic Gear(params dynamic[] values)
{
    return values;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Ihre Namen, Ihre Sachen und die Angriffsreihenfolge – eine Funktion des Drehbuchs

**Parameter und Ablauf:**

- DTMH wird zuerst ausgewählt; nur wenn es kein passendes DTMH gibt – schwer, dann Jäger. DTMH auf 10-Zellen hat Vorrang vor Heavy auf 2-Zellen. Um die Reihenfolge umzukehren, ändern Sie die Zeile classMask. Von den beiden DTMH wird das nächstgelegene ausgewählt.
- Gear ist eine vollständig reduzierte Benutzerfunktion C#, kein separater Befehl UO. Die beiden Arrays in Gear (Leder, Dauben) bilden zwei erforderliche Gruppen. Das Hinzufügen einer Art zu Leder erweitert die Alternativen; erfordert nicht das Tragen von zwei Lederartikeln.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
```

### 3. Vollständiger Satz erforderlicher Typen über Variablendeklaration – Skriptklasse

**Parameter und Ablauf:**

- Durch die Deklaration der Variablen „required[1]“ werden zwei Elemente mit den Indizes 0 und 1 erstellt. Die beiden verschachtelten Gruppen erfordern Torso UND Waffe; flach [torsoType,weaponType] würde Rumpf ODER Waffe bedeuten.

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
        dynamic[] required = new dynamic[checked((int)(1) + 1)];
        dynamic[] torso = new dynamic[checked((int)(0) + 1)];
        dynamic[] weapon = new dynamic[checked((int)(0) + 1)];
        torso[0] = 0x13C4;
        weapon[0] = 0x0DF0;
        required[0] = torso;
        required[1] = weapon;
        UO.SetClassMask("мой_комплект", required);
        var enemy = UO.AttackNearest(5, 6, -1, 4, true, -1, "мой_комплект", true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("outfit_enemy", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Wechseln Sie in der Regel die Kleidung vor dem nächsten Angriff – direktes Drehbuch

**Parameter und Ablauf:**

- Die erneute Registrierung ersetzt eine Kopie der Regel. Der alte Name bleibt derselbe, sodass die Prioritätszeile nicht neu geschrieben werden muss.

```csharp
dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
allowed[0] = 0x13B2;
UO.SetClassMask("приоритетный", allowed);
allowed[0] = 0x0F50;
UO.SetClassMask("приоритетный", allowed);
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "приоритетный", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("updated_outfit", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
