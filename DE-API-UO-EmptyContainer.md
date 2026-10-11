[Українська](API-UO-EmptyContainer) · [Русский](RU-API-UO-EmptyContainer) · [English](EN-API-UO-EmptyContainer) · [Deutsch](DE-API-UO-EmptyContainer) · [Français](FR-API-UO-EmptyContainer) · [Italiano](IT-API-UO-EmptyContainer) · [Español](ES-API-UO-EmptyContainer) · [繁體中文](ZH-TW-API-UO-EmptyContainer) · [日本語](JA-API-UO-EmptyContainer) · [한국어](KO-API-UO-EmptyContainer)

# UO.EmptyContainer

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.EmptyContainer(object? arg0);
int UO.EmptyContainer(object? arg0, object? arg1);
int UO.EmptyContainer(object? arg0, object? arg1, object? arg2);
```

Überträgt den gesamten direkten Inhalt einer Truhe, Tasche oder Leiche in den angegebenen Behälter. Der erste Parameter ist immer die Verzögerung in Millisekunden. Wenn keine Quelle angegeben ist, wird ein lokaler Bereich angezeigt: Wählen Sie den Quellcontainer aus. Das Standardziel ist der Rucksack des aktuellen Charakters.

## Parameter

- `delay` – Erster erforderlicher Parameter: Verzögerung zwischen Übertragungen, in Millisekunden. Zum Beispiel 350 - 0,35 Sekunden. Es werden ganzzahlige Werte verwendet; negative werden auf 0 reduziert. GrabDelay wird dieser Verzögerung nicht separat hinzugefügt. Die letzte Pause wird gespeichert, damit die nächste Zeile die letzte Anfrage nicht überholt.
- `source` – Zweiter optionaler Parameter: serial des Quellcontainers, eine numerische/hexadezimale Zeichenfolge oder ein gespeicherter Objektname. lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my werden unterstützt. Wenn der Parameter fehlt oder gleich 0 ist, erscheint ein Fadenkreuz. Wählen Sie einen Containergegenstand oder eine Leiche aus; Esc bricht die Aktion ab.
- `destination` – Der dritte optionale Parameter ist serial oder der gespeicherte Name des Zielcontainers. backpack/self/my wähle den Rucksack des Charakters aus. receiving/catchbag wählen Sie den installierten SetCatchBag Container (oder Rucksack, falls nicht installiert) aus. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sind gültig, wenn sie in einen zugänglichen Container aufgelöst werden. Ein unbekannter oder nicht festgelegter Alias ​​führt zu einem Fehler. Wenn der Parameter nicht angegeben ist, wird der Rucksack verwendet. Die Containereinstellung receiving ändert diese Auswahl nicht. Das Ziel muss vorhanden sein und sich von der Quelle unterscheiden. Ground/0 ist hier kein gültiger Zielcontainer.

## Rückgabewert

int: 1 wenn die Quelle nicht leer war und für jedes ausgewählte direkte Element eine Übertragungsanforderung gesendet werden konnte; 0 wenn die Quelle leer ist, der Bereich abgebrochen ist, das Ziel falsch ist, das Download-Timeout oder ein teilweiser/vollständiger Sendefehler vorliegt. Dies ist das Ergebnis von Client-Anfragen und keine Garantie für eine vom Server bestätigte Entleerung.

## Verhalten

- Genaue Formen: EmptyContainer(Verzögerung), EmptyContainer(Verzögerung, Quelle), EmptyContainer(Verzögerung, Quelle, Ziel). Im Spielchat mit dem Standardpräfix: ,emptycontainer 350; aus dem Skript: UO.EmptyContainer(350).
- Beim Zielen wartet der Befehl auf Auswahl, Abbruch oder Notstopp. Der Client aktualisiert weiterhin das Image und das Netzwerk. Esc sendet keine Überträge, verwendet nicht das alte Objekt und gibt 0 zurück. Wenn diese Auswahl durch eine andere Sehenswürdigkeit ersetzt wird, wird die Aktion ebenfalls abgebrochen.
- Wenn der Inhalt noch nicht heruntergeladen wurde, öffnet der Client die Quelle und wartet bis 3000 ms auf die Antwort des Servers. Inhalte, die dem Client verborgen bleiben, können nicht ohne Einholung der Serverdaten übertragen werden. Eine unzugängliche/zu weit entfernte Truhe oder ein Serververbot führt eher zu einem Fehler als zur Auswahl eines anderen Containers.
- Nach Erhalt der Daten wird eine Liste der direkten Artikel erstellt. Jeder Stapel wird vollständig migriert, mit jeweils einer Erfassungs- und Rücksetzanforderung. Die beiliegende Tasche wird komplett getragen; Der Inhalt wird nicht separat durchsucht. Später hinzugefügte neue Elemente werden nicht in die aktuelle Liste aufgenommen.
- Vor jeder Anfrage wird erneut überprüft, ob sich der Artikel noch im Originalbehälter befindet. Sie können einen Container nicht in sich selbst oder in seinem eigenen untergeordneten Element verschachteln. Wenn der Cursor von einem anderen Element belegt ist, wird er durch den Befehl nicht in Ihrem Namen zurückgesetzt.
- Ein fehlender Zielbehälter wird nicht durch einen Rucksack ersetzt. Ein Ergebnis von 1 bedeutet nicht, dass der Server alle Aktionen akzeptiert hat: Überprüfen Sie ggf. den Inhalt nach der Aktualisierung des Servers. Ein Notstopp unterbricht das Warten; Bereits gesendete Aktionen werden nicht zurückgesetzt.
- Ein unbekannter gespeicherter Name oder ein ungültiges Argumentformat führt zu einem API-Fehler und nicht zu einer 0-Rückgabe. Unterscheiden Sie dies von einem gültigen serial fehlenden Objekt: Dafür gibt die Operation 0 zurück.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Wählen Sie eine Truhe oder Leiche mit einem Visier aus und übertragen Sie sie in den Rucksack – direktes Skript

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

### 2. Von einer berühmten Truhe bis zu einem Rucksack ohne Zielfernrohr – Skriptfunktion

**Parameter und Ablauf:**

- Verzögerung=350; Quelle ist das tatsächliche serial der Brust, ersetzen Sie das ungefähre ID durch Ihr eigenes. Der Anblick erscheint nicht.
- Der dritte Parameter ist nicht angegeben, daher ist „destination=backpack“. Im Übertrag sind alle Arten von Direktartikeln und Vollstapeln enthalten.
- Print zeigt das Übermittlungsergebnis des Clients an, nicht die Anzahl der Elemente oder die Bestätigung des Servers.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var source = "0x40001234";
    var sent = UO.EmptyContainer(350, source);
    UO.Print("Client request result: " + Convert.ToString(sent));
    return null;
}
```

