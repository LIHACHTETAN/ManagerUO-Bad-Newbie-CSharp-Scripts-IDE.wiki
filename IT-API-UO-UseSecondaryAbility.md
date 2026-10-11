[Українська](API-UO-UseSecondaryAbility) · [Русский](RU-API-UO-UseSecondaryAbility) · [English](EN-API-UO-UseSecondaryAbility) · [Deutsch](DE-API-UO-UseSecondaryAbility) · [Français](FR-API-UO-UseSecondaryAbility) · [Italiano](IT-API-UO-UseSecondaryAbility) · [Español](ES-API-UO-UseSecondaryAbility) · [繁體中文](ZH-TW-API-UO-UseSecondaryAbility) · [日本語](JA-API-UO-UseSecondaryAbility) · [한국어](KO-API-UO-UseSecondaryAbility)

# UO.UseSecondaryAbility

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.UseSecondaryAbility();
```

Evoca un'abilità aggiuntiva dell'arma.

## Parametri

Non ci sono parametri.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- UseSecondaryAbility trasmette GameActions.UseSecondaryAbility(_world) tramite Invoke. Non viene restituito alcun segno di accettazione; l'abilità attiva viene controllata separatamente.
- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.
- GameActions attiva/disattiva il bit di selezione dell'abilità 0x80. Un'abilità già selezionata invia ID 0 e la deseleziona; in caso contrario, entrambi i bit di selezione vengono cancellati, viene inviato il ID selezionato, quindi il suo bit viene impostato localmente. Pertanto, richiamarlo nuovamente potrebbe disattivare l'abilità. Una modifica locale non significa un successo o una conferma del server.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Evoca un'abilità aggiuntiva dell'arma.

```csharp
UO.UseSecondaryAbility();
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- UseSecondaryAbility trasmette GameActions.UseSecondaryAbility(_world) tramite Invoke. Non viene restituito alcun segno di accettazione; l'abilità attiva viene controllata separatamente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UseSecondaryAbility();
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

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
        UO.UseSecondaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```
