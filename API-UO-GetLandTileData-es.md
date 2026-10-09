# UO.GetLandTileData

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el registro de referencia terrestre ampliado de tiledata.

## Sintaxis exacta

```text
UO.GetLandTileData(Tile:Any) -> Any
```

## Parámetros

- `Tile` — Registros Graphic/type, no serial ni un índice dentro de la celda. La tabla de terreno la elige el propio nombre del equipo.

## Devuelve

Array de los campos 7 para graphic válido. Todos los campos Integer, excepto name (String):

- Registros `[0] graphic` - graphic/type.
- `[1] flags`: bits de bandera 32 de orden inferior.
- `[2] name` - nombre de tiledata (String).
- `[3] texId` - ID texturas del suelo.
- `[4] wet` - 1 si está instalado wet, en caso contrario 0.
- `[5] impassable` - 1 si es impassable, en caso contrario 0.
- `[6] noDiagonal` — 1 si es noDiagonal, en caso contrario 0.

Para un graphic no válido, no hay propiedades de referencia: se devuelve la matriz corta `[переданный graphic, 0, ""]`. Verifique la extensión completa antes de leer las propiedades. Esto no es Pascal record ni una lista de objetos.

## Comportamiento

- El comando dice tiledata y no requiere un artículo con este graphic en el mundo. Las banderas describen el recurso; el resultado no reemplaza una verificación de ruta completa.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee el registro de referencia terrestre ampliado de tiledata. El comando dice tiledata y no requiere un artículo con este graphic en el mundo. Las banderas describen el recurso; el resultado no reemplaza una verificación de ruta completa.

