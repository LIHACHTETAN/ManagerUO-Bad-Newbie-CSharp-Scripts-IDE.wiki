# UO-Befehle 6

<a name="entry-api-uo-emoteaction"></a>

[Українська](UO-Commands-07#entry-api-uo-emoteaction) · [Русский](RU-UO-Commands-07#entry-api-uo-emoteaction) · [English](EN-UO-Commands-05#entry-api-uo-emoteaction) · [Deutsch](DE-UO-Commands-06#entry-api-uo-emoteaction) · [Français](FR-UO-Commands-06#entry-api-uo-emoteaction) · [Italiano](IT-UO-Commands-05#entry-api-uo-emoteaction) · [Español](ES-UO-Commands-06#entry-api-uo-emoteaction) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-emoteaction) · [日本語](JA-UO-Commands-06#entry-api-uo-emoteaction) · [한국어](KO-UO-Commands-06#entry-api-uo-emoteaction)

<a name="entry-api-uo-emoteaction-uoemoteaction"></a>
## UO.EmoteAction

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-emoteaction-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.EmoteAction(object? action);
```

Sendet den Namen der Zeichenaktion/Animationszeichenfolge an GameActions.EmoteAction.

<a name="entry-api-uo-emoteaction-parameter"></a>
### Parameter

- `action` – Aktionsname, z. B. Verbeugung oder Salut; umgewandelt in string. Die Aktionserkennung erfolgt durch GameActions.

<a name="entry-api-uo-emoteaction-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-emoteaction-verhalten"></a>
### Verhalten

- Dies ist eine Charakteraktion, nicht das Abdrucken einer Phrase in einer Zeitschrift. Der Befehl gibt keine Serverbestätigung zurück und wartet nicht auf eine Animation.

<a name="entry-api-uo-emoteaction-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-emoteaction-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.EmoteAction");
UO.EmoteAction("bow");
```

<a name="entry-api-uo-emoteaction-1-bow--direktes-drehbuch"></a>
#### 1. Bow – direktes Drehbuch

**Parameter und Ablauf:**

- Der Aktionsname ist „bow“.

```csharp
UO.EmoteAction("bow");
```

<a name="entry-api-uo-emoteaction-2-willkommen--skriptfunktion"></a>
#### 2. Willkommen – Skriptfunktion

**Parameter und Ablauf:**

- Der Aktionsname salute wird übergeben.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.EmoteAction("salute");
    return null;
}
```

<a name="entry-api-uo-emoteaction-3-name-aus-variable--skriptklasse"></a>
#### 3. Name aus Variable – Skriptklasse

**Parameter und Ablauf:**

- Die Aktionszeichenfolge wird ohne Zuweisung eines Objektziels übergeben.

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
        var action = "bow";
        UO.EmoteAction(action);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-emoteaction-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-emoteaction-uoemoteactionaction--uoemoteactionany"></a>
#### `UO.EmoteAction(action)` — `UO.EmoteAction(Any)`

**Parameter:** `action` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-B#helper-b444e90bbe174b77).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EmoteAction`](DE-Runtime-Helpers-5#helper-51064afdc3c824fd): `bridge.EmoteAction(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](DE-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "emoteaction": bridge.EmoteAction(Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-emptycontainer"></a>

[Українська](UO-Commands-07#entry-api-uo-emptycontainer) · [Русский](RU-UO-Commands-07#entry-api-uo-emptycontainer) · [English](EN-UO-Commands-05#entry-api-uo-emptycontainer) · [Deutsch](DE-UO-Commands-06#entry-api-uo-emptycontainer) · [Français](FR-UO-Commands-06#entry-api-uo-emptycontainer) · [Italiano](IT-UO-Commands-06#entry-api-uo-emptycontainer) · [Español](ES-UO-Commands-06#entry-api-uo-emptycontainer) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-emptycontainer) · [日本語](JA-UO-Commands-06#entry-api-uo-emptycontainer) · [한국어](KO-UO-Commands-06#entry-api-uo-emptycontainer)

<a name="entry-api-uo-emptycontainer-uoemptycontainer"></a>
## UO.EmptyContainer

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-emptycontainer-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.EmptyContainer(object? delay);
int UO.EmptyContainer(object? delay, object? source);
int UO.EmptyContainer(object? delay, object? source, object? destination);
```

Überträgt den gesamten direkten Inhalt einer Truhe, Tasche oder Leiche in den angegebenen Behälter. Der erste Parameter ist immer die Verzögerung in Millisekunden. Wenn keine Quelle angegeben ist, wird ein lokaler Bereich angezeigt: Wählen Sie den Quellcontainer aus. Das Standardziel ist der Rucksack des aktuellen Charakters.

<a name="entry-api-uo-emptycontainer-parameter"></a>
### Parameter

- `delay` – Erster erforderlicher Parameter: Verzögerung zwischen Übertragungen, in Millisekunden. Zum Beispiel 350 - 0,35 Sekunden. Es werden ganzzahlige Werte verwendet; negative werden auf 0 reduziert. GrabDelay wird dieser Verzögerung nicht separat hinzugefügt. Die letzte Pause wird gespeichert, damit die nächste Zeile die letzte Anfrage nicht überholt.
- `source` – Zweiter optionaler Parameter: serial des Quellcontainers, eine numerische/hexadezimale Zeichenfolge oder ein gespeicherter Objektname. lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my werden unterstützt. Wenn der Parameter fehlt oder gleich 0 ist, erscheint ein Fadenkreuz. Wählen Sie einen Containergegenstand oder eine Leiche aus; Esc bricht die Aktion ab.
- `destination` – Der dritte optionale Parameter ist serial oder der gespeicherte Name des Zielcontainers. backpack/self/my wähle den Rucksack des Charakters aus. receiving/catchbag wählen Sie den installierten SetCatchBag Container (oder Rucksack, falls nicht installiert) aus. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sind gültig, wenn sie in einen zugänglichen Container aufgelöst werden. Ein unbekannter oder nicht festgelegter Alias ​​führt zu einem Fehler. Wenn der Parameter nicht angegeben ist, wird der Rucksack verwendet. Die Containereinstellung receiving ändert diese Auswahl nicht. Das Ziel muss vorhanden sein und sich von der Quelle unterscheiden. Ground/0 ist hier kein gültiger Zielcontainer.

<a name="entry-api-uo-emptycontainer-rückgabewert"></a>
### Rückgabewert

int: 1 wenn die Quelle nicht leer war und für jedes ausgewählte direkte Element eine Übertragungsanforderung gesendet werden konnte; 0 wenn die Quelle leer ist, der Bereich abgebrochen ist, das Ziel falsch ist, das Download-Timeout oder ein teilweiser/vollständiger Sendefehler vorliegt. Dies ist das Ergebnis von Client-Anfragen und keine Garantie für eine vom Server bestätigte Entleerung.

<a name="entry-api-uo-emptycontainer-verhalten"></a>
### Verhalten

- Genaue Formen: EmptyContainer(Verzögerung), EmptyContainer(Verzögerung, Quelle), EmptyContainer(Verzögerung, Quelle, Ziel). Im Spielchat mit dem Standardpräfix: ,emptycontainer 350; aus dem Skript: UO.EmptyContainer(350).
- Beim Zielen wartet der Befehl auf Auswahl, Abbruch oder Notstopp. Der Client aktualisiert weiterhin das Image und das Netzwerk. Esc sendet keine Überträge, verwendet nicht das alte Objekt und gibt 0 zurück. Wenn diese Auswahl durch eine andere Sehenswürdigkeit ersetzt wird, wird die Aktion ebenfalls abgebrochen.
- Wenn der Inhalt noch nicht heruntergeladen wurde, öffnet der Client die Quelle und wartet bis 3000 ms auf die Antwort des Servers. Inhalte, die dem Client verborgen bleiben, können nicht ohne Einholung der Serverdaten übertragen werden. Eine unzugängliche/zu weit entfernte Truhe oder ein Serververbot führt eher zu einem Fehler als zur Auswahl eines anderen Containers.
- Nach Erhalt der Daten wird eine Liste der direkten Artikel erstellt. Jeder Stapel wird vollständig migriert, mit jeweils einer Erfassungs- und Rücksetzanforderung. Die beiliegende Tasche wird komplett getragen; Der Inhalt wird nicht separat durchsucht. Später hinzugefügte neue Elemente werden nicht in die aktuelle Liste aufgenommen.
- Vor jeder Anfrage wird erneut überprüft, ob sich der Artikel noch im Originalbehälter befindet. Sie können einen Container nicht in sich selbst oder in seinem eigenen untergeordneten Element verschachteln. Wenn der Cursor von einem anderen Element belegt ist, wird er durch den Befehl nicht in Ihrem Namen zurückgesetzt.
- Ein fehlender Zielbehälter wird nicht durch einen Rucksack ersetzt. Ein Ergebnis von 1 bedeutet nicht, dass der Server alle Aktionen akzeptiert hat: Überprüfen Sie ggf. den Inhalt nach der Aktualisierung des Servers. Ein Notstopp unterbricht das Warten; Bereits gesendete Aktionen werden nicht zurückgesetzt.
- Ein unbekannter gespeicherter Name oder ein ungültiges Argumentformat führt zu einem API-Fehler und nicht zu einer 0-Rückgabe. Unterscheiden Sie dies von einem gültigen serial fehlenden Objekt: Dafür gibt die Operation 0 zurück.

<a name="entry-api-uo-emptycontainer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-emptycontainer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.EmptyContainer(350);
UO.Print("EmptyContainer: " + Convert.ToString(result));
```

<a name="entry-api-uo-emptycontainer-1-wählen-sie-eine-truhe-oder-leiche-mit-einem-visier-aus-und-übertragen-sie-sie-in-den-rucksack--direktes-skript"></a>
#### 1. Wählen Sie eine Truhe oder Leiche mit einem Visier aus und übertragen Sie sie in den Rucksack – direktes Skript

**Parameter und Ablauf:**

- Der einzige Parameter „delay=350“ gibt das Intervall 350 ms an. Die Quelle fehlt, daher erscheint das Fadenkreuz.
- Auch das Ziel fehlt: Der Inhalt wandert in den Rucksack des Charakters. Wählen Sie den Behälter/die Leiche selbst, nicht nur einen Gegenstand darin.
- gesendet empfängt 1 oder 0. Die Bedeutung von 0 vereint Aufhebung, Leere und Scheitern; Weitere Informationen finden Sie auch im Magazin.

```csharp
UO.Print("Select a chest or corpse");
var sent = UO.EmptyContainer(350);
if (Truth(sent == 0))
{
    UO.Print("Cancelled, empty, unavailable, or a transfer failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-emptycontainer-2-von-einer-berühmten-truhe-bis-zu-einem-rucksack-ohne-zielfernrohr--skriptfunktion"></a>
#### 2. Von einer berühmten Truhe bis zu einem Rucksack ohne Zielfernrohr – Skriptfunktion

**Parameter und Ablauf:**

- Verzögerung=350; Quelle ist das tatsächliche serial der Brust, ersetzen Sie das ungefähre ID durch Ihr eigenes. Der Anblick erscheint nicht.
- Der dritte Parameter ist nicht angegeben, daher ist „destination=backpack“. Im Übertrag sind alle Arten von Direktartikeln und Vollstapeln enthalten.
- Print zeigt das Übermittlungsergebnis des Clients an, nicht die Anzahl der Elemente oder die Bestätigung des Servers.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

<a name="entry-api-uo-emptycontainer-3-zwischen-zwei-ausgewählten-containern--skriptklasse"></a>
#### 3. Zwischen zwei ausgewählten Containern – Skriptklasse

**Parameter und Ablauf:**

- AddObject mit einem Parameter fordert Sie auf, ein Objekt auszuwählen und speichert seinen Namen. Die beiden Auswahlen werden nacheinander durchgeführt.
- U EmptyContainer delay=350; source=source_bag; ziel=destination_bag. Der dritte Parameter gibt eine bestimmte Tasche anstelle eines Rucksacks an.
- Die Namen müssen sich auf verschiedene Container beziehen. Das gestrichene AddObject entfernt die bisherige Bedeutung seines Namens, sodass die alte Tasche nicht versehentlich verwendet wird.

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
        UO.Print("Select source");
        UO.AddObject("source_bag");
        UO.Print("Select destination");
        UO.AddObject("destination_bag");
        var sent = UO.EmptyContainer(350, "source_bag", "destination_bag");
        UO.Print("Client request result: " + Convert.ToString(sent));
        return null;
    }
}
```

<a name="entry-api-uo-emptycontainer-4-vom-zuletzt-geöffneten-container-bis-zu-einer-bestimmten-truhe--direktes-skript"></a>
#### 4. Vom zuletzt geöffneten Container bis zu einer bestimmten Truhe – direktes Skript

**Parameter und Ablauf:**

- Verzögerung=500 – Halbsekundenintervall. source=lastcontainer – der letzte vom Server in diesem Client geöffnete Container.
- Ziel – explizites ID Ihrer Brust; Beispiel ersetzen. lastcontainer und lastobject haben unterschiedliche Bedeutungen: der zuletzt geöffnete Container und das zuletzt verwendete Objekt.
- Bevor Sie beginnen, stellen Sie sicher, dass die zuletzt geöffnete Quelle diejenige war, die Sie benötigen. Der Carry öffnet seine verschachtelten Taschen nicht rekursiv.

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

<a name="entry-api-uo-emptycontainer-5-wählen-sie-eine-quelle-anhand-der-sicht-aus-geben-sie-das-ziel-im-voraus-an--skriptfunktion"></a>
#### 5. Wählen Sie eine Quelle anhand der Sicht aus, geben Sie das Ziel im Voraus an – Skriptfunktion

**Parameter und Ablauf:**

- Verzögerung=350; source=0 ruft gezielt den Bereich auf, behält aber die Möglichkeit, einen dritten Parameter zu übergeben.
- „destination=storage“ verweist auf eine zuvor gespeicherte Truhe. Sobald Sie eine Quelle auswählen, werden die Inhalte dorthin übertragen.
- Esc gibt „send=0“ ohne Umbruch zurück. Wenn der Speicher unbekannt ist oder nicht vorhanden ist, wird nicht automatisch ein anderer Container ausgewählt.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-emptycontainer-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay--uoemptycontainerany"></a>
#### `UO.EmptyContainer(delay)` — `UO.EmptyContainer(Any)`

**Parameter:** `delay` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](DE-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay-source--uoemptycontaineranyany"></a>
#### `UO.EmptyContainer(delay, source)` — `UO.EmptyContainer(Any,Any)`

**Parameter:** `delay` (Any), `source` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](DE-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<a name="entry-api-uo-emptycontainer-uoemptycontainerdelay-source-destination--uoemptycontaineranyanyany"></a>
#### `UO.EmptyContainer(delay, source, destination)` — `UO.EmptyContainer(Any,Any,Any)`

**Parameter:** `delay` (Any), `source` (Any), `destination` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-E#helper-e1e7ce7533942a32).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteEmptyContainer`](DE-Runtime-Helpers-2#helper-2dc73ae83515b4f2): `ExecuteEmptyContainer(arguments)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-energyresist"></a>

[Українська](UO-Commands-07#entry-api-uo-energyresist) · [Русский](RU-UO-Commands-07#entry-api-uo-energyresist) · [English](EN-UO-Commands-05#entry-api-uo-energyresist) · [Deutsch](DE-UO-Commands-06#entry-api-uo-energyresist) · [Français](FR-UO-Commands-06#entry-api-uo-energyresist) · [Italiano](IT-UO-Commands-06#entry-api-uo-energyresist) · [Español](ES-UO-Commands-06#entry-api-uo-energyresist) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-energyresist) · [日本語](JA-UO-Commands-06#entry-api-uo-energyresist) · [한국어](KO-UO-Commands-06#entry-api-uo-energyresist)

<a name="entry-api-uo-energyresist-uoenergyresist"></a>
## UO.EnergyResist

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-energyresist-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.EnergyResist();
```

Liest das Widerstandsfeld des aktuellen Charakters: Energie.

<a name="entry-api-uo-energyresist-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-energyresist-rückgabewert"></a>
### Rückgabewert

int ist der signierte Statuswert, -32768..32767 im Client-Modell. Der negative Wert bleibt erhalten. 0 kann echter Widerstand, fehlende Daten oder fehlender/zerstörter Spieler sein; GetResist ergibt auch 0 für einen unbekannten Selektor. Es handelt sich nicht um bool, ID, Geschicklichkeits- oder Widerstandsgrenze. 1 bedeutet einen Punkt, keinen Erfolg.

<a name="entry-api-uo-energyresist-verhalten"></a>
### Verhalten

- Der Befehl akzeptiert keine Argumente. Verwenden Sie die genauen Signaturen oben.
- Das Lesen im Spielthread erfordert Player.EnergyResistance, wenn der aktuelle Player existiert und nicht zerstört wurde; andernfalls 0. Ausrüstung wird nicht sortiert, Boni werden nicht neu berechnet, Status wird nicht abgefragt und es gibt kein Warten auf Updates. Ein gegenwärtiger Geist ist nicht gleichbedeutend mit einem zerstörten Spieler.
- Elementare Felder gibt es in den erweiterten Formen CharacterStatus (0x11), type >= 4. Der Befehl selbst prüft nicht die Server-Epoche. Der kompakte/alte Status ohne diese Felder verlässt den vorherigen Cache; Der neue Spieler ist zunächst 0. Giftresistenz ist keine Poisoned-Flagge; Es handelt sich auch nicht um eine Fertigkeit zur Abwehr von Zaubersprüchen.
- CharacterStatus prüft den erforderlichen Körper, bevor er den Namen, die Gesundheit und die eigenen Eigenschaften ändert, und übersetzt dann jedes Widerstandswort in ein signiertes Int16. Ein gekürzter Pflichtkörper verändert die bisherigen Daten nicht. Der optionale Schwanz type 6 behält die gleichen Regeln bei; Widerstandsbefehle lesen daraus keine Höchstgrenzen aus.
- Bei jedem Aufruf werden die lokalen Daten neu gelesen. Die Variable speichert den Snapshot; Einzelne Lesevorgänge können unterschiedliche Serveraktualisierungen erhalten. Bei einem Ergebnis ungleich Null wird die Verbindung nicht getestet. Null kann ein Wert oder keine Daten sein.
- Diese Funktionen registrieren die API. Sie werden nicht bei jedem Befehlsaufruf erneut ausgeführt. C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-energyresist-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-energyresist-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.EnergyResist();
UO.Print("EnergyResist: " + Convert.ToString(result));
```

<a name="entry-api-uo-energyresist-1-gespeicherten-wert-drucken--direktes-skript"></a>
#### 1. Gespeicherten Wert drucken – direktes Skript

**Parameter und Ablauf:**

- value speichert das Ergebnis eines Aufrufs. Convert.ToString formatiert die Zahl für das Protokoll. Es gibt keine Argumente: Sie können Ihren eigenen Charakter lesen.

```csharp
var value = UO.EnergyResist();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-energyresist-2-vergleichen-sie-zwei-bilder--skriptfunktion"></a>
#### 2. Vergleichen Sie zwei Bilder – Skriptfunktion

**Parameter und Ablauf:**

- Zwischen Vorher und Nachher liegen UO.Wait(500) Millisekunden; Der Unterschied kann negativ sein. Zwischenaktualisierungen können unter Umständen fehlen. Die Pause bezieht sich auf das Beispiel, nicht auf die Verzögerung API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.EnergyResist();
    await Delay(500);
    var after = UO.EnergyResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-energyresist-3-vollständige-funktion-zum-testen-des-minimalen-widerstands--skriptklasse"></a>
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

        var value = UO.EnergyResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-energyresist-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-energyresist-uoenergyresist--uoenergyresist"></a>
#### `UO.EnergyResist()` — `UO.EnergyResist()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-eb80d9c1ba6cced9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EnergyResistance`](DE-Runtime-Helpers-E#helper-e183783d59183dc5): `bridge.EnergyResistance`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "energyresist": return new InjectionValue(bridge.EnergyResistance);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equip"></a>

[Українська](UO-Commands-07#entry-api-uo-equip) · [Русский](RU-UO-Commands-07#entry-api-uo-equip) · [English](EN-UO-Commands-05#entry-api-uo-equip) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equip) · [Français](FR-UO-Commands-06#entry-api-uo-equip) · [Italiano](IT-UO-Commands-06#entry-api-uo-equip) · [Español](ES-UO-Commands-06#entry-api-uo-equip) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equip) · [日本語](JA-UO-Commands-06#entry-api-uo-equip) · [한국어](KO-UO-Commands-06#entry-api-uo-equip)

<a name="entry-api-uo-equip-uoequip"></a>
## UO.Equip

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-equip-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Equip(object? layer, object? id);
```

Rüstet die angegebene Ebene deines Charakters mit dem ausgewählten Gegenstand aus.

<a name="entry-api-uo-equip-parameter"></a>
### Parameter

- `layer` – Layer-Nummer, zum Beispiel 1 – rechts, 2 – links. Equip und Unequip akzeptieren auch einen Ebenennamen, wie zum Beispiel „Rhand“. WearItem verwendet eine Zahlenebene. Die Schicht muss zur tragbaren Schicht des Artikels passen; es ist nicht graphic und nicht ID.
- `id` – ID des spezifischen geladenen Dings: Ganzzahl, Hex-String, „lasttarget“ oder Name AddObject. Das ist nicht type. Beispiel: 0x0F5E sucht zuerst nach dem Schwert von graphic und erhält es von ID.

<a name="entry-api-uo-equip-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – lokaler Vorgang akzeptiert, 0 (Bedingung nicht erfüllt) – Ablehnung. Dies ist keine Serverbestätigung, kein ID und keine Menge. Der Server kann später ausfallen. Überprüfen Sie nach der Beantwortung die tatsächliche Ausrüstung.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-equip-verhalten"></a>
### Verhalten

- Benötigt geladene Elemente und freies Ziehen mit der Hand. Beim Entfernen ist der eigentliche Rucksack self erforderlich; der Ersatzrucksack GrabBag wird nicht verwendet. Unbekannte, zerstörte und ungeeignete Artikel werden zurückgewiesen. Gegenstände anderer Personen können nicht über UnequipItems entfernt werden. Ein Set ist keine atomare Transaktion.
- EquipItems/UnequipItems gilt DressSpeed nach der akzeptierten Operation vor dem nächsten Element; Disarm/Undress - nach jeder belegten Ebene. Die Auszahlung respektiert zusätzlich DropDelay, wenn der Übertrag akzeptiert wird. Die gleichen Einstellungen anderer Laufzeiten ändern sich nicht; Die Beschleunigung setzt Servereinschränkungen nicht außer Kraft.
- Ein falsches Aufrufformular, ein unbekannter Layername oder ein Wert, der nicht in eine Zahl konvertierbar ist, können zu einem Skriptfehler anstelle von 0 führen. Der Geräte-Snapshot enthält nur bereits geladene Daten. Im Assistenten ist ChangeAndConfirm Layer=1 die rechte Hand: Übergeben Sie zum anderen die eigentliche Ebene.
- [UO.EquipItems](DE-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](DE-UO-Commands-25#entry-api-uo-unequipitems) · [UO.DressSpeed](DE-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](DE-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](DE-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-equip-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-equip-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

```csharp
int item = UO.LastTarget();
if (item != 0)
    UO.Print("Accepted flag: " + UO.Equip(1, item));
```

<a name="entry-api-uo-equip-1-equip--ein-ausgewähltes-element-oder-eine-ausgewählte-ebene--direktes-skript"></a>
#### 1. Equip – Ein ausgewähltes Element oder eine ausgewählte Ebene – direktes Skript

**Parameter und Ablauf:**

- Wählen Sie zunächst den entsprechenden Gegenstand im Spiel aus: lasttarget – es ist ID. Im Beispiel Equip/WearItem erfordert die Ebene 1 eine Nebenhandwaffe. Unequip(1) entfernt die rechte Hand; Disarm/Undress arbeiten mit ihren eigenen festen Ebenen. Es gibt keine automatischen Wiederholungen nach einer Ablehnung.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.Equip(1, item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equip-2-equip--zwei-elemente-und-gespeichert-id--skriptfunktion"></a>
#### 2. Equip – Zwei Elemente und gespeichert ID – Skriptfunktion

**Parameter und Ablauf:**

- Zum Ausrüsten ist 0x0F5E ein Beispiel für ein Schwert, 0x1B76 ein Beispiel für einen Schild. FindType sucht sie unter den geladenen Gegenständen des Rucksacks, ASC wandelt das zurückgegebene Hex-ID um. Zum Entfernen werden die eigenen aktuellen Layer gelesen. Wenn das erforderliche Element nicht verfügbar ist, wird das Skript beendet. Das Array speichert zwei ID; Jeder Artikel wird vollständig übertragen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    var firstOk = UO.Equip(1, first);
    var secondOk = UO.Equip(2, second);
    return firstOk != 0 && secondOk != 0;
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

<a name="entry-api-uo-equip-3-equip--volle-funktion-mit-begrenzter-wartezeit--skriptklasse"></a>
#### 3. Equip – Volle Funktion mit begrenzter Wartezeit – Skriptklasse

**Parameter und Ablauf:**

- ChangeAndConfirm führt den Befehl einmal aus. Anschließend wird der Ist-Zustand bis zu 20 Mal mit einer Pause von 100 ms überprüft. 1 – die Prüfung hat den erwarteten Zustand festgestellt, 0 – Fehler oder abgelaufene Wartezeit. Dies ist das Ergebnis unseres Helfers, kein neuer integrierter Befehl. Auch der Aufruf des Vorgangs selbst kann einige Zeit in Anspruch nehmen.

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
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.Equip(layer, item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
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
<a name="entry-api-uo-equip-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipanyany"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(Any,Any)`

**Parameter:** `layer` (Any/String), `id` (Any/Integer/String)

**Ergebnis:** `int` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-D#helper-de65dd14de7e6575).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](DE-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](DE-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(Arg(0), Arg(1))`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "equip":

                    return new InjectionValue(arguments[0].Kind == InjectionValueKind.String ? Equip(Text(0), Arg(1)) : bridge.Equip(Arg(0), Arg(1)));
```

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipstringinteger"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,Integer)`

**Parameter:** `layer` (Any/String), `id` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](DE-Runtime-Helpers-9#helper-9d5e9b97e85974f0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](DE-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(ConvertLayer(layer), id)`.
- [`InjectionScript.Runtime.InjectionApiUO.ConvertLayer`](DE-Runtime-Helpers-6#helper-690790caec713dac): `ConvertLayer(layer)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, int id) => bridge.Equip(ConvertLayer(layer), id);
```

<a name="entry-api-uo-equip-uoequiplayer-id--uoequipstringstring"></a>
#### `UO.Equip(layer, id)` — `UO.Equip(String,String)`

**Parameter:** `layer` (Any/String), `id` (Any/Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](DE-Runtime-Helpers-F#helper-fc00d50d9cab870e).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](DE-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer, GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Equip(string layer, string id) => Equip(layer, GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipdressset"></a>

[Українська](UO-Commands-07#entry-api-uo-equipdressset) · [Русский](RU-UO-Commands-07#entry-api-uo-equipdressset) · [English](EN-UO-Commands-05#entry-api-uo-equipdressset) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipdressset) · [Français](FR-UO-Commands-06#entry-api-uo-equipdressset) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipdressset) · [Español](ES-UO-Commands-06#entry-api-uo-equipdressset) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipdressset) · [日本語](JA-UO-Commands-06#entry-api-uo-equipdressset) · [한국어](KO-UO-Commands-06#entry-api-uo-equipdressset)

<a name="entry-api-uo-equipdressset-uoequipdressset"></a>
## UO.EquipDressSet

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-equipdressset-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.EquipDressSet();
```

Alternativer Name DressSavedSet: Stellt dasselbe unbenannte Kleidungsstück wieder her.

<a name="entry-api-uo-equipdressset-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-equipdressset-rückgabewert"></a>
### Rückgabewert

Tatsächlich ist das numerische Flag int: 1 (Bedingung erfüllt) – alle erforderlichen Anforderungen werden lokal akzeptiert oder die erforderlichen Schichten wurden bereits abgeglichen; 0 (Bedingung nicht erfüllt) – kein Wählen, keine Verbindung oder mindestens eine Anfrage wurde abgelehnt. Anmeldung object? ermöglicht dies int. Dabei handelt es sich nicht um ID, die Anzahl der getragenen Gegenstände oder eine Serverbestätigung.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-equipdressset-verhalten"></a>
### Verhalten

- Kleidung: Schichten 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Waffen: nur 1 und 2. Haare, Bart, Rucksack, Tier und Bank sind in diesen Sets nicht enthalten.
- Bestimmte serial bereits geladene Dinge werden in eigenen Ebenen aufgezeichnet. Durch erneutes Speichern desselben Namens wird der Eintrag ersetzt. Auch leere Schichten machen Sinn: Bei der Wiederherstellung wird die entsprechende belegte Schicht in einen eigenen Rucksack freigegeben. Daher entfernt ein gespeicherter, vollständig leerer Satz Dinge aus seinen Ebenen.
- Der Satz wird im Laufzeitzustand gespeichert. Der Aufruf selbst erstellt keine Datei und garantiert nicht, dass der Satz in ein anderes Profil oder eine neue Laufzeit übertragen wird. Speichern Sie zunächst das gewünschte Set im gebrauchten Zustand. Das Laden/Speichern des allgemeinen Zustands des Clients ist ein separater Mechanismus.
- Eine exakte Übereinstimmung zwischen dem aktuellen und dem gespeicherten ID wird übersprungen, ohne erneut verwendet/erhöht zu werden. Ein fehlender Artikel wird nicht durch einen ähnlichen type ersetzt. Das Scheitern einer Operation macht erfolgreiche Operationen nicht zunichte und beeinträchtigt nicht die Versuche anderer; Es gibt kein automatisches Rollback. Benötige Verbindung und geladenes Zeug. Im abgenommenen Zustand kommt ein echter Rucksack zum Einsatz.
- UO.Set("equipfordress", 0) wählt die Aufforderung zur Verwendung des Artikels aus (Anfangsmodus); Wert ungleich Null – Aufnehmen/Ausrüsten. In beiden Modi wird die gewünschte tragbare Schicht überprüft. Ein bereits getragener Artikel kann nicht durch wiederholtes Tragen ausgetauscht werden. DressSpeed ist nach der angenommenen Anfrage gültig, beim Widerruf gilt zusätzlich DropDelay.
- Dress und Arm geben null zurück, auch bei einem Fehler. Die Meldung, dass Anfragen angenommen wurden, bedeutet keine Bestätigung durch den Server. Für eine vom Anziehen abhängige Fortsetzung überprüfen Sie die tatsächlichen Schichten mit begrenzter Erwartung.
- [UO.SetDress](DE-UO-Commands-22#entry-api-uo-setdress) · [UO.Dress](DE-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](DE-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](DE-UO-Commands-22#entry-api-uo-setarm) · [UO.Arm](DE-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](DE-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-equipdressset-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-equipdressset-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.EquipDressSet();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-equipdressset-1-direkte-nutzung--direktes-skript"></a>
#### 1. Direkte Nutzung – direktes Skript

**Parameter und Ablauf:**

- Der erforderliche Satz muss zuvor im gleichen Laufzeitzustand gespeichert werden. Rufen Sie SetDress/SetArm nicht unmittelbar vor jeder Wiederherstellung auf: Dadurch wird das Ziel mit den aktuellen Elementen überschrieben.

```csharp
return UO.EquipDressSet();
```

<a name="entry-api-uo-equipdressset-2-namen-und-abfragemodus--skriptfunktion"></a>
#### 2. Namen und Abfragemodus – Skriptfunktion

**Parameter und Ablauf:**

- Eine Ausrüstungsadresse ungleich Null wählt Abholung/Ausrüstung aus; 350 – Millisekunden DressSpeed. Diese Einstellungen bleiben auch nach dem Beispiel zur Laufzeit erhalten. Über das Aus- und Anziehen entscheidet der Server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    return UO.EquipDressSet();
    return null;
}
```

<a name="entry-api-uo-equipdressset-3-vollständiges-hilfsskript--skriptklasse"></a>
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

        if (!(Truth(UO.EquipDressSet())))
        {
            return 0;
        }

        return AwaitSlot(3, expected);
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
<a name="entry-api-uo-equipdressset-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-equipdressset-uoequipdressset--uoequipdressset"></a>
#### `UO.EquipDressSet()` — `UO.EquipDressSet()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-2#helper-2cda8d429a6a3bed).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](DE-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress.")`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "dresssavedset":

                case "equipdressset": return new InjectionValue(Equip("__stealth_saved_set__", dressSets, dressLayers, "Clothing set requests processed.", "No clothing set with setdress."));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipitems"></a>

[Українська](UO-Commands-07#entry-api-uo-equipitems) · [Русский](RU-UO-Commands-07#entry-api-uo-equipitems) · [English](EN-UO-Commands-05#entry-api-uo-equipitems) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipitems) · [Français](FR-UO-Commands-06#entry-api-uo-equipitems) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipitems) · [Español](ES-UO-Commands-06#entry-api-uo-equipitems) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipitems) · [日本語](JA-UO-Commands-06#entry-api-uo-equipitems) · [한국어](KO-UO-Commands-06#entry-api-uo-equipitems)

<a name="entry-api-uo-equipitems-uoequipitems"></a>
## UO.EquipItems

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-equipitems-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.EquipItems(object? items);
```

Rüste einen Gegenstand oder eine Reihe von Gegenständen aus. Die Schicht jedes Artikels wird durch seine tragbaren Daten bestimmt, sodass der Artikel aus einem Rucksack heraus angelegt werden kann.

<a name="entry-api-uo-equipitems-parameter"></a>
### Parameter

- `items` – Erforderlich ID oder Array ID von Elementen. Array-Elemente sind Zahlen oder numerische Hex-Strings. Das einzelne Argument akzeptiert auch „lasttarget“/Name AddObject. Verwenden Sie für ein Array die Variablendeklaration items[1] für zwei Elemente an den Indizes 0 und 1. Es werden Dinge übertragen, keine Schichtnummern und nicht type.

<a name="entry-api-uo-equipitems-rückgabewert"></a>
### Rückgabewert

Numerisches Flag int: 1 (Bedingung erfüllt) – lokaler Vorgang akzeptiert, 0 (Bedingung nicht erfüllt) – Ablehnung. Dies ist keine Serverbestätigung, kein ID und keine Menge. Der Server kann später ausfallen. Überprüfen Sie nach der Beantwortung die tatsächliche Ausrüstung.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-equipitems-verhalten"></a>
### Verhalten

- Benötigt geladene Elemente und freies Ziehen mit der Hand. Beim Entfernen ist der eigentliche Rucksack self erforderlich; der Ersatzrucksack GrabBag wird nicht verwendet. Unbekannte, zerstörte und ungeeignete Artikel werden zurückgewiesen. Gegenstände anderer Personen können nicht über UnequipItems entfernt werden. Ein Set ist keine atomare Transaktion.
- EquipItems/UnequipItems gilt DressSpeed nach der akzeptierten Operation vor dem nächsten Element; Disarm/Undress - nach jeder belegten Ebene. Die Auszahlung respektiert zusätzlich DropDelay, wenn der Übertrag akzeptiert wird. Die gleichen Einstellungen anderer Laufzeiten ändern sich nicht; Die Beschleunigung setzt Servereinschränkungen nicht außer Kraft.
- Ein falsches Aufrufformular, ein unbekannter Layername oder ein Wert, der nicht in eine Zahl konvertierbar ist, können zu einem Skriptfehler anstelle von 0 führen. Der Geräte-Snapshot enthält nur bereits geladene Daten. Im Assistenten ist ChangeAndConfirm Layer=1 die rechte Hand: Übergeben Sie zum anderen die eigentliche Ebene.
- Für ein Array bedeutet 1, dass alle aufgelisteten Operationen akzeptiert werden; im Falle einer Ablehnung wird 0 zurückgegeben. Die restlichen Elemente werden weiterhin verarbeitet, es erfolgt kein Rollback. Ein leeres Array erzeugt 1 ohne Aktion. Disarm/Undress geben 1 auch dann, wenn die erforderlichen Ebenen bereits leer sind; Teilausfall ergibt 0.
- [UO.EquipItems](DE-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](DE-UO-Commands-25#entry-api-uo-unequipitems) · [UO.DressSpeed](DE-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](DE-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](DE-UO-Commands-20#entry-api-uo-objatlayerex)

<a name="entry-api-uo-equipitems-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-equipitems-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.EquipItems(UO.LastTarget());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-equipitems-1-equipitems--ein-ausgewähltes-element-oder-eine-ausgewählte-ebene--direktes-skript"></a>
#### 1. EquipItems – Ein ausgewähltes Element oder eine ausgewählte Ebene – direktes Skript

**Parameter und Ablauf:**

- Wählen Sie zunächst den entsprechenden Gegenstand im Spiel aus: lasttarget – es ist ID. Im Beispiel Equip/WearItem erfordert die Ebene 1 eine Nebenhandwaffe. Unequip(1) entfernt die rechte Hand; Disarm/Undress arbeiten mit ihren eigenen festen Ebenen. Es gibt keine automatischen Wiederholungen nach einer Ablehnung.

```csharp
var item = Asc(UO.GetSerial("lasttarget"), 0);
if (Truth(item == 0))
{
    return 0;
}
return UO.EquipItems(item);

int Asc(object? value, int fallback = 0) { string text = Convert.ToString(value) ?? ""; if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase)) return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback; return int.TryParse(text, out int number) ? number : fallback; }
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipitems-2-equipitems--zwei-elemente-und-gespeichert-id--skriptfunktion"></a>
#### 2. EquipItems – Zwei Elemente und gespeichert ID – Skriptfunktion

**Parameter und Ablauf:**

- Zum Ausrüsten ist 0x0F5E ein Beispiel für ein Schwert, 0x1B76 ein Beispiel für einen Schild. FindType sucht sie unter den geladenen Gegenständen des Rucksacks, ASC wandelt das zurückgegebene Hex-ID um. Zum Entfernen werden die eigenen aktuellen Layer gelesen. Wenn das erforderliche Element nicht verfügbar ist, wird das Skript beendet. Das Array speichert zwei ID; Jeder Artikel wird vollständig übertragen.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = Asc(UO.FindType(0x0F5E, -1, "backpack"), 0);
    var second = Asc(UO.FindType(0x1B76, -1, "backpack"), 0);
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    dynamic[] items = new dynamic[checked((int)(1) + 1)];
    items[0] = first;
    items[1] = second;
    return UO.EquipItems(items);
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

<a name="entry-api-uo-equipitems-3-equipitems--volle-funktion-mit-begrenzter-wartezeit--skriptklasse"></a>
#### 3. EquipItems – Volle Funktion mit begrenzter Wartezeit – Skriptklasse

**Parameter und Ablauf:**

- ChangeAndConfirm führt den Befehl einmal aus. Anschließend wird der Ist-Zustand bis zu 20 Mal mit einer Pause von 100 ms überprüft. 1 – die Prüfung hat den erwarteten Zustand festgestellt, 0 – Fehler oder abgelaufene Wartezeit. Dies ist das Ergebnis unseres Helfers, kein neuer integrierter Befehl. Auch der Aufruf des Vorgangs selbst kann einige Zeit in Anspruch nehmen.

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
        var item = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(item == 0))
        {
            return 0;
        }

        return ChangeAndConfirm(1, item);
        return null;
    }

    dynamic ChangeAndConfirm(dynamic layer, dynamic item)
    {
        if (Truth(item == 0))
        {
            return 0;
        }

        if (!(Truth(UO.EquipItems(item))))
        {
            return 0;
        }

        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == item))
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
<a name="entry-api-uo-equipitems-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-equipitems-uoequipitemsitems--uoequipitemsany"></a>
#### `UO.EquipItems(items)` — `UO.EquipItems(Any)`

**Parameter:** `items` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-6#helper-6abed0424b1dcdf9).
- [`InjectionScript.Runtime.InjectionApiUO.ChangeEquipmentItems`](DE-Runtime-Helpers-5#helper-5f5c00389279fed9): `ChangeEquipmentItems(ArrayArg(0), true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::ArrayArg`](DE-Runtime-Helpers-E#helper-e16b7932322fcc42): `ArrayArg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "equipitems":

                    return new InjectionValue(ChangeEquipmentItems(ArrayArg(0), true));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equiplastweapon"></a>

[Українська](UO-Commands-07#entry-api-uo-equiplastweapon) · [Русский](RU-UO-Commands-07#entry-api-uo-equiplastweapon) · [English](EN-UO-Commands-05#entry-api-uo-equiplastweapon) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equiplastweapon) · [Français](FR-UO-Commands-06#entry-api-uo-equiplastweapon) · [Italiano](IT-UO-Commands-06#entry-api-uo-equiplastweapon) · [Español](ES-UO-Commands-06#entry-api-uo-equiplastweapon) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equiplastweapon) · [日本語](JA-UO-Commands-06#entry-api-uo-equiplastweapon) · [한국어](KO-UO-Commands-06#entry-api-uo-equiplastweapon)

<a name="entry-api-uo-equiplastweapon-uoequiplastweapon"></a>
## UO.EquipLastWeapon

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-equiplastweapon-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.EquipLastWeapon();
```

Fordert die Neuausrüstung der zuletzt gespeicherten Gegenstände für die rechte und linke Hand an.

<a name="entry-api-uo-equiplastweapon-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-equiplastweapon-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-equiplastweapon-verhalten"></a>
### Verhalten

- Bridge speichert _lastRightHand und _lastLeftHand. Ein rechts ungleich Null serial wird Equip(OneHanded) übertragen, ein ungleich Null links - Equip(TwoHanded). Leere Einträge werden übersprungen. Dabei handelt es sich um zwei mögliche Anfragen, nicht um eine atomar bestätigte Wiederherstellung durch den Server.

<a name="entry-api-uo-equiplastweapon-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-equiplastweapon-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.EquipLastWeapon");
UO.EquipLastWeapon();
```

<a name="entry-api-uo-equiplastweapon-1-waffe-wiederherstellen--direktes-skript"></a>
#### 1. Waffe wiederherstellen – direktes Skript

**Parameter und Ablauf:**

- Es werden nur gespeicherte Bridge-serial-Zeiger verwendet.

```csharp
UO.EquipLastWeapon();
```

<a name="entry-api-uo-equiplastweapon-2-wenn-eine-verbindung-besteht---skriptfunktion"></a>
#### 2. Wenn eine Verbindung besteht - Skriptfunktion

**Parameter und Ablauf:**

- Verbindungstests werden durchgeführt, bevor Anfragen gesendet werden.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.EquipLastWeapon();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equiplastweapon-3-wiederherstellungsverfahren--skriptklasse"></a>
#### 3. Wiederherstellungsverfahren – Skriptklasse

**Parameter und Ablauf:**

- Ein vollständig deklarierter Helfer führt dazu, dass ein Satz Hände wiederhergestellt wird.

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
        RestoreWeapons();
        return null;
    }

    void RestoreWeapons()
    {
        UO.EquipLastWeapon();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equiplastweapon-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-equiplastweapon-uoequiplastweapon--uoequiplastweapon"></a>
#### `UO.EquipLastWeapon()` — `UO.EquipLastWeapon()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-D#helper-defb9d7b84fbdaf5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.EquipLastWeapon`](DE-Runtime-Helpers-2#helper-21164259d1e26d57): `bridge.EquipLastWeapon()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipt"></a>

[Українська](UO-Commands-07#entry-api-uo-equipt) · [Русский](RU-UO-Commands-07#entry-api-uo-equipt) · [English](EN-UO-Commands-05#entry-api-uo-equipt) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipt) · [Français](FR-UO-Commands-06#entry-api-uo-equipt) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipt) · [Español](ES-UO-Commands-06#entry-api-uo-equipt) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipt) · [日本語](JA-UO-Commands-06#entry-api-uo-equipt) · [한국어](KO-UO-Commands-06#entry-api-uo-equipt)

<a name="entry-api-uo-equipt-uoequipt"></a>
## UO.EquipT

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-equipt-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.EquipT(object? layer, object? @type);
int UO.Equipt(object? layer, object? @type);
```

<a name="entry-api-uo-equipt-parameter"></a>
### Parameter

- `layer` – Ausrüstungsschicht. Die Zeile „Rhand“ ist die rechte Hand (1), „Lhand“ ist die linke Hand (2); eine numerische Zahl ist ebenfalls akzeptabel. Alle erkannten Namen werden in der Layertabelle aufgelistet. Die Zeichenfolge „1“ ersetzt nicht die Zahl 1: Ein unbekannter Zeichenfolgenname verursacht einen Fehler. Wählen Sie die tatsächliche Ebene des Dings selbst aus: Der Befehl ändert seinen gültigen Steckplatz nicht.
- `type` – Ein graphic-Gegenstand, zum Beispiel 0x0F51 – ein Dolch. Es ist nicht serial einer bestimmten Sache und nicht graphic eines Körpers mobile. Eine Zahl oder eine numerische Hexadezimalzeichenfolge. Farbe ist nicht angegeben: Es wird nach jedem hue gesucht; Die Suche umfasst rekursiv die geladenen Unterbehälter des Rucksacks. -1/0xFFFF, da Wildcard-Suchen hier für die Waffenauswahl praktisch nutzlos sind: Das erste, was möglicherweise nicht mit der Ebene übereinstimmt, wird genommen.

<a name="entry-api-uo-equipt-rückgabewert"></a>
### Rückgabewert

void: Dieses C#-Formular gibt keinen Wert zurück. Weisen Sie den Aufruf keiner Variablen zu und verwenden Sie ihn nicht in if. Um die Annahme einer Anfrage mit zwei ganzzahligen Argumenten zu testen, verwenden Sie UO.Equipt. Überprüfen Sie in beiden Fällen die tatsächliche Ausstattung, nachdem der Server über ObjAtLayer und GetType antwortet.

<a name="entry-api-uo-equipt-verhalten"></a>
### Verhalten

- Beide Argumente sind erforderlich. Zuerst sucht FindType nach einem Gegenstand im Rucksack, dann prüft Equip dessen Eignung. Die Suche aktualisiert die Gesamtergebnisse FindItem/FindCount/GetFoundItems. Bei mehreren Treffern wird das erste für die Suche geeignete Element ausgewählt; Es gibt keine separate Auswahl für Qualität, hue oder Namen.
- Der Kunde überprüft die tragbare Flagge, die tatsächliche Schicht des Artikels (1..29) und die Fähigkeit, ihn anzuheben. Der Artikel muss geladen sein. Darüber hinaus entscheidet der Server, ob es getragen werden darf; Eine akzeptierte lokale Anfrage ist kein Erfolg.
- Wenn ein Artikel fehlt, zeigt das void-Formular die Meldung „Kein Artikel gefunden“ an; Die numerische Form gibt 0 zurück. Wenn Sie einen bestimmten Artikel nach Farbe/serial auswählen müssen, verwenden Sie separate FindType und Equip. [UO.Equip](DE-UO-Commands-06#entry-api-uo-equip) nimmt ID des gefundenen Gegenstands.
- Während Sie auf eine Antwort warten, starten Sie nicht gleichzeitig eine weitere Artikelübertragung. Überprüfen Sie die Ebenenänderungen, anstatt die Aktion endlos zu wiederholen.

<a name="entry-api-uo-equipt-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-equipt-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.EquipT");
UO.EquipT("Rhand", 0x0F51);
```

<a name="entry-api-uo-equipt-1-dolch-nach-string-layer-namen-ausrüsten--direktes-skript"></a>
#### 1. Dolch nach String-Layer-Namen ausrüsten – direktes Skript

**Parameter und Ablauf:**

- Die Rhand-Linie wählt die rechte Ebene aus. Der Dolch muss in einem beladenen Rucksack erreichbar sein. Jede Farbe; die Anzahl der Argumente beträgt immer zwei.

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipt-2-fehler-im-nummernformular-behandeln--skriptfunktion"></a>
#### 2. Fehler im Nummernformular behandeln – Skriptfunktion

**Parameter und Ablauf:**

- 1 – Schicht, 0x0F51 – type. Die Zeichenfolge C# aus EquipT gibt void zurück; Die Annahme einer Anfrage kann nicht anhand des Ergebnisses überprüft werden. 300 ms – zum Beispiel kurze Wartezeit; Das Fehlen einer Sache danach ist kein Beweis für einen endgültigen Serverausfall.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EquipT("Rhand", 0x0F51);
    await Delay(300);
    var worn = UO.ObjAtLayer(1);
    if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
    {
        UO.AddObject("equipped_dagger", worn);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-equipt-3-volle-funktion-anlegen-und-auf-die-gewünschte-type---szenarioklasse-warten"></a>
#### 3. Volle Funktion: Anlegen und auf die gewünschte type - Szenarioklasse warten

**Parameter und Ablauf:**

- timeoutMs=2000 gibt die maximale Wartezeit in Millisekunden an. Die Überprüfung alle 50 ms sendet keine Neuausrüstung. Das true dieser benutzerdefinierten Funktion bedeutet, dass der Client bereits das gewünschte type auf der Ebene sieht; Dies ist eine stärkere Prüfung als die zurückgegebene Equipt-Anfrageannahme.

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
        if (Truth(UO.Connected()) && !(Truth(await EnsureDagger(2000))))
        {
            UO.Print("Dagger was not confirmed within the timeout");
        }

        return null;
    }

    async Task<dynamic> EnsureDagger(dynamic timeoutMs)
    {
        var worn = UO.ObjAtLayer(1);
        if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
        {
            return true;
        }

        UO.EquipT("Rhand", 0x0F51);
        var started = Now();
        while (Truth(Now() - started < timeoutMs))
        {
            await Delay(50);
            worn = UO.ObjAtLayer(1);
            if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
            {
                return true;
            }
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipt-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-equipt-uoequiptlayer-type--uoequiptanyany"></a>
#### `UO.EquipT(layer, type)` — `UO.EquipT(Any,Any)`

**Parameter:** `layer` (Any), `type` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.EquipT`](DE-Runtime-Helpers-1#helper-13b8a975b4fcde7d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](DE-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](DE-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](DE-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("No item found.")`.
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](DE-Runtime-Helpers-9#helper-9d5e9b97e85974f0): `Equip(layer.String, obj)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](DE-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(NumberConversions.ToInt(layer), obj)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](DE-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(layer)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](DE-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void EquipT(InjectionValue layer, InjectionValue type)

        {

            var obj = bridge.FindType(ResolveType(type), -1, bridge.Backpack, -1, true);

            if (obj == 0)

            {

                SystemMessage("No item found.");

                return;

            }



            if (layer.Kind == InjectionValueKind.String)

                Equip(layer.String, obj);

            else

                bridge.Equip(NumberConversions.ToInt(layer), obj);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-equipt-integer"></a>

[Українська](UO-Commands-07#entry-api-uo-equipt-integer) · [Русский](RU-UO-Commands-07#entry-api-uo-equipt-integer) · [English](EN-UO-Commands-05#entry-api-uo-equipt-integer) · [Deutsch](DE-UO-Commands-06#entry-api-uo-equipt-integer) · [Français](FR-UO-Commands-06#entry-api-uo-equipt-integer) · [Italiano](IT-UO-Commands-06#entry-api-uo-equipt-integer) · [Español](ES-UO-Commands-06#entry-api-uo-equipt-integer) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-equipt-integer) · [日本語](JA-UO-Commands-06#entry-api-uo-equipt-integer) · [한국어](KO-UO-Commands-06#entry-api-uo-equipt-integer)

<a name="entry-api-uo-equipt-integer-uoequipt"></a>
## UO.Equipt

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-equipt-integer-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Equipt(object? layer, object? @type);
```

<a name="entry-api-uo-equipt-integer-parameter"></a>
### Parameter

- `layer` / Schicht – Ganzzahl der Ausrüstungsschicht. Rechte Hand – 1, linke Hand – 2. Wählen Sie einen echten Gegenstandsplatz.
- `type` / type – ein ganzes graphic eines Gegenstands, zum Beispiel 0x0F51 für einen Dolch. Das ist nicht serial. Sucht nach hue im geladenen Inhalt des Rucksacks und in verschachtelten Containern.

<a name="entry-api-uo-equipt-integer-rückgabewert"></a>
### Rückgabewert

Dieses C#-Formular gibt int zurück: 1, wenn der Kunde die Outfit-Anfrage akzeptiert hat, andernfalls 0. Übergeben Sie zwei ganze Zahlen (Schichtnummer und graphic); String-Werte wählen einen anderen Laufzeitvertrag aus und sind für diese Form nicht geeignet. Der Anruf wartet nicht auf die Bestätigung des Servers. Verwenden Sie für einen String-Layer-Namen [UO.EquipT](DE-UO-Commands-06#entry-api-uo-equipt), was void zurückgibt.

<a name="entry-api-uo-equipt-integer-verhalten"></a>
### Verhalten

- Beide Argumente sind erforderlich. Zuerst sucht FindType nach einem Gegenstand im Rucksack, dann prüft Equip dessen Eignung. Die Suche aktualisiert die Gesamtergebnisse FindItem/FindCount/GetFoundItems. Bei mehreren Treffern wird das erste für die Suche geeignete Element ausgewählt; Es gibt keine separate Auswahl für Qualität, hue oder Namen.
- Der Kunde überprüft die tragbare Flagge, die tatsächliche Schicht des Artikels (1..29) und die Fähigkeit, ihn anzuheben. Der Artikel muss geladen sein. Darüber hinaus entscheidet der Server, ob es getragen werden darf; Eine akzeptierte lokale Anfrage ist kein Erfolg.
- Wenn ein Artikel fehlt, zeigt das null-Formular die Meldung „Kein Artikel gefunden“ an; Die numerische Form gibt 0 zurück. Wenn Sie einen bestimmten Artikel nach Farbe/serial auswählen müssen, verwenden Sie separate FindType und Equip. [UO.Equip](DE-UO-Commands-06#entry-api-uo-equip) nimmt ID des gefundenen Gegenstands.
- Während Sie auf eine Antwort warten, starten Sie nicht gleichzeitig eine weitere Artikelübertragung. Überprüfen Sie die Ebenenänderungen, anstatt die Aktion endlos zu wiederholen.

<a name="entry-api-uo-equipt-integer-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-equipt-integer-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Equipt(1, 0x0F51);
UO.Print("Equipt: " + Convert.ToString(result));
```

<a name="entry-api-uo-equipt-integer-1-fordern-sie-dolchausrüstung-per-graphic-an--direktes-skript"></a>
#### 1. Fordern Sie Dolchausrüstung per graphic an – direktes Skript

**Parameter und Ablauf:**

- Beide Argumente sind ganze Zahlen: Schicht 1 und graphic des Dolches. Der Wert 1 bestätigt, dass die Anfrage vom Client und nicht vom Server angenommen wurde.

```csharp
int accepted = UO.Equipt(1, 0x0F51);
UO.Print(accepted != 0 ? "Equip request accepted locally" : "Equip request not accepted");
```

<a name="entry-api-uo-equipt-integer-2-slot-nach-anfrage-prüfen--script-funktion"></a>
#### 2. Slot nach Anfrage prüfen – Script-Funktion

**Parameter und Ablauf:**

- Warten ist kein Ersatz für die Überprüfung: Es wird das tatsächliche Ding auf der Ebene gelesen. Das Skript wiederholt die Übertragung nicht endlos.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int accepted = UO.Equipt(1, 0x0F51);
    if (accepted == 0)
        return false;
    await WaitAsync(300);
    int worn = UO.ObjAtLayer(1);
    return worn != 0 && UO.GetType(worn) == 0x0F51;
    return null;
}
```

<a name="entry-api-uo-equipt-integer-3-nur-tragen-wenn-der-benötigte-artikel-nicht-verfügbar-ist--szenarioklasse"></a>
#### 3. Nur tragen, wenn der benötigte Artikel nicht verfügbar ist – Szenarioklasse

**Parameter und Ablauf:**

- Zunächst wird die aktuelle Ausrüstung überprüft; Nach einer Anfrage ist die Verifizierung auf zwanzig Versuche begrenzt.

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
        return await EnsureDagger();
        return null;
    }

    async Task<bool> EnsureDagger()
    {
        int current = UO.ObjAtLayer(1);
        if (current != 0 && UO.GetType(current) == 0x0F51)
            return true;
        if (UO.Equipt(1, 0x0F51) == 0)
            return false;
        for (int attempt = 0; attempt < 20; attempt++)
        {
            await WaitAsync(100);
            current = UO.ObjAtLayer(1);
            if (current != 0 && UO.GetType(current) == 0x0F51)
                return true;
        }

        return false;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-equipt-integer-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-equipt-integer-uoequiptlayer-type--uoequiptintegerinteger"></a>
#### `UO.Equipt(layer, type)` — `UO.Equipt(Integer,Integer)`

**Parameter:** `layer` (Integer), `type` (Integer)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Equipt`](DE-Runtime-Helpers-1#helper-1f0eda73e8f5ca13).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](DE-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(type, -1, bridge.Backpack, -1, true)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Equip`](DE-Runtime-Helpers-8#helper-8fc98d218995ad68): `bridge.Equip(layer, item)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Backpack`](DE-Runtime-Helpers-8#helper-81fd871a61dae74c): `bridge.Backpack`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Equipt(int layer, int type)

        {

            int item = bridge.FindType(type, -1, bridge.Backpack, -1, true);

            return item == 0 ? 0 : bridge.Equip(layer, item);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-exec"></a>

[Українська](UO-Commands-07#entry-api-uo-exec) · [Русский](RU-UO-Commands-07#entry-api-uo-exec) · [English](EN-UO-Commands-06#entry-api-uo-exec) · [Deutsch](DE-UO-Commands-06#entry-api-uo-exec) · [Français](FR-UO-Commands-06#entry-api-uo-exec) · [Italiano](IT-UO-Commands-06#entry-api-uo-exec) · [Español](ES-UO-Commands-06#entry-api-uo-exec) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-exec) · [日本語](JA-UO-Commands-06#entry-api-uo-exec) · [한국어](KO-UO-Commands-06#entry-api-uo-exec)

<a name="entry-api-uo-exec-uoexec"></a>
## UO.Exec

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-exec-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.Exec(object? parameters);
```

Führt einen Textspielbefehl aus oder führt einen registrierten C#-Delegaten oder eine geladene C#-Datei aus.

<a name="entry-api-uo-exec-parameter"></a>
### Parameter

- `parameters` – Befehlszeichenfolge: zum Beispiel „useskill Hiding“, „exec Worker 42“ oder „exec Child.csx::Main ‚North Gate‘ 42“. Ein Ausdruck C# wie 2+3 innerhalb einer Zeichenfolge wird nicht automatisch ausgewertet.

<a name="entry-api-uo-exec-rückgabewert"></a>
### Rückgabewert

void: kein Ergebnis. Die Rückgabe der Kontrolle bedeutet nicht das Ende des Starts oder die Bestätigung der Spielaktion durch den Server.

<a name="entry-api-uo-exec-verhalten"></a>
### Verhalten

`UO.FunRunning(name) == 0` kann auch unmittelbar nach einer Abbruchanforderung auftreten. Das bedeutet nicht, dass der vorherige Callback seinen `finally`-Block beendet hat. Ein weiterer `CallSub` oder `Exec` für denselben lokalen Namen wird übersprungen, bis der vorherige Worker tatsächlich beendet ist.

- Zuerst wird die lokale Registry RegisterRoutine überprüft. „Name args“, „exec Name args“ und „_exec Name args“ werden unterstützt. Der Delegat erhält string[]: Das Argument 42 bleibt die Zeichenfolge „42“ und „00123“ behält führende Nullen. Einfache oder doppelte Anführungszeichen verketten ein Argument mit Leerzeichen. '' gibt eine leere Zeichenfolge an. Ein nicht geschlossenes Angebot führt zu einem Fehler. In dieser Route wird der Backslash wörtlich beibehalten; Verwenden Sie die C#-Escape-Syntax nicht innerhalb vorab geschriebener Befehlstexte.
- Der lokale Delegat wird asynchron ausgeführt. Um zu warten, bis der Vorgang abgeschlossen ist, verwenden Sie FunRunning und WaitAsync. Durch einen Neustart des aktiven Namens wird keine Kopie erstellt und die Pause wird nicht entfernt. Der Hilfsfehler wird am Prüfpunkt an das Hauptskript übergeben.
- Explizit geladene Dateieinträge werden vom aktuellen Manager mit seinem eigenen Args und seiner eigenen Lebensdauer gestartet. Das bloße Akzeptieren der Startanfrage bedeutet nicht, dass die Datei nicht mehr funktioniert.
- Regelmäßige Spielbefehle werden an den nativen Dispatcher weitergeleitet. Dort sind die Parameterverträge des entsprechenden UO-Befehls hinterlegt; Print/Msg/Say/ConsolePrint/TextPrint fassen den Rest der Zeile in Text zusammen. Für präzise C#-Typen und -Ausdrücke verwenden Sie einen direkten Aufruf wie UO.UseSkill("Hiding"). Ein unbekannter Befehl, ungültige Argumente oder Anführungszeichen können dazu führen, dass eine Ausnahme durch try/catch abgefangen wird.
- Konsolen-Aliase: sayu → Say, closeuo → CloseHandle, CountOnGround → CountGround, clearignorelist → IgnoreReset, canceltarget → CancelTarget, cancelmove → MoveOff.

<a name="entry-api-uo-exec-hochgeladene-c-dateien"></a>
### Hochgeladene C#-Dateien

Zusätzlich zu lokalen Delegaten unterstützt der aktuelle Manager explizit geladene C#-Einträge mit einem Schlüssel wie Child.csx::Main. SubExists und FunRunning akzeptieren einen solchen Schlüssel; CallSub führt die Datei ohne Args aus und Exec("exec Child.csx::Main 'north gate' 42") übergibt Args. Der Schlüssel mit Leerzeichen ist in Anführungszeichen innerhalb von Exec eingeschlossen. Ein eindeutiger Kurzname ist akzeptabel, ein mehrdeutiger Name wählt keine zufällige Datei aus. Die örtliche Anmeldung hat Vorrang. Ein Dateistart erhält seinen eigenen Kontext und seine eigene Lebensdauer in der aktuellen Welt/im aktuellen Manager; Lokale Delegierte gehören zu der Ausführung, die sie registriert hat.

<a name="entry-api-uo-exec-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-exec-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

```csharp
RegisterRoutine("Hello", () => UO.Print("Hello from a routine"));
UO.Exec("exec Hello");
while (UO.FunRunning("Hello") != 0) await WaitAsync(25);
```

<a name="entry-api-uo-exec-1-ausgewählte-fähigkeit-verwenden--direktes-skript"></a>
#### 1. Ausgewählte Fähigkeit verwenden – direktes Skript

**Parameter und Ablauf:**

- Verstecken ist das einzige Argument für UseSkill. Beim Betreten der Welt sendet der Kunde eine Anfrage zur Nutzung der Fertigkeit; Der Erfolg des Versteckens wird vom Server bestimmt. Gleicher Vorgang durch Direktaufruf: UO.UseSkill("Hiding").

```csharp
UO.Exec("useskill Hiding");
```

<a name="entry-api-uo-exec-2-übergeben-sie-die-zeichenfolgenbezeichnung-an-die-lokale-prozedur--skriptfunktion"></a>
#### 2. Übergeben Sie die Zeichenfolgenbezeichnung an die lokale Prozedur – Skriptfunktion

**Parameter und Ablauf:**

- SelectSavedRoute wird unten definiert und zeichnet den Namen der ausgewählten Route auf. Die Anführungszeichen um 00123 bewahren führende Nullen. Exec führt den registrierten Delegaten asynchron aus. Die Schleife mit FunRunning und WaitAsync wartet explizit auf ihren Abschluss, dann gibt das Skript die Zeichenfolge 00123 zurück. Dies ist eine Trainingsnamenspeicherung, kein Bewegungsbefehl.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registration = RegisterRoutine("SelectSavedRoute", (Action<string[]>)(arguments =>
    {
        if (arguments.Length == 1)
            SelectSavedRoute(arguments[0]);
    }));
    UO.Exec("SelectSavedRoute '00123'");
    while (UO.FunRunning("SelectSavedRoute") != 0)
        await WaitAsync(25);
    return UO.GetGlobal("manual", "savedRoute");
    return null;
}

void SelectSavedRoute(dynamic name)
{
    UO.SetGlobal("manual", "savedRoute", name);
}
```

<a name="entry-api-uo-exec-3-führen-sie-einen-separaten-beobachter-aus--skriptklasse"></a>
#### 3. Führen Sie einen separaten Beobachter aus – Skriptklasse

**Parameter und Ablauf:**

- Führen Sie dieses C#-Skript aus: RegisterRoutine ordnet den Namen WeightWatch der deklarierten Funktion der aktuellen Ausführung zu. exec WeightWatch startet drei Gewichtsmessungen im Abstand von 1000 ms und wartet nicht auf deren Abschluss. Das Hauptskript bleibt aktiv, während der lokale Assistent ausgeführt wird. Der Assistent verfügt über keinen separaten Managerindex. Wenn die Aufgabe bereits angehalten ist, wird sie durch Exec erneut nicht fortgesetzt.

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        UO.Exec("exec WeightWatch");
        while (UO.FunRunning("WeightWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<a name="entry-api-uo-exec-4-skript-aus-ordner-mit-leerzeichen-laden--direktes-skript"></a>
#### 4. Skript aus Ordner mit Leerzeichen laden – direktes Skript

**Parameter und Ablauf:**

- Ersetzen Sie den Pfad durch die vorhandene C#-Datei mit Ihrer Main-Prozedur. startscript lädt die Datei und fordert Main zur Ausführung auf. Die Anführungszeichen gehören zum Textbefehl; Pfad-Backslashes bleiben erhalten. Siehe IDE für Startfehler, da Exec keine Bestätigung zurückgibt.

```csharp
UO.Exec("startscript 'C:\\UO Scripts\\Gather.csx'");
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-exec-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-exec-uoexecparameters--uoexecstring"></a>
#### `UO.Exec(parameters)` — `UO.Exec(String)`

**Parameter:** `parameters` (String)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](DE-Runtime-Helpers-2#helper-29a2deba6b49fe23).
- [`InjectionScript.Runtime.InjectionRuntime.Exec`](DE-Runtime-Helpers-6#helper-6751cde95d7a6bca).
- [`InjectionScript.Runtime.InjectionRuntime.Tokenize`](DE-Runtime-Helpers-5#helper-54572e913ee302db): `Tokenize(parameters)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exec`](DE-Runtime-Helpers-6#helper-69fd37d20bf83ac7): `bridge.Exec(parts[1].Text)`.
- [`InjectionScript.Runtime.InjectionRuntime.TryHandleLegacyConsoleCommand`](DE-Runtime-Helpers-4#helper-4f59834924636595): `TryHandleLegacyConsoleCommand(command, rawArguments)`.
- [`InjectionScript.Runtime.InjectionRuntime.NormalizeConsoleAlias`](DE-Runtime-Helpers-C#helper-c203c9d1727f4137): `NormalizeConsoleAlias(command)`.
- [`InjectionScript.Runtime.InjectionRuntime.IsRemainderTextCommand`](DE-Runtime-Helpers-0#helper-00d4e9f87cda2172): `IsRemainderTextCommand(command)`.
- [`InjectionScript.Runtime.InjectionRuntime.ToConsoleValue`](DE-Runtime-Helpers-C#helper-c19541b157b986d7): `ToConsoleValue(token.Text)`.
- [`InjectionScript.Runtime.InjectionRuntime.CallNativeSubrutine`](DE-Runtime-Helpers-6#helper-6deb2edd03db077c): `CallNativeSubrutine(command, args)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "Exec":
                var words = CommandWords(Convert.ToString(arguments[0]) ?? "");
                if (words.Length == 0) return false;
                int offset = words[0].Equals("exec", StringComparison.OrdinalIgnoreCase) || words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase) ? 1 : 0;
                if (words.Length > offset && Exists(words[offset]))
                { Start(words[offset], words.Skip(offset + 1).ToArray()); return true; }
                if (words.Length > offset && events is ICSharpScriptHost scriptHost
                    && (offset == 1 || scriptHost.HasCSharpScript(words[offset])))
                {
                    string command = Convert.ToString(arguments[0]) ?? "";
                    if (words[0].Equals("_exec", StringComparison.OrdinalIgnoreCase)) command = "exec" + command.TrimStart()[5..];
                    scriptHost.ExecuteCSharpScript(command); return true;
                }
                return false;
```

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public void Exec(string parameters)
        {
            ConsoleToken[] parts = Tokenize(parameters).ToArray();
            if (parts.Length == 0)
                return;

            string command = parts[0].Text;
            if (command.Equals("exec", StringComparison.OrdinalIgnoreCase))
            {
                if (parts.Length != 2 || string.IsNullOrWhiteSpace(parts[1].Text))
                    throw new NativeSubrutineException("Usage: exec script_function");
                bridge.Exec(parts[1].Text);
                return;
            }

            ConsoleToken[] arguments = parts.Skip(1).ToArray();
            string[] rawArguments = arguments.Select(token => token.Text).ToArray();
            if (TryHandleLegacyConsoleCommand(command, rawArguments))
                return;

            command = NormalizeConsoleAlias(command);
            if (IsRemainderTextCommand(command) && rawArguments.Length > 0)
                arguments = new[] { new ConsoleToken(string.Join(" ", rawArguments), true) };
            else if (command.Equals("ColorPrint", StringComparison.OrdinalIgnoreCase) && rawArguments.Length > 1)
                arguments = new[] { arguments[0], new ConsoleToken(string.Join(" ", rawArguments.Skip(1)), true) };
            else if (command.Equals("CharPrint", StringComparison.OrdinalIgnoreCase) && rawArguments.Length > 2)
                arguments = new[] { arguments[0], arguments[1], new ConsoleToken(string.Join(" ", rawArguments.Skip(2)), true) };

            InjectionValue[] args = arguments.Select(token => token.Quoted
                ? new InjectionValue(token.Text) : ToConsoleValue(token.Text)).ToArray();
            CallNativeSubrutine(command, args);
        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-exists"></a>

[Українська](UO-Commands-07#entry-api-uo-exists) · [Русский](RU-UO-Commands-07#entry-api-uo-exists) · [English](EN-UO-Commands-06#entry-api-uo-exists) · [Deutsch](DE-UO-Commands-06#entry-api-uo-exists) · [Français](FR-UO-Commands-06#entry-api-uo-exists) · [Italiano](IT-UO-Commands-06#entry-api-uo-exists) · [Español](ES-UO-Commands-06#entry-api-uo-exists) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-exists) · [日本語](JA-UO-Commands-06#entry-api-uo-exists) · [한국어](KO-UO-Commands-06#entry-api-uo-exists)

<a name="entry-api-uo-exists-uoexists"></a>
## UO.Exists

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-exists-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.Exists(object? id);
```

Überprüft das Vorhandensein eines nicht gelöschten Objekts in der lokalen Welt des Clients.

<a name="entry-api-uo-exists-parameter"></a>
### Parameter

- `id` – Obligatorisches serial/ID eines bestimmten Objekts: int, Hex-String oder Alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse oder Name AddObject. Dies ist nicht graphic/type. Nicht angegebener Name wird zu 0 aufgelöst; Der Befehl öffnet kein neues Ziel.

<a name="entry-api-uo-exists-rückgabewert"></a>
### Rückgabewert

int 1 - serial löst sich jetzt in geladenes Element oder mobile auf. int 0 – Das Objekt ist dem Client unbekannt, gelöscht oder der Alias ​​ist nicht festgelegt. Dies ist keine Serverantwort über die Existenz eines Objekts: Ein Element außerhalb des sichtbaren Bereichs kann auf dem Server vorhanden sein und hier 0 geben.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="entry-api-uo-exists-verhalten"></a>
### Verhalten

- Das lokale Clientmodell wird gelesen; Es gibt keine Anfragen an den Server, kein Warten oder Verschieben.
- Das Ergebnis bezieht sich auf den Moment des Lesens. Nach UO.Wait oder einer anderen Aktion können sich das Objekt und seine Flags ändern.

<a name="entry-api-uo-exists-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-exists-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Exists("backpack");
UO.Print("Exists: " + Convert.ToString(result));
```

<a name="entry-api-uo-exists-1-überprüfen-sie-ob-ein-rucksack-verfügbar-ist--direktes-skript"></a>
#### 1. Überprüfen Sie, ob ein Rucksack verfügbar ist – direktes Skript

**Parameter und Ablauf:**

- Argument backpack ist ein Alias ​​serial des Rucksacks Ihres eigenen Charakters.
- 1 bedeutet nicht, dass der Inhalt des Rucksacks bereits vollständig erhalten oder geöffnet wurde.

```csharp
var present = UO.Exists("backpack");
if (Truth(present))
{
    UO.Print("Backpack is loaded");
}
else
{
    UO.Print("Backpack is unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-exists-2-gespeicherte-serial-erneut-prüfen--skriptfunktion"></a>
#### 2. Gespeicherte serial erneut prüfen – Skriptfunktion

**Parameter und Ablauf:**

- Das Ziel speichert das spezifische serial. Der neue Wert lasttarget wird ihn nicht ersetzen.
- Nach der Pause 500 ms könnte das Objekt außer Sichtweite geraten sein, daher wird die Prüfung erneut durchgeführt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    await Delay(500);
    if (Truth(UO.Exists(target)))
    {
        UO.Print(UO.GetName(target));
    }
    else
    {
        UO.Print("Saved target is no longer loaded");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-exists-3-unterscheiden-sie-die-id-formatierung-von-der-objektpräsenz--skriptklasse"></a>
#### 3. Unterscheiden Sie die ID-Formatierung von der Objektpräsenz – Skriptklasse

**Parameter und Ablauf:**

- GetSerial formatiert die Zahl 1073746484 als 0x40001234, auch wenn kein Objekt vorhanden ist.
- Erst die nächste Prüfung meldet die Anwesenheit dieses serial in der aktuellen lokalen Welt.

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
        var serial = UO.GetSerial("1073746484");
        UO.Print("Serial: " + serial);
        var present = UO.Exists(serial);
        UO.Print("Present 1/0: " + Convert.ToString(present));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-exists-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-exists-uoexistsid--uoexistsinteger"></a>
#### `UO.Exists(id)` — `UO.Exists(Integer)`

**Parameter:** `id` (Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](DE-Runtime-Helpers-6#helper-6fc26f41fe0801c4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](DE-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Exists(int id) => bridge.Exists(id);
```

<a name="entry-api-uo-exists-uoexistsid--uoexistsstring"></a>
#### `UO.Exists(id)` — `UO.Exists(String)`

**Parameter:** `id` (Integer/String)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](DE-Runtime-Helpers-9#helper-9b01f9bd1963d6a2).
- [`InjectionScript.Runtime.InjectionApiUO.Exists`](DE-Runtime-Helpers-6#helper-6fc26f41fe0801c4): `Exists(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](DE-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Exists(string id) => Exists(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-extchangeprofile"></a>

[Українська](UO-Commands-07#entry-api-uo-extchangeprofile) · [Русский](RU-UO-Commands-07#entry-api-uo-extchangeprofile) · [English](EN-UO-Commands-06#entry-api-uo-extchangeprofile) · [Deutsch](DE-UO-Commands-06#entry-api-uo-extchangeprofile) · [Français](FR-UO-Commands-06#entry-api-uo-extchangeprofile) · [Italiano](IT-UO-Commands-06#entry-api-uo-extchangeprofile) · [Español](ES-UO-Commands-06#entry-api-uo-extchangeprofile) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-extchangeprofile) · [日本語](JA-UO-Commands-07#entry-api-uo-extchangeprofile) · [한국어](KO-UO-Commands-06#entry-api-uo-extchangeprofile)

<a name="entry-api-uo-extchangeprofile-uoextchangeprofile"></a>
## UO.ExtChangeProfile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-extchangeprofile-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ExtChangeProfile(object? profileName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName);
dynamic UO.ExtChangeProfile(object? profileName, object? shardName, object? charName);
```

Ändert das ausgewählte Profil für die nächste Self-Client-Verbindung, wenn die Sitzung getrennt wird.

<a name="entry-api-uo-extchangeprofile-parameter"></a>
### Parameter

- `profileName` – Gespeicherter Profil-/Charaktername, aufgelöst durch TryResolveProfileCharacter für den ausgewählten Shard. Ein leerer/unbekannter Name ergibt -4.
- `shardName` – Optionaler Shard-Name. Ein leerer Wert verwendet CurrentProfile.ServerName, World.ServerName oder LastServerName.
- `charName` – Optionaler Charaktername. Ein leerer Wert verwendet den gespeicherten Profilnamen.

<a name="entry-api-uo-extchangeprofile-rückgabewert"></a>
### Rückgabewert

int: 0 – Auswahl ist vorbereitet; -2 — Managersitzung oder Verbindung/Spielwelt ist aktiv; -3 – mehr als ein Skript wird ausgeführt; -4 – Profilname/Shard ist nicht zulässig.

<a name="entry-api-uo-extchangeprofile-verhalten"></a>
### Verhalten

- ChangeProfile übergibt leeres Shard/Zeichen; ExtChangeProfile erlaubt explizite Shards und Zeichen. In der Manager-Sitzung müssen Sie eine andere Sitzung im ClassicUO Manager auswählen – die laufende Sitzung speichert ihr Profil.
- Bei Erfolg wird das aktuelle Profil gespeichert und entladen, LastServerName geändert, die Einstellungen gespeichert und das nächste Zeichen zugewiesen. Die Verbindung selbst startet nicht; Connect wird dafür separat aufgerufen.

<a name="entry-api-uo-extchangeprofile-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-extchangeprofile-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ExtChangeProfile("ExampleProfile");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-extchangeprofile-1-fehlercode-prüfen--direktes-skript"></a>
#### 1. Fehlercode prüfen – direktes Skript

**Parameter und Ablauf:**

- Verwenden Sie den tatsächlich gespeicherten Profilnamen. Ein negativer Code beschreibt einen Fehler.

```csharp
var status = UO.ExtChangeProfile("ExampleProfile");
UO.Print(Convert.ToString(status));
```

<a name="entry-api-uo-extchangeprofile-2-leerer-name--skriptfunktion"></a>
#### 2. Leerer Name – Skriptfunktion

**Parameter und Ablauf:**

- Ein deaktivierter eigenständiger Client ohne andere Verletzung gibt -4 für einen leeren Namen zurück.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = UO.ExtChangeProfile("");
    UO.Print(Convert.ToString(status));
    return null;
}
```

<a name="entry-api-uo-extchangeprofile-3-verbindung-nach-erfolgreicher-auswahl---skriptklasse"></a>
#### 3. Verbindung nach erfolgreicher Auswahl - Skriptklasse

**Parameter und Ablauf:**

- Connect wird erst nach dem Code 0 aufgerufen; Die Serverantwort wurde noch nicht bestätigt.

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
        var status = UO.ExtChangeProfile("ExampleProfile");
        if (Truth(status == 0))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-extchangeprofile-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename--uoextchangeprofileany"></a>
#### `UO.ExtChangeProfile(profileName)` — `UO.ExtChangeProfile(Any)`

**Parameter:** `profileName` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](DE-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename-shardname--uoextchangeprofileanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName)` — `UO.ExtChangeProfile(Any,Any)`

**Parameter:** `profileName` (Any), `shardName` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](DE-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<a name="entry-api-uo-extchangeprofile-uoextchangeprofileprofilename-shardname-charname--uoextchangeprofileanyanyany"></a>
#### `UO.ExtChangeProfile(profileName, shardName, charName)` — `UO.ExtChangeProfile(Any,Any,Any)`

**Parameter:** `profileName` (Any), `shardName` (Any), `charName` (Any)

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-0#helper-01a1be0f4a8d445a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ChangeProfileSelection`](DE-Runtime-Helpers-8#helper-8cd1cf66093f5349): `bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "extchangeprofile":

                {

                    string requestedProfile = Text(0);

                    string requestedShard = arguments.Length > 1 ? Text(1) : string.Empty;

                    string requestedCharacter = arguments.Length > 2 ? Text(2) : string.Empty;

                    return new InjectionValue(bridge.ChangeProfileSelection(requestedProfile, requestedShard, requestedCharacter));

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-extendedinfo"></a>

[Українська](UO-Commands-07#entry-api-uo-extendedinfo) · [Русский](RU-UO-Commands-07#entry-api-uo-extendedinfo) · [English](EN-UO-Commands-06#entry-api-uo-extendedinfo) · [Deutsch](DE-UO-Commands-06#entry-api-uo-extendedinfo) · [Français](FR-UO-Commands-06#entry-api-uo-extendedinfo) · [Italiano](IT-UO-Commands-06#entry-api-uo-extendedinfo) · [Español](ES-UO-Commands-06#entry-api-uo-extendedinfo) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-extendedinfo) · [日本語](JA-UO-Commands-07#entry-api-uo-extendedinfo) · [한국어](KO-UO-Commands-06#entry-api-uo-extendedinfo)

<a name="entry-api-uo-extendedinfo-uoextendedinfo"></a>
## UO.ExtendedInfo

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-extendedinfo-c-signaturen"></a>
### C#-Signaturen

```csharp
dynamic UO.ExtendedInfo();
```

Gibt vier Felder der aktuellen Clientverbindungskonfiguration zurück.

<a name="entry-api-uo-extendedinfo-parameter"></a>
### Parameter

Es gibt keine Parameter.

<a name="entry-api-uo-extendedinfo-rückgabewert"></a>
### Rückgabewert

Array [ClientPath:string, CurrentProfilePath:string, GameServerAddress:string, GameServerPort:int].

<a name="entry-api-uo-extendedinfo-verhalten"></a>
### Verhalten

- Die Reihenfolge der Felder ist festgelegt. ClientPath und CurrentProfilePath sind Clientpfade. GameServerAddress und GameServerPort lesen globale Einstellungen.GlobalSettings.IP/Port: Dies ist die konfigurierte Adresse, die nicht die tatsächliche Peer-Manager-Sitzung überprüft. Die Liste enthält kein Passwort und fordert den Server nicht zur Eingabe von Informationen auf. Vor der Auswahl eines Profils/einer Verbindung sind Leerwerte möglich.

<a name="entry-api-uo-extendedinfo-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-extendedinfo-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.ExtendedInfo();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-extendedinfo-1-ausgabefelder--direktskript"></a>
#### 1. Ausgabefelder – Direktskript

**Parameter und Ablauf:**

- Das Array enthält gemischte Typen, daher wird Convert.ToString verwendet.

```csharp
var info = UO.ExtendedInfo();
for (int i = (int)(0); i <= ArrayLength(info)-1; i += (int)(1))
{
    UO.Print(Convert.ToString(info[i]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="entry-api-uo-extendedinfo-2-adresse-und-port-drucken--skriptfunktion"></a>
#### 2. Adresse und Port drucken – Skriptfunktion

**Parameter und Ablauf:**

- Die Indizes 2 und 3 sind die Adresse und der Port.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var info = UO.ExtendedInfo();
    UO.Print(Convert.ToString(info[2]) + ":" + Convert.ToString(info[3]));
    return null;
}
```

<a name="entry-api-uo-extendedinfo-3-profilpfad-lesen--skriptklasse"></a>
#### 3. Profilpfad lesen – Skriptklasse

**Parameter und Ablauf:**

- Index 1 – CurrentProfilePath, nicht ClientPath.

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
        var info = UO.ExtendedInfo();
        var path = info[1];
        UO.Print(path);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-extendedinfo-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-extendedinfo-uoextendedinfo--uoextendedinfo"></a>
#### `UO.ExtendedInfo()` — `UO.ExtendedInfo()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-6#helper-6a2694280753a353).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientPath`](DE-Runtime-Helpers-3#helper-3422af6b90270cdd): `bridge.ClientPath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CurrentProfilePath`](DE-Runtime-Helpers-0#helper-03791d9cd245078e): `bridge.CurrentProfilePath`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerAddress`](DE-Runtime-Helpers-0#helper-0b4808ae21b970c2): `bridge.GameServerAddress`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GameServerPort`](DE-Runtime-Helpers-7#helper-7e99ac1c31c5224d): `bridge.GameServerPort`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "extendedinfo":

                    return new InjectionValue(new[] { new InjectionValue(bridge.ClientPath), new InjectionValue(bridge.CurrentProfilePath), new InjectionValue(bridge.GameServerAddress), new InjectionValue(bridge.GameServerPort) });
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-fillinfowindow"></a>

[Українська](UO-Commands-07#entry-api-uo-fillinfowindow) · [Русский](RU-UO-Commands-07#entry-api-uo-fillinfowindow) · [English](EN-UO-Commands-06#entry-api-uo-fillinfowindow) · [Deutsch](DE-UO-Commands-06#entry-api-uo-fillinfowindow) · [Français](FR-UO-Commands-06#entry-api-uo-fillinfowindow) · [Italiano](IT-UO-Commands-06#entry-api-uo-fillinfowindow) · [Español](ES-UO-Commands-06#entry-api-uo-fillinfowindow) · [繁體中文](ZH-TW-UO-Commands-05#entry-api-uo-fillinfowindow) · [日本語](JA-UO-Commands-07#entry-api-uo-fillinfowindow) · [한국어](KO-UO-Commands-06#entry-api-uo-fillinfowindow)

<a name="entry-api-uo-fillinfowindow-uofillinfowindow"></a>
## UO.FillInfoWindow

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-fillinfowindow-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.FillInfoWindow(object? s);
```

Fügt einem Textfenster eine Zeile hinzu und zeigt sie an.

<a name="entry-api-uo-fillinfowindow-parameter"></a>
### Parameter

- `s` – Zeilentext; der Wert wird in string umgewandelt.

<a name="entry-api-uo-fillinfowindow-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-fillinfowindow-verhalten"></a>
### Verhalten

- Zuvor akkumulierte Zeilen bleiben bis zur Grenze MaxTextWindowLines erhalten.
- TextPrint fügt eine Zeile hinzu und zeigt BadNewbieTextWindowGump selbst an; TextOpen sichert den offenen Zustand. Bei Pufferüberlauf werden die ältesten Zeilen gelöscht. Dies ist ein separates Textfenster, kein Server-Gump und kein UO.GetInfo.

<a name="entry-api-uo-fillinfowindow-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-fillinfowindow-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.FillInfoWindow");
UO.FillInfoWindow("Status ready");
```

<a name="entry-api-uo-fillinfowindow-1-zeile-anzeigen---direktes-skript"></a>
#### 1. Zeile anzeigen - direktes Skript

**Parameter und Ablauf:**

- Der Text wird an das Client-Textfenster gesendet.

```csharp
UO.FillInfoWindow("Status ready");
```

<a name="entry-api-uo-fillinfowindow-2-text-aus-variable--skriptfunktion"></a>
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

<a name="entry-api-uo-fillinfowindow-3-zwei-aufeinanderfolgende-zeilen--skriptklasse"></a>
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
<a name="entry-api-uo-fillinfowindow-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-fillinfowindow-uofillinfowindows--uofillinfowindowany"></a>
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


<a name="entry-api-uo-fillnewwindow"></a>

[Українська](UO-Commands-07#entry-api-uo-fillnewwindow) · [Русский](RU-UO-Commands-07#entry-api-uo-fillnewwindow) · [English](EN-UO-Commands-06#entry-api-uo-fillnewwindow) · [Deutsch](DE-UO-Commands-06#entry-api-uo-fillnewwindow) · [Français](FR-UO-Commands-06#entry-api-uo-fillnewwindow) · [Italiano](IT-UO-Commands-06#entry-api-uo-fillnewwindow) · [Español](ES-UO-Commands-06#entry-api-uo-fillnewwindow) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-fillnewwindow) · [日本語](JA-UO-Commands-07#entry-api-uo-fillnewwindow) · [한국어](KO-UO-Commands-06#entry-api-uo-fillnewwindow)

<a name="entry-api-uo-fillnewwindow-uofillnewwindow"></a>
## UO.FillNewWindow

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-fillnewwindow-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.FillNewWindow(object? s);
```

Ersetzt den Inhalt des Textfensters im Client durch den übergebenen Text und zeigt das Fenster an.

<a name="entry-api-uo-fillnewwindow-parameter"></a>
### Parameter

- `s` – Zeilentext; der Wert wird in string umgewandelt.

<a name="entry-api-uo-fillnewwindow-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-fillnewwindow-verhalten"></a>
### Verhalten

- Der neue Text ersetzt die bisherigen Zeilen in einer einzigen Aktualisierung des Fensters.
- Zum Anhängen einer Zeile verwenden Sie `UO.FillInfoWindow(s)`. Zum Leeren eines geöffneten Fensters verwenden Sie `UO.ClearInfoWindow()`.

<a name="entry-api-uo-fillnewwindow-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-fillnewwindow-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.FillNewWindow");
UO.FillNewWindow("Status ready");
```

<a name="entry-api-uo-fillnewwindow-1-zeile-anzeigen---direktes-skript"></a>
#### 1. Zeile anzeigen - direktes Skript

**Parameter und Ablauf:**

- Der Text wird an das Client-Textfenster gesendet.

```csharp
UO.FillNewWindow("Status ready");
```

<a name="entry-api-uo-fillnewwindow-2-text-aus-variable--skriptfunktion"></a>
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

<a name="entry-api-uo-fillnewwindow-3-zwei-aufeinanderfolgende-zeilen--skriptklasse"></a>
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
<a name="entry-api-uo-fillnewwindow-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-fillnewwindow-uofillnewwindows--uofillnewwindowany"></a>
#### `UO.FillNewWindow(s)` — `UO.FillNewWindow(Any)`

**Parameter:** `s` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-a1d9f645af88ef54).
- `ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextReplace` — `bridge.TextReplace(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](DE-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "fillnewwindow": bridge.TextReplace(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-filterspeech"></a>

[Українська](UO-Commands-07#entry-api-uo-filterspeech) · [Русский](RU-UO-Commands-07#entry-api-uo-filterspeech) · [English](EN-UO-Commands-06#entry-api-uo-filterspeech) · [Deutsch](DE-UO-Commands-06#entry-api-uo-filterspeech) · [Français](FR-UO-Commands-06#entry-api-uo-filterspeech) · [Italiano](IT-UO-Commands-06#entry-api-uo-filterspeech) · [Español](ES-UO-Commands-06#entry-api-uo-filterspeech) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-filterspeech) · [日本語](JA-UO-Commands-07#entry-api-uo-filterspeech) · [한국어](KO-UO-Commands-06#entry-api-uo-filterspeech)

<a name="entry-api-uo-filterspeech-uofilterspeech"></a>
## UO.FilterSpeech

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-filterspeech-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.FilterSpeech();
void UO.FilterSpeech(object? enabled);
```

Aktiviert oder deaktiviert den Client-Sprachfilter.

<a name="entry-api-uo-filterspeech-parameter"></a>
### Parameter

- `enabled` – Optionaler Wert: ohne Argument ist der Filter aktiviert; 0 schaltet sich aus, int ungleich Null schaltet ein.

<a name="entry-api-uo-filterspeech-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-filterspeech-verhalten"></a>
### Verhalten

- Schreibt das normalisierte Flag in den Laufzeitstatus und übergibt es an den Manager. Der Filter beeinflusst die Verarbeitung des Clients; Serverereignisse und andere Protokolleinstellungen bleiben getrennt.

<a name="entry-api-uo-filterspeech-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-filterspeech-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.FilterSpeech");
UO.FilterSpeech();
```

<a name="entry-api-uo-filterspeech-1-ohne-argument-aktivieren--direktes-skript"></a>
#### 1. Ohne Argument aktivieren – direktes Skript

**Parameter und Ablauf:**

- Eine Anzahl von Argumenten von Null bedeutet „Einschließen“, nicht „Lesen“.

```csharp
UO.FilterSpeech();
```

<a name="entry-api-uo-filterspeech-2-ausschalten--skriptfunktion"></a>
#### 2. Ausschalten – Skriptfunktion

**Parameter und Ablauf:**

- Ein explizites 0 schaltet den Client-Filter aus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FilterSpeech(0);
    return null;
}
```

<a name="entry-api-uo-filterspeech-3-einschalten-und-dann-ausschalten--skriptklasse"></a>
#### 3. Einschalten und dann ausschalten – Skriptklasse

**Parameter und Ablauf:**

- Der Filter schaltet sich ein und kehrt deutlich in den Aus-Zustand zurück.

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
        UO.FilterSpeech(1);
        UO.FilterSpeech(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-filterspeech-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-filterspeech-uofilterspeech--uofilterspeech"></a>
#### `UO.FilterSpeech()` — `UO.FilterSpeech()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-E#helper-e816ec42616b9761).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](DE-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<a name="entry-api-uo-filterspeech-uofilterspeechenabled--uofilterspeechany"></a>
#### `UO.FilterSpeech(enabled)` — `UO.FilterSpeech(Any)`

**Parameter:** `enabled` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-E#helper-e816ec42616b9761).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetSpeechFilter`](DE-Runtime-Helpers-8#helper-86f8746f23acdc2f): `bridge.SetSpeechFilter(state.SpeechFilter)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "filterspeech": state.SpeechFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetSpeechFilter(state.SpeechFilter); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-filterweather"></a>

[Українська](UO-Commands-07#entry-api-uo-filterweather) · [Русский](RU-UO-Commands-07#entry-api-uo-filterweather) · [English](EN-UO-Commands-06#entry-api-uo-filterweather) · [Deutsch](DE-UO-Commands-06#entry-api-uo-filterweather) · [Français](FR-UO-Commands-06#entry-api-uo-filterweather) · [Italiano](IT-UO-Commands-06#entry-api-uo-filterweather) · [Español](ES-UO-Commands-06#entry-api-uo-filterweather) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-filterweather) · [日本語](JA-UO-Commands-07#entry-api-uo-filterweather) · [한국어](KO-UO-Commands-06#entry-api-uo-filterweather)

<a name="entry-api-uo-filterweather-uofilterweather"></a>
## UO.FilterWeather

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-filterweather-c-signaturen"></a>
### C#-Signaturen

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? enabled);
```

Aktiviert oder deaktiviert den Client-Wetterfilter.

<a name="entry-api-uo-filterweather-parameter"></a>
### Parameter

- `enabled` – Optionaler Wert: ohne Argument ist der Filter aktiviert; 0 schaltet sich aus, int ungleich Null schaltet ein.

<a name="entry-api-uo-filterweather-rückgabewert"></a>
### Rückgabewert

void – kein Rückgabewert.

<a name="entry-api-uo-filterweather-verhalten"></a>
### Verhalten

- Schreibt das normalisierte Flag in den Laufzeitstatus und übergibt es an den Manager. Der Filter beeinflusst die Verarbeitung des Clients; Serverereignisse und andere Protokolleinstellungen bleiben getrennt.

<a name="entry-api-uo-filterweather-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-filterweather-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.FilterWeather");
UO.FilterWeather();
```

<a name="entry-api-uo-filterweather-1-ohne-argument-aktivieren--direktes-skript"></a>
#### 1. Ohne Argument aktivieren – direktes Skript

**Parameter und Ablauf:**

- Eine Anzahl von Argumenten von Null bedeutet „Einschließen“, nicht „Lesen“.

```csharp
UO.FilterWeather();
```

<a name="entry-api-uo-filterweather-2-ausschalten--skriptfunktion"></a>
#### 2. Ausschalten – Skriptfunktion

**Parameter und Ablauf:**

- Ein explizites 0 schaltet den Client-Filter aus.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FilterWeather(0);
    return null;
}
```

<a name="entry-api-uo-filterweather-3-einschalten-und-dann-ausschalten--skriptklasse"></a>
#### 3. Einschalten und dann ausschalten – Skriptklasse

**Parameter und Ablauf:**

- Der Filter schaltet sich ein und kehrt deutlich in den Aus-Zustand zurück.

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
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-filterweather-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-filterweather-uofilterweather--uofilterweather"></a>
#### `UO.FilterWeather()` — `UO.FilterWeather()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-D#helper-d3563e5a8bb96ad2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](DE-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<a name="entry-api-uo-filterweather-uofilterweatherenabled--uofilterweatherany"></a>
#### `UO.FilterWeather(enabled)` — `UO.FilterWeather(Any)`

**Parameter:** `enabled` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](DE-Runtime-Helpers-D#helper-d3563e5a8bb96ad2).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](DE-Runtime-Helpers-F#helper-ffaf14642f854e72): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetWeatherFilter`](DE-Runtime-Helpers-5#helper-5b46c764fe89922a): `bridge.SetWeatherFilter(state.WeatherFilter)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "filterweather": state.WeatherFilter = arguments.Length == 0 || Arg(0) != 0 ? 1 : 0; bridge.SetWeatherFilter(state.WeatherFilter); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findanytype"></a>

[Українська](UO-Commands-08#entry-api-uo-findanytype) · [Русский](RU-UO-Commands-08#entry-api-uo-findanytype) · [English](EN-UO-Commands-06#entry-api-uo-findanytype) · [Deutsch](DE-UO-Commands-06#entry-api-uo-findanytype) · [Français](FR-UO-Commands-07#entry-api-uo-findanytype) · [Italiano](IT-UO-Commands-06#entry-api-uo-findanytype) · [Español](ES-UO-Commands-06#entry-api-uo-findanytype) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-findanytype) · [日本語](JA-UO-Commands-07#entry-api-uo-findanytype) · [한국어](KO-UO-Commands-07#entry-api-uo-findanytype)

<a name="entry-api-uo-findanytype-uofindanytype"></a>
## UO.FindAnyType

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-findanytype-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.FindAnyType(object? distance, object? @type);
int UO.FindAnyType(object? distance, object? @type, object? type2);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26, object? type27);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26, object? type27, object? type28);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26, object? type27, object? type28, object? type29);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26, object? type27, object? type28, object? type29, object? type30);
int UO.FindAnyType(object? distance, object? @type, object? type2, object? type3, object? type4, object? type5, object? type6, object? type7, object? type8, object? type9, object? type10, object? type11, object? type12, object? type13, object? type14, object? type15, object? type16, object? type17, object? type18, object? type19, object? type20, object? type21, object? type22, object? type23, object? type24, object? type25, object? type26, object? type27, object? type28, object? type29, object? type30, object? type31);
```

Findet den am nächsten geladenen mobile mit einem der angegebenen graphic-Körper. Wird verwendet, um nach einer bestimmten Art von Kreatur zu suchen. Dieses Team sucht nicht nach Gegenständen in der Truhe oder auf dem Boden: Sie benötigen FindType/FindList.

<a name="entry-api-uo-findanytype-parameter"></a>
### Parameter

- `distance` – Horizontaler Radius in Zellen einschließlich: 5 ermöglicht den Abstand 0..5. Der Abstand beträgt max(abs(dx),abs(dy)), daher ist die angrenzende Diagonale ebenfalls 1. Standardmäßig oder wenn die Zahl negativ ist, wird UO.FindDistance() anstelle einer unbegrenzten Suche verwendet. 0 verlässt dieselbe X/Y-Zelle. Nicht die Länge der Strecke; Hindernisse und Böden werden von diesem Parameter nicht überprüft.
- `type` – Grafik des mobile-Körpers, nicht des serial- und nicht des graphic-Objekts. Zahl 0..65534 oder Hexadezimalzeichenfolge, zum Beispiel 0x003B. Mehrere Werte werden als OR kombiniert: die Zahl 5, die Zeichenfolge „5|6“ oder ein flaches Array aus Zahlen/numerischen Zeichenfolgen. Sie können flache Arrays und einzelne Argumente mischen. Die Reihenfolge der Werte legt keine Priorität fest. Nicht numerische Token sind ausgeschlossen; Eine völlig fehlerhafte Maske findet nichts. Verschachtelte Arrays sind keine Zahlen und werden als ungültige Elemente ignoriert; Mehrdimensionale Masken werden nicht unterstützt.
- `type2` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type3` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type4` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type5` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type6` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type7` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type8` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type9` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type10` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type11` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type12` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type13` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type14` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type15` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type16` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type17` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type18` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type19` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type20` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type21` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type22` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type23` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type24` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type25` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type26` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type27` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type28` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type29` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type30` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.
- `type31` – Optionale zusätzliche Maske type; gleiche Formen wie type. Kombiniert mit vorherigen über OR, legt keinen separaten Radius, hue, Z oder Priorität fest.

<a name="entry-api-uo-findanytype-rückgabewert"></a>
### Rückgabewert

int - serial des ausgewählten mobile oder 0, wenn es kein passendes gibt. Dies ist ID, nicht graphic/type, die Anzahl der gefundenen Objekte oder true/false: verwenden Sie if (found != 0) { ... }, not found == true. Ein gefundenes ID kann an UO.AddObject, UO.Attack oder UO.Follow übergeben werden, allerdings wird jede Spielaktion separat aufgerufen.

<a name="entry-api-uo-findanytype-verhalten"></a>
### Verhalten

- Die Suche liest nur Mobiltelefone, die bereits vom Client heruntergeladen wurden; Vernichtete Datensätze und Ignore sind ausgeschlossen. Der Aufruf selbst öffnet kein Ziel, greift nicht an, geht nicht zum Ziel und fordert keine Remote-Objekte vom Server an.
- Die Entfernung ist geometrisch max(abs(dx),abs(dy)), nicht die Routenlänge. Die Nähe garantiert nicht das Fehlen einer Wand oder die Zugänglichkeit einer anderen Etage. Der Zustand kann sich bei der Rückgabe ändern.
- Leben, Tarnung und Sichtlinie werden nicht automatisch überprüft. Wenn sie wichtig sind, verwenden Sie GetMobiles mit aliveOnly/visibleOnly oder Ihre eigenen Schecks. Wenn ein Server den Status „Feind“ hat, ist kein NPC berechtigt.
- Ändert FindItem, FindCount oder GetFoundItems nicht. Diese Felder können die Ergebnisse eines vorherigen anderen Befehls enthalten: Verwenden Sie das zurückgegebene ID direkt.
- Von 2 bis 32 Argumente: Distanz und bis 31 Maske type. Mit einem flachen Array können Sie mehr Werte übergeben. Jeder nachfolgende Wert nach type ist immer noch body/type, nicht hue oder Bekanntheit.
- Für diesen Befehl gibt es keinen Z-, Bekanntheits-, Spielerrassen- oder Kleidungsklassenfilter. Self ist NICHT ausgeschlossen: Wenn Ihr eigenes graphic in der Maske enthalten ist und self nicht in Ignore ist, können Sie Ihr serial in einer Entfernung von 0 erhalten.
- Wählt den nächstgelegenen aus; Gleicher Abstand ist durch kleinere serial zulässig. -1/any/0xFFFF/empty mask ohne konkrete Typen ergibt 0: Der Befehl erfordert mindestens ein explizites type. Nahezu spezifische type-Platzhalter werden ignoriert.

<a name="entry-api-uo-findanytype-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-findanytype-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.FindAnyType(10, 0x003B);
UO.Print("FindAnyType: " + Convert.ToString(result));
```

<a name="entry-api-uo-findanytype-1-speichern-sie-die-nächstgelegene-kreatur-des-gewünschten-typs--direktes-skript"></a>
#### 1. Speichern Sie die nächstgelegene Kreatur des gewünschten Typs – direktes Skript

**Parameter und Ablauf:**

- 0x003B - body, nicht ID. Rückkehrkreatur – ID des spezifischen gefundenen mobile. Das Team prüft nicht Z, Gesundheit oder Aggressivität.

```csharp
var creature = UO.FindAnyType(10, 0x003B);
if (Truth(creature != 0))
{
    UO.AddObject("creature", creature);
    UO.Print("Distance: " + Convert.ToString(UO.GetDistance(creature)));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-findanytype-2-array-von-ansichten-und-zusätzliche-ansicht--skriptfunktion"></a>
#### 2. Array von Ansichten und zusätzliche Ansicht – Skriptfunktion

**Parameter und Ablauf:**

- Körper und separate 0x000C werden kombiniert. Wenn „self“ gefunden wird, wird in diesem Beispiel die Aktion einfach übersprungen. Er sucht nicht nach dem nächsten Kandidaten. Um self in der Anfrage selbst auszuschließen, verwenden Sie den entsprechenden Filter GetMobiles.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] bodies = new dynamic[checked((int)(0) + 1)];
    bodies[0] = 0x003B;
    var creature = UO.FindAnyType(18, bodies, 0x000C);
    if (Truth(creature != 0) && Truth(creature != Asc(UO.GetSerial("self"), 0)))
    {
        UO.AddObject("observed_creature", creature);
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

<a name="entry-api-uo-findanytype-3-gibt-den-abstand-zur-nächstgelegenen-gewünschten-ansicht-zurück--skriptklasse"></a>
#### 3. Gibt den Abstand zur nächstgelegenen gewünschten Ansicht zurück – Skriptklasse

**Parameter und Ablauf:**

- body - graphic, Radius - Suchgrenze X/Y. Der Helfer gibt die Entfernung oder seinen eigenen Code zurück -1; UO.FindAnyType selbst gibt serial oder 0 zurück.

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
        var distance = DistanceToBody(0x003B, 8);
        if (Truth(distance >= 0) && Truth(distance <= 3))
        {
            UO.Print("Creature is within three cells");
        }

        return null;
    }

    dynamic DistanceToBody(dynamic body, dynamic radius)
    {
        var found = UO.FindAnyType(radius, body);
        if (Truth(found == 0))
        {
            return -1;
        }

        return UO.GetDistance(found);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findanytype-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-findanytype-uofindanytypedistance-type--uofindanytypeanyany"></a>
#### `UO.FindAnyType(distance, type)` — `UO.FindAnyType(Any,Any)`

**Parameter:** `distance` (Any), `type` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2--uofindanytypeanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2)` — `UO.FindAnyType(Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3--uofindanytypeanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3)` — `UO.FindAnyType(Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4--uofindanytypeanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4)` — `UO.FindAnyType(Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5--uofindanytypeanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6--uofindanytypeanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7--uofindanytypeanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8--uofindanytypeanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9--uofindanytypeanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10--uofindanytypeanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26-type27--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26, type27)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any), `type27` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26-type27-type28--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26, type27, type28)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any), `type27` (Any), `type28` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26-type27-type28-type29--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26, type27, type28, type29)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any), `type27` (Any), `type28` (Any), `type29` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26-type27-type28-type29-type30--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26, type27, type28, type29, type30)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any), `type27` (Any), `type28` (Any), `type29` (Any), `type30` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<a name="entry-api-uo-findanytype-uofindanytypedistance-type-type2-type3-type4-type5-type6-type7-type8-type9-type10-type11-type12-type13-type14-type15-type16-type17-type18-type19-type20-type21-type22-type23-type24-type25-type26-type27-type28-type29-type30-type31--uofindanytypeanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyanyany"></a>
#### `UO.FindAnyType(distance, type, type2, type3, type4, type5, type6, type7, type8, type9, type10, type11, type12, type13, type14, type15, type16, type17, type18, type19, type20, type21, type22, type23, type24, type25, type26, type27, type28, type29, type30, type31)` — `UO.FindAnyType(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parameter:** `distance` (Any), `type` (Any), `type2` (Any), `type3` (Any), `type4` (Any), `type5` (Any), `type6` (Any), `type7` (Any), `type8` (Any), `type9` (Any), `type10` (Any), `type11` (Any), `type12` (Any), `type13` (Any), `type14` (Any), `type15` (Any), `type16` (Any), `type17` (Any), `type18` (Any), `type19` (Any), `type20` (Any), `type21` (Any), `type22` (Any), `type23` (Any), `type24` (Any), `type25` (Any), `type26` (Any), `type27` (Any), `type28` (Any), `type29` (Any), `type30` (Any), `type31` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCompactSearchApi [FindAnyType]`](DE-Runtime-Helpers-8#helper-8b48b6ab4fd845a9).
- [`InjectionScript.Runtime.InjectionApiUO.FindAnyType`](DE-Runtime-Helpers-4#helper-4fd7b8a00bff2d01): `FindAnyType(values[0], CombineMask(values, 1))`.
- [`InjectionScript.Runtime.InjectionApiUO.CombineMask`](DE-Runtime-Helpers-5#helper-50412d5dfdef672e): `CombineMask(values, 1)`.

Der Aufruf führt den gespeicherten Handler-Delegate aus. Die Registrierungsmethode erzeugt ihn beim Aufbau der API.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(FindAnyType(values[0], CombineMask(values, 1)))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-findatcoord"></a>

[Українська](UO-Commands-08#entry-api-uo-findatcoord) · [Русский](RU-UO-Commands-08#entry-api-uo-findatcoord) · [English](EN-UO-Commands-06#entry-api-uo-findatcoord) · [Deutsch](DE-UO-Commands-06#entry-api-uo-findatcoord) · [Français](FR-UO-Commands-07#entry-api-uo-findatcoord) · [Italiano](IT-UO-Commands-06#entry-api-uo-findatcoord) · [Español](ES-UO-Commands-06#entry-api-uo-findatcoord) · [繁體中文](ZH-TW-UO-Commands-06#entry-api-uo-findatcoord) · [日本語](JA-UO-Commands-07#entry-api-uo-findatcoord) · [한국어](KO-UO-Commands-07#entry-api-uo-findatcoord)

<a name="entry-api-uo-findatcoord-uofindatcoord"></a>
## UO.FindAtCoord

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

<a name="entry-api-uo-findatcoord-c-signaturen"></a>
### C#-Signaturen

```csharp
int UO.FindAtCoord(object? x, object? y);
```

Sucht nach geladenen Weltobjekten auf einer exakten X/Y-Kachel der aktuellen Karte.

<a name="entry-api-uo-findatcoord-parameter"></a>
### Parameter

- `x` – horizontale Weltkoordinate, int 0..65535. Obligatorisch; Dies sind keine Containerfensterpixel.
- `y` ist die vertikale Weltkoordinate, int 0..65535. Erforderlich. Es gibt keine zusätzlichen Optionen für Z, Karte, type oder Radius.

<a name="entry-api-uo-findatcoord-rückgabewert"></a>
### Rückgabewert

int - serial das erste passende Element in der Ergebnisliste dieses Kunden. 0: keine Übereinstimmungen, Zeichen fehlen/gelöscht oder Koordinaten außerhalb von 0..65535. Dies ist der ID des Objekts, nicht der type, die Menge oder der bool. Alle 32-Bits werden gespeichert; check != 0, nicht == true und nicht > 0. Das gleiche ID wird in FindItem() geschrieben.

<a name="entry-api-uo-findatcoord-verhalten"></a>
### Verhalten

- Überprüft nicht gelöschte Gegenstände am Boden und auf Mobilgeräten, einschließlich des Charakters selbst in dieser Zelle. Der Inhalt von Behältern und getragenen Gegenständen ist ausgeschlossen: Ihre X/Y können nicht als Weltkoordinaten betrachtet werden. Serien sind aus der Liste Ignore ausgeschlossen.
- Alle Z-Höhen bei gegebenem X/Y sind geeignet. FindDistance und FindVertical beschränken diese Suche nicht auf die genaue Zelle. Es sind nur geladene Objekte der aktuellen Welt sichtbar; Landschafts-, statische und andere Karten werden nicht geladen. Pakete werden nicht gesendet, Ziel wird nicht geöffnet, Elemente werden nicht verschoben.
- Jeder Aufruf löscht zunächst die vorherige Suche. FindCount() zählt Objekte, FindFullQuantity() summiert Einheiten in Stapeln (Mobile fügt eine hinzu), GetFoundItems() gibt die gefundenen zurück serial. Zuerst wird nach dem Artikel gesucht, dann nach dem Mobilgerät. Innerhalb von Sammlungen gilt die aktuelle Aufzählungsreihenfolge. Speichern Sie die Liste für die nächste Suche, die die Ergebnisse ersetzt.
- Die Auswahlreihenfolge und Filter oben beschreiben die Implementierung dieses Clients.

<a name="entry-api-uo-findatcoord-eigenständige-c-skripte"></a>
### Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="entry-api-uo-findatcoord-einfaches-beispiel"></a>
#### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.FindAtCoord(1445, 1690);
UO.Print("FindAtCoord: " + Convert.ToString(result));
```

<a name="entry-api-uo-findatcoord-1-holen-sie-sich-ein-id--direktes-skript"></a>
#### 1. Holen Sie sich ein ID – direktes Skript

**Parameter und Ablauf:**

- 1445 und 1690 sind Beispiele für die X/Y der Welt: Ersetzen Sie sie durch Ihre Zelle. id speichert ein serial; HEX gibt es hexadezimal aus. != 0 prüft, ob ein Ergebnis vorhanden ist, nicht die Menge.

```csharp
var id = UO.FindAtCoord(1445, 1690);
if (Truth(id != 0))
{
    UO.Print(Hex(id));
}
else
{
    UO.Print("No loaded object");
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-findatcoord-2-alle-objekte-auf-einem-zeichenquadrat-anzeigen--skriptfunktion"></a>
#### 2. Alle Objekte auf einem Zeichenquadrat anzeigen – Skriptfunktion

**Parameter und Ablauf:**

- x/y werden aus dem Zeichen gelesen; ids speichert die Liste der aktuellen Suchen. Jede ID repräsentiert ein Objekt, einschließlich des gesamten Stapels. GetType(id) liest graphic/body. Elemente werden nicht ausgewählt oder verwendet.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = UO.GetX("self");
    var y = UO.GetY("self");
    UO.FindAtCoord(x, y);
    var ids = UO.GetFoundItems();
    foreach (var id in ids)
    {
        UO.Print(Hex(id) + " type=" + Hex(UO.GetType(id)));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="entry-api-uo-findatcoord-3-vollständige-funktion-countgraphicat--skriptklasse"></a>
#### 3. Vollständige Funktion CountGraphicAt – Skriptklasse

**Parameter und Ablauf:**

- CountGraphicAt(x, y, graphic) sucht einmal nach einer Zelle, iteriert durch die gespeicherten ID und zählt Objekte mit den gewünschten Grafiken. graphic=0x0EED – Gold. Es wird die Anzahl der Objekte/Stapel zurückgegeben, nicht die Summe der Einsen und nicht true/false; Ein Stapel ergibt einen. Die Funktion ist nach Main vollständig definiert.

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
        var count = CountGraphicAt(1445, 1690, 0x0EED);
        UO.Print("Objects/stacks: " + Convert.ToString(count));
        return null;
    }

    dynamic CountGraphicAt(dynamic x, dynamic y, dynamic graphic)
    {
        UO.FindAtCoord(x, y);
        var ids = UO.GetFoundItems();
        var count = 0;
        foreach (var id in ids)
        {
            if (Truth(UO.GetType(id) == graphic))
            {
                count += 1;
            }
        }

        return count;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-findatcoord-implementierung-des-befehls"></a>
### Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="entry-api-uo-findatcoord-uofindatcoordx-y--uofindatcoordanyany"></a>
#### `UO.FindAtCoord(x, y)` — `UO.FindAtCoord(Any,Any)`

**Parameter:** `x` (Any), `y` (Any)

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-ec71b0cf54547db2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindAtCoord`](DE-Runtime-Helpers-4#helper-43e7c07e39ca820d): `bridge.FindAtCoord(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "findatcoord": return new InjectionValue(bridge.FindAtCoord(Arg(0), Arg(1)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


