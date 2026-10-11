[Українська](API-UO-ConColor) · [Русский](RU-API-UO-ConColor) · [English](EN-API-UO-ConColor) · [Deutsch](DE-API-UO-ConColor) · [Français](FR-API-UO-ConColor) · [Italiano](IT-API-UO-ConColor) · [Español](ES-API-UO-ConColor) · [繁體中文](ZH-TW-API-UO-ConColor) · [日本語](JA-API-UO-ConColor) · [한국어](KO-API-UO-ConColor)

# UO.ConColor

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.ConColor(object? arg0);
```

Imposta UO hue per i successivi messaggi di sistema di questo runtime di script.

## Parametri

- `color` - UO hue, non RGB. Numero o stringa esadecimale; il bridge utilizza i bit bassi 16. Da non confondere con graphic/type. 0x0044 nell'esempio è il hue selezionato.

## Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

## Comportamento

- Influisce sui successivi UO.ClientPrint, UO.AddToJournal e UO.AddToSystemJournal. Non ricolora le righe precedenti, non cambia il profilo SpeechHue e non cambia il colore di UO.Print senza un argomento colore. Il vecchio getter di colore non è qui: memorizza il normale hue selezionato nella sua variabile.
- [UO.Print](IT-API-UO-Print) · [UO.CharPrint](IT-API-UO-CharPrint) · [UO.Say](IT-API-UO-Say) · [UO.ConColor](IT-API-UO-ConColor)

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. UO.ConColor - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- 0x0044 diventa il colore della successiva linea di sistema. ConColor stesso non stampa nulla.

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

### 2. UO.ConColor — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- Il normale Print mantiene il suo colore 0x03B2 e AddToJournal utilizza il 0x0044 specificato. Entrambi i messaggi sono locali.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

### 3. UO.ConColor - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- usualHue=0x0440 è chiaramente il colore normale selezionato, non il vecchio valore letto. La prova utilizza il temporaneo 0x0035; `finally` restituisce usualHue, quindi la riga successiva viene stampata nuovamente a colori normali.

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
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```
