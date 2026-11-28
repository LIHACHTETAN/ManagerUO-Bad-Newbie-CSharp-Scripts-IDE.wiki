[Українська](API-UO-Connected) · [Русский](RU-API-UO-Connected) · [English](EN-API-UO-Connected) · [Deutsch](DE-API-UO-Connected) · [Français](FR-API-UO-Connected) · [Italiano](IT-API-UO-Connected) · [Español](ES-API-UO-Connected) · [繁體中文](ZH-TW-API-UO-Connected) · [日本語](JA-API-UO-Connected) · [한국어](KO-API-UO-Connected)

# UO.Connected

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.Connected();
```

Überprüft, ob sich die aktuelle Sitzung in der Spielwelt befindet und ob ihre Spielverbindung geöffnet ist. Verwenden Sie es vor einer Charakteraktion oder während Sie auf den Eintritt warten.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int. 1 - es gibt gleichzeitig einen Spieler, eine geladene Karte und einen aktiven Spielsockel; sonst 0. Ein geöffnetes Client-Fenster, eine Zeichenliste oder eine TCP-Verbindung in der Anmeldephase bedeuten nicht 1. Numerisches Flag int: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt). Dies ist ein numerisches Flag: in C# Ergebnis prüfen != 0 oder Ergebnis == 0. Direkter Vergleich von int mit true/false und if (Ergebnis) ist nicht zulässig.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

## Verhalten

- Es gibt keine Parameter: serial, type, Charaktername und IP können nicht übertragen werden. UO.Online(), UO.Connected() und UO.IsOnline() überprüfen dasselbe. Dies ist der Status des jeweiligen Sitzungseigentümers, nicht eines anderen Managerprofils.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.
- UO.Wait dauert Millisekunden. Automatische Pause bei Verbindungsverlust und manuelle Pause verzögern die Ausführung von Beispielen: Die Timeout-Prüfung wird erst fortgesetzt, nachdem die Pause entfernt wurde. Diese Befehle heben die Pause nicht auf und aktivieren keine automatische Wiederherstellung der Verbindung.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
object? result = UO.Connected();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1. Führe die Spielfertigkeit nicht offline aus – direktes Skript

**Parameter und Ablauf:**

- false entspricht 0. Return beendet Main zu UseSkill. Verstecken ist der einzige Parameter von UseSkill, dem Namen der Fertigkeit. Bei 1 fordert das Skript nur zur Nutzung des Skills auf; Das Ergebnis hängt vom Status des Charakters und des Servers ab.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

```csharp
if (Truth(Truth(UO.Connected()) == false))
{
    return null;
}
UO.UseSkill("Hiding");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Verbindung anfordern, wenn keine Verbindung besteht – Skriptfunktion

**Parameter und Ablauf:**

- Beim Vergleich mit 0 wird die aktuelle Verbindung überprüft, nicht die Einstellung für die automatische Wiederverbindung. Connect ohne Argumente verwendet die gespeicherten Einstellungen und wartet nicht, bis die Anmeldung abgeschlossen ist. Das Wiederholen eines Befehls während einer bereits gestarteten Anmeldung sollte keine zweite Sitzung erzeugen.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected() == 0))
    {
        UO.Connect();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Warten Sie, bis die Welt mit Zeitlimit bereit ist – Szenarioklasse

**Parameter und Ablauf:**

- WaitForWorld(timeoutMs) ist eine vollständig angezeigte benutzerdefinierte Funktion, kein integrierter Befehl. 5000 – Budget in ms, UO.Wait(50) – Prüfintervall. Ein negativer Wert ergibt false; 0 erlaubt nur eine vorgefertigte Welt. Timer misst Sekunden, daher wird die Differenz mit 1000 multipliziert. Autopause muss vorher ausgeschaltet werden, andernfalls wird Main beendet. Die Funktion ruft Connect nicht auf und bricht die gestartete Eingabe nicht ab, wenn die Zeit abgelaufen ist.
- Der Befehl liest nur den lokalen Status. Es sendet keinen Ping, stellt keine Verbindung her, pausiert nicht und prüft nicht die Verfügbarkeit des Internets. Nach dem Lesen kann sich der Zusammenhang ändern; 1 garantiert nicht den Erfolg der nächsten Aktion.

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
        if (Truth(UO.GetPauseScriptOnDisconnectStatus()))
        {
            return null;
        }

        if (Truth(await WaitForWorld(5000)))
        {
            UO.UseSkill("Hiding");
        }

        return null;
    }

    async Task<dynamic> WaitForWorld(dynamic timeoutMs)
    {
        if (Truth(timeoutMs < 0))
        {
            return false;
        }

        var started = Environment.TickCount;
        while (!(Truth(UO.Connected())))
        {
            if (Truth((Environment.TickCount - started) * 1000.0 >= timeoutMs))
            {
                return false;
            }

            await Delay(50);
        }

        return true;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

### `UO.Connected()` — `UO.Connected()`

**Parameter:** Keine Parameter.

**Ergebnis:** `dynamic` / `Any`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-ecffddb947da13f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsOnline`](DE-Runtime-Helpers-C#helper-c5014b34d35385e7): `bridge.IsOnline()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "connected": return new InjectionValue(bridge.IsOnline());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
