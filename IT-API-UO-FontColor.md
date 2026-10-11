[Українська](API-UO-FontColor) · [Русский](RU-API-UO-FontColor) · [English](EN-API-UO-FontColor) · [Deutsch](DE-API-UO-FontColor) · [Français](FR-API-UO-FontColor) · [Italiano](IT-API-UO-FontColor) · [Español](ES-API-UO-FontColor) · [繁體中文](ZH-TW-API-UO-FontColor) · [日本語](JA-API-UO-FontColor) · [한국어](KO-API-UO-FontColor)

# UO.FontColor

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.FontColor(object? arg0);
```

Imposta hue sul successivo UO.UOAMessage locale di questo script. Non cambia il colore del discorso del personaggio, il normale tema UO.Print, InfoFindList o IDE.

## Parametri

- `color` — Indice numerico obbligatorio hue 0..65535, ad esempio 0x0044. Questo non è RGB. int è memorizzato all'interno e quando l'output viene ridotto a ushort; -1 NON significa reset e diventa 65535. Il valore iniziale del nuovo runtime è 0x03B2. Non esiste forma senza argomento.

## Valore restituito

void: nessun risultato, vecchio colore o segno di successo. Per ripristinare l'impostazione in un secondo momento, memorizza il hue selezionato in una variabile di script.

## Comportamento

- Cambia solo stato.FontColor, non stampa un messaggio né invia un pacchetto di rete.
- Valido fino al successivo FontColor nello stesso runtime. Un'altra scrittura indipendente ha il proprio stato. UO.Print(text,color) imposta direttamente il colore e non legge FontColor.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Evidenzia Avviso inventario - Script diretto

**Parametri e flusso di esecuzione:**

- 0x0021 — indice hue; La tonalità finale dipende dai file tonalità del cliente. Il messaggio è visibile localmente; non è parlato dal personaggio.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Procedura generale di notifica del colore - Funzione script

**Parametri e flusso di esecuzione:**

- L'avviso completo accetta testo e hue. L'ultimo hue installato rimane per il successivo UOAMessage di questo runtime. Non esiste FontColor() integrato per la lettura qui.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

### 3. Ripristina colore base noto - Classe script

**Parametri e flusso di esecuzione:**

- 0x03B2 — valore iniziale FontColor del nuovo runtime. Infine restituisce esattamente la base selezionata in caso di normale completamento/gestione degli errori; non ripristina il valore precedente sconosciuto.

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
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```
