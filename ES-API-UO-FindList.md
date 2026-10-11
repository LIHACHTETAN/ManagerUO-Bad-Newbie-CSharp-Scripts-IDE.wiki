[Українська](API-UO-FindList) · [Русский](RU-API-UO-FindList) · [English](EN-API-UO-FindList) · [Deutsch](DE-API-UO-FindList) · [Français](FR-API-UO-FindList) · [Italiano](IT-API-UO-FindList) · [Español](ES-API-UO-FindList) · [繁體中文](ZH-TW-API-UO-FindList) · [日本語](JA-API-UO-FindList) · [한국어](KO-API-UO-FindList)

# UO.FindList

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
string UO.FindList(object? arg0);
string UO.FindList(object? arg0, object? arg1);
string UO.FindList(object? arg0, object? arg1, object? arg2);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindList(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Busca elementos descargados o móviles en múltiples type/hue. Devuelve el primer serial como una cadena y almacena el resultado ordenado completo para FindItem, FindCount y GetFoundItems.

## Parámetros

- `list` — Nombre del conjunto no vacío AddFindList; o una matriz plana de números type; o una cadena de tipos delimitados por |, coma, punto y coma o espacio, como "0x0EED|0x0F7A". Los tipos de matriz/cadena utilizan cualquier hue. No se admiten pares [type,hue] dentro de una matriz; para hue, cree un conjunto con nombre. El orden de las entradas determina la prioridad. Gráfico/type del artículo ya sea body mobile en lugar de su serial. Normalmente int 0..65535, incluido 0x0EED; -1 o 0xFFFF significa cualquier type al buscar. Proporcione un valor por entrada. Se agregan varios tipos mediante llamadas separadas.
- `container` — Predeterminado -1: elementos cuyo contenedor raíz es un carácter (incluidas bolsas y equipos anidados). "my" = -1. ground, "ground", UO.Ground(), numérico 0 o 1 seleccionan el mundo: elementos en el suelo y móviles, excepto self. "backpack" o serial del contenedor >1 busca solo contenido directo, sin recursividad. El alias del objeto se resuelve en serial; un alias incorrecto puede dar 0, así que verifíquelo con GetSerial de antemano.
- `distance` — Radio no negativo de celdas por max(abs(dx),abs(dy)); diagonal - una celda. Válido para búsqueda ground; el contenido directo del contenedor no está limitado por la distancia. Por defecto y con argumento negativo se toma UO.FindDistance(). 0 - lo mismo X/Y.
- `notoriety` — Predeterminado - 1, cualquier código. Un solo número, la cadena "5|6" o una matriz plana de números especifica los códigos de móviles permitidos; Con este filtro, los artículos quedan excluidos. Códigos: 0 desconocido, 1 inocente, 2 aliado, 3 gris, 4 criminal, 5 enemigo, 6 asesino, 7 invulnerable; el significado de la relación lo determina el servidor. Una máscara vacía /cualquiera/-1 sin códigos específicos no es restrictiva. Al mezclar comodines y códigos, los códigos específicos siguen siendo una limitación. Los tokens no numéricos se ignoran junto a los válidos; una máscara de sólo tokens erróneos no encuentra nada.
- `nearest` — Predeterminado false. false/0: enumera la prioridad de entrada primero, luego baja la prioridad serial. true/1: Distancia primero, luego prioridad de grabación, luego serial. Esta es una orden, no un filtro adicional.
- `maxZ` — Diferencia absoluta aceptable entre Z y el carácter, inclusive. El argumento predeterminado o negativo es UO.FindVertical(); 0 permite sólo la misma Z. Para un contenedor serial explícito >1 se toma la Z del contenedor cargado (si no hay ninguno, Z de la cosa); para otros modos: candidato Z. Las coordenadas de una cosa en gump no son la altura del mundo.
- `includeIgnored`: de forma predeterminada, false: serial de Ignore de este tiempo de ejecución están excluidos. true/1 solo los incluye en esta búsqueda y no borra Ignore.

## Valor devuelto

string: hexadecimal-serial del primer resultado (por ejemplo "0x40000011") o la cadena vacía "" si no hay coincidencias. Esto es ID, no type, cantidad y no bool: verifique el resultado != "", no el resultado == true. Con una consulta normal no vacía, FindItem almacena el mismo número ID, FindCount() - el número de objetos distintos, GetFoundItems() - una matriz de sus serial numéricos.

## Comportamiento

- 1 a 7 argumentos posicionales; Solo puedes saltarte la cola. Para especificar maxZ, pase los argumentos anteriores explícitamente. La búsqueda es sincrónica según el estado de carga local: no abre el contenedor, no carga contenido, no verifica la línea de visión/disponibilidad y no ataca.
- Cada objeto se incluye una vez, incluso si cumple varias reglas. Su prioridad es la primera entrada coincidente. El nombre desconocido intenta analizarse como una cadena de tipo; ilegible type/hue provoca un error de conversión.
- Una consulta no vacía borra el FindItem/FindCount/GetFoundItems anterior antes de la selección; ninguna coincidencia deja resultados vacíos. Excepción: una matriz vacía o una lista de cadenas vacías devuelve "" ANTES de buscar y mantiene los resultados anteriores. No cuente FindCount como un nuevo resultado después de dicha decisión.
- Cambiar las definiciones de AddFindList/ClearFindList/DeleteFindList no cambia el conjunto ya encontrado. La otra búsqueda en este tiempo de ejecución reemplaza FindItem y la matriz general, así que guarde GetFoundItems antes de la búsqueda anidada.
- Las definiciones están en el estado del tiempo de ejecución del script dado. Un otro tiempo de ejecución independiente tiene su propio conjunto; cerrar la ventana IDE no borra estas reglas. Este no es un archivo de configuración ni una lista de objetos globales del juego.
- AddFindList agrega la entrada al final; las repeticiones no se eliminan. Para reaprovisionar su kit, primero llame a ClearFindList("nombre"). Cambiar las definiciones no borra FindItem/FindCount/GetFoundItems que ya se han recibido.
- El registro almacena campos de texto. El literal numérico 0x0EED se almacena como "3821", la cadena "0x0EED" se almacena como "0x0EED". La búsqueda convierte ambas opciones en un número y DeleteFindList compara el texto almacenado. Utilice el mismo formulario al agregar y eliminar.
- El nombre desconocido en FindList no es un conjunto registrado vacío: el motor intenta analizarlo como una lista de tipos numéricos. Un nombre no numérico provoca un error de conversión. Después de eliminar la última entrada, cree un nuevo conjunto antes de buscar ese nombre.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Seleccione un recurso por prioridad y transfiera una pila: script directo

**Parámetros y flujo de ejecución:**

- En false el oro tiene prioridad sobre el segundo type incluso a distancias mayores. El radio 2 y maxZ=5 limitan a los candidatos; no garantizan el derecho a recoger la cosa.
- Esta es una acción de juego real: solo se transfiere el primer objeto encontrado. El resultado MoveItem no significa que el servidor haya confirmado todo el movimiento.

```csharp
BuildLoot();
var item = UO.FindList("loot", "ground", 2, -1, false, 5);
if (Truth(item == ""))
{
    return null;
}
var accepted = UO.MoveItem(item, 0, "backpack");
if (Truth(accepted == 0))
{
    UO.Print("Move was not accepted");
}

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Guarde el mobile más cercano de dos notoriedad: función de script

**Parámetros y flujo de ejecución:**

- Siete parámetros: dos body, mundo, radio 12, códigos 5 o 6, el más cercano primero, la diferencia Z no más de 10, ignorado y excluido. Sólo hay selección y ahorro; el script de ataque debe comprobar por separado las condiciones adecuadas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.FindList("0x0190|0x0191", "ground", 12, "5|6", true, 10, false);
    if (Truth(target != ""))
    {
        UO.AddObject("candidate", target);
        UO.Print("Candidate: " + UO.GetName(target));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Cuente acciones de varios tipos a partir de una matriz: clase de script

**Parámetros y flujo de ejecución:**

- declarar los tipos de variables [1] crea índices 0 y 1 en este motor. Se suman las unidades de los dos tipos, no el número de pilas. backpack limitado a contenido directo; Las bolsas insertadas no están incluidas aquí.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0EED;
        types[1] = 0x0F7A;
        var first = UO.FindList(types, "backpack");
        var total = 0;
        if (Truth(first != ""))
        {
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                total += UO.FindCount(item);
            }
        }

        if (Truth(total < 100))
        {
            UO.Print("Stock below limit: " + Convert.ToString(total));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
