# Comandi UO 1

<a name="entry-api-uo-activatehandle"></a>

[Українська](UO-Commands-01#entry-api-uo-activatehandle) · [Русский](RU-UO-Commands-01#entry-api-uo-activatehandle) · [English](EN-UO-Commands-01#entry-api-uo-activatehandle) · [Deutsch](DE-UO-Commands-01#entry-api-uo-activatehandle) · [Français](FR-UO-Commands-01#entry-api-uo-activatehandle) · [Italiano](IT-UO-Commands-01#entry-api-uo-activatehandle) · [Español](ES-UO-Commands-01#entry-api-uo-activatehandle) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-activatehandle) · [日本語](JA-UO-Commands-01#entry-api-uo-activatehandle) · [한국어](KO-UO-Commands-01#entry-api-uo-activatehandle)

<a name="entry-api-uo-activatehandle-uoactivatehandle"></a>
## UO.ActivateHandle

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-activatehandle-firme-c"></a>
### Firme C

```csharp
void UO.ActivateHandle();
```

Richiede a Windows/SDL di portare in primo piano la finestra del client corrente. Non ci sono argomenti né risultati. Questo è un comando della finestra, non un oggetto, un'abilità o un'applicazione di destinazione; la messa a fuoco effettiva dipende dal sistema di finestre.

<a name="entry-api-uo-activatehandle-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-activatehandle-valore-restituito"></a>
### Valore restituito

`void`. La chiamata richiede solo l'attivazione della finestra; non riconosce che il sistema a finestre lo ha portato in primo piano.

<a name="entry-api-uo-activatehandle-comportamento"></a>
### Comportamento

- Il client apre la finestra di visualizzazione del gioco tramite SDL. Il comando non invia un pacchetto di gioco né esegue un'azione nel mondo. Una finestra ridotta a icona o limitazioni del sistema di finestre potrebbero impedire l'effettiva messa a fuoco.
- RequireGameView richiede Client.Game. Se la finestra grafica ClassicUO non è aperta, il ponte lancia InvalidOperationException. SDL_RaiseWindow richiede l'apertura di una finestra esistente; La decisione sulla messa a fuoco è lasciata al sistema a finestre.

<a name="entry-api-uo-activatehandle-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-activatehandle-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.ActivateHandle");
UO.ActivateHandle();
```

<a name="entry-api-uo-activatehandle-1-richiedere-che-la-finestra-del-client-venga-portata-in-primo-piano---sceneggiatura-diretta"></a>
#### 1. Richiedere che la finestra del client venga portata in primo piano. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiedere che la finestra del client venga portata in primo piano.

```csharp
UO.ActivateHandle();
```

<a name="entry-api-uo-activatehandle-2-non-richiedere-il-focus-della-finestra-prima-di-connetterti-al-gioco---funzione-di-script"></a>
#### 2. Non richiedere il focus della finestra prima di connetterti al gioco. - funzione di script

**Parametri e flusso di esecuzione:**

- Non richiedere il focus della finestra prima di connetterti al gioco.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-activatehandle-3-avvolgi-lazione-della-finestra-in-una-procedura-riutilizzabile---lezione-di-sceneggiatura"></a>
#### 3. Avvolgi l'azione della finestra in una procedura riutilizzabile. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Avvolgi l'azione della finestra in una procedura riutilizzabile.
- Eseguire la richiesta tramite una procedura ausiliaria.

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
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-activatehandle-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-activatehandle-uoactivatehandle--uoactivatehandle"></a>
#### `UO.ActivateHandle()` — `UO.ActivateHandle()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ActivateHandle`](IT-Runtime-Helpers-2#helper-29cd54cec880ce23).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle`](IT-Runtime-Helpers-6#helper-6051ff22f14bcce9): `bridge.ActivateHandle()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => bridge.ActivateHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addchatuserignore"></a>

[Українська](UO-Commands-01#entry-api-uo-addchatuserignore) · [Русский](RU-UO-Commands-01#entry-api-uo-addchatuserignore) · [English](EN-UO-Commands-01#entry-api-uo-addchatuserignore) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addchatuserignore) · [Français](FR-UO-Commands-01#entry-api-uo-addchatuserignore) · [Italiano](IT-UO-Commands-01#entry-api-uo-addchatuserignore) · [Español](ES-UO-Commands-01#entry-api-uo-addchatuserignore) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addchatuserignore) · [日本語](JA-UO-Commands-01#entry-api-uo-addchatuserignore) · [한국어](KO-UO-Commands-01#entry-api-uo-addchatuserignore)

<a name="entry-api-uo-addchatuserignore-uoaddchatuserignore"></a>
## UO.AddChatUserIgnore

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-addchatuserignore-firme-c"></a>
### Firme C

```csharp
void UO.AddChatUserIgnore(object? userName);
```

Aggiunge il nome del mittente all'elenco di filtraggio dei messaggi di registro locale. Il filtro opera su questo client e non invia una richiesta al server.

<a name="entry-api-uo-addchatuserignore-parametri"></a>
### Parametri

- `userName` è il nome del mittente del registro. Un valore vuoto o contenente spazi viene ignorato; gli spazi sul bordo vengono rimossi.

<a name="entry-api-uo-addchatuserignore-valore-restituito"></a>
### Valore restituito

`void`. Il comando non restituisce un'aggiunta riuscita.

<a name="entry-api-uo-addchatuserignore-comportamento"></a>
### Comportamento

- Il confronto dei nomi del mittente non fa distinzione tra maiuscole e minuscole. I messaggi provenienti da un nome corrispondente vengono nascosti da un filtro di registro locale; Questo non blocca un giocatore sul server. `UO.ClearChatUserIgnore()` cancella l'intero elenco locale dei nomi. La cancellazione del filtro non ripristina i record che sono già stati esclusi dalla visualizzazione.

<a name="entry-api-uo-addchatuserignore-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-addchatuserignore-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddChatUserIgnore");
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="entry-api-uo-addchatuserignore-1-nascondi-le-nuove-voci-di-registro-con-questo-nome-nel-tenant-corrente---sceneggiatura-diretta"></a>
#### 1. Nascondi le nuove voci di registro con questo nome nel tenant corrente. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Nascondi le nuove voci di registro sotto questo nome nel tenant corrente.

```csharp
UO.AddChatUserIgnore("ExampleVendor");
```

<a name="entry-api-uo-addchatuserignore-2-passa-il-nome-tramite-una-variabile-stringa---funzione-di-script"></a>
#### 2. Passa il nome tramite una variabile stringa. - funzione di script

**Parametri e flusso di esecuzione:**

- Passa il nome tramite una variabile stringa.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var sender = "ExampleVendor";
    UO.AddChatUserIgnore(sender);
    return null;
}
```

<a name="entry-api-uo-addchatuserignore-3-aggiungi-due-nomi-al-filtro-locale-la-chiamata-non-li-blocca-sul-server---lezione-di-sceneggiatura"></a>
#### 3. Aggiungi due nomi al filtro locale; la chiamata non li blocca sul server. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Aggiungi due nomi al filtro locale; la chiamata non li blocca sul server.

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
        UO.AddChatUserIgnore("ExampleVendor");
        UO.AddChatUserIgnore("ExamplePlayer");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addchatuserignore-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-addchatuserignore-uoaddchatuserignoreusername--uoaddchatuserignoreany"></a>
#### `UO.AddChatUserIgnore(userName)` — `UO.AddChatUserIgnore(Any)`

**Parametri:** `userName` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-0#helper-09563d39850bb9de).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddChatUserIgnore`](IT-Runtime-Helpers-6#helper-6aed3108867cf0c8): `bridge.AddChatUserIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-adddir"></a>

<a name="entry-api-uo-adddir-uoadddir"></a>
## UO.AddDir

[Українська](UO-Topic-movement#uo-adddir) · [Русский](RU-UO-Topic-movement#uo-adddir) · [English](EN-UO-Topic-movement#uo-adddir) · [Deutsch](DE-UO-Topic-movement#uo-adddir) · [Français](FR-UO-Topic-movement#uo-adddir) · [Italiano](IT-UO-Topic-movement#uo-adddir) · [Español](ES-UO-Topic-movement#uo-adddir) · [繁體中文](ZH-TW-UO-Topic-movement#uo-adddir) · [日本語](JA-UO-Topic-movement#uo-adddir) · [한국어](KO-UO-Topic-movement#uo-adddir)

<a name="entry-api-uo-adddir-uo-adddir-firme-c"></a>
<a name="entry-api-uo-adddir-firme-c"></a>
### Firme C

```csharp
void UO.AddDir(object? directions);
```

<a name="entry-api-uo-adddir-uo-adddir-parametri"></a>
<a name="entry-api-uo-adddir-parametri"></a>
### Parametri

- `directions` è una stringa salvata nell'elenco legacy. Il significato e il formato del valore dipendono dallo script compatibile che lo utilizza.

<a name="entry-api-uo-adddir-uo-adddir-valore-restituito"></a>
<a name="entry-api-uo-adddir-valore-restituito"></a>
### Valore restituito

`void`. L'iscrizione aggiunta non costituisce conferma del movimento.

<a name="entry-api-uo-adddir-uo-adddir-comportamento"></a>
<a name="entry-api-uo-adddir-comportamento"></a>
### Comportamento

- Il valore viene aggiunto all'elenco `AddDir` dello stato di runtime corrente. La chiamata stessa non trasmette un pacchetto di movimento, non sposta il carattere e non dispone di un getter pubblico documentato per leggere questo elenco.

<a name="entry-api-uo-adddir-uo-adddir-script-c-autonomi"></a>
<a name="entry-api-uo-adddir-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-adddir-uo-adddir-esempio-semplice"></a>
<a name="entry-api-uo-adddir-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddDir");
UO.AddDir("E");
```

<a name="entry-api-uo-adddir-uo-adddir-1-salva-la-direzione-come-voce-compatibile-con-la-versione-precedente-senza-spostare-il-personaggio---sceneggiatura-diretta"></a>
<a name="entry-api-uo-adddir-1-salva-la-direzione-come-voce-compatibile-con-la-versione-precedente-senza-spostare-il-personaggio---sceneggiatura-diretta"></a>
#### 1. Salva la direzione come voce compatibile con la versione precedente senza spostare il personaggio. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Salva la direzione come voce compatibile con la versione precedente senza spostare il personaggio.

```csharp
UO.AddDir("E");
```

<a name="entry-api-uo-adddir-uo-adddir-2-passa-il-valore-dalla-variabile-allelenco-legacy-adddir---funzione-di-script"></a>
<a name="entry-api-uo-adddir-2-passa-il-valore-dalla-variabile-allelenco-legacy-adddir---funzione-di-script"></a>
#### 2. Passa il valore dalla variabile all'elenco legacy AddDir. - funzione di script

**Parametri e flusso di esecuzione:**

- Passa il valore dalla variabile all'elenco legacy AddDir.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var directionEntry = "north-east";
    UO.AddDir(directionEntry);
    return null;
}
```

<a name="entry-api-uo-adddir-uo-adddir-3-ogni-chiamata-aggiunge-unaltra-voce-di-stringa-allo-stato-di-runtime---lezione-di-sceneggiatura"></a>
<a name="entry-api-uo-adddir-3-ogni-chiamata-aggiunge-unaltra-voce-di-stringa-allo-stato-di-runtime---lezione-di-sceneggiatura"></a>
#### 3. Ogni chiamata aggiunge un'altra voce di stringa allo stato di runtime. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Ogni chiamata aggiunge un'altra voce di stringa allo stato di runtime.
- Anche la procedura ausiliaria non invia un comando di movimento.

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
        AddLegacyDirection("W");
        return null;
    }

    void AddLegacyDirection(dynamic entry)
    {
        UO.AddDir(entry);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-adddir-uo-adddir-implementazione-del-comando"></a>
<a name="entry-api-uo-adddir-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-adddir-uo-adddir-uoadddirdirections--uoadddirany"></a>
<a name="entry-api-uo-adddir-uoadddirdirections--uoadddirany"></a>
#### `UO.AddDir(directions)` — `UO.AddDir(Any)`

**Parametri:** `directions` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-6#helper-685bbe2236caf830).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](IT-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-adddir-uo-addstep"></a>


<a name="entry-api-uo-addfigure"></a>

[Українська](UO-Commands-01#entry-api-uo-addfigure) · [Русский](RU-UO-Commands-01#entry-api-uo-addfigure) · [English](EN-UO-Commands-01#entry-api-uo-addfigure) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addfigure) · [Français](FR-UO-Commands-01#entry-api-uo-addfigure) · [Italiano](IT-UO-Commands-01#entry-api-uo-addfigure) · [Español](ES-UO-Commands-01#entry-api-uo-addfigure) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addfigure) · [日本語](JA-UO-Commands-01#entry-api-uo-addfigure) · [한국어](KO-UO-Commands-01#entry-api-uo-addfigure)

<a name="entry-api-uo-addfigure-uoaddfigure"></a>
## UO.AddFigure

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-addfigure-firme-c"></a>
### Firme C

```csharp
dynamic UO.AddFigure(object? figure);
```

Aggiunge una figura locale alla mappa del mondo ClassicUO e restituisce il suo ID. La figura viene memorizzata sul lato client, il server di gioco non viene informato.

<a name="entry-api-uo-addfigure-parametri"></a>
### Parametri

<a name="entry-api-uo-addfigure-valore-restituito"></a>
### Valore restituito

`int` è il positivo ID della cifra aggiunta. Se i dati della cifra non sono corretti o la carta si rifiuta di aggiungerla, viene restituito `0`. Trasferisci il ID ricevuto su `UO.UpdateFigure` o `UO.RemoveFigure`.

<a name="entry-api-uo-addfigure-comportamento"></a>
### Comportamento

- Crea una figura locale per `WorldMapGump`. Sono supportati linea, ellisse, rettangolo, freccia direzionale e testo. Le coordinate `fcWorld` seguono la trasformazione e la scala della mappa; `fcScreen` sono misurati rispetto alla finestra della mappa. Vengono visualizzate le forme per la sfaccettatura selezionata.

Formato array: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. `kind`: `0` linea, `1` ellisse, `2` rettangolo, `3` freccia direzionale, `4` testo. `coord`: schermata `0` world, `1`. `color` utilizza l'ordine dei byte Delphi `TColor` (`0x00BBGGRR`). Per una freccia con coordinate mondiali e `x2=0,y2=0`, il punto iniziale è il carattere corrente. Gli storici `brushColor` e `brushStyle` sono adottati per compatibilità; l'ombreggiatura visiva non garantisce una corrispondenza completa con Delphi.

La figura rimane nella raccolta del cliente finché non viene eliminata/eliminata o il processo termina. Cambiando faccetta si nascondono solo le figure appartenenti ad un'altra faccetta.
- È accettato un minimo di campi 9. Se manca worldNum viene utilizzata la carta corrente; senza testo, viene presa una stringa vuota. il tipo è limitato a 0..4, coordinata - 0..1; altri significati danno 0. Negativo worldNum consente la visualizzazione su qualsiasi aspetto. Il contatore ID viene incrementato prima che venga controllato SetBadNewbieMapFigure, quindi un pezzo rifiutato può lasciare uno spazio vuoto in ID. Raccolta WorldMapGump statico in corso; gli script regolari di un gestore utilizzano uno stato di runtime persistente comune.
- brushColor e brushStyle vengono salvati nella voce, ma il renderer corrente non li utilizza. La linea e il rettangolo vengono disegnati come un contorno; l'ellisse è composta da segmenti 32. La firma del testo viene disegnata solo per kind=4; altri tipi non lo emettono. color specifica il contorno nel formato COLORREF 0x00BBGGRR.

<a name="entry-api-uo-addfigure-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-addfigure-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-addfigure-1-contorno-rosso-di-un-rettangolo-sulla-mappa-di-gioco---script-diretto"></a>
#### 1. Contorno rosso di un rettangolo sulla mappa di gioco - script diretto

**Parametri e flusso di esecuzione:**

- kind=2 disegna un contorno rosso. Il campo testo con il valore Area viene salvato, ma per questa tipologia l'etichetta non viene disegnata; il testo restituisce kind=4.

```csharp
dynamic[] fig = new dynamic[checked((int)(11) + 1)];
fig[0] = 2;
fig[1] = 0;
fig[2] = UO.GetX("self")-3;
fig[3] = UO.GetY("self")-3;
fig[4] = UO.GetX("self")+3;
fig[5] = UO.GetY("self")+3;
fig[6] = 0;
fig[7] = 1;
fig[8] = 255;
fig[9] = UO.WorldNum();
fig[10] = "Area";
var figureId = UO.AddFigure(fig);
```

<a name="entry-api-uo-addfigure-2-una-freccia-che-va-da-un-personaggio-a-un-punto-sulla-mappa-di-gioco-una-funzione-dello-script"></a>
#### 2. Una freccia che va da un personaggio a un punto sulla mappa di gioco: una funzione dello script

**Parametri e flusso di esecuzione:**

- Con le coordinate world e x2=0,y2=0 l'origine della freccia viene presa dalla posizione del carattere quando viene disegnata. il testo con il valore East per kind=3 non viene restituito.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] dirFig = new dynamic[checked((int)(11) + 1)];
    dirFig[0] = 3;
    dirFig[1] = 0;
    dirFig[2] = UO.GetX("self") + 10;
    dirFig[3] = UO.GetY("self");
    dirFig[4] = 0;
    dirFig[5] = 0;
    dirFig[6] = 0;
    dirFig[7] = 1;
    dirFig[8] = 65280;
    dirFig[9] = UO.WorldNum();
    dirFig[10] = "East";
    var arrowId = UO.AddFigure(dirFig);
    return null;
}
```

<a name="entry-api-uo-addfigure-3-crea-una-linea-blu-tra-due-punti-della-sfaccettatura-corrente---lezione-di-sceneggiatura"></a>
#### 3. Crea una linea blu tra due punti della sfaccettatura corrente. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Crea una linea blu tra due punti della sfaccettatura corrente.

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
        dynamic[] lineFig = new dynamic[checked((int)(11) + 1)];
        lineFig[0] = 0;
        lineFig[1] = 0;
        lineFig[2] = UO.GetX("self");
        lineFig[3] = UO.GetY("self");
        lineFig[4] = UO.GetX("self") + 8;
        lineFig[5] = UO.GetY("self");
        lineFig[6] = 0;
        lineFig[7] = 1;
        lineFig[8] = 16711680;
        lineFig[9] = UO.WorldNum();
        lineFig[10] = "";
        var lineId = UO.AddFigure(lineFig);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addfigure-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-addfigure-uoaddfigurefigure--uoaddfigureany"></a>
#### `UO.AddFigure(figure)` — `UO.AddFigure(Any)`

**Parametri:** `figure` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-9#helper-94fcaa9dd57afb0a).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](IT-Runtime-Helpers-3#helper-35cf24539e81de11): `TryMapFigureArg(0, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](IT-Runtime-Helpers-7#helper-75867d3798246055): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](IT-Runtime-Helpers-8#helper-82885928c6e118ce): `SerializeMapFigure(figure, figureText)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "addfigure":

                {

                    if (!TryMapFigureArg(0, out int[] figure, out string figureText))

                        return InjectionValue.Zero;

                    int id = state.NextMapFigureId++;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.Zero;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return new InjectionValue(id);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addfindlist"></a>

[Українська](UO-Commands-01#entry-api-uo-addfindlist) · [Русский](RU-UO-Commands-01#entry-api-uo-addfindlist) · [English](EN-UO-Commands-01#entry-api-uo-addfindlist) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addfindlist) · [Français](FR-UO-Commands-01#entry-api-uo-addfindlist) · [Italiano](IT-UO-Commands-01#entry-api-uo-addfindlist) · [Español](ES-UO-Commands-01#entry-api-uo-addfindlist) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addfindlist) · [日本語](JA-UO-Commands-01#entry-api-uo-addfindlist) · [한국어](KO-UO-Commands-01#entry-api-uo-addfindlist)

<a name="entry-api-uo-addfindlist-uoaddfindlist"></a>
## UO.AddFindList

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-addfindlist-firme-c"></a>
### Firme C

```csharp
void UO.AddFindList(object? list, object? @type);
void UO.AddFindList(object? list, object? @type, object? color);
```

Aggiunge la regola type/hue all'insieme denominato per UO.FindList. Il set consente di cercare ripetutamente diversi tipi di oggetti o cellulari e di impostare la priorità dei tipi in base all'ordine di aggiunta.

<a name="entry-api-uo-addfindlist-parametri"></a>
### Parametri

- `list` — Il nome del set di regole, ad esempio "bottino". Passa la stringa senza |: questo carattere viene utilizzato come separatore all'interno del record. Il nome non fa distinzione tra maiuscole e minuscole. Questo non è un contenitore serial o un array di elementi trovati.
- `type` - Immagine/type di un oggetto o body mobile, non il suo serial. Tipicamente int 0..65535, incluso 0x0EED; -1 o 0xFFFF significa qualsiasi type durante la ricerca. Fornire un valore per voce. Diversi tipi vengono aggiunti da chiamate separate.
- `color` — Tonalità di un oggetto/corpo, non RGB. int 0..65535; 0 - normale hue 0, -1 o 0xFFFF - qualsiasi. In AddFindList, saltare il colore significa qualsiasi hue durante la ricerca.

<a name="entry-api-uo-addfindlist-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito. Non assegnare la chiamata a una variabile e non testarla su true/1. Lo stato delle definizioni può essere dedotto UO.InfoFindList(); la ricerca stessa viene avviata separatamente tramite UO.FindList().

<a name="entry-api-uo-addfindlist-comportamento"></a>
### Comportamento

- Le definizioni sono nello stato del runtime dello script specificato. Un altro runtime indipendente ha il proprio set; chiudendo la finestra IDE non si cancellano queste regole. Questo non è un file di impostazioni o un elenco di oggetti di gioco globali.
- AddFindList aggiunge la voce alla fine; le ripetizioni non vengono cancellate. Per riapprovvigionare il tuo kit, chiama prima ClearFindList("nome"). La modifica delle definizioni non cancella FindItem/FindCount/GetFoundItems che sono già state ricevute.
- Il record memorizza i campi di testo. Il letterale numerico 0x0EED è memorizzato come "3821", la stringa "0x0EED" è memorizzata come "0x0EED". La ricerca converte entrambe le opzioni in un numero e DeleteFindList confronta il testo memorizzato. Utilizza lo stesso modulo per aggiungere ed eliminare.
- Il nome sconosciuto in FindList non è un set registrato vuoto: il motore tenta di analizzarlo come un elenco di tipi numerici. Un nome non numerico provoca un errore di conversione. Dopo aver eliminato l'ultima voce, crea un nuovo set prima di cercare quel nome.
- Gli argomenti vengono memorizzati immediatamente; il controllo numerico type/hue viene eseguito a FindList. AddFindList non cerca, trasporta oggetti o aggiunge serial a Ignore.

<a name="entry-api-uo-addfindlist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-addfindlist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddFindList");
UO.AddFindList("simple_loot", 0x0EED);
```

<a name="entry-api-uo-addfindlist-1-prepara-il-tuo-set-di-bottino-e-ottieni-risultati-script-diretto"></a>
#### 1. Prepara il tuo set di bottino e ottieni risultati: script diretto

**Parametri e flusso di esecuzione:**

- 0x0EED è oro, 0x0F7A è il secondo graphic del set. Per gli altri dati del server, sostituire la grafica. La procedura completa BuildLoot è riportata sopra.
- FindCount(item) legge il numero di unità di un particolare stack; GetFoundItems contiene serial distinti. Questo esempio non esegue alcun trasferimento.

```csharp
BuildLoot();
var first = UO.FindList("loot", "ground", 2, -1, false, 5, false);
if (Truth(first == ""))
{
    UO.Print("No matching loot nearby");
    return null;
}
var items = UO.GetFoundItems();
foreach (var item in items)
{
    UO.Print(UO.GetName(item) + " | stack: " + Convert.ToString(UO.FindCount(item)));
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addfindlist-2-cerca-nello-zaino-solo-un-capo-del-colore-desiderato---funzione-script"></a>
#### 2. Cerca nello zaino solo un capo del colore desiderato - funzione script

**Parametri e flusso di esecuzione:**

- filtri 0x0044 hue; questo non è serial. backpack ricerca il contenuto diretto dello zaino. AddObject salva l'oggetto selezionato con un nome in questo runtime.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ClearFindList("colored");
    UO.AddFindList("colored", 0x0EED, 0x0044);
    var first = UO.FindList("colored", "backpack");
    if (Truth(first != ""))
    {
        UO.AddObject("colored_item", first);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addfindlist-3-tipi-di-corporatura-e-molteplici-valori-di-notorietà-classe-di-script"></a>
#### 3. Tipi di corporatura e molteplici valori di notorietà: classe di script

**Parametri e flusso di esecuzione:**

- In ogni voce, il colore mancante significa qualsiasi hue. La riga "5|6" consente due codici di notorietà; questo filtro esclude gli articoli normali. La ricerca non attacca né lancia Follow.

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
        UO.ClearFindList("watch");
        UO.AddFindList("watch", 0x0190);
        UO.AddFindList("watch", 0x0191);
        var nearby = UO.FindList("watch", "ground", 12, "5|6", true, 10);
        if (Truth(nearby != ""))
        {
            UO.AddObject("watched_mobile", nearby);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addfindlist-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-addfindlist-uoaddfindlistlist-type--uoaddfindlistanyany"></a>
#### `UO.AddFindList(list, type)` — `UO.AddFindList(Any,Any)`

**Parametri:** `list` (Any), `type` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-B#helper-b41c58a2edb04908).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](IT-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<a name="entry-api-uo-addfindlist-uoaddfindlistlist-type-color--uoaddfindlistanyanyany"></a>
#### `UO.AddFindList(list, type, color)` — `UO.AddFindList(Any,Any,Any)`

**Parametri:** `list` (Any), `type` (Any), `color` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-B#helper-b41c58a2edb04908).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](IT-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addgate"></a>

[Українська](UO-Commands-01#entry-api-uo-addgate) · [Русский](RU-UO-Commands-01#entry-api-uo-addgate) · [English](EN-UO-Commands-01#entry-api-uo-addgate) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addgate) · [Français](FR-UO-Commands-01#entry-api-uo-addgate) · [Italiano](IT-UO-Commands-01#entry-api-uo-addgate) · [Español](ES-UO-Commands-01#entry-api-uo-addgate) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addgate) · [日本語](JA-UO-Commands-01#entry-api-uo-addgate) · [한국어](KO-UO-Commands-01#entry-api-uo-addgate)

<a name="entry-api-uo-addgate-uoaddgate"></a>
## UO.AddGate

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-addgate-firme-c"></a>
### Firme C

```csharp
void UO.AddGate(object? bookSerial);
```

<a name="entry-api-uo-addgate-parametri"></a>
### Parametri

- `bookSerial` è un valore identificativo che lo script compatibile salva come voce dell'elenco legacy. Al momento dell'esecuzione corrente, il valore viene serializzato in una stringa; Il comando non verifica l'esistenza di un oggetto nel mondo.

<a name="entry-api-uo-addgate-valore-restituito"></a>
### Valore restituito

`void`. Il team non conferma la disponibilità del libro o la creazione del portale di gioco.

<a name="entry-api-uo-addgate-comportamento"></a>
### Comportamento

- Il valore viene aggiunto all'elenco `AddGate` dello stato di runtime corrente. In ClassicUO, questo elenco di compatibilità non attiva un'azione di gioco e non dispone di un getter pubblico documentato da leggere.

<a name="entry-api-uo-addgate-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-addgate-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddGate");
UO.AddGate("0x40012345");
```

<a name="entry-api-uo-addgate-1-salva-lid-come-dati-legacy-senza-aprire-il-cancello---sceneggiatura-diretta"></a>
#### 1. Salva l'ID come dati legacy senza aprire il cancello. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Salva l'ID come dati legacy senza aprire il cancello.

```csharp
UO.AddGate("0x40012345");
```

<a name="entry-api-uo-addgate-2-utilizza-il-valore-della-stringa-passata-a-uno-script-compatibile---funzione-di-script"></a>
#### 2. Utilizza il valore della stringa passata a uno script compatibile. - funzione di script

**Parametri e flusso di esecuzione:**

- Utilizza il valore della stringa passata a uno script compatibile.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bookSerial = "0x40012345";
    UO.AddGate(bookSerial);
    return null;
}
```

<a name="entry-api-uo-addgate-3-scrivere-il-valore-nellelenco-di-runtime-addgate---lezione-di-sceneggiatura"></a>
#### 3. Scrivere il valore nell'elenco di runtime AddGate. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Scrivere il valore nell'elenco di runtime AddGate.
- La chiamata memorizza i dati di compatibilità; non usa il libro al mondo.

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
        RememberGateBook("0x40012345");
        return null;
    }

    void RememberGateBook(dynamic bookSerial)
    {
        UO.AddGate(bookSerial);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addgate-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-addgate-uoaddgatebookserial--uoaddgateany"></a>
#### `UO.AddGate(bookSerial)` — `UO.AddGate(Any)`

**Parametri:** `bookSerial` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-1#helper-1114d0aca126fde8).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](IT-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addgumpignorebyid"></a>

[Українська](UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Русский](RU-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [English](EN-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Français](FR-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Italiano](IT-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [Español](ES-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [日本語](JA-UO-Commands-01#entry-api-uo-addgumpignorebyid) · [한국어](KO-UO-Commands-01#entry-api-uo-addgumpignorebyid)

<a name="entry-api-uo-addgumpignorebyid-uoaddgumpignorebyid"></a>
## UO.AddGumpIgnoreByID

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-addgumpignorebyid-firme-c"></a>
### Firme C

```csharp
void UO.AddGumpIgnoreByID(object? id);
```

Aggiunge il gump numerico ID all'elenco delle eccezioni locali utilizzato da `UO.GetGumpInfo`.

<a name="entry-api-uo-addgumpignorebyid-parametri"></a>
### Parametri

- `id` è un gump numerico ID che restituisce `UO.GetGumpInfo`.

<a name="entry-api-uo-addgumpignorebyid-valore-restituito"></a>
### Valore restituito

`void`. L'aggiunta di ID non chiude la finestra né conferma che il server l'ha elaborato.

<a name="entry-api-uo-addgumpignorebyid-comportamento"></a>
### Comportamento

<a name="entry-api-uo-addgumpignorebyid-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-addgumpignorebyid-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddGumpIgnoreByID");
UO.AddGumpIgnoreByID(123);
```

<a name="entry-api-uo-addgumpignorebyid-1-elimina-il-gump-con-id-123-dal-risultato-di-uogetgumpinfo---sceneggiatura-diretta"></a>
#### 1. Elimina il gump con ID 123 dal risultato di UO.GetGumpInfo. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Elimina il gump con ID 123 dal risultato di UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreByID(123);
```

<a name="entry-api-uo-addgumpignorebyid-2-memorizza-id-in-una-variabile-prima-di-lanciare-leccezione---funzione-di-script"></a>
#### 2. Memorizza ID in una variabile prima di lanciare l'eccezione. - funzione di script

**Parametri e flusso di esecuzione:**

- Memorizza ID in una variabile prima di lanciare l'eccezione.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ignoredId = 123;
    UO.AddGumpIgnoreByID(ignoredId);
    return null;
}
```

<a name="entry-api-uo-addgumpignorebyid-3-aggiungi-un-po-di-id-ogni-eccezione-influisce-su-getgumpinfo---lezione-di-sceneggiatura"></a>
#### 3. Aggiungi un po' di ID; ogni eccezione influisce su GetGumpInfo. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Aggiungi un po' di ID; ogni eccezione influisce su GetGumpInfo.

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
        UO.AddGumpIgnoreByID(123);
        UO.AddGumpIgnoreByID(456);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addgumpignorebyid-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-addgumpignorebyid-uoaddgumpignorebyidid--uoaddgumpignorebyidany"></a>
#### `UO.AddGumpIgnoreByID(id)` — `UO.AddGumpIgnoreByID(Any)`

**Parametri:** `id` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-2#helper-2a3188f0d83c8372).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyid": state.IgnoredGumpIds.Add(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addgumpignorebyserial"></a>

[Українська](UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Русский](RU-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [English](EN-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Français](FR-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Italiano](IT-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [Español](ES-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [日本語](JA-UO-Commands-01#entry-api-uo-addgumpignorebyserial) · [한국어](KO-UO-Commands-01#entry-api-uo-addgumpignorebyserial)

<a name="entry-api-uo-addgumpignorebyserial-uoaddgumpignorebyserial"></a>
## UO.AddGumpIgnoreBySerial

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-addgumpignorebyserial-firme-c"></a>
### Firme C

```csharp
void UO.AddGumpIgnoreBySerial(object? serial);
```

Aggiunge il serial gump all'elenco delle eccezioni locali utilizzato da `UO.GetGumpInfo`.

<a name="entry-api-uo-addgumpignorebyserial-parametri"></a>
### Parametri

- `serial` è un gump numerico serial che restituisce `UO.GetGumpInfo`.

<a name="entry-api-uo-addgumpignorebyserial-valore-restituito"></a>
### Valore restituito

`void`. L'aggiunta di serial non chiude la finestra né conferma che il server l'ha elaborato.

<a name="entry-api-uo-addgumpignorebyserial-comportamento"></a>
### Comportamento

<a name="entry-api-uo-addgumpignorebyserial-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-addgumpignorebyserial-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddGumpIgnoreBySerial");
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="entry-api-uo-addgumpignorebyserial-1-elimina-il-gump-con-serial-1073741824-dal-risultato-uogetgumpinfo---sceneggiatura-diretta"></a>
#### 1. Elimina il gump con serial 1073741824 dal risultato UO.GetGumpInfo. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Elimina il gump con serial 1073741824 dal risultato UO.GetGumpInfo.

```csharp
UO.AddGumpIgnoreBySerial(1073741824);
```

<a name="entry-api-uo-addgumpignorebyserial-2-passa-serial-dalla-variabile---funzione-di-script"></a>
#### 2. Passa serial dalla variabile. - funzione di script

**Parametri e flusso di esecuzione:**

- Passa serial dalla variabile.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var ignoredSerial = 1073741824;
    UO.AddGumpIgnoreBySerial(ignoredSerial);
    return null;
}
```

<a name="entry-api-uo-addgumpignorebyserial-3-elimina-due-gump-serial-dalloutput-di-getgumpinfo---lezione-di-sceneggiatura"></a>
#### 3. Elimina due gump serial dall'output di GetGumpInfo. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Elimina due gump serial dall'output di GetGumpInfo.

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
        UO.AddGumpIgnoreBySerial(1073741824);
        UO.AddGumpIgnoreBySerial(1073741825);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addgumpignorebyserial-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-addgumpignorebyserial-uoaddgumpignorebyserialserial--uoaddgumpignorebyserialany"></a>
#### `UO.AddGumpIgnoreBySerial(serial)` — `UO.AddGumpIgnoreBySerial(Any)`

**Parametri:** `serial` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-7#helper-7f1675c567b2c112).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "addgumpignorebyserial": state.IgnoredGumpSerials.Add(Arg(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addignorelist"></a>

[Українська](UO-Commands-01#entry-api-uo-addignorelist) · [Русский](RU-UO-Commands-01#entry-api-uo-addignorelist) · [English](EN-UO-Commands-01#entry-api-uo-addignorelist) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addignorelist) · [Français](FR-UO-Commands-01#entry-api-uo-addignorelist) · [Italiano](IT-UO-Commands-01#entry-api-uo-addignorelist) · [Español](ES-UO-Commands-01#entry-api-uo-addignorelist) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addignorelist) · [日本語](JA-UO-Commands-01#entry-api-uo-addignorelist) · [한국어](KO-UO-Commands-01#entry-api-uo-addignorelist)

<a name="entry-api-uo-addignorelist-uoaddignorelist"></a>
## UO.AddIgnoreList

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-addignorelist-firme-c"></a>
### Firme C

```csharp
void UO.AddIgnoreList(object? list, object? @type);
void UO.AddIgnoreList(object? list, object? @type, object? color);
```

Prepara un insieme di cose con nome che dovrebbero essere saltate durante la ricerca: ad esempio, non selezionare l'oro o non selezionare cose di un certo colore. La regola è specificata da type e hue, quindi si applica a tutti gli oggetti idonei, compresi quelli apparsi successivamente. Dopo l'impostazione, abilitare la composizione tramite SelectIgnoreList.

<a name="entry-api-uo-addignorelist-parametri"></a>
### Parametri

- `list` — Nome arbitrario non vuoto, ad esempio "loot_skip". Il nome non fa distinzione tra maiuscole e minuscole. Questo non è il nome dell'elemento, non il contenitore serial e non il nome di FindList.
- `type` - Grafico/type di un articolo o body mobile. Ad esempio, 0x0EED è oro, 0x0191 è un corpo umano femminile. Numero o stringa numerica ("0x0EED", "3821"); -1/altro negativo/0xFFFF - qualsiasi type. Non sono ammessi valori superiori a 65535. Per più type aggiungi più regole.
- `color` - Tonalità: 0 - solo non colorato, 0x0044 - esempio di colore esatto; negativo o 0xFFFF - qualsiasi. Non sono ammessi valori superiori a 65535. In Aggiungi il valore predefinito è 1. Type e hue all'interno di una regola sono collegati da una condizione AND; regole diverse - OPPURE.

<a name="entry-api-uo-addignorelist-valore-restituito"></a>
### Valore restituito

void - nessun valore. Utilizzare su una riga separata senza risultato var = e senza selezionare =true. Il comando modifica il filtro locale; non restituisce il numero di elementi e non invia nulla al server.

<a name="entry-api-uo-addignorelist-comportamento"></a>
### Comportamento

- Aggiunge all'elenco specificato dal PRIMO argomento, indipendentemente dall'elenco attualmente selezionato. Le coppie numericamente identiche ripetute non vengono duplicate.
- L'elenco denominato contiene le regole graphic/type + hue, e il normale Ignore contiene lo specifico serial. Si tratta di filtri diversi: vengono combinati quando la ricerca li supporta. Gli oggetti rimangono visibili e accessibili per dirigere UseObject/MoveItem; questo non è Hide o divieto di azioni.
- Il nome dell'elenco non fa distinzione tra maiuscole e minuscole; gli spazi sul bordo vengono rimossi. È attivo un elenco denominato, inizialmente predefinito. AddIgnoreList non lo seleziona automaticamente. SelectIgnoreList("") disabilita solo il filtro indicato.
- Le regole si applicano alle nuove ricerche, inclusi gli elementi caricati DOPO essere stati aggiunti. L'array già ricevuto e il risultato precedente FindCount non vengono ricalcolati fino ad una nuova ricerca. Non selezionare un elenco con la regola -1,-1 a meno che tu non voglia escludere tutto.
- Il filtro prende in considerazione FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx e le selezioni estese GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, dove previsto, bypassa sia serial che type/hue. L'enumerazione completa GetContent/GetEquipment, GetWorldItems() senza argomenti e quella verbale FindMobile(umano,vicino,...) non utilizzano queste regole.
- GetIgnoreList restituisce solo serial aggiunto esplicitamente; le righe dell'elenco denominato non sono incluse in questo array. IgnoreReset cancella l'intero filtro serial, IgnoreOff(serial) rimuove un'eccezione serial; le regole nominate vengono preservate. ClearIgnoreList() senza argomenti cancella entrambe le visualizzazioni.
- Lo stato appartiene allo stato generale degli script del profilo cliente; la modifica influisce su altri script con questo stato. Le impostazioni sono incluse nell'istantanea salvata. Dopo aver modificato le regole, un altro script può già eseguire una ricerca con l'istantanea scattata in precedenza: la ricerca successiva vedrà l'aggiornamento.

<a name="entry-api-uo-addignorelist-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-addignorelist-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddIgnoreList");
UO.AddIgnoreList("simple_skip", 0x0EED);
```

<a name="entry-api-uo-addignorelist-1-salta-tutte-le-pile-doro-durante-la-ricerca-a-terra---sceneggiatura-diretta"></a>
#### 1. Salta tutte le pile d'oro durante la ricerca a terra - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- loot_skip: imposta il nome. Il colore mancante significa qualsiasi hue. FindType restituisce la stringa esadecimale ID oppure la stringa vuota; qui il risultato viene archiviato in next_loot e l'oggetto non viene spostato. La ricerca di terreni può anche trovare mobile.

```csharp
UO.AddIgnoreList("loot_skip", 0x0EED);
UO.SelectIgnoreList("loot_skip");
var item = UO.FindType(-1, -1, "ground");
if (Truth(item == ""))
{
    UO.Print("No unignored ground object found");
    return null;
}
UO.AddObject("next_loot", item);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addignorelist-2-escludi-solo-un-colore-della-veste---funzione-script"></a>
#### 2. Escludi solo un colore della veste - funzione script

**Parametri e flusso di esecuzione:**

- 0x1F03 - graphic vesti; 0x0044 è un esempio di colore protetto. Robu di un'altra ricerca hue consente. Questa è protezione dalla selezione mediante ricerca filtrante, non dal MoveItem diretto tramite il noto ID.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044);
    UO.SelectIgnoreList("keep_colored");
    var robe = UO.FindType(0x1F03, -1, "backpack");
    if (Truth(robe != ""))
    {
        UO.AddObject("candidate_robe", robe);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addignorelist-3-crea-due-set-indipendenti-e-includine-uno-la-classe-script"></a>
#### 3. Crea due set indipendenti e includine uno: la classe script

**Parametri e flusso di esecuzione:**

- Le regole vengono memorizzate in entrambi gli elenchi. Per escludere sia l'oro che le vesti allo stesso tempo, aggiungi entrambi type alla stessa lista.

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
        UO.AddIgnoreList("skip_gold", 0x0EED);
        UO.AddIgnoreList("skip_robes", 0x1F03);
        UO.SelectIgnoreList("skip_gold");
        UO.SelectIgnoreList("skip_robes");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addignorelist-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-addignorelist-uoaddignorelistlist-type--uoaddignorelistanyany"></a>
#### `UO.AddIgnoreList(list, type)` — `UO.AddIgnoreList(Any,Any)`

**Parametri:** `list` (Any), `type` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-5#helper-5c50aff578bce349).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](IT-Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "addignorelist":

                    state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]),

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1);

                    break;
```

<a name="entry-api-uo-addignorelist-uoaddignorelistlist-type-color--uoaddignorelistanyanyany"></a>
#### `UO.AddIgnoreList(list, type, color)` — `UO.AddIgnoreList(Any,Any,Any)`

**Parametri:** `list` (Any), `type` (Any), `color` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-5#helper-5c50aff578bce349).
- [`InjectionScript.Runtime.State.NamedIgnoreLists.Add`](IT-Runtime-Helpers-5#helper-5ac2f359660a5324): `state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]), arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Text`](IT-Runtime-Helpers-D#helper-d6dec8cab8ecb4b7): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[2])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "addignorelist":

                    state.IgnoreTypeLists.Add(Text(0), ResolveType(arguments[1]),

                        arguments.Length > 2 ? NumberConversions.ToInt(arguments[2]) : -1);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addjournalignore"></a>

[Українська](UO-Commands-01#entry-api-uo-addjournalignore) · [Русский](RU-UO-Commands-01#entry-api-uo-addjournalignore) · [English](EN-UO-Commands-01#entry-api-uo-addjournalignore) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addjournalignore) · [Français](FR-UO-Commands-01#entry-api-uo-addjournalignore) · [Italiano](IT-UO-Commands-01#entry-api-uo-addjournalignore) · [Español](ES-UO-Commands-01#entry-api-uo-addjournalignore) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addjournalignore) · [日本語](JA-UO-Commands-01#entry-api-uo-addjournalignore) · [한국어](KO-UO-Commands-01#entry-api-uo-addjournalignore)

<a name="entry-api-uo-addjournalignore-uoaddjournalignore"></a>
## UO.AddJournalIgnore

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-addjournalignore-firme-c"></a>
### Firme C

```csharp
void UO.AddJournalIgnore(object? str);
```

Aggiunge un filtro di testo locale per le voci del registro di gioco ClassicUO.

<a name="entry-api-uo-addjournalignore-parametri"></a>
### Parametri

- `str` - frammento di testo non vuoto da cercare nel testo della registrazione a giornale.

<a name="entry-api-uo-addjournalignore-valore-restituito"></a>
### Valore restituito

`void`. Il comando non restituisce il numero di corrispondenze.

<a name="entry-api-uo-addjournalignore-comportamento"></a>
### Comportamento

- Il testo è tagliato ai bordi; non viene aggiunta alcuna riga vuota. Quando si controlla un record, la ricerca di una sottostringa viene eseguita senza distinzione tra maiuscole e minuscole. La voce corrispondente è nascosta localmente nel registro del client; il server non riceve il filtro. `UO.ClearJournalIgnore()` cancella tutti i filtri di testo aggiunti. Le voci già visualizzate non vengono ripristinate una volta cancellate.

<a name="entry-api-uo-addjournalignore-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-addjournalignore-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddJournalIgnore");
UO.AddJournalIgnore("You see");
```

<a name="entry-api-uo-addjournalignore-1-nascondi-i-nuovi-post-contenenti-questa-frase---sceneggiatura-diretta"></a>
#### 1. Nascondi i nuovi post contenenti questa frase. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Nascondi i nuovi post contenenti questa frase.

```csharp
UO.AddJournalIgnore("You see");
```

<a name="entry-api-uo-addjournalignore-2-il-filtro-cerca-una-sottostringa-che-non-fa-distinzione-tra-maiuscole-e-minuscole---funzione-di-script"></a>
#### 2. Il filtro cerca una sottostringa che non fa distinzione tra maiuscole e minuscole. - funzione di script

**Parametri e flusso di esecuzione:**

- Il filtro cerca una sottostringa che non fa distinzione tra maiuscole e minuscole.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var phrase = "vendor";
    UO.AddJournalIgnore(phrase);
    return null;
}
```

<a name="entry-api-uo-addjournalignore-3-più-chiamate-aggiungono-filtri-di-testo-indipendenti---lezione-di-sceneggiatura"></a>
#### 3. Più chiamate aggiungono filtri di testo indipendenti. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Più chiamate aggiungono filtri di testo indipendenti.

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
        UO.AddJournalIgnore("You see");
        UO.AddJournalIgnore("vendor");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addjournalignore-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-addjournalignore-uoaddjournalignorestr--uoaddjournalignoreany"></a>
#### `UO.AddJournalIgnore(str)` — `UO.AddJournalIgnore(Any)`

**Parametri:** `str` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-0#helper-00bbd67be8deef42).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddJournalIgnore`](IT-Runtime-Helpers-1#helper-18f04ebe48a83b58): `bridge.AddJournalIgnore(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addobject"></a>

[Українська](UO-Commands-01#entry-api-uo-addobject) · [Русский](RU-UO-Commands-01#entry-api-uo-addobject) · [English](EN-UO-Commands-01#entry-api-uo-addobject) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addobject) · [Français](FR-UO-Commands-01#entry-api-uo-addobject) · [Italiano](IT-UO-Commands-01#entry-api-uo-addobject) · [Español](ES-UO-Commands-01#entry-api-uo-addobject) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addobject) · [日本語](JA-UO-Commands-01#entry-api-uo-addobject) · [한국어](KO-UO-Commands-01#entry-api-uo-addobject)

<a name="entry-api-uo-addobject-uoaddobject"></a>
## UO.AddObject

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-addobject-firme-c"></a>
### Firme C

```csharp
void UO.AddObject(object? name);
void UO.AddObject(object? name, object? objectRawId);
```

Memorizza un oggetto denominato serial per un utilizzo successivo da parte degli script. La forma a due argomenti specifica immediatamente l'oggetto; un argomento attiva la selezione di un oggetto tramite il cursore.

<a name="entry-api-uo-addobject-parametri"></a>
### Parametri

- `name` è un nome non vuoto con il quale l'oggetto sarà disponibile in fase di runtime.
- `objectRawId` - serial o un nome di oggetto già salvato. L'overload con un argomento non accetta questo parametro, ma richiede invece la selezione di un oggetto.

<a name="entry-api-uo-addobject-valore-restituito"></a>
### Valore restituito

`void`. Controllare l'associazione salvata leggendo l'oggetto per nome; la chiamata non restituisce serial.

<a name="entry-api-uo-addobject-comportamento"></a>
### Comportamento

- Dati due argomenti, il runtime risolve `objectRawId` e memorizza serial sotto `name`. Con un argomento, il client richiede una selezione di oggetto: viene selezionato l'oggetto o mobile, ma non la cella della carta. Prima della selezione viene cancellata la precedente associazione con lo stesso nome; cancellando/perdendo il cursore non lo si ripristina.

<a name="entry-api-uo-addobject-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-addobject-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddObject");
UO.AddObject("target");
```

<a name="entry-api-uo-addobject-1-salva-serial-di-un-oggetto-conosciuto-con-un-nome-conveniente---sceneggiatura-diretta"></a>
#### 1. Salva serial di un oggetto conosciuto con un nome conveniente. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Salva serial di un oggetto conosciuto con un nome conveniente.

```csharp
UO.AddObject("supplyBox", "0x40012345");
```

<a name="entry-api-uo-addobject-2-richiedere-la-selezione-di-un-elemento-oppure-mobile-con-il-cursore-e-denominarlo-target---funzione-di-script"></a>
#### 2. Richiedere la selezione di un elemento oppure mobile con il cursore e denominarlo target. - funzione di script

**Parametri e flusso di esecuzione:**

- Richiedere la selezione di un elemento oppure mobile con il cursore e denominarlo target.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddObject("target");
    return null;
}
```

<a name="entry-api-uo-addobject-3-salvando-nuovamente-il-nome-si-sostituisce-lassociazione-con-un-nuovo-serial---lezione-di-sceneggiatura"></a>
#### 3. Salvando nuovamente il nome si sostituisce l'associazione con un nuovo serial. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Salvando nuovamente il nome si sostituisce l'associazione con un nuovo serial.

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
        var selectedSerial = "0x40012345";
        UO.AddObject("supplyBox", selectedSerial);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addobject-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-addobject-uoaddobjectname--uoaddobjectstring"></a>
#### `UO.AddObject(name)` — `UO.AddObject(String)`

**Parametri:** `name` (String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](IT-Runtime-Helpers-8#helper-812cbe9bfc200785).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage($"What is {name}")`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AddObject`](IT-Runtime-Helpers-B#helper-bae4387b6e5cc548): `bridge.AddObject(name)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void AddObject(string name)

        {

            SystemMessage($"What is {name}");

            bridge.AddObject(name);

        }
```

<a name="entry-api-uo-addobject-uoaddobjectname-objectrawid--uoaddobjectanyany"></a>
#### `UO.AddObject(name, objectRawId)` — `UO.AddObject(Any,Any)`

**Parametri:** `name` (Any), `objectRawId` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](IT-Runtime-Helpers-C#helper-c27bb2a862356f8d).
- [`InjectionScript.Runtime.InjectionApiUO.ObjectChecked`](IT-Runtime-Helpers-E#helper-e3fd377b33eb7902): `ObjectChecked(objectRawId, id => AddObject((string)name, id))`.
- [`InjectionScript.Runtime.InjectionApiUO.AddObject`](IT-Runtime-Helpers-9#helper-9d48ce1df5038f82): `AddObject((string)name, id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void AddObject(InjectionValue name, InjectionValue objectRawId) 

            => ObjectChecked(objectRawId, id => AddObject((string)name, id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addrecall"></a>

[Українська](UO-Commands-01#entry-api-uo-addrecall) · [Русский](RU-UO-Commands-01#entry-api-uo-addrecall) · [English](EN-UO-Commands-01#entry-api-uo-addrecall) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addrecall) · [Français](FR-UO-Commands-01#entry-api-uo-addrecall) · [Italiano](IT-UO-Commands-01#entry-api-uo-addrecall) · [Español](ES-UO-Commands-01#entry-api-uo-addrecall) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addrecall) · [日本語](JA-UO-Commands-01#entry-api-uo-addrecall) · [한국어](KO-UO-Commands-01#entry-api-uo-addrecall)

<a name="entry-api-uo-addrecall-uoaddrecall"></a>
## UO.AddRecall

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-addrecall-firme-c"></a>
### Firme C

```csharp
void UO.AddRecall(object? bookSerial);
```

<a name="entry-api-uo-addrecall-parametri"></a>
### Parametri

- `bookSerial` è un valore identificativo che lo script compatibile salva come voce dell'elenco legacy. Il runtime serializza il valore passato in una stringa.

<a name="entry-api-uo-addrecall-valore-restituito"></a>
### Valore restituito

`void`. La chiamata non restituisce esito e non conferma la presenza del libro.

<a name="entry-api-uo-addrecall-comportamento"></a>
### Comportamento

- Il valore viene aggiunto all'elenco `AddRecall` dello stato di runtime corrente. In ClassicUO, questo stesso elenco di compatibilità non invia comandi di gioco e non dispone di un getter pubblico documentato da leggere.

<a name="entry-api-uo-addrecall-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-addrecall-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddRecall");
UO.AddRecall("0x40012345");
```

<a name="entry-api-uo-addrecall-1-salvare-il-valore-come-dati-di-compatibilità-non-eseguire-recall---sceneggiatura-diretta"></a>
#### 1. Salvare il valore come dati di compatibilità, non eseguire Recall. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Salvare il valore come dati di compatibilità, non eseguire Recall.

```csharp
UO.AddRecall("0x40012345");
```

<a name="entry-api-uo-addrecall-2-passa-lidentificatore-tramite-una-variabile-stringa---funzione-di-script"></a>
#### 2. Passa l'identificatore tramite una variabile stringa. - funzione di script

**Parametri e flusso di esecuzione:**

- Passa l'identificatore tramite una variabile stringa.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var bookSerial = "0x40012345";
    UO.AddRecall(bookSerial);
    return null;
}
```

<a name="entry-api-uo-addrecall-3-ogni-chiamata-aggiunge-una-voce-separata-a-addrecall-del-runtime-corrente---lezione-di-sceneggiatura"></a>
#### 3. Ogni chiamata aggiunge una voce separata a AddRecall del runtime corrente. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Ogni chiamata aggiunge una voce separata a AddRecall del runtime corrente.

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
        UO.AddRecall("0x40012345");
        UO.AddRecall("0x40012346");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addrecall-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-addrecall-uoaddrecallbookserial--uoaddrecallany"></a>
#### `UO.AddRecall(bookSerial)` — `UO.AddRecall(Any)`

**Parametri:** `bookSerial` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-B#helper-b5b1904f13e472a5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](IT-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addstep"></a>

<a name="entry-api-uo-addstep-uoaddstep"></a>
## UO.AddStep

[Українська](UO-Topic-movement#uo-addstep) · [Русский](RU-UO-Topic-movement#uo-addstep) · [English](EN-UO-Topic-movement#uo-addstep) · [Deutsch](DE-UO-Topic-movement#uo-addstep) · [Français](FR-UO-Topic-movement#uo-addstep) · [Italiano](IT-UO-Topic-movement#uo-addstep) · [Español](ES-UO-Topic-movement#uo-addstep) · [繁體中文](ZH-TW-UO-Topic-movement#uo-addstep) · [日本語](JA-UO-Topic-movement#uo-addstep) · [한국어](KO-UO-Topic-movement#uo-addstep)

<a name="entry-api-uo-addstep-uo-addstep-firme-c"></a>
<a name="entry-api-uo-addstep-firme-c"></a>
### Firme C

```csharp
void UO.AddStep(object? directions);
```

<a name="entry-api-uo-addstep-uo-addstep-parametri"></a>
<a name="entry-api-uo-addstep-parametri"></a>
### Parametri

- `directions` è il valore che il runtime converte in testo e aggiunge all'elenco di compatibilità `AddStep`. La direzione in sé non è interpretabile.

<a name="entry-api-uo-addstep-uo-addstep-valore-restituito"></a>
<a name="entry-api-uo-addstep-valore-restituito"></a>
### Valore restituito

`void`. La chiamata non restituisce un valore e non conferma lo spostamento.

<a name="entry-api-uo-addstep-uo-addstep-comportamento"></a>
<a name="entry-api-uo-addstep-comportamento"></a>
### Comportamento

- Ogni chiamata aggiunge una rappresentazione di stringa dell'argomento all'elenco `AddStep` dello stato di runtime corrente. Questa voce legacy non invia un comando di movimento e non dispone di un getter pubblico nell'implementazione corrente.

<a name="entry-api-uo-addstep-uo-addstep-script-c-autonomi"></a>
<a name="entry-api-uo-addstep-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-addstep-uo-addstep-esempio-semplice"></a>
<a name="entry-api-uo-addstep-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddStep");
UO.AddStep(2);
```

<a name="entry-api-uo-addstep-uo-addstep-1-scrivere-il-valore-nellelenco-legacy-il-personaggio-non-si-muove---sceneggiatura-diretta"></a>
<a name="entry-api-uo-addstep-1-scrivere-il-valore-nellelenco-legacy-il-personaggio-non-si-muove---sceneggiatura-diretta"></a>
#### 1. Scrivere il valore nell'elenco legacy; il personaggio non si muove. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Scrivere il valore nell'elenco legacy; il personaggio non si muove.

```csharp
UO.AddStep(2);
```

<a name="entry-api-uo-addstep-uo-addstep-2-passa-valore-di-testo-viene-memorizzato-come-record-anziché-eseguito-come-direzione---funzione-di-script"></a>
<a name="entry-api-uo-addstep-2-passa-valore-di-testo-viene-memorizzato-come-record-anziché-eseguito-come-direzione---funzione-di-script"></a>
#### 2. Passa valore di testo: viene memorizzato come record anziché eseguito come direzione. - funzione di script

**Parametri e flusso di esecuzione:**

- Passa valore di testo: viene memorizzato come record anziché eseguito come direzione.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var legacyValue = "east";
    UO.AddStep(legacyValue);
    return null;
}
```

<a name="entry-api-uo-addstep-uo-addstep-3-ogni-chiamata-aggiunge-una-voce-separata-a-addstep-del-runtime-corrente---lezione-di-sceneggiatura"></a>
<a name="entry-api-uo-addstep-3-ogni-chiamata-aggiunge-una-voce-separata-a-addstep-del-runtime-corrente---lezione-di-sceneggiatura"></a>
#### 3. Ogni chiamata aggiunge una voce separata a AddStep del runtime corrente. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Ogni chiamata aggiunge una voce separata a AddStep del runtime corrente.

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
        UO.AddStep(1);
        UO.AddStep(2);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addstep-uo-addstep-implementazione-del-comando"></a>
<a name="entry-api-uo-addstep-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-addstep-uo-addstep-uoaddstepdirections--uoaddstepany"></a>
<a name="entry-api-uo-addstep-uoaddstepdirections--uoaddstepany"></a>
#### `UO.AddStep(directions)` — `UO.AddStep(Any)`

**Parametri:** `directions` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-1#helper-17111d5c209122e5).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::LegacyList`](IT-Runtime-Helpers-B#helper-ba6cdab40135092c): `LegacyList(name)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](IT-Runtime-Helpers-6#helper-62aab63838058ca3): `value.ToString()`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "adddir":

                case "addfindlist":

                case "addgate":

                case "addrecall":

                case "addstep":

                    LegacyList(name).Add(string.Join("|", arguments.Select(value => value.ToString())));

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="entry-api-uo-addstep-uo-alwaysrun"></a>


<a name="entry-api-uo-addtojournal"></a>

[Українська](UO-Commands-01#entry-api-uo-addtojournal) · [Русский](RU-UO-Commands-01#entry-api-uo-addtojournal) · [English](EN-UO-Commands-01#entry-api-uo-addtojournal) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtojournal) · [Français](FR-UO-Commands-01#entry-api-uo-addtojournal) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtojournal) · [Español](ES-UO-Commands-01#entry-api-uo-addtojournal) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtojournal) · [日本語](JA-UO-Commands-01#entry-api-uo-addtojournal) · [한국어](KO-UO-Commands-01#entry-api-uo-addtojournal)

<a name="entry-api-uo-addtojournal-uoaddtojournal"></a>
## UO.AddToJournal

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-addtojournal-firme-c"></a>
### Firme C

```csharp
void UO.AddToJournal(object? text);
```

Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.

<a name="entry-api-uo-addtojournal-parametri"></a>
### Parametri

<a name="entry-api-uo-addtojournal-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="entry-api-uo-addtojournal-comportamento"></a>
### Comportamento

- Il messaggio va nell'area in basso a sinistra della finestra di gioco e nel registro locale. Una copia è disponibile nell'output IDE. Nel registro generale del manager, attiva il filtro dei messaggi script: la voce è disponibile senza la finestra di gioco. Il filtro dei messaggi del sistema server non seleziona tali record. Il pacchetto vocale di rete non viene inviato. Per la scritta sopra la testa c'è UO.CharPrint.
- `UO.Print` aggiunge una nuova voce al registro dei messaggi del gioco: prima leggi o salva la stringa/risultato di ricerca desiderato, quindi registra il messaggio diagnostico. In un ciclo veloce, registra i messaggi quando si verificano le modifiche anziché a ogni iterazione.
- Viene utilizzato il colore dei messaggi di sistema di questo script runtime: inizialmente 0x0440, modificato UO.ConColor. Questa è una voce locale; il nome del comando non significa invio al server.
- [UO.Print](IT-UO-Commands-20#entry-api-uo-print) · [UO.CharPrint](IT-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](IT-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](IT-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-addtojournal-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-addtojournal-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddToJournal");
UO.AddToJournal("Script started");
```

<a name="entry-api-uo-addtojournal-1-breve-relazione---sceneggiatura-diretta"></a>
#### 1. Breve relazione - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- elaborato=12 — numero demo di elementi già elaborati. Convert.ToString lo trasforma in una stringa. Questo esempio riporta solo un numero; non trasferisce gli oggetti stessi.

```csharp
var processed = 12;
UO.AddToJournal("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-addtojournal-2-avviso-di-sovraccarico---funzione-script"></a>
#### 2. Avviso di sovraccarico - Funzione script

**Parametri e flusso di esecuzione:**

- Vengono letti il ​​peso e il massimo del personaggio. Un massimo pari a zero/sconosciuto non è considerato un sovraccarico. Se peso >= massimo, viene stampata una riga e Principale termina; gli oggetti non vengono buttati via.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.AddToJournal("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtojournal-3-segnala-solo-modifiche-del-peso-classe-di-script"></a>
#### 3. Segnala solo modifiche del peso: classe di script

**Parametri e flusso di esecuzione:**

- Main ricorda il peso, attende 1000 millisecondi e chiama il ReportWeight completamente dichiarato. L'assistente stampa solo se il peso è cambiato e restituisce il nuovo peso per il controllo successivo. Di per sé non crea un ciclo infinito.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.AddToJournal("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtojournal-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-addtojournal-uoaddtojournaltext--uoaddtojournalany"></a>
#### `UO.AddToJournal(text)` — `UO.AddToJournal(Any)`

**Parametri:** `text` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-6#helper-6a597fd08c5390b6).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addtosystemjournal"></a>

[Українська](UO-Commands-01#entry-api-uo-addtosystemjournal) · [Русский](RU-UO-Commands-01#entry-api-uo-addtosystemjournal) · [English](EN-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Français](FR-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtosystemjournal) · [Español](ES-UO-Commands-01#entry-api-uo-addtosystemjournal) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtosystemjournal) · [日本語](JA-UO-Commands-01#entry-api-uo-addtosystemjournal) · [한국어](KO-UO-Commands-01#entry-api-uo-addtosystemjournal)

<a name="entry-api-uo-addtosystemjournal-uoaddtosystemjournal"></a>
## UO.AddToSystemJournal

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-addtosystemjournal-firme-c"></a>
### Firme C

```csharp
void UO.AddToSystemJournal(object? text);
```

Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.

<a name="entry-api-uo-addtosystemjournal-parametri"></a>
### Parametri

<a name="entry-api-uo-addtosystemjournal-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="entry-api-uo-addtosystemjournal-comportamento"></a>
### Comportamento

- Il messaggio va nell'area in basso a sinistra della finestra di gioco e nel registro locale. Una copia è disponibile nell'output IDE. Nel registro generale del manager, attiva il filtro dei messaggi script: la voce è disponibile senza la finestra di gioco. Il filtro dei messaggi del sistema server non seleziona tali record. Il pacchetto vocale di rete non viene inviato. Per la scritta sopra la testa c'è UO.CharPrint.
- `UO.Print` aggiunge una nuova voce al registro dei messaggi del gioco: prima leggi o salva la stringa/risultato di ricerca desiderato, quindi registra il messaggio diagnostico. In un ciclo veloce, registra i messaggi quando si verificano le modifiche anziché a ogni iterazione.
- Viene utilizzato il colore dei messaggi di sistema di questo script runtime: inizialmente 0x0440, modificato UO.ConColor. Questa è una voce locale; il nome del comando non significa invio al server.
- [UO.Print](IT-UO-Commands-20#entry-api-uo-print) · [UO.CharPrint](IT-UO-Commands-03#entry-api-uo-charprint) · [UO.Say](IT-UO-Commands-21#entry-api-uo-say) · [UO.ConColor](IT-UO-Commands-04#entry-api-uo-concolor)

<a name="entry-api-uo-addtosystemjournal-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-addtosystemjournal-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddToSystemJournal");
UO.AddToSystemJournal("Script started");
```

<a name="entry-api-uo-addtosystemjournal-1-breve-relazione---sceneggiatura-diretta"></a>
#### 1. Breve relazione - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- elaborato=12 — numero demo di elementi già elaborati. Convert.ToString lo trasforma in una stringa. Questo esempio riporta solo un numero; non trasferisce gli oggetti stessi.

```csharp
var processed = 12;
UO.AddToSystemJournal("Processed item entries: " + Convert.ToString(processed));
```

<a name="entry-api-uo-addtosystemjournal-2-avviso-di-sovraccarico---funzione-script"></a>
#### 2. Avviso di sovraccarico - Funzione script

**Parametri e flusso di esecuzione:**

- Vengono letti il ​​peso e il massimo del personaggio. Un massimo pari a zero/sconosciuto non è considerato un sovraccarico. Se peso >= massimo, viene stampata una riga e Principale termina; gli oggetti non vengono buttati via.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.AddToSystemJournal("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtosystemjournal-3-segnala-solo-modifiche-del-peso-classe-di-script"></a>
#### 3. Segnala solo modifiche del peso: classe di script

**Parametri e flusso di esecuzione:**

- Main ricorda il peso, attende 1000 millisecondi e chiama il ReportWeight completamente dichiarato. L'assistente stampa solo se il peso è cambiato e restituisce il nuovo peso per il controllo successivo. Di per sé non crea un ciclo infinito.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.AddToSystemJournal("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtosystemjournal-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-addtosystemjournal-uoaddtosystemjournaltext--uoaddtosystemjournalany"></a>
#### `UO.AddToSystemJournal(text)` — `UO.AddToSystemJournal(Any)`

**Parametri:** `text` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#helper-ebbffb998462ea08).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addtosystemjournalex"></a>

[Українська](UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Русский](RU-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [English](EN-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Français](FR-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [Español](ES-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [日本語](JA-UO-Commands-01#entry-api-uo-addtosystemjournalex) · [한국어](KO-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-addtosystemjournalex-uoaddtosystemjournalex"></a>
## UO.AddToSystemJournalEx

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-addtosystemjournalex-firme-c"></a>
### Firme C

```csharp
void UO.AddToSystemJournalEx(object? text, object? textColor, object? bgColor, object? fontSize, object? fontName);
```

Visualizza una linea locale nella finestra di gioco e registra una visualizzazione approssimativa del disegno specificato. Utile per messaggi diagnostici di script distinguibili.

<a name="entry-api-uo-addtosystemjournalex-parametri"></a>
### Parametri

- `textColor` — Colore del testo nel formato 0xRRGGBB, non UO hue. Il canale alfa non viene utilizzato. Esempio 0xFF8800 - arancione; il motore seleziona il colore più vicino dalla tavolozza UO.
- `bgColor` - Numero negativo - sfondo predefinito; non negativo - RGB 0xRRGGBB. Lo sfondo richiesto viene scritto nell'output di IDE, ma nella finestra di gioco non viene disegnato un rettangolo colorato separato dietro la linea.
- `fontSize` — Dimensione richiesta in punti: il valore <= 0 è sostituito da 10, quindi viene applicato l'intervallo 4..72. Il numero del carattere del gioco viene calcolato come intero come (dimensione + 1) / 3; Non esiste una dimensione esatta del desktop nella finestra di gioco.
- `fontName` - Nome del carattere per scrivere le informazioni di progettazione sull'output IDE. Lo spazio bianco attorno ai bordi viene rimosso; il valore vuoto significa Consolas. Questo comando non carica un carattere Windows arbitrario nella finestra del gioco.

<a name="entry-api-uo-addtosystemjournalex-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="entry-api-uo-addtosystemjournalex-comportamento"></a>
### Comportamento

- Sono richiesti tutti e cinque gli argomenti: Testo, TextColor, BGColor, FontSize, FontName. Il testo è visibile localmente; in IDE viene inoltre salvato il disegno richiesto. Il colore dello sfondo e il nome del carattere sono spunti di progettazione e non è garantito che vengano riprodotti esattamente. ConColor non modifica il RGB passato esplicitamente.
- Il messaggio va nell'area in basso a sinistra della finestra di gioco e nel registro locale. Una copia è disponibile nell'output IDE. Nel registro generale del manager, attiva il filtro dei messaggi script: la voce è disponibile senza la finestra di gioco. Il filtro dei messaggi del sistema server non seleziona tali record. Il pacchetto vocale di rete non viene inviato. Per la scritta sopra la testa c'è UO.CharPrint.
- [UO.Print](IT-UO-Commands-20#entry-api-uo-print) · [UO.CharPrint](IT-UO-Commands-03#entry-api-uo-charprint) · [UO.ClientPrintEx](IT-UO-Commands-04#entry-api-uo-clientprintex) · [UO.AddToSystemJournalEx](IT-UO-Commands-01#entry-api-uo-addtosystemjournalex)

<a name="entry-api-uo-addtosystemjournalex-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-addtosystemjournalex-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddToSystemJournalEx");
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

<a name="entry-api-uo-addtosystemjournalex-1-uoaddtosystemjournalex---1---sceneggiatura-diretta"></a>
#### 1. UO.AddToSystemJournalEx - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Messaggio arancione, sfondo predefinito - 1, dimensione 12: questo rende il carattere del gioco 4. Consolas è memorizzato nelle informazioni IDE. Il colore può variare dall'esatto RGB a causa della tavolozza del gioco.

```csharp
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

<a name="entry-api-uo-addtosystemjournalex-2-uoaddtosystemjournalex--2--funzione-di-script"></a>
#### 2. UO.AddToSystemJournalEx — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- Un valore BGColor positivo di 0x112233 memorizza la richiesta di background in IDE. Poiché viene utilizzato FontSize=0 10, FontName vuoto diventa Consolas. Nella finestra di gioco, lo sfondo non viene dipinto secondo questo parametro.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "");
    return null;
}
```

<a name="entry-api-uo-addtosystemjournalex-3-uoaddtosystemjournalex---3---classe-dello-scenario"></a>
#### 3. UO.AddToSystemJournalEx - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- ReportCount è una procedura completamente dichiarata. Segnala solo le variazioni di quantità, selezionando il verde RGB per aumentare e il rosso per diminuire. Restituisce una nuova quantità per il confronto successivo; il risultato appartiene a ReportCount, non a AddToSystemJournalEx.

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
        var previous = 10;
        previous = ReportCount(previous, 12);
        return null;
    }

    dynamic ReportCount(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            var textColor = 0xCC3333;
            if (Truth(current > previous))
            {
                textColor = 0x33AA66;
            }

            UO.AddToSystemJournalEx("Count: " + Convert.ToString(current), textColor, -1, 10, "Consolas");
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtosystemjournalex-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-addtosystemjournalex-uoaddtosystemjournalextext-textcolor-bgcolor-fontsize-fontname--uoaddtosystemjournalexanyanyanyanyany"></a>
#### `UO.AddToSystemJournalEx(text, textColor, bgColor, fontSize, fontName)` — `UO.AddToSystemJournalEx(Any,Any,Any,Any,Any)`

**Parametri:** `text` (Any), `textColor` (Any), `bgColor` (Any), `fontSize` (Any), `fontName` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-C#helper-cefdce47724a7b30).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.PrintFormattedJournal`](IT-Runtime-Helpers-8#helper-8981d83be496a9f8): `bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "addtosystemjournalex":

                    bridge.PrintFormattedJournal(Text(0), Arg(1), Arg(2), Arg(3), Text(4)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-addtype"></a>

[Українська](UO-Commands-01#entry-api-uo-addtype) · [Русский](RU-UO-Commands-01#entry-api-uo-addtype) · [English](EN-UO-Commands-01#entry-api-uo-addtype) · [Deutsch](DE-UO-Commands-01#entry-api-uo-addtype) · [Français](FR-UO-Commands-01#entry-api-uo-addtype) · [Italiano](IT-UO-Commands-01#entry-api-uo-addtype) · [Español](ES-UO-Commands-01#entry-api-uo-addtype) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-addtype) · [日本語](JA-UO-Commands-01#entry-api-uo-addtype) · [한국어](KO-UO-Commands-01#entry-api-uo-addtype)

<a name="entry-api-uo-addtype-uoaddtype"></a>
## UO.AddType

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-addtype-firme-c"></a>
### Firme C

```csharp
void UO.AddType(object? name);
void UO.AddType(object? name, object? @type);
```

Memorizza un nome descrittivo per l'elemento o il tipo di grafica del corpo mobile. Ad esempio, dopo UO.AddType("bandage", 0x0E21) è possibile cercare o utilizzare bende attraverso il nome "benda" senza ripetere il numerico type su ogni riga. Questo significa impostare un nome → Mappatura grafica, non creare un elemento o ricordare uno specifico ID.

<a name="entry-api-uo-addtype-parametri"></a>
### Parametri

- `name` - Stringa richiesta tra virgolette: il nome del tuo tipo. Gli spazi sul bordo vengono rimossi, le maiuscole e le minuscole non sono importanti: "Benda" e "benda" sono una voce. Stringa vuota, nome numerico, parola qualsiasi, carattere | e i caratteri di controllo sono vietati. Questo è il valore del parametro, non una nuova variabile o un comando UO: anche le chiamate successive richiedono virgolette.
- `type` - Optional int 0..65535: Graphic/type, such as 0x0E21 or 3617. A string with a decimal/hexadecimal number or the name of an already saved type is acceptable; the latter copies its current number, does not create a connection between names. ID of the form 0x40001001, negative number, fraction and unknown name are not accepted. If there is no argument, a selection cursor appears: click on the loaded item, including inside the container, or mobile. La Grafica dell'oggetto selezionato viene salvata; la superficie del terreno e la piastrella statica non sono adatte.

<a name="entry-api-uo-addtype-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Scrivi su una riga separata, senza risultato var = e senza confronto con true/1. Il comando non restituisce il type, serial selezionato o il flag di successo. Annullando con il mouse viene mantenuta la vecchia voce; se prima non c'era un nome, rimane indefinito. La riga successiva dello script viene eseguita dopo un normale annullamento, quindi non attivare automaticamente l'azione presupponendo che l'utente abbia definitivamente selezionato un nuovo elemento.

<a name="entry-api-uo-addtype-comportamento"></a>
### Comportamento

- La forma AddType(nome, type) memorizza il numero immediatamente, senza cursore e senza un'azione di rete. Una ripetizione con lo stesso nome ne sostituisce il tipo. Un valore errato non distrugge la voce precedente. Il modulo AddType(nome) è in attesa di selezione; Esc, sostituendo il cursore con un'altra azione o un bersaglio inappropriato lascia la voce invariata. L'arresto forzato dello script interrompe l'attesa e libera solo il cursore che gli appartiene.
- I nomi dei tipi sono tenuti separati da AddObject: la stessa parola potrebbe rappresentare type in FindType e serial in UseObject. AddType("supply", 0x0E21) non rende di per sé valido UseObject("supply"). Per un articolo specifico, usa AddObject/GetSerial; per una famiglia di articoli - AddType e parametro type.
- I nomi vengono risolti nei parametri type FindType (tutti i moduli), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround e WaitTargetObjectType. Nelle maschere del tipo GetMobiles/FindAnyType/WaitTarget è possibile combinare i nomi tramite | o matrice; le regole della notorietà rimangono separate. Le parole umano/vicino e altri filtri FindMobile non vengono sovrascritti.
- Viene salvata solo la grafica, nessun colore, quantità, contenitore, nome oggetto, livello o proprietà. Due articoli dello stesso tipo di colori diversi richiedono un colore separato nella ricerca. La voce non conferma che l'elemento esiste attualmente, è disponibile o che il server consentirà l'azione.

<a name="entry-api-uo-addtype-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-addtype-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AddType");
UO.AddType("my_tool");
```

<a name="entry-api-uo-addtype-1-raccogli-una-pila-doro-trovata---sceneggiatura-diretta"></a>
#### 1. Raccogli una pila d'oro trovata - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- pila_oro - nome; 0x0EED – Grafica oro. FindType: -1 - qualsiasi colore, ground - terra, 2 - raggio di ricerca. Viene restituita la stringa serial o una stringa vuota.
- MoveItem riceve il serial trovato, 0 per l'intero stack e backpack come destinazione. Questo è uno stack, non tutti gli stack nel raggio. La disponibilità del trasferimento e il risultato effettivo dipendono dal server; la definizione del tipo in sé non contiene nulla.

```csharp
UO.AddType("gold_stack", 0x0EED);
var item = UO.FindType("gold_stack", -1, "ground", 2);
if (Truth(item == ""))
{
    UO.Print("No loaded gold stack within 2 tiles");
    return null;
}
var moved = UO.MoveItem(item, 0, "backpack");
if (Truth(moved == 0))
{
    UO.Print("Move request failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtype-2-usa-la-benda-solo-quando-hai-poca-salute---funzione-script"></a>
#### 2. Usa la benda solo quando hai poca salute - funzione script

**Parametri e flusso di esecuzione:**

- Il numero di stringa 0x0E21 è memorizzato come int Grafico. Life/MaxHP confronta il carattere HP. FindType cerca ricorsivamente qualsiasi colore nello zaino; -1 a distanza utilizza il comportamento di ricerca standard.
- self è lo scopo dell'applicazione, bendaggio dopo FindType è una variabile con serial. La coda del bersaglio viene preparata prima di utilizzare l'oggetto. Lo script invia l'utilizzo e non afferma che il trattamento sia già terminato; Le regole del timer/trattamento dipendono dal server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.AddType("bandage", "0x0E21");
    if (Truth(UO.Life() >= UO.MaxHP()))
    {
        return null;
    }

    var bandage = UO.FindType("bandage", -1, "backpack", -1, true);
    if (Truth(bandage == ""))
    {
        UO.Print("No loaded bandages in backpack");
        return null;
    }

    UO.WaitTargetObject("self");
    UO.UseObject(bandage);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-addtype-3-assegna-il-tuo-strumento-al-mouse-applicalo-come-una-procedura-separata---classe-di-script"></a>
#### 3. Assegna il tuo strumento al mouse, applicalo come una procedura separata - classe di script

**Parametri e flusso di esecuzione:**

- Main contiene solo il nome, quindi si apre il cursore. Viene salvato il tipo di strumento, non il suo ID e non il suo colore. UseSavedTool è una normale procedura autonoma C#, non un comando integrato.
- UseType cerca un'istanza di un tipo salvato di qualsiasi colore nello zaino e la utilizza; restituisce int serial o 0 se mancante. Se il nome non è mai stato definito, si tratta di un errore di argomento, non del risultato di 0. Dopo l'annullamento dell'assegnazione, Main non chiama UseSavedTool.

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
        UO.AddType("my_tool");
        return null;
    }

    void UseSavedTool()
    {
        var used = UO.UseType("my_tool", -1, "backpack");
        if (Truth(used == 0))
        {
            UO.Print("No matching loaded tool in backpack");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-addtype-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-addtype-uoaddtypename--uoaddtypeany"></a>
#### `UO.AddType(name)` — `UO.AddType(Any)`

**Parametri:** `name` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-8#helper-8cca1ac7e21731cf).
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](IT-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<a name="entry-api-uo-addtype-uoaddtypename-type--uoaddtypeanyany"></a>
#### `UO.AddType(name, type)` — `UO.AddType(Any,Any)`

**Parametri:** `name` (Any), `type` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-8#helper-8cca1ac7e21731cf).
- [`InjectionScript.Runtime.InjectionApiUO.AddType`](IT-Runtime-Helpers-F#helper-f2ebe165524baff7): `AddType(arguments)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "addtype":

                    AddType(arguments);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-adduserstatic"></a>

[Українська](UO-Commands-01#entry-api-uo-adduserstatic) · [Русский](RU-UO-Commands-01#entry-api-uo-adduserstatic) · [English](EN-UO-Commands-01#entry-api-uo-adduserstatic) · [Deutsch](DE-UO-Commands-01#entry-api-uo-adduserstatic) · [Français](FR-UO-Commands-01#entry-api-uo-adduserstatic) · [Italiano](IT-UO-Commands-01#entry-api-uo-adduserstatic) · [Español](ES-UO-Commands-01#entry-api-uo-adduserstatic) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-adduserstatic) · [日本語](JA-UO-Commands-01#entry-api-uo-adduserstatic) · [한국어](KO-UO-Commands-01#entry-api-uo-adduserstatic)

<a name="entry-api-uo-adduserstatic-uoadduserstatic"></a>
## UO.AddUserStatic

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-adduserstatic-firme-c"></a>
### Firme C

```csharp
dynamic UO.AddUserStatic(object? staticItem, object? worldNum);
int UO.AddUserStatic(object? graphic, object? x, object? y, object? z, object? hue, object? map);
```

Aggiunge una voce statica personalizzata allo stato dello script locale. Il numerico graphic viene utilizzato per il controllo degli ostacoli locali da parte del pathfinder; l'oggetto non viene creato sul server. Una chiamata a due argomenti con testo non numerato preserva i valori legacy e non aggiunge elettricità statica al pathfinder.

<a name="entry-api-uo-adduserstatic-parametri"></a>
### Parametri

- `staticItem`: valore numerico graphic o testo precedente.
- `worldNum` - indice della scheda per la registrazione o statico locale.
- `graphic` — ID statico da `0` a `65535`.
- `z` — altezza. Quando aggiunto a Pathfinder, il valore è limitato all'intervallo di byte con segno.
- `hue` - hue; quando aggiunto, limitato all'intervallo da `0` a `65535`.
- `map` — indice della mappa; per l'elaborazione manager, l'intervallo è limitato a `0`–`255`.
- `x` - Statistiche personalizzate del Mondo X; int. Il manager accetta le coordinate all'interno della mappa attualmente caricata.
- `y` - Statistiche personalizzate del Mondo Y; int. Il manager accetta le coordinate all'interno della mappa attualmente caricata.

<a name="entry-api-uo-adduserstatic-valore-restituito"></a>
### Valore restituito

Positivo ID della voce creata. Per la forma a sei parametri, i negativi `graphic`, `x`, `y` o `map`, così come `graphic` sopra `65535` danno come risultato `-1`. ID può essere passato a `UO.UserStaticExists`, `UO.RemoveUserStatic` o utilizzato per controllare/eliminare un record legacy. Il ID restituito di per sé non conferma che lo statico sarà visibile o applicato sul server.

<a name="entry-api-uo-adduserstatic-comportamento"></a>
### Comportamento

- - `UO.AddUserStatic('tree', 0)` - poiché `tree` non è un numero, salva una coppia di valori originali come record legacy nello stato di runtime; pathfinder non lo usa.
- Una chiamata a due parametri con il numerico graphic aggiunge lo statico di quel graphic alle coordinate attuali del personaggio, con `z` e hue `0` del personaggio.
- La chiamata a sei parametri aggiunge una statica con i dati graphic, coordinate, altitudine, hue e mappa. Il pathfinding ne tiene conto solo sulla mappa attiva e in base ai flag graphic nei Tiledata del client.

Queste voci sono locali nel client di script: non creano un oggetto di gioco, non effettuano una richiesta di rete o modificano i dati di shard.

<a name="entry-api-uo-adduserstatic-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-adduserstatic-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="entry-api-uo-adduserstatic-1-salva-la-coppia-come-dati-legacy-il-testo-staticitem-non-crea-un-ostacolo-al-pathfinder---sceneggiatura-diretta"></a>
#### 1. Salva la coppia come dati legacy; il testo StaticItem non crea un ostacolo al pathfinder. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Salva la coppia come dati legacy; il testo StaticItem non crea un ostacolo al pathfinder.

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

<a name="entry-api-uo-adduserstatic-2-il-numero-graphic-viene-aggiunto-alla-posizione-del-personaggio-sulla-mappa-corrente---funzione-di-script"></a>
#### 2. Il numero graphic viene aggiunto alla posizione del personaggio sulla mappa corrente. - funzione di script

**Parametri e flusso di esecuzione:**

- Il numero graphic viene aggiunto alla posizione del personaggio sulla mappa corrente.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

<a name="entry-api-uo-adduserstatic-3-aggiungi-esplicitamente-lo-statico-locale-graphic-alla-posizione-specificata-e-alla-mappa-specificata---lezione-di-sceneggiatura"></a>
#### 3. Aggiungi esplicitamente lo statico locale graphic alla posizione specificata e alla mappa specificata. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Aggiungi esplicitamente lo statico locale graphic alla posizione specificata e alla mappa specificata.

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-adduserstatic-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-adduserstatic-uoadduserstaticstaticitem-worldnum--uoadduserstaticanyany"></a>
#### `UO.AddUserStatic(staticItem, worldNum)` — `UO.AddUserStatic(Any,Any)`

**Parametri:** `staticItem` (Any), `worldNum` (Any)

**Risultato:** `dynamic` / `Any`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-F#helper-fe538a1750e9b41d).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(1, bridge.WorldNumber)`.
- [`InjectionScript.Runtime.NumberConversions.TryStr2Int`](IT-Runtime-Helpers-F#helper-f7c6a60c5d22cc91): `NumberConversions.TryStr2Int(arguments[0].String, out graphic)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](IT-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self), bridge.GetZ(bridge.Self), 0, map)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetX`](IT-Runtime-Helpers-0#helper-0bb775bdf7647217): `bridge.GetX(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetY`](IT-Runtime-Helpers-F#helper-fdb81d8563a74fac): `bridge.GetY(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetZ`](IT-Runtime-Helpers-2#helper-281c6b26a9278cf2): `bridge.GetZ(bridge.Self)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WorldNumber`](IT-Runtime-Helpers-4#helper-420b99a36e4f00e2): `bridge.WorldNumber`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "adduserstatic":

                {

                    int map = Arg(1, bridge.WorldNumber);

                    if (arguments[0].Kind != InjectionValueKind.Array)

                    {

                        int graphic = 0;

                        if (arguments[0].Kind == InjectionValueKind.String &&

                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))

                        {

                            int legacyId = state.NextUserStaticId++;

                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);

                            return new InjectionValue(legacyId);

                        }

                        graphic = arguments[0].Kind == InjectionValueKind.String

                            ? graphic

                            : NumberConversions.ToInt(arguments[0]);

                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),

                            bridge.GetZ(bridge.Self), 0, map));

                    }

                    if (arguments[0].Array.Length < 4)

                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");

                    InjectionValue[] item = arguments[0].Array;

                    return new InjectionValue(AddUserStatic(

                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),

                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));

                }
```

<a name="entry-api-uo-adduserstatic-uoadduserstaticgraphic-x-y-z-hue-map--uoadduserstaticanyanyanyanyanyany"></a>
#### `UO.AddUserStatic(graphic, x, y, z, hue, map)` — `UO.AddUserStatic(Any,Any,Any,Any,Any,Any)`

**Parametri:** `graphic` (Any), `x` (Any), `y` (Any), `z` (Any), `hue` (Any), `map` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [AddUserStatic]`](IT-Runtime-Helpers-4#helper-4dcc541a5551130a).
- [`InjectionScript.Runtime.InjectionApiUO.AddUserStatic`](IT-Runtime-Helpers-2#helper-2a732a826c4f3400): `AddUserStatic( NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]), NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(values[0])`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(AddUserStatic(

                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),

                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-alarm"></a>

[Українська](UO-Commands-01#entry-api-uo-alarm) · [Русский](RU-UO-Commands-01#entry-api-uo-alarm) · [English](EN-UO-Commands-01#entry-api-uo-alarm) · [Deutsch](DE-UO-Commands-01#entry-api-uo-alarm) · [Français](FR-UO-Commands-01#entry-api-uo-alarm) · [Italiano](IT-UO-Commands-01#entry-api-uo-alarm) · [Español](ES-UO-Commands-01#entry-api-uo-alarm) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-alarm) · [日本語](JA-UO-Commands-01#entry-api-uo-alarm) · [한국어](KO-UO-Commands-01#entry-api-uo-alarm)

<a name="entry-api-uo-alarm-uoalarm"></a>
## UO.Alarm

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-alarm-firme-c"></a>
### Firme C

```csharp
void UO.Alarm();
```

Stampa la parola Alarm nel syslog locale ClassicUO. Utilizzare come nota sul verificarsi di una condizione nello script.

<a name="entry-api-uo-alarm-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-alarm-valore-restituito"></a>
### Valore restituito

void - nessun valore. Eseguire su una riga separata. Questo non è bool né la conferma che l'utente ha visto il messaggio.

<a name="entry-api-uo-alarm-comportamento"></a>
### Comportamento

- Viene registrato solo il modulo UO.Alarm() senza parametri. Per il tuo testo, usa UO.Print(text).
- Il comando non riproduce un suono, non lampeggia un'icona o attiva una finestra. Il messaggio rimane locale: non viene inviato alla chat del gioco.

<a name="entry-api-uo-alarm-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-alarm-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Alarm");
UO.Alarm();
```

<a name="entry-api-uo-alarm-1-segna-il-diario---sceneggiatura-diretta"></a>
#### 1. Segna il diario - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Non ci sono parametri; La parola Alarm appare nel registro di sistema.

```csharp
UO.Alarm();
```

<a name="entry-api-uo-alarm-2-avvisa-quando-la-salute-è-bassa-funzione-script"></a>
#### 2. Avvisa quando la salute è bassa: funzione script

**Parametri e flusso di esecuzione:**

- Alarm non ha un'opzione di testo. Life restituisce il numero HP; Print aggiunge una chiara descrizione del motivo.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Life() < 30))
    {
        UO.Alarm();
        UO.Print("Health is below 30");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-alarm-3-contrassegna-risultato-della-ricerca---classe-di-script"></a>
#### 3. Contrassegna risultato della ricerca - Classe di script

**Parametri e flusso di esecuzione:**

- 0x0EED - tipo oro, -1 - qualsiasi colore, backpack - zaino. Alarm viene chiamato solo quando viene trovato serial; Non mettere in loop una chiamata del genere senza indugio.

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
        var item = UO.FindType(0x0EED, -1, "backpack");
        if (Truth(item != ""))
        {
            UO.Alarm();
            UO.Print("Gold stack found: " + Convert.ToString(item));
        }
        else
        {
            UO.Print("No gold stack in the loaded backpack");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-alarm-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-alarm-uoalarm--uoalarm"></a>
#### `UO.Alarm()` — `UO.Alarm()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-E#helper-e93ee3951357252b).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](IT-Runtime-Helpers-B#helper-b4d731f729a9cd97): `SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm")`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](IT-Runtime-Helpers-6#helper-6661e4bc264dabb5): `Text(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "alarm":

                    SystemMessage(arguments.Length > 0 ? Text(0) : "Alarm"); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-alive"></a>

[Українська](UO-Commands-01#entry-api-uo-alive) · [Русский](RU-UO-Commands-01#entry-api-uo-alive) · [English](EN-UO-Commands-01#entry-api-uo-alive) · [Deutsch](DE-UO-Commands-01#entry-api-uo-alive) · [Français](FR-UO-Commands-01#entry-api-uo-alive) · [Italiano](IT-UO-Commands-01#entry-api-uo-alive) · [Español](ES-UO-Commands-01#entry-api-uo-alive) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-alive) · [日本語](JA-UO-Commands-01#entry-api-uo-alive) · [한국어](KO-UO-Commands-01#entry-api-uo-alive)

<a name="entry-api-uo-alive-uoalive"></a>
## UO.Alive

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-alive-firme-c"></a>
### Firme C

```csharp
int UO.Alive();
int UO.Alive(object? value);
```

Verifica la presenza di un oggetto senza segno di morte.

<a name="entry-api-uo-alive-parametri"></a>
### Parametri

- `value` — Oggetto opzionale nei moduli visualizzati: serial per numero/stringa esadecimale, self, lasttarget o nome registrato AddObject. Questo non è type. Senza discutere, leggi self. Il testo sconosciuto in alcuni moduli causa un errore di conversione; controlla il nome prima di chiamare.

<a name="entry-api-uo-alive-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 (condizione soddisfatta), 0 (condizione non soddisfatta). Questo è un flag numerico: in C# controlla risultato != 0 o risultato == 0. Il confronto diretto di int con true/false e if (risultato) non è consentito. 1 - il positivo serial esiste e non è contrassegnato come morto. Il famoso elemento fornisce anche 1: questo non è il filtro mobile. Un oggetto morto/mancante dà 0.

Il risultato del comando è un flag numerico: 1 significa una condizione soddisfatta, 0 significa una condizione non soddisfatta. Dopo var risultato = comando(...) controlla se (risultato != 0) o se (risultato == 0). Salva il risultato di una chiamata: una chiamata ripetuta può eseguire nuovamente l'azione o leggere lo stato che è già cambiato.

<a name="entry-api-uo-alive-comportamento"></a>
### Comportamento

- Legge il modello locale: non apre il target, non richiede lo stato, non cambia il flag e non invia il pacchetto. Un oggetto distrutto è considerato mancante anche prima che la voce venga cancellata dal dizionario.
- Il risultato è una lettura separata. Il mondo può cambiare tra Exists e la prossima sfida; più query non formano uno snapshot atomico.

<a name="entry-api-uo-alive-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-alive-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Alive();
UO.Print("Alive: " + Convert.ToString(result));
```

<a name="entry-api-uo-alive-1-controlla-il-tuo-stato---script-diretto"></a>
#### 1. Controlla il tuo stato - script diretto

**Parametri e flusso di esecuzione:**

- Le parentesi vuote leggono self. attivo salva il risultato una volta; true e false definiscono due rami. Print visualizza solo un messaggio di esempio.

```csharp
var active = UO.Alive();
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

<a name="entry-api-uo-alive-2-oggetto-selezionato-e-funzione-completa-readstate---funzione-script"></a>
#### 2. Oggetto selezionato e funzione completa ReadState - funzione script

**Parametri e flusso di esecuzione:**

- lasttarget – oggetto precedentemente selezionato. Exists ne verifica la presenza. obj è l'unico parametro ReadState; la funzione restituisce il risultato del comando senza modifiche. La sua definizione è inclusa nel codice copiato.

```csharp
return  RunScenario();
 object? RunScenario()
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
    return UO.Alive(obj);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-alive-3-notare-un-cambiamento-in-mezzo-secondo-classe-di-script"></a>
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
        var before = UO.Alive();
        await Delay(500);
        var after = UO.Alive();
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-alive-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-alive-uoalive--uoalive"></a>
#### `UO.Alive()` — `UO.Alive()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Alive]`](IT-Runtime-Helpers-A#helper-a8acc412a4772961).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](IT-Runtime-Helpers-7#helper-792afe6d25ddc95a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](IT-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](IT-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](IT-Runtime-Helpers-F#helper-f02aef613d7d9541): `bridge.Self`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
() => getter(bridge.Self)
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](IT-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<a name="entry-api-uo-alive-uoalivevalue--uoaliveany"></a>
#### `UO.Alive(value)` — `UO.Alive(Any)`

**Parametri:** `value` (Any)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases [Alive]`](IT-Runtime-Helpers-A#helper-a8acc412a4772961).
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases`](IT-Runtime-Helpers-F#helper-fdd5f51c4afe19ee).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Exists`](IT-Runtime-Helpers-5#helper-55a39ddd7420e4b6): `bridge.Exists(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::IsDeadState`](IT-Runtime-Helpers-D#helper-dd3b909aab902f33): `IsDeadState(serial)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-9#helper-93966f714d89546d): `GetObject(value)`.

La chiamata esegue il delegate del gestore memorizzato. Il metodo di registrazione lo crea durante la costruzione dell’API.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
serial => serial > 0 && bridge.Exists(serial) != 0 && IsDeadState(serial) == 0 ? 1 : 0
```

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
value => getter(GetObject(value))
```

**Creazione API:** Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando.
- [`InjectionScript.Runtime.InjectionApiUO.RegisterCharacterGetterAliases::AddState`](IT-Runtime-Helpers-E#helper-e86f1fa6133e71f5).

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-allprice"></a>

[Українська](UO-Commands-01#entry-api-uo-allprice) · [Русский](RU-UO-Commands-01#entry-api-uo-allprice) · [English](EN-UO-Commands-01#entry-api-uo-allprice) · [Deutsch](DE-UO-Commands-01#entry-api-uo-allprice) · [Français](FR-UO-Commands-01#entry-api-uo-allprice) · [Italiano](IT-UO-Commands-01#entry-api-uo-allprice) · [Español](ES-UO-Commands-01#entry-api-uo-allprice) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-allprice) · [日本語](JA-UO-Commands-01#entry-api-uo-allprice) · [한국어](KO-UO-Commands-01#entry-api-uo-allprice)

<a name="entry-api-uo-allprice-uoallprice"></a>
## UO.AllPrice

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-allprice-firme-c"></a>
### Firme C

```csharp
void UO.AllPrice();
void UO.AllPrice(object? price);
void UO.AllPrice(object? price, object? @type);
```

Abilita l'immissione automatica del prezzo dopo aver inserito un articolo nell'inventario del tuo fornitore. La squadra non trasporta oggetti da sola. Innanzitutto attiva la modalità, quindi trascina l'elemento. Il prezzo viene inviato solo dopo una corrispondente richiesta del server. Il secondo parametro filtra il TYPE dell'articolo.

<a name="entry-api-uo-allprice-parametri"></a>
### Parametri

- `price` — Il primo parametro è il prezzo intero per l'intero articolo/stack esposto, da 0 a 2147483647. 125 significa prezzo 125. 0 - prezzo chiaramente zero (gratuito se consentito dal server), nessun arresto. Un valore negativo disattiva la modalità; Si consiglia UO.AllPrice() senza argomenti.
- `type` — Il secondo parametro opzionale è TYPE/Grafico da 0 a 65535, un numero o una stringa esadecimale, ad esempio 0x0EED. 0 o assenza - qualsiasi tipo. Il numero di serie dell'articolo e il nome dell'oggetto non sono appropriati. Il colore non viene filtrato.

<a name="entry-api-uo-allprice-valore-restituito"></a>
### Valore restituito

void: nessun valore. Attiva AllPrice segnala l'attivazione. La riga di prezzo inviata indica che la risposta è stata inviata, non l'accettazione del prezzo confermato dal server.

<a name="entry-api-uo-allprice-comportamento"></a>
### Comportamento

- La modalità si applica ai trasferimenti successivi finché non viene disattivata. Una richiesta di prezzo già in sospeso prima dell'inclusione/trasferimento non viene soddisfatta automaticamente. Non risponde alle richieste di ridenominazione del fornitore/negozio.
- Richiede che il contenitore appartenga ad un altro carattere/NPC noto al client. Il diritto di gestire il venditore e l'accettabilità del prezzo vengono controllati dal server. Lo zaino normale del personaggio, il baule a terra e il terreno non ricevono un prezzo automatico.
- Per un venditore standard, la richiesta di prezzo cliloc 1043303 viene riconosciuta indipendentemente dalla lingua del cliente. Sono supportati anche i messaggi di testo del sistema che iniziano con Digita un prezzo, Inserisci un prezzo, Inserisci il prezzo, Inserisci un prezzo o Inserisci un prezzo. Viene lasciato un invito sconosciuto per la risposta manuale.
- Sono supportate le query del server ASCII e Unicode. Se l'invito non arriva entro 10 secondi, la risposta ritardata viene annullata. Durante un trasferimento collettivo anche la coda si ferma. Le risposte già inviate non verranno ritirate.
- L'altro articolo TYPE non riceve un prezzo. Se MassMove è abilitato, l'invio successivo attende l'elaborazione della richiesta di prezzo; una richiesta sconosciuta o inappropriata interrompe la coda per evitare di confondere gli elementi.
- AllPrice() cancella i prezzi in sospeso e disattiva la modalità. TerminateAll(), abbandonare, morire o cambiare carta ripristinano anche il prezzo automatico. Questo comando non modifica i prezzi dei prodotti già elencati.

<a name="entry-api-uo-allprice-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-allprice-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.AllPrice");
UO.AllPrice();
```

<a name="entry-api-uo-allprice-1-un-prezzo-per-gli-articoli-successivi-di-qualsiasi-tipo---sceneggiatura-diretta"></a>
#### 1. Un prezzo per gli articoli successivi di qualsiasi tipo - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- price=125 — il prezzo intero di ciascun articolo. type assente: sono adatti tutti i tipi.
- Dopo il lancio, aggiungi manualmente l'articolo all'inventario del tuo fornitore. Il cliente risponderà a una richiesta di prezzo con 125. Ogni articolo successivo riceve lo stesso prezzo finché non viene spento.
- Print assomiglia solo all'azione; Questa procedura in sé non trasferisce nulla.

```csharp
UO.AllPrice(125);
UO.Print("Drop goods into your vendor inventory");
```

<a name="entry-api-uo-allprice-2-prezzo-automatico-solo-per-un-determinato-tipo---funzione-script"></a>
#### 2. Prezzo automatico solo per un determinato tipo - funzione script

**Parametri e flusso di esecuzione:**

- salePrice viene trasmesso come prezzo=250. itemType viene trasmesso come type=0x0F7A, non serial di un prodotto separato.
- Il prezzo 250 si riferisce all'intero stack visualizzato. Il comando non moltiplica il prezzo per il numero di unità al suo interno.
- Altri tipi rimangono senza risposta automatica. Per questi, inserisci il prezzo manualmente o includi AllPrice con un filtro diverso.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var itemType = "0x0F7A";
    var salePrice = 250;
    UO.AllPrice(salePrice, itemType);
    return null;
}
```

<a name="entry-api-uo-allprice-3-esponi-esplicitamente-gli-elementi-gratuitamente-classe-di-script"></a>
#### 3. Esponi esplicitamente gli elementi gratuitamente: classe di script

**Parametri e flusso di esecuzione:**

- price=0 — invia la stringa 0 al server come prezzo. Questo non significa cancellare il dialogo o spegnersi.
- type=0x0F7A limita il prezzo gratuito a questo tipo. Il comportamento della vendita gratuita dipende dalle regole del server.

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
        UO.AllPrice(0, "0x0F7A");
        return null;
    }
}
```

<a name="entry-api-uo-allprice-4-disabilita-la-determinazione-del-prezzo-automatica---script-diretto"></a>
#### 4. Disabilita la determinazione del prezzo automatica - script diretto

**Parametri e flusso di esecuzione:**

- Nessun argomento: la modalità è disattivata e le risposte in sospeso vengono eliminate.
- Il prezzo già impostato dal server non cambia. L'utente compila personalmente la successiva richiesta di prezzo.

<a name="entry-api-uo-allprice-elenchi-shop--elenchi-di-acquisto-e-vendita"></a>
### Elenchi Shop / Elenchi di acquisto e vendita

[Shop liste / Liste di acquisto e vendita](IT-Shop-Lists)

```csharp
UO.AllPrice();
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-allprice-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-allprice-uoallprice--uoallprice"></a>
#### `UO.AllPrice()` — `UO.AllPrice()`

**Parametri:** Nessun parametro.

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](IT-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="entry-api-uo-allprice-uoallpriceprice--uoallpriceany"></a>
#### `UO.AllPrice(price)` — `UO.AllPrice(Any)`

**Parametri:** `price` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](IT-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<a name="entry-api-uo-allprice-uoallpriceprice-type--uoallpriceanyany"></a>
#### `UO.AllPrice(price, type)` — `UO.AllPrice(Any,Any)`

**Parametri:** `price` (Any), `type` (Any)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](IT-Runtime-Helpers-A#helper-aed77d8ac966e6e8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.AllPrice`](IT-Runtime-Helpers-5#helper-5b9f824779189978): `bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1, arguments.Length > 1 ? ResolveType(arguments[1]) : 0)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](IT-Runtime-Helpers-3#helper-340ac0ae7b240ab4): `NumberConversions.ToInt(arguments[0])`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](IT-Runtime-Helpers-3#helper-315706dd791672f4): `ResolveType(arguments[1])`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "allprice":

                    bridge.AllPrice(arguments.Length > 0 ? NumberConversions.ToInt(arguments[0]) : -1,

                        arguments.Length > 1 ? ResolveType(arguments[1]) : 0);

                    break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-alwaysrun"></a>

<a name="entry-api-uo-alwaysrun-uo-alwaysrun"></a>
<a name="entry-api-uo-alwaysrun-uoalwaysrun"></a>
## UO.AlwaysRun

[Implementazione del punto di ingresso](IT-Runtime-Entry-Points#entry-uo-alwaysrun)

[Українська](UO-Topic-movement#uo-alwaysrun) · [English](EN-UO-Topic-movement#uo-alwaysrun) · [Русский](RU-UO-Topic-movement#uo-alwaysrun) · [Deutsch](DE-UO-Topic-movement#uo-alwaysrun) · [Français](FR-UO-Topic-movement#uo-alwaysrun) · [Italiano](IT-UO-Topic-movement#uo-alwaysrun) · [Español](ES-UO-Topic-movement#uo-alwaysrun) · [繁體中文](ZH-TW-UO-Topic-movement#uo-alwaysrun) · [日本語](JA-UO-Topic-movement#uo-alwaysrun) · [한국어](KO-UO-Topic-movement#uo-alwaysrun)

<a name="entry-api-uo-alwaysrun-firme-c"></a>
### Firme C

```csharp
int UO.AlwaysRun();
void UO.AlwaysRun(object? enabled);
```

<a name="entry-api-uo-alwaysrun-scopo"></a>
### Scopo

corsa permanente di questa esecuzione.

<a name="entry-api-uo-alwaysrun-parametri"></a>
### Parametri

`value` — corsa permanente di questa esecuzione. `0` / `1`.

<a name="entry-api-uo-alwaysrun-valore-restituito"></a>
### Valore restituito

`int` → CLR `int`.

Valore iniziale: `0`.

<a name="entry-api-uo-alwaysrun-ambito"></a>
### Ambito

L’impostazione appartiene all’esecuzione corrente dello script. Ogni nuovo avvio copia una volta i valori indipendenti del motore/chat, non il Profile grafico. Il setter dello script non cambia la GUI o gli altri script già avviati. Oggetti con nome, tipi, gruppi di equipaggiamento, elenchi Ignore e valori globali mantengono intenzionalmente il proprio ambito condiviso documentato.

Un comando isolato della chat modifica il contesto persistente del motore. I comandi successivi leggono quel valore e le nuove esecuzioni lo copiano; quelle già attive mantengono i propri valori. L’automazione della chat ha un controller autonomo che continua dopo il ritorno del comando. L’automazione della GUI usa impostazioni separate.

<a name="entry-api-uo-alwaysrun-comportamento-reale"></a>
### Comportamento reale

`InjectionRuntimeState.AlwaysRun → ScriptGameActionContext → PlayerMobile.Walk`.

Per questa esecuzione true imposta `moveCheckStamina=0`, false imposta 1. Il passaggio fra personaggi usa la soglia distinta `moveThroughNPC`, non sostituita da GUI IgnoreStamina. Il server può rifiutare il movimento.

Vedere [stato di esecuzione e impostazioni di gioco](IT-Script-Gameplay-Settings).

<a name="entry-api-uo-alwaysrun-esempi-autonomi"></a>
### Esempi autonomi

Sostituire serial e nomi dimostrativi prima dell’esecuzione. Ogni blocco è un file `.csx` completo e autonomo, senza involucri nascosti.

```csharp
int current = UO.AlwaysRun();
UO.Print("AlwaysRun: " + current);
```

```csharp
int previous = UO.AlwaysRun();
UO.AlwaysRun(1);
UO.Print("Local running policy: " + UO.AlwaysRun());
UO.AlwaysRun(previous);
```

<a name="entry-api-uo-alwaysrun-nella-chat"></a>
### Nella chat

Usare il prefisso corrente della chat, inizialmente `,`. Separare gli argomenti con spazi. La lettura stampa il valore; la scrittura non stampa un risultato. Bool accetta `true`/`false` o `1`/`0`. Racchiudere tra virgolette le stringhe con spazi e l’intero argomento JSON. C# e chat usano lo stesso registro nativo.

```text
,AlwaysRun 0
```


<a name="entry-api-uo-apinameexists"></a>

[Українська](UO-Commands-01#entry-api-uo-apinameexists) · [Русский](RU-UO-Commands-01#entry-api-uo-apinameexists) · [English](EN-UO-Commands-01#entry-api-uo-apinameexists) · [Deutsch](DE-UO-Commands-01#entry-api-uo-apinameexists) · [Français](FR-UO-Commands-01#entry-api-uo-apinameexists) · [Italiano](IT-UO-Commands-01#entry-api-uo-apinameexists) · [Español](ES-UO-Commands-01#entry-api-uo-apinameexists) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-apinameexists) · [日本語](JA-UO-Commands-01#entry-api-uo-apinameexists) · [한국어](KO-UO-Commands-01#entry-api-uo-apinameexists)

<a name="entry-api-uo-apinameexists-uoapinameexists"></a>
## UO.ApiNameExists

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-apinameexists-firme-c"></a>
### Firme C

```csharp
int UO.ApiNameExists(object? name);
```

Controlla la registrazione del nome della funzione nativa richiamata.

<a name="entry-api-uo-apinameexists-parametri"></a>
### Parametri

- `name` - Obbligatorio string: Il nome esatto registrato, non l'espressione chiamante. Gli spazi tra maiuscole e bordi non sono importanti; UO. non viene aggiunto automaticamente. Un nome vuoto o sconosciuto dà 0. Le procedure utente non vengono prese in considerazione.

<a name="entry-api-uo-apinameexists-valore-restituito"></a>
### Valore restituito

`int`: `1` indica che il nome è registrato, `0` che non lo è. In C# usa `result != 0` o `result == 0`. Confrontare `int` con `true` o `false` non è valido. La registrazione non conferma un’azione del server.

<a name="entry-api-uo-apinameexists-comportamento"></a>
### Comportamento

<a name="entry-api-uo-apinameexists-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-apinameexists-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.ApiNameExists("UO.GetType");
UO.Print("ApiNameExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-apinameexists-1-uoapinameexists---1---sceneggiatura-diretta"></a>
#### 1. UO.ApiNameExists - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il primo esempio testa il nome del gioco con un UO esplicito. e restituisce 1. Il nome esatto da testare e il numero di argomenti quando è richiesto sono visibili nella chiamata.

```csharp
return UO.ApiNameExists("UO.GetType");
```

<a name="entry-api-uo-apinameexists-2-uoapinameexists--2--funzione-di-script"></a>
#### 2. UO.ApiNameExists — 2 — funzione di script

Si verifica solo la registrazione dei nomi nativi. `Convert.ToInt32` è un metodo .NET, non una voce dell’API UO, quindi `ApiNameExists` restituisce `0`. Il metodo resta disponibile nel normale C#.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = "Convert.ToInt32";
    return UO.ApiNameExists(name);
    return null;
}
```

<a name="entry-api-uo-apinameexists-3-uoapinameexists---3---classe-dello-scenario"></a>
#### 3. UO.ApiNameExists - 3 - classe dello scenario

Ogni risultato numerico viene confrontato con `0`; poi `&&` combina due valori `bool`. Per questi nomi il risultato è `false`.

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
        return HasBoth("GetType", "UO.GetType");
        return null;
    }

    dynamic HasBoth(dynamic first, dynamic second)
    {
        return UO.ApiNameExists(first) != 0 && UO.ApiNameExists(second) != 0;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-apinameexists-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-apinameexists-uoapinameexistsname--uoapinameexistsstring"></a>
#### `UO.ApiNameExists(name)` — `UO.ApiNameExists(String)`

**Parametri:** `name` (String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiNameExists`](IT-Runtime-Helpers-0#helper-0b04464a550f85ad).
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](IT-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int ApiNameExists(string name)

        {

            string normalized = NormalizeApiName(name);

            return metadata.NativeSubrutines.Any(definition =>

                definition.Name.Equals(normalized, StringComparison.OrdinalIgnoreCase)) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-apiparameterexists"></a>

[Українська](UO-Commands-01#entry-api-uo-apiparameterexists) · [Русский](RU-UO-Commands-01#entry-api-uo-apiparameterexists) · [English](EN-UO-Commands-01#entry-api-uo-apiparameterexists) · [Deutsch](DE-UO-Commands-01#entry-api-uo-apiparameterexists) · [Français](FR-UO-Commands-01#entry-api-uo-apiparameterexists) · [Italiano](IT-UO-Commands-01#entry-api-uo-apiparameterexists) · [Español](ES-UO-Commands-01#entry-api-uo-apiparameterexists) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-apiparameterexists) · [日本語](JA-UO-Commands-01#entry-api-uo-apiparameterexists) · [한국어](KO-UO-Commands-01#entry-api-uo-apiparameterexists)

<a name="entry-api-uo-apiparameterexists-uoapiparameterexists"></a>
## UO.ApiParameterExists

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-apiparameterexists-firme-c"></a>
### Firme C

```csharp
int UO.ApiParameterExists(object? name);
```

Controlla se è registrato un valore di runtime o un oggetto denominato.

<a name="entry-api-uo-apiparameterexists-parametri"></a>
### Parametri

- `name` - Obbligatorio string: Il nome esatto registrato, non l'espressione chiamante. Gli spazi tra maiuscole e bordi non sono importanti; UO. non viene aggiunto automaticamente. Un nome vuoto o sconosciuto dà 0. Le procedure utente non vengono prese in considerazione.

<a name="entry-api-uo-apiparameterexists-valore-restituito"></a>
### Valore restituito

`int`: `1` indica che il nome è registrato, `0` che non lo è. In C# usa `result != 0` o `result == 0`. Confrontare `int` con `true` o `false` non è valido. La registrazione non conferma un’azione del server.

<a name="entry-api-uo-apiparameterexists-comportamento"></a>
### Comportamento

<a name="entry-api-uo-apiparameterexists-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-apiparameterexists-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.ApiParameterExists("backpack");
UO.Print("ApiParameterExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-apiparameterexists-1-uoapiparameterexists---1---sceneggiatura-diretta"></a>
#### 1. UO.ApiParameterExists - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il primo esempio testa il nome del gioco con un UO esplicito. e restituisce 1. Il nome esatto da testare e il numero di argomenti quando è richiesto sono visibili nella chiamata.

```csharp
return UO.ApiParameterExists("UO.GetHP");
```

<a name="entry-api-uo-apiparameterexists-2-uoapiparameterexists--2--funzione-di-script"></a>
#### 2. UO.ApiParameterExists — 2 — funzione di script

Viene verificato il selettore registrato `backpack`, che restituisce `1`. Non vengono verificati i parametri dei metodi C# né l’esistenza di uno zaino nel mondo di gioco.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var name = "backpack";
    return UO.ApiParameterExists(name);
    return null;
}
```

<a name="entry-api-uo-apiparameterexists-3-uoapiparameterexists---3---classe-dello-scenario"></a>
#### 3. UO.ApiParameterExists - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- Il terzo esempio contiene una funzione di supporto completa. Confronta la forma breve rimossa o l'arità non supportata con la forma disponibile. I parametri nome, primo, secondo e conteggio passano i nomi/conteggi invariati. Il risultato è 0 per i controlli di chiamata e 0:1 per i controlli di valore.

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
        return CompareNames("GetHP", "UO.GetHP");
        return null;
    }

    dynamic CompareNames(dynamic first, dynamic second)
    {
        return Convert.ToString(UO.ApiParameterExists(first)) + ":" + Convert.ToString(UO.ApiParameterExists(second));
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-apiparameterexists-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-apiparameterexists-uoapiparameterexistsname--uoapiparameterexistsstring"></a>
#### `UO.ApiParameterExists(name)` — `UO.ApiParameterExists(String)`

**Parametri:** `name` (String)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiParameterExists`](IT-Runtime-Helpers-5#helper-5a06539c0d471ef3).
- [`InjectionScript.Runtime.Metadata.IntrinsicVariableExists`](IT-Runtime-Helpers-B#helper-b2372a7e4d1be25e): `metadata.IntrinsicVariableExists(value)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int ApiParameterExists(string name)

        {

            string value = (name ?? string.Empty).Trim();

            if (value.Length == 0)

                return 0;



            if (Metadata.ShortcutVariables.Any(item => item.Equals(value, StringComparison.OrdinalIgnoreCase)))

                return 1;



            return metadata.IntrinsicVariableExists(value) ? 1 : 0;

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-apisignatureexists"></a>

[Українська](UO-Commands-01#entry-api-uo-apisignatureexists) · [Русский](RU-UO-Commands-01#entry-api-uo-apisignatureexists) · [English](EN-UO-Commands-01#entry-api-uo-apisignatureexists) · [Deutsch](DE-UO-Commands-01#entry-api-uo-apisignatureexists) · [Français](FR-UO-Commands-01#entry-api-uo-apisignatureexists) · [Italiano](IT-UO-Commands-01#entry-api-uo-apisignatureexists) · [Español](ES-UO-Commands-01#entry-api-uo-apisignatureexists) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-apisignatureexists) · [日本語](JA-UO-Commands-01#entry-api-uo-apisignatureexists) · [한국어](KO-UO-Commands-01#entry-api-uo-apisignatureexists)

<a name="entry-api-uo-apisignatureexists-uoapisignatureexists"></a>
## UO.ApiSignatureExists

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-apisignatureexists-firme-c"></a>
### Firme C

```csharp
int UO.ApiSignatureExists(object? name, object? argumentCount);
```

Verifica la registrazione di un nome con il numero di argomenti specificato.

<a name="entry-api-uo-apisignatureexists-parametri"></a>
### Parametri

- `name` - Obbligatorio string: Il nome esatto registrato, non l'espressione chiamante. Gli spazi tra maiuscole e bordi non sono importanti; UO. non viene aggiunto automaticamente. Un nome vuoto o sconosciuto dà 0. Le procedure utente non vengono prese in considerazione.
- `argumentCount` — Obbligatorio int: il numero completo di argomenti posizionali, inclusi quelli opzionali passati esplicitamente. Una quantità negativa o non supportata dà 0. I tipi degli argomenti stessi non vengono controllati.

<a name="entry-api-uo-apisignatureexists-valore-restituito"></a>
### Valore restituito

`int`: `1` indica che il nome è registrato, `0` che non lo è. In C# usa `result != 0` o `result == 0`. Confrontare `int` con `true` o `false` non è valido. La registrazione non conferma un’azione del server.

<a name="entry-api-uo-apisignatureexists-comportamento"></a>
### Comportamento

<a name="entry-api-uo-apisignatureexists-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-apisignatureexists-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.ApiSignatureExists("UO.GetType", 1);
UO.Print("ApiSignatureExists: " + Convert.ToString(result));
```

<a name="entry-api-uo-apisignatureexists-1-uoapisignatureexists---1---sceneggiatura-diretta"></a>
#### 1. UO.ApiSignatureExists - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Il primo esempio testa il nome del gioco con un UO esplicito. e restituisce 1. Il nome esatto da testare e il numero di argomenti quando è richiesto sono visibili nella chiamata.

```csharp
return UO.ApiSignatureExists("UO.GetType",1);
```

<a name="entry-api-uo-apisignatureexists-2-uoapisignatureexists--2--funzione-di-script"></a>
#### 2. UO.ApiSignatureExists — 2 — funzione di script

Vengono verificate le forme di `UO.FindType` con uno e zero argomenti. Il risultato è la stringa `"1:0"`; la forma senza argomenti non è registrata.

```csharp
return  RunScenario();
 object? RunScenario()
{
    return Convert.ToString(UO.ApiSignatureExists("UO.FindType", 1)) + ":" + Convert.ToString(UO.ApiSignatureExists("UO.FindType", 0));
    return null;
}
```

<a name="entry-api-uo-apisignatureexists-3-uoapisignatureexists---3---classe-dello-scenario"></a>
#### 3. UO.ApiSignatureExists - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- Il terzo esempio contiene una funzione di supporto completa. Confronta la forma breve rimossa o l'arità non supportata con la forma disponibile. I parametri nome, primo, secondo e conteggio passano i nomi/conteggi invariati. Il risultato è 0 per i controlli di chiamata e 0:1 per i controlli di valore.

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
        return CheckForm("UO.GetType", 0);
        return null;
    }

    dynamic CheckForm(dynamic name, dynamic count)
    {
        return UO.ApiSignatureExists(name, count);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-apisignatureexists-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-apisignatureexists-uoapisignatureexistsname-argumentcount--uoapisignatureexistsstringinteger"></a>
#### `UO.ApiSignatureExists(name, argumentCount)` — `UO.ApiSignatureExists(String,Integer)`

**Parametri:** `name` (String), `argumentCount` (Integer)

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ApiSignatureExists`](IT-Runtime-Helpers-3#helper-300ad5ea123b474b).
- [`InjectionScript.Runtime.Metadata.NativeSubrutineExists`](IT-Runtime-Helpers-D#helper-d277bd32545f6cd4): `metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount)`.
- [`InjectionScript.Runtime.InjectionApiUO.NormalizeApiName`](IT-Runtime-Helpers-6#helper-64f147eab42c6214): `NormalizeApiName(name)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public int ApiSignatureExists(string name, int argumentCount)

            => metadata.NativeSubrutineExists(NormalizeApiName(name), argumentCount) ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-arm"></a>

[Українська](UO-Commands-02#entry-api-uo-arm) · [Русский](RU-UO-Commands-02#entry-api-uo-arm) · [English](EN-UO-Commands-01#entry-api-uo-arm) · [Deutsch](DE-UO-Commands-01#entry-api-uo-arm) · [Français](FR-UO-Commands-01#entry-api-uo-arm) · [Italiano](IT-UO-Commands-01#entry-api-uo-arm) · [Español](ES-UO-Commands-01#entry-api-uo-arm) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-arm) · [日本語](JA-UO-Commands-01#entry-api-uo-arm) · [한국어](KO-UO-Commands-01#entry-api-uo-arm)

<a name="entry-api-uo-arm-uoarm"></a>
## UO.Arm

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-arm-firme-c"></a>
### Firme C

```csharp
void UO.Arm(object? name);
```

Ripristina un set di armi e scudi con nome precedentemente salvato.

<a name="entry-api-uo-arm-parametri"></a>
### Parametri

- `name` — Nome della stringa del set, ad esempio "viaggio" o "battaglia". I nomi non fanno distinzione tra maiuscole e minuscole. L'abbigliamento e i set di armi sono tenuti separatamente: in entrambi è consentito lo stesso nome. Questa non è una cosa ID o un nome file. Solo SetDress consente l'assenza di un nome: quindi viene registrato un set separato per DressSavedSet/EquipDressSet.

<a name="entry-api-uo-arm-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; non assegnare il risultato né confrontarlo con true. Il salvataggio e l'eliminazione modificano la voce, non l'attrezzatura.

<a name="entry-api-uo-arm-comportamento"></a>
### Comportamento

- Abbigliamento: strati 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24. Armi: solo 1 e 2. Capelli, barba, zaino, animale e banca non sono inclusi in questi set.
- Le cose specifiche serial già caricate vengono registrate nei propri livelli. Salvando nuovamente lo stesso nome si sostituisce la voce. Anche gli strati vuoti hanno senso: una volta ripristinati, il corrispondente strato occupato verrà rilasciato nel proprio zaino. Pertanto, un set completamente vuoto salvato rimuove gli elementi dai suoi livelli.
- Il set viene archiviato nello stato di runtime. La chiamata stessa non crea un file e non garantisce che il set verrà trasferito su un altro profilo o su un nuovo runtime. Innanzitutto, salva il set desiderato nel suo stato utilizzato. Il caricamento/salvataggio dello stato generale del client è un meccanismo separato.
- Una corrispondenza esatta tra il ID corrente e quello salvato viene saltata, senza essere utilizzata/rilanciata nuovamente. Un elemento mancante non viene sostituito da un type simile. Il fallimento di un'operazione non cancella quelle riuscite e non interferisce con i tentativi delle altre; Non esiste un rollback automatico. Hai bisogno di connessione e materiale caricato. Quando rimosso, viene utilizzato un vero zaino.
- UO.Set("equipfordress", 0) seleziona la richiesta di utilizzo dell'oggetto (modalità iniziale); valore diverso da zero: raccogli/equipaggia. Lo strato indossabile desiderato viene controllato in entrambe le modalità. Un capo già indossato non può essere cambiato con l'uso ripetuto. DressSpeed è valido dopo la richiesta accettata, il ritiro rispetta inoltre DropDelay.
- Dress e Arm restituiscono void anche in caso di guasto. Il messaggio che le richieste sono state accettate non significa conferma da parte del server. Per la continuazione dipendente dall'indossamento, controllare gli strati effettivi con aspettative limitate.
- [UO.SetDress](IT-UO-Commands-22#entry-api-uo-setdress) · [UO.Dress](IT-UO-Commands-05#entry-api-uo-dress) · [UO.DressSavedSet](IT-UO-Commands-05#entry-api-uo-dresssavedset) · [UO.SetArm](IT-UO-Commands-22#entry-api-uo-setarm) · [UO.Arm](IT-UO-Commands-01#entry-api-uo-arm) · [UO.DressSpeed](IT-UO-Commands-05#entry-api-uo-dressspeed)

<a name="entry-api-uo-arm-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-arm-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Arm");
UO.Arm("battle");
```

<a name="entry-api-uo-arm-1-uso-diretto---script-diretto"></a>
#### 1. Uso diretto - script diretto

**Parametri e flusso di esecuzione:**

- Il set richiesto deve essere salvato in precedenza nello stesso stato di runtime. Non chiamare SetDress/SetArm subito prima di ogni ripristino: questo sovrascriverà la destinazione con gli elementi correnti.

```csharp
UO.Arm("battle");
```

<a name="entry-api-uo-arm-2-nomi-e-modalità-query---funzione-script"></a>
#### 2. Nomi e modalità query - Funzione script

**Parametri e flusso di esecuzione:**

- Un equipfordress diverso da zero seleziona raccolta/equipaggiamento; 350 — millisecondi DressSpeed. Queste impostazioni rimangono in fase di esecuzione dopo l'esempio. La rimozione e l'indossamento vengono decisi dal server.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Set("equipfordress", 1);
    UO.DressSpeed(350);
    UO.Arm("battle");
    return null;
}
```

<a name="entry-api-uo-arm-3-script-di-supporto-completo-classe-di-script"></a>
#### 3. Script di supporto completo: classe di script

**Parametri e flusso di esecuzione:**

- lasttarget — ID cose che dovrebbero essere incluse in un set precedentemente salvato. Lo strato di controllo 3 significa scarpe, 1 significa mano destra. AwaitSlot effettua controlli fino a 20 con una pausa di 100 ms e non ripete il comando. Ciò conferma solo l'elemento selezionato, non l'intero set.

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
        var expected = Asc(UO.GetSerial("lasttarget"), 0);
        if (Truth(expected == 0))
        {
            return 0;
        }

        UO.Arm("battle");
        return AwaitSlot(1, expected);
        return null;
    }

    dynamic AwaitSlot(dynamic layer, dynamic expected)
    {
        for (int attempt = (int)(1); attempt <= 20; attempt += (int)(1))
        {
            if (Truth(UO.ObjAtLayerEx(layer, UO.Self()) == expected))
            {
                return 1;
            }

            UO.Wait(100);
        }

        return 0;
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-arm-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-arm-uoarmname--uoarmstring"></a>
#### `UO.Arm(name)` — `UO.Arm(String)`

**Parametri:** `name` (String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Arm`](IT-Runtime-Helpers-F#helper-f63ff3905cab5841).
- [`InjectionScript.Runtime.InjectionApiUO.Equip`](IT-Runtime-Helpers-2#helper-22a9a43fecdb5dc9): `Equip(name, armSets, weaponLayers, "Weapon set requests processed.", "No weapons set with setarm.")`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Arm(string name)

            => Equip(name, armSets, weaponLayers, "Weapon set requests processed.", "No weapons set with setarm.");
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-armor"></a>

[Українська](UO-Commands-02#entry-api-uo-armor) · [Русский](RU-UO-Commands-02#entry-api-uo-armor) · [English](EN-UO-Commands-01#entry-api-uo-armor) · [Deutsch](DE-UO-Commands-01#entry-api-uo-armor) · [Français](FR-UO-Commands-01#entry-api-uo-armor) · [Italiano](IT-UO-Commands-01#entry-api-uo-armor) · [Español](ES-UO-Commands-01#entry-api-uo-armor) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-armor) · [日本語](JA-UO-Commands-01#entry-api-uo-armor) · [한국어](KO-UO-Commands-01#entry-api-uo-armor)

<a name="entry-api-uo-armor-uoarmor"></a>
## UO.Armor

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-armor-firme-c"></a>
### Firme C

```csharp
int UO.Armor();
```

Legge il campo di resistenza del personaggio attuale: armatura/resistenza fisica.

<a name="entry-api-uo-armor-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="entry-api-uo-armor-valore-restituito"></a>
### Valore restituito

int: valore dello stato con segno, -32768..32767 nel modello client. Il valore negativo viene mantenuto. 0 può essere resistenza reale, mancanza di dati o giocatore scomparso/distrutto; GetResist fornisce anche 0 per un selettore sconosciuto. Questo non è un bool, ID, limite di abilità o resistenza. 1 significa un punto, non un successo.

<a name="entry-api-uo-armor-comportamento"></a>
### Comportamento

- Il comando non accetta argomenti. Usa le firme esatte sopra.
- La lettura nel thread del gioco richiede Player.PhysicalResistance se il Player attuale esiste e non è stato distrutto; altrimenti 0. L'attrezzatura non viene ordinata, i bonus non vengono ricalcolati, lo status non viene richiesto e non c'è attesa per gli aggiornamenti. Un fantasma presente non è uguale ad un Giocatore distrutto.
- PhysicalResistance - campo armatura/stato del server: il server classico può trasmettere il valore dell'armatura e le regole con resistenze possono trasmettere resistenza fisica. API non converte dall'uno all'altro e non calcola la percentuale di riduzione del danno. Armor e gli alias fisici leggono lo stesso campo.
- CharacterStatus controlla il corpo richiesto prima di modificare il nome, la salute e le proprie caratteristiche, quindi traduce ogni parola di resistenza in una parola firmata Int16. Un corpo obbligatorio tagliato non modifica i dati precedenti. La coda opzionale type 6 mantiene le stesse regole; i comandi di resistenza non leggono i limiti massimi da esso.
- Ogni chiamata legge nuovamente i dati locali. La variabile memorizza l'istantanea; le singole letture potrebbero ricevere diversi aggiornamenti del server. Un risultato diverso da zero non verifica la connessione. Zero può essere un valore o nessun dato.
- Queste funzioni registrano l’API. Non vengono eseguite di nuovo a ogni chiamata del comando. C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-armor-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-armor-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Armor();
UO.Print("Armor: " + Convert.ToString(result));
```

<a name="entry-api-uo-armor-1-stampa-valore-salvato---script-diretto"></a>
#### 1. Stampa valore salvato - script diretto

**Parametri e flusso di esecuzione:**

- value memorizza il risultato di una chiamata. Convert.ToString formatta il numero per il registro. Non ci sono argomenti: puoi leggere il tuo personaggio.

```csharp
var value = UO.Armor();
UO.Print("PhysicalResistance: " + Convert.ToString(value));
```

<a name="entry-api-uo-armor-2-confronta-due-immagini-funzione-script"></a>
#### 2. Confronta due immagini: funzione script

**Parametri e flusso di esecuzione:**

- Tra prima e dopo ci sono UO.Wait(500) millisecondi; difference can be negative. Interim updates may be missed. La pausa si riferisce all'esempio, non al ritardo API.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.Armor();
    await Delay(500);
    var after = UO.Armor();
    var difference = after - before;
    UO.Print("Resistance change: " + Convert.ToString(difference));
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

<a name="entry-api-uo-armor-3-funzione-completa-di-test-della-resistenza-minima---classe-di-script"></a>
#### 3. Funzione completa di test della resistenza minima - Classe di script

**Parametri e flusso di esecuzione:**

- minimo=50 è un esempio di requisito, non di limite del cliente. ResistanceAtLeast rifiuta il Giocatore mancante, legge un valore e restituisce bool: true o false se valore >= minimo. La resistenza stessa non è bool. La funzione è completamente dichiarata di seguito.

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

        var value = UO.Armor();
        return value >= minimum;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-armor-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-armor-uoarmor--uoarmor"></a>
#### `UO.Armor()` — `UO.Armor()`

**Parametri:** Nessun parametro.

**Risultato:** `int` / `Integer`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-1#helper-122de3509b6c7202).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Armor`](IT-Runtime-Helpers-0#helper-0594a655f2413d4d): `bridge.Armor`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "armor": return new InjectionValue(bridge.Armor);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


<a name="entry-api-uo-attack"></a>

[Українська](UO-Commands-02#entry-api-uo-attack) · [Русский](RU-UO-Commands-02#entry-api-uo-attack) · [English](EN-UO-Commands-01#entry-api-uo-attack) · [Deutsch](DE-UO-Commands-01#entry-api-uo-attack) · [Français](FR-UO-Commands-01#entry-api-uo-attack) · [Italiano](IT-UO-Commands-01#entry-api-uo-attack) · [Español](ES-UO-Commands-01#entry-api-uo-attack) · [繁體中文](ZH-TW-UO-Commands-01#entry-api-uo-attack) · [日本語](JA-UO-Commands-02#entry-api-uo-attack) · [한국어](KO-UO-Commands-01#entry-api-uo-attack)

<a name="entry-api-uo-attack-uoattack"></a>
## UO.Attack

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

<a name="entry-api-uo-attack-firme-c"></a>
### Firme C

```csharp
void UO.Attack(object? objID);
```

Dirige una richiesta di attacco a uno specifico serial. Adatto quando il bersaglio è già stato selezionato dall'utente o trovato da un'altra squadra; Qui non esiste una ricerca indipendente per abbigliamento/distanza.

<a name="entry-api-uo-attack-parametri"></a>
### Parametri

- `objID` — Seriale mobile: int, stringa decimale/esadecimale o nome oggetto risolvibile (ad esempio lasttarget o nome AddObject). Non graphic/type o il nome della classe. Argomento richiesto; 0 non è un comando per fermare il combattimento. Per selezionare un bersaglio senza il suo ID usa la ricerca o il bersaglio del gioco.

<a name="entry-api-uo-attack-valore-restituito"></a>
### Valore restituito

void - nessun valore. Scrivi UO.Attack(enemy) su una riga separata, non var result=UO.Attack(...). La fine di una chiamata non conferma un riscontro, un danno o l'accettazione del server.

<a name="entry-api-uo-attack-comportamento"></a>
### Comportamento

- La sfida in sé non respinge morti, distanti, self, alleati, serial vuoti o oggetti. Controlla il target selezionato; preferibilmente filtrato mobile da GetMobiles/FindMan.
- Una richiesta dello script non apre la conferma dell'interfaccia per azioni criminali. Aggiorna LastAttack/NewTargetSystemSerial e invia la richiesta di attacco; il server ne decide accettazione e conseguenze. Gli attacchi manuali mantengono la conferma configurata.
- Il comando non attiva WarMode, non esegue un doppio clic, non calcola un percorso e non avvia un ciclo di attacchi ripetuti. La modalità di combattimento e il combattimento successivo dipendono dal server.
- Potrebbe verificarsi un errore di risoluzione per una stringa con un nome oggetto sconosciuto. Il test Exists dimostra la presenza di un oggetto, ma non che sia mobile; GetMobiles è dato dai cellulari.

<a name="entry-api-uo-attack-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="entry-api-uo-attack-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Attack");
UO.Attack(UO.LastTarget());
```

<a name="entry-api-uo-attack-1-attacca-lultimo-bersaglio-vivo-selezionato-dopo-aver-controllato---script-diretto"></a>
#### 1. Attacca l'ultimo bersaglio vivo selezionato dopo aver controllato - script diretto

**Parametri e flusso di esecuzione:**

- lasttarget può essere un oggetto o un personaggio amico. L'elenco consentito esclude questi casi; Attack viene chiamato al massimo una volta.

```csharp
var selected = UO.LastTarget();
var allowed = UO.GetMobiles(10, "5|6", -1, 8, false, false, true, true);
var i = 0;
while (Truth(i < ArrayLength(allowed)))
{
    if (Truth(allowed[i] == selected))
    {
        UO.Attack(selected);
        return null;
    }
    i += 1;
}
UO.Print("Selected target does not pass the filters");

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attack-2-trova-prima-il-nemico-poi-attacca-quando-laltitudine-è-disponibile---funzione-script"></a>
#### 2. Trova prima il nemico, poi attacca quando l'altitudine è disponibile - funzione script

**Parametri e flusso di esecuzione:**

- FindMan restituisce serial e non attacca. Il controllo IsDead viene aggiunto separatamente perché FindMan non ha aliveOnly.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var enemy = UO.FindMan(5, 6, true, 4, -1, -1, false);
    if (Truth(enemy == 0))
    {
        return null;
    }

    if (Truth(UO.IsDead(enemy) == 0))
    {
        UO.AddObject("enemy", enemy);
        UO.Attack(enemy);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="entry-api-uo-attack-3-bersaglio-più-vicino-con-controllo-della-geometria-separato---classe-di-scenario"></a>
#### 3. Bersaglio più vicino con controllo della geometria separato - classe di scenario

**Parametri e flusso di esecuzione:**

- GetMobiles è già ordinato dal più vicino=true. Se c'è un muro davanti al primo bersaglio, viene controllato quello successivo; la presenza di visibleOnly non sostituisce di per sé CheckLOS. La verifica del server può variare.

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
        var targets = UO.GetMobiles(8, 5, -1, 10, true, false, true, true);
        var i = 0;
        while (Truth(i < ArrayLength(targets)))
        {
            var enemy = targets[i];
            if (Truth(UO.CheckLOS(UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"), UO.GetX(enemy), UO.GetY(enemy), UO.GetZ(enemy), UO.WorldNum())))
            {
                UO.Attack(enemy);
                return null;
            }

            i += 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="entry-api-uo-attack-implementazione-del-comando"></a>
### Implementazione del comando

C# distingue maiuscole e minuscole. Usare il nome UO esatto. Confrontare i flag numerici con 0; usare bool solo se la firma restituisce bool.

<a name="entry-api-uo-attack-uoattackobjid--uoattackany"></a>
#### `UO.Attack(objID)` — `UO.Attack(Any)`

**Parametri:** `objID` (Any/Integer/String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](IT-Runtime-Helpers-2#helper-2a86e37d17bcb40f).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](IT-Runtime-Helpers-5#helper-518f157dcd908488): `bridge.Attack(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](IT-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
case "attack": bridge.Attack(Arg(0)); return InjectionValue.Unit;
```

<a name="entry-api-uo-attack-uoattackobjid--uoattackinteger"></a>
#### `UO.Attack(objID)` — `UO.Attack(Integer)`

**Parametri:** `objID` (Any/Integer/String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](IT-Runtime-Helpers-9#helper-92d9eb895bcff1af).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Attack`](IT-Runtime-Helpers-5#helper-518f157dcd908488): `bridge.Attack(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Attack(int id) => bridge.Attack(id);
```

<a name="entry-api-uo-attack-uoattackobjid--uoattackstring"></a>
#### `UO.Attack(objID)` — `UO.Attack(String)`

**Parametri:** `objID` (Any/Integer/String)

**Risultato:** `void` / `Unit`.

**Durante la chiamata:**
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](IT-Runtime-Helpers-D#helper-d4ce478e011542e0).
- [`InjectionScript.Runtime.InjectionApiUO.Attack`](IT-Runtime-Helpers-9#helper-92d9eb895bcff1af): `Attack(GetObject(id))`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](IT-Runtime-Helpers-6#helper-6f285ee84aba557a): `GetObject(id)`.

Codice interno di implementazione; non è uno script autonomo.

```csharp INTERNALIMPLEMENTATION
public void Attack(string id) => Attack(GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->


