[Українська](API-UO-Drag) · [Русский](RU-API-UO-Drag) · [English](EN-API-UO-Drag) · [Deutsch](DE-API-UO-Drag) · [Français](FR-API-UO-Drag) · [Italiano](IT-API-UO-Drag) · [Español](ES-API-UO-Drag) · [繁體中文](ZH-TW-API-UO-Drag) · [日本語](JA-API-UO-Drag) · [한국어](KO-API-UO-Drag)

# UO.Drag

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.Drag(object? arg0);
int UO.Drag(object? arg0, object? arg1);
int UO.Drag(object? arg0, object? arg1, object? arg2);
void UO.Drag(object? arg0, object? arg1, object? arg2, object? arg3);
```

Levanta un elemento específico al cursor; un formulario separado de cuatro argumentos arrastra el mouse en una ventana de Windows.

## Parámetros

- `id` — Serie de un elemento/carácter específico: número, cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nombre guardado AddObject. Esto no es type. El objeto debe estar cargado; marque Exists antes de actuar.
- `amount`: número de unidades dentro de una pila. 0 o un valor negativo significa toda la pila; lo positivo está limitado por la cantidad disponible. NO es la cantidad de pilas lo que limita MassMove. Si está ausente, equivale a 0.
- `timeout` - Tercer argumento opcional: espere el Picking observado hasta el número especificado de milisegundos; el valor predeterminado es 0. Un valor negativo equivale a 0.
- `fromX`: solo formato de cuatro int: la X inicial del mouse en los píxeles de la ventana del cliente.
- `fromY`: Y inicial del mouse en los píxeles de la ventana del cliente.
- `toX` — La X final del mouse en píxeles.
- `toY` — La Y final del mouse en píxeles.

## Valor devuelto

Con 1..3 argumentos int: 1 — la solicitud de elevación fue aceptada por el cliente (con tiempo de espera>0 también se observó un cursor ocupado); 0: elevación rechazada o tiempo de espera expiró. Con cuatro argumentos null: sin valor de retorno. Este no es un elemento ID.

## Comportamiento

- Para la transferencia de juegos, la forma preferida es id[,cantidad[,tiempo de espera]] seguido de DropItem o un solo MoveItem.
- El formulario fromX/fromY/toX/toY utiliza eventos del mouse de Windows: mover, presionar, mover, soltar. No tiene confirmación del servidor y depende del contenido/enfoque real de la ventana.
- Un cursor ocupado no equivale a una transferencia exitosa al destino. La captura y la liberación son acciones separadas.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Recoge toda la pila y ponla en tu mochila - guión directo

**Parámetros y flujo de ejecución:**

- botín - serial hasta AddObject. cantidad=0 significa toda la pila; -1/-1 establece el lugar automático en el gump.
- DropItem termina de capturar el mismo tiempo de ejecución. Uno significa que se envió la solicitud, no la confirmación del servidor.

```csharp
if (Truth(UO.Drag("loot", 0)))
{
    var dropped = UO.DropItem("backpack", -1, -1, 0);
    UO.Print("Drop request: " + Convert.ToString(dropped));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Participe en la pila con espera limitada: función de script

**Parámetros y flujo de ejecución:**

- cantidad=10 — hasta diez unidades de una pila; tiempo de espera=500 ms.
- 44/55: coordenadas dentro de la mochila, no en el mapa. Si no se puede tomar el artículo, no se llama a DropItem.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Drag("loot", 10, 500)))
    {
        var dropped = UO.DropItem("backpack", 44, 55, 0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Verifique las manos ocupadas antes del agarre - clase de guión

**Parámetros y flujo de ejecución:**

- Un argumento Drag significa toda la pila y el tiempo de espera =0.
- Picking comprueba el cursor compartido del cliente. No ejecute dos migraciones independientes al mismo tiempo.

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
        if (Truth(UO.Picking() == 0))
        {
            if (Truth(UO.Drag("loot")))
            {
                var dropped = UO.DropItem("backpack", -1, -1, 0);
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Cuatro coordenadas del mouse: guión directo

**Parámetros y flujo de ejecución:**

- Estos son los píxeles de la ventana: inicio (100,120), final (260,180). No hay serial, cantidad ni tiempo de espera.
- Úselo sólo cuando los elementos requeridos se encuentren en estos lugares; Para objetos, direccionarlo mediante serial es más confiable.

```csharp
UO.Drag(100, 120, 260, 180);
```
