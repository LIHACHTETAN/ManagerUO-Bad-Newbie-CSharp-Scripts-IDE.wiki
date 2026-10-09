# UO.StealthCnt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: it -->

Legge il contatore dello spostamento furtivo locale del personaggio.

## Sintassi esatta

```text
UO.StealthCnt() -> Integer
```

## Parametri

Nessun parametro.

## Restituisce

Integer — importo accumulato di max(abs(deltaX),abs(deltaY)) tra le chiamate a IsHidden. Questo non è un numero garantito di passaggi del server stealth o un limite rimanente.

## Comportamento

- Senza Player o quando Player non è nascosto, reimposta count=0 e salva l'attuale X/Y (o -1). In modalità invisibile, confronta con X/Y salvati in precedenza, aggiunge offset e aggiorna le coordinate.
- Il contatore cambia man mano che viene letto. È possibile saltare lo spostamento avanti e indietro tra le chiamate; la modifica di Z senza X/Y non aumenta il contatore.

### Funzioni interne: dalla chiamata al risultato

I passaggi seguenti indicano i metodi di progetto effettivi e il flusso di dati di questo team. Le funzioni dello script sono definite negli esempi.

#### 1. StealthCnt

Legge il contatore dello spostamento furtivo locale del personaggio.

Integer — importo accumulato di max(abs(deltaX),abs(deltaY)) tra le chiamate a IsHidden. Questo non è un numero garantito di passaggi del server stealth o un limite rimanente.

Fonte del progetto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; funzione `StealthCnt`.

Il contatore cambia man mano che viene letto. È possibile saltare lo spostamento avanti e indietro tra le chiamate; la modifica di Z senza X/Y non aumenta il contatore.


## Esempi

### Chiamata diretta

```vb
# Chiamata diretta
#
# Legge il contatore dello spostamento furtivo locale del personaggio.
#
# Integer — importo accumulato di max(abs(deltaX),abs(deltaY)) tra le chiamate a IsHidden. Questo non lo è
# numero garantito di passaggi stealth del server e nessun limite rimanente.

Sub Main()
    # Legge il contatore dello spostamento furtivo locale del personaggio.

    # Legge il contatore dello spostamento furtivo locale del personaggio.
    UO.Print(UO.StealthCnt())
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Legge il contatore dello spostamento furtivo locale del personaggio.

### Opzione esplicita

```vb
# Opzione esplicita
#
# Legge il contatore dello spostamento furtivo locale del personaggio.
#
# Integer — importo accumulato di max(abs(deltaX),abs(deltaY)) tra le chiamate a IsHidden. Questo non lo è
# numero garantito di passaggi stealth del server e nessun limite rimanente.

Sub Main()
    # Senza Player o quando Player non è nascosto, reimposta count=0 e salva l'attuale X/Y (o -1).
    # In modalità invisibile, confronta con X/Y salvati in precedenza, aggiunge offset e aggiornamenti
    # coordinate.

    # Senza Player o quando Player non è nascosto, reimposta count=0 e salva l'attuale X/Y (o -1). In modalità invisibile, confronta con X/Y salvati in precedenza, aggiunge offset e aggiorna le coordinate.
    Dim before = UO.StealthCnt()
    UO.Wait(500)
    UO.Print(UO.StealthCnt() - before)
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Senza Player o quando Player non è nascosto, reimposta count=0 e salva l'attuale X/Y (o -1). In modalità invisibile, confronta con X/Y salvati in precedenza, aggiunge offset e aggiorna le coordinate.

### Funzione di aiuto completa

```vb
# Funzione di aiuto completa
#
# Legge il contatore dello spostamento furtivo locale del personaggio.
#
# Integer — importo accumulato di max(abs(deltaX),abs(deltaY)) tra le chiamate a IsHidden. Questo non lo è
# numero garantito di passaggi stealth del server e nessun limite rimanente.

Sub Main()
    # Il contatore cambia man mano che viene letto. È possibile saltare lo spostamento avanti e indietro tra le chiamate;
    # la modifica di Z senza X/Y non aumenta il contatore.

    # Il contatore cambia man mano che viene letto. È possibile saltare lo spostamento avanti e indietro tra le chiamate; la modifica di Z senza X/Y non aumenta il contatore.
    If UO.Hidden() Then
        UO.Print(UO.StealthCnt())
    Else
        UO.Print(UO.StealthCnt())
    End If
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

- Il contatore cambia man mano che viene letto. È possibile saltare lo spostamento avanti e indietro tra le chiamate; la modifica di Z senza X/Y non aumenta il contatore.

---

[ru](API-UO-StealthCnt) · [en](API-UO-StealthCnt-en) · [uk](API-UO-StealthCnt-uk) · [de](API-UO-StealthCnt-de) · [fr](API-UO-StealthCnt-fr) · [it](API-UO-StealthCnt-it) · [es](API-UO-StealthCnt-es) · [zh-tw](API-UO-StealthCnt-zh-tw) · [ja](API-UO-StealthCnt-ja) · [ko](API-UO-StealthCnt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
