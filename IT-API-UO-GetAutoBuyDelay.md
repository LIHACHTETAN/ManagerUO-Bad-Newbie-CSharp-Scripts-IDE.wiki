[Українська](API-UO-GetAutoBuyDelay) · [Русский](RU-API-UO-GetAutoBuyDelay) · [English](EN-API-UO-GetAutoBuyDelay) · [Deutsch](DE-API-UO-GetAutoBuyDelay) · [Français](FR-API-UO-GetAutoBuyDelay) · [Italiano](IT-API-UO-GetAutoBuyDelay) · [Español](ES-API-UO-GetAutoBuyDelay) · [繁體中文](ZH-TW-API-UO-GetAutoBuyDelay) · [日本語](JA-API-UO-GetAutoBuyDelay) · [한국어](KO-API-UO-GetAutoBuyDelay)

# UO.GetAutoBuyDelay

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetAutoBuyDelay();
```

Legge l'attuale ritardo di acquisto automatico dal profilo cliente.

## Parametri

Non ci sono parametri.

## Valore restituito

int: ritardo corrente in millisecondi. I valori scritti dal setter sono limitati a 0…65535. 0 significa nessun ritardo aggiuntivo; questo non è un errore Se non è presente alcun profilo caricato, viene restituito 3. La lettura non restituisce la quantità dell'articolo né conferma la transazione.

## Comportamento

- L'impostazione è generale per il profilo corrente: le modifiche in un altro script o UI saranno visibili la prossima volta che lo leggerai. Zero è un'impostazione valida, non un segno di dati mancanti e non un motivo per ripristinare la vecchia cache degli script.
- Il valore predefinito è 3 ms. Dopo aver inviato un'operazione automatica, il gestore imposta l'ora per la successiva operazione consentita. Gli elenchi fornitori arrivati ​​prima non vengono elaborati da questo passaggio; getter non attiva un'attesa e non invia un acquisto/vendita.
- Questo non è un ritardo di MassMove, Drag/Drop o trading manuale. Il nuovo valore viene applicato quando si pianifica il ritardo successivo; il momento già assegnato non viene ricalcolato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Visualizza il ritardo corrente - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti. ritardo: tempo in millisecondi.
- Il valore riflette il profilo al momento della chiamata. La var salvata non verrà aggiornata in seguito.

```csharp
var delay = UO.GetAutoBuyDelay();
UO.Print("Delay ms: " + Convert.ToString(delay));
```

### 2. Modifica l'impostazione e leggi il valore limitato - funzione script

**Parametri e flusso di esecuzione:**

- il setter ottiene 70000 ms; il massimo consentito è 65535. Nell'esempio viene modificata l'impostazione del profilo.
- effettivo deve contenere 65535 quando il profilo viene caricato. Getter restituisce il valore vincolato effettivo anziché l'argomento originale 70000.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoBuyDelay(70000);
    var actual = UO.GetAutoBuyDelay();
    UO.Print(Convert.ToString(actual));
    return null;
}
```

### 3. Distinguere tra ritardo zero e diverso da zero: classe di scenario

**Parametri e flusso di esecuzione:**

- Lo zero viene controllato esplicitamente. Questo esempio non modifica il profilo.
- La latenza zero non significa che l'operazione è stata completata. Per l'esito della transazione, controlla gli oggetti del gioco.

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
        var current = UO.GetAutoBuyDelay();
        if (Truth(current == 0))
        {
            UO.Print("No additional delay");
        }
        else
        {
            UO.Print("Delay: " + Convert.ToString(current) + " ms");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
