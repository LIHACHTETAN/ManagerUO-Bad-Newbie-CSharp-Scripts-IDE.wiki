# UO.SetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Escribe un ajuste para UO.GetGlobal. Volver a escribir la misma clave sustituye su valor.

## Sintaxis exacta

```text
UO.SetGlobal(GlobalRegion:Any, VarName:Any, VarValue:Any) -> Unit
UO.SetGlobal(name:String, value:Decimal) -> Unit
UO.SetGlobal(name:String, value:Integer) -> Unit
UO.SetGlobal(name:String, value:String) -> Unit
```

## Parámetros

- `name` — Nombre de la forma corta. Distingue mayúsculas: "Loot" y "loot" son claves distintas. No es una ruta de archivo.
- `GlobalRegion` — GlobalRegion es una etiqueta de región elegida por el usuario y VarName su clave. Ambas se convierten en texto y no distinguen mayúsculas. Se admiten 0 y 1, pero NO activan almacenamiento compartido entre perfiles ni en el servidor. No incluya el separador U+001F en los nombres.
- `VarName` — GlobalRegion es una etiqueta de región elegida por el usuario y VarName su clave. Ambas se convierten en texto y no distinguen mayúsculas. Se admiten 0 y 1, pero NO activan almacenamiento compartido entre perfiles ni en el servidor. No incluya el separador U+001F en los nombres.
- `value` — Valor que se guarda. La forma corta acepta String, Integer o Decimal, pero almacena texto. Sus variantes numéricas usan la cultura .NET actual; pase CStr(number) para texto numérico portable. VarValue de la forma regional también se convierte en texto.
- `VarValue` — Valor que se guarda. La forma corta acepta String, Integer o Decimal, pero almacena texto. Sus variantes numéricas usan la cultura .NET actual; pase CStr(number) para texto numérico portable. VarValue de la forma regional también se convierte en texto.

## Devuelve

Unit — sin valor de retorno. Llame en una línea separada, sin asignar el resultado ni compararlo con TRUE.

## Comportamiento

- Las formas corta y regional usan almacenes independientes en el estado del runtime actual. SetGlobal("x", value) no escribe en GetGlobal(0, "x"). Las instantáneas incluyen ambos, pero la llamada no escribe archivos: lo hace el guardado del perfil. Otros perfiles no reciben los valores automáticamente. VAR/Dim globales y GList son mecanismos distintos.
- Un "N/A" guardado en la forma corta o "" en la regional no se distingue de una clave ausente con GetGlobal solo. Evite esos marcadores como datos o añada una clave de presencia. Compruebe el texto antes de convertirlo en número.
- Valor que se guarda. La forma corta acepta String, Integer o Decimal, pero almacena texto. Sus variantes numéricas usan la cultura .NET actual; pase CStr(number) para texto numérico portable. VarValue de la forma regional también se convierte en texto.
- [UO.GetGlobal](API-UO-GetGlobal-es) · [UO.SetGlobal](API-UO-SetGlobal-es) · [UO.GListGet](API-UO-GListGet-es)
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Escribe un ajuste para UO.GetGlobal. Volver a escribir la misma clave sustituye su valor.

#### 1. SetGlobal

name, value

Globals bloquea su diccionario. SetGlobal convierte números en texto y escribe la clave exacta; GetGlobal la busca y devuelve "N/A" si falta.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; función `SetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName, VarValue

ExecuteClientApiCompatibility convierte argumentos con Text y une región y nombre mediante U+001F. GlobalVariables ignora mayúsculas. Escribir sustituye el valor; leer una clave ausente devuelve una cadena vacía.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture copia ambos diccionarios a una instantánea. Restore llama a Globals.Replace para nombres cortos y sustituye GlobalVariables para regiones. Se conservan las diferencias de mayúsculas en nombres cortos; este código no escribe directamente un archivo.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; función `Capture`.

Un "N/A" guardado en la forma corta o "" en la regional no se distingue de una clave ausente con GetGlobal solo. Evite esos marcadores como datos o añada una clave de presencia. Compruebe el texto antes de convertirlo en número.


## Ejemplos

### SetGlobal — 1

```vb
# SetGlobal — 1
#
# Escribe un ajuste para UO.GetGlobal. Volver a escribir la misma clave sustituye su valor.
#
# Unit — sin valor de retorno. Llame en una línea separada, sin asignar el resultado ni
# compararlo con TRUE.

SUB Main()
    # Demora: manual.delay es el nombre; 350/600 son milisegundos. IsNumeric comprueba antes de Val.
    # WAIT pausa únicamente este script, sin cambiar la velocidad de red.

    UO.SetGlobal("manual.delay", 350)
    UO.SetGlobal("manual.delay", 600)
    VAR text = UO.GetGlobal("manual.delay")
    IF IsNumeric(text) THEN
        WAIT(Val(text))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Demora: manual.delay es el nombre; 350/600 son milisegundos. IsNumeric comprueba antes de Val. WAIT pausa únicamente este script, sin cambiar la velocidad de red.

### SetGlobal — 2

```vb
# SetGlobal — 2
#
# Escribe un ajuste para UO.GetGlobal. Volver a escribir la misma clave sustituye su valor.
#
# Unit — sin valor de retorno. Llame en una línea separada, sin asignar el resultado ni
# compararlo con TRUE.

SUB Main()
    # Modo: manual y gather son regiones distintas, mode es la clave. MANUAL/MODE encuentra
    # manual/mode. Solo hide solicita Hiding; SetGlobal no realiza acciones de juego.

    UO.SetGlobal("manual", "mode", "idle")
    UO.SetGlobal("gather", "mode", "hide")
    UO.SetGlobal("MANUAL", "MODE", "hide")
    IF UO.GetGlobal("manual", "mode") = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Modo: manual y gather son regiones distintas, mode es la clave. MANUAL/MODE encuentra manual/mode. Solo hide solicita Hiding; SetGlobal no realiza acciones de juego.

### SetGlobal — 3

```vb
# SetGlobal — 3
#
# Escribe un ajuste para UO.GetGlobal. Volver a escribir la misma clave sustituye su valor.
#
# Unit — sin valor de retorno. Llame en una línea separada, sin asignar el resultado ni
# compararlo con TRUE.

SUB Main()
    # Se incluye toda ReadDelay(name, fallback): usa 350 ms si falta el valor, no es numérico o está
    # fuera de 50–5000. El bucle espera tres veces, no indefinidamente.

    UO.SetGlobal("manual.delay", "invalid")
    FOR VAR attempt = 1 TO 3
        WAIT(ReadDelay("manual.delay", 350))
    NEXT
END SUB

FUNCTION ReadDelay(name, fallback)
    VAR text = UO.GetGlobal(name)
    IF text = "N/A" THEN
        RETURN fallback
    END IF
    IF NOT IsNumeric(text) THEN
        RETURN fallback
    END IF
    VAR value = Val(text)
    IF value < 50 OR value > 5000 THEN
        RETURN fallback
    END IF
    RETURN value
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- Se incluye toda ReadDelay(name, fallback): usa 350 ms si falta el valor, no es numérico o está fuera de 50–5000. El bucle espera tres veces, no indefinidamente.

---

[ru](API-UO-SetGlobal) · [en](API-UO-SetGlobal-en) · [uk](API-UO-SetGlobal-uk) · [de](API-UO-SetGlobal-de) · [fr](API-UO-SetGlobal-fr) · [it](API-UO-SetGlobal-it) · [es](API-UO-SetGlobal-es) · [zh-tw](API-UO-SetGlobal-zh-tw) · [ja](API-UO-SetGlobal-ja) · [ko](API-UO-SetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
