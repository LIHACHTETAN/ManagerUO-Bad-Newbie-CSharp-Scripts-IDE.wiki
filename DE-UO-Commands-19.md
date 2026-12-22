# UO-Befehle 19

<a name="entry-api-uo-massmove"></a>

[Українська](UO-Commands-22#entry-api-uo-massmove) · [Русский](RU-UO-Commands-22#entry-api-uo-massmove) · [English](EN-UO-Commands-17#entry-api-uo-massmove) · [Deutsch](DE-UO-Commands-19#entry-api-uo-massmove) · [Français](FR-UO-Commands-19#entry-api-uo-massmove) · [Italiano](IT-UO-Commands-18#entry-api-uo-massmove) · [Español](ES-UO-Commands-18#entry-api-uo-massmove) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-massmove) · [日本語](JA-UO-Commands-20#entry-api-uo-massmove) · [한국어](KO-UO-Commands-19#entry-api-uo-massmove)

<a name="entry-api-uo-massmove-uomassmove"></a>
## UO.MassMove

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-massmove-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.MassMove();
void UO.MassMove(object? delay);
void UO.MassMove(object? delay, object? quantity);
void UO.MassMove(object? delay, object? quantity, object? @type);
void UO.MassMove(object? delay, object? quantity, object? @type, object? destination);
void UO.MassMove(object? delay, object? quantity, object? @type, object? destination, object? x, object? y, object? z);
```

Ermöglicht eine einmalige Massenübertragung von Artikeln des ausgewählten Typs. Ziehen Sie nach dem Aktivieren von MassMove ein passendes Element mit der Maus: Der Quellcontainer wird daraus ermittelt. Weitere Artikel dieser Art aus derselben Quelle folgen automatisch. Der dritte Parameter ist TYPE/Grafik, nicht der ID des Elements. Alle Formulare beinhalten das Warten auf die erste manuelle Übertragung; Das explizite Ziel gibt an, wohin es gehen soll.

<a name="entry-api-uo-massmove-parameter"></a>
### Parameter

- `delay` – Der erste Parameter ist die Verzögerung zwischen Übertragungsanforderungen in Millisekunden, eine Ganzzahl von 0 bis 2147483647. 350 bedeutet 0,35 Sekunden. Mit 0 wird pro Spielframe nicht mehr als ein nächster Carry gesendet. Zu GrabDelay wird keine Verzögerung hinzugefügt. Ein negativer Wert deaktiviert den Modus und löscht die Warteschlange. zum Ausschalten ist eine eindeutige UO.MassMove()-Notation zu bevorzugen.
- `quantity` – Der zweite Parameter ist das TOTAL-Limit einzelner Artikel (Artikel), einschließlich der ersten manuellen Übertragung. Ein Stapel gilt als ein Artikel, unabhängig von der Menge darin. 50 bedeutet bis zu 50 ganze Stapel oder 50 einzelne Artikel. Der Stapel wird bei diesem Limit NICHT geteilt. 0 oder kein Parameter – alle geeigneten Elemente. Negative Werte sind nicht zulässig.
- `type` – Der dritte Parameter ist der Artikeltypcode (Grafik/Typ), die Ganzzahl 0..65535, zum Beispiel 0x0EED oder die Zeichenfolge „0x0EED“ für Gold. Dies ist NICHT serial/ID und NICHT der Name AddObject. 0 oder Abwesenheit bestimmt den Typ bei der ersten manuellen Übertragung. Bei einem expliziten Typ wird die Warteschlange durch Ziehen eines anderen Typs nicht aktiviert; Der Modus wartet weiterhin auf ein passendes Element.
- `destination` – Der vierte Parameter ist der Zweck. Seriennummer der Truhe (Nummer/Hex-String) oder gespeicherter Name AddObject wählt den Behälter aus; X/Y ist ein Ort innerhalb seines Fensters. backpack, self und my wählen den Rucksack des aktuellen Charakters aus, auch mit Koordinaten im Rucksack. ground oder 0 wählt Land aus: X/Y/Z – absolute Position auf der Karte, alle drei Parameter sind erforderlich. lastcontainer – zuletzt geöffneter Behälter; lastobject, lasttarget, lastcorpse, finditem, laststatus sind gültig, wenn sie auf einen verfügbaren Container verweisen. receiving und catchbag wählen den installierten SetCatchBag-Container und, falls nicht installiert, den Rucksack aus. self/my bedeutet hier den Rucksack, obwohl GetX(self) die Position des Charakters anzeigt. Beim Vergleich der Namen wird die Groß-/Kleinschreibung nicht beachtet. Ein unbekannter oder noch nicht festgelegter Name führt zu einer Fehlermeldung, anstatt den Gegenstand auf den Boden fallen zu lassen. Ohne Ziel wird der Standort vom ersten manuellen Zurücksetzen an gespeichert: Sie können die Probe entweder in den Behälter oder auf den Boden legen. Für die Erde wird an die Welt X/Y/Z des ersten Resets erinnert.
- `x` – Fünfter Parameter. Bei einem Container die Koordinate innerhalb des Containers; -1 oder 65535 bedeutet automatische Platzierung. Für Land die absolute Kartenkoordinate, von 0 bis 65535. Für ein Formular ohne X/Y/Z wird -1 in einem expliziten Container verwendet.
- `y` – Sechster Parameter. Für einen Container – die Koordinate innerhalb des Containers, -1/65535 für die automatische Platzierung; für den Boden - die absolute Kartenkoordinate 0..65535. Für ein Formular ohne Koordinaten in einem expliziten Container verwenden Sie -1.
- `z` – Der siebte Parameter ist die Zielhöhe, Ganzzahl -128..127. Der Behälter enthält normalerweise 0; am Boden zeigen die tatsächliche Höhe an. In der Kurzform werden Höhe und X/Y aus der manuellen Übertragung übernommen.

<a name="entry-api-uo-massmove-rückgabewert"></a>
### Rückgabewert

void: kein Wert. MassMove aktivieren bedeutet, das manuelle Warten auf Übertragungen zu aktivieren. Die Gesamtzeile gibt die Anzahl der einzelnen Artikel an, für die Anfragen gesendet wurden, einschließlich des ersten Artikels. Ein Stapel gilt als ein Gegenstand; Das Ergebnis bestätigt nicht die Annahme jeder Anfrage durch den Server.

<a name="entry-api-uo-massmove-verhalten"></a>
### Verhalten

- Formulare mit den Argumenten 0, 1, 2, 3, 4 und 7 werden registriert. X/Y/Z werden nur gemeinsam angegeben. Formulare mit den Argumenten 5, 6 oder 8 werden nicht unterstützt. Reihenfolge: Verzögerung, Menge, type, Ziel, x, y, z.
- Aktivieren Sie den VOR-Mauserfassungsmodus. Die erste manuelle Übertragung gilt als ein Element: Der Stapel von 1000 wird vollständig übertragen und belegt nur einen Platz ab dem Limit 50. Der aktivierte Modus nimmt vollständige Stapel ohne einen geteilten Dialog auf. Wenn ein Teil des Stapels vor der Aufnahme genommen wurde, wird die Übertragung abgelehnt: Legen Sie den Teil zurück und beginnen Sie erneut.
- Eine Aktivierung bezieht sich auf eine manuelle Übertragung. Nach der Auswahl einer Probe wird der Auswahlmodus ausgeschaltet; Die verbleibende Warteschlange wird automatisch verarbeitet. Ein normaler Aufruf von MoveItem aus einem anderen Skript zählt nicht als manuelle Probenauswahl.
- Der Grafiktyp wird verglichen. Die Farbe wird in diesem Befehl nicht gefiltert. Es werden nur die direkten Inhalte des Quellcontainers verarbeitet; Die beiliegenden Beutel lassen sich nicht öffnen. Neue Elemente, die nach dem Erstellen der Warteschlange angezeigt werden, werden dieser nicht hinzugefügt. Wenn die Probe auf dem Boden lag, werden geladene Objekte gleicher Art im Einfangradius berücksichtigt.
- Die Menge ist die Obergrenze der Anfragen. Der Befehl wiederholt nicht automatisch Übertragungen, die vom Server abgelehnt wurden. Wenn der Server ausfällt, das Ziel nicht verfügbar ist, der Charakter stirbt oder der nächste Gegenstand nicht genommen werden kann, wird der Vorgang abgebrochen. Wenn der Cursor beschäftigt ist, wartet die Warteschlange bis zu 5 Sekunden, bis sie frei wird.
- UO.MassMove() schaltet den Modus aus und löscht die verbleibende Warteschlange. UO.TerminateAll() und das Verlassen des Zeichens brechen es ebenfalls ab. Eine bereits gesendete Anfrage wird durch einen Abbruch nicht zurückgesetzt. Die Warteschlange wird vom Client ausgeführt, nachdem der Befehl zurückgegeben wurde. Die nächste Zeile des Skripts bedeutet nicht, dass der Server die Übertragung bereits abgeschlossen hat.
- Um verschiedene Arten von Inhalten vollständig zu migrieren, verwenden Sie EmptyContainer. Um einen bestimmten Gegenstand zu tragen – MoveItem. Die acht Argumente Quelle, type, Farbe, Ziel, x, y, z, Verzögerung beziehen sich auf MoveItems, nicht auf MassMove.
- Wiederholtes korrektes Aufrufen desselben Befehls, während der Modus noch auf das erste Ziehen mit der Maus wartet, schaltet das Warten ab: Deaktivieren MassMove/MassPriceMove erscheint direkt im Spielfenster. Beim nächsten Anruf wird der Modus wieder aktiviert. Verwenden Sie nach der ersten Übertragung das Formular ohne Argumente, um die verbleibende Warteschlange zu stoppen. Bereits gesendete Anfragen werden nicht zurückgesetzt.

<a name="entry-api-uo-massmove-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-massmove-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.MassMove");
UO.MassMove(350, 0);
```

<a name="entry-api-uo-massmove-1-mausübertragung-ohne-beschränkung-der-anzahl-aktivieren--direktes-skript"></a>
#### 1. Mausübertragung ohne Beschränkung der Anzahl aktivieren – direktes Skript

**Parameter und Ablauf:**

- Verzögerung=350: Die nächsten Anfragen liegen mindestens 350 ms auseinander. Menge=0: Es gibt keine obere Benutzergrenze.
- type, Ziel und X/Y/Z werden nicht übertragen. Nachdem Sie MassMove aktiviert haben, ziehen Sie die Probe aus dem Beutel zur Truhe: Der Typ und die Quelle werden ihr entnommen, das Ziel ist der Ablageort.
- Wenn es sich bei der Probe um Gold handelt, werden die geladenen Goldstapel desselben Originalbehälters verschoben. Elemente anderer Art bleiben erhalten. Print erläutert nur die anschließende manuelle Aktion.

```csharp
UO.MassMove(350, 0);
UO.Print("Drag one sample item to the destination container");
```

<a name="entry-api-uo-massmove-2-50-ganze-stapel-von-100-übertragen--skriptfunktion"></a>
#### 2. 50 ganze Stapel von 100 übertragen – Skriptfunktion

**Parameter und Ablauf:**

- Verzögerung setzt 350 ms. total wird an den zweiten Mengenparameter übergeben und beschränkt den GESAMTEN Vorgang 50 auf einzelne Artikel.
- Wenn die Quelle 100 Stacks desselben Typs enthält, werden 50 ganze Stacks übertragen: der erste manuelle und ein weiterer 49. Each stack may contain a different amount; it does not affect the counter. Handelt es sich um Einzelposten, werden 50 Einzelposten übertragen.
- Es gibt keine weiteren Möglichkeiten: Die erste Erfassung und Zuordnung werden nach dem Aufruf mit der Maus ausgewählt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var delay = 350;
    var total = 50;
    UO.MassMove(delay, total);
    return null;
}
```

<a name="entry-api-uo-massmove-3-wählen-sie-die-goldsorte-aus-und-stellen-sie-die-truhe-im-voraus-ein--szenarioklasse"></a>
#### 3. Wählen Sie die Goldsorte aus und stellen Sie die Truhe im Voraus ein – Szenarioklasse

**Parameter und Ablauf:**

- goldType – TYPE Gold, nicht ID ein separater Stapel. AddObject speichert serial der Truhe in der Truhe; Ersetzen Sie 0x40005678 durch Ihr ID.
- Verzögerung=350 ms, Menge=50 einzelne Artikel, type=0x0EED, Ziel=Truhe. Das Limit umfasst den ersten Stapel und nicht mehr als 49; das Ganze.
- x=-1 und y=-1 legen die automatische Platzierung in der Brust fest, z=0. Dies sind alles sieben Parameter.
- Die Warteschlange beginnt, nachdem Sie das Gold manuell gezogen haben. Seine Originaltasche wird zur Quelle. Eine explizite Truhe ersetzt den Ort zum Zurücksetzen der Maus; Ein Element eines anderen Typs startet die Warteschlange nicht.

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
        var goldType = "0x0EED";
        UO.AddObject("chest", "0x40005678");
        UO.MassMove(350, 50, goldType, "chest", -1, -1, 0);
        UO.Print("Now drag one gold stack from the source bag");
        return null;
    }
}
```

<a name="entry-api-uo-massmove-4-wählen-sie-eine-probe-mit-der-maus-aus-aber-legen-sie-den-grund-im-voraus-fest--direktes-skript"></a>
#### 4. Wählen Sie eine Probe mit der Maus aus, aber legen Sie den Grund im Voraus fest – direktes Skript

**Parameter und Ablauf:**

- Verzögerung=350 ms, Menge=0 – alle geeigneten Elemente. type=0 übernimmt den Typ aus der zukünftigen manuellen Übertragung.
- Destination=0 bedeutet Land, daher ist das vollständige Tripel x,y,z gegeben. GetX/GetY/GetZ gibt hier die aktuelle Position des Zeichens zurück.
- Nach dem Aufruf können Sie die Probe mit der Maus aufnehmen und ablegen. Der Befehl sendet es und andere passende Elemente an die angegebenen Koordinaten, auch wenn sich die Maus über dem Container befindet. Der Server prüft die Verfügbarkeit von Grundstücken.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
UO.MassMove(350, 0, 0, 0, x, y, z);
```

<a name="entry-api-uo-massmove-5-verschieben-sie-bis-zu-zehn-gegenstände-eines-bekannten-typs-in-einen-rucksack--skriptfunktion"></a>
#### 5. Verschieben Sie bis zu zehn Gegenstände eines bekannten Typs in einen Rucksack – Skriptfunktion

**Parameter und Ablauf:**

- Verzögerung=500 — eine halbe Sekunde; Menge=10 – zehn einzelne Artikel/Stapel für den gesamten Vorgang.
- type=0x0F7A – Grafiktyp des Elements. Bitte geben Sie Ihren Typ an; Seriennummer der Form 0x40001234 ist hier nicht zulässig.
- Ziel=backpack – Rucksack des Charakters. Die Koordinaten werden nicht übertragen, daher werden darin x=-1, y=-1, z=0 verwendet.
- Die Quelle wird ausgewählt, indem zunächst manuell ein passender Artikel übertragen wird. Wenn es sich bei der Quelle bereits um einen Rucksack handelt, wählen Sie für den praktischen Transport eine andere Quellentasche.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MassMove(500, 10, "0x0F7A", "backpack");
    UO.Print("Drag one matching item from the source chest");
    return null;
}
```

<a name="entry-api-uo-massmove-6-wählen-sie-einen-platz-in-einer-truhe-basierend-auf-einem-bereits-liegenden-gegenstand-aus--szenarioklasse"></a>
#### 6. Wählen Sie einen Platz in einer Truhe basierend auf einem bereits liegenden Gegenstand aus – Szenarioklasse

**Parameter und Ablauf:**

