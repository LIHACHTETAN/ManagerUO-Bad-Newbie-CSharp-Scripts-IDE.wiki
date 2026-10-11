[Українська](API-UO-UseAbility) · [Русский](RU-API-UO-UseAbility) · [English](EN-API-UO-UseAbility) · [Deutsch](DE-API-UO-UseAbility) · [Français](FR-API-UO-UseAbility) · [Italiano](IT-API-UO-UseAbility) · [Español](ES-API-UO-UseAbility) · [繁體中文](ZH-TW-API-UO-UseAbility) · [日本語](JA-API-UO-UseAbility) · [한국어](KO-API-UO-UseAbility)

# UO.UseAbility

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.UseAbility(object? arg0);
```

Solicita la habilidad disponible para el arma actual.

## Parámetros

- `abilityName` — Nombre de la habilidad o int ID 1..AbilityData.Abilities.Length. Los nombres están normalizados: solo se almacenan y comparan letras/números en mayúsculas. El texto numérico significa ID.
- `abilityId` — Nombre de la habilidad o int ID 1..AbilityData.Abilities.Length. Los nombres están normalizados: solo se almacenan y comparan letras/números en mayúsculas. El texto numérico significa ID.

## Valor devuelto

Bandera numérica int: 1 - ID coincide con la habilidad primaria/secundaria del jugador actual y se llama el GameActions correspondiente; 0: ningún jugador, desconocido ID/nombre o habilidad no pertenece al arma actual.

## Comportamiento

- La forma de cadena usa ResolveAbility; puente numérico inmediato.UseAbility. Enmascara a 0x80 de dos habilidades actuales y combina ID, luego llama a UsePrimaryAbility o UseSecondaryAbility.
- Esto es una aceptación de una solicitud local, no una confirmación de un golpe, gasto de maná o activación por parte del servidor. Los ID disponibles se leen GetWeaponAbilities, el nombre activo es GetActiveAbility.
- GameActions alterna el bit de selección de habilidad 0x80. Una habilidad ya seleccionada envía ID 0 y la deselecciona; de lo contrario, ambos bits de selección se borran, se envía el ID seleccionado y luego su bit se establece localmente. Por lo tanto, volver a llamarlo puede desactivar la capacidad. Un cambio local no significa un acceso exitoso o una confirmación del servidor.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Solicita la habilidad disponible para el arma actual.

```csharp
UO.Print(UO.UseAbility("Armor Ignore"));
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- La forma de cadena usa ResolveAbility; puente numérico inmediato.UseAbility. Enmascara a 0x80 de dos habilidades actuales y combina ID, luego llama a UsePrimaryAbility o UseSecondaryAbility.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var abilities = UO.GetWeaponAbilities();
    if (Truth(UO.GetArrayLength(abilities) > 0))
    {
        UO.Print(UO.UseAbility(abilities[0]));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Esto es una aceptación de una solicitud local, no una confirmación de un golpe, gasto de maná o activación por parte del servidor. Los ID disponibles se leen GetWeaponAbilities, el nombre activo es GetActiveAbility.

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
        var id = UO.GetAbilityID("Armor Ignore");
        if (Truth(id > 0))
        {
            var accepted = UO.UseAbility(id);
            UO.Print(accepted);
            UO.Print(UO.GetActiveAbility());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
