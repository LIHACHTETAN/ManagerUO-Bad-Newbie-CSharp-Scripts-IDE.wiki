# UO.FindItem

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el serial del primer objeto de la última búsqueda.

## Sintaxis exacta

```text
UO.FindItem() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer — serial/ID del primer objeto, o 0 sin resultados. No es graphic/type. A diferencia de FindType, devuelve un número, no una cadena hexadecimal.

## Comportamiento

- FindType con 1–5 argumentos, FindTypeEx y Count/CountEx/CountGround sustituyen los resultados de este script. Una búsqueda sin coincidencias vacía la instantánea. Guardar los valores necesarios antes de otra búsqueda.
- Estas llamadas no buscan, abren contenedores, mueven objetos ni envían paquetes. Leen datos cargados por el cliente. FindCount(id) no necesita una búsqueda anterior ni modifica sus resultados.
- FindItem/FindCount()/FindFullQuantity son instantáneas de la búsqueda. FindQuantity y FindCount(id) leen la cantidad actual; el objeto puede cambiar o desaparecer después de buscar.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee serial del primer resultado de la última búsqueda regular. Los datos pertenecen a la última búsqueda normal de este script. FindType con argumentos 1–5, FindTypeEx, Count/CountEx/CountGround reemplazan los resultados. No se requieren comandos avanzados de caracteres filtrados para cambiar esta instantánea. Una nueva búsqueda sin coincidencias restablece FindItem, FindCount y FindFullQuantity y borra GetFoundItems. La lectura de un resultado por sí sola no desencadena una nueva búsqueda.

```csharp
case "finditem": return new InjectionValue(bridge.FindItem);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Resultado del comando externo: Integer - serial/ID del primer objeto encontrado, 0 si no hay resultado. Este es el valor numérico serial, mientras que FindType devuelve la cadena hex o la cadena vacía. No devuelve type.


## Ejemplos

### Leer una búsqueda de oro

```vb
# Leer una búsqueda de oro
#
# Lee el serial del primer objeto de la última búsqueda.
#
# Integer — serial/ID del primer objeto, o 0 sin resultados. No es graphic/type. A diferencia de
# FindType, devuelve un número, no una cadena hexadecimal.

SUB Main()
    # type=0x0EED es oro; color=-1 acepta cualquier color; backpack selecciona el contenido directo
    # con esta forma de FindType. value guarda el resultado; STR lo muestra como texto.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindItem()
    UO.Print(STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- type=0x0EED es oro; color=-1 acepta cualquier color; backpack selecciona el contenido directo con esta forma de FindType. value guarda el resultado; STR lo muestra como texto.

### Comparar objetos, pila y total

```vb
# Comparar objetos, pila y total
#
# Lee el serial del primer objeto de la última búsqueda.
#
# Integer — serial/ID del primer objeto, o 0 sin resultados. No es graphic/type. A diferencia de
# FindType, devuelve un número, no una cadena hexadecimal.

SUB Main()
    # Las cuatro lecturas siguen la misma búsqueda. Dos pilas de 50: objetos=2, primera pila=50,
    # total=100. FindItem es el ID único de la primera pila, no su type.

    UO.FindType(0x0EED, -1, 'backpack')
    UO.Print(STR(UO.FindCount()))
    UO.Print(STR(UO.FindQuantity()))
    UO.Print(STR(UO.FindFullQuantity()))
    UO.Print('0x' + Hex(UO.FindItem()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Las cuatro lecturas siguen la misma búsqueda. Dos pilas de 50: objetos=2, primera pila=50, total=100. FindItem es el ID único de la primera pila, no su type.

### Guardar un valor antes de buscar otra vez

```vb
# Guardar un valor antes de buscar otra vez
#
# Lee el serial del primer objeto de la última búsqueda.
#
# Integer — serial/ID del primer objeto, o 0 sin resultados. No es graphic/type. A diferencia de
# FindType, devuelve un número, no una cadena hexadecimal.

SUB Main()
    # El primer type es oro; 0x0F7A es otro reactivo. El segundo FindType sustituye la instantánea.
    # saved conserva el valor anterior; la última lectura usa el nuevo resultado.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindItem()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindItem()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El primer type es oro; 0x0F7A es otro reactivo. El segundo FindType sustituye la instantánea. saved conserva el valor anterior; la última lectura usa el nuevo resultado.

---

[ru](API-UO-FindItem) · [en](API-UO-FindItem-en) · [uk](API-UO-FindItem-uk) · [de](API-UO-FindItem-de) · [fr](API-UO-FindItem-fr) · [it](API-UO-FindItem-it) · [es](API-UO-FindItem-es) · [zh-tw](API-UO-FindItem-zh-tw) · [ja](API-UO-FindItem-ja) · [ko](API-UO-FindItem-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
