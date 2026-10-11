[Українська](API-UO-DropCheckCoord) · [Русский](RU-API-UO-DropCheckCoord) · [English](EN-API-UO-DropCheckCoord) · [Deutsch](DE-API-UO-DropCheckCoord) · [Français](FR-API-UO-DropCheckCoord) · [Italiano](IT-API-UO-DropCheckCoord) · [Español](ES-API-UO-DropCheckCoord) · [繁體中文](ZH-TW-API-UO-DropCheckCoord) · [日本語](JA-API-UO-DropCheckCoord) · [한국어](KO-API-UO-DropCheckCoord)

# UO.DropCheckCoord

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.DropCheckCoord();
dynamic UO.DropCheckCoord(object? arg0);
```

Legge o modifica il controllo della portata delle coordinate quando si lasciano cadere oggetti a terra.

## Parametri

- `value` — Valore opzionale: 0 disabilita, int diverso da zero abilita. Senza argomento, lo stato viene solo letto.

## Valore restituito

int 0/1 — stato attuale dopo l'eventuale registrazione; entrambe le forme restituiscono un numero.

## Comportamento

- MoveItemChecked quando assegnato a un terreno e la bandiera è accesa, rifiuta la distanza X/Y di Chebyshev maggiore di 2 celle dal personaggio. Il controllo non modifica le coordinate e non verifica l'autorizzazione del server al trasferimento. Le assegnazioni dei contenitori non sono limitate a questo flag.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi flag - script diretto

**Parametri e flusso di esecuzione:**

- Leggi restituisce l'impostazione normalizzata corrente.

```csharp
var enabled = UO.DropCheckCoord();
UO.Print(Convert.ToString(enabled));
```

### 2. Abilita protezione intervallo - funzione script

**Parametri e flusso di esecuzione:**

- I trasferimenti via terra attraverso MoveItemChecked sono ora limitati a due quadrati.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enabled = UO.DropCheckCoord(1);
    UO.Print(Convert.ToString(enabled));
    return null;
}
```

### 3. Ripristina impostazione - Classe script

**Parametri e flusso di esecuzione:**

- Il valore originale viene salvato e ripristinato in modo esplicito.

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
        var old = UO.DropCheckCoord();
        var temporary = UO.DropCheckCoord(0);
        var restored = UO.DropCheckCoord(old);
        return null;
    }
}
```
