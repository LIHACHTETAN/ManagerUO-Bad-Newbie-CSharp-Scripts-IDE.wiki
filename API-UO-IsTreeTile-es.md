# UO.IsTreeTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba las características de una celda con los datos del mapa local.

## Sintaxis exacta

```text
UO.IsTreeTile(x:Any, y:Any) -> Integer
```

## Parámetros

- `x` — Integer X celdas de la tarjeta actual; coordenada mundial, no un píxel de pantalla.
- `y` — Integer Y celdas de la tarjeta actual; coordenada mundial, no un píxel de pantalla.

## Devuelve

Integer Boolean: 1: se encontró un objeto que coincidía con la condición; 0: no existe tal objeto o la celda/tarjeta es inaccesible.

## Comportamiento

- AnyTileAt omite la cadena TNext de la celda cargada. Condición IsTreeTile: Static/Multi, reconocido por StaticFilters.IsTree.
- La verificación describe los filtros/tiledata locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. IsTreeTile

Comprueba las características de una celda con los datos del mapa local.

AnyTileAt omite la cadena TNext de la celda cargada. Condición IsTreeTile: Static/Multi, reconocido por StaticFilters.IsTree.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `IsTreeTile`.

#### 2. IsTreeTile

AnyTileAt omite la cadena TNext de la celda cargada. Condición IsTreeTile: Static/Multi, reconocido por StaticFilters.IsTree.

La verificación describe los filtros/tiledata locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsTreeTile`.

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
    UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()))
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
    # AnyTileAt omite la cadena TNext de la celda cargada. Condición IsTreeTile: Static/Multi,
    # reconocido StaticFilters.IsTree.

    # AnyTileAt omite la cadena TNext de la celda cargada. Condición IsTreeTile: Static/Multi, reconocido por StaticFilters.IsTree.
    Dim x = UO.GetX() + 1
    Dim y = UO.GetY()
    If UO.IsTreeTile(x, y) Then
        UO.Print("Local tile predicate matched")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- AnyTileAt omite la cadena TNext de la celda cargada. Condición IsTreeTile: Static/Multi, reconocido por StaticFilters.IsTree.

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
    Dim before = UO.IsTreeTile(x, y)
    UO.Wait(500)
    UO.Print(before = UO.IsTreeTile(x, y))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- La verificación describe los filtros/tiledata locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

---

[ru](API-UO-IsTreeTile) · [en](API-UO-IsTreeTile-en) · [uk](API-UO-IsTreeTile-uk) · [de](API-UO-IsTreeTile-de) · [fr](API-UO-IsTreeTile-fr) · [it](API-UO-IsTreeTile-it) · [es](API-UO-IsTreeTile-es) · [zh-tw](API-UO-IsTreeTile-zh-tw) · [ja](API-UO-IsTreeTile-ja) · [ko](API-UO-IsTreeTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
