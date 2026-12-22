# UO-Befehle 1

<a name="entry-api-uo-activatehandle"></a>

[Українська](UO-Commands-01#entry-api-uo-activatehandle) · [Русский](RU-UO-Commands-01#entry-api-uo-activatehandle) · [English](EN-UO-Commands-01#entry-api-uo-activatehandle) · [Deutsch](DE-UO-Commands-01#entry-api-uo-activatehandle) · [Français](FR-UO-Commands-01#entry-api-uo-activatehandle) · [Italiano](IT-UO-Commands-01#entry-api-uo-activatehandle) · [Español](ES-UO-Commands-01#entry-api-uo-activatehandle) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-activatehandle) · [日本語](JA-UO-Commands-01#entry-api-uo-activatehandle) · [한국어](KO-UO-Commands-01#entry-api-uo-activatehandle)

<a name="entry-api-uo-activatehandle-uoactivatehandle"></a>
## UO.ActivateHandle

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-activatehandle-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ActivateHandle();
```

Fordert Windows/SDL auf, das aktuelle Clientfenster in den Vordergrund zu bringen. Es gibt keine Argumente oder Ergebnisse. Dies ist ein Fensterbefehl, kein Gegenstand, keine Fertigkeit oder Zielanwendung; Der tatsächliche Fokus hängt vom Fenstersystem ab.

<a name="entry-api-uo-activatehandle-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-activatehandle-rückgabewert"></a>
### Rückgabewert

`void`. Der Aufruf fordert lediglich die Aktivierung des Fensters an; Es erkennt nicht an, dass das Fenstersystem es in den Vordergrund gebracht hat.

<a name="entry-api-uo-activatehandle-verhalten"></a>
### Verhalten

- Der Client öffnet das Spielansichtsfenster über SDL. Der Befehl sendet kein Spielpaket und führt keine Aktion in der Welt aus. Ein minimiertes Fenster oder Einschränkungen des Fenstersystems können den tatsächlichen Fokus verhindern.
- RequireGameView erfordert Client.Game. Wenn das ClassicUO-Grafikfenster nicht geöffnet ist, löst Bridge InvalidOperationException aus. SDL_RaiseWindow fordert, dass ein vorhandenes Fenster geöffnet wird; Die Entscheidung über den Fokus bleibt dem Fenstersystem überlassen.

<a name="entry-api-uo-activatehandle-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-activatehandle-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ActivateHandle");
UO.ActivateHandle();
```

<a name="entry-api-uo-activatehandle-1-fordern-sie-an-dass-das-clientfenster-in-den-vordergrund-gebracht-wird---direktes-drehbuch"></a>
#### 1. Fordern Sie an, dass das Clientfenster in den Vordergrund gebracht wird. - direktes Drehbuch

**Parameter und Ablauf:**

- Fordern Sie an, dass das Clientfenster in den Vordergrund gebracht wird.

```csharp
UO.ActivateHandle();
```

<a name="entry-api-uo-activatehandle-2-fordern-sie-keinen-fensterfokus-an-bevor-sie-eine-verbindung-zum-spiel-herstellen---skriptfunktion"></a>
#### 2. Fordern Sie keinen Fensterfokus an, bevor Sie eine Verbindung zum Spiel herstellen. - Skriptfunktion

**Parameter und Ablauf:**

- Fordern Sie keinen Fensterfokus an, bevor Sie eine Verbindung zum Spiel herstellen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-activatehandle-3-wickeln-sie-die-fensteraktion-in-eine-wiederverwendbare-prozedur-ein---skriptklasse"></a>
#### 3. Wickeln Sie die Fensteraktion in eine wiederverwendbare Prozedur ein. - Skriptklasse

**Parameter und Ablauf:**

- Wickeln Sie die Fensteraktion in eine wiederverwendbare Prozedur ein.
- Führen Sie die Anforderung über ein Hilfsverfahren aus.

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
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-activatehandle-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-activatehandle-uoactivatehandle--uoactivatehandle"></a>
#### `UO.ActivateHandle()` — `UO.ActivateHandle()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ActivateHandle`](DE-Runtime-Helpers-2#helper-29cd54cec880ce23).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle`](DE-Runtime-Helpers-6#helper-6051ff22f14bcce9): `bridge.ActivateHandle()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => bridge.ActivateHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addchatuserignore"></a>

[Українська](UO-Commands-01#entry-api-uo-addchatuserignore) · [Русский](RU-UO-Commands-01#entry-api-uo-addchatuserignore) · [English](EN-UO-Commands-01#entry-api-uo-addchatuserignore) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addchatuserignore) · [Français](FR-UO-Commands-01#entry-api-uo-addchatuserignore) · [Italiano](IT-UO-Commands-01#entry-api-uo-addchatuserignore) · [Español](ES-UO-Commands-01#entry-api-uo-addchatuserignore) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addchatuserignore) · [日本語](JA-UO-Commands-01#entry-api-uo-addchatuserignore) · [한국어](KO-UO-Commands-01#entry-api-uo-addchatuserignore)

<a name="entry-api-uo-addchatuserignore-uoaddchatuserignore"></a>
## UO.AddChatUserIgnore

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-addchatuserignore-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddChatUserIgnore(object? userName);
```

Fügt den Namen des Absenders zur Filterliste für lokale Protokollnachrichten hinzu. Der Filter arbeitet auf diesem Client und sendet keine Anfrage an den Server.

<a name="entry-api-uo-addchatuserignore-parameter"></a>
### Parameter

- `userName` ist der Name des Protokollabsenders. Ein Wert, der leer ist oder Leerzeichen enthält, wird ignoriert; Randräume werden entfernt.

<a name="entry-api-uo-addchatuserignore-rückgabewert"></a>
### Rückgabewert

`void`. Der Befehl gibt keine erfolgreiche Hinzufügung zurück.

<a name="entry-api-uo-addchatuserignore-verhalten"></a>
### Verhalten

- Beim Vergleich des Absendernamens wird die Groß-/Kleinschreibung nicht beachtet. Nachrichten von einem übereinstimmenden Namen werden von einem lokalen Protokollfilter ausgeblendet; Dadurch wird kein Spieler auf dem Server blockiert. `UO.ClearChatUserIgnore()` löscht die gesamte lokale Namensliste. Durch das Löschen des Filters werden Datensätze, die bereits von der Anzeige ausgeschlossen wurden, nicht wiederhergestellt.

<a name="entry-api-uo-addchatuserignore-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-addchatuserignore-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddChatUserIgnore");
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="entry-api-uo-addchatuserignore-1-neue-protokolleinträge-unter-diesem-namen-im-aktuellen-mandanten-ausblenden---direktes-drehbuch"></a>
#### 1. Neue Protokolleinträge unter diesem Namen im aktuellen Mandanten ausblenden. - direktes Drehbuch

**Parameter und Ablauf:**

- Neue Protokolleinträge unter diesem Namen im aktuellen Mandanten ausblenden.

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="entry-api-uo-addchatuserignore-2-übergeben-sie-den-namen-über-eine-string-variable---skriptfunktion"></a>
#### 2. Übergeben Sie den Namen über eine String-Variable. - Skriptfunktion

**Parameter und Ablauf:**

- Übergeben Sie den Namen über eine String-Variable.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sender = "ExampleVendor";
    UO.AddChatUserIgnore(sender);
    return null;
}
```

<a name="entry-api-uo-addchatuserignore-3-fügen-sie-dem-lokalen-filter-zwei-namen-hinzu-der-anruf-blockiert-sie-nicht-auf-dem-server---skriptklasse"></a>
#### 3. Fügen Sie dem lokalen Filter zwei Namen hinzu; Der Anruf blockiert sie nicht auf dem Server. - Skriptklasse

**Parameter und Ablauf:**

- Fügen Sie dem lokalen Filter zwei Namen hinzu; Der Anruf blockiert sie nicht auf dem Server.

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
        UO.AddChatUserIgnore("ExampleVendor");
        UO.AddChatUserIgnore("ExamplePlayer");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addchatuserignore-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-addchatuserignore-uoaddchatuserignoreusername--uoaddchatuserignoreany"></a>
#### `UO.AddChatUserIgnore(userName)` — `UO.AddChatUserIgnore(Any)`

**Parameter:** `userName` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-09563d39850bb9de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddChatUserIgnore`](DE-Runtime-Helpers-6#helper-6aed3108867cf0c8): `bridge.AddChatUserIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-adddir"></a>

<a name="entry-api-uo-adddir-uoadddir"></a>
## UO.AddDir

[Українська](UO-Topic-movement#uo-adddir) · [Русский](RU-UO-Topic-movement#uo-adddir) · [English](EN-UO-Topic-movement#uo-adddir) · [Deutsch](DE-UO-Topic-movement#uo-adddir) · [Français](FR-UO-Topic-movement#uo-adddir) · [Italiano](IT-UO-Topic-movement#uo-adddir) · [Español](ES-UO-Topic-movement#uo-adddir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-adddir) · [日本語](JA-UO-Topic-movement#uo-adddir) · [한국어](KO-UO-Topic-movement#uo-adddir)

<a name="entry-api-uo-adddir-uo-adddir-c-signaturen"></a>
<a name="entry-api-uo-adddir-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddDir(object? directions);
```

<a name="entry-api-uo-adddir-uo-adddir-parameter"></a>
<a name="entry-api-uo-adddir-parameter"></a>
### Parameter

- `directions` ist eine in der Legacy-Liste gespeicherte Zeichenfolge. Die Bedeutung und das Format des Werts hängen vom kompatiblen Skript ab, das ihn verwendet.

<a name="entry-api-uo-adddir-uo-adddir-rückgabewert"></a>
<a name="entry-api-uo-adddir-rückgabewert"></a>
### Rückgabewert

`void`. Der hinzugefügte Eintrag ist keine Bestätigung der Bewegung.

<a name="entry-api-uo-adddir-uo-adddir-verhalten"></a>
<a name="entry-api-uo-adddir-verhalten"></a>
### Verhalten

- Der Wert wird zur Liste `AddDir` des aktuellen Laufzeitstatus hinzugefügt. Der Aufruf selbst übergibt kein Bewegungspaket, bewegt das Zeichen nicht und verfügt nicht über einen dokumentierten öffentlichen Getter zum Lesen dieser Liste.

<a name="entry-api-uo-adddir-uo-adddir-eigenständige-c-skripte"></a>
<a name="entry-api-uo-adddir-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-adddir-uo-adddir-einfaches-beispiel"></a>
<a name="entry-api-uo-adddir-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddDir");
UO.AddDir("E");
```

<a name="entry-api-uo-adddir-uo-adddir-1-speichern-sie-die-richtung-als-legacy-kompatiblen-eintrag-ohne-das-zeichen-zu-verschieben---direktes-drehbuch"></a>
<a name="entry-api-uo-adddir-1-speichern-sie-die-richtung-als-legacy-kompatiblen-eintrag-ohne-das-zeichen-zu-verschieben---direktes-drehbuch"></a>
#### 1. Speichern Sie die Richtung als Legacy-kompatiblen Eintrag, ohne das Zeichen zu verschieben. - direktes Drehbuch

**Parameter und Ablauf:**

- Speichern Sie die Richtung als Legacy-kompatiblen Eintrag, ohne das Zeichen zu verschieben.

```csharp
UO.AddDir("E");
```

<a name="entry-api-uo-adddir-uo-adddir-2-übergeben-sie-den-wert-von-der-variablen-an-die-legacy-liste-adddir---skriptfunktion"></a>
<a name="entry-api-uo-adddir-2-übergeben-sie-den-wert-von-der-variablen-an-die-legacy-liste-adddir---skriptfunktion"></a>
#### 2. Übergeben Sie den Wert von der Variablen an die Legacy-Liste AddDir. - Skriptfunktion

**Parameter und Ablauf:**

- Übergeben Sie den Wert von der Variablen an die Legacy-Liste AddDir.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

<a name="entry-api-uo-adddir-uo-adddir-3-jeder-aufruf-fügt-dem-laufzeitstatus-einen-weiteren-string-eintrag-hinzu---skriptklasse"></a>
<a name="entry-api-uo-adddir-3-jeder-aufruf-fügt-dem-laufzeitstatus-einen-weiteren-string-eintrag-hinzu---skriptklasse"></a>
#### 3. Jeder Aufruf fügt dem Laufzeitstatus einen weiteren String-Eintrag hinzu. - Skriptklasse

**Parameter und Ablauf:**

- Jeder Aufruf fügt dem Laufzeitstatus einen weiteren String-Eintrag hinzu.
- Auch die Hilfsprozedur sendet keinen Bewegungsbefehl.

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
        AddLegacyDirection("W");
        return null;
    }

    void AddLegacyDirection(dynamic entry)
    {
        UO.AddDir(entry);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-adddir-uo-adddir-implementierung-des-befehls"></a>
<a name="entry-api-uo-adddir-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-adddir-uo-adddir-uoadddirdirections--uoadddirany"></a>
<a name="entry-api-uo-adddir-uoadddirdirections--uoadddirany"></a>
#### `UO.AddDir(directions)` — `UO.AddDir(Any)`

**Parameter:** `directions` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-685bbe2236caf830).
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

<a name="entry-api-uo-adddir-uo-addstep"></a>


<a name="entry-api-uo-addfigure"></a>

[Українська](UO-Commands-01#entry-api-uo-addfigure) · [Русский](RU-UO-Commands-01#entry-api-uo-addfigure) · [English](EN-UO-Commands-01#entry-api-uo-addfigure) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addfigure) · [Français](FR-UO-Commands-01#entry-api-uo-addfigure) · [Italiano](IT-UO-Commands-01#entry-api-uo-addfigure) · [Español](ES-UO-Commands-01#entry-api-uo-addfigure) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addfigure) · [日本語](JA-UO-Commands-01#entry-api-uo-addfigure) · [한국어](KO-UO-Commands-01#entry-api-uo-addfigure)

<a name="entry-api-uo-addfigure-uoaddfigure"></a>
## UO.AddFigure

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-addfigure-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.AddFigure(object? figure);
```

Fügt der ClassicUO-Weltkarte eine lokale Figur hinzu und gibt ihre ID zurück. Die Zahl wird clientseitig gespeichert, der Spielserver wird nicht benachrichtigt.

<a name="entry-api-uo-addfigure-parameter"></a>
### Parameter

<a name="entry-api-uo-addfigure-rückgabewert"></a>
### Rückgabewert

`int` ist das positive ID der hinzugefügten Zahl. `0` wird zurückgegeben, wenn die Zahlendaten falsch sind oder die Karte das Hinzufügen verweigert. Übertragen Sie das empfangene ID an `UO.UpdateFigure` oder `UO.RemoveFigure`.

<a name="entry-api-uo-addfigure-verhalten"></a>
### Verhalten

- Erstellt eine lokale Figur für `WorldMapGump`. Linie, Ellipse, Rechteck, Richtungspfeil und Text werden unterstützt. Die `fcWorld`-Koordinaten folgen der Kartentransformation und dem Maßstab; `fcScreen` werden relativ zum Kartenfenster gemessen. Die Formen für die ausgewählte Facette werden angezeigt.

Array-Format: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. `kind`: `0` Linie, `1` Ellipse, `2` Rechteck, `3` Richtungspfeil, `4` Text. `coord`: `0` world, `1` Bildschirm. `color` verwendet die Bytereihenfolge Delphi `TColor` (`0x00BBGGRR`). Bei einem Pfeil mit Weltkoordinaten und `x2=0,y2=0` ist der Startpunkt das aktuelle Zeichen. Aus Kompatibilitätsgründen werden die historischen Versionen `brushColor` und `brushStyle` übernommen; Die visuelle Schattierung garantiert keine vollständige Übereinstimmung mit Delphi.

Die Figur verbleibt in der Client-Sammlung, bis sie gelöscht/bereinigt wird oder der Prozess endet. Bei einem Facettenwechsel werden nur Figuren ausgeblendet, die zu einer anderen Facette gehören.
- Es werden mindestens 9 Felder akzeptiert. Fehlt worldNum, wird die aktuelle Karte verwendet; ohne Text wird ein leerer String genommen. Art ist beschränkt auf 0..4, Koordinate - 0..1; andere Bedeutungen geben 0. Negativ worldNum ermöglicht die Anzeige auf jeder Facette. Der ID-Zähler wird erhöht, bevor SetBadNewbieMapFigure geprüft wird, sodass ein abgelehntes Stück eine Lücke in ID hinterlassen kann. Sammlung WorldMapGump statisch in Bearbeitung; Reguläre Skripte eines Managers verwenden einen gemeinsamen persistenten Laufzeitstatus.
- brushColor und brushStyle werden im Eintrag gespeichert, aber der aktuelle Renderer verwendet sie nicht. Die Linie und das Rechteck werden als Umriss gezeichnet; Die Ellipse besteht aus 32 Segmenten. Die Textsignatur wird nur für kind=4; andere Arten geben es nicht aus. Farbe gibt den Umriss im Format COLORREF 0x00BBGGRR an.

<a name="entry-api-uo-addfigure-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-addfigure-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-addfigure-1-roter-umriss-eines-rechtecks-auf-der-spielkarte--direktes-skript"></a>
#### 1. Roter Umriss eines Rechtecks ​​auf der Spielkarte – direktes Skript

**Parameter und Ablauf:**

- kind=2 zeichnet einen roten Umriss. Das Textfeld mit dem Wert Fläche wird gespeichert, aber für diesen Typ wird die Beschriftung nicht gezeichnet; Der Text gibt kind=4 aus.

```csharp
dynamic[] fig = new dynamic[checked((int)(11) + 1)];
fig[0] = 2;
fig[1] = 0;
fig[2] = UO.GetX("self")-3;
fig[3] = UO.GetY("self")-3;
fig[4] = UO.GetX("self")+3;
fig[5] = UO.GetY("self")+3;
fig[6] = 0;
fig[7] = 1;
fig[8] = 255;
fig[9] = UO.WorldNum();
fig[10] = "Area";
var figureId = UO.AddFigure(fig);
```

<a name="entry-api-uo-addfigure-2-ein-pfeil-von-einem-charakter-zu-einem-punkt-auf-der-spielkarte--eine-skriptfunktion"></a>
#### 2. Ein Pfeil von einem Charakter zu einem Punkt auf der Spielkarte – eine Skriptfunktion

**Parameter und Ablauf:**

- Mit world-Koordinaten und x2=0,y2=0 wird der Ursprung des Pfeils von der Position des Zeichens beim Zeichnen übernommen. Text mit dem Wert East für kind=3 wird nicht ausgegeben.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] dirFig = new dynamic[checked((int)(11) + 1)];
    dirFig[0] = 3;
    dirFig[1] = 0;
    dirFig[2] = UO.GetX("self") + 10;
    dirFig[3] = UO.GetY("self");
    dirFig[4] = 0;
    dirFig[5] = 0;
    dirFig[6] = 0;
    dirFig[7] = 1;
    dirFig[8] = 65280;
    dirFig[9] = UO.WorldNum();
    dirFig[10] = "East";
    var arrowId = UO.AddFigure(dirFig);
    return null;
}
```

<a name="entry-api-uo-addfigure-3-erstellen-sie-eine-blaue-linie-zwischen-zwei-punkten-der-aktuellen-facette---skriptklasse"></a>
#### 3. Erstellen Sie eine blaue Linie zwischen zwei Punkten der aktuellen Facette. - Skriptklasse

**Parameter und Ablauf:**

- Erstellen Sie eine blaue Linie zwischen zwei Punkten der aktuellen Facette.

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
        dynamic[] lineFig = new dynamic[checked((int)(11) + 1)];
        lineFig[0] = 0;
        lineFig[1] = 0;
        lineFig[2] = UO.GetX("self");
        lineFig[3] = UO.GetY("self");
        lineFig[4] = UO.GetX("self") + 8;
        lineFig[5] = UO.GetY("self");
        lineFig[6] = 0;
        lineFig[7] = 1;
        lineFig[8] = 16711680;
        lineFig[9] = UO.WorldNum();
        lineFig[10] = "";
        var lineId = UO.AddFigure(lineFig);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addfigure-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-addfigure-uoaddfigurefigure--uoaddfigureany"></a>
#### `UO.AddFigure(figure)` — `UO.AddFigure(Any)`

**Parameter:** `figure` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#helper-94fcaa9dd57afb0a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](DE-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(0, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](DE-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](DE-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addfigure":

                {

                    if (!TryMapFigureArg(0, out int[] figure, out string figureText))

                        return InjectionValue.Zero;

                    int id = state.NextMapFigureId++;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.Zero;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return new InjectionValue(id);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addfindlist"></a>

[Українська](UO-Commands-01#entry-api-uo-addfindlist) · [Русский](RU-UO-Commands-01#entry-api-uo-addfindlist) · [English](EN-UO-Commands-01#entry-api-uo-addfindlist) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addfindlist) · [Français](FR-UO-Commands-01#entry-api-uo-addfindlist) · [Italiano](IT-UO-Commands-01#entry-api-uo-addfindlist) · [Español](ES-UO-Commands-01#entry-api-uo-addfindlist) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addfindlist) · [日本語](JA-UO-Commands-01#entry-api-uo-addfindlist) · [한국어](KO-UO-Commands-01#entry-api-uo-addfindlist)

<a name="entry-api-uo-addfindlist-uoaddfindlist"></a>
## UO.AddFindList

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-addfindlist-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddFindList(object? list, object? @type);
void UO.AddFindList(object? list, object? @type, object? color);
```

Fügt die Regel type/hue zum benannten Satz für UO.FindList hinzu. Mit dem Set können Sie wiederholt nach mehreren Arten von Objekten oder Mobilgeräten suchen und die Priorität der Typen in der Reihenfolge der Hinzufügung festlegen.

<a name="entry-api-uo-addfindlist-parameter"></a>
### Parameter

- `list` – Der Name des Regelsatzes, zum Beispiel „loot“. Übergeben Sie die Zeichenfolge ohne |: Dieses Zeichen wird als Trennzeichen innerhalb des Datensatzes verwendet. Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist kein serial-Container oder ein Array gefundener Elemente.
- `type` – Grafik/type eines Artikels oder body mobile, nicht sein serial. Typischerweise int 0..65535, einschließlich 0x0EED; -1 oder 0xFFFF bedeutet jedes type bei der Suche. Geben Sie einen Wert pro Eintrag an. Mehrere Typen werden durch separate Aufrufe hinzugefügt.
- `color` – Farbton eines Objekts/Körpers, nicht RGB. int 0..65535; 0 – normal hue 0, -1 oder 0xFFFF – beliebig. In AddFindList bedeutet das Überspringen von Farben jedes hue bei der Suche.

<a name="entry-api-uo-addfindlist-rückgabewert"></a>
### Rückgabewert

void: Kein Rückgabewert. Weisen Sie den Aufruf keiner Variablen zu und testen Sie ihn nicht auf true/1. Der Status der Definitionen kann abgeleitet werden UO.InfoFindList(); die Suche selbst wird separat über UO.FindList() gestartet.

<a name="entry-api-uo-addfindlist-verhalten"></a>
### Verhalten

- Definitionen befinden sich im Status der angegebenen Skriptlaufzeit. Eine unabhängige andere Laufzeit verfügt über einen eigenen Satz. Durch das Schließen des IDE-Fensters werden diese Regeln nicht gelöscht. Dies ist keine Einstellungsdatei oder eine Liste globaler Spielobjekte.
- AddFindList hängt den Eintrag am Ende an; Wiederholungen werden nicht gelöscht. Um Ihr Kit erneut bereitzustellen, rufen Sie zunächst ClearFindList("Name") auf. Durch das Ändern von Definitionen werden bereits empfangene FindItem/FindCount/GetFoundItems nicht gelöscht.
- Der Datensatz speichert Textfelder. Das numerische Literal 0x0EED wird als „3821“ gespeichert, die Zeichenfolge „0x0EED“ wird als „0x0EED“ gespeichert. Die Suche wandelt beide Optionen in eine Zahl um und DeleteFindList vergleicht den gespeicherten Text. Verwenden Sie beim Hinzufügen und Löschen dasselbe Formular.
- Der unbekannte Name in FindList ist kein leerer registrierter Satz: Die Engine versucht, ihn als Liste numerischer Typen zu analysieren. Ein nicht numerischer Name verursacht einen Konvertierungsfehler. Erstellen Sie nach dem Löschen des letzten Eintrags einen neuen Satz, bevor Sie nach diesem Namen suchen.
- Die Argumente werden sofort gespeichert; Die numerische type/hue-Prüfung wird bei FindList durchgeführt. AddFindList sucht nicht nach Gegenständen, trägt diese nicht und fügt serial nicht zu Ignore hinzu.

<a name="entry-api-uo-addfindlist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-addfindlist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddFindList");
UO.AddFindList("simple_loot", 0x0EED);
```

<a name="entry-api-uo-addfindlist-1-bereiten-sie-ihr-eigenes-beuteset-vor-und-erhalten-sie-ergebnisse--direktes-skript"></a>
#### 1. Bereiten Sie Ihr eigenes Beuteset vor und erhalten Sie Ergebnisse – direktes Skript

**Parameter und Ablauf:**

- 0x0EED ist Gold, 0x0F7A ist das zweite graphic des Sets. Ersetzen Sie für andere Serverdaten die Grafiken. Das vollständige BuildLoot-Verfahren ist oben angegeben.
- FindCount(item) liest die Anzahl der Einheiten eines bestimmten Stapels; GetFoundItems enthält eindeutiges serial. In diesem Beispiel wird keine Übertragung durchgeführt.

```csharp
BuildLoot();
var first = UO.FindList("loot", "ground", 2, -1, false, 5, false);
if (Truth(first == ""))
{
    UO.Print("No matching loot nearby");
    return null;
}
var items = UO.GetFoundItems();
foreach (var item in items)
{
    UO.Print(UO.GetName(item) + " | stack: " + Convert.ToString(UO.FindCount(item)));
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addfindlist-2-suchen-sie-in-der-rucksack-skriptfunktion-nur-nach-einem-artikel-der-gewünschten-farbe"></a>
#### 2. Suchen Sie in der Rucksack-Skriptfunktion nur nach einem Artikel der gewünschten Farbe

**Parameter und Ablauf:**

- 0x0044 Filter hue; das ist nicht serial. backpack sucht nach dem direkten Inhalt des Rucksacks. AddObject speichert das ausgewählte Objekt unter einem Namen in dieser Laufzeit.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearFindList("colored");
    UO.AddFindList("colored", 0x0EED, 0x0044);
    var first = UO.FindList("colored", "backpack");
    if (Truth(first != ""))
    {
        UO.AddObject("colored_item", first);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addfindlist-3-körpertypen-und-mehrere-bekanntheitswerte--skriptklasse"></a>
#### 3. Körpertypen und mehrere Bekanntheitswerte – Skriptklasse

**Parameter und Ablauf:**

- In jedem Eintrag bedeutet die fehlende Farbe ein beliebiges hue. Die Zeile „5|6“ erlaubt zwei Bekanntheitscodes; Dieser Filter schließt reguläre Artikel aus. Die Suche greift Follow nicht an oder startet es nicht.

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
        UO.ClearFindList("watch");
        UO.AddFindList("watch", 0x0190);
        UO.AddFindList("watch", 0x0191);
        var nearby = UO.FindList("watch", "ground", 12, "5|6", true, 10);
        if (Truth(nearby != ""))
        {
            UO.AddObject("watched_mobile", nearby);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addfindlist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-addfindlist-uoaddfindlistlist-type--uoaddfindlistanyany"></a>
#### `UO.AddFindList(list, type)` — `UO.AddFindList(Any,Any)`

**Parameter:** `list` (Any), `type` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-B#helper-b41c58a2edb04908).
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

<a name="entry-api-uo-addfindlist-uoaddfindlistlist-type-color--uoaddfindlistanyanyany"></a>
#### `UO.AddFindList(list, type, color)` — `UO.AddFindList(Any,Any,Any)`

**Parameter:** `list` (Any), `type` (Any), `color` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-B#helper-b41c58a2edb04908).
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


<a name="entry-api-uo-addgate"></a>

[Українська](UO-Commands-01#entry-api-uo-addgate) · [Русский](RU-UO-Commands-01#entry-api-uo-addgate) · [English](EN-UO-Commands-01#entry-api-uo-addgate) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addgate) · [Français](FR-UO-Commands-01#entry-api-uo-addgate) · [Italiano](IT-UO-Commands-01#entry-api-uo-addgate) · [Español](ES-UO-Commands-01#entry-api-uo-addgate) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addgate) · [日本語](JA-UO-Commands-01#entry-api-uo-addgate) · [한국어](KO-UO-Commands-01#entry-api-uo-addgate)

<a name="entry-api-uo-addgate-uoaddgate"></a>
## UO.AddGate

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-addgate-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddGate(object? bookSerial);
```

<a name="entry-api-uo-addgate-parameter"></a>
### Parameter

- `bookSerial` ist ein Bezeichnerwert, den das kompatible Skript als Legacy-Listeneintrag speichert. Zur aktuellen Laufzeit wird der Wert in eine Zeichenfolge serialisiert; Der Befehl prüft nicht, ob ein Objekt in der Welt existiert.

<a name="entry-api-uo-addgate-rückgabewert"></a>
### Rückgabewert

`void`. Das Team bestätigt weder die Verfügbarkeit des Buches noch die Erstellung des Spieleportals.

<a name="entry-api-uo-addgate-verhalten"></a>
### Verhalten

- Der Wert wird zur Liste `AddGate` des aktuellen Laufzeitstatus hinzugefügt. In ClassicUO löst diese Kompatibilitätsliste keine Spielaktion aus und es gibt keinen dokumentierten öffentlichen Getter zum Lesen.

<a name="entry-api-uo-addgate-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-addgate-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddGate");
UO.AddGate("0x40012345");
```

<a name="entry-api-uo-addgate-1-speichern-sie-die-id-als-altdaten-ohne-das-tor-zu-öffnen---direktes-drehbuch"></a>
#### 1. Speichern Sie die ID als Altdaten, ohne das Tor zu öffnen. - direktes Drehbuch

**Parameter und Ablauf:**

- Speichern Sie die ID als Altdaten, ohne das Tor zu öffnen.

```csharp
UO.AddGate("0x40012345");
```

<a name="entry-api-uo-addgate-2-verwenden-sie-den-wert-aus-der-zeichenfolge-die-an-ein-kompatibles-skript-übergeben-wurde---skriptfunktion"></a>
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

<a name="entry-api-uo-addgate-3-schreiben-sie-den-wert-in-die-laufzeitliste-addgate---skriptklasse"></a>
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
<a name="entry-api-uo-addgate-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-addgate-uoaddgatebookserial--uoaddgateany"></a>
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


<a name="entry-api-uo-addgumpignorebyid"></a>

[Українська](UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Русский](RU-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [English](EN-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Français](FR-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Italiano](IT-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Español](ES-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [日本語](JA-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [한국어](KO-UO-Commands-01#entry-api-uo-addgumpignorebyid)

<a name="entry-api-uo-addgumpignorebyid-uoaddgumpignorebyid"></a>
## UO.AddGumpIgnoreByID

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-addgumpignorebyid-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddGumpIgnoreByID(object? id);
```

Fügt den numerischen ID-Gump zur lokalen Ausnahmeliste hinzu, die von `UO.GetGumpInfo` verwendet wird.

<a name="entry-api-uo-addgumpignorebyid-parameter"></a>
### Parameter

- `id` ist ein numerischer ID-Gump, der `UO.GetGumpInfo` zurückgibt.

<a name="entry-api-uo-addgumpignorebyid-rückgabewert"></a>
### Rückgabewert

`void`. Durch das Hinzufügen von ID wird das Fenster nicht geschlossen und es wird auch nicht bestätigt, dass der Server es verarbeitet hat.

<a name="entry-api-uo-addgumpignorebyid-verhalten"></a>
### Verhalten

<a name="entry-api-uo-addgumpignorebyid-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-addgumpignorebyid-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddGumpIgnoreByID");
UO.AddGumpIgnoreByID(123);
```

<a name="entry-api-uo-addgumpignorebyid-1-beseitigen-sie-gump-mit-id-123-aus-dem-ergebnis-von-uogetgumpinfo---direktes-drehbuch"></a>
#### 1. Beseitigen Sie Gump mit ID 123 aus dem Ergebnis von UO.GetGumpInfo. - direktes Drehbuch

**Parameter und Ablauf:**

- Beseitigen Sie Gump mit ID 123 aus dem Ergebnis von UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreByID(123);
```

<a name="entry-api-uo-addgumpignorebyid-2-speichern-sie-id-in-einer-variablen-bevor-sie-die-ausnahme-auslösen---skriptfunktion"></a>
#### 2. Speichern Sie ID in einer Variablen, bevor Sie die Ausnahme auslösen. - Skriptfunktion

**Parameter und Ablauf:**

- Speichern Sie ID in einer Variablen, bevor Sie die Ausnahme auslösen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ignoredId = 123;
    UO.AddGumpIgnoreByID(ignoredId);
    return null;
}
```

<a name="entry-api-uo-addgumpignorebyid-3-fügen-sie-etwas-id-hinzu-jede-ausnahme-betrifft-getgumpinfo---skriptklasse"></a>
#### 3. Fügen Sie etwas ID hinzu; Jede Ausnahme betrifft GetGumpInfo. - Skriptklasse

**Parameter und Ablauf:**

- Fügen Sie etwas ID hinzu; Jede Ausnahme betrifft GetGumpInfo.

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
        UO.AddGumpIgnoreByID(123);
        UO.AddGumpIgnoreByID(456);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addgumpignorebyid-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-addgumpignorebyid-uoaddgumpignorebyidid--uoaddgumpignorebyidany"></a>
#### `UO.AddGumpIgnoreByID(id)` — `UO.AddGumpIgnoreByID(Any)`

**Parameter:** `id` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-2#helper-2a3188f0d83c8372).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addgumpignorebyserial"></a>

[Українська](UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Русский](RU-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [English](EN-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Français](FR-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Italiano](IT-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Español](ES-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [日本語](JA-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [한국어](KO-UO-Commands-01#entry-api-uo-addgumpignorebyserial)

<a name="entry-api-uo-addgumpignorebyserial-uoaddgumpignorebyserial"></a>
## UO.AddGumpIgnoreBySerial

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-addgumpignorebyserial-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddGumpIgnoreBySerial(object? serial);
```

Fügt serial gump zur lokalen Ausnahmeliste hinzu, die von `UO.GetGumpInfo` verwendet wird.

<a name="entry-api-uo-addgumpignorebyserial-parameter"></a>
### Parameter

- `serial` ist ein numerischer serial-Gump, der `UO.GetGumpInfo` zurückgibt.

<a name="entry-api-uo-addgumpignorebyserial-rückgabewert"></a>
### Rückgabewert

`void`. Durch das Hinzufügen von serial wird das Fenster nicht geschlossen und es wird auch nicht bestätigt, dass der Server es verarbeitet hat.

<a name="entry-api-uo-addgumpignorebyserial-verhalten"></a>
### Verhalten

<a name="entry-api-uo-addgumpignorebyserial-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-addgumpignorebyserial-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddGumpIgnoreBySerial");
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="entry-api-uo-addgumpignorebyserial-1-beseitigen-sie-gummi-mit-serial-1073741824-aus-dem-ergebnis-uogetgumpinfo---direktes-drehbuch"></a>
#### 1. Beseitigen Sie Gummi mit serial 1073741824 aus dem Ergebnis UO.GetGumpInfo. - direktes Drehbuch

**Parameter und Ablauf:**

- Beseitigen Sie Gummi mit serial 1073741824 aus dem Ergebnis UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="entry-api-uo-addgumpignorebyserial-2-übergeben-sie-serial-aus-der-variablen---skriptfunktion"></a>
#### 2. Übergeben Sie serial aus der Variablen. - Skriptfunktion

**Parameter und Ablauf:**

- Übergeben Sie serial aus der Variablen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ignoredSerial = 1073741824;
    UO.AddGumpIgnoreBySerial(ignoredSerial);
    return null;
}
```

<a name="entry-api-uo-addgumpignorebyserial-3-eliminieren-sie-zwei-serial-gumps-aus-der-ausgabe-von-getgumpinfo---skriptklasse"></a>
#### 3. Eliminieren Sie zwei serial Gumps aus der Ausgabe von GetGumpInfo. - Skriptklasse

**Parameter und Ablauf:**

- Eliminieren Sie zwei serial Gumps aus der Ausgabe von GetGumpInfo.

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
        UO.AddGumpIgnoreBySerial(1073741824);
        UO.AddGumpIgnoreBySerial(1073741825);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addgumpignorebyserial-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-addgumpignorebyserial-uoaddgumpignorebyserialserial--uoaddgumpignorebyserialany"></a>
#### `UO.AddGumpIgnoreBySerial(serial)` — `UO.AddGumpIgnoreBySerial(Any)`

**Parameter:** `serial` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-7f1675c567b2c112).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addignorelist"></a>

[Українська](UO-Commands-01#entry-api-uo-addignorelist) · [Русский](RU-UO-Commands-01#entry-api-uo-addignorelist) · [English](EN-UO-Commands-01#entry-api-uo-addignorelist) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addignorelist) · [Français](FR-UO-Commands-01#entry-api-uo-addignorelist) · [Italiano](IT-UO-Commands-01#entry-api-uo-addignorelist) · [Español](ES-UO-Commands-01#entry-api-uo-addignorelist) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addignorelist) · [日本語](JA-UO-Commands-01#entry-api-uo-addignorelist) · [한국어](KO-UO-Commands-01#entry-api-uo-addignorelist)

<a name="entry-api-uo-addignorelist-uoaddignorelist"></a>
## UO.AddIgnoreList

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-addignorelist-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddIgnoreList(object? list, object? @type);
void UO.AddIgnoreList(object? list, object? @type, object? color);
```

