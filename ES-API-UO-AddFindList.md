[Українська](API-UO-AddFindList) · [Русский](RU-API-UO-AddFindList) · [English](EN-API-UO-AddFindList) · [Deutsch](DE-API-UO-AddFindList) · [Français](FR-API-UO-AddFindList) · [Italiano](IT-API-UO-AddFindList) · [Español](ES-API-UO-AddFindList) · [繁體中文](ZH-TW-API-UO-AddFindList) · [日本語](JA-API-UO-AddFindList) · [한국어](KO-API-UO-AddFindList)

# UO.AddFindList

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.AddFindList(object? arg0, object? arg1);
void UO.AddFindList(object? arg0, object? arg1, object? arg2);
```

Agrega la regla type/hue al conjunto nombrado para UO.FindList. El conjunto le permite buscar repetidamente varios tipos de objetos o móviles y establecer la prioridad de los tipos según el orden de adición.

## Parámetros

- `list`: el nombre del conjunto de reglas, por ejemplo, "botín". Pase la cadena sin |: este carácter se utiliza como separador dentro del registro. El nombre no distingue entre mayúsculas y minúsculas. Este no es un contenedor serial ni una serie de elementos encontrados.
- `type` - Gráfico/type de un elemento o body mobile, no su serial. Normalmente int 0...65535, incluido 0x0EED; -1 o 0xFFFF significa cualquier type al buscar. Proporcione un valor por entrada. Se agregan varios tipos mediante llamadas separadas.
- `color` — Tono de un objeto/cuerpo, no RGB. int 0..65535; 0 - regular hue 0, -1 o 0xFFFF - cualquiera. En AddFindList, omitir color significa cualquier hue al realizar la búsqueda.

## Valor devuelto

void: Sin valor de retorno. No asigne la llamada a una variable y no la pruebe en true/1. Se puede inferir el estado de las definiciones UO.InfoFindList(); la búsqueda en sí se inicia por separado a través de UO.FindList().

## Comportamiento

- Las definiciones están en el estado del tiempo de ejecución del script dado. Un otro tiempo de ejecución independiente tiene su propio conjunto; cerrar la ventana IDE no borra estas reglas. Este no es un archivo de configuración ni una lista de objetos globales del juego.
- AddFindList agrega la entrada al final; las repeticiones no se eliminan. Para reaprovisionar su kit, primero llame a ClearFindList("nombre"). Cambiar las definiciones no borra FindItem/FindCount/GetFoundItems que ya se han recibido.
- El registro almacena campos de texto. El literal numérico 0x0EED se almacena como "3821", la cadena "0x0EED" se almacena como "0x0EED". La búsqueda convierte ambas opciones en un número y DeleteFindList compara el texto almacenado. Utilice el mismo formulario al agregar y eliminar.
- El nombre desconocido en FindList no es un conjunto registrado vacío: el motor intenta analizarlo como una lista de tipos numéricos. Un nombre no numérico provoca un error de conversión. Después de eliminar la última entrada, cree un nuevo conjunto antes de buscar ese nombre.
- Los argumentos se almacenan inmediatamente; la verificación numérica type/hue se realiza en FindList. AddFindList no busca, transporta artículos ni agrega serial a Ignore.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Prepare su propio conjunto de botín y obtenga resultados: guión directo

**Parámetros y flujo de ejecución:**

- 0x0EED es oro, 0x0F7A es el segundo graphic del conjunto. Para otros datos del servidor, reemplace los gráficos. El procedimiento BuildLoot completo se proporciona arriba.
- FindCount(elemento) lee el número de unidades de una pila en particular; GetFoundItems contiene serial distinto. Este ejemplo no realiza ninguna transferencia.

```csharp
BuildLoot();
var first = UO.FindList("loot", "ground", 2, -1, false, 5, false);
if (Truth(first == ""))
{
    UO.Print("No matching loot nearby");
    return null;
}
var items = UO.GetFoundItems();
foreach (var item in items)
{
    UO.Print(UO.GetName(item) + " | stack: " + Convert.ToString(UO.FindCount(item)));
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Busque solo un artículo del color deseado en la mochila - función de script

**Parámetros y flujo de ejecución:**

- 0x0044 filtra hue; esto no es serial. backpack busca el contenido directo de la mochila. AddObject guarda el objeto seleccionado con un nombre en este tiempo de ejecución.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colored");
    UO.AddFindList("colored", 0x0EED, 0x0044);
    var first = UO.FindList("colored", "backpack");
    if (Truth(first != ""))
    {
        UO.AddObject("colored_item", first);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Tipos de cuerpo y múltiples valores de notoriedad: clase de script

**Parámetros y flujo de ejecución:**

- En cada entrada, el color que falta significa cualquier hue. La línea "5|6" permite dos códigos de notoriedad; este filtro excluye artículos regulares. La búsqueda no ataca ni inicia Follow.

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
        UO.ClearFindList("watch");
        UO.AddFindList("watch", 0x0190);
        UO.AddFindList("watch", 0x0191);
        var nearby = UO.FindList("watch", "ground", 12, "5|6", true, 10);
        if (Truth(nearby != ""))
        {
            UO.AddObject("watched_mobile", nearby);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
