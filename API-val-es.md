# val

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Analiza la cadena completa como un número entero o una fracción.

## Sintaxis exacta

```text
val(str:String) -> Any
```

## Parámetros

- `str` — Texto numérico con signo opcional, espacios exteriores, punto decimal y exponente. Hex 0x no es compatible: use ASC(text,fallback) o UO.Hex2Int.

## Devuelve

Integer, si lograste desmontar Int32; en caso contrario Decimal, si fuera posible desmontar double; en caso contrario Integer 0. La entrada no válida no se puede distinguir por un resultado del número 0. Dentro de Decimal se utiliza el double, no el tipo financiero decimal.

## Comportamiento

- Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse.
- Las posiciones y longitudes de las líneas se cuentan en unidades de UTF-16. Un símbolo fuera de BMP, como emoji, ocupa dos unidades. Este no es el número de bytes UTF-8.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. Val

Analiza la cadena completa como un número entero o una fracción.

Formularios registrados:
```text
val(str:String) -> Any
```

Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse.

Fragmento probado C#:
```csharp
public static InjectionValue Val(string str)
        {
            if (int.TryParse(str, NumberStyles.Integer, CultureInfo.InvariantCulture, out var integer))
                return new InjectionValue(integer);
            else if (double.TryParse(str, NumberStyles.Float, CultureInfo.InvariantCulture, out var dec))
                return new InjectionValue(dec);

            return InjectionValue.Zero;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; función `Val`.

Integer, si lograste desmontar Int32; en caso contrario Decimal, si fuera posible desmontar double; en caso contrario Integer 0. La entrada no válida no se puede distinguir por un resultado del número 0. Dentro de Decimal se utiliza el double, no el tipo financiero decimal.


## Ejemplos

### Cantidad entera

```vb
# Cantidad entera
#
# Analiza la cadena completa como un número entero o una fracción.
#
# Integer, si lograste desmontar Int32; en caso contrario Decimal, si fuera posible desmontar double; de lo contrario
# Integer 0. La entrada no válida no se puede distinguir por un resultado del número 0. Dentro de Decimal
# Se utiliza double, no el tipo financiero decimal.

SUB Main()
    # Toda la línea cabe en Int32.
    # Resultado esperado: 350 (Integer). result almacena el resultado de la expresión; Solo Print
    # lo muestra.

    VAR result = val('350')
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Toda la línea cabe en Int32.
- Resultado esperado: 350 (Integer). result almacena el resultado de la expresión; Print solo lo muestra.

### Fracción con exponente

```vb
# Fracción con exponente
#
# Analiza la cadena completa como un número entero o una fracción.
#
# Integer, si lograste desmontar Int32; en caso contrario Decimal, si fuera posible desmontar double; de lo contrario
# Integer 0. La entrada no válida no se puede distinguir por un resultado del número 0. Dentro de Decimal
# Se utiliza double, no el tipo financiero decimal.

SUB Main()
    # El exponente está permitido para análisis fraccionario; Se utiliza punto.
    # Resultado esperado: 125 (Decimal). result almacena el resultado de la expresión; Solo Print
    # lo muestra.

    VAR result = val('1.25e2')
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El exponente está permitido para análisis fraccionario; Se utiliza punto.
- Resultado esperado: 125 (Decimal). result almacena el resultado de la expresión; Print solo lo muestra.

### Texto con un sufijo extraño

```vb
# Texto con un sufijo extraño
#
# Analiza la cadena completa como un número entero o una fracción.
#
# Integer, si lograste desmontar Int32; en caso contrario Decimal, si fuera posible desmontar double; de lo contrario
# Integer 0. La entrada no válida no se puede distinguir por un resultado del número 0. Dentro de Decimal
# Se utiliza double, no el tipo financiero decimal.

SUB Main()
    # A diferencia de algunas implementaciones de BASIC, el prefijo 50 no se extrae por separado.
    # Resultado esperado: 0 (Integer). result almacena el resultado de la expresión; Solo Print
    # lo muestra.

    VAR result = val('50 items')
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- A diferencia de algunas implementaciones de BASIC, el prefijo 50 no se extrae por separado.
- Resultado esperado: 0 (Integer). result almacena el resultado de la expresión; Print solo lo muestra.

---

[ru](API-val) · [en](API-val-en) · [uk](API-val-uk) · [de](API-val-de) · [fr](API-val-fr) · [it](API-val-it) · [es](API-val-es) · [zh-tw](API-val-zh-tw) · [ja](API-val-ja) · [ko](API-val-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
