[Українська](API-UO-SaveConfig) · [Русский](RU-API-UO-SaveConfig) · [English](EN-API-UO-SaveConfig) · [Deutsch](DE-API-UO-SaveConfig) · [Français](FR-API-UO-SaveConfig) · [Italiano](IT-API-UO-SaveConfig) · [Español](ES-API-UO-SaveConfig) · [繁體中文](ZH-TW-API-UO-SaveConfig) · [日本語](JA-API-UO-SaveConfig) · [한국어](KO-API-UO-SaveConfig)

# UO.SaveConfig

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SaveConfig();
```

Guarda el perfil ClassicUO actual.

## Parámetros

No hay parámetros.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- SaveConfig llama a ProfileManager.SaveCurrentProfile a través de Invocar. El comando escribe la configuración del perfil local; el camino se toma desde ProfileManager.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Guarda el perfil ClassicUO actual.

```csharp
UO.SaveConfig();
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- SaveConfig llama a ProfileManager.SaveCurrentProfile a través de Invocar. El comando escribe la configuración del perfil local; el camino se toma desde ProfileManager.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.SaveConfig();
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.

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
        UO.SaveConfig();
        UO.Print(UO.ShardPath());
        return null;
    }
}
```
