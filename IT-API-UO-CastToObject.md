[Українська](API-UO-CastToObject) · [Русский](RU-API-UO-CastToObject) · [English](EN-API-UO-CastToObject) · [Deutsch](DE-API-UO-CastToObject) · [Français](FR-API-UO-CastToObject) · [Italiano](IT-API-UO-CastToObject) · [Español](ES-API-UO-CastToObject) · [繁體中文](ZH-TW-API-UO-CastToObject) · [日本語](JA-API-UO-CastToObject) · [한국어](KO-API-UO-CastToObject)

# UO.CastToObject

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.CastToObject(object? arg0, object? arg1);
```

Posiziona un oggetto bersaglio in attesa e invia un incantesimo per nome o numerico ID.

## Parametri

- `SpellName` - string con il nome dell'incantesimo, incluso il carattere di sottolineatura al posto dello spazio, o un numero ID per bridge.Cast.
- `ObjID` — Numero seriale dell'oggetto o nome supportato di self/backpack/lasttarget/oggetto salvato; le stringhe numeriche e le stringhe 0x vengono risolte dal runtime.

## Valore restituito

risultato int/booleano 1 — il client ha accettato la richiesta Cast; 0: richiesta respinta. Il successo dell'incantesimo non è confermato dal server.

## Comportamento

- La forma della stringa passa attraverso CastAtTarget; la forma numerica mette WaitTargetObject, quindi bridge.Cast. Se Cast fallisce, il target in sospeso viene annullato. Dopo l'accettazione, ticksSpell viene aggiornato.
- Il bridge rifiuta spellId non positivo, nessuna connessione e carattere morto. Il timer segna l'invio, non la fine del cast; il risultato dell'impatto sull'oggetto dipende dal server.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Regalati te stesso: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Heal rende self la destinazione del successivo cursore del server.

```csharp
var accepted = UO.CastToObject("Heal", "self");
UO.Print(Convert.ToString(accepted));
```

### 2. Numerico ID - funzione dello script

**Parametri e flusso di esecuzione:**

- La forma numerica passa ID 4 al client; 1 significa inviare una richiesta.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastToObject(4, UO.Self());
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

### 3. Controlla Oggetto selezionato - Classe script

**Parametri e flusso di esecuzione:**

- Il controllo dell'esistenza locale aiuta a evitare l'utilizzo di un lasttarget mancante.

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
        var target = UO.LastTarget();
        if (Truth(UO.Exists(target)))
        {
            var accepted = UO.CastToObject("Greater Heal", target);
            UO.Print(Convert.ToString(accepted));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
