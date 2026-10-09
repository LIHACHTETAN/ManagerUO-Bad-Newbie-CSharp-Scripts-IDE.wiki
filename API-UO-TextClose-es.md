# UO.TextClose

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cierra la ventana de texto local, guardando el búfer.

## Sintaxis exacta

```text
UO.TextClose() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Especifica _textWindowOpen=false y Dispose de un YokoTextWindowGump existente. La lista _textWindow no se borra; TextOpen volverá a mostrar sus líneas.
- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. TextClose

Cierra la ventana de texto local, guardando el búfer.

Especifica _textWindowOpen=false y Dispose de un YokoTextWindowGump existente. La lista _textWindow no se borra; TextOpen volverá a mostrar sus líneas.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `TextClose`.

#### 2. TextClose

Especifica _textWindowOpen=false y Dispose de un YokoTextWindowGump existente. La lista _textWindow no se borra; TextOpen volverá a mostrar sus líneas.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `TextClose`.

La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Cierra la ventana de texto local, guardando el búfer.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Cierra la ventana de texto local, guardando el búfer.

    # Cierra la ventana de texto local, guardando el búfer.
    UO.TextClose()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Cierra la ventana de texto local, guardando el búfer.

### Opción explícita

```vb
# Opción explícita
#
# Cierra la ventana de texto local, guardando el búfer.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Especifica _textWindowOpen=false y Dispose de un YokoTextWindowGump existente. Lista _textWindow no
    # despejado; TextOpen volverá a mostrar sus líneas.

    # Especifica _textWindowOpen=false y Dispose de un YokoTextWindowGump existente. La lista _textWindow no se borra; TextOpen volverá a mostrar sus líneas.
    UO.TextPrint("Retained line")
    UO.TextClose()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Especifica _textWindowOpen=false y Dispose de un YokoTextWindowGump existente. La lista _textWindow no se borra; TextOpen volverá a mostrar sus líneas.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Cierra la ventana de texto local, guardando el búfer.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # La acción es interfaz/búfer local; mensaje de red y servidor
    # sin confirmación.

    # La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.
    UO.TextPrint("Retained line")
    UO.TextClose()
    UO.Wait(250)
    UO.TextOpen()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

---

[ru](API-UO-TextClose) · [en](API-UO-TextClose-en) · [uk](API-UO-TextClose-uk) · [de](API-UO-TextClose-de) · [fr](API-UO-TextClose-fr) · [it](API-UO-TextClose-it) · [es](API-UO-TextClose-es) · [zh-tw](API-UO-TextClose-zh-tw) · [ja](API-UO-TextClose-ja) · [ko](API-UO-TextClose-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
