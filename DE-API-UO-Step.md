[Українська](API-UO-Step) · [Русский](RU-API-UO-Step) · [English](EN-API-UO-Step) · [Deutsch](DE-API-UO-Step) · [Français](FR-API-UO-Step) · [Italiano](IT-API-UO-Step) · [Español](ES-API-UO-Step) · [繁體中文](ZH-TW-API-UO-Step) · [日本語](JA-API-UO-Step) · [한국어](KO-API-UO-Step)

# UO.Step

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.Step(object? arg0, object? arg1);
```

Fordert einen einzelnen Schritt/eine einzelne Drehung an und wartet, wenn ein Schritt gesendet wurde, auf die Serverbestätigung.

## Parameter

- `Direction` – Richtung 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Die Implementierung wendet ein bitweises &7; Verwenden Sie zur Verdeutlichung 0..7.
- `Running` – true/1 – Anforderung ausführen, false/0 – Schritt. Es bestehen weiterhin Verzögerungen bei der Serverbewegung. Es ist kein Geschwindigkeitsmultiplikator.

## Rückgabewert

int: 7 — der Schritt wird bestätigt oder es wird nur eine Drehung ausgeführt; 5 – der Server hat den Schritt abgelehnt; 4 – Zeitüberschreitung bei der Bestätigung (bis zu 10000 ms); 3 – Schritt vom Kunden blockiert; 2 – Warteschlange ist voll; 0 – allgemeiner Ausfall, Abschaltung oder unzureichende Ausdauer. Es ist nicht true/false: Beispielsweise bedeutet der Code ungleich Null 5 einen Fehler.

## Verhalten

- Ein Team kann den Charakter zuerst rotieren; Dies bedeutet nicht unbedingt, dass man auf das nächste Feld wechselt.
- moveCheckStamina, moveExitOnDisconnect und moveOpenDoor werden berücksichtigt. Serververbot und lokales Verbot sind unterschiedlich.
- Wiederholen Sie den Befehl nicht in einer Schleife, ohne das Ergebnis zu analysieren und UO.Wait: Die Bewegungswarteschlange und die Servergeschwindigkeit sind begrenzt.
- QueueStep im Spielstream überprüft den Spieler, die Verbindung, die Richtung, die Warteschlange, das Tempo und den lokalen Verkehr. Vor Player.Walk zeichnet jeder Aufruf separat die Bestätigungs-/Verweigerungsgenerationen seiner Sequenz und Walker auf; gibt dann das Ergebnis zusammen mit diesem Schnappschuss zurück. Step und ausstehendes StepControlled prüfen nur dieses gespeicherte Paar, nicht die gemeinsamen Felder der nächsten Anfrage; Der Ersatzspieler/Walker beendet das Warten mit einer generellen Ablehnung. Die Bestätigung eines anderen regulären Befehls bestätigt diesen Schritt nicht. Drehung ohne Bewegung bleibt ein gesonderter Fall.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Step East – Direktes Skript

**Parameter und Ablauf:**

- Direction=2 – E, Laufen=false – Schritt.
- Der genaue Code 7 wird überprüft; Um die Bewegung zu bestätigen, vergleichen Sie X/Y vorher und nachher.

```csharp
var result = UO.Step(2, false);
if (Truth(result == 7))
{
    UO.Print("Step accepted or turn completed");
}
else
{
    UO.Print("Movement status: " + Convert.ToString(result));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Unterscheidung zwischen Rotation und Übersetzung – Skriptfunktion

**Parameter und Ablauf:**

- Direction=0 - N. Koordinaten werden vor und nach dem Anruf gelesen.
- Bei Drehung oder Ausfall ist eine unveränderte Position möglich, daher ist das Ergebnis separat erforderlich.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var result = UO.Step(0, false);
    if (Truth(UO.GetX() == x) && Truth(UO.GetY() == y))
    {
        UO.Print("Position unchanged; status=" + Convert.ToString(result));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Serverfehler beim Ausführen behandeln – Skriptklasse

**Parameter und Ablauf:**

- Direction=4 — S, Running=true.
- Code 5 – Serverfehler. UO.Wait=250 ms gibt eine Pause für das Skript an und garantiert nicht, dass der nächste Versuch erfolgreich ist.

## Standardfahrgeschwindigkeit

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
        var result = UO.Step(4, true);
        if (Truth(result == 5))
        {
            UO.Print("Server denied the step");
            await Delay(250);
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
