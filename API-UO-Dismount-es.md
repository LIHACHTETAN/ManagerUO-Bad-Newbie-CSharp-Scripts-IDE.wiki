# UO.Dismount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita desmontar si el personaje está actualmente montado.

## Sintaxis exacta

```text
UO.Dismount() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno. Llame como una línea separada, no compare el resultado con 1/TRUE. Verifique la capa 25 después de que el servidor responda.

## Comportamiento

- El comando envía una solicitud para utilizar el objeto de protocolo UO (0x06), sin emulación de mouse. Omite el controlador de interfaz común double-click: en war mode la solicitud no se reemplaza por un ataque.
- El estado de la montura se lee desde la capa 25. Cambia después de los datos del servidor; regresar del comando no confirma la finalización del aterrizaje/desmontaje.
- Las solicitudes mount/dismount repetidas se fusionan temporalmente: hasta que la capa cambia, el carácter cambia o los segundos de 5 caducan, no se envía una nueva solicitud. Esto protege contra la duplicación entre scripts.
- Si el personaje está ausente, fuera del juego o por un personaje muerto, la solicitud no se envía. Las reglas finales de propiedad, disponibilidad y asientos las determina el servidor.
- Si la capa 25 está vacía, no hay consulta y paperdoll no se abre. Utility boat item con graphic 0x3E96 no cuenta como montura normal para este equipo.
- UO.Exec("dismount") llama al mismo controlador y utiliza la misma protección de reproducción. No puede pasar parámetros en la línea dismount: un argumento adicional provoca un error y no envía la solicitud.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteLegacyManualAlias

La rama Dismount llama al método dedicado bridge.Dismount.

El UseObject/GameActions.DoubleClick común no se utiliza.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Dismount

Transfiere una solicitud de transmisión de juego al BasicMountController general.

El controlador busca el jugador, la capa, el objetivo y la solicitud anterior pendiente.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Dismount`.

#### 3. Request

Para una solicitud válida, recuerda el carácter/capa actual y la hora.

Pasa serial a Send_DoubleClick: el nombre de la función del paquete 0x06. La capa en sí no cambia.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicMountController.cs`; функция `Request`.

El siguiente ejemplo de espera tiene un tiempo limitado y prueba un estado observable; el servidor puede fallar.


## Ejemplos

### Solicitar desmontaje

```vb
# Solicitar desmontaje
#
# Solicita desmontar si el personaje está actualmente montado.
#
# Unit: no hay valor de retorno. Llame como una línea separada, no compare el resultado con
# 1/TRUE. Verifique la capa 25 después de que el servidor responda.

SUB Main()
    # No hay parámetros. Tampoco hay valor de retorno.

    # Si la capa 25 está vacía, el comando no envía nada.
    UO.Dismount()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay parámetros. Tampoco hay valor de retorno.

### Verifique la disponibilidad del artículo de montaje antes de realizar la solicitud.

```vb
# Verifique la disponibilidad del artículo de montaje antes de realizar la solicitud.
#
# Solicita desmontar si el personaje está actualmente montado.
#
# Unit: no hay valor de retorno. Llame como una línea separada, no compare el resultado con
# 1/TRUE. Verifique la capa 25 después de que el servidor responda.

SUB Main()
    # ridden: ID del elemento de capa, no el destino para volver a llamar a Mount. Dismount no
    # acepta argumentos.

    # ridden: ID del elemento de capa, no el destino para volver a llamar a Mount. Dismount no acepta argumentos.
    VAR ridden = UO.ObjAtLayer(25)
    IF ridden = 0 THEN
        UO.Print("No loaded mount layer")
        RETURN
    END IF
    UO.Print("Mounted item ID: " + CStr(ridden))
    UO.Dismount()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- ridden: ID del elemento de capa, no el destino para volver a llamar a Mount. Dismount no acepta argumentos.

### Función de espera de capa vacía completa

```vb
# Función de espera de capa vacía completa
#
# Solicita desmontar si el personaje está actualmente montado.
#
# Unit: no hay valor de retorno. Llame como una línea separada, no compare el resultado con
# 1/TRUE. Verifique la capa 25 después de que el servidor responda.

SUB Main()
    # Helper devuelve TRUE si la capa ya está vacía o quedó vacía según lo esperado. No envía más de
    # una solicitud.
    # Esta es una verificación del estado del cliente después de la respuesta del servidor, no del
    # valor de retorno de UO.Dismount.

    # Helper devuelve TRUE si la capa ya está vacía o quedó vacía según lo esperado. No envía más de una solicitud.
    VAR dismounted = TryDismount()
    UO.Print("Mount layer empty: " + CStr(dismounted))
END SUB

FUNCTION TryDismount()
    IF UO.ObjAtLayer(25) = 0 THEN
        RETURN TRUE
    END IF
    UO.Dismount()
    VAR attempts = 0
    WHILE attempts < 20
        IF UO.ObjAtLayer(25) = 0 THEN
            RETURN TRUE
        END IF
        WAIT(50)
        attempts = attempts + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- Helper devuelve TRUE si la capa ya está vacía o quedó vacía según lo esperado. No envía más de una solicitud.
- Esta es una verificación del estado del cliente después de la respuesta del servidor, no del valor de retorno de UO.Dismount.

---

[ru](API-UO-Dismount) · [en](API-UO-Dismount-en) · [uk](API-UO-Dismount-uk) · [de](API-UO-Dismount-de) · [fr](API-UO-Dismount-fr) · [it](API-UO-Dismount-it) · [es](API-UO-Dismount-es) · [zh-tw](API-UO-Dismount-zh-tw) · [ja](API-UO-Dismount-ja) · [ko](API-UO-Dismount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
