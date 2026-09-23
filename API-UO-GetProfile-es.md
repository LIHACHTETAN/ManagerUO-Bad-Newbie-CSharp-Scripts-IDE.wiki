# UO.GetProfile

**ClassicUO / Basic IDE**

[Home](Home) · [API](Runtime-API-Alphabetical-Index) · [Commands](Runtime-API-Alphabetical-Index)

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee la descripción pública del personaje enviada para Profile, útil para notas/búsqueda de texto; no es el perfil de configuración del gestor.

## Sintaxis exacta

```text
UO.GetProfile(serial:Any) -> String
```

## Parámetros

- `serial` — Serial del personaje: número, cadena 0x o "self"/"lasttarget". No tipo de cuerpo, archivo ni perfil del gestor.

## Devuelve

String: cuerpo sin cabecera/pie. Vacío es válido y también vuelve tras 3 segundos sin respuesta. No Boolean. Cada llamada envía una solicitud; el texto guardado, incluido borrador, vuelve inmediatamente sin garantía de actualidad.

## Comportamiento

- Texto y borrador permanecen en la sesión al cerrar gráficos sin publicar; reabrir restaura Profile. Cerrar explícitamente el propio Profile envía cambios una vez, nunca los ajenos. Una respuesta nueva sustituye datos; desconexión los borra. GetProfile no edita.

### Funciones internas: de la llamada al resultado

SessionCharacterPanels valida paquetes completos y guarda datos en el hilo de sesión. El bridge lee sin gráficos. GetProfile envía 0xB8 y espera hasta 3 segundos cada 25 ms. Track cambia un marcador aparte. ProfileGump/QuestArrowGump muestran los datos; flechas excluidas de GetGumpsCount.

#### 1. GetProfile

Lee la descripción pública del personaje enviada para Profile, útil para notas/búsqueda de texto; no es el perfil de configuración del gestor.

String: cuerpo sin cabecera/pie. Vacío es válido y también vuelve tras 3 segundos sin respuesta. No Boolean. Cada llamada envía una solicitud; el texto guardado, incluido borrador, vuelve inmediatamente sin garantía de actualidad.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetProfile`.

#### 2. SessionCharacterPanels

Texto y borrador permanecen en la sesión al cerrar gráficos sin publicar; reabrir restaura Profile. Cerrar explícitamente el propio Profile envía cambios una vez, nunca los ajenos. Una respuesta nueva sustituye datos; desconexión los borra. GetProfile no edita.

SessionCharacterPanels valida paquetes completos y guarda datos en el hilo de sesión. El bridge lee sin gráficos. GetProfile envía 0xB8 y espera hasta 3 segundos cada 25 ms. Track cambia un marcador aparte. ProfileGump/QuestArrowGump muestran los datos; flechas excluidas de GetGumpsCount.

Código del proyecto: `src/ClassicUO.Client/Game/Managers/SessionCharacterPanels.cs`; función `SessionCharacterPanels`.

String: cuerpo sin cabecera/pie. Vacío es válido y también vuelve tras 3 segundos sin respuesta. No Boolean. Cada llamada envía una solicitud; el texto guardado, incluido borrador, vuelve inmediatamente sin garantía de actualidad.


## Ejemplos

### Uso directo

```vb
# Uso directo
#
# Lee la descripción pública del personaje enviada para Profile, útil para notas/búsqueda de
# texto; no es el perfil de configuración del gestor.
#
# String: cuerpo sin cabecera/pie. Vacío es válido y también vuelve tras 3 segundos sin
# respuesta. No Boolean. Cada llamada envía una solicitud; el texto guardado, incluido borrador,
# vuelve inmediatamente sin garantía de actualidad.

SUB Main()
    # "self" lee el texto público propio, no ajustes; respuesta o copia guardada.

    VAR note = UO.GetProfile("self")
    IF note <> "" THEN
        UO.Print(note)
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- "self" lee el texto público propio, no ajustes; respuesta o copia guardada.

### Condición de juego

```vb
# Condición de juego
#
# Lee la descripción pública del personaje enviada para Profile, útil para notas/búsqueda de
# texto; no es el perfil de configuración del gestor.
#
# String: cuerpo sin cabecera/pie. Vacío es válido y también vuelve tras 3 segundos sin
# respuesta. No Boolean. Cada llamada envía una solicitud; el texto guardado, incluido borrador,
# vuelve inmediatamente sin garantía de actualidad.

SUB Main()
    # Comprueba lasttarget y "Healer" distinguiendo mayúsculas. AddObject guarda el serial como
    # healerNote. Texto libre no prueba la profesión NPC.

    IF NOT UO.Exists("lasttarget") THEN
        RETURN
    END IF
    VAR note = UO.GetProfile("lasttarget")
    IF InStr(note, "Healer") > 0 THEN
        UO.AddObject("healerNote", "lasttarget")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Comprueba lasttarget y "Healer" distinguiendo mayúsculas. AddObject guarda el serial como healerNote. Texto libre no prueba la profesión NPC.

### Función auxiliar completa

```vb
# Función auxiliar completa
#
# Lee la descripción pública del personaje enviada para Profile, útil para notas/búsqueda de
# texto; no es el perfil de configuración del gestor.
#
# String: cuerpo sin cabecera/pie. Vacío es válido y también vuelve tras 3 segundos sin
# respuesta. No Boolean. Cada llamada envía una solicitud; el texto guardado, incluido borrador,
# vuelve inmediatamente sin garantía de actualidad.

SUB Main()
    # HasPublicNote verifica existencia y subcadena, devuelve true/false. "Guild" es ejemplo; vacío
    # no prueba ausencia de nota en el servidor.

    IF HasPublicNote("lasttarget", "Guild") THEN
        UO.AddObject("guildNote", "lasttarget")
    END IF
END SUB

FUNCTION HasPublicNote(serial, phrase)
    IF NOT UO.Exists(serial) THEN
        RETURN FALSE
    END IF
    RETURN InStr(UO.GetProfile(serial), phrase) > 0
END FUNCTION
```

**Explicación de los parámetros y la ejecución:**

- HasPublicNote verifica existencia y subcadena, devuelve true/false. "Guild" es ejemplo; vacío no prueba ausencia de nota en el servidor.

[Русский](API-UO-GetProfile) · [English](API-UO-GetProfile-en) · [Українська](API-UO-GetProfile-uk) · [Deutsch](API-UO-GetProfile-de) · [Français](API-UO-GetProfile-fr) · [Italiano](API-UO-GetProfile-it) · [Español](API-UO-GetProfile-es) · [繁體中文](API-UO-GetProfile-zh-tw) · [日本語](API-UO-GetProfile-ja) · [한국어](API-UO-GetProfile-ko)
