[Українська](API-UO-AddJournalIgnore) · [Русский](RU-API-UO-AddJournalIgnore) · [English](EN-API-UO-AddJournalIgnore) · [Deutsch](DE-API-UO-AddJournalIgnore) · [Français](FR-API-UO-AddJournalIgnore) · [Italiano](IT-API-UO-AddJournalIgnore) · [Español](ES-API-UO-AddJournalIgnore) · [繁體中文](ZH-TW-API-UO-AddJournalIgnore) · [日本語](JA-API-UO-AddJournalIgnore) · [한국어](KO-API-UO-AddJournalIgnore)

# UO.AddJournalIgnore

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.AddJournalIgnore(object? arg0);
```

Aggiunge un filtro di testo locale per le voci del registro di gioco ClassicUO.

## Parametri

- `Convert.ToString` - frammento di testo non vuoto da cercare nel testo della registrazione a giornale.

## Valore restituito

`void`. Il comando non restituisce il numero di corrispondenze.

## Comportamento

- Il testo è tagliato ai bordi; non viene aggiunta alcuna riga vuota. Quando si controlla un record, la ricerca di una sottostringa viene eseguita senza distinzione tra maiuscole e minuscole. La voce corrispondente è nascosta localmente nel registro del client; il server non riceve il filtro. `UO.ClearJournalIgnore()` cancella tutti i filtri di testo aggiunti. Le voci già visualizzate non vengono ripristinate una volta cancellate.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Nascondi i nuovi post contenenti questa frase. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Nascondi i nuovi post contenenti questa frase.

```csharp
UO.AddJournalIgnore("You see");
```

### 2. Il filtro cerca una sottostringa che non fa distinzione tra maiuscole e minuscole. - funzione di script

**Parametri e flusso di esecuzione:**

- Il filtro cerca una sottostringa che non fa distinzione tra maiuscole e minuscole.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var phrase = "vendor";
    UO.AddJournalIgnore(phrase);
    return null;
}
```

### 3. Più chiamate aggiungono filtri di testo indipendenti. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Più chiamate aggiungono filtri di testo indipendenti.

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
        UO.AddJournalIgnore("You see");
        UO.AddJournalIgnore("vendor");
        return null;
    }
}
```
