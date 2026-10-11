[Українська](API-UO-UnsetReceivingContainer) · [Русский](RU-API-UO-UnsetReceivingContainer) · [English](EN-API-UO-UnsetReceivingContainer) · [Deutsch](DE-API-UO-UnsetReceivingContainer) · [Français](FR-API-UO-UnsetReceivingContainer) · [Italiano](IT-API-UO-UnsetReceivingContainer) · [Español](ES-API-UO-UnsetReceivingContainer) · [繁體中文](ZH-TW-API-UO-UnsetReceivingContainer) · [日本語](JA-API-UO-UnsetReceivingContainer) · [한국어](KO-API-UO-UnsetReceivingContainer)

# UO.UnsetReceivingContainer

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.UnsetReceivingContainer();
```

Borra el contenedor de recepción guardado.

## Parámetros

No hay parámetros.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- UnsetReceivingContainer asigna ReceivingContainer=0. Posteriormente Grab usa una mochila sin un propósito explícito. Los artículos no se transfieren.
- Modifica o muestra solo los datos locales especificados. Este comando no tiene confirmación del servidor.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Borra el contenedor de recepción guardado.

```csharp
UO.UnsetReceivingContainer();
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- UnsetReceivingContainer asigna ReceivingContainer=0. Posteriormente Grab usa una mochila sin un propósito explícito. Los artículos no se transfieren.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetReceivingContainer("backpack");
    UO.UnsetReceivingContainer();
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
        UO.UnsetReceivingContainer();
        UO.Print(UO.Backpack());
        return null;
    }
}
```
