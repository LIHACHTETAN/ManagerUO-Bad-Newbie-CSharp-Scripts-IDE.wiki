[Українська](API-UO-AddGate) · [Русский](RU-API-UO-AddGate) · [English](EN-API-UO-AddGate) · [Deutsch](DE-API-UO-AddGate) · [Français](FR-API-UO-AddGate) · [Italiano](IT-API-UO-AddGate) · [Español](ES-API-UO-AddGate) · [繁體中文](ZH-TW-API-UO-AddGate) · [日本語](JA-API-UO-AddGate) · [한국어](KO-API-UO-AddGate)

# UO.AddGate

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.AddGate(object? arg0);
```

## Parametri

- `bookSerial` è un valore identificativo che lo script compatibile salva come voce dell'elenco legacy. Al momento dell'esecuzione corrente, il valore viene serializzato in una stringa; Il comando non verifica l'esistenza di un oggetto nel mondo.

## Valore restituito

`void`. Il team non conferma la disponibilità del libro o la creazione del portale di gioco.

## Comportamento

- Il valore viene aggiunto all'elenco `AddGate` dello stato di runtime corrente. In ClassicUO, questo elenco di compatibilità non attiva un'azione di gioco e non dispone di un getter pubblico documentato da leggere.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Salva l'ID come dati legacy senza aprire il cancello. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Salva l'ID come dati legacy senza aprire il cancello.

```csharp
UO.AddGate("0x40012345");
```

### 2. Utilizza il valore della stringa passata a uno script compatibile. - funzione di script

**Parametri e flusso di esecuzione:**

- Utilizza il valore della stringa passata a uno script compatibile.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bookSerial = "0x40012345";
    UO.AddGate(bookSerial);
    return null;
}
```

### 3. Scrivere il valore nell'elenco di runtime AddGate. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Scrivere il valore nell'elenco di runtime AddGate.
- La chiamata memorizza i dati di compatibilità; non usa il libro al mondo.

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
        RememberGateBook("0x40012345");
        return null;
    }

    void RememberGateBook(dynamic bookSerial)
    {
        UO.AddGate(bookSerial);
    }
}
```
