[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# Kunde UI

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Meldungen anzeigen, Fenster warten, Objekte anzeigen und IDE öffnen. Diese Schritte ersetzen nicht das Senden von Sprache an den Server.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Print | [UO.Print](DE-UO-Topic-client-ui#uo-print) |
| ClientPrint | [UO.ClientPrint](DE-UO-Topic-client-ui#uo-clientprint) |
| Info Window | [UO.FillInfoWindow](DE-UO-Topic-client-ui#uo-fillinfowindow) · [UO.ClearInfoWindow](DE-UO-Topic-client-ui#uo-clearinfowindow) · [UO.FillNewWindow](DE-UO-Topic-client-ui#uo-fillnewwindow) |
| Text Window | [UO.TextOpen](DE-UO-Topic-client-ui#uo-textopen) · [UO.TextPrint](DE-UO-Topic-client-ui#uo-textprint) · [UO.TextClear](DE-UO-Topic-client-ui#uo-textclear) · [UO.TextClose](DE-UO-Topic-client-ui#uo-textclose) |
| Einfache Gumps | [UO.CloseSimpleGump](DE-UO-Topic-client-ui#uo-closesimplegump) |
| Close UI Window | [UO.CloseClientUIWindow](DE-UO-Topic-client-ui#uo-closeclientuiwindow) |
| Circle Transparency | [UO.CircleTrans](DE-UO-Topic-client-ui#uo-circletrans) |
| Show Z | [UO.SetShowZ](DE-UO-Topic-client-ui#uo-setshowz) |
| Open IDE | [UO.OpenIDE](DE-UO-Topic-client-ui#uo-openide) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Nachrichten

[UO.Print](DE-UO-Topic-client-ui#uo-print) · [UO.ClientPrint](DE-UO-Topic-client-ui#uo-clientprint) · [UO.ClientPrintEx](DE-UO-Topic-client-ui#uo-clientprintex) · [UO.CharPrint](DE-UO-Topic-client-ui#uo-charprint) · [UO.ColorPrint](DE-UO-Topic-client-ui#uo-colorprint) · [UO.ConsolePrint](DE-UO-Topic-client-ui#uo-consoleprint) · [UO.ServerPrint](DE-UO-Topic-client-ui#uo-serverprint) · [UO.SetSilentMode](DE-UO-Topic-client-ui#uo-setsilentmode) · [UO.ConColor](DE-UO-Topic-client-ui#uo-concolor) · [UO.FontColor](DE-UO-Topic-client-ui#uo-fontcolor)

### Windows

[UO.ClearInfoWindow](DE-UO-Topic-client-ui#uo-clearinfowindow) · [UO.FillInfoWindow](DE-UO-Topic-client-ui#uo-fillinfowindow) · [UO.FillNewWindow](DE-UO-Topic-client-ui#uo-fillnewwindow) · [UO.TextOpen](DE-UO-Topic-client-ui#uo-textopen) · [UO.TextClear](DE-UO-Topic-client-ui#uo-textclear) · [UO.TextClose](DE-UO-Topic-client-ui#uo-textclose) · [UO.TextPrint](DE-UO-Topic-client-ui#uo-textprint) · [UO.CloseSimpleGump](DE-UO-Topic-client-ui#uo-closesimplegump) · [UO.CloseClientUIWindow](DE-UO-Topic-client-ui#uo-closeclientuiwindow) · [UO.ShowJournal](DE-UO-Topic-client-ui#uo-showjournal) · [UO.OpenIDE](DE-UO-Topic-client-ui#uo-openide) · [UO.HelpRequest](DE-UO-Topic-client-ui#uo-helprequest) · [UO.ActivateHandle](DE-UO-Topic-client-ui#uo-activatehandle) · [UO.CloseHandle](DE-UO-Topic-client-ui#uo-closehandle) · [UO.Snap](DE-UO-Topic-client-ui#uo-snap)

### Objektanzeige

[UO.Hide](DE-UO-Topic-client-ui#uo-hide) · [UO.ClientHide](DE-UO-Topic-client-ui#uo-clienthide) · [UO.ClientMarkChar](DE-UO-Topic-client-ui#uo-clientmarkchar) · [UO.CircleTrans](DE-UO-Topic-client-ui#uo-circletrans) · [UO.SetShowZ](DE-UO-Topic-client-ui#uo-setshowz) · [UO.Morph](DE-UO-Topic-client-ui#uo-morph)

### Zahlen

[UO.AddFigure](DE-UO-Topic-client-ui#uo-addfigure) · [UO.UpdateFigure](DE-UO-Topic-client-ui#uo-updatefigure) · [UO.RemoveFigure](DE-UO-Topic-client-ui#uo-removefigure) · [UO.ClearFigures](DE-UO-Topic-client-ui#uo-clearfigures)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.Print

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-client-ui#uo-print)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-client-ui#uo-fillinfowindow)

```csharp
UO.FillInfoWindow("Status ready");
```

## Vollständige Befehlsreferenz

---

<a name="uo-activatehandle"></a>
## UO.ActivateHandle

[Українська](UO-Topic-client-ui#uo-activatehandle) · [Русский](RU-UO-Topic-client-ui#uo-activatehandle) · [English](EN-UO-Topic-client-ui#uo-activatehandle) · [Deutsch](DE-UO-Topic-client-ui#uo-activatehandle) · [Français](FR-UO-Topic-client-ui#uo-activatehandle) · [Italiano](IT-UO-Topic-client-ui#uo-activatehandle) · [Español](ES-UO-Topic-client-ui#uo-activatehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-activatehandle) · [日本語](JA-UO-Topic-client-ui#uo-activatehandle) · [한국어](KO-UO-Topic-client-ui#uo-activatehandle)

<a name="uo-activatehandle-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ActivateHandle();
```

Fordert Windows/SDL auf, das aktuelle Clientfenster in den Vordergrund zu bringen. Es gibt keine Argumente oder Ergebnisse. Dies ist ein Fensterbefehl, kein Gegenstand, keine Fertigkeit oder Zielanwendung; Der tatsächliche Fokus hängt vom Fenstersystem ab.

<a name="uo-activatehandle-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-activatehandle-rückgabewert"></a>
### Rückgabewert

`void`. Der Aufruf fordert lediglich die Aktivierung des Fensters an; Es erkennt nicht an, dass das Fenstersystem es in den Vordergrund gebracht hat.

<a name="uo-activatehandle-verhalten"></a>
### Verhalten

- Der Client öffnet das Spielansichtsfenster über SDL. Der Befehl sendet kein Spielpaket und führt keine Aktion in der Welt aus. Ein minimiertes Fenster oder Einschränkungen des Fenstersystems können den tatsächlichen Fokus verhindern.
- RequireGameView erfordert Client.Game. Wenn das ClassicUO-Grafikfenster nicht geöffnet ist, löst Bridge InvalidOperationException aus. SDL_RaiseWindow fordert, dass ein vorhandenes Fenster geöffnet wird; Die Entscheidung über den Fokus bleibt dem Fenstersystem überlassen.

<a name="uo-activatehandle-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-activatehandle-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ActivateHandle");
UO.ActivateHandle();
```

<a name="uo-activatehandle-1-fordern-sie-an-dass-das-clientfenster-in-den-vordergrund-gebracht-wird---direktes-drehbuch"></a>
#### 1. Fordern Sie an, dass das Clientfenster in den Vordergrund gebracht wird. - direktes Drehbuch

**Parameter und Ablauf:**

- Fordern Sie an, dass das Clientfenster in den Vordergrund gebracht wird.

```csharp
UO.ActivateHandle();
```

<a name="uo-activatehandle-2-fordern-sie-keinen-fensterfokus-an-bevor-sie-eine-verbindung-zum-spiel-herstellen---skriptfunktion"></a>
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

<a name="uo-activatehandle-3-wickeln-sie-die-fensteraktion-in-eine-wiederverwendbare-prozedur-ein---skriptklasse"></a>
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
<a name="uo-activatehandle-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-activatehandle-uoactivatehandle--uoactivatehandle"></a>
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

---

<a name="uo-addfigure"></a>
## UO.AddFigure

[Українська](UO-Topic-client-ui#uo-addfigure) · [Русский](RU-UO-Topic-client-ui#uo-addfigure) · [English](EN-UO-Topic-client-ui#uo-addfigure) · [Deutsch](DE-UO-Topic-client-ui#uo-addfigure) · [Français](FR-UO-Topic-client-ui#uo-addfigure) · [Italiano](IT-UO-Topic-client-ui#uo-addfigure) · [Español](ES-UO-Topic-client-ui#uo-addfigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-addfigure) · [日本語](JA-UO-Topic-client-ui#uo-addfigure) · [한국어](KO-UO-Topic-client-ui#uo-addfigure)

<a name="uo-addfigure-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.AddFigure(object? figure);
```

Fügt der ClassicUO-Weltkarte eine lokale Figur hinzu und gibt ihre ID zurück. Die Zahl wird clientseitig gespeichert, der Spielserver wird nicht benachrichtigt.

<a name="uo-addfigure-parameter"></a>
### Parameter

<a name="uo-addfigure-rückgabewert"></a>
### Rückgabewert

`int` ist das positive ID der hinzugefügten Zahl. `0` wird zurückgegeben, wenn die Zahlendaten falsch sind oder die Karte das Hinzufügen verweigert. Übertragen Sie das empfangene ID an `UO.UpdateFigure` oder `UO.RemoveFigure`.

<a name="uo-addfigure-verhalten"></a>
### Verhalten

- Erstellt eine lokale Figur für `WorldMapGump`. Linie, Ellipse, Rechteck, Richtungspfeil und Text werden unterstützt. Die `fcWorld`-Koordinaten folgen der Kartentransformation und dem Maßstab; `fcScreen` werden relativ zum Kartenfenster gemessen. Die Formen für die ausgewählte Facette werden angezeigt.

Array-Format: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. `kind`: `0` Linie, `1` Ellipse, `2` Rechteck, `3` Richtungspfeil, `4` Text. `coord`: `0` world, `1` Bildschirm. `color` verwendet die Bytereihenfolge Delphi `TColor` (`0x00BBGGRR`). Bei einem Pfeil mit Weltkoordinaten und `x2=0,y2=0` ist der Startpunkt das aktuelle Zeichen. Aus Kompatibilitätsgründen werden die historischen Versionen `brushColor` und `brushStyle` übernommen; Die visuelle Schattierung garantiert keine vollständige Übereinstimmung mit Delphi.

Die Figur verbleibt in der Client-Sammlung, bis sie gelöscht/bereinigt wird oder der Prozess endet. Bei einem Facettenwechsel werden nur Figuren ausgeblendet, die zu einer anderen Facette gehören.
- Es werden mindestens 9 Felder akzeptiert. Fehlt worldNum, wird die aktuelle Karte verwendet; ohne Text wird ein leerer String genommen. Art ist beschränkt auf 0..4, Koordinate - 0..1; andere Bedeutungen geben 0. Negativ worldNum ermöglicht die Anzeige auf jeder Facette. Der ID-Zähler wird erhöht, bevor SetYokoMapFigure geprüft wird, sodass ein abgelehntes Stück eine Lücke in ID hinterlassen kann. Sammlung WorldMapGump statisch in Bearbeitung; Reguläre Skripte eines Managers verwenden einen gemeinsamen persistenten Laufzeitstatus.
- brushColor und brushStyle werden im Eintrag gespeichert, aber der aktuelle Renderer verwendet sie nicht. Die Linie und das Rechteck werden als Umriss gezeichnet; Die Ellipse besteht aus 32 Segmenten. Die Textsignatur wird nur für kind=4; andere Arten geben es nicht aus. Farbe gibt den Umriss im Format COLORREF 0x00BBGGRR an.

<a name="uo-addfigure-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-addfigure-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-addfigure-1-roter-umriss-eines-rechtecks-auf-der-spielkarte--direktes-skript"></a>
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

<a name="uo-addfigure-2-ein-pfeil-von-einem-charakter-zu-einem-punkt-auf-der-spielkarte--eine-skriptfunktion"></a>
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

<a name="uo-addfigure-3-erstellen-sie-eine-blaue-linie-zwischen-zwei-punkten-der-aktuellen-facette---skriptklasse"></a>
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
<a name="uo-addfigure-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-addfigure-uoaddfigurefigure--uoaddfigureany"></a>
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

---

<a name="uo-charprint"></a>
## UO.CharPrint

[Українська](UO-Topic-client-ui#uo-charprint) · [Русский](RU-UO-Topic-client-ui#uo-charprint) · [English](EN-UO-Topic-client-ui#uo-charprint) · [Deutsch](DE-UO-Topic-client-ui#uo-charprint) · [Français](FR-UO-Topic-client-ui#uo-charprint) · [Italiano](IT-UO-Topic-client-ui#uo-charprint) · [Español](ES-UO-Topic-client-ui#uo-charprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-charprint) · [日本語](JA-UO-Topic-client-ui#uo-charprint) · [한국어](KO-UO-Topic-client-ui#uo-charprint)

<a name="uo-charprint-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CharPrint(object? color, object? msg);
void UO.CharPrint(object? id, object? color, object? msg);
```

Erstellt eine nur für Sie sichtbare Inschrift über dem geladenen Objekt: zum Beispiel eine Markierung des ausgewählten Ziels oder eine Warnung über Ihrem Charakter. Dies ist weder die Rede des Charakters noch die Nachricht am unteren Rand des Spielfensters.

<a name="uo-charprint-parameter"></a>
### Parameter

- `id` ist die Seriennummer des Objekts, nicht graphic/type oder eine Koordinate. UO.CharPrint in der Form mit drei Argumenten versteht auch self, lasttarget und gespeicherte Objektnamen. Verwenden Sie für SenderID in UO.ClientPrintEx eine Zahl, z. B. UO.Hex2Int(UO.GetSerial("self")); String-Aliase werden dort nicht als Objekte aufgelöst.
- `color` ist UO hue, nicht RGB. Die niedrigstwertigen 16 Bits der Zahl werden genommen; 0x0044 ist ein Beispiel. -1 wird zu 0xFFFF und bedeutet nicht „jede Farbe“. Die Farbe ConColor wird hier nicht verwendet.

<a name="uo-charprint-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="uo-charprint-verhalten"></a>
### Verhalten

- Das Objekt muss in der geladenen Welt vorhanden sein und darf nicht gelöscht werden; Leerer Text oder fehlendes Ziel werden nicht gezeichnet. Der Befehl lädt das Objekt nicht vom Server herunter. Der Server und andere Spieler erhalten diese Nachricht nicht. Ohne das Spielfenster ist die Inschrift in der Welt nicht zu sehen; Es ist kein Ersatz für das Syslog des Managers.
- UO.CharPrint(color, msg) wählt seinen Charakter aus. UO.CharPrint(id, color, msg) wählt das angegebene Objekt aus. Beide Formulare verwenden die Schriftart 3. UO.ClientPrintEx erfordert alle vier Argumente in der Reihenfolge SenderID, Farbe, Schriftart, Text.
- Die Schriftartnummer ist UO, nicht die Punktgröße oder der Windows-Schriftartname. Die Anzahl ist auf den Bereich 0..255 beschränkt; Die Verfügbarkeit einer bestimmten Schriftart hängt von den Spieldateien ab. Im Beispiel ist 3 die normale Schriftartnummer.
- GetSerial gibt eine Hex-Zeichenfolge zurück. Hex2Int wandelt es in ein int um, bevor es mit der Zahl 0 verglichen wird; Die Zeichenfolge „0x00000000“ kann nicht als Zahl 0 überprüft werden.
- [UO.Print](DE-UO-Topic-client-ui#uo-print) · [UO.CharPrint](DE-UO-Topic-client-ui#uo-charprint) · [UO.ClientPrintEx](DE-UO-Topic-client-ui#uo-clientprintex) · [UO.AddToSystemJournalEx](DE-UO-Topic-journal#uo-addtosystemjournalex)

<a name="uo-charprint-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-charprint-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CharPrint");
UO.CharPrint(0x0044, "Ready");
```

<a name="uo-charprint-1-uocharprint--1--direktes-skript"></a>
#### 1. UO.CharPrint – 1 – direktes Skript

**Parameter und Ablauf:**

- Die erste Form CharPrint platziert „Ready“ über ihrem Zeichen. ClientPrintEx empfängt es serial über UO.Hex2Int(UO.GetSerial("self")) und übergibt die Schriftart explizit an 3. Die Aufschrift beinhaltet keinen Spielmodus.
- GetSerial gibt eine Hex-Zeichenfolge zurück. Hex2Int wandelt es in ein int um, bevor es mit der Zahl 0 verglichen wird; Die Zeichenfolge „0x00000000“ kann nicht als Zahl 0 überprüft werden.

```csharp
UO.CharPrint(0x0044, "Ready");
```

<a name="uo-charprint-2-uocharprint--2--skriptfunktion"></a>
#### 2. UO.CharPrint — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Ziel – serial des letzten Ziels. Null bedeutet, dass in diesem Beispiel niemand markiert werden kann. Ausgewähltes Ziel – nur lokale Signatur: Das Ziel wird nicht angegriffen und das aktive Serverziel wird nicht gefüllt.
- GetSerial gibt eine Hex-Zeichenfolge zurück. Hex2Int wandelt es in ein int um, bevor es mit der Zahl 0 verglichen wird; Die Zeichenfolge „0x00000000“ kann nicht als Zahl 0 überprüft werden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.CharPrint(target, 0x0044, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-charprint-3-uocharprint--3--szenarioklasse"></a>
#### 3. UO.CharPrint – 3 – Szenarioklasse

**Parameter und Ablauf:**

- ShowWeightWarning wird im Folgenden vollständig deklariert. Sie vergleicht das Gewicht mit einem positiven bekannten Grenzwert und überschreibt ihre Figur nur, wenn sie überlastet ist; wirft nichts weg. Convert.ToString wandelt die Gewichtung in Text um.
- GetSerial gibt eine Hex-Zeichenfolge zurück. Hex2Int wandelt es in ein int um, bevor es mit der Zahl 0 verglichen wird; Die Zeichenfolge „0x00000000“ kann nicht als Zahl 0 überprüft werden.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.CharPrint(UO.Hex2Int(UO.GetSerial("self")), 0x0044, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-charprint-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-charprint-uocharprintcolor-msg--uocharprintintegerstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(Integer,String)`

**Parameter:** `color` (Integer/String), `msg` (String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](DE-Runtime-Helpers-4#helper-4166d51365284e2d).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](DE-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, color, msg)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```

<a name="uo-charprint-uocharprintcolor-msg--uocharprintstringstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(String,String)`

**Parameter:** `color` (Integer/String), `msg` (String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](DE-Runtime-Helpers-E#helper-e6466a2cd818449b).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](DE-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(bridge.Self, NumberConversions.ToInt(color), msg)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(color)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```

<a name="uo-charprint-uocharprintid-color-msg--uocharprintanyanyany"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Any,Any,Any)`

**Parameter:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](DE-Runtime-Helpers-2#helper-23b284b581d4eff4).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](DE-Runtime-Helpers-C#helper-c6b2d2eeab816add): `CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg) 

            => CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg);
```

<a name="uo-charprint-uocharprintid-color-msg--uocharprintintegerintegerstring"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Integer,Integer,String)`

**Parameter:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](DE-Runtime-Helpers-C#helper-c6b2d2eeab816add).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint`](DE-Runtime-Helpers-C#helper-cc35463a1ff678fd): `bridge.CharPrint(id, color, msg)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => bridge.CharPrint(id, color, msg);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-circletrans"></a>
## UO.CircleTrans

[Українська](UO-Topic-client-ui#uo-circletrans) · [Русский](RU-UO-Topic-client-ui#uo-circletrans) · [English](EN-UO-Topic-client-ui#uo-circletrans) · [Deutsch](DE-UO-Topic-client-ui#uo-circletrans) · [Français](FR-UO-Topic-client-ui#uo-circletrans) · [Italiano](IT-UO-Topic-client-ui#uo-circletrans) · [Español](ES-UO-Topic-client-ui#uo-circletrans) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-circletrans) · [日本語](JA-UO-Topic-client-ui#uo-circletrans) · [한국어](KO-UO-Topic-client-ui#uo-circletrans)

<a name="uo-circletrans-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? enabled);
```

Liest oder ändert die Transparenzkreiseinstellung des aktiven Profils.

<a name="uo-circletrans-parameter"></a>
### Parameter

- `enabled` - int: 0 deaktiviert, jeder Wert ungleich Null aktiviert. Ohne Argument ist die Einstellung schreibgeschützt.

<a name="uo-circletrans-rückgabewert"></a>
### Rückgabewert

Ohne Argument int 1/0; Das Formular mit einem Argument gibt null zurück.

<a name="uo-circletrans-verhalten"></a>
### Verhalten

- Das Lesen ohne Profil ergibt 0. Ein Eintrag ohne Profil gibt einen Fehler aus; Wenn ein Profil vorhanden ist, ändert sich UseCircleOfTransparency und speichert das Profil. Dies ist eine visuelle Anpassung des Clients.

<a name="uo-circletrans-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-circletrans-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.CircleTrans();
UO.Print("CircleTrans: " + Convert.ToString(result));
```

<a name="uo-circletrans-1-leseeinstellung--direktskript"></a>
#### 1. Leseeinstellung – Direktskript

**Parameter und Ablauf:**

- Das Lesen verändert das Profil nicht.

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

<a name="uo-circletrans-2-transparenz-aktivieren--skriptfunktion"></a>
#### 2. Transparenz aktivieren – Skriptfunktion

**Parameter und Ablauf:**

- Bei der Aufnahme bleibt der Transparenzkreis eingeschaltet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CircleTrans(1);
    return null;
}
```

<a name="uo-circletrans-3-vorherigen-wert-wiederherstellen--skriptklasse"></a>
#### 3. Vorherigen Wert wiederherstellen – Skriptklasse

**Parameter und Ablauf:**

- Das gespeicherte Flag wird nach einer vorübergehenden Änderung der Einstellung wiederhergestellt.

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
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-circletrans-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-circletrans-uocircletrans--uocircletrans"></a>
#### `UO.CircleTrans()` — `UO.CircleTrans()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](DE-Runtime-Helpers-E#helper-e00f11bc787f52de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](DE-Runtime-Helpers-F#helper-f82f7b8c0202ae8a): `bridge.CircleTrans()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```

<a name="uo-circletrans-uocircletransenabled--uocircletransinteger"></a>
#### `UO.CircleTrans(enabled)` — `UO.CircleTrans(Integer)`

**Parameter:** `enabled` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](DE-Runtime-Helpers-D#helper-d60653e1e790917d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](DE-Runtime-Helpers-5#helper-5f9c3819d88f5ee7): `bridge.CircleTrans(enabled)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearfigures"></a>
## UO.ClearFigures

[Українська](UO-Topic-client-ui#uo-clearfigures) · [Русский](RU-UO-Topic-client-ui#uo-clearfigures) · [English](EN-UO-Topic-client-ui#uo-clearfigures) · [Deutsch](DE-UO-Topic-client-ui#uo-clearfigures) · [Français](FR-UO-Topic-client-ui#uo-clearfigures) · [Italiano](IT-UO-Topic-client-ui#uo-clearfigures) · [Español](ES-UO-Topic-client-ui#uo-clearfigures) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clearfigures) · [日本語](JA-UO-Topic-client-ui#uo-clearfigures) · [한국어](KO-UO-Topic-client-ui#uo-clearfigures)

<a name="uo-clearfigures-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClearFigures();
```

Löscht alle benutzerdefinierten Kartenformen und ihre Laufzeiteinträge.

<a name="uo-clearfigures-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-clearfigures-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-clearfigures-verhalten"></a>
### Verhalten

- Löscht WorldMapGump.ClearYokoMapFigures und Status.MapFigures. Die Basiskarte und UserStatics werden nicht verändert.
- ClearYokoMapFigures löscht die laufende statische Sammlung von WorldMapGump, dann löscht der Befehl MapFigures aus seinem Laufzeitstatus. Dieser Bereinigungsbereich wird durch die gesamte Clientsammlung bestimmt, nicht nur durch den Namen des aufrufenden Skripts.
- Reguläre benutzerdefinierte Kartenbeschriftungen (userMarkers.usr) bleiben erhalten.

<a name="uo-clearfigures-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clearfigures-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClearFigures");
UO.ClearFigures();
```

<a name="uo-clearfigures-1-status-löschen--direktes-skript"></a>
#### 1. Status löschen – direktes Skript

**Parameter und Ablauf:**

- Löscht alle benutzerdefinierten Kartenformen und ihre Laufzeiteinträge.

```csharp
UO.ClearFigures();
```

<a name="uo-clearfigures-2-nach-dem-setup-löschen--skriptfunktion"></a>
#### 2. Nach dem Setup löschen – Skriptfunktion

**Parameter und Ablauf:**

- Erstellen Sie eine lokale Form für die aktuelle Karte und löschen Sie dann alle benutzerdefinierten Formen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
    return null;
}
```

<a name="uo-clearfigures-3-re-purge--skriptklasse"></a>
#### 3. Re-Purge – Skriptklasse

**Parameter und Ablauf:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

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
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearfigures-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-clearfigures-uoclearfigures--uoclearfigures"></a>
#### `UO.ClearFigures()` — `UO.ClearFigures()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-c03cec55412ccfa2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`](DE-Runtime-Helpers-D#helper-d8671edf399a1709): `bridge.ClearMapFigures()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clearfigures":

                    bridge.ClearMapFigures();

                    state.MapFigures.Clear();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearinfowindow"></a>
## UO.ClearInfoWindow

[Українська](UO-Topic-client-ui#uo-clearinfowindow) · [Русский](RU-UO-Topic-client-ui#uo-clearinfowindow) · [English](EN-UO-Topic-client-ui#uo-clearinfowindow) · [Deutsch](DE-UO-Topic-client-ui#uo-clearinfowindow) · [Français](FR-UO-Topic-client-ui#uo-clearinfowindow) · [Italiano](IT-UO-Topic-client-ui#uo-clearinfowindow) · [Español](ES-UO-Topic-client-ui#uo-clearinfowindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clearinfowindow) · [日本語](JA-UO-Topic-client-ui#uo-clearinfowindow) · [한국어](KO-UO-Topic-client-ui#uo-clearinfowindow)

<a name="uo-clearinfowindow-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClearInfoWindow();
```

Löscht die Zeilen des Client-Textfensters.

<a name="uo-clearinfowindow-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-clearinfowindow-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-clearinfowindow-verhalten"></a>
### Verhalten

- TextClear löscht den Puffer; Wenn das Fenster geöffnet war, wird es mit leerem Inhalt aktualisiert. Das Fenster schließt sich nicht unbedingt.

<a name="uo-clearinfowindow-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clearinfowindow-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClearInfoWindow");
UO.ClearInfoWindow();
```

<a name="uo-clearinfowindow-1-status-löschen--direktes-skript"></a>
#### 1. Status löschen – direktes Skript

**Parameter und Ablauf:**

- Löscht die Zeilen des Client-Textfensters.

```csharp
UO.ClearInfoWindow();
```

<a name="uo-clearinfowindow-2-nach-dem-setup-löschen--skriptfunktion"></a>
#### 2. Nach dem Setup löschen – Skriptfunktion

**Parameter und Ablauf:**

- Löschen Sie eine zuvor hinzugefügte Textfensterzeile.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

<a name="uo-clearinfowindow-3-re-purge--skriptklasse"></a>
#### 3. Re-Purge – Skriptklasse

**Parameter und Ablauf:**

- Das Löschen eines leeren Satzes ist akzeptabel und erstellt keine neue Einstellung.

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
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearinfowindow-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-clearinfowindow-uoclearinfowindow--uoclearinfowindow"></a>
#### `UO.ClearInfoWindow()` — `UO.ClearInfoWindow()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-7b60ca5d159440b4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](DE-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clienthide"></a>
## UO.ClientHide

[Українська](UO-Topic-client-ui#uo-clienthide) · [Русский](RU-UO-Topic-client-ui#uo-clienthide) · [English](EN-UO-Topic-client-ui#uo-clienthide) · [Deutsch](DE-UO-Topic-client-ui#uo-clienthide) · [Français](FR-UO-Topic-client-ui#uo-clienthide) · [Italiano](IT-UO-Topic-client-ui#uo-clienthide) · [Español](ES-UO-Topic-client-ui#uo-clienthide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clienthide) · [日本語](JA-UO-Topic-client-ui#uo-clienthide) · [한국어](KO-UO-Topic-client-ui#uo-clienthide)

<a name="uo-clienthide-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ClientHide(object? objID);
```

Versteckt serial einen geladenen Gegenstand oder einen anderen Charakter nur in der ClassicUO-Anzeige, einschließlich Containern, Papierpuppen und ausgerüsteten Gegenständen.

<a name="uo-clienthide-parameter"></a>
### Parameter

- `objID` – Seriennummer des spezifischen geladenen Objekts: int oder Hexadezimal-/Dezimalzeichenfolge. Dies ist nicht graphic/type. Für einen gespeicherten Namen verwenden Sie GetSerial(Name). Der Parameter ist erforderlich; der Anblick erscheint nicht.

<a name="uo-clienthide-rückgabewert"></a>
### Rückgabewert

int 1 nach der Übertragung des Bridge-Befehls. Das historische Ergebnis bestätigt nicht das Vorhandensein des Objekts: Selbst für ein unbekanntes serial oder self gibt die Brücke einen Fehler aus und die Laufzeit gibt 1 zurück. Verwenden Sie diesen Wert nicht als Test für das erfolgreiche Ausblenden. Die Kompatibilitätsmetadaten zeigen object?.

<a name="uo-clienthide-verhalten"></a>
### Verhalten

- Es ist genau ein Argument erforderlich. Um mit der Maus auszuwählen, verwenden Sie UO.Hide().
- Hide(serial) wirkt sofort auf ein bekanntes geladenes Objekt. Übergeben Sie serial eines bestimmten Stapels/Gegenstands anstelle von graphic/type. Der ausgewählte Stapel wird unabhängig von der Menge vollständig ausgeblendet.
- Der Artikel bleibt im Container: Menge, Eigentümer, Inhalt und Serverstatus ändern sich nicht. FindType/GetContent kann es immer noch finden. Beim Verstecken handelt es sich nicht um einen Suchfilter, eine Übertragung, ein Löschen, eine Fähigkeit zum Verstecken oder eine serverseitige Unsichtbarkeit.
- Der normale Container, das Handelsfenster und das Beutegitter zeichnen den versteckten Gegenstand nicht und akzeptieren keine Klicks/Ziehungen darauf. Das Flag bleibt bestehen, wenn das Fenster neu erstellt und erneut geöffnet wird, während dasselbe geladene Objekt verwendet wird.
- Der ausgerüstete Gegenstand verschwindet von der Paperdoll, vom kleinen Slot und vom Charakterbild. Es bleibt ausgerüstet: Die Ebene, die Panzerung und der Status auf dem Server ändern sich nicht. Das versteckte Gewand überlappt nicht mehr die Unterwäsche. Das Charakterbild im Manager wird mit demselben Flag aktualisiert; Die Liste der tatsächlichen Geräte bleibt verfügbar.
- Hide verbirgt seinen eigenen Charakter, sein Land und seine Statik nicht. Das nicht vorhandene serial gibt eine Nachricht. Durch das Ausblenden der Tasche selbst wird weder das bereits geöffnete Inhaltsfenster geschlossen, noch werden automatisch alle darin enthaltenen Artikel ausgeblendet.
- Im aktuellen API gibt es keinen separaten Befehl zum Einblenden. Das Ausblenden gehört zur geladenen Objektinstanz: Wenn Sie sie aus der Client-Welt entfernen und erneut laden (z. B. beim erneuten Verbinden), wird das Flag zurückgesetzt. Das einfache Schließen/Öffnen einer Truhe ist keine garantierte Möglichkeit, einen Artikel zurückzugeben.

<a name="uo-clienthide-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clienthide-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ClientHide(0x40001234);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clienthide-1-element-durch-bekanntes-id-ausblenden--direktes-skript"></a>
#### 1. Element durch bekanntes ID ausblenden – direktes Skript

**Parameter und Ablauf:**

- ObjID ist ein bestimmtes Element, nicht sein type. Es verschwindet von der Anzeige und verbleibt in seinem Behälter.

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienthide-2-gefundenen-stapel-ausblenden--skriptfunktion"></a>
#### 2. Gefundenen Stapel ausblenden – Skriptfunktion

**Parameter und Ablauf:**

- FindType sucht nach graphic 0x0EED einer beliebigen Farbe in backpack. Das zurückgegebene serial wird an ClientHide übertragen; Der gesamte Stapel ist vollständig ausgeblendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienthide-3-benanntes-objekt-verwenden--skriptklasse"></a>
#### 3. Benanntes Objekt verwenden – Skriptklasse

**Parameter und Ablauf:**

- GetSerial löst den zuvor gespeicherten Dekorationsnamen auf. Der Artikel muss zunächst geladen werden, beispielsweise durch Öffnen seines Behälters.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clienthide-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-clienthide-uoclienthideobjid--uoclienthideany"></a>
#### `UO.ClientHide(objID)` — `UO.ClientHide(Any)`

**Parameter:** `objID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-7c38c5d10758ead5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](DE-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientmarkchar"></a>
## UO.ClientMarkChar

[Українська](UO-Topic-client-ui#uo-clientmarkchar) · [Русский](RU-UO-Topic-client-ui#uo-clientmarkchar) · [English](EN-UO-Topic-client-ui#uo-clientmarkchar) · [Deutsch](DE-UO-Topic-client-ui#uo-clientmarkchar) · [Français](FR-UO-Topic-client-ui#uo-clientmarkchar) · [Italiano](IT-UO-Topic-client-ui#uo-clientmarkchar) · [Español](ES-UO-Topic-client-ui#uo-clientmarkchar) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientmarkchar) · [日本語](JA-UO-Topic-client-ui#uo-clientmarkchar) · [한국어](KO-UO-Topic-client-ui#uo-clientmarkchar)

<a name="uo-clientmarkchar-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClientMarkChar(object? actionIndex, object? id);
```

Aktualisiert die Client-Beschriftungen LastTarget und/oder LastAttack.

<a name="uo-clientmarkchar-parameter"></a>
### Parameter

- `actionIndex` - int: 1 - LastTarget; 2 - LastAttack; 3 – beides. Andere Werte geben einen Fehler aus.
- `id` – Seriennummer des Objekts oder unterstützter Name von self/backpack/lasttarget/saved object; Numerische Zeichenfolgen und 0x-Zeichenfolgen werden zur Laufzeit aufgelöst.

<a name="uo-clientmarkchar-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-clientmarkchar-verhalten"></a>
### Verhalten

- ClientMarkChar modifiziert gespeicherte Ziele, ohne einen Angriff zu senden oder auf das Serverziel zu reagieren. Nachfolgende Befehle können die neue Bezeichnung verwenden.

<a name="uo-clientmarkchar-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clientmarkchar-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClientMarkChar");
UO.ClientMarkChar(1, "self");
```

<a name="uo-clientmarkchar-1-update-lasttarget--direktes-skript"></a>
#### 1. Update LastTarget – direktes Skript

**Parameter und Ablauf:**

- Das gespeicherte Ziel wird zu Ihrem eigenen Charakter.

```csharp
UO.ClientMarkChar(1,"self");
```

<a name="uo-clientmarkchar-2-aktualisieren-sie-beide-beschriftungen--skriptfunktion"></a>
#### 2. Aktualisieren Sie beide Beschriftungen – Skriptfunktion

**Parameter und Ablauf:**

- Letzteres Ziel wird für beide Client-Tags verwendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientmarkchar-3-falsche-aktion--skriptklasse"></a>
#### 3. Falsche Aktion – Skriptklasse

**Parameter und Ablauf:**

- Null ist nicht Teil des Aktionssatzes und führt zu einer Fehlermeldung.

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
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientmarkchar-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-clientmarkchar-uoclientmarkcharactionindex-id--uoclientmarkcharanyany"></a>
#### `UO.ClientMarkChar(actionIndex, id)` — `UO.ClientMarkChar(Any,Any)`

**Parameter:** `actionIndex` (Any), `id` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ClientMarkChar`](DE-Runtime-Helpers-C#helper-c93867236dc9ea37).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`](DE-Runtime-Helpers-3#helper-385eb9360b147d46): `bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(actionIndex)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)

            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprint"></a>
## UO.ClientPrint

[Українська](UO-Topic-client-ui#uo-clientprint) · [Русский](RU-UO-Topic-client-ui#uo-clientprint) · [English](EN-UO-Topic-client-ui#uo-clientprint) · [Deutsch](DE-UO-Topic-client-ui#uo-clientprint) · [Français](FR-UO-Topic-client-ui#uo-clientprint) · [Italiano](IT-UO-Topic-client-ui#uo-clientprint) · [Español](ES-UO-Topic-client-ui#uo-clientprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientprint) · [日本語](JA-UO-Topic-client-ui#uo-clientprint) · [한국어](KO-UO-Topic-client-ui#uo-clientprint)

<a name="uo-clientprint-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClientPrint(object? text);
```

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.

<a name="uo-clientprint-parameter"></a>
### Parameter

<a name="uo-clientprint-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="uo-clientprint-verhalten"></a>
### Verhalten

- Die Nachricht wird im unteren linken Bereich des Spielfensters und im lokalen Protokoll angezeigt. Eine Kopie ist im Ausgang IDE verfügbar. Aktivieren Sie im allgemeinen Protokoll des Managers den Skriptnachrichtenfilter: Der Eintrag ist ohne das Spielfenster verfügbar. Der Nachrichtenfilter des Serversystems wählt solche Datensätze nicht aus. Das Netzwerk-Sprachpaket wird nicht gesendet. Für die Inschrift über dem Kopf steht UO.CharPrint.
- `UO.Print` fügt einen neuen Eintrag zum Spielnachrichtenprotokoll hinzu: Lesen oder speichern Sie zuerst die gewünschte Suchzeichenfolge/das gewünschte Suchergebnis und zeichnen Sie dann die Diagnosemeldung auf. Zeichnen Sie in einer schnellen Schleife Nachrichten auf, wenn Änderungen auftreten, und nicht bei jeder Iteration.
- Die Farbe der Systemmeldungen dieser Skriptlaufzeit wird verwendet: zunächst 0x0440, geändert UO.ConColor. Dies ist ein lokaler Eintrag; Der Befehlsname bedeutet nicht, dass er an den Server gesendet wird.
- [UO.Print](DE-UO-Topic-client-ui#uo-print) · [UO.CharPrint](DE-UO-Topic-client-ui#uo-charprint) · [UO.Say](DE-UO-Topic-speech-chat#uo-say) · [UO.ConColor](DE-UO-Topic-client-ui#uo-concolor)

<a name="uo-clientprint-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clientprint-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung und hat keinen Rückgabewert (`void`). Der Meldungstext steht direkt im Aufruf.

```csharp
UO.ClientPrint("Hello from C#");
```

<a name="uo-clientprint-1-kurzbericht--direktes-drehbuch"></a>
#### 1. Kurzbericht – direktes Drehbuch

**Parameter und Ablauf:**

- verarbeitet=12 — Demo-Anzahl der bereits verarbeiteten Elemente. Convert.ToString wandelt es in einen String um. In diesem Beispiel wird nur eine Zahl gemeldet. Die Objekte selbst werden nicht übertragen.

```csharp
var processed = 12;
UO.ClientPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-clientprint-2-überlastungswarnung--skriptfunktion"></a>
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
        UO.ClientPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprint-3-nur-gewichtungsänderungen-melden--skriptklasse"></a>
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
            UO.ClientPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprint-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-clientprint-uoclientprinttext--uoclientprintany"></a>
#### `UO.ClientPrint(text)` — `UO.ClientPrint(Any)`

**Parameter:** `text` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#helper-fb3378221a657d3f).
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

---

<a name="uo-clientprintex"></a>
## UO.ClientPrintEx

[Українська](UO-Topic-client-ui#uo-clientprintex) · [Русский](RU-UO-Topic-client-ui#uo-clientprintex) · [English](EN-UO-Topic-client-ui#uo-clientprintex) · [Deutsch](DE-UO-Topic-client-ui#uo-clientprintex) · [Français](FR-UO-Topic-client-ui#uo-clientprintex) · [Italiano](IT-UO-Topic-client-ui#uo-clientprintex) · [Español](ES-UO-Topic-client-ui#uo-clientprintex) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientprintex) · [日本語](JA-UO-Topic-client-ui#uo-clientprintex) · [한국어](KO-UO-Topic-client-ui#uo-clientprintex)

<a name="uo-clientprintex-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ClientPrintEx(object? senderID, object? color, object? font, object? text);
```

Erstellt eine nur für Sie sichtbare Inschrift über dem geladenen Objekt: zum Beispiel eine Markierung des ausgewählten Ziels oder eine Warnung über Ihrem Charakter. Dies ist weder die Rede des Charakters noch die Nachricht am unteren Rand des Spielfensters.

<a name="uo-clientprintex-parameter"></a>
### Parameter

- `senderID` ist die Seriennummer des Objekts, nicht graphic/type oder eine Koordinate. UO.CharPrint in der Form mit drei Argumenten versteht auch self, lasttarget und gespeicherte Objektnamen. Verwenden Sie für SenderID in UO.ClientPrintEx eine Zahl, z. B. UO.Hex2Int(UO.GetSerial("self")); String-Aliase werden dort nicht als Objekte aufgelöst.
- `color` ist UO hue, nicht RGB. Die niedrigstwertigen 16 Bits der Zahl werden genommen; 0x0044 ist ein Beispiel. -1 wird zu 0xFFFF und bedeutet nicht „jede Farbe“. Die Farbe ConColor wird hier nicht verwendet.
- `font` – Schriftartnummer UO, nicht die Punktgröße oder der Windows-Schriftartname. Die Anzahl ist auf den Bereich 0..255 beschränkt; Die Verfügbarkeit einer bestimmten Schriftart hängt von den Spieldateien ab. Im Beispiel ist 3 die normale Schriftartnummer.

<a name="uo-clientprintex-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="uo-clientprintex-verhalten"></a>
### Verhalten

- Das Objekt muss in der geladenen Welt vorhanden sein und darf nicht gelöscht werden; Leerer Text oder fehlendes Ziel werden nicht gezeichnet. Der Befehl lädt das Objekt nicht vom Server herunter. Der Server und andere Spieler erhalten diese Nachricht nicht. Ohne das Spielfenster ist die Inschrift in der Welt nicht zu sehen; Es ist kein Ersatz für das Syslog des Managers.
- UO.CharPrint(color, msg) wählt seinen Charakter aus. UO.CharPrint(id, color, msg) wählt das angegebene Objekt aus. Beide Formulare verwenden die Schriftart 3. UO.ClientPrintEx erfordert alle vier Argumente in der Reihenfolge SenderID, Farbe, Schriftart, Text.
- Die Schriftartnummer ist UO, nicht die Punktgröße oder der Windows-Schriftartname. Die Anzahl ist auf den Bereich 0..255 beschränkt; Die Verfügbarkeit einer bestimmten Schriftart hängt von den Spieldateien ab. Im Beispiel ist 3 die normale Schriftartnummer.
- GetSerial gibt eine Hex-Zeichenfolge zurück. Hex2Int wandelt es in ein int um, bevor es mit der Zahl 0 verglichen wird; Die Zeichenfolge „0x00000000“ kann nicht als Zahl 0 überprüft werden.
- [UO.Print](DE-UO-Topic-client-ui#uo-print) · [UO.CharPrint](DE-UO-Topic-client-ui#uo-charprint) · [UO.ClientPrintEx](DE-UO-Topic-client-ui#uo-clientprintex) · [UO.AddToSystemJournalEx](DE-UO-Topic-journal#uo-addtosystemjournalex)

<a name="uo-clientprintex-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-clientprintex-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ClientPrintEx");
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="uo-clientprintex-1-uoclientprintex--1--direktes-skript"></a>
#### 1. UO.ClientPrintEx – 1 – direktes Skript

**Parameter und Ablauf:**

- Die erste Form CharPrint platziert „Ready“ über ihrem Zeichen. ClientPrintEx empfängt es serial über UO.Hex2Int(UO.GetSerial("self")) und übergibt die Schriftart explizit an 3. Die Aufschrift beinhaltet keinen Spielmodus.
- GetSerial gibt eine Hex-Zeichenfolge zurück. Hex2Int wandelt es in ein int um, bevor es mit der Zahl 0 verglichen wird; Die Zeichenfolge „0x00000000“ kann nicht als Zahl 0 überprüft werden.

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="uo-clientprintex-2-uoclientprintex--2--skriptfunktion"></a>
#### 2. UO.ClientPrintEx — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Ziel – serial des letzten Ziels. Null bedeutet, dass in diesem Beispiel niemand markiert werden kann. Ausgewähltes Ziel – nur lokale Signatur: Das Ziel wird nicht angegriffen und das aktive Serverziel wird nicht gefüllt.
- GetSerial gibt eine Hex-Zeichenfolge zurück. Hex2Int wandelt es in ein int um, bevor es mit der Zahl 0 verglichen wird; Die Zeichenfolge „0x00000000“ kann nicht als Zahl 0 überprüft werden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprintex-3-uoclientprintex--3--szenarioklasse"></a>
#### 3. UO.ClientPrintEx – 3 – Szenarioklasse

**Parameter und Ablauf:**

- ShowWeightWarning wird im Folgenden vollständig deklariert. Sie vergleicht das Gewicht mit einem positiven bekannten Grenzwert und überschreibt ihre Figur nur, wenn sie überlastet ist; wirft nichts weg. Convert.ToString wandelt die Gewichtung in Text um.
- GetSerial gibt eine Hex-Zeichenfolge zurück. Hex2Int wandelt es in ein int um, bevor es mit der Zahl 0 verglichen wird; Die Zeichenfolge „0x00000000“ kann nicht als Zahl 0 überprüft werden.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprintex-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-clientprintex-uoclientprintexsenderid-color-font-text--uoclientprintexanyanyanyany"></a>
#### `UO.ClientPrintEx(senderID, color, font, text)` — `UO.ClientPrintEx(Any,Any,Any,Any)`

**Parameter:** `senderID` (Any), `color` (Any), `font` (Any), `text` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-70cefee220f133ae).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](DE-Runtime-Helpers-B#helper-bbd923faacaec229): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(3)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closeclientuiwindow"></a>
## UO.CloseClientUIWindow

[Українська](UO-Topic-client-ui#uo-closeclientuiwindow) · [Русский](RU-UO-Topic-client-ui#uo-closeclientuiwindow) · [English](EN-UO-Topic-client-ui#uo-closeclientuiwindow) · [Deutsch](DE-UO-Topic-client-ui#uo-closeclientuiwindow) · [Français](FR-UO-Topic-client-ui#uo-closeclientuiwindow) · [Italiano](IT-UO-Topic-client-ui#uo-closeclientuiwindow) · [Español](ES-UO-Topic-client-ui#uo-closeclientuiwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closeclientuiwindow) · [日本語](JA-UO-Topic-client-ui#uo-closeclientuiwindow) · [한국어](KO-UO-Topic-client-ui#uo-closeclientuiwindow)

<a name="uo-closeclientuiwindow-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CloseClientUIWindow(object? uiWindowType, object? id);
```

Schließt das lokale Clientfenster des angegebenen Typs für ein bestimmtes Objekt. Sie können beispielsweise die Papierpuppe des Charakters, seinen Status oder das Rucksackfenster entfernen. Der Befehl schließt den Spielclient nicht und reagiert nicht auf Server-Gump-Schaltflächen.

<a name="uo-closeclientuiwindow-parameter"></a>
### Parameter

- `uiWindowType` – Obligatorischer numerischer Fenstercode: 0 – Paperdoll (Ausrüstung), 1 – Charakterstatus, 2 – Profil, 3 – Container. Dies ist eine separate Liste mit vier Codes, nicht graphic/type Body und nicht ID Server Gump. Andere Nummern finden das Fenster nicht.
- `id` – Seriennummer des Objekts, zu dem das Fenster gehört: self/serial Zeichen für die Typen 0..2, backpack/serial Container für den Typ 3. Akzeptiert eine Zahl, eine Hexadezimalzeichenfolge oder einen auflösbaren Objektalias. Dies ist nicht die Fensternummer in der Liste InfoGumps. Ein unbekannter Objektalias wird in 0 umgewandelt.

<a name="uo-closeclientuiwindow-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Der Aufruf wird in eine separate Zeile geschrieben, ohne var result = und ohne if UO.CloseClientUIWindow(...). Wenn kein passendes offenes Fenster vorhanden ist, passiert nichts; Der Befehl gibt nicht true/false zurück.

<a name="uo-closeclientuiwindow-verhalten"></a>
### Verhalten

- Beide Parameter sind erforderlich. Es werden sowohl die Fensterklasse als auch LocalSerial verglichen. Das Aufrufen mit (3, self) bedeutet nicht Rucksack: Der Rucksack erfordert backpack.
- Bypass betrifft offene, noch nicht zerstörte Fenster dieses Typs/serial; Alle passenden Fenster im Spielthread werden geschlossen. Die restlichen Fenster bleiben geöffnet.
- Die Schnittstelle wird geschlossen, Gegenstände werden nicht aus dem Container entfernt und der Charakter verschwindet nicht aus der Welt. Man kann es getrost wiederholen: Wenn das Fenster bereits geschlossen ist, gibt es keine Übereinstimmung.
- Für serverseitige Dialoge studieren Sie [UO.CloseSimpleGump](DE-UO-Topic-client-ui#uo-closesimplegump) und [UO.NumGumpButton](DE-UO-Topic-gumps#uo-numgumpbutton); die Codes 0..3 dieses Befehls gelten dort nicht.

<a name="uo-closeclientuiwindow-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-closeclientuiwindow-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CloseClientUIWindow");
UO.CloseClientUIWindow(0, "self");
```

<a name="uo-closeclientuiwindow-1-entfernen-sie-ihre-papierpuppe--direktes-skript"></a>
#### 1. Entfernen Sie Ihre Papierpuppe – direktes Skript

**Parameter und Ablauf:**

- Nur das Fenster für die Ausrüstung deines Charakters schließt sich; Sein Status, sein Profil und sein Rucksack bleiben separate Fenster.

```csharp
UO.CloseClientUIWindow(0, "self");
```

<a name="uo-closeclientuiwindow-2-schließen-sie-das-rucksackfenster-nachdem-sie-mit-dingen-gearbeitet-haben--skriptfunktion"></a>
#### 2. Schließen Sie das Rucksackfenster, nachdem Sie mit Dingen gearbeitet haben – Skriptfunktion

**Parameter und Ablauf:**

- Wenn der Rucksack nicht geöffnet wurde, ändert die Aktion nichts. Dieser Befehl verschiebt keine Elemente und gibt kein Ergebnis zurück.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeclientuiwindow-3-entfernen-sie-den-status-und-das-profil-der-ausgewählten-charakter-szenarioklasse"></a>
#### 3. Entfernen Sie den Status und das Profil der ausgewählten Charakter-Szenarioklasse

**Parameter und Ablauf:**

- 1 – Status, 2 – Profil. Die ID ist serial des ausgewählten mobile. ASC(text,0) analysiert hier die Zeichenfolge serial in eine Zahl mit einem Ersatz 0. Das Benutzerverfahren verspricht nichts über das Vorhandensein eines Fensters; beide Anrufe haben Unit.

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
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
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
<a name="uo-closeclientuiwindow-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-closeclientuiwindow-uocloseclientuiwindowuiwindowtype-id--uocloseclientuiwindowanyany"></a>
#### `UO.CloseClientUIWindow(uiWindowType, id)` — `UO.CloseClientUIWindow(Any,Any)`

**Parameter:** `uiWindowType` (Any), `id` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#helper-90ee0776a55f40f1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`](DE-Runtime-Helpers-6#helper-6b064fd7a70d83c1): `bridge.CloseClientWindow(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "closeclientuiwindow": bridge.CloseClientWindow(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closehandle"></a>
## UO.CloseHandle

[Українська](UO-Topic-client-ui#uo-closehandle) · [Русский](RU-UO-Topic-client-ui#uo-closehandle) · [English](EN-UO-Topic-client-ui#uo-closehandle) · [Deutsch](DE-UO-Topic-client-ui#uo-closehandle) · [Français](FR-UO-Topic-client-ui#uo-closehandle) · [Italiano](IT-UO-Topic-client-ui#uo-closehandle) · [Español](ES-UO-Topic-client-ui#uo-closehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closehandle) · [日本語](JA-UO-Topic-client-ui#uo-closehandle) · [한국어](KO-UO-Topic-client-ui#uo-closehandle)

<a name="uo-closehandle-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CloseHandle();
```

Fordert die aktuelle Clientanwendung zum Beenden über Client.Game.Exit auf.

<a name="uo-closehandle-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-closehandle-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-closehandle-verhalten"></a>
### Verhalten

- CloseUO wird an dieselbe Bridge gesendet.CloseHandle. Exit wird im Spielthread ausgeführt; Wenn Client.Game fehlt, gibt es keine Aktion. Der Befehl ist kein Herunterfahren eines separaten Gumps.

<a name="uo-closehandle-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-closehandle-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CloseHandle");
UO.CloseHandle();
```

<a name="uo-closehandle-1-client-beenden--direktes-skript"></a>
#### 1. Client beenden – Direktes Skript

**Parameter und Ablauf:**

- Der Aufruf fordert die Beendigung der Clientanwendung an.

```csharp
UO.CloseHandle();
```

<a name="uo-closehandle-2-explizite-beendigungsbedingung--skriptfunktion"></a>
#### 2. Explizite Beendigungsbedingung – Skriptfunktion

**Parameter und Ablauf:**

- Das Beispiel zeigt einen kontrollierten Zustand; Der Wert 0 hält den Client geöffnet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closehandle-3-abschlussprozedur--skriptklasse"></a>
#### 3. Abschlussprozedur – Skriptklasse

**Parameter und Ablauf:**

- Ein vollständig deklarierter Helfer ermöglicht die explizite Exit-Aktivierung.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseHandle();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closehandle-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-closehandle-uoclosehandle--uoclosehandle"></a>
#### `UO.CloseHandle()` — `UO.CloseHandle()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.CloseHandle`](DE-Runtime-Helpers-C#helper-cd31cbfe4370e6c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](DE-Runtime-Helpers-E#helper-ec566364e3fede18): `bridge.CloseHandle()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => bridge.CloseHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closesimplegump"></a>
## UO.CloseSimpleGump

[Українська](UO-Topic-client-ui#uo-closesimplegump) · [Русский](RU-UO-Topic-client-ui#uo-closesimplegump) · [English](EN-UO-Topic-client-ui#uo-closesimplegump) · [Deutsch](DE-UO-Topic-client-ui#uo-closesimplegump) · [Français](FR-UO-Topic-client-ui#uo-closesimplegump) · [Italiano](IT-UO-Topic-client-ui#uo-closesimplegump) · [Español](ES-UO-Topic-client-ui#uo-closesimplegump) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closesimplegump) · [日本語](JA-UO-Topic-client-ui#uo-closesimplegump) · [한국어](KO-UO-Topic-client-ui#uo-closesimplegump)

<a name="uo-closesimplegump-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.CloseSimpleGump(object? gumpIndex);
```

Schließt lokal einen Server-Gump, der durch einen strikten Index geschlossen werden darf.

<a name="uo-closesimplegump-parameter"></a>
### Parameter

- `gumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.

<a name="uo-closesimplegump-rückgabewert"></a>
### Rückgabewert

void – gibt nichts zurück. Das Ergebnis sollte nicht als Bestätigung des Servers oder bool interpretiert werden.

<a name="uo-closesimplegump-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Ungültiger Index und NoClose ändern nichts. Der Befehl sendet die Schaltflächenantwort nicht an den Server. Verwenden Sie für diese Antwort SendGumpSelect.
- Durch das Schließen werden die Liste und die Indizes geändert. Um einen Massenabschluss durchzuführen, durchlaufen Sie die Liste vom letzten Index zum ersten.

<a name="uo-closesimplegump-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-closesimplegump-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.CloseSimpleGump");
UO.CloseSimpleGump(0);
```

<a name="uo-closesimplegump-1-schließen-sie-das-erste-fenster--direktes-skript"></a>
#### 1. Schließen Sie das erste Fenster – direktes Skript

**Parameter und Ablauf:**

- 0 ist ein Index, nicht ID. Wenn das Fenster das Schließen verbietet, bleibt es geöffnet.

```csharp
UO.CloseSimpleGump(0);
```

<a name="uo-closesimplegump-2-alle-aktivierten-fenster-schließen--skriptfunktion"></a>
#### 2. Alle aktivierten Fenster schließen – Skriptfunktion

**Parameter und Ablauf:**

- Durch die umgekehrte Durchquerung werden die Auswirkungen von Indexverschiebungen nach dem Börsenschluss reduziert. Überprüfen Sie beim parallelen Öffnen neuer Fenster die Liste erneut.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var i = UO.GetGumpsCount() - 1;
    while (Truth(i >= 0))
    {
        UO.CloseSimpleGump(i);
        i = i - 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closesimplegump-3-speichern-sie-die-informationen-vor-dem-schließen--skriptklasse"></a>
#### 3. Speichern Sie die Informationen vor dem Schließen – Skriptklasse

**Parameter und Ablauf:**

- info[1] – gespeicherte GumpID. Die Aktion gibt nichts zurück, daher wird das Ergebnis nicht der Variablen zugewiesen.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            UO.CloseSimpleGump(0);
            UO.Print(Hex(info[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closesimplegump-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-closesimplegump-uoclosesimplegumpgumpindex--uoclosesimplegumpany"></a>
#### `UO.CloseSimpleGump(gumpIndex)` — `UO.CloseSimpleGump(Any)`

**Parameter:** `gumpIndex` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-306d12871cfc2393).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](DE-Runtime-Helpers-5#helper-54e26b70a29761a4): `bridge.CloseSimpleGump(Arg(0))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "closesimplegump":

                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));

                    else bridge.CloseSimpleGump(Arg(0));

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-colorprint"></a>
## UO.ColorPrint

[Українська](UO-Topic-client-ui#uo-colorprint) · [Русский](RU-UO-Topic-client-ui#uo-colorprint) · [English](EN-UO-Topic-client-ui#uo-colorprint) · [Deutsch](DE-UO-Topic-client-ui#uo-colorprint) · [Français](FR-UO-Topic-client-ui#uo-colorprint) · [Italiano](IT-UO-Topic-client-ui#uo-colorprint) · [Español](ES-UO-Topic-client-ui#uo-colorprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-colorprint) · [日本語](JA-UO-Topic-client-ui#uo-colorprint) · [한국어](KO-UO-Topic-client-ui#uo-colorprint)

<a name="uo-colorprint-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ColorPrint(object? color, object? msg);
```

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.

<a name="uo-colorprint-parameter"></a>
### Parameter

- `color` - UO hue, nicht RGB. Zahl oder Hexadezimalzeichenfolge; Die Brücke verwendet die niedrigen 16-Bits. Nicht zu verwechseln mit graphic/type. 0x0044 ist im Beispiel das ausgewählte hue. Ohne Farbe wird hue 0x03B2 verwendet. UO.Print(text, color) akzeptiert zuerst Text; UO.ColorPrint(color, text) – Farbe zuerst.

<a name="uo-colorprint-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="uo-colorprint-verhalten"></a>
### Verhalten

- Die Nachricht wird im unteren linken Bereich des Spielfensters und im lokalen Protokoll angezeigt. Eine Kopie ist im Ausgang IDE verfügbar. Aktivieren Sie im allgemeinen Protokoll des Managers den Skriptnachrichtenfilter: Der Eintrag ist ohne das Spielfenster verfügbar. Der Nachrichtenfilter des Serversystems wählt solche Datensätze nicht aus. Das Netzwerk-Sprachpaket wird nicht gesendet. Für die Inschrift über dem Kopf steht UO.CharPrint.
- `UO.Print` fügt einen neuen Eintrag zum Spielnachrichtenprotokoll hinzu: Lesen oder speichern Sie zuerst die gewünschte Suchzeichenfolge/das gewünschte Suchergebnis und zeichnen Sie dann die Diagnosemeldung auf. Zeichnen Sie in einer schnellen Schleife Nachrichten auf, wenn Änderungen auftreten, und nicht bei jeder Iteration.
- Ohne Farbe wird hue 0x03B2 verwendet. UO.Print(text, color) akzeptiert zuerst Text; UO.ColorPrint(color, text) – Farbe zuerst.
- [UO.Print](DE-UO-Topic-client-ui#uo-print) · [UO.CharPrint](DE-UO-Topic-client-ui#uo-charprint) · [UO.Say](DE-UO-Topic-speech-chat#uo-say) · [UO.ConColor](DE-UO-Topic-client-ui#uo-concolor)

<a name="uo-colorprint-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-colorprint-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung und hat keinen Rückgabewert (`void`). Der Meldungstext steht direkt im Aufruf.

```csharp
UO.ColorPrint(0x0044, "Hello from C#");
```

<a name="uo-colorprint-1-kurzbericht--direktes-drehbuch"></a>
#### 1. Kurzbericht – direktes Drehbuch

**Parameter und Ablauf:**

- verarbeitet=12 — Demo-Anzahl der bereits verarbeiteten Elemente. Convert.ToString wandelt es in einen String um. In diesem Beispiel wird nur eine Zahl gemeldet. Die Objekte selbst werden nicht übertragen.

```csharp
var processed = 12;
UO.ColorPrint(0x0044, "Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-colorprint-2-überlastungswarnung--skriptfunktion"></a>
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
        UO.ColorPrint(0x0044, "Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-colorprint-3-nur-gewichtungsänderungen-melden--skriptklasse"></a>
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
            UO.ColorPrint(0x0044, "Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-colorprint-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-colorprint-uocolorprintcolor-msg--uocolorprintanyany"></a>
#### `UO.ColorPrint(color, msg)` — `UO.ColorPrint(Any,Any)`

**Parameter:** `color` (Any), `msg` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ColorPrint`](DE-Runtime-Helpers-5#helper-5728cbe63315896a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](DE-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ColorPrint(InjectionValue color, InjectionValue msg) => bridge.Print(NumberConversions.ToInt(color), msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-concolor"></a>
## UO.ConColor

[Українська](UO-Topic-client-ui#uo-concolor) · [Русский](RU-UO-Topic-client-ui#uo-concolor) · [English](EN-UO-Topic-client-ui#uo-concolor) · [Deutsch](DE-UO-Topic-client-ui#uo-concolor) · [Français](FR-UO-Topic-client-ui#uo-concolor) · [Italiano](IT-UO-Topic-client-ui#uo-concolor) · [Español](ES-UO-Topic-client-ui#uo-concolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-concolor) · [日本語](JA-UO-Topic-client-ui#uo-concolor) · [한국어](KO-UO-Topic-client-ui#uo-concolor)

<a name="uo-concolor-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ConColor(object? color);
```

Setzt UO hue für nachfolgende Systemmeldungen dieser Skriptlaufzeit.

<a name="uo-concolor-parameter"></a>
### Parameter

- `color` - UO hue, nicht RGB. Zahl oder Hexadezimalzeichenfolge; Die Brücke verwendet die niedrigen 16-Bits. Nicht zu verwechseln mit graphic/type. 0x0044 ist im Beispiel das ausgewählte hue.

<a name="uo-concolor-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="uo-concolor-verhalten"></a>
### Verhalten

- Betrifft nachfolgende UO.ClientPrint, UO.AddToJournal und UO.AddToSystemJournal. Färbt vorherige Zeilen nicht neu, ändert nicht das SpeechHue-Profil und ändert nicht die Farbe von UO.Print ohne Farbargument. Der alte Color Getter ist nicht hier: Speichern Sie den ausgewählten regulären hue in seiner Variablen.
- [UO.Print](DE-UO-Topic-client-ui#uo-print) · [UO.CharPrint](DE-UO-Topic-client-ui#uo-charprint) · [UO.Say](DE-UO-Topic-speech-chat#uo-say) · [UO.ConColor](DE-UO-Topic-client-ui#uo-concolor)

<a name="uo-concolor-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-concolor-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ConColor");
UO.ConColor(0x0044);
```

<a name="uo-concolor-1-uoconcolor--1--direktes-skript"></a>
#### 1. UO.ConColor – 1 – direktes Skript

**Parameter und Ablauf:**

- 0x0044 wird zur Farbe der nächsten Systemzeile. ConColor selbst druckt nichts.

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

<a name="uo-concolor-2-uoconcolor--2--skriptfunktion"></a>
#### 2. UO.ConColor — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Das normale Print behält seine 0x03B2-Farbe und AddToJournal verwendet das angegebene 0x0044. Beide Nachrichten sind lokal.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

<a name="uo-concolor-3-uoconcolor--3--szenarioklasse"></a>
#### 3. UO.ConColor – 3 – Szenarioklasse

**Parameter und Ablauf:**

- usualHue=0x0440 ist eindeutig die ausgewählte Normalfarbe, nicht der alte gelesene Wert. Der Versuch verwendet das temporäre 0x0035; `finally` gibt usualHue zurück, dann wird die nächste Zeile wieder in normaler Farbe gedruckt.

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
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-concolor-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-concolor-uoconcolorcolor--uoconcolorany"></a>
#### `UO.ConColor(color)` — `UO.ConColor(Any)`

**Parameter:** `color` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ConColor`](DE-Runtime-Helpers-8#helper-893dcbb12d3c5ddf).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ConColor(InjectionValue color)

        {

            systemMessageColor = NumberConversions.ToInt(color);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-consoleprint"></a>
## UO.ConsolePrint

[Українська](UO-Topic-client-ui#uo-consoleprint) · [Русский](RU-UO-Topic-client-ui#uo-consoleprint) · [English](EN-UO-Topic-client-ui#uo-consoleprint) · [Deutsch](DE-UO-Topic-client-ui#uo-consoleprint) · [Français](FR-UO-Topic-client-ui#uo-consoleprint) · [Italiano](IT-UO-Topic-client-ui#uo-consoleprint) · [Español](ES-UO-Topic-client-ui#uo-consoleprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-consoleprint) · [日本語](JA-UO-Topic-client-ui#uo-consoleprint) · [한국어](KO-UO-Topic-client-ui#uo-consoleprint)

<a name="uo-consoleprint-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ConsolePrint(object? msg);
```

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.

<a name="uo-consoleprint-parameter"></a>
### Parameter

<a name="uo-consoleprint-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="uo-consoleprint-verhalten"></a>
### Verhalten

- Die Nachricht wird im unteren linken Bereich des Spielfensters und im lokalen Protokoll angezeigt. Eine Kopie ist im Ausgang IDE verfügbar. Aktivieren Sie im allgemeinen Protokoll des Managers den Skriptnachrichtenfilter: Der Eintrag ist ohne das Spielfenster verfügbar. Der Nachrichtenfilter des Serversystems wählt solche Datensätze nicht aus. Das Netzwerk-Sprachpaket wird nicht gesendet. Für die Inschrift über dem Kopf steht UO.CharPrint.
- `UO.Print` fügt einen neuen Eintrag zum Spielnachrichtenprotokoll hinzu: Lesen oder speichern Sie zuerst die gewünschte Suchzeichenfolge/das gewünschte Suchergebnis und zeichnen Sie dann die Diagnosemeldung auf. Zeichnen Sie in einer schnellen Schleife Nachrichten auf, wenn Änderungen auftreten, und nicht bei jeder Iteration.
- Ohne Farbe wird hue 0x03B2 verwendet. UO.Print(text, color) akzeptiert zuerst Text; UO.ColorPrint(color, text) – Farbe zuerst.
- Trotz der Konsole im Namen handelt es sich hierbei um dieselbe lokale Spielausgabe und nicht um ein separates Windows-Terminal.
- [UO.Print](DE-UO-Topic-client-ui#uo-print) · [UO.CharPrint](DE-UO-Topic-client-ui#uo-charprint) · [UO.Say](DE-UO-Topic-speech-chat#uo-say) · [UO.ConColor](DE-UO-Topic-client-ui#uo-concolor)

<a name="uo-consoleprint-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-consoleprint-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung und hat keinen Rückgabewert (`void`). Der Meldungstext steht direkt im Aufruf.

```csharp
UO.ConsolePrint("Hello from C#");
```

<a name="uo-consoleprint-1-kurzbericht--direktes-drehbuch"></a>
#### 1. Kurzbericht – direktes Drehbuch

**Parameter und Ablauf:**

- verarbeitet=12 — Demo-Anzahl der bereits verarbeiteten Elemente. Convert.ToString wandelt es in einen String um. In diesem Beispiel wird nur eine Zahl gemeldet. Die Objekte selbst werden nicht übertragen.

```csharp
var processed = 12;
UO.ConsolePrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-consoleprint-2-überlastungswarnung--skriptfunktion"></a>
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
        UO.ConsolePrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-consoleprint-3-nur-gewichtungsänderungen-melden--skriptklasse"></a>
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
            UO.ConsolePrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-consoleprint-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-consoleprint-uoconsoleprintmsg--uoconsoleprintany"></a>
#### `UO.ConsolePrint(msg)` — `UO.ConsolePrint(Any)`

**Parameter:** `msg` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ConsolePrint`](DE-Runtime-Helpers-2#helper-22d94c2148dcd0f6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](DE-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ConsolePrint(InjectionValue msg) => bridge.Print(msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fillinfowindow"></a>
## UO.FillInfoWindow

[Українська](UO-Topic-client-ui#uo-fillinfowindow) · [Русский](RU-UO-Topic-client-ui#uo-fillinfowindow) · [English](EN-UO-Topic-client-ui#uo-fillinfowindow) · [Deutsch](DE-UO-Topic-client-ui#uo-fillinfowindow) · [Français](FR-UO-Topic-client-ui#uo-fillinfowindow) · [Italiano](IT-UO-Topic-client-ui#uo-fillinfowindow) · [Español](ES-UO-Topic-client-ui#uo-fillinfowindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fillinfowindow) · [日本語](JA-UO-Topic-client-ui#uo-fillinfowindow) · [한국어](KO-UO-Topic-client-ui#uo-fillinfowindow)

<a name="uo-fillinfowindow-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.FillInfoWindow(object? s);
```

Fügt einem Textfenster eine Zeile hinzu und zeigt sie an.

<a name="uo-fillinfowindow-parameter"></a>
### Parameter

- `s` – Zeilentext; der Wert wird in string umgewandelt.

<a name="uo-fillinfowindow-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-fillinfowindow-verhalten"></a>
### Verhalten

- Zuvor akkumulierte Zeilen bleiben bis zur Grenze MaxTextWindowLines erhalten.
- TextPrint fügt eine Zeile hinzu und zeigt YokoTextWindowGump selbst an; TextOpen sichert den offenen Zustand. Bei Pufferüberlauf werden die ältesten Zeilen gelöscht. Dies ist ein separates Textfenster, kein Server-Gump und kein UO.GetInfo.

<a name="uo-fillinfowindow-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-fillinfowindow-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.FillInfoWindow");
UO.FillInfoWindow("Status ready");
```

<a name="uo-fillinfowindow-1-zeile-anzeigen---direktes-skript"></a>
#### 1. Zeile anzeigen - direktes Skript

**Parameter und Ablauf:**

- Der Text wird an das Client-Textfenster gesendet.

```csharp
UO.FillInfoWindow("Status ready");
```

<a name="uo-fillinfowindow-2-text-aus-variable--skriptfunktion"></a>
#### 2. Text aus Variable – Skriptfunktion

**Parameter und Ablauf:**

- Der String wird aus dem lokalen Strom HP gebildet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

<a name="uo-fillinfowindow-3-zwei-aufeinanderfolgende-zeilen--skriptklasse"></a>
#### 3. Zwei aufeinanderfolgende Zeilen – Skriptklasse

**Parameter und Ablauf:**

- Der zweite Befehl fügt nach dem ersten den zweiten Befehl hinzu.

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
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fillinfowindow-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-fillinfowindow-uofillinfowindows--uofillinfowindowany"></a>
#### `UO.FillInfoWindow(s)` — `UO.FillInfoWindow(Any)`

**Parameter:** `s` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-8#helper-80c5f9c3300a8c95).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](DE-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](DE-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "fillinfowindow":

                    bridge.TextPrint(Text(0));

                    bridge.TextOpen();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fillnewwindow"></a>
## UO.FillNewWindow

[Українська](UO-Topic-client-ui#uo-fillnewwindow) · [Русский](RU-UO-Topic-client-ui#uo-fillnewwindow) · [English](EN-UO-Topic-client-ui#uo-fillnewwindow) · [Deutsch](DE-UO-Topic-client-ui#uo-fillnewwindow) · [Français](FR-UO-Topic-client-ui#uo-fillnewwindow) · [Italiano](IT-UO-Topic-client-ui#uo-fillnewwindow) · [Español](ES-UO-Topic-client-ui#uo-fillnewwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fillnewwindow) · [日本語](JA-UO-Topic-client-ui#uo-fillnewwindow) · [한국어](KO-UO-Topic-client-ui#uo-fillnewwindow)

<a name="uo-fillnewwindow-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.FillNewWindow(object? s);
```

Löscht das Textfenster, fügt eine Zeile hinzu und zeigt sie an.

<a name="uo-fillnewwindow-parameter"></a>
### Parameter

- `s` – Zeilentext; der Wert wird in string umgewandelt.

<a name="uo-fillnewwindow-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="uo-fillnewwindow-verhalten"></a>
### Verhalten

- Vor TextPrint wird TextClear ausgeführt; zuvor angesammelte Zeilen werden gelöscht.
- TextPrint fügt eine Zeile hinzu und zeigt YokoTextWindowGump selbst an; TextOpen sichert den offenen Zustand. Bei Pufferüberlauf werden die ältesten Zeilen gelöscht. Dies ist ein separates Textfenster, kein Server-Gump und kein UO.GetInfo.

<a name="uo-fillnewwindow-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-fillnewwindow-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.FillNewWindow");
UO.FillNewWindow("Status ready");
```

<a name="uo-fillnewwindow-1-zeile-anzeigen---direktes-skript"></a>
#### 1. Zeile anzeigen - direktes Skript

**Parameter und Ablauf:**

- Der Text wird an das Client-Textfenster gesendet.

```csharp
UO.FillNewWindow("Status ready");
```

<a name="uo-fillnewwindow-2-text-aus-variable--skriptfunktion"></a>
#### 2. Text aus Variable – Skriptfunktion

**Parameter und Ablauf:**

- Der String wird aus dem lokalen Strom HP gebildet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillNewWindow(status);
    return null;
}
```

<a name="uo-fillnewwindow-3-zwei-aufeinanderfolgende-zeilen--skriptklasse"></a>
#### 3. Zwei aufeinanderfolgende Zeilen – Skriptklasse

**Parameter und Ablauf:**

- Der zweite Befehl ersetzt den Inhalt: Was übrig bleibt, ist Zweiter.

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
        UO.FillNewWindow("first");
        UO.FillNewWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fillnewwindow-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-fillnewwindow-uofillnewwindows--uofillnewwindowany"></a>
#### `UO.FillNewWindow(s)` — `UO.FillNewWindow(Any)`

**Parameter:** `s` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a1d9f645af88ef54).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](DE-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](DE-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](DE-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fontcolor"></a>
## UO.FontColor

[Українська](UO-Topic-client-ui#uo-fontcolor) · [Русский](RU-UO-Topic-client-ui#uo-fontcolor) · [English](EN-UO-Topic-client-ui#uo-fontcolor) · [Deutsch](DE-UO-Topic-client-ui#uo-fontcolor) · [Français](FR-UO-Topic-client-ui#uo-fontcolor) · [Italiano](IT-UO-Topic-client-ui#uo-fontcolor) · [Español](ES-UO-Topic-client-ui#uo-fontcolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fontcolor) · [日本語](JA-UO-Topic-client-ui#uo-fontcolor) · [한국어](KO-UO-Topic-client-ui#uo-fontcolor)

<a name="uo-fontcolor-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.FontColor(object? color);
```

Setzt hue auf das nachfolgende lokale UO.UOAMessage dieses Skripts. Ändert nicht die Sprachfarbe des Charakters, das normale UO.Print-, InfoFindList- oder IDE-Thema.

<a name="uo-fontcolor-parameter"></a>
### Parameter

- `color` – Obligatorischer numerischer Index hue 0..65535, zum Beispiel 0x0044. Das ist nicht RGB. int wird im Inneren gespeichert und wenn die Ausgabe auf ushort reduziert wird; -1 bedeutet NICHT Zurücksetzen und wird zu 65535. Der Anfangswert der neuen Laufzeit ist 0x03B2. Es gibt keine Form ohne Argument.

<a name="uo-fontcolor-rückgabewert"></a>
### Rückgabewert

void: kein Ergebnis, alte Farbe oder Erfolgszeichen. Um Ihre Einstellung später zurückzusetzen, speichern Sie den ausgewählten hue in einer Skriptvariablen.

<a name="uo-fontcolor-verhalten"></a>
### Verhalten

- Ändert nur den Status.FontColor, druckt keine Nachricht und sendet kein Netzwerkpaket.
- Gültig bis zum nächsten FontColor in derselben Laufzeit. Ein anderes unabhängiges Skript hat seinen eigenen Status. UO.Print(text,color) stellt die Farbe direkt ein und liest FontColor nicht.

<a name="uo-fontcolor-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-fontcolor-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.FontColor");
UO.FontColor(0x0021);
```

<a name="uo-fontcolor-1-markieren-sie-den-inventaralarm--direktes-skript"></a>
#### 1. Markieren Sie den Inventaralarm – Direktes Skript

**Parameter und Ablauf:**

- 0x0021 – Index hue; Der endgültige Farbton hängt von den Farbtondateien des Kunden ab. Die Nachricht ist lokal sichtbar; es wird nicht von der Figur gesprochen.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-fontcolor-2-allgemeines-farbbenachrichtigungsverfahren--skriptfunktion"></a>
#### 2. Allgemeines Farbbenachrichtigungsverfahren – Skriptfunktion

**Parameter und Ablauf:**

- Vollständige Mitteilung akzeptiert Text und hue. Der zuletzt installierte hue bleibt für den nächsten UOAMessage dieser Laufzeit erhalten. Es gibt hier kein eingebautes FontColor() zum Lesen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

<a name="uo-fontcolor-3-zurück-zur-bekannten-grundfarbe--skriptklasse"></a>
#### 3. Zurück zur bekannten Grundfarbe – Skriptklasse

**Parameter und Ablauf:**

- 0x03B2 – Anfangswert FontColor der neuen Laufzeit. Gibt bei normaler Abschluss-/Fehlerbehandlung schließlich genau die ausgewählte Basis zurück; Der unbekannte vorherige Wert wird nicht wiederhergestellt.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fontcolor-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-fontcolor-uofontcolorcolor--uofontcolorany"></a>
#### `UO.FontColor(color)` — `UO.FontColor(Any)`

**Parameter:** `color` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-8#helper-89671fd2258300b2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0, state.FontColor)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "fontcolor": state.FontColor = Arg(0, state.FontColor); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-helprequest"></a>
## UO.HelpRequest

[Українська](UO-Topic-client-ui#uo-helprequest) · [Русский](RU-UO-Topic-client-ui#uo-helprequest) · [English](EN-UO-Topic-client-ui#uo-helprequest) · [Deutsch](DE-UO-Topic-client-ui#uo-helprequest) · [Français](FR-UO-Topic-client-ui#uo-helprequest) · [Italiano](IT-UO-Topic-client-ui#uo-helprequest) · [Español](ES-UO-Topic-client-ui#uo-helprequest) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-helprequest) · [日本語](JA-UO-Topic-client-ui#uo-helprequest) · [한국어](KO-UO-Topic-client-ui#uo-helprequest)

<a name="uo-helprequest-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.HelpRequest();
```

Fordert das Server-Hilfemenü an.

<a name="uo-helprequest-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-helprequest-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-helprequest-verhalten"></a>
### Verhalten

- ExecuteClientApiCompatibility ruft HelpRequest auf, das GameActions.RequestHelp über Invoke sendet. Der Inhalt des Menüs wird vom Server bestimmt.
- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

<a name="uo-helprequest-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-helprequest-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.HelpRequest");
UO.HelpRequest();
```

<a name="uo-helprequest-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert das Server-Hilfemenü an.

```csharp
UO.HelpRequest();
```

<a name="uo-helprequest-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ExecuteClientApiCompatibility ruft HelpRequest auf, das GameActions.RequestHelp über Invoke sendet. Der Inhalt des Menüs wird vom Server bestimmt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.HelpRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-helprequest-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- In den Beispielen gibt UO.Wait nur eine Skriptpause an; Das Ende der Pause beweist nicht, dass der Server die Anfrage abgeschlossen hat.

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
        if (Truth(UO.IsOnline()))
        {
            UO.HelpRequest();
            UO.Print("Help requested");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-helprequest-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-helprequest-uohelprequest--uohelprequest"></a>
#### `UO.HelpRequest()` — `UO.HelpRequest()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-4f826a5e374c9f15).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](DE-Runtime-Helpers-F#helper-fd3c134a852fbffb): `bridge.HelpRequest()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-hide"></a>
## UO.Hide

[Українська](UO-Topic-client-ui#uo-hide) · [Русский](RU-UO-Topic-client-ui#uo-hide) · [English](EN-UO-Topic-client-ui#uo-hide) · [Deutsch](DE-UO-Topic-client-ui#uo-hide) · [Français](FR-UO-Topic-client-ui#uo-hide) · [Italiano](IT-UO-Topic-client-ui#uo-hide) · [Español](ES-UO-Topic-client-ui#uo-hide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-hide) · [日本語](JA-UO-Topic-client-ui#uo-hide) · [한국어](KO-UO-Topic-client-ui#uo-hide)

<a name="uo-hide-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Hide();
void UO.Hide(object? serial);
```

Entfernt einen geladenen Gegenstand oder einen anderen Charakter vom ClassicUO-Bildschirm. Hilft störende Objekte zu entfernen; Funktioniert mit Gegenständen in Containern und Handel, ausgerüsteten Gegenständen auf der Papierpuppe und in ihren kleinen Ausrüstungsslots.

<a name="uo-hide-parameter"></a>
### Parameter

- `serial` – Numerisch serial oder seine Hex-/Dezimalzeichenfolge. Das ist nicht type. Für ein benanntes Objekt erhalten Sie zunächst die numerische Zeichenfolge über GetSerial(Name). Ohne Argument erscheint ein lokales Ziel.

<a name="uo-hide-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Das Ergebnis kann nicht als serial, graphic/type, Menge oder true/false zugeordnet werden. Die Informationen werden an die Schnittstelle/das Protokoll ausgegeben und nicht an das Skript zurückgegeben.

<a name="uo-hide-verhalten"></a>
### Verhalten

- Hide() öffnet ein lokales Fadenkreuz und gibt die Kontrolle sofort an das Skript zurück. Klicken Sie auf einen Gegenstand auf der Paperdoll, einen Gegenstand in einem offenen Behälter oder einen Gegenstand in der Welt. Escape bricht die Auswahl ab.
- Hide(serial) wirkt sofort auf ein bekanntes geladenes Objekt. Übergeben Sie serial eines bestimmten Stapels/Gegenstands anstelle von graphic/type. Der ausgewählte Stapel wird unabhängig von der Menge vollständig ausgeblendet.
- Der Artikel bleibt im Container: Menge, Eigentümer, Inhalt und Serverstatus ändern sich nicht. FindType/GetContent kann es immer noch finden. Beim Verstecken handelt es sich nicht um einen Suchfilter, eine Übertragung, ein Löschen, eine Fähigkeit zum Verstecken oder eine serverseitige Unsichtbarkeit.
- Der normale Container, das Handelsfenster und das Beutegitter zeichnen den versteckten Gegenstand nicht und akzeptieren keine Klicks/Ziehungen darauf. Das Flag bleibt bestehen, wenn das Fenster neu erstellt und erneut geöffnet wird, während dasselbe geladene Objekt verwendet wird.
- Der ausgerüstete Gegenstand verschwindet von der Paperdoll, vom kleinen Slot und vom Charakterbild. Es bleibt ausgerüstet: Die Ebene, die Panzerung und der Status auf dem Server ändern sich nicht. Das versteckte Gewand überlappt nicht mehr die Unterwäsche. Das Charakterbild im Manager wird mit demselben Flag aktualisiert; Die Liste der tatsächlichen Geräte bleibt verfügbar.
- Hide verbirgt seinen eigenen Charakter, sein Land und seine Statik nicht. Das nicht vorhandene serial gibt eine Nachricht. Durch das Ausblenden der Tasche selbst wird weder das bereits geöffnete Inhaltsfenster geschlossen, noch werden automatisch alle darin enthaltenen Artikel ausgeblendet.
- Im aktuellen API gibt es keinen separaten Befehl zum Einblenden. Das Ausblenden gehört zur geladenen Objektinstanz: Wenn Sie sie aus der Client-Welt entfernen und erneut laden (z. B. beim erneuten Verbinden), wird das Flag zurückgesetzt. Das einfache Schließen/Öffnen einer Truhe ist keine garantierte Möglichkeit, einen Artikel zurückzugeben.

<a name="uo-hide-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-hide-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Hide");
UO.Hide();
```

<a name="uo-hide-1-verstecke-einen-gegenstand-in-einer-offenen-truhe--direktes-skript"></a>
#### 1. Verstecke einen Gegenstand in einer offenen Truhe – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Parameter. Nach dem Klicken verschwindet nur das ausgewählte Element; Der Inhalt der Truhe auf dem Server ändert sich nicht.

```csharp
UO.Hide();
UO.Print("Select an item to hide locally");
```

<a name="uo-hide-2-gefundenen-stapel-im-rucksack-verstecken--skriptfunktion"></a>
#### 2. Gefundenen Stapel im Rucksack verstecken – Skriptfunktion

**Parameter und Ablauf:**

- Hide erhält ID des Suchergebnisses, nicht 0x0EED. Liegt kein Ergebnis vor, wird der Aufruf nicht ausgeführt. Einheit aus Hide kann nicht mit true/false verglichen werden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item == ""))
    {
        UO.Print("No loaded matching item");
        return null;
    }

    UO.Hide(item);
    UO.Print("Stack amount: " + Convert.ToString(UO.GetQuantity(item)));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-hide-3-ein-bestimmtes-element-aus-einem-gespeicherten-objekt-ausblenden--skriptklasse"></a>
#### 3. Ein bestimmtes Element aus einem gespeicherten Objekt ausblenden – Skriptklasse

**Parameter und Ablauf:**

- Das benannte Objekt wird zunächst über GetSerial aufgelöst. Das Markieren von Exists bedeutet Anwesenheit im Speicher, nicht erfolgreiches Ausblenden oder Verfügbarkeit für die Übertragung.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.Hide(item);
        }
        else
        {
            UO.Print("Select a loaded object other than self");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-hide-4-entfernen-sie-das-gewand-vom-bild-und-lassen-sie-es-an--direktes-skript"></a>
#### 4. Entfernen Sie das Gewand vom Bild und lassen Sie es an – direktes Skript

**Parameter und Ablauf:**

- 22 ist die Layer-Nummer, nicht serial oder type. Zuerst empfängt ObjAtLayer serial, dann verbirgt Hide das Bild dieser bestimmten Sache. Eine Entnahme und Weitergabe der Sache erfolgt nicht; Beim erneuten Öffnen von Paperdoll wird es nicht wieder eingeblendet.

```csharp
var robe = UO.ObjAtLayer(22);
if (Truth(robe == 0))
{
    UO.Print("No robe equipped");
    return null;
}
UO.Hide(robe);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-hide-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-hide-uohide--uohide"></a>
#### `UO.Hide()` — `UO.Hide()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Hide`](DE-Runtime-Helpers-1#helper-1f4b2be49b03433e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestInteractiveHideTarget`](DE-Runtime-Helpers-B#helper-bfd98aef92996327): `bridge.RequestInteractiveHideTarget()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Hide()

        {

            // Action command: the bridge owns UI/error reporting. A missing/non-interactive

            // target surface must not turn a void compatibility command into a script failure.

            bridge.RequestInteractiveHideTarget();

        }
```

<a name="uo-hide-uohideserial--uohideany"></a>
#### `UO.Hide(serial)` — `UO.Hide(Any)`

**Parameter:** `serial` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Hide`](DE-Runtime-Helpers-1#helper-1e0b78a06ab57ff9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](DE-Runtime-Helpers-2#helper-207c56325672a43e): `bridge.ClientHide(NumberConversions.ToInt(serial))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(serial)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Hide(InjectionValue serial)

        {

            bridge.ClientHide(NumberConversions.ToInt(serial));

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-morph"></a>
## UO.Morph

[Українська](UO-Topic-client-ui#uo-morph) · [Русский](RU-UO-Topic-client-ui#uo-morph) · [English](EN-UO-Topic-client-ui#uo-morph) · [Deutsch](DE-UO-Topic-client-ui#uo-morph) · [Français](FR-UO-Topic-client-ui#uo-morph) · [Italiano](IT-UO-Topic-client-ui#uo-morph) · [Español](ES-UO-Topic-client-ui#uo-morph) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-morph) · [日本語](JA-UO-Topic-client-ui#uo-morph) · [한국어](KO-UO-Topic-client-ui#uo-morph)

<a name="uo-morph-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Morph(object? @type);
```

Ändert lokal den graphic des aktuellen Zeichens.

<a name="uo-morph-parameter"></a>
### Parameter

- `type` - int body graphic oder die Zeichenfolge type aufgelöst durch ResolveType. 0 stellt graphic wieder her, das mit dem ersten Morph gespeichert wurde; eine Zahl ungleich Null wird auf ushort reduziert.

<a name="uo-morph-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-morph-verhalten"></a>
### Verhalten

- Bridge.Morph ohne Player ändert nichts. Beim ersten Aufruf wird _originalGraphic gespeichert und dann Player.Graphic zugewiesen. Laufzeitaktualisierungen ticksAnim=Timer, auch wenn Player fehlt.
- Dies ist ein lokales Erscheinungsbild, keine Servertransformation oder eine Änderung der Rasse/verfügbaren Fähigkeiten. Werte außerhalb von ushort werden von dieser Brückenfunktion nicht überprüft und auf 16 Bits reduziert.

<a name="uo-morph-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-morph-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Morph");
UO.Morph("0x0190");
```

<a name="uo-morph-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ändert lokal den graphic des aktuellen Zeichens.

```csharp
UO.Morph("0x0190");
```

<a name="uo-morph-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.Morph ohne Player ändert nichts. Beim ersten Aufruf wird _originalGraphic gespeichert und dann Player.Graphic zugewiesen. Laufzeitaktualisierungen ticksAnim=Timer, auch wenn Player fehlt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Morph(0);
    return null;
}
```

<a name="uo-morph-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Dies ist ein lokales Erscheinungsbild, keine Servertransformation oder eine Änderung der Rasse/verfügbaren Fähigkeiten. Werte außerhalb von ushort werden von dieser Brückenfunktion nicht überprüft und auf 16 Bits reduziert.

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
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-morph-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-morph-uomorphtype--uomorphinteger"></a>
#### `UO.Morph(type)` — `UO.Morph(Integer)`

**Parameter:** `type` (Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](DE-Runtime-Helpers-6#helper-602327d3972ac4dc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph`](DE-Runtime-Helpers-1#helper-1cd0af3bc01b64c1): `bridge.Morph(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](DE-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Morph(int type)

        {

            bridge.Morph(type);

            ticksAnim = Timer();

        }
```

<a name="uo-morph-uomorphtype--uomorphstring"></a>
#### `UO.Morph(type)` — `UO.Morph(String)`

**Parameter:** `type` (Integer/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](DE-Runtime-Helpers-5#helper-5a9beab88b0c9f6f).
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](DE-Runtime-Helpers-6#helper-602327d3972ac4dc): `Morph(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-B#helper-b7d1434bbe1d3ee1): `ResolveType(type)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Morph(string type) => Morph(ResolveType(type));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-openide"></a>
## UO.OpenIDE

[Українська](UO-Topic-client-ui#uo-openide) · [Русский](RU-UO-Topic-client-ui#uo-openide) · [English](EN-UO-Topic-client-ui#uo-openide) · [Deutsch](DE-UO-Topic-client-ui#uo-openide) · [Français](FR-UO-Topic-client-ui#uo-openide) · [Italiano](IT-UO-Topic-client-ui#uo-openide) · [Español](ES-UO-Topic-client-ui#uo-openide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-openide) · [日本語](JA-UO-Topic-client-ui#uo-openide) · [한국어](KO-UO-Topic-client-ui#uo-openide)

<a name="uo-openide-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.OpenIDE();
void UO.OpenIDE(object? filePath);
```

<a name="uo-openide-parameter"></a>
### Parameter

- `filePath` – Optionaler Pfad. Leerzeichen/Leerzeichen – Öffnen Sie den Editor, ohne eine Datei auszuwählen. relative wird von _manager.AutoloadPath aufgelöst, absolute bleibt erhalten.

<a name="uo-openide-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-openide-verhalten"></a>
### Verhalten

- Bridge.OpenIDE bereitet den angeforderten Pfad vor, dann ruft Invoke YokoScriptEditorGump.Open(_world,requested) auf. Das Skript aus der Datei wird nicht vom OpenIDE-Befehl ausgeführt.
- Der Editor ist ein grafisches Fenster, keine externe Anwendung Launch. Das Lesen/Anzeigen der Datei hängt von der Existenz des Pfads und der Editorlogik ab.

<a name="uo-openide-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-openide-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.OpenIDE");
UO.OpenIDE();
```

<a name="uo-openide-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Öffnet den Grafikeditor C# IDE.

```csharp
UO.OpenIDE();
```

<a name="uo-openide-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.OpenIDE bereitet den angeforderten Pfad vor, dann ruft Invoke YokoScriptEditorGump.Open(_world,requested) auf. Das Skript aus der Datei wird nicht vom OpenIDE-Befehl ausgeführt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.OpenIDE("Example.csx");
    return null;
}
```

<a name="uo-openide-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Der Editor ist ein grafisches Fenster, keine externe Anwendung Launch. Das Lesen/Anzeigen der Datei hängt von der Existenz des Pfads und der Editorlogik ab.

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
        var path = "C:\\UO Scripts\\Example.csx";
        UO.OpenIDE(path);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-openide-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-openide-uoopenide--uoopenide"></a>
#### `UO.OpenIDE()` — `UO.OpenIDE()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenIDE`](DE-Runtime-Helpers-B#helper-b5e0620052939f11).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](DE-Runtime-Helpers-3#helper-36856a299c9b6306): `bridge.OpenIDE(string.Empty)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE() => bridge.OpenIDE(string.Empty);
```

<a name="uo-openide-uoopenidefilepath--uoopenideany"></a>
#### `UO.OpenIDE(filePath)` — `UO.OpenIDE(Any)`

**Parameter:** `filePath` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenIDE`](DE-Runtime-Helpers-5#helper-5cf2a477abae6eea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](DE-Runtime-Helpers-3#helper-36856a299c9b6306): `bridge.OpenIDE(filePath.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `filePath.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE(InjectionValue filePath) => bridge.OpenIDE(filePath.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-print"></a>
## UO.Print

[Українська](UO-Topic-client-ui#uo-print) · [Русский](RU-UO-Topic-client-ui#uo-print) · [English](EN-UO-Topic-client-ui#uo-print) · [Deutsch](DE-UO-Topic-client-ui#uo-print) · [Français](FR-UO-Topic-client-ui#uo-print) · [Italiano](IT-UO-Topic-client-ui#uo-print) · [Español](ES-UO-Topic-client-ui#uo-print) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-print) · [日本語](JA-UO-Topic-client-ui#uo-print) · [한국어](KO-UO-Topic-client-ui#uo-print)

<a name="uo-print-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Print(object? msg);
void UO.Print(object? msg, object? color);
```

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.

<a name="uo-print-parameter"></a>
### Parameter

- `color` - UO hue, nicht RGB. Zahl oder Hexadezimalzeichenfolge; Die Brücke verwendet die niedrigen 16-Bits. Nicht zu verwechseln mit graphic/type. 0x0044 ist im Beispiel das ausgewählte hue. Ohne Farbe wird hue 0x03B2 verwendet. UO.Print(text, color) akzeptiert zuerst Text; UO.ColorPrint(color, text) – Farbe zuerst.

<a name="uo-print-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="uo-print-verhalten"></a>
### Verhalten

- Die Nachricht wird im unteren linken Bereich des Spielfensters und im lokalen Protokoll angezeigt. Eine Kopie ist im Ausgang IDE verfügbar. Aktivieren Sie im allgemeinen Protokoll des Managers den Skriptnachrichtenfilter: Der Eintrag ist ohne das Spielfenster verfügbar. Der Nachrichtenfilter des Serversystems wählt solche Datensätze nicht aus. Das Netzwerk-Sprachpaket wird nicht gesendet. Für die Inschrift über dem Kopf steht UO.CharPrint.
- `UO.Print` fügt einen neuen Eintrag zum Spielnachrichtenprotokoll hinzu: Lesen oder speichern Sie zuerst die gewünschte Suchzeichenfolge/das gewünschte Suchergebnis und zeichnen Sie dann die Diagnosemeldung auf. Zeichnen Sie in einer schnellen Schleife Nachrichten auf, wenn Änderungen auftreten, und nicht bei jeder Iteration.
- Ohne Farbe wird hue 0x03B2 verwendet. UO.Print(text, color) akzeptiert zuerst Text; UO.ColorPrint(color, text) – Farbe zuerst.
- [UO.Print](DE-UO-Topic-client-ui#uo-print) · [UO.CharPrint](DE-UO-Topic-client-ui#uo-charprint) · [UO.Say](DE-UO-Topic-speech-chat#uo-say) · [UO.ConColor](DE-UO-Topic-client-ui#uo-concolor)

<a name="uo-print-beispiel-csx"></a>
### Beispiel .csx

```csharp
UO.Print("C# script started");
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

<a name="uo-print-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-print-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung und hat keinen Rückgabewert (`void`). Der Meldungstext steht direkt im Aufruf.

```csharp
UO.Print("Hello from C#");
```

<a name="uo-print-1-kurzbericht--direktes-drehbuch"></a>
#### 1. Kurzbericht – direktes Drehbuch

**Parameter und Ablauf:**

- verarbeitet=12 — Demo-Anzahl der bereits verarbeiteten Elemente. Convert.ToString wandelt es in einen String um. In diesem Beispiel wird nur eine Zahl gemeldet. Die Objekte selbst werden nicht übertragen.

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

<a name="uo-print-2-überlastungswarnung--skriptfunktion"></a>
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
        UO.Print("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum), 0x0044);
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-print-3-nur-gewichtungsänderungen-melden--skriptklasse"></a>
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
            UO.Print("Weight changed: " + Convert.ToString(current), 0x0044);
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-print-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-print-uoprintmsg--uoprintany"></a>
#### `UO.Print(msg)` — `UO.Print(Any)`

**Parameter:** `msg` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](DE-Runtime-Helpers-4#helper-4c2c34ebac4ab5a7).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](DE-Runtime-Helpers-4#helper-41a6467268a37a5e): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg)

        {

            bridge.Print(msg.ToString());

        }
```

<a name="uo-print-uoprintmsg-color--uoprintanyany"></a>
#### `UO.Print(msg, color)` — `UO.Print(Any,Any)`

**Parameter:** `msg` (Any), `color` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](DE-Runtime-Helpers-5#helper-53434bcf4a88ec2d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](DE-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `msg.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg, InjectionValue color)

        {

            bridge.Print(NumberConversions.ToInt(color), msg.ToString());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-removefigure"></a>
## UO.RemoveFigure

[Українська](UO-Topic-client-ui#uo-removefigure) · [Русский](RU-UO-Topic-client-ui#uo-removefigure) · [English](EN-UO-Topic-client-ui#uo-removefigure) · [Deutsch](DE-UO-Topic-client-ui#uo-removefigure) · [Français](FR-UO-Topic-client-ui#uo-removefigure) · [Italiano](IT-UO-Topic-client-ui#uo-removefigure) · [Español](ES-UO-Topic-client-ui#uo-removefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-removefigure) · [日本語](JA-UO-Topic-client-ui#uo-removefigure) · [한국어](KO-UO-Topic-client-ui#uo-removefigure)

<a name="uo-removefigure-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.RemoveFigure(object? figureID);
```

Löscht eine lokale Kartenfigur anhand ihres ID.

<a name="uo-removefigure-parameter"></a>
### Parameter

- `figureID` - int ID, zurückgegeben AddFigure. Dies ist kein serial-Artikel und kein ID-Gump.

<a name="uo-removefigure-rückgabewert"></a>
### Rückgabewert

int – das Ergebnis von Bridge.RemoveMapFigure: 1/0 durch das Vorhandensein einer entfernten Figur. Der Laufzeiteintrag wird unabhängig vom Ergebnis der Bridge gelöscht.

<a name="uo-removefigure-verhalten"></a>
### Verhalten

- Ruft zuerst „bridge.RemoveMapFigure“ auf, dann „state.MapFigures.Remove(id)“ und gibt dann das Bridge-Ergebnis zurück. Unbekannt ID erstellt keine Form und löst keine Serveraktion aus.
- Die lokale Figur der Karte ist kein Objekt der Welt. Andere Formen und Servergeometrie ändern sich nicht.
- WorldMapGump speichert Bilder im statischen Wörterbuch des Prozesses. Reguläre Skripte/Chats/Makros einer Welt/eines Profils verwenden ein gemeinsames GetPersistentState und einen Zähler ID; Einzelne Manager-Prozesse teilen keine Zeichnungen. World.Clear/YokoScripts.Clear und der Ladeprofilstatus löschen oder stellen dieses Wörterbuch nicht wieder her (der Loader stellt nur UserStatics wieder her). Daher können Zeichnungen unter Berücksichtigung von worldNum einen Welt-/Profilwechsel im selben Prozess überstehen; Der neue Zustand kann eine bereits vorhandene ID-Zeichnung erneut hervorheben. ClearFigures löscht explizit Zeichnungen und aktuelle Zustandsdatensätze. Erfolg – ​​Daten werden geschrieben/gelöscht, kein Anzeigenachweis.

<a name="uo-removefigure-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-removefigure-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

```csharp
var id = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print("Removed flag: " + Convert.ToString(UO.RemoveFigure(id)));
```

<a name="uo-removefigure-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Löscht eine lokale Kartenfigur anhand ihres ID.

```csharp
UO.Print(UO.RemoveFigure(1));
```

<a name="uo-removefigure-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Ruft zuerst „bridge.RemoveMapFigure“ auf, dann „state.MapFigures.Remove(id)“ und gibt dann das Bridge-Ergebnis zurück. Unbekannt ID erstellt keine Form und löst keine Serveraktion aus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.RemoveFigure(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removefigure-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die lokale Figur der Karte ist kein Objekt der Welt. Andere Formen und Servergeometrie ändern sich nicht.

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
        var id = 1;
        var first = UO.RemoveFigure(id);
        var second = UO.RemoveFigure(id);
        UO.Print(Convert.ToString(first) + " " + Convert.ToString(second));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-removefigure-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-removefigure-uoremovefigurefigureid--uoremovefigureany"></a>
#### `UO.RemoveFigure(figureID)` — `UO.RemoveFigure(Any)`

**Parameter:** `figureID` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-375a2e2749cb27c5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveMapFigure`](DE-Runtime-Helpers-9#helper-9ea2278d07741555): `bridge.RemoveMapFigure(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "removefigure":

                {

                    int id = Arg(0);

                    int removed = bridge.RemoveMapFigure(id);

                    state.MapFigures.Remove(id);

                    return new InjectionValue(removed);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-serverprint"></a>
## UO.ServerPrint

[Українська](UO-Topic-client-ui#uo-serverprint) · [Русский](RU-UO-Topic-client-ui#uo-serverprint) · [English](EN-UO-Topic-client-ui#uo-serverprint) · [Deutsch](DE-UO-Topic-client-ui#uo-serverprint) · [Français](FR-UO-Topic-client-ui#uo-serverprint) · [Italiano](IT-UO-Topic-client-ui#uo-serverprint) · [Español](ES-UO-Topic-client-ui#uo-serverprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-serverprint) · [日本語](JA-UO-Topic-client-ui#uo-serverprint) · [한국어](KO-UO-Topic-client-ui#uo-serverprint)

<a name="uo-serverprint-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ServerPrint(object? message);
```

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.

<a name="uo-serverprint-parameter"></a>
### Parameter

<a name="uo-serverprint-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="uo-serverprint-verhalten"></a>
### Verhalten

- Die Nachricht wird im unteren linken Bereich des Spielfensters und im lokalen Protokoll angezeigt. Eine Kopie ist im Ausgang IDE verfügbar. Aktivieren Sie im allgemeinen Protokoll des Managers den Skriptnachrichtenfilter: Der Eintrag ist ohne das Spielfenster verfügbar. Der Nachrichtenfilter des Serversystems wählt solche Datensätze nicht aus. Das Netzwerk-Sprachpaket wird nicht gesendet. Für die Inschrift über dem Kopf steht UO.CharPrint.
- `UO.Print` fügt einen neuen Eintrag zum Spielnachrichtenprotokoll hinzu: Lesen oder speichern Sie zuerst die gewünschte Suchzeichenfolge/das gewünschte Suchergebnis und zeichnen Sie dann die Diagnosemeldung auf. Zeichnen Sie in einer schnellen Schleife Nachrichten auf, wenn Änderungen auftreten, und nicht bei jeder Iteration.
- Ohne Farbe wird hue 0x03B2 verwendet. UO.Print(text, color) akzeptiert zuerst Text; UO.ColorPrint(color, text) – Farbe zuerst.
- Trotz des Servernamens oder der Ähnlichkeit mit einer Netzwerknachricht gibt der Befehl nur lokalen Text aus. Um mit der Welt zu sprechen, verwenden Sie UO.Say.
- [UO.Print](DE-UO-Topic-client-ui#uo-print) · [UO.CharPrint](DE-UO-Topic-client-ui#uo-charprint) · [UO.Say](DE-UO-Topic-speech-chat#uo-say) · [UO.ConColor](DE-UO-Topic-client-ui#uo-concolor)

<a name="uo-serverprint-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-serverprint-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung und hat keinen Rückgabewert (`void`). Der Meldungstext steht direkt im Aufruf.

```csharp
UO.ServerPrint("Hello from C#");
```

<a name="uo-serverprint-1-kurzbericht--direktes-drehbuch"></a>
#### 1. Kurzbericht – direktes Drehbuch

**Parameter und Ablauf:**

- verarbeitet=12 — Demo-Anzahl der bereits verarbeiteten Elemente. Convert.ToString wandelt es in einen String um. In diesem Beispiel wird nur eine Zahl gemeldet. Die Objekte selbst werden nicht übertragen.

```csharp
var processed = 12;
UO.ServerPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-serverprint-2-überlastungswarnung--skriptfunktion"></a>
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
        UO.ServerPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-serverprint-3-nur-gewichtungsänderungen-melden--skriptklasse"></a>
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
            UO.ServerPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-serverprint-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-serverprint-uoserverprintmessage--uoserverprintstring"></a>
#### `UO.ServerPrint(message)` — `UO.ServerPrint(String)`

**Parameter:** `message` (String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ServerPrint`](DE-Runtime-Helpers-4#helper-4c8b1074e87c7147).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](DE-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setshowz"></a>
## UO.SetShowZ

[Українська](UO-Topic-client-ui#uo-setshowz) · [Русский](RU-UO-Topic-client-ui#uo-setshowz) · [English](EN-UO-Topic-client-ui#uo-setshowz) · [Deutsch](DE-UO-Topic-client-ui#uo-setshowz) · [Français](FR-UO-Topic-client-ui#uo-setshowz) · [Italiano](IT-UO-Topic-client-ui#uo-setshowz) · [Español](ES-UO-Topic-client-ui#uo-setshowz) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-setshowz) · [日本語](JA-UO-Topic-client-ui#uo-setshowz) · [한국어](KO-UO-Topic-client-ui#uo-setshowz)

<a name="uo-setshowz-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetShowZ(object? stateValue);
```

Ändert das lokale Flag showZ zur Laufzeit.

<a name="uo-setshowz-parameter"></a>
### Parameter

- `stateValue` - 0 schaltet sich aus; Jede Ganzzahl ungleich Null enthält.

<a name="uo-setshowz-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-setshowz-verhalten"></a>
### Verhalten

- Weist showZ den Wert von 0 oder 1 nach NumberConversions.ToInt zu. Diese Funktion selbst ändert die Koordinaten nicht und sendet das Paket nicht.
- Dies ist der Kompatibilitätsspeicher der aktuellen Laufzeit. Es gibt keine Verbraucher im Projekt privat mulPath/showZ; Durch die Änderung werden keine Assets neu geladen oder die Höhenanzeige geändert.

<a name="uo-setshowz-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-setshowz-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetShowZ");
UO.SetShowZ(1);
```

<a name="uo-setshowz-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ändert das lokale Flag showZ zur Laufzeit.

```csharp
UO.SetShowZ(1);
```

<a name="uo-setshowz-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Weist showZ den Wert von 0 oder 1 nach NumberConversions.ToInt zu. Diese Funktion selbst ändert die Koordinaten nicht und sendet das Paket nicht.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetShowZ(0);
    return null;
}
```

<a name="uo-setshowz-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Dies ist der Kompatibilitätsspeicher der aktuellen Laufzeit. Es gibt keine Verbraucher im Projekt privat mulPath/showZ; Durch die Änderung werden keine Assets neu geladen oder die Höhenanzeige geändert.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetShowZ(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setshowz-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-setshowz-uosetshowzstatevalue--uosetshowzany"></a>
#### `UO.SetShowZ(stateValue)` — `UO.SetShowZ(Any)`

**Parameter:** `stateValue` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.SetShowZ`](DE-Runtime-Helpers-0#helper-0001c359ff180853).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(stateValue)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetShowZ(InjectionValue stateValue) => showZ = NumberConversions.ToInt(stateValue) != 0 ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setsilentmode"></a>
## UO.SetSilentMode

[Українська](UO-Topic-client-ui#uo-setsilentmode) · [Русский](RU-UO-Topic-client-ui#uo-setsilentmode) · [English](EN-UO-Topic-client-ui#uo-setsilentmode) · [Deutsch](DE-UO-Topic-client-ui#uo-setsilentmode) · [Français](FR-UO-Topic-client-ui#uo-setsilentmode) · [Italiano](IT-UO-Topic-client-ui#uo-setsilentmode) · [Español](ES-UO-Topic-client-ui#uo-setsilentmode) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-setsilentmode) · [日本語](JA-UO-Topic-client-ui#uo-setsilentmode) · [한국어](KO-UO-Topic-client-ui#uo-setsilentmode)

<a name="uo-setsilentmode-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.SetSilentMode(object? value);
```

Ändert das lokale Flag SilentMode zur Laufzeit.

<a name="uo-setsilentmode-parameter"></a>
### Parameter

- `value` - 0 schaltet sich aus; Jede Ganzzahl ungleich Null enthält.

<a name="uo-setsilentmode-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-setsilentmode-verhalten"></a>
### Verhalten

- Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: mit 0 werden die nicht leeren Ergebnisse GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich in ein Textfenster gedruckt und geöffnet; mit 1 wird diese zusätzliche Anzeige unterdrückt. Das zurückgegebene Array ändert sich nicht. Andere Print-Sounds und Servermeldungen werden nicht unterdrückt.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

<a name="uo-setsilentmode-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-setsilentmode-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.SetSilentMode");
UO.SetSilentMode(1);
```

<a name="uo-setsilentmode-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: mit 0 werden die nicht leeren Ergebnisse GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich in ein Textfenster gedruckt und geöffnet; mit 1 wird diese zusätzliche Anzeige unterdrückt. Das zurückgegebene Array ändert sich nicht. Andere Print-Sounds und Servermeldungen werden nicht unterdrückt.

```csharp
UO.SetSilentMode(1);
```

<a name="uo-setsilentmode-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: mit 0 werden die nicht leeren Ergebnisse GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich in ein Textfenster gedruckt und geöffnet; mit 1 wird diese zusätzliche Anzeige unterdrückt. Das zurückgegebene Array ändert sich nicht. Andere Print-Sounds und Servermeldungen werden nicht unterdrückt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(0);
    return null;
}
```

<a name="uo-setsilentmode-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Speichert SilentMode als 0/1. GumpLinesResult liest das Flag: mit 0 werden die nicht leeren Ergebnisse GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription zusätzlich in ein Textfenster gedruckt und geöffnet; mit 1 wird diese zusätzliche Anzeige unterdrückt. Das zurückgegebene Array ändert sich nicht. Andere Print-Sounds und Servermeldungen werden nicht unterdrückt.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetSilentMode(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setsilentmode-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-setsilentmode-uosetsilentmodevalue--uosetsilentmodeany"></a>
#### `UO.SetSilentMode(value)` — `UO.SetSilentMode(Any)`

**Parameter:** `value` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-6#helper-647432a633a9e16d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setsilentmode": state.SilentMode = Arg(0) != 0 ? 1 : 0; return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-showjournal"></a>
## UO.ShowJournal

[Українська](UO-Topic-client-ui#uo-showjournal) · [Русский](RU-UO-Topic-client-ui#uo-showjournal) · [English](EN-UO-Topic-client-ui#uo-showjournal) · [Deutsch](DE-UO-Topic-client-ui#uo-showjournal) · [Français](FR-UO-Topic-client-ui#uo-showjournal) · [Italiano](IT-UO-Topic-client-ui#uo-showjournal) · [Español](ES-UO-Topic-client-ui#uo-showjournal) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-showjournal) · [日本語](JA-UO-Topic-client-ui#uo-showjournal) · [한국어](KO-UO-Topic-client-ui#uo-showjournal)

<a name="uo-showjournal-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.ShowJournal();
```

Öffnet ein lokales Client-Protokollfenster.

<a name="uo-showjournal-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-showjournal-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-showjournal-verhalten"></a>
### Verhalten

- ShowJournal ruft GameActions.OpenJournal(_world) auf. Die Datensätze werden nicht gelöscht und der Text wird nicht an den Server gesendet.
- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

<a name="uo-showjournal-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-showjournal-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.ShowJournal");
UO.ShowJournal();
```

<a name="uo-showjournal-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Öffnet ein lokales Client-Protokollfenster.

```csharp
UO.ShowJournal();
```

<a name="uo-showjournal-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- ShowJournal ruft GameActions.OpenJournal(_world) auf. Die Datensätze werden nicht gelöscht und der Text wird nicht an den Server gesendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print("Journal example");
    UO.ShowJournal();
    return null;
}
```

<a name="uo-showjournal-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ändert oder zeigt nur die angegebenen lokalen Daten an. Für diesen Befehl gibt es keine Serverbestätigung.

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
        UO.ShowJournal();
        UO.Print(UO.LineCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-showjournal-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-showjournal-uoshowjournal--uoshowjournal"></a>
#### `UO.ShowJournal()` — `UO.ShowJournal()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-1#helper-1eba0520ab4ebf71).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal`](DE-Runtime-Helpers-B#helper-b1efd5ddca8003bd): `bridge.ShowJournal()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "showjournal": bridge.ShowJournal(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-snap"></a>
## UO.Snap

[Українська](UO-Topic-client-ui#uo-snap) · [Русский](RU-UO-Topic-client-ui#uo-snap) · [English](EN-UO-Topic-client-ui#uo-snap) · [Deutsch](DE-UO-Topic-client-ui#uo-snap) · [Français](FR-UO-Topic-client-ui#uo-snap) · [Italiano](IT-UO-Topic-client-ui#uo-snap) · [Español](ES-UO-Topic-client-ui#uo-snap) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-snap) · [日本語](JA-UO-Topic-client-ui#uo-snap) · [한국어](KO-UO-Topic-client-ui#uo-snap)

<a name="uo-snap-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Snap();
int UO.Snap(object? name);
int UO.Snap(object? name, object? quality);
int UO.Snap(object? file, object? quality, object? includeUI);
```

Speichert einen Schnappschuss des Grafikfensters des Clients.

<a name="uo-snap-parameter"></a>
### Parameter

- `name` – Optionaler Dateiname. .jpg/.jpeg wählt JPEG aus, andere/keine wählt PNG aus. Verzeichnisse aus dem Namen werden entfernt; Es wird nur der Basisname verwendet.
- `file` – Optionaler Dateiname. .jpg/.jpeg wählt JPEG aus, andere/keine wählt PNG aus. Verzeichnisse aus dem Namen werden entfernt; Es wird nur der Basisname verwendet.
- `quality` – Optionaler int, standardmäßig 100, begrenzt auf 1..100. Betrifft JPEG; PNG verwendet keine verlustbehaftete Qualität.
- `includeUI` – Optional bool, Standard true. false zeichnet die Welt/Beleuchtung ohne UI.

<a name="uo-snap-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – Bilddatei gespeichert, 0 – Aufnahme-/Schreibfehler. Ohne Grafikfenster löst RequireGameView vor TakeScreenshot einen Fehler aus.

<a name="uo-snap-verhalten"></a>
### Verhalten

- TakeScreenshot schreibt in ExecutablePath/Data/Client/Screenshots, löscht ungültige Namenszeichen, wählt den Namen automatisch nach Datum aus, wenn er leer ist, fügt _2/_3 hinzu, wenn eine Datei vorhanden ist. Ein beliebiger absoluter Pfad wird nicht verwendet.
- Mit UI liest Backbuffer; ohne UI erstellt RenderTarget2D und rendert die Welt. JPEG setzt FNA_GRAPHICS_JPEG_SAVE_QUALITY vorübergehend mit Wiederherstellung; PNG SaveAsPng. Fehler innerhalb von TakeScreenshot werden protokolliert und als 0 angegeben.

<a name="uo-snap-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-snap-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Snap();
UO.Print("Snap: " + Convert.ToString(result));
```

<a name="uo-snap-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Speichert einen Schnappschuss des Grafikfensters des Clients.

```csharp
UO.Print(UO.Snap());
```

<a name="uo-snap-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- TakeScreenshot schreibt in ExecutablePath/Data/Client/Screenshots, löscht ungültige Namenszeichen, wählt den Namen automatisch nach Datum aus, wenn er leer ist, fügt _2/_3 hinzu, wenn eine Datei vorhanden ist. Ein beliebiger absoluter Pfad wird nicht verwendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

<a name="uo-snap-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Mit UI liest Backbuffer; ohne UI erstellt RenderTarget2D und rendert die Welt. JPEG setzt FNA_GRAPHICS_JPEG_SAVE_QUALITY vorübergehend mit Wiederherstellung; PNG SaveAsPng. Fehler innerhalb von TakeScreenshot werden protokolliert und als 0 angegeben.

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
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-snap-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-snap-uosnap--uosnap"></a>
#### `UO.Snap()` — `UO.Snap()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](DE-Runtime-Helpers-D#helper-dc807891033dd955).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](DE-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(null, 100, true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Snap() => bridge.Snap(null, 100, true);
```

<a name="uo-snap-uosnapname--uosnapstring"></a>
#### `UO.Snap(name)` — `UO.Snap(String)`

**Parameter:** `name` (String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](DE-Runtime-Helpers-D#helper-df92ca5d6a13eed2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](DE-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, 100, true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name) => bridge.Snap(name, 100, true);
```

<a name="uo-snap-uosnapname-quality--uosnapstringinteger"></a>
#### `UO.Snap(name, quality)` — `UO.Snap(String,Integer)`

**Parameter:** `name` (String), `quality` (Integer)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](DE-Runtime-Helpers-7#helper-73e809a5f83cd494).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](DE-Runtime-Helpers-2#helper-2a14269a99e31840): `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality) => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true);
```

<a name="uo-snap-uosnapfile-quality-includeui--uosnapanyanyany"></a>
#### `UO.Snap(file, quality, includeUI)` — `UO.Snap(Any,Any,Any)`

**Parameter:** `file` (Any), `quality` (Any), `includeUI` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Snap]`](DE-Runtime-Helpers-B#helper-bd5c7087ebd39f47).
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](DE-Runtime-Helpers-7#helper-7a14a2c9e3eca7f4): `Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#helper-62aab63838058ca3): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](DE-Runtime-Helpers-D#helper-d641fd02d4c58eac): `ToBoolean(values[2])`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textclear"></a>
## UO.TextClear

[Українська](UO-Topic-client-ui#uo-textclear) · [Русский](RU-UO-Topic-client-ui#uo-textclear) · [English](EN-UO-Topic-client-ui#uo-textclear) · [Deutsch](DE-UO-Topic-client-ui#uo-textclear) · [Français](FR-UO-Topic-client-ui#uo-textclear) · [Italiano](IT-UO-Topic-client-ui#uo-textclear) · [Español](ES-UO-Topic-client-ui#uo-textclear) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textclear) · [日本語](JA-UO-Topic-client-ui#uo-textclear) · [한국어](KO-UO-Topic-client-ui#uo-textclear)

<a name="uo-textclear-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.TextClear();
```

Löscht den Puffer des lokalen Textfensters.

<a name="uo-textclear-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-textclear-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-textclear-verhalten"></a>
### Verhalten

- Löscht _textWindow; Wenn das Fenster geöffnet war, wird es erneut mit einer leeren Liste angezeigt. Ein geschlossenes Fenster bleibt geschlossen. Das Client-Protokoll wird nicht gelöscht.
- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

<a name="uo-textclear-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-textclear-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.TextClear");
UO.TextClear();
```

<a name="uo-textclear-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Löscht den Puffer des lokalen Textfensters.

```csharp
UO.TextClear();
```

<a name="uo-textclear-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Löscht _textWindow; Wenn das Fenster geöffnet war, wird es erneut mit einer leeren Liste angezeigt. Ein geschlossenes Fenster bleibt geschlossen. Das Client-Protokoll wird nicht gelöscht.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Old line");
    UO.TextClear();
    return null;
}
```

<a name="uo-textclear-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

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
        UO.TextClose();
        UO.TextClear();
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textclear-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-textclear-uotextclear--uotextclear"></a>
#### `UO.TextClear()` — `UO.TextClear()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClear`](DE-Runtime-Helpers-0#helper-009cc8c5e186a5b0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](DE-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void TextClear() => bridge.TextClear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textclose"></a>
## UO.TextClose

[Українська](UO-Topic-client-ui#uo-textclose) · [Русский](RU-UO-Topic-client-ui#uo-textclose) · [English](EN-UO-Topic-client-ui#uo-textclose) · [Deutsch](DE-UO-Topic-client-ui#uo-textclose) · [Français](FR-UO-Topic-client-ui#uo-textclose) · [Italiano](IT-UO-Topic-client-ui#uo-textclose) · [Español](ES-UO-Topic-client-ui#uo-textclose) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textclose) · [日本語](JA-UO-Topic-client-ui#uo-textclose) · [한국어](KO-UO-Topic-client-ui#uo-textclose)

<a name="uo-textclose-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.TextClose();
```

Schließt das lokale Textfenster und speichert den Puffer.

<a name="uo-textclose-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-textclose-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-textclose-verhalten"></a>
### Verhalten

- Setzt _textWindowOpen=false und entsorgt das vorhandene YokoTextWindowGump. Die _textWindow-Liste wird nicht gelöscht; TextOpen zeigt seine Linien wieder an.
- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

<a name="uo-textclose-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-textclose-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.TextClose");
UO.TextClose();
```

<a name="uo-textclose-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Schließt das lokale Textfenster und speichert den Puffer.

```csharp
UO.TextClose();
```

<a name="uo-textclose-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Setzt _textWindowOpen=false und entsorgt das vorhandene YokoTextWindowGump. Die _textWindow-Liste wird nicht gelöscht; TextOpen zeigt seine Linien wieder an.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Retained line");
    UO.TextClose();
    return null;
}
```

<a name="uo-textclose-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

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
        UO.TextPrint("Retained line");
        UO.TextClose();
        UO.Wait(250);
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textclose-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-textclose-uotextclose--uotextclose"></a>
#### `UO.TextClose()` — `UO.TextClose()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClose`](DE-Runtime-Helpers-9#helper-943f68a281f99c3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClose`](DE-Runtime-Helpers-C#helper-ca59d5df4fb0f279): `bridge.TextClose()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void TextClose() => bridge.TextClose();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textopen"></a>
## UO.TextOpen

[Українська](UO-Topic-client-ui#uo-textopen) · [Русский](RU-UO-Topic-client-ui#uo-textopen) · [English](EN-UO-Topic-client-ui#uo-textopen) · [Deutsch](DE-UO-Topic-client-ui#uo-textopen) · [Français](FR-UO-Topic-client-ui#uo-textopen) · [Italiano](IT-UO-Topic-client-ui#uo-textopen) · [Español](ES-UO-Topic-client-ui#uo-textopen) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textopen) · [日本語](JA-UO-Topic-client-ui#uo-textopen) · [한국어](KO-UO-Topic-client-ui#uo-textopen)

<a name="uo-textopen-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.TextOpen();
```

Öffnet ein lokales Textfenster.

<a name="uo-textopen-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="uo-textopen-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-textopen-verhalten"></a>
### Verhalten

- Speichert _textWindowOpen=true und ruft YokoTextWindowGump.Show mit dem aktuellen _textWindow auf. Der Puffer wird nicht gelöscht; Beim erneuten Öffnen werden die akkumulierten Zeilen angezeigt.
- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

<a name="uo-textopen-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-textopen-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.TextOpen");
UO.TextOpen();
```

<a name="uo-textopen-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Öffnet ein lokales Textfenster.

```csharp
UO.TextOpen();
```

<a name="uo-textopen-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Speichert _textWindowOpen=true und ruft YokoTextWindowGump.Show mit dem aktuellen _textWindow auf. Der Puffer wird nicht gelöscht; Beim erneuten Öffnen werden die akkumulierten Zeilen angezeigt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Example");
    UO.TextOpen();
    return null;
}
```

<a name="uo-textopen-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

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
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textopen-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-textopen-uotextopen--uotextopen"></a>
#### `UO.TextOpen()` — `UO.TextOpen()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.TextOpen`](DE-Runtime-Helpers-6#helper-68926b02930238ec).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](DE-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void TextOpen() => bridge.TextOpen();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textprint"></a>
## UO.TextPrint

[Українська](UO-Topic-client-ui#uo-textprint) · [Русский](RU-UO-Topic-client-ui#uo-textprint) · [English](EN-UO-Topic-client-ui#uo-textprint) · [Deutsch](DE-UO-Topic-client-ui#uo-textprint) · [Français](FR-UO-Topic-client-ui#uo-textprint) · [Italiano](IT-UO-Topic-client-ui#uo-textprint) · [Español](ES-UO-Topic-client-ui#uo-textprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textprint) · [日本語](JA-UO-Topic-client-ui#uo-textprint) · [한국어](KO-UO-Topic-client-ui#uo-textprint)

<a name="uo-textprint-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.TextPrint(object? text);
```

Fügt eine Zeile zu einem lokalen Textfenster hinzu und öffnet es.

<a name="uo-textprint-parameter"></a>
### Parameter

- `text` – Text bis ToString; als übermittelt gespeichert.

<a name="uo-textprint-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="uo-textprint-verhalten"></a>
### Verhalten

- Am Limit entfernt MaxTextWindowLines=2000 alte Zeilen, fügt dann Text oder eine leere Zeile hinzu, setzt _textWindowOpen=true und zeigt das Fenster an. Dies ist kein UO.Print im Protokoll und keine Anspielung auf den Server.
- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

<a name="uo-textprint-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-textprint-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.TextPrint");
UO.TextPrint("Example");
```

<a name="uo-textprint-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fügt eine Zeile zu einem lokalen Textfenster hinzu und öffnet es.

```csharp
UO.TextPrint("Example");
```

<a name="uo-textprint-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Am Limit entfernt MaxTextWindowLines=2000 alte Zeilen, fügt dann Text oder eine leere Zeile hinzu, setzt _textWindowOpen=true und zeigt das Fenster an. Dies ist kein UO.Print im Protokoll und keine Anspielung auf den Server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Line 1";
    UO.TextPrint(message);
    UO.TextPrint("Line 2");
    return null;
}
```

<a name="uo-textprint-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die Aktion ist lokale Schnittstelle/Puffer; Es gibt keine Netzwerknachricht oder Serverbestätigung.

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
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textprint-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-textprint-uotextprinttext--uotextprintstring"></a>
#### `UO.TextPrint(text)` — `UO.TextPrint(String)`

**Parameter:** `text` (String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.TextPrint`](DE-Runtime-Helpers-C#helper-c869807c1683b0ea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](DE-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(text)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text) => bridge.TextPrint(text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-updatefigure"></a>
## UO.UpdateFigure

[Українська](UO-Topic-client-ui#uo-updatefigure) · [Русский](RU-UO-Topic-client-ui#uo-updatefigure) · [English](EN-UO-Topic-client-ui#uo-updatefigure) · [Deutsch](DE-UO-Topic-client-ui#uo-updatefigure) · [Français](FR-UO-Topic-client-ui#uo-updatefigure) · [Italiano](IT-UO-Topic-client-ui#uo-updatefigure) · [Español](ES-UO-Topic-client-ui#uo-updatefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-updatefigure) · [日本語](JA-UO-Topic-client-ui#uo-updatefigure) · [한국어](KO-UO-Topic-client-ui#uo-updatefigure)

<a name="uo-updatefigure-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.UpdateFigure(object? figureID, object? figure);
```

Ersetzt die Beschreibung einer vorhandenen lokalen Kartenfigur.

<a name="uo-updatefigure-parameter"></a>
### Parameter

- `figureID` - int ID im Zustand. MapFigures wurde von AddFigure empfangen. Unbekannt ID ergibt 0.
- `figure` – Array oder String mit |: [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]. Mindestens erste 9 numerische Felder; worldNum ist standardmäßig die aktuelle Karte, der Text ist standardmäßig leer.
- `figure[0] (kind)` – Art sollte 0..4 sein, Koordinate – 0..1, FigureID – positiv. WorldMapGump.SetYokoMapFigure gibt 0 zurück, wenn diese Grenzen verletzt werden.
- `figure[1] (coord)` – Art sollte 0..4 sein, Koordinate – 0..1, FigureID – positiv. WorldMapGump.SetYokoMapFigure gibt 0 zurück, wenn diese Grenzen verletzt werden.

<a name="uo-updatefigure-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – Parsing war erfolgreich und Bridge. SetMapFigure gab ein Ergebnis ungleich Null zurück, woraufhin der Datensatz aktualisiert wurde; 0 – nein ID, Struktur-/numerischer Textfeldfehler oder Brücke fehlgeschlagen.

<a name="uo-updatefigure-verhalten"></a>
### Verhalten

- TryMapFigureArg akzeptiert Array oder |string. Die ersten 9-Felder werden konvertiert; Numerischer Text wird durch TryStr2Int geprüft. Nicht unterstützte Ansicht/Kurznotation – 0, andere Ansichtskonvertierungsfehler können das Skript beschädigen.
- Bei einem Ausfall der Bridge wird der vorhandene Laufzeiteintrag nicht ersetzt. Bei Erfolg werden SerializeMapFigure mit 10 numerischen Feldern und Text gespeichert. Die Figur ist nur lokal, kein Serverelement.
- Art: 0 Linie, 1 Ellipse (32 Kontursegment), 2 Rechteckkontur, 3 Pfeil, 4 Text. coord=0 – Weltkoordinaten mit Konvertierung in die Karte, coord=1 – Pixel relativ zum Kartenzeichnungsbereich. x1/y1 und x2/y2 – Enden/Grenzen; für den Weltpfeil legt x2=y2=0 den Anfang des Spielers und das Ziel von x1/y1 fest. Farbe – 0x00BBGGRR (Moll byte Rot), Umrissfarbe. brushColor/brushStyle werden gespeichert, aber beim Rendern werden sie nicht gelesen: Es gibt keine Füllung. worldNum<0 wird auf jeder Karte angezeigt, ansonsten nur auf der angegebenen. Der Text wird am ersten Punkt (+3 Pixel für Nicht-Text-Formen) in der Kartenschriftart gezeichnet, nicht in der Umrissfarbe.
- WorldMapGump speichert Bilder im statischen Wörterbuch des Prozesses. Reguläre Skripte/Chats/Makros einer Welt/eines Profils verwenden ein gemeinsames GetPersistentState und einen Zähler ID; Einzelne Manager-Prozesse teilen keine Zeichnungen. World.Clear/YokoScripts.Clear und der Ladeprofilstatus löschen oder stellen dieses Wörterbuch nicht wieder her (der Loader stellt nur UserStatics wieder her). Daher können Zeichnungen unter Berücksichtigung von worldNum einen Welt-/Profilwechsel im selben Prozess überstehen; Der neue Zustand kann eine bereits vorhandene ID-Zeichnung erneut hervorheben. ClearFigures löscht explizit Zeichnungen und aktuelle Zustandsdatensätze. Erfolg – ​​Daten werden geschrieben/gelöscht, kein Anzeigenachweis.

<a name="uo-updatefigure-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-updatefigure-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

```csharp
object?[] figure = { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 };
var id = UO.AddFigure(figure);
figure[8] = 65280;
UO.Print("Updated flag: " + Convert.ToString(UO.UpdateFigure(id, figure)));
```

<a name="uo-updatefigure-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ersetzt die Beschreibung einer vorhandenen lokalen Kartenfigur.

```csharp
dynamic[] figure = new dynamic[checked((int)(8) + 1)];
figure[0] = 0;
figure[1] = 0;
figure[2] = 100;
figure[3] = 100;
figure[4] = 101;
figure[5] = 101;
figure[6] = 0;
figure[7] = 0;
figure[8] = 0;
UO.Print(UO.UpdateFigure(1, figure));
```

<a name="uo-updatefigure-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- TryMapFigureArg akzeptiert Array oder |string. Die ersten 9-Felder werden konvertiert; Numerischer Text wird durch TryStr2Int geprüft. Nicht unterstützte Ansicht/Kurznotation – 0, andere Ansichtskonvertierungsfehler können das Skript beschädigen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.UpdateFigure(id, figure));
        UO.RemoveFigure(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-updatefigure-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bei einem Ausfall der Bridge wird der vorhandene Laufzeiteintrag nicht ersetzt. Bei Erfolg werden SerializeMapFigure mit 10 numerischen Feldern und Text gespeichert. Die Figur ist nur lokal, kein Serverelement.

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
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-updatefigure-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-updatefigure-uoupdatefigurefigureid-figure--uoupdatefigureanyany"></a>
#### `UO.UpdateFigure(figureID, figure)` — `UO.UpdateFigure(Any,Any)`

**Parameter:** `figureID` (Any), `figure` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-8#helper-8bc5c88d4cb43eac).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](DE-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(1, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](DE-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](DE-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "updatefigure":

                {

                    int id = Arg(0);

                    if (!state.MapFigures.ContainsKey(id) || !TryMapFigureArg(1, out int[] figure, out string figureText))

                        return InjectionValue.False;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.False;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return InjectionValue.True;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
