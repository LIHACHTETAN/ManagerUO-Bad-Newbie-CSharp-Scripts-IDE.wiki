# UO.Move

[Українська](UO-Topic-movement#uo-move) · [Русский](RU-UO-Topic-movement#uo-move) · [English](EN-UO-Topic-movement#uo-move) · [Deutsch](DE-UO-Topic-movement#uo-move) · [Français](FR-UO-Topic-movement#uo-move) · [Italiano](IT-UO-Topic-movement#uo-move) · [Español](ES-UO-Topic-movement#uo-move) · [繁體中文](ZH-TW-UO-Topic-movement#uo-move) · [日本語](JA-UO-Topic-movement#uo-move) · [한국어](KO-UO-Topic-movement#uo-move)

<a name="uo-move-c-signaturen"></a>
## C#-Signaturen

```csharp
int UO.Move();
```

Liest die aktuelle Bewegung der Spielfigur auf der Client-Karte.

<a name="uo-move-parameter"></a>
## Parameter

Es gibt keine Parameter.

<a name="uo-move-rückgabewert"></a>
## Rückgabewert

Gibt eine Ganzzahl zurück. `1` steht für einen Schritt zu einem anderen Feld. `0` steht für Stillstand, Drehen auf der Stelle oder Warten auf die Routenberechnung.

Im Skripteditor sind `UO.Move() == 1` und `UO.Move() == true` gleichwertig. Das gilt auch für `UO.Move() == 0` und `UO.Move() == false`.

Das Ergebnis des Befehls ist ein numerisches Flag: 1 bedeutet eine erfüllte Bedingung, 0 bedeutet eine nicht erfüllte Bedingung. Nach var result = command(...) prüfen, ob (result != 0) oder if (result == 0). Speichern Sie das Ergebnis eines Aufrufs: Ein wiederholter Aufruf kann die Aktion erneut ausführen oder den Status lesen, der sich bereits geändert hat.

<a name="uo-move-verhalten"></a>
## Verhalten

- Der Befehl liest nur den Status. Wenn das Ergebnis ungleich Null ist, wird der kompatible Timer TicksAnim aktualisiert. Per Maus/Tasten angeforderte Schritte werden auch gezählt, solange sie in der Warteschlange verbleiben.
- Um die automatische Route zu stoppen, verwenden Sie MoverStop. MoveOff steuert andere Tastaturschritte.

<a name="uo-move-eigenständige-c-skripte"></a>
## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

<a name="uo-move-einfaches-beispiel"></a>
### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Das Ergebnis eines Aufrufs wird im Journal ausgegeben. Zahlen werden nicht in `bool` umgewandelt; bei Arrays wird die Anzahl der Elemente angezeigt.

```csharp
var result = UO.Move();
UO.Print("Move: " + Convert.ToString(result));
```

<a name="uo-move-1-status-anzeigen--direktes-skript"></a>
### 1. Status anzeigen – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente.
- 0 beweist nicht, dass das Ziel erreicht wurde: Die Route hätte abgebrochen werden können.

```csharp
UO.Print("Movement active or queued: " + Convert.ToString(UO.Move()));
```

<a name="uo-move-2-unbedingt-auf-stopp-warten--skriptfunktion"></a>
### 2. Unbedingt auf Stopp warten – Skriptfunktion

**Parameter und Ablauf:**

- 100 wartet über 50 ms und legt den ungefähren Grenzwert von 5 Sekunden fest.
- Durch die Durchführung dieser Prüfung wird die Bewegung selbst nicht gestartet oder gestoppt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var attempts = 0;
    while (Truth(UO.Move()) && Truth(attempts < 100))
    {
        await Delay(50);
        attempts = attempts + 1;
    }

    UO.Print("Still moving: " + Convert.ToString(UO.Move()));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-move-3-aktive-route-stoppen--skriptklasse"></a>
### 3. Aktive Route stoppen – Skriptklasse

**Parameter und Ablauf:**

- Move() prüft auf Aktivität, MoverStop() entfernt die Route.
- Bereits gesendete Pakete können weiterhin vom Server bestätigt werden.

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
        if (Truth(UO.Move()))
        {
            UO.MoverStop();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-move-implementierung-des-befehls"></a>
## Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

<a name="uo-move-uomove--uomove"></a>
### `UO.Move()` — `UO.Move()`

**Parameter:** Keine Parameter.

**Ergebnis:** `int` / `Integer`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.Move`](DE-Runtime-Helpers-1#helper-154b50b709d95991).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Move`](DE-Runtime-Helpers-5#helper-51e2f2df2f86bdb0): `bridge.Move()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](DE-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
public int Move()

        {

            int result = bridge.Move();

            if (result != 0)

                ticksAnim = Timer();

            return result;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-moveoff"></a>
