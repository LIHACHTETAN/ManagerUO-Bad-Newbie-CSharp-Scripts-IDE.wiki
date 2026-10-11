[Українська](API-UO-Cast) · [Русский](RU-API-UO-Cast) · [English](EN-API-UO-Cast) · [Deutsch](DE-API-UO-Cast) · [Français](FR-API-UO-Cast) · [Italiano](IT-API-UO-Cast) · [Español](ES-API-UO-Cast) · [繁體中文](ZH-TW-API-UO-Cast) · [日本語](JA-API-UO-Cast) · [한국어](KO-API-UO-Cast)

# UO.Cast

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.Cast(object? arg0);
```

Richiede l'uso di un incantesimo per nome. Esattamente un parametro: spellName, ad esempio UO.Cast("Heal"). Il bersaglio viene selezionato separatamente: con il mouse utilizzando il mirino visualizzato o tramite WaitTargetObject prima di Cast. Accettare una richiesta non conferma un effetto positivo.

## Parametri

- `spellName` - Riga richiesta - il nome inglese dell'incantesimo tra virgolette: "Heal", "Cure", "Greater Heal". I nomi non vengono tradotti insieme all'interfaccia. Il dizionario riconosce anche gli alias incorporati e le parole ortografiche. Il numero ID, inclusa la stringa "29", target, distanza, notorietà, maxZ e attesa non sono parametri di Cast. [Tutti i nomi e le scuole](IT-Spell-Catalog).

## Valore restituito

int: 1/true—il cliente ha accettato la richiesta; 0/false - il nome non viene riconosciuto oppure la richiesta viene rifiutata localmente. Puoi scrivere se UO.Cast("Heal") { ... } o confrontare con 1/true. Questi non sono incantesimi ID o prove di guarigione/danno. Un argomento mancante o aggiuntivo causa un errore. Il comando non prevede la mira e il completamento dell'incantesimo.

## Comportamento

- Forma unica: UO.Cast(spellName). Non ci sono argomenti secondi o successivi. La ricerca di un bersaglio, la preparazione di una risposta, l'attesa e la cancellazione vengono eseguite da comandi separati.
- Per selezionare manualmente, cancella la coda precedente CancelWaitTarget, chiama Cast e fai clic sull'oggetto desiderato con il mirino. Il Cast stesso non cancella la coda: la sceneggiatura avrebbe potuto prepararla in anticipo.
- Per un target automatico, chiama prima WaitTargetObject(serial/alias), poi Cast(name). Questo ordine ti consente di rispondere alla mira rapida del server. Per gli incantesimi senza scopo, non preparare una risposta.
- Il server determina la disponibilità, le risorse, il bersaglio valido, la portata e l'effetto dell'incantesimo. Un esito positivo non fa altro che confermare l'accettazione locale della richiesta.
- La coda preparata potrebbe rimanere incustodita in caso di guasto del server. Rimuovilo CancelWaitTarget dopo un'attesa limitata o un errore locale. Non eseguire altri script in parallelo con target.
- Una richiesta accettata viene aggiornata TicksSpell. Cast non aspetta che HP venga animato, guarito o modificato. Il catalogo ID spiega il protocollo interno, ma non sostituisce il nome nell'argomento.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Cura: seleziona il bersaglio con il mouse - script diretto

**Parametri e flusso di esecuzione:**

- La cura è l'unico argomento a favore di Cast. Dopo il lancio, seleziona il personaggio utilizzando il mirino del gioco. Controlla il guasto del server e il risultato del gioco.

```csharp
UO.CancelWaitTarget();
if (Truth(UO.Cast("Cure")))
{
    UO.Print("Choose the character with the spell cursor");
}
else
{
    UO.Print("Cure request rejected");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Guarigione: obiettivo separato per te stesso - funzione script

**Parametri e flusso di esecuzione:**

- self — argomento WaitTargetObject; La guarigione è l'unico argomento di Cast. 3000 - tre secondi per mirare in questo esempio, non è una garanzia di completamento della guarigione. Infine elimina la risposta rimanente e in caso di fallimento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CancelWaitTarget();
    try
    {
        UO.WaitTargetObject("self");
        if (Truth(UO.Cast("Heal")))
        {
            await Delay(3000);
        }
    }
    finally
    {
        UO.CancelWaitTarget();
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzionalità completa per l'alleato selezionato: classe dello scenario

**Parametri e flusso di esecuzione:**

- spellName, target, cleanupDelayMs - parametri della tua funzione CastAtObject, non sovraccarico UO.Cast. Internamente, Cast accetta solo spellName. ASC converte la stringa ID in un numero; 4000 — ritardo nello svuotamento della coda. true significa accettazione della richiesta, non buon esito del trattamento.

## Incantesimi/Incantesimi

[Incantesimi/Incantesimi](IT-Spell-Catalog)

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
        var target = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(await CastAtObject("Greater Heal", target, 4000)))
        {
            UO.Print("Request sent; verify healing in the game");
        }

        return null;
    }

    async Task<dynamic> CastAtObject(dynamic spellName, dynamic target, dynamic cleanupDelayMs)
    {
        if (!(Truth(UO.Connected())) || Truth(UO.Dead()) || Truth(target <= 0) || !(Truth(UO.Exists(target))))
        {
            return false;
        }

        dynamic accepted = false;
        UO.CancelWaitTarget();
        try
        {
            UO.WaitTargetObject(target);
            accepted = UO.Cast(spellName);
            if (Truth(accepted))
            {
                await Delay(cleanupDelayMs);
            }
        }
        finally
        {
            UO.CancelWaitTarget();
        }

        return accepted;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
