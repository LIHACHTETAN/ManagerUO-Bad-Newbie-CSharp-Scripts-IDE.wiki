[Українська](API-UO-GetEasyUO) · [Русский](RU-API-UO-GetEasyUO) · [English](EN-API-UO-GetEasyUO) · [Deutsch](DE-API-UO-GetEasyUO) · [Français](FR-API-UO-GetEasyUO) · [Italiano](IT-API-UO-GetEasyUO) · [Español](ES-API-UO-GetEasyUO) · [繁體中文](ZH-TW-API-UO-GetEasyUO) · [日本語](JA-API-UO-GetEasyUO) · [한국어](KO-API-UO-GetEasyUO)

# UO.GetEasyUO

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.GetEasyUO(object? arg0);
```

Legge una stringa dal registro Windows dell'utente EasyUO.

## Parametri

- `number` è l'int/valore da convertire da NumberConversions.ToInt. Costituisce il valore del registro dei nomi decimali.

## Valore restituito

string — valore HKCU\Software\EasyUO\<numero>; se non è presente viene controllato il nome *<numero>. Se la chiave/valore è mancante o esterna a Windows, viene restituita una stringa vuota.

## Comportamento

- La lettura non crea una chiave né accede al mondo di gioco. L'interfaccia del registro legacy è diversa da GetGlobal. L'errore di accesso al registro di sistema potrebbe diffondersi; non c'è una presa separata nel bridge.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi la voce 1 - script diretto

**Parametri e flusso di esecuzione:**

- Il nome viene letto prima 1, poi *1.

```csharp
var value = UO.GetEasyUO(1);
UO.Print(value);
```

### 2. Controlla il risultato vuoto - funzione script

**Parametri e flusso di esecuzione:**

- Una stringa vuota non può contenere alcun valore o contenere testo vuoto memorizzato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetEasyUO(999);
    if (Truth(Len(value) == 0))
    {
        UO.Print("empty");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Numero salvato - classe di script

**Parametri e flusso di esecuzione:**

- Il numero definisce il valore del registro, non il serial dell'oggetto.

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
        var number = 2;
        var value = UO.GetEasyUO(number);
        UO.Print(value);
        return null;
    }
}
```
