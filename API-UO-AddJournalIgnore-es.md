# UO.AddJournalIgnore

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Agrega un filtro de texto local para las entradas del registro del juego ClassicUO.

## Sintaxis exacta

```text
UO.AddJournalIgnore(Str:Any) -> Unit
```

## Parámetros

- `Str` — un fragmento de texto no vacío para buscar dentro del texto de la entrada del registro.

## Devuelve

`Unit`. El comando no devuelve el número de coincidencias.

## Comportamiento

- El texto está cortado en los bordes; no se agrega ninguna línea vacía. Al verificar un registro, la búsqueda de una subcadena se realiza sin distinguir entre mayúsculas y minúsculas. La entrada coincidente se oculta localmente en el registro del cliente; el servidor no recibe el filtro. `UO.ClearJournalIgnore()` borra todos los filtros de texto agregados. Las entradas que ya se muestran no se restauran cuando se borran.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Agrega un filtro de texto local para las entradas del registro del juego ClassicUO. En esta etapa se llama `AddJournalIgnore`. El texto está cortado en los bordes; no se agrega ninguna línea vacía. Al verificar un registro, la búsqueda de una subcadena se realiza sin distinguir entre mayúsculas y minúsculas. La entrada coincidente se oculta localmente en el registro del cliente; el servidor no recibe el filtro. `UO.ClearJournalIgnore()` borra todos los filtros de texto agregados. Las entradas que ya se muestran no se restauran cuando se borran.

```csharp
case "addjournalignore": bridge.AddJournalIgnore(Text(0)); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. AddJournalIgnore

El método `AddJournalIgnore` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void AddJournalIgnore(string text) => Invoke(() => JournalManager.AddYokoIgnoredText(text));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `AddJournalIgnore`.

#### 3. AddYokoIgnoredText

El método `AddYokoIgnoredText` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
internal static void AddYokoIgnoredText(string text)
        {
            if (!string.IsNullOrWhiteSpace(text))
                _yokoIgnoredText.Add(text.Trim());
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/JournalManager.cs`; función `AddYokoIgnoredText`.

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

Resultado del comando externo: `Unit`. El comando no devuelve el número de coincidencias.


## Ejemplos

### Ocultar nuevas publicaciones que contengan esta frase.

```vb
# Ocultar nuevas publicaciones que contengan esta frase.
#
# Agrega un filtro de texto local para las entradas del registro del juego ClassicUO.
#
# `Unit`. El comando no devuelve el número de coincidencias.

SUB Main()
    # Ocultar nuevas publicaciones que contengan esta frase.

    # Ocultar nuevas publicaciones que contengan esta frase.
    UO.AddJournalIgnore('You see')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Ocultar nuevas publicaciones que contengan esta frase.

### El filtro busca una subcadena que no distingue entre mayúsculas y minúsculas.

```vb
# El filtro busca una subcadena que no distingue entre mayúsculas y minúsculas.
#
# Agrega un filtro de texto local para las entradas del registro del juego ClassicUO.
#
# `Unit`. El comando no devuelve el número de coincidencias.

SUB Main()
    # El filtro busca una subcadena que no distingue entre mayúsculas y minúsculas.

    # El filtro busca una subcadena que no distingue entre mayúsculas y minúsculas.
    VAR phrase = 'vendor'
    UO.AddJournalIgnore(phrase)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El filtro busca una subcadena que no distingue entre mayúsculas y minúsculas.

### Varias llamadas agregan filtros de texto independientes.

```vb
# Varias llamadas agregan filtros de texto independientes.
#
# Agrega un filtro de texto local para las entradas del registro del juego ClassicUO.
#
# `Unit`. El comando no devuelve el número de coincidencias.

SUB Main()
    # Varias llamadas agregan filtros de texto independientes.

    # Varias llamadas agregan filtros de texto independientes.
    UO.AddJournalIgnore('You see')
    UO.AddJournalIgnore('vendor')
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Varias llamadas agregan filtros de texto independientes.

---

[ru](API-UO-AddJournalIgnore) · [en](API-UO-AddJournalIgnore-en) · [uk](API-UO-AddJournalIgnore-uk) · [de](API-UO-AddJournalIgnore-de) · [fr](API-UO-AddJournalIgnore-fr) · [it](API-UO-AddJournalIgnore-it) · [es](API-UO-AddJournalIgnore-es) · [zh-tw](API-UO-AddJournalIgnore-zh-tw) · [ja](API-UO-AddJournalIgnore-ja) · [ko](API-UO-AddJournalIgnore-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
