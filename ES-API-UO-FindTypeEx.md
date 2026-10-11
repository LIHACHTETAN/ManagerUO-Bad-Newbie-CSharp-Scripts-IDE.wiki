[Українська](API-UO-FindTypeEx) · [Русский](RU-API-UO-FindTypeEx) · [English](EN-API-UO-FindTypeEx) · [Deutsch](DE-API-UO-FindTypeEx) · [Français](FR-API-UO-FindTypeEx) · [Italiano](IT-API-UO-FindTypeEx) · [Español](ES-API-UO-FindTypeEx) · [繁體中文](ZH-TW-API-UO-FindTypeEx) · [日本語](JA-API-UO-FindTypeEx) · [한국어](KO-API-UO-FindTypeEx)

# UO.FindTypeEx

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.FindTypeEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

Busca un gráfico y color en un contenedor o en el suelo y devuelve uno encontrado ID.

## Parámetros

- `ObjType` - Gráfico/body, no elemento serial. 0..65534 - gráficos específicos; -1 o 0xFFFF - cualquiera. Otros negativos int en este cliente también eliminan el filtro.
- `Color` — Tono, no la cantidad de elementos. 0 - objeto sin pintar; -1 o 0xFFFF - cualquier hue. Otros negativos int también eliminan el filtro de color.
- `Container` - Tierra: UO.Ground(), 0, -1, 0xFFFFFFFF o cadena ground. Mochila: cuerda backpack o su serial. Se aceptan decimales/hexadecimales serial y nombre AddObject. my selecciona todo el inventario de su personaje, incluido el equipo y las bolsas adjuntas. Un nombre desconocido provoca un error de secuencia de comandos. Verifique el serial resultante: el 0 explícito selecciona el terreno. Los nombres ground/backpack son más claros que las designaciones numéricas, que difieren entre familias de comandos.
- `InSub` - Obligatorio true/false (1/0). false - contenido directo de un contenedor específico; true – también bolsas anidadas cargadas. Para la Tierra, la recursividad no cambia nada. my ya selecciona todo el equipamiento del personaje.

## Valor devuelto

int: serial primera coincidencia en orden transversal local; 0 si no hay coincidencias. No graphic, recuento, matriz o bool. ¡Compruebe el resultado! = 0, no el resultado == true o el resultado == 1. Una pila se considera un objeto; Móvil: un objeto y una unidad. El orden no implica cercanía y no está garantizado entre búsquedas.

## Comportamiento

- Se necesitan los cuatro argumentos posicionales. No hay argumentos opcionales.
- Earth usa FindDistance y FindVertical de este script, excluye self e incluye el artículo y el móvil apropiados. La búsqueda dentro de un contenedor específico no aplica estos límites de distancia/altura. En ambos casos se excluyen Ignore y los objetos destruidos.
- Antes de anular, se borran FindItem, FindCount, FindFullQuantity y GetFoundItems. Luego se relacionan con esta búsqueda; La búsqueda vacía deja ceros y una matriz vacía. FindFullQuantity resume el máximo (1, Cantidad) de artículos y por 1 para Móvil. FindQuantity lee la cantidad actual FindItem. Guarde GetFoundItems si, después de otra búsqueda, aún necesita la lista anterior.
- El puente atraviesa los elementos cargados una vez y luego el móvil si se selecciona tierra. El tipo, el color y al menos un recipiente deben coincidir. Un objeto se cuenta una vez, incluso si cumple varias condiciones. No hay un recorrido completo repetido del mundo para cada combinación.
- Sólo se leen los datos recibidos por el cliente. Los contenedores no se abren, las celdas del mapa no se cargan, no hay transferencia. Un resultado vacío no prueba que el cofre del servidor esté vacío. Si se necesita un enlace activo, marque Connected: la búsqueda en sí lee el estado local.
- El primer partido local se almacena aquí; un nombre desconocido no cambia la búsqueda a la mochila. Ground también acepta 0; su FindDistance predeterminado 18, máximo 255. Estas son las características de este cliente.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Contenido directo de la mochila - guión directo

**Parámetros y flujo de ejecución:**

- 0x0EED - oro, -1 - cualquier hue; backpack/false excluye bolsas anidadas. Las tres líneas generan el primer ID en hexadecimal sin 0x, el número de objetos y la suma de unos. Dos pilas de 20 y 50: objetos 2, unidades 70.

```csharp
var item = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print(Hex(item));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Función de búsqueda terrestre a tiempo completo: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- radio=5 y altura=10 operan dentro de FindGoldNearSelf. Finalmente restaura ambos límites incluso en caso de devolución o error. La función devuelve serial oro o 0; Comprobaciones principales! = 0 antes de enviar.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = FindGoldNearSelf(5, 10);
    if (Truth(item != 0))
    {
        UO.Print(Hex(item));
    }
    else
    {
        UO.Print("Empty");
    }

    return null;
}

dynamic FindGoldNearSelf(dynamic radius, dynamic height)
{
    var oldDistance = UO.FindDistance();
    var oldVertical = UO.FindVertical();
    try
    {
        UO.FindDistance(radius);
        UO.FindVertical(height);
        return UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldVertical);
    }
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Nombre del contenedor y bolsas anidadas: clase de script

**Parámetros y flujo de ejecución:**

- GetSerial permite backpack; La comprobación del cero evita la selección aleatoria del terreno. AddObject guarda ID como search_bag. true incluye bolsas anidadas. GetFoundItems almacena una matriz separada; IsObjectExists vuelve a comprobar cada ID.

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
        var bag = UO.GetSerial("backpack");
        if (Truth(bag != "0x00000000"))
        {
            UO.AddObject("search_bag", bag);
            UO.FindTypeEx(0x0EED, -1, "search_bag", true);
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                if (Truth(UO.IsObjectExists(item)))
                {
                    UO.Print(Hex(item));
                }
            }
        }

        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
