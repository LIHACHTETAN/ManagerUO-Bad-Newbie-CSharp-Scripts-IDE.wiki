# UO.CancelWaitTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Borra las respuestas en forma de cruz preparadas.

## Sintaxis exacta

```text
UO.CancelWaitTarget() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

## Comportamiento

- Las respuestas ya enviadas al servidor no se recuperan.
- El cursor abierto permanece activo; se puede procesar manualmente más tarde.
- La cola es común al cliente: su limpieza se aplica a las respuestas preparadas de todos los procedimientos.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Borra las respuestas en forma de cruz preparadas. En esta etapa se llama `CancelWaitTarget`. Las respuestas ya enviadas al servidor no se recuperan. El cursor abierto permanece activo; se puede procesar manualmente más tarde. La cola es común al cliente: su limpieza se aplica a las respuestas preparadas de todos los procedimientos.

```csharp
case "cancelwaittarget": bridge.CancelWaitTarget(); return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. CancelWaitTarget

El método `CancelWaitTarget` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public void CancelWaitTarget() => Invoke(_manager.ClearPendingTargets);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CancelWaitTarget`.

Resultado del comando externo: Unit: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.


## Ejemplos

### Quitar la preparación

```vb
# Quitar la preparación
#
# Borra las respuestas en forma de cruz preparadas.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real
# Unit.

SUB Main()
    # No hay argumentos.
    # Se elimina la respuesta pendiente a self.

    # No hay argumentos.
    UO.WaitTargetSelf()
    UO.CancelWaitTarget()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos.
- Se elimina la respuesta pendiente a self.

### Reemplazar un punto previamente preparado

```vb
# Reemplazar un punto previamente preparado
#
# Borra las respuestas en forma de cruz preparadas.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real
# Unit.

SUB Main()
    # 1445/1690/0 es un ejemplo de un nuevo punto en el mundo.
    # Las respuestas antiguas se eliminan antes de establecer una nueva meta.

    # 1445/1690/0 es un ejemplo de un nuevo punto en el mundo.
    UO.CancelWaitTarget()
    UO.WaitTargetXYZ(1445, 1690, 0)
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 1445/1690/0 es un ejemplo de un nuevo punto en el mundo.
- Las respuestas antiguas se eliminan antes de establecer una nueva meta.

### Rechazar después del tiempo de espera

```vb
# Rechazar después del tiempo de espera
#
# Borra las respuestas en forma de cruz preparadas.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real
# Unit.

SUB Main()
    # WAIT=1000 ms es una limitación de este ejemplo.
    # Se comprueba la cola restante, no el éxito de la habilidad. Si no hay un punto de mira del
    # servidor, el siguiente comando externo no recibirá la respuesta anterior.

    # WAIT=1000 ms es una limitación de este ejemplo.
    UO.WaitTargetSelf()
    UO.UseSkill('Anatomy')
    WAIT(1000)
    IF UO.IsWaitTargetActive() THEN
        UO.CancelWaitTarget()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- WAIT=1000 ms es una limitación de este ejemplo.
- Se comprueba la cola restante, no el éxito de la habilidad. Si no hay un punto de mira del servidor, el siguiente comando externo no recibirá la respuesta anterior.

---

[ru](API-UO-CancelWaitTarget) · [en](API-UO-CancelWaitTarget-en) · [uk](API-UO-CancelWaitTarget-uk) · [de](API-UO-CancelWaitTarget-de) · [fr](API-UO-CancelWaitTarget-fr) · [it](API-UO-CancelWaitTarget-it) · [es](API-UO-CancelWaitTarget-es) · [zh-tw](API-UO-CancelWaitTarget-zh-tw) · [ja](API-UO-CancelWaitTarget-ja) · [ko](API-UO-CancelWaitTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
