[Українська](API-UO-GetGumpInfo) · [Русский](RU-API-UO-GetGumpInfo) · [English](EN-API-UO-GetGumpInfo) · [Deutsch](DE-API-UO-GetGumpInfo) · [Français](FR-API-UO-GetGumpInfo) · [Italiano](IT-API-UO-GetGumpInfo) · [Español](ES-API-UO-GetGumpInfo) · [繁體中文](ZH-TW-API-UO-GetGumpInfo) · [日本語](JA-API-UO-GetGumpInfo) · [한국어](KO-API-UO-GetGumpInfo)

# UO.GetGumpInfo

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetGumpInfo(object? arg0);
```

Restituisce un'istantanea coerente degli identificatori e degli elementi di un singolo server gump.

## Parametri

- `GumpIndex` — Obbligatorio int — indice del server attivo gump, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; controlla GetGumpID/GetGumpSerial prima di agire.

## Valore restituito

Array - esattamente cinque elementi: [0] int serial; [1] int GumpID; [2] Array<string> di testi non vuoti; [3] Array<string> descrizioni di pulsanti regolari; [4] Array<string> di descrizioni di tutti gli elementi viventi, compresi quelli nidificati. Un gump non valido/chiuso o ignorato da questo script produce un array vuoto []. ID con il bit più significativo è rappresentato da un int negativo. Un array di testo vuoto di per sé non significa che non ci sia una finestra.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- L'intera istantanea viene copiata in una richiesta del thread di gioco. La modifica/chiusura della finestra dopo il ritorno non modifica l'array salvato.
- La descrizione del controllo indica il tipo, la pagina, ID, X/Y, dimensioni. I pulsanti contengono inoltre ButtonID, azione, toPage e graphic; interruttori - ID, selezionato, inattivo/attivo. I testi possono contenere spazi e =; La stringa non può essere analizzata incondizionatamente tramite spazi.
- AddGumpIgnoreByID/AddGumpIgnoreBySerial nasconde il risultato di questa sola lettura nello script corrente; ClearGumpsIgnore rimuove questi filtri. GetGumpsCount non diminuisce.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi entrambi ID - script diretto

**Parametri e flusso di esecuzione:**

- GumpIndex=0 — il primo server gump. Il controllo della lunghezza protegge l'accesso ai campi della finestra mancanti.
- info[0] — serial, info[1] — GumpID; entrambi appartengono alla stessa registrazione.

```csharp
var info = UO.GetGumpInfo(0);
if (Truth(ArrayLength(info) == 5))
{
    UO.Print("Serial=" + Hex(info[0]));
    UO.Print("GumpID=" + Hex(info[1]));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Elenca i ButtonID reali - funzione dello script

**Parametri e flusso di esecuzione:**

- info[3] — array di descrizioni dei pulsanti; il campo ButtonID nella riga specifica ID per la risposta. i è solo l'indice della riga, non il ButtonID.
- I pulsanti di opzione sono pulsanti di opzione e vengono visualizzati in info[4], non nell'elenco dei pulsanti normali.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var info = UO.GetGumpInfo(0);
    if (Truth(ArrayLength(info) == 5))
    {
        var buttons = info[3];
        var i = 0;
        while (Truth(i < ArrayLength(buttons)))
        {
            UO.Print(buttons[i]);
            i = i + 1;
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Salva il testo fino alla chiusura: classe di script

**Parametri e flusso di esecuzione:**

- info[2] - copia dei testi. La chiusura è consentita solo per la finestra non inibita NoClose.
- La chiusura non cancella i testi salvati; Per una finestra esistente è accettabile anche un array di testi vuoto.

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
            var texts = info[2];
            UO.CloseSimpleGump(0);
            if (Truth(ArrayLength(texts) > 0))
            {
                UO.Print(texts[0]);
            }
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
