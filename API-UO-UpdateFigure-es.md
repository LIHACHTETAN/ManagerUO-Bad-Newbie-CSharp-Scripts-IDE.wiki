# UO.UpdateFigure

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Reemplaza la descripción de una figura de mapa local existente.

## Sintaxis exacta

```text
UO.UpdateFigure(FigureID:Any, figure:Any) -> Any
```

## Parámetros

- `FigureID` — Integer ID a state.MapFigures, resultante de AddFigure. Desconocido ID da 0.
- `figure` — Array o una cadena con |: [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]. Primeros campos numéricos mínimos de 9; worldNum es la tarjeta actual de forma predeterminada, text está vacía de forma predeterminada.
- `figure[0] (kind)` — kind debe ser 0..4, coord 0..1 y FigureID positivo. WorldMapGump.SetYokoMapFigure devuelve 0 si no se cumplen estos límites.
- `figure[1] (coord)` — kind debe ser 0..4, coord 0..1 y FigureID positivo. WorldMapGump.SetYokoMapFigure devuelve 0 si no se cumplen estos límites.

## Devuelve

Integer Boolean: 1: el análisis fue exitoso y bridge.SetMapFigure devolvió un resultado distinto de cero, después de lo cual se actualizó el registro; 0: no hay ID, error en el campo de texto numérico/estructura o error en bridge.

## Comportamiento

- TryMapFigureArg acepta Array o |String. Se convierten los primeros campos 9; El texto numérico es verificado por TryStr2Int. Vista no compatible/notación corta: 0; otros errores de conversión de vista pueden interrumpir el script.
- Si bridge falla, el registro runtime existente no se reemplaza. Si tiene éxito, SerializeMapFigure se guarda con texto y campos numéricos 10. La figura es sólo local, no un elemento del servidor.
- kind: 0 línea, 1 elipse (32 segmentos del contorno), 2 contorno rectangular, 3 flecha, 4 texto. coord=0 transforma coordenadas del mundo al mapa; coord=1 usa píxeles relativos al área de dibujo. x1/y1 y x2/y2 son extremos/límites; una flecha del mundo con x2=y2=0 parte de Player hacia x1/y1. color es 0x00BBGGRR (byte bajo rojo) para los contornos. brushColor/brushStyle se guardan pero no se usan al dibujar: no hay relleno. worldNum<0 muestra en cualquier mapa, de otro modo solo en el indicado. El texto usa la fuente del mapa en el primer punto (+3 píxeles en otras formas), no el color del contorno.
- WorldMapGump guarda dibujos en un diccionario estático del proceso. Los scripts/chat/macros del mismo mundo/perfil comparten GetPersistentState y el contador ID; procesos Manager separados no comparten dibujos. World.Clear/YokoScripts.Clear y cargar el perfil no limpian ni restauran el diccionario (solo se restauran UserStatics). Los dibujos pueden sobrevivir a un cambio de mundo/perfil en el mismo proceso según worldNum; un estado nuevo puede reutilizar un ID existente. ClearFigures limpia explícitamente dibujos y registros del estado actual. El éxito indica datos guardados/eliminados, no que se hayan dibujado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Reemplaza la descripción de una figura de mapa local existente.

TryMapFigureArg acepta Array o |String. Se convierten los primeros campos 9; El texto numérico es verificado por TryStr2Int. Vista no compatible/notación corta: 0; otros errores de conversión de vista pueden interrumpir el script.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. TryMapFigureArg

TryMapFigureArg acepta Array o |String. Se convierten los primeros campos 9; El texto numérico es verificado por TryStr2Int. Vista no compatible/notación corta: 0; otros errores de conversión de vista pueden interrumpir el script.

Si bridge falla, el registro runtime existente no se reemplaza. Si tiene éxito, SerializeMapFigure se guarda con texto y campos numéricos 10. La figura es sólo local, no un elemento del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `TryMapFigureArg`.

#### 3. SetMapFigure

Si bridge falla, el registro runtime existente no se reemplaza. Si tiene éxito, SerializeMapFigure se guarda con texto y campos numéricos 10. La figura es sólo local, no un elemento del servidor.

