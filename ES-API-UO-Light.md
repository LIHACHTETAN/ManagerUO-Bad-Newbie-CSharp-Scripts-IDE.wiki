[Українська](API-UO-Light) · [Русский](RU-API-UO-Light) · [English](EN-API-UO-Light) · [Deutsch](DE-API-UO-Light) · [Français](FR-API-UO-Light) · [Italiano](IT-API-UO-Light) · [Español](ES-API-UO-Light) · [繁體中文](ZH-TW-API-UO-Light) · [日本語](JA-API-UO-Light) · [한국어](KO-API-UO-Light)

# UO.Light

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Light();
void UO.Light(object? arg0);
```

Establece localmente la iluminación general del cliente.

## Parámetros

- `value` — Entero opcional: 0..30, limitado a este rango. La forma sin argumentos utiliza 0; Esto es una escritura, no una lectura.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias pasa Arg(0), donde el argumento que falta es 0. SetLight asigna Light.Overall y Light.RealOverall un valor de byte limitado.
- No cambia la iluminación de otros jugadores y no la solicita al servidor. El siguiente paquete de servidor de iluminación puede reemplazar el valor.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Establece localmente la iluminación general del cliente.

```csharp
UO.Light();
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias pasa Arg(0), donde el argumento que falta es 0. SetLight asigna Light.Overall y Light.RealOverall un valor de byte limitado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Light(15);
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- No cambia la iluminación de otros jugadores y no la solicita al servidor. El siguiente paquete de servidor de iluminación puede reemplazar el valor.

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
        UO.Light(99);
        UO.Print("Light clamped to 30");
        return null;
    }
}
```
