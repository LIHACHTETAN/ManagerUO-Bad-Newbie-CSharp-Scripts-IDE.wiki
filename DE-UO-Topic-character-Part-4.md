[Українська](UO-Topic-character-Part-4) · [Русский](RU-UO-Topic-character-Part-4) · [English](EN-UO-Topic-character-Part-4) · [Deutsch](DE-UO-Topic-character-Part-4) · [Français](FR-UO-Topic-character-Part-4) · [Italiano](IT-UO-Topic-character-Part-4) · [Español](ES-UO-Topic-character-Part-4) · [繁體中文](ZH-TW-UO-Topic-character-Part-4) · [日本語](JA-UO-Topic-character-Part-4) · [한국어](KO-UO-Topic-character-Part-4)

# Charakter — 4

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## Referenzteile

[1](DE-UO-Topic-character) · [2](DE-UO-Topic-character-Part-2) · [3](DE-UO-Topic-character-Part-3) · [4](DE-UO-Topic-character-Part-4)

## Vollständige Befehlsreferenz

---

<a name="uo-sex"></a>
## UO.Sex

[Українська](UO-Topic-character-Part-4#uo-sex) · [Русский](RU-UO-Topic-character-Part-4#uo-sex) · [English](EN-UO-Topic-character-Part-4#uo-sex) · [Deutsch](DE-UO-Topic-character-Part-4#uo-sex) · [Français](FR-UO-Topic-character-Part-4#uo-sex) · [Italiano](IT-UO-Topic-character-Part-4#uo-sex) · [Español](ES-UO-Topic-character-Part-4#uo-sex) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-sex) · [日本語](JA-UO-Topic-character-Part-4#uo-sex) · [한국어](KO-UO-Topic-character-Part-4#uo-sex)

<a name="uo-sex-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.Sex();
```

Liest den Geschlechts- und Rassencode aus dem Clientmodell.

<a name="uo-sex-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-sex-rückgabewert"></a>
### Rückgabewert

int – kompatibler Code: 0=männlicher Mensch, 1=weiblicher Mensch, 2=männlicher Elf, 3=weiblicher Elf, 4=männlicher Wasserspeier, 5=weiblicher Wasserspeier. Ohne Zeichen auch 0, also prüfen Sie Exists(self) auf Verfügbarkeit. Dies ist keine einfache bool-Frau.

<a name="uo-sex-verhalten"></a>
### Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

<a name="uo-sex-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-sex-1-zeigen-sie-den-aktuellen-wert-ihres-charakters-an--direktes-skript"></a>
#### 1. Zeigen Sie den aktuellen Wert Ihres Charakters an – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente bezieht sich auf self. Der Geschlechts- und Rassencode wird im Wert gespeichert.
- Convert.ToString wandelt die auszugebende Zahl um und ändert die Bedeutung des Ergebnisses nicht.

```csharp
var value = UO.Sex();
UO.Print("Sex: " + Convert.ToString(value));
```

<a name="uo-sex-2-wert-in-der-anwendungsvalidierung-verwenden--skriptfunktion"></a>
#### 2. Wert in der Anwendungsvalidierung verwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der Wert wird einmal ohne Argumente gelesen. Der Geschlechts- und Rassencode wird in der Berechnung oder der angezeigten Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Sex();
    if (Truth(value == 4) || Truth(value == 5))
    {
        UO.Print("Gargoyle sex/race code");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sex-3-sehen-sie-sich-die-veränderung-in-einer-sekunde-an--skriptunterricht"></a>
#### 3. Sehen Sie sich die Veränderung in einer Sekunde an – Skriptunterricht

**Parameter und Ablauf:**

- Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. UO.Wait(1000) gibt eine Pause in Millisekunden zwischen den Aufnahmen.
- Veränderung wird verglichen: Geschlecht und Rassencode. Ein Beispiel ändert nichts auf der Welt und wartet nicht endlos. Ereignisse innerhalb dieser Sekunde können übersehen werden.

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
        var before = UO.Sex();
        await Delay(1000);
        var after = UO.Sex();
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

---

<a name="uo-stam"></a>
## UO.Stam

[Українська](UO-Topic-character-Part-4#uo-stam) · [Русский](RU-UO-Topic-character-Part-4#uo-stam) · [English](EN-UO-Topic-character-Part-4#uo-stam) · [Deutsch](DE-UO-Topic-character-Part-4#uo-stam) · [Français](FR-UO-Topic-character-Part-4#uo-stam) · [Italiano](IT-UO-Topic-character-Part-4#uo-stam) · [Español](ES-UO-Topic-character-Part-4#uo-stam) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-stam) · [日本語](JA-UO-Topic-character-Part-4#uo-stam) · [한국어](KO-UO-Topic-character-Part-4#uo-stam)

<a name="uo-stam-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.Stam();
```

Liest die aktuelle Ausdauer aus dem lokalen Modell.

<a name="uo-stam-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-stam-rückgabewert"></a>
### Rückgabewert

int ist der Wert des Feldes Stamina, kein Prozentsatz oder bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

<a name="uo-stam-verhalten"></a>
### Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

<a name="uo-stam-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-stam-1-drucken-sie-den-wert-ihres-charakters-aus--direktes-skript"></a>
#### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.Stam();
UO.Print("Stam: " + Convert.ToString(value));
```

<a name="uo-stam-2-wert-in-prüfung-oder-berechnung-anwenden--skriptfunktion"></a>
#### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Stam();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stam-3-vollständige-hilfsfunktion-readvalue--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion ReadValue – Skriptklasse

**Parameter und Ablauf:**

- Dieser Name hat keine Form mit ID. ReadValue ohne Parameter liest self; Die beiden Anrufe werden durch UO.Wait(1000) getrennt. Beim Vergleich zweier Snapshots können Zwischenänderungen übersehen werden.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Stam();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-stamina"></a>
## UO.Stamina

[Українська](UO-Topic-character-Part-4#uo-stamina) · [Русский](RU-UO-Topic-character-Part-4#uo-stamina) · [English](EN-UO-Topic-character-Part-4#uo-stamina) · [Deutsch](DE-UO-Topic-character-Part-4#uo-stamina) · [Français](FR-UO-Topic-character-Part-4#uo-stamina) · [Italiano](IT-UO-Topic-character-Part-4#uo-stamina) · [Español](ES-UO-Topic-character-Part-4#uo-stamina) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-stamina) · [日本語](JA-UO-Topic-character-Part-4#uo-stamina) · [한국어](KO-UO-Topic-character-Part-4#uo-stamina)

<a name="uo-stamina-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Stamina();
```

Liest die aktuelle Ausdauer aus dem lokalen Modell.

<a name="uo-stamina-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-stamina-rückgabewert"></a>
### Rückgabewert

int ist der Wert des Feldes Stamina, kein Prozentsatz oder bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

<a name="uo-stamina-verhalten"></a>
### Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

<a name="uo-stamina-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-stamina-1-drucken-sie-den-wert-ihres-charakters-aus--direktes-skript"></a>
#### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.Stamina();
UO.Print("Stamina: " + Convert.ToString(value));
```

<a name="uo-stamina-2-wert-in-prüfung-oder-berechnung-anwenden--skriptfunktion"></a>
#### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Stamina();
    if (Truth(value < 15))
    {
        UO.Print("Known stamina is below the movement threshold of 15");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stamina-3-vollständige-hilfsfunktion-readvalue--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion ReadValue – Skriptklasse

**Parameter und Ablauf:**

- Dieser Name hat keine Form mit ID. ReadValue ohne Parameter liest self; Die beiden Anrufe werden durch UO.Wait(1000) getrennt. Beim Vergleich zweier Snapshots können Zwischenänderungen übersehen werden.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Stamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-str"></a>
## UO.Str

[Українська](UO-Topic-character-Part-4#uo-str) · [Русский](RU-UO-Topic-character-Part-4#uo-str) · [English](EN-UO-Topic-character-Part-4#uo-str) · [Deutsch](DE-UO-Topic-character-Part-4#uo-str) · [Français](FR-UO-Topic-character-Part-4#uo-str) · [Italiano](IT-UO-Topic-character-Part-4#uo-str) · [Español](ES-UO-Topic-character-Part-4#uo-str) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-str) · [日本語](JA-UO-Topic-character-Part-4#uo-str) · [한국어](KO-UO-Topic-character-Part-4#uo-str)

<a name="uo-str-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Str();
```

Liest die aktuelle Leistung (Strength, Konvert.ToString) des Zeichens.

<a name="uo-str-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-str-rückgabewert"></a>
### Rückgabewert

int – aktuelle Statistikpunkte, 0..65535 im Client-Modell; nicht Prozentsatz, ID, Fähigkeit, Sperrmodus oder bool. 0 bedeutet auch fehlendes/gelöschtes Zeichen oder unzugängliches Objekt. Vergleichen Sie mit der numerischen Anforderung, nicht == true. Dies ist keine statistische Obergrenze oder ein garantierter Basiswert ohne Modifikatoren.

<a name="uo-str-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Liest Player.Strength, wenn Player existiert und nicht zerstört wurde; andernfalls 0. Ein vorhandener toter Charakter ist kein entferntes Objekt. Der Wert wird nicht aus HP, Mana oder Ausdauer berechnet.
- GetStr/GetInt/GetDex akzeptieren ObjID. PlayerMobile-Daten sind nur für self verfügbar; für ein weiteres serial - 0, auch für geladenes mobile. Die Eigenschaften einer anderen Person werden nicht ersetzt oder erraten.
- Aufrufen von Lesevorgängen im Spielstream mit der Möglichkeit, das Warten per Skript abzubrechen. Fragt den Status nicht ab, öffnet kein Ziel, sendet kein Paket, ändert die Eigenschaften nicht und fügt keine Verzögerung hinzu.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- Äquivalente Merkmalsnamen mit UO. und ohne Groß- und Kleinschreibung: `Convert.ToString Strength GetStr GetStrength`.

<a name="uo-str-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-str-1-punkte-lesen-und-anzeigen---direktes-skript"></a>
#### 1. Punkte lesen und anzeigen - direktes Skript

**Parameter und Ablauf:**

- value speichert das numerische Ergebnis; Convert.ToString formatiert es nur für das Magazin. Es gibt keine Argumente oder Charakteraktionen.

```csharp
var value = UO.Str();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="uo-str-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- vor und nach separaten 1000 ms; UO.Wait zum Beispiel hinzugefügt. change=after-before kann positiv, null oder negativ sein. An sich unterscheidet es nicht zwischen allen Zwischenaktualisierungen und dem Verlassen der Welt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Str();
    await Delay(1000);
    var after = UO.Str();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-str-3-vollständige-anforderungsvalidierungsfunktion--skriptklasse"></a>
#### 3. Vollständige Anforderungsvalidierungsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Minimum=80 ist ein Beispiel für eine Anforderung, kein Client-Limit. AttributeAtLeast(Minimum) lehnt das fehlende Zeichen ab, liest das Merkmal einmal und gibt bool zurück: true oder false, wenn >= Minimum. Die logische Bedeutung ergibt sich aus dem Vergleich, nicht aus dem Merkmal selbst.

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

        var value = UO.Str();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-strength"></a>
## UO.Strength

[Українська](UO-Topic-character-Part-4#uo-strength) · [Русский](RU-UO-Topic-character-Part-4#uo-strength) · [English](EN-UO-Topic-character-Part-4#uo-strength) · [Deutsch](DE-UO-Topic-character-Part-4#uo-strength) · [Français](FR-UO-Topic-character-Part-4#uo-strength) · [Italiano](IT-UO-Topic-character-Part-4#uo-strength) · [Español](ES-UO-Topic-character-Part-4#uo-strength) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-strength) · [日本語](JA-UO-Topic-character-Part-4#uo-strength) · [한국어](KO-UO-Topic-character-Part-4#uo-strength)

<a name="uo-strength-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Strength();
```

Liest die aktuelle Leistung (Strength, Konvert.ToString) des Zeichens.

<a name="uo-strength-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-strength-rückgabewert"></a>
### Rückgabewert

int – aktuelle Statistikpunkte, 0..65535 im Client-Modell; nicht Prozentsatz, ID, Fähigkeit, Sperrmodus oder bool. 0 bedeutet auch fehlendes/gelöschtes Zeichen oder unzugängliches Objekt. Vergleichen Sie mit der numerischen Anforderung, nicht == true. Dies ist keine statistische Obergrenze oder ein garantierter Basiswert ohne Modifikatoren.

<a name="uo-strength-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Liest Player.Strength, wenn Player existiert und nicht zerstört wurde; andernfalls 0. Ein vorhandener toter Charakter ist kein entferntes Objekt. Der Wert wird nicht aus HP, Mana oder Ausdauer berechnet.
- GetStr/GetInt/GetDex akzeptieren ObjID. PlayerMobile-Daten sind nur für self verfügbar; für ein weiteres serial - 0, auch für geladenes mobile. Die Eigenschaften einer anderen Person werden nicht ersetzt oder erraten.
- Aufrufen von Lesevorgängen im Spielstream mit der Möglichkeit, das Warten per Skript abzubrechen. Fragt den Status nicht ab, öffnet kein Ziel, sendet kein Paket, ändert die Eigenschaften nicht und fügt keine Verzögerung hinzu.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- Äquivalente Merkmalsnamen mit UO. und ohne Groß- und Kleinschreibung: `Convert.ToString Strength GetStr GetStrength`.

<a name="uo-strength-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-strength-1-punkte-lesen-und-anzeigen---direktes-skript"></a>
#### 1. Punkte lesen und anzeigen - direktes Skript

**Parameter und Ablauf:**

- value speichert das numerische Ergebnis; Convert.ToString formatiert es nur für das Magazin. Es gibt keine Argumente oder Charakteraktionen.

```csharp
var value = UO.Strength();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="uo-strength-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- vor und nach separaten 1000 ms; UO.Wait zum Beispiel hinzugefügt. change=after-before kann positiv, null oder negativ sein. An sich unterscheidet es nicht zwischen allen Zwischenaktualisierungen und dem Verlassen der Welt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Strength();
    await Delay(1000);
    var after = UO.Strength();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-strength-3-vollständige-anforderungsvalidierungsfunktion--skriptklasse"></a>
#### 3. Vollständige Anforderungsvalidierungsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Minimum=80 ist ein Beispiel für eine Anforderung, kein Client-Limit. AttributeAtLeast(Minimum) lehnt das fehlende Zeichen ab, liest das Merkmal einmal und gibt bool zurück: true oder false, wenn >= Minimum. Die logische Bedeutung ergibt sich aus dem Vergleich, nicht aus dem Merkmal selbst.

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

        var value = UO.Strength();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ticksdead"></a>
## UO.TicksDead

[Українська](UO-Topic-character-Part-4#uo-ticksdead) · [Русский](RU-UO-Topic-character-Part-4#uo-ticksdead) · [English](EN-UO-Topic-character-Part-4#uo-ticksdead) · [Deutsch](DE-UO-Topic-character-Part-4#uo-ticksdead) · [Français](FR-UO-Topic-character-Part-4#uo-ticksdead) · [Italiano](IT-UO-Topic-character-Part-4#uo-ticksdead) · [Español](ES-UO-Topic-character-Part-4#uo-ticksdead) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-ticksdead) · [日本語](JA-UO-Topic-character-Part-4#uo-ticksdead) · [한국어](KO-UO-Topic-character-Part-4#uo-ticksdead)

<a name="uo-ticksdead-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.TicksDead();
```

Liest oder markiert zum ersten Mal einen bemerkten Todesfall.

<a name="uo-ticksdead-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-ticksdead-rückgabewert"></a>
### Rückgabewert

int – UO.Timer in Zehntelsekunden ab Beginn der Laufzeit, zunächst 0. Nicht die Anzahl der Todesfälle und nicht die Dauer des Todes.

<a name="uo-ticksdead-verhalten"></a>
### Verhalten

- Wenn bei jedem Aufruf „bridge.Dead()!=0“ und „ticksDead==0“ gilt, wird Timer() gespeichert. Andernfalls wird das vorherige ticksDead zurückgegeben. Nach der Wiederbelebung wird das Feld durch diese Methode nicht zurückgesetzt.
- Dies ist die Markierung des ersten Aufrufs TicksDead zum Zeitpunkt des beobachteten Todes, nicht der genaue Zeitpunkt des Serverereignisses. In der ersten Zehntelsekunde kann der Wert von 0 zurückgesetzt werden.

<a name="uo-ticksdead-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-ticksdead-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest oder markiert zum ersten Mal einen bemerkten Todesfall.

```csharp
UO.Print(UO.TicksDead());
```

<a name="uo-ticksdead-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Wenn bei jedem Aufruf „bridge.Dead()!=0“ und „ticksDead==0“ gilt, wird Timer() gespeichert. Andernfalls wird das vorherige ticksDead zurückgegeben. Nach der Wiederbelebung wird das Feld durch diese Methode nicht zurückgesetzt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsDead()))
    {
        var stamp = UO.TicksDead();
        UO.Print(UO.Timer() - stamp);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ticksdead-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Dies ist die Markierung des ersten Aufrufs TicksDead zum Zeitpunkt des beobachteten Todes, nicht der genaue Zeitpunkt des Serverereignisses. In der ersten Zehntelsekunde kann der Wert von 0 zurückgesetzt werden.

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
        var before = UO.TicksDead();
        UO.Wait(500);
        UO.Print(before = UO.TicksDead());
        return null;
    }
}
```

---

<a name="uo-togglefly"></a>
## UO.ToggleFly

[Українська](UO-Topic-character-Part-4#uo-togglefly) · [Русский](RU-UO-Topic-character-Part-4#uo-togglefly) · [English](EN-UO-Topic-character-Part-4#uo-togglefly) · [Deutsch](DE-UO-Topic-character-Part-4#uo-togglefly) · [Français](FR-UO-Topic-character-Part-4#uo-togglefly) · [Italiano](IT-UO-Topic-character-Part-4#uo-togglefly) · [Español](ES-UO-Topic-character-Part-4#uo-togglefly) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-togglefly) · [日本語](JA-UO-Topic-character-Part-4#uo-togglefly) · [한국어](KO-UO-Topic-character-Part-4#uo-togglefly)

<a name="uo-togglefly-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ToggleFly();
```

