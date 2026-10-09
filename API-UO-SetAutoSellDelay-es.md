# UO.SetAutoSellDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Establece un retraso de venta automático y guarda el perfil actual.

## Sintaxis exacta

```text
UO.SetAutoSellDelay(Value:Any) -> Unit
```

## Parámetros

- `Value` — Número requerido de milisegundos. Un valor negativo está limitado a 0, un valor mayor que 65535 está limitado al número 65535. 0 desactiva el retraso adicional, pero no desactiva el comercio automático.

## Devuelve

Unit: sin valor de retorno. Llame a una línea separada, luego use GetAutoSellDelay() para leer la configuración efectiva. Si no hay ningún perfil, setter no guarda nada; getter en este estado da el estándar 3 ms.

## Comportamiento

- La configuración es general para el perfil actual: los cambios en otro script o UI son visibles la próxima vez que se lea. Cero es una configuración válida, no una señal de que faltan datos ni una razón para devolver el caché de script anterior.
- El valor predeterminado es 3 ms. Después de enviar una operación automática, el administrador establece la hora para la siguiente operación permitida. Las listas de proveedores que llegaron antes no se procesan con este pase; getter no desencadena una espera y no envía una compra/venta por sí mismo.
- Esto no es un retraso para MassMove, Drag/Drop o comercio manual. El nuevo valor se aplica al programar el próximo retraso; el momento ya asignado no se recalcula.
- Directorios primarios:  y 
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Establece un retraso de venta automático y guarda el perfil actual.

Formularios registrados:
```text
UO.SetAutoSellDelay(Value:Any) -> Unit
```

La configuración es general para el perfil actual: los cambios en otro script o UI son visibles la próxima vez que se lea. Cero es una configuración válida, no una señal de que faltan datos ni una razón para devolver el caché de script anterior.

Fragmento probado C#:
```csharp
case "setautoselldelay":
                    state.AutoSellDelay = Math.Max(0, Arg(0));
                    bridge.SetAutoSellDelay(state.AutoSellDelay);
                    return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. SetAutoSellDelay

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El valor predeterminado es 3 ms. Después de enviar una operación automática, el administrador establece la hora para la siguiente operación permitida. Las listas de proveedores que llegaron antes no se procesan con este pase; getter no desencadena una espera y no envía una compra/venta por sí mismo.

Fragmento probado C#:
```csharp
public void SetAutoSellDelay(int value) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null) return;
            ProfileManager.CurrentProfile.BackNewbieAutoSellDelay = Math.Clamp(value, 0, ushort.MaxValue);
            ProfileManager.SaveCurrentProfile();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetAutoSellDelay`.

Unit: sin valor de retorno. Llame a una línea separada, luego use GetAutoSellDelay() para leer la configuración efectiva. Si no hay ningún perfil, setter no guarda nada; getter en este estado da el estándar 3 ms.


## Ejemplos

### Establecer intervalo 350 ms

```vb
# Establecer intervalo 350 ms
#
# Establece un retraso de venta automático y guarda el perfil actual.
#
# Unit: sin valor de retorno. Llame en una línea separada, luego use
# GetAutoSellDelay() para leer la configuración actual. Si no hay ningún perfil setter, nada
# salva; getter en este estado da el estándar 3 ms.

SUB Main()
    # Value=350: milisegundos entre operaciones automáticas permitidas.
    # La configuración se guarda en el perfil actual y es visible para otros scripts.

    UO.SetAutoSellDelay(350)
    UO.Print(STR(UO.GetAutoSellDelay()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Value=350: milisegundos entre operaciones automáticas permitidas.
- La configuración se guarda en el perfil actual y es visible para otros scripts.

### Eliminar retraso adicional

```vb
# Eliminar retraso adicional
#
# Establece un retraso de venta automático y guarda el perfil actual.
#
# Unit: sin valor de retorno. Llame en una línea separada, luego use
# GetAutoSellDelay() para leer la configuración actual. Si no hay ningún perfil setter, nada
# salva; getter en este estado da el estándar 3 ms.

SUB Main()
    # Value=0 tiene un significado independiente; no se reemplaza por el valor anterior distinto de cero.
    # Sólo cambia el retraso. Se establecen reglas, listas y cambio de comercio automático general.
    # por separado.

    UO.SetAutoSellDelay(0)
    VAR actual = UO.GetAutoSellDelay()
    IF actual = 0 THEN
        UO.Print('Delay disabled')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Value=0 tiene un significado independiente; no se reemplaza por el valor anterior distinto de cero.
- Sólo cambia el retraso. Las reglas, listas y un cambio de comercio automático general se configuran por separado.

### Aplicar valor calculado

```vb
# Aplicar valor calculado
#
# Establece un retraso de venta automático y guarda el perfil actual.
#
# Unit: sin valor de retorno. Llame en una línea separada, luego use
# GetAutoSellDelay() para leer la configuración actual. Si no hay ningún perfil setter, nada
# salva; getter en este estado da el estándar 3 ms.

SUB Main()
    # requested=70000 excede el máximo. applied lee el perfil después de las restricciones de setter.
    # Cuando se carga el perfil, el resultado será 65535. Para volver al retraso estándar, llame explícitamente
    # setter con 3.

    VAR requested = 70000
    UO.SetAutoSellDelay(requested)
    VAR applied = UO.GetAutoSellDelay()
    UO.Print('Requested: ' + STR(requested))
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- requested=70000 excede el máximo. applied lee el perfil después de las restricciones de setter.
- Cuando se carga el perfil, el resultado será 65535. Para volver al retraso estándar, llame explícitamente a setter con 3.

---

[ru](API-UO-SetAutoSellDelay) · [en](API-UO-SetAutoSellDelay-en) · [uk](API-UO-SetAutoSellDelay-uk) · [de](API-UO-SetAutoSellDelay-de) · [fr](API-UO-SetAutoSellDelay-fr) · [it](API-UO-SetAutoSellDelay-it) · [es](API-UO-SetAutoSellDelay-es) · [zh-tw](API-UO-SetAutoSellDelay-zh-tw) · [ja](API-UO-SetAutoSellDelay-ja) · [ko](API-UO-SetAutoSellDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
