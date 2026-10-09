# UO.ScanInt

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Encuentra el primer número decimal/hex con signo en la cadena, comenzando en la posición.

## Sintaxis exacta

```text
UO.ScanInt(textValue:Any, startValue:Any) -> Integer
```

## Parámetros

- `textValue` — Envía mensajes de texto a través de ToString. Busca la primera coincidencia de la expresión regular [-+]?(?:0[xX][0-9A-Fa-f]+|\d+).
- `startValue` — Integer, posición cero UTF-16. Limitado a 0..text.Length; no es un índice de 1.

## Devuelve

Integer es el primer número de bits 32 reconocido. No hay coincidencias o el número no encaja - 0; un cero verdadero también da 0.

## Comportamiento

- Regex.Match se aplica a Substring(start). Si la primera coincidencia no logra convertir TryStr2Int, no se buscan los siguientes números. La parte fraccionaria, como .5, no está incluida en el token numérico.
- Un start negativo se convierte en 0, un start más allá del final de la línea se convierte en text.Length y el resultado es 0. La línea original no cambia.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ScanInt

Encuentra el primer número decimal/hex con signo en la cadena, comenzando en la posición.

Regex.Match se aplica a Substring(start). Si la primera coincidencia no logra convertir TryStr2Int, no se buscan los siguientes números. La parte fraccionaria, como .5, no está incluida en el token numérico.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ScanInt`.

#### 2. TryStr2Int

Regex.Match se aplica a Substring(start). Si la primera coincidencia no logra convertir TryStr2Int, no se buscan los siguientes números. La parte fraccionaria, como .5, no está incluida en el token numérico.

Integer es el primer número de bits 32 reconocido. No hay coincidencias o el número no encaja - 0; un cero verdadero también da 0.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; función `TryStr2Int`.

Un start negativo se convierte en 0, un start más allá del final de la línea se convierte en text.Length y el resultado es 0. La línea original no cambia.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Encuentra el primer número decimal/hex con signo en la cadena, comenzando en la posición.
#
# Integer es el primer número de bits 32 reconocido. No hay coincidencias o el número no encaja - 0;
# un cero verdadero también da 0.

Sub Main()
    # Encuentra el primer número decimal/hex con signo en la cadena, comenzando en la posición.

    # Encuentra el primer número decimal/hex con signo en la cadena, comenzando en la posición.
    UO.Print(UO.ScanInt("gold=123", 0))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Encuentra el primer número decimal/hex con signo en la cadena, comenzando en la posición.

### Opción explícita

```vb
# Opción explícita
#
# Encuentra el primer número decimal/hex con signo en la cadena, comenzando en la posición.
#
# Integer es el primer número de bits 32 reconocido. No hay coincidencias o el número no encaja - 0;
# un cero verdadero también da 0.

Sub Main()
    # Regex.Match se aplica a Substring(start). Si la primera coincidencia no logra convertir
    # TryStr2Int, los siguientes números no se buscan. La parte fraccionaria, como .5, no está incluida en el token numérico.

    # Regex.Match se aplica a Substring(start). Si la primera coincidencia no logra convertir TryStr2Int, no se buscan los siguientes números. La parte fraccionaria, como .5, no está incluida en el token numérico.
    UO.Print(UO.ScanInt("-7 0xFF", 3))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Regex.Match se aplica a Substring(start). Si la primera coincidencia no logra convertir TryStr2Int, no se buscan los siguientes números. La parte fraccionaria, como .5, no está incluida en el token numérico.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Encuentra el primer número decimal/hex con signo en la cadena, comenzando en la posición.
#
# Integer es el primer número de bits 32 reconocido. No hay coincidencias o el número no encaja - 0;
# un cero verdadero también da 0.

Sub Main()
    # Un start negativo se convierte en 0, un start más allá del final de la línea se convierte en text.Length y el resultado es 0. Originales
    # la línea no cambia.

    # Un start negativo se convierte en 0, un start más allá del final de la línea se convierte en text.Length y el resultado es 0. La línea original no cambia.
    Dim text = "count=0x20"
    Dim amount = UO.ScanInt(text, 6)
    UO.Print(amount)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Un start negativo se convierte en 0, un start más allá del final de la línea se convierte en text.Length y el resultado es 0. La línea original no cambia.

---

[ru](API-UO-ScanInt) · [en](API-UO-ScanInt-en) · [uk](API-UO-ScanInt-uk) · [de](API-UO-ScanInt-de) · [fr](API-UO-ScanInt-fr) · [it](API-UO-ScanInt-it) · [es](API-UO-ScanInt-es) · [zh-tw](API-UO-ScanInt-zh-tw) · [ja](API-UO-ScanInt-ja) · [ko](API-UO-ScanInt-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
