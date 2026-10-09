# UO.TargetToObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Responde inmediatamente a un servidor de destino serial ya activo.

## Sintaxis exacta

```text
UO.TargetToObject(ObjID:Any) -> Unit
```

## Parámetros

- `ObjID` — Serial/ID de un elemento o carácter, un número o hex/cadena decimal, self/backpack/lasttarget/lastobject, o el nombre guardado AddObject. Este no es type. Antes de actuar sobre un objeto con nombre, verifique Exists; un alias no resuelto da serial 0.

## Devuelve

Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

## Comportamiento

- Sin un cursor de servidor activo, no hace nada y no crea una respuesta diferida. Para la preparación preliminar, utilice WaitTargetObject/WaitTargetTile/WaitTargetXYZ.
- Este comando no procesa el ClientRequest* local y otras miras callback.
- El servidor determina si el objetivo es válido. Para serial que no está en la memoria, ID se envía con cero campos de gráficos/coordenadas.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Responde inmediatamente a un servidor de destino serial ya activo.

Formularios registrados:
```text
UO.TargetToObject(ObjID:Any) -> Unit
```

Sin un cursor de servidor activo, no hace nada y no crea una respuesta diferida. Para la preparación preliminar, utilice WaitTargetObject/WaitTargetTile/WaitTargetXYZ.

Fragmento probado C#:
```csharp
case "targettoobject": bridge.TargetToObject(Arg(0)); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. TargetToObject

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

Este comando no procesa las miras locales ClientRequest* y otras callback.

Fragmento probado C#:
```csharp
public void TargetToObject(int id) => Invoke(() => _world.TargetManager.TargetServerObject(unchecked((uint)id)));
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `TargetToObject`.

Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.


## Ejemplos

### Responder a vista abierta

```vb
# Responder a vista abierta
#
# Responde inmediatamente a un servidor de destino serial ya activo.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # Los parámetros definen el personaje en sí.
    # No se agrega nada a la cola de alcance futuro.

    IF UO.TargetPresent() THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Los parámetros definen el personaje en sí.
- No se agrega nada a la cola de alcance futuro.

### Primero espera la vista.

```vb
# Primero espera la vista.
#
# Responde inmediatamente a un servidor de destino serial ya activo.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # 3000: espera máxima en milisegundos; se debe realizar la acción solicitada por la vista
    # antes.
    # El comando se llama solo después de que aparece la vista; la acción del juego puede entonces terminar
    # fallo del servidor.

    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    ELSE
        UO.Print('Target timeout')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 3000: espera máxima en milisegundos; La acción que solicitó la vista debe realizarse previamente.
- El comando se llama solo después de que aparece la vista; La acción del juego puede entonces terminar en una falla del servidor.

### Comprobar si hay respuesta diferida

```vb
# Comprobar si hay respuesta diferida
#
# Responde inmediatamente a un servidor de destino serial ya activo.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no utilizar como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

SUB Main()
    # CancelTarget cierra el ámbito anterior y borra la cola.
    # A falta de un nuevo alcance, el desafío no genera anticipación. La salida de la cola sigue siendo 0 si es diferente.
    # El guión no lo cambió.

    UO.CancelTarget()
    UO.TargetToObject('self')
    UO.Print('Queued: ' + STR(UO.IsWaitTargetActive()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- CancelTarget cierra el ámbito anterior y borra la cola.
- A falta de un nuevo alcance, el desafío no genera anticipación. La salida de la cola sigue siendo 0 a menos que otro script la haya cambiado.

---

[ru](API-UO-TargetToObject) · [en](API-UO-TargetToObject-en) · [uk](API-UO-TargetToObject-uk) · [de](API-UO-TargetToObject-de) · [fr](API-UO-TargetToObject-fr) · [it](API-UO-TargetToObject-it) · [es](API-UO-TargetToObject-es) · [zh-tw](API-UO-TargetToObject-zh-tw) · [ja](API-UO-TargetToObject-ja) · [ko](API-UO-TargetToObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
