[Українська](API-UO-ChangeJournalLength) · [Русский](RU-API-UO-ChangeJournalLength) · [English](EN-API-UO-ChangeJournalLength) · [Deutsch](DE-API-UO-ChangeJournalLength) · [Français](FR-API-UO-ChangeJournalLength) · [Italiano](IT-API-UO-ChangeJournalLength) · [Español](ES-API-UO-ChangeJournalLength) · [繁體中文](ZH-TW-API-UO-ChangeJournalLength) · [日本語](JA-API-UO-ChangeJournalLength) · [한국어](KO-API-UO-ChangeJournalLength)

# UO.ChangeJournalLength

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.ChangeJournalLength(object? arg0);
```

Modifica il limite della cronologia del registro client che viene conservato.

## Parametri

- `newLength` — Numero di record da convertire in int. Limiti di runtime inferiori a 1; JournalManager limiti dall'alto Costanti.MAX_JOURNAL_HISTORY_COUNT.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- Salva lo stato.JournalLength, quindi richiama SetJournalLength. JournalManager riduce la cronologia esistente rimuovendo le voci più vecchie fino a un nuovo limite. Le voci filtrate e la visualizzazione del registro sono meccanismi separati.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Cronologia sui record 100 - script diretto

**Parametri e flusso di esecuzione:**

- Il nuovo limite limita il numero di record salvati.

```csharp
UO.ChangeJournalLength(100);
```

### 2. Storia minima - Funzione script

**Parametri e flusso di esecuzione:**

- Quando il limite viene ridotto, le vecchie voci vengono cancellate.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ChangeJournalLength(1);
    return null;
}
```

### 3. Input null: classe di script

**Parametri e flusso di esecuzione:**

- Lo zero viene normalizzato su 1 anziché cancellare il registro.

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
        UO.ChangeJournalLength(0);
        return null;
    }
}
```
