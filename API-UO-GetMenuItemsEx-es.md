# UO.GetMenuItemsEx

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee los elementos del menú del servidor antiguo ya abierto.

## Sintaxis exacta

```text
UO.GetMenuItemsEx(Caption:Any) -> Any
```

## Parámetros

- `Caption` — Subcadena del título del menú del servidor antiguo; buscar OrdinalIgnoreCase. Una línea vacía coincide con cualquier encabezado.

## Devuelve

Líneas Array. Las líneas graphicHex|hueHex|index|name, por ejemplo 0x0001|0x0000|1|choice. La falta de un menú adecuado da como resultado una matriz vacía.

## Comportamiento

- Se selecciona el último menú que no sea Disposed con una subcadena de título coincidente. El comando no abre el menú, no pone hook y no selecciona el elemento. Este no es un menú contextual ni un servidor normal gump.
- El orden corresponde a los puntos del modelo. La lista es una instantánea; Los cambios de menú posteriores no actualizan la matriz guardada.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee los elementos del menú del servidor antiguo ya abierto. En esta etapa se llama `GetMenuItems`. Se selecciona el último menú que no sea Disposed con una subcadena de título coincidente. El comando no abre el menú, no pone hook y no selecciona el elemento. Este no es un menú contextual ni un servidor gump normal. El orden corresponde a los puntos del modelo. La lista es una instantánea; Los cambios de menú posteriores no actualizan la matriz guardada.

```csharp
case "getmenuitemsex": return StringArray(bridge.GetMenuItems(Text(0), true));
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

#### 4. GetMenuItems

El método `GetMenuItems` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public string[] GetMenuItems(string caption, bool extended) => Invoke(() =>
        {
            SessionMenu menu = _world.ServerMenus.Snapshot().LastOrDefault(value => !value.IsDisposed
                && value.YokoCaption.IndexOf(caption ?? string.Empty, StringComparison.OrdinalIgnoreCase) >= 0);
            return menu == null ? Array.Empty<string>() : extended ? menu.GetYokoItemsEx() : menu.GetYokoItems();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetMenuItems`.

#### 5. GetYokoItemsEx

El método `GetYokoItemsEx` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
internal string[] GetYokoItemsEx() => Items.Select(i => $"0x{i.Graphic:X4}|0x{i.Hue:X4}|{i.Index}|{i.Name}").ToArray();
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/SessionMenus.cs`; función `GetYokoItemsEx`.

Resultado del comando externo: líneas Array. Las líneas graphicHex|hueHex|index|name, por ejemplo 0x0001|0x0000|1|choice. La falta de un menú adecuado da como resultado una matriz vacía.


## Ejemplos

### Mostrar todos los artículos

```vb
# Mostrar todos los artículos
#
# Lee los elementos del menú del servidor antiguo ya abierto.
#
# Líneas Array. Las líneas graphicHex|hueHex|index|name, por ejemplo 0x0001|0x0000|1|choice. La
# falta de un menú adecuado da como resultado una matriz vacía.

SUB Main()
    # Una matriz vacía es segura para bucles.

    # Una matriz vacía es segura para bucles.
    VAR items = UO.GetMenuItemsEx('')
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
# Líneas Array. Las líneas graphicHex|hueHex|index|name, por ejemplo 0x0001|0x0000|1|choice. La
# falta de un menú adecuado da como resultado una matriz vacía.

SUB Main()
    # El índice 0 se lee sólo después de comprobar el tamaño.

    # El índice 0 se lee sólo después de comprobar el tamaño.
    VAR items = UO.GetMenuItemsEx('')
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
# Líneas Array. Las líneas graphicHex|hueHex|index|name, por ejemplo 0x0001|0x0000|1|choice. La
# falta de un menú adecuado da como resultado una matriz vacía.

SUB Main()
    # La matriz permanece disponible después de cancelar el menú del servidor.

    # La matriz permanece disponible después de cancelar el menú del servidor.
    VAR items = UO.GetMenuItemsEx('')
    UO.CloseMenu()
    UO.Print(STR(GetArrayLength(items)))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La matriz permanece disponible después de cancelar el menú del servidor.

---

[ru](API-UO-GetMenuItemsEx) · [en](API-UO-GetMenuItemsEx-en) · [uk](API-UO-GetMenuItemsEx-uk) · [de](API-UO-GetMenuItemsEx-de) · [fr](API-UO-GetMenuItemsEx-fr) · [it](API-UO-GetMenuItemsEx-it) · [es](API-UO-GetMenuItemsEx-es) · [zh-tw](API-UO-GetMenuItemsEx-zh-tw) · [ja](API-UO-GetMenuItemsEx-ja) · [ko](API-UO-GetMenuItemsEx-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
