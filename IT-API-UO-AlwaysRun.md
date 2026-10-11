[Українська](API-UO-AlwaysRun) · [Русский](RU-API-UO-AlwaysRun) · [English](EN-API-UO-AlwaysRun) · [Deutsch](DE-API-UO-AlwaysRun) · [Français](FR-API-UO-AlwaysRun) · [Italiano](IT-API-UO-AlwaysRun) · [Español](ES-API-UO-AlwaysRun) · [繁體中文](ZH-TW-API-UO-AlwaysRun) · [日本語](JA-API-UO-AlwaysRun) · [한국어](KO-API-UO-AlwaysRun)

# UO.AlwaysRun

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? arg0);
```

Legge o modifica l'impostazione di funzionamento costante dell'attuale profilo ClassicUO.

## Parametri

- `enabled` - `0` disabilita il funzionamento costante; qualsiasi valore diverso da zero lo attiva.

## Valore restituito

La forma senza argomenti restituisce `1` se l'impostazione è abilitata, `0` altrimenti. La forma dell'argomento restituisce `null`.

## Comportamento

- Il valore viene letto dal profilo corrente. L'impostazione cambia `AlwaysRun` e salva il profilo corrente. Senza un profilo attivo, il getter restituisce `0` e il setter segnala un errore nel registro del client e non modifica l'impostazione.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi l'impostazione; 1 significa che il funzionamento costante è abilitato. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Leggi l'impostazione; 1 significa che il funzionamento costante è abilitato.

```csharp
var isAlwaysRunning = UO.AlwaysRun();
UO.Print(Convert.ToString(isAlwaysRunning));
```

### 2. Abilita la corsa costante e salva le impostazioni del profilo corrente. - funzione di script

**Parametri e flusso di esecuzione:**

- Abilita la corsa costante e salva le impostazioni del profilo corrente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AlwaysRun(1);
    return null;
}
```

### 3. Disabilita l'esecuzione costante solo se è attualmente abilitata. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Disabilita l'esecuzione costante solo se è attualmente abilitata.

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
        if (Truth(UO.AlwaysRun() != 0))
        {
            UO.AlwaysRun(0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
