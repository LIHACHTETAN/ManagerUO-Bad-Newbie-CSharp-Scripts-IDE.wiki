# UO.GetLandscapeTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la tierra de una celda de la tarjeta actual.

## Sintaxis exacta

```text
UO.GetLandscapeTile(x:Any, y:Any, map:Any) -> Any
```

## Parámetros

- `x` — Celdas X del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `y` — Celdas Y del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `map` — Número de tarjeta. Si este argumento no está presente en el formulario seleccionado, se utiliza el mapa actual. El cliente real sólo lee mosaicos del mapa actualmente cargado.

## Devuelve

Array de tres tierras Integer: `[0] graphic` - type; `[1] z` - altitud mundial de la tierra; `[2] flags`: bits 32 de orden inferior de banderas tiledata. Si la tarjeta/ficha no está disponible o no hay terreno, se devuelve una matriz vacía `[]`. Este es un registro plano, no una lista de tres mosaicos.

## Comportamiento

- Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin dicho mensaje.
- Los índices de matriz comienzan con 0. Verifique GetArrayLength antes de leer el campo. Z significa altura en el mundo; layer es propiedad del equipo de tiledata y index es el número de serie de la entrada de la celda.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetLandscapeTile

Lee la tierra de una celda de la tarjeta actual. En esta etapa se llama `GetLandscapeTile`. Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin dicho mensaje. Los índices de matriz comienzan con 0. Por favor marque GetArrayLength antes de leer el campo. Z significa altura en el mundo; layer es propiedad del equipo de tiledata y index es el número de serie de la entrada de la celda.

```csharp
public InjectionValue GetLandscapeTile(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetLandscapeTile(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetLandscapeTile`.

#### 2. GetLandscapeTile

El método `GetLandscapeTile` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int[] GetLandscapeTile(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetLandscapeTile: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land land)
                    return new[] { (int)land.Graphic, (int)land.Z, unchecked((int)(ulong)land.TileData.Flags) };
            }
            return Array.Empty<int>();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetLandscapeTile`.

Resultado del equipo externo: Array de tres Integer: `[0] graphic` - type aterriza; `[1] z` - altitud mundial de la tierra; `[2] flags`: bits 32 de orden inferior de banderas tiledata. Si la tarjeta/ficha no está disponible o no hay terreno, se devuelve una matriz vacía `[]`. Este es un registro plano, no una lista de tres mosaicos.


## Ejemplos

### Muestra el terreno debajo del personaje.

```vb
# Muestra el terreno debajo del personaje.
#
# Lee la tierra de una celda de la tarjeta actual.
#
# Array de tres tierras Integer: `[0] graphic` - type; `[1] z` - altitud mundial de la tierra;
# `[2] flags`: bits 32 de orden inferior de banderas tiledata. Si la tarjeta/ficha no está
# disponible o no hay terreno, se devuelve una matriz vacía `[]`. Este es un registro plano, no
# una lista de tres mosaicos.

SUB Main()
    # x/y se toman de la posición del personaje; map=WorldNum() selecciona la tarjeta actual.
    # La presencia de tres campos se verifica antes de la indexación; land[0] - graphic, land[1] -
    # Z.

    # x/y se toman de la posición del personaje; map=WorldNum() selecciona la tarjeta actual.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        UO.Print('Graphic: ' + CStr(land[0]))
        UO.Print('Ground Z: ' + CStr(land[1]))
    ELSE
        UO.Print('Land is unavailable')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- x/y se toman de la posición del personaje; map=WorldNum() selecciona la tarjeta actual.
- La presencia de tres campos se verifica antes de la indexación; land[0] - graphic, land[1] - Z.

### Comparar la altura de una celda adyacente

```vb
# Comparar la altura de una celda adyacente
#
# Lee la tierra de una celda de la tarjeta actual.
#
# Array de tres tierras Integer: `[0] graphic` - type; `[1] z` - altitud mundial de la tierra;
# `[2] flags`: bits 32 de orden inferior de banderas tiledata. Si la tarjeta/ficha no está
# disponible o no hay terreno, se devuelve una matriz vacía `[]`. Este es un registro plano, no
# una lista de tres mosaicos.

SUB Main()
    # x+1 es una celda vecina, se conservan y y map.
    # deltaZ compara la tierra y el carácter. Esta no es una prueba de pasabilidad: los puentes y la
    # estática se cuentan por separado.

    # x+1 es una celda vecina, se conservan y y map.
    VAR land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR deltaZ = land[1] - UO.GetZ()
        UO.Print('Ground height difference: ' + CStr(deltaZ))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- x+1 es una celda vecina, se conservan y y map.
- deltaZ compara la tierra y el carácter. Esta no es una prueba de pasabilidad: los puentes y la estática se cuentan por separado.

### Lea el nombre de la tierra encontrada.

```vb
# Lea el nombre de la tierra encontrada.
#
# Lee la tierra de una celda de la tarjeta actual.
#
# Array de tres tierras Integer: `[0] graphic` - type; `[1] z` - altitud mundial de la tierra;
# `[2] flags`: bits 32 de orden inferior de banderas tiledata. Si la tarjeta/ficha no está
# disponible o no hay terreno, se devuelve una matriz vacía `[]`. Este es un registro plano, no
# una lista de tres mosaicos.

SUB Main()
    # group=0 selecciona terreno; land[0] - graphic.
    # GetTileName devuelve texto, mientras que GetLandscapeTile devuelve una matriz.

    # group=0 selecciona terreno; land[0] - graphic.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR name = UO.GetTileName(0, land[0])
        UO.Print(name)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- group=0 selecciona terreno; land[0] - graphic.
- GetTileName devuelve texto, mientras que GetLandscapeTile devuelve una matriz.

---

[ru](API-UO-GetLandscapeTile) · [en](API-UO-GetLandscapeTile-en) · [uk](API-UO-GetLandscapeTile-uk) · [de](API-UO-GetLandscapeTile-de) · [fr](API-UO-GetLandscapeTile-fr) · [it](API-UO-GetLandscapeTile-it) · [es](API-UO-GetLandscapeTile-es) · [zh-tw](API-UO-GetLandscapeTile-zh-tw) · [ja](API-UO-GetLandscapeTile-ja) · [ko](API-UO-GetLandscapeTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
