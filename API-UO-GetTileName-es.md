# UO.GetTileName

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el nombre graphic de la entrada tiledata.

## Sintaxis exacta

```text
UO.GetTileName(group:Any, tileId:Any) -> String
```

## Parámetros

- `group` — 0 - tabla de tierras (land); 1 - tabla de graphic estática. La implementación considera que cualquier group distinto de cero es una segunda tabla; utilice 0 o 1.
- `tileId` — Registros Graphic/type en tiledata, normalmente el número entero 0…65535. Este no es el serial de un objeto ni un índice de estática dentro de una celda.

## Devuelve

String: nombre de los archivos del juego tiledata. Una cadena vacía significa un nombre vacío o un tileId no válido. El nombre se toma de los recursos del juego y no se traduce automáticamente al idioma de la interfaz IDE. Este no es el nombre de un elemento específico del servidor.

## Comportamiento

- Este comando lee la entrada de referencia graphic; Las coordenadas mundiales no son necesarias. group=0 y group=1 seleccionan tablas diferentes incluso si tileId es el mismo.
- La propiedad se lee de los datos graphic y no del estado actual de un elemento en particular.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetTileName

Lee el nombre graphic de la entrada tiledata. En esta etapa se llama `GetTileDataName`. Este comando lee la entrada de referencia graphic; Las coordenadas mundiales no son necesarias. group=0 y group=1 seleccionan tablas diferentes incluso si tileId es la misma. La propiedad se lee a partir de los datos de graphic y no del estado actual de un elemento en particular.

```csharp
public string GetTileName(InjectionValue group, InjectionValue tileId)
            => bridge.GetTileDataName(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetTileName`.

#### 2. GetTileDataName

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

Resultado del comando externo: String - nombre de los archivos del juego tiledata. Una cadena vacía significa un nombre vacío o un tileId no válido. El nombre se toma de los recursos del juego y no se traduce automáticamente al idioma de la interfaz IDE. Este no es el nombre de un elemento específico del servidor.


## Ejemplos

### Lea la propiedad del famoso static graphic

```vb
# Lea la propiedad del famoso static graphic
#
# Lee el nombre graphic de la entrada tiledata.
#
# String: nombre de los archivos del juego tiledata. Una cadena vacía significa un nombre vacío
# o un tileId no válido. El nombre se toma de los recursos del juego y no se traduce
# automáticamente al idioma de la interfaz IDE. Este no es el nombre de un elemento específico
# del servidor.

SUB Main()
    # group=1 selecciona static tiledata; Árbol tileId=0x0CCA - graphic.
    # value contiene el resultado descrito en la sección Devoluciones; su significado no coincide
    # con serial.

    # group=1 selecciona static tiledata; Árbol tileId=0x0CCA - graphic.
    VAR value = UO.GetTileName(1, 0x0CCA)
    IF value <> '' THEN
        UO.Print(value)
    ELSE
        UO.Print('No tiledata name')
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
# Lee el nombre graphic de la entrada tiledata.
#
# String: nombre de los archivos del juego tiledata. Una cadena vacía significa un nombre vacío
# o un tileId no válido. El nombre se toma de los recursos del juego y no se traduce
# automáticamente al idioma de la interfaz IDE. Este no es el nombre de un elemento específico
# del servidor.

SUB Main()
    # FindType devuelve serial. GetType lo convierte en graphic numérico.
    # group=1 se utiliza para artículos; en tileId se transmite graphic, no item.

    # FindType devuelve serial. GetType lo convierte en graphic numérico.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileName(1, graphic)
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
# Lee el nombre graphic de la entrada tiledata.
#
# String: nombre de los archivos del juego tiledata. Una cadena vacía significa un nombre vacío
# o un tileId no válido. El nombre se toma de los recursos del juego y no se traduce
# automáticamente al idioma de la interfaz IDE. Este no es el nombre de un elemento específico
# del servidor.

SUB Main()
    # Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa
    # actual.
    # land[0] contiene tierras graphic. group=0 elige land tiledata. Para GetTileLayer/GetTileHeight
    # el suelo da 0.

    # Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa actual.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileName(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa actual.
- land[0] contiene tierras graphic. group=0 elige land tiledata. Para GetTileLayer/GetTileHeight el suelo da 0.

---

[ru](API-UO-GetTileName) · [en](API-UO-GetTileName-en) · [uk](API-UO-GetTileName-uk) · [de](API-UO-GetTileName-de) · [fr](API-UO-GetTileName-fr) · [it](API-UO-GetTileName-it) · [es](API-UO-GetTileName-es) · [zh-tw](API-UO-GetTileName-zh-tw) · [ja](API-UO-GetTileName-ja) · [ko](API-UO-GetTileName-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
