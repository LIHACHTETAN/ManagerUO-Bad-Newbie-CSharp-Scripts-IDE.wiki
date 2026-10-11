[Українська](API-UO-GetContent) · [Русский](RU-API-UO-GetContent) · [English](EN-API-UO-GetContent) · [Deutsch](DE-API-UO-GetContent) · [Français](FR-API-UO-GetContent) · [Italiano](IT-API-UO-GetContent) · [Español](ES-API-UO-GetContent) · [繁體中文](ZH-TW-API-UO-GetContent) · [日本語](JA-API-UO-GetContent) · [한국어](KO-API-UO-GetContent)

# UO.GetContent

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetContent(object? arg0);
```

Lee el contenido directo de un contenedor o artículos cargados en el suelo.

## Parámetros

- `ID` — Serie/ID de un objeto específico: int, cadena decimal/hexadecimal o alias de conjunto self, backpack, lasttarget, lastobject o nombre AddObject. Esto no es graphic/type. Las líneas my/backpack seleccionan la mochila. Sólo se seleccionan terrenos explícitos 0, "0" o "ground". Un alias desconocido, una mochila perdida, un ID negativo o un tipo de valor inadecuado dan como resultado una matriz vacía.

## Valor devuelto

Matriz<int> - serial de cada hijo directo. Para ground/0 - artículos fuera de contenedores; Se tienen en cuenta ambas marcas normales del suelo 0 y 0xFFFFFFFF. Sin entradas, se devuelve una matriz vacía. La lista contiene ID, no type y ninguna capa.

## Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Matriz: matriz con índices que comienzan desde 0. Guárdalo en var, marca ArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: marque Exists(serial) antes de actuar.
- No hay recorrido recursivo de bolsas anidadas, clasificación por distancia, filtro Ignore o FindDistance/FindVertical. La instantánea normal de FindType permanece sin cambios.
- Un cofre sin abrir puede parecer vacío: la ausencia de datos recibidos no prueba que el servidor esté vacío. Primero use un recipiente abierto y espere su contenido.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Obtener tamaño de lista - script directo

**Parámetros y flujo de ejecución:**

- ID="backpack" - mochila del personaje actual, solo elementos anidados directos.
- Longitud: número de registros/ID. Esta no es la cantidad de Monto en pilas. La lista vacía da 0.

```csharp
var items = UO.GetContent("backpack");
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Recorrer todo lo encontrado ID - función de script

**Parámetros y flujo de ejecución:**

- ID="backpack" - mochila del personaje actual, solo elementos anidados directos.
- elementos [i] - numérico serial. Hex se utiliza sólo para salida. El bucle no accede al último índice.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetContent("backpack");
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Verifique el primer registro antes de leer: clase de guión

**Parámetros y flujo de ejecución:**

- ID="backpack" - mochila del personaje actual, solo elementos anidados directos.
- Se verifican dos cosas diferentes: el registro en la instantánea y la existencia del objeto ahora. Orden sin clasificación explícita no significa cercanía.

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
        var items = UO.GetContent("backpack");
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Obtenga todos los elementos terrestres descargados: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- ID="ground" selecciona explícitamente el terreno. NPC/jugadores no están incluidos en esta lista.
- El radio de búsqueda aquí no se limita a FindDistance. Para el filtro type y la distancia hay GetWorldItems(type,color,distancia).

```csharp
var groundItems = UO.GetContent("ground");
UO.Print(Convert.ToString(ArrayLength(groundItems)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```
