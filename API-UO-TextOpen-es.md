# UO.TextOpen

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Abre una ventana de texto local.

## Sintaxis exacta

```text
UO.TextOpen() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Guarda _textWindowOpen=true y llama a YokoTextWindowGump.Show con el _textWindow actual. El búfer no se borra; La reapertura muestra las filas acumuladas.
- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. TextOpen

Abre una ventana de texto local.

Guarda _textWindowOpen=true y llama a YokoTextWindowGump.Show con el _textWindow actual. El búfer no se borra; La reapertura muestra las filas acumuladas.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `TextOpen`.

#### 2. TextOpen

Guarda _textWindowOpen=true y llama a YokoTextWindowGump.Show con el _textWindow actual. El búfer no se borra; La reapertura muestra las filas acumuladas.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `TextOpen`.

La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Abre una ventana de texto local.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Abre una ventana de texto local.

    # Abre una ventana de texto local.
    UO.TextOpen()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Abre una ventana de texto local.

### Opción explícita

```vb
# Opción explícita
#
# Abre una ventana de texto local.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Guarda _textWindowOpen=true y llama a YokoTextWindowGump.Show con el _textWindow actual. búfer
    # no limpiado; La reapertura muestra las filas acumuladas.

    # Guarda _textWindowOpen=true y llama a YokoTextWindowGump.Show con el _textWindow actual. El búfer no se borra; La reapertura muestra las filas acumuladas.
    UO.TextPrint("Example")
    UO.TextOpen()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Guarda _textWindowOpen=true y llama a YokoTextWindowGump.Show con el _textWindow actual. El búfer no se borra; La reapertura muestra las filas acumuladas.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Abre una ventana de texto local.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # La acción es interfaz/búfer local; mensaje de red y servidor
    # sin confirmación.

    # La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.
    UO.TextOpen()
    UO.Wait(500)
    UO.TextClose()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

---

[ru](API-UO-TextOpen) · [en](API-UO-TextOpen-en) · [uk](API-UO-TextOpen-uk) · [de](API-UO-TextOpen-de) · [fr](API-UO-TextOpen-fr) · [it](API-UO-TextOpen-it) · [es](API-UO-TextOpen-es) · [zh-tw](API-UO-TextOpen-zh-tw) · [ja](API-UO-TextOpen-ja) · [ko](API-UO-TextOpen-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
