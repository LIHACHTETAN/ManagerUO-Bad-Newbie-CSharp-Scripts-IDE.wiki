[Українська](API-UO-GetAbilityName) · [Русский](RU-API-UO-GetAbilityName) · [English](EN-API-UO-GetAbilityName) · [Deutsch](DE-API-UO-GetAbilityName) · [Français](FR-API-UO-GetAbilityName) · [Italiano](IT-API-UO-GetAbilityName) · [Español](ES-API-UO-GetAbilityName) · [繁體中文](ZH-TW-API-UO-GetAbilityName) · [日本語](JA-API-UO-GetAbilityName) · [한국어](KO-API-UO-GetAbilityName)

# UO.GetAbilityName

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.GetAbilityName(object? arg0);
```

Restituisce il nome dell'abilità di un'arma dalla sua directory ID.

## Parametri

- `abilityId` - int: l'indicizzazione ID inizia con 1; il ponte dice AbilityData.Abilità[abilityId-1].

## Valore restituito

string nome della directory. Per ID inferiore a 1 o maggiore della lunghezza della directory, viene restituita una stringa vuota.

## Comportamento

- La lettura è locale e non attiva l'abilità. ID del catalogo non significa che l'abilità sia presente nell'arma attuale.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Nome: scrittura diretta

**Parametri e flusso di esecuzione:**

- ID 1 corrisponde al primo elemento della directory.

```csharp
var name = UO.GetAbilityName(1);
UO.Print(name);
```

### 2. Risoluzione inversa - funzione script

**Parametri e flusso di esecuzione:**

- Il nome viene restituito in base a ID trovato dal risolutore.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetAbilityID("Armor Ignore");
    if (Truth(id > 0))
    {
        UO.Print(UO.GetAbilityName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. ID non valido: classe di script

**Parametri e flusso di esecuzione:**

- ID 0 restituisce una stringa di lunghezza 0.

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
        var name = UO.GetAbilityName(0);
        UO.Print(Convert.ToString(Len(name)));
        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
}
```
