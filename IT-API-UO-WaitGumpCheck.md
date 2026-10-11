[Українська](API-UO-WaitGumpCheck) · [Русский](RU-API-UO-WaitGumpCheck) · [English](EN-API-UO-WaitGumpCheck) · [Deutsch](DE-API-UO-WaitGumpCheck) · [Français](FR-API-UO-WaitGumpCheck) · [Italiano](IT-API-UO-WaitGumpCheck) · [Español](ES-API-UO-WaitGumpCheck) · [繁體中文](ZH-TW-API-UO-WaitGumpCheck) · [日本語](JA-API-UO-WaitGumpCheck) · [한국어](KO-API-UO-WaitGumpCheck)

# UO.WaitGumpCheck

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.WaitGumpCheck(object? arg0, object? arg1);
void UO.WaitGumpCheck(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitGumpCheck(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Modifica fino a tre campi della casella di controllo del gump corrente.

## Parametri

- `index` — int elemento ID o indice zero, come SetGump. Gli argomenti sono forniti in coppia: selettore, valore.
- `index2` — int elemento ID o indice zero, come SetGump. Gli argomenti sono forniti in coppia: selettore, valore.
- `index3` — int elemento ID o indice zero, come SetGump. Gli argomenti sono forniti in coppia: selettore, valore.
- `state` — Valore del campo fino a ToString. La casella di controllo include il numero "selezionato"/"true"/diverso da zero; textentry accetta il testo.
- `text` — Valore del campo fino a ToString. La casella di controllo include il numero "selezionato"/"true"/diverso da zero; textentry accetta il testo.
- `state2` — Valore del campo fino a ToString. La casella di controllo include il numero "selezionato"/"true"/diverso da zero; textentry accetta il testo.
- `text2` — Valore del campo fino a ToString. La casella di controllo include il numero "selezionato"/"true"/diverso da zero; textentry accetta il testo.
- `state3` — Valore del campo fino a ToString. La casella di controllo include il numero "selezionato"/"true"/diverso da zero; textentry accetta il testo.
- `text3` — Valore del campo fino a ToString. La casella di controllo include il numero "selezionato"/"true"/diverso da zero; textentry accetta il testo.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias esamina gli argomenti in coppia e chiama SetGumpValue(-1, "checkbox", selettore, valore) per ognuno. Tutti i moduli registrati sono argomenti 2, 4 o 6.
- Il nome UO.Wait non significa attesa: non c'è blocco né coda per futuri gump. Se il campo manca, viene visualizzato un errore. La risposta del pulsante non viene inviata.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Modifica fino a tre campi della casella di controllo del gump corrente.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.WaitGumpCheck(0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteLegacyManualAlias esamina gli argomenti in coppia e chiama SetGumpValue(-1, "checkbox", selettore, valore) per ognuno. Tutti i moduli registrati sono argomenti 2, 4 o 6.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.WaitGumpCheck(0, 1, 1, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il nome UO.Wait non significa attesa: non c'è blocco né coda per futuri gump. Se il campo manca, viene visualizzato un errore. La risposta del pulsante non viene inviata.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.WaitGumpCheck(0, 1, 1, 0, 2, 1);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
