# UO.RemoveHat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede la rimozione di un elemento dal livello Hat.

## Sintassi esatta

```text
UO.RemoveHat() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias chiama Unequip("Hat"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.
- Il risultato del comando Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Richiede la rimozione di un elemento dal livello Hat.

ExecuteLegacyManualAlias chiama Unequip("Hat"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. Unequip

ExecuteLegacyManualAlias chiama Unequip("Hat"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.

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
# Richiede la rimozione di un elemento dal livello Hat.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede la rimozione di un elemento dal livello Hat.

    # Richiede la rimozione di un elemento dal livello Hat.
    UO.RemoveHat()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede la rimozione di un elemento dal livello Hat.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede la rimozione di un elemento dal livello Hat.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias chiama Unequip("Hat"). ConvertLayer seleziona il livello numerico,
    # bridge.Unequip richiede il trasferimento in uno zaino.

    # ExecuteLegacyManualAlias chiama Unequip("Hat"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.
    UO.Print(UO.ObjAtLayer("Hat"))
    UO.RemoveHat()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias chiama Unequip("Hat"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede la rimozione di un elemento dal livello Hat.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Il risultato del comando Unequip interno (1/0) del comando legacy viene scartato; chiamare separatamente
    # linea. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Controllo ObjAtLayer dopo
    # La chiamata legge solo lo stato locale.

    # Il risultato del comando Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.
    UO.RemoveHat()
    UO.Wait(500)
    UO.Print(UO.ObjAtLayer("Hat"))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il risultato del comando Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.

---

[ru](API-UO-RemoveHat) · [en](API-UO-RemoveHat-en) · [uk](API-UO-RemoveHat-uk) · [de](API-UO-RemoveHat-de) · [fr](API-UO-RemoveHat-fr) · [it](API-UO-RemoveHat-it) · [es](API-UO-RemoveHat-es) · [zh-tw](API-UO-RemoveHat-zh-tw) · [ja](API-UO-RemoveHat-ja) · [ko](API-UO-RemoveHat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
