# UO.Snoop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Utiliza un contenedor/objeto y normalmente solicita que se abra.

## Sintaxis exacta

```text
UO.Snoop() -> Unit
UO.Snoop(container:Any) -> Unit
```

## Parámetros

- `container` — Opcional serial/alias. El valor predeterminado es bridge.LastTarget. El comando no comprueba IsContainer ni afiliación.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias llama a bridge.UseObject(Arg(0,bridge.LastTarget)). Esta es una solicitud double-click normal y no un algoritmo de cliente independiente para la habilidad Snooping.
- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Utiliza un contenedor/objeto y normalmente solicita que se abra.

ExecuteLegacyManualAlias llama a bridge.UseObject(Arg(0,bridge.LastTarget)). Esta es una solicitud double-click normal y no un algoritmo de cliente independiente para la habilidad Snooping.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. UseObject

ExecuteLegacyManualAlias llama a bridge.UseObject(Arg(0,bridge.LastTarget)). Esta es una solicitud double-click normal y no un algoritmo de cliente independiente para la habilidad Snooping.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `UseObject`.

Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Utiliza un contenedor/objeto y normalmente solicita que se abra.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Utiliza un contenedor/objeto y normalmente solicita que se abra.

    # Utiliza un contenedor/objeto y normalmente solicita que se abra.
    UO.Snoop()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Utiliza un contenedor/objeto y normalmente solicita que se abra.

### Opción explícita

```vb
# Opción explícita
#
# Utiliza un contenedor/objeto y normalmente solicita que se abra.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteLegacyManualAlias llama a bridge.UseObject(Arg(0,bridge.LastTarget)). esto es normal
    # double-click es una solicitud, no un algoritmo de cliente independiente para la habilidad Snooping.

    # ExecuteLegacyManualAlias llama a bridge.UseObject(Arg(0,bridge.LastTarget)). Esta es una solicitud double-click normal y no un algoritmo de cliente independiente para la habilidad Snooping.
    If UO.IsContainer("lasttarget") Then
        UO.Snoop("lasttarget")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteLegacyManualAlias llama a bridge.UseObject(Arg(0,bridge.LastTarget)). Esta es una solicitud double-click normal y no un algoritmo de cliente independiente para la habilidad Snooping.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Utiliza un contenedor/objeto y normalmente solicita que se abra.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; espera incorporada
    # sin confirmación.

    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Snoop(id)
        UO.Wait(500)
        UO.Print(UO.GetContent(id))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

---

[ru](API-UO-Snoop) · [en](API-UO-Snoop-en) · [uk](API-UO-Snoop-uk) · [de](API-UO-Snoop-de) · [fr](API-UO-Snoop-fr) · [it](API-UO-Snoop-it) · [es](API-UO-Snoop-es) · [zh-tw](API-UO-Snoop-zh-tw) · [ja](API-UO-Snoop-ja) · [ko](API-UO-Snoop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
