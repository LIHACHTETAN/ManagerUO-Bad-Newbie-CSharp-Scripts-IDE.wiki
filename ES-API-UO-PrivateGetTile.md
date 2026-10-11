[Українська](API-UO-PrivateGetTile) · [Русский](RU-API-UO-PrivateGetTile) · [English](EN-API-UO-PrivateGetTile) · [Deutsch](DE-API-UO-PrivateGetTile) · [Français](FR-API-UO-PrivateGetTile) · [Italiano](IT-API-UO-PrivateGetTile) · [Español](ES-API-UO-PrivateGetTile) · [繁體中文](ZH-TW-API-UO-PrivateGetTile) · [日本語](JA-API-UO-PrivateGetTile) · [한국어](KO-API-UO-PrivateGetTile)

# UO.PrivateGetTile

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.PrivateGetTile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Busca el primer graphic en el rango dado en la celda local.

## Parámetros

- `x` — coordenadas mundiales int del mapa actual.
- `y` — coordenadas mundiales int del mapa actual.
- `unknown`: el parámetro heredado int se conserva en la sintaxis, pero el puente no lo utiliza.
- `minTile` - int límites inclusivos graphic. El orden no cambia automáticamente; minTile>maxTile no coincide.
- `maxTile` - int límites inclusivos graphic. El orden no cambia automáticamente; minTile>maxTile no coincide.

## Valor devuelto

string "0xXXXX" del primer graphic coincidente; "0x0000": no hay coincidencias o el mapa no está cargado. El graphic=0 real también tiene esta representación.

## Comportamiento

- PrivateGetTile atraviesa la cadena TNext de todos los objetos de celda en el orden del mapa y compara graphic>=minTile && graphic<=maxTile. Solo Estático no filtra y no tiene en cuenta hue/altura.
- Sin solicitud de Pathfinder/servidor. Para una geometría estructurada precisa, utilice GetWorldCell/ReadStaticsXY. El guardia de una carta faltante devuelve el centinela anterior que no coincidió.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Busca el primer graphic en el rango dado en la celda local.

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- PrivateGetTile atraviesa la cadena TNext de todos los objetos de celda en el orden del mapa y compara graphic>=minTile && graphic<=maxTile. Solo Estático no filtra y no tiene en cuenta hue/altura.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Sin solicitud de Pathfinder/servidor. Para una geometría estructurada precisa, utilice GetWorldCell/ReadStaticsXY. El guardia de una carta faltante devuelve el centinela anterior que no coincidió.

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
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
