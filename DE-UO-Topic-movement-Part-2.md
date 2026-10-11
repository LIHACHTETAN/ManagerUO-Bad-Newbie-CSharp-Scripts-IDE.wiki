[Українська](UO-Topic-movement-Part-2) · [Русский](RU-UO-Topic-movement-Part-2) · [English](EN-UO-Topic-movement-Part-2) · [Deutsch](DE-UO-Topic-movement-Part-2) · [Français](FR-UO-Topic-movement-Part-2) · [Italiano](IT-UO-Topic-movement-Part-2) · [Español](ES-UO-Topic-movement-Part-2) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2) · [日本語](JA-UO-Topic-movement-Part-2) · [한국어](KO-UO-Topic-movement-Part-2)

# Bewegung — 2

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## Referenzteile

[1](DE-UO-Topic-movement) · [2](DE-UO-Topic-movement-Part-2)

## Vollständige Befehlsreferenz

---

<a name="uo-setrunmounttimer"></a>
## UO.SetRunMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrunmounttimer)

<a name="uo-setrunmounttimer-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetRunMountTimer(object? arg0);
```

Legt das Schrittintervall für das Laufen zu Pferd fest. Verwenden Sie diese Funktion, um absichtlich zu verlangsamen oder zur Standardgeschwindigkeit zurückzukehren. Mit diesem Befehl können Sie Bewegungen nicht über das Standardtempo hinaus beschleunigen.

<a name="uo-setrunmounttimer-parameter"></a>
### Parameter

- `Value` – Erforderliche Ganzzahl in Millisekunden. Bereich 100..2000; Kleinere Werte, einschließlich 0 und negative, steigen auf 100, größere Werte sinken auf 2000.

<a name="uo-setrunmounttimer-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie auf einer separaten Leitung an. Um den angewendeten Abstand abzulesen, verwenden Sie UO.GetRunMountTimer(). Dies ist keine Bestätigung des Schritts durch den Server.

<a name="uo-setrunmounttimer-verhalten"></a>
### Verhalten

- Die Einstellung gilt für den Fahrmodus. Der standardmäßige und minimal zulässige Wert beträgt 100 ms; die Obergrenze liegt bei 2000 ms. Die anderen drei Modi haben separate Einstellungen.
- Dies ist das lokale Bewegungsintervall des Charakters, nicht Ping, FPS, Pathfinding-Timeout oder gemessene Serverschrittdauer. Eine Erhöhung der Zahl verlangsamt die Bewegung; Eine Verringerung unter das Standardintervall führt nicht zu einer Beschleunigung des Paketversands.
- Das Team selbst setzt sich nicht in Bewegung, besteigt nicht das Reittier und ändert den Geh-/Laufmodus nicht. Der Modus wird während der Fahrt ausgewählt; Der vom Server vorgegebene Geschwindigkeitsmodus und Flug werden vom Client ebenfalls berücksichtigt.
- Die Einstellung ist allgemein für die Bewegung dieses Clients: Sie kann durch manuelle Steuerung, Kartenroute und andere Skripte verwendet werden. Wenn Sie ihn vorübergehend ändern, behalten Sie den vorherigen Wert bei und stellen ihn nach dem Vorgang wieder her. Ändern Sie nicht gleichzeitig einen Modus aus mehreren Verfahren.
- Wende- und Abweichungsschritte unterscheiden sich von normalen Bewegungen. Serverbestätigungen, Kommunikationsverzögerungen und Hindernisse können die tatsächliche Zeit verlängern. Der Client sendet keine Reihe beschleunigter Schritte, um fehlende Frames nachzuholen.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-setrunmounttimer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-setrunmounttimer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetRunMountTimer");
UO.SetRunMountTimer(100);
```

<a name="uo-setrunmounttimer-1-standardtempo-wiederherstellen--direktes-skript"></a>
#### 1. Standardtempo wiederherstellen – direktes Skript

**Parameter und Ablauf:**

- Wert=100 – Millisekunden. Der Aufruf richtet die Folgebewegung ein, startet jedoch keine Route.

```csharp
UO.SetRunMountTimer(100);
```

<a name="uo-setrunmounttimer-2-eine-bewegungsanforderung-vorübergehend-verlangsamen--skriptfunktion"></a>
#### 2. Eine Bewegungsanforderung vorübergehend verlangsamen – Skriptfunktion

**Parameter und Ablauf:**

- Value=200 fügt 100 ms zum Standardintervall hinzu. Die Änderung gilt nur für Ausritte. Wählen Sie beispielsweise eine freie Richtung aus.
- UO.Step erhält Direction=2 und Running=true. Der Code 7 kann nur Abbiegen bedeuten; andere Codes sind nicht true/false. `finally` stellt die vorherige Einstellung bei normalem Herunterfahren oder Fehlerbehandlung wieder her.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.GetRunMountTimer();
    try
    {
        UO.SetRunMountTimer(200);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setrunmounttimer-3-überprüfen-sie-den-schutz-vor-zu-niedrigem-wert--skriptklasse"></a>
#### 3. Überprüfen Sie den Schutz vor zu niedrigem Wert – Skriptklasse

**Parameter und Ablauf:**

- Nachdem der angewendete Wert=1 gleich 100 ist. Das Beispiel verschiebt das Zeichen nicht und stellt den ursprünglichen Abstand wieder her.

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
        var previous = UO.GetRunMountTimer();
        try
        {
            UO.SetRunMountTimer(1);
            var applied = UO.GetRunMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunMountTimer(previous);
        }

        return null;
    }
}
```

---

<a name="uo-setrununmounttimer"></a>
## UO.SetRunUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setrununmounttimer)

<a name="uo-setrununmounttimer-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetRunUnmountTimer(object? arg0);
```

Legt das Gehschrittintervall fest. Verwenden Sie diese Funktion, um absichtlich zu verlangsamen oder zur Standardgeschwindigkeit zurückzukehren. Mit diesem Befehl können Sie Bewegungen nicht über das Standardtempo hinaus beschleunigen.

<a name="uo-setrununmounttimer-parameter"></a>
### Parameter

- `Value` – Erforderliche Ganzzahl in Millisekunden. Bereich 200..2000; Kleinere Werte, einschließlich 0 und negative, steigen auf 200, größere Werte sinken auf 2000.

<a name="uo-setrununmounttimer-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie auf einer separaten Leitung an. Um den angewendeten Abstand abzulesen, verwenden Sie UO.GetRunUnmountTimer(). Dies ist keine Bestätigung des Schritts durch den Server.

<a name="uo-setrununmounttimer-verhalten"></a>
### Verhalten

