# UO.PrivateGetTile

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Busca el primer graphic en el rango dado en la celda local.

## Sintaxis exacta

```text
UO.PrivateGetTile(x:Integer, y:Integer, unknown:Integer, minTile:Integer, maxTile:Integer) -> String
```

## Parámetros

- `x` — Integer coordenadas mundiales del mapa actual.
- `y` — Integer coordenadas mundiales del mapa actual.
- `unknown` — El parámetro Legacy de Integer se conserva en la sintaxis, pero bridge no lo utiliza.
- `minTile` — Integer límites inclusivos de graphic. El orden no cambia automáticamente; minTile>maxTile no da ninguna coincidencia.
- `maxTile` — Integer límites inclusivos de graphic. El orden no cambia automáticamente; minTile>maxTile no da ninguna coincidencia.

## Devuelve

String "0xXXXX" del primer graphic adecuado; "0x0000": no hay coincidencias o el mapa no está cargado. El verdadero graphic=0 también tiene esta idea.

## Comportamiento

- PrivateGetTile atraviesa la cadena TNext de todos los objetos de celda en el orden del mapa y compara graphic>=minTile && graphic<=maxTile. No filtra solo Static y no tiene en cuenta hue/altura.
- No hay solicitud de Pathfinder/servidor. Para una geometría estructurada precisa, utilice GetWorldCell/ReadStaticsXY. Guard de la tarjeta faltante devuelve el antiguo no-match sentinel.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. PrivateGetTile

Busca el primer graphic en el rango dado en la celda local.

PrivateGetTile atraviesa la cadena TNext de todos los objetos de celda en el orden del mapa y compara graphic>=minTile && graphic<=maxTile. No filtra solo Static y no tiene en cuenta hue/altura.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `PrivateGetTile`.

#### 2. PrivateGetTile

PrivateGetTile atraviesa la cadena TNext de todos los objetos de celda en el orden del mapa y compara graphic>=minTile && graphic<=maxTile. No filtra solo Static y no tiene en cuenta hue/altura.

String "0xXXXX" del primer graphic adecuado; "0x0000": no hay coincidencias o el mapa no está cargado. El verdadero graphic=0 también tiene esta idea.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `PrivateGetTile`.

No hay solicitud de Pathfinder/servidor. Para una geometría estructurada precisa, utilice GetWorldCell/ReadStaticsXY. Guard de la tarjeta faltante devuelve el antiguo no-match sentinel.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Busca el primer graphic en el rango dado en la celda local.
#
# String "0xXXXX" del primer graphic adecuado; "0x0000": no hay coincidencias o el mapa no está cargado.
# El verdadero graphic=0 también tiene esta idea.

Sub Main()
    # Busca el primer graphic en el rango dado en la celda local.

    # Busca el primer graphic en el rango dado en la celda local.
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Busca el primer graphic en el rango dado en la celda local.

### Opción explícita

```vb
# Opción explícita
#
# Busca el primer graphic en el rango dado en la celda local.
#
# String "0xXXXX" del primer graphic adecuado; "0x0000": no hay coincidencias o el mapa no está cargado.
# El verdadero graphic=0 también tiene esta idea.

Sub Main()
    # PrivateGetTile atraviesa la cadena TNext de todos los objetos de celda en el orden del mapa y compara
    # graphic>=minTile && graphic<=maxTile. No filtra solo Static y no tiene en cuenta hue/altura.

    # PrivateGetTile atraviesa la cadena TNext de todos los objetos de celda en el orden del mapa y compara graphic>=minTile && graphic<=maxTile. No filtra solo Static y no tiene en cuenta hue/altura.
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- PrivateGetTile atraviesa la cadena TNext de todos los objetos de celda en el orden del mapa y compara graphic>=minTile && graphic<=maxTile. No filtra solo Static y no tiene en cuenta hue/altura.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Busca el primer graphic en el rango dado en la celda local.
#
# String "0xXXXX" del primer graphic adecuado; "0x0000": no hay coincidencias o el mapa no está cargado.
# El verdadero graphic=0 también tiene esta idea.

Sub Main()
    # No hay solicitud de Pathfinder/servidor. Para uso con geometría estructurada precisa
    # GetWorldCell/ReadStaticsXY. Guard de la tarjeta faltante devuelve el antiguo no-match sentinel.

    # No hay solicitud de Pathfinder/servidor. Para una geometría estructurada precisa, utilice GetWorldCell/ReadStaticsXY. Guard de la tarjeta faltante devuelve el antiguo no-match sentinel.
    Dim tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535)
    If tile <> "0x0000" Then
        UO.Print(tile)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- No hay solicitud de Pathfinder/servidor. Para una geometría estructurada precisa, utilice GetWorldCell/ReadStaticsXY. Guard de la tarjeta faltante devuelve el antiguo no-match sentinel.

---

[ru](API-UO-PrivateGetTile) · [en](API-UO-PrivateGetTile-en) · [uk](API-UO-PrivateGetTile-uk) · [de](API-UO-PrivateGetTile-de) · [fr](API-UO-PrivateGetTile-fr) · [it](API-UO-PrivateGetTile-it) · [es](API-UO-PrivateGetTile-es) · [zh-tw](API-UO-PrivateGetTile-zh-tw) · [ja](API-UO-PrivateGetTile-ja) · [ko](API-UO-PrivateGetTile-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
