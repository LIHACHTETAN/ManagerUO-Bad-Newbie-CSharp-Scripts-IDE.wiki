[Українська](API-UO-ApiNameExists) · [Русский](RU-API-UO-ApiNameExists) · [English](EN-API-UO-ApiNameExists) · [Deutsch](DE-API-UO-ApiNameExists) · [Français](FR-API-UO-ApiNameExists) · [Italiano](IT-API-UO-ApiNameExists) · [Español](ES-API-UO-ApiNameExists) · [繁體中文](ZH-TW-API-UO-ApiNameExists) · [日本語](JA-API-UO-ApiNameExists) · [한국어](KO-API-UO-ApiNameExists)

# UO.ApiNameExists

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.ApiNameExists(object? arg0);
```

Controlla la registrazione del nome della funzione nativa richiamata.

## Parametri

- `name` - Obbligatorio string: Il nome esatto registrato, non l'espressione chiamante. Gli spazi tra maiuscole e bordi non sono importanti; UO. non viene aggiunto automaticamente. Un nome vuoto o sconosciuto dà 0. Le procedure utente non vengono prese in considerazione.

## Valore restituito

int 1 se la registrazione esiste, altrimenti 0. I confronti con true/false o 1/0 sono accettabili. Il risultato non conferma l'esistenza dell'oggetto del gioco, il successo dell'azione o la risoluzione del server.

## Comportamento

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. UO.ApiNameExists - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il primo esempio testa il nome del gioco con un UO esplicito. e restituisce 1. Il nome esatto da testare e il numero di argomenti quando è richiesto sono visibili nella chiamata.

```csharp
return UO.ApiNameExists("UO.GetType");
```

### 2. UO.ApiNameExists — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- Il secondo esempio testa C# o un selettore di argomenti memorizzati. Int(valore) esiste, Int() no; backpack è un selettore. Lo script restituisce 1 o "1:0" a seconda delle chiamate mostrate.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var name = "Convert.ToInt32";
    return UO.ApiNameExists(name);
    return null;
}
```

### 3. UO.ApiNameExists - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- Il terzo esempio contiene una funzione di supporto completa. Confronta la forma breve rimossa o l'arità non supportata con la forma disponibile. I parametri nome, primo, secondo e conteggio passano i nomi/conteggi invariati. Il risultato è 0 per i controlli di chiamata e 0:1 per i controlli di valore.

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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) && UO.ApiNameExists(second);
    }
}
```
