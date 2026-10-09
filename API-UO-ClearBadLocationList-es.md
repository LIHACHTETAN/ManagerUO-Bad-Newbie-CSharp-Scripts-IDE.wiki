# UO.ClearBadLocationList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Elimina todos los pares guardados por SetBadLocation.

## Sintaxis exacta

```text
UO.ClearBadLocationList() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número de pasos.

## Comportamiento

- No cambia el mapa, los personajes ni los obstáculos en el servidor. Sólo se borra la lista de aplicaciones runtime.
- La matriz de ruta ya recibida y la instantánea de las prohibiciones de la ruta en ejecución no se modifican. Para obtener un nuevo resultado, repita la solicitud de trayectoria o inicie el movimiento nuevamente. La lista SetBadObject se borra por separado.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Elimina todos los pares guardados por SetBadLocation. El estado de `BadLocations` es leído o cambiado. No cambia el mapa, los personajes ni los obstáculos en el servidor. Sólo se borra la lista de aplicaciones runtime. La matriz de ruta ya recibida y la instantánea de las prohibiciones de la ruta en ejecución no se modifican. Para obtener un nuevo resultado, repita la solicitud de trayectoria o inicie el movimiento nuevamente. La lista SetBadObject se borra por separado.

```csharp
case "clearbadlocationlist": state.BadLocations.Clear(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Resultado del comando externo: Unit: sin valor de retorno. Llame en una línea separada; esto no es true/false ni el número de pasos.


## Ejemplos

### Borrar lista

```vb
# Borrar lista
#
# Elimina todos los pares guardados por SetBadLocation.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número
# de pasos.

SUB Main()
    # No hay parámetros.
    # No hay valor de retorno.

    # No hay parámetros.
    UO.ClearBadLocationList()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay parámetros.
- No hay valor de retorno.

### Iniciar un nuevo conjunto de prohibiciones.

```vb
# Iniciar un nuevo conjunto de prohibiciones.
#
# Elimina todos los pares guardados por SetBadLocation.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número
# de pasos.

SUB Main()
    # Primero se eliminan los pares anteriores y luego se agrega uno nuevo.
    # No se trata de un obstáculo físico ni de un cambio en la tarjeta de cliente.

    # Primero se eliminan los pares anteriores y luego se agrega uno nuevo.
    UO.ClearBadLocationList()
    UO.SetBadLocation(1445, 1690)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Primero se eliminan los pares anteriores y luego se agrega uno nuevo.
- No se trata de un obstáculo físico ni de un cambio en la tarjeta de cliente.

### Repetir el cálculo después de la limpieza.

```vb
# Repetir el cálculo después de la limpieza.
#
# Elimina todos los pares guardados por SetBadLocation.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número
# de pasos.

SUB Main()
    # El objetivo son cuatro celdas al este, Optimized=TRUE, Accuracy=0.
    # Una matriz vacía después de la limpieza puede deberse a una obstrucción común o a un límite de
    # búsqueda.

    # El objetivo son cuatro celdas al este, Optimized=TRUE, Accuracy=0.
    UO.ClearBadLocationList()
    VAR path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), TRUE, 0)
    IF GetArrayLength(path) == 0 THEN
        UO.Print("No complete path under current constraints")
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El objetivo son cuatro celdas al este, Optimized=TRUE, Accuracy=0.
- Una matriz vacía después de la limpieza puede deberse a una obstrucción común o a un límite de búsqueda.

---

[ru](API-UO-ClearBadLocationList) · [en](API-UO-ClearBadLocationList-en) · [uk](API-UO-ClearBadLocationList-uk) · [de](API-UO-ClearBadLocationList-de) · [fr](API-UO-ClearBadLocationList-fr) · [it](API-UO-ClearBadLocationList-it) · [es](API-UO-ClearBadLocationList-es) · [zh-tw](API-UO-ClearBadLocationList-zh-tw) · [ja](API-UO-ClearBadLocationList-ja) · [ko](API-UO-ClearBadLocationList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
