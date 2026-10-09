# Replace

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Reemplaza todas las apariciones exactas de una subcadena.

## Sintaxis exacta

```text
Replace(value:String, search:String, replacement:String) -> String
```

## Parámetros

- `value` — Texto fuente.
- `search` — El texto buscado no vacío; Se tiene en cuenta el caso. Un search vacío conserva la cadena original.
- `replacement` — Texto de reemplazo; una cadena vacía elimina coincidencias.

## Devuelve

String: texto completo después de los reemplazos; si no hay coincidencias, la cadena original. Se devuelve el texto, no el número de reemplazos. Las nuevas coincidencias dentro de replacement no se reemplazan nuevamente.

## Comportamiento

- Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse.
- Las posiciones y longitudes de las líneas se cuentan en unidades de UTF-16. Un símbolo fuera de BMP, como emoji, ocupa dos unidades. Este no es el número de bytes UTF-8.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. BasicReplace

Reemplaza todas las apariciones exactas de una subcadena. Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse. Las posiciones y longitudes de las líneas se cuentan en unidades de UTF-16. Un símbolo fuera de BMP, como emoji, ocupa dos unidades. Este no es el número de bytes UTF-8.

```csharp
private static string BasicReplace(string value, string search, string replacement)
            => string.IsNullOrEmpty(search) ? value ?? string.Empty
                : (value ?? string.Empty).Replace(search, replacement ?? string.Empty);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `BasicReplace`.

Resultado del comando externo: String - texto completo después de los reemplazos; si no hay coincidencias, la cadena original. Se devuelve el texto, no el número de reemplazos. Las nuevas coincidencias dentro de replacement no se reemplazan nuevamente.


## Ejemplos

### Reemplazar separadores

```vb
# Reemplazar separadores
#
# Reemplaza todas las apariciones exactas de una subcadena.
#
# String: texto completo después de los reemplazos; si no hay coincidencias, la cadena original.
# Se devuelve el texto, no el número de reemplazos. Las nuevas coincidencias dentro de
# replacement no se reemplazan nuevamente.

SUB Main()
    # value - lista; search=","; replacement=";".
    # Resultado esperado: cadena a;b;c. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # value - lista; search=","; replacement=";".
    VAR result = Replace('a,b,c', ',', ';')
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value - lista; search=","; replacement=";".
- Resultado esperado: cadena a;b;c. result almacena el resultado de la expresión; Print solo lo muestra.

### Quitar espacios

```vb
# Quitar espacios
#
# Reemplaza todas las apariciones exactas de una subcadena.
#
# String: texto completo después de los reemplazos; si no hay coincidencias, la cadena original.
# Se devuelve el texto, no el número de reemplazos. Las nuevas coincidencias dentro de
# replacement no se reemplazan nuevamente.

SUB Main()
    # Cada espacio normal se reemplaza con una cadena vacía.
    # Resultado esperado: cadena abc. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # Cada espacio normal se reemplaza con una cadena vacía.
    VAR result = Replace('a b c', ' ', '')
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Cada espacio normal se reemplaza con una cadena vacía.
- Resultado esperado: cadena abc. result almacena el resultado de la expresión; Print solo lo muestra.

### La búsqueda en blanco es segura

```vb
# La búsqueda en blanco es segura
#
# Reemplaza todas las apariciones exactas de una subcadena.
#
# String: texto completo después de los reemplazos; si no hay coincidencias, la cadena original.
# Se devuelve el texto, no el número de reemplazos. Las nuevas coincidencias dentro de
# replacement no se reemplazan nuevamente.

SUB Main()
    # Un search vacío no inserta x entre caracteres.
    # Resultado esperado: cadena abc. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # Un search vacío no inserta x entre caracteres.
    VAR result = Replace('abc', '', 'x')
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Un search vacío no inserta x entre caracteres.
- Resultado esperado: cadena abc. result almacena el resultado de la expresión; Print solo lo muestra.

---

[ru](API-Replace) · [en](API-Replace-en) · [uk](API-Replace-uk) · [de](API-Replace-de) · [fr](API-Replace-fr) · [it](API-Replace-it) · [es](API-Replace-es) · [zh-tw](API-Replace-zh-tw) · [ja](API-Replace-ja) · [ko](API-Replace-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
