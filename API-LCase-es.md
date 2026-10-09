# LCase

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Convierte letras a minúsculas.

## Sintaxis exacta

```text
LCase(value:String) -> String
```

## Parámetros

- `value` — Cadena fuente; la variable original no se modifica.

## Devuelve

String - texto convertido. Una línea vacía permanece vacía. El cambio de caso utiliza reglas invariant Unicode; Trim/LTrim/RTrim elimina Unicode whitespace, conservando espacios dentro del texto.

## Comportamiento

- Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse.
- Las posiciones y longitudes de las líneas se cuentan en unidades de UTF-16. Un símbolo fuera de BMP, como emoji, ocupa dos unidades. Este no es el número de bytes UTF-8.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. Register

Convierte letras a minúsculas. Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse. Las posiciones y longitudes de las líneas se cuentan en unidades de UTF-16. Un símbolo fuera de BMP, como emoji, ocupa dos unidades. Este no es el número de bytes UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Chr", (Func<int, string>)BasicChr));
            metadata.Add(new NativeSubrutineDefinition("LCase", (Func<string, string>)(value => (value ?? string.Empty).ToLowerInvariant())));
            metadata.Add(new NativeSubrutineDefinition("UCase", (Func<string, string>)(value => (value ?? string.Empty).ToUpperInvariant())));
            metadata.Add(new NativeSubrutineDefinition("Trim", (Func<string, string>)(value => (value ?? string.Empty).Trim())));
            metadata.Add(new NativeSubrutineDefinition("LTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimStart())));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `Register`.

Resultado del comando externo: String - texto convertido. Una línea vacía permanece vacía. El cambio de caso utiliza reglas invariant Unicode; Trim/LTrim/RTrim elimina Unicode whitespace, conservando espacios dentro del texto.


## Ejemplos

### Convertir texto

```vb
# Convertir texto
#
# Convierte letras a minúsculas.
#
# String - texto convertido. Una línea vacía permanece vacía. El cambio de caso utiliza reglas
# invariant Unicode; Trim/LTrim/RTrim elimina Unicode whitespace, conservando espacios dentro
# del texto.

SUB Main()
    # value contiene el texto fuente que se muestra.
    # Resultado esperado: 'abc'. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # value contiene el texto fuente que se muestra.
    VAR result = LCase('AbC')
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value contiene el texto fuente que se muestra.
- Resultado esperado: 'abc'. result almacena el resultado de la expresión; Print solo lo muestra.

### Manejar valor vacío

```vb
# Manejar valor vacío
#
# Convierte letras a minúsculas.
#
# String - texto convertido. Una línea vacía permanece vacía. El cambio de caso utiliza reglas
# invariant Unicode; Trim/LTrim/RTrim elimina Unicode whitespace, conservando espacios dentro
# del texto.

SUB Main()
    # Se acepta una cadena vacía.
    # Resultado esperado: cadena vacía. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # Se acepta una cadena vacía.
    VAR result = LCase('')
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se acepta una cadena vacía.
- Resultado esperado: cadena vacía. result almacena el resultado de la expresión; Print solo lo muestra.

### Verificar sin cambiar la variable original

```vb
# Verificar sin cambiar la variable original
#
# Convierte letras a minúsculas.
#
# String - texto convertido. Una línea vacía permanece vacía. El cambio de caso utiliza reglas
# invariant Unicode; Trim/LTrim/RTrim elimina Unicode whitespace, conservando espacios dentro
# del texto.

SUB Main()
    # El resultado de la función se compara con la cadena esperada, incluidos los espacios
    # restantes.
    # Resultado esperado: 1. result almacena el resultado de la expresión; Print solo lo muestra.

    # El resultado de la función se compara con la cadena esperada, incluidos los espacios restantes.
    VAR result = LCase('AbC') = 'abc'
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El resultado de la función se compara con la cadena esperada, incluidos los espacios restantes.
- Resultado esperado: 1. result almacena el resultado de la expresión; Print solo lo muestra.

---

[ru](API-LCase) · [en](API-LCase-en) · [uk](API-LCase-uk) · [de](API-LCase-de) · [fr](API-LCase-fr) · [it](API-LCase-it) · [es](API-LCase-es) · [zh-tw](API-LCase-zh-tw) · [ja](API-LCase-ja) · [ko](API-LCase-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
