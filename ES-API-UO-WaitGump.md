[Українська](API-UO-WaitGump) · [Русский](RU-API-UO-WaitGump) · [English](EN-API-UO-WaitGump) · [Deutsch](DE-API-UO-WaitGump) · [Français](FR-API-UO-WaitGump) · [Italiano](IT-API-UO-WaitGump) · [Español](ES-API-UO-WaitGump) · [繁體中文](ZH-TW-API-UO-WaitGump) · [日本語](JA-API-UO-WaitGump) · [한국어](KO-API-UO-WaitGump)

# UO.WaitGump

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.WaitGump(object? value);
void UO.WaitGump(object? trigger1, object? trigger2);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13, object? trigger14);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13, object? trigger14, object? trigger15);
void UO.WaitGump(object? trigger1, object? trigger2, object? trigger3, object? trigger4, object? trigger5, object? trigger6, object? trigger7, object? trigger8, object? trigger9, object? trigger10, object? trigger11, object? trigger12, object? trigger13, object? trigger14, object? trigger15, object? trigger16);
```

Registra una secuencia de respuestas únicas a los botones. El script continúa ejecutándose inmediatamente; la ausencia de una ventana no provoca un retraso de 30 segundos.

## Parámetros

- `value` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger1` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger2` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger3` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger4` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger5` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger6` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger7` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger8` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger9` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger10` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger11` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger12` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger13` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger14` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger15` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.
- `trigger16` — Elemento de secuencia: int ID de botón, numérico string, cadena con |/coma o matriz de dichos elementos. El orden es de izquierda a derecha. Se aplican límites y reglas generales triggerId. El valor es el nombre del único parámetro de la forma object?, que también acepta una matriz.

## Valor devuelto

void: no devuelve nada: ni éxito, ni un nuevo valor, ni confirmación del servidor.

## Comportamiento

- Busca un botón Activar real con el ID de botón deseado; Se omiten los botones para cambiar de página y ventana sin el botón requerido. El ID posterior no pasa por alto el primero en espera. Para una entrega de marcado, no más de una respuesta en una ventana. El marcado actualizado puede utilizar el mismo objeto de ventana.
- El siguiente WaitGump del mismo script completa su secuencia pendiente. La búsqueda no se limita a GumpID: utilice NumGumpButton o SendGumpSelect para una selección precisa. ButtonID=0 solo funcionará si existe un botón Activar con ID 0; Este no es un cierre universal.
- La finalización normal del procedimiento ahorra la espera. Cancelar el propietario o Terminate con su nombre elimina sus esperas; TerminateAll elimina todo, incluidos los que quedan después de completar los procedimientos. Cambiar el mundo despeja la cola. Las expectativas no se guardan en el perfil.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.WaitGump");
UO.WaitGump(100);
```

### 1. Una respuesta: guión directo

**Parámetros y flujo de ejecución:**

- 100: ID del botón de la respuesta. WaitGump lo registra antes que UseObject; Una mayor ejecución no significa que el servidor ya haya aceptado la respuesta.

```csharp
UO.WaitGump(100);
UO.UseObject("0x40001234");
```

### 2. Múltiples pasos: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 7, 22 y 1 son los ID de botón de las formas secuenciales. Estos ID se verifican en orden. El número de argumentos no especifica el retraso; la llamada registra toda la secuencia.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.WaitGump(7, 22, 1);
    UO.UseObject("0x40001234");
    return null;
}
```

### 3. Cancelar expectativas - Clase de guión

**Parámetros y flujo de ejecución:**

