[Українська](API-UO-AddToSystemJournalEx) · [Русский](RU-API-UO-AddToSystemJournalEx) · [English](EN-API-UO-AddToSystemJournalEx) · [Deutsch](DE-API-UO-AddToSystemJournalEx) · [Français](FR-API-UO-AddToSystemJournalEx) · [Italiano](IT-API-UO-AddToSystemJournalEx) · [Español](ES-API-UO-AddToSystemJournalEx) · [繁體中文](ZH-TW-API-UO-AddToSystemJournalEx) · [日本語](JA-API-UO-AddToSystemJournalEx) · [한국어](KO-API-UO-AddToSystemJournalEx)

# UO.AddToSystemJournalEx

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.AddToSystemJournalEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Visualizza una linea locale nella finestra di gioco e registra una visualizzazione approssimativa del disegno specificato. Utile per messaggi diagnostici di script distinguibili.

## Parametri

- `TextColor` — Colore del testo nel formato 0xRRGGBB, non UO hue. Il canale alfa non viene utilizzato. Esempio 0xFF8800 - arancione; il motore seleziona il colore più vicino dalla tavolozza UO.
- `BGColor` - Numero negativo - sfondo predefinito; non negativo - RGB 0xRRGGBB. Lo sfondo richiesto viene scritto nell'output di IDE, ma nella finestra di gioco non viene disegnato un rettangolo colorato separato dietro la linea.
- `FontSize` — Dimensione richiesta in punti: il valore <= 0 è sostituito da 10, quindi viene applicato l'intervallo 4..72. Il numero del carattere del gioco viene calcolato come intero come (dimensione + 1) / 3; Non esiste una dimensione esatta del desktop nella finestra di gioco.
- `FontName` - Nome del carattere per scrivere le informazioni di progettazione sull'output IDE. Lo spazio bianco attorno ai bordi viene rimosso; il valore vuoto significa Consolas. Questo comando non carica un carattere Windows arbitrario nella finestra del gioco.

## Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

## Comportamento

- Sono richiesti tutti e cinque gli argomenti: Testo, TextColor, BGColor, FontSize, FontName. Il testo è visibile localmente; in IDE viene inoltre salvato il disegno richiesto. Il colore dello sfondo e il nome del carattere sono spunti di progettazione e non è garantito che vengano riprodotti esattamente. ConColor non modifica il RGB passato esplicitamente.
- Il messaggio va nell'area in basso a sinistra della finestra di gioco e nel registro locale. Una copia è disponibile nell'output IDE. Nel registro generale del manager, attiva il filtro dei messaggi script: la voce è disponibile senza la finestra di gioco. Il filtro dei messaggi del sistema server non seleziona tali record. Il pacchetto vocale di rete non viene inviato. Per la scritta sopra la testa c'è UO.CharPrint.
- [UO.Print](IT-API-UO-Print) · [UO.CharPrint](IT-API-UO-CharPrint) · [UO.ClientPrintEx](IT-API-UO-ClientPrintEx) · [UO.AddToSystemJournalEx](IT-API-UO-AddToSystemJournalEx)

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. UO.AddToSystemJournalEx - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Messaggio arancione, sfondo predefinito - 1, dimensione 12: questo rende il carattere del gioco 4. Consolas è memorizzato nelle informazioni IDE. Il colore può variare dall'esatto RGB a causa della tavolozza del gioco.

```csharp
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

### 2. UO.AddToSystemJournalEx — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- Un valore BGColor positivo di 0x112233 memorizza la richiesta di background in IDE. Poiché viene utilizzato FontSize=0 10, FontName vuoto diventa Consolas. Nella finestra di gioco, lo sfondo non viene dipinto secondo questo parametro.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "");
    return null;
}
```

### 3. UO.AddToSystemJournalEx - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- ReportCount è una procedura completamente dichiarata. Segnala solo le variazioni di quantità, selezionando il verde RGB per aumentare e il rosso per diminuire. Restituisce una nuova quantità per il confronto successivo; il risultato appartiene a ReportCount, non a AddToSystemJournalEx.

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
        var previous = 10;
        previous = ReportCount(previous, 12);
        return null;
    }

    dynamic ReportCount(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            var textColor = 0xCC3333;
            if (Truth(current > previous))
            {
                textColor = 0x33AA66;
            }

            UO.AddToSystemJournalEx("Count: " + Convert.ToString(current), textColor, -1, 10, "Consolas");
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
