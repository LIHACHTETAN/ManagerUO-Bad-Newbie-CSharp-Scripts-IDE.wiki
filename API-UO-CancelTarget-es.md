# UO.CancelTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Cancela el cursor activo y borra las respuestas en forma de cruz preparadas.

## Sintaxis exacta

```text
UO.CancelTarget() -> Unit
```

## Parámetros

Sin parámetros.

## Devuelve

Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.

## Comportamiento

- Las respuestas ya enviadas al servidor no se recuperan.
- Se cancela el alcance local callback; Para un destino de servidor activo, se envía una cancelación de destino.
- La cola es común al cliente: su limpieza se aplica a las respuestas preparadas de todos los procedimientos.

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. CancelTarget

Cancela el cursor activo y borra las respuestas en forma de cruz preparadas. Las ramas de error arrojan NativeSubrutineException: las condiciones se dan en el código. Las respuestas ya enviadas al servidor no se recuperan. Se cancela la vista local callback; Para un destino de servidor activo, se envía una cancelación de destino. La cola es común al cliente: su limpieza se aplica a las respuestas preparadas de todos los procedimientos.

```csharp
else CancelTarget();
                    break;
                case "unsetcatchbag": UnsetReceivingContainer(); break;
                case "version": SystemMessage($"{bridge.RuntimeProductName} v{bridge.RuntimeProductVersion}"); break;
                case "boxhack":
                case "fixtalk":
                case "fixwalk":
                    SystemMessage($"{name}: obsolete native-client patch; ClassicUO does not require it.");
                    break;
                case "shutdownwindows":
                    throw new NativeSubrutineException("shutdownwindows is intentionally blocked: scripts may not shut down Windows.");
                default:
                    throw new NativeSubrutineException($"{name}: unknown or unregistered legacy API route.");
            }
            return InjectionValue.Unit;
        }

        private static bool LegacyListEntryMatches(string entry, IReadOnlyList<InjectionValue> expected,
            bool valueStartsWithListName = true)
        {
            string[] fields = (entry ?? string.Empty).Split('|');
            if (expected == null || expected.Count == 0)
                return true;
            int offset = valueStartsWithListName ? 0 : 1;
            if (fields.Length < expected.Count + offset)
                return false;
            for (int index = 0; index < expected.Count; index++)
                if (!fields[index + offset].Equals(expected[index].ToString(),
                        StringComparison.OrdinalIgnoreCase))
                    return false;
            return true;
        }

        public void WaitGump(string triggerId)
        {
            string text = (triggerId ?? string.Empty).Trim();
            if (text.Contains('|') || text.Contains(','))
            {
                InjectionValue[] chain = text.Split(new[] { '|', ',' }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CancelTarget`.

#### 2. CancelTarget

El método `CancelTarget` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa, se llaman `GetWaitTargetQueue`, `IsTargeting`, `CancelTarget`.

```csharp
public void CancelTarget()
        {
            var waitTargetQueue = bridge.GetWaitTargetQueue();
            if (waitTargetQueue.Length > 0 || bridge.IsTargeting() != 0)
            {
                bridge.CancelTarget();
                SystemMessage("Targeting cancelled");
            }
            else
                SystemMessage("Error: no target to cancel");
        }
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `CancelTarget`.

#### 3. GetWaitTargetQueue

El método `GetWaitTargetQueue` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `GetPendingTargetSerials`.

```csharp
public int[] GetWaitTargetQueue() => _manager.GetPendingTargetSerials();
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetWaitTargetQueue`.

#### 4. IsTargeting

El método `IsTargeting` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int IsTargeting() => Invoke(() => _world.TargetManager.IsTargeting ? 1 : 0);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `IsTargeting`.

#### 5. CancelTarget

El método `CancelTarget` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente. En esta etapa se llama `ClearPendingTargets`.

```csharp
public void CancelTarget() => Invoke(() =>
        {
            _manager.ClearPendingTargets();
            _world.TargetManager.CancelTarget();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `CancelTarget`.

Resultado del comando externo: Unit: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real Unit.


## Ejemplos

### Quitar la preparación

```vb
# Quitar la preparación
#
# Cancela el cursor activo y borra las respuestas en forma de cruz preparadas.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real
# Unit.

SUB Main()
    # No hay argumentos.
    # Se elimina la respuesta pendiente a self.

    # No hay argumentos.
    UO.WaitTargetSelf()
    UO.CancelTarget()
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos.
- Se elimina la respuesta pendiente a self.

### Reemplazar un punto previamente preparado

```vb
# Reemplazar un punto previamente preparado
#
# Cancela el cursor activo y borra las respuestas en forma de cruz preparadas.
#
# Unit: no hay valor de retorno. Llame en una línea separada; no lo utilice como true/false,
# serial o type. Los metadatos Any para formularios compatibles no cambian el resultado real
# Unit.

SUB Main()
    # 1445/1690/0 es un ejemplo de un nuevo punto en el mundo.
    # Las respuestas antiguas se eliminan antes de establecer una nueva meta.

    # 1445/1690/0 es un ejemplo de un nuevo punto en el mundo.
    UO.CancelTarget()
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
# Cancela el cursor activo y borra las respuestas en forma de cruz preparadas.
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
        UO.CancelTarget()
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- WAIT=1000 ms es una limitación de este ejemplo.
- Se comprueba la cola restante, no el éxito de la habilidad. Si no hay un punto de mira del servidor, el siguiente comando externo no recibirá la respuesta anterior.

---

[ru](API-UO-CancelTarget) · [en](API-UO-CancelTarget-en) · [uk](API-UO-CancelTarget-uk) · [de](API-UO-CancelTarget-de) · [fr](API-UO-CancelTarget-fr) · [it](API-UO-CancelTarget-it) · [es](API-UO-CancelTarget-es) · [zh-tw](API-UO-CancelTarget-zh-tw) · [ja](API-UO-CancelTarget-ja) · [ko](API-UO-CancelTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
