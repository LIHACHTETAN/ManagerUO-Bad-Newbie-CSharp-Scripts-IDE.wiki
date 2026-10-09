# Break

ClassicUO • Basic

<!-- yoko-manual: 1 -->
<!-- yoko-language-guide: 1 -->
<!-- yoko-locale: en -->

Break ends the nearest enclosing loop in the current procedure. Use it after finding the needed item or when repetition is no longer required. That loop does not start another iteration.

## Exact syntax

```text
Break
```

## Parameters


## Returns

Returns nothing. It is a control statement, not a function; do not assign its result or compare it with True/False. Main computes the example results 8, 3 and 11.

## Behavior

- Write Break on its own line, with no arguments, parentheses or UO prefix. Supported loops: For, For Each, While, Do/Loop and Repeat/Until. IF and Select Case are not targets; Break inside them searches for an enclosing loop.
- Execution continues after the selected loop. Outer loops continue. Leaving Try runs Finally, and leaving Using disposes its resources; cleanup errors can interrupt the transfer. Earlier actions are not undone. This does not stop other scripts.
- Outside a loop it remains a compatibility no-op with warning SC010. A loop in the caller is not a target. Use Return, Exit Sub or Exit Function to leave a procedure; Exit Select leaves only a Select.

## Examples

### 1. Find the first match

```vb
# items contains 3, 8, 12 and the threshold is 5. The match at 8 sets found=8 and ends For Each. 12 is not inspected. With no match, found stays -1.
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

**Parameter and execution notes:**

items contains 3, 8, 12 and the threshold is 5. The match at 8 sets found=8 and ends For Each. 12 is not inspected. With no match, found stays -1.

### 2. Exit only the inner loop

```vb
# Each of the three groups reaches Case 1 at candidate=1. Break exits the inner For and skips count+=100, while the outer For continues. Main returns 3, not 1 or 303.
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

**Parameter and execution notes:**

Each of the three groups reaches Case 1 at candidate=1. Break exits the inner For and skips count+=100, while the outer For continues. Main returns 3, not 1 or 303.

### 3. Run Finally before leaving

```vb
# The first attempt sets attempts=1. Break skips the increment by 100, but Finally increments cleanup to 1. Do then ends and Main returns 1*10+1=11.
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

**Parameter and execution notes:**

The first attempt sets attempts=1. Break skips the increment by 100, but Finally increments cleanup to 1. Do then ends and Main returns 1*10+1=11.

<!-- implementation references (not callable script procedures):
Parsing/injection.g4: break / BREAK
Analysis/InvalidBreakVisitor.cs: VisitCodeBlock / VisitBreak
Runtime/Instructions/Generator.cs: AddTransfer
Runtime/Interpreter.cs: Transfer / Finally / Using disposal
-->

---

[ru](API-Basic-Break) · [en](API-Basic-Break-en) · [uk](API-Basic-Break-uk) · [de](API-Basic-Break-de) · [fr](API-Basic-Break-fr) · [it](API-Basic-Break-it) · [es](API-Basic-Break-es) · [zh-tw](API-Basic-Break-zh-tw) · [ja](API-Basic-Break-ja) · [ko](API-Basic-Break-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
