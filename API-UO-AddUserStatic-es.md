# UO.AddUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Agrega una entrada estática personalizada al estado del script local. El valor numérico graphic se utiliza para comprobar obstáculos localmente con pathfinder; el objeto no se crea en el servidor. Una llamada de dos argumentos con texto sin numerar conserva los valores de legacy y no agrega estática a pathfinder.

## Sintaxis exacta

```text
UO.AddUserStatic(StaticItem:Any, WorldNum:Any) -> Any
UO.AddUserStatic(graphic:Any, x:Any, y:Any, z:Any, hue:Any, map:Any) -> Integer
```

## Parámetros

- `StaticItem` — valor de texto numérico graphic o legacy.
- `WorldNum` — índice de mapa para grabación o estática local.
- `graphic` — Estática ID de `0` a `65535`.
- `z` — altura. Cuando se agrega a pathfinder, el valor se limita al rango signed byte.
- `hue` — hue; cuando se agrega, se limita al rango de `0` a `65535`.
- `map` — índice de mapas; para el procesamiento del administrador, el rango está limitado a `0`–`255`.
- `x` — Estática del usuario mundial X; Integer. El administrador acepta coordenadas dentro del mapa cargado actualmente.
- `y` — Estática del usuario mundial Y; Integer. El administrador acepta coordenadas dentro del mapa cargado actualmente.

## Devuelve

Entrada positiva ID creada. Para la forma de seis parámetros, `graphic`, `x`, `y` o `map` negativos, así como `graphic` por encima de `65535`, dan como resultado `-1`. ID se puede pasar a `UO.UserStaticExists`, `UO.RemoveUserStatic` o usarse para verificar/eliminar una entrada legacy. El ID devuelto en sí no confirma que la estática será visible o aplicada en el servidor.

## Comportamiento

- - `UO.AddUserStatic('tree', 0)`: dado que `tree` no es un número, almacena un par de valores originales como un registro legacy en el estado runtime; pathfinder no lo utiliza.
- Una llamada de dos parámetros con el numérico graphic suma la estática de este graphic a las coordenadas actuales del personaje, con las `z` y hue `0` del personaje.
- Una llamada de seis parámetros agrega una estática con el graphic, las coordenadas, la altura, el hue y el mapa dados. Pathfinding lo tiene en cuenta únicamente en la tarjeta activa y de acuerdo con los flags graphic en el cliente tiledata.

Estas entradas son locales para el cliente de script: no crean un objeto de juego, no realizan una solicitud de red ni cambian los datos de shard.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Agrega una entrada estática personalizada al estado del script local. El valor numérico graphic se utiliza para la verificación de obstáculos locales mediante pathfinder; el objeto no se crea en el servidor. Una llamada de dos argumentos con texto sin numerar conserva los valores de legacy y no agrega estática a pathfinder. En esta etapa, se llaman `GetX`, `GetY`, `GetZ`. El estado de `NextUserStaticId`, `UserStatics` es leído o modificado. Las ramas de error arrojan NativeSubrutineException: las condiciones se dan en el código. - `UO.AddUserStatic('tree', 0)`: dado que `tree` no es un número, almacena el par de valores originales como un registro legacy en el estado runtime; pathfinder no lo utiliza.
- Una llamada de dos parámetros con el numérico graphic suma la estática de este graphic a las coordenadas actuales del personaje, con las `z` y hue `0` del personaje.
- Una llamada de seis parámetros agrega una estática con el graphic, las coordenadas, la altura, el hue y el mapa dados. Pathfinding lo tiene en cuenta sólo en la tarjeta activa y de acuerdo con los flags graphic en el cliente tiledata.

Estas entradas son locales para el cliente de script: no crean un objeto de juego, no realizan una solicitud de red ni cambian los datos de shard.

