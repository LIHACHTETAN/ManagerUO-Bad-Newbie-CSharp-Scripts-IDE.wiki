# Break

ClassicUO • Basic

<!-- yoko-manual: 1 -->
<!-- yoko-language-guide: 1 -->
<!-- yoko-locale: it -->

Break termina il ciclo contenitore più vicino nella procedura corrente, per esempio quando trova un oggetto. Quel ciclo non avvia altre iterazioni.

## Sintassi esatta

```text
Break
```

## Parametri


## Restituisce

Nessun valore restituito. Non è una funzione: non assegnare un risultato né confrontarlo con True/False. Main calcola 8, 3 e 11 negli esempi.

## Comportamento

- Scrivere Break da solo, senza argomenti, parentesi o UO. Cicli: For, For Each, While, Do/Loop, Repeat/Until. IF e Select Case non sono destinazioni: conta il ciclo contenitore.
- Riprende dopo il ciclo; quelli esterni continuano. Esegue Finally e libera le risorse Using abbandonate; errori di pulizia possono interrompere il trasferimento. Non annulla azioni precedenti e non ferma altri script.
- Fuori da un ciclo resta senza effetto con avviso SC010. I cicli del chiamante non contano. Per uscire dalla procedura: Return, Exit Sub, Exit Function; da Select: Exit Select.

## Esempi

### 1. Primo risultato

```vb
# items contiene 3, 8, 12; soglia 5. A 8 imposta found=8 e termina For Each. Non esamina 12; senza corrispondenza resta -1.
Option Explicit On
Sub Main()
    Var items = List()
    items.Add(3)
    items.Add(8)
    items.Add(12)
    Var found = -1
    For Each item In items
        If item >= 5 Then
            found = item
            Break
        End If
    Next
    Return found
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

items contiene 3, 8, 12; soglia 5. A 8 imposta found=8 e termina For Each. Non esamina 12; senza corrispondenza resta -1.

### 2. Solo il ciclo interno

```vb
# In ciascuno dei tre gruppi candidate=1 seleziona Case 1. Break termina il For interno, salta count+=100 e lascia continuare quello esterno. Risultato 3.
Option Explicit On
Sub Main()
    Var count = 0
    For Var group = 1 To 3
        For Var candidate = 1 To 4
            Select Case candidate
            Case 1
                count += 1
                Break
            End Select
            count += 100
        Next
    Next
    Return count
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

In ciascuno dei tre gruppi candidate=1 seleziona Case 1. Break termina il For interno, salta count+=100 e lascia continuare quello esterno. Risultato 3.

### 3. Eseguire Finally

```vb
# Il primo tentativo dà attempts=1. Break salta +100, Finally dà cleanup=1. Dopo Do, Main restituisce 11.
Option Explicit On
Sub Main()
    Var attempts = 0
    Var cleanup = 0
    Do While attempts < 3
        Try
            attempts += 1
            Break
            attempts += 100
        Finally
            cleanup += 1
        End Try
    Loop
    Return attempts * 10 + cleanup
End Sub
```

**Spiegazione dei parametri e dell’esecuzione:**

Il primo tentativo dà attempts=1. Break salta +100, Finally dà cleanup=1. Dopo Do, Main restituisce 11.

<!-- implementation references (not callable script procedures):
Parsing/injection.g4: break / BREAK
Analysis/InvalidBreakVisitor.cs: VisitCodeBlock / VisitBreak
Runtime/Instructions/Generator.cs: AddTransfer
Runtime/Interpreter.cs: Transfer / Finally / Using disposal
-->

---

[ru](API-Basic-Break) · [en](API-Basic-Break-en) · [uk](API-Basic-Break-uk) · [de](API-Basic-Break-de) · [fr](API-Basic-Break-fr) · [it](API-Basic-Break-it) · [es](API-Basic-Break-es) · [zh-tw](API-Basic-Break-zh-tw) · [ja](API-Basic-Break-ja) · [ko](API-Basic-Break-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
