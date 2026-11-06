[Українська](UO-Topic-magic) · [Русский](RU-UO-Topic-magic) · [English](EN-UO-Topic-magic) · [Deutsch](DE-UO-Topic-magic) · [Français](FR-UO-Topic-magic) · [Italiano](IT-UO-Topic-magic) · [Español](ES-UO-Topic-magic) · [繁體中文](ZH-TW-UO-Topic-magic) · [日本語](JA-UO-Topic-magic) · [한국어](KO-UO-Topic-magic)

# Magie

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Ausführliche Befehlsseiten: [UO.TicksSpell](DE-API-UO-TicksSpell)

Zauber, Fähigkeiten und Bewegung mit Magie. Für gezieltes Handeln legen Sie vorab das Ziel fest und prüfen Sie die Einsatzbedingungen.

## Zaubersprüche: alle Namen und Zahlen

[Vollständigen Katalog und Beispiele öffnen](DE-Spell-Catalog)

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Cast | [UO.Cast](DE-UO-Topic-magic#uocast-1) |
| CastToObject | [UO.CastToObject](DE-UO-Topic-magic#uocasttoobject-1) |
| CastAbility | [UO.CastAbility](DE-UO-Topic-magic#uocastability) |
| Active Spell Ability | [UO.IsActiveSpellAbility](DE-UO-Topic-magic#uoisactivespellability) |
| Spell Timers | [UO.TicksSpell](DE-UO-Topic-magic#uoticksspell) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Casting

[UO.Cast](DE-UO-Topic-magic#uocast-1) · [UO.CastToObject](DE-UO-Topic-magic#uocasttoobject-1) · [UO.CastAbility](DE-UO-Topic-magic#uocastability) · [UO.IsActiveSpellAbility](DE-UO-Topic-magic#uoisactivespellability) · [UO.TicksSpell](DE-UO-Topic-magic#uoticksspell)

### Reisen

[UO.AddRecall](DE-UO-Topic-magic#uoaddrecall) · [UO.AddGate](DE-UO-Topic-magic#uoaddgate)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.Cast

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-magic#uocast-1)

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.CastToObject

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-magic#uocasttoobject-1)

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

## Vollständige Befehlsreferenz

---

<a name="uo-addgate"></a>
## UO.AddGate

[Українська](UO-Topic-magic#uoaddgate) · [Русский](RU-UO-Topic-magic#uoaddgate) · [English](EN-UO-Topic-magic#uoaddgate) · [Deutsch](DE-UO-Topic-magic#uoaddgate) · [Français](FR-UO-Topic-magic#uoaddgate) · [Italiano](IT-UO-Topic-magic#uoaddgate) · [Español](ES-UO-Topic-magic#uoaddgate) · [繁體中文](ZH-TW-UO-Topic-magic#uoaddgate) · [日本語](JA-UO-Topic-magic#uoaddgate) · [한국어](KO-UO-Topic-magic#uoaddgate)

<a name="uo-addgate-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddGate(object? bookSerial);
```

<a name="uo-addgate-parameter"></a>
### Parameter

- `bookSerial` ist ein Bezeichnerwert, den das kompatible Skript als Legacy-Listeneintrag speichert. Zur aktuellen Laufzeit wird der Wert in eine Zeichenfolge serialisiert; Der Befehl prüft nicht, ob ein Objekt in der Welt existiert.

<a name="uo-addgate-rückgabewert"></a>
### Rückgabewert

`void`. Das Team bestätigt weder die Verfügbarkeit des Buches noch die Erstellung des Spieleportals.

<a name="uo-addgate-verhalten"></a>
### Verhalten

- Der Wert wird zur Liste `AddGate` des aktuellen Laufzeitstatus hinzugefügt. In ClassicUO löst diese Kompatibilitätsliste keine Spielaktion aus und es gibt keinen dokumentierten öffentlichen Getter zum Lesen.

<a name="uo-addgate-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-addgate-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddGate");
UO.AddGate("0x40012345");
```

<a name="uo-addgate-1-speichern-sie-die-id-als-altdaten-ohne-das-tor-zu-öffnen---direktes-drehbuch"></a>
#### 1. Speichern Sie die ID als Altdaten, ohne das Tor zu öffnen. - direktes Drehbuch

**Parameter und Ablauf:**

- Speichern Sie die ID als Altdaten, ohne das Tor zu öffnen.

```csharp
UO.AddGate("0x40012345");
```

<a name="uo-addgate-2-verwenden-sie-den-wert-aus-der-zeichenfolge-die-an-ein-kompatibles-skript-übergeben-wurde---skriptfunktion"></a>
#### 2. Verwenden Sie den Wert aus der Zeichenfolge, die an ein kompatibles Skript übergeben wurde. - Skriptfunktion

**Parameter und Ablauf:**

- Verwenden Sie den Wert aus der Zeichenfolge, die an ein kompatibles Skript übergeben wurde.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bookSerial = "0x40012345";
    UO.AddGate(bookSerial);
    return null;
}
```

<a name="uo-addgate-3-schreiben-sie-den-wert-in-die-laufzeitliste-addgate---skriptklasse"></a>
#### 3. Schreiben Sie den Wert in die Laufzeitliste AddGate. - Skriptklasse

**Parameter und Ablauf:**

- Schreiben Sie den Wert in die Laufzeitliste AddGate.
- Der Anruf speichert Kompatibilitätsdaten; Er benutzt das Buch nicht auf der Welt.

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
        RememberGateBook("0x40012345");
        return null;
    }

    void RememberGateBook(dynamic bookSerial)
    {
        UO.AddGate(bookSerial);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addgate-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-addgate-uoaddgatebookserial--uoaddgateany"></a>
#### `UO.AddGate(bookSerial)` — `UO.AddGate(Any)`

**Parameter:** `bookSerial` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-1#helper-1114d0aca126fde8).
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

<a name="uo-addrecall"></a>
## UO.AddRecall

[Українська](UO-Topic-magic#uoaddrecall) · [Русский](RU-UO-Topic-magic#uoaddrecall) · [English](EN-UO-Topic-magic#uoaddrecall) · [Deutsch](DE-UO-Topic-magic#uoaddrecall) · [Français](FR-UO-Topic-magic#uoaddrecall) · [Italiano](IT-UO-Topic-magic#uoaddrecall) · [Español](ES-UO-Topic-magic#uoaddrecall) · [繁體中文](ZH-TW-UO-Topic-magic#uoaddrecall) · [日本語](JA-UO-Topic-magic#uoaddrecall) · [한국어](KO-UO-Topic-magic#uoaddrecall)

<a name="uo-addrecall-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddRecall(object? bookSerial);
```

<a name="uo-addrecall-parameter"></a>
### Parameter

- `bookSerial` ist ein Bezeichnerwert, den das kompatible Skript als Legacy-Listeneintrag speichert. Die Laufzeit serialisiert den übergebenen Wert in einen String.

<a name="uo-addrecall-rückgabewert"></a>
### Rückgabewert

`void`. Der Anruf gibt kein Ergebnis zurück und bestätigt nicht das Vorhandensein des Buches.

<a name="uo-addrecall-verhalten"></a>
### Verhalten

- Der Wert wird zur Liste `AddRecall` des aktuellen Laufzeitstatus hinzugefügt. In ClassicUO sendet diese Kompatibilitätsliste selbst keine Spielbefehle und verfügt nicht über einen dokumentierten öffentlichen Getter zum Lesen.

<a name="uo-addrecall-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-addrecall-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddRecall");
UO.AddRecall("0x40012345");
```

<a name="uo-addrecall-1-speichern-sie-den-wert-als-kompatibilitätsdaten-führen-sie-recall-nicht-aus---direktes-drehbuch"></a>
#### 1. Speichern Sie den Wert als Kompatibilitätsdaten, führen Sie Recall nicht aus. - direktes Drehbuch

**Parameter und Ablauf:**

- Speichern Sie den Wert als Kompatibilitätsdaten, führen Sie Recall nicht aus.

```csharp
UO.AddRecall("0x40012345");
```

<a name="uo-addrecall-2-übergeben-sie-den-bezeichner-über-eine-string-variable---skriptfunktion"></a>
#### 2. Übergeben Sie den Bezeichner über eine String-Variable. - Skriptfunktion

**Parameter und Ablauf:**

- Übergeben Sie den Bezeichner über eine String-Variable.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bookSerial = "0x40012345";
    UO.AddRecall(bookSerial);
    return null;
}
```

<a name="uo-addrecall-3-jeder-aufruf-fügt-einen-separaten-eintrag-zu-addrecall-der-aktuellen-laufzeit-hinzu---skriptklasse"></a>
#### 3. Jeder Aufruf fügt einen separaten Eintrag zu AddRecall der aktuellen Laufzeit hinzu. - Skriptklasse

**Parameter und Ablauf:**

- Jeder Aufruf fügt einen separaten Eintrag zu AddRecall der aktuellen Laufzeit hinzu.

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
        UO.AddRecall("0x40012345");
        UO.AddRecall("0x40012346");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addrecall-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-addrecall-uoaddrecallbookserial--uoaddrecallany"></a>
#### `UO.AddRecall(bookSerial)` — `UO.AddRecall(Any)`

**Parameter:** `bookSerial` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-B#helper-b5b1904f13e472a5).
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

<a name="uo-cast"></a>
## UO.Cast

[Українська](UO-Topic-magic#uocast-1) · [Русский](RU-UO-Topic-magic#uocast-1) · [English](EN-UO-Topic-magic#uocast-1) · [Deutsch](DE-UO-Topic-magic#uocast-1) · [Français](FR-UO-Topic-magic#uocast-1) · [Italiano](IT-UO-Topic-magic#uocast-1) · [Español](ES-UO-Topic-magic#uocast-1) · [繁體中文](ZH-TW-UO-Topic-magic#uocast-1) · [日本語](JA-UO-Topic-magic#uocast-1) · [한국어](KO-UO-Topic-magic#uocast-1)

<a name="uo-cast-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Cast(object? spellName);
```

Fordert die Verwendung eines Zauberspruchs mit Namen an. Genau ein Parameter: spellName, zum Beispiel UO.Cast("Heal"). Das Ziel wird separat ausgewählt: mit der Maus über das erscheinende Fadenkreuz oder über WaitTargetObject vor Cast. Das Akzeptieren einer Anfrage bestätigt keinen erfolgreichen Effekt.

<a name="uo-cast-parameter"></a>
### Parameter

- `spellName` – Erforderliche Zeile – der englische Name des Zaubers in Anführungszeichen: „Heal“, „Cure“, „Greater Heal“. Namen werden nicht zusammen mit der Schnittstelle übersetzt. Das Wörterbuch erkennt auch integrierte Aliase und Buchstabierwörter. Die numerischen Werte ID, einschließlich der Zeichenfolge „29“, Ziel, Entfernung, Bekanntheit, maxZ und Warten sind keine Cast-Parameter. [Alle Namen und Schulen](DE-Spell-Catalog).

<a name="uo-cast-rückgabewert"></a>
### Rückgabewert

int: 1/true – der Client hat die Anfrage angenommen; 0/false – der Name wird nicht erkannt oder die Anfrage wird lokal abgelehnt. Sie können if UO.Cast("Heal") { ... } schreiben oder mit 1/true vergleichen. Dabei handelt es sich nicht um ID-Zauber oder Heilungs-/Schadensnachweise. Ein fehlendes oder zusätzliches Argument verursacht einen Fehler. Der Befehl erwartet nicht das Zielen und die Vollendung des Zaubers.

<a name="uo-cast-verhalten"></a>
### Verhalten

- Einzelform: UO.Cast(spellName). Es gibt keine zweiten oder nachfolgenden Argumente. Die Suche nach einem Ziel, das Vorbereiten einer Antwort, das Warten und das Löschen werden durch separate Befehle ausgeführt.
- Um manuell auszuwählen, löschen Sie Ihre vorherige Warteschlange CancelWaitTarget, rufen Sie Cast auf und klicken Sie mit dem Fadenkreuz auf das gewünschte Objekt. Cast selbst löscht die Warteschlange nicht: Das Skript hätte es im Voraus vorbereiten können.
- Rufen Sie für ein automatisches Ziel zuerst WaitTargetObject(serial/alias) und dann Cast(name) auf. Mit diesem Befehl können Sie auf das schnelle Ziel des Servers reagieren. Bereiten Sie für Zauber ohne Wirkungsbereich keine Antwort vor.
- Der Server bestimmt die Verfügbarkeit, Ressourcen, gültiges Ziel, Reichweite und Wirkung des Zaubers. Ein positives Ergebnis bestätigt lediglich die lokale Annahme der Anfrage.
- Die vorbereitete Warteschlange bleibt möglicherweise unbeaufsichtigt, wenn der Server ausfällt. Entfernen Sie es CancelWaitTarget nach einer begrenzten Wartezeit oder einem lokalen Fehler. Führen Sie keine anderen Skripte parallel zum Ziel aus.
- Eine akzeptierte Anfrage aktualisiert TicksSpell. Cast wartet nicht auf Animation, Heilung oder Veränderung HP. Der Katalog ID erläutert das interne Protokoll, ersetzt jedoch nicht den Namen im Argument.

<a name="uo-cast-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-cast-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Cast("Cure");
UO.Print("Cast: " + Convert.ToString(result));
```

<a name="uo-cast-1-abhilfe-ziel-mit-der-maus-auswählen--direktes-skript"></a>
#### 1. Abhilfe: Ziel mit der Maus auswählen – direktes Skript

**Parameter und Ablauf:**

- Heilung ist das einzige Argument für Cast. Wählen Sie nach dem Start den Charakter mit dem Spielvisier aus. Überprüfen Sie den Serverausfall und das Ergebnis im Spiel.

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-cast-2-heilen-separates-ziel-für-sich-selbst--skriptfunktion"></a>
#### 2. Heilen: Separates Ziel für sich selbst – Skriptfunktion

**Parameter und Ablauf:**

- self – Argument WaitTargetObject; Heilen ist das einzige Argument für Cast. 3000 – drei Sekunden zum Zielen in diesem Beispiel, keine Garantie für den Abschluss der Heilung. Löscht abschließend die verbleibende Antwort und bei einem Fehler.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject("self");
        if (Truth(UO.Cast("Heal")))
        {
            await Delay(3000);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-cast-3-volle-funktion-für-ausgewählte-verbündete--szenarioklasse"></a>
#### 3. Volle Funktion für ausgewählte Verbündete – Szenarioklasse

**Parameter und Ablauf:**

- spellName, Ziel, cleanupDelayMs – Parameter Ihrer Funktion CastAtObject, keine Überladung UO.Cast. Intern akzeptiert Cast nur spellName. ASC wandelt die Zeichenfolge ID in eine Zahl um; 4000 – Verzögerung beim Löschen der Warteschlange. true bedeutet die Annahme der Anfrage, nicht den Erfolg der Behandlung.

<a name="uo-cast-zauber--zauber"></a>
### Zauber / Zauber

[Zauber/Zauber](DE-Spell-Catalog)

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
        var target = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(await CastAtObject("Greater Heal", target, 4000)))
        {
            UO.Print("Request sent; verify healing in the game");
        }

        return null;
    }

    async Task<dynamic> CastAtObject(dynamic spellName, dynamic target, dynamic cleanupDelayMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(target <= 0) || !(Truth(UO.Exists(target))))
        {
            return false;
        }

        dynamic accepted = false;
        UO.CancelWaitTarget();
        try
        {
            UO.WaitTargetObject(target);
            accepted = UO.Cast(spellName);
            if (Truth(accepted))
            {
                await Delay(cleanupDelayMs);
            }
        }
        finally
        {
            UO.CancelWaitTarget();
        }

        return accepted;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-cast-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-cast-uocastspellname--uocaststring"></a>
#### `UO.Cast(spellName)` — `UO.Cast(String)`

**Parameter:** `spellName` (String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Cast`](DE-Runtime-Helpers-F#helper-fc74e9e407031700).
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](DE-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Cast: use one spell name, for example UO.Cast(\"Heal\").")`.
- [`InjectionScript.Runtime.InjectionApiUO.CastCore`](DE-Runtime-Helpers-0#helper-03658929093ca8af): `CastCore(spellName)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Cast(string spellName)

        {

            if (NumberConversions.TryStr2Int((spellName ?? string.Empty).Trim(), out _))

            {

                SystemMessage("UO.Cast: use one spell name, for example UO.Cast(\"Heal\").");

                return 0;

            }

            return CastCore(spellName) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-castability"></a>
## UO.CastAbility

[Українська](UO-Topic-magic#uocastability) · [Русский](RU-UO-Topic-magic#uocastability) · [English](EN-UO-Topic-magic#uocastability) · [Deutsch](DE-UO-Topic-magic#uocastability) · [Français](FR-UO-Topic-magic#uocastability) · [Italiano](IT-UO-Topic-magic#uocastability) · [Español](ES-UO-Topic-magic#uocastability) · [繁體中文](ZH-TW-UO-Topic-magic#uocastability) · [日本語](JA-UO-Topic-magic#uocastability) · [한국어](KO-UO-Topic-magic#uocastability)

<a name="uo-castability-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.CastAbility(object? abilityId);
```

Schaltet die aktuell ausgewählte Fähigkeit der aktuellen Waffe über UseAbility um: Durch erneutes Aufrufen einer bereits ausgewählten Fähigkeit wird diese deaktiviert.

<a name="uo-castability-parameter"></a>
### Parameter

- `abilityId` – Fähigkeitsname oder Zahlenfolge, aufgelöst durch ResolveClassicUOAbilityId; der unbekannte Wert ergibt 0.

<a name="uo-castability-rückgabewert"></a>
### Rückgabewert

int 1 – der Client hat die aktuelle primäre/sekundäre Fähigkeit aufgerufen; 0 – kein Charakter, unbekannt ID oder die Fähigkeit passt nicht zur aktuellen Waffe.

<a name="uo-castability-verhalten"></a>
### Verhalten

- 1 beschreibt die Annahme einer Client-Anfrage und nicht einen erfolgreichen Treffer oder eine Abschreibung von Ressourcen durch den Server. ID, das nicht die aktuelle primäre/sekundäre Fähigkeit ist, gibt 0 zurück, selbst wenn es sich im Verzeichnis befindet.
- GameActions.UsePrimaryAbility/UseSecondaryAbility Überprüfen Sie das 0x80-Bit. Wenn das Bit deaktiviert ist, deaktivieren Sie die andere Option und senden Sie die ausgewählte Fähigkeit. Wenn die Funktion bereits aktiviert ist, senden Sie zum Deaktivieren ID 0. Dann wird das Bit umgeschaltet. Die Rückgabe von 1 bestätigt den Anruf an diesen Client-Zweig, einschließlich des Herunterfahrens.

<a name="uo-castability-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-castability-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.CastAbility(UO.GetAbilityID("Armor Ignore"));
UO.Print("CastAbility: " + Convert.ToString(result));
```

<a name="uo-castability-1-fähigkeitsname-auflösen--direktes-skript"></a>
#### 1. Fähigkeitsname auflösen – Direktes Skript

**Parameter und Ablauf:**

- Die Verfügbarkeit im Katalog ist unabhängig vom Waffen-Matching.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
if (Truth(id > 0))
{
    var accepted = UO.CastAbility(id);
    UO.Print(Convert.ToString(accepted));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-castability-2-call-by-name--skriptfunktion"></a>
#### 2. Call by Name – Skriptfunktion

**Parameter und Ablauf:**

- Der Name wird zu ID aufgelöst und mit der aktuellen Waffe verglichen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var accepted = UO.CastAbility("Armor Ignore");
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

<a name="uo-castability-3-ungültige-id--skriptklasse"></a>
#### 3. Ungültige ID – Skriptklasse

**Parameter und Ablauf:**

- Null liegt außerhalb des Verzeichnisses und gibt ohne Aktivierung 0 zurück.

<a name="uo-castability-zauber--zauber"></a>
### Zauber / Zauber

[Zauber/Zauber](DE-Spell-Catalog)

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
        var accepted = UO.CastAbility(0);
        UO.Print(Convert.ToString(accepted));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-castability-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-castability-uocastabilityabilityid--uocastabilityinteger"></a>
#### `UO.CastAbility(abilityId)` — `UO.CastAbility(Integer)`

**Parameter:** `abilityId` (Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](DE-Runtime-Helpers-4#helper-44a32e59a82edc3f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](DE-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(int abilityId) => bridge.UseAbility(abilityId);
```

<a name="uo-castability-uocastabilityabilityid--uocastabilitystring"></a>
#### `UO.CastAbility(abilityId)` — `UO.CastAbility(String)`

**Parameter:** `abilityId` (Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UseAbility`](DE-Runtime-Helpers-1#helper-1fe1ff4b641f859e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ResolveAbility`](DE-Runtime-Helpers-3#helper-3d375a1f8be97ca8): `bridge.ResolveAbility(abilityName)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseAbility`](DE-Runtime-Helpers-6#helper-64cbbf3b72112897): `bridge.UseAbility(abilityId)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int UseAbility(string abilityName)

        {

            int abilityId = bridge.ResolveAbility(abilityName);

            return abilityId > 0 ? bridge.UseAbility(abilityId) : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-casttoobject"></a>
## UO.CastToObject

[Українська](UO-Topic-magic#uocasttoobject-1) · [Русский](RU-UO-Topic-magic#uocasttoobject-1) · [English](EN-UO-Topic-magic#uocasttoobject-1) · [Deutsch](DE-UO-Topic-magic#uocasttoobject-1) · [Français](FR-UO-Topic-magic#uocasttoobject-1) · [Italiano](IT-UO-Topic-magic#uocasttoobject-1) · [Español](ES-UO-Topic-magic#uocasttoobject-1) · [繁體中文](ZH-TW-UO-Topic-magic#uocasttoobject-1) · [日本語](JA-UO-Topic-magic#uocasttoobject-1) · [한국어](KO-UO-Topic-magic#uocasttoobject-1)

<a name="uo-casttoobject-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.CastToObject(object? spellName, object? objID);
```

Platziert ein wartendes Objekt als Ziel und sendet einen Zauber mit Namen oder Nummer ID.

<a name="uo-casttoobject-parameter"></a>
### Parameter

- `spellName` - string mit dem Namen des Zauberspruchs, einschließlich Unterstrich anstelle eines Leerzeichens, oder einer Zahl ID für Brücke.Cast.
- `objID` – Seriennummer des Objekts oder unterstützter Name von self/backpack/lasttarget/saved object; Numerische Zeichenfolgen und 0x-Zeichenfolgen werden zur Laufzeit aufgelöst.

<a name="uo-casttoobject-rückgabewert"></a>
### Rückgabewert

int/boolean result 1 – der Client hat die Cast-Anfrage akzeptiert; 0 – Anfrage abgelehnt. Der Erfolg des Zaubers wird vom Server nicht bestätigt.

<a name="uo-casttoobject-verhalten"></a>
### Verhalten

- Die Zeichenfolgenform geht durch CastAtTarget; Die numerische Form setzt WaitTargetObject, dann Bridge.Cast. Wenn Cast fehlschlägt, wird das ausstehende Ziel abgebrochen. Bei der Annahme wird ticksSpell aktualisiert.
- Bridge lehnt nicht positives spellId, keine Verbindung und totes Zeichen ab. Der Timer markiert das Senden, nicht das Ende des Wurfs; Das Ergebnis der Auswirkung auf das Objekt hängt vom Server ab.

<a name="uo-casttoobject-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-casttoobject-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.CastToObject("Heal", "self");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-casttoobject-1-gönnen-sie-sich-etwas--direktes-drehbuch"></a>
#### 1. Gönnen Sie sich etwas – direktes Drehbuch

**Parameter und Ablauf:**

- Heal macht self zum Ziel des nächsten Server-Cursors.

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

<a name="uo-casttoobject-2-numerisch-id--skriptfunktion"></a>
#### 2. Numerisch ID – Skriptfunktion

**Parameter und Ablauf:**

- Die numerische Form übergibt ID 4 an den Client; 1 bedeutet das Senden einer Anfrage.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var accepted = UO.CastToObject(4, UO.Self());
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

<a name="uo-casttoobject-3-überprüfen-sie-das-ausgewählte-objekt--skriptklasse"></a>
#### 3. Überprüfen Sie das ausgewählte Objekt – Skriptklasse

**Parameter und Ablauf:**

- Eine lokale Existenzprüfung hilft, die Verwendung des fehlenden lasttarget zu vermeiden.

<a name="uo-casttoobject-zauber--zauber"></a>
### Zauber / Zauber

[Zauber/Zauber](DE-Spell-Catalog)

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
        var target = UO.LastTarget();
        if (Truth(UO.Exists(target)))
        {
            var accepted = UO.CastToObject("Greater Heal", target);
            UO.Print(Convert.ToString(accepted));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-casttoobject-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-casttoobject-uocasttoobjectspellname-objid--uocasttoobjectanyany"></a>
#### `UO.CastToObject(spellName, objID)` — `UO.CastToObject(Any,Any)`

**Parameter:** `spellName` (Any), `objID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-D#helper-dead15661a0b61b8).
- [`InjectionScript.Runtime.InjectionApiUO.CastAtTarget`](DE-Runtime-Helpers-3#helper-3355be612a124ba3): `CastAtTarget(arguments[0], arguments[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](DE-Runtime-Helpers-0#helper-07761552562c6d2e): `WaitTargetObject(Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Cast`](DE-Runtime-Helpers-3#helper-3ca1db594292222e): `bridge.Cast(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](DE-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CancelTarget`](DE-Runtime-Helpers-9#helper-9022a5fcc749b807): `bridge.CancelTarget()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "casttoobject":

                    if (arguments[0].Kind == InjectionValueKind.String)

                        return CastAtTarget(arguments[0], arguments[1]) != 0 ? InjectionValue.True : InjectionValue.False;



                    WaitTargetObject(Arg(1));

                    int castAccepted = bridge.Cast(Arg(0));

                    if (castAccepted != 0)

                    {

                        ticksSpell = Timer();

                        return InjectionValue.True;

                    }



                    bridge.CancelTarget();

                    return InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-isactivespellability"></a>
## UO.IsActiveSpellAbility

[Українська](UO-Topic-magic#uoisactivespellability) · [Русский](RU-UO-Topic-magic#uoisactivespellability) · [English](EN-UO-Topic-magic#uoisactivespellability) · [Deutsch](DE-UO-Topic-magic#uoisactivespellability) · [Français](FR-UO-Topic-magic#uoisactivespellability) · [Italiano](IT-UO-Topic-magic#uoisactivespellability) · [Español](ES-UO-Topic-magic#uoisactivespellability) · [繁體中文](ZH-TW-UO-Topic-magic#uoisactivespellability) · [日本語](JA-UO-Topic-magic#uoisactivespellability) · [한국어](KO-UO-Topic-magic#uoisactivespellability)

<a name="uo-isactivespellability-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.IsActiveSpellAbility(object? spellName);
```

Überprüft, ob der Server den aktiven Status der ausgewählten Fähigkeit/des ausgewählten Zaubers gemeldet hat. Nützlich vor der Reaktivierung einer kanalisierten Fähigkeit. Es schaltet nichts ein, wirkt nicht und wählt kein Ziel aus.

<a name="uo-isactivespellability-parameter"></a>
### Parameter

- `spellName` – Der einzige erforderliche Parameter: ein englischer Name aus dem Zauberkatalog oder das ganze ID. „Selbstvertrauen“ und 402 stehen beispielsweise für denselben Bushido-Zauber. Der Fall ist nicht wichtig; Unterstriche im Namen werden durch Leerzeichen ersetzt. Auch der Zahlenstrahl wird erkannt. Übergeben Sie nicht den Charakter ID, die Gegenstands- oder Fertigkeitsnummer type.

<a name="uo-isactivespellability-rückgabewert"></a>
### Rückgabewert

int: 1 – der Server hat den aktiven Status dieses ID gemeldet; 0 – es gibt derzeit keinen solchen aktiven Zustand. Überprüfen Sie in C# das numerische Ergebnis: if (UO.IsActiveSpellAbility(402) != 0) { ... }. Dies ist ein logisches Zeichen, nicht die Anzahl, Zeit oder das Ergebnis des letzten Wurfs. Unbekannter Name, ID außerhalb von 1…65535 und kein resultierender Zustand ergeben auch 0.

<a name="uo-isactivespellability-verhalten"></a>
### Verhalten

- Die Liste aktualisiert das Serverpaket 0xBF/0x25: Durch Aktivieren wird ID hinzugefügt, durch Deaktivieren wird es entfernt. Funktioniert ohne Grafikfenster und ohne Zaubertaste auf dem Bildschirm. Das Schließen eines Fensters speichert den Zustand; Durch das Unterbrechen der Verbindung wird die Verbindung gelöscht. Die Antwort auf 0 beweist nicht, dass der Charakter nicht in der Lage ist, den Zauber zu wirken. Der Server sollte diesen Status senden; Dies ist keine universelle Prüfung für alle Buffs. Für sofortige Heilung/Rückruf bestätigt ein solches Beispiel keinen erfolgreichen Zauber. Die Dauer des Zaubers, das verbleibende Mana, die Verfügbarkeit und der Erfolg werden durch diesen Befehl nicht bestimmt.

<a name="uo-isactivespellability-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-isactivespellability-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.IsActiveSpellAbility(402);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-isactivespellability-1-statusprüfung-mit-id--direktskript"></a>
#### 1. Statusprüfung mit ID – Direktskript

**Parameter und Ablauf:**

- 402 - ID Selbstvertrauen. Die aktive Variable enthält entweder 1 oder 0; true entspricht hier 1. Die Nachricht beschreibt den empfangenen Status, nicht das Ergebnis des Umwandlungsversuchs.

```csharp
var active = UO.IsActiveSpellAbility(402);
if (Truth(Truth(active) == true))
{
    UO.Print("Confidence is active");
}
else
{
    UO.Print("No active Confidence state received");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isactivespellability-2-aktive-fähigkeit-nicht-wiederholen--skriptfunktion"></a>
#### 2. Aktive Fähigkeit nicht wiederholen – Skriptfunktion

**Parameter und Ablauf:**

- „Selbstvertrauen“ – das gleiche ID 402. Cast akzeptiert nur den Namen. Die Anfrage wird einmal gesendet, wenn kein aktiver Status vorliegt; Es ist keine Garantie für den Erfolg auf dem Server. Führen Sie dieses Snippet nicht in einer schnellen Schleife aus. Die Serverantwort kann verzögert sein.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsActiveSpellAbility("Confidence") == 0))
    {
        UO.Cast("Confidence");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isactivespellability-3-warten-auf-bestätigung-mit-limit--skriptklasse"></a>
#### 3. Warten auf Bestätigung mit Limit – Skriptklasse

**Parameter und Ablauf:**

- buchstabieren – Name oder ID; erwartet – true zum Aktivieren, false zum Deaktivieren; timeoutMs – Wartelimit in Millisekunden. Main wartet bis 500 ms mit Prüfungen alle 25 ms und führt nichts aus. Die Funktion gibt true zurück, wenn eine Übereinstimmung vorliegt, andernfalls false. Dies ist eine begrenzte Erwartung eines lokalen Staates und kein Beweis für den Grund für seine Änderung. Die tatsächliche Zeit kann sich erhöhen, wenn das Skript angehalten oder unter Last ist.

<a name="uo-isactivespellability-zauber--zauber"></a>
### Zauber / Zauber

[Zauber/Zauber](DE-Spell-Catalog)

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
        if (Truth(WaitAbilityState("Confidence", true, 500)))
        {
            UO.Print("Active state received");
        }
        else
        {
            UO.Print("No active state before timeout");
        }

        return null;
    }

    dynamic WaitAbilityState(dynamic spell, dynamic expected, dynamic timeoutMs)
    {
        var elapsed = 0;
        while (Truth(elapsed < timeoutMs))
        {
            if (Truth((UO.IsActiveSpellAbility(spell) == 1) == expected))
            {
                return true;
            }

            UO.Wait(25);
            elapsed = elapsed + 25;
        }

        return Truth((UO.IsActiveSpellAbility(spell) == 1) == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-isactivespellability-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-isactivespellability-uoisactivespellabilityspellname--uoisactivespellabilityany"></a>
#### `UO.IsActiveSpellAbility(spellName)` — `UO.IsActiveSpellAbility(Any)`

**Parameter:** `spellName` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a0ef094f08888bdb).
- [`InjectionScript.Runtime.InjectionApiUO.ConvertSpellName`](DE-Runtime-Helpers-7#helper-7443d91d56d78e93): `ConvertSpellName(Text(0).Replace('_', ' '))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsActiveSpell`](DE-Runtime-Helpers-4#helper-44f3cc04fa63cc80): `bridge.IsActiveSpell(spellId.Value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "isactivespellability":

                {

                    int? spellId = arguments[0].Kind == InjectionValueKind.String

                        ? ConvertSpellName(Text(0).Replace('_', ' '))

                        : (int?)Arg(0);

                    return new InjectionValue(spellId.HasValue ? bridge.IsActiveSpell(spellId.Value) : 0);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ticksspell"></a>
## UO.TicksSpell

[Українська](UO-Topic-magic#uoticksspell) · [Русский](RU-UO-Topic-magic#uoticksspell) · [English](EN-UO-Topic-magic#uoticksspell) · [Deutsch](DE-UO-Topic-magic#uoticksspell) · [Français](FR-UO-Topic-magic#uoticksspell) · [Italiano](IT-UO-Topic-magic#uoticksspell) · [Español](ES-UO-Topic-magic#uoticksspell) · [繁體中文](ZH-TW-UO-Topic-magic#uoticksspell) · [日本語](JA-UO-Topic-magic#uoticksspell) · [한국어](KO-UO-Topic-magic#uoticksspell)

<a name="uo-ticksspell-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.TicksSpell();
```

Liest die gespeicherte Marke TicksSpell.

<a name="uo-ticksspell-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-ticksspell-rückgabewert"></a>
### Rückgabewert

int – markieren Sie UO.Timer in Zehntelsekunden ab Beginn der Laufzeit. 0 – die Marke wurde noch nicht gesetzt oder das Ereignis ist in der ersten Zehntelsekunde eingetreten; es handelt sich nicht um Millisekunden oder Kalenderzeit.

<a name="uo-ticksspell-verhalten"></a>
### Verhalten

- Gibt das Feld ticksSpell zurück. Es wird durch den erfolgreich akzeptierten Cast/CastAtTarget aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.
- UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Markierungen zwischen verschiedenen Laufzeiten werden nicht verglichen.

<a name="uo-ticksspell-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-ticksspell-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.TicksSpell();
UO.Print("TicksSpell: " + Convert.ToString(result));
```

<a name="uo-ticksspell-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest die gespeicherte Marke TicksSpell.

```csharp
var stamp = UO.TicksSpell();
UO.Print(stamp);
```

<a name="uo-ticksspell-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Gibt das Feld ticksSpell zurück. Es wird durch den erfolgreich akzeptierten Cast/CastAtTarget aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.TicksSpell();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksspell-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Markierungen zwischen verschiedenen Laufzeiten werden nicht verglichen.

<a name="uo-ticksspell-zauber--zauber"></a>
### Zauber / Zauber

[Zauber/Zauber](DE-Spell-Catalog)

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
        var before = UO.TicksSpell();
        UO.Wait(250);
        var after = UO.TicksSpell();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ticksspell-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-ticksspell-uoticksspell--uoticksspell"></a>
#### `UO.TicksSpell()` — `UO.TicksSpell()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksSpell`](DE-Runtime-Helpers-0#helper-0f7ee75cbf4705e0).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int TicksSpell() => ticksSpell;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
