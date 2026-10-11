[Українська](API-UO-ClientProfilePath) · [Русский](RU-API-UO-ClientProfilePath) · [English](EN-API-UO-ClientProfilePath) · [Deutsch](DE-API-UO-ClientProfilePath) · [Français](FR-API-UO-ClientProfilePath) · [Italiano](IT-API-UO-ClientProfilePath) · [Español](ES-API-UO-ClientProfilePath) · [繁體中文](ZH-TW-API-UO-ClientProfilePath) · [日本語](JA-API-UO-ClientProfilePath) · [한국어](KO-API-UO-ClientProfilePath)

# UO.ClientProfilePath

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
string UO.ClientProfilePath();
```

Gibt das aktuelle Clientprofilverzeichnis zurück.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

string – Pfad zum Verzeichnis. Es ist nicht bool, kein Array und nicht ID. Ein leerer Pfad bedeutet, dass der Wert nicht verfügbar ist; Verwenden Sie es nicht als Ihren aktuellen Standardarbeitsordner.

## Verhalten

- Lesen Sie ProfileManager.ProfilePath; Wenn das Profil noch nicht ausgewählt wurde, wird ein leerer String zurückgegeben. Der Anruf selbst erstellt kein Profil und überträgt keine Einstellungen.
- Der Befehl liest nur den Pfad, öffnet, erstellt oder speichert nichts. Das nachgestellte Trennzeichen sollte nicht angenommen werden; Das Hilfsbeispiel fügt es bei Bedarf hinzu.
- Der Name ist der Spiel-/Clientname API und wird mit UO geschrieben. ClientPath gibt das Client-Verzeichnis zurück, ClientProfilePath gibt das aktive Profilverzeichnis zurück.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Lesepfad – direktes Skript

**Parameter und Ablauf:**

- Es gibt keine Argumente. Ordner - Zeichenfolge; ein leerer Wert wird separat verarbeitet.

```csharp
var folder = UO.ClientProfilePath();
if (Truth(folder == ""))
{
    UO.Print("Folder is not available");
    return null;
}
UO.Print(folder);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Client-Ordner mit Profilordner vergleichen – Skriptfunktion

**Parameter und Ablauf:**

- Diese Ordner haben unterschiedliche Zwecke. Das Skript gibt beide Zeilen aus, ohne die Konfiguration oder das Profil zu ändern.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var client = UO.ClientPath();
    var profile = UO.ClientProfilePath();
    UO.Print("Client: " + client);
    if (Truth(profile == ""))
    {
        UO.Print("No current profile");
    }
    else
    {
        UO.Print("Profile: " + profile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Funktion zum Erstellen des Pfads zu Ihrer Datei – Skriptklasse

**Parameter und Ablauf:**

- ChildPath wird vollständig angezeigt: Ordner ist das resultierende Verzeichnis, Blatt ist der Dateiname. Dies ist eine Zeichenfolgenverkettung für einen bestimmten Namen, kein universeller Pfadnormalisierer.
- Die Datei wird nicht erstellt oder gelesen; Zuerst können Sie die resultierende Zeichenfolge überprüfen.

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
        var folder = UO.ClientProfilePath();
        var filePath = ChildPath(folder, "sample.json");
        if (Truth(filePath != ""))
        {
            UO.Print("Example path: " + filePath);
        }

        return null;
    }

    dynamic ChildPath(dynamic folder, dynamic leaf)
    {
        if (Truth(folder == ""))
        {
            return "";
        }

        var last = Right(folder, 1);
        if (Truth(last == "/") || Truth(last == "\\"))
        {
            return folder + leaf;
        }

        return folder + "/" + leaf;
    }

    string Right(object? value, int count)
    {
        string text = Convert.ToString(value) ?? "";
        return text[Math.Max(0, text.Length - count)..];
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
