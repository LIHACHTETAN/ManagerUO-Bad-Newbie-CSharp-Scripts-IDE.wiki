[Українська](API-UO-MenuPresent) · [Русский](RU-API-UO-MenuPresent) · [English](EN-API-UO-MenuPresent) · [Deutsch](DE-API-UO-MenuPresent) · [Français](FR-API-UO-MenuPresent) · [Italiano](IT-API-UO-MenuPresent) · [Español](ES-API-UO-MenuPresent) · [繁體中文](ZH-TW-API-UO-MenuPresent) · [日本語](JA-API-UO-MenuPresent) · [한국어](KO-API-UO-MenuPresent)

# UO.MenuPresent

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.MenuPresent();
```

MenuPresent llama directamente a WaitingMenu.

## Parámetros

No hay parámetros.

## Valor devuelto

Bandera numérica int: 1 - hay un menú de servidor, 0 - no.

## Comportamiento

- MenuPresent llama directamente a WaitingMenu. No marca GetGumpsCount, menús contextuales ni ganchos registrados.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- MenuPresent llama directamente a WaitingMenu.

```csharp
UO.Print(UO.MenuPresent());
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- MenuPresent llama directamente a WaitingMenu. No marca GetGumpsCount, menús contextuales ni ganchos registrados.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.MenuPresent()))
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
        var before = UO.MenuPresent();
        UO.Wait(500);
        var after = UO.MenuPresent();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