```csharp
case "adduserstatic":
                {
                    int map = Arg(1, bridge.WorldNumber);
                    if (arguments[0].Kind != InjectionValueKind.Array)
                    {
                        int graphic = 0;
                        if (arguments[0].Kind == InjectionValueKind.String &&
                            !NumberConversions.TryStr2Int(arguments[0].String, out graphic))
                        {
                            int legacyId = state.NextUserStaticId++;
                            state.UserStatics[legacyId] = Text(0) + "|" + Text(1);
                            return new InjectionValue(legacyId);
                        }
                        graphic = arguments[0].Kind == InjectionValueKind.String
                            ? graphic
                            : NumberConversions.ToInt(arguments[0]);
                        return new InjectionValue(AddUserStatic(graphic, bridge.GetX(bridge.Self), bridge.GetY(bridge.Self),
                            bridge.GetZ(bridge.Self), 0, map));
                    }
                    if (arguments[0].Array.Length < 4)
                        throw new NativeSubrutineException("AddUserStatic expects [graphic,x,y,z,color] and world number, or graphic,x,y,z,color,world.");
                    InjectionValue[] item = arguments[0].Array;
                    return new InjectionValue(AddUserStatic(
                        NumberConversions.ToInt(item[0]), NumberConversions.ToInt(item[1]), NumberConversions.ToInt(item[2]),
                        NumberConversions.ToInt(item[3]), item.Length > 4 ? NumberConversions.ToInt(item[4]) : 0, map));
                }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. Register

El método `Register` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
            metadata.Add(new NativeSubrutineDefinition("UO.UserStaticExists", (Func<InjectionValue, int>)UserStaticExists));
            metadata.Add(new NativeSubrutineDefinition("UO.AddUserStatic", 6, values => new InjectionValue(AddUserStatic(
                    NumberConversions.ToInt(values[0]), NumberConversions.ToInt(values[1]), NumberConversions.ToInt(values[2]),
                    NumberConversions.ToInt(values[3]), NumberConversions.ToInt(values[4]), NumberConversions.ToInt(values[5]))),
                new[] { "graphic", "x", "y", "z", "hue", "map" },
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Register`.

#### 3. AddUserStatic

El método `AddUserStatic` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `AddUserStatic`. El estado de `NextUserStaticId`, `UserStatics` es leído o modificado.

```csharp
private int AddUserStatic(int graphic, int x, int y, int z, int hue, int map)
        {
            if (graphic < 0 || graphic > ushort.MaxValue || x < 0 || y < 0 || map < 0)
                return -1;
            int id = state.NextUserStaticId++;
            state.UserStatics[id] = string.Join("|", graphic, x, y, z, hue, map);
            bridge.AddUserStatic(id, graphic, x, y, z, hue, map);
            return id;
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `AddUserStatic`.

#### 4. AddUserStatic

El método `AddUserStatic` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
internal void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map)
        {
            if (id <= 0 || graphic < 0 || graphic > ushort.MaxValue || x < 0 || x > ushort.MaxValue
                || y < 0 || y > ushort.MaxValue || map < 0 || map > byte.MaxValue)
                return;
            _userStatics[id] = new UserStaticInfo(id, (ushort)graphic, (ushort)x, (ushort)y,
                (sbyte)Math.Clamp(z, sbyte.MinValue, sbyte.MaxValue), (ushort)Math.Clamp(hue, 0, ushort.MaxValue), (byte)map);
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `AddUserStatic`.

#### 5. GetX

El método `GetX` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetX`.

#### 6. GetY

El método `GetY` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetY`.

#### 7. GetZ

El método `GetZ` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetZ(int id) => WithEntity(id, e => e.Z);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetZ`.

#### 8. AddUserStatic

El método `AddUserStatic` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `AddUserStatic`.

