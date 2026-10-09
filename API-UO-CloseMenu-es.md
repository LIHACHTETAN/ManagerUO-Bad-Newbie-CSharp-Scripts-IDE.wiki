# UO.CloseMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cancela todos los menús del servidor antiguo activo a través de CancelForYoko.

## Sintaxis exacta

```text
UO.CloseMenu() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Itera a través de la instantánea ServerMenus y descarta cada modelo. No elimina menu hooks automático y no cierra ventanas aleatorias gump/interface.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Cancela todos los menús del servidor antiguo activo a través de CancelForYoko. En esta etapa se llama `CloseMenu`. Itera a través de la instantánea ServerMenus y descarta cada modelo. No elimina menu hooks automático y no cierra ventanas aleatorias gump/interface.

```csharp
case "closemenu": bridge.CloseMenu(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. CloseMenu

El método `CloseMenu` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void CloseMenu() => Invoke(() =>
        {
            foreach (SessionMenu menu in _world.ServerMenus.Snapshot())
                menu.CancelForYoko();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CloseMenu`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Cancelar menús abiertos

```vb
# Cancelar menús abiertos
#
# Cancela todos los menús del servidor antiguo activo a través de CancelForYoko.
#
# Unit: no hay valor de retorno.

SUB Main()
    # La cancelación se aplica a los menús antiguos de MenuGump/servidor.

    # La cancelación se aplica a los menús antiguos de MenuGump/servidor.
    UO.CloseMenu()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La cancelación se aplica a los menús antiguos de MenuGump/servidor.

### Eliminar hooks y cancelar menú

```vb
# Eliminar hooks y cancelar menú
#
# Cancela todos los menús del servidor antiguo activo a través de CancelForYoko.
#
# Unit: no hay valor de retorno.

SUB Main()
    # La selección automática y los menús abiertos se manejan mediante comandos separados.

    # La selección automática y los menús abiertos se manejan mediante comandos separados.
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La selección automática y los menús abiertos se manejan mediante comandos separados.

### Cancelar después de ver

```vb
# Cancelar después de ver
#
# Cancela todos los menús del servidor antiguo activo a través de CancelForYoko.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Se guarda una instantánea de la lista en items incluso después de cancelar el menú.

    # Se guarda una instantánea de la lista en items incluso después de cancelar el menú.
    VAR items = UO.GetLastMenuItems()
    UO.Print(STR(GetArrayLength(items)))
    UO.CloseMenu()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Se guarda una instantánea de la lista en items incluso después de cancelar el menú.

---

[ru](API-UO-CloseMenu) · [en](API-UO-CloseMenu-en) · [uk](API-UO-CloseMenu-uk) · [de](API-UO-CloseMenu-de) · [fr](API-UO-CloseMenu-fr) · [it](API-UO-CloseMenu-it) · [es](API-UO-CloseMenu-es) · [zh-tw](API-UO-CloseMenu-zh-tw) · [ja](API-UO-CloseMenu-ja) · [ko](API-UO-CloseMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
