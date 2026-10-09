# InStrRev

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Encuentra la última aparición de texto, útil para separar nombre de archivo, extensión o última parte de una categoría.

## Sintaxis exacta

```text
InStrRev(value:String, search:String) -> Integer
```

## Parámetros

- `value` — Texto de entrada, por ejemplo un ajuste o una línea de diario ya leída. La función no lee el diario por sí misma.
- `search` — Subcadena buscada, incluso "". Para ignorar mayúsculas puedes aplicar LCase antes a ambos textos; no es un modo de la función.

## Devuelve

Integer: última posición desde 1, o 0 sin coincidencia. Búsqueda vacía da Len(value)+1, incluso 1 con texto vacío. Solo dos argumentos, sin posición inicial separada. Comprueba result > 0, no igualdad con True.

## Comportamiento

- Procesamiento local sin paquetes ni acciones de juego; entrada sin cambios. Posiciones y longitudes cuentan unidades UTF-16: un emoji puede ocupar dos, no bytes UTF-8 ni caracteres visibles. Búsqueda exacta sensible a mayúsculas, sin argumentos extra de comparación o expresiones regulares.
- [InStr](API-InStr-es) · [InStrRev](API-InStrRev-es) · [mid](API-mid-es)

### Funciones internas: de la llamada al resultado

Procesamiento local sin paquetes ni acciones de juego; entrada sin cambios. Posiciones y longitudes cuentan unidades UTF-16: un emoji puede ocupar dos, no bytes UTF-8 ni caracteres visibles. Búsqueda exacta sensible a mayúsculas, sin argumentos extra de comparación o expresiones regulares.

#### 1. BasicInStrRev

Texto de entrada, por ejemplo un ajuste o una línea de diario ya leída. La función no lee el diario por sí misma. Subcadena buscada, incluso "". Para ignorar mayúsculas puedes aplicar LCase antes a ambos textos; no es un modo de la función.

Integer: última posición desde 1, o 0 sin coincidencia. Búsqueda vacía da Len(value)+1, incluso 1 con texto vacío. Solo dos argumentos, sin posición inicial separada. Comprueba result > 0, no igualdad con True.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `BasicInStrRev`.




## Ejemplos

### InStrRev — 1

```vb
# InStrRev — 1
#
# Encuentra la última aparición de texto, útil para separar nombre de archivo, extensión o
# última parte de una categoría.
#
# Integer: última posición desde 1, o 0 sin coincidencia. Búsqueda vacía da Len(value)+1,
# incluso 1 con texto vacío. Solo dos argumentos, sin posición inicial separada. Comprueba
# result > 0, no igualdad con True.

SUB Main()
    # FileName recibe "Scripts/harvest.sc", compara las últimas posiciones de / y barra inversa
    # Chr(92), y toma el texto posterior a la mayor: harvest.sc. Sin separador devuelve todo; con
    # separador final "". No abre archivos.

    RETURN FileName("Scripts/harvest.sc")
END SUB

SUB FileName(path)
    VAR p = InStrRev(path, "/")
    VAR other = InStrRev(path, Chr(92))
    IF other > p THEN
        p = other
    END IF
    RETURN Mid(path, p + 1)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- FileName recibe "Scripts/harvest.sc", compara las últimas posiciones de / y barra inversa Chr(92), y toma el texto posterior a la mayor: harvest.sc. Sin separador devuelve todo; con separador final "". No abre archivos.

### InStrRev — 2

```vb
# InStrRev — 2
#
# Encuentra la última aparición de texto, útil para separar nombre de archivo, extensión o
# última parte de una categoría.
#
# Integer: última posición desde 1, o 0 sin coincidencia. Búsqueda vacía da Len(value)+1,
# incluso 1 con texto vacío. Solo dos argumentos, sin posición inicial separada. Comprueba
# result > 0, no igualdad con True.

SUB Main()
    # FileStem recibe solo "harvest.logs.sc", sin ruta. El último punto separa la extensión:
    # harvest.logs. Sin punto mantiene el nombre; un único punto inicial da base vacía. No renombra
    # archivos.

    RETURN FileStem("harvest.logs.sc")
END SUB

SUB FileStem(name)
    VAR p = InStrRev(name, ".")
    IF p = 0 THEN
        RETURN name
    END IF
    RETURN Left(name, p - 1)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- FileStem recibe solo "harvest.logs.sc", sin ruta. El último punto separa la extensión: harvest.logs. Sin punto mantiene el nombre; un único punto inicial da base vacía. No renombra archivos.

### InStrRev — 3

```vb
# InStrRev — 3
#
# Encuentra la última aparición de texto, útil para separar nombre de archivo, extensión o
# última parte de una categoría.
#
# Integer: última posición desde 1, o 0 sin coincidencia. Búsqueda vacía da Len(value)+1,
# incluso 1 con texto vacío. Solo dos argumentos, sin posición inicial separada. Comprueba
# result > 0, no igualdad con True.

SUB Main()
    # ParentCategory recibe "craft/mining/logs". Última / en 13; Left(text,p-1) devuelve
    # craft/mining. Sin / devuelve "". No modifica grupos.

    RETURN ParentCategory("craft/mining/logs")
END SUB

SUB ParentCategory(text)
    VAR p = InStrRev(text, "/")
    IF p = 0 THEN
        RETURN ""
    END IF
    RETURN Left(text, p - 1)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ParentCategory recibe "craft/mining/logs". Última / en 13; Left(text,p-1) devuelve craft/mining. Sin / devuelve "". No modifica grupos.

---

[ru](API-InStrRev) · [en](API-InStrRev-en) · [uk](API-InStrRev-uk) · [de](API-InStrRev-de) · [fr](API-InStrRev-fr) · [it](API-InStrRev-it) · [es](API-InStrRev-es) · [zh-tw](API-InStrRev-zh-tw) · [ja](API-InStrRev-ja) · [ko](API-InStrRev-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
