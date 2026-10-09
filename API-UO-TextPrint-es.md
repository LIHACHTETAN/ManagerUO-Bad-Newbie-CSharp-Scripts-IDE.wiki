# UO.TextPrint

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Agrega una línea a una ventana de texto local y la abre.

## Sintaxis exacta

```text
UO.TextPrint(text:String) -> Unit
```

## Parámetros

- `text` — Envíe mensajes de texto a través de ToString; guardado como transmitido.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Cuando el límite es MaxTextWindowLines=2000, elimina líneas antiguas, luego agrega text o una línea vacía, establece _textWindowOpen=true y muestra la ventana. Esto no es UO.Print en un diario ni un discurso al servidor.
- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. TextPrint

Agrega una línea a una ventana de texto local y la abre.

Cuando el límite es MaxTextWindowLines=2000, elimina líneas antiguas, luego agrega text o una línea vacía, establece _textWindowOpen=true y muestra la ventana. Esto no es UO.Print en un diario ni un discurso al servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `TextPrint`.

#### 2. TextPrint

Cuando el límite es MaxTextWindowLines=2000, elimina líneas antiguas, luego agrega text o una línea vacía, establece _textWindowOpen=true y muestra la ventana. Esto no es UO.Print en un diario ni un discurso al servidor.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `TextPrint`.

La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Agrega una línea a una ventana de texto local y la abre.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Agrega una línea a una ventana de texto local y la abre.

    # Agrega una línea a una ventana de texto local y la abre.
    UO.TextPrint("Example")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Agrega una línea a una ventana de texto local y la abre.

### Opción explícita

```vb
# Opción explícita
#
# Agrega una línea a una ventana de texto local y la abre.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Si el límite es MaxTextWindowLines=2000, elimina líneas antiguas, luego agrega text o vacía
    # línea, establece _textWindowOpen=true y muestra la ventana. Esto no es UO.Print en una revista ni en un discurso.
    # servidor.

    # Cuando el límite es MaxTextWindowLines=2000, elimina líneas antiguas, luego agrega text o una línea vacía, establece _textWindowOpen=true y muestra la ventana. Esto no es UO.Print en un diario ni un discurso al servidor.
    Dim message = "Line 1"
    UO.TextPrint(message)
    UO.TextPrint("Line 2")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Cuando el límite es MaxTextWindowLines=2000, elimina líneas antiguas, luego agrega text o una línea vacía, establece _textWindowOpen=true y muestra la ventana. Esto no es UO.Print en un diario ni un discurso al servidor.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Agrega una línea a una ventana de texto local y la abre.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # La acción es interfaz/búfer local; mensaje de red y servidor
    # sin confirmación.

    # La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.
    UO.TextClear()
    UO.TextPrint("Fresh report")
    UO.TextClose()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- La acción es interfaz/búfer local; No hay ningún mensaje de red ni confirmación del servidor.

---

[ru](API-UO-TextPrint) · [en](API-UO-TextPrint-en) · [uk](API-UO-TextPrint-uk) · [de](API-UO-TextPrint-de) · [fr](API-UO-TextPrint-fr) · [it](API-UO-TextPrint-it) · [es](API-UO-TextPrint-es) · [zh-tw](API-UO-TextPrint-zh-tw) · [ja](API-UO-TextPrint-ja) · [ko](API-UO-TextPrint-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
