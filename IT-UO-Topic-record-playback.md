[Українська](UO-Topic-record-playback) · [Русский](RU-UO-Topic-record-playback) · [English](EN-UO-Topic-record-playback) · [Deutsch](DE-UO-Topic-record-playback) · [Français](FR-UO-Topic-record-playback) · [Italiano](IT-UO-Topic-record-playback) · [Español](ES-UO-Topic-record-playback) · [繁體中文](ZH-TW-UO-Topic-record-playback) · [日本語](JA-UO-Topic-record-playback) · [한국어](KO-UO-Topic-record-playback)

# Registrazione/riproduzione

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Registra e ripeti le azioni supportate. La composizione delle restrizioni di registrazione e riproduzione dipende dall'implementazione dei comandi.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| SetRec | [UO.SetRec](IT-UO-Topic-record-playback#uosetrec-1) |
| UseRec | [UO.UseRec](IT-UO-Topic-record-playback#uouserec-1) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Registrazione

[UO.SetRec](IT-UO-Topic-record-playback#uosetrec-1) · [UO.UseRec](IT-UO-Topic-record-playback#uouserec-1)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.SetRec

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-record-playback#uosetrec-1)

```csharp
UO.SetRec();
UO.Light(15);
```

### UO.UseRec

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-record-playback#uouserec-1)

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

## Riferimento completo dei comandi

---

<a name="uo-setrec"></a>
## UO.SetRec

[Українська](UO-Topic-record-playback#uosetrec-1) · [Русский](RU-UO-Topic-record-playback#uosetrec-1) · [English](EN-UO-Topic-record-playback#uosetrec-1) · [Deutsch](DE-UO-Topic-record-playback#uosetrec-1) · [Français](FR-UO-Topic-record-playback#uosetrec-1) · [Italiano](IT-UO-Topic-record-playback#uosetrec-1) · [Español](ES-UO-Topic-record-playback#uosetrec-1) · [繁體中文](ZH-TW-UO-Topic-record-playback#uosetrec-1) · [日本語](JA-UO-Topic-record-playback#uosetrec-1) · [한국어](KO-UO-Topic-record-playback#uosetrec-1)

<a name="uo-setrec-firme-c"></a>
### Firme C#

```csharp
void UO.SetRec();
```

Prepara la registrazione del prossimo comando legacy UO.

<a name="uo-setrec-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-setrec-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-setrec-comportamento"></a>
### Comportamento

- ExecuteLegacyManualAlias cancella lo stato. RecordedAction e imposta recordNextLegacyAction=true. La chiamata successiva allo stesso dispatcher legacy, eccetto SetRec/UseRec, serializza il nome e gli argomenti prima di eseguire il comando, quindi cancella il flag.
- Questo non registra tutte le azioni del mouse, eventuali getter UO o eventi del server. Ripete solo un comando da un dispatcher legacy supportato. Il vecchio salvataggio viene cancellato immediatamente.
- L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato. Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.
- La voce conserva i tipi di argomento int, double, string, recursive Array e void. Altri oggetti sono scritti come testo ToString; l'oggetto/handle live non viene ripristinato quando ripetuto.
- RecordedAction è lo stato generale del profilo e recordNextLegacyAction/replayingLegacyAction sono i campi privati ​​di questo InjectionApiUO. Solo questa istanza registra la successiva chiamata legacy. Un altro script può cancellare o ripetere una scrittura condivisa, ma non consuma il flag di attesa di scrittura di quell'istanza.
- Viene registrato solo SetRec(), rigorosamente senza argomenti. Cancella immediatamente RecordedAction, quindi stay() restituisce 0 prima che un'azione legacy successiva venga scritta da quell'istanza; L'abilitazione dell'attesa di scrittura non crea di per sé un'azione salvata. stay() legge solo e non consuma il flag di attesa.

<a name="uo-setrec-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setrec-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.SetRec");
UO.SetRec();
```

<a name="uo-setrec-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Prepara la registrazione del prossimo comando legacy UO.

```csharp
UO.SetRec();
UO.Light(15);
```

<a name="uo-setrec-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteLegacyManualAlias cancella lo stato. RecordedAction e imposta recordNextLegacyAction=true. La chiamata successiva allo stesso dispatcher legacy, eccetto SetRec/UseRec, serializza il nome e gli argomenti prima di eseguire il comando, quindi cancella il flag.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.UseRec();
    return null;
}
```

<a name="uo-setrec-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Questo non registra tutte le azioni del mouse, eventuali getter UO o eventi del server. Ripete solo un comando da un dispatcher legacy supportato. Il vecchio salvataggio viene cancellato immediatamente.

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
        UO.SetRec();
        UO.TextPrint("This is not a legacy recording route");
        UO.Light(15);
        UO.UseRec();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setrec-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-setrec-uosetrec--uosetrec"></a>
#### `UO.SetRec()` — `UO.SetRec()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-3).

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "setrec":

                    state.RecordedAction = string.Empty;

                    recordNextLegacyAction = true;

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-userec"></a>
## UO.UseRec

[Українська](UO-Topic-record-playback#uouserec-1) · [Русский](RU-UO-Topic-record-playback#uouserec-1) · [English](EN-UO-Topic-record-playback#uouserec-1) · [Deutsch](DE-UO-Topic-record-playback#uouserec-1) · [Français](FR-UO-Topic-record-playback#uouserec-1) · [Italiano](IT-UO-Topic-record-playback#uouserec-1) · [Español](ES-UO-Topic-record-playback#uouserec-1) · [繁體中文](ZH-TW-UO-Topic-record-playback#uouserec-1) · [日本語](JA-UO-Topic-record-playback#uouserec-1) · [한국어](KO-UO-Topic-record-playback#uouserec-1)

<a name="uo-userec-firme-c"></a>
### Firme C#

```csharp
void UO.UseRec();
```

Ripete il comando legacy salvato UO.

<a name="uo-userec-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-userec-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-userec-comportamento"></a>
### Comportamento

- TryDeserializeRecordedLegacyAction controlla il prefisso YOKOREC1 e gli argomenti digitati. Voce nessuna/non valida: messaggio locale, nessuna azione. Una voce valida chiama ExecuteLegacyManualAlias con il nome e gli argomenti salvati.
- Il flag replayingLegacyAction protegge il replay dalla scrittura stessa e viene cancellato `finally`, anche in caso di errore. La voce non viene cancellata dopo aver ripetuto: UseRec può essere richiamato nuovamente. I nomi/serial vengono risolti in base ai tipi salvati e al mondo attuale.
- L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato. Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.
- La voce conserva i tipi di argomento int, double, string, recursive Array e void. Altri oggetti sono scritti come testo ToString; l'oggetto/handle live non viene ripristinato quando ripetuto.
- RecordedAction è lo stato generale del profilo e recordNextLegacyAction/replayingLegacyAction sono i campi privati ​​di questo InjectionApiUO. Solo questa istanza registra la successiva chiamata legacy. Un altro script può cancellare o ripetere una scrittura condivisa, ma non consuma il flag di attesa di scrittura di quell'istanza.

<a name="uo-userec-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-userec-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.UseRec");
UO.UseRec();
```

<a name="uo-userec-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Ripete il comando legacy salvato UO.

```csharp
UO.SetRec();
UO.Light(15);
UO.UseRec();
```

<a name="uo-userec-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- TryDeserializeRecordedLegacyAction controlla il prefisso YOKOREC1 e gli argomenti digitati. Voce nessuna/non valida: messaggio locale, nessuna azione. Una voce valida chiama ExecuteLegacyManualAlias con il nome e gli argomenti salvati.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetRec();
    UO.Sound(0x0040);
    UO.Wait(250);
    UO.UseRec();
    return null;
}
```

<a name="uo-userec-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Il flag replayingLegacyAction protegge il replay dalla scrittura stessa e viene cancellato `finally`, anche in caso di errore. La voce non viene cancellata dopo aver ripetuto: UseRec può essere richiamato nuovamente. I nomi/serial vengono risolti in base ai tipi salvati e al mondo attuale.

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
        UO.SetRec();
        UO.Light(15);
        UO.UseRec();
        UO.Wait(250);
        UO.UseRec();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-userec-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="uo-userec-uouserec--uouserec"></a>
#### `UO.UseRec()` — `UO.UseRec()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-3).
- [`InjectionScript.Runtime.InjectionApiUO.TryDeserializeRecordedLegacyAction`](IT-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuotrydeserializerecordedlegacyaction): `TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments)`.
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias): `ExecuteLegacyManualAlias(recordedName, recordedArguments)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "userec":

                    if (!TryDeserializeRecordedLegacyAction(state.RecordedAction, out string recordedName, out InjectionValue[] recordedArguments))

                    {

                        if (bridge != null) SystemMessage("UseRec: no recorded UO action is available. Call UO.SetRec() before the action to record.");

                        break;

                    }

                    replayingLegacyAction = true;

                    try

                    {

                        ExecuteLegacyManualAlias(recordedName, recordedArguments);

                    }

                    finally

                    {

                        replayingLegacyAction = false;

                    }

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
