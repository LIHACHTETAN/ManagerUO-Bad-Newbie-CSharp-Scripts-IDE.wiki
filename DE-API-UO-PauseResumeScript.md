[Українська](API-UO-PauseResumeScript) · [Русский](RU-API-UO-PauseResumeScript) · [English](EN-API-UO-PauseResumeScript) · [Deutsch](DE-API-UO-PauseResumeScript) · [Français](FR-API-UO-PauseResumeScript) · [Italiano](IT-API-UO-PauseResumeScript) · [Español](ES-API-UO-PauseResumeScript) · [繁體中文](ZH-TW-API-UO-PauseResumeScript) · [日本語](JA-API-UO-PauseResumeScript) · [한국어](KO-API-UO-PauseResumeScript)

# UO.PauseResumeScript

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.PauseResumeScript(object? scriptIndex);
```

Schaltet die manuelle Pause eines aktiven Laufs um. Verwenden Sie diese Option, um das Mining oder einen anderen Vorgang vorübergehend anzuhalten, ohne den aktuellen Fortschritt zu verlieren.

## Parameter

- `scriptIndex` – Obligatorisch ScriptIndex – aktueller Startindex: 0 bedeutet den ersten, dann 1, 2... Holen Sie es durch GetScriptsList; es ist nicht serial, der Dateiname, und nicht das Ergebnis von StartScript. Ein negativer/fehlender Index ändert nichts.

## Rückgabewert

void – kein Rückgabewert. Vergleichen Sie den Anruf nicht mit true/1. Überprüfen Sie den Zustand, indem Sie GetScriptState separat ablesen. Das Ergebnis einer solchen Ablesung ist 0 (kein Start), 1 (läuft), 2 (Pause).

## Verhalten

- Funktioniert nur mit Läufen der aktuellen Sitzung. Ein geöffneter Tab ohne Ausführung ist kein aktiver Start. Durch das Anhalten wird weder die Originaldatei gelöscht noch die Verbindung zum Server getrennt.
- Indizes sind dynamisch: Positionen können sich verschieben, nachdem ein weiterer Lauf abgeschlossen ist. Mehrere API-Aufrufe sind keine atomare Operation. Die Beispiele sind auf das Fehlen paralleler Änderungen an der Liste ausgelegt; Suchen Sie vor der Aktion erneut nach dem gewünschten Lauf und speichern Sie den Index nicht über UO.Wait.
- Dies ist ein Schalter, kein „Immer fortfahren“-Befehl. Manuelle und automatische Pausen sind unabhängig voneinander: Beim Umschalten auf manuell wird die Verbindungsunterbrechungspause nicht entfernt. Der Code 2 erklärt nicht den Grund für die Pause. Wenn Sie Ihren eigenen Start auf diese Weise stoppen, ist er nicht in der Lage, den nächsten Aufruf zur Fortsetzung durchzuführen; Fortsetzen von IDE/manager oder einem anderen Skript.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

```csharp
for (int index = 0; index < UO.GetScriptsCount(); index++)
    if (UO.GetScriptName(index) == "Worker")
    { UO.PauseResumeScript(index); break; }
```

### 1. Pause nach Namen umschalten – direktes Skript

**Parameter und Ablauf:**

- MineOre ist ein Beispiel für den Anzeigenamen einer bereits laufenden Prozedur. FindNamedRun gibt den ersten übereinstimmenden Index zurück oder -1. Anruf von einem anderen Controller; Ein erneuter Aufruf ändert die manuelle Pause wieder.
- Indizes sind dynamisch: Positionen können sich verschieben, nachdem ein weiterer Lauf abgeschlossen ist. Mehrere API-Aufrufe sind keine atomare Operation. Die Beispiele sind auf das Fehlen paralleler Änderungen an der Liste ausgelegt; Suchen Sie vor der Aktion erneut nach dem gewünschten Lauf und speichern Sie den Index nicht über UO.Wait.

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.PauseResumeScript(index);
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }
    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Unterbrechen Sie einen laufenden Start – Skriptfunktion

**Parameter und Ablauf:**

- Check == 1 beschränkt die Aktion auf einen laufenden Trigger. Der Wert 2 wird nicht als Anzeige für „manuelle Pause löschen“ verwendet, da er möglicherweise auf keine Kommunikation hinweist.
- Indizes sind dynamisch: Positionen können sich verschieben, nachdem ein weiterer Lauf abgeschlossen ist. Mehrere API-Aufrufe sind keine atomare Operation. Die Beispiele sind auf das Fehlen paralleler Änderungen an der Liste ausgelegt; Suchen Sie vor der Aktion erneut nach dem gewünschten Lauf und speichern Sie den Index nicht über UO.Wait.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var index = FindNamedRun("MineOre");
    if (Truth(index >= 0))
    {
        if (Truth(UO.GetScriptState(index) == 1))
        {
            UO.PauseResumeScript(index);
        }
    }

    return null;
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }

    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Wählen Sie „Durch Datei ausführen – Skriptklasse“ aus

**Parameter und Ablauf:**

- Ersetzen Sie den absoluten Pfad durch Ihren. FindFileRun vergleicht Pfade ohne Berücksichtigung der Groß-/Kleinschreibung und gibt den ersten Lauf dieser Datei zurück; In einer Datei können mehrere Prozeduren ausgeführt werden.
- Indizes sind dynamisch: Positionen können sich verschieben, nachdem ein weiterer Lauf abgeschlossen ist. Mehrere API-Aufrufe sind keine atomare Operation. Die Beispiele sind auf das Fehlen paralleler Änderungen an der Liste ausgelegt; Suchen Sie vor der Aktion erneut nach dem gewünschten Lauf und speichern Sie den Index nicht über UO.Wait.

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
        var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
        var index = FindFileRun(wantedPath);
        if (Truth(index >= 0))
        {
            UO.PauseResumeScript(index);
        }

        return null;
    }

    dynamic FindFileRun(dynamic wantedPath)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
            {
                return index;
            }
        }

        return -1;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

### `UO.PauseResumeScript(scriptIndex)` — `UO.PauseResumeScript(Any)`

**Parameter:** `scriptIndex` (Any)

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-E#helper-ee0180e0a4ce62fc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PauseResumeScript`](DE-Runtime-Helpers-E#helper-eb45b6d1694177c2): `bridge.PauseResumeScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](DE-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "pauseresumescript": bridge.PauseResumeScript(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
