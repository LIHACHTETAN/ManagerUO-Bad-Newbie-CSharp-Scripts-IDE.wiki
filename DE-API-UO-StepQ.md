[Українська](API-UO-StepQ) · [Русский](RU-API-UO-StepQ) · [English](EN-API-UO-StepQ) · [Deutsch](DE-API-UO-StepQ) · [Français](FR-API-UO-StepQ) · [Italiano](IT-API-UO-StepQ) · [Español](ES-API-UO-StepQ) · [繁體中文](ZH-TW-API-UO-StepQ) · [日本語](JA-API-UO-StepQ) · [한국어](KO-API-UO-StepQ)

# UO.StepQ

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.StepQ(object? arg0, object? arg1);
int UO.StepQ(object? arg0, object? arg1, object? arg2);
int UO.StepQ(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.StepQ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Fordert einen Schritt durch die Warteschlange an; Das zusätzliche Formular wartet möglicherweise darauf, dass die Warteschlange frei wird und bestätigt wird.

## Parameter

- `direction` – Richtung 0=N, 1=NE, 2=E, 3=SE, 4=S, 5=SW, 6=W, 7=NW. Die Implementierung wendet ein bitweises &7; Verwenden Sie zur Verdeutlichung 0..7.
- `run` – true/1 – Anforderung ausführen, false/0 – Schritt. Es bestehen weiterhin Verzögerungen bei der Serverbewegung. Es ist kein Geschwindigkeitsmultiplikator.
- `timeout` – Optionale Warteschlangenwartezeit in ms. 0/negativ wartet nicht auf Freigabe; mit waitForAck=true und Timeout=0 wird eine Bestätigung vor 10000 ms erwartet. Ist der Wert positiv, erhält das Warten auf die Bestätigung einen separaten Zeitraum gleicher Dauer.
- `queue` – Optionales Flag, Standard true. false sendet forcePacket, wenn ein Schritt angefordert wird; setzt Servereinschränkungen nicht außer Kraft und löscht nicht die angesammelte Warteschlange.
- `waitForAck` - false/absent – ​​gibt das Ergebnis der Anweisung sofort zurück. true – Warten Sie für den gesendeten Schritt auf die Bestätigung/Ablehnung.

## Rückgabewert

int ohne waitForAck: 0..255 — Reihenfolge der gesendeten Anfrage, einschließlich gültigem 0; 256 – nur drehen; -2 – Hindernis beim Kunden; -1 – allgemeiner Fehler/volle Warteschlange/Herunterfahren/Ausdauer. Mit waitForAck=true: 7 – Bestätigung, 5 – Serverausfall, 4 – Timeout; -1/-2/256 behalten die bisherige Bedeutung. Die Zahl 7 im Formular ohne Wartezeit ist eine Sequenz, keine Bestätigung. Überprüfen Sie bestimmte numerische Codes. wenn (Ergebnis) für int in C# ungültig ist.

## Verhalten

- Ein Team kann den Charakter zuerst rotieren; Dies bedeutet nicht unbedingt, dass man auf das nächste Feld wechselt.
- moveCheckStamina, moveExitOnDisconnect und moveOpenDoor werden berücksichtigt. Serververbot und lokales Verbot sind unterschiedlich.
- Wiederholen Sie den Befehl nicht in einer Schleife, ohne das Ergebnis zu analysieren und UO.Wait: Die Bewegungswarteschlange und die Servergeschwindigkeit sind begrenzt.
- Ohne zu warten, bestätigt der Befehl die Positionsänderung nicht. LastStepQUsedDoor zeigt einen Versuch an, die Tür zu öffnen, nicht das Ergebnis des Schrittes.
- QueueStep im Spielstream überprüft den Spieler, die Verbindung, die Richtung, die Warteschlange, das Tempo und den lokalen Verkehr. Vor Player.Walk zeichnet jeder Aufruf separat die Bestätigungs-/Verweigerungsgenerationen seiner Sequenz und Walker auf; gibt dann das Ergebnis zusammen mit diesem Schnappschuss zurück. Step und ausstehendes StepControlled prüfen nur dieses gespeicherte Paar, nicht die gemeinsamen Felder der nächsten Anfrage; Der Ersatzspieler/Walker beendet das Warten mit einer generellen Ablehnung. Die Bestätigung eines anderen regulären Befehls bestätigt diesen Schritt nicht. Drehung ohne Bewegung bleibt ein gesonderter Fall.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Erhalten Sie die Sequenz ohne Wartezeit – direktes Skript

**Parameter und Ablauf:**

- Direction=2 — E, run=false. Zwei Argumente bedeuten normale Einstellung, ohne auf Bestätigung zu warten.
- sequence=0 ist ein gültiger Staging-Erfolg; sequence=256 bedeutet Rotation.

```csharp
var sequence = UO.StepQ(2, false);
if (Truth(sequence >= 0) && Truth(sequence <= 255))
{
    UO.Print("Queued sequence: " + Convert.ToString(sequence));
}
else
{
    UO.Print("Queue status: " + Convert.ToString(sequence));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Auf Bestätigung warten – Skriptfunktion

**Parameter und Ablauf:**

- direction=4 — S, run=true, timeout=1500 MS. queue=true waitForAck=true.
- Das Warten auf einen Sitzplatz und die anschließende Bestätigung können bis zu zwei 1500 ms-Intervalle dauern. 256 erfordert eine gesonderte Betrachtung der Rotation.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = UO.StepQ(4, true, 1500, true, true);
    if (Truth(status == 7))
    {
        UO.Print("Server confirmed");
    }
    else
    {
        UO.Print("Step status: " + Convert.ToString(status));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Lokale Wand separat verarbeiten – Skriptklasse

**Parameter und Ablauf:**

- Direction=6 — W, run=false; timeout=0 wartet nicht in der Schlange; queue=false Anfragen forcePacket, waitForAck=false.
- ForcePacket berechtigt nicht, durch die Wand zu gehen. Berechnen Sie für -2 eine andere Route, anstatt erneut an dieselbe Zelle zu senden.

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
        var status = UO.StepQ(6, false, 0, false, false);
        if (Truth(status == -2))
        {
            UO.Print("Local obstacle; calculate another route");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
