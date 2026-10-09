# UO.FindFullQuantity

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el total de unidades guardado por la última búsqueda.

## Sintaxis exacta

```text
UO.FindFullQuantity() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer — suma de max(1, Amount) de los objetos encontrados, más 1 por personaje encontrado. Sin resultados: 0. Dos pilas de 50 dan 100; FindCount() da 2. El total se guarda al realizar la búsqueda.

## Comportamiento

- FindType con 1–5 argumentos, FindTypeEx y Count/CountEx/CountGround sustituyen los resultados de este script. Una búsqueda sin coincidencias vacía la instantánea. Guardar los valores necesarios antes de otra búsqueda.
- Estas llamadas no buscan, abren contenedores, mueven objetos ni envían paquetes. Leen datos cargados por el cliente. FindCount(id) no necesita una búsqueda anterior ni modifica sus resultados.
- FindItem/FindCount()/FindFullQuantity son instantáneas de la búsqueda. FindQuantity y FindCount(id) leen la cantidad actual; el objeto puede cambiar o desaparecer después de buscar.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee el número total de unidades en la última instantánea de búsqueda. En esta etapa se llama `FindFullQuantity`. Los datos pertenecen a la última búsqueda normal de este script. FindType con argumentos 1–5, FindTypeEx, Count/CountEx/CountGround reemplazan los resultados. No se requieren comandos avanzados de caracteres filtrados para cambiar esta instantánea. Una nueva búsqueda sin coincidencias restablece FindItem, FindCount y FindFullQuantity y borra GetFoundItems. La lectura de un resultado por sí sola no desencadena una nueva búsqueda.

```csharp
case "findfullquantity": return new InjectionValue(bridge.FindFullQuantity());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. FindFullQuantity

El método `FindFullQuantity` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int FindFullQuantity() => _findFullQuantity;
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `FindFullQuantity`.

Resultado del comando externo: Integer: la suma de max(1, Amount) de los elementos encontrados; Cada carácter encontrado agrega 1. 0 no hay coincidencias. Dos pilas de 50 producen 100 y FindCount producen 2. Esta es una instantánea del momento de la búsqueda, no una cantidad actualizada constantemente.


## Ejemplos

### Leer una búsqueda de oro

```vb
# Leer una búsqueda de oro
#
# Lee el total de unidades guardado por la última búsqueda.
#
# Integer — suma de max(1, Amount) de los objetos encontrados, más 1 por personaje encontrado.
# Sin resultados: 0. Dos pilas de 50 dan 100; FindCount() da 2. El total se guarda al realizar
# la búsqueda.

SUB Main()
    # type=0x0EED es oro; color=-1 acepta cualquier color; backpack selecciona el contenido directo
    # con esta forma de FindType. value guarda el resultado; STR lo muestra como texto.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR value = UO.FindFullQuantity()
    UO.Print(STR(value))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- type=0x0EED es oro; color=-1 acepta cualquier color; backpack selecciona el contenido directo con esta forma de FindType. value guarda el resultado; STR lo muestra como texto.

### Comparar objetos, pila y total

```vb
# Comparar objetos, pila y total
#
# Lee el total de unidades guardado por la última búsqueda.
#
# Integer — suma de max(1, Amount) de los objetos encontrados, más 1 por personaje encontrado.
# Sin resultados: 0. Dos pilas de 50 dan 100; FindCount() da 2. El total se guarda al realizar
# la búsqueda.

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
# Lee el total de unidades guardado por la última búsqueda.
#
# Integer — suma de max(1, Amount) de los objetos encontrados, más 1 por personaje encontrado.
# Sin resultados: 0. Dos pilas de 50 dan 100; FindCount() da 2. El total se guarda al realizar
# la búsqueda.

SUB Main()
    # El primer type es oro; 0x0F7A es otro reactivo. El segundo FindType sustituye la instantánea.
    # saved conserva el valor anterior; la última lectura usa el nuevo resultado.

    UO.FindType(0x0EED, -1, 'backpack')
    VAR saved = UO.FindFullQuantity()
    UO.FindType(0x0F7A, -1, 'backpack')
    UO.Print(STR(saved))
    UO.Print(STR(UO.FindFullQuantity()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El primer type es oro; 0x0F7A es otro reactivo. El segundo FindType sustituye la instantánea. saved conserva el valor anterior; la última lectura usa el nuevo resultado.

---

[ru](API-UO-FindFullQuantity) · [en](API-UO-FindFullQuantity-en) · [uk](API-UO-FindFullQuantity-uk) · [de](API-UO-FindFullQuantity-de) · [fr](API-UO-FindFullQuantity-fr) · [it](API-UO-FindFullQuantity-it) · [es](API-UO-FindFullQuantity-es) · [zh-tw](API-UO-FindFullQuantity-zh-tw) · [ja](API-UO-FindFullQuantity-ja) · [ko](API-UO-FindFullQuantity-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
