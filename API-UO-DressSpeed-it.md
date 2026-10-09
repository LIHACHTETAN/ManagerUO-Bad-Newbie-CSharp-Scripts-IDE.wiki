# UO.DressSpeed

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge o imposta la pausa tra operazioni di equipaggiamento del runtime, per rispettare il ritmo richiesto dal server.

## Sintassi esatta

```text
UO.DressSpeed() -> Any
UO.DressSpeed(value:Any) -> Any
```

## Parametri

- `value` — Millisecondi facoltativi. Senza argomento legge; con argomento limita a 10..10000. Il valore iniziale può essere 0 prima della configurazione; il comando non può scrivere 0.

## Restituisce

Senza argomento: Integer in millisecondi. Con argomento: Unit, nessun valore; leggere UO.DressSpeed() separatamente. Non Boolean.

## Comportamento

- EquipItems/UnequipItems applicano DressSpeed dopo una richiesta accettata prima dell’elemento seguente; Disarm/Undress dopo ogni strato occupato. La rimozione accettata rispetta anche DropDelay. Altri runtime invariati; pause minori non aggirano il server.
- [UO.EquipItems](API-UO-EquipItems-it) · [UO.UnequipItems](API-UO-UnequipItems-it) · [UO.DressSpeed](API-UO-DressSpeed-it) · [UO.DropDelay](API-UO-DropDelay-it) · [UO.ObjAtLayerEx](API-UO-ObjAtLayerEx-it)

### Funzioni interne: dalla chiamata al risultato

EquipItems/UnequipItems applicano DressSpeed dopo una richiesta accettata prima dell’elemento seguente; Disarm/Undress dopo ogni strato occupato. La rimozione accettata rispetta anche DropDelay. Altri runtime invariati; pause minori non aggirano il server.

#### 1. SetDressSpeed

Millisecondi facoltativi. Senza argomento legge; con argomento limita a 10..10000. Il valore iniziale può essere 0 prima della configurazione; il comando non può scrivere 0.

C# void: nessun valore restituito.

Sorgente del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `SetDressSpeed`.




## Esempi

### DressSpeed — 1

```vb
# DressSpeed — 1
#
# Legge o imposta la pausa tra operazioni di equipaggiamento del runtime, per rispettare il
# ritmo richiesto dal server.
#
# Senza argomento: Integer in millisecondi. Con argomento: Unit, nessun valore; leggere
# UO.DressSpeed() separatamente. Non Boolean.

SUB Main()
    # Leggere la pausa e scegliere un minimo per il prossimo set; 0 indica pausa non configurata.

    VAR delay = UO.DressSpeed()
    IF delay < 350 THEN
        UO.DressSpeed(350)
    END IF
    RETURN UO.DressSpeed()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Leggere la pausa e scegliere un minimo per il prossimo set; 0 indica pausa non configurata.

### DressSpeed — 2

```vb
# DressSpeed — 2
#
# Legge o imposta la pausa tra operazioni di equipaggiamento del runtime, per rispettare il
# ritmo richiesto dal server.
#
# Senza argomento: Integer in millisecondi. Con argomento: Unit, nessun valore; leggere
# UO.DressSpeed() separatamente. Non Boolean.

SUB Main()
    # Impostare 350 ms e rileggere separatamente. Il setter restituisce Unit, non un valore
    # assegnabile.

    UO.DressSpeed(350)
    RETURN UO.DressSpeed()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Impostare 350 ms e rileggere separatamente. Il setter restituisce Unit, non un valore assegnabile.

### DressSpeed — 3

```vb
# DressSpeed — 3
#
# Legge o imposta la pausa tra operazioni di equipaggiamento del runtime, per rispettare il
# ritmo richiesto dal server.
#
# Senza argomento: Integer in millisecondi. Con argomento: Unit, nessun valore; leggere
# UO.DressSpeed() separatamente. Non Boolean.

SUB Main()
    # ConfigureDressDelay riceve un’impostazione dello script. 15000 viene limitato a 10000 ms;
    # l’helper restituisce il valore memorizzato.

    RETURN ConfigureDressDelay(15000)
END SUB

FUNCTION ConfigureDressDelay(requested)
    UO.DressSpeed(requested)
    RETURN UO.DressSpeed()
END FUNCTION
```

**Spiegazione dei parametri e dell’esecuzione:**

- ConfigureDressDelay riceve un’impostazione dello script. 15000 viene limitato a 10000 ms; l’helper restituisce il valore memorizzato.

---

[ru](API-UO-DressSpeed) · [en](API-UO-DressSpeed-en) · [uk](API-UO-DressSpeed-uk) · [de](API-UO-DressSpeed-de) · [fr](API-UO-DressSpeed-fr) · [it](API-UO-DressSpeed-it) · [es](API-UO-DressSpeed-es) · [zh-tw](API-UO-DressSpeed-zh-tw) · [ja](API-UO-DressSpeed-ja) · [ko](API-UO-DressSpeed-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
