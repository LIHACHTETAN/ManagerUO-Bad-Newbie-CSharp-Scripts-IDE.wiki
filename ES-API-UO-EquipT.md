[Українська](API-UO-EquipT) · [Русский](RU-API-UO-EquipT) · [English](EN-API-UO-EquipT) · [Deutsch](DE-API-UO-EquipT) · [Français](FR-API-UO-EquipT) · [Italiano](IT-API-UO-EquipT) · [Español](ES-API-UO-EquipT) · [繁體中文](ZH-TW-API-UO-EquipT) · [日本語](JA-API-UO-EquipT) · [한국어](KO-API-UO-EquipT)

# UO.EquipT

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.EquipT(object? arg0, object? arg1);
```

## Parámetros

- `layer` — Capa de equipo. La línea "Rhand" es la mano derecha (1), "Lhand" es la mano izquierda (2); un número numérico también es aceptable. Todos los nombres reconocidos se enumeran en la tabla de capas. La cadena "1" no reemplaza el número 1: un nombre de cadena desconocido provoca un error. Seleccione la capa real de la cosa en sí: el comando no cambia su ranura válida.
- `type` - Un elemento graphic, por ejemplo 0x0F51 - una daga. No es serial de una cosa particular ni graphic de un cuerpo mobile. Un número o una cadena hexadecimal numérica. No se especifica el color: se busca cualquier hue; la búsqueda incluye recursivamente los subcontenedores cargados de la mochila. -1/0xFFFF ya que las búsquedas con comodines aquí son prácticamente inútiles para elegir armas: se tomará lo primero que pueda no coincidir con la capa.

## Valor devuelto

void: este formulario C# no devuelve un valor. No asigne su llamada a una variable y no la use en if. Para probar la aceptación de una solicitud con dos argumentos enteros, utilice UO.Equipt. En ambos casos, verifique el equipo real después de que el servidor responda mediante ObjAtLayer y GetType.

## Comportamiento

- Ambos argumentos son necesarios. Primero FindType busca un artículo en la mochila, luego Equip comprueba su idoneidad. La búsqueda actualiza los resultados generales FindItem/FindCount/GetFoundItems. Si hay varias coincidencias, se selecciona el primer elemento adecuado para la búsqueda; No existe una opción separada para la calidad, hue o el nombre.
- El cliente comprueba la bandera portátil, la capa real del artículo (1..29) y la capacidad de levantarlo. El artículo debe estar cargado. El servidor decide además si se permite su uso; una solicitud local aceptada no demuestra el éxito.
- Si falta un elemento, el formulario void muestra el mensaje No se encontró ningún elemento; la forma numérica devuelve 0. Si necesita seleccionar un elemento específico por color/serial, use FindType y Equip por separado. [UO.Equip](ES-API-UO-Equip) toma ID del elemento encontrado.
- Mientras espera una respuesta, no inicie otra transferencia de artículo al mismo tiempo. Verifique los cambios de capa en lugar de repetir la acción sin cesar.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Equipar daga por nombre de capa de cuerda - script directo

**Parámetros y flujo de ejecución:**

- La línea Rhand selecciona la capa de la derecha. La daga debe ser accesible en una mochila cargada. Cualquier color; el número de argumentos es siempre dos.

```csharp
if (Truth(UO.Connected()))
{
    UO.EquipT("Rhand", 0x0F51);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Manejar error en el formulario de número: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 1 - capa, 0x0F51 - type. La cadena C# forma EquipT devuelve void; La aceptación de una solicitud no puede verificarse por su resultado. 300 ms - espera breve, por ejemplo; la ausencia de una cosa después de que no prueba una falla definitiva del servidor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EquipT("Rhand", 0x0F51);
    await Delay(300);
    var worn = UO.ObjAtLayer(1);
    if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
    {
        UO.AddObject("equipped_dagger", worn);
    }

    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Función completa: póngase y espere el type deseado - clase de escenario

**Parámetros y flujo de ejecución:**

- timeoutMs=2000 especifica la espera máxima en milisegundos. Comprobar cada 50 ms no envía reequipamiento. El true de esta función personalizada significa que el cliente ya ve el type deseado en la capa; Este es un control más fuerte que la aceptación de la solicitud Equipt devuelta.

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
        if (Truth(UO.Connected()) && !(Truth(await EnsureDagger(2000))))
        {
            UO.Print("Dagger was not confirmed within the timeout");
        }

        return null;
    }

    async Task<dynamic> EnsureDagger(dynamic timeoutMs)
    {
        var worn = UO.ObjAtLayer(1);
        if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
        {
            return true;
        }

        UO.EquipT("Rhand", 0x0F51);
        var started = Now();
        while (Truth(Now() - started < timeoutMs))
        {
            await Delay(50);
            worn = UO.ObjAtLayer(1);
            if (Truth(worn != 0) && Truth(UO.GetType(worn) == 0x0F51))
            {
                return true;
            }
        }

        return false;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    private int Now() => global::ClassicUO.CSharp.CSharpScriptContext.Current.Now();
}
```
