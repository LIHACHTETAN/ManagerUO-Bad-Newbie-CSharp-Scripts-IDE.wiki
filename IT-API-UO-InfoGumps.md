[Українська](API-UO-InfoGumps) · [Русский](RU-API-UO-InfoGumps) · [English](EN-API-UO-InfoGumps) · [Deutsch](DE-API-UO-InfoGumps) · [Français](FR-API-UO-InfoGumps) · [Italiano](IT-API-UO-InfoGumps) · [Español](ES-API-UO-InfoGumps) · [繁體中文](ZH-TW-API-UO-InfoGumps) · [日本語](JA-API-UO-InfoGumps) · [한국어](KO-API-UO-InfoGumps)

# UO.InfoGumps

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.InfoGumps();
void UO.InfoGumps(object? arg0);
```

Senza argomenti, apre un elenco di server gump attivi; con un argomento: un ispettore dettagliato del gump selezionato.

## Parametri

- `gump` - Selettore finestra opzionale. int o stringa numerica: cerca prima una corrispondenza esatta GumpID/serial, quindi l'indice con 0. -1 è il gump selezionato da questo script e, se non è presente, l'ultimo nell'elenco corrente. Gli altri int negativi mantengono il bit 32 ID. Questo è un selettore, in contrapposizione al rigoroso GumpIndex in NumGump*.

## Valore restituito

void: non restituisce nulla. Il risultato non può essere interpretato come conferma del server o bool.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- L'ispettore mostra serial/GumpID, posizione, dimensioni, pagine, pulsanti e il loro ButtonID, interruttori, campi di input e albero di controllo. Il testo può essere selezionato e copiato.
- InfoGump senza argomenti utilizza la finestra selezionata/ultima. InfoGumps senza argomenti mostra la tabella degli indici e ID di tutte le finestre. L'argomento per entrambi i comandi apre un ispettore dettagliato di una finestra.
- L'apertura dell'ispettore dettagliato rende il gump esaminato selezionato per SendGumpSelect(buttonId). Se non è presente alcuna finestra, viene visualizzato un messaggio; questo non restituisce bool.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Apri ispettore - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti: InfoGump mostra la finestra selezionata/ultima, InfoGumps mostra l'elenco delle finestre.

```csharp
UO.InfoGumps();
```

### 2. Esplora la funzione script specifica ID

**Parametri e flusso di esecuzione:**

- 0x87654321 è un esempio di ID con il bit più significativo. Viene confrontato esattamente e non sostituito dall'ultima finestra.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoGumps(0x87654321);
    return null;
}
```

### 3. Visualizza l'elenco, quindi una specifica classe di script di finestra

**Parametri e flusso di esecuzione:**

- La prima chiamata mostra l'elenco. Successivamente viene letto il GumpID della prima finestra e si apre l'ispettore dettagliato; se ID sono uguali verrà selezionata la prima corrispondenza.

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
        UO.InfoGumps();
        if (Truth(UO.GetGumpsCount() > 0))
        {
            var id = UO.GetGumpID(0);
            UO.InfoGump(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
