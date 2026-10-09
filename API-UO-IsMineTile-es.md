# UO.IsMineTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba las características de una celda con los datos del mapa local.

## Sintaxis exacta

```text
UO.IsMineTile(x:Any, y:Any) -> Integer
```

## Parámetros

- `x` — Integer X celdas de la tarjeta actual; coordenada mundial, no un píxel de pantalla.
- `y` — Integer Y celdas de la tarjeta actual; coordenada mundial, no un píxel de pantalla.

## Devuelve

Integer Boolean: 1: se encontró un objeto que coincidía con la condición; 0: no existe tal objeto o la celda/tarjeta es inaccesible.

## Comportamiento

- AnyTileAt omite la cadena TNext de la celda cargada. Condición IsMineTile: Static/Multi con StaticFilters.IsRock o un nombre que contenga cave, mountain o rock no distingue entre mayúsculas y minúsculas.
- La verificación describe los filtros/tiledata locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. IsMineTile

Comprueba las características de una celda con los datos del mapa local.

AnyTileAt omite la cadena TNext de la celda cargada. Condición IsMineTile: Static/Multi con StaticFilters.IsRock o un nombre que contenga cave, mountain o rock no distingue entre mayúsculas y minúsculas.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `IsMineTile`.

#### 2. IsMineTile

AnyTileAt omite la cadena TNext de la celda cargada. Condición IsMineTile: Static/Multi con StaticFilters.IsRock o un nombre que contenga cave, mountain o rock no distingue entre mayúsculas y minúsculas.

La verificación describe los filtros/tiledata locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsMineTile`.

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
    UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()))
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
    # AnyTileAt omite la cadena TNext de la celda cargada. Condición IsMineTile: Static/Multi con
    # StaticFilters.IsRock o un nombre que contenga cave, mountain o rock no distingue entre mayúsculas y minúsculas.

    # AnyTileAt omite la cadena TNext de la celda cargada. Condición IsMineTile: Static/Multi con StaticFilters.IsRock o un nombre que contenga cave, mountain o rock no distingue entre mayúsculas y minúsculas.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsMineTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- AnyTileAt omite la cadena TNext de la celda cargada. Condición IsMineTile: Static/Multi con StaticFilters.IsRock o un nombre que contenga cave, mountain o rock no distingue entre mayúsculas y minúsculas.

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
    Dim before = UO.IsMineTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsMineTile(x, y))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- La verificación describe los filtros/tiledata locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

---

[ru](API-UO-IsMineTile) · [en](API-UO-IsMineTile-en) · [uk](API-UO-IsMineTile-uk) · [de](API-UO-IsMineTile-de) · [fr](API-UO-IsMineTile-fr) · [it](API-UO-IsMineTile-it) · [es](API-UO-IsMineTile-es) · [zh-tw](API-UO-IsMineTile-zh-tw) · [ja](API-UO-IsMineTile-ja) · [ko](API-UO-IsMineTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
