# UO.DressSavedSet

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Ripristina il completo salvato con UO.SetDress() senza nome.

## Sintassi esatta

```text
UO.DressSavedSet() -> Any
```

## Parametri

Nessun parametro.

## Restituisce

Integer Boolean effettivo: 1 = TRUE, richieste accettate localmente o slot già corretti; 0 = FALSE, record assente, disconnessione o rifiuto. Any consente questo Integer. Non ID, quantità o conferma del server.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Abiti: 3,4,5,6,7,8,10,12,13,14,17,18,19,20,22,23,24; armi: 1 e 2. Esclusi capelli, barba, zaino, cavalcatura e banca.
- Salva serial degli oggetti caricati e indossati da self. Lo stesso nome sovrascrive. Gli slot salvati vuoti vengono svuotati nello zaino al ripristino; un completo vuoto rimuove i suoi oggetti.
- Il completo appartiene allo stato runtime. Nessun file creato o trasferimento garantito ad altro profilo/runtime. Persistenza generale del client separata.
- ID già uguali saltati senza use/pickup. Nessuna sostituzione per type simile. Gli errori non annullano azioni precedenti e gli altri tentativi continuano. Richiede connessione, oggetti caricati e vero zaino per rimuovere.
- UO.Set("equipfordress", 0): uso oggetto, modalità iniziale; non zero: pickup/equip. Entrambe verificano lo slot indossabile. Nessun uso ripetuto per oggetti già indossati. DressSpeed dopo accettazione, DropDelay aggiuntivo per rimuovere.
- Dress/Arm restituiscono Unit anche dopo rifiuto. Il messaggio non conferma il server; controllare gli slot con attesa limitata.
- [UO.SetDress](API-UO-SetDress-it) · [UO.Dress](API-UO-Dress-it) · [UO.DressSavedSet](API-UO-DressSavedSet-it) · [UO.SetArm](API-UO-SetArm-it) · [UO.Arm](API-UO-Arm-it) · [UO.DressSpeed](API-UO-DressSpeed-it)

### Funzioni interne: dalla chiamata al risultato

SetEquip legge GetEquips e salva un’istantanea. Equip confronta slot, usa EquipSavedItem o UnequipItem esatto e combina i rifiuti. Invio non equivale a conferma server.

#### 1. Equip

Ripristina il completo salvato con UO.SetDress() senza nome.

Integer Boolean effettivo: 1 = TRUE, richieste accettate localmente o slot già corretti; 0 = FALSE, record assente, disconnessione o rifiuto. Any consente questo Integer. Non ID, quantità o conferma del server.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Equip`.

#### 2. EquipSavedItem

UO.Set("equipfordress", 0): uso oggetto, modalità iniziale; non zero: pickup/equip. Entrambe verificano lo slot indossabile. Nessun uso ripetuto per oggetti già indossati. DressSpeed dopo accettazione, DropDelay aggiuntivo per rimuovere.

Integer Boolean: 1 = TRUE indica accettazione locale; 0 = FALSE rifiuto. Non conferma del server, ID o conteggio. Il server può rifiutare in seguito; verificare l’equipaggiamento reale dopo la risposta.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `EquipSavedItem`.

#### 3. UnequipItem

ID già uguali saltati senza use/pickup. Nessuna sostituzione per type simile. Gli errori non annullano azioni precedenti e gli altri tentativi continuano. Richiede connessione, oggetti caricati e vero zaino per rimuovere.

Integer Boolean: 1 = TRUE indica accettazione locale; 0 = FALSE rifiuto. Non conferma del server, ID o conteggio. Il server può rifiutare in seguito; verificare l’equipaggiamento reale dopo la risposta.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UnequipItem`.




## Esempi

### Uso diretto

```vb
# Uso diretto
#
# Ripristina il completo salvato con UO.SetDress() senza nome.
#
# Integer Boolean effettivo: 1 = TRUE, richieste accettate localmente o slot già corretti; 0 =
# FALSE, record assente, disconnessione o rifiuto. Any consente questo Integer. Non ID, quantità
# o conferma del server.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # Salvare prima nello stesso runtime. Salvare prima di ogni ripristino sovrascriverebbe il
    # bersaglio con gli oggetti attuali.

    RETURN UO.DressSavedSet()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Salvare prima nello stesso runtime. Salvare prima di ogni ripristino sovrascriverebbe il bersaglio con gli oggetti attuali.

### Nomi e modalità

```vb
# Nomi e modalità
#
# Ripristina il completo salvato con UO.SetDress() senza nome.
#
# Integer Boolean effettivo: 1 = TRUE, richieste accettate localmente o slot già corretti; 0 =
# FALSE, record assente, disconnessione o rifiuto. Any consente questo Integer. Non ID, quantità
# o conferma del server.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # equipfordress non zero: pickup/equip; 350: DressSpeed in ms. Impostazioni conservate. Decide
    # il server.

    UO.Set("equipfordress", 1)
    UO.DressSpeed(350)
    RETURN UO.DressSavedSet()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- equipfordress non zero: pickup/equip; 350: DressSpeed in ms. Impostazioni conservate. Decide il server.

### Funzione completa

```vb
# Funzione completa
#
# Ripristina il completo salvato con UO.SetDress() senza nome.
#
# Integer Boolean effettivo: 1 = TRUE, richieste accettate localmente o slot già corretti; 0 =
# FALSE, record assente, disconnessione o rifiuto. Any consente questo Integer. Non ID, quantità
# o conferma del server.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # lasttarget deve appartenere al completo salvato. Slot 3: scarpe, 1: mano destra. AwaitSlot
    # verifica fino a 20 volte ogni 100 ms, senza ripetere richieste. Conferma solo questo oggetto.

    VAR expected = ASC(UO.GetSerial("lasttarget"), 0)
    IF expected = 0 THEN
        RETURN 0
    END IF
    IF NOT UO.DressSavedSet() THEN
        RETURN 0
    END IF
    RETURN AwaitSlot(3, expected)
END SUB

FUNCTION AwaitSlot(layer, expected)
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = expected THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- lasttarget deve appartenere al completo salvato. Slot 3: scarpe, 1: mano destra. AwaitSlot verifica fino a 20 volte ogni 100 ms, senza ripetere richieste. Conferma solo questo oggetto.

---

[ru](API-UO-DressSavedSet) · [en](API-UO-DressSavedSet-en) · [uk](API-UO-DressSavedSet-uk) · [de](API-UO-DressSavedSet-de) · [fr](API-UO-DressSavedSet-fr) · [it](API-UO-DressSavedSet-it) · [es](API-UO-DressSavedSet-es) · [zh-tw](API-UO-DressSavedSet-zh-tw) · [ja](API-UO-DressSavedSet-ja) · [ko](API-UO-DressSavedSet-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
