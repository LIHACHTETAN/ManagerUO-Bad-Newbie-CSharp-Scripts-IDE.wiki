[Українська](UO-Topic-gumps) · [Русский](RU-UO-Topic-gumps) · [English](EN-UO-Topic-gumps) · [Deutsch](DE-UO-Topic-gumps) · [Français](FR-UO-Topic-gumps) · [Italiano](IT-UO-Topic-gumps) · [Español](ES-UO-Topic-gumps) · [繁體中文](ZH-TW-UO-Topic-gumps) · [日本語](JA-UO-Topic-gumps) · [한국어](KO-UO-Topic-gumps)

# Gump-Fenster

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Serverfenster lesen und Antworten senden: Schaltflächen, Kontrollkästchen, Optionsfelder und Felder. ID-Fenster, serial-Eigentümer und geöffneter Fensterindex sind nicht austauschbar.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| GetGump | [UO.GetGump](DE-UO-Topic-gumps#uo-getgump) |
| GetGumpInfo | [UO.GetGumpInfo](DE-UO-Topic-gumps#uo-getgumpinfo) |
| Gump ID / Serial | [UO.GetGumpID](DE-UO-Topic-gumps#uo-getgumpid) · [UO.GetGumpSerial](DE-UO-Topic-gumps#uo-getgumpserial) |
| Text Lines | [UO.GetGumpTextLines](DE-UO-Topic-gumps#uo-getgumptextlines) · [UO.GetGumpFullLines](DE-UO-Topic-gumps#uo-getgumpfulllines) · [UO.GetGumpShortLines](DE-UO-Topic-gumps#uo-getgumpshortlines) |
| Buttons | [UO.GetGumpButtonsDescription](DE-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [UO.NumGumpButton](DE-UO-Topic-gumps#uo-numgumpbutton) |
| CheckBox | [UO.NumGumpCheckBox](DE-UO-Topic-gumps#uo-numgumpcheckbox) · [UO.GumpAutoCheckBox](DE-UO-Topic-gumps#uo-gumpautocheckbox) |
| RadioButton | [UO.NumGumpRadiobutton](DE-UO-Topic-gumps#uo-numgumpradiobutton) · [UO.GumpAutoRadiobutton](DE-UO-Topic-gumps#uo-gumpautoradiobutton) |
| TextEntry | [UO.NumGumpTextEntry](DE-UO-Topic-gumps#uo-numgumptextentry) · [UO.GumpAutoTextEntry](DE-UO-Topic-gumps#uo-gumpautotextentry) |
| WaitGump | [UO.WaitGump](DE-UO-Topic-gumps#uo-waitgump) |
| SelectGump | [UO.SelectGump](DE-UO-Topic-gumps#uo-selectgump) |
| SendGumpSelect | [UO.SendGumpSelect](DE-UO-Topic-gumps#uo-sendgumpselect) |
| Ignore Gumps | [UO.AddGumpIgnoreByID](DE-UO-Topic-gumps#uo-addgumpignorebyid) · [UO.AddGumpIgnoreBySerial](DE-UO-Topic-gumps#uo-addgumpignorebyserial) · [UO.ClearGumpsIgnore](DE-UO-Topic-gumps#uo-cleargumpsignore) |
| Close Gump | [UO.IsGumpCanBeClosed](DE-UO-Topic-gumps#uo-isgumpcanbeclosed) · [UO.CloseClientGump](DE-UO-Topic-gumps#uo-closeclientgump) · [UO.CancelGump](DE-UO-Topic-gumps#uo-cancelgump) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Gump-Informationen

[UO.GetGump](DE-UO-Topic-gumps#uo-getgump) · [UO.GetGumpID](DE-UO-Topic-gumps#uo-getgumpid) · [UO.GetGumpSerial](DE-UO-Topic-gumps#uo-getgumpserial) · [UO.GetGumpCount](DE-UO-Topic-gumps#uo-getgumpcount) · [UO.GetGumpsCount](DE-UO-Topic-gumps#uo-getgumpscount) · [UO.GetGumpInfo](DE-UO-Topic-gumps#uo-getgumpinfo) · [UO.GetGumpButtonsDescription](DE-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [UO.GetGumpFullLines](DE-UO-Topic-gumps#uo-getgumpfulllines) · [UO.GetGumpShortLines](DE-UO-Topic-gumps#uo-getgumpshortlines) · [UO.GetGumpTextLines](DE-UO-Topic-gumps#uo-getgumptextlines) · [UO.GumpObject](DE-UO-Topic-gumps#uo-gumpobject) · [UO.LastGump](DE-UO-Topic-gumps#uo-lastgump) · [UO.IsGump](DE-UO-Topic-gumps#uo-isgump) · [UO.GumpExists](DE-UO-Topic-gumps#uo-gumpexists) · [UO.IsGumpCanBeClosed](DE-UO-Topic-gumps#uo-isgumpcanbeclosed)

### Antworten

[UO.NumGumpButton](DE-UO-Topic-gumps#uo-numgumpbutton) · [UO.NumGumpCheckBox](DE-UO-Topic-gumps#uo-numgumpcheckbox) · [UO.NumGumpRadiobutton](DE-UO-Topic-gumps#uo-numgumpradiobutton) · [UO.NumGumpTextEntry](DE-UO-Topic-gumps#uo-numgumptextentry) · [UO.GumpAutoCheckBox](DE-UO-Topic-gumps#uo-gumpautocheckbox) · [UO.GumpAutoRadiobutton](DE-UO-Topic-gumps#uo-gumpautoradiobutton) · [UO.GumpAutoTextEntry](DE-UO-Topic-gumps#uo-gumpautotextentry) · [UO.WaitGump](DE-UO-Topic-gumps#uo-waitgump) · [UO.WaitGumpCheck](DE-UO-Topic-gumps#uo-waitgumpcheck) · [UO.WaitGumpEntry](DE-UO-Topic-gumps#uo-waitgumpentry) · [UO.SelectGump](DE-UO-Topic-gumps#uo-selectgump) · [UO.SendGumpSelect](DE-UO-Topic-gumps#uo-sendgumpselect) · [UO.SetGump](DE-UO-Topic-gumps#uo-setgump)

### Ignore / Schließen

[UO.AddGumpIgnoreByID](DE-UO-Topic-gumps#uo-addgumpignorebyid) · [UO.AddGumpIgnoreBySerial](DE-UO-Topic-gumps#uo-addgumpignorebyserial) · [UO.ClearGumpsIgnore](DE-UO-Topic-gumps#uo-cleargumpsignore) · [UO.CancelGump](DE-UO-Topic-gumps#uo-cancelgump) · [UO.CloseClientGump](DE-UO-Topic-gumps#uo-closeclientgump)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.GetGumpInfo

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-gumps#uo-getgumpinfo)

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.WaitGump

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-gumps#uo-waitgump)

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

## Vollständige Befehlsreferenz

---

<a name="uo-addgumpignorebyid"></a>
## UO.AddGumpIgnoreByID

[Українська](UO-Topic-gumps#uo-addgumpignorebyid) · [Русский](RU-UO-Topic-gumps#uo-addgumpignorebyid) · [English](EN-UO-Topic-gumps#uo-addgumpignorebyid) · [Deutsch](DE-UO-Topic-gumps#uo-addgumpignorebyid) · [Français](FR-UO-Topic-gumps#uo-addgumpignorebyid) · [Italiano](IT-UO-Topic-gumps#uo-addgumpignorebyid) · [Español](ES-UO-Topic-gumps#uo-addgumpignorebyid) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-addgumpignorebyid) · [日本語](JA-UO-Topic-gumps#uo-addgumpignorebyid) · [한국어](KO-UO-Topic-gumps#uo-addgumpignorebyid)

<a name="uo-addgumpignorebyid-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddGumpIgnoreByID(object? arg0);
```

Fügt den numerischen ID-Gump zur lokalen Ausnahmeliste hinzu, die von `UO.GetGumpInfo` verwendet wird.

<a name="uo-addgumpignorebyid-parameter"></a>
### Parameter

- `ID` ist ein numerischer ID-Gump, der `UO.GetGumpInfo` zurückgibt.

<a name="uo-addgumpignorebyid-rückgabewert"></a>
### Rückgabewert

`void`. Durch das Hinzufügen von ID wird das Fenster nicht geschlossen und es wird auch nicht bestätigt, dass der Server es verarbeitet hat.

<a name="uo-addgumpignorebyid-verhalten"></a>
### Verhalten

<a name="uo-addgumpignorebyid-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-addgumpignorebyid-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddGumpIgnoreByID");
UO.AddGumpIgnoreByID(123);
```

<a name="uo-addgumpignorebyid-1-beseitigen-sie-gump-mit-id-123-aus-dem-ergebnis-von-uogetgumpinfo---direktes-drehbuch"></a>
#### 1. Beseitigen Sie Gump mit ID 123 aus dem Ergebnis von UO.GetGumpInfo. - direktes Drehbuch

**Parameter und Ablauf:**

- Beseitigen Sie Gump mit ID 123 aus dem Ergebnis von UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreByID(123);
```

<a name="uo-addgumpignorebyid-2-speichern-sie-id-in-einer-variablen-bevor-sie-die-ausnahme-auslösen---skriptfunktion"></a>
#### 2. Speichern Sie ID in einer Variablen, bevor Sie die Ausnahme auslösen. - Skriptfunktion

**Parameter und Ablauf:**

- Speichern Sie ID in einer Variablen, bevor Sie die Ausnahme auslösen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ignoredId = 123;
    UO.AddGumpIgnoreByID(ignoredId);
    return null;
}
```

<a name="uo-addgumpignorebyid-3-fügen-sie-etwas-id-hinzu-jede-ausnahme-betrifft-getgumpinfo---skriptklasse"></a>
#### 3. Fügen Sie etwas ID hinzu; Jede Ausnahme betrifft GetGumpInfo. - Skriptklasse

**Parameter und Ablauf:**

- Fügen Sie etwas ID hinzu; Jede Ausnahme betrifft GetGumpInfo.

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
        UO.AddGumpIgnoreByID(123);
        UO.AddGumpIgnoreByID(456);
        return null;
    }
}
```

---

<a name="uo-addgumpignorebyserial"></a>
## UO.AddGumpIgnoreBySerial

[Українська](UO-Topic-gumps#uo-addgumpignorebyserial) · [Русский](RU-UO-Topic-gumps#uo-addgumpignorebyserial) · [English](EN-UO-Topic-gumps#uo-addgumpignorebyserial) · [Deutsch](DE-UO-Topic-gumps#uo-addgumpignorebyserial) · [Français](FR-UO-Topic-gumps#uo-addgumpignorebyserial) · [Italiano](IT-UO-Topic-gumps#uo-addgumpignorebyserial) · [Español](ES-UO-Topic-gumps#uo-addgumpignorebyserial) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-addgumpignorebyserial) · [日本語](JA-UO-Topic-gumps#uo-addgumpignorebyserial) · [한국어](KO-UO-Topic-gumps#uo-addgumpignorebyserial)

<a name="uo-addgumpignorebyserial-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddGumpIgnoreBySerial(object? arg0);
```

Fügt serial gump zur lokalen Ausnahmeliste hinzu, die von `UO.GetGumpInfo` verwendet wird.

<a name="uo-addgumpignorebyserial-parameter"></a>
### Parameter

- `Serial` ist ein numerischer serial-Gump, der `UO.GetGumpInfo` zurückgibt.

<a name="uo-addgumpignorebyserial-rückgabewert"></a>
### Rückgabewert

`void`. Durch das Hinzufügen von serial wird das Fenster nicht geschlossen und es wird auch nicht bestätigt, dass der Server es verarbeitet hat.

<a name="uo-addgumpignorebyserial-verhalten"></a>
### Verhalten

<a name="uo-addgumpignorebyserial-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-addgumpignorebyserial-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddGumpIgnoreBySerial");
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="uo-addgumpignorebyserial-1-beseitigen-sie-gummi-mit-serial-1073741824-aus-dem-ergebnis-uogetgumpinfo---direktes-drehbuch"></a>
#### 1. Beseitigen Sie Gummi mit serial 1073741824 aus dem Ergebnis UO.GetGumpInfo. - direktes Drehbuch

**Parameter und Ablauf:**

- Beseitigen Sie Gummi mit serial 1073741824 aus dem Ergebnis UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="uo-addgumpignorebyserial-2-übergeben-sie-serial-aus-der-variablen---skriptfunktion"></a>
#### 2. Übergeben Sie serial aus der Variablen. - Skriptfunktion

**Parameter und Ablauf:**

- Übergeben Sie serial aus der Variablen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ignoredSerial = 1073741824;
    UO.AddGumpIgnoreBySerial(ignoredSerial);
    return null;
}
```

<a name="uo-addgumpignorebyserial-3-eliminieren-sie-zwei-serial-gumps-aus-der-ausgabe-von-getgumpinfo---skriptklasse"></a>
#### 3. Eliminieren Sie zwei serial Gumps aus der Ausgabe von GetGumpInfo. - Skriptklasse

**Parameter und Ablauf:**

- Eliminieren Sie zwei serial Gumps aus der Ausgabe von GetGumpInfo.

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
        UO.AddGumpIgnoreBySerial(1073741824);
        UO.AddGumpIgnoreBySerial(1073741825);
        return null;
    }
}
```

---

<a name="uo-cancelgump"></a>
## UO.CancelGump

[Українська](UO-Topic-gumps#uo-cancelgump) · [Русский](RU-UO-Topic-gumps#uo-cancelgump) · [English](EN-UO-Topic-gumps#uo-cancelgump) · [Deutsch](DE-UO-Topic-gumps#uo-cancelgump) · [Français](FR-UO-Topic-gumps#uo-cancelgump) · [Italiano](IT-UO-Topic-gumps#uo-cancelgump) · [Español](ES-UO-Topic-gumps#uo-cancelgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-cancelgump) · [日本語](JA-UO-Topic-gumps#uo-cancelgump) · [한국어](KO-UO-Topic-gumps#uo-cancelgump)

<a name="uo-cancelgump-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CancelGump();
void UO.CancelGump(object? arg0);
```

Schließt den ausgewählten Server-Gump über einen kompatiblen Resolver CloseSimpleGump.

<a name="uo-cancelgump-parameter"></a>
### Parameter

- `gumpId` – Optionaler int/numerischer Wert. Der Resolver sucht zunächst nach einem passenden Server/Lokal serial und dann nach dem Server-Gump-Index. Ohne Argument wird -1 übergeben und der letzte Gump ausgewählt.

<a name="uo-cancelgump-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-cancelgump-verhalten"></a>
### Verhalten

- Ein Argument namens gumpId garantiert nicht, dass nur ID gesucht wird. CloseGumpUnsafe für Server-Gump sendet die Schaltfläche 0 und löscht dann das lokale Fenster. Wenn kein Gump gefunden wird, gibt es keine Aktion. Dies ist weder CancelMenu, noch löscht es das ausstehende WaitGump.

<a name="uo-cancelgump-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-cancelgump-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CancelGump");
UO.CancelGump();
```

<a name="uo-cancelgump-1-letzte-lücke-schließen--direktes-skript"></a>
#### 1. Letzte Lücke schließen – direktes Skript

**Parameter und Ablauf:**

- Das Formular ohne Argument wählt den neuesten verfügbaren Server-Gump aus.

```csharp
UO.CancelGump();
```

<a name="uo-cancelgump-2-gump-mit-bekannter-id-skriptfunktion-schließen"></a>
#### 2. Gump mit bekannter ID-Skriptfunktion schließen

**Parameter und Ablauf:**

- Es wird der tatsächliche ID des ersten Gumps verwendet; Die Liste kann sich zwischen Anrufen ändern.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetGumpID(0);
    if (Truth(id != 0))
    {
        UO.CancelGump(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-cancelgump-3-expliziter-letzter-index--skriptklasse"></a>
#### 3. Expliziter letzter Index – Skriptklasse

**Parameter und Ablauf:**

- Der Wert -1 wählt explizit den letzten Gump im Resolver aus.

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
        UO.CancelGump(-1);
        return null;
    }
}
```

---

<a name="uo-cleargumpsignore"></a>
## UO.ClearGumpsIgnore

[Українська](UO-Topic-gumps#uo-cleargumpsignore) · [Русский](RU-UO-Topic-gumps#uo-cleargumpsignore) · [English](EN-UO-Topic-gumps#uo-cleargumpsignore) · [Deutsch](DE-UO-Topic-gumps#uo-cleargumpsignore) · [Français](FR-UO-Topic-gumps#uo-cleargumpsignore) · [Italiano](IT-UO-Topic-gumps#uo-cleargumpsignore) · [Español](ES-UO-Topic-gumps#uo-cleargumpsignore) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-cleargumpsignore) · [日本語](JA-UO-Topic-gumps#uo-cleargumpsignore) · [한국어](KO-UO-Topic-gumps#uo-cleargumpsignore)

<a name="uo-cleargumpsignore-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClearGumpsIgnore();
```

Löscht beide Sätze der ignorierten Laufzeit von Gump ID und Gump serial.

<a name="uo-cleargumpsignore-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-cleargumpsignore-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-cleargumpsignore-verhalten"></a>
### Verhalten

- Schließt die Fenster nicht. Nach dem Löschen kann GetGumpInfo erneut einen Schnappschuss des zuvor ignorierten Gumps zurückgeben.

<a name="uo-cleargumpsignore-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-cleargumpsignore-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClearGumpsIgnore");
UO.ClearGumpsIgnore();
```

<a name="uo-cleargumpsignore-1-status-löschen--direktes-skript"></a>
#### 1. Status löschen – direktes Skript

**Parameter und Ablauf:**

- Löscht beide Sätze der ignorierten Laufzeit von Gump ID und Gump serial.

```csharp
UO.ClearGumpsIgnore();
```

<a name="uo-cleargumpsignore-2-nach-dem-setup-löschen--skriptfunktion"></a>
#### 2. Nach dem Setup löschen – Skriptfunktion

**Parameter und Ablauf:**

- Entfernen Sie die hinzugefügte Ignorierregel.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddGumpIgnoreByID(0x1234);
    UO.ClearGumpsIgnore();
    return null;
}
```

<a name="uo-cleargumpsignore-3-re-purge--skriptklasse"></a>
#### 3. Re-Purge – Skriptklasse

**Parameter und Ablauf:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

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
        UO.ClearGumpsIgnore();
        UO.ClearGumpsIgnore();
        return null;
    }
}
```

---

<a name="uo-closeclientgump"></a>
## UO.CloseClientGump

[Українська](UO-Topic-gumps#uo-closeclientgump) · [Русский](RU-UO-Topic-gumps#uo-closeclientgump) · [English](EN-UO-Topic-gumps#uo-closeclientgump) · [Deutsch](DE-UO-Topic-gumps#uo-closeclientgump) · [Français](FR-UO-Topic-gumps#uo-closeclientgump) · [Italiano](IT-UO-Topic-gumps#uo-closeclientgump) · [Español](ES-UO-Topic-gumps#uo-closeclientgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-closeclientgump) · [日本語](JA-UO-Topic-gumps#uo-closeclientgump) · [한국어](KO-UO-Topic-gumps#uo-closeclientgump)

<a name="uo-closeclientgump-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CloseClientGump(object? arg0);
```

Entfernt lokale Server-Gumps, deren ServerSerial mit dem übergebenen ID übereinstimmt.

<a name="uo-closeclientgump-parameter"></a>
### Parameter

- `ID` - int/numerisch ID Gump im Vergleich zu ServerSerial. Dies ist weder ein Listenindex noch ein lokaler serial.

<a name="uo-closeclientgump-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-closeclientgump-verhalten"></a>
### Verhalten

- Durchläuft ServerGumpsUnsafe, erstellt einen Snapshot aller Übereinstimmungen und ruft Dispose auf. Sendet die Schaltfläche 0 oder das Formularergebnis nicht an den Server. Wenn es keine Übereinstimmungen gibt, ändert sich nichts.

<a name="uo-closeclientgump-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-closeclientgump-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CloseClientGump");
UO.CloseClientGump(UO.GetGumpID(0));
```

<a name="uo-closeclientgump-1-schließen-sie-den-ersten-schritt-mit-id--direktes-skript"></a>
#### 1. Schließen Sie den ersten Schritt mit ID – direktes Skript

**Parameter und Ablauf:**

- GetGumpID stellt Server ID bereit; CloseClientGump entfernt übereinstimmende lokale Fenster.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    var id = UO.GetGumpID(0);
    UO.CloseClientGump(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeclientgump-2-id-aus-variable--skriptfunktion"></a>
#### 2. ID aus Variable – Skriptfunktion

**Parameter und Ablauf:**

- Geben Sie ID des gewünschten Server-Gumps an; Es sind keine Übereinstimmungen akzeptabel.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = 0x12345678;
    UO.CloseClientGump(id);
    return null;
}
```

<a name="uo-closeclientgump-3-reclose--skriptklasse"></a>
#### 3. Reclose – Skriptklasse

**Parameter und Ablauf:**

- Nach dem ersten Dispose findet der zweite Close das Fenster meist nicht mehr.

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
        var id = UO.GetGumpID(0);
        if (Truth(id != 0))
        {
            UO.CloseClientGump(id);
            UO.CloseClientGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getgump"></a>
## UO.GetGump

[Українська](UO-Topic-gumps#uo-getgump) · [Русский](RU-UO-Topic-gumps#uo-getgump) · [English](EN-UO-Topic-gumps#uo-getgump) · [Deutsch](DE-UO-Topic-gumps#uo-getgump) · [Français](FR-UO-Topic-gumps#uo-getgump) · [Italiano](IT-UO-Topic-gumps#uo-getgump) · [Español](ES-UO-Topic-gumps#uo-getgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgump) · [日本語](JA-UO-Topic-gumps#uo-getgump) · [한국어](KO-UO-Topic-gumps#uo-getgump)

<a name="uo-getgump-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetGump(object? arg0);
dynamic UO.GetGump(object? arg0, object? arg1);
dynamic UO.GetGump(object? arg0, object? arg1, object? arg2);
```

Liest ein Feld des ausgewählten Server-Gumps. Ermöglicht Ihnen, die Fensterauswahl explizit festzulegen.

<a name="uo-getgump-parameter"></a>
### Parameter

- `gumpId` – Optionales erstes int in den Formen (gumpId,Bezeichner) und (gumpId,Bezeichner,Schlüssel). int oder numerische Zeichenfolge: Sucht zuerst nach einer genauen GumpID/serial-Übereinstimmung, dann nach dem Index mit 0. -1 ist der von diesem Skript ausgewählte Gump, und wenn er nicht vorhanden ist, der letzte in der aktuellen Liste. Andere negative int behalten 32-Bit ID. Dies ist ein Selektor, im Gegensatz zum strikten GumpIndex in NumGump*.
- `identifier` - string Groß- und Kleinschreibung wird nicht beachtet. Alle unterstützten Werte und Ergebnistypen werden im Abschnitt „Rückgaben“ aufgeführt. Unbekannter Name gibt eine leere Zeichenfolge zurück.
- `key` – Optional int, Standard – 1. Index mit 0 für Schaltfläche/Text/object/Befehl; Dies ist keine ID-Steuerung. Ein negativer Index und außerhalb der Grenzen führen zu 0 für Schaltflächen oder einer leeren Zeichenfolge für Textfelder. Andere Bezeichner verwenden keinen Schlüssel.

<a name="uo-getgump-rückgabewert"></a>
### Rückgabewert

Die Art des Ergebnisses hängt vom Identifikator ab. int: buttonlen – Anzahl der regulären Tasten; button – ButtonID nach Indexschlüssel; textlen – Anzahl der verfügbaren Textelemente; injid – aktueller Fensterindex; antwortete – 0 (Antwortverlauf wird nicht gespeichert); inclient – ​​1 für ein gefundenes Live-Fenster, 0 falls nicht vorhanden; objectcount – Anzahl der Live-Steuerelemente, einschließlich verschachtelter. string: serial und Gumpid – Hex-Strings 0xXXXXXXXX; text – Elementtext am Indexschlüssel; object – Name des Steuerungstyps; Befehl – ​​Beschreibung des Steuerelements (Typ, Seite, ID, Koordinaten, Abmessungen und unterstützte Felder). Wenn kein Fenster vorhanden ist, ergeben numerische Bezeichner 0, Zeichenfolgenbezeichner eine leere Zeichenfolge. injid=0 ist ebenfalls ein gültiger erster Index: 0 allein beweist nicht das Fehlen eines Fensters. Dies ist kein Array oder Pascal TGumpInfo.

<a name="uo-getgump-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- SelectGump/InfoGump gibt das ausgewählte Fenster nur in der aktuellen Laufzeit an. Wenn das ausgewählte Fenster geschlossen ist, wird das letzte Element in der aktuellen Liste verwendet, das nicht unbedingt das aktuellste Element ist.
- textlen/text beziehen sich auf die verfügbaren Textsteuerelemente, nicht auf den ursprünglichen String-Pool des Serverpakets. object/Befehl bezieht sich auf den gesamten Baum der Live-Steuerelemente. Indizes aus verschiedenen Listen können nicht gemischt werden.
- Jeder Aufruf liest den aktuellen Zustand separat aus. Für übereinstimmende serial, GumpID und Listen verwenden Sie GetGumpInfo.

<a name="uo-getgump-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getgump-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetGump("gumpid");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgump-1-id-des-ausgewählten-fensters-lesen--direktskript"></a>
#### 1. ID des ausgewählten Fensters lesen – Direktskript

**Parameter und Ablauf:**

- gumpid und serial geben Strings zurück, die bereits hexadezimal formatiert sind; kein zusätzliches Hex erforderlich. Leere Zeilen bedeuten, dass beim Lesen kein Fenster vorhanden ist.

```csharp
var id = UO.GetGump("gumpid");
var serial = UO.GetGump("serial");
UO.Print(id + " / " + serial);
```

<a name="uo-getgump-2-buttonid-aufzählen--skriptfunktion"></a>
#### 2. ButtonID aufzählen – Skriptfunktion

**Parameter und Ablauf:**

- buttonlen – Anzahl der Knöpfe; i ist der Index der Zeile von 0 bis count-1. Schaltfläche – ID für Antwort, nicht für Grafiken oder Index. Wenn Sie das Fenster wechseln, lesen Sie die Liste erneut.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.GetGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgump-3-text-nach-der-auswahl-lesen--skriptklasse"></a>
#### 3. Text nach der Auswahl lesen – Skriptklasse

**Parameter und Ablauf:**

- 0x12345678 ist ein Beispiel für GumpID/serial, ersetzen Sie ID durch die gewünschte Form. text mit key=0 liest das erste verfügbare Textsteuerelement; Dies ist eine andere Liste als die Schaltfläche.
- SelectGump meldet das Fehlen des angegebenen Fensters, blockiert jedoch nicht das nachfolgende Lesen: Überprüfen Sie das zurückgegebene Gumpid bei Bedarf separat.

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.GetGump("inclient")))
        {
            var count = UO.GetGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.GetGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getgumpbuttonsdescription"></a>
## UO.GetGumpButtonsDescription

[Українська](UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Русский](RU-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [English](EN-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Français](FR-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Italiano](IT-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [Español](ES-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [日本語](JA-UO-Topic-gumps#uo-getgumpbuttonsdescription) · [한국어](KO-UO-Topic-gumps#uo-getgumpbuttonsdescription)

<a name="uo-getgumpbuttonsdescription-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetGumpButtonsDescription(object? arg0);
```

Gibt Beschreibungen der regulären Server-Gump-Schaltflächen zurück.

<a name="uo-getgumpbuttonsdescription-parameter"></a>
### Parameter

- `GumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.

<a name="uo-getgumpbuttonsdescription-rückgabewert"></a>
### Rückgabewert

Array<string> – Beschreibungen der regulären Schaltflächen. [] – ungültiger Index oder keine passenden Elemente. Der Zeilenindex beginnt mit 0; es handelt sich nicht um eine ID-Steuerung.

<a name="uo-getgumpbuttonsdescription-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Jede Zeile enthält ButtonID, Aktion, toPage und Grafiken. Optionsfelder sind keine normalen Antwortschaltflächen.
- Bei SilentMode=0 wird das nicht leere Ergebnis auch zum Textfenster hinzugefügt und dieses geöffnet. SetSilentMode(1) lässt nur die Rückgabe des Arrays zu.

<a name="uo-getgumpbuttonsdescription-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getgumpbuttonsdescription-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetGumpButtonsDescription(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpbuttonsdescription-1-lesen-sie-die-erste-zeile--direktes-skript"></a>
#### 1. Lesen Sie die erste Zeile – direktes Skript

**Parameter und Ablauf:**

- 0 – Fensterindex. ArrayLength prüft, ob eine Leitung vorhanden ist, bevor Leitungen aufgerufen werden[0].

```csharp
var lines = UO.GetGumpButtonsDescription(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpbuttonsdescription-2-durchlaufen-aller-zeilen-ohne-automatische-fensterfunktion--skriptfunktion"></a>
#### 2. Durchlaufen aller Zeilen ohne automatische Fensterfunktion – Skriptfunktion

**Parameter und Ablauf:**

- SetSilentMode(1) deaktiviert das zusätzliche Textfenster. Der explizite Print im Beispiel gibt weiterhin Zeichenfolgen aus.
- i ist der Array-Index; Entnehmen Sie ID des gewünschten Tasters/Schalters der entsprechenden Beschreibung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpButtonsDescription(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpbuttonsdescription-3-daten-des-letzten-geöffneten-serverfensters-lesen--skriptklasse"></a>
#### 3. Daten des letzten geöffneten Serverfensters lesen – Skriptklasse

**Parameter und Ablauf:**

- Der Zählerstand wird in den Index des letzten Fensters umgerechnet. Die Daten werden vom geladenen Server-Gump gelesen; Lokale Fenster sind hier nicht enthalten.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpButtonsDescription(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

---

<a name="uo-getgumpcount"></a>
## UO.GetGumpCount

[Українська](UO-Topic-gumps#uo-getgumpcount) · [Русский](RU-UO-Topic-gumps#uo-getgumpcount) · [English](EN-UO-Topic-gumps#uo-getgumpcount) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpcount) · [Français](FR-UO-Topic-gumps#uo-getgumpcount) · [Italiano](IT-UO-Topic-gumps#uo-getgumpcount) · [Español](ES-UO-Topic-gumps#uo-getgumpcount) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpcount) · [日本語](JA-UO-Topic-gumps#uo-getgumpcount) · [한국어](KO-UO-Topic-gumps#uo-getgumpcount)

<a name="uo-getgumpcount-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetGumpCount();
```

Kurzfassung GetGumpsCount: Anzahl der aktiven Server-Gumps.

<a name="uo-getgumpcount-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getgumpcount-rückgabewert"></a>
### Rückgabewert

int >= 0 — Anzahl der Fenster, nicht der Index des letzten Fensters. 0 – die Liste ist leer.

<a name="uo-getgumpcount-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.

<a name="uo-getgumpcount-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getgumpcount-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetGumpCount();
UO.Print("GetGumpCount: " + Convert.ToString(result));
```

<a name="uo-getgumpcount-1-suchen-sie-nach-serverfenstern--direktes-skript"></a>
#### 1. Suchen Sie nach Serverfenstern – direktes Skript

**Parameter und Ablauf:**

- Dies ist die Anzahl der Server-Gumps, nicht der Fensterindex; Lokaler Rucksack und Karte sind hier nicht enthalten.

```csharp
int count = UO.GetGumpCount();
UO.Print($"Active server gumps: {count}");
```

<a name="uo-getgumpcount-2-offene-fenster-ids-lesen--skriptfunktion"></a>
#### 2. Offene Fenster-IDs lesen – Skriptfunktion

**Parameter und Ablauf:**

- Indizes beginnen bei Null. Die Liste kann sich zwischen Anrufen ändern, daher wird vor dem Lesen die aktuelle Menge überprüft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int count = UO.GetGumpCount();
    for (int index = 0; index < count; index++)
    {
        if (index >= UO.GetGumpCount())
            break;
        UO.Print($"Gump {index}: ID={UO.GetGumpID(index)}, serial={UO.GetGumpSerial(index)}");
    }

    return null;
}
```

<a name="uo-getgumpcount-3-warten-sie-auf-das-zeitfenster--skriptklasse"></a>
#### 3. Warten Sie auf das Zeitfenster – Skriptklasse

**Parameter und Ablauf:**

- Die Wartezeit ist durch ein Timeout begrenzt. Das bloße Vorhandensein eines Fensters beweist nicht, dass es sich hierbei um einen notwendigen Fehler handelt; Zur Auswahl markieren Sie es ID.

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
        bool appeared = await WaitForGump(3000);
        UO.Print(appeared ? "A server gump appeared" : "No server gump within the timeout");
        return null;
    }

    async Task<bool> WaitForGump(int timeoutMs)
    {
        var timer = System.Diagnostics.Stopwatch.StartNew();
        while (timer.ElapsedMilliseconds < timeoutMs)
        {
            if (UO.GetGumpCount() > 0)
                return true;
            await WaitAsync(50);
        }

        return false;
    }
}
```

---

<a name="uo-getgumpfulllines"></a>
## UO.GetGumpFullLines

[Українська](UO-Topic-gumps#uo-getgumpfulllines) · [Русский](RU-UO-Topic-gumps#uo-getgumpfulllines) · [English](EN-UO-Topic-gumps#uo-getgumpfulllines) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpfulllines) · [Français](FR-UO-Topic-gumps#uo-getgumpfulllines) · [Italiano](IT-UO-Topic-gumps#uo-getgumpfulllines) · [Español](ES-UO-Topic-gumps#uo-getgumpfulllines) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpfulllines) · [日本語](JA-UO-Topic-gumps#uo-getgumpfulllines) · [한국어](KO-UO-Topic-gumps#uo-getgumpfulllines)

<a name="uo-getgumpfulllines-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetGumpFullLines(object? arg0);
```

Gibt Beschreibungen aller lebenden Elemente zurück, einschließlich verschachtelter Server-Gumps.

<a name="uo-getgumpfulllines-parameter"></a>
### Parameter

- `GumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.

<a name="uo-getgumpfulllines-rückgabewert"></a>
### Rückgabewert

Array<string> – Beschreibungen aller lebenden Elemente, einschließlich verschachtelter. [] – ungültiger Index oder keine passenden Elemente. Der Zeilenindex beginnt mit 0; es handelt sich nicht um eine ID-Steuerung.

<a name="uo-getgumpfulllines-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Beschreibungen des aktuellen Kontrollbaums: Typ, Seite, ID, X/Y, Größen und unterstützte Felder. Dies ist kein rohes Server-Markup-Paket.
- Bei SilentMode=0 wird das nicht leere Ergebnis auch zum Textfenster hinzugefügt und dieses geöffnet. SetSilentMode(1) lässt nur die Rückgabe des Arrays zu.

<a name="uo-getgumpfulllines-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getgumpfulllines-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetGumpFullLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpfulllines-1-lesen-sie-die-erste-zeile--direktes-skript"></a>
#### 1. Lesen Sie die erste Zeile – direktes Skript

**Parameter und Ablauf:**

- 0 – Fensterindex. ArrayLength prüft, ob eine Leitung vorhanden ist, bevor Leitungen aufgerufen werden[0].

```csharp
var lines = UO.GetGumpFullLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpfulllines-2-durchlaufen-aller-zeilen-ohne-automatische-fensterfunktion--skriptfunktion"></a>
#### 2. Durchlaufen aller Zeilen ohne automatische Fensterfunktion – Skriptfunktion

**Parameter und Ablauf:**

- SetSilentMode(1) deaktiviert das zusätzliche Textfenster. Der explizite Print im Beispiel gibt weiterhin Zeichenfolgen aus.
- i ist der Array-Index; Entnehmen Sie ID des gewünschten Tasters/Schalters der entsprechenden Beschreibung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpFullLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpfulllines-3-daten-des-letzten-geöffneten-serverfensters-lesen--skriptklasse"></a>
#### 3. Daten des letzten geöffneten Serverfensters lesen – Skriptklasse

**Parameter und Ablauf:**

- Der Zählerstand wird in den Index des letzten Fensters umgerechnet. Die Daten werden vom geladenen Server-Gump gelesen; Lokale Fenster sind hier nicht enthalten.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpFullLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

---

<a name="uo-getgumpid"></a>
## UO.GetGumpID

[Українська](UO-Topic-gumps#uo-getgumpid) · [Русский](RU-UO-Topic-gumps#uo-getgumpid) · [English](EN-UO-Topic-gumps#uo-getgumpid) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpid) · [Français](FR-UO-Topic-gumps#uo-getgumpid) · [Italiano](IT-UO-Topic-gumps#uo-getgumpid) · [Español](ES-UO-Topic-gumps#uo-getgumpid) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpid) · [日本語](JA-UO-Topic-gumps#uo-getgumpid) · [한국어](KO-UO-Topic-gumps#uo-getgumpid)

<a name="uo-getgumpid-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetGumpID(object? arg0);
```

Liest die GumpID-Fenstertyp-ID aus dem Gump-Index des Servers.

<a name="uo-getgumpid-parameter"></a>
### Parameter

- `GumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.

<a name="uo-getgumpid-rückgabewert"></a>
### Rückgabewert

int – 32-Bit-Fenstertyp-ID GumpID. 0 ist ein ungültiger Index (serial=0 kann auch im Fenster selbst vorhanden sein). Wenn das höchstwertige Bit gesetzt ist, ist int negativ: Verwenden Sie Hex(Wert) zur Anzeige. Dies ist kein type eines Themas oder ein Index.

<a name="uo-getgumpid-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Verwenden Sie für ein übereinstimmendes serial/GumpID-Paar ein GetGumpInfo: die Felder info[0] und info[1].

<a name="uo-getgumpid-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getgumpid-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetGumpID(0);
UO.Print("GetGumpID: " + Convert.ToString(result));
```

<a name="uo-getgumpid-1-id-im-hexadezimalformat-anzeigen--direktes-skript"></a>
#### 1. ID im Hexadezimalformat anzeigen – direktes Skript

**Parameter und Ablauf:**

- 0 ist der erste Index der Serverliste. Hex speichert die Bitdarstellung des negativen int.

```csharp
var value = UO.GetGumpID(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpid-2-checklistengrenze--skriptfunktion"></a>
#### 2. Checklistengrenze – Skriptfunktion

**Parameter und Ablauf:**

- Bei einer unveränderlichen Liste liegt die Anzahl nach dem letzten Index, also fehlt=0. Der letzte gültige Index ist count-1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpID(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpid-3-offenes-fenster-nach-bekannter-id-skriptklasse-finden"></a>
#### 3. Offenes Fenster nach bekannter ID-Skriptklasse finden

**Parameter und Ablauf:**

- 0x999 ist ein Beispiel für ID; Ersetzen Sie es durch das echte ID des gewünschten Fensters. Index, ID und serial Besitzer sind unterschiedliche Werte.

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
        int wantedId = 0x00000999;
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            if (UO.GetGumpID(index) == wantedId)
            {
                UO.Print($"Gump index {index}, serial {UO.GetGumpSerial(index)}");
                return index;
            }
        }

        return -1;
        return null;
    }
}
```

---

<a name="uo-getgumpinfo"></a>
## UO.GetGumpInfo

[Українська](UO-Topic-gumps#uo-getgumpinfo) · [Русский](RU-UO-Topic-gumps#uo-getgumpinfo) · [English](EN-UO-Topic-gumps#uo-getgumpinfo) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpinfo) · [Français](FR-UO-Topic-gumps#uo-getgumpinfo) · [Italiano](IT-UO-Topic-gumps#uo-getgumpinfo) · [Español](ES-UO-Topic-gumps#uo-getgumpinfo) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpinfo) · [日本語](JA-UO-Topic-gumps#uo-getgumpinfo) · [한국어](KO-UO-Topic-gumps#uo-getgumpinfo)

<a name="uo-getgumpinfo-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetGumpInfo(object? arg0);
```

Gibt eine konsistente Momentaufnahme der Bezeichner und Elemente eines einzelnen Server-Gumps zurück.

<a name="uo-getgumpinfo-parameter"></a>
### Parameter

- `GumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.

<a name="uo-getgumpinfo-rückgabewert"></a>
### Rückgabewert

Array – genau fünf Elemente: [0] int serial; [1] int GumpID; [2] Array<string> nicht leerer Texte; [3] Array<string> Beschreibungen regulärer Schaltflächen; [4] Array<string> mit Beschreibungen aller lebenden Elemente, einschließlich verschachtelter Elemente. Ein ungültiger/geschlossener oder von diesem Skript ignorierter Gump erzeugt ein leeres Array []. ID mit dem höchstwertigen Bit wird durch einen negativen int dargestellt. Ein leeres Textarray an sich bedeutet nicht, dass kein Fenster vorhanden ist.

<a name="uo-getgumpinfo-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Der gesamte Snapshot wird in einer Game-Thread-Anfrage kopiert. Durch Ändern/Schließen des Fensters nach der Rückkehr wird das gespeicherte Array nicht geändert.
- Die Beschreibung des Steuerelements gibt den Typ, die Seite, ID, X/Y und die Abmessungen an. Schaltflächen enthalten zusätzlich ButtonID, Aktion, toPage und graphic; Schalter - ID, geprüft, inaktiv/aktiv. Texte dürfen Leerzeichen und = enthalten; Die Zeichenfolge kann nicht bedingungslos durch Leerzeichen analysiert werden.
- AddGumpIgnoreByID/AddGumpIgnoreBySerial verbirgt nur das Ergebnis dieser Lesung im aktuellen Skript; ClearGumpsIgnore entfernt diese Filter. GetGumpsCount verringert sich nicht.

<a name="uo-getgumpinfo-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getgumpinfo-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetGumpInfo(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpinfo-1-lesen-sie-beide-id--direktes-skript"></a>
#### 1. Lesen Sie beide ID – direktes Skript

**Parameter und Ablauf:**

- GumpIndex=0 – der erste Server-Gump. Die Längenprüfung schützt den Zugriff auf fehlende Fensterfelder.
- info[0] – serial, info[1] – GumpID; beide gehören zur selben Aufnahme.

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpinfo-2-echte-buttonids-auflisten--skriptfunktion"></a>
#### 2. Echte ButtonIDs auflisten – Skriptfunktion

**Parameter und Ablauf:**

- info[3] – Array von Schaltflächenbeschreibungen; Das ButtonID-Feld in der Zeile gibt ID für die Antwort an. i ist nur der Zeilenindex, nicht die ButtonID.
- Optionsfelder sind Optionsfelder und erscheinen in der Info[4], nicht in der Liste der regulären Schaltflächen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.GetGumpInfo(0);
    if (Truth(ArrayLength(info) == 5))
    {
        var buttons = info[3];
        var i = 0;
        while (Truth(i < ArrayLength(buttons)))
        {
            UO.Print(buttons[i]);
            i = i + 1;
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpinfo-3-text-bis-zum-schließen-speichern--skriptklasse"></a>
#### 3. Text bis zum Schließen speichern – Skriptklasse

**Parameter und Ablauf:**

- info[2] – Kopie der Texte. Das Schließen ist nur für das nicht gesperrte Fenster NoClose zulässig.
- Beim Schließen werden gespeicherte Texte nicht gelöscht; Für ein bestehendes Fenster ist auch ein leeres Textarray akzeptabel.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var texts = info[2];
            UO.CloseSimpleGump(0);
            if (Truth(ArrayLength(texts) > 0))
            {
                UO.Print(texts[0]);
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getgumpserial"></a>
## UO.GetGumpSerial

[Українська](UO-Topic-gumps#uo-getgumpserial) · [Русский](RU-UO-Topic-gumps#uo-getgumpserial) · [English](EN-UO-Topic-gumps#uo-getgumpserial) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpserial) · [Français](FR-UO-Topic-gumps#uo-getgumpserial) · [Italiano](IT-UO-Topic-gumps#uo-getgumpserial) · [Español](ES-UO-Topic-gumps#uo-getgumpserial) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpserial) · [日本語](JA-UO-Topic-gumps#uo-getgumpserial) · [한국어](KO-UO-Topic-gumps#uo-getgumpserial)

<a name="uo-getgumpserial-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetGumpSerial(object? arg0);
```

Liest serial Instanz-/Fensterbesitzer nach Server-Gump-Index.

<a name="uo-getgumpserial-parameter"></a>
### Parameter

- `GumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.

<a name="uo-getgumpserial-rückgabewert"></a>
### Rückgabewert

int ist das 32-Bit serial der Fensterinstanz/des Fensterbesitzers. 0 ist ein ungültiger Index (serial=0 kann auch im Fenster selbst vorhanden sein). Wenn das höchstwertige Bit gesetzt ist, ist int negativ: Verwenden Sie Hex(Wert) zur Anzeige. Dies ist nicht das type des Themas und kein Index.

<a name="uo-getgumpserial-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Verwenden Sie für ein übereinstimmendes serial/GumpID-Paar ein GetGumpInfo: die Felder info[0] und info[1].

<a name="uo-getgumpserial-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getgumpserial-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetGumpSerial(0);
UO.Print("GetGumpSerial: " + Convert.ToString(result));
```

<a name="uo-getgumpserial-1-id-im-hexadezimalformat-anzeigen--direktes-skript"></a>
#### 1. ID im Hexadezimalformat anzeigen – direktes Skript

**Parameter und Ablauf:**

- 0 ist der erste Index der Serverliste. Hex speichert die Bitdarstellung des negativen int.

```csharp
var value = UO.GetGumpSerial(0);
UO.Print(Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpserial-2-checklistengrenze--skriptfunktion"></a>
#### 2. Checklistengrenze – Skriptfunktion

**Parameter und Ablauf:**

- Bei einer unveränderlichen Liste liegt die Anzahl nach dem letzten Index, also fehlt=0. Der letzte gültige Index ist count-1.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var missing = UO.GetGumpSerial(count);
    UO.Print(Hex(missing));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-getgumpserial-3-besitzer-aller-geladenen-serverfenster-anzeigen--skriptklasse"></a>
#### 3. Besitzer aller geladenen Serverfenster anzeigen – Skriptklasse

**Parameter und Ablauf:**

- Serial ist Eigentum des Serverfensters oder seines Eigentümers gemäß dem Befehlsvertrag. Es kann nicht anstelle des Gump-Index verwendet werden.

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
        int count = UO.GetGumpsCount();
        for (int index = 0; index < count; index++)
        {
            if (index >= UO.GetGumpsCount())
                break;
            int serial = UO.GetGumpSerial(index);
            UO.Print($"Window {index}: serial={UO.Int2Hex(serial)}, ID={UO.GetGumpID(index)}");
        }

        return null;
    }
}
```

---

<a name="uo-getgumpshortlines"></a>
## UO.GetGumpShortLines

[Українська](UO-Topic-gumps#uo-getgumpshortlines) · [Русский](RU-UO-Topic-gumps#uo-getgumpshortlines) · [English](EN-UO-Topic-gumps#uo-getgumpshortlines) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpshortlines) · [Français](FR-UO-Topic-gumps#uo-getgumpshortlines) · [Italiano](IT-UO-Topic-gumps#uo-getgumpshortlines) · [Español](ES-UO-Topic-gumps#uo-getgumpshortlines) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpshortlines) · [日本語](JA-UO-Topic-gumps#uo-getgumpshortlines) · [한국어](KO-UO-Topic-gumps#uo-getgumpshortlines)

<a name="uo-getgumpshortlines-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetGumpShortLines(object? arg0);
```

Gibt Beschreibungen von Textelementen und Schaltflächen des Server-Gumps zurück.

<a name="uo-getgumpshortlines-parameter"></a>
### Parameter

- `GumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.

<a name="uo-getgumpshortlines-rückgabewert"></a>
### Rückgabewert

Array<string> – Beschreibungen von Textelementen und Schaltflächen. [] – ungültiger Index oder keine passenden Elemente. Der Zeilenindex beginnt mit 0; es handelt sich nicht um eine ID-Steuerung.

<a name="uo-getgumpshortlines-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Die kurze Liste schließt Dekorationen ohne Text und ohne den Button-Typ aus; Enthält Optionsfelder.
- Bei SilentMode=0 wird das nicht leere Ergebnis auch zum Textfenster hinzugefügt und dieses geöffnet. SetSilentMode(1) lässt nur die Rückgabe des Arrays zu.

<a name="uo-getgumpshortlines-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getgumpshortlines-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetGumpShortLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumpshortlines-1-lesen-sie-die-erste-zeile--direktes-skript"></a>
#### 1. Lesen Sie die erste Zeile – direktes Skript

**Parameter und Ablauf:**

- 0 – Fensterindex. ArrayLength prüft, ob eine Leitung vorhanden ist, bevor Leitungen aufgerufen werden[0].

```csharp
var lines = UO.GetGumpShortLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpshortlines-2-durchlaufen-aller-zeilen-ohne-automatische-fensterfunktion--skriptfunktion"></a>
#### 2. Durchlaufen aller Zeilen ohne automatische Fensterfunktion – Skriptfunktion

**Parameter und Ablauf:**

- SetSilentMode(1) deaktiviert das zusätzliche Textfenster. Der explizite Print im Beispiel gibt weiterhin Zeichenfolgen aus.
- i ist der Array-Index; Entnehmen Sie ID des gewünschten Tasters/Schalters der entsprechenden Beschreibung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpShortLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpshortlines-3-daten-des-letzten-geöffneten-serverfensters-lesen--skriptklasse"></a>
#### 3. Daten des letzten geöffneten Serverfensters lesen – Skriptklasse

**Parameter und Ablauf:**

- Der Zählerstand wird in den Index des letzten Fensters umgerechnet. Die Daten werden vom geladenen Server-Gump gelesen; Lokale Fenster sind hier nicht enthalten.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpShortLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

---

<a name="uo-getgumptextlines"></a>
## UO.GetGumpTextLines

[Українська](UO-Topic-gumps#uo-getgumptextlines) · [Русский](RU-UO-Topic-gumps#uo-getgumptextlines) · [English](EN-UO-Topic-gumps#uo-getgumptextlines) · [Deutsch](DE-UO-Topic-gumps#uo-getgumptextlines) · [Français](FR-UO-Topic-gumps#uo-getgumptextlines) · [Italiano](IT-UO-Topic-gumps#uo-getgumptextlines) · [Español](ES-UO-Topic-gumps#uo-getgumptextlines) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumptextlines) · [日本語](JA-UO-Topic-gumps#uo-getgumptextlines) · [한국어](KO-UO-Topic-gumps#uo-getgumptextlines)

<a name="uo-getgumptextlines-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetGumpTextLines(object? arg0);
```

Gibt nicht leere Texte von Beschriftungen, HTML, Eingabefeldern und Beschriftungen von Server-Gump-Schaltern zurück.

<a name="uo-getgumptextlines-parameter"></a>
### Parameter

- `GumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.

<a name="uo-getgumptextlines-rückgabewert"></a>
### Rückgabewert

Array<string> – nicht leere Texte von Beschriftungen, HTML, Eingabefeldern und Schalterbeschriftungen. [] – ungültiger Index oder keine passenden Elemente. Der Zeilenindex beginnt mit 0; es handelt sich nicht um eine ID-Steuerung.

<a name="uo-getgumptextlines-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Nur Text; ButtonID, Abmessungen und Struktur sind nicht enthalten. Druckt nichts extra.
- GetGumpTextLines öffnet kein Textfenster.

<a name="uo-getgumptextlines-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getgumptextlines-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetGumpTextLines(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getgumptextlines-1-lesen-sie-die-erste-zeile--direktes-skript"></a>
#### 1. Lesen Sie die erste Zeile – direktes Skript

**Parameter und Ablauf:**

- 0 – Fensterindex. ArrayLength prüft, ob eine Leitung vorhanden ist, bevor Leitungen aufgerufen werden[0].

```csharp
var lines = UO.GetGumpTextLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumptextlines-2-durchlaufen-aller-zeilen-ohne-automatische-fensterfunktion--skriptfunktion"></a>
#### 2. Durchlaufen aller Zeilen ohne automatische Fensterfunktion – Skriptfunktion

**Parameter und Ablauf:**

- SetSilentMode(1) deaktiviert das zusätzliche Textfenster. Der explizite Print im Beispiel gibt weiterhin Zeichenfolgen aus.
- i ist der Array-Index; Entnehmen Sie ID des gewünschten Tasters/Schalters der entsprechenden Beschreibung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpTextLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumptextlines-3-daten-des-letzten-geöffneten-serverfensters-lesen--skriptklasse"></a>
#### 3. Daten des letzten geöffneten Serverfensters lesen – Skriptklasse

**Parameter und Ablauf:**

- Der Zählerstand wird in den Index des letzten Fensters umgerechnet. Die Daten werden vom geladenen Server-Gump gelesen; Lokale Fenster sind hier nicht enthalten.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpTextLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```

---

<a name="uo-getgumpscount"></a>
## UO.GetGumpsCount

[Українська](UO-Topic-gumps#uo-getgumpscount) · [Русский](RU-UO-Topic-gumps#uo-getgumpscount) · [English](EN-UO-Topic-gumps#uo-getgumpscount) · [Deutsch](DE-UO-Topic-gumps#uo-getgumpscount) · [Français](FR-UO-Topic-gumps#uo-getgumpscount) · [Italiano](IT-UO-Topic-gumps#uo-getgumpscount) · [Español](ES-UO-Topic-gumps#uo-getgumpscount) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-getgumpscount) · [日本語](JA-UO-Topic-gumps#uo-getgumpscount) · [한국어](KO-UO-Topic-gumps#uo-getgumpscount)

<a name="uo-getgumpscount-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetGumpsCount();
```

Gibt die Anzahl der aktiven Server-Gumps zurück.

<a name="uo-getgumpscount-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getgumpscount-rückgabewert"></a>
### Rückgabewert

int >= 0 — Anzahl der Fenster, nicht der Index des letzten Fensters. 0 – die Liste ist leer.

<a name="uo-getgumpscount-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.

<a name="uo-getgumpscount-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getgumpscount-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetGumpsCount();
UO.Print("GetGumpsCount: " + Convert.ToString(result));
```

<a name="uo-getgumpscount-1-suchen-sie-nach-windows-direktskripten"></a>
#### 1. Suchen Sie nach Windows-Direktskripten

**Parameter und Ablauf:**

- Es gibt keine Argumente. count=0 bedeutet, dass in der aktuellen Liste keine Serverfenster vorhanden sind.

```csharp
var count = UO.GetGumpsCount();
if (Truth(count == 0))
{
    UO.Print("No server gumps");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpscount-2-liste-id--skriptfunktion"></a>
#### 2. Liste ID – Skriptfunktion

**Parameter und Ablauf:**

- i ist der Index mit 0. Das resultierende ID identifiziert Fenstertypen und nicht Positionen in der Liste.
- Wenn sich die Fenster während des Spaziergangs ändern, muss die Liste erneut gelesen werden. count blockiert die Schnittstelle nicht.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGumpsCount();
    var i = 0;
    while (Truth(i < count))
    {
        UO.Print(Hex(UO.GetGumpID(i)));
        i = i + 1;
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getgumpscount-3-letztes-element-der-liste-lesen--skriptklasse"></a>
#### 3. Letztes Element der Liste lesen – Skriptklasse

**Parameter und Ablauf:**

- count-1 ist der letzte Index der aktuellen Liste, keine Garantie für das neueste Fenster. info ist leer, wenn das Fenster vor dem Lesen verschwunden ist.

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
        var count = UO.GetGumpsCount();
        if (Truth(count > 0))
        {
            var info = UO.GetGumpInfo(count - 1);
            UO.Print(ArrayLength(info));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gumpautocheckbox"></a>
## UO.GumpAutoCheckBox

[Українська](UO-Topic-gumps#uo-gumpautocheckbox) · [Русский](RU-UO-Topic-gumps#uo-gumpautocheckbox) · [English](EN-UO-Topic-gumps#uo-gumpautocheckbox) · [Deutsch](DE-UO-Topic-gumps#uo-gumpautocheckbox) · [Français](FR-UO-Topic-gumps#uo-gumpautocheckbox) · [Italiano](IT-UO-Topic-gumps#uo-gumpautocheckbox) · [Español](ES-UO-Topic-gumps#uo-gumpautocheckbox) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpautocheckbox) · [日本語](JA-UO-Topic-gumps#uo-gumpautocheckbox) · [한국어](KO-UO-Topic-gumps#uo-gumpautocheckbox)

<a name="uo-gumpautocheckbox-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.GumpAutoCheckBox(object? arg0, object? arg1);
```

Setzt den Wert des Elements einmal im ersten geeigneten Server-Gump; Wenn das Element noch nicht existiert, wird das Warten erspart.

<a name="uo-gumpautocheckbox-parameter"></a>
### Parameter

- `CheckBoxID` - int - genaues ID des Elements des entsprechenden Typs. Dies ist kein Index, keine GumpID und kein serial-Fenster; 0 ist das übliche ID, ohne Ersetzung des ersten Elements.
- `Value` - int - 1 aktivieren, 0 deaktivieren. Zu den numerischen Werten ungleich Null gehören auch; 0/1 werden empfohlen. Durch die Auswahl eines Optionsfelds wird die Auswahl der benachbarten Optionsfelder seiner Gruppe aufgehoben.

<a name="uo-gumpautocheckbox-rückgabewert"></a>
### Rückgabewert

void – gibt nichts zurück: weder Erfolg, noch einen neuen Wert, noch Serverbestätigung.

<a name="uo-gumpautocheckbox-verhalten"></a>
### Verhalten

- Überprüft zunächst vorhandene Fenster in der aktuellen Schnittstellenreihenfolge, dann neue oder aktualisierte Serverlayouts. Wird einmalig beim ersten Treffer des Typs und ID ausgelöst. Verwenden Sie für ein bestimmtes Fenster NumGump* mit einem Index.
- Alle ausstehenden Felder werden vor den automatischen Schaltflächenantworten angewendet. Wiederholung desselben Typs und ID in einem Skript ersetzt einen Wert, der noch nicht ausgeführt wurde. Limit – 1024 ausstehende Client-Felder; Eine Überschreitung führt zu einem Skriptfehler.
- Der normale Abschluss des Vorgangs erspart das Warten. Wenn Sie den Eigentümer oder Terminate mit seinem Namen stornieren, werden seine Wartezeiten entfernt; TerminateAll löscht alles, einschließlich derjenigen, die nach Abschluss der Verfahren übrig bleiben. Die Veränderung der Welt macht die Warteschlange frei. Erwartungen werden nicht im Profil gespeichert.

<a name="uo-gumpautocheckbox-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-gumpautocheckbox-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.GumpAutoCheckBox");
UO.GumpAutoCheckBox(33, 1);
```

<a name="uo-gumpautocheckbox-1-sofortige-befüllung--direktes-skript"></a>
#### 1. Sofortige Befüllung – direktes Skript

**Parameter und Ablauf:**

- Der erste Parameter 33 ist ein Beispiel ID des gewünschten Elements; Ersetzen Sie es durch das echte ID von InfoGump. Der zweite ist der einzustellende Wert. Wenn kein Element vorhanden ist, bleibt die Aktion ausstehend.

```csharp
UO.GumpAutoCheckBox(33, 1);
```

<a name="uo-gumpautocheckbox-2-vor-dem-öffnen-ausfüllen--skriptfunktion"></a>
#### 2. Vor dem Öffnen ausfüllen – Skriptfunktion

**Parameter und Ablauf:**

- 33 ist ID des Elements, 100 ist ein Beispiel für eine Bestätigungs-ButtonID, 0x40001234 ist serial des Objekts, das das Formular öffnet. Ersetzen Sie alle drei Werte durch Ihre eigenen. Das Feld wird vor der Antwort ausgefüllt, auch wenn das Fenster später eintrifft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoCheckBox(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-gumpautocheckbox-3-ersetzen-eines-ausstehenden-werts--skriptklasse"></a>
#### 3. Ersetzen eines ausstehenden Werts – Skriptklasse

**Parameter und Ablauf:**

- Beide Anrufe verwenden ID 33. Ist das Element noch nicht erschienen, gilt der letzte Wert. Ist das Fenster bereits geöffnet, werden beide Änderungen sofort der Reihe nach durchgeführt.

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
        UO.GumpAutoCheckBox(33, 1);
        UO.GumpAutoCheckBox(33, 0);
        return null;
    }
}
```

---

<a name="uo-gumpautoradiobutton"></a>
## UO.GumpAutoRadiobutton

[Українська](UO-Topic-gumps#uo-gumpautoradiobutton) · [Русский](RU-UO-Topic-gumps#uo-gumpautoradiobutton) · [English](EN-UO-Topic-gumps#uo-gumpautoradiobutton) · [Deutsch](DE-UO-Topic-gumps#uo-gumpautoradiobutton) · [Français](FR-UO-Topic-gumps#uo-gumpautoradiobutton) · [Italiano](IT-UO-Topic-gumps#uo-gumpautoradiobutton) · [Español](ES-UO-Topic-gumps#uo-gumpautoradiobutton) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpautoradiobutton) · [日本語](JA-UO-Topic-gumps#uo-gumpautoradiobutton) · [한국어](KO-UO-Topic-gumps#uo-gumpautoradiobutton)

<a name="uo-gumpautoradiobutton-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.GumpAutoRadiobutton(object? arg0, object? arg1);
```

Setzt den Wert des Elements einmal im ersten geeigneten Server-Gump; Wenn das Element noch nicht existiert, wird das Warten erspart.

<a name="uo-gumpautoradiobutton-parameter"></a>
### Parameter

- `RadiobuttonID` - int - genaues ID des Elements des entsprechenden Typs. Dies ist kein Index, keine GumpID und kein serial-Fenster; 0 ist das übliche ID, ohne Ersetzung des ersten Elements.
- `Value` - int - 1 aktivieren, 0 deaktivieren. Zu den numerischen Werten ungleich Null gehören auch; 0/1 werden empfohlen. Durch die Auswahl eines Optionsfelds wird die Auswahl der benachbarten Optionsfelder seiner Gruppe aufgehoben.

<a name="uo-gumpautoradiobutton-rückgabewert"></a>
### Rückgabewert

void – gibt nichts zurück: weder Erfolg, noch einen neuen Wert, noch Serverbestätigung.

<a name="uo-gumpautoradiobutton-verhalten"></a>
### Verhalten

- Überprüft zunächst vorhandene Fenster in der aktuellen Schnittstellenreihenfolge, dann neue oder aktualisierte Serverlayouts. Wird einmalig beim ersten Treffer des Typs und ID ausgelöst. Verwenden Sie für ein bestimmtes Fenster NumGump* mit einem Index.
- Alle ausstehenden Felder werden vor den automatischen Schaltflächenantworten angewendet. Wiederholung desselben Typs und ID in einem Skript ersetzt einen Wert, der noch nicht ausgeführt wurde. Limit – 1024 ausstehende Client-Felder; Eine Überschreitung führt zu einem Skriptfehler.
- Der normale Abschluss des Vorgangs erspart das Warten. Wenn Sie den Eigentümer oder Terminate mit seinem Namen stornieren, werden seine Wartezeiten entfernt; TerminateAll löscht alles, einschließlich derjenigen, die nach Abschluss der Verfahren übrig bleiben. Die Veränderung der Welt macht die Warteschlange frei. Erwartungen werden nicht im Profil gespeichert.

<a name="uo-gumpautoradiobutton-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-gumpautoradiobutton-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.GumpAutoRadiobutton");
UO.GumpAutoRadiobutton(33, 1);
```

<a name="uo-gumpautoradiobutton-1-sofortige-befüllung--direktes-skript"></a>
#### 1. Sofortige Befüllung – direktes Skript

**Parameter und Ablauf:**

- Der erste Parameter 33 ist ein Beispiel ID des gewünschten Elements; Ersetzen Sie es durch das echte ID von InfoGump. Der zweite ist der einzustellende Wert. Wenn kein Element vorhanden ist, bleibt die Aktion ausstehend.

```csharp
UO.GumpAutoRadiobutton(33, 1);
```

<a name="uo-gumpautoradiobutton-2-vor-dem-öffnen-ausfüllen--skriptfunktion"></a>
#### 2. Vor dem Öffnen ausfüllen – Skriptfunktion

**Parameter und Ablauf:**

- 33 ist ID des Elements, 100 ist ein Beispiel für eine Bestätigungs-ButtonID, 0x40001234 ist serial des Objekts, das das Formular öffnet. Ersetzen Sie alle drei Werte durch Ihre eigenen. Das Feld wird vor der Antwort ausgefüllt, auch wenn das Fenster später eintrifft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoRadiobutton(33, 1);
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-gumpautoradiobutton-3-ersetzen-eines-ausstehenden-werts--skriptklasse"></a>
#### 3. Ersetzen eines ausstehenden Werts – Skriptklasse

**Parameter und Ablauf:**

- Beide Anrufe verwenden ID 33. Ist das Element noch nicht erschienen, gilt der letzte Wert. Ist das Fenster bereits geöffnet, werden beide Änderungen sofort der Reihe nach durchgeführt.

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
        UO.GumpAutoRadiobutton(33, 1);
        UO.GumpAutoRadiobutton(33, 0);
        return null;
    }
}
```

---

<a name="uo-gumpautotextentry"></a>
## UO.GumpAutoTextEntry

[Українська](UO-Topic-gumps#uo-gumpautotextentry) · [Русский](RU-UO-Topic-gumps#uo-gumpautotextentry) · [English](EN-UO-Topic-gumps#uo-gumpautotextentry) · [Deutsch](DE-UO-Topic-gumps#uo-gumpautotextentry) · [Français](FR-UO-Topic-gumps#uo-gumpautotextentry) · [Italiano](IT-UO-Topic-gumps#uo-gumpautotextentry) · [Español](ES-UO-Topic-gumps#uo-gumpautotextentry) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpautotextentry) · [日本語](JA-UO-Topic-gumps#uo-gumpautotextentry) · [한국어](KO-UO-Topic-gumps#uo-gumpautotextentry)

<a name="uo-gumpautotextentry-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.GumpAutoTextEntry(object? arg0, object? arg1);
```

Setzt den Wert des Elements einmal im ersten geeigneten Server-Gump; Wenn das Element noch nicht existiert, wird das Warten erspart.

<a name="uo-gumpautotextentry-parameter"></a>
### Parameter

- `TextEntryID` - int - genaues ID des Elements des entsprechenden Typs. Dies ist kein Index, keine GumpID und kein serial-Fenster; 0 ist das übliche ID, ohne Ersetzung des ersten Elements.
- `Value` - string – Feldtext, einschließlich einer Leerzeile zum Löschen. Einschränkungen hinsichtlich der Länge und zulässigen Zeichen des Feldes selbst bleiben erhalten.

<a name="uo-gumpautotextentry-rückgabewert"></a>
### Rückgabewert

void – gibt nichts zurück: weder Erfolg, noch einen neuen Wert, noch Serverbestätigung.

<a name="uo-gumpautotextentry-verhalten"></a>
### Verhalten

- Überprüft zunächst vorhandene Fenster in der aktuellen Schnittstellenreihenfolge, dann neue oder aktualisierte Serverlayouts. Wird einmalig beim ersten Treffer des Typs und ID ausgelöst. Verwenden Sie für ein bestimmtes Fenster NumGump* mit einem Index.
- Alle ausstehenden Felder werden vor den automatischen Schaltflächenantworten angewendet. Wiederholung desselben Typs und ID in einem Skript ersetzt einen Wert, der noch nicht ausgeführt wurde. Limit – 1024 ausstehende Client-Felder; Eine Überschreitung führt zu einem Skriptfehler.
- Der normale Abschluss des Vorgangs erspart das Warten. Wenn Sie den Eigentümer oder Terminate mit seinem Namen stornieren, werden seine Wartezeiten entfernt; TerminateAll löscht alles, einschließlich derjenigen, die nach Abschluss der Verfahren übrig bleiben. Die Veränderung der Welt macht die Warteschlange frei. Erwartungen werden nicht im Profil gespeichert.
- Durch ein Feld begrenzter Text kann gekürzt oder abgelehnt werden; Das gefundene Element verbraucht weiterhin eine einmalige Aktion. Der Befehl sendet keine Schaltflächenantwort und wartet nicht auf den Server. Verwenden Sie zur Überprüfung GetGumpInfo/NumGumpTextEntry.

<a name="uo-gumpautotextentry-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-gumpautotextentry-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.GumpAutoTextEntry");
UO.GumpAutoTextEntry(33, "500");
```

<a name="uo-gumpautotextentry-1-sofortige-befüllung--direktes-skript"></a>
#### 1. Sofortige Befüllung – direktes Skript

**Parameter und Ablauf:**

- Der erste Parameter 33 ist ein Beispiel ID des gewünschten Elements; Ersetzen Sie es durch das echte ID von InfoGump. Der zweite ist der einzustellende Wert. Wenn kein Element vorhanden ist, bleibt die Aktion ausstehend.

```csharp
UO.GumpAutoTextEntry(33, "500");
```

<a name="uo-gumpautotextentry-2-vor-dem-öffnen-ausfüllen--skriptfunktion"></a>
#### 2. Vor dem Öffnen ausfüllen – Skriptfunktion

**Parameter und Ablauf:**

- 33 ist ID des Elements, 100 ist ein Beispiel für eine Bestätigungs-ButtonID, 0x40001234 ist serial des Objekts, das das Formular öffnet. Ersetzen Sie alle drei Werte durch Ihre eigenen. Das Feld wird vor der Antwort ausgefüllt, auch wenn das Fenster später eintrifft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoTextEntry(33, "500");
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-gumpautotextentry-3-ersetzen-eines-ausstehenden-werts--skriptklasse"></a>
#### 3. Ersetzen eines ausstehenden Werts – Skriptklasse

**Parameter und Ablauf:**

- Beide Anrufe verwenden ID 33. Ist das Element noch nicht erschienen, gilt der letzte Wert. Ist das Fenster bereits geöffnet, werden beide Änderungen sofort der Reihe nach durchgeführt.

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
        UO.GumpAutoTextEntry(33, "500");
        UO.GumpAutoTextEntry(33, "");
        return null;
    }
}
```

---

<a name="uo-gumpexists"></a>
## UO.GumpExists

[Українська](UO-Topic-gumps#uo-gumpexists) · [Русский](RU-UO-Topic-gumps#uo-gumpexists) · [English](EN-UO-Topic-gumps#uo-gumpexists) · [Deutsch](DE-UO-Topic-gumps#uo-gumpexists) · [Français](FR-UO-Topic-gumps#uo-gumpexists) · [Italiano](IT-UO-Topic-gumps#uo-gumpexists) · [Español](ES-UO-Topic-gumps#uo-gumpexists) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpexists) · [日本語](JA-UO-Topic-gumps#uo-gumpexists) · [한국어](KO-UO-Topic-gumps#uo-gumpexists)

<a name="uo-gumpexists-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GumpExists(object? arg0);
int UO.GumpExists(object? arg0, object? arg1);
```

Überprüft das Vorhandensein eines Server-Gump mithilfe eines Selektors oder des genauen Paares serial/GumpID.

<a name="uo-gumpexists-parameter"></a>
### Parameter

- `id` – Ein-Argument-Formular: numerisch serial, GumpID oder Index mit 0. -1 wählt hier nicht den letzten Gump aus.
- `firstId` – Form mit zwei Argumenten: numerisches 32-Bit serial, einschließlich negatives int mit höchstwertigem Bit.
- `secondId` – Zwei-Argument-Form: genaue 32-Bit-GumpID. 0 ist eine exakte Zahl, kein Platzhalter. Nur -1 schaltet zurück zur Ein-Argument-Prüfung von firstId als serial/GumpID/index.

<a name="uo-gumpexists-rückgabewert"></a>
### Rückgabewert

int - 1, wenn das entsprechende Fenster jetzt existiert; 0 sonst. Gibt keinen Index, serial oder Anzahl der Übereinstimmungen zurück.

<a name="uo-gumpexists-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Die Prüfung wählt kein Fenster aus und reserviert es nicht. Das Paar ID wird als Ganzes geprüft; ID mit dem höchstwertigen Bit deaktiviert den Filter nicht.

<a name="uo-gumpexists-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-gumpexists-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GumpExists(0x87654321);
UO.Print("GumpExists: " + Convert.ToString(result));
```

<a name="uo-gumpexists-1-bekanntes-id-prüfen--direktskript"></a>
#### 1. Bekanntes ID prüfen – Direktskript

**Parameter und Ablauf:**

- 0x87654321 – die gewünschte GumpID oder serial. Ein Argument unterscheidet nicht zwischen diesen Leerzeichen ID.

```csharp
var exists = UO.GumpExists(0x87654321);
UO.Print(Convert.ToString(exists));
```

<a name="uo-gumpexists-2-genaues-paar-prüfen--skriptfunktion"></a>
#### 2. Genaues Paar prüfen – Skriptfunktion

**Parameter und Ablauf:**

- Die erste Zahl ist serial, die zweite ist GumpID. Beide sind im vorzeichenbehafteten int negativ, aber der Vergleich behält alle 32-Bits bei.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var exists = UO.GumpExists(0x87654321, 0x98765432);
    if (Truth(exists))
    {
        UO.Print("Matching pair exists");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gumpexists-3-überprüfen-sie-gespeicherte-bezeichner--skriptklasse"></a>
#### 3. Überprüfen Sie „Gespeicherte Bezeichner – Skriptklasse“.

**Parameter und Ablauf:**

- info[0]/info[1] gehören zum selben Bild. exist=1 bedeutet, dass das Paar jetzt existiert; Ein erneut geöffnetes Fenster mit demselben Paar unterscheidet sich nicht vom vorherigen.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var exists = UO.GumpExists(info[0], info[1]);
            UO.Print(Convert.ToString(exists));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gumpobject"></a>
## UO.GumpObject

[Українська](UO-Topic-gumps#uo-gumpobject) · [Русский](RU-UO-Topic-gumps#uo-gumpobject) · [English](EN-UO-Topic-gumps#uo-gumpobject) · [Deutsch](DE-UO-Topic-gumps#uo-gumpobject) · [Français](FR-UO-Topic-gumps#uo-gumpobject) · [Italiano](IT-UO-Topic-gumps#uo-gumpobject) · [Español](ES-UO-Topic-gumps#uo-gumpobject) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-gumpobject) · [日本語](JA-UO-Topic-gumps#uo-gumpobject) · [한국어](KO-UO-Topic-gumps#uo-gumpobject)

<a name="uo-gumpobject-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.GumpObject(object? arg0);
```

Wählt einen vorhandenen Server-Gump für nachfolgende Aufrufe aus.

<a name="uo-gumpobject-parameter"></a>
### Parameter

- `id` – int: Entspricht zuerst LocalSerial oder ServerSerial, dann Index Null in der aktuellen Gumps-Liste. Dies sind keine ID-Tasten.
- `gumpId` – int: Entspricht zuerst LocalSerial oder ServerSerial, dann Index Null in der aktuellen Gumps-Liste. Dies sind keine ID-Tasten.

<a name="uo-gumpobject-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-gumpobject-verhalten"></a>
### Verhalten

- Bridge.SelectGump speichert _selectedServerGump. Wenn serial nicht übereinstimmt, wird der Index 0..count-1 verwendet. Nicht gefunden – der ausgewählte Gump wird zu null und eine Meldung wird angezeigt.
- Gump öffnet sich nicht und es wird keine Antwort an den Server gesendet. Indizes ändern sich, wenn Fenster geöffnet/geschlossen werden; Für eine stabile Auswahl verwenden Sie die aktuelle serial/id.

<a name="uo-gumpobject-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-gumpobject-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.GumpObject");
UO.GumpObject(0);
```

<a name="uo-gumpobject-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Wählt einen vorhandenen Server-Gump für nachfolgende Aufrufe aus.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.GumpObject(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gumpobject-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.SelectGump speichert _selectedServerGump. Wenn serial nicht übereinstimmt, wird der Index 0..count-1 verwendet. Nicht gefunden – der ausgewählte Gump wird zu null und eine Meldung wird angezeigt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.GumpObject(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gumpobject-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Gump öffnet sich nicht und es wird keine Antwort an den Server gesendet. Indizes ändern sich, wenn Fenster geöffnet/geschlossen werden; Für eine stabile Auswahl verwenden Sie die aktuelle serial/id.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.GumpObject(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isgump"></a>
## UO.IsGump

[Українська](UO-Topic-gumps#uo-isgump) · [Русский](RU-UO-Topic-gumps#uo-isgump) · [English](EN-UO-Topic-gumps#uo-isgump) · [Deutsch](DE-UO-Topic-gumps#uo-isgump) · [Français](FR-UO-Topic-gumps#uo-isgump) · [Italiano](IT-UO-Topic-gumps#uo-isgump) · [Español](ES-UO-Topic-gumps#uo-isgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-isgump) · [日本語](JA-UO-Topic-gumps#uo-isgump) · [한국어](KO-UO-Topic-gumps#uo-isgump)

<a name="uo-isgump-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsGump();
```

Überprüft, ob mindestens ein aktiver Server-Gump vorhanden ist.

<a name="uo-isgump-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-isgump-rückgabewert"></a>
### Rückgabewert

int — 1, wenn die Liste nicht leer ist; 0 wenn leer. Dies ist ein Zeichen der Verfügbarkeit, nicht der Anzahl der Fenster.

<a name="uo-isgump-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.

<a name="uo-isgump-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-isgump-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsGump();
UO.Print("IsGump: " + Convert.ToString(result));
```

<a name="uo-isgump-1-bedingtes-lesen--direktes-skript"></a>
#### 1. Bedingtes Lesen – Direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente. GetGumpInfo(0) liest das erste Element und gibt möglicherweise ein leeres Array zurück, wenn das Fenster bereits geschlossen wurde.

```csharp
if (Truth(UO.IsGump()))
{
    var info = UO.GetGumpInfo(0);
    UO.Print(ArrayLength(info));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isgump-2-quantität-und-präsenz-unterscheiden--skriptfunktion"></a>
#### 2. Quantität und Präsenz unterscheiden – Skriptfunktion

**Parameter und Ablauf:**

- Wenn drei stabile Fenster vorhanden sind=1, Anzahl=3.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var present = UO.IsGump();
    var count = UO.GetGumpsCount();
    UO.Print(Convert.ToString(present) + "/" + Convert.ToString(count));
    return null;
}
```

<a name="uo-isgump-3-begrenztes-warten--skriptklasse"></a>
#### 3. Begrenztes Warten – Skriptklasse

**Parameter und Ablauf:**

- Warten Sie nicht länger als ca. 3000 ms, prüfen Sie alle 50 ms. Das letzte Geschenk zeigt den Zustand nach dem Warten.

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
        var started = Now();
        while (Truth(UO.IsGump() == 0) && Truth(Now() - started < 3000))
        {
            await Delay(50);
        }

        var present = UO.IsGump();
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

---

<a name="uo-isgumpcanbeclosed"></a>
## UO.IsGumpCanBeClosed

[Українська](UO-Topic-gumps#uo-isgumpcanbeclosed) · [Русский](RU-UO-Topic-gumps#uo-isgumpcanbeclosed) · [English](EN-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Deutsch](DE-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Français](FR-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Italiano](IT-UO-Topic-gumps#uo-isgumpcanbeclosed) · [Español](ES-UO-Topic-gumps#uo-isgumpcanbeclosed) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-isgumpcanbeclosed) · [日本語](JA-UO-Topic-gumps#uo-isgumpcanbeclosed) · [한국어](KO-UO-Topic-gumps#uo-isgumpcanbeclosed)

<a name="uo-isgumpcanbeclosed-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsGumpCanBeClosed(object? arg0);
```

Überprüft, ob das lokale Schließen des Server-Gumps mit der rechten Maustaste zulässig ist.

<a name="uo-isgumpcanbeclosed-parameter"></a>
### Parameter

- `GumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.

<a name="uo-isgumpcanbeclosed-rückgabewert"></a>
### Rückgabewert

int — 1, wenn das Fenster existiert und CanCloseWithRightClick aktiviert ist; andernfalls 0. Dies ist nicht auf das Schließen oder das Vorhandensein einer Schaltfläche „Abbrechen“ zurückzuführen.

<a name="uo-isgumpcanbeclosed-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- NoClose verbietet CloseSimpleGump; Die Möglichkeit, ButtonID an den Server zu senden, ist eine separate Aktion.

<a name="uo-isgumpcanbeclosed-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-isgumpcanbeclosed-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsGumpCanBeClosed(0);
UO.Print("IsGumpCanBeClosed: " + Convert.ToString(result));
```

<a name="uo-isgumpcanbeclosed-1-bedingtes-schließen--direktes-skript"></a>
#### 1. Bedingtes Schließen – direktes Skript

**Parameter und Ablauf:**

- 0 – Fensterindex. Verifizierung und Abschluss sind unterschiedliche Herausforderungen; Der Index kann sich zwischen ihnen ändern.

```csharp
if (Truth(UO.IsGumpCanBeClosed(0)))
{
    UO.CloseSimpleGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isgumpcanbeclosed-2-show-close-disable--skriptfunktion"></a>
#### 2. Show Close Disable – Skriptfunktion

**Parameter und Ablauf:**

- closable=0 für ein vorhandenes Fenster bedeutet, dass das Fenster nicht geschlossen werden kann, nicht das Fehlen des Fensters.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var closable = UO.IsGumpCanBeClosed(0);
        UO.Print(Convert.ToString(closable));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isgumpcanbeclosed-3-ungültiger-index--skriptklasse"></a>
#### 3. Ungültiger Index – Skriptklasse

**Parameter und Ablauf:**

- -1 ist für diesen Indexbefehl nicht gültig und ergibt 0; Dies ist nicht die letzte Fensterauswahl.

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
        var result = UO.IsGumpCanBeClosed(-1);
        UO.Print(Convert.ToString(result));
        return null;
    }
}
```

---

<a name="uo-lastgump"></a>
## UO.LastGump

[Українська](UO-Topic-gumps#uo-lastgump) · [Русский](RU-UO-Topic-gumps#uo-lastgump) · [English](EN-UO-Topic-gumps#uo-lastgump) · [Deutsch](DE-UO-Topic-gumps#uo-lastgump) · [Français](FR-UO-Topic-gumps#uo-lastgump) · [Italiano](IT-UO-Topic-gumps#uo-lastgump) · [Español](ES-UO-Topic-gumps#uo-lastgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-lastgump) · [日本語](JA-UO-Topic-gumps#uo-lastgump) · [한국어](KO-UO-Topic-gumps#uo-lastgump)

<a name="uo-lastgump-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LastGump(object? arg0);
dynamic UO.LastGump(object? arg0, object? arg1);
```

Liest ein Feld des ausgewählten Server-Gumps. Verwendet das von diesem Skript ausgewählte Fenster oder das letzte Element der aktuellen Liste.

<a name="uo-lastgump-parameter"></a>
### Parameter

- `identifier` - string Groß- und Kleinschreibung wird nicht beachtet. Alle unterstützten Werte und Ergebnistypen werden im Abschnitt „Rückgaben“ aufgeführt. Unbekannter Name gibt eine leere Zeichenfolge zurück.
- `key` – Optional int, Standard – 1. Index mit 0 für Schaltfläche/Text/object/Befehl; Dies ist keine ID-Steuerung. Ein negativer Index und außerhalb der Grenzen führen zu 0 für Schaltflächen oder einer leeren Zeichenfolge für Textfelder. Andere Bezeichner verwenden keinen Schlüssel.

<a name="uo-lastgump-rückgabewert"></a>
### Rückgabewert

Die Art des Ergebnisses hängt vom Identifikator ab. int: buttonlen – Anzahl der regulären Tasten; button – ButtonID nach Indexschlüssel; textlen – Anzahl der verfügbaren Textelemente; injid – aktueller Fensterindex; antwortete – 0 (Antwortverlauf wird nicht gespeichert); inclient – ​​1 für ein gefundenes Live-Fenster, 0 falls nicht vorhanden; objectcount – Anzahl der Live-Steuerelemente, einschließlich verschachtelter. string: serial und Gumpid – Hex-Strings 0xXXXXXXXX; text – Elementtext am Indexschlüssel; object – Name des Steuerungstyps; Befehl – ​​Beschreibung des Steuerelements (Typ, Seite, ID, Koordinaten, Abmessungen und unterstützte Felder). Wenn kein Fenster vorhanden ist, ergeben numerische Bezeichner 0, Zeichenfolgenbezeichner eine leere Zeichenfolge. injid=0 ist ebenfalls ein gültiger erster Index: 0 allein beweist nicht das Fehlen eines Fensters. Dies ist kein Array oder Pascal TGumpInfo.

<a name="uo-lastgump-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- SelectGump/InfoGump gibt das ausgewählte Fenster nur in der aktuellen Laufzeit an. Wenn das ausgewählte Fenster geschlossen ist, wird das letzte Element in der aktuellen Liste verwendet, das nicht unbedingt das aktuellste Element ist.
- textlen/text beziehen sich auf die verfügbaren Textsteuerelemente, nicht auf den ursprünglichen String-Pool des Serverpakets. object/Befehl bezieht sich auf den gesamten Baum der Live-Steuerelemente. Indizes aus verschiedenen Listen können nicht gemischt werden.
- Jeder Aufruf liest den aktuellen Zustand separat aus. Für übereinstimmende serial, GumpID und Listen verwenden Sie GetGumpInfo.

<a name="uo-lastgump-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-lastgump-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LastGump("gumpid");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-lastgump-1-id-des-ausgewählten-fensters-lesen--direktskript"></a>
#### 1. ID des ausgewählten Fensters lesen – Direktskript

**Parameter und Ablauf:**

- gumpid und serial geben Strings zurück, die bereits hexadezimal formatiert sind; kein zusätzliches Hex erforderlich. Leere Zeilen bedeuten, dass beim Lesen kein Fenster vorhanden ist.

```csharp
var id = UO.LastGump("gumpid");
var serial = UO.LastGump("serial");
UO.Print(id + " / " + serial);
```

<a name="uo-lastgump-2-buttonid-aufzählen--skriptfunktion"></a>
#### 2. ButtonID aufzählen – Skriptfunktion

**Parameter und Ablauf:**

- buttonlen – Anzahl der Knöpfe; i ist der Index der Zeile von 0 bis count-1. Schaltfläche – ID für Antwort, nicht für Grafiken oder Index. Wenn Sie das Fenster wechseln, lesen Sie die Liste erneut.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.LastGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.LastGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-lastgump-3-text-nach-der-auswahl-lesen--skriptklasse"></a>
#### 3. Text nach der Auswahl lesen – Skriptklasse

**Parameter und Ablauf:**

- 0x12345678 ist ein Beispiel für GumpID/serial, ersetzen Sie ID durch die gewünschte Form. text mit key=0 liest das erste verfügbare Textsteuerelement; Dies ist eine andere Liste als die Schaltfläche.
- SelectGump meldet das Fehlen des angegebenen Fensters, blockiert jedoch nicht das nachfolgende Lesen: Überprüfen Sie das zurückgegebene Gumpid bei Bedarf separat.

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.LastGump("inclient")))
        {
            var count = UO.LastGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.LastGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-numgumpbutton"></a>
## UO.NumGumpButton

[Українська](UO-Topic-gumps#uo-numgumpbutton) · [Русский](RU-UO-Topic-gumps#uo-numgumpbutton) · [English](EN-UO-Topic-gumps#uo-numgumpbutton) · [Deutsch](DE-UO-Topic-gumps#uo-numgumpbutton) · [Français](FR-UO-Topic-gumps#uo-numgumpbutton) · [Italiano](IT-UO-Topic-gumps#uo-numgumpbutton) · [Español](ES-UO-Topic-gumps#uo-numgumpbutton) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumpbutton) · [日本語](JA-UO-Topic-gumps#uo-numgumpbutton) · [한국어](KO-UO-Topic-gumps#uo-numgumpbutton)

<a name="uo-numgumpbutton-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.NumGumpButton(object? arg0, object? arg1);
```

Aktiviert eine vorhandene Server-Gump-Schaltfläche basierend auf dem strengen Fensterindex und der genauen ButtonID.

<a name="uo-numgumpbutton-parameter"></a>
### Parameter

- `GumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.
- `Value` – int – ButtonID aus der Beschreibung eines regulären Buttons. Nicht die Zeilennummer, nicht die Schaltfläche graphic, nicht die GumpID.

<a name="uo-numgumpbutton-rückgabewert"></a>
### Rückgabewert

int (bool) – 1, wenn das Fenster und die Schaltfläche gefunden werden und die lokale Aktion ausgeführt wird; 0 wenn kein Fenster/Knopf vorhanden ist. Beim Wechseln der Seite wird auch 1 zurückgegeben. Dies ist keine Bestätigung der Serververarbeitung.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-numgumpbutton-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Die Schaltfläche SwitchPage schaltet die Seite lokal um. Die Schaltfläche „Aktivieren“ löst eine Gump-Reaktion aus; Normalerweise schließt sich das Fenster. Im Gegensatz zu SendGumpSelect erfordert dieser Befehl eine vorhandene ButtonID im Kontrollbaum.

<a name="uo-numgumpbutton-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-numgumpbutton-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.NumGumpButton(0, 77);
UO.Print("NumGumpButton: " + Convert.ToString(result));
```

<a name="uo-numgumpbutton-1-drücken-sie-einen-bekannten-knopf--direktskript"></a>
#### 1. Drücken Sie einen bekannten Knopf – Direktskript

**Parameter und Ablauf:**

- 0 ist der Fensterindex, 77 ist eine Beispiel-ButtonID aus dem Inspektor. Ihr Formular benötigt sein echtes ID.

```csharp
var ok = UO.NumGumpButton(0, 77);
if (Truth(ok == 0))
{
    UO.Print("Button not found");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpbutton-2-überprüfen-sie-zuerst-den-fenstertyp--skriptfunktion"></a>
#### 2. Überprüfen Sie zuerst den Fenstertyp – Skriptfunktion

**Parameter und Ablauf:**

- 0x12345678 ist die erwartete GumpID, 100 ist die ButtonID. Diese beiden Zahlen gehören zu unterschiedlichen Räumen ID.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpID(0) == 0x12345678))
    {
        var ok = UO.NumGumpButton(0, 100);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpbutton-3-kontrollkästchen-vor-der-schaltfläche-ändern--skriptklasse"></a>
#### 3. Kontrollkästchen vor der Schaltfläche ändern – Skriptklasse

**Parameter und Ablauf:**

- 33 – ID-Kontrollkästchen, 1 – aktivieren, 100 – ID-Taste. Der Kontrollkästchenstatus wird nur für die Schaltfläche „Aktivieren“ in die Antwort einbezogen.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var ok = UO.NumGumpButton(0, 100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-numgumpcheckbox"></a>
## UO.NumGumpCheckBox

[Українська](UO-Topic-gumps#uo-numgumpcheckbox) · [Русский](RU-UO-Topic-gumps#uo-numgumpcheckbox) · [English](EN-UO-Topic-gumps#uo-numgumpcheckbox) · [Deutsch](DE-UO-Topic-gumps#uo-numgumpcheckbox) · [Français](FR-UO-Topic-gumps#uo-numgumpcheckbox) · [Italiano](IT-UO-Topic-gumps#uo-numgumpcheckbox) · [Español](ES-UO-Topic-gumps#uo-numgumpcheckbox) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumpcheckbox) · [日本語](JA-UO-Topic-gumps#uo-numgumpcheckbox) · [한국어](KO-UO-Topic-gumps#uo-numgumpcheckbox)

<a name="uo-numgumpcheckbox-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.NumGumpCheckBox(object? arg0, object? arg1, object? arg2);
```

Legt den Status des Flags im Server anhand des Index fest.

<a name="uo-numgumpcheckbox-parameter"></a>
### Parameter

- `GumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.
- `CBID` – int – das genaue ID-Element aus der Gump-Beschreibung. Dies ist nicht die Seriennummer des Elements; das fehlende ID wird nicht durch einen Index ersetzt.
- `Value` - int - 1 aktivieren/auswählen, 0 deaktivieren. Numerische Werte ungleich Null, true und geprüft werden ebenfalls erkannt. 0 und 1 werden empfohlen.

<a name="uo-numgumpcheckbox-rückgabewert"></a>
### Rückgabewert

int (bool) — 1, wenn das erforderliche Element gefunden wird und sein Endwert mit dem angegebenen übereinstimmt; 0, wenn der Index ungültig ist, der ID/Elementtyp fehlt oder wenn das Feld keinen genauen Wert angenommen hat. Auch das Zurücksetzen eines bereits eingestellten Wertes gelingt.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-numgumpcheckbox-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Ändert den lokalen Status. Die Felder und aktivierten Optionsfelder werden gesendet, gefolgt von der Schaltflächenantwort.
- Durch die Auswahl eines Optionsfelds wird die Auswahl des benachbarten Optionsfelds derselben Gruppe aufgehoben. Normale Kontrollkästchen sind unabhängig.

<a name="uo-numgumpcheckbox-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-numgumpcheckbox-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.NumGumpCheckBox(0, 33, 1);
UO.Print("NumGumpCheckBox: " + Convert.ToString(result));
```

<a name="uo-numgumpcheckbox-1-stellen-sie-den-wert-ein-und-überprüfen-sie-das-ergebnis--direktes-skript"></a>
#### 1. Stellen Sie den Wert ein und überprüfen Sie das Ergebnis – direktes Skript

**Parameter und Ablauf:**

- 0 – Fensterindex; 33 – exaktes CBID; 1 – neuer Wert. Ersetzen Sie 33 durch ID aus Ihrem Gump.

```csharp
var ok = UO.NumGumpCheckBox(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpcheckbox-2-wert-löschen--skriptfunktion"></a>
#### 2. Wert löschen – Skriptfunktion

**Parameter und Ablauf:**

- 0 löscht das Feld oder deaktiviert es. Es wird der Erfolg der Änderung zurückgegeben, nicht der neue Wert des Feldes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NumGumpCheckBox(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="uo-numgumpcheckbox-3-vor-der-antwort-ausfüllen--skriptklasse"></a>
#### 3. Vor der Antwort ausfüllen – Skriptklasse

**Parameter und Ablauf:**

- 100 – Beispiel einer Server-ButtonID-Bestätigung; Es muss ID Ihres Fensters ersetzt werden. 0 bis SendGumpSelect(0,100) ist der Fensterindex.
- Die Antwort kann den Gump schließen und die Indizes ändern. Gesendet bedeutet lokales Senden, das Ergebnis einer vom Server nicht bestätigten Operation.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-numgumpradiobutton"></a>
## UO.NumGumpRadiobutton

[Українська](UO-Topic-gumps#uo-numgumpradiobutton) · [Русский](RU-UO-Topic-gumps#uo-numgumpradiobutton) · [English](EN-UO-Topic-gumps#uo-numgumpradiobutton) · [Deutsch](DE-UO-Topic-gumps#uo-numgumpradiobutton) · [Français](FR-UO-Topic-gumps#uo-numgumpradiobutton) · [Italiano](IT-UO-Topic-gumps#uo-numgumpradiobutton) · [Español](ES-UO-Topic-gumps#uo-numgumpradiobutton) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumpradiobutton) · [日本語](JA-UO-Topic-gumps#uo-numgumpradiobutton) · [한국어](KO-UO-Topic-gumps#uo-numgumpradiobutton)

<a name="uo-numgumpradiobutton-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.NumGumpRadiobutton(object? arg0, object? arg1, object? arg2);
```

Legt den Status eines Optionsfelds in einem Server anhand des Index fest.

<a name="uo-numgumpradiobutton-parameter"></a>
### Parameter

- `GumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.
- `RadiobuttonID` – int – das genaue ID-Element aus der Gump-Beschreibung. Dies ist nicht die Seriennummer des Elements; das fehlende ID wird nicht durch einen Index ersetzt.
- `Value` - int - 1 aktivieren/auswählen, 0 deaktivieren. Numerische Werte ungleich Null, true und geprüft werden ebenfalls erkannt. 0 und 1 werden empfohlen.

<a name="uo-numgumpradiobutton-rückgabewert"></a>
### Rückgabewert

int (bool) — 1, wenn das erforderliche Element gefunden wird und sein Endwert mit dem angegebenen übereinstimmt; 0, wenn der Index ungültig ist, der ID/Elementtyp fehlt oder wenn das Feld keinen genauen Wert angenommen hat. Auch das Zurücksetzen eines bereits eingestellten Wertes gelingt.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-numgumpradiobutton-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Ändert den lokalen Status. Die Felder und aktivierten Optionsfelder werden gesendet, gefolgt von der Schaltflächenantwort.
- Durch die Auswahl eines Optionsfelds wird die Auswahl des benachbarten Optionsfelds derselben Gruppe aufgehoben. Normale Kontrollkästchen sind unabhängig.

<a name="uo-numgumpradiobutton-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-numgumpradiobutton-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.NumGumpRadiobutton(0, 33, 1);
UO.Print("NumGumpRadiobutton: " + Convert.ToString(result));
```

<a name="uo-numgumpradiobutton-1-stellen-sie-den-wert-ein-und-überprüfen-sie-das-ergebnis--direktes-skript"></a>
#### 1. Stellen Sie den Wert ein und überprüfen Sie das Ergebnis – direktes Skript

**Parameter und Ablauf:**

- 0 – Fensterindex; 33 – genaue RadiobuttonID; 1 – neuer Wert. Ersetzen Sie 33 durch ID aus Ihrem Gump.

```csharp
var ok = UO.NumGumpRadiobutton(0, 33, 1);
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumpradiobutton-2-wert-löschen--skriptfunktion"></a>
#### 2. Wert löschen – Skriptfunktion

**Parameter und Ablauf:**

- 0 löscht das Feld oder deaktiviert es. Es wird der Erfolg der Änderung zurückgegeben, nicht der neue Wert des Feldes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NumGumpRadiobutton(0, 33, 0);
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="uo-numgumpradiobutton-3-vor-der-antwort-ausfüllen--skriptklasse"></a>
#### 3. Vor der Antwort ausfüllen – Skriptklasse

**Parameter und Ablauf:**

- 100 – Beispiel einer Server-ButtonID-Bestätigung; Es muss ID Ihres Fensters ersetzt werden. 0 bis SendGumpSelect(0,100) ist der Fensterindex.
- Die Antwort kann den Gump schließen und die Indizes ändern. Gesendet bedeutet lokales Senden, das Ergebnis einer vom Server nicht bestätigten Operation.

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
        if (Truth(UO.NumGumpRadiobutton(0, 33, 1)))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-numgumptextentry"></a>
## UO.NumGumpTextEntry

[Українська](UO-Topic-gumps#uo-numgumptextentry) · [Русский](RU-UO-Topic-gumps#uo-numgumptextentry) · [English](EN-UO-Topic-gumps#uo-numgumptextentry) · [Deutsch](DE-UO-Topic-gumps#uo-numgumptextentry) · [Français](FR-UO-Topic-gumps#uo-numgumptextentry) · [Italiano](IT-UO-Topic-gumps#uo-numgumptextentry) · [Español](ES-UO-Topic-gumps#uo-numgumptextentry) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-numgumptextentry) · [日本語](JA-UO-Topic-gumps#uo-numgumptextentry) · [한국어](KO-UO-Topic-gumps#uo-numgumptextentry)

<a name="uo-numgumptextentry-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.NumGumpTextEntry(object? arg0, object? arg1, object? arg2);
```

Legt den Text des Eingabefelds im Server nach Index fest.

<a name="uo-numgumptextentry-parameter"></a>
### Parameter

- `GumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.
- `TextEntryID` – int – das genaue ID-Element aus der Gump-Beschreibung. Dies ist nicht die Seriennummer des Elements; das fehlende ID wird nicht durch einen Index ersetzt.
- `Value` - string – neuer Text. Eine leere Zeichenfolge löscht das Feld; Längen-/Zeichenbeschränkungen für das Feld selbst bleiben erhalten.

<a name="uo-numgumptextentry-rückgabewert"></a>
### Rückgabewert

int (bool) — 1, wenn das erforderliche Element gefunden wird und sein Endwert mit dem angegebenen übereinstimmt; 0, wenn der Index ungültig ist, der ID/Elementtyp fehlt oder wenn das Feld keinen genauen Wert angenommen hat. Auch das Zurücksetzen eines bereits eingestellten Wertes gelingt.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-numgumptextentry-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Ändert den lokalen Status. Die Felder und aktivierten Optionsfelder werden gesendet, gefolgt von der Schaltflächenantwort.
- Durch die Auswahl eines Optionsfelds wird die Auswahl des benachbarten Optionsfelds derselben Gruppe aufgehoben. Normale Kontrollkästchen sind unabhängig.

<a name="uo-numgumptextentry-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-numgumptextentry-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.NumGumpTextEntry(0, 33, "500");
UO.Print("NumGumpTextEntry: " + Convert.ToString(result));
```

<a name="uo-numgumptextentry-1-stellen-sie-den-wert-ein-und-überprüfen-sie-das-ergebnis--direktes-skript"></a>
#### 1. Stellen Sie den Wert ein und überprüfen Sie das Ergebnis – direktes Skript

**Parameter und Ablauf:**

- 0 – Fensterindex; 33 – exaktes TextEntryID; „500“ ist der neue Wert. Ersetzen Sie 33 durch ID aus Ihrem Gump.

```csharp
var ok = UO.NumGumpTextEntry(0, 33, "500");
if (Truth(ok == 0))
{
    UO.Print("Control missing or value rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-numgumptextentry-2-wert-löschen--skriptfunktion"></a>
#### 2. Wert löschen – Skriptfunktion

**Parameter und Ablauf:**

- '' löscht das Feld oder deaktiviert es. Es wird der Erfolg der Änderung zurückgegeben, nicht der neue Wert des Feldes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NumGumpTextEntry(0, 33, "");
    UO.Print(Convert.ToString(ok));
    return null;
}
```

<a name="uo-numgumptextentry-3-vor-der-antwort-ausfüllen--skriptklasse"></a>
#### 3. Vor der Antwort ausfüllen – Skriptklasse

**Parameter und Ablauf:**

- 100 – Beispiel einer Server-ButtonID-Bestätigung; Es muss ID Ihres Fensters ersetzt werden. 0 bis SendGumpSelect(0,100) ist der Fensterindex.
- Die Antwort kann den Gump schließen und die Indizes ändern. Gesendet bedeutet lokales Senden, das Ergebnis einer vom Server nicht bestätigten Operation.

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
        if (Truth(UO.NumGumpTextEntry(0, 33, "500")))
        {
            var sent = UO.SendGumpSelect(0, 100);
            UO.Print(Convert.ToString(sent));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-selectgump"></a>
## UO.SelectGump

[Українська](UO-Topic-gumps#uo-selectgump) · [Русский](RU-UO-Topic-gumps#uo-selectgump) · [English](EN-UO-Topic-gumps#uo-selectgump) · [Deutsch](DE-UO-Topic-gumps#uo-selectgump) · [Français](FR-UO-Topic-gumps#uo-selectgump) · [Italiano](IT-UO-Topic-gumps#uo-selectgump) · [Español](ES-UO-Topic-gumps#uo-selectgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-selectgump) · [日本語](JA-UO-Topic-gumps#uo-selectgump) · [한국어](KO-UO-Topic-gumps#uo-selectgump)

<a name="uo-selectgump-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SelectGump(object? arg0);
```

Wählt einen vorhandenen Server-Gump für nachfolgende Aufrufe aus.

<a name="uo-selectgump-parameter"></a>
### Parameter

- `id` – int: Entspricht zuerst LocalSerial oder ServerSerial, dann Index Null in der aktuellen Gumps-Liste. Dies sind keine ID-Tasten.
- `gumpId` – int: Entspricht zuerst LocalSerial oder ServerSerial, dann Index Null in der aktuellen Gumps-Liste. Dies sind keine ID-Tasten.

<a name="uo-selectgump-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-selectgump-verhalten"></a>
### Verhalten

- Bridge.SelectGump speichert _selectedServerGump. Wenn serial nicht übereinstimmt, wird der Index 0..count-1 verwendet. Nicht gefunden – der ausgewählte Gump wird zu null und eine Meldung wird angezeigt.
- Gump öffnet sich nicht und es wird keine Antwort an den Server gesendet. Indizes ändern sich, wenn Fenster geöffnet/geschlossen werden; Für eine stabile Auswahl verwenden Sie die aktuelle serial/id.

<a name="uo-selectgump-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-selectgump-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SelectGump");
UO.SelectGump(0);
```

<a name="uo-selectgump-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Wählt einen vorhandenen Server-Gump für nachfolgende Aufrufe aus.

```csharp
if (Truth(UO.GumpExists(0)))
{
    UO.SelectGump(0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectgump-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.SelectGump speichert _selectedServerGump. Wenn serial nicht übereinstimmt, wird der Index 0..count-1 verwendet. Nicht gefunden – der ausgewählte Gump wird zu null und eine Meldung wird angezeigt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        var serial = UO.GetGumpSerial(0);
        UO.SelectGump(serial);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-selectgump-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Gump öffnet sich nicht und es wird keine Antwort an den Server gesendet. Indizes ändern sich, wenn Fenster geöffnet/geschlossen werden; Für eine stabile Auswahl verwenden Sie die aktuelle serial/id.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SelectGump(0);
            UO.Print(UO.LastGump("gumpid"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-sendgumpselect"></a>
## UO.SendGumpSelect

[Українська](UO-Topic-gumps#uo-sendgumpselect) · [Русский](RU-UO-Topic-gumps#uo-sendgumpselect) · [English](EN-UO-Topic-gumps#uo-sendgumpselect) · [Deutsch](DE-UO-Topic-gumps#uo-sendgumpselect) · [Français](FR-UO-Topic-gumps#uo-sendgumpselect) · [Italiano](IT-UO-Topic-gumps#uo-sendgumpselect) · [Español](ES-UO-Topic-gumps#uo-sendgumpselect) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-sendgumpselect) · [日本語](JA-UO-Topic-gumps#uo-sendgumpselect) · [한국어](KO-UO-Topic-gumps#uo-sendgumpselect)

<a name="uo-sendgumpselect-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.SendGumpSelect(object? arg0);
int UO.SendGumpSelect(object? arg0, object? arg1);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2, object? arg3);
```

Sendet die ButtonID für den ausgewählten Server-Gump.

<a name="uo-sendgumpselect-parameter"></a>
### Parameter

- `triggerId` – int oder numerische Zeichenfolge – Server-ButtonID. 0 bedeutet normalerweise Schließen/Ablehnen, aber die genaue Aktion wird vom Server bestimmt. Eine sichtbare ButtonID im Baum ist nicht erforderlich.
- `gumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln. Wird nur in der Form mit zwei Argumenten verwendet (gumpIndex, triggerId).
- `serial` – In den Argumentformen 3/4 das numerische 32-Bit serial. 0 oder -1 deaktiviert den Filter serial; die restlichen Zahlen, auch die negativen mit dem höchstwertigen Bit, werden exakt verglichen.
- `gumpId` – In den Argumentformen 3/4 die numerische 32-Bit-GumpID. 0 oder -1 deaktiviert den GumpID-Filter. Hex-Strings sind erlaubt; Namen AddObject sind hier nicht erlaubt.
- `timeout` – Optionales viertes Argument, int Millisekunden, um auf ein passendes ID-Paar zu warten. Standardmäßig ist 0 ein sofortiger Versuch; das Negativ ist auf 0 begrenzt. Wiederholungsintervall 20 ms.

<a name="uo-sendgumpselect-rückgabewert"></a>
### Rückgabewert

int – 1, wenn ein Live-Server-Gump gefunden wird und die Antwort aufgerufen wird; 0, wenn das Fenster nicht vor Ablauf des Timeouts gefunden wird. Gibt den ausgewählten ID nicht zurück und wartet nicht darauf, dass der Server das Ergebnis bestätigt.

<a name="uo-sendgumpselect-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Ein Argument wählt den Gump aus, der zuvor von diesem Skript ausgewählt wurde; wenn es geschlossen/nicht ausgewählt ist – das letzte Element der aktuellen Liste. Zwei Argumente geben einen strikten Index an. Drei/Vier – ein Paar ID mit Filtern.
- Das Auswählen und Aufrufen einer Antwort erfolgt in einer Game-Thread-Anfrage. Das Warten wird durch Stoppen des Vorgangs abgebrochen. Verwechseln Sie direkte Serverantwort nicht mit Seitenwechsel: Die Schaltfläche SwitchPage erfordert NumGumpButton.

<a name="uo-sendgumpselect-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-sendgumpselect-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.SendGumpSelect(100);
UO.Print("SendGumpSelect: " + Convert.ToString(result));
```

<a name="uo-sendgumpselect-1-auf-ausgewähltes-fenster-antworten--direktskript"></a>
#### 1. Auf ausgewähltes Fenster antworten – Direktskript

**Parameter und Ablauf:**

- SelectGump wählt Typ/serial 0x12345678 oder meldet Abwesenheit; 100 – ButtonID.
- Wenn kein ausgewähltes Fenster mehr vorhanden ist, verwendet das Ein-Argument-Formular das letzte verfügbare Fenster. Für eine strikte Identität verwenden Sie ein Formular mit zwei ID.

```csharp
UO.SelectGump(0x12345678);
var sent = UO.SendGumpSelect(100);
UO.Print(Convert.ToString(sent));
```

<a name="uo-sendgumpselect-2-auf-erstes-listenelement-antworten--skriptfunktion"></a>
#### 2. Auf erstes Listenelement antworten – Skriptfunktion

**Parameter und Ablauf:**

- 0 – Index, 100 – ButtonID. Dies ist nicht serial=0 und nicht GumpID=100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sent = UO.SendGumpSelect(0, 100);
    if (Truth(sent == 0))
    {
        UO.Print("No gump at index zero");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-sendgumpselect-3-reagieren-sie-speziell-auf-das-fenster-aus-der-snapshot-skriptklasse"></a>
#### 3. Reagieren Sie speziell auf das Fenster aus der Snapshot-Skriptklasse

**Parameter und Ablauf:**

- info[0] – serial, info[1] – GumpID, 100 – ButtonID. Durch Ändern des Index wird die Antwort nicht an einen anderen Typ/Besitzer umgeleitet.
- Serial/GumpID-Werte 0/-1 sind uneingeschränkte Filter; Identische Paare unterscheiden nicht erneut geöffnete Instanzen.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var sent = UO.SendGumpSelect(info[0], info[1], 100);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-sendgumpselect-4-erwarten-sie-einen-bestimmten-typ--direktes-skript"></a>
#### 4. Erwarten Sie einen bestimmten Typ – direktes Skript

**Parameter und Ablauf:**

- 0 deaktiviert den Filter serial; 0x87654321 – exaktes ID mit dem höchstwertigen Bit; 100 – Taste; 2000 – maximale Wartezeit in ms. Wird nicht als unbedingter Platzhalter verwendet.

```csharp
var sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000);
UO.Print(Convert.ToString(sent));
```

---

<a name="uo-setgump"></a>
## UO.SetGump

[Українська](UO-Topic-gumps#uo-setgump) · [Русский](RU-UO-Topic-gumps#uo-setgump) · [English](EN-UO-Topic-gumps#uo-setgump) · [Deutsch](DE-UO-Topic-gumps#uo-setgump) · [Français](FR-UO-Topic-gumps#uo-setgump) · [Italiano](IT-UO-Topic-gumps#uo-setgump) · [Español](ES-UO-Topic-gumps#uo-setgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-setgump) · [日本語](JA-UO-Topic-gumps#uo-setgump) · [한국어](KO-UO-Topic-gumps#uo-setgump)

<a name="uo-setgump-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetGump(object? arg0, object? arg1, object? arg2);
void UO.SetGump(object? arg0, object? arg1, object? arg2, object? arg3);
```

Ändert das Feld eines vorhandenen Server-Gumps.

<a name="uo-setgump-parameter"></a>
### Parameter

- `gumpId` – Nur Form mit vier Argumenten: serial/id oder Null-Gump-Index. Das Formular mit drei Verwendungen -1 - der ausgewählte/letzte Gump.
- `identifier` – String „checkbox“, „radio“ oder „textentry“, Groß- und Kleinschreibung spielt keine Rolle. Ein nicht unterstützter Name ändert das Feld nicht.
- `key` – int: erstes LocalSerial/ID-Element, dann Nullindex unter den Elementen der angegebenen Art. Kein Element – ​​Fehlermeldung.
- `stateValue` – Für Kontrollkästchen/Radio: „markiert“, „true“ Groß-/Kleinschreibung wird nicht beachtet oder ein Wert ungleich Null wird erkannt. int umfasst; der andere schaltet sich aus. Für die Texteingabe – der gesamte Text bis ToString.

<a name="uo-setgump-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-setgump-verhalten"></a>
### Verhalten

- SetGumpValue ruft TrySetGumpValue auf; Mit 0 wird eine Meldung angezeigt. Ändert das lokale Feld eines bereits vorhandenen Gumps und registriert keinen Hook, der auf ein neues Fenster wartet.
- Beim Ändern des Kontrollkästchens/Texteintrags wird selbst keine Antwort an den Server gesendet. Um zu antworten, wählen Sie die Schaltfläche über SendGumpSelect/WaitGump; Optionsfelder werden in einer separaten Ansicht verarbeitet.

<a name="uo-setgump-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-setgump-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetGump");
UO.SetGump("checkbox", 0, 1);
```

<a name="uo-setgump-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ändert das Feld eines vorhandenen Server-Gumps.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.SetGump("checkbox", 0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setgump-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- SetGumpValue ruft TrySetGumpValue auf; Mit 0 wird eine Meldung angezeigt. Ändert das lokale Feld eines bereits vorhandenen Gumps und registriert keinen Hook, der auf ein neues Fenster wartet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.SetGump(0, "textentry", 0, "Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setgump-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Beim Ändern des Kontrollkästchens/Texteintrags wird selbst keine Antwort an den Server gesendet. Um zu antworten, wählen Sie die Schaltfläche über SendGumpSelect/WaitGump; Optionsfelder werden in einer separaten Ansicht verarbeitet.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SetGump("radio", 0, "true");
            UO.SetGump("checkbox", 0, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-waitgump"></a>
## UO.WaitGump

[Українська](UO-Topic-gumps#uo-waitgump) · [Русский](RU-UO-Topic-gumps#uo-waitgump) · [English](EN-UO-Topic-gumps#uo-waitgump) · [Deutsch](DE-UO-Topic-gumps#uo-waitgump) · [Français](FR-UO-Topic-gumps#uo-waitgump) · [Italiano](IT-UO-Topic-gumps#uo-waitgump) · [Español](ES-UO-Topic-gumps#uo-waitgump) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-waitgump) · [日本語](JA-UO-Topic-gumps#uo-waitgump) · [한국어](KO-UO-Topic-gumps#uo-waitgump)

<a name="uo-waitgump-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.WaitGump(object? arg0);
void UO.WaitGump(object? arg0, object? arg1);
void UO.WaitGump(object? arg0, object? arg1, object? arg2);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
void UO.WaitGump(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

Registriert eine Folge einmaliger Reaktionen auf Schaltflächen. Das Skript läuft sofort weiter; Das Fehlen eines Fensters führt nicht zu einer Verzögerung von 30 Sekunden.

<a name="uo-waitgump-parameter"></a>
### Parameter

- `triggerId` - int ButtonID oder numerisch string. Eine Zeile kann eine Sequenz bis | enthalten oder ein Komma. Formen mit 2..16-Argumenten nehmen eine Sequenz an; Sie erlauben auch Arrays und verschachtelte Sequenzen. Alle ID werden vor der Anmeldung geklärt. Eine leere Sequenz, mehr als 256 an ausstehenden Client-Schaltflächen oder eine Verschachtelung von mehr als 32 Ebenen führen zu einem Fehler ohne teilweise Registrierung.
- `Value` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger1` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger2` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger3` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger4` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger5` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger6` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger7` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger8` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger9` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger10` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger11` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger12` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger13` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger14` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger15` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.
- `trigger16` – Sequenzelement: int ButtonID, numerisch string, Zeichenfolge mit |/Komma oder Array solcher Elemente. Die Reihenfolge erfolgt von links nach rechts. Es gelten die allgemeinen Grenzen und Regeln triggerId. Wert ist der Name des einzigen Parameters der Form object?, der auch ein Array akzeptiert.

<a name="uo-waitgump-rückgabewert"></a>
### Rückgabewert

void – gibt nichts zurück: weder Erfolg, noch einen neuen Wert, noch Serverbestätigung.

<a name="uo-waitgump-verhalten"></a>
### Verhalten

- Sucht nach einem echten Activate-Button mit der gewünschten ButtonID; Schaltflächen zum Wechseln von Seiten und Fenstern ohne die erforderliche Schaltfläche werden übersprungen. Nachfolgende ID umgehen nicht das erste Warten. Für eine Markup-Übermittlung – nicht mehr als eine Antwort in einem Fenster. Das aktualisierte Markup kann dasselbe Fensterobjekt verwenden.
- Der nächste WaitGump desselben Skripts schließt seine ausstehende Sequenz ab. Die Suche ist nicht auf GumpID beschränkt: Verwenden Sie NumGumpButton oder SendGumpSelect für eine genaue Auswahl. ButtonID=0 funktioniert nur, wenn eine vorhandene Aktivierungsschaltfläche mit ID 0 vorhanden ist; Dies ist kein universeller Verschluss.
- Der normale Abschluss des Vorgangs erspart das Warten. Wenn Sie den Eigentümer oder Terminate mit seinem Namen stornieren, werden seine Wartezeiten entfernt; TerminateAll löscht alles, einschließlich derjenigen, die nach Abschluss der Verfahren übrig bleiben. Die Veränderung der Welt macht die Warteschlange frei. Erwartungen werden nicht im Profil gespeichert.

<a name="uo-waitgump-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waitgump-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.WaitGump");
UO.WaitGump(100);
```

<a name="uo-waitgump-1-eine-antwort-direktes-drehbuch"></a>
#### 1. Eine Antwort: direktes Drehbuch

**Parameter und Ablauf:**

- 100 – ButtonID der Antwort. WaitGump registriert es vor UseObject; Eine weitere Ausführung bedeutet nicht, dass der Server die Antwort bereits akzeptiert hat.

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

<a name="uo-waitgump-2-mehrere-schritte--skriptfunktion"></a>
#### 2. Mehrere Schritte – Skriptfunktion

**Parameter und Ablauf:**

- 7, 22 und 1 sind die ButtonIDs der sequentiellen Formulare. Diese ID werden der Reihe nach überprüft. Die Anzahl der Argumente gibt nicht die Verzögerung an; Der Anruf protokolliert die gesamte Sequenz.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitGump(7, 22, 1);
    UO.UseObject("0x40001234");
    return null;
}
```

<a name="uo-waitgump-3-erwartungen-abbrechen--skriptklasse"></a>
#### 3. Erwartungen abbrechen – Skriptklasse

**Parameter und Ablauf:**

- Die Zeile 7|22|1 gibt die gleiche Reihenfolge an. TerminateAll löscht dann alle ausstehenden Gumps und stoppt alle Vorgänge; Dies ist eine globale Aktion.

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
        UO.WaitGump("7|22|1");
        UO.TerminateAll();
        return null;
    }
}
```

---

<a name="uo-waitgumpcheck"></a>
## UO.WaitGumpCheck

[Українська](UO-Topic-gumps#uo-waitgumpcheck) · [Русский](RU-UO-Topic-gumps#uo-waitgumpcheck) · [English](EN-UO-Topic-gumps#uo-waitgumpcheck) · [Deutsch](DE-UO-Topic-gumps#uo-waitgumpcheck) · [Français](FR-UO-Topic-gumps#uo-waitgumpcheck) · [Italiano](IT-UO-Topic-gumps#uo-waitgumpcheck) · [Español](ES-UO-Topic-gumps#uo-waitgumpcheck) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-waitgumpcheck) · [日本語](JA-UO-Topic-gumps#uo-waitgumpcheck) · [한국어](KO-UO-Topic-gumps#uo-waitgumpcheck)

<a name="uo-waitgumpcheck-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.WaitGumpCheck(object? arg0, object? arg1);
void UO.WaitGumpCheck(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGumpCheck(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Ändert bis zu drei Kontrollkästchenfelder des aktuellen Gumps.

<a name="uo-waitgumpcheck-parameter"></a>
### Parameter

- `index` – int ID Element oder Nullindex, wie SetGump. Die Argumente kommen paarweise vor: Selektor, Wert.
- `index2` – int ID Element oder Nullindex, wie SetGump. Die Argumente kommen paarweise vor: Selektor, Wert.
- `index3` – int ID Element oder Nullindex, wie SetGump. Die Argumente kommen paarweise vor: Selektor, Wert.
- `state` – Feldwert bis ToString. Das Kontrollkästchen enthält „markiert“/„true“/eine Zahl ungleich Null; textentry akzeptiert Text.
- `text` – Feldwert bis ToString. Das Kontrollkästchen enthält „markiert“/„true“/eine Zahl ungleich Null; textentry akzeptiert Text.
- `state2` – Feldwert bis ToString. Das Kontrollkästchen enthält „markiert“/„true“/eine Zahl ungleich Null; textentry akzeptiert Text.
- `text2` – Feldwert bis ToString. Das Kontrollkästchen enthält „markiert“/„true“/eine Zahl ungleich Null; textentry akzeptiert Text.
- `state3` – Feldwert bis ToString. Das Kontrollkästchen enthält „markiert“/„true“/eine Zahl ungleich Null; textentry akzeptiert Text.
- `text3` – Feldwert bis ToString. Das Kontrollkästchen enthält „markiert“/„true“/eine Zahl ungleich Null; textentry akzeptiert Text.

<a name="uo-waitgumpcheck-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-waitgumpcheck-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias geht die Argumente paarweise durch und ruft für jedes einzelne SetGumpValue(-1, „checkbox“, selector, value) auf. Alle registrierten Formen sind 2-, 4- oder 6-Argumente.
- Der Name UO.Wait bedeutet nicht warten: Es gibt keine Blockierung und keine Warteschlange für zukünftiges Warten. Fehlt das Feld, wird ein Fehler angezeigt. Die Schaltflächenantwort wird nicht gesendet.

<a name="uo-waitgumpcheck-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waitgumpcheck-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.WaitGumpCheck");
UO.WaitGumpCheck(0, 1);
```

<a name="uo-waitgumpcheck-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ändert bis zu drei Kontrollkästchenfelder des aktuellen Gumps.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpCheck(0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpcheck-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias geht die Argumente paarweise durch und ruft für jedes einzelne SetGumpValue(-1, „checkbox“, selector, value) auf. Alle registrierten Formen sind 2-, 4- oder 6-Argumente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpCheck(0, 1, 1, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpcheck-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der Name UO.Wait bedeutet nicht warten: Es gibt keine Blockierung und keine Warteschlange für zukünftiges Warten. Fehlt das Feld, wird ein Fehler angezeigt. Die Schaltflächenantwort wird nicht gesendet.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpCheck(0, 1, 1, 0, 2, 1);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-waitgumpentry"></a>
## UO.WaitGumpEntry

[Українська](UO-Topic-gumps#uo-waitgumpentry) · [Русский](RU-UO-Topic-gumps#uo-waitgumpentry) · [English](EN-UO-Topic-gumps#uo-waitgumpentry) · [Deutsch](DE-UO-Topic-gumps#uo-waitgumpentry) · [Français](FR-UO-Topic-gumps#uo-waitgumpentry) · [Italiano](IT-UO-Topic-gumps#uo-waitgumpentry) · [Español](ES-UO-Topic-gumps#uo-waitgumpentry) · [繁體中文](ZH-TW-UO-Topic-gumps#uo-waitgumpentry) · [日本語](JA-UO-Topic-gumps#uo-waitgumpentry) · [한국어](KO-UO-Topic-gumps#uo-waitgumpentry)

<a name="uo-waitgumpentry-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.WaitGumpEntry(object? arg0, object? arg1);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGumpEntry(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Ändert bis zu drei Texteingabefelder des aktuellen Gumps.

<a name="uo-waitgumpentry-parameter"></a>
### Parameter

- `index` – int ID Element oder Nullindex, wie SetGump. Die Argumente kommen paarweise vor: Selektor, Wert.
- `index2` – int ID Element oder Nullindex, wie SetGump. Die Argumente kommen paarweise vor: Selektor, Wert.
- `index3` – int ID Element oder Nullindex, wie SetGump. Die Argumente kommen paarweise vor: Selektor, Wert.
- `state` – Feldwert bis ToString. Das Kontrollkästchen enthält „markiert“/„true“/eine Zahl ungleich Null; textentry akzeptiert Text.
- `text` – Feldwert bis ToString. Das Kontrollkästchen enthält „markiert“/„true“/eine Zahl ungleich Null; textentry akzeptiert Text.
- `state2` – Feldwert bis ToString. Das Kontrollkästchen enthält „markiert“/„true“/eine Zahl ungleich Null; textentry akzeptiert Text.
- `text2` – Feldwert bis ToString. Das Kontrollkästchen enthält „markiert“/„true“/eine Zahl ungleich Null; textentry akzeptiert Text.
- `state3` – Feldwert bis ToString. Das Kontrollkästchen enthält „markiert“/„true“/eine Zahl ungleich Null; textentry akzeptiert Text.
- `text3` – Feldwert bis ToString. Das Kontrollkästchen enthält „markiert“/„true“/eine Zahl ungleich Null; textentry akzeptiert Text.

<a name="uo-waitgumpentry-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-waitgumpentry-verhalten"></a>
### Verhalten

- ExecuteLegacyManualAlias geht die Argumente paarweise durch und ruft für jedes Argument SetGumpValue(-1, „textentry“, selector, value) auf. Alle registrierten Formen sind 2-, 4- oder 6-Argumente.
- Der Name UO.Wait bedeutet nicht warten: Es gibt keine Blockierung und keine Warteschlange für zukünftiges Warten. Fehlt das Feld, wird ein Fehler angezeigt. Die Schaltflächenantwort wird nicht gesendet.

<a name="uo-waitgumpentry-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-waitgumpentry-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.WaitGumpEntry");
UO.WaitGumpEntry(0, "Example");
```

<a name="uo-waitgumpentry-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ändert bis zu drei Texteingabefelder des aktuellen Gumps.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpEntry(0, "Example");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpentry-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteLegacyManualAlias geht die Argumente paarweise durch und ruft für jedes Argument SetGumpValue(-1, „textentry“, selector, value) auf. Alle registrierten Formen sind 2-, 4- oder 6-Argumente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpEntry(0, "First", 1, "Second");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-waitgumpentry-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der Name UO.Wait bedeutet nicht warten: Es gibt keine Blockierung und keine Warteschlange für zukünftiges Warten. Fehlt das Feld, wird ein Fehler angezeigt. Die Schaltflächenantwort wird nicht gesendet.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
