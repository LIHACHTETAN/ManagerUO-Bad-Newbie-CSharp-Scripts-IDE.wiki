[Українська](UO-Topic-sound-visual-environment) · [Русский](RU-UO-Topic-sound-visual-environment) · [English](EN-UO-Topic-sound-visual-environment) · [Deutsch](DE-UO-Topic-sound-visual-environment) · [Français](FR-UO-Topic-sound-visual-environment) · [Italiano](IT-UO-Topic-sound-visual-environment) · [Español](ES-UO-Topic-sound-visual-environment) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment) · [日本語](JA-UO-Topic-sound-visual-environment) · [한국어](KO-UO-Topic-sound-visual-environment)

# Sound & visuelle Umgebung

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Geräusche, Beleuchtung, Jahreszeit und Kundenwettereffekte.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Sound | [UO.Sound](DE-UO-Topic-sound-visual-environment#uo-sound) |
| PlayWav | [UO.PlayWav](DE-UO-Topic-sound-visual-environment#uo-playwav) |
| Light | [UO.Light](DE-UO-Topic-sound-visual-environment#uo-light) |
| Season | [UO.SetSeason](DE-UO-Topic-sound-visual-environment#uo-setseason) |
| Weather Filter | [UO.FilterWeather](DE-UO-Topic-sound-visual-environment#uo-filterweather) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Umfeld

[UO.Sound](DE-UO-Topic-sound-visual-environment#uo-sound) · [UO.PlayWav](DE-UO-Topic-sound-visual-environment#uo-playwav) · [UO.Alarm](DE-UO-Topic-sound-visual-environment#uo-alarm) · [UO.Light](DE-UO-Topic-sound-visual-environment#uo-light) · [UO.SetSeason](DE-UO-Topic-sound-visual-environment#uo-setseason) · [UO.FilterWeather](DE-UO-Topic-sound-visual-environment#uo-filterweather) · [UO.TicksAnim](DE-UO-Topic-sound-visual-environment#uo-ticksanim)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.PlayWav

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-sound-visual-environment#uo-playwav)

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

### UO.Light

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-sound-visual-environment#uo-light)

```csharp
UO.Light();
```

## Vollständige Befehlsreferenz

---

<a name="uo-alarm"></a>
## UO.Alarm

[Українська](UO-Topic-sound-visual-environment#uo-alarm) · [Русский](RU-UO-Topic-sound-visual-environment#uo-alarm) · [English](EN-UO-Topic-sound-visual-environment#uo-alarm) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-alarm) · [Français](FR-UO-Topic-sound-visual-environment#uo-alarm) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-alarm) · [Español](ES-UO-Topic-sound-visual-environment#uo-alarm) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-alarm) · [日本語](JA-UO-Topic-sound-visual-environment#uo-alarm) · [한국어](KO-UO-Topic-sound-visual-environment#uo-alarm)

<a name="uo-alarm-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Alarm();
```

Gibt das Wort Alarm im lokalen ClassicUO-Syslog aus. Wird als Hinweis zum Eintreten einer Bedingung im Skript verwendet.

<a name="uo-alarm-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-alarm-rückgabewert"></a>
### Rückgabewert

void – kein Wert. In einer separaten Zeile ausführen. Dies ist kein bool oder eine Bestätigung, dass der Benutzer die Nachricht gesehen hat.

<a name="uo-alarm-verhalten"></a>
### Verhalten

- Es wird nur die Form UO.Alarm() ohne Parameter registriert. Für Ihren eigenen Text verwenden Sie UO.Print(text).
- Der Befehl spielt keinen Ton ab, blinkt kein Symbol und aktiviert kein Fenster. Die Nachricht bleibt lokal: Sie wird nicht an den Spielchat gesendet.

<a name="uo-alarm-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-alarm-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Alarm");
UO.Alarm();
```

<a name="uo-alarm-1-markieren-sie-das-tagebuch--direktes-drehbuch"></a>
#### 1. Markieren Sie das Tagebuch – direktes Drehbuch

**Parameter und Ablauf:**

- Es gibt keine Parameter; Das Wort Alarm erscheint im Systemprotokoll.

```csharp
UO.Alarm();
```

<a name="uo-alarm-2-warnen-wenn-die-gesundheit-niedrig-ist--skriptfunktion"></a>
#### 2. Warnen, wenn die Gesundheit niedrig ist – Skriptfunktion

**Parameter und Ablauf:**

- Alarm hat keine Textoption. Life gibt die Zahl HP zurück; Print fügt eine klare Beschreibung des Grundes hinzu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Life() < 30))
    {
        UO.Alarm();
        UO.Print("Health is below 30");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-alarm-3-suchergebnis-markieren--skriptklasse"></a>
#### 3. Suchergebnis markieren – Skriptklasse

**Parameter und Ablauf:**

- 0x0EED – Goldtyp, -1 – jede Farbe, backpack – Rucksack. Alarm wird nur aufgerufen, wenn serial gefunden wird; Setzen Sie einen solchen Anruf nicht ohne Verzögerung in eine Schleife.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            UO.Alarm();
            UO.Print("Gold stack found: " + Convert.ToString(item));
        }
        else
        {
            UO.Print("No gold stack in the loaded backpack");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-filterweather"></a>
## UO.FilterWeather

[Українська](UO-Topic-sound-visual-environment#uo-filterweather) · [Русский](RU-UO-Topic-sound-visual-environment#uo-filterweather) · [English](EN-UO-Topic-sound-visual-environment#uo-filterweather) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-filterweather) · [Français](FR-UO-Topic-sound-visual-environment#uo-filterweather) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-filterweather) · [Español](ES-UO-Topic-sound-visual-environment#uo-filterweather) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-filterweather) · [日本語](JA-UO-Topic-sound-visual-environment#uo-filterweather) · [한국어](KO-UO-Topic-sound-visual-environment#uo-filterweather)

<a name="uo-filterweather-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? arg0);
```

Aktiviert oder deaktiviert den Client-Wetterfilter.

<a name="uo-filterweather-parameter"></a>
### Parameter

- `enabled` – Optionaler Wert: ohne Argument ist der Filter aktiviert; 0 schaltet sich aus, int ungleich Null schaltet ein.

<a name="uo-filterweather-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-filterweather-verhalten"></a>
### Verhalten

- Schreibt das normalisierte Flag in den Laufzeitstatus und übergibt es an den Manager. Der Filter beeinflusst die Verarbeitung des Clients; Serverereignisse und andere Protokolleinstellungen bleiben getrennt.

<a name="uo-filterweather-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-filterweather-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.FilterWeather");
UO.FilterWeather();
```

<a name="uo-filterweather-1-ohne-argument-aktivieren--direktes-skript"></a>
#### 1. Ohne Argument aktivieren – direktes Skript

**Parameter und Ablauf:**

- Eine Anzahl von Argumenten von Null bedeutet „Einschließen“, nicht „Lesen“.

```csharp
UO.FilterWeather();
```

<a name="uo-filterweather-2-ausschalten--skriptfunktion"></a>
#### 2. Ausschalten – Skriptfunktion

**Parameter und Ablauf:**

- Ein explizites 0 schaltet den Client-Filter aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FilterWeather(0);
    return null;
}
```

<a name="uo-filterweather-3-einschalten-und-dann-ausschalten--skriptklasse"></a>
#### 3. Einschalten und dann ausschalten – Skriptklasse

**Parameter und Ablauf:**

- Der Filter schaltet sich ein und kehrt deutlich in den Aus-Zustand zurück.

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
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```

---

<a name="uo-light"></a>
## UO.Light

[Українська](UO-Topic-sound-visual-environment#uo-light) · [Русский](RU-UO-Topic-sound-visual-environment#uo-light) · [English](EN-UO-Topic-sound-visual-environment#uo-light) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-light) · [Français](FR-UO-Topic-sound-visual-environment#uo-light) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-light) · [Español](ES-UO-Topic-sound-visual-environment#uo-light) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-light) · [日本語](JA-UO-Topic-sound-visual-environment#uo-light) · [한국어](KO-UO-Topic-sound-visual-environment#uo-light)

<a name="uo-light-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Light();
void UO.Light(object? arg0);
```

Legt lokal die Gesamtbeleuchtung des Clients fest.

<a name="uo-light-parameter"></a>
### Parameter

- `value` – Optionale Ganzzahl: 0..30, begrenzt auf diesen Bereich. Die Form ohne Argumente verwendet 0; Dies ist ein Schreibvorgang, kein Lesevorgang.

<a name="uo-light-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-light-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias übergibt Arg(0), wobei das fehlende Argument 0 ist. SetLight weist Light.Overall und Light.RealOverall den begrenzten Wert von byte zu.
- Ändert die Beleuchtung anderer Spieler nicht und fordert sie nicht vom Server an. Das folgende Beleuchtungsserverpaket kann den Wert ersetzen.

<a name="uo-light-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-light-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Light");
UO.Light();
```

<a name="uo-light-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Legt lokal die Gesamtbeleuchtung des Clients fest.

```csharp
UO.Light();
```

<a name="uo-light-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias übergibt Arg(0), wobei das fehlende Argument 0 ist. SetLight weist Light.Overall und Light.RealOverall den begrenzten Wert von byte zu.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Light(15);
    return null;
}
```

<a name="uo-light-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ändert die Beleuchtung anderer Spieler nicht und fordert sie nicht vom Server an. Das folgende Beleuchtungsserverpaket kann den Wert ersetzen.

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
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```

---

<a name="uo-playwav"></a>
## UO.PlayWav

[Українська](UO-Topic-sound-visual-environment#uo-playwav) · [Русский](RU-UO-Topic-sound-visual-environment#uo-playwav) · [English](EN-UO-Topic-sound-visual-environment#uo-playwav) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-playwav) · [Français](FR-UO-Topic-sound-visual-environment#uo-playwav) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-playwav) · [Español](ES-UO-Topic-sound-visual-environment#uo-playwav) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-playwav) · [日本語](JA-UO-Topic-sound-visual-environment#uo-playwav) · [한국어](KO-UO-Topic-sound-visual-environment#uo-playwav)

<a name="uo-playwav-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.PlayWav(object? arg0);
```

Spielt eine lokale Audiodatei ab.

<a name="uo-playwav-parameter"></a>
### Parameter

- `file` – Pfad zur Audiodatei. Der absolute Pfad bleibt erhalten, der relative Pfad wird aus CUOEnviroment.ExecutablePath aufgelöst. Die Erweiterung selbst wird nicht überprüft: Die Datei lautet SoundEffect.FromStream.
- `FileName` – Pfad zur Audiodatei. Der absolute Pfad bleibt erhalten, der relative Pfad wird aus CUOEnviroment.ExecutablePath aufgelöst. Die Erweiterung selbst wird nicht überprüft: Die Datei lautet SoundEffect.FromStream.

<a name="uo-playwav-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – sound.Play() akzeptiert, 0 – keine Datei, Wiedergabe fehlgeschlagen oder Fehler abgefangen. Dies ist nicht das Ende der Wiedergabe.

<a name="uo-playwav-verhalten"></a>
### Verhalten

- Bridge öffnet die Datei zum Lesen, dekodiert SoundEffect.FromStream, speichert empfangene Sounds in einer begrenzten _sounds-Liste und löscht/entsorgt alte, wenn das Limit erreicht ist.
- Wenn eine Datei/ein Fehler nicht existiert, wird eine Meldung angezeigt, das Ergebnis ist 0. Der Befehl wartet nicht auf das Ende des Tons und überträgt die Datei nicht auf den Server.

<a name="uo-playwav-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-playwav-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PlayWav("alert.wav");
UO.Print("PlayWav: " + Convert.ToString(result));
```

<a name="uo-playwav-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Spielt eine lokale Audiodatei ab.

```csharp
UO.Print(UO.PlayWav("alert.wav"));
```

<a name="uo-playwav-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge öffnet die Datei zum Lesen, dekodiert SoundEffect.FromStream, speichert empfangene Sounds in einer begrenzten _sounds-Liste und löscht/entsorgt alte, wenn das Limit erreicht ist.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PlayWav("C:\\UO Sounds\\alert.wav"));
    return null;
}
```

<a name="uo-playwav-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Wenn eine Datei/ein Fehler nicht existiert, wird eine Meldung angezeigt, das Ergebnis ist 0. Der Befehl wartet nicht auf das Ende des Tons und überträgt die Datei nicht auf den Server.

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
        var accepted = UO.PlayWav("alert.wav");
        if (Truth(accepted == 0))
        {
            UO.Print("Audio file could not be played");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setseason"></a>
## UO.SetSeason

[Українська](UO-Topic-sound-visual-environment#uo-setseason) · [Русский](RU-UO-Topic-sound-visual-environment#uo-setseason) · [English](EN-UO-Topic-sound-visual-environment#uo-setseason) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-setseason) · [Français](FR-UO-Topic-sound-visual-environment#uo-setseason) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-setseason) · [Español](ES-UO-Topic-sound-visual-environment#uo-setseason) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-setseason) · [日本語](JA-UO-Topic-sound-visual-environment#uo-setseason) · [한국어](KO-UO-Topic-sound-visual-environment#uo-setseason)

<a name="uo-setseason-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetSeason(object? arg0);
```

Ändert lokal die angezeigte Jahreszeit.

<a name="uo-setseason-parameter"></a>
### Parameter

- `season` — int: 0..4; Werte unter 0/über 4 sind auf die nächstgelegene Grenze begrenzt. Die Nummer entspricht der Enumeration Season des Clients.

<a name="uo-setseason-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-setseason-verhalten"></a>
### Verhalten

- Bridge.SetSeason ruft _world.ChangeSeason((Season)clamp(season,0,4), -1) auf. Dies ist eine Darstellung der Welt des Clients und keine Aufforderung, die Serversaison zu ändern.
- Serverdaten können die Saison später noch einmal ändern. Der Befehl ändert nicht die Karte, das Serverwetter oder das Kalenderdatum.

<a name="uo-setseason-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-setseason-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetSeason");
UO.SetSeason(0);
```

<a name="uo-setseason-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ändert lokal die angezeigte Jahreszeit.

```csharp
UO.SetSeason(0);
```

<a name="uo-setseason-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.SetSeason ruft _world.ChangeSeason((Season)clamp(season,0,4), -1) auf. Dies ist eine Darstellung der Welt des Clients und keine Aufforderung, die Serversaison zu ändern.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSeason(4);
    return null;
}
```

<a name="uo-setseason-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Serverdaten können die Saison später noch einmal ändern. Der Befehl ändert nicht die Karte, das Serverwetter oder das Kalenderdatum.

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
        UO.SetSeason(99);
        UO.Print("Season clamped to 4");
        return null;
    }
}
```

---

<a name="uo-sound"></a>
## UO.Sound

[Українська](UO-Topic-sound-visual-environment#uo-sound) · [Русский](RU-UO-Topic-sound-visual-environment#uo-sound) · [English](EN-UO-Topic-sound-visual-environment#uo-sound) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-sound) · [Français](FR-UO-Topic-sound-visual-environment#uo-sound) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-sound) · [Español](ES-UO-Topic-sound-visual-environment#uo-sound) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-sound) · [日本語](JA-UO-Topic-sound-visual-environment#uo-sound) · [한국어](KO-UO-Topic-sound-visual-environment#uo-sound)

<a name="uo-sound-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Sound(object? arg0);
```

Spielt Ton auf ID von Client-Ressourcen ab.

<a name="uo-sound-parameter"></a>
### Parameter

- `soundId` - int ID Ressourcensound UO; nicht der Weg zu WAV und nicht die Dauer.

<a name="uo-sound-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-sound-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias ruft Bridge.PlaySound auf, wobei RequireGameView("PlaySound").Audio.PlaySound(Sound) im Spielthread ausgeführt wird.
- Erfordert ein geöffnetes Grafikfenster mit Audio. Ein fehlender Fehler GUI kann den Anruf beenden; Dieser void-Befehl gibt kein Wiedergabeergebnis zurück. Für eine lokale Datei verwenden Sie PlayWav.

<a name="uo-sound-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-sound-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Sound");
UO.Sound(0x0040);
```

<a name="uo-sound-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Spielt Ton auf ID von Client-Ressourcen ab.

```csharp
UO.Sound(0x0040);
```

<a name="uo-sound-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias ruft Bridge.PlaySound auf, wobei RequireGameView("PlaySound").Audio.PlaySound(Sound) im Spielthread ausgeführt wird.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var soundId = 0x0040;
    UO.Sound(soundId);
    return null;
}
```

<a name="uo-sound-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Erfordert ein geöffnetes Grafikfenster mit Audio. Ein fehlender Fehler GUI kann den Anruf beenden; Dieser Unit-Befehl gibt kein Wiedergabeergebnis zurück. Für eine lokale Datei verwenden Sie PlayWav.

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
        UO.Sound(0x0040);
        UO.Wait(250);
        UO.Print("Sound request made");
        return null;
    }
}
```

---

<a name="uo-ticksanim"></a>
## UO.TicksAnim

[Українська](UO-Topic-sound-visual-environment#uo-ticksanim) · [Русский](RU-UO-Topic-sound-visual-environment#uo-ticksanim) · [English](EN-UO-Topic-sound-visual-environment#uo-ticksanim) · [Deutsch](DE-UO-Topic-sound-visual-environment#uo-ticksanim) · [Français](FR-UO-Topic-sound-visual-environment#uo-ticksanim) · [Italiano](IT-UO-Topic-sound-visual-environment#uo-ticksanim) · [Español](ES-UO-Topic-sound-visual-environment#uo-ticksanim) · [繁體中文](ZH-TW-UO-Topic-sound-visual-environment#uo-ticksanim) · [日本語](JA-UO-Topic-sound-visual-environment#uo-ticksanim) · [한국어](KO-UO-Topic-sound-visual-environment#uo-ticksanim)

<a name="uo-ticksanim-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.TicksAnim();
```

