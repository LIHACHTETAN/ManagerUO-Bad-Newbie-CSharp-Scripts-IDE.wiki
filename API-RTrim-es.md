# RTrim

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina los espacios en blanco más a la derecha.

## Sintaxis exacta

```text
RTrim(value:String) -> String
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

Elimina los espacios en blanco más a la derecha. Se ejecuta localmente y no accede al servidor del juego. La cadena original no cambia: el resultado debe guardarse o transmitirse. Las posiciones y longitudes de las líneas se cuentan en unidades de UTF-16. Un símbolo fuera de BMP, como emoji, ocupa dos unidades. Este no es el número de bytes UTF-8.

```csharp
            metadata.Add(new NativeSubrutineDefinition("LTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimStart())));
            metadata.Add(new NativeSubrutineDefinition("RTrim", (Func<string, string>)(value => (value ?? string.Empty).TrimEnd())));
            metadata.Add(new NativeSubrutineDefinition("InStr", (Func<string, string, int>)BasicInStr));
            metadata.Add(new NativeSubrutineDefinition("InStr", (Func<int, string, string, int>)BasicInStr));
            metadata.Add(new NativeSubrutineDefinition("InStrRev", (Func<string, string, int>)BasicInStrRev));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `Register`.

Resultado del comando externo: String - texto convertido. Una línea vacía permanece vacía. El cambio de caso utiliza reglas invariant Unicode; Trim/LTrim/RTrim elimina Unicode whitespace, conservando espacios dentro del texto.


## Ejemplos

### Convertir texto

```vb
# Convertir texto
#
# Elimina los espacios en blanco más a la derecha.
#
# String - texto convertido. Una línea vacía permanece vacía. El cambio de caso utiliza reglas
# invariant Unicode; Trim/LTrim/RTrim elimina Unicode whitespace, conservando espacios dentro
# del texto.

SUB Main()
    # value contiene el texto fuente que se muestra.
    # Resultado esperado: '  text'. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # value contiene el texto fuente que se muestra.
    VAR result = RTrim('  text  ')
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value contiene el texto fuente que se muestra.
- Resultado esperado: '  text'. result almacena el resultado de la expresión; Print solo lo muestra.

### Manejar valor vacío

```vb
# Manejar valor vacío
#
# Elimina los espacios en blanco más a la derecha.
#
# String - texto convertido. Una línea vacía permanece vacía. El cambio de caso utiliza reglas
# invariant Unicode; Trim/LTrim/RTrim elimina Unicode whitespace, conservando espacios dentro
# del texto.

SUB Main()
    # Se acepta una cadena vacía.
    # Resultado esperado: cadena vacía. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # Se acepta una cadena vacía.
    VAR result = RTrim('')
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
# Elimina los espacios en blanco más a la derecha.
#
# String - texto convertido. Una línea vacía permanece vacía. El cambio de caso utiliza reglas
# invariant Unicode; Trim/LTrim/RTrim elimina Unicode whitespace, conservando espacios dentro
# del texto.

SUB Main()
    # El resultado de la función se compara con la cadena esperada, incluidos los espacios
    # restantes.
    # Resultado esperado: 1. result almacena el resultado de la expresión; Print solo lo muestra.

    # El resultado de la función se compara con la cadena esperada, incluidos los espacios restantes.
    VAR result = RTrim('  text  ') = '  text'
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El resultado de la función se compara con la cadena esperada, incluidos los espacios restantes.
- Resultado esperado: 1. result almacena el resultado de la expresión; Print solo lo muestra.

---

[ru](API-RTrim) · [en](API-RTrim-en) · [uk](API-RTrim-uk) · [de](API-RTrim-de) · [fr](API-RTrim-fr) · [it](API-RTrim-it) · [es](API-RTrim-es) · [zh-tw](API-RTrim-zh-tw) · [ja](API-RTrim-ja) · [ko](API-RTrim-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
