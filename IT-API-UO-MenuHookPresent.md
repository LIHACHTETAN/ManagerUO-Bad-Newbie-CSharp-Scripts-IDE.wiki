[Українська](API-UO-MenuHookPresent) · [Русский](RU-API-UO-MenuHookPresent) · [English](EN-API-UO-MenuHookPresent) · [Deutsch](DE-API-UO-MenuHookPresent) · [Français](FR-API-UO-MenuHookPresent) · [Italiano](IT-API-UO-MenuHookPresent) · [Español](ES-API-UO-MenuHookPresent) · [繁體中文](ZH-TW-API-UO-MenuHookPresent) · [日本語](JA-API-UO-MenuHookPresent) · [한국어](KO-API-UO-MenuHookPresent)

# UO.MenuHookPresent

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.MenuHookPresent();
```

Legge la presenza di ganci di menu registrati.

## Parametri

Non ci sono parametri.

## Valore restituito

Flag numerico int: 1 - _manager.HasMenuHooks, 0 - nessun hook. Il menu stesso potrebbe ancora mancare.

## Comportamento

- Legge la presenza di ganci di menu registrati. Non attende un menu, non controlla il gump del server e non consuma un hook.
- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge la presenza di ganci di menu registrati.

```csharp
UO.Print(UO.MenuHookPresent());
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Legge la presenza di ganci di menu registrati. Non attende un menu, non controlla il gump del server e non consuma un hook.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools");
    UO.Print(UO.MenuHookPresent());
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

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
        var before = UO.MenuHookPresent();
        UO.Wait(500);
        var after = UO.MenuHookPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
