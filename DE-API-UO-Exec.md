[Українська](API-UO-Exec) · [Русский](RU-API-UO-Exec) · [English](EN-API-UO-Exec) · [Deutsch](DE-API-UO-Exec) · [Français](FR-API-UO-Exec) · [Italiano](IT-API-UO-Exec) · [Español](ES-API-UO-Exec) · [繁體中文](ZH-TW-API-UO-Exec) · [日本語](JA-API-UO-Exec) · [한국어](KO-API-UO-Exec)

# UO.Exec

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Exec(object? arg0);
```

Führt einen Textspielbefehl aus oder führt einen registrierten C#-Delegaten oder eine geladene C#-Datei aus.

## Parameter

- `arg0` – Befehlszeichenfolge: zum Beispiel „useskill Hiding“, „exec Worker 42“ oder „exec Child.csx::Main ‚North Gate‘ 42“. Ein Ausdruck C# wie 2+3 innerhalb einer Zeichenfolge wird nicht automatisch ausgewertet.

## Rückgabewert

void: kein Ergebnis. Die Rückgabe der Kontrolle bedeutet nicht das Ende des Starts oder die Bestätigung der Spielaktion durch den Server.

## Verhalten

- Zuerst wird die lokale Registry RegisterRoutine überprüft. „Name args“, „exec Name args“ und „_exec Name args“ werden unterstützt. Der Delegat erhält string[]: Das Argument 42 bleibt die Zeichenfolge „42“ und „00123“ behält führende Nullen. Einfache oder doppelte Anführungszeichen verketten ein Argument mit Leerzeichen. '' gibt eine leere Zeichenfolge an. Ein nicht geschlossenes Angebot führt zu einem Fehler. In dieser Route wird der Backslash wörtlich beibehalten; Verwenden Sie die C#-Escape-Syntax nicht innerhalb vorab geschriebener Befehlstexte.
- Der lokale Delegat wird asynchron ausgeführt. Um zu warten, bis der Vorgang abgeschlossen ist, verwenden Sie FunRunning und WaitAsync. Durch einen Neustart des aktiven Namens wird keine Kopie erstellt und die Pause wird nicht entfernt. Der Hilfsfehler wird am Prüfpunkt an das Hauptskript übergeben.
- Explizit geladene Dateieinträge werden vom aktuellen Manager mit seinem eigenen Args und seiner eigenen Lebensdauer gestartet. Das bloße Akzeptieren der Startanfrage bedeutet nicht, dass die Datei nicht mehr funktioniert.
- Regelmäßige Spielbefehle werden an den nativen Dispatcher weitergeleitet. Dort sind die Parameterverträge des entsprechenden UO-Befehls hinterlegt; Print/Msg/Say/ConsolePrint/TextPrint fassen den Rest der Zeile in Text zusammen. Für präzise C#-Typen und -Ausdrücke verwenden Sie einen direkten Aufruf wie UO.UseSkill("Hiding"). Ein unbekannter Befehl, ungültige Argumente oder Anführungszeichen können dazu führen, dass eine Ausnahme durch try/catch abgefangen wird.
- Konsolen-Aliase: sayu → Say, closeuo → CloseHandle, CountOnGround → CountGround, clearignorelist → IgnoreReset, canceltarget → CancelTarget, cancelmove → MoveOff.

## Hochgeladene C#-Dateien

Zusätzlich zu lokalen Delegaten unterstützt der aktuelle Manager explizit geladene C#-Einträge mit einem Schlüssel wie Child.csx::Main. SubExists und FunRunning akzeptieren einen solchen Schlüssel; CallSub führt die Datei ohne Args aus und Exec("exec Child.csx::Main 'north gate' 42") übergibt Args. Der Schlüssel mit Leerzeichen ist in Anführungszeichen innerhalb von Exec eingeschlossen. Ein eindeutiger Kurzname ist akzeptabel, ein mehrdeutiger Name wählt keine zufällige Datei aus. Die örtliche Anmeldung hat Vorrang. Ein Dateistart erhält seinen eigenen Kontext und seine eigene Lebensdauer in der aktuellen Welt/im aktuellen Manager; Lokale Delegierte gehören zu der Ausführung, die sie registriert hat.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Ausgewählte Fähigkeit verwenden – direktes Skript

**Parameter und Ablauf:**

- Verstecken ist das einzige Argument für UseSkill. Beim Betreten der Welt sendet der Kunde eine Anfrage zur Nutzung der Fertigkeit; Der Erfolg des Versteckens wird vom Server bestimmt. Gleicher Vorgang durch Direktaufruf: UO.UseSkill("Hiding").

```csharp
UO.Exec("useskill Hiding");
```

### 2. Übergeben Sie die Zeichenfolgenbezeichnung an die lokale Prozedur – Skriptfunktion

**Parameter und Ablauf:**

- SelectSavedRoute wird unten definiert und zeichnet den Namen der ausgewählten Route auf. Die Anführungszeichen um 00123 bewahren führende Nullen. Exec führt den registrierten Delegaten asynchron aus. Die Schleife mit FunRunning und WaitAsync wartet explizit auf ihren Abschluss, dann gibt das Skript die Zeichenfolge 00123 zurück. Dies ist eine Trainingsnamenspeicherung, kein Bewegungsbefehl.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registration = RegisterRoutine("SelectSavedRoute", (Action<string[]>)(arguments =>
    {
        if (arguments.Length == 1)
            SelectSavedRoute(arguments[0]);
    }));
    UO.Exec("SelectSavedRoute '00123'");
    while (UO.FunRunning("SelectSavedRoute") != 0)
        await WaitAsync(25);
    return UO.GetGlobal("manual", "savedRoute");
    return null;
}

void SelectSavedRoute(dynamic name)
{
    UO.SetGlobal("manual", "savedRoute", name);
}
```

### 3. Führen Sie einen separaten Beobachter aus – Skriptklasse

**Parameter und Ablauf:**

- Führen Sie dieses C#-Skript aus: RegisterRoutine ordnet den Namen WeightWatch der deklarierten Funktion der aktuellen Ausführung zu. exec WeightWatch startet drei Gewichtsmessungen im Abstand von 1000 ms und wartet nicht auf deren Abschluss. Das Hauptskript bleibt aktiv, während der lokale Assistent ausgeführt wird. Der Assistent verfügt über keinen separaten Managerindex. Wenn die Aufgabe bereits angehalten ist, wird sie durch Exec erneut nicht fortgesetzt.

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        UO.Exec("exec WeightWatch");
        while (UO.FunRunning("WeightWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

### 4. Skript aus Ordner mit Leerzeichen laden – direktes Skript

**Parameter und Ablauf:**

- Ersetzen Sie den Pfad durch die vorhandene C#-Datei mit Ihrer Main-Prozedur. startscript lädt die Datei und fordert Main zur Ausführung auf. Die Anführungszeichen gehören zum Textbefehl; Pfad-Backslashes bleiben erhalten. Siehe IDE für Startfehler, da Exec keine Bestätigung zurückgibt.

```csharp
UO.Exec("startscript 'C:\\UO Scripts\\Gather.csx'");
```
