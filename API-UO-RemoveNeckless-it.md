# UO.RemoveNeckless

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Richiede la rimozione di un elemento dal livello Neck.

## Sintassi esatta

```text
UO.RemoveNeckless() -> Unit
```

## Parametri

Nessun parametro.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- ExecuteLegacyManualAlias chiama Unequip("Neck"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.
- Il risultato del comando Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteLegacyManualAlias

Richiede la rimozione di un elemento dal livello Neck.

ExecuteLegacyManualAlias chiama Unequip("Neck"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteLegacyManualAlias`.

#### 2. Unequip

ExecuteLegacyManualAlias chiama Unequip("Neck"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.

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
# Richiede la rimozione di un elemento dal livello Neck.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Richiede la rimozione di un elemento dal livello Neck.

    # Richiede la rimozione di un elemento dal livello Neck.
    UO.RemoveNeckless()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Richiede la rimozione di un elemento dal livello Neck.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Richiede la rimozione di un elemento dal livello Neck.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # ExecuteLegacyManualAlias chiama Unequip("Neck"). ConvertLayer seleziona il livello numerico,
    # bridge.Unequip richiede il trasferimento in uno zaino.

    # ExecuteLegacyManualAlias chiama Unequip("Neck"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.
    UO.Print(UO.ObjAtLayer("Neck"))
    UO.RemoveNeckless()
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- ExecuteLegacyManualAlias chiama Unequip("Neck"). ConvertLayer seleziona il livello numerico, bridge.Unequip richiede il trasferimento nello zaino.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Richiede la rimozione di un elemento dal livello Neck.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Il risultato del comando Unequip interno (1/0) del comando legacy viene scartato; chiamare separatamente
    # linea. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Controllo ObjAtLayer dopo
    # La chiamata legge solo lo stato locale.

    # Il risultato del comando Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.
    UO.RemoveNeckless()
    UO.Wait(500)
    UO.Print(UO.ObjAtLayer("Neck"))
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il risultato del comando Unequip interno (1/0) del comando legacy viene scartato; chiamare su una linea separata. In mancanza dell'oggetto/zaino la richiesta potrebbe non essere eseguita. Il controllo ObjAtLayer dopo la chiamata legge solo lo stato locale.

---

[ru](API-UO-RemoveNeckless) · [en](API-UO-RemoveNeckless-en) · [uk](API-UO-RemoveNeckless-uk) · [de](API-UO-RemoveNeckless-de) · [fr](API-UO-RemoveNeckless-fr) · [it](API-UO-RemoveNeckless-it) · [es](API-UO-RemoveNeckless-es) · [zh-tw](API-UO-RemoveNeckless-zh-tw) · [ja](API-UO-RemoveNeckless-ja) · [ko](API-UO-RemoveNeckless-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
