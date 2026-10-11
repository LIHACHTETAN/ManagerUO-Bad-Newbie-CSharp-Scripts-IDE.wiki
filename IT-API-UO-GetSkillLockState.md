[Українська](API-UO-GetSkillLockState) · [Русский](RU-API-UO-GetSkillLockState) · [English](EN-API-UO-GetSkillLockState) · [Deutsch](DE-API-UO-GetSkillLockState) · [Français](FR-API-UO-GetSkillLockState) · [Italiano](IT-API-UO-GetSkillLockState) · [Español](ES-API-UO-GetSkillLockState) · [繁體中文](ZH-TW-API-UO-GetSkillLockState) · [日本語](JA-API-UO-GetSkillLockState) · [한국어](KO-API-UO-GetSkillLockState)

# UO.GetSkillLockState

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.GetSkillLockState(object? arg0);
```

Legge la modalità di cambio abilità locale.

## Parametri

- `SkillName` - Abilità richiesta: un nome dai dati del cliente, come "Estrazione" o "Sapere animali", o un indice decimale da 0 a Skills.Length−1, numero o stringa. Il caso del nome non è importante, gli spazi finali vengono rimossi, _ viene sostituito con uno spazio. L'indice non è il ID del soggetto o l'indice di 1. Una stringa numerica indica sempre un indice.

## Valore restituito

int: 0 - aumento, 1 - diminuzione, 2 - blocco. Questo è un codice di modalità, non true/false. Per un'abilità sconosciuta o un personaggio mancante, viene restituito −1.

## Comportamento

- La lettura viene effettuata tramite Invoke sul thread di gioco in base ai dati già ricevuti; i pacchetti di rete non vengono inviati. L'abilità non viene utilizzata né allenata. Due richieste: due snapshot separati.
- Abilità richiesta: un nome dai dati del cliente, come "Estrazione" o "Sapere animali", o un indice decimale da 0 a Skills.Length−1, numero o stringa. Il caso del nome non è importante, gli spazi finali vengono rimossi, _ viene sostituito con uno spazio. L'indice non è il ID del soggetto o l'indice di 1. Una stringa numerica indica sempre un indice.
- ExecuteClientApiCompatibility seleziona il ramo di comando. Il testo legge il selettore delle abilità, Arg legge i numeri numerici e le modalità. Un argomento non convertibile potrebbe fallire la chiamata con un errore di conversione.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Lettura e output: script diretto

**Parametri e flusso di esecuzione:**

- Nell'esempio, il selettore e, durante la registrazione, la modalità sono specificati esplicitamente. La prima riga seleziona un'abilità per nome o una caratteristica per numero. Print visualizza solo il risultato.

```csharp
var selector = "Mining";
var mode = UO.GetSkillLockState(selector);
UO.Print(Convert.ToString(mode));
```

### 2. Applica in condizione o confronto - funzione script

**Parametri e flusso di esecuzione:**

- La soglia 95.1 e le modalità 0/1/2 sono fornite come esempio. −1 viene controllato prima di cambiare modalità. Dopo la scrittura viene letta solo la copia locale; non sta aspettando che il server risponda.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var mode = UO.GetSkillLockState("Mining");
    if (Truth(mode == 2))
    {
        UO.Print("Locked");
    }
    else
    {
        if (Truth(mode == -1))
        {
            UO.Print("Unknown selector");
        }
        else
        {
            UO.Print("Mode: " + Convert.ToString(mode));
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Tutto il codice helper è riportato di seguito Main. il selettore seleziona un'abilità/caratteristica, la modalità imposta la modalità di registrazione. ReadValue/ReadMode restituisce il numero originale; ApplyMode controlla gli argomenti, esegue l'azione e non restituisce un valore. UO.Wait(1000) nell'esempio di lettura separa due immagini.

## Competenze

[Abilità](IT-Skill-Catalog)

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
        var before = ReadMode("Mining");
        await Delay(1000);
        var after = ReadMode("Mining");
        UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
        return null;
    }

    dynamic ReadMode(dynamic selector)
    {
        return UO.GetSkillLockState(selector);
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
