# UO.GetFoundItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Crea una copia de la lista ID de la última búsqueda regular.

## Sintaxis exacta

```text
UO.GetFoundItems() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Array<Integer> es una matriz separada serial/ID en el orden de la última búsqueda. Vacíe Array si no hubo coincidencias. No contiene graphic, hue o Amount. Cambiar la matriz devuelta no edita la lista de búsqueda guardada.

## Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Array es una matriz con índices de 0. Guárdalo en VAR, revisa GetArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: verifique Exists(serial) antes de tomar medidas.
- Los datos pertenecen a la última búsqueda normal de este script. FindType con argumentos 1–5, FindTypeEx, Count/CountEx/CountGround reemplazan los resultados. No se requieren comandos avanzados de caracteres filtrados para cambiar esta instantánea.
- Una nueva búsqueda sin coincidencias restablece FindItem, FindCount y FindFullQuantity y borra GetFoundItems. La lectura de un resultado por sí sola no desencadena una nueva búsqueda.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Crea una copia de la lista ID de la última búsqueda regular. En esta etapa se llama `GetFoundItems`. Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor. Array es una matriz con índices de 0. Guárdalo en VAR, revisa GetArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: verifique Exists(serial) antes de tomar medidas. Los datos pertenecen a la última búsqueda normal de este script. FindType con argumentos 1–5, FindTypeEx, Count/CountEx/CountGround reemplazan los resultados. No se requieren comandos avanzados de caracteres filtrados para cambiar esta instantánea. Una nueva búsqueda sin coincidencias restablece FindItem, FindCount y FindFullQuantity y borra GetFoundItems. La lectura de un resultado por sí sola no desencadena una nueva búsqueda.

```csharp
case "getfounditems":
                    return new InjectionValue(bridge.GetFoundItems().Select(serial => new InjectionValue(serial)).ToArray());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetFoundItems

El método `GetFoundItems` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int[] GetFoundItems() => _foundItems.ToArray();
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetFoundItems`.

Resultado del comando externo: Array<Integer> - una matriz separada serial/ID en el orden de la última búsqueda. Vacíe Array si no hubo coincidencias. No contiene graphic, hue o Amount. Cambiar la matriz devuelta no edita la lista de búsqueda guardada.


## Ejemplos

### Obtener tamaño de lista

```vb
# Obtener tamaño de lista
#
# Crea una copia de la lista ID de la última búsqueda regular.
#
# Array<Integer> es una matriz separada serial/ID en el orden de la última búsqueda. Vacíe Array
# si no hubo coincidencias. No contiene graphic, hue o Amount. Cambiar la matriz devuelta no
# edita la lista de búsqueda guardada.

SUB Main()
    # El FindType habitual para el oro de la mochila está prefabricado. No hay parámetros.
    # Longitud: número de registros/ID. Esta no es la suma de Amount en pilas. La lista vacía da 0.

    # El FindType habitual para el oro de la mochila está prefabricado. No hay parámetros.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFoundItems()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El FindType habitual para el oro de la mochila está prefabricado. No hay parámetros.
- Longitud: número de registros/ID. Esta no es la suma de Amount en pilas. La lista vacía da 0.

### Omitir todos los encontrados ID

```vb
# Omitir todos los encontrados ID
#
# Crea una copia de la lista ID de la última búsqueda regular.
#
# Array<Integer> es una matriz separada serial/ID en el orden de la última búsqueda. Vacíe Array
# si no hubo coincidencias. No contiene graphic, hue o Amount. Cambiar la matriz devuelta no
# edita la lista de búsqueda guardada.

SUB Main()
    # El FindType habitual para el oro de la mochila está prefabricado. No hay parámetros.
    # items[i] - numérico serial. Hex se utiliza únicamente para salida. El bucle no accede al
    # último índice.

    # El FindType habitual para el oro de la mochila está prefabricado. No hay parámetros.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFoundItems()
    VAR i = 0
    WHILE i < GetArrayLength(items)
        UO.Print('0x' + Hex(items[i]))
        i = i + 1
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El FindType habitual para el oro de la mochila está prefabricado. No hay parámetros.
- items[i] - numérico serial. Hex se utiliza únicamente para salida. El bucle no accede al último índice.

### Verifique la primera entrada antes de leer.

```vb
# Verifique la primera entrada antes de leer.
#
# Crea una copia de la lista ID de la última búsqueda regular.
#
# Array<Integer> es una matriz separada serial/ID en el orden de la última búsqueda. Vacíe Array
# si no hubo coincidencias. No contiene graphic, hue o Amount. Cambiar la matriz devuelta no
# edita la lista de búsqueda guardada.

SUB Main()
    # El FindType habitual para el oro de la mochila está prefabricado. No hay parámetros.
    # Se verifican dos cosas diferentes: el registro en la instantánea y la existencia del objeto
    # ahora. Orden sin clasificación explícita no significa cercanía.

    # El FindType habitual para el oro de la mochila está prefabricado. No hay parámetros.
    VAR found = UO.FindType(0x0EED, -1, 'backpack')
    VAR items = UO.GetFoundItems()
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

- El FindType habitual para el oro de la mochila está prefabricado. No hay parámetros.
- Se verifican dos cosas diferentes: el registro en la instantánea y la existencia del objeto ahora. Orden sin clasificación explícita no significa cercanía.

---

[ru](API-UO-GetFoundItems) · [en](API-UO-GetFoundItems-en) · [uk](API-UO-GetFoundItems-uk) · [de](API-UO-GetFoundItems-de) · [fr](API-UO-GetFoundItems-fr) · [it](API-UO-GetFoundItems-it) · [es](API-UO-GetFoundItems-es) · [zh-tw](API-UO-GetFoundItems-zh-tw) · [ja](API-UO-GetFoundItems-ja) · [ko](API-UO-GetFoundItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
