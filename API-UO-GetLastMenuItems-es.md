# UO.GetLastMenuItems

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee los elementos del menú del servidor antiguo ya abierto.

## Sintaxis exacta

```text
UO.GetLastMenuItems() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Líneas Array. Líneas de nombre/descripción del artículo GetYokoItems. La falta de un menú adecuado da como resultado una matriz vacía.

## Comportamiento

- Se selecciona el último menú de la foto ServerMenus. El comando no abre el menú, no pone hook y no selecciona el elemento. Este no es un menú contextual ni un servidor normal gump.
- El orden corresponde a los puntos del modelo. La lista es una instantánea; Los cambios de menú posteriores no actualizan la matriz guardada.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee los elementos del menú del servidor antiguo ya abierto. En esta etapa se llama `GetLastMenuItems`. Se selecciona el último menú de la instantánea ServerMenus. El comando no abre el menú, no pone hook y no selecciona el elemento. Este no es un menú contextual ni un servidor gump normal. El orden corresponde a los puntos del modelo. La lista es una instantánea; Los cambios de menú posteriores no actualizan la matriz guardada.

```csharp
case "getlastmenuitems": return StringArray(bridge.GetLastMenuItems());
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

#### 4. GetLastMenuItems

El método `GetLastMenuItems` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string[] GetLastMenuItems() => Invoke(() => _world.ServerMenus.Snapshot().LastOrDefault()?.GetYokoItems() ?? Array.Empty<string>());
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetLastMenuItems`.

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

Resultado del comando externo: líneas Array. Líneas de nombre/descripción del artículo GetYokoItems. La falta de un menú adecuado da como resultado una matriz vacía.


## Ejemplos

### Mostrar todos los artículos

```vb
# Mostrar todos los artículos
#
# Lee los elementos del menú del servidor antiguo ya abierto.
#
# Líneas Array. Líneas de nombre/descripción del artículo GetYokoItems. La falta de un menú
# adecuado da como resultado una matriz vacía.

SUB Main()
    # Una matriz vacía es segura para bucles.

    # Una matriz vacía es segura para bucles.
    VAR items = UO.GetLastMenuItems()
    FOR i = 0 TO GetArrayLength(items)-1
        UO.Print(items[i])
    NEXT
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Una matriz vacía es segura para bucles.

### primer punto

```vb
# primer punto
#
# Lee los elementos del menú del servidor antiguo ya abierto.
#
# Líneas Array. Líneas de nombre/descripción del artículo GetYokoItems. La falta de un menú
# adecuado da como resultado una matriz vacía.

SUB Main()
    # El índice 0 se lee sólo después de comprobar el tamaño.

    # El índice 0 se lee sólo después de comprobar el tamaño.
    VAR items = UO.GetLastMenuItems()
    IF GetArrayLength(items) > 0 THEN
        UO.Print(items[0])
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El índice 0 se lee sólo después de comprobar el tamaño.

### Guardar instantánea antes de cerrar

```vb
# Guardar instantánea antes de cerrar
#
# Lee los elementos del menú del servidor antiguo ya abierto.
#
# Líneas Array. Líneas de nombre/descripción del artículo GetYokoItems. La falta de un menú
# adecuado da como resultado una matriz vacía.

SUB Main()
    # La matriz permanece disponible después de cancelar el menú del servidor.

    # La matriz permanece disponible después de cancelar el menú del servidor.
    VAR items = UO.GetLastMenuItems()
    UO.CloseMenu()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La matriz permanece disponible después de cancelar el menú del servidor.

---

[ru](API-UO-GetLastMenuItems) · [en](API-UO-GetLastMenuItems-en) · [uk](API-UO-GetLastMenuItems-uk) · [de](API-UO-GetLastMenuItems-de) · [fr](API-UO-GetLastMenuItems-fr) · [it](API-UO-GetLastMenuItems-it) · [es](API-UO-GetLastMenuItems-es) · [zh-tw](API-UO-GetLastMenuItems-zh-tw) · [ja](API-UO-GetLastMenuItems-ja) · [ko](API-UO-GetLastMenuItems-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
