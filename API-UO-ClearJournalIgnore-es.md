# UO.ClearJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina todos los filtros de texto JournalManager.

## Sintaxis exacta

```text
UO.ClearJournalIgnore() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- La eliminación de filtros no elimina el historial ni cancela los filtros de nombres AddChatUserIgnore.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Elimina todos los filtros de texto JournalManager. En esta etapa se llama `ClearJournalIgnore`. La eliminación de filtros no elimina el historial ni cancela los filtros de nombres AddChatUserIgnore.

```csharp
case "clearjournalignore": bridge.ClearJournalIgnore(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ClearJournalIgnore

El método `ClearJournalIgnore` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void ClearJournalIgnore() => Invoke(JournalManager.ClearYokoIgnoredText);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ClearJournalIgnore`.

#### 3. ClearYokoIgnoredText

El método `ClearYokoIgnoredText` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
internal static void ClearYokoIgnoredText() => _yokoIgnoredText.Clear();
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; función `ClearYokoIgnoredText`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Estado claro

```vb
# Estado claro
#
# Elimina todos los filtros de texto JournalManager.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Elimina todos los filtros de texto JournalManager.

    # Elimina todos los filtros de texto JournalManager.
    UO.ClearJournalIgnore()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Elimina todos los filtros de texto JournalManager.

### Borrar después de la configuración

```vb
# Borrar después de la configuración
#
# Elimina todos los filtros de texto JournalManager.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Permita que se muestre nuevamente el texto You see.

    # Permita que se muestre nuevamente el texto You see.
    UO.AddJournalIgnore('You see')
    UO.ClearJournalIgnore()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Permita que se muestre nuevamente el texto You see.

### Relimpieza

```vb
# Relimpieza
#
# Elimina todos los filtros de texto JournalManager.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

    # Borrar un conjunto vacío es aceptable y no crea una nueva configuración.
    UO.ClearJournalIgnore()
    UO.ClearJournalIgnore()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

---

[ru](API-UO-ClearJournalIgnore) · [en](API-UO-ClearJournalIgnore-en) · [uk](API-UO-ClearJournalIgnore-uk) · [de](API-UO-ClearJournalIgnore-de) · [fr](API-UO-ClearJournalIgnore-fr) · [it](API-UO-ClearJournalIgnore-it) · [es](API-UO-ClearJournalIgnore-es) · [zh-tw](API-UO-ClearJournalIgnore-zh-tw) · [ja](API-UO-ClearJournalIgnore-ja) · [ko](API-UO-ClearJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
