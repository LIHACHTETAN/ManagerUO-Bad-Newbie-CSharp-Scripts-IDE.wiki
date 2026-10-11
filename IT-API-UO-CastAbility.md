[Українська](API-UO-CastAbility) · [Русский](RU-API-UO-CastAbility) · [English](EN-API-UO-CastAbility) · [Deutsch](DE-API-UO-CastAbility) · [Français](FR-API-UO-CastAbility) · [Italiano](IT-API-UO-CastAbility) · [Español](ES-API-UO-CastAbility) · [繁體中文](ZH-TW-API-UO-CastAbility) · [日本語](JA-API-UO-CastAbility) · [한국어](KO-API-UO-CastAbility)

# UO.CastAbility

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.CastAbility(object? arg0);
```

Attiva/disattiva l'abilità attualmente selezionata dell'arma attuale tramite UseAbility: richiamare nuovamente un'abilità già selezionata la deseleziona.

## Parametri

- `abilityName` — Nome dell'abilità o stringa numerica risolta da ResolveClassicUOAbilityId; il valore sconosciuto dà 0.
- `abilityId` - int da 1 alla lunghezza della directory AbilityData.Abilities; l'abilità deve corrispondere a quella primaria o secondaria del personaggio corrente.

## Valore restituito

int 1 — il client ha chiamato l'attuale abilità primaria/secondaria; 0 - nessun personaggio, sconosciuto ID o l'abilità non corrisponde all'arma attuale.

## Comportamento

- 1 descrive l'accettazione di una richiesta del client, piuttosto che un successo o la cancellazione di risorse da parte del server. ID, che non è l'abilità primaria/secondaria corrente, restituisce 0 anche se è nella directory.
- GameActions.UsePrimaryAbility/UseSecondaryAbility controlla il bit 0x80. Quando il bit è spento, deseleziona l'altra opzione e invia l'abilità selezionata; quando già abilitato, inviare ID 0 per disabilitare. Quindi il bit viene cambiato. Il ritorno a 1 conferma la chiamata a questo ramo cliente, compreso lo spegnimento.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Risolvi il nome dell'abilità: script diretto

**Parametri e flusso di esecuzione:**

- La disponibilità nel catalogo è separata dall'abbinamento delle armi.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
if (Truth(id > 0))
{
    var accepted = UO.CastAbility(id);
    UO.Print(Convert.ToString(accepted));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Chiama per nome - funzione script

**Parametri e flusso di esecuzione:**

- Il nome si risolve in ID e viene confrontato con l'arma corrente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var accepted = UO.CastAbility("Armor Ignore");
    UO.Print(Convert.ToString(accepted));
    return null;
}
```

### 3. ID non valido: classe di script

**Parametri e flusso di esecuzione:**

- Zero è fuori dalla directory e restituisce 0 senza attivazione.

## Incantesimi/Incantesimi

[Incantesimi/Incantesimi](IT-Spell-Catalog)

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
        var accepted = UO.CastAbility(0);
        UO.Print(Convert.ToString(accepted));
        return null;
    }
}
```
