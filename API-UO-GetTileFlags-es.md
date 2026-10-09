# UO.GetTileFlags

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la máscara de bits de la propiedad graphic de la entrada tiledata.

## Sintaxis exacta

```text
UO.GetTileFlags(group:Any, tileId:Any) -> Any
```

## Parámetros

- `group` — 0 - tabla de tierras (land); 1 - tabla de graphic estática. La implementación considera que cualquier group distinto de cero es una segunda tabla; utilice 0 o 1.
- `tileId` — Registros Graphic/type en tiledata, normalmente el número entero 0…65535. Este no es el serial de un objeto ni un índice de estática dentro de una celda.

## Devuelve

Integer: bits 32 de orden inferior de banderas tiledata. El conjunto de bits más significativo da como resultado un número de signo negativo. 0 significa la ausencia de estas banderas o tileId no válido; Esto no es un signo independiente de un error y no es Boolean. Se pueden configurar varias propiedades al mismo tiempo.

## Comportamiento

- Este comando lee la entrada de referencia graphic; Las coordenadas mundiales no son necesarias. group=0 y group=1 seleccionan tablas diferentes incluso si tileId es el mismo.
- La propiedad se lee de los datos graphic y no del estado actual de un elemento en particular.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. GetTileFlags

Lee la máscara de bits de la propiedad graphic de la entrada tiledata. En esta etapa se llama `GetTileFlags`. Este comando lee la entrada de referencia graphic; Las coordenadas mundiales no son necesarias. group=0 y group=1 seleccionan tablas diferentes incluso si tileId es la misma. La propiedad se lee a partir de los datos de graphic y no del estado actual de un elemento en particular.

```csharp
public InjectionValue GetTileFlags(InjectionValue group, InjectionValue tileId)
            => new InjectionValue(unchecked((int)bridge.GetTileFlags(NumberConversions.ToInt(group), NumberConversions.ToInt(tileId))));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `GetTileFlags`.

#### 2. GetTileFlags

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

Resultado del comando externo: Integer - bits 32 de orden inferior de las banderas tiledata. El conjunto de bits más significativo da como resultado un número de signo negativo. 0 significa la ausencia de estas banderas o tileId no válido; Esto no es un signo independiente de un error y no es Boolean. Se pueden configurar varias propiedades al mismo tiempo.


## Ejemplos

### Lea la propiedad del famoso static graphic

```vb
# Lea la propiedad del famoso static graphic
#
# Lee la máscara de bits de la propiedad graphic de la entrada tiledata.
#
# Integer: bits 32 de orden inferior de banderas tiledata. El conjunto de bits más significativo
# da como resultado un número de signo negativo. 0 significa la ausencia de estas banderas o
# tileId no válido; Esto no es un signo independiente de un error y no es Boolean. Se pueden
# configurar varias propiedades al mismo tiempo.

SUB Main()
    # group=1 selecciona static tiledata; Árbol tileId=0x0CCA - graphic.
    # value contiene el resultado descrito en la sección Devoluciones; su significado no coincide
    # con serial.

    # group=1 selecciona static tiledata; Árbol tileId=0x0CCA - graphic.
    VAR value = UO.GetTileFlags(1, 0x0CCA)
    IF contains(value, 0x40) THEN
        UO.Print('Impassable flag is set')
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
# Lee la máscara de bits de la propiedad graphic de la entrada tiledata.
#
# Integer: bits 32 de orden inferior de banderas tiledata. El conjunto de bits más significativo
# da como resultado un número de signo negativo. 0 significa la ausencia de estas banderas o
# tileId no válido; Esto no es un signo independiente de un error y no es Boolean. Se pueden
# configurar varias propiedades al mismo tiempo.

SUB Main()
    # FindType devuelve serial. GetType lo convierte en graphic numérico.
    # group=1 se utiliza para artículos; en tileId se transmite graphic, no item.

    # FindType devuelve serial. GetType lo convierte en graphic numérico.
    VAR item = UO.FindType(0x0EED, -1, 'backpack')
    IF item <> '' THEN
        VAR graphic = UO.GetType(item)
        VAR value = UO.GetTileFlags(1, graphic)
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
# Lee la máscara de bits de la propiedad graphic de la entrada tiledata.
#
# Integer: bits 32 de orden inferior de banderas tiledata. El conjunto de bits más significativo
# da como resultado un número de signo negativo. 0 significa la ausencia de estas banderas o
# tileId no válido; Esto no es un signo independiente de un error y no es Boolean. Se pueden
# configurar varias propiedades al mismo tiempo.

SUB Main()
    # Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa
    # actual.
    # land[0] contiene tierras graphic. group=0 elige land tiledata. Para GetTileLayer/GetTileHeight
    # el suelo da 0.

    # Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa actual.
    VAR land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum())
    IF GetArrayLength(land) >= 3 THEN
        VAR graphic = land[0]
        VAR value = UO.GetTileFlags(0, graphic)
        UO.Print(CStr(value))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa actual.
- land[0] contiene tierras graphic. group=0 elige land tiledata. Para GetTileLayer/GetTileHeight el suelo da 0.

---

[ru](API-UO-GetTileFlags) · [en](API-UO-GetTileFlags-en) · [uk](API-UO-GetTileFlags-uk) · [de](API-UO-GetTileFlags-de) · [fr](API-UO-GetTileFlags-fr) · [it](API-UO-GetTileFlags-it) · [es](API-UO-GetTileFlags-es) · [zh-tw](API-UO-GetTileFlags-zh-tw) · [ja](API-UO-GetTileFlags-ja) · [ko](API-UO-GetTileFlags-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
