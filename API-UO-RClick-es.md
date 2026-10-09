# UO.RClick

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Sintetiza con un solo clic del ratón: botón derecho.

## Sintaxis exacta

```text
UO.RClick(x:Integer, y:Integer) -> Unit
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

#### 1. RClick

Sintetiza con un solo clic del ratón: botón derecho.

Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up una vez. No hay pausa entre dobles clics.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `RClick`.

#### 2. RClick

Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up una vez. No hay pausa entre dobles clics.

Requiere una ventana gráfica abierta ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `RClick`.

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
# Sintetiza con un solo clic del ratón: botón derecho.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Sintetiza con un solo clic del ratón: botón derecho.

    # Sintetiza con un solo clic del ratón: botón derecho.
    UO.RClick(100, 100)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Sintetiza con un solo clic del ratón: botón derecho.

### Opción explícita

```vb
# Opción explícita
#
# Sintetiza con un solo clic del ratón: botón derecho.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego uno
    # veces MouseButton down/up. No hay pausa entre dobles clics.

    # Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up una vez. No hay pausa entre dobles clics.
    Dim x = 120
    Dim y = 140
    UO.RClick(x, y)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge llama a WarpMouse(x,y), actualiza Mouse.Position y SDL_WarpMouseInWindow, luego MouseButton down/up una vez. No hay pausa entre dobles clics.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Sintetiza con un solo clic del ratón: botón derecho.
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
    UO.RClick(x, y)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Requiere una ventana gráfica abierta ClassicUO con foco de entrada; de lo contrario, RequireGameInput arroja InvalidOperationException. user32 mouse_event está disponible en Windows. El botón/objeto debajo del punto depende de la interfaz actual.

---

[ru](API-UO-RClick) · [en](API-UO-RClick-en) · [uk](API-UO-RClick-uk) · [de](API-UO-RClick-de) · [fr](API-UO-RClick-fr) · [it](API-UO-RClick-it) · [es](API-UO-RClick-es) · [zh-tw](API-UO-RClick-zh-tw) · [ja](API-UO-RClick-ja) · [ko](API-UO-RClick-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
