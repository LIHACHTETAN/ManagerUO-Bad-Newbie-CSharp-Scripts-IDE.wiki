[Українська](API-UO-LastStatusY) · [Русский](RU-API-UO-LastStatusY) · [English](EN-API-UO-LastStatusY) · [Deutsch](DE-API-UO-LastStatusY) · [Français](FR-API-UO-LastStatusY) · [Italiano](IT-API-UO-LastStatusY) · [Español](ES-API-UO-LastStatusY) · [繁體中文](ZH-TW-API-UO-LastStatusY) · [日本語](JA-API-UO-LastStatusY) · [한국어](KO-API-UO-LastStatusY)

# UO.LastStatusY

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.LastStatusY();
```

Restituisce la coordinata Y memorizzata dell'ultimo oggetto di stato accettato.

## Parametri

Non ci sono parametri.

## Valore restituito

int è la coordinata Y salvata, non un pixel della finestra di stato e non un bool. Prima del primo status o dopo aver ripulito il mondo - 0; è ammissibile anche la coordinata 0 stessa. Seleziona UO.LastStatus() per distinguere tra le voci mancanti.

## Comportamento

- Nessun parametro. La lettura non invia pacchetti, non apre una finestra o attende una risposta. UO.GetStatus(id), RequestStats e UpdateObject richiedono solo dati: l'invio non modifica LastStatus.
- Il pacchetto ricevuto 0x11 memorizza serial e X/Y conosciuti dal client insieme in World per tutti gli script. Un oggetto sconosciuto/distrutto e un pacchetto base incompleto non sostituiscono la voce. Pacchetti successivi di altri oggetti potrebbero sostituirlo.
- X/Y è un'istantanea dell'Entità al momento della ricezione, non la posizione attuale. Per mobile queste sono celle del mondo; per un oggetto all'interno di un contenitore, queste potrebbero essere le coordinate del contenuto. Il pacchetto di stato stesso non trasmette X/Y. Lo spostamento/rimozione di un oggetto dopo la ricezione non modifica l'immagine; World.Clear lo reimposta. Per le coordinate attuali di un elemento esistente, utilizzare GetX/GetY.
- Le singole chiamate non formano un'istantanea atomica; il server può aggiornare il record tra di loro. L'uguaglianza serial non dimostra una nuova risposta specifica alla tua domanda. laststatus senza parentesi è un valore integrato attivo se lo script non lo ha sovrascritto con una variabile; UO.LastStatus() è una funzione registrata.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi l'ultimo valore - script diretto

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta. Per serial, HEX conserva la comoda notazione esadecimale; per la coordinata Convert.ToString stampa il numero. La chiamata non seleziona un oggetto.

```csharp
var value = UO.LastStatusY();
UO.Print("Saved value: " + Convert.ToString(value));
```

### 2. Interroga lo stato e leggi i dati noti - funzione script

**Parametri e flusso di esecuzione:**

- soggetto — serial self. 500 è una pausa in millisecondi, scelta solo ad esempio. Non garantisce una risposta: viene mostrato il record corrente, che potrebbe rimanere vecchio o appartenere ad un altro oggetto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusY();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Assistente completo ReadSavedStatus - Classe di script

**Parametri e flusso di esecuzione:**

- expectedId - serial, salvato in Principale. L'aiutante è completamente definito di seguito; -1 significa che la voce selezionata non esiste più e non è il risultato del comando stesso. Il controllo prima/dopo riduce il rischio di mescolare gli oggetti, ma non garantisce l'atomicità durante l'aggiornamento dello stesso serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusY();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
