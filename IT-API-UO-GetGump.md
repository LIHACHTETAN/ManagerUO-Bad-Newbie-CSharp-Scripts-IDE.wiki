[Українська](API-UO-GetGump) · [Русский](RU-API-UO-GetGump) · [English](EN-API-UO-GetGump) · [Deutsch](DE-API-UO-GetGump) · [Français](FR-API-UO-GetGump) · [Italiano](IT-API-UO-GetGump) · [Español](ES-API-UO-GetGump) · [繁體中文](ZH-TW-API-UO-GetGump) · [日本語](JA-API-UO-GetGump) · [한국어](KO-API-UO-GetGump)

# UO.GetGump

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetGump(object? arg0);
dynamic UO.GetGump(object? arg0, object? arg1);
dynamic UO.GetGump(object? arg0, object? arg1, object? arg2);
```

Legge un campo del gump del server selezionato. Consente di impostare esplicitamente il selettore della finestra.

## Parametri

- `gumpId` - Opzionale prima int nelle forme (gumpId,identificatore) e (gumpId,identificatore,chiave). int o stringa numerica: cerca prima una corrispondenza esatta GumpID/serial, quindi l'indice con 0. -1 è il gump selezionato da questo script e, se non è presente, l'ultimo nell'elenco corrente. Altri negativi int mantengono 32-bit ID. Questo è un selettore, in contrapposizione al rigoroso GumpIndex in NumGump*.
- `identifier` - string senza distinzione tra maiuscole e minuscole. Tutti i valori e i tipi di risultati supportati sono elencati nella sezione Resi. Il nome sconosciuto restituisce una stringa vuota.
- `key` - Opzionale int, predefinito - 1. Indice con 0 per pulsante/testo/object/comando; questo non è il controllo ID. Un indice negativo e fuori dai limiti risulta in 0 per il pulsante o una stringa vuota per i campi di testo. Altri identificatori non utilizzano la chiave.

## Valore restituito

Il tipo del risultato dipende dall'identificatore. int: buttonlen — numero di pulsanti regolari; button — ButtonID per chiave indice; textlen: numero di elementi di testo disponibili; injid: indice della finestra corrente; risposto — 0 (la cronologia delle risposte non viene memorizzata); inclient — 1 per una finestra live trovata, 0 se assente; objectcount: numero di controlli live, inclusi quelli nidificati. string: serial e gumpid - stringhe esadecimali 0xXXXXXXXX; text — testo dell'elemento nella chiave dell'indice; object — nome del tipo di controllo; comando — descrizione del controllo (tipo, pagina, ID, coordinate, dimensioni e campi supportati). Se non è presente alcuna finestra, gli identificatori numerici danno 0, gli identificatori di stringa danno una stringa vuota. injid=0 è anche un primo indice valido: 0 di per sé non dimostra l'assenza di una finestra. Questo non è Array o Pascal TGumpInfo.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- SelectGump/InfoGump specifica la finestra selezionata solo nel runtime corrente. Se la finestra selezionata viene chiusa, viene utilizzato l'ultimo elemento dell'elenco corrente, che non è necessariamente l'elemento più recente nel tempo.
- textlen/text fa riferimento ai controlli di testo disponibili, non al pool di stringhe originale del pacchetto server. object/command si riferisce all'intero albero dei controlli live. Non è possibile mischiare indici di elenchi diversi.
- Ogni chiamata legge lo stato corrente separatamente. Per serial, GumpID ed elenchi corrispondenti, utilizzare GetGumpInfo.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi ID della finestra selezionata - script diretto

**Parametri e flusso di esecuzione:**

- gumpid e serial restituiscono stringhe già formattate in esadecimale; non è necessario alcun esagono aggiuntivo. Le righe vuote indicano che non è presente alcuna finestra durante la lettura.

```csharp
var id = UO.GetGump("gumpid");
var serial = UO.GetGump("serial");
UO.Print(id + " / " + serial);
```

### 2. Enumerare ButtonID - Funzione script

**Parametri e flusso di esecuzione:**

- buttonlen: numero di pulsanti; i è l'indice della riga da 0 a count-1. pulsante - ID per la risposta, non grafica o indice. Quando cambi finestra, rileggi l'elenco.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.GetGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Leggi il testo dopo la selezione - classe di script

**Parametri e flusso di esecuzione:**

- 0x12345678 è un esempio di GumpID/serial, sostituisci ID con la forma desiderata. text with key=0 legge il primo controllo di testo disponibile; questo è un elenco diverso dal pulsante.
- SelectGump segnala l'assenza della finestra specificata, ma non blocca la successiva lettura: verificare separatamente il gumpid restituito se necessario.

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.GetGump("inclient")))
        {
            var count = UO.GetGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.GetGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
