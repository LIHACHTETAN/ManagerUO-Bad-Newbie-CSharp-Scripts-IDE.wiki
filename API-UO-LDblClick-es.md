# UO.LDblClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Sintetiza un doble clic del ratón: botón izquierdo.

## Sintaxis exacta

```text
UO.LDblClick(x:Integer, y:Integer) -> Unit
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

#### 1. LDblClick

Sintetiza un doble clic del ratón: botón izquierdo.

Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up dos veces. No hay pausa entre dobles clics.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `LDblClick`.

#### 2. LDblClick

Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up dos veces. No hay pausa entre dobles clics.

Requiere una ventana gráfica abierta ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `LDblClick`.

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
# Sintetiza un doble clic del ratón: botón izquierdo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Sintetiza un doble clic del ratón: botón izquierdo.

    # Sintetiza un doble clic del ratón: botón izquierdo.
    UO.LDblClick(100, 100)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Sintetiza un doble clic del ratón: botón izquierdo.

### Opción explícita

```vb
# Opción explícita
#
# Sintetiza un doble clic del ratón: botón izquierdo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego dos
    # veces MouseButton down/up. No hay pausa entre dobles clics.

    # Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up dos veces. No hay pausa entre dobles clics.
    Dim x = 120
    Dim y = 140
    UO.LDblClick(x, y)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up dos veces. No hay pausa entre dobles clics.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Sintetiza un doble clic del ratón: botón izquierdo.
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
    UO.LDblClick(x, y)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Requiere una ventana gráfica abierta ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

---

[ru](API-UO-LDblClick) · [en](API-UO-LDblClick-en) · [uk](API-UO-LDblClick-uk) · [de](API-UO-LDblClick-de) · [fr](API-UO-LDblClick-fr) · [it](API-UO-LDblClick-it) · [es](API-UO-LDblClick-es) · [zh-tw](API-UO-LDblClick-zh-tw) · [ja](API-UO-LDblClick-ja) · [ko](API-UO-LDblClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
