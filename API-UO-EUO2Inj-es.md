# UO.EUO2Inj

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Decodifica la notación literal EasyUO en base 26 con A=0.

## Sintaxis exacta

```text
UO.EUO2Inj(easyValue:Any) -> String
```

## Parámetros

- `easyValue` — Cadena/valor EasyUO. Las letras se convierten a mayúsculas; se omiten los caracteres que no son letras.

## Devuelve

String: cadena hex Injection del serial resultante.

## Comportamiento

- Calcula secuencialmente value=value*26+(letter-A). El acumulador uint ejecuta unchecked, por lo que el desbordamiento envuelve los bits 32. Una cadena vacía y una cadena sin letras dan 0. No busca ningún objeto en el mundo.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. EUO2Inj

Descodifica la notación de letras EasyUO a base 26 con A=0. Calcula secuencialmente value=value*26+(letter-A). El acumulador uint ejecuta unchecked, por lo que el desbordamiento se envuelve alrededor de los bits 32. Una cadena vacía y una cadena sin letras dan 0. No busca ningún objeto en el mundo.

```csharp
public string EUO2Inj(InjectionValue easyValue)
        {
            uint value = 0;
            foreach (char c in easyValue.ToString().ToUpperInvariant())
            {
                if (c < 'A' || c > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(c - 'A'));
            }
            return NumberConversions.ToHex(unchecked((int)value));
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `EUO2Inj`.

Resultado del comando externo: String - hex-cadena Injection del serial recibido.


## Ejemplos

### Valor de una sola letra

```vb
# Valor de una sola letra
#
# Decodifica la notación literal EasyUO en base 26 con A=0.
#
# String: cadena hex Injection del serial resultante.

SUB Main()
    # B codifica el número 1.

    # B codifica el número 1.
    VAR value = UO.EUO2Inj('B')
    UO.Print(CStr(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- B codifica el número 1.

### Caracteres sin letras

```vb
# Caracteres sin letras
#
# Decodifica la notación literal EasyUO en base 26 con A=0.
#
# String: cadena hex Injection del serial resultante.

SUB Main()
    # El caso no es importante; Se omiten el guión y el signo de exclamación.

    # El caso no es importante; Se omiten el guión y el signo de exclamación.
    VAR value = UO.EUO2Inj('b-!')
    UO.Print(CStr(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El caso no es importante; Se omiten el guión y el signo de exclamación.

### Entrada nula

```vb
# Entrada nula
#
# Decodifica la notación literal EasyUO en base 26 con A=0.
#
# String: cadena hex Injection del serial resultante.

SUB Main()
    # A codifica cero; el resultado no indica el objeto encontrado.

    # A codifica cero; el resultado no indica el objeto encontrado.
    VAR value = UO.EUO2Inj('A')
    UO.Print(CStr(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- A codifica cero; el resultado no indica el objeto encontrado.

---

[ru](API-UO-EUO2Inj) · [en](API-UO-EUO2Inj-en) · [uk](API-UO-EUO2Inj-uk) · [de](API-UO-EUO2Inj-de) · [fr](API-UO-EUO2Inj-fr) · [it](API-UO-EUO2Inj-it) · [es](API-UO-EUO2Inj-es) · [zh-tw](API-UO-EUO2Inj-zh-tw) · [ja](API-UO-EUO2Inj-ja) · [ko](API-UO-EUO2Inj-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
