[Українська](API-UO-UseAbility) · [Русский](RU-API-UO-UseAbility) · [English](EN-API-UO-UseAbility) · [Deutsch](DE-API-UO-UseAbility) · [Français](FR-API-UO-UseAbility) · [Italiano](IT-API-UO-UseAbility) · [Español](ES-API-UO-UseAbility) · [繁體中文](ZH-TW-API-UO-UseAbility) · [日本語](JA-API-UO-UseAbility) · [한국어](KO-API-UO-UseAbility)

# UO.UseAbility

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.UseAbility(object? arg0);
```

Richiede l'abilità disponibile per l'arma attuale.

## Parametri

- `abilityName` — Nome dell'abilità o int ID 1..AbilityData.Abilities.Length. I nomi sono normalizzati: solo le lettere/numeri vengono memorizzati e confrontati in maiuscolo. Il testo numerico significa ID.
- `abilityId` — Nome dell'abilità o int ID 1..AbilityData.Abilities.Length. I nomi sono normalizzati: solo le lettere/numeri vengono memorizzati e confrontati in maiuscolo. Il testo numerico significa ID.

## Valore restituito

Flag numerico int: 1 - ID corrisponde all'abilità primaria/secondaria del giocatore corrente e viene chiamato il corrispondente GameActions; 0 - nessun giocatore, sconosciuto ID/nome o abilità non appartiene all'arma corrente.

## Comportamento

- La forma stringa utilizza ResolveAbility; numerico immediatamente ponte.UseAbility. Bridge maschera 0x80 da due abilità attuali e abbina ID, quindi chiama UsePrimaryAbility o UseSecondaryAbility.
- Si tratta dell'accettazione di una richiesta locale, non della conferma di un successo, di una spesa di mana o di un'attivazione da parte del server. I ID disponibili vengono letti GetWeaponAbilities, il nome attivo è GetActiveAbility.
- GameActions attiva/disattiva il bit di selezione dell'abilità 0x80. Un'abilità già selezionata invia ID 0 e la deseleziona; in caso contrario, entrambi i bit di selezione vengono cancellati, viene inviato il ID selezionato, quindi il suo bit viene impostato localmente. Pertanto, richiamarlo nuovamente potrebbe disattivare l'abilità. Una modifica locale non significa un successo o una conferma del server.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede l'abilità disponibile per l'arma attuale.

```csharp
UO.Print(UO.UseAbility("Armor Ignore"));
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- La forma stringa utilizza ResolveAbility; numerico immediatamente ponte.UseAbility. Bridge maschera 0x80 da due abilità attuali e abbina ID, quindi chiama UsePrimaryAbility o UseSecondaryAbility.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.UseAbility(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Si tratta dell'accettazione di una richiesta locale, non della conferma di un successo, di una spesa di mana o di un'attivazione da parte del server. I ID disponibili vengono letti GetWeaponAbilities, il nome attivo è GetActiveAbility.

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
        var id = UO.GetAbilityID("Armor Ignore");
        if (Truth(id > 0))
        {
            var accepted = UO.UseAbility(id);
            UO.Print(accepted);
            UO.Print(UO.GetActiveAbility());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