Fordert den Wechsel des Fluges Ihres eigenen Gargoyle auf: vom Boden zum Flug, vom Flug zum Boden. Dies ist eine Aktion und UO.Flying() prüft nur den Status. Der Befehl ist vor einer Route nützlich, die einen bestimmten Modus erfordert.

<a name="uo-togglefly-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-togglefly-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Dies ist keine true/false oder Serverbestätigung. Überprüfen Sie das tatsächliche Ergebnis über UO.Flying(), nachdem die Serverantwort verarbeitet wurde.

<a name="uo-togglefly-verhalten"></a>
### Verhalten

- Die einzige Form ist UO.ToggleFly(), ohne ID, Koordinaten und Parameter true/false. Bezieht sich auf Ihren Charakter; Der Flug eines anderen mobile kann nicht geändert werden.
- Sendet eine Anfrage 0xBF mit einem Unterbefehl 0x0032. Der Aufruf selbst überprüft weder Rasse, Protokollversion, Serverberechtigungen noch den aktuellen Modus. Wählen Sie es für Ihren eigenen Gargoyle auf einem flugfähigen Server.
- Der Server fällt möglicherweise aus und die Statusaktualisierung erfolgt später. Rufen Sie ToggleFly nicht in einer Warteschleife auf: Ein erneuter Aufruf kann den vorherigen Wechsel abbrechen. Senden Sie eine Anfrage und lesen Sie Flying, bis das Zeitlimit überschritten wird.
- Die Höhe Z und das Flugzeichen sind unterschiedliche Daten. UO.Flying() gibt int 1/true oder 0/false zurück; false ist auch möglich, wenn kein Zeichen oder das alte Protokoll vorhanden ist.

