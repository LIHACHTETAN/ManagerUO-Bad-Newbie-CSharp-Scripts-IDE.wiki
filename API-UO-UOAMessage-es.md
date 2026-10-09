# UO.UOAMessage

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Imprime un mensaje local a ClassicUO con hue configurado en UO.FontColor. Adecuado para notificaciones de script sobre inventario, estado de ruta o finalización de etapa.

## Sintaxis exacta

```text
UO.UOAMessage(text:Any) -> Unit
```

## Parámetros

- `text` — Texto obligatorio; Any se convierte en una cadena. Para un mensaje compuesto, utilice las líneas y CStr(number). No hay opciones de destino o canal de red; una línea vacía no indica el éxito de la operación.

## Devuelve

Unit: no devuelve texto, índice de registro ni TRUE/FALSE. La llamada realiza una salida local; No se devuelve ninguna confirmación de visualización.

## Comportamiento

- Utiliza state.FontColor del actual runtime, originalmente 0x03B2. La grabación pasa por el área inferior de mensajes y el registro del cliente, así como por la salida IDE.
- No envía voz al servidor, no genera una ventana emergente, no envía un mensaje a otro jugador. El UO.Print normal tiene su propio color.
- Para el color de un mensaje sin cambiar state.FontColor, puede usar UO.Print(text,color).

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

[ru](API-UO-UOAMessage) · [en](API-UO-UOAMessage-en) · [uk](API-UO-UOAMessage-uk) · [de](API-UO-UOAMessage-de) · [fr](API-UO-UOAMessage-fr) · [it](API-UO-UOAMessage-it) · [es](API-UO-UOAMessage-es) · [zh-tw](API-UO-UOAMessage-zh-tw) · [ja](API-UO-UOAMessage-ja) · [ko](API-UO-UOAMessage-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
