[Українська](API-UO-UsePrimaryAbility) · [Русский](RU-API-UO-UsePrimaryAbility) · [English](EN-API-UO-UsePrimaryAbility) · [Deutsch](DE-API-UO-UsePrimaryAbility) · [Français](FR-API-UO-UsePrimaryAbility) · [Italiano](IT-API-UO-UsePrimaryAbility) · [Español](ES-API-UO-UsePrimaryAbility) · [繁體中文](ZH-TW-API-UO-UsePrimaryAbility) · [日本語](JA-API-UO-UsePrimaryAbility) · [한국어](KO-API-UO-UsePrimaryAbility)

# UO.UsePrimaryAbility

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.UsePrimaryAbility();
```

Invoca la habilidad principal del arma.

## Parámetros

No hay parámetros.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- UsePrimaryAbility transmite GameActions.UsePrimaryAbility(_world) a través de Invoke. No se devuelve ningún cartel de aceptación; La capacidad activa se comprueba por separado.
- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.
- GameActions alterna el bit de selección de habilidad 0x80. Una habilidad ya seleccionada envía ID 0 y la deselecciona; de lo contrario, ambos bits de selección se borran, se envía el ID seleccionado y luego su bit se establece localmente. Por lo tanto, volver a llamarlo puede desactivar la capacidad. Un cambio local no significa un acceso exitoso o una confirmación del servidor.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Invoca la habilidad principal del arma.

```csharp
UO.UsePrimaryAbility();
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- UsePrimaryAbility transmite GameActions.UsePrimaryAbility(_world) a través de Invoke. No se devuelve ningún cartel de aceptación; La capacidad activa se comprueba por separado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.GetWeaponAbilities());
    UO.UsePrimaryAbility();
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- En los ejemplos, UO.Wait especifica solo una pausa del script; el final de la pausa no prueba que el servidor haya completado la solicitud.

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
        UO.UsePrimaryAbility();
        UO.Print(UO.GetActiveAbility());
        return null;
    }
}
```
