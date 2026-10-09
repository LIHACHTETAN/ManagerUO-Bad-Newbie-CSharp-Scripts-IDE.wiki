# Break

ClassicUO • Basic

<!-- yoko-manual: 1 -->
<!-- yoko-language-guide: 1 -->
<!-- yoko-locale: de -->

Break beendet die innerste umgebende Schleife der aktuellen Prozedur, etwa sobald ein gesuchter Gegenstand gefunden wurde. Diese Schleife beginnt keinen weiteren Durchlauf.

## Genaue Syntax

```text
Break
```

## Parameter


## Rückgabewert

Kein Rückgabewert. Keine Funktion und kein Vergleich mit True/False. Die Beispielwerte 8, 3 und 11 berechnet Main.

## Verhalten

- Break steht allein, ohne Argumente, Klammern oder UO. Unterstützt For, For Each, While, Do/Loop und Repeat/Until. IF und Select Case sind keine Ziele; maßgeblich ist die umgebende Schleife.
- Weiter geht es nach der Schleife; äußere Schleifen laufen weiter. Finally und die Freigabe verlassener Using-Ressourcen werden ausgeführt. Fehler dabei können den Übergang unterbrechen. Frühere Aktionen werden nicht rückgängig gemacht, andere Skripte nicht gestoppt.
- Ohne umgebende Schleife bleibt Break wirkungslos und meldet SC010. Schleifen im Aufrufer zählen nicht. Prozeduren mit Return, Exit Sub oder Exit Function verlassen, Select mit Exit Select.

## Beispiele

### 1. Ersten Treffer finden

```vb
# items enthält 3, 8, 12; Grenze 5. Bei 8 wird found=8 gesetzt und For Each beendet. 12 bleibt ungeprüft; ohne Treffer bleibt -1.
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

**Erläuterung der Parameter und Ausführung:**

items enthält 3, 8, 12; Grenze 5. Bei 8 wird found=8 gesetzt und For Each beendet. 12 bleibt ungeprüft; ohne Treffer bleibt -1.

### 2. Nur innere Schleife beenden

```vb
# In allen drei Gruppen trifft candidate=1 auf Case 1. Break verlässt den inneren For und überspringt count+=100; der äußere läuft weiter. Ergebnis 3.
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

**Erläuterung der Parameter und Ausführung:**

In allen drei Gruppen trifft candidate=1 auf Case 1. Break verlässt den inneren For und überspringt count+=100; der äußere läuft weiter. Ergebnis 3.

### 3. Finally ausführen

```vb
# Der erste Versuch setzt attempts=1. Break überspringt +100, Finally setzt cleanup=1. Nach Do liefert Main 11.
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

**Erläuterung der Parameter und Ausführung:**

Der erste Versuch setzt attempts=1. Break überspringt +100, Finally setzt cleanup=1. Nach Do liefert Main 11.

<!-- implementation references (not callable script procedures):
Parsing/injection.g4: break / BREAK
Analysis/InvalidBreakVisitor.cs: VisitCodeBlock / VisitBreak
Runtime/Instructions/Generator.cs: AddTransfer
Runtime/Interpreter.cs: Transfer / Finally / Using disposal
-->

---

[ru](API-Basic-Break) · [en](API-Basic-Break-en) · [uk](API-Basic-Break-uk) · [de](API-Basic-Break-de) · [fr](API-Basic-Break-fr) · [it](API-Basic-Break-it) · [es](API-Basic-Break-es) · [zh-tw](API-Basic-Break-zh-tw) · [ja](API-Basic-Break-ja) · [ko](API-Basic-Break-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
