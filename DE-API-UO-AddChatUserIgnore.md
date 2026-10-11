[Українська](API-UO-AddChatUserIgnore) · [Русский](RU-API-UO-AddChatUserIgnore) · [English](EN-API-UO-AddChatUserIgnore) · [Deutsch](DE-API-UO-AddChatUserIgnore) · [Français](FR-API-UO-AddChatUserIgnore) · [Italiano](IT-API-UO-AddChatUserIgnore) · [Español](ES-API-UO-AddChatUserIgnore) · [繁體中文](ZH-TW-API-UO-AddChatUserIgnore) · [日本語](JA-API-UO-AddChatUserIgnore) · [한국어](KO-API-UO-AddChatUserIgnore)

# UO.AddChatUserIgnore

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.AddChatUserIgnore(object? arg0);
```

Fügt den Namen des Absenders zur Filterliste für lokale Protokollnachrichten hinzu. Der Filter arbeitet auf diesem Client und sendet keine Anfrage an den Server.

## Parameter

- `UserName` ist der Name des Protokollabsenders. Ein Wert, der leer ist oder Leerzeichen enthält, wird ignoriert; Randräume werden entfernt.

## Rückgabewert

`void`. Der Befehl gibt keine erfolgreiche Hinzufügung zurück.

## Verhalten

- Beim Vergleich des Absendernamens wird die Groß-/Kleinschreibung nicht beachtet. Nachrichten von einem übereinstimmenden Namen werden von einem lokalen Protokollfilter ausgeblendet; Dadurch wird kein Spieler auf dem Server blockiert. `UO.ClearChatUserIgnore()` löscht die gesamte lokale Namensliste. Durch das Löschen des Filters werden Datensätze, die bereits von der Anzeige ausgeschlossen wurden, nicht wiederhergestellt.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Neue Protokolleinträge unter diesem Namen im aktuellen Mandanten ausblenden. - direktes Drehbuch

**Parameter und Ablauf:**

- Neue Protokolleinträge unter diesem Namen im aktuellen Mandanten ausblenden.

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

### 2. Übergeben Sie den Namen über eine String-Variable. - Skriptfunktion

**Parameter und Ablauf:**

- Übergeben Sie den Namen über eine String-Variable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sender = "ExampleVendor";
    UO.AddChatUserIgnore(sender);
    return null;
}
```

### 3. Fügen Sie dem lokalen Filter zwei Namen hinzu; Der Anruf blockiert sie nicht auf dem Server. - Skriptklasse

**Parameter und Ablauf:**

- Fügen Sie dem lokalen Filter zwei Namen hinzu; Der Anruf blockiert sie nicht auf dem Server.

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
        UO.AddChatUserIgnore("ExampleVendor");
        UO.AddChatUserIgnore("ExamplePlayer");
        return null;
    }
}
```