Bereitet einen benannten Satz von Dingen vor, die bei der Suche übersprungen werden sollten: Wählen Sie beispielsweise kein Gold oder keine Dinge einer bestimmten Farbe aus. Die Regel wird durch type und hue spezifiziert und gilt daher für alle geeigneten Objekte, auch für die später erschienenen. Aktivieren Sie nach der Einstellung das Wählen über SelectIgnoreList.

<a name="entry-api-uo-addignorelist-parameter"></a>
### Parameter

- `list` – Beliebiger, nicht leerer Name, zum Beispiel „loot_skip“. Beim Namen wird die Groß-/Kleinschreibung nicht beachtet. Dies ist nicht der Name des Elements, nicht des serial-Containers und nicht der Name von FindList.
- `type` – Grafik/type eines Artikels oder body mobile. Zum Beispiel ist 0x0EED Gold, 0x0191 ist ein weiblicher menschlicher Körper. Zahl oder numerische Zeichenfolge („0x0EED“, „3821“); -1/anderes Negativ/0xFFFF - beliebig type. Werte größer als 65535 sind nicht zulässig. Für mehrere type fügen Sie mehrere Regeln hinzu.
- `color` – Farbton: 0 – nur ungefärbt, 0x0044 – Beispiel für eine exakte Farbe; negativ oder 0xFFFF - beliebig. Werte größer als 65535 sind nicht zulässig. In „Hinzufügen“ ist der Standardwert 1. Typ und hue innerhalb einer Regel werden durch eine UND-Bedingung verbunden; andere Regeln - ODER.

