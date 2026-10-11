[Українська](API-UO-SkillVal) · [Русский](RU-API-UO-SkillVal) · [English](EN-API-UO-SkillVal) · [Deutsch](DE-API-UO-SkillVal) · [Français](FR-API-UO-SkillVal) · [Italiano](IT-API-UO-SkillVal) · [Español](ES-API-UO-SkillVal) · [繁體中文](ZH-TW-API-UO-SkillVal) · [日本語](JA-API-UO-SkillVal) · [한국어](KO-API-UO-SkillVal)

# UO.SkillVal

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.SkillVal(object? arg0);
int UO.SkillVal(object? arg0, object? arg1);
```

Legge il valore ereditato di un'abilità o la sua modalità/crescita.

## Parametri

- `variant` - Opzionale int: 0 - valore effettivo (predefinito), 1 - valore base, 2 - aumento del valore base dalla prima lettura di questa abilità in runtime, 3 - modalità di blocco.
- `skillName` — Nome dal dizionario runtime skillNameToSkillId, ad esempio "Mining". Le maiuscole e minuscole non sono importanti, ma gli spazi non vengono tagliati e _ non viene sostituito. Il testo numerico in questa funzione legacy non è un indice; nome sconosciuto visualizza un messaggio e fornisce 0.
- `skill` — Nome dal dizionario runtime skillNameToSkillId, ad esempio "Mining". Le maiuscole e minuscole non sono importanti, ma gli spazi non vengono tagliati e _ non viene sostituito. Il testo numerico in questa funzione legacy non è un indice; nome sconosciuto visualizza un messaggio e fornisce 0.

## Valore restituito

int: opzioni 0/1/2 - decimi di punti abilità (951 = 95.1); opzione 3 - modalità 0/1/2 o -1 se non è presente alcun giocatore/abilità. Nome/variante sconosciuto produce 0. L'opzione 2 può essere negativa se la base è inferiore al tempo di esecuzione della linea di base salvato, anche in assenza di Player e base=0. Questo non è bool.

## Comportamento

- Prima di scegliere la variante, viene preso SkillBaseVal e, se l'abilità viene letta per la prima volta, viene salvata la linea di base. Pertanto, anche la lettura della variante=0/1/3 imposta il punto di partenza per la futura variante di crescita=2.
- Una variante errata visualizza un messaggio e restituisce 0, ma la linea di base potrebbe essere già stata creata. I valori GetSkillValue/GetSkillCurrentValue sono misurati con occhiali double e hanno una scala diversa.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge il valore ereditato di un'abilità o la sua modalità/crescita.

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Prima di scegliere la variante, viene preso SkillBaseVal e, se l'abilità viene letta per la prima volta, viene salvata la linea di base. Pertanto, anche la lettura della variante=0/1/3 imposta il punto di partenza per la futura variante di crescita=2.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var baseline = UO.SkillVal("Mining", 2);
    UO.Wait(1000);
    UO.Print(UO.SkillVal("Mining", 2) - baseline);
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Una variante errata visualizza un messaggio e restituisce 0, ma la linea di base potrebbe essere già stata creata. I valori GetSkillValue/GetSkillCurrentValue sono misurati con occhiali double e hanno una scala diversa.

## Competenze

[Abilità](IT-Skill-Catalog)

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
        var lockMode = UO.SkillVal("Mining", 3);
        if (Truth(lockMode == 2))
        {
            UO.Print("Skill locked");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
