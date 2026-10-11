[Українська](API-UO-GetActiveAbility) · [Русский](RU-API-UO-GetActiveAbility) · [English](EN-API-UO-GetActiveAbility) · [Deutsch](DE-API-UO-GetActiveAbility) · [Français](FR-API-UO-GetActiveAbility) · [Italiano](IT-API-UO-GetActiveAbility) · [Español](ES-API-UO-GetActiveAbility) · [繁體中文](ZH-TW-API-UO-GetActiveAbility) · [日本語](JA-API-UO-GetActiveAbility) · [한국어](KO-API-UO-GetActiveAbility)

# UO.GetActiveAbility

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetActiveAbility();
```

Legge il nome dell'abilità di combattimento attivata del tuo personaggio.

## Parametri

Non ci sono parametri.

## Valore restituito

string è il nome inglese dell'abilità attivata, ad esempio Armor Ignore. Stringa "0" se nessuna abilità è attivata o manca un personaggio. Questa non è un'abilità int 0, né un'abilità ID, né è una conferma di un colpo andato a segno.

## Comportamento

- Vengono letti i flag PrimaryAbility/SecondaryAbility del carattere corrente. Se entrambi sono attivi, viene scelta l'abilità primaria. Il contrassegno dell'attività viene rimosso dal numero prima che venga cercato il nome.
- I dati vengono letti localmente; il getter stesso non attiva l'abilità e non consuma mana. Dopo l'attacco, il server può rimuovere l'attivazione.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Mostra abilità attiva - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti; viene letto il carattere del client corrente.
- Se non c'è attivazione viene stampata la stringa 0.

```csharp
var name = UO.GetActiveAbility();
UO.Print(name);
```

### 2. Attiva un'abilità primaria solo se non ce n'è una attiva: funzione script

**Parametri e flusso di esecuzione:**

- Il confronto viene effettuato con la stringa 0. UsePrimaryAbility viene chiamato separatamente.
- Questa è una richiesta di attivazione, non la prova di un attacco riuscito. La disponibilità dipende dalle armi e dalle regole del server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetActiveAbility() == "0"))
    {
        UO.UsePrimaryAbility();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Converti nome in ID Abilità - Classe di script

**Parametri e flusso di esecuzione:**

- GetAbilityID riceve il nome restituito dal getter.
- L'abilità ID non è l'arma o il personaggio serial. Innanzitutto è esclusa l’assenza di un’abilità attiva.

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
        var name = UO.GetActiveAbility();
        if (Truth(name != "0"))
        {
            var id = UO.GetAbilityID(name);
            UO.Print("Ability ID: " + Convert.ToString(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
