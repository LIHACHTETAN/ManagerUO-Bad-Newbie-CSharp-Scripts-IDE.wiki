[Українська](API-UO-ClearShopList) · [Русский](RU-API-UO-ClearShopList) · [English](EN-API-UO-ClearShopList) · [Deutsch](DE-API-UO-ClearShopList) · [Français](FR-API-UO-ClearShopList) · [Italiano](IT-API-UO-ClearShopList) · [Español](ES-API-UO-ClearShopList) · [繁體中文](ZH-TW-API-UO-ClearShopList) · [日本語](JA-API-UO-ClearShopList) · [한국어](KO-API-UO-ClearShopList)

# UO.ClearShopList

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.ClearShopList();
```

Rimuove le regole per l'acquisto e la vendita automatica del profilo attivo.

## Parametri

Non ci sono parametri.

## Valore restituito

void: nessun valore restituito.

## Comportamento

- Cancella BackNewbieAutoBuyRules e BackNewbieAutoSellRules, disattiva AutoBuy/AutoSell condivisi, aggiorna OptionsGump e salva il profilo. L'elenco del bottino non cambia; l'assenza di un profilo dà un'azione vuota.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Stato chiaro: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Rimuove le regole per l'acquisto e la vendita automatica del profilo attivo.

```csharp
UO.ClearShopList();
```

### 2. Cancella dopo l'installazione - funzione script

**Parametri e flusso di esecuzione:**

- Rimuovi la regola per l'acquisto di bende insieme al resto delle regole commerciali.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AutoBuy(0x0E21, -1, 10);
    UO.ClearShopList();
    return null;
}
```

### 3. Rieliminazione: classe di script

**Parametri e flusso di esecuzione:**

- La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

## Elenchi Shop / Elenchi di acquisto e vendita

[Shop liste / Liste di acquisto e vendita](IT-Shop-Lists)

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
        UO.ClearShopList();
        UO.ClearShopList();
        return null;
    }
}
```
