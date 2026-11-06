[Українська](API-UO-TicksAnim) · [Русский](RU-API-UO-TicksAnim) · [English](EN-API-UO-TicksAnim) · [Deutsch](DE-API-UO-TicksAnim) · [Français](FR-API-UO-TicksAnim) · [Italiano](IT-API-UO-TicksAnim) · [Español](ES-API-UO-TicksAnim) · [繁體中文](ZH-TW-API-UO-TicksAnim) · [日本語](JA-API-UO-TicksAnim) · [한국어](KO-API-UO-TicksAnim)

# UO.TicksAnim

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.TicksAnim();
```

Legge il contrassegno salvato TicksAnim.

## Parametri

Non ci sono parametri.

## Valore restituito

int: indica UO.Timer in decimi di secondo dall'inizio del runtime. 0 - la boa non è stata ancora posizionata oppure l'evento è avvenuto nel primo decimo di secondo; non sono i millisecondi o l'ora del calendario.

## Comportamento

- Restituisce il campo ticksAnim. Viene aggiornato da Morph o da un risultato diverso da zero Move; non si tratta di un'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.
- UO.Timer() - il voto calcola l'età in decimi di secondo. I voti non vengono confrontati tra tempi di esecuzione diversi.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.TicksAnim();
UO.Print("TicksAnim: " + Convert.ToString(result));
```

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge il contrassegno salvato TicksAnim.

```csharp
var stamp = UO.TicksAnim();
UO.Print(stamp);
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Restituisce il campo ticksAnim. Viene aggiornato da Morph o da un risultato diverso da zero Move; non si tratta di un'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.TicksAnim();
    var ageTenths = UO.Timer() - stamp;
    UO.Print(ageTenths);
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- UO.Timer() - il voto calcola l'età in decimi di secondo. I voti non vengono confrontati tra tempi di esecuzione diversi.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var before = UO.TicksAnim();
        UO.Wait(250);
        var after = UO.TicksAnim();
        UO.Print(before == after);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

### `UO.TicksAnim()` — `UO.TicksAnim()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksAnim`](IT-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoticksanim).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int TicksAnim() => ticksAnim;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
