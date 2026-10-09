# UO.GetTileLayer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el número de capa de equipo de la entrada tiledata.

## Sintaxis exacta

```text
UO.GetTileLayer(group:Any, tileId:Any) -> Integer
```

## Parámetros

- `group` — 0 - tabla de tierras (land); 1 - tabla de graphic estática. La implementación considera que cualquier group distinto de cero es una segunda tabla; utilice 0 o 1.
- `tileId` — Registros Graphic/type en tiledata, normalmente el número entero 0…65535. Este no es el serial de un objeto ni un índice de estática dentro de una celda.

## Devuelve

Integer — número de la capa de equipo graphic: por ejemplo 1=Rhand, 2=Lhand, 21=Backpack. Para terreno, entrada faltante o capa nula, se devuelve 0. Este no es el orden de la estática en una celda, ni en un piso, ni en Z.

## Comportamiento

- Este comando lee la entrada de referencia graphic; Las coordenadas mundiales no son necesarias. group=0 y group=1 seleccionan tablas diferentes incluso si tileId es el mismo.
- La propiedad se lee de los datos graphic y no del estado actual de un elemento en particular.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetTileLayer

Lee el número de capa de equipo de la entrada tiledata. En esta etapa se llama `GetTileDataProperties`. Este comando lee la entrada de referencia graphic; Las coordenadas mundiales no son necesarias. group=0 y group=1 seleccionan tablas diferentes incluso si tileId es el mismo. La propiedad se lee a partir de los datos de graphic y no del estado actual de un elemento en particular.

```csharp
public int GetTileLayer(InjectionValue group, InjectionValue tileId)
        {
            int tileGroup = NumberConversions.ToInt(group);
            int[] properties = bridge.GetTileDataProperties(tileGroup, NumberConversions.ToInt(tileId)) ?? Array.Empty<int>();
            return tileGroup == 0 || properties.Length < 2 ? 0 : properties[1];
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetTileLayer`.

#### 2. GetTileDataProperties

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

Resultado del comando externo: Integer - número de la capa de equipo graphic: por ejemplo 1=Rhand, 2=Lhand, 21=Backpack. Para terreno, entrada faltante o capa nula, se devuelve 0. Este no es el orden de la estática en una celda, ni en un piso, ni en Z.


## Ejemplos

### Lea la propiedad del famoso static graphic

```vb
# Lea la propiedad del famoso static graphic
#
# Lee el número de capa de equipo de la entrada tiledata.
#
# Integer — número de la capa de equipo graphic: por ejemplo 1=Rhand, 2=Lhand, 21=Backpack. Para
# terreno, entrada faltante o capa nula, se devuelve 0. Este no es el orden de la estática en
# una celda, ni en un piso, ni en Z.

SUB Main()
    # group=1 selecciona static tiledata; Árbol tileId=0x0CCA - graphic.
    # value contiene el resultado descrito en la sección Devoluciones; su significado no coincide
    # con serial.

    # group=1 selecciona static tiledata; Árbol tileId=0x0CCA - graphic.
    VAR value = UO.GetTileLayer(1, 0x0CCA)
    IF value = 1 THEN
        UO.Print('Right-hand graphic')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- group=1 selecciona static tiledata; Árbol tileId=0x0CCA - graphic.
- value contiene el resultado descrito en la sección Devoluciones; su significado no coincide con serial.

### Lea la propiedad graphic del elemento encontrado.

```vb
# Lea la propiedad graphic del elemento encontrado.
#
# Lee el número de capa de equipo de la entrada tiledata.
#
# Integer — número de la capa de equipo graphic: por ejemplo 1=Rhand, 2=Lhand, 21=Backpack. Para
# terreno, entrada faltante o capa nula, se devuelve 0. Este no es el orden de la estática en
# una celda, ni en un piso, ni en Z.

SUB Main()
    # FindType devuelve serial. GetType lo convierte en graphic numérico.
    # group=1 se utiliza para artículos; en tileId se transmite graphic, no item.

    # FindType devuelve serial. GetType lo convierte en graphic numérico.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileLayer(1, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- FindType devuelve serial. GetType lo convierte en graphic numérico.
- group=1 se utiliza para artículos; en tileId se transmite graphic, no item.

### Lea la propiedad del terreno bajo el carácter.

```vb
# Lea la propiedad del terreno bajo el carácter.
#
# Lee el número de capa de equipo de la entrada tiledata.
#
# Integer — número de la capa de equipo graphic: por ejemplo 1=Rhand, 2=Lhand, 21=Backpack. Para
# terreno, entrada faltante o capa nula, se devuelve 0. Este no es el orden de la estática en
# una celda, ni en un piso, ni en Z.

SUB Main()
    # Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa
    # actual.
    # land[0] contiene tierras graphic. group=0 elige land tiledata. Para GetTileLayer/GetTileHeight
    # el suelo da 0.

    # Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa actual.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileLayer(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa actual.
- land[0] contiene tierras graphic. group=0 elige land tiledata. Para GetTileLayer/GetTileHeight el suelo da 0.

---

[ru](API-UO-GetTileLayer) · [en](API-UO-GetTileLayer-en) · [uk](API-UO-GetTileLayer-uk) · [de](API-UO-GetTileLayer-de) · [fr](API-UO-GetTileLayer-fr) · [it](API-UO-GetTileLayer-it) · [es](API-UO-GetTileLayer-es) · [zh-tw](API-UO-GetTileLayer-zh-tw) · [ja](API-UO-GetTileLayer-ja) · [ko](API-UO-GetTileLayer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
