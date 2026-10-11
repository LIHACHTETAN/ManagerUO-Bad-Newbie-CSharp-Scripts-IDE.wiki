[Українська](UO-Topic-character-Part-3) · [Русский](RU-UO-Topic-character-Part-3) · [English](EN-UO-Topic-character-Part-3) · [Deutsch](DE-UO-Topic-character-Part-3) · [Français](FR-UO-Topic-character-Part-3) · [Italiano](IT-UO-Topic-character-Part-3) · [Español](ES-UO-Topic-character-Part-3) · [繁體中文](ZH-TW-UO-Topic-character-Part-3) · [日本語](JA-UO-Topic-character-Part-3) · [한국어](KO-UO-Topic-character-Part-3)

# Charakter — 3

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## Referenzteile

[1](DE-UO-Topic-character) · [2](DE-UO-Topic-character-Part-2) · [3](DE-UO-Topic-character-Part-3) · [4](DE-UO-Topic-character-Part-4)

## Vollständige Befehlsreferenz

---

<a name="uo-intelligence"></a>
## UO.Intelligence

[Українська](UO-Topic-character-Part-3#uo-intelligence) · [Русский](RU-UO-Topic-character-Part-3#uo-intelligence) · [English](EN-UO-Topic-character-Part-3#uo-intelligence) · [Deutsch](DE-UO-Topic-character-Part-3#uo-intelligence) · [Français](FR-UO-Topic-character-Part-3#uo-intelligence) · [Italiano](IT-UO-Topic-character-Part-3#uo-intelligence) · [Español](ES-UO-Topic-character-Part-3#uo-intelligence) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-intelligence) · [日本語](JA-UO-Topic-character-Part-3#uo-intelligence) · [한국어](KO-UO-Topic-character-Part-3#uo-intelligence)

<a name="uo-intelligence-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Intelligence();
```

Liest die aktuelle Intelligenz (Intelligence, INT) des Charakters.

<a name="uo-intelligence-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-intelligence-rückgabewert"></a>
### Rückgabewert

int – aktuelle Statistikpunkte, 0..65535 im Client-Modell; nicht Prozentsatz, ID, Fähigkeit, Sperrmodus oder bool. 0 bedeutet auch fehlendes/gelöschtes Zeichen oder unzugängliches Objekt. Vergleichen Sie mit der numerischen Anforderung, nicht == true. Dies ist keine statistische Obergrenze oder ein garantierter Basiswert ohne Modifikatoren.

<a name="uo-intelligence-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Liest Player.Intelligence, wenn Player existiert und nicht zerstört wurde; andernfalls 0. Ein vorhandener toter Charakter ist kein entferntes Objekt. Der Wert wird nicht aus HP, Mana oder Ausdauer berechnet.
- GetStr/GetInt/GetDex akzeptieren ObjID. PlayerMobile-Daten sind nur für self verfügbar; für ein weiteres serial - 0, auch für geladenes mobile. Die Eigenschaften einer anderen Person werden nicht ersetzt oder erraten.
- Aufrufen von Lesevorgängen im Spielstream mit der Möglichkeit, das Warten per Skript abzubrechen. Fragt den Status nicht ab, öffnet kein Ziel, sendet kein Paket, ändert die Eigenschaften nicht und fügt keine Verzögerung hinzu.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- Äquivalente Merkmalsnamen mit UO. und ohne Groß- und Kleinschreibung: `Int Intelligence GetInt GetIntelligence`.

<a name="uo-intelligence-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-intelligence-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Intelligence();
UO.Print("Intelligence: " + Convert.ToString(result));
```

<a name="uo-intelligence-1-punkte-lesen-und-anzeigen---direktes-skript"></a>
#### 1. Punkte lesen und anzeigen - direktes Skript

**Parameter und Ablauf:**

- value speichert das numerische Ergebnis; Convert.ToString formatiert es nur für das Magazin. Es gibt keine Argumente oder Charakteraktionen.

```csharp
var value = UO.Intelligence();
UO.Print("Intelligence: " + Convert.ToString(value));
```

<a name="uo-intelligence-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- vor und nach separaten 1000 ms; UO.Wait zum Beispiel hinzugefügt. change=after-before kann positiv, null oder negativ sein. An sich unterscheidet es nicht zwischen allen Zwischenaktualisierungen und dem Verlassen der Welt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Intelligence();
    await Delay(1000);
    var after = UO.Intelligence();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-intelligence-3-vollständige-anforderungsvalidierungsfunktion--skriptklasse"></a>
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

        var value = UO.Intelligence();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isalive"></a>
## UO.IsAlive

[Українська](UO-Topic-character-Part-3#uo-isalive) · [Русский](RU-UO-Topic-character-Part-3#uo-isalive) · [English](EN-UO-Topic-character-Part-3#uo-isalive) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isalive) · [Français](FR-UO-Topic-character-Part-3#uo-isalive) · [Italiano](IT-UO-Topic-character-Part-3#uo-isalive) · [Español](ES-UO-Topic-character-Part-3#uo-isalive) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isalive) · [日本語](JA-UO-Topic-character-Part-3#uo-isalive) · [한국어](KO-UO-Topic-character-Part-3#uo-isalive)

<a name="uo-isalive-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsAlive();
int UO.IsAlive(object? arg0);
```

Überprüft das Vorhandensein eines Objekts ohne Todeszeichen.

<a name="uo-isalive-parameter"></a>
### Parameter

- `value` – Optionales Objekt in den gezeigten Formen: serial nach Nummer/Hex-Zeichenfolge, self, lasttarget oder registrierter Name AddObject. Das ist nicht type. Lesen Sie ohne Argument self. Unbekannter Text führt in manchen Formularen zu einem Konvertierungsfehler; Überprüfen Sie den Namen, bevor Sie anrufen.

<a name="uo-isalive-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Prüfergebnis != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig. 1 – positiv serial existiert und ist nicht als tot markiert. Der berühmte Artikel gibt auch 1: Dies ist nicht der mobile-Filter. Ein totes/fehlendes Objekt gibt 0.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-isalive-verhalten"></a>
### Verhalten

- Liest das lokale Modell: öffnet das Ziel nicht, fordert keinen Status an, ändert das Flag nicht und sendet das Paket nicht. Ein zerstörtes Objekt gilt bereits als fehlend, bevor der Eintrag aus dem Wörterbuch gelöscht wird.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.

<a name="uo-isalive-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-isalive-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsAlive();
UO.Print("IsAlive: " + Convert.ToString(result));
```

<a name="uo-isalive-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv speichert das Ergebnis einmal; true und false definieren zwei Zweige. Print zeigt nur eine Beispielnachricht an.

```csharp
var active = UO.IsAlive();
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

<a name="uo-isalive-2-ausgewähltes-objekt-und-volle-funktion-readstate--skriptfunktion"></a>
#### 2. Ausgewähltes Objekt und volle Funktion ReadState – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget – zuvor ausgewähltes Objekt. Exists prüft, ob es vorhanden ist. obj ist der einzige Parameter ReadState; Die Funktion gibt das Ergebnis des Befehls ohne Änderung zurück. Seine Definition ist im kopierten Code enthalten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
    return UO.IsAlive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isalive-3-beachten-sie-eine-änderung-in-einer-halben-sekunde--skriptklasse"></a>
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
        var before = UO.IsAlive();
        await Delay(500);
        var after = UO.IsAlive();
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

---

<a name="uo-isdead"></a>
## UO.IsDead

[Українська](UO-Topic-character-Part-3#uo-isdead) · [Русский](RU-UO-Topic-character-Part-3#uo-isdead) · [English](EN-UO-Topic-character-Part-3#uo-isdead) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isdead) · [Français](FR-UO-Topic-character-Part-3#uo-isdead) · [Italiano](IT-UO-Topic-character-Part-3#uo-isdead) · [Español](ES-UO-Topic-character-Part-3#uo-isdead) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isdead) · [日本語](JA-UO-Topic-character-Part-3#uo-isdead) · [한국어](KO-UO-Topic-character-Part-3#uo-isdead)

<a name="uo-isdead-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsDead();
dynamic UO.IsDead(object? arg0);
```

Überprüft den Tod eines Charakters.

<a name="uo-isdead-parameter"></a>
### Parameter

- `ObjID` – Optionales Objekt in den gezeigten Formen: serial nach Nummer/Hex-Zeichenfolge, self, lasttarget oder registrierter Name AddObject. Das ist nicht type. Lesen Sie ohne Argument self. Unbekannter Text führt in manchen Formularen zu einem Konvertierungsfehler; Überprüfen Sie den Namen, bevor Sie anrufen.

<a name="uo-isdead-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Prüfergebnis != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig. 1 - mobile hat IsDead, 0 hat kein Vorzeichen oder mobile fehlt. HP=0 allein bedeutet nicht den Tod.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-isdead-verhalten"></a>
### Verhalten

- Liest das lokale Modell: öffnet das Ziel nicht, fordert keinen Status an, ändert das Flag nicht und sendet das Paket nicht. Ein zerstörtes Objekt gilt bereits als fehlend, bevor der Eintrag aus dem Wörterbuch gelöscht wird.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.

<a name="uo-isdead-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-isdead-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsDead();
UO.Print("IsDead: " + Convert.ToString(result));
```

<a name="uo-isdead-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv speichert das Ergebnis einmal; true und false definieren zwei Zweige. Print zeigt nur eine Beispielnachricht an.

```csharp
var active = UO.IsDead();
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

<a name="uo-isdead-2-ausgewähltes-objekt-und-volle-funktion-readstate--skriptfunktion"></a>
#### 2. Ausgewähltes Objekt und volle Funktion ReadState – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget – zuvor ausgewähltes Objekt. Exists prüft, ob es vorhanden ist. obj ist der einzige Parameter ReadState; Die Funktion gibt das Ergebnis des Befehls ohne Änderung zurück. Seine Definition ist im kopierten Code enthalten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
    return UO.IsDead(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isdead-3-beachten-sie-eine-änderung-in-einer-halben-sekunde--skriptklasse"></a>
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
        var before = UO.IsDead();
        await Delay(500);
        var after = UO.IsDead();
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

---

<a name="uo-isfemale"></a>
## UO.IsFemale

[Українська](UO-Topic-character-Part-3#uo-isfemale) · [Русский](RU-UO-Topic-character-Part-3#uo-isfemale) · [English](EN-UO-Topic-character-Part-3#uo-isfemale) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isfemale) · [Français](FR-UO-Topic-character-Part-3#uo-isfemale) · [Italiano](IT-UO-Topic-character-Part-3#uo-isfemale) · [Español](ES-UO-Topic-character-Part-3#uo-isfemale) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isfemale) · [日本語](JA-UO-Topic-character-Part-3#uo-isfemale) · [한국어](KO-UO-Topic-character-Part-3#uo-isfemale)

<a name="uo-isfemale-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsFemale(object? arg0);
```

Überprüft das weibliche Geschlechtsattribut mobile.

<a name="uo-isfemale-parameter"></a>
### Parameter

- `id` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Das Argument ist erforderlich; Bestehen Sie für sich selbst self.
- `ObjID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Das Argument ist erforderlich; Bestehen Sie für sich selbst self.
- `MobID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Das Argument ist erforderlich; Bestehen Sie für sich selbst self.

<a name="uo-isfemale-rückgabewert"></a>
### Rückgabewert

int 1 - geladen mobile hat das Attribut IsFemale. int 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Bestimmt nicht die Rasse, den Namen, das Alter oder den Typ des Objektbesitzers.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-isfemale-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Bestimmt nicht die Rasse, den Namen, das Alter oder den Typ des Objektbesitzers.

<a name="uo-isfemale-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-isfemale-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsFemale("self");
UO.Print("IsFemale: " + Convert.ToString(result));
```

<a name="uo-isfemale-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Das Argument self wählt explizit seinen Charakter aus. Zustand – nur 1/0.
- Bestimmt nicht die Rasse, den Namen, das Alter oder den Typ des Objektbesitzers.

```csharp
var state = UO.IsFemale("self");
if (Truth(state))
{
    UO.Print("Female flag is set");
}
else
{
    UO.Print("Female flag is not set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isfemale-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- IsNpc schließt Subjekt und unbekanntes Objekt aus. Das Ziel speichert ein einzelnes serial und keinen Live-Verweis auf ein sich änderndes lasttarget.
- Das Ergebnis bezieht sich auf das Feld IsFemale. Die Daten werden erst aktualisiert, nachdem der Client den entsprechenden Status erhält.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsFemale(target);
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

<a name="uo-isfemale-3-vergleichen-sie-den-zustand-vor-und-nach-der-pause--skriptklasse"></a>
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
            var before = UO.IsFemale(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsFemale(target);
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

---

<a name="uo-isflying"></a>
## UO.IsFlying

[Українська](UO-Topic-character-Part-3#uo-isflying) · [Русский](RU-UO-Topic-character-Part-3#uo-isflying) · [English](EN-UO-Topic-character-Part-3#uo-isflying) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isflying) · [Français](FR-UO-Topic-character-Part-3#uo-isflying) · [Italiano](IT-UO-Topic-character-Part-3#uo-isflying) · [Español](ES-UO-Topic-character-Part-3#uo-isflying) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isflying) · [日本語](JA-UO-Topic-character-Part-3#uo-isflying) · [한국어](KO-UO-Topic-character-Part-3#uo-isflying)

<a name="uo-isflying-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsFlying();
int UO.IsFlying(object? arg0);
```

Überprüft, ob der Charakter gerade fliegt. Dies wird normalerweise für Gargoyle benötigt: zum Beispiel vor dem Starten einer Route oder vor der Anforderung, einen Flug zu ermöglichen. Beantwortet die Frage „Fliegt mein Charakter jetzt?“ ohne Argument. Der Befehl liest nur den Status: Er ermöglicht weder das Fliegen, Landen noch das Bewegen des Charakters.

<a name="uo-isflying-parameter"></a>
### Parameter

- `value` – Optionales serial-Zeichen: Zahl, Hex-Zeichenfolge, self, lasttarget oder über UO.AddObject gespeicherter Name. Ohne Argument wird Ihr Charakter verwendet. Dies ist ID des spezifischen mobile, nicht graphic/type und nicht die Koordinate von Z. Ein unbekannter Name, fehlendes/entferntes mobile oder Element ergibt 0.

<a name="uo-isflying-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Prüfergebnis != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig. 1 - mobile hat IsFlying, 0 hat keine Flagge oder mobile fehlt. Die Höhe Z allein bedeutet noch keinen Flug.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-isflying-verhalten"></a>
### Verhalten

- Die wichtigste Spielanwendung ist der Flug von Gargoyle. Allerdings überprüft der Getter das Rennen nicht: In diesem Client liest er das 0x04-Bit von mobile mit der Protokollversion 7.0.0.0 und höher. Beim alten Protokoll wird 0 zurückgegeben. Stehen auf einem Dach, hohes Z, Flügelanimationen oder das Gargoyle-Rennen selbst sind kein Flugnachweis möglich.
- Für den Zustandswechsel gibt es einen separaten UO.ToggleFly(): Dieser sendet eine Schaltanforderung statt eines „Einschalt“-Befehls. Wenn Sie bereits fliegen, fordert ein Wiederholungsruf die Landung an. Der Server kann ausfallen; Lesen Sie nach Aufforderung Flying erneut mit begrenzter Wartezeit. false ist auch ohne verfügbare Zeichen/Daten möglich, also prüfen Sie Connected, bevor Sie die Aktion abspielen.
- Liest das lokale Modell: öffnet das Ziel nicht, fordert keinen Status an, ändert das Flag nicht und sendet das Paket nicht. Ein zerstörtes Objekt gilt bereits als fehlend, bevor der Eintrag aus dem Wörterbuch gelöscht wird.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.

<a name="uo-isflying-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-isflying-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsFlying();
UO.Print("IsFlying: " + Convert.ToString(result));
```

<a name="uo-isflying-1-überprüfen-sie-den-modus-vor-dem-nächsten-skriptschritt--direktskript"></a>
#### 1. Überprüfen Sie den Modus vor dem nächsten Skriptschritt – Direktskript

**Parameter und Ablauf:**

- Leere Klammern geben self an. true ist gleich 1, false ist gleich 0; wenn UO.Flying() { ... } akzeptabel ist. Dieses Beispiel ändert nichts.

```csharp
var active = UO.IsFlying();
if (Truth(Truth(active) == true))
{
    UO.Print("Flying mode active");
}
else
{
    UO.Print("Ground mode or character data unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isflying-2-zuvor-ausgewähltes-zeichen-prüfen--skriptfunktion"></a>
#### 2. Zuvor ausgewähltes Zeichen prüfen – Skriptfunktion

**Parameter und Ablauf:**

- ReadState(obj) nimmt serial/alias und gibt den Status zurück. Die vollständige Definition finden Sie unten. Das Fehlen eines Objekts wird vor dem Lesen behandelt. Auch der Charakter einer anderen Person wird anhand der vom Client bereits empfangenen Daten überprüft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(target != 0) && Truth(UO.Exists(target)))
    {
        if (Truth(ReadState(target)))
        {
            UO.AddObject("flying_mobile", target);
        }
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    if (!(Truth(UO.Exists(obj))))
    {
        return false;
    }

    return UO.IsFlying(obj);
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

<a name="uo-isflying-3-einmal-einen-flug-anfordern-und-auf-das-ergebnis-warten--szenarioklasse"></a>
#### 3. Einmal einen Flug anfordern und auf das Ergebnis warten – Szenarioklasse

**Parameter und Ablauf:**

- Das Beispiel gilt für Ihren Gargoyle auf einem flugunterstützenden Server. EnsureFlight(timeoutMs) gibt 1/true zurück, wenn ein Flug beobachtet wird, andernfalls 0/false. 2000 — Wartelimit in Millisekunden; prüft alle 50 ms. Wenn Sie bereits fliegen, wird ToggleFly nicht aufgerufen. Es wird höchstens eine Anfrage gesendet, dann wird der Antwortstatus überprüft. Skriptpausen/Scheduler-Verzögerungen können die Echtzeit verlängern.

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
        if (Truth(await EnsureFlight(2000)))
        {
            UO.Print("Flight confirmed; ready for the next stage");
        }
        else
        {
            UO.Print("Flight not confirmed; route was not started");
        }

        return null;
    }

    async Task<dynamic> EnsureFlight(dynamic timeoutMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        if (Truth(UO.IsFlying()))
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

            if (Truth(UO.IsFlying()))
            {
                return true;
            }

            await Delay(50);
            waited += 50;
        }

        return UO.IsFlying();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isfrozen"></a>
## UO.IsFrozen

[Українська](UO-Topic-character-Part-3#uo-isfrozen) · [Русский](RU-UO-Topic-character-Part-3#uo-isfrozen) · [English](EN-UO-Topic-character-Part-3#uo-isfrozen) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isfrozen) · [Français](FR-UO-Topic-character-Part-3#uo-isfrozen) · [Italiano](IT-UO-Topic-character-Part-3#uo-isfrozen) · [Español](ES-UO-Topic-character-Part-3#uo-isfrozen) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isfrozen) · [日本語](JA-UO-Topic-character-Part-3#uo-isfrozen) · [한국어](KO-UO-Topic-character-Part-3#uo-isfrozen)

<a name="uo-isfrozen-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsFrozen();
int UO.IsFrozen(object? arg0);
```

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.

<a name="uo-isfrozen-parameter"></a>
### Parameter

- `value` – Optional serial/ID mobile: Zahl, Hexadezimalzeichenfolge, self, lasttarget oder ein anderer Standardobjektname oder AddObject-Name. Dies ist nicht graphic/type. Ohne Argument wird self verwendet. Unbekannter Name wird in 0 aufgelöst; Ziel öffnet sich nicht.

<a name="uo-isfrozen-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – geladen mobile hat Flag IsParalyzed; 0 (Bedingung nicht erfüllt) – kein Flag, mobile unbekannt, gelöscht oder das Objekt ist ein Element. Dies ist keine Zeit der Lähmung und garantiert nicht die Bewegungsfähigkeit mit dem Ergebnis 0.

<a name="uo-isfrozen-verhalten"></a>
### Verhalten

- Verwenden Sie Paralyzed, um die Lähmungsflagge zu überprüfen. Die Varianten Is/Get, GetParalisa, Frozen und GetLocked lesen das gleiche Flag.
- Der Befehl liest nur lokale Daten. Es wendet keine Lähmung an oder entfernt sie, wartet nicht auf deren Ende und sendet keine Aktualisierungsanforderung an den Server.
- Das Ergebnis dieses Befehls ist vom Typ int: Verwenden Sie if (Wert != 0) oder if (Wert == 0). Direkte Vergleiche mit true/false und if (value) in C# sind nicht zulässig. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

<a name="uo-isfrozen-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-isfrozen-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsFrozen();
UO.Print("IsFrozen: " + Convert.ToString(result));
```

<a name="uo-isfrozen-1-testen-sie-sich-selbst-über-true--direktskript"></a>
#### 1. Testen Sie sich selbst über true – Direktskript

**Parameter und Ablauf:**

- Leere Klammern wählen self. Der Staat speichert einen Schnappschuss der Flagge. true ist die numerische Konstante 1.
- Ein Ergebnis von false schließt eine Wand, mangelnde Ausdauer oder einen anderen Grund für das Anhalten nicht aus.

```csharp
var state = UO.IsFrozen();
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

<a name="uo-isfrozen-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- target speichert die Hex-Zeichenfolge serial des letzten Ziels. IsNpc prüft, ob es sich um den geladenen mobile handelt, einschließlich der Spieler.
- Der Befehl mit dem Argument lautet Ziel. Sie wählt keinen neuen Charakter und ändert auch nicht lasttarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsFrozen(target);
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

<a name="uo-isfrozen-3-begrenzte-wartezeit-bis-zur-beseitigung-der-lähmung--szenarioklasse"></a>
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
        while (Truth(Truth(UO.IsFrozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsFrozen()) == false))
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

---

<a name="uo-ishidden"></a>
## UO.IsHidden

[Українська](UO-Topic-character-Part-3#uo-ishidden) · [Русский](RU-UO-Topic-character-Part-3#uo-ishidden) · [English](EN-UO-Topic-character-Part-3#uo-ishidden) · [Deutsch](DE-UO-Topic-character-Part-3#uo-ishidden) · [Français](FR-UO-Topic-character-Part-3#uo-ishidden) · [Italiano](IT-UO-Topic-character-Part-3#uo-ishidden) · [Español](ES-UO-Topic-character-Part-3#uo-ishidden) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-ishidden) · [日本語](JA-UO-Topic-character-Part-3#uo-ishidden) · [한국어](KO-UO-Topic-character-Part-3#uo-ishidden)

<a name="uo-ishidden-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsHidden();
dynamic UO.IsHidden(object? arg0);
```

Testet die Tarnung des Charakters.

<a name="uo-ishidden-parameter"></a>
### Parameter

- `ObjID` – Optionales Objekt in den gezeigten Formen: serial nach Nummer/Hex-Zeichenfolge, self, lasttarget oder registrierter Name AddObject. Das ist nicht type. Lesen Sie ohne Argument self. Unbekannter Text führt in manchen Formularen zu einem Konvertierungsfehler; Überprüfen Sie den Namen, bevor Sie anrufen.

<a name="uo-ishidden-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Prüfergebnis != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig. 1 - mobile hat IsHidden, 0 hat keine Flagge oder mobile fehlt. Dies ist eine Serverflagge, keine Sichtbarkeit hinter einer Wand.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-ishidden-verhalten"></a>
### Verhalten

- Liest das lokale Modell: öffnet das Ziel nicht, fordert keinen Status an, ändert das Flag nicht und sendet das Paket nicht. Ein zerstörtes Objekt gilt bereits als fehlend, bevor der Eintrag aus dem Wörterbuch gelöscht wird.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.

<a name="uo-ishidden-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-ishidden-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsHidden();
UO.Print("IsHidden: " + Convert.ToString(result));
```

<a name="uo-ishidden-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv speichert das Ergebnis einmal; true und false definieren zwei Zweige. Print zeigt nur eine Beispielnachricht an.

```csharp
var active = UO.IsHidden();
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

<a name="uo-ishidden-2-ausgewähltes-objekt-und-volle-funktion-readstate--skriptfunktion"></a>
#### 2. Ausgewähltes Objekt und volle Funktion ReadState – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget – zuvor ausgewähltes Objekt. Exists prüft, ob es vorhanden ist. obj ist der einzige Parameter ReadState; Die Funktion gibt das Ergebnis des Befehls ohne Änderung zurück. Seine Definition ist im kopierten Code enthalten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
    return UO.IsHidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ishidden-3-beachten-sie-eine-änderung-in-einer-halben-sekunde--skriptklasse"></a>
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
        var before = UO.IsHidden();
        await Delay(500);
        var after = UO.IsHidden();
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

---

<a name="uo-isparalysed"></a>
## UO.IsParalysed

[Українська](UO-Topic-character-Part-3#uo-isparalysed) · [Русский](RU-UO-Topic-character-Part-3#uo-isparalysed) · [English](EN-UO-Topic-character-Part-3#uo-isparalysed) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isparalysed) · [Français](FR-UO-Topic-character-Part-3#uo-isparalysed) · [Italiano](IT-UO-Topic-character-Part-3#uo-isparalysed) · [Español](ES-UO-Topic-character-Part-3#uo-isparalysed) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isparalysed) · [日本語](JA-UO-Topic-character-Part-3#uo-isparalysed) · [한국어](KO-UO-Topic-character-Part-3#uo-isparalysed)

<a name="uo-isparalysed-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsParalysed();
int UO.IsParalysed(object? arg0);
```

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.

<a name="uo-isparalysed-parameter"></a>
### Parameter

- `value` – Optional serial/ID mobile: Zahl, Hexadezimalzeichenfolge, self, lasttarget oder ein anderer Standardobjektname oder AddObject-Name. Dies ist nicht graphic/type. Ohne Argument wird self verwendet. Unbekannter Name wird in 0 aufgelöst; Ziel öffnet sich nicht.

<a name="uo-isparalysed-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – geladen mobile hat Flag IsParalyzed; 0 (Bedingung nicht erfüllt) – kein Flag, mobile unbekannt, gelöscht oder das Objekt ist ein Element. Dies ist keine Zeit der Lähmung und garantiert nicht die Bewegungsfähigkeit mit dem Ergebnis 0.

<a name="uo-isparalysed-verhalten"></a>
### Verhalten

- Verwenden Sie Paralyzed, um die Lähmungsflagge zu überprüfen. Die Varianten Is/Get, GetParalisa, Frozen und GetLocked lesen das gleiche Flag.
- Der Befehl liest nur lokale Daten. Es wendet keine Lähmung an oder entfernt sie, wartet nicht auf deren Ende und sendet keine Aktualisierungsanforderung an den Server.
- Das Ergebnis dieses Befehls ist vom Typ int: Verwenden Sie if (Wert != 0) oder if (Wert == 0). Direkte Vergleiche mit true/false und if (value) in C# sind nicht zulässig. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

<a name="uo-isparalysed-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-isparalysed-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsParalysed();
UO.Print("IsParalysed: " + Convert.ToString(result));
```

<a name="uo-isparalysed-1-testen-sie-sich-selbst-über-true--direktskript"></a>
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

<a name="uo-isparalysed-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- target speichert die Hex-Zeichenfolge serial des letzten Ziels. IsNpc prüft, ob es sich um den geladenen mobile handelt, einschließlich der Spieler.
- Der Befehl mit dem Argument lautet Ziel. Sie wählt keinen neuen Charakter und ändert auch nicht lasttarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-isparalysed-3-begrenzte-wartezeit-bis-zur-beseitigung-der-lähmung--szenarioklasse"></a>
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

---

<a name="uo-isparalyzed"></a>
## UO.IsParalyzed

[Українська](UO-Topic-character-Part-3#uo-isparalyzed) · [Русский](RU-UO-Topic-character-Part-3#uo-isparalyzed) · [English](EN-UO-Topic-character-Part-3#uo-isparalyzed) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isparalyzed) · [Français](FR-UO-Topic-character-Part-3#uo-isparalyzed) · [Italiano](IT-UO-Topic-character-Part-3#uo-isparalyzed) · [Español](ES-UO-Topic-character-Part-3#uo-isparalyzed) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isparalyzed) · [日本語](JA-UO-Topic-character-Part-3#uo-isparalyzed) · [한국어](KO-UO-Topic-character-Part-3#uo-isparalyzed)

<a name="uo-isparalyzed-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsParalyzed();
int UO.IsParalyzed(object? arg0);
```

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.

<a name="uo-isparalyzed-parameter"></a>
### Parameter

- `ObjID` – Optional serial/ID mobile: Zahl, Hexadezimalzeichenfolge, self, lasttarget oder ein anderer Standardobjektname oder AddObject-Name. Dies ist nicht graphic/type. Ohne Argument wird self verwendet. Unbekannter Name wird in 0 aufgelöst; Ziel öffnet sich nicht.

<a name="uo-isparalyzed-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – geladen mobile hat Flag IsParalyzed; 0 (Bedingung nicht erfüllt) – kein Flag, mobile unbekannt, gelöscht oder das Objekt ist ein Element. Dies ist keine Zeit der Lähmung und garantiert nicht die Bewegungsfähigkeit mit dem Ergebnis 0.

<a name="uo-isparalyzed-verhalten"></a>
### Verhalten

- Verwenden Sie Paralyzed, um die Lähmungsflagge zu überprüfen. Die Varianten Is/Get, GetParalisa, Frozen und GetLocked lesen das gleiche Flag.
- Der Befehl liest nur lokale Daten. Es wendet keine Lähmung an oder entfernt sie, wartet nicht auf deren Ende und sendet keine Aktualisierungsanforderung an den Server.
- Das Ergebnis dieses Befehls ist vom Typ int: Verwenden Sie if (Wert != 0) oder if (Wert == 0). Direkte Vergleiche mit true/false und if (value) in C# sind nicht zulässig. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

<a name="uo-isparalyzed-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-isparalyzed-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsParalyzed();
UO.Print("IsParalyzed: " + Convert.ToString(result));
```

<a name="uo-isparalyzed-1-testen-sie-sich-selbst-über-true--direktskript"></a>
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

<a name="uo-isparalyzed-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- target speichert die Hex-Zeichenfolge serial des letzten Ziels. IsNpc prüft, ob es sich um den geladenen mobile handelt, einschließlich der Spieler.
- Der Befehl mit dem Argument lautet Ziel. Sie wählt keinen neuen Charakter und ändert auch nicht lasttarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-isparalyzed-3-begrenzte-wartezeit-bis-zur-beseitigung-der-lähmung--szenarioklasse"></a>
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

---

<a name="uo-ispoisoned"></a>
## UO.IsPoisoned

[Українська](UO-Topic-character-Part-3#uo-ispoisoned) · [Русский](RU-UO-Topic-character-Part-3#uo-ispoisoned) · [English](EN-UO-Topic-character-Part-3#uo-ispoisoned) · [Deutsch](DE-UO-Topic-character-Part-3#uo-ispoisoned) · [Français](FR-UO-Topic-character-Part-3#uo-ispoisoned) · [Italiano](IT-UO-Topic-character-Part-3#uo-ispoisoned) · [Español](ES-UO-Topic-character-Part-3#uo-ispoisoned) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-ispoisoned) · [日本語](JA-UO-Topic-character-Part-3#uo-ispoisoned) · [한국어](KO-UO-Topic-character-Part-3#uo-ispoisoned)

<a name="uo-ispoisoned-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsPoisoned();
dynamic UO.IsPoisoned(object? arg0);
```

Überprüft die Vergiftung des Charakters.

<a name="uo-ispoisoned-parameter"></a>
### Parameter

- `ObjID` – Optionales Objekt in den gezeigten Formen: serial nach Nummer/Hex-Zeichenfolge, self, lasttarget oder registrierter Name AddObject. Das ist nicht type. Lesen Sie ohne Argument self. Unbekannter Text führt in manchen Formularen zu einem Konvertierungsfehler; Überprüfen Sie den Namen, bevor Sie anrufen.

<a name="uo-ispoisoned-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Prüfergebnis != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig. 1 - mobile hat IsPoisoned, 0 hat keine Flagge oder mobile fehlt. Der Giftgrad und die verbleibende Zeit werden nicht zurückgegeben.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-ispoisoned-verhalten"></a>
### Verhalten

- Liest das lokale Modell: öffnet das Ziel nicht, fordert keinen Status an, ändert das Flag nicht und sendet das Paket nicht. Ein zerstörtes Objekt gilt bereits als fehlend, bevor der Eintrag aus dem Wörterbuch gelöscht wird.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Für Poisoned/Flying wird die Protokollversion berücksichtigt: bis 7.0.0.0 Bit 0x04 bedeutet Poison; beginnend mit 7.0.0.0 bedeutet es Flucht und das Gift wird separat gelagert. Der Flug wird nicht von Z aus berechnet.

<a name="uo-ispoisoned-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-ispoisoned-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsPoisoned();
UO.Print("IsPoisoned: " + Convert.ToString(result));
```

<a name="uo-ispoisoned-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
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

<a name="uo-ispoisoned-2-ausgewähltes-objekt-und-volle-funktion-readstate--skriptfunktion"></a>
#### 2. Ausgewähltes Objekt und volle Funktion ReadState – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget – zuvor ausgewähltes Objekt. Exists prüft, ob es vorhanden ist. obj ist der einzige Parameter ReadState; Die Funktion gibt das Ergebnis des Befehls ohne Änderung zurück. Seine Definition ist im kopierten Code enthalten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-ispoisoned-3-beachten-sie-eine-änderung-in-einer-halben-sekunde--skriptklasse"></a>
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

---

<a name="uo-isyellowhits"></a>
## UO.IsYellowHits

[Українська](UO-Topic-character-Part-3#uo-isyellowhits) · [Русский](RU-UO-Topic-character-Part-3#uo-isyellowhits) · [English](EN-UO-Topic-character-Part-3#uo-isyellowhits) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isyellowhits) · [Français](FR-UO-Topic-character-Part-3#uo-isyellowhits) · [Italiano](IT-UO-Topic-character-Part-3#uo-isyellowhits) · [Español](ES-UO-Topic-character-Part-3#uo-isyellowhits) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isyellowhits) · [日本語](JA-UO-Topic-character-Part-3#uo-isyellowhits) · [한국어](KO-UO-Topic-character-Part-3#uo-isyellowhits)

<a name="uo-isyellowhits-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsYellowHits(object? arg0);
```

Überprüft die gelbe Gesundheitsbalkenflagge mobile.

<a name="uo-isyellowhits-parameter"></a>
### Parameter

- `id` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Das Argument ist erforderlich; Bestehen Sie für sich selbst self.
- `ObjID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Das Argument ist erforderlich; Bestehen Sie für sich selbst self.
- `MobID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Das Argument ist erforderlich; Bestehen Sie für sich selbst self.

<a name="uo-isyellowhits-rückgabewert"></a>
### Rückgabewert

int 1 - geladen mobile hat das Attribut IsYellowHits. int 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Dies ist eine Server-/kompatible Flagge, keine Themenfarbe IDE oder eine Menge HP. Das Fehlen einer Flagge ist kein Beweis für eine Sicherheitslücke: Der Server zeigt den Schutz möglicherweise anders an.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-isyellowhits-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Dies ist eine Server-/kompatible Flagge, nicht die Designfarbe IDE oder die Menge HP. Das Fehlen einer Flagge ist kein Beweis für eine Sicherheitslücke: Der Server zeigt den Schutz möglicherweise anders an.

<a name="uo-isyellowhits-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-isyellowhits-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsYellowHits("self");
UO.Print("IsYellowHits: " + Convert.ToString(result));
```

<a name="uo-isyellowhits-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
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

<a name="uo-isyellowhits-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- IsNpc schließt Subjekt und unbekanntes Objekt aus. Das Ziel speichert ein einzelnes serial und keinen Live-Verweis auf ein sich änderndes lasttarget.
- Das Ergebnis bezieht sich auf das Feld IsYellowHits. Die Daten werden erst aktualisiert, nachdem der Client den entsprechenden Status erhält.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-isyellowhits-3-vergleichen-sie-den-zustand-vor-und-nach-der-pause--skriptklasse"></a>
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

---

<a name="uo-laststatus"></a>
## UO.LastStatus

[Українська](UO-Topic-character-Part-3#uo-laststatus) · [Русский](RU-UO-Topic-character-Part-3#uo-laststatus) · [English](EN-UO-Topic-character-Part-3#uo-laststatus) · [Deutsch](DE-UO-Topic-character-Part-3#uo-laststatus) · [Français](FR-UO-Topic-character-Part-3#uo-laststatus) · [Italiano](IT-UO-Topic-character-Part-3#uo-laststatus) · [Español](ES-UO-Topic-character-Part-3#uo-laststatus) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-laststatus) · [日本語](JA-UO-Topic-character-Part-3#uo-laststatus) · [한국어](KO-UO-Topic-character-Part-3#uo-laststatus)

<a name="uo-laststatus-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.LastStatus();
```

Gibt serial des letzten Objekts zurück, für das der Client den Status akzeptiert hat.

<a name="uo-laststatus-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-laststatus-rückgabewert"></a>
### Rückgabewert

int ist 32 Bit serial, nicht type und nicht das logische Ergebnis. 0: Noch kein akzeptierter Status oder die Welt wurde gelöscht. Das höchstwertige Bit bleibt erhalten; eine negative Zahl kann auch serial darstellen. Überprüfen Sie != 0, nicht > 0 und nicht == true.

<a name="uo-laststatus-verhalten"></a>
### Verhalten

- Keine Parameter. Beim Lesen werden keine Pakete gesendet, kein Fenster geöffnet und es wird nicht auf eine Antwort gewartet. UO.GetStatus(id), RequestStats und UpdateObject fordern nur Daten an: Senden ändert sich nicht LastStatus.
- Das empfangene Paket 0x11 speichert serial und das vom Client bekannte X/Y zusammen in World für alle Skripte. Ein unbekanntes/zerstörtes Objekt und ein unvollständiges Basispaket ersetzen den Eintrag nicht. Nachfolgende Pakete anderer Objekte können es ersetzen.
- X/Y ist eine Momentaufnahme der Entität zum Zeitpunkt des Empfangs, nicht die aktuelle Position. Für mobile sind dies Weltzellen; Bei einem Gegenstand in einem Container könnten dies die Koordinaten des Inhalts sein. Das Statuspaket selbst übermittelt nicht X/Y. Das Verschieben/Entfernen eines Objekts nach dem Empfang verändert das Bild nicht; World.Clear setzt es zurück. Für die aktuellen Koordinaten eines vorhandenen Features verwenden Sie GetX/GetY.
- Einzelne Aufrufe bilden keinen atomaren Snapshot; Der Server kann den Datensatz zwischen ihnen aktualisieren. Die Gleichheit serial beweist keine neue Antwort speziell auf Ihre Frage. laststatus ohne Klammern ist ein integrierter Live-Wert, wenn das Skript ihn nicht mit einer Variablen überschrieben hat; UO.LastStatus() ist eine registrierte Funktion.

<a name="uo-laststatus-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-laststatus-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.LastStatus();
UO.Print("LastStatus: " + Convert.ToString(result));
```

<a name="uo-laststatus-1-letzten-wert-lesen--direktes-skript"></a>
#### 1. Letzten Wert lesen – direktes Skript

**Parameter und Ablauf:**

- Der Wert wird einmal gelesen. Für serial behält HEX die praktische Hexadezimalschreibweise bei; für die Koordinate Convert.ToString gibt die Zahl aus. Der Aufruf wählt kein Objekt aus.

```csharp
var value = UO.LastStatus();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-laststatus-2-status-abfragen-und-bekannte-daten-auslesen--script-funktion"></a>
#### 2. Status abfragen und bekannte Daten auslesen – Script-Funktion

**Parameter und Ablauf:**

- Betreff – serial self. 500 ist eine Pause in Millisekunden, die nur als Beispiel ausgewählt wird. Eine Antwort ist nicht garantiert: Es wird der aktuelle Datensatz angezeigt, der alt bleiben oder zu einem anderen Objekt gehören könnte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatus();
        UO.Print("Known value: " + Hex(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-laststatus-3-vollständiger-helfer-readsavedstatus--skriptklasse"></a>
#### 3. Vollständiger Helfer ReadSavedStatus – Skriptklasse

**Parameter und Ablauf:**

- expectedId - serial, gespeichert im Hauptmenü. Der Helfer wird unten vollständig definiert; -1 bedeutet, dass der ausgewählte Eintrag nicht mehr existiert und nicht das Ergebnis des Befehls selbst ist. Vorher/Nachher-Prüfung reduziert das Risiko der Vermischung von Objekten, garantiert jedoch keine Atomizität bei der Aktualisierung derselben serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatus();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-laststatusx"></a>
## UO.LastStatusX

[Українська](UO-Topic-character-Part-3#uo-laststatusx) · [Русский](RU-UO-Topic-character-Part-3#uo-laststatusx) · [English](EN-UO-Topic-character-Part-3#uo-laststatusx) · [Deutsch](DE-UO-Topic-character-Part-3#uo-laststatusx) · [Français](FR-UO-Topic-character-Part-3#uo-laststatusx) · [Italiano](IT-UO-Topic-character-Part-3#uo-laststatusx) · [Español](ES-UO-Topic-character-Part-3#uo-laststatusx) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-laststatusx) · [日本語](JA-UO-Topic-character-Part-3#uo-laststatusx) · [한국어](KO-UO-Topic-character-Part-3#uo-laststatusx)

<a name="uo-laststatusx-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.LastStatusX();
```

Gibt die gespeicherte X-Koordinate des zuletzt akzeptierten Statusobjekts zurück.

<a name="uo-laststatusx-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-laststatusx-rückgabewert"></a>
### Rückgabewert

int ist die gespeicherte Koordinate von X, kein Pixel des Statusfensters und nicht bool. Vor dem ersten Status oder nach dem Löschen der Welt – 0; Die Koordinate 0 selbst ist ebenfalls akzeptabel. Markieren Sie UO.LastStatus(), um zwischen fehlenden Einträgen zu unterscheiden.

<a name="uo-laststatusx-verhalten"></a>
### Verhalten

- Keine Parameter. Beim Lesen werden keine Pakete gesendet, kein Fenster geöffnet und es wird nicht auf eine Antwort gewartet. UO.GetStatus(id), RequestStats und UpdateObject fordern nur Daten an: Senden ändert sich nicht LastStatus.
- Das empfangene Paket 0x11 speichert serial und das vom Client bekannte X/Y zusammen in World für alle Skripte. Ein unbekanntes/zerstörtes Objekt und ein unvollständiges Basispaket ersetzen den Eintrag nicht. Nachfolgende Pakete anderer Objekte können es ersetzen.
- X/Y ist eine Momentaufnahme der Entität zum Zeitpunkt des Empfangs, nicht die aktuelle Position. Für mobile sind dies Weltzellen; Bei einem Gegenstand in einem Container könnten dies die Koordinaten des Inhalts sein. Das Statuspaket selbst übermittelt nicht X/Y. Das Verschieben/Entfernen eines Objekts nach dem Empfang verändert das Bild nicht; World.Clear setzt es zurück. Für die aktuellen Koordinaten eines vorhandenen Features verwenden Sie GetX/GetY.
- Einzelne Aufrufe bilden keinen atomaren Snapshot; Der Server kann den Datensatz zwischen ihnen aktualisieren. Die Gleichheit serial beweist keine neue Antwort speziell auf Ihre Frage. laststatus ohne Klammern ist ein integrierter Live-Wert, wenn das Skript ihn nicht mit einer Variablen überschrieben hat; UO.LastStatus() ist eine registrierte Funktion.

<a name="uo-laststatusx-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-laststatusx-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.LastStatusX();
UO.Print("LastStatusX: " + Convert.ToString(result));
```

<a name="uo-laststatusx-1-letzten-wert-lesen--direktes-skript"></a>
#### 1. Letzten Wert lesen – direktes Skript

**Parameter und Ablauf:**

- Der Wert wird einmal gelesen. Für serial behält HEX die praktische Hexadezimalschreibweise bei; für die Koordinate Convert.ToString gibt die Zahl aus. Der Aufruf wählt kein Objekt aus.

```csharp
var value = UO.LastStatusX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="uo-laststatusx-2-status-abfragen-und-bekannte-daten-auslesen--script-funktion"></a>
#### 2. Status abfragen und bekannte Daten auslesen – Script-Funktion

**Parameter und Ablauf:**

- Betreff – serial self. 500 ist eine Pause in Millisekunden, die nur als Beispiel ausgewählt wird. Eine Antwort ist nicht garantiert: Es wird der aktuelle Datensatz angezeigt, der alt bleiben oder zu einem anderen Objekt gehören könnte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusX();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-laststatusx-3-vollständiger-helfer-readsavedstatus--skriptklasse"></a>
#### 3. Vollständiger Helfer ReadSavedStatus – Skriptklasse

**Parameter und Ablauf:**

- expectedId - serial, gespeichert im Hauptmenü. Der Helfer wird unten vollständig definiert; -1 bedeutet, dass der ausgewählte Eintrag nicht mehr existiert und nicht das Ergebnis des Befehls selbst ist. Vorher/Nachher-Prüfung reduziert das Risiko der Vermischung von Objekten, garantiert jedoch keine Atomizität bei der Aktualisierung derselben serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusX();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-laststatusy"></a>
## UO.LastStatusY

[Українська](UO-Topic-character-Part-3#uo-laststatusy) · [Русский](RU-UO-Topic-character-Part-3#uo-laststatusy) · [English](EN-UO-Topic-character-Part-3#uo-laststatusy) · [Deutsch](DE-UO-Topic-character-Part-3#uo-laststatusy) · [Français](FR-UO-Topic-character-Part-3#uo-laststatusy) · [Italiano](IT-UO-Topic-character-Part-3#uo-laststatusy) · [Español](ES-UO-Topic-character-Part-3#uo-laststatusy) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-laststatusy) · [日本語](JA-UO-Topic-character-Part-3#uo-laststatusy) · [한국어](KO-UO-Topic-character-Part-3#uo-laststatusy)

<a name="uo-laststatusy-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.LastStatusY();
```

Gibt die gespeicherte Y-Koordinate des zuletzt akzeptierten Statusobjekts zurück.

<a name="uo-laststatusy-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-laststatusy-rückgabewert"></a>
### Rückgabewert

int ist die gespeicherte Koordinate von Y, kein Pixel des Statusfensters und nicht bool. Vor dem ersten Status oder nach dem Löschen der Welt – 0; Die Koordinate 0 selbst ist ebenfalls akzeptabel. Markieren Sie UO.LastStatus(), um zwischen fehlenden Einträgen zu unterscheiden.

<a name="uo-laststatusy-verhalten"></a>
### Verhalten

- Keine Parameter. Beim Lesen werden keine Pakete gesendet, kein Fenster geöffnet und es wird nicht auf eine Antwort gewartet. UO.GetStatus(id), RequestStats und UpdateObject fordern nur Daten an: Senden ändert sich nicht LastStatus.
- Das empfangene Paket 0x11 speichert serial und das vom Client bekannte X/Y zusammen in World für alle Skripte. Ein unbekanntes/zerstörtes Objekt und ein unvollständiges Basispaket ersetzen den Eintrag nicht. Nachfolgende Pakete anderer Objekte können es ersetzen.
- X/Y ist eine Momentaufnahme der Entität zum Zeitpunkt des Empfangs, nicht die aktuelle Position. Für mobile sind dies Weltzellen; Bei einem Gegenstand in einem Container könnten dies die Koordinaten des Inhalts sein. Das Statuspaket selbst übermittelt nicht X/Y. Das Verschieben/Entfernen eines Objekts nach dem Empfang verändert das Bild nicht; World.Clear setzt es zurück. Für die aktuellen Koordinaten eines vorhandenen Features verwenden Sie GetX/GetY.
- Einzelne Aufrufe bilden keinen atomaren Snapshot; Der Server kann den Datensatz zwischen ihnen aktualisieren. Die Gleichheit serial beweist keine neue Antwort speziell auf Ihre Frage. laststatus ohne Klammern ist ein integrierter Live-Wert, wenn das Skript ihn nicht mit einer Variablen überschrieben hat; UO.LastStatus() ist eine registrierte Funktion.

<a name="uo-laststatusy-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-laststatusy-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.LastStatusY();
UO.Print("LastStatusY: " + Convert.ToString(result));
```

<a name="uo-laststatusy-1-letzten-wert-lesen--direktes-skript"></a>
#### 1. Letzten Wert lesen – direktes Skript

**Parameter und Ablauf:**

- Der Wert wird einmal gelesen. Für serial behält HEX die praktische Hexadezimalschreibweise bei; für die Koordinate Convert.ToString gibt die Zahl aus. Der Aufruf wählt kein Objekt aus.

```csharp
var value = UO.LastStatusY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="uo-laststatusy-2-status-abfragen-und-bekannte-daten-auslesen--script-funktion"></a>
#### 2. Status abfragen und bekannte Daten auslesen – Script-Funktion

**Parameter und Ablauf:**

- Betreff – serial self. 500 ist eine Pause in Millisekunden, die nur als Beispiel ausgewählt wird. Eine Antwort ist nicht garantiert: Es wird der aktuelle Datensatz angezeigt, der alt bleiben oder zu einem anderen Objekt gehören könnte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusY();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-laststatusy-3-vollständiger-helfer-readsavedstatus--skriptklasse"></a>
#### 3. Vollständiger Helfer ReadSavedStatus – Skriptklasse

**Parameter und Ablauf:**

- expectedId - serial, gespeichert im Hauptmenü. Der Helfer wird unten vollständig definiert; -1 bedeutet, dass der ausgewählte Eintrag nicht mehr existiert und nicht das Ergebnis des Befehls selbst ist. Vorher/Nachher-Prüfung reduziert das Risiko der Vermischung von Objekten, garantiert jedoch keine Atomizität bei der Aktualisierung derselben serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusY();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-life"></a>
## UO.Life

[Українська](UO-Topic-character-Part-3#uo-life) · [Русский](RU-UO-Topic-character-Part-3#uo-life) · [English](EN-UO-Topic-character-Part-3#uo-life) · [Deutsch](DE-UO-Topic-character-Part-3#uo-life) · [Français](FR-UO-Topic-character-Part-3#uo-life) · [Italiano](IT-UO-Topic-character-Part-3#uo-life) · [Español](ES-UO-Topic-character-Part-3#uo-life) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-life) · [日本語](JA-UO-Topic-character-Part-3#uo-life) · [한국어](KO-UO-Topic-character-Part-3#uo-life)

<a name="uo-life-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.Life();
```

Liest den aktuellen Zustand aus dem lokalen Modell.

<a name="uo-life-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-life-rückgabewert"></a>
### Rückgabewert

int ist der Wert des Feldes Treffer, nicht der Prozentsatz und nicht bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

<a name="uo-life-verhalten"></a>
### Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

<a name="uo-life-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-life-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.Life();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-life-1-drucken-sie-den-wert-ihres-charakters-aus--direktes-skript"></a>
#### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.Life();
UO.Print("Life: " + Convert.ToString(value));
```

<a name="uo-life-2-wert-in-prüfung-oder-berechnung-anwenden--skriptfunktion"></a>
#### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Life();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-life-3-vollständige-hilfsfunktion-readvalue--skriptklasse"></a>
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
        return UO.Life();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-luck"></a>
## UO.Luck

[Українська](UO-Topic-character-Part-3#uo-luck) · [Русский](RU-UO-Topic-character-Part-3#uo-luck) · [English](EN-UO-Topic-character-Part-3#uo-luck) · [Deutsch](DE-UO-Topic-character-Part-3#uo-luck) · [Français](FR-UO-Topic-character-Part-3#uo-luck) · [Italiano](IT-UO-Topic-character-Part-3#uo-luck) · [Español](ES-UO-Topic-character-Part-3#uo-luck) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-luck) · [日本語](JA-UO-Topic-character-Part-3#uo-luck) · [한국어](KO-UO-Topic-character-Part-3#uo-luck)

<a name="uo-luck-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Luck();
```

Liest den Statuszähler deines Charakters: Glückspunkte.

<a name="uo-luck-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-luck-rückgabewert"></a>
### Rückgabewert

int – Glückspunkte, 0..65535 im Kundenmodell. 0 kann ein echter Wert, keine Daten oder ein fehlender/zerstörter Player sein. Dies ist eine Menge, nicht bool, ID oder type: 1 bedeutet eine Einheit, nicht Erfolg. Der Befehl iteriert nicht über Objekte und gibt kein Array zurück.

<a name="uo-luck-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.Luck, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- Luck liest als UInt16 gespeicherte Server-Glückspunkte aus dem Status type >= 4. Dabei handelt es sich nicht um einen Prozentsatz, keine Zufallszahl oder eine Garantie für die Qualität der Beute. Beim Lesen berechnet der Kunde nicht die Droprate und fügt keine Ausrüstungsboni hinzu.
- CharacterStatus prüft vor der Aktualisierung den erforderlichen Text. Weight ist in seinem eigenen erweiterten Status verfügbar, Slots – ab type 3, Luck – ab type 4, Server WeightMax – ab type 5. Ein kompaktes/altes Paket ohne optionalen Zähler verlässt seinen vorherigen Cache. Der neue Spieler beginnt bei Null; Der Anruf beweist nicht den Erhalt eines neuen Status.
- RegisterCharacterGetterAliases fügt fehlende Funktionen ohne Argumente und Inline-Namen für das Feld hinzu. Vorhandene Kompatibilitätszweige lesen dasselbe Bridge-Feld. Die Groß-/Kleinschreibung des Namens ist nicht wichtig; Intrinsic ohne Klammern wird erneut gelesen, wenn es nicht durch eine Variable überschrieben wird.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.

<a name="uo-luck-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-luck-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Luck();
UO.Print("Luck: " + Convert.ToString(result));
```

<a name="uo-luck-1-gespeicherten-zähler-anzeigen--direktes-skript"></a>
#### 1. Gespeicherten Zähler anzeigen – direktes Skript

**Parameter und Ablauf:**

- value speichert einen Aufruf ohne Argumente für sein eigenes Zeichen; Convert.ToString formatiert die Zahl für das Protokoll, ohne ihre Bedeutung zu ändern.

```csharp
var value = UO.Luck();
UO.Print("Luck: " + Convert.ToString(value));
```

<a name="uo-luck-2-änderung-beobachten--skriptfunktion"></a>
#### 2. Änderung beobachten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait(500) trennt Vorher und Nachher um 500 Millisekunden. Die Differenz kann positiv, null oder negativ sein; Zwischenaktualisierungen und Charakteränderungen können übersprungen werden. Pause ist ein Beispiel.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Luck();
    await Delay(500);
    var after = UO.Luck();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-luck-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- LuckAtLeast(Minimum) erhält eine numerische Anforderung; 1000 ist ein Beispiel, kein Grenzwert oder Prozentsatz. Lehnt die Abwesenheit eines Spielers ab, liest Glück einmal und gibt bool: true oder false nach Wert >= Minimum zurück. Glück selbst ist nicht bool. Zwischengespeicherte Punkte werden verglichen und Beuteverluste werden nicht vorhergesagt.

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
        if (Truth(Truth(LuckAtLeast(1000)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic LuckAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Luck();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-mana"></a>
## UO.Mana

[Українська](UO-Topic-character-Part-3#uo-mana) · [Русский](RU-UO-Topic-character-Part-3#uo-mana) · [English](EN-UO-Topic-character-Part-3#uo-mana) · [Deutsch](DE-UO-Topic-character-Part-3#uo-mana) · [Français](FR-UO-Topic-character-Part-3#uo-mana) · [Italiano](IT-UO-Topic-character-Part-3#uo-mana) · [Español](ES-UO-Topic-character-Part-3#uo-mana) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-mana) · [日本語](JA-UO-Topic-character-Part-3#uo-mana) · [한국어](KO-UO-Topic-character-Part-3#uo-mana)

<a name="uo-mana-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.Mana();
```

Liest das aktuelle Mana aus dem lokalen Modell.

<a name="uo-mana-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-mana-rückgabewert"></a>
### Rückgabewert

int ist der Wert des Feldes Mana, kein Prozentsatz oder bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

<a name="uo-mana-verhalten"></a>
### Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

<a name="uo-mana-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-mana-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.Mana();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-mana-1-drucken-sie-den-wert-ihres-charakters-aus--direktes-skript"></a>
#### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.Mana();
UO.Print("Mana: " + Convert.ToString(value));
```

<a name="uo-mana-2-wert-in-prüfung-oder-berechnung-anwenden--skriptfunktion"></a>
#### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Mana();
    if (Truth(value >= 10))
    {
        UO.Print("At least ten mana points are known");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mana-3-vollständige-hilfsfunktion-readvalue--skriptklasse"></a>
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
        return UO.Mana();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxhp"></a>
## UO.MaxHP

[Українська](UO-Topic-character-Part-3#uo-maxhp) · [Русский](RU-UO-Topic-character-Part-3#uo-maxhp) · [English](EN-UO-Topic-character-Part-3#uo-maxhp) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxhp) · [Français](FR-UO-Topic-character-Part-3#uo-maxhp) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxhp) · [Español](ES-UO-Topic-character-Part-3#uo-maxhp) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxhp) · [日本語](JA-UO-Topic-character-Part-3#uo-maxhp) · [한국어](KO-UO-Topic-character-Part-3#uo-maxhp)

<a name="uo-maxhp-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.MaxHP();
```

Liest den maximalen Zustand aus dem lokalen Modell.

<a name="uo-maxhp-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-maxhp-rückgabewert"></a>
### Rückgabewert

int ist der Wert des Feldes HitsMax, kein Prozentsatz oder bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

<a name="uo-maxhp-verhalten"></a>
### Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

<a name="uo-maxhp-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-maxhp-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.MaxHP();
UO.Print("MaxHP: " + Convert.ToString(result));
```

<a name="uo-maxhp-1-drucken-sie-den-wert-ihres-charakters-aus--direktes-skript"></a>
#### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.MaxHP();
UO.Print("MaxHP: " + Convert.ToString(value));
```

<a name="uo-maxhp-2-wert-in-prüfung-oder-berechnung-anwenden--skriptfunktion"></a>
#### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxHP();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxhp-3-vollständige-hilfsfunktion-readvalue--skriptklasse"></a>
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
        return UO.MaxHP();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxlife"></a>
## UO.MaxLife

[Українська](UO-Topic-character-Part-3#uo-maxlife) · [Русский](RU-UO-Topic-character-Part-3#uo-maxlife) · [English](EN-UO-Topic-character-Part-3#uo-maxlife) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxlife) · [Français](FR-UO-Topic-character-Part-3#uo-maxlife) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxlife) · [Español](ES-UO-Topic-character-Part-3#uo-maxlife) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxlife) · [日本語](JA-UO-Topic-character-Part-3#uo-maxlife) · [한국어](KO-UO-Topic-character-Part-3#uo-maxlife)

<a name="uo-maxlife-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.MaxLife();
```

Liest den maximalen Zustand aus dem lokalen Modell.

<a name="uo-maxlife-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-maxlife-rückgabewert"></a>
### Rückgabewert

int ist der Wert des Feldes HitsMax, kein Prozentsatz oder bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

<a name="uo-maxlife-verhalten"></a>
### Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

<a name="uo-maxlife-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-maxlife-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.MaxLife();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-maxlife-1-drucken-sie-den-wert-ihres-charakters-aus--direktes-skript"></a>
#### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.MaxLife();
UO.Print("MaxLife: " + Convert.ToString(value));
```

<a name="uo-maxlife-2-wert-in-prüfung-oder-berechnung-anwenden--skriptfunktion"></a>
#### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxLife();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxlife-3-vollständige-hilfsfunktion-readvalue--skriptklasse"></a>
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
        return UO.MaxLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxmana"></a>
## UO.MaxMana

[Українська](UO-Topic-character-Part-3#uo-maxmana) · [Русский](RU-UO-Topic-character-Part-3#uo-maxmana) · [English](EN-UO-Topic-character-Part-3#uo-maxmana) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxmana) · [Français](FR-UO-Topic-character-Part-3#uo-maxmana) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxmana) · [Español](ES-UO-Topic-character-Part-3#uo-maxmana) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxmana) · [日本語](JA-UO-Topic-character-Part-3#uo-maxmana) · [한국어](KO-UO-Topic-character-Part-3#uo-maxmana)

<a name="uo-maxmana-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.MaxMana();
```

Liest maximales Mana vom lokalen Modell.

<a name="uo-maxmana-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-maxmana-rückgabewert"></a>
### Rückgabewert

int ist der Wert des Feldes ManaMax, kein Prozentsatz oder bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

<a name="uo-maxmana-verhalten"></a>
### Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

<a name="uo-maxmana-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-maxmana-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.MaxMana();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-maxmana-1-drucken-sie-den-wert-ihres-charakters-aus--direktes-skript"></a>
#### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.MaxMana();
UO.Print("MaxMana: " + Convert.ToString(value));
```

<a name="uo-maxmana-2-wert-in-prüfung-oder-berechnung-anwenden--skriptfunktion"></a>
#### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxMana();
    if (Truth(value > 0))
    {
        UO.Print("Mana percent: " + Convert.ToString(UO.Mana() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxmana-3-vollständige-hilfsfunktion-readvalue--skriptklasse"></a>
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
        return UO.MaxMana();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxstam"></a>
## UO.MaxStam

[Українська](UO-Topic-character-Part-3#uo-maxstam) · [Русский](RU-UO-Topic-character-Part-3#uo-maxstam) · [English](EN-UO-Topic-character-Part-3#uo-maxstam) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxstam) · [Français](FR-UO-Topic-character-Part-3#uo-maxstam) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxstam) · [Español](ES-UO-Topic-character-Part-3#uo-maxstam) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxstam) · [日本語](JA-UO-Topic-character-Part-3#uo-maxstam) · [한국어](KO-UO-Topic-character-Part-3#uo-maxstam)

<a name="uo-maxstam-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.MaxStam();
```

Liest die maximale Ausdauer aus dem lokalen Modell.

<a name="uo-maxstam-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-maxstam-rückgabewert"></a>
### Rückgabewert

int ist der Wert des Feldes StaminaMax, kein Prozentsatz oder bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

<a name="uo-maxstam-verhalten"></a>
### Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

<a name="uo-maxstam-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-maxstam-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.MaxStam();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-maxstam-1-drucken-sie-den-wert-ihres-charakters-aus--direktes-skript"></a>
#### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.MaxStam();
UO.Print("MaxStam: " + Convert.ToString(value));
```

<a name="uo-maxstam-2-wert-in-prüfung-oder-berechnung-anwenden--skriptfunktion"></a>
#### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxStam();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxstam-3-vollständige-hilfsfunktion-readvalue--skriptklasse"></a>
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
        return UO.MaxStam();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxstamina"></a>
## UO.MaxStamina

[Українська](UO-Topic-character-Part-3#uo-maxstamina) · [Русский](RU-UO-Topic-character-Part-3#uo-maxstamina) · [English](EN-UO-Topic-character-Part-3#uo-maxstamina) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxstamina) · [Français](FR-UO-Topic-character-Part-3#uo-maxstamina) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxstamina) · [Español](ES-UO-Topic-character-Part-3#uo-maxstamina) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxstamina) · [日本語](JA-UO-Topic-character-Part-3#uo-maxstamina) · [한국어](KO-UO-Topic-character-Part-3#uo-maxstamina)

<a name="uo-maxstamina-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.MaxStamina();
```

Liest die maximale Ausdauer aus dem lokalen Modell.

<a name="uo-maxstamina-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-maxstamina-rückgabewert"></a>
### Rückgabewert

int ist der Wert des Feldes StaminaMax, kein Prozentsatz oder bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

<a name="uo-maxstamina-verhalten"></a>
### Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

<a name="uo-maxstamina-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-maxstamina-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.MaxStamina();
UO.Print("MaxStamina: " + Convert.ToString(result));
```

<a name="uo-maxstamina-1-drucken-sie-den-wert-ihres-charakters-aus--direktes-skript"></a>
#### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.MaxStamina();
UO.Print("MaxStamina: " + Convert.ToString(value));
```

<a name="uo-maxstamina-2-wert-in-prüfung-oder-berechnung-anwenden--skriptfunktion"></a>
#### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxStamina();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxstamina-3-vollständige-hilfsfunktion-readvalue--skriptklasse"></a>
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
        return UO.MaxStamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxweight"></a>
## UO.MaxWeight

[Українська](UO-Topic-character-Part-3#uo-maxweight) · [Русский](RU-UO-Topic-character-Part-3#uo-maxweight) · [English](EN-UO-Topic-character-Part-3#uo-maxweight) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxweight) · [Français](FR-UO-Topic-character-Part-3#uo-maxweight) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxweight) · [Español](ES-UO-Topic-character-Part-3#uo-maxweight) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxweight) · [日本語](JA-UO-Topic-character-Part-3#uo-maxweight) · [한국어](KO-UO-Topic-character-Part-3#uo-maxweight)

<a name="uo-maxweight-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.MaxWeight();
```

Liest den Statuszähler deines Charakters: maximales Gewicht in Steinen.

<a name="uo-maxweight-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-maxweight-rückgabewert"></a>
### Rückgabewert

int – maximales Gewicht in Steinen, 0..65535 im Kundenmodell. 0 kann ein echter Wert, keine Daten oder ein fehlender/zerstörter Player sein. Dies ist eine Menge, nicht bool, ID oder type: 1 bedeutet eine Einheit, nicht Erfolg. Der Befehl iteriert nicht über Objekte und gibt kein Array zurück.

<a name="uo-maxweight-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.WeightMax, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- MaxWeight liest den WeightMax-Cache. Der native Status type >= 5 setzt das Serverlimit auf UInt16, auch wenn es gleich 0 ist. Der alte erweiterte Status berechnet ihn einmalig beim Empfang: Protokoll UO >= 5.0.0a - 7 * floor(Convert.ToString / 2) + 40; die ältere ist Convert.ToString * 4 + 25. Das Ergebnis wird als UInt16 gespeichert; Extremwerte werden modulo 65536 umschlossen. Konvertieren.ToString=101 ergibt 390 bzw. 429. Wenn Convert.ToString separat geändert wird, berechnet der Getter selbst den Grenzwert nicht neu.
- CharacterStatus prüft vor der Aktualisierung den erforderlichen Text. Weight ist in seinem eigenen erweiterten Status verfügbar, Slots – ab type 3, Luck – ab type 4, Server WeightMax – ab type 5. Ein kompaktes/altes Paket ohne optionalen Zähler verlässt seinen vorherigen Cache. Der neue Spieler beginnt bei Null; Der Anruf beweist nicht den Erhalt eines neuen Status.
- RegisterCharacterGetterAliases fügt fehlende Funktionen ohne Argumente und Inline-Namen für das Feld hinzu. Vorhandene Kompatibilitätszweige lesen dasselbe Bridge-Feld. Die Groß-/Kleinschreibung des Namens ist nicht wichtig; Intrinsic ohne Klammern wird erneut gelesen, wenn es nicht durch eine Variable überschrieben wird.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.

<a name="uo-maxweight-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-maxweight-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.MaxWeight();
UO.Print("MaxWeight: " + Convert.ToString(result));
```

<a name="uo-maxweight-1-gespeicherten-zähler-anzeigen--direktes-skript"></a>
#### 1. Gespeicherten Zähler anzeigen – direktes Skript

**Parameter und Ablauf:**

- value speichert einen Aufruf ohne Argumente für sein eigenes Zeichen; Convert.ToString formatiert die Zahl für das Protokoll, ohne ihre Bedeutung zu ändern.

```csharp
var value = UO.MaxWeight();
UO.Print("WeightMax: " + Convert.ToString(value));
```

<a name="uo-maxweight-2-änderung-beobachten--skriptfunktion"></a>
#### 2. Änderung beobachten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait(500) trennt Vorher und Nachher um 500 Millisekunden. Die Differenz kann positiv, null oder negativ sein; Zwischenaktualisierungen und Charakteränderungen können übersprungen werden. Pause ist ein Beispiel.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.MaxWeight();
    await Delay(500);
    var after = UO.MaxWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-maxweight-3-vollständige-hilfsfunktion--skriptklasse"></a>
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

---

<a name="uo-mount"></a>
## UO.Mount

[Українська](UO-Topic-character-Part-3#uo-mount) · [Русский](RU-UO-Topic-character-Part-3#uo-mount) · [English](EN-UO-Topic-character-Part-3#uo-mount) · [Deutsch](DE-UO-Topic-character-Part-3#uo-mount) · [Français](FR-UO-Topic-character-Part-3#uo-mount) · [Italiano](IT-UO-Topic-character-Part-3#uo-mount) · [Español](ES-UO-Topic-character-Part-3#uo-mount) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-mount) · [日本語](JA-UO-Topic-character-Part-3#uo-mount) · [한국어](KO-UO-Topic-character-Part-3#uo-mount)

<a name="uo-mount-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Mount();
void UO.Mount(object? arg0);
```

Fordert das Mounten des ausgewählten Mounts/Elements an.

<a name="uo-mount-parameter"></a>
### Parameter

- `mount` – Optionale serial-Ziele. Ohne Argument wird LastTarget genommen. Das ist ID, nicht graphic/type. Ein stromführender mobile muss geladen sein und darf nicht weiter als eine Zelle entfernt sein; Der Gegenstand muss sich im Inventar des Charakters befinden (z. B. ein ätherisches Reittier). Ein beliebiger Gegenstand im Inventar wird nicht montierbar: Der Server entscheidet.

<a name="uo-mount-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie als separate Leitung auf, vergleichen Sie das Ergebnis nicht mit 1/true. Überprüfen Sie die 25-Ebene, nachdem der Server antwortet.

<a name="uo-mount-verhalten"></a>
### Verhalten

- Der Befehl sendet eine Anfrage zur Verwendung des Protokollobjekts UO (0x06) ohne Mausemulation. Es umgeht den üblichen double-Klick-Handler der Schnittstelle: Im Kriegsmodus wird die Anfrage nicht durch einen Angriff ersetzt.
- Der Zustand der Halterung wird aus dem Layer 25 gelesen. Es ändert sich nach den Serverdaten; Die Rückkehr vom Kommando bestätigt nicht den Abschluss der Landung/des Absteigens.
- Wiederholte Mount-/Dismount-Anfragen werden vorübergehend zusammengeführt: Es wird keine neue Anfrage gesendet, bis ein Layer-Wechsel, ein Zeichenwechsel oder 5 Sekunden vergangen sind. Dies schützt vor Duplikaten zwischen Skripten.
- Wenn der Charakter abwesend, nicht im Spiel oder wegen eines toten Charakters ist, wird die Anfrage nicht gesendet. Die endgültigen Regeln für Eigentum, Verfügbarkeit und Sitzplätze werden vom Server festgelegt.
- Wenn der Charakter bereits gemountet ist, das Ziel 0/self ist, zerstört, tot oder aufgrund der angegebenen Bedingungen nicht verfügbar ist, wird die Anfrage nicht gesendet. Der am Boden liegende Gegenstand wird abgewiesen.

<a name="uo-mount-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-mount-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Mount");
UO.Mount();
```

<a name="uo-mount-1-ohne-parameter-auf-lasttarget-landen--direktes-skript"></a>
#### 1. Ohne Parameter auf lasttarget landen – direktes Skript

**Parameter und Ablauf:**

- Keine Argumente: LastTarget wird verwendet. Print bestätigt nicht die Zustimmung des Servers.

```csharp
if (Truth(UO.GetSerial("lasttarget") == "0x00000000"))
{
    UO.Print("Mount target not selected");
    return null;
}
UO.Mount();
UO.Print("Mount request processed locally");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mount-2-übergeben-sie-explizites-id-und-überprüfen-sie-die-layer-skriptfunktion"></a>
#### 2. Übergeben Sie explizites ID und überprüfen Sie die Layer-Skriptfunktion

**Parameter und Ablauf:**

- mount=target, Zahl 25 bezieht sich auf die benutzerdefinierte Zeichenebene. Wenn Sie bereits mitfahren, ist eine erneute Anfrage nicht erforderlich.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(target == "0x00000000"))
    {
        return null;
    }

    if (Truth(UO.ObjAtLayer(25) == 0))
    {
        UO.Mount(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mount-3-vollständige-funktion-mit-begrenztem-warten--skriptklasse"></a>
#### 3. Vollständige Funktion mit begrenztem Warten – Skriptklasse

**Parameter und Ablauf:**

- Ziel – ID Ziele. Eine Anfrage, dann wartet bis 20 50 ms. true/false gibt unseren Helfer zurück, UO.Mount selbst gibt Unit zurück.
- false bedeutet, dass die Ebene nicht innerhalb dieses Zeitraums angezeigt wurde; Eine verspätete Serverantwort ist weiterhin möglich.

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
        var mounted = await TryMount("lasttarget");
        UO.Print("Mounted within one second: " + Convert.ToString(mounted));
        return null;
    }

    async Task<dynamic> TryMount(dynamic target)
    {
        if (Truth(UO.ObjAtLayer(25) != 0))
        {
            return true;
        }

        if (Truth(target == "0x00000000"))
        {
            return false;
        }

        UO.Mount(target);
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) != 0))
            {
                return true;
            }

            await Delay(50);
            attempts = attempts + 1;
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-objatlayer"></a>
## UO.ObjAtLayer

[Українська](UO-Topic-character-Part-3#uo-objatlayer) · [Русский](RU-UO-Topic-character-Part-3#uo-objatlayer) · [English](EN-UO-Topic-character-Part-3#uo-objatlayer) · [Deutsch](DE-UO-Topic-character-Part-3#uo-objatlayer) · [Français](FR-UO-Topic-character-Part-3#uo-objatlayer) · [Italiano](IT-UO-Topic-character-Part-3#uo-objatlayer) · [Español](ES-UO-Topic-character-Part-3#uo-objatlayer) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-objatlayer) · [日本語](JA-UO-Topic-character-Part-3#uo-objatlayer) · [한국어](KO-UO-Topic-character-Part-3#uo-objatlayer)

<a name="uo-objatlayer-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ObjAtLayer(object? arg0);
```

Findet einen Gegenstand auf der angegebenen Ebene der Ausrüstung Ihres eigenen Charakters.

<a name="uo-objatlayer-parameter"></a>
### Parameter

- `layer` – Ein erforderliches Argument: Layer-Nummer 1..29 oder ein Zeichenfolgenname aus der Liste unten. Die Zahl 0 und der Name Invalid ergeben 0. Groß-/Kleinschreibung und nachgestellte Leerzeichen des Namens werden ignoriert. Ein unbekannter Zeichenfolgenname verursacht einen Skriptfehler; Die Zahlenfolge „1“ ersetzt nicht die Zahl 1.
- `LayerType` – Ein erforderliches Argument: Layer-Nummer 1..29 oder ein Zeichenfolgenname aus der Liste unten. Die Zahl 0 und der Name Invalid ergeben 0. Groß-/Kleinschreibung und nachgestellte Leerzeichen des Namens werden ignoriert. Ein unbekannter Zeichenfolgenname verursacht einen Skriptfehler; Die Zahlenfolge „1“ ersetzt nicht die Zahl 1.

<a name="uo-objatlayer-rückgabewert"></a>
### Rückgabewert

Die numerische Form gibt int - serial für das Element oder 0 für eine leere/ungültige Ebene zurück. Die Zeichenfolgenform gibt string der Form „0x40001001“ zurück, wenn das Element gefunden wird, andernfalls int 0. Dies ist der ID des Artikels, nicht die Schichtnummer, graphic/type oder die Menge. Metadaten object? Die Zeichenfolgenform spiegelt zwei mögliche Ergebnistypen wider.

<a name="uo-objatlayer-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Gerätedaten self werden geprüft. Das Team öffnet die Tasche nicht, legt den Artikel nicht an und sendet auch keine Inspektionsanfrage.
- Zahlen außerhalb von 1..29 ergeben 0 ohne Modulo-Konvertierung 256; Beispielsweise kann 257 nicht die rechte Hand auswählen.
- Alle unterstützten numerischen Ebenen und Zeichenfolgennamen:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

<a name="uo-objatlayer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-objatlayer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

```csharp
object? item = UO.ObjAtLayer("Rhand");
if (item is string serial) UO.Print("Equipped serial: " + serial);
else UO.Print("The layer is empty");
```

<a name="uo-objatlayer-1-element-in-der-rechten-hand-nach-ebenenname--direktes-skript"></a>
#### 1. Element in der rechten Hand nach Ebenenname – direktes Skript

**Parameter und Ablauf:**

- Rhand wählt die Ebene 1 aus. Bei Erfolg ist hand eine Hex-Zeichenfolge; falls nicht vorhanden, die Nummer 0.
- Mit Convert.ToString können Sie beide möglichen Typen ausgeben. Das Ergebnis kann nicht als graphic der Waffe angesehen werden.

```csharp
object? hand = UO.ObjAtLayer("Rhand");
if (hand is string serial)
{
    UO.Print("Right hand serial: " + serial);
}
else
{
    UO.Print("Right hand is empty or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-objatlayer-2-zahlenebene-und-artikeleigenschaften--skriptfunktion"></a>
#### 2. Zahlenebene und Artikeleigenschaften – Skriptfunktion

**Parameter und Ablauf:**

- Die Zahl 2 wählt TwoHanded. Dieses Formular gibt immer int zurück.
- Exists prüft, ob das Element zum Lesen seiner Eigenschaften verfügbar ist. GetGraphic gibt ein separates type zurück.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.ObjAtLayer(2);
    if (Truth(UO.Exists(item)))
    {
        UO.Print("Two-handed layer serial: " + Convert.ToString(item));
        UO.Print("Graphic: " + UO.GetGraphic(item));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-objatlayer-3-holen-sie-sich-den-rucksack-und-suchen-sie-nach-einer-ungültigen-ebene--skriptklasse"></a>
#### 3. Holen Sie sich den Rucksack und suchen Sie nach einer ungültigen Ebene – Skriptklasse

**Parameter und Ablauf:**

- 21 – Schicht Backpack; Ergebnis 0 ist vor dem Laden der Ausrüstung möglich.
- 257 liegt außerhalb der Liste und ergibt immer 0. Dies ist keine alternative Bezeichnung für die 1-Schicht.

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
        var bag = UO.ObjAtLayer(21);
        var invalid = UO.ObjAtLayer(257);
        UO.Print("Backpack serial: " + Convert.ToString(bag));
        UO.Print("Invalid layer: " + Convert.ToString(invalid));
        return null;
    }
}
```

---

<a name="uo-objatlayerex"></a>
## UO.ObjAtLayerEx

[Українська](UO-Topic-character-Part-3#uo-objatlayerex) · [Русский](RU-UO-Topic-character-Part-3#uo-objatlayerex) · [English](EN-UO-Topic-character-Part-3#uo-objatlayerex) · [Deutsch](DE-UO-Topic-character-Part-3#uo-objatlayerex) · [Français](FR-UO-Topic-character-Part-3#uo-objatlayerex) · [Italiano](IT-UO-Topic-character-Part-3#uo-objatlayerex) · [Español](ES-UO-Topic-character-Part-3#uo-objatlayerex) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-objatlayerex) · [日本語](JA-UO-Topic-character-Part-3#uo-objatlayerex) · [한국어](KO-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-objatlayerex-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ObjAtLayerEx(object? arg0, object? arg1);
```

Liest ein Element/Container in der angegebenen Ebene für das angegebene geladene Zeichen.

<a name="uo-objatlayerex-parameter"></a>
### Parameter

- `LayerType` – Numerische Nummer der Ebene 1..29. Akzeptiert eine Ganzzahl oder eine numerische Zeichenfolge, z. B. 26 oder „0x1A“. String-Namen Rhand/ShopBuyRestock und Bare-Layer-Konstanten werden hier nicht in Zahlen umgewandelt. Verwenden Sie eine Zahl.
- `PlayerID` – Zeichenserie/mobile, eine Zahl, eine Hexadezimalzeichenfolge oder ein auflösbarer Objektname, z. B. „self“/„lasttarget“. Grafik/type des Artikels oder ID des Behälters selbst sind nicht geeignet.

<a name="uo-objatlayerex-rückgabewert"></a>
### Rückgabewert

int: serial des Artikels/Behälters auf der Ebene oder 0, wenn die Ebene leer/unbekannt ist, die Nummer ungültig ist oder kein Mobiltelefon geladen ist. Dies ist nicht bool oder eine Layer-Nummer.

<a name="uo-objatlayerex-verhalten"></a>
### Verhalten

- Das Lesen erfolgt lokal, ohne Ziel, Kauf, Containeröffnung und Netzwerkanfrage.
- Der Bereich 1..29 wird überprüft. Das Konvertieren eines ungeeigneten Zeichenfolgenparameters kann zu einem Fehler führen. Anstelle einer Nummer sollte kein beliebiger Layername übergeben werden.
- Für ein benutzerdefiniertes Zeichen mit einem String-Layer-Namen ist ein separates UO.ObjAtLayer verfügbar. Verwechseln Sie die Ebene nicht mit world Z, dem statischen Index oder der Gump-Koordinate.

<a name="uo-objatlayerex-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-objatlayerex-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ObjAtLayerEx(26, UO.GetSerial("lasttarget"));
UO.Print("ObjAtLayerEx: " + Convert.ToString(result));
```

<a name="uo-objatlayerex-1-erhalten-sie-einen-lagercontainer-und-listen-sie-produkte-auf--direktes-skript"></a>
#### 1. Erhalten Sie einen Lagercontainer und listen Sie Produkte auf – direktes Skript

**Parameter und Ablauf:**

- LayerType=26; PlayerID=Anbieter; shop – serial Container. Bei GetContent wird der Shop übergeben, nicht die Layernummer.
- Das Array wird von 0 bis zur Länge minus 1 indiziert. Jedes Element ist serial. Ein leeres Array bedeutet, dass keine unmittelbaren Elemente geladen sind; Der Kauf wird nicht erfüllt.

```csharp
var vendor = UO.GetSerial("lasttarget");
if (Truth(vendor == "0x00000000"))
{
    UO.Print("Vendor not selected");
    return null;
}
var shop = UO.ObjAtLayerEx(26, vendor);
if (Truth(shop == 0))
{
    UO.Print("ShopBuyRestock container is not loaded");
    return null;
}
UO.Print("Shop container ID: " + Convert.ToString(shop));
var items = UO.GetContent(shop);
var i = 0;
while (Truth(i < ArrayLength(items)))
{
    var item = items[i];
    UO.Print(UO.GetName(item) + " | ID: " + Convert.ToString(item));
    UO.Print("Graphic: " + Convert.ToString(UO.GetType(item)));
    i = i + 1;
}
UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-objatlayerex-2-wählen-sie-die-ware-des-gewünschten-graphic-aus-und-zählen-sie-die-einheiten--skriptfunktion"></a>
#### 2. Wählen Sie die Ware des gewünschten graphic aus und zählen Sie die Einheiten – Skriptfunktion

**Parameter und Ablauf:**

- wantedType ist graphic und Artikel ist ID eines einzelnen Artikels. stacks zählt Datensätze/Stacks; Einheiten addiert die darin enthaltene Zahl.
- Hierbei handelt es sich um die bereits erhaltene Menge und nicht um den durch einen zukünftigen Kauf garantierten Restbetrag. Hier ist kein Preis angegeben.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var vendor = UO.GetSerial("lasttarget");
    if (Truth(vendor == "0x00000000"))
    {
        UO.Print("Vendor not selected");
        return null;
    }

    var shop = UO.ObjAtLayerEx(26, vendor);
    if (Truth(shop == 0))
    {
        UO.Print("Shop layer is not loaded");
        return null;
    }

    var wantedType = 0x1766;
    var stacks = 0;
    var units = 0;
    var items = UO.GetContent(shop);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        var item = items[i];
        if (Truth(UO.GetType(item) == wantedType))
        {
            stacks = stacks + 1;
            units = units + UO.GetQuantity(item);
        }

        i = i + 1;
    }

    UO.Print("Stacks: " + Convert.ToString(stacks) + " | Units: " + Convert.ToString(units));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-objatlayerex-3-vergleichen-sie-drei-speicherebenen-durch-die-vollständige-prozedur--skriptklasse"></a>
#### 3. Vergleichen Sie drei Speicherebenen durch die vollständige Prozedur – Skriptklasse

**Parameter und Ablauf:**

- ShowVendorLayer wird vollständig deklariert. Anbieter – ID NPC, layerNumber – 26/27/28, Bildunterschrift – nur Unterschrift.
- Die Container sind dem Kunden möglicherweise unbekannt. 0 wird vor GetContent geprüft: Ein explizites GetContent(0) würde bedeuten, dass nach Gegenständen am Boden gefragt wird, was hier nicht erforderlich ist.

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
        var vendor = UO.GetSerial("lasttarget");
        if (Truth(vendor == "0x00000000"))
        {
            UO.Print("Vendor not selected");
            return null;
        }

        ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk");
        ShowVendorLayer(vendor, 27, "ShopBuy / NRstk");
        ShowVendorLayer(vendor, 28, "ShopSell / Sell");
        return null;
    }

    void ShowVendorLayer(dynamic vendor, dynamic layerNumber, dynamic caption)
    {
        var container = UO.ObjAtLayerEx(layerNumber, vendor);
        if (Truth(container == 0))
        {
            UO.Print(caption + ": not loaded");
            return;
        }

        var items = UO.GetContent(container);
        UO.Print(caption + " | Container ID: " + Convert.ToString(container));
        UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-paralyzed"></a>
## UO.Paralyzed

[Українська](UO-Topic-character-Part-3#uo-paralyzed) · [Русский](RU-UO-Topic-character-Part-3#uo-paralyzed) · [English](EN-UO-Topic-character-Part-3#uo-paralyzed) · [Deutsch](DE-UO-Topic-character-Part-3#uo-paralyzed) · [Français](FR-UO-Topic-character-Part-3#uo-paralyzed) · [Italiano](IT-UO-Topic-character-Part-3#uo-paralyzed) · [Español](ES-UO-Topic-character-Part-3#uo-paralyzed) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-paralyzed) · [日本語](JA-UO-Topic-character-Part-3#uo-paralyzed) · [한국어](KO-UO-Topic-character-Part-3#uo-paralyzed)

<a name="uo-paralyzed-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Paralyzed();
int UO.Paralyzed(object? arg0);
```

Überprüft die dem Client bekannte Lähmungsflagge des Charakters.

<a name="uo-paralyzed-parameter"></a>
### Parameter

- `value` – Optional serial/ID mobile: Zahl, Hexadezimalzeichenfolge, self, lasttarget oder ein anderer Standardobjektname oder AddObject-Name. Dies ist nicht graphic/type. Ohne Argument wird self verwendet. Unbekannter Name wird in 0 aufgelöst; Ziel öffnet sich nicht.

<a name="uo-paralyzed-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – geladen mobile hat Flag IsParalyzed; 0 (Bedingung nicht erfüllt) – kein Flag, mobile unbekannt, gelöscht oder das Objekt ist ein Element. Dies ist keine Zeit der Lähmung und garantiert nicht die Bewegungsfähigkeit mit dem Ergebnis 0.

<a name="uo-paralyzed-verhalten"></a>
### Verhalten

- Verwenden Sie Paralyzed, um die Lähmungsflagge zu überprüfen. Die Varianten Is/Get, GetParalisa, Frozen und GetLocked lesen das gleiche Flag.
- Der Befehl liest nur lokale Daten. Es wendet keine Lähmung an oder entfernt sie, wartet nicht auf deren Ende und sendet keine Aktualisierungsanforderung an den Server.
- Das Ergebnis dieses Befehls ist vom Typ int: Verwenden Sie if (Wert != 0) oder if (Wert == 0). Direkte Vergleiche mit true/false und if (value) in C# sind nicht zulässig. Der Wert behält die Bedeutung des Flags bei, nicht die Menge oder ID.

<a name="uo-paralyzed-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-paralyzed-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Paralyzed();
UO.Print("Paralyzed: " + Convert.ToString(result));
```

<a name="uo-paralyzed-1-testen-sie-sich-selbst-über-true--direktskript"></a>
#### 1. Testen Sie sich selbst über true – Direktskript

**Parameter und Ablauf:**

- Leere Klammern wählen self. Der Staat speichert einen Schnappschuss der Flagge. true ist die numerische Konstante 1.
- Ein Ergebnis von false schließt eine Wand, mangelnde Ausdauer oder einen anderen Grund für das Anhalten nicht aus.

```csharp
var state = UO.Paralyzed();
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

<a name="uo-paralyzed-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- target speichert die Hex-Zeichenfolge serial des letzten Ziels. IsNpc prüft, ob es sich um den geladenen mobile handelt, einschließlich der Spieler.
- Der Befehl mit dem Argument lautet Ziel. Sie wählt keinen neuen Charakter und ändert auch nicht lasttarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.Paralyzed(target);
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

<a name="uo-paralyzed-3-begrenzte-wartezeit-bis-zur-beseitigung-der-lähmung--szenarioklasse"></a>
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
        while (Truth(Truth(UO.Paralyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.Paralyzed()) == false))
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

---

<a name="uo-physicalresist"></a>
## UO.PhysicalResist

[Українська](UO-Topic-character-Part-3#uo-physicalresist) · [Русский](RU-UO-Topic-character-Part-3#uo-physicalresist) · [English](EN-UO-Topic-character-Part-3#uo-physicalresist) · [Deutsch](DE-UO-Topic-character-Part-3#uo-physicalresist) · [Français](FR-UO-Topic-character-Part-3#uo-physicalresist) · [Italiano](IT-UO-Topic-character-Part-3#uo-physicalresist) · [Español](ES-UO-Topic-character-Part-3#uo-physicalresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-physicalresist) · [日本語](JA-UO-Topic-character-Part-3#uo-physicalresist) · [한국어](KO-UO-Topic-character-Part-3#uo-physicalresist)

<a name="uo-physicalresist-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.PhysicalResist();
```

Liest das Widerstandsfeld des aktuellen Charakters: physische Rüstung/Widerstand.

<a name="uo-physicalresist-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-physicalresist-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="uo-physicalresist-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.PhysicalResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- PhysicalResistance – Server-Rüstungs-/Statusfeld: Der klassische Server kann die Rüstungsbewertung übertragen, und Regeln mit Widerständen können physischen Widerstand übertragen. API konvertiert nicht von einem zum anderen und berechnet nicht den Prozentsatz der Schadensreduzierung. Armor und physische Aliase lesen dasselbe Feld.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- RegisterCharacterGetterAliases fügt fehlende Funktionen ohne Argumente und Inline-Namen für das Feld hinzu. Vorhandene Kompatibilitätszweige lesen dasselbe Bridge-Feld. Die Groß-/Kleinschreibung des Namens ist nicht wichtig; Intrinsic ohne Klammern wird erneut gelesen, wenn es nicht durch eine Variable überschrieben wird.

<a name="uo-physicalresist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-physicalresist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PhysicalResist();
UO.Print("PhysicalResist: " + Convert.ToString(result));
```

<a name="uo-physicalresist-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.PhysicalResist();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-physicalresist-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PhysicalResist();
    await Delay(500);
    var after = UO.PhysicalResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-physicalresist-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
#### 3. Vollständige Funktion zum Testen des minimalen Widerstands – Skriptklasse

**Parameter und Ablauf:**

- Minimum=50 ist ein Beispiel für eine Anforderung, kein Client-Limit. ResistanceAtLeast lehnt den fehlenden Player ab, liest einen Wert und gibt bool zurück: true oder false, wenn Wert >= Minimum. Der Widerstand selbst beträgt nicht bool. Die Funktion wird unten vollständig deklariert.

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

        var value = UO.PhysicalResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-poison"></a>
## UO.Poison

[Українська](UO-Topic-character-Part-3#uo-poison) · [Русский](RU-UO-Topic-character-Part-3#uo-poison) · [English](EN-UO-Topic-character-Part-3#uo-poison) · [Deutsch](DE-UO-Topic-character-Part-3#uo-poison) · [Français](FR-UO-Topic-character-Part-3#uo-poison) · [Italiano](IT-UO-Topic-character-Part-3#uo-poison) · [Español](ES-UO-Topic-character-Part-3#uo-poison) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-poison) · [日本語](JA-UO-Topic-character-Part-3#uo-poison) · [한국어](KO-UO-Topic-character-Part-3#uo-poison)

<a name="uo-poison-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Poison();
void UO.Poison(object? arg0);
```

Verwendet bei Bedarf die Fertigkeit „Vergiftung“ auf ein bestimmtes Ziel.

<a name="uo-poison-parameter"></a>
### Parameter

- `target` – Optionaler serial/Ziel-Alias. Keine Argumente – nur UseSkill("Poisoning"). Mit Argument - UseSkillAtTarget("Vergiftung", Ziel).

<a name="uo-poison-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-poison-verhalten"></a>
### Verhalten

- Der registrierte Legacy-Befehl ist kein Getter für Giftresistenz oder Giftstatus. Der Zweig beschwört die Fertigkeit und wirft sie ab 1/0.
- In einem Formular mit einem Ziel prüft UseSkillAtTarget, ob ein positives Ergebnis vorliegt. serial bereitet das Ziel vor, bevor die Fertigkeit angefordert wird. Wenn die Fertigkeit nicht akzeptiert wird, wird das Ziel abgebrochen. Eine Vergiftung des Ziels durch den Server ist nicht garantiert.

<a name="uo-poison-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-poison-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Poison");
UO.Poison();
```

<a name="uo-poison-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Verwendet bei Bedarf die Fertigkeit „Vergiftung“ auf ein bestimmtes Ziel.

```csharp
UO.Poison();
```

<a name="uo-poison-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Der registrierte Legacy-Befehl ist kein Getter für Giftresistenz oder Giftstatus. Der Zweig beschwört die Fertigkeit und wirft sie ab 1/0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.Poison("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-poison-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- In einem Formular mit einem Ziel prüft UseSkillAtTarget, ob ein positives Ergebnis vorliegt. serial bereitet das Ziel vor, bevor die Fertigkeit angefordert wird. Wenn die Fertigkeit nicht akzeptiert wird, wird das Ziel abgebrochen. Eine Vergiftung des Ziels durch den Server ist nicht garantiert.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Poison(id);
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-poisonresist"></a>
## UO.PoisonResist

[Українська](UO-Topic-character-Part-3#uo-poisonresist) · [Русский](RU-UO-Topic-character-Part-3#uo-poisonresist) · [English](EN-UO-Topic-character-Part-3#uo-poisonresist) · [Deutsch](DE-UO-Topic-character-Part-3#uo-poisonresist) · [Français](FR-UO-Topic-character-Part-3#uo-poisonresist) · [Italiano](IT-UO-Topic-character-Part-3#uo-poisonresist) · [Español](ES-UO-Topic-character-Part-3#uo-poisonresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-poisonresist) · [日本語](JA-UO-Topic-character-Part-3#uo-poisonresist) · [한국어](KO-UO-Topic-character-Part-3#uo-poisonresist)

<a name="uo-poisonresist-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.PoisonResist();
```

Liest das Widerstandsfeld des aktuellen Charakters: Gift.

<a name="uo-poisonresist-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-poisonresist-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="uo-poisonresist-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.PoisonResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- Elementare Felder gibt es in den erweiterten Formen CharacterStatus (0x11), type >= 4. Der Befehl selbst prüft nicht die Server-Epoche. Der kompakte/alte Status ohne diese Felder verlässt den vorherigen Cache; Der neue Spieler ist zunächst 0. Giftresistenz ist keine Poisoned-Flagge; Es handelt sich auch nicht um eine Fertigkeit zur Abwehr von Zaubersprüchen.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- RegisterCharacterGetterAliases fügt fehlende Funktionen ohne Argumente und Inline-Namen für das Feld hinzu. Vorhandene Kompatibilitätszweige lesen dasselbe Bridge-Feld. Die Groß-/Kleinschreibung des Namens ist nicht wichtig; Intrinsic ohne Klammern wird erneut gelesen, wenn es nicht durch eine Variable überschrieben wird.

<a name="uo-poisonresist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-poisonresist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PoisonResist();
UO.Print("PoisonResist: " + Convert.ToString(result));
```

<a name="uo-poisonresist-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.PoisonResist();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="uo-poisonresist-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PoisonResist();
    await Delay(500);
    var after = UO.PoisonResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-poisonresist-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
#### 3. Vollständige Funktion zum Testen des minimalen Widerstands – Skriptklasse

**Parameter und Ablauf:**

- Minimum=50 ist ein Beispiel für eine Anforderung, kein Client-Limit. ResistanceAtLeast lehnt den fehlenden Player ab, liest einen Wert und gibt bool zurück: true oder false, wenn Wert >= Minimum. Der Widerstand selbst beträgt nicht bool. Die Funktion wird unten vollständig deklariert.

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

        var value = UO.PoisonResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-poisoned"></a>
## UO.Poisoned

[Українська](UO-Topic-character-Part-3#uo-poisoned) · [Русский](RU-UO-Topic-character-Part-3#uo-poisoned) · [English](EN-UO-Topic-character-Part-3#uo-poisoned) · [Deutsch](DE-UO-Topic-character-Part-3#uo-poisoned) · [Français](FR-UO-Topic-character-Part-3#uo-poisoned) · [Italiano](IT-UO-Topic-character-Part-3#uo-poisoned) · [Español](ES-UO-Topic-character-Part-3#uo-poisoned) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-poisoned) · [日本語](JA-UO-Topic-character-Part-3#uo-poisoned) · [한국어](KO-UO-Topic-character-Part-3#uo-poisoned)

<a name="uo-poisoned-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Poisoned();
int UO.Poisoned(object? arg0);
```

Überprüft die Vergiftung des Charakters.

<a name="uo-poisoned-parameter"></a>
### Parameter

- `id` – Optionales Objekt in den gezeigten Formen: serial nach Nummer/Hex-Zeichenfolge, self, lasttarget oder registrierter Name AddObject. Das ist nicht type. Lesen Sie ohne Argument self. Unbekannter Text führt in manchen Formularen zu einem Konvertierungsfehler; Überprüfen Sie den Namen, bevor Sie anrufen.

<a name="uo-poisoned-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Prüfergebnis != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig. 1 - mobile hat IsPoisoned, 0 hat keine Flagge oder mobile fehlt. Der Giftgrad und die verbleibende Zeit werden nicht zurückgegeben.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-poisoned-verhalten"></a>
### Verhalten

- Liest das lokale Modell: öffnet das Ziel nicht, fordert keinen Status an, ändert das Flag nicht und sendet das Paket nicht. Ein zerstörtes Objekt gilt bereits als fehlend, bevor der Eintrag aus dem Wörterbuch gelöscht wird.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Für Poisoned/Flying wird die Protokollversion berücksichtigt: bis 7.0.0.0 Bit 0x04 bedeutet Poison; beginnend mit 7.0.0.0 bedeutet es Flucht und das Gift wird separat gelagert. Der Flug wird nicht von Z aus berechnet.

<a name="uo-poisoned-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-poisoned-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Poisoned();
UO.Print("Poisoned: " + Convert.ToString(result));
```

<a name="uo-poisoned-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv speichert das Ergebnis einmal; true und false definieren zwei Zweige. Print zeigt nur eine Beispielnachricht an.

```csharp
var active = UO.Poisoned();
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

<a name="uo-poisoned-2-ausgewähltes-objekt-und-volle-funktion-readstate--skriptfunktion"></a>
#### 2. Ausgewähltes Objekt und volle Funktion ReadState – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget – zuvor ausgewähltes Objekt. Exists prüft, ob es vorhanden ist. obj ist der einzige Parameter ReadState; Die Funktion gibt das Ergebnis des Befehls ohne Änderung zurück. Seine Definition ist im kopierten Code enthalten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
    return UO.Poisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-poisoned-3-beachten-sie-eine-änderung-in-einer-halben-sekunde--skriptklasse"></a>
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
        var before = UO.Poisoned();
        await Delay(500);
        var after = UO.Poisoned();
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

---

<a name="uo-race"></a>
## UO.Race

[Українська](UO-Topic-character-Part-3#uo-race) · [Русский](RU-UO-Topic-character-Part-3#uo-race) · [English](EN-UO-Topic-character-Part-3#uo-race) · [Deutsch](DE-UO-Topic-character-Part-3#uo-race) · [Français](FR-UO-Topic-character-Part-3#uo-race) · [Italiano](IT-UO-Topic-character-Part-3#uo-race) · [Español](ES-UO-Topic-character-Part-3#uo-race) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-race) · [日本語](JA-UO-Topic-character-Part-3#uo-race) · [한국어](KO-UO-Topic-character-Part-3#uo-race)

<a name="uo-race-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.Race();
```

Liest die Rasse des Charakters aus dem Clientmodell.

<a name="uo-race-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-race-rückgabewert"></a>
### Rückgabewert

int – 1=Mensch, 2=Elf, 3=Wasserspeier entsprechend dem Kundenmodell. 0 bedeutet, dass kein Zeichen geladen ist. Es ist nicht body/graphic und nicht serial.

<a name="uo-race-verhalten"></a>
### Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

<a name="uo-race-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-race-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.Race();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-race-1-zeigen-sie-den-aktuellen-wert-ihres-charakters-an--direktes-skript"></a>
#### 1. Zeigen Sie den aktuellen Wert Ihres Charakters an – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente bezieht sich auf self. Die Rasse des Charakters wird im Wert gespeichert.
- Convert.ToString wandelt die auszugebende Zahl um und ändert die Bedeutung des Ergebnisses nicht.

```csharp
var value = UO.Race();
UO.Print("Race: " + Convert.ToString(value));
```

<a name="uo-race-2-wert-in-der-anwendungsvalidierung-verwenden--skriptfunktion"></a>
#### 2. Wert in der Anwendungsvalidierung verwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der Wert wird einmal ohne Argumente gelesen. Die Rasse des Charakters wird in der angezeigten Berechnung oder Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Race();
    if (Truth(value == 3))
    {
        UO.Print("Player race is gargoyle");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-race-3-sehen-sie-sich-die-veränderung-in-einer-sekunde-an--skriptunterricht"></a>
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
        var before = UO.Race();
        await Delay(1000);
        var after = UO.Race();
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

<a name="uo-removeearrings"></a>
## UO.RemoveEarrings

[Українська](UO-Topic-character-Part-3#uo-removeearrings) · [Русский](RU-UO-Topic-character-Part-3#uo-removeearrings) · [English](EN-UO-Topic-character-Part-3#uo-removeearrings) · [Deutsch](DE-UO-Topic-character-Part-3#uo-removeearrings) · [Français](FR-UO-Topic-character-Part-3#uo-removeearrings) · [Italiano](IT-UO-Topic-character-Part-3#uo-removeearrings) · [Español](ES-UO-Topic-character-Part-3#uo-removeearrings) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-removeearrings) · [日本語](JA-UO-Topic-character-Part-3#uo-removeearrings) · [한국어](KO-UO-Topic-character-Part-3#uo-removeearrings)

<a name="uo-removeearrings-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RemoveEarrings();
```

Fordert die Entfernung eines Elements aus der Ohrschicht an.

<a name="uo-removeearrings-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-removeearrings-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-removeearrings-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias ruft Unequip("Ear") auf. ConvertLayer wählt die numerische Ebene Brücke aus. Unequip fordert die Übertragung in den Rucksack an.
- Das Ergebnis des internen Unequip (1/0) des Legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

<a name="uo-removeearrings-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-removeearrings-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RemoveEarrings");
UO.RemoveEarrings();
```

<a name="uo-removeearrings-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert die Entfernung eines Elements aus der Ohrschicht an.

```csharp
UO.RemoveEarrings();
```

<a name="uo-removeearrings-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias ruft Unequip("Ear") auf. ConvertLayer wählt die numerische Ebene Brücke aus. Unequip fordert die Übertragung in den Rucksack an.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Ear"));
    UO.RemoveEarrings();
    return null;
}
```

<a name="uo-removeearrings-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Das Ergebnis des internen Unequip (1/0) des Legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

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
        UO.RemoveEarrings();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ear"));
        return null;
    }
}
```

---

<a name="uo-removehat"></a>
## UO.RemoveHat

[Українська](UO-Topic-character-Part-3#uo-removehat) · [Русский](RU-UO-Topic-character-Part-3#uo-removehat) · [English](EN-UO-Topic-character-Part-3#uo-removehat) · [Deutsch](DE-UO-Topic-character-Part-3#uo-removehat) · [Français](FR-UO-Topic-character-Part-3#uo-removehat) · [Italiano](IT-UO-Topic-character-Part-3#uo-removehat) · [Español](ES-UO-Topic-character-Part-3#uo-removehat) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-removehat) · [日本語](JA-UO-Topic-character-Part-3#uo-removehat) · [한국어](KO-UO-Topic-character-Part-3#uo-removehat)

<a name="uo-removehat-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RemoveHat();
```

Fordert die Entfernung eines Elements aus der Hat-Ebene an.

<a name="uo-removehat-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-removehat-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-removehat-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias ruft Unequip("Hat") auf. ConvertLayer wählt die numerische Ebene Brücke aus. Unequip fordert die Übertragung an den Rucksack an.
- Das Ergebnis des internen Unequip (1/0) des Legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

<a name="uo-removehat-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-removehat-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RemoveHat");
UO.RemoveHat();
```

<a name="uo-removehat-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert die Entfernung eines Elements aus der Hat-Ebene an.

```csharp
UO.RemoveHat();
```

<a name="uo-removehat-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias ruft Unequip("Hat") auf. ConvertLayer wählt die numerische Ebene Brücke aus. Unequip fordert die Übertragung an den Rucksack an.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Hat"));
    UO.RemoveHat();
    return null;
}
```

<a name="uo-removehat-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Das Ergebnis des internen Unequip (1/0) des Legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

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
        UO.RemoveHat();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Hat"));
        return null;
    }
}
```

---

<a name="uo-removeneckless"></a>
## UO.RemoveNeckless

[Українська](UO-Topic-character-Part-3#uo-removeneckless) · [Русский](RU-UO-Topic-character-Part-3#uo-removeneckless) · [English](EN-UO-Topic-character-Part-3#uo-removeneckless) · [Deutsch](DE-UO-Topic-character-Part-3#uo-removeneckless) · [Français](FR-UO-Topic-character-Part-3#uo-removeneckless) · [Italiano](IT-UO-Topic-character-Part-3#uo-removeneckless) · [Español](ES-UO-Topic-character-Part-3#uo-removeneckless) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-removeneckless) · [日本語](JA-UO-Topic-character-Part-3#uo-removeneckless) · [한국어](KO-UO-Topic-character-Part-3#uo-removeneckless)

<a name="uo-removeneckless-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RemoveNeckless();
```

Fordert an, dass ein Element aus der Halsebene entfernt wird.

<a name="uo-removeneckless-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-removeneckless-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-removeneckless-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias ruft Unequip("Neck") auf. ConvertLayer wählt die numerische Ebene Brücke aus. Unequip fordert die Übertragung in den Rucksack an.
- Das Ergebnis des internen Unequip (1/0) des Legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

<a name="uo-removeneckless-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-removeneckless-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RemoveNeckless");
UO.RemoveNeckless();
```

<a name="uo-removeneckless-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert an, dass ein Element aus der Halsebene entfernt wird.

```csharp
UO.RemoveNeckless();
```

<a name="uo-removeneckless-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias ruft Unequip("Neck") auf. ConvertLayer wählt die numerische Ebene Brücke aus. Unequip fordert die Übertragung in den Rucksack an.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Neck"));
    UO.RemoveNeckless();
    return null;
}
```

<a name="uo-removeneckless-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Das Ergebnis des internen Unequip (1/0) des Legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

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
        UO.RemoveNeckless();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Neck"));
        return null;
    }
}
```

---

<a name="uo-removering"></a>
## UO.RemoveRing

[Українська](UO-Topic-character-Part-3#uo-removering) · [Русский](RU-UO-Topic-character-Part-3#uo-removering) · [English](EN-UO-Topic-character-Part-3#uo-removering) · [Deutsch](DE-UO-Topic-character-Part-3#uo-removering) · [Français](FR-UO-Topic-character-Part-3#uo-removering) · [Italiano](IT-UO-Topic-character-Part-3#uo-removering) · [Español](ES-UO-Topic-character-Part-3#uo-removering) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-removering) · [日本語](JA-UO-Topic-character-Part-3#uo-removering) · [한국어](KO-UO-Topic-character-Part-3#uo-removering)

<a name="uo-removering-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RemoveRing();
```

Fordert die Entfernung eines Elements aus der Ringebene an.

<a name="uo-removering-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-removering-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-removering-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias ruft Unequip("Ring") auf. ConvertLayer wählt die numerische Ebene Brücke aus. Unequip fordert die Übertragung in den Rucksack an.
- Das Ergebnis des internen Unequip (1/0) des Legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

<a name="uo-removering-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-removering-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RemoveRing");
UO.RemoveRing();
```

<a name="uo-removering-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert die Entfernung eines Elements aus der Ringebene an.

```csharp
UO.RemoveRing();
```

<a name="uo-removering-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias ruft Unequip("Ring") auf. ConvertLayer wählt die numerische Ebene Brücke aus. Unequip fordert die Übertragung in den Rucksack an.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Ring"));
    UO.RemoveRing();
    return null;
}
```

<a name="uo-removering-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Das Ergebnis des internen Unequip (1/0) des Legacy-Befehls wird verworfen; Rufen Sie auf einer separaten Leitung an. Wenn kein Artikel/Rucksack vorhanden ist, kann die Anfrage möglicherweise nicht ausgeführt werden. Die ObjAtLayer-Prüfung nach dem Aufruf liest nur den lokalen Status.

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
        UO.RemoveRing();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ring"));
        return null;
    }
}
```

---

<a name="uo-requeststats"></a>
## UO.RequestStats

[Українська](UO-Topic-character-Part-3#uo-requeststats) · [Русский](RU-UO-Topic-character-Part-3#uo-requeststats) · [English](EN-UO-Topic-character-Part-3#uo-requeststats) · [Deutsch](DE-UO-Topic-character-Part-3#uo-requeststats) · [Français](FR-UO-Topic-character-Part-3#uo-requeststats) · [Italiano](IT-UO-Topic-character-Part-3#uo-requeststats) · [Español](ES-UO-Topic-character-Part-3#uo-requeststats) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-requeststats) · [日本語](JA-UO-Topic-character-Part-3#uo-requeststats) · [한국어](KO-UO-Topic-character-Part-3#uo-requeststats)

<a name="uo-requeststats-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.RequestStats(object? arg0);
```

Fordert den Status des Charakters mit serial an.

<a name="uo-requeststats-parameter"></a>
### Parameter

- `id` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `ObjID` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `serialOrName` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.

<a name="uo-requeststats-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-requeststats-verhalten"></a>
### Verhalten

- RequestStats ruft RequestMobileStatus(_world, serial, true) auf. Der Aufruf gibt kein Array von Merkmalen zurück und wartet nicht auf eine Antwort; Auf GetHP/GetStr folgt das Auslesen des lokalen Modells.
- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

<a name="uo-requeststats-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-requeststats-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.RequestStats");
UO.RequestStats(UO.GetSerial("lasttarget"));
```

<a name="uo-requeststats-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert den Status des Charakters mit serial an.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestStats(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requeststats-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- RequestStats ruft RequestMobileStatus(_world, serial, true) auf. Der Aufruf gibt kein Array von Merkmalen zurück und wartet nicht auf eine Antwort; Auf GetHP/GetStr folgt das Auslesen des lokalen Modells.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RequestStats(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requeststats-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
            UO.RequestStats(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistcold"></a>
## UO.ResistCold

[Українська](UO-Topic-character-Part-3#uo-resistcold) · [Русский](RU-UO-Topic-character-Part-3#uo-resistcold) · [English](EN-UO-Topic-character-Part-3#uo-resistcold) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistcold) · [Français](FR-UO-Topic-character-Part-3#uo-resistcold) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistcold) · [Español](ES-UO-Topic-character-Part-3#uo-resistcold) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistcold) · [日本語](JA-UO-Topic-character-Part-3#uo-resistcold) · [한국어](KO-UO-Topic-character-Part-3#uo-resistcold)

<a name="uo-resistcold-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ResistCold();
```

Liest das Widerstandsfeld des aktuellen Charakters: kalt.

<a name="uo-resistcold-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-resistcold-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="uo-resistcold-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.ColdResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- Elementare Felder gibt es in den erweiterten Formen CharacterStatus (0x11), type >= 4. Der Befehl selbst prüft nicht die Server-Epoche. Der kompakte/alte Status ohne diese Felder verlässt den vorherigen Cache; Der neue Spieler ist zunächst 0. Giftresistenz ist keine Poisoned-Flagge; Es handelt sich auch nicht um eine Fertigkeit zur Abwehr von Zaubersprüchen.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- RegisterCharacterGetterAliases fügt fehlende Funktionen ohne Argumente und Inline-Namen für das Feld hinzu. Vorhandene Kompatibilitätszweige lesen dasselbe Bridge-Feld. Die Groß-/Kleinschreibung des Namens ist nicht wichtig; Intrinsic ohne Klammern wird erneut gelesen, wenn es nicht durch eine Variable überschrieben wird.

<a name="uo-resistcold-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-resistcold-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ResistCold();
UO.Print("ResistCold: " + Convert.ToString(result));
```

<a name="uo-resistcold-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.ResistCold();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="uo-resistcold-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistCold();
    await Delay(500);
    var after = UO.ResistCold();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistcold-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
#### 3. Vollständige Funktion zum Testen des minimalen Widerstands – Skriptklasse

**Parameter und Ablauf:**

- Minimum=50 ist ein Beispiel für eine Anforderung, kein Client-Limit. ResistanceAtLeast lehnt den fehlenden Player ab, liest einen Wert und gibt bool zurück: true oder false, wenn Wert >= Minimum. Der Widerstand selbst beträgt nicht bool. Die Funktion wird unten vollständig deklariert.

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

        var value = UO.ResistCold();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistenergy"></a>
## UO.ResistEnergy

[Українська](UO-Topic-character-Part-3#uo-resistenergy) · [Русский](RU-UO-Topic-character-Part-3#uo-resistenergy) · [English](EN-UO-Topic-character-Part-3#uo-resistenergy) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistenergy) · [Français](FR-UO-Topic-character-Part-3#uo-resistenergy) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistenergy) · [Español](ES-UO-Topic-character-Part-3#uo-resistenergy) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistenergy) · [日本語](JA-UO-Topic-character-Part-3#uo-resistenergy) · [한국어](KO-UO-Topic-character-Part-3#uo-resistenergy)

<a name="uo-resistenergy-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ResistEnergy();
```

Liest das Widerstandsfeld des aktuellen Charakters: Energie.

<a name="uo-resistenergy-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-resistenergy-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="uo-resistenergy-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.EnergyResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- Elementare Felder gibt es in den erweiterten Formen CharacterStatus (0x11), type >= 4. Der Befehl selbst prüft nicht die Server-Epoche. Der kompakte/alte Status ohne diese Felder verlässt den vorherigen Cache; Der neue Spieler ist zunächst 0. Giftresistenz ist keine Poisoned-Flagge; Es handelt sich auch nicht um eine Fertigkeit zur Abwehr von Zaubersprüchen.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- RegisterCharacterGetterAliases fügt fehlende Funktionen ohne Argumente und Inline-Namen für das Feld hinzu. Vorhandene Kompatibilitätszweige lesen dasselbe Bridge-Feld. Die Groß-/Kleinschreibung des Namens ist nicht wichtig; Intrinsic ohne Klammern wird erneut gelesen, wenn es nicht durch eine Variable überschrieben wird.

<a name="uo-resistenergy-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-resistenergy-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ResistEnergy();
UO.Print("ResistEnergy: " + Convert.ToString(result));
```

<a name="uo-resistenergy-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.ResistEnergy();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="uo-resistenergy-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistEnergy();
    await Delay(500);
    var after = UO.ResistEnergy();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistenergy-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
#### 3. Vollständige Funktion zum Testen des minimalen Widerstands – Skriptklasse

**Parameter und Ablauf:**

- Minimum=50 ist ein Beispiel für eine Anforderung, kein Client-Limit. ResistanceAtLeast lehnt den fehlenden Player ab, liest einen Wert und gibt bool zurück: true oder false, wenn Wert >= Minimum. Der Widerstand selbst beträgt nicht bool. Die Funktion wird unten vollständig deklariert.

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

        var value = UO.ResistEnergy();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistfire"></a>
## UO.ResistFire

[Українська](UO-Topic-character-Part-3#uo-resistfire) · [Русский](RU-UO-Topic-character-Part-3#uo-resistfire) · [English](EN-UO-Topic-character-Part-3#uo-resistfire) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistfire) · [Français](FR-UO-Topic-character-Part-3#uo-resistfire) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistfire) · [Español](ES-UO-Topic-character-Part-3#uo-resistfire) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistfire) · [日本語](JA-UO-Topic-character-Part-3#uo-resistfire) · [한국어](KO-UO-Topic-character-Part-3#uo-resistfire)

<a name="uo-resistfire-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ResistFire();
```

Liest das Widerstandsfeld des aktuellen Charakters: Feuer.

<a name="uo-resistfire-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-resistfire-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="uo-resistfire-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.FireResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- Elementare Felder gibt es in den erweiterten Formen CharacterStatus (0x11), type >= 4. Der Befehl selbst prüft nicht die Server-Epoche. Der kompakte/alte Status ohne diese Felder verlässt den vorherigen Cache; Der neue Spieler ist zunächst 0. Giftresistenz ist keine Poisoned-Flagge; Es handelt sich auch nicht um eine Fertigkeit zur Abwehr von Zaubersprüchen.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- RegisterCharacterGetterAliases fügt fehlende Funktionen ohne Argumente und Inline-Namen für das Feld hinzu. Vorhandene Kompatibilitätszweige lesen dasselbe Bridge-Feld. Die Groß-/Kleinschreibung des Namens ist nicht wichtig; Intrinsic ohne Klammern wird erneut gelesen, wenn es nicht durch eine Variable überschrieben wird.

<a name="uo-resistfire-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-resistfire-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ResistFire();
UO.Print("ResistFire: " + Convert.ToString(result));
```

<a name="uo-resistfire-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.ResistFire();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="uo-resistfire-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistFire();
    await Delay(500);
    var after = UO.ResistFire();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistfire-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
#### 3. Vollständige Funktion zum Testen des minimalen Widerstands – Skriptklasse

**Parameter und Ablauf:**

- Minimum=50 ist ein Beispiel für eine Anforderung, kein Client-Limit. ResistanceAtLeast lehnt den fehlenden Player ab, liest einen Wert und gibt bool zurück: true oder false, wenn Wert >= Minimum. Der Widerstand selbst beträgt nicht bool. Die Funktion wird unten vollständig deklariert.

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

        var value = UO.ResistFire();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistphysical"></a>
## UO.ResistPhysical

[Українська](UO-Topic-character-Part-3#uo-resistphysical) · [Русский](RU-UO-Topic-character-Part-3#uo-resistphysical) · [English](EN-UO-Topic-character-Part-3#uo-resistphysical) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistphysical) · [Français](FR-UO-Topic-character-Part-3#uo-resistphysical) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistphysical) · [Español](ES-UO-Topic-character-Part-3#uo-resistphysical) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistphysical) · [日本語](JA-UO-Topic-character-Part-3#uo-resistphysical) · [한국어](KO-UO-Topic-character-Part-3#uo-resistphysical)

<a name="uo-resistphysical-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ResistPhysical();
```

Liest das Widerstandsfeld des aktuellen Charakters: physische Rüstung/Widerstand.

<a name="uo-resistphysical-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-resistphysical-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="uo-resistphysical-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.PhysicalResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- PhysicalResistance – Server-Rüstungs-/Statusfeld: Der klassische Server kann die Rüstungsbewertung übertragen, und Regeln mit Widerständen können physischen Widerstand übertragen. API konvertiert nicht von einem zum anderen und berechnet nicht den Prozentsatz der Schadensreduzierung. Armor und physische Aliase lesen dasselbe Feld.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- RegisterCharacterGetterAliases fügt fehlende Funktionen ohne Argumente und Inline-Namen für das Feld hinzu. Vorhandene Kompatibilitätszweige lesen dasselbe Bridge-Feld. Die Groß-/Kleinschreibung des Namens ist nicht wichtig; Intrinsic ohne Klammern wird erneut gelesen, wenn es nicht durch eine Variable überschrieben wird.

<a name="uo-resistphysical-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-resistphysical-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ResistPhysical();
UO.Print("ResistPhysical: " + Convert.ToString(result));
```

<a name="uo-resistphysical-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.ResistPhysical();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-resistphysical-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistPhysical();
    await Delay(500);
    var after = UO.ResistPhysical();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistphysical-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
#### 3. Vollständige Funktion zum Testen des minimalen Widerstands – Skriptklasse

**Parameter und Ablauf:**

- Minimum=50 ist ein Beispiel für eine Anforderung, kein Client-Limit. ResistanceAtLeast lehnt den fehlenden Player ab, liest einen Wert und gibt bool zurück: true oder false, wenn Wert >= Minimum. Der Widerstand selbst beträgt nicht bool. Die Funktion wird unten vollständig deklariert.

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

        var value = UO.ResistPhysical();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
