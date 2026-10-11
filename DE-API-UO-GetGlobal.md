[Українська](API-UO-GetGlobal) · [Русский](RU-API-UO-GetGlobal) · [English](EN-API-UO-GetGlobal) · [Deutsch](DE-API-UO-GetGlobal) · [Français](FR-API-UO-GetGlobal) · [Italiano](IT-API-UO-GetGlobal) · [Español](ES-API-UO-GetGlobal) · [繁體中文](ZH-TW-API-UO-GetGlobal) · [日本語](JA-API-UO-GetGlobal) · [한국어](KO-API-UO-GetGlobal)

# UO.GetGlobal

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
string UO.GetGlobal(object? arg0);
dynamic UO.GetGlobal(object? arg0, object? arg1);
```

## Parameter

- `name` – Name in Kurzform. Groß-/Kleinschreibung ist wichtig: „Loot“ und „loot“ sind unterschiedliche Schlüssel. Dies ist kein Dateipfad.
- `GlobalRegion` – GlobalRegion – benutzerdefinierte Bereichsbezeichnung, VarName – Name darin; beide werden in Strings umgewandelt. In dieser Form ist die Groß-/Kleinschreibung beider Teile nicht wichtig. Die Bezeichnungen 0 und 1 sind gültig, aktivieren jedoch NICHT die profilübergreifende Freigabe und wählen KEINEN Serverspeicher aus. Verwenden Sie in diesen Namen nicht das Kontrolltrennzeichen U+001F.
- `VarName` – GlobalRegion – benutzerdefinierte Bereichsbezeichnung, VarName – Name darin; beide werden in Strings umgewandelt. In dieser Form ist die Groß-/Kleinschreibung beider Teile nicht wichtig. Die Bezeichnungen 0 und 1 sind gültig, aktivieren jedoch NICHT die profilübergreifende Freigabe und wählen KEINEN Serverspeicher aus. Verwenden Sie in diesen Namen nicht das Kontrolltrennzeichen U+001F.

## Rückgabewert

Immer string: GetGlobal(Name) gibt die gespeicherte Zeichenfolge zurück oder „N/A“, wenn der Schlüssel fehlt. GetGlobal(GlobalRegion, VarName) gibt tatsächlich eine Zeichenfolge oder „“ zurück, wenn sie nicht vorhanden ist, obwohl sie als object? registriert ist. Dies ist nicht bool oder eine automatisch wiederhergestellte Nummer.

## Verhalten

- Die Kurzform und die Regionsform sind im aktuellen Laufzeitzustand zwei unabhängige Speicher. SetGlobal("x", Wert) schreibt nicht in GetGlobal(0, "x"). Der Snapshot umfasst beide Speicher, aber der Aufruf selbst speichert die Datei nicht: Das Schreiben auf die Festplatte erfolgt durch den Profilspeichermechanismus. Das andere Profil erhält diese Werte nicht automatisch. Globale var/Variablendeklaration und GList sind separate Mechanismen.
- Die beibehaltenen „N/A“ (Kurzform) und „“ (Regionalform) sind vom Fehlen eines GetGlobal nicht zu unterscheiden. Wählen Sie für die Einstellungen andere gültige Werte als die Abwesenheitsmarkierung aus oder erstellen Sie einen separaten Anwesenheitsschlüssel. Überprüfen Sie zuerst die Zeichenfolge und konvertieren Sie dann die Zahl.
- [UO.GetGlobal](DE-API-UO-GetGlobal) · [UO.SetGlobal](DE-API-UO-SetGlobal) · [UO.GListGet](DE-API-UO-GListGet)

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. GetGlobal – 1 – direktes Skript

**Parameter und Ablauf:**

- Verzögerung: manuell.delay – Name; 350/600 – Millisekunden. GetGlobal liest die Zeile, IsNumeric prüft sie vor Val. UO.Wait pausiert nur dieses Skript. Das Beispiel ändert nichts an der Netzwerkgeschwindigkeit.

```csharp
var text = UO.GetGlobal("manual.delay");
var delayMs = 350;
if (Truth(text != "N/A") && Truth(IsNumeric(text)))
{
    var parsed = Val(text);
    if (Truth(parsed >= 50) && Truth(parsed <= 5000))
    {
        delayMs = checked((int)parsed);
    }
}
await Delay(delayMs);

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
```

### 2. GetGlobal — 2 — Skriptfunktion

**Parameter und Ablauf:**

- Modus: Manuell und Sammeln – verschiedene Bereichsbeschriftungen; Modus - Schlüssel. Beim Lesen von MANUAL/MODE wird der manuelle/Modus gefunden. Nur der Versteckmodus löst die Fähigkeit „Verstecken“ aus. SetGlobal selbst macht im Spiel nichts.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetGlobal("manual", "mode", "hide");
    UO.SetGlobal("gather", "mode", "idle");
    var mode = UO.GetGlobal("MANUAL", "MODE");
    if (Truth(mode == "hide"))
    {
        UO.UseSkill("Hiding");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. GetGlobal – 3 – Szenarioklasse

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
