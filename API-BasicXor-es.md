# BasicXor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

O lógico exclusivo de dos condiciones numéricas. Esta no es una máscara XOR bit a bit.

## Sintaxis exacta

```text
BasicXor(left:Any, right:Any) -> Integer
```

## Parámetros

- `left` — El número Integer/Decimal o una cadena numérica con un punto y un exponente opcional, como "-1.25e2". La conversión es independiente del idioma de la interfaz. La cadena no reconocida, Unit, Array y Object se convierte a 0. Para la entrada del usuario, verifique primero IsNumeric.
- `right` — El número Integer/Decimal o una cadena numérica con un punto y un exponente opcional, como "-1.25e2". La conversión es independiente del idioma de la interfaz. La cadena no reconocida, Unit, Array y Object se convierte a 0. Para la entrada del usuario, verifique primero IsNumeric.

## Devuelve

Integer 1 cuando exactamente uno de los dos argumentos convertidos es distinto de cero. En otros casos 0. BasicXor(2,4)=0: ambos argumentos son verdaderos, el resultado bit a bit 6 no está aquí.

## Comportamiento

- Se calcula localmente, sin esperar respuesta del servidor.
- Decimal se almacena como double en este idioma: puede haber un error de aritmética binaria. Este no es un tipo financiero decimal .NET decimal.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. BasicXor

O lógico exclusivo de dos condiciones numéricas. Esta no es una máscara XOR bit a bit. Se calcula localmente, sin esperar respuesta del servidor. Decimal se almacena como double en este idioma: puede haber un error de aritmética binaria. Este no es un tipo financiero decimal .NET decimal.

```csharp
private static int BasicXor(InjectionValue left, InjectionValue right)
            => (BasicDouble(left) != 0) ^ (BasicDouble(right) != 0) ? 1 : 0;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `BasicXor`.

El resultado del comando externo es: Integer 1 cuando exactamente uno de los dos argumentos convertidos es distinto de cero. En otros casos 0. BasicXor(2,4)=0: ambos argumentos son verdaderos, el resultado bit a bit 6 no está aquí.


## Ejemplos

### Una verdadera condición

```vb
# Una verdadera condición
#
# O lógico exclusivo de dos condiciones numéricas. Esta no es una máscara XOR bit a bit.
#
# Integer 1 cuando exactamente uno de los dos argumentos convertidos es distinto de cero. En
# otros casos 0. BasicXor(2,4)=0: ambos argumentos son verdaderos, el resultado bit a bit 6 no
# está aquí.

SUB Main()
    # left=1 es verdadero, right=0 es falso.
    # Resultado esperado: 1. value almacena el valor devuelto; Print solo lo genera.

    # left=1 es verdadero, right=0 es falso.
    VAR value = BasicXor(1, 0)
    UO.Print(STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- left=1 es verdadero, right=0 es falso.
- Resultado esperado: 1. value almacena el valor devuelto; Print solo lo genera.

### Dos números distintos de cero

```vb
# Dos números distintos de cero
#
# O lógico exclusivo de dos condiciones numéricas. Esta no es una máscara XOR bit a bit.
#
# Integer 1 cuando exactamente uno de los dos argumentos convertidos es distinto de cero. En
# otros casos 0. BasicXor(2,4)=0: ambos argumentos son verdaderos, el resultado bit a bit 6 no
# está aquí.

SUB Main()
    # Ambos valores se consideran verdaderos.
    # Resultado esperado: 0. value almacena el valor devuelto; Print solo lo genera.

    # Ambos valores se consideran verdaderos.
    VAR value = BasicXor(2, 4)
    UO.Print(STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Ambos valores se consideran verdaderos.
- Resultado esperado: 0. value almacena el valor devuelto; Print solo lo genera.

### Permitir exactamente un modo

```vb
# Permitir exactamente un modo
#
# O lógico exclusivo de dos condiciones numéricas. Esta no es una máscara XOR bit a bit.
#
# Integer 1 cuando exactamente uno de los dos argumentos convertidos es distinto de cero. En
# otros casos 0. BasicXor(2,4)=0: ambos argumentos son verdaderos, el resultado bit a bit 6 no
# está aquí.

SUB Main()
    # left=buyMode y right=sellMode son indicadores de script.
    # Tanto 0 como ambos distintos de cero caen en ELSE; la función no activa una compra o venta.

    # left=buyMode y right=sellMode son indicadores de script.
    VAR buyMode = 1
    VAR sellMode = 0
    IF BasicXor(buyMode, sellMode) THEN
        UO.Print('Exactly one mode enabled')
    ELSE
        UO.Print('Choose one mode')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- left=buyMode y right=sellMode son indicadores de script.
- Tanto 0 como ambos distintos de cero caen en ELSE; la función no activa una compra o venta.

---

[ru](API-BasicXor) · [en](API-BasicXor-en) · [uk](API-BasicXor-uk) · [de](API-BasicXor-de) · [fr](API-BasicXor-fr) · [it](API-BasicXor-it) · [es](API-BasicXor-es) · [zh-tw](API-BasicXor-zh-tw) · [ja](API-BasicXor-ja) · [ko](API-BasicXor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
