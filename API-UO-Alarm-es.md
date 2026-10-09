# UO.Alarm

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Imprime la palabra Alarm en el syslog local ClassicUO. Úselo como nota sobre la ocurrencia de una condición en el script.

## Sintaxis exacta

```text
UO.Alarm() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Ejecutar en una línea separada. Esto no es Boolean ni una confirmación de que el usuario vio el mensaje.

## Comportamiento

- Sólo se registra el formulario UO.Alarm() sin parámetros. Para su propio texto, utilice UO.Print(text).
- El comando no reproduce ningún sonido, no muestra ningún icono ni activa una ventana. El mensaje sigue siendo local: no se envía al chat del juego.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteClientApiCompatibility

Selecciona alarm y llama a SystemMessage("Alarm").

SystemMessage envía una cadena al cliente bridge y devuelve Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

Verifique la sintaxis de registro disponible: el controlador interno puede leer el argumento, pero el formulario Alarm(text) no está registrado y no se puede llamar.


## Ejemplos

### Márcalo en el diario.

```vb
# Márcalo en el diario.
#
# Imprime la palabra Alarm en el syslog local ClassicUO. Úselo como nota sobre la ocurrencia de
# una condición en el script.
#
# Unit: sin valor. Ejecutar en una línea separada. Esto no es Boolean ni una confirmación de que
# el usuario vio el mensaje.

SUB Main()
    # No hay parámetros; La palabra Alarm aparece en el registro del sistema.

    # No hay parámetros; La palabra Alarm aparece en el registro del sistema.
    UO.Alarm()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay parámetros; La palabra Alarm aparece en el registro del sistema.

### Advertir cuando la salud es baja

```vb
# Advertir cuando la salud es baja
#
# Imprime la palabra Alarm en el syslog local ClassicUO. Úselo como nota sobre la ocurrencia de
# una condición en el script.
#
# Unit: sin valor. Ejecutar en una línea separada. Esto no es Boolean ni una confirmación de que
# el usuario vio el mensaje.

SUB Main()
    # Alarm no tiene un parámetro de texto. Life devuelve el número HP; Print agrega una descripción
    # clara del motivo.

    # Comparamos la salud actual del personaje con el umbral 30 HP.
    IF UO.Life() < 30 THEN
        UO.Alarm()
        UO.Print("Health is below 30")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Alarm no tiene un parámetro de texto. Life devuelve el número HP; Print agrega una descripción clara del motivo.

### Marcar resultado de búsqueda

```vb
# Marcar resultado de búsqueda
#
# Imprime la palabra Alarm en el syslog local ClassicUO. Úselo como nota sobre la ocurrencia de
# una condición en el script.
#
# Unit: sin valor. Ejecutar en una línea separada. Esto no es Boolean ni una confirmación de que
# el usuario vio el mensaje.

SUB Main()
    # 0x0EED - tipo dorado, -1 - cualquier color, backpack - mochila. Alarm se llama solo cuando se
    # encuentra serial; No pongas esa llamada en un bucle sin demora.

    # 0x0EED - tipo dorado, -1 - cualquier color, backpack - mochila. Alarm se llama solo cuando se encuentra serial; No pongas esa llamada en un bucle sin demora.
    VAR item = UO.FindType(0x0EED, -1, "backpack")
    IF item <> "" THEN
        UO.Alarm()
        UO.Print("Gold stack found: " + CStr(item))
    ELSE
        UO.Print("No gold stack in the loaded backpack")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x0EED - tipo dorado, -1 - cualquier color, backpack - mochila. Alarm se llama solo cuando se encuentra serial; No pongas esa llamada en un bucle sin demora.

---

[ru](API-UO-Alarm) · [en](API-UO-Alarm-en) · [uk](API-UO-Alarm-uk) · [de](API-UO-Alarm-de) · [fr](API-UO-Alarm-fr) · [it](API-UO-Alarm-it) · [es](API-UO-Alarm-es) · [zh-tw](API-UO-Alarm-zh-tw) · [ja](API-UO-Alarm-ja) · [ko](API-UO-Alarm-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
