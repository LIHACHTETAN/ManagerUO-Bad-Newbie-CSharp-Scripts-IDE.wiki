[Українська](API-UO-UnsetDress) · [Русский](RU-API-UO-UnsetDress) · [English](EN-API-UO-UnsetDress) · [Deutsch](DE-API-UO-UnsetDress) · [Français](FR-API-UO-UnsetDress) · [Italiano](IT-API-UO-UnsetDress) · [Español](ES-API-UO-UnsetDress) · [繁體中文](ZH-TW-API-UO-UnsetDress) · [日本語](JA-API-UO-UnsetDress) · [한국어](KO-API-UO-UnsetDress)

# UO.UnsetDress

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.UnsetDress(object? arg0);
```

Elimina una voce per un set di vestiti con nome senza rimuovere gli articoli.

## Parametri

- `name` — Nome della stringa del set, ad esempio "viaggio" o "battaglia". I nomi non fanno distinzione tra maiuscole e minuscole. L'abbigliamento e i set di armi sono tenuti separatamente: in entrambi è consentito lo stesso nome. Questa non è una cosa ID o un nome file. Solo SetDress consente l'assenza di un nome: quindi viene registrato un set separato per DressSavedSet/EquipDressSet.

## Valore restituito

void - nessun valore. Chiama su una linea separata; non assegnare il risultato né confrontarlo con true. Il salvataggio e l'eliminazione modificano la voce, non l'attrezzatura.

## Comportamento

- Abbigliamento: strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armi: solo 1 e 2. Capelli, barba, zaino, animale e banca non sono inclusi in questi set.
- Le cose specifiche serial già caricate vengono registrate nei propri livelli. Salvando nuovamente lo stesso nome si sostituisce la voce. Anche gli strati vuoti hanno senso: una volta ripristinati, il corrispondente strato occupato verrà rilasciato nel proprio zaino. Pertanto, un set completamente vuoto salvato rimuove gli elementi dai suoi livelli.
- Il set viene archiviato nello stato di runtime. La chiamata stessa non crea un file e non garantisce che il set verrà trasferito su un altro profilo o su un nuovo runtime. Innanzitutto, salva il set desiderato nel suo stato utilizzato. Il caricamento/salvataggio dello stato generale del client è un meccanismo separato.
- La cancellazione ha effetto solo sulla voce del nome selezionato. Gli oggetti rimangono sul personaggio, altri nomi e altri tipi di set non vengono influenzati. È accettabile cancellare nuovamente una voce mancante. UnsetDress e UnsetArm hanno un nome obbligatorio.
- [UO.SetDress](IT-API-UO-SetDress) · [UO.Dress](IT-API-UO-Dress) · [UO.DressSavedSet](IT-API-UO-DressSavedSet) · [UO.SetArm](IT-API-UO-SetArm) · [UO.Arm](IT-API-UO-Arm) · [UO.DressSpeed](IT-API-UO-DressSpeed)
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Uso diretto - script diretto

**Parametri e flusso di esecuzione:**

- Viene eliminata solo la voce specificata. I vestiti/armi non possono essere rimossi.

```csharp
UO.UnsetDress("travel");
```

### 2. Nomi e modalità query - Funzione script

**Parametri e flusso di esecuzione:**

- I nomi viaggio e battaglia vengono cancellati separatamente. Viene mantenuto lo stesso nome di un diverso tipo di set.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.UnsetDress("travel");
    UO.UnsetDress("battle");
    return null;
}
```

### 3. Script di supporto completo: classe di script

**Parametri e flusso di esecuzione:**

- CleanupSets è una procedura completamente dichiarata per ripulire due nomi propri. il prefisso genera nomi di voci, non percorsi di file.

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
        CleanupSets("mine_");
        return null;
    }

    void CleanupSets(dynamic prefix)
    {
        UO.UnsetDress(prefix + "travel");
        UO.UnsetDress(prefix + "battle");
    }
}
```
