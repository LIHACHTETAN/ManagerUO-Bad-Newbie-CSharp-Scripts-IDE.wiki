[Українська](API-UO-LastTile) · [Русский](RU-API-UO-LastTile) · [English](EN-API-UO-LastTile) · [Deutsch](DE-API-UO-LastTile) · [Français](FR-API-UO-LastTile) · [Italiano](IT-API-UO-LastTile) · [Español](ES-API-UO-LastTile) · [繁體中文](ZH-TW-API-UO-LastTile) · [日本語](JA-API-UO-LastTile) · [한국어](KO-API-UO-LastTile)

# UO.LastTile

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.LastTile();
int UO.LastTile(object? arg0);
```

Lee el último destino de mosaico guardado.

## Parámetros

- `index` - Opcional int 0..3: 0=graphic, 1=X, 2=Y, 3=Z. Fuera de rango - 0. Sin índice, se devuelve la fila de todo el registro.

## Valor devuelto

Sin argumentos string "graphic X Y Z" con campos decimales; con índice - int de un campo. La entrada faltante/corta se rellena con ceros.

## Comportamiento

- NormalizeLastTile completa los campos que faltan hasta cuatro. La línea no contiene map/hue/serial. El valor 0 puede significar una graphic/coordenada real o ningún campo.
- El comando solo lee el destino del mosaico guardado; no crea un objetivo y no selecciona una nueva celda. WaitTargetTile("lasttile") utiliza una verificación de presencia de registros separada.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee el último destino de mosaico guardado.

```csharp
UO.Print(UO.LastTile());
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- NormalizeLastTile completa los campos que faltan hasta cuatro. La línea no contiene map/hue/serial. El valor 0 puede significar una graphic/coordenada real o ningún campo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.LastTile(1));
    UO.Print(UO.LastTile(2));
    UO.Print(UO.LastTile(3));
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- El comando solo lee el destino del mosaico guardado; no crea un objetivo y no selecciona una nueva celda. WaitTargetTile("lasttile") utiliza una verificación de presencia de registros separada.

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
        var graphic = UO.LastTile(0);
        var x = UO.LastTile(1);
        var y = UO.LastTile(2);
        var z = UO.LastTile(3);
        UO.Print(Convert.ToString(graphic) + " " + Convert.ToString(x) + " " + Convert.ToString(y) + " " + Convert.ToString(z));
        return null;
    }
}
```
