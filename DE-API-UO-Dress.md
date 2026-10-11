[Українська](API-UO-Dress) · [Русский](RU-API-UO-Dress) · [English](EN-API-UO-Dress) · [Deutsch](DE-API-UO-Dress) · [Français](FR-API-UO-Dress) · [Italiano](IT-API-UO-Dress) · [Español](ES-API-UO-Dress) · [繁體中文](ZH-TW-API-UO-Dress) · [日本語](JA-API-UO-Dress) · [한국어](KO-API-UO-Dress)

# UO.Dress

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Dress(object? arg0);
```

Stellt ein zuvor gespeichertes benanntes Kleidungsset wieder her.

## Parameter

- `name` – String-Name des Sets, z. B. „travel“ oder „battle“. Bei Namen wird die Groß-/Kleinschreibung nicht beachtet. Kleidungsstücke und Waffen werden getrennt aufbewahrt, in beiden ist der gleiche Name erlaubt. Dies ist kein ID-Ding oder Dateiname. Nur SetDress erlaubt das Fehlen eines Namens: Dann wird für DressSavedSet/EquipDressSet ein separater Satz aufgezeichnet.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Ordnen Sie das Ergebnis nicht zu und vergleichen Sie es nicht mit true. Durch das Speichern und Löschen wird der Eintrag verändert, nicht das Gerät.

## Verhalten

- Kleidung: Schichten 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Waffen: nur 1 und 2. Haare, Bart, Rucksack, Tier und Bank sind in diesen Sets nicht enthalten.
- Bestimmte serial bereits geladene Dinge werden in eigenen Ebenen aufgezeichnet. Durch erneutes Speichern desselben Namens wird der Eintrag ersetzt. Auch leere Schichten machen Sinn: Bei der Wiederherstellung wird die entsprechende belegte Schicht in einen eigenen Rucksack freigegeben. Daher entfernt ein gespeicherter, vollständig leerer Satz Dinge aus seinen Ebenen.
- Der Satz wird im Laufzeitzustand gespeichert. Der Aufruf selbst erstellt keine Datei und garantiert nicht, dass der Satz in ein anderes Profil oder eine neue Laufzeit übertragen wird. Speichern Sie zunächst das gewünschte Set im gebrauchten Zustand. Das Laden/Speichern des allgemeinen Zustands des Clients ist ein separater Mechanismus.
- Eine exakte Übereinstimmung zwischen dem aktuellen und dem gespeicherten ID wird übersprungen, ohne erneut verwendet/erhöht zu werden. Ein fehlender Artikel wird nicht durch einen ähnlichen type ersetzt. Das Scheitern einer Operation macht erfolgreiche Operationen nicht zunichte und beeinträchtigt nicht die Versuche anderer; Es gibt kein automatisches Rollback. Benötige Verbindung und geladenes Zeug. Im abgenommenen Zustand kommt ein echter Rucksack zum Einsatz.
- UO.Set("equipfordress", 0) wählt die Aufforderung zur Verwendung des Artikels aus (Anfangsmodus); Wert ungleich Null – Aufnehmen/Ausrüsten. In beiden Modi wird die gewünschte tragbare Schicht überprüft. Ein bereits getragener Artikel kann nicht durch wiederholtes Tragen ausgetauscht werden. DressSpeed ist nach der angenommenen Anfrage gültig, beim Widerruf gilt zusätzlich DropDelay.
- Dress und Arm geben void zurück, auch bei einem Fehler. Die Meldung, dass Anfragen angenommen wurden, bedeutet keine Bestätigung durch den Server. Für eine vom Anziehen abhängige Fortsetzung überprüfen Sie die tatsächlichen Schichten mit begrenzter Erwartung.
- [UO.SetDress](DE-API-UO-SetDress) · [UO.Dress](DE-API-UO-Dress) · [UO.DressSavedSet](DE-API-UO-DressSavedSet) · [UO.SetArm](DE-API-UO-SetArm) · [UO.Arm](DE-API-UO-Arm) · [UO.DressSpeed](DE-API-UO-DressSpeed)

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkte Nutzung – direktes Skript

**Parameter und Ablauf:**

- Der erforderliche Satz muss zuvor im gleichen Laufzeitzustand gespeichert werden. Rufen Sie SetDress/SetArm nicht unmittelbar vor jeder Wiederherstellung auf: Dadurch wird das Ziel mit den aktuellen Elementen überschrieben.

```csharp
UO.Dress("travel");
```

### 2. Namen und Abfragemodus – Skriptfunktion

**Parameter und Ablauf:**

- Eine Ausrüstungsadresse ungleich Null wählt Abholung/Ausrüstung aus; 350 – Millisekunden DressSpeed. Diese Einstellungen bleiben auch nach dem Beispiel zur Laufzeit erhalten. Über das Aus- und Anziehen entscheidet der Server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Dress("travel");
    return null;
}
```

### 3. Vollständiges Hilfsskript – Skriptklasse

**Parameter und Ablauf:**

- lasttarget – ID Dinge, die in einem zuvor gespeicherten Satz enthalten sein sollten. Die Kontrollschicht 3 bedeutet Schuhe, 1 bedeutet rechte Hand. AwaitSlot gleicht 20 mit einer Pause von 100 ms aus und wiederholt den Befehl nicht. Dadurch wird nur das ausgewählte Element bestätigt, nicht der gesamte Satz.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        UO.Dress("travel");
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
