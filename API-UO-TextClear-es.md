# UO.TextClear

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Borra el búfer de la ventana de texto local.

## Sintaxis exacta

```text
UO.TextClear() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Limpia _textWindow; si la ventana estaba abierta, la vuelve a mostrar con una lista vacía. Una ventana cerrada permanece cerrada. El registro del cliente no se borra.
- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. TextClear

Borra el búfer de la ventana de texto local.

Limpia _textWindow; si la ventana estaba abierta, la vuelve a mostrar con una lista vacía. Una ventana cerrada permanece cerrada. El registro del cliente no se borra.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `TextClear`.

#### 2. TextClear

Limpia _textWindow; si la ventana estaba abierta, la vuelve a mostrar con una lista vacía. Una ventana cerrada permanece cerrada. El registro del cliente no se borra.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `TextClear`.

La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Borra el búfer de la ventana de texto local.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Borra el búfer de la ventana de texto local.

    # Borra el búfer de la ventana de texto local.
    UO.TextClear()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Borra el búfer de la ventana de texto local.

### Opción explícita

```vb
# Opción explícita
#
# Borra el búfer de la ventana de texto local.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Limpia _textWindow; si la ventana estaba abierta, la vuelve a mostrar con una lista vacía. Cerrado
    # la ventana permanece cerrada. El registro del cliente no se borra.

    # Limpia _textWindow; si la ventana estaba abierta, la vuelve a mostrar con una lista vacía. Una ventana cerrada permanece cerrada. El registro del cliente no se borra.
    UO.TextPrint("Old line")
    UO.TextClear()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Limpia _textWindow; si la ventana estaba abierta, la vuelve a mostrar con una lista vacía. Una ventana cerrada permanece cerrada. El registro del cliente no se borra.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Borra el búfer de la ventana de texto local.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # La acción es interfaz/búfer local; mensaje de red y servidor
    # sin confirmación.

    # La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.
    UO.TextClose()
    UO.TextClear()
    UO.TextOpen()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

---

[ru](API-UO-TextClear) · [en](API-UO-TextClear-en) · [uk](API-UO-TextClear-uk) · [de](API-UO-TextClear-de) · [fr](API-UO-TextClear-fr) · [it](API-UO-TextClear-it) · [es](API-UO-TextClear-es) · [zh-tw](API-UO-TextClear-zh-tw) · [ja](API-UO-TextClear-ja) · [ko](API-UO-TextClear-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
