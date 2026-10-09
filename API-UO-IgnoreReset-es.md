# UO.IgnoreReset

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Borra la lista normal de serial ignorados.

## Sintaxis exacta

```text
UO.IgnoreReset() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Bridge.IgnoreReset llama a State.IgnoredSerials.Clear. Elimina todos los serial de este filtro, incluidos los agregados por otra búsqueda en la sesión general de bridge.
- No borra los AddIgnoreList con nombre, no elimina objetos ni restablece los resultados de FindType.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. IgnoreReset

Borra la lista normal de serial ignorados.

Bridge.IgnoreReset llama a State.IgnoredSerials.Clear. Elimina todos los serial de este filtro, incluidos los agregados por otra búsqueda en la sesión general de bridge.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `IgnoreReset`.

#### 2. IgnoreReset

Bridge.IgnoreReset llama a State.IgnoredSerials.Clear. Elimina todos los serial de este filtro, incluidos los agregados por otra búsqueda en la sesión general de bridge.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IgnoreReset`.

No borra los AddIgnoreList con nombre, no elimina objetos ni restablece los resultados de FindType.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Borra la lista normal de serial ignorados.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Borra la lista normal de serial ignorados.

    # Borra la lista normal de serial ignorados.
    UO.IgnoreReset()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Borra la lista normal de serial ignorados.

### Opción explícita

```vb
# Opción explícita
#
# Borra la lista normal de serial ignorados.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Bridge.IgnoreReset llama a State.IgnoredSerials.Clear. Elimina todos los serial de este filtro,
    # incluyendo los añadidos por otra búsqueda en la sesión general bridge.

    # Bridge.IgnoreReset llama a State.IgnoredSerials.Clear. Elimina todos los serial de este filtro, incluidos los agregados por otra búsqueda en la sesión general de bridge.
    UO.Print(UO.GetIgnoreList())
    UO.IgnoreReset()
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Bridge.IgnoreReset llama a State.IgnoredSerials.Clear. Elimina todos los serial de este filtro, incluidos los agregados por otra búsqueda en la sesión general de bridge.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Borra la lista normal de serial ignorados.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # No borra los AddIgnoreList con nombre, no elimina objetos ni restablece los resultados de FindType.

    # No borra los AddIgnoreList con nombre, no elimina objetos ni restablece los resultados de FindType.
    UO.Ignore("lasttarget")
    UO.IgnoreReset()
    UO.Print(UO.GetIgnoreList())
End Sub
```

**Explicación de los parámetros y la ejecución:**

- No borra los AddIgnoreList con nombre, no elimina objetos ni restablece los resultados de FindType.

---

[ru](API-UO-IgnoreReset) · [en](API-UO-IgnoreReset-en) · [uk](API-UO-IgnoreReset-uk) · [de](API-UO-IgnoreReset-de) · [fr](API-UO-IgnoreReset-fr) · [it](API-UO-IgnoreReset-it) · [es](API-UO-IgnoreReset-es) · [zh-tw](API-UO-IgnoreReset-zh-tw) · [ja](API-UO-IgnoreReset-ja) · [ko](API-UO-IgnoreReset-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
