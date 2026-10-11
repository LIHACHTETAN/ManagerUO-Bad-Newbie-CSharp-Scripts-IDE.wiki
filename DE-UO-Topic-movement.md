[Українська](UO-Topic-movement) · [Русский](RU-UO-Topic-movement) · [English](EN-UO-Topic-movement) · [Deutsch](DE-UO-Topic-movement) · [Français](FR-UO-Topic-movement) · [Italiano](IT-UO-Topic-movement) · [Español](ES-UO-Topic-movement) · [繁體中文](ZH-TW-UO-Topic-movement) · [日本語](JA-UO-Topic-movement) · [한국어](KO-UO-Topic-movement)

# Bewegung

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Charakterbewegung, Wegaufbau, Türen, Hindernisse und Schrittverzögerungen. Befehle zum Bewegen von Gegenständen befinden sich unter Gegenstände → Moving Gegenstände.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Follow | [UO.Follow](DE-UO-Topic-movement#uo-follow) – Hintergrundverfolgung, Distanz und Stopp. |
| Move | [UO.Move](DE-UO-Topic-movement#uo-move) |
| MoveXY | [UO.MoveXY](DE-UO-Topic-movement#uo-movexy) |
| MoveXYZ | [UO.MoveXYZ](DE-UO-Topic-movement#uo-movexyz) |
| NewMoveXY | [UO.NewMoveXY](DE-UO-Topic-movement#uo-newmovexy) |
| Step | [UO.Step](DE-UO-Topic-movement-Part-2#uo-step) |
| StepQ | [UO.StepQ](DE-UO-Topic-movement-Part-2#uo-stepq) |
| PMove | [UO.PMove](DE-UO-Topic-movement#uo-pmove) |
| Direction | [UO.Direction](DE-UO-Topic-movement#uo-direction) |
| CalcDir | [UO.CalcDir](DE-UO-Topic-movement#uo-calcdir) |
| AlwaysRun | [UO.AlwaysRun](DE-UO-Topic-movement#uo-alwaysrun) |
| Wegfindung | [UO.GetPathArray](DE-UO-Topic-movement#uo-getpatharray) · [UO.GetPathArray3D](DE-UO-Topic-movement#uo-getpatharray3d) · [UO.NewMoveXY](DE-UO-Topic-movement#uo-newmovexy) |
| GetPathArray | [UO.GetPathArray](DE-UO-Topic-movement#uo-getpatharray) |
| GetPathArray3D | [UO.GetPathArray3D](DE-UO-Topic-movement#uo-getpatharray3d) |
| ClientPath | [UO.ClientPath](DE-UO-Topic-profiles-configuration#uo-clientpath) – Pfad zum Client-Ordner, nicht zur Spielroute; siehe Profile & Konfiguration. |
| Doors | [UO.OpenDoor](DE-UO-Topic-movement#uo-opendoor) · [UO.LastStepQUsedDoor](DE-UO-Topic-movement#uo-laststepquseddoor) · [UO.moveOpenDoor](DE-UO-Topic-movement-Part-2#uo-moveopendoor) |
| Obstacles | [UO.IsWorldCellPassable](DE-UO-Topic-world-geometry#uo-isworldcellpassable) · [UO.SetBadLocation](DE-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.moveThroughNPC](DE-UO-Topic-movement-Part-2#uo-movethroughnpc) · [UO.moveThroughCorner](DE-UO-Topic-movement-Part-2#uo-movethroughcorner) |
| Bewegungseinstellungen | [UO.moveCheckStamina](DE-UO-Topic-movement-Part-2#uo-movecheckstamina) · [UO.moveExitOnDisconnect](DE-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [UO.moveHeuristicMult](DE-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [UO.moveTurnCost](DE-UO-Topic-movement-Part-2#uo-moveturncost) · [UO.moveBetweenTwoCorners](DE-UO-Topic-movement-Part-2#uo-movebetweentwocorners) |
| Predicted X / Y / Z | [UO.PredictedX](DE-UO-Topic-movement#uo-predictedx) · [UO.PredictedY](DE-UO-Topic-movement#uo-predictedy) · [UO.PredictedZ](DE-UO-Topic-movement#uo-predictedz) |
| Bewegungstimer | [UO.GetRunMountTimer](DE-UO-Topic-movement#uo-getrunmounttimer) · [UO.GetRunUnMountTimer](DE-UO-Topic-movement#uo-getrununmounttimer) · [UO.GetWalkMountTimer](DE-UO-Topic-movement#uo-getwalkmounttimer) · [UO.GetWalkUnmountTimer](DE-UO-Topic-movement#uo-getwalkunmounttimer) · [UO.SetRunMountTimer](DE-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [UO.SetRunUnmountTimer](DE-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [UO.SetWalkMountTimer](DE-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [UO.SetWalkUnmountTimer](DE-UO-Topic-movement-Part-2#uo-setwalkunmounttimer) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Bewegung

[UO.Move](DE-UO-Topic-movement#uo-move) · [UO.MoveXY](DE-UO-Topic-movement#uo-movexy) · [UO.MoveXYZ](DE-UO-Topic-movement#uo-movexyz) · [UO.NewMoveXY](DE-UO-Topic-movement#uo-newmovexy) · [UO.Step](DE-UO-Topic-movement-Part-2#uo-step) · [UO.StepQ](DE-UO-Topic-movement-Part-2#uo-stepq) · [UO.PMove](DE-UO-Topic-movement#uo-pmove) · [UO.MoveOn](DE-UO-Topic-movement#uo-moveon) · [UO.MoveOff](DE-UO-Topic-movement#uo-moveoff) · [UO.MoverStop](DE-UO-Topic-movement#uo-moverstop) · [UO.CancelMove](DE-UO-Topic-movement#uo-cancelmove) · [UO.Moving](DE-UO-Topic-movement#uo-moving) · [UO.IsMoving](DE-UO-Topic-movement#uo-ismoving) · [UO.GetRun](DE-UO-Topic-movement#uo-getrun) · [UO.IsRunning](DE-UO-Topic-movement#uo-isrunning) · [UO.AlwaysRun](DE-UO-Topic-movement#uo-alwaysrun) · [UO.FixWalk](DE-UO-Topic-movement#uo-fixwalk)

### Direction

[UO.Dir](DE-UO-Topic-movement#uo-dir) · [UO.Direction](DE-UO-Topic-movement#uo-direction) · [UO.GetDir](DE-UO-Topic-movement#uo-getdir) · [UO.GetDirection](DE-UO-Topic-movement#uo-getdirection) · [UO.CalcDir](DE-UO-Topic-movement#uo-calcdir) · [UO.PredictedDirection](DE-UO-Topic-movement#uo-predicteddirection)

### Wegfindung

[UO.GetPathArray](DE-UO-Topic-movement#uo-getpatharray) · [UO.GetPathArray3D](DE-UO-Topic-movement#uo-getpatharray3d) · [UO.AddStep](DE-UO-Topic-movement#uo-addstep) · [UO.AddDir](DE-UO-Topic-movement#uo-adddir)

### Türen

[UO.OpenDoor](DE-UO-Topic-movement#uo-opendoor) · [UO.LastStepQUsedDoor](DE-UO-Topic-movement#uo-laststepquseddoor)

### Bewegungseinstellungen

[UO.moveBetweenTwoCorners](DE-UO-Topic-movement-Part-2#uo-movebetweentwocorners) · [UO.moveCheckStamina](DE-UO-Topic-movement-Part-2#uo-movecheckstamina) · [UO.moveExitOnDisconnect](DE-UO-Topic-movement-Part-2#uo-moveexitondisconnect) · [UO.moveHeuristicMult](DE-UO-Topic-movement-Part-2#uo-moveheuristicmult) · [UO.moveOpenDoor](DE-UO-Topic-movement-Part-2#uo-moveopendoor) · [UO.moveThroughCorner](DE-UO-Topic-movement-Part-2#uo-movethroughcorner) · [UO.moveThroughNPC](DE-UO-Topic-movement-Part-2#uo-movethroughnpc) · [UO.moveTurnCost](DE-UO-Topic-movement-Part-2#uo-moveturncost)

### Voraussichtlich X / Y / Z

[UO.PredictedX](DE-UO-Topic-movement#uo-predictedx) · [UO.PredictedY](DE-UO-Topic-movement#uo-predictedy) · [UO.PredictedZ](DE-UO-Topic-movement#uo-predictedz)

### Bewegungstimer

[UO.GetRunMountTimer](DE-UO-Topic-movement#uo-getrunmounttimer) · [UO.GetRunUnMountTimer](DE-UO-Topic-movement#uo-getrununmounttimer) · [UO.GetWalkMountTimer](DE-UO-Topic-movement#uo-getwalkmounttimer) · [UO.GetWalkUnmountTimer](DE-UO-Topic-movement#uo-getwalkunmounttimer) · [UO.SetRunMountTimer](DE-UO-Topic-movement-Part-2#uo-setrunmounttimer) · [UO.SetRunUnmountTimer](DE-UO-Topic-movement-Part-2#uo-setrununmounttimer) · [UO.SetWalkMountTimer](DE-UO-Topic-movement-Part-2#uo-setwalkmounttimer) · [UO.SetWalkUnmountTimer](DE-UO-Topic-movement-Part-2#uo-setwalkunmounttimer)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.NewMoveXY

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-movement#uo-newmovexy)

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var ok = UO.NewMoveXY(x, y, true, 0, false);
if (Truth(ok))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.GetPathArray3D

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-movement#uo-getpatharray3d)

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Referenzteile

[1](DE-UO-Topic-movement) · [2](DE-UO-Topic-movement-Part-2)

## Vollständige Befehlsreferenz

---

<a name="uo-adddir"></a>
## UO.AddDir

[Українська](UO-Topic-movement#uo-adddir) · [Русский](RU-UO-Topic-movement#uo-adddir) · [English](EN-UO-Topic-movement#uo-adddir) · [Deutsch](DE-UO-Topic-movement#uo-adddir) · [Français](FR-UO-Topic-movement#uo-adddir) · [Italiano](IT-UO-Topic-movement#uo-adddir) · [Español](ES-UO-Topic-movement#uo-adddir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-adddir) · [日本語](JA-UO-Topic-movement#uo-adddir) · [한국어](KO-UO-Topic-movement#uo-adddir)

<a name="uo-adddir-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddDir(object? arg0);
```

<a name="uo-adddir-parameter"></a>
### Parameter

- `directions` ist eine in der Legacy-Liste gespeicherte Zeichenfolge. Die Bedeutung und das Format des Werts hängen vom kompatiblen Skript ab, das ihn verwendet.

<a name="uo-adddir-rückgabewert"></a>
### Rückgabewert

`void`. Der hinzugefügte Eintrag ist keine Bestätigung der Bewegung.

<a name="uo-adddir-verhalten"></a>
### Verhalten

- Der Wert wird zur Liste `AddDir` des aktuellen Laufzeitstatus hinzugefügt. Der Aufruf selbst übergibt kein Bewegungspaket, bewegt das Zeichen nicht und verfügt nicht über einen dokumentierten öffentlichen Getter zum Lesen dieser Liste.

<a name="uo-adddir-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-adddir-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddDir");
UO.AddDir("E");
```

<a name="uo-adddir-1-speichern-sie-die-richtung-als-legacy-kompatiblen-eintrag-ohne-das-zeichen-zu-verschieben---direktes-drehbuch"></a>
#### 1. Speichern Sie die Richtung als Legacy-kompatiblen Eintrag, ohne das Zeichen zu verschieben. - direktes Drehbuch

**Parameter und Ablauf:**

- Speichern Sie die Richtung als Legacy-kompatiblen Eintrag, ohne das Zeichen zu verschieben.

```csharp
UO.AddDir("E");
```

<a name="uo-adddir-2-übergeben-sie-den-wert-von-der-variablen-an-die-legacy-liste-adddir---skriptfunktion"></a>
#### 2. Übergeben Sie den Wert von der Variablen an die Legacy-Liste AddDir. - Skriptfunktion

**Parameter und Ablauf:**

- Übergeben Sie den Wert von der Variablen an die Legacy-Liste AddDir.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

<a name="uo-adddir-3-jeder-aufruf-fügt-dem-laufzeitstatus-einen-weiteren-string-eintrag-hinzu---skriptklasse"></a>
#### 3. Jeder Aufruf fügt dem Laufzeitstatus einen weiteren String-Eintrag hinzu. - Skriptklasse

**Parameter und Ablauf:**

- Jeder Aufruf fügt dem Laufzeitstatus einen weiteren String-Eintrag hinzu.
- Auch die Hilfsprozedur sendet keinen Bewegungsbefehl.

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
        AddLegacyDirection("W");
        return null;
    }

    void AddLegacyDirection(dynamic entry)
    {
        UO.AddDir(entry);
    }
}
```

---

<a name="uo-addstep"></a>
## UO.AddStep

[Українська](UO-Topic-movement#uo-addstep) · [Русский](RU-UO-Topic-movement#uo-addstep) · [English](EN-UO-Topic-movement#uo-addstep) · [Deutsch](DE-UO-Topic-movement#uo-addstep) · [Français](FR-UO-Topic-movement#uo-addstep) · [Italiano](IT-UO-Topic-movement#uo-addstep) · [Español](ES-UO-Topic-movement#uo-addstep) · [繁體中文](ZH-TW-UO-Topic-movement#uo-addstep) · [日本語](JA-UO-Topic-movement#uo-addstep) · [한국어](KO-UO-Topic-movement#uo-addstep)

<a name="uo-addstep-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddStep(object? arg0);
```

<a name="uo-addstep-parameter"></a>
### Parameter

- `directions` ist der Wert, den die Laufzeit in Text umwandelt und zur Kompatibilitätsliste `AddStep` hinzufügt. Die Richtung selbst ist nicht interpretierbar.

<a name="uo-addstep-rückgabewert"></a>
### Rückgabewert

`void`. Der Aufruf gibt keinen Wert zurück und bestätigt den Umzug nicht.

<a name="uo-addstep-verhalten"></a>
### Verhalten

- Jeder Aufruf fügt eine Zeichenfolgendarstellung des Arguments zur Liste `AddStep` des aktuellen Laufzeitstatus hinzu. Dieser Legacy-Eintrag sendet keinen Bewegungsbefehl und verfügt in der aktuellen Implementierung nicht über einen öffentlichen Getter.

<a name="uo-addstep-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-addstep-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddStep");
UO.AddStep(2);
```

<a name="uo-addstep-1-schreiben-sie-den-wert-in-die-legacy-liste-der-charakter-bewegt-sich-nicht---direktes-drehbuch"></a>
#### 1. Schreiben Sie den Wert in die Legacy-Liste. Der Charakter bewegt sich nicht. - direktes Drehbuch

**Parameter und Ablauf:**

- Schreiben Sie den Wert in die Legacy-Liste. Der Charakter bewegt sich nicht.

```csharp
UO.AddStep(2);
```

<a name="uo-addstep-2-textwert-übergeben-er-wird-als-datensatz-gespeichert-und-nicht-als-richtung-ausgeführt---skriptfunktion"></a>
#### 2. Textwert übergeben: Er wird als Datensatz gespeichert und nicht als Richtung ausgeführt. - Skriptfunktion

**Parameter und Ablauf:**

- Textwert übergeben: Er wird als Datensatz gespeichert und nicht als Richtung ausgeführt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

<a name="uo-addstep-3-jeder-aufruf-fügt-einen-separaten-eintrag-zu-addstep-der-aktuellen-laufzeit-hinzu---skriptklasse"></a>
#### 3. Jeder Aufruf fügt einen separaten Eintrag zu AddStep der aktuellen Laufzeit hinzu. - Skriptklasse

**Parameter und Ablauf:**

- Jeder Aufruf fügt einen separaten Eintrag zu AddStep der aktuellen Laufzeit hinzu.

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
        UO.AddStep(1);
        UO.AddStep(2);
        return null;
    }
}
```

---

<a name="uo-alwaysrun"></a>
## UO.AlwaysRun

[Українська](UO-Topic-movement#uo-alwaysrun) · [Русский](RU-UO-Topic-movement#uo-alwaysrun) · [English](EN-UO-Topic-movement#uo-alwaysrun) · [Deutsch](DE-UO-Topic-movement#uo-alwaysrun) · [Français](FR-UO-Topic-movement#uo-alwaysrun) · [Italiano](IT-UO-Topic-movement#uo-alwaysrun) · [Español](ES-UO-Topic-movement#uo-alwaysrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-alwaysrun) · [日本語](JA-UO-Topic-movement#uo-alwaysrun) · [한국어](KO-UO-Topic-movement#uo-alwaysrun)

<a name="uo-alwaysrun-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? arg0);
```

Liest oder ändert die konstante Laufeinstellung des aktuellen ClassicUO-Profils.

<a name="uo-alwaysrun-parameter"></a>
### Parameter

- `enabled` - `0` deaktiviert den Dauerbetrieb; Jeder Wert ungleich Null schaltet es ein.

<a name="uo-alwaysrun-rückgabewert"></a>
### Rückgabewert

Das Formular ohne Argumente gibt `1` zurück, wenn die Einstellung aktiviert ist, andernfalls `0`. Die Argumentform gibt `null` zurück.

<a name="uo-alwaysrun-verhalten"></a>
### Verhalten

- Der Wert wird aus dem aktuellen Profil gelesen. Die Einstellung ändert sich `AlwaysRun` und speichert das aktuelle Profil. Ohne aktives Profil gibt der Getter `0` zurück und der Setter meldet einen Fehler im Client-Protokoll und ändert die Einstellung nicht.

<a name="uo-alwaysrun-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-alwaysrun-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.AlwaysRun();
UO.Print("AlwaysRun: " + Convert.ToString(result));
```

<a name="uo-alwaysrun-1-lesen-sie-die-einstellung-1-bedeutet-dass-der-dauerlauf-aktiviert-ist---direktes-drehbuch"></a>
#### 1. Lesen Sie die Einstellung; 1 bedeutet, dass der Dauerlauf aktiviert ist. - direktes Drehbuch

**Parameter und Ablauf:**

- Lesen Sie die Einstellung; 1 bedeutet, dass der Dauerlauf aktiviert ist.

```csharp
var isAlwaysRunning = UO.AlwaysRun();
UO.Print(Convert.ToString(isAlwaysRunning));
```

<a name="uo-alwaysrun-2-aktivieren-sie-den-dauerbetrieb-und-speichern-sie-die-aktuellen-profileinstellungen---skriptfunktion"></a>
#### 2. Aktivieren Sie den Dauerbetrieb und speichern Sie die aktuellen Profileinstellungen. - Skriptfunktion

**Parameter und Ablauf:**

- Aktivieren Sie den Dauerbetrieb und speichern Sie die aktuellen Profileinstellungen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AlwaysRun(1);
    return null;
}
```

<a name="uo-alwaysrun-3-deaktivieren-sie-die-ständige-ausführung-nur-wenn-sie-derzeit-aktiviert-ist---skriptklasse"></a>
#### 3. Deaktivieren Sie die ständige Ausführung nur, wenn sie derzeit aktiviert ist. - Skriptklasse

**Parameter und Ablauf:**

- Deaktivieren Sie die ständige Ausführung nur, wenn sie derzeit aktiviert ist.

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
        if (Truth(UO.AlwaysRun() != 0))
        {
            UO.AlwaysRun(0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-calcdir"></a>
## UO.CalcDir

[Українська](UO-Topic-movement#uo-calcdir) · [Русский](RU-UO-Topic-movement#uo-calcdir) · [English](EN-UO-Topic-movement#uo-calcdir) · [Deutsch](DE-UO-Topic-movement#uo-calcdir) · [Français](FR-UO-Topic-movement#uo-calcdir) · [Italiano](IT-UO-Topic-movement#uo-calcdir) · [Español](ES-UO-Topic-movement#uo-calcdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-calcdir) · [日本語](JA-UO-Topic-movement#uo-calcdir) · [한국어](KO-UO-Topic-movement#uo-calcdir)

<a name="uo-calcdir-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.CalcDir(object? arg0, object? arg1, object? arg2, object? arg3);
```

Berechnet die Richtung von einem Weltpunkt zum anderen. Der Charakter bewegt sich nicht.

<a name="uo-calcdir-parameter"></a>
### Parameter

- `Xfrom` — X-Koordinate des Startpunkts.
- `Yfrom` — Y-Koordinate des Startpunkts.
- `Xto` – X-Koordinate des Ziels.
- `Yto` – Y-Koordinate des Ziels.

<a name="uo-calcdir-rückgabewert"></a>
### Rückgabewert

int – Richtungscode: 0=Norden, 1=Nordosten, 2=Osten, 3=Südosten, 4=Süden, 5=Südwesten, 6=Westen, 7=Nordwesten. Passende Punkte ergeben 100. Es ist nicht bool: 0 bedeutet Norden, nicht Scheitern; 1 bedeutet Nordosten, nicht Erfolg. Übergeben Sie 100 nicht als Richtung an den Schrittbefehl.

<a name="uo-calcdir-verhalten"></a>
### Verhalten

- Nur Koordinaten berechnen: keine Stapel, kein Warten, kein Laden der Karte, keine Hindernisprüfung, kein Z, keine Weltkarte. Das Team sucht nicht nach einer passierbaren Route und übernimmt keine Garantie für das Erreichen des Ziels. Die Punkte müssen zum selben Koordinatensystem gehören; Das Vermeiden von Hindernissen kann den Weg verlängern.
- Alle vier Parameter werden benötigt. Senden Sie Weltkoordinaten int im dokumentierten Bereich 0..65535. object? in der Signatur weist auf einen Universaladapter hin, nicht auf den ID des Artikels. Diese Befehle haben keine Standardwerte, keine Koordinaten innerhalb der Truhe, kein fünftes Z und keine Überladung mit einem Objekt.
- Die ursprünglichen Koordinaten werden von den Zielkoordinaten subtrahiert und anschließend werden die Vorzeichen der Differenzen überprüft. Abnehmendes Y bedeutet Norden, zunehmendes X bedeutet Osten. Ändern sich beide Koordinaten, wird unabhängig von der Größe der Unterschiede die Diagonale gewählt. Wenn beide Differenzen Null sind – 100.

<a name="uo-calcdir-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-calcdir-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.CalcDir(100, 100, 101, 100);
UO.Print("CalcDir: " + Convert.ToString(result));
```

<a name="uo-calcdir-1-direkte-berechnung--direktes-skript"></a>
#### 1. Direkte Berechnung – direktes Skript

**Parameter und Ablauf:**

- Ursprung (100,100), Ziel (101,100): X erhöht sich, Y ändert sich nicht. Hauptrückführung int 2 – Osten. Der Bewegungsbefehl wird nicht aufgerufen.
- int – Richtungscode: 0=Norden, 1=Nordosten, 2=Osten, 3=Südosten, 4=Süden, 5=Südwesten, 6=Westen, 7=Nordwesten. Passende Punkte ergeben 100. Es ist nicht bool: 0 bedeutet Norden, nicht Scheitern; 1 bedeutet Nordosten, nicht Erfolg. Übergeben Sie 100 nicht als Richtung an den Schrittbefehl.
- Die ursprünglichen Koordinaten werden von den Zielkoordinaten subtrahiert und anschließend werden die Vorzeichen der Differenzen überprüft. Abnehmendes Y bedeutet Norden, zunehmendes X bedeutet Osten. Ändern sich beide Koordinaten, wird unabhängig von der Größe der Unterschiede die Diagonale gewählt. Wenn beide Differenzen Null sind – 100.

```csharp
return UO.CalcDir(100,100,101,100);
```

<a name="uo-calcdir-2-die-korrekte-überprüfung-des-ergebnisses-ist-eine-funktion-des-skripts"></a>
#### 2. Die korrekte Überprüfung des Ergebnisses ist eine Funktion des Skripts

**Parameter und Ablauf:**

- Beide Punkte sind gleich (100,100). Direction=100 bedeutet eine Übereinstimmung, daher gibt Main string „already there“ zurück. An verschiedenen Stellen funktioniert eine andere Verzweigung. Es wird 100 überprüft, nicht true.
- int – Richtungscode: 0=Norden, 1=Nordosten, 2=Osten, 3=Südosten, 4=Süden, 5=Südwesten, 6=Westen, 7=Nordwesten. Passende Punkte ergeben 100. Es ist nicht bool: 0 bedeutet Norden, nicht Scheitern; 1 bedeutet Nordosten, nicht Erfolg. Übergeben Sie 100 nicht als Richtung an den Schrittbefehl.
- Die ursprünglichen Koordinaten werden von den Zielkoordinaten subtrahiert und anschließend werden die Vorzeichen der Differenzen überprüft. Abnehmendes Y bedeutet Norden, zunehmendes X bedeutet Osten. Ändern sich beide Koordinaten, wird unabhängig von der Größe der Unterschiede die Diagonale gewählt. Wenn beide Differenzen Null sind – 100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-calcdir-3-vollständige-skriptanalyse--skriptklasse"></a>
#### 3. Vollständige Skriptanalyse – Skriptklasse

**Parameter und Ablauf:**

- Beim Übergang von (20,20) zu (19,21) nimmt X ab und Y zu: UO.CalcDir gibt 5 zurück. RebuildDirection zeigt alle Zweige dieses Algorithmus und gibt auch 5 aus. Main gibt „5:5“ zurück. Alle vier Assistentenparameter haben die gleiche Koordinatenbedeutung.
- int – Richtungscode: 0=Norden, 1=Nordosten, 2=Osten, 3=Südosten, 4=Süden, 5=Südwesten, 6=Westen, 7=Nordwesten. Passende Punkte ergeben 100. Es ist nicht bool: 0 bedeutet Norden, nicht Scheitern; 1 bedeutet Nordosten, nicht Erfolg. Übergeben Sie 100 nicht als Richtung an den Schrittbefehl.
- Die ursprünglichen Koordinaten werden von den Zielkoordinaten subtrahiert und anschließend werden die Vorzeichen der Differenzen überprüft. Abnehmendes Y bedeutet Norden, zunehmendes X bedeutet Osten. Ändern sich beide Koordinaten, wird unabhängig von der Größe der Unterschiede die Diagonale gewählt. Wenn beide Differenzen Null sind – 100.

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

---

<a name="uo-cancelmove"></a>
## UO.CancelMove

[Українська](UO-Topic-movement#uo-cancelmove) · [Русский](RU-UO-Topic-movement#uo-cancelmove) · [English](EN-UO-Topic-movement#uo-cancelmove) · [Deutsch](DE-UO-Topic-movement#uo-cancelmove) · [Français](FR-UO-Topic-movement#uo-cancelmove) · [Italiano](IT-UO-Topic-movement#uo-cancelmove) · [Español](ES-UO-Topic-movement#uo-cancelmove) · [繁體中文](ZH-TW-UO-Topic-movement#uo-cancelmove) · [日本語](JA-UO-Topic-movement#uo-cancelmove) · [한국어](KO-UO-Topic-movement#uo-cancelmove)

<a name="uo-cancelmove-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CancelMove();
```

Deaktiviert die weitere Bewegung durch das Skript über MoveOff.

<a name="uo-cancelmove-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-cancelmove-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-cancelmove-verhalten"></a>
### Verhalten

- Ruft MoveOff auf, wodurch die Laufzeit/der Manager in den Zustand MoveEnabled=false versetzt wird. Um die Bewegung wieder zu ermöglichen, ist MoveOn erforderlich. Der Befehl setzt bereits gesendete Schritte nicht zurück.

<a name="uo-cancelmove-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-cancelmove-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CancelMove");
UO.CancelMove();
```

<a name="uo-cancelmove-1-bewegung-verweigern--direktes-drehbuch"></a>
#### 1. Bewegung verweigern – direktes Drehbuch

**Parameter und Ablauf:**

- Die folgenden Bewegungsbefehle berücksichtigen die ausgeschaltete Auflösung.

```csharp
UO.CancelMove();
```

<a name="uo-cancelmove-2-bewegung-wieder-zulassen--script-funktion"></a>
#### 2. Bewegung wieder zulassen – Script-Funktion

**Parameter und Ablauf:**

- MoveOn stellt die Auflösung explizit wieder her.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelMove();
    UO.MoveOn();
    return null;
}
```

<a name="uo-cancelmove-3-schutzstopp-bei-fehlender-verbindung--skriptklasse"></a>
#### 3. Schutzstopp bei fehlender Verbindung – Skriptklasse

**Parameter und Ablauf:**

- Eine getrennte Verbindung wird als Bedingung verwendet, um weitere Schritte zu verhindern.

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
        if (!(Truth(UO.Connected())))
        {
            UO.CancelMove();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-dir"></a>
## UO.Dir

[Українська](UO-Topic-movement#uo-dir) · [Русский](RU-UO-Topic-movement#uo-dir) · [English](EN-UO-Topic-movement#uo-dir) · [Deutsch](DE-UO-Topic-movement#uo-dir) · [Français](FR-UO-Topic-movement#uo-dir) · [Italiano](IT-UO-Topic-movement#uo-dir) · [Español](ES-UO-Topic-movement#uo-dir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-dir) · [日本語](JA-UO-Topic-movement#uo-dir) · [한국어](KO-UO-Topic-movement#uo-dir)

<a name="uo-dir-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Dir();
```

Liest die Zeichenrichtung aus dem Clientmodell.

<a name="uo-dir-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-dir-rückgabewert"></a>
### Rückgabewert

int — Richtung mobile ohne Laufbit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Für unbekannt gibt mobile 0 zurück, was ebenfalls Norden bedeutet.

<a name="uo-dir-verhalten"></a>
### Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

<a name="uo-dir-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-dir-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Dir();
UO.Print("Dir: " + Convert.ToString(result));
```

<a name="uo-dir-1-zeigen-sie-den-aktuellen-wert-ihres-charakters-an--direktes-skript"></a>
#### 1. Zeigen Sie den aktuellen Wert Ihres Charakters an – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente bezieht sich auf self. Die Richtung des Zeichens wird im Wert gespeichert.
- Convert.ToString wandelt die auszugebende Zahl um und ändert die Bedeutung des Ergebnisses nicht.

```csharp
var value = UO.Dir();
UO.Print("Dir: " + Convert.ToString(value));
```

<a name="uo-dir-2-wert-in-der-anwendungsvalidierung-verwenden--skriptfunktion"></a>
#### 2. Wert in der Anwendungsvalidierung verwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der Wert wird einmal ohne Argumente gelesen. Die Richtung des Zeichens wird in der angezeigten Berechnung oder Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Dir();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-dir-3-sehen-sie-sich-die-veränderung-in-einer-sekunde-an--skriptunterricht"></a>
#### 3. Sehen Sie sich die Veränderung in einer Sekunde an – Skriptunterricht

**Parameter und Ablauf:**

- Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. UO.Wait(1000) gibt eine Pause in Millisekunden zwischen den Aufnahmen.
- Änderung im Vergleich: Zeichenrichtung. Ein Beispiel ändert nichts auf der Welt und wartet nicht endlos. Ereignisse innerhalb dieser Sekunde können übersehen werden.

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
        var before = UO.Dir();
        await Delay(1000);
        var after = UO.Dir();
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

<a name="uo-direction"></a>
## UO.Direction

[Українська](UO-Topic-movement#uo-direction) · [Русский](RU-UO-Topic-movement#uo-direction) · [English](EN-UO-Topic-movement#uo-direction) · [Deutsch](DE-UO-Topic-movement#uo-direction) · [Français](FR-UO-Topic-movement#uo-direction) · [Italiano](IT-UO-Topic-movement#uo-direction) · [Español](ES-UO-Topic-movement#uo-direction) · [繁體中文](ZH-TW-UO-Topic-movement#uo-direction) · [日本語](JA-UO-Topic-movement#uo-direction) · [한국어](KO-UO-Topic-movement#uo-direction)

<a name="uo-direction-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Direction();
```

Liest die Zeichenrichtung aus dem Clientmodell.

<a name="uo-direction-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-direction-rückgabewert"></a>
### Rückgabewert

int — Richtung mobile ohne Laufbit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Für unbekannt gibt mobile 0 zurück, was ebenfalls Norden bedeutet.

<a name="uo-direction-verhalten"></a>
### Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

<a name="uo-direction-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-direction-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Direction();
UO.Print("Direction: " + Convert.ToString(result));
```

<a name="uo-direction-1-zeigen-sie-den-aktuellen-wert-ihres-charakters-an--direktes-skript"></a>
#### 1. Zeigen Sie den aktuellen Wert Ihres Charakters an – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente bezieht sich auf self. Die Richtung des Zeichens wird im Wert gespeichert.
- Convert.ToString wandelt die auszugebende Zahl um und ändert die Bedeutung des Ergebnisses nicht.

```csharp
var value = UO.Direction();
UO.Print("Direction: " + Convert.ToString(value));
```

<a name="uo-direction-2-wert-in-der-anwendungsvalidierung-verwenden--skriptfunktion"></a>
#### 2. Wert in der Anwendungsvalidierung verwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der Wert wird einmal ohne Argumente gelesen. Die Richtung des Zeichens wird in der angezeigten Berechnung oder Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Direction();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-direction-3-sehen-sie-sich-die-veränderung-in-einer-sekunde-an--skriptunterricht"></a>
#### 3. Sehen Sie sich die Veränderung in einer Sekunde an – Skriptunterricht

**Parameter und Ablauf:**

- Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. UO.Wait(1000) gibt eine Pause in Millisekunden zwischen den Aufnahmen.
- Änderung im Vergleich: Zeichenrichtung. Ein Beispiel ändert nichts auf der Welt und wartet nicht endlos. Ereignisse innerhalb dieser Sekunde können übersehen werden.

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
        var before = UO.Direction();
        await Delay(1000);
        var after = UO.Direction();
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

<a name="uo-fixwalk"></a>
## UO.FixWalk

[Українська](UO-Topic-movement#uo-fixwalk) · [Русский](RU-UO-Topic-movement#uo-fixwalk) · [English](EN-UO-Topic-movement#uo-fixwalk) · [Deutsch](DE-UO-Topic-movement#uo-fixwalk) · [Français](FR-UO-Topic-movement#uo-fixwalk) · [Italiano](IT-UO-Topic-movement#uo-fixwalk) · [Español](ES-UO-Topic-movement#uo-fixwalk) · [繁體中文](ZH-TW-UO-Topic-movement#uo-fixwalk) · [日本語](JA-UO-Topic-movement#uo-fixwalk) · [한국어](KO-UO-Topic-movement#uo-fixwalk)

<a name="uo-fixwalk-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.FixWalk();
```

Gibt einen Hinweis aus, dass der ältere native Client-Patch FixWalk von ClassicUO nicht benötigt wird.

<a name="uo-fixwalk-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-fixwalk-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-fixwalk-verhalten"></a>
### Verhalten

- Der Zweig ExecuteLegacyManualAlias ruft nur SystemMessage auf. Bewegung, Sprache, Container oder Netzwerkprotokoll werden nicht korrigiert.

<a name="uo-fixwalk-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-fixwalk-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.FixWalk");
UO.FixWalk();
```

<a name="uo-fixwalk-1-kompatibilitätshinweis--direct-script"></a>
#### 1. Kompatibilitätshinweis – Direct Script

**Parameter und Ablauf:**

- Die Meldung beschreibt, dass der alte Patch nicht benötigt wird.

```csharp
UO.FixWalk();
```

<a name="uo-fixwalk-2-prozedur-aufrufen--skriptfunktion"></a>
#### 2. Prozedur aufrufen – Skriptfunktion

**Parameter und Ablauf:**

- Das Kompatibilitätsverfahren verändert die Spielwelt nicht.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixWalk();
}
```

<a name="uo-fixwalk-3-skriptfortsetzung--skriptklasse"></a>
#### 3. Skriptfortsetzung – Skriptklasse

**Parameter und Ablauf:**

- Nach der Diagnosemeldung wird die Ausführung fortgesetzt.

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
        UO.FixWalk();
        UO.Print("continued");
        return null;
    }
}
```

---

<a name="uo-follow"></a>
## UO.Follow

[Українська](UO-Topic-movement#uo-follow) · [Русский](RU-UO-Topic-movement#uo-follow) · [English](EN-UO-Topic-movement#uo-follow) · [Deutsch](DE-UO-Topic-movement#uo-follow) · [Français](FR-UO-Topic-movement#uo-follow) · [Italiano](IT-UO-Topic-movement#uo-follow) · [Español](ES-UO-Topic-movement#uo-follow) · [繁體中文](ZH-TW-UO-Topic-movement#uo-follow) · [日本語](JA-UO-Topic-movement#uo-follow) · [한국어](KO-UO-Topic-movement#uo-follow)

<a name="uo-follow-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Follow();
int UO.Follow(object? arg0);
int UO.Follow(object? arg0, object? arg1);
int UO.Follow(object? arg0, object? arg1, object? arg2);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.Follow(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Ermöglicht die Hintergrundverfolgung des geladenen Zeichens/NPC oder die Bewegung zu den Punkten X, Y, Z. Während der Bewegung prüft der Client die übermittelten Stoppbedingungen; Das Skript setzt die Ausführung unmittelbar nach dem Aufruf fort.

<a name="uo-follow-parameter"></a>
### Parameter

- `target` – Zeichenserie/NPC: int, Hexadezimal-/Dezimalzeichenfolge, lasttarget oder Name, der zuvor über AddObject gespeichert wurde. Dabei handelt es sich nicht um graphic/type oder Koordinaten. Sie können weder sich selbst noch einem Objekt folgen. 0 folgt nicht mehr. Ohne Argumente stoppt Follow() es auch; der Anblick erscheint nicht.
- `distance` – X/Y-Toleranz in Zellen: maximal |dx| und |dy|. Für Zeichen int 1..18, Standard 1; Z-Unterschiede bis zu 16 sind akzeptabel. Für den Punkt int 0..18 ist das Argument erforderlich: 0 erfordert exaktes X/Y, 2 ermöglicht das Anhalten innerhalb von zwei Zellen; Z muss genau übereinstimmen. Ein ungültiger Wert ersetzt nicht das bisherige Verhalten.
- `running` – bool-kompatibler Wert: true/1 – Laufen, false/0 – Gehen; Der Standardwert ist true. Geschwindigkeitsbegrenzungen, Ausdauer, Lähmungen und Hindernisse des Servers bleiben bestehen. Das Flag beschleunigt die Serverschritte nicht.
- `stopConditions` – Optionales Array von Stoppbedingungen: viertes Argument für Zeichen, sechstes für Koordinaten. Jedes Element ist ein Array aus genau drei Werten [Feld, Vergleich, Schwellenwert]. Feld und Vergleich sind Zeichenfolgen, Schwellenwert ist int/double; für Fahnen sind true/false (1/0) geeignet. Das Auslösen JEDER Bedingung beendet Follow (OR). Ein leeres Array fügt keine Bedingungen hinzu. Die Anzahl der Elemente ist nicht auf feste 3/5/10-Elemente beschränkt, sondern wird durch den Speicher begrenzt; Große Listen werden in Blöcken überprüft. Zulässige Felder und Einheiten sind unten aufgeführt; Ein unbekanntes Feld, ein unbekannter Operator oder eine ungültige Array-Form verursacht einen Fehler, bevor das frühere Follow ersetzt wird.
- `x` – Nur Formulare mit 5/6-Argumenten: ganzzahlige Weltkoordinaten auf der aktuellen Karte, 0..65535 und innerhalb geladener Kartengrenzen. Dies sind keine Fenster-/Gump-Koordinaten oder serial. Eine Übertragung auf eine andere Karte erfolgt nicht.
- `y` – Nur Formulare mit 5/6-Argumenten: ganzzahlige Weltkoordinaten auf der aktuellen Karte, 0..65535 und innerhalb geladener Kartengrenzen. Dies sind keine Fenster-/Gump-Koordinaten oder serial. Eine Übertragung auf eine andere Karte erfolgt nicht.
- `z` – Nur Formulare mit 5/6-Argumenten: ganzzahlige Welthöhe -128..127. Diese Höhe ist für die Fertigstellung erforderlich. Geben Sie daher den Z-Wert der verfügbaren Oberfläche des gewünschten Bodens an. Es gibt keine separaten „beliebigen Z“-Werte oder eine automatische Höhenauswahl.

<a name="uo-follow-rückgabewert"></a>
### Rückgabewert

int 1 (true) – der folgende Modus wurde vom Client akzeptiert oder eine Stoppanforderung wurde abgeschlossen; int 0 (false) – Es ist kein passender Charakter geladen, der Spieler ist nicht verfügbar/tot, das Ziel ist außer Sichtweite, die Entfernung ist falsch oder der Client unterstützt das Team nicht. Dies ist nicht das Ergebnis der Ankunft, nicht serial und nicht der Anzahl der Schritte. Verwenden Sie in C# if (result != 0) oder if (result == 1); Das Ergebnis ist vom Typ int, nicht bool. Typfehler/unbekannter Objektname können einen Skriptfehler verursachen. Bei Koordinaten bedeutet 0 auch ungültige X/Y/Z oder Toleranz. 1 bedeutet, nur die Hintergrundaufgabe zu akzeptieren; Ankunft und zukünftige Belegung müssen noch bestätigt werden.

<a name="uo-follow-verhalten"></a>
### Verhalten

- Genau ein Follow-Modus pro Client: Zeichen oder Koordinaten. Ein erfolgreicher Aufruf ersetzt erneut das Ziel und die Parameter. Eine erfolglose Herausforderung hebt das vorherige Ziel nicht auf. Um einem Charakter zu folgen, muss er sich bereits in der geladenen Mobiles-Liste innerhalb von ClientViewRange befinden; Der Koordinatenpunkt liegt möglicherweise weiter als die Ansicht.
- Wenn die Figur in die Nähe des Ziels gelangt, stoppt das Gehen, der Modus bleibt jedoch aktiviert und setzt die Bewegung fort, wenn sich das Ziel entfernt. In der Nähe des Bezugspunkts wird die Aufgabe abgeschlossen, wenn die X/Y-Toleranz und das exakte Z eingehalten werden. Der Befehl meldet beim Start keine garantierte Erreichbarkeit der Route.
- Follow(), Follow(0), MoverStop(), manuelle Maus-/Pfeilbewegung, eine neue Skriptroute oder Standard-Client-Folgen beenden diesen Modus. TerminateAll/Terminate("all") stoppt es ebenfalls. Wenn Sie ein noch laufendes Eigentümerskript abbrechen, wird es gestoppt Follow.
- Beide Modi enden, wenn sich die Karte oder der Charakter ändert, der Spieler stirbt oder die Verbindung unterbrochen wird. Das Verfolgen des Charakters stoppt außerdem, wenn das Ziel aus dem Speicher/der Ansicht verschwindet. Das spätere Erscheinen eines Ziels löst den Modus nicht automatisch aus: Es ist ein neues Follow erforderlich.
- Das Schließen von IDE beendet den Modus nicht. Bei normaler Beendigung eines laufenden Skripts bleibt Follow aktiviert. Eine Skriptpause ist selbst keine Pause für diesen Clientmodus; Verwenden Sie vor dem Anhalten Follow(0), wenn die Bewegung angehalten werden muss.
- Pathfinder berechnet den Pfad in Blöcken im Spielstream; Eine unvollständige Suche wird nicht erneut gestartet. Für mobile ist die normale Routenaktualisierung auf 500 ms begrenzt. Nach einem Ausfall oder Abbruch einer Route ohne Annäherung betragen die ersten drei Wiederholungsverzögerungen 1000 ms, dann 2000, 4000 und maximal 5000 ms. Der Absprungzähler wird zurückgesetzt, wenn der X/Y/Z Spieler oder das Ziel wechselt; Durch Ändern des Ziels kann die Wartezeit um bis zu 500 ms verkürzt werden. Es gibt keine allgemeine Begrenzung für die Anzahl der Wiederholungen für ein verfügbares mobile-Ziel: Der Modus kann aktiv bleiben, ohne sich zu bewegen, also stellen Sie ihn auf „verstrichen“ oder stoppen Sie ihn explizit. Die Koordinatenaufgabe endet, wenn der Pfad vollständig ausfällt.
- Entfernungs-/Zeitfelder: Entfernung – aktuelle Entfernung zum Ziel in Zellen max(abs(dx),abs(dy)); Höhe – absolute Differenz Z in Welteinheiten; verstrichen – Millisekunden seit der Annahme dieses Follow. Distanz > 12 stoppt, wenn man sich weiter als 12 Zellen bewegt, verstrichen >= 30000 - nach 30 Sekunden. Ein wiederholtes erfolgreiches Follow startet den Countdown erneut.
- Der Zustand deines Charakters: self.hp / self.mana / self.stam – aktuelle Werte; self.hppercent / self.manapercent / self.stampercent – ​​Prozentsätze 0..100 vom entsprechenden Maximum. Unbekanntes Maximum (<=0) bedeutet unbekannten Wert: Die Bedingung für dieses Merkmal wird nicht ausgelöst, anstatt den fiktiven 0 zu erhalten.
- Logische Felder für deinen Charakter: self.poisoned (vergiftet), self.paralyzed (gelähmt), self.hidden (versteckt). Werte 1/0. Im Bedingungsarray Follow folgt die Regel für das Feld „self.paralyzed“ mit dem Operator „=" und dem Wert true nicht mehr, wenn sie paralysiert ist. Dies ist der Stringname des Regelfelds, nicht die C#-Variable self.
- Zielfelder: target.dead – tot mobile, target.hidden – ausgeblendet, target.visible – für den Client sichtbar (nicht CheckLOS), target.hp / target.hppercent – ​​geladen HP/percent. Wenn HP max unbekannt ist, schlägt die HP-Bedingung fehl. Der Server kann die relative Skala HP des Charakters einer anderen Person senden, daher ist hppercent für ihn bequemer.
- Zusätzliche Zielfelder: target.notoriety – Status 0..7 (0 unbekannt, 1 unschuldig, 2 Verbündeter, 3 grau, 4 kriminell, 5 Feind, 6 Mörder, 7 Unverwundbar); Ziel.body – numerischer graphic des Körpers. Es handelt sich hierbei nicht um type-Kleidung. Beispielsweise stoppt target.notoriety != 2 die Verfolgung, wenn der Verbündetenstatus verloren geht.
- Beim Aufruf wird eine Kopie der Bedingungen erfasst, einschließlich numerischer Schwellenwerte. Durch das Ändern des Quellarrays/der Quellvariablen wird der Modus nicht aktualisiert; Wiederholen Sie Follow mit dem neuen Array. Der abgebrochene Modus wird nicht selbst wieder aufgenommen, wenn die Bedingung nicht mehr erfüllt ist.
- Die Bedingungen werden sowohl während der Bewegung als auch dann überprüft, wenn der Charakter bereits in der Nähe des Ziels steht. Eine reguläre Liste von bis zu 64 Elementen wird in einem Spielrahmen überprüft, die nächste Überprüfung erfolgt nicht früher als nach 250 ms. Eine größere Liste – 64 Elemente pro Frame, dann eine Pause 250 ms. Das abgelaufene Feld stoppt möglicherweise später als der Schwellenwert für die Dauer der Prüfung/des Frames: Es handelt sich nicht um einen genauen Timer.
- Bis die erste Prüfung der gesamten Liste abgeschlossen ist, beginnt keine neue Route. Wenn die Bedingung bereits erfüllt ist, gibt Follow 1 für die akzeptierte Anfrage zurück und stoppt dann die Aktualisierung ohne den ersten Schritt. Möglicherweise wurden bereits Pakete mit Schritten aus der vorherigen Bewegung gesendet.
- Durch die neuen Bedingungen werden obligatorische Stoppgründe nicht deaktiviert: Verlust von Ziel/Spieler/Karte/Link, Spielertod, Löschung des Besitzers, Terminate alle und manuelle/sonstige Bewegung. Skriptcode wird im Spielthread nicht ausgeführt; Es werden nur die aufgeführten lokalen Werte überprüft.
- Koordinatenformen: Follow(x,y,z,distance,running) und Follow(x,y,z,distance,running,stopConditions). Die ersten fünf Argumente sind erforderlich. Follow(x,y,z) ist keine Abkürzung für Koordinaten: Die drei Argumente bedeuten immer noch Ziel, Entfernung, Laufen.
- Im Koordinatenmodus bedeutet „Abstand“ in der Bedingung den verbleibenden X/Y-Abstand zum Punkt, die Höhe ist die absolute Differenz von seinem Z-Wert; abgelaufen und alle self.* funktionieren wie gewohnt. Die Felder „target.*“ sind ungültig: Der Punkt hat keinen HP, Körper oder Status. Der Versuch, sie zu übergeben, führt zu einem Skriptfehler, bis der alte Modus ersetzt wird.
- Die Bedingungen werden vor der ersten Route, während ihrer Berechnung und während der Bewegung des Charakters überprüft. Das Auslösen einer beliebigen Bedingung entfernt die Aufgabe und bricht den zugehörigen Pfad ab. Die Häufigkeit und Verarbeitung großer Listen entspricht dem Verfolgen eines Zeichens. Schritte, die bereits an den Server gesendet wurden, werden möglicherweise abgeschlossen.
- Die Koordinatenaufgabe endet, wenn der Punkt erreicht ist oder die Suche und Bewegung fehlschlägt bzw. endet, ohne ihn zu erreichen. Unendliche Wiederholungsversuche zu einem nicht erreichbaren Punkt werden nicht ausgelöst. Die normalen internen Neuberechnungen von Pathfinder für Hindernisse bleiben erhalten. Sobald der Vorgang abgeschlossen ist, wird die Aufgabe durch das Verlassen des Standorts nicht fortgesetzt.
- Wenn Pathfinder die letzten Schritte bereits gesendet und den Pfad abgeschlossen hat, diese Schritte jedoch noch ausgeführt werden/auf Bestätigung warten, prüft die Aufgabe weiterhin die Bedingungen. Die Warteschlange der gesendeten Schritte selbst wird nicht gelöscht: Sie muss vom normalen Serverbewegungs- und Bestätigungsmechanismus verarbeitet werden.
- Die Liste kann über List.Add am DO ... Ende der Schleife oder FOR zusammengestellt und dann einmal an checks.ToArray() als letztes Argument der entsprechenden Form übergeben werden. Es ist nicht erforderlich, Follow bei jeder Iteration erneut aufzurufen: Dadurch wird der Modus ersetzt und die verstrichenen Werte zurückgesetzt. Die Anzahl der Zeilen ist nicht auf eine geringe Anzahl beschränkt, der Satz unterstützter Felder ist jedoch auf die oben aufgeführten Felder beschränkt.
- Nach 2000 ms ohne Änderung von X/Y/Z können Spieler mobile-Follow erneut einen Pfad zu einem stationären Ziel anfordern. Die Prüfung wird nur durchgeführt, wenn der nächste Termin außerhalb der Suche eintritt, nachdem Player.Steps und die Walker-Warteschlange freigegeben wurden und der nächste Schritt zulässig ist. Es entstehen keine Kosten, langsam voranzukommen und auf Bestätigungen zu warten; Gesendete Schritte werden nicht gelöscht. Die Koordinate Follow löst keine solche externe unendliche Wiederholung aus: Die Wiederherstellung ihres Pfades wird vom eingeschränkten Pathfinder übernommen.
- Der allgemeine Pathfinder speichert bis zu 8 temporäre X/Y/Z-Richtungsverbote für 2000 ms, nur bei abgelehnter Bewegung der entsprechenden aktiven Anfrage. Rotation, unbekannte Reihenfolge, Resynchronisation und Alt-/Fremdanfrage begründen kein solches Verbot. Durch eine neue externe Anfrage und den Verlust des Karten-/Spielerkontexts werden sie gelöscht. Die Suche nach geladener Geometrie versucht, den Übergang zu umgehen; Es geht darum, nicht alle Serverhindernisse zu kennen. Ohne die X/Y/Z des Spielers zu ändern, sind bis zu 8 interne Neuberechnungen mit einer Pause von mindestens 40 ms zulässig. Es gibt keinen vollständigen Weg oder dieses Budget ist erschöpft – die Route endet. Die Koordinatenaufgabe wird dann abgeschlossen, nachdem die übermittelten Schritte verarbeitet wurden. mobile-Follow versucht es aufgrund der Verzögerung möglicherweise erneut.
- Der Controller vergleicht die Nummer seiner eigenen Bewegungsanforderung, nicht die Tatsache AutoWalking: Das natürliche Ende des Pfades wird nicht als Fremdbefehl betrachtet. StopOwnedPath überträgt die gespeicherte Nummer an StopAutoWalkIfRequestGeneration. Die neue externe Anfrage beendet das alte Follow; Durch das Stoppen wird die neue Route einer anderen Person nicht gelöscht.

<a name="uo-follow-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-follow-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Follow();
UO.Print("Follow: " + Convert.ToString(result));
```

<a name="uo-follow-1-nach-dem-letzten-ziel-ausführen--direktes-skript"></a>
#### 1. Nach dem letzten Ziel ausführen – direktes Skript

**Parameter und Ablauf:**

- Anführer – serial des letzten Ziels. Die Einheit bestätigt die Annahme des Regimes, nicht die Ankunft. Nach Beendigung der Methode arbeitet der Modus weiter, bis das Ziel stoppt/verliert.

```csharp
var leader = UO.GetSerial("lasttarget");
var accepted = UO.Follow(leader);
if (Truth(Truth(accepted) == true))
{
    UO.Print("Following is enabled; script continues");
}
else
{
    UO.Print("Select a loaded nearby character");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-2-drei-quadrate-weit-gehen-und-dann-anhalten--skriptfunktion"></a>
#### 2. Drei Quadrate weit gehen und dann anhalten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait wird in Millisekunden gemessen. Follow(0) schaltet den allgemeinen Folgemodus aus; Nachfolgende Bewegungen des Ziels verursachen keine Bewegung mehr.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leader = UO.GetSerial("lasttarget");
    if (Truth(UO.Follow(leader, 3, false) == 1))
    {
        await Delay(10000);
        UO.Follow(0);
        UO.Print("Following stopped");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-3-begrenzen-sie-die-reisezeit-und-garantieren-sie-die-abschaltung--szenarioklasse"></a>
#### 3. Begrenzen Sie die Reisezeit und garantieren Sie die Abschaltung – Szenarioklasse

**Parameter und Ablauf:**

- Distanz=2, Laufen=true; maximale 20-Erwartungen über 500 ms. Exists prüft die Anwesenheit eines Objekts, nicht jedoch die Erreichbarkeit des Pfades. `finally` stoppt den Modus während des normalen Beendens/Fehlers; Die Notfallstornierung durch den Eigentümer erfolgt zusätzlich durch den Kunden.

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
        var leader = UO.GetSerial("leader");
        if (Truth(UO.Follow(leader, 2, true) == 0))
        {
            UO.Print("Cannot start following");
            return null;
        }

        try
        {
            var attempts = 0;
            while (Truth(attempts < 20) && Truth(UO.Exists(leader)))
            {
                await Delay(500);
                attempts = attempts + 1;
            }
        }
        finally
        {
            UO.Follow();
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-4-stoppen-sie-nach-entfernung-ihrem-hp-oder-ihrer-zeit--direktes-skript"></a>
#### 4. Stoppen Sie nach Entfernung, Ihrem HP oder Ihrer Zeit – direktes Skript

**Parameter und Ablauf:**

- Anhalten unter JEDER Bedingung: Das Ziel ist weiter als 12 Zellen ODER unser HP nicht mehr als 40% ODER 30 Sekunden sind vergangen. Das ist nicht AND. StopWhen ist vollständig angegeben, es kann in Include eingebunden werden. Eins bedeutet Akzeptanz, nicht Ankunft.

```csharp
var leader = UO.GetSerial("lasttarget");
dynamic[] conditions = new dynamic[checked((int)(2) + 1)];
conditions[0] = StopWhen("distance", ">", 12);
conditions[1] = StopWhen("self.hppercent", "<=", 40);
conditions[2] = StopWhen("elapsed", ">=", 30000);
var accepted = UO.Follow(leader, 2, true, conditions);
if (Truth(accepted == 0))
{
    UO.Print("Cannot follow this target");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-5-bedingungen-über-eine-liste-ohne-vordefinierte-größe-hinzufügen--skriptfunktion"></a>
#### 5. Bedingungen über eine Liste ohne vordefinierte Größe hinzufügen – Skriptfunktion

**Parameter und Ablauf:**

- Wir hören auf, wenn das Ziel verschwunden ist/gestorben ist/kein Verbündeter mehr ist, nicht mehr als 5 Ausdauer übrig ist oder die Differenz in Z 16 überschritten hat. false bedeutet gehen. ToArray übergibt eine Liste von Bedingungszeilen; Die Größe wird nicht im Voraus angegeben. Wenn das Ziel kein Verbündeter mehr ist, beginnt die Bewegung nicht.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("target.hidden", "=", true));
    checks.Add(StopWhen("target.dead", "=", true));
    checks.Add(StopWhen("target.notoriety", "<>", 2));
    checks.Add(StopWhen("self.stam", "<=", 5));
    checks.Add(StopWhen("height", ">", 16));
    var leader = UO.GetSerial("lasttarget");
    var conditions = checks.ToArray();
    UO.Follow(leader, 2, false, conditions);
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-6-folgen-sie-bis-zur-annäherung-und-schalten-sie-den-modus-dann-vollständig-aus--szenarioklasse"></a>
#### 6. Folgen Sie bis zur Annäherung und schalten Sie den Modus dann vollständig aus – Szenarioklasse

**Parameter und Ablauf:**

- Eingehaltener Abstand 1, Stoppbedingung <=3; Bei der Überprüfung alle 250 ms kann es zu einer verzögerten Leistung kommen. Das 15000 ms-Timeout ermöglicht keine Verfolgung auf unbestimmte Zeit. Die Rückgabe von Follow bedeutet immer noch Akzeptanz und nicht das Erreichen von drei Feldern.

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
        dynamic[] conditions = new dynamic[checked((int)(1) + 1)];
        conditions[0] = StopWhen("distance", "<=", 3);
        conditions[1] = StopWhen("elapsed", ">=", 15000);
        UO.Follow(UO.GetSerial("lasttarget"), 1, true, conditions);
        return null;
    }

    dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
    {
        dynamic[] rule = new dynamic[checked((int)(2) + 1)];
        rule[0] = field;
        rule[1] = comparison;
        rule[2] = threshold;
        return rule;
    }
}
```

<a name="uo-follow-7-bedingungen-in-do-sammeln--ende-des-zyklus-stopp-bei-status-5-oder-6--direktes-skript"></a>
#### 7. Bedingungen in DO sammeln ... Ende des Zyklus: Stopp bei Status 5 oder 6 – direktes Skript

**Parameter und Ablauf:**

- while sammelt eine separate Bedingung für jedes Statuselement. Stoppen Sie bei Status 5 ODER 6, besitzen Sie HP <=40% ODER nach 30000 ms. Leere Status überspringen die Schleife, die nächsten beiden Bedingungen bleiben jedoch bestehen. Neue Zeilen bis Follow hinzufügen; Eine spätere Änderung an List ändert nichts an der bereits installierten Kopie. Für Hintergrundüberprüfungen muss der Schleifenkörper nicht wiederholt werden.

```csharp
var statuses = new List<object?>();
statuses.Add(5);
statuses.Add(6);
var checks = new List<object?>();
var index = 0;
while (index < statuses.Count)
{
checks.Add(StopWhen("target.notoriety", "=", statuses[index]));
index += 1;
}
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("elapsed", ">=", 30000));
var accepted = UO.Follow(UO.GetSerial("lasttarget"), 2, true, checks.ToArray());
if (Truth(accepted == 0))
{
    UO.Print("Select a loaded nearby character");
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-8-eigene-ausdrücke-am-ende-der-schleife-until-und-ein-obligatorischer-stopp-bei-endlich--skriptfunktion"></a>
#### 8. Eigene Ausdrücke am Ende der Schleife UNTIL und ein obligatorischer Stopp bei „Endlich“ – Skriptfunktion

**Parameter und Ablauf:**

- StopEscort(Leader, startedAt) gibt bool-kompatibel 1/0 zurück: Ziel über 12 Zellen hinaus ODER eigene HP <=30 ODER 30 Sekunden sind vergangen. || hinzufügen (another_condition); Für eine obligatorische Kombination aus zwei Prüfungen verwenden Sie (BedingungA && BedingungB). Unbekannt HP kann als 0 gelesen werden; Das Beispiel weigert sich dann zu starten. Während das Skript ausgeführt wird, überprüft es Ausdrücke ungefähr alle 250 ms; Durch das Anhalten des Skripts werden diese Prüfungen angehalten. Löst schließlich einen Stopp bei normalem Exit/Fehler aus; Die Stornierung durch den Eigentümer wird zusätzlich vom Kunden verfolgt. Wenn das Ziel verschwunden ist und der Client bereits gestoppt wurde Follow, endet diese Schleife zu ihren eigenen Bedingungen, spätestens bei der Timeout-Prüfung. Um nach dem Ende der Methode zu arbeiten, verwenden Sie das vierte Argument, wie in den vorherigen Beispielen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var leader = UO.GetSerial("lasttarget");
    var startedAt = Now();
    if (Truth(leader == "0x00000000") || Truth(StopEscort(leader, startedAt)))
    {
        return null;
    }

    if (Truth(UO.Follow(leader, 2, true) == 0))
    {
        return null;
    }

    try
    {
        do
        {
            UO.Wait(250);
        }
        while (!StopEscort(leader, startedAt));
    }
    finally
    {
        UO.Follow(0);
    }

    return null;
}

dynamic StopEscort(dynamic leader, dynamic startedAt)
{
    return (UO.GetDistance(leader) > 12) || (UO.GetHP("self") <= 30) || (Now() - startedAt >= 30000);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-follow-9-auf-exaktes-x-y-z-ausführen--skriptklasse"></a>
#### 9. Auf exaktes X, Y, Z ausführen – Skriptklasse

**Parameter und Ablauf:**

- Fünf Argumente: X=1445, Y=1690, Z=0, Toleranz X/Y=0, Lauf. Rückgabe 1 bedeutet Annahme, nicht bereits abgeschlossene Ankunft. Sobald Sie dort angekommen sind, wird die Aufgabe vollständig deaktiviert. Um manuell vorzeitig anzuhalten, rufen Sie UO.Follow(0) auf.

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
        var accepted = UO.Follow(1445, 1690, 0, 0, true);
        if (Truth(accepted == 0))
        {
            UO.Print("Coordinate task was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-follow-10-bis-zu-einem-punkt-mit-stopp-nach-ihrem-hp-lähmung-oder-zeit--direktes-skript"></a>
#### 10. Bis zu einem Punkt mit Stopp nach Ihrem HP, Lähmung oder Zeit – direktes Skript

**Parameter und Ablauf:**

- Bei HP <=40%, Lähmung oder nach 30 Sekunden stoppt der Client seinen aktuellen Pfad. Andernfalls endet die Aufgabe innerhalb von zwei X/Y-Zellen von (1445,1690), genau genommen bei Z=0. Die Kontrollen werden sowohl während der Wegfindung als auch während der Bewegung fortgesetzt. Dies ist keine einmalige Kontrolle vor dem Start. target.* gilt hier nicht.

```csharp
var checks = new List<object?>();
checks.Add(StopWhen("self.hppercent", "<=", 40));
checks.Add(StopWhen("self.paralyzed", "=", true));
checks.Add(StopWhen("elapsed", ">=", 30000));
UO.Follow(1445, 1690, 0, 2, true, checks.ToArray());

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

<a name="uo-follow-11-um-auf-den-punkt-zu-kommen-aber-die-eskorte-drei-zellen-davor-zu-beenden-ist-eine-funktion-des-skripts"></a>
#### 11. Um auf den Punkt zu kommen, aber die Eskorte drei Zellen davor zu beenden, ist eine Funktion des Skripts

**Parameter und Ablauf:**

- distance=0 im Aufruf gibt eine genaue Ankunft an, aber die Bedingung distance<=3 beendet die Aufgabe früher, wenn die nächste Prüfung eine solche Entfernung feststellt. false bedeutet Gehen. Der Unterschied Z>16 oder 20000 ms stoppt die Aufgabe ebenfalls. Die Richtung garantiert keine Passierbarkeit; Ersetzen Sie den Offset durch Ihren Routenpunkt.

<a name="uo-follow-standardfahrgeschwindigkeit"></a>
### Standardfahrgeschwindigkeit

Mindestschrittintervall: Gehen – Gehen 400 ms, Laufen 200 ms; Reiten - Gehen 200 ms, Laufen 100 ms.

Hierbei handelt es sich um Standard-Client-Limits und nicht um automatisch definierte Einstellungen für Ihren Shard. Servergeschwindigkeit und Flugmodi werden separat gezählt. Skript-Timer können die Bewegung verlangsamen, verringern diese Grenzwerte jedoch nicht.

Schritte, Routen, Follow, Maus-/Tastensteuerung und Karte nutzen die gemeinsame Warteschlange des Charakters. Durch das Ersetzen der Route, das Abbiegen oder das Anpassen der Position durch den Server wird die verbleibende Pause nach der Schrittanforderung nicht aufgehoben. Nach der Verzögerung gibt es keinen schnellen Burst, um die verlorenen Frames auszugleichen. Das Warten auf eine Bestätigung, Hindernisse und schlechte Kommunikation können die Bewegung verlangsamen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var checks = new List<object?>();
    checks.Add(StopWhen("distance", "<=", 3));
    checks.Add(StopWhen("height", ">", 16));
    checks.Add(StopWhen("elapsed", ">=", 20000));
    var x = UO.GetX("self") + 10;
    var y = UO.GetY("self");
    var z = UO.GetZ("self");
    UO.Follow(x, y, z, 0, false, checks.ToArray());
    return null;
}

dynamic StopWhen(dynamic field, dynamic comparison, dynamic threshold)
{
    dynamic[] rule = new dynamic[checked((int)(2) + 1)];
    rule[0] = field;
    rule[1] = comparison;
    rule[2] = threshold;
    return rule;
}
```

---

<a name="uo-getdir"></a>
## UO.GetDir

[Українська](UO-Topic-movement#uo-getdir) · [Русский](RU-UO-Topic-movement#uo-getdir) · [English](EN-UO-Topic-movement#uo-getdir) · [Deutsch](DE-UO-Topic-movement#uo-getdir) · [Français](FR-UO-Topic-movement#uo-getdir) · [Italiano](IT-UO-Topic-movement#uo-getdir) · [Español](ES-UO-Topic-movement#uo-getdir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getdir) · [日本語](JA-UO-Topic-movement#uo-getdir) · [한국어](KO-UO-Topic-movement#uo-getdir)

<a name="uo-getdir-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetDir();
int UO.GetDir(object? arg0);
```

Liest die Zeichenrichtung aus dem Clientmodell.

<a name="uo-getdir-parameter"></a>
### Parameter

- `id` – Optionales Objekt nur in den angegebenen Einzelparameterformen: serial Zahl/Hex-Zeichenfolge, „self“, „lasttarget“ oder Name AddObject. Dies ist nicht graphic/type. Ohne Argumente wird der eigene Charakter gelesen. Bevor Sie ein anderes Objekt lesen, überprüfen Sie UO.Exists; Ein unbekannter Name öffnet den Bereich nicht.

<a name="uo-getdir-rückgabewert"></a>
### Rückgabewert

int — Richtung mobile ohne Laufbit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Für unbekannt gibt mobile 0 zurück, was ebenfalls Norden bedeutet.

<a name="uo-getdir-verhalten"></a>
### Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

<a name="uo-getdir-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getdir-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetDir();
UO.Print("GetDir: " + Convert.ToString(result));
```

<a name="uo-getdir-1-zeigen-sie-den-aktuellen-wert-ihres-charakters-an--direktes-skript"></a>
#### 1. Zeigen Sie den aktuellen Wert Ihres Charakters an – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente bezieht sich auf self. Die Richtung des Zeichens wird im Wert gespeichert.
- Convert.ToString wandelt die auszugebende Zahl um und ändert die Bedeutung des Ergebnisses nicht.

```csharp
var value = UO.GetDir();
UO.Print("GetDir: " + Convert.ToString(value));
```

<a name="uo-getdir-2-wert-in-der-anwendungsvalidierung-verwenden--skriptfunktion"></a>
#### 2. Wert in der Anwendungsvalidierung verwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der Wert wird einmal ohne Argumente gelesen. Die Richtung des Zeichens wird in der angezeigten Berechnung oder Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetDir();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getdir-3-eigenschaft-des-ausgewählten-objekts-lesen--skriptklasse"></a>
#### 3. Eigenschaft des ausgewählten Objekts lesen – Skriptklasse

**Parameter und Ablauf:**

- Das einzelne Argument wählt das Objekt lasttarget; sein serial muss dem Client bekannt sein. Grafik/type wird hier nicht übertragen.
- Die Daten eines anderen Objekts können auch bei positiven Exists unbekannt sein. Für die Koordinaten eines Gegenstands in einer Tasche wird die Position des Behälters ermittelt, nicht der Weltpunkt.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var targetValue = UO.GetDir("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getdirection"></a>
## UO.GetDirection

[Українська](UO-Topic-movement#uo-getdirection) · [Русский](RU-UO-Topic-movement#uo-getdirection) · [English](EN-UO-Topic-movement#uo-getdirection) · [Deutsch](DE-UO-Topic-movement#uo-getdirection) · [Français](FR-UO-Topic-movement#uo-getdirection) · [Italiano](IT-UO-Topic-movement#uo-getdirection) · [Español](ES-UO-Topic-movement#uo-getdirection) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getdirection) · [日本語](JA-UO-Topic-movement#uo-getdirection) · [한국어](KO-UO-Topic-movement#uo-getdirection)

<a name="uo-getdirection-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetDirection();
dynamic UO.GetDirection(object? arg0);
```

Liest die Zeichenrichtung aus dem Clientmodell.

<a name="uo-getdirection-parameter"></a>
### Parameter

- `ObjID` – Optionales Objekt nur in den angegebenen Einzelparameterformen: serial Zahl/Hex-Zeichenfolge, „self“, „lasttarget“ oder Name AddObject. Dies ist nicht graphic/type. Ohne Argumente wird der eigene Charakter gelesen. Bevor Sie ein anderes Objekt lesen, überprüfen Sie UO.Exists; Ein unbekannter Name öffnet den Bereich nicht.

<a name="uo-getdirection-rückgabewert"></a>
### Rückgabewert

int — Richtung mobile ohne Laufbit: 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Für unbekannt gibt mobile 0 zurück, was ebenfalls Norden bedeutet.

<a name="uo-getdirection-verhalten"></a>
### Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

<a name="uo-getdirection-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getdirection-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetDirection();
UO.Print("GetDirection: " + Convert.ToString(result));
```

<a name="uo-getdirection-1-zeigen-sie-den-aktuellen-wert-ihres-charakters-an--direktes-skript"></a>
#### 1. Zeigen Sie den aktuellen Wert Ihres Charakters an – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente bezieht sich auf self. Die Richtung des Zeichens wird im Wert gespeichert.
- Convert.ToString wandelt die auszugebende Zahl um und ändert die Bedeutung des Ergebnisses nicht.

```csharp
var value = UO.GetDirection();
UO.Print("GetDirection: " + Convert.ToString(value));
```

<a name="uo-getdirection-2-wert-in-der-anwendungsvalidierung-verwenden--skriptfunktion"></a>
#### 2. Wert in der Anwendungsvalidierung verwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der Wert wird einmal ohne Argumente gelesen. Die Richtung des Zeichens wird in der angezeigten Berechnung oder Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetDirection();
    if (Truth(value == 2))
    {
        UO.Print("Facing east");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getdirection-3-eigenschaft-des-ausgewählten-objekts-lesen--skriptklasse"></a>
#### 3. Eigenschaft des ausgewählten Objekts lesen – Skriptklasse

**Parameter und Ablauf:**

- Das einzelne Argument wählt das Objekt lasttarget; sein serial muss dem Client bekannt sein. Grafik/type wird hier nicht übertragen.
- Die Daten eines anderen Objekts können auch bei positiven Exists unbekannt sein. Für die Koordinaten eines Gegenstands in einer Tasche wird die Position des Behälters ermittelt, nicht der Weltpunkt.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            var targetValue = UO.GetDirection("lasttarget");
            UO.Print("Selected value: " + Convert.ToString(targetValue));
        }
        else
        {
            UO.Print("Target is not loaded");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getpatharray"></a>
## UO.GetPathArray

[Українська](UO-Topic-movement#uo-getpatharray) · [Русский](RU-UO-Topic-movement#uo-getpatharray) · [English](EN-UO-Topic-movement#uo-getpatharray) · [Deutsch](DE-UO-Topic-movement#uo-getpatharray) · [Français](FR-UO-Topic-movement#uo-getpatharray) · [Italiano](IT-UO-Topic-movement#uo-getpatharray) · [Español](ES-UO-Topic-movement#uo-getpatharray) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getpatharray) · [日本語](JA-UO-Topic-movement#uo-getpatharray) · [한국어](KO-UO-Topic-movement#uo-getpatharray)

<a name="uo-getpatharray-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetPathArray(object? arg0, object? arg1, object? arg2, object? arg3);
```

Gibt den Pfad von der aktuellen Position des Charakters zu X/Y zurück, ohne eine Bewegung auszuführen.

<a name="uo-getpatharray-parameter"></a>
### Parameter

- `Xdst` – Weltkoordinate X des Ziels, 0..65535. Dies ist nicht serial oder eine Position innerhalb eines Gumps.
- `x` – Weltkoordinate X des Ziels, 0..65535. Dies ist nicht serial oder eine Position innerhalb eines Gumps.
- `Ydst` – Welt-Y-Koordinate des Ziels, 0..65535.
- `y` – Welt-Y-Koordinate des Ziels, 0..65535.
- `Optimized` - true ermöglicht diagonale Übergänge; false hinterlässt in dieser kompatiblen Form vier gerade Richtungen. Dies unterscheidet sich von der optimierten Bedeutung von MoveXY.
- `Accuracy` – Toleranz für X und Y in Zellen: Beide Abweichungen müssen hineinpassen. Der Wert ist auf den Bereich 0..20 begrenzt; 0 erfordert präzises X/Y.

<a name="uo-getpatharray-rückgabewert"></a>
### Rückgabewert

Array von `[x,y,z]`-Datensätzen, jedes Feld ist ein int. `[0]` des äußeren Arrays ist der Startpunkt; der letzte Eintrag liegt innerhalb der vorgegebenen Solltoleranz. Die Anzahl der Schritte beträgt ArrayLength(Pfad)-1 nur für ein nicht leeres Array. Ein leeres Array `[]` bedeutet, dass der vollständige gültige Pfad nicht erhalten wurde (Ziel/Karte nicht erreichbar, Einschränkungen oder Suchbeschränkung). Wenn der Startpunkt bereits geeignet ist, wird ein Datensatz zurückgegeben und die Anzahl der Schritte beträgt 0. Der Teilpfad wird nicht zurückgegeben.

<a name="uo-getpatharray-verhalten"></a>
### Verhalten

- Das Team berechnet nur die Route; Es startet keine Bewegung und öffnet keine Türen. Verwenden Sie zum Ausführen NewMoveXY/MoveXYZ und überprüfen Sie das eigene Ergebnis.
- Die Suche vermeidet Hindernisse, indem benachbarte Züge als gleich teuer angesehen werden. Auf einer konstanten Karte wird der Weg mit der geringsten Anzahl von Schritten gesucht. Die tatsächliche Durchgängigkeit jeder Rippe wird überprüft, einschließlich der Höhe und Einschränkungen der Diagonalen des Kunden.
- Nicht mehr als 4096 Knoten geöffnet und nicht mehr als 4096 Schritte. Das Arbeitslimit kann zu einem leeren Array führen, selbst wenn ein langer, komplexer Pfad vorhanden ist. Teilen Sie lange Strecken in Abschnitte ein.
- Im Client wird die Berechnung in Abschnitte von bis zu 32 Knoten aufgeteilt, mit einer Budgetprüfung von etwa 1 ms zwischen den Knoten. Die Stornierung wird zwischen den Portionen überprüft. Das Lesen der Karte bleibt im Spielthread; Es ist kein Versprechen einer festen Lesezeit für einzelne Festplatten.
- Die Karte kann sich nach der Überprüfung ändern: Charaktere bewegen sich, Türen schließen sich, der Server korrigiert die Situation. Das resultierende Array ist ein Plan für verfügbare lokale Daten, keine Serverbestätigung.
- SetBadLocation schließt Zellen aus, SetBadObject schließt Bereiche um geeignete geladene Weltobjekte aus. Es wird ein Snapshot Ihrer Laufzeitlisten zum Zeitpunkt der Anfrage verwendet; Verbote von einem anderen Start werden nicht vererbt. Die Startzelle wird nicht auf Status überprüft: Sie wird durch den aufrufenden Code angegeben. Sie können kein beliebiges Z innerhalb einer Wand als gültige Startposition verwenden.
- Die aktuelle Karte, Quell-X/Y/Z und Ziel-Z werden vom Charakter übernommen. Toleranz Z=255. Es gibt keine zusätzlichen Mobil-/Statikfilter oder die Erlaubnis für geschlossene Türen in Vier-Argument-Form.

<a name="uo-getpatharray-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getpatharray-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getpatharray-1-finden-sie-die-anzahl-der-schritte-heraus--direktes-skript"></a>
#### 1. Finden Sie die Anzahl der Schritte heraus – direktes Skript

**Parameter und Ablauf:**

- Xdst – fünf Zellen östlich; Ydst ehemaliger; Optimiert=true; Genauigkeit=0.
- count umfasst den Startpunkt. Die Subtraktion 1 wird erst durchgeführt, nachdem nach einem nicht leeren Array gesucht wurde.

```csharp
var path = UO.GetPathArray(UO.GetX() + 5, UO.GetY(), true, 0);
var count = ArrayLength(path);
if (Truth(count > 0))
{
    UO.Print("Steps: " + Convert.ToString(count - 1));
}
else
{
    UO.Print("Complete path is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpatharray-2-routenkoordinaten-aufzählen--skriptfunktion"></a>
#### 2. Routenkoordinaten aufzählen – Skriptfunktion

**Parameter und Ablauf:**

- Ziel 1445/1690; Optimized=false schließt Diagonalen aus; Accuracy=1 löst die nächstgelegene Zelle im Toleranzquadrat auf.
- Punkt[0]/[1]/[2] - X/Y/Z. Es handelt sich nicht um graphic, serial oder Oberflächentyp.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray(1445, 1690, false, 1);
    var i = 0;
    while (Truth(i < ArrayLength(path)))
    {
        var point = path[i];
        UO.Print(Convert.ToString(point[0]) + "," + Convert.ToString(point[1]) + "," + Convert.ToString(point[2]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpatharray-3-überprüfen-sie-den-pfad-vor-dem-einzelnen-verschiebungsbefehl--skriptklasse"></a>
#### 3. Überprüfen Sie den Pfad vor dem einzelnen Verschiebungsbefehl – ​​Skriptklasse

**Parameter und Ablauf:**

- Das erste Team zählt nur den Weg. Der zweite prüft/führt die Bewegung erneut aus, Callback=0, Timeout=5000.
- Wenn Sie einfach gehen müssen, ist das vorläufige GetPathArray optional und erhöht die Arbeit.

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
        var x = UO.GetX() + 3;
        var y = UO.GetY();
        var path = UO.GetPathArray(x, y, true, 0);
        if (Truth(ArrayLength(path) > 0))
        {
            var ok = UO.NewMoveXY(x, y, true, 0, false, 0, 5000);
            UO.Print("Movement result: " + Convert.ToString(ok));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getpatharray3d"></a>
## UO.GetPathArray3D

[Українська](UO-Topic-movement#uo-getpatharray3d) · [Русский](RU-UO-Topic-movement#uo-getpatharray3d) · [English](EN-UO-Topic-movement#uo-getpatharray3d) · [Deutsch](DE-UO-Topic-movement#uo-getpatharray3d) · [Français](FR-UO-Topic-movement#uo-getpatharray3d) · [Italiano](IT-UO-Topic-movement#uo-getpatharray3d) · [Español](ES-UO-Topic-movement#uo-getpatharray3d) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getpatharray3d) · [日本語](JA-UO-Topic-movement#uo-getpatharray3d) · [한국어](KO-UO-Topic-movement#uo-getpatharray3d)

<a name="uo-getpatharray3d-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
dynamic UO.GetPathArray3D(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
```

Berechnet ein Array des vollständigen Pfads zwischen zwei Punkten auf der Welt mit Höhenkontrolle und zusätzlichen Filtern.

<a name="uo-getpatharray3d-parameter"></a>
### Parameter

- `startX` – Anfangswelt X, 0..65535.
- `startY` – Anfangswelt Y, 0..65535.
- `startZ` – Anfangshöhe -128..127.
- `finishX` – Zielwelt X, 0..65535.
- `finishY` – Zielwelt Y, 0..65535.
- `finishZ` – Zielhöhe -128..127.
- `map` – Nummer der aktuell geladenen Karte, zum Beispiel UO.WorldNum(). Die andere Karte ergibt ein leeres Array einschließlich passender X/Y/Z.
- `accuracyXY` – Toleranz für X und Y in Zellen: Beide Abweichungen müssen hineinpassen. Der Wert ist auf den Bereich 0..20 begrenzt; 0 erfordert präzises X/Y.
- `accuracyZ` – Höhentoleranz: abs (tatsächliches Z – erforderliches Z), begrenzt durch 0..255. Null erfordert eine genaue Höhe; 255 deaktiviert praktisch die Z-Grenze.
- `run` – Erforderliches kompatibles Laufflag. Die Anfrage bewegt nichts; In dieser Form ist „Optimiert“ immer true, sodass sich bei „Ausführen“ weder die Reihenfolge der Zellen noch die Anzahl der Schritte ändert.
- `maxSteps` – Optionale Begrenzung der Anzahl der Pfadkanten ohne Startpunkt. 0/negativ/abwesend verwenden Sie den allgemeinen Grenzwert 4096. Im Gegensatz zu den beobachteten Veränderungen in NewMoveXY werden hier Zellen berücksichtigt.
- `maxDistance` – Optionale Begrenzung der anfänglichen Entfernung max(abs(dx),abs(dy)) zum Ziel. 0/Abwesenheit deaktiviert es. Dies ist nicht die erlaubte Abweichung während der Durchquerung und nicht die Länge des gefundenen Pfades.
- `avoidMobiles` – true schließt X/Y geladene Zeichen aus, außer self, durch Snapshot zu Beginn des Anrufs; Die Höhe dieses Filters wird nicht berücksichtigt. Der Standardwert ist false. Die normale Kundenfreigabeprüfung gilt weiterhin.
- `avoidStatics` - true schließt eine Zelle mit statischem Eintrag aus, auch wenn dieser befahrbar ist oder sich auf einer anderen Höhe befindet. Der Standardwert ist false. Dabei handelt es sich um einen strengen Filter und nicht nur um ein Verbot unpassierbarer Mauern.
- `allowDoors` – true ermöglicht einen vorläufigen Pfad durch eine gefundene Türkachel, auch wenn die geschlossene Tür die normale Prüfung nicht besteht. Der Standardwert ist false. Die Tür öffnet sich nicht; Zugang, Z und Durchlässigkeit müssen bei der Ausführung erneut überprüft werden.
- `allowDiagonal` - true/absent ermöglicht acht Richtungen mit Winkelprüfung; false – nur vier Vorwärtsrichtungen.

<a name="uo-getpatharray3d-rückgabewert"></a>
### Rückgabewert

Array von `[x,y,z]`-Datensätzen, jedes Feld ist ein int. `[0]` des äußeren Arrays ist der Startpunkt; der letzte Eintrag liegt innerhalb der vorgegebenen Solltoleranz. Die Anzahl der Schritte beträgt ArrayLength(Pfad)-1 nur für ein nicht leeres Array. Ein leeres Array `[]` bedeutet, dass der vollständige gültige Pfad nicht erhalten wurde (Ziel/Karte nicht erreichbar, Einschränkungen oder Suchbeschränkung). Wenn der Startpunkt bereits geeignet ist, wird ein Datensatz zurückgegeben und die Anzahl der Schritte beträgt 0. Der Teilpfad wird nicht zurückgegeben.

<a name="uo-getpatharray3d-verhalten"></a>
### Verhalten

- Das Team berechnet nur die Route; Es startet keine Bewegung und öffnet keine Türen. Verwenden Sie zum Ausführen NewMoveXY/MoveXYZ und überprüfen Sie das eigene Ergebnis.
- Die Suche vermeidet Hindernisse, indem benachbarte Züge als gleich teuer angesehen werden. Auf einer konstanten Karte wird der Weg mit der geringsten Anzahl von Schritten gesucht. Die tatsächliche Durchgängigkeit jeder Rippe wird überprüft, einschließlich der Höhe und Einschränkungen der Diagonalen des Kunden.
- Nicht mehr als 4096 Knoten geöffnet und nicht mehr als 4096 Schritte. Das Arbeitslimit kann zu einem leeren Array führen, selbst wenn ein langer, komplexer Pfad vorhanden ist. Teilen Sie lange Strecken in Abschnitte ein.
- Im Client wird die Berechnung in Abschnitte von bis zu 32 Knoten aufgeteilt, mit einer Budgetprüfung von etwa 1 ms zwischen den Knoten. Die Stornierung wird zwischen den Portionen überprüft. Das Lesen der Karte bleibt im Spielthread; Es ist kein Versprechen einer festen Lesezeit für einzelne Festplatten.
- Die Karte kann sich nach der Überprüfung ändern: Charaktere bewegen sich, Türen schließen sich, der Server korrigiert die Situation. Das resultierende Array ist ein Plan für verfügbare lokale Daten, keine Serverbestätigung.
- SetBadLocation schließt Zellen aus, SetBadObject schließt Bereiche um geeignete geladene Weltobjekte aus. Es wird ein Snapshot Ihrer Laufzeitlisten zum Zeitpunkt der Anfrage verwendet; Verbote von einem anderen Start werden nicht vererbt. Die Startzelle wird nicht auf Status überprüft: Sie wird durch den aufrufenden Code angegeben. Sie können kein beliebiges Z innerhalb einer Wand als gültige Startposition verwenden.

<a name="uo-getpatharray3d-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getpatharray3d-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 4, UO.GetY(), UO.GetZ(), UO.WorldNum(), 0, 0, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getpatharray3d-1-pfad-auf-gleicher-höhe-mit-präziser-toleranz--direktschrift"></a>
#### 1. Pfad auf gleicher Höhe mit präziser Toleranz – Direktschrift

**Parameter und Ablauf:**

- Die ersten drei Werte sind die ursprünglichen X/Y/Z-Werte; Die nächsten drei sind der Zweck.
- map=WorldNum(), accuracyXY=0, accuracyZ=0 erfordern eine genaue Position. run=false löst kein Gehen aus.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var path = UO.GetPathArray3D(x, y, z, x + 4, y, z, UO.WorldNum(), 0, 0, false);
if (Truth(ArrayLength(path) > 0))
{
    UO.Print("Steps: " + Convert.ToString(ArrayLength(path) - 1));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getpatharray3d-2-alle-parameter-mit-filtern-sind-eine-skriptfunktion"></a>
#### 2. Alle Parameter mit Filtern sind eine Skriptfunktion

**Parameter und Ablauf:**

- Ziel 1445/1690/20; accuracyXY=1, accuracyZ=2; run=true bleibt ein Kompatibilitätsflag.
- maxSteps=80, maxDistance=30; avoidMobiles=true, avoidStatics=false, allowDoors=true, allowDiagonal=false. Das Array ist möglicherweise leer.
- Der Türabstand ist eine Planungsannahme; Es gibt keine Garantie für Öffnung und Durchgang.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 20, UO.WorldNum(), 1, 2, true, 80, 30, true, false, true, false);
    UO.Print("Points: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getpatharray3d-3-lesen-sie-den-letzten-erreichten-punkt--skriptklasse"></a>
#### 3. Lesen Sie den letzten erreichten Punkt – Skriptklasse

**Parameter und Ablauf:**

- accuracyXY=2/accuracyZ=5 löst den nächstgelegenen geeigneten Punkt auf; maxSteps=100.
- last ist der letzte Eintrag im Plan, nicht die aktuelle Position des Charakters. Das Team bewegt ihn nicht.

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
        var path = UO.GetPathArray3D(UO.GetX(), UO.GetY(), UO.GetZ(), 1445, 1690, 0, UO.WorldNum(), 2, 5, false, 100);
        var count = ArrayLength(path);
        if (Truth(count > 0))
        {
            var last = path[count - 1];
            UO.Print("X=" + Convert.ToString(last[0]) + " Y=" + Convert.ToString(last[1]) + " Z=" + Convert.ToString(last[2]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getrun"></a>
## UO.GetRun

[Українська](UO-Topic-movement#uo-getrun) · [Русский](RU-UO-Topic-movement#uo-getrun) · [English](EN-UO-Topic-movement#uo-getrun) · [Deutsch](DE-UO-Topic-movement#uo-getrun) · [Français](FR-UO-Topic-movement#uo-getrun) · [Italiano](IT-UO-Topic-movement#uo-getrun) · [Español](ES-UO-Topic-movement#uo-getrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrun) · [日本語](JA-UO-Topic-movement#uo-getrun) · [한국어](KO-UO-Topic-movement#uo-getrun)

<a name="uo-getrun-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.GetRun();
int UO.GetRun(object? arg0);
```

Überprüft die Laufflagge in der letzten bekannten Richtung mobile.

<a name="uo-getrun-parameter"></a>
### Parameter

- `id` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder die Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. GetRun hat auch die Form GetRun() für self.
- `ObjID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder die Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. GetRun hat auch die Form GetRun() für self.
- `MobID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder die Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. GetRun hat auch die Form GetRun() für self.

<a name="uo-getrun-rückgabewert"></a>
### Rückgabewert

int 1 – geladen mobile hat das Direction.Running-Attribut. int 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Die letzte laufende Flagge kann nach dem Stoppen beibehalten werden. Hierbei handelt es sich nicht um die Aktivität der Route, nicht um die Geschwindigkeit oder die Anzahl der verbleibenden Schritte. Um self zu verschieben, verwenden Sie auch Moving().

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-getrun-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Die letzte laufende Flagge kann nach dem Stoppen beibehalten werden. Hierbei handelt es sich nicht um die Aktivität der Route, nicht um die Geschwindigkeit oder die Anzahl der verbleibenden Schritte. Um self zu verschieben, verwenden Sie auch Moving().

<a name="uo-getrun-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getrun-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.GetRun("self");
UO.Print("GetRun: " + Convert.ToString(result));
```

<a name="uo-getrun-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Das Argument self wählt explizit seinen Charakter aus. Zustand – nur 1/0.
- Die letzte laufende Flagge kann nach dem Stoppen beibehalten werden. Hierbei handelt es sich nicht um die Aktivität der Route, nicht um die Geschwindigkeit oder die Anzahl der verbleibenden Schritte. Um self zu verschieben, verwenden Sie auch Moving().

```csharp
var state = UO.GetRun("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="uo-getrun-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- IsNpc schließt Subjekt und unbekanntes Objekt aus. Das Ziel speichert ein einzelnes serial und keinen Live-Verweis auf ein sich änderndes lasttarget.
- Das Ergebnis bezieht sich auf das Feld Direction.Running. Die Daten werden erst aktualisiert, nachdem der Client den entsprechenden Status erhält.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.GetRun(target);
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

<a name="uo-getrun-3-vergleichen-sie-den-zustand-vor-und-nach-der-pause--skriptklasse"></a>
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
            var before = UO.GetRun(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.GetRun(target);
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

<a name="uo-getrunmounttimer"></a>
## UO.GetRunMountTimer

[Українська](UO-Topic-movement#uo-getrunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getrunmounttimer) · [English](EN-UO-Topic-movement#uo-getrunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getrunmounttimer) · [Français](FR-UO-Topic-movement#uo-getrunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getrunmounttimer) · [Español](ES-UO-Topic-movement#uo-getrunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getrunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getrunmounttimer)

<a name="uo-getrunmounttimer-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetRunMountTimer();
```

Zeigt das konfigurierte Intervall eines Pferdelaufschritts in Millisekunden an. Nützlich, um den Modus zu überprüfen, das Timing abzuschätzen und die Einstellung zu speichern, bevor Sie vorübergehend langsamer fahren.

<a name="uo-getrunmounttimer-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getrunmounttimer-rückgabewert"></a>
### Rückgabewert

int von 100 bis einschließlich 2000 – konfiguriertes Intervall in Millisekunden. Der Standardwert ist 100. Dies ist die Anzahl, nicht true/false, nicht ID und nicht die Anzahl der durchlaufenen Zellen.

<a name="uo-getrunmounttimer-verhalten"></a>
### Verhalten

- Die Einstellung gilt für den Fahrmodus. Der standardmäßige und minimal zulässige Wert beträgt 100 ms; die Obergrenze liegt bei 2000 ms. Die anderen drei Modi haben separate Einstellungen.
- Dies ist das lokale Bewegungsintervall des Charakters, nicht Ping, FPS, Pathfinding-Timeout oder gemessene Serverschrittdauer. Eine Erhöhung der Zahl verlangsamt die Bewegung; Eine Verringerung unter das Standardintervall führt nicht zu einer Beschleunigung des Paketversands.
- Das Team selbst setzt sich nicht in Bewegung, besteigt nicht das Reittier und ändert den Geh-/Laufmodus nicht. Der Modus wird während der Fahrt ausgewählt; Der vom Server vorgegebene Geschwindigkeitsmodus und Flug werden vom Client ebenfalls berücksichtigt.
- Die Einstellung ist allgemein für die Bewegung dieses Clients: Sie kann durch manuelle Steuerung, Kartenroute und andere Skripte verwendet werden. Wenn Sie ihn vorübergehend ändern, behalten Sie den vorherigen Wert bei und stellen ihn nach dem Vorgang wieder her. Ändern Sie nicht gleichzeitig einen Modus aus mehreren Verfahren.
- Wende- und Abweichungsschritte unterscheiden sich von normalen Bewegungen. Serverbestätigungen, Kommunikationsverzögerungen und Hindernisse können die tatsächliche Zeit verlängern. Der Client sendet keine Reihe beschleunigter Schritte, um fehlende Frames nachzuholen.

<a name="uo-getrunmounttimer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getrunmounttimer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetRunMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getrunmounttimer-1-überprüfen-sie-das-aktuelle-intervall--direktes-skript"></a>
#### 1. Überprüfen Sie das aktuelle Intervall – direktes Skript

**Parameter und Ablauf:**

- UO.GetRunMountTimer() wird ohne Argumente aufgerufen. delayMs – Laufintervall zu Pferd; andere Modi werden hier nicht gemessen.

```csharp
var delayMs = UO.GetRunMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getrunmounttimer-2-schätzen-sie-den-beitrag-von-verzögerungen-zu-einer-kurzen-route--szenariofunktion"></a>
#### 2. Schätzen Sie den Beitrag von Verzögerungen zu einer kurzen Route – Szenariofunktion

**Parameter und Ablauf:**

- steps=5 ist die Anzahl der auszuwertenden Schritte, kein Befehlsparameter. Die Multiplikation ergibt nur den Beitrag der konfigurierten Verzögerungen; Es handelt sich nicht um eine Zusage der Ankunftszeit oder eine Zeitüberschreitung der Route.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetRunMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getrunmounttimer-3-entfernen-sie-die-zuvor-hinzugefügte-verlangsamung--skriptklasse"></a>
#### 3. Entfernen Sie die zuvor hinzugefügte Verlangsamung – Skriptklasse

**Parameter und Ablauf:**

- vorherige wird mit 100 ms verglichen. Das Standardintervall ist eingestellt, die anderen drei Modi sind gespeichert. Der Charakter weicht der Herausforderung selbst nicht aus.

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
        if (Truth(previous > 100))
        {
            UO.SetRunMountTimer(100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getrununmounttimer"></a>
## UO.GetRunUnMountTimer

[Українська](UO-Topic-movement#uo-getrununmounttimer) · [Русский](RU-UO-Topic-movement#uo-getrununmounttimer) · [English](EN-UO-Topic-movement#uo-getrununmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getrununmounttimer) · [Français](FR-UO-Topic-movement#uo-getrununmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getrununmounttimer) · [Español](ES-UO-Topic-movement#uo-getrununmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getrununmounttimer) · [日本語](JA-UO-Topic-movement#uo-getrununmounttimer) · [한국어](KO-UO-Topic-movement#uo-getrununmounttimer)

<a name="uo-getrununmounttimer-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetRunUnMountTimer();
```

Zeigt das konfigurierte Intervall eines Gehschritts in Millisekunden an. Nützlich, um den Modus zu überprüfen, das Timing abzuschätzen und die Einstellung zu speichern, bevor Sie vorübergehend langsamer fahren.

<a name="uo-getrununmounttimer-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getrununmounttimer-rückgabewert"></a>
### Rückgabewert

int von 200 bis einschließlich 2000 – konfiguriertes Intervall in Millisekunden. Der Standardwert ist 200. Dies ist die Anzahl, nicht true/false, nicht ID und nicht die Anzahl der durchlaufenen Zellen.

<a name="uo-getrununmounttimer-verhalten"></a>
### Verhalten

- Die Einstellung gilt für den Gehmodus. Der standardmäßige und minimal zulässige Wert beträgt 200 ms; die Obergrenze liegt bei 2000 ms. Die anderen drei Modi haben separate Einstellungen.
- Dies ist das lokale Bewegungsintervall des Charakters, nicht Ping, FPS, Pathfinding-Timeout oder gemessene Serverschrittdauer. Eine Erhöhung der Zahl verlangsamt die Bewegung; Eine Verringerung unter das Standardintervall führt nicht zu einer Beschleunigung des Paketversands.
- Das Team selbst setzt sich nicht in Bewegung, besteigt nicht das Reittier und ändert den Geh-/Laufmodus nicht. Der Modus wird während der Fahrt ausgewählt; Der vom Server vorgegebene Geschwindigkeitsmodus und Flug werden vom Client ebenfalls berücksichtigt.
- Die Einstellung ist allgemein für die Bewegung dieses Clients: Sie kann durch manuelle Steuerung, Kartenroute und andere Skripte verwendet werden. Wenn Sie ihn vorübergehend ändern, behalten Sie den vorherigen Wert bei und stellen ihn nach dem Vorgang wieder her. Ändern Sie nicht gleichzeitig einen Modus aus mehreren Verfahren.
- Wende- und Abweichungsschritte unterscheiden sich von normalen Bewegungen. Serverbestätigungen, Kommunikationsverzögerungen und Hindernisse können die tatsächliche Zeit verlängern. Der Client sendet keine Reihe beschleunigter Schritte, um fehlende Frames nachzuholen.

<a name="uo-getrununmounttimer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getrununmounttimer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetRunUnMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getrununmounttimer-1-überprüfen-sie-das-aktuelle-intervall--direktes-skript"></a>
#### 1. Überprüfen Sie das aktuelle Intervall – direktes Skript

**Parameter und Ablauf:**

- UO.GetRunUnmountTimer() wird ohne Argumente aufgerufen. delayMs – Intervall des Laufens zu Fuß; andere Modi werden hier nicht gemessen.

```csharp
var delayMs = UO.GetRunUnMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getrununmounttimer-2-schätzen-sie-den-beitrag-von-verzögerungen-zu-einer-kurzen-route--szenariofunktion"></a>
#### 2. Schätzen Sie den Beitrag von Verzögerungen zu einer kurzen Route – Szenariofunktion

**Parameter und Ablauf:**

- steps=5 ist die Anzahl der auszuwertenden Schritte, kein Befehlsparameter. Die Multiplikation ergibt nur den Beitrag der konfigurierten Verzögerungen; Es handelt sich nicht um eine Zusage der Ankunftszeit oder eine Zeitüberschreitung der Route.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetRunUnMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getrununmounttimer-3-entfernen-sie-die-zuvor-hinzugefügte-verlangsamung--skriptklasse"></a>
#### 3. Entfernen Sie die zuvor hinzugefügte Verlangsamung – Skriptklasse

**Parameter und Ablauf:**

- vorherige wird mit 200 ms verglichen. Das Standardintervall ist eingestellt, die anderen drei Modi sind gespeichert. Der Charakter weicht der Herausforderung selbst nicht aus.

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
        if (Truth(previous > 200))
        {
            UO.SetRunUnmountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getwalkmounttimer"></a>
## UO.GetWalkMountTimer

[Українська](UO-Topic-movement#uo-getwalkmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkmounttimer)

<a name="uo-getwalkmounttimer-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetWalkMountTimer();
```

Zeigt das konfigurierte Intervall eines Schrittes beim Pferderücken in Millisekunden an. Nützlich, um den Modus zu überprüfen, das Timing abzuschätzen und die Einstellung zu speichern, bevor Sie vorübergehend langsamer fahren.

<a name="uo-getwalkmounttimer-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getwalkmounttimer-rückgabewert"></a>
### Rückgabewert

int von 200 bis einschließlich 2000 – konfiguriertes Intervall in Millisekunden. Der Standardwert ist 200. Dies ist die Anzahl, nicht true/false, nicht ID und nicht die Anzahl der durchlaufenen Zellen.

<a name="uo-getwalkmounttimer-verhalten"></a>
### Verhalten

- Die Einstellung gilt für den Fahrmodus. Der standardmäßige und minimal zulässige Wert beträgt 200 ms; die Obergrenze liegt bei 2000 ms. Die anderen drei Modi haben separate Einstellungen.
- Dies ist das lokale Bewegungsintervall des Charakters, nicht Ping, FPS, Pathfinding-Timeout oder gemessene Serverschrittdauer. Eine Erhöhung der Zahl verlangsamt die Bewegung; Eine Verringerung unter das Standardintervall führt nicht zu einer Beschleunigung des Paketversands.
- Das Team selbst setzt sich nicht in Bewegung, besteigt nicht das Reittier und ändert den Geh-/Laufmodus nicht. Der Modus wird während der Fahrt ausgewählt; Der vom Server vorgegebene Geschwindigkeitsmodus und Flug werden vom Client ebenfalls berücksichtigt.
- Die Einstellung ist allgemein für die Bewegung dieses Clients: Sie kann durch manuelle Steuerung, Kartenroute und andere Skripte verwendet werden. Wenn Sie ihn vorübergehend ändern, behalten Sie den vorherigen Wert bei und stellen ihn nach dem Vorgang wieder her. Ändern Sie nicht gleichzeitig einen Modus aus mehreren Verfahren.
- Wende- und Abweichungsschritte unterscheiden sich von normalen Bewegungen. Serverbestätigungen, Kommunikationsverzögerungen und Hindernisse können die tatsächliche Zeit verlängern. Der Client sendet keine Reihe beschleunigter Schritte, um fehlende Frames nachzuholen.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-getwalkmounttimer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getwalkmounttimer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetWalkMountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getwalkmounttimer-1-überprüfen-sie-das-aktuelle-intervall--direktes-skript"></a>
#### 1. Überprüfen Sie das aktuelle Intervall – direktes Skript

**Parameter und Ablauf:**

- UO.GetWalkMountTimer() wird ohne Argumente aufgerufen. delayMs – Intervall des Gehens zu Pferd; andere Modi werden hier nicht gemessen.

```csharp
var delayMs = UO.GetWalkMountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getwalkmounttimer-2-schätzen-sie-den-beitrag-von-verzögerungen-zu-einer-kurzen-route--szenariofunktion"></a>
#### 2. Schätzen Sie den Beitrag von Verzögerungen zu einer kurzen Route – Szenariofunktion

**Parameter und Ablauf:**

- steps=5 ist die Anzahl der auszuwertenden Schritte, kein Befehlsparameter. Die Multiplikation ergibt nur den Beitrag der konfigurierten Verzögerungen; Es handelt sich nicht um eine Zusage der Ankunftszeit oder eine Zeitüberschreitung der Route.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetWalkMountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getwalkmounttimer-3-entfernen-sie-die-zuvor-hinzugefügte-verlangsamung--skriptklasse"></a>
#### 3. Entfernen Sie die zuvor hinzugefügte Verlangsamung – Skriptklasse

**Parameter und Ablauf:**

- vorherige wird mit 200 ms verglichen. Das Standardintervall ist eingestellt, die anderen drei Modi sind gespeichert. Der Charakter weicht der Herausforderung selbst nicht aus.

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
        if (Truth(previous > 200))
        {
            UO.SetWalkMountTimer(200);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getwalkunmounttimer"></a>
## UO.GetWalkUnmountTimer

[Українська](UO-Topic-movement#uo-getwalkunmounttimer) · [Русский](RU-UO-Topic-movement#uo-getwalkunmounttimer) · [English](EN-UO-Topic-movement#uo-getwalkunmounttimer) · [Deutsch](DE-UO-Topic-movement#uo-getwalkunmounttimer) · [Français](FR-UO-Topic-movement#uo-getwalkunmounttimer) · [Italiano](IT-UO-Topic-movement#uo-getwalkunmounttimer) · [Español](ES-UO-Topic-movement#uo-getwalkunmounttimer) · [繁體中文](ZH-TW-UO-Topic-movement#uo-getwalkunmounttimer) · [日本語](JA-UO-Topic-movement#uo-getwalkunmounttimer) · [한국어](KO-UO-Topic-movement#uo-getwalkunmounttimer)

<a name="uo-getwalkunmounttimer-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.GetWalkUnmountTimer();
```

Zeigt das konfigurierte Intervall eines Gehschritts in Millisekunden an. Nützlich, um den Modus zu überprüfen, das Timing abzuschätzen und die Einstellung zu speichern, bevor Sie vorübergehend langsamer fahren.

<a name="uo-getwalkunmounttimer-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-getwalkunmounttimer-rückgabewert"></a>
### Rückgabewert

int von 400 bis einschließlich 2000 – konfiguriertes Intervall in Millisekunden. Der Standardwert ist 400. Dies ist die Anzahl, nicht true/false, nicht ID und nicht die Anzahl der durchlaufenen Zellen.

<a name="uo-getwalkunmounttimer-verhalten"></a>
### Verhalten

- Die Einstellung gilt für den Gehmodus. Der standardmäßige und minimal zulässige Wert beträgt 400 ms; die Obergrenze liegt bei 2000 ms. Die anderen drei Modi haben separate Einstellungen.
- Dies ist das lokale Bewegungsintervall des Charakters, nicht Ping, FPS, Pathfinding-Timeout oder gemessene Serverschrittdauer. Eine Erhöhung der Zahl verlangsamt die Bewegung; Eine Verringerung unter das Standardintervall führt nicht zu einer Beschleunigung des Paketversands.
- Das Team selbst setzt sich nicht in Bewegung, besteigt nicht das Reittier und ändert den Geh-/Laufmodus nicht. Der Modus wird während der Fahrt ausgewählt; Der vom Server vorgegebene Geschwindigkeitsmodus und Flug werden vom Client ebenfalls berücksichtigt.
- Die Einstellung ist allgemein für die Bewegung dieses Clients: Sie kann durch manuelle Steuerung, Kartenroute und andere Skripte verwendet werden. Wenn Sie ihn vorübergehend ändern, behalten Sie den vorherigen Wert bei und stellen ihn nach dem Vorgang wieder her. Ändern Sie nicht gleichzeitig einen Modus aus mehreren Verfahren.
- Wende- und Abweichungsschritte unterscheiden sich von normalen Bewegungen. Serverbestätigungen, Kommunikationsverzögerungen und Hindernisse können die tatsächliche Zeit verlängern. Der Client sendet keine Reihe beschleunigter Schritte, um fehlende Frames nachzuholen.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-getwalkunmounttimer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-getwalkunmounttimer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.GetWalkUnmountTimer();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getwalkunmounttimer-1-überprüfen-sie-das-aktuelle-intervall--direktes-skript"></a>
#### 1. Überprüfen Sie das aktuelle Intervall – direktes Skript

**Parameter und Ablauf:**

- UO.GetWalkUnmountTimer() wird ohne Argumente aufgerufen. delayMs – Gehintervall; andere Modi werden hier nicht gemessen.

```csharp
var delayMs = UO.GetWalkUnmountTimer();
UO.Print("Movement delay, ms: " + Convert.ToString(delayMs));
```

<a name="uo-getwalkunmounttimer-2-schätzen-sie-den-beitrag-von-verzögerungen-zu-einer-kurzen-route--szenariofunktion"></a>
#### 2. Schätzen Sie den Beitrag von Verzögerungen zu einer kurzen Route – Szenariofunktion

**Parameter und Ablauf:**

- steps=5 ist die Anzahl der auszuwertenden Schritte, kein Befehlsparameter. Die Multiplikation ergibt nur den Beitrag der konfigurierten Verzögerungen; Es handelt sich nicht um eine Zusage der Ankunftszeit oder eine Zeitüberschreitung der Route.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var steps = 5;
    var delayMs = UO.GetWalkUnmountTimer();
    var estimateMs = steps * delayMs;
    UO.Print("Step-delay budget, ms: " + Convert.ToString(estimateMs));
    return null;
}
```

<a name="uo-getwalkunmounttimer-3-entfernen-sie-die-zuvor-hinzugefügte-verlangsamung--skriptklasse"></a>
#### 3. Entfernen Sie die zuvor hinzugefügte Verlangsamung – Skriptklasse

**Parameter und Ablauf:**

- vorherige wird mit 400 ms verglichen. Das Standardintervall ist eingestellt, die anderen drei Modi sind gespeichert. Der Charakter weicht der Herausforderung selbst nicht aus.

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
        if (Truth(previous > 400))
        {
            UO.SetWalkUnmountTimer(400);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ismoving"></a>
## UO.IsMoving

[Українська](UO-Topic-movement#uo-ismoving) · [Русский](RU-UO-Topic-movement#uo-ismoving) · [English](EN-UO-Topic-movement#uo-ismoving) · [Deutsch](DE-UO-Topic-movement#uo-ismoving) · [Français](FR-UO-Topic-movement#uo-ismoving) · [Italiano](IT-UO-Topic-movement#uo-ismoving) · [Español](ES-UO-Topic-movement#uo-ismoving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-ismoving) · [日本語](JA-UO-Topic-movement#uo-ismoving) · [한국어](KO-UO-Topic-movement#uo-ismoving)

<a name="uo-ismoving-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsMoving();
```

Überprüft die Bewegung Ihres Charakters.

<a name="uo-ismoving-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-ismoving-rückgabewert"></a>
### Rückgabewert

int bool (1/0): 1 – automatischer Pathfinder ist aktiv oder es gibt noch Schritte in der Warteschlange des Charakters; 0 – beide fehlen oder das Zeichen ist nicht geladen. Dies ist keine Bestätigung über das Erreichen eines Ziels oder die Anzahl der Schritte.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-ismoving-verhalten"></a>
### Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

<a name="uo-ismoving-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-ismoving-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsMoving();
UO.Print("IsMoving: " + Convert.ToString(result));
```

<a name="uo-ismoving-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv – Nummer 1 oder 0; Der Nachrichtentext dient als Beispiel für die Verzweigungsverarbeitung.
- 1 – der automatische Pathfinder ist aktiv oder es befinden sich noch Schritte in der Warteschlange des Charakters; 0 – beide fehlen oder das Zeichen ist nicht geladen. Dies ist keine Bestätigung über das Erreichen eines Ziels oder die Anzahl der Schritte.

```csharp
var active = UO.IsMoving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ismoving-2-die-überprüfung-der-anwesenheit-eines-zeichens-ist-eine-funktion-des-skripts"></a>
#### 2. Die Überprüfung der Anwesenheit eines Zeichens ist eine Funktion des Skripts

**Parameter und Ablauf:**

- Der Befehl hat kein Objektargument: Auch nach Exists(self) liest er nur seinen eigenen Zustand.
- Exists(self) prüft die Auslastung des Spielers getrennt von der angeforderten Flagge. Zwischen den Schecks kann sich die Welt verändern.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.IsMoving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ismoving-3-bemerken-sie-zustandsänderungen-ohne-endlos-warten-zu-müssen--skriptklasse"></a>
#### 3. Bemerken Sie Zustandsänderungen, ohne endlos warten zu müssen – Skriptklasse

**Parameter und Ablauf:**

- Die beiden Aufrufe ohne Argumente lauten self; UO.Wait(500) – eine halbe Sekunde pausieren.
- Es werden zwei Flag-Snapshots verglichen. Übergänge zwischen den Aufnahmen können übersprungen werden; Es handelt sich nicht um ein Abonnement für alle Serverereignisse.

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
        var before = UO.IsMoving();
        await Delay(500);
        var after = UO.IsMoving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isrunning"></a>
## UO.IsRunning

[Українська](UO-Topic-movement#uo-isrunning) · [Русский](RU-UO-Topic-movement#uo-isrunning) · [English](EN-UO-Topic-movement#uo-isrunning) · [Deutsch](DE-UO-Topic-movement#uo-isrunning) · [Français](FR-UO-Topic-movement#uo-isrunning) · [Italiano](IT-UO-Topic-movement#uo-isrunning) · [Español](ES-UO-Topic-movement#uo-isrunning) · [繁體中文](ZH-TW-UO-Topic-movement#uo-isrunning) · [日本語](JA-UO-Topic-movement#uo-isrunning) · [한국어](KO-UO-Topic-movement#uo-isrunning)

<a name="uo-isrunning-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.IsRunning(object? arg0);
```

Überprüft die Laufflagge in der letzten bekannten Richtung mobile.

<a name="uo-isrunning-parameter"></a>
### Parameter

- `id` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Das Argument ist erforderlich; Bestehen Sie für sich selbst self.
- `ObjID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Das Argument ist erforderlich; Bestehen Sie für sich selbst self.
- `MobID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Das Argument ist erforderlich; Bestehen Sie für sich selbst self.

<a name="uo-isrunning-rückgabewert"></a>
### Rückgabewert

int 1 – geladen mobile hat das Direction.Running-Attribut. int 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Die letzte laufende Flagge kann nach dem Stoppen beibehalten werden. Hierbei handelt es sich nicht um die Aktivität der Route, nicht um die Geschwindigkeit oder die Anzahl der verbleibenden Schritte. Um self zu verschieben, verwenden Sie auch Moving().

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-isrunning-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Die letzte laufende Flagge kann nach dem Stoppen beibehalten werden. Hierbei handelt es sich nicht um die Aktivität der Route, nicht um die Geschwindigkeit oder die Anzahl der verbleibenden Schritte. Um self zu verschieben, verwenden Sie auch Moving().

<a name="uo-isrunning-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-isrunning-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.IsRunning("self");
UO.Print("IsRunning: " + Convert.ToString(result));
```

<a name="uo-isrunning-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Das Argument self wählt explizit seinen Charakter aus. Zustand – nur 1/0.
- Die letzte laufende Flagge kann nach dem Stoppen beibehalten werden. Hierbei handelt es sich nicht um die Aktivität der Route, nicht um die Geschwindigkeit oder die Anzahl der verbleibenden Schritte. Um self zu verschieben, verwenden Sie auch Moving().

```csharp
var state = UO.IsRunning("self");
var moving = UO.Moving();
UO.Print("Running flag: " + Convert.ToString(state));
UO.Print("Self movement active: " + Convert.ToString(moving));
```

<a name="uo-isrunning-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- IsNpc schließt Subjekt und unbekanntes Objekt aus. Das Ziel speichert ein einzelnes serial und keinen Live-Verweis auf ein sich änderndes lasttarget.
- Das Ergebnis bezieht sich auf das Feld Direction.Running. Die Daten werden erst aktualisiert, nachdem der Client den entsprechenden Status erhält.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsRunning(target);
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

<a name="uo-isrunning-3-vergleichen-sie-den-zustand-vor-und-nach-der-pause--skriptklasse"></a>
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
            var before = UO.IsRunning(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsRunning(target);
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

<a name="uo-laststepquseddoor"></a>
## UO.LastStepQUsedDoor

[Українська](UO-Topic-movement#uo-laststepquseddoor) · [Русский](RU-UO-Topic-movement#uo-laststepquseddoor) · [English](EN-UO-Topic-movement#uo-laststepquseddoor) · [Deutsch](DE-UO-Topic-movement#uo-laststepquseddoor) · [Français](FR-UO-Topic-movement#uo-laststepquseddoor) · [Italiano](IT-UO-Topic-movement#uo-laststepquseddoor) · [Español](ES-UO-Topic-movement#uo-laststepquseddoor) · [繁體中文](ZH-TW-UO-Topic-movement#uo-laststepquseddoor) · [日本語](JA-UO-Topic-movement#uo-laststepquseddoor) · [한국어](KO-UO-Topic-movement#uo-laststepquseddoor)

<a name="uo-laststepquseddoor-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.LastStepQUsedDoor();
dynamic UO.LastStepQUsedDoor(object? arg0);
```

Liest oder ändert manuell das Flag für den Türöffnungsversuch des letzten StepQ-Befehls.

<a name="uo-laststepquseddoor-parameter"></a>
### Parameter

- `value` – Optionale Ganzzahl. Genau diese Zahl wird mit dem Argument gespeichert; Ohne Argument wird der Lesevorgang durchgeführt.

<a name="uo-laststepquseddoor-rückgabewert"></a>
### Rückgabewert

int – gespeicherte Markierung. Das übliche StepQ setzt es auf 0 zurück und zeichnet, wenn moveOpenDoor aktiviert ist, das Ergebnis von TryOpenDoorForStep auf: 1, wenn ein Versuch erkannt wird, andernfalls 0. Das manuelle Formular erlaubt andere Nummern. Dies ist keine serial-Tür oder Bestätigung ihrer Öffnung.

<a name="uo-laststepquseddoor-verhalten"></a>
### Verhalten

- Die Prüfung liest den Türstatus nicht vom Server. Der Fallback-Aufruf OpenDoor verändert die Nullmarke nicht.
- Wenn StepQ aufgrund der Verbindung/Ausdauer vorzeitig fehlschlägt, ist der Reset noch nicht durchgeführt, sodass der vorherige Wert möglicherweise bestehen bleibt.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-laststepquseddoor-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-laststepquseddoor-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.LastStepQUsedDoor();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-laststepquseddoor-1-lesemarkierung--direktes-skript"></a>
#### 1. Lesemarkierung – direktes Skript

**Parameter und Ablauf:**

- Ohne Argumente wird die gespeicherte Nummer gelesen.
- Verwenden Sie es nicht wie ID für UseObject.

```csharp
UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
```

<a name="uo-laststepquseddoor-2-vor-dem-ausführen-eines-schrittes-zurücksetzen--skriptfunktion"></a>
#### 2. Vor dem Ausführen eines Schrittes zurücksetzen – Skriptfunktion

**Parameter und Ablauf:**

- value=0 löscht die vorherige Markierung. Richtung=2 — E; run=false.
- Das StepQ-Ergebnis und die Türmarke haben unterschiedliche Bedeutungen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.LastStepQUsedDoor(0);
    var status = UO.StepQ(2, false);
    UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
    return null;
}
```

<a name="uo-laststepquseddoor-3-markierung-speichern-und-wiederherstellen--skriptklasse"></a>
#### 3. Markierung speichern und wiederherstellen – Skriptklasse

**Parameter und Ablauf:**

- previous – gespeicherter Wert.
- Bei der manuellen Wiederherstellung wird keine Aktion an der Tür ausgeführt.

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
        var previous = UO.LastStepQUsedDoor();
        UO.LastStepQUsedDoor(0);
        UO.Print(Convert.ToString(UO.LastStepQUsedDoor()));
        UO.LastStepQUsedDoor(previous);
        return null;
    }
}
```

---

<a name="uo-move"></a>
## UO.Move

[Українська](UO-Topic-movement#uo-move) · [Русский](RU-UO-Topic-movement#uo-move) · [English](EN-UO-Topic-movement#uo-move) · [Deutsch](DE-UO-Topic-movement#uo-move) · [Français](FR-UO-Topic-movement#uo-move) · [Italiano](IT-UO-Topic-movement#uo-move) · [Español](ES-UO-Topic-movement#uo-move) · [繁體中文](ZH-TW-UO-Topic-movement#uo-move) · [日本語](JA-UO-Topic-movement#uo-move) · [한국어](KO-UO-Topic-movement#uo-move)

<a name="uo-move-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Move();
```

Liest, ob es eine automatische Route oder noch nicht abgeschlossene Zeichenschritte gibt.

<a name="uo-move-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-move-rückgabewert"></a>
### Rückgabewert

int 1 – Pathfinder ist aktiv oder Schritte verbleiben in der Charakteranimationswarteschlange; 0 – beide fehlen oder das Zeichen ist nicht geladen. Dies ist nicht die Anzahl der Schritte, das Ergebnis des Erreichens eines früheren Ziels oder ein Zeichen dafür, dass man die Maus hält.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-move-verhalten"></a>
### Verhalten

- Der Befehl liest nur den Status. Wenn das Ergebnis ungleich Null ist, wird der kompatible Timer TicksAnim aktualisiert. Per Maus/Tasten angeforderte Schritte werden auch gezählt, solange sie in der Warteschlange verbleiben.
- Um die automatische Route zu stoppen, verwenden Sie MoverStop. MoveOff steuert andere Tastaturschritte.

<a name="uo-move-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-move-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Move();
UO.Print("Move: " + Convert.ToString(result));
```

<a name="uo-move-1-status-anzeigen--direktes-skript"></a>
#### 1. Status anzeigen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.
- 0 beweist nicht, dass das Ziel erreicht wurde: Die Route hätte abgebrochen werden können.

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

<a name="uo-move-2-unbedingt-auf-stopp-warten--skriptfunktion"></a>
#### 2. Unbedingt auf Stopp warten – Skriptfunktion

**Parameter und Ablauf:**

- 100 wartet über 50 ms und legt den ungefähren Grenzwert von 5 Sekunden fest.
- Durch die Durchführung dieser Prüfung wird die Bewegung selbst nicht gestartet oder gestoppt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Move()) && Truth(attempts < 100))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    UO.Print("Still moving: " + Convert.ToString(UO.Move()));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-move-3-aktive-route-stoppen--skriptklasse"></a>
#### 3. Aktive Route stoppen – Skriptklasse

**Parameter und Ablauf:**

- Move() prüft auf Aktivität, MoverStop() entfernt die Route.
- Bereits gesendete Pakete können weiterhin vom Server bestätigt werden.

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
        if (Truth(UO.Move()))
        {
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-moveoff"></a>
## UO.MoveOff

[Українська](UO-Topic-movement#uo-moveoff) · [Русский](RU-UO-Topic-movement#uo-moveoff) · [English](EN-UO-Topic-movement#uo-moveoff) · [Deutsch](DE-UO-Topic-movement#uo-moveoff) · [Français](FR-UO-Topic-movement#uo-moveoff) · [Italiano](IT-UO-Topic-movement#uo-moveoff) · [Español](ES-UO-Topic-movement#uo-moveoff) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveoff) · [日本語](JA-UO-Topic-movement#uo-moveoff) · [한국어](KO-UO-Topic-movement#uo-moveoff)

<a name="uo-moveoff-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.MoveOff();
```

Deaktiviert kompatible PMove-Schlüsselschritte.

<a name="uo-moveoff-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-moveoff-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; es ist nicht true/false oder die Anzahl der Schritte.

<a name="uo-moveoff-verhalten"></a>
### Verhalten

- Ändert das Flag MoveEnabled im Laufzeitzustand. Dies ist keine universelle Zeichensperre: NewMoveXY, MoveXYZ, Step und die Maus werden nicht von diesem Flag gesteuert.
- MoveOff stoppt einen bereits laufenden Pathfinder nicht; es erfordert MoverStop.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-moveoff-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-moveoff-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.MoveOff");
UO.MoveOff();
```

<a name="uo-moveoff-1-schlüsselschrittauflösung-ändern--direktes-skript"></a>
#### 1. Schlüsselschrittauflösung ändern – Direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.
- Das PMove-Flag wird ohne Rückgabewert geändert.

```csharp
UO.MoveOff();
```

<a name="uo-moveoff-2-nächste-pmove-skriptfunktion-explizit-zulassen"></a>
#### 2. Nächste PMove-Skriptfunktion explizit zulassen

**Parameter und Ablauf:**

- MoveOn ermöglicht wichtige Schritte vor PMove; MoveOff schaltet sich nach dem normalen Abschluss aus.
- Dies sind sequentielle Befehle; Eine deaktivierte Flagge bedeutet nicht für alle Verfahren einen Notstopp.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

<a name="uo-moveoff-3-schritte-ausschalten-und-automatische-route-separat-entfernen--skriptklasse"></a>
#### 3. Schritte ausschalten und automatische Route separat entfernen – Skriptklasse

**Parameter und Ablauf:**

- Die beiden Teams steuern unterschiedliche Bewegungsmechanismen.
- Move() liest die automatische Route; Betrachten Sie es nicht als Test von MoveEnabled.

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
        UO.MoveOff();
        UO.MoverStop();
        UO.Print(Convert.ToString(UO.Move()));
        return null;
    }
}
```

---

<a name="uo-moveon"></a>
## UO.MoveOn

[Українська](UO-Topic-movement#uo-moveon) · [Русский](RU-UO-Topic-movement#uo-moveon) · [English](EN-UO-Topic-movement#uo-moveon) · [Deutsch](DE-UO-Topic-movement#uo-moveon) · [Français](FR-UO-Topic-movement#uo-moveon) · [Italiano](IT-UO-Topic-movement#uo-moveon) · [Español](ES-UO-Topic-movement#uo-moveon) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveon) · [日本語](JA-UO-Topic-movement#uo-moveon) · [한국어](KO-UO-Topic-movement#uo-moveon)

<a name="uo-moveon-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.MoveOn();
```

Ermöglicht kompatible PMove-Schlüsselschritte.

<a name="uo-moveon-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-moveon-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; es ist nicht true/false oder die Anzahl der Schritte.

<a name="uo-moveon-verhalten"></a>
### Verhalten

- Ändert das Flag MoveEnabled im Laufzeitzustand. Dies ist keine universelle Zeichensperre: NewMoveXY, MoveXYZ, Step und die Maus werden nicht von diesem Flag gesteuert.
- MoveOff stoppt einen bereits laufenden Pathfinder nicht; es erfordert MoverStop.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-moveon-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-moveon-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.MoveOn");
UO.MoveOn();
```

<a name="uo-moveon-1-schlüsselschrittauflösung-ändern--direktes-skript"></a>
#### 1. Schlüsselschrittauflösung ändern – Direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.
- Das PMove-Flag wird ohne Rückgabewert geändert.

```csharp
UO.MoveOn();
```

<a name="uo-moveon-2-nächste-pmove-skriptfunktion-explizit-zulassen"></a>
#### 2. Nächste PMove-Skriptfunktion explizit zulassen

**Parameter und Ablauf:**

- MoveOn ermöglicht wichtige Schritte vor PMove; MoveOff schaltet sich nach dem normalen Abschluss aus.
- Dies sind sequentielle Befehle; Eine deaktivierte Flagge bedeutet nicht für alle Verfahren einen Notstopp.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveOn();
    UO.PMove(UO.GetX() + 1, UO.GetY());
    UO.MoveOff();
    return null;
}
```

<a name="uo-moveon-3-schlüsselbewegung-vor-pmove-wiederherstellen--skriptklasse"></a>
#### 3. Schlüsselbewegung vor PMove wiederherstellen – Skriptklasse

**Parameter und Ablauf:**

- MoveOn aktiviert kompatible PMove-Schlüsselschritte und gibt keinen Wert zurück. Das Ergebnis der Bewegung wird anhand der Koordinaten überprüft; MoveOn steuert nicht alle Bewegungsmodi.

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
        UO.MoveOn();
        int destinationX = UO.GetX() + 1;
        int destinationY = UO.GetY();
        UO.PMove(destinationX, destinationY);
        UO.Print($"Reached requested tile: {UO.GetX() == destinationX && UO.GetY() == destinationY}");
        return null;
    }
}
```

---

<a name="uo-movexy"></a>
## UO.MoveXY

[Українська](UO-Topic-movement#uo-movexy) · [Русский](RU-UO-Topic-movement#uo-movexy) · [English](EN-UO-Topic-movement#uo-movexy) · [Deutsch](DE-UO-Topic-movement#uo-movexy) · [Français](FR-UO-Topic-movement#uo-movexy) · [Italiano](IT-UO-Topic-movement#uo-movexy) · [Español](ES-UO-Topic-movement#uo-movexy) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexy) · [日本語](JA-UO-Topic-movement#uo-movexy) · [한국어](KO-UO-Topic-movement#uo-movexy)

<a name="uo-movexy-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.MoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Verschiebt das Zeichen mit fünf erforderlichen Parametern nach X/Y und wartet auf das Ergebnis.

<a name="uo-movexy-parameter"></a>
### Parameter

- `Xdst` – Weltkoordinate X des Ziels, 0..65535. Dies ist nicht serial oder eine Position innerhalb eines Gumps.
- `x` – Weltkoordinate X des Ziels, 0..65535. Dies ist nicht serial oder eine Position innerhalb eines Gumps.
- `Ydst` – Welt-Y-Koordinate des Ziels, 0..65535.
- `y` – Welt-Y-Koordinate des Ziels, 0..65535.
- `Optimized` - true – normaler Such- und Überprüfungsmodus für den Weg vorwärts; false – reduzierte Heuristik und Überprüfung des nächsten Schritts. false deaktiviert die Hindernisvermeidung nicht.
- `Accuracy` – Toleranz für X und Y in Zellen: Beide Abweichungen müssen hineinpassen. Der Wert ist auf den Bereich 0..20 begrenzt; 0 erfordert präzises X/Y.
- `Running` – true/1 – Anforderung ausführen, false/0 – Schritt. Es bestehen weiterhin Verzögerungen bei der Serverbewegung. Es ist kein Geschwindigkeitsmultiplikator.

<a name="uo-movexy-rückgabewert"></a>
### Rückgabewert

int 1 – am Ende der Prüfung befindet sich der Charakter in der vorgegebenen Toleranz X/Y/Z, auch wenn er bereits vor der Herausforderung dort war. int 0 – ungültige Koordinaten, Startfehler, nicht erreichter Punkt oder ausgelöste Stoppbedingung. Es kommt nicht auf die Anzahl der Schritte oder serial an; Im Falle einer Notfallstornierung wird der Vorgang abgebrochen, anstatt normal zurückzukehren 0.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-movexy-verhalten"></a>
### Verhalten

- Die vollständige A*-Route wird vor dem ersten Schritt in kurzen Abschnitten zwischen Client-Updates erstellt. Bei Optimized=true werden die nächsten 4 Zellen des Pfades überprüft; wenn false der nächste Schritt ist. Hierbei handelt es sich um eine Überprüfung des bereits berechneten Pfades und nicht der Entfernung der gesamten Route und nicht der Umleitungsregler beim Bewegen der Maus.
- Serverausfall DenyWalk oder ein neues Hindernis erfordert eine Neuberechnung von der aktuellen Position nach Abschluss der Schrittwarteschlange. Die Anzahl der Wiederholungen und die Häufigkeit der Neuberechnung sind begrenzt; Kein Weg darf die Bewegung mit 0 beenden.
- Die Route gehört zu der Prozedur, die sie gestartet hat: Ihr Notstopp bricht den verbleibenden automatischen Pfad ab. Wenn die Route bereits durch einen anderen Lauf oder Benutzer ersetzt wurde, hat die Stornierung des vorherigen Eigentümers keine Auswirkungen auf die neue Route. Bereits gesendete Schritte werden nicht zurückgerufen.
- SetBadLocation und SetBadObject werden beim Start der Route als Momentaufnahme der Verbote der aktuellen Laufzeit verwendet. Sie werden bei der internen Neuberechnung gespeichert. Das Ändern oder Löschen von Listen wirkt sich auf die nächste Route aus, anstatt eine bereits laufende Route zu überschreiben.
- Nach Annahme der Anfrage wartet der Aufruf auf den Skript-Thread. Die anfängliche Suche und Neuberechnung werden für den Spielstream in Blöcken durchgeführt: maximal 32 Knotenerweiterung und ein weiches Budget von etwa 1 ms pro Block. Eine aufwändige Zellenkontrolle oder Kartenlesung kann dieses Budget sprengen. Zwischen den einzelnen Abschnitten führt der Client weiterhin Aktualisierungen durch. Das Gesamtsuchlimit beträgt weiterhin 10000 Knoten.
- Die Zeitüberschreitung wird gezählt, nachdem die Anfrage angenommen wurde, und umfasst nachfolgende Teile der Suche und Neuberechnung. stopOnStuck betrachtet eine laufende Suche nicht als steckengebliebenes Zeichen; Nach Abschluss der Planung werden keine Positionsänderungen mehr berücksichtigt. Das abschließende 1/0 überprüft die tatsächlichen Koordinaten, nicht nur die Bereitschaft des Pfades.
- Das Ergebnis berücksichtigt die lokale Position des Kunden; Eine nachträgliche Serverkorrektur ist weiterhin möglich. Das Ausführen konkurrierender Bewegungsbefehle aus verschiedenen Routinen verändert die Gesamtroute des Charakters.
- Die Einstellungen moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost und moveBetweenTwoCorners wirken sich auf die Leistung aus. Explizites avoidMobiles/openDoors überschreibt die entsprechenden Werte für diesen Aufruf.
- Das Ergebnis 0 gibt keinen Aufschluss über die genaue Ursache. Überprüfen Sie Koordinaten, Verbindung, Ausdauer und Protokoll. Wiederholen Sie die Bewegung nicht endlos ohne UO.Wait und eine Begrenzung der Versuche.
- Beim Aufruf wird das Ziel Z übernommen, Toleranz Z=255. Für zusätzliche Einschränkungen verwenden Sie NewMoveXY; um die Höhe auszuwählen - MoveXYZ.
- Die Hauptbrücke zeichnet die Anfragenummer, Spieler-/Pathfinder-/Karteninstanzen und den Kartenindex auf. Eine neue Anfrage, Kontextänderung oder endgültige Ablehnung ergibt 0; Die Prüfung wird nach dem Auslesen der Koordinaten und dem letzten Rückruf wiederholt. Timeout, maxSteps und Callback=0 stoppen nur die gespeicherte Anfrage, keine neue fremde Route. Vorübergehend gesperrt, während die Wiederherstellung noch aktiv ist, der Ballbesitz nicht verloren geht: Das Warten geht weiter. Für externe Legacy-Bridges ohne IApiMovementOwnershipBridge bleibt der bisherige kompatible Mechanismus erhalten.
- Der allgemeine Pathfinder speichert bis zu 8 temporäre X/Y/Z-Richtungsverbote für 2000 ms, nur bei abgelehnter Bewegung der entsprechenden aktiven Anfrage. Rotation, unbekannte Reihenfolge, Resynchronisation und Alt-/Fremdanfrage begründen kein solches Verbot. Durch eine neue externe Anfrage und den Verlust des Karten-/Spielerkontexts werden sie gelöscht. Die Suche nach geladener Geometrie versucht, den Übergang zu umgehen; Es geht darum, nicht alle Serverhindernisse zu kennen. Ohne die X/Y/Z des Spielers zu ändern, sind bis zu 8 interne Neuberechnungen mit einer Pause von mindestens 40 ms zulässig. Es gibt keinen vollständigen Weg oder dieses Budget ist erschöpft – die Route endet. Die Koordinatenaufgabe wird dann abgeschlossen, nachdem die übermittelten Schritte verarbeitet wurden. mobile-Follow versucht es aufgrund der Verzögerung möglicherweise erneut.

<a name="uo-movexy-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-movexy-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.MoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-movexy-1-genauer-punkt-zu-fuß--direktes-drehbuch"></a>
#### 1. Genauer Punkt zu Fuß – direktes Drehbuch

**Parameter und Ablauf:**

- Xdst – zwei Zellen östlich; Ydst ändert sich nicht.
- Optimiert=true, Genauigkeit=0, Betrieb=false. Der Aufruf gibt das Ergebnis zurück, wenn er abgeschlossen ist.

```csharp
var ok = UO.MoveXY(UO.GetX() + 2, UO.GetY(), true, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexy-2-objekt-anfahren--skriptfunktion"></a>
#### 2. Objekt anfahren – Skriptfunktion

**Parameter und Ablauf:**

- Xdst/Ydst werden vom ausgewählten Objekt gelesen; Es muss ein Objekt der Welt sein, kein Objekt innerhalb des Containers.
- Genauigkeit=1 ermöglicht es Ihnen, näher heranzukommen; Laufen=true. Höhen sind nicht auf diese Herausforderung beschränkt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var ok = UO.MoveXY(UO.GetX("lasttarget"), UO.GetY("lasttarget"), true, 1, true);
        UO.Print("Approach result: " + Convert.ToString(ok));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexy-3-vorübergehend-festgelegte-mindestausdauer--szenarioklasse"></a>
#### 3. Vorübergehend festgelegte Mindestausdauer – Szenarioklasse

**Parameter und Ablauf:**

- Ersetzen Sie das Ziel 1445/1690 durch Ihr eigenes. Der Ausdauerschwellenwert wird durch eine separate Einstellung festgelegt, nicht durch den sechsten MoveXY-Parameter.
- Nach einer normalen Rückgabe wird der ursprüngliche Wert wiederhergestellt. Bei einem Abbruch werden keine weiteren Zeilen ausgeführt.

<a name="uo-movexy-standardfahrgeschwindigkeit"></a>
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
        var previous = UO.moveCheckStamina();
        UO.moveCheckStamina(15);
        var ok = UO.MoveXY(1445, 1690, true, 0, false);
        UO.moveCheckStamina(previous);
        UO.Print(Convert.ToString(ok));
        return null;
    }
}
```

---

<a name="uo-movexyz"></a>
## UO.MoveXYZ

[Українська](UO-Topic-movement#uo-movexyz) · [Русский](RU-UO-Topic-movement#uo-movexyz) · [English](EN-UO-Topic-movement#uo-movexyz) · [Deutsch](DE-UO-Topic-movement#uo-movexyz) · [Français](FR-UO-Topic-movement#uo-movexyz) · [Italiano](IT-UO-Topic-movement#uo-movexyz) · [Español](ES-UO-Topic-movement#uo-movexyz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-movexyz) · [日本語](JA-UO-Topic-movement#uo-movexyz) · [한국어](KO-UO-Topic-movement#uo-movexyz)

<a name="uo-movexyz-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.MoveXYZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
```

Verschiebt den Charakter an einen Punkt in der Welt mit separaten horizontalen und vertikalen Toleranzen.

<a name="uo-movexyz-parameter"></a>
### Parameter

- `x` – Erforderlicher int: die Welt-X-Koordinate des Ziels, 0..65535, auf der aktuellen Karte. Nicht die Gumpkoordinate.
- `y` – Erforderlicher int: die Welt-Y-Koordinate des Ziels, 0..65535, auf der aktuellen Karte.
- `z` – Erforderlicher int: Zielwelthöhe -128..127. Dies ist die Oberflächenhöhe, nicht die Stockwerksnummer.
- `accuracyXY` – Erforderlicher int. Toleranz für X und Y in Zellen: Beide Abweichungen müssen hineinpassen. Der Wert ist auf den Bereich 0..20 begrenzt; 0 erfordert präzises X/Y.
- `accuracyZ` – Erforderlicher int. Höhentoleranz: abs (tatsächliches Z – erforderliches Z), begrenzt durch 0..255. Null erfordert eine genaue Höhe; 255 deaktiviert praktisch die Z-Grenze.
- `running` – Obligatorisches boolesches Flag. true/1 – Anforderung ausführen, false/0 – Schritt. Es bestehen weiterhin Verzögerungen bei der Serverbewegung. Es ist kein Geschwindigkeitsmultiplikator.
- `timeout` – Optionales Wartelimit in Millisekunden; ein fehlendes Argument, 0 und ein negativer Wert weisen auf das Fehlen dieser zusätzlichen Grenze hin. Der Countdown beginnt, nachdem die Route zur Ausführung angenommen wurde; Dies stellt keine feste Begrenzung der Dauer des gesamten Anrufs sowie der Routenvorbereitung dar.
- `maxSteps` – Optionaler Grenzwert der beobachteten Positionsänderungen, nicht der Netzwerkpakete. 0/negativ/abwesend – ohne diese Begrenzung. Zwischen den Umfragen können mehrere Schritte liegen, daher handelt es sich hierbei nicht um einen genauen Zellenzähler.
- `avoidMobiles` – Optionales Flag: true verhindert die Weitergabe der berücksichtigten Zeichen; false erlaubt den Versuch. Ohne Argument wird moveThroughNPC verwendet. Der Server verweigert möglicherweise weiterhin den Zugriff.
- `openDoors` – Optionale Flagge zum Öffnen von Türen unterwegs. Ohne Argument wird moveOpenDoor verwendet; true bietet keinen Zugang zu verschlossenen Türen.

<a name="uo-movexyz-rückgabewert"></a>
### Rückgabewert

int 1 – am Ende der Prüfung befindet sich der Charakter in der vorgegebenen Toleranz X/Y/Z, auch wenn er bereits vor der Herausforderung dort war. int 0 – ungültige Koordinaten, Startfehler, nicht erreichter Punkt oder ausgelöste Stoppbedingung. Es kommt nicht auf die Anzahl der Schritte oder serial an; Im Falle einer Notfallstornierung wird der Vorgang abgebrochen, anstatt normal zurückzukehren 0.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-movexyz-verhalten"></a>
### Verhalten

- So funktioniert es, Schritt 1: prüft Koordinaten, konfigurierte Verbindung und Ausdauerbedingungen. Wenn sich das Zeichen bereits innerhalb von accuracyXY und accuracyZ befindet, wird sofort 1 ohne neue Route zurückgegeben.
- Schritt 2: Erstellt eine Route auf der aktuellen Karte unter Berücksichtigung der Oberflächenhöhe, Hindernisse und ausgewählter Durchgangsbedingungen. Der optimierte Modus wird hier im Befehl aktiviert; Es ist nicht erforderlich, einen solchen Parameter an MoveXYZ zu übergeben.
- Schritt 3: Beginnt mit dem Gehen oder Laufen entlang der Route und wartet auf das Ergebnis im aktuellen Vorgang. Die Zeile nach dem Aufruf wird nach Abschluss ausgeführt. Die Client-Schnittstelle funktioniert weiterhin.
- Schritt 4: Wenn ein Schritt fehlschlägt oder ein neues Hindernis auftritt, kann der Client die Route von der aktuellen Position aus neu berechnen. Die Versuche sind begrenzt. Wenn eine Zeitüberschreitung auftritt oder die Grenze der beobachtbaren Bewegungen über das Ziel hinaus erreicht wird, stoppt die Bewegung mit 0.
- Schritt 5: Nachdem die Bewegung beendet ist, wird das tatsächliche X/Y/Z des Kunden mit dem Ziel verglichen. Sowohl abs(X-x)<=accuracyXY, abs(Y-y)<=accuracyXY als auch abs(Z-z)<=accuracyZ sind erforderlich. Beispielsweise sind für das Ziel 1279/540/20 mit den Toleranzen 1 und 2 X=1278..1280, Y=539..541 geeignet, Z=18..22.
- Die Minimalform enthält sechs Argumente: UO.MoveXYZ(1279,540,20,1,2,true). Weitere Argumente werden rechts im Bestell-Timeout hinzugefügt, maxSteps, avoidMobiles, openDoors. Um openDoors anzugeben, müssen auch die vorherigen Positionen übergeben werden; Leerzeichen zwischen Kommas werden nicht unterstützt.
- Unterschied zu NewMoveXY: MoveXYZ übernimmt die Zielhöhe als drittes Argument. NewMoveXY hat ein drittes Argument von Optimized; Dort kann man keine Höhe übertragen. MoveXYZ verfügt in dieser Laufzeit über keinen Rückruf.
- Die Route gehört zu der Prozedur, die sie gestartet hat: Ihr Notstopp bricht den verbleibenden automatischen Pfad ab. Wenn die Route bereits durch einen anderen Lauf oder Benutzer ersetzt wurde, hat die Stornierung des vorherigen Eigentümers keine Auswirkungen auf die neue Route. Bereits gesendete Schritte werden nicht zurückgerufen.
- SetBadLocation und SetBadObject werden beim Start der Route als Momentaufnahme der Verbote der aktuellen Laufzeit verwendet. Sie werden bei der internen Neuberechnung gespeichert. Das Ändern oder Löschen von Listen wirkt sich auf die nächste Route aus, anstatt eine bereits laufende Route zu überschreiben.
- Nach Annahme der Anfrage wartet der Aufruf auf den Skript-Thread. Die anfängliche Suche und Neuberechnung werden für den Spielstream in Blöcken durchgeführt: maximal 32 Knotenerweiterung und ein weiches Budget von etwa 1 ms pro Block. Eine aufwändige Zellenkontrolle oder Kartenlesung kann dieses Budget sprengen. Zwischen den einzelnen Abschnitten führt der Client weiterhin Aktualisierungen durch. Das Gesamtsuchlimit beträgt weiterhin 10000 Knoten.
- Die Zeitüberschreitung wird gezählt, nachdem die Anfrage angenommen wurde, und umfasst nachfolgende Teile der Suche und Neuberechnung. stopOnStuck betrachtet eine laufende Suche nicht als steckengebliebenes Zeichen; Nach Abschluss der Planung werden keine Positionsänderungen mehr berücksichtigt. Das abschließende 1/0 überprüft die tatsächlichen Koordinaten, nicht nur die Bereitschaft des Pfades.
- Das Ergebnis berücksichtigt die lokale Position des Kunden; Eine nachträgliche Serverkorrektur ist weiterhin möglich. Das Ausführen konkurrierender Bewegungsbefehle aus verschiedenen Routinen verändert die Gesamtroute des Charakters.
- Die Einstellungen moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost und moveBetweenTwoCorners wirken sich auf die Leistung aus. Explizites avoidMobiles/openDoors überschreibt die entsprechenden Werte für diesen Aufruf.
- Das Ergebnis 0 gibt keinen Aufschluss über die genaue Ursache. Überprüfen Sie Koordinaten, Verbindung, Ausdauer und Protokoll. Wiederholen Sie die Bewegung nicht endlos ohne UO.Wait und eine Begrenzung der Versuche.
- Die Hauptbrücke zeichnet die Anfragenummer, Spieler-/Pathfinder-/Karteninstanzen und den Kartenindex auf. Eine neue Anfrage, Kontextänderung oder endgültige Ablehnung ergibt 0; Die Prüfung wird nach dem Auslesen der Koordinaten und dem letzten Rückruf wiederholt. Timeout, maxSteps und Callback=0 stoppen nur die gespeicherte Anfrage, keine neue fremde Route. Vorübergehend gesperrt, während die Wiederherstellung noch aktiv ist, der Ballbesitz nicht verloren geht: Das Warten geht weiter. Für externe Legacy-Bridges ohne IApiMovementOwnershipBridge bleibt der bisherige kompatible Mechanismus erhalten.
- Der allgemeine Pathfinder speichert bis zu 8 temporäre X/Y/Z-Richtungsverbote für 2000 ms, nur bei abgelehnter Bewegung der entsprechenden aktiven Anfrage. Rotation, unbekannte Reihenfolge, Resynchronisation und Alt-/Fremdanfrage begründen kein solches Verbot. Durch eine neue externe Anfrage und den Verlust des Karten-/Spielerkontexts werden sie gelöscht. Die Suche nach geladener Geometrie versucht, den Übergang zu umgehen; Es geht darum, nicht alle Serverhindernisse zu kennen. Ohne die X/Y/Z des Spielers zu ändern, sind bis zu 8 interne Neuberechnungen mit einer Pause von mindestens 40 ms zulässig. Es gibt keinen vollständigen Weg oder dieses Budget ist erschöpft – die Route endet. Die Koordinatenaufgabe wird dann abgeschlossen, nachdem die übermittelten Schritte verarbeitet wurden. mobile-Follow versucht es aufgrund der Verzögerung möglicherweise erneut.

<a name="uo-movexyz-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-movexyz-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print("MoveXYZ: " + Convert.ToString(result));
```

<a name="uo-movexyz-1-nachbarzelle-auf-gleicher-höhe--direktschrift"></a>
#### 1. Nachbarzelle auf gleicher Höhe – Direktschrift

**Parameter und Ablauf:**

- x/y/z ist der Zielpunkt. accuracyXY=0 und accuracyZ=0 erfordern eine genaue Position.
- running=false – Gehen. Wenn die angrenzende Fläche eine andere Höhe hat, kann das Ergebnis 0 sein.

```csharp
var ok = UO.MoveXYZ(UO.GetX() + 1, UO.GetY(), UO.GetZ(), 0, 0, false);
UO.Print(Convert.ToString(ok));
```

<a name="uo-movexyz-2-einen-punkt-in-der-gewünschten-höhe-anfahren-und-das-ergebnis-überprüfen--skriptfunktion"></a>
#### 2. Einen Punkt in der gewünschten Höhe anfahren und das Ergebnis überprüfen – Skriptfunktion

**Parameter und Ablauf:**

- Vorbereitung: Der Charakter muss im Spiel sein und der Punkt muss auf der aktuellen Karte vorhanden sein. 1279/540/20 sind Trainingskoordinaten: Ersetzen Sie sie durch Ihren verfügbaren Punkt, einschließlich der tatsächlichen Höhe der Oberfläche.
- 1. destinationX=1279 ist das erste Argument, die X-Weltkoordinate des Ziels.
- 2. destinationY=540 ist das zweite Argument, die Y-Weltkoordinate des Ziels.
- 3. destinationZ=20 – drittes Argument, Höhe. Das Team muss einen Durchgang oder eine Treppe finden; Der Wert 20 allein überträgt sich nicht auf den Boden.
- 4. Mit accuracyXY=1 können Sie innerhalb einer Zelle entlang jeder horizontalen Koordinate enden. Auch die diagonal angrenzende Zelle ist geeignet.
- 5. accuracyZ=2 ermöglicht Höhen von 18 bis einschließlich 22. Ein X/Y-Match auf einer anderen Etage reicht für den Erfolg nicht aus.
- 6. running=true Anfragen werden ausgeführt. Ersetzen Sie zum Gehen „true“ durch „false“.
- 7. timeout=8000 begrenzt die Wartezeit nach dem Start der Route auf acht Sekunden. Nach dieser Zeit, während die Bewegung noch läuft, stoppt der Befehl sie und gibt 0 zurück.
- 8. maxSteps=100 begrenzt die Anzahl der beobachteten Positionsänderungen. Dies ist nicht die genaue Anzahl der durchquerten Quadrate; Zwischen den Umfragen können mehrere Schritte erfolgen.
- 9. avoidMobiles=true verbietet das Durchlaufen der bei der Routenberechnung berücksichtigten Zeichen.
- 10. openDoors=true ermöglicht Versuche, unterwegs Türen zu öffnen. Dieses Flag umgeht weder eine verschlossene Tür noch Serverbeschränkungen.
- Der erreichte Teilnehmer erhält nach Gesprächsende int 1 oder 0. wenn erreicht == 1 führt den Erfolgszweig aus; else behandelt das Scheitern des Ziels, ohne den Befehl endlos zu wiederholen.
- In der letzten Zeile werden die aktuellen X/Y/Z-Werte zur Überprüfung ausgedruckt. Wenn die Prozedur abbricht, werden keine weiteren Zeilen, einschließlich dieser Ausgabe, ausgeführt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var destinationX = 1279;
    var destinationY = 540;
    var destinationZ = 20;
    var accuracyXY = 1;
    var accuracyZ = 2;
    dynamic running = true;
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(destinationX, destinationY, destinationZ, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    if (Truth(reached == 1))
    {
        UO.Print("Destination reached");
    }
    else
    {
        UO.Print("Destination not reached; check the path and limits");
    }

    UO.Print("Position: " + Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()) + "," + Convert.ToString(UO.GetZ()));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-movexyz-3-laufen-mit-limits-und-türöffnungsverbot--szenarioklasse"></a>
#### 3. Laufen mit Limits und Türöffnungsverbot – Szenarioklasse

**Parameter und Ablauf:**

- x/y/z=1445/1690/0; accuracyXY=1, accuracyZ=3; running=true.
- Timeout=5000, maxSteps=60 der beobachteten Bewegungen, avoidMobiles=true und openDoors=false.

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
        var ok = UO.MoveXYZ(1445, 1690, 0, 1, 3, true, 5000, 60, true, false);
        UO.Print("Result: " + Convert.ToString(ok));
        return null;
    }
}
```

<a name="uo-movexyz-4-vorgefertigte-funktion-mit-kommentaren-im-skript--direktes-skript"></a>
#### 4. Vorgefertigte Funktion mit Kommentaren im Skript – direktes Skript

**Parameter und Ablauf:**

- Zeilen mit # sind C#-Kommentare: Sie werden beim Kopieren gespeichert und nicht ausgeführt. Das Beispiel enthält beide notwendigen Teile: die Funktion GoToPoint und die ausführbare Prozedur Main.
- Alle sechs Parameter GoToPoint werden ohne Änderung an MoveXYZ übergeben. Innerhalb der Funktion werden vier zusätzliche Parameter angegeben: 8000 ms, 100 beobachtete Positionsänderungen, Zeichendurchquerung und Türöffnung.
- Zweckmäßig 1279/540/20 mit Toleranzen 1/2 fit X=1278..1280, Y=539..541, Z=18..22. Ein Punkt auf einer anderen Höhe draußen 18..22 gilt als nicht erreicht.
- Dies ist ein Wrapper um den eigentlichen Befehl und keine zweite Implementierung der Pfadfindung im Skript. Es ruft kein zusätzliches GetPathArray auf und löst keine endlosen Wiederholungsversuche aus. Wenn dies nicht erreicht wird, erhält die aufrufende Prozedur 0 und wählt die weitere Aktion aus.

<a name="uo-movexyz-standardfahrgeschwindigkeit"></a>
### Standardfahrgeschwindigkeit

Mindestschrittintervall: Gehen – Gehen 400 ms, Laufen 200 ms; Reiten - Gehen 200 ms, Laufen 100 ms.

Hierbei handelt es sich um Standard-Client-Limits und nicht um automatisch definierte Einstellungen für Ihren Shard. Servergeschwindigkeit und Flugmodi werden separat gezählt. Skript-Timer können die Bewegung verlangsamen, verringern diese Grenzwerte jedoch nicht.

Schritte, Routen, Follow, Maus-/Tastensteuerung und Karte nutzen die gemeinsame Warteschlange des Charakters. Durch das Ersetzen der Route, das Abbiegen oder das Anpassen der Position durch den Server wird die verbleibende Pause nach der Schrittanforderung nicht aufgehoben. Nach der Verzögerung gibt es keinen schnellen Burst, um die verlorenen Frames auszugleichen. Das Warten auf eine Bestätigung, Hindernisse und schlechte Kommunikation können die Bewegung verlangsamen.

```csharp
var reached = GoToPoint(1279, 540, 20, 1, 2, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic z, dynamic accuracyXY, dynamic accuracyZ, dynamic running)
{
    var timeout = 8000;
    var maxSteps = 100;
    dynamic avoidMobiles = true;
    dynamic openDoors = true;
    var reached = UO.MoveXYZ(x, y, z, accuracyXY, accuracyZ, running, timeout, maxSteps, avoidMobiles, openDoors);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-moverstop"></a>
## UO.MoverStop

[Українська](UO-Topic-movement#uo-moverstop) · [Русский](RU-UO-Topic-movement#uo-moverstop) · [English](EN-UO-Topic-movement#uo-moverstop) · [Deutsch](DE-UO-Topic-movement#uo-moverstop) · [Français](FR-UO-Topic-movement#uo-moverstop) · [Italiano](IT-UO-Topic-movement#uo-moverstop) · [Español](ES-UO-Topic-movement#uo-moverstop) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moverstop) · [日本語](JA-UO-Topic-movement#uo-moverstop) · [한국어](KO-UO-Topic-movement#uo-moverstop)

<a name="uo-moverstop-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.MoverStop();
```

Stoppt die automatische Route von Pathfinder.

<a name="uo-moverstop-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-moverstop-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; es ist nicht true/false oder die Anzahl der Schritte.

<a name="uo-moverstop-verhalten"></a>
### Verhalten

- Entfernt lokale automatische Bewegung. Bereits gesendete Schritte und Serverbestätigungen werden nicht zurückgerufen.
- Dies ist nicht TerminateAll: Die Ausführung der verbleibenden Skriptzeilen und anderer Prozeduren wird fortgesetzt.

<a name="uo-moverstop-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-moverstop-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.MoverStop");
UO.MoverStop();
```

<a name="uo-moverstop-1-route-entfernen--direktes-skript"></a>
#### 1. Route entfernen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.
- Der Befehl gibt keinen Erfolgscode zurück.

```csharp
UO.MoverStop();
```

<a name="uo-moverstop-2-stoppen-sie-nur-wenn-die-route-aktiv-ist--skriptfunktion"></a>
#### 2. Stoppen Sie nur, wenn die Route aktiv ist – Skriptfunktion

**Parameter und Ablauf:**

- Move() liest automatische Bewegung.
- Print – lokale Skriptnachricht; Es handelt sich nicht um eine Serverbestätigung.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Move()))
    {
        UO.MoverStop();
        UO.Print("Route stopped");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moverstop-3-stoppen-sie-die-bewegung-und-überprüfen-sie-die-position--skriptklasse"></a>
#### 3. Stoppen Sie die Bewegung und überprüfen Sie die Position – Skriptklasse

**Parameter und Ablauf:**

- UO.Wait=100 ms ermöglicht es dem Client, die nächsten Ereignisse zu verarbeiten.
- Nach dem Anhalten werden die Koordinaten separat gelesen; Die Verzögerung garantiert nicht den Empfang aller Netzwerkbestätigungen.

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
        UO.MoverStop();
        await Delay(100);
        UO.Print(Convert.ToString(UO.GetX()) + "," + Convert.ToString(UO.GetY()));
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-moving"></a>
## UO.Moving

[Українська](UO-Topic-movement#uo-moving) · [Русский](RU-UO-Topic-movement#uo-moving) · [English](EN-UO-Topic-movement#uo-moving) · [Deutsch](DE-UO-Topic-movement#uo-moving) · [Français](FR-UO-Topic-movement#uo-moving) · [Italiano](IT-UO-Topic-movement#uo-moving) · [Español](ES-UO-Topic-movement#uo-moving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moving) · [日本語](JA-UO-Topic-movement#uo-moving) · [한국어](KO-UO-Topic-movement#uo-moving)

<a name="uo-moving-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Moving();
```

Überprüft die Bewegung Ihres Charakters.

<a name="uo-moving-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-moving-rückgabewert"></a>
### Rückgabewert

int bool (1/0): 1 – automatischer Pathfinder ist aktiv oder es gibt noch Schritte in der Warteschlange des Charakters; 0 – beide fehlen oder das Zeichen ist nicht geladen. Dies ist keine Bestätigung über das Erreichen eines Ziels oder die Anzahl der Schritte.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-moving-verhalten"></a>
### Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- Dabei handelt es sich um Lesefunktionen: Durch Zuweisen des Ergebnisses zu einer Variablen wird der Snapshot gespeichert. Die Eigenschaften des Charakters werden dadurch nicht verändert. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Verwenden Sie genau die angezeigte Form mit der erforderlichen Anzahl von Argumenten.

<a name="uo-moving-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-moving-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Moving();
UO.Print("Moving: " + Convert.ToString(result));
```

<a name="uo-moving-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv – Nummer 1 oder 0; Der Nachrichtentext dient als Beispiel für die Verzweigungsverarbeitung.
- 1 – der automatische Pathfinder ist aktiv oder es befinden sich noch Schritte in der Warteschlange des Charakters; 0 – beide fehlen oder das Zeichen ist nicht geladen. Dies ist keine Bestätigung über das Erreichen eines Ziels oder die Anzahl der Schritte.

```csharp
var active = UO.Moving();
if (Truth(active))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moving-2-die-überprüfung-der-anwesenheit-eines-zeichens-ist-eine-funktion-des-skripts"></a>
#### 2. Die Überprüfung der Anwesenheit eines Zeichens ist eine Funktion des Skripts

**Parameter und Ablauf:**

- Der Befehl hat kein Objektargument: Auch nach Exists(self) liest er nur seinen eigenen Zustand.
- Exists(self) prüft die Auslastung des Spielers getrennt von der angeforderten Flagge. Zwischen den Schecks kann sich die Welt verändern.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("self")))
    {
        var state = UO.Moving();
        UO.Print("State 1/0: " + Convert.ToString(state));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-moving-3-bemerken-sie-zustandsänderungen-ohne-endlos-warten-zu-müssen--skriptklasse"></a>
#### 3. Bemerken Sie Zustandsänderungen, ohne endlos warten zu müssen – Skriptklasse

**Parameter und Ablauf:**

- Die beiden Aufrufe ohne Argumente lauten self; UO.Wait(500) – eine halbe Sekunde pausieren.
- Es werden zwei Flag-Snapshots verglichen. Übergänge zwischen den Aufnahmen können übersprungen werden; Es handelt sich nicht um ein Abonnement für alle Serverereignisse.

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
        var before = UO.Moving();
        await Delay(500);
        var after = UO.Moving();
        if (Truth(before != after))
        {
            UO.Print("State changed from " + Convert.ToString(before) + " to " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-newmovexy"></a>
## UO.NewMoveXY

[Українська](UO-Topic-movement#uo-newmovexy) · [Русский](RU-UO-Topic-movement#uo-newmovexy) · [English](EN-UO-Topic-movement#uo-newmovexy) · [Deutsch](DE-UO-Topic-movement#uo-newmovexy) · [Français](FR-UO-Topic-movement#uo-newmovexy) · [Italiano](IT-UO-Topic-movement#uo-newmovexy) · [Español](ES-UO-Topic-movement#uo-newmovexy) · [繁體中文](ZH-TW-UO-Topic-movement#uo-newmovexy) · [日本語](JA-UO-Topic-movement#uo-newmovexy) · [한국어](KO-UO-Topic-movement#uo-newmovexy)

<a name="uo-newmovexy-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.NewMoveXY(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
```

Bewegt die Figur nach X/Y, wartet auf das Ende und prüft die Zielerreichung; unterstützt zusätzliche Einschränkungen und Rückrufe.

<a name="uo-newmovexy-parameter"></a>
### Parameter

- `Xdst` – Weltkoordinate X des Ziels, 0..65535. Dies ist nicht serial oder eine Position innerhalb eines Gumps.
- `x` – Weltkoordinate X des Ziels, 0..65535. Dies ist nicht serial oder eine Position innerhalb eines Gumps.
- `Ydst` – Welt-Y-Koordinate des Ziels, 0..65535.
- `y` – Welt-Y-Koordinate des Ziels, 0..65535.
- `Optimized` - true – normaler Such- und Überprüfungsmodus für den Weg vorwärts; false – reduzierte Heuristik und Überprüfung des nächsten Schritts. false deaktiviert die Hindernisvermeidung nicht.
- `Accuracy` – Toleranz für X und Y in Zellen: Beide Abweichungen müssen hineinpassen. Der Wert ist auf den Bereich 0..20 begrenzt; 0 erfordert präzises X/Y.
- `Running` – true/1 – Anforderung ausführen, false/0 – Schritt. Es bestehen weiterhin Verzögerungen bei der Serverbewegung. Es ist kein Geschwindigkeitsmultiplikator.
- `timeout` – Optionales Wartelimit in Millisekunden; ein fehlendes Argument, 0 und ein negativer Wert weisen auf das Fehlen dieser zusätzlichen Grenze hin.
- `maxSteps` – Optionaler Grenzwert der beobachteten Positionsänderungen, nicht der Netzwerkpakete. 0/negativ/abwesend – ohne diese Begrenzung. Zwischen den Umfragen können mehrere Schritte liegen, daher handelt es sich hierbei nicht um einen genauen Zellenzähler.
- `maxDistance` – Optionale Begrenzung der anfänglichen Entfernung max(abs(dx),abs(dy)) zum Ziel. 0/Abwesenheit deaktiviert es. Dies ist nicht die erlaubte Abweichung während der Durchquerung und nicht die Länge des gefundenen Pfades.
- `AccuracyZ` – Höhentoleranz: abs (tatsächliches Z – erforderliches Z), begrenzt durch 0..255. Null erfordert eine genaue Höhe; 255 deaktiviert im Wesentlichen die Z-Grenze. Für NewMoveXY ist das Ziel-Z gleich dem Z des Charakters, wenn es beschworen wird; Die Standardtoleranz ist 255.
- `avoidMobiles` – Optionales Flag: true verhindert die Weitergabe der berücksichtigten Zeichen; false erlaubt den Versuch. Ohne Argument wird moveThroughNPC verwendet. Der Server verweigert möglicherweise weiterhin den Zugriff.
- `openDoors` – Optionale Flagge zum Öffnen von Türen unterwegs. Ohne Argument wird moveOpenDoor verwendet; true bietet keinen Zugang zu verschlossenen Türen.
- `stopOnStuck` - true schließt die Bewegung mit 0 ab, wenn sich nach der Planung ca. 1000 ms X/Y/Z nicht geändert haben. Aktive Such- und Neuberechnungsabschnitte setzen diesen Timer zurück; das separate Timeout läuft weiter. Der Standardwert ist false.

<a name="uo-newmovexy-rückgabewert"></a>
### Rückgabewert

int 1 – am Ende der Prüfung befindet sich der Charakter in der vorgegebenen Toleranz X/Y/Z, auch wenn er bereits vor der Herausforderung dort war. int 0 – ungültige Koordinaten, Startfehler, nicht erreichter Punkt oder ausgelöste Stoppbedingung. Es kommt nicht auf die Anzahl der Schritte oder serial an; Im Falle einer Notfallstornierung wird der Vorgang abgebrochen, anstatt normal zurückzukehren 0.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-newmovexy-verhalten"></a>
### Verhalten

- Die vollständige A*-Route wird vor dem ersten Schritt in kurzen Abschnitten zwischen Client-Updates erstellt. Bei Optimized=true werden die nächsten 4 Zellen des Pfades überprüft; wenn false der nächste Schritt ist. Hierbei handelt es sich um eine Überprüfung des bereits berechneten Pfades und nicht der Entfernung der gesamten Route und nicht der Umleitungsregler beim Bewegen der Maus.
- Serverausfall DenyWalk oder ein neues Hindernis erfordert eine Neuberechnung von der aktuellen Position nach Abschluss der Schrittwarteschlange. Die Anzahl der Wiederholungen und die Häufigkeit der Neuberechnung sind begrenzt; Kein Weg darf die Bewegung mit 0 beenden.
- Die Route gehört zu der Prozedur, die sie gestartet hat: Ihr Notstopp bricht den verbleibenden automatischen Pfad ab. Wenn die Route bereits durch einen anderen Lauf oder Benutzer ersetzt wurde, hat die Stornierung des vorherigen Eigentümers keine Auswirkungen auf die neue Route. Bereits gesendete Schritte werden nicht zurückgerufen.
- SetBadLocation und SetBadObject werden beim Start der Route als Momentaufnahme der Verbote der aktuellen Laufzeit verwendet. Sie werden bei der internen Neuberechnung gespeichert. Das Ändern oder Löschen von Listen wirkt sich auf die nächste Route aus, anstatt eine bereits laufende Route zu überschreiben.
- Nach Annahme der Anfrage wartet der Aufruf auf den Skript-Thread. Die anfängliche Suche und Neuberechnung werden für den Spielstream in Blöcken durchgeführt: maximal 32 Knotenerweiterung und ein weiches Budget von etwa 1 ms pro Block. Eine aufwändige Zellenkontrolle oder Kartenlesung kann dieses Budget sprengen. Zwischen den einzelnen Abschnitten führt der Client weiterhin Aktualisierungen durch. Das Gesamtsuchlimit beträgt weiterhin 10000 Knoten.
- Die Zeitüberschreitung wird gezählt, nachdem die Anfrage angenommen wurde, und umfasst nachfolgende Teile der Suche und Neuberechnung. stopOnStuck betrachtet eine laufende Suche nicht als steckengebliebenes Zeichen; Nach Abschluss der Planung werden keine Positionsänderungen mehr berücksichtigt. Das abschließende 1/0 überprüft die tatsächlichen Koordinaten, nicht nur die Bereitschaft des Pfades.
- Das Ergebnis berücksichtigt die lokale Position des Kunden; Eine nachträgliche Serverkorrektur ist weiterhin möglich. Das Ausführen konkurrierender Bewegungsbefehle aus verschiedenen Routinen verändert die Gesamtroute des Charakters.
- Die Einstellungen moveCheckStamina, moveExitOnDisconnect, moveOpenDoor, moveThroughCorner, moveThroughNPC, moveHeuristicMult, moveTurnCost und moveBetweenTwoCorners wirken sich auf die Leistung aus. Explizites avoidMobiles/openDoors überschreibt die entsprechenden Werte für diesen Aufruf.
- Das Ergebnis 0 gibt keinen Aufschluss über die genaue Ursache. Überprüfen Sie Koordinaten, Verbindung, Ausdauer und Protokoll. Wiederholen Sie die Bewegung nicht endlos ohne UO.Wait und eine Begrenzung der Versuche.
- Die Hauptbrücke zeichnet die Anfragenummer, Spieler-/Pathfinder-/Karteninstanzen und den Kartenindex auf. Eine neue Anfrage, Kontextänderung oder endgültige Ablehnung ergibt 0; Die Prüfung wird nach dem Auslesen der Koordinaten und dem letzten Rückruf wiederholt. Timeout, maxSteps und Callback=0 stoppen nur die gespeicherte Anfrage, keine neue fremde Route. Vorübergehend gesperrt, während die Wiederherstellung noch aktiv ist, der Ballbesitz nicht verloren geht: Das Warten geht weiter. Für externe Legacy-Bridges ohne IApiMovementOwnershipBridge bleibt der bisherige kompatible Mechanismus erhalten.
- Der allgemeine Pathfinder speichert bis zu 8 temporäre X/Y/Z-Richtungsverbote für 2000 ms, nur bei abgelehnter Bewegung der entsprechenden aktiven Anfrage. Rotation, unbekannte Reihenfolge, Resynchronisation und Alt-/Fremdanfrage begründen kein solches Verbot. Durch eine neue externe Anfrage und den Verlust des Karten-/Spielerkontexts werden sie gelöscht. Die Suche nach geladener Geometrie versucht, den Übergang zu umgehen; Es geht darum, nicht alle Serverhindernisse zu kennen. Ohne die X/Y/Z des Spielers zu ändern, sind bis zu 8 interne Neuberechnungen mit einer Pause von mindestens 40 ms zulässig. Es gibt keinen vollständigen Weg oder dieses Budget ist erschöpft – die Route endet. Die Koordinatenaufgabe wird dann abgeschlossen, nachdem die übermittelten Schritte verarbeitet wurden. mobile-Follow versucht es aufgrund der Verzögerung möglicherweise erneut.

Der Schritt-Callback in C# wird explizit über RegisterStepCallback(Name, Func<int,int,int,bool>) oder Func<int,int,int,int> registriert. Die x/y/z-Koordinaten werden als int übertragen; false/0 stoppt die Route, true/Zahl ungleich Null fährt fort. Die Registrierung ist in der aktuellen Ausführung gültig und wird damit freigegeben.

<a name="uo-newmovexy-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-newmovexy-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.NewMoveXY((UO.GetX() + 3), UO.GetY(), true, 0, false);
UO.Print("NewMoveXY: " + Convert.ToString(result));
```

<a name="uo-newmovexy-1-erreichen-sie-den-nächsten-punkt-und-überprüfen-sie-das-ergebnis--direktes-skript"></a>
#### 1. Erreichen Sie den nächsten Punkt und überprüfen Sie das Ergebnis – direktes Skript

**Parameter und Ablauf:**

- x/y – Weltziel; Optimized=true, Accuracy=0 erfordern präzises X/Y, Running=false spezifiziert Gehen.
- ok – int 1 oder 0, nicht die Anzahl der übergebenen Zellen. Das Ziel muss auf der aktuellen Karte verfügbar sein.

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var ok = UO.NewMoveXY(x, y, true, 0, false);
if (Truth(ok))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-newmovexy-2-laufen-mit-zeit--und-distanzlimit--skriptfunktion"></a>
#### 2. Laufen mit Zeit- und Distanzlimit – Skriptfunktion

**Parameter und Ablauf:**

- 1445/1690 – Beispiel eines Ziels; Genauigkeit=1 ermöglicht das Parken in der Nähe. Laufen=true. StepCallback=0 deaktiviert den Rückruf.
- timeout=5000 ms; maxSteps=100 beobachtete Bewegungen; maxDistance=30 wird vom Ursprung aus überprüft.
- AccuracyZ=255 erfordert keinen Boden; avoidMobiles=true, openDoors=true, stopOnStuck=true umfassen diese Bedingungen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.NewMoveXY(1445, 1690, true, 1, true, 0, 5000, 100, 30, 255, true, true, true);
    UO.Print("Move result: " + Convert.ToString(ok));
    return null;
}
```

<a name="uo-newmovexy-3-testen-sie-die-ausdauer-im-rückruf--skriptklasse"></a>
#### 3. Testen Sie die Ausdauer im Rückruf – Skriptklasse

**Parameter und Ablauf:**

- StepCallback="AfterStep" erhält drei Koordinaten. Die RegisterStepCallback-Registrierung ordnet den Namen dem bool-Delegierten zu. Wenn Stamina <= 10, kehrt es zu false zurück und stoppt die Bewegung; true setzt die Route fort.
- timeout=5000 ms begrenzt die Wartezeit. Der Rückruf wird aufgerufen, nachdem eine Änderung festgestellt wurde, und ist nicht für jeden Netzwerkschritt garantiert. Machen Sie keine lange Wartezeit oder eine neue Route.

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
        var stepRegistration = RegisterStepCallback("AfterStep", AfterStep);
        var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, "AfterStep", 5000);
        UO.Print("Move result: " + Convert.ToString(ok));
        return null;
    }

    bool AfterStep(int x, int y, int z)
    {
        UO.Print("Position: " + Convert.ToString(x) + "," + Convert.ToString(y) + "," + Convert.ToString(z));
        return UO.Stamina() > 10;
    }

    private IDisposable RegisterStepCallback(string name, Func<int, int, int, bool> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
    private IDisposable RegisterStepCallback(string name, Func<int, int, int, int> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterStepCallback(name, handler);
}
```

<a name="uo-newmovexy-4-gotopoint-vollständiger-hilfsfunktionscode-und-haupt-direktskript"></a>
#### 4. GoToPoint: vollständiger Hilfsfunktionscode und Haupt-Direktskript

**Parameter und Ablauf:**

- GoToPoint ist nur für dieses Beispiel eine Hilfsfunktion. Seine vier Parameter x/y/accuracy/running werden oberhalb der Funktionsdeklaration beschrieben; Der gesamte Funktionskörper befindet sich im selben kopierten Block.
- Main wertet das Ziel aus und ruft GoToPoint auf. Es fügt Optimized=true, Callback=0, Timeout=8000 und maxSteps=100 hinzu, ruft NewMoveXY einmal auf und übergibt das zurückgegebene int zurück an Main.
- NewMoveXY ist ein integrierter Client-Befehl. Seine A*-Suche, die Durchgängigkeitsprüfung und die Verarbeitung von Serverschritten werden im Client implementiert und nicht in zusätzlichen versteckten Prozeduren dieses Skripts.
- In diesem Beispiel ist der Rückruf deaktiviert. Wenn ein anderes Beispiel einen Callback-Namen angibt oder eine zusätzliche Skriptfunktion aufruft, muss auch deren Definition vollständig angegeben werden.
- In C# prüfen, ob (erreicht != 0); Ein numerisches Ergebnis von 0 weist auf einen Fehler hin. Ein direkter Vergleich von int mit bool ist nicht akzeptabel. Bei einem Notfallabbruch wird die Ausführung unterbrochen und es ist nicht erforderlich, false zurückzugeben.

```csharp
var x = UO.GetX() + 3;
var y = UO.GetY();
var reached = GoToPoint(x, y, 0, true);
if (Truth(Truth(reached) == true))
{
    UO.Print("Destination reached");
}
else
{
    UO.Print("Destination not reached");
}

dynamic GoToPoint(dynamic x, dynamic y, dynamic accuracy, dynamic running)
{
    dynamic optimized = true;
    var callback = 0;
    var timeout = 8000;
    var maxSteps = 100;
    var reached = UO.NewMoveXY(x, y, optimized, accuracy, running, callback, timeout, maxSteps);
    return reached;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-opendoor"></a>
## UO.OpenDoor

[Українська](UO-Topic-movement#uo-opendoor) · [Русский](RU-UO-Topic-movement#uo-opendoor) · [English](EN-UO-Topic-movement#uo-opendoor) · [Deutsch](DE-UO-Topic-movement#uo-opendoor) · [Français](FR-UO-Topic-movement#uo-opendoor) · [Italiano](IT-UO-Topic-movement#uo-opendoor) · [Español](ES-UO-Topic-movement#uo-opendoor) · [繁體中文](ZH-TW-UO-Topic-movement#uo-opendoor) · [日本語](JA-UO-Topic-movement#uo-opendoor) · [한국어](KO-UO-Topic-movement#uo-opendoor)

<a name="uo-opendoor-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.OpenDoor();
```

Fordert an, dass die Tür für den Charakter geöffnet wird.

<a name="uo-opendoor-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-opendoor-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-opendoor-verhalten"></a>
### Verhalten

- OpenDoor ruft GameActions.OpenDoor über Invoke auf. Serientüren werden nicht akzeptiert; Die Such- und Erkennungsregeln gehören zu GameActions/server.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

<a name="uo-opendoor-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-opendoor-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.OpenDoor");
UO.OpenDoor();
```

<a name="uo-opendoor-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert an, dass die Tür für den Charakter geöffnet wird.

```csharp
UO.OpenDoor();
```

<a name="uo-opendoor-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- OpenDoor ruft GameActions.OpenDoor über Invoke auf. Serientüren werden nicht akzeptiert; Die Such- und Erkennungsregeln gehören zu GameActions/server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsOnline()))
    {
        UO.OpenDoor();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-opendoor-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
        UO.OpenDoor();
        UO.Wait(250);
        UO.Print("Door request sent");
        return null;
    }
}
```

---

<a name="uo-pmove"></a>
## UO.PMove

[Українська](UO-Topic-movement#uo-pmove) · [Русский](RU-UO-Topic-movement#uo-pmove) · [English](EN-UO-Topic-movement#uo-pmove) · [Deutsch](DE-UO-Topic-movement#uo-pmove) · [Français](FR-UO-Topic-movement#uo-pmove) · [Italiano](IT-UO-Topic-movement#uo-pmove) · [Español](ES-UO-Topic-movement#uo-pmove) · [繁體中文](ZH-TW-UO-Topic-movement#uo-pmove) · [日本語](JA-UO-Topic-movement#uo-pmove) · [한국어](KO-UO-Topic-movement#uo-pmove)

<a name="uo-pmove-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.PMove(object? arg0, object? arg1);
void UO.PMove(object? arg0, object? arg1, object? arg2);
```

Kompatibler Bewegungsbefehl nach X/Y über separate Tastenschritte mit einer Begrenzung von 30 Sekunden.

<a name="uo-pmove-parameter"></a>
### Parameter

- `targetX` – Zielwelt X.
- `x` – Zielwelt X.
- `targetY` – Zielwelt Y.
- `y` – Zielwelt Y.
- `z` – Das dritte kompatible Argument wird akzeptiert, aber ignoriert. Um die Höhe zu steuern, verwenden Sie MoveXYZ.

<a name="uo-pmove-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; es ist nicht true/false oder die Anzahl der Schritte.

<a name="uo-pmove-verhalten"></a>
### Verhalten

- Dies ist eine einfache Bewegung in Richtung des Ziels mit einer Pause von 75 ms zwischen den Versuchen, ohne eine vollständige Suche nach einem Umweg. Für neue Szenarien mit Hindernissen verwenden Sie NewMoveXY.
- Wenn die genauen X/Y nicht innerhalb von 30 Sekunden erreicht werden, wird eine Meldung angezeigt. Mit dem Ergebnis void können Sie keinen Erfolg erzielen; Koordinaten vergleichen.
- MoveOff deaktiviert die wichtigsten Schritte dieses Befehls, MoveOn aktiviert ihn wieder. PMove mit ausgeschalteter Bewegung kann immer noch bis zum Limit warten.

<a name="uo-pmove-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-pmove-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.PMove");
UO.PMove((UO.GetX() + 1), UO.GetY());
```

<a name="uo-pmove-1-übergeben-sie-die-nächste-zelle--direktes-skript"></a>
#### 1. Übergeben Sie die nächste Zelle – direktes Skript

**Parameter und Ablauf:**

- x/y gibt das Ziel an. MoveOn aktiviert wichtige Schritte.
- PMove gibt keine Zahl zurück: Die Position wird separat gelesen.

```csharp
var x = UO.GetX() + 1;
var y = UO.GetY();
UO.MoveOn();
UO.PMove(x, y);
UO.Print("X=" + Convert.ToString(UO.GetX()));
```

<a name="uo-pmove-2-ergebnis-anhand-der-koordinaten-prüfen--skriptfunktion"></a>
#### 2. Ergebnis anhand der Koordinaten prüfen – Skriptfunktion

**Parameter und Ablauf:**

- Ersetzen Sie 1445/1690 durch Ihren erreichbaren Punkt.
- Die Prüfung vergleicht beide Koordinaten; Gerät ist nicht geeignet, wenn UO.PMove(...).

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 1445;
    var y = 1690;
    UO.PMove(x, y);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Exact XY reached");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-pmove-3-kompatible-form-mit-dem-dritten-argument-ist-die-skriptklasse"></a>
#### 3. Kompatible Form mit dem dritten Argument ist die Skriptklasse

**Parameter und Ablauf:**

- X/Y stimmt mit den aktuellen überein, es besteht also keine Notwendigkeit, dorthin zu gehen.
- z=20 wird ignoriert und nicht in die oberste Etage gehoben. Dazu benötigen Sie MoveXYZ mit einem echten Treppenpunkt.

<a name="uo-pmove-standardfahrgeschwindigkeit"></a>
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
        UO.PMove(UO.GetX(), UO.GetY(), 20);
        UO.Print("Actual Z=" + Convert.ToString(UO.GetZ()));
        return null;
    }
}
```

---

<a name="uo-predicteddirection"></a>
## UO.PredictedDirection

[Українська](UO-Topic-movement#uo-predicteddirection) · [Русский](RU-UO-Topic-movement#uo-predicteddirection) · [English](EN-UO-Topic-movement#uo-predicteddirection) · [Deutsch](DE-UO-Topic-movement#uo-predicteddirection) · [Français](FR-UO-Topic-movement#uo-predicteddirection) · [Italiano](IT-UO-Topic-movement#uo-predicteddirection) · [Español](ES-UO-Topic-movement#uo-predicteddirection) · [繁體中文](ZH-TW-UO-Topic-movement#uo-predicteddirection) · [日本語](JA-UO-Topic-movement#uo-predicteddirection) · [한국어](KO-UO-Topic-movement#uo-predicteddirection)

<a name="uo-predicteddirection-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.PredictedDirection();
```

Liest die vorhergesagte Richtungsseite nach den bereits in der Warteschlange befindlichen Schritten des Charakters.

<a name="uo-predicteddirection-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-predicteddirection-rückgabewert"></a>
### Rückgabewert

int Richtung 0..7, ohne Laufbit. 0 – Norden oder Fehlen von Zeichen.

<a name="uo-predicteddirection-verhalten"></a>
### Verhalten

- Nur die in der Syntax dargestellte Funktion ist UO ohne Argumente. Es gibt keine Ziel-, serial-, type-, Ziel-, Distanz- oder Timeout-Parameter. Die Zahl nicht bool, ID oder die Kachelnotation: 1 bedeutet nicht das Erreichen des Ziels.
- GetEndPosition liest die X/Y/Z/Richtung des letzten bereits hinzugefügten Mobile.Step. Wenn die Warteschlange leer ist, wird die aktuelle Position/Richtung des Charakters gelesen. Dies ist ein O(1)-Lesevorgang: Der Schritt wird nicht abgerufen, die Bewegung und das Paket werden nicht gesendet, die Route wird nicht berechnet, der Befehl wartet nicht auf einen Erfolg.
- Weltrichtungen: 0 Norden, 1 Nordosten, 2 Osten, 3 Südosten, 4 Süden, 5 Südwesten, 6 Westen, 7 Nordwesten. Der Bildschirm ist isometrisch. Direction.Mask entfernt die Laufflagge; Geschwindigkeit kehrt nicht zurück.
- Dies ist eine lokale Vorhersage, keine bestätigte Ankunft. Neue/abgeschlossene Schritte, Serverausfall, Löschen der Warteschlange oder Teleport können es ändern. Einzelne Komponentenaufrufe sind nicht atomar; Eine X-Übereinstimmung ist kein Beweis für eine Y/Z-Übereinstimmung oder Serverbestätigung.
- Invoke führt einen Lesevorgang im Spielthread durch; Der Arbeitsthread wartet darauf, dass der Manager die Anfrage verarbeitet. Durch Abbrechen des Skripts wird die Wartezeit unterbrochen. Pausen und zusätzliche Netzwerkanfragen werden nicht hinzugefügt.
- Externe Implementierungen von IApiBridge ohne IPredictedMovementBridge behalten einen Fallback-Wert der aktuellen Koordinaten/Richtung bei. Classic UO implementiert eine warteschlangenfähige Schnittstelle.

<a name="uo-predicteddirection-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-predicteddirection-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PredictedDirection();
UO.Print("PredictedDirection: " + Convert.ToString(result));
```

<a name="uo-predicteddirection-1-lesen-sie-eine-komponente--das-direkte-skript"></a>
#### 1. Lesen Sie eine Komponente – das direkte Skript

**Parameter und Ablauf:**

- vorhergesagt speichert einen Aufruf ohne Argumente; Convert.ToString formatiert die Zahl für das Protokoll.

```csharp
var predicted = UO.PredictedDirection();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predicteddirection-2-prognoseänderung-beobachten--skriptfunktion"></a>
#### 2. Prognoseänderung beobachten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait(100) pausiert das Beispiel für 100 ms. Vorher und Nachher können sogar mit einer Zwischenbewegung zusammenfallen; Diese Lesungen lösen keine Bewegung aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedDirection();
    await Delay(100);
    var after = UO.PredictedDirection();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predicteddirection-3-vollständige-vergleichsfunktion--skriptklasse"></a>
#### 3. Vollständige Vergleichsfunktion – Skriptklasse

**Parameter und Ablauf:**

- erwartet – ein Beispiel für Koordinaten/Höhe/Richtung, kein Argument für den nativen Befehl. PredictionEquals prüft UO.Self(), liest den Wert einmal und gibt bei Gleichheit 1 (Bedingung erfüllt) zurück, andernfalls 0 (Bedingung nicht erfüllt). Der gesamte Funktionscode wird unter „Main“ angezeigt. Das Zusammentreffen einer Komponente bedeutet nicht das Eintreffen.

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
        if (Truth(Truth(PredictionEquals(4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedDirection();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-predictedx"></a>
## UO.PredictedX

[Українська](UO-Topic-movement#uo-predictedx) · [Русский](RU-UO-Topic-movement#uo-predictedx) · [English](EN-UO-Topic-movement#uo-predictedx) · [Deutsch](DE-UO-Topic-movement#uo-predictedx) · [Français](FR-UO-Topic-movement#uo-predictedx) · [Italiano](IT-UO-Topic-movement#uo-predictedx) · [Español](ES-UO-Topic-movement#uo-predictedx) · [繁體中文](ZH-TW-UO-Topic-movement#uo-predictedx) · [日本語](JA-UO-Topic-movement#uo-predictedx) · [한국어](KO-UO-Topic-movement#uo-predictedx)

<a name="uo-predictedx-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.PredictedX();
```

Liest die vorhergesagte X-Koordinate nach den bereits in der Warteschlange befindlichen Schritten des Charakters.

<a name="uo-predictedx-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-predictedx-rückgabewert"></a>
### Rückgabewert

int X in Kartenzellen. 0 – gültige Koordinate oder Fehlen eines Zeichens.

<a name="uo-predictedx-verhalten"></a>
### Verhalten

- Nur die in der Syntax dargestellte Funktion ist UO ohne Argumente. Es gibt keine Ziel-, serial-, type-, Ziel-, Distanz- oder Timeout-Parameter. Die Zahl nicht bool, ID oder die Kachelnotation: 1 bedeutet nicht das Erreichen des Ziels.
- GetEndPosition liest die X/Y/Z/Richtung des letzten bereits hinzugefügten Mobile.Step. Wenn die Warteschlange leer ist, wird die aktuelle Position/Richtung des Charakters gelesen. Dies ist ein O(1)-Lesevorgang: Der Schritt wird nicht abgerufen, die Bewegung und das Paket werden nicht gesendet, die Route wird nicht berechnet, der Befehl wartet nicht auf einen Erfolg.
- X und Y sind Welt-/Kartenkoordinaten, keine Container-Gump-Pixel. Z ist die Höhe, nicht die Stockwerksnummer. Es wird eine einzelne Komponente zurückgegeben, kein Array oder das endgültige Ziel der gesamten Route.
- Dies ist eine lokale Vorhersage, keine bestätigte Ankunft. Neue/abgeschlossene Schritte, Serverausfall, Löschen der Warteschlange oder Teleport können es ändern. Einzelne Komponentenaufrufe sind nicht atomar; Eine X-Übereinstimmung ist kein Beweis für eine Y/Z-Übereinstimmung oder Serverbestätigung.
- Invoke führt einen Lesevorgang im Spielthread durch; Der Arbeitsthread wartet darauf, dass der Manager die Anfrage verarbeitet. Durch Abbrechen des Skripts wird die Wartezeit unterbrochen. Pausen und zusätzliche Netzwerkanfragen werden nicht hinzugefügt.
- Externe Implementierungen von IApiBridge ohne IPredictedMovementBridge behalten einen Fallback-Wert der aktuellen Koordinaten/Richtung bei. Classic UO implementiert eine warteschlangenfähige Schnittstelle.

<a name="uo-predictedx-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-predictedx-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PredictedX();
UO.Print("PredictedX: " + Convert.ToString(result));
```

<a name="uo-predictedx-1-lesen-sie-eine-komponente--das-direkte-skript"></a>
#### 1. Lesen Sie eine Komponente – das direkte Skript

**Parameter und Ablauf:**

- vorhergesagt speichert einen Aufruf ohne Argumente; Convert.ToString formatiert die Zahl für das Protokoll.

```csharp
var predicted = UO.PredictedX();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedx-2-prognoseänderung-beobachten--skriptfunktion"></a>
#### 2. Prognoseänderung beobachten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait(100) pausiert das Beispiel für 100 ms. Vorher und Nachher können sogar mit einer Zwischenbewegung zusammenfallen; Diese Lesungen lösen keine Bewegung aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedX();
    await Delay(100);
    var after = UO.PredictedX();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedx-3-vollständige-vergleichsfunktion--skriptklasse"></a>
#### 3. Vollständige Vergleichsfunktion – Skriptklasse

**Parameter und Ablauf:**

- erwartet – ein Beispiel für Koordinaten/Höhe/Richtung, kein Argument für den nativen Befehl. PredictionEquals prüft UO.Self(), liest den Wert einmal und gibt bei Gleichheit 1 (Bedingung erfüllt) zurück, andernfalls 0 (Bedingung nicht erfüllt). Der gesamte Funktionscode wird unter „Main“ angezeigt. Das Zusammentreffen einer Komponente bedeutet nicht das Eintreffen.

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
        if (Truth(Truth(PredictionEquals(1445)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedX();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-predictedy"></a>
## UO.PredictedY

[Українська](UO-Topic-movement#uo-predictedy) · [Русский](RU-UO-Topic-movement#uo-predictedy) · [English](EN-UO-Topic-movement#uo-predictedy) · [Deutsch](DE-UO-Topic-movement#uo-predictedy) · [Français](FR-UO-Topic-movement#uo-predictedy) · [Italiano](IT-UO-Topic-movement#uo-predictedy) · [Español](ES-UO-Topic-movement#uo-predictedy) · [繁體中文](ZH-TW-UO-Topic-movement#uo-predictedy) · [日本語](JA-UO-Topic-movement#uo-predictedy) · [한국어](KO-UO-Topic-movement#uo-predictedy)

<a name="uo-predictedy-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.PredictedY();
```

Liest die vorhergesagte Y-Koordinate nach den bereits in der Warteschlange befindlichen Schritten des Charakters.

<a name="uo-predictedy-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-predictedy-rückgabewert"></a>
### Rückgabewert

int Y in Kartenzellen. 0 – gültige Koordinate oder Fehlen eines Zeichens.

<a name="uo-predictedy-verhalten"></a>
### Verhalten

- Nur die in der Syntax dargestellte Funktion ist UO ohne Argumente. Es gibt keine Ziel-, serial-, type-, Ziel-, Distanz- oder Timeout-Parameter. Die Zahl nicht bool, ID oder die Kachelnotation: 1 bedeutet nicht das Erreichen des Ziels.
- GetEndPosition liest die X/Y/Z/Richtung des letzten bereits hinzugefügten Mobile.Step. Wenn die Warteschlange leer ist, wird die aktuelle Position/Richtung des Charakters gelesen. Dies ist ein O(1)-Lesevorgang: Der Schritt wird nicht abgerufen, die Bewegung und das Paket werden nicht gesendet, die Route wird nicht berechnet, der Befehl wartet nicht auf einen Erfolg.
- X und Y sind Welt-/Kartenkoordinaten, keine Container-Gump-Pixel. Z ist die Höhe, nicht die Stockwerksnummer. Es wird eine einzelne Komponente zurückgegeben, kein Array oder das endgültige Ziel der gesamten Route.
- Dies ist eine lokale Vorhersage, keine bestätigte Ankunft. Neue/abgeschlossene Schritte, Serverausfall, Löschen der Warteschlange oder Teleport können es ändern. Einzelne Komponentenaufrufe sind nicht atomar; Eine X-Übereinstimmung ist kein Beweis für eine Y/Z-Übereinstimmung oder Serverbestätigung.
- Invoke führt einen Lesevorgang im Spielthread durch; Der Arbeitsthread wartet darauf, dass der Manager die Anfrage verarbeitet. Durch Abbrechen des Skripts wird die Wartezeit unterbrochen. Pausen und zusätzliche Netzwerkanfragen werden nicht hinzugefügt.
- Externe Implementierungen von IApiBridge ohne IPredictedMovementBridge behalten einen Fallback-Wert der aktuellen Koordinaten/Richtung bei. Classic UO implementiert eine warteschlangenfähige Schnittstelle.

<a name="uo-predictedy-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-predictedy-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PredictedY();
UO.Print("PredictedY: " + Convert.ToString(result));
```

<a name="uo-predictedy-1-lesen-sie-eine-komponente--das-direkte-skript"></a>
#### 1. Lesen Sie eine Komponente – das direkte Skript

**Parameter und Ablauf:**

- vorhergesagt speichert einen Aufruf ohne Argumente; Convert.ToString formatiert die Zahl für das Protokoll.

```csharp
var predicted = UO.PredictedY();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedy-2-prognoseänderung-beobachten--skriptfunktion"></a>
#### 2. Prognoseänderung beobachten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait(100) pausiert das Beispiel für 100 ms. Vorher und Nachher können sogar mit einer Zwischenbewegung zusammenfallen; Diese Lesungen lösen keine Bewegung aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedY();
    await Delay(100);
    var after = UO.PredictedY();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedy-3-vollständige-vergleichsfunktion--skriptklasse"></a>
#### 3. Vollständige Vergleichsfunktion – Skriptklasse

**Parameter und Ablauf:**

- erwartet – ein Beispiel für Koordinaten/Höhe/Richtung, kein Argument für den nativen Befehl. PredictionEquals prüft UO.Self(), liest den Wert einmal und gibt bei Gleichheit 1 (Bedingung erfüllt) zurück, andernfalls 0 (Bedingung nicht erfüllt). Der gesamte Funktionscode wird unter „Main“ angezeigt. Das Zusammentreffen einer Komponente bedeutet nicht das Eintreffen.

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
        if (Truth(Truth(PredictionEquals(1690)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedY();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-predictedz"></a>
## UO.PredictedZ

[Українська](UO-Topic-movement#uo-predictedz) · [Русский](RU-UO-Topic-movement#uo-predictedz) · [English](EN-UO-Topic-movement#uo-predictedz) · [Deutsch](DE-UO-Topic-movement#uo-predictedz) · [Français](FR-UO-Topic-movement#uo-predictedz) · [Italiano](IT-UO-Topic-movement#uo-predictedz) · [Español](ES-UO-Topic-movement#uo-predictedz) · [繁體中文](ZH-TW-UO-Topic-movement#uo-predictedz) · [日本語](JA-UO-Topic-movement#uo-predictedz) · [한국어](KO-UO-Topic-movement#uo-predictedz)

<a name="uo-predictedz-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.PredictedZ();
```

Liest die vorhergesagte Z-Höhe nach den bereits in der Warteschlange befindlichen Schritten des Charakters.

<a name="uo-predictedz-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-predictedz-rückgabewert"></a>
### Rückgabewert

int Z, vorzeichenbehaftete Höhe -128..127; ein negativer Wert bleibt erhalten. 0 – akzeptable Größe oder Fehlen des Zeichens.

<a name="uo-predictedz-verhalten"></a>
### Verhalten

- Nur die in der Syntax dargestellte Funktion ist UO ohne Argumente. Es gibt keine Ziel-, serial-, type-, Ziel-, Distanz- oder Timeout-Parameter. Die Zahl nicht bool, ID oder die Kachelnotation: 1 bedeutet nicht das Erreichen des Ziels.
- GetEndPosition liest die X/Y/Z/Richtung des letzten bereits hinzugefügten Mobile.Step. Wenn die Warteschlange leer ist, wird die aktuelle Position/Richtung des Charakters gelesen. Dies ist ein O(1)-Lesevorgang: Der Schritt wird nicht abgerufen, die Bewegung und das Paket werden nicht gesendet, die Route wird nicht berechnet, der Befehl wartet nicht auf einen Erfolg.
- X und Y sind Welt-/Kartenkoordinaten, keine Container-Gump-Pixel. Z ist die Höhe, nicht die Stockwerksnummer. Es wird eine einzelne Komponente zurückgegeben, kein Array oder das endgültige Ziel der gesamten Route.
- Dies ist eine lokale Vorhersage, keine bestätigte Ankunft. Neue/abgeschlossene Schritte, Serverausfall, Löschen der Warteschlange oder Teleport können es ändern. Einzelne Komponentenaufrufe sind nicht atomar; Eine X-Übereinstimmung ist kein Beweis für eine Y/Z-Übereinstimmung oder Serverbestätigung.
- Invoke führt einen Lesevorgang im Spielthread durch; Der Arbeitsthread wartet darauf, dass der Manager die Anfrage verarbeitet. Durch Abbrechen des Skripts wird die Wartezeit unterbrochen. Pausen und zusätzliche Netzwerkanfragen werden nicht hinzugefügt.
- Externe Implementierungen von IApiBridge ohne IPredictedMovementBridge behalten einen Fallback-Wert der aktuellen Koordinaten/Richtung bei. Classic UO implementiert eine warteschlangenfähige Schnittstelle.

<a name="uo-predictedz-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-predictedz-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.PredictedZ();
UO.Print("PredictedZ: " + Convert.ToString(result));
```

<a name="uo-predictedz-1-lesen-sie-eine-komponente--das-direkte-skript"></a>
#### 1. Lesen Sie eine Komponente – das direkte Skript

**Parameter und Ablauf:**

- vorhergesagt speichert einen Aufruf ohne Argumente; Convert.ToString formatiert die Zahl für das Protokoll.

```csharp
var predicted = UO.PredictedZ();
UO.Print("Predicted: " + Convert.ToString(predicted));
```

<a name="uo-predictedz-2-prognoseänderung-beobachten--skriptfunktion"></a>
#### 2. Prognoseänderung beobachten – Skriptfunktion

**Parameter und Ablauf:**

- UO.Wait(100) pausiert das Beispiel für 100 ms. Vorher und Nachher können sogar mit einer Zwischenbewegung zusammenfallen; Diese Lesungen lösen keine Bewegung aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PredictedZ();
    await Delay(100);
    var after = UO.PredictedZ();
    if (Truth(before != after))
    {
        UO.Print("Prediction changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-predictedz-3-vollständige-vergleichsfunktion--skriptklasse"></a>
#### 3. Vollständige Vergleichsfunktion – Skriptklasse

**Parameter und Ablauf:**

- erwartet – ein Beispiel für Koordinaten/Höhe/Richtung, kein Argument für den nativen Befehl. PredictionEquals prüft UO.Self(), liest den Wert einmal und gibt bei Gleichheit 1 (Bedingung erfüllt) zurück, andernfalls 0 (Bedingung nicht erfüllt). Der gesamte Funktionscode wird unter „Main“ angezeigt. Das Zusammentreffen einer Komponente bedeutet nicht das Eintreffen.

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
        if (Truth(Truth(PredictionEquals(-4)) == true))
        {
            UO.Print("Queued endpoint matches this component");
        }
        else
        {
            UO.Print("Different component or no player");
        }

        return null;
    }

    dynamic PredictionEquals(dynamic expected)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var predicted = UO.PredictedZ();
        return Truth(predicted == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