```csharp
case "getlandtiledata":
                    return BuildTileData(0, Arg(0));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. BuildTileData

El método `BuildTileData` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
return BuildTileData(0, Arg(0));
                case "getstatictiledata":
                    return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `BuildTileData`.

#### 3. BuildTileData

El método `BuildTileData` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
return BuildTileData(1, Arg(0));
                case "getlandtilesarray":
                    return FindPortableTiles(Arg(0), Arg(1), Arg(2), Arg(3), Arg(4), new[] { Arg(5) }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `BuildTileData`.

#### 4. BuildTileData

El método `BuildTileData` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa, se llaman `GetTileFlags`, `GetTileDataName`, `GetTileDataProperties`.

```csharp
private InjectionValue BuildTileData(int group, int tileId)
        {
            // Preserve the old [graphic, flags] indexes and append richer data.
            // Land: [graphic, flags, name, texId, wet, impassable, noDiagonal].
            // Static: [graphic, flags, name, weight, layer, count, animId, hue,
            //          lightIndex, height, wet, impassable, surface, foliage,
            //          door, wall, container].
            var values = new List<InjectionValue>
            {
                new InjectionValue(tileId),
                new InjectionValue(unchecked((int)bridge.GetTileFlags(group, tileId))),
                new InjectionValue(bridge.GetTileDataName(group, tileId))
            };
            values.AddRange(bridge.GetTileDataProperties(group, tileId).Select(value => new InjectionValue(value)));
            return new InjectionValue(values.ToArray());
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `BuildTileData`.

#### 5. GetTileFlags

El método `GetTileFlags` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public long GetTileFlags(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.LandData[tileId].Flags);
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return unchecked((long)(ulong)Client.UO.FileManager.TileData.StaticData[tileId].Flags);
            return 0L;
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetTileFlags`.

#### 6. GetTileDataName

El método `GetTileDataName` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string GetTileDataName(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
                return Client.UO.FileManager.TileData.LandData[tileId].Name ?? string.Empty;
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
                return Client.UO.FileManager.TileData.StaticData[tileId].Name ?? string.Empty;
            return string.Empty;
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetTileDataName`.

#### 7. GetTileDataProperties

El método `GetTileDataProperties` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int[] GetTileDataProperties(int group, int tileId) => Invoke(() =>
        {
            if (group == 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.LandData.Length)
            {
                ref LandTiles data = ref Client.UO.FileManager.TileData.LandData[tileId];
                return new[] { (int)data.TexID, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsNoDiagonal ? 1 : 0 };
            }
            if (group != 0 && tileId >= 0 && tileId < Client.UO.FileManager.TileData.StaticData.Length)
            {
                ref StaticTiles data = ref Client.UO.FileManager.TileData.StaticData[tileId];
                return new[]
                {
                    (int)data.Weight, (int)data.Layer, data.Count, (int)data.AnimID, (int)data.Hue, (int)data.LightIndex,
                    (int)data.Height, data.IsWet ? 1 : 0, data.IsImpassable ? 1 : 0, data.IsSurface ? 1 : 0,
                    data.IsFoliage ? 1 : 0, data.IsDoor ? 1 : 0, data.IsWall ? 1 : 0, data.IsContainer ? 1 : 0
                };
            }
            return Array.Empty<int>();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetTileDataProperties`.

Resultado del comando externo: Array de los campos 7 para graphic válido. Todos los campos Integer, excepto name (String):

- Registros `[0] graphic` - graphic/type.
- `[1] flags`: bits de bandera 32 de orden inferior.
- `[2] name` - nombre de tiledata (String).
- `[3] texId` - ID texturas del suelo.
- `[4] wet` - 1 si está instalado wet, en caso contrario 0.
- `[5] impassable` - 1 si es impassable, en caso contrario 0.
- `[6] noDiagonal` — 1 si es noDiagonal, en caso contrario 0.

Para un graphic no válido, no hay propiedades de referencia: se devuelve la matriz corta `[переданный graphic, 0, ""]`. Verifique la extensión completa antes de leer las propiedades. Esto no es Pascal record ni una lista de objetos.


## Ejemplos

### Leer nombre de entrada

```vb
# Leer nombre de entrada
#
# Lee el registro de referencia terrestre ampliado de tiledata.
#
# Array de los campos 7 para graphic válido. Todos los campos Integer, excepto name (String):
#
# - Registros `[0] graphic` - graphic/type.
# - `[1] flags`: bits de bandera 32 de orden inferior.
# - `[2] name` - nombre de tiledata (String).
# - `[3] texId` - ID texturas del suelo.
# - `[4] wet` - 1 si está instalado wet, en caso contrario 0.
# - `[5] impassable` - 1 si es impassable, en caso contrario 0.
# - `[6] noDiagonal` — 1 si es noDiagonal, en caso contrario 0.
#
# Para un graphic no válido, no hay propiedades de referencia: se devuelve la matriz corta
# `[переданный graphic, 0, ""]`. Verifique la extensión completa antes de leer las propiedades.
# Esto no es Pascal record ni una lista de objetos.

SUB Main()
    # Tile: graphic numérico de la tabla seleccionada.
    # data[2] contiene el nombre. La verificación de longitud separa una entrada completa de una
    # entrada corta de un graphic no válido.

    # Tile: graphic numérico de la tabla seleccionada.
    VAR data = UO.GetLandTileData(0x0003)
    IF GetArrayLength(data) = 7 THEN
        UO.Print(data[2])
    ELSE
        UO.Print('Tiledata entry is unavailable')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Tile: graphic numérico de la tabla seleccionada.
- data[2] contiene el nombre. La verificación de longitud separa una entrada completa de una entrada corta de un graphic no válido.

### Verificar bandera booleana individual

```vb
# Verificar bandera booleana individual
#
# Lee el registro de referencia terrestre ampliado de tiledata.
#
# Array de los campos 7 para graphic válido. Todos los campos Integer, excepto name (String):
#
# - Registros `[0] graphic` - graphic/type.
# - `[1] flags`: bits de bandera 32 de orden inferior.
# - `[2] name` - nombre de tiledata (String).
# - `[3] texId` - ID texturas del suelo.
# - `[4] wet` - 1 si está instalado wet, en caso contrario 0.
# - `[5] impassable` - 1 si es impassable, en caso contrario 0.
# - `[6] noDiagonal` — 1 si es noDiagonal, en caso contrario 0.
#
# Para un graphic no válido, no hay propiedades de referencia: se devuelve la matriz corta
# `[переданный graphic, 0, ""]`. Verifique la extensión completa antes de leer las propiedades.
# Esto no es Pascal record ni una lista de objetos.

SUB Main()
    # data[5] - campo separado impassable: 1=true, 0=false.
    # Esta verificación no tiene en cuenta otros objetos en la celda ni las habilidades del
    # personaje.

    # data[5] - campo separado impassable: 1=true, 0=false.
    VAR data = UO.GetLandTileData(0x0003)
    IF GetArrayLength(data) = 7 THEN
        IF data[5] THEN
            UO.Print('Impassable flag is set')
        ELSE
            UO.Print('Impassable flag is not set')
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- data[5] - campo separado impassable: 1=true, 0=false.
- Esta verificación no tiene en cuenta otros objetos en la celda ni las habilidades del personaje.

### Imprimir graphic y la máscara de bandera general.

```vb
# Imprimir graphic y la máscara de bandera general.
#
# Lee el registro de referencia terrestre ampliado de tiledata.
#
# Array de los campos 7 para graphic válido. Todos los campos Integer, excepto name (String):
#
# - Registros `[0] graphic` - graphic/type.
# - `[1] flags`: bits de bandera 32 de orden inferior.
# - `[2] name` - nombre de tiledata (String).
# - `[3] texId` - ID texturas del suelo.
# - `[4] wet` - 1 si está instalado wet, en caso contrario 0.
# - `[5] impassable` - 1 si es impassable, en caso contrario 0.
# - `[6] noDiagonal` — 1 si es noDiagonal, en caso contrario 0.
#
# Para un graphic no válido, no hay propiedades de referencia: se devuelve la matriz corta
# `[переданный graphic, 0, ""]`. Verifique la extensión completa antes de leer las propiedades.
# Esto no es Pascal record ni una lista de objetos.

SUB Main()
    # data[0] repite el graphic transmitido, data[1] es una máscara de bandera general.
    # La máscara puede contener varios bits al mismo tiempo; su valor numérico no es serial.

    # data[0] repite el graphic transmitido, data[1] es una máscara de bandera general.
    VAR data = UO.GetLandTileData(0x0003)
    IF GetArrayLength(data) = 7 THEN
        UO.Print('Graphic: ' + CStr(data[0]))
        UO.Print('Flags: ' + CStr(data[1]))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- data[0] repite el graphic transmitido, data[1] es una máscara de bandera general.
- La máscara puede contener varios bits al mismo tiempo; su valor numérico no es serial.

---

[ru](API-UO-GetLandTileData) · [en](API-UO-GetLandTileData-en) · [uk](API-UO-GetLandTileData-uk) · [de](API-UO-GetLandTileData-de) · [fr](API-UO-GetLandTileData-fr) · [it](API-UO-GetLandTileData-it) · [es](API-UO-GetLandTileData-es) · [zh-tw](API-UO-GetLandTileData-zh-tw) · [ja](API-UO-GetLandTileData-ja) · [ko](API-UO-GetLandTileData-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
