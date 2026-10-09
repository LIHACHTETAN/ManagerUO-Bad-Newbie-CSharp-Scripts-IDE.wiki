# UO.ClearFigures

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina todas las formas de mapas personalizados y sus entradas runtime.

## Sintaxis exacta

```text
UO.ClearFigures() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Borra WorldMapGump.ClearYokoMapFigures y state.MapFigures. El mapa base y UserStatics no se modifican.
- ClearYokoMapFigures borra la colección estática WorldMapGump en el proceso, luego el comando borra MapFigures de su runtime state. Este alcance de limpieza está determinado por la colección general de clientes, no solo por el nombre del script de llamada.
- Se conservan los marcadores habituales del usuario en el mapa (userMarkers.usr).

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Elimina todas las formas de mapas personalizados y sus entradas runtime. En esta etapa se llama `ClearMapFigures`. El estado de `MapFigures` es leído o cambiado. Limpia WorldMapGump.ClearYokoMapFigures y state.MapFigures. El mapa base y UserStatics no se modifican. Se conservan los marcadores habituales del usuario en el mapa (userMarkers.usr).

```csharp
case "clearfigures":
                    bridge.ClearMapFigures();
                    state.MapFigures.Clear();
                    return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ClearMapFigures

El método `ClearMapFigures` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void ClearMapFigures() => Invoke(WorldMapGump.ClearYokoMapFigures);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ClearMapFigures`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Estado claro

```vb
# Estado claro
#
# Elimina todas las formas de mapas personalizados y sus entradas runtime.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Elimina todas las formas de mapas personalizados y sus entradas runtime.

    # Elimina todas las formas de mapas personalizados y sus entradas runtime.
    UO.ClearFigures()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Elimina todas las formas de mapas personalizados y sus entradas runtime.

### Borrar después de la configuración

```vb
# Borrar después de la configuración
#
# Elimina todas las formas de mapas personalizados y sus entradas runtime.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Cree una forma local para el mapa actual y luego elimine todas las formas personalizadas.

    # Cree una forma local para el mapa actual y luego elimine todas las formas personalizadas.
    DIM figure(9)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = figure[2] + 1
    figure[5] = figure[3] + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    VAR figureId = UO.AddFigure(figure)
    UO.ClearFigures()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Cree una forma local para el mapa actual y luego elimine todas las formas personalizadas.

### Relimpieza

```vb
# Relimpieza
#
# Elimina todas las formas de mapas personalizados y sus entradas runtime.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

    # Borrar un conjunto vacío es aceptable y no crea una nueva configuración.
    UO.ClearFigures()
    UO.ClearFigures()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

---

[ru](API-UO-ClearFigures) · [en](API-UO-ClearFigures-en) · [uk](API-UO-ClearFigures-uk) · [de](API-UO-ClearFigures-de) · [fr](API-UO-ClearFigures-fr) · [it](API-UO-ClearFigures-it) · [es](API-UO-ClearFigures-es) · [zh-tw](API-UO-ClearFigures-zh-tw) · [ja](API-UO-ClearFigures-ja) · [ko](API-UO-ClearFigures-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
