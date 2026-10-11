[Українська](API-UO-SetMulPath) · [Русский](RU-API-UO-SetMulPath) · [English](EN-API-UO-SetMulPath) · [Deutsch](DE-API-UO-SetMulPath) · [Français](FR-API-UO-SetMulPath) · [Italiano](IT-API-UO-SetMulPath) · [Español](ES-API-UO-SetMulPath) · [繁體中文](ZH-TW-API-UO-SetMulPath) · [日本語](JA-API-UO-SetMulPath) · [한국어](KO-API-UO-SetMulPath)

# UO.SetMulPath

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SetMulPath(object? arg0);
```

Guarda la cadena de ruta mulPath en tiempo de ejecución.

## Parámetros

- `pathValue` — Texto a través de ToString; guardado como transmitido.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Asigna mulPath = ToString o la cadena vacía. El archivo no se abre, los datos del mapa no se recargan y esta función no verifica la disponibilidad de la ruta.
- Este es el almacenamiento de compatibilidad del tiempo de ejecución actual. No hay consumidores en el proyecto privado mulPath/showZ; el cambio no recarga los recursos ni cambia la visualización de la altura.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Guarda la cadena de ruta mulPath en tiempo de ejecución.

```csharp
UO.SetMulPath("C:\\Ultima Online");
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Asigna mulPath = ToString o la cadena vacía. El archivo no se abre, los datos del mapa no se recargan y esta función no verifica la disponibilidad de la ruta.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetMulPath("");
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Este es el almacenamiento de compatibilidad del tiempo de ejecución actual. No hay consumidores en el proyecto privado mulPath/showZ; el cambio no recarga los recursos ni cambia la visualización de la altura.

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
        ApplyValue("C:\\Ultima Online");
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetMulPath(value);
    }
}
```
