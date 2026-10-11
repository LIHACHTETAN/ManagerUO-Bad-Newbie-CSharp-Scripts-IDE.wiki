[Українська](API-UO-GetMenuItemsEx) · [Русский](RU-API-UO-GetMenuItemsEx) · [English](EN-API-UO-GetMenuItemsEx) · [Deutsch](DE-API-UO-GetMenuItemsEx) · [Français](FR-API-UO-GetMenuItemsEx) · [Italiano](IT-API-UO-GetMenuItemsEx) · [Español](ES-API-UO-GetMenuItemsEx) · [繁體中文](ZH-TW-API-UO-GetMenuItemsEx) · [日本語](JA-API-UO-GetMenuItemsEx) · [한국어](KO-API-UO-GetMenuItemsEx)

# UO.GetMenuItemsEx

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetMenuItemsEx(object? arg0);
```

Legge le voci del menu del vecchio server già aperto.

## Parametri

- `Caption` — Sottostringa del titolo del vecchio menu del server; cerca OrdinalIgnoreCase. Una riga vuota corrisponde a qualsiasi intestazione.

## Valore restituito

Matrice di stringhe. Stringhe graphicHex|hueHex|indice|nome, ad esempio 0x0001|0x0000|1|scelta. La mancanza di un menu adatto risulta in un array vuoto.

## Comportamento

- Viene selezionato l'ultimo menu non eliminato con la sottostringa del titolo corrispondente. Il comando non apre il menu, non inserisce un hook e non seleziona un elemento. Questo non è un menu contestuale o un normale gump del server.
- L'ordine corrisponde ai punti del modello. L'elenco è un'istantanea; le successive modifiche al menu non aggiornano l'array salvato.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Visualizza tutti gli elementi - script diretto

**Parametri e flusso di esecuzione:**

- Un array vuoto è sicuro per il ciclo.

```csharp
var items = UO.GetMenuItemsEx("");
for (int i = (int)(0); i <= ArrayLength(items)-1; i += (int)(1))
{
    UO.Print(items[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Il primo punto è la funzione dello script

**Parametri e flusso di esecuzione:**

- L'indice 0 viene letto solo dopo aver controllato la dimensione.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetMenuItemsEx("");
    if (Truth(ArrayLength(items) > 0))
    {
        UO.Print(items[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Salva istantanea prima di chiudere - Classe di script

**Parametri e flusso di esecuzione:**

- L'array rimane disponibile dopo aver annullato il menu del server.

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
        var items = UO.GetMenuItemsEx("");
        UO.CloseMenu();
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
