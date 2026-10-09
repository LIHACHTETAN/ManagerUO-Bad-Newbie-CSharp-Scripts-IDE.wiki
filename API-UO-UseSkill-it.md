# UO.UseSkill

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Chiede al server di utilizzare l'abilità per nome. Un solo parametro: skillName. UO.UseSkill("Hiding") sta cercando di nascondere il proprio carattere. Se l'abilità necessita di un bersaglio, selezionalo con il mirino o in anticipo con un comando separato WaitTargetObject.

## Sintassi esatta

```text
UO.UseSkill(skillName:String) -> Integer
```

## Parametri

- `skillName` — La riga richiesta è il nome inglese esatto della competenza, ad esempio "Hiding", "Anatomy" o "Meditation". Il caso non è importante; gli spazi e i caratteri di sottolineatura non vengono corretti automaticamente. Numero di abilità, serial, self, distanza, notoriety, maxZ e attesa non vengono trasferiti qui. [Tutti i nomi](Skill-Catalog).

## Restituisce

Integer: 1/TRUE - il cliente ha accettato la richiesta; 0/FALSE - nome sconosciuto o errore locale. Questo non è un successo di abilità, una crescita di abilità o un segno di azione furtiva. Per motivi furtivi leggi Hidden(). Puoi scrivere IF UO.UseSkill("Hiding") THEN o confrontare con 1/TRUE. Un argomento mancante o aggiuntivo è un errore di chiamata.

## Comportamento

- Modulo singolo: UO.UseSkill(skillName). Non ci sono parametri secondi o successivi. La ricerca, il target e l'attesa vengono eseguiti da altri comandi.
- Hiding e Meditation non richiedono la selezione di un altro oggetto. Non preparare WaitTargetObject per loro: l'esplosione rimanente potrebbe rispondere alla vista del prossimo outsider.
- Anatomy utilizza un mirino. Chiama UseSkill("Anatomy") e seleziona il personaggio con il mouse. Per una risposta automatica, esegui prima WaitTargetObject, poi UseSkill: in questo modo non perderai la risposta rapida del server.
- UseSkill non crea né cancella la coda target. Se hai preparato una risposta, cancellala CancelWaitTarget in caso di errore/timeout. Non eseguire altri scenari di avvistamento contemporaneamente.
- Poisoning, Provocation e altre abilità a più fasi richiedono l'elaborazione separata di obiettivi/strumenti aggiuntivi. Un oggetto preselezionato non completa alcuna abilità.
- Il nome nel dizionario non garantisce l'uso senza strumento. L'estrazione mineraria richiede uno strumento; gli incantesimi vengono lanciati da Cast. Le regole e il successo sono determinati dal server.
- Una richiesta accettata aggiorna TicksSkill. La squadra non si aspetta furtività, effetti, aumento delle abilità o consumo della coda.

### Funzioni interne: sequenza di esecuzione

L'implementazione di questo motore è descritta di seguito. I nomi dei metodi interni non sono comandi BASIC aggiuntivi.

#### 1. ConvertSkillName

Cerca un nome senza distinzione tra maiuscole e minuscole nel dizionario integrato.

Non converte il numero in titolo.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSkillName`.

#### 2. UseSkillCore

Risolve il nome, chiama bridge e aggiorna TicksSkill all'accettazione.

Non cerca un carattere e non cambia target.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `UseSkillCore`.

#### 3. UseSkill

Controlla la connessione e passa la richiesta GameActions.UseSkill allo stream del gioco.

L'accettazione non dimostra il successo sul server.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `UseSkill`.

Di seguito sono riportati gli scenari autonomi. UseSkill riceve sempre solo il nome.


## Esempi

### Nascondi tramite Hiding

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() OrElse UO.Hidden() THEN
        RETURN
    END IF
    IF NOT UO.UseSkill("Hiding") THEN
        UO.Print("Hiding request rejected")
        RETURN
    END IF
    # Una pausa di esempio, non un parametro di abilità.
    WAIT(1000)
    IF UO.Hidden() THEN
        UO.Print("Character is hidden")
    ELSE
        UO.Print("Not hidden yet; check the game journal")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Hiding è l'unico argomento. WAIT(1000) dà tempo per una risposta; Hidden legge il flag ricevuto. Ritornare 1 da UseSkill non significa che sei scappato.

### Anatomy con un bersaglio preparato separatamente

```vb
SUB Main()
    # Innanzitutto, seleziona il personaggio desiderato utilizzando il mirino del gioco.
    VAR mobile = ASC(UO.GetSerial("lasttarget"), 0)
    IF mobile <= 0 OrElse mobile >= 0x40000000 OrElse NOT UO.Exists(mobile) THEN
        RETURN
    END IF
    UO.CancelWaitTarget()
    TRY
        UO.WaitTargetObject(mobile)
        IF UO.UseSkill("Anatomy") THEN
            WAIT(1500)
        END IF
    FINALLY
        UO.CancelWaitTarget()
    END TRY
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Anatomy è l'unico parametro UseSkill; mobile si riferisce a WaitTargetObject. ASC converte la stringa hex GetSerial in un numero per il controllo dell'intervallo. 1500 - millisecondi da attendere nell'esempio. Finally cancella la coda rimanente; vedere il risultato Anatomy nel gioco.

### Meditation e monitoraggio del mana

```vb
SUB Main()
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN
    END IF
    VAR before = UO.Mana()
    IF NOT UO.UseSkill("Meditation") THEN
        UO.Print("Meditation request rejected")
        RETURN
    END IF
    # Non interferire con la meditazione con il movimento o altre attività.
    WAIT(2000)
    IF UO.Mana() > before THEN
        UO.Print("Mana increased")
    ELSE
        UO.Print("No mana increase observed yet")
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Meditation viene chiamato senza target. before immagazzina lo stesso mana, 2000 immagazzina il periodo di osservazione. La crescita del mana può avere altri motivi; Questa non è una prova di meditazione o una promessa di un tasso fisso di recupero.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-UseSkill) · [en](API-UO-UseSkill-en) · [uk](API-UO-UseSkill-uk) · [de](API-UO-UseSkill-de) · [fr](API-UO-UseSkill-fr) · [it](API-UO-UseSkill-it) · [es](API-UO-UseSkill-es) · [zh-tw](API-UO-UseSkill-zh-tw) · [ja](API-UO-UseSkill-ja) · [ko](API-UO-UseSkill-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
