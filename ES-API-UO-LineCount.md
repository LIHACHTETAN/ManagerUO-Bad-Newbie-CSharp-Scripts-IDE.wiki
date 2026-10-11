[Українська](API-UO-LineCount) · [Русский](RU-API-UO-LineCount) · [English](EN-API-UO-LineCount) · [Deutsch](DE-API-UO-LineCount) · [Français](FR-API-UO-LineCount) · [Italiano](IT-API-UO-LineCount) · [Español](ES-API-UO-LineCount) · [繁體中文](ZH-TW-API-UO-LineCount) · [日本語](JA-API-UO-LineCount) · [한국어](KO-API-UO-LineCount)

# UO.LineCount

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.LineCount();
```

Lee el número de filas coincidentes de la última búsqueda.

## Parámetros

No hay parámetros.

## Valor devuelto

int es el número de registros coincidentes en la última área marcada. 0 si no hay coincidencias; para newestOnly=true no más de 1. Este no es el número de líneas en todo el registro, ni el número de apariciones de una subcadena en un mensaje, ni la posición del texto encontrado.

## Comportamiento

- La búsqueda tiene en cuenta el límite, el tiempo, serial, hue y un argumento SetJournalLine. Directo Journal/GetJournal no vuelve a calcular el contador. La limpieza lo restablece. El contador pertenece al puente del script actual.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Todos los partidos son guión directo.

**Parámetros y flujo de ejecución:**

- Busca sin límite y regístrate. Se cuentan las líneas, no el número de minerales dentro de la línea.
- resultado — posición más 1; fósforos: una cantidad separada.

```csharp
var result = UO.InJournal("ore", -1);
var matches = UO.LineCount();
UO.Print(Convert.ToString(matches));
```

### 2. Las coincidencias entre las últimas diez líneas son función del guión.

**Parámetros y flujo de ejecución:**

- 10 — número máximo de líneas a comprobar; Se tiene en cuenta el caso.
- El recuento puede oscilar entre 0 y 10, incluso si hay muchas más coincidencias antiguas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var result = UO.InJournal("ore", 10);
    UO.Print(Convert.ToString(UO.LineCount()));
    return null;
}
```

### 3. Búsqueda de finalización anticipada: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- serial/color=-1, time=0/0: los filtros están deshabilitados. true detiene la búsqueda en la primera línea coincidente.
- checkedMatches es igual a 0 o 1 y no indica el número total de coincidencias en todo el registro.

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
        var result = UO.InJournal("ore", -1, -1, 0, 0, true, false);
        var checkedMatches = UO.LineCount();
        UO.Print(Convert.ToString(checkedMatches));
        return null;
    }
}
```
