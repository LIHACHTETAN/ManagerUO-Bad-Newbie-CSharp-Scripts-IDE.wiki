# InStr

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Encuentra la primera aparición de texto, como el separador entre nombre y valor de un ajuste o una palabra en un mensaje ya leído.

## Sintaxis exacta

```text
InStr(start:Integer, value:String, search:String) -> Integer
InStr(value:String, search:String) -> Integer
```

## Parámetros

- `value` — Texto de entrada, por ejemplo un ajuste o una línea de diario ya leída. La función no lee el diario por sí misma.
- `search` — Subcadena buscada, incluso "". Para ignorar mayúsculas puedes aplicar LCase antes a ambos textos; no es un modo de la función.
- `start` — Primer argumento opcional de InStr(start,value,search), posición inclusiva desde 1. Omitido o start <= 1 significa el inicio. start > Len(value)+1 da 0.

## Devuelve

Integer: primera posición desde 1, o 0 sin coincidencia. Búsqueda vacía coincide en la posición elegida, incluso Len(value)+1. Es posición, no Boolean: 5 no es True (1). Comprueba result > 0.

## Comportamiento

- Procesamiento local sin paquetes ni acciones de juego; entrada sin cambios. Posiciones y longitudes cuentan unidades UTF-16: un emoji puede ocupar dos, no bytes UTF-8 ni caracteres visibles. Búsqueda exacta sensible a mayúsculas, sin argumentos extra de comparación o expresiones regulares.
- [InStr](API-InStr-es) · [InStrRev](API-InStrRev-es) · [mid](API-mid-es)

### Funciones internas: de la llamada al resultado

Procesamiento local sin paquetes ni acciones de juego; entrada sin cambios. Posiciones y longitudes cuentan unidades UTF-16: un emoji puede ocupar dos, no bytes UTF-8 ni caracteres visibles. Búsqueda exacta sensible a mayúsculas, sin argumentos extra de comparación o expresiones regulares.

#### 1. BasicInStr

Texto de entrada, por ejemplo un ajuste o una línea de diario ya leída. La función no lee el diario por sí misma. Subcadena buscada, incluso "". Para ignorar mayúsculas puedes aplicar LCase antes a ambos textos; no es un modo de la función. Primer argumento opcional de InStr(start,value,search), posición inclusiva desde 1. Omitido o start <= 1 significa el inicio. start > Len(value)+1 da 0.

Integer: primera posición desde 1, o 0 sin coincidencia. Búsqueda vacía coincide en la posición elegida, incluso Len(value)+1. Es posición, no Boolean: 5 no es True (1). Comprueba result > 0.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `BasicInStr`.




## Ejemplos

### InStr — 1

```vb
# InStr — 1
#
# Encuentra la primera aparición de texto, como el separador entre nombre y valor de un ajuste o
# una palabra en un mensaje ya leído.
#
# Integer: primera posición desde 1, o 0 sin coincidencia. Búsqueda vacía coincide en la
# posición elegida, incluso Len(value)+1. Es posición, no Boolean: 5 no es True (1). Comprueba
# result > 0.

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

### InStr — 2

```vb
# InStr — 2
#
# Encuentra la primera aparición de texto, como el separador entre nombre y valor de un ajuste o
# una palabra en un mensaje ya leído.
#
# Integer: primera posición desde 1, o 0 sin coincidencia. Búsqueda vacía coincide en la
# posición elegida, incluso Len(value)+1. Es posición, no Boolean: 5 no es True (1). Comprueba
# result > 0.

SUB Main()
    # CountMatches recibe text="aaaa", needle="aa" y devuelve 2 coincidencias sin solapamiento.
    # Siguiente inicio: p + Len(needle). needle vacío devuelve 0 para evitar bucle atascado; ninguna
    # coincidencia también da 0.

    RETURN CountMatches("aaaa", "aa")
END SUB

SUB CountMatches(text, needle)
    IF Len(needle) = 0 THEN
        RETURN 0
    END IF
    VAR start = 1
    VAR count = 0
    WHILE start <= Len(text)
        VAR p = InStr(start, text, needle)
        IF p = 0 THEN
            RETURN count
        END IF
        count = count + 1
        start = p + Len(needle)
    WEND
    RETURN count
END SUB
```

**Explicación de los parámetros y la ejecución:**

- CountMatches recibe text="aaaa", needle="aa" y devuelve 2 coincidencias sin solapamiento. Siguiente inicio: p + Len(needle). needle vacío devuelve 0 para evitar bucle atascado; ninguna coincidencia también da 0.

### InStr — 3

```vb
# InStr — 3
#
# Encuentra la primera aparición de texto, como el separador entre nombre y valor de un ajuste o
# una palabra en un mensaje ya leído.
#
# Integer: primera posición desde 1, o 0 sin coincidencia. Búsqueda vacía coincide en la
# posición elegida, incluso Len(value)+1. Es posición, no Boolean: 5 no es True (1). Comprueba
# result > 0.

SUB Main()
    # MentionsBackpack recibe el texto ya leído "You put logs in your backpack.". Tras LCase,
    # backpack en posición > 0 hace devolver 1. No confirma traslado: un mensaje negativo con la
    # misma palabra también coincide. Cambia la palabra para otros idiomas.

    RETURN MentionsBackpack("You put logs in your backpack.")
END SUB

SUB MentionsBackpack(text)
    RETURN InStr(LCase(text), "backpack") > 0
END SUB
```

**Explicación de los parámetros y la ejecución:**

- MentionsBackpack recibe el texto ya leído "You put logs in your backpack.". Tras LCase, backpack en posición > 0 hace devolver 1. No confirma traslado: un mensaje negativo con la misma palabra también coincide. Cambia la palabra para otros idiomas.

---

[ru](API-InStr) · [en](API-InStr-en) · [uk](API-InStr-uk) · [de](API-InStr-de) · [fr](API-InStr-fr) · [it](API-InStr-it) · [es](API-InStr-es) · [zh-tw](API-InStr-zh-tw) · [ja](API-InStr-ja) · [ko](API-InStr-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
