[Українська](API-UO-SetReceivingContainer) · [Русский](RU-API-UO-SetReceivingContainer) · [English](EN-API-UO-SetReceivingContainer) · [Deutsch](DE-API-UO-SetReceivingContainer) · [Français](FR-API-UO-SetReceivingContainer) · [Italiano](IT-API-UO-SetReceivingContainer) · [Español](ES-API-UO-SetReceivingContainer) · [繁體中文](ZH-TW-API-UO-SetReceivingContainer) · [日本語](JA-API-UO-SetReceivingContainer) · [한국어](KO-API-UO-SetReceivingContainer)

# UO.SetReceivingContainer

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SetReceivingContainer();
void UO.SetReceivingContainer(object? arg0);
```

Establece el contenedor receptor para el futuro Grab.

## Parámetros

- `id` - Opcional serial/alias. "my"/"backpack" - mochila actual. El positivo ID se conserva sin verificación de existencia; 0/negativo/sin argumento borra la configuración.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- La cadena se resuelve GetObject, excepto el especial my/backpack. Puente.SetReceivingContainer asigna Estado.ReceivingContainer. El artículo no es transferido por esta llamada.
- Después de limpiar, Grab usa la mochila sin un propósito explícito. Un ID positivo por sí solo no confirma que el contenedor esté cargado o sea accesible para el servidor.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Establece el contenedor receptor para el futuro Grab.

```csharp
UO.SetReceivingContainer("backpack");
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- La cadena se resuelve GetObject, excepto el especial my/backpack. Puente.SetReceivingContainer asigna Estado.ReceivingContainer. El artículo no es transferido por esta llamada.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetReceivingContainer();
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Después de limpiar, Grab usa la mochila sin un propósito explícito. Un ID positivo por sí solo no confirma que el contenedor esté cargado o sea accesible para el servidor.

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
        var bag = UO.GetSerial("lastcontainer");
        if (Truth(UO.IsContainer(bag)))
        {
            UO.SetReceivingContainer(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
