# UO.SetContextMenuHook

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Registra una selección única de un elemento del menú contextual.

## Sintaxis exacta

```text
UO.SetContextMenuHook(MenuID:Any, EntryNumber:Any) -> Unit
```

## Parámetros

- `MenuID` — Objeto de menú Serial, convertido a uint; 0 se adapta a cualquier serial. Esto no es server gump ID.
- `EntryNumber` — Índice del elemento desde cero; un valor negativo desactiva el hook contextual pendiente. 0..GetArrayLength(UO.GetContextMenu())-1.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Bridge transmite datos a _manager.SetContextMenuHook, donde se almacena _contextMenuSerial/_contextMenuEntry. El controlador ProcessMenuHooks está esperando un context menu coincidente existente.
- Si SelectYokoItem tiene éxito, los campos se borran a 0/-1. Este setter no solicita el menú: use RequestContextMenu solo. La llamada en sí no bloquea ni confirma la acción del servidor.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Registra una selección única de un elemento del menú contextual.

Bridge transmite datos a _manager.SetContextMenuHook, donde se almacena _contextMenuSerial/_contextMenuEntry. El controlador ProcessMenuHooks está esperando un context menu coincidente existente.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. SetContextMenuHook

Bridge transmite datos a _manager.SetContextMenuHook, donde se almacena _contextMenuSerial/_contextMenuEntry. El controlador ProcessMenuHooks está esperando un context menu coincidente existente.

Si SelectYokoItem tiene éxito, los campos se borran a 0/-1. Este setter no solicita el menú: use RequestContextMenu solo. La llamada en sí no bloquea ni confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetContextMenuHook`.

#### 3. SetContextMenuHook

Si SelectYokoItem tiene éxito, los campos se borran a 0/-1. Este setter no solicita el menú: use RequestContextMenu solo. La llamada en sí no bloquea ni confirma la acción del servidor.

Si SelectYokoItem tiene éxito, los campos se borran a 0/-1. Este setter no solicita el menú: use RequestContextMenu solo. La llamada en sí no bloquea ni confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `SetContextMenuHook`.

#### 4. ProcessMenuHooks

Si SelectYokoItem tiene éxito, los campos se borran a 0/-1. Este setter no solicita el menú: use RequestContextMenu solo. La llamada en sí no bloquea ni confirma la acción del servidor.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; función `ProcessMenuHooks`.

Si SelectYokoItem tiene éxito, los campos se borran a 0/-1. Este setter no solicita el menú: use RequestContextMenu solo. La llamada en sí no bloquea ni confirma la acción del servidor.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Registra una selección única de un elemento del menú contextual.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Registra una selección única de un elemento del menú contextual.

    # Registra una selección única de un elemento del menú contextual.
    UO.SetContextMenuHook(0, 0)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Registra una selección única de un elemento del menú contextual.

### Opción explícita

```vb
# Opción explícita
#
# Registra una selección única de un elemento del menú contextual.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge transmite datos a _manager.SetContextMenuHook, donde se almacenan
    # _contextMenuSerial/_contextMenuEntry. El controlador ProcessMenuHooks está esperando una coincidencia existente
    # context menu.

    # Bridge transmite datos a _manager.SetContextMenuHook, donde se almacena _contextMenuSerial/_contextMenuEntry. El controlador ProcessMenuHooks está esperando un context menu coincidente existente.
    Dim id = UO.GetSerial("lasttarget")
    UO.SetContextMenuHook(UO.Hex2Int(id), 0)
    UO.RequestContextMenu(id)
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge transmite datos a _manager.SetContextMenuHook, donde se almacena _contextMenuSerial/_contextMenuEntry. El controlador ProcessMenuHooks está esperando un context menu coincidente existente.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Registra una selección única de un elemento del menú contextual.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Si SelectYokoItem tiene éxito, los campos se borran a 0/-1. El menú no lo solicita este setter:
    # utilice RequestContextMenu por separado. La llamada en sí no bloquea ni confirma el servidor.
    # acción.

    # Si SelectYokoItem tiene éxito, los campos se borran a 0/-1. Este setter no solicita el menú: use RequestContextMenu solo. La llamada en sí no bloquea ni confirma la acción del servidor.
    UO.SetContextMenuHook(0, -1)
    UO.Print(UO.GetContextMenu())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Si SelectYokoItem tiene éxito, los campos se borran a 0/-1. Este setter no solicita el menú: use RequestContextMenu solo. La llamada en sí no bloquea ni confirma la acción del servidor.

---

[ru](API-UO-SetContextMenuHook) · [en](API-UO-SetContextMenuHook-en) · [uk](API-UO-SetContextMenuHook-uk) · [de](API-UO-SetContextMenuHook-de) · [fr](API-UO-SetContextMenuHook-fr) · [it](API-UO-SetContextMenuHook-it) · [es](API-UO-SetContextMenuHook-es) · [zh-tw](API-UO-SetContextMenuHook-zh-tw) · [ja](API-UO-SetContextMenuHook-ja) · [ko](API-UO-SetContextMenuHook-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
