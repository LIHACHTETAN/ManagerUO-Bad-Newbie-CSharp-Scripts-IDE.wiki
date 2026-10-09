# UO.SetSeason

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cambia localmente la temporada mostrada.

## Sintaxis exacta

```text
UO.SetSeason(season:Any) -> Unit
```

## Parámetros

- `season` — Integer: 0..4; los valores por debajo de 0/por encima de 4 se limitan al límite más cercano. El número corresponde al enum Season del cliente.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Bridge.SetSeason llama a _world.ChangeSeason((Season)clamp(season,0,4), -1). Esta es una muestra del mundo del cliente y no una solicitud para cambiar la temporada del servidor.
- Los datos del servidor pueden volver a cambiar la temporada más adelante. El comando no cambia el mapa, el clima del servidor ni la fecha del calendario.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Cambia localmente la temporada mostrada.

Bridge.SetSeason llama a _world.ChangeSeason((Season)clamp(season,0,4), -1). Esta es una muestra del mundo del cliente y no una solicitud para cambiar la temporada del servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. SetSeason

Bridge.SetSeason llama a _world.ChangeSeason((Season)clamp(season,0,4), -1). Esta es una muestra del mundo del cliente y no una solicitud para cambiar la temporada del servidor.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetSeason`.

Los datos del servidor pueden volver a cambiar la temporada más adelante. El comando no cambia el mapa, el clima del servidor ni la fecha del calendario.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Cambia localmente la temporada mostrada.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Cambia localmente la temporada mostrada.

    # Cambia localmente la temporada mostrada.
    UO.SetSeason(0)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Cambia localmente la temporada mostrada.

### Opción explícita

```vb
# Opción explícita
#
# Cambia localmente la temporada mostrada.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge.SetSeason llama a _world.ChangeSeason((Season)clamp(season,0,4), -1). Esta es una pantalla
    # el mundo del cliente, y no una solicitud para cambiar la temporada del servidor.

    # Bridge.SetSeason llama a _world.ChangeSeason((Season)clamp(season,0,4), -1). Esta es una muestra del mundo del cliente y no una solicitud para cambiar la temporada del servidor.
    UO.SetSeason(4)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge.SetSeason llama a _world.ChangeSeason((Season)clamp(season,0,4), -1). Esta es una muestra del mundo del cliente y no una solicitud para cambiar la temporada del servidor.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Cambia localmente la temporada mostrada.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Los datos del servidor pueden volver a cambiar la temporada más adelante. El comando no cambia el mapa ni el clima del servidor.
    # o fecha del calendario.

    # Los datos del servidor pueden volver a cambiar la temporada más adelante. El comando no cambia el mapa, el clima del servidor ni la fecha del calendario.
    UO.SetSeason(99)
    UO.Print("Season clamped to 4")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Los datos del servidor pueden volver a cambiar la temporada más adelante. El comando no cambia el mapa, el clima del servidor ni la fecha del calendario.

---

[ru](API-UO-SetSeason) · [en](API-UO-SetSeason-en) · [uk](API-UO-SetSeason-uk) · [de](API-UO-SetSeason-de) · [fr](API-UO-SetSeason-fr) · [it](API-UO-SetSeason-it) · [es](API-UO-SetSeason-es) · [zh-tw](API-UO-SetSeason-zh-tw) · [ja](API-UO-SetSeason-ja) · [ko](API-UO-SetSeason-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
