# contains

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba la presencia de todos los bits de una máscara, subcadena o elemento de matriz según los tipos de argumentos.

## Sintaxis exacta

```text
contains(collection:Any, flag:Any) -> Integer
```

## Parámetros

- `collection` — Integer para una máscara de bits, String para una subcadena o Array para un elemento.
- `flag` — Máscara Integer, subcadena String o el valor de matriz deseado, respectivamente.

## Devuelve

Integer Boolean: 1 - se cumple la condición, 0 - no. Para el par Integer, (collection AND mask)=mask está marcado, por lo que la máscara nula siempre da 1. Para cadenas, la subcadena vacía coincide. El Array anidado y el Object de referencia se comparan por identidad de referencia. Excepción: Structure: los valores del mismo tipo declarado con campos iguales son iguales; Los campos Array/Object conservan sus reglas de comparación. La búsqueda no atraviesa matrices anidadas.

## Comportamiento

- Comparar elementos externos no cambia la colección. Integer 1 es igual a Decimal 1.0, pero la cadena "1" no es igual a ellos.
- Para comparar el contenido de dos matrices diferentes, repita sus elementos explícitamente; la misma forma Array no significa igualdad.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. Contains

Comprueba la presencia de todos los bits de una máscara, subcadena o elemento de matriz según los tipos de argumentos. Comparar elementos externos no cambia la colección. Integer 1 es igual a Decimal 1.0, pero la cadena "1" no es igual a ellos. Para comparar el contenido de dos matrices diferentes, repita sus elementos explícitamente; la misma apariencia Array no significa igualdad.

```csharp
public int Contains(InjectionValue collection, InjectionValue flag)
        {
            if (collection.Kind == InjectionValueKind.Integer && flag.Kind == InjectionValueKind.Integer)
                return (collection.Integer & flag.Integer) == flag.Integer ? 1 : 0;
            if (collection.Kind == InjectionValueKind.String && flag.Kind == InjectionValueKind.String)
                return collection.String.IndexOf(flag.String, StringComparison.Ordinal) >= 0 ? 1 : 0;
            if (collection.Kind == InjectionValueKind.Array)
                return collection.Array.Any(value => value == flag) ? 1 : 0;
            return 0;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApi.cs`; función `Contains`.

Resultado del comando externo: Integer Boolean: 1 - se cumple la condición, 0 - no. Para el par Integer, (collection AND mask)=mask está marcado, por lo que la máscara nula siempre da 1. Para cadenas, la subcadena vacía coincide. El Array anidado y el Object de referencia se comparan por identidad de referencia. Excepción: Structure: los valores del mismo tipo declarado con campos iguales son iguales; Los campos Array/Object conservan sus reglas de comparación. La búsqueda no atraviesa matrices anidadas.


## Ejemplos

### elemento de la lista de verificación

```vb
# elemento de la lista de verificación
#
# Comprueba la presencia de todos los bits de una máscara, subcadena o elemento de matriz según
# los tipos de argumentos.
#
# Integer Boolean: 1 - se cumple la condición, 0 - no. Para el par Integer, (collection AND
# mask)=mask está marcado, por lo que la máscara nula siempre da 1. Para cadenas, la subcadena
# vacía coincide. El Array anidado y el Object de referencia se comparan por identidad de
# referencia. Excepción: Structure: los valores del mismo tipo declarado con campos iguales son
# iguales; Los campos Array/Object conservan sus reglas de comparación. La búsqueda no atraviesa
# matrices anidadas.

SUB Main()
    # DIM values(1) crea dos elementos. El primer argumento del comando es Array, el segundo es el
    # número 20.
    # Un partido a nivel externo da 1; el índice del elemento no se devuelve.

    # DIM values(1) crea dos elementos. El primer argumento del comando es Array, el segundo es el número 20.
    DIM values(1)
    values[0] = 10
    values[1] = 20
    IF contains(values, 20) THEN
        UO.Print('20 is in the array')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- DIM values(1) crea dos elementos. El primer argumento del comando es Array, el segundo es el número 20.
- Un partido a nivel externo da 1; el índice del elemento no se devuelve.

### No confundas texto numérico con números

```vb
# No confundas texto numérico con números
#
# Comprueba la presencia de todos los bits de una máscara, subcadena o elemento de matriz según
# los tipos de argumentos.
#
# Integer Boolean: 1 - se cumple la condición, 0 - no. Para el par Integer, (collection AND
# mask)=mask está marcado, por lo que la máscara nula siempre da 1. Para cadenas, la subcadena
# vacía coincide. El Array anidado y el Object de referencia se comparan por identidad de
# referencia. Excepción: Structure: los valores del mismo tipo declarado con campos iguales son
# iguales; Los campos Array/Object conservan sus reglas de comparación. La búsqueda no atraviesa
# matrices anidadas.

