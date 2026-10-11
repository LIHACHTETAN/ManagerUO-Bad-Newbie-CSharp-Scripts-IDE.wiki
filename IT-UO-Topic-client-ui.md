[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# Cliente UI

[Home](IT-Home) · [C#](IT-CSharp-Language-Manual) · [IDE](IT-CSharp-IDE) · [UO API](IT-UO-API-by-Topic) · [A–Z](IT-Runtime-API-Alphabetical-Index) · [Esempi](IT-Examples-and-Recipes) · [Lingue](IT-Languages)

Visualizza messaggi, finestre di servizio, visualizza oggetti e apre IDE. Questi passaggi non sostituiscono l'invio della voce al server.

## Sezioni

| Argomento | Comandi e spiegazioni |
| --- | --- |
| Print | [UO.Print](IT-UO-Topic-client-ui#uo-print) |
| ClientPrint | [UO.ClientPrint](IT-UO-Topic-client-ui#uo-clientprint) |
| Info Window | [UO.FillInfoWindow](IT-UO-Topic-client-ui#uo-fillinfowindow) · [UO.ClearInfoWindow](IT-UO-Topic-client-ui#uo-clearinfowindow) · [UO.FillNewWindow](IT-UO-Topic-client-ui#uo-fillnewwindow) |
| Text Window | [UO.TextOpen](IT-UO-Topic-client-ui#uo-textopen) · [UO.TextPrint](IT-UO-Topic-client-ui#uo-textprint) · [UO.TextClear](IT-UO-Topic-client-ui#uo-textclear) · [UO.TextClose](IT-UO-Topic-client-ui#uo-textclose) |
| Gump semplici | [UO.CloseSimpleGump](IT-UO-Topic-client-ui#uo-closesimplegump) |
| Close UI Window | [UO.CloseClientUIWindow](IT-UO-Topic-client-ui#uo-closeclientuiwindow) |
| Circle Transparency | [UO.CircleTrans](IT-UO-Topic-client-ui#uo-circletrans) |
| Show Z | [UO.SetShowZ](IT-UO-Topic-client-ui#uo-setshowz) |
| Open IDE | [UO.OpenIDE](IT-UO-Topic-client-ui#uo-openide) |

<a id="все-команды-темы"></a>
## Tutti i comandi del tema

### Messaggi

[UO.Print](IT-UO-Topic-client-ui#uo-print) · [UO.ClientPrint](IT-UO-Topic-client-ui#uo-clientprint) · [UO.ClientPrintEx](IT-UO-Topic-client-ui#uo-clientprintex) · [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint) · [UO.ColorPrint](IT-UO-Topic-client-ui#uo-colorprint) · [UO.ConsolePrint](IT-UO-Topic-client-ui#uo-consoleprint) · [UO.ServerPrint](IT-UO-Topic-client-ui#uo-serverprint) · [UO.SetSilentMode](IT-UO-Topic-client-ui#uo-setsilentmode) · [UO.ConColor](IT-UO-Topic-client-ui#uo-concolor) · [UO.FontColor](IT-UO-Topic-client-ui#uo-fontcolor)

### Finestre

[UO.ClearInfoWindow](IT-UO-Topic-client-ui#uo-clearinfowindow) · [UO.FillInfoWindow](IT-UO-Topic-client-ui#uo-fillinfowindow) · [UO.FillNewWindow](IT-UO-Topic-client-ui#uo-fillnewwindow) · [UO.TextOpen](IT-UO-Topic-client-ui#uo-textopen) · [UO.TextClear](IT-UO-Topic-client-ui#uo-textclear) · [UO.TextClose](IT-UO-Topic-client-ui#uo-textclose) · [UO.TextPrint](IT-UO-Topic-client-ui#uo-textprint) · [UO.CloseSimpleGump](IT-UO-Topic-client-ui#uo-closesimplegump) · [UO.CloseClientUIWindow](IT-UO-Topic-client-ui#uo-closeclientuiwindow) · [UO.ShowJournal](IT-UO-Topic-client-ui#uo-showjournal) · [UO.OpenIDE](IT-UO-Topic-client-ui#uo-openide) · [UO.HelpRequest](IT-UO-Topic-client-ui#uo-helprequest) · [UO.ActivateHandle](IT-UO-Topic-client-ui#uo-activatehandle) · [UO.CloseHandle](IT-UO-Topic-client-ui#uo-closehandle) · [UO.Snap](IT-UO-Topic-client-ui#uo-snap)

### Visualizzazione degli oggetti

[UO.Hide](IT-UO-Topic-client-ui#uo-hide) · [UO.ClientHide](IT-UO-Topic-client-ui#uo-clienthide) · [UO.ClientMarkChar](IT-UO-Topic-client-ui#uo-clientmarkchar) · [UO.CircleTrans](IT-UO-Topic-client-ui#uo-circletrans) · [UO.SetShowZ](IT-UO-Topic-client-ui#uo-setshowz) · [UO.Morph](IT-UO-Topic-client-ui#uo-morph)

### Figure

[UO.AddFigure](IT-UO-Topic-client-ui#uo-addfigure) · [UO.UpdateFigure](IT-UO-Topic-client-ui#uo-updatefigure) · [UO.RemoveFigure](IT-UO-Topic-client-ui#uo-removefigure) · [UO.ClearFigures](IT-UO-Topic-client-ui#uo-clearfigures)

## Esempi sull'argomento

Ogni carta comando ha diversi scenari indipendenti: codice diretto, funzioni e classi. Di seguito sono selezionati brevi scenari; restrizioni e un'analisi completa sono nelle carte.

### UO.Print

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-client-ui#uo-print)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[Parametri, risultato e tutti gli scenari](IT-UO-Topic-client-ui#uo-fillinfowindow)

```csharp
UO.FillInfoWindow("Status ready");
```

## Riferimento completo dei comandi

---

<a name="uo-activatehandle"></a>
## UO.ActivateHandle

[Українська](UO-Topic-client-ui#uo-activatehandle) · [Русский](RU-UO-Topic-client-ui#uo-activatehandle) · [English](EN-UO-Topic-client-ui#uo-activatehandle) · [Deutsch](DE-UO-Topic-client-ui#uo-activatehandle) · [Français](FR-UO-Topic-client-ui#uo-activatehandle) · [Italiano](IT-UO-Topic-client-ui#uo-activatehandle) · [Español](ES-UO-Topic-client-ui#uo-activatehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-activatehandle) · [日本語](JA-UO-Topic-client-ui#uo-activatehandle) · [한국어](KO-UO-Topic-client-ui#uo-activatehandle)

<a name="uo-activatehandle-firme-c"></a>
### Firme C#

```csharp
void UO.ActivateHandle();
```

Richiede a Windows/SDL di portare in primo piano la finestra del client corrente. Non ci sono argomenti né risultati. Questo è un comando della finestra, non un oggetto, un'abilità o un'applicazione di destinazione; la messa a fuoco effettiva dipende dal sistema di finestre.

<a name="uo-activatehandle-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-activatehandle-valore-restituito"></a>
### Valore restituito

`void`. La chiamata richiede solo l'attivazione della finestra; non riconosce che il sistema a finestre lo ha portato in primo piano.

<a name="uo-activatehandle-comportamento"></a>
### Comportamento

- Il client apre la finestra di visualizzazione del gioco tramite SDL. Il comando non invia un pacchetto di gioco né esegue un'azione nel mondo. Una finestra ridotta a icona o limitazioni del sistema di finestre potrebbero impedire l'effettiva messa a fuoco.
- RequireGameView richiede Client.Game. Se la finestra grafica ClassicUO non è aperta, il ponte lancia InvalidOperationException. SDL_RaiseWindow richiede l'apertura di una finestra esistente; La decisione sulla messa a fuoco è lasciata al sistema a finestre.

<a name="uo-activatehandle-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-activatehandle-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.ActivateHandle");
UO.ActivateHandle();
```

<a name="uo-activatehandle-1-richiedere-che-la-finestra-del-client-venga-portata-in-primo-piano---sceneggiatura-diretta"></a>
#### 1. Richiedere che la finestra del client venga portata in primo piano. - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiedere che la finestra del client venga portata in primo piano.

```csharp
UO.ActivateHandle();
```

<a name="uo-activatehandle-2-non-richiedere-il-focus-della-finestra-prima-di-connetterti-al-gioco---funzione-di-script"></a>
#### 2. Non richiedere il focus della finestra prima di connetterti al gioco. - funzione di script

**Parametri e flusso di esecuzione:**

- Non richiedere il focus della finestra prima di connetterti al gioco.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-activatehandle-3-avvolgi-lazione-della-finestra-in-una-procedura-riutilizzabile---lezione-di-sceneggiatura"></a>
#### 3. Avvolgi l'azione della finestra in una procedura riutilizzabile. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Avvolgi l'azione della finestra in una procedura riutilizzabile.
- Eseguire la richiesta tramite una procedura ausiliaria.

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
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```

---

<a name="uo-addfigure"></a>
## UO.AddFigure

[Українська](UO-Topic-client-ui#uo-addfigure) · [Русский](RU-UO-Topic-client-ui#uo-addfigure) · [English](EN-UO-Topic-client-ui#uo-addfigure) · [Deutsch](DE-UO-Topic-client-ui#uo-addfigure) · [Français](FR-UO-Topic-client-ui#uo-addfigure) · [Italiano](IT-UO-Topic-client-ui#uo-addfigure) · [Español](ES-UO-Topic-client-ui#uo-addfigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-addfigure) · [日本語](JA-UO-Topic-client-ui#uo-addfigure) · [한국어](KO-UO-Topic-client-ui#uo-addfigure)

<a name="uo-addfigure-firme-c"></a>
### Firme C#

```csharp
dynamic UO.AddFigure(object? arg0);
```

Aggiunge una figura locale alla mappa del mondo ClassicUO e restituisce il suo ID. La figura viene memorizzata sul lato client, il server di gioco non viene informato.

<a name="uo-addfigure-parametri"></a>
### Parametri

<a name="uo-addfigure-valore-restituito"></a>
### Valore restituito

`int` è il positivo ID della cifra aggiunta. Se i dati della cifra non sono corretti o la carta si rifiuta di aggiungerla, viene restituito `0`. Trasferisci il ID ricevuto su `UO.UpdateFigure` o `UO.RemoveFigure`.

<a name="uo-addfigure-comportamento"></a>
### Comportamento

- Crea una figura locale per `WorldMapGump`. Sono supportati linea, ellisse, rettangolo, freccia direzionale e testo. Le coordinate `fcWorld` seguono la trasformazione e la scala della mappa; `fcScreen` sono misurati rispetto alla finestra della mappa. Vengono visualizzate le forme per la sfaccettatura selezionata.

Formato array: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. `kind`: `0` linea, `1` ellisse, `2` rettangolo, `3` freccia direzionale, `4` testo. `coord`: schermata `0` world, `1`. `color` utilizza l'ordine dei byte Delphi `TColor` (`0x00BBGGRR`). Per una freccia con coordinate mondiali e `x2=0,y2=0`, il punto iniziale è il carattere corrente. Gli storici `brushColor` e `brushStyle` sono adottati per compatibilità; l'ombreggiatura visiva non garantisce una corrispondenza completa con Delphi.

La figura rimane nella raccolta del cliente finché non viene eliminata/eliminata o il processo termina. Cambiando faccetta si nascondono solo le figure appartenenti ad un'altra faccetta.
- È accettato un minimo di campi 9. Se manca worldNum viene utilizzata la carta corrente; senza testo, viene presa una stringa vuota. il tipo è limitato a 0..4, coordinata - 0..1; altri significati danno 0. Negativo worldNum consente la visualizzazione su qualsiasi aspetto. Il contatore ID viene incrementato prima che venga controllato SetYokoMapFigure, quindi un pezzo rifiutato può lasciare uno spazio vuoto in ID. Raccolta WorldMapGump statico in corso; gli script regolari di un gestore utilizzano uno stato di runtime persistente comune.
- brushColor e brushStyle vengono salvati nella voce, ma il renderer corrente non li utilizza. La linea e il rettangolo vengono disegnati come un contorno; l'ellisse è composta da segmenti 32. La firma del testo viene disegnata solo per kind=4; altri tipi non lo emettono. color specifica il contorno nel formato COLORREF 0x00BBGGRR.

<a name="uo-addfigure-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-addfigure-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-addfigure-1-contorno-rosso-di-un-rettangolo-sulla-mappa-di-gioco---script-diretto"></a>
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

<a name="uo-addfigure-2-una-freccia-che-va-da-un-personaggio-a-un-punto-sulla-mappa-di-gioco-una-funzione-dello-script"></a>
#### 2. Una freccia che va da un personaggio a un punto sulla mappa di gioco: una funzione dello script

**Parametri e flusso di esecuzione:**

- Con le coordinate world e x2=0,y2=0 l'origine della freccia viene presa dalla posizione del carattere quando viene disegnata. il testo con il valore East per kind=3 non viene restituito.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

<a name="uo-addfigure-3-crea-una-linea-blu-tra-due-punti-della-sfaccettatura-corrente---lezione-di-sceneggiatura"></a>
#### 3. Crea una linea blu tra due punti della sfaccettatura corrente. - lezione di sceneggiatura

**Parametri e flusso di esecuzione:**

- Crea una linea blu tra due punti della sfaccettatura corrente.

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

---

<a name="uo-charprint"></a>
## UO.CharPrint

[Українська](UO-Topic-client-ui#uo-charprint) · [Русский](RU-UO-Topic-client-ui#uo-charprint) · [English](EN-UO-Topic-client-ui#uo-charprint) · [Deutsch](DE-UO-Topic-client-ui#uo-charprint) · [Français](FR-UO-Topic-client-ui#uo-charprint) · [Italiano](IT-UO-Topic-client-ui#uo-charprint) · [Español](ES-UO-Topic-client-ui#uo-charprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-charprint) · [日本語](JA-UO-Topic-client-ui#uo-charprint) · [한국어](KO-UO-Topic-client-ui#uo-charprint)

<a name="uo-charprint-firme-c"></a>
### Firme C#

```csharp
void UO.CharPrint(object? arg0, object? arg1);
void UO.CharPrint(object? arg0, object? arg1, object? arg2);
```

Crea un'iscrizione visibile solo a te sopra l'oggetto caricato: ad esempio, un segno del bersaglio selezionato o un avvertimento sopra il tuo personaggio. Questo non è il discorso del personaggio o il messaggio nella parte inferiore della finestra di gioco.

<a name="uo-charprint-parametri"></a>
### Parametri

- `id` è il seriale dell'oggetto, non graphic/type o una coordinata. UO.CharPrint nella forma a tre argomenti comprende anche self, lasttarget e i nomi degli oggetti memorizzati. Per SenderID in UO.ClientPrintEx utilizzare un numero, ad esempio UO.Hex2Int(UO.GetSerial("self")); gli alias di stringa non vengono risolti come oggetti lì.
- `color` è UO hue, non RGB. Vengono presi i bit 16 meno significativi del numero; 0x0044 è un esempio. -1 diventa 0xFFFF invece di significare "qualsiasi colore". Il colore ConColor non è utilizzato qui.

<a name="uo-charprint-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="uo-charprint-comportamento"></a>
### Comportamento

- L'oggetto deve esistere nel mondo caricato e non essere eliminato; il testo vuoto o il target mancante non vengono disegnati. Il comando non scarica l'oggetto dal server. Il server e gli altri giocatori non ricevono questo messaggio. Senza la finestra di gioco, l'iscrizione non è visibile al mondo; non sostituisce il syslog del manager.
- UO.CharPrint(color, msg) seleziona il suo personaggio. UO.CharPrint(id, color, msg) seleziona l'oggetto specificato. Entrambe le forme utilizzano il carattere 3. UO.ClientPrintEx richiede tutti e quattro gli argomenti nell'ordine SenderID, Colore, Carattere, Testo.
- Il numero del carattere è UO, non la dimensione in punti o il nome del carattere di Windows. Il numero è limitato all'intervallo 0..255; La disponibilità di un carattere specifico dipende dai file di gioco. Nell'esempio, 3 è il numero del carattere normale.
- GetSerial restituisce una stringa esadecimale. Hex2Int lo trasforma in un int prima di confrontarlo con il numero 0; la stringa "0x00000000" non può essere selezionata come numero 0.
- [UO.Print](IT-UO-Topic-client-ui#uo-print) · [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint) · [UO.ClientPrintEx](IT-UO-Topic-client-ui#uo-clientprintex) · [UO.AddToSystemJournalEx](IT-UO-Topic-journal#uo-addtosystemjournalex)

<a name="uo-charprint-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-charprint-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.CharPrint");
UO.CharPrint(0x0044, "Ready");
```

<a name="uo-charprint-1-uocharprint---1---sceneggiatura-diretta"></a>
#### 1. UO.CharPrint - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La prima forma CharPrint posiziona Ready sopra il suo carattere. ClientPrintEx lo riceve serial tramite UO.Hex2Int(UO.GetSerial("self")) e passa esplicitamente il carattere a 3. L'iscrizione non include alcuna modalità di gioco.
- GetSerial restituisce una stringa esadecimale. Hex2Int lo trasforma in un int prima di confrontarlo con il numero 0; la stringa "0x00000000" non può essere selezionata come numero 0.

```csharp
UO.CharPrint(0x0044, "Ready");
```

<a name="uo-charprint-2-uocharprint--2--funzione-di-script"></a>
#### 2. UO.CharPrint — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- target — serial dell'ultimo target. Zero significa che non c'è nessuno da taggare in questo esempio. Target selezionato - solo firma locale: il target non viene attaccato e il target del server attivo non viene riempito.
- GetSerial restituisce una stringa esadecimale. Hex2Int lo trasforma in un int prima di confrontarlo con il numero 0; la stringa "0x00000000" non può essere selezionata come numero 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.CharPrint(target, 0x0044, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-charprint-3-uocharprint---3---classe-dello-scenario"></a>
#### 3. UO.CharPrint - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- ShowWeightWarning è dichiarato integralmente di seguito. Confronta il peso con un limite positivo noto e riscrive il suo personaggio solo quando è sovraccarico; non butta via niente. Convert.ToString trasforma il peso in testo.
- GetSerial restituisce una stringa esadecimale. Hex2Int lo trasforma in un int prima di confrontarlo con il numero 0; la stringa "0x00000000" non può essere selezionata come numero 0.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.CharPrint(UO.Hex2Int(UO.GetSerial("self")), 0x0044, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-circletrans"></a>
## UO.CircleTrans

[Українська](UO-Topic-client-ui#uo-circletrans) · [Русский](RU-UO-Topic-client-ui#uo-circletrans) · [English](EN-UO-Topic-client-ui#uo-circletrans) · [Deutsch](DE-UO-Topic-client-ui#uo-circletrans) · [Français](FR-UO-Topic-client-ui#uo-circletrans) · [Italiano](IT-UO-Topic-client-ui#uo-circletrans) · [Español](ES-UO-Topic-client-ui#uo-circletrans) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-circletrans) · [日本語](JA-UO-Topic-client-ui#uo-circletrans) · [한국어](KO-UO-Topic-client-ui#uo-circletrans)

<a name="uo-circletrans-firme-c"></a>
### Firme C#

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? arg0);
```

Legge o modifica l'impostazione del cerchio di trasparenza del profilo attivo.

<a name="uo-circletrans-parametri"></a>
### Parametri

- `enabled` - int: 0 disabilita, qualsiasi valore diverso da zero abilita. Senza argomenti, l'impostazione è di sola lettura.

<a name="uo-circletrans-valore-restituito"></a>
### Valore restituito

Senza argomento int 1/0; la forma con un argomento restituisce null.

<a name="uo-circletrans-comportamento"></a>
### Comportamento

- La lettura in assenza di profilo dà 0. Una voce senza profilo stampa un errore; se c'è un profilo, cambia UseCircleOfTransparency e salva il profilo. Questa è una personalizzazione visiva del client.

<a name="uo-circletrans-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-circletrans-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.CircleTrans();
UO.Print("CircleTrans: " + Convert.ToString(result));
```

<a name="uo-circletrans-1-impostazioni-di-lettura-script-diretto"></a>
#### 1. Impostazioni di lettura: script diretto

**Parametri e flusso di esecuzione:**

- La lettura non cambia il profilo.

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

<a name="uo-circletrans-2-abilita-trasparenza---funzione-script"></a>
#### 2. Abilita trasparenza - Funzione script

**Parametri e flusso di esecuzione:**

- La registrazione mantiene attivo il cerchio di trasparenza.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.CircleTrans(1);
    return null;
}
```

<a name="uo-circletrans-3-ripristina-valore-precedente---classe-script"></a>
#### 3. Ripristina valore precedente - Classe script

**Parametri e flusso di esecuzione:**

- Il flag salvato viene ripristinato dopo una modifica temporanea dell'impostazione.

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
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```

---

<a name="uo-clearfigures"></a>
## UO.ClearFigures

[Українська](UO-Topic-client-ui#uo-clearfigures) · [Русский](RU-UO-Topic-client-ui#uo-clearfigures) · [English](EN-UO-Topic-client-ui#uo-clearfigures) · [Deutsch](DE-UO-Topic-client-ui#uo-clearfigures) · [Français](FR-UO-Topic-client-ui#uo-clearfigures) · [Italiano](IT-UO-Topic-client-ui#uo-clearfigures) · [Español](ES-UO-Topic-client-ui#uo-clearfigures) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clearfigures) · [日本語](JA-UO-Topic-client-ui#uo-clearfigures) · [한국어](KO-UO-Topic-client-ui#uo-clearfigures)

<a name="uo-clearfigures-firme-c"></a>
### Firme C#

```csharp
void UO.ClearFigures();
```

Elimina tutte le forme di mappa personalizzate e le relative voci di runtime.

<a name="uo-clearfigures-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-clearfigures-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-clearfigures-comportamento"></a>
### Comportamento

- Cancella WorldMapGump.ClearYokoMapFigures e state.MapFigures. La mappa base e UserStatics non sono cambiate.
- ClearYokoMapFigures cancella la raccolta statica di WorldMapGump in corso, quindi il comando cancella MapFigures dal suo stato di runtime. L'ambito della pulizia è determinato dalla raccolta client complessiva, non solo dal nome dello script chiamante.
- Vengono mantenute le normali etichette della mappa personalizzata (userMarkers.usr).

<a name="uo-clearfigures-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-clearfigures-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.ClearFigures");
UO.ClearFigures();
```

<a name="uo-clearfigures-1-stato-chiaro-sceneggiatura-diretta"></a>
#### 1. Stato chiaro: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Elimina tutte le forme di mappa personalizzate e le relative voci di runtime.

```csharp
UO.ClearFigures();
```

<a name="uo-clearfigures-2-cancella-dopo-linstallazione---funzione-script"></a>
#### 2. Cancella dopo l'installazione - funzione script

**Parametri e flusso di esecuzione:**

- Crea una forma locale per la mappa corrente, quindi elimina tutte le forme personalizzate.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
    return null;
}
```

<a name="uo-clearfigures-3-rieliminazione-classe-di-script"></a>
#### 3. Rieliminazione: classe di script

**Parametri e flusso di esecuzione:**

- La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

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
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```

---

<a name="uo-clearinfowindow"></a>
## UO.ClearInfoWindow

[Українська](UO-Topic-client-ui#uo-clearinfowindow) · [Русский](RU-UO-Topic-client-ui#uo-clearinfowindow) · [English](EN-UO-Topic-client-ui#uo-clearinfowindow) · [Deutsch](DE-UO-Topic-client-ui#uo-clearinfowindow) · [Français](FR-UO-Topic-client-ui#uo-clearinfowindow) · [Italiano](IT-UO-Topic-client-ui#uo-clearinfowindow) · [Español](ES-UO-Topic-client-ui#uo-clearinfowindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clearinfowindow) · [日本語](JA-UO-Topic-client-ui#uo-clearinfowindow) · [한국어](KO-UO-Topic-client-ui#uo-clearinfowindow)

<a name="uo-clearinfowindow-firme-c"></a>
### Firme C#

```csharp
void UO.ClearInfoWindow();
```

Cancella le righe della finestra di testo del client.

<a name="uo-clearinfowindow-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-clearinfowindow-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-clearinfowindow-comportamento"></a>
### Comportamento

- TextClear cancella il buffer; se la finestra era aperta, la aggiorna con contenuto vuoto. La finestra non si chiude necessariamente.

<a name="uo-clearinfowindow-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-clearinfowindow-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.ClearInfoWindow");
UO.ClearInfoWindow();
```

<a name="uo-clearinfowindow-1-stato-chiaro-sceneggiatura-diretta"></a>
#### 1. Stato chiaro: sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cancella le righe della finestra di testo del client.

```csharp
UO.ClearInfoWindow();
```

<a name="uo-clearinfowindow-2-cancella-dopo-linstallazione---funzione-script"></a>
#### 2. Cancella dopo l'installazione - funzione script

**Parametri e flusso di esecuzione:**

- Cancella una riga della finestra di testo aggiunta in precedenza.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

<a name="uo-clearinfowindow-3-rieliminazione-classe-di-script"></a>
#### 3. Rieliminazione: classe di script

**Parametri e flusso di esecuzione:**

- La cancellazione di un set vuoto è accettabile e non crea una nuova impostazione.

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
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```

---

<a name="uo-clienthide"></a>
## UO.ClientHide

[Українська](UO-Topic-client-ui#uo-clienthide) · [Русский](RU-UO-Topic-client-ui#uo-clienthide) · [English](EN-UO-Topic-client-ui#uo-clienthide) · [Deutsch](DE-UO-Topic-client-ui#uo-clienthide) · [Français](FR-UO-Topic-client-ui#uo-clienthide) · [Italiano](IT-UO-Topic-client-ui#uo-clienthide) · [Español](ES-UO-Topic-client-ui#uo-clienthide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clienthide) · [日本語](JA-UO-Topic-client-ui#uo-clienthide) · [한국어](KO-UO-Topic-client-ui#uo-clienthide)

<a name="uo-clienthide-firme-c"></a>
### Firme C#

```csharp
dynamic UO.ClientHide(object? arg0);
```

Nasconde serial un oggetto caricato o un altro personaggio solo nella visualizzazione ClassicUO, inclusi contenitori, bambole di carta e oggetti equipaggiati.

<a name="uo-clienthide-parametri"></a>
### Parametri

- `ObjID` — Seriale dell'oggetto specifico caricato: int o stringa esadecimale/decimale. Questo non è graphic/type. Per un nome salvato, utilizzare GetSerial(nome). Il parametro è obbligatorio; la vista non appare.

<a name="uo-clienthide-valore-restituito"></a>
### Valore restituito

int 1 dopo aver trasmesso il comando della plancia. Il risultato storico non conferma la presenza dell'oggetto: anche per un bridge serial o self sconosciuto restituisce un errore e il runtime restituisce 1. Non utilizzare questo valore come test per nascondersi con successo. I metadati di compatibilità mostrano object?.

<a name="uo-clienthide-comportamento"></a>
### Comportamento

- È richiesto esattamente un argomento. Per selezionare con il mouse, utilizzare UO.Hide().
- Hide(serial) agisce immediatamente su un oggetto caricato noto. Passa serial di uno stack/oggetto specifico anziché graphic/type. Lo stack selezionato viene completamente nascosto, indipendentemente dall'importo.
- L'articolo rimane nel contenitore: quantità, proprietario, contenuto e stato del server non cambiano. FindType/GetContent riesce ancora a trovarlo. Nascondere non è un filtro di ricerca, un riporto, un'eliminazione, una capacità di nascondere o un'invisibilità lato server.
- Il contenitore normale, la finestra di scambio e la griglia del bottino non disegnano l'oggetto nascosto e non accettano clic/trascinamenti su di esso. Il flag persiste quando la finestra viene ricostruita e riaperta mentre è in uso lo stesso oggetto caricato.
- L'oggetto equipaggiato scompare dalla bambola di carta, dalla piccola fessura e dall'immagine del personaggio. Resta equipaggiato: il layer, l'armatura e lo stato sul server non cambiano. La veste nascosta non si sovrappone più alla biancheria intima. L'immagine del personaggio nel gestore viene aggiornata utilizzando lo stesso flag; l'elenco delle attrezzature effettive rimane disponibile.
- Hide non nasconde il proprio carattere, il proprio territorio e la propria statica. L'inesistente serial dà un messaggio. Nascondere la borsa stessa non chiude la finestra del contenuto già aperta, né nasconde automaticamente ogni articolo incluso.
- Non esiste un comando Scopri separato nell'attuale API. Nascondere appartiene all'istanza dell'oggetto caricato: rimuoverlo dal mondo client e caricarlo nuovamente (ad esempio, quando ci si ricollega) reimposta il flag. La semplice chiusura/apertura di un baule non è un modo garantito per restituire un articolo.

<a name="uo-clienthide-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-clienthide-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
object? result = UO.ClientHide(0x40001234);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clienthide-1-nascondi-elemento-con-il-noto-id---script-diretto"></a>
#### 1. Nascondi elemento con il noto ID - script diretto

**Parametri e flusso di esecuzione:**

- ObjID è un elemento specifico, non il suo type. Scompare dal display, rimanendo nel suo contenitore.

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienthide-2-nascondi-stack-trovato---funzione-script"></a>
#### 2. Nascondi stack trovato - Funzione script

**Parametri e flusso di esecuzione:**

- FindType cerca graphic 0x0EED di qualsiasi colore in backpack. Il serial restituito viene trasmesso a ClientHide; l'intero stack è completamente nascosto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienthide-3-utilizza-oggetto-con-nome---classe-script"></a>
#### 3. Utilizza Oggetto con nome - Classe script

**Parametri e flusso di esecuzione:**

- GetSerial risolve il nome della decorazione precedentemente salvata. L'oggetto deve prima essere caricato, ad esempio aprendo il suo contenitore.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clientmarkchar"></a>
## UO.ClientMarkChar

[Українська](UO-Topic-client-ui#uo-clientmarkchar) · [Русский](RU-UO-Topic-client-ui#uo-clientmarkchar) · [English](EN-UO-Topic-client-ui#uo-clientmarkchar) · [Deutsch](DE-UO-Topic-client-ui#uo-clientmarkchar) · [Français](FR-UO-Topic-client-ui#uo-clientmarkchar) · [Italiano](IT-UO-Topic-client-ui#uo-clientmarkchar) · [Español](ES-UO-Topic-client-ui#uo-clientmarkchar) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientmarkchar) · [日本語](JA-UO-Topic-client-ui#uo-clientmarkchar) · [한국어](KO-UO-Topic-client-ui#uo-clientmarkchar)

<a name="uo-clientmarkchar-firme-c"></a>
### Firme C#

```csharp
void UO.ClientMarkChar(object? arg0, object? arg1);
```

Aggiorna le etichette del client LastTarget e/o LastAttack.

<a name="uo-clientmarkchar-parametri"></a>
### Parametri

- `actionIndex` - int: 1 - LastTarget; 2 - LastAttack; 3 - entrambi. Altri valori stampano un errore.
- `id` — Numero seriale dell'oggetto o nome supportato di self/backpack/lasttarget/oggetto salvato; le stringhe numeriche e le stringhe 0x vengono risolte dal runtime.

<a name="uo-clientmarkchar-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-clientmarkchar-comportamento"></a>
### Comportamento

- ClientMarkChar modifica gli obiettivi salvati senza inviare un attacco o rispondere al server di destinazione. I comandi successivi possono utilizzare la nuova etichetta.

<a name="uo-clientmarkchar-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-clientmarkchar-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.ClientMarkChar");
UO.ClientMarkChar(1, "self");
```

<a name="uo-clientmarkchar-1-aggiornamento-lasttarget---script-diretto"></a>
#### 1. Aggiornamento LastTarget - script diretto

**Parametri e flusso di esecuzione:**

- Il bersaglio salvato diventa il tuo personaggio.

```csharp
UO.ClientMarkChar(1,"self");
```

<a name="uo-clientmarkchar-2-aggiorna-entrambe-le-etichette-funzione-script"></a>
#### 2. Aggiorna entrambe le etichette: funzione script

**Parametri e flusso di esecuzione:**

- Quest'ultimo target viene utilizzato per entrambi i tag client.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientmarkchar-3-azione-errata---classe-script"></a>
#### 3. Azione errata - Classe script

**Parametri e flusso di esecuzione:**

- Zero non fa parte del set di azioni e genera un messaggio di errore.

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
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```

---

<a name="uo-clientprint"></a>
## UO.ClientPrint

[Українська](UO-Topic-client-ui#uo-clientprint) · [Русский](RU-UO-Topic-client-ui#uo-clientprint) · [English](EN-UO-Topic-client-ui#uo-clientprint) · [Deutsch](DE-UO-Topic-client-ui#uo-clientprint) · [Français](FR-UO-Topic-client-ui#uo-clientprint) · [Italiano](IT-UO-Topic-client-ui#uo-clientprint) · [Español](ES-UO-Topic-client-ui#uo-clientprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientprint) · [日本語](JA-UO-Topic-client-ui#uo-clientprint) · [한국어](KO-UO-Topic-client-ui#uo-clientprint)

<a name="uo-clientprint-firme-c"></a>
### Firme C#

```csharp
void UO.ClientPrint(object? arg0);
```

Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.

<a name="uo-clientprint-parametri"></a>
### Parametri

<a name="uo-clientprint-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="uo-clientprint-comportamento"></a>
### Comportamento

- Il messaggio va nell'area in basso a sinistra della finestra di gioco e nel registro locale. Una copia è disponibile nell'output IDE. Nel registro generale del manager, attiva il filtro dei messaggi script: la voce è disponibile senza la finestra di gioco. Il filtro dei messaggi del sistema server non seleziona tali record. Il pacchetto vocale di rete non viene inviato. Per la scritta sopra la testa c'è UO.CharPrint.
- `UO.Print` aggiunge una nuova voce al registro dei messaggi del gioco: prima leggi o salva la stringa/risultato di ricerca desiderato, quindi registra il messaggio diagnostico. In un ciclo veloce, registra i messaggi quando si verificano le modifiche anziché a ogni iterazione.
- Viene utilizzato il colore dei messaggi di sistema di questo script runtime: inizialmente 0x0440, modificato UO.ConColor. Questa è una voce locale; il nome del comando non significa invio al server.
- [UO.Print](IT-UO-Topic-client-ui#uo-print) · [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint) · [UO.Say](IT-UO-Topic-speech-chat#uo-say) · [UO.ConColor](IT-UO-Topic-client-ui#uo-concolor)

<a name="uo-clientprint-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-clientprint-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata senza valore restituito (`void`). Il testo del messaggio è indicato direttamente nella chiamata.

```csharp
UO.ClientPrint("Hello from C#");
```

<a name="uo-clientprint-1-breve-relazione---sceneggiatura-diretta"></a>
#### 1. Breve relazione - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- elaborato=12 — numero demo di elementi già elaborati. Convert.ToString lo trasforma in una stringa. Questo esempio riporta solo un numero; non trasferisce gli oggetti stessi.

```csharp
var processed = 12;
UO.ClientPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-clientprint-2-avviso-di-sovraccarico---funzione-script"></a>
#### 2. Avviso di sovraccarico - Funzione script

**Parametri e flusso di esecuzione:**

- Vengono letti il ​​peso e il massimo del personaggio. Un massimo pari a zero/sconosciuto non è considerato un sovraccarico. Se peso >= massimo, viene stampata una riga e Principale termina; gli oggetti non vengono buttati via.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ClientPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprint-3-segnala-solo-modifiche-del-peso-classe-di-script"></a>
#### 3. Segnala solo modifiche del peso: classe di script

**Parametri e flusso di esecuzione:**

- Main ricorda il peso, attende 1000 millisecondi e chiama il ReportWeight completamente dichiarato. L'assistente stampa solo se il peso è cambiato e restituisce il nuovo peso per il controllo successivo. Di per sé non crea un ciclo infinito.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ClientPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clientprintex"></a>
## UO.ClientPrintEx

[Українська](UO-Topic-client-ui#uo-clientprintex) · [Русский](RU-UO-Topic-client-ui#uo-clientprintex) · [English](EN-UO-Topic-client-ui#uo-clientprintex) · [Deutsch](DE-UO-Topic-client-ui#uo-clientprintex) · [Français](FR-UO-Topic-client-ui#uo-clientprintex) · [Italiano](IT-UO-Topic-client-ui#uo-clientprintex) · [Español](ES-UO-Topic-client-ui#uo-clientprintex) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientprintex) · [日本語](JA-UO-Topic-client-ui#uo-clientprintex) · [한국어](KO-UO-Topic-client-ui#uo-clientprintex)

<a name="uo-clientprintex-firme-c"></a>
### Firme C#

```csharp
void UO.ClientPrintEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

Crea un'iscrizione visibile solo a te sopra l'oggetto caricato: ad esempio, un segno del bersaglio selezionato o un avvertimento sopra il tuo personaggio. Questo non è il discorso del personaggio o il messaggio nella parte inferiore della finestra di gioco.

<a name="uo-clientprintex-parametri"></a>
### Parametri

- `SenderID` è il seriale dell'oggetto, non graphic/type o una coordinata. UO.CharPrint nella forma a tre argomenti comprende anche self, lasttarget e i nomi degli oggetti memorizzati. Per SenderID in UO.ClientPrintEx utilizzare un numero, ad esempio UO.Hex2Int(UO.GetSerial("self")); gli alias di stringa non vengono risolti come oggetti lì.
- `Color` è UO hue, non RGB. Vengono presi i bit 16 meno significativi del numero; 0x0044 è un esempio. -1 diventa 0xFFFF invece di significare "qualsiasi colore". Il colore ConColor non è utilizzato qui.
- `Font`: numero del carattere UO, non la dimensione in punti o il nome del carattere di Windows. Il numero è limitato all'intervallo 0..255; La disponibilità di un carattere specifico dipende dai file di gioco. Nell'esempio, 3 è il numero del carattere normale.

<a name="uo-clientprintex-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="uo-clientprintex-comportamento"></a>
### Comportamento

- L'oggetto deve esistere nel mondo caricato e non essere eliminato; il testo vuoto o il target mancante non vengono disegnati. Il comando non scarica l'oggetto dal server. Il server e gli altri giocatori non ricevono questo messaggio. Senza la finestra di gioco, l'iscrizione non è visibile al mondo; non sostituisce il syslog del manager.
- UO.CharPrint(color, msg) seleziona il suo personaggio. UO.CharPrint(id, color, msg) seleziona l'oggetto specificato. Entrambe le forme utilizzano il carattere 3. UO.ClientPrintEx richiede tutti e quattro gli argomenti nell'ordine SenderID, Colore, Carattere, Testo.
- Il numero del carattere è UO, non la dimensione in punti o il nome del carattere di Windows. Il numero è limitato all'intervallo 0..255; La disponibilità di un carattere specifico dipende dai file di gioco. Nell'esempio, 3 è il numero del carattere normale.
- GetSerial restituisce una stringa esadecimale. Hex2Int lo trasforma in un int prima di confrontarlo con il numero 0; la stringa "0x00000000" non può essere selezionata come numero 0.
- [UO.Print](IT-UO-Topic-client-ui#uo-print) · [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint) · [UO.ClientPrintEx](IT-UO-Topic-client-ui#uo-clientprintex) · [UO.AddToSystemJournalEx](IT-UO-Topic-journal#uo-addtosystemjournalex)

<a name="uo-clientprintex-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-clientprintex-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.ClientPrintEx");
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="uo-clientprintex-1-uoclientprintex---1---sceneggiatura-diretta"></a>
#### 1. UO.ClientPrintEx - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- La prima forma CharPrint posiziona Ready sopra il suo carattere. ClientPrintEx lo riceve serial tramite UO.Hex2Int(UO.GetSerial("self")) e passa esplicitamente il carattere a 3. L'iscrizione non include alcuna modalità di gioco.
- GetSerial restituisce una stringa esadecimale. Hex2Int lo trasforma in un int prima di confrontarlo con il numero 0; la stringa "0x00000000" non può essere selezionata come numero 0.

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="uo-clientprintex-2-uoclientprintex--2--funzione-di-script"></a>
#### 2. UO.ClientPrintEx — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- target — serial dell'ultimo target. Zero significa che non c'è nessuno da taggare in questo esempio. Target selezionato - solo firma locale: il target non viene attaccato e il target del server attivo non viene riempito.
- GetSerial restituisce una stringa esadecimale. Hex2Int lo trasforma in un int prima di confrontarlo con il numero 0; la stringa "0x00000000" non può essere selezionata come numero 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprintex-3-uoclientprintex---3---classe-dello-scenario"></a>
#### 3. UO.ClientPrintEx - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- ShowWeightWarning è dichiarato integralmente di seguito. Confronta il peso con un limite positivo noto e riscrive il suo personaggio solo quando è sovraccarico; non butta via niente. Convert.ToString trasforma il peso in testo.
- GetSerial restituisce una stringa esadecimale. Hex2Int lo trasforma in un int prima di confrontarlo con il numero 0; la stringa "0x00000000" non può essere selezionata come numero 0.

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
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-closeclientuiwindow"></a>
## UO.CloseClientUIWindow

[Українська](UO-Topic-client-ui#uo-closeclientuiwindow) · [Русский](RU-UO-Topic-client-ui#uo-closeclientuiwindow) · [English](EN-UO-Topic-client-ui#uo-closeclientuiwindow) · [Deutsch](DE-UO-Topic-client-ui#uo-closeclientuiwindow) · [Français](FR-UO-Topic-client-ui#uo-closeclientuiwindow) · [Italiano](IT-UO-Topic-client-ui#uo-closeclientuiwindow) · [Español](ES-UO-Topic-client-ui#uo-closeclientuiwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closeclientuiwindow) · [日本語](JA-UO-Topic-client-ui#uo-closeclientuiwindow) · [한국어](KO-UO-Topic-client-ui#uo-closeclientuiwindow)

<a name="uo-closeclientuiwindow-firme-c"></a>
### Firme C#

```csharp
void UO.CloseClientUIWindow(object? arg0, object? arg1);
```

Chiude la finestra del client locale del tipo specificato per un oggetto specifico. Ad esempio, puoi rimuovere la bambola di carta del personaggio, il suo stato o la finestra dello zaino. Il comando non chiude il client di gioco e non risponde ai pulsanti gump del server.

<a name="uo-closeclientuiwindow-parametri"></a>
### Parametri

- `UIWindowType` — Codice finestra numerico obbligatorio: 0 — paperdoll (attrezzatura), 1 — stato del personaggio, 2 — profilo, 3 — contenitore. Questo è un elenco separato di quattro codici, non graphic/type body e non ID server gump. Altri numeri non trovano la finestra.
- `ID` — Seriale dell'oggetto a cui appartiene la finestra: carattere self/serial per i tipi 0..2, contenitore backpack/serial per il tipo 3. Accetta un numero, una stringa esadecimale o un alias di oggetto risolvibile. Questo non è il numero della finestra nell'elenco InfoGumps. Un alias di oggetto sconosciuto viene convertito in 0.

<a name="uo-closeclientuiwindow-valore-restituito"></a>
### Valore restituito

void - nessun valore. La chiamata viene scritta su una riga separata, senza var risultato = e senza if UO.CloseClientUIWindow(...). Se non c'è una finestra aperta adatta, non succede nulla; il comando non restituisce true/false.

<a name="uo-closeclientuiwindow-comportamento"></a>
### Comportamento

- Entrambi i parametri sono obbligatori. Vengono confrontate sia la classe della finestra che LocalSerial. Chiamare con (3, self) non significa zaino: lo zaino richiede backpack.
- Il bypass influisce sulle finestre aperte e non ancora distrutte di questo tipo/serial; tutte le finestre corrispondenti vengono chiuse nel thread del gioco. Le restanti finestre rimangono aperte.
- L'interfaccia si chiude, gli oggetti non vengono rimossi dal contenitore e il personaggio non scompare dal mondo. È lecito ripetere: se la finestra è già chiusa, non c'è corrispondenza.
- Per le finestre di dialogo lato server, studia [UO.CloseSimpleGump](IT-UO-Topic-client-ui#uo-closesimplegump) e [UO.NumGumpButton](IT-UO-Topic-gumps#uo-numgumpbutton); i codici 0..3 di questo comando non si applicano lì.

<a name="uo-closeclientuiwindow-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-closeclientuiwindow-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.CloseClientUIWindow");
UO.CloseClientUIWindow(0, "self");
```

<a name="uo-closeclientuiwindow-1-rimuovi-la-tua-bambola-di-carta---sceneggiatura-diretta"></a>
#### 1. Rimuovi la tua bambola di carta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Si chiude solo la finestra dell'equipaggiamento del tuo personaggio; il suo stato, profilo e zaino rimangono finestre separate.

```csharp
UO.CloseClientUIWindow(0, "self");
```

<a name="uo-closeclientuiwindow-2-chiudi-la-finestra-dello-zaino-dopo-aver-lavorato-con-le-cose---funzione-script"></a>
#### 2. Chiudi la finestra dello zaino dopo aver lavorato con le cose - funzione script

**Parametri e flusso di esecuzione:**

- Se lo zaino non è stato aperto l'azione non cambierà nulla. Questo comando non sposta gli elementi e non restituisce un risultato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeclientuiwindow-3-rimuovi-lo-stato-e-il-profilo-del-personaggio-selezionato---classe-dello-scenario"></a>
#### 3. Rimuovi lo stato e il profilo del personaggio selezionato - classe dello scenario

**Parametri e flusso di esecuzione:**

- 1 - stato, 2 - profilo. l'id è serial del mobile selezionato. ASC(testo,0) qui analizza la stringa serial in un numero con un 0 di riserva. La procedura utente non promette nulla circa la presenza di una finestra; entrambe le chiamate hanno Unit.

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
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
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

---

<a name="uo-closehandle"></a>
## UO.CloseHandle

[Українська](UO-Topic-client-ui#uo-closehandle) · [Русский](RU-UO-Topic-client-ui#uo-closehandle) · [English](EN-UO-Topic-client-ui#uo-closehandle) · [Deutsch](DE-UO-Topic-client-ui#uo-closehandle) · [Français](FR-UO-Topic-client-ui#uo-closehandle) · [Italiano](IT-UO-Topic-client-ui#uo-closehandle) · [Español](ES-UO-Topic-client-ui#uo-closehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closehandle) · [日本語](JA-UO-Topic-client-ui#uo-closehandle) · [한국어](KO-UO-Topic-client-ui#uo-closehandle)

<a name="uo-closehandle-firme-c"></a>
### Firme C#

```csharp
void UO.CloseHandle();
```

Richiede all'applicazione client corrente di uscire tramite Client.Game.Exit.

<a name="uo-closehandle-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-closehandle-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-closehandle-comportamento"></a>
### Comportamento

- CloseUO viene inviato allo stesso bridge.CloseHandle. L'uscita viene eseguita nel thread del gioco; se manca Client.Game, non viene eseguita alcuna azione. Il comando non è l'arresto di un gump separato.

<a name="uo-closehandle-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-closehandle-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.CloseHandle");
UO.CloseHandle();
```

<a name="uo-closehandle-1-termina-client---script-diretto"></a>
#### 1. Termina client - Script diretto

**Parametri e flusso di esecuzione:**

- La chiamata richiede la chiusura dell'applicazione client.

```csharp
UO.CloseHandle();
```

<a name="uo-closehandle-2-condizione-di-terminazione-esplicita---funzione-dello-script"></a>
#### 2. Condizione di terminazione esplicita - funzione dello script

**Parametri e flusso di esecuzione:**

- L'esempio mostra una condizione controllata; il valore 0 mantiene il client aperto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closehandle-3-procedura-di-completamento---classe-di-script"></a>
#### 3. Procedura di completamento - Classe di script

**Parametri e flusso di esecuzione:**

- Un helper completamente dichiarato consente l'abilitazione esplicita dell'uscita.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseHandle();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-closesimplegump"></a>
## UO.CloseSimpleGump

[Українська](UO-Topic-client-ui#uo-closesimplegump) · [Русский](RU-UO-Topic-client-ui#uo-closesimplegump) · [English](EN-UO-Topic-client-ui#uo-closesimplegump) · [Deutsch](DE-UO-Topic-client-ui#uo-closesimplegump) · [Français](FR-UO-Topic-client-ui#uo-closesimplegump) · [Italiano](IT-UO-Topic-client-ui#uo-closesimplegump) · [Español](ES-UO-Topic-client-ui#uo-closesimplegump) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closesimplegump) · [日本語](JA-UO-Topic-client-ui#uo-closesimplegump) · [한국어](KO-UO-Topic-client-ui#uo-closesimplegump)

<a name="uo-closesimplegump-firme-c"></a>
### Firme C#

```csharp
void UO.CloseSimpleGump(object? arg0);
```

Chiude localmente un server gump che può essere chiuso da un indice rigoroso.

<a name="uo-closesimplegump-parametri"></a>
### Parametri

- `GumpIndex` — Obbligatorio int — indice del server attivo gump, da 0 a GetGumpsCount()-1. Questo non è GumpID/serial. Il numero negativo e l'indice fuori dall'elenco non sono validi. L'apertura, la chiusura e il riordino delle finestre possono modificare l'indice; controlla GetGumpID/GetGumpSerial prima di agire.

<a name="uo-closesimplegump-valore-restituito"></a>
### Valore restituito

void: non restituisce nulla. Il risultato non può essere interpretato come conferma del server o bool.

<a name="uo-closesimplegump-comportamento"></a>
### Comportamento

- Funziona con gump server attivi. Zaino, mappa, impostazioni e altre finestre locali non sono incluse in questo elenco. Una chiamata legge i dati nel thread del gioco; chiamate diverse possono visualizzare stati diversi dell'elenco.
- Indice non valido e NoClose non cambiano nulla. Il comando non invia la risposta del pulsante al server. Per questa risposta, usa SendGumpSelect.
- La chiusura modifica l'elenco e gli indici. Per chiudere in massa, attraversa l'elenco dall'ultimo indice al primo.

<a name="uo-closesimplegump-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-closesimplegump-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.CloseSimpleGump");
UO.CloseSimpleGump(0);
```

<a name="uo-closesimplegump-1-chiudi-la-prima-finestra---script-diretto"></a>
#### 1. Chiudi la prima finestra - script diretto

**Parametri e flusso di esecuzione:**

- 0 è un indice, non ID. Se la finestra impedisce la chiusura, rimane aperta.

```csharp
UO.CloseSimpleGump(0);
```

<a name="uo-closesimplegump-2-chiudi-tutte-le-finestre-abilitate---funzione-script"></a>
#### 2. Chiudi tutte le finestre abilitate - funzione script

**Parametri e flusso di esecuzione:**

- L'attraversamento inverso riduce l'impatto degli spostamenti dell'indice post-chiusura. Quando si aprono nuove finestre in parallelo, controllare nuovamente l'elenco.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var i = UO.GetGumpsCount() - 1;
    while (Truth(i >= 0))
    {
        UO.CloseSimpleGump(i);
        i = i - 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closesimplegump-3-salva-le-informazioni-prima-di-chiudere---lezione-di-script"></a>
#### 3. Salva le informazioni prima di chiudere - lezione di script

**Parametri e flusso di esecuzione:**

- info[1] - GumpID salvato. L'azione non restituisce nulla, quindi il risultato non viene assegnato alla variabile.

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
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            UO.CloseSimpleGump(0);
            UO.Print(Hex(info[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-colorprint"></a>
## UO.ColorPrint

[Українська](UO-Topic-client-ui#uo-colorprint) · [Русский](RU-UO-Topic-client-ui#uo-colorprint) · [English](EN-UO-Topic-client-ui#uo-colorprint) · [Deutsch](DE-UO-Topic-client-ui#uo-colorprint) · [Français](FR-UO-Topic-client-ui#uo-colorprint) · [Italiano](IT-UO-Topic-client-ui#uo-colorprint) · [Español](ES-UO-Topic-client-ui#uo-colorprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-colorprint) · [日本語](JA-UO-Topic-client-ui#uo-colorprint) · [한국어](KO-UO-Topic-client-ui#uo-colorprint)

<a name="uo-colorprint-firme-c"></a>
### Firme C#

```csharp
void UO.ColorPrint(object? arg0, object? arg1);
```

Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.

<a name="uo-colorprint-parametri"></a>
### Parametri

- `color` - UO hue, non RGB. Numero o stringa esadecimale; il bridge utilizza i bit bassi 16. Da non confondere con graphic/type. 0x0044 nell'esempio è il hue selezionato. Senza colore, viene utilizzato hue 0x03B2. UO.Print(text, color) accetta prima il testo; UO.ColorPrint(color, text) – colora prima.

<a name="uo-colorprint-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="uo-colorprint-comportamento"></a>
### Comportamento

- Il messaggio va nell'area in basso a sinistra della finestra di gioco e nel registro locale. Una copia è disponibile nell'output IDE. Nel registro generale del manager, attiva il filtro dei messaggi script: la voce è disponibile senza la finestra di gioco. Il filtro dei messaggi del sistema server non seleziona tali record. Il pacchetto vocale di rete non viene inviato. Per la scritta sopra la testa c'è UO.CharPrint.
- `UO.Print` aggiunge una nuova voce al registro dei messaggi del gioco: prima leggi o salva la stringa/risultato di ricerca desiderato, quindi registra il messaggio diagnostico. In un ciclo veloce, registra i messaggi quando si verificano le modifiche anziché a ogni iterazione.
- Senza colore, viene utilizzato hue 0x03B2. UO.Print(text, color) accetta prima il testo; UO.ColorPrint(color, text) – colora prima.
- [UO.Print](IT-UO-Topic-client-ui#uo-print) · [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint) · [UO.Say](IT-UO-Topic-speech-chat#uo-say) · [UO.ConColor](IT-UO-Topic-client-ui#uo-concolor)

<a name="uo-colorprint-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-colorprint-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata senza valore restituito (`void`). Il testo del messaggio è indicato direttamente nella chiamata.

```csharp
UO.ColorPrint(0x0044, "Hello from C#");
```

<a name="uo-colorprint-1-breve-relazione---sceneggiatura-diretta"></a>
#### 1. Breve relazione - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- elaborato=12 — numero demo di elementi già elaborati. Convert.ToString lo trasforma in una stringa. Questo esempio riporta solo un numero; non trasferisce gli oggetti stessi.

```csharp
var processed = 12;
UO.ColorPrint(0x0044, "Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-colorprint-2-avviso-di-sovraccarico---funzione-script"></a>
#### 2. Avviso di sovraccarico - Funzione script

**Parametri e flusso di esecuzione:**

- Vengono letti il ​​peso e il massimo del personaggio. Un massimo pari a zero/sconosciuto non è considerato un sovraccarico. Se peso >= massimo, viene stampata una riga e Principale termina; gli oggetti non vengono buttati via.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ColorPrint(0x0044, "Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-colorprint-3-segnala-solo-modifiche-del-peso-classe-di-script"></a>
#### 3. Segnala solo modifiche del peso: classe di script

**Parametri e flusso di esecuzione:**

- Main ricorda il peso, attende 1000 millisecondi e chiama il ReportWeight completamente dichiarato. L'assistente stampa solo se il peso è cambiato e restituisce il nuovo peso per il controllo successivo. Di per sé non crea un ciclo infinito.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ColorPrint(0x0044, "Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-concolor"></a>
## UO.ConColor

[Українська](UO-Topic-client-ui#uo-concolor) · [Русский](RU-UO-Topic-client-ui#uo-concolor) · [English](EN-UO-Topic-client-ui#uo-concolor) · [Deutsch](DE-UO-Topic-client-ui#uo-concolor) · [Français](FR-UO-Topic-client-ui#uo-concolor) · [Italiano](IT-UO-Topic-client-ui#uo-concolor) · [Español](ES-UO-Topic-client-ui#uo-concolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-concolor) · [日本語](JA-UO-Topic-client-ui#uo-concolor) · [한국어](KO-UO-Topic-client-ui#uo-concolor)

<a name="uo-concolor-firme-c"></a>
### Firme C#

```csharp
void UO.ConColor(object? arg0);
```

Imposta UO hue per i successivi messaggi di sistema di questo runtime di script.

<a name="uo-concolor-parametri"></a>
### Parametri

- `color` - UO hue, non RGB. Numero o stringa esadecimale; il bridge utilizza i bit bassi 16. Da non confondere con graphic/type. 0x0044 nell'esempio è il hue selezionato.

<a name="uo-concolor-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="uo-concolor-comportamento"></a>
### Comportamento

- Influisce sui successivi UO.ClientPrint, UO.AddToJournal e UO.AddToSystemJournal. Non ricolora le righe precedenti, non cambia il profilo SpeechHue e non cambia il colore di UO.Print senza un argomento colore. Il vecchio getter di colore non è qui: memorizza il normale hue selezionato nella sua variabile.
- [UO.Print](IT-UO-Topic-client-ui#uo-print) · [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint) · [UO.Say](IT-UO-Topic-speech-chat#uo-say) · [UO.ConColor](IT-UO-Topic-client-ui#uo-concolor)

<a name="uo-concolor-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-concolor-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.ConColor");
UO.ConColor(0x0044);
```

<a name="uo-concolor-1-uoconcolor---1---sceneggiatura-diretta"></a>
#### 1. UO.ConColor - 1 - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- 0x0044 diventa il colore della successiva linea di sistema. ConColor stesso non stampa nulla.

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

<a name="uo-concolor-2-uoconcolor--2--funzione-di-script"></a>
#### 2. UO.ConColor — 2 — funzione di script

**Parametri e flusso di esecuzione:**

- Il normale Print mantiene il suo colore 0x03B2 e AddToJournal utilizza il 0x0044 specificato. Entrambi i messaggi sono locali.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

<a name="uo-concolor-3-uoconcolor---3---classe-dello-scenario"></a>
#### 3. UO.ConColor - 3 - classe dello scenario

**Parametri e flusso di esecuzione:**

- usualHue=0x0440 è chiaramente il colore normale selezionato, non il vecchio valore letto. La prova utilizza il temporaneo 0x0035; `finally` restituisce usualHue, quindi la riga successiva viene stampata nuovamente a colori normali.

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
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```

---

<a name="uo-consoleprint"></a>
## UO.ConsolePrint

[Українська](UO-Topic-client-ui#uo-consoleprint) · [Русский](RU-UO-Topic-client-ui#uo-consoleprint) · [English](EN-UO-Topic-client-ui#uo-consoleprint) · [Deutsch](DE-UO-Topic-client-ui#uo-consoleprint) · [Français](FR-UO-Topic-client-ui#uo-consoleprint) · [Italiano](IT-UO-Topic-client-ui#uo-consoleprint) · [Español](ES-UO-Topic-client-ui#uo-consoleprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-consoleprint) · [日本語](JA-UO-Topic-client-ui#uo-consoleprint) · [한국어](KO-UO-Topic-client-ui#uo-consoleprint)

<a name="uo-consoleprint-firme-c"></a>
### Firme C#

```csharp
void UO.ConsolePrint(object? arg0);
```

Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.

<a name="uo-consoleprint-parametri"></a>
### Parametri

<a name="uo-consoleprint-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="uo-consoleprint-comportamento"></a>
### Comportamento

- Il messaggio va nell'area in basso a sinistra della finestra di gioco e nel registro locale. Una copia è disponibile nell'output IDE. Nel registro generale del manager, attiva il filtro dei messaggi script: la voce è disponibile senza la finestra di gioco. Il filtro dei messaggi del sistema server non seleziona tali record. Il pacchetto vocale di rete non viene inviato. Per la scritta sopra la testa c'è UO.CharPrint.
- `UO.Print` aggiunge una nuova voce al registro dei messaggi del gioco: prima leggi o salva la stringa/risultato di ricerca desiderato, quindi registra il messaggio diagnostico. In un ciclo veloce, registra i messaggi quando si verificano le modifiche anziché a ogni iterazione.
- Senza colore, viene utilizzato hue 0x03B2. UO.Print(text, color) accetta prima il testo; UO.ColorPrint(color, text) – colora prima.
- Nonostante la Console nel nome, si tratta dello stesso output del gioco locale, non di un terminale Windows separato.
- [UO.Print](IT-UO-Topic-client-ui#uo-print) · [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint) · [UO.Say](IT-UO-Topic-speech-chat#uo-say) · [UO.ConColor](IT-UO-Topic-client-ui#uo-concolor)

<a name="uo-consoleprint-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-consoleprint-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata senza valore restituito (`void`). Il testo del messaggio è indicato direttamente nella chiamata.

```csharp
UO.ConsolePrint("Hello from C#");
```

<a name="uo-consoleprint-1-breve-relazione---sceneggiatura-diretta"></a>
#### 1. Breve relazione - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- elaborato=12 — numero demo di elementi già elaborati. Convert.ToString lo trasforma in una stringa. Questo esempio riporta solo un numero; non trasferisce gli oggetti stessi.

```csharp
var processed = 12;
UO.ConsolePrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-consoleprint-2-avviso-di-sovraccarico---funzione-script"></a>
#### 2. Avviso di sovraccarico - Funzione script

**Parametri e flusso di esecuzione:**

- Vengono letti il ​​peso e il massimo del personaggio. Un massimo pari a zero/sconosciuto non è considerato un sovraccarico. Se peso >= massimo, viene stampata una riga e Principale termina; gli oggetti non vengono buttati via.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ConsolePrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-consoleprint-3-segnala-solo-modifiche-del-peso-classe-di-script"></a>
#### 3. Segnala solo modifiche del peso: classe di script

**Parametri e flusso di esecuzione:**

- Main ricorda il peso, attende 1000 millisecondi e chiama il ReportWeight completamente dichiarato. L'assistente stampa solo se il peso è cambiato e restituisce il nuovo peso per il controllo successivo. Di per sé non crea un ciclo infinito.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ConsolePrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-fillinfowindow"></a>
## UO.FillInfoWindow

[Українська](UO-Topic-client-ui#uo-fillinfowindow) · [Русский](RU-UO-Topic-client-ui#uo-fillinfowindow) · [English](EN-UO-Topic-client-ui#uo-fillinfowindow) · [Deutsch](DE-UO-Topic-client-ui#uo-fillinfowindow) · [Français](FR-UO-Topic-client-ui#uo-fillinfowindow) · [Italiano](IT-UO-Topic-client-ui#uo-fillinfowindow) · [Español](ES-UO-Topic-client-ui#uo-fillinfowindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fillinfowindow) · [日本語](JA-UO-Topic-client-ui#uo-fillinfowindow) · [한국어](KO-UO-Topic-client-ui#uo-fillinfowindow)

<a name="uo-fillinfowindow-firme-c"></a>
### Firme C#

```csharp
void UO.FillInfoWindow(object? arg0);
```

Aggiunge una riga a una finestra di testo e la visualizza.

<a name="uo-fillinfowindow-parametri"></a>
### Parametri

- `S` — Testo della riga; il valore viene convertito in string.

<a name="uo-fillinfowindow-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-fillinfowindow-comportamento"></a>
### Comportamento

- Le righe precedentemente accumulate vengono conservate fino al limite MaxTextWindowLines.
- TextPrint aggiunge una linea e mostra YokoTextWindowGump stesso; TextOpen protegge lo stato aperto. Quando il buffer trabocca, le righe più vecchie vengono cancellate. Questa è una finestra di testo separata, non un server gump e non UO.GetInfo.

<a name="uo-fillinfowindow-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-fillinfowindow-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.FillInfoWindow");
UO.FillInfoWindow("Status ready");
```

<a name="uo-fillinfowindow-1-mostra-riga---script-diretto"></a>
#### 1. Mostra riga - script diretto

**Parametri e flusso di esecuzione:**

- Il testo viene inviato alla finestra di testo del client.

```csharp
UO.FillInfoWindow("Status ready");
```

<a name="uo-fillinfowindow-2-testo-da-variabile---funzione-script"></a>
#### 2. Testo da variabile - funzione script

**Parametri e flusso di esecuzione:**

- La stringa è formata dalla corrente locale HP.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

<a name="uo-fillinfowindow-3-due-righe-consecutive-classe-di-script"></a>
#### 3. Due righe consecutive: classe di script

**Parametri e flusso di esecuzione:**

- Il secondo comando aggiunge secondo dopo primo.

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
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```

---

<a name="uo-fillnewwindow"></a>
## UO.FillNewWindow

[Українська](UO-Topic-client-ui#uo-fillnewwindow) · [Русский](RU-UO-Topic-client-ui#uo-fillnewwindow) · [English](EN-UO-Topic-client-ui#uo-fillnewwindow) · [Deutsch](DE-UO-Topic-client-ui#uo-fillnewwindow) · [Français](FR-UO-Topic-client-ui#uo-fillnewwindow) · [Italiano](IT-UO-Topic-client-ui#uo-fillnewwindow) · [Español](ES-UO-Topic-client-ui#uo-fillnewwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fillnewwindow) · [日本語](JA-UO-Topic-client-ui#uo-fillnewwindow) · [한국어](KO-UO-Topic-client-ui#uo-fillnewwindow)

<a name="uo-fillnewwindow-firme-c"></a>
### Firme C#

```csharp
void UO.FillNewWindow(object? arg0);
```

Cancella la finestra di testo, aggiunge una riga e la mostra.

<a name="uo-fillnewwindow-parametri"></a>
### Parametri

- `S` — Testo della riga; il valore viene convertito in string.

<a name="uo-fillnewwindow-valore-restituito"></a>
### Valore restituito

void: nessun valore restituito.

<a name="uo-fillnewwindow-comportamento"></a>
### Comportamento

- Prima che TextPrint venga eseguito TextClear; le righe precedentemente accumulate vengono eliminate.
- TextPrint aggiunge una linea e mostra YokoTextWindowGump stesso; TextOpen protegge lo stato aperto. Quando il buffer trabocca, le righe più vecchie vengono cancellate. Questa è una finestra di testo separata, non un server gump e non UO.GetInfo.

<a name="uo-fillnewwindow-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-fillnewwindow-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.FillNewWindow");
UO.FillNewWindow("Status ready");
```

<a name="uo-fillnewwindow-1-mostra-riga---script-diretto"></a>
#### 1. Mostra riga - script diretto

**Parametri e flusso di esecuzione:**

- Il testo viene inviato alla finestra di testo del client.

```csharp
UO.FillNewWindow("Status ready");
```

<a name="uo-fillnewwindow-2-testo-da-variabile---funzione-script"></a>
#### 2. Testo da variabile - funzione script

**Parametri e flusso di esecuzione:**

- La stringa è formata dalla corrente locale HP.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillNewWindow(status);
    return null;
}
```

<a name="uo-fillnewwindow-3-due-righe-consecutive-classe-di-script"></a>
#### 3. Due righe consecutive: classe di script

**Parametri e flusso di esecuzione:**

- Il secondo comando sostituisce il contenuto: ciò che resta è il secondo.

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
        UO.FillNewWindow("first");
        UO.FillNewWindow("second");
        return null;
    }
}
```

---

<a name="uo-fontcolor"></a>
## UO.FontColor

[Українська](UO-Topic-client-ui#uo-fontcolor) · [Русский](RU-UO-Topic-client-ui#uo-fontcolor) · [English](EN-UO-Topic-client-ui#uo-fontcolor) · [Deutsch](DE-UO-Topic-client-ui#uo-fontcolor) · [Français](FR-UO-Topic-client-ui#uo-fontcolor) · [Italiano](IT-UO-Topic-client-ui#uo-fontcolor) · [Español](ES-UO-Topic-client-ui#uo-fontcolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fontcolor) · [日本語](JA-UO-Topic-client-ui#uo-fontcolor) · [한국어](KO-UO-Topic-client-ui#uo-fontcolor)

<a name="uo-fontcolor-firme-c"></a>
### Firme C#

```csharp
void UO.FontColor(object? arg0);
```

Imposta hue sul successivo UO.UOAMessage locale di questo script. Non cambia il colore del discorso del personaggio, il normale tema UO.Print, InfoFindList o IDE.

<a name="uo-fontcolor-parametri"></a>
### Parametri

- `color` — Indice numerico obbligatorio hue 0..65535, ad esempio 0x0044. Questo non è RGB. int è memorizzato all'interno e quando l'output viene ridotto a ushort; -1 NON significa reset e diventa 65535. Il valore iniziale del nuovo runtime è 0x03B2. Non esiste forma senza argomento.

<a name="uo-fontcolor-valore-restituito"></a>
### Valore restituito

void: nessun risultato, vecchio colore o segno di successo. Per ripristinare l'impostazione in un secondo momento, memorizza il hue selezionato in una variabile di script.

<a name="uo-fontcolor-comportamento"></a>
### Comportamento

- Cambia solo stato.FontColor, non stampa un messaggio né invia un pacchetto di rete.
- Valido fino al successivo FontColor nello stesso runtime. Un'altra scrittura indipendente ha il proprio stato. UO.Print(text,color) imposta direttamente il colore e non legge FontColor.

<a name="uo-fontcolor-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-fontcolor-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.FontColor");
UO.FontColor(0x0021);
```

<a name="uo-fontcolor-1-evidenzia-avviso-inventario---script-diretto"></a>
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

<a name="uo-fontcolor-2-procedura-generale-di-notifica-del-colore---funzione-script"></a>
#### 2. Procedura generale di notifica del colore - Funzione script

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

<a name="uo-fontcolor-3-ripristina-colore-base-noto---classe-script"></a>
#### 3. Ripristina colore base noto - Classe script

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

---

<a name="uo-helprequest"></a>
## UO.HelpRequest

[Українська](UO-Topic-client-ui#uo-helprequest) · [Русский](RU-UO-Topic-client-ui#uo-helprequest) · [English](EN-UO-Topic-client-ui#uo-helprequest) · [Deutsch](DE-UO-Topic-client-ui#uo-helprequest) · [Français](FR-UO-Topic-client-ui#uo-helprequest) · [Italiano](IT-UO-Topic-client-ui#uo-helprequest) · [Español](ES-UO-Topic-client-ui#uo-helprequest) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-helprequest) · [日本語](JA-UO-Topic-client-ui#uo-helprequest) · [한국어](KO-UO-Topic-client-ui#uo-helprequest)

<a name="uo-helprequest-firme-c"></a>
### Firme C#

```csharp
void UO.HelpRequest();
```

Richiede il menu di aiuto del server.

<a name="uo-helprequest-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-helprequest-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-helprequest-comportamento"></a>
### Comportamento

- ExecuteClientApiCompatibility chiama HelpRequest, che invia GameActions.RequestHelp tramite Invoke. Il contenuto del menu è determinato dal server.
- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

<a name="uo-helprequest-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-helprequest-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.HelpRequest");
UO.HelpRequest();
```

<a name="uo-helprequest-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Richiede il menu di aiuto del server.

```csharp
UO.HelpRequest();
```

<a name="uo-helprequest-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ExecuteClientApiCompatibility chiama HelpRequest, che invia GameActions.RequestHelp tramite Invoke. Il contenuto del menu è determinato dal server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.IsOnline()))
    {
        UO.HelpRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-helprequest-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Negli esempi, UO.Wait specifica solo una pausa nello script; la fine della pausa non dimostra che il server abbia completato la richiesta.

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
        if (Truth(UO.IsOnline()))
        {
            UO.HelpRequest();
            UO.Print("Help requested");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-hide"></a>
## UO.Hide

[Українська](UO-Topic-client-ui#uo-hide) · [Русский](RU-UO-Topic-client-ui#uo-hide) · [English](EN-UO-Topic-client-ui#uo-hide) · [Deutsch](DE-UO-Topic-client-ui#uo-hide) · [Français](FR-UO-Topic-client-ui#uo-hide) · [Italiano](IT-UO-Topic-client-ui#uo-hide) · [Español](ES-UO-Topic-client-ui#uo-hide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-hide) · [日本語](JA-UO-Topic-client-ui#uo-hide) · [한국어](KO-UO-Topic-client-ui#uo-hide)

<a name="uo-hide-firme-c"></a>
### Firme C#

```csharp
void UO.Hide();
void UO.Hide(object? arg0);
```

Rimuove un oggetto caricato o un altro personaggio dalla schermata ClassicUO. Aiuta a rimuovere gli oggetti che interferiscono; funziona con oggetti all'interno di contenitori e scambi, oggetti equipaggiati sulla bambola di carta e nei suoi piccoli slot per l'attrezzatura.

<a name="uo-hide-parametri"></a>
### Parametri

- `serial` — Numerico serial o la sua stringa esadecimale/decimale. Questo non è type. Per un oggetto con nome, ottenere prima la stringa numerica tramite GetSerial(nome). Senza una discussione, appare un obiettivo locale.

<a name="uo-hide-valore-restituito"></a>
### Valore restituito

void - nessun valore restituito. Il risultato non può essere assegnato come serial, graphic/type, quantità o true/false. Le informazioni vengono inviate all'interfaccia/log anziché restituite allo script.

<a name="uo-hide-comportamento"></a>
### Comportamento

- Hide() apre un mirino locale e restituisce immediatamente il controllo allo script. Fai clic su un oggetto sulla bambola di carta, su un oggetto in un contenitore aperto o su un oggetto nel mondo. Escape annulla la selezione.
- Hide(serial) agisce immediatamente su un oggetto caricato noto. Passa serial di uno stack/oggetto specifico anziché graphic/type. Lo stack selezionato viene completamente nascosto, indipendentemente dall'importo.
- L'articolo rimane nel contenitore: quantità, proprietario, contenuto e stato del server non cambiano. FindType/GetContent riesce ancora a trovarlo. Nascondere non è un filtro di ricerca, un riporto, un'eliminazione, una capacità di nascondere o un'invisibilità lato server.
- Il contenitore normale, la finestra di scambio e la griglia del bottino non disegnano l'oggetto nascosto e non accettano clic/trascinamenti su di esso. Il flag persiste quando la finestra viene ricostruita e riaperta mentre è in uso lo stesso oggetto caricato.
- L'oggetto equipaggiato scompare dalla bambola di carta, dalla piccola fessura e dall'immagine del personaggio. Resta equipaggiato: il layer, l'armatura e lo stato sul server non cambiano. La veste nascosta non si sovrappone più alla biancheria intima. L'immagine del personaggio nel gestore viene aggiornata utilizzando lo stesso flag; l'elenco delle attrezzature effettive rimane disponibile.
- Hide non nasconde il proprio carattere, il proprio territorio e la propria statica. L'inesistente serial dà un messaggio. Nascondere la borsa stessa non chiude la finestra del contenuto già aperta, né nasconde automaticamente ogni articolo incluso.
- Non esiste un comando Scopri separato nell'attuale API. Nascondere appartiene all'istanza dell'oggetto caricato: rimuoverlo dal mondo client e caricarlo nuovamente (ad esempio, quando ci si ricollega) reimposta il flag. La semplice chiusura/apertura di un baule non è un modo garantito per restituire un articolo.

<a name="uo-hide-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-hide-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Hide");
UO.Hide();
```

<a name="uo-hide-1-nascondi-un-oggetto-in-una-cassa-aperta---script-diretto"></a>
#### 1. Nascondi un oggetto in una cassa aperta - script diretto

**Parametri e flusso di esecuzione:**

- Non ci sono parametri. Dopo aver fatto clic, scompare solo l'elemento selezionato; Il contenuto del baule sul server non cambia.

```csharp
UO.Hide();
UO.Print("Select an item to hide locally");
```

<a name="uo-hide-2-nascondi-lo-stack-trovato-nello-zaino---funzione-script"></a>
#### 2. Nascondi lo stack trovato nello zaino - funzione script

**Parametri e flusso di esecuzione:**

- Hide riceve ID del risultato della ricerca, non 0x0EED. Se non viene prodotto alcun risultato, la chiamata non viene eseguita. L'unità da Hide non può essere paragonata a true/false.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item == ""))
    {
        UO.Print("No loaded matching item");
        return null;
    }

    UO.Hide(item);
    UO.Print("Stack amount: " + Convert.ToString(UO.GetQuantity(item)));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-hide-3-nascondi-un-elemento-specifico-da-un-oggetto-salvato---classe-di-script"></a>
#### 3. Nascondi un elemento specifico da un oggetto salvato - classe di script

**Parametri e flusso di esecuzione:**

- L'oggetto nominato viene prima risolto tramite GetSerial. Il controllo di Exists significa presenza in memoria, occultamento non riuscito o disponibilità per il trasferimento.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.Hide(item);
        }
        else
        {
            UO.Print("Select a loaded object other than self");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-hide-4-rimuovi-la-veste-dallimmagine-lasciandola-accesa---sceneggiatura-diretta"></a>
#### 4. Rimuovi la veste dall'immagine, lasciandola accesa - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- 22 è il numero del livello, non serial o type. Prima ObjAtLayer riceve serial, poi Hide nasconde l'immagine di quella particolare cosa. Non si effettuano rimozione e trasferimento dell'oggetto; la riapertura di Paperdoll non lo svela.

```csharp
var robe = UO.ObjAtLayer(22);
if (Truth(robe == 0))
{
    UO.Print("No robe equipped");
    return null;
}
UO.Hide(robe);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-morph"></a>
## UO.Morph

[Українська](UO-Topic-client-ui#uo-morph) · [Русский](RU-UO-Topic-client-ui#uo-morph) · [English](EN-UO-Topic-client-ui#uo-morph) · [Deutsch](DE-UO-Topic-client-ui#uo-morph) · [Français](FR-UO-Topic-client-ui#uo-morph) · [Italiano](IT-UO-Topic-client-ui#uo-morph) · [Español](ES-UO-Topic-client-ui#uo-morph) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-morph) · [日本語](JA-UO-Topic-client-ui#uo-morph) · [한국어](KO-UO-Topic-client-ui#uo-morph)

<a name="uo-morph-firme-c"></a>
### Firme C#

```csharp
void UO.Morph(object? arg0);
```

Cambia localmente il graphic del personaggio corrente.

<a name="uo-morph-parametri"></a>
### Parametri

- `type` - int body graphic o la stringa type risolta da ResolveType. 0 ripristina graphic salvato con il primo Morph; un numero diverso da zero viene ridotto a ushort.

<a name="uo-morph-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-morph-comportamento"></a>
### Comportamento

- Bridge.Morph senza Player non cambia nulla. La prima volta che viene chiamato, salva _originalGraphic, quindi lo assegna a Player.Graphic. Aggiornamenti runtime ticksAnim=Timer anche se manca il Player.
- Si tratta di un'apparizione locale, non di una trasformazione del server o di un cambiamento nella razza/nelle abilità disponibili. I valori esterni a ushort non vengono controllati da questa funzione bridge e vengono ridotti a 16 bit.

<a name="uo-morph-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-morph-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.Morph");
UO.Morph("0x0190");
```

<a name="uo-morph-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cambia localmente il graphic del personaggio corrente.

```csharp
UO.Morph("0x0190");
```

<a name="uo-morph-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge.Morph senza Player non cambia nulla. La prima volta che viene chiamato, salva _originalGraphic, quindi lo assegna a Player.Graphic. Aggiornamenti runtime ticksAnim=Timer anche se manca il Player.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Morph(0);
    return null;
}
```

<a name="uo-morph-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Si tratta di un'apparizione locale, non di una trasformazione del server o di un cambiamento nella razza/nelle abilità disponibili. I valori esterni a ushort non vengono controllati da questa funzione bridge e vengono ridotti a 16 bit.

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
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```

---

<a name="uo-openide"></a>
## UO.OpenIDE

[Українська](UO-Topic-client-ui#uo-openide) · [Русский](RU-UO-Topic-client-ui#uo-openide) · [English](EN-UO-Topic-client-ui#uo-openide) · [Deutsch](DE-UO-Topic-client-ui#uo-openide) · [Français](FR-UO-Topic-client-ui#uo-openide) · [Italiano](IT-UO-Topic-client-ui#uo-openide) · [Español](ES-UO-Topic-client-ui#uo-openide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-openide) · [日本語](JA-UO-Topic-client-ui#uo-openide) · [한국어](KO-UO-Topic-client-ui#uo-openide)

<a name="uo-openide-firme-c"></a>
### Firme C#

```csharp
void UO.OpenIDE();
void UO.OpenIDE(object? arg0);
```

<a name="uo-openide-parametri"></a>
### Parametri

- `filePath` — Percorso facoltativo. Spazio vuoto/bianco: apre l'editor senza selezionare un file; il relativo viene risolto da _manager.AutoloadPath, l'assoluto viene preservato.

<a name="uo-openide-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-openide-comportamento"></a>
### Comportamento

- Bridge.OpenIDE prepara il percorso richiesto, quindi Invoke chiama YokoScriptEditorGump.Open(_world,requested). Lo script dal file non viene eseguito dal comando OpenIDE.
- L'editor è una finestra grafica, non un'applicazione esterna Launch. La lettura/visualizzazione del file dipende dall'esistenza del percorso e dalla logica dell'editor.

<a name="uo-openide-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-openide-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.OpenIDE");
UO.OpenIDE();
```

<a name="uo-openide-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Apre l'editor grafico C# IDE.

```csharp
UO.OpenIDE();
```

<a name="uo-openide-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Bridge.OpenIDE prepara il percorso richiesto, quindi Invoke chiama YokoScriptEditorGump.Open(_world,requested). Lo script dal file non viene eseguito dal comando OpenIDE.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.OpenIDE("Example.csx");
    return null;
}
```

<a name="uo-openide-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- L'editor è una finestra grafica, non un'applicazione esterna Launch. La lettura/visualizzazione del file dipende dall'esistenza del percorso e dalla logica dell'editor.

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
        var path = "C:\\UO Scripts\\Example.csx";
        UO.OpenIDE(path);
        return null;
    }
}
```

---

<a name="uo-print"></a>
## UO.Print

[Українська](UO-Topic-client-ui#uo-print) · [Русский](RU-UO-Topic-client-ui#uo-print) · [English](EN-UO-Topic-client-ui#uo-print) · [Deutsch](DE-UO-Topic-client-ui#uo-print) · [Français](FR-UO-Topic-client-ui#uo-print) · [Italiano](IT-UO-Topic-client-ui#uo-print) · [Español](ES-UO-Topic-client-ui#uo-print) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-print) · [日本語](JA-UO-Topic-client-ui#uo-print) · [한국어](KO-UO-Topic-client-ui#uo-print)

<a name="uo-print-firme-c"></a>
### Firme C#

```csharp
void UO.Print(object? arg0);
void UO.Print(object? arg0, object? arg1);
```

Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.

<a name="uo-print-parametri"></a>
### Parametri

- `color` - UO hue, non RGB. Numero o stringa esadecimale; il bridge utilizza i bit bassi 16. Da non confondere con graphic/type. 0x0044 nell'esempio è il hue selezionato. Senza colore, viene utilizzato hue 0x03B2. UO.Print(text, color) accetta prima il testo; UO.ColorPrint(color, text) – colora prima.

<a name="uo-print-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="uo-print-comportamento"></a>
### Comportamento

- Il messaggio va nell'area in basso a sinistra della finestra di gioco e nel registro locale. Una copia è disponibile nell'output IDE. Nel registro generale del manager, attiva il filtro dei messaggi script: la voce è disponibile senza la finestra di gioco. Il filtro dei messaggi del sistema server non seleziona tali record. Il pacchetto vocale di rete non viene inviato. Per la scritta sopra la testa c'è UO.CharPrint.
- `UO.Print` aggiunge una nuova voce al registro dei messaggi del gioco: prima leggi o salva la stringa/risultato di ricerca desiderato, quindi registra il messaggio diagnostico. In un ciclo veloce, registra i messaggi quando si verificano le modifiche anziché a ogni iterazione.
- Senza colore, viene utilizzato hue 0x03B2. UO.Print(text, color) accetta prima il testo; UO.ColorPrint(color, text) – colora prima.
- [UO.Print](IT-UO-Topic-client-ui#uo-print) · [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint) · [UO.Say](IT-UO-Topic-speech-chat#uo-say) · [UO.ConColor](IT-UO-Topic-client-ui#uo-concolor)

<a name="uo-print-esempio-csx"></a>
### Esempio .csx

```csharp
UO.Print("C# script started");
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

<a name="uo-print-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-print-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata senza valore restituito (`void`). Il testo del messaggio è indicato direttamente nella chiamata.

```csharp
UO.Print("Hello from C#");
```

<a name="uo-print-1-breve-relazione---sceneggiatura-diretta"></a>
#### 1. Breve relazione - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- elaborato=12 — numero demo di elementi già elaborati. Convert.ToString lo trasforma in una stringa. Questo esempio riporta solo un numero; non trasferisce gli oggetti stessi.

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

<a name="uo-print-2-avviso-di-sovraccarico---funzione-script"></a>
#### 2. Avviso di sovraccarico - Funzione script

**Parametri e flusso di esecuzione:**

- Vengono letti il ​​peso e il massimo del personaggio. Un massimo pari a zero/sconosciuto non è considerato un sovraccarico. Se peso >= massimo, viene stampata una riga e Principale termina; gli oggetti non vengono buttati via.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Print("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum), 0x0044);
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-print-3-segnala-solo-modifiche-del-peso-classe-di-script"></a>
#### 3. Segnala solo modifiche del peso: classe di script

**Parametri e flusso di esecuzione:**

- Main ricorda il peso, attende 1000 millisecondi e chiama il ReportWeight completamente dichiarato. L'assistente stampa solo se il peso è cambiato e restituisce il nuovo peso per il controllo successivo. Di per sé non crea un ciclo infinito.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Print("Weight changed: " + Convert.ToString(current), 0x0044);
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-removefigure"></a>
## UO.RemoveFigure

[Українська](UO-Topic-client-ui#uo-removefigure) · [Русский](RU-UO-Topic-client-ui#uo-removefigure) · [English](EN-UO-Topic-client-ui#uo-removefigure) · [Deutsch](DE-UO-Topic-client-ui#uo-removefigure) · [Français](FR-UO-Topic-client-ui#uo-removefigure) · [Italiano](IT-UO-Topic-client-ui#uo-removefigure) · [Español](ES-UO-Topic-client-ui#uo-removefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-removefigure) · [日本語](JA-UO-Topic-client-ui#uo-removefigure) · [한국어](KO-UO-Topic-client-ui#uo-removefigure)

<a name="uo-removefigure-firme-c"></a>
### Firme C#

```csharp
dynamic UO.RemoveFigure(object? arg0);
```

Elimina una figura sulla mappa locale tramite il suo ID.

<a name="uo-removefigure-parametri"></a>
### Parametri

- `FigureID` - int ID, restituito AddFigure. Questo non è un oggetto serial e nemmeno un gump ID.

<a name="uo-removefigure-valore-restituito"></a>
### Valore restituito

int — il risultato di bridge.RemoveMapFigure: 1/0 dalla presenza di una figura rimossa. La voce runtime viene cancellata indipendentemente dal risultato del bridge.

<a name="uo-removefigure-comportamento"></a>
### Comportamento

- Prima chiama bridge.RemoveMapFigure, quindi state.MapFigures.Remove(id), quindi restituisce il risultato del bridge. Sconosciuto ID non crea una forma né attiva un'azione del server.
- La figura locale della mappa non è un oggetto del mondo. Altre forme e geometrie del server non cambiano.
- WorldMapGump memorizza le immagini nel dizionario statico del processo. Gli script/chat/macro regolari di un mondo/profilo utilizzano un comune GetPersistentState e un contatore ID; I processi dei singoli manager non condividono i disegni. World.Clear/YokoScripts.Clear e lo stato di caricamento del profilo non cancellano o ripristinano questo dizionario (il caricatore ripristina solo UserStatics). Pertanto, i disegni possono sopravvivere a un cambiamento del mondo/profilo nello stesso processo, tenendo conto di worldNum; il nuovo stato può enfatizzare nuovamente un disegno ID già esistente. ClearFigures cancella esplicitamente i disegni e i record dello stato attuale. Successo: scrittura/eliminazione dei dati, non prova della visualizzazione.

<a name="uo-removefigure-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-removefigure-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

```csharp
var id = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print("Removed flag: " + Convert.ToString(UO.RemoveFigure(id)));
```

<a name="uo-removefigure-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Elimina una figura sulla mappa locale tramite il suo ID.

```csharp
UO.Print(UO.RemoveFigure(1));
```

<a name="uo-removefigure-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Prima chiama bridge.RemoveMapFigure, quindi state.MapFigures.Remove(id), quindi restituisce il risultato del bridge. Sconosciuto ID non crea una forma né attiva un'azione del server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.RemoveFigure(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removefigure-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- La figura locale della mappa non è un oggetto del mondo. Altre forme e geometrie del server non cambiano.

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
        var id = 1;
        var first = UO.RemoveFigure(id);
        var second = UO.RemoveFigure(id);
        UO.Print(Convert.ToString(first) + " " + Convert.ToString(second));
        return null;
    }
}
```

---

<a name="uo-serverprint"></a>
## UO.ServerPrint

[Українська](UO-Topic-client-ui#uo-serverprint) · [Русский](RU-UO-Topic-client-ui#uo-serverprint) · [English](EN-UO-Topic-client-ui#uo-serverprint) · [Deutsch](DE-UO-Topic-client-ui#uo-serverprint) · [Français](FR-UO-Topic-client-ui#uo-serverprint) · [Italiano](IT-UO-Topic-client-ui#uo-serverprint) · [Español](ES-UO-Topic-client-ui#uo-serverprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-serverprint) · [日本語](JA-UO-Topic-client-ui#uo-serverprint) · [한국어](KO-UO-Topic-client-ui#uo-serverprint)

<a name="uo-serverprint-firme-c"></a>
### Firme C#

```csharp
void UO.ServerPrint(object? arg0);
```

Mostra un messaggio locale sull'avanzamento dello script o sulla condizione di arresto. Lo vedi tu, non gli altri giocatori.

<a name="uo-serverprint-parametri"></a>
### Parametri

<a name="uo-serverprint-valore-restituito"></a>
### Valore restituito

Una chiamata a un metodo con un tipo restituito `void` viene scritta come un'istruzione autonoma C#; il risultato non può essere assegnato o controllato. Il completamento della dichiarazione non costituisce conferma da parte del server di gioco.

<a name="uo-serverprint-comportamento"></a>
### Comportamento

- Il messaggio va nell'area in basso a sinistra della finestra di gioco e nel registro locale. Una copia è disponibile nell'output IDE. Nel registro generale del manager, attiva il filtro dei messaggi script: la voce è disponibile senza la finestra di gioco. Il filtro dei messaggi del sistema server non seleziona tali record. Il pacchetto vocale di rete non viene inviato. Per la scritta sopra la testa c'è UO.CharPrint.
- `UO.Print` aggiunge una nuova voce al registro dei messaggi del gioco: prima leggi o salva la stringa/risultato di ricerca desiderato, quindi registra il messaggio diagnostico. In un ciclo veloce, registra i messaggi quando si verificano le modifiche anziché a ogni iterazione.
- Senza colore, viene utilizzato hue 0x03B2. UO.Print(text, color) accetta prima il testo; UO.ColorPrint(color, text) – colora prima.
- Nonostante la parola Server nel nome o la somiglianza con un messaggio di rete, il comando stampa solo testo locale. Per parlare al mondo, usa UO.Say.
- [UO.Print](IT-UO-Topic-client-ui#uo-print) · [UO.CharPrint](IT-UO-Topic-client-ui#uo-charprint) · [UO.Say](IT-UO-Topic-speech-chat#uo-say) · [UO.ConColor](IT-UO-Topic-client-ui#uo-concolor)

<a name="uo-serverprint-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-serverprint-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata senza valore restituito (`void`). Il testo del messaggio è indicato direttamente nella chiamata.

```csharp
UO.ServerPrint("Hello from C#");
```

<a name="uo-serverprint-1-breve-relazione---sceneggiatura-diretta"></a>
#### 1. Breve relazione - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- elaborato=12 — numero demo di elementi già elaborati. Convert.ToString lo trasforma in una stringa. Questo esempio riporta solo un numero; non trasferisce gli oggetti stessi.

```csharp
var processed = 12;
UO.ServerPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-serverprint-2-avviso-di-sovraccarico---funzione-script"></a>
#### 2. Avviso di sovraccarico - Funzione script

**Parametri e flusso di esecuzione:**

- Vengono letti il ​​peso e il massimo del personaggio. Un massimo pari a zero/sconosciuto non è considerato un sovraccarico. Se peso >= massimo, viene stampata una riga e Principale termina; gli oggetti non vengono buttati via.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ServerPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-serverprint-3-segnala-solo-modifiche-del-peso-classe-di-script"></a>
#### 3. Segnala solo modifiche del peso: classe di script

**Parametri e flusso di esecuzione:**

- Main ricorda il peso, attende 1000 millisecondi e chiama il ReportWeight completamente dichiarato. L'assistente stampa solo se il peso è cambiato e restituisce il nuovo peso per il controllo successivo. Di per sé non crea un ciclo infinito.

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
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ServerPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-setshowz"></a>
## UO.SetShowZ

[Українська](UO-Topic-client-ui#uo-setshowz) · [Русский](RU-UO-Topic-client-ui#uo-setshowz) · [English](EN-UO-Topic-client-ui#uo-setshowz) · [Deutsch](DE-UO-Topic-client-ui#uo-setshowz) · [Français](FR-UO-Topic-client-ui#uo-setshowz) · [Italiano](IT-UO-Topic-client-ui#uo-setshowz) · [Español](ES-UO-Topic-client-ui#uo-setshowz) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-setshowz) · [日本語](JA-UO-Topic-client-ui#uo-setshowz) · [한국어](KO-UO-Topic-client-ui#uo-setshowz)

<a name="uo-setshowz-firme-c"></a>
### Firme C#

```csharp
void UO.SetShowZ(object? arg0);
```

Cambia il flag locale showZ runtime.

<a name="uo-setshowz-parametri"></a>
### Parametri

- `stateValue` - 0 si spegne; qualsiasi numero intero diverso da zero include.

<a name="uo-setshowz-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-setshowz-comportamento"></a>
### Comportamento

- Assegna a showZ il valore di 0 o 1 dopo NumberConversions.ToInt. Questa funzione stessa non modifica le coordinate e non invia il pacchetto.
- Questo è l'archivio di compatibilità del runtime corrente. Non sono presenti consumatori nel progetto privato mulPath/showZ; la modifica non ricarica le risorse né modifica la visualizzazione dell'altezza.

<a name="uo-setshowz-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setshowz-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.SetShowZ");
UO.SetShowZ(1);
```

<a name="uo-setshowz-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cambia il flag locale showZ runtime.

```csharp
UO.SetShowZ(1);
```

<a name="uo-setshowz-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Assegna a showZ il valore di 0 o 1 dopo NumberConversions.ToInt. Questa funzione stessa non modifica le coordinate e non invia il pacchetto.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetShowZ(0);
    return null;
}
```

<a name="uo-setshowz-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Questo è l'archivio di compatibilità del runtime corrente. Non sono presenti consumatori nel progetto privato mulPath/showZ; la modifica non ricarica le risorse né modifica la visualizzazione dell'altezza.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetShowZ(value);
    }
}
```

---

<a name="uo-setsilentmode"></a>
## UO.SetSilentMode

[Українська](UO-Topic-client-ui#uo-setsilentmode) · [Русский](RU-UO-Topic-client-ui#uo-setsilentmode) · [English](EN-UO-Topic-client-ui#uo-setsilentmode) · [Deutsch](DE-UO-Topic-client-ui#uo-setsilentmode) · [Français](FR-UO-Topic-client-ui#uo-setsilentmode) · [Italiano](IT-UO-Topic-client-ui#uo-setsilentmode) · [Español](ES-UO-Topic-client-ui#uo-setsilentmode) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-setsilentmode) · [日本語](JA-UO-Topic-client-ui#uo-setsilentmode) · [한국어](KO-UO-Topic-client-ui#uo-setsilentmode)

<a name="uo-setsilentmode-firme-c"></a>
### Firme C#

```csharp
void UO.SetSilentMode(object? arg0);
```

Cambia il flag locale SilentMode runtime.

<a name="uo-setsilentmode-parametri"></a>
### Parametri

- `Value` - 0 si spegne; qualsiasi numero intero diverso da zero include.

<a name="uo-setsilentmode-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-setsilentmode-comportamento"></a>
### Comportamento

- Memorizza SilentMode come 0/1. GumpLinesResult legge il flag: con 0 i risultati non vuoti GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription vengono inoltre stampati in una finestra di testo e aperta; con 1 questa visualizzazione aggiuntiva viene soppressa. L'array restituito non cambia. Altri suoni Print e messaggi del server non vengono soppressi.
- In un normale host client, questi dati di stato vengono presi dal gestore GetPersistentState e sono comuni a script/chat/macro dello stesso mondo/profilo e non appartengono a uno script. Un altro processo o un InjectionRuntimeState apparentemente separato ha uno stato diverso. Caricare/cancellare un profilo può sostituirlo; salvati serial vengono ancora confrontati con il mondo caricato.

<a name="uo-setsilentmode-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-setsilentmode-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.SetSilentMode");
UO.SetSilentMode(1);
```

<a name="uo-setsilentmode-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Memorizza SilentMode come 0/1. GumpLinesResult legge il flag: con 0 i risultati non vuoti GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription vengono inoltre stampati in una finestra di testo e aperta; con 1 questa visualizzazione aggiuntiva viene soppressa. L'array restituito non cambia. Altri suoni Print e messaggi del server non vengono soppressi.

```csharp
UO.SetSilentMode(1);
```

<a name="uo-setsilentmode-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Memorizza SilentMode come 0/1. GumpLinesResult legge il flag: con 0 i risultati non vuoti GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription vengono inoltre stampati in una finestra di testo e aperta; con 1 questa visualizzazione aggiuntiva viene soppressa. L'array restituito non cambia. Altri suoni Print e messaggi del server non vengono soppressi.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSilentMode(0);
    return null;
}
```

<a name="uo-setsilentmode-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Memorizza SilentMode come 0/1. GumpLinesResult legge il flag: con 0 i risultati non vuoti GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription vengono inoltre stampati in una finestra di testo e aperta; con 1 questa visualizzazione aggiuntiva viene soppressa. L'array restituito non cambia. Altri suoni Print e messaggi del server non vengono soppressi.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetSilentMode(value);
    }
}
```

---

<a name="uo-showjournal"></a>
## UO.ShowJournal

[Українська](UO-Topic-client-ui#uo-showjournal) · [Русский](RU-UO-Topic-client-ui#uo-showjournal) · [English](EN-UO-Topic-client-ui#uo-showjournal) · [Deutsch](DE-UO-Topic-client-ui#uo-showjournal) · [Français](FR-UO-Topic-client-ui#uo-showjournal) · [Italiano](IT-UO-Topic-client-ui#uo-showjournal) · [Español](ES-UO-Topic-client-ui#uo-showjournal) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-showjournal) · [日本語](JA-UO-Topic-client-ui#uo-showjournal) · [한국어](KO-UO-Topic-client-ui#uo-showjournal)

<a name="uo-showjournal-firme-c"></a>
### Firme C#

```csharp
void UO.ShowJournal();
```

Apre una finestra di registro del client locale.

<a name="uo-showjournal-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-showjournal-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-showjournal-comportamento"></a>
### Comportamento

- ShowJournal chiama GameActions.OpenJournal(_world). I record non vengono cancellati e il testo non viene inviato al server.
- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

<a name="uo-showjournal-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-showjournal-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.ShowJournal");
UO.ShowJournal();
```

<a name="uo-showjournal-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Apre una finestra di registro del client locale.

```csharp
UO.ShowJournal();
```

<a name="uo-showjournal-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- ShowJournal chiama GameActions.OpenJournal(_world). I record non vengono cancellati e il testo non viene inviato al server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print("Journal example");
    UO.ShowJournal();
    return null;
}
```

<a name="uo-showjournal-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Modifica o visualizza solo i dati locali specificati. Questo comando non ha la conferma del server.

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
        UO.ShowJournal();
        UO.Print(UO.LineCount());
        return null;
    }
}
```

---

<a name="uo-snap"></a>
## UO.Snap

[Українська](UO-Topic-client-ui#uo-snap) · [Русский](RU-UO-Topic-client-ui#uo-snap) · [English](EN-UO-Topic-client-ui#uo-snap) · [Deutsch](DE-UO-Topic-client-ui#uo-snap) · [Français](FR-UO-Topic-client-ui#uo-snap) · [Italiano](IT-UO-Topic-client-ui#uo-snap) · [Español](ES-UO-Topic-client-ui#uo-snap) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-snap) · [日本語](JA-UO-Topic-client-ui#uo-snap) · [한국어](KO-UO-Topic-client-ui#uo-snap)

<a name="uo-snap-firme-c"></a>
### Firme C#

```csharp
int UO.Snap();
int UO.Snap(object? arg0);
int UO.Snap(object? arg0, object? arg1);
int UO.Snap(object? arg0, object? arg1, object? arg2);
```

Salva un'istantanea della finestra grafica del client.

<a name="uo-snap-parametri"></a>
### Parametri

- `name` - Nome file opzionale. .jpg/.jpeg seleziona JPEG, altro/nessuno seleziona PNG. Le directory dal nome vengono rimosse; Viene utilizzato solo il nome di base.
- `file` - Nome file opzionale. .jpg/.jpeg seleziona JPEG, altro/nessuno seleziona PNG. Le directory dal nome vengono rimosse; Viene utilizzato solo il nome di base.
- `quality` - Opzionale int, predefinito 100, limitato a 1..100. Colpisce JPEG; PNG non utilizza la qualità con perdita.
- `includeUI` - Opzionale bool, predefinito true. false disegna il mondo/l'illuminazione senza UI.

<a name="uo-snap-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 - file immagine salvato, 0 - errore di acquisizione/scrittura. Senza una finestra grafica, RequireGameView genera un errore prima di TakeScreenshot.

<a name="uo-snap-comportamento"></a>
### Comportamento

- TakeScreenshot scrive in ExecutablePath/Data/Client/Screenshots, cancella i caratteri del nome non validi, seleziona automaticamente il nome in base alla data se vuoto, aggiunge _2/_3 se esiste un file esistente. Non viene utilizzato un percorso assoluto arbitrario.
- Con UI legge il backbuffer; senza UI crea RenderTarget2D e rende il mondo. JPEG imposta temporaneamente FNA_GRAPHICS_JPEG_SAVE_QUALITY con ripristino; PNG SaveAsPng. Gli errori all'interno di TakeScreenshot vengono registrati e indicati come 0.

<a name="uo-snap-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-snap-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il risultato di una sola chiamata viene mostrato nel diario. Un numero non viene convertito in `bool`; per un array viene mostrato il numero di elementi.

```csharp
var result = UO.Snap();
UO.Print("Snap: " + Convert.ToString(result));
```

<a name="uo-snap-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Salva un'istantanea della finestra grafica del client.

```csharp
UO.Print(UO.Snap());
```

<a name="uo-snap-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- TakeScreenshot scrive in ExecutablePath/Data/Client/Screenshots, cancella i caratteri del nome non validi, seleziona automaticamente il nome in base alla data se vuoto, aggiunge _2/_3 se esiste un file esistente. Non viene utilizzato un percorso assoluto arbitrario.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

<a name="uo-snap-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Con UI legge il backbuffer; senza UI crea RenderTarget2D e rende il mondo. JPEG imposta temporaneamente FNA_GRAPHICS_JPEG_SAVE_QUALITY con ripristino; PNG SaveAsPng. Gli errori all'interno di TakeScreenshot vengono registrati e indicati come 0.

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
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```

---

<a name="uo-textclear"></a>
## UO.TextClear

[Українська](UO-Topic-client-ui#uo-textclear) · [Русский](RU-UO-Topic-client-ui#uo-textclear) · [English](EN-UO-Topic-client-ui#uo-textclear) · [Deutsch](DE-UO-Topic-client-ui#uo-textclear) · [Français](FR-UO-Topic-client-ui#uo-textclear) · [Italiano](IT-UO-Topic-client-ui#uo-textclear) · [Español](ES-UO-Topic-client-ui#uo-textclear) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textclear) · [日本語](JA-UO-Topic-client-ui#uo-textclear) · [한국어](KO-UO-Topic-client-ui#uo-textclear)

<a name="uo-textclear-firme-c"></a>
### Firme C#

```csharp
void UO.TextClear();
```

Cancella il buffer della finestra di testo locale.

<a name="uo-textclear-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-textclear-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-textclear-comportamento"></a>
### Comportamento

- Cancella _textWindow; se la finestra era aperta, la ripropone con un elenco vuoto. Una finestra chiusa rimane chiusa. Il registro del client non viene cancellato.
- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

<a name="uo-textclear-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-textclear-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.TextClear");
UO.TextClear();
```

<a name="uo-textclear-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Cancella il buffer della finestra di testo locale.

```csharp
UO.TextClear();
```

<a name="uo-textclear-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Cancella _textWindow; se la finestra era aperta, la ripropone con un elenco vuoto. Una finestra chiusa rimane chiusa. Il registro del client non viene cancellato.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.TextPrint("Old line");
    UO.TextClear();
    return null;
}
```

<a name="uo-textclear-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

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
        UO.TextClose();
        UO.TextClear();
        UO.TextOpen();
        return null;
    }
}
```

---

<a name="uo-textclose"></a>
## UO.TextClose

[Українська](UO-Topic-client-ui#uo-textclose) · [Русский](RU-UO-Topic-client-ui#uo-textclose) · [English](EN-UO-Topic-client-ui#uo-textclose) · [Deutsch](DE-UO-Topic-client-ui#uo-textclose) · [Français](FR-UO-Topic-client-ui#uo-textclose) · [Italiano](IT-UO-Topic-client-ui#uo-textclose) · [Español](ES-UO-Topic-client-ui#uo-textclose) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textclose) · [日本語](JA-UO-Topic-client-ui#uo-textclose) · [한국어](KO-UO-Topic-client-ui#uo-textclose)

<a name="uo-textclose-firme-c"></a>
### Firme C#

```csharp
void UO.TextClose();
```

Chiude la finestra di testo locale, salvando il buffer.

<a name="uo-textclose-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-textclose-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-textclose-comportamento"></a>
### Comportamento

- Imposta _textWindowOpen=false e Elimina l'esistente YokoTextWindowGump. L'elenco _textWindow non viene cancellato; TextOpen mostrerà nuovamente le sue linee.
- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

<a name="uo-textclose-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-textclose-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.TextClose");
UO.TextClose();
```

<a name="uo-textclose-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Chiude la finestra di testo locale, salvando il buffer.

```csharp
UO.TextClose();
```

<a name="uo-textclose-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Imposta _textWindowOpen=false e Elimina l'esistente YokoTextWindowGump. L'elenco _textWindow non viene cancellato; TextOpen mostrerà nuovamente le sue linee.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.TextPrint("Retained line");
    UO.TextClose();
    return null;
}
```

<a name="uo-textclose-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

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
        UO.TextPrint("Retained line");
        UO.TextClose();
        UO.Wait(250);
        UO.TextOpen();
        return null;
    }
}
```

---

<a name="uo-textopen"></a>
## UO.TextOpen

[Українська](UO-Topic-client-ui#uo-textopen) · [Русский](RU-UO-Topic-client-ui#uo-textopen) · [English](EN-UO-Topic-client-ui#uo-textopen) · [Deutsch](DE-UO-Topic-client-ui#uo-textopen) · [Français](FR-UO-Topic-client-ui#uo-textopen) · [Italiano](IT-UO-Topic-client-ui#uo-textopen) · [Español](ES-UO-Topic-client-ui#uo-textopen) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textopen) · [日本語](JA-UO-Topic-client-ui#uo-textopen) · [한국어](KO-UO-Topic-client-ui#uo-textopen)

<a name="uo-textopen-firme-c"></a>
### Firme C#

```csharp
void UO.TextOpen();
```

Apre una finestra di testo locale.

<a name="uo-textopen-parametri"></a>
### Parametri

Non ci sono parametri.

<a name="uo-textopen-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-textopen-comportamento"></a>
### Comportamento

- Memorizza _textWindowOpen=true e chiama YokoTextWindowGump.Show con la _textWindow corrente. Il buffer non viene cancellato; alla riapertura vengono visualizzate le righe accumulate.
- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

<a name="uo-textopen-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-textopen-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.TextOpen");
UO.TextOpen();
```

<a name="uo-textopen-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Apre una finestra di testo locale.

```csharp
UO.TextOpen();
```

<a name="uo-textopen-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Memorizza _textWindowOpen=true e chiama YokoTextWindowGump.Show con la _textWindow corrente. Il buffer non viene cancellato; alla riapertura vengono visualizzate le righe accumulate.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.TextPrint("Example");
    UO.TextOpen();
    return null;
}
```

<a name="uo-textopen-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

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
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```

---

<a name="uo-textprint"></a>
## UO.TextPrint

[Українська](UO-Topic-client-ui#uo-textprint) · [Русский](RU-UO-Topic-client-ui#uo-textprint) · [English](EN-UO-Topic-client-ui#uo-textprint) · [Deutsch](DE-UO-Topic-client-ui#uo-textprint) · [Français](FR-UO-Topic-client-ui#uo-textprint) · [Italiano](IT-UO-Topic-client-ui#uo-textprint) · [Español](ES-UO-Topic-client-ui#uo-textprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textprint) · [日本語](JA-UO-Topic-client-ui#uo-textprint) · [한국어](KO-UO-Topic-client-ui#uo-textprint)

<a name="uo-textprint-firme-c"></a>
### Firme C#

```csharp
void UO.TextPrint(object? arg0);
```

Aggiunge una riga a una finestra di testo locale e la apre.

<a name="uo-textprint-parametri"></a>
### Parametri

- `text` - Testo fino a ToString; salvato come trasmesso.

<a name="uo-textprint-valore-restituito"></a>
### Valore restituito

void - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

<a name="uo-textprint-comportamento"></a>
### Comportamento

- Al limite, MaxTextWindowLines=2000 rimuove le vecchie righe, quindi aggiunge testo o una riga vuota, imposta _textWindowOpen=true e mostra la finestra. Questo non è UO.Print nel registro e non è un discorso al server.
- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

<a name="uo-textprint-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-textprint-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

Il comando è un’istruzione separata. Il messaggio precedente indica l’inizio della chiamata e non conferma un’azione del server.

```csharp
UO.Print("Calling UO.TextPrint");
UO.TextPrint("Example");
```

<a name="uo-textprint-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Aggiunge una riga a una finestra di testo locale e la apre.

```csharp
UO.TextPrint("Example");
```

<a name="uo-textprint-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- Al limite, MaxTextWindowLines=2000 rimuove le vecchie righe, quindi aggiunge testo o una riga vuota, imposta _textWindowOpen=true e mostra la finestra. Questo non è UO.Print nel registro e non è un discorso al server.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var message = "Line 1";
    UO.TextPrint(message);
    UO.TextPrint("Line 2");
    return null;
}
```

<a name="uo-textprint-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- L'azione è un'interfaccia/buffer locale; Non c'è alcun messaggio di rete o conferma del server.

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
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```

---

<a name="uo-updatefigure"></a>
## UO.UpdateFigure

[Українська](UO-Topic-client-ui#uo-updatefigure) · [Русский](RU-UO-Topic-client-ui#uo-updatefigure) · [English](EN-UO-Topic-client-ui#uo-updatefigure) · [Deutsch](DE-UO-Topic-client-ui#uo-updatefigure) · [Français](FR-UO-Topic-client-ui#uo-updatefigure) · [Italiano](IT-UO-Topic-client-ui#uo-updatefigure) · [Español](ES-UO-Topic-client-ui#uo-updatefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-updatefigure) · [日本語](JA-UO-Topic-client-ui#uo-updatefigure) · [한국어](KO-UO-Topic-client-ui#uo-updatefigure)

<a name="uo-updatefigure-firme-c"></a>
### Firme C#

```csharp
dynamic UO.UpdateFigure(object? arg0, object? arg1);
```

Sostituisce la descrizione di una figura esistente sulla mappa locale.

<a name="uo-updatefigure-parametri"></a>
### Parametri

- `FigureID` - int ID nello stato. MapFigures ricevuto da AddFigure. Sconosciuto ID dà 0.
- `figure` — Matrice o stringa con |: [tipo,coord,x1,y1,x2,y2,brushColor,brushStyle,colore,worldNum,testo]. Minimo primi 9 campi numerici; worldNum è la mappa corrente per impostazione predefinita, il testo è vuoto per impostazione predefinita.
- `figure[0] (kind)` - il tipo dovrebbe essere 0..4, coord - 0..1, FigureID - positivo. WorldMapGump.SetYokoMapFigure restituisce 0 quando questi limiti vengono violati.
- `figure[1] (coord)` - il tipo dovrebbe essere 0..4, coord - 0..1, FigureID - positivo. WorldMapGump.SetYokoMapFigure restituisce 0 quando questi limiti vengono violati.

<a name="uo-updatefigure-valore-restituito"></a>
### Valore restituito

Flag numerico int: 1 - l'analisi ha avuto successo e bridge. SetMapFigure ha restituito un risultato diverso da zero, dopodiché il record è stato aggiornato; 0 - no ID, errore nel campo di testo struttura/numerico o bridge non riuscito.

<a name="uo-updatefigure-comportamento"></a>
### Comportamento

- TryMapFigureArg accetta Array o |string. I primi campi 9 vengono convertiti; il testo numerico è controllato da TryStr2Int. Vista/notazione breve non supportata - 0, altri errori di conversione della vista potrebbero interrompere lo script.
- Se il bridge fallisce, la voce di runtime esistente non viene sostituita. In caso di successo, salva SerializeMapFigure con 10 campi numerici e testo. La figura è solo locale, non un elemento del server.
- tipo: 0 linea, 1 ellisse (32 segmento di contorno), 2 contorno rettangolare, 3 freccia, 4 testo. coord=0 — coordinate del mondo con conversione nella mappa, coord=1 — pixel relativi all'area di disegno della mappa. x1/y1 e x2/y2 - estremità/confini; per la freccia del mondo x2=y2=0 imposta l'inizio del Giocatore e l'obiettivo di x1/y1. colore: 0x00BBGGRR (byte basso rosso), colore del contorno. brushColor/brushStyle vengono salvati, ma il render non li legge: non c'è riempimento. worldNum<0 viene visualizzato su qualsiasi mappa, altrimenti solo quella specificata. Il testo viene disegnato nel primo punto (+3 pixel per forme non di testo) nel carattere della mappa, non nel colore del contorno.
- WorldMapGump memorizza le immagini nel dizionario statico del processo. Gli script/chat/macro regolari di un mondo/profilo utilizzano un comune GetPersistentState e un contatore ID; I processi dei singoli manager non condividono i disegni. World.Clear/YokoScripts.Clear e lo stato di caricamento del profilo non cancellano o ripristinano questo dizionario (il caricatore ripristina solo UserStatics). Pertanto, i disegni possono sopravvivere a un cambiamento del mondo/profilo nello stesso processo, tenendo conto di worldNum; il nuovo stato può enfatizzare nuovamente un disegno ID già esistente. ClearFigures cancella esplicitamente i disegni e i record dello stato attuale. Successo: scrittura/eliminazione dei dati, non prova della visualizzazione.

<a name="uo-updatefigure-script-c-autonomi"></a>
### Script C# autonomi

Ogni esempio può essere salvato come file separato `.csx` ed eseguito in IDE. Le funzioni oggetto `UO` e attesa forniscono l'host della sessione di gioco corrente. Sostituisci i nomi, le coordinate e gli indirizzi demo serial con i tuoi.

<a name="uo-updatefigure-esempio-semplice"></a>
#### Esempio semplice

Esegui questo codice in un file `.csx` separato. Gli argomenti sono visibili nella chiamata; sostituisci nomi, serial e indirizzi di esempio con i tuoi.

```csharp
object?[] figure = { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 };
var id = UO.AddFigure(figure);
figure[8] = 65280;
UO.Print("Updated flag: " + Convert.ToString(UO.UpdateFigure(id, figure)));
```

<a name="uo-updatefigure-1-chiamata-diretta---sceneggiatura-diretta"></a>
#### 1. Chiamata diretta - sceneggiatura diretta

**Parametri e flusso di esecuzione:**

- Sostituisce la descrizione di una figura esistente sulla mappa locale.

```csharp
dynamic[] figure = new dynamic[checked((int)(8) + 1)];
figure[0] = 0;
figure[1] = 0;
figure[2] = 100;
figure[3] = 100;
figure[4] = 101;
figure[5] = 101;
figure[6] = 0;
figure[7] = 0;
figure[8] = 0;
UO.Print(UO.UpdateFigure(1, figure));
```

<a name="uo-updatefigure-2-opzione-esplicita-funzione-dello-script"></a>
#### 2. Opzione esplicita: funzione dello script

**Parametri e flusso di esecuzione:**

- TryMapFigureArg accetta Array o |string. I primi campi 9 vengono convertiti; il testo numerico è controllato da TryStr2Int. Vista/notazione breve non supportata - 0, altri errori di conversione della vista potrebbero interrompere lo script.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.UpdateFigure(id, figure));
        UO.RemoveFigure(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-updatefigure-3-funzione-di-supporto-completa-classe-di-script"></a>
#### 3. Funzione di supporto completa: classe di script

**Parametri e flusso di esecuzione:**

- Se il bridge fallisce, la voce di runtime esistente non viene sostituita. In caso di successo, salva SerializeMapFigure con 10 campi numerici e testo. La figura è solo locale, non un elemento del server.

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
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```
