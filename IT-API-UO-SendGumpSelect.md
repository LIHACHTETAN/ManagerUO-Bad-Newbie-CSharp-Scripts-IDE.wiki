[Українська](API-UO-SendGumpSelect) · [Русский](RU-API-UO-SendGumpSelect) · [English](EN-API-UO-SendGumpSelect) · [Deutsch](DE-API-UO-SendGumpSelect) · [Français](FR-API-UO-SendGumpSelect) · [Italiano](IT-API-UO-SendGumpSelect) · [Español](ES-API-UO-SendGumpSelect) · [繁體中文](ZH-TW-API-UO-SendGumpSelect) · [日本語](JA-API-UO-SendGumpSelect) · [한국어](KO-API-UO-SendGumpSelect)

# UO.SendGumpSelect

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.SendGumpSelect(object? arg0);
int UO.SendGumpSelect(object? arg0, object? arg1);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2);
int UO.SendGumpSelect(object? arg0, object? arg1, object? arg2, object? arg3);
```

Invia il ButtonID per il server gump selezionato.

## Parametri

- `triggerId` - int o stringa numerica - ButtonID del server. 0 solitamente significa chiusura/fallimento, ma l'azione esatta è determinata dal server. Non è richiesto un ButtonID visibile nell'albero.
- `gumpIndex` — Obbligatorio int — indice del server attivo gump, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; controlla GetGumpID/GetGumpSerial prima di agire. Utilizzato solo nella forma a due argomenti (gumpIndex, triggerId).
- `serial` — Nelle forme argomento 3/4, il bit numerico 32 serial. 0 o -1 disabilita il filtro serial; i restanti numeri, compresi quelli negativi con il bit più significativo, vengono confrontati esattamente.
- `gumpId` — Nei moduli argomento 3/4, il GumpID numerico a 32-bit. 0 o -1 disabilita il filtro GumpID. Sono consentite stringhe esadecimali; i nomi AddObject non sono consentiti qui.
- `timeout` — Quarto argomento facoltativo, int millisecondi di attesa per una coppia ID corrispondente. Per impostazione predefinita, 0 è un tentativo immediato; il negativo è limitato a 0. Ricontrollare l'intervallo 20 ms.

## Valore restituito

int — 1, se viene trovato un gump del server live e viene richiamata la risposta; 0 se la finestra non viene trovata prima della scadenza del timeout. Non restituisce il ID selezionato e non attende la conferma del risultato da parte del server.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Un argomento seleziona il gump precedentemente selezionato da questo script; se è chiuso/non selezionato - l'ultimo elemento dell'elenco corrente. Due argomenti specificano un indice rigoroso. Tre/quattro - una coppia di ID con filtri.
- La selezione e la chiamata di una risposta avvengono in una richiesta del thread di gioco. L'attesa viene annullata interrompendo la procedura. Non confondere la risposta diretta del server con il cambio di pagina: il pulsante SwitchPage richiede NumGumpButton.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Rispondi alla finestra selezionata - script diretto

**Parametri e flusso di esecuzione:**

- SelectGump seleziona il tipo/serial 0x12345678 oppure segnala assenza; 100 - ID pulsante.
- Se non c'è più una finestra selezionata, il modulo con un argomento utilizza l'ultima finestra disponibile. Per un'identità rigorosa, utilizzare un modulo con due ID.

```csharp
UO.SelectGump(0x12345678);
var sent = UO.SendGumpSelect(100);
UO.Print(Convert.ToString(sent));
```

### 2. Rispondi alla prima voce dell'elenco - funzione script

**Parametri e flusso di esecuzione:**

- 0 — indice, 100 — ButtonID. Questo non è serial=0 e non GumpID=100.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sent = UO.SendGumpSelect(0, 100);
    if (Truth(sent == 0))
    {
        UO.Print("No gump at index zero");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Rispondi in modo specifico alla finestra dallo snapshot - classe script

**Parametri e flusso di esecuzione:**

- info[0] - serial, info[1] - GumpID, 100 - ButtonID. La modifica dell'indice non reindirizzerà la risposta a un tipo/proprietario diverso.
- I valori Serial/GumpID 0/-1 sono filtri non vincolati; le coppie identiche non distinguono le istanze riaperte.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            var sent = UO.SendGumpSelect(info[0], info[1], 100);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Aspettatevi un tipo specifico: script diretto

**Parametri e flusso di esecuzione:**

- 0 disabilita il filtro serial; 0x87654321 — esatto ID con il bit più significativo; 100 — pulsante; 2000 — attesa massima in ms. Non utilizzato come carattere jolly incondizionato.

```csharp
var sent = UO.SendGumpSelect(0, 0x87654321, 100, 2000);
UO.Print(Convert.ToString(sent));
```