```csharp
public void AddUserStatic(int id, int graphic, int x, int y, int z, int hue, int map) =>
            Invoke(() => _manager.AddUserStatic(id, graphic, x, y, z, hue, map));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `AddUserStatic`.

Resultado del comando externo: ID positivo del registro creado. Para la forma de seis parámetros, `graphic`, `x`, `y` o `map` negativos, así como `graphic` por encima de `65535`, dan como resultado `-1`. ID se puede pasar a `UO.UserStaticExists`, `UO.RemoveUserStatic` o usarse para verificar/eliminar una entrada legacy. El ID devuelto en sí no confirma que la estática será visible o aplicada en el servidor.


## Ejemplos

### Guarde el par como datos legacy; El texto StaticItem no crea un obstáculo para pathfinder.

```vb
# Guarde el par como datos legacy; El texto StaticItem no crea un obstáculo para pathfinder.
#
# Agrega una entrada estática personalizada al estado del script local. El valor numérico
# graphic se utiliza para comprobar obstáculos localmente con pathfinder; el objeto no se crea
# en el servidor. Una llamada de dos argumentos con texto sin numerar conserva los valores de
# legacy y no agrega estática a pathfinder.
#
# Entrada positiva ID creada. Para la forma de seis parámetros, `graphic`, `x`, `y` o `map`
# negativos, así como `graphic` por encima de `65535`, dan como resultado `-1`. ID se puede
# pasar a `UO.UserStaticExists`, `UO.RemoveUserStatic` o usarse para verificar/eliminar una
# entrada legacy. El ID devuelto en sí no confirma que la estática será visible o aplicada en el
# servidor.

SUB Main()
    # Guarde el par como datos legacy; El texto StaticItem no crea un obstáculo para pathfinder.

    # Guarde el par como datos legacy; El texto StaticItem no crea un obstáculo para pathfinder.
    VAR legacyId = UO.AddUserStatic('tree', 0)
    UO.Print(CStr(legacyId))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Guarde el par como datos legacy; El texto StaticItem no crea un obstáculo para pathfinder.

### El numérico graphic se agrega a la posición del personaje en el mapa actual.

```vb
# El numérico graphic se agrega a la posición del personaje en el mapa actual.
#
# Agrega una entrada estática personalizada al estado del script local. El valor numérico
# graphic se utiliza para comprobar obstáculos localmente con pathfinder; el objeto no se crea
# en el servidor. Una llamada de dos argumentos con texto sin numerar conserva los valores de
# legacy y no agrega estática a pathfinder.
#
# Entrada positiva ID creada. Para la forma de seis parámetros, `graphic`, `x`, `y` o `map`
# negativos, así como `graphic` por encima de `65535`, dan como resultado `-1`. ID se puede
# pasar a `UO.UserStaticExists`, `UO.RemoveUserStatic` o usarse para verificar/eliminar una
# entrada legacy. El ID devuelto en sí no confirma que la estática será visible o aplicada en el
# servidor.

SUB Main()
    # El numérico graphic se agrega a la posición del personaje en el mapa actual.

    # El numérico graphic se agrega a la posición del personaje en el mapa actual.
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El numérico graphic se agrega a la posición del personaje en el mapa actual.

### Agregue explícitamente static graphic local a la posición especificada y al mapa especificado.

```vb
# Agregue explícitamente static graphic local a la posición especificada y al mapa especificado.
#
# Agrega una entrada estática personalizada al estado del script local. El valor numérico
# graphic se utiliza para comprobar obstáculos localmente con pathfinder; el objeto no se crea
# en el servidor. Una llamada de dos argumentos con texto sin numerar conserva los valores de
# legacy y no agrega estática a pathfinder.
#
# Entrada positiva ID creada. Para la forma de seis parámetros, `graphic`, `x`, `y` o `map`
# negativos, así como `graphic` por encima de `65535`, dan como resultado `-1`. ID se puede
# pasar a `UO.UserStaticExists`, `UO.RemoveUserStatic` o usarse para verificar/eliminar una
# entrada legacy. El ID devuelto en sí no confirma que la estática será visible o aplicada en el
# servidor.

SUB Main()
    # Agregue explícitamente static graphic local a la posición especificada y al mapa especificado.

    # Agregue explícitamente static graphic local a la posición especificada y al mapa especificado.
    VAR staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum())
    UO.Print(CStr(staticId))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Agregue explícitamente static graphic local a la posición especificada y al mapa especificado.

---

[ru](API-UO-AddUserStatic) · [en](API-UO-AddUserStatic-en) · [uk](API-UO-AddUserStatic-uk) · [de](API-UO-AddUserStatic-de) · [fr](API-UO-AddUserStatic-fr) · [it](API-UO-AddUserStatic-it) · [es](API-UO-AddUserStatic-es) · [zh-tw](API-UO-AddUserStatic-zh-tw) · [ja](API-UO-AddUserStatic-ja) · [ko](API-UO-AddUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
