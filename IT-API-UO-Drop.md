[Українська](API-UO-Drop) · [Русский](RU-API-UO-Drop) · [English](EN-API-UO-Drop) · [Deutsch](DE-API-UO-Drop) · [Français](FR-API-UO-Drop) · [Italiano](IT-API-UO-Drop) · [Español](ES-API-UO-Drop) · [繁體中文](ZH-TW-API-UO-Drop) · [日本語](JA-API-UO-Drop) · [한국어](KO-API-UO-Drop)

# UO.Drop

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.Drop(object? arg0);
int UO.Drop(object? arg0, object? arg1);
int UO.Drop(object? arg0, object? arg1, object? arg2);
dynamic UO.Drop(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Esegue un trasferimento completo dell'oggetto specificato, per impostazione predefinita al suolo sotto il personaggio.

## Parametri

- `object` — Numero di serie di un oggetto/carattere specifico: numero, stringa esadecimale/decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; controllare Exists prima dell'azione.
- `ObjID` — Numero di serie di un oggetto/carattere specifico: numero, stringa esadecimale/decimale, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nome salvato AddObject. Questo non è type. L'oggetto deve essere caricato; controllare Exists prima dell'azione.
- `count` — Numero di unità all'interno di uno stack. 0 o un valore negativo indica l'intero stack; il positivo è limitato dalla quantità disponibile. NON è il numero di stack che limita MassMove. In forma abbreviata senza conteggio è 0.
- `Count` — Numero di unità all'interno di uno stack. 0 o un valore negativo indica l'intero stack; il positivo è limitato dalla quantità disponibile. NON è il numero di stack che limita MassMove. In forma abbreviata senza conteggio è 0.
- `destination` - Solo nella forma con tre argomenti: Seriale del contenitore o nome del set AddObject; backpack/self/my scegli uno zaino, receiving/catchbag - SetCatchBag, e senza di esso uno zaino. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sono validi se risolti nel contenitore corretto. ground or 0 explicitly selects land; -1—the same backpack selector. Un nome sconosciuto o non specificato provoca un errore prima che l'elemento venga acquisito. Senza un argomento relativo alla destinazione, viene utilizzato lo zaino.
- `X` - Solo nella forma a cinque argomenti: destinazione del mondo X sulla terra.
- `Y` - Mondo Y per la forma a cinque argomenti.
- `Z` - Altezza mondiale per la forma a cinque argomenti.

## Valore restituito

int 1—richiesta di trasferimento completo accettata dal cliente; 0 - fallito. La forma compatibile con cinque argomenti ha metadati object?, ma in realtà restituisce anche int 1/0. Questo non è un reset del DragItem precedentemente preso: usa DropItem per questo.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

## Comportamento

- Vengono registrati i moduli con argomenti 1, 2, 3 e 5. Non esiste un modulo con quattro argomenti.
- Drop(oggetto) sposta l'intera pila sul terreno sottostante; Drop(item,count) specifica le unità; Drop(elemento,conteggio,destinazione) consente il contenitore.
- Drop(oggetto,conteggio,X,Y,Z) significa sempre terra. Per un contenitore con coordinate gump, utilizzare MoveItem.
- Si applicano restrizioni su sollevamento, DropCheckCoord e controllo del server. Il team non attende la conferma separata della consegna.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. L'intero stack è sotto i tuoi piedi: una sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- object=bottino tramite AddObject, conteggio=0 per impostazione predefinita.
- Destinazione: il punto attuale del personaggio sul terreno.

```csharp
var ok = UO.Drop("loot");
```

### 2. Cinque unità in uno zaino - funzione script

**Parametri e flusso di esecuzione:**

- count=5 unità di uno stack; destinazione=backpack.
- Il terzo argomento qui è un contenitore, non X.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

### 3. Punto esplicito sul terreno - classe scenario

**Parametri e flusso di esecuzione:**

- Sostituisci ObjID con il tuo serial; Count=0 intero stack; X/Y/Z=1445/1690/0.
- Per questo modulo, il terzo valore è X. Il Drag preliminare non è necessario.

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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```
