# UO.SetBadObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Excluye de las siguientes rutas y consulta las rutas de las celdas alrededor de los objetos del mundo cargados seleccionados por graphic y hue.

## Sintaxis exacta

```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

## Parámetros

- `ObjType` — Artículo Graphic/type, 0..65535. 0xFFFF o -1 permite cualquier tipo. Este no es serial de una instancia específica.
- `Color` — Artículo Hue, 0..65535. 0xFFFF o -1 permite cualquier color; 0 significa exactamente hue 0.
- `Radius` — Radio en celdas, 0..255 inclusive. 0 excluye una celda de artículo. R excluye el cuadrado max(abs(dx),abs(dy)) <= R que lo rodea, incluidos los cuadrados diagonales.

## Devuelve

Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número de pasos.

## Comportamiento

- Se requieren parámetros. Un rango inadecuado provoca un error de secuencia de comandos en lugar de un truncamiento silencioso del número.
- Las reglas se acumulan en el actual runtime. Las reglas de coincidencia se combinan: el radio más grande se aplica a un elemento. ClearBadObjectList elimina todas estas reglas.
- Se tienen en cuenta los elementos dinámicos cargados con Container=0, incluidas las puertas disponibles para el cliente. Este filtro no selecciona los elementos dentro de contenedores, NPC y estáticas de mapas. Para caracteres utilice avoidMobiles, para celdas individuales - SetBadLocation.
- Cuando inicia MoveXY/NewMoveXY/MoveXYZ/PMove o GetPathArray/GetPathArray3D, se crea una instantánea de las reglas y posiciones de los elementos. Otros cambios en el mundo y la lista no cambian esta instantánea; un nuevo lanzamiento recibe nuevos datos.
- El filtro no envía nada al servidor, no fuerza al contenedor cerrado a cargar contenido y no cambia el movimiento manual. Las reglas X/Y no tienen una restricción separada para Z.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Excluye de las siguientes rutas y consulta las rutas de las celdas alrededor de los objetos del mundo cargados seleccionados por graphic y hue.

Formularios registrados:
```text
UO.SetBadObject(ObjType:Any, Color:Any, Radius:Any) -> Unit
```

Se requieren parámetros. Un rango inadecuado provoca un error de secuencia de comandos en lugar de un truncamiento silencioso del número.

Fragmento probado C#:
```csharp
case "setbadobject":
                {
                    int type = ResolveType(arguments[0]), hue = Arg(1), radius = Arg(2);
                    if (type < -1 || type > ushort.MaxValue || hue < -1 || hue > ushort.MaxValue || radius < 0 || radius > byte.MaxValue)
                        throw new NativeSubrutineException("UO.SetBadObject requires type/color 0..65535 (or -1) and radius 0..255.");
                    state.BadObjects.Add(type + "," + hue + "," + radius);
                    return InjectionValue.Unit;
                }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ResolveType

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Las reglas se acumulan en el actual runtime. Las reglas de coincidencia se combinan: el radio más grande se aplica a un elemento. ClearBadObjectList elimina todas estas reglas.

Fragmento probado C#:
```csharp
private int ResolveType(string type) => ResolveType(new InjectionValue(type));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ResolveType`.

#### 3. ResolveType

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Se tienen en cuenta los elementos dinámicos cargados con Container=0, incluidas las puertas accesibles al cliente. Este filtro no selecciona los elementos dentro de contenedores, NPC y estáticas de mapas. Para caracteres utilice avoidMobiles, para celdas individuales - SetBadLocation.

Fragmento probado C#:
```csharp
private int ResolveType(InjectionValue type)
        {
            if (type.Kind == InjectionValueKind.String && state.Types.TryGet(type.String, out int graphic))
                return graphic;
            return NumberConversions.ToInt(type);
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ResolveType`.

#### 4. ResolveType

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Cuando inicia MoveXY/NewMoveXY/MoveXYZ/PMove o GetPathArray/GetPathArray3D, se crea una instantánea de las reglas y posiciones de los elementos. Otros cambios en el mundo y la lista no cambian esta instantánea; un nuevo lanzamiento recibe nuevos datos.

Fragmento probado C#:
```csharp
targetTypeValue,
                ResolveType(type),
                NumberConversions.ToInt(x),
                NumberConversions.ToInt(y),
                NumberConversions.ToInt(z)
            );
        }

        public int IsTargeting() => bridge.IsTargeting();

        public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ResolveType`.

#### 5. IsTargeting

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El filtro no envía nada al servidor, no fuerza al contenedor cerrado a cargar contenido y no cambia el movimiento manual. Las reglas X/Y no tienen una restricción separada para Z.

Fragmento probado C#:
```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsTargeting`.

