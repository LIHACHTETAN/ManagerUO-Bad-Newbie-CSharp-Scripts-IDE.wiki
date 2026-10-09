# UO.ClearChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina todos los filtros de nombres de remitentes que no distinguen entre mayúsculas y minúsculas JournalManager.

## Sintaxis exacta

```text
UO.ClearChatUserIgnore() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- La eliminación de filtros no elimina las entradas del historial ni cancela los filtros de texto AddJournalIgnore.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Elimina todos los filtros de nombres de remitentes que no distinguen entre mayúsculas y minúsculas JournalManager. En esta etapa se llama `ClearChatUserIgnore`. La eliminación de filtros no elimina las entradas del historial ni cancela los filtros de texto AddJournalIgnore.

```csharp
case "clearchatuserignore": bridge.ClearChatUserIgnore(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ClearChatUserIgnore

El método `ClearChatUserIgnore` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void ClearChatUserIgnore() => Invoke(JournalManager.ClearYokoIgnoredUsers);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ClearChatUserIgnore`.

#### 3. ClearYokoIgnoredUsers

El método `ClearYokoIgnoredUsers` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
internal static void ClearYokoIgnoredUsers() => _yokoIgnoredUsers.Clear();
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; función `ClearYokoIgnoredUsers`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Estado claro

```vb
# Estado claro
#
# Elimina todos los filtros de nombres de remitentes que no distinguen entre mayúsculas y
# minúsculas JournalManager.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Elimina todos los filtros de nombres de remitentes que no distinguen entre mayúsculas y
    # minúsculas JournalManager.

    # Elimina todos los filtros de nombres de remitentes que no distinguen entre mayúsculas y minúsculas JournalManager.
    UO.ClearChatUserIgnore()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Elimina todos los filtros de nombres de remitentes que no distinguen entre mayúsculas y minúsculas JournalManager.

### Borrar después de la configuración

```vb
# Borrar después de la configuración
#
# Elimina todos los filtros de nombres de remitentes que no distinguen entre mayúsculas y
# minúsculas JournalManager.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Permitir que los mensajes se muestren nuevamente en nombre de Vendor.

    # Permitir que los mensajes se muestren nuevamente en nombre de Vendor.
    UO.AddChatUserIgnore('Vendor')
    UO.ClearChatUserIgnore()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Permitir que los mensajes se muestren nuevamente en nombre de Vendor.

### Relimpieza

```vb
# Relimpieza
#
# Elimina todos los filtros de nombres de remitentes que no distinguen entre mayúsculas y
# minúsculas JournalManager.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

    # Borrar un conjunto vacío es aceptable y no crea una nueva configuración.
    UO.ClearChatUserIgnore()
    UO.ClearChatUserIgnore()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

---

[ru](API-UO-ClearChatUserIgnore) · [en](API-UO-ClearChatUserIgnore-en) · [uk](API-UO-ClearChatUserIgnore-uk) · [de](API-UO-ClearChatUserIgnore-de) · [fr](API-UO-ClearChatUserIgnore-fr) · [it](API-UO-ClearChatUserIgnore-it) · [es](API-UO-ClearChatUserIgnore-es) · [zh-tw](API-UO-ClearChatUserIgnore-zh-tw) · [ja](API-UO-ClearChatUserIgnore-ja) · [ko](API-UO-ClearChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
