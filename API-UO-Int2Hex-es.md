# UO.Int2Hex

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Formatea Integer como cadena hexadecimal serial.

## Sintaxis exacta

```text
UO.Int2Hex(value:Any) -> String
```

## Parámetros

- `value` — Integer o texto numérico/hex; Decimal se trunca a cero con una comprobación de desbordamiento. No se puede encontrar el alias del objeto.

## Devuelve

String "0xXXXXXXXX": ocho dígitos hex, todos los bits 32 Integer. Un valor negativo se representa en complemento a dos.

## Comportamiento

- NumberConversions.ToInt realiza la conversión, luego ToHex usa el formato X8. Por ejemplo, -1 da "0xFFFFFFFF". El texto numérico no válido provoca un error; Esta no es una prueba de la existencia de serial.
- Para representar un número, la conversión es suficiente; La presencia del objeto se comprueba por separado mediante UO.Exists.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. Int2Hex

Formatea Integer como cadena hexadecimal serial.

NumberConversions.ToInt realiza la conversión, luego ToHex usa el formato X8. Por ejemplo, -1 da "0xFFFFFFFF". El texto numérico no válido provoca un error; Esta no es una prueba de la existencia de serial.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Int2Hex`.

#### 2. ToInt

NumberConversions.ToInt realiza la conversión, luego ToHex usa el formato X8. Por ejemplo, -1 da "0xFFFFFFFF". El texto numérico no válido provoca un error; Esta no es una prueba de la existencia de serial.

Para representar un número, la conversión es suficiente; La presencia del objeto se comprueba por separado mediante UO.Exists.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; función `ToInt`.

#### 3. ToHex

Para representar un número, la conversión es suficiente; La presencia del objeto se comprueba por separado mediante UO.Exists.

String "0xXXXXXXXX": ocho dígitos hex, todos los bits 32 Integer. Un valor negativo se representa en complemento a dos.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; función `ToHex`.

Para representar un número, la conversión es suficiente; La presencia del objeto se comprueba por separado mediante UO.Exists.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Formatea Integer como cadena hexadecimal serial.
#
# String "0xXXXXXXXX": ocho dígitos hex, todos los bits 32 Integer. Valor negativo representado
# en código adicional.

Sub Main()
    # Formatea Integer como cadena hexadecimal serial.

    # Formatea Integer como cadena hexadecimal serial.
    UO.Print(UO.Int2Hex(1073746484))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Formatea Integer como cadena hexadecimal serial.

### Opción explícita

```vb
# Opción explícita
#
# Formatea Integer como cadena hexadecimal serial.
#
# String "0xXXXXXXXX": ocho dígitos hex, todos los bits 32 Integer. Valor negativo representado
# en código adicional.

Sub Main()
    # NumberConversions.ToInt realiza la conversión, luego ToHex usa el formato X8. por ejemplo
    # -1 da "0xFFFFFFFF". El texto numérico no válido provoca un error; esto no es un control de existencia
    # serial.

    # NumberConversions.ToInt realiza la conversión, luego ToHex usa el formato X8. Por ejemplo, -1 da "0xFFFFFFFF". El texto numérico no válido provoca un error; Esta no es una prueba de la existencia de serial.
    UO.Print(UO.Int2Hex(-1))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- NumberConversions.ToInt realiza la conversión, luego ToHex usa el formato X8. Por ejemplo, -1 da "0xFFFFFFFF". El texto numérico no válido provoca un error; Esta no es una prueba de la existencia de serial.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Formatea Integer como cadena hexadecimal serial.
#
# String "0xXXXXXXXX": ocho dígitos hex, todos los bits 32 Integer. Valor negativo representado
# en código adicional.

Sub Main()
    # Para representar un número, la conversión es suficiente; se comprueba la presencia del objeto UO.Exists
    # por separado.

    # Para representar un número, la conversión es suficiente; La presencia del objeto se comprueba por separado mediante UO.Exists.
    Dim encoded = UO.Int2Hex(255)
    UO.Print(encoded)
    UO.Print(UO.Hex2Int(encoded))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Para representar un número, la conversión es suficiente; La presencia del objeto se comprueba por separado mediante UO.Exists.

---

[ru](API-UO-Int2Hex) · [en](API-UO-Int2Hex-en) · [uk](API-UO-Int2Hex-uk) · [de](API-UO-Int2Hex-de) · [fr](API-UO-Int2Hex-fr) · [it](API-UO-Int2Hex-it) · [es](API-UO-Int2Hex-es) · [zh-tw](API-UO-Int2Hex-zh-tw) · [ja](API-UO-Int2Hex-ja) · [ko](API-UO-Int2Hex-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