### 3. Zwischen zwei ausgewählten Containern – Skriptklasse

**Parameter und Ablauf:**

- AddObject mit einem Parameter fordert Sie auf, ein Objekt auszuwählen und speichert seinen Namen. Die beiden Auswahlen werden nacheinander durchgeführt.
- U EmptyContainer delay=350; source=source_bag; ziel=destination_bag. Der dritte Parameter gibt eine bestimmte Tasche anstelle eines Rucksacks an.
- Die Namen müssen sich auf verschiedene Container beziehen. Das gestrichene AddObject entfernt die bisherige Bedeutung seines Namens, sodass die alte Tasche nicht versehentlich verwendet wird.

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

### 4. Vom zuletzt geöffneten Container bis zu einer bestimmten Truhe – direktes Skript

**Parameter und Ablauf:**

- Verzögerung=500 – Halbsekundenintervall. source=lastcontainer – der letzte vom Server in diesem Client geöffnete Container.
- Ziel – explizites ID Ihrer Brust; Beispiel ersetzen. lastcontainer und lastobject haben unterschiedliche Bedeutungen: der zuletzt geöffnete Container und das zuletzt verwendete Objekt.
- Bevor Sie beginnen, stellen Sie sicher, dass die zuletzt geöffnete Quelle diejenige war, die Sie benötigen. Der Carry öffnet seine verschachtelten Taschen nicht rekursiv.

```csharp
var destination = "0x40005678";
UO.EmptyContainer(500, "lastcontainer", destination);
```

### 5. Wählen Sie eine Quelle anhand der Sicht aus, geben Sie das Ziel im Voraus an – Skriptfunktion

**Parameter und Ablauf:**

- Verzögerung=350; source=0 ruft gezielt den Bereich auf, behält aber die Möglichkeit, einen dritten Parameter zu übergeben.
- „destination=storage“ verweist auf eine zuvor gespeicherte Truhe. Sobald Sie eine Quelle auswählen, werden die Inhalte dorthin übertragen.
- Esc gibt „send=0“ ohne Umbruch zurück. Wenn der Speicher unbekannt ist oder nicht vorhanden ist, wird nicht automatisch ein anderer Container ausgewählt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("storage", "0x40005678");
    var sent = UO.EmptyContainer(350, 0, "storage");
    return null;
}
```
