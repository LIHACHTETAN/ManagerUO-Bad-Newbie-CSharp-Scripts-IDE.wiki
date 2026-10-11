[Українська](API-UO-SetGump) · [Русский](RU-API-UO-SetGump) · [English](EN-API-UO-SetGump) · [Deutsch](DE-API-UO-SetGump) · [Français](FR-API-UO-SetGump) · [Italiano](IT-API-UO-SetGump) · [Español](ES-API-UO-SetGump) · [繁體中文](ZH-TW-API-UO-SetGump) · [日本語](JA-API-UO-SetGump) · [한국어](KO-API-UO-SetGump)

# UO.SetGump

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.SetGump(object? arg0, object? arg1, object? arg2);
void UO.SetGump(object? arg0, object? arg1, object? arg2, object? arg3);
```

Modifica il campo di un server gump esistente.

## Parametri

- `gumpId` - Solo forma a quattro argomenti: serial/id o indice Gump zero. Il modulo con tre usi -1 - l'ultimo/gump selezionato.
- `identifier` — Stringa "checkbox", "radio" o "textentry", maiuscole e minuscole non sono importanti. Un nome non supportato non modifica il campo.
- `key` - int: primo elemento LocalSerial/ID, quindi indice zero tra gli elementi del tipo specificato. Nessun elemento: messaggio di errore.
- `stateValue` — Per casella di controllo/radio: "checked", "true" senza distinzione tra maiuscole e minuscole o int riconosciuti diversi da zero; l'altro si spegne. Per l'immissione di testo: tutto il testo fino a ToString.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- SetGumpValue chiama TrySetGumpValue; con 0 visualizza un messaggio. Cambia il campo locale di un gump già esistente e non registra un hook in attesa di una nuova finestra.
- La modifica della casella di controllo/immissione di testo non invia automaticamente una risposta al server. Per rispondere selezionare il pulsante tramite SendGumpSelect/WaitGump; I pulsanti di opzione vengono elaborati in una vista separata.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Modifica il campo di un server gump esistente.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.SetGump("checkbox", 0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- SetGumpValue chiama TrySetGumpValue; con 0 visualizza un messaggio. Cambia il campo locale di un gump già esistente e non registra un hook in attesa di una nuova finestra.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.SetGump(0, "textentry", 0, "Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- La modifica della casella di controllo/immissione di testo non invia automaticamente una risposta al server. Per rispondere selezionare il pulsante tramite SendGumpSelect/WaitGump; I pulsanti di opzione vengono elaborati in una vista separata.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SetGump("radio", 0, "true");
            UO.SetGump("checkbox", 0, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
