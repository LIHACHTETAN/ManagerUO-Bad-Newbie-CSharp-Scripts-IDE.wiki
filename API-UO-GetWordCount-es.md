# UO.GetWordCount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cuenta campos no vacíos para validar el número de coordenadas o limitar un bucle sobre una lista.

## Sintaxis exacta

```text
UO.GetWordCount(value:String) -> Integer
UO.GetWordCount(value:String, delimiter:String) -> Integer
```

## Parámetros

- `value` — Cadena de entrada. Solo analiza este texto; no lee por sí misma diario, archivos, equipo ni mundo.
- `delimiter` — Separador opcional. Ausente, "" o un espacio " " significa cualquier espacio Unicode, incluidas tabulaciones y saltos de línea. Otro separador es una secuencia completa exacta: "::" significa dos puntos dobles consecutivos. Se eliminan partes vacías; las no vacías no se recortan.

## Devuelve

Integer: número de partes no vacías. Entrada vacía o solo separadores dan 0. Es un contador, no Boolean: 2 también es válido; compara count > 0 o el número exacto necesario.

## Comportamiento

- Operación local sin paquetes ni acciones de juego. GetWord/UO.GetWord y GetWordCount/UO.GetWordCount comparten respectivamente implementación. Cada llamada divide de nuevo todo el texto. Guarda el conteo antes del bucle; para análisis grandes repetidos conserva los campos en un array. No es CSV: las comillas no protegen separadores y las columnas vacías se pierden.
- [GetWord](API-GetWord-es) · [GetWordCount](API-GetWordCount-es) · [IsNumeric](API-IsNumeric-es)

### Funciones internas: de la llamada al resultado

Operación local sin paquetes ni acciones de juego. GetWord/UO.GetWord y GetWordCount/UO.GetWordCount comparten respectivamente implementación. Cada llamada divide de nuevo todo el texto. Guarda el conteo antes del bucle; para análisis grandes repetidos conserva los campos en un array. No es CSV: las comillas no protegen separadores y las columnas vacías se pierden.

#### 1. SplitWords

Cadena de entrada. Solo analiza este texto; no lee por sí misma diario, archivos, equipo ni mundo. Separador opcional. Ausente, "" o un espacio " " significa cualquier espacio Unicode, incluidas tabulaciones y saltos de línea. Otro separador es una secuencia completa exacta: "::" significa dos puntos dobles consecutivos. Se eliminan partes vacías; las no vacías no se recortan.

String[]

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `SplitWords`.

#### 2. GetWordCount

Separador opcional. Ausente, "" o un espacio " " significa cualquier espacio Unicode, incluidas tabulaciones y saltos de línea. Otro separador es una secuencia completa exacta: "::" significa dos puntos dobles consecutivos. Se eliminan partes vacías; las no vacías no se recortan.

Integer: número de partes no vacías. Entrada vacía o solo separadores dan 0. Es un contador, no Boolean: 2 también es válido; compara count > 0 o el número exacto necesario.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `GetWordCount`.




## Ejemplos

### UO.GetWordCount — 1

```vb
# UO.GetWordCount — 1
#
# Cuenta campos no vacíos para validar el número de coordenadas o limitar un bucle sobre una
# lista.
#
# Integer: número de partes no vacías. Entrada vacía o solo separadores dan 0. Es un contador,
# no Boolean: 2 también es válido; compara count > 0 o el número exacto necesario.

SUB Main()
    # HasPoint recibe "1445 1690 0". Exactamente tres palabras numéricas dan 1; en otro caso 0.
    # Comprueba formato, no mapa, límites de coordenadas ni transitabilidad. GetWordCount devuelve
    # 3; el auxiliar produce el Boolean.
    # HasPoint también rechaza NaN e infinitos que IsNumeric puede aceptar. Admite fracciones
    # finitas; valida coordenadas enteras de juego aparte antes de moverte.

    RETURN HasPoint("1445 1690 0")
END SUB

SUB HasPoint(text)
    IF UO.GetWordCount(text) <> 3 THEN
        RETURN 0
    END IF
    VAR i = 0
    WHILE i < 3
        IF NOT IsNumeric(UO.GetWord(text, i)) THEN
            RETURN 0
        END IF
        VAR value = CStr(CDbl(UO.GetWord(text, i)))
        IF value = "NaN" OR value = "Infinity" OR value = "-Infinity" THEN
            RETURN 0
        END IF
        i = i + 1
    WEND
    RETURN 1
END SUB
```

