[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# Kunde UI

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

Meldungen anzeigen, Fenster warten, Objekte anzeigen und IDE öffnen. Diese Schritte ersetzen nicht das Senden von Sprache an den Server.

## Abschnitte

| Thema | Befehle und Erklärungen |
| --- | --- |
| Print | [UO.Print](DE-UO-Topic-client-ui#uoprint-1) |
| ClientPrint | [UO.ClientPrint](DE-UO-Topic-client-ui#uoclientprint) |
| Info Window | [UO.FillInfoWindow](DE-UO-Topic-client-ui#uofillinfowindow-1) · [UO.ClearInfoWindow](DE-UO-Topic-client-ui#uoclearinfowindow) · [UO.FillNewWindow](DE-UO-Topic-client-ui#uofillnewwindow) |
| Text Window | [UO.TextOpen](DE-UO-Topic-client-ui#uotextopen) · [UO.TextPrint](DE-UO-Topic-client-ui#uotextprint) · [UO.TextClear](DE-UO-Topic-client-ui#uotextclear) · [UO.TextClose](DE-UO-Topic-client-ui#uotextclose) |
| Einfache Gumps | [UO.CloseSimpleGump](DE-UO-Topic-client-ui#uoclosesimplegump) |
| Close UI Window | [UO.CloseClientUIWindow](DE-UO-Topic-client-ui#uocloseclientuiwindow) |
| Circle Transparency | [UO.CircleTrans](DE-UO-Topic-client-ui#uocircletrans) |
| Show Z | [UO.SetShowZ](DE-UO-Topic-client-ui#uosetshowz) |
| Open IDE | [UO.OpenIDE](DE-UO-Topic-client-ui#uoopenide) |

<a id="все-команды-темы"></a>
## Alle Theme-Befehle

### Nachrichten

[UO.Print](DE-UO-Topic-client-ui#uoprint-1) · [UO.ClientPrint](DE-UO-Topic-client-ui#uoclientprint) · [UO.ClientPrintEx](DE-UO-Topic-client-ui#uoclientprintex) · [UO.CharPrint](DE-UO-Topic-client-ui#uocharprint) · [UO.ColorPrint](DE-UO-Topic-client-ui#uocolorprint) · [UO.ConsolePrint](DE-UO-Topic-client-ui#uoconsoleprint) · [UO.ServerPrint](DE-UO-Topic-client-ui#uoserverprint) · [UO.SetSilentMode](DE-UO-Topic-client-ui#uosetsilentmode) · [UO.ConColor](DE-UO-Topic-client-ui#uoconcolor) · [UO.FontColor](DE-UO-Topic-client-ui#uofontcolor)

### Windows

[UO.ClearInfoWindow](DE-UO-Topic-client-ui#uoclearinfowindow) · [UO.FillInfoWindow](DE-UO-Topic-client-ui#uofillinfowindow-1) · [UO.FillNewWindow](DE-UO-Topic-client-ui#uofillnewwindow) · [UO.TextOpen](DE-UO-Topic-client-ui#uotextopen) · [UO.TextClear](DE-UO-Topic-client-ui#uotextclear) · [UO.TextClose](DE-UO-Topic-client-ui#uotextclose) · [UO.TextPrint](DE-UO-Topic-client-ui#uotextprint) · [UO.CloseSimpleGump](DE-UO-Topic-client-ui#uoclosesimplegump) · [UO.CloseClientUIWindow](DE-UO-Topic-client-ui#uocloseclientuiwindow) · [UO.ShowJournal](DE-UO-Topic-client-ui#uoshowjournal) · [UO.OpenIDE](DE-UO-Topic-client-ui#uoopenide) · [UO.HelpRequest](DE-UO-Topic-client-ui#uohelprequest) · [UO.ActivateHandle](DE-UO-Topic-client-ui#uoactivatehandle) · [UO.CloseHandle](DE-UO-Topic-client-ui#uoclosehandle) · [UO.Snap](DE-UO-Topic-client-ui#uosnap)

### Objektanzeige

[UO.Hide](DE-UO-Topic-client-ui#uohide) · [UO.ClientHide](DE-UO-Topic-client-ui#uoclienthide) · [UO.ClientMarkChar](DE-UO-Topic-client-ui#uoclientmarkchar) · [UO.CircleTrans](DE-UO-Topic-client-ui#uocircletrans) · [UO.SetShowZ](DE-UO-Topic-client-ui#uosetshowz) · [UO.Morph](DE-UO-Topic-client-ui#uomorph)

### Zahlen

[UO.AddFigure](DE-UO-Topic-client-ui#uoaddfigure) · [UO.UpdateFigure](DE-UO-Topic-client-ui#uoupdatefigure) · [UO.RemoveFigure](DE-UO-Topic-client-ui#uoremovefigure) · [UO.ClearFigures](DE-UO-Topic-client-ui#uoclearfigures)

## Beispiele zum Thema

Jede Befehlskarte verfügt über mehrere unabhängige Szenarien: Direktcode, Funktionen und Klassen. Nachfolgend finden Sie ausgewählte kurze Szenarien; Einschränkungen und eine vollständige Analyse sind geplant.

### UO.Print

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-client-ui#uoprint-1)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[Parameter, Ergebnis und alle Szenarien](DE-UO-Topic-client-ui#uofillinfowindow-1)

```csharp
UO.FillInfoWindow("Status ready");
```

## Vollständige Befehlsreferenz

---

<a name="uo-activatehandle"></a>
## UO.ActivateHandle

[Українська](UO-Topic-client-ui#uoactivatehandle) · [Русский](RU-UO-Topic-client-ui#uoactivatehandle) · [English](EN-UO-Topic-client-ui#uoactivatehandle) · [Deutsch](DE-UO-Topic-client-ui#uoactivatehandle) · [Français](FR-UO-Topic-client-ui#uoactivatehandle) · [Italiano](IT-UO-Topic-client-ui#uoactivatehandle) · [Español](ES-UO-Topic-client-ui#uoactivatehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoactivatehandle) · [日本語](JA-UO-Topic-client-ui#uoactivatehandle) · [한국어](KO-UO-Topic-client-ui#uoactivatehandle)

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
- [`InjectionScript.Runtime.InjectionApiUO.ActivateHandle`](DE-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoactivatehandle).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle`](DE-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeactivatehandle): `bridge.ActivateHandle()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => bridge.ActivateHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-addfigure"></a>
## UO.AddFigure

[Українська](UO-Topic-client-ui#uoaddfigure) · [Русский](RU-UO-Topic-client-ui#uoaddfigure) · [English](EN-UO-Topic-client-ui#uoaddfigure) · [Deutsch](DE-UO-Topic-client-ui#uoaddfigure) · [Français](FR-UO-Topic-client-ui#uoaddfigure) · [Italiano](IT-UO-Topic-client-ui#uoaddfigure) · [Español](ES-UO-Topic-client-ui#uoaddfigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoaddfigure) · [日本語](JA-UO-Topic-client-ui#uoaddfigure) · [한국어](KO-UO-Topic-client-ui#uoaddfigure)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytrymapfigurearg): `TryMapFigureArg(0, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](DE-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgesetmapfigure): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](DE-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityserializemapfigure): `SerializeMapFigure(figure, figureText)`.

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

[Українська](UO-Topic-client-ui#uocharprint) · [Русский](RU-UO-Topic-client-ui#uocharprint) · [English](EN-UO-Topic-client-ui#uocharprint) · [Deutsch](DE-UO-Topic-client-ui#uocharprint) · [Français](FR-UO-Topic-client-ui#uocharprint) · [Italiano](IT-UO-Topic-client-ui#uocharprint) · [Español](ES-UO-Topic-client-ui#uocharprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uocharprint) · [日本語](JA-UO-Topic-client-ui#uocharprint) · [한국어](KO-UO-Topic-client-ui#uocharprint)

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
- [UO.Print](DE-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](DE-UO-Topic-client-ui#uocharprint) · [UO.ClientPrintEx](DE-UO-Topic-client-ui#uoclientprintex) · [UO.AddToSystemJournalEx](DE-UO-Topic-journal#uoaddtosystemjournalex)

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
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](DE-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuocharprint).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](DE-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuocharprint): `CharPrint(bridge.Self, color, msg)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```

<a name="uo-charprint-uocharprintcolor-msg--uocharprintstringstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(String,String)`

**Parameter:** `color` (Integer/String), `msg` (String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](DE-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuocharprint).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](DE-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuocharprint): `CharPrint(bridge.Self, NumberConversions.ToInt(color), msg)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-9#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```

<a name="uo-charprint-uocharprintid-color-msg--uocharprintanyanyany"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Any,Any,Any)`

**Parameter:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](DE-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuocharprint).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](DE-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuocharprint): `CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.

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
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](DE-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuocharprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint`](DE-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgecharprint): `bridge.CharPrint(id, color, msg)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => bridge.CharPrint(id, color, msg);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-circletrans"></a>
## UO.CircleTrans

[Українська](UO-Topic-client-ui#uocircletrans) · [Русский](RU-UO-Topic-client-ui#uocircletrans) · [English](EN-UO-Topic-client-ui#uocircletrans) · [Deutsch](DE-UO-Topic-client-ui#uocircletrans) · [Français](FR-UO-Topic-client-ui#uocircletrans) · [Italiano](IT-UO-Topic-client-ui#uocircletrans) · [Español](ES-UO-Topic-client-ui#uocircletrans) · [繁體中文](ZH-TW-UO-Topic-client-ui#uocircletrans) · [日本語](JA-UO-Topic-client-ui#uocircletrans) · [한국어](KO-UO-Topic-client-ui#uocircletrans)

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
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](DE-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuocircletrans).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgecircletrans): `bridge.CircleTrans()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```

<a name="uo-circletrans-uocircletransenabled--uocircletransinteger"></a>
#### `UO.CircleTrans(enabled)` — `UO.CircleTrans(Integer)`

**Parameter:** `enabled` (Integer)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](DE-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuocircletrans).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](DE-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgecircletrans): `bridge.CircleTrans(enabled)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearfigures"></a>
## UO.ClearFigures

[Українська](UO-Topic-client-ui#uoclearfigures) · [Русский](RU-UO-Topic-client-ui#uoclearfigures) · [English](EN-UO-Topic-client-ui#uoclearfigures) · [Deutsch](DE-UO-Topic-client-ui#uoclearfigures) · [Français](FR-UO-Topic-client-ui#uoclearfigures) · [Italiano](IT-UO-Topic-client-ui#uoclearfigures) · [Español](ES-UO-Topic-client-ui#uoclearfigures) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclearfigures) · [日本語](JA-UO-Topic-client-ui#uoclearfigures) · [한국어](KO-UO-Topic-client-ui#uoclearfigures)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`](DE-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeclearmapfigures): `bridge.ClearMapFigures()`.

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

[Українська](UO-Topic-client-ui#uoclearinfowindow) · [Русский](RU-UO-Topic-client-ui#uoclearinfowindow) · [English](EN-UO-Topic-client-ui#uoclearinfowindow) · [Deutsch](DE-UO-Topic-client-ui#uoclearinfowindow) · [Français](FR-UO-Topic-client-ui#uoclearinfowindow) · [Italiano](IT-UO-Topic-client-ui#uoclearinfowindow) · [Español](ES-UO-Topic-client-ui#uoclearinfowindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclearinfowindow) · [日本語](JA-UO-Topic-client-ui#uoclearinfowindow) · [한국어](KO-UO-Topic-client-ui#uoclearinfowindow)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgetextclear): `bridge.TextClear()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clienthide"></a>
## UO.ClientHide

[Українська](UO-Topic-client-ui#uoclienthide) · [Русский](RU-UO-Topic-client-ui#uoclienthide) · [English](EN-UO-Topic-client-ui#uoclienthide) · [Deutsch](DE-UO-Topic-client-ui#uoclienthide) · [Français](FR-UO-Topic-client-ui#uoclienthide) · [Italiano](IT-UO-Topic-client-ui#uoclienthide) · [Español](ES-UO-Topic-client-ui#uoclienthide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclienthide) · [日本語](JA-UO-Topic-client-ui#uoclienthide) · [한국어](KO-UO-Topic-client-ui#uoclienthide)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](DE-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgeclienthide): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientmarkchar"></a>
## UO.ClientMarkChar

[Українська](UO-Topic-client-ui#uoclientmarkchar) · [Русский](RU-UO-Topic-client-ui#uoclientmarkchar) · [English](EN-UO-Topic-client-ui#uoclientmarkchar) · [Deutsch](DE-UO-Topic-client-ui#uoclientmarkchar) · [Français](FR-UO-Topic-client-ui#uoclientmarkchar) · [Italiano](IT-UO-Topic-client-ui#uoclientmarkchar) · [Español](ES-UO-Topic-client-ui#uoclientmarkchar) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclientmarkchar) · [日本語](JA-UO-Topic-client-ui#uoclientmarkchar) · [한국어](KO-UO-Topic-client-ui#uoclientmarkchar)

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
- [`InjectionScript.Runtime.InjectionApiUO.ClientMarkChar`](DE-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclientmarkchar).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`](DE-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeclientmarkchar): `bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(actionIndex)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)

            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprint"></a>
## UO.ClientPrint

[Українська](UO-Topic-client-ui#uoclientprint) · [Русский](RU-UO-Topic-client-ui#uoclientprint) · [English](EN-UO-Topic-client-ui#uoclientprint) · [Deutsch](DE-UO-Topic-client-ui#uoclientprint) · [Français](FR-UO-Topic-client-ui#uoclientprint) · [Italiano](IT-UO-Topic-client-ui#uoclientprint) · [Español](ES-UO-Topic-client-ui#uoclientprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclientprint) · [日本語](JA-UO-Topic-client-ui#uoclientprint) · [한국어](KO-UO-Topic-client-ui#uoclientprint)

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
- [UO.Print](DE-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](DE-UO-Topic-client-ui#uocharprint) · [UO.Say](DE-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](DE-UO-Topic-client-ui#uoconcolor)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-4).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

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

[Українська](UO-Topic-client-ui#uoclientprintex) · [Русский](RU-UO-Topic-client-ui#uoclientprintex) · [English](EN-UO-Topic-client-ui#uoclientprintex) · [Deutsch](DE-UO-Topic-client-ui#uoclientprintex) · [Français](FR-UO-Topic-client-ui#uoclientprintex) · [Italiano](IT-UO-Topic-client-ui#uoclientprintex) · [Español](ES-UO-Topic-client-ui#uoclientprintex) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclientprintex) · [日本語](JA-UO-Topic-client-ui#uoclientprintex) · [한국어](KO-UO-Topic-client-ui#uoclientprintex)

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
- [UO.Print](DE-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](DE-UO-Topic-client-ui#uocharprint) · [UO.ClientPrintEx](DE-UO-Topic-client-ui#uoclientprintex) · [UO.AddToSystemJournalEx](DE-UO-Topic-journal#uoaddtosystemjournalex)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](DE-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgecharprintex): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(3)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closeclientuiwindow"></a>
## UO.CloseClientUIWindow

[Українська](UO-Topic-client-ui#uocloseclientuiwindow) · [Русский](RU-UO-Topic-client-ui#uocloseclientuiwindow) · [English](EN-UO-Topic-client-ui#uocloseclientuiwindow) · [Deutsch](DE-UO-Topic-client-ui#uocloseclientuiwindow) · [Français](FR-UO-Topic-client-ui#uocloseclientuiwindow) · [Italiano](IT-UO-Topic-client-ui#uocloseclientuiwindow) · [Español](ES-UO-Topic-client-ui#uocloseclientuiwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uocloseclientuiwindow) · [日本語](JA-UO-Topic-client-ui#uocloseclientuiwindow) · [한국어](KO-UO-Topic-client-ui#uocloseclientuiwindow)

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
- Für serverseitige Dialoge studieren Sie [UO.CloseSimpleGump](DE-UO-Topic-client-ui#uoclosesimplegump) und [UO.NumGumpButton](DE-UO-Topic-gumps#uonumgumpbutton); die Codes 0..3 dieses Befehls gelten dort nicht.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`](DE-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgecloseclientwindow): `bridge.CloseClientWindow(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "closeclientuiwindow": bridge.CloseClientWindow(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closehandle"></a>
## UO.CloseHandle

[Українська](UO-Topic-client-ui#uoclosehandle) · [Русский](RU-UO-Topic-client-ui#uoclosehandle) · [English](EN-UO-Topic-client-ui#uoclosehandle) · [Deutsch](DE-UO-Topic-client-ui#uoclosehandle) · [Français](FR-UO-Topic-client-ui#uoclosehandle) · [Italiano](IT-UO-Topic-client-ui#uoclosehandle) · [Español](ES-UO-Topic-client-ui#uoclosehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclosehandle) · [日本語](JA-UO-Topic-client-ui#uoclosehandle) · [한국어](KO-UO-Topic-client-ui#uoclosehandle)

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
- [`InjectionScript.Runtime.InjectionApiUO.CloseHandle`](DE-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclosehandle).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](DE-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgeclosehandle): `bridge.CloseHandle()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => bridge.CloseHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closesimplegump"></a>
## UO.CloseSimpleGump

[Українська](UO-Topic-client-ui#uoclosesimplegump) · [Русский](RU-UO-Topic-client-ui#uoclosesimplegump) · [English](EN-UO-Topic-client-ui#uoclosesimplegump) · [Deutsch](DE-UO-Topic-client-ui#uoclosesimplegump) · [Français](FR-UO-Topic-client-ui#uoclosesimplegump) · [Italiano](IT-UO-Topic-client-ui#uoclosesimplegump) · [Español](ES-UO-Topic-client-ui#uoclosesimplegump) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclosesimplegump) · [日本語](JA-UO-Topic-client-ui#uoclosesimplegump) · [한국어](KO-UO-Topic-client-ui#uoclosesimplegump)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-3).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](DE-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeclosesimplegump): `bridge.CloseSimpleGump(Arg(0))`.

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

[Українська](UO-Topic-client-ui#uocolorprint) · [Русский](RU-UO-Topic-client-ui#uocolorprint) · [English](EN-UO-Topic-client-ui#uocolorprint) · [Deutsch](DE-UO-Topic-client-ui#uocolorprint) · [Français](FR-UO-Topic-client-ui#uocolorprint) · [Italiano](IT-UO-Topic-client-ui#uocolorprint) · [Español](ES-UO-Topic-client-ui#uocolorprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uocolorprint) · [日本語](JA-UO-Topic-client-ui#uocolorprint) · [한국어](KO-UO-Topic-client-ui#uocolorprint)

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
- [UO.Print](DE-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](DE-UO-Topic-client-ui#uocharprint) · [UO.Say](DE-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](DE-UO-Topic-client-ui#uoconcolor)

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
- [`InjectionScript.Runtime.InjectionApiUO.ColorPrint`](DE-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocolorprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](DE-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeprint): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `msg.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ColorPrint(InjectionValue color, InjectionValue msg) => bridge.Print(NumberConversions.ToInt(color), msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-concolor"></a>
## UO.ConColor

[Українська](UO-Topic-client-ui#uoconcolor) · [Русский](RU-UO-Topic-client-ui#uoconcolor) · [English](EN-UO-Topic-client-ui#uoconcolor) · [Deutsch](DE-UO-Topic-client-ui#uoconcolor) · [Français](FR-UO-Topic-client-ui#uoconcolor) · [Italiano](IT-UO-Topic-client-ui#uoconcolor) · [Español](ES-UO-Topic-client-ui#uoconcolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoconcolor) · [日本語](JA-UO-Topic-client-ui#uoconcolor) · [한국어](KO-UO-Topic-client-ui#uoconcolor)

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
- [UO.Print](DE-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](DE-UO-Topic-client-ui#uocharprint) · [UO.Say](DE-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](DE-UO-Topic-client-ui#uoconcolor)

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
- [`InjectionScript.Runtime.InjectionApiUO.ConColor`](DE-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoconcolor).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.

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

[Українська](UO-Topic-client-ui#uoconsoleprint) · [Русский](RU-UO-Topic-client-ui#uoconsoleprint) · [English](EN-UO-Topic-client-ui#uoconsoleprint) · [Deutsch](DE-UO-Topic-client-ui#uoconsoleprint) · [Français](FR-UO-Topic-client-ui#uoconsoleprint) · [Italiano](IT-UO-Topic-client-ui#uoconsoleprint) · [Español](ES-UO-Topic-client-ui#uoconsoleprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoconsoleprint) · [日本語](JA-UO-Topic-client-ui#uoconsoleprint) · [한국어](KO-UO-Topic-client-ui#uoconsoleprint)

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
- [UO.Print](DE-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](DE-UO-Topic-client-ui#uocharprint) · [UO.Say](DE-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](DE-UO-Topic-client-ui#uoconcolor)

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
- [`InjectionScript.Runtime.InjectionApiUO.ConsolePrint`](DE-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoconsoleprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeprint): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `msg.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ConsolePrint(InjectionValue msg) => bridge.Print(msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fillinfowindow"></a>
## UO.FillInfoWindow

[Українська](UO-Topic-client-ui#uofillinfowindow-1) · [Русский](RU-UO-Topic-client-ui#uofillinfowindow-1) · [English](EN-UO-Topic-client-ui#uofillinfowindow-1) · [Deutsch](DE-UO-Topic-client-ui#uofillinfowindow-1) · [Français](FR-UO-Topic-client-ui#uofillinfowindow-1) · [Italiano](IT-UO-Topic-client-ui#uofillinfowindow-1) · [Español](ES-UO-Topic-client-ui#uofillinfowindow-1) · [繁體中文](ZH-TW-UO-Topic-client-ui#uofillinfowindow-1) · [日本語](JA-UO-Topic-client-ui#uofillinfowindow-1) · [한국어](KO-UO-Topic-client-ui#uofillinfowindow-1)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](DE-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgetextprint): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](DE-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgetextopen): `bridge.TextOpen()`.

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

[Українська](UO-Topic-client-ui#uofillnewwindow) · [Русский](RU-UO-Topic-client-ui#uofillnewwindow) · [English](EN-UO-Topic-client-ui#uofillnewwindow) · [Deutsch](DE-UO-Topic-client-ui#uofillnewwindow) · [Français](FR-UO-Topic-client-ui#uofillnewwindow) · [Italiano](IT-UO-Topic-client-ui#uofillnewwindow) · [Español](ES-UO-Topic-client-ui#uofillnewwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uofillnewwindow) · [日本語](JA-UO-Topic-client-ui#uofillnewwindow) · [한국어](KO-UO-Topic-client-ui#uofillnewwindow)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgetextclear): `bridge.TextClear()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](DE-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgetextprint): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](DE-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgetextopen): `bridge.TextOpen()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fontcolor"></a>
## UO.FontColor

[Українська](UO-Topic-client-ui#uofontcolor) · [Русский](RU-UO-Topic-client-ui#uofontcolor) · [English](EN-UO-Topic-client-ui#uofontcolor) · [Deutsch](DE-UO-Topic-client-ui#uofontcolor) · [Français](FR-UO-Topic-client-ui#uofontcolor) · [Italiano](IT-UO-Topic-client-ui#uofontcolor) · [Español](ES-UO-Topic-client-ui#uofontcolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uofontcolor) · [日本語](JA-UO-Topic-client-ui#uofontcolor) · [한국어](KO-UO-Topic-client-ui#uofontcolor)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-1).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, state.FontColor)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "fontcolor": state.FontColor = Arg(0, state.FontColor); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-helprequest"></a>
## UO.HelpRequest

[Українська](UO-Topic-client-ui#uohelprequest) · [Русский](RU-UO-Topic-client-ui#uohelprequest) · [English](EN-UO-Topic-client-ui#uohelprequest) · [Deutsch](DE-UO-Topic-client-ui#uohelprequest) · [Français](FR-UO-Topic-client-ui#uohelprequest) · [Italiano](IT-UO-Topic-client-ui#uohelprequest) · [Español](ES-UO-Topic-client-ui#uohelprequest) · [繁體中文](ZH-TW-UO-Topic-client-ui#uohelprequest) · [日本語](JA-UO-Topic-client-ui#uohelprequest) · [한국어](KO-UO-Topic-client-ui#uohelprequest)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](DE-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgehelprequest): `bridge.HelpRequest()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-hide"></a>
## UO.Hide

## C#-Signaturen

```csharp
void UO.Hide();
void UO.Hide(object? serial);
string UO.Hide(object? type, object? x, object? y);
string UO.Hide(object? type, object? x, object? y, object? z);
```

### Verhalten und Ergebnis

Hide blendet geladene Objekte lokal aus, ohne Hiding zu verwenden. Resend/Resync hebt dieses Ausblenden auf und stellt den vorherigen Zeichenstatus wieder her, auch nach mehrfachem Hide. Objektdaten und das serverseitige Hidden bleiben unverändert.

### Parameter

- `serial` — Seriennummer des Objekts oder gespeicherter Alias.
- `type` — Grafik-ID; -1 steht für jeden Typ an der Position.
- `x` — X-Weltkoordinate.
- `y` — Y-Weltkoordinate.
- `z` — Z-Höhe; die Kurzform verwendet 0.

Das Präfix wird in C# Scripts IDE festgelegt; # ist hier ein Beispiel. Parameter werden durch Leerzeichen getrennt, Text durch Anführungszeichen zusammengefasst. id bedeutet serial, type bedeutet graphic. xy x y [z] wählt das erste geladene Objekt am Ort; type allein den ersten passenden Treffer. Bei InfoTile(x,y,map) ist das dritte Argument die Karte, nicht Z.

### Chatbefehle

```text
#hide
#hide id 0x40001234
#hide type 0x0EED
#hide xy 1450 1690
#hide type 0x0EED xy 1450 1690 0
```

### Vollständige C#-Beispiele

Jeder Block ist eine vollständige .csx-Datei. Ersetzen Sie Beispiel-serials, Typen und Koordinaten. Parameterreihenfolge und benannte C#-Argumente folgen der Signatur.

### 1

```csharp
UO.Hide(0x40001234);
```

### 2

```csharp
UO.Print(UO.Hide(0x0EED, 1450, 1690, 0));
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
    UO.Hide(serial);
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Hide(0x40001234);
    }
}
```

### Interne Aufrufe

```text
CSharpGameApi.Hide
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.Hide
```

```text
ClassicUOInjectionApiBridge -> target / serial / type-position selection
  -> local hidden-object state -> renderer visibility
```

<a name="uo-hide-c-signaturen"></a>
<a name="uo-hide-parameter"></a>
<a name="uo-hide-rückgabewert"></a>
<a name="uo-hide-verhalten"></a>
<a name="uo-hide-eigenständige-c-skripte"></a>
<a name="uo-hide-einfaches-beispiel"></a>
<a name="uo-hide-1-verstecke-einen-gegenstand-in-einer-offenen-truhe--direktes-skript"></a>
<a name="uo-hide-2-gefundenen-stapel-im-rucksack-verstecken--skriptfunktion"></a>
<a name="uo-hide-3-ein-bestimmtes-element-aus-einem-gespeicherten-objekt-ausblenden--skriptklasse"></a>
<a name="uo-hide-4-entfernen-sie-das-gewand-vom-bild-und-lassen-sie-es-an--direktes-skript"></a>
<a name="uo-hide-implementierung-des-befehls"></a>
<a name="uo-hide-uohide--uohide"></a>
<a name="uo-hide-uohideserial--uohideany"></a>

---

<a name="uo-morph"></a>
## UO.Morph

[Українська](UO-Topic-client-ui#uomorph) · [Русский](RU-UO-Topic-client-ui#uomorph) · [English](EN-UO-Topic-client-ui#uomorph) · [Deutsch](DE-UO-Topic-client-ui#uomorph) · [Français](FR-UO-Topic-client-ui#uomorph) · [Italiano](IT-UO-Topic-client-ui#uomorph) · [Español](ES-UO-Topic-client-ui#uomorph) · [繁體中文](ZH-TW-UO-Topic-client-ui#uomorph) · [日本語](JA-UO-Topic-client-ui#uomorph) · [한국어](KO-UO-Topic-client-ui#uomorph)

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
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuomorph).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph`](DE-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgemorph): `bridge.Morph(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](DE-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuotimer): `Timer()`.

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
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](DE-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuomorph).
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuomorph): `Morph(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(type)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Morph(string type) => Morph(ResolveType(type));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-openide"></a>
## UO.OpenIDE

[Українська](UO-Topic-client-ui#uoopenide) · [Русский](RU-UO-Topic-client-ui#uoopenide) · [English](EN-UO-Topic-client-ui#uoopenide) · [Deutsch](DE-UO-Topic-client-ui#uoopenide) · [Français](FR-UO-Topic-client-ui#uoopenide) · [Italiano](IT-UO-Topic-client-ui#uoopenide) · [Español](ES-UO-Topic-client-ui#uoopenide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoopenide) · [日本語](JA-UO-Topic-client-ui#uoopenide) · [한국어](KO-UO-Topic-client-ui#uoopenide)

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
- [`InjectionScript.Runtime.InjectionApiUO.OpenIDE`](DE-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoopenide).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](DE-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeopenide): `bridge.OpenIDE(string.Empty)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE() => bridge.OpenIDE(string.Empty);
```

<a name="uo-openide-uoopenidefilepath--uoopenideany"></a>
#### `UO.OpenIDE(filePath)` — `UO.OpenIDE(Any)`

**Parameter:** `filePath` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenIDE`](DE-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoopenide).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](DE-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeopenide): `bridge.OpenIDE(filePath.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `filePath.ToString()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE(InjectionValue filePath) => bridge.OpenIDE(filePath.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-print"></a>
## UO.Print

[Українська](UO-Topic-client-ui#uoprint-1) · [Русский](RU-UO-Topic-client-ui#uoprint-1) · [English](EN-UO-Topic-client-ui#uoprint-1) · [Deutsch](DE-UO-Topic-client-ui#uoprint-1) · [Français](FR-UO-Topic-client-ui#uoprint-1) · [Italiano](IT-UO-Topic-client-ui#uoprint-1) · [Español](ES-UO-Topic-client-ui#uoprint-1) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoprint-1) · [日本語](JA-UO-Topic-client-ui#uoprint-1) · [한국어](KO-UO-Topic-client-ui#uoprint-1)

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
- [UO.Print](DE-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](DE-UO-Topic-client-ui#uocharprint) · [UO.Say](DE-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](DE-UO-Topic-client-ui#uoconcolor)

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
- [`InjectionScript.Runtime.InjectionApiUO.Print`](DE-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeprint): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `msg.ToString()`.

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
- [`InjectionScript.Runtime.InjectionApiUO.Print`](DE-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](DE-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeprint): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `msg.ToString()`.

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

[Українська](UO-Topic-client-ui#uoremovefigure) · [Русский](RU-UO-Topic-client-ui#uoremovefigure) · [English](EN-UO-Topic-client-ui#uoremovefigure) · [Deutsch](DE-UO-Topic-client-ui#uoremovefigure) · [Français](FR-UO-Topic-client-ui#uoremovefigure) · [Italiano](IT-UO-Topic-client-ui#uoremovefigure) · [Español](ES-UO-Topic-client-ui#uoremovefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoremovefigure) · [日本語](JA-UO-Topic-client-ui#uoremovefigure) · [한국어](KO-UO-Topic-client-ui#uoremovefigure)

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
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveMapFigure`](DE-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgeremovemapfigure): `bridge.RemoveMapFigure(id)`.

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

[Українська](UO-Topic-client-ui#uoserverprint) · [Русский](RU-UO-Topic-client-ui#uoserverprint) · [English](EN-UO-Topic-client-ui#uoserverprint) · [Deutsch](DE-UO-Topic-client-ui#uoserverprint) · [Français](FR-UO-Topic-client-ui#uoserverprint) · [Italiano](IT-UO-Topic-client-ui#uoserverprint) · [Español](ES-UO-Topic-client-ui#uoserverprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoserverprint) · [日本語](JA-UO-Topic-client-ui#uoserverprint) · [한국어](KO-UO-Topic-client-ui#uoserverprint)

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
- [UO.Print](DE-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](DE-UO-Topic-client-ui#uocharprint) · [UO.Say](DE-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](DE-UO-Topic-client-ui#uoconcolor)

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
- [`InjectionScript.Runtime.InjectionApiUO.ServerPrint`](DE-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoserverprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](DE-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeserverprint): `bridge.ServerPrint(message)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setshowz"></a>
## UO.SetShowZ

[Українська](UO-Topic-client-ui#uosetshowz) · [Русский](RU-UO-Topic-client-ui#uosetshowz) · [English](EN-UO-Topic-client-ui#uosetshowz) · [Deutsch](DE-UO-Topic-client-ui#uosetshowz) · [Français](FR-UO-Topic-client-ui#uosetshowz) · [Italiano](IT-UO-Topic-client-ui#uosetshowz) · [Español](ES-UO-Topic-client-ui#uosetshowz) · [繁體中文](ZH-TW-UO-Topic-client-ui#uosetshowz) · [日本語](JA-UO-Topic-client-ui#uosetshowz) · [한국어](KO-UO-Topic-client-ui#uosetshowz)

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
- [`InjectionScript.Runtime.InjectionApiUO.SetShowZ`](DE-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuosetshowz).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(stateValue)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void SetShowZ(InjectionValue stateValue) => showZ = NumberConversions.ToInt(stateValue) != 0 ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setsilentmode"></a>
## UO.SetSilentMode

[Українська](UO-Topic-client-ui#uosetsilentmode) · [Русский](RU-UO-Topic-client-ui#uosetsilentmode) · [English](EN-UO-Topic-client-ui#uosetsilentmode) · [Deutsch](DE-UO-Topic-client-ui#uosetsilentmode) · [Français](FR-UO-Topic-client-ui#uosetsilentmode) · [Italiano](IT-UO-Topic-client-ui#uosetsilentmode) · [Español](ES-UO-Topic-client-ui#uosetsilentmode) · [繁體中文](ZH-TW-UO-Topic-client-ui#uosetsilentmode) · [日本語](JA-UO-Topic-client-ui#uosetsilentmode) · [한국어](KO-UO-Topic-client-ui#uosetsilentmode)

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
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "setsilentmode": state.SilentMode = Arg(0) != 0 ? 1 : 0; return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-showjournal"></a>
## UO.ShowJournal

[Українська](UO-Topic-client-ui#uoshowjournal) · [Русский](RU-UO-Topic-client-ui#uoshowjournal) · [English](EN-UO-Topic-client-ui#uoshowjournal) · [Deutsch](DE-UO-Topic-client-ui#uoshowjournal) · [Français](FR-UO-Topic-client-ui#uoshowjournal) · [Italiano](IT-UO-Topic-client-ui#uoshowjournal) · [Español](ES-UO-Topic-client-ui#uoshowjournal) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoshowjournal) · [日本語](JA-UO-Topic-client-ui#uoshowjournal) · [한국어](KO-UO-Topic-client-ui#uoshowjournal)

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal`](DE-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgeshowjournal): `bridge.ShowJournal()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "showjournal": bridge.ShowJournal(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-snap"></a>
## UO.Snap

[Українська](UO-Topic-client-ui#uosnap) · [Русский](RU-UO-Topic-client-ui#uosnap) · [English](EN-UO-Topic-client-ui#uosnap) · [Deutsch](DE-UO-Topic-client-ui#uosnap) · [Français](FR-UO-Topic-client-ui#uosnap) · [Italiano](IT-UO-Topic-client-ui#uosnap) · [Español](ES-UO-Topic-client-ui#uosnap) · [繁體中文](ZH-TW-UO-Topic-client-ui#uosnap) · [日本語](JA-UO-Topic-client-ui#uosnap) · [한국어](KO-UO-Topic-client-ui#uosnap)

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
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](DE-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuosnap).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](DE-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgesnap): `bridge.Snap(null, 100, true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Snap() => bridge.Snap(null, 100, true);
```

<a name="uo-snap-uosnapname--uosnapstring"></a>
#### `UO.Snap(name)` — `UO.Snap(String)`

**Parameter:** `name` (String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](DE-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuosnap-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](DE-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgesnap): `bridge.Snap(name, 100, true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name) => bridge.Snap(name, 100, true);
```

<a name="uo-snap-uosnapname-quality--uosnapstringinteger"></a>
#### `UO.Snap(name, quality)` — `UO.Snap(String,Integer)`

**Parameter:** `name` (String), `quality` (Integer)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](DE-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuosnap).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](DE-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgesnap): `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality) => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true);
```

<a name="uo-snap-uosnapfile-quality-includeui--uosnapanyanyany"></a>
#### `UO.Snap(file, quality, includeUI)` — `UO.Snap(Any,Any,Any)`

**Parameter:** `file` (Any), `quality` (Any), `includeUI` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Snap]`](DE-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoregister-snap).
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](DE-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuosnap-1): `Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](DE-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuotoboolean): `ToBoolean(values[2])`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textclear"></a>
## UO.TextClear

[Українська](UO-Topic-client-ui#uotextclear) · [Русский](RU-UO-Topic-client-ui#uotextclear) · [English](EN-UO-Topic-client-ui#uotextclear) · [Deutsch](DE-UO-Topic-client-ui#uotextclear) · [Français](FR-UO-Topic-client-ui#uotextclear) · [Italiano](IT-UO-Topic-client-ui#uotextclear) · [Español](ES-UO-Topic-client-ui#uotextclear) · [繁體中文](ZH-TW-UO-Topic-client-ui#uotextclear) · [日本語](JA-UO-Topic-client-ui#uotextclear) · [한국어](KO-UO-Topic-client-ui#uotextclear)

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
- [`InjectionScript.Runtime.InjectionApiUO.TextClear`](DE-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuotextclear).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](DE-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgetextclear): `bridge.TextClear()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void TextClear() => bridge.TextClear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textclose"></a>
## UO.TextClose

[Українська](UO-Topic-client-ui#uotextclose) · [Русский](RU-UO-Topic-client-ui#uotextclose) · [English](EN-UO-Topic-client-ui#uotextclose) · [Deutsch](DE-UO-Topic-client-ui#uotextclose) · [Français](FR-UO-Topic-client-ui#uotextclose) · [Italiano](IT-UO-Topic-client-ui#uotextclose) · [Español](ES-UO-Topic-client-ui#uotextclose) · [繁體中文](ZH-TW-UO-Topic-client-ui#uotextclose) · [日本語](JA-UO-Topic-client-ui#uotextclose) · [한국어](KO-UO-Topic-client-ui#uotextclose)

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
- [`InjectionScript.Runtime.InjectionApiUO.TextClose`](DE-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuotextclose).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClose`](DE-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgetextclose): `bridge.TextClose()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void TextClose() => bridge.TextClose();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textopen"></a>
## UO.TextOpen

[Українська](UO-Topic-client-ui#uotextopen) · [Русский](RU-UO-Topic-client-ui#uotextopen) · [English](EN-UO-Topic-client-ui#uotextopen) · [Deutsch](DE-UO-Topic-client-ui#uotextopen) · [Français](FR-UO-Topic-client-ui#uotextopen) · [Italiano](IT-UO-Topic-client-ui#uotextopen) · [Español](ES-UO-Topic-client-ui#uotextopen) · [繁體中文](ZH-TW-UO-Topic-client-ui#uotextopen) · [日本語](JA-UO-Topic-client-ui#uotextopen) · [한국어](KO-UO-Topic-client-ui#uotextopen)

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
- [`InjectionScript.Runtime.InjectionApiUO.TextOpen`](DE-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuotextopen).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](DE-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgetextopen): `bridge.TextOpen()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void TextOpen() => bridge.TextOpen();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textprint"></a>
## UO.TextPrint

[Українська](UO-Topic-client-ui#uotextprint) · [Русский](RU-UO-Topic-client-ui#uotextprint) · [English](EN-UO-Topic-client-ui#uotextprint) · [Deutsch](DE-UO-Topic-client-ui#uotextprint) · [Français](FR-UO-Topic-client-ui#uotextprint) · [Italiano](IT-UO-Topic-client-ui#uotextprint) · [Español](ES-UO-Topic-client-ui#uotextprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uotextprint) · [日本語](JA-UO-Topic-client-ui#uotextprint) · [한국어](KO-UO-Topic-client-ui#uotextprint)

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
- [`InjectionScript.Runtime.InjectionApiUO.TextPrint`](DE-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuotextprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](DE-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgetextprint): `bridge.TextPrint(text)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text) => bridge.TextPrint(text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-updatefigure"></a>
## UO.UpdateFigure

[Українська](UO-Topic-client-ui#uoupdatefigure) · [Русский](RU-UO-Topic-client-ui#uoupdatefigure) · [English](EN-UO-Topic-client-ui#uoupdatefigure) · [Deutsch](DE-UO-Topic-client-ui#uoupdatefigure) · [Français](FR-UO-Topic-client-ui#uoupdatefigure) · [Italiano](IT-UO-Topic-client-ui#uoupdatefigure) · [Español](ES-UO-Topic-client-ui#uoupdatefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoupdatefigure) · [日本語](JA-UO-Topic-client-ui#uoupdatefigure) · [한국어](KO-UO-Topic-client-ui#uoupdatefigure)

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
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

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
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-18).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](DE-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytrymapfigurearg): `TryMapFigureArg(1, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](DE-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgesetmapfigure): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](DE-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityserializemapfigure): `SerializeMapFigure(figure, figureText)`.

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
