[Українська](UO-Topic-targeting) · [Русский](RU-UO-Topic-targeting) · [English](EN-UO-Topic-targeting) · [Deutsch](DE-UO-Topic-targeting) · [Français](FR-UO-Topic-targeting) · [Italiano](IT-UO-Topic-targeting) · [Español](ES-UO-Topic-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting) · [日本語](JA-UO-Topic-targeting) · [한국어](KO-UO-Topic-targeting)

# Targeting

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Manuelle Reaktion mit Zielcursor und voreingestellter Reaktion WaitTarget. Das Festlegen eines erwarteten Ziels und das Ausführen einer Aktion sind separate Vorgänge.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Target | [UO.Target](DE-UO-Topic-targeting#uo-target) |
| TargetID | [UO.TargetID](DE-UO-Topic-targeting#uo-targetid) |
| TargetToObject | [UO.TargetToObject](DE-UO-Topic-targeting#uo-targettoobject) |
| TargetToTile | [UO.TargetToTile](DE-UO-Topic-targeting#uo-targettotile) |
| TargetToXYZ | [UO.TargetToXYZ](DE-UO-Topic-targeting#uo-targettoxyz) |
| TargetByResource | [UO.TargetByResource](DE-UO-Topic-targeting#uo-targetbyresource) |
| WaitTarget | [UO.WaitTarget](DE-UO-Topic-targeting#uo-waittarget) |
| WaitTargetObject | [UO.WaitTargetObject](DE-UO-Topic-targeting#uo-waittargetobject) |
| WaitTargetType | [UO.WaitTargetType](DE-UO-Topic-targeting#uo-waittargettype) |
| WaitTargetTile | [UO.WaitTargetTile](DE-UO-Topic-targeting#uo-waittargettile) |
| WaitTargetXYZ | [UO.WaitTargetXYZ](DE-UO-Topic-targeting#uo-waittargetxyz) |
| WaitTargetSelf | [UO.WaitTargetSelf](DE-UO-Topic-targeting#uo-waittargetself) |
| LastTarget | [UO.LastTarget](DE-UO-Topic-targeting#uo-lasttarget) |
| CancelTarget | [UO.CancelTarget](DE-UO-Topic-targeting#uo-canceltarget) |
| Client Target Response | [UO.ClientRequestObjectTarget](DE-UO-Topic-targeting#uo-clientrequestobjecttarget) · [UO.ClientRequestTileTarget](DE-UO-Topic-targeting#uo-clientrequesttiletarget) · [UO.WaitForClientTargetResponse](DE-UO-Topic-targeting#uo-waitforclienttargetresponse) · [UO.ClientTargetResponse](DE-UO-Topic-targeting#uo-clienttargetresponse) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Ziele

[UO.Target](DE-UO-Topic-targeting#uo-target) · [UO.TargetID](DE-UO-Topic-targeting#uo-targetid) · [UO.Targeting](DE-UO-Topic-targeting#uo-targeting) · [UO.TargetPresent](DE-UO-Topic-targeting#uo-targetpresent) · [UO.TargetToObject](DE-UO-Topic-targeting#uo-targettoobject) · [UO.TargetToTile](DE-UO-Topic-targeting#uo-targettotile) · [UO.TargetToXYZ](DE-UO-Topic-targeting#uo-targettoxyz) · [UO.TargetByResource](DE-UO-Topic-targeting#uo-targetbyresource) · [UO.LastTarget](DE-UO-Topic-targeting#uo-lasttarget) · [UO.LastTargetX](DE-UO-Topic-targeting#uo-lasttargetx) · [UO.LastTargetY](DE-UO-Topic-targeting#uo-lasttargety) · [UO.LastTile](DE-UO-Topic-targeting#uo-lasttile) · [UO.TicksTarget](DE-UO-Topic-targeting#uo-tickstarget)

### Waiting / Abbrechen

[UO.WaitTarget](DE-UO-Topic-targeting#uo-waittarget) · [UO.WaitTargetObject](DE-UO-Topic-targeting#uo-waittargetobject) · [UO.WaitTargetType](DE-UO-Topic-targeting#uo-waittargettype) · [UO.WaitTargetObjectType](DE-UO-Topic-targeting#uo-waittargetobjecttype) · [UO.WaitTargetTile](DE-UO-Topic-targeting#uo-waittargettile) · [UO.WaitTargetXYZ](DE-UO-Topic-targeting#uo-waittargetxyz) · [UO.WaitTargetSelf](DE-UO-Topic-targeting#uo-waittargetself) · [UO.WaitTargetGround](DE-UO-Topic-targeting#uo-waittargetground) · [UO.WaitTargetLast](DE-UO-Topic-targeting#uo-waittargetlast) · [UO.WaitForTarget](DE-UO-Topic-targeting#uo-waitfortarget) · [UO.IsWaitTargetActive](DE-UO-Topic-targeting#uo-iswaittargetactive) · [UO.CancelTarget](DE-UO-Topic-targeting#uo-canceltarget) · [UO.CancelWaitTarget](DE-UO-Topic-targeting#uo-cancelwaittarget)

### Client Target Antwort

[UO.ClientRequestObjectTarget](DE-UO-Topic-targeting#uo-clientrequestobjecttarget) · [UO.ClientRequestTileTarget](DE-UO-Topic-targeting#uo-clientrequesttiletarget) · [UO.ClientTargetResponse](DE-UO-Topic-targeting#uo-clienttargetresponse) · [UO.ClientTargetResponsePresent](DE-UO-Topic-targeting#uo-clienttargetresponsepresent) · [UO.WaitForClientTargetResponse](DE-UO-Topic-targeting#uo-waitforclienttargetresponse)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.WaitTargetObject

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-targeting#uo-waittargetobject)

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### UO.TargetToXYZ

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-targeting#uo-targettoxyz)

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Vollständige Befehlsreferenz

---

<a name="uo-canceltarget"></a>
## UO.CancelTarget

[Українська](UO-Topic-targeting#uo-canceltarget) · [Русский](RU-UO-Topic-targeting#uo-canceltarget) · [English](EN-UO-Topic-targeting#uo-canceltarget) · [Deutsch](DE-UO-Topic-targeting#uo-canceltarget) · [Français](FR-UO-Topic-targeting#uo-canceltarget) · [Italiano](IT-UO-Topic-targeting#uo-canceltarget) · [Español](ES-UO-Topic-targeting#uo-canceltarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-canceltarget) · [日本語](JA-UO-Topic-targeting#uo-canceltarget) · [한국어](KO-UO-Topic-targeting#uo-canceltarget)

<a name="uo-canceltarget-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CancelTarget();
```

Bricht den aktiven Cursor ab und löscht vorbereitete Fadenkreuzantworten.

<a name="uo-canceltarget-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-canceltarget-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

<a name="uo-canceltarget-verhalten"></a>
### Verhalten

- Bereits an den Server gesendete Antworten werden nicht zurückgerufen.
- Das lokale Rückrufziel wird abgebrochen; Für ein aktives Serverziel wird eine Zielstornierung gesendet.
- Die Warteschlange ist dem Client gemeinsam: Ihre Löschung gilt für die vorbereiteten Antworten aller Prozeduren.

<a name="uo-canceltarget-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-canceltarget-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CancelTarget");
UO.CancelTarget();
```

<a name="uo-canceltarget-1-unvorbereitet--direktes-skript"></a>
#### 1. Unvorbereitet – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.
- Die ausstehende Antwort auf self wird gelöscht.

```csharp
UO.WaitTargetSelf();
UO.CancelTarget();
```

<a name="uo-canceltarget-2-ersetzen-sie-einen-zuvor-vorbereiteten-punkt--eine-skriptfunktion"></a>
#### 2. Ersetzen Sie einen zuvor vorbereiteten Punkt – eine Skriptfunktion

**Parameter und Ablauf:**

- 1445/1690/0 ist ein Beispiel für einen neuen Punkt auf der Welt.
- Alte Antworten werden entfernt, bevor ein neues Ziel festgelegt wird.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

<a name="uo-canceltarget-3-nach-zeitüberschreitung-ablehnen--skriptklasse"></a>
#### 3. Nach Zeitüberschreitung ablehnen – Skriptklasse

**Parameter und Ablauf:**

- UO.Wait=1000 ms ist eine Einschränkung dieses Beispiels.
- Die verbleibende Warteschlange wird überprüft, nicht der Erfolg des Skills. Wenn kein Server-Fadenkreuz vorhanden ist, erhält der nächste fremde Befehl nicht die alte Antwort.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-cancelwaittarget"></a>
## UO.CancelWaitTarget

[Українська](UO-Topic-targeting#uo-cancelwaittarget) · [Русский](RU-UO-Topic-targeting#uo-cancelwaittarget) · [English](EN-UO-Topic-targeting#uo-cancelwaittarget) · [Deutsch](DE-UO-Topic-targeting#uo-cancelwaittarget) · [Français](FR-UO-Topic-targeting#uo-cancelwaittarget) · [Italiano](IT-UO-Topic-targeting#uo-cancelwaittarget) · [Español](ES-UO-Topic-targeting#uo-cancelwaittarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-cancelwaittarget) · [日本語](JA-UO-Topic-targeting#uo-cancelwaittarget) · [한국어](KO-UO-Topic-targeting#uo-cancelwaittarget)

<a name="uo-cancelwaittarget-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CancelWaitTarget();
```

Löscht vorbereitete Fadenkreuzantworten.

<a name="uo-cancelwaittarget-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-cancelwaittarget-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

<a name="uo-cancelwaittarget-verhalten"></a>
### Verhalten

- Bereits an den Server gesendete Antworten werden nicht zurückgerufen.
- Der geöffnete Cursor bleibt aktiv; es kann später manuell bearbeitet werden.
- Die Warteschlange ist dem Client gemeinsam: Ihre Löschung gilt für die vorbereiteten Antworten aller Prozeduren.

<a name="uo-cancelwaittarget-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-cancelwaittarget-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CancelWaitTarget");
UO.CancelWaitTarget();
```

<a name="uo-cancelwaittarget-1-unvorbereitet--direktes-skript"></a>
#### 1. Unvorbereitet – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.
- Die ausstehende Antwort auf self wird gelöscht.

```csharp
UO.WaitTargetSelf();
UO.CancelWaitTarget();
```

<a name="uo-cancelwaittarget-2-ersetzen-sie-einen-zuvor-vorbereiteten-punkt--eine-skriptfunktion"></a>
#### 2. Ersetzen Sie einen zuvor vorbereiteten Punkt – eine Skriptfunktion

**Parameter und Ablauf:**

- 1445/1690/0 ist ein Beispiel für einen neuen Punkt auf der Welt.
- Alte Antworten werden entfernt, bevor ein neues Ziel festgelegt wird.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    UO.WaitTargetXYZ(1445, 1690, 0);
    return null;
}
```

<a name="uo-cancelwaittarget-3-nach-zeitüberschreitung-ablehnen--skriptklasse"></a>
#### 3. Nach Zeitüberschreitung ablehnen – Skriptklasse

**Parameter und Ablauf:**

- UO.Wait=1000 ms ist eine Einschränkung dieses Beispiels.
- Die verbleibende Warteschlange wird überprüft, nicht der Erfolg des Skills. Wenn kein Server-Fadenkreuz vorhanden ist, erhält der nächste fremde Befehl nicht die alte Antwort.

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
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
        await Delay(1000);
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clientrequestobjecttarget"></a>
## UO.ClientRequestObjectTarget

[Українська](UO-Topic-targeting#uo-clientrequestobjecttarget) · [Русский](RU-UO-Topic-targeting#uo-clientrequestobjecttarget) · [English](EN-UO-Topic-targeting#uo-clientrequestobjecttarget) · [Deutsch](DE-UO-Topic-targeting#uo-clientrequestobjecttarget) · [Français](FR-UO-Topic-targeting#uo-clientrequestobjecttarget) · [Italiano](IT-UO-Topic-targeting#uo-clientrequestobjecttarget) · [Español](ES-UO-Topic-targeting#uo-clientrequestobjecttarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-clientrequestobjecttarget) · [日本語](JA-UO-Topic-targeting#uo-clientrequestobjecttarget) · [한국어](KO-UO-Topic-targeting#uo-clientrequestobjecttarget)

<a name="uo-clientrequestobjecttarget-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClientRequestObjectTarget();
```

Öffnet ein lokales Fadenkreuz zur manuellen Auswahl eines Gegenstands oder Charakters.

<a name="uo-clientrequestobjecttarget-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-clientrequestobjecttarget-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

<a name="uo-clientrequestobjecttarget-verhalten"></a>
### Verhalten

- Das vorherige Ergebnis dieser Laufzeit wird zurückgesetzt. Der Befehl kehrt sofort zurück, ohne auf einen Klick zu warten.
- Das Ergebnis wird ClientTargetResponse nach WaitForClientTargetResponse oder ClientTargetResponsePresent gelesen.
- Durch das Stoppen einer laufenden Prozedur wird der zu ihr gehörende Bereich im nächsten Frame entfernt. Wenn der Cursor bereits durch eine andere Anfrage ersetzt wurde, ist der Abbruch davon nicht betroffen.
- Ein Fadenkreuz der Client-Schnittstelle kann nicht gleichzeitig für zwei unabhängige manuelle Auswahlen verwendet werden. Starten Sie keine neue Anfrage, bis die vorherige bearbeitet wurde.

<a name="uo-clientrequestobjecttarget-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clientrequestobjecttarget-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClientRequestObjectTarget");
UO.ClientRequestObjectTarget();
```

<a name="uo-clientrequestobjecttarget-1-wählen-sie-einen-gegenstand-oder-charakter-aus--direktes-skript"></a>
#### 1. Wählen Sie einen Gegenstand oder Charakter aus – direktes Skript

**Parameter und Ablauf:**

- 5000 – Klick-Wartezeitüberschreitung in Millisekunden. Die neue Abfrage setzt das vorherige Ergebnis zurück.
- Ein Array aus fünf Feldern zeigt das ausgewählte Objekt an. Ergebnis[0] ist serial, nicht type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientrequestobjecttarget-2-abbrechen-ist-eine-antwort-aber-kein-objekt--eine-skriptfunktion"></a>
#### 2. Abbrechen ist eine Antwort, aber kein Objekt – eine Skriptfunktion

**Parameter und Ablauf:**

- CancelTarget bricht die lokale Auswahl ab; Rückruf gibt leeres Ergebnis zurück.
- ClientTargetResponsePresent ergibt 1, aber die Länge des Arrays beträgt 0. Greifen Sie nicht auf result[0] zu, ohne die Länge zu überprüfen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestObjectTarget();
    UO.CancelTarget();
    if (Truth(UO.ClientTargetResponsePresent()))
    {
        var result = UO.ClientTargetResponse();
        UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientrequestobjecttarget-3-wählen-sie-objekt-und-speichern-sie-benannte-referenz--skriptklasse"></a>
#### 3. Wählen Sie „Objekt“ und speichern Sie „Benannte Referenz – Skriptklasse“.

**Parameter und Ablauf:**

- Die Antwort enthält fünf Felder; serial ist im Ergebnis[0]. Timeout und Abbruch führen zu keinem nutzbaren serial.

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
        UO.ClientRequestObjectTarget();
        if (UO.WaitForClientTargetResponse(5000) == 0)
            return false;
        var result = UO.ClientTargetResponse();
        if (((object? [])result).Length != 5 || Convert.ToInt32(result[0]) == 0)
            return false;
        UO.AddObject("selected_object", result[0]);
        UO.Print($"Saved object: {UO.GetName(result[0])}");
        return true;
        return null;
    }
}
```

---

<a name="uo-clientrequesttiletarget"></a>
## UO.ClientRequestTileTarget

[Українська](UO-Topic-targeting#uo-clientrequesttiletarget) · [Русский](RU-UO-Topic-targeting#uo-clientrequesttiletarget) · [English](EN-UO-Topic-targeting#uo-clientrequesttiletarget) · [Deutsch](DE-UO-Topic-targeting#uo-clientrequesttiletarget) · [Français](FR-UO-Topic-targeting#uo-clientrequesttiletarget) · [Italiano](IT-UO-Topic-targeting#uo-clientrequesttiletarget) · [Español](ES-UO-Topic-targeting#uo-clientrequesttiletarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-clientrequesttiletarget) · [日本語](JA-UO-Topic-targeting#uo-clientrequesttiletarget) · [한국어](KO-UO-Topic-targeting#uo-clientrequesttiletarget)

<a name="uo-clientrequesttiletarget-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClientRequestTileTarget();
```

Öffnet ein lokales Fadenkreuz zur manuellen Auswahl eines Punktes/einer Kachel oder eines Objekts.

<a name="uo-clientrequesttiletarget-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-clientrequesttiletarget-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

<a name="uo-clientrequesttiletarget-verhalten"></a>
### Verhalten

- Das vorherige Ergebnis dieser Laufzeit wird zurückgesetzt. Der Befehl kehrt sofort zurück, ohne auf einen Klick zu warten.
- Das Ergebnis wird ClientTargetResponse nach WaitForClientTargetResponse oder ClientTargetResponsePresent gelesen.
- Durch das Stoppen einer laufenden Prozedur wird der zu ihr gehörende Bereich im nächsten Frame entfernt. Wenn der Cursor bereits durch eine andere Anfrage ersetzt wurde, ist der Abbruch davon nicht betroffen.
- Ein Fadenkreuz der Client-Schnittstelle kann nicht gleichzeitig für zwei unabhängige manuelle Auswahlen verwendet werden. Starten Sie keine neue Anfrage, bis die vorherige bearbeitet wurde.

<a name="uo-clientrequesttiletarget-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clientrequesttiletarget-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClientRequestTileTarget");
UO.ClientRequestTileTarget();
```

<a name="uo-clientrequesttiletarget-1-lesen-sie-die-koordinaten-der-ausgewählten-kachel--direktes-skript"></a>
#### 1. Lesen Sie die Koordinaten der ausgewählten Kachel – direktes Skript

**Parameter und Ablauf:**

- Ergebnis[1] - graphic, Ergebnis[2]/[3]/[4] - X/Y/Z. Das Weltplättchen serial hat ein Ergebnis[0] gleich 0.
- Typ, Koordinaten und serial sind separate Felder. In diesem Array gibt es keinen statischen Layer-Index.

```csharp
UO.ClientRequestTileTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Type: " + UO.Int2Hex(result[1]));
        UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientrequesttiletarget-2-speichern-sie-die-koordinaten-der-ausgewählten-zelle--skriptfunktion"></a>
#### 2. Speichern Sie die Koordinaten der ausgewählten Zelle – Skriptfunktion

**Parameter und Ablauf:**

- Für die Zelle stehen X/Y/Z in den Feldern 2/3/4. Globale Stores-Strings; graphic und serial ersetzen hier keine Koordinaten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestTileTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    var selection = (object? [])UO.ClientTargetResponse();
    if (selection.Length != 5)
        return false;
    UO.SetGlobal("route.x", Convert.ToString(selection[2]));
    UO.SetGlobal("route.y", Convert.ToString(selection[3]));
    UO.SetGlobal("route.z", Convert.ToString(selection[4]));
    return true;
    return null;
}
```

<a name="uo-clientrequesttiletarget-3-lokale-zellenauswahl-abbrechen--skriptklasse"></a>
#### 3. Lokale Zellenauswahl abbrechen – Skriptklasse

**Parameter und Ablauf:**

- CancelTarget überschreibt den lokalen Cursor. Das Vorliegen eines Rückrufs nach der Stornierung bedeutet nicht das Vorliegen einer erfolgreichen Auswahl.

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
        UO.ClientRequestTileTarget();
        await WaitAsync(1000);
        UO.CancelTarget();
        if (UO.ClientTargetResponsePresent() != 0)
        {
            var result = (object? [])UO.ClientTargetResponse();
            UO.Print($"Response after cancel: {result.Length} fields");
        }

        return null;
    }
}
```

---

<a name="uo-clienttargetresponse"></a>
## UO.ClientTargetResponse

[Українська](UO-Topic-targeting#uo-clienttargetresponse) · [Русский](RU-UO-Topic-targeting#uo-clienttargetresponse) · [English](EN-UO-Topic-targeting#uo-clienttargetresponse) · [Deutsch](DE-UO-Topic-targeting#uo-clienttargetresponse) · [Français](FR-UO-Topic-targeting#uo-clienttargetresponse) · [Italiano](IT-UO-Topic-targeting#uo-clienttargetresponse) · [Español](ES-UO-Topic-targeting#uo-clienttargetresponse) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-clienttargetresponse) · [日本語](JA-UO-Topic-targeting#uo-clienttargetresponse) · [한국어](KO-UO-Topic-targeting#uo-clienttargetresponse)

<a name="uo-clienttargetresponse-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ClientTargetResponse();
```

Kopiert das Ergebnis des letzten lokalen ClientRequest* in ein Array.

<a name="uo-clienttargetresponse-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-clienttargetresponse-rückgabewert"></a>
### Rückgabewert

Array aus fünf int: [0]=serial Objekt (0 in Bodennähe/statisch), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Vor der Auswahl, nach dem Zurücksetzen durch eine neue Anfrage oder bei Abbruch oder ungeeigneter Auswahl wird ein leeres Array zurückgegeben. Es fehlen hue, Karte, statischer Layer-Index und Land-/statisches Attribut. Dies ist kein Objekt mit benannten Feldern.

<a name="uo-clienttargetresponse-verhalten"></a>
### Verhalten

- Beim Lesen wird das Ergebnis nicht verbraucht: Es kann erneut gelesen werden. Das neue ClientRequest* ersetzt es.
- Überprüfen Sie immer ArrayLength(result)=5, bevor Sie auf Indizes zugreifen.

<a name="uo-clienttargetresponse-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clienttargetresponse-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ClientTargetResponse();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clienttargetresponse-1-wählen-sie-einen-gegenstand-oder-charakter-aus--direktes-skript"></a>
#### 1. Wählen Sie einen Gegenstand oder Charakter aus – direktes Skript

**Parameter und Ablauf:**

- 5000 – Klick-Wartezeitüberschreitung in Millisekunden. Die neue Abfrage setzt das vorherige Ergebnis zurück.
- Ein Array aus fünf Feldern zeigt das ausgewählte Objekt an. Ergebnis[0] ist serial, nicht type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienttargetresponse-2-lesen-sie-die-koordinaten-der-ausgewählten-kachel-aus--skriptfunktion"></a>
#### 2. Lesen Sie die Koordinaten der ausgewählten Kachel aus – Skriptfunktion

**Parameter und Ablauf:**

- Ergebnis[1] - graphic, Ergebnis[2]/[3]/[4] - X/Y/Z. Das Weltplättchen serial hat ein Ergebnis[0] gleich 0.
- Typ, Koordinaten und serial sind separate Felder. In diesem Array gibt es keinen statischen Layer-Index.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienttargetresponse-3-abbrechen-ist-eine-antwort-aber-kein-objekt--eine-skriptklasse"></a>
#### 3. Abbrechen ist eine Antwort, aber kein Objekt – eine Skriptklasse

**Parameter und Ablauf:**

- CancelTarget bricht die lokale Auswahl ab; Rückruf gibt leeres Ergebnis zurück.
- ClientTargetResponsePresent ergibt 1, aber die Länge des Arrays beträgt 0. Greifen Sie nicht auf result[0] zu, ohne die Länge zu überprüfen.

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
        UO.ClientRequestObjectTarget();
        UO.CancelTarget();
        if (Truth(UO.ClientTargetResponsePresent()))
        {
            var result = UO.ClientTargetResponse();
            UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clienttargetresponsepresent"></a>
## UO.ClientTargetResponsePresent

[Українська](UO-Topic-targeting#uo-clienttargetresponsepresent) · [Русский](RU-UO-Topic-targeting#uo-clienttargetresponsepresent) · [English](EN-UO-Topic-targeting#uo-clienttargetresponsepresent) · [Deutsch](DE-UO-Topic-targeting#uo-clienttargetresponsepresent) · [Français](FR-UO-Topic-targeting#uo-clienttargetresponsepresent) · [Italiano](IT-UO-Topic-targeting#uo-clienttargetresponsepresent) · [Español](ES-UO-Topic-targeting#uo-clienttargetresponsepresent) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-clienttargetresponsepresent) · [日本語](JA-UO-Topic-targeting#uo-clienttargetresponsepresent) · [한국어](KO-UO-Topic-targeting#uo-clienttargetresponsepresent)

<a name="uo-clienttargetresponsepresent-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ClientTargetResponsePresent();
```

Überprüft, ob eine Antwort auf die letzte lokale Auswahlanforderung empfangen wurde.

<a name="uo-clienttargetresponsepresent-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-clienttargetresponsepresent-rückgabewert"></a>
### Rückgabewert

int 1 – Rückruf hat bereits geantwortet, einschließlich Stornierung; 0 – die neue Auswahl ist noch nicht abgeschlossen. Der Wert 1 garantiert nicht die Existenz des Objekts: Bei Abbruch gibt ClientTargetResponse ein leeres Array zurück.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-clienttargetresponsepresent-verhalten"></a>
### Verhalten

- Zeigt nicht das Vorhandensein einer Serversicht an und beschreibt nicht die WaitTarget-Warteschlange.
- Das Lesen des Ergebnisses setzt dieses Flag nicht zurück; es wird beim nächsten ClientRequest* zurückgesetzt.

<a name="uo-clienttargetresponsepresent-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clienttargetresponsepresent-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ClientTargetResponsePresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clienttargetresponsepresent-1-abbrechen-ist-eine-antwort-aber-kein-objekt--ein-reines-skript"></a>
#### 1. Abbrechen ist eine Antwort, aber kein Objekt – ein reines Skript

**Parameter und Ablauf:**

- CancelTarget bricht die lokale Auswahl ab; Rückruf gibt leeres Ergebnis zurück.
- ClientTargetResponsePresent ergibt 1, aber die Länge des Arrays beträgt 0. Greifen Sie nicht auf result[0] zu, ohne die Länge zu überprüfen.

```csharp
UO.ClientRequestObjectTarget();
UO.CancelTarget();
if (Truth(UO.ClientTargetResponsePresent()))
{
    var result = UO.ClientTargetResponse();
    UO.Print("Fields: " + Convert.ToString(ArrayLength(result)));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienttargetresponsepresent-2-überprüfen-sie-die-bereitschaft-nach-der-auswahl-eines-objekts--skriptfunktion"></a>
#### 2. Überprüfen Sie die Bereitschaft nach der Auswahl eines Objekts – Skriptfunktion

**Parameter und Ablauf:**

- Sowohl die Bereitschaft der Antwort als auch ihr Inhalt werden überprüft. Das Attribut 1 ist nicht das serial-Objekt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestObjectTarget();
    if (UO.WaitForClientTargetResponse(5000) == 0)
        return false;
    if (UO.ClientTargetResponsePresent() == 0)
        return false;
    var response = (object? [])UO.ClientTargetResponse();
    return response.Length == 5 && Convert.ToInt32(response[0]) != 0;
    return null;
}
```

<a name="uo-clienttargetresponsepresent-3-umfrage-zur-zellauswahlbereitschaft--skriptklasse"></a>
#### 3. Umfrage zur Zellauswahlbereitschaft – Skriptklasse

**Parameter und Ablauf:**

- Die Abfrage ist auf fünf Sekunden begrenzt. Erfolgt keine Antwort, wird der Cursor abgebrochen; X/Y/Z-Felder werden nur aus der vollständigen Antwort gelesen.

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
        UO.ClientRequestTileTarget();
        for (int attempt = 0; attempt < 50; attempt++)
        {
            if (UO.ClientTargetResponsePresent() != 0)
            {
                var response = (object? [])UO.ClientTargetResponse();
                if (response.Length == 5)
                    UO.Print($"Selected tile: {response[2]},{response[3]},{response[4]}");
                return null;
            }

            await WaitAsync(100);
        }

        UO.CancelTarget();
        UO.Print("Selection timed out");
        return null;
    }
}
```

---

<a name="uo-iswaittargetactive"></a>
## UO.IsWaitTargetActive

[Українська](UO-Topic-targeting#uo-iswaittargetactive) · [Русский](RU-UO-Topic-targeting#uo-iswaittargetactive) · [English](EN-UO-Topic-targeting#uo-iswaittargetactive) · [Deutsch](DE-UO-Topic-targeting#uo-iswaittargetactive) · [Français](FR-UO-Topic-targeting#uo-iswaittargetactive) · [Italiano](IT-UO-Topic-targeting#uo-iswaittargetactive) · [Español](ES-UO-Topic-targeting#uo-iswaittargetactive) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-iswaittargetactive) · [日本語](JA-UO-Topic-targeting#uo-iswaittargetactive) · [한국어](KO-UO-Topic-targeting#uo-iswaittargetactive)

<a name="uo-iswaittargetactive-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.IsWaitTargetActive();
```

Prüft, ob vorbereitete Antworten in der Zielwarteschlange verbleiben.

<a name="uo-iswaittargetactive-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-iswaittargetactive-rückgabewert"></a>
### Rückgabewert

int 1 – es liegt ein nicht aufgehobenes aufgeschobenes Ziel eines Objekts, einer Kachel oder eine Aufhebung der nächsten Sicht vor; 0 – Warteschlange ist leer. Es liegt daran, dass der Cursor nicht geöffnet ist. Verwenden Sie für den Cursor TargetPresent/Targeting.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-iswaittargetactive-verhalten"></a>
### Verhalten

- Die gesamte Warteschlange des Clients wird gelesen. Wenn mehrere Prozeduren gleichzeitig laufen, werden die Reaktionen jedes einzelnen berücksichtigt.
- Null bedeutet nur, dass keine Antwort aussteht. Es bestätigt nicht den erfolgreichen Einsatz einer Fertigkeit oder eines Zaubers auf dem Server.

<a name="uo-iswaittargetactive-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-iswaittargetactive-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.IsWaitTargetActive();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-iswaittargetactive-1-vorbereitung-prüfen--direktskript"></a>
#### 1. Vorbereitung prüfen – Direktskript

**Parameter und Ablauf:**

- Nach WaitTargetSelf und vor dem Serverziel 1 wird erwartet.
- CancelWaitTarget löscht die Warteschlange; Der nächste Test ergibt 0.

```csharp
UO.WaitTargetSelf();
UO.Print(Convert.ToString(UO.IsWaitTargetActive()));
UO.CancelWaitTarget();
```

<a name="uo-iswaittargetactive-2-warten-sie-bis-die-antwort-ausgegeben-wird--skriptfunktion"></a>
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

<a name="uo-iswaittargetactive-3-unterschied-zwischen-warteschlange-und-sicht-anzeigen--skriptklasse"></a>
#### 3. Unterschied zwischen Warteschlange und Sicht anzeigen – Skriptklasse

**Parameter und Ablauf:**

- Die erste Zeile zeigt die verzögerten Reaktionen, die zweite den Sehzustand.
- Eine Warteschlange ohne Cursor und ein Cursor ohne Warteschlange sind möglich; diese Werte sind nicht austauschbar.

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
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        UO.Print("Cursor: " + Convert.ToString(UO.TargetPresent()));
        return null;
    }
}
```

---

<a name="uo-lasttarget"></a>
## UO.LastTarget

[Українська](UO-Topic-targeting#uo-lasttarget) · [Русский](RU-UO-Topic-targeting#uo-lasttarget) · [English](EN-UO-Topic-targeting#uo-lasttarget) · [Deutsch](DE-UO-Topic-targeting#uo-lasttarget) · [Français](FR-UO-Topic-targeting#uo-lasttarget) · [Italiano](IT-UO-Topic-targeting#uo-lasttarget) · [Español](ES-UO-Topic-targeting#uo-lasttarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-lasttarget) · [日本語](JA-UO-Topic-targeting#uo-lasttarget) · [한국어](KO-UO-Topic-targeting#uo-lasttarget)

<a name="uo-lasttarget-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.LastTarget();
```

Liest serial des zuletzt gespeicherten Zielobjekts.

<a name="uo-lasttarget-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-lasttarget-rückgabewert"></a>
### Rückgabewert

int - serial/ID, nicht type und nicht bool. 0 bedeutet das Fehlen eines Zielobjekts; Boden und statisch haben auch serial 0, obwohl Koordinaten gespeichert werden können. Alle 32-Bits bleiben erhalten. Um nach einem ID ungleich Null zu suchen, verwenden Sie != 0, nicht > 0, oder == true.

<a name="uo-lasttarget-verhalten"></a>
### Verhalten

- Keine Parameter. Schaltet das Visier nicht ein, wählt kein neues Ziel aus, greift nicht an und sendet keine Pakete. LastTarget unterscheidet sich von LastAttack und LastStatus. Die normale Wahl self ersetzt nicht das letzte Ziel; ein explizites ClientMarkChar kann es ändern.
- Bei SetEntity bleibt die bekannte Entity.X/Y erhalten; Bei einem Artikel in einem Container könnten dies die Koordinaten des Inhalts sein. SetLand/SetStatic speichert die Welt X/Y des ausgewählten Punktes. Eine spätere Bewegung/Entfernung des Objekts verändert die gespeicherten Koordinaten nicht. Für die aktuelle Position verwenden Sie GetX/GetY(serial).
- Klare und klare Aufzeichnung, auch beim Speichern von Skripten. Das unbekannte serial erbt in einer expliziten Einstellung nicht das vorherige X/Y: Sie werden zu 0. Dies garantiert nicht, dass das Ziel auf dem Server vorhanden ist.
- Das Lesen von serial und X/Y durch separate Befehle ist nicht atomar. Für das Zielobjekt LastTile speichert das Netzwerk X/Y=65535; Dies ist keine gespeicherte Objektposition. Für Erde/statisch LastTile(1)/(2) lesen Sie die ausgewählten X/Y. lasttarget ohne Klammern ist ein integrierter Live-Wert, sofern er nicht durch eine Variable überschrieben wird.
- World.Clear-Anrufe ClearWorldState: Setzt den aktiven Rückruf, das gespeicherte Ziel und das Wiedergabepaket zurück. Ein normaler Reset speichert den Verlauf. Intern TargetLast sendet das gespeicherte Paket nur an das aktive Serverziel; Ohne Verlauf oder für einen lokalen Rückruf sendet es nichts und speichert das Ziel. Ein aktiver Client-Rückruf erhält einmal null als Stornierung: ClientTargetResponsePresent wird zu 1, wenn die Antwort leer ist. Eine abgeschlossene Auswahl wird nicht erneut benachrichtigt.

<a name="uo-lasttarget-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-lasttarget-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.LastTarget();
UO.Print("LastTarget: " + Convert.ToString(result));
```

<a name="uo-lasttarget-1-gespeicherten-wert-lesen--direktes-skript"></a>
#### 1. Gespeicherten Wert lesen – direktes Skript

**Parameter und Ablauf:**

- value ist das einzige Ergebnis des Befehls; HEX zeigt ID, Konvertieren.ToString ist die Koordinate. Der Anruf wählt nichts aus.

```csharp
var value = UO.LastTarget();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-lasttarget-2-gespeicherte-und-aktuelle-position-vergleichen--script-funktion"></a>
#### 2. Gespeicherte und aktuelle Position vergleichen – Script-Funktion

**Parameter und Ablauf:**

- id – gespeichert serial. Exists prüft vor GetX/GetY, ob ein Objekt vorhanden ist. Gespeicherte und aktuelle Koordinaten können abweichen. Mit serial=0 gibt das Beispiel den ausgewählten Punkt aus, aber 0 selbst beweist nicht, dass der Punkt ausgewählt wurde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lasttarget-3-vollständiger-helfer-readtargetvalue--skriptklasse"></a>
#### 3. Vollständiger Helfer ReadTargetValue – Skriptklasse

**Parameter und Ablauf:**

- Minimum/Maximum gibt den akzeptablen Bereich des Assistentenergebnisses an, nicht die API-Parameter. Der Assistent ist vollständig definiert; -1 ist ein eigenes Zeichen dafür, dass der Wert außerhalb des Bereichs liegt. Für ID speichert die Prüfung alle serial ungleich Null, einschließlich des höchstwertigen Bits, anstelle des Bereichs.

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
        var value = ReadTargetValue();
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue()
    {
        var value = UO.LastTarget();
        if (Truth(value == 0))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-lasttargetx"></a>
## UO.LastTargetX

[Українська](UO-Topic-targeting#uo-lasttargetx) · [Русский](RU-UO-Topic-targeting#uo-lasttargetx) · [English](EN-UO-Topic-targeting#uo-lasttargetx) · [Deutsch](DE-UO-Topic-targeting#uo-lasttargetx) · [Français](FR-UO-Topic-targeting#uo-lasttargetx) · [Italiano](IT-UO-Topic-targeting#uo-lasttargetx) · [Español](ES-UO-Topic-targeting#uo-lasttargetx) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-lasttargetx) · [日本語](JA-UO-Topic-targeting#uo-lasttargetx) · [한국어](KO-UO-Topic-targeting#uo-lasttargetx)

<a name="uo-lasttargetx-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.LastTargetX();
```

Liest die X-Koordinate, die bei der letzten Auswahl des Ziels gespeichert wurde.

<a name="uo-lasttargetx-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-lasttargetx-rückgabewert"></a>
### Rückgabewert

int ist die gespeicherte X-Koordinate, kein Bildschirmpixel. Vorher/nachher Löschen oder für ein unbekanntes Objekt – 0; die reale Koordinate 0 ist ebenfalls akzeptabel. Ist nicht bool. Für Erde/Statik funktioniert es auch mit LastTarget()=0.

<a name="uo-lasttargetx-verhalten"></a>
### Verhalten

- Keine Parameter. Schaltet das Visier nicht ein, wählt kein neues Ziel aus, greift nicht an und sendet keine Pakete. LastTarget unterscheidet sich von LastAttack und LastStatus. Die normale Wahl self ersetzt nicht das letzte Ziel; ein explizites ClientMarkChar kann es ändern.
- Bei SetEntity bleibt die bekannte Entity.X/Y erhalten; Bei einem Artikel in einem Container könnten dies die Koordinaten des Inhalts sein. SetLand/SetStatic speichert die Welt X/Y des ausgewählten Punktes. Eine spätere Bewegung/Entfernung des Objekts verändert die gespeicherten Koordinaten nicht. Für die aktuelle Position verwenden Sie GetX/GetY(serial).
- Klare und klare Aufzeichnung, auch beim Speichern von Skripten. Das unbekannte serial erbt in einer expliziten Einstellung nicht das vorherige X/Y: Sie werden zu 0. Dies garantiert nicht, dass das Ziel auf dem Server vorhanden ist.
- Das Lesen von serial und X/Y durch separate Befehle ist nicht atomar. Für das Zielobjekt LastTile speichert das Netzwerk X/Y=65535; Dies ist keine gespeicherte Objektposition. Für Erde/statisch LastTile(1)/(2) lesen Sie die ausgewählten X/Y. lasttarget ohne Klammern ist ein integrierter Live-Wert, sofern er nicht durch eine Variable überschrieben wird.
- World.Clear-Anrufe ClearWorldState: Setzt den aktiven Rückruf, das gespeicherte Ziel und das Wiedergabepaket zurück. Ein normaler Reset speichert den Verlauf. Intern TargetLast sendet das gespeicherte Paket nur an das aktive Serverziel; Ohne Verlauf oder für einen lokalen Rückruf sendet es nichts und speichert das Ziel. Ein aktiver Client-Rückruf erhält einmal null als Stornierung: ClientTargetResponsePresent wird zu 1, wenn die Antwort leer ist. Eine abgeschlossene Auswahl wird nicht erneut benachrichtigt.

<a name="uo-lasttargetx-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-lasttargetx-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.LastTargetX();
UO.Print("LastTargetX: " + Convert.ToString(result));
```

<a name="uo-lasttargetx-1-gespeicherten-wert-lesen--direktes-skript"></a>
#### 1. Gespeicherten Wert lesen – direktes Skript

**Parameter und Ablauf:**

- value ist das einzige Ergebnis des Befehls; HEX zeigt ID, Konvertieren.ToString ist die Koordinate. Der Anruf wählt nichts aus.

```csharp
var value = UO.LastTargetX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="uo-lasttargetx-2-gespeicherte-und-aktuelle-position-vergleichen--script-funktion"></a>
#### 2. Gespeicherte und aktuelle Position vergleichen – Script-Funktion

**Parameter und Ablauf:**

- id – gespeichert serial. Exists prüft vor GetX/GetY, ob ein Objekt vorhanden ist. Gespeicherte und aktuelle Koordinaten können abweichen. Mit serial=0 gibt das Beispiel den ausgewählten Punkt aus, aber 0 selbst beweist nicht, dass der Punkt ausgewählt wurde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lasttargetx-3-vollständiger-helfer-readtargetvalue--skriptklasse"></a>
#### 3. Vollständiger Helfer ReadTargetValue – Skriptklasse

**Parameter und Ablauf:**

- Minimum/Maximum gibt den akzeptablen Bereich des Assistentenergebnisses an, nicht die API-Parameter. Der Assistent ist vollständig definiert; -1 ist ein eigenes Zeichen dafür, dass der Wert außerhalb des Bereichs liegt. Für ID speichert die Prüfung alle serial ungleich Null, einschließlich des höchstwertigen Bits, anstelle des Bereichs.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetX();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-lasttargety"></a>
## UO.LastTargetY

[Українська](UO-Topic-targeting#uo-lasttargety) · [Русский](RU-UO-Topic-targeting#uo-lasttargety) · [English](EN-UO-Topic-targeting#uo-lasttargety) · [Deutsch](DE-UO-Topic-targeting#uo-lasttargety) · [Français](FR-UO-Topic-targeting#uo-lasttargety) · [Italiano](IT-UO-Topic-targeting#uo-lasttargety) · [Español](ES-UO-Topic-targeting#uo-lasttargety) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-lasttargety) · [日本語](JA-UO-Topic-targeting#uo-lasttargety) · [한국어](KO-UO-Topic-targeting#uo-lasttargety)

<a name="uo-lasttargety-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.LastTargetY();
```

Liest die Y-Koordinate, die bei der letzten Auswahl des Ziels gespeichert wurde.

<a name="uo-lasttargety-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-lasttargety-rückgabewert"></a>
### Rückgabewert

int ist die gespeicherte Y-Koordinate, kein Bildschirmpixel. Vorher/nachher Löschen oder für ein unbekanntes Objekt – 0; die reale Koordinate 0 ist ebenfalls akzeptabel. Ist nicht bool. Für Erde/Statik funktioniert es auch mit LastTarget()=0.

<a name="uo-lasttargety-verhalten"></a>
### Verhalten

- Keine Parameter. Schaltet das Visier nicht ein, wählt kein neues Ziel aus, greift nicht an und sendet keine Pakete. LastTarget unterscheidet sich von LastAttack und LastStatus. Die normale Wahl self ersetzt nicht das letzte Ziel; ein explizites ClientMarkChar kann es ändern.
- Bei SetEntity bleibt die bekannte Entity.X/Y erhalten; Bei einem Artikel in einem Container könnten dies die Koordinaten des Inhalts sein. SetLand/SetStatic speichert die Welt X/Y des ausgewählten Punktes. Eine spätere Bewegung/Entfernung des Objekts verändert die gespeicherten Koordinaten nicht. Für die aktuelle Position verwenden Sie GetX/GetY(serial).
- Klare und klare Aufzeichnung, auch beim Speichern von Skripten. Das unbekannte serial erbt in einer expliziten Einstellung nicht das vorherige X/Y: Sie werden zu 0. Dies garantiert nicht, dass das Ziel auf dem Server vorhanden ist.
- Das Lesen von serial und X/Y durch separate Befehle ist nicht atomar. Für das Zielobjekt LastTile speichert das Netzwerk X/Y=65535; Dies ist keine gespeicherte Objektposition. Für Erde/statisch LastTile(1)/(2) lesen Sie die ausgewählten X/Y. lasttarget ohne Klammern ist ein integrierter Live-Wert, sofern er nicht durch eine Variable überschrieben wird.
- World.Clear-Anrufe ClearWorldState: Setzt den aktiven Rückruf, das gespeicherte Ziel und das Wiedergabepaket zurück. Ein normaler Reset speichert den Verlauf. Intern TargetLast sendet das gespeicherte Paket nur an das aktive Serverziel; Ohne Verlauf oder für einen lokalen Rückruf sendet es nichts und speichert das Ziel. Ein aktiver Client-Rückruf erhält einmal null als Stornierung: ClientTargetResponsePresent wird zu 1, wenn die Antwort leer ist. Eine abgeschlossene Auswahl wird nicht erneut benachrichtigt.

<a name="uo-lasttargety-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-lasttargety-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.LastTargetY();
UO.Print("LastTargetY: " + Convert.ToString(result));
```

<a name="uo-lasttargety-1-gespeicherten-wert-lesen--direktes-skript"></a>
#### 1. Gespeicherten Wert lesen – direktes Skript

**Parameter und Ablauf:**

- value ist das einzige Ergebnis des Befehls; HEX zeigt ID, Konvertieren.ToString ist die Koordinate. Der Anruf wählt nichts aus.

```csharp
var value = UO.LastTargetY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="uo-lasttargety-2-gespeicherte-und-aktuelle-position-vergleichen--script-funktion"></a>
#### 2. Gespeicherte und aktuelle Position vergleichen – Script-Funktion

**Parameter und Ablauf:**

- id – gespeichert serial. Exists prüft vor GetX/GetY, ob ein Objekt vorhanden ist. Gespeicherte und aktuelle Koordinaten können abweichen. Mit serial=0 gibt das Beispiel den ausgewählten Punkt aus, aber 0 selbst beweist nicht, dass der Punkt ausgewählt wurde.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.LastTarget();
    var x = UO.LastTargetX();
    var y = UO.LastTargetY();
    UO.Print("Saved XY: " + Convert.ToString(x) + "," + Convert.ToString(y));
    if (Truth(id != 0) && Truth(UO.Exists(id)))
    {
        UO.Print("Live XY: " + Convert.ToString(UO.GetX(id)) + "," + Convert.ToString(UO.GetY(id)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lasttargety-3-vollständiger-helfer-readtargetvalue--skriptklasse"></a>
#### 3. Vollständiger Helfer ReadTargetValue – Skriptklasse

**Parameter und Ablauf:**

- Minimum/Maximum gibt den akzeptablen Bereich des Assistentenergebnisses an, nicht die API-Parameter. Der Assistent ist vollständig definiert; -1 ist ein eigenes Zeichen dafür, dass der Wert außerhalb des Bereichs liegt. Für ID speichert die Prüfung alle serial ungleich Null, einschließlich des höchstwertigen Bits, anstelle des Bereichs.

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
        var value = ReadTargetValue(0, 65535);
        UO.Print("Checked value: " + Convert.ToString(value));
        return null;
    }

    dynamic ReadTargetValue(dynamic minimum, dynamic maximum)
    {
        var value = UO.LastTargetY();
        if (Truth(value < minimum) || Truth(value > maximum))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-lasttile"></a>
## UO.LastTile

[Українська](UO-Topic-targeting#uo-lasttile) · [Русский](RU-UO-Topic-targeting#uo-lasttile) · [English](EN-UO-Topic-targeting#uo-lasttile) · [Deutsch](DE-UO-Topic-targeting#uo-lasttile) · [Français](FR-UO-Topic-targeting#uo-lasttile) · [Italiano](IT-UO-Topic-targeting#uo-lasttile) · [Español](ES-UO-Topic-targeting#uo-lasttile) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-lasttile) · [日本語](JA-UO-Topic-targeting#uo-lasttile) · [한국어](KO-UO-Topic-targeting#uo-lasttile)

<a name="uo-lasttile-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.LastTile();
int UO.LastTile(object? arg0);
```

Liest das zuletzt gespeicherte Kachelziel.

<a name="uo-lasttile-parameter"></a>
### Parameter

- `index` - Optional int 0..3: 0=graphic, 1=X, 2=Y, 3=Z. Außerhalb des Bereichs – 0. Ohne Index wird die Zeile des gesamten Datensatzes zurückgegeben.

<a name="uo-lasttile-rückgabewert"></a>
### Rückgabewert

Ohne Argumente string „graphic X Y Z“ mit Dezimalfeldern; mit Index - int eines Feldes. Der fehlende/kurze Eintrag wird mit Nullen aufgefüllt.

<a name="uo-lasttile-verhalten"></a>
### Verhalten

- NormalizeLastTile ergänzt die fehlenden Felder auf vier. Die Zeile enthält nicht map/hue/serial. Der Wert 0 kann ein echtes graphic/Koordinate oder kein Feld bedeuten.
- Der Befehl liest nur das gespeicherte Kachelziel; erstellt kein Ziel und wählt keine neue Zelle aus. WaitTargetTile("lasttile") verwendet eine separate Datensatzpräsenzprüfung.

<a name="uo-lasttile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-lasttile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.LastTile();
UO.Print("LastTile: " + Convert.ToString(result));
```

<a name="uo-lasttile-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest das zuletzt gespeicherte Kachelziel.

```csharp
UO.Print(UO.LastTile());
```

<a name="uo-lasttile-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- NormalizeLastTile ergänzt die fehlenden Felder auf vier. Die Zeile enthält nicht map/hue/serial. Der Wert 0 kann ein echtes graphic/Koordinate oder kein Feld bedeuten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.LastTile(1));
    UO.Print(UO.LastTile(2));
    UO.Print(UO.LastTile(3));
    return null;
}
```

<a name="uo-lasttile-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der Befehl liest nur das gespeicherte Kachelziel; erstellt kein Ziel und wählt keine neue Zelle aus. WaitTargetTile("lasttile") verwendet eine separate Datensatzpräsenzprüfung.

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
        var graphic = UO.LastTile(0);
        var x = UO.LastTile(1);
        var y = UO.LastTile(2);
        var z = UO.LastTile(3);
        UO.Print(Convert.ToString(graphic) + " " + Convert.ToString(x) + " " + Convert.ToString(y) + " " + Convert.ToString(z));
        return null;
    }
}
```

---

<a name="uo-target"></a>
## UO.Target

[Українська](UO-Topic-targeting#uo-target) · [Русский](RU-UO-Topic-targeting#uo-target) · [English](EN-UO-Topic-targeting#uo-target) · [Deutsch](DE-UO-Topic-targeting#uo-target) · [Français](FR-UO-Topic-targeting#uo-target) · [Italiano](IT-UO-Topic-targeting#uo-target) · [Español](ES-UO-Topic-targeting#uo-target) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-target) · [日本語](JA-UO-Topic-targeting#uo-target) · [한국어](KO-UO-Topic-targeting#uo-target)

<a name="uo-target-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Target();
void UO.Target(object? arg0);
void UO.Target(object? arg0, object? arg1);
void UO.Target(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Storniert/setzt das erwartete Ziel oder sendet ein explizites Zielpaket.

<a name="uo-target-parameter"></a>
### Parameter

- `object` – Ein Argument: serial/alias wird durch WaitTargetObject platziert. Ohne Argumente - CancelTarget.
- `targetKey` – In den 2/7-Formen der int-Argumente der ID-Zielabfrage, normalerweise UO.TargetID(). Es wird direkt an das Paket übergeben und ist kein Tastendruck.
- `target` – Form 2: serial/alias oder „lasttile“. Form 7: serial Objekt; „ground“ hinterlässt serial=0.
- `targetType` – 7-Formular nur: Protokolltypziel, normalerweise 0-Objekt, 1-Kachel. Reduzierbar auf byte.
- `type` - 7 nur Form: graphic und Weltkoordinaten für Kachel/unbekanntes Objekt; graphic/X/Y werden auf ushort, Z auf sbyte reduziert. Ersetzt diese bei einer bekannten Entitätsbrücke durch die tatsächlichen Entitätsfelder.
- `x` - 7 nur Form: graphic und Weltkoordinaten für Kachel/unbekanntes Objekt; graphic/X/Y werden auf ushort, Z auf sbyte reduziert. Ersetzt diese bei einer bekannten Entitätsbrücke durch die tatsächlichen Entitätsfelder.
- `y` - 7 nur Form: graphic und Weltkoordinaten für Kachel/unbekanntes Objekt; graphic/X/Y werden auf ushort, Z auf sbyte reduziert. Ersetzt diese bei einer bekannten Entitätsbrücke durch die tatsächlichen Entitätsfelder.
- `z` - 7 nur Form: graphic und Weltkoordinaten für Kachel/unbekanntes Objekt; graphic/X/Y werden auf ushort, Z auf sbyte reduziert. Ersetzt diese bei einer bekannten Entitätsbrücke durch die tatsächlichen Entitätsfelder.

<a name="uo-target-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-target-verhalten"></a>
### Verhalten

- Formulare ohne/eins-Argumente gehen entlang ExecuteLegacyManualAlias und steuern die Warteschlange. Formulare 2/7 rufen Target direkt auf und senden Send_TargetObject, nicht die Warteschlange des nächsten Ziels.
- In der Form 2 übernimmt „lasttile“ das graphic/X/Y/Z der gespeicherten Zielkachel; Bei Abwesenheit wird eine Meldung angezeigt. Bei einem unbekannten Objektalias wird ebenfalls eine Meldung angezeigt. Die Form 7 mit targetType=0 versucht serial aufzulösen; andere Typen lassen serial=0.
- Bridge.Target überprüft den aktiven Cursor/die Übereinstimmung mit targetKey nicht; Übergeben Sie den Strom ID. Verwenden Sie nicht den alten Schlüssel aus der vorherigen Anfrage. Der Anruf wartet nicht darauf, vom Server angenommen zu werden.
- Explizite Formen der 2/7-Argumente senden das Paket direkt: negatives serial wird zu 0, targetKey wird zu uint reduziert; Dieser Zweig löscht nicht den lokalen Cursor/die lokale Warteschlange oder aktualisiert TicksTarget. TargetToObject/TargetToTile verwenden Sie einen anderen Weg für das aktive Ziel des Klienten.

<a name="uo-target-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-target-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Target");
UO.Target();
```

<a name="uo-target-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Storniert/setzt das erwartete Ziel oder sendet ein explizites Zielpaket.

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

<a name="uo-target-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Formulare ohne/eins-Argumente gehen entlang ExecuteLegacyManualAlias und steuern die Warteschlange. Formulare 2/7 rufen Target direkt auf und senden Send_TargetObject, nicht die Warteschlange des nächsten Ziels.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-target-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bridge.Target überprüft den aktiven Cursor/die Übereinstimmung mit targetKey nicht; Übergeben Sie den Strom ID. Verwenden Sie nicht den alten Schlüssel aus der vorherigen Anfrage. Der Anruf wartet nicht darauf, vom Server angenommen zu werden.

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-targetbyresource"></a>
## UO.TargetByResource

[Українська](UO-Topic-targeting#uo-targetbyresource) · [Русский](RU-UO-Topic-targeting#uo-targetbyresource) · [English](EN-UO-Topic-targeting#uo-targetbyresource) · [Deutsch](DE-UO-Topic-targeting#uo-targetbyresource) · [Français](FR-UO-Topic-targeting#uo-targetbyresource) · [Italiano](IT-UO-Topic-targeting#uo-targetbyresource) · [Español](ES-UO-Topic-targeting#uo-targetbyresource) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targetbyresource) · [日本語](JA-UO-Topic-targeting#uo-targetbyresource) · [한국어](KO-UO-Topic-targeting#uo-targetbyresource)

<a name="uo-targetbyresource-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.TargetByResource(object? arg0, object? arg1);
```

Sucht nach einem Gegenstand bei graphic, bereitet ein bestimmtes Ziel vor und verwendet den gefundenen Gegenstand.

<a name="uo-targetbyresource-parameter"></a>
### Parameter

- `ObjID` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `Resource` – Zu durchsuchendes Grafik-/type-Element, ResolveType zulässig; Dies ist nicht die Ressourcenfeldnummer von Pascal API.

<a name="uo-targetbyresource-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-targetbyresource-verhalten"></a>
### Verhalten

- In dieser Implementierung sucht FindType(ResolveType(Ressource), -1, 0, -1, true) nach einem Element. Wenn gefunden != 0, zuerst Bridge.WaitTargetObject(ObjID), dann Bridge.UseObject(gefunden).
- Es wurde nichts gefunden - nichts ist installiert oder verwendet. Der Befehl sendet kein separates Ressourcenzielpaket; Scope=0 wählt Gegenstände mit RootContainer=Player.Serial aus, einschließlich Inventarinhalten/Ausrüstung; recursive=true wird an Bridge übergeben, aber dieser Scope0-Zweig selbst verwendet RootContainer.

<a name="uo-targetbyresource-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-targetbyresource-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.TargetByResource");
UO.TargetByResource("self", "0x0E21");
```

<a name="uo-targetbyresource-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Sucht nach einem Gegenstand bei graphic, bereitet ein bestimmtes Ziel vor und verwendet den gefundenen Gegenstand.

```csharp
UO.TargetByResource("self", "0x0E21");
```

<a name="uo-targetbyresource-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- In dieser Implementierung sucht FindType(ResolveType(Ressource), -1, 0, -1, true) nach einem Element. Wenn gefunden != 0, zuerst Bridge.WaitTargetObject(ObjID), dann Bridge.UseObject(gefunden).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targetbyresource-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Es wurde nichts gefunden - nichts ist installiert oder verwendet. Der Befehl sendet kein separates Ressourcenzielpaket; Scope=0 wählt Gegenstände mit RootContainer=Player.Serial aus, einschließlich Inventarinhalten/Ausrüstung; recursive=true wird an Bridge übergeben, aber dieser Scope0-Zweig selbst verwendet RootContainer.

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

---

<a name="uo-targetid"></a>
## UO.TargetID

[Українська](UO-Topic-targeting#uo-targetid) · [Русский](RU-UO-Topic-targeting#uo-targetid) · [English](EN-UO-Topic-targeting#uo-targetid) · [Deutsch](DE-UO-Topic-targeting#uo-targetid) · [Français](FR-UO-Topic-targeting#uo-targetid) · [Italiano](IT-UO-Topic-targeting#uo-targetid) · [Español](ES-UO-Topic-targeting#uo-targetid) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targetid) · [日本語](JA-UO-Topic-targeting#uo-targetid) · [한국어](KO-UO-Topic-targeting#uo-targetid)

<a name="uo-targetid-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.TargetID();
```

Liest die ID des aktuellen Zielcursors.

<a name="uo-targetid-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-targetid-rückgabewert"></a>
### Rückgabewert

int - 32 Bit ID des Cursors, nicht serial des letzten Objekts. Wenn kein Cursor vorhanden ist, wird 0 zurückgegeben. Wenn das höchstwertige Bit gesetzt ist, ist int negativ; Int2Hex speichert seine Bits. Echtes cursorID=0 und lokaler Bereich können auch 0 ergeben: Überprüfen Sie TargetPresent auf Aktivität. In diesem Client wird die spezielle Nicht-Null-Ersetzung für die Null ID nicht verwendet.

<a name="uo-targetid-verhalten"></a>
### Verhalten

- LastTarget/GetSerial(„lasttarget“) beziehen sich auf das ausgewählte Objekt, TargetID bezieht sich auf die Zielanforderung. Diese Werte können nicht untereinander ersetzt werden.

<a name="uo-targetid-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-targetid-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.TargetID();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-targetid-1-drucken-sie-id-des-aktiven-cursors--direktes-skript"></a>
#### 1. Drucken Sie ID des aktiven Cursors – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.
- Mit Int2Hex können Sie alle Bits von ID sehen, einschließlich des höchstwertigen Bits.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.Print(UO.Int2Hex(UO.TargetID()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targetid-2-unterscheiden-sie-zwischen-zwei-typen-id---skriptfunktion"></a>
#### 2. Unterscheiden Sie zwischen zwei Typen ID - Skriptfunktion

**Parameter und Ablauf:**

- Cursor – ID des Visiers, object – serial des Objekts.
- In TargetToObject wird object übergeben, nicht der Cursor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cursor = UO.TargetID();
    var targetSerial = UO.GetSerial("lasttarget");
    UO.Print("Cursor: " + UO.Int2Hex(cursor));
    UO.Print("Object: " + targetSerial);
    return null;
}
```

<a name="uo-targetid-3-nach-dem-warten-prüfen--skriptklasse"></a>
#### 3. Nach dem Warten prüfen – Skriptklasse

**Parameter und Ablauf:**

- 1000 – Wartezeitüberschreitung in Millisekunden.
- Das Vorzeichen des Auftretens ist das Ergebnis WaitForTarget; Das Cursorzeichen wird hierfür nicht überprüft.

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
        if (Truth(UO.WaitForTarget(1000)))
        {
            var cursor = UO.TargetID();
            UO.Print("Request: " + UO.Int2Hex(cursor));
        }
        else
        {
            UO.Print("No cursor arrived");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-targetpresent"></a>
## UO.TargetPresent

[Українська](UO-Topic-targeting#uo-targetpresent) · [Русский](RU-UO-Topic-targeting#uo-targetpresent) · [English](EN-UO-Topic-targeting#uo-targetpresent) · [Deutsch](DE-UO-Topic-targeting#uo-targetpresent) · [Français](FR-UO-Topic-targeting#uo-targetpresent) · [Italiano](IT-UO-Topic-targeting#uo-targetpresent) · [Español](ES-UO-Topic-targeting#uo-targetpresent) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targetpresent) · [日本語](JA-UO-Topic-targeting#uo-targetpresent) · [한국어](KO-UO-Topic-targeting#uo-targetpresent)

<a name="uo-targetpresent-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.TargetPresent();
```

Prüft, ob im Client ein aktiver Zielauswahlcursor vorhanden ist.

<a name="uo-targetpresent-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-targetpresent-rückgabewert"></a>
### Rückgabewert

int 1 - TargetManager.IsTargeting installiert; 0 – kein aktiver Cursor. Dabei wird auch das lokale Rückrufziel berücksichtigt. Dies ist nicht serial oder der Warteschlangenstatus WaitTarget.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-targetpresent-verhalten"></a>
### Verhalten

- Liest den Zustand einmal; wartet nicht darauf, dass der Cursor erscheint.
- Um nach einer Spielaktion auf ein Server-Fadenkreuz zu warten, verwenden Sie WaitForTarget. Für das Ergebnis von lokal ClientRequest* - WaitForClientTargetResponse.

<a name="uo-targetpresent-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-targetpresent-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.TargetPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-targetpresent-1-status-anzeigen--direktes-skript"></a>
#### 1. Status anzeigen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.
- 1 oder 0 wird angezeigt.

```csharp
UO.Print(Convert.ToString(UO.TargetPresent()));
```

<a name="uo-targetpresent-2-offenen-cursor-abbrechen--skriptfunktion"></a>
#### 2. Offenen Cursor abbrechen – Skriptfunktion

**Parameter und Ablauf:**

- Die Bedingung wird vom aktiven Cursor überprüft.
- CancelTarget löscht in diesem Client auch vorbereitete Antworten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targetpresent-3-nach-anforderung-einer-spielaktion---szenarioklasse"></a>
#### 3. Nach Anforderung einer Spielaktion - Szenarioklasse

**Parameter und Ablauf:**

- UseSkill fordert den Skill an, WaitForTarget wartet bis 3000 ms.
- TargetToObject reagiert nur auf das aktive Serverziel; Bei einem Timeout wird die Verzweigung nicht ausgeführt.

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
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.TargetPresent()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-targettoobject"></a>
## UO.TargetToObject

[Українська](UO-Topic-targeting#uo-targettoobject) · [Русский](RU-UO-Topic-targeting#uo-targettoobject) · [English](EN-UO-Topic-targeting#uo-targettoobject) · [Deutsch](DE-UO-Topic-targeting#uo-targettoobject) · [Français](FR-UO-Topic-targeting#uo-targettoobject) · [Italiano](IT-UO-Topic-targeting#uo-targettoobject) · [Español](ES-UO-Topic-targeting#uo-targettoobject) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targettoobject) · [日本語](JA-UO-Topic-targeting#uo-targettoobject) · [한국어](KO-UO-Topic-targeting#uo-targettoobject)

<a name="uo-targettoobject-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.TargetToObject(object? arg0);
```

Reagiert sofort auf ein bereits aktives Serverzielobjekt serial.

<a name="uo-targettoobject-parameter"></a>
### Parameter

- `ObjID` – Seriennummer/ID eines Elements oder Zeichens, einer Zahl oder einer Hex-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject oder gespeicherter Name AddObject. Das ist nicht type. Bevor Sie auf ein benanntes Objekt einwirken, prüfen Sie Exists; Ein nicht aufgelöster Alias ​​ergibt serial 0.

<a name="uo-targettoobject-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

<a name="uo-targettoobject-verhalten"></a>
### Verhalten

- Ohne einen aktiven Server-Cursor erfolgt keine Aktion und es wird keine verzögerte Antwort erstellt. Zur vorbereitenden Vorbereitung verwenden Sie WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Lokale ClientRequest* und andere Callback-Sichtungen werden von diesem Befehl nicht verarbeitet.
- Der Server bestimmt, ob das Ziel gültig ist. Bei serial, der nicht über genügend Arbeitsspeicher verfügt, wird ID mit null Grafik-/Koordinatenfeldern gesendet.

<a name="uo-targettoobject-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-targettoobject-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.TargetToObject");
UO.TargetToObject("self");
```

<a name="uo-targettoobject-1-antwort-auf-open-sight--direct-script"></a>
#### 1. Antwort auf Open Sight – Direct Script

**Parameter und Ablauf:**

- Die Parameter definieren das Zeichen selbst.
- Der zukünftigen Bereichswarteschlange wird nichts hinzugefügt.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettoobject-2-zuerst-auf-sicht-warten--skriptfunktion"></a>
#### 2. Zuerst auf Sicht warten – Skriptfunktion

**Parameter und Ablauf:**

- 3000 – maximale Wartezeit in Millisekunden; Die Aktion, die die Sichtung angefordert hat, muss zuvor ausgeführt werden.
- Der Befehl wird erst aufgerufen, nachdem der Anblick erscheint; Die Spielaktion kann dann mit einem Serverausfall enden.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToObject("self");
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettoobject-3-auf-verzögerte-antwort-prüfen--skriptklasse"></a>
#### 3. Auf verzögerte Antwort prüfen – Skriptklasse

**Parameter und Ablauf:**

- CancelTarget schließt die alte Sicht und löscht die Warteschlange.
- In Ermangelung eines neuen Spielraums weckt die Herausforderung keine Vorfreude. Die Warteschlangenausgabe bleibt 0, es sei denn, ein anderes Skript hat sie geändert.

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
        UO.CancelTarget();
        UO.TargetToObject("self");
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

---

<a name="uo-targettotile"></a>
## UO.TargetToTile

[Українська](UO-Topic-targeting#uo-targettotile) · [Русский](RU-UO-Topic-targeting#uo-targettotile) · [English](EN-UO-Topic-targeting#uo-targettotile) · [Deutsch](DE-UO-Topic-targeting#uo-targettotile) · [Français](FR-UO-Topic-targeting#uo-targettotile) · [Italiano](IT-UO-Topic-targeting#uo-targettotile) · [Español](ES-UO-Topic-targeting#uo-targettotile) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targettotile) · [日本語](JA-UO-Topic-targeting#uo-targettotile) · [한국어](KO-UO-Topic-targeting#uo-targettotile)

<a name="uo-targettotile-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.TargetToTile(object? arg0, object? arg1, object? arg2, object? arg3);
```

Reagiert sofort mit Kachelkoordinaten auf ein bereits aktives Serverziel.

<a name="uo-targettotile-parameter"></a>
### Parameter

- `Tile` – Grafik/type Kachel, 0..65535, nicht serial. Null gibt ein Koordinatenziel ohne angegebene Grafik an.
- `X` – Welt-X-Koordinate auf der aktuellen Karte, 0..65535. Dies ist kein Bildschirmpixel oder eine Gump-Koordinate.
- `x` – Welt-X-Koordinate auf der aktuellen Karte, 0..65535. Dies ist kein Bildschirmpixel oder eine Gump-Koordinate.
- `Y` – Welt-Y-Koordinate auf der aktuellen Karte, 0..65535.
- `y` – Welt-Y-Koordinate auf der aktuellen Karte, 0..65535.
- `Z` – Höhe des Spielpunkts, für ein Netzwerkziel verwenden Sie -128..127. Dabei handelt es sich nicht um einen Boden oder eine Geräteschicht.
- `z` – Höhe des Spielpunkts, für ein Netzwerkziel verwenden Sie -128..127. Dabei handelt es sich nicht um einen Boden oder eine Geräteschicht.

<a name="uo-targettotile-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

<a name="uo-targettotile-verhalten"></a>
### Verhalten

- Ohne einen aktiven Server-Cursor erfolgt keine Aktion und es wird keine verzögerte Antwort erstellt. Zur vorbereitenden Vorbereitung verwenden Sie WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Lokale ClientRequest* und andere Callback-Sichtungen werden von diesem Befehl nicht verarbeitet.
- Ein Ziel mit graphic=0 erfordert ein Fadenkreuz; Das Objektvisier nimmt den Boden nicht an.

<a name="uo-targettotile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-targettotile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.TargetToTile");
UO.TargetToTile(0x0CCA, 1445, 1690, 0);
```

<a name="uo-targettotile-1-antwort-auf-open-sight--direct-script"></a>
#### 1. Antwort auf Open Sight – Direct Script

**Parameter und Ablauf:**

- Die Parameter geben ein Beispiel für einen realen Punkt: Ersetzen Sie die Koordinaten und graphic durch die gewünschten Werte.
- Der zukünftigen Bereichswarteschlange wird nichts hinzugefügt.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToTile(0x0CCA, 1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettotile-2-zuerst-auf-sicht-warten--skriptfunktion"></a>
#### 2. Zuerst auf Sicht warten – Skriptfunktion

**Parameter und Ablauf:**

- 3000 – maximale Wartezeit in Millisekunden; Die Aktion, die die Sichtung angefordert hat, muss zuvor ausgeführt werden.
- Der Befehl wird erst aufgerufen, nachdem der Anblick erscheint; Die Spielaktion kann dann mit einem Serverausfall enden.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToTile(0x0CCA, 1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettotile-3-auf-verzögerte-antwort-prüfen--skriptklasse"></a>
#### 3. Auf verzögerte Antwort prüfen – Skriptklasse

**Parameter und Ablauf:**

- CancelTarget schließt die alte Sicht und löscht die Warteschlange.
- In Ermangelung eines neuen Spielraums weckt die Herausforderung keine Vorfreude. Die Warteschlangenausgabe bleibt 0, es sei denn, ein anderes Skript hat sie geändert.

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
        UO.CancelTarget();
        UO.TargetToTile(0x0CCA, 1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

---

<a name="uo-targettoxyz"></a>
## UO.TargetToXYZ

[Українська](UO-Topic-targeting#uo-targettoxyz) · [Русский](RU-UO-Topic-targeting#uo-targettoxyz) · [English](EN-UO-Topic-targeting#uo-targettoxyz) · [Deutsch](DE-UO-Topic-targeting#uo-targettoxyz) · [Français](FR-UO-Topic-targeting#uo-targettoxyz) · [Italiano](IT-UO-Topic-targeting#uo-targettoxyz) · [Español](ES-UO-Topic-targeting#uo-targettoxyz) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targettoxyz) · [日本語](JA-UO-Topic-targeting#uo-targettoxyz) · [한국어](KO-UO-Topic-targeting#uo-targettoxyz)

<a name="uo-targettoxyz-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.TargetToXYZ(object? arg0, object? arg1, object? arg2);
```

Reagiert sofort mit Kachelkoordinaten auf ein bereits aktives Serverziel.

<a name="uo-targettoxyz-parameter"></a>
### Parameter

- `X` – Welt-X-Koordinate auf der aktuellen Karte, 0..65535. Dies ist kein Bildschirmpixel oder eine Gump-Koordinate.
- `x` – Welt-X-Koordinate auf der aktuellen Karte, 0..65535. Dies ist kein Bildschirmpixel oder eine Gump-Koordinate.
- `Y` – Welt-Y-Koordinate auf der aktuellen Karte, 0..65535.
- `y` – Welt-Y-Koordinate auf der aktuellen Karte, 0..65535.
- `Z` – Höhe des Spielpunkts, für ein Netzwerkziel verwenden Sie -128..127. Dabei handelt es sich nicht um einen Boden oder eine Geräteschicht.
- `z` – Höhe des Spielpunkts, für ein Netzwerkziel verwenden Sie -128..127. Dabei handelt es sich nicht um einen Boden oder eine Geräteschicht.

<a name="uo-targettoxyz-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

<a name="uo-targettoxyz-verhalten"></a>
### Verhalten

- Ohne einen aktiven Server-Cursor erfolgt keine Aktion und es wird keine verzögerte Antwort erstellt. Zur vorbereitenden Vorbereitung verwenden Sie WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Lokale ClientRequest* und andere Callback-Sichtungen werden von diesem Befehl nicht verarbeitet.
- Ein Ziel mit graphic=0 erfordert ein Fadenkreuz; Das Objektvisier nimmt den Boden nicht an.

<a name="uo-targettoxyz-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-targettoxyz-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.TargetToXYZ");
UO.TargetToXYZ(1445, 1690, 0);
```

<a name="uo-targettoxyz-1-antwort-auf-open-sight--direct-script"></a>
#### 1. Antwort auf Open Sight – Direct Script

**Parameter und Ablauf:**

- Die Parameter geben ein Beispiel für einen realen Punkt: Ersetzen Sie die Koordinaten und graphic durch die gewünschten Werte.
- Der zukünftigen Bereichswarteschlange wird nichts hinzugefügt.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettoxyz-2-zuerst-auf-sicht-warten--skriptfunktion"></a>
#### 2. Zuerst auf Sicht warten – Skriptfunktion

**Parameter und Ablauf:**

- 3000 – maximale Wartezeit in Millisekunden; Die Aktion, die die Sichtung angefordert hat, muss zuvor ausgeführt werden.
- Der Befehl wird erst aufgerufen, nachdem der Anblick erscheint; Die Spielaktion kann dann mit einem Serverausfall enden.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToXYZ(1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targettoxyz-3-auf-verzögerte-antwort-prüfen--skriptklasse"></a>
#### 3. Auf verzögerte Antwort prüfen – Skriptklasse

**Parameter und Ablauf:**

- CancelTarget schließt die alte Sicht und löscht die Warteschlange.
- In Ermangelung eines neuen Spielraums weckt die Herausforderung keine Vorfreude. Die Warteschlangenausgabe bleibt 0, es sei denn, ein anderes Skript hat sie geändert.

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
        UO.CancelTarget();
        UO.TargetToXYZ(1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

---

<a name="uo-targeting"></a>
## UO.Targeting

[Українська](UO-Topic-targeting#uo-targeting) · [Русский](RU-UO-Topic-targeting#uo-targeting) · [English](EN-UO-Topic-targeting#uo-targeting) · [Deutsch](DE-UO-Topic-targeting#uo-targeting) · [Français](FR-UO-Topic-targeting#uo-targeting) · [Italiano](IT-UO-Topic-targeting#uo-targeting) · [Español](ES-UO-Topic-targeting#uo-targeting) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-targeting) · [日本語](JA-UO-Topic-targeting#uo-targeting) · [한국어](KO-UO-Topic-targeting#uo-targeting)

<a name="uo-targeting-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Targeting();
```

Prüft, ob im Client ein aktiver Zielauswahlcursor vorhanden ist.

<a name="uo-targeting-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-targeting-rückgabewert"></a>
### Rückgabewert

int 1 - TargetManager.IsTargeting installiert; 0 – kein aktiver Cursor. Dabei wird auch das lokale Rückrufziel berücksichtigt. Dies ist nicht serial oder der Warteschlangenstatus WaitTarget.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-targeting-verhalten"></a>
### Verhalten

- Liest den Zustand einmal; wartet nicht darauf, dass der Cursor erscheint.
- Um nach einer Spielaktion auf ein Server-Fadenkreuz zu warten, verwenden Sie WaitForTarget. Für das Ergebnis von lokal ClientRequest* - WaitForClientTargetResponse.

<a name="uo-targeting-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-targeting-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Targeting();
UO.Print("Targeting: " + Convert.ToString(result));
```

<a name="uo-targeting-1-status-anzeigen--direktes-skript"></a>
#### 1. Status anzeigen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.
- 1 oder 0 wird angezeigt.

```csharp
UO.Print(Convert.ToString(UO.Targeting()));
```

<a name="uo-targeting-2-offenen-cursor-abbrechen--skriptfunktion"></a>
#### 2. Offenen Cursor abbrechen – Skriptfunktion

**Parameter und Ablauf:**

- Die Bedingung wird vom aktiven Cursor überprüft.
- CancelTarget löscht in diesem Client auch vorbereitete Antworten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-targeting-3-nach-anforderung-einer-spielaktion---szenarioklasse"></a>
#### 3. Nach Anforderung einer Spielaktion - Szenarioklasse

**Parameter und Ablauf:**

- UseSkill fordert den Skill an, WaitForTarget wartet bis 3000 ms.
- TargetToObject reagiert nur auf das aktive Serverziel; Bei einem Timeout wird die Verzweigung nicht ausgeführt.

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
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.Targeting()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-tickstarget"></a>
## UO.TicksTarget

[Українська](UO-Topic-targeting#uo-tickstarget) · [Русский](RU-UO-Topic-targeting#uo-tickstarget) · [English](EN-UO-Topic-targeting#uo-tickstarget) · [Deutsch](DE-UO-Topic-targeting#uo-tickstarget) · [Français](FR-UO-Topic-targeting#uo-tickstarget) · [Italiano](IT-UO-Topic-targeting#uo-tickstarget) · [Español](ES-UO-Topic-targeting#uo-tickstarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-tickstarget) · [日本語](JA-UO-Topic-targeting#uo-tickstarget) · [한국어](KO-UO-Topic-targeting#uo-tickstarget)

<a name="uo-tickstarget-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.TicksTarget();
```

Liest den letzten Bereitstellungszeitstempel des Ziels über WaitTargetObject/WaitTargetTile und deren aufrufende Shells.

<a name="uo-tickstarget-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-tickstarget-rückgabewert"></a>
### Rückgabewert

int – der Wert von UO.Timer zum Zeitpunkt der Vorbereitung, in Zehntelsekunden ab Beginn der Laufzeit. Vor dem ersten derartigen Training - 0. Dies ist eine Markierung, keine Wartezeit, keine Millisekunde und kein ID-Ziel.

<a name="uo-tickstarget-verhalten"></a>
### Verhalten

- Sofort TargetToObject/TargetToTile/TargetToXYZ Bereiten Sie die Warteschlange nicht vor und aktualisieren Sie diese Markierung nicht.
- Einige Suchbefehle geben die Antwort direkt über die Brücke weiter; TicksTarget ist nicht die universelle Zeit einer Zieländerung.

<a name="uo-tickstarget-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-tickstarget-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.TicksTarget();
UO.Print("TicksTarget: " + Convert.ToString(result));
```

<a name="uo-tickstarget-1-erinnern-sie-sich-an-den-moment-der-vorbereitung--direktes-drehbuch"></a>
#### 1. Erinnern Sie sich an den Moment der Vorbereitung – direktes Drehbuch

**Parameter und Ablauf:**

- Es gibt keine Argumente; WaitTargetSelf aktualisiert die Höhe.
- Der Stempel wird in Zehntelsekunden gemessen.

```csharp
UO.WaitTargetSelf();
var stamp = UO.TicksTarget();
UO.Print(Convert.ToString(stamp));
UO.CancelWaitTarget();
```

<a name="uo-tickstarget-2-verstrichene-zeit-berechnen--skriptfunktion"></a>
#### 2. Verstrichene Zeit berechnen – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait=250 Millisekunden.
- Aufgrund der diskreten Natur der Markierung ist die verstrichene Zeit normalerweise 2 oder 3 und nicht 250.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObject("self");
    await Delay(250);
    var elapsed = UO.Timer() - UO.TicksTarget();
    UO.Print("Tenths: " + Convert.ToString(elapsed));
    UO.CancelWaitTarget();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-tickstarget-3-stellen-sie-die-gleiche-zeit-für-die-numerische-serial--szenarioklasse-sicher"></a>
#### 3. Stellen Sie die gleiche Zeit für die numerische serial – Szenarioklasse sicher

**Parameter und Ablauf:**

- selfId - int serial deines Charakters.
- Die numerische Form aktualisiert die Markierung wie die Zeichenfolgenform; TicksTarget hat keine Parameter.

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
        var selfId = UO.Hex2Int(UO.GetSerial("self"));
        UO.WaitTargetObject(selfId);
        UO.Print(Convert.ToString(UO.TicksTarget()));
        UO.CancelWaitTarget();
        return null;
    }
}
```

---

<a name="uo-waitforclienttargetresponse"></a>
## UO.WaitForClientTargetResponse

[Українська](UO-Topic-targeting#uo-waitforclienttargetresponse) · [Русский](RU-UO-Topic-targeting#uo-waitforclienttargetresponse) · [English](EN-UO-Topic-targeting#uo-waitforclienttargetresponse) · [Deutsch](DE-UO-Topic-targeting#uo-waitforclienttargetresponse) · [Français](FR-UO-Topic-targeting#uo-waitforclienttargetresponse) · [Italiano](IT-UO-Topic-targeting#uo-waitforclienttargetresponse) · [Español](ES-UO-Topic-targeting#uo-waitforclienttargetresponse) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waitforclienttargetresponse) · [日本語](JA-UO-Topic-targeting#uo-waitforclienttargetresponse) · [한국어](KO-UO-Topic-targeting#uo-waitforclienttargetresponse)

<a name="uo-waitforclienttargetresponse-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.WaitForClientTargetResponse(object? arg0);
```

Wartet darauf, dass die lokale Auswahl ClientRequestObjectTarget/ClientRequestTileTarget abgeschlossen ist.

<a name="uo-waitforclienttargetresponse-parameter"></a>
### Parameter

- `MaxWaitTimeMS` – Maximale Zeit in Millisekunden. 0 und negative Werte ergeben einen Scheck, ohne auf unbestimmte Zeit zu warten.

<a name="uo-waitforclienttargetresponse-rückgabewert"></a>
### Rückgabewert

int 1 – Antwort wurde bereits empfangen, einschließlich Stornierung; 0 – Timeout ist abgelaufen. Überprüfen Sie für 1 weiterhin die Länge von ClientTargetResponse. Bei 0 schließt sich der Cursor selbst nicht automatisch.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-waitforclienttargetresponse-verhalten"></a>
### Verhalten

- Das Warten erfolgt im Skript-Thread in Abständen von bis zu 25 ms und wird durch Stoppen des Skripts unterbrochen.
- Ohne das vorherige ClientRequest* startet die neue Auswahl nicht.

<a name="uo-waitforclienttargetresponse-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waitforclienttargetresponse-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.WaitForClientTargetResponse(5000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-waitforclienttargetresponse-1-wählen-sie-einen-gegenstand-oder-charakter-aus--direktes-skript"></a>
#### 1. Wählen Sie einen Gegenstand oder Charakter aus – direktes Skript

**Parameter und Ablauf:**

- 5000 – Klick-Wartezeitüberschreitung in Millisekunden. Die neue Abfrage setzt das vorherige Ergebnis zurück.
- Ein Array aus fünf Feldern zeigt das ausgewählte Objekt an. Ergebnis[0] ist serial, nicht type.

```csharp
UO.ClientRequestObjectTarget();
if (Truth(UO.WaitForClientTargetResponse(5000)))
{
    var result = UO.ClientTargetResponse();
    if (Truth(ArrayLength(result) == 5))
    {
        UO.Print("Serial: " + UO.Int2Hex(result[0]));
    }
    else
    {
        UO.Print("Selection cancelled");
    }
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitforclienttargetresponse-2-lesen-sie-die-koordinaten-der-ausgewählten-kachel-aus--skriptfunktion"></a>
#### 2. Lesen Sie die Koordinaten der ausgewählten Kachel aus – Skriptfunktion

**Parameter und Ablauf:**

- Ergebnis[1] - graphic, Ergebnis[2]/[3]/[4] - X/Y/Z. Das Weltplättchen serial hat ein Ergebnis[0] gleich 0.
- Typ, Koordinaten und serial sind separate Felder. In diesem Array gibt es keinen statischen Layer-Index.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClientRequestTileTarget();
    if (Truth(UO.WaitForClientTargetResponse(5000)))
    {
        var result = UO.ClientTargetResponse();
        if (Truth(ArrayLength(result) == 5))
        {
            UO.Print("Type: " + UO.Int2Hex(result[1]));
            UO.Print(Convert.ToString(result[2]) + "," + Convert.ToString(result[3]) + "," + Convert.ToString(result[4]));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitforclienttargetresponse-3-separates-timeout-von-der-vollständigen-antwortstruktur--skriptklasse"></a>
#### 3. Separates Timeout von der vollständigen Antwortstruktur – Skriptklasse

**Parameter und Ablauf:**

- Der Timeout wird in Millisekunden angegeben. Ein erfolgreiches Warten bedeutet eine Antwort, deren Inhalt gesondert geprüft werden muss.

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
        UO.ClientRequestTileTarget();
        int ready = UO.WaitForClientTargetResponse(3000);
        if (ready == 0)
        {
            UO.CancelTarget();
            UO.Print("Selection timed out");
            return false;
        }

        var response = (object? [])UO.ClientTargetResponse();
        if (response.Length != 5)
            return false;
        UO.Print($"Tile coordinates: {response[2]}, {response[3]}, {response[4]}");
        return true;
        return null;
    }
}
```

---

<a name="uo-waitfortarget"></a>
## UO.WaitForTarget

[Українська](UO-Topic-targeting#uo-waitfortarget) · [Русский](RU-UO-Topic-targeting#uo-waitfortarget) · [English](EN-UO-Topic-targeting#uo-waitfortarget) · [Deutsch](DE-UO-Topic-targeting#uo-waitfortarget) · [Français](FR-UO-Topic-targeting#uo-waitfortarget) · [Italiano](IT-UO-Topic-targeting#uo-waitfortarget) · [Español](ES-UO-Topic-targeting#uo-waitfortarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waitfortarget) · [日本語](JA-UO-Topic-targeting#uo-waitfortarget) · [한국어](KO-UO-Topic-targeting#uo-waitfortarget)

<a name="uo-waitfortarget-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.WaitForTarget(object? arg0);
```

Wartet darauf, dass der aktive Zielcursor innerhalb des Timeouts erscheint.

<a name="uo-waitfortarget-parameter"></a>
### Parameter

- `MaxWaitTimeMS` – Maximale Wartezeit in Millisekunden. Null- und negative Werte ergeben eine sofortige Prüfung; Es ist kein endloses Warten.

<a name="uo-waitfortarget-rückgabewert"></a>
### Rückgabewert

int 1 — Der Cursor war während des Tests aktiv; 0 — Timeout ohne Cursor. Auch das lokale Rückrufziel erfüllt diesen Test. Dies ist keine Bestätigung der Verwendung des vorbereiteten Produkts WaitTarget: Die automatische Reaktion kann den Cursor bereits vor der Überprüfung aufbrauchen.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-waitfortarget-verhalten"></a>
### Verhalten

- Die Prüfung erfolgt mit Pausen von bis zu 25 ms im Skript-Thread und kann durch Stoppen unterbrochen werden.
- Die Methode selbst erstellt kein Fadenkreuz und wählt kein Ziel aus.

<a name="uo-waitfortarget-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waitfortarget-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.WaitForTarget(3000);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-waitfortarget-1-warten-sie-auf-den-fertigkeitsblick--direktes-skript"></a>
#### 1. Warten Sie auf den Fertigkeitsblick – direktes Skript

**Parameter und Ablauf:**

- MaxWaitTimeMS=3000, dann wird self ausgewählt.
- WaitTargetSelf ist nicht voreingestellt: Dieses Beispiel antwortet explizit.

```csharp
UO.UseSkill("Anatomy");
if (Truth(UO.WaitForTarget(3000)))
{
    UO.TargetToObject("self");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitfortarget-2-eine-prüfung--skriptfunktion"></a>
#### 2. Eine Prüfung – Skriptfunktion

**Parameter und Ablauf:**

- MaxWaitTimeMS=0.
- bereit - 1 oder 0; Es gibt keine lange Pause.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ready = UO.WaitForTarget(0);
    UO.Print(Convert.ToString(ready));
    return null;
}
```

<a name="uo-waitfortarget-3-timeout-behandeln--skriptklasse"></a>
#### 3. Timeout behandeln – Skriptklasse

**Parameter und Ablauf:**

- 500 – eine halbe Sekunde.
- Das Fehlen einer Sicht kann bedeuten, dass die Aktion fehlgeschlagen ist oder automatisch ausgeführt wird: Überprüfen Sie das Spielprotokoll.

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
        if (Truth(UO.WaitForTarget(500) == 0))
        {
            UO.CancelWaitTarget();
            UO.Print("Cursor did not arrive");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-waittarget"></a>
## UO.WaitTarget

[Українська](UO-Topic-targeting#uo-waittarget) · [Русский](RU-UO-Topic-targeting#uo-waittarget) · [English](EN-UO-Topic-targeting#uo-waittarget) · [Deutsch](DE-UO-Topic-targeting#uo-waittarget) · [Français](FR-UO-Topic-targeting#uo-waittarget) · [Italiano](IT-UO-Topic-targeting#uo-waittarget) · [Español](ES-UO-Topic-targeting#uo-waittarget) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittarget) · [日本語](JA-UO-Topic-targeting#uo-waittarget) · [한국어](KO-UO-Topic-targeting#uo-waittarget)

<a name="uo-waittarget-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.WaitTarget(object? arg0);
void UO.WaitTarget(object? arg0, object? arg1);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Platziert serial in der Warteschlange der nächsten Zielanforderung oder wählt mithilfe von Filtern ein Ziel aus.

<a name="uo-waittarget-parameter"></a>
### Parameter

- `target` – Positiv erlaubt serial/alias wird direkt gesetzt, andere Parameter werden ignoriert. 0 oder -1 ermöglicht die Suche; Ein weiterer numerischer Wächter löscht das nächste Ziel.
- `type` – Optional graphic/type oder Typmaske; -1 ohne Einschränkung. Benannte Typen werden durch ResolveType/ParseTypeMask aufgelöst.
- `color` - Optional hue: -1 oder 0xFFFF ohne Einschränkung.
- `distance` – Optionaler maximaler Abstand in Zellen; Der Standardwert ist GetFindDistance. Das Parsen von ResolveCompactDistance ermöglicht spezielle Werte entsprechend der Sucheinstellung.
- `notoriety` – Optionale Zahlen-/Maskenbekanntheit. Eine nicht leere Maske schränkt mobile Kandidaten ein; Ohne sie werden Mobiltelefone und world-Artikel berücksichtigt.
- `nearest` – Optional bool, Standard true: Sortiert nach Entfernung, dann serial.
- `maxZ` – Optionale maximale Bauchmuskeln (Z-selfZ), Standard GetFindVertical.

<a name="uo-waittarget-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-waittarget-verhalten"></a>
### Verhalten

- Bei der Suche werden self, serial=0, reguläre Ignorierlisten und ausgewählte benannte type-Filter ausgeschlossen; Duplikate werden entfernt. Direkt positiv serial passiert diese Filter nicht.
- Die Suche liest nur geladene Objekte. Keine Übereinstimmungen/ungültige Sentinel-Nachricht und CancelNextTarget. Eine erfolgreiche Auswahl ruft WaitTargetObject auf und aktualisiert TicksTarget. WaitTarget selbst verwendet das Element nicht, öffnet das Ziel nicht und wartet nicht darauf, dass der Server es verarbeitet.

<a name="uo-waittarget-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waittarget-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.WaitTarget");
UO.WaitTarget("self");
```

<a name="uo-waittarget-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Platziert serial in der Warteschlange der nächsten Zielanforderung oder wählt mithilfe von Filtern ein Ziel aus.

```csharp
UO.WaitTarget("self");
```

<a name="uo-waittarget-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bei der Suche werden self, serial=0, reguläre Ignorierlisten und ausgewählte benannte type-Filter ausgeschlossen; Duplikate werden entfernt. Direkt positiv serial passiert diese Filter nicht.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTarget(0, -1, -1, 10, 3, true, 20);
    return null;
}
```

<a name="uo-waittarget-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die Suche liest nur geladene Objekte. Keine Übereinstimmungen/ungültige Sentinel-Nachricht und CancelNextTarget. Eine erfolgreiche Auswahl ruft WaitTargetObject auf und aktualisiert TicksTarget. WaitTarget selbst verwendet das Element nicht, öffnet das Ziel nicht und wartet nicht darauf, dass der Server es verarbeitet.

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
        UO.WaitTarget("lasttarget");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

---

<a name="uo-waittargetground"></a>
## UO.WaitTargetGround

[Українська](UO-Topic-targeting#uo-waittargetground) · [Русский](RU-UO-Topic-targeting#uo-waittargetground) · [English](EN-UO-Topic-targeting#uo-waittargetground) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetground) · [Français](FR-UO-Topic-targeting#uo-waittargetground) · [Italiano](IT-UO-Topic-targeting#uo-waittargetground) · [Español](ES-UO-Topic-targeting#uo-waittargetground) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetground) · [日本語](JA-UO-Topic-targeting#uo-waittargetground) · [한국어](KO-UO-Topic-targeting#uo-waittargetground)

<a name="uo-waittargetground-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.WaitTargetGround(object? arg0);
void UO.WaitTargetGround(object? arg0, object? arg1);
```

Sucht nach einem Element bei graphic/hue und platziert es in der Warteschlange des nächsten Ziels.

<a name="uo-waittargetground-parameter"></a>
### Parameter

- `type` – Grafik/type int, Hex-Zeichenfolge oder Satz mit dem Namen type. Dies ist kein serial-Artikel.
- `color` – Optional int hue; Standard -1 – jede Farbe.

<a name="uo-waittargetground-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-waittargetground-verhalten"></a>
### Verhalten

- Geltungsbereich: ground/Containerselektor 1 ohne rekursive Suche. Bridge.FindType gibt das gefundene serial zurück; wenn serial>0 Brücke.WaitTargetObject aufgerufen wird. Diese Methoden aktualisieren die Laufzeit TicksTarget nicht direkt.
- Kein Artikel – Nachricht und CancelNextTarget. Die Suche kann das allgemeine FindItem/FoundItems ändern; Der Befehl verwendet das gefundene Element nicht und wartet nicht auf den Cursor.

<a name="uo-waittargetground-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waittargetground-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.WaitTargetGround");
UO.WaitTargetGround("0x0E21");
```

<a name="uo-waittargetground-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Sucht nach einem Element bei graphic/hue und platziert es in der Warteschlange des nächsten Ziels.

```csharp
UO.WaitTargetGround("0x0E21");
```

<a name="uo-waittargetground-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Geltungsbereich: ground/Containerselektor 1 ohne rekursive Suche. Bridge.FindType gibt das gefundene serial zurück; wenn serial>0 Brücke.WaitTargetObject aufgerufen wird. Diese Methoden aktualisieren die Laufzeit TicksTarget nicht direkt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetGround("0x0E21", -1);
    return null;
}
```

<a name="uo-waittargetground-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Kein Artikel – Nachricht und CancelNextTarget. Die Suche kann das allgemeine FindItem/FoundItems ändern; Der Befehl verwendet das gefundene Element nicht und wartet nicht auf den Cursor.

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
        UO.WaitTargetGround("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

---

<a name="uo-waittargetlast"></a>
## UO.WaitTargetLast

[Українська](UO-Topic-targeting#uo-waittargetlast) · [Русский](RU-UO-Topic-targeting#uo-waittargetlast) · [English](EN-UO-Topic-targeting#uo-waittargetlast) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetlast) · [Français](FR-UO-Topic-targeting#uo-waittargetlast) · [Italiano](IT-UO-Topic-targeting#uo-waittargetlast) · [Español](ES-UO-Topic-targeting#uo-waittargetlast) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetlast) · [日本語](JA-UO-Topic-targeting#uo-waittargetlast) · [한국어](KO-UO-Topic-targeting#uo-waittargetlast)

<a name="uo-waittargetlast-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.WaitTargetLast();
```

Bereitet über den Alias ​​lasttarget eine Antwort an das nächste Serverziel vor.

<a name="uo-waittargetlast-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-waittargetlast-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

<a name="uo-waittargetlast-verhalten"></a>
### Verhalten

- Das Team bereitet lediglich eine Antwort vor: Es verwendet nicht den Gegenstand, die Fertigkeit oder den Zauber selbst. Das nächste Serverziel erhält das vorbereitete Ziel bei der Verarbeitung des Client-Frames.
- Aufeinanderfolgende Anrufe bilden eine gemeinsame Client-Warteschlange. Objekte und Koordinatenziele werden einzeln verarbeitet; lokale Auswahlfenster ClientRequest*/Info/container verbrauchen es nicht.
- CancelWaitTarget löscht die Warteschlange. TerminateAll reinigt es vollständig; Durch das Stoppen einer noch laufenden Prozedur werden auch die eigenen ausstehenden Antworten ungültig. Das Abschließen eines kurzen Vorgangs führt normalerweise nicht zum Abbruch des vorbereiteten Ziels.
- Das Senden einer Antwort garantiert keine Aktion auf dem Server: Es überprüft die Reichweite, die Zugänglichkeit des Objekts, die Sichtbarkeit und die Aktionsregeln. Zur Kontrolle nutzen Sie das Spielergebnis und das Protokoll.

<a name="uo-waittargetlast-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waittargetlast-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.WaitTargetLast");
UO.WaitTargetLast();
```

<a name="uo-waittargetlast-1-bereiten-sie-das-ziel-vor--direktes-skript"></a>
#### 1. Bereiten Sie das Ziel vor – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente; lasttarget wird verwendet.
- Der Befehl öffnet nicht das Visier und führt die Aktion selbst aus.

```csharp
UO.WaitTargetLast();
```

<a name="uo-waittargetlast-2-auf-vorhandensein-des-ausgewählten-objekts-prüfen--skriptfunktion"></a>
#### 2. Auf Vorhandensein des ausgewählten Objekts prüfen – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget muss für diese Fertigkeit zum geladenen Charakter aufgelöst werden.
- Die Exists-Prüfung filtert ein unbekanntes Objekt heraus; Die Wahl des Objekttyps und die Gültigkeit der Fähigkeit bleiben Skriptbedingungen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.CancelWaitTarget();
        UO.WaitTargetLast();
        UO.UseSkill("Anatomy");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waittargetlast-3-vorbereitetes-ziel-abbrechen--skriptklasse"></a>
#### 3. Vorbereitetes Ziel abbrechen – Skriptklasse

**Parameter und Ablauf:**

- IsWaitTargetActive prüft die Antwortwarteschlange.
- CancelWaitTarget hebt die Vorbereitung auf, ohne das bereits geöffnete benutzerdefinierte Fadenkreuz zu schließen.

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
        UO.WaitTargetLast();
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-waittargetobject"></a>
## UO.WaitTargetObject

[Українська](UO-Topic-targeting#uo-waittargetobject) · [Русский](RU-UO-Topic-targeting#uo-waittargetobject) · [English](EN-UO-Topic-targeting#uo-waittargetobject) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetobject) · [Français](FR-UO-Topic-targeting#uo-waittargetobject) · [Italiano](IT-UO-Topic-targeting#uo-waittargetobject) · [Español](ES-UO-Topic-targeting#uo-waittargetobject) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetobject) · [日本語](JA-UO-Topic-targeting#uo-waittargetobject) · [한국어](KO-UO-Topic-targeting#uo-waittargetobject)

<a name="uo-waittargetobject-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.WaitTargetObject(object? arg0);
void UO.WaitTargetObject(object? arg0, object? arg1);
```

Bereitet eine oder zwei aufeinanderfolgende serial-Antworten auf Server-Sichtungen vor.

<a name="uo-waittargetobject-parameter"></a>
### Parameter

- `id` – Seriennummer/ID eines Elements oder Zeichens, einer Zahl oder einer Hex-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject oder gespeicherter Name AddObject. Das ist nicht type. Bevor Sie auf ein benanntes Objekt einwirken, prüfen Sie Exists; Ein nicht aufgelöster Alias ​​ergibt serial 0. Ein einzelnes Argument spezifiziert ein Ziel. Die numerischen und Zeichenfolgenformen aktualisieren TicksTarget auf die gleiche Weise.
- `ObjID` – Seriennummer/ID eines Elements oder Zeichens, einer Zahl oder einer Hex-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject oder gespeicherter Name AddObject. Das ist nicht type. Bevor Sie auf ein benanntes Objekt einwirken, prüfen Sie Exists; Ein nicht aufgelöster Alias ​​ergibt serial 0. Ein einzelnes Argument spezifiziert ein Ziel. Die numerischen und Zeichenfolgenformen aktualisieren TicksTarget auf die gleiche Weise.
- `id1` – Seriennummer/ID eines Elements oder Zeichens, einer Zahl oder einer Hex-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject oder gespeicherter Name AddObject. Das ist nicht type. Bevor Sie auf ein benanntes Objekt einwirken, prüfen Sie Exists; Ein nicht aufgelöster Alias ​​ergibt serial 0. Das erste Ziel des Formulars besteht aus zwei Zeilen.
- `id2` – Seriennummer/ID eines Elements oder Zeichens, einer Zahl oder einer Hex-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject oder gespeicherter Name AddObject. Das ist nicht type. Bevor Sie auf ein benanntes Objekt einwirken, prüfen Sie Exists; Ein nicht aufgelöster Alias ​​ergibt serial 0. Der zweite Zweck des Formulars besteht darin, zwei Zeilen zu verwenden. gilt für den nächsten Einzelbereich.

<a name="uo-waittargetobject-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

<a name="uo-waittargetobject-verhalten"></a>
### Verhalten

- Das Team bereitet lediglich eine Antwort vor: Es verwendet nicht den Gegenstand, die Fertigkeit oder den Zauber selbst. Das nächste Serverziel erhält das vorbereitete Ziel bei der Verarbeitung des Client-Frames.
- Aufeinanderfolgende Anrufe bilden eine gemeinsame Client-Warteschlange. Objekte und Koordinatenziele werden einzeln verarbeitet; lokale Auswahlfenster ClientRequest*/Info/container verbrauchen es nicht.
- CancelWaitTarget löscht die Warteschlange. TerminateAll reinigt es vollständig; Durch das Stoppen einer noch laufenden Prozedur werden auch die eigenen ausstehenden Antworten ungültig. Das Abschließen eines kurzen Vorgangs führt normalerweise nicht zum Abbruch des vorbereiteten Ziels.
- Das Senden einer Antwort garantiert keine Aktion auf dem Server: Es überprüft die Reichweite, die Zugänglichkeit des Objekts, die Sichtbarkeit und die Aktionsregeln. Zur Kontrolle nutzen Sie das Spielergebnis und das Protokoll.

<a name="uo-waittargetobject-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waittargetobject-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.WaitTargetObject");
UO.WaitTargetObject("self");
```

<a name="uo-waittargetobject-1-wählen-sie-sich-selbst-für-eine-fertigkeit-aus--direktes-skript"></a>
#### 1. Wählen Sie sich selbst für eine Fertigkeit aus – direktes Skript

**Parameter und Ablauf:**

- id="self" - serial deines Charakters. CancelWaitTarget entfernt zuvor vorbereitete Antworten.
- UseSkill fordert eine Fertigkeit an; Sein Servervisier erhält ein vorbereitetes Ziel.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

<a name="uo-waittargetobject-2-wählen-sie-ein-bekanntes-objekt-mit-der-numerischen-serial-skriptfunktion-aus"></a>
#### 2. Wählen Sie ein bekanntes Objekt mit der numerischen serial-Skriptfunktion aus

**Parameter und Ablauf:**

- objectId – Beispiel serial: durch Ihr eigenes ersetzen. Dies ist nicht graphic/type.
- Hier wurde gerade das Ziel vorbereitet. Der nächste Schritt des Skripts sollte eine Aktion aufrufen, die tatsächlich ein Ziel erwartet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var objectId = 0x40001234;
    if (Truth(UO.Exists(objectId)))
    {
        UO.WaitTargetObject(objectId);
        UO.Print("Object target prepared");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waittargetobject-3-zwei-sehenswürdigkeiten-das-erste-objekt-und-das-zweite-objekt--die-skriptklasse"></a>
#### 3. Zwei Sehenswürdigkeiten: das erste Objekt und das zweite Objekt – die Skriptklasse

**Parameter und Ablauf:**

- Quelle und Ziel sind vordefinierte Namen AddObject. GetSerial gibt Zeilen zurück, die der Form id1/id2 entsprechen.
- Der erste Server-Anblick verwendet den ersten, der zweite den zweiten. Nur für Action mit zwei aufeinanderfolgenden Visierungen geeignet; Löschen Sie ein unnötiges zweites Ziel, bevor Sie eine weitere Aktion ausführen.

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
        var first = UO.GetSerial("source");
        var second = UO.GetSerial("destination");
        if (Truth(UO.Exists(first)) && Truth(UO.Exists(second)))
        {
            UO.CancelWaitTarget();
            UO.WaitTargetObject(first, second);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-waittargetobjecttype"></a>
## UO.WaitTargetObjectType

[Українська](UO-Topic-targeting#uo-waittargetobjecttype) · [Русский](RU-UO-Topic-targeting#uo-waittargetobjecttype) · [English](EN-UO-Topic-targeting#uo-waittargetobjecttype) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetobjecttype) · [Français](FR-UO-Topic-targeting#uo-waittargetobjecttype) · [Italiano](IT-UO-Topic-targeting#uo-waittargetobjecttype) · [Español](ES-UO-Topic-targeting#uo-waittargetobjecttype) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetobjecttype) · [日本語](JA-UO-Topic-targeting#uo-waittargetobjecttype) · [한국어](KO-UO-Topic-targeting#uo-waittargetobjecttype)

<a name="uo-waittargetobjecttype-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.WaitTargetObjectType(object? arg0, object? arg1);
void UO.WaitTargetObjectType(object? arg0, object? arg1, object? arg2);
```

Bereitet zwei aufeinanderfolgende Ziele vor: ein bestimmtes Objekt und ein gefundenes Objekt auf dem Boden.

<a name="uo-waittargetobjecttype-parameter"></a>
### Parameter

- `id` – Serielles/ID-Objekt: int, numerische/Hex-Zeichenfolge oder etablierter Alias, zum Beispiel „lasttarget“. Dies ist nicht graphic/type. Überprüfen Sie das geladene Objekt, bevor Sie Maßnahmen ergreifen.
- `type` – Grafik/type des zweiten Elements, int/hex/benannt type.
- `color` – Optionales hue des zweiten Fachs; -1 standardmäßig beliebig.

<a name="uo-waittargetobjecttype-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-waittargetobjecttype-verhalten"></a>
### Verhalten

- Ermöglicht zuerst serial bis GetObject; die zweite sucht nach FindType(type,color,1,-1,false). Wenn beide positiv sind, wird „bridge.WaitTargetObject(first,second)“ aufgerufen. Die Reihenfolge der Ziele bleibt erhalten.
- Wenn mindestens ein Ziel fehlt/nicht positiv ist – Meldung und CancelNextTarget, werden beide Ziele nicht gesetzt. Der Zweig aktualisiert TicksTarget nicht und verwendet das Element nicht.

<a name="uo-waittargetobjecttype-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waittargetobjecttype-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.WaitTargetObjectType");
UO.WaitTargetObjectType("self", "0x0E21");
```

<a name="uo-waittargetobjecttype-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Bereitet zwei aufeinanderfolgende Ziele vor: ein bestimmtes Objekt und ein gefundenes Objekt auf dem Boden.

```csharp
UO.WaitTargetObjectType("self", "0x0E21");
```

<a name="uo-waittargetobjecttype-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Ermöglicht zuerst serial bis GetObject; die zweite sucht nach FindType(type,color,1,-1,false). Wenn beide positiv sind, wird „bridge.WaitTargetObject(first,second)“ aufgerufen. Die Reihenfolge der Ziele bleibt erhalten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1);
    return null;
}
```

<a name="uo-waittargetobjecttype-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Wenn mindestens ein Ziel fehlt/nicht positiv ist – Meldung und CancelNextTarget, werden beide Ziele nicht gesetzt. Der Zweig aktualisiert TicksTarget nicht und verwendet das Element nicht.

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
        UO.WaitTargetObjectType("self", "0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

---

<a name="uo-waittargetself"></a>
## UO.WaitTargetSelf

[Українська](UO-Topic-targeting#uo-waittargetself) · [Русский](RU-UO-Topic-targeting#uo-waittargetself) · [English](EN-UO-Topic-targeting#uo-waittargetself) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetself) · [Français](FR-UO-Topic-targeting#uo-waittargetself) · [Italiano](IT-UO-Topic-targeting#uo-waittargetself) · [Español](ES-UO-Topic-targeting#uo-waittargetself) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetself) · [日本語](JA-UO-Topic-targeting#uo-waittargetself) · [한국어](KO-UO-Topic-targeting#uo-waittargetself)

<a name="uo-waittargetself-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.WaitTargetSelf();
```

Bereitet über den Alias ​​self eine Antwort an das nächste Serverziel vor.

<a name="uo-waittargetself-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-waittargetself-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

<a name="uo-waittargetself-verhalten"></a>
### Verhalten

- Das Team bereitet lediglich eine Antwort vor: Es verwendet nicht den Gegenstand, die Fertigkeit oder den Zauber selbst. Das nächste Serverziel erhält das vorbereitete Ziel bei der Verarbeitung des Client-Frames.
- Aufeinanderfolgende Anrufe bilden eine gemeinsame Client-Warteschlange. Objekte und Koordinatenziele werden einzeln verarbeitet; lokale Auswahlfenster ClientRequest*/Info/container verbrauchen es nicht.
- CancelWaitTarget löscht die Warteschlange. TerminateAll reinigt es vollständig; Durch das Stoppen einer noch laufenden Prozedur werden auch die eigenen ausstehenden Antworten ungültig. Das Abschließen eines kurzen Vorgangs führt normalerweise nicht zum Abbruch des vorbereiteten Ziels.
- Das Senden einer Antwort garantiert keine Aktion auf dem Server: Es überprüft die Reichweite, die Zugänglichkeit des Objekts, die Sichtbarkeit und die Aktionsregeln. Zur Kontrolle nutzen Sie das Spielergebnis und das Protokoll.

<a name="uo-waittargetself-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waittargetself-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.WaitTargetSelf");
UO.WaitTargetSelf();
```

<a name="uo-waittargetself-1-bereiten-sie-das-ziel-vor--direktes-skript"></a>
#### 1. Bereiten Sie das Ziel vor – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente; self wird verwendet.
- Der Befehl öffnet nicht das Visier und führt die Aktion selbst aus.

```csharp
UO.WaitTargetSelf();
```

<a name="uo-waittargetself-2-auf-vorhandensein-des-ausgewählten-objekts-prüfen--skriptfunktion"></a>
#### 2. Auf Vorhandensein des ausgewählten Objekts prüfen – Skriptfunktion

**Parameter und Ablauf:**

- self muss für diese Fertigkeit zum geladenen Charakter aufgelöst werden.
- Die Exists-Prüfung filtert ein unbekanntes Objekt heraus; Die Wahl des Objekttyps und die Gültigkeit der Fähigkeit bleiben Skriptbedingungen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("self")))
    {
        UO.CancelWaitTarget();
        UO.WaitTargetSelf();
        UO.UseSkill("Anatomy");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waittargetself-3-vorbereitetes-ziel-abbrechen--skriptklasse"></a>
#### 3. Vorbereitetes Ziel abbrechen – Skriptklasse

**Parameter und Ablauf:**

- IsWaitTargetActive prüft die Antwortwarteschlange.
- CancelWaitTarget hebt die Vorbereitung auf, ohne das bereits geöffnete benutzerdefinierte Fadenkreuz zu schließen.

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
        UO.WaitTargetSelf();
        if (Truth(UO.IsWaitTargetActive()))
        {
            UO.CancelWaitTarget();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-waittargettile"></a>
## UO.WaitTargetTile

[Українська](UO-Topic-targeting#uo-waittargettile) · [Русский](RU-UO-Topic-targeting#uo-waittargettile) · [English](EN-UO-Topic-targeting#uo-waittargettile) · [Deutsch](DE-UO-Topic-targeting#uo-waittargettile) · [Français](FR-UO-Topic-targeting#uo-waittargettile) · [Italiano](IT-UO-Topic-targeting#uo-waittargettile) · [Español](ES-UO-Topic-targeting#uo-waittargettile) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargettile) · [日本語](JA-UO-Topic-targeting#uo-waittargettile) · [한국어](KO-UO-Topic-targeting#uo-waittargettile)

<a name="uo-waittargettile-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.WaitTargetTile(object? arg0);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2);
void UO.WaitTargetTile(object? arg0, object? arg1, object? arg2, object? arg3);
```

Bereitet ein Koordinatenziel mit optionalen Kachelgrafiken vor.

<a name="uo-waittargettile-parameter"></a>
### Parameter

- `selector` – Nur in Ein-Argument-Form: die Zeichenfolge „lasttile“, die den gespeicherten Punkt wiederholt.
- `type` – Grafik/type Kachel, 0..65535, nicht serial. Null gibt ein Koordinatenziel ohne angegebene Grafik an. Präsens in Form mit vier Argumenten; in der Form x/y/z ist gleich 0.
- `X` – Welt-X-Koordinate auf der aktuellen Karte, 0..65535. Dies ist kein Bildschirmpixel oder eine Gump-Koordinate.
- `x` – Welt-X-Koordinate auf der aktuellen Karte, 0..65535. Dies ist kein Bildschirmpixel oder eine Gump-Koordinate.
- `Y` – Welt-Y-Koordinate auf der aktuellen Karte, 0..65535.
- `y` – Welt-Y-Koordinate auf der aktuellen Karte, 0..65535.
- `Z` – Höhe des Spielpunkts, für ein Netzwerkziel verwenden Sie -128..127. Dabei handelt es sich nicht um einen Boden oder eine Geräteschicht.
- `z` – Höhe des Spielpunkts, für ein Netzwerkziel verwenden Sie -128..127. Dabei handelt es sich nicht um einen Boden oder eine Geräteschicht.

<a name="uo-waittargettile-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

<a name="uo-waittargettile-verhalten"></a>
### Verhalten

- Das Team bereitet lediglich eine Antwort vor: Es verwendet nicht den Gegenstand, die Fertigkeit oder den Zauber selbst. Das nächste Serverziel erhält das vorbereitete Ziel bei der Verarbeitung des Client-Frames.
- Aufeinanderfolgende Anrufe bilden eine gemeinsame Client-Warteschlange. Objekte und Koordinatenziele werden einzeln verarbeitet; lokale Auswahlfenster ClientRequest*/Info/container verbrauchen es nicht.
- CancelWaitTarget löscht die Warteschlange. TerminateAll reinigt es vollständig; Durch das Stoppen einer noch laufenden Prozedur werden auch die eigenen ausstehenden Antworten ungültig. Das Abschließen eines kurzen Vorgangs führt normalerweise nicht zum Abbruch des vorbereiteten Ziels.
- Das Senden einer Antwort garantiert keine Aktion auf dem Server: Es überprüft die Reichweite, die Zugänglichkeit des Objekts, die Sichtbarkeit und die Aktionsregeln. Zur Kontrolle nutzen Sie das Spielergebnis und das Protokoll.

<a name="uo-waittargettile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waittargettile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.WaitTargetTile");
UO.WaitTargetTile("lasttile");
```

<a name="uo-waittargettile-1-koordinaten-ohne-graphic---direktes-skript"></a>
#### 1. Koordinaten ohne graphic - direktes Skript

**Parameter und Ablauf:**

- x=1445, y=1690, z=0; das fehlende type ist gleich 0.
- Das ist der Sinn der Welt. Der Befehl bewegt den Charakter nicht und platziert den Gegenstand nicht im Gump.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetTile(1445, 1690, 0);
```

<a name="uo-waittargettile-2-geben-sie-die-kachel-skriptfunktion-graphic-explizit-an"></a>
#### 2. Geben Sie die Kachel-Skriptfunktion graphic explizit an

**Parameter und Ablauf:**

- type=0x0CCA – Beispiel für Grafiken; Verwenden Sie das echte type der ausgewählten Kachel. x/y/z ist seine Weltposition.
- Grafik und Koordinaten müssen das gewünschte Kartenobjekt beschreiben; Der Server prüft die Gültigkeit des Ziels.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    UO.WaitTargetTile(0x0CCA, 1445, 1690, 0);
    return null;
}
```

<a name="uo-waittargettile-3-wiederholen-sie-den-gespeicherten-punkt-des-letzten-ziels--skriptklasse"></a>
#### 3. Wiederholen Sie den gespeicherten Punkt des letzten Ziels – Skriptklasse

**Parameter und Ablauf:**

- Der Selektor erlaubt nur die Zeichenfolge „lasttile“, wobei die Groß-/Kleinschreibung nicht beachtet wird. Eine andere Zeichenfolge oder Zahl in Ein-Argument-Form verursacht einen Fehler.
- Es werden die letzten Felder der Kachel in TargetManager verwendet. Vor der ersten Wahl können sie Null sein: Wählen Sie zunächst den gewünschten Punkt im Spiel aus. Mit drei oder vier Argumenten können Sie es explizit festlegen.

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
        UO.WaitTargetTile("lasttile");
        return null;
    }
}
```

---

<a name="uo-waittargettype"></a>
## UO.WaitTargetType

[Українська](UO-Topic-targeting#uo-waittargettype) · [Русский](RU-UO-Topic-targeting#uo-waittargettype) · [English](EN-UO-Topic-targeting#uo-waittargettype) · [Deutsch](DE-UO-Topic-targeting#uo-waittargettype) · [Français](FR-UO-Topic-targeting#uo-waittargettype) · [Italiano](IT-UO-Topic-targeting#uo-waittargettype) · [Español](ES-UO-Topic-targeting#uo-waittargettype) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargettype) · [日本語](JA-UO-Topic-targeting#uo-waittargettype) · [한국어](KO-UO-Topic-targeting#uo-waittargettype)

<a name="uo-waittargettype-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.WaitTargetType(object? arg0);
void UO.WaitTargetType(object? arg0, object? arg1);
```

Sucht nach einem Element bei graphic/hue und platziert es in der Warteschlange des nächsten Ziels.

<a name="uo-waittargettype-parameter"></a>
### Parameter

- `type` – Grafik/type int, Hex-Zeichenfolge oder Satz mit dem Namen type. Dies ist kein serial-Artikel.
- `color` – Optional int hue; Standard -1 – jede Farbe.

<a name="uo-waittargettype-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-waittargettype-verhalten"></a>
### Verhalten

- Geltungsbereich: Rucksack mit rekursiver Suche. Bridge.FindType gibt das gefundene serial zurück; wenn serial>0 Brücke.WaitTargetObject aufgerufen wird. Diese Methoden aktualisieren die Laufzeit TicksTarget nicht direkt.
- Kein Artikel – Nachricht und CancelNextTarget. Die Suche kann das allgemeine FindItem/FoundItems ändern; Der Befehl verwendet das gefundene Element nicht und wartet nicht auf den Cursor.

<a name="uo-waittargettype-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waittargettype-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.WaitTargetType");
UO.WaitTargetType("0x0E21");
```

<a name="uo-waittargettype-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Sucht nach einem Element bei graphic/hue und platziert es in der Warteschlange des nächsten Ziels.

```csharp
UO.WaitTargetType("0x0E21");
```

<a name="uo-waittargettype-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Geltungsbereich: Rucksack mit rekursiver Suche. Bridge.FindType gibt das gefundene serial zurück; wenn serial>0 Brücke.WaitTargetObject aufgerufen wird. Diese Methoden aktualisieren die Laufzeit TicksTarget nicht direkt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetType("0x0E21", -1);
    return null;
}
```

<a name="uo-waittargettype-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Kein Artikel – Nachricht und CancelNextTarget. Die Suche kann das allgemeine FindItem/FoundItems ändern; Der Befehl verwendet das gefundene Element nicht und wartet nicht auf den Cursor.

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
        UO.WaitTargetType("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

---

<a name="uo-waittargetxyz"></a>
## UO.WaitTargetXYZ

[Українська](UO-Topic-targeting#uo-waittargetxyz) · [Русский](RU-UO-Topic-targeting#uo-waittargetxyz) · [English](EN-UO-Topic-targeting#uo-waittargetxyz) · [Deutsch](DE-UO-Topic-targeting#uo-waittargetxyz) · [Français](FR-UO-Topic-targeting#uo-waittargetxyz) · [Italiano](IT-UO-Topic-targeting#uo-waittargetxyz) · [Español](ES-UO-Topic-targeting#uo-waittargetxyz) · [繁體中文](ZH-TW-UO-Topic-targeting#uo-waittargetxyz) · [日本語](JA-UO-Topic-targeting#uo-waittargetxyz) · [한국어](KO-UO-Topic-targeting#uo-waittargetxyz)

<a name="uo-waittargetxyz-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.WaitTargetXYZ(object? arg0, object? arg1, object? arg2);
```

Bereitet ein Koordinatenziel mit graphic=0 für die nächste Serversicht vor.

<a name="uo-waittargetxyz-parameter"></a>
### Parameter

- `X` – Welt-X-Koordinate auf der aktuellen Karte, 0..65535. Dies ist kein Bildschirmpixel oder eine Gump-Koordinate.
- `x` – Welt-X-Koordinate auf der aktuellen Karte, 0..65535. Dies ist kein Bildschirmpixel oder eine Gump-Koordinate.
- `Y` – Welt-Y-Koordinate auf der aktuellen Karte, 0..65535.
- `y` – Welt-Y-Koordinate auf der aktuellen Karte, 0..65535.
- `Z` – Höhe des Spielpunkts, für ein Netzwerkziel verwenden Sie -128..127. Dabei handelt es sich nicht um einen Boden oder eine Geräteschicht.
- `z` – Höhe des Spielpunkts, für ein Netzwerkziel verwenden Sie -128..127. Dabei handelt es sich nicht um einen Boden oder eine Geräteschicht.

<a name="uo-waittargetxyz-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; Nicht als true/false, serial oder type verwenden. Metadaten object? für kompatible Formulare ändert das tatsächliche Ergebnis nicht void.

<a name="uo-waittargetxyz-verhalten"></a>
### Verhalten

- Das Team bereitet lediglich eine Antwort vor: Es verwendet nicht den Gegenstand, die Fertigkeit oder den Zauber selbst. Das nächste Serverziel erhält das vorbereitete Ziel bei der Verarbeitung des Client-Frames.
- Aufeinanderfolgende Anrufe bilden eine gemeinsame Client-Warteschlange. Objekte und Koordinatenziele werden einzeln verarbeitet; lokale Auswahlfenster ClientRequest*/Info/container verbrauchen es nicht.
- CancelWaitTarget löscht die Warteschlange. TerminateAll reinigt es vollständig; Durch das Stoppen einer noch laufenden Prozedur werden auch die eigenen ausstehenden Antworten ungültig. Das Abschließen eines kurzen Vorgangs führt normalerweise nicht zum Abbruch des vorbereiteten Ziels.
- Das Senden einer Antwort garantiert keine Aktion auf dem Server: Es überprüft die Reichweite, die Zugänglichkeit des Objekts, die Sichtbarkeit und die Aktionsregeln. Zur Kontrolle nutzen Sie das Spielergebnis und das Protokoll.

<a name="uo-waittargetxyz-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waittargetxyz-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.WaitTargetXYZ");
UO.WaitTargetXYZ(1445, 1690, 0);
```

<a name="uo-waittargetxyz-1-geben-sie-einen-punkt-in-der-welt-an--direktes-skript"></a>
#### 1. Geben Sie einen Punkt in der Welt an – direktes Skript

**Parameter und Ablauf:**

- X=1445, Y=1690, Z=0. Grafik entspricht 0.
- Die Antwort wird gesendet, wenn das Serverkoordinatenvisier erscheint.

```csharp
UO.WaitTargetXYZ(1445, 1690, 0);
```

<a name="uo-waittargetxyz-2-punkt-unter-zeichen-verwenden--skriptfunktion"></a>
#### 2. Punkt unter Zeichen verwenden – Skriptfunktion

**Parameter und Ablauf:**

- X/Y/Z werden aus Ihrem eigenen Charakter gelesen.
- Dies ist ein Koordinatenziel, kein object-Ziel auf dem serial des Charakters. Für Letzteres benötigen Sie WaitTargetSelf.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    UO.WaitTargetXYZ(x, y, z);
    return null;
}
```

<a name="uo-waittargetxyz-3-tool-point-vorbereiten--skriptklasse"></a>
#### 3. Tool Point vorbereiten – Skriptklasse

**Parameter und Ablauf:**

- Ersetzen Sie die Koordinaten durch den Extraktionspunkt. UseType sucht im Rucksack nach einer Schaufel type=0x0F39 beliebiger Farbe.
- Wenn kein geeignetes Werkzeug verfügbar ist, entfernen Sie das Präparat über CancelWaitTarget, bevor Sie mit einer anderen Aktion fortfahren.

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
        UO.CancelWaitTarget();
        UO.WaitTargetXYZ(1445, 1690, 0);
        UO.UseType(0x0F39, -1);
        return null;
    }
}
```
