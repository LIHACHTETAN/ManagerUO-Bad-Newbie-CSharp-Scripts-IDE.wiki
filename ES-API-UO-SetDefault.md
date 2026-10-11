[Українська](API-UO-SetDefault) · [Русский](RU-API-UO-SetDefault) · [English](EN-API-UO-SetDefault) · [Deutsch](DE-API-UO-SetDefault) · [Français](FR-API-UO-SetDefault) · [Italiano](IT-API-UO-SetDefault) · [Español](ES-API-UO-SetDefault) · [繁體中文](ZH-TW-API-UO-SetDefault) · [日本語](JA-API-UO-SetDefault) · [한국어](KO-API-UO-SetDefault)

# UO.SetDefault

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SetDefault(object? arg0, object? arg1);
```

Guarda el alias serial nombrado en el estado de tiempo de ejecución.

## Parámetros

- `name`: alias del nombre como texto, el caso maneja el diccionario de objetos.
- `object` — Serie/alias vía Arg/GetObject. El nombre y el serial vienen en ese orden.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- ExecuteLegacyManualAlias llama a state.Objects.Set(Text(0),Arg(1)). No hay opción interactiva; No se comprueba la existencia de serial.
- Se trata de registrar el nombre del objeto, no de restablecer el perfil ni de cambiar todas las configuraciones a los valores predeterminados. En llamadas posteriores, el alias se resuelve nuevamente.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Guarda el alias serial nombrado en el estado de tiempo de ejecución.

```csharp
UO.SetDefault("manualObject", UO.Self());
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteLegacyManualAlias llama a state.Objects.Set(Text(0),Arg(1)). No hay opción interactiva; No se comprueba la existencia de serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetDefault("manualBag", UO.Backpack());
    UO.Print(UO.GetSerial("manualBag"));
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Se trata de registrar el nombre del objeto, no de restablecer el perfil ni de cambiar todas las configuraciones a los valores predeterminados. En llamadas posteriores, el alias se resuelve nuevamente.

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
            UO.SetDefault("manualTarget", id);
            UO.Print(UO.GetName("manualTarget"));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
