# UO.EquipLastWeapon

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede il riequipaggiamento degli ultimi oggetti salvati per la mano destra e sinistra.

## Sintassi esatta

```text
UO.EquipLastWeapon() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - Non esiste alcun valore restituito.

## Comportamento

- Bridge memorizza _lastRightHand e _lastLeftHand. Uno serial destro diverso da zero viene trasmesso a Equip(OneHanded), uno sinistro diverso da zero viene trasmesso a Equip(TwoHanded). Le voci vuote vengono saltate. Queste sono due possibili richieste, non un ripristino confermato atomicamente da parte del server.

### Funzioni interne: parametri, stato e effettiva implementazione

Di seguito sono riportati i metodi C# effettivi e il ramo eseguibile di questo comando. La chiamata BASIC utilizza i parametri contrattuali sopra; I nomi C# vengono forniti per verificare l'implementazione e non sono comandi UO aggiuntivi.

#### 1. ExecuteClientApiCompatibility

Richiede il riequipaggiamento degli ultimi oggetti salvati per la mano destra e sinistra. In questa fase vengono chiamati `EquipLastWeapon`. Bridge memorizza _lastRightHand e _lastLeftHand. Uno serial destro diverso da zero viene trasmesso a Equip(OneHanded), uno sinistro diverso da zero viene trasmesso a Equip(TwoHanded). Le voci vuote vengono saltate. Queste sono due possibili richieste, non un ripristino confermato atomicamente da parte del server.

```csharp
case "equiplastweapon": bridge.EquipLastWeapon(); return InjectionValue.Unit;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. EquipLastWeapon

Il metodo `EquipLastWeapon` esegue la parte seguente dell'implementazione del client; i suoi argomenti e i rami dei risultati sono visibili nel codice sorgente.

```csharp
public void EquipLastWeapon()
        {
            if (_lastRightHand != 0) Equip((int)Layer.OneHanded, _lastRightHand);
            if (_lastLeftHand != 0) Equip((int)Layer.TwoHanded, _lastLeftHand);
        }
```

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `EquipLastWeapon`.

Risultato del comando esterno: Unit - nessun valore restituito.


## Esempi

### Ripristina l'arma

```vb
# Ripristina l'arma
#
# Richiede il riequipaggiamento degli ultimi oggetti salvati per la mano destra e sinistra.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Vengono utilizzate solo le mani bridge serial salvate.

    # Vengono utilizzate solo le mani bridge serial salvate.
    UO.EquipLastWeapon()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Vengono utilizzate solo le mani bridge serial salvate.

### Se c'è una connessione

```vb
# Se c'è una connessione
#
# Richiede il riequipaggiamento degli ultimi oggetti salvati per la mano destra e sinistra.
#
# Unit - Non esiste alcun valore restituito.

SUB Main()
    # Il test della connessione viene eseguito prima dell'invio delle richieste.

    # Il test della connessione viene eseguito prima dell'invio delle richieste.
    IF UO.Connected THEN
        UO.EquipLastWeapon()
    END IF
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il test della connessione viene eseguito prima dell'invio delle richieste.

### Procedura di recupero

```vb
# Procedura di recupero
#
# Richiede il riequipaggiamento degli ultimi oggetti salvati per la mano destra e sinistra.
#
# Unit - Non esiste alcun valore restituito.

SUB RestoreWeapons()
    # Non restituisce la conferma dell'equipaggiamento.
    UO.EquipLastWeapon()
END SUB

SUB Main()
    # Uno helper completamente dichiarato provoca il ripristino di un set di lancette.

    RestoreWeapons()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Uno helper completamente dichiarato provoca il ripristino di un set di lancette.

---

[ru](API-UO-EquipLastWeapon) · [en](API-UO-EquipLastWeapon-en) · [uk](API-UO-EquipLastWeapon-uk) · [de](API-UO-EquipLastWeapon-de) · [fr](API-UO-EquipLastWeapon-fr) · [it](API-UO-EquipLastWeapon-it) · [es](API-UO-EquipLastWeapon-es) · [zh-tw](API-UO-EquipLastWeapon-zh-tw) · [ja](API-UO-EquipLastWeapon-ja) · [ko](API-UO-EquipLastWeapon-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
