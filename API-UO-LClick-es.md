# UO.LClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Sintetiza con un solo clic del ratón: botón izquierdo.

## Sintaxis exacta

```text
UO.LClick(x:Integer, y:Integer) -> Unit
```

## Parámetros

- `x` — Integer X en los píxeles de la ventana ClassicUO, no es una coordenada mundial.
- `y` — Integer Y en los píxeles de la ventana ClassicUO, no es una coordenada mundial.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up una vez. No hay pausa entre dobles clics.
- Requiere una ventana gráfica abierta ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. LClick

Sintetiza con un solo clic del ratón: botón izquierdo.

Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up una vez. No hay pausa entre dobles clics.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `LClick`.

#### 2. LClick

Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up una vez. No hay pausa entre dobles clics.

Requiere una ventana gráfica abierta ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `LClick`.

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
# Sintetiza con un solo clic del ratón: botón izquierdo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Sintetiza con un solo clic del ratón: botón izquierdo.

    # Sintetiza con un solo clic del ratón: botón izquierdo.
    UO.LClick(100, 100)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Sintetiza con un solo clic del ratón: botón izquierdo.

### Opción explícita

```vb
# Opción explícita
#
# Sintetiza con un solo clic del ratón: botón izquierdo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego uno
    # veces MouseButton down/up. No hay pausa entre dobles clics.

    # Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up una vez. No hay pausa entre dobles clics.
    Dim x = 120
    Dim y = 140
    UO.LClick(x, y)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up una vez. No hay pausa entre dobles clics.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Sintetiza con un solo clic del ratón: botón izquierdo.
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
    UO.LClick(x, y)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Requiere una ventana gráfica abierta ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

---

[ru](API-UO-LClick) · [en](API-UO-LClick-en) · [uk](API-UO-LClick-uk) · [de](API-UO-LClick-de) · [fr](API-UO-LClick-fr) · [it](API-UO-LClick-it) · [es](API-UO-LClick-es) · [zh-tw](API-UO-LClick-zh-tw) · [ja](API-UO-LClick-ja) · [ko](API-UO-LClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
