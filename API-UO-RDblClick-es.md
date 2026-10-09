# UO.RDblClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Sintetiza un doble clic del ratón: botón derecho.

## Sintaxis exacta

```text
UO.RDblClick(x:Integer, y:Integer) -> Unit
```

## Parámetros

- `x` — Integer X en los píxeles de la ventana ClassicUO, no es una coordenada mundial.
- `y` — Integer Y en los píxeles de la ventana ClassicUO, no es una coordenada mundial.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up dos veces. No hay pausa entre dobles clics.
- Requiere una ventana gráfica abierta ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. RDblClick

Sintetiza un doble clic del ratón: botón derecho.

Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up dos veces. No hay pausa entre dobles clics.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `RDblClick`.

#### 2. RDblClick

Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up dos veces. No hay pausa entre dobles clics.

Requiere una ventana gráfica abierta ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `RDblClick`.

#### 3. WarpMouse

Requiere una ventana gráfica abierta ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

Requiere una ventana gráfica abierta ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WarpMouse`.

#### 4. RequireGameInput

Requiere una ventana gráfica abierta ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `RequireGameInput`.

Requiere una ventana gráfica abierta ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Sintetiza un doble clic del ratón: botón derecho.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Sintetiza un doble clic del ratón: botón derecho.

    # Sintetiza un doble clic del ratón: botón derecho.
    UO.RDblClick(100, 100)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Sintetiza un doble clic del ratón: botón derecho.

### Opción explícita

```vb
# Opción explícita
#
# Sintetiza un doble clic del ratón: botón derecho.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego dos
    # veces MouseButton down/up. No hay pausa entre dobles clics.

    # Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up dos veces. No hay pausa entre dobles clics.
    Dim x = 120
    Dim y = 140
    UO.RDblClick(x, y)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up dos veces. No hay pausa entre dobles clics.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Sintetiza un doble clic del ratón: botón derecho.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Requiere una ventana gráfica abierta ClassicUO con foco de entrada; de lo contrario, lanza RequireGameInput
    # InvalidOperationException. user32 mouse_event está disponible en Windows. Botón/objeto debajo del punto
    # Depende de la interfaz actual.

    # Requiere una ventana gráfica abierta ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.
    ClickAt(100, 100)
End Sub

Sub ClickAt(x, y)
    # x/y - píxeles de la ventana, establezca un punto adecuado
    UO.RDblClick(x, y)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Requiere una ventana gráfica abierta ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

---

[ru](API-UO-RDblClick) · [en](API-UO-RDblClick-en) · [uk](API-UO-RDblClick-uk) · [de](API-UO-RDblClick-de) · [fr](API-UO-RDblClick-fr) · [it](API-UO-RDblClick-it) · [es](API-UO-RDblClick-es) · [zh-tw](API-UO-RDblClick-zh-tw) · [ja](API-UO-RDblClick-ja) · [ko](API-UO-RDblClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
