[Українська](API-UO-ClientPrintEx) · [Русский](RU-API-UO-ClientPrintEx) · [English](EN-API-UO-ClientPrintEx) · [Deutsch](DE-API-UO-ClientPrintEx) · [Français](FR-API-UO-ClientPrintEx) · [Italiano](IT-API-UO-ClientPrintEx) · [Español](ES-API-UO-ClientPrintEx) · [繁體中文](ZH-TW-API-UO-ClientPrintEx) · [日本語](JA-API-UO-ClientPrintEx) · [한국어](KO-API-UO-ClientPrintEx)

# UO.ClientPrintEx

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.ClientPrintEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

Crea un'iscrizione visibile solo a te sopra l'oggetto caricato: ad esempio, un segno del bersaglio selezionato o un avvertimento sopra il tuo personaggio. Questo non è il discorso del personaggio o il messaggio nella parte inferiore della finestra di gioco.

## Parametri

- `SenderID` è il seriale dell'oggetto, non graphic/type o una coordinata. UO.CharPrint nella forma a tre argomenti comprende anche self, lasttarget e i nomi degli oggetti memorizzati. Per SenderID in UO.ClientPrintEx utilizzare un numero, ad esempio UO.Hex2Int(UO.GetSerial("self")); gli alias di stringa non vengono risolti come oggetti lì.
- `Color` è UO hue, non RGB. Vengono presi i bit 16 meno significativi del numero; 0x0044 è un esempio. -1 diventa 0xFFFF invece di significare "qualsiasi colore". Il colore ConColor non è utilizzato qui.
- `Font`: numero del carattere UO, non la dimensione in punti o il nome del carattere di Windows. Il numero è limitato all'intervallo 0..255; La disponibilità di un carattere specifico dipende dai file di gioco. Nell'esempio, 3 è il numero del carattere normale.

## Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

## Comportamento

- L'oggetto deve esistere nel mondo caricato e non essere eliminato; il testo vuoto o il target mancante non vengono disegnati. Il comando non scarica l'oggetto dal server. Il server e gli altri giocatori non ricevono questo messaggio. Senza la finestra di gioco, l'iscrizione non è visibile al mondo; non sostituisce il syslog del manager.
- UO.CharPrint(color, msg) seleziona il suo personaggio. UO.CharPrint(id, color, msg) seleziona l'oggetto specificato. Entrambe le forme utilizzano il carattere 3. UO.ClientPrintEx richiede tutti e quattro gli argomenti nell'ordine SenderID, Colore, Carattere, Testo.
- Il numero del carattere è UO, non la dimensione in punti o il nome del carattere di Windows. Il numero è limitato all'intervallo 0..255; La disponibilità di un carattere specifico dipende dai file di gioco. Nell'esempio, 3 è il numero del carattere normale.
- GetSerial restituisce una stringa esadecimale. Hex2Int lo trasforma in un int prima di confrontarlo con il numero 0; la stringa "0x00000000" non può essere selezionata come numero 0.
- [UO.Print](IT-API-UO-Print) · [UO.CharPrint](IT-API-UO-CharPrint) · [UO.ClientPrintEx](IT-API-UO-ClientPrintEx) · [UO.AddToSystemJournalEx](IT-API-UO-AddToSystemJournalEx)

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. UO.ClientPrintEx - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La prima forma CharPrint posiziona Ready sopra il suo carattere. ClientPrintEx lo riceve serial tramite UO.Hex2Int(UO.GetSerial("self")) e passa esplicitamente il carattere a 3. L'iscrizione non include alcuna modalità di gioco.
- GetSerial restituisce una stringa esadecimale. Hex2Int lo trasforma in un int prima di confrontarlo con il numero 0; la stringa "0x00000000" non può essere selezionata come numero 0.

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

### 2. UO.ClientPrintEx — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- target — serial dell'ultimo target. Zero significa che non c'è nessuno da taggare in questo esempio. Target selezionato - solo firma locale: il target non viene attaccato e il target del server attivo non viene riempito.
- GetSerial restituisce una stringa esadecimale. Hex2Int lo trasforma in un int prima di confrontarlo con il numero 0; la stringa "0x00000000" non può essere selezionata come numero 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.ClientPrintEx - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- ShowWeightWarning è dichiarato integralmente di seguito. Confronta il peso con un limite positivo noto e riscrive il suo personaggio solo quando è sovraccarico; non butta via niente. Convert.ToString trasforma il peso in testo.
- GetSerial restituisce una stringa esadecimale. Hex2Int lo trasforma in un int prima di confrontarlo con il numero 0; la stringa "0x00000000" non può essere selezionata come numero 0.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
