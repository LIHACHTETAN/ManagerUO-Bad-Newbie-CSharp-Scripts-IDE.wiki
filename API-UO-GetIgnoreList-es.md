# UO.GetIgnoreList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Muestra ID específico agregado al filtro serial a través de Ignore. Ayuda a comprobar qué elementos ya han sido procesados ​​y están excluidos de la investigación. Las reglas con nombre type/hue de AddIgnoreList no están incluidas en esta matriz.

## Sintaxis exacta

```text
UO.GetIgnoreList() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Array<Integer> — serial de la lista Ignore en orden numérico ascendente ID. Vacíe Array cuando la lista esté vacía. Es posible que ID ya no exista en el mundo; Estas son reglas de búsqueda, no una lista de elementos visibles.

## Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Array es una matriz con índices de 0. Guárdalo en VAR, revisa GetArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: verifique Exists(serial) antes de tomar medidas.
- En el cliente, el conjunto pertenece al estado general de los scripts del perfil. La matriz es una copia de: IgnoreOff(serial) borra una excepción, IgnoreReset borra todas las serial. No desactivan las reglas type/hue seleccionadas; Requieren SelectIgnoreList, DeleteIgnoreList o ClearIgnoreList. GetContent/GetEquipment y GetWorldItems sin argumentos no aplican este filtro por sí mismos.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Muestra ID específico agregado al filtro serial a través de Ignore. Ayuda a comprobar qué elementos ya han sido procesados ​​y están excluidos de la investigación. Las reglas con nombre type/hue de AddIgnoreList no están incluidas en esta matriz. En esta etapa se llama `GetIgnoreList`. Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor. Array es una matriz con índices de 0. Guárdalo en VAR, revisa GetArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: verifique Exists(serial) antes de tomar medidas. En el cliente, el conjunto pertenece al estado general de los scripts del perfil. La matriz es una copia: IgnoreOff(serial) borra una excepción, IgnoreReset borra todas las serial. No desactivan las reglas type/hue seleccionadas; Requieren SelectIgnoreList, DeleteIgnoreList o ClearIgnoreList. GetContent/GetEquipment y GetWorldItems sin argumentos no aplican este filtro por sí mismos.

```csharp
case "getignorelist":
                    return new InjectionValue(bridge.GetIgnoreList().Select(value => new InjectionValue(value)).ToArray());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetIgnoreList

El método `GetIgnoreList` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. El estado de `IgnoredSerials` es leído o cambiado.

```csharp
public int[] GetIgnoreList() => State.IgnoredSerials.OrderBy(serial => serial).ToArray();
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetIgnoreList`.

Resultado del comando externo: Array<Integer> - serial de la lista Ignore en orden numérico ascendente ID. Vacíe Array cuando la lista esté vacía. Es posible que ID ya no exista en el mundo; Estas son reglas de búsqueda, no una lista de elementos visibles.


## Ejemplos

### Obtener tamaño de lista

```vb
# Obtener tamaño de lista
#
# Muestra ID específico agregado al filtro serial a través de Ignore. Ayuda a comprobar qué
# elementos ya han sido procesados ​​y están excluidos de la investigación. Las reglas con
# nombre type/hue de AddIgnoreList no están incluidas en esta matriz.
#
# Array<Integer> — serial de la lista Ignore en orden numérico ascendente ID. Vacíe Array cuando
# la lista esté vacía. Es posible que ID ya no exista en el mundo; Estas son reglas de búsqueda,
# no una lista de elementos visibles.

SUB Main()
    # No hay parámetros; Se lee una instantánea de las excepciones obvias de serial. Una matriz
    # vacía no significa que no haya reglas con nombre type/hue.
    # Longitud: número de registros/ID. Esta no es la suma de Amount en pilas. La lista vacía da 0.

    # No hay parámetros; Se lee una instantánea de las excepciones obvias de serial. Una matriz vacía no significa que no haya reglas con nombre type/hue.
    VAR items = UO.GetIgnoreList()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay parámetros; Se lee una instantánea de las excepciones obvias de serial. Una matriz vacía no significa que no haya reglas con nombre type/hue.
- Longitud: número de registros/ID. Esta no es la suma de Amount en pilas. La lista vacía da 0.

### Omitir todos los encontrados ID

```vb
# Omitir todos los encontrados ID
#
# Muestra ID específico agregado al filtro serial a través de Ignore. Ayuda a comprobar qué
# elementos ya han sido procesados ​​y están excluidos de la investigación. Las reglas con
# nombre type/hue de AddIgnoreList no están incluidas en esta matriz.
#
# Array<Integer> — serial de la lista Ignore en orden numérico ascendente ID. Vacíe Array cuando
# la lista esté vacía. Es posible que ID ya no exista en el mundo; Estas son reglas de búsqueda,
# no una lista de elementos visibles.

