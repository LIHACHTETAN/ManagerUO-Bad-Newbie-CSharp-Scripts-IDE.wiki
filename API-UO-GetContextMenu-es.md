# UO.GetContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee las cadenas de elementos del modelo de menú contextual actual.

## Sintaxis exacta

```text
UO.GetContextMenu() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Filas Array de ServerMenus.Context.GetYokoItems(); si no hay modelo, una matriz vacía.

## Comportamiento

- No envía RequestContextMenu y no espera una respuesta del servidor. Para obtener un nuevo menú, primero solicítalo por separado y espera a que aparezca el modelo. ClearContextMenu elimina el modelo después de leerlo.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee las cadenas de elementos del modelo de menú contextual actual. En esta etapa se llama `GetContextMenu`. No envía RequestContextMenu y no espera una respuesta del servidor. Para obtener un nuevo menú, primero solicítalo por separado y espera a que aparezca el modelo. ClearContextMenu elimina el modelo después de leerlo.

```csharp
case "getcontextmenu": return StringArray(bridge.GetContextMenu());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. StringArray

El método `StringArray` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
private static InjectionValue StringArray(IEnumerable<string> values)
            => new InjectionValue((values ?? Array.Empty<string>()).Select(value => new InjectionValue(value)).ToArray());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `StringArray`.

#### 3. StringArray

El método `StringArray` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
return StringArray(lines);
        }


        private int GetJournalStartAge(InjectionValue value)
        {
            double raw = value.Kind == InjectionValueKind.Decimal ? value.Decimal : NumberConversions.ToInt(value);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `StringArray`.

#### 4. GetContextMenu

El método `GetContextMenu` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string[] GetContextMenu() => Invoke(() => _world.ServerMenus.Context?.GetYokoItems() ?? Array.Empty<string>());
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetContextMenu`.

#### 5. GetYokoItems

El método `GetYokoItems` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
internal string[] GetYokoItems() => Items.Select(i => i.Name).ToArray();
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; función `GetYokoItems`.

#### 6. GetYokoItems

El método `GetYokoItems` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
internal string[] GetYokoItems() => IsDisposed ? Array.Empty<string>() : _data.Items.Select(item =>
        $"0x{item.Index:X4}|0x{item.Cliloc:X8}|{Client.UO.FileManager.Clilocs.GetString(item.Cliloc)}|0x{item.Flags:X4}|0x{item.Hue:X4}").ToArray();
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; función `GetYokoItems`.

Resultado del comando externo: líneas Array de ServerMenus.Context.GetYokoItems(); si no hay modelo, una matriz vacía.


## Ejemplos

### Leer menú actual

```vb
# Leer menú actual
#
# Lee las cadenas de elementos del modelo de menú contextual actual.
#
# Filas Array de ServerMenus.Context.GetYokoItems(); si no hay modelo, una matriz vacía.

SUB Main()
    # Se lee el modelo existente.

    # Se lee el modelo existente.
    VAR entries = UO.GetContextMenu()
    FOR i = 0 TO GetArrayLength(entries)-1
        UO.Print(entries[i])
    NEXT
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se lee el modelo existente.

### Solicitar y leer más tarde

```vb
# Solicitar y leer más tarde
#
# Lee las cadenas de elementos del modelo de menú contextual actual.
#
# Filas Array de ServerMenus.Context.GetYokoItems(); si no hay modelo, una matriz vacía.

SUB Main()
    # 500 ms: pausa de ejemplo, no es garantía de respuesta del servidor; una matriz vacía es
    # aceptable.

    # 500 ms: pausa de ejemplo, no es garantía de respuesta del servidor; una matriz vacía es aceptable.
    UO.RequestContextMenu(UO.Self())
    WAIT(500)
    VAR entries = UO.GetContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 500 ms: pausa de ejemplo, no es garantía de respuesta del servidor; una matriz vacía es aceptable.

### Imagen antes de limpiar

```vb
# Imagen antes de limpiar
#
# Lee las cadenas de elementos del modelo de menú contextual actual.
#
# Filas Array de ServerMenus.Context.GetYokoItems(); si no hay modelo, una matriz vacía.

SUB Main()
    # La matriz guardada no desaparece después de borrar el modelo de menú.

    # La matriz guardada no desaparece después de borrar el modelo de menú.
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
    UO.Print(STR(GetArrayLength(entries)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La matriz guardada no desaparece después de borrar el modelo de menú.

---

[ru](API-UO-GetContextMenu) · [en](API-UO-GetContextMenu-en) · [uk](API-UO-GetContextMenu-uk) · [de](API-UO-GetContextMenu-de) · [fr](API-UO-GetContextMenu-fr) · [it](API-UO-GetContextMenu-it) · [es](API-UO-GetContextMenu-es) · [zh-tw](API-UO-GetContextMenu-zh-tw) · [ja](API-UO-GetContextMenu-ja) · [ko](API-UO-GetContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
