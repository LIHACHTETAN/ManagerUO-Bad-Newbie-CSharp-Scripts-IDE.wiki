# UO.AddChatUserIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Agrega el nombre del remitente a la lista de filtrado de mensajes del registro local. El filtro opera en este cliente y no envía una solicitud al servidor.

## Sintaxis exacta

```text
UO.AddChatUserIgnore(UserName:Any) -> Unit
```

## Parámetros

- `UserName` — registrar el nombre del remitente. Se ignora un valor que está vacío o contiene espacios; Se eliminan los espacios de los bordes.

## Devuelve

`Unit`. El comando no devuelve una adición exitosa.

## Comportamiento

- La comparación del nombre del remitente no distingue entre mayúsculas y minúsculas. Los mensajes de un nombre coincidente se ocultan mediante un filtro de registro local; Esto no bloquea a un jugador en el servidor. `UO.ClearChatUserIgnore()` borra toda la lista local de nombres. Borrar el filtro no restaura los registros que ya han sido excluidos de la visualización.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Agrega el nombre del remitente a la lista de filtrado de mensajes del registro local. El filtro opera en este cliente y no envía una solicitud al servidor. En esta etapa se llama `AddChatUserIgnore`. La comparación del nombre del remitente no distingue entre mayúsculas y minúsculas. Los mensajes de un nombre coincidente se ocultan mediante un filtro de registro local; Esto no bloquea a un jugador en el servidor. `UO.ClearChatUserIgnore()` borra toda la lista local de nombres. Borrar el filtro no restaura los registros que ya han sido excluidos de la visualización.

```csharp
case "addchatuserignore": bridge.AddChatUserIgnore(Text(0)); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. AddChatUserIgnore

El método `AddChatUserIgnore` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void AddChatUserIgnore(string name) => Invoke(() => JournalManager.AddYokoIgnoredUser(name));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `AddChatUserIgnore`.

#### 3. AddYokoIgnoredUser

El método `AddYokoIgnoredUser` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
internal static void AddYokoIgnoredUser(string name)
        {
            if (!string.IsNullOrWhiteSpace(name))
                _yokoIgnoredUsers.Add(name.Trim());
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; función `AddYokoIgnoredUser`.

#### 4. ShouldDisplay

El método `ShouldDisplay` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
internal static bool ShouldDisplay(JournalEntry entry)
        {
            if (entry == null)
                return false;
            if (!string.IsNullOrWhiteSpace(entry.Name) && _yokoIgnoredUsers.Contains(entry.Name.Trim()))
                return false;
            foreach (string ignored in _yokoIgnoredText)
            {
                if ((entry.Text ?? string.Empty).IndexOf(ignored, StringComparison.OrdinalIgnoreCase) >= 0)
                    return false;
            }
            return true;
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; función `ShouldDisplay`.

Resultado del comando externo: `Unit`. El comando no devuelve una adición exitosa.


## Ejemplos

### Oculte nuevas entradas de registro con este nombre en el inquilino actual.

```vb
# Oculte nuevas entradas de registro con este nombre en el inquilino actual.
#
# Agrega el nombre del remitente a la lista de filtrado de mensajes del registro local. El
# filtro opera en este cliente y no envía una solicitud al servidor.
#
# `Unit`. El comando no devuelve una adición exitosa.

SUB Main()
    # Oculte nuevas entradas de registro con este nombre en el inquilino actual.

    # Oculte nuevas entradas de registro con este nombre en el inquilino actual.
    UO.AddChatUserIgnore('ExampleVendor')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Oculte nuevas entradas de registro con este nombre en el inquilino actual.

### Pase el nombre a través de una variable de cadena.

```vb
# Pase el nombre a través de una variable de cadena.
#
# Agrega el nombre del remitente a la lista de filtrado de mensajes del registro local. El
# filtro opera en este cliente y no envía una solicitud al servidor.
#
# `Unit`. El comando no devuelve una adición exitosa.

SUB Main()
    # Pase el nombre a través de una variable de cadena.

    # Pase el nombre a través de una variable de cadena.
    VAR sender = 'ExampleVendor'
    UO.AddChatUserIgnore(sender)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Pase el nombre a través de una variable de cadena.

### Agregue dos nombres al filtro local; la llamada no los bloquea en el servidor.

```vb
# Agregue dos nombres al filtro local; la llamada no los bloquea en el servidor.
#
# Agrega el nombre del remitente a la lista de filtrado de mensajes del registro local. El
# filtro opera en este cliente y no envía una solicitud al servidor.
#
# `Unit`. El comando no devuelve una adición exitosa.

SUB Main()
    # Agregue dos nombres al filtro local; la llamada no los bloquea en el servidor.

    # Agregue dos nombres al filtro local; la llamada no los bloquea en el servidor.
    UO.AddChatUserIgnore('ExampleVendor')
    UO.AddChatUserIgnore('ExamplePlayer')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Agregue dos nombres al filtro local; la llamada no los bloquea en el servidor.

---

[ru](API-UO-AddChatUserIgnore) · [en](API-UO-AddChatUserIgnore-en) · [uk](API-UO-AddChatUserIgnore-uk) · [de](API-UO-AddChatUserIgnore-de) · [fr](API-UO-AddChatUserIgnore-fr) · [it](API-UO-AddChatUserIgnore-it) · [es](API-UO-AddChatUserIgnore-es) · [zh-tw](API-UO-AddChatUserIgnore-zh-tw) · [ja](API-UO-AddChatUserIgnore-ja) · [ko](API-UO-AddChatUserIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
