# UO.FontColor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Establece hue del UO.UOAMessage local posterior de este script. No cambia el color del discurso del personaje, el tema normal de UO.Print, InfoFindList o IDE.

## Sintaxis exacta

```text
UO.FontColor(color:Any) -> Unit
```

## Parámetros

- `color` — Índice numérico obligatorio hue 0..65535, por ejemplo 0x0044. Este no es RGB. Integer se almacena en el interior y cuando la salida se convierte a ushort; -1 NO significa restablecer y se convierte en 65535. El valor inicial del nuevo runtime es 0x03B2. No hay forma sin argumento.

## Devuelve

Unit: sin resultado, color antiguo o señal de éxito. Para revertir su configuración más adelante, almacene el hue seleccionado en una variable de secuencia de comandos.

## Comportamiento

- Modifica únicamente state.FontColor, no imprime mensaje ni envía paquete de red.
- Válido hasta el próximo FontColor en el mismo runtime. Otro guión independiente tiene su propio estado. UO.Print(text,color) establece el color directamente y no lee FontColor.

### Funciones internas: secuencia de ejecución

La implementación de este motor se describe a continuación. Los nombres de los métodos internos no son comandos BASIC adicionales.

#### 1. ExecuteLegacyManualAlias

FontColor almacena el valor numérico en state.FontColor; UOAMessage lo lee y pasa el texto a bridge.Print.

La configuración pertenece al runtime actual; el resultado de ambos comandos Unit.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. Print

La sobrecarga Print(color,msg) trae el color a 16-bit hue.

Esta es la salida local del cliente, no el discurso del servidor del personaje.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `Print`.

#### 3. PrintClientMessage

Transmite el texto a la línea inferior/registro estándar y duplica el mensaje a la salida IDE.

La presencia de una entrada en IDE no verifica por sí sola el color de reproducción real.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PrintClientMessage`.

Para un mensaje sin cambiar de estado, puede utilizar UO.Print(text,color).


## Ejemplos

### Alerta de acciones destacadas

```vb
SUB Main()
    # Hue es utilizado por el siguiente UOAMessage solo en este script.
    UO.FontColor(0x0021)
    VAR first = UO.FindList("0x0EED", "backpack")
    IF first = "" THEN
        UO.UOAMessage("No gold in the loaded backpack")
    ELSE
        UO.UOAMessage("Gold units: " + CStr(UO.FindFullQuantity()))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x0021 — índice hue; el tono final depende de los archivos hues del cliente. El mensaje es visible localmente; no lo dice el personaje.

### Procedimiento general de notificación de colores.

```vb
SUB Main()
    Notice("Supplies checked", 0x0044)
    Notice("Restock needed", 0x0021)
END SUB

SUB Notice(text, hue)
    # hue - índice de color, text - mensaje local, no voz en el servidor.
    UO.FontColor(hue)
    UO.UOAMessage(text)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Full Notice acepta texto y hue. El último hue instalado queda para el próximo UOAMessage de este runtime. No hay ningún FontColor() integrado para leer aquí.

### Volver a un color base conocido

```vb
SUB Main()
    VAR baseHue = 0x03B2
    TRY
        UO.FontColor(0x0021)
        UO.UOAMessage("Check the route before moving")
    FINALLY
        # Esta es una configuración base determinada, no una lectura del color anterior.
        UO.FontColor(baseHue)
    END TRY
    UO.UOAMessage("Ready")
    UO.Print("Regular Print keeps its own color")
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 0x03B2 es el valor inicial de FontColor del nuevo runtime. Finally devuelve exactamente la base seleccionada en caso de finalización normal/error manejado; no restaura el valor anterior desconocido.

---

[ru](API-UO-FontColor) · [en](API-UO-FontColor-en) · [uk](API-UO-FontColor-uk) · [de](API-UO-FontColor-de) · [fr](API-UO-FontColor-fr) · [it](API-UO-FontColor-it) · [es](API-UO-FontColor-es) · [zh-tw](API-UO-FontColor-zh-tw) · [ja](API-UO-FontColor-ja) · [ko](API-UO-FontColor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