- Die Einstellung gilt für den Gehmodus. Der standardmäßige und minimal zulässige Wert beträgt 200 ms; die Obergrenze liegt bei 2000 ms. Die anderen drei Modi haben separate Einstellungen.
- Dies ist das lokale Bewegungsintervall des Charakters, nicht Ping, FPS, Pathfinding-Timeout oder gemessene Serverschrittdauer. Eine Erhöhung der Zahl verlangsamt die Bewegung; Eine Verringerung unter das Standardintervall führt nicht zu einer Beschleunigung des Paketversands.
- Das Team selbst setzt sich nicht in Bewegung, besteigt nicht das Reittier und ändert den Geh-/Laufmodus nicht. Der Modus wird während der Fahrt ausgewählt; Der vom Server vorgegebene Geschwindigkeitsmodus und Flug werden vom Client ebenfalls berücksichtigt.
- Die Einstellung ist allgemein für die Bewegung dieses Clients: Sie kann durch manuelle Steuerung, Kartenroute und andere Skripte verwendet werden. Wenn Sie ihn vorübergehend ändern, behalten Sie den vorherigen Wert bei und stellen ihn nach dem Vorgang wieder her. Ändern Sie nicht gleichzeitig einen Modus aus mehreren Verfahren.
- Wende- und Abweichungsschritte unterscheiden sich von normalen Bewegungen. Serverbestätigungen, Kommunikationsverzögerungen und Hindernisse können die tatsächliche Zeit verlängern. Der Client sendet keine Reihe beschleunigter Schritte, um fehlende Frames nachzuholen.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-setrununmounttimer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-setrununmounttimer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetRunUnmountTimer");
UO.SetRunUnmountTimer(200);
```

<a name="uo-setrununmounttimer-1-standardtempo-wiederherstellen--direktes-skript"></a>
#### 1. Standardtempo wiederherstellen – direktes Skript

**Parameter und Ablauf:**

- Wert=200 – Millisekunden. Der Aufruf richtet die Folgebewegung ein, startet jedoch keine Route.

```csharp
UO.SetRunUnmountTimer(200);
```

<a name="uo-setrununmounttimer-2-eine-bewegungsanforderung-vorübergehend-verlangsamen--skriptfunktion"></a>
#### 2. Eine Bewegungsanforderung vorübergehend verlangsamen – Skriptfunktion

**Parameter und Ablauf:**

- Value=300 fügt 100 ms zum Standardintervall hinzu. Die Änderung gilt nur für das Laufen zu Fuß. Wählen Sie beispielsweise eine freie Richtung aus.
- UO.Step erhält Direction=2 und Running=true. Der Code 7 kann nur Abbiegen bedeuten; andere Codes sind nicht true/false. `finally` stellt die vorherige Einstellung bei normalem Herunterfahren oder Fehlerbehandlung wieder her.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.GetRunUnMountTimer();
    try
    {
        UO.SetRunUnmountTimer(300);
        var stepResult = UO.Step(2, true);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetRunUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setrununmounttimer-3-überprüfen-sie-den-schutz-vor-zu-niedrigem-wert--skriptklasse"></a>
#### 3. Überprüfen Sie den Schutz vor zu niedrigem Wert – Skriptklasse

**Parameter und Ablauf:**

- Nachdem der angewendete Wert=1 gleich 200 ist. Das Beispiel verschiebt das Zeichen nicht und stellt den ursprünglichen Abstand wieder her.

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
        var previous = UO.GetRunUnMountTimer();
        try
        {
            UO.SetRunUnmountTimer(1);
            var applied = UO.GetRunUnMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetRunUnmountTimer(previous);
        }

        return null;
    }
}
```

---

<a name="uo-setwalkmounttimer"></a>
## UO.SetWalkMountTimer

[Українська](UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setwalkmounttimer)

<a name="uo-setwalkmounttimer-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetWalkMountTimer(object? arg0);
```

Legt das Schrittintervall für das Gehen zu Pferd fest. Verwenden Sie diese Funktion, um absichtlich zu verlangsamen oder zur Standardgeschwindigkeit zurückzukehren. Mit diesem Befehl können Sie Bewegungen nicht über das Standardtempo hinaus beschleunigen.

<a name="uo-setwalkmounttimer-parameter"></a>
### Parameter

- `Value` – Erforderliche Ganzzahl in Millisekunden. Bereich 200..2000; Kleinere Werte, einschließlich 0 und negative, steigen auf 200, größere Werte sinken auf 2000.

<a name="uo-setwalkmounttimer-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie auf einer separaten Leitung an. Um den angewendeten Abstand abzulesen, verwenden Sie UO.GetWalkMountTimer(). Dies ist keine Bestätigung des Schritts durch den Server.

<a name="uo-setwalkmounttimer-verhalten"></a>
### Verhalten

- Die Einstellung gilt für den Fahrmodus. Der standardmäßige und minimal zulässige Wert beträgt 200 ms; die Obergrenze liegt bei 2000 ms. Die anderen drei Modi haben separate Einstellungen.
- Dies ist das lokale Bewegungsintervall des Charakters, nicht Ping, FPS, Pathfinding-Timeout oder gemessene Serverschrittdauer. Eine Erhöhung der Zahl verlangsamt die Bewegung; Eine Verringerung unter das Standardintervall führt nicht zu einer Beschleunigung des Paketversands.
- Das Team selbst setzt sich nicht in Bewegung, besteigt nicht das Reittier und ändert den Geh-/Laufmodus nicht. Der Modus wird während der Fahrt ausgewählt; Der vom Server vorgegebene Geschwindigkeitsmodus und Flug werden vom Client ebenfalls berücksichtigt.
- Die Einstellung ist allgemein für die Bewegung dieses Clients: Sie kann durch manuelle Steuerung, Kartenroute und andere Skripte verwendet werden. Wenn Sie ihn vorübergehend ändern, behalten Sie den vorherigen Wert bei und stellen ihn nach dem Vorgang wieder her. Ändern Sie nicht gleichzeitig einen Modus aus mehreren Verfahren.
- Wende- und Abweichungsschritte unterscheiden sich von normalen Bewegungen. Serverbestätigungen, Kommunikationsverzögerungen und Hindernisse können die tatsächliche Zeit verlängern. Der Client sendet keine Reihe beschleunigter Schritte, um fehlende Frames nachzuholen.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-setwalkmounttimer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-setwalkmounttimer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetWalkMountTimer");
UO.SetWalkMountTimer(200);
```

<a name="uo-setwalkmounttimer-1-standardtempo-wiederherstellen--direktes-skript"></a>
#### 1. Standardtempo wiederherstellen – direktes Skript

**Parameter und Ablauf:**

- Wert=200 – Millisekunden. Der Aufruf richtet die Folgebewegung ein, startet jedoch keine Route.

```csharp
UO.SetWalkMountTimer(200);
```

<a name="uo-setwalkmounttimer-2-eine-bewegungsanforderung-vorübergehend-verlangsamen--skriptfunktion"></a>
#### 2. Eine Bewegungsanforderung vorübergehend verlangsamen – Skriptfunktion

**Parameter und Ablauf:**

- Value=300 fügt 100 ms zum Standardintervall hinzu. Die Änderung gilt nur für das Reiten. Wählen Sie beispielsweise eine freie Richtung aus.
- UO.Step erhält Direction=2 und Running=false. Der Code 7 kann nur Abbiegen bedeuten; andere Codes sind nicht true/false. `finally` stellt die vorherige Einstellung bei normalem Herunterfahren oder Fehlerbehandlung wieder her.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.GetWalkMountTimer();
    try
    {
        UO.SetWalkMountTimer(300);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkMountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setwalkmounttimer-3-überprüfen-sie-den-schutz-vor-zu-niedrigem-wert--skriptklasse"></a>
#### 3. Überprüfen Sie den Schutz vor zu niedrigem Wert – Skriptklasse

**Parameter und Ablauf:**

- Nachdem der angewendete Wert=1 gleich 200 ist. Das Beispiel verschiebt das Zeichen nicht und stellt den ursprünglichen Abstand wieder her.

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
        var previous = UO.GetWalkMountTimer();
        try
        {
            UO.SetWalkMountTimer(1);
            var applied = UO.GetWalkMountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkMountTimer(previous);
        }

        return null;
    }
}
```

---

<a name="uo-setwalkunmounttimer"></a>
## UO.SetWalkUnmountTimer

[Українська](UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Русский](RU-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [English](EN-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Français](FR-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Italiano](IT-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [Español](ES-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [日本語](JA-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) · [한국어](KO-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

<a name="uo-setwalkunmounttimer-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetWalkUnmountTimer(object? arg0);
```

