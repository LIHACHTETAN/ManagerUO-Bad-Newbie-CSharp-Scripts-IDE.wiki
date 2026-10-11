[Українська](API-UO-ContainerOff) · [Русский](RU-API-UO-ContainerOff) · [English](EN-API-UO-ContainerOff) · [Deutsch](DE-API-UO-ContainerOff) · [Français](FR-API-UO-ContainerOff) · [Italiano](IT-API-UO-ContainerOff) · [Español](ES-API-UO-ContainerOff) · [繁體中文](ZH-TW-API-UO-ContainerOff) · [日本語](JA-API-UO-ContainerOff) · [한국어](KO-API-UO-ContainerOff)

# UO.ContainerOff

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.ContainerOff();
```

Restablece el contenedor de tiempo de ejecución de recepción designado.

## Parámetros

No hay parámetros.

## Valor devuelto

void: sin valor de retorno.

## Comportamiento

- Llama a UnsetReceivingContainer y escribe Estado.ReceivingContainer=0. Las siguientes operaciones de Grab sin una asignación explícita utilizan la mochila, si hay una disponible. Los artículos no se mueven y la ventana del contenedor no se cierra.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Restablecer asignación: guión directo

**Parámetros y flujo de ejecución:**

- El estado ReceivingContainer se convierte en 0.

```csharp
UO.ContainerOff();
```

### 2. Restablecer después de la asignación - función de script

**Parámetros y flujo de ejecución:**

- La asignación está borrada; la acción no mueve el contenido.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetReceivingContainer("backpack");
    UO.ContainerOff();
    return null;
}
```

### 3. Restablecer - Clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El estado nulo permite un reinicio repetido.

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
        UO.ContainerOff();
        UO.ContainerOff();
        return null;
    }
}
```
