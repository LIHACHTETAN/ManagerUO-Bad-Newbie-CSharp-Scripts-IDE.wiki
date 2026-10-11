[Українська](API-UO-EquipT) · [Русский](RU-API-UO-EquipT) · [English](EN-API-UO-EquipT) · [Deutsch](DE-API-UO-EquipT) · [Français](FR-API-UO-EquipT) · [Italiano](IT-API-UO-EquipT) · [Español](ES-API-UO-EquipT) · [繁體中文](ZH-TW-API-UO-EquipT) · [日本語](JA-API-UO-EquipT) · [한국어](KO-API-UO-EquipT)

# UO.EquipT

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.EquipT(object? arg0, object? arg1);
```

## Parameter

- `layer` – Ausrüstungsschicht. Die Zeile „Rhand“ ist die rechte Hand (1), „Lhand“ ist die linke Hand (2); eine numerische Zahl ist ebenfalls akzeptabel. Alle erkannten Namen werden in der Layertabelle aufgelistet. Die Zeichenfolge „1“ ersetzt nicht die Zahl 1: Ein unbekannter Zeichenfolgenname verursacht einen Fehler. Wählen Sie die tatsächliche Ebene des Dings selbst aus: Der Befehl ändert seinen gültigen Steckplatz nicht.
- `type` – Ein graphic-Gegenstand, zum Beispiel 0x0F51 – ein Dolch. Es ist nicht serial einer bestimmten Sache und nicht graphic eines Körpers mobile. Eine Zahl oder eine numerische Hexadezimalzeichenfolge. Farbe ist nicht angegeben: Es wird nach jedem hue gesucht; Die Suche umfasst rekursiv die geladenen Unterbehälter des Rucksacks. -1/0xFFFF, da Wildcard-Suchen hier für die Waffenauswahl praktisch nutzlos sind: Das erste, was möglicherweise nicht mit der Ebene übereinstimmt, wird genommen.

## Rückgabewert

void: Dieses C#-Formular gibt keinen Wert zurück. Weisen Sie den Aufruf keiner Variablen zu und verwenden Sie ihn nicht in if. Um die Annahme einer Anfrage mit zwei ganzzahligen Argumenten zu testen, verwenden Sie UO.Equipt. Überprüfen Sie in beiden Fällen die tatsächliche Ausstattung, nachdem der Server über ObjAtLayer und GetType antwortet.

## Verhalten

- Beide Argumente sind erforderlich. Zuerst sucht FindType nach einem Gegenstand im Rucksack, dann prüft Equip dessen Eignung. Die Suche aktualisiert die Gesamtergebnisse FindItem/FindCount/GetFoundItems. Bei mehreren Treffern wird das erste für die Suche geeignete Element ausgewählt; Es gibt keine separate Auswahl für Qualität, hue oder Namen.
- Der Kunde überprüft die tragbare Flagge, die tatsächliche Schicht des Artikels (1..29) und die Fähigkeit, ihn anzuheben. Der Artikel muss geladen sein. Darüber hinaus entscheidet der Server, ob es getragen werden darf; Eine akzeptierte lokale Anfrage ist kein Erfolg.
- Wenn ein Artikel fehlt, zeigt das void-Formular die Meldung „Kein Artikel gefunden“ an; Die numerische Form gibt 0 zurück. Wenn Sie einen bestimmten Artikel nach Farbe/serial auswählen müssen, verwenden Sie separate FindType und Equip. [UO.Equip](DE-API-UO-Equip) nimmt ID des gefundenen Gegenstands.
- Während Sie auf eine Antwort warten, starten Sie nicht gleichzeitig eine weitere Artikelübertragung. Überprüfen Sie die Ebenenänderungen, anstatt die Aktion endlos zu wiederholen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Dolch nach String-Layer-Namen ausrüsten – direktes Skript

**Parameter und Ablauf:**

- Die Rhand-Linie wählt die rechte Ebene aus. Der Dolch muss in einem beladenen Rucksack erreichbar sein. Jede Farbe; die Anzahl der Argumente beträgt immer zwei.

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Fehler im Nummernformular behandeln – Skriptfunktion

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

### 3. Volle Funktion: Anlegen und auf die gewünschte type - Szenarioklasse warten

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
