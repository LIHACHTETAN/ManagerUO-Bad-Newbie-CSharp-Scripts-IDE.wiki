[Українська](API-UO-StealthCnt) · [Русский](RU-API-UO-StealthCnt) · [English](EN-API-UO-StealthCnt) · [Deutsch](DE-API-UO-StealthCnt) · [Français](FR-API-UO-StealthCnt) · [Italiano](IT-API-UO-StealthCnt) · [Español](ES-API-UO-StealthCnt) · [繁體中文](ZH-TW-API-UO-StealthCnt) · [日本語](JA-API-UO-StealthCnt) · [한국어](KO-API-UO-StealthCnt)

# UO.StealthCnt

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.StealthCnt();
```

Lee el contador de compensación de sigilo local del personaje.

## Parámetros

No hay parámetros.

## Valor devuelto

int es la suma acumulada max(abs(deltaX),abs(deltaY)) entre llamadas en IsHidden. Este no es un número garantizado de pasos sigilosos del servidor ni el límite restante.

## Comportamiento

- Sin el Reproductor o cuando el Reproductor no está oculto, restablece el recuento=0 y guarda el X/Y actual (o -1). Cuando es sigiloso, se compara con el X/Y guardado anteriormente, agrega desplazamiento y actualiza las coordenadas.
- El contador cambia a medida que se lee. Se puede omitir el avance y retroceso entre llamadas; cambiar Z sin X/Y no aumenta el contador.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee el contador de compensación de sigilo local del personaje.

```csharp
UO.Print(UO.StealthCnt());
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Sin el Reproductor o cuando el Reproductor no está oculto, restablece el recuento=0 y guarda el X/Y actual (o -1). Cuando es sigiloso, se compara con el X/Y guardado anteriormente, agrega desplazamiento y actualiza las coordenadas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.StealthCnt();
    UO.Wait(500);
    UO.Print(UO.StealthCnt() - before);
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El contador cambia a medida que se lee. Se puede omitir el avance y retroceso entre llamadas; cambiar Z sin X/Y no aumenta el contador.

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
        if (Truth(UO.Hidden()))
        {
            UO.Print(UO.StealthCnt());
        }
        else
        {
            UO.Print(UO.StealthCnt());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
