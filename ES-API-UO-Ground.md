[Українська](API-UO-Ground) · [Русский](RU-API-UO-Ground) · [English](EN-API-UO-Ground) · [Deutsch](DE-API-UO-Ground) · [Français](FR-API-UO-Ground) · [Italiano](IT-API-UO-Ground) · [Español](ES-API-UO-Ground) · [繁體中文](ZH-TW-API-UO-Ground) · [日本語](JA-API-UO-Ground) · [한국어](KO-API-UO-Ground)

# UO.Ground

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.Ground();
```

Devuelve un designador de terreno especial para el parámetro de búsqueda del contenedor o el destino de transferencia.

## Parámetros

No hay parámetros.

## Valor devuelto

int, siempre 0. Este cero es un designador de terreno válido, no false, ni un error de búsqueda, ni un elemento ID, graphic, un número de mapa o una coordenada. No marque Ground() como señal de éxito; verifique el resultado de búsqueda o transferencia al que se le pasó este valor.

## Comportamiento

- No hay parámetros. La llamada Ground() en sí no busca nada, no mueve nada, no abre el objetivo, no envía paquetes y no cambia los resultados de la búsqueda anterior. Antes de entrar al juego, también devuelve 0.
- Envíe los comandos FindType, FindList, Count, FindTypeEx, FindTypesArrayEx, CountEx o MoveItem a la posición del contenedor/destino. La búsqueda ve objetos del mundo cargados, pero no carga celdas distantes. Para la transferencia al suelo, X/Y/Z son las coordenadas mundiales, no los píxeles de la ventana del contenedor.
- FindType(type, color) todavía aparece en el inventario: el segundo parámetro es el color. Para tierra, escriba FindType(type, color, UO.Ground()). En el antiguo compacto FindType/MoveItem el número -1 indica inventario; en compatible FindTypeEx/FindTypesArrayEx/CountEx - 1 también se permite como tierra. Utilice UO.Ground() o el nombre explícito ground, no transfiera designaciones numéricas entre diferentes comandos sin verificar.
- Las diferencias de notación entre los comandos y los ejemplos anteriores describen este cliente.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Leer símbolo de tierra - guión directo

**Parámetros y flujo de ejecución:**

- el destino recibe int 0, Print genera este número. La llamada en sí no descarta nada.

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

### 2. Encuentra una pila de oro en el suelo - función de script

**Parámetros y flujo de ejecución:**

- 0x0EED - gráficos dorados; el segundo -1 significa cualquier hue. Ground() establece una búsqueda en el mundo, false desactiva la recursividad del contenedor. FindTypeEx devuelve uno serial o 0 si no hay resultado. != 0 comprueba esto serial. Se utilizan el FindDistance/FindVertical actual y la lista Ignore.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    if (Truth(id != 0))
    {
        UO.Print(Hex(id));
    }
    else
    {
        UO.Print("0");
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función completa para encontrar dos gráficos en la Tierra - clase de script

**Parámetros y flujo de ejecución:**

- FindGroundTypes(firstType, secondType, radio, altura) busca oro 0x0EED y perla negra 0x0F7A con radio=5 y altura=10. declarar los tipos de variables [1] crea dos celdas; colores[0] y contenedores[0] - uno cada uno. Toda la pila cuenta como un resultado; los tipos/colores son alternativos, los contenedores que se cruzan no se duplican ID. La función devuelve la matriz guardada serial; Finalmente restablece ambos límites. Salidas principales cada ID. El código de función se proporciona completo.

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
        var ids = FindGroundTypes(0x0EED, 0x0F7A, 5, 10);
        foreach (var id in ids)
        {
            UO.Print(Hex(id));
        }

        return null;
    }

    dynamic FindGroundTypes(dynamic firstType, dynamic secondType, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = UO.Ground();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypesArrayEx(types, colors, containers, false);
            return UO.GetFoundItems();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

### 4. Mover un elemento conocido a la celda de un personaje: guión directo

**Parámetros y flujo de ejecución:**

- Reemplace 0x40001001 con serial de un artículo disponible. IsObjectExists primero verifica el objeto cargado. MoveItem(artículo, cantidad, destino, X, Y, Z): cantidad=0 - toda la pila, Ground() - tierra, GetX/GetY/GetZ - la celda mundial del personaje. El resultado es 1 si el cliente aceptó la solicitud de transferencia, en caso contrario 0. Este es el resultado de MoveItem, no de Ground(), y no de una confirmación de entrega del servidor.

```csharp
var item = 0x40001001;
if (Truth(UO.IsObjectExists(item)))
{
    var result = UO.MoveItem(item, 0, UO.Ground(), UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
