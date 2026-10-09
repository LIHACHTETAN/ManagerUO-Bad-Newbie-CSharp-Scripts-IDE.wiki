# Break

ClassicUO • Basic

<!-- yoko-manual: 1 -->
<!-- yoko-language-guide: 1 -->
<!-- yoko-locale: es -->

Break termina el bucle envolvente más cercano de la rutina actual, por ejemplo al encontrar un objeto. Ese bucle no inicia otra iteración.

## Sintaxis exacta

```text
Break
```

## Parámetros


## Devuelve

No devuelve valor. No es una función: no asignes su resultado ni lo compares con True/False. Main calcula 8, 3 y 11 en los ejemplos.

## Comportamiento

- Escribe Break solo, sin argumentos, paréntesis ni UO. Bucles: For, For Each, While, Do/Loop y Repeat/Until. IF y Select Case no son destinos: se busca el bucle envolvente.
- Continúa después del bucle; los externos siguen. Ejecuta Finally y libera los recursos Using abandonados; los errores de limpieza pueden interrumpir el salto. No deshace acciones anteriores ni detiene otros scripts.
- Fuera de un bucle no hace nada y avisa con SC010. Un bucle en la rutina llamadora no cuenta. Para salir de una rutina: Return, Exit Sub, Exit Function; de Select: Exit Select.

## Ejemplos

### 1. Primer resultado

```vb
# items contiene 3, 8, 12; umbral 5. Al llegar a 8 asigna found=8 y termina For Each. No examina 12; sin coincidencias conserva -1.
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

**Explicación de los parámetros y la ejecución:**

items contiene 3, 8, 12; umbral 5. Al llegar a 8 asigna found=8 y termina For Each. No examina 12; sin coincidencias conserva -1.

### 2. Solo el bucle interno

```vb
# En cada uno de los tres grupos candidate=1 entra en Case 1. Break sale del For interno y omite count+=100; el externo continúa. Resultado 3.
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

**Explicación de los parámetros y la ejecución:**

En cada uno de los tres grupos candidate=1 entra en Case 1. Break sale del For interno y omite count+=100; el externo continúa. Resultado 3.

### 3. Ejecutar Finally

```vb
# El primer intento da attempts=1. Break omite +100, pero Finally da cleanup=1. Tras Do, Main devuelve 11.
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

**Explicación de los parámetros y la ejecución:**

El primer intento da attempts=1. Break omite +100, pero Finally da cleanup=1. Tras Do, Main devuelve 11.

<!-- implementation references (not callable script procedures):
Parsing/injection.g4: break / BREAK
Analysis/InvalidBreakVisitor.cs: VisitCodeBlock / VisitBreak
Runtime/Instructions/Generator.cs: AddTransfer
Runtime/Interpreter.cs: Transfer / Finally / Using disposal
-->

---

[ru](API-Basic-Break) · [en](API-Basic-Break-en) · [uk](API-Basic-Break-uk) · [de](API-Basic-Break-de) · [fr](API-Basic-Break-fr) · [it](API-Basic-Break-it) · [es](API-Basic-Break-es) · [zh-tw](API-Basic-Break-zh-tw) · [ja](API-Basic-Break-ja) · [ko](API-Basic-Break-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
