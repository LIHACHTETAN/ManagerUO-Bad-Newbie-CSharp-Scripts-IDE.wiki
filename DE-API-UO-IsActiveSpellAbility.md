[Українська](API-UO-IsActiveSpellAbility) · [Русский](RU-API-UO-IsActiveSpellAbility) · [English](EN-API-UO-IsActiveSpellAbility) · [Deutsch](DE-API-UO-IsActiveSpellAbility) · [Français](FR-API-UO-IsActiveSpellAbility) · [Italiano](IT-API-UO-IsActiveSpellAbility) · [Español](ES-API-UO-IsActiveSpellAbility) · [繁體中文](ZH-TW-API-UO-IsActiveSpellAbility) · [日本語](JA-API-UO-IsActiveSpellAbility) · [한국어](KO-API-UO-IsActiveSpellAbility)

# UO.IsActiveSpellAbility

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.IsActiveSpellAbility(object? arg0);
```

Überprüft, ob der Server den aktiven Status der ausgewählten Fähigkeit/des ausgewählten Zaubers gemeldet hat. Nützlich vor der Reaktivierung einer kanalisierten Fähigkeit. Es schaltet nichts ein, wirkt nicht und wählt kein Ziel aus.

## Parameter

- `SpellName` – Der einzige erforderliche Parameter: ein englischer Name aus dem Zauberkatalog oder das ganze ID. „Selbstvertrauen“ und 402 stehen beispielsweise für denselben Bushido-Zauber. Der Fall ist nicht wichtig; Unterstriche im Namen werden durch Leerzeichen ersetzt. Auch der Zahlenstrahl wird erkannt. Übergeben Sie nicht den Charakter ID, die Gegenstands- oder Fertigkeitsnummer type.

## Rückgabewert

int: 1 – der Server hat den aktiven Status dieses ID gemeldet; 0 – es gibt derzeit keinen solchen aktiven Zustand. Überprüfen Sie in C# das numerische Ergebnis: if (UO.IsActiveSpellAbility(402) != 0) { ... }. Dies ist ein logisches Zeichen, nicht die Anzahl, Zeit oder das Ergebnis des letzten Wurfs. Unbekannter Name, ID außerhalb von 1…65535 und kein resultierender Zustand ergeben auch 0.

## Verhalten

- Die Liste aktualisiert das Serverpaket 0xBF/0x25: Durch Aktivieren wird ID hinzugefügt, durch Deaktivieren wird es entfernt. Funktioniert ohne Grafikfenster und ohne Zaubertaste auf dem Bildschirm. Das Schließen eines Fensters speichert den Zustand; Durch das Unterbrechen der Verbindung wird die Verbindung gelöscht. Die Antwort auf 0 beweist nicht, dass der Charakter nicht in der Lage ist, den Zauber zu wirken. Der Server sollte diesen Status senden; Dies ist keine universelle Prüfung für alle Buffs. Für sofortige Heilung/Rückruf bestätigt ein solches Beispiel keinen erfolgreichen Zauber. Die Dauer des Zaubers, das verbleibende Mana, die Verfügbarkeit und der Erfolg werden durch diesen Befehl nicht bestimmt.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Statusprüfung mit ID – Direktskript

**Parameter und Ablauf:**

- 402 - ID Selbstvertrauen. Die aktive Variable enthält entweder 1 oder 0; true entspricht hier 1. Die Nachricht beschreibt den empfangenen Status, nicht das Ergebnis des Umwandlungsversuchs.

```csharp
var active = UO.IsActiveSpellAbility(402);
if (Truth(Truth(active) == true))
{
    UO.Print("Confidence is active");
}
else
{
    UO.Print("No active Confidence state received");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Aktive Fähigkeit nicht wiederholen – Skriptfunktion

**Parameter und Ablauf:**

- „Selbstvertrauen“ – das gleiche ID 402. Cast akzeptiert nur den Namen. Die Anfrage wird einmal gesendet, wenn kein aktiver Status vorliegt; Es ist keine Garantie für den Erfolg auf dem Server. Führen Sie dieses Snippet nicht in einer schnellen Schleife aus. Die Serverantwort kann verzögert sein.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsActiveSpellAbility("Confidence") == 0))
    {
        UO.Cast("Confidence");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Warten auf Bestätigung mit Limit – Skriptklasse

**Parameter und Ablauf:**

- buchstabieren – Name oder ID; erwartet – true zum Aktivieren, false zum Deaktivieren; timeoutMs – Wartelimit in Millisekunden. Main wartet bis 500 ms mit Prüfungen alle 25 ms und führt nichts aus. Die Funktion gibt true zurück, wenn eine Übereinstimmung vorliegt, andernfalls false. Dies ist eine begrenzte Erwartung eines lokalen Staates und kein Beweis für den Grund für seine Änderung. Die tatsächliche Zeit kann sich erhöhen, wenn das Skript angehalten oder unter Last ist.

## Zauber / Zauber

[Zauber/Zauber](DE-Spell-Catalog)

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
        if (Truth(WaitAbilityState("Confidence", true, 500)))
        {
            UO.Print("Active state received");
        }
        else
        {
            UO.Print("No active state before timeout");
        }

        return null;
    }

    dynamic WaitAbilityState(dynamic spell, dynamic expected, dynamic timeoutMs)
    {
        var elapsed = 0;
        while (Truth(elapsed < timeoutMs))
        {
            if (Truth((UO.IsActiveSpellAbility(spell) == 1) == expected))
            {
                return true;
            }

            UO.Wait(25);
            elapsed = elapsed + 25;
        }

        return Truth((UO.IsActiveSpellAbility(spell) == 1) == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
