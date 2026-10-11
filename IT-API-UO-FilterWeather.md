[Українська](API-UO-FilterWeather) · [Русский](RU-API-UO-FilterWeather) · [English](EN-API-UO-FilterWeather) · [Deutsch](DE-API-UO-FilterWeather) · [Français](FR-API-UO-FilterWeather) · [Italiano](IT-API-UO-FilterWeather) · [Español](ES-API-UO-FilterWeather) · [繁體中文](ZH-TW-API-UO-FilterWeather) · [日本語](JA-API-UO-FilterWeather) · [한국어](KO-API-UO-FilterWeather)

# UO.FilterWeather

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.FilterWeather();
void UO.FilterWeather(object? arg0);
```

Abilita o disabilita il filtro meteo del client.

## Parametri

- `enabled` — Valore opzionale: senza argomento, il filtro è attivato; 0 si spegne, l'int diverso da zero si accende.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- Scrive il flag normalizzato nello stato di runtime e lo passa al gestore. Il filtro influisce sull'elaborazione del client; gli eventi del server e altre impostazioni del registro rimangono separati.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Abilita senza argomento - script diretto

**Parametri e flusso di esecuzione:**

- Un numero zero di argomenti significa includere, non leggere.

```csharp
UO.FilterWeather();
```

### 2. Disattiva - funzione script

**Parametri e flusso di esecuzione:**

- Un 0 esplicito disattiva il filtro client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FilterWeather(0);
    return null;
}
```

### 3. Attiva e disattiva - Classe di script

**Parametri e flusso di esecuzione:**

- Il filtro si accende e ritorna chiaramente allo stato spento.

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
        UO.FilterWeather(1);
        UO.FilterWeather(0);
        return null;
    }
}
```
