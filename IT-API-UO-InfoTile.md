[Українська](API-UO-InfoTile) · [Русский](RU-API-UO-InfoTile) · [English](EN-API-UO-InfoTile) · [Deutsch](DE-API-UO-InfoTile) · [Français](FR-API-UO-InfoTile) · [Italiano](IT-API-UO-InfoTile) · [Español](ES-API-UO-InfoTile) · [繁體中文](ZH-TW-API-UO-InfoTile) · [日本語](JA-API-UO-InfoTile) · [한국어](KO-API-UO-InfoTile)

# UO.InfoTile

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.InfoTile();
void UO.InfoTile(object? arg0);
void UO.InfoTile(object? arg0, object? arg1);
```

Mostra informazioni sull'oggetto terrestre/statico della mappa corrente.

## Parametri

- `x` — Coordinata mondiale X. Nella forma con un argomento, Y è presa dal carattere.
- `y` — Coordinata mondiale Y. Due argomenti specificano X/Y; Questo comando non ha parametri Z o mappa.

## Valore restituito

void - nessun valore restituito. Il risultato non può essere assegnato come serial, graphic/type, quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

## Comportamento

- Un comando interattivo senza argomenti apre l'ambito per ground/static; La scelta dell'oggetto o del personaggio viene rifiutata. Il riquadro selezionato viene visualizzato nella finestra e nel diario.
- Uno script normale senza argomenti legge X/Y del carattere senza ambito. Le forme delle coordinate cercano specificamente il Land della cella specificata: non selezionano un livello Z statico.
- Nella modalità di comando, nella finestra viene mostrato anche il terreno trovato. In uno script normale, le informazioni vengono inviate al registro. Per leggere i record statici in un array, utilizzare GetStaticTileData/GetWorldCell.
- La mappa deve essere caricata. Se non c'è terreno, non verrà restituito alcun oggetto: verrà visualizzato un messaggio.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Il terreno sotto il personaggio è una sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti; nella procedura X/Y viene preso dal carattere.
- Questo è un output di informazioni, non un numero di array o di livello.

```csharp
UO.InfoTile();
```

### 2. Una determinata cella è una funzione di script

**Parametri e flusso di esecuzione:**

- x=1445, y=1690 — cella della carta corrente.
- Il comando descrive il terreno di questa cella; per un oggetto statico è necessaria una selezione interattiva o API leggi statico.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoTile(1445, 1690);
    return null;
}
```

### 3. Cella vicina lungo X - classe dello scenario

**Parametri e flusso di esecuzione:**

- Viene trasmesso solo x; Y rimane la coordinata del personaggio.
- Altezza e mappa non sono specificate come argomenti.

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
        var x = UO.GetX() + 1;
        UO.InfoTile(x);
        return null;
    }
}
```
