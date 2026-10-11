[Українська](API-UO-UseItemOnMobile) · [Русский](RU-API-UO-UseItemOnMobile) · [English](EN-API-UO-UseItemOnMobile) · [Deutsch](DE-API-UO-UseItemOnMobile) · [Français](FR-API-UO-UseItemOnMobile) · [Italiano](IT-API-UO-UseItemOnMobile) · [Español](ES-API-UO-UseItemOnMobile) · [繁體中文](ZH-TW-API-UO-UseItemOnMobile) · [日本語](JA-API-UO-UseItemOnMobile) · [한국어](KO-API-UO-UseItemOnMobile)

# UO.UseItemOnMobile

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.UseItemOnMobile(object? arg0, object? arg1);
```

Prepara el objetivo del personaje y usa el objeto.

## Parámetros

- `ItemSerial` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.
- `TargetSerial` — Objeto serial/ID: int, cadena numérica/hexadecimal o alias establecido, por ejemplo "lasttarget". Esto no es graphic/type. Verifique el objeto cargado antes de actuar.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteClientApiCompatibility primero llama al puente.WaitTargetObject(TargetSerial), luego al puente.UseObject(ItemSerial). Los argumentos no se intercambian. Estas llamadas de puente directas no actualizan el tiempo de ejecución de TicksTarget/TicksUse.
- No comprueba el tipo de objetivo/elemento y no espera el cursor. La preparación del objetivo antes de su uso evita que se pierda un objetivo que llega rápidamente, pero el servidor aún determina si la acción es válida.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Prepara el objetivo del personaje y usa el objeto.

```csharp
UO.UseItemOnMobile("0x40001234", "self");
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteClientApiCompatibility primero llama al puente.WaitTargetObject(TargetSerial), luego al puente.UseObject(ItemSerial). Los argumentos no se intercambian. Estas llamadas de puente directas no actualizan el tiempo de ejecución de TicksTarget/TicksUse.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.GetSerial("lastobject");
    var mobile = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(item)) && Truth(UO.Exists(mobile)))
    {
        UO.UseItemOnMobile(item, mobile);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- No comprueba el tipo de objetivo/elemento y no espera el cursor. La preparación del objetivo antes de su uso evita que se pierda un objetivo que llega rápidamente, pero el servidor aún determina si la acción es válida.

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
        var item = UO.GetSerial("lastobject");
        if (Truth(UO.Exists(item)))
        {
            UO.UseItemOnMobile(item, "self");
            UO.Print(UO.Waiting());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
