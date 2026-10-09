# UO.RemoveFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina una figura del mapa local por su ID.

## Sintaxis exacta

```text
UO.RemoveFigure(FigureID:Any) -> Any
```

## Parámetros

- `FigureID` — Integer ID, devuelto por AddFigure. Este no es un artículo serial, ni es un artículo ID gump.

## Devuelve

Integer — el resultado de bridge.RemoveMapFigure: 1/0 basado en la presencia de una figura distante. El registro Runtime se elimina independientemente del resultado de bridge.

## Comportamiento

- Primero llama a bridge.RemoveMapFigure, luego a state.MapFigures.Remove(id), luego devuelve el resultado de bridge. Desconocido ID no crea una forma y no activa una acción del servidor.
- La figura local del mapa no es un objeto del mundo. Otras formas y geometría del servidor no cambian.
- WorldMapGump guarda dibujos en un diccionario estático del proceso. Los scripts/chat/macros del mismo mundo/perfil comparten GetPersistentState y el contador ID; procesos Manager separados no comparten dibujos. World.Clear/YokoScripts.Clear y cargar el perfil no limpian ni restauran el diccionario (solo se restauran UserStatics). Los dibujos pueden sobrevivir a un cambio de mundo/perfil en el mismo proceso según worldNum; un estado nuevo puede reutilizar un ID existente. ClearFigures limpia explícitamente dibujos y registros del estado actual. El éxito indica datos guardados/eliminados, no que se hayan dibujado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Elimina una figura del mapa local por su ID.

Primero llama a bridge.RemoveMapFigure, luego a state.MapFigures.Remove(id), luego devuelve el resultado de bridge. Desconocido ID no crea una forma y no activa una acción del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. RemoveMapFigure

Primero llama a bridge.RemoveMapFigure, luego a state.MapFigures.Remove(id), luego devuelve el resultado de bridge. Desconocido ID no crea una forma y no activa una acción del servidor.

Integer — el resultado de bridge.RemoveMapFigure: 1/0 basado en la presencia de una figura distante. El registro Runtime se elimina independientemente del resultado de bridge.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `RemoveMapFigure`.

#### 3. GetPersistentState

WorldMapGump guarda dibujos en un diccionario estático del proceso. Los scripts/chat/macros del mismo mundo/perfil comparten GetPersistentState y el contador ID; procesos Manager separados no comparten dibujos. World.Clear/YokoScripts.Clear y cargar el perfil no limpian ni restauran el diccionario (solo se restauran UserStatics). Los dibujos pueden sobrevivir a un cambio de mundo/perfil en el mismo proceso según worldNum; un estado nuevo puede reutilizar un ID existente. ClearFigures limpia explícitamente dibujos y registros del estado actual. El éxito indica datos guardados/eliminados, no que se hayan dibujado.

WorldMapGump guarda dibujos en un diccionario estático del proceso. Los scripts/chat/macros del mismo mundo/perfil comparten GetPersistentState y el contador ID; procesos Manager separados no comparten dibujos. World.Clear/YokoScripts.Clear y cargar el perfil no limpian ni restauran el diccionario (solo se restauran UserStatics). Los dibujos pueden sobrevivir a un cambio de mundo/perfil en el mismo proceso según worldNum; un estado nuevo puede reutilizar un ID existente. ClearFigures limpia explícitamente dibujos y registros del estado actual. El éxito indica datos guardados/eliminados, no que se hayan dibujado.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `GetPersistentState`.

La figura local del mapa no es un objeto del mundo. Otras formas y geometría del servidor no cambian.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Elimina una figura del mapa local por su ID.
#
# Integer — el resultado de bridge.RemoveMapFigure: 1/0 basado en la presencia de una figura distante. Registro Runtime
# se elimina independientemente del resultado de bridge.

Sub Main()
    # Elimina una figura del mapa local por su ID.

    # Elimina una figura del mapa local por su ID.
    UO.Print(UO.RemoveFigure(1))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Elimina una figura del mapa local por su ID.

### Opción explícita

```vb
# Opción explícita
#
# Elimina una figura del mapa local por su ID.
#
# Integer — el resultado de bridge.RemoveMapFigure: 1/0 basado en la presencia de una figura distante. Registro Runtime
# se elimina independientemente del resultado de bridge.

Sub Main()
    # Primero llama a bridge.RemoveMapFigure, luego a state.MapFigures.Remove(id), luego devuelve
    # Resultado bridge. Desconocido ID no crea una forma y no activa una acción del servidor.

    # Primero llama a bridge.RemoveMapFigure, luego a state.MapFigures.Remove(id), luego devuelve el resultado de bridge. Desconocido ID no crea una forma y no activa una acción del servidor.
    Dim figure(10)
    figure[0] = 0
    figure[1] = 0
    figure[2] = UO.GetX()
    figure[3] = UO.GetY()
    figure[4] = UO.GetX() + 1
    figure[5] = UO.GetY() + 1
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    figure[9] = UO.WorldNum()
    figure[10] = "Example"
    Dim id = UO.AddFigure(figure)
    If id > 0 Then
        UO.Print(UO.RemoveFigure(id))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Primero llama a bridge.RemoveMapFigure, luego a state.MapFigures.Remove(id), luego devuelve el resultado de bridge. Desconocido ID no crea una forma y no activa una acción del servidor.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Elimina una figura del mapa local por su ID.
#
# Integer — el resultado de bridge.RemoveMapFigure: 1/0 basado en la presencia de una figura distante. Registro Runtime
# se elimina independientemente del resultado de bridge.

Sub Main()
    # La figura local del mapa no es un objeto del mundo. Otras formas y geometría del servidor no son
    # están cambiando.

    # La figura local del mapa no es un objeto del mundo. Otras formas y geometría del servidor no cambian.
    Dim id = 1
    Dim first = UO.RemoveFigure(id)
    Dim second = UO.RemoveFigure(id)
    UO.Print(STR(first) & " " & STR(second))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- La figura local del mapa no es un objeto del mundo. Otras formas y geometría del servidor no cambian.

---

[ru](API-UO-RemoveFigure) · [en](API-UO-RemoveFigure-en) · [uk](API-UO-RemoveFigure-uk) · [de](API-UO-RemoveFigure-de) · [fr](API-UO-RemoveFigure-fr) · [it](API-UO-RemoveFigure-it) · [es](API-UO-RemoveFigure-es) · [zh-tw](API-UO-RemoveFigure-zh-tw) · [ja](API-UO-RemoveFigure-ja) · [ko](API-UO-RemoveFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
