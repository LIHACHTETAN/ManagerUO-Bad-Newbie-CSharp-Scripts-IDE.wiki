[Українська](API-UO-WaitMenu) · [Русский](RU-API-UO-WaitMenu) · [English](EN-API-UO-WaitMenu) · [Deutsch](DE-API-UO-WaitMenu) · [Français](FR-API-UO-WaitMenu) · [Italiano](IT-API-UO-WaitMenu) · [Español](ES-API-UO-WaitMenu) · [繁體中文](ZH-TW-API-UO-WaitMenu) · [日本語](JA-API-UO-WaitMenu) · [한국어](KO-API-UO-WaitMenu)

# UO.WaitMenu

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
void UO.WaitMenu(object? arg0, object? arg1);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitMenu(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Registra fino a tre hook di menu utilizzabili una sola volta.

## Parametri

- `prompt` - Stringa del modello del titolo del menu del server. Le coppie vengono passate nell'ordine intestazione, elemento.
- `MenuCaption` - Stringa del modello del titolo del menu del server. Le coppie vengono passate nell'ordine intestazione, elemento.
- `prompt1` - Stringa del modello del titolo del menu del server. Le coppie vengono passate nell'ordine intestazione, elemento.
- `prompt2` - Stringa del modello del titolo del menu del server. Le coppie vengono passate nell'ordine intestazione, elemento.
- `prompt3` - Stringa del modello del titolo del menu del server. Le coppie vengono passate nell'ordine intestazione, elemento.
- `choice` — Riga per la selezione di un elemento per l'intestazione corrispondente. Non il normale pulsante gump ID.
- `ElementCaption` — Riga per la selezione di un elemento per l'intestazione corrispondente. Non il normale pulsante gump ID.
- `choice1` — Riga per la selezione di un elemento per l'intestazione corrispondente. Non il normale pulsante gump ID.
- `choice2` — Riga per la selezione di un elemento per l'intestazione corrispondente. Non il normale pulsante gump ID.
- `choice3` — Riga per la selezione di un elemento per l'intestazione corrispondente. Non il normale pulsante gump ID.

## Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Ogni coppia viene passata a _manager.AddMenuHook(prompt, scelta, false). Le forme registrate sono argomenti 2/4/6. false denota un hook occasionale; AutoMenu/due argomenti VendorMenu usa un hook costante.
- Non blocca lo script finché non viene visualizzato il menu. Il gancio viene consumato dal gestore quando il menu è adatto; il risultato dell'esecuzione da parte del server non viene restituito. Per un menu utilizzare WaitingMenu, per i ganci - MenuHookPresent.
- Per i moduli di menu/scelta, il gestore seleziona il primo menu il cui titolo contiene prompt, senza distinzione tra maiuscole e minuscole; SessionMenu seleziona il primo elemento il cui nome contiene una scelta, anch'essa senza distinzione tra maiuscole e minuscole. Il testo vuoto è adatto a chiunque; il testo numerico è un frammento del nome, non un indice. Una selezione riuscita invia una risposta e chiude il menu locale. Un hook singolo viene eliminato solo dopo una selezione riuscita; rimane un gancio permanente.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Registra fino a tre hook di menu utilizzabili una sola volta.

```csharp
UO.WaitMenu("Craft", "Tools");
```

### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Ogni coppia viene passata a _manager.AddMenuHook(prompt, scelta, false). Le forme registrate sono argomenti 2/4/6. false denota un hook occasionale; AutoMenu/due argomenti VendorMenu usa un hook costante.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitMenu("Craft", "Tools", "Tools", "Shovel");
    return null;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Non blocca lo script finché non viene visualizzato il menu. Il gancio viene consumato dal gestore quando il menu è adatto; il risultato dell'esecuzione da parte del server non viene restituito. Per un menu utilizzare WaitingMenu, per i ganci - MenuHookPresent.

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
        UO.WaitMenu("Craft", "Tools", "Tools", "Shovel", "Amount", "One");
        UO.Print(UO.MenuHookPresent());
        return null;
    }
}
```
