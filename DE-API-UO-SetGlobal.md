[Українська](API-UO-SetGlobal) · [Русский](RU-API-UO-SetGlobal) · [English](EN-API-UO-SetGlobal) · [Deutsch](DE-API-UO-SetGlobal) · [Français](FR-API-UO-SetGlobal) · [Italiano](IT-API-UO-SetGlobal) · [Español](ES-API-UO-SetGlobal) · [繁體中文](ZH-TW-API-UO-SetGlobal) · [日本語](JA-API-UO-SetGlobal) · [한국어](KO-API-UO-SetGlobal)

# UO.SetGlobal

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetGlobal(object? arg0, object? arg1);
void UO.SetGlobal(object? arg0, object? arg1, object? arg2);
```

Schreibt eine benannte Skripteinstellung zum späteren Lesen über UO.GetGlobal. Eine wiederholte Eingabe ersetzt den Wert desselben Schlüssels.

## Parameter

- `name` – Name in Kurzform. Groß-/Kleinschreibung ist wichtig: „Loot“ und „loot“ sind unterschiedliche Schlüssel. Dies ist kein Dateipfad.
- `GlobalRegion` – GlobalRegion – benutzerdefinierte Bereichsbezeichnung, VarName – Name darin; beide werden in Strings umgewandelt. In dieser Form ist die Groß-/Kleinschreibung beider Teile nicht wichtig. Die Bezeichnungen 0 und 1 sind gültig, aktivieren jedoch NICHT die profilübergreifende Freigabe und wählen KEINEN Serverspeicher aus. Verwenden Sie in diesen Namen nicht das Kontrolltrennzeichen U+001F.
- `VarName` – GlobalRegion – benutzerdefinierte Bereichsbezeichnung, VarName – Name darin; beide werden in Strings umgewandelt. In dieser Form ist die Groß-/Kleinschreibung beider Teile nicht wichtig. Die Bezeichnungen 0 und 1 sind gültig, aktivieren jedoch NICHT die profilübergreifende Freigabe und wählen KEINEN Serverspeicher aus. Verwenden Sie in diesen Namen nicht das Kontrolltrennzeichen U+001F.

## Rückgabewert

void – kein Rückgabewert. Aufruf als separate Leitung, ohne Ergebniszuordnung und Vergleich mit true.

## Verhalten

- Die Kurzform und die Regionsform sind im aktuellen Laufzeitzustand zwei unabhängige Speicher. SetGlobal("x", Wert) schreibt nicht in GetGlobal(0, "x"). Der Snapshot umfasst beide Speicher, aber der Aufruf selbst speichert die Datei nicht: Das Schreiben auf die Festplatte erfolgt durch den Profilspeichermechanismus. Das andere Profil erhält diese Werte nicht automatisch. Globale var/Variablendeklaration und GList sind separate Mechanismen.
- Die beibehaltenen „N/A“ (Kurzform) und „“ (Regionalform) sind vom Fehlen eines GetGlobal nicht zu unterscheiden. Wählen Sie für die Einstellungen andere gültige Werte als die Abwesenheitsmarkierung aus oder erstellen Sie einen separaten Anwesenheitsschlüssel. Überprüfen Sie zuerst die Zeichenfolge und konvertieren Sie dann die Zahl.
- [UO.GetGlobal](DE-API-UO-GetGlobal) · [UO.SetGlobal](DE-API-UO-SetGlobal) · [UO.GListGet](DE-API-UO-GListGet)
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. SetGlobal – 1 – direktes Skript

**Parameter und Ablauf:**

- Verzögerung: manuell.delay – Name; 350/600 – Millisekunden. GetGlobal liest die Zeile, IsNumeric prüft sie vor Val. UO.Wait pausiert nur dieses Skript. Das Beispiel ändert nichts an der Netzwerkgeschwindigkeit.

```csharp
UO.SetGlobal("manual.delay", 350);
UO.SetGlobal("manual.delay", 600);
var text = UO.GetGlobal("manual.delay");
if (Truth(IsNumeric(text)))
{
    await Delay(Val(text));
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### 2. SetGlobal — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Modus: Manuell und Sammeln – verschiedene Bereichsbeschriftungen; Modus - Schlüssel. Beim Lesen von MANUAL/MODE wird der manuelle/Modus gefunden. Nur der Versteckmodus löst die Fähigkeit „Verstecken“ aus. SetGlobal selbst macht im Spiel nichts.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetGlobal("manual", "mode", "idle");
    UO.SetGlobal("gather", "mode", "hide");
    UO.SetGlobal("MANUAL", "MODE", "hide");
    if (Truth(UO.GetGlobal("manual", "mode") == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. SetGlobal – 3 – Szenarioklasse

**Parameter und Ablauf:**

- ReadDelay(Name, Fallback) wird vollständig angezeigt: Gibt freie 350 ms für fehlende, nicht numerische oder außerhalb des Bereichs 50–5000 liegende Einstellung zurück. Der Zyklus ist auf drei Warteversuche begrenzt, nicht unendlich.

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
        UO.SetGlobal("manual.delay", "invalid");
        for (int attempt = (int)(1); attempt <= 3; attempt += (int)(1))
        {
            await Delay(ReadDelay("manual.delay", 350));
        }

        return null;
    }

    dynamic ReadDelay(dynamic name, dynamic fallback)
    {
        var text = UO.GetGlobal(name);
        if (Truth(text == "N/A"))
        {
            return fallback;
        }

        if (!(Truth(IsNumeric(text))))
        {
            return fallback;
        }

        var value = Val(text);
        if (Truth(value < 50) || Truth(value > 5000))
        {
            return fallback;
        }

        return value;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```
