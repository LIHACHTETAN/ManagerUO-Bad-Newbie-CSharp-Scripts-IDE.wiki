[Українська](API-UO-IsActiveSpellAbility) · [Русский](RU-API-UO-IsActiveSpellAbility) · [English](EN-API-UO-IsActiveSpellAbility) · [Deutsch](DE-API-UO-IsActiveSpellAbility) · [Français](FR-API-UO-IsActiveSpellAbility) · [Italiano](IT-API-UO-IsActiveSpellAbility) · [Español](ES-API-UO-IsActiveSpellAbility) · [繁體中文](ZH-TW-API-UO-IsActiveSpellAbility) · [日本語](JA-API-UO-IsActiveSpellAbility) · [한국어](KO-API-UO-IsActiveSpellAbility)

# UO.IsActiveSpellAbility

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
dynamic UO.IsActiveSpellAbility(object? arg0);
```

Controlla se il server ha segnalato lo stato attivo dell'abilità/incantesimo selezionato. Utile prima di riattivare un'abilità canalizzata. Non accende nulla, non lancia né seleziona un bersaglio.

## Parametri

- `SpellName` - Unico parametro richiesto: un nome inglese dal catalogo degli incantesimi o l'intero ID. Ad esempio, "Fiducia" e 402 rappresentano lo stesso incantesimo Bushido. Il caso non è importante; i caratteri di sottolineatura nel nome vengono sostituiti con spazi. Viene riconosciuta anche la linea numerica. Non superare il carattere ID, l'oggetto type o il numero di abilità.

## Valore restituito

int: 1 - il server ha segnalato lo stato attivo di questo ID; 0 - al momento non esiste uno stato attivo del genere. In C# controlla il risultato numerico: if (UO.IsActiveSpellAbility(402) != 0) { ... }. Questo è un segno logico, non il numero, il tempo o il risultato dell'ultimo lancio. Nome sconosciuto, ID fuori 1…65535 e nessuno stato risultante fornisce anche 0.

## Comportamento

- L'elenco aggiorna il pacchetto server 0xBF/0x25: abilitandolo aggiunge ID, disabilitandolo lo rimuove. Funziona senza finestra grafica e senza pulsante di incantesimo sullo schermo. La chiusura di una finestra salva lo stato; interrompere la connessione lo cancella. Rispondere 0 non prova che il personaggio non sia in grado di lanciare l'incantesimo. Il server dovrebbe inviare questo stato; Questo non è un controllo universale per tutti i buff. Per Guarigione/Richiamo istantaneo, un esempio del genere non conferma un lancio riuscito. La durata dell'incantesimo, il mana rimanente, la disponibilità e il successo non sono determinati da questo comando.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Controllo dello stato utilizzando ID - script diretto

**Parametri e flusso di esecuzione:**

- 402 - ID Fiducia. La variabile attiva contiene 1 o 0; true è equivalente a 1 qui. Il messaggio descrive lo stato ricevuto, non il risultato del tentativo di cast.

```csharp
var active = UO.IsActiveSpellAbility(402);
if (Truth(Truth(active) == true))
{
    UO.Print("Confidence is active");
}
else
{
    UO.Print("No active Confidence state received");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Non ripetere l'abilità attiva - Funzione script

**Parametri e flusso di esecuzione:**

- "Fiducia" - lo stesso ID 402. Cast accetta solo il nome. La richiesta viene inviata una volta se non è presente uno stato attivo; non garantisce il successo sul server. Non eseguire questo frammento in un ciclo veloce; la risposta del server potrebbe subire ritardi.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsActiveSpellAbility("Confidence") == 0))
    {
        UO.Cast("Confidence");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. In attesa di riconoscimento con limite - Classe script

**Parametri e flusso di esecuzione:**

- spell - nome o ID; previsto — true per accendere, false per spegnere; timeoutMs: limite di attesa in millisecondi. Main attende fino a 500 ms con controlli ogni 25 ms e non lancia nulla. La funzione restituisce true se c'è una corrispondenza, altrimenti false. Questa è un'aspettativa limitata di uno stato locale, non una prova del motivo del suo cambiamento; il tempo effettivo può aumentare se lo script è in pausa o sotto carico.

## Incantesimi/Incantesimi

[Incantesimi/Incantesimi](IT-Spell-Catalog)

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
        if (Truth(WaitAbilityState("Confidence", true, 500)))
        {
            UO.Print("Active state received");
        }
        else
        {
            UO.Print("No active state before timeout");
        }

        return null;
    }

    dynamic WaitAbilityState(dynamic spell, dynamic expected, dynamic timeoutMs)
    {
        var elapsed = 0;
        while (Truth(elapsed < timeoutMs))
        {
            if (Truth((UO.IsActiveSpellAbility(spell) == 1) == expected))
            {
                return true;
            }

            UO.Wait(25);
            elapsed = elapsed + 25;
        }

        return Truth((UO.IsActiveSpellAbility(spell) == 1) == expected);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
