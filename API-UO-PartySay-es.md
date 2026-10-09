# UO.PartySay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Envía un mensaje a todo el grupo.

## Sintaxis exacta

```text
UO.PartySay(Msg:Any) -> Unit
```

## Parámetros

- `Msg` — Envíe mensajes de texto a través de ToString; guardado como transmitido.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Llama a GameActions.SayParty(text, 0). Cero serial significa mensaje grupal; La composición y entrega del grupo están determinadas por el servidor.
- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Envía un mensaje a todo el grupo.

Llama a GameActions.SayParty(text, 0). Cero serial significa mensaje grupal; La composición y entrega del grupo están determinadas por el servidor.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. PartySay

Llama a GameActions.SayParty(text, 0). Cero serial significa mensaje grupal; La composición y entrega del grupo están determinadas por el servidor.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `PartySay`.

Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Envía un mensaje a todo el grupo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Envía un mensaje a todo el grupo.

    # Envía un mensaje a todo el grupo.
    UO.PartySay("Ready")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Envía un mensaje a todo el grupo.

### Opción explícita

```vb
# Opción explícita
#
# Envía un mensaje a todo el grupo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Llama a GameActions.SayParty(text, 0). Cero serial significa mensaje grupal; composición
    # Los grupos y la entrega los determina el servidor.

    # Llama a GameActions.SayParty(text, 0). Cero serial significa mensaje grupal; La composición y entrega del grupo están determinadas por el servidor.
    Dim message = "Ready"
    If UO.IsOnline() Then
        UO.PartySay(message)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Llama a GameActions.SayParty(text, 0). Cero serial significa mensaje grupal; La composición y entrega del grupo están determinadas por el servidor.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Envía un mensaje a todo el grupo.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; espera incorporada
    # sin confirmación.

    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.
    SendText("Ready")
End Sub

Sub SendText(message)
    # El ejemplo omite aquí la línea vacía, no API
    If Len(message) > 0 Then
        UO.PartySay(message)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

---

[ru](API-UO-PartySay) · [en](API-UO-PartySay-en) · [uk](API-UO-PartySay-uk) · [de](API-UO-PartySay-de) · [fr](API-UO-PartySay-fr) · [it](API-UO-PartySay-it) · [es](API-UO-PartySay-es) · [zh-tw](API-UO-PartySay-zh-tw) · [ja](API-UO-PartySay-ja) · [ko](API-UO-PartySay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
