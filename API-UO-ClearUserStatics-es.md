# UO.ClearUserStatics

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina todas las entradas de usuario static runtime y los objetos del administrador estático local.

## Sintaxis exacta

```text
UO.ClearUserStatics() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno.

## Comportamiento

- Se borran los objetos State.UserStatics y del administrador. Los archivos de mapas cargados y los elementos reales del servidor no se eliminan.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Elimina todas las entradas de usuario static runtime y los objetos del administrador estático local. En esta etapa se llama `ClearUserStatics`. El estado de `UserStatics` es leído o cambiado. Se borran los objetos State.UserStatics y del administrador. Los archivos de mapas cargados y los elementos reales del servidor no se eliminan.

```csharp
case "clearuserstatics": state.UserStatics.Clear(); bridge.ClearUserStatics(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ClearUserStatics

El método `ClearUserStatics` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void ClearUserStatics() => Invoke(_manager.ClearUserStatics);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ClearUserStatics`.

Resultado del comando externo: Unit: sin valor de retorno.


## Ejemplos

### Estado claro

```vb
# Estado claro
#
# Elimina todas las entradas de usuario static runtime y los objetos del administrador estático
# local.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Elimina todas las entradas de usuario static runtime y los objetos del administrador estático
    # local.

    # Elimina todas las entradas de usuario static runtime y los objetos del administrador estático local.
    UO.ClearUserStatics()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Elimina todas las entradas de usuario static runtime y los objetos del administrador estático local.

### Borrar después de la configuración

```vb
# Borrar después de la configuración
#
# Elimina todas las entradas de usuario static runtime y los objetos del administrador estático
# local.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Agregue una estática local en la celda actual y luego elimine todas las estáticas
    # personalizadas.

    # Agregue una estática local en la celda actual y luego elimine todas las estáticas personalizadas.
    VAR localStatic = UO.AddUserStatic(0x0CCA,UO.GetX(),UO.GetY(),UO.GetZ(),0,UO.WorldNum())
    UO.ClearUserStatics()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Agregue una estática local en la celda actual y luego elimine todas las estáticas personalizadas.

### Relimpieza

```vb
# Relimpieza
#
# Elimina todas las entradas de usuario static runtime y los objetos del administrador estático
# local.
#
# Unit: no hay valor de retorno.

SUB Main()
    # Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

    # Borrar un conjunto vacío es aceptable y no crea una nueva configuración.
    UO.ClearUserStatics()
    UO.ClearUserStatics()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

---

[ru](API-UO-ClearUserStatics) · [en](API-UO-ClearUserStatics-en) · [uk](API-UO-ClearUserStatics-uk) · [de](API-UO-ClearUserStatics-de) · [fr](API-UO-ClearUserStatics-fr) · [it](API-UO-ClearUserStatics-it) · [es](API-UO-ClearUserStatics-es) · [zh-tw](API-UO-ClearUserStatics-zh-tw) · [ja](API-UO-ClearUserStatics-ja) · [ko](API-UO-ClearUserStatics-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
