# CStr

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Convierte el valor del script en texto.

## Sintaxis exacta

```text
CStr(value:Any) -> String
```

## Parámetros

- `value` — Cualquier valor de BASIC: número, String, Array, Object o Unit.

## Devuelve

String: los números tienen formato independientemente del idioma Windows, con un punto en las fracciones; la línea se guarda. Array conecta el texto de los elementos con el símbolo |, Object da el nombre del tipo de objeto, Unit da el texto <unit>. Esta es una representación de salida, no una serialización reversible de matrices.

## Comportamiento

- El formato de los números es independiente de la localización. Para un hex explícito sin prefijo, utilice Hex.
- Separador | Los elementos internos de la matriz no se escapan. Para almacenar datos estructurados, utilice campos explícitos en lugar de analizar CStr(Array).
- Una matriz circular (que se contiene directa o indirectamente a sí misma) y el anidamiento de más de niveles 256 provocan un error de secuencia de comandos. Es aceptable la misma matriz anidada con dos elementos independientes.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. Register

Convierte el valor del script en texto. El formato de los números es independiente de la localización. Para un hex explícito sin prefijo, utilice Hex. Separador | Los elementos internos de la matriz no se escapan. Para almacenar datos estructurados, utilice campos explícitos en lugar de analizar CStr(Array). Una matriz circular (que se contiene directa o indirectamente a sí misma) y el anidamiento de más de niveles 256 provocan un error de secuencia de comandos. Es aceptable la misma matriz anidada con dos elementos independientes.

```csharp
            metadata.Add(new NativeSubrutineDefinition("CLng", (Func<InjectionValue, int>)(value => BasicInteger(Math.Round(BasicDouble(value), MidpointRounding.AwayFromZero), "CLng"))));
            metadata.Add(new NativeSubrutineDefinition("CStr", (Func<InjectionValue, string>)(value => value.ToString())));
            metadata.Add(new NativeSubrutineDefinition("CBool", (Func<InjectionValue, int>)(value => BasicDouble(value) != 0 ? 1 : 0)));
            metadata.Add(new NativeSubrutineDefinition("IsNumeric", (Func<InjectionValue, int>)BasicIsNumeric));
            metadata.Add(new NativeSubrutineDefinition("Hex", (Func<int, string>)(value => value.ToString("X", CultureInfo.InvariantCulture))));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `Register`.

Resultado del comando externo: String: los números se formatean independientemente del idioma Windows, con un punto en las fracciones; la línea se guarda. Array conecta el texto de los elementos con el símbolo |, Object da el nombre del tipo de objeto, Unit da el texto <unit>. Esta es una representación de salida, no una serialización reversible de matrices.


## Ejemplos

### Número fraccionario en cualquier idioma de interfaz

```vb
# Número fraccionario en cualquier idioma de interfaz
#
# Convierte el valor del script en texto.
#
# String: los números tienen formato independientemente del idioma Windows, con un punto en las
# fracciones; la línea se guarda. Array conecta el texto de los elementos con el símbolo |,
# Object da el nombre del tipo de objeto, Unit da el texto <unit>. Esta es una representación de
# salida, no una serialización reversible de matrices.

SUB Main()
    # value - Decimal. El separador decimal es siempre un punto.
    # Resultado esperado: cadena -1.25. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # value - Decimal. El separador decimal es siempre un punto.
    VAR result = CStr(-1.25)
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value - Decimal. El separador decimal es siempre un punto.
- Resultado esperado: cadena -1.25. result almacena el resultado de la expresión; Print solo lo muestra.

### Redactar un mensaje con un número

```vb
# Redactar un mensaje con un número
#
# Convierte el valor del script en texto.
#
# String: los números tienen formato independientemente del idioma Windows, con un punto en las
# fracciones; la línea se guarda. Array conecta el texto de los elementos con el símbolo |,
# Object da el nombre del tipo de objeto, Unit da el texto <unit>. Esta es una representación de
# salida, no una serialización reversible de matrices.

SUB Main()
    # CStr convierte Integer para conectarse a la firma.
    # Resultado esperado: cadena Amount: 50. result almacena el resultado de la expresión; Print
    # solo lo muestra.

    # CStr convierte Integer para conectarse a la firma.
    VAR result = 'Amount: ' + CStr(50)
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- CStr convierte Integer para conectarse a la firma.
- Resultado esperado: cadena Amount: 50. result almacena el resultado de la expresión; Print solo lo muestra.

### Guarde la cadena sin analizarla nuevamente

```vb
# Guarde la cadena sin analizarla nuevamente
#
# Convierte el valor del script en texto.
#
# String: los números tienen formato independientemente del idioma Windows, con un punto en las
# fracciones; la línea se guarda. Array conecta el texto de los elementos con el símbolo |,
# Object da el nombre del tipo de objeto, Unit da el texto <unit>. Esta es una representación de
# salida, no una serialización reversible de matrices.

SUB Main()
    # La entrada ya es String: hex no se convierte a decimal.
    # Resultado esperado: cadena 0x0EED. result almacena el resultado de la expresión; Print solo lo
    # muestra.

    # La entrada ya es String: hex no se convierte a decimal.
    VAR result = CStr('0x0EED')
    UO.Print(CStr(result))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La entrada ya es String: hex no se convierte a decimal.
- Resultado esperado: cadena 0x0EED. result almacena el resultado de la expresión; Print solo lo muestra.

---

[ru](API-CStr) · [en](API-CStr-en) · [uk](API-CStr-uk) · [de](API-CStr-de) · [fr](API-CStr-fr) · [it](API-CStr-it) · [es](API-CStr-es) · [zh-tw](API-CStr-zh-tw) · [ja](API-CStr-ja) · [ko](API-CStr-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
