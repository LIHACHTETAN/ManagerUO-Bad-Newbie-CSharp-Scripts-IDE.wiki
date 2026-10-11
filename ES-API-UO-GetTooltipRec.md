[Українська](API-UO-GetTooltipRec) · [Русский](RU-API-UO-GetTooltipRec) · [English](EN-API-UO-GetTooltipRec) · [Deutsch](DE-API-UO-GetTooltipRec) · [Français](FR-API-UO-GetTooltipRec) · [Italiano](IT-API-UO-GetTooltipRec) · [Español](ES-API-UO-GetTooltipRec) · [繁體中文](ZH-TW-API-UO-GetTooltipRec) · [日本語](JA-API-UO-GetTooltipRec) · [한국어](KO-API-UO-GetTooltipRec)

# UO.GetTooltipRec

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
dynamic UO.GetTooltipRec(object? arg0);
```

Lee propiedades estructuradas: cliloc ID y parámetros de cada entrada OPL.

## Parámetros

- `ObjID`: objeto serial/ID obligatorio, no type ni cliloc. Acepta int, cadena decimal/hexadecimal, self, backpack, lasttarget, buscar elemento o nombre AddObject. 0 significa sin objeto.

## Valor devuelto

Array<Array> es una instantánea única de las filas de propiedades. Cada línea es igual a [clilocID:int, parámetros:Array<string>]. filas[i][0] es el número del mensaje localizado, filas[i][1] es una matriz de parámetros. ArrayLength(filas) — número de propiedades; ArrayLength(parámetros): el número de parámetros para una propiedad. Una matriz vacía si ObjID=0 o no se reciben registros. Esta no es una lista de elementos ID ni un texto terminado.

## Comportamiento

- La entrada de la caché se devuelve inmediatamente. Si falta OPL, las propiedades se consultan con una espera de hasta 120 ms; cancelar el procedimiento interrumpe la espera. El vacío conocido OPL no provoca anticipación.
- Las pestañas de servicio iniciales se omiten como en ClilocLoader. Los parámetros internos vacíos guardan posiciones; #El número se guarda como una cadena para su posterior localización. Los parámetros desconocidos producen una matriz vacía.
- Cambiar la matriz devuelta no cambia la caché del cliente. Para texto utilice GetTooltip/GetCliloc; para traducir una línea - GetClilocByID(clilocID, parámetros).

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Ver todos los números de propiedad - guión directo

**Parámetros y flujo de ejecución:**

- ObjID=lasttarget — objeto. las filas contienen propiedades, i es el índice de 0. la fila [0] es cliloc, no serial.
- El bucle falla en una matriz vacía. Cada registro se procesa una vez.

```csharp
var rows = UO.GetTooltipRec("lasttarget");
var i = 0;
while (Truth(i < ArrayLength(rows)))
{
    var row = rows[i];
    UO.Print("Cliloc: " + Convert.ToString(row[0]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Traducir cada registro con sus parámetros - función script

**Parámetros y flujo de ejecución:**

- GetClilocByID recibe clilocID=fila[0] y matriz de sustitución=fila[1].
- Los parámetros se mantienen en orden. No pase toda la fila en lugar de una serie de parámetros.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetTooltipRec("lasttarget");
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        var text = UO.GetClilocByID(row[0], row[1]);
        UO.Print(text);
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Obtener el parámetro numérico de una propiedad conocida - clase de script

**Parámetros y flujo de ejecución:**

- buscado - ejemplo de propiedad ID; reemplácelo con el clicoc deseado. args[0] es el primer parámetro, inicialmente string.
- Antes de Val, se verifica el número de parámetros y el formato del número. El parámetro puede ser texto o un enlace #cliloc.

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
        var rows = UO.GetTooltipRec("lasttarget");
        var wanted = 1060401;
        var i = 0;
        while (Truth(i < ArrayLength(rows)))
        {
            var row = rows[i];
            var args = row[1];
            if (Truth(row[0] == wanted) && Truth(ArrayLength(args) > 0))
            {
                if (Truth(IsNumeric(args[0])))
                {
                    UO.Print("Value: " + Convert.ToString(Val(args[0])));
                }
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    double Val(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out var number) ? number : 0;
}
```
