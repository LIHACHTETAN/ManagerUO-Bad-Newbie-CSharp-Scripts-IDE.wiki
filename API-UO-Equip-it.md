# UO.Equip

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Equipaggia l’oggetto scelto nello strato indicato del personaggio.

## Sintassi esatta

```text
UO.Equip(Layer:Any, ObjID:Any) -> Any
UO.Equip(layer:String, id:Integer) -> Integer
UO.Equip(layer:String, id:String) -> Integer
```

## Parametri

- `layer` — Numero dello strato: 1 mano destra, 2 sinistra. Equip/Unequip accettano anche nomi come "Rhand"; WearItem usa numeri. Deve corrispondere allo strato indossabile, non al graphic o ID.
- `Layer` — Numero dello strato: 1 mano destra, 2 sinistra. Equip/Unequip accettano anche nomi come "Rhand"; WearItem usa numeri. Deve corrispondere allo strato indossabile, non al graphic o ID.
- `id` — ID dell’oggetto caricato: intero, stringa esadecimale, "lasttarget" o nome AddObject. Non type. L’esempio cerca il graphic 0x0F5E e usa l’ID trovato.
- `ObjID` — ID dell’oggetto caricato: intero, stringa esadecimale, "lasttarget" o nome AddObject. Non type. L’esempio cerca il graphic 0x0F5E e usa l’ID trovato.

## Restituisce

Integer Boolean: 1 = TRUE indica accettazione locale; 0 = FALSE rifiuto. Non conferma del server, ID o conteggio. Il server può rifiutare in seguito; verificare l’equipaggiamento reale dopo la risposta.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Servono oggetti caricati e mano di trascinamento libera. La rimozione richiede il vero zaino di self, senza fallback GrabBag. Oggetti mancanti, distrutti o inadatti falliscono. UnequipItems non rimuove oggetti altrui. Il lotto non è una transazione atomica.
- EquipItems/UnequipItems applicano DressSpeed dopo una richiesta accettata prima dell’elemento seguente; Disarm/Undress dopo ogni strato occupato. La rimozione accettata rispetta anche DropDelay. Altri runtime invariati; pause minori non aggirano il server.
- Numero errato di argomenti, strato sconosciuto o valore non convertibile possono generare un errore di script anziché 0. Le istantanee contengono solo dati caricati. ChangeAndConfirm usa layer=1 per la mano destra; per altri oggetti passare lo strato reale.
- [UO.EquipItems](API-UO-EquipItems-it) · [UO.UnequipItems](API-UO-UnequipItems-it) · [UO.DressSpeed](API-UO-DressSpeed-it) · [UO.DropDelay](API-UO-DropDelay-it) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-it)

### Funzioni interne: dalla chiamata al risultato

Il runtime risolve gli ID e chiama il bridge. Oggetto, strato, proprietario e invio sono verificati nel thread di gioco. EquipItem legge ItemData.Layer; GetLayer resta lo strato corrente. UnequipExpected verifica il serial esatto di self e lo zaino. PickUp fallito non deve depositare un altro oggetto tenuto.

#### 1. Equip

Equipaggia l’oggetto scelto nello strato indicato del personaggio.

Integer Boolean: 1 = TRUE indica accettazione locale; 0 = FALSE rifiuto. Non conferma del server, ID o conteggio. Il server può rifiutare in seguito; verificare l’equipaggiamento reale dopo la risposta.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Equip`.

#### 2. TryEquipItem

Il runtime risolve gli ID e chiama il bridge. Oggetto, strato, proprietario e invio sono verificati nel thread di gioco. EquipItem legge ItemData.Layer; GetLayer resta lo strato corrente. UnequipExpected verifica il serial esatto di self e lo zaino. PickUp fallito non deve depositare un altro oggetto tenuto.

Integer Boolean: 1 = TRUE indica accettazione locale; 0 = FALSE rifiuto. Non conferma del server, ID o conteggio. Il server può rifiutare in seguito; verificare l’equipaggiamento reale dopo la risposta.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `TryEquipItem`.

#### 3. PickUp

Qui PickUp riceve la quantità completa, controlla mano, stato del personaggio e oggetto, quindi invia la richiesta. Il percorso generale del mouse può anche aprire la finestra di divisione della pila.

C# bool: true indica accettazione locale (il percorso mouse può aprire la divisione), false indica rifiuto; non è una conferma del server.

Sorgente del progetto: `src/ClassicUO.Client/Game/GameActions.cs`; funzione `PickUp`.

#### 4. Equip

Equip verifica l’oggetto indossabile tenuto, invia la richiesta e imposta ItemHold.Dropped. TryEquipItem legge il flag per produrre il risultato UO.

C# void: nessun valore restituito.

Sorgente del progetto: `src/ClassicUO.Client/Game/GameActions.cs`; funzione `Equip`.




## Esempi

### Equip — Un oggetto o strato

```vb
# Equip — Un oggetto o strato
#
# Equipaggia l’oggetto scelto nello strato indicato del personaggio.
#
# Integer Boolean: 1 = TRUE indica accettazione locale; 0 = FALSE rifiuto. Non conferma del
# server, ID o conteggio. Il server può rifiutare in seguito; verificare l’equipaggiamento reale
# dopo la risposta.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # Selezionare prima un oggetto adatto: lasttarget è il suo ID. Lo strato 1 di Equip/WearItem
    # richiede un’arma della mano destra. Unequip(1) libera quella mano; Disarm/Undress usano strati
    # fissi. Nessun tentativo automatico dopo un rifiuto.

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN UO.Equip(1, item)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Selezionare prima un oggetto adatto: lasttarget è il suo ID. Lo strato 1 di Equip/WearItem richiede un’arma della mano destra. Unequip(1) libera quella mano; Disarm/Undress usano strati fissi. Nessun tentativo automatico dopo un rifiuto.

