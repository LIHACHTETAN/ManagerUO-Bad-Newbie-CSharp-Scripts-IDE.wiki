[Українська](API-UO-ClearClassMask) · [Русский](RU-API-UO-ClearClassMask) · [English](EN-API-UO-ClearClassMask) · [Deutsch](DE-API-UO-ClearClassMask) · [Français](FR-API-UO-ClearClassMask) · [Italiano](IT-API-UO-ClearClassMask) · [Español](ES-API-UO-ClearClassMask) · [繁體中文](ZH-TW-API-UO-ClearClassMask) · [日本語](JA-API-UO-ClearClassMask) · [한국어](KO-API-UO-ClearClassMask)

# UO.ClearClassMask

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.ClearClassMask();
int UO.ClearClassMask(object? arg0);
```

Rimuove una regola dell'attrezzatura personalizzata o tutte le regole del runtime dello script corrente. Utile prima di riconfigurare i set o disabilitare la priorità temporanea.

## Parametri

- `name` — Nome opzionale passato a SetClassMask. Il caso non è importante. Senza argomenti, tutte le regole per questo runtime verranno eliminate. Questa non è una stringa di priorità: "mage|tank" non è consentito qui; rimuoverne uno alla volta o chiamare senza argomenti.

## Valore restituito

int: numero di regole eliminate. Con il nome 1 significa cancellato, 0 - non esisteva una regola del genere. Senza argomenti, viene restituito 0..N, non un flag booleano. Pertanto, confronta il risultato complessivo con > 0 e non con true.

## Comportamento

- Non annulla un attacco già inviato e non ferma lo script. Non cambia l'equipaggiamento del personaggio.
- Una volta cancellato, il nome resta sconosciuto al successivo AttackNearest. Rimuovilo anche da classMask o registralo nuovamente; un nome sconosciuto blocca tutta la selezione.
- I tempi di esecuzione degli altri e le loro regole non vengono influenzati. Per una ricerca regolare senza classi, utilizzare classMask=-1 anziché il set di abbigliamento obbligatorio vuoto.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Rimuovi la classe temporanea e utilizza quella rimanente: lo script diretto

**Parametri e flusso di esecuzione:**

- La rimozione non cambia arma né pone fine al combattimento. Cambia solo un'ulteriore classificazione.

```csharp
UO.SetClassMask("временный", 0x13B2);
UO.SetClassMask("основной", 0x1415);
UO.ClearClassMask("временный");
var enemy = UO.AttackNearest(5, 10, -1, 8, true, -1, "основной", true, true);
if (Truth(enemy != 0))
{
    UO.AddObject("main_enemy", enemy);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Ricrea tutte le regole per un'altra attività: funzione script

**Parametri e flusso di esecuzione:**

- rimosse: numero di regole rimosse. Un nuovo set viene creato nello stesso runtime, senza riavviare il client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetClassMask("старый_набор", 0x13B2);
    var removed = UO.ClearClassMask();
    UO.SetClassMask("новый_набор", 0x0F50);
    var enemy = UO.AttackNearest(5, 8, -1, 4, true, -1, "новый_набор", true, true);
    if (Truth(enemy != 0))
    {
        UO.AddObject("new_enemy", enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Ripristina le regole e vai al normale obiettivo immediato: classe scenario

**Parametri e flusso di esecuzione:**

- Non passare il nome remoto: il risultato sarebbe 0. -1 disabilita solo gli indumenti; gli altri filtri continuano a funzionare.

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
        UO.SetClassMask("по_одежде", 0x13C4);
        UO.ClearClassMask();
        var classes = -1;
        var enemy = UO.AttackNearest(5, 5, -1, 4, true, -1, classes, true, true);
        if (Truth(enemy != 0))
        {
            UO.AddObject("enemy_without_classes", enemy);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
