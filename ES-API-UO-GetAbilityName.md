[Українська](API-UO-GetAbilityName) · [Русский](RU-API-UO-GetAbilityName) · [English](EN-API-UO-GetAbilityName) · [Deutsch](DE-API-UO-GetAbilityName) · [Français](FR-API-UO-GetAbilityName) · [Italiano](IT-API-UO-GetAbilityName) · [Español](ES-API-UO-GetAbilityName) · [繁體中文](ZH-TW-API-UO-GetAbilityName) · [日本語](JA-API-UO-GetAbilityName) · [한국어](KO-API-UO-GetAbilityName)

# UO.GetAbilityName

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.GetAbilityName(object? arg0);
```

Devuelve el nombre de la habilidad de un arma desde su directorio ID.

## Parámetros

- `abilityId` - int: la indexación de ID comienza con 1; El puente dice AbilityData.Abilities[abilityId-1].

## Valor devuelto

string nombre del directorio. Para ID menor que 1 o mayor que la longitud del directorio, se devuelve una cadena vacía.

## Comportamiento

- La lectura es local y no activa la habilidad. ID del catálogo no significa que la habilidad esté presente en el arma actual.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Nombre - guión directo

**Parámetros y flujo de ejecución:**

- ID 1 coincide con el primer elemento del directorio.

```csharp
var name = UO.GetAbilityName(1);
UO.Print(name);
```

### 2. Resolución inversa: función de script

**Parámetros y flujo de ejecución:**

- El nombre se devuelve según ID encontrado por el solucionador.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetAbilityID("Armor Ignore");
    if (Truth(id > 0))
    {
        UO.Print(UO.GetAbilityName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. ID no válido - clase de script

**Parámetros y flujo de ejecución:**

- ID 0 devuelve una cadena de longitud 0.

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
        var name = UO.GetAbilityName(0);
        UO.Print(Convert.ToString(Len(name)));
        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
}
```
