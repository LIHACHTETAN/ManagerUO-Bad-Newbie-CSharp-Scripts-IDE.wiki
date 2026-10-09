# UO.LastStepQUsedDoor

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee o cambia manualmente la marca del intento de apertura de puerta con el último comando StepQ.

## Sintaxis exacta

```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

## Parámetros

- `value` — Entero opcional. Exactamente este número se almacena con el argumento; sin argumento, se realiza la lectura.

## Devuelve

Integer: marca guardada. El StepQ habitual lo restablece a 0 y, cuando moveOpenDoor está habilitado, escribe el resultado de TryOpenDoorForStep: 1 si se detecta un intento, 0 en caso contrario. El formulario manual permite otros números. Esta no es una puerta serial ni una confirmación de su apertura.

## Comportamiento

- El cheque no lee el estado de la puerta del servidor. La llamada alternativa OpenDoor no cambia la marca cero.
- Si StepQ falla antes de tiempo debido a la conexión/resistencia, el restablecimiento aún no se realiza, por lo que el valor anterior puede permanecer.
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Lee o cambia manualmente la marca del intento de apertura de la puerta con el último comando StepQ.

Formularios registrados:
```text
UO.LastStepQUsedDoor() -> Any
UO.LastStepQUsedDoor(value:Any) -> Any
```

El cheque no lee el estado de la puerta del servidor. La llamada de respaldo OpenDoor no cambia la marca cero.

Fragmento probado C#:
```csharp
case "laststepquseddoor":
                    if (arguments.Length > 0) state.LastStepUsedDoor = Arg(0);
                    return new InjectionValue(state.LastStepUsedDoor);
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

Integer: marca guardada. El StepQ habitual lo restablece a 0 y, cuando moveOpenDoor está habilitado, escribe el resultado de TryOpenDoorForStep: 1 si se detecta un intento, 0 en caso contrario. El formulario manual permite otros números. Esta no es una puerta serial ni una confirmación de su apertura.


## Ejemplos

### Leer marca

```vb
# Leer marca
#
# Lee o cambia manualmente la marca del intento de apertura de puerta con el último comando StepQ.
#
# Integer: marca guardada. El StepQ habitual lo restablece a 0 y cuando se enciende moveOpenDoor
# escribe el resultado TryOpenDoorForStep: 1 si se detecta un intento, 0 en caso contrario. formulario manual
# permite otros números. Esta no es una puerta serial ni una confirmación de su apertura.

SUB Main()
    # Sin argumentos, se lee el número almacenado.
    # No lo utilice como ID para UseObject.

    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Sin argumentos, se lee el número almacenado.
- No lo utilice como ID para UseObject.

### Reiniciar antes de intentar un paso

```vb
# Reiniciar antes de intentar un paso
#
# Lee o cambia manualmente la marca del intento de apertura de puerta con el último comando StepQ.
#
# Integer: marca guardada. El StepQ habitual lo restablece a 0 y cuando se enciende moveOpenDoor
# escribe el resultado TryOpenDoorForStep: 1 si se detecta un intento, 0 en caso contrario. formulario manual
# permite otros números. Esta no es una puerta serial ni una confirmación de su apertura.

SUB Main()
    # value=0 borra la marca anterior. direction=2 - E; run=FALSE.
    # El resultado StepQ y la marca de la puerta tienen significados diferentes.

    UO.LastStepQUsedDoor(0)
    VAR status = UO.StepQ(2, FALSE)
    UO.Print(STR(UO.LastStepQUsedDoor()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- value=0 borra la marca anterior. direction=2 - E; run=FALSE.
- El resultado StepQ y la marca de la puerta tienen significados diferentes.

### Guardar y restaurar marca

```vb
# Guardar y restaurar marca
#
# Lee o cambia manualmente la marca del intento de apertura de puerta con el último comando StepQ.
#
# Integer: marca guardada. El StepQ habitual lo restablece a 0 y cuando se enciende moveOpenDoor
# escribe el resultado TryOpenDoorForStep: 1 si se detecta un intento, 0 en caso contrario. formulario manual
# permite otros números. Esta no es una puerta serial ni una confirmación de su apertura.

SUB Main()
    # previous: valor guardado.
    # La recuperación manual no realiza ninguna acción en la puerta.

    VAR previous = UO.LastStepQUsedDoor()
    UO.LastStepQUsedDoor(0)
    UO.Print(STR(UO.LastStepQUsedDoor()))
    UO.LastStepQUsedDoor(previous)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- previous: valor guardado.
- La recuperación manual no realiza ninguna acción en la puerta.

---

[ru](API-UO-LastStepQUsedDoor) · [en](API-UO-LastStepQUsedDoor-en) · [uk](API-UO-LastStepQUsedDoor-uk) · [de](API-UO-LastStepQUsedDoor-de) · [fr](API-UO-LastStepQUsedDoor-fr) · [it](API-UO-LastStepQUsedDoor-it) · [es](API-UO-LastStepQUsedDoor-es) · [zh-tw](API-UO-LastStepQUsedDoor-zh-tw) · [ja](API-UO-LastStepQUsedDoor-ja) · [ko](API-UO-LastStepQUsedDoor-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
