# UO.TicksAnim

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il contrassegno salvato TicksAnim.

## Sintassi esatta

```text
UO.TicksAnim() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer — segna UO.Timer in decimi di secondo dall'inizio di runtime. 0 - la boa non è stata ancora fissata oppure l'evento è avvenuto nel primo decimo di secondo; non sono i millisecondi o l'ora del calendario.

## Comportamento

- Restituisce il campo ticksAnim. Viene aggiornato da Morph o dal risultato diverso da zero di Move; non è l'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.
- UO.Timer() - il segno calcola l'età in decimi di secondo. I marchi non vengono confrontati tra i diversi runtime.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. TicksAnim

Legge il contrassegno salvato TicksAnim.

Restituisce il campo ticksAnim. Viene aggiornato da Morph o dal risultato diverso da zero di Move; non è l'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `TicksAnim`.

#### 2. Timer

Restituisce il campo ticksAnim. Viene aggiornato da Morph o dal risultato diverso da zero di Move; non è l'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.

Integer — segna UO.Timer in decimi di secondo dall'inizio di runtime. 0 - la boa non è stata ancora fissata oppure l'evento è avvenuto nel primo decimo di secondo; non sono i millisecondi o l'ora del calendario.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Timer`.

UO.Timer() - il segno calcola l'età in decimi di secondo. I marchi non vengono confrontati tra i diversi runtime.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge il contrassegno salvato TicksAnim.
#
# Integer — segna UO.Timer in decimi di secondo dall'inizio di runtime. 0 - non ancora contrassegnato
# impostato ovvero l'evento si è verificato nel primo decimo di secondo; questo non è millisecondi e non calendario
# tempo.

Sub Main()
    # Legge il contrassegno salvato TicksAnim.

    # Legge il contrassegno salvato TicksAnim.
    Dim stamp = UO.TicksAnim()
    UO.Print(stamp)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge il contrassegno salvato TicksAnim.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge il contrassegno salvato TicksAnim.
#
# Integer — segna UO.Timer in decimi di secondo dall'inizio di runtime. 0 - non ancora contrassegnato
# impostato ovvero l'evento si è verificato nel primo decimo di secondo; questo non è millisecondi e non calendario
# tempo.

Sub Main()
    # Restituisce il campo ticksAnim. Viene aggiornato da Morph o dal risultato diverso da zero di Move; non lo è
    # monitoraggio automatico di tutte le azioni manuali/server. Il comando in sé non modifica il segno.

    # Restituisce il campo ticksAnim. Viene aggiornato da Morph o dal risultato diverso da zero di Move; non è l'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.
    Dim stamp = UO.TicksAnim()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Restituisce il campo ticksAnim. Viene aggiornato da Morph o dal risultato diverso da zero di Move; non è l'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge il contrassegno salvato TicksAnim.
#
# Integer — segna UO.Timer in decimi di secondo dall'inizio di runtime. 0 - non ancora contrassegnato
# impostato ovvero l'evento si è verificato nel primo decimo di secondo; questo non è millisecondi e non calendario
# tempo.

Sub Main()
    # UO.Timer() - il segno calcola l'età in decimi di secondo. Non ci sono segni tra i diversi runtime
    # vengono confrontati.

    # UO.Timer() - il segno calcola l'età in decimi di secondo. I marchi non vengono confrontati tra i diversi runtime.
    Dim before = UO.TicksAnim()
    UO.Wait(250)
    Dim after = UO.TicksAnim()
    UO.Print(before = after)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- UO.Timer() - il segno calcola l'età in decimi di secondo. I marchi non vengono confrontati tra i diversi runtime.

---

[ru](API-UO-TicksAnim) · [en](API-UO-TicksAnim-en) · [uk](API-UO-TicksAnim-uk) · [de](API-UO-TicksAnim-de) · [fr](API-UO-TicksAnim-fr) · [it](API-UO-TicksAnim-it) · [es](API-UO-TicksAnim-es) · [zh-tw](API-UO-TicksAnim-zh-tw) · [ja](API-UO-TicksAnim-ja) · [ko](API-UO-TicksAnim-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
