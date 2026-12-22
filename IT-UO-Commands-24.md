# Comandi UO 24

<a name="entry-api-uo-stopscript"></a>

[Українська](UO-Commands-29#entry-api-uo-stopscript) · [Русский](RU-UO-Commands-29#entry-api-uo-stopscript) · [English](EN-UO-Commands-22#entry-api-uo-stopscript) · [Deutsch](DE-UO-Commands-24#entry-api-uo-stopscript) · [Français](FR-UO-Commands-24#entry-api-uo-stopscript) · [Italiano](IT-UO-Commands-24#entry-api-uo-stopscript) · [Español](ES-UO-Commands-24#entry-api-uo-stopscript) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-stopscript) · [日本語](JA-UO-Commands-26#entry-api-uo-stopscript) · [한국어](KO-UO-Commands-24#entry-api-uo-stopscript)

<a name="entry-api-uo-stopscript-uostopscript"></a>
## UO.StopScript

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-stopscript-firme-c"></a>
### Firme C

```csharp
void UO.StopScript(object? scriptIndex);
```

Richiede l'annullamento di un lancio attivo, incluso uno in pausa. Utilizzare quando è necessario completare questa esecuzione anziché continuare in seguito.

<a name="entry-api-uo-stopscript-parametri"></a>
### Parametri

- `scriptIndex` - Obbligatorio ScriptIndex - indice di lancio attuale: 0 significa il primo, poi 1, 2... Passalo GetScriptsList; non è serial, il nome del file, e non il risultato di StartScript. Un indice negativo/mancante non cambia nulla.

<a name="entry-api-uo-stopscript-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Non confrontare la chiamata con true/1. Verificare lo stato leggendo separatamente GetScriptState; il risultato di tale lettura è 0 (nessuna partenza), 1 (corsa), 2 (pausa).

<a name="entry-api-uo-stopscript-comportamento"></a>
### Comportamento

- Funziona solo con le esecuzioni della sessione corrente. Una scheda aperta senza esecuzione non è un avvio attivo. L'arresto non elimina il file originale né interrompe la connessione al server.
- Gli indici sono dinamici: le posizioni possono spostarsi dopo il completamento di un'altra corsa. Più chiamate API non sono un'operazione atomica. Gli esempi sono progettati per l'assenza di modifiche parallele all'elenco; cercare nuovamente il lancio desiderato prima dell'azione e non memorizzare l'indice tramite UO.Wait.
- La cancellazione è cooperativa: attende una pausa e viene controllata dal motore; Le azioni già inviate al server non vengono annullate. Un lancio annullato viene immediatamente rimosso dall'elenco attivo, sebbene il rilascio delle risorse possa comunque continuare. Non verificare il completamento rispetto all'indice precedente: potrebbe esserci già un'altra esecuzione sotto di esso.

<a name="entry-api-uo-stopscript-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-stopscript-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

```csharp
for (int index = 0; index < UO.GetScriptsCount(); index++)
    if (UO.GetScriptName(index) == "Worker")
    { UO.StopScript(index); break; }
```

<a name="entry-api-uo-stopscript-1-interrompi-una-procedura-script-diretto"></a>
#### 1. Interrompi una procedura: script diretto

**Parametri e flusso di esecuzione:**

- MineOre: nome del lancio. -1 non viene trasferito a StopScript. Dopo l'arresto, l'indice salvato non viene più utilizzato.
- Gli indici sono dinamici: le posizioni possono spostarsi dopo il completamento di un'altra corsa. Più chiamate API non sono un'operazione atomica. Gli esempi sono progettati per l'assenza di modifiche parallele all'elenco; cercare nuovamente il lancio desiderato prima dell'azione e non memorizzare l'indice tramite UO.Wait.

```csharp
var index = FindNamedRun("MineOre");
if (Truth(index >= 0))
{
    UO.StopScript(index);
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }
    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopscript-2-arresta-un-avvio-in-pausa---funzione-script"></a>
#### 2. Arresta un avvio in pausa - funzione script

**Parametri e flusso di esecuzione:**

- Il codice 2 seleziona una corsa in pausa. StopScript lo termina invece di riattivarlo; altri compiti continuano.
- Gli indici sono dinamici: le posizioni possono spostarsi dopo il completamento di un'altra corsa. Più chiamate API non sono un'operazione atomica. Gli esempi sono progettati per l'assenza di modifiche parallele all'elenco; cercare nuovamente il lancio desiderato prima dell'azione e non memorizzare l'indice tramite UO.Wait.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var index = FindNamedRun("MineOre");
    if (Truth(index >= 0))
    {
        if (Truth(UO.GetScriptState(index) == 2))
        {
            UO.StopScript(index);
        }
    }

    return null;
}

dynamic FindNamedRun(dynamic wanted)
{
    var indices = UO.GetScriptsList();
    foreach (var index in indices)
    {
        if (Truth(UO.GetScriptName(index) == wanted))
        {
            return index;
        }
    }

    return -1;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-stopscript-3-interrompe-lesecuzione-da-un-file-specifico-classe-di-script"></a>
#### 3. Interrompe l'esecuzione da un file specifico: classe di script

**Parametri e flusso di esecuzione:**

- Il percorso assoluto seleziona la prima esecuzione attiva del file. Ciò non significa eliminare un file o interrompere tutte le procedure da quel file.
- Gli indici sono dinamici: le posizioni possono spostarsi dopo il completamento di un'altra corsa. Più chiamate API non sono un'operazione atomica. Gli esempi sono progettati per l'assenza di modifiche parallele all'elenco; cercare nuovamente il lancio desiderato prima dell'azione e non memorizzare l'indice tramite UO.Wait.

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
        var wantedPath = "D:/Game/AutoLoad/Scripts/Worker.csx";
        var index = FindFileRun(wantedPath);
        if (Truth(index >= 0))
        {
            UO.StopScript(index);
        }

        return null;
    }

    dynamic FindFileRun(dynamic wantedPath)
    {
        var indices = UO.GetScriptsList();
        foreach (var index in indices)
        {
            if (Truth(Convert.ToString(ReplaceText(UO.GetScriptPath(index), Chr(92), "/")) == Convert.ToString(ReplaceText(wantedPath, Chr(92), "/"))))
            {
                return index;
            }
        }

        return -1;
    }

    string Chr(object? value) => ((char)Convert.ToInt32(value)).ToString();
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReplaceText(object? value, object? oldValue, object? newValue) => (Convert.ToString(value) ?? "").Replace(Convert.ToString(oldValue) ?? "", Convert.ToString(newValue) ?? "");
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-stopscript-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-stopscript-uostopscriptscriptindex--uostopscriptany"></a>
#### `UO.StopScript(scriptIndex)` — `UO.StopScript(Any)`

**Parametri:** `scriptIndex` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-D#helper-dda0275558da7740).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.StopScript`](IT-Runtime-Helpers-0#helper-0f2495420db3eec3): `bridge.StopScript(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "stopscript": bridge.StopScript(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-strength"></a>

[Українська](UO-Commands-29#entry-api-uo-strength) · [Русский](RU-UO-Commands-29#entry-api-uo-strength) · [English](EN-UO-Commands-22#entry-api-uo-strength) · [Deutsch](DE-UO-Commands-24#entry-api-uo-strength) · [Français](FR-UO-Commands-24#entry-api-uo-strength) · [Italiano](IT-UO-Commands-24#entry-api-uo-strength) · [Español](ES-UO-Commands-24#entry-api-uo-strength) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-strength) · [日本語](JA-UO-Commands-26#entry-api-uo-strength) · [한국어](KO-UO-Commands-24#entry-api-uo-strength)

<a name="entry-api-uo-strength-uostrength"></a>
## UO.Strength

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-strength-firme-c"></a>
### Firme C

```csharp
int UO.Strength();
```

Legge la potenza attuale (Strength, Str) del carattere.

<a name="entry-api-uo-strength-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-strength-valore-restituito"></a>
### Valore restituito

int — punti statistici attuali, 0..65535 nel modello client; non percentuale, ID, abilità, modalità di blocco o bool. 0 significa anche carattere mancante/cancellato o oggetto inaccessibile. Confrontare con il requisito numerico, non == true. Questo non è un limite statistico o un valore base garantito senza modificatori.

<a name="entry-api-uo-strength-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- Legge Player.Strength se Player esiste e non è stato distrutto; altrimenti 0. Un personaggio morto presente non è un oggetto rimosso. La statistica non viene calcolata da HP, mana o resistenza.
- GetStr/GetInt/GetDex accetta ObjID. I dati PlayerMobile sono disponibili solo per self; per un altro serial - 0, anche per mobile caricato. Le caratteristiche di qualcun altro non vengono sostituite o indovinate.
- Invoca letture sul flusso di gioco con la possibilità di annullare l'attesa tramite script. Non interroga lo stato, non apre il target, non invia un pacchetto, non cambia le caratteristiche e non aggiunge ritardo.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool. `UO.Str()`, `UO.Strength()`, `UO.GetStr()`, `UO.GetStrength()`.

<a name="entry-api-uo-strength-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-strength-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Strength();
UO.Print("Strength: " + Convert.ToString(result));
```

<a name="entry-api-uo-strength-1-leggere-e-visualizzare-punti---script-diretto"></a>
#### 1. Leggere e visualizzare punti - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato numerico; Convert.ToString lo formatta semplicemente per la rivista. Non ci sono argomenti o azioni dei personaggi.

```csharp
var value = UO.Strength();
UO.Print("Strength: " + Convert.ToString(value));
```

<a name="entry-api-uo-strength-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- prima e dopo 1000 ms separati; UO.Wait aggiunto all'esempio. change=after-before può essere positivo, zero o negativo. Di per sé, non distingue tra tutti gli aggiornamenti intermedi e l'uscita dal mondo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Strength();
    await Delay(1000);
    var after = UO.Strength();
    var change = after - before;
    UO.Print("Change: " + Convert.ToString(change));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-strength-3-funzione-di-convalida-dei-requisiti-completa---classe-di-script"></a>
#### 3. Funzione di convalida dei requisiti completa - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=80 è un esempio di requisito, non di limite del cliente. AttributeAtLeast(minimo) rifiuta il carattere mancante, legge la caratteristica una volta e restituisce bool: true o false se >= minimo. Il significato logico è dato dal confronto, non dalla caratteristica stessa.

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
        if (Truth(Truth(AttributeAtLeast(80)) == true))
        {
            UO.Print("Requirement met");
        }
        else
        {
            UO.Print("Requirement not met or no player");
        }

        return null;
    }

    dynamic AttributeAtLeast(dynamic minimum)
    {
        if (Truth(UO.Self() == 0))
        {
            return false;
        }

        var value = UO.Strength();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-strength-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-strength-uostrength--uostrength"></a>
#### `UO.Strength()` — `UO.Strength()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Strength]`](IT-Runtime-Helpers-6#helper-6d2d251fa027ae36).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Strength`](IT-Runtime-Helpers-1#helper-126cfe9679ef7bc9): `bridge.Strength`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => bridge.Strength
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddInteger`](IT-Runtime-Helpers-1#helper-1127a889e367028d).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-subexists"></a>

[Українська](UO-Commands-29#entry-api-uo-subexists) · [Русский](RU-UO-Commands-29#entry-api-uo-subexists) · [English](EN-UO-Commands-22#entry-api-uo-subexists) · [Deutsch](DE-UO-Commands-24#entry-api-uo-subexists) · [Français](FR-UO-Commands-24#entry-api-uo-subexists) · [Italiano](IT-UO-Commands-24#entry-api-uo-subexists) · [Español](ES-UO-Commands-24#entry-api-uo-subexists) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-subexists) · [日本語](JA-UO-Commands-26#entry-api-uo-subexists) · [한국어](KO-UO-Commands-25#entry-api-uo-subexists)

<a name="entry-api-uo-subexists-uosubexists"></a>
## UO.SubExists

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-subexists-firme-c"></a>
### Firme C

```csharp
int UO.SubExists(object? subrutineName);
```

Controlla se il delegato C# con il nome specificato è registrato con l'esecuzione corrente. Si tratta di un registro delle funzioni di callback per una determinata sessione, senza ricercare automaticamente metodi arbitrari attraverso la riflessione; gli input di file caricati esplicitamente sono accessibili anche tramite chiave.

<a name="entry-api-uo-subexists-parametri"></a>
### Parametri

- `subrutineName` è il nome della stringa dato da RegisterRoutine. Lo spazio bianco attorno ai bordi viene rimosso; Le ricerche di nomi registrati non fanno distinzione tra maiuscole e minuscole.

<a name="entry-api-uo-subexists-valore-restituito"></a>
### Valore restituito

int: 1 - la condizione è soddisfatta, 0 - non soddisfatta. Salva il risultato di una chiamata se sono necessari più controlli.

<a name="entry-api-uo-subexists-comportamento"></a>
### Comportamento

- La registrazione e le attività appartengono alla stessa esecuzione. Un altro personaggio, profilo o esecuzione successiva ha il proprio registro.
- RegisterRoutine accetta `Action`, `Func<Task>` o un delegato con un array di argomenti stringa su Exec. La rimozione della registrazione non esegue il codice e impedisce ulteriori ricerche del nome.
- Lo script principale deve rimanere attivo finché sono necessari i suoi aiutanti: una volta completato, le attività vengono cancellate e le registrazioni e gli abbonamenti vengono rilasciati.
- FunRunning non è un indice di gestione. GetScriptsList e GetScriptState descrivono lanci di file indipendenti; la richiamata locale non riceve un indice separato.
- L'errore di callback viene passato allo script principale al controllo successivo. I loop WaitAsync, UO.Wait e C# strumentati supportano la pausa, l'annullamento e l'elaborazione della coda degli eventi.

<a name="entry-api-uo-subexists-file-c-caricati"></a>
### File C# caricati

Oltre ai delegati locali, l'attuale gestore supporta voci C# caricate esplicitamente con una chiave come Child.csx::Main. SubExists e FunRunning accettano tale chiave; CallSub esegue il file senza Args e Exec("exec Child.csx::Main 'north gate' 42") passa Args. La chiave con spazi è racchiusa tra virgolette all'interno di Exec. È accettabile un nome breve univoco, un nome ambiguo non seleziona un file casuale. La registrazione locale ha la precedenza. Il lancio di un file ottiene il proprio contesto e la propria durata nel mondo/manager attuale; i delegati locali appartengono all'esecuzione che li ha registrati.

<a name="entry-api-uo-subexists-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-subexists-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

```csharp
RegisterRoutine("Hello", () => UO.Print("Hello"));
UO.Print("Registered flag: " + UO.SubExists("Hello"));
```

<a name="entry-api-uo-subexists-1-esegui-la-procedura-opzionale-disponibile-script-diretto"></a>
#### 1. Esegui la procedura opzionale disponibile: script diretto

**Parametri e flusso di esecuzione:**

- Il comando restituisce int: in C# controlla risultato != 0 o risultato == 1; il confronto diretto con true non è accettabile. La definizione di WeightWatch è fornita di seguito ed è registrata tramite RegisterRoutine prima che venga chiamato il comando.
- Salva l'esempio come file separato, caricalo in IDE/manager ed esegui Main in modo che il resto delle procedure finisca nella directory. WeightWatch/ManaWatch - procedure di addestramento completamente definite qui: tre misurazioni di peso/mana con un intervallo di UO.Wait(1000), cioè 1000 ms, emesse solo quando si entra nel mondo. Non si tratta di un monitoraggio continuo; una pausa può prolungare il tempo. Nell'esempio con due task deve essere consentito l'avvio simultaneo delle procedure.

```csharp
var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
if (Truth(Truth(UO.SubExists("WeightWatch")) == true))
{
    UO.CallSub("WeightWatch");
}

while (UO.FunRunning("WeightWatch") != 0) await WaitAsync(25);

void WeightWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Weight: " + Convert.ToString(UO.Weight()));
        }
        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-subexists-2-seleziona-il-gestore-di-fallback---funzione-script"></a>
#### 2. Seleziona il gestore di fallback - funzione script

**Parametri e flusso di esecuzione:**

- WeightWatch può essere caricato da un altro file. Se non è presente viene selezionato il ManaWatch qui dichiarato. Se il primario viene trovato ma non può essere avviato, non ci sarà alcuna transizione automatica al secondario.
- Salva l'esempio come file separato, caricalo in IDE/manager ed esegui Main in modo che il resto delle procedure finisca nella directory. WeightWatch/ManaWatch - procedure di addestramento completamente definite qui: tre misurazioni di peso/mana con un intervallo di UO.Wait(1000), cioè 1000 ms, emesse solo quando si entra nel mondo. Non si tratta di un monitoraggio continuo; una pausa può prolungare il tempo. Nell'esempio con due task deve essere consentito l'avvio simultaneo delle procedure.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
    if (Truth(UO.SubExists("WeightWatch") == 1))
    {
        UO.CallSub("WeightWatch");
    }
    else if (Truth(UO.SubExists("ManaWatch")))
    {
        UO.CallSub("ManaWatch");
    }

    while (UO.FunRunning("ManaWatch") != 0)
        await WaitAsync(25);
    return null;
}

