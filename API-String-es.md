# String

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Repite un carácter un número específico de veces.

## Sintaxis exacta

```text
String(count:Integer, characterCode:Integer) -> String
String(count:Integer, value:String) -> String
```

## Parámetros

- `count` — Número de repeticiones; <=0 da una cadena vacía. Los números muy grandes requieren mucha memoria.
- `value` — El formato de cadena toma solo el primero UTF-16 de value, la cadena vacía selecciona NUL. La forma numérica limita characterCode al rango 0..65535; este es un UTF-16 char, a diferencia de Chr con el código Unicode completo.
- `characterCode` — El formato de cadena toma solo el primero UTF-16 de value, la cadena vacía selecciona NUL. La forma numérica limita characterCode al rango 0..65535; este es un UTF-16 char, a diferencia de Chr con el código Unicode completo.

## Devuelve

String - count repeticiones de un char. La línea "abc" repite solo "a", no todo el texto. Para un carácter Unicode completo fuera de BMP, este comando no reemplaza a Chr.

## Comportamiento

- Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse.
- Las posiciones y longitudes de las líneas se cuentan en unidades de UTF-16. Un símbolo fuera de BMP, como emoji, ocupa dos unidades. Este no es el número de bytes UTF-8.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. BasicString

Repite un carácter un número específico de veces. Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse. Las posiciones y longitudes de las líneas se cuentan en unidades de UTF-16. Un símbolo fuera de BMP, como emoji, ocupa dos unidades. Este no es el número de bytes UTF-8.

```csharp
private static string BasicString(int count, string value)
            => new string(string.IsNullOrEmpty(value) ? '\0' : value[0], Math.Max(0, count));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `BasicString`.

#### 2. BasicString

El método `BasicString` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
private static string BasicString(int count, int characterCode)
            => new string((char)Math.Max(char.MinValue, Math.Min(char.MaxValue, characterCode)), Math.Max(0, count));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `BasicString`.

Resultado del comando externo: String - count repeticiones de un char. La línea "abc" repite solo "a", no todo el texto. Para un carácter Unicode completo fuera de BMP, este comando no reemplaza a Chr.


## Ejemplos

### línea divisoria

```vb
# línea divisoria
#
# Repite un carácter un número específico de veces.
#
# String - count repeticiones de un char. La línea "abc" repite solo "a", no todo el texto. Para
# un carácter Unicode completo fuera de BMP, este comando no reemplaza a Chr.

SUB Main()
    # count=5, value="-".
    # Resultado esperado: cadena -----. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # count=5, value="-".
    VAR result = String(5, '-')
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- count=5, value="-".
- Resultado esperado: cadena -----. result almacena el resultado de la expresión; Print solo lo muestra.

### Código de caracteres numéricos

```vb
# Código de caracteres numéricos
#
# Repite un carácter un número específico de veces.
#
# String - count repeticiones de un char. La línea "abc" repite solo "a", no todo el texto. Para
# un carácter Unicode completo fuera de BMP, este comando no reemplaza a Chr.

SUB Main()
    # characterCode=65 significa A, count=3.
    # Resultado esperado: cadena AAA. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # characterCode=65 significa A, count=3.
    VAR result = String(3, 65)
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- characterCode=65 significa A, count=3.
- Resultado esperado: cadena AAA. result almacena el resultado de la expresión; Print solo lo muestra.

### Cadena de varios caracteres

```vb
# Cadena de varios caracteres
#
# Repite un carácter un número específico de veces.
#
# String - count repeticiones de un char. La línea "abc" repite solo "a", no todo el texto. Para
# un carácter Unicode completo fuera de BMP, este comando no reemplaza a Chr.

SUB Main()
    # Sólo se toma la primera unidad UTF-16 de value.
    # Resultado esperado: cadena aaa. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # Sólo se toma la primera unidad UTF-16 de value.
    VAR result = String(3, 'abc')
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sólo se toma la primera unidad UTF-16 de value.
- Resultado esperado: cadena aaa. result almacena el resultado de la expresión; Print solo lo muestra.

---

[ru](API-String) · [en](API-String-en) · [uk](API-String-uk) · [de](API-String-de) · [fr](API-String-fr) · [it](API-String-it) · [es](API-String-es) · [zh-tw](API-String-zh-tw) · [ja](API-String-ja) · [ko](API-String-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
