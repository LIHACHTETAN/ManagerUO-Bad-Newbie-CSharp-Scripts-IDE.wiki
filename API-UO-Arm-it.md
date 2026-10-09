# UO.Arm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Ripristina un insieme nominato di arma e scudo.

## Sintassi esatta

```text
UO.Arm(name:String) -> Unit
```

## Parametri

- `name` — Nome String, ad esempio "travel" o "battle", senza distinzione maiuscole. Archivi abiti/armi separati. Non ID o file. Solo SetDress senza nome salva il completo separato per DressSavedSet/EquipDressSet.

## Restituisce

Unit: nessun valore. Chiamata separata, senza assegnazione o confronto con TRUE. Salvataggio/eliminazione modifica il record, non gli oggetti indossati.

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

Ripristina un insieme nominato di arma e scudo.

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
# Ripristina un insieme nominato di arma e scudo.
#
# Unit: nessun valore. Chiamata separata, senza assegnazione o confronto con TRUE.
# Salvataggio/eliminazione modifica il record, non gli oggetti indossati.

SUB Main()
    # Salvare prima nello stesso runtime. Salvare prima di ogni ripristino sovrascriverebbe il
    # bersaglio con gli oggetti attuali.

    UO.Arm("battle")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Salvare prima nello stesso runtime. Salvare prima di ogni ripristino sovrascriverebbe il bersaglio con gli oggetti attuali.

### Nomi e modalità

```vb
# Nomi e modalità
#
# Ripristina un insieme nominato di arma e scudo.
#
# Unit: nessun valore. Chiamata separata, senza assegnazione o confronto con TRUE.
# Salvataggio/eliminazione modifica il record, non gli oggetti indossati.

SUB Main()
    # equipfordress non zero: pickup/equip; 350: DressSpeed in ms. Impostazioni conservate. Decide
    # il server.

    UO.Set("equipfordress", 1)
    UO.DressSpeed(350)
    UO.Arm("battle")
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- equipfordress non zero: pickup/equip; 350: DressSpeed in ms. Impostazioni conservate. Decide il server.

### Funzione completa

```vb
# Funzione completa
#
# Ripristina un insieme nominato di arma e scudo.
#
# Unit: nessun valore. Chiamata separata, senza assegnazione o confronto con TRUE.
# Salvataggio/eliminazione modifica il record, non gli oggetti indossati.

SUB Main()
    # lasttarget deve appartenere al completo salvato. Slot 3: scarpe, 1: mano destra. AwaitSlot
    # verifica fino a 20 volte ogni 100 ms, senza ripetere richieste. Conferma solo questo oggetto.

    VAR expected = ASC(UO.GetSerial("lasttarget"), 0)
    IF expected = 0 THEN
        RETURN 0
    END IF
    UO.Arm("battle")
    RETURN AwaitSlot(1, expected)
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

[ru](API-UO-Arm) · [en](API-UO-Arm-en) · [uk](API-UO-Arm-uk) · [de](API-UO-Arm-de) · [fr](API-UO-Arm-fr) · [it](API-UO-Arm-it) · [es](API-UO-Arm-es) · [zh-tw](API-UO-Arm-zh-tw) · [ja](API-UO-Arm-ja) · [ko](API-UO-Arm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
