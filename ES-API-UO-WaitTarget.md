[Українська](API-UO-WaitTarget) · [Русский](RU-API-UO-WaitTarget) · [English](EN-API-UO-WaitTarget) · [Deutsch](DE-API-UO-WaitTarget) · [Français](FR-API-UO-WaitTarget) · [Italiano](IT-API-UO-WaitTarget) · [Español](ES-API-UO-WaitTarget) · [繁體中文](ZH-TW-API-UO-WaitTarget) · [日本語](JA-API-UO-WaitTarget) · [한국어](KO-API-UO-WaitTarget)

# UO.WaitTarget

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.WaitTarget(object? arg0);
void UO.WaitTarget(object? arg0, object? arg1);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
void UO.WaitTarget(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Coloca el serial en la cola de la siguiente solicitud de destino o selecciona un destino mediante filtros.

## Parámetros

- `target`: se establece directamente un serial/alias positivo permitido, se ignoran otros parámetros. 0 o -1 habilita la búsqueda; otro centinela numérico cancela el siguiente objetivo.
- `type` - Opcional graphic/type o tipo máscara; -1 sin limitación. Los tipos con nombre se resuelven mediante ResolveType/ParseTypeMask.
- `color` - Opcional hue: -1 o 0xFFFF sin limitación.
- `distance` — Distancia máxima opcional en celdas; el valor predeterminado es GetFindDistance. El análisis ResolveCompactDistance permite valores especiales según la configuración de búsqueda.
- `notoriety` - Notoriedad de número/máscara opcional. Una máscara no vacía restringe a los candidatos móviles; sin él, se consideran móviles y artículos world.
- `nearest` - Opcional bool, predeterminado true: ordena por distancia, luego serial.
- `maxZ` — Abs máximos opcionales (Z-selfZ), predeterminado GetFindVertical.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Al realizar la búsqueda, se excluyen self, serial=0, la lista de ignorados normal y los filtros type seleccionados con nombre; se eliminan los duplicados. El positivo directo serial no pasa estos filtros.
- La búsqueda sólo lee objetos cargados. No hay coincidencias/centinela no válido: mensaje y CancelNextTarget. Una selección exitosa llama a WaitTargetObject y actualiza TicksTarget. WaitTarget en sí no utiliza el elemento, no abre el objetivo y no espera a que el servidor lo procese.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Coloca el serial en la cola de la siguiente solicitud de destino o selecciona un destino mediante filtros.

```csharp
UO.WaitTarget("self");
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Al realizar la búsqueda, se excluyen self, serial=0, la lista de ignorados normal y los filtros type seleccionados con nombre; se eliminan los duplicados. El positivo directo serial no pasa estos filtros.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTarget(0, -1, -1, 10, 3, true, 20);
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La búsqueda sólo lee objetos cargados. No hay coincidencias/centinela no válido: mensaje y CancelNextTarget. Una selección exitosa llama a WaitTargetObject y actualiza TicksTarget. WaitTarget en sí no utiliza el elemento, no abre el objetivo y no espera a que el servidor lo procese.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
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

    async public Task<object?> RunScenarioAsync()
    {
        UO.WaitTarget("lasttarget");
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
