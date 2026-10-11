[Українська](API-UO-Launch) · [Русский](RU-API-UO-Launch) · [English](EN-API-UO-Launch) · [Deutsch](DE-API-UO-Launch) · [Français](FR-API-UO-Launch) · [Italiano](IT-API-UO-Launch) · [Español](ES-API-UO-Launch) · [繁體中文](ZH-TW-API-UO-Launch) · [日本語](JA-API-UO-Launch) · [한국어](KO-API-UO-Launch)

# UO.Launch

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.Launch(object? arg0);
int UO.Launch(object? arg0, object? arg1);
int UO.Launch(object? arg0, object? arg1, object? arg2);
int UO.Launch(object? arg0, object? arg1, object? arg2, object? arg3);
```

## Parameter

- `file` – Obligatorischer Pfad/Name des Programms oder Dokuments; in Text umgewandelt, Leerzeichen werden entfernt. Ein leerer Wert ergibt 0 und eine Fehlermeldung. Um das genaue Programm auszuwählen, verwenden Sie den vollständigen Pfad. Es ist nicht erforderlich, der Datei selbst äußere Anführungszeichen hinzuzufügen.
- `workingDirectory` – Optionaler Arbeitsordner des Prozesses. Bei einer Auslassung oder Leerzeile wird der Ordner des aktuellen Skripts übernommen. Wenn die Laufzeit keinen solchen Ordner hat, verwendet Bridge den aktuellen Arbeitsordner des Clients. Dies ist nicht immer der Spielordner oder der EXE-Client-Ordner.
- `hidden` – Optionaler boolescher Wert, Standard false. true deaktiviert das Öffnen über die Betriebssystem-Shell und fordert den Start ohne Konsolenfenster an; Sie benötigen eine ausführbare Datei. false ermöglicht Dokumentzuordnungen. Das GUI-Programm selbst kann weiterhin sein Fenster anzeigen.

## Rückgabewert

int: 1 (true) wenn Process.Start ein Prozessobjekt zurückgegeben hat; andernfalls 0 (false). In C# Ergebnis == 1 oder Ergebnis != 0 prüfen; int kann nicht direkt mit true verglichen werden. Dies ist kein PID, kein Exit-Code oder keine Bestätigung des Abschlusses der Arbeit. Tritt eine Ausnahme auf, wird ein Fehler ausgegeben und 0 zurückgegeben. Beim Öffnen eines Dokuments über ein bereits laufendes Programm gibt das Betriebssystem manchmal keinen neuen Prozess zurück: 0 beweist in diesem Fall nicht, dass das Dokument nicht geöffnet wurde.

## Verhalten

- Es sind nur Überladungen von ein bis vier Argumenten in der angegebenen Reihenfolge zulässig. Um „hidden“ anzugeben und den Standardarbeitsordner beizubehalten, übergeben Sie eine leere Zeichenfolge als drittes Argument. Bei Konvertierungen von file/parameters/workingDirectory in Text wird nicht vorab geprüft, ob die Datei vorhanden ist.
- Der Standardordner wird durch das aktuell ausgeführte Skript bestimmt. Bei versteckt=true wird zunächst der relative Programmpfad gegen workingDirectory geprüft. Die teilweise Suche nach Betriebssystemnamen und deren Zuordnungen sind systemspezifisch. Der vollständige Pfad beseitigt Mehrdeutigkeiten. Wenn der Arbeitsordner oder das Programm nicht verfügbar ist, schlägt der Start möglicherweise fehl.
- Der externe Prozess läuft unabhängig ab. Launch wartet nicht auf den Abschluss, liest stdout/stderr nicht und beendet es nicht, wenn das Skript gestoppt wird. true für „versteckt“ ist eine Anforderung für eine Startmethode und keine Garantie für die Unsichtbarkeit von Fenstern. Das Process-Objekt wird nach der Anfrage freigegeben; das laufende Programm selbst läuft weiter.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Öffnen Sie einen vorgefertigten Mining-Bericht – direktes Skript

**Parameter und Ablauf:**

- Platzieren Sie die vorhandene loot-report.txt neben dem Skript. Das Betriebssystem öffnet es mit der der TXT-Datei zugewiesenen Anwendung. Main gibt das Ergebnis der Launch-Anfrage zurück, nicht den Inhalt des Berichts und keine Bestätigung, dass er gelesen wurde.

```csharp
var started = UO.Launch("loot-report.txt");
return started;
```

### 2. Übergeben Sie den Pfad mit Leerzeichen an den Editor – Skriptfunktion

**Parameter und Ablauf:**

- Der Ordner und der Bericht müssen vorhanden sein; Ersetzen Sie sie durch Ihre eigenen. Chr(34) schließt den vollständigen Pfad des Berichts in doppelte Anführungszeichen innerhalb von Argumenten ein. notepad.exe muss für das System zugänglich sein. false aktiviert das normale Editorfenster.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var report = "C:\\UO Scripts\\loot report.txt";
    var arguments = Chr(34) + report + Chr(34);
    return UO.Launch("notepad.exe", arguments, "C:\\UO Scripts", false);
    return null;
}

string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
```

### 3. Bereiten Sie eine Liste lokaler Protokolle ohne Konsolenfenster vor – Skriptklasse

**Parameter und Ablauf:**

- Im Windows-Beispiel wird die integrierte cmd.exe ausgeführt. Im Skriptordner wird log-files.txt mit einer Liste von *.logs erstellt oder überschrieben. Ein leeres drittes Argument speichert den Skriptordner, true versteckt die Konsole. true von Main bedeutet nur Start: Die Datei ist möglicherweise noch nicht fertig, und das Fehlen von *.log oder ein Dienstprogrammfehler ändert nichts am bereits erhaltenen Ergebnis Launch.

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
        var started = UO.Launch("cmd.exe", "/d /c dir /b *.log > log-files.txt", "", true);
        if (Truth(started == 0))
        {
            return false;
        }

        return true;
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
