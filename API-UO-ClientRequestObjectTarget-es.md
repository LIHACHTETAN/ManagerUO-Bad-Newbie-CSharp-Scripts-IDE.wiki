# UO.ClientRequestObjectTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Abre una mira local para seleccionar manualmente un elemento o personaje.

## Sintaxis exacta

```text
UO.ClientRequestObjectTarget() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

## Comportamiento

- Se restablece el resultado anterior de este runtime. El comando regresa inmediatamente, sin esperar un clic.
- El resultado se lee hasta ClientTargetResponse después de WaitForClientTargetResponse o ClientTargetResponsePresent.
- Al detener un procedimiento en ejecución se elimina el alcance que le pertenece en el marco más cercano. Si otra solicitud ya ha reemplazado el cursor, cancelarla no se ve afectada.
- Una cruz de interfaz de cliente no se puede utilizar simultáneamente para dos selecciones manuales independientes. No inicie una nueva solicitud hasta que la anterior haya sido procesada.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Abre una mira local para seleccionar manualmente un elemento o personaje. En esta etapa se llama `RequestClientTarget`. Se restablece el resultado anterior de este runtime. El comando regresa inmediatamente, sin esperar un clic. El resultado se lee a través de ClientTargetResponse después de WaitForClientTargetResponse o ClientTargetResponsePresent. Al detener un procedimiento en ejecución se elimina el alcance que le pertenece en el marco más cercano. Si otra solicitud ya ha reemplazado el cursor, cancelarla no se ve afectada. Una cruz de interfaz de cliente no se puede utilizar simultáneamente para dos selecciones manuales independientes. No inicie una nueva solicitud hasta que la anterior haya sido procesada.

```csharp
case "clientrequestobjecttarget": bridge.RequestClientTarget(false); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. RequestClientTarget

El método `RequestClientTarget` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `ReleaseObjectSelection`.

```csharp
public void RequestClientTarget(bool tileTarget)
        {
            int request = Interlocked.Increment(ref _clientTargetRequest);
            _clientTargetResponsePresent = false;
            _clientTargetResponse = Array.Empty<int>();
            Invoke(() =>
            {
                _clientTargetCancellation.Unregister();
                Action<GameObject> callback = target =>
                {
                    if (request != Volatile.Read(ref _clientTargetRequest))
                        return;
                    _clientTargetCancellation.Unregister();
                    if (target == null || (!tileTarget && !(target is Entity)))
                        _clientTargetResponse = Array.Empty<int>();
                    else
                    {
                        int serial = target is Entity entity ? (int)entity.Serial : 0;
                        _clientTargetResponse = new[] { serial, (int)target.Graphic, target.X, target.Y, target.Z };
                    }
                    _clientTargetResponsePresent = true;
                };
                _world.TargetManager.SetTargeting(callback, 0, TargetType.Neutral);
                // Cancellation may run on a worker thread. Queue ownership-checked
                // cleanup without waiting for the game thread or clearing a newer cursor.
                _clientTargetCancellation = _cancellationToken.Register(
                    () => _manager.ReleaseObjectSelection(callback));
            });
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `RequestClientTarget`.

Resultado del comando externo: Unit: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.


## Ejemplos

### Selecciona un elemento o personaje

```vb
# Selecciona un elemento o personaje
#
# Abre una mira local para seleccionar manualmente un elemento o personaje.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real
# Unit.

SUB Main()
    # 5000: haga clic en tiempo de espera de espera en milisegundos. La nueva consulta restablece el
    # resultado anterior.
    # Una matriz de cinco campos indica el objeto seleccionado. result[0] - serial, no type.

    # 5000: haga clic en tiempo de espera de espera en milisegundos. La nueva consulta restablece el resultado anterior.
    UO.ClientRequestObjectTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Serial: ' + UO.Int2Hex(result[0]))
        ELSE
            UO.Print('Selection cancelled')
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 5000: haga clic en tiempo de espera de espera en milisegundos. La nueva consulta restablece el resultado anterior.
- Una matriz de cinco campos indica el objeto seleccionado. result[0] - serial, no type.

### Leer las coordenadas del mosaico seleccionado.

```vb
# Leer las coordenadas del mosaico seleccionado.
#
# Abre una mira local para seleccionar manualmente un elemento o personaje.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real
# Unit.

SUB Main()
    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. El mosaico mundial serial result[0] es igual a
    # 0.
    # Tipo, coordenadas y serial son campos separados. No hay ningún índice de capa estática en esta
    # matriz.

    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. El mosaico mundial serial result[0] es igual a 0.
    UO.ClientRequestTileTarget()
    IF UO.WaitForClientTargetResponse(5000) THEN
        VAR result = UO.ClientTargetResponse()
        IF GetArrayLength(result) = 5 THEN
            UO.Print('Type: ' + UO.Int2Hex(result[1]))
            UO.Print(STR(result[2]) + ',' + STR(result[3]) + ',' + STR(result[4]))
        END IF
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. El mosaico mundial serial result[0] es igual a 0.
- Tipo, coordenadas y serial son campos separados. No hay ningún índice de capa estática en esta matriz.

### Cancelar es una respuesta, pero no un objeto.

```vb
# Cancelar es una respuesta, pero no un objeto.
#
# Abre una mira local para seleccionar manualmente un elemento o personaje.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real
# Unit.

SUB Main()
    # CancelTarget cancela la selección local; callback devuelve un resultado vacío.
    # ClientTargetResponsePresent da 1, pero la longitud de la matriz es 0. No acceder a result[0]
    # sin comprobar la longitud.

    # CancelTarget cancela la selección local; callback devuelve un resultado vacío.
    UO.ClientRequestObjectTarget()
    UO.CancelTarget()
    IF UO.ClientTargetResponsePresent() THEN
        VAR result = UO.ClientTargetResponse()
        UO.Print('Fields: ' + STR(GetArrayLength(result)))
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- CancelTarget cancela la selección local; callback devuelve un resultado vacío.
- ClientTargetResponsePresent da 1, pero la longitud de la matriz es 0. No acceder a result[0] sin comprobar la longitud.

---

[ru](API-UO-ClientRequestObjectTarget) · [en](API-UO-ClientRequestObjectTarget-en) · [uk](API-UO-ClientRequestObjectTarget-uk) · [de](API-UO-ClientRequestObjectTarget-de) · [fr](API-UO-ClientRequestObjectTarget-fr) · [it](API-UO-ClientRequestObjectTarget-it) · [es](API-UO-ClientRequestObjectTarget-es) · [zh-tw](API-UO-ClientRequestObjectTarget-zh-tw) · [ja](API-UO-ClientRequestObjectTarget-ja) · [ko](API-UO-ClientRequestObjectTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