void ManaWatch()
{
    dynamic sample = 0;
    for (sample = (int)(1); sample <= 3; sample += (int)(1))
    {
        if (Truth(UO.Connected()))
        {
            UO.Print("Mana: " + Convert.ToString(UO.Mana()));
        }

        UO.Wait(1000);
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-subexists-3-controlla-entrambe-le-definizioni-prima-di-eseguire---classe-script"></a>
#### 3. Controlla entrambe le definizioni prima di eseguire - classe script

**Parametri e flusso di esecuzione:**

- HaveMonitors verifica due nomi utilizzando &&. Se ne manca almeno uno, Main non richiama alcuna attività. Viene testato un insieme di definizioni, non una garanzia di successo dell'esecuzione simultanea.
- Salva l'esempio come file separato, caricalo in IDE/manager ed esegui Main in modo che il resto delle procedure finisca nella directory. WeightWatch/ManaWatch - procedure di addestramento completamente definite qui: tre misurazioni di peso/mana con un intervallo di UO.Wait(1000), cioè 1000 ms, emesse solo quando si entra nel mondo. Non si tratta di un monitoraggio continuo; una pausa può prolungare il tempo. Nell'esempio con due task deve essere consentito l'avvio simultaneo delle procedure.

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
        var registrationWeightWatch = RegisterRoutine("WeightWatch", WeightWatch);
        var registrationManaWatch = RegisterRoutine("ManaWatch", ManaWatch);
        if (Truth(HaveMonitors()))
        {
            UO.CallSub("WeightWatch");
            UO.CallSub("ManaWatch");
        }

        while (UO.FunRunning("WeightWatch") != 0 || UO.FunRunning("ManaWatch") != 0)
            await WaitAsync(25);
        return null;
    }

    dynamic HaveMonitors()
    {
        return UO.SubExists("WeightWatch") != 0 && UO.SubExists("ManaWatch") != 0;
    }

    void WeightWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Weight: " + Convert.ToString(UO.Weight()));
            }

            UO.Wait(1000);
        }
    }

    void ManaWatch()
    {
        dynamic sample = 0;
        for (sample = (int)(1); sample <= 3; sample += (int)(1))
        {
            if (Truth(UO.Connected()))
            {
                UO.Print("Mana: " + Convert.ToString(UO.Mana()));
            }

            UO.Wait(1000);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private IDisposable RegisterRoutine(string name, Action handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Action<string[]> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
    private IDisposable RegisterRoutine(string name, Func<string[], Task> handler) => global::ClassicUO.CSharp.CSharpScriptContext.Current.RegisterRoutine(name, handler);
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-subexists-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-subexists-uosubexistssubrutinename--uosubexistsstring"></a>
#### `UO.SubExists(subrutineName)` — `UO.SubExists(String)`

**Parametri:** `subrutineName` (String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](IT-Runtime-Helpers-A#helper-ab1077c24570fa16).
- [`InjectionScript.Runtime.InjectionApiUO.SubExists`](IT-Runtime-Helpers-9#helper-9b79b7dc9c0bb1f9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SubExists`](IT-Runtime-Helpers-2#helper-2b08de49206f3314): `bridge.SubExists(subrutineName)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "SubExists":
                string requested = Convert.ToString(arguments[0]) ?? "";
                result = Exists(requested) || events is ICSharpScriptHost known && known.HasCSharpScript(requested) ? 1 : 0;
                return true;
```

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int SubExists(string subrutineName) => bridge.SubExists(subrutineName) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-target"></a>

[Українська](UO-Commands-29#entry-api-uo-target) · [Русский](RU-UO-Commands-29#entry-api-uo-target) · [English](EN-UO-Commands-22#entry-api-uo-target) · [Deutsch](DE-UO-Commands-24#entry-api-uo-target) · [Français](FR-UO-Commands-24#entry-api-uo-target) · [Italiano](IT-UO-Commands-24#entry-api-uo-target) · [Español](ES-UO-Commands-24#entry-api-uo-target) · [繁體中文](ZH-TW-UO-Commands-21#entry-api-uo-target) · [日本語](JA-UO-Commands-26#entry-api-uo-target) · [한국어](KO-UO-Commands-25#entry-api-uo-target)

<a name="entry-api-uo-target-uotarget"></a>
## UO.Target

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-target-firme-c"></a>
### Firme C

```csharp
void UO.Target();
void UO.Target(object? @object);
void UO.Target(object? targetKey, object? target);
void UO.Target(object? targetKey, object? target, object? targetType, object? @type, object? x, object? y, object? z);
```

Annulla/imposta la destinazione prevista o invia un pacchetto destinazione esplicito.

<a name="entry-api-uo-target-parametri"></a>
### Parametri

- `object` — Un argomento: serial/alias viene inserito in WaitTargetObject. Senza argomenti - CancelTarget.
- `targetKey` — Nelle forme 2/7 degli argomenti int della query di destinazione ID, solitamente UO.TargetID(). Viene passato direttamente nel pacchetto e non è necessario premere un tasto.
- `target` - Modulo 2: serial/alias o "lasttile". Forma 7: oggetto serial; "ground" lascia serial=0.
- Solo modulo `targetType` - 7: tipo di protocollo target, solitamente oggetto 0, riquadro 1. Ridotto a byte.
- Solo forma `type` - 7: graphic e coordinate mondiali per tessera/oggetto sconosciuto; graphic/X/Y vengono ridotti a ushort, da Z a sbyte. Per un bridge di entità noto, li sostituisce con i campi dell'entità effettivi.
- Solo forma `x` - 7: graphic e coordinate mondiali per tessera/oggetto sconosciuto; graphic/X/Y vengono ridotti a ushort, da Z a sbyte. Per un bridge di entità noto, li sostituisce con i campi dell'entità effettivi.
- Solo forma `y` - 7: graphic e coordinate mondiali per tessera/oggetto sconosciuto; graphic/X/Y vengono ridotti a ushort, da Z a sbyte. Per un bridge di entità noto, li sostituisce con i campi dell'entità effettivi.
- Solo forma `z` - 7: graphic e coordinate mondiali per tessera/oggetto sconosciuto; graphic/X/Y vengono ridotti a ushort, da Z a sbyte. Per un bridge di entità noto, li sostituisce con i campi dell'entità effettivi.

<a name="entry-api-uo-target-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="entry-api-uo-target-comportamento"></a>
### Comportamento

- I moduli senza/uno argomento vanno avanti ExecuteLegacyManualAlias e controllano la coda. I moduli 2/7 chiamano Target direttamente e inviano Send_TargetObject, non la coda del target successivo.
- Nella forma 2, "lasttile" prende il graphic/X/Y/Z della tessera bersaglio memorizzata; la sua assenza visualizza un messaggio. Anche un alias di oggetto sconosciuto visualizza un messaggio. La forma 7 con targetType=0 tenta di risolvere serial; gli altri tipi lasciano serial=0.
- Bridge.Target non controlla il cursore/corrispondenza attivo targetKey; passare la corrente ID. Non utilizzare la vecchia chiave della richiesta precedente. La chiamata non attende di essere accettata dal server.
- Le forme esplicite degli argomenti 2/7 inviano il pacchetto direttamente: il negativo serial diventa 0, targetKey viene ridotto a uint; questo ramo non cancella il cursore/coda locale né aggiorna TicksTarget. TargetToObject/TargetToTile utilizza un percorso diverso per l'obiettivo attivo del cliente.

<a name="entry-api-uo-target-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-target-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Target");
UO.Target();
```

<a name="entry-api-uo-target-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Annulla/imposta la destinazione prevista o invia un pacchetto destinazione esplicito.

```csharp
UO.Target("self");
UO.Print(UO.Waiting());
UO.Target();
```

<a name="entry-api-uo-target-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- I moduli senza/uno argomento vanno avanti ExecuteLegacyManualAlias e controllano la coda. I moduli 2/7 chiamano Target direttamente e inviano Send_TargetObject, non la coda del target successivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.TargetPresent()))
    {
        UO.Target(UO.TargetID(), "self");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-target-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Bridge.Target non controlla il cursore/corrispondenza attivo targetKey; passare la corrente ID. Non utilizzare la vecchia chiave della richiesta precedente. La chiamata non attende di essere accettata dal server.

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
        if (Truth(UO.TargetPresent()))
        {
            UO.Target(UO.TargetID(), "ground", 1, 0, UO.GetX(), UO.GetY(), UO.GetZ());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-target-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-target-uotarget--uotarget"></a>
#### `UO.Target()` — `UO.Target()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-4#helper-42d2b3d13c72f52c).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](IT-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](IT-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a name="entry-api-uo-target-uotargetobject--uotargetany"></a>
#### `UO.Target(object)` — `UO.Target(Any)`

**Parametri:** `object` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-4#helper-42d2b3d13c72f52c).
- [`InjectionScript.Runtime.InjectionApiUO.WaitTargetObject`](IT-Runtime-Helpers-2#helper-2ffb92e92dd69aeb): `WaitTargetObject(arguments[0].ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `arguments[0].ToString()`.
- [`InjectionScript.Runtime.InjectionApiUO.CancelTarget`](IT-Runtime-Helpers-1#helper-114c01138961e82b): `CancelTarget()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "target":

                    if (arguments.Length > 0) WaitTargetObject(arguments[0].ToString());

                    else CancelTarget();

                    break;
```

<a name="entry-api-uo-target-uotargettargetkey-target--uotargetanyany"></a>
#### `UO.Target(targetKey, target)` — `UO.Target(Any,Any)`

**Parametri:** `targetKey` (Any), `target` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Target`](IT-Runtime-Helpers-B#helper-b83d8e306a5bf074).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetKey)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.LastTile`](IT-Runtime-Helpers-6#helper-6b1024548571bd2e): `bridge.LastTile()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](IT-Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target(key, 0, 1, tile[0], tile[1], tile[2], tile[3])`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage("UO.Target: lasttile is unavailable")`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](IT-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out int serial)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Target(InjectionValue targetKey, InjectionValue target)

        {

            int key = NumberConversions.ToInt(targetKey);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;



            if (selector.Equals("lasttile", StringComparison.OrdinalIgnoreCase))

            {

                int[] tile = bridge.LastTile() ?? Array.Empty<int>();

                if (tile.Length >= 4)

                    bridge.Target(key, 0, 1, tile[0], tile[1], tile[2], tile[3]);

                else

                    SystemMessage("UO.Target: lasttile is unavailable");

                return;

            }



            if (TryGetObject(target, out int serial))

                bridge.Target(key, serial, 0, 0, 0, 0, 0);

            else

                SystemMessage($"UO.Target: invalid target '{selector}'");

        }
```

<a name="entry-api-uo-target-uotargettargetkey-target-targettype-type-x-y-z--uotargetanyanyanyanyanyanyany"></a>
#### `UO.Target(targetKey, target, targetType, type, x, y, z)` — `UO.Target(Any,Any,Any,Any,Any,Any,Any)`

**Parametri:** `targetKey` (Any), `target` (Any), `targetType` (Any), `type` (Any), `x` (Any), `y` (Any), `z` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Target`](IT-Runtime-Helpers-0#helper-0b33b8a261f4e332).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(targetType)`.
- [`InjectionScript.Runtime.InjectionApiUO.TryGetObject`](IT-Runtime-Helpers-F#helper-f5c47458d1e7c6ae): `TryGetObject(target, out serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Target`](IT-Runtime-Helpers-A#helper-a8684079cf6de9b7): `bridge.Target ( NumberConversions.ToInt(targetKey), serial, targetTypeValue, ResolveType(type), NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(z) )`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(type)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Target

        (

            InjectionValue targetKey,

            InjectionValue target,

            InjectionValue targetType,

            InjectionValue type,

            InjectionValue x,

            InjectionValue y,

            InjectionValue z

        )

        {

            int targetTypeValue = NumberConversions.ToInt(targetType);

            string selector = target.Kind == InjectionValueKind.String ? target.String : string.Empty;

            int serial = 0;



            if (targetTypeValue == 0 && !selector.Equals("ground", StringComparison.OrdinalIgnoreCase))

                TryGetObject(target, out serial);



            bridge.Target

            (

                NumberConversions.ToInt(targetKey),

                serial,

                targetTypeValue,

                ResolveType(type),

                NumberConversions.ToInt(x),

                NumberConversions.ToInt(y),

                NumberConversions.ToInt(z)

            );

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targetbyresource"></a>

[Українська](UO-Commands-29#entry-api-uo-targetbyresource) · [Русский](RU-UO-Commands-29#entry-api-uo-targetbyresource) · [English](EN-UO-Commands-22#entry-api-uo-targetbyresource) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targetbyresource) · [Français](FR-UO-Commands-25#entry-api-uo-targetbyresource) · [Italiano](IT-UO-Commands-24#entry-api-uo-targetbyresource) · [Español](ES-UO-Commands-24#entry-api-uo-targetbyresource) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targetbyresource) · [日本語](JA-UO-Commands-26#entry-api-uo-targetbyresource) · [한국어](KO-UO-Commands-25#entry-api-uo-targetbyresource)

<a name="entry-api-uo-targetbyresource-uotargetbyresource"></a>
## UO.TargetByResource

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-targetbyresource-firme-c"></a>
### Firme C

```csharp
void UO.TargetByResource(object? objID, object? resource);
```

Cerca un oggetto in graphic, prepara un determinato bersaglio e utilizza l'oggetto trovato.

<a name="entry-api-uo-targetbyresource-parametri"></a>
### Parametri

- `objID` — Oggetto seriale/ID: int, stringa numerica/esadecimale o alias stabilito, ad esempio "lasttarget". Questo non è graphic/type. Controllare l'oggetto caricato prima di agire.
- `resource` — Elemento grafico/type da cercare, ResolveType consentito; questo non è il numero del campo risorsa di Pascal API.

<a name="entry-api-uo-targetbyresource-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="entry-api-uo-targetbyresource-comportamento"></a>
### Comportamento

- In questa implementazione, FindType(ResolveType(Resource), -1, 0, -1, true) cerca un elemento. Se trovato != 0, primo bridge.WaitTargetObject(ObjID), poi bridge.UseObject(trovato).
- Non è stato trovato nulla: nulla è installato o utilizzato. Il comando non invia un pacchetto destinazione-risorsa separato; scope=0 seleziona gli oggetti con RootContainer=Player.Serial, inclusi i contenuti/equipaggiamenti dell'inventario; recursive=true viene passato al bridge, ma questo ramo scope0 stesso utilizza RootContainer.

<a name="entry-api-uo-targetbyresource-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-targetbyresource-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.TargetByResource");
UO.TargetByResource("self", "0x0E21");
```

<a name="entry-api-uo-targetbyresource-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cerca un oggetto in graphic, prepara un determinato bersaglio e utilizza l'oggetto trovato.

```csharp
UO.TargetByResource("self", "0x0E21");
```

<a name="entry-api-uo-targetbyresource-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- In questa implementazione, FindType(ResolveType(Resource), -1, 0, -1, true) cerca un elemento. Se trovato != 0, primo bridge.WaitTargetObject(ObjID), poi bridge.UseObject(trovato).

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.TargetByResource("lasttarget", "0x0E21");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targetbyresource-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Non è stato trovato nulla: nulla è installato o utilizzato. Il comando non invia un pacchetto destinazione-risorsa separato; scope=0 seleziona gli oggetti con RootContainer=Player.Serial, inclusi i contenuti/equipaggiamenti dell'inventario; recursive=true viene passato al bridge, ma questo ramo scope0 stesso utilizza RootContainer.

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
        UO.TargetByResource("self", "0x0E21");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targetbyresource-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-targetbyresource-uotargetbyresourceobjid-resource--uotargetbyresourceanyany"></a>
#### `UO.TargetByResource(objID, resource)` — `UO.TargetByResource(Any,Any)`

**Parametri:** `objID` (Any), `resource` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-B#helper-b581b36419b1652e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.FindType`](IT-Runtime-Helpers-0#helper-045e1b40d9b8d484): `bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitTargetObject`](IT-Runtime-Helpers-8#helper-8632242dbf20d835): `bridge.WaitTargetObject(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.UseObject`](IT-Runtime-Helpers-7#helper-712e0fa86f80746d): `bridge.UseObject(found)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "targetbyresource":

                {

                    int found = bridge.FindType(ResolveType(arguments[1]), -1, 0, -1, true);

                    if (found != 0) { bridge.WaitTargetObject(Arg(0)); bridge.UseObject(found); }

                    return InjectionValue.Unit;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targetid"></a>

[Українська](UO-Commands-29#entry-api-uo-targetid) · [Русский](RU-UO-Commands-29#entry-api-uo-targetid) · [English](EN-UO-Commands-22#entry-api-uo-targetid) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targetid) · [Français](FR-UO-Commands-25#entry-api-uo-targetid) · [Italiano](IT-UO-Commands-24#entry-api-uo-targetid) · [Español](ES-UO-Commands-24#entry-api-uo-targetid) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targetid) · [日本語](JA-UO-Commands-26#entry-api-uo-targetid) · [한국어](KO-UO-Commands-25#entry-api-uo-targetid)

<a name="entry-api-uo-targetid-uotargetid"></a>
## UO.TargetID

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-targetid-firme-c"></a>
### Firme C

```csharp
dynamic UO.TargetID();
```

Legge l'ID del cursore di destinazione corrente.

<a name="entry-api-uo-targetid-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-targetid-valore-restituito"></a>
### Valore restituito

int - 32 bit ID del cursore, non serial dell'ultimo oggetto. Se non è presente alcun cursore, viene restituito 0. Se è impostato il bit più significativo, int è negativo; Int2Hex salva i suoi bit. Il reale cursorID=0 e l'ambito locale possono anche dare 0: controlla TargetPresent per l'attività. In questo client, la speciale sostituzione non nulla per il null ID non viene utilizzata.

<a name="entry-api-uo-targetid-comportamento"></a>
### Comportamento

- LastTarget/GetSerial("lasttarget") si riferisce all'oggetto selezionato, TargetID si riferisce alla richiesta di destinazione. Questi valori non possono essere sostituiti tra loro.

<a name="entry-api-uo-targetid-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-targetid-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.TargetID();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-targetid-1-stampa-id-del-cursore-attivo---script-diretto"></a>
#### 1. Stampa ID del cursore attivo - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.
- Int2Hex ti permette di vedere tutti i bit di ID, incluso il bit più significativo.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.Print(UO.Int2Hex(UO.TargetID()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targetid-2-distinguere-tra-due-tipi-id---funzione-script"></a>
#### 2. Distinguere tra due tipi ID - funzione script

**Parametri e flusso di esecuzione:**

- cursore — ID del mirino, object — serial dell'oggetto.
- In TargetToObject, viene passato object, non il cursore.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cursor = UO.TargetID();
    var targetSerial = UO.GetSerial("lasttarget");
    UO.Print("Cursor: " + UO.Int2Hex(cursor));
    UO.Print("Object: " + targetSerial);
    return null;
}
```

<a name="entry-api-uo-targetid-3-controlla-dopo-lattesa---classe-di-script"></a>
#### 3. Controlla dopo l'attesa - Classe di script

**Parametri e flusso di esecuzione:**

- 1000: timeout di attesa in millisecondi.
- Il segno dell'occorrenza è il risultato WaitForTarget; Per questo il segno del cursore non viene controllato.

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
        if (Truth(UO.WaitForTarget(1000)))
        {
            var cursor = UO.TargetID();
            UO.Print("Request: " + UO.Int2Hex(cursor));
        }
        else
        {
            UO.Print("No cursor arrived");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targetid-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-targetid-uotargetid--uotargetid"></a>
#### `UO.TargetID()` — `UO.TargetID()`

**Parametri:** Nessun parametro.

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-6#helper-6111d2cfd43a168b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetTargetCursorId`](IT-Runtime-Helpers-C#helper-c3c0278903ac764d): `bridge.GetTargetCursorId()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "targetid": return new InjectionValue(bridge.GetTargetCursorId());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targettoxyz"></a>

[Українська](UO-Commands-29#entry-api-uo-targettoxyz) · [Русский](RU-UO-Commands-29#entry-api-uo-targettoxyz) · [English](EN-UO-Commands-23#entry-api-uo-targettoxyz) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targettoxyz) · [Français](FR-UO-Commands-25#entry-api-uo-targettoxyz) · [Italiano](IT-UO-Commands-24#entry-api-uo-targettoxyz) · [Español](ES-UO-Commands-24#entry-api-uo-targettoxyz) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targettoxyz) · [日本語](JA-UO-Commands-26#entry-api-uo-targettoxyz) · [한국어](KO-UO-Commands-25#entry-api-uo-targettoxyz)

<a name="entry-api-uo-targettoxyz-uotargettoxyz"></a>
## UO.TargetToXYZ

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-targettoxyz-firme-c"></a>
### Firme C

```csharp
void UO.TargetToXYZ(object? x, object? y, object? z);
```

Risponde immediatamente a un server di destinazione già attivo con le coordinate del riquadro.

<a name="entry-api-uo-targettoxyz-parametri"></a>
### Parametri

- `x` — Coordinata del mondo X sulla mappa corrente, 0..65535. Questo non è un pixel dello schermo o una coordinata Gump.
- `y` — Coordinata Y del mondo sulla mappa corrente, 0..65535.
- `z` - Altezza del punto di gioco, per un bersaglio a rete utilizzare -128..127. Questo non è un pavimento o uno strato di attrezzature.

<a name="entry-api-uo-targettoxyz-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Chiama su una linea separata; non utilizzare come true/false, serial o type. Metadati object? per i moduli compatibili non cambia il risultato effettivo void.

<a name="entry-api-uo-targettoxyz-comportamento"></a>
### Comportamento

- Senza un cursore del server attivo, non fa nulla e non crea una risposta differita. Per la preparazione preliminare, utilizzare WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Il ClientRequest* locale e altri punti di richiamata non vengono elaborati da questo comando.
- Un bersaglio con graphic=0 richiede un mirino; Il mirino dell'oggetto non accetta il terreno.

<a name="entry-api-uo-targettoxyz-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-targettoxyz-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.TargetToXYZ");
UO.TargetToXYZ(1445, 1690, 0);
```

<a name="entry-api-uo-targettoxyz-1-rispondi-a-vista-aperta---sceneggiatura-diretta"></a>
#### 1. Rispondi a vista aperta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- I parametri danno un esempio di punto reale: sostituire le coordinate e graphic con i valori desiderati.
- Non viene aggiunto nulla alla coda dell'ambito futuro.

```csharp
if (Truth(UO.TargetPresent()))
{
    UO.TargetToXYZ(1445, 1690, 0);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targettoxyz-2-prima-attendi-la-vista---funzione-script"></a>
#### 2. Prima attendi la vista - funzione script

**Parametri e flusso di esecuzione:**

- 3000 — attesa massima in millisecondi; L'azione che ha richiesto la vista deve essere eseguita in precedenza.
- Il comando viene chiamato solo dopo la comparsa della vista; l'azione di gioco potrebbe quindi terminare con un guasto del server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.WaitForTarget(3000)))
    {
        UO.TargetToXYZ(1445, 1690, 0);
    }
    else
    {
        UO.Print("Target timeout");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targettoxyz-3-verifica-la-risposta-differita---classe-di-script"></a>
#### 3. Verifica la risposta differita - classe di script

**Parametri e flusso di esecuzione:**

- CancelTarget chiude la vecchia vista e cancella la coda.
- In assenza di un nuovo ambito, la sfida non crea anticipazione. L'output della coda rimane 0 a meno che un altro script non lo abbia modificato.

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
        UO.CancelTarget();
        UO.TargetToXYZ(1445, 1690, 0);
        UO.Print("Queued: " + Convert.ToString(UO.IsWaitTargetActive()));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targettoxyz-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-targettoxyz-uotargettoxyzx-y-z--uotargettoxyzanyanyany"></a>
#### `UO.TargetToXYZ(x, y, z)` — `UO.TargetToXYZ(Any,Any,Any)`

**Parametri:** `x` (Any), `y` (Any), `z` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-8#helper-8c27fea0507cb4b8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TargetToTile`](IT-Runtime-Helpers-7#helper-78aa6e9faffa305f): `bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "targettoxyz":

                    bridge.TargetToTile(0, Arg(0), Arg(1), Arg(2)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-targeting"></a>

[Українська](UO-Commands-29#entry-api-uo-targeting) · [Русский](RU-UO-Commands-29#entry-api-uo-targeting) · [English](EN-UO-Commands-23#entry-api-uo-targeting) · [Deutsch](DE-UO-Commands-24#entry-api-uo-targeting) · [Français](FR-UO-Commands-25#entry-api-uo-targeting) · [Italiano](IT-UO-Commands-24#entry-api-uo-targeting) · [Español](ES-UO-Commands-24#entry-api-uo-targeting) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-targeting) · [日本語](JA-UO-Commands-26#entry-api-uo-targeting) · [한국어](KO-UO-Commands-25#entry-api-uo-targeting)

<a name="entry-api-uo-targeting-uotargeting"></a>
## UO.Targeting

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-targeting-firme-c"></a>
### Firme C

```csharp
int UO.Targeting();
```

Verifica la presenza di un cursore di selezione della destinazione attivo nel client.

<a name="entry-api-uo-targeting-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-targeting-valore-restituito"></a>
### Valore restituito

int 1 - TargetManager.IsTargeting installato; 0 - nessun cursore attivo. Viene presa in considerazione anche la destinazione della richiamata locale. Questo non è serial o lo stato della coda WaitTarget.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-targeting-comportamento"></a>
### Comportamento

- Legge lo stato una volta; non attende la visualizzazione del cursore.
- Per attendere il mirino del server dopo un'azione di gioco, usa WaitForTarget. Per il risultato del locale ClientRequest* - WaitForClientTargetResponse.

<a name="entry-api-uo-targeting-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-targeting-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Targeting();
UO.Print("Targeting: " + Convert.ToString(result));
```

<a name="entry-api-uo-targeting-1-mostra-stato---script-diretto"></a>
#### 1. Mostra stato - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti.
- Viene visualizzato 1 o 0.

```csharp
UO.Print(Convert.ToString(UO.Targeting()));
```

<a name="entry-api-uo-targeting-2-annulla-il-cursore-aperto---funzione-script"></a>
#### 2. Annulla il cursore aperto - funzione script

**Parametri e flusso di esecuzione:**

- La condizione è controllata dal cursore attivo.
- CancelTarget in questo client cancella anche le risposte preparate.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Targeting()))
    {
        UO.CancelTarget();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-targeting-3-dopo-aver-richiesto-unazione-di-gioco---classe-di-scenario"></a>
#### 3. Dopo aver richiesto un'azione di gioco - classe di scenario

**Parametri e flusso di esecuzione:**

- UseSkill richiede la capacità, WaitForTarget attende fino a 3000 ms.
- TargetToObject risponde solo al target del server attivo; Se c'è un timeout, il ramo non viene eseguito.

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
        UO.UseSkill("Anatomy");
        if (Truth(UO.WaitForTarget(3000)))
        {
            if (Truth(UO.Targeting()))
            {
                UO.TargetToObject("self");
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-targeting-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-targeting-uotargeting--uotargeting"></a>
#### `UO.Targeting()` — `UO.Targeting()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.IsTargeting`](IT-Runtime-Helpers-9#helper-9b373f1db195c12b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsTargeting`](IT-Runtime-Helpers-A#helper-a46e9004df627c9d): `bridge.IsTargeting()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int IsTargeting() => bridge.IsTargeting();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-terminate"></a>

[Українська](UO-Commands-29#entry-api-uo-terminate) · [Русский](RU-UO-Commands-29#entry-api-uo-terminate) · [English](EN-UO-Commands-23#entry-api-uo-terminate) · [Deutsch](DE-UO-Commands-24#entry-api-uo-terminate) · [Français](FR-UO-Commands-25#entry-api-uo-terminate) · [Italiano](IT-UO-Commands-24#entry-api-uo-terminate) · [Español](ES-UO-Commands-24#entry-api-uo-terminate) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-terminate) · [日本語](JA-UO-Commands-26#entry-api-uo-terminate) · [한국어](KO-UO-Commands-25#entry-api-uo-terminate)

<a name="entry-api-uo-terminate-uoterminate"></a>
## UO.Terminate

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-terminate-firme-c"></a>
### Firme C

```csharp
void UO.Terminate();
void UO.Terminate(object? subrutineName);
```

<a name="entry-api-uo-terminate-parametri"></a>
### Parametri

- `subrutineName` — Stringa facoltativa. Nessun argomento o una stringa vuota seleziona l’ultimo file avviato; "all" richiede l’annullamento di tutte le esecuzioni. Per i file C# usa una chiave esatta del catalogo, ad esempio `harvest.csx::Main`. Un nome di callback locale come `Harvest` funziona solo dopo la registrazione esplicita con `RegisterRoutine`. Un file ha una sola entrata `Main`; i metodi della classe non diventano automaticamente procedure avviabili separatamente.

<a name="entry-api-uo-terminate-valore-restituito"></a>
### Valore restituito

void: il comando non restituisce un numero e non attende la terminazione del thread di lavoro. Richiede immediatamente la cancellazione. L'esecuzione si ferma al successivo controllo di annullamento; le pause, i punti di interruzione e le attese integrate vengono interrotte. Le azioni del server già inviate prima dell'annullamento non vengono annullate.

<a name="entry-api-uo-terminate-comportamento"></a>
### Comportamento

`UO.FunRunning(name) == 0` può verificarsi anche subito dopo una richiesta di annullamento. Non significa che il callback precedente abbia terminato il blocco `finally`. Un altro `CallSub` o `Exec` con lo stesso nome locale viene ignorato finché il worker precedente non termina davvero.

- UO.Terminate() seleziona le procedure in base all'ordine di esecuzione anziché per nome, riga dell'editor, ora dell'ultima azione o ordine di visualizzazione. Anche una procedura in pausa è considerata in esecuzione.
- Il target locale appartenente a questa corsa viene cancellato e il restante percorso automatico viene annullato. La cancellazione del movimento viene eseguita sul thread del gioco; se il percorso è già stato sostituito da un altro percorso o utente, il precedente proprietario non lo interrompe. I passaggi inviati al server non vengono richiamati.
- Il comando rimane disponibile quando è abilitata l'impostazione per un avvio simultaneo. Una procedura annullata libera spazio solo dopo che il relativo thread di lavoro è stato cancellato; Prima di ciò, il nuovo lancio viene saltato.
- L'arresto per nome annulla anche i corrispondenti avvii in sospeso. Le procedure completate non vengono modificate. Il cliente segnala nello stato l'assenza di un lancio adeguato. Una chiamata bloccata a un plug-in nativo di terze parti che non supporta la cancellazione non può essere interrotta in modo sicuro interrompendo forzatamente il thread.

<a name="entry-api-uo-terminate-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

Per i file C# usa una chiave esatta del catalogo, ad esempio `harvest.csx::Main`. Un nome di callback locale come `Harvest` funziona solo dopo la registrazione esplicita con `RegisterRoutine`. Un file ha una sola entrata `Main`; i metodi della classe non diventano automaticamente procedure avviabili separatamente.

<a name="entry-api-uo-terminate-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

```csharp
UO.Terminate("harvest.csx::Main");
UO.Print("Cancellation requested for harvest.csx::Main");
```

<a name="entry-api-uo-terminate-1-smetti-di-raccogliere-per-nome-lasciando-altre-procedure-script-diretto"></a>
#### 1. Smetti di raccogliere per nome, lasciando altre procedure: script diretto

Questo richiede l’annullamento di `harvest.csx::Main` già in esecuzione. Il messaggio non conferma né la fine del suo blocco `finally` né l’annullamento delle azioni di gioco già eseguite.

```csharp
var procedureName = "harvest.csx::Main";
UO.Terminate(procedureName);
UO.Print("Cancellation requested for harvest.csx::Main");
```

<a name="entry-api-uo-terminate-2-seleziona-principale-solo-da-una-funzione-file-script-specifica"></a>
#### 2. Seleziona Principale solo da una funzione file-script specifica

La chiave esatta `harvest.csx::Main` è diversa da `heal.csx::Main`. Sostituiscila con quella del tuo file caricato. Suffissi arbitrari come `#2` non creano un’altra entrata.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var procedureKey = "harvest.csx::Main";
    UO.Terminate(procedureKey);
    UO.Print("Cancellation requested: " + procedureKey);
    return null;
}
```

<a name="entry-api-uo-terminate-3-modulo-console-compatibile-tramite-exec---classe-script"></a>
#### 3. Modulo console compatibile tramite Exec - classe script

La stringa `terminate harvest.csx::Main` passa la stessa chiave tramite `UO.Exec`. Una chiave contenente spazi deve essere racchiusa tra virgolette nella stringa del comando.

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
        var command = "terminate harvest.csx::Main";
        UO.Exec(command);
        UO.Print("Stop command sent");
        return null;
    }
}
```

<a name="entry-api-uo-terminate-4-interrompi-lultima-esecuzione-quando-lintegrità-è-bassa-script-diretto"></a>
#### 4. Interrompi l'ultima esecuzione quando l'integrità è bassa: script diretto

**Parametri e flusso di esecuzione:**

- Il modulo senza argomenti seleziona l'ultimo script in esecuzione, incluso quello in pausa. Questa è una politica di esempio, non una risposta obbligatoria alla cattiva salute; viene visualizzato un messaggio prima della richiesta di cancellazione.

```csharp
if (UO.GetHP() <= 30)
{
    UO.Print("Low health: requesting cancellation of the most recent run");
    UO.Terminate();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-terminate-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-terminate-uoterminate--uoterminate"></a>
#### `UO.Terminate()` — `UO.Terminate()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Terminate`](IT-Runtime-Helpers-6#helper-66fb45b9e4b6fdd2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](IT-Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate(string.Empty)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Terminate() => bridge.Terminate(string.Empty);
```

<a name="entry-api-uo-terminate-uoterminatesubrutinename--uoterminatestring"></a>
#### `UO.Terminate(subrutineName)` — `UO.Terminate(String)`

**Parametri:** `subrutineName` (String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`ClassicUO.CSharp.CSharpCallbacks.TryInvoke`](IT-Runtime-Helpers-7#helper-7695f77f11e1d761).
- [`InjectionScript.Runtime.InjectionApiUO.Terminate`](IT-Runtime-Helpers-6#helper-6205bb5821527188).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](IT-Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate(subrutineName)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "Terminate" when arguments.Length == 1:
                string routine = Convert.ToString(arguments[0]) ?? "";
                if (Exists(routine)) { Cancel(routine); return true; }
                if (Cancel(routine)) return true;
                return false;
```

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Terminate(string subrutineName) => bridge.Terminate(subrutineName);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-terminateall"></a>

[Українська](UO-Commands-29#entry-api-uo-terminateall) · [Русский](RU-UO-Commands-29#entry-api-uo-terminateall) · [English](EN-UO-Commands-23#entry-api-uo-terminateall) · [Deutsch](DE-UO-Commands-24#entry-api-uo-terminateall) · [Français](FR-UO-Commands-25#entry-api-uo-terminateall) · [Italiano](IT-UO-Commands-24#entry-api-uo-terminateall) · [Español](ES-UO-Commands-24#entry-api-uo-terminateall) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-terminateall) · [日本語](JA-UO-Commands-26#entry-api-uo-terminateall) · [한국어](KO-UO-Commands-25#entry-api-uo-terminateall)

<a name="entry-api-uo-terminateall-uoterminateall"></a>
## UO.TerminateAll

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-terminateall-firme-c"></a>
### Firme C

```csharp
void UO.TerminateAll();
```

<a name="entry-api-uo-terminateall-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-terminateall-valore-restituito"></a>
### Valore restituito

void: nessun risultato. Il comando richiede l'annullamento di tutte le esecuzioni correnti e restituisce il controllo al codice chiamante se non è stato annullato. I thread di lavoro vengono ripuliti dopo l'attivazione dei controlli di annullamento.

<a name="entry-api-uo-terminateall-comportamento"></a>
### Comportamento

- La sintassi esatta è UO.TerminateAll(), senza spazi all'interno del nome e senza argomenti. UO.Terminate("all") è supportato come notazione alternativa compatibile.
- Interrompe le procedure in esecuzione, le procedure sospese manualmente e con punti di interruzione, le attese integrate e le esecuzioni ritardate registrate. Richiamare quando non c'è lavoro è sicuro.
- La rimozione delle attrazioni locali e dei percorsi automatici tiene conto dei loro proprietari. Il percorso rimanente dello script interrotto viene annullato nel thread del gioco; il nuovo percorso dell'utente che lo ha sostituito viene salvato. I pacchetti motion già inviati non verranno annullati.
- Annulla non ripristina le azioni già inviate al server. Il codice del plug-in nativo di terze parti senza supporto per la cancellazione non può essere distrutto in modo sicuro insieme allo streaming. Sono consentiti nuovi avvii espliciti dopo l'esecuzione del comando; quando la casella è abilitata, aspettano che lo spazio si liberi, nel senso che il tentativo viene saltato anziché messo in coda fino al completamento della pulizia.

<a name="entry-api-uo-terminateall-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-terminateall-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.TerminateAll");
UO.TerminateAll();
```

<a name="entry-api-uo-terminateall-1-impedisce-a-tutti-gli-script-di-controllare-allinterno-di-uno-script-funzionante---script-diretto"></a>
#### 1. Impedisce a tutti gli script di controllare all'interno di uno script funzionante - script diretto

**Parametri e flusso di esecuzione:**

- TerminateAll non ha parametri. La condizione UO.Dead() verifica la morte del personaggio prima dell'iterazione successiva.
- Quando la condizione è soddisfatta, sia l'attuale esecuzione principale che quelle rimanenti C# vengono annullate. Il messaggio Print si trova prima dell'arresto perché dopo di esso il codice per questa procedura si interrompe.
- WaitAsync(250) specifica la pausa 250 millisecondi tra i controlli in questo esempio. Il comando stop non modifica la lunghezza delle normali pause dello script.

```csharp
for (int cycle = (int)(1); cycle <= 10; cycle += (int)(1))
{
    if (Truth(UO.Dead()))
    {
        UO.Print("Character is dead: stopping all C# scripts");
        UO.TerminateAll();
    }
    await Delay(250);
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-terminateall-2-modulo-compatibile-con-la-funzione-all-script"></a>
#### 2. Modulo compatibile con la funzione all-script

**Parametri e flusso di esecuzione:**

- Questa notazione alternativa utilizza UO.Terminate con un parametro subrutineName="all". Questo è l'equivalente di UO.TerminateAll().
- La stringa all è un valore speciale, non il nome della procedura che deve essere dichiarata. Anche EmergencyStop viene cancellato.
- Per la chiave di gioco di emergenza, utilizzare il comando a riga singola del primo esempio: la procedura separata EmergencyStop è essa stessa soggetta al divieto di esecuzioni parallele.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print("Stopping all C# scripts");
    UO.Terminate("all");
    return null;
}
```

<a name="entry-api-uo-terminateall-3-arresta-il-funzionamento-generale-se-un-oggetto-richiesto-diventa-non-disponibile---classe-script"></a>
#### 3. Arresta il funzionamento generale se un oggetto richiesto diventa non disponibile - classe script

**Parametri e flusso di esecuzione:**

- GetSerial memorizza serial l'oggetto richiesto, qui il proprio zaino. Exists=0 significa che questo oggetto è attualmente sconosciuto al client.
- TerminateAll viene chiamato senza argomenti solo quando la condizione selezionata viene violata. Questa politica interrompe tutte le procedure, non solo il lavoro su un determinato zaino.
- Innanzitutto viene visualizzato il motivo dell'arresto. Una volta effettuata la richiesta di cancellazione, viene chiusa anche la procedura in corso; non si può contare sull'azione successiva.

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
        var bag = UO.GetSerial("backpack");
        if (Truth(UO.Exists(bag) == 0))
        {
            UO.Print("Required backpack is unavailable: stopping all scripts");
            UO.TerminateAll();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="entry-api-uo-terminateall-4-interrompi-tutto-il-lavoro-dopo-aver-perso-la-connessione-script-diretto"></a>
#### 4. Interrompi tutto il lavoro dopo aver perso la connessione: script diretto

**Parametri e flusso di esecuzione:**

- Se non c'è connessione, tutti gli avvii vengono interrotti. Il comando non restituisce il numero di script annullati e annulla anche l'esecuzione corrente.

```csharp
if (UO.Connected() == 0)
{
    UO.Print("Disconnected: requesting cancellation of every active script");
    UO.TerminateAll();
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-terminateall-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-terminateall-uoterminateall--uoterminateall"></a>
#### `UO.TerminateAll()` — `UO.TerminateAll()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.TerminateAll`](IT-Runtime-Helpers-0#helper-0673761e99013dfe).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Terminate`](IT-Runtime-Helpers-9#helper-95d64ec97c642bfc): `bridge.Terminate("all")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void TerminateAll() => bridge.Terminate("all");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-textclear"></a>

[Українська](UO-Commands-29#entry-api-uo-textclear) · [Русский](RU-UO-Commands-29#entry-api-uo-textclear) · [English](EN-UO-Commands-23#entry-api-uo-textclear) · [Deutsch](DE-UO-Commands-24#entry-api-uo-textclear) · [Français](FR-UO-Commands-25#entry-api-uo-textclear) · [Italiano](IT-UO-Commands-24#entry-api-uo-textclear) · [Español](ES-UO-Commands-24#entry-api-uo-textclear) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-textclear) · [日本語](JA-UO-Commands-27#entry-api-uo-textclear) · [한국어](KO-UO-Commands-25#entry-api-uo-textclear)

<a name="entry-api-uo-textclear-uotextclear"></a>
## UO.TextClear

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-textclear-firme-c"></a>
### Firme C

```csharp
void UO.TextClear();
```

Cancella il buffer della finestra di testo locale.

<a name="entry-api-uo-textclear-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-textclear-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="entry-api-uo-textclear-comportamento"></a>
### Comportamento

- Cancella _textWindow; se la finestra era aperta, la ripropone con un elenco vuoto. Una finestra chiusa rimane chiusa. Il registro del client non viene cancellato.
- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

<a name="entry-api-uo-textclear-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-textclear-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.TextClear");
UO.TextClear();
```

<a name="entry-api-uo-textclear-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cancella il buffer della finestra di testo locale.

```csharp
UO.TextClear();
```

<a name="entry-api-uo-textclear-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Cancella _textWindow; se la finestra era aperta, la ripropone con un elenco vuoto. Una finestra chiusa rimane chiusa. Il registro del client non viene cancellato.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Old line");
    UO.TextClear();
    return null;
}
```

<a name="entry-api-uo-textclear-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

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
        UO.TextClose();
        UO.TextClear();
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-textclear-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-textclear-uotextclear--uotextclear"></a>
#### `UO.TextClear()` — `UO.TextClear()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClear`](IT-Runtime-Helpers-0#helper-009cc8c5e186a5b0).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](IT-Runtime-Helpers-4#helper-488d2e1c9f8a315a): `bridge.TextClear()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void TextClear() => bridge.TextClear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-textclose"></a>

[Українська](UO-Commands-29#entry-api-uo-textclose) · [Русский](RU-UO-Commands-29#entry-api-uo-textclose) · [English](EN-UO-Commands-23#entry-api-uo-textclose) · [Deutsch](DE-UO-Commands-24#entry-api-uo-textclose) · [Français](FR-UO-Commands-25#entry-api-uo-textclose) · [Italiano](IT-UO-Commands-24#entry-api-uo-textclose) · [Español](ES-UO-Commands-24#entry-api-uo-textclose) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-textclose) · [日本語](JA-UO-Commands-27#entry-api-uo-textclose) · [한국어](KO-UO-Commands-25#entry-api-uo-textclose)

<a name="entry-api-uo-textclose-uotextclose"></a>
## UO.TextClose

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-textclose-firme-c"></a>
### Firme C

```csharp
void UO.TextClose();
```

Chiude la finestra di testo locale, salvando il buffer.

<a name="entry-api-uo-textclose-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-textclose-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="entry-api-uo-textclose-comportamento"></a>
### Comportamento

- Imposta _textWindowOpen=false e Elimina l'esistente BadNewbieTextWindowGump. L'elenco _textWindow non viene cancellato; TextOpen mostrerà nuovamente le sue linee.
- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

<a name="entry-api-uo-textclose-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-textclose-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.TextClose");
UO.TextClose();
```

<a name="entry-api-uo-textclose-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Chiude la finestra di testo locale, salvando il buffer.

```csharp
UO.TextClose();
```

<a name="entry-api-uo-textclose-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Imposta _textWindowOpen=false e Elimina l'esistente BadNewbieTextWindowGump. L'elenco _textWindow non viene cancellato; TextOpen mostrerà nuovamente le sue linee.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Retained line");
    UO.TextClose();
    return null;
}
```

<a name="entry-api-uo-textclose-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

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
        UO.TextPrint("Retained line");
        UO.TextClose();
        UO.Wait(250);
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-textclose-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-textclose-uotextclose--uotextclose"></a>
#### `UO.TextClose()` — `UO.TextClose()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClose`](IT-Runtime-Helpers-9#helper-943f68a281f99c3d).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClose`](IT-Runtime-Helpers-C#helper-ca59d5df4fb0f279): `bridge.TextClose()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void TextClose() => bridge.TextClose();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-textopen"></a>

[Українська](UO-Commands-29#entry-api-uo-textopen) · [Русский](RU-UO-Commands-29#entry-api-uo-textopen) · [English](EN-UO-Commands-23#entry-api-uo-textopen) · [Deutsch](DE-UO-Commands-24#entry-api-uo-textopen) · [Français](FR-UO-Commands-25#entry-api-uo-textopen) · [Italiano](IT-UO-Commands-24#entry-api-uo-textopen) · [Español](ES-UO-Commands-24#entry-api-uo-textopen) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-textopen) · [日本語](JA-UO-Commands-27#entry-api-uo-textopen) · [한국어](KO-UO-Commands-25#entry-api-uo-textopen)

<a name="entry-api-uo-textopen-uotextopen"></a>
## UO.TextOpen

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-textopen-firme-c"></a>
### Firme C

```csharp
void UO.TextOpen();
```

Apre una finestra di testo locale.

<a name="entry-api-uo-textopen-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-textopen-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="entry-api-uo-textopen-comportamento"></a>
### Comportamento

- Memorizza _textWindowOpen=true e chiama BadNewbieTextWindowGump.Show con la _textWindow corrente. Il buffer non viene cancellato; alla riapertura vengono visualizzate le righe accumulate.
- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

<a name="entry-api-uo-textopen-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-textopen-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.TextOpen");
UO.TextOpen();
```

<a name="entry-api-uo-textopen-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Apre una finestra di testo locale.

```csharp
UO.TextOpen();
```

<a name="entry-api-uo-textopen-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Memorizza _textWindowOpen=true e chiama BadNewbieTextWindowGump.Show con la _textWindow corrente. Il buffer non viene cancellato; alla riapertura vengono visualizzate le righe accumulate.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Example");
    UO.TextOpen();
    return null;
}
```

<a name="entry-api-uo-textopen-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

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
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-textopen-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-textopen-uotextopen--uotextopen"></a>
#### `UO.TextOpen()` — `UO.TextOpen()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.TextOpen`](IT-Runtime-Helpers-6#helper-68926b02930238ec).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](IT-Runtime-Helpers-1#helper-1a586c0558acf8ce): `bridge.TextOpen()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void TextOpen() => bridge.TextOpen();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-textprint"></a>

[Українська](UO-Commands-29#entry-api-uo-textprint) · [Русский](RU-UO-Commands-29#entry-api-uo-textprint) · [English](EN-UO-Commands-23#entry-api-uo-textprint) · [Deutsch](DE-UO-Commands-24#entry-api-uo-textprint) · [Français](FR-UO-Commands-25#entry-api-uo-textprint) · [Italiano](IT-UO-Commands-24#entry-api-uo-textprint) · [Español](ES-UO-Commands-24#entry-api-uo-textprint) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-textprint) · [日本語](JA-UO-Commands-27#entry-api-uo-textprint) · [한국어](KO-UO-Commands-25#entry-api-uo-textprint)

<a name="entry-api-uo-textprint-uotextprint"></a>
## UO.TextPrint

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-textprint-firme-c"></a>
### Firme C

```csharp
void UO.TextPrint(object? text);
```

Aggiunge una riga a una finestra di testo locale e la apre.

<a name="entry-api-uo-textprint-parametri"></a>
### Parametri

- `text` - Testo fino a ToString; salvato come trasmesso.

<a name="entry-api-uo-textprint-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="entry-api-uo-textprint-comportamento"></a>
### Comportamento

- Al limite, MaxTextWindowLines=2000 rimuove le vecchie righe, quindi aggiunge testo o una riga vuota, imposta _textWindowOpen=true e mostra la finestra. Questo non è UO.Print nel registro e non è un discorso al server.
- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

<a name="entry-api-uo-textprint-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-textprint-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.TextPrint");
UO.TextPrint("Example");
```

<a name="entry-api-uo-textprint-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Aggiunge una riga a una finestra di testo locale e la apre.

```csharp
UO.TextPrint("Example");
```

<a name="entry-api-uo-textprint-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Al limite, MaxTextWindowLines=2000 rimuove le vecchie righe, quindi aggiunge testo o una riga vuota, imposta _textWindowOpen=true e mostra la finestra. Questo non è UO.Print nel registro e non è un discorso al server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Line 1";
    UO.TextPrint(message);
    UO.TextPrint("Line 2");
    return null;
}
```

<a name="entry-api-uo-textprint-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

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
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-textprint-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-textprint-uotextprinttext--uotextprintstring"></a>
#### `UO.TextPrint(text)` — `UO.TextPrint(String)`

**Parametri:** `text` (String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.TextPrint`](IT-Runtime-Helpers-C#helper-c869807c1683b0ea).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](IT-Runtime-Helpers-7#helper-7ea4efb7a9a3052c): `bridge.TextPrint(text)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text) => bridge.TextPrint(text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-ticksdead"></a>

[Українська](UO-Commands-29#entry-api-uo-ticksdead) · [Русский](RU-UO-Commands-29#entry-api-uo-ticksdead) · [English](EN-UO-Commands-23#entry-api-uo-ticksdead) · [Deutsch](DE-UO-Commands-24#entry-api-uo-ticksdead) · [Français](FR-UO-Commands-25#entry-api-uo-ticksdead) · [Italiano](IT-UO-Commands-24#entry-api-uo-ticksdead) · [Español](ES-UO-Commands-24#entry-api-uo-ticksdead) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-ticksdead) · [日本語](JA-UO-Commands-27#entry-api-uo-ticksdead) · [한국어](KO-UO-Commands-25#entry-api-uo-ticksdead)

<a name="entry-api-uo-ticksdead-uoticksdead"></a>
## UO.TicksDead

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-ticksdead-firme-c"></a>
### Firme C

```csharp
int UO.TicksDead();
```

Legge o segnala una morte notata per la prima volta.

<a name="entry-api-uo-ticksdead-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-ticksdead-valore-restituito"></a>
### Valore restituito

int — UO.Timer in decimi di secondo dall'inizio del runtime, inizialmente 0. Non il numero di morti e non la durata della morte.

<a name="entry-api-uo-ticksdead-comportamento"></a>
### Comportamento

- Ad ogni chiamata, se bridge.Dead()!=0 e ticksDead==0, salva Timer(). Altrimenti restituisce il precedente ticksDead. Dopo il risveglio, il campo non viene ripristinato con questo metodo.
- Questo è il segno della prima chiamata TicksDead al momento della morte osservata, non l'ora esatta dell'evento del server. Nel primo decimo di secondo il valore di 0 può essere ripristinato.

<a name="entry-api-uo-ticksdead-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-ticksdead-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.TicksDead();
UO.Print("TicksDead: " + Convert.ToString(result));
```

<a name="entry-api-uo-ticksdead-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Legge o segnala una morte notata per la prima volta.

```csharp
UO.Print(UO.TicksDead());
```

<a name="entry-api-uo-ticksdead-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Ad ogni chiamata, se bridge.Dead()!=0 e ticksDead==0, salva Timer(). Altrimenti restituisce il precedente ticksDead. Dopo il risveglio, il campo non viene ripristinato con questo metodo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsDead()))
    {
        var stamp = UO.TicksDead();
        UO.Print(UO.Timer() - stamp);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-ticksdead-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Questo è il segno della prima chiamata TicksDead al momento della morte osservata, non l'ora esatta dell'evento del server. Nel primo decimo di secondo il valore di 0 può essere ripristinato.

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
        var before = UO.TicksDead();
        UO.Wait(500);
        UO.Print(before = UO.TicksDead());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-ticksdead-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-ticksdead-uoticksdead--uoticksdead"></a>
#### `UO.TicksDead()` — `UO.TicksDead()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksDead`](IT-Runtime-Helpers-4#helper-41d6f60b1ca1b7a9).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Dead`](IT-Runtime-Helpers-C#helper-c9210c4308db32c5): `bridge.Dead()`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](IT-Runtime-Helpers-D#helper-da88028ce0608a94): `Timer()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int TicksDead()

        {

            if (bridge.Dead() != 0 && ticksDead == 0)

                ticksDead = Timer();

            return ticksDead;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tickstarget"></a>

[Українська](UO-Commands-29#entry-api-uo-tickstarget) · [Русский](RU-UO-Commands-29#entry-api-uo-tickstarget) · [English](EN-UO-Commands-23#entry-api-uo-tickstarget) · [Deutsch](DE-UO-Commands-24#entry-api-uo-tickstarget) · [Français](FR-UO-Commands-25#entry-api-uo-tickstarget) · [Italiano](IT-UO-Commands-24#entry-api-uo-tickstarget) · [Español](ES-UO-Commands-24#entry-api-uo-tickstarget) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tickstarget) · [日本語](JA-UO-Commands-27#entry-api-uo-tickstarget) · [한국어](KO-UO-Commands-25#entry-api-uo-tickstarget)

<a name="entry-api-uo-tickstarget-uotickstarget"></a>
## UO.TicksTarget

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-tickstarget-firme-c"></a>
### Firme C

```csharp
int UO.TicksTarget();
```

Legge l'ultimo timestamp di provisioning del target tramite WaitTargetObject/WaitTargetTile e le relative shell chiamanti.

<a name="entry-api-uo-tickstarget-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-tickstarget-valore-restituito"></a>
### Valore restituito

int — il valore di UO.Timer al momento della preparazione, in decimi di secondo dall'inizio del runtime. Prima del primo allenamento di questo tipo - 0. Questo è un segno, non una durata di attesa, non un millisecondo e non un obiettivo ID.

<a name="entry-api-uo-tickstarget-comportamento"></a>
### Comportamento

- Immediato TargetToObject/TargetToTile/TargetToXYZ non prepara la coda e non aggiorna questo contrassegno.
- Alcuni comandi di ricerca inseriscono la risposta direttamente attraverso il bridge; TicksTarget non è l'ora universale di qualsiasi modifica del target.

<a name="entry-api-uo-tickstarget-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-tickstarget-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.TicksTarget();
UO.Print("TicksTarget: " + Convert.ToString(result));
```

<a name="entry-api-uo-tickstarget-1-ricorda-il-momento-della-preparazione-sceneggiatura-diretta"></a>
#### 1. Ricorda il momento della preparazione: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Non ci sono argomenti; WaitTargetSelf aggiorna la quota.
- il timbro si misura in decimi di secondo.

```csharp
UO.WaitTargetSelf();
var stamp = UO.TicksTarget();
UO.Print(Convert.ToString(stamp));
UO.CancelWaitTarget();
```

<a name="entry-api-uo-tickstarget-2-calcola-il-tempo-trascorso---funzione-script"></a>
#### 2. Calcola il tempo trascorso - Funzione script

**Parametri e flusso di esecuzione:**

- UO.Wait=250 millisecondi.
- A causa della natura discreta del voto, il tempo trascorso è solitamente 2 o 3 anziché 250.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObject("self");
    await Delay(250);
    var elapsed = UO.Timer() - UO.TicksTarget();
    UO.Print("Tenths: " + Convert.ToString(elapsed));
    UO.CancelWaitTarget();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-tickstarget-3-garantire-lo-stesso-tempo-per-la-classe-numerica-serial---scenario"></a>
#### 3. Garantire lo stesso tempo per la classe numerica serial - scenario

**Parametri e flusso di esecuzione:**

- selfId - int serial del tuo personaggio.
- La forma numerica aggiorna il segno come la forma stringa; TicksTarget non ha parametri.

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
        var selfId = UO.Hex2Int(UO.GetSerial("self"));
        UO.WaitTargetObject(selfId);
        UO.Print(Convert.ToString(UO.TicksTarget()));
        UO.CancelWaitTarget();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tickstarget-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-tickstarget-uotickstarget--uotickstarget"></a>
#### `UO.TicksTarget()` — `UO.TicksTarget()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.TicksTarget`](IT-Runtime-Helpers-1#helper-1b7ec99ebaac6a6e).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int TicksTarget() => ticksTarget;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-time"></a>

[Українська](UO-Commands-29#entry-api-uo-time) · [Русский](RU-UO-Commands-30#entry-api-uo-time) · [English](EN-UO-Commands-23#entry-api-uo-time) · [Deutsch](DE-UO-Commands-24#entry-api-uo-time) · [Français](FR-UO-Commands-25#entry-api-uo-time) · [Italiano](IT-UO-Commands-24#entry-api-uo-time) · [Español](ES-UO-Commands-24#entry-api-uo-time) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-time) · [日本語](JA-UO-Commands-27#entry-api-uo-time) · [한국어](KO-UO-Commands-25#entry-api-uo-time)

<a name="entry-api-uo-time-uotime"></a>
## UO.Time

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-time-firme-c"></a>
### Firme C

```csharp
int UO.Time();
```

Legge l'ora locale del giorno del computer utilizzando il numero HHMMSS. Comodo per selezionare il tempo di funzionamento consentito, non per misurare la durata.

<a name="entry-api-uo-time-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-time-valore-restituito"></a>
### Valore restituito

int HHMMSS, 0..235959 con minuti e secondi validi. 07:29:35 -> 72935; mezzanotte -> 0. Zero è un tempo valido, non un errore o un flag logico false.

<a name="entry-api-uo-time-comportamento"></a>
### Comportamento

- Non ci sono parametri, né moduli con argomenti. Le parentesi vuote leggono solo l'ora: la chiamata non attende, non avvia un timer o non invia pacchetti al gioco.
- RealTimeSource.Ora si legge DateTime.Ora: la data/ora locale del computer, non UTC, non l'ora dello shard e non l'orologio del gioco. Il fuso orario, l'ora legale e il cambio manuale dell'orologio influiscono sui risultati. Ogni chiamata cattura un momento diverso.
- Gli zeri iniziali non vengono conservati, così come i millisecondi non vengono conservati. Numericamente, 13:00:00 meno 12:59:59 dà 4041, anche se è passato un secondo. A mezzanotte il valore torna a zero.
- Non sottrarre i codici del calendario per calcolare il ritardo. Usa Timer() e due segni di una corsa. L'orologio del calendario potrebbe tornare indietro.

<a name="entry-api-uo-time-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-time-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Time();
UO.Print("Time: " + Convert.ToString(result));
```

<a name="entry-api-uo-time-1-mostra-campi-temporali-individuali---script-diretto"></a>
#### 1. Mostra campi temporali individuali - script diretto

**Parametri e flusso di esecuzione:**

- il timbro viene letto una volta per non mescolare secondi diversi. Int(timbro/10000) — ore; Int(timbro/100) MOD 100 — minuti; MOD 100 – secondi. Una stringa semplice non riempie i campi con zeri.

```csharp
var stamp = UO.Time();
var hour = stamp / 10000;
var minute = stamp / 100 % 100;
var second = stamp % 100;
UO.Print(Convert.ToString(hour) + ":" + Convert.ToString(minute) + ":" + Convert.ToString(second));
```

<a name="entry-api-uo-time-2-consenti-serie-solo-nella-fascia-oraria-serale---funzione-script"></a>
#### 2. Consenti serie solo nella fascia oraria serale - funzione script

**Parametri e flusso di esecuzione:**

- 180000 - 18:00:00 compreso; 220000 - 22:00:00 non compreso. Un controllo decide se continuare Main. Il palinsesto non è registrato e la serie non si avvia automaticamente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var stamp = UO.Time();
    if (Truth(stamp >= 180000) && Truth(stamp < 220000))
    {
        UO.Print("Evening batch permitted by local schedule");
    }
    else
    {
        UO.Print("Outside the local schedule");
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-time-3-considera-lintervallo-dopo-la-mezzanotte-lezione-di-scenario"></a>
#### 3. Considera l'intervallo dopo la mezzanotte: lezione di scenario

**Parametri e flusso di esecuzione:**

- ClockInWindow(timbro,primo,ultimo) accetta HHMMSS valido. 230000..20000 significa da 23:00 compreso a 02:00 non compreso: OR tiene conto della mezzanotte. Confini uguali significano intervallo vuoto. Durante il periodo tranquillo, Main finisce; La funzione è data nella sua interezza.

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
        if (Truth(ClockInWindow(UO.Time(), 230000, 20000)))
        {
            UO.Print("Local quiet period; do not start a new batch");
            return null;
        }

        UO.Print("Outside the local quiet period");
        return null;
    }

    dynamic ClockInWindow(dynamic stamp, dynamic first, dynamic last)
    {
        if (Truth(first == last))
        {
            return false;
        }

        if (Truth(first < last))
        {
            return Truth(stamp >= first) && Truth(stamp < last);
        }

        return Truth(stamp >= first) || Truth(stamp < last);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-time-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-time-uotime--uotime"></a>
#### `UO.Time()` — `UO.Time()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Time`](IT-Runtime-Helpers-A#helper-ae980b23d1c98929).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Time()

        {

            var now = timeSource.Now;

            return now.Hour * 10000 + now.Minute * 100 + now.Second;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-timer"></a>

[Українська](UO-Commands-29#entry-api-uo-timer) · [Русский](RU-UO-Commands-30#entry-api-uo-timer) · [English](EN-UO-Commands-23#entry-api-uo-timer) · [Deutsch](DE-UO-Commands-24#entry-api-uo-timer) · [Français](FR-UO-Commands-25#entry-api-uo-timer) · [Italiano](IT-UO-Commands-24#entry-api-uo-timer) · [Español](ES-UO-Commands-24#entry-api-uo-timer) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-timer) · [日本語](JA-UO-Commands-27#entry-api-uo-timer) · [한국어](KO-UO-Commands-25#entry-api-uo-timer)

<a name="entry-api-uo-timer-uotimer"></a>
## UO.Timer

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-timer-firme-c"></a>
### Firme C

```csharp
int UO.Timer();
```

Legge il tempo di esecuzione del runtime corrente in decimi di secondo. Adatto per i tuoi ritardi e segni di azione.

<a name="entry-api-uo-timer-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-timer-valore-restituito"></a>
### Valore restituito

int 0..2147483647; l'unità è 100 ms. A 399 ms verrà restituito 3. Questa è la lettura dell'orologio, non true/false e non la ricarica rimanente.

<a name="entry-api-uo-timer-comportamento"></a>
### Comportamento

- Non ci sono parametri, né moduli con argomenti. Le parentesi vuote leggono solo l'ora: la chiamata non attende, non avvia un timer o non invia pacchetti al gioco.
- L'origine appartiene a questa istanza di runtime. Una nuova procedura in esecuzione può ricevere un nuovo orologio; Non è possibile confrontare valori di esecuzioni diverse o memorizzarli come data assoluta. Durante UO.Wait e una pausa dello script, il tempo reale continua a ticchettare.
- La parte frazionaria dei decimi viene scartata. Dopo circa 2485.5 giorni il numero raggiunge 2147483647 e rimane lì senza traboccare.
- Questo è il tuo ritardo, non il raffreddamento del server di un'abilità/incantesimo o una conferma di successo. Il comando non ti consente di aggirare le restrizioni del server su movimento, incantesimi o script.

<a name="entry-api-uo-timer-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-timer-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Timer();
UO.Print("Timer: " + Convert.ToString(result));
```

<a name="entry-api-uo-timer-1-misurare-la-durata-di-unoperazione---script-diretto"></a>
#### 1. Misurare la durata di un'operazione - script diretto

**Parametri e flusso di esecuzione:**

- WaitAsync(250) richiede 250 ms; il ritardo effettivo potrebbe essere più lungo. La differenza tra i due voti viene divisa per 10.0 per ottenere i secondi. Passo di indicazione UO.Timer - 100 ms.

```csharp
var started = UO.Timer();
await Delay(250);
var elapsed = UO.Timer() - started;
var seconds = elapsed / 10.0;
UO.Print("Elapsed seconds: " + Convert.ToString(seconds));

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-timer-2-limita-a-tre-secondi-lattesa-per-un-mirino-già-richiesto---funzione-script"></a>
#### 2. Limita a tre secondi l'attesa per un mirino già richiesto - funzione script

**Parametri e flusso di esecuzione:**

- Il limite 30 è dato in unità di questa funzione. UO.Wait(50) releases execution between checks. UO.Targeting reads the presence of a sight; example does not cast or target. If the sight does not appear, the cycle ends.
- Un ulteriore controllo del limite superiore pone fine all'attesa anche se il contatore si è fermato al limite int. Lo stato dell'oscilloscopio viene letto ripetutamente e può cambiare tra una lettura e l'altra.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var started = UO.Timer();
    while (Truth(UO.Timer() - started < 30) && !(Truth(UO.Targeting())))
    {
        if (Truth(UO.Timer() >= 2147483647))
        {
            break;
        }

        await Delay(50);
    }

    if (Truth(UO.Targeting()))
    {
        UO.Print("Target cursor available");
    }
    else
    {
        UO.Print("Target wait ended");
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-timer-3-funzione-intervallo-tentativi-personalizzato---classe-script"></a>
#### 3. Funzione intervallo tentativi personalizzato - Classe script

**Parametri e flusso di esecuzione:**

- IntervalPassed(iniziato,corrente,intervallo) è completamente definito in Main. interval=5 — mezzo secondo in unità di questo orologio. L'intervallo negativo, l'inversione e int sul limite superiore danno false; raggiungendo esattamente l'intervallo si ottiene true.
- Questo è il tuo ritardo, non il raffreddamento del server di un'abilità/incantesimo o una conferma di successo. Il comando non ti consente di aggirare le restrizioni del server su movimento, incantesimi o script.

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
        var started = UO.Timer();
        await Delay(500);
        var ready = IntervalPassed(started, UO.Timer(), 5);
        if (Truth(ready))
        {
            UO.Print("Local retry interval passed");
        }

        return null;
    }

    dynamic IntervalPassed(dynamic started, dynamic current, dynamic interval)
    {
        if (Truth(interval < 0) || Truth(current < started))
        {
            return false;
        }

        if (Truth(current >= 2147483647))
        {
            return false;
        }

        return current - started >= interval;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-timer-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-timer-uotimer--uotimer"></a>
#### `UO.Timer()` — `UO.Timer()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](IT-Runtime-Helpers-D#helper-da88028ce0608a94).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Timer() => (int)Math.Max(0d, Math.Min(int.MaxValue, timeSource.SinceStart.TotalMilliseconds / 100d));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-togglefly"></a>

[Українська](UO-Commands-29#entry-api-uo-togglefly) · [Русский](RU-UO-Commands-30#entry-api-uo-togglefly) · [English](EN-UO-Commands-23#entry-api-uo-togglefly) · [Deutsch](DE-UO-Commands-24#entry-api-uo-togglefly) · [Français](FR-UO-Commands-25#entry-api-uo-togglefly) · [Italiano](IT-UO-Commands-24#entry-api-uo-togglefly) · [Español](ES-UO-Commands-24#entry-api-uo-togglefly) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-togglefly) · [日本語](JA-UO-Commands-27#entry-api-uo-togglefly) · [한국어](KO-UO-Commands-25#entry-api-uo-togglefly)

<a name="entry-api-uo-togglefly-uotogglefly"></a>
## UO.ToggleFly

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-togglefly-firme-c"></a>
### Firme C

```csharp
void UO.ToggleFly();
```

Richiede di cambiare il volo del proprio Gargoyle: da terra a volo, da volo a terra. Questa è un'azione e UO.Flying() controlla solo lo stato. Il comando sarà utile prima di un percorso che richiede una determinata modalità.

<a name="entry-api-uo-togglefly-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-togglefly-valore-restituito"></a>
### Valore restituito

void - nessun valore. Questa non è true/false o la conferma del server. Controllare il risultato effettivo tramite UO.Flying() dopo aver elaborato la risposta del server.

<a name="entry-api-uo-togglefly-comportamento"></a>
### Comportamento

- L'unica forma è UO.ToggleFly(), senza ID, coordinate e parametro true/false. Si riferisce al tuo personaggio; il volo di un altro mobile non può essere modificato.
- Invia una richiesta 0xBF con un sottocomando 0x0032. La chiamata in sé non controlla la razza, la versione del protocollo, le autorizzazioni del server o la modalità corrente; sceglilo per il tuo Gargoyle su un server abilitato al volo.
- Il server potrebbe non funzionare e l'aggiornamento dello stato arriverà successivamente. Non chiamare ToggleFly in un ciclo di attesa: richiamare nuovamente potrebbe annullare il passaggio precedente. Invia una richiesta e leggi Flying fino al timeout.
- L'altitudine Z e il segno di volo sono dati diversi. UO.Flying() restituisce int 1/true o 0/false; false è possibile anche se non è presente alcun carattere o il vecchio protocollo.

<a name="entry-api-uo-togglefly-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-togglefly-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.ToggleFly");
UO.ToggleFly();
```

<a name="entry-api-uo-togglefly-1-abilita-il-volo-se-necessario-e-controlla-il-risultato-script-diretto"></a>
#### 1. Abilita il volo se necessario e controlla il risultato: script diretto

**Parametri e flusso di esecuzione:**

- L'esempio è per il tuo Gargoyle su un server che supporta il volo. EnsureFlight(timeoutMs) restituisce 1/true se si osserva il volo, altrimenti 0/false. 2000 — limite di attesa in millisecondi; controlla ogni 50 ms. Se stai già volando, ToggleFly non viene chiamato. Viene inviata al massimo una richiesta, poi viene controllato lo stato della risposta. La pausa dello script/il ritardo della pianificazione può aumentare il tempo reale.

```csharp
if (Truth(await EnsureFlight(2000)))
{
    UO.Print("Flight confirmed; ready for the next stage");
}
else
{
    UO.Print("Flight not confirmed; route was not started");
}

async Task<dynamic> EnsureFlight(dynamic timeoutMs)
{
    if (!(Truth(UO.Connected())) || Truth(UO.Dead()))
    {
        return false;
    }
    if (Truth(UO.Flying()))
    {
        return true;
    }
    UO.ToggleFly();
    var waited = 0;
    while (Truth(waited < timeoutMs))
    {
        if (!(Truth(UO.Connected())))
        {
            return false;
        }
        if (Truth(UO.Flying()))
        {
            return true;
        }
        await Delay(50);
        waited += 50;
    }
    return UO.Flying();
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-togglefly-2-richiedi-limbarco-solo-durante-il-volo---funzione-script"></a>
#### 2. Richiedi l'imbarco solo durante il volo - funzione script

**Parametri e flusso di esecuzione:**

- Fino a 40 attende 50 ms, solo una richiesta. Il controllo Connected impedisce che l'arresto venga accettato come atterraggio riuscito. Mettere in pausa lo script può aumentare il tempo effettivo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Flying()))
    {
        UO.ToggleFly();
        var checks = 0;
        while (Truth(UO.Connected()) && Truth(UO.Flying()) && Truth(checks < 40))
        {
            await Delay(50);
            checks += 1;
        }

        if (Truth(UO.Connected()) && !(Truth(UO.Flying())))
        {
            UO.Print("Landing state observed");
        }
        else
        {
            UO.Print("Landing not confirmed");
        }
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-togglefly-3-comando-di-attivazionedisattivazione-manuale-per-tasto-di-scelta-rapida---classe-di-script"></a>
#### 3. Comando di attivazione/disattivazione manuale per tasto di scelta rapida - Classe di script

**Parametri e flusso di esecuzione:**

- Assegna Main a un tasto per una richiesta di commutazione. Questo non è EnsureFlight: premendo nuovamente durante l'atterraggio delle richieste di volo. Una ripetizione chiave o due script paralleli possono inviare più richieste; nessun limitatore è installato qui.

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
        if (Truth(UO.Connected()) && !(Truth(UO.Dead())))
        {
            UO.ToggleFly();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-togglefly-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-togglefly-uotogglefly--uotogglefly"></a>
#### `UO.ToggleFly()` — `UO.ToggleFly()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-2#helper-2e386a3a55928f91).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ToggleFly`](IT-Runtime-Helpers-B#helper-b22f68177b160b13): `bridge.ToggleFly()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "togglefly": bridge.ToggleFly(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-track"></a>

[Українська](UO-Commands-29#entry-api-uo-track) · [Русский](RU-UO-Commands-30#entry-api-uo-track) · [English](EN-UO-Commands-23#entry-api-uo-track) · [Deutsch](DE-UO-Commands-24#entry-api-uo-track) · [Français](FR-UO-Commands-25#entry-api-uo-track) · [Italiano](IT-UO-Commands-24#entry-api-uo-track) · [Español](ES-UO-Commands-24#entry-api-uo-track) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-track) · [日本語](JA-UO-Commands-27#entry-api-uo-track) · [한국어](KO-UO-Commands-25#entry-api-uo-track)

<a name="entry-api-uo-track-uotrack"></a>
## UO.Track

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-track-firme-c"></a>
### Firme C

```csharp
void UO.Track();
void UO.Track(object? flag);
void UO.Track(object? flagRaw, object? x, object? y);
```

Crea o rimuove una freccia locale alle coordinate. Aiuta a segnare il luogo del ritorno. Non attiva l'abilità Tracciamento, non cerca creature e non muove il personaggio.

<a name="entry-api-uo-track-parametri"></a>
### Parametri

- `flag` — 0 — rimuove la freccia locale; qualsiasi altro intero - spettacolo. UO.Track() e UO.Track(1) posizionalo nell'attuale X/Y del personaggio. UO.Track(1, x, y) lo posiziona nel punto indicato; UO.Track(0, x, y) ignora le coordinate. Il modulo a due parametri non è incluso nel API registrato.
- `flagRaw` — 0 — rimuove la freccia locale; qualsiasi altro intero - spettacolo. UO.Track() e UO.Track(1) posizionalo nell'attuale X/Y del personaggio. UO.Track(1, x, y) lo posiziona nel punto indicato; UO.Track(0, x, y) ignora le coordinate. Il modulo a due parametri non è incluso nel API registrato.
- `x` - Coordinate della cella sulla mappa corrente, non pixel della finestra. Z e numero della carta non sono accettati. Seleziona un punto esistente sulla tua mappa; la squadra non controlla il terreno, traccia un percorso o segue un bersaglio in movimento.
- `y` - Coordinate della cella sulla mappa corrente, non pixel della finestra. Z e numero della carta non sono accettati. Seleziona un punto esistente sulla tua mappa; la squadra non controlla il terreno, traccia un percorso o segue un bersaglio in movimento.

<a name="entry-api-uo-track-valore-restituito"></a>
### Valore restituito

void - nessun valore; il comando non restituisce il successo della mossa o bool. Viene modificato solo il token locale.

<a name="entry-api-uo-track-comportamento"></a>
### Comportamento

- Il server e le frecce locali vengono archiviate separatamente. Track(0) non rimuove la freccia del server. Senza grafica, il marcatore viene salvato e appare all'apertura della finestra. La chiusura della finestra di gioco non rimuove i segnalini; interrompere la connessione li cancella. Il server può spostare o rimuovere la sua freccia. Le coordinate non dimostrano che l’obiettivo è raggiungibile.
- Coordinate della cella sulla mappa corrente, non pixel della finestra. Z e numero della carta non sono accettati. Seleziona un punto esistente sulla tua mappa; la squadra non controlla il terreno, traccia un percorso o segue un bersaglio in movimento.
- 0 — rimuove la freccia locale; qualsiasi altro intero - spettacolo. UO.Track() e UO.Track(1) posizionalo nell'attuale X/Y del personaggio. UO.Track(1, x, y) lo posiziona nel punto indicato; UO.Track(0, x, y) ignora le coordinate. Il modulo a due parametri non è incluso nel API registrato.

<a name="entry-api-uo-track-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-track-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Track");
UO.Track();
```

<a name="entry-api-uo-track-1-applicazione-diretta---sceneggiatura-diretta"></a>
#### 1. Applicazione diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- UO.Track() ricorda il punto attuale: dopo essere usciti, la freccia punta indietro. Il punto non viene aggiornato automaticamente dopo il carattere.

```csharp
UO.Track();
```

<a name="entry-api-uo-track-2-condizioni-del-gioco---funzione-scenario"></a>
#### 2. Condizioni del gioco - funzione scenario

**Parametri e flusso di esecuzione:**

- Mostra una freccia locale verso 1450,1690 sulla mappa corrente. Se sei già all'interno di un quadrato, Track(0) lo rimuove. Sostituisci le tue coordinate.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var x = 1450;
    var y = 1690;
    UO.Track(1, x, y);
    if (Truth(UO.GetDistance(x, y) <= 1))
    {
        UO.Track(0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-track-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- La funzione MarkIfDistant utilizza gli stessi X/Y e la stessa distanza: se il bersaglio è più lontano di due celle, inserisce una freccia, altrimenti la rimuove. L'intera funzione è mostrata di seguito; non c'è movimento o aspettativa di realizzazione qui.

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
        MarkIfDistant(1450, 1690);
        return null;
    }

    void MarkIfDistant(dynamic x, dynamic y)
    {
        if (Truth(UO.GetDistance(x, y) > 2))
        {
            UO.Track(1, x, y);
        }
        else
        {
            UO.Track(0);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-track-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-track-uotrack--uotrack"></a>
#### `UO.Track()` — `UO.Track()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](IT-Runtime-Helpers-C#helper-cfd336780e1cc50d).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](IT-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(1, GetX(), GetY())`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](IT-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](IT-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Track() => Track(1, GetX(), GetY());
```

<a name="entry-api-uo-track-uotrackflag--uotrackany"></a>
#### `UO.Track(flag)` — `UO.Track(Any)`

**Parametri:** `flag` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](IT-Runtime-Helpers-6#helper-6cbc3862ce739a06).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](IT-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(NumberConversions.ToInt(flag), GetX(), GetY())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(flag)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetX`](IT-Runtime-Helpers-3#helper-387ce7e60dc28bc5): `GetX()`.
- [`InjectionScript.Runtime.InjectionApiUO.GetY`](IT-Runtime-Helpers-2#helper-20df63e0a5a77e91): `GetY()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flag) => Track(NumberConversions.ToInt(flag), GetX(), GetY());
```

<a name="entry-api-uo-track-uotrackflagraw-x-y--uotrackanyanyany"></a>
#### `UO.Track(flagRaw, x, y)` — `UO.Track(Any,Any,Any)`

**Parametri:** `flagRaw` (Any), `x` (Any), `y` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Track`](IT-Runtime-Helpers-8#helper-8d9d6e46aa94a6d8).
- [`InjectionScript.Runtime.InjectionApiUO.Track`](IT-Runtime-Helpers-5#helper-51a1670bee6192d4): `Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(flagRaw)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Track(InjectionValue flagRaw, InjectionValue x, InjectionValue y)

            => Track(NumberConversions.ToInt(flagRaw), NumberConversions.ToInt(x), NumberConversions.ToInt(y));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradecheck"></a>

[Українська](UO-Commands-30#entry-api-uo-tradecheck) · [Русский](RU-UO-Commands-30#entry-api-uo-tradecheck) · [English](EN-UO-Commands-23#entry-api-uo-tradecheck) · [Deutsch](DE-UO-Commands-24#entry-api-uo-tradecheck) · [Français](FR-UO-Commands-25#entry-api-uo-tradecheck) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradecheck) · [Español](ES-UO-Commands-24#entry-api-uo-tradecheck) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradecheck) · [日本語](JA-UO-Commands-27#entry-api-uo-tradecheck) · [한국어](KO-UO-Commands-25#entry-api-uo-tradecheck)

<a name="entry-api-uo-tradecheck-uotradecheck"></a>
## UO.TradeCheck

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-tradecheck-firme-c"></a>
### Firme C

```csharp
int UO.TradeCheck(object? windowIndex);
dynamic UO.TradeCheck(object? tradeNum, object? num);
int UO.TradeCheck(object? windowIndex, object? checkbox, object? stateValue);
```

Legge i flag di consenso; il modulo a tre parametri modifica anche la propria casella di controllo.

<a name="entry-api-uo-tradecheck-parametri"></a>
### Parametri

- `windowIndex` — Numero intero: indice della finestra corrente da 0 a TradeCount()-1. Un indice negativo o mancante produce un risultato vuoto. Questo non è serial.
- `tradeNum` — Numero intero: indice della finestra corrente da 0 a TradeCount()-1. Un indice negativo o mancante produce un risultato vuoto. Questo non è serial.
- `num` - Solo forma a due parametri: 1 - bandiera propria, 2 - bandiera del partner; altri significati danno 0. TradeNum qui inizia con 0.
- `checkbox` — Solo forma a tre parametri: 0 — la tua bandiera, 1 — quella del tuo partner. La bandiera di qualcun altro viene solo letta; un altro significato è dato da 0.
- `stateValue` — Solo con checkbox=0: 0/false rimuove il consenso, qualsiasi numero diverso da zero/true lo include. Se checkbox=1 il valore viene ignorato.

<a name="entry-api-uo-tradecheck-valore-restituito"></a>
### Valore restituito

int: 1 (condizione soddisfatta) - la casella di controllo selezionata è selezionata; 0 (condizione non soddisfatta) - rimossa, manca la finestra o il lato è errato. Il modulo di registrazione restituisce lo stato anziché l'indicazione di una transazione andata a buon fine: deselezionando la casella di controllo si restituisce 0.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-tradecheck-comportamento"></a>
### Comportamento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade finestre numeriche con 1; TradeContainer/TradeOpponent/TradeName e tutte le forme di TradeCheck - da 0. Questa è un'ovvia compatibilità di questo client: i libri di riferimento esterni per motori diversi utilizzano punti di riferimento diversi.
- La lettura viene eseguita sul thread di gioco utilizzando finestre live del mondo attuale. Le finestre chiuse non contano. Le chiamate di lettura non inviano pacchetti e non attendono una risposta. L'ordine di UI può cambiare quando si apre, si chiude e si sposta la finestra verso l'alto; il numero non è un identificatore permanente.
- ConfirmTrade e il suo record TradeCheck inviano il pacchetto solo quando cambia il consenso. Il consenso di qualcun altro è determinato dal server. CancelTrade invia la cancellazione una volta. 1/true è lo stato/l'elaborazione locale e non una garanzia di completamento dello scambio. I nomi ed entrambi gli accordi non dimostrano che la composizione delle voci non sia cambiata.

<a name="entry-api-uo-tradecheck-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-tradecheck-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.TradeCheck(0);
UO.Print("TradeCheck: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradecheck-1-lettura-o-azione-diretta---sceneggiatura-diretta"></a>
#### 1. Lettura o azione diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- UO.TradeCheck(0) e UO.TradeCheck(0,1) leggono il loro accordo della prima finestra; UO.TradeCheck(0,2) - di qualcun altro. Non c'è registrazione e nessuna conferma automatica.

```csharp
var own = UO.TradeCheck(0);
var sameOwn = UO.TradeCheck(0, 1);
var other = UO.TradeCheck(0, 2);
UO.Print(Convert.ToString(own) + "/" + Convert.ToString(sameOwn) + "/" + Convert.ToString(other));
```

<a name="entry-api-uo-tradecheck-2-altri-script-e-opzioni---funzione-script"></a>
#### 2. Altri script e opzioni - Funzione script

**Parametri e flusso di esecuzione:**

- UO.TradeCheck(0,0,false) revoca il proprio consenso. UO.TradeCheck(0,1,false) legge solo il consenso del partner: false non può cambiare la posizione di qualcun altro. Ci aspettiamo il risultato 0 dopo il ritiro.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var cleared = UO.TradeCheck(0, 0, false);
    var other = UO.TradeCheck(0, 1, false);
    UO.Print(Convert.ToString(cleared) + "/" + Convert.ToString(other));
    return null;
}
```

<a name="entry-api-uo-tradecheck-3-assistente-completo-con-tutte-le-funzionalità---classe-di-script"></a>
#### 3. Assistente completo con tutte le funzionalità - Classe di script

**Parametri e flusso di esecuzione:**

- L'aiutante viene fornito per intero e viene effettivamente chiamato da Main. I controlli Range/ID riducono il rischio di errore, ma più chiamate non sono atomiche: la finestra può cambiare tra di loro. Per l'azione expectedPartner: carattere serial salvato; questa non è una revisione del prezzo o del contenuto dello scambio.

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
        var accepted = BothAccepted(0);
        if (Truth(Truth(accepted) == true))
        {
            UO.Print("Both boxes are checked; server completion is not known");
        }

        return null;
    }

    dynamic BothAccepted(dynamic index)
    {
        if (Truth(index < 0) || Truth(index >= UO.TradeCount()))
        {
            return false;
        }

        var own = UO.TradeCheck(index, 1);
        var other = UO.TradeCheck(index, 2);
        return Truth(Truth(own) == true) && Truth(Truth(other) == true);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradecheck-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-tradecheck-uotradecheckwindowindex--uotradecheckany"></a>
#### `UO.TradeCheck(windowIndex)` — `UO.TradeCheck(Any)`

**Parametri:** `windowIndex` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeCheck`](IT-Runtime-Helpers-3#helper-3de91eb0fe7f52a4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](IT-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), 0, 0, false);
```

<a name="entry-api-uo-tradecheck-uotradechecktradenum-num--uotradecheckanyany"></a>
#### `UO.TradeCheck(tradeNum, num)` — `UO.TradeCheck(Any,Any)`

**Parametri:** `tradeNum` (Any), `num` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-1#helper-1432cb2754bd1f7b).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](IT-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(Arg(0), tradeSide - 1, 0, false)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "tradecheck":

                    // The compatibility reader uses participants 1/2; the legacy

                    // one/three-argument forms use checkbox indices 0/1.

                    int tradeSide = Arg(1);

                    return new InjectionValue(tradeSide is 1 or 2

                        ? bridge.TradeCheck(Arg(0), tradeSide - 1, 0, false) : 0);
```

<a name="entry-api-uo-tradecheck-uotradecheckwindowindex-checkbox-statevalue--uotradecheckanyanyany"></a>
#### `UO.TradeCheck(windowIndex, checkbox, stateValue)` — `UO.TradeCheck(Any,Any,Any)`

**Parametri:** `windowIndex` (Any), `checkbox` (Any), `stateValue` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeCheck`](IT-Runtime-Helpers-6#helper-66b335b0beda9251).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCheck`](IT-Runtime-Helpers-F#helper-fb1485e00b69450c): `bridge.TradeCheck(NumberConversions.ToInt(windowIndex), NumberConversions.ToInt(checkbox), NumberConversions.ToInt(stateValue), true)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int TradeCheck(InjectionValue windowIndex, InjectionValue checkbox, InjectionValue stateValue)

            => bridge.TradeCheck(NumberConversions.ToInt(windowIndex), NumberConversions.ToInt(checkbox), NumberConversions.ToInt(stateValue), true);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradecontainer"></a>

[Українська](UO-Commands-30#entry-api-uo-tradecontainer) · [Русский](RU-UO-Commands-30#entry-api-uo-tradecontainer) · [English](EN-UO-Commands-23#entry-api-uo-tradecontainer) · [Deutsch](DE-UO-Commands-24#entry-api-uo-tradecontainer) · [Français](FR-UO-Commands-25#entry-api-uo-tradecontainer) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradecontainer) · [Español](ES-UO-Commands-24#entry-api-uo-tradecontainer) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradecontainer) · [日本語](JA-UO-Commands-27#entry-api-uo-tradecontainer) · [한국어](KO-UO-Commands-25#entry-api-uo-tradecontainer)

<a name="entry-api-uo-tradecontainer-uotradecontainer"></a>
## UO.TradeContainer

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-tradecontainer-firme-c"></a>
### Firme C

```csharp
string UO.TradeContainer(object? windowIndex);
```

Restituisce serial del suo contenitore di scambio come stringa esadecimale.

<a name="entry-api-uo-tradecontainer-parametri"></a>
### Parametri

- `windowIndex` — Numero intero: indice della finestra corrente da 0 a TradeCount()-1. Un indice negativo o mancante produce un risultato vuoto. Questo non è serial.

<a name="entry-api-uo-tradecontainer-valore-restituito"></a>
### Valore restituito

string: esadecimale della forma "0x40000011"; "0x00000000" se non è presente alcuna finestra. Questo è il ID del suo contenitore, non bool e non la stringa vuota.

<a name="entry-api-uo-tradecontainer-comportamento"></a>
### Comportamento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade finestre numeriche con 1; TradeContainer/TradeOpponent/TradeName e tutte le forme di TradeCheck - da 0. Questa è un'ovvia compatibilità di questo client: i libri di riferimento esterni per motori diversi utilizzano punti di riferimento diversi.
- La lettura viene eseguita sul thread di gioco utilizzando finestre live del mondo attuale. Le finestre chiuse non contano. Le chiamate di lettura non inviano pacchetti e non attendono una risposta. L'ordine di UI può cambiare quando si apre, si chiude e si sposta la finestra verso l'alto; il numero non è un identificatore permanente.
- ConfirmTrade e il suo record TradeCheck inviano il pacchetto solo quando cambia il consenso. Il consenso di qualcun altro è determinato dal server. CancelTrade invia la cancellazione una volta. 1/true è lo stato/l'elaborazione locale e non una garanzia di completamento dello scambio. I nomi ed entrambi gli accordi non dimostrano che la composizione delle voci non sia cambiata.

<a name="entry-api-uo-tradecontainer-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-tradecontainer-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.TradeContainer(0);
UO.Print("TradeContainer: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradecontainer-1-lettura-o-azione-diretta---sceneggiatura-diretta"></a>
#### 1. Lettura o azione diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata viene effettuata una volta, il risultato viene memorizzato in valore/risultato. 0 è il primo indice, 1 è il primo numero (vedi la sintassi di questo comando). HEX mostra il numerico serial; Convert.ToString — numero o stringa.

```csharp
var value = UO.TradeContainer(0);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradecontainer-2-altri-script-e-opzioni---funzione-script"></a>
#### 2. Altri script e opzioni - Funzione script

**Parametri e flusso di esecuzione:**

- totale: istantanea del numero di finestre; indice - indice/numero corrente. L'esempio di enumerazione non conferma nulla. In GetTradeContainer due chiamate leggono il proprio contenitore (1) e quello di qualcun altro (2) della prima finestra (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeContainer(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-tradecontainer-3-assistente-completo-con-tutte-le-funzionalità---classe-di-script"></a>
#### 3. Assistente completo con tutte le funzionalità - Classe di script

**Parametri e flusso di esecuzione:**

- L'aiutante viene fornito per intero e viene effettivamente chiamato da Main. I controlli Range/ID riducono il rischio di errore, ma più chiamate non sono atomiche: la finestra può cambiare tra di loro. Per l'azione expectedPartner: carattere serial salvato; questa non è una revisione del prezzo o del contenuto dello scambio.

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
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "0x00000000";
        }

        return UO.TradeContainer(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradecontainer-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-tradecontainer-uotradecontainerwindowindex--uotradecontainerany"></a>
#### `UO.TradeContainer(windowIndex)` — `UO.TradeContainer(Any)`

**Parametri:** `windowIndex` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeContainer`](IT-Runtime-Helpers-3#helper-3e1aa8178a082c81).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](IT-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeContainer`](IT-Runtime-Helpers-2#helper-278d1f2efa1df76b): `bridge.TradeContainer(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string TradeContainer(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeContainer(NumberConversions.ToInt(windowIndex)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradecount"></a>

[Українська](UO-Commands-30#entry-api-uo-tradecount) · [Русский](RU-UO-Commands-30#entry-api-uo-tradecount) · [English](EN-UO-Commands-23#entry-api-uo-tradecount) · [Deutsch](DE-UO-Commands-25#entry-api-uo-tradecount) · [Français](FR-UO-Commands-25#entry-api-uo-tradecount) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradecount) · [Español](ES-UO-Commands-24#entry-api-uo-tradecount) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradecount) · [日本語](JA-UO-Commands-27#entry-api-uo-tradecount) · [한국어](KO-UO-Commands-25#entry-api-uo-tradecount)

<a name="entry-api-uo-tradecount-uotradecount"></a>
## UO.TradeCount

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-tradecount-firme-c"></a>
### Firme C

```csharp
int UO.TradeCount();
```

Restituisce il numero di finestre di scambio aperte.

<a name="entry-api-uo-tradecount-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-tradecount-valore-restituito"></a>
### Valore restituito

int: numero di finestre da 0. Questa è una quantità, non un bool; per verificare la disponibilità utilizzare > 0.

<a name="entry-api-uo-tradecount-comportamento"></a>
### Comportamento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade finestre numeriche con 1; TradeContainer/TradeOpponent/TradeName e tutte le forme di TradeCheck - da 0. Questa è un'ovvia compatibilità di questo client: i libri di riferimento esterni per motori diversi utilizzano punti di riferimento diversi.
- La lettura viene eseguita sul thread di gioco utilizzando finestre live del mondo attuale. Le finestre chiuse non contano. Le chiamate di lettura non inviano pacchetti e non attendono una risposta. L'ordine di UI può cambiare quando si apre, si chiude e si sposta la finestra verso l'alto; il numero non è un identificatore permanente.
- ConfirmTrade e il suo record TradeCheck inviano il pacchetto solo quando cambia il consenso. Il consenso di qualcun altro è determinato dal server. CancelTrade invia la cancellazione una volta. 1/true è lo stato/l'elaborazione locale e non una garanzia di completamento dello scambio. I nomi ed entrambi gli accordi non dimostrano che la composizione delle voci non sia cambiata.

<a name="entry-api-uo-tradecount-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-tradecount-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.TradeCount();
UO.Print("TradeCount: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradecount-1-lettura-o-azione-diretta---sceneggiatura-diretta"></a>
#### 1. Lettura o azione diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata viene effettuata una volta, il risultato viene memorizzato in valore/risultato. 0 è il primo indice, 1 è il primo numero (vedi la sintassi di questo comando). HEX mostra il numerico serial; Convert.ToString — numero o stringa.

```csharp
var value = UO.TradeCount();
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradecount-2-altri-script-e-opzioni---funzione-script"></a>
#### 2. Altri script e opzioni - Funzione script

**Parametri e flusso di esecuzione:**

- prima/dopo: due istantanee separate con un intervallo di 500 millisecondi. La pausa non attende uno scambio specifico; Tra una lettura e l'altra lo stato può cambiare più volte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.TradeCount();
    await Delay(500);
    var after = UO.TradeCount();
    UO.Print(Convert.ToString(before) + " -> " + Convert.ToString(after));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-tradecount-3-assistente-completo-con-tutte-le-funzionalità---classe-di-script"></a>
#### 3. Assistente completo con tutte le funzionalità - Classe di script

**Parametri e flusso di esecuzione:**

- L'aiutante viene fornito per intero e viene effettivamente chiamato da Main. I controlli Range/ID riducono il rischio di errore, ma più chiamate non sono atomiche: la finestra può cambiare tra di loro. Per l'azione expectedPartner: carattere serial salvato; questa non è una revisione del prezzo o del contenuto dello scambio.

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
        var value = ReadTradeState();
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeState()
    {
        return UO.TradeCount();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradecount-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-tradecount-uotradecount--uotradecount"></a>
#### `UO.TradeCount()` — `UO.TradeCount()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeCount`](IT-Runtime-Helpers-4#helper-4e892098d58c7d3b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeCount`](IT-Runtime-Helpers-0#helper-097b3d17d421b097): `bridge.TradeCount()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int TradeCount() => bridge.TradeCount();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradename"></a>

[Українська](UO-Commands-30#entry-api-uo-tradename) · [Русский](RU-UO-Commands-30#entry-api-uo-tradename) · [English](EN-UO-Commands-23#entry-api-uo-tradename) · [Deutsch](DE-UO-Commands-25#entry-api-uo-tradename) · [Français](FR-UO-Commands-25#entry-api-uo-tradename) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradename) · [Español](ES-UO-Commands-24#entry-api-uo-tradename) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradename) · [日本語](JA-UO-Commands-27#entry-api-uo-tradename) · [한국어](KO-UO-Commands-25#entry-api-uo-tradename)

<a name="entry-api-uo-tradename-uotradename"></a>
## UO.TradeName

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-tradename-firme-c"></a>
### Firme C

```csharp
string UO.TradeName(object? windowIndex);
```

Restituisce il nome del partner dalla finestra di scambio in base all'indice da zero.

<a name="entry-api-uo-tradename-parametri"></a>
### Parametri

- `windowIndex` — Numero intero: indice della finestra corrente da 0 a TradeCount()-1. Un indice negativo o mancante produce un risultato vuoto. Questo non è serial.

<a name="entry-api-uo-tradename-valore-restituito"></a>
### Valore restituito

string: nome partner salvato; stringa vuota se non è presente alcuna finestra/nome. Il nome dell'elemento contenitore non viene utilizzato.

<a name="entry-api-uo-tradename-comportamento"></a>
### Comportamento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade finestre numeriche con 1; TradeContainer/TradeOpponent/TradeName e tutte le forme di TradeCheck - da 0. Questa è un'ovvia compatibilità di questo client: i libri di riferimento esterni per motori diversi utilizzano punti di riferimento diversi.
- La lettura viene eseguita sul thread di gioco utilizzando finestre live del mondo attuale. Le finestre chiuse non contano. Le chiamate di lettura non inviano pacchetti e non attendono una risposta. L'ordine di UI può cambiare quando si apre, si chiude e si sposta la finestra verso l'alto; il numero non è un identificatore permanente.
- ConfirmTrade e il suo record TradeCheck inviano il pacchetto solo quando cambia il consenso. Il consenso di qualcun altro è determinato dal server. CancelTrade invia la cancellazione una volta. 1/true è lo stato/l'elaborazione locale e non una garanzia di completamento dello scambio. I nomi ed entrambi gli accordi non dimostrano che la composizione delle voci non sia cambiata.

<a name="entry-api-uo-tradename-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-tradename-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.TradeName(0);
UO.Print("TradeName: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradename-1-lettura-o-azione-diretta---sceneggiatura-diretta"></a>
#### 1. Lettura o azione diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata viene effettuata una volta, il risultato viene memorizzato in valore/risultato. 0 è il primo indice, 1 è il primo numero (vedi la sintassi di questo comando). HEX mostra il numerico serial; Convert.ToString — numero o stringa.

```csharp
var value = UO.TradeName(0);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradename-2-altri-script-e-opzioni---funzione-script"></a>
#### 2. Altri script e opzioni - Funzione script

**Parametri e flusso di esecuzione:**

- totale: istantanea del numero di finestre; indice - indice/numero corrente. L'esempio di enumerazione non conferma nulla. In GetTradeContainer due chiamate leggono il proprio contenitore (1) e quello di qualcun altro (2) della prima finestra (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeName(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-tradename-3-assistente-completo-con-tutte-le-funzionalità---classe-di-script"></a>
#### 3. Assistente completo con tutte le funzionalità - Classe di script

**Parametri e flusso di esecuzione:**

- L'aiutante viene fornito per intero e viene effettivamente chiamato da Main. I controlli Range/ID riducono il rischio di errore, ma più chiamate non sono atomiche: la finestra può cambiare tra di loro. Per l'azione expectedPartner: carattere serial salvato; questa non è una revisione del prezzo o del contenuto dello scambio.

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
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "";
        }

        return UO.TradeName(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradename-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-tradename-uotradenamewindowindex--uotradenameany"></a>
#### `UO.TradeName(windowIndex)` — `UO.TradeName(Any)`

**Parametri:** `windowIndex` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeName`](IT-Runtime-Helpers-A#helper-a38dd701b305e764).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeName`](IT-Runtime-Helpers-3#helper-30d163f0a3f82410): `bridge.TradeName(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string TradeName(InjectionValue windowIndex) => bridge.TradeName(NumberConversions.ToInt(windowIndex));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-tradeopponent"></a>

[Українська](UO-Commands-30#entry-api-uo-tradeopponent) · [Русский](RU-UO-Commands-30#entry-api-uo-tradeopponent) · [English](EN-UO-Commands-23#entry-api-uo-tradeopponent) · [Deutsch](DE-UO-Commands-25#entry-api-uo-tradeopponent) · [Français](FR-UO-Commands-25#entry-api-uo-tradeopponent) · [Italiano](IT-UO-Commands-24#entry-api-uo-tradeopponent) · [Español](ES-UO-Commands-24#entry-api-uo-tradeopponent) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-tradeopponent) · [日本語](JA-UO-Commands-27#entry-api-uo-tradeopponent) · [한국어](KO-UO-Commands-25#entry-api-uo-tradeopponent)

<a name="entry-api-uo-tradeopponent-uotradeopponent"></a>
## UO.TradeOpponent

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-tradeopponent-firme-c"></a>
### Firme C

```csharp
string UO.TradeOpponent(object? windowIndex);
```

Restituisce serial del contenitore partner come stringa esadecimale; questo non è un carattere ID.

<a name="entry-api-uo-tradeopponent-parametri"></a>
### Parametri

- `windowIndex` — Numero intero: indice della finestra corrente da 0 a TradeCount()-1. Un indice negativo o mancante produce un risultato vuoto. Questo non è serial.

<a name="entry-api-uo-tradeopponent-valore-restituito"></a>
### Valore restituito

string: esadecimale serial del contenitore ID2 di qualcun altro; "0x00000000" se non è presente alcuna finestra. Per un carattere ID, utilizza GetTradeOpponent(indice + 1).

<a name="entry-api-uo-tradeopponent-comportamento"></a>
### Comportamento

- GetTradeContainer/GetTradeOpponent/GetTradeOpponentName/ConfirmTrade/CancelTrade finestre numeriche con 1; TradeContainer/TradeOpponent/TradeName e tutte le forme di TradeCheck - da 0. Questa è un'ovvia compatibilità di questo client: i libri di riferimento esterni per motori diversi utilizzano punti di riferimento diversi.
- La lettura viene eseguita sul thread di gioco utilizzando finestre live del mondo attuale. Le finestre chiuse non contano. Le chiamate di lettura non inviano pacchetti e non attendono una risposta. L'ordine di UI può cambiare quando si apre, si chiude e si sposta la finestra verso l'alto; il numero non è un identificatore permanente.
- ConfirmTrade e il suo record TradeCheck inviano il pacchetto solo quando cambia il consenso. Il consenso di qualcun altro è determinato dal server. CancelTrade invia la cancellazione una volta. 1/true è lo stato/l'elaborazione locale e non una garanzia di completamento dello scambio. I nomi ed entrambi gli accordi non dimostrano che la composizione delle voci non sia cambiata.

<a name="entry-api-uo-tradeopponent-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-tradeopponent-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.TradeOpponent(0);
UO.Print("TradeOpponent: " + Convert.ToString(result));
```

<a name="entry-api-uo-tradeopponent-1-lettura-o-azione-diretta---sceneggiatura-diretta"></a>
#### 1. Lettura o azione diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La chiamata viene effettuata una volta, il risultato viene memorizzato in valore/risultato. 0 è il primo indice, 1 è il primo numero (vedi la sintassi di questo comando). HEX mostra il numerico serial; Convert.ToString — numero o stringa.

```csharp
var value = UO.TradeOpponent(0);
UO.Print(Convert.ToString(value));
```

<a name="entry-api-uo-tradeopponent-2-altri-script-e-opzioni---funzione-script"></a>
#### 2. Altri script e opzioni - Funzione script

**Parametri e flusso di esecuzione:**

- totale: istantanea del numero di finestre; indice - indice/numero corrente. L'esempio di enumerazione non conferma nulla. In GetTradeContainer due chiamate leggono il proprio contenitore (1) e quello di qualcun altro (2) della prima finestra (1).

```csharp
return  RunScenario();
 object? RunScenario()
{
    var total = UO.TradeCount();
    for (int index = (int)(0); index <= total - 1; index += (int)(1))
    {
        var value = UO.TradeOpponent(index);
        UO.Print(Convert.ToString(index) + ": " + Convert.ToString(value));
    }

    return null;
}
```

<a name="entry-api-uo-tradeopponent-3-assistente-completo-con-tutte-le-funzionalità---classe-di-script"></a>
#### 3. Assistente completo con tutte le funzionalità - Classe di script

**Parametri e flusso di esecuzione:**

- L'aiutante viene fornito per intero e viene effettivamente chiamato da Main. I controlli Range/ID riducono il rischio di errore, ma più chiamate non sono atomiche: la finestra può cambiare tra di loro. Per l'azione expectedPartner: carattere serial salvato; questa non è una revisione del prezzo o del contenuto dello scambio.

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
        var value = ReadTradeValue(0);
        UO.Print(Convert.ToString(value));
        return null;
    }

    dynamic ReadTradeValue(dynamic index)
    {
        var total = UO.TradeCount();
        if (Truth(index < 0) || Truth(index >= total + 0))
        {
            return "0x00000000";
        }

        return UO.TradeOpponent(index);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-tradeopponent-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-tradeopponent-uotradeopponentwindowindex--uotradeopponentany"></a>
#### `UO.TradeOpponent(windowIndex)` — `UO.TradeOpponent(Any)`

**Parametri:** `windowIndex` (Any)

**Risultato:** `string` / `String`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.TradeOpponent`](IT-Runtime-Helpers-E#helper-e3e25cb332a4d5d1).
- [`InjectionScript.Runtime.NumberConversions.ToHex`](IT-Runtime-Helpers-C#helper-ca6d04a4be1afbf0): `NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)))`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TradeOpponent`](IT-Runtime-Helpers-F#helper-fdd0547985e4bde3): `bridge.TradeOpponent(NumberConversions.ToInt(windowIndex))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(windowIndex)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public string TradeOpponent(InjectionValue windowIndex) => NumberConversions.ToHex(bridge.TradeOpponent(NumberConversions.ToInt(windowIndex)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-uoamessage"></a>

[Українська](UO-Commands-30#entry-api-uo-uoamessage) · [Русский](RU-UO-Commands-30#entry-api-uo-uoamessage) · [English](EN-UO-Commands-23#entry-api-uo-uoamessage) · [Deutsch](DE-UO-Commands-25#entry-api-uo-uoamessage) · [Français](FR-UO-Commands-25#entry-api-uo-uoamessage) · [Italiano](IT-UO-Commands-24#entry-api-uo-uoamessage) · [Español](ES-UO-Commands-24#entry-api-uo-uoamessage) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-uoamessage) · [日本語](JA-UO-Commands-27#entry-api-uo-uoamessage) · [한국어](KO-UO-Commands-25#entry-api-uo-uoamessage)

<a name="entry-api-uo-uoamessage-uouoamessage"></a>
## UO.UOAMessage

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-uoamessage-firme-c"></a>
### Firme C

```csharp
void UO.UOAMessage(object? text);
```

Stampa un messaggio locale su ClassicUO con hue impostato su UO.FontColor. Adatto per notifiche di script sull'inventario, sullo stato del percorso o sul completamento della fase.

<a name="entry-api-uo-uoamessage-parametri"></a>
### Parametri

<a name="entry-api-uo-uoamessage-valore-restituito"></a>
### Valore restituito

void: non restituisce testo, indice di registro o true/false. La chiamata esegue l'output locale; Non viene restituita alcuna conferma sul display.

<a name="entry-api-uo-uoamessage-comportamento"></a>
### Comportamento

- Utilizza lo stato.FontColor del runtime corrente, originariamente 0x03B2. La registrazione passa attraverso l'area messaggi inferiore e il registro del client, nonché l'uscita IDE.
- Non invia la parola al server, non provoca una finestra pop-up, non invia un messaggio ad un altro giocatore. Il normale UO.Print ha il suo colore.
- Per il colore di un messaggio senza cambiare stato.FontColor puoi usare UO.Print(text,color).

<a name="entry-api-uo-uoamessage-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-uoamessage-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata senza valore restituito (`void`). Il testo del messaggio è indicato direttamente nella chiamata.

```csharp
UO.UOAMessage("Hello from C#");
```

<a name="entry-api-uo-uoamessage-1-evidenzia-avviso-inventario---script-diretto"></a>
#### 1. Evidenzia Avviso inventario - Script diretto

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

<a name="entry-api-uo-uoamessage-2-procedura-generale-di-notifica-del-colore---funzione-script"></a>
#### 2. Procedura generale di notifica del colore - Funzione script

**Parametri e flusso di esecuzione:**

- L'avviso completo accetta testo e hue. L'ultimo hue installato rimane per il successivo UOAMessage di questo runtime. Non esiste FontColor() integrato per la lettura qui.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="entry-api-uo-uoamessage-3-ripristina-colore-base-noto---classe-script"></a>
#### 3. Ripristina colore base noto - Classe script

**Parametri e flusso di esecuzione:**

- 0x03B2 — valore iniziale FontColor del nuovo runtime. Infine restituisce esattamente la base selezionata in caso di normale completamento/gestione degli errori; non ripristina il valore precedente sconosciuto.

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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-uoamessage-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-uoamessage-uouoamessagetext--uouoamessageany"></a>
#### `UO.UOAMessage(text)` — `UO.UOAMessage(Any)`

**Parametri:** `text` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-9#helper-9d04d05271e2912b).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](IT-Runtime-Helpers-C#helper-c717484eee38f833): `bridge.Print(state.FontColor, Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "uoamessage": bridge.Print(state.FontColor, Text(0)); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-uosay"></a>

[Українська](UO-Commands-30#entry-api-uo-uosay) · [Русский](RU-UO-Commands-30#entry-api-uo-uosay) · [English](EN-UO-Commands-23#entry-api-uo-uosay) · [Deutsch](DE-UO-Commands-25#entry-api-uo-uosay) · [Français](FR-UO-Commands-25#entry-api-uo-uosay) · [Italiano](IT-UO-Commands-24#entry-api-uo-uosay) · [Español](ES-UO-Commands-25#entry-api-uo-uosay) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-uosay) · [日本語](JA-UO-Commands-27#entry-api-uo-uosay) · [한국어](KO-UO-Commands-25#entry-api-uo-uosay)

<a name="entry-api-uo-uosay-uouosay"></a>
## UO.UOSay

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-uosay-firme-c"></a>
### Firme C

```csharp
void UO.UOSay(object? text);
```

Invia il normale discorso del personaggio al server: ad esempio, un indirizzo a un banchiere o un comando a un animale domestico.

<a name="entry-api-uo-uosay-parametri"></a>
### Parametri

<a name="entry-api-uo-uosay-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="entry-api-uo-uosay-comportamento"></a>
### Comportamento

- Per la versione del protocollo 2.0.0 e successive, il client invia la sintesi vocale Unicode; per il più grande - discorso ASCII. Il nome SayU non forza il vecchio protocollo su Unicode. Senza un colore esplicito, viene preso SpeechHue del profilo; Anche 0xFFFF in UO.UOSayColor seleziona questo colore. Il testo viene inviato al server, ma lo script non lo esegue come codice.
- [UO.Print](IT-UO-Commands-20#entry-api-uo-print) · [UO.CharPrint](IT-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](IT-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](IT-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-uosay-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-uosay-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.UOSay");
UO.UOSay("bank");
```

<a name="entry-api-uo-uosay-1-contatta-un-banchiere---sceneggiatura-diretta"></a>
#### 1. Contatta un banchiere - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Connected viene controllato prima della spedizione. bank è una frase, non il nome API. Per aprire una banca solitamente è necessario un NPC adatto nelle vicinanze; se il server utilizza una frase diversa, sostituiscila.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSay("bank");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uosay-2-comando-ad-un-animale-domestico-selezionato-per-nome---funzione-script"></a>
#### 2. Comando ad un animale domestico selezionato per nome - funzione script

**Parametri e flusso di esecuzione:**

- petName è il nome del tuo animale domestico, qui Shadow. Costituisce una riga: Shadow follow me. Questo è un ordine per il tuo animale domestico di seguirti, invece di UO.Follow, che muove il tuo personaggio.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSay(petName + " follow me");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uosay-3-chiedi-alla-banca-solo-quando-sovraccarico---classe-script"></a>
#### 3. Chiedi alla banca solo quando sovraccarico - classe script

**Parametri e flusso di esecuzione:**

- RequestBankIfHeavy controlla la connessione e il peso massimo positivo affidabile. Solo quando sovraccarico invia bank e restituisce 1 come segno di richiesta inviata. 0: richiesta non inviata. Questo risultato appartiene all'assistente, non al comando vocale.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSay("bank");
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-uosay-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-uosay-uouosaytext--uouosayany"></a>
#### `UO.UOSay(text)` — `UO.UOSay(Any)`

**Parametri:** `text` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-5#helper-582011eed19aca09).
- [`InjectionScript.Runtime.InjectionApiUO.Say`](IT-Runtime-Helpers-7#helper-768e8e197d391cd4): `Say(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "uosay": Say(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-uosaycolor"></a>

[Українська](UO-Commands-30#entry-api-uo-uosaycolor) · [Русский](RU-UO-Commands-30#entry-api-uo-uosaycolor) · [English](EN-UO-Commands-23#entry-api-uo-uosaycolor) · [Deutsch](DE-UO-Commands-25#entry-api-uo-uosaycolor) · [Français](FR-UO-Commands-25#entry-api-uo-uosaycolor) · [Italiano](IT-UO-Commands-24#entry-api-uo-uosaycolor) · [Español](ES-UO-Commands-25#entry-api-uo-uosaycolor) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-uosaycolor) · [日本語](JA-UO-Commands-27#entry-api-uo-uosaycolor) · [한국어](KO-UO-Commands-25#entry-api-uo-uosaycolor)

<a name="entry-api-uo-uosaycolor-uouosaycolor"></a>
## UO.UOSayColor

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-uosaycolor-firme-c"></a>
### Firme C

```csharp
void UO.UOSayColor(object? text, object? color);
```

Invia il normale discorso del personaggio al server: ad esempio, un indirizzo a un banchiere o un comando a un animale domestico.

<a name="entry-api-uo-uosaycolor-parametri"></a>
### Parametri

- `color` - UO hue, non RGB. Numero o stringa esadecimale; il bridge utilizza i bit bassi 16. Da non confondere con graphic/type. 0x0044 nell'esempio è il hue selezionato. Per la versione del protocollo 2.0.0 e successive, il client invia la sintesi vocale Unicode; per il più grande - discorso ASCII. Il nome SayU non forza il vecchio protocollo su Unicode. Senza un colore evidente, viene preso SpeechHue del profilo; Anche 0xFFFF in UO.UOSayColor seleziona questo colore. Il testo viene inviato al server, ma lo script non lo esegue come codice.

<a name="entry-api-uo-uosaycolor-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="entry-api-uo-uosaycolor-comportamento"></a>
### Comportamento

- Per la versione del protocollo 2.0.0 e successive, il client invia la sintesi vocale Unicode; per il più grande - discorso ASCII. Il nome SayU non forza il vecchio protocollo su Unicode. Senza un colore esplicito, viene preso SpeechHue del profilo; Anche 0xFFFF in UO.UOSayColor seleziona questo colore. Il testo viene inviato al server, ma lo script non lo esegue come codice.
- [UO.Print](IT-UO-Commands-20#entry-api-uo-print) · [UO.CharPrint](IT-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](IT-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](IT-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-uosaycolor-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-uosaycolor-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.UOSayColor");
UO.UOSayColor("bank", 0x0044);
```

<a name="entry-api-uo-uosaycolor-1-contatta-un-banchiere---sceneggiatura-diretta"></a>
#### 1. Contatta un banchiere - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Connected viene controllato prima della spedizione. bank è una frase, non il nome API. Per aprire una banca solitamente è necessario un NPC adatto nelle vicinanze; se il server utilizza una frase diversa, sostituiscila.

```csharp
if (Truth(UO.Connected()))
{
    UO.UOSayColor("bank", 0x0044);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uosaycolor-2-comando-ad-un-animale-domestico-selezionato-per-nome---funzione-script"></a>
#### 2. Comando ad un animale domestico selezionato per nome - funzione script

**Parametri e flusso di esecuzione:**

- petName è il nome del tuo animale domestico, qui Shadow. Costituisce una riga: Shadow follow me. Questo è un ordine per il tuo animale domestico di seguirti, invece di UO.Follow, che muove il tuo personaggio.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var petName = "Shadow";
    if (Truth(UO.Connected()))
    {
        UO.UOSayColor(petName + " follow me", 0x0044);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-uosaycolor-3-chiedi-alla-banca-solo-quando-sovraccarico---classe-script"></a>
#### 3. Chiedi alla banca solo quando sovraccarico - classe script

**Parametri e flusso di esecuzione:**

- RequestBankIfHeavy controlla la connessione e il peso massimo positivo affidabile. Solo quando sovraccarico invia bank e restituisce 1 come segno di richiesta inviata. 0: richiesta non inviata. Questo risultato appartiene all'assistente, non al comando vocale.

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
        return RequestBankIfHeavy();
        return null;
    }

    dynamic RequestBankIfHeavy()
    {
        if (!(Truth(UO.Connected())))
        {
            return 0;
        }

        var maximum = UO.MaxWeight();
        if (Truth(maximum <= 0) || Truth(UO.Weight() < maximum))
        {
            return 0;
        }

        UO.UOSayColor("bank", 0x0044);
        return 1;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-uosaycolor-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-uosaycolor-uouosaycolortext-color--uouosaycoloranyany"></a>
#### `UO.UOSayColor(text, color)` — `UO.UOSayColor(Any,Any)`

**Parametri:** `text` (Any), `color` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-B#helper-b6f1a0b6298c4afc).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Say`](IT-Runtime-Helpers-F#helper-f3521d4999bb4b41): `bridge.Say(Text(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "uosaycolor": bridge.Say(Text(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-undress"></a>

[Українська](UO-Commands-30#entry-api-uo-undress) · [Русский](RU-UO-Commands-30#entry-api-uo-undress) · [English](EN-UO-Commands-23#entry-api-uo-undress) · [Deutsch](DE-UO-Commands-25#entry-api-uo-undress) · [Français](FR-UO-Commands-25#entry-api-uo-undress) · [Italiano](IT-UO-Commands-24#entry-api-uo-undress) · [Español](ES-UO-Commands-25#entry-api-uo-undress) · [繁體中文](ZH-TW-UO-Commands-22#entry-api-uo-undress) · [日本語](JA-UO-Commands-27#entry-api-uo-undress) · [한국어](KO-UO-Commands-25#entry-api-uo-undress)

<a name="entry-api-uo-undress-uoundress"></a>
## UO.Undress

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-undress-firme-c"></a>
### Firme C

```csharp
int UO.Undress();
```

Rimuove vestiti e armature dagli strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Mani, capelli, barba, zaino, cavalcatura e sponda non sono interessati.

<a name="entry-api-uo-undress-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-undress-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta) - operazione locale accettata, 0 (condizione non soddisfatta) - rifiuto. Questa non è una conferma del server, né ID, né una quantità. Il server potrebbe fallire in seguito; controllare l'attrezzatura effettiva dopo aver risposto.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-undress-comportamento"></a>
### Comportamento

- Sono necessari elementi caricati e trascinamento a mano libera. Una volta rimosso, è necessario lo zaino vero e proprio self: il GrabBag di riserva non viene utilizzato. Gli articoli sconosciuti, distrutti e non idonei vengono rifiutati. Gli oggetti di altre persone non possono essere rimossi tramite UnequipItems. Un insieme non è una transazione atomica.
- EquipItems/UnequipItems applica DressSpeed dopo l'operazione accettata prima dell'elemento successivo; Disarm/Undress - dopo ogni livello occupato. Il ritiro rispetta inoltre DropDelay quando il trasporto viene accettato. Le stesse impostazioni degli altri runtime non cambiano; l'accelerazione non prevale sulle limitazioni del server.
- Un modulo di chiamata errato, un nome di livello sconosciuto o un valore non convertibile in un numero possono causare un errore di script anziché 0. L'istantanea dell'attrezzatura contiene solo i dati che sono già stati caricati. Nell'assistente, ChangeAndConfirm layer=1 è la mano destra: per altro, passa il suo layer reale.
- Per un array, 1 significa che tutte le operazioni elencate sono accettate; in caso di eventuale rifiuto viene restituito 0. Gli elementi rimanenti vengono ancora elaborati, non è previsto alcun rollback. Un array vuoto produce 1 senza alcuna azione. Disarm/Undress dà 1 anche quando i layer richiesti sono già vuoti; il fallimento parziale dà 0.
- [UO.EquipItems](IT-UO-Commands-06#entry-api-uo-equipitems) · [UO.UnequipItems](IT-UO-Commands-25#entry-api-uo-unequipitems) · [UO.DressSpeed](IT-UO-Commands-05#entry-api-uo-dressspeed) · [UO.DropDelay](IT-UO-Commands-05#entry-api-uo-dropdelay) · [UO.ObjAtLayerEx](IT-UO-Commands-19#entry-api-uo-objatlayerex)

<a name="entry-api-uo-undress-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-undress-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Undress();
UO.Print("Undress: " + Convert.ToString(result));
```

<a name="entry-api-uo-undress-1-undress---un-elemento-o-livello-selezionato---script-diretto"></a>
#### 1. Undress - Un elemento o livello selezionato - script diretto

**Parametri e flusso di esecuzione:**

- Per prima cosa, seleziona l'oggetto appropriato nel gioco: lasttarget - è ID. Nell'esempio Equip/WearItem, il livello 1 richiede un'arma secondaria. Unequip(1) rimuove la mano destra; Disarm/Undress funzionano con i propri livelli fissi. Non ci sono replay automatici dopo un rifiuto.

```csharp
return UO.Undress();
```

<a name="entry-api-uo-undress-2-undress---due-elementi-e-salvato-id---funzione-script"></a>
#### 2. Undress - Due elementi e salvato ID - funzione script

**Parametri e flusso di esecuzione:**

- Per equipaggiarlo, 0x0F5E è un esempio di spada, 0x1B76 è un esempio di scudo. FindType li cerca tra gli oggetti caricati nello zaino, ASC converte l'esadecimale restituito-ID. Per la rimozione vengono letti i propri livelli attuali. Se l'elemento richiesto non è disponibile, lo script termina. L'array memorizza due ID; Ogni elemento viene trasferito interamente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var first = UO.ObjAtLayerEx(5, UO.Self());
    var second = UO.ObjAtLayerEx(4, UO.Self());
    if (Truth(first == 0) || Truth(second == 0))
    {
        return 0;
    }

    UO.AddObject("saved_first", first);
    UO.AddObject("saved_second", second);
    return UO.Undress();
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-undress-3-undress---funzione-completa-con-attesa-limitata---classe-script"></a>
#### 3. Undress - Funzione completa con attesa limitata - classe script

**Parametri e flusso di esecuzione:**

- ChangeAndConfirm esegue il comando una volta. Quindi controlla lo stato attuale fino a 20 volte con una pausa di 100 ms. 1 - il controllo ha rilevato lo stato previsto, 0 - errore o attesa scaduta. Questo è il risultato del nostro helper, non un nuovo comando integrato. Anche richiamare l'operazione stessa potrebbe richiedere del tempo.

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
        return ChangeAndConfirm();
        return null;
    }

    dynamic ChangeAndConfirm()
    {
        if (!(Truth(UO.Undress())))
        {
            return 0;
        }

        dynamic[] layers = new dynamic[checked((int)(16) + 1)];
        layers[0] = 3;
        layers[1] = 4;
        layers[2] = 5;
        layers[3] = 6;
        layers[4] = 7;
        layers[5] = 8;
        layers[6] = 10;
        layers[7] = 12;
        layers[8] = 13;
        layers[9] = 14;
        layers[10] = 17;
        layers[11] = 18;
        layers[12] = 19;
        layers[13] = 20;
        layers[14] = 22;
        layers[15] = 23;
        layers[16] = 24;
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            dynamic empty = true;
            for (int i = (int)(0); i <= ArrayLength(layers) - 1; i += (int)(1))
            {
                if (Truth(UO.ObjAtLayerEx(layers[i], UO.Self()) != 0))
                {
                    empty = false;
                }
            }

            if (Truth(empty))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-undress-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-undress-uoundress--uoundress"></a>
#### `UO.Undress()` — `UO.Undress()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Undress`](IT-Runtime-Helpers-F#helper-f0d77fe7952b4f1e).
- [`InjectionScript.Runtime.InjectionApiUO.Unequip`](IT-Runtime-Helpers-6#helper-656f4979bb61a402): `Unequip(dressLayers, "Clothing removed.")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int Undress()

            => Unequip(dressLayers, "Clothing removed.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


