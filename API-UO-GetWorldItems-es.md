# UO.GetWorldItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Devuelve una matriz ID de elementos del mundo o del contenedor seleccionado.

## Sintaxis exacta

```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

## Parámetros

- `type` — El primer argumento de la forma filtrada: graphic/type, -1 o 0xFFFF - cualquiera. Esto no es serial. Sin todos los argumentos, se utiliza un formulario separado sin filtrado.
- `color` — Hue; predeterminado -1, cualquier color. 0xFFFF también acepta cualquier hue.
- `distance` — Radio en celdas según X/Y. Un valor negativo o ausencia utiliza FindDistance; 0 significa la misma celda. Para un contenedor, se verifica la distancia al contenedor, no su X/Y interno.
- `container` — El valor predeterminado es la tierra. ground, numérico 0/1 y sus cadenas - tierra. backpack, my y -1 numéricos son el contenido directo de la mochila. Serial/hex-string/alias del contenedor - su contenido directo; self selecciona elementos cuyo padre es un carácter. Un nombre desconocido y una mochila perdida dan un conjunto vacío, no un terreno.
- `nearest` — El valor predeterminado es FALSE. TRUE ordena por distancia y luego por serial numérico. Para un contenedor, la distancia para todos los resultados es la misma.
- `maxZ` — Diferencia de altura permitida respecto a self. Un valor negativo o ausencia utiliza FindVertical; 0 requiere la misma altura. En un contenedor, se toma la altura del propio contenedor.

## Devuelve

Array<Integer> - Elementos serial/ID, no type, coordenadas o Amount. Array vacío sin coincidencias. GetWorldItems() devuelve todos los elementos cargados fuera de los contenedores sin Ignore/range/height; GetWorldItems(type,...) utiliza los filtros enumerados y Ignore. Los reproductores NPC/no están incluidos de ninguna forma.

## Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Array es una matriz con índices de 0. Guárdalo en VAR, revisa GetArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: verifique Exists(serial) antes de tomar medidas.
- La imagen FindItem/FindCount/GetFoundItems no cambia. El equipo no abre el contenedor ni revisa las bolsas cerradas.
- Para desactivar las restricciones, -1 no es suficiente: es una elección de la configuración actual, no un radio infinito. Especifique el distance/maxZ no negativo deseado o utilice el formulario sin argumentos para todos los elementos terrestres cargados.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Devuelve una matriz ID de elementos del mundo o del contenedor seleccionado.

Formularios registrados:
```text
UO.GetWorldItems() -> Any
UO.GetWorldItems(type:Any) -> Any
UO.GetWorldItems(type:Any, color:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any) -> Any
UO.GetWorldItems(type:Any, color:Any, distance:Any, container:Any, nearest:Any, maxZ:Any) -> Any
```

Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.

Fragmento probado C#:
```csharp
case "getworlditems":
                    return new InjectionValue(bridge.GetWorldItems().Select(serial => new InjectionValue(serial)).ToArray());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. RegisterCompactSearchApi

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Array es una matriz con índices de 0. Guárdalo en VAR, revisa GetArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: verifique Exists(serial) antes de tomar medidas.

Fragmento probado C#:
```csharp
                string[] names = { "type", "color", "distance", "container", "nearest", "maxZ" };
                targetMetadata.Add(new NativeSubrutineDefinition("UO.GetWorldItems", capturedArity,
                    values => CompactGetWorldItems(values), names.Take(capturedArity).ToArray(), null));
            }

```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `RegisterCompactSearchApi`.

#### 3. GetWorldItems

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

La imagen FindItem/FindCount/GetFoundItems no cambia. El equipo no abre el contenedor ni revisa las bolsas cerradas.

Fragmento probado C#:
```csharp
public int[] GetWorldItems() => Invoke(() => _world.Items.Values
            .Where(item => !item.IsDestroyed && item.OnGround)
            .Select(item => (int)item.Serial).ToArray());
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetWorldItems`.

#### 4. GetFindVertical

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Para desactivar las restricciones, -1 no es suficiente: es una elección de la configuración actual, no un radio infinito. Especifique el distance/maxZ no negativo deseado o utilice el formulario sin argumentos para todos los elementos terrestres cargados.

Fragmento probado C#:
```csharp
public int GetFindVertical() => State.FindVertical;
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetFindVertical`.

