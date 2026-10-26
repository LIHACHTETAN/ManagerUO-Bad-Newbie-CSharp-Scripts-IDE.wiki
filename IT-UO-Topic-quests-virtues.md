[Українська](UO-Topic-quests-virtues) · [Русский](RU-UO-Topic-quests-virtues) · [English](EN-UO-Topic-quests-virtues) · [Deutsch](DE-UO-Topic-quests-virtues) · [Français](FR-UO-Topic-quests-virtues) · [Italiano](IT-UO-Topic-quests-virtues) · [Español](ES-UO-Topic-quests-virtues) · [繁體中文](ZH-TW-UO-Topic-quests-virtues) · [日本語](JA-UO-Topic-quests-virtues) · [한국어](KO-UO-Topic-quests-virtues)

# Missioni e virtù

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Richieste generali dei clienti per missioni e virtù. Le missioni del server Age of Power sono descritte in una sezione separata del Wiki.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| QuestRequest | [UO.QuestRequest](IT-UO-Topic-quests-virtues#uoquestrequest) |
| Quest Arrow | [UO.GetQuestArrow](IT-UO-Topic-quests-virtues#uogetquestarrow-1) |
| Virtues Gump | [UO.ReqVirtuesGump](IT-UO-Topic-quests-virtues#uoreqvirtuesgump) |
| UseVirtue | [UO.UseVirtue](IT-UO-Topic-quests-virtues#uousevirtue-1) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Missioni/virtù

[UO.QuestRequest](IT-UO-Topic-quests-virtues#uoquestrequest) · [UO.GetQuestArrow](IT-UO-Topic-quests-virtues#uogetquestarrow-1) · [UO.ReqVirtuesGump](IT-UO-Topic-quests-virtues#uoreqvirtuesgump) · [UO.UseVirtue](IT-UO-Topic-quests-virtues#uousevirtue-1)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.GetQuestArrow

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-quests-virtues#uogetquestarrow-1)

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.UseVirtue

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-quests-virtues#uousevirtue-1)

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

## Riferimento completo dei comandi

---

<a name="uo-getquestarrow"></a>
## UO.GetQuestArrow

[Українська](UO-Topic-quests-virtues#uogetquestarrow-1) · [Русский](RU-UO-Topic-quests-virtues#uogetquestarrow-1) · [English](EN-UO-Topic-quests-virtues#uogetquestarrow-1) · [Deutsch](DE-UO-Topic-quests-virtues#uogetquestarrow-1) · [Français](FR-UO-Topic-quests-virtues#uogetquestarrow-1) · [Italiano](IT-UO-Topic-quests-virtues#uogetquestarrow-1) · [Español](ES-UO-Topic-quests-virtues#uogetquestarrow-1) · [繁體中文](ZH-TW-UO-Topic-quests-virtues#uogetquestarrow-1) · [日本語](JA-UO-Topic-quests-virtues#uogetquestarrow-1) · [한국어](KO-UO-Topic-quests-virtues#uogetquestarrow-1)

<a name="uo-getquestarrow-firme-c"></a>
### Firme C#

```csharp
dynamic UO.GetQuestArrow();
dynamic UO.GetQuestArrow(object? point);
```

Legge la posizione della freccia dell'attività del server. Consente allo script di sapere dove punta la freccia ricevuta dal server; non legge il comando Track.

<a name="uo-getquestarrow-parametri"></a>
### Parametri

- `point` - Segnaposto opzionale deprecato. La forma UO.GetQuestArrow(point) viene mantenuta per compatibilità; l'argomento non viene letto o modificato. Usa UO.GetQuestArrow() e il suo array di ritorno.

<a name="uo-getquestarrow-valore-restituito"></a>
### Valore restituito

Array [esiste, x, y], esattamente tre numeri interi. [0] - 1 (true), se è presente la freccia del server, altrimenti 0 (false); [1] - X, [2] - Y. Senza freccia [0, 0, 0]. Solo il campo [0] è un attributo logico; l'intero array non è bool. Se sono presenti più frecce, viene letta la prima salvata, non è possibile scegliere con ID.

<a name="uo-getquestarrow-comportamento"></a>
### Comportamento

- Il server e le frecce locali vengono archiviate separatamente. Track(0) non rimuove la freccia del server. Senza grafica, il marcatore viene salvato e appare all'apertura della finestra. La chiusura della finestra di gioco non rimuove i segnalini; interrompere la connessione li cancella. Il server può spostare o rimuovere la sua freccia. Le coordinate non dimostrano che l’obiettivo è raggiungibile.
- Coordinate della cella sulla mappa corrente, non pixel della finestra. Z e numero della carta non sono accettati. Seleziona un punto esistente sulla tua mappa; la squadra non controlla il terreno, traccia un percorso o segue un bersaglio in movimento.
- Segnaposto facoltativo deprecato. La forma UO.GetQuestArrow(point) viene mantenuta per compatibilità; l'argomento non viene letto o modificato. Usa UO.GetQuestArrow() e il suo array di ritorno.

<a name="uo-getquestarrow-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-getquestarrow-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.GetQuestArrow();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getquestarrow-1-applicazione-diretta---sceneggiatura-diretta"></a>
#### 1. Applicazione diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Per prima cosa viene controllato [0]; allora [1]/[2] può essere letto come X/Y. Non passare l'intero array come serial o bool.

```csharp
var arrow = UO.GetQuestArrow();
if (Truth(Truth(arrow[0]) == true))
{
    UO.Print(Convert.ToString(arrow[1]) + ", " + Convert.ToString(arrow[2]));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getquestarrow-2-condizioni-del-gioco---funzione-scenario"></a>
#### 2. Condizioni del gioco - funzione scenario

**Parametri e flusso di esecuzione:**

- Copia le coordinate della freccia del server sul marker locale Track. Questo non è un movimento. Se il server successivamente sposta la freccia, quella locale rimarrà nello stesso punto.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var arrow = UO.GetQuestArrow();
    if (Truth(arrow[0] == 1))
    {
        UO.Track(1, arrow[1], arrow[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getquestarrow-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- ArrowDistance restituisce la distanza UO.GetDistance(x,y) dal punto del server o −1 se non è presente alcuna freccia. A una distanza massima di due celle viene rimosso solo il Track locale, rimane la freccia del server.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var distance = ArrowDistance();
        if (Truth(distance >= 0) && Truth(distance <= 2))
        {
            UO.Track(0);
        }

        return null;
    }

    dynamic ArrowDistance()
    {
        var arrow = UO.GetQuestArrow();
        if (Truth(arrow[0] == 0))
        {
            return -1;
        }

        return UO.GetDistance(arrow[1], arrow[2]);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getquestarrow-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-getquestarrow-uogetquestarrow--uogetquestarrow"></a>
#### `UO.GetQuestArrow()` — `UO.GetQuestArrow()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Array`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-5#helper-55dc4f0a1c9aac86).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`](IT-Runtime-Helpers-2#helper-27b53088f3dd3320): `bridge.GetQuestArrow()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getquestarrow":

                    return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());
```

<a name="uo-getquestarrow-uogetquestarrowpoint--uogetquestarrowany"></a>
#### `UO.GetQuestArrow(point)` — `UO.GetQuestArrow(Any)`

**Parametri:** `point` (Any)

**Risultato:** `dynamic` / `Array`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-5#helper-55dc4f0a1c9aac86).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetQuestArrow`](IT-Runtime-Helpers-2#helper-27b53088f3dd3320): `bridge.GetQuestArrow()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "getquestarrow":

                    return new InjectionValue(bridge.GetQuestArrow().Select(value => new InjectionValue(value)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-questrequest"></a>
## UO.QuestRequest

[Українська](UO-Topic-quests-virtues#uoquestrequest) · [Русский](RU-UO-Topic-quests-virtues#uoquestrequest) · [English](EN-UO-Topic-quests-virtues#uoquestrequest) · [Deutsch](DE-UO-Topic-quests-virtues#uoquestrequest) · [Français](FR-UO-Topic-quests-virtues#uoquestrequest) · [Italiano](IT-UO-Topic-quests-virtues#uoquestrequest) · [Español](ES-UO-Topic-quests-virtues#uoquestrequest) · [繁體中文](ZH-TW-UO-Topic-quests-virtues#uoquestrequest) · [日本語](JA-UO-Topic-quests-virtues#uoquestrequest) · [한국어](KO-UO-Topic-quests-virtues#uoquestrequest)

<a name="uo-questrequest-firme-c"></a>
### Firme C#

```csharp
void UO.QuestRequest();
```

Richiede il menu delle attività del server.

<a name="uo-questrequest-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-questrequest-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-questrequest-comportamento"></a>
### Comportamento

- QuestRequest passa GameActions.RequestQuestMenu(_world) allo streaming del gioco. Il team non legge né crea attività.
- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

<a name="uo-questrequest-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-questrequest-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.QuestRequest");
UO.QuestRequest();
```

<a name="uo-questrequest-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede il menu delle attività del server.

```csharp
UO.QuestRequest();
```

<a name="uo-questrequest-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- QuestRequest passa GameActions.RequestQuestMenu(_world) allo streaming del gioco. Il team non legge né crea attività.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.QuestRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-questrequest-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.QuestRequest();
        UO.Wait(500);
        UO.Print(UO.GetGumpsCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-questrequest-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-questrequest-uoquestrequest--uoquestrequest"></a>
#### `UO.QuestRequest()` — `UO.QuestRequest()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-F#helper-ff20f15b59b31eb1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.QuestRequest`](IT-Runtime-Helpers-D#helper-da6b3ab7c1fdb4cf): `bridge.QuestRequest()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "questrequest": bridge.QuestRequest(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-reqvirtuesgump"></a>
## UO.ReqVirtuesGump

[Українська](UO-Topic-quests-virtues#uoreqvirtuesgump) · [Русский](RU-UO-Topic-quests-virtues#uoreqvirtuesgump) · [English](EN-UO-Topic-quests-virtues#uoreqvirtuesgump) · [Deutsch](DE-UO-Topic-quests-virtues#uoreqvirtuesgump) · [Français](FR-UO-Topic-quests-virtues#uoreqvirtuesgump) · [Italiano](IT-UO-Topic-quests-virtues#uoreqvirtuesgump) · [Español](ES-UO-Topic-quests-virtues#uoreqvirtuesgump) · [繁體中文](ZH-TW-UO-Topic-quests-virtues#uoreqvirtuesgump) · [日本語](JA-UO-Topic-quests-virtues#uoreqvirtuesgump) · [한국어](KO-UO-Topic-quests-virtues#uoreqvirtuesgump)

<a name="uo-reqvirtuesgump-firme-c"></a>
### Firme C#

```csharp
void UO.ReqVirtuesGump();
```

Richiede la finestra delle virtù di un personaggio.

<a name="uo-reqvirtuesgump-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-reqvirtuesgump-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-reqvirtuesgump-comportamento"></a>
### Comportamento

- RequestVirtuesGump, se c'è un Giocatore, chiama ReplyGump con gumpID=0x1CD, pulsante=1 e carattere serial. Senza Player non c'è richiesta.
- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

<a name="uo-reqvirtuesgump-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-reqvirtuesgump-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.ReqVirtuesGump");
UO.ReqVirtuesGump();
```

<a name="uo-reqvirtuesgump-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede la finestra delle virtù di un personaggio.

```csharp
UO.ReqVirtuesGump();
```

<a name="uo-reqvirtuesgump-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- RequestVirtuesGump, se c'è un Giocatore, chiama ReplyGump con gumpID=0x1CD, pulsante=1 e carattere serial. Senza Player non c'è richiesta.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Self() != 0))
    {
        UO.ReqVirtuesGump();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-reqvirtuesgump-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ReqVirtuesGump();
        UO.Wait(500);
        UO.Print(UO.GetGumpsCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-reqvirtuesgump-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-reqvirtuesgump-uoreqvirtuesgump--uoreqvirtuesgump"></a>
#### `UO.ReqVirtuesGump()` — `UO.ReqVirtuesGump()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-A#helper-a6d8fc3e1551d9d6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RequestVirtuesGump`](IT-Runtime-Helpers-6#helper-6289b0b09ce205e6): `bridge.RequestVirtuesGump()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "reqvirtuesgump": bridge.RequestVirtuesGump(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-usevirtue"></a>
## UO.UseVirtue

[Українська](UO-Topic-quests-virtues#uousevirtue-1) · [Русский](RU-UO-Topic-quests-virtues#uousevirtue-1) · [English](EN-UO-Topic-quests-virtues#uousevirtue-1) · [Deutsch](DE-UO-Topic-quests-virtues#uousevirtue-1) · [Français](FR-UO-Topic-quests-virtues#uousevirtue-1) · [Italiano](IT-UO-Topic-quests-virtues#uousevirtue-1) · [Español](ES-UO-Topic-quests-virtues#uousevirtue-1) · [繁體中文](ZH-TW-UO-Topic-quests-virtues#uousevirtue-1) · [日本語](JA-UO-Topic-quests-virtues#uousevirtue-1) · [한국어](KO-UO-Topic-quests-virtues#uousevirtue-1)

<a name="uo-usevirtue-firme-c"></a>
### Firme C#

```csharp
dynamic UO.UseVirtue(object? virtueName);
```

Richiede l'applicazione della virtù.

<a name="uo-usevirtue-parametri"></a>
### Parametri

- `virtueName` — Nome onore/sacrificio/valore/compassione/onestà/umiltà/giustizia/spiritualità insensibile alle maiuscole e minuscole, con gli spazi esterni rimossi, o double-testo ID 1..8.

<a name="uo-usevirtue-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 - valido ID 1..8 inviato tramite Send_InvokeVirtueRequest; 0 - nome sconosciuto/non valido ID. Questa non è una conferma dell'effetto server.

<a name="uo-usevirtue-comportamento"></a>
### Comportamento

- I nomi corrispondono a ID: Onore=1, Sacrificio=2, Valore=3, Compassione=4, Onestà=5, Umiltà=6, Giustizia=7, Spiritualità=8. L'analisi numerica di questa funzione utilizza la conversione int.TryParse, non 0x.
- La squadra stessa non stabilisce un obiettivo successivo né controlla i punti virtù/disponibilità; questo è determinato dal server.

<a name="uo-usevirtue-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-usevirtue-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.UseVirtue("Honor");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-usevirtue-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede l'applicazione della virtù.

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

<a name="uo-usevirtue-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- I nomi corrispondono a ID: Onore=1, Sacrificio=2, Valore=3, Compassione=4, Onestà=5, Umiltà=6, Giustizia=7, Spiritualità=8. L'analisi numerica di questa funzione utilizza la conversione int.TryParse, non 0x.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.UseVirtue("1"));
    return null;
}
```

<a name="uo-usevirtue-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- La squadra stessa non stabilisce un obiettivo successivo né controlla i punti virtù/disponibilità; questo è determinato dal server.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var accepted = UO.UseVirtue("Honor");
        if (Truth(accepted))
        {
            UO.Print("Virtue request sent");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-usevirtue-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-usevirtue-uousevirtuevirtuename--uousevirtueany"></a>
#### `UO.UseVirtue(virtueName)` — `UO.UseVirtue(Any)`

**Parametri:** `virtueName` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-4#helper-4b1bdd32ce5382e1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseVirtue`](IT-Runtime-Helpers-F#helper-fc4696da57854248): `bridge.UseVirtue(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "usevirtue": return new InjectionValue(bridge.UseVirtue(Text(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
