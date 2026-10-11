[Українська](API-UO-Set) · [Русский](RU-API-UO-Set) · [English](EN-API-UO-Set) · [Deutsch](DE-API-UO-Set) · [Français](FR-API-UO-Set) · [Italiano](IT-API-UO-Set) · [Español](ES-API-UO-Set) · [繁體中文](ZH-TW-API-UO-Set) · [日本語](JA-API-UO-Set) · [한국어](KO-API-UO-Set)

# UO.Set

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Set(object? arg0, object? arg1);
```

Cambia una de las tres configuraciones heredadas.

## Parámetros

- `name` — Cadena que no distingue entre mayúsculas y minúsculas: "finddistance", "grabdelay" o "equipfordress". El nombre desconocido se ignora silenciosamente.
- `value` — int o double/0x-text. Para la forma de cadena TryStr2Int; El texto incorrecto se convierte en 0, no en un error.
- `valueStr` — int o double/0x-text. Para la forma de cadena TryStr2Int; El texto incorrecto se convierte en 0, no en un error.

## Valor devuelto

void - sin valor. Llame en una línea separada; la finalización no confirma la acción del servidor.

## Comportamiento

- puente de llamadas de distancia.SetFindDistance, puente de llamadas de retardo.SetGrabDelay, equipofordress asigna estado.UseEquipForDress. Estas son tres configuraciones separadas; No existe un fijador universal para propiedades arbitrarias.
- El valor de la cadena se convierte primero a TryStr2Int con fallback=0. Por lo tanto, un error tipográfico puede escribir 0 en la configuración reconocida. Set no busca objetos y no se cambia de ropa.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Cambia una de las tres configuraciones heredadas.

```csharp
UO.Set("finddistance", 10);
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- puente de llamadas de distancia.SetFindDistance, puente de llamadas de retardo.SetGrabDelay, equipofordress asigna estado.UseEquipForDress. Estas son tres configuraciones separadas; No existe un fijador universal para propiedades arbitrarias.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El valor de la cadena se convierte primero a TryStr2Int con fallback=0. Por lo tanto, un error tipográfico puede escribir 0 en la configuración reconocida. Set no busca objetos y no se cambia de ropa.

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```
