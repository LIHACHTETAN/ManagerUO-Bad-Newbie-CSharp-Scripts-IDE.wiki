[Українська](API-UO-WaitingForMenu) · [Русский](RU-API-UO-WaitingForMenu) · [English](EN-API-UO-WaitingForMenu) · [Deutsch](DE-API-UO-WaitingForMenu) · [Français](FR-API-UO-WaitingForMenu) · [Italiano](IT-API-UO-WaitingForMenu) · [Español](ES-API-UO-WaitingForMenu) · [繁體中文](ZH-TW-API-UO-WaitingForMenu) · [日本語](JA-API-UO-WaitingForMenu) · [한국어](KO-API-UO-WaitingForMenu)

# UO.WaitingForMenu

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
int UO.WaitingForMenu(object? arg0);
int UO.WaitingForMenu(object? arg0, object? arg1);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.WaitingForMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Il numero richiesto di apparizioni del menu del server è limitato.

## Parametri

- `delay` — timeout int in millisecondi, il negativo diventa 0. Anche con 0 viene eseguito un controllo.
- `delayValue` — timeout int in millisecondi, il negativo diventa 0. Anche con 0 viene eseguito un controllo.
- `menuCount` - Numero facoltativo di presenze, minimo 1; l'impostazione predefinita è 1. Questo non è il numero di voci di menu.
- `menuCountValue` - Numero facoltativo di presenze, minimo 1; l'impostazione predefinita è 1. Questo non è il numero di voci di menu.
- `blockMenu` — Un numero opzionale diverso da zero chiude il menu quando la condizione è soddisfatta; 0 lo lascia.
- `blockMenuValue` — Un numero opzionale diverso da zero chiude il menu quando la condizione è soddisfatta; 0 lo lascia.
- `menuName` - Titolo esatto opzionale, con distinzione tra maiuscole e minuscole; vuoto permette a chiunque.
- `menuNameValue` - Titolo esatto opzionale, con distinzione tra maiuscole e minuscole; vuoto permette a chiunque.
- `skillOrSerial` - Ultimo argomento facoltativo: TriggerWaitAction può utilizzare prima l'abilità denominata o l'oggetto denominato serial. Per impostazione predefinita, 0 non è alcuna azione.

## Valore restituito

Flag numerico int: 1 - si notano almeno menuCount diverse occorrenze e l'ultima ha il titolo desiderato; 0 - timeout. Il menu esistente può essere contato immediatamente.

## Comportamento

- Dopo TriggerWaitAction si legge GetLastMenuIdentity; la nuova identità aumenta il contatore. Un'identità vuota resetta la memoria di quella precedente, quindi lo stesso menù potrà essere ricalcolato dopo la chiusura/riapertura.
- Il limite del conteggio viene controllato solo con una nuova identità. Se e corrisponde, blockMenu chiude il menu. Tra i controlli da UO.Wait a 25 ms; l'intestazione viene controllata da Ordinal, non da sottostringa.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il numero richiesto di apparizioni del menu del server è limitato.

```csharp
UO.Print(UO.WaitingForMenu(3000));
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Dopo TriggerWaitAction si legge GetLastMenuIdentity; la nuova identità aumenta il contatore. Un'identità vuota resetta la memoria di quella precedente, quindi lo stesso menù potrà essere ricalcolato dopo la chiusura/riapertura.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"));
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il limite del conteggio viene controllato solo con una nuova identità. Se e corrisponde, blockMenu chiude il menu. Tra i controlli da UO.Wait a 25 ms; l'intestazione viene controllata da Ordinal, non da sottostringa.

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
        var found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget");
        if (Truth(found))
        {
            UO.Print(UO.GetLastMenuItems());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
