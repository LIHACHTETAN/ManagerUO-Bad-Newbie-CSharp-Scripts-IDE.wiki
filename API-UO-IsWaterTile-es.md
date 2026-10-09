# UO.IsWaterTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba las características de una celda con los datos del mapa local.

## Sintaxis exacta

```text
UO.IsWaterTile(x:Any, y:Any) -> Integer
```

## Parámetros

- `x` — Integer X celdas de la tarjeta actual; coordenada mundial, no un píxel de pantalla.
- `y` — Integer Y celdas de la tarjeta actual; coordenada mundial, no un píxel de pantalla.

## Devuelve

Integer Boolean: 1: se encontró un objeto que coincidía con la condición; 0: no existe tal objeto o la celda/tarjeta es inaccesible.

## Comportamiento

- AnyTileAt omite la cadena TNext de la celda cargada. Condición IsWaterTile: Land con TileData.IsWet o un objeto con un static graphic válido y el indicador IsWet.
- La verificación describe los filtros/tiledata locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. IsWaterTile

Comprueba las características de una celda con los datos del mapa local.

AnyTileAt omite la cadena TNext de la celda cargada. Condición IsWaterTile: Land con TileData.IsWet o un objeto con un static graphic válido y el indicador IsWet.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `IsWaterTile`.

#### 2. IsWaterTile

AnyTileAt omite la cadena TNext de la celda cargada. Condición IsWaterTile: Land con TileData.IsWet o un objeto con un static graphic válido y el indicador IsWet.

La verificación describe los filtros/tiledata locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsWaterTile`.

#### 3. AnyTileAt

La verificación describe los filtros/tiledata locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

Integer Boolean: 1: se encontró un objeto que coincidía con la condición; 0: no existe tal objeto o la celda/tarjeta es inaccesible.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `AnyTileAt`.

La verificación describe los filtros/tiledata locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Comprueba las características de una celda con los datos del mapa local.
#
# Integer Boolean: 1: se encontró un objeto que coincidía con la condición; 0: no existe tal objeto o
# celular/tarjeta no disponible.

Sub Main()
    # Comprueba las características de una celda con los datos del mapa local.

    # Comprueba las características de una celda con los datos del mapa local.
    UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Comprueba las características de una celda con los datos del mapa local.

### Opción explícita

```vb
# Opción explícita
#
# Comprueba las características de una celda con los datos del mapa local.
#
# Integer Boolean: 1: se encontró un objeto que coincidía con la condición; 0: no existe tal objeto o
# celular/tarjeta no disponible.

Sub Main()
    # AnyTileAt omite la cadena TNext de la celda cargada. Condición IsWaterTile: Land con TileData.IsWet
    # o un objeto con un static graphic válido y un indicador IsWet.

    # AnyTileAt omite la cadena TNext de la celda cargada. Condición IsWaterTile: Land con TileData.IsWet o un objeto con un static graphic válido y el indicador IsWet.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsWaterTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- AnyTileAt omite la cadena TNext de la celda cargada. Condición IsWaterTile: Land con TileData.IsWet o un objeto con un static graphic válido y el indicador IsWet.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Comprueba las características de una celda con los datos del mapa local.
#
# Integer Boolean: 1: se encontró un objeto que coincidía con la condición; 0: no existe tal objeto o
# celular/tarjeta no disponible.

Sub Main()
    # La verificación describe los filtros/tiledata locales. No promete la disponibilidad de un recurso minado,
    # transitabilidad, alcance o permiso del servidor para la minería.

    # La verificación describe los filtros/tiledata locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.
    Dim x = UO.GetX()
    Dim y = UO.GetY()
    Dim before = UO.IsWaterTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsWaterTile(x, y))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- La verificación describe los filtros/tiledata locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

---

[ru](API-UO-IsWaterTile) · [en](API-UO-IsWaterTile-en) · [uk](API-UO-IsWaterTile-uk) · [de](API-UO-IsWaterTile-de) · [fr](API-UO-IsWaterTile-fr) · [it](API-UO-IsWaterTile-it) · [es](API-UO-IsWaterTile-es) · [zh-tw](API-UO-IsWaterTile-zh-tw) · [ja](API-UO-IsWaterTile-ja) · [ko](API-UO-IsWaterTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
