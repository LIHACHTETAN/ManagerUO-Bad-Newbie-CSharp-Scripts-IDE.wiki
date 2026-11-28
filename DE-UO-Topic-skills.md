[Українська](UO-Topic-skills) · [Русский](RU-UO-Topic-skills) · [English](EN-UO-Topic-skills) · [Deutsch](DE-UO-Topic-skills) · [Français](FR-UO-Topic-skills) · [Italiano](IT-UO-Topic-skills) · [Español](ES-UO-Topic-skills) · [繁體中文](ZH-TW-UO-Topic-skills) · [日本語](JA-UO-Topic-skills) · [한국어](KO-UO-Topic-skills)

# Fähigkeiten

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Anwenden von Fertigkeiten, Lesen von Werten und Verwalten von Fertigkeitssperren. Der Name des Skills und die Verfügbarkeit der Aktion hängen von den vom Client/Server unterstützten Daten ab.

## Fähigkeiten: genaue Namen und Nummern

[Vollständigen Katalog und Beispiele öffnen](DE-Skill-Catalog)

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| UseSkill | [UO.UseSkill](DE-UO-Topic-skills#uo-useskill) |
| Skill Value | [UO.GetSkillValue](DE-UO-Topic-skills#uo-getskillvalue) · [UO.SkillVal](DE-UO-Topic-skills#uo-skillval) |
| Skill Current Value | [UO.GetSkillCurrentValue](DE-UO-Topic-skills#uo-getskillcurrentvalue) |
| Skill Cap | [UO.GetSkillCap](DE-UO-Topic-skills#uo-getskillcap) |
| Skill Locks | [UO.GetSkillLockState](DE-UO-Topic-skills#uo-getskilllockstate) · [UO.SetSkillLockState](DE-UO-Topic-skills#uo-setskilllockstate) |
| Tracking | [UO.Track](DE-UO-Topic-skills#uo-track) |
| Snooping | [UO.Snoop](DE-UO-Topic-skills#uo-snoop) |
| Stealth | [UO.StealthCnt](DE-UO-Topic-skills#uo-stealthcnt) · [UO.UseSkill](DE-UO-Topic-skills#uo-useskill) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Fähigkeiten

[UO.UseSkill](DE-UO-Topic-skills#uo-useskill) · [UO.GetSkillCap](DE-UO-Topic-skills#uo-getskillcap) · [UO.GetSkillCurrentValue](DE-UO-Topic-skills#uo-getskillcurrentvalue) · [UO.GetSkillValue](DE-UO-Topic-skills#uo-getskillvalue) · [UO.GetSkillLockState](DE-UO-Topic-skills#uo-getskilllockstate) · [UO.SetSkillLockState](DE-UO-Topic-skills#uo-setskilllockstate) · [UO.SkillLockState](DE-UO-Topic-skills#uo-skilllockstate) · [UO.SkillVal](DE-UO-Topic-skills#uo-skillval) · [UO.Track](DE-UO-Topic-skills#uo-track) · [UO.Snoop](DE-UO-Topic-skills#uo-snoop) · [UO.StealthCnt](DE-UO-Topic-skills#uo-stealthcnt) · [UO.TicksSkill](DE-UO-Topic-skills#uo-ticksskill)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.UseSkill

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-skills#uo-useskill)

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetSkillValue

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-skills#uo-getskillvalue)

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```

## Vollständige Befehlsreferenz

---

<a name="uo-getskillcap"></a>
## UO.GetSkillCap

[Українська](UO-Topic-skills#uo-getskillcap) · [Русский](RU-UO-Topic-skills#uo-getskillcap) · [English](EN-UO-Topic-skills#uo-getskillcap) · [Deutsch](DE-UO-Topic-skills#uo-getskillcap) · [Français](FR-UO-Topic-skills#uo-getskillcap) · [Italiano](IT-UO-Topic-skills#uo-getskillcap) · [Español](ES-UO-Topic-skills#uo-getskillcap) · [繁體中文](ZH-TW-UO-Topic-skills#uo-getskillcap) · [日本語](JA-UO-Topic-skills#uo-getskillcap) · [한국어](KO-UO-Topic-skills#uo-getskillcap)

<a name="uo-getskillcap-c-signaturen"></a>
### C#-Signaturen

```csharp
double UO.GetSkillCap(object? skillName);
```

Liest das vom Server empfangene Skill-Limit.

<a name="uo-getskillcap-parameter"></a>
### Parameter

- `skillName` – Erforderlicher Skill: ein Name aus den Kundendaten, wie „Mining“ oder „Animal Lore“, oder ein Dezimalindex von 0 bis Skills.Length−1, Zahl oder String. Die Groß-/Kleinschreibung des Namens ist nicht wichtig, nachfolgende Leerzeichen werden entfernt, _ wird durch ein Leerzeichen ersetzt. Der Index ist nicht der ID des Subjekts oder der Index von 1. Eine Zahlenfolge bedeutet immer einen Index.

<a name="uo-getskillcap-rückgabewert"></a>
### Rückgabewert

double (Double) – Fertigkeitspunkte in Schritten von 0,1, zum Beispiel 95,1, nicht 951. Das Feld CapFixed wird durch 10 direkt in das Double geteilt. 0 bedeutet keine Fertigkeit oder keinen Charakter/Fähigkeit. Das Ergebnis ist nicht bool. Legacy SkillVal/BaseVal haben einen anderen Maßstab – mischen Sie diese Familien nicht.

<a name="uo-getskillcap-verhalten"></a>
### Verhalten

- Das Lesen erfolgt über Invoke im Spielthread basierend auf den bereits empfangenen Daten; Netzwerkpakete werden nicht gesendet. Die Fertigkeit wird nicht genutzt oder trainiert. Zwei Anfragen – zwei separate Snapshots.
- Erforderlicher Skill: ein Name aus den Kundendaten, wie zum Beispiel „Mining“ oder „Animal Lore“, oder ein Dezimalindex von 0 bis Skills.Length−1, Zahl oder String. Die Groß-/Kleinschreibung des Namens ist nicht wichtig, nachfolgende Leerzeichen werden entfernt, _ wird durch ein Leerzeichen ersetzt. Der Index ist nicht der ID des Subjekts oder der Index von 1. Eine Zahlenfolge bedeutet immer einen Index.
- ExecuteClientApiCompatibility wählt den Befehlszweig aus. Text liest die Fertigkeitsauswahl, Arg liest die numerischen Zahlen und Modi. Bei einem nicht konvertierbaren Argument kann der Aufruf mit einem Konvertierungsfehler fehlschlagen.

<a name="uo-getskillcap-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getskillcap-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetSkillCap("Mining");
UO.Print("GetSkillCap: " + Convert.ToString(result));
```

<a name="uo-getskillcap-1-lesen-und-ausgeben--direktes-skript"></a>
#### 1. Lesen und ausgeben – direktes Skript

**Parameter und Ablauf:**

- Im Beispiel werden Selektor und bei der Aufnahme der Modus explizit angegeben. In der ersten Zeile wird eine Fertigkeit anhand des Namens oder ein Merkmal anhand der Nummer ausgewählt. Print zeigt nur das Ergebnis an.

```csharp
var selector = "Mining";
var value = UO.GetSkillCap(selector);
UO.Print(Convert.ToString(value));
```

<a name="uo-getskillcap-2-in-bedingung-oder-vergleich-anwenden--skriptfunktion"></a>
#### 2. In Bedingung oder Vergleich anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Als Beispiel dienen die Schwelle 95.1 und die Modi 0/1/2. −1 wird vor dem Ändern des Modus überprüft. Nach dem Schreiben wird nur die lokale Kopie gelesen; Es wird nicht darauf gewartet, dass der Server antwortet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillCap("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getskillcap-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der gesamte Hilfscode ist unter Main angegeben. Der Selektor wählt eine Fertigkeit/Eigenschaft aus, der Modus stellt den Aufnahmemodus ein. ReadValue/ReadMode gibt die ursprüngliche Nummer zurück; ApplyMode prüft die Argumente, führt die Aktion aus und gibt keinen Wert zurück. UO.Wait(1000) trennt im Lesebeispiel zwei Bilder.

<a name="uo-getskillcap-fähigkeiten"></a>
### Fähigkeiten

[Fähigkeiten](DE-Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillCap(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getskillcap-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getskillcap-uogetskillcapskillname--uogetskillcapany"></a>
#### `UO.GetSkillCap(skillName)` — `UO.GetSkillCap(Any)`

**Parameter:** `skillName` (Any)

**Ergebnis:** `double` / `Decimal`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-41bd3a14bc8cc243).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](DE-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getskillcap": return new InjectionValue(bridge.GetSkillValue(Text(0), false, true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getskillcurrentvalue"></a>
## UO.GetSkillCurrentValue

[Українська](UO-Topic-skills#uo-getskillcurrentvalue) · [Русский](RU-UO-Topic-skills#uo-getskillcurrentvalue) · [English](EN-UO-Topic-skills#uo-getskillcurrentvalue) · [Deutsch](DE-UO-Topic-skills#uo-getskillcurrentvalue) · [Français](FR-UO-Topic-skills#uo-getskillcurrentvalue) · [Italiano](IT-UO-Topic-skills#uo-getskillcurrentvalue) · [Español](ES-UO-Topic-skills#uo-getskillcurrentvalue) · [繁體中文](ZH-TW-UO-Topic-skills#uo-getskillcurrentvalue) · [日本語](JA-UO-Topic-skills#uo-getskillcurrentvalue) · [한국어](KO-UO-Topic-skills#uo-getskillcurrentvalue)

<a name="uo-getskillcurrentvalue-c-signaturen"></a>
### C#-Signaturen

```csharp
double UO.GetSkillCurrentValue(object? skillName);
```

Liest den effektiven Wert der Fertigkeit mit Modifikatoren.

<a name="uo-getskillcurrentvalue-parameter"></a>
### Parameter

- `skillName` – Erforderlicher Skill: ein Name aus den Kundendaten, wie „Mining“ oder „Animal Lore“, oder ein Dezimalindex von 0 bis Skills.Length−1, Zahl oder String. Die Groß-/Kleinschreibung des Namens ist nicht wichtig, nachfolgende Leerzeichen werden entfernt, _ wird durch ein Leerzeichen ersetzt. Der Index ist nicht der ID des Subjekts oder der Index von 1. Eine Zahlenfolge bedeutet immer einen Index.

<a name="uo-getskillcurrentvalue-rückgabewert"></a>
### Rückgabewert

double (Double) – Fertigkeitspunkte in Schritten von 0,1, zum Beispiel 95,1, nicht 951. Das Feld ValueFixed wird durch 10 direkt in das Double geteilt. 0 bedeutet keine Fertigkeit oder keinen Charakter/Fähigkeit. Das Ergebnis ist nicht bool. Legacy SkillVal/BaseVal haben einen anderen Maßstab – mischen Sie diese Familien nicht.

<a name="uo-getskillcurrentvalue-verhalten"></a>
### Verhalten

- Das Lesen erfolgt über Invoke im Spielthread basierend auf den bereits empfangenen Daten; Netzwerkpakete werden nicht gesendet. Die Fertigkeit wird nicht genutzt oder trainiert. Zwei Anfragen – zwei separate Snapshots.
- Erforderlicher Skill: ein Name aus den Kundendaten, wie zum Beispiel „Mining“ oder „Animal Lore“, oder ein Dezimalindex von 0 bis Skills.Length−1, Zahl oder String. Die Groß-/Kleinschreibung des Namens ist nicht wichtig, nachfolgende Leerzeichen werden entfernt, _ wird durch ein Leerzeichen ersetzt. Der Index ist nicht der ID des Subjekts oder der Index von 1. Eine Zahlenfolge bedeutet immer einen Index.
- ExecuteClientApiCompatibility wählt den Befehlszweig aus. Text liest die Fertigkeitsauswahl, Arg liest die numerischen Zahlen und Modi. Bei einem nicht konvertierbaren Argument kann der Aufruf mit einem Konvertierungsfehler fehlschlagen.

<a name="uo-getskillcurrentvalue-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getskillcurrentvalue-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetSkillCurrentValue("Mining");
UO.Print("GetSkillCurrentValue: " + Convert.ToString(result));
```

<a name="uo-getskillcurrentvalue-1-lesen-und-ausgeben--direktes-skript"></a>
#### 1. Lesen und ausgeben – direktes Skript

**Parameter und Ablauf:**

- Im Beispiel werden Selektor und bei der Aufnahme der Modus explizit angegeben. In der ersten Zeile wird eine Fertigkeit anhand des Namens oder ein Merkmal anhand der Nummer ausgewählt. Print zeigt nur das Ergebnis an.

```csharp
var selector = "Mining";
var value = UO.GetSkillCurrentValue(selector);
UO.Print(Convert.ToString(value));
```

<a name="uo-getskillcurrentvalue-2-in-bedingung-oder-vergleich-anwenden--skriptfunktion"></a>
#### 2. In Bedingung oder Vergleich anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Als Beispiel dienen die Schwelle 95.1 und die Modi 0/1/2. −1 wird vor dem Ändern des Modus überprüft. Nach dem Schreiben wird nur die lokale Kopie gelesen; Es wird nicht darauf gewartet, dass der Server antwortet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillCurrentValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getskillcurrentvalue-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der gesamte Hilfscode ist unter Main angegeben. Der Selektor wählt eine Fertigkeit/Eigenschaft aus, der Modus stellt den Aufnahmemodus ein. ReadValue/ReadMode gibt die ursprüngliche Nummer zurück; ApplyMode prüft die Argumente, führt die Aktion aus und gibt keinen Wert zurück. UO.Wait(1000) trennt im Lesebeispiel zwei Bilder.

<a name="uo-getskillcurrentvalue-fähigkeiten"></a>
### Fähigkeiten

[Fähigkeiten](DE-Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillCurrentValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getskillcurrentvalue-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getskillcurrentvalue-uogetskillcurrentvalueskillname--uogetskillcurrentvalueany"></a>
#### `UO.GetSkillCurrentValue(skillName)` — `UO.GetSkillCurrentValue(Any)`

**Parameter:** `skillName` (Any)

**Ergebnis:** `double` / `Decimal`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-1#helper-1cc8aa1bae70065b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](DE-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), true, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getskillcurrentvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), true, false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getskilllockstate"></a>
## UO.GetSkillLockState

[Українська](UO-Topic-skills#uo-getskilllockstate) · [Русский](RU-UO-Topic-skills#uo-getskilllockstate) · [English](EN-UO-Topic-skills#uo-getskilllockstate) · [Deutsch](DE-UO-Topic-skills#uo-getskilllockstate) · [Français](FR-UO-Topic-skills#uo-getskilllockstate) · [Italiano](IT-UO-Topic-skills#uo-getskilllockstate) · [Español](ES-UO-Topic-skills#uo-getskilllockstate) · [繁體中文](ZH-TW-UO-Topic-skills#uo-getskilllockstate) · [日本語](JA-UO-Topic-skills#uo-getskilllockstate) · [한국어](KO-UO-Topic-skills#uo-getskilllockstate)

<a name="uo-getskilllockstate-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetSkillLockState(object? skillName);
```

Liest den lokalen Skill-Änderungsmodus.

<a name="uo-getskilllockstate-parameter"></a>
### Parameter

- `skillName` – Erforderlicher Skill: ein Name aus den Kundendaten, wie „Mining“ oder „Animal Lore“, oder ein Dezimalindex von 0 bis Skills.Length−1, Zahl oder String. Die Groß-/Kleinschreibung des Namens ist nicht wichtig, nachfolgende Leerzeichen werden entfernt, _ wird durch ein Leerzeichen ersetzt. Der Index ist nicht der ID des Subjekts oder der Index von 1. Eine Zahlenfolge bedeutet immer einen Index.

<a name="uo-getskilllockstate-rückgabewert"></a>
### Rückgabewert

int: 0 – erhöhen, 1 – verringern, 2 – blockieren. Dies ist ein Moduscode, nicht true/false. Für eine unbekannte Fähigkeit oder einen fehlenden Charakter wird −1 zurückgegeben.

<a name="uo-getskilllockstate-verhalten"></a>
### Verhalten

- Das Lesen erfolgt über Invoke im Spielthread basierend auf den bereits empfangenen Daten; Netzwerkpakete werden nicht gesendet. Die Fertigkeit wird nicht genutzt oder trainiert. Zwei Anfragen – zwei separate Snapshots.
- Erforderlicher Skill: ein Name aus den Kundendaten, wie zum Beispiel „Mining“ oder „Animal Lore“, oder ein Dezimalindex von 0 bis Skills.Length−1, Zahl oder String. Die Groß-/Kleinschreibung des Namens ist nicht wichtig, nachfolgende Leerzeichen werden entfernt, _ wird durch ein Leerzeichen ersetzt. Der Index ist nicht der ID des Subjekts oder der Index von 1. Eine Zahlenfolge bedeutet immer einen Index.
- ExecuteClientApiCompatibility wählt den Befehlszweig aus. Text liest die Fertigkeitsauswahl, Arg liest die numerischen Zahlen und Modi. Bei einem nicht konvertierbaren Argument kann der Aufruf mit einem Konvertierungsfehler fehlschlagen.

<a name="uo-getskilllockstate-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getskilllockstate-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetSkillLockState("Mining");
UO.Print("GetSkillLockState: " + Convert.ToString(result));
```

<a name="uo-getskilllockstate-1-lesen-und-ausgeben--direktes-skript"></a>
#### 1. Lesen und ausgeben – direktes Skript

**Parameter und Ablauf:**

- Im Beispiel werden Selektor und bei der Aufnahme der Modus explizit angegeben. In der ersten Zeile wird eine Fertigkeit anhand des Namens oder ein Merkmal anhand der Nummer ausgewählt. Print zeigt nur das Ergebnis an.

```csharp
var selector = "Mining";
var mode = UO.GetSkillLockState(selector);
UO.Print(Convert.ToString(mode));
```

<a name="uo-getskilllockstate-2-in-bedingung-oder-vergleich-anwenden--skriptfunktion"></a>
#### 2. In Bedingung oder Vergleich anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Als Beispiel dienen die Schwelle 95.1 und die Modi 0/1/2. −1 wird vor dem Ändern des Modus überprüft. Nach dem Schreiben wird nur die lokale Kopie gelesen; Es wird nicht darauf gewartet, dass der Server antwortet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var mode = UO.GetSkillLockState("Mining");
    if (Truth(mode == 2))
    {
        UO.Print("Locked");
    }
    else
    {
        if (Truth(mode == -1))
        {
            UO.Print("Unknown selector");
        }
        else
        {
            UO.Print("Mode: " + Convert.ToString(mode));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getskilllockstate-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der gesamte Hilfscode ist unter Main angegeben. Der Selektor wählt eine Fertigkeit/Eigenschaft aus, der Modus stellt den Aufnahmemodus ein. ReadValue/ReadMode gibt die ursprüngliche Nummer zurück; ApplyMode prüft die Argumente, führt die Aktion aus und gibt keinen Wert zurück. UO.Wait(1000) trennt im Lesebeispiel zwei Bilder.

<a name="uo-getskilllockstate-fähigkeiten"></a>
### Fähigkeiten

[Fähigkeiten](DE-Skill-Catalog)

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
        var before = ReadMode("Mining");
        await Delay(1000);
        var after = ReadMode("Mining");
        UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        return null;
    }

    dynamic ReadMode(dynamic selector)
    {
        return UO.GetSkillLockState(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getskilllockstate-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getskilllockstate-uogetskilllockstateskillname--uogetskilllockstateany"></a>
#### `UO.GetSkillLockState(skillName)` — `UO.GetSkillLockState(Any)`

**Parameter:** `skillName` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-e84fb89f2c16a4fe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillLockState`](DE-Runtime-Helpers-B#helper-b47b0bdf8849fe10): `bridge.GetSkillLockState(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getskilllockstate": return new InjectionValue(bridge.GetSkillLockState(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getskillvalue"></a>
## UO.GetSkillValue

[Українська](UO-Topic-skills#uo-getskillvalue) · [Русский](RU-UO-Topic-skills#uo-getskillvalue) · [English](EN-UO-Topic-skills#uo-getskillvalue) · [Deutsch](DE-UO-Topic-skills#uo-getskillvalue) · [Français](FR-UO-Topic-skills#uo-getskillvalue) · [Italiano](IT-UO-Topic-skills#uo-getskillvalue) · [Español](ES-UO-Topic-skills#uo-getskillvalue) · [繁體中文](ZH-TW-UO-Topic-skills#uo-getskillvalue) · [日本語](JA-UO-Topic-skills#uo-getskillvalue) · [한국어](KO-UO-Topic-skills#uo-getskillvalue)

<a name="uo-getskillvalue-c-signaturen"></a>
### C#-Signaturen

```csharp
double UO.GetSkillValue(object? skillName);
```

Liest den Basiswert der Fertigkeit ohne Modifikatoren.

<a name="uo-getskillvalue-parameter"></a>
### Parameter

- `skillName` – Erforderlicher Skill: ein Name aus den Kundendaten, wie „Mining“ oder „Animal Lore“, oder ein Dezimalindex von 0 bis Skills.Length−1, Zahl oder String. Die Groß-/Kleinschreibung des Namens ist nicht wichtig, nachfolgende Leerzeichen werden entfernt, _ wird durch ein Leerzeichen ersetzt. Der Index ist nicht der ID des Subjekts oder der Index von 1. Eine Zahlenfolge bedeutet immer einen Index.

<a name="uo-getskillvalue-rückgabewert"></a>
### Rückgabewert

double (Double) – Fertigkeitspunkte in Schritten von 0,1, zum Beispiel 95,1, nicht 951. Das Feld BaseFixed wird durch 10 direkt in das Double geteilt. 0 bedeutet keine Fertigkeit oder keinen Charakter/Fähigkeit. Das Ergebnis ist nicht bool. Legacy SkillVal/BaseVal haben einen anderen Maßstab – mischen Sie diese Familien nicht.

<a name="uo-getskillvalue-verhalten"></a>
### Verhalten

- Das Lesen erfolgt über Invoke im Spielthread basierend auf den bereits empfangenen Daten; Netzwerkpakete werden nicht gesendet. Die Fertigkeit wird nicht genutzt oder trainiert. Zwei Anfragen – zwei separate Snapshots.
- Erforderlicher Skill: ein Name aus den Kundendaten, wie zum Beispiel „Mining“ oder „Animal Lore“, oder ein Dezimalindex von 0 bis Skills.Length−1, Zahl oder String. Die Groß-/Kleinschreibung des Namens ist nicht wichtig, nachfolgende Leerzeichen werden entfernt, _ wird durch ein Leerzeichen ersetzt. Der Index ist nicht der ID des Subjekts oder der Index von 1. Eine Zahlenfolge bedeutet immer einen Index.
- ExecuteClientApiCompatibility wählt den Befehlszweig aus. Text liest die Fertigkeitsauswahl, Arg liest die numerischen Zahlen und Modi. Bei einem nicht konvertierbaren Argument kann der Aufruf mit einem Konvertierungsfehler fehlschlagen.

<a name="uo-getskillvalue-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getskillvalue-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetSkillValue("Mining");
UO.Print("GetSkillValue: " + Convert.ToString(result));
```

<a name="uo-getskillvalue-1-lesen-und-ausgeben--direktes-skript"></a>
#### 1. Lesen und ausgeben – direktes Skript

**Parameter und Ablauf:**

- Im Beispiel werden Selektor und bei der Aufnahme der Modus explizit angegeben. In der ersten Zeile wird eine Fertigkeit anhand des Namens oder ein Merkmal anhand der Nummer ausgewählt. Print zeigt nur das Ergebnis an.

```csharp
var selector = "Mining";
var value = UO.GetSkillValue(selector);
UO.Print(Convert.ToString(value));
```

<a name="uo-getskillvalue-2-in-bedingung-oder-vergleich-anwenden--skriptfunktion"></a>
#### 2. In Bedingung oder Vergleich anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Als Beispiel dienen die Schwelle 95.1 und die Modi 0/1/2. −1 wird vor dem Ändern des Modus überprüft. Nach dem Schreiben wird nur die lokale Kopie gelesen; Es wird nicht darauf gewartet, dass der Server antwortet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetSkillLockState("Mining") >= 0))
    {
        var value = UO.GetSkillValue("Mining");
        if (Truth(value >= 95.1))
        {
            UO.Print("Value >= 95.1: " + Convert.ToString(value));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getskillvalue-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der gesamte Hilfscode ist unter Main angegeben. Der Selektor wählt eine Fertigkeit/Eigenschaft aus, der Modus stellt den Aufnahmemodus ein. ReadValue/ReadMode gibt die ursprüngliche Nummer zurück; ApplyMode prüft die Argumente, führt die Aktion aus und gibt keinen Wert zurück. UO.Wait(1000) trennt im Lesebeispiel zwei Bilder.

<a name="uo-getskillvalue-fähigkeiten"></a>
### Fähigkeiten

[Fähigkeiten](DE-Skill-Catalog)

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
        var before = ReadValue("Animal_Lore");
        await Delay(1000);
        var after = ReadValue("Animal Lore");
        UO.Print(Convert.ToString(after - before));
        return null;
    }

    dynamic ReadValue(dynamic selector)
    {
        return UO.GetSkillValue(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getskillvalue-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-getskillvalue-uogetskillvalueskillname--uogetskillvalueany"></a>
#### `UO.GetSkillValue(skillName)` — `UO.GetSkillValue(Any)`

**Parameter:** `skillName` (Any)

**Ergebnis:** `double` / `Decimal`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-5#helper-587fbf94ab7ebb1c).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetSkillValue`](DE-Runtime-Helpers-F#helper-fb34eeee9450033d): `bridge.GetSkillValue(Text(0), false, false)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "getskillvalue": return new InjectionValue(bridge.GetSkillValue(Text(0), false, false));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setskilllockstate"></a>
## UO.SetSkillLockState

[Українська](UO-Topic-skills#uo-setskilllockstate) · [Русский](RU-UO-Topic-skills#uo-setskilllockstate) · [English](EN-UO-Topic-skills#uo-setskilllockstate) · [Deutsch](DE-UO-Topic-skills#uo-setskilllockstate) · [Français](FR-UO-Topic-skills#uo-setskilllockstate) · [Italiano](IT-UO-Topic-skills#uo-setskilllockstate) · [Español](ES-UO-Topic-skills#uo-setskilllockstate) · [繁體中文](ZH-TW-UO-Topic-skills#uo-setskilllockstate) · [日本語](JA-UO-Topic-skills#uo-setskilllockstate) · [한국어](KO-UO-Topic-skills#uo-setskilllockstate)

<a name="uo-setskilllockstate-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetSkillLockState(object? skillName, object? skillState);
```

Fordert eine Änderung des Skill-Modus an.

<a name="uo-setskilllockstate-parameter"></a>
### Parameter

- `skillName` – Erforderlicher Skill: ein Name aus den Kundendaten, wie „Mining“ oder „Animal Lore“, oder ein Dezimalindex von 0 bis Skills.Length−1, Zahl oder String. Die Groß-/Kleinschreibung des Namens ist nicht wichtig, nachfolgende Leerzeichen werden entfernt, _ wird durch ein Leerzeichen ersetzt. Der Index ist nicht der ID des Subjekts oder der Index von 1. Eine Zahlenfolge bedeutet immer einen Index.
- `skillState` – Pflichtmodus: 0 – erhöhen, 1 – verringern, 2 – blockieren. Dies sind drei Codes, nicht bool; true/false ersetzen nicht die Namen aller Modi.

<a name="uo-setskilllockstate-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Das Ergebnis kann nicht als Erfolg/Misserfolg gewertet oder mit true verglichen werden. Die anschließende Lesung zeigt das lokale Modell, nicht die Bestätigung des Servers.

<a name="uo-setskilllockstate-verhalten"></a>
### Verhalten

- Eine gültige Anfrage sendet ein Paket über GameActions und ändert sofort den lokalen Modus. Der Server kann seine eigenen Einschränkungen anwenden; Eine Steigerung der Fähigkeiten oder Statistiken kann nicht garantiert werden. Unbekannter Skill, ungültiger Index/Modus und fehlendes Zeichen werden ohne Paket ignoriert.
- Erforderlicher Skill: ein Name aus den Kundendaten, wie zum Beispiel „Mining“ oder „Animal Lore“, oder ein Dezimalindex von 0 bis Skills.Length−1, Zahl oder String. Die Groß-/Kleinschreibung des Namens ist nicht wichtig, nachfolgende Leerzeichen werden entfernt, _ wird durch ein Leerzeichen ersetzt. Der Index ist nicht der ID des Subjekts oder der Index von 1. Eine Zahlenfolge bedeutet immer einen Index.
- ExecuteClientApiCompatibility wählt den Befehlszweig aus. Text liest die Fertigkeitsauswahl, Arg liest die numerischen Zahlen und Modi. Bei einem nicht konvertierbaren Argument kann der Aufruf mit einem Konvertierungsfehler fehlschlagen.

<a name="uo-setskilllockstate-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-setskilllockstate-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetSkillLockState");
UO.SetSkillLockState("Mining", 2);
```

<a name="uo-setskilllockstate-1-lesen-und-ausgeben--direktes-skript"></a>
#### 1. Lesen und ausgeben – direktes Skript

**Parameter und Ablauf:**

- Im Beispiel werden Selektor und bei der Aufnahme der Modus explizit angegeben. In der ersten Zeile wird eine Fertigkeit anhand des Namens oder ein Merkmal anhand der Nummer ausgewählt. Print zeigt nur das Ergebnis an.

```csharp
var selector = "Mining";
var mode = 2;
UO.SetSkillLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
```

<a name="uo-setskilllockstate-2-in-bedingung-oder-vergleich-anwenden--skriptfunktion"></a>
#### 2. In Bedingung oder Vergleich anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Als Beispiel dienen die Schwelle 95.1 und die Modi 0/1/2. −1 wird vor dem Ändern des Modus überprüft. Nach dem Schreiben wird nur die lokale Kopie gelesen; Es wird nicht darauf gewartet, dass der Server antwortet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var selector = "Mining";
    var before = UO.GetSkillLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetSkillLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setskilllockstate-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der gesamte Hilfscode ist unter Main angegeben. Der Selektor wählt eine Fertigkeit/Eigenschaft aus, der Modus stellt den Aufnahmemodus ein. ReadValue/ReadMode gibt die ursprüngliche Nummer zurück; ApplyMode prüft die Argumente, führt die Aktion aus und gibt keinen Wert zurück. UO.Wait(1000) trennt im Lesebeispiel zwei Bilder.

<a name="uo-setskilllockstate-fähigkeiten"></a>
### Fähigkeiten

[Fähigkeiten](DE-Skill-Catalog)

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
        ApplyMode("Mining", 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetSkillLockState(selector) < 0))
        {
            return;
        }

        UO.SetSkillLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setskilllockstate-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-setskilllockstate-uosetskilllockstateskillname-skillstate--uosetskilllockstateanyany"></a>
#### `UO.SetSkillLockState(skillName, skillState)` — `UO.SetSkillLockState(Any,Any)`

**Parameter:** `skillName` (Any), `skillState` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#helper-9a257937f8dcf08e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`](DE-Runtime-Helpers-E#helper-ed1b5b511a5836cd): `bridge.SetSkillLockState(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setskilllockstate":

                case "skilllockstate": bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-skilllockstate"></a>
## UO.SkillLockState

[Українська](UO-Topic-skills#uo-skilllockstate) · [Русский](RU-UO-Topic-skills#uo-skilllockstate) · [English](EN-UO-Topic-skills#uo-skilllockstate) · [Deutsch](DE-UO-Topic-skills#uo-skilllockstate) · [Français](FR-UO-Topic-skills#uo-skilllockstate) · [Italiano](IT-UO-Topic-skills#uo-skilllockstate) · [Español](ES-UO-Topic-skills#uo-skilllockstate) · [繁體中文](ZH-TW-UO-Topic-skills#uo-skilllockstate) · [日本語](JA-UO-Topic-skills#uo-skilllockstate) · [한국어](KO-UO-Topic-skills#uo-skilllockstate)

<a name="uo-skilllockstate-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SkillLockState(object? skillName, object? skillState);
```

Fordert eine Änderung des Skill-Modus an.

<a name="uo-skilllockstate-parameter"></a>
### Parameter

- `skillName` – Erforderlicher Skill: ein Name aus den Kundendaten, wie „Mining“ oder „Animal Lore“, oder ein Dezimalindex von 0 bis Skills.Length−1, Zahl oder String. Die Groß-/Kleinschreibung des Namens ist nicht wichtig, nachfolgende Leerzeichen werden entfernt, _ wird durch ein Leerzeichen ersetzt. Der Index ist nicht der ID des Subjekts oder der Index von 1. Eine Zahlenfolge bedeutet immer einen Index.
- `skillState` – Pflichtmodus: 0 – erhöhen, 1 – verringern, 2 – blockieren. Dies sind drei Codes, nicht bool; true/false ersetzen nicht die Namen aller Modi.

<a name="uo-skilllockstate-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Das Ergebnis kann nicht als Erfolg/Misserfolg gewertet oder mit true verglichen werden. Die anschließende Lesung zeigt das lokale Modell, nicht die Bestätigung des Servers.

<a name="uo-skilllockstate-verhalten"></a>
### Verhalten

- Eine gültige Anfrage sendet ein Paket über GameActions und ändert sofort den lokalen Modus. Der Server kann seine eigenen Einschränkungen anwenden; Eine Steigerung der Fähigkeiten oder Statistiken kann nicht garantiert werden. Unbekannter Skill, ungültiger Index/Modus und fehlendes Zeichen werden ohne Paket ignoriert.
- Erforderlicher Skill: ein Name aus den Kundendaten, wie zum Beispiel „Mining“ oder „Animal Lore“, oder ein Dezimalindex von 0 bis Skills.Length−1, Zahl oder String. Die Groß-/Kleinschreibung des Namens ist nicht wichtig, nachfolgende Leerzeichen werden entfernt, _ wird durch ein Leerzeichen ersetzt. Der Index ist nicht der ID des Subjekts oder der Index von 1. Eine Zahlenfolge bedeutet immer einen Index.
- ExecuteClientApiCompatibility wählt den Befehlszweig aus. Text liest die Fertigkeitsauswahl, Arg liest die numerischen Zahlen und Modi. Bei einem nicht konvertierbaren Argument kann der Aufruf mit einem Konvertierungsfehler fehlschlagen.

<a name="uo-skilllockstate-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-skilllockstate-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SkillLockState");
UO.SkillLockState("Mining", 2);
```

<a name="uo-skilllockstate-1-lesen-und-ausgeben--direktes-skript"></a>
#### 1. Lesen und ausgeben – direktes Skript

**Parameter und Ablauf:**

- Im Beispiel werden Selektor und bei der Aufnahme der Modus explizit angegeben. In der ersten Zeile wird eine Fertigkeit anhand des Namens oder ein Merkmal anhand der Nummer ausgewählt. Print zeigt nur das Ergebnis an.

```csharp
var selector = "Mining";
var mode = 2;
UO.SkillLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
```

<a name="uo-skilllockstate-2-in-bedingung-oder-vergleich-anwenden--skriptfunktion"></a>
#### 2. In Bedingung oder Vergleich anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Als Beispiel dienen die Schwelle 95.1 und die Modi 0/1/2. −1 wird vor dem Ändern des Modus überprüft. Nach dem Schreiben wird nur die lokale Kopie gelesen; Es wird nicht darauf gewartet, dass der Server antwortet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var selector = "Mining";
    var before = UO.GetSkillLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SkillLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetSkillLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-skilllockstate-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der gesamte Hilfscode ist unter Main angegeben. Der Selektor wählt eine Fertigkeit/Eigenschaft aus, der Modus stellt den Aufnahmemodus ein. ReadValue/ReadMode gibt die ursprüngliche Nummer zurück; ApplyMode prüft die Argumente, führt die Aktion aus und gibt keinen Wert zurück. UO.Wait(1000) trennt im Lesebeispiel zwei Bilder.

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
        ApplyMode("Mining", 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetSkillLockState(selector) < 0))
        {
            return;
        }

        UO.SkillLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-skilllockstate-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-skilllockstate-uoskilllockstateskillname-skillstate--uoskilllockstateanyany"></a>
#### `UO.SkillLockState(skillName, skillState)` — `UO.SkillLockState(Any,Any)`

**Parameter:** `skillName` (Any), `skillState` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a6bbf283af267e7a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSkillLockState`](DE-Runtime-Helpers-E#helper-ed1b5b511a5836cd): `bridge.SetSkillLockState(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setskilllockstate":

                case "skilllockstate": bridge.SetSkillLockState(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-skillval"></a>
## UO.SkillVal

[Українська](UO-Topic-skills#uo-skillval) · [Русский](RU-UO-Topic-skills#uo-skillval) · [English](EN-UO-Topic-skills#uo-skillval) · [Deutsch](DE-UO-Topic-skills#uo-skillval) · [Français](FR-UO-Topic-skills#uo-skillval) · [Italiano](IT-UO-Topic-skills#uo-skillval) · [Español](ES-UO-Topic-skills#uo-skillval) · [繁體中文](ZH-TW-UO-Topic-skills#uo-skillval) · [日本語](JA-UO-Topic-skills#uo-skillval) · [한국어](KO-UO-Topic-skills#uo-skillval)

<a name="uo-skillval-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.SkillVal(object? skillName);
int UO.SkillVal(object? skill, object? variant);
```

Liest den Legacy-Wert einer Fertigkeit oder ihren Modus/Wachstum.

<a name="uo-skillval-parameter"></a>
### Parameter

- `variant` – Optionaler int: 0 – effektiver Wert (Standard), 1 – Basiswert, 2 – Erhöhung des Basiswerts ab dem ersten Lesen dieses Skills zur Laufzeit, 3 – Blockierungsmodus.
- `skillName` – Name aus dem Laufzeitwörterbuch skillNameToSkillId, zum Beispiel „Mining“. Die Groß-/Kleinschreibung ist nicht wichtig, aber Leerzeichen werden nicht gekürzt und _ wird nicht ersetzt. Der numerische Text in dieser Legacy-Funktion ist kein Index; Unbekannter Name zeigt eine Meldung an und gibt 0 aus.
- `skill` – Name aus dem Laufzeitwörterbuch skillNameToSkillId, zum Beispiel „Mining“. Die Groß-/Kleinschreibung ist nicht wichtig, aber Leerzeichen werden nicht gekürzt und _ wird nicht ersetzt. Der numerische Text in dieser Legacy-Funktion ist kein Index; Unbekannter Name zeigt eine Meldung an und gibt 0 aus.

<a name="uo-skillval-rückgabewert"></a>
### Rückgabewert

int: Optionen 0/1/2 – Zehntel Fertigkeitspunkte (951 = 95.1); Option 3 - Modus 0/1/2 oder -1, wenn kein Spieler/Fähigkeit vorhanden ist. Unbekannter Name/Variante ergibt 0. Option 2 kann negativ sein, wenn base niedriger ist als die gespeicherte Basislaufzeit, auch wenn kein Player und base=0 vorhanden sind. Das ist nicht bool.

<a name="uo-skillval-verhalten"></a>
### Verhalten

- Vor der Auswahl der Variante wird SkillBaseVal genommen und, wenn die Fertigkeit zum ersten Mal gelesen wird, wird die Grundlinie gespeichert. Daher legt bereits das Lesen von Variante=0/1/3 den Ausgangspunkt für zukünftiges Wachstum von Variante=2 fest.
- Eine falsche Variante zeigt eine Meldung an und gibt 0 aus, aber die Grundlinie wurde möglicherweise bereits erstellt. Die GetSkillValue/GetSkillCurrentValue-Werte werden mit double-Brillen gemessen und haben eine andere Skala.

<a name="uo-skillval-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-skillval-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.SkillVal("Mining");
UO.Print("SkillVal: " + Convert.ToString(result));
```

<a name="uo-skillval-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest den Legacy-Wert einer Fertigkeit oder ihren Modus/Wachstum.

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

<a name="uo-skillval-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Vor der Auswahl der Variante wird SkillBaseVal genommen und, wenn die Fertigkeit zum ersten Mal gelesen wird, wird die Grundlinie gespeichert. Daher legt bereits das Lesen von Variante=0/1/3 den Ausgangspunkt für zukünftiges Wachstum von Variante=2 fest.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var baseline = UO.SkillVal("Mining", 2);
    UO.Wait(1000);
    UO.Print(UO.SkillVal("Mining", 2) - baseline);
    return null;
}
```

<a name="uo-skillval-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Eine falsche Variante zeigt eine Meldung an und gibt 0 aus, aber die Grundlinie wurde möglicherweise bereits erstellt. Die GetSkillValue/GetSkillCurrentValue-Werte werden mit double-Brillen gemessen und haben eine andere Skala.

<a name="uo-skillval-fähigkeiten"></a>
### Fähigkeiten

[Fähigkeiten](DE-Skill-Catalog)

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
        var lockMode = UO.SkillVal("Mining", 3);
        if (Truth(lockMode == 2))
        {
            UO.Print("Skill locked");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-skillval-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-skillval-uoskillvalskillname--uoskillvalstring"></a>
#### `UO.SkillVal(skillName)` — `UO.SkillVal(String)`

**Parameter:** `skillName` (String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](DE-Runtime-Helpers-C#helper-cd2c5ac597adcd0a).
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](DE-Runtime-Helpers-F#helper-ffca0e5f05af8228): `SkillVal(skillName, 0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int SkillVal(string skillName) => SkillVal(skillName, 0);
```

<a name="uo-skillval-uoskillvalskill-variant--uoskillvalanyany"></a>
#### `UO.SkillVal(skill, variant)` — `UO.SkillVal(Any,Any)`

**Parameter:** `skill` (Any), `variant` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [SkillVal]`](Runtime-Helpers-6.md#helper-6aed10a9d1f6aee8).
- [`InjectionScript.Runtime.InjectionApiUO.SkillVal`](DE-Runtime-Helpers-F#helper-ffca0e5f05af8228): `SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(SkillVal(values[0].ToString(), NumberConversions.ToInt(values[1])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-snoop"></a>
## UO.Snoop

[Українська](UO-Topic-skills#uo-snoop) · [Русский](RU-UO-Topic-skills#uo-snoop) · [English](EN-UO-Topic-skills#uo-snoop) · [Deutsch](DE-UO-Topic-skills#uo-snoop) · [Français](FR-UO-Topic-skills#uo-snoop) · [Italiano](IT-UO-Topic-skills#uo-snoop) · [Español](ES-UO-Topic-skills#uo-snoop) · [繁體中文](ZH-TW-UO-Topic-skills#uo-snoop) · [日本語](JA-UO-Topic-skills#uo-snoop) · [한국어](KO-UO-Topic-skills#uo-snoop)

<a name="uo-snoop-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Snoop();
void UO.Snoop(object? container);
```

Verwendet einen Container/ein Objekt und fordert normalerweise dessen Öffnen an.

<a name="uo-snoop-parameter"></a>
### Parameter

- `container` – Optional serial/Alias. Der Standardwert ist Bridge.LastTarget. Der Befehl prüft weder IsContainer noch die Zugehörigkeit.

<a name="uo-snoop-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-snoop-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias ruft Bridge.UseObject(Arg(0,bridge.LastTarget)) auf. Dies ist eine reguläre double-Klick-Anfrage, kein separater Client-Algorithmus für den Snooping-Skill.
- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

<a name="uo-snoop-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-snoop-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Snoop");
UO.Snoop();
```

<a name="uo-snoop-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Verwendet einen Container/ein Objekt und fordert normalerweise dessen Öffnen an.

```csharp
UO.Snoop();
```

<a name="uo-snoop-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias ruft Bridge.UseObject(Arg(0,bridge.LastTarget)) auf. Dies ist eine reguläre double-Klick-Anfrage, kein separater Client-Algorithmus für den Snooping-Skill.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsContainer("lasttarget")))
    {
        UO.Snoop("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-snoop-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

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
            UO.Snoop(id);
            UO.Wait(500);
            UO.Print(UO.GetContent(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-snoop-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-snoop-uosnoop--uosnoop"></a>
#### `UO.Snoop()` — `UO.Snoop()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-1#helper-1cab56e6adce20d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](DE-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "snoop": bridge.UseObject(Arg(0, bridge.LastTarget)); break;
```

<a name="uo-snoop-uosnoopcontainer--uosnoopany"></a>
#### `UO.Snoop(container)` — `UO.Snoop(Any)`

**Parameter:** `container` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-1#helper-1cab56e6adce20d0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](DE-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(Arg(0, bridge.LastTarget))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, bridge.LastTarget)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTarget`](DE-Runtime-Helpers-6#helper-66c382322d6c1cea): `bridge.LastTarget`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "snoop": bridge.UseObject(Arg(0, bridge.LastTarget)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-stealthcnt"></a>
## UO.StealthCnt

[Українська](UO-Topic-skills#uo-stealthcnt) · [Русский](RU-UO-Topic-skills#uo-stealthcnt) · [English](EN-UO-Topic-skills#uo-stealthcnt) · [Deutsch](DE-UO-Topic-skills#uo-stealthcnt) · [Français](FR-UO-Topic-skills#uo-stealthcnt) · [Italiano](IT-UO-Topic-skills#uo-stealthcnt) · [Español](ES-UO-Topic-skills#uo-stealthcnt) · [繁體中文](ZH-TW-UO-Topic-skills#uo-stealthcnt) · [日本語](JA-UO-Topic-skills#uo-stealthcnt) · [한국어](KO-UO-Topic-skills#uo-stealthcnt)

<a name="uo-stealthcnt-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.StealthCnt();
```

Liest den lokalen Stealth-Offset-Zähler des Charakters.

<a name="uo-stealthcnt-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-stealthcnt-rückgabewert"></a>
### Rückgabewert

int ist die akkumulierte Summe max(abs(deltaX),abs(deltaY)) zwischen Aufrufen bei IsHidden. Dies ist keine garantierte Anzahl an Server-Stealth-Schritten oder das verbleibende Limit.

<a name="uo-stealthcnt-verhalten"></a>
### Verhalten

- Ohne Player oder wenn Player nicht ausgeblendet ist, wird count=0 zurückgesetzt und das aktuelle X/Y (oder -1) gespeichert. Im Stealth-Modus wird ein Vergleich mit zuvor gespeicherten X/Y-Werten durchgeführt, ein Versatz hinzugefügt und die Koordinaten aktualisiert.
- Der Zähler ändert sich beim Lesen. Das Hin- und Herwechseln zwischen Anrufen kann übersprungen werden; Eine Änderung von Z ohne X/Y erhöht den Zähler nicht.

<a name="uo-stealthcnt-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-stealthcnt-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.StealthCnt();
UO.Print("StealthCnt: " + Convert.ToString(result));
```

<a name="uo-stealthcnt-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest den lokalen Stealth-Offset-Zähler des Charakters.

```csharp
UO.Print(UO.StealthCnt());
```

<a name="uo-stealthcnt-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Ohne Player oder wenn Player nicht ausgeblendet ist, wird count=0 zurückgesetzt und das aktuelle X/Y (oder -1) gespeichert. Im Stealth-Modus wird ein Vergleich mit zuvor gespeicherten X/Y-Werten durchgeführt, ein Versatz hinzugefügt und die Koordinaten aktualisiert.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var before = UO.StealthCnt();
    UO.Wait(500);
    UO.Print(UO.StealthCnt() - before);
    return null;
}
```

<a name="uo-stealthcnt-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der Zähler ändert sich beim Lesen. Das Hin- und Herwechseln zwischen Anrufen kann übersprungen werden; Eine Änderung von Z ohne X/Y erhöht den Zähler nicht.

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
        if (Truth(UO.Hidden()))
        {
            UO.Print(UO.StealthCnt());
        }
        else
        {
            UO.Print(UO.StealthCnt());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-stealthcnt-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-stealthcnt-uostealthcnt--uostealthcnt"></a>
#### `UO.StealthCnt()` — `UO.StealthCnt()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.StealthCnt`](DE-Runtime-Helpers-2#helper-23e4362d84b102fd).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StealthCnt`](DE-Runtime-Helpers-3#helper-3943568c1fcaa32b): `bridge.StealthCnt()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int StealthCnt() => bridge.StealthCnt();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ticksskill"></a>
## UO.TicksSkill

[Українська](UO-Topic-skills#uo-ticksskill) · [Русский](RU-UO-Topic-skills#uo-ticksskill) · [English](EN-UO-Topic-skills#uo-ticksskill) · [Deutsch](DE-UO-Topic-skills#uo-ticksskill) · [Français](FR-UO-Topic-skills#uo-ticksskill) · [Italiano](IT-UO-Topic-skills#uo-ticksskill) · [Español](ES-UO-Topic-skills#uo-ticksskill) · [繁體中文](ZH-TW-UO-Topic-skills#uo-ticksskill) · [日本語](JA-UO-Topic-skills#uo-ticksskill) · [한국어](KO-UO-Topic-skills#uo-ticksskill)

<a name="uo-ticksskill-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.TicksSkill();
```

Liest die gespeicherte Marke TicksSkill.

<a name="uo-ticksskill-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-ticksskill-rückgabewert"></a>
### Rückgabewert

int – markieren Sie UO.Timer in Zehntelsekunden ab Beginn der Laufzeit. 0 – die Marke wurde noch nicht gesetzt oder das Ereignis ist in der ersten Zehntelsekunde eingetreten; es handelt sich nicht um Millisekunden oder Kalenderzeit.

<a name="uo-ticksskill-verhalten"></a>
### Verhalten

- Gibt das Feld ticksSkill zurück. Es wird durch das erfolgreich akzeptierte UseSkill/UseSkillAtTarget aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.
- UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Markierungen zwischen verschiedenen Laufzeiten werden nicht verglichen.

<a name="uo-ticksskill-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-ticksskill-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.TicksSkill();
UO.Print("TicksSkill: " + Convert.ToString(result));
```

<a name="uo-ticksskill-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest die gespeicherte Marke TicksSkill.

```csharp
var stamp = UO.TicksSkill();
UO.Print(stamp);
```

<a name="uo-ticksskill-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Gibt das Feld ticksSkill zurück. Es wird durch das erfolgreich akzeptierte UseSkill/UseSkillAtTarget aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.TicksSkill();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksskill-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Markierungen zwischen verschiedenen Laufzeiten werden nicht verglichen.

<a name="uo-ticksskill-fähigkeiten"></a>
### Fähigkeiten

[Fähigkeiten](DE-Skill-Catalog)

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
        var before = UO.TicksSkill();
        UO.Wait(250);
        var after = UO.TicksSkill();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ticksskill-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-ticksskill-uoticksskill--uoticksskill"></a>
#### `UO.TicksSkill()` — `UO.TicksSkill()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksSkill`](DE-Runtime-Helpers-8#helper-8413268c9ac41c6f).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int TicksSkill() => ticksSkill;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-track"></a>
## UO.Track

[Українська](UO-Topic-skills#uo-track) · [Русский](RU-UO-Topic-skills#uo-track) · [English](EN-UO-Topic-skills#uo-track) · [Deutsch](DE-UO-Topic-skills#uo-track) · [Français](FR-UO-Topic-skills#uo-track) · [Italiano](IT-UO-Topic-skills#uo-track) · [Español](ES-UO-Topic-skills#uo-track) · [繁體中文](ZH-TW-UO-Topic-skills#uo-track) · [日本語](JA-UO-Topic-skills#uo-track) · [한국어](KO-UO-Topic-skills#uo-track)

<a name="uo-track-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Track();
void UO.Track(object? flag);
void UO.Track(object? flagRaw, object? x, object? y);
```

Erstellt oder entfernt einen lokalen Pfeil zu Koordinaten. Hilft, den Ort der Rückkehr zu markieren. Löst nicht die Fähigkeit „Tracking“ aus, sucht nicht nach Kreaturen und bewegt den Charakter nicht.

<a name="uo-track-parameter"></a>
### Parameter

- `flag` – 0 – lokalen Pfeil entfernen; jedes andere Ganze - zeigen. UO.Track() und UO.Track(1) platzieren es im aktuellen X/Y des Charakters. UO.Track(1, x, y) platziert es an der angegebenen Stelle; UO.Track(0, x, y) ignoriert Koordinaten. Die Zwei-Parameter-Form ist nicht im registrierten API enthalten.
- `flagRaw` – 0 – lokalen Pfeil entfernen; jedes andere Ganze - zeigen. UO.Track() und UO.Track(1) platzieren es im aktuellen X/Y des Charakters. UO.Track(1, x, y) platziert es an der angegebenen Stelle; UO.Track(0, x, y) ignoriert Koordinaten. Die Zwei-Parameter-Form ist nicht im registrierten API enthalten.
- `x` – Zellenkoordinaten auf der aktuellen Karte, keine Fensterpixel. Z und Kartennummer werden nicht akzeptiert. Wählen Sie einen vorhandenen Punkt auf Ihrer Karte aus. Das Team prüft nicht das Gelände, plant keine Route und verfolgt kein sich bewegendes Ziel.
- `y` – Zellenkoordinaten auf der aktuellen Karte, keine Fensterpixel. Z und Kartennummer werden nicht akzeptiert. Wählen Sie einen vorhandenen Punkt auf Ihrer Karte aus. Das Team prüft nicht das Gelände, plant keine Route und verfolgt kein sich bewegendes Ziel.

<a name="uo-track-rückgabewert"></a>
### Rückgabewert

void – kein Wert; Der Befehl gibt keinen Bewegungserfolg oder bool zurück. Es wird nur der lokale Token geändert.

<a name="uo-track-verhalten"></a>
### Verhalten

- Server- und lokale Pfeile werden getrennt gespeichert. Track(0) entfernt den Serverpfeil nicht. Ohne Grafik wird der Marker gespeichert und erscheint beim Öffnen des Fensters. Durch das Schließen des Spielfensters werden keine Markierungen entfernt; Durch das Unterbrechen der Verbindung werden sie gelöscht. Der Server kann seinen Pfeil bewegen oder entfernen. Koordinaten beweisen nicht, dass das Ziel erreichbar ist.
- Zellenkoordinaten auf der aktuellen Karte, keine Fensterpixel. Z und Kartennummer werden nicht akzeptiert. Wählen Sie einen vorhandenen Punkt auf Ihrer Karte aus. Das Team prüft nicht das Gelände, plant keine Route und verfolgt kein sich bewegendes Ziel.
- 0 – lokalen Pfeil entfernen; jedes andere Ganze - zeigen. UO.Track() und UO.Track(1) platzieren es im aktuellen X/Y des Charakters. UO.Track(1, x, y) platziert es an der angegebenen Stelle; UO.Track(0, x, y) ignoriert Koordinaten. Die Zwei-Parameter-Form ist nicht im registrierten API enthalten.

<a name="uo-track-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-track-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Track");
UO.Track();
```

<a name="uo-track-1-direkte-bewerbung--direktes-skript"></a>
#### 1. Direkte Bewerbung – direktes Skript

**Parameter und Ablauf:**

- UO.Track() merkt sich den aktuellen Punkt: Nach dem Verlassen zeigt der Pfeil zurück. Der Punkt wird nicht automatisch nach dem Zeichen aktualisiert.

```csharp
UO.Track();
```

<a name="uo-track-2-spielzustand--szenariofunktion"></a>
#### 2. Spielzustand – Szenariofunktion

**Parameter und Ablauf:**

- Zeigt einen lokalen Pfeil zu 1450,1690 auf der aktuellen Karte an. Wenn Sie sich bereits innerhalb eines Quadrats befinden, entfernt Track(0) es. Ersetzen Sie Ihre Koordinaten.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 1450;
    var y = 1690;
    UO.Track(1, x, y);
    if (Truth(UO.GetDistance(x, y) <= 1))
    {
        UO.Track(0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-track-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die Funktion MarkIfDistant verwendet das gleiche X/Y und den gleichen Abstand: Wenn das Ziel weiter als zwei Zellen entfernt ist, platziert sie einen Pfeil, andernfalls entfernt sie ihn. Die gesamte Funktion ist unten dargestellt; Hier gibt es keine Bewegung oder Erwartung, etwas zu erreichen.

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
        MarkIfDistant(1450, 1690);
        return null;
    }

    void MarkIfDistant(dynamic x, dynamic y)
    {
        if (Truth(UO.GetDistance(x, y) > 2))
        {
            UO.Track(1, x, y);
        }
        else
        {
            UO.Track(0);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-track-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-track-uotrack--uotrack"></a>
#### `UO.Track()` — `UO.Track()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](DE-Runtime-Helpers-C#helper-cfd336780e1cc50d).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](DE-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(1, GetX(), GetY())`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](DE-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](DE-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Track() => Track(1, GetX(), GetY());
```

<a name="uo-track-uotrackflag--uotrackany"></a>
#### `UO.Track(flag)` — `UO.Track(Any)`

**Parameter:** `flag` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](DE-Runtime-Helpers-6#helper-6cbc3862ce739a06).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](DE-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(NumberConversions.ToInt(flag), GetX(), GetY())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(flag)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](DE-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](DE-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flag) => Track(NumberConversions.ToInt(flag), GetX(), GetY());
```

<a name="uo-track-uotrackflagraw-x-y--uotrackanyanyany"></a>
#### `UO.Track(flagRaw, x, y)` — `UO.Track(Any,Any,Any)`

**Parameter:** `flagRaw` (Any), `x` (Any), `y` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](DE-Runtime-Helpers-8#helper-8d9d6e46aa94a6d8).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](DE-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(flagRaw)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flagRaw, InjectionValue x, InjectionValue y)

            => Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-useskill"></a>
## UO.UseSkill

[Українська](UO-Topic-skills#uo-useskill) · [Русский](RU-UO-Topic-skills#uo-useskill) · [English](EN-UO-Topic-skills#uo-useskill) · [Deutsch](DE-UO-Topic-skills#uo-useskill) · [Français](FR-UO-Topic-skills#uo-useskill) · [Italiano](IT-UO-Topic-skills#uo-useskill) · [Español](ES-UO-Topic-skills#uo-useskill) · [繁體中文](ZH-TW-UO-Topic-skills#uo-useskill) · [日本語](JA-UO-Topic-skills#uo-useskill) · [한국어](KO-UO-Topic-skills#uo-useskill)

<a name="uo-useskill-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.UseSkill(object? skillName);
```

Fordert den Server auf, den Skill namentlich zu verwenden. Genau ein Parameter: skillName. UO.UseSkill("Hiding") versucht, seinen eigenen Charakter zu verbergen. Wenn die Fertigkeit ein Ziel benötigt, wählen Sie es mit dem Visier oder im Voraus mit einem separaten Befehl WaitTargetObject aus.

<a name="uo-useskill-parameter"></a>
### Parameter

- `skillName` – Erforderliche Zeichenfolge – der genaue englische Name der Fertigkeit, z. B. „Hiding“, „Anatomy“ oder „Meditation“. Der Fall ist nicht wichtig; Leerzeichen und Unterstriche werden nicht automatisch korrigiert. Skillnummer, serial, self, Distanz, Bekanntheit, maxZ und Warten werden hier nicht übertragen. [Alle Namen](DE-Skill-Catalog).

<a name="uo-useskill-rückgabewert"></a>
### Rückgabewert

int: 1/true – der Client hat die Anfrage angenommen; 0/false – unbekannter Name oder lokaler Fehler. Dies ist kein Fähigkeitserfolg, keine Fähigkeitsentwicklung oder ein Zeichen von Heimlichkeit. Für Stealth lesen Sie Hidden(). Sie können if UO.UseSkill("Hiding") { ... } schreiben oder mit 1/true vergleichen. Ein fehlendes oder zusätzliches Argument ist ein Aufruffehler.

<a name="uo-useskill-verhalten"></a>
### Verhalten

- Einzelform: UO.UseSkill(skillName). Es gibt keine zweiten oder nachfolgenden Parameter. Suchen, Zielen und Warten werden von anderen Befehlen ausgeführt.
- Beim Verstecken und Meditieren muss kein weiteres Objekt ausgewählt werden. Bereiten Sie WaitTargetObject nicht auf sie vor: Der verbleibende Ausbruch könnte auf den Anblick des nächsten Außenstehenden reagieren.
- Anatomie verwendet ein Zielfernrohr. Rufen Sie UseSkill("Anatomy") auf und wählen Sie den Charakter mit der Maus aus. Um automatisch zu antworten, führen Sie zuerst WaitTargetObject und dann UseSkill aus: Auf diese Weise verpassen Sie die schnelle Antwort des Servers nicht.
- UseSkill erstellt oder löscht die Zielwarteschlange nicht. Wenn Sie eine Antwort vorbereitet haben, löschen Sie diese bei Fehler/Zeitüberschreitung CancelWaitTarget. Führen Sie keine anderen Sichtungsszenarien gleichzeitig durch.
- Vergiftung, Provokation und andere mehrstufige Fertigkeiten erfordern eine separate Verarbeitung zusätzlicher Ziele/Werkzeuge. Ein vorausgewähltes Objekt vervollständigt keine Fertigkeit.
- Der Name im Wörterbuch garantiert keine Verwendung ohne Werkzeug. Für den Bergbau ist ein Werkzeug erforderlich. Zauber werden von Cast gewirkt. Die Regeln und der Erfolg werden vom Server bestimmt.
- Eine akzeptierte Anfrage aktualisiert TicksSkill. Das Team erwartet keine Stealth-, Effekt-, Fertigkeitssteigerung oder Warteschlangenverbrauch.

<a name="uo-useskill-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-useskill-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.UseSkill("Hiding");
UO.Print("UseSkill: " + Convert.ToString(result));
```

<a name="uo-useskill-1-ausblenden-über-ausblenden--direktes-skript"></a>
#### 1. Ausblenden über Ausblenden – direktes Skript

**Parameter und Ablauf:**

- Verstecken ist das einzige Argument. UO.Wait(1000) gibt Zeit zum Antworten; Hidden liest das Empfangsflag. Die Rückkehr zu 1 von UseSkill bedeutet nicht, dass Sie entkommen sind.

```csharp
if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(UO.Hidden()))
{
    return null;
}
if (!(Truth(UO.UseSkill("Hiding"))))
{
    UO.Print("Hiding request rejected");
    return null;
}
await Delay(1000);
if (Truth(UO.Hidden()))
{
    UO.Print("Character is hidden");
}
else
{
    UO.Print("Not hidden yet; check the game journal");
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useskill-2-anatomie-mit-separat-vorbereiteter-ziel-skriptfunktion"></a>
#### 2. Anatomie mit separat vorbereiteter Ziel-Skriptfunktion

**Parameter und Ablauf:**

- Anatomie ist der einzige Parameter UseSkill; mobile bezieht sich auf WaitTargetObject. ASC wandelt die Hex-Zeichenfolge GetSerial zur Bereichsprüfung in eine Zahl um. 1500 – im Beispiel zu wartende Millisekunden. Löscht schließlich die verbleibende Warteschlange. Sehen Sie sich das Anatomie-Ergebnis im Spiel an.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mobile = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(mobile <= 0) || Truth(mobile >= 0x40000000) || !(Truth(UO.Exists(mobile))))
    {
        return null;
    }

    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject(mobile);
        if (Truth(UO.UseSkill("Anatomy")))
        {
            await Delay(1500);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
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

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useskill-3-meditation-und-mana-beobachtung--skriptkurs"></a>
#### 3. Meditation und Mana-Beobachtung – Skriptkurs

**Parameter und Ablauf:**

- Meditation wird ohne Zweck aufgerufen. Bevor das vorherige Mana gespeichert wird, ist 2000 der Beobachtungszeitraum. Manawachstum kann andere Gründe haben; Dies ist kein Beweis für Meditation oder ein Versprechen einer festen Genesungsrate.

<a name="uo-useskill-fähigkeiten"></a>
### Fähigkeiten

[Fähigkeiten](DE-Skill-Catalog)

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
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return null;
        }

        var before = UO.Mana();
        if (!(Truth(UO.UseSkill("Meditation"))))
        {
            UO.Print("Meditation request rejected");
            return null;
        }

        await Delay(2000);
        if (Truth(UO.Mana() > before))
        {
            UO.Print("Mana increased");
        }
        else
        {
            UO.Print("No mana increase observed yet");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-useskill-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-useskill-uouseskillskillname--uouseskillstring"></a>
#### `UO.UseSkill(skillName)` — `UO.UseSkill(String)`

**Parameter:** `skillName` (String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.UseSkill`](DE-Runtime-Helpers-3#helper-3ebd18055033b48c).
- [`InjectionScript.Runtime.InjectionApiUO.UseSkillCore`](DE-Runtime-Helpers-F#helper-fdd3c128357cc5f2): `UseSkillCore(skillName)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int UseSkill(string skillName)

        {

            return UseSkillCore(skillName) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
