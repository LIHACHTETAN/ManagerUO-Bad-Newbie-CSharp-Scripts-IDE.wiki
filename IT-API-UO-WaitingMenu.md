[Українська](API-UO-WaitingMenu) · [Русский](RU-API-UO-WaitingMenu) · [English](EN-API-UO-WaitingMenu) · [Deutsch](DE-API-UO-WaitingMenu) · [Français](FR-API-UO-WaitingMenu) · [Italiano](IT-API-UO-WaitingMenu) · [Español](ES-API-UO-WaitingMenu) · [繁體中文](ZH-TW-API-UO-WaitingMenu) · [日本語](JA-API-UO-WaitingMenu) · [한국어](KO-API-UO-WaitingMenu)

# UO.WaitingMenu

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.WaitingMenu();
```

Legge _world.ServerMenus.Snapshot().Length != 0.

## Parametri

Non ci sono parametri.

## Valore restituito

Flag numerico int: 1 - ServerMenus ha almeno un menu, 0 - no. Questo significa avere un menu, non aspettare uno script.

## Comportamento

- Legge _world.ServerMenus.Snapshot().Length != 0. I menu dei server legacy sono separati dai normali menu del server e dai menu contestuali.
- Legge lo stato locale attuale. Non esiste alcun pacchetto, destinazione o aggiornamento automatico; le singole letture possono vedere stati diversi.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge _world.ServerMenus.Snapshot().Length != 0.

```csharp
UO.Print(UO.WaitingMenu());
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Legge _world.ServerMenus.Snapshot().Length != 0. I menu dei server legacy sono separati dai normali menu del server e dai menu contestuali.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitingMenu()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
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
        var before = UO.WaitingMenu();
        UO.Wait(500);
        var after = UO.WaitingMenu();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
