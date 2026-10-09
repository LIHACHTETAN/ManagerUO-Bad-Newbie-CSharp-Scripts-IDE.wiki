# UO.Disarm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Libera gli strati delle mani 1 e 2 per armi e scudo, lasciando gli abiti.

## Sintassi esatta

```text
UO.Disarm() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer Boolean: 1 = TRUE indica accettazione locale; 0 = FALSE rifiuto. Non conferma del server, ID o conteggio. Il server può rifiutare in seguito; verificare l’equipaggiamento reale dopo la risposta.

Risultato logico: 1 = TRUE, 0 = FALSE. Dopo VAR result = comando(...), usare IF result = TRUE THEN o IF result = 1 THEN; per il risultato negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE senza virgolette. Chiamare una sola volta e salvare il risultato: un nuovo richiamo può ripetere l’azione o leggere uno stato cambiato.

## Comportamento

- Servono oggetti caricati e mano di trascinamento libera. La rimozione richiede il vero zaino di self, senza fallback GrabBag. Oggetti mancanti, distrutti o inadatti falliscono. UnequipItems non rimuove oggetti altrui. Il lotto non è una transazione atomica.
- EquipItems/UnequipItems applicano DressSpeed dopo una richiesta accettata prima dell’elemento seguente; Disarm/Undress dopo ogni strato occupato. La rimozione accettata rispetta anche DropDelay. Altri runtime invariati; pause minori non aggirano il server.
- Numero errato di argomenti, strato sconosciuto o valore non convertibile possono generare un errore di script anziché 0. Le istantanee contengono solo dati caricati. ChangeAndConfirm usa layer=1 per la mano destra; per altri oggetti passare lo strato reale.
- Per un array, 1 significa tutte le operazioni accettate; qualsiasi rifiuto produce 0. Gli altri elementi sono comunque elaborati, senza annullamento. Array vuoto: 1 senza azioni. Disarm/Undress danno 1 anche con strati già vuoti; fallimento parziale: 0.
- [UO.EquipItems](API-UO-EquipItems-it) · [UO.UnequipItems](API-UO-UnequipItems-it) · [UO.DressSpeed](API-UO-DressSpeed-it) · [UO.DropDelay](API-UO-DropDelay-it) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-it)

### Funzioni interne: dalla chiamata al risultato

Il runtime risolve gli ID e chiama il bridge. Oggetto, strato, proprietario e invio sono verificati nel thread di gioco. EquipItem legge ItemData.Layer; GetLayer resta lo strato corrente. UnequipExpected verifica il serial esatto di self e lo zaino. PickUp fallito non deve depositare un altro oggetto tenuto.

#### 1. Unequip

Libera gli strati delle mani 1 e 2 per armi e scudo, lasciando gli abiti.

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

### Disarm — Un oggetto o strato

```vb
# Disarm — Un oggetto o strato
#
# Libera gli strati delle mani 1 e 2 per armi e scudo, lasciando gli abiti.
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

    RETURN UO.Disarm()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Selezionare prima un oggetto adatto: lasttarget è il suo ID. Lo strato 1 di Equip/WearItem richiede un’arma della mano destra. Unequip(1) libera quella mano; Disarm/Undress usano strati fissi. Nessun tentativo automatico dopo un rifiuto.

### Disarm — Due oggetti e ID salvati

```vb
# Disarm — Due oggetti e ID salvati
#
# Libera gli strati delle mani 1 e 2 per armi e scudo, lasciando gli abiti.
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

    VAR first = UO.ObjAtLayerEx(1, UO.Self())
    VAR second = UO.ObjAtLayerEx(2, UO.Self())
    IF first = 0 OrElse second = 0 THEN
        RETURN 0
    END IF
    UO.AddObject("saved_first", first)
    UO.AddObject("saved_second", second)
    RETURN UO.Disarm()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- 0x0F5E è una spada di esempio, 0x1B76 uno scudo. FindType cerca oggetti caricati nello zaino; ASC converte l’ID esadecimale. La rimozione legge gli strati attuali. Se manca un oggetto necessario, il caso termina. L’array contiene due ID, ogni oggetto viene spostato intero.

### Disarm — Funzione completa con attesa limitata

```vb
# Disarm — Funzione completa con attesa limitata
#
# Libera gli strati delle mani 1 e 2 per armi e scudo, lasciando gli abiti.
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

    RETURN ChangeAndConfirm()
END SUB

FUNCTION ChangeAndConfirm()
    IF NOT UO.Disarm() THEN
        RETURN 0
    END IF
    DIM layers[1]
    layers[0] = 1
    layers[1] = 2
    FOR attempt = 1 TO 20
        VAR empty = TRUE
        FOR i = 0 TO GetArrayLength(layers) - 1
            IF UO.ObjAtLayerEx(layers[i], UO.Self()) <> 0 THEN
                empty = FALSE
            END IF
        NEXT
        IF empty THEN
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

[ru](API-UO-Disarm) · [en](API-UO-Disarm-en) · [uk](API-UO-Disarm-uk) · [de](API-UO-Disarm-de) · [fr](API-UO-Disarm-fr) · [it](API-UO-Disarm-it) · [es](API-UO-Disarm-es) · [zh-tw](API-UO-Disarm-zh-tw) · [ja](API-UO-Disarm-ja) · [ko](API-UO-Disarm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
