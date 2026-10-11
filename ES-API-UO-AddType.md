[Українська](API-UO-AddType) · [Русский](RU-API-UO-AddType) · [English](EN-API-UO-AddType) · [Deutsch](DE-API-UO-AddType) · [Français](FR-API-UO-AddType) · [Italiano](IT-API-UO-AddType) · [Español](ES-API-UO-AddType) · [繁體中文](ZH-TW-API-UO-AddType) · [日本語](JA-API-UO-AddType) · [한국어](KO-API-UO-AddType)

# UO.AddType

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.AddType(object? arg0);
void UO.AddType(object? arg0, object? arg1);
```

Almacena un nombre descriptivo para el elemento o tipo de gráfico del cuerpo mobile. Por ejemplo, después de UO.AddType("bandage", 0x0E21) puedes buscar o usar vendajes mediante el nombre "vendaje" sin repetir el número type en cada línea. Se trata de configurar un nombre → Mapeo gráfico, no crear un elemento ni recordar un ID específico.

## Parámetros

- `name`: cadena requerida entre comillas: el nombre de su tipo. Se eliminan los espacios de los bordes, las mayúsculas y minúsculas no importan: "vendaje" y "vendaje" son una entrada. Cadena vacía, nombre numérico, palabra cualquiera, carácter | y los personajes de control están prohibidos. Este es el valor del parámetro, no una nueva variable o comando UO: las llamadas posteriores también requieren comillas.
- `type` - Opcional int 0..65535: Gráfico/type, como 0x0E21 o 3617. Se acepta una cadena con un número decimal/hexadecimal o el nombre de un tipo ya guardado; este último copia su número actual, no crea una conexión entre nombres. No se aceptan ID de la forma 0x40001001, número negativo, fracción y nombre desconocido. Si no hay ningún argumento, aparece un cursor de selección: haga clic en el elemento cargado, incluso dentro del contenedor, o mobile. Se guarda el Gráfico del objeto seleccionado; La superficie del suelo y las baldosas estáticas no son adecuadas.

## Valor devuelto

void: sin valor de retorno. Escribir en línea aparte, sin var resultado = y sin comparación con true/1. El comando no devuelve el type, serial o el indicador de éxito seleccionado. Al cancelar con el ratón se conserva la entrada anterior; si no había ningún nombre antes, permanece indefinido. La siguiente línea del script se ejecuta después de una cancelación normal, por lo que no active automáticamente la acción asumiendo que el usuario definitivamente ha seleccionado un nuevo elemento.

## Comportamiento

- El formulario AddType(nombre, type) almacena el número inmediatamente, sin cursor y sin acción de red. Una repetición con el mismo nombre reemplaza su tipo. Un valor erróneo no destruye la entrada anterior. El formulario AddType(nombre) está esperando ser seleccionado; Esc, reemplazar el cursor con otra acción o un objetivo inapropiado deja la entrada sin cambios. Detener por la fuerza el script interrumpe la espera y libera solo el cursor que le pertenece.
- Los nombres de los tipos se mantienen separados de AddObject: la misma palabra podría representar type en FindType y serial en UseObject. AddType("suministro", 0x0E21) por sí solo no hace que UseObject("suministro") sea válido. Para un elemento específico, utilice AddObject/GetSerial; para una familia de elementos: AddType y parámetro type.
- Los nombres se resuelven en los parámetros type FindType (todos los formularios), FindTypeEx, FindTypesArrayEx, FindList, FindNotoriety, GetWorldItems, UseType, UseFromGround, Count, CountGround, CountEx, EquipT, WaitTargetType, WaitTargetGround y WaitTargetObjectType. En máscaras de tipos GetMobiles/FindAnyType/WaitTarget puedes combinar nombres vía | o matriz; las reglas de notoriedad permanecen separadas. Las palabras humano/cerca y otros filtros FindMobile no se anulan.
- Solo se guarda el gráfico, sin color, cantidad, contenedor, nombre del elemento, capa o propiedades. Dos artículos del mismo tipo de colores diferentes requieren un color distinto en la búsqueda. La entrada no confirma que el elemento exista actualmente, esté disponible o que el servidor permitirá la acción.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Levanta una pila de oro encontrada - guión directo

**Parámetros y flujo de ejecución:**

- pila_oro - nombre; 0x0EED – Oro gráfico. FindType: -1 - cualquier color, ground - tierra, 2 - radio de búsqueda. Se devuelve la cadena serial o una cadena vacía.
- MoveItem recibe el serial, 0 encontrado para toda la pila y backpack como destino. Esta es una pila, no todas las pilas del radio. La disponibilidad de la transferencia y el resultado real dependen del servidor; la definición de tipo en sí no contiene nada.

```csharp
UO.AddType("gold_stack", 0x0EED);
var item = UO.FindType("gold_stack", -1, "ground", 2);
if (Truth(item == ""))
{
    UO.Print("No loaded gold stack within 2 tiles");
    return null;
}
var moved = UO.MoveItem(item, 0, "backpack");
if (Truth(moved == 0))
{
    UO.Print("Move request failed");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Utilice el vendaje sólo cuando tenga poca salud: función de script

**Parámetros y flujo de ejecución:**

- El número de cadena 0x0E21 se almacena como int Gráfico. Life/MaxHP compara el carácter HP. FindType busca recursivamente cualquier color en la mochila; -1 en la distancia utiliza un comportamiento de búsqueda estándar.
- self es el propósito de la aplicación, el vendaje después de FindType es una variable con serial. La cola del objetivo se prepara antes de usar el artículo. El script envía el uso y no afirma que el tratamiento ya se haya completado; Las reglas del temporizador/tratamiento dependen del servidor.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddType("bandage", "0x0E21");
    if (Truth(UO.Life() >= UO.MaxHP()))
    {
        return null;
    }

    var bandage = UO.FindType("bandage", -1, "backpack", -1, true);
    if (Truth(bandage == ""))
    {
        UO.Print("No loaded bandages in backpack");
        return null;
    }

    UO.WaitTargetObject("self");
    UO.UseObject(bandage);
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Asigne su herramienta al mouse, aplíquela como un procedimiento separado: clase de script

**Parámetros y flujo de ejecución:**

- Main contiene solo el nombre, por lo que se abre el cursor. Se guarda el tipo de herramienta, no su ID ni su color. UseSavedTool es un procedimiento independiente normal C#, no un comando integrado.
- UseType busca una instancia de un tipo guardado de cualquier color en la mochila y la usa; devuelve int serial o 0 si falta. Si el nombre nunca se definió, es un error de argumento, no el resultado de 0. Después de la desasignación, Main no llama a UseSavedTool.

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
        UO.AddType("my_tool");
        return null;
    }

    void UseSavedTool()
    {
        var used = UO.UseType("my_tool", -1, "backpack");
        if (Truth(used == 0))
        {
            UO.Print("No matching loaded tool in backpack");
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
