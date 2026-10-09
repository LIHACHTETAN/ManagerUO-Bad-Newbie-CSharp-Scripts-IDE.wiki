# UO.TicksTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il timestamp dell'ultimo provisioning del target tramite WaitTargetObject/WaitTargetTile e le relative shell chiamanti.

## Sintassi esatta

```text
UO.TicksTarget() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer — il valore di UO.Timer al momento della preparazione, in decimi di secondo dal lancio di runtime. Prima della prima preparazione del genere: 0. Questo è un segno, non una durata di attesa, non un millisecondo e non un obiettivo ID.

## Comportamento

- TargetToObject/TargetToTile/TargetToXYZ immediato non prepara la coda e non aggiorna questo contrassegno.
- Alcuni comandi di ricerca inseriscono la risposta direttamente tramite bridge; TicksTarget non è l'ora universale di alcun cambiamento target.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. TicksTarget

Legge il timestamp dell'ultimo provisioning del target tramite WaitTargetObject/WaitTargetTile e le relative shell chiamanti.

Moduli registrati:
```text
UO.TicksTarget() -> Integer
```

TargetToObject/TargetToTile/TargetToXYZ immediato non prepara la coda e non aggiorna questo contrassegno.

Frammento testato C#:
```csharp
public int TicksTarget() => ticksTarget;
```

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `TicksTarget`.

Integer — il valore di UO.Timer al momento della preparazione, in decimi di secondo dal lancio di runtime. Prima della prima preparazione del genere: 0. Questo è un segno, non una durata di attesa, non un millisecondo e non un obiettivo ID.


## Esempi

### Ricorda il momento della preparazione

```vb
# Ricorda il momento della preparazione
#
# Legge il timestamp dell'ultima preparazione del target tramite WaitTargetObject/WaitTargetTile e i relativi
# chiamando conchiglie.
#
# Integer — il valore di UO.Timer al momento della preparazione, in decimi di secondo dal lancio di runtime.
# Prima della prima preparazione del genere: 0. Questo è un segno, non un timeout, non i millisecondi e non ID
# obiettivi.

SUB Main()
    # Non ci sono argomenti; WaitTargetSelf aggiorna l'elevazione.
    # stamp si misura in decimi di secondo.

    UO.WaitTargetSelf()
    VAR stamp = UO.TicksTarget()
    UO.Print(STR(stamp))
    UO.CancelWaitTarget()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- Non ci sono argomenti; WaitTargetSelf aggiorna l'elevazione.
- stamp si misura in decimi di secondo.

### Calcola il tempo trascorso

```vb
# Calcola il tempo trascorso
#
# Legge il timestamp dell'ultima preparazione del target tramite WaitTargetObject/WaitTargetTile e i relativi
# chiamando conchiglie.
#
# Integer — il valore di UO.Timer al momento della preparazione, in decimi di secondo dal lancio di runtime.
# Prima della prima preparazione del genere: 0. Questo è un segno, non un timeout, non i millisecondi e non ID
# obiettivi.

SUB Main()
    # WAIT=250 millisecondi.
    # A causa della discrezione del marchio elapsed, di solito è 2 o 3 e non 250.

    UO.WaitTargetObject('self')
    WAIT(250)
    VAR elapsed = UO.Timer() - UO.TicksTarget()
    UO.Print('Tenths: ' + STR(elapsed))
    UO.CancelWaitTarget()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- WAIT=250 millisecondi.
- A causa della discrezione del marchio elapsed, di solito è 2 o 3 e non 250.

### Garantire lo stesso orario per il numerico serial

```vb
# Garantire lo stesso orario per il numerico serial
#
# Legge il timestamp dell'ultima preparazione del target tramite WaitTargetObject/WaitTargetTile e i relativi
# chiamando conchiglie.
#
# Integer — il valore di UO.Timer al momento della preparazione, in decimi di secondo dal lancio di runtime.
# Prima della prima preparazione del genere: 0. Questo è un segno, non un timeout, non i millisecondi e non ID
# obiettivi.

SUB Main()
    # selfId - Integer serial del tuo personaggio.
    # La forma numerica aggiorna il segno come la forma stringa; TicksTarget non ha parametri.

    VAR selfId = UO.Hex2Int(UO.GetSerial('self'))
    UO.WaitTargetObject(selfId)
    UO.Print(STR(UO.TicksTarget()))
    UO.CancelWaitTarget()
END SUB
```

**Spiegazione dei parametri e dell’esecuzione:**

- selfId - Integer serial del tuo personaggio.
- La forma numerica aggiorna il segno come la forma stringa; TicksTarget non ha parametri.

---

[ru](API-UO-TicksTarget) · [en](API-UO-TicksTarget-en) · [uk](API-UO-TicksTarget-uk) · [de](API-UO-TicksTarget-de) · [fr](API-UO-TicksTarget-fr) · [it](API-UO-TicksTarget-it) · [es](API-UO-TicksTarget-es) · [zh-tw](API-UO-TicksTarget-zh-tw) · [ja](API-UO-TicksTarget-ja) · [ko](API-UO-TicksTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
