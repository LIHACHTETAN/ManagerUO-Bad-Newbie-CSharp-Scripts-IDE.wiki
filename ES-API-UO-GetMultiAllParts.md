[Українська](API-UO-GetMultiAllParts) · [Русский](RU-API-UO-GetMultiAllParts) · [English](EN-API-UO-GetMultiAllParts) · [Deutsch](DE-API-UO-GetMultiAllParts) · [Français](FR-API-UO-GetMultiAllParts) · [Italiano](IT-API-UO-GetMultiAllParts) · [Español](ES-API-UO-GetMultiAllParts) · [繁體中文](ZH-TW-API-UO-GetMultiAllParts) · [日本語](JA-API-UO-GetMultiAllParts) · [한국어](KO-API-UO-GetMultiAllParts)

# UO.GetMultiAllParts

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetMultiAllParts(object? arg0);
```

Lee registros de un componente de una casa.

## Parámetros

- `MultiID` — Serie/ID de un objeto específico: int, cadena decimal/hexadecimal o alias de conjunto self, backpack, lasttarget, lastobject o nombre AddObject. Esto no es graphic/type. Debería haber ID cargado en casa en HouseManager.

## Valor devuelto

Matriz<Matriz<int>>. Cada línea contiene campos 9: [0] graphic/type componentes, [1] hue, [2] mundo X, [3] mundo Y, [4] mundo Z, [5] multiOffsetX - desplazamiento X desde múltiple, [6] multiOffsetY - desplazamiento Y, [7] multiOffsetZ - desplazamiento Z, [8] multiSerial - serial en casa. Sin componentes: matriz vacía. El gráfico no es ID; Los componentes estáticos individuales aquí no tienen su propio serial.

## Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Matriz: matriz con índices que comienzan desde 0. Guárdalo en var, marca ArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: marque Exists(serial) antes de actuar.
- Se devuelven los componentes conocidos no eliminados HouseManager. Los mapas estáticos y terrestres separados no se incluyen en esta lista. Las filas son una instantánea; No se promete orden fijo ni clasificación Z.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Contar componentes - script directo

**Parámetros y flujo de ejecución:**

- Primero, se selecciona una casa cargada.
- La longitud es el número de componentes, no su altura ni el número de casas.

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Leer graphic y posición del primer componente - función de script

**Parámetros y flujo de ejecución:**

- parts[0] es la primera línea de la matriz. Su [0] - type, [2]/[3]/[4] - mundo X/Y/Z.
- Los índices [5]/[6]/[7] contienen compensaciones relativas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var houses = UO.GetMultis();
    if (Truth(ArrayLength(houses) == 0))
    {
        return null;
    }

    var parts = UO.GetMultiAllParts(houses[0]);
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Componentes transversales y propietarios de salida: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- [8] es serial en casa, [7] es el desplazamiento de los componentes Z.
- No pase la parte [0] a un comando que espera serial en casa: eso es graphic de un componente separado.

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
        var houses = UO.GetMultis();
        if (Truth(ArrayLength(houses) == 0))
        {
            return null;
        }

        var parts = UO.GetMultiAllParts(houses[0]);
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
