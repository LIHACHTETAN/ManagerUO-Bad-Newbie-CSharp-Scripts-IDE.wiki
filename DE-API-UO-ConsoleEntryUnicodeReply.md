[Українська](API-UO-ConsoleEntryUnicodeReply) · [Русский](RU-API-UO-ConsoleEntryUnicodeReply) · [English](EN-API-UO-ConsoleEntryUnicodeReply) · [Deutsch](DE-API-UO-ConsoleEntryUnicodeReply) · [Français](FR-API-UO-ConsoleEntryUnicodeReply) · [Italiano](IT-API-UO-ConsoleEntryUnicodeReply) · [Español](ES-API-UO-ConsoleEntryUnicodeReply) · [繁體中文](ZH-TW-API-UO-ConsoleEntryUnicodeReply) · [日本語](JA-API-UO-ConsoleEntryUnicodeReply) · [한국어](KO-API-UO-ConsoleEntryUnicodeReply)

# UO.ConsoleEntryUnicodeReply

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.ConsoleEntryUnicodeReply(object? arg0);
```

Antwortet mit Text auf die Eingabeaufforderung des aktiven Servers über MessageManager.SendServerPromptResponse.

## Parameter

- `Text` – Der Wert, der in eine Zeichenfolge konvertiert werden soll. Als leere Antwort wird ein leerer String gesendet.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Beide Teams gehen zu ReplyServerPrompt. Der Pakettyp ASCII/Unicode wird basierend auf dem gespeicherten Server-Prompt-Status ausgewählt; Der Befehlsname erzwingt keine separate Kodierung. Wenn keine aktive Eingabeaufforderung vorliegt, sendet der Manager keine Antwort.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Antwort auf die Eingabeaufforderung – direktes Skript

**Parameter und Ablauf:**

- Das Senden bezieht sich auf die aktuelle Server-Eingabeanforderung.

```csharp
UO.ConsoleEntryUnicodeReply("reply");
```

### 2. Leere Antwort – Skriptfunktion

**Parameter und Ablauf:**

- Leerer Text wird als leere Antwort an den Manager gesendet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConsoleEntryUnicodeReply("");
    return null;
}
```

### 3. Antwort von Variable – Skriptklasse

**Parameter und Ablauf:**

- Der Variablenname hat keinen Einfluss auf das ausgewählte Server-Eingabeaufforderungsformat.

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
        var reply = "New item name";
        UO.ConsoleEntryUnicodeReply(reply);
        return null;
    }
}
```
