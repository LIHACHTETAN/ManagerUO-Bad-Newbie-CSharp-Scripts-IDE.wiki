[Українська](API-UO-ReqProfile) · [Русский](RU-API-UO-ReqProfile) · [English](EN-API-UO-ReqProfile) · [Deutsch](DE-API-UO-ReqProfile) · [Français](FR-API-UO-ReqProfile) · [Italiano](IT-API-UO-ReqProfile) · [Español](ES-API-UO-ReqProfile) · [繁體中文](ZH-TW-API-UO-ReqProfile) · [日本語](JA-API-UO-ReqProfile) · [한국어](KO-API-UO-ReqProfile)

# UO.ReqProfile

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.ReqProfile();
void UO.ReqProfile(object? arg0);
```

Imprime el texto del perfil conocido del personaje.

## Parámetros

- `mobile` - Opcional serial/alias. Sin argumento - "lasttarget". Este no es un perfil de configuración local ClassicUO.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias llama a GetProfile, luego SystemMessage. Bridge.GetProfile envía RequestProfile, luego hasta 3 segundos verifica CharacterPanels.Profile.CurrentText con pausas 25 ms. El texto ya existente se puede devolver inmediatamente; con el tiempo de espera, muestra un mensaje y muestra una línea vacía. Este comando imprime el texto pero no lo devuelve.
- Para el valor de string utilice UO.GetProfile. La presencia de texto no es prueba de un cambio de nombre exitoso o del estado del personaje.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Imprime el texto del perfil conocido del personaje.

```csharp
UO.ReqProfile();
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias llama a GetProfile, luego SystemMessage. Bridge.GetProfile envía RequestProfile, luego hasta 3 segundos verifica CharacterPanels.Profile.CurrentText con pausas 25 ms. El texto ya existente se puede devolver inmediatamente; con el tiempo de espera, muestra un mensaje y muestra una línea vacía. Este comando imprime el texto pero no lo devuelve.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ReqProfile("self");
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Para el valor de string utilice UO.GetProfile. La presencia de texto no es prueba de un cambio de nombre exitoso o del estado del personaje.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.ReqProfile(id);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
