# UO.RemoveUserStatic

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina el registro de usuario static por ID.

## Sintaxis exacta

```text
UO.RemoveUserStatic(ID:Any) -> Any
```

## Parámetros

- `ID` — Integer ID, devuelto AddUserStatic; no graphic/type.

## Devuelve

Integer Boolean: 1 - la entrada fue eliminada, 0 - Faltaba ID.

## Comportamiento

- Primero state.UserStatics.Remove; solo si la eliminación se realiza correctamente, se llama a bridge.RemoveUserStatic(id). La eliminación no se aplica a los archivos de mapas estáticos estándar.
- La geometría personalizada local se elimina del estado actual. Los elementos del servidor y otros ID no cambian.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Elimina el registro de usuario static por ID.

Primero state.UserStatics.Remove; solo si la eliminación se realiza correctamente, se llama a bridge.RemoveUserStatic(id). La eliminación no se aplica a los archivos de mapas estáticos estándar.

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. RemoveUserStatic

Primero state.UserStatics.Remove; solo si la eliminación se realiza correctamente, se llama a bridge.RemoveUserStatic(id). La eliminación no se aplica a los archivos de mapas estáticos estándar.

Integer Boolean: 1 - la entrada fue eliminada, 0 - Faltaba ID.

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `RemoveUserStatic`.

La geometría personalizada local se elimina del estado actual. Los elementos del servidor y otros ID no cambian.


## Ejemplos

### llamada directa

```vb
# llamada directa
#
# Elimina el registro de usuario static por ID.
#
# Integer Boolean: 1 - la entrada fue eliminada, 0 - Faltaba ID.

Sub Main()
    # Elimina el registro de usuario static por ID.

    # Elimina el registro de usuario static por ID.
    UO.Print(UO.RemoveUserStatic(1))
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Elimina el registro de usuario static por ID.

### Opción explícita

```vb
# Opción explícita
#
# Elimina el registro de usuario static por ID.
#
# Integer Boolean: 1 - la entrada fue eliminada, 0 - Faltaba ID.

Sub Main()
    # Primero state.UserStatics.Remove; sólo se llama cuando la eliminación es exitosa
    # bridge.RemoveUserStatic(id). La eliminación no se aplica a los archivos de mapas estáticos estándar.

    # Primero state.UserStatics.Remove; solo si la eliminación se realiza correctamente, se llama a bridge.RemoveUserStatic(id). La eliminación no se aplica a los archivos de mapas estáticos estándar.
    If UO.UserStaticExists(1) Then
        UO.Print(UO.RemoveUserStatic(1))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- Primero state.UserStatics.Remove; solo si la eliminación se realiza correctamente, se llama a bridge.RemoveUserStatic(id). La eliminación no se aplica a los archivos de mapas estáticos estándar.

### Función de ayuda completa

```vb
# Función de ayuda completa
#
# Elimina el registro de usuario static por ID.
#
# Integer Boolean: 1 - la entrada fue eliminada, 0 - Faltaba ID.

Sub Main()
    # La geometría personalizada local se elimina del estado actual. Elementos del servidor y
    # otros ID no cambian.

    # La geometría personalizada local se elimina del estado actual. Los elementos del servidor y otros ID no cambian.
    Dim records = UO.GetUserStatics()
    If UO.GetArrayLength(records) > 0 Then
        Dim id = records[0][0]
        UO.Print(UO.RemoveUserStatic(id))
        UO.Print(UO.UserStaticExists(id))
    End If
End Sub
```

**Explicación de los parámetros y la ejecución:**

- La geometría personalizada local se elimina del estado actual. Los elementos del servidor y otros ID no cambian.

---

[ru](API-UO-RemoveUserStatic) · [en](API-UO-RemoveUserStatic-en) · [uk](API-UO-RemoveUserStatic-uk) · [de](API-UO-RemoveUserStatic-de) · [fr](API-UO-RemoveUserStatic-fr) · [it](API-UO-RemoveUserStatic-it) · [es](API-UO-RemoveUserStatic-es) · [zh-tw](API-UO-RemoveUserStatic-zh-tw) · [ja](API-UO-RemoveUserStatic-ja) · [ko](API-UO-RemoveUserStatic-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
