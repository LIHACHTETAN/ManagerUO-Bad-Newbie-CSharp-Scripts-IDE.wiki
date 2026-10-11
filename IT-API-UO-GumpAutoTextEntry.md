[Українська](API-UO-GumpAutoTextEntry) · [Русский](RU-API-UO-GumpAutoTextEntry) · [English](EN-API-UO-GumpAutoTextEntry) · [Deutsch](DE-API-UO-GumpAutoTextEntry) · [Français](FR-API-UO-GumpAutoTextEntry) · [Italiano](IT-API-UO-GumpAutoTextEntry) · [Español](ES-API-UO-GumpAutoTextEntry) · [繁體中文](ZH-TW-API-UO-GumpAutoTextEntry) · [日本語](JA-API-UO-GumpAutoTextEntry) · [한국어](KO-API-UO-GumpAutoTextEntry)

# UO.GumpAutoTextEntry

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.GumpAutoTextEntry(object? arg0, object? arg1);
```

Imposta il valore dell'elemento una volta nel primo gump del server adatto; se l'elemento non esiste ancora, salva l'attesa.

## Parametri

- `TextEntryID` - int - esatto ID dell'elemento del tipo corrispondente. Questo non è un indice, non un GumpID e non una finestra serial; 0 è il solito ID, senza sostituzione del primo elemento.
- `Value` - string - testo del campo, inclusa una riga vuota da cancellare. Le restrizioni sulla lunghezza e sui caratteri consentiti del campo stesso vengono mantenute.

## Valore restituito

void - non restituisce nulla: né successo, né un nuovo valore, né conferma del server.

## Comportamento

- Innanzitutto controlla le finestre esistenti nell'ordine corrente dell'interfaccia, quindi i layout del server nuovi o aggiornati. Si attiva una volta alla prima corrispondenza di tipo e ID. Per una finestra specifica, utilizzare NumGump* con un indice.
- Tutti i campi in sospeso vengono applicati prima delle risposte automatiche ai pulsanti. La ripetizione dello stesso tipo e ID in uno script sostituisce un valore che non è stato ancora eseguito. Limite: 1024 campi cliente in sospeso; il superamento provoca un errore di script.
- Il normale completamento della procedura risparmia l'attesa. Cancellando il titolare o Terminate con il suo nome si tolgono le sue attese; TerminateAll cancella tutto, compresi quelli rimasti dopo il completamento delle procedure. Cambiare il mondo cancella la coda. Le aspettative non vengono salvate nel profilo.
- Il testo delimitato da un campo può essere abbreviato o rifiutato; l'elemento trovato consuma comunque un'azione una tantum. Il comando non invia una risposta tramite pulsante e non attende il server. Per verificare, utilizzare GetGumpInfo/NumGumpTextEntry.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Riempimento immediato - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il primo parametro 33 è un esempio ID dell'elemento desiderato; sostituiscilo con il vero ID di InfoGump. Il secondo è il valore da impostare. Se non è presente alcun elemento, l'azione rimane in sospeso.

```csharp
UO.GumpAutoTextEntry(33, "500");
```

### 2. Riempi prima dell'apertura: funzione script

**Parametri e flusso di esecuzione:**

- 33 è ID dell'elemento, 100 è un esempio di ButtonID di conferma, 0x40001234 è serial dell'oggetto che apre il form. Sostituisci tutti e tre i valori con i tuoi. Il campo verrà compilato prima della risposta, anche se la finestra è arrivata più tardi.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.GumpAutoTextEntry(33, "500");
    UO.WaitGump(100);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3. Sostituzione di un valore in sospeso - Classe di script

**Parametri e flusso di esecuzione:**

- Entrambe le chiamate utilizzano ID 33. Se l'elemento non è ancora apparso, vale l'ultimo valore. Se la finestra è già aperta, entrambe le modifiche vengono eseguite immediatamente in ordine.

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
        UO.GumpAutoTextEntry(33, "500");
        UO.GumpAutoTextEntry(33, "");
        return null;
    }
}
```
