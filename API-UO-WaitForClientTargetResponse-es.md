# UO.WaitForClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Espera a que se complete la selección local ClientRequestObjectTarget/ClientRequestTileTarget.

## Sintaxis exacta

```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

## Parámetros

- `MaxWaitTimeMS` — Tiempo máximo en milisegundos. 0 y valores negativos dan un cheque, sin esperar indefinidamente.

## Devuelve

Integer 1: ya se recibió una respuesta, incluida la cancelación; 0: el tiempo de espera ha expirado. Para 1, aún verifique la longitud de ClientTargetResponse. Con 0, el cursor en sí no se cierra automáticamente.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- La espera se produce en el hilo del script a intervalos de hasta 25 ms y se interrumpe al detener el script.
- Sin el ClientRequest* anterior no se inicia una nueva selección.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Espera a que se complete la selección local ClientRequestObjectTarget/ClientRequestTileTarget.

Formularios registrados:
```text
UO.WaitForClientTargetResponse(MaxWaitTimeMS:Any) -> Any
```

La espera ocurre en el hilo del script a intervalos de hasta 25 ms y se interrumpe al detener el script.

Fragmento probado C#:
```csharp
case "waitforclienttargetresponse": return new InjectionValue(bridge.WaitForClientTargetResponse(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. WaitForClientTargetResponse

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Sin el ClientRequest* anterior no se inicia una nueva selección.

Fragmento probado C#:
```csharp
public int WaitForClientTargetResponse(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (_clientTargetResponsePresent) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitForClientTargetResponse`.

Integer 1: ya se recibió una respuesta, incluida la cancelación; 0: el tiempo de espera ha expirado. Para 1, aún verifique la longitud de ClientTargetResponse. Con 0, el cursor en sí no se cierra automáticamente.


## Ejemplos

### Selecciona un elemento o personaje

```vb
# Selecciona un elemento o personaje
#
# Espera a que se complete la selección local ClientRequestObjectTarget/ClientRequestTileTarget.
#
# Integer 1: ya se recibió una respuesta, incluida la cancelación; 0: el tiempo de espera ha expirado. Con 1 es todo igual
# compruebe la longitud ClientTargetResponse. Con 0, el cursor en sí no se cierra automáticamente.

SUB Main()
    # 5000: haga clic en tiempo de espera de espera en milisegundos. La nueva consulta restablece el resultado anterior.
    # Una matriz de cinco campos indica el objeto seleccionado. result[0] - serial, no type.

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
# Espera a que se complete la selección local ClientRequestObjectTarget/ClientRequestTileTarget.
#
# Integer 1: ya se recibió una respuesta, incluida la cancelación; 0: el tiempo de espera ha expirado. Con 1 es todo igual
# compruebe la longitud ClientTargetResponse. Con 0, el cursor en sí no se cierra automáticamente.

SUB Main()
    # result[1] - graphic, result[2]/[3]/[4] - X/Y/Z. El mosaico mundial serial result[0] es igual a 0.
    # Tipo, coordenadas y serial son campos separados. No hay ningún índice de capa estática en esta matriz.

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
# Espera a que se complete la selección local ClientRequestObjectTarget/ClientRequestTileTarget.
#
# Integer 1: ya se recibió una respuesta, incluida la cancelación; 0: el tiempo de espera ha expirado. Con 1 es todo igual
# compruebe la longitud ClientTargetResponse. Con 0, el cursor en sí no se cierra automáticamente.

SUB Main()
    # CancelTarget cancela la selección local; callback devuelve un resultado vacío.
    # ClientTargetResponsePresent da 1, pero la longitud de la matriz es 0. No acceda a result[0] sin
    # controles de longitud.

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

[ru](API-UO-WaitForClientTargetResponse) · [en](API-UO-WaitForClientTargetResponse-en) · [uk](API-UO-WaitForClientTargetResponse-uk) · [de](API-UO-WaitForClientTargetResponse-de) · [fr](API-UO-WaitForClientTargetResponse-fr) · [it](API-UO-WaitForClientTargetResponse-it) · [es](API-UO-WaitForClientTargetResponse-es) · [zh-tw](API-UO-WaitForClientTargetResponse-zh-tw) · [ja](API-UO-WaitForClientTargetResponse-ja) · [ko](API-UO-WaitForClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
