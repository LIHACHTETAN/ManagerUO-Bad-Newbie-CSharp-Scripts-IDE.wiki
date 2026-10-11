[Українська](API-UO-Grab) · [Русский](RU-API-UO-Grab) · [English](EN-API-UO-Grab) · [Deutsch](DE-API-UO-Grab) · [Français](FR-API-UO-Grab) · [Italiano](IT-API-UO-Grab) · [Español](ES-API-UO-Grab) · [繁體中文](ZH-TW-API-UO-Grab) · [日本語](JA-API-UO-Grab) · [한국어](KO-API-UO-Grab)

# UO.Grab

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.Grab();
int UO.Grab(object? arg0);
int UO.Grab(object? arg0, object? arg1);
int UO.Grab(object? arg0, object? arg1, object? arg2);
int UO.Grab(object? arg0, object? arg1, object? arg2, object? arg3);
```

Transfiere un artículo al contenedor especificado/receptor o abre la selección de artículos.

## Parámetros

- `id` — Serie/alias del artículo. Sin argumentos, comienza la selección interactiva; con un argumento exactamente 1 se toma la unidad de este artículo.
- `item` — Serie/alias del artículo. Sin argumentos, comienza la selección interactiva; con un argumento exactamente 1 se toma la unidad de este artículo.
- `ObjID` — Serie/alias del artículo. Sin argumentos, comienza la selección interactiva; con un argumento exactamente 1 se toma la unidad de este artículo.
- `amount` - En las formas 2..4 - cantidad como primer argumento, luego artículo. 0 significa toda la pila según las reglas MoveItem; no cambie el pedido con el formulario Grab(item).
- `Count` - En las formas 2..4 - cantidad como primer argumento, luego artículo. 0 significa toda la pila según las reglas MoveItem; no cambie el pedido con el formulario Grab(item).
- `container` - Formularios 3/4 únicamente: asignación explícita. Sin él, indique .ReceivingContainer, si >0, en caso contrario backpack. Las líneas self/my/backpack en el destino significan mochila; ground - tierra.
- `timeout` - 4 solo forma, milisegundos. Enviado a CompactMoveItem en espera de confirmación; las coordenadas ground se toman de self, contenedor - 0xFFFF/0xFFFF/0.

## Valor devuelto

Bandera numérica int: 1 — selección interactiva aceptada o transferencia aceptada/confirmada según el formulario seleccionado; 0 - falla/artículo no adecuado. Un resultado sin argumentos no significa que el artículo ya haya sido transferido.

## Comportamiento

- CompactGrab conserva la forma histórica Grab(elemento)=1 unidad. Los formularios sin tiempo de espera usan CompactMoveItem sin forzar una espera de confirmación; el formulario con tiempo de espera especifica UO.Wait=true.
- La serie 0 da inmediatamente 0. Los objetos no resueltos/inapropiados se revisan más a fondo mediante MoveItem. Las reglas del servidor, la cantidad de pila y el contenedor actual afectan el resultado. Tres/cuatro argumentos no son coordenadas de colocación.
- cantidad<=0 solicita toda la pila. En un formulario con tiempo de espera, una pausa negativa se convierte en 0, pero se realiza al menos una verificación local; entre controles UO.Wait(10). La transferencia parcial se confirma mediante una disminución de la cantidad inicial, la transferencia completa se confirma mediante la asignación y para ground X/Y/Z. Esta es una observación del estado del mundo, no una nueva respuesta protocolaria de la solicitud ID; un estado ya adecuado puede dar 1 inmediatamente. El tiempo de espera indica 0 aunque es posible que la solicitud ya se haya enviado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Transfiere un artículo al contenedor especificado/receptor o abre la selección de artículos.

```csharp
var accepted = UO.Grab();
UO.Print(accepted);
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- CompactGrab conserva la forma histórica Grab(elemento)=1 unidad. Los formularios sin tiempo de espera usan CompactMoveItem sin forzar una espera de confirmación; el formulario con tiempo de espera especifica UO.Wait=true.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lastobject")))
    {
        UO.Print(UO.Grab("lastobject"));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La serie 0 da inmediatamente 0. Los objetos no resueltos/inapropiados se revisan más a fondo mediante MoveItem. Las reglas del servidor, la cantidad de pila y el contenedor actual afectan el resultado. Tres/cuatro argumentos no son coordenadas de colocación.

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
        if (Truth(UO.Exists("lastobject")))
        {
            UO.Print(UO.Grab(0, "lastobject", "backpack", 2000));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
