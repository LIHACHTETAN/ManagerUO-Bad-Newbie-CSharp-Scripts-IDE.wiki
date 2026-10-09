# UO.GetStaticTiles

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee entradas sobre el suelo en una celda del mapa actual.

## Sintaxis exacta

```text
UO.GetStaticTiles(x:Any, y:Any, map:Any) -> Any
```

## Parámetros

- `x` — Celdas X del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `y` — Celdas Y del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `map` — Número de tarjeta. Si este argumento no está presente en el formulario seleccionado, se utiliza el mapa actual. El cliente real sólo lee mosaicos del mapa actualmente cargado.

## Devuelve

Array es una secuencia plana de Integer-triples `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. El número de entradas es igual a la longitud de la matriz / 3. Para la entrada i, graphic está en `[i*3]`, Z está en `[i*3+1]`, hue está en `[i*3+2]`. Una matriz vacía significa que no hay entradas o que hay una tarjeta/celda inaccesible. Aquí no se devuelven Serial ni el número de capa.

## Comportamiento

- Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin dicho mensaje.
- Los índices de matriz comienzan con 0. Verifique GetArrayLength antes de leer el campo. Z significa altura en el mundo; layer es propiedad del equipo de tiledata y index es el número de serie de la entrada de la celda.
- El bridge actual enumera Static, Multi y el mundo Item en la cadena de celdas. El nombre del comando no limita el resultado únicamente a los registros statics.mul. El orden en cadena no garantiza la clasificación por Z.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetStaticTiles

Lee entradas sobre el suelo en una celda del mapa actual. En esta etapa se llama `GetStaticTiles`. Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin dicho mensaje. Los índices de matriz comienzan con 0. Por favor marque GetArrayLength antes de leer el campo. Z significa altura en el mundo; layer es propiedad del equipo de tiledata y index es el número de serie de la entrada de la celda. El bridge actual incluye Static, Multi y el mundo Item en la cadena de celdas. El nombre del comando no limita el resultado únicamente a los registros statics.mul. El orden en cadena no garantiza la clasificación por Z.

```csharp
public InjectionValue GetStaticTiles(InjectionValue x, InjectionValue y, InjectionValue map)
            => ToArray(bridge.GetStaticTiles(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetStaticTiles`.

#### 2. GetStaticTiles

El método `GetStaticTiles` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int[] GetStaticTiles(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetStaticTiles: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Static or Multi or Item)
                {
                    result.Add(tile.Graphic);
                    result.Add(tile.Z);
                    result.Add(tile.Hue);
                }
            }
            return result.ToArray();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetStaticTiles`.

El resultado del comando externo: Array es una secuencia plana de Integer-triples `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. El número de entradas es igual a la longitud de la matriz / 3. Para la entrada i, graphic está en `[i*3]`, Z está en `[i*3+1]`, hue está en `[i*3+2]`. Una matriz vacía significa que no hay entradas o que hay una tarjeta/celda inaccesible. Aquí no se devuelven Serial ni el número de capa.


## Ejemplos

### Contar entradas de celda

```vb
# Contar entradas de celda
#
# Lee entradas sobre el suelo en una celda del mapa actual.
#
# Array es una secuencia plana de Integer-triples `[graphic0, z0, hue0, graphic1, z1, hue1, …]`.
# El número de entradas es igual a la longitud de la matriz / 3. Para la entrada i, graphic está
# en `[i*3]`, Z está en `[i*3+1]`, hue está en `[i*3+2]`. Una matriz vacía significa que no hay
# entradas o que hay una tarjeta/celda inaccesible. Aquí no se devuelven Serial ni el número de
# capa.

SUB Main()
    # x/y/map seleccione la celda actual.
    # La longitud de la matriz es el número de campos. Al dividir por 3 se obtiene el número de
    # registros.

    # x/y/map seleccione la celda actual.
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR count = GetArrayLength(tiles) / 3
    UO.Print('Tile records: ' + CStr(count))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- x/y/map seleccione la celda actual.
- La longitud de la matriz es el número de campos. Al dividir por 3 se obtiene el número de registros.

### Iterar sobre graphic y la altura de todos los registros.

```vb
# Iterar sobre graphic y la altura de todos los registros.
#
# Lee entradas sobre el suelo en una celda del mapa actual.
#
# Array es una secuencia plana de Integer-triples `[graphic0, z0, hue0, graphic1, z1, hue1, …]`.
# El número de entradas es igual a la longitud de la matriz / 3. Para la entrada i, graphic está
# en `[i*3]`, Z está en `[i*3+1]`, hue está en `[i*3+2]`. Una matriz vacía significa que no hay
# entradas o que hay una tarjeta/celda inaccesible. Aquí no se devuelven Serial ni el número de
# capa.

SUB Main()
    # offset es el índice del primer campo del siguiente triplete, aumentando en 3.
    # La verificación offset+2 protege la lectura de todo el registro.

    # offset es el índice del primer campo del siguiente triplete, aumentando en 3.
    VAR tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum())
    VAR offset = 0
    WHILE offset + 2 < GetArrayLength(tiles)
        UO.Print('Type: ' + CStr(tiles[offset]) + ', Z: ' + CStr(tiles[offset + 1]))
        offset = offset + 3
    WEND
END SUB
```

**Explicación de los parámetros y la ejecución:**

- offset es el índice del primer campo del siguiente triplete, aumentando en 3.
- La verificación offset+2 protege la lectura de todo el registro.

### Lea la primera entrada hue

```vb
# Lea la primera entrada hue
#
# Lee entradas sobre el suelo en una celda del mapa actual.
#
# Array es una secuencia plana de Integer-triples `[graphic0, z0, hue0, graphic1, z1, hue1, …]`.
# El número de entradas es igual a la longitud de la matriz / 3. Para la entrada i, graphic está
# en `[i*3]`, Z está en `[i*3+1]`, hue está en `[i*3+2]`. Una matriz vacía significa que no hay
# entradas o que hay una tarjeta/celda inaccesible. Aquí no se devuelven Serial ni el número de
# capa.

SUB Main()
    # x+1 selecciona una celda adyacente.
    # tiles[2] — color del primer registro; Esta no es la tercera ficha.

    # x+1 selecciona una celda adyacente.
    VAR tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum())
    IF GetArrayLength(tiles) >= 3 THEN
        VAR hue = tiles[2]
        UO.Print('First tile hue: ' + CStr(hue))
    ELSE
        UO.Print('No tile records')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- x+1 selecciona una celda adyacente.
- tiles[2] — color del primer registro; Esta no es la tercera ficha.

---

[ru](API-UO-GetStaticTiles) · [en](API-UO-GetStaticTiles-en) · [uk](API-UO-GetStaticTiles-uk) · [de](API-UO-GetStaticTiles-de) · [fr](API-UO-GetStaticTiles-fr) · [it](API-UO-GetStaticTiles-it) · [es](API-UO-GetStaticTiles-es) · [zh-tw](API-UO-GetStaticTiles-zh-tw) · [ja](API-UO-GetStaticTiles-ja) · [ko](API-UO-GetStaticTiles-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
