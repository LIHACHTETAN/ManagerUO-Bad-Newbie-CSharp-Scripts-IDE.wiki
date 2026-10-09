# UO.GetTileXYM

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el graphic ID coincidente de la cadena de objetos de la celda de la tarjeta de juego actualmente cargada.

## Sintaxis exacta

```text
UO.GetTileXYM(x:Any, y:Any, map:Any, tileStart:Any, tileEnd:Any, uoPath:Any) -> Any
```

## Parámetros

- `x` — Coordenada X de la celda, Integer.
- `y` — Coordenada Y de la celda, Integer.
- `map` — Número de tarjeta; debe coincidir con World.MapIndex y World.Map debe existir.
- `tileStart` — Límite inferior habilitado Graphic.
- `tileEnd` — Límite superior incluido Graphic. El rango inverso no se reorganiza y no produce coincidencias.
- `uoPath` — La configuración de compatibilidad se convierte a String, pero el bridge actual no la usa y no carga la otra carpeta de archivos UO.

## Devuelve

Array Integer con cuatros planos [graphic,x,y,z,graphic,x,y,z,...]. El error del mapa muestra una matriz vacía y un mensaje; ninguna coincidencia también da como resultado una matriz vacía.

## Comportamiento

- Va junto con World.Map.GetTile(x,y).TNext y marca tileStart<=Graphic<=tileEnd. Los tipos de objetos no se filtran por separado: se trata de una cadena de celdas, no solo de statics.
- El comando lee la geometría cargada del cliente. Los datos de otro map/facet no se cargan. El parámetro uoPath no se utiliza para descargar archivos; el número de entradas es igual a la longitud de la matriz/4.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetTileXYM

Lee el graphic ID coincidente de la cadena de objetos de la celda de la tarjeta de juego actualmente cargada. En esta etapa se llama `GetTileXYM`. Va junto con World.Map.GetTile(x,y).TNext y marca tileStart<=Graphic<=tileEnd. Los tipos de objetos no se filtran por separado: se trata de una cadena de celdas, no solo de statics. El comando lee la geometría cargada del cliente. Los datos de otro map/facet no se cargan. El parámetro uoPath no se utiliza para descargar archivos; el número de entradas es igual a la longitud de la matriz/4.

```csharp
public InjectionValue GetTileXYM(InjectionValue x, InjectionValue y, InjectionValue map, InjectionValue tileStart, InjectionValue tileEnd, InjectionValue uoPath)
            => ToArray(bridge.GetTileXYM(NumberConversions.ToInt(x), NumberConversions.ToInt(y), NumberConversions.ToInt(map), NumberConversions.ToInt(tileStart), NumberConversions.ToInt(tileEnd), uoPath.ToString()));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetTileXYM`.

#### 2. GetTileXYM

El método `GetTileXYM` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int[] GetTileXYM(int x, int y, int map, int tileStart, int tileEnd, string uoPath) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
            {
                Error($"UO.GetTileXYM: map {map} is not the currently loaded map {_world.MapIndex}");
                return Array.Empty<int>();
            }
            var result = new List<int>();
            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile.Graphic < tileStart || tile.Graphic > tileEnd)
                    continue;
                result.Add(tile.Graphic);
                result.Add(tile.X);
                result.Add(tile.Y);
                result.Add(tile.Z);
            }
            return result.ToArray();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetTileXYM`.

Resultado del comando externo: Array Integer con cuatros planos [graphic,x,y,z,graphic,x,y,z,...]. El error del mapa muestra una matriz vacía y un mensaje; ninguna coincidencia también da como resultado una matriz vacía.


## Ejemplos

### Todos los gráficos de la celda actual.

```vb
# Todos los gráficos de la celda actual.
#
# Lee el graphic ID coincidente de la cadena de objetos de la celda de la tarjeta de juego
# actualmente cargada.
#
# Array Integer con cuatros planos [graphic,x,y,z,graphic,x,y,z,...]. El error del mapa muestra
# una matriz vacía y un mensaje; ninguna coincidencia también da como resultado una matriz
# vacía.

SUB Main()
    # Cada entrada ocupa cuatro Integer.

    # Cada entrada ocupa cuatro Integer.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    UO.Print(STR(GetArrayLength(tiles)/4))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Cada entrada ocupa cuatro Integer.

### Imprimir graphic y altura

```vb
# Imprimir graphic y altura
#
# Lee el graphic ID coincidente de la cadena de objetos de la celda de la tarjeta de juego
# actualmente cargada.
#
# Array Integer con cuatros planos [graphic,x,y,z,graphic,x,y,z,...]. El error del mapa muestra
# una matriz vacía y un mensaje; ninguna coincidencia también da como resultado una matriz
# vacía.

SUB Main()
    # Los índices i y i+3 corresponden a graphic y z de un registro.

    # Los índices i y i+3 corresponden a graphic y z de un registro.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,'')
    FOR i = 0 TO GetArrayLength(tiles)-1 STEP 4
        UO.Print(STR(tiles[i])+' '+STR(tiles[i+3]))
    NEXT
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los índices i y i+3 corresponden a graphic y z de un registro.

### Rango inverso

```vb
# Rango inverso
#
# Lee el graphic ID coincidente de la cadena de objetos de la celda de la tarjeta de juego
# actualmente cargada.
#
# Array Integer con cuatros planos [graphic,x,y,z,graphic,x,y,z,...]. El error del mapa muestra
# una matriz vacía y un mensaje; ninguna coincidencia también da como resultado una matriz
# vacía.

SUB Main()
    # El rango 100..99 no contiene ningún graphic y produce una matriz vacía.

    # El rango 100..99 no contiene ningún graphic y produce una matriz vacía.
    VAR tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),100,99,'')
    UO.Print(STR(GetArrayLength(tiles)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El rango 100..99 no contiene ningún graphic y produce una matriz vacía.

---

[ru](API-UO-GetTileXYM) · [en](API-UO-GetTileXYM-en) · [uk](API-UO-GetTileXYM-uk) · [de](API-UO-GetTileXYM-de) · [fr](API-UO-GetTileXYM-fr) · [it](API-UO-GetTileXYM-it) · [es](API-UO-GetTileXYM-es) · [zh-tw](API-UO-GetTileXYM-zh-tw) · [ja](API-UO-GetTileXYM-ja) · [ko](API-UO-GetTileXYM-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
