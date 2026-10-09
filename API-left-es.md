# left

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve parte de una cadena desde el principio.

## Sintaxis exacta

```text
left(str:String, length:Integer) -> String
```

## Parámetros

- `str` — Texto fuente.
- `length` — Número de unidades UTF-16. Un valor negativo se reemplaza por 0; demasiado grande está limitado por la longitud de la cuerda.

## Devuelve

String - pieza seleccionada. length<=0 devuelve una cadena vacía; con length>=Len(str) se devuelve el texto fuente completo.

## Comportamiento

- Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse.
- Las posiciones y longitudes de las líneas se cuentan en unidades de UTF-16. Un símbolo fuera de BMP, como emoji, ocupa dos unidades. Este no es el número de bytes UTF-8.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. Left

Devuelve parte de una cadena desde el principio. Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse. Las posiciones y longitudes de las líneas se cuentan en unidades de UTF-16. Un símbolo fuera de BMP, como emoji, ocupa dos unidades. Este no es el número de bytes UTF-8.

```csharp
public static string Left(string str, int length)
        {
            if (str == null) str = string.Empty;
            length = Math.Max(0, length);
            length = str.Length < length ? str.Length : length;

            return str.Substring(0, length);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InternalSubrutines.cs`; función `Left`.

Resultado del comando externo: String - pieza seleccionada. length<=0 devuelve una cadena vacía; con length>=Len(str) se devuelve el texto fuente completo.


## Ejemplos

### Selecciona tres personajes

```vb
# Selecciona tres personajes
#
# Devuelve parte de una cadena desde el principio.
#
# String - pieza seleccionada. length<=0 devuelve una cadena vacía; con length>=Len(str) se
# devuelve el texto fuente completo.

SUB Main()
    # str="abcdef", length=3; La lectura comienza desde el principio.
    # Resultado esperado: cadena abc. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # str="abcdef", length=3; La lectura comienza desde el principio.
    VAR result = left('abcdef', 3)
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- str="abcdef", length=3; La lectura comienza desde el principio.
- Resultado esperado: cadena abc. result almacena el resultado de la expresión; Print solo lo muestra.

### Longitud mayor que el texto

```vb
# Longitud mayor que el texto
#
# Devuelve parte de una cadena desde el principio.
#
# String - pieza seleccionada. length<=0 devuelve una cadena vacía; con length>=Len(str) se
# devuelve el texto fuente completo.

SUB Main()
    # length=100 está limitado a tres símbolos disponibles.
    # Resultado esperado: cadena abc. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # length=100 está limitado a tres símbolos disponibles.
    VAR result = left('abc', 100)
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- length=100 está limitado a tres símbolos disponibles.
- Resultado esperado: cadena abc. result almacena el resultado de la expresión; Print solo lo muestra.

### Cantidad cero

```vb
# Cantidad cero
#
# Devuelve parte de una cadena desde el principio.
#
# String - pieza seleccionada. length<=0 devuelve una cadena vacía; con length>=Len(str) se
# devuelve el texto fuente completo.

SUB Main()
    # Cero significa la parte vacía, no toda la cadena.
    # Resultado esperado: cadena vacía. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # Cero significa la parte vacía, no toda la cadena.
    VAR result = left('abc', 0)
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Cero significa la parte vacía, no toda la cadena.
- Resultado esperado: cadena vacía. result almacena el resultado de la expresión; Print solo lo muestra.

---

[ru](API-left) · [en](API-left-en) · [uk](API-left-uk) · [de](API-left-de) · [fr](API-left-fr) · [it](API-left-it) · [es](API-left-es) · [zh-tw](API-left-zh-tw) · [ja](API-left-ja) · [ko](API-left-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