- Platzieren Sie den Gegenstand zunächst manuell an der gewünschten Stelle in der Truhe. Der erste AddObject wählt die Truhe selbst aus und speichert sie ID in der Truhe. Der zweite wählt das darin enthaltene Element aus und speichert ID in position_sample.
- GetX/GetY für ein Element in einem Container gibt seine Koordinaten innerhalb dieses Containers zurück. Sie hängen nicht davon ab, wo sich das Brustfenster auf dem Bildschirm befindet.
- Verzögerung=350 ms, Menge=50 ganzzahlige Elemente, type=0 bestimmt durch zukünftige manuelle Übertragung von der Quelle, Ziel=Truhe.
- x und y definieren den ausgewählten Ort innerhalb der Truhe, das letzte z=0. Das position_sample-Objekt dient nur zum Lesen von Koordinaten; Die zu migrierende Quelle und der Typ werden durch die anschließende manuelle Migration bestimmt.
- Ersetzen Sie bei einem Rucksack die Truhe durch backpack oder self. Verwenden Sie für Land ground und Kartenkoordinaten wie UO.GetX(), UO.GetY(), UO.GetZ() ohne Argumente für die aktuelle Position des Charakters.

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
        UO.Print("Select the destination chest");
        UO.AddObject("chest");
        UO.Print("Select an item already at the desired position inside that chest");
        UO.AddObject("position_sample");
        var x = UO.GetX("position_sample");
        var y = UO.GetY("position_sample");
        UO.MassMove(350, 50, 0, "chest", x, y, 0);
        UO.Print("Drag one source item to start the transfer");
        return null;
    }
}
```

<a name="entry-api-uo-massmove-7-von-der-truhe-bis-zum-boden-mit-der-maus-einen-ort-auswählen--direktes-skript"></a>
#### 7. Von der Truhe bis zum Boden: Mit der Maus einen Ort auswählen – direktes Skript

**Parameter und Ablauf:**

- Verzögerung=350 – mindestens 350 ms zwischen aufeinanderfolgenden Anfragen. Menge=50 – bis zu 50 einzelne Artikel/ganze Stapel, einschließlich einer Probe; Dies sind keine 50-Einheiten aus demselben Stapel.
- Nachdem Sie MassMove aktiviert haben, nehmen Sie den Gegenstand in der offenen Truhe auf und legen Sie ihn mit der Maus auf den Boden. Sein Typ und die ursprüngliche Truhe werden durch das Muster bestimmt; Weltweite X/Y/Z-Ziele werden an der Position dieser Zurücksetzung gespeichert.
- Die restlichen geladenen Gegenstände derselben Art aus dieser Truhe werden an denselben Punkt auf dem Boden geschickt. Der Inhalt von verschachtelten Beuteln und anderen Beuteltypen ist davon nicht betroffen. Ersetzen Sie für alle passenden Artikel 50 durch 0.
- MassMove hat keinen Rückgabewert. Der Vorgang endet nach der Aktivierung des Modus, die Warteschlange arbeitet im Client weiter. Die letzte Nachricht zählt die gesendeten Anfragen, nicht die Serverbestätigungen. Um die verbleibende Warteschlange zu löschen, rufen Sie UO.MassMove() auf.

```csharp
UO.MassMove(350, 50);
UO.Print("Drag one item from the chest onto the ground");
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-massmove-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-massmove-uomassmove--uomassmove"></a>
#### `UO.MassMove()` — `UO.MassMove()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](DE-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay--uomassmoveany"></a>
#### `UO.MassMove(delay)` — `UO.MassMove(Any)`

**Parameter:** `delay` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](DE-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay-quantity--uomassmoveanyany"></a>
#### `UO.MassMove(delay, quantity)` — `UO.MassMove(Any,Any)`

**Parameter:** `delay` (Any), `quantity` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](DE-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay-quantity-type--uomassmoveanyanyany"></a>
#### `UO.MassMove(delay, quantity, type)` — `UO.MassMove(Any,Any,Any)`

**Parameter:** `delay` (Any), `quantity` (Any), `type` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](DE-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay-quantity-type-destination--uomassmoveanyanyanyany"></a>
#### `UO.MassMove(delay, quantity, type, destination)` — `UO.MassMove(Any,Any,Any,Any)`

**Parameter:** `delay` (Any), `quantity` (Any), `type` (Any), `destination` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](DE-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<a name="entry-api-uo-massmove-uomassmovedelay-quantity-type-destination-x-y-z--uomassmoveanyanyanyanyanyanyany"></a>
#### `UO.MassMove(delay, quantity, type, destination, x, y, z)` — `UO.MassMove(Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `delay` (Any), `quantity` (Any), `type` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-68756486f54a4026).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassMove`](DE-Runtime-Helpers-1#helper-10ed48eeedc92b9e): `bridge.MassMove(-1, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[3], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "massmove":

                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);

                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),

                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,

                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,

                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,

                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-masspricemove"></a>

[Українська](UO-Commands-22#entry-api-uo-masspricemove) · [Русский](RU-UO-Commands-23#entry-api-uo-masspricemove) · [English](EN-UO-Commands-17#entry-api-uo-masspricemove) · [Deutsch](DE-UO-Commands-19#entry-api-uo-masspricemove) · [Français](FR-UO-Commands-19#entry-api-uo-masspricemove) · [Italiano](IT-UO-Commands-18#entry-api-uo-masspricemove) · [Español](ES-UO-Commands-19#entry-api-uo-masspricemove) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-masspricemove) · [日本語](JA-UO-Commands-20#entry-api-uo-masspricemove) · [한국어](KO-UO-Commands-19#entry-api-uo-masspricemove)

<a name="entry-api-uo-masspricemove-uomasspricemove"></a>
## UO.MassPriceMove

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-masspricemove-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination);
void UO.MassPriceMove(object? delay, object? quantity, object? @type, object? price, object? destination, object? x, object? y, object? z);
```

Ermöglicht die Massenübertragung von Artikeln eines TYPE mit automatischer Preisauszeichnung im Bestand Ihres Lieferanten. Die Quelle wird durch die erste manuelle Übertragung ermittelt. Jeder Stapel wird vollständig übertragen und gilt als ein Artikel; Nach seiner Preisanfrage antwortet der Kunde und setzt die Warteschlange erst dann fort.

<a name="entry-api-uo-masspricemove-parameter"></a>
### Parameter

- `delay` – Der erste Parameter ist die Verzögerung zwischen Übertragungsanforderungen in Millisekunden, eine Ganzzahl von 0 bis 2147483647. 350 bedeutet 0,35 Sekunden. Mit 0 wird pro Spielframe nicht mehr als ein nächster Carry gesendet. Zu GrabDelay wird keine Verzögerung hinzugefügt. Ein negativer Wert deaktiviert den Modus und löscht die Warteschlange. zum Ausschalten ist eine eindeutige UO.MassPriceMove()-Notation zu bevorzugen.
- `quantity` – Der zweite Parameter ist das TOTAL-Limit einzelner Artikel (Artikel), einschließlich der ersten manuellen Übertragung. Ein Stapel gilt als ein Artikel, unabhängig von der Menge darin. 50 bedeutet bis zu 50 ganze Stapel oder 50 einzelne Artikel. Der Stapel wird bei diesem Limit NICHT geteilt. 0 – alle passenden Artikel. Negative Werte sind nicht zulässig.
- `type` – Der dritte Parameter ist der Artikeltypcode (Grafik/Typ), die Ganzzahl 0..65535, zum Beispiel 0x0EED oder die Zeichenfolge „0x0EED“ für Gold. Dies ist NICHT serial/ID und NICHT der Name AddObject. 0 bestimmt den Typ durch die erste manuelle Übertragung. Bei einem expliziten Typ wird die Warteschlange durch Ziehen eines anderen Typs nicht aktiviert; Der Modus wartet weiterhin auf ein passendes Element.
- `price` – Der vierte erforderliche Parameter ist der Gesamtpreis 0..2147483647 für jeden angezeigten vollständigen Artikel/Stapel. 0 bedeutet frei, kein Herunterfahren. Negativer Preis wird abgelehnt.
- `destination` – Der fünfte optionale Parameter ist serial oder der gespeicherte Name des Containers im Inventar Ihres Anbieters. Bei Fehlen wird es aus dem manuellen Reset übernommen. Von einem gewöhnlichen Rucksack, einer Truhe am Boden und dem Ziel=0 wird hier abgewichen: Es ist unmöglich, einen Preis am Boden festzulegen.
- `x` – Sechster Parameter – X im Vendor-Container: -1 oder 65535 für automatische Platzierung, andernfalls 0..65535. Wird nur zusammen mit Y und Z angezeigt.
- `y` – Siebter Parameter – Y im Vendor-Container: -1/65535 für automatische Platzierung, andernfalls 0..65535. Wird nur zusammen mit X und Z angegeben.
- `z` – Der achte Parameter ist die Höhe -128..127, innerhalb des Containers normalerweise 0. Ohne explizites X/Y/Z werden mit einem gegebenen Ziel -1,-1,0 verwendet; Beim manuellen Zuweisen wird der Reset-Speicherort übernommen.

<a name="entry-api-uo-masspricemove-rückgabewert"></a>
### Rückgabewert

void: kein Wert. Durch Aktivieren von MassPriceMove wird die manuelle Probenwartezeit aktiviert. Übertragungs- und Preisnachrichten weisen auf eingereichte Anfragen hin und stellen keine Garantie für die Serverakzeptanz dar.

<a name="entry-api-uo-masspricemove-verhalten"></a>
### Verhalten

- Formulare mit den Argumenten 0, 4, 5 oder 8. Genaue Reihenfolge: Verzögerung, Menge, type, Preis, Ziel, x, y, z. Partielle Koordinatentripel werden nicht unterstützt.
- Rufen Sie zuerst den Befehl auf, heben Sie dann das gesamte entsprechende Element auf und ziehen Sie es. Geben Sie 0 ein und merken Sie sich TYPE; Ein expliziter Typ überspringt manuelle Umbrüche anderer Typen. Als Quelle wird immer das erste passende Element übernommen.
- Die Menge beinhaltet den ersten manuellen Artikel. 50 bedeutet 50 volle Stapel von 100, nicht 50 Einheiten vom Stapel. 0 – alle geeigneten geraden Gegenstände. Die Farbe wird nicht gefiltert und verschachtelte Container werden nicht erweitert.
- Es gelten die AllPrice-Preisanfrageerkennungsregeln, einschließlich ASCII/Unicode und 10-Sekunden-Wartezeit. Pausenverzögerung – Mindestintervall: Ein langsamer Server erhöht es, um die Preise nicht zu verwirren.
- Der allgemeine Modus AllPrice muss nicht aktiviert werden. Der Preis dieser Operation hat Vorrang vor AllPrice. Das Ändern des Preises AllPrice oder das manuelle Übertragen zusätzlicher Artikel während der Warteschlange wird nicht empfohlen: Eine unbekannte Antwort oder ein Serverausfall unterbricht die Warteschlange.
- MassPriceMove() schaltet die aktuelle Übertragungswarteschlange ab und bricht die ausstehende Preisantwort ab; das allgemeine AllPrice, sofern es separat aktiviert wurde, bleibt erhalten. TerminateAll() schaltet beide Modi aus. Dies ist eine Warteschlange, die mit MassMove gemeinsam ist: Die neue Aktivierung ersetzt die alte.
- Wird die Preisanfrage nicht erkannt, verlässt der Befehl den Dialog zur manuellen Eingabe und stoppt weitere Übertragungen. Serverausfall, Tod, Kartenänderung und nicht verfügbare Gegenstände/Container funktionieren ebenfalls nicht mehr.
- Wiederholtes korrektes Aufrufen desselben Befehls, während der Modus noch auf das erste Ziehen mit der Maus wartet, schaltet das Warten ab: Deaktivieren MassMove/MassPriceMove erscheint direkt im Spielfenster. Beim nächsten Anruf wird der Modus wieder aktiviert. Verwenden Sie nach der ersten Übertragung das Formular ohne Argumente, um die verbleibende Warteschlange zu stoppen. Bereits gesendete Anfragen werden nicht zurückgesetzt.

<a name="entry-api-uo-masspricemove-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-masspricemove-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.MassPriceMove");
UO.MassPriceMove();
```

<a name="entry-api-uo-masspricemove-1-50-stapel-mit-preis-verschieben-typ-mit-der-maus-bestimmen--direktskript"></a>
#### 1. 50 Stapel mit Preis verschieben, Typ mit der Maus bestimmen – Direktskript

**Parameter und Ablauf:**

- Verzögerung=350 ms; Menge=50 der einzelnen Artikel, einschließlich des ersten manuellen Artikels; type=0 merkt sich das TYPE-Beispiel; Preis=125 für jeden gesamten Artikel.
- Ziel und Koordinaten fehlen: Ziehen Sie die Probe direkt in das Inventar Ihres Anbieters.
- Wenn die ursprünglichen Stapel 100 sind, werden maximal 50 volle Stapel übertragen. Jeder erhält nach der Serveranfrage einen Preis 125.

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

<a name="entry-api-uo-masspricemove-2-alle-artikel-eines-bekannten-typs-in-den-ausgewählten-lieferantenbeutel--skriptfunktion"></a>
#### 2. Alle Artikel eines bekannten Typs in den ausgewählten Lieferantenbeutel – Skriptfunktion

**Parameter und Ablauf:**

- AddObject fordert Sie auf, eine Lieferantentasche auszuwählen und speichert sie als Vendor_bag. Dies ist das ID-Ziel; type bleibt Code 0x0F7A.
- Verzögerung=500, Menge=0 ohne Begrenzung, type=0x0F7A, Preis=250, Ziel=vendor_bag.
- X/Y/Z fehlt: -1,-1,0. Um eine Warteschlange zu starten, ziehen Sie manuell ein Element des entsprechenden Typs; Daraus wird der Originalbeutel ermittelt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

<a name="entry-api-uo-masspricemove-3-geben-sie-alle-acht-parameter-und-die-position-innerhalb-der-tasche-an--szenarioklasse"></a>
#### 3. Geben Sie alle acht Parameter und die Position innerhalb der Tasche an – Szenarioklasse

**Parameter und Ablauf:**

- Verzögerung=350 ms; Menge=10 volle Artikel; type=itemType=0x0EED; Preis=1000 für jeden vollen Stapel.
- Destination=vendorBag ist das echte ID der Taschen Ihres Lieferanten. Ersetzen Sie das Beispiel. Dies ist der fünfte Parameter, nicht der vierte.
- x=60, y=70 ist der Platz in dieser Tasche, z=0. Dies sind nicht die Koordinaten des Charakters auf der Karte.
- Nach dem Aufruf ziehen Sie das entsprechende Sample manuell per Drag & Drop aus der Quelle. Wenn der Server die Platzierung ablehnt, werden weitere Anfragen gestoppt.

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
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

<a name="entry-api-uo-masspricemove-4-warteschlange-abbrechen-und-ausstehende-preisantwort--direktes-skript"></a>
#### 4. Warteschlange abbrechen und ausstehende Preisantwort – direktes Skript

**Parameter und Ablauf:**

- Ohne Argumente deaktiviert der Befehl die allgemeine Massenübertragungswarteschlange und löscht die ausstehende Preisantwort.
- Bereits vom Server akzeptierte Preise und Überweisungen werden nicht zurückgesetzt. Um andere Vorgänge zu stoppen und AllPrice separat zu aktivieren, verwenden Sie UO.TerminateAll().

<a name="entry-api-uo-masspricemove-shop-listen--kauf--und-verkaufslisten"></a>
### Shop-Listen / Kauf- und Verkaufslisten

[Shop Listen / Kauf- und Verkaufslisten](DE-Shop-Lists)

```csharp
UO.MassPriceMove();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-masspricemove-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-masspricemove-uomasspricemove--uomasspricemove"></a>
#### `UO.MassPriceMove()` — `UO.MassPriceMove()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](DE-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="entry-api-uo-masspricemove-uomasspricemovedelay-quantity-type-price--uomasspricemoveanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price)` — `UO.MassPriceMove(Any,Any,Any,Any)`

**Parameter:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](DE-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="entry-api-uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination--uomasspricemoveanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination)` — `UO.MassPriceMove(Any,Any,Any,Any,Any)`

**Parameter:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](DE-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<a name="entry-api-uo-masspricemove-uomasspricemovedelay-quantity-type-price-destination-x-y-z--uomasspricemoveanyanyanyanyanyanyanyany"></a>
#### `UO.MassPriceMove(delay, quantity, type, price, destination, x, y, z)` — `UO.MassPriceMove(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `delay` (Any), `quantity` (Any), `type` (Any), `price` (Any), `destination` (Any), `x` (Any), `y` (Any), `z` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-6#helper-67208c850e822939).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MassPriceMove`](DE-Runtime-Helpers-3#helper-3e5bed6dcd51e7e1): `bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[2])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveTransferDestination`](DE-Runtime-Helpers-2#helper-2fdb8b9792e2fa57): `ResolveTransferDestination(arguments[4], true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "masspricemove":

                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);

                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),

                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),

                        NumberConversions.ToInt(arguments[3]),

                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,

                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,

                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,

                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxhp"></a>

