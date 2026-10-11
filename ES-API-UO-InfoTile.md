[Українська](API-UO-InfoTile) · [Русский](RU-API-UO-InfoTile) · [English](EN-API-UO-InfoTile) · [Deutsch](DE-API-UO-InfoTile) · [Français](FR-API-UO-InfoTile) · [Italiano](IT-API-UO-InfoTile) · [Español](ES-API-UO-InfoTile) · [繁體中文](ZH-TW-API-UO-InfoTile) · [日本語](JA-API-UO-InfoTile) · [한국어](KO-API-UO-InfoTile)

# UO.InfoTile

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.InfoTile();
void UO.InfoTile(object? arg0);
void UO.InfoTile(object? arg0, object? arg1);
```

Muestra información sobre el objeto terrestre/estático del mapa actual.

## Parámetros

- `x` — Coordenada mundial X. En forma de un argumento, Y se toma del carácter.
- `y` — Coordenada mundial Y. Dos argumentos especifican X/Y; Este comando no tiene parámetros Z ni de mapa.

## Valor devuelto

void: sin valor de retorno. El resultado no se puede asignar como serial, graphic/type, cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

## Comportamiento

- Un comando interactivo sin argumentos abre el alcance de tierra/estático; La selección de elemento o personaje es rechazada. El mosaico seleccionado se muestra en la ventana y en el diario.
- Un script normal sin argumentos lee el X/Y del personaje sin alcance. Las formas de coordenadas buscan específicamente el terreno de la celda especificada: no seleccionan una capa Z estática.
- En el modo comando, el terreno encontrado también se muestra en la ventana. En un script normal, la información se envía al registro. Para leer registros estáticos en una matriz, use GetStaticTileData/GetWorldCell.
- El mapa debe estar cargado. Si no hay terreno, no se devuelve ningún objeto; se muestra un mensaje.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. El suelo bajo el personaje - guión directo

**Parámetros y flujo de ejecución:**

- No hay argumentos; en el procedimiento, X/Y se toma del carácter.
- Esta es una salida de información, no una matriz o número de capa.

```csharp
UO.InfoTile();
```

### 2. Una celda dada es una función de script

**Parámetros y flujo de ejecución:**

- x=1445, y=1690 — celda de la tarjeta actual.
- El comando describe el terreno de esta celda; para un objeto estático necesita una selección interactiva o API leer estático.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.InfoTile(1445, 1690);
    return null;
}
```

### 3. Celda vecina a lo largo de X - clase de escenario

**Parámetros y flujo de ejecución:**

- Sólo se transmite x; Y sigue siendo la coordenada del personaje.
- La altura y el mapa no se especifican como argumentos.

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
        var x = UO.GetX() + 1;
        UO.InfoTile(x);
        return null;
    }
}
```
