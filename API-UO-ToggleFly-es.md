# UO.ToggleFly

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicitudes para cambiar el vuelo de su propio Gargoyle: de tierra a vuelo, de vuelo a tierra. Esta es una acción y UO.Flying() solo verifica el estado. El comando será útil ante una ruta que requiera un determinado modo.

## Sintaxis exacta

```text
UO.ToggleFly() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Esto no es TRUE/FALSE ni una confirmación del servidor. Verifique el resultado real usando UO.Flying() después de procesar la respuesta del servidor.

## Comportamiento

- La única forma es UO.ToggleFly(), sin ID, coordenadas y parámetro TRUE/FALSE. Se relaciona con tu personaje; el vuelo de otro mobile no se puede cambiar.
- Envía la solicitud 0xBF con el subcomando 0x0032. La llamada en sí no verifica la raza, la versión del protocolo, los permisos del servidor o el modo actual; elígelo para tu propio Gargoyle en un servidor con soporte de vuelo.
- El servidor puede fallar y la actualización del estado llega más tarde. No llame a ToggleFly en un bucle de espera: volver a llamar puede cancelar el cambio anterior. Envíe una solicitud y lea Flying hasta que se agote el tiempo de espera.
- La altura de Z y la señal de vuelo son datos diferentes. UO.Flying() devuelve Integer 1/TRUE o 0/FALSE; FALSE también es posible si no hay ningún carácter o el protocolo antiguo.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteClientApiCompatibility

Sucursal togglefly llama a bridge.ToggleFly.

Devuelve Unit inmediatamente sin esperar la confirmación del modo.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. ToggleFly

A través de Invoke envía la transmisión del juego.

No asigna localmente el nuevo indicador Flying.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `ToggleFly`.

#### 3. Send_ToggleGargoyleFlying

Genera el paquete 0xBF / 0x0032.

La aceptación y el nuevo estado los determina el servidor; API no devuelve un acuse de recibo.

Исходник проекта: `src/ClassicUO.Client/Network/OutgoingPackets.cs`; функция `Send_ToggleGargoyleFlying`.

EnsureFlight a continuación se muestra la función completa BASIC: verifica el modo inicial, envía un comando y espera el estado por un tiempo limitado.


## Ejemplos

### Habilite el vuelo si es necesario y verifique el resultado.

```vb
SUB Main()
    # timeoutMs = 2000; poll interval = 50 ms; at most one toggle request.
    IF EnsureFlight(2000) THEN
        UO.Print("Flight confirmed; ready for the next stage")
    ELSE
        UO.Print("Flight not confirmed; route was not started")
    END IF
END SUB

FUNCTION EnsureFlight(timeoutMs)
    IF NOT UO.Connected() OrElse UO.Dead() THEN
        RETURN FALSE
    END IF
    IF UO.Flying() THEN
        RETURN TRUE
    END IF
    UO.ToggleFly()
    VAR waited = 0
    WHILE waited < timeoutMs
        IF NOT UO.Connected() THEN
            RETURN FALSE
        END IF
        IF UO.Flying() THEN
            RETURN TRUE
        END IF
        WAIT(50)
        waited += 50
    WEND
    RETURN UO.Flying()
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- El ejemplo está destinado a su Gargoyle en un servidor de soporte de vuelo. EnsureFlight(timeoutMs) devuelve 1/TRUE si se observa vuelo; en caso contrario, 0/FALSE. 2000: límite de espera en milisegundos; comprueba cada ms 50. Si ya está volando, no se llama a ToggleFly. Se envía como máximo una solicitud y luego se verifica el estado de la respuesta. La pausa del script/el retraso del programador pueden aumentar el tiempo real.

### Solicitar embarque sólo durante el vuelo

```vb
SUB Main()
    # No cambiamos el modo si el vuelo ya está apagado o falta el personaje.
    IF UO.Connected() AndAlso UO.Flying() THEN
        UO.ToggleFly()
        VAR checks = 0
        WHILE UO.Connected() AndAlso UO.Flying() AndAlso checks < 40
            WAIT(50)
            checks += 1
        WEND
        IF UO.Connected() AndAlso NOT UO.Flying() THEN
            UO.Print("Landing state observed")
        ELSE
            UO.Print("Landing not confirmed")
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Hasta que 40 espere 50 ms, solo una solicitud. La verificación Connected impide que la parada sea aceptada como un aterrizaje exitoso. Pausar el guión puede aumentar el tiempo real.

### Comando de cambio manual para tecla de acceso rápido

```vb
SUB Main()
    # Consciente toggle: el estado cambia en sentido contrario.
    IF UO.Connected() AndAlso NOT UO.Dead() THEN
        UO.ToggleFly()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Asigne Main a una clave para una solicitud de cambio. Esto no es EnsureFlight: presionar nuevamente durante el vuelo solicita aterrizaje. Una repetición de clave o dos scripts paralelos pueden enviar múltiples solicitudes; aquí no hay ningún limitador instalado.

---

[ru](API-UO-ToggleFly) · [en](API-UO-ToggleFly-en) · [uk](API-UO-ToggleFly-uk) · [de](API-UO-ToggleFly-de) · [fr](API-UO-ToggleFly-fr) · [it](API-UO-ToggleFly-it) · [es](API-UO-ToggleFly-es) · [zh-tw](API-UO-ToggleFly-zh-tw) · [ja](API-UO-ToggleFly-ja) · [ko](API-UO-ToggleFly-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
