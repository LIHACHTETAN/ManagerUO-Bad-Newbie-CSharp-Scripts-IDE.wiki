[Українська](API-UO-Forget) · [Русский](RU-API-UO-Forget) · [English](EN-API-UO-Forget) · [Deutsch](DE-API-UO-Forget) · [Français](FR-API-UO-Forget) · [Italiano](IT-API-UO-Forget) · [Español](ES-API-UO-Forget) · [繁體中文](ZH-TW-API-UO-Forget) · [日本語](JA-API-UO-Forget) · [한국어](KO-API-UO-Forget)

# UO.Forget

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Forget(object? arg0);
```

Sin un mensaje, elimina el nombre almacenado de los objetos en tiempo de ejecución.

## Parámetros

- `name`: el nombre de la entrada que se convierte en string.

## Valor devuelto

void: sin valor de retorno.

## Comportamiento

- La rama llama a state.Objects.Remove. A diferencia de DeleteObject, este formulario no imprime una confirmación ni informa que falta un nombre. El objeto del mundo del juego no se elimina.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Eliminar nombre temporal - script directo

**Parámetros y flujo de ejecución:**

- Solo se elimina la asociación del nombre con serial.

```csharp
UO.EasyObject("temporary",UO.Self());
UO.Forget("temporary");
```

### 2. Nombre faltante: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se permite un nombre faltante sin mensaje.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Forget("missing-example-name");
    return null;
}
```

### 3. Nombre de la variable - clase de script

**Parámetros y flujo de ejecución:**

- La eliminación se refiere a la cadena de nombre exacta.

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
        var name = "temporary";
        UO.EasyObject(name, UO.Self());
        UO.Forget(name);
        return null;
    }
}
```
