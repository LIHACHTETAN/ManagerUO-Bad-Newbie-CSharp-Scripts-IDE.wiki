# UO.StopBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita al barco que deje de moverse.

## Sintaxis exacta

```text
UO.StopBoat() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- StopBoat llama a BoatMovingManager.MoveRequest con dirección Player.Direction (o North sin Player) y speed=0. La solicitud no devuelve la posición del servidor del barco.
- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Solicita al barco que deje de moverse.

StopBoat llama a BoatMovingManager.MoveRequest con dirección Player.Direction (o North sin Player) y speed=0. La solicitud no devuelve la posición del servidor del barco.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. StopBoat

StopBoat llama a BoatMovingManager.MoveRequest con dirección Player.Direction (o North sin Player) y speed=0. La solicitud no devuelve la posición del servidor del barco.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `StopBoat`.

En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita al barco que deje de moverse.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita al barco que deje de moverse.

    # Solicita al barco que deje de moverse.
    UO.StopBoat()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita al barco que deje de moverse.

### Opción explícita

```vb
# Opción explícita
#
# Solicita al barco que deje de moverse.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # StopBoat llama a BoatMovingManager.MoveRequest con dirección Player.Direction (o North sin
    # Player) y speed=0. La solicitud no devuelve la posición del servidor del barco.

    # StopBoat llama a BoatMovingManager.MoveRequest con dirección Player.Direction (o North sin Player) y speed=0. La solicitud no devuelve la posición del servidor del barco.
    If UO.IsOnline() Then
        UO.StopBoat()
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- StopBoat llama a BoatMovingManager.MoveRequest con dirección Player.Direction (o North sin Player) y speed=0. La solicitud no devuelve la posición del servidor del barco.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita al barco que deje de moverse.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que la solicitud se haya completado
    # servidor.

    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
    UO.StopBoat()
    UO.Wait(250)
    UO.Print(UO.GetX())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

---

[ru](API-UO-StopBoat) · [en](API-UO-StopBoat-en) · [uk](API-UO-StopBoat-uk) · [de](API-UO-StopBoat-de) · [fr](API-UO-StopBoat-fr) · [it](API-UO-StopBoat-it) · [es](API-UO-StopBoat-es) · [zh-tw](API-UO-StopBoat-zh-tw) · [ja](API-UO-StopBoat-ja) · [ko](API-UO-StopBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
