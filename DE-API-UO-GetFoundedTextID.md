[Українська](API-UO-GetFoundedTextID) · [Русский](RU-API-UO-GetFoundedTextID) · [English](EN-API-UO-GetFoundedTextID) · [Deutsch](DE-API-UO-GetFoundedTextID) · [Français](FR-API-UO-GetFoundedTextID) · [Italiano](IT-API-UO-GetFoundedTextID) · [Español](ES-API-UO-GetFoundedTextID) · [繁體中文](ZH-TW-API-UO-GetFoundedTextID) · [日本語](JA-API-UO-GetFoundedTextID) · [한국어](KO-API-UO-GetFoundedTextID)

# UO.GetFoundedTextID

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.GetFoundedTextID();
```

Gibt die Nummer der passenden Suchmusteralternative zurück.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int ist der Index von 0 in der Liste der nicht leeren Alternativen bis |: success|failed ergibt 0 für Erfolg und 1 für fehlgeschlagen. Gibt es mehrere passende Alternativen, wird die erste in der Vorlage genommen. Ohne Übereinstimmung oder nach einem direkten Journal auch 0. Dies ist weder das serial des Autors, noch die Zeilennummer, noch das type der Nachricht.

## Verhalten

- Suchen und Journal/GetJournal/LastJournalMessage Speichern Sie den Text und die Felder eines einzelnen Eintrags im aktuellen Skript. Neue Nachrichten ersetzen diese Felder nicht. Wenn ein Datensatz aus einem begrenzten Journal entfernt wird, bleiben die beibehaltenen Felder erhalten, aber LineIndex/GetFoundedTextIndex gibt -1 zurück. Beim nächsten Suchen oder Lesen wird ein anderer Eintrag ausgewählt; Eine erfolglose Suche, ein ungültiger Index und das Löschen über dieses Skript setzen die Auswahl zurück.
- Überprüfen Sie zunächst das Suchergebnis > 0. Der Wert von 0 allein bestätigt keinen Erfolg. Randräume und leere Alternativen werden vor der Nummerierung entfernt.
- https://forum.yoko.com.ua/viewtopic.php?p=27633 ;  . In dieser Adaption steht ID für Alternative, die Felder Autor und Typ sind separat über LineID/LineMsgType verfügbar.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Zwei Ergebnisse – direktes Drehbuch

**Parameter und Ablauf:**

- success ist eine Alternative zu 0, failed ist eine Alternative zu 1. Der Sucherfolg wird gesondert überprüft.
- Hierbei handelt es sich um eine Textanalyse, nicht um die Bestätigung eines Spielvorgangs durch den Server.

```csharp
if (Truth(UO.InJournal("success|failed") > 0))
{
    var outcome = UO.GetFoundedTextID();
    if (Truth(outcome == 0))
    {
        UO.Print("Success text");
    }
    else
    {
        UO.Print("Failure text");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Drei Auswahlmöglichkeiten ohne Groß-/Kleinschreibung – Skriptfunktion

**Parameter und Ablauf:**

- -1 deaktiviert das Register. Die Ergebnisse 0, 1, 2 entsprechen der Reihenfolge der Alternativen.
- Wenn die Zeichenfolge mehrere Optionen enthält, wird das erste passende Muster in der Reihenfolge zurückgegeben.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.InJournal("mining|ore|empty", -1) > 0))
    {
        var kind = UO.GetFoundedTextID();
        UO.Print("Alternative: " + Convert.ToString(kind));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Speichern Sie das Ergebnis, bevor Sie eine andere Zeile lesen – Skriptklasse

**Parameter und Ablauf:**

- Journal(0) ändert die Auswahl und setzt ID Alternativen zurück, sodass das Ergebnis im Voraus gespeichert wird.
- Der neue Getter-Aufruf nach Journal beschreibt nicht mehr das vorherige Muster.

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
        if (Truth(UO.InJournal("success|failed") > 0))
        {
            var outcome = UO.GetFoundedTextID();
            var latest = UO.Journal(0);
            UO.Print("Saved outcome: " + Convert.ToString(outcome));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
