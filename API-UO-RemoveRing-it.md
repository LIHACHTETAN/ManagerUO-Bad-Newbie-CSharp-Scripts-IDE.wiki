# UO.RemoveRing

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede la rimozione di un elemento dal livello Ring.

## Sintassi esatta

```text
UO.RemoveRing() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias chiama Unequip("Ring"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.
- Il risultato del comando Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Richiede la rimozione di un elemento dal livello Ring.

ExecuteLegacyManualAlias chiama Unequip("Ring"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. Unequip

ExecuteLegacyManualAlias chiama Unequip("Ring"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.

Il risultato del comando Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Unequip`.

#### 3. Unequip

Il risultato del comando Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `Unequip`.

Il risultato del comando Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Richiede la rimozione di un elemento dal livello Ring.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede la rimozione di un elemento dal livello Ring.

    # Richiede la rimozione di un elemento dal livello Ring.
    UO.RemoveRing()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede la rimozione di un elemento dal livello Ring.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede la rimozione di un elemento dal livello Ring.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias chiama Unequip("Ring"). ConvertLayer seleziona il livello numerico,
    # bridge.Unequip richiede il trasferimento in uno zaino.

    # ExecuteLegacyManualAlias chiama Unequip("Ring"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.
    UO.Print(UO.ObjAtLayer("Ring"))
    UO.RemoveRing()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias chiama Unequip("Ring"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede la rimozione di un elemento dal livello Ring.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Il risultato del comando Unequip interno (1/0) del comando legacy viene scartato; chiamare separatamente
    # linea. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Controllo ObjAtLayer dopo
    # La chiamata legge solo lo stato locale.

    # Il risultato del comando Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.
    UO.RemoveRing()
    UO.Wait(500)
    UO.Print(UO.ObjAtLayer("Ring"))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il risultato del comando Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.

---

[ru](API-UO-RemoveRing) · [en](API-UO-RemoveRing-en) · [uk](API-UO-RemoveRing-uk) · [de](API-UO-RemoveRing-de) · [fr](API-UO-RemoveRing-fr) · [it](API-UO-RemoveRing-it) · [es](API-UO-RemoveRing-es) · [zh-tw](API-UO-RemoveRing-zh-tw) · [ja](API-UO-RemoveRing-ja) · [ko](API-UO-RemoveRing-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
