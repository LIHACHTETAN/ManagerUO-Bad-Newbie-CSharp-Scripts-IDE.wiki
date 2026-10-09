# UO.CloseClientUIWindow

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Chiude la finestra del client locale del tipo specificato per un oggetto specifico. Ad esempio, puoi rimuovere la bambola di carta del personaggio, il suo stato o la finestra dello zaino. Il comando non chiude il client di gioco e non risponde ai pulsanti del server gump.

## Sintassi esatta

```text
UO.CloseClientUIWindow(UIWindowType:Any, ID:Any) -> Unit
```

## Parametri

- `UIWindowType` — Codice finestra numerico obbligatorio: 0 - paperdoll (attrezzatura), 1 - stato del carattere, 2 - profilo, 3 - contenitore. Questo è un elenco separato di quattro codici, non graphic/type del corpo e non ID del server gump. Altri numeri non trovano la finestra.
- `ID` — Serial dell'oggetto a cui appartiene la finestra: self/serial del carattere per i tipi 0..2, backpack/serial del contenitore per il tipo 3. Accetta un numero, una stringa hex o un alias di oggetto risolvibile. Questo non è il numero della finestra nell'elenco InfoGumps. L'alias dell'oggetto sconosciuto viene convertito in 0.

## Restituisce

Unit - nessun valore. La chiamata viene scritta su una riga separata, senza VAR result = e senza IF UO.CloseClientUIWindow(...). Se non c'è una finestra aperta adatta, non succede nulla; il comando non restituisce TRUE/FALSE.

## Comportamento

- Entrambi i parametri sono obbligatori. Vengono confrontate sia la classe finestra che LocalSerial. Chiamare con (3, self) non significa zaino: lo zaino richiede backpack.
- Il bypass interessa le finestre aperte di questo tipo che non sono state ancora distrutte/serial; tutte le finestre corrispondenti vengono chiuse nel thread del gioco. Le restanti finestre rimangono aperte.
- L'interfaccia si chiude, gli oggetti non vengono rimossi dal contenitore e il personaggio non scompare dal mondo. È lecito ripetere: se la finestra è già chiusa, non c'è corrispondenza.
- Per le finestre di dialogo del server, studia [UO.CloseSimpleGump](API-UO-CloseSimpleGump-it) e [UO.NumGumpButton](API-UO-NumGumpButton-it); I codici 0..3 di questo comando non si applicano lì.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Converte il codice finestra e serial, chiama bridge.CloseClientWindow.

Restituisce Unit indipendentemente dal fatto che sia presente una finestra.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. CloseClientWindow

Nello streaming del gioco, seleziona PaperDollGump, StatusGumpBase, ProfileGump o ContainerGump con lo stesso LocalSerial.

Per ogni partita chiamare Dispose; il codice non supportato non corrisponde ad alcuna finestra.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `CloseClientWindow`.

Dalla chiamata BASIC non risulta alcun ritorno interno o numero di finestre chiuse.


## Esempi

### Metti via la tua bambola di carta

```vb
SUB Main()
    # 0 - paperdoll, self - serial del tuo personaggio.
    UO.CloseClientUIWindow(0, self)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Si chiude solo la finestra dell'equipaggiamento del tuo personaggio; il suo stato, profilo e zaino rimangono finestre separate.

### Chiudi la finestra dello zaino dopo aver lavorato con le cose

```vb
SUB Main()
    IF UO.Connected() AndAlso UO.Exists(backpack) THEN
        # 3 - contenitore. Trasferiamo ID dello zaino, non ID del personaggio.
        UO.CloseClientUIWindow(3, backpack)
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Se lo zaino non è stato aperto l'azione non cambierà nulla. Questo comando non sposta gli elementi e non restituisce un risultato.

### Rimuovi lo stato e il profilo del personaggio selezionato

```vb
SUB CloseMobilePanels(id)
    IF id = 0 OrElse NOT UO.Exists(id) THEN
        RETURN
    END IF
    # Stesso serial, ma diversi tipi di finestre.
    UO.CloseClientUIWindow(1, id)
    UO.CloseClientUIWindow(2, id)
END SUB

SUB Main()
    # Per prima cosa, seleziona un personaggio con il solito target nel gioco.
    VAR selected = ASC(UO.GetSerial("lasttarget"), 0)
    CloseMobilePanels(selected)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 1 - stato, 2 - profilo. id - serial dello mobile selezionato. ASC(text,0) qui analizza la stringa serial in un numero con uno 0 di riserva. La procedura utente non promette nulla circa la presenza di una finestra; entrambi i nominativi hanno Unit.

---

[ru](API-UO-CloseClientUIWindow) · [en](API-UO-CloseClientUIWindow-en) · [uk](API-UO-CloseClientUIWindow-uk) · [de](API-UO-CloseClientUIWindow-de) · [fr](API-UO-CloseClientUIWindow-fr) · [it](API-UO-CloseClientUIWindow-it) · [es](API-UO-CloseClientUIWindow-es) · [zh-tw](API-UO-CloseClientUIWindow-zh-tw) · [ja](API-UO-CloseClientUIWindow-ja) · [ko](API-UO-CloseClientUIWindow-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
