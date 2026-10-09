# UO.Sound

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Reproduce sonido de ID desde los recursos del cliente.

## Sintaxis exacta

```text
UO.Sound(soundId:Any) -> Unit
```

## Parámetros

- `soundId` — Integer ID recursos de sonido UO; ni el camino a WAV ni a duration.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias llama a bridge.PlaySound, donde RequireGameView("PlaySound").Audio.PlaySound(sound) se ejecuta en el hilo del juego.
- Requiere una ventana gráfica abierta con audio. Un error de falta GUI puede finalizar la llamada; Este comando Unit no devuelve un resultado de reproducción. Para un archivo local utilice PlayWav.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteLegacyManualAlias

Reproduce sonido de ID desde los recursos del cliente.

ExecuteLegacyManualAlias llama a bridge.PlaySound, donde RequireGameView("PlaySound").Audio.PlaySound(sound) se ejecuta en el hilo del juego.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteLegacyManualAlias`.

#### 2. PlaySound

ExecuteLegacyManualAlias llama a bridge.PlaySound, donde RequireGameView("PlaySound").Audio.PlaySound(sound) se ejecuta en el hilo del juego.

Requiere una ventana gráfica abierta con audio. Un error de falta GUI puede finalizar la llamada; Este comando Unit no devuelve un resultado de reproducción. Para un archivo local utilice PlayWav.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `PlaySound`.

#### 3. RequireGameView

Requiere una ventana gráfica abierta con audio. Un error de falta GUI puede finalizar la llamada; Este comando Unit no devuelve un resultado de reproducción. Para un archivo local utilice PlayWav.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `RequireGameView`.

Requiere una ventana gráfica abierta con audio. Un error de falta GUI puede finalizar la llamada; Este comando Unit no devuelve un resultado de reproducción. Para un archivo local utilice PlayWav.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Reproduce sonido de ID desde los recursos del cliente.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Reproduce sonido de ID desde los recursos del cliente.

    # Reproduce sonido de ID desde los recursos del cliente.
    UO.Sound(0x0040)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Reproduce sonido de ID desde los recursos del cliente.

### Opción explícita

```vb
# Opción explícita
#
# Reproduce sonido de ID desde los recursos del cliente.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteLegacyManualAlias llama a bridge.PlaySound, donde
    # RequireGameView("PlaySound").Audio.PlaySound(sound) se ejecuta en el hilo del juego.

    # ExecuteLegacyManualAlias llama a bridge.PlaySound, donde RequireGameView("PlaySound").Audio.PlaySound(sound) se ejecuta en el hilo del juego.
    Dim soundId = 0x0040
    UO.Sound(soundId)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteLegacyManualAlias llama a bridge.PlaySound, donde RequireGameView("PlaySound").Audio.PlaySound(sound) se ejecuta en el hilo del juego.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Reproduce sonido de ID desde los recursos del cliente.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Requiere una ventana gráfica abierta con audio. Un error de falta GUI puede finalizar la llamada;
    # Este comando Unit no devuelve un resultado de reproducción. Para un uso de archivo local
    # PlayWav.

    # Requiere una ventana gráfica abierta con audio. Un error de falta GUI puede finalizar la llamada; Este comando Unit no devuelve un resultado de reproducción. Para un archivo local utilice PlayWav.
    UO.Sound(0x0040)
    UO.Wait(250)
    UO.Print("Sound request made")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Requiere una ventana gráfica abierta con audio. Un error de falta GUI puede finalizar la llamada; Este comando Unit no devuelve un resultado de reproducción. Para un archivo local utilice PlayWav.

---

[ru](API-UO-Sound) · [en](API-UO-Sound-en) · [uk](API-UO-Sound-uk) · [de](API-UO-Sound-de) · [fr](API-UO-Sound-fr) · [it](API-UO-Sound-it) · [es](API-UO-Sound-es) · [zh-tw](API-UO-Sound-zh-tw) · [ja](API-UO-Sound-ja) · [ko](API-UO-Sound-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
