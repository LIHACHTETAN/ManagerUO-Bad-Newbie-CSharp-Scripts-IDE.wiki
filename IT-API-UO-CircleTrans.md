[Українська](API-UO-CircleTrans) · [Русский](RU-API-UO-CircleTrans) · [English](EN-API-UO-CircleTrans) · [Deutsch](DE-API-UO-CircleTrans) · [Français](FR-API-UO-CircleTrans) · [Italiano](IT-API-UO-CircleTrans) · [Español](ES-API-UO-CircleTrans) · [繁體中文](ZH-TW-API-UO-CircleTrans) · [日本語](JA-API-UO-CircleTrans) · [한국어](KO-API-UO-CircleTrans)

# UO.CircleTrans

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? arg0);
```

Legge o modifica l'impostazione del cerchio di trasparenza del profilo attivo.

## Parametri

- `enabled` - int: 0 disabilita, qualsiasi valore diverso da zero abilita. Senza argomenti, l'impostazione è di sola lettura.

## Valore restituito

Senza argomento int 1/0; la forma con un argomento restituisce null.

## Comportamento

- La lettura in assenza di profilo dà 0. Una voce senza profilo stampa un errore; se c'è un profilo, cambia UseCircleOfTransparency e salva il profilo. Questa è una personalizzazione visiva del client.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Impostazioni di lettura: script diretto

**Parametri e flusso di esecuzione:**

- La lettura non cambia il profilo.

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

### 2. Abilita trasparenza - Funzione script

**Parametri e flusso di esecuzione:**

- La registrazione mantiene attivo il cerchio di trasparenza.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CircleTrans(1);
    return null;
}
```

### 3. Ripristina valore precedente - Classe script

**Parametri e flusso di esecuzione:**

- Il flag salvato viene ripristinato dopo una modifica temporanea dell'impostazione.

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
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```
