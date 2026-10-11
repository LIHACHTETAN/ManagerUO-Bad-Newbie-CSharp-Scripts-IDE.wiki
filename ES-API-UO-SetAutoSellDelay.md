[Українська](API-UO-SetAutoSellDelay) · [Русский](RU-API-UO-SetAutoSellDelay) · [English](EN-API-UO-SetAutoSellDelay) · [Deutsch](DE-API-UO-SetAutoSellDelay) · [Français](FR-API-UO-SetAutoSellDelay) · [Italiano](IT-API-UO-SetAutoSellDelay) · [Español](ES-API-UO-SetAutoSellDelay) · [繁體中文](ZH-TW-API-UO-SetAutoSellDelay) · [日本語](JA-API-UO-SetAutoSellDelay) · [한국어](KO-API-UO-SetAutoSellDelay)

# UO.SetAutoSellDelay

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SetAutoSellDelay(object? arg0);
```

Establece el retraso de la venta automática y guarda el perfil actual.

## Parámetros

- `Value`: número requerido de milisegundos. Un valor negativo se limita a 0, un valor mayor que 65535 se limita al número 65535. 0 desactiva el retraso adicional, pero no desactiva el comercio automático en sí.

## Valor devuelto

void: sin valor de retorno. Llame como una línea separada, luego use GetAutoSellDelay() para leer la configuración efectiva. Si no hay ningún perfil, el configurador no guarda nada; getter en este estado da estándar 3 ms.

## Comportamiento

- La configuración es general para el perfil actual: los cambios en otro script o UI serán visibles la próxima vez que lo lea. Cero es una configuración válida, no una señal de que faltan datos ni una razón para devolver el caché de script anterior.
- El valor predeterminado es 3 ms. Después de enviar una operación automática, el administrador establece la hora para la siguiente operación permitida. Las listas de proveedores que llegaron antes no se procesan con este pase; getter no activa una espera y no envía una compra/venta por sí mismo.
- Esto no es un retraso de MassMove, Drag/Drop ni operaciones manuales. El nuevo valor se aplica al programar el próximo retraso; el momento ya asignado no se recalcula.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Establecer intervalo 350 ms - script directo

**Parámetros y flujo de ejecución:**

- Valor=350: milisegundos entre operaciones automáticas permitidas.
- La configuración se guarda en el perfil actual y es visible para otros scripts.

```csharp
UO.SetAutoSellDelay(350);
UO.Print(Convert.ToString(UO.GetAutoSellDelay()));
```

### 2. Eliminar retraso adicional: función de script

**Parámetros y flujo de ejecución:**

- Valor=0 tiene un significado independiente; no se reemplaza por el valor anterior distinto de cero.
- Sólo cambia el retraso. Las reglas, listas y un cambio de comercio automático general se configuran por separado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetAutoSellDelay(0);
    var actual = UO.GetAutoSellDelay();
    if (Truth(actual == 0))
    {
        UO.Print("Delay disabled");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Aplicar valor calculado: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- request=70000 excede el máximo. aplicado lee el perfil después de las restricciones del establecimiento.
- Cuando se carga el perfil, el resultado será 65535. Para volver al retraso estándar, llame explícitamente al configurador con 3.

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
        var requested = 70000;
        UO.SetAutoSellDelay(requested);
        var applied = UO.GetAutoSellDelay();
        UO.Print("Requested: " + Convert.ToString(requested));
        UO.Print("Applied: " + Convert.ToString(applied));
        return null;
    }
}
```