**Explicación de los parámetros y la ejecución:**

- HasPoint recibe "1445 1690 0". Exactamente tres palabras numéricas dan 1; en otro caso 0. Comprueba formato, no mapa, límites de coordenadas ni transitabilidad. GetWordCount devuelve 3; el auxiliar produce el Boolean.
- HasPoint también rechaza NaN e infinitos que IsNumeric puede aceptar. Admite fracciones finitas; valida coordenadas enteras de juego aparte antes de moverte.

### UO.GetWordCount — 2

```vb
# UO.GetWordCount — 2
#
# Cuenta campos no vacíos para validar el número de coordenadas o limitar un bucle sobre una
# lista.
#
# Integer: número de partes no vacías. Entrada vacía o solo separadores dan 0. Es un contador,
# no Boolean: 2 también es válido; compara count > 0 o el número exacto necesario.

SUB Main()
    # JoinPriorities cuenta una vez las tres partes no vacías de "mage||tank|archer|", recorre 0..2
    # y devuelve "mage > tank > archer". Los | iniciales, finales o repetidos no crean prioridades.

    RETURN JoinPriorities("mage||tank|archer|")
END SUB

SUB JoinPriorities(names)
    VAR count = UO.GetWordCount(names, "|")
    VAR i = 0
    VAR result = ""
    WHILE i < count
        IF i > 0 THEN
            result = result + " > "
        END IF
        result = result + UO.GetWord(names, i, "|")
        i = i + 1
    WEND
    RETURN result
END SUB
```

**Explicación de los parámetros y la ejecución:**

- JoinPriorities cuenta una vez las tres partes no vacías de "mage||tank|archer|", recorre 0..2 y devuelve "mage > tank > archer". Los | iniciales, finales o repetidos no crean prioridades.

### UO.GetWordCount — 3

```vb
# UO.GetWordCount — 3
#
# Cuenta campos no vacíos para validar el número de coordenadas o limitar un bucle sobre una
# lista.
#
# Integer: número de partes no vacías. Entrada vacía o solo separadores dan 0. Es un contador,
# no Boolean: 2 también es válido; compara count > 0 o el número exacto necesario.

SUB Main()
    # CountPlaces recibe "Britain::Bank:west::". :: produce dos campos descartando el último vacío:
    # resultado 2. Un solo : en Bank:west no divide. Es un formato de ajuste propio, no una lista
    # integrada de ciudades.

    RETURN CountPlaces("Britain::Bank:west::")
END SUB

SUB CountPlaces(text)
    RETURN UO.GetWordCount(text, "::")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- CountPlaces recibe "Britain::Bank:west::". :: produce dos campos descartando el último vacío: resultado 2. Un solo : en Bank:west no divide. Es un formato de ajuste propio, no una lista integrada de ciudades.

---

[ru](API-UO-GetWordCount) · [en](API-UO-GetWordCount-en) · [uk](API-UO-GetWordCount-uk) · [de](API-UO-GetWordCount-de) · [fr](API-UO-GetWordCount-fr) · [it](API-UO-GetWordCount-it) · [es](API-UO-GetWordCount-es) · [zh-tw](API-UO-GetWordCount-zh-tw) · [ja](API-UO-GetWordCount-ja) · [ko](API-UO-GetWordCount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