- La línea 7|22|1 especifica la misma secuencia. TerminateAll luego borra todos los gumps pendientes y detiene todos los procedimientos; Esta es una acción global.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

     public object? RunScenario()
    {
        UO.WaitGump("7|22|1");
        UO.TerminateAll();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementación del comando

C# distingue mayúsculas y minúsculas. Use el nombre UO exacto. Compare indicadores numéricos con 0; use bool solo si la firma devuelve bool.

### `UO.WaitGump(value)` — `UO.WaitGump(Any)`

**Parámetros:** `value` (Any/Integer/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](ES-Runtime-Helpers-8#helper-867410bb7b937c11).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(arguments)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
case "waitgump": CompactWaitGump(arguments); return InjectionValue.Unit;
```

### `UO.WaitGump(value)` — `UO.WaitGump(Integer)`

**Parámetros:** `value` (Any/Integer/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](ES-Runtime-Helpers-2#helper-2405752653d8f98a).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.WaitGumpSelect`](ES-Runtime-Helpers-D#helper-d350bc2bf683581e): `bridge.WaitGumpSelect(triggerId, 30_000)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitGump(int triggerId)

        {

            if (bridge is IApiGumpAutomation automation) automation.QueueGumpButtons(new[] { triggerId });

            else bridge.WaitGumpSelect(triggerId, 30_000);

        }
```

### `UO.WaitGump(value)` — `UO.WaitGump(String)`

**Parámetros:** `value` (Any/Integer/String)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](ES-Runtime-Helpers-D#helper-df4f6aff12c81042).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(chain)`.
- [`InjectionScript.Runtime.InjectionApiUO.WaitGump`](ES-Runtime-Helpers-2#helper-2405752653d8f98a): `WaitGump(NumberConversions.ToInt(triggerId))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](ES-Runtime-Helpers-9#helper-9b3e2faa64b683f5): `NumberConversions.ToInt(triggerId)`.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
public void WaitGump(string triggerId)

        {

            string text = (triggerId ?? string.Empty).Trim();

            if (text.Contains('|') || text.Contains(','))

            {

                InjectionValue[] chain = text.Split(new[] { '|', ',' }, StringSplitOptions.RemoveEmptyEntries)

                    .Select(value => new InjectionValue(value.Trim())).ToArray();

                CompactWaitGump(chain);

                return;

            }

            WaitGump(NumberConversions.ToInt(triggerId));

        }
```

### `UO.WaitGump(trigger1, trigger2)` — `UO.WaitGump(Any,Any)`

**Parámetros:** `trigger1` (Any), `trigger2` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ES-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3)` — `UO.WaitGump(Any,Any,Any)`

**Parámetros:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ES-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4)` — `UO.WaitGump(Any,Any,Any,Any)`

**Parámetros:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ES-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5)` — `UO.WaitGump(Any,Any,Any,Any,Any)`

**Parámetros:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ES-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any)`

**Parámetros:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ES-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ES-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ES-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ES-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ES-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ES-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ES-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ES-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13, trigger14)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any), `trigger14` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ES-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13, trigger14, trigger15)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any), `trigger14` (Any), `trigger15` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ES-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

### `UO.WaitGump(trigger1, trigger2, trigger3, trigger4, trigger5, trigger6, trigger7, trigger8, trigger9, trigger10, trigger11, trigger12, trigger13, trigger14, trigger15, trigger16)` — `UO.WaitGump(Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any,Any)`

**Parámetros:** `trigger1` (Any), `trigger2` (Any), `trigger3` (Any), `trigger4` (Any), `trigger5` (Any), `trigger6` (Any), `trigger7` (Any), `trigger8` (Any), `trigger9` (Any), `trigger10` (Any), `trigger11` (Any), `trigger12` (Any), `trigger13` (Any), `trigger14` (Any), `trigger15` (Any), `trigger16` (Any)

**Resultado:** `void` / `Unit`.

**Durante la llamada:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [WaitGump]`](ES-Runtime-Helpers-4#helper-48cbd977f7ddfd97).
- [`InjectionScript.Runtime.InjectionApiUO.CompactWaitGump`](ES-Runtime-Helpers-6#helper-6f273751a0c1e46f): `CompactWaitGump(values)`.

La llamada ejecuta el delegate del controlador guardado. El método de registro crea ese delegate al construir la API.

Código interno de implementación; no es un script independiente.

```csharp INTERNALIMPLEMENTATION
values =>

                    {

                        CompactWaitGump(values);

                        return InjectionValue.Unit;

                    }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
