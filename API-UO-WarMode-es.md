# UO.WarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee o consulta el modo de combate del personaje.

## Sintaxis exacta

```text
UO.WarMode() -> Integer
UO.WarMode(mode:Integer) -> Unit
```

## Parámetros

- `mode` — Integer opcional: 0 se desactiva, cualquier valor distinto de cero se activa. El formulario sin argumentos solo lee.

## Devuelve

Sin argumentos Integer Boolean: 1 - actual Player en modo combate, 0 - modo pacífico / no Player. De mode - Unit, no hay resultado.

## Comportamiento

- WarMode() lee Player.InWarMode localmente. WarMode(mode) llama a GameActions.ToggleWarMode con el modo seleccionado; sin Player la solicitud no se ejecuta.
- No asigne el resultado de un formulario con un argumento a una variable. La relectura inmediata no es una confirmación en línea.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. WarMode

Lee o consulta el modo de combate del personaje.

WarMode() lee Player.InWarMode localmente. WarMode(mode) llama a GameActions.ToggleWarMode con el modo seleccionado; sin Player la solicitud no se ejecuta.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `WarMode`.

#### 2. WarMode

WarMode() lee Player.InWarMode localmente. WarMode(mode) llama a GameActions.ToggleWarMode con el modo seleccionado; sin Player la solicitud no se ejecuta.

Sin argumentos Integer Boolean: 1 - actual Player en modo combate, 0 - modo pacífico / no Player. De mode - Unit, no hay resultado.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WarMode`.

No asigne el resultado de un formulario con un argumento a una variable. La relectura inmediata no es una confirmación en línea.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Lee o consulta el modo de combate del personaje.
#
# Sin argumentos Integer Boolean: 1 - actual Player en modo combate, 0 - modo pacífico/no
# Player. De mode - Unit, no hay resultado.

Sub Main()
    # Lee o consulta el modo de combate del personaje.

    # Lee o consulta el modo de combate del personaje.
    Dim active = UO.WarMode()
    UO.Print(active)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Lee o consulta el modo de combate del personaje.

### Opción explícita

```vb
# Opción explícita
#
# Lee o consulta el modo de combate del personaje.
#
# Sin argumentos Integer Boolean: 1 - actual Player en modo combate, 0 - modo pacífico/no
# Player. De mode - Unit, no hay resultado.

Sub Main()
    # WarMode() lee Player.InWarMode localmente. WarMode(mode) llama a GameActions.ToggleWarMode con
    # modo seleccionado; sin Player la solicitud no se ejecuta.

    # WarMode() lee Player.InWarMode localmente. WarMode(mode) llama a GameActions.ToggleWarMode con el modo seleccionado; sin Player la solicitud no se ejecuta.
    UO.WarMode(1)
    UO.Wait(250)
    UO.Print(UO.WarMode())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- WarMode() lee Player.InWarMode localmente. WarMode(mode) llama a GameActions.ToggleWarMode con el modo seleccionado; sin Player la solicitud no se ejecuta.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Lee o consulta el modo de combate del personaje.
#
# Sin argumentos Integer Boolean: 1 - actual Player en modo combate, 0 - modo pacífico/no
# Player. De mode - Unit, no hay resultado.

Sub Main()
    # No asigne el resultado de un formulario con un argumento a una variable. La relectura inmediata no es
    # es una confirmación de red.

    # No asigne el resultado de un formulario con un argumento a una variable. La relectura inmediata no es una confirmación en línea.
    Dim before = UO.WarMode()
    UO.WarMode(0)
    UO.Print(before)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- No asigne el resultado de un formulario con un argumento a una variable. La relectura inmediata no es una confirmación en línea.

---

[ru](API-UO-WarMode) · [en](API-UO-WarMode-en) · [uk](API-UO-WarMode-uk) · [de](API-UO-WarMode-de) · [fr](API-UO-WarMode-fr) · [it](API-UO-WarMode-it) · [es](API-UO-WarMode-es) · [zh-tw](API-UO-WarMode-zh-tw) · [ja](API-UO-WarMode-ja) · [ko](API-UO-WarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
