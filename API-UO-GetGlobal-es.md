# UO.GetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee un ajuste del script identificado por nombre, como una demora o un modo. Este almacenamiento API es independiente de las variables BASIC.

## Sintaxis exacta

```text
UO.GetGlobal(GlobalRegion:Any, VarName:Any) -> Any
UO.GetGlobal(name:String) -> String
```

## Parámetros

- `name` — Nombre de la forma corta. Distingue mayúsculas: "Loot" y "loot" son claves distintas. No es una ruta de archivo.
- `GlobalRegion` — GlobalRegion es una etiqueta de región elegida por el usuario y VarName su clave. Ambas se convierten en texto y no distinguen mayúsculas. Se admiten 0 y 1, pero NO activan almacenamiento compartido entre perfiles ni en el servidor. No incluya el separador U+001F en los nombres.
- `VarName` — GlobalRegion es una etiqueta de región elegida por el usuario y VarName su clave. Ambas se convierten en texto y no distinguen mayúsculas. Se admiten 0 y 1, pero NO activan almacenamiento compartido entre perfiles ni en el servidor. No incluya el separador U+001F en los nombres.

## Devuelve

Siempre String: GetGlobal(name) devuelve texto o "N/A" si falta la clave. GetGlobal(GlobalRegion, VarName) devuelve realmente texto o "", aunque esté registrada como Any. No es Boolean ni un número restaurado automáticamente.

## Comportamiento

- Las formas corta y regional usan almacenes independientes en el estado del runtime actual. SetGlobal("x", value) no escribe en GetGlobal(0, "x"). Las instantáneas incluyen ambos, pero la llamada no escribe archivos: lo hace el guardado del perfil. Otros perfiles no reciben los valores automáticamente. VAR/Dim globales y GList son mecanismos distintos.
- Un "N/A" guardado en la forma corta o "" en la regional no se distingue de una clave ausente con GetGlobal solo. Evite esos marcadores como datos o añada una clave de presencia. Compruebe el texto antes de convertirlo en número.
- Valor que se guarda. La forma corta acepta String, Integer o Decimal, pero almacena texto. Sus variantes numéricas usan la cultura .NET actual; pase CStr(number) para texto numérico portable. VarValue de la forma regional también se convierte en texto.
- [UO.GetGlobal](API-UO-GetGlobal-es) · [UO.SetGlobal](API-UO-SetGlobal-es) · [UO.GListGet](API-UO-GListGet-es)

### Funciones internas: de la llamada al resultado

Lee un ajuste del script identificado por nombre, como una demora o un modo. Este almacenamiento API es independiente de las variables BASIC.

#### 1. GetGlobal

name

Globals bloquea su diccionario. SetGlobal convierte números en texto y escribe la clave exacta; GetGlobal la busca y devuelve "N/A" si falta.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; función `GetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName

ExecuteClientApiCompatibility convierte argumentos con Text y une región y nombre mediante U+001F. GlobalVariables ignora mayúsculas. Escribir sustituye el valor; leer una clave ausente devuelve una cadena vacía.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture copia ambos diccionarios a una instantánea. Restore llama a Globals.Replace para nombres cortos y sustituye GlobalVariables para regiones. Se conservan las diferencias de mayúsculas en nombres cortos; este código no escribe directamente un archivo.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; función `Capture`.

Un "N/A" guardado en la forma corta o "" en la regional no se distingue de una clave ausente con GetGlobal solo. Evite esos marcadores como datos o añada una clave de presencia. Compruebe el texto antes de convertirlo en número.


## Ejemplos

### GetGlobal — 1

```vb
# GetGlobal — 1
#
# Lee un ajuste del script identificado por nombre, como una demora o un modo. Este
# almacenamiento API es independiente de las variables BASIC.
#
# Siempre String: GetGlobal(name) devuelve texto o "N/A" si falta la clave.
# GetGlobal(GlobalRegion, VarName) devuelve realmente texto o "", aunque esté registrada como
# Any. No es Boolean ni un número restaurado automáticamente.

SUB Main()
    # Demora: manual.delay es el nombre; 350/600 son milisegundos. IsNumeric comprueba antes de Val.
    # WAIT pausa únicamente este script, sin cambiar la velocidad de red.

    VAR text = UO.GetGlobal("manual.delay")
    VAR delayMs = 350
    IF text <> "N/A" AND IsNumeric(text) THEN
        VAR parsed = Val(text)
        IF parsed >= 50 AND parsed <= 5000 THEN
            delayMs = parsed
        END IF
    END IF
    WAIT(delayMs)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Demora: manual.delay es el nombre; 350/600 son milisegundos. IsNumeric comprueba antes de Val. WAIT pausa únicamente este script, sin cambiar la velocidad de red.

### GetGlobal — 2

```vb
# GetGlobal — 2
#
# Lee un ajuste del script identificado por nombre, como una demora o un modo. Este
# almacenamiento API es independiente de las variables BASIC.
#
# Siempre String: GetGlobal(name) devuelve texto o "N/A" si falta la clave.
# GetGlobal(GlobalRegion, VarName) devuelve realmente texto o "", aunque esté registrada como
# Any. No es Boolean ni un número restaurado automáticamente.

SUB Main()
    # Modo: manual y gather son regiones distintas, mode es la clave. MANUAL/MODE encuentra
    # manual/mode. Solo hide solicita Hiding; SetGlobal no realiza acciones de juego.

    UO.SetGlobal("manual", "mode", "hide")
    UO.SetGlobal("gather", "mode", "idle")
    VAR mode = UO.GetGlobal("MANUAL", "MODE")
    IF mode = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Modo: manual y gather son regiones distintas, mode es la clave. MANUAL/MODE encuentra manual/mode. Solo hide solicita Hiding; SetGlobal no realiza acciones de juego.

### GetGlobal — 3

```vb
# GetGlobal — 3
#
# Lee un ajuste del script identificado por nombre, como una demora o un modo. Este
# almacenamiento API es independiente de las variables BASIC.
#
# Siempre String: GetGlobal(name) devuelve texto o "N/A" si falta la clave.
# GetGlobal(GlobalRegion, VarName) devuelve realmente texto o "", aunque esté registrada como
# Any. No es Boolean ni un número restaurado automáticamente.

SUB Main()
    # Se incluye toda ReadDelay(name, fallback): usa 350 ms si falta el valor, no es numérico o está
    # fuera de 50–5000. El bucle espera tres veces, no indefinidamente.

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

[ru](API-UO-GetGlobal) · [en](API-UO-GetGlobal-en) · [uk](API-UO-GetGlobal-uk) · [de](API-UO-GetGlobal-de) · [fr](API-UO-GetGlobal-fr) · [it](API-UO-GetGlobal-it) · [es](API-UO-GetGlobal-es) · [zh-tw](API-UO-GetGlobal-zh-tw) · [ja](API-UO-GetGlobal-ja) · [ko](API-UO-GetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
