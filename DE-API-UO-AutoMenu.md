[Українська](API-UO-AutoMenu) · [Русский](RU-API-UO-AutoMenu) · [English](EN-API-UO-AutoMenu) · [Deutsch](DE-API-UO-AutoMenu) · [Français](FR-API-UO-AutoMenu) · [Italiano](IT-API-UO-AutoMenu) · [Español](ES-API-UO-AutoMenu) · [繁體中文](ZH-TW-API-UO-AutoMenu) · [日本語](JA-API-UO-AutoMenu) · [한국어](KO-API-UO-AutoMenu)

# UO.AutoMenu

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.AutoMenu(object? arg0, object? arg1);
```

Registriert einen dauerhaften Menü-Hook: Wenn ein Servermenü mit einer passenden Beschriftung erscheint, wählt der Client das entsprechende Element aus. Der Aufruf öffnet das Menü nicht und wartet nicht synchron darauf.

## Parameter

- `prompt` – Teilzeichenfolge des Servermenütitels.
- `choice` – Teilzeichenfolge der Menüpunktsignatur.

## Rückgabewert

`void`. Der Aufruf registriert nur einen Hook und meldet nicht, ob das Menü gefunden wurde oder ob der Eintrag erfolgreich ausgewählt wurde.

## Verhalten

- Bei jeder Aktualisierung des Clients sucht der Hook nach einem Servermenü, das noch nicht geschlossen wurde und dessen Titel `prompt` enthält. Wenn ein Element gefunden wird, dessen Signatur `choice` enthält, wählt der Client es aus. Der Hook bleibt nach der Auswahl registriert, sodass er bei nachfolgenden passenden Menüs funktioniert. Sie können Haken mit `UO.CancelMenu()` entfernen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Warten Sie auf ein Menü mit dem Titel „Material auswählen“ und wählen Sie den Eintrag mit dem Text „Kupfer“ aus. - direktes Drehbuch

**Parameter und Ablauf:**

- Warten Sie auf ein Menü mit dem Titel „Material auswählen“ und wählen Sie den Eintrag mit dem Text „Kupfer“ aus.

```csharp
UO.AutoMenu("Choose material", "Copper");
```

### 2. Teilzeichenfolgen werden ohne Berücksichtigung der Groß- und Kleinschreibung verglichen. Hook wirkt sich auch auf nachfolgende übereinstimmende Menüs aus. - Skriptfunktion

**Parameter und Ablauf:**

- Teilzeichenfolgen werden ohne Berücksichtigung der Groß- und Kleinschreibung verglichen. Hook wirkt sich auch auf nachfolgende übereinstimmende Menüs aus.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var menuCaption = "choose color";
    var itemCaption = "blue";
    UO.AutoMenu(menuCaption, itemCaption);
    return null;
}
```

### 3. Registrieren Sie einen Hook für die Dauer dieser Aufgabe und löschen Sie dann alle Hooks für diesen Client. - Skriptklasse

**Parameter und Ablauf:**

- Registrieren Sie einen Hook für die Dauer dieser Aufgabe und löschen Sie dann alle Hooks für diesen Client.
- Bevor das Menü angezeigt wird, können weitere Skriptaktionen ausgeführt werden.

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
        UO.AutoMenu("Choose material", "Iron");
        UO.CancelMenu();
        return null;
    }
}
```