<a name="uo-togglefly-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-togglefly-1-aktivieren-sie-bei-bedarf-den-flug-und-überprüfen-sie-das-ergebnis---direktes-skript"></a>
#### 1. Aktivieren Sie bei Bedarf den Flug und überprüfen Sie das Ergebnis - direktes Skript

**Parameter und Ablauf:**

- Das Beispiel gilt für Ihren Gargoyle auf einem flugunterstützenden Server. EnsureFlight(timeoutMs) gibt 1/true zurück, wenn ein Flug beobachtet wird, andernfalls 0/false. 2000 — Wartelimit in Millisekunden; prüft alle 50 ms. Wenn Sie bereits fliegen, wird ToggleFly nicht aufgerufen. Es wird höchstens eine Anfrage gesendet, dann wird der Antwortstatus überprüft. Skriptpausen/Scheduler-Verzögerungen können die Echtzeit verlängern.

```csharp
if (Truth(await EnsureFlight(2000)))
{
    UO.Print("Flight confirmed; ready for the next stage");
}
else
{
    UO.Print("Flight not confirmed; route was not started");
}

async Task<dynamic> EnsureFlight(dynamic timeoutMs)
{
    if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
    {
        return false;
    }
    if (Truth(UO.Flying()))
    {
        return true;
    }
    UO.ToggleFly();
    var waited = 0;
    while (Truth(waited < timeoutMs))
    {
        if (!(Truth(UO.Connected())))
        {
            return false;
        }
        if (Truth(UO.Flying()))
        {
            return true;
        }
        await Delay(50);
        waited += 50;
    }
    return UO.Flying();
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-togglefly-2-boarding-nur-während-des-fluges-anfordern--skriptfunktion"></a>
#### 2. Boarding nur während des Fluges anfordern – Skriptfunktion

**Parameter und Ablauf:**

- Bis 40 wartet 50 ms, nur eine Anfrage. Die Connected-Prüfung verhindert, dass eine Verbindungsunterbrechung als erfolgreiche Landung akzeptiert wird. Durch das Anhalten des Skripts kann sich die tatsächliche Zeit verlängern.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Flying()))
    {
        UO.ToggleFly();
        var checks = 0;
        while (Truth(UO.Connected()) && Truth(UO.Flying()) && Truth(checks < 40))
        {
            await Delay(50);
            checks += 1;
        }

        if (Truth(UO.Connected()) && !(Truth(UO.Flying())))
        {
            UO.Print("Landing state observed");
        }
        else
        {
            UO.Print("Landing not confirmed");
        }
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-togglefly-3-manueller-umschaltbefehl-für-hotkey--skriptklasse"></a>
#### 3. Manueller Umschaltbefehl für Hotkey – Skriptklasse

**Parameter und Ablauf:**

- Weisen Sie Main einer Taste für eine Schaltanforderung zu. Dies ist nicht EnsureFlight: Erneutes Drücken während der Landung des Fluges. Eine Tastenwiederholung oder zwei parallele Skripte können mehrere Anfragen senden; Hier ist kein Limiter verbaut.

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
        if (Truth(UO.Connected()) && !(Truth(UO.Dead())))
        {
            UO.ToggleFly();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-undress"></a>
## UO.Undress

[Українська](UO-Topic-character-Part-4#uo-undress) · [Русский](RU-UO-Topic-character-Part-4#uo-undress) · [English](EN-UO-Topic-character-Part-4#uo-undress) · [Deutsch](DE-UO-Topic-character-Part-4#uo-undress) · [Français](FR-UO-Topic-character-Part-4#uo-undress) · [Italiano](IT-UO-Topic-character-Part-4#uo-undress) · [Español](ES-UO-Topic-character-Part-4#uo-undress) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-undress) · [日本語](JA-UO-Topic-character-Part-4#uo-undress) · [한국어](KO-UO-Topic-character-Part-4#uo-undress)

<a name="uo-undress-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Undress();
```

Entfernt Kleidung und Rüstung aus den Schichten 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Hände, Haare, Bart, Rucksack, Reittier und Bank werden nicht beeinträchtigt.

<a name="uo-undress-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-undress-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – lokaler Vorgang akzeptiert, 0 (Bedingung nicht erfüllt) – Ablehnung. Dies ist keine Serverbestätigung, kein ID und keine Menge. Der Server kann später ausfallen. Überprüfen Sie nach der Beantwortung die tatsächliche Ausrüstung.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-undress-verhalten"></a>
### Verhalten