<a name="entry-api-uo-addignorelist-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Verwendung in einer separaten Zeile ohne var Ergebnis = und ohne Ankreuzen von =true. Der Befehl ändert den lokalen Filter; gibt die Anzahl der Elemente nicht zurück und sendet nichts an den Server.

<a name="entry-api-uo-addignorelist-verhalten"></a>
### Verhalten

- Fügt der durch das FIRST-Argument angegebenen Liste hinzu, unabhängig von der aktuell ausgewählten Liste. Wiederholte numerisch identische Paare werden nicht dupliziert.
- Die benannte Liste enthält die Regeln graphic/type + hue, und die reguläre Ignore enthält die spezifischen serial. Dabei handelt es sich um verschiedene Filter: Sie werden kombiniert, wenn die Suche sie unterstützt. Objekte bleiben sichtbar und für direkte UseObject/MoveItem zugänglich; Dies ist kein Hide oder Handlungsverbot.
- Beim Listennamen wird die Groß-/Kleinschreibung nicht beachtet. Randräume werden entfernt. Eine benannte Liste ist aktiv, zunächst standardmäßig. AddIgnoreList wählt es nicht automatisch aus. SelectIgnoreList("") deaktiviert nur den benannten Filter.
- Die Regeln gelten für neue Suchanfragen, einschließlich der hochgeladenen Elemente, NACHDEM sie hinzugefügt wurden. Das bereits empfangene Array und das vorherige Ergebnis FindCount werden erst bei einer erneuten Suche neu berechnet. Wählen Sie keine Liste mit der Regel -1,-1 aus, es sei denn, Sie möchten alles ausschließen.
- Der Filter berücksichtigt FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx und erweiterte Auswahlen GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, sofern vorhanden, umgeht sowohl serial als auch type/hue. Die vollständige Aufzählung GetContent/GetEquipment, GetWorldItems() ohne Argumente und die verbale Aufzählung FindMobile(human,near,...) verwenden diese Regeln nicht.
- GetIgnoreList gibt nur explizit hinzugefügtes serial zurück; Die Zeilen der benannten Liste sind in diesem Array nicht enthalten. IgnoreReset löscht den gesamten serial-Filter, IgnoreOff(serial) entfernt eine serial-Ausnahme; Die genannten Regeln bleiben erhalten. ClearIgnoreList() ohne Argumente löscht beide Ansichten.
- Der Status gehört zum allgemeinen Status der Client-Profilskripte. Die Änderung wirkt sich auf andere Skripte mit diesem Status aus. Die Einstellungen sind im gespeicherten Snapshot enthalten. Nach der Änderung der Regeln kann ein anderes Skript bereits eine Suche mit dem zuvor erstellten Snapshot durchführen – bei der nächsten Suche wird das Update angezeigt.

<a name="entry-api-uo-addignorelist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-addignorelist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddIgnoreList");
UO.AddIgnoreList("simple_skip", 0x0EED);
```

<a name="entry-api-uo-addignorelist-1-überspringen-sie-alle-goldstapel-wenn-sie-auf-dem-boden-suchen--direktes-skript"></a>
#### 1. Überspringen Sie alle Goldstapel, wenn Sie auf dem Boden suchen – direktes Skript

**Parameter und Ablauf:**

- loot_skip – Name festlegen. Die fehlende Farbe bedeutet irgendein hue. FindType gibt den Hex-String ID oder den leeren String zurück; Hier wird das Ergebnis unter next_loot gespeichert und das Element wird nicht verschoben. Bei der Suche nach Land kann man auch mobile finden.

```csharp
UO.AddIgnoreList("loot_skip", 0x0EED);
UO.SelectIgnoreList("loot_skip");
var item = UO.FindType(-1, -1, "ground");
if (Truth(item == ""))
{
    UO.Print("No unignored ground object found");
    return null;
}
UO.AddObject("next_loot", item);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addignorelist-2-schließen-sie-nur-eine-farbe-der-robe-aus--skriptfunktion"></a>
#### 2. Schließen Sie nur eine Farbe der Robe aus – Skriptfunktion

**Parameter und Ablauf:**

- 0x1F03 - graphic Roben; 0x0044 ist ein Beispiel für eine geschützte Farbe. Robu ermöglicht eine weitere hue-Suche. Dies ist ein Schutz vor Auswahl durch Filtersuche, nicht vor direktem MoveItem durch das bekannte ID.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044);
    UO.SelectIgnoreList("keep_colored");
    var robe = UO.FindType(0x1F03, -1, "backpack");
    if (Truth(robe != ""))
    {
        UO.AddObject("candidate_robe", robe);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addignorelist-3-erstellen-sie-zwei-unabhängige-sätze-und-schließen-sie-einen-ein--die-skriptklasse"></a>
#### 3. Erstellen Sie zwei unabhängige Sätze und schließen Sie einen ein – die Skriptklasse

**Parameter und Ablauf:**

- Regeln werden in beiden Listen gespeichert. Um sowohl Gold als auch Roben gleichzeitig auszuschließen, fügen Sie beide type derselben Liste hinzu.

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
        UO.AddIgnoreList("skip_gold", 0x0EED);
        UO.AddIgnoreList("skip_robes", 0x1F03);
        UO.SelectIgnoreList("skip_gold");
        UO.SelectIgnoreList("skip_robes");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addignorelist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-addignorelist-uoaddignorelistlist-type--uoaddignorelistanyany"></a>
#### `UO.AddIgnoreList(list, type)` — `UO.AddIgnoreList(Any,Any)`

**Parameter:** `list` (Any), `type` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-5#helper-5c50aff578bce349).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](DE-Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addignorelist":

                    state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]),

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1);

                    break;
```

<a name="entry-api-uo-addignorelist-uoaddignorelistlist-type-color--uoaddignorelistanyanyany"></a>
#### `UO.AddIgnoreList(list, type, color)` — `UO.AddIgnoreList(Any,Any,Any)`

**Parameter:** `list` (Any), `type` (Any), `color` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-5#helper-5c50aff578bce349).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](DE-Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addignorelist":

                    state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]),

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addjournalignore"></a>

[Українська](UO-Commands-01#entry-api-uo-addjournalignore) · [Русский](RU-UO-Commands-01#entry-api-uo-addjournalignore) · [English](EN-UO-Commands-01#entry-api-uo-addjournalignore) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addjournalignore) · [Français](FR-UO-Commands-01#entry-api-uo-addjournalignore) · [Italiano](IT-UO-Commands-01#entry-api-uo-addjournalignore) · [Español](ES-UO-Commands-01#entry-api-uo-addjournalignore) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addjournalignore) · [日本語](JA-UO-Commands-01#entry-api-uo-addjournalignore) · [한국어](KO-UO-Commands-01#entry-api-uo-addjournalignore)

<a name="entry-api-uo-addjournalignore-uoaddjournalignore"></a>
## UO.AddJournalIgnore

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-addjournalignore-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddJournalIgnore(object? str);
```

Fügt einen lokalen Textfilter für ClassicUO-Spielprotokolleinträge hinzu.

<a name="entry-api-uo-addjournalignore-parameter"></a>
### Parameter

- `str` – nicht leeres Textfragment zur Suche im Text des Journaleintrags.

<a name="entry-api-uo-addjournalignore-rückgabewert"></a>
### Rückgabewert

`void`. Der Befehl gibt die Anzahl der Übereinstimmungen nicht zurück.

<a name="entry-api-uo-addjournalignore-verhalten"></a>
### Verhalten

- Der Text ist an den Rändern abgeschnitten; Es wird keine Leerzeile hinzugefügt. Bei der Überprüfung eines Datensatzes erfolgt die Suche nach einem Teilstring ohne Berücksichtigung der Groß-/Kleinschreibung. Der übereinstimmende Eintrag wird lokal im Client-Protokoll ausgeblendet; Der Server empfängt den Filter nicht. `UO.ClearJournalIgnore()` löscht alle hinzugefügten Textfilter. Bereits angezeigte Einträge werden beim Löschen nicht wiederhergestellt.

<a name="entry-api-uo-addjournalignore-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-addjournalignore-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddJournalIgnore");
UO.AddJournalIgnore("You see");
```

<a name="entry-api-uo-addjournalignore-1-verstecke-neue-beiträge-die-diesen-satz-enthalten---direktes-drehbuch"></a>
#### 1. Verstecke neue Beiträge, die diesen Satz enthalten. - direktes Drehbuch

**Parameter und Ablauf:**

- Verstecke neue Beiträge, die diesen Satz enthalten.

```csharp
UO.AddJournalIgnore("You see");
```

<a name="entry-api-uo-addjournalignore-2-der-filter-sucht-nach-einer-teilzeichenfolge-bei-der-die-groß-kleinschreibung-nicht-beachtet-wird---skriptfunktion"></a>
#### 2. Der Filter sucht nach einer Teilzeichenfolge, bei der die Groß-/Kleinschreibung nicht beachtet wird. - Skriptfunktion

**Parameter und Ablauf:**

- Der Filter sucht nach einer Teilzeichenfolge, bei der die Groß-/Kleinschreibung nicht beachtet wird.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var phrase = "vendor";
    UO.AddJournalIgnore(phrase);
    return null;
}
```

<a name="entry-api-uo-addjournalignore-3-durch-mehrere-aufrufe-werden-unabhängige-textfilter-hinzugefügt---skriptklasse"></a>
#### 3. Durch mehrere Aufrufe werden unabhängige Textfilter hinzugefügt. - Skriptklasse

**Parameter und Ablauf:**

- Durch mehrere Aufrufe werden unabhängige Textfilter hinzugefügt.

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
        UO.AddJournalIgnore("You see");
        UO.AddJournalIgnore("vendor");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addjournalignore-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-addjournalignore-uoaddjournalignorestr--uoaddjournalignoreany"></a>
#### `UO.AddJournalIgnore(str)` — `UO.AddJournalIgnore(Any)`

**Parameter:** `str` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-00bbd67be8deef42).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddJournalIgnore`](DE-Runtime-Helpers-1#helper-18f04ebe48a83b58): `bridge.AddJournalIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addobject"></a>

