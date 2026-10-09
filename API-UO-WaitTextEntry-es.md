# UO.WaitTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Intenta escribir texto en textentry del gump actual.

## Sintaxis exacta

```text
UO.WaitTextEntry(Value:Any) -> Unit
```

## Parámetros

- `Value` — Envíe mensajes de texto a través de ToString; guardado como transmitido.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteClientApiCompatibility llama a SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 no es un índice nulo normal: la escritura solo es posible si un campo existente se asigna a dicho ID en la implementación de gump.
- El futuro gump no espera, no abre prompt y no registra hook. Si no hay ningún campo coincidente, SetGumpValue muestra un mensaje. Para un campo conocido, utilice SetGump con un índice ID/explícito.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Intenta escribir texto en textentry del gump actual.

ExecuteClientApiCompatibility llama a SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 no es un índice nulo normal: la escritura solo es posible si un campo existente se asigna a dicho ID en la implementación de gump.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. SetGumpValue

ExecuteClientApiCompatibility llama a SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 no es un índice nulo normal: la escritura solo es posible si un campo existente se asigna a dicho ID en la implementación de gump.

El futuro gump no espera, no abre prompt y no registra hook. Si no hay ningún campo coincidente, SetGumpValue muestra un mensaje. Para un campo conocido, utilice SetGump con un índice ID/explícito.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

El futuro gump no espera, no abre prompt y no registra hook. Si no hay ningún campo coincidente, SetGumpValue muestra un mensaje. Para un campo conocido, utilice SetGump con un índice ID/explícito.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `TrySetGumpValueUnsafe`.

El futuro gump no espera, no abre prompt y no registra hook. Si no hay ningún campo coincidente, SetGumpValue muestra un mensaje. Para un campo conocido, utilice SetGump con un índice ID/explícito.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Intenta escribir texto en textentry del gump actual.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Intenta escribir texto en textentry del gump actual.

    # Intenta escribir texto en textentry del gump actual.
    UO.WaitTextEntry("Example")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Intenta escribir texto en textentry del gump actual.

### Opción explícita

```vb
# Opción explícita
#
# Intenta escribir texto en textentry del gump actual.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # ExecuteClientApiCompatibility llama a SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 no
    # es un índice cero normal: la escritura sólo es posible si el campo existente
    # se asigna a dicho ID en la implementación de gump.

    # ExecuteClientApiCompatibility llama a SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 no es un índice nulo normal: la escritura solo es posible si un campo existente se asigna a dicho ID en la implementación de gump.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitTextEntry("Example")
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- ExecuteClientApiCompatibility llama a SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 no es un índice nulo normal: la escritura solo es posible si un campo existente se asigna a dicho ID en la implementación de gump.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Intenta escribir texto en textentry del gump actual.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # El futuro gump no espera, no abre prompt y no registra hook. Si no hay un campo adecuado,
    # SetGumpValue muestra un mensaje. Para un campo conocido, utilice SetGump con un índice ID/explícito.

    # El futuro gump no espera, no abre prompt y no registra hook. Si no hay ningún campo coincidente, SetGumpValue muestra un mensaje. Para un campo conocido, utilice SetGump con un índice ID/explícito.
    UO.WaitTextEntry("Example")
    UO.Print("Check the target field in the current gump")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- El futuro gump no espera, no abre prompt y no registra hook. Si no hay ningún campo coincidente, SetGumpValue muestra un mensaje. Para un campo conocido, utilice SetGump con un índice ID/explícito.

---

[ru](API-UO-WaitTextEntry) · [en](API-UO-WaitTextEntry-en) · [uk](API-UO-WaitTextEntry-uk) · [de](API-UO-WaitTextEntry-de) · [fr](API-UO-WaitTextEntry-fr) · [it](API-UO-WaitTextEntry-it) · [es](API-UO-WaitTextEntry-es) · [zh-tw](API-UO-WaitTextEntry-zh-tw) · [ja](API-UO-WaitTextEntry-ja) · [ko](API-UO-WaitTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
