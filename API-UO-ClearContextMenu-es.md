# UO.ClearContextMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina el modelo de menú contextual local actual.

## Sintaxis exacta

```text
UO.ClearContextMenu() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Llama a Dispose desde ServerMenus.Context si hay modelo; Es posible que aparezca un nuevo menú del servidor después de la siguiente solicitud. Esto no es CloseMenu.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Elimina el modelo de menú contextual local actual. En esta etapa se llama `ClearContextMenu`. Llama a Dispose desde ServerMenus.Context si hay modelo; Es posible que aparezca un nuevo menú del servidor después de la siguiente solicitud. Esto no es CloseMenu.

```csharp
case "clearcontextmenu": bridge.ClearContextMenu(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ClearContextMenu

El método `ClearContextMenu` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void ClearContextMenu() => Invoke(() => _world.ServerMenus.Context?.Dispose());
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ClearContextMenu`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Estado claro

```vb
# Estado claro
#
# Elimina el modelo de menú contextual local actual.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Elimina el modelo de menú contextual local actual.

    # Elimina el modelo de menú contextual local actual.
    UO.ClearContextMenu()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Elimina el modelo de menú contextual local actual.

### Borrar después de la configuración

```vb
# Borrar después de la configuración
#
# Elimina el modelo de menú contextual local actual.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Elimine el menú contextual local después de leer la instantánea.

    # Elimine el menú contextual local después de leer la instantánea.
    VAR entries = UO.GetContextMenu()
    UO.ClearContextMenu()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Elimine el menú contextual local después de leer la instantánea.

### Relimpieza

```vb
# Relimpieza
#
# Elimina el modelo de menú contextual local actual.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

    # Borrar un conjunto vacío es aceptable y no crea una nueva configuración.
    UO.ClearContextMenu()
    UO.ClearContextMenu()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

---

[ru](API-UO-ClearContextMenu) · [en](API-UO-ClearContextMenu-en) · [uk](API-UO-ClearContextMenu-uk) · [de](API-UO-ClearContextMenu-de) · [fr](API-UO-ClearContextMenu-fr) · [it](API-UO-ClearContextMenu-it) · [es](API-UO-ClearContextMenu-es) · [zh-tw](API-UO-ClearContextMenu-zh-tw) · [ja](API-UO-ClearContextMenu-ja) · [ko](API-UO-ClearContextMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
