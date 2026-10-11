[Українська](API-UO-CloseClientUIWindow) · [Русский](RU-API-UO-CloseClientUIWindow) · [English](EN-API-UO-CloseClientUIWindow) · [Deutsch](DE-API-UO-CloseClientUIWindow) · [Français](FR-API-UO-CloseClientUIWindow) · [Italiano](IT-API-UO-CloseClientUIWindow) · [Español](ES-API-UO-CloseClientUIWindow) · [繁體中文](ZH-TW-API-UO-CloseClientUIWindow) · [日本語](JA-API-UO-CloseClientUIWindow) · [한국어](KO-API-UO-CloseClientUIWindow)

# UO.CloseClientUIWindow

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.CloseClientUIWindow(object? arg0, object? arg1);
```

Schließt das lokale Clientfenster des angegebenen Typs für ein bestimmtes Objekt. Sie können beispielsweise die Papierpuppe des Charakters, seinen Status oder das Rucksackfenster entfernen. Der Befehl schließt den Spielclient nicht und reagiert nicht auf Server-Gump-Schaltflächen.

## Parameter

- `UIWindowType` – Obligatorischer numerischer Fenstercode: 0 – Paperdoll (Ausrüstung), 1 – Charakterstatus, 2 – Profil, 3 – Container. Dies ist eine separate Liste mit vier Codes, nicht graphic/type Body und nicht ID Server Gump. Andere Nummern finden das Fenster nicht.
- `ID` – Seriennummer des Objekts, zu dem das Fenster gehört: self/serial Zeichen für die Typen 0..2, backpack/serial Container für den Typ 3. Akzeptiert eine Zahl, eine Hexadezimalzeichenfolge oder einen auflösbaren Objektalias. Dies ist nicht die Fensternummer in der Liste InfoGumps. Ein unbekannter Objektalias wird in 0 umgewandelt.

## Rückgabewert

void – kein Wert. Der Aufruf wird in eine separate Zeile geschrieben, ohne var result = und ohne if UO.CloseClientUIWindow(...). Wenn kein passendes offenes Fenster vorhanden ist, passiert nichts; Der Befehl gibt nicht true/false zurück.

## Verhalten

- Beide Parameter sind erforderlich. Es werden sowohl die Fensterklasse als auch LocalSerial verglichen. Das Aufrufen mit (3, self) bedeutet nicht Rucksack: Der Rucksack erfordert backpack.
- Bypass betrifft offene, noch nicht zerstörte Fenster dieses Typs/serial; Alle passenden Fenster im Spielthread werden geschlossen. Die restlichen Fenster bleiben geöffnet.
- Die Schnittstelle wird geschlossen, Gegenstände werden nicht aus dem Container entfernt und der Charakter verschwindet nicht aus der Welt. Man kann es getrost wiederholen: Wenn das Fenster bereits geschlossen ist, gibt es keine Übereinstimmung.
- Für serverseitige Dialoge studieren Sie [UO.CloseSimpleGump](DE-API-UO-CloseSimpleGump) und [UO.NumGumpButton](DE-API-UO-NumGumpButton); die Codes 0..3 dieses Befehls gelten dort nicht.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Entfernen Sie Ihre Papierpuppe – direktes Skript

**Parameter und Ablauf:**

- Nur das Fenster für die Ausrüstung deines Charakters schließt sich; Sein Status, sein Profil und sein Rucksack bleiben separate Fenster.

```csharp
UO.CloseClientUIWindow(0, "self");
```

### 2. Schließen Sie das Rucksackfenster, nachdem Sie mit Dingen gearbeitet haben – Skriptfunktion

**Parameter und Ablauf:**

- Wenn der Rucksack nicht geöffnet wurde, ändert die Aktion nichts. Dieser Befehl verschiebt keine Elemente und gibt kein Ergebnis zurück.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Entfernen Sie den Status und das Profil der ausgewählten Charakter-Szenarioklasse

**Parameter und Ablauf:**

- 1 – Status, 2 – Profil. Die ID ist serial des ausgewählten mobile. ASC(text,0) analysiert hier die Zeichenfolge serial in eine Zahl mit einem Ersatz 0. Das Benutzerverfahren verspricht nichts über das Vorhandensein eines Fensters; beide Anrufe haben Unit.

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
