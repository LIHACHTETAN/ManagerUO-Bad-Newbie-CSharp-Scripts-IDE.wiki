# UO.UOAMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Stampa un messaggio locale su ClassicUO con hue impostato su UO.FontColor. Adatto per notifiche di script sull'inventario, sullo stato del percorso o sul completamento della fase.

## Sintassi esatta

```text
UO.UOAMessage(text:Any) -> Unit
```

## Parametri

- `text` — Testo obbligatorio; Any viene convertito in una stringa. Per un messaggio composto, utilizzare le righe e CStr(number). Non sono disponibili opzioni di destinazione o di canale di rete; una riga vuota non indica il successo dell'operazione.

## Restituisce

Unit: non restituisce testo, indice di registro o TRUE/FALSE. La chiamata esegue l'output locale; Non viene restituita alcuna conferma sul display.

## Comportamento

- Utilizza state.FontColor dell'attuale runtime, originariamente 0x03B2. La registrazione passa attraverso l'area messaggi inferiore e il registro del client, nonché l'output IDE.
- Non invia la parola al server, non provoca una finestra pop-up, non invia un messaggio ad un altro giocatore. Il normale UO.Print ha il suo colore.
- Per il colore di un messaggio senza modificare state.FontColor, è possibile utilizzare UO.Print(text,color).

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteLegacyManualAlias

FontColor memorizza il valore numerico in state.FontColor; UOAMessage lo legge e passa il testo a bridge.Print.

L'impostazione appartiene all'attuale runtime; il risultato di entrambi i comandi Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Print

Il sovraccarico Print(color,msg) porta il colore a 16-bit hue.

Questo è l'output locale del client, non il discorso del server del personaggio.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Print`.

#### 3. PrintClientMessage

Trasmette il testo alla riga di fondo/registro standard e duplica il messaggio all'uscita IDE.

La presenza di una voce in IDE non verifica di per sé l'effettivo colore reso.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PrintClientMessage`.

Per un messaggio senza modificare lo stato, è possibile utilizzare UO.Print(text,color).


## Esempi

### Evidenzia l'avviso di stock

```vb
SUB Main()
    # Hue viene utilizzato dal seguente UOAMessage solo in questo script.
    UO.FontColor(0x0021)
    VAR first = UO.FindList("0x0EED", "backpack")
    IF first = "" THEN
        UO.UOAMessage("No gold in the loaded backpack")
    ELSE
        UO.UOAMessage("Gold units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x0021 — indice hue; la tonalità finale dipende dai file hues del cliente. Il messaggio è visibile localmente; non è parlato dal personaggio.

### Procedura generale di notifica del colore

```vb
SUB Main()
    Notice("Supplies checked", 0x0044)
    Notice("Restock needed", 0x0021)
END SUB

SUB Notice(text, hue)
    # hue - indice dei colori, text - messaggio locale, non parlato sul server.
    UO.FontColor(hue)
    UO.UOAMessage(text)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Notice completo accetta testo e hue. L'ultimo hue installato rimane per il prossimo UOAMessage di questo runtime. Non esiste FontColor() integrato per la lettura qui.

### Ritorna a un colore base noto

```vb
SUB Main()
    VAR baseHue = 0x03B2
    TRY
        UO.FontColor(0x0021)
        UO.UOAMessage("Check the route before moving")
    FINALLY
        # Questa è un'impostazione di base data, non una lettura del colore precedente.
        UO.FontColor(baseHue)
    END TRY
    UO.UOAMessage("Ready")
    UO.Print("Regular Print keeps its own color")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x03B2 è il valore iniziale di FontColor del nuovo runtime. Finally restituisce esattamente la base selezionata in caso di completamento normale/errore gestito; non ripristina il valore precedente sconosciuto.

---

[ru](API-UO-UOAMessage) · [en](API-UO-UOAMessage-en) · [uk](API-UO-UOAMessage-uk) · [de](API-UO-UOAMessage-de) · [fr](API-UO-UOAMessage-fr) · [it](API-UO-UOAMessage-it) · [es](API-UO-UOAMessage-es) · [zh-tw](API-UO-UOAMessage-zh-tw) · [ja](API-UO-UOAMessage-ja) · [ko](API-UO-UOAMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
