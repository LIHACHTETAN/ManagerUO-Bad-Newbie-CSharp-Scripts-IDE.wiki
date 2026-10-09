# UO.TicksUse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il contrassegno salvato TicksUse.

## Sintassi esatta

```text
UO.TicksUse() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer — segna UO.Timer in decimi di secondo dall'inizio di runtime. 0 - la boa non è stata ancora fissata oppure l'evento è avvenuto nel primo decimo di secondo; non sono i millisecondi o l'ora del calendario.

## Comportamento

- Restituisce il campo ticksUse. Viene aggiornato da UseObject; non è l'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.
- UO.Timer() - il segno calcola l'età in decimi di secondo. I marchi non vengono confrontati tra i diversi runtime.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. TicksUse

Legge il contrassegno salvato TicksUse.

Restituisce il campo ticksUse. Viene aggiornato da UseObject; non è l'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `TicksUse`.

#### 2. Timer

Restituisce il campo ticksUse. Viene aggiornato da UseObject; non è l'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.

Integer — segna UO.Timer in decimi di secondo dall'inizio di runtime. 0 - la boa non è stata ancora fissata oppure l'evento è avvenuto nel primo decimo di secondo; non sono i millisecondi o l'ora del calendario.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Timer`.

UO.Timer() - il segno calcola l'età in decimi di secondo. I marchi non vengono confrontati tra i diversi runtime.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge il contrassegno salvato TicksUse.
#
# Integer — segna UO.Timer in decimi di secondo dall'inizio di runtime. 0 - non ancora contrassegnato
# impostato ovvero l'evento si è verificato nel primo decimo di secondo; questo non è millisecondi e non calendario
# tempo.

Sub Main()
    # Legge il contrassegno salvato TicksUse.

    # Legge il contrassegno salvato TicksUse.
    Dim stamp = UO.TicksUse()
    UO.Print(stamp)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge il contrassegno salvato TicksUse.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge il contrassegno salvato TicksUse.
#
# Integer — segna UO.Timer in decimi di secondo dall'inizio di runtime. 0 - non ancora contrassegnato
# impostato ovvero l'evento si è verificato nel primo decimo di secondo; questo non è millisecondi e non calendario
# tempo.

Sub Main()
    # Restituisce il campo ticksUse. Viene aggiornato da UseObject; non è una sorveglianza automatica di tutti
    # azioni manuali/server. Il comando in sé non modifica il segno.

    # Restituisce il campo ticksUse. Viene aggiornato da UseObject; non è l'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.
    Dim stamp = UO.TicksUse()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Restituisce il campo ticksUse. Viene aggiornato da UseObject; non è l'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge il contrassegno salvato TicksUse.
#
# Integer — segna UO.Timer in decimi di secondo dall'inizio di runtime. 0 - non ancora contrassegnato
# impostato ovvero l'evento si è verificato nel primo decimo di secondo; questo non è millisecondi e non calendario
# tempo.

Sub Main()
    # UO.Timer() - il segno calcola l'età in decimi di secondo. Non ci sono segni tra i diversi runtime
    # vengono confrontati.

    # UO.Timer() - il segno calcola l'età in decimi di secondo. I marchi non vengono confrontati tra i diversi runtime.
    Dim before = UO.TicksUse()
    UO.Wait(250)
    Dim after = UO.TicksUse()
    UO.Print(before = after)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- UO.Timer() - il segno calcola l'età in decimi di secondo. I marchi non vengono confrontati tra i diversi runtime.

---

[ru](API-UO-TicksUse) · [en](API-UO-TicksUse-en) · [uk](API-UO-TicksUse-uk) · [de](API-UO-TicksUse-de) · [fr](API-UO-TicksUse-fr) · [it](API-UO-TicksUse-it) · [es](API-UO-TicksUse-es) · [zh-tw](API-UO-TicksUse-zh-tw) · [ja](API-UO-TicksUse-ja) · [ko](API-UO-TicksUse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
