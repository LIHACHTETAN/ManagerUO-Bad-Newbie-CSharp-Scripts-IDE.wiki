[Українська](API-UO-WaitingMenu) · [Русский](RU-API-UO-WaitingMenu) · [English](EN-API-UO-WaitingMenu) · [Deutsch](DE-API-UO-WaitingMenu) · [Français](FR-API-UO-WaitingMenu) · [Italiano](IT-API-UO-WaitingMenu) · [Español](ES-API-UO-WaitingMenu) · [繁體中文](ZH-TW-API-UO-WaitingMenu) · [日本語](JA-API-UO-WaitingMenu) · [한국어](KO-API-UO-WaitingMenu)

# UO.WaitingMenu

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.WaitingMenu();
```

Lee _world.ServerMenus.Snapshot().Length != 0.

## Parámetros

No hay parámetros.

## Valor devuelto

Bandera numérica int: 1 - ServerMenus tiene al menos un menú, 0 - no. Esto es tener un menú, no esperar un guión.

## Comportamiento

- Lee _world.ServerMenus.Snapshot().Length != 0. Los menús del servidor heredado están separados de los menús contextuales y del servidor normal.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee _world.ServerMenus.Snapshot().Length != 0.

```csharp
UO.Print(UO.WaitingMenu());
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Lee _world.ServerMenus.Snapshot().Length != 0. Los menús del servidor heredado están separados de los menús contextuales y del servidor normal.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.WaitingMenu()))
    {
        UO.Print(UO.GetLastMenuItems());
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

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
        var before = UO.WaitingMenu();
        UO.Wait(500);
        var after = UO.WaitingMenu();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
