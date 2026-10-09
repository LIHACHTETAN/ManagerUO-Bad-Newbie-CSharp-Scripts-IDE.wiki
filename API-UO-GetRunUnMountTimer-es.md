# UO.GetRunUnMountTimer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Modo: carrera a pie. Lee el intervalo configurado entre pasos, en milisegundos. Guárdelo antes de ralentizar temporalmente.

## Sintaxis exacta

```text
UO.GetRunUnMountTimer() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer: 200..2000 ms; valor inicial 200. Retraso configurado, no Boolean, ping, FPS, serial ni tiempo medido de respuesta del servidor. Sin argumentos.

## Comportamiento

- Solo cambia este modo; los otros tres tienen temporizadores separados. La llamada no mueve al personaje, no lo monta ni selecciona caminar o correr.
- El cliente comparte este ajuste entre movimiento manual, rutas del mapa y scripts. Guarde y restaure cualquier cambio temporal; evite cambios simultáneos desde varias rutinas.
- El modo de velocidad del servidor y el vuelo también influyen en el modo de movimiento. Obstáculos, giros, confirmaciones y red pueden aumentar el tiempo. Los fotogramas perdidos no provocan una ráfaga acelerada para compensarlos.

### Funciones internas: de la llamada al resultado

Modo: carrera a pie. Lee el intervalo configurado entre pasos, en milisegundos. Guárdelo antes de ralentizar temporalmente.

#### 1. ExecuteClientApiCompatibility

state.RunUnmountTimer

Lee la propiedad de estado correspondiente sin paquetes ni espera. Restaurar el estado también impone el mínimo.

Código del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

PlayerMobile.Walk aplica el intervalo, el límite de cola y el próximo instante permitido. Más FPS no reducen este intervalo. Ajustarlo no envía paquetes de movimiento.


## Ejemplos

### Leer el intervalo

```vb
# Leer el intervalo
#
# Modo: carrera a pie. Lee el intervalo configurado entre pasos, en milisegundos. Guárdelo antes
# de ralentizar temporalmente.
#
# Integer: 200..2000 ms; valor inicial 200. Retraso configurado, no Boolean, ping, FPS, serial
# ni tiempo medido de respuesta del servidor. Sin argumentos.

SUB Main()
    # Sin argumentos. delayMs contiene únicamente el intervalo de este modo.

    # Sin argumentos. delayMs contiene únicamente el intervalo de este modo.
    VAR delayMs = UO.GetRunUnmountTimer()
    UO.Print(CStr(delayMs))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sin argumentos. delayMs contiene únicamente el intervalo de este modo.

### Estimar cinco pasos

```vb
# Estimar cinco pasos
#
# Modo: carrera a pie. Lee el intervalo configurado entre pasos, en milisegundos. Guárdelo antes
# de ralentizar temporalmente.
#
# Integer: 200..2000 ms; valor inicial 200. Retraso configurado, no Boolean, ping, FPS, serial
# ni tiempo medido de respuesta del servidor. Sin argumentos.

SUB Main()
    # steps=5 es una variable local del ejemplo. El producto estima la contribución de los retrasos,
    # no una llegada garantizada ni el tiempo límite de la ruta.

    # steps=5 es una variable local del ejemplo. El producto estima la contribución de los retrasos, no una llegada garantizada ni el tiempo límite de la ruta.
    VAR steps = 5
    VAR delayMs = UO.GetRunUnmountTimer()
    VAR estimateMs = steps * delayMs
    UO.Print(CStr(estimateMs))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- steps=5 es una variable local del ejemplo. El producto estima la contribución de los retrasos, no una llegada garantizada ni el tiempo límite de la ruta.

### Restablecer la velocidad estándar

```vb
# Restablecer la velocidad estándar
#
# Modo: carrera a pie. Lee el intervalo configurado entre pasos, en milisegundos. Guárdelo antes
# de ralentizar temporalmente.
#
# Integer: 200..2000 ms; valor inicial 200. Retraso configurado, no Boolean, ping, FPS, serial
# ni tiempo medido de respuesta del servidor. Sin argumentos.

SUB Main()
    # Value=200 ms restablece este modo sin iniciar una ruta ni alterar los demás.

    # Value=200 ms restablece este modo sin iniciar una ruta ni alterar los demás.
    VAR previous = UO.GetRunUnmountTimer()
    IF previous > 200 THEN
        UO.SetRunUnmountTimer(200)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Value=200 ms restablece este modo sin iniciar una ruta ni alterar los demás.

---

[ru](API-UO-GetRunUnMountTimer) · [en](API-UO-GetRunUnMountTimer-en) · [uk](API-UO-GetRunUnMountTimer-uk) · [de](API-UO-GetRunUnMountTimer-de) · [fr](API-UO-GetRunUnMountTimer-fr) · [it](API-UO-GetRunUnMountTimer-it) · [es](API-UO-GetRunUnMountTimer-es) · [zh-tw](API-UO-GetRunUnMountTimer-zh-tw) · [ja](API-UO-GetRunUnMountTimer-ja) · [ko](API-UO-GetRunUnMountTimer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
