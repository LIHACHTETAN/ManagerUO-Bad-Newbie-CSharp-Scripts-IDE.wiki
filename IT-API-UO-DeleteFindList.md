[Українська](API-UO-DeleteFindList) · [Русский](RU-API-UO-DeleteFindList) · [English](EN-API-UO-DeleteFindList) · [Deutsch](DE-API-UO-DeleteFindList) · [Français](FR-API-UO-DeleteFindList) · [Italiano](IT-API-UO-DeleteFindList) · [Español](ES-API-UO-DeleteFindList) · [繁體中文](ZH-TW-API-UO-DeleteFindList) · [日本語](JA-API-UO-DeleteFindList) · [한국어](KO-API-UO-DeleteFindList)

# UO.DeleteFindList

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.DeleteFindList(object? arg0);
void UO.DeleteFindList(object? arg0, object? arg1);
void UO.DeleteFindList(object? arg0, object? arg1, object? arg2);
```

Rimuove tutte le definizioni che corrispondono al prefisso list, list/type o list/type/color specificato. Ti permette di rimuovere un tipo di oggetto o uno specifico hue, mantenendo il resto delle regole impostate.

## Parametri

- `list` — Il nome del set di regole, ad esempio "bottino". Passa la stringa senza |: questo carattere viene utilizzato come separatore all'interno del record. Il nome non fa distinzione tra maiuscole e minuscole. Questo non è un contenitore serial o un array di elementi trovati.
- `type` - Immagine/type di un oggetto o body mobile, non il suo serial. Tipicamente int 0..65535, incluso 0x0EED; -1 o 0xFFFF significa qualsiasi type durante la ricerca. Fornire un valore per voce. Diversi tipi vengono aggiunti da chiamate separate. Per eliminare, viene confrontato il testo del campo; saltando si cancellano tutte le voci dei nomi.
- `color` — Tonalità di un oggetto/corpo, non RGB. int 0..65535; 0 - normale hue 0, -1 o 0xFFFF - qualsiasi. In AddFindList, saltare il colore significa qualsiasi hue durante la ricerca. Per l'eliminazione, questo è un campo letterale, non un carattere jolly: -1 elimina solo le voci con -1 memorizzate esplicitamente. L'omissione del colore rimuove tutte le voci dell'elenco/type indipendentemente da hue.

## Valore restituito

void: nessun valore restituito. Non assegnare la chiamata a una variabile e non testarla su true/1. Lo stato delle definizioni può essere dedotto UO.InfoFindList(); la ricerca stessa viene avviata separatamente tramite UO.FindList().

## Comportamento

- Le definizioni sono nello stato del runtime dello script specificato. Un altro runtime indipendente ha il proprio set; chiudendo la finestra IDE non si cancellano queste regole. Questo non è un file di impostazioni o un elenco di oggetti di gioco globali.
- AddFindList aggiunge la voce alla fine; le ripetizioni non vengono cancellate. Per riapprovvigionare il tuo kit, chiama prima ClearFindList("nome"). La modifica delle definizioni non cancella FindItem/FindCount/GetFoundItems che sono già state ricevute.
- Il record memorizza i campi di testo. Il letterale numerico 0x0EED è memorizzato come "3821", la stringa "0x0EED" è memorizzata come "0x0EED". La ricerca converte entrambe le opzioni in un numero e DeleteFindList confronta il testo memorizzato. Utilizza lo stesso modulo per aggiungere ed eliminare.
- Il nome sconosciuto in FindList non è un set registrato vuoto: il motore tenta di analizzarlo come un elenco di tipi numerici. Un nome non numerico provoca un errore di conversione. Dopo aver eliminato l'ultima voce, crea un nuovo set prima di cercare quel nome.
- DeleteFindList(list,type,-1) non cancella il record a due parametri AddFindList(list,type): non ha un terzo campo. I duplicati corrispondenti vengono tutti eliminati; una corrispondenza inesistente non cambia nulla.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Escludi tutti i colori dello stesso tipo - script diretto

**Parametri e flusso di esecuzione:**

- Due argomenti rimuovono entrambe le voci gold: sia qualsiasi hue che hue 0x0044.

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Rimuovi solo una hue - funzione script

**Parametri e flusso di esecuzione:**

- Tre argomenti: colori, graphic oro, specifico hue. Tutto ciò che rimane è hue 0. In altri set questo graphic non viene rimosso.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

### 3. Rimuovi l'intero set e crea una sostituzione - Classe di script

**Parametri e flusso di esecuzione:**

- Un argomento rimuove tutte le vecchie voci. Se le regole erano specificate dalla riga "0x0190", cancellale con la stessa riga o cancella il set per nome.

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```
