[Українська](API-UO-Info) · [Русский](RU-API-UO-Info) · [English](EN-API-UO-Info) · [Deutsch](DE-API-UO-Info) · [Français](FR-API-UO-Info) · [Italiano](IT-API-UO-Info) · [Español](ES-API-UO-Info) · [繁體中文](ZH-TW-API-UO-Info) · [日本語](JA-API-UO-Info) · [한국어](KO-API-UO-Info)

# UO.Info

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.Info();
void UO.Info(object? arg0);
```

Muestra información sobre el elemento o carácter cargado: serial, graphic/type, color, coordenadas y propiedades del objeto.

## Parámetros

- `object` — Serie de un elemento/carácter específico: número, cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nombre guardado AddObject. Esto no es type. El objeto debe estar cargado; marque Exists antes de actuar. En forma sin argumentos, el procedimiento normal utiliza lasttarget; El comando interactivo le solicita que seleccione un objeto con el mouse.

## Valor devuelto

void: sin valor de retorno. El resultado no se puede asignar como serial, graphic/type, cantidad o true/false. La información se envía a la interfaz/registro en lugar de devolverse al script.

## Comportamiento

- El tipo de objeto determina campos adicionales: el artículo tiene Contenedor, Capa, Cantidad; el personaje tiene HP/Mana/Stamina, notoriedad y otras condiciones. Un objeto inaccesible da un mensaje, no información sobre otro objeto.
- Info se refiere a objetos; InfoGump/InfoGumps - a Windows del servidor, InfoTile - a tierra/estático.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Información sobre usted del guión - guión directo

**Parámetros y flujo de ejecución:**

- object=self - personaje propio.
- El texto se envía a la revista. Info no tiene una cadena de retorno.

```csharp
UO.Info("self");
```

### 2. Comprobar objeto con nombre: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- el cofre debe especificarse mediante AddObject; Este es serial del cofre.
- Exists evita solicitar información sobre un objeto perdido.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("chest")))
    {
        UO.Info("chest");
    }
    else
    {
        UO.Print("Chest is not loaded");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Último objetivo y lectura separada type - clase de escenario

**Parámetros y flujo de ejecución:**

- Info() en este procedimiento selecciona lasttarget.
- GetGraphic devuelve por separado el número graphic/type. Info en sí no devuelve nada.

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
        if (Truth(UO.Exists("lasttarget")))
        {
            UO.Info();
            var graphic = UO.GetGraphic("lasttarget");
            UO.Print(UO.Int2Hex(graphic));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
