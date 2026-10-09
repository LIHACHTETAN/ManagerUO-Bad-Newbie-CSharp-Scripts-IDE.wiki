# UO.SetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cambia el campo de un servidor existente gump.

## Sintaxis exacta

```text
UO.SetGump(gumpId:Any, identifier:Any, key:Any, stateValue:Any) -> Unit
UO.SetGump(identifier:Any, key:Any, stateValue:Any) -> Unit
```

## Parámetros

- `gumpId` — Solo formato de cuatro argumentos: serial/id o índice cero gump. Formulario con tres usos -1 - seleccionado/último gump.
- `identifier` — Cadena "checkbox", "radio" o "textentry", las mayúsculas y minúsculas no son importantes. Un nombre no admitido no cambia el campo.
- `key` — Integer: primer elemento LocalSerial/ID, luego índice cero entre elementos del tipo especificado. Ningún elemento: mensaje de error.
- `stateValue` — Para checkbox/radio: "checked", "true" que no distingue entre mayúsculas y minúsculas o reconoce un valor distinto de cero. Integer incluye; el otro se apaga. Para textentry: todo el texto a través de ToString.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- SetGumpValue llama a TrySetGumpValue; cuando 0 muestra un mensaje. Cambia el campo local de un gump ya existente y no registra hook esperando una nueva ventana.
- Cambiar checkbox/textentry no envía una respuesta al servidor por sí solo. Para responder, seleccione el botón vía SendGumpSelect/WaitGump; Los botones de opción se procesan en una vista separada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. SetGump

Cambia el campo de un servidor existente gump.

SetGumpValue llama a TrySetGumpValue; cuando 0 muestra un mensaje. Cambia el campo local de un gump ya existente y no registra hook esperando una nueva ventana.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `SetGump`.

#### 2. SetGumpValue

SetGumpValue llama a TrySetGumpValue; cuando 0 muestra un mensaje. Cambia el campo local de un gump ya existente y no registra hook esperando una nueva ventana.

Cambiar checkbox/textentry no envía una respuesta al servidor por sí solo. Para responder, seleccione el botón vía SendGumpSelect/WaitGump; Los botones de opción se procesan en una vista separada.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Cambiar checkbox/textentry no envía una respuesta al servidor por sí solo. Para responder, seleccione el botón vía SendGumpSelect/WaitGump; Los botones de opción se procesan en una vista separada.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `TrySetGumpValueUnsafe`.

Cambiar checkbox/textentry no envía una respuesta al servidor por sí solo. Para responder, seleccione el botón vía SendGumpSelect/WaitGump; Los botones de opción se procesan en una vista separada.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Cambia el campo de un servidor existente gump.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Cambia el campo de un servidor existente gump.

    # Cambia el campo de un servidor existente gump.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("checkbox", 0, 1)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Cambia el campo de un servidor existente gump.

### Opción explícita

```vb
# Opción explícita
#
# Cambia el campo de un servidor existente gump.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # SetGumpValue llama a TrySetGumpValue; cuando 0 muestra un mensaje. Ya cambia el campo local
    # gump existente y no registra hook esperando una nueva ventana.

    # SetGumpValue llama a TrySetGumpValue; cuando 0 muestra un mensaje. Cambia el campo local de un gump ya existente y no registra hook esperando una nueva ventana.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump(0, "textentry", 0, "Example")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- SetGumpValue llama a TrySetGumpValue; cuando 0 muestra un mensaje. Cambia el campo local de un gump ya existente y no registra hook esperando una nueva ventana.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Cambia el campo de un servidor existente gump.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Cambiar checkbox/textentry no envía una respuesta al servidor por sí solo. Para responder, seleccione
    # botón a través de SendGumpSelect/WaitGump; Los botones de opción se procesan en una vista separada.

    # Cambiar checkbox/textentry no envía una respuesta al servidor por sí solo. Para responder, seleccione el botón vía SendGumpSelect/WaitGump; Los botones de opción se procesan en una vista separada.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("radio", 0, "true")
        UO.SetGump("checkbox", 0, 0)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Cambiar checkbox/textentry no envía una respuesta al servidor por sí solo. Para responder, seleccione el botón vía SendGumpSelect/WaitGump; Los botones de opción se procesan en una vista separada.

---

[ru](API-UO-SetGump) · [en](API-UO-SetGump-en) · [uk](API-UO-SetGump-uk) · [de](API-UO-SetGump-de) · [fr](API-UO-SetGump-fr) · [it](API-UO-SetGump-it) · [es](API-UO-SetGump-es) · [zh-tw](API-UO-SetGump-zh-tw) · [ja](API-UO-SetGump-ja) · [ko](API-UO-SetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