### Equip — Due oggetti e ID salvati

```vb
# Equip — Due oggetti e ID salvati
#
# Equipaggia l’oggetto scelto nello strato indicato del personaggio.
#
# Integer Boolean: 1 = TRUE indica accettazione locale; 0 = FALSE rifiuto. Non conferma del
# server, ID o conteggio. Il server può rifiutare in seguito; verificare l’equipaggiamento reale
# dopo la risposta.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # 0x0F5E è una spada di esempio, 0x1B76 uno scudo. FindType cerca oggetti caricati nello zaino;
    # ASC converte l’ID esadecimale. La rimozione legge gli strati attuali. Se manca un oggetto
    # necessario, il caso termina. L’array contiene due ID, ogni oggetto viene spostato intero.

    VAR first = ASC(UO.FindType(0x0F5E, -1, "backpack"), 0)
    VAR second = ASC(UO.FindType(0x1B76, -1, "backpack"), 0)
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    VAR firstOk = UO.Equip(1, first)
    VAR secondOk = UO.Equip(2, second)
    RETURN firstOk AndAlso secondOk
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x0F5E è una spada di esempio, 0x1B76 uno scudo. FindType cerca oggetti caricati nello zaino; ASC converte l’ID esadecimale. La rimozione legge gli strati attuali. Se manca un oggetto necessario, il caso termina. L’array contiene due ID, ogni oggetto viene spostato intero.

### Equip — Funzione completa con attesa limitata

```vb
# Equip — Funzione completa con attesa limitata
#
# Equipaggia l’oggetto scelto nello strato indicato del personaggio.
#
# Integer Boolean: 1 = TRUE indica accettazione locale; 0 = FALSE rifiuto. Non conferma del
# server, ID o conteggio. Il server può rifiutare in seguito; verificare l’equipaggiamento reale
# dopo la risposta.
#
# Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE
# THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo
# richiamo può ripetere l’azione o leggere uno stato cambiato.

SUB Main()
    # ChangeAndConfirm chiama una volta, poi controlla fino a 20 volte con pause di 100 ms. 1: stato
    # desiderato osservato; 0: rifiuto o timeout. Risultato dell’helper, non nuova funzione nativa.
    # Anche la chiamata dell’azione può richiedere tempo.

    VAR item = ASC(UO.GetSerial("lasttarget"), 0)
    IF item = 0 THEN
        RETURN 0
    END IF
    RETURN ChangeAndConfirm(1, item)
END SUB

FUNCTION ChangeAndConfirm(layer, item)
    IF item = 0 THEN
        RETURN 0
    END IF
    IF NOT UO.Equip(layer, item) THEN
        RETURN 0
    END IF
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = item THEN
            RETURN 1
        END IF
        UO.Wait(100)
    NEXT
    RETURN 0
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- ChangeAndConfirm chiama una volta, poi controlla fino a 20 volte con pause di 100 ms. 1: stato desiderato osservato; 0: rifiuto o timeout. Risultato dell’helper, non nuova funzione nativa. Anche la chiamata dell’azione può richiedere tempo.

---

[ru](API-UO-Equip) · [en](API-UO-Equip-en) · [uk](API-UO-Equip-uk) · [de](API-UO-Equip-de) · [fr](API-UO-Equip-fr) · [it](API-UO-Equip-it) · [es](API-UO-Equip-es) · [zh-tw](API-UO-Equip-zh-tw) · [ja](API-UO-Equip-ja) · [ko](API-UO-Equip-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