SUB Main()
    # No hay parámetros; Se lee una instantánea de las excepciones obvias de serial. Una matriz
    # vacía no significa que no haya reglas con nombre type/hue.
    # items[i] - numérico serial. Hex se utiliza únicamente para salida. El bucle no accede al
    # último índice.

    # No hay parámetros; Se lee una instantánea de las excepciones obvias de serial. Una matriz vacía no significa que no haya reglas con nombre type/hue.
    VAR items = UO.GetIgnoreList()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay parámetros; Se lee una instantánea de las excepciones obvias de serial. Una matriz vacía no significa que no haya reglas con nombre type/hue.
- items[i] - numérico serial. Hex se utiliza únicamente para salida. El bucle no accede al último índice.

### Verifique la primera entrada antes de leer.

```vb
# Verifique la primera entrada antes de leer.
#
# Muestra ID específico agregado al filtro serial a través de Ignore. Ayuda a comprobar qué
# elementos ya han sido procesados ​​y están excluidos de la investigación. Las reglas con
# nombre type/hue de AddIgnoreList no están incluidas en esta matriz.
#
# Array<Integer> — serial de la lista Ignore en orden numérico ascendente ID. Vacíe Array cuando
# la lista esté vacía. Es posible que ID ya no exista en el mundo; Estas son reglas de búsqueda,
# no una lista de elementos visibles.

SUB Main()
    # No hay parámetros; Se lee una instantánea de las excepciones obvias de serial. Una matriz
    # vacía no significa que no haya reglas con nombre type/hue.
    # Se verifican dos cosas diferentes: el registro en la instantánea y la existencia del objeto
    # ahora. Orden sin clasificación explícita no significa cercanía.

    # No hay parámetros; Se lee una instantánea de las excepciones obvias de serial. Una matriz vacía no significa que no haya reglas con nombre type/hue.
    VAR items = UO.GetIgnoreList()
    IF GetArrayLength(items) > 0 THEN
        VAR first = items[0]
        IF UO.Exists(first) THEN
            UO.Print(UO.GetName(first))
        END IF
    ELSE
        UO.Print('Empty list')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay parámetros; Se lee una instantánea de las excepciones obvias de serial. Una matriz vacía no significa que no haya reglas con nombre type/hue.
- Se verifican dos cosas diferentes: el registro en la instantánea y la existencia del objeto ahora. Orden sin clasificación explícita no significa cercanía.

---

[ru](API-UO-GetIgnoreList) · [en](API-UO-GetIgnoreList-en) · [uk](API-UO-GetIgnoreList-uk) · [de](API-UO-GetIgnoreList-de) · [fr](API-UO-GetIgnoreList-fr) · [it](API-UO-GetIgnoreList-it) · [es](API-UO-GetIgnoreList-es) · [zh-tw](API-UO-GetIgnoreList-zh-tw) · [ja](API-UO-GetIgnoreList-ja) · [ko](API-UO-GetIgnoreList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
