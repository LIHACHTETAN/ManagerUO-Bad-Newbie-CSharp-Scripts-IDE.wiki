# UO.Ignore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Agrega o elimina serial a la lista de ignorados de búsqueda normal.

## Sintaxis exacta

```text
UO.Ignore(ObjID:Any) -> Unit
UO.Ignore(id:Any, stateValue:Any) -> Unit
UO.Ignore(id:Integer) -> Unit
UO.Ignore(id:String) -> Unit
```

## Parámetros

- `id` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `ObjID` — Objeto Serial/ID: Integer, cadena numérica/hex o alias establecido, por ejemplo "lasttarget". Este no es graphic/type. Verifique el objeto cargado antes de actuar.
- `stateValue` — Modo opcional. El número 0 se apaga, el número distinto de cero se enciende. Las líneas "off", "false" (no distingue entre mayúsculas y minúsculas) y exactamente "0" están desactivadas; cualquier otra línea incluye. Sin un argumento de modo: agregue.

## Devuelve

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Ignore(id) llama a bridge.Ignore(serial), lo que agrega serial a State.IgnoredSerials. Ignore(id,stateValue) selecciona Ignore o Unignore. Cualquier cadena que no esté vacía no puede considerarse verdadera: las palabras de escape enumeradas se procesan por separado.
- Este es un filtro de búsqueda, no oculta ni elimina un objeto. Los filtros con nombre de tipos AddIgnoreList se almacenan por separado.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. Ignore

Agrega o elimina serial a la lista de ignorados de búsqueda normal.

Ignore(id) llama a bridge.Ignore(serial), lo que agrega serial a State.IgnoredSerials. Ignore(id,stateValue) selecciona Ignore o Unignore. Cualquier cadena que no esté vacía no puede considerarse verdadera: las palabras de escape enumeradas se procesan por separado.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `Ignore`.

#### 2. Ignore

Ignore(id) llama a bridge.Ignore(serial), lo que agrega serial a State.IgnoredSerials. Ignore(id,stateValue) selecciona Ignore o Unignore. Cualquier cadena que no esté vacía no puede considerarse verdadera: las palabras de escape enumeradas se procesan por separado.

Este es un filtro de búsqueda, no oculta ni elimina un objeto. Los filtros con nombre de tipos AddIgnoreList se almacenan por separado.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Ignore`.

#### 3. Unignore

Este es un filtro de búsqueda, no oculta ni elimina un objeto. Los filtros con nombre de tipos AddIgnoreList se almacenan por separado.

Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `Unignore`.

Este es un filtro de búsqueda, no oculta ni elimina un objeto. Los filtros con nombre de tipos AddIgnoreList se almacenan por separado.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Agrega o elimina serial a la lista de ignorados de búsqueda normal.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Agrega o elimina serial a la lista de ignorados de búsqueda normal.

    # Agrega o elimina serial a la lista de ignorados de búsqueda normal.
    UO.Ignore("lasttarget")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Agrega o elimina serial a la lista de ignorados de búsqueda normal.

### Opción explícita

```vb
# Opción explícita
#
# Agrega o elimina serial a la lista de ignorados de búsqueda normal.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Ignore(id) llama a bridge.Ignore(serial), lo que agrega serial a State.IgnoredSerials.
    # Ignore(id,stateValue) selecciona Ignore o Unignore. No se puede contar ninguna cadena que no esté vacía
    # verdadero: las palabras de cambio enumeradas se procesan por separado.

    # Ignore(id) llama a bridge.Ignore(serial), lo que agrega serial a State.IgnoredSerials. Ignore(id,stateValue) selecciona Ignore o Unignore. Cualquier cadena que no esté vacía no puede considerarse verdadera: las palabras de escape enumeradas se procesan por separado.
    UO.Ignore("lasttarget", "off")
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Ignore(id) llama a bridge.Ignore(serial), lo que agrega serial a State.IgnoredSerials. Ignore(id,stateValue) selecciona Ignore o Unignore. Cualquier cadena que no esté vacía no puede considerarse verdadera: las palabras de escape enumeradas se procesan por separado.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Agrega o elimina serial a la lista de ignorados de búsqueda normal.
#
# Unit: sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

Sub Main()
    # Este es un filtro de búsqueda, no oculta ni elimina un objeto. Filtros con nombre de tipos AddIgnoreList
    # se almacenan por separado.

    # Este es un filtro de búsqueda, no oculta ni elimina un objeto. Los filtros con nombre de tipos AddIgnoreList se almacenan por separado.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.Ignore(id, 1)
        UO.Print(UO.GetIgnoreList())
        UO.Ignore(id, 0)
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Este es un filtro de búsqueda, no oculta ni elimina un objeto. Los filtros con nombre de tipos AddIgnoreList se almacenan por separado.

---

[ru](API-UO-Ignore) · [en](API-UO-Ignore-en) · [uk](API-UO-Ignore-uk) · [de](API-UO-Ignore-de) · [fr](API-UO-Ignore-fr) · [it](API-UO-Ignore-it) · [es](API-UO-Ignore-es) · [zh-tw](API-UO-Ignore-zh-tw) · [ja](API-UO-Ignore-ja) · [ko](API-UO-Ignore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
