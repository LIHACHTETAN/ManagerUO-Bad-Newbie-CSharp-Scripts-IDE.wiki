# UO.Unequip

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Sposta il proprio oggetto dallo strato indicato nello zaino.

## Sintassi esatta

```text
UO.Unequip(Layer:Any) -> Any
UO.Unequip(layer:String) -> Integer
```

## Parametri

- `layer` — Numero dello strato: 1 mano destra, 2 sinistra. Equip/Unequip accettano anche nomi come "Rhand"; WearItem usa numeri. Deve corrispondere allo strato indossabile, non al graphic o ID.
- `Layer` — Numero dello strato: 1 mano destra, 2 sinistra. Equip/Unequip accettano anche nomi come "Rhand"; WearItem usa numeri. Deve corrispondere allo strato indossabile, non al graphic o ID.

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

#### 1. Unequip

Sposta il proprio oggetto dallo strato indicato nello zaino.

Integer Boolean: 1 = TRUE indica accettazione locale; 0 = FALSE rifiuto. Non conferma del server, ID o conteggio. Il server può rifiutare in seguito; verificare l’equipaggiamento reale dopo la risposta.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Unequip`.

#### 2. UnequipExpected

Il runtime risolve gli ID e chiama il bridge. Oggetto, strato, proprietario e invio sono verificati nel thread di gioco. EquipItem legge ItemData.Layer; GetLayer resta lo strato corrente. UnequipExpected verifica il serial esatto di self e lo zaino. PickUp fallito non deve depositare un altro oggetto tenuto.

Integer Boolean: 1 = TRUE indica accettazione locale; 0 = FALSE rifiuto. Non conferma del server, ID o conteggio. Il server può rifiutare in seguito; verificare l’equipaggiamento reale dopo la risposta.

Sorgente del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `UnequipExpected`.

#### 3. PickUp

Qui PickUp riceve la quantità completa, controlla mano, stato del personaggio e oggetto, quindi invia la richiesta. Il percorso generale del mouse può anche aprire la finestra di divisione della pila.

C# bool: true indica accettazione locale (il percorso mouse può aprire la divisione), false indica rifiuto; non è una conferma del server.

Sorgente del progetto: `src/ClassicUO.Client/Game/GameActions.cs`; funzione `PickUp`.

#### 4. DropItem

DropItem controlla serial e destinazione, invia lo spostamento e imposta ItemHold.Dropped. TryMoveItemRequest verifica il risultato; UnequipExpected lo usa per la risposta 1/0.

C# void: nessun valore restituito.

Sorgente del progetto: `src/ClassicUO.Client/Game/GameActions.cs`; funzione `DropItem`.




## Esempi

### Unequip — Un oggetto o strato

```vb
# Unequip — Un oggetto o strato
#
# Sposta il proprio oggetto dallo strato indicato nello zaino.
#
# Integer Boolean: 1 = TRUE indica accettazione locale; 0 = FALSE rifiuto. Non conferma del
# server, ID o conteggio. Il server può rifiutare in seguito; verificare l’equipaggiamento reale
# dopo la risposta.

SUB Main()
    # Selezionare prima un oggetto adatto: lasttarget è il suo ID. Lo strato 1 di Equip/WearItem
    # richiede un’arma della mano destra. Unequip(1) libera quella mano; Disarm/Undress usano strati
    # fissi. Nessun tentativo automatico dopo un rifiuto.

    RETURN UO.Unequip(1)
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Selezionare prima un oggetto adatto: lasttarget è il suo ID. Lo strato 1 di Equip/WearItem richiede un’arma della mano destra. Unequip(1) libera quella mano; Disarm/Undress usano strati fissi. Nessun tentativo automatico dopo un rifiuto.

### Unequip — Due oggetti e ID salvati

```vb
# Unequip — Due oggetti e ID salvati
#
# Sposta il proprio oggetto dallo strato indicato nello zaino.
#
# Integer Boolean: 1 = TRUE indica accettazione locale; 0 = FALSE rifiuto. Non conferma del
# server, ID o conteggio. Il server può rifiutare in seguito; verificare l’equipaggiamento reale
# dopo la risposta.

SUB Main()
    # 0x0F5E è una spada di esempio, 0x1B76 uno scudo. FindType cerca oggetti caricati nello zaino;
    # ASC converte l’ID esadecimale. La rimozione legge gli strati attuali. Se manca un oggetto
    # necessario, il caso termina. L’array contiene due ID, ogni oggetto viene spostato intero.

    VAR first = UO.ObjAtLayerEx(1, UO.Self())
    VAR second = UO.ObjAtLayerEx(2, UO.Self())
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    VAR firstOk = UO.Unequip(1)
    VAR secondOk = UO.Unequip(2)
    RETURN firstOk AndAlso secondOk
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x0F5E è una spada di esempio, 0x1B76 uno scudo. FindType cerca oggetti caricati nello zaino; ASC converte l’ID esadecimale. La rimozione legge gli strati attuali. Se manca un oggetto necessario, il caso termina. L’array contiene due ID, ogni oggetto viene spostato intero.

### Unequip — Funzione completa con attesa limitata

```vb
# Unequip — Funzione completa con attesa limitata
#
# Sposta il proprio oggetto dallo strato indicato nello zaino.
#
# Integer Boolean: 1 = TRUE indica accettazione locale; 0 = FALSE rifiuto. Non conferma del
# server, ID o conteggio. Il server può rifiutare in seguito; verificare l’equipaggiamento reale
# dopo la risposta.

SUB Main()
    # ChangeAndConfirm chiama una volta, poi controlla fino a 20 volte con pause di 100 ms. 1: stato
    # desiderato osservato; 0: rifiuto o timeout. Risultato dell’helper, non nuova funzione nativa.
    # Anche la chiamata dell’azione può richiedere tempo.

    VAR item = UO.ObjAtLayerEx(1, UO.Self())
    RETURN ChangeAndConfirm(1, item)
END SUB

FUNCTION ChangeAndConfirm(layer, item)
    IF item = 0 THEN
        RETURN 0
    END IF
    IF UO.ObjAtLayerEx(layer, UO.Self()) <> item THEN
        RETURN 0
    END IF
    IF NOT UO.Unequip(layer) THEN
        RETURN 0
    END IF
    FOR attempt = 1 TO 20
        IF UO.ObjAtLayerEx(layer, UO.Self()) = 0 THEN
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

[ru](API-UO-Unequip) · [en](API-UO-Unequip-en) · [uk](API-UO-Unequip-uk) · [de](API-UO-Unequip-de) · [fr](API-UO-Unequip-fr) · [it](API-UO-Unequip-it) · [es](API-UO-Unequip-es) · [zh-tw](API-UO-Unequip-zh-tw) · [ja](API-UO-Unequip-ja) · [ko](API-UO-Unequip-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
