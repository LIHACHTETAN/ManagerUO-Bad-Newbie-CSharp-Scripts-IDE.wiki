# UO.CancelAllMenuHooks

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina todos los menús del servidor cliente antiguo hooks automáticos registrados.

## Sintaxis exacta

```text
UO.CancelAllMenuHooks() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Llama al administrador ClearMenuHooks. Elimina reglas de selección únicas y persistentes, incluidas AutoMenu y WaitMenu. Este comando no cierra los menús ya abiertos; Para ello se utiliza CloseMenu.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Elimina todos los menús del servidor cliente antiguo hooks automáticos registrados. En esta etapa se llama `ClearMenuHooks`. Llama al administrador ClearMenuHooks. Elimina reglas de selección únicas y persistentes, incluidas AutoMenu y WaitMenu. Este comando no cierra los menús ya abiertos; Para ello se utiliza CloseMenu.

```csharp
case "cancelallmenuhooks": bridge.ClearMenuHooks(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ClearMenuHooks

El método `ClearMenuHooks` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void ClearMenuHooks() => Invoke(_manager.ClearMenuHooks);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ClearMenuHooks`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Eliminar todo hooks

```vb
# Eliminar todo hooks
#
# Elimina todos los menús del servidor cliente antiguo hooks automáticos registrados.
#
# Unit: no hay valor de retorno.

SUB Main()
    # La eliminación se aplica a todo el conjunto de clientes menu hooks.

    # La eliminación se aplica a todo el conjunto de clientes menu hooks.
    UO.CancelAllMenuHooks()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- La eliminación se aplica a todo el conjunto de clientes menu hooks.

### Restringir acción AutoMenu

```vb
# Restringir acción AutoMenu
#
# Elimina todos los menús del servidor cliente antiguo hooks automáticos registrados.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Hook se elimina inmediatamente; Los menús futuros coincidentes ya no se seleccionan
    # automáticamente.

    # Hook se elimina inmediatamente; Los menús futuros coincidentes ya no se seleccionan automáticamente.
    UO.AutoMenu('Choose material', 'Iron')
    UO.CancelAllMenuHooks()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Hook se elimina inmediatamente; Los menús futuros coincidentes ya no se seleccionan automáticamente.

### Detener la selección automática y cerrar el menú

```vb
# Detener la selección automática y cerrar el menú
#
# Elimina todos los menús del servidor cliente antiguo hooks automáticos registrados.
#
# Unit: no hay valor de retorno.

SUB Main()
    # El primer comando elimina hooks; el segundo cancela por separado los menús antiguos abiertos.

    # El primer comando elimina hooks; el segundo cancela por separado los menús antiguos abiertos.
    UO.CancelAllMenuHooks()
    UO.CloseMenu()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El primer comando elimina hooks; el segundo cancela por separado los menús antiguos abiertos.

---

[ru](API-UO-CancelAllMenuHooks) · [en](API-UO-CancelAllMenuHooks-en) · [uk](API-UO-CancelAllMenuHooks-uk) · [de](API-UO-CancelAllMenuHooks-de) · [fr](API-UO-CancelAllMenuHooks-fr) · [it](API-UO-CancelAllMenuHooks-it) · [es](API-UO-CancelAllMenuHooks-es) · [zh-tw](API-UO-CancelAllMenuHooks-zh-tw) · [ja](API-UO-CancelAllMenuHooks-ja) · [ko](API-UO-CancelAllMenuHooks-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
