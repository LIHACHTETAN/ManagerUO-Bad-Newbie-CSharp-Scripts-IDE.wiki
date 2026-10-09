# UO.ReadStaticsXY

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee registros planos static de la tarjeta actual en la celda.

## Sintaxis exacta

```text
UO.ReadStaticsXY(X:Any, Y:Any, WorldNum:Any) -> Any
```

## Parámetros

- `X` — Integer coordenadas mundiales de la celda.
- `Y` — Integer coordenadas mundiales de la celda.
- `WorldNum` — Integer número de tarjeta actual. Otro mapa no se carga y muestra una matriz vacía.

## Devuelve

Array Integer, trillizos [graphic, Z, hue, graphic, Z, hue, ...]. Ninguna tarjeta/no coincide WorldNum es una matriz vacía.

## Comportamiento

- Bridge.GetStaticTiles incluye Static, Multi y Item de la cadena TNext de la celda; Se excluye Land. Este no es un registro Pascal ni una matriz de registros anidados de tres elementos.
- Número de registros = GetArrayLength(result)/3. Sólo se leen los datos descargados; no hay solicitudes de geometría desconocida al servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee registros planos static de la tarjeta actual en la celda.

Bridge.GetStaticTiles incluye Static, Multi y Item de la cadena TNext de la celda; Se excluye Land. Este no es un registro Pascal ni una matriz de registros anidados de tres elementos.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetStaticTiles

Bridge.GetStaticTiles incluye Static, Multi y Item de la cadena TNext de la celda; Se excluye Land. Este no es un registro Pascal ni una matriz de registros anidados de tres elementos.

Array Integer, trillizos [graphic, Z, hue, graphic, Z, hue, ...]. Ninguna tarjeta/no coincide WorldNum es una matriz vacía.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetStaticTiles`.

Número de registros = GetArrayLength(result)/3. Sólo se leen los datos descargados; no hay solicitudes de geometría desconocida al servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee registros planos static de la tarjeta actual en la celda.
#
# Array Integer, trillizos [graphic, Z, hue, graphic, Z, hue, ...]. Tarjeta faltante/no coincide
# WorldNum es una matriz vacía.

Sub Main()
    # Lee registros planos static de la tarjeta actual en la celda.

    # Lee registros planos static de la tarjeta actual en la celda.
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    UO.Print(UO.GetArrayLength(records) / 3)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee registros planos static de la tarjeta actual en la celda.

### Opción explícita

```vb
# Opción explícita
#
# Lee registros planos static de la tarjeta actual en la celda.
#
# Array Integer, trillizos [graphic, Z, hue, graphic, Z, hue, ...]. Tarjeta faltante/no coincide
# WorldNum es una matriz vacía.

Sub Main()
    # Bridge.GetStaticTiles incluye Static, Multi y Item de la cadena TNext de la celda; Se excluye Land.
    # Este no es un registro Pascal ni una matriz de registros anidados de tres elementos.

    # Bridge.GetStaticTiles incluye Static, Multi y Item de la cadena TNext de la celda; Se excluye Land. Este no es un registro Pascal ni una matriz de registros anidados de tres elementos.
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum())
    If UO.GetArrayLength(records) >= 3 Then
        UO.Print(records[0])
        UO.Print(records[1])
        UO.Print(records[2])
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge.GetStaticTiles incluye Static, Multi y Item de la cadena TNext de la celda; Se excluye Land. Este no es un registro Pascal ni una matriz de registros anidados de tres elementos.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee registros planos static de la tarjeta actual en la celda.
#
# Array Integer, trillizos [graphic, Z, hue, graphic, Z, hue, ...]. Tarjeta faltante/no coincide
# WorldNum es una matriz vacía.

Sub Main()
    # Número de registros = GetArrayLength(result)/3. Sólo se leen los datos descargados; no
    # solicitudes de geometría desconocida al servidor.

    # Número de registros = GetArrayLength(result)/3. Sólo se leen los datos descargados; no hay solicitudes de geometría desconocida al servidor.
    Dim map = UO.WorldNum()
    Dim records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map)
    Dim i = 0
    While i + 2 < UO.GetArrayLength(records)
        UO.Print(STR(records[i]) & " " & STR(records[i + 1]) & " " & STR(records[i + 2]))
        i = i + 3
    Wend
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Número de registros = GetArrayLength(result)/3. Sólo se leen los datos descargados; no hay solicitudes de geometría desconocida al servidor.

---

[ru](API-UO-ReadStaticsXY) · [en](API-UO-ReadStaticsXY-en) · [uk](API-UO-ReadStaticsXY-uk) · [de](API-UO-ReadStaticsXY-de) · [fr](API-UO-ReadStaticsXY-fr) · [it](API-UO-ReadStaticsXY-it) · [es](API-UO-ReadStaticsXY-es) · [zh-tw](API-UO-ReadStaticsXY-zh-tw) · [ja](API-UO-ReadStaticsXY-ja) · [ko](API-UO-ReadStaticsXY-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
