[Українська](UO-Topic-character-Part-3) · [Русский](RU-UO-Topic-character-Part-3) · [English](EN-UO-Topic-character-Part-3) · [Deutsch](DE-UO-Topic-character-Part-3) · [Français](FR-UO-Topic-character-Part-3) · [Italiano](IT-UO-Topic-character-Part-3) · [Español](ES-UO-Topic-character-Part-3) · [繁體中文](ZH-TW-UO-Topic-character-Part-3) · [日本語](JA-UO-Topic-character-Part-3) · [한국어](KO-UO-Topic-character-Part-3)

# Carattere — 3

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

## Parti del riferimento

[1](IT-UO-Topic-character) · [2](IT-UO-Topic-character-Part-2) · [3](IT-UO-Topic-character-Part-3) · [4](IT-UO-Topic-character-Part-4)

## Riferimento completo dei comandi

---

<a name="uo-isfrozen"></a>
## UO.IsFrozen

[Українська](UO-Topic-character-Part-3#uo-isfrozen) · [Русский](RU-UO-Topic-character-Part-3#uo-isfrozen) · [English](EN-UO-Topic-character-Part-3#uo-isfrozen) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isfrozen) · [Français](FR-UO-Topic-character-Part-3#uo-isfrozen) · [Italiano](IT-UO-Topic-character-Part-3#uo-isfrozen) · [Español](ES-UO-Topic-character-Part-3#uo-isfrozen) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isfrozen) · [日本語](JA-UO-Topic-character-Part-3#uo-isfrozen) · [한국어](KO-UO-Topic-character-Part-3#uo-isfrozen)

<a name="uo-isfrozen-firme-c"></a>
### Firme C#

```csharp
int UO.IsFrozen();
int UO.IsFrozen(object? arg0);
```

Controlla il flag di paralisi del personaggio noto al client.

<a name="uo-isfrozen-parametri"></a>
### Parametri

- `value` - Opzionale serial/ID mobile: numero, stringa esadecimale, self, lasttarget o altro nome di oggetto standard o nome AddObject. Questo non è graphic/type. Senza argomento, viene utilizzato self. Il nome sconosciuto viene risolto in 0; l'obiettivo non si apre.

<a name="uo-isfrozen-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - caricato mobile ha flag IsParalyzed; 0 (condizione non soddisfatta) - nessun flag, mobile sconosciuto, eliminato o l'oggetto è un elemento. Questo non è un momento di paralisi e non garantisce la capacità di muoversi con un risultato di 0.

<a name="uo-isfrozen-comportamento"></a>
### Comportamento

- Usa Paralyzed per controllare la bandiera della paralisi. Le opzioni Is/Get, GetParalisa, Frozen e GetLocked leggono lo stesso flag.
- Il comando legge solo i dati locali. Non applica né rimuove la paralisi, non ne attende la fine e non invia una richiesta di aggiornamento al server.
- Il risultato di questo comando è di tipo int: usa if (valore != 0) o if (valore == 0). Non sono consentiti confronti diretti con true/false e if (valore) in C#. Il valore conserva il significato del flag, non la quantità o ID.

<a name="uo-isfrozen-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-isfrozen-1-mettiti-alla-prova-tramite-true---script-diretto"></a>
#### 1. Mettiti alla prova tramite true - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote selezionano self. lo stato memorizza un'istantanea della bandiera; true è la costante numerica 1.
- Un risultato di false non esclude un muro, mancanza di resistenza o altro motivo per fermarsi.

```csharp
var state = UO.IsFrozen();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isfrozen-2-controlla-la-funzione-script-mobile-selezionata"></a>
#### 2. Controlla la funzione script mobile selezionata

**Parametri e flusso di esecuzione:**

- target memorizza la stringa esadecimale serial dell'ultimo target. IsNpc controlla che sia il mobile caricato, giocatori compresi.
- Il comando con l'argomento legge target. Non sceglie un nuovo personaggio né cambia lasttarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsFrozen(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isfrozen-3-attesa-limitata-per-la-rimozione-della-paralisi---classe-scenario"></a>
#### 3. Attesa limitata per la rimozione della paralisi - classe scenario

**Parametri e flusso di esecuzione:**

- Non più di 10 pause per 100 ms. Ogni chiamata senza argomento rilegge self.
- Dopo il ciclo, la presenza di self viene controllata separatamente. Questa è un'osservazione per circa un secondo più l'esecuzione dei comandi e non una rimozione garantita della paralisi.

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
        var attempts = 0;
        while (Truth(Truth(UO.IsFrozen()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsFrozen()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ishidden"></a>
## UO.IsHidden

[Українська](UO-Topic-character-Part-3#uo-ishidden) · [Русский](RU-UO-Topic-character-Part-3#uo-ishidden) · [English](EN-UO-Topic-character-Part-3#uo-ishidden) · [Deutsch](DE-UO-Topic-character-Part-3#uo-ishidden) · [Français](FR-UO-Topic-character-Part-3#uo-ishidden) · [Italiano](IT-UO-Topic-character-Part-3#uo-ishidden) · [Español](ES-UO-Topic-character-Part-3#uo-ishidden) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-ishidden) · [日本語](JA-UO-Topic-character-Part-3#uo-ishidden) · [한국어](KO-UO-Topic-character-Part-3#uo-ishidden)

<a name="uo-ishidden-firme-c"></a>
### Firme C#

```csharp
int UO.IsHidden();
dynamic UO.IsHidden(object? arg0);
```

Mette alla prova la furtività del personaggio.

<a name="uo-ishidden-parametri"></a>
### Parametri

- `ObjID` — Oggetto opzionale nei moduli visualizzati: serial per numero/stringa esadecimale, self, lasttarget o nome registrato AddObject. Questo non è type. Senza discutere, leggi self. Il testo sconosciuto in alcuni moduli causa un errore di conversione; controlla il nome prima di chiamare.

<a name="uo-ishidden-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito. 1 - mobile ha IsHidden, 0 non ha flag o mobile manca. Questa è una bandiera del server, non una visibilità dietro un muro.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-ishidden-comportamento"></a>
### Comportamento

- Legge il modello locale: non apre il target, non richiede lo stato, non cambia il flag e non invia il pacchetto. Un oggetto distrutto è considerato mancante anche prima che la voce venga cancellata dal dizionario.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.

<a name="uo-ishidden-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-ishidden-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote leggono self. attivo salva il risultato una volta; true e false definiscono due rami. Print visualizza solo un messaggio di esempio.

```csharp
var active = UO.IsHidden();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ishidden-2-oggetto-selezionato-e-funzione-completa-readstate---funzione-script"></a>
#### 2. Oggetto selezionato e funzione completa ReadState - funzione script

**Parametri e flusso di esecuzione:**

- lasttarget – oggetto precedentemente selezionato. Exists ne verifica la presenza. obj è l'unico parametro ReadState; la funzione restituisce il risultato del comando senza modifiche. La sua definizione è inclusa nel codice copiato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.IsHidden(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ishidden-3-notare-un-cambiamento-in-mezzo-secondo-classe-di-script"></a>
#### 3. Notare un cambiamento in mezzo secondo: classe di script

**Parametri e flusso di esecuzione:**

- Due chiamate senza argomenti leggono self, UO.Wait(500) imposta 500 millisecondi. Vengono confrontate due immagini; le transizioni intermedie possono essere saltate. Non esiste un'attesa infinita.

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
        var before = UO.IsHidden();
        await Delay(500);
        var after = UO.IsHidden();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isparalysed"></a>
## UO.IsParalysed

[Українська](UO-Topic-character-Part-3#uo-isparalysed) · [Русский](RU-UO-Topic-character-Part-3#uo-isparalysed) · [English](EN-UO-Topic-character-Part-3#uo-isparalysed) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isparalysed) · [Français](FR-UO-Topic-character-Part-3#uo-isparalysed) · [Italiano](IT-UO-Topic-character-Part-3#uo-isparalysed) · [Español](ES-UO-Topic-character-Part-3#uo-isparalysed) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isparalysed) · [日本語](JA-UO-Topic-character-Part-3#uo-isparalysed) · [한국어](KO-UO-Topic-character-Part-3#uo-isparalysed)

<a name="uo-isparalysed-firme-c"></a>
### Firme C#

```csharp
int UO.IsParalysed();
int UO.IsParalysed(object? arg0);
```

Controlla il flag di paralisi del personaggio noto al client.

<a name="uo-isparalysed-parametri"></a>
### Parametri

- `value` - Opzionale serial/ID mobile: numero, stringa esadecimale, self, lasttarget o altro nome di oggetto standard o nome AddObject. Questo non è graphic/type. Senza argomento, viene utilizzato self. Il nome sconosciuto viene risolto in 0; l'obiettivo non si apre.

<a name="uo-isparalysed-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - caricato mobile ha flag IsParalyzed; 0 (condizione non soddisfatta) - nessun flag, mobile sconosciuto, eliminato o l'oggetto è un elemento. Questo non è un momento di paralisi e non garantisce la capacità di muoversi con un risultato di 0.

<a name="uo-isparalysed-comportamento"></a>
### Comportamento

- Usa Paralyzed per controllare la bandiera della paralisi. Le opzioni Is/Get, GetParalisa, Frozen e GetLocked leggono lo stesso flag.
- Il comando legge solo i dati locali. Non applica né rimuove la paralisi, non ne attende la fine e non invia una richiesta di aggiornamento al server.
- Il risultato di questo comando è di tipo int: usa if (valore != 0) o if (valore == 0). Non sono consentiti confronti diretti con true/false e if (valore) in C#. Il valore conserva il significato del flag, non la quantità o ID.

<a name="uo-isparalysed-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-isparalysed-1-mettiti-alla-prova-tramite-true---script-diretto"></a>
#### 1. Mettiti alla prova tramite true - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote selezionano self. lo stato memorizza un'istantanea della bandiera; true è la costante numerica 1.
- Un risultato di false non esclude un muro, mancanza di resistenza o altro motivo per fermarsi.

```csharp
var state = UO.IsParalysed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isparalysed-2-controlla-la-funzione-script-mobile-selezionata"></a>
#### 2. Controlla la funzione script mobile selezionata

**Parametri e flusso di esecuzione:**

- target memorizza la stringa esadecimale serial dell'ultimo target. IsNpc controlla che sia il mobile caricato, giocatori compresi.
- Il comando con l'argomento legge target. Non sceglie un nuovo personaggio né cambia lasttarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsParalysed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isparalysed-3-attesa-limitata-per-la-rimozione-della-paralisi---classe-scenario"></a>
#### 3. Attesa limitata per la rimozione della paralisi - classe scenario

**Parametri e flusso di esecuzione:**

- Non più di 10 pause per 100 ms. Ogni chiamata senza argomento rilegge self.
- Dopo il ciclo, la presenza di self viene controllata separatamente. Questa è un'osservazione per circa un secondo più l'esecuzione dei comandi e non una rimozione garantita della paralisi.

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
        var attempts = 0;
        while (Truth(Truth(UO.IsParalysed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsParalysed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isparalyzed"></a>
## UO.IsParalyzed

[Українська](UO-Topic-character-Part-3#uo-isparalyzed) · [Русский](RU-UO-Topic-character-Part-3#uo-isparalyzed) · [English](EN-UO-Topic-character-Part-3#uo-isparalyzed) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isparalyzed) · [Français](FR-UO-Topic-character-Part-3#uo-isparalyzed) · [Italiano](IT-UO-Topic-character-Part-3#uo-isparalyzed) · [Español](ES-UO-Topic-character-Part-3#uo-isparalyzed) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isparalyzed) · [日本語](JA-UO-Topic-character-Part-3#uo-isparalyzed) · [한국어](KO-UO-Topic-character-Part-3#uo-isparalyzed)

<a name="uo-isparalyzed-firme-c"></a>
### Firme C#

```csharp
int UO.IsParalyzed();
int UO.IsParalyzed(object? arg0);
```

Controlla il flag di paralisi del personaggio noto al client.

<a name="uo-isparalyzed-parametri"></a>
### Parametri

- `ObjID` - Opzionale serial/ID mobile: numero, stringa esadecimale, self, lasttarget o altro nome di oggetto standard o nome AddObject. Questo non è graphic/type. Senza argomento, viene utilizzato self. Il nome sconosciuto viene risolto in 0; l'obiettivo non si apre.

<a name="uo-isparalyzed-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - caricato mobile ha flag IsParalyzed; 0 (condizione non soddisfatta) - nessun flag, mobile sconosciuto, eliminato o l'oggetto è un elemento. Questo non è un momento di paralisi e non garantisce la capacità di muoversi con un risultato di 0.

<a name="uo-isparalyzed-comportamento"></a>
### Comportamento

- Usa Paralyzed per controllare la bandiera della paralisi. Le opzioni Is/Get, GetParalisa, Frozen e GetLocked leggono lo stesso flag.
- Il comando legge solo i dati locali. Non applica né rimuove la paralisi, non ne attende la fine e non invia una richiesta di aggiornamento al server.
- Il risultato di questo comando è di tipo int: usa if (valore != 0) o if (valore == 0). Non sono consentiti confronti diretti con true/false e if (valore) in C#. Il valore conserva il significato del flag, non la quantità o ID.

<a name="uo-isparalyzed-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-isparalyzed-1-mettiti-alla-prova-tramite-true---script-diretto"></a>
#### 1. Mettiti alla prova tramite true - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote selezionano self. lo stato memorizza un'istantanea della bandiera; true è la costante numerica 1.
- Un risultato di false non esclude un muro, mancanza di resistenza o altro motivo per fermarsi.

```csharp
var state = UO.IsParalyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isparalyzed-2-controlla-la-funzione-script-mobile-selezionata"></a>
#### 2. Controlla la funzione script mobile selezionata

**Parametri e flusso di esecuzione:**

- target memorizza la stringa esadecimale serial dell'ultimo target. IsNpc controlla che sia il mobile caricato, giocatori compresi.
- Il comando con l'argomento legge target. Non sceglie un nuovo personaggio né cambia lasttarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsParalyzed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isparalyzed-3-attesa-limitata-per-la-rimozione-della-paralisi---classe-scenario"></a>
#### 3. Attesa limitata per la rimozione della paralisi - classe scenario

**Parametri e flusso di esecuzione:**

- Non più di 10 pause per 100 ms. Ogni chiamata senza argomento rilegge self.
- Dopo il ciclo, la presenza di self viene controllata separatamente. Questa è un'osservazione per circa un secondo più l'esecuzione dei comandi e non una rimozione garantita della paralisi.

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
        var attempts = 0;
        while (Truth(Truth(UO.IsParalyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.IsParalyzed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-ispoisoned"></a>
## UO.IsPoisoned

[Українська](UO-Topic-character-Part-3#uo-ispoisoned) · [Русский](RU-UO-Topic-character-Part-3#uo-ispoisoned) · [English](EN-UO-Topic-character-Part-3#uo-ispoisoned) · [Deutsch](DE-UO-Topic-character-Part-3#uo-ispoisoned) · [Français](FR-UO-Topic-character-Part-3#uo-ispoisoned) · [Italiano](IT-UO-Topic-character-Part-3#uo-ispoisoned) · [Español](ES-UO-Topic-character-Part-3#uo-ispoisoned) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-ispoisoned) · [日本語](JA-UO-Topic-character-Part-3#uo-ispoisoned) · [한국어](KO-UO-Topic-character-Part-3#uo-ispoisoned)

<a name="uo-ispoisoned-firme-c"></a>
### Firme C#

```csharp
int UO.IsPoisoned();
dynamic UO.IsPoisoned(object? arg0);
```

Controlla l'avvelenamento del personaggio.

<a name="uo-ispoisoned-parametri"></a>
### Parametri

- `ObjID` — Oggetto opzionale nei moduli visualizzati: serial per numero/stringa esadecimale, self, lasttarget o nome registrato AddObject. Questo non è type. Senza discutere, leggi self. Il testo sconosciuto in alcuni moduli causa un errore di conversione; controlla il nome prima di chiamare.

<a name="uo-ispoisoned-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito. 1 - mobile ha IsPoisoned, 0 non ha flag o mobile manca. Il grado di veleno e il tempo rimanente non vengono restituiti.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-ispoisoned-comportamento"></a>
### Comportamento

- Legge il modello locale: non apre il target, non richiede lo stato, non cambia il flag e non invia il pacchetto. Un oggetto distrutto è considerato mancante anche prima che la voce venga cancellata dal dizionario.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Per Poisoned/Flying viene presa in considerazione la versione del protocollo: fino a 7.0.0.0 il bit 0x04 significa veleno; iniziando con 7.0.0.0 significa fuga e il veleno viene immagazzinato separatamente. Il volo non viene calcolato da Z.

<a name="uo-ispoisoned-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-ispoisoned-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote leggono self. attivo salva il risultato una volta; true e false definiscono due rami. Print visualizza solo un messaggio di esempio.

```csharp
var active = UO.IsPoisoned();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ispoisoned-2-oggetto-selezionato-e-funzione-completa-readstate---funzione-script"></a>
#### 2. Oggetto selezionato e funzione completa ReadState - funzione script

**Parametri e flusso di esecuzione:**

- lasttarget – oggetto precedentemente selezionato. Exists ne verifica la presenza. obj è l'unico parametro ReadState; la funzione restituisce il risultato del comando senza modifiche. La sua definizione è inclusa nel codice copiato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.IsPoisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ispoisoned-3-notare-un-cambiamento-in-mezzo-secondo-classe-di-script"></a>
#### 3. Notare un cambiamento in mezzo secondo: classe di script

**Parametri e flusso di esecuzione:**

- Due chiamate senza argomenti leggono self, UO.Wait(500) imposta 500 millisecondi. Vengono confrontate due immagini; le transizioni intermedie possono essere saltate. Non esiste un'attesa infinita.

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
        var before = UO.IsPoisoned();
        await Delay(500);
        var after = UO.IsPoisoned();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isyellowhits"></a>
## UO.IsYellowHits

[Українська](UO-Topic-character-Part-3#uo-isyellowhits) · [Русский](RU-UO-Topic-character-Part-3#uo-isyellowhits) · [English](EN-UO-Topic-character-Part-3#uo-isyellowhits) · [Deutsch](DE-UO-Topic-character-Part-3#uo-isyellowhits) · [Français](FR-UO-Topic-character-Part-3#uo-isyellowhits) · [Italiano](IT-UO-Topic-character-Part-3#uo-isyellowhits) · [Español](ES-UO-Topic-character-Part-3#uo-isyellowhits) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-isyellowhits) · [日本語](JA-UO-Topic-character-Part-3#uo-isyellowhits) · [한국어](KO-UO-Topic-character-Part-3#uo-isyellowhits)

<a name="uo-isyellowhits-firme-c"></a>
### Firme C#

```csharp
int UO.IsYellowHits(object? arg0);
```

Controlla il flag giallo della barra della salute mobile.

<a name="uo-isyellowhits-parametri"></a>
### Parametri

- `id` — Obbligatorio serial/ID di un oggetto specifico: int, stringa esadecimale o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre alcuna nuova destinazione. L'argomento è obbligatorio; per te, supera self.
- `ObjID` — Obbligatorio serial/ID di un oggetto specifico: int, stringa esadecimale o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre alcuna nuova destinazione. L'argomento è obbligatorio; per te, supera self.
- `MobID` — Obbligatorio serial/ID di un oggetto specifico: int, stringa esadecimale o alias self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse o nome AddObject. Questo non è graphic/type. Il nome non specificato si risolve in 0; il comando non apre alcuna nuova destinazione. L'argomento è obbligatorio; per te, supera self.

<a name="uo-isyellowhits-valore-restituito"></a>
### Valore restituito

int 1 - caricato mobile ha l'attributo IsYellowHits. int 0 - manca l'attributo, l'oggetto non è mobile, sconosciuto o eliminato. Questo è un flag server/compatibile, non un colore del tema IDE o una quantità HP. L'assenza di un flag non dimostra vulnerabilità: il server può indicare la protezione in modo diverso.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-isyellowhits-comportamento"></a>
### Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo UO.Wait o altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- Questo è un flag server/compatibile, non il colore del tema IDE o la quantità HP. L'assenza di un flag non dimostra vulnerabilità: il server può indicare la protezione in modo diverso.

<a name="uo-isyellowhits-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-isyellowhits-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- L'argomento self seleziona esplicitamente il suo carattere. stato - solo 1/0.
- Questo è un flag server/compatibile, non il colore del tema IDE o la quantità HP. L'assenza di un flag non dimostra vulnerabilità: il server può indicare la protezione in modo diverso.

```csharp
var state = UO.IsYellowHits("self");
var hp = UO.GetHP("self");
UO.Print("Yellow flag: " + Convert.ToString(state));
UO.Print("Known HP: " + Convert.ToString(hp));
```

<a name="uo-isyellowhits-2-controlla-la-funzione-script-mobile-selezionata"></a>
#### 2. Controlla la funzione script mobile selezionata

**Parametri e flusso di esecuzione:**

- IsNpc esclude soggetto e oggetto sconosciuto. target memorizza un singolo serial anziché un riferimento live a un lasttarget mutevole.
- Il risultato si riferisce al campo IsYellowHits. I dati vengono aggiornati solo dopo che il client ha ricevuto lo stato appropriato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.IsYellowHits(target);
        UO.Print("Selected mobile state 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isyellowhits-3-confronta-lo-stato-prima-e-dopo-la-pausa-classe-di-script"></a>
#### 3. Confronta lo stato prima e dopo la pausa: classe di script

**Parametri e flusso di esecuzione:**

- UO.Wait(500): pausa in millisecondi. Successivamente, viene controllato separatamente che mobile esista ancora.
- Vengono confrontate due immagini. Le modifiche intermedie potrebbero non essere perse e questa non è una sottoscrizione continua agli eventi del server.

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
        var target = UO.GetSerial("lasttarget");
        if (Truth(UO.IsNPC(target)))
        {
            var before = UO.IsYellowHits(target);
            await Delay(500);
            if (Truth(UO.IsNPC(target)))
            {
                var after = UO.IsYellowHits(target);
                if (Truth(before != after))
                {
                    UO.Print("Flag changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
                }
            }
            else
            {
                UO.Print("Mobile left the local world");
            }
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-laststatus"></a>
## UO.LastStatus

[Українська](UO-Topic-character-Part-3#uo-laststatus) · [Русский](RU-UO-Topic-character-Part-3#uo-laststatus) · [English](EN-UO-Topic-character-Part-3#uo-laststatus) · [Deutsch](DE-UO-Topic-character-Part-3#uo-laststatus) · [Français](FR-UO-Topic-character-Part-3#uo-laststatus) · [Italiano](IT-UO-Topic-character-Part-3#uo-laststatus) · [Español](ES-UO-Topic-character-Part-3#uo-laststatus) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-laststatus) · [日本語](JA-UO-Topic-character-Part-3#uo-laststatus) · [한국어](KO-UO-Topic-character-Part-3#uo-laststatus)

<a name="uo-laststatus-firme-c"></a>
### Firme C#

```csharp
int UO.LastStatus();
```

Restituisce serial dell'ultimo oggetto per il quale il client ha accettato lo stato.

<a name="uo-laststatus-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-laststatus-valore-restituito"></a>
### Valore restituito

int è 32 bit serial, non type e non il risultato logico. 0: nessuno stato ancora accettato o il mondo è stato ripulito. Viene mantenuta la parte più significativa; un numero negativo può anche rappresentare serial. Controlla != 0, non > 0 e non == true.

<a name="uo-laststatus-comportamento"></a>
### Comportamento

- Nessun parametro. La lettura non invia pacchetti, non apre una finestra o attende una risposta. UO.GetStatus(id), RequestStats e UpdateObject richiedono solo dati: l'invio non modifica LastStatus.
- Il pacchetto ricevuto 0x11 memorizza serial e X/Y conosciuti dal client insieme in World per tutti gli script. Un oggetto sconosciuto/distrutto e un pacchetto base incompleto non sostituiscono la voce. Pacchetti successivi di altri oggetti potrebbero sostituirlo.
- X/Y è un'istantanea dell'Entità al momento della ricezione, non la posizione attuale. Per mobile queste sono celle del mondo; per un oggetto all'interno di un contenitore, queste potrebbero essere le coordinate del contenuto. Il pacchetto di stato stesso non trasmette X/Y. Lo spostamento/rimozione di un oggetto dopo la ricezione non modifica l'immagine; World.Clear lo reimposta. Per le coordinate attuali di un elemento esistente, utilizzare GetX/GetY.
- Le singole chiamate non formano un'istantanea atomica; il server può aggiornare il record tra di loro. L'uguaglianza serial non dimostra una nuova risposta specifica alla tua domanda. laststatus senza parentesi è un valore integrato attivo se lo script non lo ha sovrascritto con una variabile; UO.LastStatus() è una funzione registrata.

<a name="uo-laststatus-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-laststatus-1-leggi-lultimo-valore---script-diretto"></a>
#### 1. Leggi l'ultimo valore - script diretto

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta. Per serial, HEX conserva la comoda notazione esadecimale; per la coordinata Convert.ToString stampa il numero. La chiamata non seleziona un oggetto.

```csharp
var value = UO.LastStatus();
UO.Print("Saved value: " + Hex(value));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-laststatus-2-interroga-lo-stato-e-leggi-i-dati-noti---funzione-script"></a>
#### 2. Interroga lo stato e leggi i dati noti - funzione script

**Parametri e flusso di esecuzione:**

- soggetto — serial self. 500 è una pausa in millisecondi, scelta solo ad esempio. Non garantisce una risposta: viene mostrato il record corrente, che potrebbe rimanere vecchio o appartenere ad un altro oggetto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatus();
        UO.Print("Known value: " + Hex(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-laststatus-3-assistente-completo-readsavedstatus---classe-di-script"></a>
#### 3. Assistente completo ReadSavedStatus - Classe di script

**Parametri e flusso di esecuzione:**

- expectedId - serial, salvato in Principale. L'aiutante è completamente definito di seguito; -1 significa che la voce selezionata non esiste più e non è il risultato del comando stesso. Il controllo prima/dopo riduce il rischio di mescolare gli oggetti, ma non garantisce l'atomicità durante l'aggiornamento dello stesso serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatus();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-laststatusx"></a>
## UO.LastStatusX

[Українська](UO-Topic-character-Part-3#uo-laststatusx) · [Русский](RU-UO-Topic-character-Part-3#uo-laststatusx) · [English](EN-UO-Topic-character-Part-3#uo-laststatusx) · [Deutsch](DE-UO-Topic-character-Part-3#uo-laststatusx) · [Français](FR-UO-Topic-character-Part-3#uo-laststatusx) · [Italiano](IT-UO-Topic-character-Part-3#uo-laststatusx) · [Español](ES-UO-Topic-character-Part-3#uo-laststatusx) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-laststatusx) · [日本語](JA-UO-Topic-character-Part-3#uo-laststatusx) · [한국어](KO-UO-Topic-character-Part-3#uo-laststatusx)

<a name="uo-laststatusx-firme-c"></a>
### Firme C#

```csharp
int UO.LastStatusX();
```

Restituisce la coordinata X memorizzata dell'ultimo oggetto di stato accettato.

<a name="uo-laststatusx-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-laststatusx-valore-restituito"></a>
### Valore restituito

int è la coordinata X salvata, non un pixel della finestra di stato e non un bool. Prima del primo status o dopo aver ripulito il mondo - 0; è ammissibile anche la coordinata 0 stessa. Seleziona UO.LastStatus() per distinguere tra le voci mancanti.

<a name="uo-laststatusx-comportamento"></a>
### Comportamento

- Nessun parametro. La lettura non invia pacchetti, non apre una finestra o attende una risposta. UO.GetStatus(id), RequestStats e UpdateObject richiedono solo dati: l'invio non modifica LastStatus.
- Il pacchetto ricevuto 0x11 memorizza serial e X/Y conosciuti dal client insieme in World per tutti gli script. Un oggetto sconosciuto/distrutto e un pacchetto base incompleto non sostituiscono la voce. Pacchetti successivi di altri oggetti potrebbero sostituirlo.
- X/Y è un'istantanea dell'Entità al momento della ricezione, non la posizione attuale. Per mobile queste sono celle del mondo; per un oggetto all'interno di un contenitore, queste potrebbero essere le coordinate del contenuto. Il pacchetto di stato stesso non trasmette X/Y. Lo spostamento/rimozione di un oggetto dopo la ricezione non modifica l'immagine; World.Clear lo reimposta. Per le coordinate attuali di un elemento esistente, utilizzare GetX/GetY.
- Le singole chiamate non formano un'istantanea atomica; il server può aggiornare il record tra di loro. L'uguaglianza serial non dimostra una nuova risposta specifica alla tua domanda. laststatus senza parentesi è un valore integrato attivo se lo script non lo ha sovrascritto con una variabile; UO.LastStatus() è una funzione registrata.

<a name="uo-laststatusx-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-laststatusx-1-leggi-lultimo-valore---script-diretto"></a>
#### 1. Leggi l'ultimo valore - script diretto

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta. Per serial, HEX conserva la comoda notazione esadecimale; per la coordinata Convert.ToString stampa il numero. La chiamata non seleziona un oggetto.

```csharp
var value = UO.LastStatusX();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="uo-laststatusx-2-interroga-lo-stato-e-leggi-i-dati-noti---funzione-script"></a>
#### 2. Interroga lo stato e leggi i dati noti - funzione script

**Parametri e flusso di esecuzione:**

- soggetto — serial self. 500 è una pausa in millisecondi, scelta solo ad esempio. Non garantisce una risposta: viene mostrato il record corrente, che potrebbe rimanere vecchio o appartenere ad un altro oggetto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusX();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-laststatusx-3-assistente-completo-readsavedstatus---classe-di-script"></a>
#### 3. Assistente completo ReadSavedStatus - Classe di script

**Parametri e flusso di esecuzione:**

- expectedId - serial, salvato in Principale. L'aiutante è completamente definito di seguito; -1 significa che la voce selezionata non esiste più e non è il risultato del comando stesso. Il controllo prima/dopo riduce il rischio di mescolare gli oggetti, ma non garantisce l'atomicità durante l'aggiornamento dello stesso serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusX();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-laststatusy"></a>
## UO.LastStatusY

[Українська](UO-Topic-character-Part-3#uo-laststatusy) · [Русский](RU-UO-Topic-character-Part-3#uo-laststatusy) · [English](EN-UO-Topic-character-Part-3#uo-laststatusy) · [Deutsch](DE-UO-Topic-character-Part-3#uo-laststatusy) · [Français](FR-UO-Topic-character-Part-3#uo-laststatusy) · [Italiano](IT-UO-Topic-character-Part-3#uo-laststatusy) · [Español](ES-UO-Topic-character-Part-3#uo-laststatusy) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-laststatusy) · [日本語](JA-UO-Topic-character-Part-3#uo-laststatusy) · [한국어](KO-UO-Topic-character-Part-3#uo-laststatusy)

<a name="uo-laststatusy-firme-c"></a>
### Firme C#

```csharp
int UO.LastStatusY();
```

Restituisce la coordinata Y memorizzata dell'ultimo oggetto di stato accettato.

<a name="uo-laststatusy-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-laststatusy-valore-restituito"></a>
### Valore restituito

int è la coordinata Y salvata, non un pixel della finestra di stato e non un bool. Prima del primo status o dopo aver ripulito il mondo - 0; è ammissibile anche la coordinata 0 stessa. Seleziona UO.LastStatus() per distinguere tra le voci mancanti.

<a name="uo-laststatusy-comportamento"></a>
### Comportamento

- Nessun parametro. La lettura non invia pacchetti, non apre una finestra o attende una risposta. UO.GetStatus(id), RequestStats e UpdateObject richiedono solo dati: l'invio non modifica LastStatus.
- Il pacchetto ricevuto 0x11 memorizza serial e X/Y conosciuti dal client insieme in World per tutti gli script. Un oggetto sconosciuto/distrutto e un pacchetto base incompleto non sostituiscono la voce. Pacchetti successivi di altri oggetti potrebbero sostituirlo.
- X/Y è un'istantanea dell'Entità al momento della ricezione, non la posizione attuale. Per mobile queste sono celle del mondo; per un oggetto all'interno di un contenitore, queste potrebbero essere le coordinate del contenuto. Il pacchetto di stato stesso non trasmette X/Y. Lo spostamento/rimozione di un oggetto dopo la ricezione non modifica l'immagine; World.Clear lo reimposta. Per le coordinate attuali di un elemento esistente, utilizzare GetX/GetY.
- Le singole chiamate non formano un'istantanea atomica; il server può aggiornare il record tra di loro. L'uguaglianza serial non dimostra una nuova risposta specifica alla tua domanda. laststatus senza parentesi è un valore integrato attivo se lo script non lo ha sovrascritto con una variabile; UO.LastStatus() è una funzione registrata.

<a name="uo-laststatusy-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-laststatusy-1-leggi-lultimo-valore---script-diretto"></a>
#### 1. Leggi l'ultimo valore - script diretto

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta. Per serial, HEX conserva la comoda notazione esadecimale; per la coordinata Convert.ToString stampa il numero. La chiamata non seleziona un oggetto.

```csharp
var value = UO.LastStatusY();
UO.Print("Saved value: " + Convert.ToString(value));
```

<a name="uo-laststatusy-2-interroga-lo-stato-e-leggi-i-dati-noti---funzione-script"></a>
#### 2. Interroga lo stato e leggi i dati noti - funzione script

**Parametri e flusso di esecuzione:**

- soggetto — serial self. 500 è una pausa in millisecondi, scelta solo ad esempio. Non garantisce una risposta: viene mostrato il record corrente, che potrebbe rimanere vecchio o appartenere ad un altro oggetto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var subject = UO.Self();
    if (Truth(subject != 0))
    {
        UO.GetStatus(subject);
        await Delay(500);
        var value = UO.LastStatusY();
        UO.Print("Known value: " + Convert.ToString(value));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-laststatusy-3-assistente-completo-readsavedstatus---classe-di-script"></a>
#### 3. Assistente completo ReadSavedStatus - Classe di script

**Parametri e flusso di esecuzione:**

- expectedId - serial, salvato in Principale. L'aiutante è completamente definito di seguito; -1 significa che la voce selezionata non esiste più e non è il risultato del comando stesso. Il controllo prima/dopo riduce il rischio di mescolare gli oggetti, ma non garantisce l'atomicità durante l'aggiornamento dello stesso serial.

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
        var expectedId = UO.LastStatus();
        if (Truth(expectedId != 0))
        {
            var value = ReadSavedStatus(expectedId);
            UO.Print("Checked value: " + Convert.ToString(value));
        }

        return null;
    }

    dynamic ReadSavedStatus(dynamic expectedId)
    {
        if (Truth(expectedId == 0) || Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        var value = UO.LastStatusY();
        if (Truth(UO.LastStatus() != expectedId))
        {
            return -1;
        }

        return value;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-life"></a>
## UO.Life

[Українська](UO-Topic-character-Part-3#uo-life) · [Русский](RU-UO-Topic-character-Part-3#uo-life) · [English](EN-UO-Topic-character-Part-3#uo-life) · [Deutsch](DE-UO-Topic-character-Part-3#uo-life) · [Français](FR-UO-Topic-character-Part-3#uo-life) · [Italiano](IT-UO-Topic-character-Part-3#uo-life) · [Español](ES-UO-Topic-character-Part-3#uo-life) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-life) · [日本語](JA-UO-Topic-character-Part-3#uo-life) · [한국어](KO-UO-Topic-character-Part-3#uo-life)

<a name="uo-life-firme-c"></a>
### Firme C#

```csharp
dynamic UO.Life();
```

Legge l'integrità attuale dal modello locale.

<a name="uo-life-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-life-valore-restituito"></a>
### Valore restituito

int è il valore del campo Hits, non la percentuale e non bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="uo-life-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="uo-life-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-life-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.Life();
UO.Print("Life: " + Convert.ToString(value));
```

<a name="uo-life-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Life();
    var maximum = UO.GetMaxHP();
    if (Truth(maximum > 0) && Truth(value * 100 / maximum < 50))
    {
        UO.Print("Health below half of the known maximum");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-life-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
#### 3. Funzione di supporto completa ReadValue - Classe di script

**Parametri e flusso di esecuzione:**

- Questo nome non ha la forma con ID. ReadValue senza parametri legge self; le due chiamate sono separate da UO.Wait(1000). Confrontando due istantanee potrebbero non essere rilevate modifiche intermedie.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Life();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-luck"></a>
## UO.Luck

[Українська](UO-Topic-character-Part-3#uo-luck) · [Русский](RU-UO-Topic-character-Part-3#uo-luck) · [English](EN-UO-Topic-character-Part-3#uo-luck) · [Deutsch](DE-UO-Topic-character-Part-3#uo-luck) · [Français](FR-UO-Topic-character-Part-3#uo-luck) · [Italiano](IT-UO-Topic-character-Part-3#uo-luck) · [Español](ES-UO-Topic-character-Part-3#uo-luck) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-luck) · [日本語](JA-UO-Topic-character-Part-3#uo-luck) · [한국어](KO-UO-Topic-character-Part-3#uo-luck)

<a name="uo-luck-firme-c"></a>
### Firme C#

```csharp
int UO.Luck();
```

Legge il contatore dello stato del tuo personaggio: punti fortuna.

<a name="uo-luck-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-luck-valore-restituito"></a>
### Valore restituito

int — punti fortuna, 0..65535 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

<a name="uo-luck-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.Luck se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- Luck legge i punti fortuna del server memorizzati come UInt16 dallo stato type >= 4. Questa non è una percentuale, un numero casuale o una garanzia della qualità del bottino. Durante la lettura, il cliente non calcola il tasso di rilascio e non aggiunge bonus all'equipaggiamento.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="uo-luck-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-luck-1-visualizza-contatore-salvato---script-diretto"></a>
#### 1. Visualizza contatore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza una chiamata senza argomento al proprio carattere; Convert.ToString formatta il numero del log senza cambiarne il significato.

```csharp
var value = UO.Luck();
UO.Print("Luck: " + Convert.ToString(value));
```

<a name="uo-luck-2-osserva-il-cambiamento---funzione-script"></a>
#### 2. Osserva il cambiamento - Funzione script

**Parametri e flusso di esecuzione:**

- UO.Wait(500) separa il prima e il dopo di 500 millisecondi. difference can be positive, zero or negative; Gli aggiornamenti temporanei e le modifiche ai personaggi potrebbero essere saltati. La pausa è un esempio.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Luck();
    await Delay(500);
    var after = UO.Luck();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-luck-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- LuckAtLeast(minimo) riceve un requisito numerico; 1000 è un esempio, non un limite o una percentuale. Rifiuta l'assenza di un Giocatore, legge fortuna una volta e restituisce bool: true o false per valore >= minimo. La fortuna in sé non è bool. I punti memorizzati nella cache vengono confrontati e non vengono previsti i bottini.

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
        if (Truth(Truth(LuckAtLeast(1000)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic LuckAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Luck();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-mana"></a>
## UO.Mana

[Українська](UO-Topic-character-Part-3#uo-mana) · [Русский](RU-UO-Topic-character-Part-3#uo-mana) · [English](EN-UO-Topic-character-Part-3#uo-mana) · [Deutsch](DE-UO-Topic-character-Part-3#uo-mana) · [Français](FR-UO-Topic-character-Part-3#uo-mana) · [Italiano](IT-UO-Topic-character-Part-3#uo-mana) · [Español](ES-UO-Topic-character-Part-3#uo-mana) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-mana) · [日本語](JA-UO-Topic-character-Part-3#uo-mana) · [한국어](KO-UO-Topic-character-Part-3#uo-mana)

<a name="uo-mana-firme-c"></a>
### Firme C#

```csharp
dynamic UO.Mana();
```

Legge il mana attuale dal modello locale.

<a name="uo-mana-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-mana-valore-restituito"></a>
### Valore restituito

int è il valore del campo Mana, non una percentuale o bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="uo-mana-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="uo-mana-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-mana-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.Mana();
UO.Print("Mana: " + Convert.ToString(value));
```

<a name="uo-mana-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Mana();
    if (Truth(value >= 10))
    {
        UO.Print("At least ten mana points are known");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mana-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
#### 3. Funzione di supporto completa ReadValue - Classe di script

**Parametri e flusso di esecuzione:**

- Questo nome non ha la forma con ID. ReadValue senza parametri legge self; le due chiamate sono separate da UO.Wait(1000). Confrontando due istantanee potrebbero non essere rilevate modifiche intermedie.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.Mana();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxhp"></a>
## UO.MaxHP

[Українська](UO-Topic-character-Part-3#uo-maxhp) · [Русский](RU-UO-Topic-character-Part-3#uo-maxhp) · [English](EN-UO-Topic-character-Part-3#uo-maxhp) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxhp) · [Français](FR-UO-Topic-character-Part-3#uo-maxhp) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxhp) · [Español](ES-UO-Topic-character-Part-3#uo-maxhp) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxhp) · [日本語](JA-UO-Topic-character-Part-3#uo-maxhp) · [한국어](KO-UO-Topic-character-Part-3#uo-maxhp)

<a name="uo-maxhp-firme-c"></a>
### Firme C#

```csharp
int UO.MaxHP();
```

Legge l'integrità massima dal modello locale.

<a name="uo-maxhp-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-maxhp-valore-restituito"></a>
### Valore restituito

int è il valore del campo HitsMax, non una percentuale o bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="uo-maxhp-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="uo-maxhp-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-maxhp-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.MaxHP();
UO.Print("MaxHP: " + Convert.ToString(value));
```

<a name="uo-maxhp-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxHP();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxhp-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
#### 3. Funzione di supporto completa ReadValue - Classe di script

**Parametri e flusso di esecuzione:**

- Questo nome non ha la forma con ID. ReadValue senza parametri legge self; le due chiamate sono separate da UO.Wait(1000). Confrontando due istantanee potrebbero non essere rilevate modifiche intermedie.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.MaxHP();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxlife"></a>
## UO.MaxLife

[Українська](UO-Topic-character-Part-3#uo-maxlife) · [Русский](RU-UO-Topic-character-Part-3#uo-maxlife) · [English](EN-UO-Topic-character-Part-3#uo-maxlife) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxlife) · [Français](FR-UO-Topic-character-Part-3#uo-maxlife) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxlife) · [Español](ES-UO-Topic-character-Part-3#uo-maxlife) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxlife) · [日本語](JA-UO-Topic-character-Part-3#uo-maxlife) · [한국어](KO-UO-Topic-character-Part-3#uo-maxlife)

<a name="uo-maxlife-firme-c"></a>
### Firme C#

```csharp
dynamic UO.MaxLife();
```

Legge l'integrità massima dal modello locale.

<a name="uo-maxlife-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-maxlife-valore-restituito"></a>
### Valore restituito

int è il valore del campo HitsMax, non una percentuale o bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="uo-maxlife-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="uo-maxlife-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-maxlife-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.MaxLife();
UO.Print("MaxLife: " + Convert.ToString(value));
```

<a name="uo-maxlife-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxLife();
    if (Truth(value > 0))
    {
        UO.Print("Known HP percent: " + Convert.ToString(UO.GetHP() * 100 / value));
    }
    else
    {
        UO.Print("HP maximum unavailable");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxlife-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
#### 3. Funzione di supporto completa ReadValue - Classe di script

**Parametri e flusso di esecuzione:**

- Questo nome non ha la forma con ID. ReadValue senza parametri legge self; le due chiamate sono separate da UO.Wait(1000). Confrontando due istantanee potrebbero non essere rilevate modifiche intermedie.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.MaxLife();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxmana"></a>
## UO.MaxMana

[Українська](UO-Topic-character-Part-3#uo-maxmana) · [Русский](RU-UO-Topic-character-Part-3#uo-maxmana) · [English](EN-UO-Topic-character-Part-3#uo-maxmana) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxmana) · [Français](FR-UO-Topic-character-Part-3#uo-maxmana) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxmana) · [Español](ES-UO-Topic-character-Part-3#uo-maxmana) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxmana) · [日本語](JA-UO-Topic-character-Part-3#uo-maxmana) · [한국어](KO-UO-Topic-character-Part-3#uo-maxmana)

<a name="uo-maxmana-firme-c"></a>
### Firme C#

```csharp
dynamic UO.MaxMana();
```

Legge il mana massimo dal modello locale.

<a name="uo-maxmana-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-maxmana-valore-restituito"></a>
### Valore restituito

int è il valore del campo ManaMax, non una percentuale o bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="uo-maxmana-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="uo-maxmana-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-maxmana-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.MaxMana();
UO.Print("MaxMana: " + Convert.ToString(value));
```

<a name="uo-maxmana-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxMana();
    if (Truth(value > 0))
    {
        UO.Print("Mana percent: " + Convert.ToString(UO.Mana() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxmana-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
#### 3. Funzione di supporto completa ReadValue - Classe di script

**Parametri e flusso di esecuzione:**

- Questo nome non ha la forma con ID. ReadValue senza parametri legge self; le due chiamate sono separate da UO.Wait(1000). Confrontando due istantanee potrebbero non essere rilevate modifiche intermedie.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.MaxMana();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxstam"></a>
## UO.MaxStam

[Українська](UO-Topic-character-Part-3#uo-maxstam) · [Русский](RU-UO-Topic-character-Part-3#uo-maxstam) · [English](EN-UO-Topic-character-Part-3#uo-maxstam) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxstam) · [Français](FR-UO-Topic-character-Part-3#uo-maxstam) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxstam) · [Español](ES-UO-Topic-character-Part-3#uo-maxstam) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxstam) · [日本語](JA-UO-Topic-character-Part-3#uo-maxstam) · [한국어](KO-UO-Topic-character-Part-3#uo-maxstam)

<a name="uo-maxstam-firme-c"></a>
### Firme C#

```csharp
dynamic UO.MaxStam();
```

Legge la resistenza massima dal modello locale.

<a name="uo-maxstam-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-maxstam-valore-restituito"></a>
### Valore restituito

int è il valore del campo StaminaMax, non una percentuale o bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="uo-maxstam-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="uo-maxstam-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-maxstam-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.MaxStam();
UO.Print("MaxStam: " + Convert.ToString(value));
```

<a name="uo-maxstam-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxStam();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxstam-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
#### 3. Funzione di supporto completa ReadValue - Classe di script

**Parametri e flusso di esecuzione:**

- Questo nome non ha la forma con ID. ReadValue senza parametri legge self; le due chiamate sono separate da UO.Wait(1000). Confrontando due istantanee potrebbero non essere rilevate modifiche intermedie.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.MaxStam();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxstamina"></a>
## UO.MaxStamina

[Українська](UO-Topic-character-Part-3#uo-maxstamina) · [Русский](RU-UO-Topic-character-Part-3#uo-maxstamina) · [English](EN-UO-Topic-character-Part-3#uo-maxstamina) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxstamina) · [Français](FR-UO-Topic-character-Part-3#uo-maxstamina) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxstamina) · [Español](ES-UO-Topic-character-Part-3#uo-maxstamina) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxstamina) · [日本語](JA-UO-Topic-character-Part-3#uo-maxstamina) · [한국어](KO-UO-Topic-character-Part-3#uo-maxstamina)

<a name="uo-maxstamina-firme-c"></a>
### Firme C#

```csharp
int UO.MaxStamina();
```

Legge la resistenza massima dal modello locale.

<a name="uo-maxstamina-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-maxstamina-valore-restituito"></a>
### Valore restituito

int è il valore del campo StaminaMax, non una percentuale o bool. 0 può essere un valore reale o un'indicazione di dati mancanti. Il massimo zero non può essere utilizzato come divisore. Per mobile di qualcun altro i significati potrebbero essere sconosciuti. HP/HitsMax può contenere la scala relativa del server anziché i punti esatti. HP=0 non prova la morte; c'è Dead/IsDead per questo.

<a name="uo-maxstamina-comportamento"></a>
### Comportamento

- Il comando non apre lo stato e non richiede un aggiornamento del server. Il client legge solo i dati già caricati. Non cambia caratteristiche e non invia pacchetti.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Durante la lettura di un oggetto, World.Get rifiuta l'o mancante o IsDestroyed e risulta in 0. HP/HitsMax vengono letti dall'Entità, inclusi gli elementi con questi campi; Mana/Stamina - solo per dispositivi mobili. Senza discutere, leggi self. La variante con lo stesso nome senza parametri non ha necessariamente una variante con ID: vedi firme.
- La lettura senza argomenti restituisce anche 0 per un giocatore scomparso o distrutto. Questo vale anche per Mana/Stamina diretti e i loro massimi, non solo per le forme World.Get. Un personaggio morto presente può conservare valori.

<a name="uo-maxstamina-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-maxstamina-1-stampa-il-valore-del-tuo-personaggio---sceneggiatura-diretta"></a>
#### 1. Stampa il valore del tuo personaggio - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti legge self. value memorizza un numero, Convert.ToString lo converte solo per il messaggio.

```csharp
var value = UO.MaxStamina();
UO.Print("MaxStamina: " + Convert.ToString(value));
```

<a name="uo-maxstamina-2-applica-valore-nel-controllo-o-nel-calcolo---funzione-script"></a>
#### 2. Applica valore nel controllo o nel calcolo - funzione script

**Parametri e flusso di esecuzione:**

- Viene visualizzata la soglia o il calcolo applicato per questo campo. I numeri nella condizione sono impostazioni di esempio, non limiti del server. Prima di dividere per il massimo se ne controlla la positività.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.MaxStamina();
    if (Truth(value > 0))
    {
        UO.Print("Stamina percent: " + Convert.ToString(UO.Stamina() * 100 / value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-maxstamina-3-funzione-di-supporto-completa-readvalue---classe-di-script"></a>
#### 3. Funzione di supporto completa ReadValue - Classe di script

**Parametri e flusso di esecuzione:**

- Questo nome non ha la forma con ID. ReadValue senza parametri legge self; le due chiamate sono separate da UO.Wait(1000). Confrontando due istantanee potrebbero non essere rilevate modifiche intermedie.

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
        var before = ReadValue();
        await Delay(1000);
        var after = ReadValue();
        UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        return null;
    }

    dynamic ReadValue()
    {
        return UO.MaxStamina();
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```

---

<a name="uo-maxweight"></a>
## UO.MaxWeight

[Українська](UO-Topic-character-Part-3#uo-maxweight) · [Русский](RU-UO-Topic-character-Part-3#uo-maxweight) · [English](EN-UO-Topic-character-Part-3#uo-maxweight) · [Deutsch](DE-UO-Topic-character-Part-3#uo-maxweight) · [Français](FR-UO-Topic-character-Part-3#uo-maxweight) · [Italiano](IT-UO-Topic-character-Part-3#uo-maxweight) · [Español](ES-UO-Topic-character-Part-3#uo-maxweight) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-maxweight) · [日本語](JA-UO-Topic-character-Part-3#uo-maxweight) · [한국어](KO-UO-Topic-character-Part-3#uo-maxweight)

<a name="uo-maxweight-firme-c"></a>
### Firme C#

```csharp
int UO.MaxWeight();
```

Legge il contatore dello stato del tuo personaggio: peso massimo in pietre.

<a name="uo-maxweight-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-maxweight-valore-restituito"></a>
### Valore restituito

int — peso massimo in pietre, 0..65535 nel modello client. 0 può essere un valore reale, nessun dato o un giocatore scomparso/distrutto. Questa è una quantità, non bool, ID o type: 1 significa un'unità, non successo. Il comando non esegue iterazioni sugli oggetti e non restituisce un array.

<a name="uo-maxweight-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.WeightMax se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- MaxWeight legge la cache WeightMax. Lo stato nativo type >= 5 imposta il limite del server su UInt16, anche se è uguale a 0. Il vecchio stato esteso lo calcola una volta alla ricezione: protocollo UO >= 5.0.0a - 7 * floor(Convert.ToString / 2) + 40; quello più vecchio è Convert.ToString * 4 + 25. Il risultato viene salvato come UInt16; i valori estremi vengono avvolti modulo 65536. Converti.ToString=101 dà rispettivamente 390 o 429. Quando si modifica Convert.ToString separatamente, il getter stesso non ricalcola il limite.
- CharacterStatus controlla il corpo richiesto prima dell'aggiornamento. Weight è disponibile nel suo stato esteso, slot - da type 3, Luck - da type 4, server WeightMax - da type 5. Un pacchetto compatto/vecchio senza un contatore opzionale lascia la cache precedente. Il nuovo Player inizia da zero; la chiamata non dimostra il ricevimento di un nuovo status.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.

<a name="uo-maxweight-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-maxweight-1-visualizza-contatore-salvato---script-diretto"></a>
#### 1. Visualizza contatore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza una chiamata senza argomento al proprio carattere; Convert.ToString formatta il numero del log senza cambiarne il significato.

```csharp
var value = UO.MaxWeight();
UO.Print("WeightMax: " + Convert.ToString(value));
```

<a name="uo-maxweight-2-osserva-il-cambiamento---funzione-script"></a>
#### 2. Osserva il cambiamento - Funzione script

**Parametri e flusso di esecuzione:**

- UO.Wait(500) separa il prima e il dopo di 500 millisecondi. difference can be positive, zero or negative; Gli aggiornamenti temporanei e le modifiche ai personaggi potrebbero essere saltati. La pausa è un esempio.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.MaxWeight();
    await Delay(500);
    var after = UO.MaxWeight();
    var difference = after - before;
    UO.Print("Counter change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-maxweight-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- CanCarry(extra) ottiene un peso extra in pietre; 10 è un esempio, non il numero di stack. Rifiuta extra negativo, nessun giocatore o massimo <= 0, legge il peso e il limite attuali, quindi restituisce bool: true o false con extra <= massimo - corrente. La sottrazione evita l'eccesso di corrente + extra. In caso di sovraccarico, il risultato è false anche per extra=0. Questa è una valutazione locale, non una risoluzione del server; le letture non sono atomiche e il peso zero potrebbe essere sconosciuto.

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
        if (Truth(Truth(CanCarry(10)) == true))
        {
            UO.Print("Local check passed");
        }
        else
        {
            UO.Print("Local check failed or data unavailable");
        }

        return null;
    }

    dynamic CanCarry(dynamic extra)
    {
        if (Truth(extra < 0) || Truth(UO.Self() == 0))
        {
            return false;
        }

        var current = UO.Weight();
        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0))
        {
            return false;
        }

        return extra <= maximum - current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-mount"></a>
## UO.Mount

[Українська](UO-Topic-character-Part-3#uo-mount) · [Русский](RU-UO-Topic-character-Part-3#uo-mount) · [English](EN-UO-Topic-character-Part-3#uo-mount) · [Deutsch](DE-UO-Topic-character-Part-3#uo-mount) · [Français](FR-UO-Topic-character-Part-3#uo-mount) · [Italiano](IT-UO-Topic-character-Part-3#uo-mount) · [Español](ES-UO-Topic-character-Part-3#uo-mount) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-mount) · [日本語](JA-UO-Topic-character-Part-3#uo-mount) · [한국어](KO-UO-Topic-character-Part-3#uo-mount)

<a name="uo-mount-firme-c"></a>
### Firme C#

```csharp
void UO.Mount();
void UO.Mount(object? arg0);
```

Richieste di montare la montatura/oggetto selezionato.

<a name="uo-mount-parametri"></a>
### Parametri

- `mount` - Obiettivi serial opzionali. Senza argomento, viene preso LastTarget. Questo è ID, non graphic/type. Un live mobile deve essere caricato e non più lontano di una cella; l'oggetto deve essere nell'inventario del personaggio (ad esempio, una cavalcatura eterea). Un oggetto arbitrario nell'inventario non diventa montabile: lo decide il server.

<a name="uo-mount-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Chiama come una linea separata, non confrontare il risultato con 1/true. Controlla il livello 25 dopo che il server ha risposto.

<a name="uo-mount-comportamento"></a>
### Comportamento

- Il comando invia una richiesta per utilizzare l'oggetto protocollo UO (0x06), senza emulazione del mouse. Ignora il comune gestore double-click dell'interfaccia: in modalità guerra, la richiesta non viene sostituita da un attacco.
- Lo stato della montatura viene letto dal layer 25. Cambia dopo i dati del server; il rientro dal comando non conferma il completamento dell'atterraggio/discesa.
- Le richieste ripetute di montaggio/smontaggio vengono temporaneamente unite: nessuna nuova richiesta viene inviata finché non sono trascorsi un cambio di livello, un cambio di carattere o 5 secondi. Ciò protegge dalla duplicazione tra gli script.
- Se il personaggio è assente, fuori gioco o per un personaggio morto, la richiesta non viene inviata. Le regole finali per proprietà, disponibilità e posti a sedere sono determinate dal server.
- Se il personaggio è già montato, il bersaglio è 0/self, distrutto, morto o non disponibile nelle condizioni specificate, la richiesta non viene inviata. L'oggetto a terra viene respinto.

<a name="uo-mount-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-mount-1-atterraggio-su-lasttarget-senza-parametri---script-diretto"></a>
#### 1. Atterraggio su lasttarget senza parametri - script diretto

**Parametri e flusso di esecuzione:**

- Nessun argomento: viene utilizzato LastTarget. Print non conferma il consenso del server.

```csharp
if (Truth(UO.GetSerial("lasttarget") == "0x00000000"))
{
    UO.Print("Mount target not selected");
    return null;
}
UO.Mount();
UO.Print("Mount request processed locally");

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mount-2-passa-id-esplicito-e-controlla-la-funzione-layer---script"></a>
#### 2. Passa ID esplicito e controlla la funzione layer - script

**Parametri e flusso di esecuzione:**

- mount=target, il numero 25 si riferisce al livello di carattere personalizzato. Se già in sella non è necessaria una nuova richiesta.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(target == "0x00000000"))
    {
        return null;
    }

    if (Truth(UO.ObjAtLayer(25) == 0))
    {
        UO.Mount(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-mount-3-funzione-completa-con-attesa-limitata---classe-di-script"></a>
#### 3. Funzione completa con attesa limitata - Classe di script

**Parametri e flusso di esecuzione:**

- bersaglio - bersagli ID. Una richiesta, poi fino a 20 attende 50 ms. true/false restituisce il nostro helper, UO.Mount stesso restituisce Unit.
- false significa che il livello non è apparso durante questo periodo; è ancora possibile una risposta tardiva del server.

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
        var mounted = await TryMount("lasttarget");
        UO.Print("Mounted within one second: " + Convert.ToString(mounted));
        return null;
    }

    async Task<dynamic> TryMount(dynamic target)
    {
        if (Truth(UO.ObjAtLayer(25) != 0))
        {
            return true;
        }

        if (Truth(target == "0x00000000"))
        {
            return false;
        }

        UO.Mount(target);
        var attempts = 0;
        while (Truth(attempts < 20))
        {
            if (Truth(UO.ObjAtLayer(25) != 0))
            {
                return true;
            }

            await Delay(50);
            attempts = attempts + 1;
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-objatlayer"></a>
## UO.ObjAtLayer

[Українська](UO-Topic-character-Part-3#uo-objatlayer) · [Русский](RU-UO-Topic-character-Part-3#uo-objatlayer) · [English](EN-UO-Topic-character-Part-3#uo-objatlayer) · [Deutsch](DE-UO-Topic-character-Part-3#uo-objatlayer) · [Français](FR-UO-Topic-character-Part-3#uo-objatlayer) · [Italiano](IT-UO-Topic-character-Part-3#uo-objatlayer) · [Español](ES-UO-Topic-character-Part-3#uo-objatlayer) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-objatlayer) · [日本語](JA-UO-Topic-character-Part-3#uo-objatlayer) · [한국어](KO-UO-Topic-character-Part-3#uo-objatlayer)

<a name="uo-objatlayer-firme-c"></a>
### Firme C#

```csharp
dynamic UO.ObjAtLayer(object? arg0);
```

Trova un oggetto nel livello specificato dell'equipaggiamento del tuo personaggio.

<a name="uo-objatlayer-parametri"></a>
### Parametri

- `layer` — Un argomento obbligatorio: numero di livello 1..29 o un nome di stringa dall'elenco seguente. Il numero 0 e il nome Invalid danno 0. Le maiuscole e gli spazi finali del nome vengono ignorati. Un nome di stringa sconosciuto causa un errore di script; la stringa numerica "1" non sostituisce il numero 1.
- `LayerType` — Un argomento obbligatorio: numero di livello 1..29 o un nome di stringa dall'elenco seguente. Il numero 0 e il nome Invalid danno 0. Le maiuscole e gli spazi finali del nome vengono ignorati. Un nome di stringa sconosciuto causa un errore di script; la stringa numerica "1" non sostituisce il numero 1.

<a name="uo-objatlayer-valore-restituito"></a>
### Valore restituito

Il formato numerico restituisce int - serial per l'elemento o 0 per un livello vuoto/non valido. La forma stringa restituisce string nella forma "0x40001001" se l'elemento viene trovato, altrimenti int 0. Questo è il ID dell'articolo, non il numero del livello, graphic/type o la quantità. Metadati object? il formato stringa riflette due possibili tipi di risultato.

<a name="uo-objatlayer-comportamento"></a>
### Comportamento

- Viene letto il modello client locale; Non ci sono richieste al server, nessuna attesa o spostamento.
- Il risultato si riferisce al momento della lettura. Dopo UO.Wait o altra azione, l'oggetto e i suoi flag potrebbero cambiare.
- I dati dell'apparecchiatura self vengono controllati. Il team non apre la borsa, non indossa l'oggetto né invia una richiesta di ispezione.
- I numeri esterni a 1..29 danno 0 senza conversione modulo 256; ad esempio, 257 non può selezionare la mano destra.
- Tutti i livelli numerici e i nomi di stringa supportati:
- 1 OneHanded/Rhand/RightHand; 2 TwoHanded/Lhand/LeftHand; 3 Shoes; 4 Pants; 5 Shirt; 6 Helmet/Hat; 7 Gloves; 8 Ring; 9 Talisman; 10 Necklace/Neck.
- 11 Hair; 12 Waist; 13 Torso; 14 Bracelet/Brace; 15 Face; 16 Beard; 17 Tunic; 18 Earrings/Ear; 19 Arms; 20 Cloak.
- 21 Backpack/Bpack/BackpackLayer; 22 Robe; 23 Skirt; 24 Legs; 25 Mount; 26 ShopBuyRestock/Rstk; 27 ShopBuy/NRstk; 28 ShopSell/Sell; 29 Bank.

<a name="uo-objatlayer-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-objatlayer-1-elemento-a-destra-per-nome-del-livello-script-diretto"></a>
#### 1. Elemento a destra per nome del livello: script diretto

**Parametri e flusso di esecuzione:**

- La mano destra seleziona il livello 1. In caso di successo, la mano è una stringa esadecimale; se assente, il numero 0.
- Convert.ToString consente di visualizzare entrambi i tipi possibili. Il risultato non può essere preso come graphic dell'arma.

```csharp
object? hand = UO.ObjAtLayer("Rhand");
if (hand is string serial)
{
    UO.Print("Right hand serial: " + serial);
}
else
{
    UO.Print("Right hand is empty or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-objatlayer-2-livello-numerico-e-proprietà-delloggetto---funzione-dello-script"></a>
#### 2. Livello numerico e proprietà dell'oggetto - funzione dello script

**Parametri e flusso di esecuzione:**

- Il numero 2 seleziona TwoHanded. Questo modulo restituisce sempre int.
- Exists verifica che l'oggetto sia disponibile per la lettura delle sue proprietà. GetGraphic restituisce un type separato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.ObjAtLayer(2);
    if (Truth(UO.Exists(item)))
    {
        UO.Print("Two-handed layer serial: " + Convert.ToString(item));
        UO.Print("Graphic: " + UO.GetGraphic(item));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-objatlayer-3-prendi-lo-zaino-e-verifica-la-presenza-di-livelli-non-validi---classe-di-script"></a>
#### 3. Prendi lo zaino e verifica la presenza di livelli non validi - classe di script

**Parametri e flusso di esecuzione:**

- 21—strato Backpack; risultato 0 è possibile prima di caricare l'attrezzatura.
- 257 è fuori dall'elenco e dà sempre 0. Questa non è una designazione alternativa per lo strato 1.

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
        var bag = UO.ObjAtLayer(21);
        var invalid = UO.ObjAtLayer(257);
        UO.Print("Backpack serial: " + Convert.ToString(bag));
        UO.Print("Invalid layer: " + Convert.ToString(invalid));
        return null;
    }
}
```

---

<a name="uo-objatlayerex"></a>
## UO.ObjAtLayerEx

[Українська](UO-Topic-character-Part-3#uo-objatlayerex) · [Русский](RU-UO-Topic-character-Part-3#uo-objatlayerex) · [English](EN-UO-Topic-character-Part-3#uo-objatlayerex) · [Deutsch](DE-UO-Topic-character-Part-3#uo-objatlayerex) · [Français](FR-UO-Topic-character-Part-3#uo-objatlayerex) · [Italiano](IT-UO-Topic-character-Part-3#uo-objatlayerex) · [Español](ES-UO-Topic-character-Part-3#uo-objatlayerex) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-objatlayerex) · [日本語](JA-UO-Topic-character-Part-3#uo-objatlayerex) · [한국어](KO-UO-Topic-character-Part-3#uo-objatlayerex)

<a name="uo-objatlayerex-firme-c"></a>
### Firme C#

```csharp
int UO.ObjAtLayerEx(object? arg0, object? arg1);
```

Legge un elemento/contenitore nel livello specificato per il carattere caricato specificato.

<a name="uo-objatlayerex-parametri"></a>
### Parametri

- `LayerType` — Numero numerico del livello 1..29. Accetta un numero intero o una stringa numerica, come 26 o "0x1A". I nomi delle stringhe Rhand/ShopBuyRestock e le costanti del layer nudo non vengono convertiti in numeri qui. Usa un numero.
- `PlayerID`: carattere seriale/mobile, un numero, una stringa esadecimale o un nome di oggetto risolvibile, come "self"/"lasttarget". Il grafico/type dell'articolo o ID del contenitore stesso non sono adatti.

<a name="uo-objatlayerex-valore-restituito"></a>
### Valore restituito

int: serial dell'oggetto/contenitore sul livello o 0 se il livello è vuoto/sconosciuto, il numero non è valido o non è caricato alcun cellulare. Questo non è bool o un numero di livello.

<a name="uo-objatlayerex-comportamento"></a>
### Comportamento

- La lettura è locale, senza target, acquisto, apertura di contenitore e richiesta di rete.
- L'intervallo 1..29 è controllato. La conversione di un parametro stringa inappropriato può causare un errore; Non è necessario passare un nome di livello arbitrario al posto di un numero.
- È disponibile un UO.ObjAtLayer separato per un carattere personalizzato con un nome di livello stringa. Non confondere il livello con world Z, l'indice statico o la coordinata gump.

<a name="uo-objatlayerex-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-objatlayerex-1-ricevi-un-contenitore-del-negozio-ed-elenca-i-prodotti---script-diretto"></a>
#### 1. Ricevi un contenitore del negozio ed elenca i prodotti - script diretto

**Parametri e flusso di esecuzione:**

- LayerType=26; ID giocatore=venditore; negozio — contenitore serial. Per GetContent viene passato il negozio, non il numero del livello.
- L'array è indicizzato da 0 alla lunghezza meno 1. Ogni elemento è serial. Un array vuoto significa che non ci sono elementi immediati caricati; l'acquisto non è stato portato a termine.

```csharp
var vendor = UO.GetSerial("lasttarget");
if (Truth(vendor == "0x00000000"))
{
    UO.Print("Vendor not selected");
    return null;
}
var shop = UO.ObjAtLayerEx(26, vendor);
if (Truth(shop == 0))
{
    UO.Print("ShopBuyRestock container is not loaded");
    return null;
}
UO.Print("Shop container ID: " + Convert.ToString(shop));
var items = UO.GetContent(shop);
var i = 0;
while (Truth(i < ArrayLength(items)))
{
    var item = items[i];
    UO.Print(UO.GetName(item) + " | ID: " + Convert.ToString(item));
    UO.Print("Graphic: " + Convert.ToString(UO.GetType(item)));
    i = i + 1;
}
UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-objatlayerex-2-seleziona-la-merce-del-graphic-desiderato-e-conta-le-unità---funzione-script"></a>
#### 2. Seleziona la merce del graphic desiderato e conta le unità - funzione script

**Parametri e flusso di esecuzione:**

- wantedType è graphic e l'elemento è ID di un singolo articolo. stack conta record/stack; unità aggiunge il numero in essi contenuto.
- Si tratta della lettura della quantità già ricevuta, non del saldo garantito da un futuro acquisto. Non c'è nessun prezzo specificato qui.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var vendor = UO.GetSerial("lasttarget");
    if (Truth(vendor == "0x00000000"))
    {
        UO.Print("Vendor not selected");
        return null;
    }

    var shop = UO.ObjAtLayerEx(26, vendor);
    if (Truth(shop == 0))
    {
        UO.Print("Shop layer is not loaded");
        return null;
    }

    var wantedType = 0x1766;
    var stacks = 0;
    var units = 0;
    var items = UO.GetContent(shop);
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        var item = items[i];
        if (Truth(UO.GetType(item) == wantedType))
        {
            stacks = stacks + 1;
            units = units + UO.GetQuantity(item);
        }

        i = i + 1;
    }

    UO.Print("Stacks: " + Convert.ToString(stacks) + " | Units: " + Convert.ToString(units));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-objatlayerex-3-confronta-tre-livelli-del-negozio-attraverso-la-procedura-completa-classe-di-script"></a>
#### 3. Confronta tre livelli del negozio attraverso la procedura completa: classe di script

**Parametri e flusso di esecuzione:**

- ShowVendorLayer è dichiarato nella sua interezza. fornitore - ID NPC, layerNumber - 26/27/28, didascalia - solo firma.
- I contenitori potrebbero essere sconosciuti al client. 0 viene controllato prima di GetContent: un GetContent(0) esplicito significherebbe chiedere oggetti a terra, cosa che qui non è richiesta.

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
        var vendor = UO.GetSerial("lasttarget");
        if (Truth(vendor == "0x00000000"))
        {
            UO.Print("Vendor not selected");
            return null;
        }

        ShowVendorLayer(vendor, 26, "ShopBuyRestock / Rstk");
        ShowVendorLayer(vendor, 27, "ShopBuy / NRstk");
        ShowVendorLayer(vendor, 28, "ShopSell / Sell");
        return null;
    }

    void ShowVendorLayer(dynamic vendor, dynamic layerNumber, dynamic caption)
    {
        var container = UO.ObjAtLayerEx(layerNumber, vendor);
        if (Truth(container == 0))
        {
            UO.Print(caption + ": not loaded");
            return;
        }

        var items = UO.GetContent(container);
        UO.Print(caption + " | Container ID: " + Convert.ToString(container));
        UO.Print("Loaded entries: " + Convert.ToString(ArrayLength(items)));
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-paralyzed"></a>
## UO.Paralyzed

[Українська](UO-Topic-character-Part-3#uo-paralyzed) · [Русский](RU-UO-Topic-character-Part-3#uo-paralyzed) · [English](EN-UO-Topic-character-Part-3#uo-paralyzed) · [Deutsch](DE-UO-Topic-character-Part-3#uo-paralyzed) · [Français](FR-UO-Topic-character-Part-3#uo-paralyzed) · [Italiano](IT-UO-Topic-character-Part-3#uo-paralyzed) · [Español](ES-UO-Topic-character-Part-3#uo-paralyzed) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-paralyzed) · [日本語](JA-UO-Topic-character-Part-3#uo-paralyzed) · [한국어](KO-UO-Topic-character-Part-3#uo-paralyzed)

<a name="uo-paralyzed-firme-c"></a>
### Firme C#

```csharp
int UO.Paralyzed();
int UO.Paralyzed(object? arg0);
```

Controlla il flag di paralisi del personaggio noto al client.

<a name="uo-paralyzed-parametri"></a>
### Parametri

- `value` - Opzionale serial/ID mobile: numero, stringa esadecimale, self, lasttarget o altro nome di oggetto standard o nome AddObject. Questo non è graphic/type. Senza argomento, viene utilizzato self. Il nome sconosciuto viene risolto in 0; l'obiettivo non si apre.

<a name="uo-paralyzed-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - caricato mobile ha flag IsParalyzed; 0 (condizione non soddisfatta) - nessun flag, mobile sconosciuto, eliminato o l'oggetto è un elemento. Questo non è un momento di paralisi e non garantisce la capacità di muoversi con un risultato di 0.

<a name="uo-paralyzed-comportamento"></a>
### Comportamento

- Usa Paralyzed per controllare la bandiera della paralisi. Le opzioni Is/Get, GetParalisa, Frozen e GetLocked leggono lo stesso flag.
- Il comando legge solo i dati locali. Non applica né rimuove la paralisi, non ne attende la fine e non invia una richiesta di aggiornamento al server.
- Il risultato di questo comando è di tipo int: usa if (valore != 0) o if (valore == 0). Non sono consentiti confronti diretti con true/false e if (valore) in C#. Il valore conserva il significato del flag, non la quantità o ID.

<a name="uo-paralyzed-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-paralyzed-1-mettiti-alla-prova-tramite-true---script-diretto"></a>
#### 1. Mettiti alla prova tramite true - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote selezionano self. lo stato memorizza un'istantanea della bandiera; true è la costante numerica 1.
- Un risultato di false non esclude un muro, mancanza di resistenza o altro motivo per fermarsi.

```csharp
var state = UO.Paralyzed();
if (Truth(Truth(state) == true))
{
    UO.Print("Paralysis flag is set");
}
else
{
    UO.Print("Paralysis flag is absent or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-paralyzed-2-controlla-la-funzione-script-mobile-selezionata"></a>
#### 2. Controlla la funzione script mobile selezionata

**Parametri e flusso di esecuzione:**

- target memorizza la stringa esadecimale serial dell'ultimo target. IsNpc controlla che sia il mobile caricato, giocatori compresi.
- Il comando con l'argomento legge target. Non sceglie un nuovo personaggio né cambia lasttarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.IsNPC(target)))
    {
        var state = UO.Paralyzed(target);
        UO.Print("Selected mobile paralysis 1/0: " + Convert.ToString(state));
    }
    else
    {
        UO.Print("No loaded mobile selected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-paralyzed-3-attesa-limitata-per-la-rimozione-della-paralisi---classe-scenario"></a>
#### 3. Attesa limitata per la rimozione della paralisi - classe scenario

**Parametri e flusso di esecuzione:**

- Non più di 10 pause per 100 ms. Ogni chiamata senza argomento rilegge self.
- Dopo il ciclo, la presenza di self viene controllata separatamente. Questa è un'osservazione per circa un secondo più l'esecuzione dei comandi e non una rimozione garantita della paralisi.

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
        var attempts = 0;
        while (Truth(Truth(UO.Paralyzed()) == true) && Truth(attempts < 10))
        {
            await Delay(100);
            attempts = attempts + 1;
        }

        if (Truth(UO.IsNPC("self")))
        {
            if (Truth(Truth(UO.Paralyzed()) == false))
            {
                UO.Print("Paralysis flag is clear");
            }
            else
            {
                UO.Print("Still paralyzed");
            }
        }
        else
        {
            UO.Print("Self is unavailable");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-physicalresist"></a>
## UO.PhysicalResist

[Українська](UO-Topic-character-Part-3#uo-physicalresist) · [Русский](RU-UO-Topic-character-Part-3#uo-physicalresist) · [English](EN-UO-Topic-character-Part-3#uo-physicalresist) · [Deutsch](DE-UO-Topic-character-Part-3#uo-physicalresist) · [Français](FR-UO-Topic-character-Part-3#uo-physicalresist) · [Italiano](IT-UO-Topic-character-Part-3#uo-physicalresist) · [Español](ES-UO-Topic-character-Part-3#uo-physicalresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-physicalresist) · [日本語](JA-UO-Topic-character-Part-3#uo-physicalresist) · [한국어](KO-UO-Topic-character-Part-3#uo-physicalresist)

<a name="uo-physicalresist-firme-c"></a>
### Firme C#

```csharp
int UO.PhysicalResist();
```

Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.

<a name="uo-physicalresist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-physicalresist-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="uo-physicalresist-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.PhysicalResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PhysicalResistance - campo armatura/stato del server: il server classico può trasmettere il valore dell'armatura e le regole con resistenze possono trasmettere resistenza fisica. API non converte dall'uno all'altro e non calcola la percentuale di riduzione del danno. Armor e gli alias fisici leggono lo stesso campo.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.

<a name="uo-physicalresist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-physicalresist-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.PhysicalResist();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-physicalresist-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PhysicalResist();
    await Delay(500);
    var after = UO.PhysicalResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-physicalresist-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.PhysicalResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-poison"></a>
## UO.Poison

[Українська](UO-Topic-character-Part-3#uo-poison) · [Русский](RU-UO-Topic-character-Part-3#uo-poison) · [English](EN-UO-Topic-character-Part-3#uo-poison) · [Deutsch](DE-UO-Topic-character-Part-3#uo-poison) · [Français](FR-UO-Topic-character-Part-3#uo-poison) · [Italiano](IT-UO-Topic-character-Part-3#uo-poison) · [Español](ES-UO-Topic-character-Part-3#uo-poison) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-poison) · [日本語](JA-UO-Topic-character-Part-3#uo-poison) · [한국어](KO-UO-Topic-character-Part-3#uo-poison)

<a name="uo-poison-firme-c"></a>
### Firme C#

```csharp
void UO.Poison();
void UO.Poison(object? arg0);
```

Utilizza l'abilità Avvelenamento, se necessario, su un determinato bersaglio.

<a name="uo-poison-parametri"></a>
### Parametri

- `target` - Opzionale serial/alias target. Nessun argomento - solo UseSkill("Avvelenamento"). Con argomento - UseSkillAtTarget("Avvelenamento", bersaglio).

<a name="uo-poison-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-poison-comportamento"></a>
### Comportamento

- Il comando legacy registrato non è un getter per la resistenza all'avvelenamento o lo stato dell'avvelenamento. Il ramo evoca l'abilità e la scarta 1/0.
- In un modulo con un bersaglio, UseSkillAtTarget controlla un serial positivo, prepara il bersaglio prima di richiedere l'abilità; se l'abilità non viene accettata, annulla il bersaglio. L'avvelenamento del bersaglio da parte del server non è garantito.

<a name="uo-poison-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-poison-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Utilizza l'abilità Avvelenamento, se necessario, su un determinato bersaglio.

```csharp
UO.Poison();
```

<a name="uo-poison-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Il comando legacy registrato non è un getter per la resistenza all'avvelenamento o lo stato dell'avvelenamento. Il ramo evoca l'abilità e la scarta 1/0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.Poison("lasttarget");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-poison-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- In un modulo con un bersaglio, UseSkillAtTarget controlla un serial positivo, prepara il bersaglio prima di richiedere l'abilità; se l'abilità non viene accettata, annulla il bersaglio. L'avvelenamento del bersaglio da parte del server non è garantito.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.Poison(id);
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-poisonresist"></a>
## UO.PoisonResist

[Українська](UO-Topic-character-Part-3#uo-poisonresist) · [Русский](RU-UO-Topic-character-Part-3#uo-poisonresist) · [English](EN-UO-Topic-character-Part-3#uo-poisonresist) · [Deutsch](DE-UO-Topic-character-Part-3#uo-poisonresist) · [Français](FR-UO-Topic-character-Part-3#uo-poisonresist) · [Italiano](IT-UO-Topic-character-Part-3#uo-poisonresist) · [Español](ES-UO-Topic-character-Part-3#uo-poisonresist) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-poisonresist) · [日本語](JA-UO-Topic-character-Part-3#uo-poisonresist) · [한국어](KO-UO-Topic-character-Part-3#uo-poisonresist)

<a name="uo-poisonresist-firme-c"></a>
### Firme C#

```csharp
int UO.PoisonResist();
```

Legge il campo di resistenza del personaggio attuale: veleno.

<a name="uo-poisonresist-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-poisonresist-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="uo-poisonresist-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.PoisonResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.

<a name="uo-poisonresist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-poisonresist-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.PoisonResist();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="uo-poisonresist-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.PoisonResist();
    await Delay(500);
    var after = UO.PoisonResist();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-poisonresist-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.PoisonResist();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-poisoned"></a>
## UO.Poisoned

[Українська](UO-Topic-character-Part-3#uo-poisoned) · [Русский](RU-UO-Topic-character-Part-3#uo-poisoned) · [English](EN-UO-Topic-character-Part-3#uo-poisoned) · [Deutsch](DE-UO-Topic-character-Part-3#uo-poisoned) · [Français](FR-UO-Topic-character-Part-3#uo-poisoned) · [Italiano](IT-UO-Topic-character-Part-3#uo-poisoned) · [Español](ES-UO-Topic-character-Part-3#uo-poisoned) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-poisoned) · [日本語](JA-UO-Topic-character-Part-3#uo-poisoned) · [한국어](KO-UO-Topic-character-Part-3#uo-poisoned)

<a name="uo-poisoned-firme-c"></a>
### Firme C#

```csharp
int UO.Poisoned();
int UO.Poisoned(object? arg0);
```

Controlla l'avvelenamento del personaggio.

<a name="uo-poisoned-parametri"></a>
### Parametri

- `id` — Oggetto opzionale nei moduli visualizzati: serial per numero/stringa esadecimale, self, lasttarget o nome registrato AddObject. Questo non è type. Senza discutere, leggi self. Il testo sconosciuto in alcuni moduli causa un errore di conversione; controlla il nome prima di chiamare.

<a name="uo-poisoned-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito. 1 - mobile ha IsPoisoned, 0 non ha flag o mobile manca. Il grado di veleno e il tempo rimanente non vengono restituiti.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="uo-poisoned-comportamento"></a>
### Comportamento

- Legge il modello locale: non apre il target, non richiede lo stato, non cambia il flag e non invia il pacchetto. Un oggetto distrutto è considerato mancante anche prima che la voce venga cancellata dal dizionario.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.
- Per Poisoned/Flying viene presa in considerazione la versione del protocollo: fino a 7.0.0.0 il bit 0x04 significa veleno; iniziando con 7.0.0.0 significa fuga e il veleno viene immagazzinato separatamente. Il volo non viene calcolato da Z.

<a name="uo-poisoned-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-poisoned-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote leggono self. attivo salva il risultato una volta; true e false definiscono due rami. Print visualizza solo un messaggio di esempio.

```csharp
var active = UO.Poisoned();
if (Truth(Truth(active) == true))
{
    UO.Print("State is active");
}
else
{
    UO.Print("State is inactive or unavailable");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-poisoned-2-oggetto-selezionato-e-funzione-completa-readstate---funzione-script"></a>
#### 2. Oggetto selezionato e funzione completa ReadState - funzione script

**Parametri e flusso di esecuzione:**

- lasttarget – oggetto precedentemente selezionato. Exists ne verifica la presenza. obj è l'unico parametro ReadState; la funzione restituisce il risultato del comando senza modifiche. La sua definizione è inclusa nel codice copiato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        var observed = ReadState("lasttarget");
        UO.Print("State 1/0: " + Convert.ToString(observed));
    }

    return null;
}

dynamic ReadState(dynamic obj)
{
    return UO.Poisoned(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-poisoned-3-notare-un-cambiamento-in-mezzo-secondo-classe-di-script"></a>
#### 3. Notare un cambiamento in mezzo secondo: classe di script

**Parametri e flusso di esecuzione:**

- Due chiamate senza argomenti leggono self, UO.Wait(500) imposta 500 millisecondi. Vengono confrontate due immagini; le transizioni intermedie possono essere saltate. Non esiste un'attesa infinita.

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
        var before = UO.Poisoned();
        await Delay(500);
        var after = UO.Poisoned();
        if (Truth(before != after))
        {
            UO.Print("State changed: " + Convert.ToString(before) + " -> " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-race"></a>
## UO.Race

[Українська](UO-Topic-character-Part-3#uo-race) · [Русский](RU-UO-Topic-character-Part-3#uo-race) · [English](EN-UO-Topic-character-Part-3#uo-race) · [Deutsch](DE-UO-Topic-character-Part-3#uo-race) · [Français](FR-UO-Topic-character-Part-3#uo-race) · [Italiano](IT-UO-Topic-character-Part-3#uo-race) · [Español](ES-UO-Topic-character-Part-3#uo-race) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-race) · [日本語](JA-UO-Topic-character-Part-3#uo-race) · [한국어](KO-UO-Topic-character-Part-3#uo-race)

<a name="uo-race-firme-c"></a>
### Firme C#

```csharp
dynamic UO.Race();
```

Legge la razza del personaggio dal modello client.

<a name="uo-race-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-race-valore-restituito"></a>
### Valore restituito

int — 1=umano, 2=elfo, 3=gargoyle secondo il modello del client. 0 significa nessun carattere caricato. Non è body/graphic e non serial.

<a name="uo-race-comportamento"></a>
### Comportamento

- I dati locali già ricevuti vengono letti. La richiesta non apre lo stato e non forza il server a inviare un aggiornamento. Dopo la morte, la transizione della mappa o l'eliminazione di un oggetto, i valori possono cambiare tra due chiamate.
- Queste sono funzioni di lettura: assegnando il risultato a una variabile si salva lo snapshot. Non cambia le caratteristiche del personaggio. I nomi non fanno distinzione tra maiuscole e minuscole; utilizzare esattamente la forma mostrata con il numero di argomenti richiesto.

<a name="uo-race-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-race-1-visualizza-il-valore-attuale-del-tuo-personaggio---script-diretto"></a>
#### 1. Visualizza il valore attuale del tuo personaggio - script diretto

**Parametri e flusso di esecuzione:**

- La chiamata senza argomenti si riferisce a self. La razza del personaggio viene memorizzata come valore.
- Convert.ToString converte il numero da emettere e non cambia il significato del risultato.

```csharp
var value = UO.Race();
UO.Print("Race: " + Convert.ToString(value));
```

<a name="uo-race-2-utilizza-valore-nella-convalida-dellapplicazione---funzione-script"></a>
#### 2. Utilizza valore nella convalida dell'applicazione - Funzione script

**Parametri e flusso di esecuzione:**

- Il valore viene letto una volta senza argomenti. La razza del personaggio viene utilizzata nel calcolo o nella condizione mostrata.
- Le soglie numeriche sono esempi di condizioni di script e non di nuovi limiti client. Il campo memorizza le unità server e le restrizioni sopra descritte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.Race();
    if (Truth(value == 3))
    {
        UO.Print("Player race is gargoyle");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-race-3-guarda-il-cambiamento-in-un-secondo-lezione-di-script"></a>
#### 3. Guarda il cambiamento in un secondo: lezione di script

**Parametri e flusso di esecuzione:**

- Entrambe le chiamate senza argomento leggono il loro valore corrente. UO.Wait(1000) dà una pausa in millisecondi tra gli scatti.
- Cambiamento rispetto: razza del personaggio. Un esempio non cambia nulla al mondo e non aspetta all'infinito. Gli eventi entro questo secondo potrebbero essere persi.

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
        var before = UO.Race();
        await Delay(1000);
        var after = UO.Race();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-removeearrings"></a>
## UO.RemoveEarrings

[Українська](UO-Topic-character-Part-3#uo-removeearrings) · [Русский](RU-UO-Topic-character-Part-3#uo-removeearrings) · [English](EN-UO-Topic-character-Part-3#uo-removeearrings) · [Deutsch](DE-UO-Topic-character-Part-3#uo-removeearrings) · [Français](FR-UO-Topic-character-Part-3#uo-removeearrings) · [Italiano](IT-UO-Topic-character-Part-3#uo-removeearrings) · [Español](ES-UO-Topic-character-Part-3#uo-removeearrings) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-removeearrings) · [日本語](JA-UO-Topic-character-Part-3#uo-removeearrings) · [한국어](KO-UO-Topic-character-Part-3#uo-removeearrings)

<a name="uo-removeearrings-firme-c"></a>
### Firme C#

```csharp
void UO.RemoveEarrings();
```

Richiede la rimozione di un elemento dal livello Ear.

<a name="uo-removeearrings-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-removeearrings-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-removeearrings-comportamento"></a>
### Comportamento

- ExecuteLegacyManualAlias chiama Unequip("Ear"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.
- Il risultato dell'Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.

<a name="uo-removeearrings-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-removeearrings-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede la rimozione di un elemento dal livello Ear.

```csharp
UO.RemoveEarrings();
```

<a name="uo-removeearrings-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteLegacyManualAlias chiama Unequip("Ear"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Ear"));
    UO.RemoveEarrings();
    return null;
}
```

<a name="uo-removeearrings-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il risultato dell'Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.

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
        UO.RemoveEarrings();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ear"));
        return null;
    }
}
```

---

<a name="uo-removehat"></a>
## UO.RemoveHat

[Українська](UO-Topic-character-Part-3#uo-removehat) · [Русский](RU-UO-Topic-character-Part-3#uo-removehat) · [English](EN-UO-Topic-character-Part-3#uo-removehat) · [Deutsch](DE-UO-Topic-character-Part-3#uo-removehat) · [Français](FR-UO-Topic-character-Part-3#uo-removehat) · [Italiano](IT-UO-Topic-character-Part-3#uo-removehat) · [Español](ES-UO-Topic-character-Part-3#uo-removehat) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-removehat) · [日本語](JA-UO-Topic-character-Part-3#uo-removehat) · [한국어](KO-UO-Topic-character-Part-3#uo-removehat)

<a name="uo-removehat-firme-c"></a>
### Firme C#

```csharp
void UO.RemoveHat();
```

Richiede la rimozione di un elemento dal livello Hat.

<a name="uo-removehat-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-removehat-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-removehat-comportamento"></a>
### Comportamento

- ExecuteLegacyManualAlias chiama Unequip("Hat"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.
- Il risultato dell'Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.

<a name="uo-removehat-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-removehat-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede la rimozione di un elemento dal livello Hat.

```csharp
UO.RemoveHat();
```

<a name="uo-removehat-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteLegacyManualAlias chiama Unequip("Hat"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Hat"));
    UO.RemoveHat();
    return null;
}
```

<a name="uo-removehat-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il risultato dell'Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.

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
        UO.RemoveHat();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Hat"));
        return null;
    }
}
```

---

<a name="uo-removeneckless"></a>
## UO.RemoveNeckless

[Українська](UO-Topic-character-Part-3#uo-removeneckless) · [Русский](RU-UO-Topic-character-Part-3#uo-removeneckless) · [English](EN-UO-Topic-character-Part-3#uo-removeneckless) · [Deutsch](DE-UO-Topic-character-Part-3#uo-removeneckless) · [Français](FR-UO-Topic-character-Part-3#uo-removeneckless) · [Italiano](IT-UO-Topic-character-Part-3#uo-removeneckless) · [Español](ES-UO-Topic-character-Part-3#uo-removeneckless) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-removeneckless) · [日本語](JA-UO-Topic-character-Part-3#uo-removeneckless) · [한국어](KO-UO-Topic-character-Part-3#uo-removeneckless)

<a name="uo-removeneckless-firme-c"></a>
### Firme C#

```csharp
void UO.RemoveNeckless();
```

Richiede la rimozione di un elemento dal livello Collo.

<a name="uo-removeneckless-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-removeneckless-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-removeneckless-comportamento"></a>
### Comportamento

- ExecuteLegacyManualAlias chiama Unequip("Neck"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.
- Il risultato dell'Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.

<a name="uo-removeneckless-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-removeneckless-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede la rimozione di un elemento dal livello Collo.

```csharp
UO.RemoveNeckless();
```

<a name="uo-removeneckless-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteLegacyManualAlias chiama Unequip("Neck"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Neck"));
    UO.RemoveNeckless();
    return null;
}
```

<a name="uo-removeneckless-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il risultato dell'Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.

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
        UO.RemoveNeckless();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Neck"));
        return null;
    }
}
```

---

<a name="uo-removering"></a>
## UO.RemoveRing

[Українська](UO-Topic-character-Part-3#uo-removering) · [Русский](RU-UO-Topic-character-Part-3#uo-removering) · [English](EN-UO-Topic-character-Part-3#uo-removering) · [Deutsch](DE-UO-Topic-character-Part-3#uo-removering) · [Français](FR-UO-Topic-character-Part-3#uo-removering) · [Italiano](IT-UO-Topic-character-Part-3#uo-removering) · [Español](ES-UO-Topic-character-Part-3#uo-removering) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-removering) · [日本語](JA-UO-Topic-character-Part-3#uo-removering) · [한국어](KO-UO-Topic-character-Part-3#uo-removering)

<a name="uo-removering-firme-c"></a>
### Firme C#

```csharp
void UO.RemoveRing();
```

Richiede la rimozione di un elemento dal livello Anello.

<a name="uo-removering-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-removering-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-removering-comportamento"></a>
### Comportamento

- ExecuteLegacyManualAlias chiama Unequip("Ring"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.
- Il risultato dell'Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.

<a name="uo-removering-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-removering-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede la rimozione di un elemento dal livello Anello.

```csharp
UO.RemoveRing();
```

<a name="uo-removering-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteLegacyManualAlias chiama Unequip("Ring"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ObjAtLayer("Ring"));
    UO.RemoveRing();
    return null;
}
```

<a name="uo-removering-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il risultato dell'Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.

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
        UO.RemoveRing();
        UO.Wait(500);
        UO.Print(UO.ObjAtLayer("Ring"));
        return null;
    }
}
```

---

<a name="uo-requeststats"></a>
## UO.RequestStats

[Українська](UO-Topic-character-Part-3#uo-requeststats) · [Русский](RU-UO-Topic-character-Part-3#uo-requeststats) · [English](EN-UO-Topic-character-Part-3#uo-requeststats) · [Deutsch](DE-UO-Topic-character-Part-3#uo-requeststats) · [Français](FR-UO-Topic-character-Part-3#uo-requeststats) · [Italiano](IT-UO-Topic-character-Part-3#uo-requeststats) · [Español](ES-UO-Topic-character-Part-3#uo-requeststats) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-requeststats) · [日本語](JA-UO-Topic-character-Part-3#uo-requeststats) · [한국어](KO-UO-Topic-character-Part-3#uo-requeststats)

<a name="uo-requeststats-firme-c"></a>
### Firme C#

```csharp
void UO.RequestStats(object? arg0);
```

Richiede lo stato del personaggio tramite serial.

<a name="uo-requeststats-parametri"></a>
### Parametri

- `id` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `ObjID` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `serialOrName` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.

<a name="uo-requeststats-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-requeststats-comportamento"></a>
### Comportamento

- RequestStats chiama RequestMobileStatus(_world, serial, true). La chiamata non restituisce un array di caratteristiche e non attende una risposta; GetHP/GetStr è seguito dalla lettura del modello locale.
- Bridge invia la richiesta sullo streaming del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

<a name="uo-requeststats-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-requeststats-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede lo stato del personaggio tramite serial.

```csharp
var id = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(id)))
{
    UO.RequestStats(id);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requeststats-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- RequestStats chiama RequestMobileStatus(_world, serial, true). La chiamata non restituisce un array di caratteristiche e non attende una risposta; GetHP/GetStr è seguito dalla lettura del modello locale.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetSerial("self");
    if (Truth(UO.Exists(id)))
    {
        UO.RequestStats(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-requeststats-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Bridge invia la richiesta sullo streaming del gioco. Si applicano le regole del server; Non è prevista l'attesa di conferma.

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
        ApplyToLoaded(UO.GetSerial("lasttarget"));
        return null;
    }

    void ApplyToLoaded(dynamic id)
    {
        if (Truth(UO.Exists(id)))
        {
            UO.RequestStats(id);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistcold"></a>
## UO.ResistCold

[Українська](UO-Topic-character-Part-3#uo-resistcold) · [Русский](RU-UO-Topic-character-Part-3#uo-resistcold) · [English](EN-UO-Topic-character-Part-3#uo-resistcold) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistcold) · [Français](FR-UO-Topic-character-Part-3#uo-resistcold) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistcold) · [Español](ES-UO-Topic-character-Part-3#uo-resistcold) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistcold) · [日本語](JA-UO-Topic-character-Part-3#uo-resistcold) · [한국어](KO-UO-Topic-character-Part-3#uo-resistcold)

<a name="uo-resistcold-firme-c"></a>
### Firme C#

```csharp
int UO.ResistCold();
```

Legge il campo di resistenza del personaggio attuale: freddo.

<a name="uo-resistcold-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-resistcold-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="uo-resistcold-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.ColdResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.

<a name="uo-resistcold-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-resistcold-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.ResistCold();
UO.Print("ColdResistance: " + Convert.ToString(value));
```

<a name="uo-resistcold-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistCold();
    await Delay(500);
    var after = UO.ResistCold();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistcold-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ResistCold();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistenergy"></a>
## UO.ResistEnergy

[Українська](UO-Topic-character-Part-3#uo-resistenergy) · [Русский](RU-UO-Topic-character-Part-3#uo-resistenergy) · [English](EN-UO-Topic-character-Part-3#uo-resistenergy) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistenergy) · [Français](FR-UO-Topic-character-Part-3#uo-resistenergy) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistenergy) · [Español](ES-UO-Topic-character-Part-3#uo-resistenergy) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistenergy) · [日本語](JA-UO-Topic-character-Part-3#uo-resistenergy) · [한국어](KO-UO-Topic-character-Part-3#uo-resistenergy)

<a name="uo-resistenergy-firme-c"></a>
### Firme C#

```csharp
int UO.ResistEnergy();
```

Legge il campo di resistenza del personaggio attuale: energia.

<a name="uo-resistenergy-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-resistenergy-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="uo-resistenergy-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.EnergyResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.

<a name="uo-resistenergy-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-resistenergy-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.ResistEnergy();
UO.Print("EnergyResistance: " + Convert.ToString(value));
```

<a name="uo-resistenergy-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistEnergy();
    await Delay(500);
    var after = UO.ResistEnergy();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistenergy-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ResistEnergy();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistfire"></a>
## UO.ResistFire

[Українська](UO-Topic-character-Part-3#uo-resistfire) · [Русский](RU-UO-Topic-character-Part-3#uo-resistfire) · [English](EN-UO-Topic-character-Part-3#uo-resistfire) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistfire) · [Français](FR-UO-Topic-character-Part-3#uo-resistfire) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistfire) · [Español](ES-UO-Topic-character-Part-3#uo-resistfire) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistfire) · [日本語](JA-UO-Topic-character-Part-3#uo-resistfire) · [한국어](KO-UO-Topic-character-Part-3#uo-resistfire)

<a name="uo-resistfire-firme-c"></a>
### Firme C#

```csharp
int UO.ResistFire();
```

Legge il campo di resistenza del personaggio attuale: fuoco.

<a name="uo-resistfire-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-resistfire-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="uo-resistfire-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.FireResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.

<a name="uo-resistfire-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-resistfire-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.ResistFire();
UO.Print("FireResistance: " + Convert.ToString(value));
```

<a name="uo-resistfire-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistFire();
    await Delay(500);
    var after = UO.ResistFire();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistfire-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ResistFire();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistphysical"></a>
## UO.ResistPhysical

[Українська](UO-Topic-character-Part-3#uo-resistphysical) · [Русский](RU-UO-Topic-character-Part-3#uo-resistphysical) · [English](EN-UO-Topic-character-Part-3#uo-resistphysical) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistphysical) · [Français](FR-UO-Topic-character-Part-3#uo-resistphysical) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistphysical) · [Español](ES-UO-Topic-character-Part-3#uo-resistphysical) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistphysical) · [日本語](JA-UO-Topic-character-Part-3#uo-resistphysical) · [한국어](KO-UO-Topic-character-Part-3#uo-resistphysical)

<a name="uo-resistphysical-firme-c"></a>
### Firme C#

```csharp
int UO.ResistPhysical();
```

Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.

<a name="uo-resistphysical-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-resistphysical-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="uo-resistphysical-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.PhysicalResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PhysicalResistance - campo armatura/stato del server: il server classico può trasmettere il valore dell'armatura e le regole con resistenze possono trasmettere resistenza fisica. API non converte dall'uno all'altro e non calcola la percentuale di riduzione del danno. Armor e gli alias fisici leggono lo stesso campo.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.

<a name="uo-resistphysical-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-resistphysical-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.ResistPhysical();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="uo-resistphysical-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistPhysical();
    await Delay(500);
    var after = UO.ResistPhysical();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistphysical-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ResistPhysical();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-resistpoison"></a>
## UO.ResistPoison

[Українська](UO-Topic-character-Part-3#uo-resistpoison) · [Русский](RU-UO-Topic-character-Part-3#uo-resistpoison) · [English](EN-UO-Topic-character-Part-3#uo-resistpoison) · [Deutsch](DE-UO-Topic-character-Part-3#uo-resistpoison) · [Français](FR-UO-Topic-character-Part-3#uo-resistpoison) · [Italiano](IT-UO-Topic-character-Part-3#uo-resistpoison) · [Español](ES-UO-Topic-character-Part-3#uo-resistpoison) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-resistpoison) · [日本語](JA-UO-Topic-character-Part-3#uo-resistpoison) · [한국어](KO-UO-Topic-character-Part-3#uo-resistpoison)

<a name="uo-resistpoison-firme-c"></a>
### Firme C#

```csharp
int UO.ResistPoison();
```

Legge il campo di resistenza del personaggio attuale: veleno.

<a name="uo-resistpoison-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-resistpoison-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="uo-resistpoison-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.PoisonResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- I campi elementari sono estesi CharacterStatus (0x11), type >= 4. Il comando stesso non controlla l'epoca del server. Lo stato compatto/vecchio senza questi campi lascia la cache precedente; Il nuovo Giocatore è inizialmente 0. La Resistenza al Veleno non è una bandiera Poisoned; Inoltre non è un'abilità di resistenza agli incantesimi.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- RegisterCharacterGetterAliases aggiunge funzioni senza argomenti mancanti e nomi in linea per il campo. I rami di compatibilità esistenti leggono lo stesso campo bridge. Il caso del nome non è importante; intrinseco senza parentesi viene riletto se non viene sovrascritto da una variabile.

<a name="uo-resistpoison-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-resistpoison-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.ResistPoison();
UO.Print("PoisonResistance: " + Convert.ToString(value));
```

<a name="uo-resistpoison-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.ResistPoison();
    await Delay(500);
    var after = UO.ResistPoison();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="uo-resistpoison-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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
        if (Truth(Truth(ResistanceAtLeast(50)) == true))
        {
            UO.Print("Local resistance requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic ResistanceAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.ResistPoison();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-self"></a>
## UO.Self

[Українська](UO-Topic-character-Part-3#uo-self) · [Русский](RU-UO-Topic-character-Part-3#uo-self) · [English](EN-UO-Topic-character-Part-3#uo-self) · [Deutsch](DE-UO-Topic-character-Part-3#uo-self) · [Français](FR-UO-Topic-character-Part-3#uo-self) · [Italiano](IT-UO-Topic-character-Part-3#uo-self) · [Español](ES-UO-Topic-character-Part-3#uo-self) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-self) · [日本語](JA-UO-Topic-character-Part-3#uo-self) · [한국어](KO-UO-Topic-character-Part-3#uo-self)

<a name="uo-self-firme-c"></a>
### Firme C#

```csharp
int UO.Self();
```

Restituisce ID del carattere corrente.

<a name="uo-self-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-self-valore-restituito"></a>
### Valore restituito

int - serial/ID, non graphic/type, livello, numero di elementi o bool. 0—non esiste alcun oggetto corrente. Tutti i bit 32 serial vengono salvati; controlla != 0, non == true o > 0. Il risultato salvato non viene aggiornato automaticamente. Legge World.Player.Serial; un giocatore scomparso o distrutto dà 0. La morte è diversa dall'allontanamento: il fantasma presente conserva il ID del personaggio.

<a name="uo-self-comportamento"></a>
### Comportamento

- Non ci sono parametri. Legge i dati locali tramite Invoke sullo streaming del gioco; l'annullamento dello script interrompe l'attesa per quel thread. Non invia il pacco, non apre il contenitore/destinazione e non trasferisce l'oggetto.
- Il self/backpack integrato senza parentesi viene letto di nuovo a meno che non venga sovrascritto da una variabile di script. I nomi delle stringhe vengono elaborati dal comando di ricezione. Nella destinazione del trasporto, "self" indica lo zaino e UO.Self() restituisce serial del personaggio. Per il contenitore ID, utilizzare UO.Backpack() esplicitamente.
- World.Clear rimuove il giocatore; le letture successive producono 0. Entrare nel mondo o cambiare la borsa equipaggiata può cambiare ID. Le letture individuali non sono atomiche. Un valore diverso da zero ID non dimostra la connessione, la risoluzione del server o il caricamento del contenuto.

<a name="uo-self-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-self-1-leggi-e-genera-id---script-diretto"></a>
#### 1. Leggi e genera ID - script diretto

**Parametri e flusso di esecuzione:**

- id memorizza il risultato di una chiamata; HEX formatta serial per il registro. L'esempio non seleziona né utilizza nulla.

```csharp
var id = UO.Self();
UO.Print("ID: " + Hex(id));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-self-2-rileva-modifica-id---funzione-script"></a>
#### 2. Rileva modifica ID - Funzione script

**Parametri e flusso di esecuzione:**

- prima/dopo vengono letti ad intervalli di 250 ms. UO.Wait aggiunto solo ad esempio. Uguaglianza significa finale identico ID; le modifiche intermedie potrebbero non essere perse.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Self();
    await Delay(250);
    var after = UO.Self();
    if (Truth(before != after))
    {
        UO.Print("ID changed: " + Hex(after));
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-self-3-funzione-completa-isownserial---classe-di-script"></a>
#### 3. Funzione completa IsOwnSerial - classe di script

**Parametri e flusso di esecuzione:**

- candidato - salvato ID LastTarget. IsOwnSerial(candidato) prende uno serial e restituisce bool: true per l'attuale proprio diverso da zero ID, altrimenti false. La definizione della funzione è riportata integralmente; l'obiettivo non cambia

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
        var candidate = UO.LastTarget();
        if (Truth(Truth(IsOwnSerial(candidate)) == true))
        {
            UO.Print("Own object selected");
        }
        else
        {
            UO.Print("Different object or no own object");
        }

        return null;
    }

    dynamic IsOwnSerial(dynamic candidate)
    {
        var current = UO.Self();
        return Truth(current != 0) && Truth(current == candidate);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setarextparams"></a>
## UO.SetARExtParams

[Українська](UO-Topic-character-Part-3#uo-setarextparams) · [Русский](RU-UO-Topic-character-Part-3#uo-setarextparams) · [English](EN-UO-Topic-character-Part-3#uo-setarextparams) · [Deutsch](DE-UO-Topic-character-Part-3#uo-setarextparams) · [Français](FR-UO-Topic-character-Part-3#uo-setarextparams) · [Italiano](IT-UO-Topic-character-Part-3#uo-setarextparams) · [Español](ES-UO-Topic-character-Part-3#uo-setarextparams) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-setarextparams) · [日本語](JA-UO-Topic-character-Part-3#uo-setarextparams) · [한국어](KO-UO-Topic-character-Part-3#uo-setarextparams)

<a name="uo-setarextparams-firme-c"></a>
### Firme C#

```csharp
void UO.SetARExtParams();
void UO.SetARExtParams(object? arg0);
void UO.SetARExtParams(object? arg0, object? arg1);
void UO.SetARExtParams(object? arg0, object? arg1, object? arg2);
```

Specifica un server dall'elenco di frammenti e un carattere per l'accesso successivo. Utile quando lo script deve essere ricollegato da un certo personaggio dello stesso account.

<a name="uo-setarextparams-parametri"></a>
### Parametri

- `ShardName` — Nome visualizzato opzionale del server dall'elenco degli accessi, non IP o porta. Un valore vuoto o mancante viene assunto dall'attuale ShardName. Lo spazio bianco attorno ai bordi viene rimosso.
- `CharName` - Nome facoltativo di un carattere di account esistente. Un valore vuoto o mancante prende il nome self se noto. Questo è il nome, non il numero dello slot o serial; un nome non vuoto ha la precedenza sullo slot del profilo.
- `UseAtEveryConnect` - Flag opzionale: false/0 per impostazione predefinita - selezione una tantum; true/1 o altro numero intero diverso da zero: salva la selezione per accessi futuri in questa sessione.

<a name="uo-setarextparams-valore-restituito"></a>
### Valore restituito

void - nessun valore. Questo sta impostando l'input successivo, non confermando la connessione o l'esistenza del personaggio.

<a name="uo-setarextparams-comportamento"></a>
### Comportamento

- Nel gestore, i nonce vengono salvati durante i tentativi di rete falliti e vengono consumati solo dopo essere entrati nel mondo. Alla connessione successiva si ritorna alle impostazioni del profilo. Una scelta persistente dura fino al termine di una nuova impostazione o del proprietario della sessione; Il file del profilo del manager non viene sovrascritto. La nuova impostazione durante il login si applica al login successivo e non viene persa una volta completato quello corrente.
- In un client grafico separato, il server viene salvato come LastServerName, il carattere viene salvato come LastCharacterManager. Dopo aver effettuato con successo il login, il carattere diventa anche l'ultimo utilizzato: la disponibilità non implica il ritorno automatico al carattere precedente. L'override permanente risiede nel processo corrente.
- Il comando stesso non abilita la riconnessione automatica e non interrompe la connessione. A tale scopo, SetARStatus, Connect e Disconnect vengono utilizzati separatamente. I nomi devono essere presenti nelle liste dei server; il confronto non distingue tra maiuscole e minuscole. Se l'immissione automatica dei caratteri è disabilitata nel manager, rimane la selezione manuale. Il nome self potrebbe non essere conosciuto offline: specificare i nomi in modo esplicito. Il comando non modifica account, password, IP, porta e crittografia; valori vuoti senza nome corrente disponibile non cancellano la selezione precedentemente impostata.

<a name="uo-setarextparams-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setarextparams-1-setarextparams---1---sceneggiatura-diretta"></a>
#### 1. SetARExtParams - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il primo esempio funziona solo online. Le due righe vuote prendono i nomi attuali; true li salva per accessi ripetuti, SetARStatus(true) abilita la policy di riconnessione automatica. Non è prevista una riconnessione immediata.

```csharp
if (!(Truth(UO.Connected())))
{
    return null;
}
UO.SetARExtParams("", "", true);
UO.SetARStatus(true);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setarextparams-2-setarextparams--2--funzione-di-script"></a>
#### 2. SetARExtParams — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- Il secondo esempio seleziona Carattere di esempio solo se questo nome è nel vero GetCharsListForShard. L'array è indicizzato con 0; ToLowerInvariant confronta i nomi senza distinzione tra maiuscole e minuscole. false significa un input riuscito, dopo la configurazione, la riconnessione automatica è abilitata e viene chiamato Disconnect. Sostituisci il nome con il tuo. Se non è presente alcun nome, la connessione viene preservata. La pausa automatica potrebbe ritardare il ritorno fino al ripristino della connessione.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (!(Truth(UO.Connected())))
    {
        return null;
    }

    var wanted = "Example Character";
    var names = UO.GetCharsListForShard();
    var i = 0;
    while (Truth(i < ArrayLength(names)))
    {
        if (Truth(Convert.ToString(names[i]) == Convert.ToString(wanted)))
        {
            UO.SetARExtParams("", names[i], false);
            UO.SetARStatus(true);
            UO.Disconnect();
            return null;
        }

        i += 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setarextparams-3-setarextparams---3---classe-dello-scenario"></a>
#### 3. SetARExtParams - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- Il terzo esempio viene avviato da uno script offline in esecuzione. Il frammento di esempio e il carattere di esempio sono specificati esplicitamente; sostituirli con nomi reali. true preserva la selezione, false in SetARStatus disabilita i tentativi automatici, Connect richiede un input. Hai bisogno dei dettagli del tuo account salvato. Connect non aspetta che il mondo sia pronto; Uno script messo in pausa automaticamente non raggiungerà queste righe senza riprendere.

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
        if (Truth(UO.Connected()))
        {
            return null;
        }

        UO.SetARExtParams("Example Shard", "Example Character", true);
        UO.SetARStatus(false);
        UO.Connect();
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setarstatus"></a>
## UO.SetARStatus

[Українська](UO-Topic-character-Part-3#uo-setarstatus) · [Русский](RU-UO-Topic-character-Part-3#uo-setarstatus) · [English](EN-UO-Topic-character-Part-3#uo-setarstatus) · [Deutsch](DE-UO-Topic-character-Part-3#uo-setarstatus) · [Français](FR-UO-Topic-character-Part-3#uo-setarstatus) · [Italiano](IT-UO-Topic-character-Part-3#uo-setarstatus) · [Español](ES-UO-Topic-character-Part-3#uo-setarstatus) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-setarstatus) · [日本語](JA-UO-Topic-character-Part-3#uo-setarstatus) · [한국어](KO-UO-Topic-character-Part-3#uo-setarstatus)

<a name="uo-setarstatus-firme-c"></a>
### Firme C#

```csharp
void UO.SetARStatus(object? arg0);
```

Abilita o disabilita la riconnessione automatica.

<a name="uo-setarstatus-parametri"></a>
### Parametri

- `Value` - 0 si spegne; qualsiasi numero intero diverso da zero include.

<a name="uo-setarstatus-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-setarstatus-comportamento"></a>
### Comportamento

- Bridge.SetAutoReconnect modifica l'impostazione della riconnessione automatica. Il valore viene interpretato come abilitato != 0; Non è previsto il login/logout immediato al server.
- Modifica l'impostazione del client. Il valore non è il risultato di un test di connessione e non conferma l'elaborazione da parte del server.

<a name="uo-setarstatus-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setarstatus-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Abilita o disabilita la riconnessione automatica.

```csharp
UO.SetARStatus(1);
```

<a name="uo-setarstatus-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge.SetAutoReconnect modifica l'impostazione della riconnessione automatica. Il valore viene interpretato come abilitato != 0; Non è previsto il login/logout immediato al server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetARStatus(0);
    return null;
}
```

<a name="uo-setarstatus-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Modifica l'impostazione del client. Il valore non è il risultato di un test di connessione e non conferma l'elaborazione da parte del server.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetARStatus(mode);
    }
}
```

---

<a name="uo-setarm"></a>
## UO.SetArm

[Українська](UO-Topic-character-Part-3#uo-setarm) · [Русский](RU-UO-Topic-character-Part-3#uo-setarm) · [English](EN-UO-Topic-character-Part-3#uo-setarm) · [Deutsch](DE-UO-Topic-character-Part-3#uo-setarm) · [Français](FR-UO-Topic-character-Part-3#uo-setarm) · [Italiano](IT-UO-Topic-character-Part-3#uo-setarm) · [Español](ES-UO-Topic-character-Part-3#uo-setarm) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-setarm) · [日本語](JA-UO-Topic-character-Part-3#uo-setarm) · [한국어](KO-UO-Topic-character-Part-3#uo-setarm)

<a name="uo-setarm-firme-c"></a>
### Firme C#

```csharp
void UO.SetArm(object? arg0);
```

Ricorda l'arma e lo scudo attuali in un set con nome.

<a name="uo-setarm-parametri"></a>
### Parametri

- `name` — Nome della stringa del set, ad esempio "viaggio" o "battaglia". I nomi non fanno distinzione tra maiuscole e minuscole. L'abbigliamento e i set di armi sono tenuti separatamente: in entrambi è consentito lo stesso nome. Questa non è una cosa ID o un nome file. Solo SetDress consente l'assenza di un nome: quindi viene registrato un set separato per DressSavedSet/EquipDressSet.

<a name="uo-setarm-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; non assegnare il risultato né confrontarlo con true. Il salvataggio e l'eliminazione modificano la voce, non l'attrezzatura.

<a name="uo-setarm-comportamento"></a>
### Comportamento

- Abbigliamento: strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armi: solo 1 e 2. Capelli, barba, zaino, animale e banca non sono inclusi in questi set.
- Le cose specifiche serial già caricate vengono registrate nei propri livelli. Salvando nuovamente lo stesso nome si sostituisce la voce. Anche gli strati vuoti hanno senso: una volta ripristinati, il corrispondente strato occupato verrà rilasciato nel proprio zaino. Pertanto, un set completamente vuoto salvato rimuove gli elementi dai suoi livelli.
- Il set viene archiviato nello stato di runtime. La chiamata stessa non crea un file e non garantisce che il set verrà trasferito su un altro profilo o su un nuovo runtime. Innanzitutto, salva il set desiderato nel suo stato utilizzato. Il caricamento/salvataggio dello stato generale del client è un meccanismo separato.
- [UO.SetDress](IT-UO-Topic-character-Part-3#uo-setdress) · [UO.Dress](IT-UO-Topic-character#uo-dress) · [UO.DressSavedSet](IT-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](IT-UO-Topic-character-Part-3#uo-setarm) · [UO.Arm](IT-UO-Topic-character#uo-arm) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed)
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

<a name="uo-setarm-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setarm-1-uso-diretto---script-diretto"></a>
#### 1. Uso diretto - script diretto

**Parametri e flusso di esecuzione:**

- La foto è stata scattata adesso, quando le cose necessarie sono già state indossate. La sfida non equipaggia oggetti dallo zaino.

```csharp
UO.SetArm("battle");
```

<a name="uo-setarm-2-nomi-e-modalità-query---funzione-script"></a>
#### 2. Nomi e modalità query - Funzione script

**Parametri e flusso di esecuzione:**

- Lo stesso nome viene utilizzato in diversi repository. SetDress() memorizza anche separatamente il set senza nome; non è una selezione di un nome precedentemente registrato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    return null;
}
```

<a name="uo-setarm-3-script-di-supporto-completo-classe-di-script"></a>
#### 3. Script di supporto completo: classe di script

**Parametri e flusso di esecuzione:**

- SaveIfReady controlla il livello di controllo: 3 - scarpe per vestiti, 1 - mano destra per armi. Se è vuoto, lo snapshot non verrà sovrascritto. Il 1/0 restituito appartiene all'helper, non a SetDress/SetArm.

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
        return SaveIfReady("battle");
        return null;
    }

    dynamic SaveIfReady(dynamic name)
    {
        if (Truth(UO.ObjAtLayerEx(1, UO.Self()) == 0))
        {
            return 0;
        }

        UO.SetArm(name);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setdress"></a>
## UO.SetDress

[Українська](UO-Topic-character-Part-3#uo-setdress) · [Русский](RU-UO-Topic-character-Part-3#uo-setdress) · [English](EN-UO-Topic-character-Part-3#uo-setdress) · [Deutsch](DE-UO-Topic-character-Part-3#uo-setdress) · [Français](FR-UO-Topic-character-Part-3#uo-setdress) · [Italiano](IT-UO-Topic-character-Part-3#uo-setdress) · [Español](ES-UO-Topic-character-Part-3#uo-setdress) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-setdress) · [日本語](JA-UO-Topic-character-Part-3#uo-setdress) · [한국어](KO-UO-Topic-character-Part-3#uo-setdress)

<a name="uo-setdress-firme-c"></a>
### Firme C#

```csharp
void UO.SetDress();
void UO.SetDress(object? arg0);
```

Ricorda gli indumenti e le armature attualmente indossati per il successivo restauro.

<a name="uo-setdress-parametri"></a>
### Parametri

- `name` — Nome della stringa del set, ad esempio "viaggio" o "battaglia". I nomi non fanno distinzione tra maiuscole e minuscole. L'abbigliamento e i set di armi sono tenuti separatamente: in entrambi è consentito lo stesso nome. Questa non è una cosa ID o un nome file. Solo SetDress consente l'assenza di un nome: quindi viene registrato un set separato per DressSavedSet/EquipDressSet.

<a name="uo-setdress-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; non assegnare il risultato né confrontarlo con true. Il salvataggio e l'eliminazione modificano la voce, non l'attrezzatura.

<a name="uo-setdress-comportamento"></a>
### Comportamento

- Abbigliamento: strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armi: solo 1 e 2. Capelli, barba, zaino, animale e banca non sono inclusi in questi set.
- Le cose specifiche serial già caricate vengono registrate nei propri livelli. Salvando nuovamente lo stesso nome si sostituisce la voce. Anche gli strati vuoti hanno senso: una volta ripristinati, il corrispondente strato occupato verrà rilasciato nel proprio zaino. Pertanto, un set completamente vuoto salvato rimuove gli elementi dai suoi livelli.
- Il set viene archiviato nello stato di runtime. La chiamata stessa non crea un file e non garantisce che il set verrà trasferito su un altro profilo o su un nuovo runtime. Innanzitutto, salva il set desiderato nel suo stato utilizzato. Il caricamento/salvataggio dello stato generale del client è un meccanismo separato.
- [UO.SetDress](IT-UO-Topic-character-Part-3#uo-setdress) · [UO.Dress](IT-UO-Topic-character#uo-dress) · [UO.DressSavedSet](IT-UO-Topic-character#uo-dresssavedset) · [UO.SetArm](IT-UO-Topic-character-Part-3#uo-setarm) · [UO.Arm](IT-UO-Topic-character#uo-arm) · [UO.DressSpeed](IT-UO-Topic-character#uo-dressspeed)
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

<a name="uo-setdress-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setdress-1-uso-diretto---script-diretto"></a>
#### 1. Uso diretto - script diretto

**Parametri e flusso di esecuzione:**

- La foto è stata scattata adesso, quando le cose necessarie sono già state indossate. La sfida non equipaggia oggetti dallo zaino.

```csharp
UO.SetDress("travel");
```

<a name="uo-setdress-2-nomi-e-modalità-query---funzione-script"></a>
#### 2. Nomi e modalità query - Funzione script

**Parametri e flusso di esecuzione:**

- Lo stesso nome viene utilizzato in diversi repository. SetDress() memorizza anche separatamente il set senza nome; non è una selezione di un nome precedentemente registrato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetArm("battle");
    UO.SetDress("battle");
    UO.SetDress();
    return null;
}
```

<a name="uo-setdress-3-script-di-supporto-completo-classe-di-script"></a>
#### 3. Script di supporto completo: classe di script

**Parametri e flusso di esecuzione:**

- SaveIfReady controlla il livello di controllo: 3 - scarpe per vestiti, 1 - mano destra per armi. Se è vuoto, lo snapshot non verrà sovrascritto. Il 1/0 restituito appartiene all'helper, non a SetDress/SetArm.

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
        return SaveIfReady("travel");
        return null;
    }

    dynamic SaveIfReady(dynamic name)
    {
        if (Truth(UO.ObjAtLayerEx(3, UO.Self()) == 0))
        {
            return 0;
        }

        UO.SetDress(name);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setdressspeed"></a>
## UO.SetDressSpeed

[Українська](UO-Topic-character-Part-3#uo-setdressspeed) · [Русский](RU-UO-Topic-character-Part-3#uo-setdressspeed) · [English](EN-UO-Topic-character-Part-3#uo-setdressspeed) · [Deutsch](DE-UO-Topic-character-Part-3#uo-setdressspeed) · [Français](FR-UO-Topic-character-Part-3#uo-setdressspeed) · [Italiano](IT-UO-Topic-character-Part-3#uo-setdressspeed) · [Español](ES-UO-Topic-character-Part-3#uo-setdressspeed) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-setdressspeed) · [日本語](JA-UO-Topic-character-Part-3#uo-setdressspeed) · [한국어](KO-UO-Topic-character-Part-3#uo-setdressspeed)

<a name="uo-setdressspeed-firme-c"></a>
### Firme C#

```csharp
void UO.SetDressSpeed(object? arg0);
```

Imposta una pausa tra le richieste di cambio d'abito.

<a name="uo-setdressspeed-parametri"></a>
### Parametri

- `delayms` — int, millisecondi. Il valore è limitato a 10..10000 compreso.

<a name="uo-setdressspeed-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-setdressspeed-comportamento"></a>
### Comportamento

- SetDressSpeed salva lo stato. DressSpeed = max(10, min(10000, ritardi)). Le operazioni sui set salvati ne traggono vantaggio; la velocità delle azioni consentite dal server non cambia.
- Un valore inferiore a 10 diventa 10, un valore maggiore di 10000 diventa 10000. La squadra non indossa né toglie oggetti.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

<a name="uo-setdressspeed-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setdressspeed-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Imposta una pausa tra le richieste di cambio d'abito.

```csharp
UO.SetDressSpeed(250);
```

<a name="uo-setdressspeed-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- SetDressSpeed salva lo stato. DressSpeed = max(10, min(10000, ritardi)). Le operazioni sui set salvati ne traggono vantaggio; la velocità delle azioni consentite dal server non cambia.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetDressSpeed(0);
    UO.Print(UO.DressSpeed());
    return null;
}
```

<a name="uo-setdressspeed-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Un valore inferiore a 10 diventa 10, un valore maggiore di 10000 diventa 10000. La squadra non indossa né toglie oggetti.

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
        UO.SetDressSpeed(20000);
        UO.Print(UO.DressSpeed());
        return null;
    }
}
```

---

<a name="uo-setstatlockstate"></a>
## UO.SetStatLockState

[Українська](UO-Topic-character-Part-3#uo-setstatlockstate) · [Русский](RU-UO-Topic-character-Part-3#uo-setstatlockstate) · [English](EN-UO-Topic-character-Part-3#uo-setstatlockstate) · [Deutsch](DE-UO-Topic-character-Part-3#uo-setstatlockstate) · [Français](FR-UO-Topic-character-Part-3#uo-setstatlockstate) · [Italiano](IT-UO-Topic-character-Part-3#uo-setstatlockstate) · [Español](ES-UO-Topic-character-Part-3#uo-setstatlockstate) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-setstatlockstate) · [日本語](JA-UO-Topic-character-Part-3#uo-setstatlockstate) · [한국어](KO-UO-Topic-character-Part-3#uo-setstatlockstate)

<a name="uo-setstatlockstate-firme-c"></a>
### Firme C#

```csharp
void UO.SetStatLockState(object? arg0, object? arg1);
```

Richiede una modifica alla modalità caratteristica.

<a name="uo-setstatlockstate-parametri"></a>
### Parametri

- `statNum` - Numero caratteristico obbligatorio: 0 - Converti.ToString, 1 - DEX, 2 - INT. Questo non è il suo valore corrente e non il nome della stringa.
- `statState` — Modalità obbligatoria: 0 — aumento, 1 — diminuzione, 2 — blocco. Questi sono tre codici, non bool; true/false non sostituiscono i nomi di tutte le modalità.

<a name="uo-setstatlockstate-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Il risultato non può essere utilizzato come successo/fallimento o paragonato a true. La lettura successiva mostra il modello locale, non la conferma del server.

<a name="uo-setstatlockstate-comportamento"></a>
### Comportamento

- Una richiesta valida invia un pacchetto attraverso GameActions e cambia immediatamente la modalità locale. Il server può applicare le proprie restrizioni; Gli aumenti di abilità o statistiche non sono garantiti. Abilità sconosciuta, indice/modalità non validi e carattere mancante vengono ignorati senza pacchetto.
- Numero caratteristico obbligatorio: 0 - Convert.ToString, 1 - DEX, 2 - INT. Questo non è il suo valore corrente e non il nome della stringa.
- ExecuteClientApiCompatibility seleziona il ramo di comando. Il testo legge il selettore delle abilità, Arg legge i numeri numerici e le modalità. Un argomento non convertibile potrebbe fallire la chiamata con un errore di conversione.

<a name="uo-setstatlockstate-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setstatlockstate-1-lettura-e-output-script-diretto"></a>
#### 1. Lettura e output: script diretto

**Parametri e flusso di esecuzione:**

- Nell'esempio, il selettore e, durante la registrazione, la modalità sono specificati esplicitamente. La prima riga seleziona un'abilità per nome o una caratteristica per numero. Print visualizza solo il risultato.

```csharp
var selector = 0;
var mode = 2;
UO.SetStatLockState(selector, mode);
UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
```

<a name="uo-setstatlockstate-2-applica-in-condizione-o-confronto---funzione-script"></a>
#### 2. Applica in condizione o confronto - funzione script

**Parametri e flusso di esecuzione:**

- La soglia 95.1 e le modalità 0/1/2 sono fornite come esempio. −1 viene controllato prima di cambiare modalità. Dopo la scrittura viene letta solo la copia locale; non sta aspettando che il server risponda.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var selector = 0;
    var before = UO.GetStatLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetStatLockState(selector, 0);
        UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setstatlockstate-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Tutto il codice helper è riportato di seguito Main. il selettore seleziona un'abilità/caratteristica, la modalità imposta la modalità di registrazione. ReadValue/ReadMode restituisce il numero originale; ApplyMode controlla gli argomenti, esegue l'azione e non restituisce un valore. UO.Wait(1000) nell'esempio di lettura separa due immagini.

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
        ApplyMode(0, 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetStatLockState(selector) < 0))
        {
            return;
        }

        UO.SetStatLockState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setstatstate"></a>
## UO.SetStatState

[Українська](UO-Topic-character-Part-3#uo-setstatstate) · [Русский](RU-UO-Topic-character-Part-3#uo-setstatstate) · [English](EN-UO-Topic-character-Part-3#uo-setstatstate) · [Deutsch](DE-UO-Topic-character-Part-3#uo-setstatstate) · [Français](FR-UO-Topic-character-Part-3#uo-setstatstate) · [Italiano](IT-UO-Topic-character-Part-3#uo-setstatstate) · [Español](ES-UO-Topic-character-Part-3#uo-setstatstate) · [繁體中文](ZH-TW-UO-Topic-character-Part-3#uo-setstatstate) · [日本語](JA-UO-Topic-character-Part-3#uo-setstatstate) · [한국어](KO-UO-Topic-character-Part-3#uo-setstatstate)

<a name="uo-setstatstate-firme-c"></a>
### Firme C#

```csharp
void UO.SetStatState(object? arg0, object? arg1);
```

Richiede una modifica alla modalità caratteristica.

<a name="uo-setstatstate-parametri"></a>
### Parametri

- `statNum` - Numero caratteristico obbligatorio: 0 - Converti.ToString, 1 - DEX, 2 - INT. Questo non è il suo valore corrente e non il nome della stringa.
- `statState` — Modalità obbligatoria: 0 — aumento, 1 — diminuzione, 2 — blocco. Questi sono tre codici, non bool; true/false non sostituiscono i nomi di tutte le modalità.

<a name="uo-setstatstate-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Il risultato non può essere utilizzato come successo/fallimento o paragonato a true. La lettura successiva mostra il modello locale, non la conferma del server.

<a name="uo-setstatstate-comportamento"></a>
### Comportamento

- Una richiesta valida invia un pacchetto attraverso GameActions e cambia immediatamente la modalità locale. Il server può applicare le proprie restrizioni; Gli aumenti di abilità o statistiche non sono garantiti. Abilità sconosciuta, indice/modalità non validi e carattere mancante vengono ignorati senza pacchetto.
- Numero caratteristico obbligatorio: 0 - Convert.ToString, 1 - DEX, 2 - INT. Questo non è il suo valore corrente e non il nome della stringa.
- ExecuteClientApiCompatibility seleziona il ramo di comando. Il testo legge il selettore delle abilità, Arg legge i numeri numerici e le modalità. Un argomento non convertibile potrebbe fallire la chiamata con un errore di conversione.

<a name="uo-setstatstate-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setstatstate-1-lettura-e-output-script-diretto"></a>
#### 1. Lettura e output: script diretto

**Parametri e flusso di esecuzione:**

- Nell'esempio, il selettore e, durante la registrazione, la modalità sono specificati esplicitamente. La prima riga seleziona un'abilità per nome o una caratteristica per numero. Print visualizza solo il risultato.

```csharp
var selector = 0;
var mode = 2;
UO.SetStatState(selector, mode);
UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
```

<a name="uo-setstatstate-2-applica-in-condizione-o-confronto---funzione-script"></a>
#### 2. Applica in condizione o confronto - funzione script

**Parametri e flusso di esecuzione:**

- La soglia 95.1 e le modalità 0/1/2 sono fornite come esempio. −1 viene controllato prima di cambiare modalità. Dopo la scrittura viene letta solo la copia locale; non sta aspettando che il server risponda.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var selector = 0;
    var before = UO.GetStatLockState(selector);
    if (Truth(before >= 0) && Truth(before <= 2))
    {
        UO.SetStatState(selector, 0);
        UO.Print(Convert.ToString(UO.GetStatLockState(selector)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-setstatstate-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Tutto il codice helper è riportato di seguito Main. il selettore seleziona un'abilità/caratteristica, la modalità imposta la modalità di registrazione. ReadValue/ReadMode restituisce il numero originale; ApplyMode controlla gli argomenti, esegue l'azione e non restituisce un valore. UO.Wait(1000) nell'esempio di lettura separa due immagini.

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
        ApplyMode(0, 2);
        return null;
    }

    void ApplyMode(dynamic selector, dynamic mode)
    {
        if (Truth(mode < 0) || Truth(mode > 2))
        {
            return;
        }

        if (Truth(UO.GetStatLockState(selector) < 0))
        {
            return;
        }

        UO.SetStatState(selector, mode);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
