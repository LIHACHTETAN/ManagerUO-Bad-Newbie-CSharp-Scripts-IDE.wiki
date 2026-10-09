# Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Da formato a un número entero a texto hexadecimal.

## Sintaxis exacta

```text
Hex(value:Integer) -> String
```

## Parámetros

- `value` — Entero con signo Int32. Los valores negativos están representados por sus bits 32 en complemento a dos.

## Devuelve

String - números 0..9/A..F sin el prefijo 0x y sin un ancho mínimo fijo. Hex(0) da "0", Hex(-1) - "FFFFFFFF". Esto es texto, no graphic ni serial en sí.

## Comportamiento

- Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse.
- Las posiciones y longitudes de las líneas se cuentan en unidades de UTF-16. Un símbolo fuera de BMP, como emoji, ocupa dos unidades. Este no es el número de bytes UTF-8.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. Register

Da formato a un número entero a texto hexadecimal. Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse. Las posiciones y longitudes de las líneas se cuentan en unidades de UTF-16. Un símbolo fuera de BMP, como emoji, ocupa dos unidades. Este no es el número de bytes UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("IsNumeric", (Func<InjectionValue, int>)BasicIsNumeric));
            metadata.Add(new NativeSubrutineDefinition("Hex", (Func<int, string>)(value => value.ToString("X", CultureInfo.InvariantCulture))));
            metadata.Add(new NativeSubrutineDefinition("Sin", 1,
                values => new InjectionValue(Math.Sin(BasicDouble(values[0]))), new[] { "radians" },
                new[] { "CALCULATION -> Math.Sin(radians)",
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `Register`.

Resultado del comando externo: String - números 0..9/A..F sin el prefijo 0x y sin un ancho mínimo fijo. Hex(0) da "0", Hex(-1) - "FFFFFFFF". Esto es texto, no graphic ni serial en sí.


## Ejemplos

### Gráfico type como hex

```vb
# Gráfico type como hex
#
# Da formato a un número entero a texto hexadecimal.
#
# String - números 0..9/A..F sin el prefijo 0x y sin un ancho mínimo fijo. Hex(0) da "0",
# Hex(-1) - "FFFFFFFF". Esto es texto, no graphic ni serial en sí.

SUB Main()
    # 3821 es el valor decimal de 0x0EED.
    # Resultado esperado: cadena EED. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # 3821 es el valor decimal de 0x0EED.
    VAR result = Hex(3821)
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 3821 es el valor decimal de 0x0EED.
- Resultado esperado: cadena EED. result almacena el resultado de la expresión; Print solo lo muestra.

### Agregar prefijo para la salida serial

```vb
# Agregar prefijo para la salida serial
#
# Da formato a un número entero a texto hexadecimal.
#
# String - números 0..9/A..F sin el prefijo 0x y sin un ancho mínimo fijo. Hex(0) da "0",
# Hex(-1) - "FFFFFFFF". Esto es texto, no graphic ni serial en sí.

SUB Main()
    # El prefijo se añade explícitamente; El número guarda todos los bits 32.
    # Resultado esperado: cadena 0x40001234. result almacena el resultado de la expresión; Print
    # solo lo muestra.

    # El prefijo se añade explícitamente; El número guarda todos los bits 32.
    VAR result = '0x' + Hex(0x40001234)
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El prefijo se añade explícitamente; El número guarda todos los bits 32.
- Resultado esperado: cadena 0x40001234. result almacena el resultado de la expresión; Print solo lo muestra.

### Valor negativo firmado

```vb
# Valor negativo firmado
#
# Da formato a un número entero a texto hexadecimal.
#
# String - números 0..9/A..F sin el prefijo 0x y sin un ancho mínimo fijo. Hex(0) da "0",
# Hex(-1) - "FFFFFFFF". Esto es texto, no graphic ni serial en sí.

SUB Main()
    # -1 se representa como los ocho dígitos hex del bicomplementario Int32.
    # Resultado esperado: cadena FFFFFFFF. result almacena el resultado de la expresión; Print solo
    # lo muestra.

    # -1 se representa como los ocho dígitos hex del bicomplementario Int32.
    VAR result = Hex(-1)
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- -1 se representa como los ocho dígitos hex del bicomplementario Int32.
- Resultado esperado: cadena FFFFFFFF. result almacena el resultado de la expresión; Print solo lo muestra.

---

[ru](API-Hex) · [en](API-Hex-en) · [uk](API-Hex-uk) · [de](API-Hex-de) · [fr](API-Hex-fr) · [it](API-Hex-it) · [es](API-Hex-es) · [zh-tw](API-Hex-zh-tw) · [ja](API-Hex-ja) · [ko](API-Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
