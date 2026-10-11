[Українська](API-UO-GetColor) · [Русский](RU-API-UO-GetColor) · [English](EN-API-UO-GetColor) · [Deutsch](DE-API-UO-GetColor) · [Français](FR-API-UO-GetColor) · [Italiano](IT-API-UO-GetColor) · [Español](ES-API-UO-GetColor) · [繁體中文](ZH-TW-API-UO-GetColor) · [日本語](JA-API-UO-GetColor) · [한국어](KO-API-UO-GetColor)

# UO.GetColor

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.GetColor();
string UO.GetColor(object? arg0);
```

Legge l'oggetto hue e lo formatta come una stringa esadecimale.

## Parametri

- `id` è il Serial/ID dell'oggetto, non graphic/type. Numero, stringa esadecimale, nome standard self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nome AddObject. L'alias deve essere impostato; l'esistenza è controllata da Exists. La forma registrata senza argomenti utilizza self.

## Valore restituito

string della forma "0x0481" - codice hue/colore, quattro cifre esadecimali dopo 0x. Per un oggetto mancante, viene restituito "0x0000"; lo stesso codice si verifica per un articolo non verniciato. Il colore non è graphic/type o unico serial.

## Comportamento

- Vengono letti gli ultimi dati già noti al client; la richiesta di aggiornamento non viene inviata al server.
- Un oggetto sconosciuto e una proprietà non ancora recuperata possono avere un valore nullo/vuoto. Controlla Exists e le condizioni di una particolare azione.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Scopri il colore dell'ultimo oggetto: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- id=lastobject - ultimo oggetto utilizzato.
- Il risultato è già una stringa esadecimale e non richiede Int2Hex.

```csharp
var hue = UO.GetColor("lastobject");
UO.Print(hue);
```

### 2. Cerca un oggetto dello stesso colore - funzione script

**Parametri e flusso di esecuzione:**

- type e hue sono caratteristiche diverse del campione; FindType accetta entrambe le rappresentazioni esadecimali.
- corrispondenza - trovato serial o una stringa vuota. Il colore non sostituisce type.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var sample = UO.GetSerial("lastobject");
    if (Truth(UO.Exists(sample)))
    {
        var type = UO.GetGraphic(sample);
        var hue = UO.GetColor(sample);
        var match = UO.FindType(type, hue, "backpack");
        UO.Print(match);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Converti hue in numero intero per il confronto - classe di script

**Parametri e flusso di esecuzione:**

- GetColor legge self; Hex2Int converte il testo esadecimale in int.
- Il null hue di per sé non dice se un personaggio è presente nel mondo.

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
        var hue = UO.Hex2Int(UO.GetColor("self"));
        if (Truth(hue == 0))
        {
            UO.Print("Hue is zero");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
