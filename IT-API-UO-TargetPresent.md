[Українська](API-UO-TargetPresent) · [Русский](RU-API-UO-TargetPresent) · [English](EN-API-UO-TargetPresent) · [Deutsch](DE-API-UO-TargetPresent) · [Français](FR-API-UO-TargetPresent) · [Italiano](IT-API-UO-TargetPresent) · [Español](ES-API-UO-TargetPresent) · [繁體中文](ZH-TW-API-UO-TargetPresent) · [日本語](JA-API-UO-TargetPresent) · [한국어](KO-API-UO-TargetPresent)

# UO.TargetPresent

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.TargetPresent();
```

Verifica la presenza di un cursore di selezione della destinazione attivo nel client.

## Parametri

Non ci sono parametri.

## Valore restituito

int 1 - TargetManager.IsTargeting installato; 0 - nessun cursore attivo. Viene presa in considerazione anche la destinazione della richiamata locale. Questo non è serial o lo stato della coda WaitTarget.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

## Comportamento

- Legge lo stato una volta; non attende la visualizzazione del cursore.
- Per attendere il mirino del server dopo un'azione di gioco, usa WaitForTarget. Per il risultato del locale ClientRequest* - WaitForClientTargetResponse.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.TargetPresent();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

### 1. Mostra stato - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.
- Viene visualizzato 1 o 0.

```csharp
UO.Print(Convert.ToString(UO.TargetPresent()));
```

### 2. Annulla il cursore aperto - funzione script

**Parametri e flusso di esecuzione:**

- La condizione è controllata dal cursore attivo.
- CancelTarget in questo client cancella anche le risposte preparate.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Dopo aver richiesto un'azione di gioco - classe di scenario

**Parametri e flusso di esecuzione:**

- UseSkill richiede la capacità, WaitForTarget attende fino a 3000 ms.
- TargetToObject risponde solo al target del server attivo; Se c'è un timeout, il ramo non viene eseguito.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.TargetPresent()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

### `UO.TargetPresent()` — `UO.TargetPresent()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-0#helper-08fc82ffa4885afa).
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](IT-Runtime-Helpers-9#helper-9b373f1db195c12b): `IsTargeting()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "targetpresent": return new InjectionValue(IsTargeting());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
