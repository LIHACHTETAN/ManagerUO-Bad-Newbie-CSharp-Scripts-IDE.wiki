# UO.TicksSpell

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il contrassegno salvato TicksSpell.

## Sintassi esatta

```text
UO.TicksSpell() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer — segna UO.Timer in decimi di secondo dall'inizio di runtime. 0 - la boa non è stata ancora fissata oppure l'evento è avvenuto nel primo decimo di secondo; non sono i millisecondi o l'ora del calendario.

## Comportamento

- Restituisce il campo ticksSpell. Viene aggiornato dallo Cast/CastAtTarget accettato con successo; non è l'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.
- UO.Timer() - il segno calcola l'età in decimi di secondo. I marchi non vengono confrontati tra i diversi runtime.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. TicksSpell

Legge il contrassegno salvato TicksSpell.

Restituisce il campo ticksSpell. Viene aggiornato dallo Cast/CastAtTarget accettato con successo; non è l'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `TicksSpell`.

#### 2. Timer

Restituisce il campo ticksSpell. Viene aggiornato dallo Cast/CastAtTarget accettato con successo; non è l'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.

Integer — segna UO.Timer in decimi di secondo dall'inizio di runtime. 0 - la boa non è stata ancora fissata oppure l'evento è avvenuto nel primo decimo di secondo; non sono i millisecondi o l'ora del calendario.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Timer`.

UO.Timer() - il segno calcola l'età in decimi di secondo. I marchi non vengono confrontati tra i diversi runtime.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge il contrassegno salvato TicksSpell.
#
# Integer — segna UO.Timer in decimi di secondo dall'inizio di runtime. 0 - non ancora contrassegnato
# impostato ovvero l'evento si è verificato nel primo decimo di secondo; questo non è millisecondi e non calendario
# tempo.

Sub Main()
    # Legge il contrassegno salvato TicksSpell.

    # Legge il contrassegno salvato TicksSpell.
    Dim stamp = UO.TicksSpell()
    UO.Print(stamp)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge il contrassegno salvato TicksSpell.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge il contrassegno salvato TicksSpell.
#
# Integer — segna UO.Timer in decimi di secondo dall'inizio di runtime. 0 - non ancora contrassegnato
# impostato ovvero l'evento si è verificato nel primo decimo di secondo; questo non è millisecondi e non calendario
# tempo.

Sub Main()
    # Restituisce il campo ticksSpell. Viene aggiornato dallo Cast/CastAtTarget accettato con successo; non lo è
    # monitoraggio automatico di tutte le azioni manuali/server. Il comando in sé non modifica il segno.

    # Restituisce il campo ticksSpell. Viene aggiornato dallo Cast/CastAtTarget accettato con successo; non è l'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.
    Dim stamp = UO.TicksSpell()
    Dim ageTenths = UO.Timer() - stamp
    UO.Print(ageTenths)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Restituisce il campo ticksSpell. Viene aggiornato dallo Cast/CastAtTarget accettato con successo; non è l'osservazione automatica di tutte le attività manuali/server. Il comando in sé non modifica il segno.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge il contrassegno salvato TicksSpell.
#
# Integer — segna UO.Timer in decimi di secondo dall'inizio di runtime. 0 - non ancora contrassegnato
# impostato ovvero l'evento si è verificato nel primo decimo di secondo; questo non è millisecondi e non calendario
# tempo.

Sub Main()
    # UO.Timer() - il segno calcola l'età in decimi di secondo. Non ci sono segni tra i diversi runtime
    # vengono confrontati.

    # UO.Timer() - il segno calcola l'età in decimi di secondo. I marchi non vengono confrontati tra i diversi runtime.
    Dim before = UO.TicksSpell()
    UO.Wait(250)
    Dim after = UO.TicksSpell()
    UO.Print(before = after)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- UO.Timer() - il segno calcola l'età in decimi di secondo. I marchi non vengono confrontati tra i diversi runtime.

## Spells / Заклинания

[Spells / Заклинания](Spell-Catalog)

---

[ru](API-UO-TicksSpell) · [en](API-UO-TicksSpell-en) · [uk](API-UO-TicksSpell-uk) · [de](API-UO-TicksSpell-de) · [fr](API-UO-TicksSpell-fr) · [it](API-UO-TicksSpell-it) · [es](API-UO-TicksSpell-es) · [zh-tw](API-UO-TicksSpell-zh-tw) · [ja](API-UO-TicksSpell-ja) · [ko](API-UO-TicksSpell-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
