[Українська](API-UO-FindAtCoord) · [Русский](RU-API-UO-FindAtCoord) · [English](EN-API-UO-FindAtCoord) · [Deutsch](DE-API-UO-FindAtCoord) · [Français](FR-API-UO-FindAtCoord) · [Italiano](IT-API-UO-FindAtCoord) · [Español](ES-API-UO-FindAtCoord) · [繁體中文](ZH-TW-API-UO-FindAtCoord) · [日本語](JA-API-UO-FindAtCoord) · [한국어](KO-API-UO-FindAtCoord)

# UO.FindAtCoord

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.FindAtCoord(object? arg0, object? arg1);
```

Busca objetos del mundo cargados en un mosaico X/Y exacto del mapa actual.

## Parámetros

- `X` — coordenada mundial horizontal, int 0...65535. Obligatorio; Estos no son píxeles de ventana contenedora.
- `Y` es la coordenada mundial vertical, int 0...65535. Requerido. No hay opciones adicionales para Z, mapa, type o radio.

## Valor devuelto

int - serial el primer elemento coincidente en la lista de resultados de ese cliente. 0: no hay coincidencias, carácter faltante/eliminado o coordenadas fuera de 0...65535. Este es el ID del objeto, no el type, cantidad o bool. Se guardan todos los bits 32; marque != 0, no == true y no > 0. El mismo ID se escribe en FindItem().

## Comportamiento

- Comprueba los elementos no eliminados en el terreno y en el móvil, incluido el propio personaje en esta celda. Se excluyen los contenidos de contenedores y artículos desgastados: sus X/Y no pueden considerarse coordenadas mundiales. Las series están excluidas de la lista Ignore.
- Todas las alturas Z en X/Y dado son adecuadas. FindDistance y FindVertical no limitan esta búsqueda a la celda exacta. Sólo son visibles los objetos cargados del mundo actual; Los mapas horizontales, estáticos y otros no se cargan. Los paquetes no se envían, el destino no se abre, los elementos no se mueven.
- Cada llamada borra primero la búsqueda anterior. FindCount() cuenta objetos, FindFullQuantity() suma unidades en pilas (Mobile agrega uno), GetFoundItems() devuelve las encontradas serial. Primero se busca el artículo y luego el móvil; dentro de las colecciones, se aplica el orden de enumeración actual. Guarde la lista para la próxima búsqueda que reemplace los resultados.
- El orden de selección y los filtros anteriores describen la implementación de este cliente.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Consigue uno ID - guión directo

**Parámetros y flujo de ejecución:**

- 1445 y 1690 son ejemplos de X/Y del mundo: reemplázalos con tu celular. id guarda uno serial; HEX lo genera en hexadecimal. != 0 comprueba la presencia del resultado, no la cantidad.

```csharp
var id = UO.FindAtCoord(1445, 1690);
if (Truth(id != 0))
{
    UO.Print(Hex(id));
}
else
{
    UO.Print("No loaded object");
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Ver todos los objetos en un cuadrado de carácter - función de script

**Parámetros y flujo de ejecución:**

- x/y se leen del carácter; ids guarda la lista de búsquedas actuales. Cada identificación representa un objeto, incluida la pila completa. GetType(id) lee graphic/body. Los artículos no se seleccionan ni se utilizan.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX("self");
    var y = UO.GetY("self");
    UO.FindAtCoord(x, y);
    var ids = UO.GetFoundItems();
    foreach (var id in ids)
    {
        UO.Print(Hex(id) + " type=" + Hex(UO.GetType(id)));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. Función completa CountGraphicAt - clase de script

**Parámetros y flujo de ejecución:**

- CountGraphicAt(x, y, graphic) busca una celda una vez, recorre en iteración el ID guardado y cuenta los objetos con los gráficos deseados. graphic=0x0EED – oro. Se devuelve el número de objetos/pilas, no la suma de unos ni true/false; una pila hace una. La función está completamente definida después de Main.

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
        var count = CountGraphicAt(1445, 1690, 0x0EED);
        UO.Print("Objects/stacks: " + Convert.ToString(count));
        return null;
    }

    dynamic CountGraphicAt(dynamic x, dynamic y, dynamic graphic)
    {
        UO.FindAtCoord(x, y);
        var ids = UO.GetFoundItems();
        var count = 0;
        foreach (var id in ids)
        {
            if (Truth(UO.GetType(id) == graphic))
            {
                count += 1;
            }
        }

        return count;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
