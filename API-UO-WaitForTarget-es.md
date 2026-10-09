# UO.WaitForTarget

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Espera a que aparezca el cursor de destino activo dentro del tiempo de espera.

## Sintaxis exacta

```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

## Parámetros

- `MaxWaitTimeMS` — Espera máxima en milisegundos. Los valores cero y negativos dan una verificación inmediata; No es una espera interminable.

## Devuelve

Integer 1: el cursor estuvo activo durante la verificación; 0: tiempo de espera sin cursor. La mira local callback también supera esta prueba. Esto no es una confirmación del uso del WaitTarget preparado: es posible que la respuesta automática ya haya usado el cursor antes de verificar.

Resultado lógico: 1 = TRUE, 0 = FALSE. Tras VAR result = comando(...), use IF result = TRUE THEN o IF result = 1 THEN; para el resultado negativo, IF result = FALSE THEN o IF result = 0 THEN. TRUE/FALSE sin comillas. Llame una vez y guarde el resultado: otra llamada puede repetir la acción o leer un estado cambiado.

## Comportamiento

- La verificación se realiza con pausas de hasta 25 ms en el hilo del script y puede interrumpirse deteniéndolo.
- El método en sí no crea una mira ni selecciona un objetivo.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Espera a que aparezca el cursor de destino activo dentro del tiempo de espera.

Formularios registrados:
```text
UO.WaitForTarget(MaxWaitTimeMS:Any) -> Any
```

La verificación se realiza con pausas de hasta 25 ms en el hilo del script y puede interrumpirse deteniéndolo.

Fragmento probado C#:
```csharp
case "waitfortarget": return new InjectionValue(bridge.WaitUntilTargeting(Arg(0)));
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. WaitUntilTargeting

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El método en sí no crea una mira ni selecciona un objetivo.

Fragmento probado C#:
```csharp
public int WaitUntilTargeting(int maxWaitMs)
        {
            DateTime deadline = DateTime.UtcNow.AddMilliseconds(Math.Max(0, maxWaitMs));
            do
            {
                if (IsTargeting() != 0) return 1;
                if (DateTime.UtcNow >= deadline) return 0;
                Wait(Math.Min(25, Math.Max(1, maxWaitMs)));
            } while (true);
        }
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `WaitUntilTargeting`.

Integer 1: el cursor estuvo activo durante la verificación; 0: tiempo de espera sin cursor. La mira local callback también supera esta prueba. Esto no es una confirmación del uso del WaitTarget preparado: es posible que la respuesta automática ya haya usado el cursor antes de verificar.


## Ejemplos

### Espere vista de habilidad

```vb
# Espere vista de habilidad
#
# Espera a que aparezca el cursor de destino activo dentro del tiempo de espera.
#
# Integer 1: el cursor estuvo activo durante la prueba; 0: tiempo de espera sin cursor. Local
# La mira callback también supera esta prueba. Esto no es prueba de uso.
# preparado por WaitTarget: es posible que la respuesta automática ya haya agotado el cursor antes de comprobar.

SUB Main()
    # MaxWaitTimeMS=3000, luego se selecciona self.
    # WaitTargetSelf no está preestablecido: este ejemplo responde explícitamente.

    UO.UseSkill('Anatomy')
    IF UO.WaitForTarget(3000) THEN
        UO.TargetToObject('self')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- MaxWaitTimeMS=3000, luego se selecciona self.
- WaitTargetSelf no está preestablecido: este ejemplo responde explícitamente.

### un cheque

```vb
# un cheque
#
# Espera a que aparezca el cursor de destino activo dentro del tiempo de espera.
#
# Integer 1: el cursor estuvo activo durante la prueba; 0: tiempo de espera sin cursor. Local
# La mira callback también supera esta prueba. Esto no es prueba de uso.
# preparado por WaitTarget: es posible que la respuesta automática ya haya agotado el cursor antes de comprobar.

SUB Main()
    # MaxWaitTimeMS=0.
    # ready - 1 o 0; No hay una pausa larga.

    VAR ready = UO.WaitForTarget(0)
    UO.Print(STR(ready))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- MaxWaitTimeMS=0.
- ready - 1 o 0; No hay una pausa larga.

### Manejar el tiempo de espera

```vb
# Manejar el tiempo de espera
#
# Espera a que aparezca el cursor de destino activo dentro del tiempo de espera.
#
# Integer 1: el cursor estuvo activo durante la prueba; 0: tiempo de espera sin cursor. Local
# La mira callback también supera esta prueba. Esto no es prueba de uso.
# preparado por WaitTarget: es posible que la respuesta automática ya haya agotado el cursor antes de comprobar.

SUB Main()
    # 500 - medio segundo.
    # La ausencia de una vista puede significar un fallo de la acción o de su procesamiento automático: consultar
    # revista de juegos.

    IF UO.WaitForTarget(500) = 0 THEN
        UO.CancelWaitTarget()
        UO.Print('Cursor did not arrive')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- 500 - medio segundo.
- La ausencia de una vista puede significar que la acción ha fallado o se está procesando automáticamente: consulta el registro del juego.

---

[ru](API-UO-WaitForTarget) · [en](API-UO-WaitForTarget-en) · [uk](API-UO-WaitForTarget-uk) · [de](API-UO-WaitForTarget-de) · [fr](API-UO-WaitForTarget-fr) · [it](API-UO-WaitForTarget-it) · [es](API-UO-WaitForTarget-es) · [zh-tw](API-UO-WaitForTarget-zh-tw) · [ja](API-UO-WaitForTarget-ja) · [ko](API-UO-WaitForTarget-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
