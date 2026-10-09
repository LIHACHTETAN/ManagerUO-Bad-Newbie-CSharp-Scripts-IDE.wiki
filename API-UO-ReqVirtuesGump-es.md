# UO.ReqVirtuesGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita la ventana de virtudes de un personaje.

## Sintaxis exacta

```text
UO.ReqVirtuesGump() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- RequestVirtuesGump con Player invoca a ReplyGump con el personaje gumpID=0x1CD, button=1 y serial. Sin Player no hay petición.
- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Solicita la ventana de virtudes de un personaje.

RequestVirtuesGump con Player invoca a ReplyGump con el personaje gumpID=0x1CD, button=1 y serial. Sin Player no hay petición.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. RequestVirtuesGump

RequestVirtuesGump con Player invoca a ReplyGump con el personaje gumpID=0x1CD, button=1 y serial. Sin Player no hay petición.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `RequestVirtuesGump`.

En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita la ventana de virtudes de un personaje.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita la ventana de virtudes de un personaje.

    # Solicita la ventana de virtudes de un personaje.
    UO.ReqVirtuesGump()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita la ventana de virtudes de un personaje.

### Opción explícita

```vb
# Opción explícita
#
# Solicita la ventana de virtudes de un personaje.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # RequestVirtuesGump con Player llama a ReplyGump con gumpID=0x1CD, button=1 y serial
    # personaje. Sin Player no hay petición.

    # RequestVirtuesGump con Player invoca a ReplyGump con el personaje gumpID=0x1CD, button=1 y serial. Sin Player no hay petición.
    If UO.Self() <> 0 Then
        UO.ReqVirtuesGump()
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- RequestVirtuesGump con Player invoca a ReplyGump con el personaje gumpID=0x1CD, button=1 y serial. Sin Player no hay petición.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita la ventana de virtudes de un personaje.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que la solicitud se haya completado
    # servidor.

    # En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
    UO.ReqVirtuesGump()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- En los ejemplos, WAIT especifica sólo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

---

[ru](API-UO-ReqVirtuesGump) · [en](API-UO-ReqVirtuesGump-en) · [uk](API-UO-ReqVirtuesGump-uk) · [de](API-UO-ReqVirtuesGump-de) · [fr](API-UO-ReqVirtuesGump-fr) · [it](API-UO-ReqVirtuesGump-it) · [es](API-UO-ReqVirtuesGump-es) · [zh-tw](API-UO-ReqVirtuesGump-zh-tw) · [ja](API-UO-ReqVirtuesGump-ja) · [ko](API-UO-ReqVirtuesGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