- Benötigt geladene Elemente und freies Ziehen mit der Hand. Beim Entfernen ist der eigentliche Rucksack self erforderlich; der Ersatzrucksack GrabBag wird nicht verwendet. Unbekannte, zerstörte und ungeeignete Artikel werden zurückgewiesen. Gegenstände anderer Personen können nicht über UnequipItems entfernt werden. Ein Set ist keine atomare Transaktion.
- EquipItems/UnequipItems gilt DressSpeed nach der akzeptierten Operation vor dem nächsten Element; Disarm/Undress - nach jeder belegten Ebene. Die Auszahlung respektiert zusätzlich DropDelay, wenn der Übertrag akzeptiert wird. Die gleichen Einstellungen anderer Laufzeiten ändern sich nicht; Die Beschleunigung setzt Servereinschränkungen nicht außer Kraft.
- Ein falsches Aufrufformular, ein unbekannter Layername oder ein Wert, der nicht in eine Zahl konvertierbar ist, können zu einem Skriptfehler anstelle von 0 führen. Der Geräte-Snapshot enthält nur bereits geladene Daten. Im Assistenten ist ChangeAndConfirm Layer=1 die rechte Hand: Übergeben Sie zum anderen die eigentliche Ebene.
- Für ein Array bedeutet 1, dass alle aufgelisteten Operationen akzeptiert werden; im Falle einer Ablehnung wird 0 zurückgegeben. Die restlichen Elemente werden weiterhin verarbeitet, es erfolgt kein Rollback. Ein leeres Array erzeugt 1 ohne Aktion. Disarm/Undress geben 1 auch dann, wenn die erforderlichen Ebenen bereits leer sind; Teilausfall ergibt 0.
- [UO.EquipItems](DE-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](DE-UO-Topic-character-Part-4#uo-unequipitems) · [UO.DressSpeed](DE-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](DE-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](DE-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-undress-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-undress-1-undress--ein-ausgewähltes-element-oder-eine-ausgewählte-ebene--direktes-skript"></a>
#### 1. Undress – Ein ausgewähltes Element oder eine ausgewählte Ebene – direktes Skript

**Parameter und Ablauf:**

- Wählen Sie zunächst den entsprechenden Gegenstand im Spiel aus: lasttarget – es ist ID. Im Beispiel Equip/WearItem erfordert die Ebene 1 eine Nebenhandwaffe. Unequip(1) entfernt die rechte Hand; Disarm/Undress arbeiten mit ihren eigenen festen Ebenen. Es gibt keine automatischen Wiederholungen nach einer Ablehnung.

```csharp
return UO.Undress();
```

<a name="uo-undress-2-undress--zwei-elemente-und-gespeichert-id--skriptfunktion"></a>
#### 2. Undress – Zwei Elemente und gespeichert ID – Skriptfunktion

**Parameter und Ablauf:**

- Zum Ausrüsten ist 0x0F5E ein Beispiel für ein Schwert, 0x1B76 ein Beispiel für einen Schild. FindType sucht sie unter den geladenen Gegenständen des Rucksacks, ASC wandelt das zurückgegebene Hex-ID um. Zum Entfernen werden die eigenen aktuellen Layer gelesen. Wenn das erforderliche Element nicht verfügbar ist, wird das Skript beendet. Das Array speichert zwei ID; Jeder Artikel wird vollständig übertragen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var first = UO.ObjAtLayerEx(5, UO.Self());
    var second = UO.ObjAtLayerEx(4, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    return UO.Undress();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-undress-3-undress--volle-funktion-mit-begrenzter-wartezeit--skriptklasse"></a>
#### 3. Undress – Volle Funktion mit begrenzter Wartezeit – Skriptklasse

**Parameter und Ablauf:**

- ChangeAndConfirm führt den Befehl einmal aus. Anschließend wird der Ist-Zustand bis zu 20 Mal mit einer Pause von 100 ms überprüft. 1 – die Prüfung hat den erwarteten Zustand festgestellt, 0 – Fehler oder abgelaufene Wartezeit. Dies ist das Ergebnis unseres Helfers, kein neuer integrierter Befehl. Auch der Aufruf des Vorgangs selbst kann einige Zeit in Anspruch nehmen.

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
        return ChangeAndConfirm();
        return null;
    }

    dynamic ChangeAndConfirm()
    {
        if (!(Truth(UO.Undress())))
        {
            return 0;
        }

        dynamic[] layers = new dynamic[checked((int)(16) + 1)];
        layers[0] = 3;
        layers[1] = 4;
        layers[2] = 5;
        layers[3] = 6;
        layers[4] = 7;
        layers[5] = 8;
        layers[6] = 10;
        layers[7] = 12;
        layers[8] = 13;
        layers[9] = 14;
        layers[10] = 17;
        layers[11] = 18;
        layers[12] = 19;
        layers[13] = 20;
        layers[14] = 22;
        layers[15] = 23;
        layers[16] = 24;
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            dynamic empty = true;
            for (int i = (int)(0); i <= ArrayLength(layers) - 1; i += (int)(1))
            {
                if (Truth(UO.ObjAtLayerEx(layers[i], UO.Self()) != 0))
                {
                    empty = false;
                }
            }

            if (Truth(empty))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-unequip"></a>
## UO.Unequip

[Українська](UO-Topic-character-Part-4#uo-unequip) · [Русский](RU-UO-Topic-character-Part-4#uo-unequip) · [English](EN-UO-Topic-character-Part-4#uo-unequip) · [Deutsch](DE-UO-Topic-character-Part-4#uo-unequip) · [Français](FR-UO-Topic-character-Part-4#uo-unequip) · [Italiano](IT-UO-Topic-character-Part-4#uo-unequip) · [Español](ES-UO-Topic-character-Part-4#uo-unequip) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-unequip) · [日本語](JA-UO-Topic-character-Part-4#uo-unequip) · [한국어](KO-UO-Topic-character-Part-4#uo-unequip)

<a name="uo-unequip-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Unequip(object? arg0);
```

Entfernt seinen Gegenstand aus der angegebenen Ebene in seinen eigenen Rucksack.

<a name="uo-unequip-parameter"></a>
### Parameter

- `layer` – Layer-Nummer, zum Beispiel 1 – rechts, 2 – links. Equip und Unequip akzeptieren auch einen Ebenennamen, wie zum Beispiel „Rhand“. WearItem verwendet eine Zahlenebene. Die Schicht muss zur tragbaren Schicht des Artikels passen; es ist nicht graphic und nicht ID.
- `Layer` – Layer-Nummer, zum Beispiel 1 – rechts, 2 – links. Equip und Unequip akzeptieren auch einen Ebenennamen, wie zum Beispiel „Rhand“. WearItem verwendet eine Zahlenebene. Die Schicht muss zur tragbaren Schicht des Artikels passen; es ist nicht graphic und nicht ID.

<a name="uo-unequip-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – lokaler Vorgang akzeptiert, 0 (Bedingung nicht erfüllt) – Ablehnung. Dies ist keine Serverbestätigung, kein ID und keine Menge. Der Server kann später ausfallen. Überprüfen Sie nach der Beantwortung die tatsächliche Ausrüstung.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-unequip-verhalten"></a>
### Verhalten

- Benötigt geladene Elemente und freies Ziehen mit der Hand. Beim Entfernen ist der eigentliche Rucksack self erforderlich; der Ersatzrucksack GrabBag wird nicht verwendet. Unbekannte, zerstörte und ungeeignete Artikel werden zurückgewiesen. Gegenstände anderer Personen können nicht über UnequipItems entfernt werden. Ein Set ist keine atomare Transaktion.
- EquipItems/UnequipItems gilt DressSpeed nach der akzeptierten Operation vor dem nächsten Element; Disarm/Undress - nach jeder belegten Ebene. Die Auszahlung respektiert zusätzlich DropDelay, wenn der Übertrag akzeptiert wird. Die gleichen Einstellungen anderer Laufzeiten ändern sich nicht; Die Beschleunigung setzt Servereinschränkungen nicht außer Kraft.
- Ein falsches Aufrufformular, ein unbekannter Layername oder ein Wert, der nicht in eine Zahl konvertierbar ist, können zu einem Skriptfehler anstelle von 0 führen. Der Geräte-Snapshot enthält nur bereits geladene Daten. Im Assistenten ist ChangeAndConfirm Layer=1 die rechte Hand: Übergeben Sie zum anderen die eigentliche Ebene.
- [UO.EquipItems](DE-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](DE-UO-Topic-character-Part-4#uo-unequipitems) · [UO.DressSpeed](DE-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](DE-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](DE-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-unequip-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-unequip-1-unequip--ein-ausgewähltes-element-oder-eine-ausgewählte-ebene--direktes-skript"></a>
#### 1. Unequip – Ein ausgewähltes Element oder eine ausgewählte Ebene – direktes Skript

**Parameter und Ablauf:**

- Wählen Sie zunächst den entsprechenden Gegenstand im Spiel aus: lasttarget – es ist ID. Im Beispiel Equip/WearItem erfordert die Ebene 1 eine Nebenhandwaffe. Unequip(1) entfernt die rechte Hand; Disarm/Undress arbeiten mit ihren eigenen festen Ebenen. Es gibt keine automatischen Wiederholungen nach einer Ablehnung.

```csharp
return UO.Unequip(1);
```

<a name="uo-unequip-2-unequip--zwei-elemente-und-gespeichert-id--skriptfunktion"></a>
#### 2. Unequip – Zwei Elemente und gespeichert ID – Skriptfunktion

**Parameter und Ablauf:**

- Zum Ausrüsten ist 0x0F5E ein Beispiel für ein Schwert, 0x1B76 ein Beispiel für einen Schild. FindType sucht sie unter den geladenen Gegenständen des Rucksacks, ASC wandelt das zurückgegebene Hex-ID um. Zum Entfernen werden die eigenen aktuellen Layer gelesen. Wenn das erforderliche Element nicht verfügbar ist, wird das Skript beendet. Das Array speichert zwei ID; Jeder Artikel wird vollständig übertragen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.Unequip(1);
    var secondOk = UO.Unequip(2);
    return firstOk != 0 && secondOk != 0;
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-unequip-3-unequip--volle-funktion-mit-begrenzter-wartezeit--skriptklasse"></a>
#### 3. Unequip – Volle Funktion mit begrenzter Wartezeit – Skriptklasse

**Parameter und Ablauf:**

- ChangeAndConfirm führt den Befehl einmal aus. Anschließend wird der Ist-Zustand bis zu 20 Mal mit einer Pause von 100 ms überprüft. 1 – die Prüfung hat den erwarteten Zustand festgestellt, 0 – Fehler oder abgelaufene Wartezeit. Dies ist das Ergebnis unseres Helfers, kein neuer integrierter Befehl. Auch der Aufruf des Vorgangs selbst kann einige Zeit in Anspruch nehmen.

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
        var item = UO.ObjAtLayerEx(1, UO.Self());
        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) != item))
        {
            return 0;
        }

        if (!(Truth(UO.Unequip(layer))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == 0))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-unequipitems"></a>
## UO.UnequipItems

[Українська](UO-Topic-character-Part-4#uo-unequipitems) · [Русский](RU-UO-Topic-character-Part-4#uo-unequipitems) · [English](EN-UO-Topic-character-Part-4#uo-unequipitems) · [Deutsch](DE-UO-Topic-character-Part-4#uo-unequipitems) · [Français](FR-UO-Topic-character-Part-4#uo-unequipitems) · [Italiano](IT-UO-Topic-character-Part-4#uo-unequipitems) · [Español](ES-UO-Topic-character-Part-4#uo-unequipitems) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-unequipitems) · [日本語](JA-UO-Topic-character-Part-4#uo-unequipitems) · [한국어](KO-UO-Topic-character-Part-4#uo-unequipitems)

<a name="uo-unequipitems-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.UnequipItems(object? arg0);
```

Nimmt die aufgeführten persönlichen Gegenstände in den Rucksack auf. ID des Artikels einer anderen Person entfernt Ihren Artikel nicht aus derselben Ebene.

<a name="uo-unequipitems-parameter"></a>
### Parameter

- `Items` – Erforderlich ID oder Array ID von Elementen. Array-Elemente sind Zahlen oder numerische Hex-Strings. Das einzelne Argument akzeptiert auch „lasttarget“/Name AddObject. Verwenden Sie für ein Array die Variablendeklaration items[1] für zwei Elemente an den Indizes 0 und 1. Es werden Dinge übertragen, keine Schichtnummern und nicht type.

<a name="uo-unequipitems-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – lokaler Vorgang akzeptiert, 0 (Bedingung nicht erfüllt) – Ablehnung. Dies ist keine Serverbestätigung, kein ID und keine Menge. Der Server kann später ausfallen. Überprüfen Sie nach der Beantwortung die tatsächliche Ausrüstung.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-unequipitems-verhalten"></a>
### Verhalten

- Benötigt geladene Elemente und freies Ziehen mit der Hand. Beim Entfernen ist der eigentliche Rucksack self erforderlich; der Ersatzrucksack GrabBag wird nicht verwendet. Unbekannte, zerstörte und ungeeignete Artikel werden zurückgewiesen. Gegenstände anderer Personen können nicht über UnequipItems entfernt werden. Ein Set ist keine atomare Transaktion.
- EquipItems/UnequipItems gilt DressSpeed nach der akzeptierten Operation vor dem nächsten Element; Disarm/Undress - nach jeder belegten Ebene. Die Auszahlung respektiert zusätzlich DropDelay, wenn der Übertrag akzeptiert wird. Die gleichen Einstellungen anderer Laufzeiten ändern sich nicht; Die Beschleunigung setzt Servereinschränkungen nicht außer Kraft.
- Ein falsches Aufrufformular, ein unbekannter Layername oder ein Wert, der nicht in eine Zahl konvertierbar ist, können zu einem Skriptfehler anstelle von 0 führen. Der Geräte-Snapshot enthält nur bereits geladene Daten. Im Assistenten ist ChangeAndConfirm Layer=1 die rechte Hand: Übergeben Sie zum anderen die eigentliche Ebene.
- Für ein Array bedeutet 1, dass alle aufgelisteten Operationen akzeptiert werden; im Falle einer Ablehnung wird 0 zurückgegeben. Die restlichen Elemente werden weiterhin verarbeitet, es erfolgt kein Rollback. Ein leeres Array erzeugt 1 ohne Aktion. Disarm/Undress geben 1 auch dann, wenn die erforderlichen Ebenen bereits leer sind; Teilausfall ergibt 0.
- [UO.EquipItems](DE-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](DE-UO-Topic-character-Part-4#uo-unequipitems) · [UO.DressSpeed](DE-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](DE-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](DE-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-unequipitems-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-unequipitems-1-unequipitems--ein-ausgewähltes-element-oder-eine-ausgewählte-ebene--direktes-skript"></a>
#### 1. UnequipItems – Ein ausgewähltes Element oder eine ausgewählte Ebene – direktes Skript

**Parameter und Ablauf:**

- Wählen Sie zunächst den entsprechenden Gegenstand im Spiel aus: lasttarget – es ist ID. Im Beispiel Equip/WearItem erfordert die Ebene 1 eine Nebenhandwaffe. Unequip(1) entfernt die rechte Hand; Disarm/Undress arbeiten mit ihren eigenen festen Ebenen. Es gibt keine automatischen Wiederholungen nach einer Ablehnung.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.UnequipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-unequipitems-2-unequipitems--zwei-elemente-und-gespeichert-id--skriptfunktion"></a>
#### 2. UnequipItems – Zwei Elemente und gespeichert ID – Skriptfunktion

**Parameter und Ablauf:**

- Zum Ausrüsten ist 0x0F5E ein Beispiel für ein Schwert, 0x1B76 ein Beispiel für einen Schild. FindType sucht sie unter den geladenen Gegenständen des Rucksacks, ASC wandelt das zurückgegebene Hex-ID um. Zum Entfernen werden die eigenen aktuellen Layer gelesen. Wenn das erforderliche Element nicht verfügbar ist, wird das Skript beendet. Das Array speichert zwei ID; Jeder Artikel wird vollständig übertragen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var first = UO.ObjAtLayerEx(1, UO.Self());
    var second = UO.ObjAtLayerEx(2, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.UnequipItems(items);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-unequipitems-3-unequipitems--volle-funktion-mit-begrenzter-wartezeit--skriptklasse"></a>
#### 3. UnequipItems – Volle Funktion mit begrenzter Wartezeit – Skriptklasse

**Parameter und Ablauf:**

- ChangeAndConfirm führt den Befehl einmal aus. Anschließend wird der Ist-Zustand bis zu 20 Mal mit einer Pause von 100 ms überprüft. 1 – die Prüfung hat den erwarteten Zustand festgestellt, 0 – Fehler oder abgelaufene Wartezeit. Dies ist das Ergebnis unseres Helfers, kein neuer integrierter Befehl. Auch der Aufruf des Vorgangs selbst kann einige Zeit in Anspruch nehmen.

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
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) != item))
        {
            return 0;
        }

        if (!(Truth(UO.UnequipItems(item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == 0))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-unsetarm"></a>
## UO.UnsetArm

[Українська](UO-Topic-character-Part-4#uo-unsetarm) · [Русский](RU-UO-Topic-character-Part-4#uo-unsetarm) · [English](EN-UO-Topic-character-Part-4#uo-unsetarm) · [Deutsch](DE-UO-Topic-character-Part-4#uo-unsetarm) · [Français](FR-UO-Topic-character-Part-4#uo-unsetarm) · [Italiano](IT-UO-Topic-character-Part-4#uo-unsetarm) · [Español](ES-UO-Topic-character-Part-4#uo-unsetarm) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-unsetarm) · [日本語](JA-UO-Topic-character-Part-4#uo-unsetarm) · [한국어](KO-UO-Topic-character-Part-4#uo-unsetarm)

<a name="uo-unsetarm-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UnsetArm(object? arg0);
```

Entfernt einen Eintrag für ein benanntes Waffenset, ohne den Charakter zu entwaffnen.

<a name="uo-unsetarm-parameter"></a>
### Parameter

- `name` – String-Name des Sets, z. B. „travel“ oder „battle“. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Kleidungsstücke und Waffen werden getrennt aufbewahrt, in beiden ist der gleiche Name erlaubt. Dies ist kein ID-Ding oder Dateiname. Nur SetDress erlaubt das Fehlen eines Namens: Dann wird für DressSavedSet/EquipDressSet ein separater Satz aufgezeichnet.

<a name="uo-unsetarm-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Ordnen Sie das Ergebnis nicht zu und vergleichen Sie es nicht mit true. Durch das Speichern und Löschen wird der Eintrag verändert, nicht das Gerät.

<a name="uo-unsetarm-verhalten"></a>
### Verhalten

- Kleidung: Schichten 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Waffen: nur 1 und 2. Haare, Bart, Rucksack, Tier und Bank sind in diesen Sets nicht enthalten.
- Bestimmte serial bereits geladene Dinge werden in eigenen Ebenen aufgezeichnet. Durch erneutes Speichern desselben Namens wird der Eintrag ersetzt. Auch leere Schichten machen Sinn: Bei der Wiederherstellung wird die entsprechende belegte Schicht in einen eigenen Rucksack freigegeben. Daher entfernt ein gespeicherter, vollständig leerer Satz Dinge aus seinen Ebenen.
- Der Satz wird im Laufzeitzustand gespeichert. Der Aufruf selbst erstellt keine Datei und garantiert nicht, dass der Satz in ein anderes Profil oder eine neue Laufzeit übertragen wird. Speichern Sie zunächst das gewünschte Set im gebrauchten Zustand. Das Laden/Speichern des allgemeinen Zustands des Clients ist ein separater Mechanismus.
- Die Löschung betrifft nur die Eingabe des ausgewählten Namens. Gegenstände bleiben auf dem Charakter, andere Namen und andere Arten von Sets sind davon nicht betroffen. Das erneute Löschen eines fehlenden Eintrags ist akzeptabel. Für UnsetDress und UnsetArm ist ein Name erforderlich.
- [UO.SetDress](DE-UO-Topic-character-Part-3#uo-setdress) · [UO.Dress](DE-UO-Topic-character#uo-dress) · [UO.DressSavedSet](DE-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](DE-UO-Topic-character-Part-3#uo-setarm) · [UO.Arm](DE-UO-Topic-character#uo-arm) · [UO.DressSpeed](DE-UO-Topic-character#uo-dressspeed)
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-unsetarm-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-unsetarm-1-direkte-nutzung--direktes-skript"></a>
#### 1. Direkte Nutzung – direktes Skript

**Parameter und Ablauf:**

- Nur der angegebene Eintrag wird gelöscht. Kleidung/Waffen können nicht entfernt werden.

```csharp
UO.UnsetArm("battle");
```

<a name="uo-unsetarm-2-namen-und-abfragemodus--skriptfunktion"></a>
#### 2. Namen und Abfragemodus – Skriptfunktion

**Parameter und Ablauf:**

- Die Namen Reisen und Kampf werden separat gelöscht. Der gleiche Name eines anderen Satztyps bleibt erhalten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.UnsetArm("travel");
    UO.UnsetArm("battle");
    return null;
}
```

<a name="uo-unsetarm-3-vollständiges-hilfsskript--skriptklasse"></a>
#### 3. Vollständiges Hilfsskript – Skriptklasse

**Parameter und Ablauf:**

- CleanupSets ist eine vollständig deklarierte Prozedur zum Bereinigen zweier Eigennamen. Präfix generiert Eintragsnamen, keine Dateipfade.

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
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetArm(prefix + "travel");
        UO.UnsetArm(prefix + "battle");
    }
}
```

---

<a name="uo-unsetdress"></a>
## UO.UnsetDress

[Українська](UO-Topic-character-Part-4#uo-unsetdress) · [Русский](RU-UO-Topic-character-Part-4#uo-unsetdress) · [English](EN-UO-Topic-character-Part-4#uo-unsetdress) · [Deutsch](DE-UO-Topic-character-Part-4#uo-unsetdress) · [Français](FR-UO-Topic-character-Part-4#uo-unsetdress) · [Italiano](IT-UO-Topic-character-Part-4#uo-unsetdress) · [Español](ES-UO-Topic-character-Part-4#uo-unsetdress) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-unsetdress) · [日本語](JA-UO-Topic-character-Part-4#uo-unsetdress) · [한국어](KO-UO-Topic-character-Part-4#uo-unsetdress)

<a name="uo-unsetdress-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UnsetDress(object? arg0);
```

Löscht einen Eintrag für ein benanntes Kleidungsstück, ohne die Artikel zu entfernen.

<a name="uo-unsetdress-parameter"></a>
### Parameter

- `name` – String-Name des Sets, z. B. „travel“ oder „battle“. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Kleidungsstücke und Waffen werden getrennt aufbewahrt, in beiden ist der gleiche Name erlaubt. Dies ist kein ID-Ding oder Dateiname. Nur SetDress erlaubt das Fehlen eines Namens: Dann wird für DressSavedSet/EquipDressSet ein separater Satz aufgezeichnet.

<a name="uo-unsetdress-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Ordnen Sie das Ergebnis nicht zu und vergleichen Sie es nicht mit true. Durch das Speichern und Löschen wird der Eintrag verändert, nicht das Gerät.

<a name="uo-unsetdress-verhalten"></a>
### Verhalten

- Kleidung: Schichten 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Waffen: nur 1 und 2. Haare, Bart, Rucksack, Tier und Bank sind in diesen Sets nicht enthalten.
- Bestimmte serial bereits geladene Dinge werden in eigenen Ebenen aufgezeichnet. Durch erneutes Speichern desselben Namens wird der Eintrag ersetzt. Auch leere Schichten machen Sinn: Bei der Wiederherstellung wird die entsprechende belegte Schicht in einen eigenen Rucksack freigegeben. Daher entfernt ein gespeicherter, vollständig leerer Satz Dinge aus seinen Ebenen.
- Der Satz wird im Laufzeitzustand gespeichert. Der Aufruf selbst erstellt keine Datei und garantiert nicht, dass der Satz in ein anderes Profil oder eine neue Laufzeit übertragen wird. Speichern Sie zunächst das gewünschte Set im gebrauchten Zustand. Das Laden/Speichern des allgemeinen Zustands des Clients ist ein separater Mechanismus.
- Die Löschung betrifft nur die Eingabe des ausgewählten Namens. Gegenstände bleiben auf dem Charakter, andere Namen und andere Arten von Sets sind davon nicht betroffen. Das erneute Löschen eines fehlenden Eintrags ist akzeptabel. Für UnsetDress und UnsetArm ist ein Name erforderlich.
- [UO.SetDress](DE-UO-Topic-character-Part-3#uo-setdress) · [UO.Dress](DE-UO-Topic-character#uo-dress) · [UO.DressSavedSet](DE-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](DE-UO-Topic-character-Part-3#uo-setarm) · [UO.Arm](DE-UO-Topic-character#uo-arm) · [UO.DressSpeed](DE-UO-Topic-character#uo-dressspeed)
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-unsetdress-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-unsetdress-1-direkte-nutzung--direktes-skript"></a>
#### 1. Direkte Nutzung – direktes Skript

**Parameter und Ablauf:**

- Nur der angegebene Eintrag wird gelöscht. Kleidung/Waffen können nicht entfernt werden.

```csharp
UO.UnsetDress("travel");
```

<a name="uo-unsetdress-2-namen-und-abfragemodus--skriptfunktion"></a>
#### 2. Namen und Abfragemodus – Skriptfunktion

**Parameter und Ablauf:**

- Die Namen Reisen und Kampf werden separat gelöscht. Der gleiche Name eines anderen Satztyps bleibt erhalten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.UnsetDress("travel");
    UO.UnsetDress("battle");
    return null;
}
```

<a name="uo-unsetdress-3-vollständiges-hilfsskript--skriptklasse"></a>
#### 3. Vollständiges Hilfsskript – Skriptklasse

**Parameter und Ablauf:**

- CleanupSets ist eine vollständig deklarierte Prozedur zum Bereinigen zweier Eigennamen. Präfix generiert Eintragsnamen, keine Dateipfade.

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
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetDress(prefix + "travel");
        UO.UnsetDress(prefix + "battle");
    }
}
```

---

<a name="uo-useotherpaperdollscroll"></a>
## UO.UseOtherPaperdollScroll

[Українська](UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [Русский](RU-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [English](EN-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [Deutsch](DE-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [Français](FR-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [Italiano](IT-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [Español](ES-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [日本語](JA-UO-Topic-character-Part-4#uo-useotherpaperdollscroll) · [한국어](KO-UO-Topic-character-Part-4#uo-useotherpaperdollscroll)

<a name="uo-useotherpaperdollscroll-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UseOtherPaperdollScroll(object? arg0);
```

Verwendet das angegebene serial via Bridge.UseObject und öffnet normalerweise die Paperdoll des Charakters.

<a name="uo-useotherpaperdollscroll-parameter"></a>
### Parameter

- `id` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `ObjID` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `serialOrName` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

<a name="uo-useotherpaperdollscroll-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-useotherpaperdollscroll-verhalten"></a>
### Verhalten

- ObjID bezieht sich auf das Zeichen, nicht auf die Scroll-Schaltfläche ID. Der Aufruf liest die Paperdoll-Struktur nicht und wartet nicht darauf, dass sie geöffnet wird.
- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

<a name="uo-useotherpaperdollscroll-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-useotherpaperdollscroll-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Verwendet das angegebene serial via Bridge.UseObject und öffnet normalerweise die Paperdoll des Charakters.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.UseOtherPaperdollScroll(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useotherpaperdollscroll-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ObjID bezieht sich auf das Zeichen, nicht auf die Scroll-Schaltfläche ID. Der Aufruf liest die Paperdoll-Struktur nicht und wartet nicht darauf, dass sie geöffnet wird.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.UseOtherPaperdollScroll(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useotherpaperdollscroll-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.UseOtherPaperdollScroll(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-useselfpaperdollscroll"></a>
## UO.UseSelfPaperdollScroll

[Українська](UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [Русский](RU-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [English](EN-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [Deutsch](DE-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [Français](FR-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [Italiano](IT-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [Español](ES-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [日本語](JA-UO-Topic-character-Part-4#uo-useselfpaperdollscroll) · [한국어](KO-UO-Topic-character-Part-4#uo-useselfpaperdollscroll)

<a name="uo-useselfpaperdollscroll-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.UseSelfPaperdollScroll();
```

Verwendet den aktuellen Charakter und öffnet normalerweise eine Paperdoll.

<a name="uo-useselfpaperdollscroll-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-useselfpaperdollscroll-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-useselfpaperdollscroll-verhalten"></a>
### Verhalten

- ExecuteClientApiCompatibility ruft Brücke.UseObject(Brücke.Self) auf. Es gibt kein separates Lesen oder Klicken des Paperdoll-Elements; Dies ist die normale Anfrage UseObject für self.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

<a name="uo-useselfpaperdollscroll-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-useselfpaperdollscroll-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Verwendet den aktuellen Charakter und öffnet normalerweise eine Paperdoll.

```csharp
UO.UseSelfPaperdollScroll();
```

<a name="uo-useselfpaperdollscroll-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteClientApiCompatibility ruft Brücke.UseObject(Brücke.Self) auf. Es gibt kein separates Lesen oder Klicken des Paperdoll-Elements; Dies ist die normale Anfrage UseObject für self.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Self() != 0))
    {
        UO.UseSelfPaperdollScroll();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-useselfpaperdollscroll-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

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
        UO.UseSelfPaperdollScroll();
        UO.Wait(500);
        UO.Print(UO.Name());
        return null;
    }
}
```

---

<a name="uo-wearitem"></a>
## UO.WearItem

[Українська](UO-Topic-character-Part-4#uo-wearitem) · [Русский](RU-UO-Topic-character-Part-4#uo-wearitem) · [English](EN-UO-Topic-character-Part-4#uo-wearitem) · [Deutsch](DE-UO-Topic-character-Part-4#uo-wearitem) · [Français](FR-UO-Topic-character-Part-4#uo-wearitem) · [Italiano](IT-UO-Topic-character-Part-4#uo-wearitem) · [Español](ES-UO-Topic-character-Part-4#uo-wearitem) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-wearitem) · [日本語](JA-UO-Topic-character-Part-4#uo-wearitem) · [한국어](KO-UO-Topic-character-Part-4#uo-wearitem)

<a name="uo-wearitem-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.WearItem(object? arg0, object? arg1);
```

Rüstet den ausgewählten Gegenstand auf der Zahlenebene deines Charakters aus.

<a name="uo-wearitem-parameter"></a>
### Parameter

- `layer` – Layer-Nummer, zum Beispiel 1 – rechts, 2 – links. Equip und Unequip akzeptieren auch einen Ebenennamen, wie zum Beispiel „Rhand“. WearItem verwendet eine Zahlenebene. Die Schicht muss zur tragbaren Schicht des Artikels passen; es ist nicht graphic und nicht ID.
- `Layer` – Layer-Nummer, zum Beispiel 1 – rechts, 2 – links. Equip und Unequip akzeptieren auch einen Ebenennamen, wie zum Beispiel „Rhand“. WearItem verwendet eine Zahlenebene. Die Schicht muss zur tragbaren Schicht des Artikels passen; es ist nicht graphic und nicht ID.
- `id` – ID des spezifischen geladenen Dings: Ganzzahl, Hex-String, „lasttarget“ oder Name AddObject. Das ist nicht type. Beispiel: 0x0F5E sucht zuerst nach dem Schwert von graphic und erhält es von ID.
- `ObjID` – ID des spezifischen geladenen Dings: Ganzzahl, Hex-String, „lasttarget“ oder Name AddObject. Das ist nicht type. Beispiel: 0x0F5E sucht zuerst nach dem Schwert von graphic und erhält es von ID.

<a name="uo-wearitem-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – lokaler Vorgang akzeptiert, 0 (Bedingung nicht erfüllt) – Ablehnung. Dies ist keine Serverbestätigung, kein ID und keine Menge. Der Server kann später ausfallen. Überprüfen Sie nach der Beantwortung die tatsächliche Ausrüstung.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-wearitem-verhalten"></a>
### Verhalten

- Benötigt geladene Elemente und freies Ziehen mit der Hand. Beim Entfernen ist der eigentliche Rucksack self erforderlich; der Ersatzrucksack GrabBag wird nicht verwendet. Unbekannte, zerstörte und ungeeignete Artikel werden zurückgewiesen. Gegenstände anderer Personen können nicht über UnequipItems entfernt werden. Ein Set ist keine atomare Transaktion.
- EquipItems/UnequipItems gilt DressSpeed nach der akzeptierten Operation vor dem nächsten Element; Disarm/Undress - nach jeder belegten Ebene. Die Auszahlung respektiert zusätzlich DropDelay, wenn der Übertrag akzeptiert wird. Die gleichen Einstellungen anderer Laufzeiten ändern sich nicht; Die Beschleunigung setzt Servereinschränkungen nicht außer Kraft.
- Ein falsches Aufrufformular, ein unbekannter Layername oder ein Wert, der nicht in eine Zahl konvertierbar ist, können zu einem Skriptfehler anstelle von 0 führen. Der Geräte-Snapshot enthält nur bereits geladene Daten. Im Assistenten ist ChangeAndConfirm Layer=1 die rechte Hand: Übergeben Sie zum anderen die eigentliche Ebene.
- [UO.EquipItems](DE-UO-Topic-character#uo-equipitems) · [UO.UnequipItems](DE-UO-Topic-character-Part-4#uo-unequipitems) · [UO.DressSpeed](DE-UO-Topic-character#uo-dressspeed) · [UO.DropDelay](DE-UO-Topic-items#uo-dropdelay) · [UO.ObjAtLayerEx](DE-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-wearitem-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-wearitem-1-wearitem--ein-ausgewähltes-element-oder-eine-ausgewählte-ebene--direktes-skript"></a>
#### 1. WearItem – Ein ausgewähltes Element oder eine ausgewählte Ebene – direktes Skript

**Parameter und Ablauf:**

- Wählen Sie zunächst den entsprechenden Gegenstand im Spiel aus: lasttarget – es ist ID. Im Beispiel Equip/WearItem erfordert die Ebene 1 eine Nebenhandwaffe. Unequip(1) entfernt die rechte Hand; Disarm/Undress arbeiten mit ihren eigenen festen Ebenen. Es gibt keine automatischen Wiederholungen nach einer Ablehnung.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.WearItem(1, item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-wearitem-2-wearitem--zwei-elemente-und-gespeichert-id--skriptfunktion"></a>
#### 2. WearItem – Zwei Elemente und gespeichert ID – Skriptfunktion

**Parameter und Ablauf:**

- Zum Ausrüsten ist 0x0F5E ein Beispiel für ein Schwert, 0x1B76 ein Beispiel für einen Schild. FindType sucht sie unter den geladenen Gegenständen des Rucksacks, ASC wandelt das zurückgegebene Hex-ID um. Zum Entfernen werden die eigenen aktuellen Layer gelesen. Wenn das erforderliche Element nicht verfügbar ist, wird das Skript beendet. Das Array speichert zwei ID; Jeder Artikel wird vollständig übertragen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.WearItem(1, first);
    var secondOk = UO.WearItem(2, second);
    return firstOk != 0 && secondOk != 0;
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

<a name="uo-wearitem-3-wearitem--volle-funktion-mit-begrenzter-wartezeit--skriptklasse"></a>
#### 3. WearItem – Volle Funktion mit begrenzter Wartezeit – Skriptklasse

**Parameter und Ablauf:**

- ChangeAndConfirm führt den Befehl einmal aus. Anschließend wird der Ist-Zustand bis zu 20 Mal mit einer Pause von 100 ms überprüft. 1 – die Prüfung hat den erwarteten Zustand festgestellt, 0 – Fehler oder abgelaufene Wartezeit. Dies ist das Ergebnis unseres Helfers, kein neuer integrierter Befehl. Auch der Aufruf des Vorgangs selbst kann einige Zeit in Anspruch nehmen.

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
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.WearItem(layer, item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-weight"></a>
## UO.Weight

[Українська](UO-Topic-character-Part-4#uo-weight) · [Русский](RU-UO-Topic-character-Part-4#uo-weight) · [English](EN-UO-Topic-character-Part-4#uo-weight) · [Deutsch](DE-UO-Topic-character-Part-4#uo-weight) · [Français](FR-UO-Topic-character-Part-4#uo-weight) · [Italiano](IT-UO-Topic-character-Part-4#uo-weight) · [Español](ES-UO-Topic-character-Part-4#uo-weight) · [繁體中文](ZH-TW-UO-Topic-character-Part-4#uo-weight) · [日本語](JA-UO-Topic-character-Part-4#uo-weight) · [한국어](KO-UO-Topic-character-Part-4#uo-weight)

<a name="uo-weight-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Weight();
```

Liest den Statuszähler deines Charakters: aktuelles Gewicht in Steinen.

<a name="uo-weight-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-weight-rückgabewert"></a>
### Rückgabewert

int – aktuelles Gewicht in Steinen, 0..65535 im Client-Modell. 0 kann ein echter Wert, keine Daten oder ein fehlender/zerstörter Player sein. Dies ist eine Menge, nicht bool, ID oder type: 1 bedeutet eine Einheit, nicht Erfolg. Der Befehl iteriert nicht über Objekte und gibt kein Array zurück.

<a name="uo-weight-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.Weight, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- Weight liest das vom Server gemeldete Gesamtgewicht in Steinen. Welche Gewichte von Körper, Ausrüstung und beiliegenden Taschen in der Menge enthalten sind, ergibt sich aus den Regeln der Scherbe. Das Team geht nicht durch die Behälter, addiert die Gewichte der Artikel nicht und aktualisiert auch nicht die geschlossenen Beutel. Dies ist weder die Weight-Eigenschaft eines einzelnen Artikels noch die Anzahl der Artikel.
- CharacterStatus prüft vor der Aktualisierung den erforderlichen Text. Weight ist in seinem eigenen erweiterten Status verfügbar, Slots – ab type 3, Luck – ab type 4, Server WeightMax – ab type 5. Ein kompaktes/altes Paket ohne optionalen Zähler verlässt seinen vorherigen Cache. Der neue Spieler beginnt bei Null; Der Anruf beweist nicht den Erhalt eines neuen Status.
- RegisterCharacterGetterAliases fügt fehlende Funktionen ohne Argumente und Inline-Namen für das Feld hinzu. Vorhandene Kompatibilitätszweige lesen dasselbe Bridge-Feld. Die Groß-/Kleinschreibung des Namens ist nicht wichtig; Intrinsic ohne Klammern wird erneut gelesen, wenn es nicht durch eine Variable überschrieben wird.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.

<a name="uo-weight-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-weight-1-gespeicherten-zähler-anzeigen--direktes-skript"></a>
#### 1. Gespeicherten Zähler anzeigen – direktes Skript

**Parameter und Ablauf:**

- value speichert einen Aufruf ohne Argumente für sein eigenes Zeichen; Convert.ToString formatiert die Zahl für das Protokoll, ohne ihre Bedeutung zu ändern.

```csharp
var value = UO.Weight();
UO.Print("Weight: " + Convert.ToString(value));
```

<a name="uo-weight-2-änderung-beobachten--skriptfunktion"></a>
#### 2. Änderung beobachten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait(500) trennt Vorher und Nachher um 500 Millisekunden. Die Differenz kann positiv, null oder negativ sein; Zwischenaktualisierungen und Charakteränderungen können übersprungen werden. Pause ist ein Beispiel.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Weight();
    await Delay(500);
    var after = UO.Weight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-weight-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- CanCarry(extra) erhält zusätzliches Gewicht in Steinen; 10 ist ein Beispiel, nicht die Anzahl der Stapel. Lehnt negatives Extra, kein Spieler oder Maximum <= 0 ab, liest das aktuelle Gewicht und Limit und gibt dann bool zurück: true oder false durch Extra <= Maximum – aktuell. Durch Subtraktion wird ein aktueller + zusätzlicher Überlauf vermieden. Bei Überladung ist das Ergebnis false, auch für extra=0. Dies ist eine lokale Bewertung, keine Serverlösung; Lesevorgänge sind nicht atomar und die Nullgewichtung ist möglicherweise unbekannt.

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

        var current = UO.Weight();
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
