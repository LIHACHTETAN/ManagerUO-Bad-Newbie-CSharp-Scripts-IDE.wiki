# UO.Set

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Modifica una delle tre impostazioni legacy.

## Sintassi esatta

```text
UO.Set(name:String, value:Integer) -> Unit
UO.Set(name:String, valueStr:String) -> Unit
```

## Parametri

- `name` — Stringa senza distinzione tra maiuscole e minuscole: "finddistance", "grabdelay" o "equipfordress". Il nome sconosciuto viene silenziosamente ignorato.
- `value` — Testo Integer o decimal/0x. Per la stringa forma TryStr2Int; il testo non valido diventa 0, non un errore.
- `valueStr` — Testo Integer o decimal/0x. Per la stringa forma TryStr2Int; il testo non valido diventa 0, non un errore.

## Restituisce

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

## Comportamento

- finddistance chiama bridge.SetFindDistance, grabdelay chiama bridge.SetGrabDelay, equipfordress assegna state.UseEquipForDress. Queste sono tre impostazioni separate; Non esistono proprietà arbitrarie setter universali.
- Il valore della stringa viene prima convertito da TryStr2Int a fallback=0. Pertanto, un errore di battitura potrebbe scrivere 0 nell'impostazione riconosciuta. Lo stesso Set non cerca oggetti e non cambia vestiti.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. Set

Modifica una delle tre impostazioni legacy.

finddistance chiama bridge.SetFindDistance, grabdelay chiama bridge.SetGrabDelay, equipfordress assegna state.UseEquipForDress. Queste sono tre impostazioni separate; Non esistono proprietà arbitrarie setter universali.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Set`.

#### 2. SetFindDistance

finddistance chiama bridge.SetFindDistance, grabdelay chiama bridge.SetGrabDelay, equipfordress assegna state.UseEquipForDress. Queste sono tre impostazioni separate; Non esistono proprietà arbitrarie setter universali.

Il valore della stringa viene prima convertito da TryStr2Int a fallback=0. Pertanto, un errore di battitura potrebbe scrivere 0 nell'impostazione riconosciuta. Lo stesso Set non cerca oggetti e non cambia vestiti.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetFindDistance`.

#### 3. SetGrabDelay

Il valore della stringa viene prima convertito da TryStr2Int a fallback=0. Pertanto, un errore di battitura potrebbe scrivere 0 nell'impostazione riconosciuta. Lo stesso Set non cerca oggetti e non cambia vestiti.

Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `SetGrabDelay`.

Il valore della stringa viene prima convertito da TryStr2Int a fallback=0. Pertanto, un errore di battitura potrebbe scrivere 0 nell'impostazione riconosciuta. Lo stesso Set non cerca oggetti e non cambia vestiti.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Modifica una delle tre impostazioni legacy.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Modifica una delle tre impostazioni legacy.

    # Modifica una delle tre impostazioni legacy.
    UO.Set("finddistance", 10)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Modifica una delle tre impostazioni legacy.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Modifica una delle tre impostazioni legacy.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # finddistance chiama bridge.SetFindDistance, grabdelay - bridge.SetGrabDelay, equipfordress
    # assegna state.UseEquipForDress. Queste sono tre impostazioni separate; universale setter
    # non ci sono proprietà arbitrarie.

    # finddistance chiama bridge.SetFindDistance, grabdelay chiama bridge.SetGrabDelay, equipfordress assegna state.UseEquipForDress. Queste sono tre impostazioni separate; Non esistono proprietà arbitrarie setter universali.
    UO.Set("grabdelay", "250")
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- finddistance chiama bridge.SetFindDistance, grabdelay chiama bridge.SetGrabDelay, equipfordress assegna state.UseEquipForDress. Queste sono tre impostazioni separate; Non esistono proprietà arbitrarie setter universali.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Modifica una delle tre impostazioni legacy.
#
# Unit - nessun valore. Chiama su una linea separata; il completamento non conferma l'azione del server.

Sub Main()
    # Il valore stringa viene prima convertito da TryStr2Int a fallback=0. Pertanto potrebbe verificarsi un errore di battitura
    # scrivere 0 nell'impostazione riconosciuta. Lo stesso Set non cerca oggetti e non cambia vestiti.

    # Il valore della stringa viene prima convertito da TryStr2Int a fallback=0. Pertanto, un errore di battitura potrebbe scrivere 0 nell'impostazione riconosciuta. Lo stesso Set non cerca oggetti e non cambia vestiti.
    UO.Set("equipfordress", 1)
    UO.Print(UO.FindDistance())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il valore della stringa viene prima convertito da TryStr2Int a fallback=0. Pertanto, un errore di battitura potrebbe scrivere 0 nell'impostazione riconosciuta. Lo stesso Set non cerca oggetti e non cambia vestiti.

---

[ru](API-UO-Set) · [en](API-UO-Set-en) · [uk](API-UO-Set-uk) · [de](API-UO-Set-de) · [fr](API-UO-Set-fr) · [it](API-UO-Set-it) · [es](API-UO-Set-es) · [zh-tw](API-UO-Set-zh-tw) · [ja](API-UO-Set-ja) · [ko](API-UO-Set-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
