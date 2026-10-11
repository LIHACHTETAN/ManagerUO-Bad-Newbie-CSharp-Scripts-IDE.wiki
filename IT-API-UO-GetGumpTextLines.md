[Українська](API-UO-GetGumpTextLines) · [Русский](RU-API-UO-GetGumpTextLines) · [English](EN-API-UO-GetGumpTextLines) · [Deutsch](DE-API-UO-GetGumpTextLines) · [Français](FR-API-UO-GetGumpTextLines) · [Italiano](IT-API-UO-GetGumpTextLines) · [Español](ES-API-UO-GetGumpTextLines) · [繁體中文](ZH-TW-API-UO-GetGumpTextLines) · [日本語](JA-API-UO-GetGumpTextLines) · [한국어](KO-API-UO-GetGumpTextLines)

# UO.GetGumpTextLines

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.GetGumpTextLines(object? arg0);
```

Restituisce testi non vuoti di etichette, HTML, campi di input ed etichette di interruttori gump del server.

## Parametri

- `GumpIndex` — Obbligatorio int — indice del server attivo gump, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; controlla GetGumpID/GetGumpSerial prima di agire.

## Valore restituito

Array<string> — testi non vuoti di etichette, HTML, campi di input e etichette di commutazione. [] - indice non valido o nessun elemento corrispondente. L'indice della riga inizia con 0; non è il controllo ID.

## Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Solo testo; ButtonID, dimensioni e struttura non sono inclusi. Non stampa nulla in più.
- GetGumpTextLines non apre una finestra di testo.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Leggi la prima riga: script diretto

**Parametri e flusso di esecuzione:**

- 0 — indice della finestra. ArrayLength verifica la presenza di una linea prima di chiamare le linee[0].

```csharp
var lines = UO.GetGumpTextLines(0);
if (Truth(ArrayLength(lines) > 0))
{
    UO.Print(lines[0]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Attraversa tutte le linee senza finestra automatica - funzione script

**Parametri e flusso di esecuzione:**

- SetSilentMode(1) disabilita la finestra di testo aggiuntiva. La Print esplicita nell'esempio stampa ancora le stringhe.
- i è l'indice dell'array; Prendere ID del pulsante/interruttore desiderato dalla descrizione corrispondente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(1);
    var lines = UO.GetGumpTextLines(0);
    var i = 0;
    while (Truth(i < ArrayLength(lines)))
    {
        UO.Print(lines[i]);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Leggi i dati dell'ultima finestra del server aperta - Classe script

**Parametri e flusso di esecuzione:**

- Il conteggio viene convertito nell'indice dell'ultima finestra. I dati vengono letti dal server gump caricato; le finestre locali non sono incluse qui.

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
        int count = UO.GetGumpsCount();
        if (count == 0)
            return null;
        int index = count - 1;
        var lines = UO.GetGumpTextLines(index);
        foreach (object? line in (object? [])lines)
            UO.Print(Convert.ToString(line) ?? "");
        return null;
    }
}
```