Liest die gespeicherte Marke TicksAnim.

<a name="uo-ticksanim-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-ticksanim-rückgabewert"></a>
### Rückgabewert

int – markieren Sie UO.Timer in Zehntelsekunden ab Beginn der Laufzeit. 0 – die Marke wurde noch nicht gesetzt oder das Ereignis ist in der ersten Zehntelsekunde eingetreten; es handelt sich nicht um Millisekunden oder Kalenderzeit.

<a name="uo-ticksanim-verhalten"></a>
### Verhalten

- Gibt das Feld ticksAnim zurück. Es wird durch Morph oder ein Move-Ergebnis ungleich Null aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.
- UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Markierungen zwischen verschiedenen Laufzeiten werden nicht verglichen.

<a name="uo-ticksanim-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-ticksanim-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.TicksAnim();
UO.Print("TicksAnim: " + Convert.ToString(result));
```

<a name="uo-ticksanim-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest die gespeicherte Marke TicksAnim.

```csharp
var stamp = UO.TicksAnim();
UO.Print(stamp);
```

<a name="uo-ticksanim-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Gibt das Feld ticksAnim zurück. Es wird durch Morph oder ein Move-Ergebnis ungleich Null aktualisiert; Es handelt sich nicht um eine automatische Überwachung aller manuellen/Serveraktivitäten. Der Befehl selbst ändert die Markierung nicht.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var stamp = UO.TicksAnim();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

<a name="uo-ticksanim-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- UO.Timer() – die Marke berechnet das Alter in Zehntelsekunden. Markierungen zwischen verschiedenen Laufzeiten werden nicht verglichen.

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
        var before = UO.TicksAnim();
        UO.Wait(250);
        var after = UO.TicksAnim();
        UO.Print(before = after);
        return null;
    }
}
```
