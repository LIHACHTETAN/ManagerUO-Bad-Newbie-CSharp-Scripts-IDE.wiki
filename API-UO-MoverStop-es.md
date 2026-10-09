# UO.MoverStop

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Detiene la ruta automática Pathfinder.

## Sintaxis exacta

```text
UO.MoverStop() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número de pasos.

## Comportamiento

- Elimina el movimiento automático local. Los pasos ya enviados y las confirmaciones del servidor no se recuperan.
- Esto no es TerminateAll: continúa la ejecución de las líneas restantes del script y otros procedimientos.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Detiene la ruta automática Pathfinder.

Formularios registrados:
```text
UO.MoverStop() -> Unit
```

Elimina el movimiento automático local. Los pasos ya enviados y las confirmaciones del servidor no se recuperan.

Fragmento probado C#:
```csharp
case "moverstop": bridge.StopMoving(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. StopMoving

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Esto no es TerminateAll: continúa la ejecución de las líneas restantes del script y otros procedimientos.

Fragmento probado C#:
```csharp
public void StopMoving() => Invoke(() =>
        {
            _manager.StopFollowing();
            _world.Player?.Pathfinder.StopAutoWalk();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `StopMoving`.

Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false ni el número de pasos.


## Ejemplos

### Eliminar ruta

```vb
# Eliminar ruta
#
# Detiene la ruta automática Pathfinder.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false y no es un número
# pasos.

SUB Main()
    # No hay argumentos.
    # El comando no devuelve un código de éxito.

    UO.MoverStop()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos.
- El comando no devuelve un código de éxito.

### Deténgase solo cuando la ruta esté activa

```vb
# Deténgase solo cuando la ruta esté activa
#
# Detiene la ruta automática Pathfinder.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false y no es un número
# pasos.

SUB Main()
    # Move() lee el movimiento automático.
    # Print: mensaje de script local; No es una confirmación del servidor.

    IF UO.Move() THEN
        UO.MoverStop()
        UO.Print('Route stopped')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Move() lee el movimiento automático.
- Print: mensaje de script local; No es una confirmación del servidor.

### Deje de moverse y verifique la posición.

```vb
# Deje de moverse y verifique la posición.
#
# Detiene la ruta automática Pathfinder.
#
# Unit: no hay valor de retorno. Llame en una línea separada; esto no es true/false y no es un número
# pasos.

SUB Main()
    # WAIT=100 ms permite al cliente procesar los siguientes eventos.
    # Después de detenerse, las coordenadas se leen por separado; El retraso no garantiza la recepción de toda la red.
    # confirmaciones.

    UO.MoverStop()
    WAIT(100)
    UO.Print(STR(UO.GetX()) + ',' + STR(UO.GetY()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- WAIT=100 ms permite al cliente procesar los siguientes eventos.
- Después de detenerse, las coordenadas se leen por separado; el retraso no garantiza la recepción de todos los acuses de recibo de la red.

---

[ru](API-UO-MoverStop) · [en](API-UO-MoverStop-en) · [uk](API-UO-MoverStop-uk) · [de](API-UO-MoverStop-de) · [fr](API-UO-MoverStop-fr) · [it](API-UO-MoverStop-it) · [es](API-UO-MoverStop-es) · [zh-tw](API-UO-MoverStop-zh-tw) · [ja](API-UO-MoverStop-ja) · [ko](API-UO-MoverStop-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
