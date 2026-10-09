# UO.Mount

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicitudes para montar el montaje/artículo seleccionado.

## Sintaxis exacta

```text
UO.Mount() -> Unit
UO.Mount(mount:Any) -> Unit
```

## Parámetros

- `mount` — Objetivos serial opcionales. Sin argumento, se toma LastTarget. Este es ID, no graphic/type. Se debe cargar un mobile activo y ubicarlo a no más de una celda; el artículo debe estar en el inventario del personaje (por ejemplo, ethereal mount). Un elemento arbitrario del inventario no se puede montar: el servidor decide.

## Devuelve

Unit: no hay valor de retorno. Llame como una línea separada, no compare el resultado con 1/TRUE. Verifique la capa 25 después de que el servidor responda.

## Comportamiento

- El comando envía una solicitud para utilizar el objeto de protocolo UO (0x06), sin emulación de mouse. Omite el controlador de interfaz común double-click: en war mode la solicitud no se reemplaza por un ataque.
- El estado de la montura se lee desde la capa 25. Cambia después de los datos del servidor; regresar del comando no confirma la finalización del aterrizaje/desmontaje.
- Las solicitudes mount/dismount repetidas se fusionan temporalmente: hasta que la capa cambia, el carácter cambia o los segundos de 5 caducan, no se envía una nueva solicitud. Esto protege contra la duplicación entre scripts.
- Si el personaje está ausente, fuera del juego o por un personaje muerto, la solicitud no se envía. Las reglas finales de propiedad, disponibilidad y asientos las determina el servidor.
- Si el personaje ya está montado, el objetivo es 0/self, destruido, muerto o no disponible en las condiciones especificadas, la solicitud no se envía. El objeto en el suelo es rechazado.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteLegacyManualAlias

La rama Mount llama al método dedicado bridge.Mount.

El UseObject/GameActions.DoubleClick común no se utiliza.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Mount

Transfiere una solicitud de transmisión de juego al BasicMountController general.

El controlador busca el jugador, la capa, el objetivo y la solicitud anterior pendiente.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Mount`.

#### 3. Request

Para una solicitud válida, recuerda el carácter/capa actual y la hora.

Pasa serial a Send_DoubleClick: el nombre de la función del paquete 0x06. La capa en sí no cambia.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/BasicMountController.cs`; функция `Request`.

El siguiente ejemplo de espera tiene un tiempo limitado y prueba un estado observable; el servidor puede fallar.


## Ejemplos

### Aterrizando en lasttarget sin parámetros

```vb
# Aterrizando en lasttarget sin parámetros
#
# Solicitudes para montar el montaje/artículo seleccionado.
#
# Unit: no hay valor de retorno. Llame en una línea separada, no compare el resultado con
# 1/TRUE. Verifique la capa 25 después de que el servidor responda.

SUB Main()
    # Sin argumentos: se utiliza LastTarget. Print no confirma el consentimiento del servidor.

    # Primero, selecciona tu montura como el juego target.
    IF lasttarget = 0 THEN
        UO.Print("Mount target not selected")
        RETURN
    END IF
    UO.Mount()
    UO.Print("Mount request processed locally")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sin argumentos: se utiliza LastTarget. Print no confirma el consentimiento del servidor.

### Pase ID explícito y verifique la capa

```vb
# Pase ID explícito y verifique la capa
#
# Solicitudes para montar el montaje/artículo seleccionado.
#
# Unit: no hay valor de retorno. Llame en una línea separada, no compare el resultado con
# 1/TRUE. Verifique la capa 25 después de que el servidor responda.

SUB Main()
    # mount=target, el número 25 se refiere a la propia capa de carácter. Si ya viaja, nueva solicitud
    # no es necesario.

    VAR target = lasttarget
    IF target = 0 THEN
        RETURN
    END IF
    IF UO.ObjAtLayer(25) = 0 THEN
        UO.Mount(target)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- mount=target, el número 25 se refiere a la propia capa de carácter. Si ya viaja, no se requiere una nueva solicitud.

### Función completa con espera limitada

```vb
# Función completa con espera limitada
#
# Solicitudes para montar el montaje/artículo seleccionado.
#
# Unit: no hay valor de retorno. Llame en una línea separada, no compare el resultado con
# 1/TRUE. Verifique la capa 25 después de que el servidor responda.

SUB Main()
    # Objetivos target - ID. Una solicitud, luego espere hasta 20 para 50 ms. TRUE/FALSE devuelve nuestro
    # helper, UO.Mount en sí devuelve Unit.
    # FALSE significa que la capa no apareció dentro de este período; Aún es posible una respuesta tardía del servidor.

    VAR mounted = TryMount(lasttarget)
    UO.Print("Mounted within one second: " + CStr(mounted))
END SUB

FUNCTION TryMount(target)
    IF UO.ObjAtLayer(25) <> 0 THEN
        RETURN TRUE
    END IF
    IF target = 0 THEN
        RETURN FALSE
    END IF
    UO.Mount(target)
    VAR attempts = 0
    WHILE attempts < 20
        IF UO.ObjAtLayer(25) <> 0 THEN
            RETURN TRUE
        END IF
        WAIT(50)
        attempts = attempts + 1
    WEND
    RETURN FALSE
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- Objetivos target - ID. Una solicitud, luego espere hasta 20 para 50 ms. TRUE/FALSE devuelve nuestro helper, el propio UO.Mount devuelve Unit.
- FALSE significa que la capa no apareció dentro de este período; Aún es posible una respuesta tardía del servidor.

---

[ru](API-UO-Mount) · [en](API-UO-Mount-en) · [uk](API-UO-Mount-uk) · [de](API-UO-Mount-de) · [fr](API-UO-Mount-fr) · [it](API-UO-Mount-it) · [es](API-UO-Mount-es) · [zh-tw](API-UO-Mount-zh-tw) · [ja](API-UO-Mount-ja) · [ko](API-UO-Mount-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
