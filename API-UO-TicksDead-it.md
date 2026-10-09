# UO.TicksDead

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge o segnala una morte notata per la prima volta.

## Sintassi esatta

```text
UO.TicksDead() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer - UO.Timer in decimi di secondo dalla partenza di runtime, originariamente 0. Non il numero di morti e non la durata della morte.

## Comportamento

- Ad ogni chiamata, se bridge.Dead()!=0 e ticksDead==0, salva Timer(). Altrimenti restituisce il precedente ticksDead. Dopo il risveglio, il campo non viene ripristinato con questo metodo.
- Questo è l'orario della prima chiamata TicksDead al momento della morte osservata, non l'ora esatta dell'evento del server. Nel primo decimo di secondo è possibile azzerare il valore di 0.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. TicksDead

Legge o segnala una morte notata per la prima volta.

Ad ogni chiamata, se bridge.Dead()!=0 e ticksDead==0, salva Timer(). Altrimenti restituisce il precedente ticksDead. Dopo il risveglio, il campo non viene ripristinato con questo metodo.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `TicksDead`.

#### 2. Timer

Ad ogni chiamata, se bridge.Dead()!=0 e ticksDead==0, salva Timer(). Altrimenti restituisce il precedente ticksDead. Dopo il risveglio, il campo non viene ripristinato con questo metodo.

Integer - UO.Timer in decimi di secondo dalla partenza di runtime, originariamente 0. Non il numero di morti e non la durata della morte.

Fonte del progetto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; funzione `Timer`.

Questo è l'orario della prima chiamata TicksDead al momento della morte osservata, non l'ora esatta dell'evento del server. Nel primo decimo di secondo è possibile azzerare il valore di 0.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge o segnala una morte notata per la prima volta.
#
# Integer - UO.Timer in decimi di secondo dalla partenza di runtime, originariamente 0. Non il numero dei morti e non
# durata della morte.

Sub Main()
    # Legge o segnala una morte notata per la prima volta.

    # Legge o segnala una morte notata per la prima volta.
    UO.Print(UO.TicksDead())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge o segnala una morte notata per la prima volta.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge o segnala una morte notata per la prima volta.
#
# Integer - UO.Timer in decimi di secondo dalla partenza di runtime, originariamente 0. Non il numero dei morti e non
# durata della morte.

Sub Main()
    # Ad ogni chiamata, se bridge.Dead()!=0 e ticksDead==0, salva Timer(). Altrimenti ritorna
    # ex ticksDead. Dopo il risveglio, il campo non viene ripristinato con questo metodo.

    # Ad ogni chiamata, se bridge.Dead()!=0 e ticksDead==0, salva Timer(). Altrimenti restituisce il precedente ticksDead. Dopo il risveglio, il campo non viene ripristinato con questo metodo.
    If UO.IsDead() Then
        Dim stamp = UO.TicksDead()
        UO.Print(UO.Timer() - stamp)
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Ad ogni chiamata, se bridge.Dead()!=0 e ticksDead==0, salva Timer(). Altrimenti restituisce il precedente ticksDead. Dopo il risveglio, il campo non viene ripristinato con questo metodo.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge o segnala una morte notata per la prima volta.
#
# Integer - UO.Timer in decimi di secondo dalla partenza di runtime, originariamente 0. Non il numero dei morti e non
# durata della morte.

Sub Main()
    # Questo è il segno della prima chiamata di TicksDead al momento della morte osservata, non l'ora esatta del server
    # eventi. Nel primo decimo di secondo è possibile azzerare il valore di 0.

    # Questo è l'orario della prima chiamata TicksDead al momento della morte osservata, non l'ora esatta dell'evento del server. Nel primo decimo di secondo è possibile azzerare il valore di 0.
    Dim before = UO.TicksDead()
    UO.Wait(500)
    UO.Print(before = UO.TicksDead())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Questo è l'orario della prima chiamata TicksDead al momento della morte osservata, non l'ora esatta dell'evento del server. Nel primo decimo di secondo è possibile azzerare il valore di 0.

---

[ru](API-UO-TicksDead) · [en](API-UO-TicksDead-en) · [uk](API-UO-TicksDead-uk) · [de](API-UO-TicksDead-de) · [fr](API-UO-TicksDead-fr) · [it](API-UO-TicksDead-it) · [es](API-UO-TicksDead-es) · [zh-tw](API-UO-TicksDead-zh-tw) · [ja](API-UO-TicksDead-ja) · [ko](API-UO-TicksDead-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
