# UO.SetAutoBuyDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Establece el retraso de compra automático y guarda el perfil actual.

## Sintaxis exacta

```text
UO.SetAutoBuyDelay(Value:Any) -> Unit
```

## Parámetros

- `Value` — Número requerido de milisegundos. Un valor negativo está limitado a 0, un valor mayor que 65535 está limitado al número 65535. 0 desactiva el retraso adicional, pero no desactiva el comercio automático.

## Devuelve

Unit: sin valor de retorno. Llame a una línea separada, luego use GetAutoBuyDelay() para leer la configuración efectiva. Si no hay ningún perfil, setter no guarda nada; getter en este estado da el estándar 3 ms.

## Comportamiento

- La configuración es general para el perfil actual: los cambios en otro script o UI son visibles la próxima vez que se lea. Cero es una configuración válida, no una señal de que faltan datos ni una razón para devolver el caché de script anterior.
- El valor predeterminado es 3 ms. Después de enviar una operación automática, el administrador establece la hora para la siguiente operación permitida. Las listas de proveedores que llegaron antes no se procesan con este pase; getter no desencadena una espera y no envía una compra/venta por sí mismo.
- Esto no es un retraso para MassMove, Drag/Drop o comercio manual. El nuevo valor se aplica al programar el próximo retraso; el momento ya asignado no se recalcula.
- Directorios primarios:  y 
- En el host cliente normal, estos datos vienen de GetPersistentState del manager y se comparten entre scripts/chat/macros del mismo mundo/perfil, no son privados de un script. Otro proceso o un InjectionRuntimeState explícitamente independiente tiene otro estado. Cargar/limpiar el perfil puede sustituirlo; los serial guardados deben comprobarse en el mundo cargado.

### Funciones internas: de la llamada al resultado

Los pasos a continuación indican los métodos reales del proyecto y el flujo de datos de este equipo. Las funciones del script se definen en los ejemplos.

#### 1. ExecuteClientApiCompatibility

Establece el retraso de compra automático y guarda el perfil actual.

Formularios registrados:
```text
UO.SetAutoBuyDelay(Value:Any) -> Unit
```

La configuración es general para el perfil actual: los cambios en otro script o UI son visibles la próxima vez que se lea. Cero es una configuración válida, no una señal de que faltan datos ni una razón para devolver el caché de script anterior.

Fragmento probado C#:
```csharp
case "setautobuydelay":
                    state.AutoBuyDelay = Math.Max(0, Arg(0));
                    bridge.SetAutoBuyDelay(state.AutoBuyDelay);
                    return InjectionValue.Unit;
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. SetAutoBuyDelay

Los valores de entrada y las llamadas se toman de la etapa anterior. El método específico lee/modifica solo los datos que se muestran a continuación.

El valor predeterminado es 3 ms. Después de enviar una operación automática, el administrador establece la hora para la siguiente operación permitida. Las listas de proveedores que llegaron antes no se procesan con este pase; getter no desencadena una espera y no envía una compra/venta por sí mismo.

Fragmento probado C#:
```csharp
public void SetAutoBuyDelay(int value) => Invoke(() =>
        {
            if (ProfileManager.CurrentProfile == null) return;
            ProfileManager.CurrentProfile.BackNewbieAutoBuyDelay = Math.Clamp(value, 0, ushort.MaxValue);
            ProfileManager.SaveCurrentProfile();
        });
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `SetAutoBuyDelay`.

Unit: sin valor de retorno. Llame a una línea separada, luego use GetAutoBuyDelay() para leer la configuración efectiva. Si no hay ningún perfil, setter no guarda nada; getter en este estado da el estándar 3 ms.


## Ejemplos

### Establecer intervalo 350 ms

```vb
# Establecer intervalo 350 ms
#
# Establece el retraso de compra automático y guarda el perfil actual.
#
# Unit: sin valor de retorno. Llame en una línea separada, luego use
# GetAutoBuyDelay() para leer la configuración actual. Si no hay ningún perfil setter, nada
# salva; getter en este estado da el estándar 3 ms.

SUB Main()
    # Value=350: milisegundos entre operaciones automáticas permitidas.
    # La configuración se guarda en el perfil actual y es visible para otros scripts.

    UO.SetAutoBuyDelay(350)
    UO.Print(STR(UO.GetAutoBuyDelay()))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- Value=350: milisegundos entre operaciones automáticas permitidas.
- La configuración se guarda en el perfil actual y es visible para otros scripts.

### Eliminar retraso adicional

```vb
# Eliminar retraso adicional
#
# Establece el retraso de compra automático y guarda el perfil actual.
#
# Unit: sin valor de retorno. Llame en una línea separada, luego use
# GetAutoBuyDelay() para leer la configuración actual. Si no hay ningún perfil setter, nada
# salva; getter en este estado da el estándar 3 ms.

SUB Main()
    # Value=0 tiene un significado independiente; no se reemplaza por el valor anterior distinto de cero.
    # Sólo cambia el retraso. Se establecen reglas, listas y cambio de comercio automático general.
    # por separado.

    UO.SetAutoBuyDelay(0)
    VAR actual = UO.GetAutoBuyDelay()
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
# Establece el retraso de compra automático y guarda el perfil actual.
#
# Unit: sin valor de retorno. Llame en una línea separada, luego use
# GetAutoBuyDelay() para leer la configuración actual. Si no hay ningún perfil setter, nada
# salva; getter en este estado da el estándar 3 ms.

SUB Main()
    # requested=70000 excede el máximo. applied lee el perfil después de las restricciones de setter.
    # Cuando se carga el perfil, el resultado será 65535. Para volver al retraso estándar, llame explícitamente
    # setter con 3.

    VAR requested = 70000
    UO.SetAutoBuyDelay(requested)
    VAR applied = UO.GetAutoBuyDelay()
    UO.Print('Requested: ' + STR(requested))
    UO.Print('Applied: ' + STR(applied))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- requested=70000 excede el máximo. applied lee el perfil después de las restricciones de setter.
- Cuando se carga el perfil, el resultado será 65535. Para volver al retraso estándar, llame explícitamente a setter con 3.

---

[ru](API-UO-SetAutoBuyDelay) · [en](API-UO-SetAutoBuyDelay-en) · [uk](API-UO-SetAutoBuyDelay-uk) · [de](API-UO-SetAutoBuyDelay-de) · [fr](API-UO-SetAutoBuyDelay-fr) · [it](API-UO-SetAutoBuyDelay-it) · [es](API-UO-SetAutoBuyDelay-es) · [zh-tw](API-UO-SetAutoBuyDelay-zh-tw) · [ja](API-UO-SetAutoBuyDelay-ja) · [ko](API-UO-SetAutoBuyDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