SUB Main()
    # DIM values(0) crea un elemento. La cadena de búsqueda "10" difiere en apariencia de Integer
    # 10.
    # Resultado 0; El comando no realiza el val implícito en cadenas.

    # DIM values(0) crea un elemento. La cadena de búsqueda "10" difiere en apariencia de Integer 10.
    DIM values(0)
    values[0] = 10
    UO.Print(STR(contains(values, '10')))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- DIM values(0) crea un elemento. La cadena de búsqueda "10" difiere en apariencia de Integer 10.
- Resultado 0; El comando no realiza el val implícito en cadenas.

### Verifique la referencia a la matriz anidada

```vb
# Verifique la referencia a la matriz anidada
#
# Comprueba la presencia de todos los bits de una máscara, subcadena o elemento de matriz según
# los tipos de argumentos.
#
# Integer Boolean: 1 - se cumple la condición, 0 - no. Para el par Integer, (collection AND
# mask)=mask está marcado, por lo que la máscara nula siempre da 1. Para cadenas, la subcadena
# vacía coincide. El Array anidado y el Object de referencia se comparan por identidad de
# referencia. Excepción: Structure: los valores del mismo tipo declarado con campos iguales son
# iguales; Los campos Array/Object conservan sus reglas de comparación. La búsqueda no atraviesa
# matrices anidadas.

SUB Main()
    # outer[0] contiene la misma matriz child; ambos DIM definen un único índice 0.
    # Resultado 1. Otra matriz creada por separado con los mismos números produciría 0.

    # outer[0] contiene la misma matriz child; ambos DIM definen un único índice 0.
    DIM child(0)
    DIM outer(0)
    outer[0] = child
    UO.Print(STR(contains(outer, child)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- outer[0] contiene la misma matriz child; ambos DIM definen un único índice 0.
- Resultado 1. Otra matriz creada por separado con los mismos números produciría 0.

### Comprobar juego de bits

```vb
# Comprobar juego de bits
#
# Comprueba la presencia de todos los bits de una máscara, subcadena o elemento de matriz según
# los tipos de argumentos.
#
# Integer Boolean: 1 - se cumple la condición, 0 - no. Para el par Integer, (collection AND
# mask)=mask está marcado, por lo que la máscara nula siempre da 1. Para cadenas, la subcadena
# vacía coincide. El Array anidado y el Object de referencia se comparan por identidad de
# referencia. Excepción: Structure: los valores del mismo tipo declarado con campos iguales son
# iguales; Los campos Array/Object conservan sus reglas de comparación. La búsqueda no atraviesa
# matrices anidadas.

SUB Main()
    # 7 tiene bits 1,2,4; la máscara 3 requiere los bits 1 y 2 al mismo tiempo.
    # Resultado 1. Este no es un AND lógico de dos números verdaderos.

    # 7 tiene bits 1,2,4; la máscara 3 requiere los bits 1 y 2 al mismo tiempo.
    UO.Print(STR(contains(7, 3)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 7 tiene bits 1,2,4; la máscara 3 requiere los bits 1 y 2 al mismo tiempo.
- Resultado 1. Este no es un AND lógico de dos números verdaderos.

### Encuentra parte de una cuerda

```vb
# Encuentra parte de una cuerda
#
# Comprueba la presencia de todos los bits de una máscara, subcadena o elemento de matriz según
# los tipos de argumentos.
#
# Integer Boolean: 1 - se cumple la condición, 0 - no. Para el par Integer, (collection AND
# mask)=mask está marcado, por lo que la máscara nula siempre da 1. Para cadenas, la subcadena
# vacía coincide. El Array anidado y el Object de referencia se comparan por identidad de
# referencia. Excepción: Structure: los valores del mismo tipo declarado con campos iguales son
# iguales; Los campos Array/Object conservan sus reglas de comparación. La búsqueda no atraviesa
# matrices anidadas.

SUB Main()
    # Ambos argumentos son String, por lo que se busca la subcadena exacta.
    # Resultado 1; la búsqueda distingue entre mayúsculas y minúsculas y no devuelve la posición.

    # Ambos argumentos son String, por lo que se busca la subcadena exacta.
    UO.Print(STR(contains('Iron ore', 'ore')))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Ambos argumentos son String, por lo que se busca la subcadena exacta.
- Resultado 1; la búsqueda distingue entre mayúsculas y minúsculas y no devuelve la posición.

---

[ru](API-contains) · [en](API-contains-en) · [uk](API-contains-uk) · [de](API-contains-de) · [fr](API-contains-fr) · [it](API-contains-it) · [es](API-contains-es) · [zh-tw](API-contains-zh-tw) · [ja](API-contains-ja) · [ko](API-contains-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