[Українська](UO-Commands-01#entry-api-uo-addobject) · [Русский](RU-UO-Commands-01#entry-api-uo-addobject) · [English](EN-UO-Commands-01#entry-api-uo-addobject) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addobject) · [Français](FR-UO-Commands-01#entry-api-uo-addobject) · [Italiano](IT-UO-Commands-01#entry-api-uo-addobject) · [Español](ES-UO-Commands-01#entry-api-uo-addobject) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addobject) · [日本語](JA-UO-Commands-01#entry-api-uo-addobject) · [한국어](KO-UO-Commands-01#entry-api-uo-addobject)

<a name="entry-api-uo-addobject-uoaddobject"></a>
## UO.AddObject

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-addobject-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddObject(object? name);
void UO.AddObject(object? name, object? objectRawId);
```

Speichert ein benanntes serial-Objekt zur späteren Verwendung durch Skripte. Die Form mit zwei Argumenten gibt das Objekt sofort an; Ein Argument löst die Auswahl eines Objekts durch den Cursor aus.

<a name="entry-api-uo-addobject-parameter"></a>
### Parameter

- `name` ist ein nicht leerer Name, unter dem das Objekt zur Laufzeit verfügbar ist.
- `objectRawId` - serial oder ein bereits gespeicherter Objektname. Die Ein-Argument-Überladung akzeptiert diesen Parameter nicht, sondern fordert stattdessen die Auswahl eines Objekts an.

<a name="entry-api-uo-addobject-rückgabewert"></a>
### Rückgabewert

`void`. Überprüfen Sie die gespeicherte Bindung, indem Sie das Objekt anhand seines Namens lesen. Der Anruf gibt nicht serial zurück.

<a name="entry-api-uo-addobject-verhalten"></a>
### Verhalten

- Bei zwei Argumenten löst die Laufzeit `objectRawId` auf und speichert serial unter `name`. Mit einem Argument fordert der Client eine Objektauswahl an: Das Element oder mobile wird ausgewählt, nicht jedoch die Kartenzelle. Vor der Auswahl wird die vorherige Bindung mit demselben Namen gelöscht; Durch Abbrechen/Verlieren des Cursors wird dieser nicht wiederhergestellt.

<a name="entry-api-uo-addobject-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-addobject-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddObject");
UO.AddObject("target");
```

<a name="entry-api-uo-addobject-1-speichern-sie-serial-eines-bekannten-artikels-unter-einem-passenden-namen---direktes-drehbuch"></a>
#### 1. Speichern Sie serial eines bekannten Artikels unter einem passenden Namen. - direktes Drehbuch

**Parameter und Ablauf:**

- Speichern Sie serial eines bekannten Artikels unter einem passenden Namen.

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

<a name="entry-api-uo-addobject-2-fordern-sie-die-auswahl-eines-elements-an-oder-mobile-mit-dem-cursor-und-nennen-sie-es-ziel---skriptfunktion"></a>
#### 2. Fordern Sie die Auswahl eines Elements an oder mobile mit dem Cursor und nennen Sie es Ziel. - Skriptfunktion

**Parameter und Ablauf:**

- Fordern Sie die Auswahl eines Elements an oder mobile mit dem Cursor und nennen Sie es Ziel.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("target");
    return null;
}
```

<a name="entry-api-uo-addobject-3-durch-erneutes-speichern-des-namens-wird-die-bindung-durch-ein-neues-serial-ersetzt---skriptklasse"></a>
#### 3. Durch erneutes Speichern des Namens wird die Bindung durch ein neues serial ersetzt. - Skriptklasse

**Parameter und Ablauf:**

- Durch erneutes Speichern des Namens wird die Bindung durch ein neues serial ersetzt.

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addobject-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-addobject-uoaddobjectname--uoaddobjectstring"></a>
#### `UO.AddObject(name)` — `UO.AddObject(String)`

**Parameter:** `name` (String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](DE-Runtime-Helpers-8#helper-812cbe9bfc200785).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"What is {name}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddObject`](DE-Runtime-Helpers-B#helper-bae4387b6e5cc548): `bridge.AddObject(name)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void AddObject(string name)

        {

            SystemMessage($"What is {name}");

            bridge.AddObject(name);

        }
```

<a name="entry-api-uo-addobject-uoaddobjectname-objectrawid--uoaddobjectanyany"></a>
#### `UO.AddObject(name, objectRawId)` — `UO.AddObject(Any,Any)`

**Parameter:** `name` (Any), `objectRawId` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](DE-Runtime-Helpers-C#helper-c27bb2a862356f8d).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](DE-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(objectRawId, id => AddObject((string)name, id))`.
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](DE-Runtime-Helpers-9#helper-9d48ce1df5038f82): `AddObject((string)name, id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void AddObject(InjectionValue name, InjectionValue objectRawId) 

            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addrecall"></a>

[Українська](UO-Commands-01#entry-api-uo-addrecall) · [Русский](RU-UO-Commands-01#entry-api-uo-addrecall) · [English](EN-UO-Commands-01#entry-api-uo-addrecall) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addrecall) · [Français](FR-UO-Commands-01#entry-api-uo-addrecall) · [Italiano](IT-UO-Commands-01#entry-api-uo-addrecall) · [Español](ES-UO-Commands-01#entry-api-uo-addrecall) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addrecall) · [日本語](JA-UO-Commands-01#entry-api-uo-addrecall) · [한국어](KO-UO-Commands-01#entry-api-uo-addrecall)

<a name="entry-api-uo-addrecall-uoaddrecall"></a>
## UO.AddRecall

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-addrecall-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddRecall(object? bookSerial);
```

<a name="entry-api-uo-addrecall-parameter"></a>
### Parameter

- `bookSerial` ist ein Bezeichnerwert, den das kompatible Skript als Legacy-Listeneintrag speichert. Die Laufzeit serialisiert den übergebenen Wert in einen String.

<a name="entry-api-uo-addrecall-rückgabewert"></a>
### Rückgabewert

`void`. Der Anruf gibt kein Ergebnis zurück und bestätigt nicht das Vorhandensein des Buches.

<a name="entry-api-uo-addrecall-verhalten"></a>
### Verhalten

- Der Wert wird zur Liste `AddRecall` des aktuellen Laufzeitstatus hinzugefügt. In ClassicUO sendet diese Kompatibilitätsliste selbst keine Spielbefehle und verfügt nicht über einen dokumentierten öffentlichen Getter zum Lesen.

<a name="entry-api-uo-addrecall-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-addrecall-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddRecall");
UO.AddRecall("0x40012345");
```

<a name="entry-api-uo-addrecall-1-speichern-sie-den-wert-als-kompatibilitätsdaten-führen-sie-recall-nicht-aus---direktes-drehbuch"></a>
#### 1. Speichern Sie den Wert als Kompatibilitätsdaten, führen Sie Recall nicht aus. - direktes Drehbuch

**Parameter und Ablauf:**

- Speichern Sie den Wert als Kompatibilitätsdaten, führen Sie Recall nicht aus.

```csharp
UO.AddRecall("0x40012345");
```

<a name="entry-api-uo-addrecall-2-übergeben-sie-den-bezeichner-über-eine-string-variable---skriptfunktion"></a>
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

<a name="entry-api-uo-addrecall-3-jeder-aufruf-fügt-einen-separaten-eintrag-zu-addrecall-der-aktuellen-laufzeit-hinzu---skriptklasse"></a>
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
<a name="entry-api-uo-addrecall-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-addrecall-uoaddrecallbookserial--uoaddrecallany"></a>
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


<a name="entry-api-uo-addstep"></a>

<a name="entry-api-uo-addstep-uoaddstep"></a>
## UO.AddStep

[Українська](UO-Topic-movement#uo-addstep) · [Русский](RU-UO-Topic-movement#uo-addstep) · [English](EN-UO-Topic-movement#uo-addstep) · [Deutsch](DE-UO-Topic-movement#uo-addstep) · [Français](FR-UO-Topic-movement#uo-addstep) · [Italiano](IT-UO-Topic-movement#uo-addstep) · [Español](ES-UO-Topic-movement#uo-addstep) · [繁體中文](ZH-TW-UO-Topic-movement#uo-addstep) · [日本語](JA-UO-Topic-movement#uo-addstep) · [한국어](KO-UO-Topic-movement#uo-addstep)

<a name="entry-api-uo-addstep-uo-addstep-c-signaturen"></a>
<a name="entry-api-uo-addstep-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddStep(object? directions);
```

<a name="entry-api-uo-addstep-uo-addstep-parameter"></a>
<a name="entry-api-uo-addstep-parameter"></a>
### Parameter

- `directions` ist der Wert, den die Laufzeit in Text umwandelt und zur Kompatibilitätsliste `AddStep` hinzufügt. Die Richtung selbst ist nicht interpretierbar.

<a name="entry-api-uo-addstep-uo-addstep-rückgabewert"></a>
<a name="entry-api-uo-addstep-rückgabewert"></a>
### Rückgabewert

`void`. Der Aufruf gibt keinen Wert zurück und bestätigt den Umzug nicht.

<a name="entry-api-uo-addstep-uo-addstep-verhalten"></a>
<a name="entry-api-uo-addstep-verhalten"></a>
### Verhalten

- Jeder Aufruf fügt eine Zeichenfolgendarstellung des Arguments zur Liste `AddStep` des aktuellen Laufzeitstatus hinzu. Dieser Legacy-Eintrag sendet keinen Bewegungsbefehl und verfügt in der aktuellen Implementierung nicht über einen öffentlichen Getter.

<a name="entry-api-uo-addstep-uo-addstep-eigenständige-c-skripte"></a>
<a name="entry-api-uo-addstep-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-addstep-uo-addstep-einfaches-beispiel"></a>
<a name="entry-api-uo-addstep-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddStep");
UO.AddStep(2);
```

<a name="entry-api-uo-addstep-uo-addstep-1-schreiben-sie-den-wert-in-die-legacy-liste-der-charakter-bewegt-sich-nicht---direktes-drehbuch"></a>
<a name="entry-api-uo-addstep-1-schreiben-sie-den-wert-in-die-legacy-liste-der-charakter-bewegt-sich-nicht---direktes-drehbuch"></a>
#### 1. Schreiben Sie den Wert in die Legacy-Liste. Der Charakter bewegt sich nicht. - direktes Drehbuch

**Parameter und Ablauf:**

- Schreiben Sie den Wert in die Legacy-Liste. Der Charakter bewegt sich nicht.

```csharp
UO.AddStep(2);
```

<a name="entry-api-uo-addstep-uo-addstep-2-textwert-übergeben-er-wird-als-datensatz-gespeichert-und-nicht-als-richtung-ausgeführt---skriptfunktion"></a>
<a name="entry-api-uo-addstep-2-textwert-übergeben-er-wird-als-datensatz-gespeichert-und-nicht-als-richtung-ausgeführt---skriptfunktion"></a>
#### 2. Textwert übergeben: Er wird als Datensatz gespeichert und nicht als Richtung ausgeführt. - Skriptfunktion

**Parameter und Ablauf:**

- Textwert übergeben: Er wird als Datensatz gespeichert und nicht als Richtung ausgeführt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

<a name="entry-api-uo-addstep-uo-addstep-3-jeder-aufruf-fügt-einen-separaten-eintrag-zu-addstep-der-aktuellen-laufzeit-hinzu---skriptklasse"></a>
<a name="entry-api-uo-addstep-3-jeder-aufruf-fügt-einen-separaten-eintrag-zu-addstep-der-aktuellen-laufzeit-hinzu---skriptklasse"></a>
#### 3. Jeder Aufruf fügt einen separaten Eintrag zu AddStep der aktuellen Laufzeit hinzu. - Skriptklasse

**Parameter und Ablauf:**

- Jeder Aufruf fügt einen separaten Eintrag zu AddStep der aktuellen Laufzeit hinzu.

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
        UO.AddStep(1);
        UO.AddStep(2);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addstep-uo-addstep-implementierung-des-befehls"></a>
<a name="entry-api-uo-addstep-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-addstep-uo-addstep-uoaddstepdirections--uoaddstepany"></a>
<a name="entry-api-uo-addstep-uoaddstepdirections--uoaddstepany"></a>
#### `UO.AddStep(directions)` — `UO.AddStep(Any)`

**Parameter:** `directions` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-1#helper-17111d5c209122e5).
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

<a name="entry-api-uo-addstep-uo-alwaysrun"></a>


<a name="entry-api-uo-addtojournal"></a>

[Українська](UO-Commands-01#entry-api-uo-addtojournal) · [Русский](RU-UO-Commands-01#entry-api-uo-addtojournal) · [English](EN-UO-Commands-01#entry-api-uo-addtojournal) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtojournal) · [Français](FR-UO-Commands-01#entry-api-uo-addtojournal) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtojournal) · [Español](ES-UO-Commands-01#entry-api-uo-addtojournal) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtojournal) · [日本語](JA-UO-Commands-01#entry-api-uo-addtojournal) · [한국어](KO-UO-Commands-01#entry-api-uo-addtojournal)

<a name="entry-api-uo-addtojournal-uoaddtojournal"></a>
## UO.AddToJournal

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-addtojournal-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddToJournal(object? text);
```

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.

<a name="entry-api-uo-addtojournal-parameter"></a>
### Parameter

<a name="entry-api-uo-addtojournal-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="entry-api-uo-addtojournal-verhalten"></a>
### Verhalten

- Die Nachricht wird im unteren linken Bereich des Spielfensters und im lokalen Protokoll angezeigt. Eine Kopie ist im Ausgang IDE verfügbar. Aktivieren Sie im allgemeinen Protokoll des Managers den Skriptnachrichtenfilter: Der Eintrag ist ohne das Spielfenster verfügbar. Der Nachrichtenfilter des Serversystems wählt solche Datensätze nicht aus. Das Netzwerk-Sprachpaket wird nicht gesendet. Für die Inschrift über dem Kopf steht UO.CharPrint.
- `UO.Print` fügt einen neuen Eintrag zum Spielnachrichtenprotokoll hinzu: Lesen oder speichern Sie zuerst die gewünschte Suchzeichenfolge/das gewünschte Suchergebnis und zeichnen Sie dann die Diagnosemeldung auf. Zeichnen Sie in einer schnellen Schleife Nachrichten auf, wenn Änderungen auftreten, und nicht bei jeder Iteration.
- Die Farbe der Systemmeldungen dieser Skriptlaufzeit wird verwendet: zunächst 0x0440, geändert UO.ConColor. Dies ist ein lokaler Eintrag; Der Befehlsname bedeutet nicht, dass er an den Server gesendet wird.
- [UO.Print](DE-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](DE-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](DE-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](DE-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-addtojournal-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-addtojournal-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddToJournal");
UO.AddToJournal("Script started");
```

<a name="entry-api-uo-addtojournal-1-kurzbericht--direktes-drehbuch"></a>
#### 1. Kurzbericht – direktes Drehbuch

**Parameter und Ablauf:**

- verarbeitet=12 — Demo-Anzahl der bereits verarbeiteten Elemente. Convert.ToString wandelt es in einen String um. In diesem Beispiel wird nur eine Zahl gemeldet. Die Objekte selbst werden nicht übertragen.

```csharp
var processed = 12;
UO.AddToJournal("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-addtojournal-2-überlastungswarnung--skriptfunktion"></a>
#### 2. Überlastungswarnung – Skriptfunktion

**Parameter und Ablauf:**

- Das Gewicht und das Maximum des Zeichens werden gelesen. Ein Null-/unbekanntes Maximum gilt nicht als Überlastung. Wenn Gewicht >= Maximum, wird eine Zeile gedruckt und Main endet; Gegenstände werden nicht weggeworfen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.AddToJournal("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtojournal-3-nur-gewichtungsänderungen-melden--skriptklasse"></a>
#### 3. Nur Gewichtungsänderungen melden – Skriptklasse

**Parameter und Ablauf:**

- Main merkt sich das Gewicht, wartet 1000 Millisekunden und ruft das vollständig deklarierte ReportWeight auf. Der Assistent druckt nur, wenn sich das Gewicht geändert hat, und gibt das neue Gewicht für die nächste Überprüfung zurück. Es erzeugt selbst keine Endlosschleife.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.AddToJournal("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtojournal-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-addtojournal-uoaddtojournaltext--uoaddtojournalany"></a>
#### `UO.AddToJournal(text)` — `UO.AddToJournal(Any)`

**Parameter:** `text` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-6#helper-6a597fd08c5390b6).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addtosystemjournal"></a>

[Українська](UO-Commands-01#entry-api-uo-addtosystemjournal) · [Русский](RU-UO-Commands-01#entry-api-uo-addtosystemjournal) · [English](EN-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Français](FR-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Español](ES-UO-Commands-01#entry-api-uo-addtosystemjournal) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtosystemjournal) · [日本語](JA-UO-Commands-01#entry-api-uo-addtosystemjournal) · [한국어](KO-UO-Commands-01#entry-api-uo-addtosystemjournal)

<a name="entry-api-uo-addtosystemjournal-uoaddtosystemjournal"></a>
## UO.AddToSystemJournal

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-addtosystemjournal-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddToSystemJournal(object? text);
```

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.

<a name="entry-api-uo-addtosystemjournal-parameter"></a>
### Parameter

<a name="entry-api-uo-addtosystemjournal-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="entry-api-uo-addtosystemjournal-verhalten"></a>
### Verhalten

- Die Nachricht wird im unteren linken Bereich des Spielfensters und im lokalen Protokoll angezeigt. Eine Kopie ist im Ausgang IDE verfügbar. Aktivieren Sie im allgemeinen Protokoll des Managers den Skriptnachrichtenfilter: Der Eintrag ist ohne das Spielfenster verfügbar. Der Nachrichtenfilter des Serversystems wählt solche Datensätze nicht aus. Das Netzwerk-Sprachpaket wird nicht gesendet. Für die Inschrift über dem Kopf steht UO.CharPrint.
- `UO.Print` fügt einen neuen Eintrag zum Spielnachrichtenprotokoll hinzu: Lesen oder speichern Sie zuerst die gewünschte Suchzeichenfolge/das gewünschte Suchergebnis und zeichnen Sie dann die Diagnosemeldung auf. Zeichnen Sie in einer schnellen Schleife Nachrichten auf, wenn Änderungen auftreten, und nicht bei jeder Iteration.
- Die Farbe der Systemmeldungen dieser Skriptlaufzeit wird verwendet: zunächst 0x0440, geändert UO.ConColor. Dies ist ein lokaler Eintrag; Der Befehlsname bedeutet nicht, dass er an den Server gesendet wird.
- [UO.Print](DE-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](DE-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](DE-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](DE-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-addtosystemjournal-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-addtosystemjournal-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddToSystemJournal");
UO.AddToSystemJournal("Script started");
```

<a name="entry-api-uo-addtosystemjournal-1-kurzbericht--direktes-drehbuch"></a>
#### 1. Kurzbericht – direktes Drehbuch

**Parameter und Ablauf:**

- verarbeitet=12 — Demo-Anzahl der bereits verarbeiteten Elemente. Convert.ToString wandelt es in einen String um. In diesem Beispiel wird nur eine Zahl gemeldet. Die Objekte selbst werden nicht übertragen.

```csharp
var processed = 12;
UO.AddToSystemJournal("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-addtosystemjournal-2-überlastungswarnung--skriptfunktion"></a>
#### 2. Überlastungswarnung – Skriptfunktion

**Parameter und Ablauf:**

- Das Gewicht und das Maximum des Zeichens werden gelesen. Ein Null-/unbekanntes Maximum gilt nicht als Überlastung. Wenn Gewicht >= Maximum, wird eine Zeile gedruckt und Main endet; Gegenstände werden nicht weggeworfen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.AddToSystemJournal("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtosystemjournal-3-nur-gewichtungsänderungen-melden--skriptklasse"></a>
#### 3. Nur Gewichtungsänderungen melden – Skriptklasse

**Parameter und Ablauf:**

- Main merkt sich das Gewicht, wartet 1000 Millisekunden und ruft das vollständig deklarierte ReportWeight auf. Der Assistent druckt nur, wenn sich das Gewicht geändert hat, und gibt das neue Gewicht für die nächste Überprüfung zurück. Es erzeugt selbst keine Endlosschleife.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.AddToSystemJournal("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtosystemjournal-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-addtosystemjournal-uoaddtosystemjournaltext--uoaddtosystemjournalany"></a>
#### `UO.AddToSystemJournal(text)` — `UO.AddToSystemJournal(Any)`

**Parameter:** `text` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-ebbffb998462ea08).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addtosystemjournalex"></a>

[Українська](UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Русский](RU-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [English](EN-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Français](FR-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Español](ES-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [日本語](JA-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [한국어](KO-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-addtosystemjournalex-uoaddtosystemjournalex"></a>
## UO.AddToSystemJournalEx

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-addtosystemjournalex-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddToSystemJournalEx(object? text, object? textColor, object? bgColor, object? fontSize, object? fontName);
```

Gibt eine lokale Zeile an das Spielfenster und Protokoll mit einer ungefähren Anzeige des angegebenen Designs aus. Nützlich für unterscheidbare Skriptdiagnosemeldungen.

<a name="entry-api-uo-addtosystemjournalex-parameter"></a>
### Parameter

- `textColor` – Textfarbe im 0xRRGGBB-Format, nicht UO hue. Der Alphakanal wird nicht verwendet. Beispiel 0xFF8800 – orange; Die Engine wählt die nächstgelegene Farbe aus der UO-Palette aus.
- `bgColor` – Negative Zahl – Standardhintergrund; nicht negativ – RGB 0xRRGGBB. Der angeforderte Hintergrund wird in die Ausgabe von IDE geschrieben, aber im Spielfenster wird kein separates farbiges Rechteck hinter der Linie gezeichnet.
- `fontSize` – Angeforderte Größe in Punkten: Der Wert <= 0 wird durch 10 ersetzt, dann wird der Bereich 4..72 angewendet. Die Nummer der Spielschriftart wird ganzzahlig berechnet als (Größe + 1) / 3; Es gibt keine genaue Desktop-Größe im Spielfenster.
- `fontName` – Name der Schriftart zum Schreiben von Designinformationen in die Ausgabe IDE. Leerzeichen an den Rändern werden entfernt; leerer Wert bedeutet Consolas. Dieser Befehl lädt keine beliebige Windows-Schriftart in das Spielfenster.

<a name="entry-api-uo-addtosystemjournalex-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="entry-api-uo-addtosystemjournalex-verhalten"></a>
### Verhalten

- Alle fünf Argumente sind erforderlich: Text, TextColor, BGColor, FontSize, FontName. Der Text ist lokal sichtbar; in IDE wird zusätzlich das gewünschte Design gespeichert. Die Hintergrundfarbe und der Schriftname sind Designhinweise und es kann nicht garantiert werden, dass sie exakt reproduziert werden. ConColor ändert nichts an dem explizit übergebenen RGB.
- Die Nachricht wird im unteren linken Bereich des Spielfensters und im lokalen Protokoll angezeigt. Eine Kopie ist im Ausgang IDE verfügbar. Aktivieren Sie im allgemeinen Protokoll des Managers den Skriptnachrichtenfilter: Der Eintrag ist ohne das Spielfenster verfügbar. Der Nachrichtenfilter des Serversystems wählt solche Datensätze nicht aus. Das Netzwerk-Sprachpaket wird nicht gesendet. Für die Inschrift über dem Kopf steht UO.CharPrint.
- [UO.Print](DE-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](DE-UO-Commands-03#entry-api-uo-charprint) · [UO.ClientPrintEx](DE-UO-Commands-04#entry-api-uo-clientprintex) · [UO.AddToSystemJournalEx](DE-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-addtosystemjournalex-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-addtosystemjournalex-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddToSystemJournalEx");
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

<a name="entry-api-uo-addtosystemjournalex-1-uoaddtosystemjournalex--1--direktes-skript"></a>
#### 1. UO.AddToSystemJournalEx – 1 – direktes Skript

**Parameter und Ablauf:**

- Orangefarbene Nachricht, Standardhintergrund – 1, Größe 12: Dies ergibt die Schriftart des Spiels 4. Consolas wird in IDE-Informationen gespeichert. Die Farbe kann aufgrund der Spielpalette vom genauen RGB abweichen.

```csharp
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

<a name="entry-api-uo-addtosystemjournalex-2-uoaddtosystemjournalex--2--skriptfunktion"></a>
#### 2. UO.AddToSystemJournalEx — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Ein positiver BGColor-Wert von 0x112233 speichert die Hintergrundanforderung in IDE. Für FontSize=0 wird 10 verwendet, leeres FontName wird zu Consolas. Im Spielfenster wird der Hintergrund entsprechend diesem Parameter nicht übermalt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "");
    return null;
}
```

<a name="entry-api-uo-addtosystemjournalex-3-uoaddtosystemjournalex--3--szenarioklasse"></a>
#### 3. UO.AddToSystemJournalEx – 3 – Szenarioklasse

**Parameter und Ablauf:**

- ReportCount ist eine vollständig deklarierte Prozedur. Es werden nur Mengenänderungen gemeldet, wobei grün RGB für Erhöhung und Rot für Verringerung ausgewählt wird. Gibt eine neue Menge für den nächsten Vergleich zurück; Das Ergebnis gehört zu ReportCount, nicht zu AddToSystemJournalEx.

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
        var previous = 10;
        previous = ReportCount(previous, 12);
        return null;
    }

    dynamic ReportCount(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            var textColor = 0xCC3333;
            if (Truth(current > previous))
            {
                textColor = 0x33AA66;
            }

            UO.AddToSystemJournalEx("Count: " + Convert.ToString(current), textColor, -1, 10, "Consolas");
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtosystemjournalex-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-addtosystemjournalex-uoaddtosystemjournalextext-textcolor-bgcolor-fontsize-fontname--uoaddtosystemjournalexanyanyanyanyany"></a>
#### `UO.AddToSystemJournalEx(text, textColor, bgColor, fontSize, fontName)` — `UO.AddToSystemJournalEx(Any,Any,Any,Any,Any)`

**Parameter:** `text` (Any), `textColor` (Any), `bgColor` (Any), `fontSize` (Any), `fontName` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-cefdce47724a7b30).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintFormattedJournal`](DE-Runtime-Helpers-8#helper-8981d83be496a9f8): `bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addtosystemjournalex":

                    bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addtype"></a>

[Українська](UO-Commands-01#entry-api-uo-addtype) · [Русский](RU-UO-Commands-01#entry-api-uo-addtype) · [English](EN-UO-Commands-01#entry-api-uo-addtype) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtype) · [Français](FR-UO-Commands-01#entry-api-uo-addtype) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtype) · [Español](ES-UO-Commands-01#entry-api-uo-addtype) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtype) · [日本語](JA-UO-Commands-01#entry-api-uo-addtype) · [한국어](KO-UO-Commands-01#entry-api-uo-addtype)

<a name="entry-api-uo-addtype-uoaddtype"></a>
## UO.AddType

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-addtype-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AddType(object? name);
void UO.AddType(object? name, object? @type);
```

Speichert einen Anzeigenamen für den Element- oder Körpergrafiktyp mobile. Beispielsweise können Sie nach UO.AddType("bandage", 0x0E21) über den Namen „Bandage“ nach Bandagen suchen oder diese verwenden, ohne die Ziffer type in jeder Zeile zu wiederholen. Dabei wird ein Name → grafische Zuordnung eingerichtet, kein Element erstellt oder ein bestimmtes ID gespeichert.

<a name="entry-api-uo-addtype-parameter"></a>
### Parameter

- `name` – Erforderliche Zeichenfolge in Anführungszeichen – Ihr Typname. Randabstände werden entfernt, Groß- und Kleinschreibung spielt keine Rolle: „Bandage“ und „bandage“ sind ein Eintrag. Leere Zeichenfolge, numerischer Name, beliebiges Wort, Symbol | und Steuerzeichen sind verboten. Dies ist der Parameterwert, keine neue Variable oder kein UO-Befehl: Nachfolgende Aufrufe erfordern ebenfalls Anführungszeichen.
- `type` – Optional int 0..65535: Grafik/type, wie 0x0E21 oder 3617. Eine Zeichenfolge mit einer Dezimal-/Hexadezimalzahl oder dem Namen eines bereits gespeicherten Typs ist akzeptabel. Letzterer kopiert seine aktuelle Nummer, stellt keine Verbindung zwischen Namen her. ID der Form 0x40001001, negative Zahlen, Brüche und unbekannte Namen werden nicht akzeptiert. Wenn kein Argument vorhanden ist, erscheint ein Auswahlcursor: Klicken Sie auf das geladene Element, auch innerhalb des Containers, oder mobile. Die Grafik des ausgewählten Objekts wird gespeichert; Bodenbelag und statische Fliesen sind nicht geeignet.

<a name="entry-api-uo-addtype-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Schreiben Sie in eine separate Zeile, ohne var Ergebnis = und ohne Vergleich mit true/1. Der Befehl gibt nicht das ausgewählte type, serial oder Erfolgsflag zurück. Beim Abbrechen mit der Maus bleibt die alte Eingabe erhalten; wenn vorher kein Name vorhanden war, bleibt er undefiniert. Die nächste Skriptzeile wird nach einem normalen Abbruch ausgeführt. Lösen Sie die Aktion also nicht automatisch aus, vorausgesetzt, der Benutzer hat definitiv ein neues Element ausgewählt.

<a name="entry-api-uo-addtype-verhalten"></a>
### Verhalten

- Die Form AddType(Name, type) speichert die Nummer sofort, ohne Cursor und ohne Netzwerkaktion. Eine Wiederholung mit demselben Namen ersetzt ihren Typ. Ein fehlerhafter Wert zerstört den vorherigen Eintrag nicht. Das Formular AddType(Name) wartet auf Auswahl; Esc, das Ersetzen des Cursors durch eine andere Aktion oder ein ungeeignetes Ziel lässt den Eintrag unverändert. Durch das erzwungene Anhalten des Skripts wird die Wartezeit unterbrochen und nur der dazugehörige Cursor freigegeben.
- Typnamen werden von AddObject getrennt gehalten: Das gleiche Wort könnte type in FindType und serial in UseObject darstellen. AddType("supply", 0x0E21) allein macht UseObject("supply") nicht gültig. Verwenden Sie für einen bestimmten Artikel AddObject/GetSerial; für eine Artikelfamilie - AddType und Parameter type.
- Namen werden in den Parametern type FindType (alle Formen), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, aufgelöst. CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround und WaitTargetObjectType. In Masken der Typen GetMobiles/FindAnyType/WaitTarget können Sie Namen über | kombinieren oder Array; Die Regeln der Bekanntheit bleiben getrennt. Die Wörter menschlich/nah und andere FindMobile-Filter werden nicht überschrieben.
- Es wird nur die Grafik gespeichert, keine Farbe, Menge, Behälter, Artikelname, Ebene oder Eigenschaften. Zwei Artikel desselben Typs mit unterschiedlichen Farben erfordern bei der Suche eine separate Farbe. Der Eintrag bestätigt nicht, dass das Element derzeit vorhanden ist, verfügbar ist oder dass der Server die Aktion zulässt.

<a name="entry-api-uo-addtype-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-addtype-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AddType");
UO.AddType("my_tool");
```

<a name="entry-api-uo-addtype-1-einen-gefundenen-goldstapel-hochheben--direktes-skript"></a>
#### 1. Einen gefundenen Goldstapel hochheben – direktes Skript

**Parameter und Ablauf:**

- gold_stack – Name; 0x0EED – Grafisches Gold. FindType: -1 – jede Farbe, ground – Erde, 2 – Suchradius. Es wird der String serial oder ein leerer String zurückgegeben.
- MoveItem erhält das gefundene serial, 0 für den gesamten Stapel und backpack als Ziel. Dies ist ein Stapel, nicht alle Stapel im Umkreis. Die Verfügbarkeit der Übertragung und das tatsächliche Ergebnis hängen vom Server ab; Die Typdefinition selbst trägt nichts.

```csharp
UO.AddType("gold_stack", 0x0EED);
var item = UO.FindType("gold_stack", -1, "ground", 2);
if (Truth(item == ""))
{
    UO.Print("No loaded gold stack within 2 tiles");
    return null;
}
var moved = UO.MoveItem(item, 0, "backpack");
if (Truth(moved == 0))
{
    UO.Print("Move request failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtype-2-verwenden-sie-einen-verband-nur-wenn-die-gesundheit-niedrig-ist--skriptfunktion"></a>
#### 2. Verwenden Sie einen Verband nur, wenn die Gesundheit niedrig ist – Skriptfunktion

**Parameter und Ablauf:**

- Die Zeichenfolgennummer 0x0E21 wird als int Grafik gespeichert. Life/MaxHP vergleiche HP Zeichen. FindType sucht rekursiv nach einer beliebigen Farbe im Rucksack; -1 in der Ferne verwendet das Standardsuchverhalten.
- self ist der Anwendungszweck, Verband nach FindType ist eine Variable mit serial. Die Warteschlange des Ziels wird vorbereitet, bevor der Gegenstand verwendet wird. Das Skript sendet die Verwendung und behauptet nicht, dass die Behandlung bereits abgeschlossen ist; Der Behandlungstimer/die Regeln hängen vom Server ab.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddType("bandage", "0x0E21");
    if (Truth(UO.Life() >= UO.MaxHP()))
    {
        return null;
    }

    var bandage = UO.FindType("bandage", -1, "backpack", -1, true);
    if (Truth(bandage == ""))
    {
        UO.Print("No loaded bandages in backpack");
        return null;
    }

    UO.WaitTargetObject("self");
    UO.UseObject(bandage);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtype-3-weisen-sie-ihr-werkzeug-der-maus-zu-und-wenden-sie-es-als-separate-prozedur-an--skriptklasse"></a>
#### 3. Weisen Sie Ihr Werkzeug der Maus zu und wenden Sie es als separate Prozedur an – Skriptklasse

**Parameter und Ablauf:**

- Main enthält nur den Namen, daher wird der Cursor geöffnet. Der Werkzeugtyp wird gespeichert, nicht sein ID und nicht seine Farbe. UseSavedTool ist eine normale eigenständige Prozedur C#, kein integrierter Befehl.
- UseType sucht im Rucksack nach einer Instanz eines gespeicherten Typs einer beliebigen Farbe und verwendet sie; gibt int serial oder 0 zurück, wenn es fehlt. Wenn der Name nie definiert wurde, handelt es sich um einen Argumentfehler und nicht um das Ergebnis von 0. Nach der Aufhebung der Zuweisung ruft Main UseSavedTool nicht auf.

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
        UO.AddType("my_tool");
        return null;
    }

    void UseSavedTool()
    {
        var used = UO.UseType("my_tool", -1, "backpack");
        if (Truth(used == 0))
        {
            UO.Print("No matching loaded tool in backpack");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtype-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-addtype-uoaddtypename--uoaddtypeany"></a>
#### `UO.AddType(name)` — `UO.AddType(Any)`

**Parameter:** `name` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-8#helper-8cca1ac7e21731cf).
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](DE-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<a name="entry-api-uo-addtype-uoaddtypename-type--uoaddtypeanyany"></a>
#### `UO.AddType(name, type)` — `UO.AddType(Any,Any)`

**Parameter:** `name` (Any), `type` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-8#helper-8cca1ac7e21731cf).
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](DE-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-adduserstatic"></a>

[Українська](UO-Commands-01#entry-api-uo-adduserstatic) · [Русский](RU-UO-Commands-01#entry-api-uo-adduserstatic) · [English](EN-UO-Commands-01#entry-api-uo-adduserstatic) · [Deutsch](DE-UO-Commands-01#entry-api-uo-adduserstatic) · [Français](FR-UO-Commands-01#entry-api-uo-adduserstatic) · [Italiano](IT-UO-Commands-01#entry-api-uo-adduserstatic) · [Español](ES-UO-Commands-01#entry-api-uo-adduserstatic) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-adduserstatic) · [日本語](JA-UO-Commands-01#entry-api-uo-adduserstatic) · [한국어](KO-UO-Commands-01#entry-api-uo-adduserstatic)

<a name="entry-api-uo-adduserstatic-uoadduserstatic"></a>
## UO.AddUserStatic

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-adduserstatic-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.AddUserStatic(object? staticItem, object? worldNum);
int UO.AddUserStatic(object? graphic, object? x, object? y, object? z, object? hue, object? map);
```

Fügt einen benutzerdefinierten statischen Eintrag zum lokalen Skriptstatus hinzu. Numerisch graphic wird für die lokale Hindernisprüfung durch den Pathfinder verwendet; Das Objekt wird nicht auf dem Server erstellt. Ein Aufruf mit zwei Argumenten und nicht nummeriertem Text behält alte Werte bei und fügt dem Pathfinder keine statische Aufladung hinzu.

<a name="entry-api-uo-adduserstatic-parameter"></a>
### Parameter

- `staticItem` – numerischer graphic oder alter Textwert.
- `worldNum` – Index der Karte für die Aufzeichnung oder lokale Statik.
- `graphic` - ID Statik von `0` bis `65535`.
- `z` – Höhe. Beim Hinzufügen zum Pathfinder ist der Wert auf den mit byte gekennzeichneten Bereich begrenzt.
- `hue` - hue; wenn hinzugefügt, begrenzt auf den Bereich von `0` bis `65535`.
- `map` – Kartenindex; Für die Managerverarbeitung ist der Bereich auf `0`–`255` begrenzt.
- `x` – Benutzerdefinierte Statistiken für World X; int. Der Manager akzeptiert Koordinaten innerhalb der aktuell geladenen Karte.
- `y` – Benutzerdefinierte Statistiken für World Y; int. Der Manager akzeptiert Koordinaten innerhalb der aktuell geladenen Karte.

<a name="entry-api-uo-adduserstatic-rückgabewert"></a>
### Rückgabewert

Positives ID des erstellten Eintrags. Für die Sechs-Parameter-Form führen negative `graphic`, `x`, `y` oder `map` sowie `graphic` über `65535` zu `-1`. ID kann an `UO.UserStaticExists`, `UO.RemoveUserStatic` übergeben oder zum Überprüfen/Löschen eines Legacy-Datensatzes verwendet werden. Das zurückgegebene ID allein bestätigt nicht, dass die statische Aufladung sichtbar ist oder auf dem Server angewendet wird.

<a name="entry-api-uo-adduserstatic-verhalten"></a>
### Verhalten

- - `UO.AddUserStatic('tree', 0)` – da `tree` keine Zahl ist, speichert ein Paar Originalwerte als Legacy-Datensatz im Laufzeitstatus; Pathfinder verwendet es nicht.
- Ein Zwei-Parameter-Aufruf mit dem numerischen graphic fügt die Statik dieses graphic zu den aktuellen Koordinaten des Zeichens hinzu, wobei `z` und hue des Zeichens `0` sind.
- Der Sechs-Parameter-Aufruf fügt eine Statik mit dem angegebenen graphic, den Koordinaten, der Höhe, hue und der Karte hinzu. Pathfinding berücksichtigt dies nur auf der aktiven Karte und gemäß den graphic-Flags in den Client-Kacheldaten.

Diese Einträge sind lokal für den Skript-Client: Sie erstellen kein Spielobjekt, stellen keine Netzwerkanfrage und ändern keine Shard-Daten.

<a name="entry-api-uo-adduserstatic-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-adduserstatic-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-adduserstatic-1-speichern-sie-das-paar-als-legacy-daten-text-staticitem-stellt-kein-hindernis-für-den-pfadfinder-dar---direktes-drehbuch"></a>
#### 1. Speichern Sie das Paar als Legacy-Daten. Text StaticItem stellt kein Hindernis für den Pfadfinder dar. - direktes Drehbuch

**Parameter und Ablauf:**

- Speichern Sie das Paar als Legacy-Daten. Text StaticItem stellt kein Hindernis für den Pfadfinder dar.

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

<a name="entry-api-uo-adduserstatic-2-der-numerische-wert-graphic-wird-zur-position-des-zeichens-auf-der-aktuellen-karte-hinzugefügt---skriptfunktion"></a>
#### 2. Der numerische Wert graphic wird zur Position des Zeichens auf der aktuellen Karte hinzugefügt. - Skriptfunktion

**Parameter und Ablauf:**

- Der numerische Wert graphic wird zur Position des Zeichens auf der aktuellen Karte hinzugefügt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

<a name="entry-api-uo-adduserstatic-3-fügen-sie-der-angegebenen-position-und-der-angegebenen-karte-explizit-lokales-statisches-graphic-hinzu---skriptklasse"></a>
#### 3. Fügen Sie der angegebenen Position und der angegebenen Karte explizit lokales statisches graphic hinzu. - Skriptklasse

**Parameter und Ablauf:**

- Fügen Sie der angegebenen Position und der angegebenen Karte explizit lokales statisches graphic hinzu.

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-adduserstatic-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-adduserstatic-uoadduserstaticstaticitem-worldnum--uoadduserstaticanyany"></a>
#### `UO.AddUserStatic(staticItem, worldNum)` — `UO.AddUserStatic(Any,Any)`

**Parameter:** `staticItem` (Any), `worldNum` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-fe538a1750e9b41d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1, bridge.WorldNumber)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](DE-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(arguments[0].String, out graphic)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](DE-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), 0, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](DE-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](DE-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](DE-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](DE-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "adduserstatic":

                {

                    int map = Arg(1, bridge.WorldNumber);

                    if (arguments[0].Kind != InjectionValueKind.Array)

                    {

                        int graphic = 0;

                        if (arguments[0].Kind == InjectionValueKind.String &&

                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))

                        {

                            int legacyId = state.NextUserStaticId++;

                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);

                            return new InjectionValue(legacyId);

                        }

                        graphic = arguments[0].Kind == InjectionValueKind.String

                            ? graphic

                            : NumberConversions.ToInt(arguments[0]);

                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),

                            bridge.GetZ(bridge.Self), 0, map));

                    }

                    if (arguments[0].Array.Length < 4)

                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");

                    InjectionValue[] item = arguments[0].Array;

                    return new InjectionValue(AddUserStatic(

                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),

                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));

                }
```

<a name="entry-api-uo-adduserstatic-uoadduserstaticgraphic-x-y-z-hue-map--uoadduserstaticanyanyanyanyanyany"></a>
#### `UO.AddUserStatic(graphic, x, y, z, hue, map)` — `UO.AddUserStatic(Any,Any,Any,Any,Any,Any)`

**Parameter:** `graphic` (Any), `x` (Any), `y` (Any), `z` (Any), `hue` (Any), `map` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [AddUserStatic]`](DE-Runtime-Helpers-4#helper-4dcc541a5551130a).
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](DE-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic( NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(AddUserStatic(

                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),

                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-alarm"></a>

[Українська](UO-Commands-01#entry-api-uo-alarm) · [Русский](RU-UO-Commands-01#entry-api-uo-alarm) · [English](EN-UO-Commands-01#entry-api-uo-alarm) · [Deutsch](DE-UO-Commands-01#entry-api-uo-alarm) · [Français](FR-UO-Commands-01#entry-api-uo-alarm) · [Italiano](IT-UO-Commands-01#entry-api-uo-alarm) · [Español](ES-UO-Commands-01#entry-api-uo-alarm) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-alarm) · [日本語](JA-UO-Commands-01#entry-api-uo-alarm) · [한국어](KO-UO-Commands-01#entry-api-uo-alarm)

<a name="entry-api-uo-alarm-uoalarm"></a>
## UO.Alarm

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-alarm-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Alarm();
```

Gibt das Wort Alarm im lokalen ClassicUO-Syslog aus. Wird als Hinweis zum Eintreten einer Bedingung im Skript verwendet.

<a name="entry-api-uo-alarm-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-alarm-rückgabewert"></a>
### Rückgabewert

void – kein Wert. In einer separaten Zeile ausführen. Dies ist kein bool oder eine Bestätigung, dass der Benutzer die Nachricht gesehen hat.

<a name="entry-api-uo-alarm-verhalten"></a>
### Verhalten

- Es wird nur die Form UO.Alarm() ohne Parameter registriert. Für Ihren eigenen Text verwenden Sie UO.Print(text).
- Der Befehl spielt keinen Ton ab, blinkt kein Symbol und aktiviert kein Fenster. Die Nachricht bleibt lokal: Sie wird nicht an den Spielchat gesendet.

<a name="entry-api-uo-alarm-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-alarm-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Alarm");
UO.Alarm();
```

<a name="entry-api-uo-alarm-1-markieren-sie-das-tagebuch--direktes-drehbuch"></a>
#### 1. Markieren Sie das Tagebuch – direktes Drehbuch

**Parameter und Ablauf:**

- Es gibt keine Parameter; Das Wort Alarm erscheint im Systemprotokoll.

```csharp
UO.Alarm();
```

<a name="entry-api-uo-alarm-2-warnen-wenn-die-gesundheit-niedrig-ist--skriptfunktion"></a>
#### 2. Warnen, wenn die Gesundheit niedrig ist – Skriptfunktion

**Parameter und Ablauf:**

- Alarm hat keine Textoption. Life gibt die Zahl HP zurück; Print fügt eine klare Beschreibung des Grundes hinzu.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-alarm-3-suchergebnis-markieren--skriptklasse"></a>
#### 3. Suchergebnis markieren – Skriptklasse

**Parameter und Ablauf:**

- 0x0EED – Goldtyp, -1 – jede Farbe, backpack – Rucksack. Alarm wird nur aufgerufen, wenn serial gefunden wird; Setzen Sie einen solchen Anruf nicht ohne Verzögerung in eine Schleife.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-alarm-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-alarm-uoalarm--uoalarm"></a>
#### `UO.Alarm()` — `UO.Alarm()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-e93ee3951357252b).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "alarm":

                    SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm"); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-alive"></a>

[Українська](UO-Commands-01#entry-api-uo-alive) · [Русский](RU-UO-Commands-01#entry-api-uo-alive) · [English](EN-UO-Commands-01#entry-api-uo-alive) · [Deutsch](DE-UO-Commands-01#entry-api-uo-alive) · [Français](FR-UO-Commands-01#entry-api-uo-alive) · [Italiano](IT-UO-Commands-01#entry-api-uo-alive) · [Español](ES-UO-Commands-01#entry-api-uo-alive) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-alive) · [日本語](JA-UO-Commands-01#entry-api-uo-alive) · [한국어](KO-UO-Commands-01#entry-api-uo-alive)

<a name="entry-api-uo-alive-uoalive"></a>
## UO.Alive

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-alive-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Alive();
int UO.Alive(object? value);
```

Überprüft das Vorhandensein eines Objekts ohne Todeszeichen.

<a name="entry-api-uo-alive-parameter"></a>
### Parameter

- `value` – Optionales Objekt in den gezeigten Formen: serial nach Nummer/Hex-Zeichenfolge, self, lasttarget oder registrierter Name AddObject. Das ist nicht type. Lesen Sie ohne Argument self. Unbekannter Text führt in manchen Formularen zu einem Konvertierungsfehler; Überprüfen Sie den Namen, bevor Sie anrufen.

<a name="entry-api-uo-alive-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Prüfergebnis != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig. 1 – positiv serial existiert und ist nicht als tot markiert. Der berühmte Artikel gibt auch 1: Dies ist nicht der mobile-Filter. Ein totes/fehlendes Objekt gibt 0.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-alive-verhalten"></a>
### Verhalten

- Liest das lokale Modell: öffnet das Ziel nicht, fordert keinen Status an, ändert das Flag nicht und sendet das Paket nicht. Ein zerstörtes Objekt gilt bereits als fehlend, bevor der Eintrag aus dem Wörterbuch gelöscht wird.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.

<a name="entry-api-uo-alive-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-alive-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Alive();
UO.Print("Alive: " + Convert.ToString(result));
```

<a name="entry-api-uo-alive-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv speichert das Ergebnis einmal; true und false definieren zwei Zweige. Print zeigt nur eine Beispielnachricht an.

```csharp
var active = UO.Alive();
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

<a name="entry-api-uo-alive-2-ausgewähltes-objekt-und-volle-funktion-readstate--skriptfunktion"></a>
#### 2. Ausgewähltes Objekt und volle Funktion ReadState – Skriptfunktion

**Parameter und Ablauf:**

- lasttarget – zuvor ausgewähltes Objekt. Exists prüft, ob es vorhanden ist. obj ist der einzige Parameter ReadState; Die Funktion gibt das Ergebnis des Befehls ohne Änderung zurück. Seine Definition ist im kopierten Code enthalten.

```csharp
return  RunScenario();
 object? RunScenario()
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
    return UO.Alive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-alive-3-beachten-sie-eine-änderung-in-einer-halben-sekunde--skriptklasse"></a>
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
        var before = UO.Alive();
        await Delay(500);
        var after = UO.Alive();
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-alive-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-alive-uoalive--uoalive"></a>
#### `UO.Alive()` — `UO.Alive()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Alive]`](DE-Runtime-Helpers-A#helper-a8acc412a4772961).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-7#helper-792afe6d25ddc95a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](DE-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](DE-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](DE-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-alive-uoalivevalue--uoaliveany"></a>
#### `UO.Alive(value)` — `UO.Alive(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Alive]`](DE-Runtime-Helpers-A#helper-a8acc412a4772961).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](DE-Runtime-Helpers-F#helper-fdd5f51c4afe19ee).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](DE-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](DE-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](DE-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-allprice"></a>

[Українська](UO-Commands-01#entry-api-uo-allprice) · [Русский](RU-UO-Commands-01#entry-api-uo-allprice) · [English](EN-UO-Commands-01#entry-api-uo-allprice) · [Deutsch](DE-UO-Commands-01#entry-api-uo-allprice) · [Français](FR-UO-Commands-01#entry-api-uo-allprice) · [Italiano](IT-UO-Commands-01#entry-api-uo-allprice) · [Español](ES-UO-Commands-01#entry-api-uo-allprice) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-allprice) · [日本語](JA-UO-Commands-01#entry-api-uo-allprice) · [한국어](KO-UO-Commands-01#entry-api-uo-allprice)

<a name="entry-api-uo-allprice-uoallprice"></a>
## UO.AllPrice

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-allprice-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.AllPrice();
void UO.AllPrice(object? price);
void UO.AllPrice(object? price, object? @type);
```

Ermöglicht die automatische Preiseingabe, nachdem ein Artikel in den Bestand Ihres Lieferanten aufgenommen wurde. Das Team trägt selbst keine Gegenstände. Schalten Sie zuerst den Modus ein und ziehen Sie dann das Element. Der Preis wird erst nach einer entsprechenden Serveranfrage versendet. Der zweite Parameter filtert den TYPE des Elements.

<a name="entry-api-uo-allprice-parameter"></a>
### Parameter

- `price` – Der erste Parameter ist der Gesamtpreis für den gesamten ausgestellten Artikel/Stapel, von 0 bis 2147483647. 125 bedeutet Preis 125. 0 – eindeutig Nullpreis (kostenlos, wenn der Server dies zulässt), kein Herunterfahren. Ein negativer Wert schaltet den Modus aus; UO.AllPrice() ohne Argumente wird empfohlen.
- `type` – Der zweite optionale Parameter ist TYPE/Grafik von 0 bis 65535, eine Zahl oder eine Hexadezimalzeichenfolge, zum Beispiel 0x0EED. 0 oder Abwesenheit – alle Arten. Artikelserie und Objektname sind nicht geeignet. Farbe wird nicht gefiltert.

<a name="entry-api-uo-allprice-rückgabewert"></a>
### Rückgabewert

void: kein Wert. Aktivieren AllPrice meldet Aktivierung. Die gesendete Preiszeile zeigt an, dass die Antwort gesendet wurde, nicht die Annahme des vom Server bestätigten Preises.

<a name="entry-api-uo-allprice-verhalten"></a>
### Verhalten

- Der Modus gilt für nachfolgende Übertragungen, bis er ausgeschaltet wird. Eine Preisanfrage, die bereits vor der Aufnahme/Übertragung anhängig war, wird nicht automatisch erfüllt. Reagiert nicht auf Umbenennungsanfragen von Anbietern/Geschäften.
- Erfordert, dass der Container zu einem anderen Charakter/NPC gehört, der dem Client bekannt ist. Die Berechtigung zur Verwaltung des Anbieters und die Angemessenheit des Preises werden vom Server überprüft. Der normale Rucksack, die Truhe auf dem Boden und das Land des Charakters erhalten keinen automatischen Preis.
- Bei einem Standardanbieter wird die Preisanfrage von cliloc 1043303 unabhängig von der Sprache des Kunden erkannt. Systemtextaufforderungen, die mit „Preis eingeben“, „Preis eingeben“, „Preis eingeben“, „Preis eingeben“ oder „Preis eingeben“ beginnen, werden ebenfalls unterstützt. Es wird eine unbekannte Einladung zur manuellen Beantwortung hinterlassen.
- ASCII- und Unicode-Serverabfragen werden unterstützt. Wenn die Einladung nicht innerhalb von 10 Sekunden eintrifft, wird die verzögerte Antwort abgebrochen. Bei einem Massentransfer stoppt auch die Warteschlange. Bereits gesendete Antworten werden nicht zurückgerufen.
- Der andere TYPE-Artikel erhält keinen Preis. Wenn MassMove aktiviert ist, wartet die nächste Einreichung auf die Bearbeitung der Preisanfrage; Eine unbekannte oder unangemessene Anfrage stoppt die Warteschlange, um eine Verwechslung von Elementen zu vermeiden.
- AllPrice() löscht ausstehende Preise und schaltet den Modus aus. TerminateAll(), Aufgeben, Sterben oder Kartenwechsel setzt auch den automatischen Preis zurück. Dieser Befehl ändert nicht die Preise bereits gelisteter Produkte.

<a name="entry-api-uo-allprice-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-allprice-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.AllPrice");
UO.AllPrice();
```

<a name="entry-api-uo-allprice-1-ein-preis-für-folgeartikel-jeglicher-art--direktskript"></a>
#### 1. Ein Preis für Folgeartikel jeglicher Art – Direktskript

**Parameter und Ablauf:**

- preis=125 – der Gesamtpreis jedes Artikels. type fehlt: alle Typen sind geeignet.
- Fügen Sie den Artikel nach dem Start manuell zum Inventar Ihres Lieferanten hinzu. Auf eine Preisanfrage antwortet der Kunde mit 125. Jeder weitere Artikel erhält bis zur Abschaltung den gleichen Preis.
- Print ähnelt nur der Aktion; Dieser Vorgang selbst überträgt nichts.

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

<a name="entry-api-uo-allprice-2-automatischer-preis-nur-für-einen-bestimmten-typ--skriptfunktion"></a>
#### 2. Automatischer Preis nur für einen bestimmten Typ – Skriptfunktion

**Parameter und Ablauf:**

- salePrice wird als Preis=250 übertragen. itemType wird als type=0x0F7A übertragen, nicht als serial eines separaten Produkts.
- Der Preis 250 bezieht sich auf den gesamten angezeigten Stapel. Der Befehl multipliziert den Preis nicht mit der Anzahl der darin enthaltenen Einheiten.
- Andere Typen bleiben ohne automatische Reaktion. Geben Sie für diese den Preis manuell ein oder fügen Sie AllPrice mit einem anderen Filter hinzu.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

<a name="entry-api-uo-allprice-3-explizit-elemente-kostenlos-verfügbar-machen--skriptklasse"></a>
#### 3. Explizit Elemente kostenlos verfügbar machen – Skriptklasse

**Parameter und Ablauf:**

- preis=0 – Senden Sie die Zeichenfolge 0 als Preis an den Server. Dadurch wird der Dialog nicht abgebrochen oder beendet.
- type=0x0F7A begrenzt den kostenlosen Preis auf diesen Typ. Das Verhalten des kostenlosen Verkaufs hängt von den Serverregeln ab.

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
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

<a name="entry-api-uo-allprice-4-automatische-preisgestaltung-deaktivieren--direktskript"></a>
#### 4. Automatische Preisgestaltung deaktivieren – Direktskript

**Parameter und Ablauf:**

- Keine Argumente: Der Modus ist deaktiviert und ausstehende Antworten werden gelöscht.
- Der vom Server bereits festgelegte Preis ändert sich nicht. Die nächste Preisanfrage füllt der Nutzer selbst aus.

<a name="entry-api-uo-allprice-shop-listen--kauf--und-verkaufslisten"></a>
### Shop-Listen / Kauf- und Verkaufslisten

[Shop Listen / Kauf- und Verkaufslisten](DE-Shop-Lists)

```csharp
UO.AllPrice();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-allprice-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-allprice-uoallprice--uoallprice"></a>
#### `UO.AllPrice()` — `UO.AllPrice()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](DE-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="entry-api-uo-allprice-uoallpriceprice--uoallpriceany"></a>
#### `UO.AllPrice(price)` — `UO.AllPrice(Any)`

**Parameter:** `price` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](DE-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="entry-api-uo-allprice-uoallpriceprice-type--uoallpriceanyany"></a>
#### `UO.AllPrice(price, type)` — `UO.AllPrice(Any,Any)`

**Parameter:** `price` (Any), `type` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](DE-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-alwaysrun"></a>

<a name="entry-api-uo-alwaysrun-uo-alwaysrun"></a>
<a name="entry-api-uo-alwaysrun-uoalwaysrun"></a>
## UO.AlwaysRun

[Implementierung des Einstiegspunkts](DE-Runtime-Entry-Points#entry-uo-alwaysrun)

[Українська](UO-Topic-movement#uo-alwaysrun) · [English](EN-UO-Topic-movement#uo-alwaysrun) · [Русский](RU-UO-Topic-movement#uo-alwaysrun) · [Deutsch](DE-UO-Topic-movement#uo-alwaysrun) · [Français](FR-UO-Topic-movement#uo-alwaysrun) · [Italiano](IT-UO-Topic-movement#uo-alwaysrun) · [Español](ES-UO-Topic-movement#uo-alwaysrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-alwaysrun) · [日本語](JA-UO-Topic-movement#uo-alwaysrun) · [한국어](KO-UO-Topic-movement#uo-alwaysrun)

<a name="entry-api-uo-alwaysrun-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? enabled);
```

<a name="entry-api-uo-alwaysrun-zweck"></a>
### Zweck

ständiges Laufen dieser Ausführung.

<a name="entry-api-uo-alwaysrun-parameter"></a>
### Parameter

`value` — ständiges Laufen dieser Ausführung. `0` / `1`.

<a name="entry-api-uo-alwaysrun-rückgabewert"></a>
### Rückgabewert

`int` → CLR `int`.

Standardwert: `0`.

<a name="entry-api-uo-alwaysrun-gültigkeitsbereich"></a>
### Gültigkeitsbereich

Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich.

Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-alwaysrun-tatsächliches-verhalten"></a>
### Tatsächliches Verhalten

`InjectionRuntimeState.AlwaysRun → ScriptGameActionContext → PlayerMobile.Walk`.

Für diesen Lauf setzt true `moveCheckStamina=0`, false setzt 1. Das Durchqueren von Figuren nutzt den eigenen Schwellwert `moveThroughNPC`; GUI IgnoreStamina ersetzt ihn nicht. Der Server kann Bewegung ablehnen.

Siehe [Ausführungszustand und Spieleinstellungen](DE-Script-Gameplay-Settings).

<a name="entry-api-uo-alwaysrun-eigenständige-beispiele"></a>
### Eigenständige Beispiele

Beispiel-Serials und Namen vor dem Ausführen ersetzen. Jeder Block ist eine vollständige eigene `.csx` ohne versteckte Hülle.

```csharp
int current = UO.AlwaysRun();
UO.Print("AlwaysRun: " + current);
```

```csharp
int previous = UO.AlwaysRun();
UO.AlwaysRun(1);
UO.Print("Local running policy: " + UO.AlwaysRun());
UO.AlwaysRun(previous);
```

<a name="entry-api-uo-alwaysrun-im-chat"></a>
### Im Chat

Das aktuelle Chatpräfix verwenden, anfangs `,`. Argumente mit Leerzeichen trennen. Lesen gibt den Wert aus; Setzen erzeugt keine Ausgabe. Bool akzeptiert `true`/`false` oder `1`/`0`. Zeichenfolgen mit Leerzeichen und das gesamte JSON-Argument in Anführungszeichen setzen. C# und Chat verwenden dieselbe native Registrierung.

```text
,AlwaysRun 0
```


<a name="entry-api-uo-apinameexists"></a>

[Українська](UO-Commands-01#entry-api-uo-apinameexists) · [Русский](RU-UO-Commands-01#entry-api-uo-apinameexists) · [English](EN-UO-Commands-01#entry-api-uo-apinameexists) · [Deutsch](DE-UO-Commands-01#entry-api-uo-apinameexists) · [Français](FR-UO-Commands-01#entry-api-uo-apinameexists) · [Italiano](IT-UO-Commands-01#entry-api-uo-apinameexists) · [Español](ES-UO-Commands-01#entry-api-uo-apinameexists) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-apinameexists) · [日本語](JA-UO-Commands-01#entry-api-uo-apinameexists) · [한국어](KO-UO-Commands-01#entry-api-uo-apinameexists)

<a name="entry-api-uo-apinameexists-uoapinameexists"></a>
## UO.ApiNameExists

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-apinameexists-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ApiNameExists(object? name);
```

Überprüft die Registrierung des Namens der aufgerufenen nativen Funktion.

<a name="entry-api-uo-apinameexists-parameter"></a>
### Parameter

- `name` – Obligatorisch string: Der genaue registrierte Name, nicht der aufrufende Ausdruck. Groß- und Kleinschreibung sind nicht wichtig; UO. wird nicht automatisch hinzugefügt. Ein leerer oder unbekannter Name ergibt 0. Benutzerprozeduren werden nicht berücksichtigt.

<a name="entry-api-uo-apinameexists-rückgabewert"></a>
### Rückgabewert

`int`: `1` bedeutet, dass der Name registriert ist, `0`, dass er nicht registriert ist. Verwende in C# `result != 0` oder `result == 0`. Ein Vergleich von `int` mit `true` oder `false` ist ungültig. Die Registrierung bestätigt keine Serveraktion.

<a name="entry-api-uo-apinameexists-verhalten"></a>
### Verhalten

<a name="entry-api-uo-apinameexists-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-apinameexists-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ApiNameExists("UO.GetType");
UO.Print("ApiNameExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-apinameexists-1-uoapinameexists--1--direktes-skript"></a>
#### 1. UO.ApiNameExists – 1 – direktes Skript

**Parameter und Ablauf:**

- Das erste Beispiel testet den Spielnamen mit einem expliziten UO. und gibt 1 zurück. Der genaue Name, der getestet wird, und die Anzahl der erforderlichen Argumente sind im Aufruf sichtbar.

```csharp
return UO.ApiNameExists("UO.GetType");
```

<a name="entry-api-uo-apinameexists-2-uoapinameexists--2--skriptfunktion"></a>
#### 2. UO.ApiNameExists — 2 — Skriptfunktion

Hier wird nur die Registrierung nativer Namen geprüft. `Convert.ToInt32` ist eine .NET-Methode und kein Eintrag der UO-API; `ApiNameExists` liefert deshalb `0`. Die Methode bleibt in normalem C# verfügbar.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = "Convert.ToInt32";
    return UO.ApiNameExists(name);
    return null;
}
```

<a name="entry-api-uo-apinameexists-3-uoapinameexists--3--szenarioklasse"></a>
#### 3. UO.ApiNameExists – 3 – Szenarioklasse

Jedes numerische Ergebnis wird mit `0` verglichen; `&&` verknüpft danach zwei `bool`-Werte. Für diese Namen ist das Ergebnis `false`.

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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) != 0 && UO.ApiNameExists(second) != 0;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-apinameexists-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-apinameexists-uoapinameexistsname--uoapinameexistsstring"></a>
#### `UO.ApiNameExists(name)` — `UO.ApiNameExists(String)`

**Parameter:** `name` (String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiNameExists`](DE-Runtime-Helpers-0#helper-0b04464a550f85ad).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](DE-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int ApiNameExists(string name)

        {

            string normalized = NormalizeApiName(name);

            return metadata.NativeSubrutines.Any(definition =>

                definition.Name.Equals(normalized, StringComparison.OrdinalIgnoreCase)) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-apiparameterexists"></a>

[Українська](UO-Commands-01#entry-api-uo-apiparameterexists) · [Русский](RU-UO-Commands-01#entry-api-uo-apiparameterexists) · [English](EN-UO-Commands-01#entry-api-uo-apiparameterexists) · [Deutsch](DE-UO-Commands-01#entry-api-uo-apiparameterexists) · [Français](FR-UO-Commands-01#entry-api-uo-apiparameterexists) · [Italiano](IT-UO-Commands-01#entry-api-uo-apiparameterexists) · [Español](ES-UO-Commands-01#entry-api-uo-apiparameterexists) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-apiparameterexists) · [日本語](JA-UO-Commands-01#entry-api-uo-apiparameterexists) · [한국어](KO-UO-Commands-01#entry-api-uo-apiparameterexists)

<a name="entry-api-uo-apiparameterexists-uoapiparameterexists"></a>
## UO.ApiParameterExists

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-apiparameterexists-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ApiParameterExists(object? name);
```

Prüft, ob ein Laufzeitwert oder ein benanntes Objekt registriert ist.

<a name="entry-api-uo-apiparameterexists-parameter"></a>
### Parameter

- `name` – Obligatorisch string: Der genaue registrierte Name, nicht der aufrufende Ausdruck. Groß- und Kleinschreibung sind nicht wichtig; UO. wird nicht automatisch hinzugefügt. Ein leerer oder unbekannter Name ergibt 0. Benutzerprozeduren werden nicht berücksichtigt.

<a name="entry-api-uo-apiparameterexists-rückgabewert"></a>
### Rückgabewert

`int`: `1` bedeutet, dass der Name registriert ist, `0`, dass er nicht registriert ist. Verwende in C# `result != 0` oder `result == 0`. Ein Vergleich von `int` mit `true` oder `false` ist ungültig. Die Registrierung bestätigt keine Serveraktion.

<a name="entry-api-uo-apiparameterexists-verhalten"></a>
### Verhalten

<a name="entry-api-uo-apiparameterexists-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-apiparameterexists-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ApiParameterExists("backpack");
UO.Print("ApiParameterExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-apiparameterexists-1-uoapiparameterexists--1--direktes-skript"></a>
#### 1. UO.ApiParameterExists – 1 – direktes Skript

**Parameter und Ablauf:**

- Das erste Beispiel testet den Spielnamen mit einem expliziten UO. und gibt 1 zurück. Der genaue Name, der getestet wird, und die Anzahl der erforderlichen Argumente sind im Aufruf sichtbar.

```csharp
return UO.ApiParameterExists("UO.GetHP");
```

<a name="entry-api-uo-apiparameterexists-2-uoapiparameterexists--2--skriptfunktion"></a>
#### 2. UO.ApiParameterExists — 2 — Skriptfunktion

Der registrierte Selektor `backpack` wird geprüft und liefert `1`. Dabei werden weder C#-Methodenparameter noch die Existenz eines Rucksacks in der Spielwelt geprüft.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = "backpack";
    return UO.ApiParameterExists(name);
    return null;
}
```

<a name="entry-api-uo-apiparameterexists-3-uoapiparameterexists--3--szenarioklasse"></a>
#### 3. UO.ApiParameterExists – 3 – Szenarioklasse

**Parameter und Ablauf:**

- Das dritte Beispiel enthält eine vollständige Hilfsfunktion. Es vergleicht die entfernte Kurzform oder nicht unterstützte Arität mit der verfügbaren Form. Die Parameter Name, First, Second und Count bleiben Namen/Zähler unverändert. Das Ergebnis ist 0 für Anrufprüfungen und 0:1 für Wertprüfungen.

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
        return CompareNames("GetHP", "UO.GetHP");
        return null;
    }

    dynamic CompareNames(dynamic first, dynamic second)
    {
        return Convert.ToString(UO.ApiParameterExists(first)) + ":" + Convert.ToString(UO.ApiParameterExists(second));
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-apiparameterexists-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-apiparameterexists-uoapiparameterexistsname--uoapiparameterexistsstring"></a>
#### `UO.ApiParameterExists(name)` — `UO.ApiParameterExists(String)`

**Parameter:** `name` (String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiParameterExists`](DE-Runtime-Helpers-5#helper-5a06539c0d471ef3).
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](DE-Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(value)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int ApiParameterExists(string name)

        {

            string value = (name ?? string.Empty).Trim();

            if (value.Length == 0)

                return 0;



            if (Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase)))

                return 1;



            return metadata.IntrinsicVariableExists(value) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-apisignatureexists"></a>

[Українська](UO-Commands-01#entry-api-uo-apisignatureexists) · [Русский](RU-UO-Commands-01#entry-api-uo-apisignatureexists) · [English](EN-UO-Commands-01#entry-api-uo-apisignatureexists) · [Deutsch](DE-UO-Commands-01#entry-api-uo-apisignatureexists) · [Français](FR-UO-Commands-01#entry-api-uo-apisignatureexists) · [Italiano](IT-UO-Commands-01#entry-api-uo-apisignatureexists) · [Español](ES-UO-Commands-01#entry-api-uo-apisignatureexists) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-apisignatureexists) · [日本語](JA-UO-Commands-01#entry-api-uo-apisignatureexists) · [한국어](KO-UO-Commands-01#entry-api-uo-apisignatureexists)

<a name="entry-api-uo-apisignatureexists-uoapisignatureexists"></a>
## UO.ApiSignatureExists

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-apisignatureexists-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.ApiSignatureExists(object? name, object? argumentCount);
```

Testet die Registrierung eines Namens mit der angegebenen Anzahl von Argumenten.

<a name="entry-api-uo-apisignatureexists-parameter"></a>
### Parameter

- `name` – Obligatorisch string: Der genaue registrierte Name, nicht der aufrufende Ausdruck. Groß- und Kleinschreibung sind nicht wichtig; UO. wird nicht automatisch hinzugefügt. Ein leerer oder unbekannter Name ergibt 0. Benutzerprozeduren werden nicht berücksichtigt.
- `argumentCount` – Erforderlicher int: die Gesamtzahl der Positionsargumente, einschließlich der optionalen, die explizit übergeben werden. Eine negative oder nicht unterstützte Menge ergibt 0. Die Typen der Argumente selbst werden nicht überprüft.

<a name="entry-api-uo-apisignatureexists-rückgabewert"></a>
### Rückgabewert

`int`: `1` bedeutet, dass der Name registriert ist, `0`, dass er nicht registriert ist. Verwende in C# `result != 0` oder `result == 0`. Ein Vergleich von `int` mit `true` oder `false` ist ungültig. Die Registrierung bestätigt keine Serveraktion.

<a name="entry-api-uo-apisignatureexists-verhalten"></a>
### Verhalten

<a name="entry-api-uo-apisignatureexists-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-apisignatureexists-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.ApiSignatureExists("UO.GetType", 1);
UO.Print("ApiSignatureExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-apisignatureexists-1-uoapisignatureexists--1--direktes-skript"></a>
#### 1. UO.ApiSignatureExists – 1 – direktes Skript

**Parameter und Ablauf:**

- Das erste Beispiel testet den Spielnamen mit einem expliziten UO. und gibt 1 zurück. Der genaue Name, der getestet wird, und die Anzahl der erforderlichen Argumente sind im Aufruf sichtbar.

```csharp
return UO.ApiSignatureExists("UO.GetType",1);
```

<a name="entry-api-uo-apisignatureexists-2-uoapisignatureexists--2--skriptfunktion"></a>
#### 2. UO.ApiSignatureExists — 2 — Skriptfunktion

Die Formen von `UO.FindType` mit einem und mit null Argumenten werden geprüft. Das Ergebnis ist die Zeichenfolge `"1:0"`; die Form ohne Argumente ist nicht registriert.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return Convert.ToString(UO.ApiSignatureExists("UO.FindType", 1)) + ":" + Convert.ToString(UO.ApiSignatureExists("UO.FindType", 0));
    return null;
}
```

<a name="entry-api-uo-apisignatureexists-3-uoapisignatureexists--3--szenarioklasse"></a>
#### 3. UO.ApiSignatureExists – 3 – Szenarioklasse

**Parameter und Ablauf:**

- Das dritte Beispiel enthält eine vollständige Hilfsfunktion. Es vergleicht die entfernte Kurzform oder nicht unterstützte Arität mit der verfügbaren Form. Die Parameter Name, First, Second und Count bleiben Namen/Zähler unverändert. Das Ergebnis ist 0 für Anrufprüfungen und 0:1 für Wertprüfungen.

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
        return CheckForm("UO.GetType", 0);
        return null;
    }

    dynamic CheckForm(dynamic name, dynamic count)
    {
        return UO.ApiSignatureExists(name, count);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-apisignatureexists-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-apisignatureexists-uoapisignatureexistsname-argumentcount--uoapisignatureexistsstringinteger"></a>
#### `UO.ApiSignatureExists(name, argumentCount)` — `UO.ApiSignatureExists(String,Integer)`

**Parameter:** `name` (String), `argumentCount` (Integer)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiSignatureExists`](DE-Runtime-Helpers-3#helper-300ad5ea123b474b).
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](DE-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](DE-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int ApiSignatureExists(string name, int argumentCount)

            => metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-arm"></a>

[Українська](UO-Commands-02#entry-api-uo-arm) · [Русский](RU-UO-Commands-02#entry-api-uo-arm) · [English](EN-UO-Commands-01#entry-api-uo-arm) · [Deutsch](DE-UO-Commands-01#entry-api-uo-arm) · [Français](FR-UO-Commands-01#entry-api-uo-arm) · [Italiano](IT-UO-Commands-01#entry-api-uo-arm) · [Español](ES-UO-Commands-01#entry-api-uo-arm) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-arm) · [日本語](JA-UO-Commands-01#entry-api-uo-arm) · [한국어](KO-UO-Commands-01#entry-api-uo-arm)

<a name="entry-api-uo-arm-uoarm"></a>
## UO.Arm

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-arm-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Arm(object? name);
```

Stellt einen zuvor gespeicherten, benannten Satz Waffen und Schilde wieder her.

<a name="entry-api-uo-arm-parameter"></a>
### Parameter

- `name` – String-Name des Sets, z. B. „travel“ oder „battle“. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Kleidungsstücke und Waffen werden getrennt aufbewahrt, in beiden ist der gleiche Name erlaubt. Dies ist kein ID-Ding oder Dateiname. Nur SetDress erlaubt das Fehlen eines Namens: Dann wird für DressSavedSet/EquipDressSet ein separater Satz aufgezeichnet.

<a name="entry-api-uo-arm-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Ordnen Sie das Ergebnis nicht zu und vergleichen Sie es nicht mit true. Durch das Speichern und Löschen wird der Eintrag verändert, nicht das Gerät.

<a name="entry-api-uo-arm-verhalten"></a>
### Verhalten

- Kleidung: Schichten 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Waffen: nur 1 und 2. Haare, Bart, Rucksack, Tier und Bank sind in diesen Sets nicht enthalten.
- Bestimmte serial bereits geladene Dinge werden in eigenen Ebenen aufgezeichnet. Durch erneutes Speichern desselben Namens wird der Eintrag ersetzt. Auch leere Schichten machen Sinn: Bei der Wiederherstellung wird die entsprechende belegte Schicht in einen eigenen Rucksack freigegeben. Daher entfernt ein gespeicherter, vollständig leerer Satz Dinge aus seinen Ebenen.
- Der Satz wird im Laufzeitzustand gespeichert. Der Aufruf selbst erstellt keine Datei und garantiert nicht, dass der Satz in ein anderes Profil oder eine neue Laufzeit übertragen wird. Speichern Sie zunächst das gewünschte Set im gebrauchten Zustand. Das Laden/Speichern des allgemeinen Zustands des Clients ist ein separater Mechanismus.
- Eine exakte Übereinstimmung zwischen dem aktuellen und dem gespeicherten ID wird übersprungen, ohne erneut verwendet/erhöht zu werden. Ein fehlender Artikel wird nicht durch einen ähnlichen type ersetzt. Das Scheitern einer Operation macht erfolgreiche Operationen nicht zunichte und beeinträchtigt nicht die Versuche anderer; Es gibt kein automatisches Rollback. Benötige Verbindung und geladenes Zeug. Im abgenommenen Zustand kommt ein echter Rucksack zum Einsatz.
- UO.Set("equipfordress", 0) wählt die Aufforderung zur Verwendung des Artikels aus (Anfangsmodus); Wert ungleich Null – Aufnehmen/Ausrüsten. In beiden Modi wird die gewünschte tragbare Schicht überprüft. Ein bereits getragener Artikel kann nicht durch wiederholtes Tragen ausgetauscht werden. DressSpeed ist nach der angenommenen Anfrage gültig, beim Widerruf gilt zusätzlich DropDelay.
- Dress und Arm geben void zurück, auch bei einem Fehler. Die Meldung, dass Anfragen angenommen wurden, bedeutet keine Bestätigung durch den Server. Für eine vom Anziehen abhängige Fortsetzung überprüfen Sie die tatsächlichen Schichten mit begrenzter Erwartung.
- [UO.SetDress](DE-UO-Commands-22#entry-api-uo-setdress) · [UO.Dress](DE-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](DE-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](DE-UO-Commands-22#entry-api-uo-setarm) · [UO.Arm](DE-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](DE-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-arm-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-arm-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Arm");
UO.Arm("battle");
```

<a name="entry-api-uo-arm-1-direkte-nutzung--direktes-skript"></a>
#### 1. Direkte Nutzung – direktes Skript

**Parameter und Ablauf:**

- Der erforderliche Satz muss zuvor im gleichen Laufzeitzustand gespeichert werden. Rufen Sie SetDress/SetArm nicht unmittelbar vor jeder Wiederherstellung auf: Dadurch wird das Ziel mit den aktuellen Elementen überschrieben.

```csharp
UO.Arm("battle");
```

<a name="entry-api-uo-arm-2-namen-und-abfragemodus--skriptfunktion"></a>
#### 2. Namen und Abfragemodus – Skriptfunktion

**Parameter und Ablauf:**

- Eine Ausrüstungsadresse ungleich Null wählt Abholung/Ausrüstung aus; 350 – Millisekunden DressSpeed. Diese Einstellungen bleiben auch nach dem Beispiel zur Laufzeit erhalten. Über das Aus- und Anziehen entscheidet der Server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Arm("battle");
    return null;
}
```

<a name="entry-api-uo-arm-3-vollständiges-hilfsskript--skriptklasse"></a>
#### 3. Vollständiges Hilfsskript – Skriptklasse

**Parameter und Ablauf:**

- lasttarget – ID Dinge, die in einem zuvor gespeicherten Satz enthalten sein sollten. Die Kontrollschicht 3 bedeutet Schuhe, 1 bedeutet rechte Hand. AwaitSlot gleicht 20 mit einer Pause von 100 ms aus und wiederholt den Befehl nicht. Dadurch wird nur das ausgewählte Element bestätigt, nicht der gesamte Satz.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        UO.Arm("battle");
        return AwaitSlot(1, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-arm-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-arm-uoarmname--uoarmstring"></a>
#### `UO.Arm(name)` — `UO.Arm(String)`

**Parameter:** `name` (String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Arm`](DE-Runtime-Helpers-F#helper-f63ff3905cab5841).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](DE-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip(name, armSets, weaponLayers, "Weapon set requests processed.", "No weapons set with setarm.")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Arm(string name)

            => Equip(name, armSets, weaponLayers, "Weapon set requests processed.", "No weapons set with setarm.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-armor"></a>

[Українська](UO-Commands-02#entry-api-uo-armor) · [Русский](RU-UO-Commands-02#entry-api-uo-armor) · [English](EN-UO-Commands-01#entry-api-uo-armor) · [Deutsch](DE-UO-Commands-01#entry-api-uo-armor) · [Français](FR-UO-Commands-01#entry-api-uo-armor) · [Italiano](IT-UO-Commands-01#entry-api-uo-armor) · [Español](ES-UO-Commands-01#entry-api-uo-armor) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-armor) · [日本語](JA-UO-Commands-01#entry-api-uo-armor) · [한국어](KO-UO-Commands-01#entry-api-uo-armor)

<a name="entry-api-uo-armor-uoarmor"></a>
## UO.Armor

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-armor-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Armor();
```

Liest das Widerstandsfeld des aktuellen Charakters: physische Rüstung/Widerstand.

<a name="entry-api-uo-armor-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-armor-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="entry-api-uo-armor-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.PhysicalResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- PhysicalResistance – Server-Rüstungs-/Statusfeld: Der klassische Server kann die Rüstungsbewertung übertragen, und Regeln mit Widerständen können physischen Widerstand übertragen. API konvertiert nicht von einem zum anderen und berechnet nicht den Prozentsatz der Schadensreduzierung. Armor und physische Aliase lesen dasselbe Feld.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-armor-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-armor-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Armor();
UO.Print("Armor: " + Convert.ToString(result));
```

<a name="entry-api-uo-armor-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.Armor();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-armor-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Armor();
    await Delay(500);
    var after = UO.Armor();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-armor-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
#### 3. Vollständige Funktion zum Testen des minimalen Widerstands – Skriptklasse

**Parameter und Ablauf:**

- Minimum=50 ist ein Beispiel für eine Anforderung, kein Client-Limit. ResistanceAtLeast lehnt den fehlenden Player ab, liest einen Wert und gibt bool zurück: true oder false, wenn Wert >= Minimum. Der Widerstand selbst beträgt nicht bool. Die Funktion wird unten vollständig deklariert.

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

        var value = UO.Armor();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-armor-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-armor-uoarmor--uoarmor"></a>
#### `UO.Armor()` — `UO.Armor()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-1#helper-122de3509b6c7202).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](DE-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "armor": return new InjectionValue(bridge.Armor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-attack"></a>

[Українська](UO-Commands-02#entry-api-uo-attack) · [Русский](RU-UO-Commands-02#entry-api-uo-attack) · [English](EN-UO-Commands-01#entry-api-uo-attack) · [Deutsch](DE-UO-Commands-01#entry-api-uo-attack) · [Français](FR-UO-Commands-01#entry-api-uo-attack) · [Italiano](IT-UO-Commands-01#entry-api-uo-attack) · [Español](ES-UO-Commands-01#entry-api-uo-attack) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-attack) · [日本語](JA-UO-Commands-02#entry-api-uo-attack) · [한국어](KO-UO-Commands-01#entry-api-uo-attack)

<a name="entry-api-uo-attack-uoattack"></a>
## UO.Attack

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-attack-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Attack(object? objID);
```

Leitet eine Angriffsanforderung an einen bestimmten serial. Geeignet, wenn das Ziel bereits vom Benutzer ausgewählt oder von einem anderen Team gefunden wurde; Eine eigenständige Suche nach Kleidung/Entfernung gibt es hier nicht.

<a name="entry-api-uo-attack-parameter"></a>
### Parameter

- `objID` – Seriell mobile: int, Dezimal-/Hex-Zeichenfolge oder auflösbarer Objektname (zum Beispiel lasttarget oder Name AddObject). Nicht graphic/type oder Klassenname. Erforderliches Argument; 0 ist kein Befehl, den Kampf zu beenden. Um ein Ziel ohne ID auszuwählen, verwenden Sie die Suche oder das Spielziel.

<a name="entry-api-uo-attack-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Schreiben Sie UO.Attack(enemy) in eine separate Zeile, nicht var result=UO.Attack(...). Das Beenden eines Anrufs stellt keine Bestätigung eines Treffers, einer Beschädigung oder einer Serverakzeptanz dar.

<a name="entry-api-uo-attack-verhalten"></a>
### Verhalten

- Die Herausforderung selbst wirft keine toten, entfernten, self, Verbündeten, leeren serial oder Gegenstände zurück. Überprüfen Sie das ausgewählte Ziel. vorzugsweise gefiltert mobile aus GetMobiles/FindMan.
- Eine Skriptanforderung öffnet keine GUI-Bestätigung für kriminelle Handlungen. LastAttack/NewTargetSystemSerial werden aktualisiert und die Angriffsanforderung gesendet; der Server bestimmt Annahme und Folgen. Manuelle GUI-Angriffe behalten ihre konfigurierte Bestätigung.
- Der Befehl aktiviert WarMode nicht, führt keinen Maus-Doppelklick aus, berechnet keine Route und startet keine Schleife wiederholter Angriffe. Kampfmodus und weiterer Kampf hängen vom Server ab.
- Bei einer Zeichenfolge mit einem unbekannten Objektnamen kann ein Auflösungsfehler auftreten. Das Testen von Exists beweist die Anwesenheit eines Objekts, aber nicht, dass es sich um mobile handelt; GetMobiles wird von Mobiltelefonen vergeben.

<a name="entry-api-uo-attack-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-attack-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Attack");
UO.Attack(UO.LastTarget());
```

<a name="entry-api-uo-attack-1-greifen-sie-nach-der-überprüfung-das-zuletzt-ausgewählte-live-ziel-an--direktes-skript"></a>
#### 1. Greifen Sie nach der Überprüfung das zuletzt ausgewählte Live-Ziel an – direktes Skript

**Parameter und Ablauf:**

- lasttarget kann ein Gegenstand oder ein freundlicher Charakter sein. Die zulässige Liste schließt diese Fälle aus; Attack wird höchstens einmal aufgerufen.

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attack-2-finden-sie-zuerst-den-feind-und-greifen-sie-dann-an-wenn-die-höhe-verfügbar-ist--skriptfunktion"></a>
#### 2. Finden Sie zuerst den Feind und greifen Sie dann an, wenn die Höhe verfügbar ist – Skriptfunktion

**Parameter und Ablauf:**

- FindMan gibt serial zurück und greift nicht an. Die IsDead-Prüfung wird separat hinzugefügt, da FindMan kein aliveOnly hat.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enemy = UO.FindMan(5, 6, true, 4, -1, -1, false);
    if (Truth(enemy == 0))
    {
        return null;
    }

    if (Truth(UO.IsDead(enemy) == 0))
    {
        UO.AddObject("enemy", enemy);
        UO.Attack(enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attack-3-nächstes-ziel-mit-separater-geometrieprüfung--szenarioklasse"></a>
#### 3. Nächstes Ziel mit separater Geometrieprüfung – Szenarioklasse

**Parameter und Ablauf:**

- GetMobiles ist bereits „nearest=true“ geordnet. Befindet sich vor dem ersten Ziel eine Wand, wird das nächste überprüft; Das Vorhandensein von visibleOnly allein ersetzt CheckLOS nicht. Die Serverüberprüfung kann variieren.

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
        var targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true);
        var i = 0;
        while (Truth(i < ArrayLength(targets)))
        {
            var enemy = targets[i];
            if (Truth(UO.CheckLOS(UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum())))
            {
                UO.Attack(enemy);
                return null;
            }

            i += 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-attack-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-attack-uoattackobjid--uoattackany"></a>
#### `UO.Attack(objID)` — `UO.Attack(Any)`

**Parameter:** `objID` (Any/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-2#helper-2a86e37d17bcb40f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](DE-Runtime-Helpers-5#helper-518f157dcd908488): `bridge.Attack(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "attack": bridge.Attack(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-attack-uoattackobjid--uoattackinteger"></a>
#### `UO.Attack(objID)` — `UO.Attack(Integer)`

**Parameter:** `objID` (Any/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](DE-Runtime-Helpers-9#helper-92d9eb895bcff1af).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](DE-Runtime-Helpers-5#helper-518f157dcd908488): `bridge.Attack(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Attack(int id) => bridge.Attack(id);
```

<a name="entry-api-uo-attack-uoattackobjid--uoattackstring"></a>
#### `UO.Attack(objID)` — `UO.Attack(String)`

**Parameter:** `objID` (Any/Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](DE-Runtime-Helpers-D#helper-d4ce478e011542e0).
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](DE-Runtime-Helpers-9#helper-92d9eb895bcff1af): `Attack(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Attack(string id) => Attack(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


