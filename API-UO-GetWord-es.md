# UO.GetWord

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Extrae una palabra o campo del texto, útil para coordenadas, prioridades y ajustes guardados del script.

## Sintaxis exacta

```text
UO.GetWord(value:String, wordIndex:Integer) -> String
UO.GetWord(value:String, wordIndex:Integer, delimiter:String) -> String
```

## Parámetros

- `value` — Cadena de entrada. Solo analiza este texto; no lee por sí misma diario, archivos, equipo ni mundo.
- `wordIndex` — Índice entero desde 0: 0 es la primera palabra, 1 la segunda. Un índice negativo o mayor o igual al número de palabras devuelve cadena vacía.
- `delimiter` — Separador opcional. Ausente, "" o un espacio " " significa cualquier espacio Unicode, incluidas tabulaciones y saltos de línea. Otro separador es una secuencia completa exacta: "::" significa dos puntos dobles consecutivos. Se eliminan partes vacías; las no vacías no se recortan.

## Devuelve

String: parte no vacía elegida, o "" si falta el índice. Es texto, no ID, type ni número; para números valida IsNumeric y convierte aparte.

## Comportamiento

- Operación local sin paquetes ni acciones de juego. GetWord/UO.GetWord y GetWordCount/UO.GetWordCount comparten respectivamente implementación. Cada llamada divide de nuevo todo el texto. Guarda el conteo antes del bucle; para análisis grandes repetidos conserva los campos en un array. No es CSV: las comillas no protegen separadores y las columnas vacías se pierden.
- [GetWord](API-GetWord-es) · [GetWordCount](API-GetWordCount-es) · [IsNumeric](API-IsNumeric-es)

### Funciones internas: de la llamada al resultado

Operación local sin paquetes ni acciones de juego. GetWord/UO.GetWord y GetWordCount/UO.GetWordCount comparten respectivamente implementación. Cada llamada divide de nuevo todo el texto. Guarda el conteo antes del bucle; para análisis grandes repetidos conserva los campos en un array. No es CSV: las comillas no protegen separadores y las columnas vacías se pierden.

#### 1. SplitWords

Cadena de entrada. Solo analiza este texto; no lee por sí misma diario, archivos, equipo ni mundo. Separador opcional. Ausente, "" o un espacio " " significa cualquier espacio Unicode, incluidas tabulaciones y saltos de línea. Otro separador es una secuencia completa exacta: "::" significa dos puntos dobles consecutivos. Se eliminan partes vacías; las no vacías no se recortan.

String[]

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `SplitWords`.

#### 2. GetWord

Índice entero desde 0: 0 es la primera palabra, 1 la segunda. Un índice negativo o mayor o igual al número de palabras devuelve cadena vacía.

String: parte no vacía elegida, o "" si falta el índice. Es texto, no ID, type ni número; para números valida IsNumeric y convierte aparte.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `GetWord`.




## Ejemplos

### UO.GetWord — 1

```vb
# UO.GetWord — 1
#
# Extrae una palabra o campo del texto, útil para coordenadas, prioridades y ajustes guardados
# del script.
#
# String: parte no vacía elegida, o "" si falta el índice. Es texto, no ID, type ni número; para
# números valida IsNumeric y convierte aparte.

SUB Main()
    # ReadX recibe "move   1445 1690", comprueba tres palabras y move. Índice 1 elige X; IsNumeric
    # valida el texto, CInt devuelve 1445. Solo interpreta un ajuste, no mueve al personaje. Entrada
    # inválida: -1.
    # ReadX también exige X entero en 0..65535 antes de CInt; rechaza NaN, infinito y fracciones.
    # Aquí no valida Y.

    RETURN ReadX("move   1445 1690")
END SUB

SUB ReadX(text)
    IF UO.GetWordCount(text) <> 3 THEN
        RETURN -1
    END IF
    IF UO.GetWord(text, 0) <> "move" THEN
        RETURN -1
    END IF
    VAR xText = UO.GetWord(text, 1)
    IF NOT IsNumeric(xText) THEN
        RETURN -1
    END IF
    VAR x = CDbl(xText)
    IF CStr(x) = "NaN" OR x < 0 OR x > 65535 THEN
        RETURN -1
    END IF
    IF x <> Fix(x) THEN
        RETURN -1
    END IF
    RETURN CInt(x)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ReadX recibe "move   1445 1690", comprueba tres palabras y move. Índice 1 elige X; IsNumeric valida el texto, CInt devuelve 1445. Solo interpreta un ajuste, no mueve al personaje. Entrada inválida: -1.
- ReadX también exige X entero en 0..65535 antes de CInt; rechaza NaN, infinito y fracciones. Aquí no valida Y.

### UO.GetWord — 2

```vb
# UO.GetWord — 2
#
# Extrae una palabra o campo del texto, útil para coordenadas, prioridades y ajustes guardados
# del script.
#
# String: parte no vacía elegida, o "" si falta el índice. Es texto, no ID, type ni número; para
# números valida IsNumeric y convierte aparte.

SUB Main()
    # PriorityAt recibe "mage||tank|archer|" e index=1. | elimina partes vacías: devuelve tank.
    # Nombres libres, sin registrar ClassMask ni revisar ropa. Cuenta y selecciona con las mismas
    # reglas.

    RETURN PriorityAt("mage||tank|archer|", 1)
END SUB

SUB PriorityAt(names, index)
    RETURN UO.GetWord(names, index, "|")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- PriorityAt recibe "mage||tank|archer|" e index=1. | elimina partes vacías: devuelve tank. Nombres libres, sin registrar ClassMask ni revisar ropa. Cuenta y selecciona con las mismas reglas.

### UO.GetWord — 3

```vb
# UO.GetWord — 3
#
# Extrae una palabra o campo del texto, útil para coordenadas, prioridades y ajustes guardados
# del script.
#
# String: parte no vacía elegida, o "" si falta el índice. Es texto, no ID, type ni número; para
# números valida IsNumeric y convierte aparte.

SUB Main()
    # ReadPlace divide "Britain::Bank:west" con ::. Índice 1 devuelve Bank:west conservando los dos
    # puntos simples internos. Sin exactamente dos partes no vacías devuelve "". Se conservan
    # espacios alrededor.

    RETURN ReadPlace("Britain::Bank:west")
END SUB

SUB ReadPlace(text)
    IF UO.GetWordCount(text, "::") <> 2 THEN
        RETURN ""
    END IF
    RETURN UO.GetWord(text, 1, "::")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ReadPlace divide "Britain::Bank:west" con ::. Índice 1 devuelve Bank:west conservando los dos puntos simples internos. Sin exactamente dos partes no vacías devuelve "". Se conservan espacios alrededor.

---

[ru](API-UO-GetWord) · [en](API-UO-GetWord-en) · [uk](API-UO-GetWord-uk) · [de](API-UO-GetWord-de) · [fr](API-UO-GetWord-fr) · [it](API-UO-GetWord-it) · [es](API-UO-GetWord-es) · [zh-tw](API-UO-GetWord-zh-tw) · [ja](API-UO-GetWord-ja) · [ko](API-UO-GetWord-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