Legt das Gehschrittintervall fest. Verwenden Sie diese Funktion, um absichtlich zu verlangsamen oder zur Standardgeschwindigkeit zurückzukehren. Mit diesem Befehl können Sie Bewegungen nicht über das Standardtempo hinaus beschleunigen.

<a name="uo-setwalkunmounttimer-parameter"></a>
### Parameter

- `Value` – Erforderliche Ganzzahl in Millisekunden. Bereich 400..2000; Kleinere Werte, einschließlich 0 und negative, steigen auf 400, größere Werte sinken auf 2000.

<a name="uo-setwalkunmounttimer-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie auf einer separaten Leitung an. Um den angewendeten Abstand abzulesen, verwenden Sie UO.GetWalkUnmountTimer(). Dies ist keine Bestätigung des Schritts durch den Server.

<a name="uo-setwalkunmounttimer-verhalten"></a>
### Verhalten

- Die Einstellung gilt für den Gehmodus. Der standardmäßige und minimal zulässige Wert beträgt 400 ms; die Obergrenze liegt bei 2000 ms. Die anderen drei Modi haben separate Einstellungen.
- Dies ist das lokale Bewegungsintervall des Charakters, nicht Ping, FPS, Pathfinding-Timeout oder gemessene Serverschrittdauer. Eine Erhöhung der Zahl verlangsamt die Bewegung; Eine Verringerung unter das Standardintervall führt nicht zu einer Beschleunigung des Paketversands.
- Das Team selbst setzt sich nicht in Bewegung, besteigt nicht das Reittier und ändert den Geh-/Laufmodus nicht. Der Modus wird während der Fahrt ausgewählt; Der vom Server vorgegebene Geschwindigkeitsmodus und Flug werden vom Client ebenfalls berücksichtigt.
- Die Einstellung ist allgemein für die Bewegung dieses Clients: Sie kann durch manuelle Steuerung, Kartenroute und andere Skripte verwendet werden. Wenn Sie ihn vorübergehend ändern, behalten Sie den vorherigen Wert bei und stellen ihn nach dem Vorgang wieder her. Ändern Sie nicht gleichzeitig einen Modus aus mehreren Verfahren.
- Wende- und Abweichungsschritte unterscheiden sich von normalen Bewegungen. Serverbestätigungen, Kommunikationsverzögerungen und Hindernisse können die tatsächliche Zeit verlängern. Der Client sendet keine Reihe beschleunigter Schritte, um fehlende Frames nachzuholen.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-setwalkunmounttimer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-setwalkunmounttimer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetWalkUnmountTimer");
UO.SetWalkUnmountTimer(400);
```

<a name="uo-setwalkunmounttimer-1-standardtempo-wiederherstellen--direktes-skript"></a>
#### 1. Standardtempo wiederherstellen – direktes Skript

**Parameter und Ablauf:**

- Wert=400 – Millisekunden. Der Aufruf richtet die Folgebewegung ein, startet jedoch keine Route.

```csharp
UO.SetWalkUnmountTimer(400);
```

<a name="uo-setwalkunmounttimer-2-eine-bewegungsanforderung-vorübergehend-verlangsamen--skriptfunktion"></a>
#### 2. Eine Bewegungsanforderung vorübergehend verlangsamen – Skriptfunktion

**Parameter und Ablauf:**

- Value=500 fügt 100 ms zum Standardintervall hinzu. Die Änderung gilt nur für das Gehen. Wählen Sie beispielsweise eine freie Richtung aus.
- UO.Step erhält Direction=2 und Running=false. Der Code 7 kann nur Abbiegen bedeuten; andere Codes sind nicht true/false. `finally` stellt die vorherige Einstellung bei normalem Herunterfahren oder Fehlerbehandlung wieder her.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.GetWalkUnmountTimer();
    try
    {
        UO.SetWalkUnmountTimer(500);
        var stepResult = UO.Step(2, false);
        if (Truth(stepResult != 7))
        {
            UO.Print("Step was not confirmed: " + Convert.ToString(stepResult));
        }
    }
    finally
    {
        UO.SetWalkUnmountTimer(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setwalkunmounttimer-3-überprüfen-sie-den-schutz-vor-zu-niedrigem-wert--skriptklasse"></a>
#### 3. Überprüfen Sie den Schutz vor zu niedrigem Wert – Skriptklasse

**Parameter und Ablauf:**

- Nachdem der angewendete Wert=1 gleich 400 ist. Das Beispiel verschiebt das Zeichen nicht und stellt den ursprünglichen Abstand wieder her.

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
        var previous = UO.GetWalkUnmountTimer();
        try
        {
            UO.SetWalkUnmountTimer(1);
            var applied = UO.GetWalkUnmountTimer();
            UO.Print("Applied delay, ms: " + Convert.ToString(applied));
        }
        finally
        {
            UO.SetWalkUnmountTimer(previous);
        }

        return null;
    }
}
```

---

<a name="uo-step"></a>
## UO.Step