Array<Integer> - Elementos serial/ID, no type, coordenadas o Amount. Array vacío sin coincidencias. GetWorldItems() devuelve todos los elementos cargados fuera de los contenedores sin Ignore/range/height; GetWorldItems(type,...) utiliza los filtros enumerados y Ignore. Los reproductores NPC/no están incluidos de ninguna forma.


## Ejemplos

### Cuente todos los artículos terrestres cargados

```vb
# Cuente todos los artículos terrestres cargados
#
# Devuelve una matriz ID de elementos del mundo o del contenedor seleccionado.
#
# Array<Integer> - Elementos serial/ID, no type, coordenadas o Amount. Vacío Array sin
# coincidencias. GetWorldItems() devuelve todos los elementos cargados fuera de los contenedores sin
# Ignore/alcance/altitud; GetWorldItems(type,...) utiliza los filtros enumerados y Ignore.
# NPC/los jugadores no están incluidos de ninguna forma.

SUB Main()
    # Sin parámetros: formulario especial sin filtros.
    # El resultado no significa todos los elementos del mapa o del servidor. Ignore no se aplica aquí.

    VAR items = UO.GetWorldItems()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sin parámetros: formulario especial sin filtros.
- El resultado no significa todos los elementos del mapa o del servidor. Ignore no se aplica aquí.

### Encuentre la pila más cercana del tipo y color deseado

```vb
# Encuentre la pila más cercana del tipo y color deseado
#
# Devuelve una matriz ID de elementos del mundo o del contenedor seleccionado.
#
# Array<Integer> - Elementos serial/ID, no type, coordenadas o Amount. Vacío Array sin
# coincidencias. GetWorldItems() devuelve todos los elementos cargados fuera de los contenedores sin
# Ignore/alcance/altitud; GetWorldItems(type,...) utiliza los filtros enumerados y Ignore.
# NPC/los jugadores no están incluidos de ninguna forma.

SUB Main()
    # type=0x0EED - oro, color=-1 - cualquiera; distance=5, container=ground, nearest=TRUE, maxZ=3.
    # La primera entrada es el elemento no ignorable que más se acerca; la distancia no controla las paredes o
    # Disponibilidad de traslado.

    VAR items = UO.GetWorldItems(0x0EED, -1, 5, 'ground', TRUE, 3)
    IF GetArrayLength(items) > 0 THEN
        VAR item = items[0]
        IF UO.Exists(item) THEN
            UO.Print('Nearest ID: 0x' + Hex(item))
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- type=0x0EED - oro, color=-1 - cualquiera; distance=5, container=ground, nearest=TRUE, maxZ=3.
- La primera entrada es el elemento no ignorable que más se acerca; la distancia no controla las paredes ni conlleva accesibilidad.

### Calcula el contenido directo de la mochila.

```vb
# Calcula el contenido directo de la mochila.
#
# Devuelve una matriz ID de elementos del mundo o del contenedor seleccionado.
#
# Array<Integer> - Elementos serial/ID, no type, coordenadas o Amount. Vacío Array sin
# coincidencias. GetWorldItems() devuelve todos los elementos cargados fuera de los contenedores sin
# Ignore/alcance/altitud; GetWorldItems(type,...) utiliza los filtros enumerados y Ignore.
# NPC/los jugadores no están incluidos de ninguna forma.

SUB Main()
    # Cualquier type/color; my elige una mochila. La distancia 20 y la diferencia Z 255 se refieren al contenedor.
    # FALSE conserva el orden original.
    # Se cuentan las líneas rectas items, no las que están en las pilas ni el contenido de las bolsas anidadas. sin mochila
    # devuelve Array vacío.

    VAR items = UO.GetWorldItems(-1, -1, 20, 'my', FALSE, 255)
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Cualquier type/color; my elige una mochila. La distancia 20 y la diferencia Z 255 se refieren al contenedor. FALSE mantiene el orden original.
- Se cuentan las líneas rectas items, no las que están en las pilas ni el contenido de las bolsas anidadas. Sin la mochila se devuelve el Array vacío.

---

[ru](API-UO-GetWorldItems) · [en](API-UO-GetWorldItems-en) · [uk](API-UO-GetWorldItems-uk) · [de](API-UO-GetWorldItems-de) · [fr](API-UO-GetWorldItems-fr) · [it](API-UO-GetWorldItems-it) · [es](API-UO-GetWorldItems-es) · [zh-tw](API-UO-GetWorldItems-zh-tw) · [ja](API-UO-GetWorldItems-ja) · [ko](API-UO-GetWorldItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
