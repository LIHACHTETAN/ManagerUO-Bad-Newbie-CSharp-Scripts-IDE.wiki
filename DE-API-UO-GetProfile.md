[Українська](API-UO-GetProfile) · [Русский](RU-API-UO-GetProfile) · [English](EN-API-UO-GetProfile) · [Deutsch](DE-API-UO-GetProfile) · [Français](FR-API-UO-GetProfile) · [Italiano](IT-API-UO-GetProfile) · [Español](ES-API-UO-GetProfile) · [繁體中文](ZH-TW-API-UO-GetProfile) · [日本語](JA-API-UO-GetProfile) · [한국어](KO-API-UO-GetProfile)

# UO.GetProfile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
string UO.GetProfile(object? arg0);
```

Liest die öffentliche Zeichenbeschreibung, die der Server für das Profilfenster sendet. Nützlich zum Lesen von Notizen oder zum Suchen nach Text in der Beschreibung des ausgewählten Charakters. Hierbei handelt es sich nicht um Managerprofileinstellungen.

## Parameter

- `serial` – Zeichenserie: eine Zahl, eine Zeichenfolge mit ID 0x... oder ein Objektselektor wie „self“ oder „lasttarget“. Dies ist kein Körpertyp, kein Dateiname oder ein Managerprofil.

## Rückgabewert

string – Text der Hauptbeschreibung, ohne Titel und Unterschrift. Eine leere Beschreibung ist zulässig; Ein leeres Ergebnis ist auch möglich, wenn innerhalb von 3 Sekunden keine Antwort erfolgt. Dies ist nicht true/false. Bei jedem Anruf wird eine Anfrage gesendet; Wenn die Beschreibung bereits in der Sitzung gespeichert ist, wird sie sofort zurückgegeben, einschließlich eines Entwurfs des geöffneten Fensters. Dies ist keine Garantie für eine neue Serverantwort.

## Verhalten

- Die Beschreibung und ihr Entwurf gehören zur Sitzung. Wenn Sie das Spielfenster schließen, werden sie gespeichert, ohne sie zu veröffentlichen. Wenn Sie sie öffnen, wird das Profilfenster wiederhergestellt. Durch das explizite Schließen Ihres eigenen Profils wird der geänderte Text einmal gesendet. Der Text einer anderen Person wird nicht gesendet. Die neue Serverantwort ersetzt die alten Daten, durch Trennen der Verbindung werden diese gelöscht. GetProfile bearbeitet selbst nichts.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkte Bewerbung – direktes Skript

**Parameter und Ablauf:**

- „self“ – Beschreibung Ihres Charakters; keine Kontokonfiguration. Der vom Server empfangene oder bereits in der Sitzung gespeicherte Text wird angezeigt.

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Spielzustand – Szenariofunktion

**Parameter und Ablauf:**

- Erfordert vorhandenes lasttarget. FindText sucht im Freitext nach dem Wort „Healer“ (Groß-/Kleinschreibung beachten). Bei einer Übereinstimmung speichert AddObject das ausgewählte serial unter dem Namen healerNote. Dies ist eine Benutzernotiz, kein Berufsnachweis NPC.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Die gesamte Funktion HasPublicNote ist unten angegeben. Überprüft die Existenz eines Objekts und eines Teilstrings und gibt true/false zurück. „Gilde“ – Demotext; Eine leere Antwort bestätigt nicht das Fehlen eines solchen Datensatzes auf dem Server.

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
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```
