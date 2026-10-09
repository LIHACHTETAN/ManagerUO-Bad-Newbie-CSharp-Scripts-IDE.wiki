# UO.RequestContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Solicita el menú contextual del objeto.

## Sintaxis exacta

```text
UO.RequestContextMenu(ObjID:Any) -> Unit
```

## Parámetros

- `id` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `ObjID` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `serialOrName` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Bridge llama a GameActions.OpenPopupMenu. La respuesta se guarda por separado y se lee GetContextMenu; El comando no selecciona la barra de menú.
- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Solicita el menú contextual del objeto.

Bridge llama a GameActions.OpenPopupMenu. La respuesta se guarda por separado y se lee GetContextMenu; El comando no selecciona la barra de menú.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. RequestContextMenu

Bridge llama a GameActions.OpenPopupMenu. La respuesta se guarda por separado y se lee GetContextMenu; El comando no selecciona la barra de menú.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `RequestContextMenu`.

Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Solicita el menú contextual del objeto.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Solicita el menú contextual del objeto.

    # Solicita el menú contextual del objeto.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RequestContextMenu(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Solicita el menú contextual del objeto.

### Opción explícita

```vb
# Opción explícita
#
# Solicita el menú contextual del objeto.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge llama a GameActions.OpenPopupMenu. La respuesta se guarda por separado y se lee.
    # GetContextMenu; El comando no selecciona la barra de menú.

    # Bridge llama a GameActions.OpenPopupMenu. La respuesta se guarda por separado y se lee GetContextMenu; El comando no selecciona la barra de menú.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RequestContextMenu(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge llama a GameActions.OpenPopupMenu. La respuesta se guarda por separado y se lee GetContextMenu; El comando no selecciona la barra de menú.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Solicita el menú contextual del objeto.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; espera incorporada
    # sin confirmación.

    # Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists solo verifica la carga de objetos locales
    If UO.Exists(id) Then
        UO.RequestContextMenu(id)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge envía una solicitud en la transmisión del juego. Se aplican las reglas del servidor; No hay espera de confirmación incorporada.

---

[ru](API-UO-RequestContextMenu) · [en](API-UO-RequestContextMenu-en) · [uk](API-UO-RequestContextMenu-uk) · [de](API-UO-RequestContextMenu-de) · [fr](API-UO-RequestContextMenu-fr) · [it](API-UO-RequestContextMenu-it) · [es](API-UO-RequestContextMenu-es) · [zh-tw](API-UO-RequestContextMenu-zh-tw) · [ja](API-UO-RequestContextMenu-ja) · [ko](API-UO-RequestContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
