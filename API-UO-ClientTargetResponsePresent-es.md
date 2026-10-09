# UO.ClientTargetResponsePresent

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Comprueba si se recibió una respuesta a la última solicitud de selección local.

## Sintaxis exacta

```text
UO.ClientTargetResponsePresent() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer 1 - callback ya respondió, incluida la cancelación; 0: la nueva selección aún no se ha completado. El valor 1 no garantiza la existencia del objeto: cuando se cancela, ClientTargetResponse devuelve un Array vacío.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- No significa la presencia de una vista del servidor y no describe la cola WaitTarget.
- Leer el resultado no borra este indicador; se restablece con el siguiente ClientRequest*.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Comprueba si se recibió una respuesta a la última solicitud de selección local. En esta etapa se llama `ClientTargetResponsePresent`. No significa la presencia de una vista del servidor y no describe la cola WaitTarget. Leer el resultado no borra este indicador; se restablece con el siguiente ClientRequest*.

```csharp
case "clienttargetresponsepresent": return new InjectionValue(bridge.ClientTargetResponsePresent());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponsePresent

El método `ClientTargetResponsePresent` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int ClientTargetResponsePresent() => _clientTargetResponsePresent ? 1 : 0;
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ClientTargetResponsePresent`.

Resultado del comando externo: Integer 1 - callback ya respondió, incluida la cancelación; 0: la nueva selección aún no se ha completado. El valor 1 no garantiza la existencia del objeto: cuando se cancela, ClientTargetResponse devuelve un Array vacío.


## Ejemplos

### Selecciona un elemento o personaje

```vb
# Selecciona un elemento o personaje
#
# Comprueba si se recibió una respuesta a la última solicitud de selección local.
#
# Integer 1 - callback ya respondió, incluida la cancelación; 0: la nueva selección aún no se ha
# completado. El valor 1 no garantiza la existencia del objeto: cuando se cancela,
# ClientTargetResponse devuelve un Array vacío.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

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
# Comprueba si se recibió una respuesta a la última solicitud de selección local.
#
# Integer 1 - callback ya respondió, incluida la cancelación; 0: la nueva selección aún no se ha
# completado. El valor 1 no garantiza la existencia del objeto: cuando se cancela,
# ClientTargetResponse devuelve un Array vacío.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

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
# Comprueba si se recibió una respuesta a la última solicitud de selección local.
#
# Integer 1 - callback ya respondió, incluida la cancelación; 0: la nueva selección aún no se ha
# completado. El valor 1 no garantiza la existencia del objeto: cuando se cancela,
# ClientTargetResponse devuelve un Array vacío.
#
# Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE
# THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0
# THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir
# la acción o leer un estado cambiado.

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

[ru](API-UO-ClientTargetResponsePresent) · [en](API-UO-ClientTargetResponsePresent-en) · [uk](API-UO-ClientTargetResponsePresent-uk) · [de](API-UO-ClientTargetResponsePresent-de) · [fr](API-UO-ClientTargetResponsePresent-fr) · [it](API-UO-ClientTargetResponsePresent-it) · [es](API-UO-ClientTargetResponsePresent-es) · [zh-tw](API-UO-ClientTargetResponsePresent-zh-tw) · [ja](API-UO-ClientTargetResponsePresent-ja) · [ko](API-UO-ClientTargetResponsePresent-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
