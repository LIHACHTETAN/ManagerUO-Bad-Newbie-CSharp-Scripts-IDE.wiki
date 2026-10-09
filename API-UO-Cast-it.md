# UO.Cast

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede l'uso di un incantesimo per nome. Esattamente un parametro: spellName, ad esempio UO.Cast("Heal"). Il bersaglio viene selezionato separatamente: con il mouse usando il mirino apparso o attraverso WaitTargetObject davanti a Cast. Accettare una richiesta non conferma un effetto positivo.

## Sintassi esatta

```text
UO.Cast(spellName:String) -> Integer
```

## Parametri

- `spellName` — La riga richiesta è il nome inglese dell'incantesimo tra virgolette: "Heal", "Cure", "Greater Heal". I nomi non vengono tradotti insieme all'interfaccia. Il dizionario riconosce anche gli alias incorporati e le parole ortografiche. Il numero ID inclusa la stringa "29", target, la distanza, notoriety, maxZ e l'attesa non sono parametri di Cast. [Tutti i nomi e le scuole](Spell-Catalog).

## Restituisce

Integer: 1/TRUE - il cliente ha accettato la richiesta; 0/FALSE - il nome non è riconosciuto oppure la richiesta è stata rifiutata localmente. Puoi scrivere IF UO.Cast("Heal") THEN o confrontare con 1/TRUE. Questi non sono incantesimi ID o prove di guarigione/danno. Un argomento mancante o aggiuntivo causa un errore. Il comando non prevede la mira e il completamento dell'incantesimo.

## Comportamento

- Modulo singolo: UO.Cast(spellName). Non ci sono argomenti secondi o successivi. La ricerca di un bersaglio, la preparazione di una risposta, l'attesa e la cancellazione vengono eseguite da comandi separati.
- Per selezionare manualmente, cancella la coda CancelWaitTarget precedente, chiama Cast e fai clic sull'oggetto desiderato con il mirino. Cast stesso non cancella la coda: lo script potrebbe averlo preparato in anticipo.
- Per un target automatico, chiamare prima WaitTargetObject(serial/alias), poi Cast(name). Questo ordine ti consente di rispondere alla mira rapida del server. Per gli incantesimi senza scopo, non preparare una risposta.
- Il server determina la disponibilità, le risorse, il bersaglio valido, la portata e l'effetto dell'incantesimo. Un esito positivo non fa altro che confermare l'accettazione locale della richiesta.
- La coda preparata potrebbe rimanere incustodita in caso di guasto del server. Rimuovilo CancelWaitTarget dopo un'attesa limitata o un errore locale. Non eseguire altri script in parallelo con target.
- Una richiesta accettata aggiorna TicksSpell. Cast non attende l'animazione, la guarigione o la modifica di HP. Il catalogo ID spiega il protocollo interno, ma non sostituisce il nome nell'argomento.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. Cast

Rifiuta la designazione numerica invece del nome e chiama CastCore.

Restituisce 1/0; i parametri target non sono registrati.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `Cast`.

#### 2. ConvertSpellName

Risolve nomi/alias nei libri cliente e nel dizionario integrato.

Durante l'invio viene utilizzato ID interno.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSpellName`.

#### 3. CastCore

Chiama bridge.Cast e aggiorna TicksSpell all'accettazione.

La coda della destinazione non cambia.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `CastCore`.

#### 4. Cast

Controlla ID, connessione e morte, trasferisce CastSpell al flusso del gioco.

L'accettazione di una richiesta non ne conferma l'effetto.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Cast`.

CastAtObject di seguito è una funzione personalizzata completa. Ha i propri parametri e UO.Cast ha un solo nome al suo interno.


## Esempi

### Cure: seleziona il bersaglio con il mouse

```vb
SUB Main()
    # Cure è l'unico argomento per Cast. Dopo il lancio, seleziona il personaggio con il mirino del gioco. Controlla il guasto del server e il risultato del gioco.
    UO.CancelWaitTarget()
    IF UO.Cast("Cure") THEN
        UO.Print("Choose the character with the spell cursor")
    ELSE
        UO.Print("Cure request rejected")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Cure è l'unico argomento per Cast. Dopo il lancio, seleziona il personaggio con il mirino del gioco. Controlla il guasto del server e il risultato del gioco.

### Heal: obiettivo separato per te

```vb
SUB Main()
    UO.CancelWaitTarget()
    TRY
        # Il target viene impostato da un altro comando prima della richiesta di cast.
        UO.WaitTargetObject("self")
        IF UO.Cast("Heal") THEN
            WAIT(3000)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- self — argomento WaitTargetObject; Heal è l'unico argomento di Cast. 3000 - tre secondi per l'ambito in questo esempio, non una garanzia di completamento del trattamento. Finally elimina la risposta rimanente anche se fallisce.

### Funzionalità completa per l'alleato selezionato

```vb
SUB Main()
    # Per prima cosa, seleziona il personaggio che intendi curare.
    VAR target = ASC(UO.GetSerial("lasttarget"), 0)
    IF CastAtObject("Greater Heal", target, 4000) THEN
        UO.Print("Request sent; verify healing in the game")
    END IF
END SUB

FUNCTION CastAtObject(spellName, target, cleanupDelayMs)
    IF NOT UO.Connected() OrElse UO.Dead() OrElse target <= 0 OrElse NOT UO.Exists(target) THEN
        RETURN FALSE
    END IF
    VAR accepted = FALSE
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(target)
        accepted = UO.Cast(spellName)
        IF accepted THEN
            WAIT(cleanupDelayMs)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
    RETURN accepted
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- spellName, target, cleanupDelayMs - parametri della funzione CastAtObject, senza sovraccaricare UO.Cast. Internamente, Cast accetta solo spellName. ASC converte la stringa ID in un numero; 4000 - ritardo nello svuotamento della coda. TRUE significa accettazione della richiesta, non buon esito del trattamento.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-Cast) · [en](API-UO-Cast-en) · [uk](API-UO-Cast-uk) · [de](API-UO-Cast-de) · [fr](API-UO-Cast-fr) · [it](API-UO-Cast-it) · [es](API-UO-Cast-es) · [zh-tw](API-UO-Cast-zh-tw) · [ja](API-UO-Cast-ja) · [ko](API-UO-Cast-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
