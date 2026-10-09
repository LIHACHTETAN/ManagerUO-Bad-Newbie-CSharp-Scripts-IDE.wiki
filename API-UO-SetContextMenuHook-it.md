# UO.SetContextMenuHook

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Registra una selezione una tantum di una voce del menu contestuale.

## Sintassi esatta

```text
UO.SetContextMenuHook(MenuID:Any, EntryNumber:Any) -> Unit
```

## Parametri

- `MenuID` — Oggetto di menu Serial, convertito in uint; 0 si adatta a qualsiasi serial. Questo non è server gump ID.
- `EntryNumber` — Indice dell’elemento da zero; un valore negativo disattiva il hook contestuale in attesa. 0..GetArrayLength(UO.GetContextMenu())-1.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- Bridge trasmette i dati a _manager.SetContextMenuHook, dove viene memorizzato _contextMenuSerial/_contextMenuEntry. L'handler ProcessMenuHooks è in attesa di uno context menu corrispondente esistente.
- Se SelectYokoItem ha esito positivo, i campi vengono cancellati in 0/-1. Il menu non è richiesto da questo setter: utilizzare solo RequestContextMenu. La chiamata stessa non blocca né conferma l'azione del server.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. ExecuteClientApiCompatibility

Registra una selezione una tantum di una voce del menu contestuale.

Bridge trasmette i dati a _manager.SetContextMenuHook, dove viene memorizzato _contextMenuSerial/_contextMenuEntry. L'handler ProcessMenuHooks è in attesa di uno context menu corrispondente esistente.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `ExecuteClientApiCompatibility`.

#### 2. SetContextMenuHook

Bridge trasmette i dati a _manager.SetContextMenuHook, dove viene memorizzato _contextMenuSerial/_contextMenuEntry. L'handler ProcessMenuHooks è in attesa di uno context menu corrispondente esistente.

Se SelectYokoItem ha esito positivo, i campi vengono cancellati in 0/-1. Il menu non è richiesto da questo setter: utilizzare solo RequestContextMenu. La chiamata stessa non blocca né conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetContextMenuHook`.

#### 3. SetContextMenuHook

Se SelectYokoItem ha esito positivo, i campi vengono cancellati in 0/-1. Il menu non è richiesto da questo setter: utilizzare solo RequestContextMenu. La chiamata stessa non blocca né conferma l'azione del server.

Se SelectYokoItem ha esito positivo, i campi vengono cancellati in 0/-1. Il menu non è richiesto da questo setter: utilizzare solo RequestContextMenu. La chiamata stessa non blocca né conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; funzione `SetContextMenuHook`.

#### 4. ProcessMenuHooks

Se SelectYokoItem ha esito positivo, i campi vengono cancellati in 0/-1. Il menu non è richiesto da questo setter: utilizzare solo RequestContextMenu. La chiamata stessa non blocca né conferma l'azione del server.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; funzione `ProcessMenuHooks`.

Se SelectYokoItem ha esito positivo, i campi vengono cancellati in 0/-1. Il menu non è richiesto da questo setter: utilizzare solo RequestContextMenu. La chiamata stessa non blocca né conferma l'azione del server.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Registra una selezione una tantum di una voce del menu contestuale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Registra una selezione una tantum di una voce del menu contestuale.

    # Registra una selezione una tantum di una voce del menu contestuale.
    UO.SetContextMenuHook(0, 0)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Registra una selezione una tantum di una voce del menu contestuale.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Registra una selezione una tantum di una voce del menu contestuale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Bridge trasmette i dati a _manager.SetContextMenuHook, dove vengono memorizzati
    # _contextMenuSerial/_contextMenuEntry. Il gestore ProcessMenuHooks è in attesa di una corrispondenza esistente
    # context menu.

    # Bridge trasmette i dati a _manager.SetContextMenuHook, dove viene memorizzato _contextMenuSerial/_contextMenuEntry. L'handler ProcessMenuHooks è in attesa di uno context menu corrispondente esistente.
    Dim id = UO.GetSerial("lasttarget")
    UO.SetContextMenuHook(UO.Hex2Int(id), 0)
    UO.RequestContextMenu(id)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Bridge trasmette i dati a _manager.SetContextMenuHook, dove viene memorizzato _contextMenuSerial/_contextMenuEntry. L'handler ProcessMenuHooks è in attesa di uno context menu corrispondente esistente.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Registra una selezione una tantum di una voce del menu contestuale.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Se SelectYokoItem ha esito positivo, i campi vengono cancellati in 0/-1. Il menu non è richiesto da questo setter:
    # utilizzare RequestContextMenu separatamente. La chiamata in sé non blocca né conferma il server
    # azione.

    # Se SelectYokoItem ha esito positivo, i campi vengono cancellati in 0/-1. Il menu non è richiesto da questo setter: utilizzare solo RequestContextMenu. La chiamata stessa non blocca né conferma l'azione del server.
    UO.SetContextMenuHook(0, -1)
    UO.Print(UO.GetContextMenu())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Se SelectYokoItem ha esito positivo, i campi vengono cancellati in 0/-1. Il menu non è richiesto da questo setter: utilizzare solo RequestContextMenu. La chiamata stessa non blocca né conferma l'azione del server.

---

[ru](API-UO-SetContextMenuHook) · [en](API-UO-SetContextMenuHook-en) · [uk](API-UO-SetContextMenuHook-uk) · [de](API-UO-SetContextMenuHook-de) · [fr](API-UO-SetContextMenuHook-fr) · [it](API-UO-SetContextMenuHook-it) · [es](API-UO-SetContextMenuHook-es) · [zh-tw](API-UO-SetContextMenuHook-zh-tw) · [ja](API-UO-SetContextMenuHook-ja) · [ko](API-UO-SetContextMenuHook-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
