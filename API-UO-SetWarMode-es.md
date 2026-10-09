# UO.SetWarMode

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita el modo combate o pacífico del personaje.

## Sintaxis exacta

```text
UO.SetWarMode(Value:Any) -> Unit
```

## Parámetros

- `Value` — 0 - modo pacífico; cualquier número entero distinto de cero es el modo de combate.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- WarMode pasa el modo a GameActions.ToggleWarMode: 0 se desactiva, cualquier valor distinto de cero se activa. Sin Player no hay acción.
- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Solicita el modo combate o pacífico del personaje.

WarMode pasa el modo a GameActions.ToggleWarMode: 0 se desactiva, cualquier valor distinto de cero se activa. Sin Player no hay acción.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. WarMode

WarMode pasa el modo a GameActions.ToggleWarMode: 0 se desactiva, cualquier valor distinto de cero se activa. Sin Player no hay acción.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WarMode`.

Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita el modo combate o pacífico del personaje.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita el modo combate o pacífico del personaje.

    # Solicita el modo combate o pacífico del personaje.
    UO.SetWarMode(1)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita el modo combate o pacífico del personaje.

### Opción explícita

```vb
# Opción explícita
#
# Solicita el modo combate o pacífico del personaje.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # WarMode transfiere el modo a GameActions.ToggleWarMode: 0 se desactiva, cualquier valor distinto de cero
    # incluye. Sin Player no hay acción.

    # WarMode pasa el modo a GameActions.ToggleWarMode: 0 se desactiva, cualquier valor distinto de cero se activa. Sin Player no hay acción.
    UO.SetWarMode(0)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- WarMode pasa el modo a GameActions.ToggleWarMode: 0 se desactiva, cualquier valor distinto de cero se activa. Sin Player no hay acción.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita el modo combate o pacífico del personaje.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; espera incorporada
    # sin confirmación.

    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode se pasa como un argumento separado
    UO.SetWarMode(mode)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

---

[ru](API-UO-SetWarMode) · [en](API-UO-SetWarMode-en) · [uk](API-UO-SetWarMode-uk) · [de](API-UO-SetWarMode-de) · [fr](API-UO-SetWarMode-fr) · [it](API-UO-SetWarMode-it) · [es](API-UO-SetWarMode-es) · [zh-tw](API-UO-SetWarMode-zh-tw) · [ja](API-UO-SetWarMode-ja) · [ko](API-UO-SetWarMode-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
