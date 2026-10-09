# BasicMod

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Calcula el resto de una división de números enteros. BASIC también utiliza el operador Mod.

## Sintaxis exacta

```text
BasicMod(numerator:Integer, denominator:Integer) -> Integer
```

## Parámetros

- `numerator` — El entero con signo int32 es el dividendo.
- `denominator` — El entero con signo int32 es un divisor. Cero provoca el error BASIC Mod cannot divide by zero.

## Devuelve

Integer - resto. El signo del resto distinto de cero coincide con el signo del dividendo. El divisor -1 da 0, incluido el mínimo int32.

## Comportamiento

- Se calcula localmente, sin esperar respuesta del servidor.
- Decimal se almacena como double en este idioma: puede haber un error de aritmética binaria. Este no es un tipo financiero decimal .NET decimal.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. BasicMod

Calcula el resto de una división de números enteros. BASIC también utiliza el operador Mod. Las ramas de error arrojan NativeSubrutineException: las condiciones se dan en el código. Se calcula localmente, sin esperar respuesta del servidor. Decimal se almacena como double en este idioma: puede haber un error de aritmética binaria. Este no es un tipo financiero decimal .NET decimal.

```csharp
private static int BasicMod(int numerator, int denominator)
        {
            if (denominator == 0) throw new NativeSubrutineException("BASIC Mod cannot divide by zero.");
            return denominator == -1 ? 0 : numerator % denominator;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `BasicMod`.

Resultado del comando externo: Integer - resto. El signo del resto distinto de cero coincide con el signo del dividendo. El divisor -1 da 0, incluido el mínimo int32.


## Ejemplos

### Resto de la división

```vb
# Resto de la división
#
# Calcula el resto de una división de números enteros. BASIC también utiliza el operador Mod.
#
# Integer - resto. El signo del resto distinto de cero coincide con el signo del dividendo. El
# divisor -1 da 0, incluido el mínimo int32.

SUB Main()
    # numerator=17, denominator=5: 17=3*5+2.
    # Resultado esperado: 2. value almacena el valor devuelto; Print solo lo genera.

    # numerator=17, denominator=5: 17=3*5+2.
    VAR value = BasicMod(17, 5)
    UO.Print(STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- numerator=17, denominator=5: 17=3*5+2.
- Resultado esperado: 2. value almacena el valor devuelto; Print solo lo genera.

### Dividendo negativo

```vb
# Dividendo negativo
#
# Calcula el resto de una división de números enteros. BASIC también utiliza el operador Mod.
#
# Integer - resto. El signo del resto distinto de cero coincide con el signo del dividendo. El
# divisor -1 da 0, incluido el mínimo int32.

SUB Main()
    # numerator=-17, denominator=5. Este es un resto, y no siempre positivo modulo.
    # Resultado esperado: -2. value almacena el valor devuelto; Print solo lo genera.

    # numerator=-17, denominator=5. Este es un resto, y no siempre positivo modulo.
    VAR value = BasicMod(-17, 5)
    UO.Print(STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- numerator=-17, denominator=5. Este es un resto, y no siempre positivo modulo.
- Resultado esperado: -2. value almacena el valor devuelto; Print solo lo genera.

### Realice la acción una vez cada cinco ciclos.

```vb
# Realice la acción una vez cada cinco ciclos.
#
# Calcula el resto de una división de números enteros. BASIC también utiliza el operador Mod.
#
# Integer - resto. El signo del resto distinto de cero coincide con el signo del dividendo. El
# divisor -1 da 0, incluido el mínimo int32.

SUB Main()
    # numerator=i - número de iteración, denominator=5 - punto.
    # Los mensajes aparecen cuando i=5 y i=10. El bucle es finito y no mueve nada en el juego.

    # numerator=i - número de iteración, denominator=5 - punto.
    VAR i = 0
    FOR i = 1 TO 10
        IF BasicMod(i, 5) = 0 THEN
            UO.Print('Checkpoint: ' + STR(i))
        END IF
    NEXT
END SUB
```

**Explicación de los parámetros y la ejecución:**

- numerator=i - número de iteración, denominator=5 - punto.
- Los mensajes aparecen cuando i=5 y i=10. El bucle es finito y no mueve nada en el juego.

---

[ru](API-BasicMod) · [en](API-BasicMod-en) · [uk](API-BasicMod-uk) · [de](API-BasicMod-de) · [fr](API-BasicMod-fr) · [it](API-BasicMod-it) · [es](API-BasicMod-es) · [zh-tw](API-BasicMod-zh-tw) · [ja](API-BasicMod-ja) · [ko](API-BasicMod-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
