[Українська](API-UO-UseFromGround) · [Русский](RU-API-UO-UseFromGround) · [English](EN-API-UO-UseFromGround) · [Deutsch](DE-API-UO-UseFromGround) · [Français](FR-API-UO-UseFromGround) · [Italiano](IT-API-UO-UseFromGround) · [Español](ES-API-UO-UseFromGround) · [繁體中文](ZH-TW-API-UO-UseFromGround) · [日本語](JA-API-UO-UseFromGround) · [한국어](KO-API-UO-UseFromGround)

# UO.UseFromGround

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.UseFromGround(object? arg0);
int UO.UseFromGround(object? arg0, object? arg1);
```

Busca un objeto del graphic dado en el suelo/en el mundo e inmediatamente llama a su aplicación. Normalmente se utiliza para objetos cercanos, como abrir una mochila. Una característica importante de este tiempo de ejecución: la búsqueda se basa en FindType y también puede encontrar mobile con el mismo body; Esta no es estrictamente una selección de solo artículos. Para elementos con un radio explícito y una selección más cercana, use UseType(..., ground, ...).

## Parámetros

- `type` - Obligatorio graphic. Por ejemplo, 0x0E75 es una mochila. Número o cadena hexadecimal numérica; número negativo/0xFFFF - cualquier graphic. Los valores corporales como 0x0190 (masculino) y 0x0191 (hembra) pueden seleccionar mobile; no los sustituya por el elemento type. Por este formulario no se transmiten dos tipos al mismo tiempo.
- `color` - Opcional hue, predeterminado - 1 (cualquiera). Número negativo/0xFFFF - cualquiera, 0 - solo hue 0. No hay otros parámetros: contenedor, distancia, más cercano y maxZ no se agregan a este comando.

## Valor devuelto

int - serial del primer objeto encontrado, pasado a UseObject o 0. Este no es el número de objetos, ni graphic ni true/false. Es posible que se encuentre el objeto, pero es posible que el servidor no permita su uso. Verifique id != 0 y el efecto esperado del juego por separado.

## Comportamiento

- Utiliza los FindDistance y FindVertical actuales, tiene en cuenta Ignore. El contenedor de búsqueda está fijo como ground, el contenido anidado no se recorre. Los móviles excluyen self; no hay ninguna restricción separada sobre la vida/visibilidad/notoriedad.
- Actualiza FindItem/FindCount/GetFoundItems con todas las coincidencias de búsqueda, pero solo aplica el primer resultado. El más cercano no está garantizado; Los objetos del mundo se verifican antes que los móviles.
- No recoge ningún objeto de la mochila, no mueve al personaje, no espera una respuesta del servidor o el final del objetivo. Si no hay coincidencia, imprime un mensaje. Para buscar sin una acción, use [UO.FindType](ES-API-UO-FindType).

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Abrir una mochila tipo estándar - guión directo

**Parámetros y flujo de ejecución:**

- type únicamente; cualquier hue. Se utilizan los FindDistance/FindVertical actuales. bolsa - ID del primer resultado, no necesariamente el más cercano. El contenido sólo se abrirá si el servidor lo permite.

```csharp
var bag = UO.UseFromGround(0x0E75);
if (Truth(bag != 0))
{
    UO.AddObject("ground_bag", bag);
}
else
{
    UO.Print("No loaded ground backpack matches the search settings");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Coloque una mochila del color deseado cerca a la misma altura - función de script

**Parámetros y flujo de ejecución:**

- La búsqueda se limita a dos celdas y la misma Z. El color 0x0044 se da como ejemplo: reemplácelo con hue de su artículo. La configuración se restaura incluso si hay un error.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var oldDistance = UO.FindDistance();
    var oldZ = UO.FindVertical();
    try
    {
        UO.FindDistance(2);
        UO.FindVertical(0);
        var bag = UO.UseFromGround(0x0E75, 0x0044);
        if (Truth(bag != 0))
        {
            UO.AddObject("colored_ground_bag", bag);
        }
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldZ);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función completa con radio de búsqueda explícito: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El radio especifica FindDistance en lugar del tercer argumento UseFromGround. 3000 ms — tiempo para ver el ejemplo, no confirmación de apertura; tipo de ventana 3 - contenedor. Los resultados de esta búsqueda permanecen en Buscar*.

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
        var selected = OpenGroundBagWithin(2);
        if (Truth(selected != 0))
        {
            await Delay(3000);
            UO.CloseClientUIWindow(3, selected);
        }

        return null;
    }

    dynamic OpenGroundBagWithin(dynamic radius)
    {
        var previous = UO.FindDistance();
        try
        {
            UO.FindDistance(radius);
            return UO.UseFromGround(0x0E75, -1);
        }
        finally
        {
            UO.FindDistance(previous);
        }
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