Integer Boolean: 1: el análisis fue exitoso y bridge.SetMapFigure devolvió un resultado distinto de cero, después de lo cual se actualizó el registro; 0: no hay ID, error en el campo de texto numérico/estructura o error en bridge.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetMapFigure`.

#### 4. DrawYokoMapFigures

kind: 0 línea, 1 elipse (32 segmentos del contorno), 2 contorno rectangular, 3 flecha, 4 texto. coord=0 transforma coordenadas del mundo al mapa; coord=1 usa píxeles relativos al área de dibujo. x1/y1 y x2/y2 son extremos/límites; una flecha del mundo con x2=y2=0 parte de Player hacia x1/y1. color es 0x00BBGGRR (byte bajo rojo) para los contornos. brushColor/brushStyle se guardan pero no se usan al dibujar: no hay relleno. worldNum<0 muestra en cualquier mapa, de otro modo solo en el indicado. El texto usa la fuente del mapa en el primer punto (+3 píxeles en otras formas), no el color del contorno.

kind: 0 línea, 1 elipse (32 segmentos del contorno), 2 contorno rectangular, 3 flecha, 4 texto. coord=0 transforma coordenadas del mundo al mapa; coord=1 usa píxeles relativos al área de dibujo. x1/y1 y x2/y2 son extremos/límites; una flecha del mundo con x2=y2=0 parte de Player hacia x1/y1. color es 0x00BBGGRR (byte bajo rojo) para los contornos. brushColor/brushStyle se guardan pero no se usan al dibujar: no hay relleno. worldNum<0 muestra en cualquier mapa, de otro modo solo en el indicado. El texto usa la fuente del mapa en el primer punto (+3 píxeles en otras formas), no el color del contorno.

Fuente del proyecto: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; función `DrawYokoMapFigures`.

#### 5. YokoFigureColor

kind: 0 línea, 1 elipse (32 segmentos del contorno), 2 contorno rectangular, 3 flecha, 4 texto. coord=0 transforma coordenadas del mundo al mapa; coord=1 usa píxeles relativos al área de dibujo. x1/y1 y x2/y2 son extremos/límites; una flecha del mundo con x2=y2=0 parte de Player hacia x1/y1. color es 0x00BBGGRR (byte bajo rojo) para los contornos. brushColor/brushStyle se guardan pero no se usan al dibujar: no hay relleno. worldNum<0 muestra en cualquier mapa, de otro modo solo en el indicado. El texto usa la fuente del mapa en el primer punto (+3 píxeles en otras formas), no el color del contorno.

kind: 0 línea, 1 elipse (32 segmentos del contorno), 2 contorno rectangular, 3 flecha, 4 texto. coord=0 transforma coordenadas del mundo al mapa; coord=1 usa píxeles relativos al área de dibujo. x1/y1 y x2/y2 son extremos/límites; una flecha del mundo con x2=y2=0 parte de Player hacia x1/y1. color es 0x00BBGGRR (byte bajo rojo) para los contornos. brushColor/brushStyle se guardan pero no se usan al dibujar: no hay relleno. worldNum<0 muestra en cualquier mapa, de otro modo solo en el indicado. El texto usa la fuente del mapa en el primer punto (+3 píxeles en otras formas), no el color del contorno.

Fuente del proyecto: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; función `YokoFigureColor`.

#### 6. GetPersistentState

WorldMapGump guarda dibujos en un diccionario estático del proceso. Los scripts/chat/macros del mismo mundo/perfil comparten GetPersistentState y el contador ID; procesos Manager separados no comparten dibujos. World.Clear/YokoScripts.Clear y cargar el perfil no limpian ni restauran el diccionario (solo se restauran UserStatics). Los dibujos pueden sobrevivir a un cambio de mundo/perfil en el mismo proceso según worldNum; un estado nuevo puede reutilizar un ID existente. ClearFigures limpia explícitamente dibujos y registros del estado actual. El éxito indica datos guardados/eliminados, no que se hayan dibujado.

WorldMapGump guarda dibujos en un diccionario estático del proceso. Los scripts/chat/macros del mismo mundo/perfil comparten GetPersistentState y el contador ID; procesos Manager separados no comparten dibujos. World.Clear/YokoScripts.Clear y cargar el perfil no limpian ni restauran el diccionario (solo se restauran UserStatics). Los dibujos pueden sobrevivir a un cambio de mundo/perfil en el mismo proceso según worldNum; un estado nuevo puede reutilizar un ID existente. ClearFigures limpia explícitamente dibujos y registros del estado actual. El éxito indica datos guardados/eliminados, no que se hayan dibujado.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `GetPersistentState`.

#### 7. SetYokoMapFigure

kind debe ser 0..4, coord 0..1 y FigureID positivo. WorldMapGump.SetYokoMapFigure devuelve 0 si no se cumplen estos límites.

kind debe ser 0..4, coord 0..1 y FigureID positivo. WorldMapGump.SetYokoMapFigure devuelve 0 si no se cumplen estos límites.

Fuente del proyecto: `src/ClassicUO.Client/Game/UI/Gumps/WorldMapGump.cs`; función `SetYokoMapFigure`.

Si bridge falla, el registro runtime existente no se reemplaza. Si tiene éxito, SerializeMapFigure se guarda con texto y campos numéricos 10. La figura es sólo local, no un elemento del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Reemplaza la descripción de una figura de mapa local existente.
#
# Integer Boolean: 1: el análisis fue exitoso y bridge.SetMapFigure devolvió un resultado distinto de cero, después
# por qué se actualizó la entrada; 0: sin ID, error de campo de texto numérico/estructura o bridge
# se negó.

Sub Main()
    # Reemplaza la descripción de una figura de mapa local existente.

    # Reemplaza la descripción de una figura de mapa local existente.
    Dim figure(8)
    figure[0] = 0
    figure[1] = 0
    figure[2] = 100
    figure[3] = 100
    figure[4] = 101
    figure[5] = 101
    figure[6] = 0
    figure[7] = 0
    figure[8] = 0
    UO.Print(UO.UpdateFigure(1, figure))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Reemplaza la descripción de una figura de mapa local existente.

### Opción explícita

```vb
# Opción explícita
#
# Reemplaza la descripción de una figura de mapa local existente.
#
# Integer Boolean: 1: el análisis fue exitoso y bridge.SetMapFigure devolvió un resultado distinto de cero, después
# por qué se actualizó la entrada; 0: sin ID, error de campo de texto numérico/estructura o bridge
# se negó.

