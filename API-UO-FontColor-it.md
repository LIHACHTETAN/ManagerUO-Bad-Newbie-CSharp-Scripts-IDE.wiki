# UO.FontColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Imposta hue del successivo UO.UOAMessage locale di questo script. Non cambia il colore del parlato del personaggio, il normale tema UO.Print, InfoFindList o IDE.

## Sintassi esatta

```text
UO.FontColor(color:Any) -> Unit
```

## Parametri

- `color` — Indice numerico obbligatorio hue 0..65535, ad esempio 0x0044. Questo non è RGB. Integer viene memorizzato all'interno e quando l'output viene convertito in ushort; -1 NON significa reset e diventa 65535. Il valore iniziale del nuovo runtime è 0x03B2. Non esiste forma senza argomento.

## Restituisce

Unit: nessun risultato, vecchio colore o segno di successo. Per ripristinare l'impostazione in un secondo momento, memorizzare lo hue selezionato in una variabile di script.

## Comportamento

- Modifica solo state.FontColor, non stampa un messaggio né invia un pacchetto di rete.
- Valido fino al successivo FontColor nello stesso runtime. Un'altra scrittura indipendente ha il proprio stato. UO.Print(text,color) imposta il colore direttamente e non legge FontColor.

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

[ru](API-UO-FontColor) · [en](API-UO-FontColor-en) · [uk](API-UO-FontColor-uk) · [de](API-UO-FontColor-de) · [fr](API-UO-FontColor-fr) · [it](API-UO-FontColor-it) · [es](API-UO-FontColor-es) · [zh-tw](API-UO-FontColor-zh-tw) · [ja](API-UO-FontColor-ja) · [ko](API-UO-FontColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
