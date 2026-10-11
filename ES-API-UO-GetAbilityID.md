[Українська](API-UO-GetAbilityID) · [Русский](RU-API-UO-GetAbilityID) · [English](EN-API-UO-GetAbilityID) · [Deutsch](DE-API-UO-GetAbilityID) · [Français](FR-API-UO-GetAbilityID) · [Italiano](IT-API-UO-GetAbilityID) · [Español](ES-API-UO-GetAbilityID) · [繁體中文](ZH-TW-API-UO-GetAbilityID) · [日本語](JA-API-UO-GetAbilityID) · [한국어](KO-API-UO-GetAbilityID)

# UO.GetAbilityID

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.GetAbilityID(object? arg0);
```

Resuelve el nombre de la habilidad del arma o la cadena numérica en el directorio del cliente ID.

## Parámetros

- `abilityName` - string: nombre AbilityData, enumeración Nombre de habilidad o decimal ID. Los espacios/puntuación se eliminan al comparar nombres y no distinguen entre mayúsculas y minúsculas.

## Valor devuelto

int 1..AbilityData.Abilities.Length - habilidad conocida; 0 es un nombre desconocido, una cadena normalizada vacía o un ID numérico fuera del directorio.

## Comportamiento

- ResolveClassicUOAbilityId primero analiza el int decimal, luego compara el directorio normalizado y los nombres de enumeración. El comando no activa la habilidad ni verifica la compatibilidad con el arma actual.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Nombre de resolución: guión directo

**Parámetros y flujo de ejecución:**

- El número representa el ID del catálogo, no el uso de la habilidad.

```csharp
var id = UO.GetAbilityID("Armor Ignore");
UO.Print(Convert.ToString(id));
```

### 2. Cadena numérica: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La línea 1 atraviesa la ruta numérica del solucionador.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetAbilityID("1");
    UO.Print(Convert.ToString(id));
    return null;
}
```

### 3. Nombre desconocido: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Un nombre faltante devuelve 0.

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
        var id = UO.GetAbilityID("unknown-example-ability");
        UO.Print(Convert.ToString(id));
        return null;
    }
}
```
