# UO.GetAutoSellDelay

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: es -->

Lee el retraso de venta automática actual desde el perfil del cliente.

## Sintaxis exacta

```text
UO.GetAutoSellDelay() -> Any
```

## Parámetros

Sin parámetros.

## Devuelve

Integer: retraso actual en milisegundos. Los valores registrados por setter se limitan a 0…65535. 0 significa que no hay demoras adicionales; esto no es un error. Si no hay ningún perfil cargado, se devuelve 3. La lectura no devuelve la cantidad del artículo ni confirma la transacción.

## Comportamiento

- La configuración es general para el perfil actual: los cambios en otro script o UI son visibles la próxima vez que se lea. Cero es una configuración válida, no una señal de que faltan datos ni una razón para devolver el caché de script anterior.
- El valor predeterminado es 3 ms. Después de enviar una operación automática, el administrador establece la hora para la siguiente operación permitida. Las listas de proveedores que llegaron antes no se procesan con este pase; getter no desencadena una espera y no envía una compra/venta por sí mismo.
- Esto no es un retraso para MassMove, Drag/Drop o comercio manual. El nuevo valor se aplica al programar el próximo retraso; el momento ya asignado no se recalcula.
- Directorios primarios:  y 

### Funciones internas: parámetros, estado e implementación real.

A continuación se muestran los métodos C# reales y la rama ejecutable de este comando. La llamada BASIC utiliza el contrato de parámetros anterior; Los nombres C# se proporcionan para comprobar la implementación y no son comandos UO adicionales.

#### 1. ExecuteClientApiCompatibility

Lee el retraso de venta automática actual desde el perfil del cliente. En esta etapa se llama `GetAutoSellDelay`. La configuración es general para el perfil actual: los cambios en otro script o UI son visibles la próxima vez que se lea. Cero es una configuración válida, no una señal de que faltan datos ni una razón para devolver el caché de script anterior. El valor predeterminado es 3 ms. Después de enviar una operación automática, el administrador establece la hora para la siguiente operación permitida. Las listas de proveedores que llegaron antes no se procesan con este pase; getter no desencadena una espera y no envía una compra/venta por sí mismo. Esto no es un retraso para MassMove, Drag/Drop ni para el comercio manual. El nuevo valor se aplica al programar el próximo retraso; el momento ya asignado no se recalcula. Directorios primarios:  y 

```csharp
case "getautoselldelay":
                    return new InjectionValue(bridge.GetAutoSellDelay());
```

Fuente del proyecto: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; función `ExecuteClientApiCompatibility`.

#### 2. GetAutoSellDelay

El método `GetAutoSellDelay` realiza la siguiente parte de la implementación del cliente; sus argumentos y ramas de resultados son visibles en el código fuente.

```csharp
public int GetAutoSellDelay() => Invoke(() => ProfileManager.CurrentProfile?.BackNewbieAutoSellDelay ?? 3);
```

Fuente del proyecto: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; función `GetAutoSellDelay`.

Resultado del comando externo: Integer - retraso actual en milisegundos. Los valores registrados por setter se limitan a 0…65535. 0 significa que no hay demoras adicionales; esto no es un error. Si no hay ningún perfil cargado, se devuelve 3. La lectura no devuelve la cantidad del artículo ni confirma la transacción.


## Ejemplos

### Mostrar el retraso actual

```vb
# Mostrar el retraso actual
#
# Lee el retraso de venta automática actual desde el perfil del cliente.
#
# Integer: retraso actual en milisegundos. Los valores registrados por setter se limitan a
# 0…65535. 0 significa que no hay demoras adicionales; esto no es un error. Si no hay ningún
# perfil cargado, se devuelve 3. La lectura no devuelve la cantidad del artículo ni confirma la
# transacción.

SUB Main()
    # No hay argumentos. delay: tiempo en milisegundos.
    # El valor refleja el perfil en el momento de la llamada. El VAR guardado no se actualizará más
    # adelante.

    # No hay argumentos. delay: tiempo en milisegundos.
    VAR delay = UO.GetAutoSellDelay()
    UO.Print('Delay ms: ' + STR(delay))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- No hay argumentos. delay: tiempo en milisegundos.
- El valor refleja el perfil en el momento de la llamada. El VAR guardado no se actualizará más adelante.

### Cambiar configuración y leer valor limitado

```vb
# Cambiar configuración y leer valor limitado
#
# Lee el retraso de venta automática actual desde el perfil del cliente.
#
# Integer: retraso actual en milisegundos. Los valores registrados por setter se limitan a
# 0…65535. 0 significa que no hay demoras adicionales; esto no es un error. Si no hay ningún
# perfil cargado, se devuelve 3. La lectura no devuelve la cantidad del artículo ni confirma la
# transacción.

SUB Main()
    # setter recibe 70000 ms; el máximo permitido es 65535. El ejemplo cambia la configuración del
    # perfil.
    # actual debe contener 65535 cuando se carga el perfil. Getter devuelve el valor restringido
    # real en lugar del argumento original 70000.

    # setter recibe 70000 ms; el máximo permitido es 65535. El ejemplo cambia la configuración del perfil.
    UO.SetAutoSellDelay(70000)
    VAR actual = UO.GetAutoSellDelay()
    UO.Print(STR(actual))
END SUB
```

**Explicación de los parámetros y la ejecución:**

- setter recibe 70000 ms; el máximo permitido es 65535. El ejemplo cambia la configuración del perfil.
- actual debe contener 65535 cuando se carga el perfil. Getter devuelve el valor restringido real en lugar del argumento original 70000.

### Distinguir entre latencia cero y distinta de cero

```vb
# Distinguir entre latencia cero y distinta de cero
#
# Lee el retraso de venta automática actual desde el perfil del cliente.
#
# Integer: retraso actual en milisegundos. Los valores registrados por setter se limitan a
# 0…65535. 0 significa que no hay demoras adicionales; esto no es un error. Si no hay ningún
# perfil cargado, se devuelve 3. La lectura no devuelve la cantidad del artículo ni confirma la
# transacción.

SUB Main()
    # El cero se comprueba explícitamente. Este ejemplo no cambia el perfil.
    # La latencia cero no significa que la operación se haya completado. Para conocer el resultado
    # de la transacción, consulte los objetos del juego.

    # El cero se comprueba explícitamente. Este ejemplo no cambia el perfil.
    VAR current = UO.GetAutoSellDelay()
    IF current = 0 THEN
        UO.Print('No additional delay')
    ELSE
        UO.Print('Delay: ' + STR(current) + ' ms')
    END IF
END SUB
```

**Explicación de los parámetros y la ejecución:**

- El cero se comprueba explícitamente. Este ejemplo no cambia el perfil.
- La latencia cero no significa que la operación se haya completado. Para conocer el resultado de la transacción, consulte los objetos del juego.

---

[ru](API-UO-GetAutoSellDelay) · [en](API-UO-GetAutoSellDelay-en) · [uk](API-UO-GetAutoSellDelay-uk) · [de](API-UO-GetAutoSellDelay-de) · [fr](API-UO-GetAutoSellDelay-fr) · [it](API-UO-GetAutoSellDelay-it) · [es](API-UO-GetAutoSellDelay-es) · [zh-tw](API-UO-GetAutoSellDelay-zh-tw) · [ja](API-UO-GetAutoSellDelay-ja) · [ko](API-UO-GetAutoSellDelay-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
