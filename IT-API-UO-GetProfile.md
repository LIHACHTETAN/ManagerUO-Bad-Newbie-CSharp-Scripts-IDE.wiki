[Українська](API-UO-GetProfile) · [Русский](RU-API-UO-GetProfile) · [English](EN-API-UO-GetProfile) · [Deutsch](DE-API-UO-GetProfile) · [Français](FR-API-UO-GetProfile) · [Italiano](IT-API-UO-GetProfile) · [Español](ES-API-UO-GetProfile) · [繁體中文](ZH-TW-API-UO-GetProfile) · [日本語](JA-API-UO-GetProfile) · [한국어](KO-API-UO-GetProfile)

# UO.GetProfile

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Firme C#

```csharp
string UO.GetProfile(object? arg0);
```

Legge la descrizione del carattere pubblico che il server invia per la finestra Profilo. Utile per leggere note o cercare testo nella descrizione del carattere selezionato. Queste non sono impostazioni del profilo manager.

## Parametri

- `serial` — Carattere seriale: un numero, una stringa con ID 0x... o un selettore di oggetto come "self" o "lasttarget". Non si tratta di un tipo di corpo, di un nome di file o di un profilo manager.

## Valore restituito

string — testo della descrizione principale, senza titolo e firma. La descrizione vuota è legale; è possibile anche un risultato vuoto se non c'è risposta entro 3 secondi. Questo non è true/false. Ad ogni chiamata viene inviata una richiesta; se la descrizione è già salvata nella sessione, viene restituita immediatamente, inclusa una bozza della finestra aperta. Questa non è una garanzia di una nuova risposta del server.

## Comportamento

- La descrizione e la sua bozza appartengono alla sessione. Chiudendo la finestra di gioco li salva senza pubblicarli, aprendoli ripristina la finestra del Profilo. Chiudendo esplicitamente il proprio Profilo si invia il testo modificato una sola volta; il testo di qualcun altro non viene inviato. La nuova risposta del server sostituisce i vecchi dati, disconnettendo la connessione li cancella. GetProfile non modifica nulla in sé.

## Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

### 1. Applicazione diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- "self" - descrizione del tuo personaggio; non la configurazione dell'account. Viene visualizzato il testo ricevuto dal server o già salvato nella sessione.

```csharp
var note = UO.GetProfile("self");
if (Truth(note != ""))
{
    UO.Print(note);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Condizioni del gioco - funzione scenario

**Parametri e flusso di esecuzione:**

- Richiede lasttarget esistente. FindText cerca la parola "Guaritore" con distinzione tra maiuscole e minuscole nel testo libero. Se c'è una corrispondenza, AddObject salva il serial selezionato sotto il nome healerNote. Questa è una nota dell'utente, non una prova della professione NPC.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Exists("lasttarget"))))
    {
        return null;
    }

    var note = UO.GetProfile("lasttarget");
    if (Truth(FindText(note, "Healer") > 0))
    {
        UO.AddObject("healerNote", "lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
int FindText(int start, object? text, object? value)
{
    string input = Convert.ToString(text) ?? "";
    return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
}
```

### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- L'intera funzione HasPublicNote è riportata di seguito. Verifica l'esistenza di un oggetto e di una sottostringa, restituendo true/false. "Gilda" - testo dimostrativo; una risposta vuota non conferma l'assenza di tale record sul server.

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
        if (Truth(HasPublicNote("lasttarget", "Guild")))
        {
            UO.AddObject("guildNote", "lasttarget");
        }

        return null;
    }

    dynamic HasPublicNote(dynamic serial, dynamic phrase)
    {
        if (!(Truth(UO.Exists(serial))))
        {
            return false;
        }

        return FindText(UO.GetProfile(serial), phrase) > 0;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    int FindText(object? text, object? value) => (Convert.ToString(text) ?? "").IndexOf(Convert.ToString(value) ?? "", StringComparison.Ordinal) + 1;
    int FindText(int start, object? text, object? value)
    {
        string input = Convert.ToString(text) ?? "";
        return input.IndexOf(Convert.ToString(value) ?? "", Math.Clamp(start - 1, 0, input.Length), StringComparison.Ordinal) + 1;
    }
}
```