[Українська](UO-Topic-movement-Part-2#uo-step) · [Русский](RU-UO-Topic-movement-Part-2#uo-step) · [English](EN-UO-Topic-movement-Part-2#uo-step) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-step) · [Français](FR-UO-Topic-movement-Part-2#uo-step) · [Italiano](IT-UO-Topic-movement-Part-2#uo-step) · [Español](ES-UO-Topic-movement-Part-2#uo-step) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-step) · [日本語](JA-UO-Topic-movement-Part-2#uo-step) · [한국어](KO-UO-Topic-movement-Part-2#uo-step)

<a name="uo-step-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.Step(object? arg0, object? arg1);
```

Fordert einen einzelnen Schritt/eine einzelne Drehung an und wartet, wenn ein Schritt gesendet wurde, auf die Serverbestätigung.

<a name="uo-step-parameter"></a>
### Parameter

- `Direction` – Richtung 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Die Implementierung wendet ein bitweises &7; Verwenden Sie zur Verdeutlichung 0..7.
- `Running` – true/1 – Anforderung ausführen, false/0 – Schritt. Es bestehen weiterhin Verzögerungen bei der Serverbewegung. Es ist kein Geschwindigkeitsmultiplikator.

<a name="uo-step-rückgabewert"></a>
### Rückgabewert

int: 7 — der Schritt wird bestätigt oder es wird nur eine Drehung ausgeführt; 5 – der Server hat den Schritt abgelehnt; 4 – Zeitüberschreitung bei der Bestätigung (bis zu 10000 ms); 3 – Schritt vom Kunden blockiert; 2 – Warteschlange ist voll; 0 – allgemeiner Ausfall, Abschaltung oder unzureichende Ausdauer. Es ist nicht true/false: Beispielsweise bedeutet der Code ungleich Null 5 einen Fehler.

<a name="uo-step-verhalten"></a>
### Verhalten

- Ein Team kann den Charakter zuerst rotieren; Dies bedeutet nicht unbedingt, dass man auf das nächste Feld wechselt.
- moveCheckStamina, moveExitOnDisconnect und moveOpenDoor werden berücksichtigt. Serververbot und lokales Verbot sind unterschiedlich.
- Wiederholen Sie den Befehl nicht in einer Schleife, ohne das Ergebnis zu analysieren und UO.Wait: Die Bewegungswarteschlange und die Servergeschwindigkeit sind begrenzt.
- QueueStep im Spielstream überprüft den Spieler, die Verbindung, die Richtung, die Warteschlange, das Tempo und den lokalen Verkehr. Vor Player.Walk zeichnet jeder Aufruf separat die Bestätigungs-/Verweigerungsgenerationen seiner Sequenz und Walker auf; gibt dann das Ergebnis zusammen mit diesem Schnappschuss zurück. Step und ausstehendes StepControlled prüfen nur dieses gespeicherte Paar, nicht die gemeinsamen Felder der nächsten Anfrage; Der Ersatzspieler/Walker beendet das Warten mit einer generellen Ablehnung. Die Bestätigung eines anderen regulären Befehls bestätigt diesen Schritt nicht. Drehung ohne Bewegung bleibt ein gesonderter Fall.

<a name="uo-step-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-step-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.Step(2, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-step-1-step-east--direktes-skript"></a>
#### 1. Step East – Direktes Skript

**Parameter und Ablauf:**

- Direction=2 – E, Laufen=false – Schritt.
- Der genaue Code 7 wird überprüft; Um die Bewegung zu bestätigen, vergleichen Sie X/Y vorher und nachher.

```csharp
var result = UO.Step(2, false);
if (Truth(result == 7))
{
    UO.Print("Step accepted or turn completed");
}
else
{
    UO.Print("Movement status: " + Convert.ToString(result));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-step-2-unterscheidung-zwischen-rotation-und-übersetzung--skriptfunktion"></a>
#### 2. Unterscheidung zwischen Rotation und Übersetzung – Skriptfunktion

**Parameter und Ablauf:**

- Direction=0 - N. Koordinaten werden vor und nach dem Anruf gelesen.
- Bei Drehung oder Ausfall ist eine unveränderte Position möglich, daher ist das Ergebnis separat erforderlich.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var result = UO.Step(0, false);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Position unchanged; status=" + Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-step-3-serverfehler-beim-ausführen-behandeln--skriptklasse"></a>
#### 3. Serverfehler beim Ausführen behandeln – Skriptklasse

**Parameter und Ablauf:**

- Direction=4 — S, Running=true.
- Code 5 – Serverfehler. UO.Wait=250 ms gibt eine Pause für das Skript an und garantiert nicht, dass der nächste Versuch erfolgreich ist.

<a name="uo-step-standardfahrgeschwindigkeit"></a>
### Standardfahrgeschwindigkeit

Mindestschrittintervall: Gehen – Gehen 400 ms, Laufen 200 ms; Reiten - Gehen 200 ms, Laufen 100 ms.

Hierbei handelt es sich um Standard-Client-Limits und nicht um automatisch definierte Einstellungen für Ihren Shard. Servergeschwindigkeit und Flugmodi werden separat gezählt. Skript-Timer können die Bewegung verlangsamen, verringern diese Grenzwerte jedoch nicht.

Schritte, Routen, Follow, Maus-/Tastensteuerung und Karte nutzen die gemeinsame Warteschlange des Charakters. Durch das Ersetzen der Route, das Abbiegen oder das Anpassen der Position durch den Server wird die verbleibende Pause nach der Schrittanforderung nicht aufgehoben. Nach der Verzögerung gibt es keinen schnellen Burst, um die verlorenen Frames auszugleichen. Das Warten auf eine Bestätigung, Hindernisse und schlechte Kommunikation können die Bewegung verlangsamen.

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
        var result = UO.Step(4, true);
        if (Truth(result == 5))
        {
            UO.Print("Server denied the step");
            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-stepq"></a>
## UO.StepQ

[Українська](UO-Topic-movement-Part-2#uo-stepq) · [Русский](RU-UO-Topic-movement-Part-2#uo-stepq) · [English](EN-UO-Topic-movement-Part-2#uo-stepq) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-stepq) · [Français](FR-UO-Topic-movement-Part-2#uo-stepq) · [Italiano](IT-UO-Topic-movement-Part-2#uo-stepq) · [Español](ES-UO-Topic-movement-Part-2#uo-stepq) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-stepq) · [日本語](JA-UO-Topic-movement-Part-2#uo-stepq) · [한국어](KO-UO-Topic-movement-Part-2#uo-stepq)

<a name="uo-stepq-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.StepQ(object? arg0, object? arg1);
int UO.StepQ(object? arg0, object? arg1, object? arg2);
int UO.StepQ(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.StepQ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Fordert einen Schritt durch die Warteschlange an; Das zusätzliche Formular wartet möglicherweise darauf, dass die Warteschlange frei wird und bestätigt wird.

<a name="uo-stepq-parameter"></a>
### Parameter

- `direction` – Richtung 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Die Implementierung wendet ein bitweises &7; Verwenden Sie zur Verdeutlichung 0..7.
- `run` – true/1 – Anforderung ausführen, false/0 – Schritt. Es bestehen weiterhin Verzögerungen bei der Serverbewegung. Es ist kein Geschwindigkeitsmultiplikator.
- `timeout` – Optionale Warteschlangenwartezeit in ms. 0/negativ wartet nicht auf Freigabe; mit waitForAck=true und Timeout=0 wird eine Bestätigung vor 10000 ms erwartet. Ist der Wert positiv, erhält das Warten auf die Bestätigung einen separaten Zeitraum gleicher Dauer.
- `queue` – Optionales Flag, Standard true. false sendet forcePacket, wenn ein Schritt angefordert wird; setzt Servereinschränkungen nicht außer Kraft und löscht nicht die angesammelte Warteschlange.
- `waitForAck` - false/absent – ​​gibt das Ergebnis der Anweisung sofort zurück. true – Warten Sie für den gesendeten Schritt auf die Bestätigung/Ablehnung.

<a name="uo-stepq-rückgabewert"></a>
### Rückgabewert

int ohne waitForAck: 0..255 — Reihenfolge der gesendeten Anfrage, einschließlich gültigem 0; 256 – nur drehen; -2 – Hindernis beim Kunden; -1 – allgemeiner Fehler/volle Warteschlange/Herunterfahren/Ausdauer. Mit waitForAck=true: 7 – Bestätigung, 5 – Serverausfall, 4 – Timeout; -1/-2/256 behalten die bisherige Bedeutung. Die Zahl 7 im Formular ohne Wartezeit ist eine Sequenz, keine Bestätigung. Überprüfen Sie bestimmte numerische Codes. wenn (Ergebnis) für int in C# ungültig ist.

<a name="uo-stepq-verhalten"></a>
### Verhalten

- Ein Team kann den Charakter zuerst rotieren; Dies bedeutet nicht unbedingt, dass man auf das nächste Feld wechselt.
- moveCheckStamina, moveExitOnDisconnect und moveOpenDoor werden berücksichtigt. Serververbot und lokales Verbot sind unterschiedlich.
- Wiederholen Sie den Befehl nicht in einer Schleife, ohne das Ergebnis zu analysieren und UO.Wait: Die Bewegungswarteschlange und die Servergeschwindigkeit sind begrenzt.
- Ohne zu warten, bestätigt der Befehl die Positionsänderung nicht. LastStepQUsedDoor zeigt einen Versuch an, die Tür zu öffnen, nicht das Ergebnis des Schrittes.
- QueueStep im Spielstream überprüft den Spieler, die Verbindung, die Richtung, die Warteschlange, das Tempo und den lokalen Verkehr. Vor Player.Walk zeichnet jeder Aufruf separat die Bestätigungs-/Verweigerungsgenerationen seiner Sequenz und Walker auf; gibt dann das Ergebnis zusammen mit diesem Schnappschuss zurück. Step und ausstehendes StepControlled prüfen nur dieses gespeicherte Paar, nicht die gemeinsamen Felder der nächsten Anfrage; Der Ersatzspieler/Walker beendet das Warten mit einer generellen Ablehnung. Die Bestätigung eines anderen regulären Befehls bestätigt diesen Schritt nicht. Drehung ohne Bewegung bleibt ein gesonderter Fall.

<a name="uo-stepq-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-stepq-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.StepQ(2, false);
UO.Print("StepQ: " + Convert.ToString(result));
```

<a name="uo-stepq-1-erhalten-sie-die-sequenz-ohne-wartezeit--direktes-skript"></a>
#### 1. Erhalten Sie die Sequenz ohne Wartezeit – direktes Skript

**Parameter und Ablauf:**

- Direction=2 — E, run=false. Zwei Argumente bedeuten normale Einstellung, ohne auf Bestätigung zu warten.
- sequence=0 ist ein gültiger Staging-Erfolg; sequence=256 bedeutet Rotation.

```csharp
var sequence = UO.StepQ(2, false);
if (Truth(sequence >= 0) && Truth(sequence <= 255))
{
    UO.Print("Queued sequence: " + Convert.ToString(sequence));
}
else
{
    UO.Print("Queue status: " + Convert.ToString(sequence));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stepq-2-auf-bestätigung-warten--skriptfunktion"></a>
#### 2. Auf Bestätigung warten – Skriptfunktion

**Parameter und Ablauf:**

- direction=4 — S, run=true, timeout=1500 MS. queue=true waitForAck=true.
- Das Warten auf einen Sitzplatz und die anschließende Bestätigung können bis zu zwei 1500 ms-Intervalle dauern. 256 erfordert eine gesonderte Betrachtung der Rotation.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.StepQ(4, true, 1500, true, true);
    if (Truth(status == 7))
    {
        UO.Print("Server confirmed");
    }
    else
    {
        UO.Print("Step status: " + Convert.ToString(status));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-stepq-3-lokale-wand-separat-verarbeiten--skriptklasse"></a>
#### 3. Lokale Wand separat verarbeiten – Skriptklasse

**Parameter und Ablauf:**

- Direction=6 — W, run=false; timeout=0 wartet nicht in der Schlange; queue=false Anfragen forcePacket, waitForAck=false.
- ForcePacket berechtigt nicht, durch die Wand zu gehen. Berechnen Sie für -2 eine andere Route, anstatt erneut an dieselbe Zelle zu senden.

<a name="uo-stepq-standardfahrgeschwindigkeit"></a>
### Standardfahrgeschwindigkeit

Mindestschrittintervall: Gehen – Gehen 400 ms, Laufen 200 ms; Reiten - Gehen 200 ms, Laufen 100 ms.

Hierbei handelt es sich um Standard-Client-Limits und nicht um automatisch definierte Einstellungen für Ihren Shard. Servergeschwindigkeit und Flugmodi werden separat gezählt. Skript-Timer können die Bewegung verlangsamen, verringern diese Grenzwerte jedoch nicht.

Schritte, Routen, Follow, Maus-/Tastensteuerung und Karte nutzen die gemeinsame Warteschlange des Charakters. Durch das Ersetzen der Route, das Abbiegen oder das Anpassen der Position durch den Server wird die verbleibende Pause nach der Schrittanforderung nicht aufgehoben. Nach der Verzögerung gibt es keinen schnellen Burst, um die verlorenen Frames auszugleichen. Das Warten auf eine Bestätigung, Hindernisse und schlechte Kommunikation können die Bewegung verlangsamen.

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
        var status = UO.StepQ(6, false, 0, false, false);
        if (Truth(status == -2))
        {
            UO.Print("Local obstacle; calculate another route");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-movebetweentwocorners"></a>
## UO.moveBetweenTwoCorners

[Українська](UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Русский](RU-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [English](EN-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Français](FR-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [Español](ES-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [日本語](JA-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [한국어](KO-UO-Topic-movement-Part-2#uo-movebetweentwocorners)

<a name="uo-movebetweentwocorners-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.moveBetweenTwoCorners();
dynamic UO.moveBetweenTwoCorners(object? arg0);
```

Diagonale Auflösung mit zwei blockierten Seitenquadraten.

<a name="uo-movebetweentwocorners-parameter"></a>
### Parameter

- `value` – Optionaler neuer Wert. 0 verbietet, ein Wert ungleich Null wird zu 1. Der Server kann einen solchen Pass unabhängig von der Konfiguration des Clients ablehnen.

<a name="uo-movebetweentwocorners-rückgabewert"></a>
### Rückgabewert

int ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

<a name="uo-movebetweentwocorners-verhalten"></a>
### Verhalten

- Die Einstellung wird im Laufzeitzustand gespeichert und beim Start von den entsprechenden Befehlen verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.
- Für den normalen Abschluss wird die Rückgabe des Originalwerts angezeigt. Nach einem Absturz werden die folgenden Wiederherstellungszeilen nicht ausgeführt.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-movebetweentwocorners-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-movebetweentwocorners-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.moveBetweenTwoCorners();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movebetweentwocorners-1-leseeinstellung--direktskript"></a>
#### 1. Leseeinstellung – Direktskript

**Parameter und Ablauf:**

- Es gibt keine Argumente, der Zustand ändert sich nicht.
- value ist der numerische Wert dieser Einstellung.

```csharp
var value = UO.moveBetweenTwoCorners();
UO.Print(Convert.ToString(value));
```

<a name="uo-movebetweentwocorners-2-expliziten-wert-festlegen--skriptfunktion"></a>
#### 2. Expliziten Wert festlegen – Skriptfunktion

**Parameter und Ablauf:**

- Wert=0. 0 verbietet, ein Wert ungleich Null wird zu 1. Der Server kann einen solchen Pass unabhängig von der Konfiguration des Clients ablehnen.
- Angewendet zeigt den eingesparten Wert an, nicht die erfolgreiche Zielerreichung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveBetweenTwoCorners(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movebetweentwocorners-3-auf-einen-abschnitt-des-skripts-anwenden--skriptklasse"></a>
#### 3. Auf einen Abschnitt des Skripts anwenden – Skriptklasse

**Parameter und Ablauf:**

- previous speichert die Anfangseinstellung; NewMoveXY ist auf 3000 ms begrenzt.
- Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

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
        var previous = UO.moveBetweenTwoCorners();
        UO.moveBetweenTwoCorners(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveBetweenTwoCorners(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-movecheckstamina"></a>
## UO.moveCheckStamina

[Українська](UO-Topic-movement-Part-2#uo-movecheckstamina) · [Русский](RU-UO-Topic-movement-Part-2#uo-movecheckstamina) · [English](EN-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Français](FR-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movecheckstamina) · [Español](ES-UO-Topic-movement-Part-2#uo-movecheckstamina) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movecheckstamina) · [日本語](JA-UO-Topic-movement-Part-2#uo-movecheckstamina) · [한국어](KO-UO-Topic-movement-Part-2#uo-movecheckstamina)

<a name="uo-movecheckstamina-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.moveCheckStamina();
dynamic UO.moveCheckStamina(object? arg0);
```

Mindestausdauer für Bewegungsbefehle.

<a name="uo-movecheckstamina-parameter"></a>
### Parameter

- `value` – Optionaler neuer Wert. Ganzzahl >=0; das Negative wird zu 0. Null schaltet die Schwellenwertprüfung aus.

<a name="uo-movecheckstamina-rückgabewert"></a>
### Rückgabewert

int ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

<a name="uo-movecheckstamina-verhalten"></a>
### Verhalten

- Die Einstellung wird im Laufzeitzustand gespeichert und beim Start von den entsprechenden Befehlen verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.
- Für den normalen Abschluss wird die Rückgabe des Originalwerts angezeigt. Nach einem Absturz werden die folgenden Wiederherstellungszeilen nicht ausgeführt.
- Der Standardwert ist 1. Der Wert 0 deaktiviert diese lokale Prüfung; positiv legt die Mindestausdauer fest. Unterhalb der Schwelle wird der Start abgelehnt oder die Bewegung gestoppt, anstatt auf die Wiederherstellung der Ausdauer zu warten.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-movecheckstamina-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-movecheckstamina-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.moveCheckStamina();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movecheckstamina-1-leseeinstellung--direktskript"></a>
#### 1. Leseeinstellung – Direktskript

**Parameter und Ablauf:**

- Es gibt keine Argumente, der Zustand ändert sich nicht.
- value ist der numerische Wert dieser Einstellung.

```csharp
var value = UO.moveCheckStamina();
UO.Print(Convert.ToString(value));
```

<a name="uo-movecheckstamina-2-expliziten-wert-festlegen--skriptfunktion"></a>
#### 2. Expliziten Wert festlegen – Skriptfunktion

**Parameter und Ablauf:**

- Wert=15. Ganzzahl >=0; das Negative wird zu 0. Null schaltet die Schwellenwertprüfung aus.
- Angewendet zeigt den eingesparten Wert an, nicht die erfolgreiche Zielerreichung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveCheckStamina(15);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movecheckstamina-3-auf-einen-abschnitt-des-skripts-anwenden--skriptklasse"></a>
#### 3. Auf einen Abschnitt des Skripts anwenden – Skriptklasse

**Parameter und Ablauf:**

- previous speichert die Anfangseinstellung; NewMoveXY ist auf 3000 ms begrenzt.
- Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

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
        var previous = UO.moveCheckStamina();
        UO.moveCheckStamina(15);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveCheckStamina(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-moveexitondisconnect"></a>
## UO.moveExitOnDisconnect

[Українська](UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [English](EN-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Français](FR-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [Español](ES-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveexitondisconnect)

<a name="uo-moveexitondisconnect-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.moveExitOnDisconnect();
dynamic UO.moveExitOnDisconnect(object? arg0);
```

Stoppen/verweigern Sie die Bewegung, wenn die Verbindung getrennt wird.

<a name="uo-moveexitondisconnect-parameter"></a>
### Parameter

- `value` – Optionaler neuer Wert. 0 wird ausgeschaltet, ein Wert ungleich Null wird zu 1. Durch die Deaktivierung der Überprüfung wird verhindert, dass Sie sich ohne Verbindung auf dem Server bewegen.

<a name="uo-moveexitondisconnect-rückgabewert"></a>
### Rückgabewert

int ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

<a name="uo-moveexitondisconnect-verhalten"></a>
### Verhalten

- Die Einstellung wird im Laufzeitzustand gespeichert und beim Start von den entsprechenden Befehlen verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.
- Für den normalen Abschluss wird die Rückgabe des Originalwerts angezeigt. Nach einem Absturz werden die folgenden Wiederherstellungszeilen nicht ausgeführt.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-moveexitondisconnect-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-moveexitondisconnect-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.moveExitOnDisconnect();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveexitondisconnect-1-leseeinstellung--direktskript"></a>
#### 1. Leseeinstellung – Direktskript

**Parameter und Ablauf:**

- Es gibt keine Argumente, der Zustand ändert sich nicht.
- value ist der numerische Wert dieser Einstellung.

```csharp
var value = UO.moveExitOnDisconnect();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveexitondisconnect-2-expliziten-wert-festlegen--skriptfunktion"></a>
#### 2. Expliziten Wert festlegen – Skriptfunktion

**Parameter und Ablauf:**

- Wert=1. 0 wird ausgeschaltet, ein Wert ungleich Null wird zu 1. Durch das Deaktivieren der Überprüfung wird verhindert, dass Sie sich ohne Verbindung auf dem Server bewegen.
- Angewendet zeigt den eingesparten Wert an, nicht die erfolgreiche Zielerreichung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveExitOnDisconnect(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveexitondisconnect-3-auf-einen-abschnitt-des-skripts-anwenden--skriptklasse"></a>
#### 3. Auf einen Abschnitt des Skripts anwenden – Skriptklasse

**Parameter und Ablauf:**

- previous speichert die Anfangseinstellung; NewMoveXY ist auf 3000 ms begrenzt.
- Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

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
        var previous = UO.moveExitOnDisconnect();
        UO.moveExitOnDisconnect(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveExitOnDisconnect(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-moveheuristicmult"></a>
## UO.moveHeuristicMult

[Українська](UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [English](EN-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Français](FR-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [Español](ES-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveheuristicmult)

<a name="uo-moveheuristicmult-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.moveHeuristicMult();
dynamic UO.moveHeuristicMult(object? arg0);
```

Heuristischer Pathfinder-Multiplikator in Prozent.

<a name="uo-moveheuristicmult-parameter"></a>
### Parameter

- `value` – Optionaler neuer Wert. Ganzzahl >=0 bleibt erhalten; vor der Suche mindestens 1. Der 100-Wert entspricht der üblichen Schätzung; >100 bevorzugt möglicherweise eine schnellere Suche ohne Mindestkostengarantie. Wenn Optimized=false ist, wird 1 verwendet.

<a name="uo-moveheuristicmult-rückgabewert"></a>
### Rückgabewert

int ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

<a name="uo-moveheuristicmult-verhalten"></a>
### Verhalten

- Die Einstellung wird im Laufzeitzustand gespeichert und beim Start von den entsprechenden Befehlen verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.
- Für den normalen Abschluss wird die Rückgabe des Originalwerts angezeigt. Nach einem Absturz werden die folgenden Wiederherstellungszeilen nicht ausgeführt.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-moveheuristicmult-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-moveheuristicmult-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.moveHeuristicMult();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveheuristicmult-1-leseeinstellung--direktskript"></a>
#### 1. Leseeinstellung – Direktskript

**Parameter und Ablauf:**

- Es gibt keine Argumente, der Zustand ändert sich nicht.
- value ist der numerische Wert dieser Einstellung.

```csharp
var value = UO.moveHeuristicMult();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveheuristicmult-2-expliziten-wert-festlegen--skriptfunktion"></a>
#### 2. Expliziten Wert festlegen – Skriptfunktion

**Parameter und Ablauf:**

- Wert=100. Ganzzahl >=0 bleibt erhalten; vor der Suche mindestens 1. Der 100-Wert entspricht der üblichen Schätzung; >100 bevorzugt möglicherweise eine schnellere Suche ohne Mindestkostengarantie. Wenn Optimized=false, wird 1 verwendet.
- Angewendet zeigt den eingesparten Wert an, nicht die erfolgreiche Zielerreichung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveHeuristicMult(100);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveheuristicmult-3-auf-einen-abschnitt-des-skripts-anwenden--skriptklasse"></a>
#### 3. Auf einen Abschnitt des Skripts anwenden – Skriptklasse

**Parameter und Ablauf:**

- previous speichert die Anfangseinstellung; NewMoveXY ist auf 3000 ms begrenzt.
- Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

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
        var previous = UO.moveHeuristicMult();
        UO.moveHeuristicMult(100);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveHeuristicMult(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-moveopendoor"></a>
## UO.moveOpenDoor

[Українська](UO-Topic-movement-Part-2#uo-moveopendoor) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveopendoor) · [English](EN-UO-Topic-movement-Part-2#uo-moveopendoor) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveopendoor) · [Français](FR-UO-Topic-movement-Part-2#uo-moveopendoor) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveopendoor) · [Español](ES-UO-Topic-movement-Part-2#uo-moveopendoor) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveopendoor) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveopendoor) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveopendoor)

<a name="uo-moveopendoor-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.moveOpenDoor();
dynamic UO.moveOpenDoor(object? arg0);
```

Versuche, Türen in Fahrtrichtung zu öffnen.

<a name="uo-moveopendoor-parameter"></a>
### Parameter

- `value` – Optionaler neuer Wert. 0 wird ausgeschaltet, ein Wert ungleich Null wird zu 1. Ein explizites openDoors in NewMoveXY/MoveXYZ ersetzt dieses Flag für die Dauer des Anrufs.

<a name="uo-moveopendoor-rückgabewert"></a>
### Rückgabewert

int ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

<a name="uo-moveopendoor-verhalten"></a>
### Verhalten

- Die Einstellung wird im Laufzeitzustand gespeichert und beim Start von den entsprechenden Befehlen verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.
- Für den normalen Abschluss wird die Rückgabe des Originalwerts angezeigt. Nach einem Absturz werden die folgenden Wiederherstellungszeilen nicht ausgeführt.
- Der Standardwert ist 0. Bei 1 gelten die Türzellen während A* als passierbar; vor dem Schritt wird versucht, eine bestimmte Nachbartür zu öffnen. Ist kein Türobjekt bekannt, wird die OpenDoor-Abfrage verwendet.
- Dieses Flag schließt die Tür selbst nicht. Das Schließen einer von einem Charakter geöffneten Tür ist eine separate Client-Einstellung; Eine verschlossene Tür oder ein Serververbot können die Route stören.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-moveopendoor-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-moveopendoor-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.moveOpenDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveopendoor-1-leseeinstellung--direktskript"></a>
#### 1. Leseeinstellung – Direktskript

**Parameter und Ablauf:**

- Es gibt keine Argumente, der Zustand ändert sich nicht.
- value ist der numerische Wert dieser Einstellung.

```csharp
var value = UO.moveOpenDoor();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveopendoor-2-expliziten-wert-festlegen--skriptfunktion"></a>
#### 2. Expliziten Wert festlegen – Skriptfunktion

**Parameter und Ablauf:**

- Wert=1. 0 wird ausgeschaltet, ein Wert ungleich Null wird zu 1. Ein explizites openDoors in NewMoveXY/MoveXYZ ersetzt dieses Flag für die Dauer des Anrufs.
- Angewendet zeigt den eingesparten Wert an, nicht die erfolgreiche Zielerreichung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveOpenDoor(1);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveopendoor-3-auf-einen-abschnitt-des-skripts-anwenden--skriptklasse"></a>
#### 3. Auf einen Abschnitt des Skripts anwenden – Skriptklasse

**Parameter und Ablauf:**

- previous speichert die Anfangseinstellung; NewMoveXY ist auf 3000 ms begrenzt.
- Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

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
        var previous = UO.moveOpenDoor();
        UO.moveOpenDoor(1);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveOpenDoor(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-movethroughcorner"></a>
## UO.moveThroughCorner

[Українська](UO-Topic-movement-Part-2#uo-movethroughcorner) · [Русский](RU-UO-Topic-movement-Part-2#uo-movethroughcorner) · [English](EN-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Français](FR-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movethroughcorner) · [Español](ES-UO-Topic-movement-Part-2#uo-movethroughcorner) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movethroughcorner) · [日本語](JA-UO-Topic-movement-Part-2#uo-movethroughcorner) · [한국어](KO-UO-Topic-movement-Part-2#uo-movethroughcorner)

<a name="uo-movethroughcorner-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.moveThroughCorner();
dynamic UO.moveThroughCorner(object? arg0);
```

Auflösung der Diagonale zwischen Zellen, wobei eine Seitenzelle blockiert ist.

<a name="uo-movethroughcorner-parameter"></a>
### Parameter

- `value` – Optionaler neuer Wert. 0 verbietet, ein Wert ungleich Null wird zu 1. Wenn beide Seitenquadrate blockiert sind, wird moveBetweenTwoCorners angewendet.

<a name="uo-movethroughcorner-rückgabewert"></a>
### Rückgabewert

int ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

<a name="uo-movethroughcorner-verhalten"></a>
### Verhalten

- Die Einstellung wird im Laufzeitzustand gespeichert und beim Start von den entsprechenden Befehlen verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.
- Für den normalen Abschluss wird die Rückgabe des Originalwerts angezeigt. Nach einem Absturz werden die folgenden Wiederherstellungszeilen nicht ausgeführt.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-movethroughcorner-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-movethroughcorner-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.moveThroughCorner();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movethroughcorner-1-leseeinstellung--direktskript"></a>
#### 1. Leseeinstellung – Direktskript

**Parameter und Ablauf:**

- Es gibt keine Argumente, der Zustand ändert sich nicht.
- value ist der numerische Wert dieser Einstellung.

```csharp
var value = UO.moveThroughCorner();
UO.Print(Convert.ToString(value));
```

<a name="uo-movethroughcorner-2-expliziten-wert-festlegen--skriptfunktion"></a>
#### 2. Expliziten Wert festlegen – Skriptfunktion

**Parameter und Ablauf:**

- Wert=0. 0 verbietet, ein Wert ungleich Null wird zu 1. Wenn beide Seitenquadrate blockiert sind, wird moveBetweenTwoCorners angewendet.
- Angewendet zeigt den eingesparten Wert an, nicht die erfolgreiche Zielerreichung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveThroughCorner(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movethroughcorner-3-auf-einen-abschnitt-des-skripts-anwenden--skriptklasse"></a>
#### 3. Auf einen Abschnitt des Skripts anwenden – Skriptklasse

**Parameter und Ablauf:**

- previous speichert die Anfangseinstellung; NewMoveXY ist auf 3000 ms begrenzt.
- Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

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
        var previous = UO.moveThroughCorner();
        UO.moveThroughCorner(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughCorner(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-movethroughnpc"></a>
## UO.moveThroughNPC

[Українська](UO-Topic-movement-Part-2#uo-movethroughnpc) · [Русский](RU-UO-Topic-movement-Part-2#uo-movethroughnpc) · [English](EN-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Français](FR-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Italiano](IT-UO-Topic-movement-Part-2#uo-movethroughnpc) · [Español](ES-UO-Topic-movement-Part-2#uo-movethroughnpc) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-movethroughnpc) · [日本語](JA-UO-Topic-movement-Part-2#uo-movethroughnpc) · [한국어](KO-UO-Topic-movement-Part-2#uo-movethroughnpc)

<a name="uo-movethroughnpc-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.moveThroughNPC();
dynamic UO.moveThroughNPC(object? arg0);
```

Versuche zulassen, Zeichen durchzugehen.

<a name="uo-movethroughnpc-parameter"></a>
### Parameter

- `value` – Optionaler neuer Wert. Ganzzahl >=0, negativ wird zu 0; positiv erlaubt den Versuch. Ein explizites avoidMobiles gibt die umgekehrte Einschränkung für einen einzelnen Aufruf an.

<a name="uo-movethroughnpc-rückgabewert"></a>
### Rückgabewert

int ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

<a name="uo-movethroughnpc-verhalten"></a>
### Verhalten

- Die Einstellung wird im Laufzeitzustand gespeichert und beim Start von den entsprechenden Befehlen verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.
- Für den normalen Abschluss wird die Rückgabe des Originalwerts angezeigt. Nach einem Absturz werden die folgenden Wiederherstellungszeilen nicht ausgeführt.
- Der Standardwert ist 1000. Der Wert 0 speichert geladene Zeichen als Hindernisse; ein Wert >0 erlaubt einen Versuch, sie zu passieren. Dies ist keine Ausdauerschwelle: Die Werte 1 und 1000 umfassen das gleiche Regime. Das Server-Zugriffsverbot bleibt bestehen.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-movethroughnpc-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-movethroughnpc-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.moveThroughNPC();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movethroughnpc-1-leseeinstellung--direktskript"></a>
#### 1. Leseeinstellung – Direktskript

**Parameter und Ablauf:**

- Es gibt keine Argumente, der Zustand ändert sich nicht.
- value ist der numerische Wert dieser Einstellung.

```csharp
var value = UO.moveThroughNPC();
UO.Print(Convert.ToString(value));
```

<a name="uo-movethroughnpc-2-expliziten-wert-festlegen--skriptfunktion"></a>
#### 2. Expliziten Wert festlegen – Skriptfunktion

**Parameter und Ablauf:**

- Wert=0. Ganzzahl >=0, negativ wird zu 0; positiv erlaubt den Versuch. Ein explizites avoidMobiles gibt die umgekehrte Einschränkung für einen einzelnen Aufruf an.
- Angewendet zeigt den eingesparten Wert an, nicht die erfolgreiche Zielerreichung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveThroughNPC(0);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-movethroughnpc-3-auf-einen-abschnitt-des-skripts-anwenden--skriptklasse"></a>
#### 3. Auf einen Abschnitt des Skripts anwenden – Skriptklasse

**Parameter und Ablauf:**

- previous speichert die Anfangseinstellung; NewMoveXY ist auf 3000 ms begrenzt.
- Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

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
        var previous = UO.moveThroughNPC();
        UO.moveThroughNPC(0);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveThroughNPC(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-moveturncost"></a>
## UO.moveTurnCost

[Українська](UO-Topic-movement-Part-2#uo-moveturncost) · [Русский](RU-UO-Topic-movement-Part-2#uo-moveturncost) · [English](EN-UO-Topic-movement-Part-2#uo-moveturncost) · [Deutsch](DE-UO-Topic-movement-Part-2#uo-moveturncost) · [Français](FR-UO-Topic-movement-Part-2#uo-moveturncost) · [Italiano](IT-UO-Topic-movement-Part-2#uo-moveturncost) · [Español](ES-UO-Topic-movement-Part-2#uo-moveturncost) · [繁體中文](ZH-TW-UO-Topic-movement-Part-2#uo-moveturncost) · [日本語](JA-UO-Topic-movement-Part-2#uo-moveturncost) · [한국어](KO-UO-Topic-movement-Part-2#uo-moveturncost)

<a name="uo-moveturncost-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.moveTurnCost();
dynamic UO.moveTurnCost(object? arg0);
```

Zusätzliche Kosten für Richtungswechsel bei der Wegfindung.

<a name="uo-moveturncost-parameter"></a>
### Parameter

- `value` – Optionaler neuer Wert. Ganzzahl >=0, negativ wird zu 0. Dies ist das Gewicht der Route, nicht Millisekunden: Ein gerader Schritt kostet 10, ein diagonaler Schritt 14, und dies ist ein Zuschlag pro Runde.

<a name="uo-moveturncost-rückgabewert"></a>
### Rückgabewert

int ist der aktuell gespeicherte Wert. Ohne Argument liest nur; mit einem Argument gibt den Wert nach Anwendung der oben genannten Regeln zurück. Dies ist eine Einstellung, kein Ergebnis einer Bewegung.

<a name="uo-moveturncost-verhalten"></a>
### Verhalten

- Die Einstellung wird im Laufzeitzustand gespeichert und beim Start von den entsprechenden Befehlen verwendet; Die Änderung überschreibt nicht automatisch den bereits erstellten Pfad.
- Für den normalen Abschluss wird die Rückgabe des Originalwerts angezeigt. Nach einem Absturz werden die folgenden Wiederherstellungszeilen nicht ausgeführt.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-moveturncost-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-moveturncost-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.moveTurnCost();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-moveturncost-1-leseeinstellung--direktskript"></a>
#### 1. Leseeinstellung – Direktskript

**Parameter und Ablauf:**

- Es gibt keine Argumente, der Zustand ändert sich nicht.
- value ist der numerische Wert dieser Einstellung.

```csharp
var value = UO.moveTurnCost();
UO.Print(Convert.ToString(value));
```

<a name="uo-moveturncost-2-expliziten-wert-festlegen--skriptfunktion"></a>
#### 2. Expliziten Wert festlegen – Skriptfunktion

**Parameter und Ablauf:**

- Wert=14. Ganzzahl >=0, negativ wird zu 0. Dies ist das Gewicht der Route, nicht Millisekunden: Ein gerader Schritt kostet 10, ein diagonaler Schritt 14, und dies ist ein Zuschlag pro Runde.
- Angewendet zeigt den eingesparten Wert an, nicht die erfolgreiche Zielerreichung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var applied = UO.moveTurnCost(14);
    UO.Print("Applied: " + Convert.ToString(applied));
    return null;
}
```

<a name="uo-moveturncost-3-auf-einen-abschnitt-des-skripts-anwenden--skriptklasse"></a>
#### 3. Auf einen Abschnitt des Skripts anwenden – Skriptklasse

**Parameter und Ablauf:**

- previous speichert die Anfangseinstellung; NewMoveXY ist auf 3000 ms begrenzt.
- Der letzte Befehl stellt die Einstellung nach der Rückkehr zur normalen Bewegung wieder her.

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
        var previous = UO.moveTurnCost();
        UO.moveTurnCost(14);
        var ok = UO.NewMoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false, 0, 3000);
        UO.moveTurnCost(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```
