[Українська](API-UO-SetShowZ) · [Русский](RU-API-UO-SetShowZ) · [English](EN-API-UO-SetShowZ) · [Deutsch](DE-API-UO-SetShowZ) · [Français](FR-API-UO-SetShowZ) · [Italiano](IT-API-UO-SetShowZ) · [Español](ES-API-UO-SetShowZ) · [繁體中文](ZH-TW-API-UO-SetShowZ) · [日本語](JA-API-UO-SetShowZ) · [한국어](KO-API-UO-SetShowZ)

# UO.SetShowZ

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SetShowZ(object? arg0);
```

Cambia el indicador local showZ tiempo de ejecución.

## Parámetros

- `stateValue` - 0 se apaga; cualquier número entero distinto de cero incluye.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Asigna showZ el valor de 0 o 1 después de NumberConversions.ToInt. Esta función en sí no cambia las coordenadas y no envía el paquete.
- Este es el almacenamiento de compatibilidad del tiempo de ejecución actual. No hay consumidores en el proyecto privado mulPath/showZ; el cambio no recarga los recursos ni cambia la visualización de la altura.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cambia el indicador local showZ tiempo de ejecución.

```csharp
UO.SetShowZ(1);
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Asigna showZ el valor de 0 o 1 después de NumberConversions.ToInt. Esta función en sí no cambia las coordenadas y no envía el paquete.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetShowZ(0);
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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetShowZ(value);
    }
}
```