#### 6. GetWaitTargetQueue

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El filtro no envía nada al servidor, no fuerza al contenedor cerrado a cargar contenido y no cambia el movimiento manual. Las reglas X/Y no tienen una restricción separada para Z.

Fragmento probado C#:
```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetWaitTargetQueue`.

#### 7. CancelTarget

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El filtro no envía nada al servidor, no fuerza al contenedor cerrado a cargar contenido y no cambia el movimiento manual. Las reglas X/Y no tienen una restricción separada para Z.

Fragmento probado C#:
```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CancelTarget`.

Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número de pasos.


## Ejemplos

### Omitir objetos de cierto tipo

```vb
# Omitir objetos de cierto tipo
#
# Excluye de las siguientes rutas y consulta las rutas de las celdas alrededor de los objetos del mundo cargados,
# seleccionado por graphic y hue.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false y no es un número
# pasos.

SUB Main()
    # ObjType=0x398C - ejemplo graphic: reemplace con el tipo de obstáculo en su servidor. Color=0xFFFF
    # elige cualquier color; Radius=1 elimina el cuadrado 3×3 alrededor de cada elemento coincidente.
    # NewMoveXY va cinco celdas al este, con X/Y exacto, a pie, sin callback y con timeout=5000
    # sra. ok=1 significa lograr la meta; 0 no confirma la omisión.

    UO.SetBadObject(0x398C, 0xFFFF, 1)
    VAR ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), TRUE, 0, FALSE, 0, 5000)
    UO.Print(STR(ok))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ObjType=0x398C - ejemplo graphic: reemplace con el tipo de obstáculo en su servidor. Color=0xFFFF selecciona cualquier color; Radius=1 elimina el cuadrado 3×3 alrededor de cada elemento coincidente.
- NewMoveXY va cinco celdas al este, con X/Y exacto, a pie, sin callback y con timeout=5000 más. ok=1 significa lograr la meta; 0 no confirma la omisión.

### Verifique el camino con el color exacto sin movimiento.

```vb
# Verifique el camino con el color exacto sin movimiento.
#
# Excluye de las siguientes rutas y consulta las rutas de las celdas alrededor de los objetos del mundo cargados,
# seleccionado por graphic y hue.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false y no es un número
# pasos.

SUB Main()
    # Color=0x0044 selecciona solo este hue y Radius=0 excluye solo la celda ocupada por el elemento.
    # ClearBadObjectList elimina las reglas de tipo y color anteriores.
    # GetPathArray devuelve los registros [x,y,z], incluido el origen. Una matriz vacía significa
    # falta de un camino completo bajo las restricciones actuales. El personaje permanece en su lugar.

    UO.ClearBadObjectList()
    UO.SetBadObject(0x398C, 0x0044, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    UO.Print("Path records: " + STR(GetArrayLength(path)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Color=0x0044 selecciona solo este hue y Radius=0 excluye solo la celda ocupada por el elemento. ClearBadObjectList elimina las reglas de tipo y color anteriores.
- GetPathArray devuelve los registros [x,y,z], incluido el origen. Una matriz vacía significa que no existe una ruta completa dadas las restricciones actuales. El personaje permanece en su lugar.

### Excluir temporalmente celdas de cualquier objeto del mundo.

```vb
# Excluir temporalmente celdas de cualquier objeto del mundo.
#
# Excluye de las siguientes rutas y consulta las rutas de las celdas alrededor de los objetos del mundo cargados,
# seleccionado por graphic y hue.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false y no es un número
# pasos.

SUB Main()
    # ObjType=-1 y Color=-1 - ambos wildcard. Radius=0 excluye celdas de todos los elementos cargados
    # mundo, pero no NPC ni el contenido de las bolsas.
    # La limpieza se aplica a solicitudes futuras. Se guarda el path ya recibido; esta es una serie de coordenadas, y
    # ruta no activa.

    UO.SetBadObject(-1, -1, 0)
    VAR path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), TRUE, 0)
    UO.ClearBadObjectList()
    UO.Print(STR(GetArrayLength(path)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ObjType=-1 y Color=-1 - ambos wildcard. Radius=0 excluye las celdas de todos los elementos del mundo cargados, pero no NPC ni el contenido de las bolsas.
- La limpieza se aplica a solicitudes futuras. Se guarda el path ya recibido; Este es un conjunto de coordenadas, no la ruta activa.

---

[ru](API-UO-SetBadObject) · [en](API-UO-SetBadObject-en) · [uk](API-UO-SetBadObject-uk) · [de](API-UO-SetBadObject-de) · [fr](API-UO-SetBadObject-fr) · [it](API-UO-SetBadObject-it) · [es](API-UO-SetBadObject-es) · [zh-tw](API-UO-SetBadObject-zh-tw) · [ja](API-UO-SetBadObject-ja) · [ko](API-UO-SetBadObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
