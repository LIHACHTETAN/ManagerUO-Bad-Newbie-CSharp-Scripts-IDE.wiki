[Українська](API-UO-Attack) · [Русский](RU-API-UO-Attack) · [English](EN-API-UO-Attack) · [Deutsch](DE-API-UO-Attack) · [Français](FR-API-UO-Attack) · [Italiano](IT-API-UO-Attack) · [Español](ES-API-UO-Attack) · [繁體中文](ZH-TW-API-UO-Attack) · [日本語](JA-API-UO-Attack) · [한국어](KO-API-UO-Attack)

# UO.Attack

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Attack(object? arg0);
```

Leitet eine Angriffsanforderung an einen bestimmten serial. Geeignet, wenn das Ziel bereits vom Benutzer ausgewählt oder von einem anderen Team gefunden wurde; Eine eigenständige Suche nach Kleidung/Entfernung gibt es hier nicht.

## Parameter

- `id` – Seriell mobile: int, Dezimal-/Hex-Zeichenfolge oder auflösbarer Objektname (zum Beispiel lasttarget oder Name AddObject). Nicht graphic/type oder Klassenname. Erforderliches Argument; 0 ist kein Befehl, den Kampf zu beenden. Um ein Ziel ohne ID auszuwählen, verwenden Sie die Suche oder das Spielziel.
- `ObjID` – Seriell mobile: int, Dezimal-/Hex-Zeichenfolge oder auflösbarer Objektname (zum Beispiel lasttarget oder Name AddObject). Nicht graphic/type oder Klassenname. Erforderliches Argument; 0 ist kein Befehl, den Kampf zu beenden. Um ein Ziel ohne ID auszuwählen, verwenden Sie die Suche oder das Spielziel.

## Rückgabewert

void – kein Wert. Schreiben Sie UO.Attack(enemy) in eine separate Zeile, nicht var result=UO.Attack(...). Das Beenden eines Anrufs stellt keine Bestätigung eines Treffers, einer Beschädigung oder einer Serverakzeptanz dar.

## Verhalten

- Die Herausforderung selbst wirft keine toten, entfernten, self, Verbündeten, leeren serial oder Gegenstände zurück. Überprüfen Sie das ausgewählte Ziel. vorzugsweise gefiltert mobile aus GetMobiles/FindMan.
- Es wird der Standard GameActions.Attack verwendet: Die Frage nach einem kriminellen Angriff mit EnabledCriminalActionQuery ist möglich. Im normalen Verlauf werden LastAttack/NewTargetSystemSerial aktualisiert und ein Angriffsanforderungspaket gesendet.
- Der Befehl aktiviert WarMode nicht, führt keinen Maus-Doppelklick aus, berechnet keine Route und startet keine Schleife wiederholter Angriffe. Kampfmodus und weiterer Kampf hängen vom Server ab.
- Bei einer Zeichenfolge mit einem unbekannten Objektnamen kann ein Auflösungsfehler auftreten. Das Testen von Exists beweist die Anwesenheit eines Objekts, aber nicht, dass es sich um mobile handelt; GetMobiles wird von Mobiltelefonen vergeben.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Greifen Sie nach der Überprüfung das zuletzt ausgewählte Live-Ziel an – direktes Skript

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

### 2. Finden Sie zuerst den Feind und greifen Sie dann an, wenn die Höhe verfügbar ist – Skriptfunktion

**Parameter und Ablauf:**

- FindMan gibt serial zurück und greift nicht an. Die IsDead-Prüfung wird separat hinzugefügt, da FindMan kein aliveOnly hat.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

### 3. Nächstes Ziel mit separater Geometrieprüfung – Szenarioklasse

**Parameter und Ablauf:**

- GetMobiles ist bereits „nearest=true“ geordnet. Befindet sich vor dem ersten Ziel eine Wand, wird das nächste überprüft; Das Vorhandensein von visibleOnly allein ersetzt CheckLOS nicht. Die Serverüberprüfung kann variieren.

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
