# Space

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Crea una cadena a partir de espacios regulares.

## Sintaxis exacta

```text
Space(count:Integer) -> String
```

## Parámetros

- `count` — Número de espacios U+0020. <=0 da una cadena vacía. Los valores más grandes requieren una cantidad adecuada de memoria.

## Devuelve

String de espacios count, o una cadena vacía con count<=0. Esta no es una pausa en la ejecución.

## Comportamiento

- Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse.
- Las posiciones y longitudes de las líneas se cuentan en unidades de UTF-16. Un símbolo fuera de BMP, como emoji, ocupa dos unidades. Este no es el número de bytes UTF-8.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. Register

Crea una cadena a partir de espacios regulares. Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse. Las posiciones y longitudes de las líneas se cuentan en unidades de UTF-16. Un símbolo fuera de BMP, como emoji, ocupa dos unidades. Este no es el número de bytes UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("Replace", (Func<string, string, string, string>)BasicReplace));
            metadata.Add(new NativeSubrutineDefinition("Space", (Func<int, string>)(count => new string(' ', Math.Max(0, count)))));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, string, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("String", (Func<int, int, string>)BasicString));
            metadata.Add(new NativeSubrutineDefinition("Abs", (Func<InjectionValue, InjectionValue>)BasicAbs));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `Register`.

Resultado del comando externo: String de espacios count, o una línea vacía con count<=0. Esta no es una pausa en la ejecución.


## Ejemplos

### Firmas divididas

```vb
# Firmas divididas
#
# Crea una cadena a partir de espacios regulares.
#
# String de espacios count, o una cadena vacía con count<=0. Esta no es una pausa en la
# ejecución.

SUB Main()
    # count=3 inserta tres espacios entre A y B.
    # Resultado esperado: cadena A B. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # count=3 inserta tres espacios entre A y B.
    VAR result = 'A' + Space(3) + 'B'
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- count=3 inserta tres espacios entre A y B.
- Resultado esperado: cadena A B. result almacena el resultado de la expresión; Print solo lo muestra.

### Comprobar longitud

```vb
# Comprobar longitud
#
# Crea una cadena a partir de espacios regulares.
#
# String de espacios count, o una cadena vacía con count<=0. Esta no es una pausa en la
# ejecución.

SUB Main()
    # Cinco espacios ocupan cinco unidades UTF-16.
    # Resultado esperado: 5. result almacena el resultado de la expresión; Print solo lo muestra.

    # Cinco espacios ocupan cinco unidades UTF-16.
    VAR result = Len(Space(5))
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Cinco espacios ocupan cinco unidades UTF-16.
- Resultado esperado: 5. result almacena el resultado de la expresión; Print solo lo muestra.

### Cantidad cero

```vb
# Cantidad cero
#
# Crea una cadena a partir de espacios regulares.
#
# String de espacios count, o una cadena vacía con count<=0. Esta no es una pausa en la
# ejecución.

SUB Main()
    # Zero crea una cadena vacía.
    # Resultado esperado: 0. result almacena el resultado de la expresión; Print solo lo muestra.

    # Zero crea una cadena vacía.
    VAR result = Len(Space(0))
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Zero crea una cadena vacía.
- Resultado esperado: 0. result almacena el resultado de la expresión; Print solo lo muestra.

---

[ru](API-Space) · [en](API-Space-en) · [uk](API-Space-uk) · [de](API-Space-de) · [fr](API-Space-fr) · [it](API-Space-it) · [es](API-Space-es) · [zh-tw](API-Space-zh-tw) · [ja](API-Space-ja) · [ko](API-Space-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
