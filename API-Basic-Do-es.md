# Do / Loop / While / Until / Repeat

ClassicUO • Basic

<!-- yoko-manual: 1 -->
<!-- yoko-language-guide: 1 -->
<!-- yoko-locale: es -->

Do comprueba antes o después del cuerpo. While repite si es verdadero; Until hasta que sea verdadero. Repeat … Until es la forma antigua admitida con comprobación final.

## Sintaxis exacta

```text
Do While condition
    statements
Loop
Do Until condition
    statements
Loop
Do
    statements
Loop While condition
Do
    statements
Loop Until condition
Do
    statements
Loop
Repeat
    statements
Until condition
Continue Do
Exit Do
Break
```

## Parámetros

- `condition / While / Until` — Expresión Boolean numérica 0/False o 1/True. While continúa si es verdadera; Until sale si es verdadera. Se reevalúa en cada comprobación; el texto no se convierte a Boolean.
- `position / Repeat` — Tras Do, la condición puede evitar la primera pasada. Tras Loop o Until de Repeat ocurre al menos una. Solo se permite una posición de condición. Do … Loop sin condición necesita una salida explícita.
- `statements / exit` — Cuerpo. Continue Do llega a la próxima comprobación; Exit Do sale del Do o Repeat más cercano. Break sale del bucle más interno de cualquier tipo. RETURN termina todo el procedimiento/función.

## Devuelve

Do, Loop, Repeat, Until y Exit Do no devuelven valores. Los ejemplos devuelven explícitamente Integer 1,33,83 desde Main: contadores combinados, no resultados Boolean de comandos.

## Comportamiento

- La preparación empareja bloques y valida transferencias. Condiciones al principio y al final del mismo Do producen SC020. El motor comprueba en la posición elegida y repite según While/Until.
- Continue Do comprueba también la condición final cuando existe; con condición inicial vuelve a la cabecera. Los Finally abandonados se ejecutan exactamente una vez antes de transferir.
- Repeat ejecuta primero: comprueba arrays vacíos antes de entrar. Sin plazo implícito. Para esperar al juego usa Wait y un límite temporal; pausa/parada siguen activas.
- Una condición LOOP UNTIL puede combinar comprobaciones: (A) OrElse (B) OrElse (C) sale si se cumple cualquiera; (A) AndAlso (B) exige ambas. Los paréntesis forman grupos. Es una expresión compuesta, no varias cláusulas UNTIL. OrElse y AndAlso omiten comprobaciones innecesarias. Para conjuntos grandes, recorra una List o un array en su propia función. Salir del bucle no desactiva UO.Follow: llame a UO.Follow(0), por ejemplo en Finally. El array stopConditions de Follow ofrece comprobaciones en segundo plano sin este bucle.

## Ejemplos

### 1. Antes o después

```vb
# ready=True ya satisface Until. Do Until ready no realiza pasadas: before=0. El segundo ciclo comprueba después de incrementar, así que after=1. Main devuelve before*10+after=1.
Option Explicit On
Sub Main()
    Var ready = True
    Var before = 0
    Var after = 0
    Do Until ready
        before += 1
    Loop
    Do
        after += 1
    Loop Until ready
    Return before * 10 + after
End Sub
```

**Explicación de los parámetros y la ejecución:**

ready=True ya satisface Until. Do Until ready no realiza pasadas: before=0. El segundo ciclo comprueba después de incrementar, así que after=1. Main devuelve before*10+after=1.

### 2. Intentos limitados con limpieza

```vb
# attempts empieza en 0 y aumenta en cada pasada. Los primeros dos Continue Do ejecutan Finally y comprueban attempts<4. En el tercer intento Exit Do también ejecuta Finally. attempts=3, cleanup=3 producen 33. Es una simulación local, no reintentos de red reales.
Option Explicit On
Sub Main()
    Var attempts = 0
    Var cleanup = 0
    Do
        Try
            attempts += 1
            If attempts < 3 Then
                Continue Do
            End If
            Exit Do
        Finally
            cleanup += 1
        End Try
    Loop While attempts < 4
    Return attempts * 10 + cleanup
End Sub
```

**Explicación de los parámetros y la ejecución:**

attempts empieza en 0 y aumenta en cada pasada. Los primeros dos Continue Do ejecutan Finally y comprueban attempts<4. En el tercer intento Exit Do también ejecuta Finally. attempts=3, cleanup=3 producen 33. Es una simulación local, no reintentos de red reales.

### 3. Bucle antiguo con marcador

```vb
# values=[3,5,0] no está vacío. Repeat lee, incrementa index y suma. Until termina en cero o en el límite del array; OrElse omite la segunda comprobación al encontrar cero. total=8 e index=3 producen 83.
Option Explicit On
Sub Main()
    Dim values[2]
    values[0] = 3
    values[1] = 5
    values[2] = 0
    Var index = 0
    Var value = 0
    Var total = 0
    Repeat
        value = values[index]
        index += 1
        total += value
    Until (value = 0) OrElse (index >= GetArrayLength(values))
    Return total * 10 + index
End Sub
```

**Explicación de los parámetros y la ejecución:**

values=[3,5,0] no está vacío. Repeat lee, incrementa index y suma. Until termina en cero o en el límite del array; OrElse omite la segunda comprobación al encontrar cero. total=8 e index=3 producen 83.

### 4. Tres motivos independientes para detenerse

```vb
# Simulación local sin esperas ni paquetes de juego: hp=100 es la salud, leaderVisible=True la visibilidad y elapsed=0 el tiempo transcurrido en milisegundos. Cada vuelta suma 250 a elapsed y resta 10 a hp. En la sexta vuelta hp=40: la primera condición es verdadera y se omiten las demás. Main devuelve 1500 milisegundos, no true. En el juego lea el estado actual e incluya una espera, como en el ejemplo de UO.Follow.
Option Explicit On
Sub Main()
    Var hp = 100
    Var leaderVisible = True
    Var elapsed = 0
    Do
        elapsed += 250
        hp -= 10
    Loop Until (hp <= 40) OrElse (Not leaderVisible) OrElse (elapsed >= 30000)
    Return elapsed
End Sub
```

**Explicación de los parámetros y la ejecución:**

Simulación local sin esperas ni paquetes de juego: hp=100 es la salud, leaderVisible=True la visibilidad y elapsed=0 el tiempo transcurrido en milisegundos. Cada vuelta suma 250 a elapsed y resta 10 a hp. En la sexta vuelta hp=40: la primera condición es verdadera y se omiten las demás. Main devuelve 1500 milisegundos, no true. En el juego lea el estado actual e incluya una espera, como en el ejemplo de UO.Follow.

<!-- implementation references (not callable script procedures):
Parsing/injection.g4
Analysis/LoopStructureValidator.cs
Runtime/Instructions/Generator.cs: Generate(DoLoopContext) / VisitStatement(Repeat/Until)
Runtime/Interpreter.cs: LoopConditionInstruction / Transfer
https://learn.microsoft.com/en-us/dotnet/visual-basic/language-reference/statements/do-loop-statement
-->

---

[ru](API-Basic-Do) · [en](API-Basic-Do-en) · [uk](API-Basic-Do-uk) · [de](API-Basic-Do-de) · [fr](API-Basic-Do-fr) · [it](API-Basic-Do-it) · [es](API-Basic-Do-es) · [zh-tw](API-Basic-Do-zh-tw) · [ja](API-Basic-Do-ja) · [ko](API-Basic-Do-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
