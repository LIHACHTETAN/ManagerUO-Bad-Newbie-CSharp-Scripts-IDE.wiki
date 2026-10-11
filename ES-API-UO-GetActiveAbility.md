[Українська](API-UO-GetActiveAbility) · [Русский](RU-API-UO-GetActiveAbility) · [English](EN-API-UO-GetActiveAbility) · [Deutsch](DE-API-UO-GetActiveAbility) · [Français](FR-API-UO-GetActiveAbility) · [Italiano](IT-API-UO-GetActiveAbility) · [Español](ES-API-UO-GetActiveAbility) · [繁體中文](ZH-TW-API-UO-GetActiveAbility) · [日本語](JA-API-UO-GetActiveAbility) · [한국어](KO-API-UO-GetActiveAbility)

# UO.GetActiveAbility

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetActiveAbility();
```

Lee el nombre de la habilidad de combate activada de tu personaje.

## Parámetros

No hay parámetros.

## Valor devuelto

string es el nombre en inglés de la habilidad activada, por ejemplo Armor Ignore. Cadena "0" si no hay ninguna habilidad activada o falta un personaje. Esto no es una habilidad int 0, ni una habilidad ID, ni es una confirmación de un golpe exitoso.

## Comportamiento

- Se leen las banderas PrimaryAbility/SecondaryAbility del carácter actual. Si ambas están activas, se elige la habilidad principal. La marca de actividad se elimina del número antes de buscar el nombre.
- Los datos se leen localmente; el captador en sí no activa la habilidad y no consume maná. Después del ataque, el servidor puede eliminar la activación.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Mostrar habilidad activa - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos; Se lee el carácter del cliente actual.
- Si no hay activación, se imprime la cadena 0.

```csharp
var name = UO.GetActiveAbility();
UO.Print(name);
```

### 2. Activar una habilidad principal solo si no hay ninguna activa - función de script

**Parámetros y flujo de ejecución:**

- La comparación se realiza con la cadena 0. UsePrimaryAbility se llama por separado.
- Esta es una solicitud de activación, no una prueba de un ataque exitoso. La disponibilidad depende de las armas y las reglas del servidor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetActiveAbility() == "0"))
    {
        UO.UsePrimaryAbility();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Convertir nombre a habilidades ID - Clase de script

**Parámetros y flujo de ejecución:**

- GetAbilityID recibe el nombre devuelto por el captador.
- La habilidad ID no es el arma o personaje serial. En primer lugar, se descarta la ausencia de una habilidad activa.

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
        var name = UO.GetActiveAbility();
        if (Truth(name != "0"))
        {
            var id = UO.GetAbilityID(name);
            UO.Print("Ability ID: " + Convert.ToString(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