[Українська](UO-Commands-23#entry-api-uo-maxhp) · [Русский](RU-UO-Commands-23#entry-api-uo-maxhp) · [English](EN-UO-Commands-18#entry-api-uo-maxhp) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxhp) · [Français](FR-UO-Commands-19#entry-api-uo-maxhp) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxhp) · [Español](ES-UO-Commands-19#entry-api-uo-maxhp) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxhp) · [日本語](JA-UO-Commands-20#entry-api-uo-maxhp) · [한국어](KO-UO-Commands-19#entry-api-uo-maxhp)

<a name="entry-api-uo-maxhp-uomaxhp"></a>
## UO.MaxHP

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-maxhp-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.MaxHP();
```

Liest den maximalen Zustand aus dem lokalen Modell.

<a name="entry-api-uo-maxhp-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-maxhp-rückgabewert"></a>
### Rückgabewert

int ist der Wert des Feldes HitsMax, kein Prozentsatz oder bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

<a name="entry-api-uo-maxhp-verhalten"></a>
### Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

<a name="entry-api-uo-maxhp-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-maxhp-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.MaxHP();
UO.Print("MaxHP: " + Convert.ToString(result));
```

<a name="entry-api-uo-maxhp-1-drucken-sie-den-wert-ihres-charakters-aus--direktes-skript"></a>
#### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.MaxHP();
UO.Print("MaxHP: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxhp-2-wert-in-prüfung-oder-berechnung-anwenden--skriptfunktion"></a>
#### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-maxhp-3-vollständige-hilfsfunktion-readvalue--skriptklasse"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxhp-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-maxhp-uomaxhp--uomaxhp"></a>
#### `UO.MaxHP()` — `UO.MaxHP()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [MaxHP]`](DE-Runtime-Helpers-C#helper-c58ba8b32c9a0765).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](DE-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetMaxHP(bridge.Self)
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxlife"></a>

[Українська](UO-Commands-23#entry-api-uo-maxlife) · [Русский](RU-UO-Commands-23#entry-api-uo-maxlife) · [English](EN-UO-Commands-18#entry-api-uo-maxlife) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxlife) · [Français](FR-UO-Commands-19#entry-api-uo-maxlife) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxlife) · [Español](ES-UO-Commands-19#entry-api-uo-maxlife) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxlife) · [日本語](JA-UO-Commands-20#entry-api-uo-maxlife) · [한국어](KO-UO-Commands-19#entry-api-uo-maxlife)

<a name="entry-api-uo-maxlife-uomaxlife"></a>
## UO.MaxLife

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-maxlife-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.MaxLife();
```

Liest den maximalen Zustand aus dem lokalen Modell.

<a name="entry-api-uo-maxlife-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-maxlife-rückgabewert"></a>
### Rückgabewert

int ist der Wert des Feldes HitsMax, kein Prozentsatz oder bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

<a name="entry-api-uo-maxlife-verhalten"></a>
### Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

<a name="entry-api-uo-maxlife-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-maxlife-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.MaxLife();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-maxlife-1-drucken-sie-den-wert-ihres-charakters-aus--direktes-skript"></a>
#### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.MaxLife();
UO.Print("MaxLife: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxlife-2-wert-in-prüfung-oder-berechnung-anwenden--skriptfunktion"></a>
#### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-maxlife-3-vollständige-hilfsfunktion-readvalue--skriptklasse"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxlife-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-maxlife-uomaxlife--uomaxlife"></a>
#### `UO.MaxLife()` — `UO.MaxLife()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-e2e61172cd859014).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMaxHP`](DE-Runtime-Helpers-D#helper-d074ec26f30ffa73): `bridge.GetMaxHP(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "maxlife": return new InjectionValue(bridge.GetMaxHP(bridge.Self));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxmana"></a>

[Українська](UO-Commands-23#entry-api-uo-maxmana) · [Русский](RU-UO-Commands-23#entry-api-uo-maxmana) · [English](EN-UO-Commands-18#entry-api-uo-maxmana) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxmana) · [Français](FR-UO-Commands-19#entry-api-uo-maxmana) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxmana) · [Español](ES-UO-Commands-19#entry-api-uo-maxmana) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxmana) · [日本語](JA-UO-Commands-21#entry-api-uo-maxmana) · [한국어](KO-UO-Commands-19#entry-api-uo-maxmana)

<a name="entry-api-uo-maxmana-uomaxmana"></a>
## UO.MaxMana

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-maxmana-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.MaxMana();
```

Liest maximales Mana vom lokalen Modell.

<a name="entry-api-uo-maxmana-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-maxmana-rückgabewert"></a>
### Rückgabewert

int ist der Wert des Feldes ManaMax, kein Prozentsatz oder bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

<a name="entry-api-uo-maxmana-verhalten"></a>
### Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

<a name="entry-api-uo-maxmana-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-maxmana-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.MaxMana();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-maxmana-1-drucken-sie-den-wert-ihres-charakters-aus--direktes-skript"></a>
#### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.MaxMana();
UO.Print("MaxMana: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxmana-2-wert-in-prüfung-oder-berechnung-anwenden--skriptfunktion"></a>
#### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-maxmana-3-vollständige-hilfsfunktion-readvalue--skriptklasse"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxmana-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-maxmana-uomaxmana--uomaxmana"></a>
#### `UO.MaxMana()` — `UO.MaxMana()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-30302ce04e3fb103).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxMana`](DE-Runtime-Helpers-7#helper-761d2d1a6c5d63f8): `bridge.MaxMana`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "maxmana": return new InjectionValue(bridge.MaxMana);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxstam"></a>

[Українська](UO-Commands-23#entry-api-uo-maxstam) · [Русский](RU-UO-Commands-23#entry-api-uo-maxstam) · [English](EN-UO-Commands-18#entry-api-uo-maxstam) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxstam) · [Français](FR-UO-Commands-19#entry-api-uo-maxstam) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxstam) · [Español](ES-UO-Commands-19#entry-api-uo-maxstam) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxstam) · [日本語](JA-UO-Commands-21#entry-api-uo-maxstam) · [한국어](KO-UO-Commands-19#entry-api-uo-maxstam)

<a name="entry-api-uo-maxstam-uomaxstam"></a>
## UO.MaxStam

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-maxstam-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.MaxStam();
```

Liest die maximale Ausdauer aus dem lokalen Modell.

<a name="entry-api-uo-maxstam-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-maxstam-rückgabewert"></a>
### Rückgabewert

int ist der Wert des Feldes StaminaMax, kein Prozentsatz oder bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

<a name="entry-api-uo-maxstam-verhalten"></a>
### Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

<a name="entry-api-uo-maxstam-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-maxstam-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.MaxStam();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-maxstam-1-drucken-sie-den-wert-ihres-charakters-aus--direktes-skript"></a>
#### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.MaxStam();
UO.Print("MaxStam: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxstam-2-wert-in-prüfung-oder-berechnung-anwenden--skriptfunktion"></a>
#### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-maxstam-3-vollständige-hilfsfunktion-readvalue--skriptklasse"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxstam-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-maxstam-uomaxstam--uomaxstam"></a>
#### `UO.MaxStam()` — `UO.MaxStam()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-2#helper-2772f611bcafdf79).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](DE-Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "maxstam": return new InjectionValue(bridge.MaxStamina);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxstamina"></a>

[Українська](UO-Commands-23#entry-api-uo-maxstamina) · [Русский](RU-UO-Commands-23#entry-api-uo-maxstamina) · [English](EN-UO-Commands-18#entry-api-uo-maxstamina) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxstamina) · [Français](FR-UO-Commands-19#entry-api-uo-maxstamina) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxstamina) · [Español](ES-UO-Commands-19#entry-api-uo-maxstamina) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxstamina) · [日本語](JA-UO-Commands-21#entry-api-uo-maxstamina) · [한국어](KO-UO-Commands-19#entry-api-uo-maxstamina)

<a name="entry-api-uo-maxstamina-uomaxstamina"></a>
## UO.MaxStamina

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-maxstamina-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.MaxStamina();
```

Liest die maximale Ausdauer aus dem lokalen Modell.

<a name="entry-api-uo-maxstamina-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-maxstamina-rückgabewert"></a>
### Rückgabewert

int ist der Wert des Feldes StaminaMax, kein Prozentsatz oder bool. 0 kann ein realer Wert oder ein Hinweis auf fehlende Daten sein. Das Nullmaximum kann nicht als Teiler verwendet werden. Für das mobile einer anderen Person sind die Bedeutungen möglicherweise unbekannt. HP/HitsMax kann anstelle von genauen Punkten einen relativen Servermaßstab enthalten. HP=0 beweist nicht den Tod; Dafür gibt es Dead/IsDead.

<a name="entry-api-uo-maxstamina-verhalten"></a>
### Verhalten

- Der Befehl öffnet den Status nicht und fordert kein Server-Update an. Der Client liest nur die bereits geladenen Daten. Ändert die Eigenschaften nicht und sendet keine Pakete.
- Das Ergebnis ist eine separate Lesung. Die Welt kann sich zwischen „Exists“ und der nächsten Herausforderung verändern; Mehrere Abfragen bilden keinen atomaren Snapshot.
- Beim Lesen eines Objekts weist World.Get das fehlende oder IsDestroyed zurück und führt zu 0. HP/HitsMax werden aus der Entität gelesen, einschließlich Elementen mit diesen Feldern; Mana/Stamina – nur für Mobilgeräte. Lesen Sie ohne Argument self. Die gleichnamige Variante ohne Parameter muss nicht unbedingt eine Variante mit ID haben: siehe Signaturen.
- Beim Lesen ohne Argumente wird auch 0 für einen fehlenden oder zerstörten Spieler zurückgegeben. Dies gilt für direkte Mana/Stamina und deren Maxima, nicht nur die Formen über World.Get. Ein vorhandener toter Charakter kann Werte behalten.

<a name="entry-api-uo-maxstamina-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-maxstamina-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.MaxStamina();
UO.Print("MaxStamina: " + Convert.ToString(result));
```

<a name="entry-api-uo-maxstamina-1-drucken-sie-den-wert-ihres-charakters-aus--direktes-skript"></a>
#### 1. Drucken Sie den Wert Ihres Charakters aus – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente lautet self. value speichert eine Zahl, Convert.ToString konvertiert sie nur für Nachrichten.

```csharp
var value = UO.MaxStamina();
UO.Print("MaxStamina: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxstamina-2-wert-in-prüfung-oder-berechnung-anwenden--skriptfunktion"></a>
#### 2. Wert in Prüfung oder Berechnung anwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der angewendete Schwellenwert oder die Berechnung für dieses Feld wird angezeigt. Die Zahlen in der Bedingung sind Beispieleinstellungen, keine Servergrenzen. Vor der Division durch das Maximum wird dessen Positivität überprüft.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-maxstamina-3-vollständige-hilfsfunktion-readvalue--skriptklasse"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxstamina-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-maxstamina-uomaxstamina--uomaxstamina"></a>
#### `UO.MaxStamina()` — `UO.MaxStamina()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [MaxStamina]`](DE-Runtime-Helpers-0#helper-0655e39bb02ac95f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxStamina`](DE-Runtime-Helpers-A#helper-a792123dee121e06): `bridge.MaxStamina`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.MaxStamina
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-maxweight"></a>

[Українська](UO-Commands-23#entry-api-uo-maxweight) · [Русский](RU-UO-Commands-23#entry-api-uo-maxweight) · [English](EN-UO-Commands-18#entry-api-uo-maxweight) · [Deutsch](DE-UO-Commands-19#entry-api-uo-maxweight) · [Français](FR-UO-Commands-19#entry-api-uo-maxweight) · [Italiano](IT-UO-Commands-19#entry-api-uo-maxweight) · [Español](ES-UO-Commands-19#entry-api-uo-maxweight) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-maxweight) · [日本語](JA-UO-Commands-21#entry-api-uo-maxweight) · [한국어](KO-UO-Commands-19#entry-api-uo-maxweight)

<a name="entry-api-uo-maxweight-uomaxweight"></a>
## UO.MaxWeight

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-maxweight-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.MaxWeight();
```

Liest den Statuszähler deines Charakters: maximales Gewicht in Steinen.

<a name="entry-api-uo-maxweight-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-maxweight-rückgabewert"></a>
### Rückgabewert

int – maximales Gewicht in Steinen, 0..65535 im Kundenmodell. 0 kann ein echter Wert, keine Daten oder ein fehlender/zerstörter Player sein. Dies ist eine Menge, nicht bool, ID oder type: 1 bedeutet eine Einheit, nicht Erfolg. Der Befehl iteriert nicht über Objekte und gibt kein Array zurück.

<a name="entry-api-uo-maxweight-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.WeightMax, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- MaxWeight liest den WeightMax-Cache. Der native Status type >= 5 setzt das Serverlimit auf UInt16, auch wenn es gleich 0 ist. Der alte erweiterte Status berechnet ihn einmalig beim Empfang: Protokoll UO >= 5.0.0a - 7 * floor(Strength / 2) + 40; die ältere ist Strength * 4 + 25. Das Ergebnis wird als UInt16 gespeichert; Extremwerte werden modulo 65536 umschlossen. Konvertieren.ToString=101 ergibt 390 bzw. 429. Wenn Strength separat geändert wird, berechnet der Getter selbst den Grenzwert nicht neu.
- CharacterStatus prüft vor der Aktualisierung den erforderlichen Text. Weight ist in seinem eigenen erweiterten Status verfügbar, Slots – ab type 3, Luck – ab type 4, Server WeightMax – ab type 5. Ein kompaktes/altes Paket ohne optionalen Zähler verlässt seinen vorherigen Cache. Der neue Spieler beginnt bei Null; Der Anruf beweist nicht den Erhalt eines neuen Status.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.

<a name="entry-api-uo-maxweight-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-maxweight-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.MaxWeight();
UO.Print("MaxWeight: " + Convert.ToString(result));
```

<a name="entry-api-uo-maxweight-1-gespeicherten-zähler-anzeigen--direktes-skript"></a>
#### 1. Gespeicherten Zähler anzeigen – direktes Skript

**Parameter und Ablauf:**

- value speichert einen Aufruf ohne Argumente für sein eigenes Zeichen; Convert.ToString formatiert die Zahl für das Protokoll, ohne ihre Bedeutung zu ändern.

```csharp
var value = UO.MaxWeight();
UO.Print("WeightMax: " + Convert.ToString(value));
```

<a name="entry-api-uo-maxweight-2-änderung-beobachten--skriptfunktion"></a>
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

<a name="entry-api-uo-maxweight-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- CanCarry(extra) erhält zusätzliches Gewicht in Steinen; 10 ist ein Beispiel, nicht die Anzahl der Stapel. Lehnt negatives Extra, kein Spieler oder Maximum <= 0 ab, liest das aktuelle Gewicht und Limit und gibt dann bool zurück: true oder false durch Extra <= Maximum – aktuell. Durch Subtraktion wird ein aktueller + zusätzlicher Überlauf vermieden. Bei Überladung ist das Ergebnis false, auch für extra=0. Dies ist eine lokale Bewertung, keine Serverlösung; Lesevorgänge sind nicht atomar und die Nullgewichtung ist möglicherweise unbekannt.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-maxweight-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-maxweight-uomaxweight--uomaxweight"></a>
#### `UO.MaxWeight()` — `UO.MaxWeight()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.MaxWeight`](DE-Runtime-Helpers-7#helper-700ab046583b1c4f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MaxWeight`](DE-Runtime-Helpers-3#helper-3b0194126ceaafa7): `bridge.MaxWeight`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int MaxWeight() => bridge.MaxWeight;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-menuhookpresent"></a>

[Українська](UO-Commands-23#entry-api-uo-menuhookpresent) · [Русский](RU-UO-Commands-23#entry-api-uo-menuhookpresent) · [English](EN-UO-Commands-18#entry-api-uo-menuhookpresent) · [Deutsch](DE-UO-Commands-19#entry-api-uo-menuhookpresent) · [Français](FR-UO-Commands-19#entry-api-uo-menuhookpresent) · [Italiano](IT-UO-Commands-19#entry-api-uo-menuhookpresent) · [Español](ES-UO-Commands-19#entry-api-uo-menuhookpresent) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-menuhookpresent) · [日本語](JA-UO-Commands-21#entry-api-uo-menuhookpresent) · [한국어](KO-UO-Commands-19#entry-api-uo-menuhookpresent)

<a name="entry-api-uo-menuhookpresent-uomenuhookpresent"></a>
## UO.MenuHookPresent

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-menuhookpresent-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.MenuHookPresent();
```

`UO.MenuHookPresent()` entfernt abgelaufene Registrierungen und liefert `1`, wenn der Client eine aktive Regel eines beliebigen Besitzers besitzt, sonst `0`.

<a name="entry-api-uo-menuhookpresent-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-menuhookpresent-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – _manager.HasMenuHooks, 0 – keine Haken. Möglicherweise fehlt noch das Menü selbst.

<a name="entry-api-uo-menuhookpresent-verhalten"></a>
### Verhalten

- `UO.MenuHookPresent()` entfernt abgelaufene Registrierungen und liefert `1`, wenn der Client eine aktive Regel eines beliebigen Besitzers besitzt, sonst `0`.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.


<!-- MENU-HOOK-OWNER-LIFETIME -->
<a name="entry-api-uo-menuhookpresent-lebensdauer-automatischer-menüantworten"></a>
### Lebensdauer automatischer Menüantworten

Eine Skriptregel gehört zum aktuellen Skriptlauf und zum aktuellen Aufruf einer benannten Hintergrundprozedur. Stop, reguläres Ende oder eine unbehandelte Ausnahme des Besitzers deaktivieren dessen Regeln automatisch.

`UO.WaitMenu` verbraucht jede Regel nach erfolgreicher Auswahl. `UO.AutoMenu` und `UO.VendorMenu` mit zwei Argumenten können nur antworten, solange ihr Besitzer aktiv ist. „Dauerhaft“ bedeutet innerhalb dieser Lebensdauer wiederholbar.

Das Beenden einer Hintergrundprozedur erhält die Regeln der Hauptprozedur, anderer Skripte und manuelle Konsoleneinstellungen. `UO.CancelMenu()` löscht weiterhin ausdrücklich alle automatischen Antworten dieses Clients; verwenden Sie es nicht in `finally` zur Besitzerbereinigung.

`UO.MenuHookPresent()` entfernt abgelaufene Registrierungen und liefert `1`, wenn der Client eine aktive Regel eines beliebigen Besitzers besitzt, sonst `0`.

In Beispielen mit Registrierung hält `UO.Wait(10000)` den Besitzer während einer Wartezeit von 10 Sekunden aktiv. Dies öffnet kein Menü: Öffnen Sie in dieser Zeit das passende Spielobjekt. Nicht verwendete Regeln verfallen beim Ende ihres Besitzers.

<!-- END-MENU-HOOK-OWNER-LIFETIME -->

<a name="entry-api-uo-menuhookpresent-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-menuhookpresent-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.MenuHookPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-menuhookpresent-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- `UO.MenuHookPresent()` entfernt abgelaufene Registrierungen und liefert `1`, wenn der Client eine aktive Regel eines beliebigen Besitzers besitzt, sonst `0`.

```csharp
UO.Print(UO.MenuHookPresent());
```

<a name="entry-api-uo-menuhookpresent-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- `UO.MenuHookPresent()` entfernt abgelaufene Registrierungen und liefert `1`, wenn der Client eine aktive Regel eines beliebigen Besitzers besitzt, sonst `0`. Wartet nicht auf ein Menü, prüft nicht auf Serverprobleme und verbraucht keinen Hook.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitMenu("Craft", "Tools");
    UO.Print(UO.MenuHookPresent());
    // Den Besitzer während des Wartens auf das Menü aktiv halten.
    UO.Wait(10000);
    return null;
}
```

<a name="entry-api-uo-menuhookpresent-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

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
        var before = UO.MenuHookPresent();
        UO.Wait(500);
        var after = UO.MenuHookPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-menuhookpresent-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-menuhookpresent-uomenuhookpresent--uomenuhookpresent"></a>
#### `UO.MenuHookPresent()` — `UO.MenuHookPresent()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-0f0f8a149464c280).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuHookPresent`](DE-Runtime-Helpers-5#helper-5cac47b67425f76b): `bridge.MenuHookPresent()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "menuhookpresent": return new InjectionValue(bridge.MenuHookPresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-menupresent"></a>

[Українська](UO-Commands-23#entry-api-uo-menupresent) · [Русский](RU-UO-Commands-23#entry-api-uo-menupresent) · [English](EN-UO-Commands-18#entry-api-uo-menupresent) · [Deutsch](DE-UO-Commands-19#entry-api-uo-menupresent) · [Français](FR-UO-Commands-19#entry-api-uo-menupresent) · [Italiano](IT-UO-Commands-19#entry-api-uo-menupresent) · [Español](ES-UO-Commands-19#entry-api-uo-menupresent) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-menupresent) · [日本語](JA-UO-Commands-21#entry-api-uo-menupresent) · [한국어](KO-UO-Commands-19#entry-api-uo-menupresent)

<a name="entry-api-uo-menupresent-uomenupresent"></a>
## UO.MenuPresent

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-menupresent-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.MenuPresent();
```

MenuPresent ruft direkt WaitingMenu auf.

<a name="entry-api-uo-menupresent-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-menupresent-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 – es gibt ein Servermenü, 0 – nein.

<a name="entry-api-uo-menupresent-verhalten"></a>
### Verhalten

- MenuPresent ruft direkt WaitingMenu auf. Überprüft nicht GetGumpsCount, Kontextmenüs oder registrierte Hooks.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

<a name="entry-api-uo-menupresent-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-menupresent-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.MenuPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-menupresent-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- MenuPresent ruft direkt WaitingMenu auf.

```csharp
UO.Print(UO.MenuPresent());
```

<a name="entry-api-uo-menupresent-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- MenuPresent ruft direkt WaitingMenu auf. Überprüft nicht GetGumpsCount, Kontextmenüs oder registrierte Hooks.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.MenuPresent()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-menupresent-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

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
        var before = UO.MenuPresent();
        UO.Wait(500);
        var after = UO.MenuPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-menupresent-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-menupresent-uomenupresent--uomenupresent"></a>
#### `UO.MenuPresent()` — `UO.MenuPresent()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-D#helper-d6f4fb62dbe5bb03).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MenuPresent`](DE-Runtime-Helpers-0#helper-076caedfd3dc2711): `bridge.MenuPresent()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "menupresent": return new InjectionValue(bridge.MenuPresent());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-messenger"></a>

[Українська](UO-Commands-23#entry-api-uo-messenger) · [Русский](RU-UO-Commands-23#entry-api-uo-messenger) · [English](EN-UO-Commands-18#entry-api-uo-messenger) · [Deutsch](DE-UO-Commands-19#entry-api-uo-messenger) · [Français](FR-UO-Commands-19#entry-api-uo-messenger) · [Italiano](IT-UO-Commands-19#entry-api-uo-messenger) · [Español](ES-UO-Commands-19#entry-api-uo-messenger) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-messenger) · [日本語](JA-UO-Commands-21#entry-api-uo-messenger) · [한국어](KO-UO-Commands-20#entry-api-uo-messenger)

<a name="entry-api-uo-messenger-uomessenger"></a>
## UO.Messenger

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-messenger-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.Messenger(object? provider);
```

Erstellt ein Objekt für Textbenachrichtigungen und den Empfang von Telegram-, Discord- oder Viber-Nachrichten. Beispielsweise könnte das Skript das Ende der Ressourcensammlung signalisieren oder nach einer Stoppanforderung eines vorab festgelegten Benutzers suchen. Durch das Erstellen eines Objekts wird der Bot noch nicht verbunden und es wird nichts gesendet.

<a name="entry-api-uo-messenger-parameter"></a>
### Parameter

- `provider` - string: „Telegram“, „Discord“ oder „Viber“; Der Fall ist nicht wichtig. Andere Werte verursachen einen Fehler.

<a name="entry-api-uo-messenger-rückgabewert"></a>
### Rückgabewert

Objekt Messenger. Dies ist nicht bool und nicht ID. ID Nachrichten, Absender und Chats in diesem Objekt sind immer string: mit Strings vergleichen, nicht über Convert.ToInt32/Convert.ToDouble konvertieren.

<a name="entry-api-uo-messenger-verhalten"></a>
### Verhalten

- `Provider() → string`; `Connected() → 1/0` (true/false): Anbieter und Ergebnis der letzten Autorisierungsprüfung. Connected garantiert derzeit keine Internetverfügbarkeit.
- `Connect(token) → null`: prüft den Bot-Token; `ConnectFromFile(path) → null`: Liest UTF-8-Token aus der Datei bis zu 1024 Bytes. Der relative Pfad wird aus dem aktuellen Skriptordner berechnet. Für die erneute Verbindung ist Disconnect erforderlich. Fehler können mit Try/Catch abgefangen werden.
- `Disconnect() → null`: stoppt den lokalen Empfang, löscht Token und Cursor; Das Objekt kann wieder verbunden werden. `Dispose() → null`: Schließt das Objekt vollständig.
- `SendMessage(text, recipient) → string`: ID Nachricht empfangen. Parameter - Text- und String-Chat ID Telegram, Kanal ID Discord oder ID Viber-Abonnent. Längenbegrenzungen: jeweils 4096/2000/7000; auch Viber JSON ≤30000 Bytes. Leertext ist verboten. Discord erstellt keine Erwähnungen aller Personen/Rollen.
- `WatchChannel(channelId) → null`: Discord, merkt sich die aktuell letzte Nachricht und liest nur die nachfolgenden. `WatchChannel(channelId, afterMessageId) → null`: beginnt nach der angegebenen Zeichenfolge ID; „0“ beinhaltet den Verlauf. Bis zu 32 Kanäle pro Objekt.
- `Receive(timeoutSeconds) → Array`; `Receive()`: 0 Zeitüberschreitung. Bereich 0..20 Sekunden; Ein leeres Array bedeutet, dass keine Textnachrichten verfügbar sind. Telegram verwendet long-Polling, Discord fragt ausgewählte Kanäle ab, Viber liest die Webhook-Warteschlange. Die Netzwerkanfrage kann bis zu 30 Sekunden dauern.
- Jeweils MessengerMessage: `Id()`, `SenderId()`, `SenderName()`, `ChatId()`, `Text()` → string. Ein Telegram-Beitrag von einem Kanal darf nicht SenderId haben. Anhänge, Nicht-Text-Ereignisse und Discord-Nachrichten von Bots werden nicht zurückgegeben.
- `RetryAfter() → int`: wie viele Sekunden nach der Einschränkung des Dienstes gewartet werden soll. Vor Ablauf dieser Frist werden neue HTTP-Anfragen nicht ausgeführt. Das Senden nach einem Fehler wird nicht automatisch wiederholt: Möglicherweise hat der Server die Nachricht bereits empfangen.
- `StartReceiver(localPort, publicHttpsUrl) → int`: Nur Viber; Port 1..65535, gibt den belegten lokalen Port zurück. Die öffentliche HTTPS-Adresse muss mit /viber/ enden und POST an 127.0.0.1:port/viber/ mit dem Originaltext und dem Signaturheader im Voraus weiterleiten. Die Methode registriert einen Webhook bei Viber.
- Sie benötigen ein Bot-Token, kein persönliches Kontopasswort. Telegramm mit einem vorhandenen Webhook wird abgelehnt, ohne ihn zu entfernen. Discord erfordert Lese-/Sendeberechtigungen für den Kanal und MESSAGE_CONTENT für barrierefreien Text; Viber sendet an abonnierte Benutzer.
- Empfangen speichert den Cursor erst, nachdem der gesamte Stapel analysiert wurde. Telegram/Discord gibt bis zu 100 Einträge pro Anfrage zurück; Rufen Sie „Receive“ für nachfolgende Pakete erneut auf. Discord ohne das zweite Argument WatchChannel überspringt die alte Geschichte.
- Viber prüft den HMAC-SHA256 des Quellkörpers. Warteschlange – 100-Nachrichten, wiederholt ID werden für die letzten 2048-Zustellungen gespeichert; Überlauf ergibt HTTP 503 für einen erneuten Versuch durch den Dienst. Sie benötigen einen HTTPS-Proxy mit Content-Length; Chunked-Anfragen bei lokaler Eingabe werden abgelehnt.
- Das Token wird nicht im Connect-Profil, im Fehlertext oder im Argumentverlauf aufgezeichnet. Verwenden Sie ConnectFromFile, um zu vermeiden, dass es in Skriptvariablen gespeichert wird, die für den Debugger sichtbar sind. Veröffentlichen Sie keine Tokendateien.
- Erstellen Sie ein Objekt innerhalb einer Prozedur. Nicht mehr als 32 gleichzeitig; Mit/Entsorgen wird es früher freigegeben. Wenn ein Skript abgeschlossen wird, fehlschlägt oder stoppt, werden alle seine Messenger-Objekte geschlossen. Durch das Schließen des Viber-Receivers wird der Webhook nicht aus dem Dienst gelöscht.
- Dies ist eine Textschnittstelle: Sie führt den empfangenen Text nicht als Code aus und verbindet keine Spielkonten. Die Bedingungen für das Vertrauen des Absenders werden vom Skript selbst festgelegt.

<a name="entry-api-uo-messenger-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-messenger-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

```csharp
dynamic messenger = UO.Messenger("telegram");
UO.Print(messenger.Provider());
messenger.Dispose();
```

<a name="entry-api-uo-messenger-1-telegramm-benachrichtigung-nach-abschluss-der-arbeiten--direktskript"></a>
#### 1. Telegramm: Benachrichtigung nach Abschluss der Arbeiten – Direktskript

**Parameter und Ablauf:**

- Platzieren Sie telegram-token.txt neben dem Skript und ersetzen Sie 12345678 durch Ihren Chat ID. Das Beispiel sendet eine Benachrichtigung und gibt die Zeichenfolge ID zurück; Der Empfang einer Serverantwort bestätigt nicht das menschliche Lesen.
- Sie benötigen Ihre eigenen Bot-Einstellungen. Beispiele werden mit lokalen Testantworten getestet; Sie wurden nicht an echte Benutzer gesendet.

```csharp
var bot = UO.Messenger("telegram");
using (var resource = bot)
{
    bot.ConnectFromFile("telegram-token.txt");
    var messageId = bot.SendMessage("Harvest finished", "12345678");
    return messageId;
}
```

<a name="entry-api-uo-messenger-2-discord-anforderung-des-ausgewählten-benutzers-stoppen--skriptfunktion"></a>
#### 2. Discord: Anforderung des ausgewählten Benutzers stoppen – Skriptfunktion

**Parameter und Ablauf:**

- Geben Sie Ihren Kanal und den zulässigen Absender ID ein. true bedeutet, dass dieser Scheck den Textstopp von ihm erhalten hat; Das Beispiel selbst stoppt die Bewegung nicht. Dieses Ergebnis kann in Ihrer eigenen Arbeitszyklusbedingung verwendet werden.
- Sie benötigen Ihre eigenen Bot-Einstellungen. Beispiele werden mit lokalen Testantworten getestet; Sie wurden nicht an echte Benutzer gesendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bot = UO.Messenger("discord");
    using (var resource = bot)
    {
        bot.ConnectFromFile("discord-token.txt");
        bot.WatchChannel("123456789012345678");
        var messages = bot.Receive(5);
        foreach (var message in messages)
        {
            if (Truth(message.SenderId() == "987654321098765432") && Truth(Convert.ToString(TrimText(message.Text())) == "stop"))
            {
                return true;
            }
        }

        return false;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string TrimText(object? value) => (Convert.ToString(value) ?? "").Trim();
```

<a name="entry-api-uo-messenger-3-empfängereinstellungen-aus-der-json-datei-laden--skriptklasse"></a>
#### 3. Empfängereinstellungen aus der JSON-Datei laden – Skriptklasse

**Parameter und Ablauf:**

- System.Text.Json liest den lokalen Port/publicUrl. Das Token wird in einer separaten lokalen Datei gespeichert; Tatsächliche Versendungen werden in diesem Beispiel nicht durchgeführt. Es wird auf vertrauenswürdiges SenderId geprüft, nicht auf beliebigen eingehenden Text.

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
        var settingsDocument = System.Text.Json.JsonDocument.Parse(System.IO.File.ReadAllText("viber-settings.json"));
        using (settingsDocument)
        {
            var settings = settingsDocument.RootElement;
            var bot = UO.Messenger("viber");
            using (var resource = bot)
            {
                bot.ConnectFromFile("viber-token.txt");
                bot.StartReceiver(settings.GetProperty("port").GetInt32(), settings.GetProperty("publicUrl").GetString());
                var messages = bot.Receive(5);
                foreach (var message in messages)
                {
                    if (Truth(message.SenderId() == "trusted-subscriber-id"))
                    {
                        return message.Text();
                    }
                }

                return "";
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-messenger-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-messenger-uomessengerprovider--uomessengerstring"></a>
#### `UO.Messenger(provider)` — `UO.Messenger(String)`

**Parameter:** `provider` (String)

**Ergebnis:** `dynamic` / `Object`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionRuntime.CreateMessenger`](DE-Runtime-Helpers-E#helper-e67c5ad95c8134c0).

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
private InjectionObject CreateMessenger(string provider)
        {
            var owner=NativeScriptResourceScope.Current??throw new StatementFailedException("Create messenger objects inside an active C# script execution.");owner.Checkpoint();
            var client=MessengerFactory!=null?MessengerFactory(provider,()=>owner.Cancellation,owner.Checkpoint):new Messaging.MessengerClient(provider,()=>owner.Cancellation,owner.Checkpoint);
            var resource=new MessengerObject(client,owner.Forget,file=>Path.GetFullPath(Path.Combine(paths.ScriptPath??string.Empty,file)));owner.Track(resource);return resource;
        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-mobilecanberenamed"></a>

[Українська](UO-Commands-23#entry-api-uo-mobilecanberenamed) · [Русский](RU-UO-Commands-23#entry-api-uo-mobilecanberenamed) · [English](EN-UO-Commands-18#entry-api-uo-mobilecanberenamed) · [Deutsch](DE-UO-Commands-19#entry-api-uo-mobilecanberenamed) · [Français](FR-UO-Commands-20#entry-api-uo-mobilecanberenamed) · [Italiano](IT-UO-Commands-19#entry-api-uo-mobilecanberenamed) · [Español](ES-UO-Commands-19#entry-api-uo-mobilecanberenamed) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-mobilecanberenamed) · [日本語](JA-UO-Commands-21#entry-api-uo-mobilecanberenamed) · [한국어](KO-UO-Commands-20#entry-api-uo-mobilecanberenamed)

<a name="entry-api-uo-mobilecanberenamed-uomobilecanberenamed"></a>
## UO.MobileCanBeRenamed

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-mobilecanberenamed-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.MobileCanBeRenamed(object? mobID);
```

Überprüft das bekannte Zeichen des Clients für die Fähigkeit, mobile umzubenennen.

<a name="entry-api-uo-mobilecanberenamed-parameter"></a>
### Parameter

- `mobID` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel. Das Argument ist erforderlich; Bestehen Sie für sich selbst self.

<a name="entry-api-uo-mobilecanberenamed-rückgabewert"></a>
### Rückgabewert

int 1 - geladen mobile hat das Attribut IsRenamable. int 0 – das Attribut fehlt, das Objekt ist nicht mobile, unbekannt oder gelöscht. Dies ist die letzte Serverberechtigung, beispielsweise für ein Haustier. Der Befehl benennt das Objekt nicht um und garantiert nicht, dass eine nachfolgende Anfrage vom Server akzeptiert wird.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-mobilecanberenamed-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.
- Dies ist die letzte Serverberechtigung, beispielsweise für ein Haustier. Der Befehl benennt das Objekt nicht um und garantiert nicht, dass eine nachfolgende Anfrage vom Server akzeptiert wird.

<a name="entry-api-uo-mobilecanberenamed-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-mobilecanberenamed-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.MobileCanBeRenamed("self");
UO.Print("MobileCanBeRenamed: " + Convert.ToString(result));
```

<a name="entry-api-uo-mobilecanberenamed-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Das Argument self wählt explizit seinen Charakter aus. Zustand – nur 1/0.
- Dies ist die letzte Serverberechtigung, beispielsweise für ein Haustier. Der Befehl benennt das Objekt nicht um und garantiert nicht, dass eine nachfolgende Anfrage vom Server akzeptiert wird.

```csharp
var state = UO.MobileCanBeRenamed("self");
if (Truth(state))
{
    UO.Print("Rename permission flag is present");
}
else
{
    UO.Print("Rename permission flag is absent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-mobilecanberenamed-2-ausgewählte-mobile---skriptfunktion-prüfen"></a>
#### 2. Ausgewählte mobile - Skriptfunktion prüfen

**Parameter und Ablauf:**

- IsNpc schließt Subjekt und unbekanntes Objekt aus. Das Ziel speichert ein einzelnes serial und keinen Live-Verweis auf ein sich änderndes lasttarget.
- Das Ergebnis bezieht sich auf das Feld IsRenamable. Die Daten werden erst aktualisiert, nachdem der Client den entsprechenden Status erhält.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.MobileCanBeRenamed(target);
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

<a name="entry-api-uo-mobilecanberenamed-3-vergleichen-sie-den-zustand-vor-und-nach-der-pause--skriptklasse"></a>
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
            var before = UO.MobileCanBeRenamed(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.MobileCanBeRenamed(target);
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-mobilecanberenamed-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-mobilecanberenamed-uomobilecanberenamedmobid--uomobilecanberenamedany"></a>
#### `UO.MobileCanBeRenamed(mobID)` — `UO.MobileCanBeRenamed(Any)`

**Parameter:** `mobID` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-4af8e6f6754d7046).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CanChangeName`](DE-Runtime-Helpers-4#helper-44335a6fff696da5): `bridge.CanChangeName(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "mobilecanberenamed": return new InjectionValue(bridge.CanChangeName(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-morph"></a>

[Українська](UO-Commands-23#entry-api-uo-morph) · [Русский](RU-UO-Commands-23#entry-api-uo-morph) · [English](EN-UO-Commands-18#entry-api-uo-morph) · [Deutsch](DE-UO-Commands-19#entry-api-uo-morph) · [Français](FR-UO-Commands-20#entry-api-uo-morph) · [Italiano](IT-UO-Commands-19#entry-api-uo-morph) · [Español](ES-UO-Commands-19#entry-api-uo-morph) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-morph) · [日本語](JA-UO-Commands-21#entry-api-uo-morph) · [한국어](KO-UO-Commands-20#entry-api-uo-morph)

<a name="entry-api-uo-morph-uomorph"></a>
## UO.Morph

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-morph-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Morph(object? @type);
```

Ändert lokal den graphic des aktuellen Zeichens.

<a name="entry-api-uo-morph-parameter"></a>
### Parameter

- `type` - int body graphic oder die Zeichenfolge type aufgelöst durch ResolveType. 0 stellt graphic wieder her, das mit dem ersten Morph gespeichert wurde; eine Zahl ungleich Null wird auf ushort reduziert.

<a name="entry-api-uo-morph-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-morph-verhalten"></a>
### Verhalten

- Bridge.Morph ohne Player ändert nichts. Beim ersten Aufruf wird _originalGraphic gespeichert und dann Player.Graphic zugewiesen. Laufzeitaktualisierungen ticksAnim=Timer, auch wenn Player fehlt.
- Dies ist ein lokales Erscheinungsbild, keine Servertransformation oder eine Änderung der Rasse/verfügbaren Fähigkeiten. Werte außerhalb von ushort werden von dieser Brückenfunktion nicht überprüft und auf 16 Bits reduziert.

<a name="entry-api-uo-morph-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-morph-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Morph");
UO.Morph("0x0190");
```

<a name="entry-api-uo-morph-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ändert lokal den graphic des aktuellen Zeichens.

```csharp
UO.Morph("0x0190");
```

<a name="entry-api-uo-morph-2-explizite-option--skriptfunktion"></a>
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

<a name="entry-api-uo-morph-3-vollständige-hilfsfunktion--skriptklasse"></a>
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
<a name="entry-api-uo-morph-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-morph-uomorphtype--uomorphinteger"></a>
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

<a name="entry-api-uo-morph-uomorphtype--uomorphstring"></a>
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


<a name="entry-api-uo-moveboat"></a>

[Українська](UO-Commands-23#entry-api-uo-moveboat) · [Русский](RU-UO-Commands-23#entry-api-uo-moveboat) · [English](EN-UO-Commands-18#entry-api-uo-moveboat) · [Deutsch](DE-UO-Commands-19#entry-api-uo-moveboat) · [Français](FR-UO-Commands-20#entry-api-uo-moveboat) · [Italiano](IT-UO-Commands-19#entry-api-uo-moveboat) · [Español](ES-UO-Commands-19#entry-api-uo-moveboat) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-moveboat) · [日本語](JA-UO-Commands-21#entry-api-uo-moveboat) · [한국어](KO-UO-Commands-20#entry-api-uo-moveboat)

<a name="entry-api-uo-moveboat-uomoveboat"></a>
## UO.MoveBoat

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-moveboat-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.MoveBoat(object? direction, object? speed);
```

Fordert die Richtung und Geschwindigkeit des Bootes an.

<a name="entry-api-uo-moveboat-parameter"></a>
### Parameter

- `direction` – int, niedrige 3 Bits geben die Richtung an 0..7: N,NE,E,SE,S,SW,W,NW.
- `speed` - int, begrenzt auf 0..255 und reduziert auf byte; 0 – Stoppanforderung. Protokollcode, nicht Geschwindigkeit in Zellen/Sekunde.

<a name="entry-api-uo-moveboat-rückgabewert"></a>
### Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

<a name="entry-api-uo-moveboat-verhalten"></a>
### Verhalten

- Bridge.MoveBoat ruft BoatMovingManager.MoveRequest((Direction)(Richtung&7), Klemme(Geschwindigkeit,0,255)). Die aktuellen Boots- und Steuerrechte werden vom Client/Server bestimmt.
- Bewegt den Charakter nicht durch Pathfinder, wartet nicht auf einen Schritt und gibt keine Bootskoordinaten zurück. Der Server kann die Anfrage ablehnen.

<a name="entry-api-uo-moveboat-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-moveboat-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.MoveBoat");
UO.MoveBoat(0, 1);
```

<a name="entry-api-uo-moveboat-1-direkter-aufruf--direktes-skript"></a>
#### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert die Richtung und Geschwindigkeit des Bootes an.

```csharp
UO.MoveBoat(0, 1);
```

<a name="entry-api-uo-moveboat-2-explizite-option--skriptfunktion"></a>
#### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.MoveBoat ruft BoatMovingManager.MoveRequest((Direction)(Richtung&7), Klemme(Geschwindigkeit,0,255)). Die aktuellen Boots- und Steuerrechte werden vom Client/Server bestimmt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

<a name="entry-api-uo-moveboat-3-vollständige-hilfsfunktion--skriptklasse"></a>
#### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bewegt den Charakter nicht durch Pathfinder, wartet nicht auf einen Schritt und gibt keine Bootskoordinaten zurück. Der Server kann die Anfrage ablehnen.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveboat-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-moveboat-uomoveboatdirection-speed--uomoveboatanyany"></a>
#### `UO.MoveBoat(direction, speed)` — `UO.MoveBoat(Any,Any)`

**Parameter:** `direction` (Any), `speed` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-7#helper-7779ba0956bfcc20).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveBoat`](DE-Runtime-Helpers-3#helper-325b0fc7a7004202): `bridge.MoveBoat(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "moveboat": bridge.MoveBoat(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveitem"></a>

[Українська](UO-Commands-23#entry-api-uo-moveitem) · [Русский](RU-UO-Commands-23#entry-api-uo-moveitem) · [English](EN-UO-Commands-18#entry-api-uo-moveitem) · [Deutsch](DE-UO-Commands-19#entry-api-uo-moveitem) · [Français](FR-UO-Commands-20#entry-api-uo-moveitem) · [Italiano](IT-UO-Commands-19#entry-api-uo-moveitem) · [Español](ES-UO-Commands-19#entry-api-uo-moveitem) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-moveitem) · [日本語](JA-UO-Commands-21#entry-api-uo-moveitem) · [한국어](KO-UO-Commands-20#entry-api-uo-moveitem)

<a name="entry-api-uo-moveitem-uomoveitem"></a>
## UO.MoveItem

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-moveitem-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.MoveItem(object? id);
int UO.MoveItem(object? id, object? amount);
int UO.MoveItem(object? id, object? amount, object? targetContainer);
int UO.MoveItem(object? item, object? amount, object? container, object? x);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y);
int UO.MoveItem(object? id, object? amount, object? targetContainer, object? x, object? y, object? z);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y, object? z, object? timeout);
int UO.MoveItem(object? item, object? amount, object? container, object? x, object? y, object? z, object? timeout, object? waitConfirmation);
```

Transportiert einen bestimmten Gegenstand/Stapel durch serial: gefangen und in einen Behälter oder auf den Boden fallen gelassen.

<a name="entry-api-uo-moveitem-parameter"></a>
### Parameter

- `id` – Seriennummer eines bestimmten Elements/Zeichens: Zahl, Hexadezimal-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Das ist nicht type. Das Objekt muss geladen sein; Überprüfen Sie vor der Aktion Exists.
- `item` – Seriennummer eines bestimmten Elements/Zeichens: Zahl, Hexadezimal-/Dezimalzeichenfolge, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus oder gespeicherter Name AddObject. Das ist nicht type. Das Objekt muss geladen sein; Überprüfen Sie vor der Aktion Exists.
- `amount` – Anzahl der Einheiten in einem Stapel. 0 oder ein negativer Wert bedeutet den gesamten Stapel; Das Positive wird durch die verfügbare Menge begrenzt. Es ist NICHT die Anzahl der Stapel, die MassMove begrenzt. Der Standardwert ist 0.
- `targetContainer` – Seriennummer des Containers oder Setname AddObject; backpack/self/my wähle einen Rucksack, receiving/catchbag - SetCatchBag, und ohne einen Rucksack. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sind gültig, wenn sie in den richtigen Container aufgelöst werden. ground oder 0 wählt explizit Land aus; -1 – der gleiche Rucksackwähler. Ein unbekannter oder nicht angegebener Name verursacht einen Fehler, bevor das Element erfasst wird. Ohne Zielargument wird der Rucksack verwendet.
- `container` – Seriennummer des Containers oder Setname AddObject; backpack/self/my wähle einen Rucksack, receiving/catchbag - SetCatchBag, und ohne einen Rucksack. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sind gültig, wenn sie in den richtigen Container aufgelöst werden. ground oder 0 wählt explizit Land aus; -1 – der gleiche Rucksackwähler. Ein unbekannter oder nicht angegebener Name verursacht einen Fehler, bevor das Element erfasst wird. Ohne Zielargument wird der Rucksack verwendet.
- `x` – Mit einem Container – X im Gump, Standard 65535 (automatisch). Am Boden – Welt X, Standardcharakter X.
- `y` — Y im Gump oder Welt Y; Standardmäßig ist 65535 für Container oder Y-Zeichen für Land.
- `z` – Höhe, standardmäßig 0 in einem Container oder Z eines Charakters auf dem Boden.
- `timeout` – Siebtes Argument: maximale Wartezeit in ms, Standard 1000; ein negativer Wert entspricht 0. Wird nur mit dem achten waitConfirmation=true verwendet.
- `waitConfirmation` – Achtes Argument: true/1 beinhaltet die Erwartung einer beobachteten Veränderung in der Welt; false/0 (Standard) gibt das Ergebnis des Sendens einer Anfrage zurück.

<a name="entry-api-uo-moveitem-rückgabewert"></a>
### Rückgabewert

int 1 – der Client hat die Erfassungs- und Rücksetzanforderung akzeptiert; 0 – Die Anfrage konnte nicht abgeschlossen werden. Bei waitConfirmation=true ist zusätzlich eine beobachtbare Änderung des Containers/der Koordinaten oder eine Verringerung des ursprünglichen Stapels erforderlich. Dies ist nicht der serial des neuen Stapels und nicht die Anzahl der übertragenen Gegenstände. Der Server kann den Betrieb verweigern.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-moveitem-verhalten"></a>
### Verhalten

- Alle Argumentlängen von 1 bis 8 werden unterstützt. Bei gegebenem x können Sie y/z weglassen: Für sie werden die beschriebenen Standardwerte verwendet.
- Der bekannte Zielname wird vor der Erfassung aufgelöst. Verwenden Sie für Erde explizit „ground/0“; Ein Tippfehler im Namen sollte den Artikel nicht auf den Boden werfen.
- Der Gegenstand kann sich in einer Truhe, einer Tasche oder einem Rucksack befinden: ground legt den Zielort auf dem Boden fest, unabhängig vom Originalbehälter. Das erste Argument gibt den serial des Gegenstands selbst an, nicht die Truhe oder type. Das Team führt den Tackling selbst aus; Es ist nicht erforderlich, das Element zuerst mit der Maus anzufassen.
- Wenn DropCheckCoord eingeschaltet ist, wird das Ablassen auf den Boden über zwei Zellen hinaus abgelehnt. Zusätzlich prüft der Server die Verfügbarkeit von Speicherplatz. X/Y sind Kartenzellen, keine Gump-Pixel; Z – Höhe der ausgewählten Fläche, einschließlich Negativ. Bei einem Container bedeutet X/Y immer noch die Position innerhalb seines Gummis.
- Beim Warten auf Bestätigung wird der Zustand der Welt des Kunden verwendet: für einen Teilstapel eine Mengenreduzierung, für einen Ganzen einen Container und für den Boden ein anderes X/Y/Z. Die genaue Lage des Kaugummis im Inneren des Behälters wird durch diese Erwartung nicht bestätigt; Verschwindende/verschmelzende Stapel können die Überprüfung erschweren.
- Dies ist keine Bestätigung einer separaten Transaktion ID. Wenn sich der Artikel bereits im selben Container befand, beweist die Zuordnung des Containers nicht, dass es sich um eine neue Bewegung innerhalb des Gumps handelt.

<a name="entry-api-uo-moveitem-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-moveitem-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.MoveItem("lasttarget");
UO.Print("MoveItem: " + Convert.ToString(result));
```

<a name="entry-api-uo-moveitem-1-der-gesamte-gegenstand-im-rucksack-ist-ein-direktes-skript"></a>
#### 1. Der gesamte Gegenstand im Rucksack ist ein direktes Skript

**Parameter und Ablauf:**

- Beute – Name AddObject; Betrag fehlt und entspricht 0, Ziel ist Rucksack.
- Es wird ein Artikel/Stapel übertragen, nicht alle Artikel eines bestimmten Typs.

```csharp
var ok = UO.MoveItem("loot");
UO.Print("Move request: " + Convert.ToString(ok));
```

<a name="entry-api-uo-moveitem-2-teil-des-stapels-an-einen-bestimmten-ort-der-truhe--skriptfunktion"></a>
#### 2. Teil des Stapels an einen bestimmten Ort der Truhe – Skriptfunktion

**Parameter und Ablauf:**

- Menge=10 Einheiten eines Stapels, Truhe ist der Name des Behälters, x/y=60/70 im Gump, z=0.
- Die Menge hat nicht den von MassMove übernommenen Wert „zehn Stapel“.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.MoveItem("loot", 10, "chest", 60, 70, 0);
    return null;
}
```

<a name="entry-api-uo-moveitem-3-das-land-unter-dem-charakter-ist-eine-szenarioklasse"></a>
#### 3. Das Land unter dem Charakter ist eine Szenarioklasse

**Parameter und Ablauf:**

- ground wählt explizit Land aus; fehlende X/Y/Z werden aus dem Zeichen übernommen.
- Übergeben Sie für einen anderen Punkt dessen Weltkoordinaten unter Berücksichtigung der Entfernung und DropCheckCoord.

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
        var ok = UO.MoveItem("loot", 0, "ground");
        return null;
    }
}
```

<a name="entry-api-uo-moveitem-4-von-der-truhe-bis-zum-boden-neben-der-figur--direktes-drehbuch"></a>
#### 4. Von der Truhe bis zum Boden neben der Figur – direktes Drehbuch

**Parameter und Ablauf:**

- ground_item – serial des ausgewählten Gegenstands in einer offenen Truhe gespeichert. Die ursprüngliche Truhe wird nicht als separater Parameter übergeben. amount=0 nimmt den gesamten Stapel; Beispielsweise nimmt 10 bis zu zehn Einheiten dieses Stapels ein.
- ground wählt eindeutig Land aus. x/y – absolute Koordinaten der Zelle eine Zelle entlang X vom Zeichen entfernt; z wird aus dem Zeichen übernommen und ist geeignet, wenn die angrenzende Fläche auf gleicher Höhe liegt. Stellen Sie auf einer Treppe, einem Tisch oder einem anderen Boden den tatsächlichen Z der gewünschten Oberfläche ein.
- sent=1 bedeutet das Senden einer Anfrage durch den Client; Ohne den achten Parameter wird keine Serverbestätigung erwartet. Der Wert 0 bedeutet, dass die Anfrage fehlgeschlagen ist. Dies ist das numerische Flag int 1/0: Scheck gesendet != 0 oder gesendet == 0; Der Vergleich mit bool ist ungültig.
- Um direkt vor Ihren Füßen zurückzusetzen, reicht UO.MoveItem('ground_item', 0, 'ground'): Alle drei Koordinaten werden vom Charakter übernommen. Um es in einer Truhe zu platzieren, geben Sie anstelle von ground serial/den Namen der Truhe und die Koordinaten ihres Zahnfleisches an.

```csharp
UO.AddObject("ground_item");
var x = UO.GetX() + 1;
var y = UO.GetY();
var z = UO.GetZ();
var sent = UO.MoveItem("ground_item", 0, "ground", x, y, z);
if (Truth(sent == 1))
{
    UO.Print("Ground move request sent");
}
else
{
    UO.Print("Ground move request was not sent");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moveitem-5-beobachtbare-bestätigung-anfordern--skriptfunktion"></a>
#### 5. Beobachtbare Bestätigung anfordern – Skriptfunktion

**Parameter und Ablauf:**

- timeout=1500 ms wird verwendet, weil waitConfirmation=true. x/y=-1 – automatische Platzierung.
- 0 kann auf eine Zeitüberschreitung für eine bereits gesendete Anfrage hinweisen. Wiederholen Sie die Übertragung nicht blind; Bitte überprüfen Sie zunächst den aktuellen Zustand des Artikels.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ok = UO.MoveItem("loot", 0, "backpack", -1, -1, 0, 1500, true);
    if (Truth(ok == 0))
    {
        UO.Print("Move was rejected or not confirmed");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveitem-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-moveitem-uomoveitemid--uomoveitemany"></a>
#### `UO.MoveItem(id)` — `UO.MoveItem(Any)`

**Parameter:** `id` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](DE-Runtime-Helpers-8#helper-868ad4e4b2e9184f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](DE-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id })`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id)

            => CompactMoveItem(new[] { id });
```

<a name="entry-api-uo-moveitem-uomoveitemid-amount--uomoveitemanyany"></a>
#### `UO.MoveItem(id, amount)` — `UO.MoveItem(Any,Any)`

**Parameter:** `id` (Any), `amount` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](DE-Runtime-Helpers-4#helper-401eee3cd0f92b94).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](DE-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount })`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount)

            => CompactMoveItem(new[] { id, amount });
```

<a name="entry-api-uo-moveitem-uomoveitemid-amount-targetcontainer--uomoveitemanyanyany"></a>
#### `UO.MoveItem(id, amount, targetContainer)` — `UO.MoveItem(Any,Any,Any)`

**Parameter:** `id` (Any), `amount` (Any), `targetContainer` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](DE-Runtime-Helpers-8#helper-8a3ec2864d6ecb61).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](DE-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer })`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer)

            => CompactMoveItem(new[] { id, amount, targetContainer });
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x--uomoveitemanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x)` — `UO.MoveItem(Any,Any,Any,Any)`

**Parameter:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](DE-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](DE-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x-y--uomoveitemanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y)` — `UO.MoveItem(Any,Any,Any,Any,Any)`

**Parameter:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](DE-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](DE-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="entry-api-uo-moveitem-uomoveitemid-amount-targetcontainer-x-y-z--uomoveitemanyanyanyanyanyany"></a>
#### `UO.MoveItem(id, amount, targetContainer, x, y, z)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any)`

**Parameter:** `id` (Any), `amount` (Any), `targetContainer` (Any), `x` (Any), `y` (Any), `z` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveItem`](DE-Runtime-Helpers-C#helper-c6ff602978ef5c0f).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](DE-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(new[] { id, amount, targetContainer, x, y, z })`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int MoveItem(InjectionValue id, InjectionValue amount, InjectionValue targetContainer, InjectionValue x, InjectionValue y, InjectionValue z)

            => CompactMoveItem(new[] { id, amount, targetContainer, x, y, z });
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x-y-z-timeout--uomoveitemanyanyanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y, z, timeout)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any), `z` (Any), `timeout` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](DE-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](DE-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<a name="entry-api-uo-moveitem-uomoveitemitem-amount-container-x-y-z-timeout-waitconfirmation--uomoveitemanyanyanyanyanyanyanyany"></a>
#### `UO.MoveItem(item, amount, container, x, y, z, timeout, waitConfirmation)` — `UO.MoveItem(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `item` (Any), `amount` (Any), `container` (Any), `x` (Any), `y` (Any), `z` (Any), `timeout` (Any), `waitConfirmation` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [MoveItem]`](DE-Runtime-Helpers-B#helper-bb8ce0ee4e4aaca7).
- [`InjectionScript.Runtime.InjectionApiUO.CompactMoveItem`](DE-Runtime-Helpers-5#helper-5dc3c3d9f535fb63): `CompactMoveItem(values)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(CompactMoveItem(values))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveitems"></a>

[Українська](UO-Commands-23#entry-api-uo-moveitems) · [Русский](RU-UO-Commands-23#entry-api-uo-moveitems) · [English](EN-UO-Commands-18#entry-api-uo-moveitems) · [Deutsch](DE-UO-Commands-19#entry-api-uo-moveitems) · [Français](FR-UO-Commands-20#entry-api-uo-moveitems) · [Italiano](IT-UO-Commands-19#entry-api-uo-moveitems) · [Español](ES-UO-Commands-19#entry-api-uo-moveitems) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-moveitems) · [日本語](JA-UO-Commands-21#entry-api-uo-moveitems) · [한국어](KO-UO-Commands-20#entry-api-uo-moveitems)

<a name="entry-api-uo-moveitems-uomoveitems"></a>
## UO.MoveItems

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-moveitems-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.MoveItems(object? container, object? itemsType, object? itemsColor, object? moveIntoID, object? x, object? y, object? z, object? delayMS);
```

Überträgt alle geeigneten Gegenstände direkt von einem Behälter in einen anderen oder auf den Boden. Elemente werden mit graphic und hue ausgewählt; Jeder Stapel wird vollständig übertragen. Dabei geht es um das Tragen von Dingen, nicht um das Gehen von Charakteren oder die interaktive Aktivierung von MassMove.

<a name="entry-api-uo-moveitems-parameter"></a>
### Parameter

- `container` – Seriennummer des Quellcontainers, z. B. backpack, „backpack“, Name AddObject oder Hex-ID. Der Inhalt muss bereits heruntergeladen sein. 0 ist keine gültige Quelle; ground wählt keine Dinge rund um den Charakter aus. Verwenden Sie für einen Rucksack backpack anstelle von self.
- `itemsType` – Grafisches Element, zum Beispiel 0x0EED – Gold. Nicht ID Dinge und nicht mobile Körper. Negative Zahl oder 0xFFFF – alle Typen. Array-/Typmaske wird nicht akzeptiert.
- `itemsColor` – Dinge färben. -1 (oder eine andere negative Zahl) und 0xFFFF – beliebig; 0 - nur hue 0. Nicht serial und keine Bekanntheit.
- `moveIntoID` – Seriennummer des Zielcontainers oder Objektalias. Für deinen Rucksack – backpack. Für Land – die Zahl 0 (auch ground/"ground"/UO.Ground()). Quelle und Ziel müssen unterschiedlich sein. -1 ist in diesem Befehl nicht die Abkürzung für backpack. Self - serial mobile anstatt seinen Rucksack automatisch auszutauschen.
- `x` – Für einen Container ungleich Null die Position INNERHALB seines Gumps; -1,-1 überlassen Sie die Platzierung dem Server. Am Boden – Weltkoordinaten 0..65535, beide sind erforderlich und nicht negativ. Nicht die Bildschirmpixel der Spielwelt und nicht der Endpunkt der Route.
- `y` – Für einen Container ungleich Null die Position INNERHALB seines Gumps; -1,-1 überlassen Sie die Platzierung dem Server. Am Boden – Weltkoordinaten 0..65535, beide sind erforderlich und nicht negativ. Nicht die Bildschirmpixel der Spielwelt und nicht der Endpunkt der Route.
- `z` – Höhe der Welt, wenn sie auf dem Boden liegt; Verwenden Sie die tatsächliche Höhe des Standorts (Protokollbereich -128..127). Geben Sie im Containerbeispiel 0 an. Dies ist kein Ausrüstungsschichtindex.
- `delayMS` – Verzögerung zwischen akzeptierten Anfragen in Millisekunden. In Wirklichkeit ist max(GrabDelay, max(0, DelayMS)); Es gibt auch eine Wartezeit nach der letzten gesendeten Überweisung. 350 bedeutet nicht 350 Elemente und garantiert keine Bestätigung in 350 ms.

<a name="entry-api-uo-moveitems-rückgabewert"></a>
### Rückgabewert

Registrierung object? gibt tatsächlich int 1/true zurück, wenn mindestens eine Übertragungsanforderung akzeptiert wird, andernfalls 0/false. Hierbei handelt es sich nicht um eine Anzahl von Artikeln oder um eine Garantie dafür, dass ALLE Übereinstimmungen übertragen werden. Überprüfen Sie den Inhalt, nachdem der Server antwortet. Eine Notstornierung bricht den Vorgang ab und ist nicht zur Rückgabe von false erforderlich.

<a name="entry-api-uo-moveitems-verhalten"></a>
### Verhalten

- Alle acht Argumente sind erforderlich. Eine Liste direkter Kinder des Originalcontainers wird einmal erstellt; Es gibt keine rekursive Durchquerung. Sobald eine Tasche in der Liste enthalten ist, wird sie zusammen mit ihrem Inhalt als ein Element verschoben und nicht ausgepackt.
- Nimmt den gesamten aktuellen Stapel jedes Spiels. Der Grenzwert für die Anzahl der Artikel oder Einheiten wird durch diesen Befehl nicht festgelegt; für solche Szenarien siehe [UO.MassMove](DE-UO-Commands-19#entry-api-uo-massmove). Ignore wird für dieses Beispiel nicht als zusätzlicher Filter verwendet.
- Vor jeder Aktion wird erneut überprüft, ob sich der Artikel noch im Originalbehälter befindet. Das Verbot, einen Container in sich selbst/einen Nachkommen zu verschachteln, und die Nichtverfügbarkeit des Artikels können zu einem Überspringen führen. Eine Warteschlange ist keine Transaktion: Bereits übermittelte Aktionen werden nicht zurückgesetzt.
- Wenn Quelle=0, identische Quelle/Ziel oder Masse mit negativem X/Y, wird 0 zurückgegeben und ein Fehler gemeldet. Der Server bestimmt die Auflösung, den Bereich, die Kapazität und das Endergebnis. Führen Sie keine anderen Arbeiten mit angehobenen Gegenständen gleichzeitig durch.

<a name="entry-api-uo-moveitems-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-moveitems-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.MoveItems("lasttarget", 0x0EED, -1, "backpack", -1, -1, 0, 350);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-moveitems-1-sammle-gold-aus-einer-ausgewählten-truhe-in-einen-rucksack--direktes-skript"></a>
#### 1. Sammle Gold aus einer ausgewählten Truhe in einen Rucksack – direktes Skript

**Parameter und Ablauf:**

- 0x0EED - type Gold; -1 bis ItemsColor – jedes hue. -1,-1 nach backpack ist die automatische Position im Gump, nicht am Boden. 350 ms – die minimal gewünschte Verzögerung unter Berücksichtigung von GrabDelay. Alle geraden Goldstapel werden im Ganzen genommen.

```csharp
var source = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(source == 0) || Truth(source == UO.Backpack()) || !(Truth(UO.Exists(source))))
{
    return null;
}
var sent = UO.MoveItems(source, 0x0EED, -1, "backpack", -1, -1, 0, 350);
if (Truth(Truth(sent) == false))
{
    UO.Print("No gold transfer request was accepted");
}

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-moveitems-2-legen-sie-bandagen-an-der-angegebenen-stelle-des-zahnfleisches-der-brust-an--skriptfunktion"></a>
#### 2. Legen Sie Bandagen an der angegebenen Stelle des Zahnfleisches der Brust an – Skriptfunktion

**Parameter und Ablauf:**

- 0x0E21 – Bandagen, nicht der menschliche Körper. backpack ist die Quelle, Ziel ist serial der Truhe. Alle Spiele sind auf einen Punkt gerichtet 30,40; Der Server kann die Stapel zusammenführen oder die Position anpassen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var destination = Asc(UO.GetSerial("lasttarget"), 0);
    if (Truth(destination == 0) || Truth(destination == UO.Backpack()) || !(Truth(UO.Exists(destination))))
    {
        return null;
    }

    var sent = UO.MoveItems("backpack", 0x0E21, -1, destination, 30, 40, 0, 350);
    if (Truth(sent != 0))
    {
        UO.Print("Transfer requested; verify the destination contents");
    }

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

<a name="entry-api-uo-moveitems-3-alle-geraden-stapel-des-ausgewählten-type-nebeneinander-auf-den-boden-legen--szenarioklasse"></a>
#### 3. Alle geraden Stapel des ausgewählten type nebeneinander auf den Boden legen – Szenarioklasse

**Parameter und Ablauf:**

- itemType gibt den Typ an, nicht die Menge; Alle geraden Stapel werden in einem Rucksack transportiert. X+1/Y/Z ist ein Beispiel für einen benachbarten Punkt auf gleicher Höhe: Wählen Sie für eine Neigung/Wand die richtige Koordinate aus. Für den Weltmodus ist eine 0-Zuweisung erforderlich. true gibt nur eine akzeptierte Anfrage an, keinen freigegebenen Rucksack.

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
        if (!(Truth(DropTypeBesideMe(0x0EED))))
        {
            UO.Print("No ground drop request was accepted");
        }

        return null;
    }

    dynamic DropTypeBesideMe(dynamic itemType)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
        {
            return false;
        }

        var x = UO.GetX() + 1;
        var y = UO.GetY();
        var z = UO.GetZ();
        return UO.MoveItems("backpack", itemType, -1, 0, x, y, z, 350);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveitems-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-moveitems-uomoveitemscontainer-itemstype-itemscolor-moveintoid-x-y-z-delayms--uomoveitemsanyanyanyanyanyanyanyany"></a>
#### `UO.MoveItems(container, itemsType, itemsColor, moveIntoID, x, y, z, delayMS)` — `UO.MoveItems(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `container` (Any), `itemsType` (Any), `itemsColor` (Any), `moveIntoID` (Any), `x` (Any), `y` (Any), `z` (Any), `delayMS` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-4#helper-4bd96a4eb4b62879).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.MoveItems`](DE-Runtime-Helpers-7#helper-7261a5608a571268): `bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "moveitems": return new InjectionValue(bridge.MoveItems(Arg(0), ResolveType(arguments[1]), Arg(2), Arg(3), Arg(4), Arg(5), Arg(6), Arg(7)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-moveoff"></a>

<a name="entry-api-uo-moveoff-uomoveoff"></a>
## UO.MoveOff

[Українська](UO-Topic-movement#uo-moveoff) · [Русский](RU-UO-Topic-movement#uo-moveoff) · [English](EN-UO-Topic-movement#uo-moveoff) · [Deutsch](DE-UO-Topic-movement#uo-moveoff) · [Français](FR-UO-Topic-movement#uo-moveoff) · [Italiano](IT-UO-Topic-movement#uo-moveoff) · [Español](ES-UO-Topic-movement#uo-moveoff) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveoff) · [日本語](JA-UO-Topic-movement#uo-moveoff) · [한국어](KO-UO-Topic-movement#uo-moveoff)

<a name="entry-api-uo-moveoff-uo-moveoff-c-signaturen"></a>
<a name="entry-api-uo-moveoff-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.MoveOff();
```


<a name="entry-api-uo-moveoff-uo-moveoff-parameter"></a>
<a name="entry-api-uo-moveoff-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-moveoff-uo-moveoff-rückgabewert"></a>
<a name="entry-api-uo-moveoff-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; es ist nicht true/false oder die Anzahl der Schritte.

<a name="entry-api-uo-moveoff-uo-moveoff-verhalten"></a>
<a name="entry-api-uo-moveoff-verhalten"></a>
### Verhalten

- Ändert das Flag MoveEnabled im Laufzeitzustand. Dies ist keine universelle Zeichensperre: MoveXYZ, Step und die Maus werden nicht von diesem Flag gesteuert.
- MoveOff stoppt einen bereits laufenden Pathfinder nicht; es erfordert MoverStop.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-moveoff-uo-moveoff-eigenständige-c-skripte"></a>
<a name="entry-api-uo-moveoff-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-moveoff-uo-moveoff-einfaches-beispiel"></a>
<a name="entry-api-uo-moveoff-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.MoveOff");
UO.MoveOff();
```

<a name="entry-api-uo-moveoff-uo-moveoff-1-schlüsselschrittauflösung-ändern--direktes-skript"></a>
<a name="entry-api-uo-moveoff-1-schlüsselschrittauflösung-ändern--direktes-skript"></a>
#### 1. Schlüsselschrittauflösung ändern – Direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.

```csharp
UO.MoveOff();
```

<a name="entry-api-uo-moveoff-uo-moveoff-3-schritte-ausschalten-und-automatische-route-separat-entfernen--skriptklasse"></a>
<a name="entry-api-uo-moveoff-3-schritte-ausschalten-und-automatische-route-separat-entfernen--skriptklasse"></a>
#### 3. Schritte ausschalten und automatische Route separat entfernen – Skriptklasse

**Parameter und Ablauf:**

- Die beiden Teams steuern unterschiedliche Bewegungsmechanismen.
- Move() liest die automatische Route; Betrachten Sie es nicht als Test von MoveEnabled.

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
        UO.MoveOff();
        UO.MoverStop();
        UO.Print(Convert.ToString(UO.Move()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moveoff-uo-moveoff-implementierung-des-befehls"></a>
<a name="entry-api-uo-moveoff-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-moveoff-uo-moveoff-uomoveoff--uomoveoff"></a>
<a name="entry-api-uo-moveoff-uomoveoff--uomoveoff"></a>
#### `UO.MoveOff()` — `UO.MoveOff()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOff`](DE-Runtime-Helpers-E#helper-ea8c1cf03da978bf).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](DE-Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(false)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void MoveOff() => bridge.EnableMove(false);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moveoff-uo-moveon"></a>


<a name="entry-api-uo-moveon"></a>

<a name="entry-api-uo-moveon-uomoveon"></a>
## UO.MoveOn

[Українська](UO-Topic-movement#uo-moveon) · [Русский](RU-UO-Topic-movement#uo-moveon) · [English](EN-UO-Topic-movement#uo-moveon) · [Deutsch](DE-UO-Topic-movement#uo-moveon) · [Français](FR-UO-Topic-movement#uo-moveon) · [Italiano](IT-UO-Topic-movement#uo-moveon) · [Español](ES-UO-Topic-movement#uo-moveon) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moveon) · [日本語](JA-UO-Topic-movement#uo-moveon) · [한국어](KO-UO-Topic-movement#uo-moveon)

<a name="entry-api-uo-moveon-uo-moveon-c-signaturen"></a>
<a name="entry-api-uo-moveon-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.MoveOn();
```


<a name="entry-api-uo-moveon-uo-moveon-parameter"></a>
<a name="entry-api-uo-moveon-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-moveon-uo-moveon-rückgabewert"></a>
<a name="entry-api-uo-moveon-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; es ist nicht true/false oder die Anzahl der Schritte.

<a name="entry-api-uo-moveon-uo-moveon-verhalten"></a>
<a name="entry-api-uo-moveon-verhalten"></a>
### Verhalten

- Ändert das Flag MoveEnabled im Laufzeitzustand. Dies ist keine universelle Zeichensperre: MoveXYZ, Step und die Maus werden nicht von diesem Flag gesteuert.
- MoveOff stoppt einen bereits laufenden Pathfinder nicht; es erfordert MoverStop.
- Die Einstellung gehört zur aktuellen Skriptausführung. Ein neuer Lauf kopiert einmal die unabhängigen Engine-/Chat-Standardwerte, nicht das grafische Profile. Ein Skript-Setter ändert weder die GUI noch bereits laufende Skripte. Benannte Objekte, Typen, Ausrüstungssets, Ignore-Listen und globale Werte behalten bewusst ihren dokumentierten gemeinsamen Gültigkeitsbereich. Ein einzelner Chatbefehl ändert den dauerhaften Engine-Kontext. Spätere Befehle lesen diesen Wert, neue Läufe kopieren ihn; vorhandene Läufe behalten ihre Werte. Die Chat-Automatisierung hat einen eigenen Controller, der nach der Rückkehr des Befehls weiterarbeitet. GUI-Automatisierung verwendet getrennte Einstellungen.

<a name="entry-api-uo-moveon-uo-moveon-eigenständige-c-skripte"></a>
<a name="entry-api-uo-moveon-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-moveon-uo-moveon-einfaches-beispiel"></a>
<a name="entry-api-uo-moveon-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.MoveOn");
UO.MoveOn();
```

<a name="entry-api-uo-moveon-uo-moveon-1-schlüsselschrittauflösung-ändern--direktes-skript"></a>
<a name="entry-api-uo-moveon-1-schlüsselschrittauflösung-ändern--direktes-skript"></a>
#### 1. Schlüsselschrittauflösung ändern – Direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.

```csharp
UO.MoveOn();
```

<a name="entry-api-uo-moveon-uo-moveon-implementierung-des-befehls"></a>
<a name="entry-api-uo-moveon-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-moveon-uo-moveon-uomoveon--uomoveon"></a>
<a name="entry-api-uo-moveon-uomoveon--uomoveon"></a>
#### `UO.MoveOn()` — `UO.MoveOn()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.MoveOn`](DE-Runtime-Helpers-3#helper-390b4557b5fb67a5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnableMove`](DE-Runtime-Helpers-4#helper-4522f6fec946a11c): `bridge.EnableMove(true)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void MoveOn() => bridge.EnableMove(true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moveon-uo-movexy"></a>


<a name="entry-api-uo-moverstop"></a>

<a name="entry-api-uo-moverstop-uomoverstop"></a>
## UO.MoverStop

[Українська](UO-Topic-movement#uo-moverstop) · [Русский](RU-UO-Topic-movement#uo-moverstop) · [English](EN-UO-Topic-movement#uo-moverstop) · [Deutsch](DE-UO-Topic-movement#uo-moverstop) · [Français](FR-UO-Topic-movement#uo-moverstop) · [Italiano](IT-UO-Topic-movement#uo-moverstop) · [Español](ES-UO-Topic-movement#uo-moverstop) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moverstop) · [日本語](JA-UO-Topic-movement#uo-moverstop) · [한국어](KO-UO-Topic-movement#uo-moverstop)

<a name="entry-api-uo-moverstop-uo-moverstop-c-signaturen"></a>
<a name="entry-api-uo-moverstop-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.MoverStop();
```

Stoppt die automatische Route von Pathfinder.

<a name="entry-api-uo-moverstop-uo-moverstop-parameter"></a>
<a name="entry-api-uo-moverstop-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-moverstop-uo-moverstop-rückgabewert"></a>
<a name="entry-api-uo-moverstop-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert. Rufen Sie eine separate Leitung an; es ist nicht true/false oder die Anzahl der Schritte.

<a name="entry-api-uo-moverstop-uo-moverstop-verhalten"></a>
<a name="entry-api-uo-moverstop-verhalten"></a>
### Verhalten

- Entfernt lokale automatische Bewegung. Bereits gesendete Schritte und Serverbestätigungen werden nicht zurückgerufen.
- Dies ist nicht TerminateAll: Die Ausführung der verbleibenden Skriptzeilen und anderer Prozeduren wird fortgesetzt.

<a name="entry-api-uo-moverstop-uo-moverstop-eigenständige-c-skripte"></a>
<a name="entry-api-uo-moverstop-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-moverstop-uo-moverstop-einfaches-beispiel"></a>
<a name="entry-api-uo-moverstop-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.MoverStop");
UO.MoverStop();
```

<a name="entry-api-uo-moverstop-uo-moverstop-1-route-entfernen--direktes-skript"></a>
<a name="entry-api-uo-moverstop-1-route-entfernen--direktes-skript"></a>
#### 1. Route entfernen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.
- Der Befehl gibt keinen Erfolgscode zurück.

```csharp
UO.MoverStop();
```

<a name="entry-api-uo-moverstop-uo-moverstop-2-stoppen-sie-nur-wenn-die-route-aktiv-ist--skriptfunktion"></a>
<a name="entry-api-uo-moverstop-2-stoppen-sie-nur-wenn-die-route-aktiv-ist--skriptfunktion"></a>
#### 2. Stoppen Sie nur, wenn die Route aktiv ist – Skriptfunktion

**Parameter und Ablauf:**

- Move() liest automatische Bewegung.
- Print – lokale Skriptnachricht; Es handelt sich nicht um eine Serverbestätigung.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-moverstop-uo-moverstop-3-stoppen-sie-die-bewegung-und-überprüfen-sie-die-position--skriptklasse"></a>
<a name="entry-api-uo-moverstop-3-stoppen-sie-die-bewegung-und-überprüfen-sie-die-position--skriptklasse"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moverstop-uo-moverstop-implementierung-des-befehls"></a>
<a name="entry-api-uo-moverstop-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-moverstop-uo-moverstop-uomoverstop--uomoverstop"></a>
<a name="entry-api-uo-moverstop-uomoverstop--uomoverstop"></a>
#### `UO.MoverStop()` — `UO.MoverStop()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-C#helper-cb77bbb81037f93d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopMoving`](DE-Runtime-Helpers-F#helper-f8d64fb3c413a3c5): `bridge.StopMoving()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-moverstop-uo-moving"></a>


<a name="entry-api-uo-moving"></a>

<a name="entry-api-uo-moving-uomoving"></a>
## UO.Moving

[Українська](UO-Topic-movement#uo-moving) · [Русский](RU-UO-Topic-movement#uo-moving) · [English](EN-UO-Topic-movement#uo-moving) · [Deutsch](DE-UO-Topic-movement#uo-moving) · [Français](FR-UO-Topic-movement#uo-moving) · [Italiano](IT-UO-Topic-movement#uo-moving) · [Español](ES-UO-Topic-movement#uo-moving) · [繁體中文](ZH-TW-UO-Topic-movement#uo-moving) · [日本語](JA-UO-Topic-movement#uo-moving) · [한국어](KO-UO-Topic-movement#uo-moving)

<a name="entry-api-uo-moving-uo-moving-c-signaturen"></a>
<a name="entry-api-uo-moving-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Moving();
```

Liest die aktuelle Bewegung der Spielfigur auf der Client-Karte.

<a name="entry-api-uo-moving-uo-moving-parameter"></a>
<a name="entry-api-uo-moving-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-moving-uo-moving-rückgabewert"></a>
<a name="entry-api-uo-moving-rückgabewert"></a>
### Rückgabewert

Gibt eine Ganzzahl zurück. `1` steht für einen Schritt zu einem anderen Feld. `0` steht für Stillstand, Drehen auf der Stelle oder Warten auf die Routenberechnung.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-moving-uo-moving-verhalten"></a>
<a name="entry-api-uo-moving-verhalten"></a>
### Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-moving-uo-moving-eigenständige-c-skripte"></a>
<a name="entry-api-uo-moving-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-moving-uo-moving-einfaches-beispiel"></a>
<a name="entry-api-uo-moving-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Moving();
UO.Print("Moving: " + Convert.ToString(result));
```

<a name="entry-api-uo-moving-uo-moving-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
<a name="entry-api-uo-moving-1-überprüfen-sie-ihren-eigenen-status--direktes-skript"></a>
#### 1. Überprüfen Sie Ihren eigenen Status – direktes Skript

**Parameter und Ablauf:**

- Leere Klammern lauten self. aktiv – Nummer 1 oder 0; Der Nachrichtentext dient als Beispiel für die Verzweigungsverarbeitung.
- Gibt eine Ganzzahl zurück. `1` steht für einen Schritt zu einem anderen Feld. `0` steht für Stillstand, Drehen auf der Stelle oder Warten auf die Routenberechnung.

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

<a name="entry-api-uo-moving-uo-moving-2-die-überprüfung-der-anwesenheit-eines-zeichens-ist-eine-funktion-des-skripts"></a>
<a name="entry-api-uo-moving-2-die-überprüfung-der-anwesenheit-eines-zeichens-ist-eine-funktion-des-skripts"></a>
#### 2. Die Überprüfung der Anwesenheit eines Zeichens ist eine Funktion des Skripts

**Parameter und Ablauf:**

- Der Befehl hat kein Objektargument: Auch nach Exists(self) liest er nur seinen eigenen Zustand.
- Exists(self) prüft die Auslastung des Spielers getrennt von der angeforderten Flagge. Zwischen den Schecks kann sich die Welt verändern.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-moving-uo-moving-3-bemerken-sie-zustandsänderungen-ohne-endlos-warten-zu-müssen--skriptklasse"></a>
<a name="entry-api-uo-moving-3-bemerken-sie-zustandsänderungen-ohne-endlos-warten-zu-müssen--skriptklasse"></a>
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-moving-uo-moving-implementierung-des-befehls"></a>
<a name="entry-api-uo-moving-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-moving-uo-moving-uomoving--uomoving"></a>
<a name="entry-api-uo-moving-uomoving--uomoving"></a>
#### `UO.Moving()` — `UO.Moving()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Moving]`](DE-Runtime-Helpers-F#helper-f340681abf4115e4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsMoving`](DE-Runtime-Helpers-F#helper-f441b7694ce5c2a7): `bridge.IsMoving()`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.IsMoving()
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

[UO.LimitMove](DE-API-UO-LimitMove) — Reichweite der Bewegung. UO.LimitMove begrenzt die Zielentfernung: Standard 2000, Null unbegrenzt. Versteckte Grenzen von 4096 Schritten/Knoten oder 10000 Knoten entfallen. Die Arbeit erfolgt in abbrechbaren Abschnitten. GetPathArray berücksichtigt moveThroughNPC als Ausdauerschwelle sowie moveOpenDoor.


<a name="entry-api-uo-msg"></a>

[Українська](UO-Commands-23#entry-api-uo-msg) · [Русский](RU-UO-Commands-23#entry-api-uo-msg) · [English](EN-UO-Commands-18#entry-api-uo-msg) · [Deutsch](DE-UO-Commands-19#entry-api-uo-msg) · [Français](FR-UO-Commands-20#entry-api-uo-msg) · [Italiano](IT-UO-Commands-19#entry-api-uo-msg) · [Español](ES-UO-Commands-19#entry-api-uo-msg) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-msg) · [日本語](JA-UO-Commands-21#entry-api-uo-msg) · [한국어](KO-UO-Commands-20#entry-api-uo-msg)

<a name="entry-api-uo-msg-uomsg"></a>
## UO.Msg

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-msg-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Msg(object? message);
```

Zeigt eine lokale Meldung über den Skriptfortschritt oder die Stoppbedingung an. Du siehst es, nicht andere Spieler.

<a name="entry-api-uo-msg-parameter"></a>
### Parameter

<a name="entry-api-uo-msg-rückgabewert"></a>
### Rückgabewert

Ein Aufruf einer Methode mit einem Rückgabetyp `void` wird als eigenständige Anweisung C# geschrieben; Das Ergebnis ist nicht zuordenbar oder überprüfbar. Das Ausfüllen der Abrechnung stellt keine Bestätigung des Spielservers dar.

<a name="entry-api-uo-msg-verhalten"></a>
### Verhalten

- Die Nachricht wird im unteren linken Bereich des Spielfensters und im lokalen Protokoll angezeigt. Eine Kopie ist im Ausgang IDE verfügbar. Aktivieren Sie im allgemeinen Protokoll des Managers den Skriptnachrichtenfilter: Der Eintrag ist ohne das Spielfenster verfügbar. Der Nachrichtenfilter des Serversystems wählt solche Datensätze nicht aus. Das Netzwerk-Sprachpaket wird nicht gesendet. Für die Inschrift über dem Kopf steht UO.CharPrint.
- `UO.Print` fügt einen neuen Eintrag zum Spielnachrichtenprotokoll hinzu: Lesen oder speichern Sie zuerst die gewünschte Suchzeichenfolge/das gewünschte Suchergebnis und zeichnen Sie dann die Diagnosemeldung auf. Zeichnen Sie in einer schnellen Schleife Nachrichten auf, wenn Änderungen auftreten, und nicht bei jeder Iteration.
- Ohne Farbe wird hue 0x03B2 verwendet. UO.Print(text, color) akzeptiert zuerst Text; UO.ColorPrint(color, text) – Farbe zuerst.
- Trotz des Servernamens oder der Ähnlichkeit mit einer Netzwerknachricht gibt der Befehl nur lokalen Text aus. Um mit der Welt zu sprechen, verwenden Sie UO.Say.
- [UO.Print](DE-UO-Commands-21#entry-api-uo-print) · [UO.CharPrint](DE-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](DE-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](DE-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-msg-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-msg-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung und hat keinen Rückgabewert (`void`). Der Meldungstext steht direkt im Aufruf.

```csharp
UO.Msg("Hello from C#");
```

<a name="entry-api-uo-msg-1-kurzbericht--direktes-drehbuch"></a>
#### 1. Kurzbericht – direktes Drehbuch

**Parameter und Ablauf:**

- verarbeitet=12 — Demo-Anzahl der bereits verarbeiteten Elemente. Convert.ToString wandelt es in einen String um. In diesem Beispiel wird nur eine Zahl gemeldet. Die Objekte selbst werden nicht übertragen.

```csharp
var processed = 12;
UO.Msg("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-msg-2-überlastungswarnung--skriptfunktion"></a>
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
        UO.Msg("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-msg-3-nur-gewichtungsänderungen-melden--skriptklasse"></a>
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
            UO.Msg("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-msg-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-msg-uomsgmessage--uomsgstring"></a>
#### `UO.Msg(message)` — `UO.Msg(String)`

**Parameter:** `message` (String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Msg`](DE-Runtime-Helpers-0#helper-0153fb60b97570b9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](DE-Runtime-Helpers-A#helper-a346bde8beea23df): `bridge.ServerPrint(message)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Msg(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-name"></a>

[Українська](UO-Commands-23#entry-api-uo-name) · [Русский](RU-UO-Commands-23#entry-api-uo-name) · [English](EN-UO-Commands-18#entry-api-uo-name) · [Deutsch](DE-UO-Commands-19#entry-api-uo-name) · [Français](FR-UO-Commands-20#entry-api-uo-name) · [Italiano](IT-UO-Commands-19#entry-api-uo-name) · [Español](ES-UO-Commands-19#entry-api-uo-name) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-name) · [日本語](JA-UO-Commands-21#entry-api-uo-name) · [한국어](KO-UO-Commands-20#entry-api-uo-name)

<a name="entry-api-uo-name-uoname"></a>
## UO.Name

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-name-c-signaturen"></a>
### C#-Signaturen

```csharp
string UO.Name();
```

Liest den Namen des Charakters.

<a name="entry-api-uo-name-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-name-rückgabewert"></a>
### Rückgabewert

string ist ein dem Client bekannter Name. Eine leere Zeichenfolge bedeutet einen leeren/unbekannten Wert oder kein Objekt. Dies ist nicht serial oder ein Profilpfad. Der Name/Titel des Spiels ist nicht in die Sprache übersetzt IDE.

<a name="entry-api-uo-name-verhalten"></a>
### Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-name-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-name-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Name();
UO.Print("Name: " + Convert.ToString(result));
```

<a name="entry-api-uo-name-1-text-nach-anmeldung-anzeigen--direktskript"></a>
#### 1. Text nach Anmeldung anzeigen – Direktskript

**Parameter und Ablauf:**

- Es gibt keine Parameter: self wird gelesen.
- Die leere Zeichenfolge wird explizit behandelt; Dies ist nicht der Text „0“.

```csharp
var text = UO.Name();
if (Truth(text != ""))
{
    UO.Print(text);
}
else
{
    UO.Print("Text is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-name-2-text-zur-protokollnachricht-hinzufügen--skriptfunktion"></a>
#### 2. Text zur Protokollnachricht hinzufügen – Skriptfunktion

**Parameter und Ablauf:**

- Ihr Zeichen wird gelesen, der Wert wird als Zeile gespeichert.
- Der +-Operator verbindet Zeichenfolgen. Convert.ToString wird für dieses Ergebnis nicht benötigt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var text = UO.Name();
    UO.Print("Player имя: " + text);
    return null;
}
```

<a name="entry-api-uo-name-3-vergleichen-sie-zwei-schnappschüsse--szenarioklasse"></a>
#### 3. Vergleichen Sie zwei Schnappschüsse – Szenarioklasse

**Parameter und Ablauf:**

- Beide Aufrufe beziehen sich auf self; UO.Wait legt die Pause 1000 ms fest.
- Der Unterschied kann bedeuten, dass Daten aktualisiert werden oder die Welt verlassen wird. Das Beispiel ändert weder den Namen noch den Titel.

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
        var previous = UO.Name();
        await Delay(1000);
        var current = UO.Name();
        if (Truth(previous != current))
        {
            UO.Print("Updated text: " + current);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-name-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-name-uoname--uoname"></a>
#### `UO.Name()` — `UO.Name()`

**Parameter:** Keine Parameter.

**Ergebnis:** `string` / `String`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Name]`](DE-Runtime-Helpers-3#helper-32330721e3724d05).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetName`](DE-Runtime-Helpers-8#helper-85a5bc26826c730b): `bridge.GetName(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetName(bridge.Self)
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddText`](DE-Runtime-Helpers-6#helper-69230d5b0add3341).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-notoriety"></a>

[Українська](UO-Commands-23#entry-api-uo-notoriety) · [Русский](RU-UO-Commands-24#entry-api-uo-notoriety) · [English](EN-UO-Commands-18#entry-api-uo-notoriety) · [Deutsch](DE-UO-Commands-19#entry-api-uo-notoriety) · [Français](FR-UO-Commands-20#entry-api-uo-notoriety) · [Italiano](IT-UO-Commands-19#entry-api-uo-notoriety) · [Español](ES-UO-Commands-19#entry-api-uo-notoriety) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-notoriety) · [日本語](JA-UO-Commands-21#entry-api-uo-notoriety) · [한국어](KO-UO-Commands-20#entry-api-uo-notoriety)

<a name="entry-api-uo-notoriety-uonotoriety"></a>
## UO.Notoriety

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-notoriety-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Notoriety();
```

Liest den Ruf des Charakters aus dem Clientmodell.

<a name="entry-api-uo-notoriety-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-notoriety-rückgabewert"></a>
### Rückgabewert

int – 0=unbekannt, 1=unschuldig, 2=Verbündeter, 3=grau, 4=kriminell, 5=Feind, 6=Mörder, 7=unverwundbar. Dies ist ein Statuscode, nicht hue, Karma oder Ruhm. Unbekannt mobile ergibt 0.

<a name="entry-api-uo-notoriety-verhalten"></a>
### Verhalten

- Bereits empfangene lokale Daten werden gelesen. Die Anfrage öffnet den Status nicht und zwingt den Server nicht, ein Update zu senden. Nach einem Tod, einem Kartenübergang oder einer Objektlöschung können sich die Werte zwischen zwei Aufrufen ändern.
- C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-notoriety-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-notoriety-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(result));
```

<a name="entry-api-uo-notoriety-1-zeigen-sie-den-aktuellen-wert-ihres-charakters-an--direktes-skript"></a>
#### 1. Zeigen Sie den aktuellen Wert Ihres Charakters an – direktes Skript

**Parameter und Ablauf:**

- Der Aufruf ohne Argumente bezieht sich auf self. Der Ruf des Charakters wird im Wert gespeichert.
- Convert.ToString wandelt die auszugebende Zahl um und ändert die Bedeutung des Ergebnisses nicht.

```csharp
var value = UO.Notoriety();
UO.Print("Notoriety: " + Convert.ToString(value));
```

<a name="entry-api-uo-notoriety-2-wert-in-der-anwendungsvalidierung-verwenden--skriptfunktion"></a>
#### 2. Wert in der Anwendungsvalidierung verwenden – Skriptfunktion

**Parameter und Ablauf:**

- Der Wert wird einmal ohne Argumente gelesen. Der Ruf des Charakters wird in der Berechnung oder der angezeigten Bedingung verwendet.
- Numerische Schwellenwerte sind Beispiele für Skriptbedingungen und keine neuen Client-Grenzwerte. Das Feld speichert die oben beschriebenen Servereinheiten und Einschränkungen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var value = UO.Notoriety();
    if (Truth(value == 3) || Truth(value == 4))
    {
        UO.Print("Gray or criminal notoriety");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-notoriety-3-sehen-sie-sich-die-veränderung-in-einer-sekunde-an--skriptunterricht"></a>
#### 3. Sehen Sie sich die Veränderung in einer Sekunde an – Skriptunterricht

**Parameter und Ablauf:**

- Beide Aufrufe ohne Argument lesen ihren aktuellen Wert. UO.Wait(1000) gibt eine Pause in Millisekunden zwischen den Aufnahmen.
- Die verglichene Änderung ist der Ruf des Charakters. Ein Beispiel ändert nichts auf der Welt und wartet nicht endlos. Ereignisse innerhalb dieser Sekunde können übersehen werden.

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
        var before = UO.Notoriety();
        await Delay(1000);
        var after = UO.Notoriety();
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-notoriety-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-notoriety-uonotoriety--uonotoriety"></a>
#### `UO.Notoriety()` — `UO.Notoriety()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Notoriety]`](DE-Runtime-Helpers-3#helper-3f96de6c201325eb).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetNotoriety`](DE-Runtime-Helpers-2#helper-21db4f1b9aa0cfa5): `bridge.GetNotoriety(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](DE-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
() => bridge.GetNotoriety(bridge.Self)
```

**API-Erstellung:** Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](DE-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-numgumpbutton"></a>

[Українська](UO-Commands-23#entry-api-uo-numgumpbutton) · [Русский](RU-UO-Commands-24#entry-api-uo-numgumpbutton) · [English](EN-UO-Commands-18#entry-api-uo-numgumpbutton) · [Deutsch](DE-UO-Commands-19#entry-api-uo-numgumpbutton) · [Français](FR-UO-Commands-20#entry-api-uo-numgumpbutton) · [Italiano](IT-UO-Commands-19#entry-api-uo-numgumpbutton) · [Español](ES-UO-Commands-19#entry-api-uo-numgumpbutton) · [繁體中文](ZH-TW-UO-Commands-17#entry-api-uo-numgumpbutton) · [日本語](JA-UO-Commands-21#entry-api-uo-numgumpbutton) · [한국어](KO-UO-Commands-20#entry-api-uo-numgumpbutton)

<a name="entry-api-uo-numgumpbutton-uonumgumpbutton"></a>
## UO.NumGumpButton

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-numgumpbutton-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.NumGumpButton(object? gumpIndex, object? value);
```

Aktiviert eine vorhandene Server-Gump-Schaltfläche basierend auf dem strengen Fensterindex und der genauen ButtonID.

<a name="entry-api-uo-numgumpbutton-parameter"></a>
### Parameter

- `gumpIndex` – Obligatorisch int – Index des aktiven Server-Gumps, von 0 bis GetGumpsCount()-1. Dies ist nicht GumpID/serial. Negative Zahlen und Indizes außerhalb der Liste sind ungültig. Das Öffnen, Schließen und Neuanordnen von Fenstern kann den Index ändern; Überprüfen Sie GetGumpID/GetGumpSerial, bevor Sie handeln.
- `value` – int – ButtonID aus der Beschreibung eines regulären Buttons. Nicht die Zeilennummer, nicht die Schaltfläche graphic, nicht die GumpID.

<a name="entry-api-uo-numgumpbutton-rückgabewert"></a>
### Rückgabewert

int (bool) – 1, wenn das Fenster und die Schaltfläche gefunden werden und die lokale Aktion ausgeführt wird; 0 wenn kein Fenster/Knopf vorhanden ist. Beim Wechseln der Seite wird auch 1 zurückgegeben. Dies ist keine Bestätigung der Serververarbeitung.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-numgumpbutton-verhalten"></a>
### Verhalten

- Funktioniert mit aktiven Server-Gumps. Rucksack, Karte, Einstellungen und andere lokale Fenster sind in dieser Liste nicht enthalten. Ein Aufruf liest Daten im Spielthread; Verschiedene Anrufe können unterschiedliche Zustände der Liste sehen.
- Die Schaltfläche SwitchPage schaltet die Seite lokal um. Die Schaltfläche „Aktivieren“ löst eine Gump-Reaktion aus; Normalerweise schließt sich das Fenster. Im Gegensatz zu SendGumpSelect erfordert dieser Befehl eine vorhandene ButtonID im Kontrollbaum.

<a name="entry-api-uo-numgumpbutton-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-numgumpbutton-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.NumGumpButton(0, 77);
UO.Print("NumGumpButton: " + Convert.ToString(result));
```

<a name="entry-api-uo-numgumpbutton-1-drücken-sie-einen-bekannten-knopf--direktskript"></a>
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

<a name="entry-api-uo-numgumpbutton-2-überprüfen-sie-zuerst-den-fenstertyp--skriptfunktion"></a>
#### 2. Überprüfen Sie zuerst den Fenstertyp – Skriptfunktion

**Parameter und Ablauf:**

- 0x12345678 ist die erwartete GumpID, 100 ist die ButtonID. Diese beiden Zahlen gehören zu unterschiedlichen Räumen ID.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.GetGumpID(0) == 0x12345678))
    {
        var ok = UO.NumGumpButton(0, 100);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-numgumpbutton-3-kontrollkästchen-vor-der-schaltfläche-ändern--skriptklasse"></a>
#### 3. Kontrollkästchen vor der Schaltfläche ändern – Skriptklasse

**Parameter und Ablauf:**

- 33 – ID-Kontrollkästchen, 1 – aktivieren, 100 – ID-Taste. Der Kontrollkästchenstatus wird nur für die Schaltfläche „Aktivieren“ in die Antwort einbezogen.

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
        if (Truth(UO.NumGumpCheckBox(0, 33, 1)))
        {
            var ok = UO.NumGumpButton(0, 100);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-numgumpbutton-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-numgumpbutton-uonumgumpbuttongumpindex-value--uonumgumpbuttonanyany"></a>
#### `UO.NumGumpButton(gumpIndex, value)` — `UO.NumGumpButton(Any,Any)`

**Parameter:** `gumpIndex` (Any), `value` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-3#helper-3eee58472c3d56a3).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateGumpButton`](DE-Runtime-Helpers-B#helper-b514c45414447071): `bridge.ActivateGumpButton(Arg(0), Arg(1))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "numgumpbutton": return (bridge is IApiGumpAccess buttons

                    ? buttons.ActivateGumpButtonAtIndex(Arg(0), Arg(1)) : bridge.ActivateGumpButton(Arg(0), Arg(1))) != 0 ? InjectionValue.True : InjectionValue.False;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


