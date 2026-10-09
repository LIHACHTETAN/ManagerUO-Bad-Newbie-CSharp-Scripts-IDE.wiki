# UO.InfoTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Muestra información sobre el objeto terrestre/estático del mapa actual.

## Sintaxis exacta

```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

## Parámetros

- `x` — Coordenada mundial X. En forma de argumento único, Y se toma del carácter.
- `y` — Coordenada mundial Y. Dos argumentos especifican X/Y; Este comando no tiene los parámetros Z o map.

## Devuelve

Unit: no hay valor de retorno. El resultado no se puede asignar como serial, graphic/type, cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

## Comportamiento

- Un comando interactivo sin argumentos abre el alcance de tierra/estático; La selección de elemento o personaje es rechazada. El mosaico seleccionado se muestra en la ventana y en el diario.
- Un script normal sin argumentos lee X/Y de un carácter sin alcance. Las formas de coordenadas buscan específicamente el suelo (Land) de la celda especificada: no seleccionan la capa estática en Z.
- En el modo comando, el terreno encontrado también se muestra en la ventana. En un script normal, la información se envía al registro. Para leer registros estáticos en una matriz, use GetStaticTileData/GetWorldCell.
- El mapa debe estar cargado. Si no hay terreno, no se devuelve ningún objeto; se muestra un mensaje.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Muestra información sobre el objeto terrestre/estático del mapa actual.

Formularios registrados:
```text
UO.InfoTile() -> Unit
UO.InfoTile(x:Any) -> Unit
UO.InfoTile(x:Any, y:Any) -> Unit
```

Un comando interactivo sin argumentos abre el alcance de tierra/estático; La selección de elemento o personaje es rechazada. El mosaico seleccionado se muestra en la ventana y en el diario.

Fragmento probado C#:
```csharp
case "infotile":
                    if (arguments.Length == 0 && bridge.RequestInteractiveTileInfoTarget() != 0)
                        break;
                    SystemMessage(bridge.GetTileInfoText(
                        arguments.Length > 0 ? Arg(0) : bridge.GetX(bridge.Self),
                        arguments.Length > 1 ? Arg(1) : bridge.GetY(bridge.Self),
                        bridge.WorldNumber));
                    break;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. RequestInteractiveTileInfoTarget

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Un script normal sin argumentos lee X/Y de un carácter sin alcance. Los formularios de coordenadas buscan específicamente el terreno (Land) de la celda especificada: no seleccionan la capa estática en Z.

Fragmento probado C#:
```csharp
public int RequestInteractiveTileInfoTarget()
        {
            if (!_interactiveCommands)
                return 0;

            return Invoke(() =>
            {
                _world.TargetManager.SetTargeting(selected =>
                {
                    bool valid = selected != null && selected is not Entity;
                    string result = valid
                        ? FormatTileInfo(selected, _world.MapIndex)
                        : "UO.InfoTile: select a land or static map tile, not an item or mobile.";
                    if (valid)
                        OpenInteractiveInfoGump("Basic Tile Information", result);
                    PrintInteractiveResult(result);
                }, 0, TargetType.Neutral);
                PrintInteractiveResult("UO.InfoTile: target a land or static map tile.");
                return 1;
            });
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `RequestInteractiveTileInfoTarget`.

#### 3. GetTileInfoText

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

En el modo comando, el terreno encontrado también se muestra en la ventana. En un script normal, la información se envía al registro. Para leer registros estáticos en una matriz, use GetStaticTileData/GetWorldCell.

Fragmento probado C#:
```csharp
public string GetTileInfoText(int x, int y, int map) => Invoke(() =>
        {
            if (_world.Map == null || map != _world.MapIndex)
                return $"UO.InfoTile: map {map} is not the currently loaded map {_world.MapIndex}.";

            for (GameObject tile = _world.Map.GetTile(x, y); tile != null; tile = tile.TNext)
            {
                if (tile is Land)
                {
                    string result = FormatTileInfo(tile, map);
                    OpenInteractiveInfoGump("Basic Tile Information", result);
                    return result;
                }
            }
            return $"UO.InfoTile: no land tile is available at X={x}, Y={y}, map={map}.";
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetTileInfoText`.

#### 4. GetX

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El mapa debe estar cargado. Si no hay terreno, no se devuelve ningún objeto; se muestra un mensaje.

Fragmento probado C#:
```csharp
public int GetX(int id) => WithEntity(id, e => e.X);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetX`.

#### 5. GetY

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El mapa debe estar cargado. Si no hay terreno, no se devuelve ningún objeto; se muestra un mensaje.

Fragmento probado C#:
```csharp
public int GetY(int id) => WithEntity(id, e => e.Y);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetY`.

Unit: no hay valor de retorno. El resultado no se puede asignar como serial, graphic/type, cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.


## Ejemplos

### El suelo bajo el personaje.

```vb
# El suelo bajo el personaje.
#
# Muestra información sobre el objeto terrestre/estático del mapa actual.
#
# Unit: no hay valor de retorno. El resultado no se puede asignar como serial, graphic/type,
# cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

SUB Main()
    # No hay argumentos; en el procedimiento X/Y se toman del carácter.
    # Esta es una salida de información, no Array ni el número de capa.

    UO.InfoTile()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos; en el procedimiento X/Y se toman del carácter.
- Esta es una salida de información, no Array ni el número de capa.

### Celda especificada

```vb
# Celda especificada
#
# Muestra información sobre el objeto terrestre/estático del mapa actual.
#
# Unit: no hay valor de retorno. El resultado no se puede asignar como serial, graphic/type,
# cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

SUB Main()
    # x=1445, y=1690 — celda de la tarjeta actual.
    # El comando describe el terreno de esta celda; para un objeto estático necesita una selección interactiva
    # API lectura estática.

    UO.InfoTile(1445, 1690)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- x=1445, y=1690 — celda de la tarjeta actual.
- El comando describe el terreno de esta celda; para un objeto estático necesita una selección interactiva o API leyendo estática.

### Celda vecina a lo largo de X

```vb
# Celda vecina a lo largo de X
#
# Muestra información sobre el objeto terrestre/estático del mapa actual.
#
# Unit: no hay valor de retorno. El resultado no se puede asignar como serial, graphic/type,
# cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

SUB Main()
    # Sólo se transmitió x; Y sigue siendo la coordenada del personaje.
    # La altura y map no se especifican como argumentos.

    VAR x = UO.GetX() + 1
    UO.InfoTile(x)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sólo se transmitió x; Y sigue siendo la coordenada del personaje.
- La altura y map no se especifican como argumentos.

---

[ru](API-UO-InfoTile) · [en](API-UO-InfoTile-en) · [uk](API-UO-InfoTile-uk) · [de](API-UO-InfoTile-de) · [fr](API-UO-InfoTile-fr) · [it](API-UO-InfoTile-it) · [es](API-UO-InfoTile-es) · [zh-tw](API-UO-InfoTile-zh-tw) · [ja](API-UO-InfoTile-ja) · [ko](API-UO-InfoTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
