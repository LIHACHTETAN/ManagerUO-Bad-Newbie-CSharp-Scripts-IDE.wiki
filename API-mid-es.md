# mid

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Extrae parte del texto, como un valor de ajuste o un campo. Las dos formas del motor usan bases de índice distintas.

## Sintaxis exacta

```text
mid(str:String, start:Integer, length:Integer) -> String
mid(value:String, start:Integer) -> String
```

## Parámetros

- `value` — Texto de entrada, por ejemplo un ajuste o una línea de diario ya leída. La función no lee el diario por sí misma.
- `str` — Texto de entrada, por ejemplo un ajuste o una línea de diario ya leída. La función no lee el diario por sí misma.
- `start` — Mid(value,start) empieza en 1; start <= 1 indica el comienzo. Mid(str,start,length) usa índice desde 0; start negativo da "". Ajusta el índice al quitar el tercer argumento.
- `length` — Solo con tres argumentos: máximo de unidades UTF-16. length <= 0 da ""; longitud excesiva se limita al resto. Dos argumentos toman todo el resto.

## Devuelve

String: texto elegido o "" después del final. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Para p de InStr, incluye el carácter con Mid(text,p) o Mid(text,p-1,length). Después: Mid(text,p+1) o Mid(text,p,length).

## Comportamiento

- Procesamiento local sin paquetes ni acciones de juego; entrada sin cambios. Posiciones y longitudes cuentan unidades UTF-16: un emoji puede ocupar dos, no bytes UTF-8 ni caracteres visibles. Búsqueda exacta sensible a mayúsculas, sin argumentos extra de comparación o expresiones regulares.
- [InStr](API-InStr-es) · [InStrRev](API-InStrRev-es) · [mid](API-mid-es)

### Funciones internas: de la llamada al resultado

Procesamiento local sin paquetes ni acciones de juego; entrada sin cambios. Posiciones y longitudes cuentan unidades UTF-16: un emoji puede ocupar dos, no bytes UTF-8 ni caracteres visibles. Búsqueda exacta sensible a mayúsculas, sin argumentos extra de comparación o expresiones regulares.

#### 1. BasicMid

Texto de entrada, por ejemplo un ajuste o una línea de diario ya leída. La función no lee el diario por sí misma. Mid(value,start) empieza en 1; start <= 1 indica el comienzo. Mid(str,start,length) usa índice desde 0; start negativo da "". Ajusta el índice al quitar el tercer argumento.

String: texto elegido o "" después del final. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Para p de InStr, incluye el carácter con Mid(text,p) o Mid(text,p-1,length). Después: Mid(text,p+1) o Mid(text,p,length).

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `BasicMid`.

#### 2. Mid

Mid(value,start) empieza en 1; start <= 1 indica el comienzo. Mid(str,start,length) usa índice desde 0; start negativo da "". Ajusta el índice al quitar el tercer argumento. Solo con tres argumentos: máximo de unidades UTF-16. length <= 0 da ""; longitud excesiva se limita al resto. Dos argumentos toman todo el resto.

String: texto elegido o "" después del final. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Para p de InStr, incluye el carácter con Mid(text,p) o Mid(text,p-1,length). Después: Mid(text,p+1) o Mid(text,p,length).

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; función `Mid`.




## Ejemplos

### mid — 1

```vb
# mid — 1
#
# Extrae parte del texto, como un valor de ajuste o un campo. Las dos formas del motor usan
# bases de índice distintas.
#
# String: texto elegido o "" después del final. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Para
# p de InStr, incluye el carácter con Mid(text,p) o Mid(text,p-1,length). Después: Mid(text,p+1)
# o Mid(text,p,length).

SUB Main()
    # ReadSetting recibe "loot=gold". InStr encuentra = en 5; p < 2 rechaza = ausente o nombre
    # vacío. Mid(text,p+1) empieza en 6 y devuelve gold. Valor vacío permitido; no guarda ajustes.

    RETURN ReadSetting("loot=gold")
END SUB

SUB ReadSetting(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p + 1)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ReadSetting recibe "loot=gold". InStr encuentra = en 5; p < 2 rechaza = ausente o nombre vacío. Mid(text,p+1) empieza en 6 y devuelve gold. Valor vacío permitido; no guarda ajustes.

### mid — 2

```vb
# mid — 2
#
# Extrae parte del texto, como un valor de ajuste o un campo. Las dos formas del motor usan
# bases de índice distintas.
#
# String: texto elegido o "" después del final. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Para
# p de InStr, incluye el carácter con Mid(text,p) o Mid(text,p-1,length). Después: Mid(text,p+1)
# o Mid(text,p,length).

SUB Main()
    # ReadField recibe "qty=50;next". = en 4 y siguiente ; en 7. Mid de tres argumentos usa índice
    # cero p=4 tras = y longitud 7-4-1=2: "50". Sin conversión numérica. Separadores ausentes o
    # nombre vacío dan "".

    RETURN ReadField("qty=50;next")
END SUB

SUB ReadField(text)
    VAR p = InStr(text, "=")
    IF p < 2 THEN
        RETURN ""
    END IF
    VAR finish = InStr(p + 1, text, ";")
    IF finish = 0 THEN
        RETURN ""
    END IF
    RETURN Mid(text, p, finish - p - 1)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ReadField recibe "qty=50;next". = en 4 y siguiente ; en 7. Mid de tres argumentos usa índice cero p=4 tras = y longitud 7-4-1=2: "50". Sin conversión numérica. Separadores ausentes o nombre vacío dan "".

### mid — 3

```vb
# mid — 3
#
# Extrae parte del texto, como un valor de ajuste o un campo. Las dos formas del motor usan
# bases de índice distintas.
#
# String: texto elegido o "" después del final. Mid("abc",2) = "bc", Mid("abc",2,1) = "c". Para
# p de InStr, incluye el carácter con Mid(text,p) o Mid(text,p-1,length). Después: Mid(text,p+1)
# o Mid(text,p,length).

SUB Main()
    # UnpackPoint recibe "144516900", registro fijo de nueve unidades. Índices cero 0,4,8 y
    # longitudes 4,4,1 seleccionan X,Y,Z: "1445,1690,0". Otra longitud da "". Z tiene un dígito sin
    # signo en este ejemplo; no es formato general UO ni validación numérica.

    RETURN UnpackPoint("144516900")
END SUB

SUB UnpackPoint(record)
    IF Len(record) <> 9 THEN
        RETURN ""
    END IF
    VAR x = Mid(record, 0, 4)
    VAR y = Mid(record, 4, 4)
    VAR z = Mid(record, 8, 1)
    RETURN x + "," + y + "," + z
END SUB
```

**Explicación de los parámetros y la ejecución:**

- UnpackPoint recibe "144516900", registro fijo de nueve unidades. Índices cero 0,4,8 y longitudes 4,4,1 seleccionan X,Y,Z: "1445,1690,0". Otra longitud da "". Z tiene un dígito sin signo en este ejemplo; no es formato general UO ni validación numérica.

---

[ru](API-mid) · [en](API-mid-en) · [uk](API-mid-uk) · [de](API-mid-de) · [fr](API-mid-fr) · [it](API-mid-it) · [es](API-mid-es) · [zh-tw](API-mid-zh-tw) · [ja](API-mid-ja) · [ko](API-mid-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
