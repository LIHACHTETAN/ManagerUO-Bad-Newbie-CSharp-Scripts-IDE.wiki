# UO.EUO2ID

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Decodifica la notación literal EasyUO en base 26 con A=0.

## Sintaxis exacta

```text
UO.EUO2ID(EUO:Any) -> Any
```

## Parámetros

- `EUO` — Cadena/valor EasyUO. Las letras se convierten a mayúsculas; se omiten los caracteres que no son letras.

## Devuelve

Integer: valor numérico de bits 32 recibido; esta no es una cadena hex.

## Comportamiento

- Calcula secuencialmente value=value*26+(letter-A). El acumulador uint ejecuta unchecked, por lo que el desbordamiento envuelve los bits 32. Una cadena vacía y una cadena sin letras dan 0. No busca ningún objeto en el mundo.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Descodifica la notación de letras EasyUO a base 26 con A=0. Calcula secuencialmente value=value*26+(letter-A). El acumulador uint ejecuta unchecked, por lo que el desbordamiento se envuelve alrededor de los bits 32. Una cadena vacía y una cadena sin letras dan 0. No busca ningún objeto en el mundo.

```csharp
case "euo2id":
                case "euo2type": return new InjectionValue(DecodeEasyUoId(Text(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. DecodeEasyUoId

El método `DecodeEasyUoId` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
private static int DecodeEasyUoId(string easyValue)
        {
            uint value = 0;
            foreach (char character in (easyValue ?? string.Empty).ToUpperInvariant())
            {
                if (character < 'A' || character > 'Z')
                    continue;
                value = unchecked(value * 26 + (uint)(character - 'A'));
            }
            return unchecked((int)value);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `DecodeEasyUoId`.

Resultado del comando externo: Integer: el valor numérico del bit 32 resultante; esta no es una cadena hex.


## Ejemplos

### Valor de una sola letra

```vb
# Valor de una sola letra
#
# Decodifica la notación literal EasyUO en base 26 con A=0.
#
# Integer: valor numérico de bits 32 recibido; esta no es una cadena hex.

SUB Main()
    # B codifica el número 1.

    # B codifica el número 1.
    VAR value = UO.EUO2ID('B')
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
# Integer: valor numérico de bits 32 recibido; esta no es una cadena hex.

SUB Main()
    # El caso no es importante; Se omiten el guión y el signo de exclamación.

    # El caso no es importante; Se omiten el guión y el signo de exclamación.
    VAR value = UO.EUO2ID('b-!')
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
# Integer: valor numérico de bits 32 recibido; esta no es una cadena hex.

SUB Main()
    # A codifica cero; el resultado no indica el objeto encontrado.

    # A codifica cero; el resultado no indica el objeto encontrado.
    VAR value = UO.EUO2ID('A')
    UO.Print(CStr(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- A codifica cero; el resultado no indica el objeto encontrado.

---

[ru](API-UO-EUO2ID) · [en](API-UO-EUO2ID-en) · [uk](API-UO-EUO2ID-uk) · [de](API-UO-EUO2ID-de) · [fr](API-UO-EUO2ID-fr) · [it](API-UO-EUO2ID-it) · [es](API-UO-EUO2ID-es) · [zh-tw](API-UO-EUO2ID-zh-tw) · [ja](API-UO-EUO2ID-ja) · [ko](API-UO-EUO2ID-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
