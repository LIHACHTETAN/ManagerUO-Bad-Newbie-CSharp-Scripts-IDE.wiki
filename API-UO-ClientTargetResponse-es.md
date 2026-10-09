# UO.ClientTargetResponse

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Copia el resultado del último ClientRequest* local a una matriz.

## Sintaxis exacta

```text
UO.ClientTargetResponse() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Array de cinco Integer: [0]=serial objeto (0 cerca del suelo/estático), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Se devuelve una matriz vacía antes de la selección, después de restablecerla mediante una nueva solicitud o tras una cancelación o selección inapropiada. Faltan hue, map, índice de capa estática y atributo land/static. Este no es un objeto con campos con nombre.

## Comportamiento

- La lectura no consume el resultado: se puede volver a leer. El nuevo ClientRequest* lo reemplaza.
- Siempre verifique GetArrayLength(result)=5 antes de acceder a los índices.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Copia el resultado del último ClientRequest* local a una matriz. En esta etapa se llama `ClientTargetResponse`. La lectura no consume el resultado: se puede volver a leer. El nuevo ClientRequest* lo reemplaza. Siempre verifique GetArrayLength(result)=5 antes de acceder a los índices.

```csharp
case "clienttargetresponse":
                    return new InjectionValue(bridge.ClientTargetResponse().Select(value => new InjectionValue(value)).ToArray());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. ClientTargetResponse

El método `ClientTargetResponse` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int[] ClientTargetResponse() => _clientTargetResponse.ToArray();
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `ClientTargetResponse`.

Resultado del comando externo: Array de cinco Integer: [0]=serial objeto (0 cerca del suelo/estático), [1]=graphic/type, [2]=X, [3]=Y, [4]=Z. Se devuelve una matriz vacía antes de la selección, después de restablecerla mediante una nueva solicitud o tras una cancelación o selección inapropiada. Faltan hue, map, índice de capa estática y atributo land/static. Este no es un objeto con campos con nombre.


## Ejemplos

### Selecciona un elemento o personaje

```vb
# Selecciona un elemento o personaje
#
# Copia el resultado del último ClientRequest* local a una matriz.
#
# Array de cinco Integer: [0]=serial objeto (0 cerca del suelo/estático), [1]=graphic/type,
# [2]=X, [3]=Y, [4]=Z. Se devuelve una matriz vacía antes de la selección, después de
# restablecerla mediante una nueva solicitud o tras una cancelación o selección inapropiada.
# Faltan hue, map, índice de capa estática y atributo land/static. Este no es un objeto con
# campos con nombre.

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
# Copia el resultado del último ClientRequest* local a una matriz.
#
# Array de cinco Integer: [0]=serial objeto (0 cerca del suelo/estático), [1]=graphic/type,
# [2]=X, [3]=Y, [4]=Z. Se devuelve una matriz vacía antes de la selección, después de
# restablecerla mediante una nueva solicitud o tras una cancelación o selección inapropiada.
# Faltan hue, map, índice de capa estática y atributo land/static. Este no es un objeto con
# campos con nombre.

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
# Copia el resultado del último ClientRequest* local a una matriz.
#
# Array de cinco Integer: [0]=serial objeto (0 cerca del suelo/estático), [1]=graphic/type,
# [2]=X, [3]=Y, [4]=Z. Se devuelve una matriz vacía antes de la selección, después de
# restablecerla mediante una nueva solicitud o tras una cancelación o selección inapropiada.
# Faltan hue, map, índice de capa estática y atributo land/static. Este no es un objeto con
# campos con nombre.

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

[ru](API-UO-ClientTargetResponse) · [en](API-UO-ClientTargetResponse-en) · [uk](API-UO-ClientTargetResponse-uk) · [de](API-UO-ClientTargetResponse-de) · [fr](API-UO-ClientTargetResponse-fr) · [it](API-UO-ClientTargetResponse-it) · [es](API-UO-ClientTargetResponse-es) · [zh-tw](API-UO-ClientTargetResponse-zh-tw) · [ja](API-UO-ClientTargetResponse-ja) · [ko](API-UO-ClientTargetResponse-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