Sub Main()
    # TryMapFigureArg acepta Array o |String. Se convierten los primeros campos 9; texto numérico
    # TryStr2Int está marcado. Vista no admitida/entrada corta: 0, errores de conversión
    # otros tipos pueden interrumpir el guión.

    # TryMapFigureArg acepta Array o |String. Se convierten los primeros campos 9; El texto numérico es verificado por TryStr2Int. Vista no compatible/notación corta: 0; otros errores de conversión de vista pueden interrumpir el script.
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
        UO.Print(UO.UpdateFigure(id, figure))
        UO.RemoveFigure(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- TryMapFigureArg acepta Array o |String. Se convierten los primeros campos 9; El texto numérico es verificado por TryStr2Int. Vista no compatible/notación corta: 0; otros errores de conversión de vista pueden interrumpir el script.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Reemplaza la descripción de una figura de mapa local existente.
#
# Integer Boolean: 1: el análisis fue exitoso y bridge.SetMapFigure devolvió un resultado distinto de cero, después
# por qué se actualizó la entrada; 0: sin ID, error de campo de texto numérico/estructura o bridge
# se negó.

Sub Main()
    # Si bridge falla, el registro runtime existente no se reemplaza. Si tiene éxito, se guarda
    # SerializeMapFigure con campos numéricos y texto 10. La figura es sólo local, no del lado del servidor.
    # sujeto.

    # Si bridge falla, el registro runtime existente no se reemplaza. Si tiene éxito, SerializeMapFigure se guarda con texto y campos numéricos 10. La figura es sólo local, no un elemento del servidor.
    Dim figure = "0|0|100|100|101|101|0|0|0"
    UO.Print(UO.UpdateFigure(1, figure))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Si bridge falla, el registro runtime existente no se reemplaza. Si tiene éxito, SerializeMapFigure se guarda con texto y campos numéricos 10. La figura es sólo local, no un elemento del servidor.

---

[ru](API-UO-UpdateFigure) · [en](API-UO-UpdateFigure-en) · [uk](API-UO-UpdateFigure-uk) · [de](API-UO-UpdateFigure-de) · [fr](API-UO-UpdateFigure-fr) · [it](API-UO-UpdateFigure-it) · [es](API-UO-UpdateFigure-es) · [zh-tw](API-UO-UpdateFigure-zh-tw) · [ja](API-UO-UpdateFigure-ja) · [ko](API-UO-UpdateFigure-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
