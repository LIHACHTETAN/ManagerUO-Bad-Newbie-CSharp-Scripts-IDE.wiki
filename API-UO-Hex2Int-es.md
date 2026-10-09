# UO.Hex2Int

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Convierte un valor numérico o texto numérico a Integer.

## Sintaxis exacta

```text
UO.Hex2Int(value:Any) -> Integer
```

## Parámetros

- `value` — Texto Integer, Decimal, decimal o texto hex con 0x. Se permiten espacios alrededor de los bordes y del letrero. Las cadenas de alias "self"/"lasttarget" no están permitidas aquí.

## Devuelve

Integer con puntas 32; hex 0xFFFFFFFF da -1. Decimal se trunca a cero con una verificación de rango. Array y Unit en NumberConversions.ToInt dan 0.

## Comportamiento

- A pesar del nombre, se acepta texto decimal. El texto no válido indica FormatException, tipo no admitido: InvalidCastException; desbordamiento Decimal - error de conversión.
- Formato inverso - UO.Int2Hex. Una transformación no prueba la existencia de un objeto.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. Hex2Int

Convierte un valor numérico o texto numérico a Integer.

A pesar del nombre, se acepta texto decimal. El texto no válido indica FormatException, tipo no admitido: InvalidCastException; desbordamiento Decimal - error de conversión.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Hex2Int`.

#### 2. ToInt

A pesar del nombre, se acepta texto decimal. El texto no válido indica FormatException, tipo no admitido: InvalidCastException; desbordamiento Decimal - error de conversión.

Formato inverso - UO.Int2Hex. Una transformación no prueba la existencia de un objeto.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; función `ToInt`.

#### 3. TryStr2Int

Formato inverso - UO.Int2Hex. Una transformación no prueba la existencia de un objeto.

Integer con puntas 32; hex 0xFFFFFFFF da -1. Decimal se trunca a cero con una verificación de rango. Array y Unit en NumberConversions.ToInt dan 0.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/NumberConversions.cs`; función `TryStr2Int`.

Formato inverso - UO.Int2Hex. Una transformación no prueba la existencia de un objeto.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Convierte un valor numérico o texto numérico a Integer.
#
# Integer con puntas 32; hex 0xFFFFFFFF da -1. Decimal se trunca a cero con una verificación de rango.
# Array y Unit en NumberConversions.ToInt dan 0.

Sub Main()
    # Convierte un valor numérico o texto numérico a Integer.

    # Convierte un valor numérico o texto numérico a Integer.
    UO.Print(UO.Hex2Int("0x40001234"))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Convierte un valor numérico o texto numérico a Integer.

### Opción explícita

```vb
# Opción explícita
#
# Convierte un valor numérico o texto numérico a Integer.
#
# Integer con puntas 32; hex 0xFFFFFFFF da -1. Decimal se trunca a cero con una verificación de rango.
# Array y Unit en NumberConversions.ToInt dan 0.

Sub Main()
    # A pesar del nombre, se acepta texto decimal. El texto incorrecto indica FormatException,
    # tipo no compatible - InvalidCastException; desbordamiento Decimal - error de conversión.

    # A pesar del nombre, se acepta texto decimal. El texto no válido indica FormatException, tipo no admitido: InvalidCastException; desbordamiento Decimal - error de conversión.
    UO.Print(UO.Hex2Int("255"))
    UO.Print(UO.Hex2Int("0xFFFFFFFF"))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- A pesar del nombre, se acepta texto decimal. El texto no válido indica FormatException, tipo no admitido: InvalidCastException; desbordamiento Decimal - error de conversión.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Convierte un valor numérico o texto numérico a Integer.
#
# Integer con puntas 32; hex 0xFFFFFFFF da -1. Decimal se trunca a cero con una verificación de rango.
# Array y Unit en NumberConversions.ToInt dan 0.

Sub Main()
    # Formato inverso - UO.Int2Hex. Una transformación no prueba la existencia de un objeto.

    # Formato inverso - UO.Int2Hex. Una transformación no prueba la existencia de un objeto.
    Dim number = UO.Hex2Int("0x000000FF")
    UO.Print(UO.Int2Hex(number))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Formato inverso - UO.Int2Hex. Una transformación no prueba la existencia de un objeto.

---

[ru](API-UO-Hex2Int) · [en](API-UO-Hex2Int-en) · [uk](API-UO-Hex2Int-uk) · [de](API-UO-Hex2Int-de) · [fr](API-UO-Hex2Int-fr) · [it](API-UO-Hex2Int-it) · [es](API-UO-Hex2Int-es) · [zh-tw](API-UO-Hex2Int-zh-tw) · [ja](API-UO-Hex2Int-ja) · [ko](API-UO-Hex2Int-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
