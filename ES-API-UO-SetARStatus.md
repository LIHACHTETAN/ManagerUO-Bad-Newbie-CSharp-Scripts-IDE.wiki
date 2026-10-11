[Українська](API-UO-SetARStatus) · [Русский](RU-API-UO-SetARStatus) · [English](EN-API-UO-SetARStatus) · [Deutsch](DE-API-UO-SetARStatus) · [Français](FR-API-UO-SetARStatus) · [Italiano](IT-API-UO-SetARStatus) · [Español](ES-API-UO-SetARStatus) · [繁體中文](ZH-TW-API-UO-SetARStatus) · [日本語](JA-API-UO-SetARStatus) · [한국어](KO-API-UO-SetARStatus)

# UO.SetARStatus

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SetARStatus(object? arg0);
```

Activa o desactiva la reconexión automática.

## Parámetros

- `Value` - 0 se apaga; cualquier número entero distinto de cero incluye.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- Puente.SetAutoReconnect cambia la configuración de reconexión automática. El valor se interpreta como habilitado != 0; No hay ningún inicio/cierre de sesión inmediato en el servidor.
- Cambia la configuración del cliente. El valor no es el resultado de una prueba de conexión y no confirma el procesamiento por parte del servidor.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Activa o desactiva la reconexión automática.

```csharp
UO.SetARStatus(1);
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Puente.SetAutoReconnect cambia la configuración de reconexión automática. El valor se interpreta como habilitado != 0; No hay ningún inicio/cierre de sesión inmediato en el servidor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetARStatus(0);
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Cambia la configuración del cliente. El valor no es el resultado de una prueba de conexión y no confirma el procesamiento por parte del servidor.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetARStatus(mode);
    }
}
```
