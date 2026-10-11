[Українська](API-UO-SetGump) · [Русский](RU-API-UO-SetGump) · [English](EN-API-UO-SetGump) · [Deutsch](DE-API-UO-SetGump) · [Français](FR-API-UO-SetGump) · [Italiano](IT-API-UO-SetGump) · [Español](ES-API-UO-SetGump) · [繁體中文](ZH-TW-API-UO-SetGump) · [日本語](JA-API-UO-SetGump) · [한국어](KO-API-UO-SetGump)

# UO.SetGump

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SetGump(object? arg0, object? arg1, object? arg2);
void UO.SetGump(object? arg0, object? arg1, object? arg2, object? arg3);
```

Cambia el campo de un servidor existente.

## Parámetros

- `gumpId`: solo formato de cuatro argumentos: serial/id o índice de gump cero. El formulario con tres usos -1 - el último gump seleccionado/.
- `identifier` — Cadena "casilla de verificación", "radio" o "entrada de texto", las mayúsculas y minúsculas no son importantes. Un nombre no admitido no cambia el campo.
- `key` - int: primer elemento LocalSerial/ID, luego índice cero entre elementos del tipo especificado. Ningún elemento: mensaje de error.
- `stateValue` — Para casilla de verificación/radio: "marcado", "true" no distingue entre mayúsculas y minúsculas o se reconoce distinto de cero int incluye; el otro se apaga. Para entrada de texto: todo el texto hasta ToString.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- SetGumpValue llama a TrySetGumpValue; con 0 muestra un mensaje. Cambia el campo local de un gump ya existente y no registra un gancho esperando una nueva ventana.
- Cambiar la casilla de verificación/entrada de texto no envía una respuesta al servidor por sí solo. Para responder, seleccione el botón vía SendGumpSelect/WaitGump; Los botones de opción se procesan en una vista separada.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cambia el campo de un servidor existente.

```csharp
if (Truth(UO.GetGumpsCount() > 0))
{
    UO.SetGump("checkbox", 0, 1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- SetGumpValue llama a TrySetGumpValue; con 0 muestra un mensaje. Cambia el campo local de un gump ya existente y no registra un gancho esperando una nueva ventana.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.GetGumpsCount() > 0))
    {
        UO.SetGump(0, "textentry", 0, "Example");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Cambiar la casilla de verificación/entrada de texto no envía una respuesta al servidor por sí solo. Para responder, seleccione el botón vía SendGumpSelect/WaitGump; Los botones de opción se procesan en una vista separada.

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
        if (Truth(UO.GetGumpsCount() > 0))
        {
            UO.SetGump("radio", 0, "true");
            UO.SetGump("checkbox", 0, 0);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
