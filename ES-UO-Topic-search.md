[Українська](UO-Topic-search) · [Русский](RU-UO-Topic-search) · [English](EN-UO-Topic-search) · [Deutsch](DE-UO-Topic-search) · [Français](FR-UO-Topic-search) · [Italiano](IT-UO-Topic-search) · [Español](ES-UO-Topic-search) · [繁體中文](ZH-TW-UO-Topic-search) · [日本語](JA-UO-Topic-search) · [한국어](KO-UO-Topic-search)

# Buscar

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Seleccionar un área de búsqueda y filtros, procesar el resultado, lista de elementos encontrados y excepciones. Verifique el valor "no encontrado" en la tarjeta de comando: serial, cantidad y lista: resultados diferentes.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| Buscar artículos | [UO.FindType](ES-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](ES-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](ES-UO-Topic-search#uo-findtypesarrayex) · [UO.FindAnyType](ES-UO-Topic-search#uo-findanytype) |
| Buscar Móviles | [UO.FindMobile](ES-UO-Topic-search#uo-findmobile) · [UO.FindType](ES-UO-Topic-search#uo-findtype) |
| Buscar jugadores | [UO.FindMobile](ES-UO-Topic-search#uo-findmobile) · [UO.FindType](ES-UO-Topic-search#uo-findtype) |
| Buscar NPC | [UO.FindMobile](ES-UO-Topic-search#uo-findmobile) · [UO.FindType](ES-UO-Topic-search#uo-findtype) |
| Buscar monstruos | [UO.FindMobile](ES-UO-Topic-search#uo-findmobile) · [UO.FindType](ES-UO-Topic-search#uo-findtype) |
| Buscar por Serie | [UO.Exists](ES-UO-Topic-items#uo-exists) · [UO.GetSerial](ES-UO-Topic-items#uo-getserial) |
| Buscar por tipo | [UO.FindType](ES-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](ES-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](ES-UO-Topic-search#uo-findtypesarrayex) |
| Buscar por Notoriety | [UO.FindByNotoriety](ES-UO-Topic-search#uo-findbynotoriety) · [UO.FindNotoriety](ES-UO-Topic-search#uo-findnotoriety) |
| Buscar por Distancia | [UO.FindDistance](ES-UO-Topic-search#uo-finddistance) · [UO.FindType](ES-UO-Topic-search#uo-findtype) |
| Búsqueda por Coordenadas | [UO.FindAtCoord](ES-UO-Topic-search#uo-findatcoord) |
| Buscar por Z | [UO.FindVertical](ES-UO-Topic-search#uo-findvertical) · [UO.FindType](ES-UO-Topic-search#uo-findtype) |
| Buscar Ground | [UO.FindType](ES-UO-Topic-search#uo-findtype) · [UO.CountGround](ES-UO-Topic-search#uo-countground) |
| Buscar contenedores | [UO.FindTypeEx](ES-UO-Topic-search#uo-findtypeex) · [UO.OpenContainer](ES-UO-Topic-containers#uo-opencontainer) |
| FindList | [UO.AddFindList](ES-UO-Topic-search#uo-addfindlist) · [UO.FindList](ES-UO-Topic-search#uo-findlist) · [UO.GetFindedList](ES-UO-Topic-search#uo-getfindedlist) · [UO.GetFoundItems](ES-UO-Topic-search#uo-getfounditems) · [UO.FindItem](ES-UO-Topic-search#uo-finditem) · [UO.FindCount](ES-UO-Topic-search#uo-findcount) · [UO.FindQuantity](ES-UO-Topic-search#uo-findquantity) · [UO.FindFullQuantity](ES-UO-Topic-search#uo-findfullquantity) |
| Ignore Lists | [UO.Ignore](ES-UO-Topic-search-Part-2#uo-ignore) · [UO.IgnoreOff](ES-UO-Topic-search-Part-2#uo-ignoreoff) · [UO.IgnoreReset](ES-UO-Topic-search-Part-2#uo-ignorereset) · [UO.AddIgnoreList](ES-UO-Topic-search#uo-addignorelist) · [UO.SelectIgnoreList](ES-UO-Topic-search-Part-2#uo-selectignorelist) |
| Bad Objects | [UO.SetBadObject](ES-UO-Topic-search-Part-2#uo-setbadobject) · [UO.ClearBadObjectList](ES-UO-Topic-search#uo-clearbadobjectlist) |
| Bad Locations | [UO.SetBadLocation](ES-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.ClearBadLocationList](ES-UO-Topic-search#uo-clearbadlocationlist) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### Buscar elementos

[UO.FindType](ES-UO-Topic-search#uo-findtype) · [UO.FindTypeEx](ES-UO-Topic-search#uo-findtypeex) · [UO.FindTypesArrayEx](ES-UO-Topic-search#uo-findtypesarrayex) · [UO.FindAnyType](ES-UO-Topic-search#uo-findanytype) · [UO.FindAtCoord](ES-UO-Topic-search#uo-findatcoord) · [UO.FindItem](ES-UO-Topic-search#uo-finditem) · [UO.FindCount](ES-UO-Topic-search#uo-findcount) · [UO.FindQuantity](ES-UO-Topic-search#uo-findquantity) · [UO.FindFullQuantity](ES-UO-Topic-search#uo-findfullquantity) · [UO.Count](ES-UO-Topic-search#uo-count) · [UO.CountEx](ES-UO-Topic-search#uo-countex) · [UO.CountGround](ES-UO-Topic-search#uo-countground) · [UO.GetWorldItems](ES-UO-Topic-search#uo-getworlditems) · [UO.GetFoundItems](ES-UO-Topic-search#uo-getfounditems) · [UO.GetFindedList](ES-UO-Topic-search#uo-getfindedlist)

### Buscar Móviles

[UO.FindMobile](ES-UO-Topic-search#uo-findmobile) · [UO.FindMan](ES-UO-Topic-search#uo-findman) · [UO.FindByNotoriety](ES-UO-Topic-search#uo-findbynotoriety) · [UO.FindNotoriety](ES-UO-Topic-search#uo-findnotoriety)

### Buscar por Distancia / Z

[UO.FindDistance](ES-UO-Topic-search#uo-finddistance) · [UO.FindVertical](ES-UO-Topic-search#uo-findvertical)

### FindList

[UO.AddFindList](ES-UO-Topic-search#uo-addfindlist) · [UO.ClearFindList](ES-UO-Topic-search#uo-clearfindlist) · [UO.DeleteFindList](ES-UO-Topic-search#uo-deletefindlist) · [UO.FindList](ES-UO-Topic-search#uo-findlist) · [UO.InfoFindList](ES-UO-Topic-search-Part-2#uo-infofindlist) · [UO.MFGI](ES-UO-Topic-search-Part-2#uo-mfgi)

### Ignore Listas

[UO.Ignore](ES-UO-Topic-search-Part-2#uo-ignore) · [UO.IgnoreOff](ES-UO-Topic-search-Part-2#uo-ignoreoff) · [UO.IgnoreReset](ES-UO-Topic-search-Part-2#uo-ignorereset) · [UO.AddIgnoreList](ES-UO-Topic-search#uo-addignorelist) · [UO.ClearIgnoreList](ES-UO-Topic-search#uo-clearignorelist) · [UO.DeleteIgnoreList](ES-UO-Topic-search#uo-deleteignorelist) · [UO.SelectIgnoreList](ES-UO-Topic-search-Part-2#uo-selectignorelist) · [UO.GetIgnoreList](ES-UO-Topic-search#uo-getignorelist)

### Objetos malos

[UO.SetBadObject](ES-UO-Topic-search-Part-2#uo-setbadobject) · [UO.ClearBadObjectList](ES-UO-Topic-search#uo-clearbadobjectlist)

### Malas ubicaciones

[UO.SetBadLocation](ES-UO-Topic-search-Part-2#uo-setbadlocation) · [UO.ClearBadLocationList](ES-UO-Topic-search#uo-clearbadlocationlist)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.FindType

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-search#uo-findtype)

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.FindFullQuantity

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-search#uo-findfullquantity)

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

## Partes de la referencia

[1](ES-UO-Topic-search) · [2](ES-UO-Topic-search-Part-2)

## Referencia completa de comandos

---

<a name="uo-addfindlist"></a>
## UO.AddFindList

[Українська](UO-Topic-search#uo-addfindlist) · [Русский](RU-UO-Topic-search#uo-addfindlist) · [English](EN-UO-Topic-search#uo-addfindlist) · [Deutsch](DE-UO-Topic-search#uo-addfindlist) · [Français](FR-UO-Topic-search#uo-addfindlist) · [Italiano](IT-UO-Topic-search#uo-addfindlist) · [Español](ES-UO-Topic-search#uo-addfindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-addfindlist) · [日本語](JA-UO-Topic-search#uo-addfindlist) · [한국어](KO-UO-Topic-search#uo-addfindlist)

<a name="uo-addfindlist-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.AddFindList(object? arg0, object? arg1);
void UO.AddFindList(object? arg0, object? arg1, object? arg2);
```

Agrega la regla type/hue al conjunto nombrado para UO.FindList. El conjunto le permite buscar repetidamente varios tipos de objetos o móviles y establecer la prioridad de los tipos según el orden de adición.

<a name="uo-addfindlist-parámetros"></a>
### Parámetros

- `list`: el nombre del conjunto de reglas, por ejemplo, "botín". Pase la cadena sin |: este carácter se utiliza como separador dentro del registro. El nombre no distingue entre mayúsculas y minúsculas. Este no es un contenedor serial ni una serie de elementos encontrados.
- `type` - Gráfico/type de un elemento o body mobile, no su serial. Normalmente int 0...65535, incluido 0x0EED; -1 o 0xFFFF significa cualquier type al buscar. Proporcione un valor por entrada. Se agregan varios tipos mediante llamadas separadas.
- `color` — Tono de un objeto/cuerpo, no RGB. int 0..65535; 0 - regular hue 0, -1 o 0xFFFF - cualquiera. En AddFindList, omitir color significa cualquier hue al realizar la búsqueda.

<a name="uo-addfindlist-valor-devuelto"></a>
### Valor devuelto

void: Sin valor de retorno. No asigne la llamada a una variable y no la pruebe en true/1. Se puede inferir el estado de las definiciones UO.InfoFindList(); la búsqueda en sí se inicia por separado a través de UO.FindList().

<a name="uo-addfindlist-comportamiento"></a>
### Comportamiento

- Las definiciones están en el estado del tiempo de ejecución del script dado. Un otro tiempo de ejecución independiente tiene su propio conjunto; cerrar la ventana IDE no borra estas reglas. Este no es un archivo de configuración ni una lista de objetos globales del juego.
- AddFindList agrega la entrada al final; las repeticiones no se eliminan. Para reaprovisionar su kit, primero llame a ClearFindList("nombre"). Cambiar las definiciones no borra FindItem/FindCount/GetFoundItems que ya se han recibido.
- El registro almacena campos de texto. El literal numérico 0x0EED se almacena como "3821", la cadena "0x0EED" se almacena como "0x0EED". La búsqueda convierte ambas opciones en un número y DeleteFindList compara el texto almacenado. Utilice el mismo formulario al agregar y eliminar.
- El nombre desconocido en FindList no es un conjunto registrado vacío: el motor intenta analizarlo como una lista de tipos numéricos. Un nombre no numérico provoca un error de conversión. Después de eliminar la última entrada, cree un nuevo conjunto antes de buscar ese nombre.
- Los argumentos se almacenan inmediatamente; la verificación numérica type/hue se realiza en FindList. AddFindList no busca, transporta artículos ni agrega serial a Ignore.

<a name="uo-addfindlist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-addfindlist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.AddFindList");
UO.AddFindList("simple_loot", 0x0EED);
```

<a name="uo-addfindlist-1-prepare-su-propio-conjunto-de-botín-y-obtenga-resultados-guión-directo"></a>
#### 1. Prepare su propio conjunto de botín y obtenga resultados: guión directo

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

<a name="uo-addfindlist-2-busque-solo-un-artículo-del-color-deseado-en-la-mochila---función-de-script"></a>
#### 2. Busque solo un artículo del color deseado en la mochila - función de script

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

<a name="uo-addfindlist-3-tipos-de-cuerpo-y-múltiples-valores-de-notoriedad-clase-de-script"></a>
#### 3. Tipos de cuerpo y múltiples valores de notoriedad: clase de script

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

---

<a name="uo-addignorelist"></a>
## UO.AddIgnoreList

[Українська](UO-Topic-search#uo-addignorelist) · [Русский](RU-UO-Topic-search#uo-addignorelist) · [English](EN-UO-Topic-search#uo-addignorelist) · [Deutsch](DE-UO-Topic-search#uo-addignorelist) · [Français](FR-UO-Topic-search#uo-addignorelist) · [Italiano](IT-UO-Topic-search#uo-addignorelist) · [Español](ES-UO-Topic-search#uo-addignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-addignorelist) · [日本語](JA-UO-Topic-search#uo-addignorelist) · [한국어](KO-UO-Topic-search#uo-addignorelist)

<a name="uo-addignorelist-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.AddIgnoreList(object? arg0, object? arg1);
void UO.AddIgnoreList(object? arg0, object? arg1, object? arg2);
```

Prepara un conjunto con nombre de cosas que deben omitirse al buscar: por ejemplo, no seleccione oro o no seleccione cosas de un determinado color. La regla está especificada por type y hue, por lo tanto se aplica a todos los objetos adecuados, incluidos los que aparecieron después. Después de la configuración, habilite la marcación mediante SelectIgnoreList.

<a name="uo-addignorelist-parámetros"></a>
### Parámetros

- `list` — Nombre arbitrario no vacío, por ejemplo "loot_skip". El nombre no distingue entre mayúsculas y minúsculas. Este no es el nombre del artículo, ni el contenedor serial, ni el nombre de FindList.
- `type` - Gráfico/type de un artículo o body mobile. Por ejemplo, 0x0EED es oro, 0x0191 es un cuerpo humano femenino. Número o cadena numérica ("0x0EED", "3821"); -1/otro negativo/0xFFFF - cualquier type. No se permiten valores mayores a 65535. Para múltiples type agregue múltiples reglas.
- `color` - Tono: 0 - solo sin color, 0x0044 - ejemplo de color exacto; negativo o 0xFFFF - cualquiera. No se permiten valores mayores a 65535. En Agregar, el valor predeterminado es 1. El tipo y hue dentro de una regla están conectados por una condición Y; reglas diferentes - O.

<a name="uo-addignorelist-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Úselo en una línea separada sin var resultado = y sin marcar =true. El comando cambia el filtro local; no devuelve el número de elementos y no envía nada al servidor.

<a name="uo-addignorelist-comportamiento"></a>
### Comportamiento

- Se agrega a la lista especificada por el PRIMER argumento, independientemente de la lista seleccionada actualmente. Los pares numéricamente idénticos repetidos no se duplican.
- La lista nombrada contiene las reglas graphic/type + hue, y la Ignore normal contiene la serial específica. Son filtros diferentes: se combinan cuando la búsqueda los admite. Los objetos permanecen visibles y accesibles para dirigir UseObject/MoveItem; esto no es Hide ni prohibición de acciones.
- El nombre de la lista no distingue entre mayúsculas y minúsculas; Se eliminan los espacios de los bordes. Una lista con nombre está activa, inicialmente predeterminada. AddIgnoreList no lo selecciona automáticamente. SelectIgnoreList("") deshabilita solo el filtro con nombre.
- Las reglas se aplican a nuevas búsquedas, incluidos los elementos cargados DESPUÉS de haber sido agregados. La matriz ya recibida y el resultado anterior FindCount no se recalculan hasta una nueva búsqueda. No seleccione una lista con la regla -1,-1 a menos que desee excluir todo.
- El filtro tiene en cuenta FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx y selecciones extendidas GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, cuando esté incluido, omite tanto serial como type/hue. La enumeración completa GetContent/GetEquipment, GetWorldItems() sin argumentos, y la verbal FindMobile(humano,cerca,...) no utilizan estas reglas.
- GetIgnoreList devuelve solo serial agregado explícitamente; las filas de la lista nombrada no están incluidas en esta matriz. IgnoreReset borra todo el filtro serial, IgnoreOff(serial) elimina una excepción serial; las reglas nombradas se conservan. ClearIgnoreList() sin argumentos borra ambas vistas.
- El estado pertenece al estado general de los scripts del perfil del cliente; el cambio afecta a otros scripts con este estado. La configuración se incluye en la instantánea guardada. Después de cambiar las reglas, otro script ya puede realizar una búsqueda con la instantánea tomada anteriormente; la próxima búsqueda verá la actualización.

<a name="uo-addignorelist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-addignorelist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.AddIgnoreList");
UO.AddIgnoreList("simple_skip", 0x0EED);
```

<a name="uo-addignorelist-1-omita-todas-las-pilas-de-oro-cuando-busque-en-el-suelo-guión-directo"></a>
#### 1. Omita todas las pilas de oro cuando busque en el suelo: guión directo

**Parámetros y flujo de ejecución:**

- loot_skip: establece el nombre. El color que falta significa cualquier hue. FindType devuelve la cadena hexadecimal ID o la cadena vacía; aquí el resultado se almacena en next_loot y el elemento no se mueve. Buscando terreno también puede encontrar mobile.

```csharp
UO.AddIgnoreList("loot_skip", 0x0EED);
UO.SelectIgnoreList("loot_skip");
var item = UO.FindType(-1, -1, "ground");
if (Truth(item == ""))
{
    UO.Print("No unignored ground object found");
    return null;
}
UO.AddObject("next_loot", item);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addignorelist-2-excluir-solo-un-color-de-la-bata---función-de-script"></a>
#### 2. Excluir solo un color de la bata - función de script

**Parámetros y flujo de ejecución:**

- 0x1F03 - graphic túnicas; 0x0044 es un ejemplo de color protegido. Robu de otra búsqueda hue permite. Esta es una protección contra la selección mediante búsqueda por filtrado, no contra la MoveItem directa por la conocida ID.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("keep_colored", 0x1F03, 0x0044);
    UO.SelectIgnoreList("keep_colored");
    var robe = UO.FindType(0x1F03, -1, "backpack");
    if (Truth(robe != ""))
    {
        UO.AddObject("candidate_robe", robe);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-addignorelist-3-cree-dos-conjuntos-independientes-e-incluya-uno-la-clase-de-script"></a>
#### 3. Cree dos conjuntos independientes e incluya uno: la clase de script

**Parámetros y flujo de ejecución:**

- Las reglas se almacenan en ambas listas. Para excluir tanto el oro como las túnicas al mismo tiempo, agregue ambos type a la misma lista.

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
        UO.AddIgnoreList("skip_gold", 0x0EED);
        UO.AddIgnoreList("skip_robes", 0x1F03);
        UO.SelectIgnoreList("skip_gold");
        UO.SelectIgnoreList("skip_robes");
        return null;
    }
}
```

---

<a name="uo-clearbadlocationlist"></a>
## UO.ClearBadLocationList

[Українська](UO-Topic-search#uo-clearbadlocationlist) · [Русский](RU-UO-Topic-search#uo-clearbadlocationlist) · [English](EN-UO-Topic-search#uo-clearbadlocationlist) · [Deutsch](DE-UO-Topic-search#uo-clearbadlocationlist) · [Français](FR-UO-Topic-search#uo-clearbadlocationlist) · [Italiano](IT-UO-Topic-search#uo-clearbadlocationlist) · [Español](ES-UO-Topic-search#uo-clearbadlocationlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearbadlocationlist) · [日本語](JA-UO-Topic-search#uo-clearbadlocationlist) · [한국어](KO-UO-Topic-search#uo-clearbadlocationlist)

<a name="uo-clearbadlocationlist-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.ClearBadLocationList();
```

Elimina todos los pares guardados por SetBadLocation.

<a name="uo-clearbadlocationlist-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-clearbadlocationlist-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no es true/false ni el número de pasos.

<a name="uo-clearbadlocationlist-comportamiento"></a>
### Comportamiento

- No cambia el mapa, los personajes ni los obstáculos en el servidor. Sólo se borra la lista de tiempo de ejecución de la aplicación.
- La matriz de ruta ya recibida y la instantánea de las prohibiciones de la ruta en ejecución no se modifican. Para obtener un nuevo resultado, repita la solicitud de trayectoria o inicie el movimiento nuevamente. La lista SetBadObject se borra por separado.

<a name="uo-clearbadlocationlist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-clearbadlocationlist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearBadLocationList");
UO.ClearBadLocationList();
```

<a name="uo-clearbadlocationlist-1-lista-clara---guión-directo"></a>
#### 1. Lista clara - guión directo

**Parámetros y flujo de ejecución:**

- No hay parámetros.
- No hay valor de retorno.

```csharp
UO.ClearBadLocationList();
```

<a name="uo-clearbadlocationlist-2-iniciar-un-nuevo-conjunto-de-prohibiciones-función-de-script"></a>
#### 2. Iniciar un nuevo conjunto de prohibiciones: función de script

**Parámetros y flujo de ejecución:**

- Primero se eliminan los pares anteriores y luego se agrega uno nuevo.
- No se trata de un obstáculo físico ni de un cambio en la tarjeta de cliente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

<a name="uo-clearbadlocationlist-3-repetir-el-cálculo-después-de-la-limpieza---clase-de-escenario"></a>
#### 3. Repetir el cálculo después de la limpieza - clase de escenario

**Parámetros y flujo de ejecución:**

- El objetivo está cuatro celdas al este, Optimizado=true, Precisión=0.
- Una matriz vacía después de la limpieza puede deberse a una obstrucción común o a un límite de búsqueda.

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
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clearbadobjectlist"></a>
## UO.ClearBadObjectList

[Українська](UO-Topic-search#uo-clearbadobjectlist) · [Русский](RU-UO-Topic-search#uo-clearbadobjectlist) · [English](EN-UO-Topic-search#uo-clearbadobjectlist) · [Deutsch](DE-UO-Topic-search#uo-clearbadobjectlist) · [Français](FR-UO-Topic-search#uo-clearbadobjectlist) · [Italiano](IT-UO-Topic-search#uo-clearbadobjectlist) · [Español](ES-UO-Topic-search#uo-clearbadobjectlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearbadobjectlist) · [日本語](JA-UO-Topic-search#uo-clearbadobjectlist) · [한국어](KO-UO-Topic-search#uo-clearbadobjectlist)

<a name="uo-clearbadobjectlist-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.ClearBadObjectList();
```

Elimina todas las reglas type/hue/radius agregadas por SetBadObject en el tiempo de ejecución actual.

<a name="uo-clearbadobjectlist-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-clearbadobjectlist-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no es true/false ni el número de pasos.

<a name="uo-clearbadobjectlist-comportamiento"></a>
### Comportamiento

- No hay parámetros. Llamar nuevamente cuando la lista está vacía es seguro.
- No limpia SetBadLocation ni elimina obstrucciones naturales. Una nueva solicitud de movimiento o ruta utiliza la lista borrada; la ruta iniciada anteriormente guarda su propia instantánea.

<a name="uo-clearbadobjectlist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-clearbadobjectlist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearBadObjectList");
UO.ClearBadObjectList();
```

<a name="uo-clearbadobjectlist-1-restablecer-reglas-de-elementos-secuencia-de-comandos-directa"></a>
#### 1. Restablecer reglas de elementos: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- No hay argumentos; la llamada se graba en una línea separada.
- No hay ningún resultado true/false y no hay ningún número de reglas eliminadas.

```csharp
UO.ClearBadObjectList();
```

<a name="uo-clearbadobjectlist-2-reemplazar-conjunto-de-reglas-función-de-secuencia-de-comandos"></a>
#### 2. Reemplazar conjunto de reglas: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Después de borrar, solo se agrega type=0x398C de cualquier color.
- Radio=2 excluye un cuadrado 5×5 alrededor de elementos adecuados en la siguiente ruta.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, -1, 2);
    return null;
}
```

<a name="uo-clearbadobjectlist-3-volver-a-calcular-la-ruta-después-del-restablecimiento-completo-de-las-prohibiciones-de-la-aplicación-clase-de-script"></a>
#### 3. Volver a calcular la ruta después del restablecimiento completo de las prohibiciones de la aplicación: clase de script

**Parámetros y flujo de ejecución:**

- Las dos listas son independientes: ambos comandos se llaman para restablecer ambos.
- Los tres cuadrados al este son un ejemplo de objetivo. Se conservan la transitabilidad, la altitud y el límite de búsqueda del mapa; una matriz vacía sigue siendo un resultado válido.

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
        UO.ClearBadObjectList();
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 3, UO.GetY(), true, 0);
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-clearfindlist"></a>
## UO.ClearFindList

[Українська](UO-Topic-search#uo-clearfindlist) · [Русский](RU-UO-Topic-search#uo-clearfindlist) · [English](EN-UO-Topic-search#uo-clearfindlist) · [Deutsch](DE-UO-Topic-search#uo-clearfindlist) · [Français](FR-UO-Topic-search#uo-clearfindlist) · [Italiano](IT-UO-Topic-search#uo-clearfindlist) · [Español](ES-UO-Topic-search#uo-clearfindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearfindlist) · [日本語](JA-UO-Topic-search#uo-clearfindlist) · [한국어](KO-UO-Topic-search#uo-clearfindlist)

<a name="uo-clearfindlist-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.ClearFindList();
void UO.ClearFindList(object? arg0);
```

Elimina las definiciones de un conjunto de búsqueda con nombre o de todos los conjuntos AddFindList del tiempo de ejecución actual. Se utiliza antes de reconfigurar los filtros para evitar que se acumulen reglas.

<a name="uo-clearfindlist-parámetros"></a>
### Parámetros

- `list`: el nombre del conjunto de reglas, por ejemplo, "botín". Pase la cadena sin |: este carácter se utiliza como separador dentro del registro. El nombre no distingue entre mayúsculas y minúsculas. Este no es un contenedor serial ni una serie de elementos encontrados. Si falta el argumento, se eliminan TODAS las definiciones de AddFindList en este tiempo de ejecución.

<a name="uo-clearfindlist-valor-devuelto"></a>
### Valor devuelto

void: Sin valor de retorno. No asigne la llamada a una variable y no la pruebe en true/1. Se puede inferir el estado de las definiciones UO.InfoFindList(); la búsqueda en sí se inicia por separado a través de UO.FindList().

<a name="uo-clearfindlist-comportamiento"></a>
### Comportamiento

- Las definiciones están en el estado del tiempo de ejecución del script dado. Un otro tiempo de ejecución independiente tiene su propio conjunto; cerrar la ventana IDE no borra estas reglas. Este no es un archivo de configuración ni una lista de objetos globales del juego.
- AddFindList agrega la entrada al final; las repeticiones no se eliminan. Para reaprovisionar su kit, primero llame a ClearFindList("nombre"). Cambiar las definiciones no borra FindItem/FindCount/GetFoundItems que ya se han recibido.
- El registro almacena campos de texto. El literal numérico 0x0EED se almacena como "3821", la cadena "0x0EED" se almacena como "0x0EED". La búsqueda convierte ambas opciones en un número y DeleteFindList compara el texto almacenado. Utilice el mismo formulario al agregar y eliminar.
- El nombre desconocido en FindList no es un conjunto registrado vacío: el motor intenta analizarlo como una lista de tipos numéricos. Un nombre no numérico provoca un error de conversión. Después de eliminar la última entrada, cree un nuevo conjunto antes de buscar ese nombre.
- Un nombre inexistente es seguro: no se elimina nada. El comando no elimina elementos del juego, no borra Ignore ni cancela el movimiento.

<a name="uo-clearfindlist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-clearfindlist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearFindList");
UO.ClearFindList();
```

<a name="uo-clearfindlist-1-reconfigurar-un-conjunto---script-directo"></a>
#### 1. Reconfigurar un conjunto - script directo

**Parámetros y flujo de ejecución:**

- Dentro de BuildLoot solo se elimina el botín. Se conservan otros conjuntos con nombre de esta escritura.

```csharp
BuildLoot();
BuildLoot();
UO.InfoFindList();

void BuildLoot()
{
    UO.ClearFindList("loot");
    UO.AddFindList("loot", 0x0EED, -1);
    UO.AddFindList("loot", 0x0F7A, -1);
}
```

<a name="uo-clearfindlist-2-reemplace-el-conjunto-estacional-conserve-repuesto-función-de-secuencia-de-comandos"></a>
#### 2. Reemplace el conjunto estacional, conserve repuesto: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El registro SEASON no es importante. restos de reserva; En temporada ahora solo hay el nuevo type/hue. Después de la limpieza, primero se agrega el registro y luego se permite la búsqueda por nombre.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddFindList("reserve", 0x0EED);
    UO.AddFindList("season", 0x0F7A);
    UO.ClearFindList("SEASON");
    UO.AddFindList("season", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="uo-clearfindlist-3-restablecimiento-completo-antes-del-nuevo-modo-de-script-clase-de-script"></a>
#### 3. Restablecimiento completo antes del nuevo modo de script: clase de script

**Parámetros y flujo de ejecución:**

- ClearFindList() afecta todas las definiciones del tiempo de ejecución actual, por lo que un formulario con nombre propio suele ser mejor para un procedimiento de biblioteca.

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
        UO.AddFindList("old_loot", 0x0EED);
        UO.AddFindList("old_watch", 0x0190);
        UO.AddFindList("old_watch", 0x0191);
        UO.ClearFindList();
        UO.AddFindList("current", 0x0F7A, -1);
        var found = UO.FindList("current", "backpack");
        if (Truth(found != ""))
        {
            UO.AddObject("current_supply", found);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-clearignorelist"></a>
## UO.ClearIgnoreList

[Українська](UO-Topic-search#uo-clearignorelist) · [Русский](RU-UO-Topic-search#uo-clearignorelist) · [English](EN-UO-Topic-search#uo-clearignorelist) · [Deutsch](DE-UO-Topic-search#uo-clearignorelist) · [Français](FR-UO-Topic-search#uo-clearignorelist) · [Italiano](IT-UO-Topic-search#uo-clearignorelist) · [Español](ES-UO-Topic-search#uo-clearignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-clearignorelist) · [日本語](JA-UO-Topic-search#uo-clearignorelist) · [한국어](KO-UO-Topic-search#uo-clearignorelist)

<a name="uo-clearignorelist-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.ClearIgnoreList();
void UO.ClearIgnoreList(object? arg0);
```

Restablece las excepciones de búsqueda. Con un nombre, solo un conjunto type/hue. Sin argumentos: todos los conjuntos con nombre y todos los serial agregados hasta Ignore. Es útil empezar una nueva clasificación con reglas claras.

<a name="uo-clearignorelist-parámetros"></a>
### Parámetros

- `list` — Nombre arbitrario no vacío, por ejemplo "loot_skip". El nombre no distingue entre mayúsculas y minúsculas. Este no es el nombre del artículo, ni el contenedor serial, ni el nombre de FindList. Opcional. Su ausencia supone un reseteo general, no sólo de la lista de activos.

<a name="uo-clearignorelist-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Úselo en una línea separada sin var resultado = y sin marcar =true. El comando cambia el filtro local; no devuelve el número de elementos y no envía nada al servidor.

<a name="uo-clearignorelist-comportamiento"></a>
### Comportamiento

- ClearIgnoreList("nombre") es equivalente en resultado a DeleteIgnoreList("nombre"). Aquí no se permite una cadena vacía; para deshabilitar sin eliminar use SelectIgnoreList("").
- La lista nombrada contiene las reglas graphic/type + hue, y la Ignore normal contiene la serial específica. Son filtros diferentes: se combinan cuando la búsqueda los admite. Los objetos permanecen visibles y accesibles para dirigir UseObject/MoveItem; esto no es Hide ni prohibición de acciones.
- El nombre de la lista no distingue entre mayúsculas y minúsculas; Se eliminan los espacios de los bordes. Una lista con nombre está activa, inicialmente predeterminada. AddIgnoreList no lo selecciona automáticamente. SelectIgnoreList("") deshabilita solo el filtro con nombre.
- Las reglas se aplican a nuevas búsquedas, incluidos los elementos cargados DESPUÉS de haber sido agregados. La matriz ya recibida y el resultado anterior FindCount no se recalculan hasta una nueva búsqueda. No seleccione una lista con la regla -1,-1 a menos que desee excluir todo.
- El filtro tiene en cuenta FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx y selecciones extendidas GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, cuando esté incluido, omite tanto serial como type/hue. La enumeración completa GetContent/GetEquipment, GetWorldItems() sin argumentos, y la verbal FindMobile(humano,cerca,...) no utilizan estas reglas.
- GetIgnoreList devuelve solo serial agregado explícitamente; las filas de la lista nombrada no están incluidas en esta matriz. IgnoreReset borra todo el filtro serial, IgnoreOff(serial) elimina una excepción serial; las reglas nombradas se conservan. ClearIgnoreList() sin argumentos borra ambas vistas.
- El estado pertenece al estado general de los scripts del perfil del cliente; el cambio afecta a otros scripts con este estado. La configuración se incluye en la instantánea guardada. Después de cambiar las reglas, otro script ya puede realizar una búsqueda con la instantánea tomada anteriormente; la próxima búsqueda verá la actualización.

<a name="uo-clearignorelist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-clearignorelist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearIgnoreList");
UO.ClearIgnoreList();
```

<a name="uo-clearignorelist-1-borrar-conjunto-temporal-y-conservar-el-resto-guión-directo"></a>
#### 1. Borrar conjunto temporal y conservar el resto: guión directo

**Parámetros y flujo de ejecución:**

- Eliminado temporalmente, la conservación continúa excluyendo las batas. La lista normal serial no se borra.

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.AddIgnoreList("keep", 0x1F03);
UO.ClearIgnoreList("temporary");
UO.SelectIgnoreList("keep");
```

<a name="uo-clearignorelist-2-iniciar-búsqueda-sin-excepciones-previas---función-script"></a>
#### 2. Iniciar búsqueda sin excepciones previas - función script

**Parámetros y flujo de ejecución:**

- Sin argumentos, se lanzan ambos tipos de excepciones. Las variables/matrices antiguas no se borran. El nuevo FindType regenera el resultado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearIgnoreList();
    var item = UO.FindType(0x0EED, -1, "ground");
    if (Truth(item != ""))
    {
        UO.AddObject("fresh_gold", item);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clearignorelist-3-reemplazar-el-contenido-del-conjunto-clase-de-secuencia-de-comandos"></a>
#### 3. Reemplazar el contenido del conjunto: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se eliminaron las antiguas reglas de clasificación antes de agregar otras nuevas: todo dorado y solo el color 0x0044 en la túnica. Entre comandos separados, otro script puede ver un estado intermedio.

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
        UO.ClearIgnoreList("sorting");
        UO.AddIgnoreList("sorting", 0x0EED);
        UO.AddIgnoreList("sorting", 0x1F03, 0x0044);
        UO.SelectIgnoreList("sorting");
        return null;
    }
}
```

---

<a name="uo-count"></a>
## UO.Count

[Українська](UO-Topic-search#uo-count) · [Русский](RU-UO-Topic-search#uo-count) · [English](EN-UO-Topic-search#uo-count) · [Deutsch](DE-UO-Topic-search#uo-count) · [Français](FR-UO-Topic-search#uo-count) · [Italiano](IT-UO-Topic-search#uo-count) · [Español](ES-UO-Topic-search#uo-count) · [繁體中文](ZH-TW-UO-Topic-search#uo-count) · [日本語](JA-UO-Topic-search#uo-count) · [한국어](KO-UO-Topic-search#uo-count)

<a name="uo-count-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.Count(object? arg0);
int UO.Count(object? arg0, object? arg1);
int UO.Count(object? arg0, object? arg1, object? arg2);
```

Realiza una búsqueda y resume las unidades de los elementos encontrados.

<a name="uo-count-parámetros"></a>
### Parámetros

- `type`: Gráfico/type de un elemento (por ejemplo, 0x0EED), no serial. -1 o 0xFFFF - cualquier type.
- `ObjType`: Gráfico/type de un elemento (por ejemplo, 0x0EED), no serial. -1 o 0xFFFF - cualquier type.
- `color` — Tono del artículo; -1 o 0xFFFF - cualquier color. En Count(type) y CountGround(type), el valor predeterminado es 1.
- `Color` — Tono del artículo; -1 o 0xFFFF - cualquier color. En Count(type) y CountGround(type), el valor predeterminado es 1.
- `container` - En Count(type,color,contenedor): my o numérico -1 - todos los elementos cuyo propietario raíz es self (incluidos equipos y bolsas anidadas); backpack/serial — el contenido del contenedor especificado es recursivo; UO.Ground(), explícito 0/"0", ground o 1 - elementos y móviles en tierra. En CountEx los numéricos -1 y 0xFFFFFFFF también significan terreno, pero el serial concreto solo significa contenido directo. CountEx toma backpack y nombra AddObject; El nombre desconocido provoca un error en el script. Verifique el serial resultante antes de llamar: un nulo explícito selecciona el terreno en lugar del contenedor que falta.
- `Container` - En Count(type,color,contenedor): my o numérico -1 - todos los elementos cuyo propietario raíz es self (incluidos equipos y bolsas anidadas); backpack/serial — el contenido del contenedor especificado es recursivo; UO.Ground(), explícito 0/"0", ground o 1 - elementos y móviles en tierra. En CountEx los numéricos -1 y 0xFFFFFFFF también significan terreno, pero el serial concreto solo significa contenido directo. CountEx toma backpack y nombra AddObject; El nombre desconocido provoca un error en el script. Verifique el serial resultante antes de llamar: un nulo explícito selecciona el terreno en lugar del contenedor que falta.

<a name="uo-count-valor-devuelto"></a>
### Valor devuelto

int — suma máxima(1, Cantidad) de elementos encontrados; Cada móvil agrega 1. 0 no hay coincidencias. Este es el número de unidades, no el número de pilas. FindItem, FindCount, FindFullQuantity y GetFoundItems se actualizan al mismo tiempo.

<a name="uo-count-comportamiento"></a>
### Comportamiento

- Count, con uno o dos argumentos, busca artículos propiedad de self, incluidos equipos y bolsas anidadas. CountGround siempre busca terrenos, incluidos los móviles coincidentes, pero excluyendo a self.
- Count(type,color,serial) omite las bolsas anidadas, CountEx(type,color,serial) - solo contenido directo. Las restricciones FindDistance/FindVertical se aplican a la tierra; Ignore se aplica a los objetos encontrados.
- El resultado depende del contenido de los contenedores ya recibidos. No hay apertura automática ni solicitud del servidor para el inventario completo.

<a name="uo-count-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-count-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Count(0x0EED, -1, "backpack");
UO.Print("Count: " + Convert.ToString(result));
```

<a name="uo-count-1-calcular-unidades-de-oro---guión-directo"></a>
#### 1. Calcular unidades de oro - guión directo

**Parámetros y flujo de ejecución:**

- type=0x0EED, color=-1. Área - mochila; considere la diferencia de recursividad Count/CountEx.
- Un pie de 1000 dos unidades = 1000, no 1.

```csharp
var units = UO.Count(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-count-2-mostrar-unidades-y-número-de-objetos-por-separado-función-de-secuencia-de-comandos"></a>
#### 2. Mostrar unidades y número de objetos por separado: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- FindCount se lee inmediatamente después de Count, antes de otra búsqueda.
- Dos pilas de 50 producen 2 artículos y 100 unidades.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.Count(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-count-3-continuar-sólo-si-hay-suficiente-cantidad---clase-de-escenario"></a>
#### 3. Continuar sólo si hay suficiente cantidad - clase de escenario

**Parámetros y flujo de ejecución:**

- 100 es el umbral de unidades en este ejemplo.
- Esta es una verificación instantánea, no una reserva de artículos. Las cantidades pueden cambiar entre revisión y transferencia.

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
        var units = UO.Count(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-countex"></a>
## UO.CountEx

[Українська](UO-Topic-search#uo-countex) · [Русский](RU-UO-Topic-search#uo-countex) · [English](EN-UO-Topic-search#uo-countex) · [Deutsch](DE-UO-Topic-search#uo-countex) · [Français](FR-UO-Topic-search#uo-countex) · [Italiano](IT-UO-Topic-search#uo-countex) · [Español](ES-UO-Topic-search#uo-countex) · [繁體中文](ZH-TW-UO-Topic-search#uo-countex) · [日本語](JA-UO-Topic-search#uo-countex) · [한국어](KO-UO-Topic-search#uo-countex)

<a name="uo-countex-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.CountEx(object? arg0, object? arg1, object? arg2);
```

Realiza una búsqueda y resume las unidades de los elementos encontrados.

<a name="uo-countex-parámetros"></a>
### Parámetros

- `type`: Gráfico/type de un elemento (por ejemplo, 0x0EED), no serial. -1 o 0xFFFF - cualquier type.
- `ObjType`: Gráfico/type de un elemento (por ejemplo, 0x0EED), no serial. -1 o 0xFFFF - cualquier type.
- `color` — Tono del artículo; -1 o 0xFFFF - cualquier color. En Count(type) y CountGround(type), el valor predeterminado es 1.
- `Color` — Tono del artículo; -1 o 0xFFFF - cualquier color. En Count(type) y CountGround(type), el valor predeterminado es 1.
- `container` - En Count(type,color,contenedor): my o numérico -1 - todos los elementos cuyo propietario raíz es self (incluidos equipos y bolsas anidadas); backpack/serial — el contenido del contenedor especificado es recursivo; UO.Ground(), explícito 0/"0", ground o 1 - elementos y móviles en tierra. En CountEx los numéricos -1 y 0xFFFFFFFF también significan terreno, pero el serial concreto solo significa contenido directo. CountEx toma backpack y nombra AddObject; El nombre desconocido provoca un error en el script. Verifique el serial resultante antes de llamar: un nulo explícito selecciona el terreno en lugar del contenedor que falta.
- `Container` - En Count(type,color,contenedor): my o numérico -1 - todos los elementos cuyo propietario raíz es self (incluidos equipos y bolsas anidadas); backpack/serial — el contenido del contenedor especificado es recursivo; UO.Ground(), explícito 0/"0", ground o 1 - elementos y móviles en tierra. En CountEx los numéricos -1 y 0xFFFFFFFF también significan terreno, pero el serial concreto solo significa contenido directo. CountEx toma backpack y nombra AddObject; El nombre desconocido provoca un error en el script. Verifique el serial resultante antes de llamar: un nulo explícito selecciona el terreno en lugar del contenedor que falta.

<a name="uo-countex-valor-devuelto"></a>
### Valor devuelto

int — suma máxima(1, Cantidad) de elementos encontrados; Cada móvil agrega 1. 0 no hay coincidencias. Este es el número de unidades, no el número de pilas. FindItem, FindCount, FindFullQuantity y GetFoundItems se actualizan al mismo tiempo.

<a name="uo-countex-comportamiento"></a>
### Comportamiento

- Count, con uno o dos argumentos, busca artículos propiedad de self, incluidos equipos y bolsas anidadas. CountGround siempre busca terrenos, incluidos los móviles coincidentes, pero excluyendo a self.
- Count(type,color,serial) omite las bolsas anidadas, CountEx(type,color,serial) - solo contenido directo. Las restricciones FindDistance/FindVertical se aplican a la tierra; Ignore se aplica a los objetos encontrados.
- El resultado depende del contenido de los contenedores ya recibidos. No hay apertura automática ni solicitud del servidor para el inventario completo.

<a name="uo-countex-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-countex-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.CountEx(0x0EED, -1, "backpack");
UO.Print("CountEx: " + Convert.ToString(result));
```

<a name="uo-countex-1-calcular-unidades-de-oro---guión-directo"></a>
#### 1. Calcular unidades de oro - guión directo

**Parámetros y flujo de ejecución:**

- type=0x0EED, color=-1. Área - mochila; considere la diferencia de recursividad Count/CountEx.
- Un pie de 1000 dos unidades = 1000, no 1.

```csharp
var units = UO.CountEx(0x0EED, -1, "backpack");
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-countex-2-mostrar-unidades-y-número-de-objetos-por-separado-función-de-secuencia-de-comandos"></a>
#### 2. Mostrar unidades y número de objetos por separado: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- FindCount se lee inmediatamente después de Count, antes de otra búsqueda.
- Dos pilas de 50 producen 2 artículos y 100 unidades.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountEx(0x0EED, -1, "backpack");
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-countex-3-continuar-sólo-si-hay-suficiente-cantidad---clase-de-escenario"></a>
#### 3. Continuar sólo si hay suficiente cantidad - clase de escenario

**Parámetros y flujo de ejecución:**

- 100 es el umbral de unidades en este ejemplo.
- Esta es una verificación instantánea, no una reserva de artículos. Las cantidades pueden cambiar entre revisión y transferencia.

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
        var units = UO.CountEx(0x0EED, -1, "backpack");
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-countground"></a>
## UO.CountGround

[Українська](UO-Topic-search#uo-countground) · [Русский](RU-UO-Topic-search#uo-countground) · [English](EN-UO-Topic-search#uo-countground) · [Deutsch](DE-UO-Topic-search#uo-countground) · [Français](FR-UO-Topic-search#uo-countground) · [Italiano](IT-UO-Topic-search#uo-countground) · [Español](ES-UO-Topic-search#uo-countground) · [繁體中文](ZH-TW-UO-Topic-search#uo-countground) · [日本語](JA-UO-Topic-search#uo-countground) · [한국어](KO-UO-Topic-search#uo-countground)

<a name="uo-countground-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.CountGround(object? arg0);
int UO.CountGround(object? arg0, object? arg1);
```

Realiza una búsqueda y resume las unidades de los elementos encontrados.

<a name="uo-countground-parámetros"></a>
### Parámetros

- `type`: Gráfico/type de un elemento (por ejemplo, 0x0EED), no serial. -1 o 0xFFFF - cualquier type.
- `ObjType`: Gráfico/type de un elemento (por ejemplo, 0x0EED), no serial. -1 o 0xFFFF - cualquier type.
- `color` — Tono del artículo; -1 o 0xFFFF - cualquier color. En Count(type) y CountGround(type), el valor predeterminado es 1.
- `Color` — Tono del artículo; -1 o 0xFFFF - cualquier color. En Count(type) y CountGround(type), el valor predeterminado es 1.

<a name="uo-countground-valor-devuelto"></a>
### Valor devuelto

int — suma máxima(1, Cantidad) de elementos encontrados; Cada móvil agrega 1. 0 no hay coincidencias. Este es el número de unidades, no el número de pilas. FindItem, FindCount, FindFullQuantity y GetFoundItems se actualizan al mismo tiempo.

<a name="uo-countground-comportamiento"></a>
### Comportamiento

- Count, con uno o dos argumentos, busca artículos propiedad de self, incluidos equipos y bolsas anidadas. CountGround siempre busca terrenos, incluidos los móviles coincidentes, pero excluyendo a self.
- Count(type,color,serial) omite las bolsas anidadas, CountEx(type,color,serial) - solo contenido directo. Las restricciones FindDistance/FindVertical se aplican a la tierra; Ignore se aplica a los objetos encontrados.
- El resultado depende del contenido de los contenedores ya recibidos. No hay apertura automática ni solicitud del servidor para el inventario completo.

<a name="uo-countground-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-countground-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.CountGround(0x0EED, -1);
UO.Print("CountGround: " + Convert.ToString(result));
```

<a name="uo-countground-1-calcular-unidades-de-oro---guión-directo"></a>
#### 1. Calcular unidades de oro - guión directo

**Parámetros y flujo de ejecución:**

- type=0x0EED, color=-1. El área es el terreno al lado del personaje.
- Un pie de 1000 dos unidades = 1000, no 1.

```csharp
var units = UO.CountGround(0x0EED, -1);
UO.Print("Units: " + Convert.ToString(units));
```

<a name="uo-countground-2-mostrar-unidades-y-número-de-objetos-por-separado-función-de-secuencia-de-comandos"></a>
#### 2. Mostrar unidades y número de objetos por separado: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- FindCount se lee inmediatamente después de Count, antes de otra búsqueda.
- Dos pilas de 50 producen 2 artículos y 100 unidades.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var units = UO.CountGround(0x0EED, -1);
    var items = UO.FindCount();
    UO.Print(Convert.ToString(items) + " items, " + Convert.ToString(units) + " units");
    return null;
}
```

<a name="uo-countground-3-continuar-sólo-si-hay-suficiente-cantidad---clase-de-escenario"></a>
#### 3. Continuar sólo si hay suficiente cantidad - clase de escenario

**Parámetros y flujo de ejecución:**

- 100 es el umbral de unidades en este ejemplo.
- Esta es una verificación instantánea, no una reserva de artículos. Las cantidades pueden cambiar entre revisión y transferencia.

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
        var units = UO.CountGround(0x0EED, -1);
        if (Truth(units >= 100))
        {
            UO.Print("Enough units known to the client");
        }
        else
        {
            UO.Print("Not enough known units");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-deletefindlist"></a>
## UO.DeleteFindList

[Українська](UO-Topic-search#uo-deletefindlist) · [Русский](RU-UO-Topic-search#uo-deletefindlist) · [English](EN-UO-Topic-search#uo-deletefindlist) · [Deutsch](DE-UO-Topic-search#uo-deletefindlist) · [Français](FR-UO-Topic-search#uo-deletefindlist) · [Italiano](IT-UO-Topic-search#uo-deletefindlist) · [Español](ES-UO-Topic-search#uo-deletefindlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-deletefindlist) · [日本語](JA-UO-Topic-search#uo-deletefindlist) · [한국어](KO-UO-Topic-search#uo-deletefindlist)

<a name="uo-deletefindlist-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.DeleteFindList(object? arg0);
void UO.DeleteFindList(object? arg0, object? arg1);
void UO.DeleteFindList(object? arg0, object? arg1, object? arg2);
```

Elimina todas las definiciones que coinciden con la lista especificada, lista/type o lista/type/prefijo de color. Permite eliminar un tipo de elemento o un hue específico, manteniendo el resto de reglas establecidas.

<a name="uo-deletefindlist-parámetros"></a>
### Parámetros

- `list`: el nombre del conjunto de reglas, por ejemplo, "botín". Pase la cadena sin |: este carácter se utiliza como separador dentro del registro. El nombre no distingue entre mayúsculas y minúsculas. Este no es un contenedor serial ni una serie de elementos encontrados.
- `type` - Gráfico/type de un elemento o body mobile, no su serial. Normalmente int 0...65535, incluido 0x0EED; -1 o 0xFFFF significa cualquier type al buscar. Proporcione un valor por entrada. Se agregan varios tipos mediante llamadas separadas. Para eliminar, se compara el texto del campo; omitir elimina todas las entradas de nombres.
- `color` — Tono de un objeto/cuerpo, no RGB. int 0..65535; 0 - regular hue 0, -1 o 0xFFFF - cualquiera. En AddFindList, omitir color significa cualquier hue al realizar la búsqueda. Para eliminar, este es un campo literal, no un comodín: -1 solo elimina entradas con -1 almacenadas explícitamente. Omitir el color elimina todas las entradas de la lista/type independientemente de hue.

<a name="uo-deletefindlist-valor-devuelto"></a>
### Valor devuelto

void: Sin valor de retorno. No asigne la llamada a una variable y no la pruebe en true/1. Se puede inferir el estado de las definiciones UO.InfoFindList(); la búsqueda en sí se inicia por separado a través de UO.FindList().

<a name="uo-deletefindlist-comportamiento"></a>
### Comportamiento

- Las definiciones están en el estado del tiempo de ejecución del script dado. Un otro tiempo de ejecución independiente tiene su propio conjunto; cerrar la ventana IDE no borra estas reglas. Este no es un archivo de configuración ni una lista de objetos globales del juego.
- AddFindList agrega la entrada al final; las repeticiones no se eliminan. Para reaprovisionar su kit, primero llame a ClearFindList("nombre"). Cambiar las definiciones no borra FindItem/FindCount/GetFoundItems que ya se han recibido.
- El registro almacena campos de texto. El literal numérico 0x0EED se almacena como "3821", la cadena "0x0EED" se almacena como "0x0EED". La búsqueda convierte ambas opciones en un número y DeleteFindList compara el texto almacenado. Utilice el mismo formulario al agregar y eliminar.
- El nombre desconocido en FindList no es un conjunto registrado vacío: el motor intenta analizarlo como una lista de tipos numéricos. Un nombre no numérico provoca un error de conversión. Después de eliminar la última entrada, cree un nuevo conjunto antes de buscar ese nombre.
- DeleteFindList(lista,type,-1) no elimina la entrada de dos parámetros AddFindList(lista,type): no tiene un tercer campo. Todos los duplicados coincidentes se eliminan; una coincidencia inexistente no cambia nada.

<a name="uo-deletefindlist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-deletefindlist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.AddFindList("simple_loot", 0x0EED);
UO.Print("Calling UO.DeleteFindList");
UO.DeleteFindList("simple_loot");
```

<a name="uo-deletefindlist-1-excluir-todos-los-colores-del-mismo-tipo-escritura-directa"></a>
#### 1. Excluir todos los colores del mismo tipo: escritura directa

**Parámetros y flujo de ejecución:**

- Dos argumentos eliminan ambas entradas de oro: tanto hue como hue 0x0044.

```csharp
UO.ClearFindList("loot");
UO.AddFindList("loot", 0x0EED, -1);
UO.AddFindList("loot", 0x0EED, 0x0044);
UO.AddFindList("loot", 0x0F7A);
UO.DeleteFindList("loot", 0x0EED);
var found = UO.FindList("loot", "backpack");
if (Truth(found != ""))
{
    UO.AddObject("remaining_supply", found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-deletefindlist-2-eliminar-solo-uno-hue---función-de-script"></a>
#### 2. Eliminar solo uno hue - función de script

**Parámetros y flujo de ejecución:**

- Tres argumentos: colores, graphic dorado, específico hue. Todo lo que queda es hue 0. En otros conjuntos, este graphic no se elimina.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearFindList("colors");
    UO.AddFindList("colors", 0x0EED, 0);
    UO.AddFindList("colors", 0x0EED, 0x0044);
    UO.DeleteFindList("colors", 0x0EED, 0x0044);
    UO.InfoFindList();
    return null;
}
```

<a name="uo-deletefindlist-3-eliminar-todo-el-conjunto-y-crear-un-reemplazo---clase-de-script"></a>
#### 3. Eliminar todo el conjunto y crear un reemplazo - Clase de script

**Parámetros y flujo de ejecución:**

- Un argumento elimina todas las entradas antiguas. Si las reglas fueron especificadas por la línea "0x0190", elimínelas con la misma línea o elimine el conjunto por nombre.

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
        UO.AddFindList("old", 0x0190);
        UO.AddFindList("old", 0x0191);
        UO.DeleteFindList("OLD");
        UO.AddFindList("new_watch", 0x0190, -1);
        UO.AddFindList("new_watch", 0x0191, -1);
        UO.InfoFindList();
        return null;
    }
}
```

---

<a name="uo-deleteignorelist"></a>
## UO.DeleteIgnoreList

[Українська](UO-Topic-search#uo-deleteignorelist) · [Русский](RU-UO-Topic-search#uo-deleteignorelist) · [English](EN-UO-Topic-search#uo-deleteignorelist) · [Deutsch](DE-UO-Topic-search#uo-deleteignorelist) · [Français](FR-UO-Topic-search#uo-deleteignorelist) · [Italiano](IT-UO-Topic-search#uo-deleteignorelist) · [Español](ES-UO-Topic-search#uo-deleteignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-deleteignorelist) · [日本語](JA-UO-Topic-search#uo-deleteignorelist) · [한국어](KO-UO-Topic-search#uo-deleteignorelist)

<a name="uo-deleteignorelist-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.DeleteIgnoreList(object? arg0);
void UO.DeleteIgnoreList(object? arg0, object? arg1);
void UO.DeleteIgnoreList(object? arg0, object? arg1, object? arg2);
```

Elimina todo el filtro con nombre o las reglas seleccionadas dentro de él. Utilícelo cuando sea necesario volver a incluir un type o hue en particular en la búsqueda, manteniendo otras excepciones.

<a name="uo-deleteignorelist-parámetros"></a>
### Parámetros

- `list` — Nombre arbitrario no vacío, por ejemplo "loot_skip". El nombre no distingue entre mayúsculas y minúsculas. Este no es el nombre del artículo, ni el contenedor serial, ni el nombre de FindList.
- `type` - Gráfico/type de un artículo o body mobile. Por ejemplo, 0x0EED es oro, 0x0191 es un cuerpo humano femenino. Número o cadena numérica ("0x0EED", "3821"); -1/otro negativo/0xFFFF - cualquier type. No se permiten valores mayores a 65535. Para múltiples type agregue múltiples reglas. Si no se transfiere, elimine la lista completa; si se aprueba sin color, todas las reglas son exactamente esta type.
- `color` - Tono: 0 - solo sin color, 0x0044 - ejemplo de color exacto; negativo o 0xFFFF - cualquiera. No se permiten valores mayores a 65535. En Agregar, el valor predeterminado es 1. El tipo y hue dentro de una regla están conectados por una condición Y; reglas diferentes - O. Al eliminar, establece la máscara de regla exacta; -1 elimina la regla de "cualquier color" en lugar de todos los colores individuales.

<a name="uo-deleteignorelist-valor-devuelto"></a>
### Valor devuelto

void - sin valor. Úselo en una línea separada sin var resultado = y sin marcar =true. El comando cambia el filtro local; no devuelve el número de elementos y no envía nada al servidor.

<a name="uo-deleteignorelist-comportamiento"></a>
### Comportamiento

- El número 3821 y la cadena "0x0EED" representan uno type. Eliminar una regla inexistente no cambia nada. El nombre de la lista seleccionada se conserva incluso si se elimina la lista misma; se vuelve vacío.
- La lista nombrada contiene las reglas graphic/type + hue, y la Ignore normal contiene la serial específica. Son filtros diferentes: se combinan cuando la búsqueda los admite. Los objetos permanecen visibles y accesibles para dirigir UseObject/MoveItem; esto no es Hide ni prohibición de acciones.
- El nombre de la lista no distingue entre mayúsculas y minúsculas; Se eliminan los espacios de los bordes. Una lista con nombre está activa, inicialmente predeterminada. AddIgnoreList no lo selecciona automáticamente. SelectIgnoreList("") deshabilita solo el filtro con nombre.
- Las reglas se aplican a nuevas búsquedas, incluidos los elementos cargados DESPUÉS de haber sido agregados. La matriz ya recibida y el resultado anterior FindCount no se recalculan hasta una nueva búsqueda. No seleccione una lista con la regla -1,-1 a menos que desee excluir todo.
- El filtro tiene en cuenta FindType/FindTypeEx/FindTypesArrayEx, FindList, FindAtCoord, FindNotoriety, Count/CountEx y selecciones extendidas GetMobiles, GetWorldItems, UseType, WaitTarget, Attack/AttackNearest/FindMan. includeIgnored=true, cuando esté incluido, omite tanto serial como type/hue. La enumeración completa GetContent/GetEquipment, GetWorldItems() sin argumentos, y la verbal FindMobile(humano,cerca,...) no utilizan estas reglas.
- GetIgnoreList devuelve solo serial agregado explícitamente; las filas de la lista nombrada no están incluidas en esta matriz. IgnoreReset borra todo el filtro serial, IgnoreOff(serial) elimina una excepción serial; las reglas nombradas se conservan. ClearIgnoreList() sin argumentos borra ambas vistas.
- El estado pertenece al estado general de los scripts del perfil del cliente; el cambio afecta a otros scripts con este estado. La configuración se incluye en la instantánea guardada. Después de cambiar las reglas, otro script ya puede realizar una búsqueda con la instantánea tomada anteriormente; la próxima búsqueda verá la actualización.

<a name="uo-deleteignorelist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-deleteignorelist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.AddIgnoreList("simple_skip", 0x0EED);
UO.Print("Calling UO.DeleteIgnoreList");
UO.DeleteIgnoreList("simple_skip");
```

<a name="uo-deleteignorelist-1-eliminar-conjunto-completo---script-directo"></a>
#### 1. Eliminar conjunto completo - script directo

**Parámetros y flujo de ejecución:**

- Sólo se elimina lo temporal. Se conservan otras listas y Ignore(serial).

```csharp
UO.AddIgnoreList("temporary", 0x0EED);
UO.SelectIgnoreList("temporary");
UO.DeleteIgnoreList("temporary");
var gold = UO.FindType(0x0EED, -1, "ground");
```

<a name="uo-deleteignorelist-2-permitir-todos-los-colores-de-uno-type---función-de-script"></a>
#### 2. Permitir todos los colores de uno type - función de script

**Parámetros y flujo de ejecución:**

- Se han eliminado ambas reglas de la túnica, pero la regla del oro permanece. La regla general -1,type-cualquiera de otro tipo, si se agrega, no se elimina.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddIgnoreList("sort", 0x1F03, 0);
    UO.AddIgnoreList("sort", 0x1F03, 0x0044);
    UO.AddIgnoreList("sort", 0x0EED);
    UO.DeleteIgnoreList("sort", 0x1F03);
    UO.SelectIgnoreList("sort");
    return null;
}
```

<a name="uo-deleteignorelist-3-eliminar-solo-la-regla-de-color-exacto-clase-de-secuencia-de-comandos"></a>
#### 3. Eliminar solo la regla de color exacto: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- 68 = 0x0044: las formas numéricas son las mismas. Las túnicas sin teñir quedan excluidas. Si también hay una regla para este type con hue=-1, seguirá excluyendo el color 68.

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
        UO.AddIgnoreList("robes", 0x1F03, 0);
        UO.AddIgnoreList("robes", 0x1F03, 0x0044);
        UO.DeleteIgnoreList("robes", "0x1F03", 68);
        UO.SelectIgnoreList("robes");
        var robe = UO.FindType(0x1F03, 0x0044, "backpack");
        return null;
    }
}
```

---

<a name="uo-findanytype"></a>
## UO.FindAnyType

[Українська](UO-Topic-search#uo-findanytype) · [Русский](RU-UO-Topic-search#uo-findanytype) · [English](EN-UO-Topic-search#uo-findanytype) · [Deutsch](DE-UO-Topic-search#uo-findanytype) · [Français](FR-UO-Topic-search#uo-findanytype) · [Italiano](IT-UO-Topic-search#uo-findanytype) · [Español](ES-UO-Topic-search#uo-findanytype) · [繁體中文](ZH-TW-UO-Topic-search#uo-findanytype) · [日本語](JA-UO-Topic-search#uo-findanytype) · [한국어](KO-UO-Topic-search#uo-findanytype)

<a name="uo-findanytype-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.FindAnyType(object? arg0, object? arg1);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30);
int UO.FindAnyType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30, object? arg31);
```

Encuentra el mobile cargado más cercano a uno de los cuerpos graphic dados. Se utiliza para buscar un tipo específico de criatura. Este equipo no busca elementos en el cofre ni en el suelo: requieren FindType/FindList.

<a name="uo-findanytype-parámetros"></a>
### Parámetros

- `distance` — Radio horizontal en celdas inclusive: 5 permite la distancia 0..5. La distancia es máxima (abs (dx), abs (dy)), por lo que la diagonal adyacente también es 1. De forma predeterminada o si el número es negativo, se toma UO.FindDistance() en lugar de una búsqueda ilimitada. 0 sale de la misma celda X/Y. No la longitud de la ruta; Los obstáculos y los suelos no se controlan con este parámetro.
- `type`: gráfico del cuerpo mobile, no del objeto serial ni del graphic. Número 0..65534 o cadena hexadecimal, por ejemplo 0x003B. Se combinan varios valores como OR: el número 5, la cadena "5|6" o una matriz plana de números/cadenas numéricas. Puede combinar una matriz plana y argumentos individuales. El orden de los valores no establece prioridad. Se excluyen los tokens no numéricos; una máscara completamente errónea no encuentra nada. Las matrices anidadas no son números y se ignoran como elementos no válidos; No se admiten máscaras multidimensionales.
- `type2` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type3` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type4` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type5` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type6` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type7` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type8` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type9` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type10` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type11` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type12` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type13` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type14` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type15` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type16` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type17` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type18` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type19` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type20` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type21` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type22` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type23` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type24` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type25` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type26` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type27` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type28` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type29` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type30` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `type31` — Máscara adicional opcional type; mismas formas que type. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.

<a name="uo-findanytype-valor-devuelto"></a>
### Valor devuelto

int - serial del mobile seleccionado o 0 si no hay ninguno adecuado. Esto es ID, no graphic/type, el número de objetos encontrados o true/false: use if (found!= 0) {...}, not found == true. Un ID encontrado se puede pasar a UO.AddObject, UO.Attack o UO.Follow, pero cada acción del juego se llama por separado.

<a name="uo-findanytype-comportamiento"></a>
### Comportamiento

- La búsqueda sólo lee móviles ya descargados por el cliente; Se excluyen los registros destruidos y Ignore. La llamada en sí no abre el objetivo, no ataca, no va al objetivo y no solicita objetos remotos del servidor.
- La distancia es máxima geométrica (abs(dx),abs(dy)), no la longitud de la ruta. La proximidad no garantiza la ausencia de una pared ni la accesibilidad de otro piso. La condición puede cambiar al regresar.
- La vida, el sigilo y la línea de visión no se comprueban automáticamente. Si son importantes, use GetMobiles con aliveOnly/visibleOnly o sus propios controles. Tener un servidor con estado Enemigo no hace que ningún NPC sea elegible.
- No cambia FindItem, FindCount o GetFoundItems. Estos campos pueden contener los resultados de otro comando anterior: use el ID devuelto directamente.
- De 2 a 32 argumentos: distancia y a 31 máscara type. Una matriz plana le permite pasar más valores. Cada valor posterior después de type sigue siendo body/type, no hue ni notoriedad.
- No hay ningún filtro de Z, notoriedad, raza de jugador o clase de vestimenta para este comando. Self NO está excluido: si tu propio graphic está incluido en la máscara y self no está en Ignore, puedes obtener tu serial a una distancia de 0.
- Selecciona el más cercano; La misma distancia está permitida por un serial más pequeño. -1/any/0xFFFF/máscara vacía sin tipos concretos da 0: el comando requiere al menos un type explícito. Se ignoran los comodines type casi específicos.

<a name="uo-findanytype-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-findanytype-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.FindAnyType(10, 0x003B);
UO.Print("FindAnyType: " + Convert.ToString(result));
```

<a name="uo-findanytype-1-guarde-la-criatura-más-cercana-del-tipo-deseado-guión-directo"></a>
#### 1. Guarde la criatura más cercana del tipo deseado: guión directo

**Parámetros y flujo de ejecución:**

- 0x003B - body, no ID. Criatura devuelta: ID del mobile específico encontrado. El equipo no comprueba Z, salud ni agresividad.

```csharp
var creature = UO.FindAnyType(10, 0x003B);
if (Truth(creature != 0))
{
    UO.AddObject("creature", creature);
    UO.Print("Distance: " + Convert.ToString(UO.GetDistance(creature)));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findanytype-2-matriz-de-vistas-y-vista-adicional-función-de-secuencia-de-comandos"></a>
#### 2. Matriz de vistas y vista adicional: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se combinan cuerpos y 0x000C separados. Si se encuentra self, este ejemplo simplemente omitirá la acción; No está buscando al próximo candidato. Para excluir self en la consulta misma, utilice el filtro correspondiente GetMobiles.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] bodies = new dynamic[checked((int)(0) + 1)];
    bodies[0] = 0x003B;
    var creature = UO.FindAnyType(18, bodies, 0x000C);
    if (Truth(creature != 0) && Truth(creature != Asc(UO.GetSerial("self"), 0)))
    {
        UO.AddObject("observed_creature", creature);
    }

    return null;
}

int Asc(object? value, int fallback = 0)
{
    string text = Convert.ToString(value) ?? "";
    if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
        return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
    return int.TryParse(text, out int number) ? number : fallback;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findanytype-3-distancia-de-retorno-a-la-vista-deseada-más-cercana-clase-de-script"></a>
#### 3. Distancia de retorno a la vista deseada más cercana: clase de script

**Parámetros y flujo de ejecución:**

- body - graphic, radio - límite de búsqueda X/Y. El ayudante devuelve la distancia o su propio código -1; UO.FindAnyType mismo devuelve serial o 0.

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
        var distance = DistanceToBody(0x003B, 8);
        if (Truth(distance >= 0) && Truth(distance <= 3))
        {
            UO.Print("Creature is within three cells");
        }

        return null;
    }

    dynamic DistanceToBody(dynamic body, dynamic radius)
    {
        var found = UO.FindAnyType(radius, body);
        if (Truth(found == 0))
        {
            return -1;
        }

        return UO.GetDistance(found);
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findatcoord"></a>
## UO.FindAtCoord

[Українська](UO-Topic-search#uo-findatcoord) · [Русский](RU-UO-Topic-search#uo-findatcoord) · [English](EN-UO-Topic-search#uo-findatcoord) · [Deutsch](DE-UO-Topic-search#uo-findatcoord) · [Français](FR-UO-Topic-search#uo-findatcoord) · [Italiano](IT-UO-Topic-search#uo-findatcoord) · [Español](ES-UO-Topic-search#uo-findatcoord) · [繁體中文](ZH-TW-UO-Topic-search#uo-findatcoord) · [日本語](JA-UO-Topic-search#uo-findatcoord) · [한국어](KO-UO-Topic-search#uo-findatcoord)

<a name="uo-findatcoord-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.FindAtCoord(object? arg0, object? arg1);
```

Busca objetos del mundo cargados en un mosaico X/Y exacto del mapa actual.

<a name="uo-findatcoord-parámetros"></a>
### Parámetros

- `X` — coordenada mundial horizontal, int 0...65535. Obligatorio; Estos no son píxeles de ventana contenedora.
- `Y` es la coordenada mundial vertical, int 0...65535. Requerido. No hay opciones adicionales para Z, mapa, type o radio.

<a name="uo-findatcoord-valor-devuelto"></a>
### Valor devuelto

int - serial el primer elemento coincidente en la lista de resultados de ese cliente. 0: no hay coincidencias, carácter faltante/eliminado o coordenadas fuera de 0...65535. Este es el ID del objeto, no el type, cantidad o bool. Se guardan todos los bits 32; marque != 0, no == true y no > 0. El mismo ID se escribe en FindItem().

<a name="uo-findatcoord-comportamiento"></a>
### Comportamiento

- Comprueba los elementos no eliminados en el terreno y en el móvil, incluido el propio personaje en esta celda. Se excluyen los contenidos de contenedores y artículos desgastados: sus X/Y no pueden considerarse coordenadas mundiales. Las series están excluidas de la lista Ignore.
- Todas las alturas Z en X/Y dado son adecuadas. FindDistance y FindVertical no limitan esta búsqueda a la celda exacta. Sólo son visibles los objetos cargados del mundo actual; Los mapas horizontales, estáticos y otros no se cargan. Los paquetes no se envían, el destino no se abre, los elementos no se mueven.
- Cada llamada borra primero la búsqueda anterior. FindCount() cuenta objetos, FindFullQuantity() suma unidades en pilas (Mobile agrega uno), GetFoundItems() devuelve las encontradas serial. Primero se busca el artículo y luego el móvil; dentro de las colecciones, se aplica el orden de enumeración actual. Guarde la lista para la próxima búsqueda que reemplace los resultados.
- El orden de selección y los filtros anteriores describen la implementación de este cliente.

<a name="uo-findatcoord-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-findatcoord-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.FindAtCoord(1445, 1690);
UO.Print("FindAtCoord: " + Convert.ToString(result));
```

<a name="uo-findatcoord-1-consigue-uno-id---guión-directo"></a>
#### 1. Consigue uno ID - guión directo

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

<a name="uo-findatcoord-2-ver-todos-los-objetos-en-un-cuadrado-de-carácter---función-de-script"></a>
#### 2. Ver todos los objetos en un cuadrado de carácter - función de script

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

<a name="uo-findatcoord-3-función-completa-countgraphicat---clase-de-script"></a>
#### 3. Función completa CountGraphicAt - clase de script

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

---

<a name="uo-findbynotoriety"></a>
## UO.FindByNotoriety

[Українська](UO-Topic-search#uo-findbynotoriety) · [Русский](RU-UO-Topic-search#uo-findbynotoriety) · [English](EN-UO-Topic-search#uo-findbynotoriety) · [Deutsch](DE-UO-Topic-search#uo-findbynotoriety) · [Français](FR-UO-Topic-search#uo-findbynotoriety) · [Italiano](IT-UO-Topic-search#uo-findbynotoriety) · [Español](ES-UO-Topic-search#uo-findbynotoriety) · [繁體中文](ZH-TW-UO-Topic-search#uo-findbynotoriety) · [日本語](JA-UO-Topic-search#uo-findbynotoriety) · [한국어](KO-UO-Topic-search#uo-findbynotoriety)

<a name="uo-findbynotoriety-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.FindByNotoriety(object? arg0, object? arg1);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30);
int UO.FindByNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13, object? arg14, object? arg15, object? arg16, object? arg17, object? arg18, object? arg19, object? arg20, object? arg21, object? arg22, object? arg23, object? arg24, object? arg25, object? arg26, object? arg27, object? arg28, object? arg29, object? arg30, object? arg31);
```

Encuentra el otro personaje más cercano/NPC con uno de los estados de notoriedad especificados. Útil cuando primero necesitas seleccionar un enemigo, aliado u objetivo observado, y solo entonces decidir por separado si atacarlo o seguirlo.

<a name="uo-findbynotoriety-parámetros"></a>
### Parámetros

- `distance` — Radio horizontal en celdas inclusive: 5 permite la distancia 0..5. La distancia es máxima (abs (dx), abs (dy)), por lo que la diagonal adyacente también es 1. De forma predeterminada o si el número es negativo, se toma UO.FindDistance() en lugar de una búsqueda ilimitada. 0 sale de la misma celda X/Y. No la longitud de la ruta; Los obstáculos y los suelos no se controlan con este parámetro.
- `notoriety` — Estado de relación con el personaje recibido del servidor: 0 — desconocido, 1 — Inocente, 2 — Aliado, 3 — Gris, 4 — Criminal, 5 — Enemigo, 6 — Asesino, 7 - Invulnerable. El número significa un estado; "5|6" o una serie de números: cualquiera de los anteriores. No es el color de la ropa ni la clase. Un número negativo (normalmente -1), 0xFFFF, "cualquiera", una cadena vacía o una matriz vacía desactivan este filtro por separado. Una cadena no válida sin números válidos no encuentra a nadie. El orden de los estados no establece prioridad. El filtro 5 selecciona Enemigo en lugar de seleccionar automáticamente cualquier NPC/monstruo; los valores reales dependen del servidor. Se combinan varios valores como OR: el número 5, la cadena "5|6" o una matriz plana de números/cadenas numéricas. Puede combinar una matriz plana y argumentos individuales. El orden de valores no da prioridad. Se excluyen los tokens no numéricos; una máscara completamente errónea no encuentra nada. Las matrices anidadas no son números y se ignoran como elementos no válidos; No se admiten máscaras multidimensionales.
- `notoriety2` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety3` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety4` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety5` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety6` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety7` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety8` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety9` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety10` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety11` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety12` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety13` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety14` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety15` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety16` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety17` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety18` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety19` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety20` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety21` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety22` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety23` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety24` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety25` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety26` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety27` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety28` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety29` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety30` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.
- `notoriety31` - Máscara de notoriedad adicional opcional; las mismas formas que la notoriedad. Combina con los anteriores mediante OR, no establece un radio separado, hue, Z ni prioridad.

<a name="uo-findbynotoriety-valor-devuelto"></a>
### Valor devuelto

int - serial del mobile seleccionado o 0 si no hay ninguno adecuado. Esto es ID, no graphic/type, el número de objetos encontrados o true/false: use if (found!= 0) {...}, not found == true. Un ID encontrado se puede pasar a UO.AddObject, UO.Attack o UO.Follow, pero cada acción del juego se llama por separado.

<a name="uo-findbynotoriety-comportamiento"></a>
### Comportamiento

- La búsqueda sólo lee móviles ya descargados por el cliente; Se excluyen los registros destruidos y Ignore. La llamada en sí no abre el objetivo, no ataca, no va al objetivo y no solicita objetos remotos del servidor.
- La distancia es máxima geométrica (abs(dx),abs(dy)), no la longitud de la ruta. La proximidad no garantiza la ausencia de una pared ni la accesibilidad de otro piso. La condición puede cambiar al regresar.
- La vida, el sigilo y la línea de visión no se comprueban automáticamente. Si son importantes, use GetMobiles con aliveOnly/visibleOnly o sus propios controles. Tener un servidor con estado Enemigo no hace que ningún NPC sea elegible.
- No cambia FindItem, FindCount o GetFoundItems. Estos campos pueden contener los resultados de otro comando anterior: use el ID devuelto directamente.
- Al menos dos argumentos: distancia, notoriedad. Máximo 32: radio y hasta máscara 31. Para obtener más valores, pase la matriz plana como un argumento. Eliminando filtro: -1/any/0xFFFF/cadena vacía o matriz vacía por separado. Si los códigos específicos aparecen uno al lado del otro, conservan la restricción.
- Excluye self. Cumple con UO.FindVertical() como límite de la diferencia Z; no hay ningún parámetro maxZ en este comando. Siempre elige el más cercano, en caso de igualdad, el más pequeño serial. El argumento después de la notoriedad sigue siendo notoriedad, no más cercano y no body.

<a name="uo-findbynotoriety-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-findbynotoriety-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.FindByNotoriety(12, "5|6");
UO.Print("FindByNotoriety: " + Convert.ToString(result));
```

<a name="uo-findbynotoriety-1-seleccione-el-objetivo-más-cercano-y-guarde-su-nombre---script-directo"></a>
#### 1. Seleccione el objetivo más cercano y guarde su nombre - script directo

**Parámetros y flujo de ejecución:**

- El oponente salvado se puede utilizar más tarde; este ejemplo no ataca. El FindVertical actual también se aplica incluso si el objetivo está cerca en X/Y.

```csharp
var found = UO.FindByNotoriety(12, "5|6");
if (Truth(found != 0))
{
    UO.AddObject("opponent", found);
    UO.Print("Selected: " + UO.GetName(found));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findbynotoriety-2-lista-de-estados-de-una-matriz-más-código-separado-función-de-script"></a>
#### 2. Lista de estados de una matriz más código separado: función de script

**Parámetros y flujo de ejecución:**

- permitido contiene Enemigo, un 6 separado agrega Asesino. Los estados se combinan en lugar de ordenarse por prioridad. El ejemplo solicita un ataque a uno encontrado vivo mobile; Las reglas del servidor determinan lo que es aceptable.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] allowed = new dynamic[checked((int)(0) + 1)];
    allowed[0] = 5;
    var found = UO.FindByNotoriety(8, allowed, 6);
    if (Truth(found != 0) && !(Truth(UO.IsDead(found))))
    {
        UO.Attack(found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findbynotoriety-3-función-de-búsqueda-completa-de-alturas-iguales-clase-de-script"></a>
#### 3. Función de búsqueda completa de alturas iguales: clase de script

**Parámetros y flujo de ejecución:**

- radio: radio X/Y en celdas. FindVertical(0) requiere la misma Z; Esta no es una inspección de pisos o paredes. La función devuelve ID/0 y finalmente guarda la configuración para otras partes del script.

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
        var found = FindOpponentAtSameLevel(10);
        if (Truth(found != 0))
        {
            UO.AddObject("same_level", found);
        }

        return null;
    }

    dynamic FindOpponentAtSameLevel(dynamic radius)
    {
        var previous = UO.FindVertical();
        try
        {
            UO.FindVertical(0);
            return UO.FindByNotoriety(radius, "5|6");
        }
        finally
        {
            UO.FindVertical(previous);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findcount"></a>
## UO.FindCount

[Українська](UO-Topic-search#uo-findcount) · [Русский](RU-UO-Topic-search#uo-findcount) · [English](EN-UO-Topic-search#uo-findcount) · [Deutsch](DE-UO-Topic-search#uo-findcount) · [Français](FR-UO-Topic-search#uo-findcount) · [Italiano](IT-UO-Topic-search#uo-findcount) · [Español](ES-UO-Topic-search#uo-findcount) · [繁體中文](ZH-TW-UO-Topic-search#uo-findcount) · [日本語](JA-UO-Topic-search#uo-findcount) · [한국어](KO-UO-Topic-search#uo-findcount)

<a name="uo-findcount-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.FindCount();
int UO.FindCount(object? arg0);
```

Lee el número de unos en la pila especificada si se pasa ID. La forma sin argumentos conserva un significado separado: el número de objetos de la última búsqueda.

<a name="uo-findcount-parámetros"></a>
### Parámetros

- `id` — Serie/ID de un objeto específico: int, cadena decimal/hexadecimal o alias de conjunto self, backpack, lasttarget, lastobject o nombre AddObject. Esto no es graphic/type. Argumento opcional. Cuando se pasa ID, se lee la cantidad actual de este artículo en particular. El alias finditem selecciona explícitamente el primer resultado de la búsqueda. Sin argumento, se devuelve el número de objetos encontrados.

<a name="uo-findcount-valor-devuelto"></a>
### Valor devuelto

int: FindCount(id) — número de unidades en la pila especificada (Cantidad); un elemento único normal da 1, un elemento desconocido/eliminado, un alias erróneo o un móvil da 0. FindCount() sin ID es el número de objetos en la última búsqueda: una pila se considera un objeto independientemente de la Cantidad. Por ejemplo, tres pilas de 20, 50 y 100: FindCount()=3, FindCount(ID de la segunda pila)=50, FindFullQuantity()=170.

<a name="uo-findcount-comportamiento"></a>
### Comportamiento

- FindCount(id) equivale a leer GetQuantity(id), no activa una búsqueda y no modifica FindItem/FindCount()/FindFullQuantity/GetFoundItems.
- ID significa serial de un artículo en particular, no type. El cambio en la cantidad se refleja la próxima vez que se llame a FindCount(id). La cantidad del artículo eliminado es 0; no busca automáticamente otra pila.
- Se conserva la compatibilidad original sin argumentos: FindCount() cuenta objetos. FindQuantity() lee una pila encontrada, FindFullQuantity() suma las unidades de la última búsqueda.
- Los datos pertenecen a la última búsqueda normal de este script. FindType con argumentos 1–5, FindTypeEx, Count/CountEx/CountGround reemplaza los resultados. No se requieren comandos avanzados de caracteres filtrados para cambiar esta instantánea.
- Una nueva búsqueda sin coincidencias borra FindItem, FindCount y FindFullQuantity y borra GetFoundItems. La lectura de un resultado por sí sola no desencadena una nueva búsqueda.

<a name="uo-findcount-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-findcount-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
UO.FindType(0x0EED, -1, "backpack");
var result = UO.FindCount();
UO.Print("FindCount: " + Convert.ToString(result));
```

<a name="uo-findcount-1-cantidad-en-una-pila-específica-por-id---script-directo"></a>
#### 1. Cantidad en una pila específica por ID - script directo

**Parámetros y flujo de ejecución:**

- id=0x40001234 es un ejemplo de una pila serial. Reemplace el ID del artículo con el suyo.
- Una pila de unidades 50 devolverá 50; artículo único - 1; desconocido ID - 0.

```csharp
var amount = UO.FindCount("0x40001234");
UO.Print("Units: " + Convert.ToString(amount));
```

<a name="uo-findcount-2-encuentre-un-artículo-y-lea-su-cantidad---función-de-script"></a>
#### 2. Encuentre un artículo y lea su cantidad - función de script

**Parámetros y flujo de ejecución:**

- FindType recibe type oro 0x0EED, cualquier hue=-1, área backpack y devuelve serial.
- El artículo serial devuelto se pasa a FindCount. type 0x0EED en sí no se puede transferir aquí.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var units = UO.FindCount(item);
        UO.Print(Convert.ToString(units));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findcount-3-la-cantidad-en-el-último-objetivo-y-en-el-nombre-guardado-es-la-clase-de-escenario"></a>
#### 3. La cantidad en el último objetivo y en el nombre guardado es la clase de escenario.

**Parámetros y flujo de ejecución:**

- lasttarget debe indicar un objeto. AddObject almacena este serial bajo el nombre selected_stack.
- FindCount resuelve el nombre en ID y lee el Monto. Si se selecciona un personaje objetivo, se devuelve 0.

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
        var item = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(item)))
        {
            UO.AddObject("selected_stack", item);
            UO.Print(Convert.ToString(UO.FindCount("selected_stack")));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findcount-4-medir-los-resultados-de-búsqueda-de-oro-script-directo"></a>
#### 4. Medir los resultados de búsqueda de oro: script directo

**Parámetros y flujo de ejecución:**

- type=0x0EED – oro; color=-1 - cualquier hue; backpack - solo el contenido directo de la mochila en este formulario FindType.
- int: número de elementos/caracteres encontrados, 0 sin coincidencias. Una pila de unidades 1000 cuenta como un objeto. Esta no es una suma de unidades; requiere FindFullQuantity.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindCount();
UO.Print(Convert.ToString(value));
```

<a name="uo-findcount-5-comparar-artículos-y-unidades-función-de-secuencia-de-comandos"></a>
#### 5. Comparar artículos y unidades: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Las cuatro lecturas pertenecen a una búsqueda hasta que se llama a otra búsqueda en el medio.
- Por ejemplo, dos pilas de 50: Artículos=2, Primera pila=50, Todas las unidades=100; El primero ID contiene el ID único de una pila.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findcount-6-guardar-resultado-hasta-la-próxima-búsqueda---clase-de-script"></a>
#### 6. Guardar resultado hasta la próxima búsqueda - clase de script

**Parámetros y flujo de ejecución:**

- El primer type es oro, el segundo 0x0F7A es un tipo de reactivo independiente. El nuevo equipo cambia el panorama general.
- guardado sigue siendo el número de la primera búsqueda. La segunda lectura se aplica al reactivo incluso si no hay coincidencia.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindCount();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindCount()));
        return null;
    }
}
```

---

<a name="uo-finddistance"></a>
## UO.FindDistance

[Українська](UO-Topic-search#uo-finddistance) · [Русский](RU-UO-Topic-search#uo-finddistance) · [English](EN-UO-Topic-search#uo-finddistance) · [Deutsch](DE-UO-Topic-search#uo-finddistance) · [Français](FR-UO-Topic-search#uo-finddistance) · [Italiano](IT-UO-Topic-search#uo-finddistance) · [Español](ES-UO-Topic-search#uo-finddistance) · [繁體中文](ZH-TW-UO-Topic-search#uo-finddistance) · [日本語](JA-UO-Topic-search#uo-finddistance) · [한국어](KO-UO-Topic-search#uo-finddistance)

<a name="uo-finddistance-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.FindDistance();
void UO.FindDistance(object? arg0);
```

Lee o modifica el radio de búsqueda horizontal predeterminado.

<a name="uo-finddistance-parámetros"></a>
### Parámetros

- `value` - Opcional int. Sin argumento - lectura; valor - configuración. El valor está limitado al rango 0..255; el negativo se convierte en 0 en lugar de sin límite. En el nuevo tiempo de ejecución: 18; el estado restaurado puede contener un valor diferente. El número fraccionario se trunca a cero; Las cadenas numéricas double/0x también son aceptables. Utilice int para evitar la conversión implícita.

<a name="uo-finddistance-valor-devuelto"></a>
### Valor devuelto

Sin argumentos: int es el límite actual (distancia en celdas), no encontrado ID, número de objetos o bool. 0 significa límite cero, no falla. Con valor: void - sin valor; esta no es true/false ni la configuración anterior. Una vez instalado, lea FindDistance() para averiguar el valor almacenado.

<a name="uo-finddistance-comportamiento"></a>
### Comportamiento

- Distancia: max(abs(dx), abs(dy)) desde el punto de referencia actual del rango del cliente; un cuadrado diagonal cuenta como uno. La frontera está encendida. Para 0 solo son adecuados los objetos en el mismo X/Y. Para mover Mobile, la distancia tiene en cuenta la posición final de la cola de pasos.
- La configuración se almacena en el tiempo de ejecución del script actual; sus procedimientos utilizan un solo valor. Los tiempos de ejecución independientes tienen configuraciones separadas. La lectura y la escritura no activan una búsqueda, no borran FindItem/FindCount/GetFoundItems, envían un paquete, mueven un carácter ni cargan objetos distantes.
- FindTypeEx y FindTypesArrayEx utilizan estos límites cuando buscan en el suelo, pero no dentro del contenedor. Los filtros restantes son type, hue, Ignore y la presencia de un objeto cargado. FindAtCoord ignora ambos límites. En comandos extendidos, la distancia explícita/maxZ puede anular la configuración; -1 en dichos parámetros significa tomar la configuración, en lugar de establecer la configuración en sí en -1. FindList también filtra Z cuando busca contenedores; la excepción de contenedor especificada no se aplica a él.
- Antes de buscar temporalmente, guarde el valor y restáurelo en Finalmente. La instalación no se cancela automáticamente. Finalmente funciona con finalización normal y se detecta un error de script; La parada de emergencia no se puede utilizar como mecanismo de limpieza.

<a name="uo-finddistance-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-finddistance-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.FindDistance();
UO.Print("FindDistance: " + Convert.ToString(result));
```

<a name="uo-finddistance-1-lectura-configuración-y-límite-de-rango-secuencia-de-comandos-directa"></a>
#### 1. Lectura, configuración y límite de rango: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- anterior guarda la configuración actual. value:=5 establece el límite normal; 1000 muestra el límite de 255. Print lee el resultado como una llamada separada sin argumento. Finalmente restaura lo anterior.

```csharp
var previous = UO.FindDistance();
try
{
    UO.FindDistance(5);
    UO.Print(Convert.ToString(UO.FindDistance()));
    UO.FindDistance(1000);
    UO.Print(Convert.ToString(UO.FindDistance()));
}
finally
{
    UO.FindDistance(previous);
}
```

<a name="uo-finddistance-2-búsqueda-temporal-en-el-terreno-función-de-secuencia-de-comandos"></a>
#### 2. Búsqueda temporal en el terreno: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- anterior guarda la configuración del código de llamada. 5 cambia solo FindDistance; el segundo límite sigue siendo el mismo. 0x0EED - gráficos dorados, -1 - cualquiera hue, Container=-1 - mundo, false - sin recursividad de contenedor. identificación - uno serial; != 0 comprueba la disponibilidad. FindCount cuenta objetos/pilas enteras. Finalmente restaura la configuración, no la lista de resultados.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(5);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-finddistance-3-función-completa-countgroundinrange---clase-de-script"></a>
#### 3. Función completa CountGroundInRange - clase de script

**Parámetros y flujo de ejecución:**

- CountGroundInRange(graphic, radio, altura) almacena ambos límites, establece radio=5 y altura=10, busca graphic=0x0EED y devuelve FindCount(). Una pila se considera un objeto. La función completa se proporciona después de Main. Finalmente restablece ambos límites incluso al salir por retorno; el resultado de la búsqueda permanece disponible.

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

---

<a name="uo-findfullquantity"></a>
## UO.FindFullQuantity

[Українська](UO-Topic-search#uo-findfullquantity) · [Русский](RU-UO-Topic-search#uo-findfullquantity) · [English](EN-UO-Topic-search#uo-findfullquantity) · [Deutsch](DE-UO-Topic-search#uo-findfullquantity) · [Français](FR-UO-Topic-search#uo-findfullquantity) · [Italiano](IT-UO-Topic-search#uo-findfullquantity) · [Español](ES-UO-Topic-search#uo-findfullquantity) · [繁體中文](ZH-TW-UO-Topic-search#uo-findfullquantity) · [日本語](JA-UO-Topic-search#uo-findfullquantity) · [한국어](KO-UO-Topic-search#uo-findfullquantity)

<a name="uo-findfullquantity-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.FindFullQuantity();
```

Lee el número total de unidades en la última instantánea de búsqueda.

<a name="uo-findfullquantity-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-findfullquantity-valor-devuelto"></a>
### Valor devuelto

int — suma máxima(1, Cantidad) de elementos encontrados; Cada carácter encontrado agrega 1. 0 no hay coincidencias. Dos pilas de 50 producen 100 y FindCount producen 2. Esta es una instantánea del momento de la búsqueda, no una cantidad actualizada constantemente.

<a name="uo-findfullquantity-comportamiento"></a>
### Comportamiento

- Los datos pertenecen a la última búsqueda normal de este script. FindType con argumentos 1–5, FindTypeEx, Count/CountEx/CountGround reemplaza los resultados. No se requieren comandos avanzados de caracteres filtrados para cambiar esta instantánea.
- Una nueva búsqueda sin coincidencias borra FindItem, FindCount y FindFullQuantity y borra GetFoundItems. La lectura de un resultado por sí sola no desencadena una nueva búsqueda.

<a name="uo-findfullquantity-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-findfullquantity-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindFullQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findfullquantity-1-medir-los-resultados-de-búsqueda-de-oro-script-directo"></a>
#### 1. Medir los resultados de búsqueda de oro: script directo

**Parámetros y flujo de ejecución:**

- type=0x0EED – oro; color=-1 - cualquier hue; backpack - solo el contenido directo de la mochila en este formulario FindType.
- int — suma máxima(1, Cantidad) de elementos encontrados; Cada carácter encontrado agrega 1. 0 no hay coincidencias. Dos pilas de 50 producen 100 y FindCount producen 2. Esta es una instantánea del momento de la búsqueda, no una cantidad actualizada constantemente.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindFullQuantity();
UO.Print(Convert.ToString(value));
```

<a name="uo-findfullquantity-2-comparar-artículos-y-unidades-función-de-secuencia-de-comandos"></a>
#### 2. Comparar artículos y unidades: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Las cuatro lecturas pertenecen a una búsqueda hasta que se llama a otra búsqueda en el medio.
- Por ejemplo, dos pilas de 50: Artículos=2, Primera pila=50, Todas las unidades=100; El primero ID contiene el ID único de una pila.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findfullquantity-3-guardar-resultado-hasta-la-próxima-búsqueda---clase-de-script"></a>
#### 3. Guardar resultado hasta la próxima búsqueda - clase de script

**Parámetros y flujo de ejecución:**

- El primer type es oro, el segundo 0x0F7A es un tipo de reactivo independiente. El nuevo equipo cambia el panorama general.
- guardado sigue siendo el número de la primera búsqueda. La segunda lectura se aplica al reactivo incluso si no hay coincidencia.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindFullQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindFullQuantity()));
        return null;
    }
}
```

---

<a name="uo-finditem"></a>
## UO.FindItem

[Українська](UO-Topic-search#uo-finditem) · [Русский](RU-UO-Topic-search#uo-finditem) · [English](EN-UO-Topic-search#uo-finditem) · [Deutsch](DE-UO-Topic-search#uo-finditem) · [Français](FR-UO-Topic-search#uo-finditem) · [Italiano](IT-UO-Topic-search#uo-finditem) · [Español](ES-UO-Topic-search#uo-finditem) · [繁體中文](ZH-TW-UO-Topic-search#uo-finditem) · [日本語](JA-UO-Topic-search#uo-finditem) · [한국어](KO-UO-Topic-search#uo-finditem)

<a name="uo-finditem-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.FindItem();
```

Lee el serial del primer resultado de la última búsqueda regular.

<a name="uo-finditem-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-finditem-valor-devuelto"></a>
### Valor devuelto

int - serial/ID del primer objeto encontrado, 0 si no hay resultado. Esto es numérico serial, mientras que FindType devuelve una cadena hexadecimal o una cadena vacía. No devuelve type.

<a name="uo-finditem-comportamiento"></a>
### Comportamiento

- Los datos pertenecen a la última búsqueda normal de este script. FindType con argumentos 1–5, FindTypeEx, Count/CountEx/CountGround reemplaza los resultados. No se requieren comandos avanzados de caracteres filtrados para cambiar esta instantánea.
- Una nueva búsqueda sin coincidencias borra FindItem, FindCount y FindFullQuantity y borra GetFoundItems. La lectura de un resultado por sí sola no desencadena una nueva búsqueda.

<a name="uo-finditem-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-finditem-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindItem();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-finditem-1-medir-los-resultados-de-búsqueda-de-oro-script-directo"></a>
#### 1. Medir los resultados de búsqueda de oro: script directo

**Parámetros y flujo de ejecución:**

- type=0x0EED – oro; color=-1 - cualquier hue; backpack - solo el contenido directo de la mochila en este formulario FindType.
- int - serial/ID del primer objeto encontrado, 0 si no hay resultado. Esto es numérico serial, mientras que FindType devuelve una cadena hexadecimal o una cadena vacía. No devuelve type.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindItem();
UO.Print(Convert.ToString(value));
```

<a name="uo-finditem-2-comparar-artículos-y-unidades-función-de-secuencia-de-comandos"></a>
#### 2. Comparar artículos y unidades: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Las cuatro lecturas pertenecen a una búsqueda hasta que se llama a otra búsqueda en el medio.
- Por ejemplo, dos pilas de 50: Artículos=2, Primera pila=50, Todas las unidades=100; El primero ID contiene el ID único de una pila.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-finditem-3-guardar-resultado-hasta-la-próxima-búsqueda---clase-de-script"></a>
#### 3. Guardar resultado hasta la próxima búsqueda - clase de script

**Parámetros y flujo de ejecución:**

- El primer type es oro, el segundo 0x0F7A es un tipo de reactivo independiente. El nuevo equipo cambia el panorama general.
- guardado sigue siendo el número de la primera búsqueda. La segunda lectura se aplica al reactivo incluso si no hay coincidencia.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindItem();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindItem()));
        return null;
    }
}
```

---

<a name="uo-findlist"></a>
## UO.FindList

[Українська](UO-Topic-search#uo-findlist) · [Русский](RU-UO-Topic-search#uo-findlist) · [English](EN-UO-Topic-search#uo-findlist) · [Deutsch](DE-UO-Topic-search#uo-findlist) · [Français](FR-UO-Topic-search#uo-findlist) · [Italiano](IT-UO-Topic-search#uo-findlist) · [Español](ES-UO-Topic-search#uo-findlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-findlist) · [日本語](JA-UO-Topic-search#uo-findlist) · [한국어](KO-UO-Topic-search#uo-findlist)

<a name="uo-findlist-firmas-de-c"></a>
### Firmas de C#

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

<a name="uo-findlist-parámetros"></a>
### Parámetros

- `list` — Nombre del conjunto no vacío AddFindList; o una matriz plana de números type; o una cadena de tipos delimitados por |, coma, punto y coma o espacio, como "0x0EED|0x0F7A". Los tipos de matriz/cadena utilizan cualquier hue. No se admiten pares [type,hue] dentro de una matriz; para hue, cree un conjunto con nombre. El orden de las entradas determina la prioridad. Gráfico/type del artículo ya sea body mobile en lugar de su serial. Normalmente int 0..65535, incluido 0x0EED; -1 o 0xFFFF significa cualquier type al buscar. Proporcione un valor por entrada. Se agregan varios tipos mediante llamadas separadas.
- `container` — Predeterminado -1: elementos cuyo contenedor raíz es un carácter (incluidas bolsas y equipos anidados). "my" = -1. ground, "ground", UO.Ground(), numérico 0 o 1 seleccionan el mundo: elementos en el suelo y móviles, excepto self. "backpack" o serial del contenedor >1 busca solo contenido directo, sin recursividad. El alias del objeto se resuelve en serial; un alias incorrecto puede dar 0, así que verifíquelo con GetSerial de antemano.
- `distance` — Radio no negativo de celdas por max(abs(dx),abs(dy)); diagonal - una celda. Válido para búsqueda ground; el contenido directo del contenedor no está limitado por la distancia. Por defecto y con argumento negativo se toma UO.FindDistance(). 0 - lo mismo X/Y.
- `notoriety` — Predeterminado - 1, cualquier código. Un solo número, la cadena "5|6" o una matriz plana de números especifica los códigos de móviles permitidos; Con este filtro, los artículos quedan excluidos. Códigos: 0 desconocido, 1 inocente, 2 aliado, 3 gris, 4 criminal, 5 enemigo, 6 asesino, 7 invulnerable; el significado de la relación lo determina el servidor. Una máscara vacía /cualquiera/-1 sin códigos específicos no es restrictiva. Al mezclar comodines y códigos, los códigos específicos siguen siendo una limitación. Los tokens no numéricos se ignoran junto a los válidos; una máscara de sólo tokens erróneos no encuentra nada.
- `nearest` — Predeterminado false. false/0: enumera la prioridad de entrada primero, luego baja la prioridad serial. true/1: Distancia primero, luego prioridad de grabación, luego serial. Esta es una orden, no un filtro adicional.
- `maxZ` — Diferencia absoluta aceptable entre Z y el carácter, inclusive. El argumento predeterminado o negativo es UO.FindVertical(); 0 permite sólo la misma Z. Para un contenedor serial explícito >1 se toma la Z del contenedor cargado (si no hay ninguno, Z de la cosa); para otros modos: candidato Z. Las coordenadas de una cosa en gump no son la altura del mundo.
- `includeIgnored`: de forma predeterminada, false: serial de Ignore de este tiempo de ejecución están excluidos. true/1 solo los incluye en esta búsqueda y no borra Ignore.

<a name="uo-findlist-valor-devuelto"></a>
### Valor devuelto

string: hexadecimal-serial del primer resultado (por ejemplo "0x40000011") o la cadena vacía "" si no hay coincidencias. Esto es ID, no type, cantidad y no bool: verifique el resultado != "", no el resultado == true. Con una consulta normal no vacía, FindItem almacena el mismo número ID, FindCount() - el número de objetos distintos, GetFoundItems() - una matriz de sus serial numéricos.

<a name="uo-findlist-comportamiento"></a>
### Comportamiento

- 1 a 7 argumentos posicionales; Solo puedes saltarte la cola. Para especificar maxZ, pase los argumentos anteriores explícitamente. La búsqueda es sincrónica según el estado de carga local: no abre el contenedor, no carga contenido, no verifica la línea de visión/disponibilidad y no ataca.
- Cada objeto se incluye una vez, incluso si cumple varias reglas. Su prioridad es la primera entrada coincidente. El nombre desconocido intenta analizarse como una cadena de tipo; ilegible type/hue provoca un error de conversión.
- Una consulta no vacía borra el FindItem/FindCount/GetFoundItems anterior antes de la selección; ninguna coincidencia deja resultados vacíos. Excepción: una matriz vacía o una lista de cadenas vacías devuelve "" ANTES de buscar y mantiene los resultados anteriores. No cuente FindCount como un nuevo resultado después de dicha decisión.
- Cambiar las definiciones de AddFindList/ClearFindList/DeleteFindList no cambia el conjunto ya encontrado. La otra búsqueda en este tiempo de ejecución reemplaza FindItem y la matriz general, así que guarde GetFoundItems antes de la búsqueda anidada.
- Las definiciones están en el estado del tiempo de ejecución del script dado. Un otro tiempo de ejecución independiente tiene su propio conjunto; cerrar la ventana IDE no borra estas reglas. Este no es un archivo de configuración ni una lista de objetos globales del juego.
- AddFindList agrega la entrada al final; las repeticiones no se eliminan. Para reaprovisionar su kit, primero llame a ClearFindList("nombre"). Cambiar las definiciones no borra FindItem/FindCount/GetFoundItems que ya se han recibido.
- El registro almacena campos de texto. El literal numérico 0x0EED se almacena como "3821", la cadena "0x0EED" se almacena como "0x0EED". La búsqueda convierte ambas opciones en un número y DeleteFindList compara el texto almacenado. Utilice el mismo formulario al agregar y eliminar.
- El nombre desconocido en FindList no es un conjunto registrado vacío: el motor intenta analizarlo como una lista de tipos numéricos. Un nombre no numérico provoca un error de conversión. Después de eliminar la última entrada, cree un nuevo conjunto antes de buscar ese nombre.

<a name="uo-findlist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-findlist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.FindList(new[] { 0x0EED }, "backpack");
UO.Print("FindList: " + Convert.ToString(result));
```

<a name="uo-findlist-1-seleccione-un-recurso-por-prioridad-y-transfiera-una-pila-script-directo"></a>
#### 1. Seleccione un recurso por prioridad y transfiera una pila: script directo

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

<a name="uo-findlist-2-guarde-el-mobile-más-cercano-de-dos-notoriedad-función-de-script"></a>
#### 2. Guarde el mobile más cercano de dos notoriedad: función de script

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

<a name="uo-findlist-3-cuente-acciones-de-varios-tipos-a-partir-de-una-matriz-clase-de-script"></a>
#### 3. Cuente acciones de varios tipos a partir de una matriz: clase de script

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

---

<a name="uo-findman"></a>
## UO.FindMan

[Українська](UO-Topic-search#uo-findman) · [Русский](RU-UO-Topic-search#uo-findman) · [English](EN-UO-Topic-search#uo-findman) · [Deutsch](DE-UO-Topic-search#uo-findman) · [Français](FR-UO-Topic-search#uo-findman) · [Italiano](IT-UO-Topic-search#uo-findman) · [Español](ES-UO-Topic-search#uo-findman) · [繁體中文](ZH-TW-UO-Topic-search#uo-findman) · [日本語](JA-UO-Topic-search#uo-findman) · [한국어](KO-UO-Topic-search#uo-findman)

<a name="uo-findman-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.FindMan();
dynamic UO.FindMan(object? arg0);
dynamic UO.FindMan(object? arg0, object? arg1);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindMan(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Encuentra uno serial por notoriedad, distancia, altura, cuerpo y hue. Se utiliza para preseleccionar un objetivo sin ataque automático.

<a name="uo-findman-parámetros"></a>
### Parámetros

- `notoriety` — Estado de relación con el personaje recibido del servidor: 0 — desconocido, 1 — Inocente, 2 — Aliado, 3 — Gris, 4 — Criminal, 5 — Enemigo, 6 — Asesino, 7 - Invulnerable. El número significa un estado; "5|6" o una serie de números: cualquiera de los anteriores. No es el color de la ropa ni la clase. Un número negativo (normalmente -1), 0xFFFF, "cualquiera", una cadena vacía o una matriz vacía desactivan este filtro por separado. Una cadena no válida sin números válidos no encuentra a nadie. El orden de los estados no establece prioridad. El filtro 5 selecciona Enemigo en lugar de seleccionar automáticamente cualquier NPC/monstruo; Los valores reales dependen del servidor.
- `distance` — Radio horizontal en celdas inclusive: 5 permite la distancia 0..5. La distancia es máxima (abs (dx), abs (dy)), por lo que la diagonal adyacente también es 1. De forma predeterminada o si el número es negativo, se toma UO.FindDistance() en lugar de una búsqueda ilimitada. 0 sale de la misma celda X/Y. No la longitud de la ruta; Los obstáculos y los suelos no se controlan con este parámetro.
- `nearest` - true/1 por defecto: el más cercano, con la misma distancia el serial más pequeño; false/0: el primero en la lista del cliente, no el más lejano.
- `maxZ` — Abs máximos (Z del objetivo - Z del propio personaje), inclusive, en unidades Z del mundo. Este no es el número de pisos o celdas X/Y. maxZ=4 con el jugador Z 10 permite el objetivo Z 6..14; 0 requiere exactamente la misma altura. De forma predeterminada/para un número negativo, se toma UO.FindVertical(). En las escaleras, una Z igual puede eliminar el objetivo deseado. Incluso una pequeña diferencia en Z no demuestra la accesibilidad del suelo.
- `body` - Gráfico del cuerpo del personaje/NPC, no ID de un personaje específico y no type de la armadura usada. Un número, una cadena hexadecimal, la cadena "0x0190|0x0191" o una matriz de números. 0x0190 (400) - hombre humano; 0x0191 (401) - humana femenina. La máscara une ambos cuerpos. La lista no incluye automáticamente otras razas, fantasmas o transformaciones; tabla de tipos de cuerpos gráficos estándar. Un número negativo (-1 por defecto), 0xFFFF, "cualquiera", una cadena vacía o una matriz vacía sola: cualquier cuerpo. El texto desconocido sin un número válido produce un resultado vacío.
- `color` — Tono del propio mobile: int o cadena numérica/hexadecimal. Número negativo (-1 por defecto) y 0xFFFF - cualquier hue; 0 es exactamente hue 0, y no cualquier valor. Ni el color de la franja de notoriedad ni el tono de la ropa. Este parámetro no verifica el color del artículo que se usa.
- `includeSelf` - true/1 permite self sujeto a otros filtros; false/0 excluye de forma predeterminada. Ignore también se aplica a self.

<a name="uo-findman-valor-devuelto"></a>
### Valor devuelto

int serial, o 0 sin resultado. ¡Compruebe la identificación! = 0; no es bool ni una cantidad. No cambia FindItem/FindCount/GetFoundItems y no inicia un ataque.

<a name="uo-findman-comportamiento"></a>
### Comportamiento

- Búsqueda local: sólo móviles ya descargados. se tiene en cuenta Ignore; self está excluido, excepto el includeSelf=true explícito en los comandos que lo admiten. Los contenedores y artículos no son móviles.
- Las condiciones se aplican juntas (AND). Las alternativas válidas dentro de body/notoriedad se combinan a través de OR. La búsqueda no cambia FindItem, FindCount y GetFoundItems.
- En body/notoriedad, la máscara con números válidos usa estos: "cualquier|5" todavía la limita a 5. Los elementos en blanco/no válidos junto a números válidos se ignoran. Sin restricciones, pase -1 por separado. No lleve esta regla a classMask: el nombre de clase desconocido rechaza la lista completa.
- Los equipos no abren una zona del mundo, no corren hacia la meta y no comprueban la transitabilidad de la ruta. Entre la selección y el procesamiento del servidor, el estado del mundo puede cambiar.
- La transmisión de true y 1 es equivalente para las banderas, false y 0 también. Otros números distintos de cero también se convierten a true, pero 8/9 no son modos separados; use claro true/false.
- Orden exacto: notoriedad, distancia, más cercano, maxZ, body, color, includeSelf. Diferente de AttackNearest y GetMobiles.
- No hay parámetros classMask, aliveOnly o visibleOnly. Si es necesario, verifique el ID encontrado por separado; para seleccionar entre todos los vivos/visibles, use GetMobiles para que el muerto más cercano no oscurezca a los demás.

<a name="uo-findman-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-findman-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.FindMan(2, 12);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findman-1-encuentra-y-guarda-al-aliado-más-cercano-guión-directo"></a>
#### 1. Encuentra y guarda al aliado más cercano: guión directo

**Parámetros y flujo de ejecución:**

- 2 - Aliado, 12 - radio. El resto: más cercano=true, maxZ=FindVertical(), cualquier body/hue, self excluido. El equipo solo salva al objetivo, no ataca.

```csharp
var ally = UO.FindMan(2, 12);
if (Truth(ally == 0))
{
    return null;
}
UO.AddObject("ally_nearby", ally);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findman-2-especifique-cada-condición-antes-de-realizar-más-acciones-función-de-script"></a>
#### 2. Especifique cada condición antes de realizar más acciones: función de script

**Parámetros y flujo de ejecución:**

- La verificación IsDead se realizó por separado. body especifica cuerpos; bodyHue=-1 no los limita a hue. Este equipo no clasifica por vestimenta.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = 5;
    var radius = 8;
    dynamic nearest = true;
    var height = 4;
    var bodies = "0x0190|0x0191";
    var bodyHue = -1;
    dynamic includeMe = false;
    var enemy = UO.FindMan(status, radius, nearest, height, bodies, bodyHue, includeMe);
    if (Truth(enemy != 0))
    {
        if (Truth(UO.IsDead(enemy) == 0))
        {
            UO.Attack(enemy);
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findman-3-encuentre-primero-mobile-con-hue-específico---clase-de-script"></a>
#### 3. Encuentre primero mobile con hue específico - clase de script

**Parámetros y flujo de ejecución:**

- El primero -1 desactiva la notoriedad, el segundo -1 desactiva body. false en la tercera posición desactiva la clasificación; el último false excluye a self. No se comprueba el tono de la ropa.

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
        var chosenHue = 0x0455;
        var mobile = UO.FindMan(-1, 10, false, 8, -1, chosenHue, false);
        if (Truth(mobile == 0))
        {
            return null;
        }

        UO.AddObject("body_hue_match", mobile);
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findmobile"></a>
## UO.FindMobile

[Українська](UO-Topic-search#uo-findmobile) · [Русский](RU-UO-Topic-search#uo-findmobile) · [English](EN-UO-Topic-search#uo-findmobile) · [Deutsch](DE-UO-Topic-search#uo-findmobile) · [Français](FR-UO-Topic-search#uo-findmobile) · [Italiano](IT-UO-Topic-search#uo-findmobile) · [Español](ES-UO-Topic-search#uo-findmobile) · [繁體中文](ZH-TW-UO-Topic-search#uo-findmobile) · [日本語](JA-UO-Topic-search#uo-findmobile) · [한국어](KO-UO-Topic-search#uo-findmobile)

<a name="uo-findmobile-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.FindMobile();
int UO.FindMobile(object? arg0);
int UO.FindMobile(object? arg0, object? arg1);
int UO.FindMobile(object? arg0, object? arg1, object? arg2);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3);
int UO.FindMobile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Encuentra el personaje/criatura cargado más cercano usando filtros de cadena conjunta. El propio jugador queda excluido.

<a name="uo-findmobile-parámetros"></a>
### Parámetros

- `stateFilter` - Generalmente todos/vivos/muertos; opcional. Todos los argumentos de la implementación son cadenas de filtro, por lo que es aceptable combinar varias palabras en un argumento.
- `rangeFilter`: normalmente todo/cerca (0..4)/medio (5..9)/lejos (desde 10 hasta el radio total). En esta posición no se aceptan radios numéricos; el límite general cambia a través de UO.FindDistance(value).
- `verticalFilter` - todo/arriba/abajo. arriba: candidato.Z > self.Z, abajo: candidato.Z < self.Z. Esto no es un piso ni una tolerancia numérica Z.
- `directionOrKind` — La cuarta posición del formulario con cuatro argumentos: todos, norte/sur/este/oeste o humano/npc/mob. Puede ser una cadena compuesta.
- `directionFilter` — La cuarta posición del formulario con cinco argumentos: todos o la comparación X/Y norte/sur/este/oeste. Esta es la ubicación relativa a self, no la dirección de visión.
- `kindFilter` - Quinta posición: todos/humanos/npc/mob. humano incluye cuerpos masculinos y femeninos: 0x0190 - humano masculino, 0x0191 - humana femenina, así como los cuerpos estándar de elfo/gárgola y fantasma. Lista completa: humano. npc - IsNpc y humano; mafia - IsNpc y NO humano. No se aceptan las palabras monstruo y mujer.

<a name="uo-findmobile-valor-devuelto"></a>
### Valor devuelto

int: serial de un mobile, o 0 si no hay coincidencias. No es una cantidad, ni una matriz, ni type ni bool. ¡Comprobación encontrada! = 0 significa la presencia del resultado; comparación encontrada == true no es válido en C#: int no es comparable a bool.

<a name="uo-findmobile-comportamiento"></a>
### Comportamiento

- Se aplica a UO.FindMobile: argumentos de 0 a 5. Los argumentos de cola que faltan son todos. Cada argumento puede contener una palabra o varias palabras separadas por espacio, tabulación, coma, punto y coma, | o +. Todas las condiciones se combinan a través de AND; símbolo | no significa OR aquí.
- La búsqueda solo analiza los móviles descargados, excluye self y limita la distancia al máximo (1, UO.FindDistance()). La distancia se mide según la regla max(abs(dx), abs(dy)); un cuadrado diagonal cuenta como uno. Para objetos en movimiento, la distancia puede tener en cuenta la cola de pasos, y las comparaciones X/Y/Z leen las coordenadas actuales.
- Se selecciona el más cercano entre los que son adecuados; a la misma distancia - más pequeño serial. Devuelve int serial o 0 en lugar de true/false, recuento o matriz.
- UO.FindMobile no cambia FindItem/FindCount/GetFoundItems, no aplica Ignore y UO.FindVertical, y no comprueba visibilidad, transitabilidad o línea de visión. No mueve, apunta ni carga objetos remotos.
- Radios numéricos/Z/direcciones, palabras monstruo, noreste, noroeste, sureste, suroeste no son filtros. Una palabra desconocida provoca un error al comprobar un candidato; Si no hay candidatos, este apartado no podrá ejecutarse. Para un área diagonal, combine noreste, etc.; para verificación numérica, use propiedades de objetos encontrados o UO.GetMobiles().

<a name="uo-findmobile-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-findmobile-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.FindMobile("all", "all", "above");
UO.Print("FindMobile: " + Convert.ToString(result));
```

<a name="uo-findmobile-1-busca-y-comprueba-el-resultado---script-directo"></a>
#### 1. Busca y comprueba el resultado - script directo

**Parámetros y flujo de ejecución:**

- Pasó todo, todo, arriba: la altura del objeto es estrictamente mayor que la Z del personaje. Igual Z no es adecuado.
- 0 se procesa antes de leer las propiedades. Print muestra ID, nombre y alturas; no se activa ninguna acción del juego.

```csharp
var found = UO.FindMobile("all", "all", "above");
if (Truth(found == 0))
{
    UO.Print("No matching mobile");
    return null;
}
UO.Print("ID: " + Convert.ToString(found) + " | Name: " + UO.GetName(found));
UO.Print("Z: " + Convert.ToString(UO.GetZ(found)) + " | Self Z: " + Convert.ToString(UO.GetZ("self")));

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findmobile-2-combinación-de-condiciones-con-radio-de-tiempo---función-script"></a>
#### 2. Combinación de condiciones con radio de tiempo - función script

**Parámetros y flujo de ejecución:**

- 18—límite externo; vivo, cerca, todos, todos, la multitud establece condiciones cooperativas. cerca sigue siendo el rango hasta 4, medio - 5...9, lejos - de 10.
- Finalmente devuelve el radio anterior al finalizar normalmente o en un error controlado. El guión no expande la carga mundial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(18);
        var found = UO.FindMobile("alive", "near", "all", "all", "mob");
        if (Truth(found != 0))
        {
            UO.Print("Match: " + Convert.ToString(found));
            UO.Print("Distance: " + Convert.ToString(UO.GetDistance(found)));
        }
        else
        {
            UO.Print("No match in the loaded area");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findmobile-3-función-completa-para-filtro-compuesto-clase-de-script"></a>
#### 3. Función completa para filtro compuesto: clase de script

**Parámetros y flujo de ejecución:**

- La cadena "noreste" se pasa al ayudante. Estas son varias condiciones de una solicitud y no una búsqueda secuencial de diferentes objetivos.
- FindAndDescribe se declara en su totalidad. Devuelve ID/0 sin cambiar el objetivo o el personaje.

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
        var id = FindAndDescribe("north east");
        UO.Print("Returned ID: " + Convert.ToString(id));
        return null;
    }

    dynamic FindAndDescribe(dynamic filters)
    {
        var id = UO.FindMobile(filters);
        if (Truth(id == 0))
        {
            UO.Print("Nothing matched: " + filters);
            return 0;
        }

        UO.Print(UO.GetName(id) + " | " + Convert.ToString(id));
        return id;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findmobile-4-encuentra-la-criatura-y-comprueba-por-separado-la-distancia-exacta---guión-directo"></a>
#### 4. Encuentra la criatura y comprueba por separado la distancia exacta - guión directo

**Parámetros y flujo de ejecución:**

- vivo/todos/todos/todos/mob: cinco posiciones admitidas. La distancia 2 se verifica después de obtener el resultado más cercano.
- Un script de este tipo no comprueba el camino hacia la criatura y no comienza a moverse.

```csharp
var found = UO.FindMobile("alive", "all", "all", "all", "mob");
if (Truth(found == 0))
{
    UO.Print("No loaded creature");
    return null;
}
if (Truth(UO.GetDistance(found) <= 2))
{
    UO.Print("Creature within two tiles: " + Convert.ToString(found));
}
else
{
    UO.Print("Nearest creature is farther away");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-findnotoriety"></a>
## UO.FindNotoriety

[Українська](UO-Topic-search#uo-findnotoriety) · [Русский](RU-UO-Topic-search#uo-findnotoriety) · [English](EN-UO-Topic-search#uo-findnotoriety) · [Deutsch](DE-UO-Topic-search#uo-findnotoriety) · [Français](FR-UO-Topic-search#uo-findnotoriety) · [Italiano](IT-UO-Topic-search#uo-findnotoriety) · [Español](ES-UO-Topic-search#uo-findnotoriety) · [繁體中文](ZH-TW-UO-Topic-search#uo-findnotoriety) · [日本語](JA-UO-Topic-search#uo-findnotoriety) · [한국어](KO-UO-Topic-search#uo-findnotoriety)

<a name="uo-findnotoriety-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.FindNotoriety(object? arg0, object? arg1);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Busca otro mobile uno por uno body/type y notoriedad permitida. Adecuado cuando se necesita cierto tipo de carácter con la actitud adecuada; Las formas avanzadas le permiten restringir el radio, la altura y hue. Esto es sólo una selección de objeto, no un ataque.

<a name="uo-findnotoriety-parámetros"></a>
### Parámetros

- `type`: un cuerpo numérico graphic o cadena hexadecimal; no serial, no type del artículo desgastado y no la matriz. 0x0190 (400) - humano masculino, 0x0191 (401) - humano femenino; Estos son diferentes filtros de precisión. Los dos body requieren llamadas separadas o GetMobiles con máscara. -1 o 0xFFFF - cualquier cuerpo.
- `notoriety` — Estado de relación con el personaje recibido del servidor: 0 — desconocido, 1 — Inocente, 2 — Aliado, 3 — Gris, 4 — Criminal, 5 — Enemigo, 6 — Asesino, 7 - Invulnerable. El número significa un estado; "5|6" o una serie de números: cualquiera de los anteriores. No es el color de la ropa ni la clase. Un número negativo (normalmente -1), 0xFFFF, "cualquiera", una cadena vacía o una matriz vacía desactivan este filtro por separado. Una cadena no válida sin números válidos no encuentra a nadie. El orden de los estados no establece prioridad. El filtro 5 selecciona Enemigo en lugar de seleccionar automáticamente cualquier NPC/monstruo; Los valores reales dependen del servidor. Se combinan varios valores como OR: el número 5, la cadena "5|6" o una matriz plana de números/cadenas numéricas. Puede combinar una matriz plana y argumentos individuales. El orden de valores no da prioridad. Se excluyen los tokens no numéricos; una máscara completamente errónea no encuentra nada. Las matrices anidadas no son números y se ignoran como elementos no válidos; No se admiten máscaras multidimensionales. Característica de la forma numérica de dos argumentos: sólo un código negativo desactiva el filtro, el numérico 0xFFFF se considera un código literal y normalmente no encuentra a nadie.
- `distance` — Radio horizontal en celdas inclusive: 5 permite la distancia 0..5. La distancia es máxima (abs (dx), abs (dy)), por lo que la diagonal adyacente también es 1. De forma predeterminada o si el número es negativo, se toma UO.FindDistance() en lugar de una búsqueda ilimitada. 0 sale de la misma celda X/Y. No la longitud de la ruta; Los obstáculos y los suelos no se controlan con este parámetro.
- `nearest` - false/0 predeterminado: primera coincidencia en el orden de enumeración mundial, no hay garantía de ID más cercano o más pequeño. true/1: más cercano, si es igual, más pequeño serial.
- `maxZ` — Abs máximos (Z del objetivo - Z del propio personaje), inclusive, en unidades Z del mundo. Este no es el número de pisos o celdas X/Y. maxZ=4 con el jugador Z 10 permite el objetivo Z 6..14; 0 requiere exactamente la misma altura. De forma predeterminada/para un número negativo, se toma UO.FindVertical(). En las escaleras, una Z igual puede eliminar el objetivo deseado. Incluso una pequeña diferencia en Z no demuestra la accesibilidad del suelo.
- `color` — Tono del propio mobile: int o cadena numérica/hexadecimal. Número negativo (-1 por defecto) y 0xFFFF - cualquier hue; 0 es exactamente hue 0, y no cualquier valor. Ni el color de la franja de notoriedad ni el tono de la ropa. Este parámetro no verifica el color del artículo que se usa.
- `container` - Ausente por defecto: mundo. Cuando se especifica, ground/"ground"/UO.Ground(), los números 0/1 y -1/"my" son aceptables como designaciones mundiales compatibles en este comando en particular. Un contenedor serial explícito o "backpack" devuelve 0: no hay móviles dentro del contenedor. No agrega búsqueda de cosas.

<a name="uo-findnotoriety-valor-devuelto"></a>
### Valor devuelto

int - serial del mobile seleccionado o 0 si no hay ninguno adecuado. Esto es ID, no graphic/type, el número de objetos encontrados o true/false: use if (found!= 0) {...}, not found == true. Un ID encontrado se puede pasar a UO.AddObject, UO.Attack o UO.Follow, pero cada acción del juego se llama por separado.

<a name="uo-findnotoriety-comportamiento"></a>
### Comportamiento

- La búsqueda sólo lee móviles ya descargados por el cliente; Se excluyen los registros destruidos y Ignore. La llamada en sí no abre el objetivo, no ataca, no va al objetivo y no solicita objetos remotos del servidor.
- La distancia es máxima geométrica (abs(dx),abs(dy)), no la longitud de la ruta. La proximidad no garantiza la ausencia de una pared ni la accesibilidad de otro piso. La condición puede cambiar al regresar.
- La vida, el sigilo y la línea de visión no se comprueban automáticamente. Si son importantes, use GetMobiles con aliveOnly/visibleOnly o sus propios controles. Tener un servidor con estado Enemigo no hace que ningún NPC sea elegible.
- De los argumentos 2 a 7. Para transmitir maxZ es necesario especificar la distancia anterior y la más cercana. Para notoriedad múltiple en este comando, use una única máscara "5|6" o una matriz plana en el segundo argumento; el tercer argumento es la distancia, no el segundo estatus.
- Una diferencia importante en la forma: dos argumentos con notoriedad NUMÉRICA llaman puente.FindNotoriety, descartando el antiguo FindItem/FindCount/GetFoundItems y registrando todas las coincidencias. Dos argumentos STRING/ARARY, así como cualquier formulario con argumentos 3..7, devuelven solo ID, conservando los mismos campos Buscar*. No lea FindCount como resultado de una consulta extendida.
- Todos los formularios excluyen self y Ignore, use el límite Z; Filtros en vivo/visibles y sin línea de visión. No hay coincidencias devuelve 0. type/distance/maxZ/color ilegible provoca un error de conversión.

<a name="uo-findnotoriety-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-findnotoriety-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.FindNotoriety(0x0190, 5);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findnotoriety-1-contar-hombres-y-mujeres-con-reputación-de-enemigo---guión-directo"></a>
#### 1. Contar hombres y mujeres con reputación de Enemigo - guión directo

**Parámetros y flujo de ejecución:**

- 0x0190 (400) es un cuerpo humano masculino, 0x0191 (401) es un cuerpo humano femenino. 5 - Enemigo. Cada llamada recibe UNO body; la cadena 0x0190|0x0191 no se admite en esta posición. Se utilizan los FindDistance/FindVertical actuales.
- Después de la segunda llamada, FindItem/FindCount/GetFoundItems se refieren únicamente a cuerpos femeninos; la primera cantidad se almacena en menCount. El hombre/mujer devuelto es el primer serial o 0, no el número. NPC con dichos cuerpos también se puede incluir en el resultado; Los fantasmas y otras razas no están incluidos en estos dos body.

```csharp
var man = UO.FindNotoriety(0x0190, 5);
var menCount = UO.FindCount();
var woman = UO.FindNotoriety(0x0191, 5);
var womenCount = UO.FindCount();
UO.Print("Male humans: " + Convert.ToString(menCount));
UO.Print("Female humans: " + Convert.ToString(womenCount));
UO.Print("Total humans: " + Convert.ToString(menCount + womenCount));
```

<a name="uo-findnotoriety-2-el-más-cercano-de-dos-estados-de-altura-limitada-función-de-script"></a>
#### 2. El más cercano de dos estados de altura limitada: función de script

**Parámetros y flujo de ejecución:**

- -1 en el primer parámetro — cualquier cuerpo; -1 en el sexto - cualquier hue. ground - paz. FindCount no se ha actualizado desde este formulario; uso encontrado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindNotoriety(-1, "5|6", 12, true, 4, -1, "ground");
    if (Truth(found != 0))
    {
        UO.AddObject("near_enemy", found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findnotoriety-3-matriz-de-estados-en-el-segundo-parámetro-clase-de-escenario"></a>
#### 3. Matriz de estados en el segundo parámetro: clase de escenario

**Parámetros y flujo de ejecución:**

- La matriz contiene dos códigos. Los argumentos de cola que faltan significan el radio actual/Z, el más cercano=false y cualquier hue. Esta no es la entrada UO.FindNotoriety(type,5,6): allí 6 estaría el radio.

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
        dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
        allowed[0] = 5;
        allowed[1] = 6;
        var found = UO.FindNotoriety(0x0191, allowed);
        if (Truth(found != 0))
        {
            UO.AddObject("allowed_mobile", found);
            UO.Print("Selected ID: " + Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findquantity"></a>
## UO.FindQuantity

[Українська](UO-Topic-search#uo-findquantity) · [Русский](RU-UO-Topic-search#uo-findquantity) · [English](EN-UO-Topic-search#uo-findquantity) · [Deutsch](DE-UO-Topic-search#uo-findquantity) · [Français](FR-UO-Topic-search#uo-findquantity) · [Italiano](IT-UO-Topic-search#uo-findquantity) · [Español](ES-UO-Topic-search#uo-findquantity) · [繁體中文](ZH-TW-UO-Topic-search#uo-findquantity) · [日本語](JA-UO-Topic-search#uo-findquantity) · [한국어](KO-UO-Topic-search#uo-findquantity)

<a name="uo-findquantity-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.FindQuantity();
```

Lee la cantidad actual en el primer resultado de la búsqueda.

<a name="uo-findquantity-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-findquantity-valor-devuelto"></a>
### Valor devuelto

int: cantidad actual del artículo con serial FindItem, 1 para un carácter existente, 0 para un objeto faltante/eliminado. Otras pilas encontradas no son acumulativas. A diferencia de FindFullQuantity, la cantidad se lee del objeto actual cuando se llama.

<a name="uo-findquantity-comportamiento"></a>
### Comportamiento

- Los datos pertenecen a la última búsqueda normal de este script. FindType con argumentos 1–5, FindTypeEx, Count/CountEx/CountGround reemplaza los resultados. No se requieren comandos avanzados de caracteres filtrados para cambiar esta instantánea.
- Una nueva búsqueda sin coincidencias borra FindItem, FindCount y FindFullQuantity y borra GetFoundItems. La lectura de un resultado por sí sola no desencadena una nueva búsqueda.

<a name="uo-findquantity-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-findquantity-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.FindQuantity();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-findquantity-1-medir-los-resultados-de-búsqueda-de-oro-script-directo"></a>
#### 1. Medir los resultados de búsqueda de oro: script directo

**Parámetros y flujo de ejecución:**

- type=0x0EED – oro; color=-1 - cualquier hue; backpack - solo el contenido directo de la mochila en este formulario FindType.
- int: cantidad actual del artículo con serial FindItem, 1 para un carácter existente, 0 para un objeto faltante/eliminado. Otras pilas encontradas no son acumulativas. A diferencia de FindFullQuantity, la cantidad se lee del objeto actual cuando se llama.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var value = UO.FindQuantity();
UO.Print(Convert.ToString(value));
```

<a name="uo-findquantity-2-comparar-artículos-y-unidades-función-de-secuencia-de-comandos"></a>
#### 2. Comparar artículos y unidades: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Las cuatro lecturas pertenecen a una búsqueda hasta que se llama a otra búsqueda en el medio.
- Por ejemplo, dos pilas de 50: Artículos=2, Primera pila=50, Todas las unidades=100; El primero ID contiene el ID único de una pila.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    UO.Print("Items: " + Convert.ToString(UO.FindCount()));
    UO.Print("First stack: " + Convert.ToString(UO.FindQuantity()));
    UO.Print("All units: " + Convert.ToString(UO.FindFullQuantity()));
    UO.Print("First ID: 0x" + Hex(UO.FindItem()));
    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findquantity-3-guardar-resultado-hasta-la-próxima-búsqueda---clase-de-script"></a>
#### 3. Guardar resultado hasta la próxima búsqueda - clase de script

**Parámetros y flujo de ejecución:**

- El primer type es oro, el segundo 0x0F7A es un tipo de reactivo independiente. El nuevo equipo cambia el panorama general.
- guardado sigue siendo el número de la primera búsqueda. La segunda lectura se aplica al reactivo incluso si no hay coincidencia.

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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var saved = UO.FindQuantity();
        found = UO.FindType(0x0F7A, -1, "backpack");
        UO.Print("Saved: " + Convert.ToString(saved));
        UO.Print("Current: " + Convert.ToString(UO.FindQuantity()));
        return null;
    }
}
```

---

<a name="uo-findtype"></a>
## UO.FindType

[Українська](UO-Topic-search#uo-findtype) · [Русский](RU-UO-Topic-search#uo-findtype) · [English](EN-UO-Topic-search#uo-findtype) · [Deutsch](DE-UO-Topic-search#uo-findtype) · [Français](FR-UO-Topic-search#uo-findtype) · [Italiano](IT-UO-Topic-search#uo-findtype) · [Español](ES-UO-Topic-search#uo-findtype) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtype) · [日本語](JA-UO-Topic-search#uo-findtype) · [한국어](KO-UO-Topic-search#uo-findtype)

<a name="uo-findtype-firmas-de-c"></a>
### Firmas de C#

```csharp
string UO.FindType(object? arg0);
string UO.FindType(object? arg0, object? arg1);
string UO.FindType(object? arg0, object? arg1, object? arg2);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
```

Busca entre elementos y personajes ya descargados por el cliente. Puedes buscar por tipo, color, contenedor, distancia y filtros adicionales. El resultado es la cadena hexadecimal serial del objeto seleccionado; una cadena vacía significa que no hay coincidencia. El comando en sí no abre contenedores, no recoge ningún objeto y no ataca al objetivo encontrado.

<a name="uo-findtype-parámetros"></a>
### Parámetros

- `type`: un elemento graphic o un carácter body: entero o cadena numérica. 0x0EED - oro; 0x0190 (400) - hombre humano; 0x0191 (401) - humana femenina. Un type 0x0190 no incluye 0x0191. Para enumerar caracteres de ambos géneros, use GetMobiles con body="0x0190|0x0191"; la máscara no se pasa a este único argumento FindType. Un valor negativo o 0xFFFF borra el filtro de tipo.
- `color` - Tono/color: entero o cadena numérica. -1 o 0xFFFF significa cualquier color; 0 - específicamente hue 0. Característica de la forma de dos argumentos: las líneas "ground", "backpack", "my" en la segunda posición seleccionan el área de búsqueda en lugar del color. "my" permite omitir subcontenedores cargados.
- `container` - Área de búsqueda: "ground" - el mundo, "backpack" - el nivel superior de tu mochila, "my" - una mochila con subcontenedores cargados en formato corto; También puede pasar serial del contenedor o el nombre guardado del objeto. Los contenedores no se abren automáticamente. Las formas extendidas 7–14 de los argumentos iteran sobre el contenido directo del contenedor dado y no tienen un indicador recursivo.
- `range` — El cuarto argumento de la forma de cuatro argumentos: distancia en celdas. Un valor negativo utiliza la configuración general FindDistance; 0 solo deja coincidencias en la misma celda. Para un artículo en un contenedor, se tiene en cuenta la posición del contenedor en el mundo.
- `distance` — Distancia en celdas en la posición 4 en forma de cinco argumentos. -1 usa FindDistance; el número 0 y superior establece un límite explícito. Este es el radio de búsqueda, no la longitud de la ruta.
- `recursive` - SOLO el quinto argumento en forma de cinco argumentos: 1/true - también busca en subcontenedores cargados, 0/false - solo el nivel superior. Esto no es notoriedad. Cambiar a la forma de seis argumentos cambia el significado de la posición 5.
- `notoriety`: posición de 5 en las formas de argumento 6–14. Reputación del personaje: 0 desconocido, 1 inocente, 2 aliado, 3 atacable, 4 criminal, 5 enemigo, 6 asesino, 7 invulnerable. Puede pasar un número, la cadena "3|6" o una matriz de valores. -1, 0xFFFF o "cualquiera" desactiva el filtro. Cuando el filtro está activo, los artículos quedan excluidos: no tienen notoriedad.
- `nearest` - Posición 6: 1/true - seleccione el carácter adecuado más cercano y, en la forma extendida, 7–14 - el candidato más cercano de cualquier tipo permitido; si la distancia es igual, se utiliza serial. 0/false conserva el orden de búsqueda. En la forma de seis argumentos, se utiliza el orden de búsqueda de elementos normal al proceder a buscar elementos.
- `maxZ` - Posición 7: máxima diferencia de altura absoluta Z con carácter propio. 0 - misma altura; -1 toma FindVertical. Para artículos dentro de un contenedor, se verifica la altura del contenedor. Este no es un número de piso.
- `mobileOnly` — Posición 8: 1/true — deja solo personajes y mobs; 0/false: también permite elementos. Si no hay argumentos, false.
- `itemOnly` — Posición 9: 1/true — dejar solo objetos; 0/false: también permite caracteres. Si falta, false. mobileOnly=true y itemOnly=true simultáneamente dan un resultado vacío.
- `includeIgnored` — Posición 10: 1/true — permitir objetos de IgnoreList; 0/false - exclúyalos. El valor predeterminado es false. El comando IgnoreList en sí no cambia.
- `includeSelf` — Posición 11: 1/true — permite tu propio personaje entre los candidatos mobile; 0/false - excluir. El valor predeterminado es false. No afecta los artículos.
- `aliveOnly` - Posición 12: 1/true - excluye caracteres muertos; 0/false: permite ambos estados. El valor predeterminado es false. Este filtro no verifica el estado del artículo.
- `visibleOnly` - Posición 13: 1/true - requiere verificación positiva IsVisible; 0/false - no lo utilices. El valor predeterminado es false. El comando todavía solo funciona con objetos conocidos por el cliente.
- `nameMask` — Posición 14: parte del texto del nombre, sin distinguir entre mayúsculas y minúsculas. La cadena "orc|troll" permite cualquiera de las dos coincidencias; los delimitadores también pueden ser comas y punto y coma. Una cadena vacía, "cualquiera" o "-1" elimina el filtro. Esta es una búsqueda de subcadenas, no una expresión regular o una máscara con *. Si falta el argumento, el filtro está deshabilitado.

<a name="uo-findtype-valor-devuelto"></a>
### Valor devuelto

string: Por ejemplo, "0x40001234". Si no se encuentra nada - "". Verifique el resultado comparándolo con una cadena vacía. No lo confundas con la cantidad de objetos encontrados o la cantidad de pasos hasta ellos.

<a name="uo-findtype-comportamiento"></a>
### Comportamiento

- Hay formularios con argumentos 1–14, pero esta no es una firma larga con parámetros omitidos arbitrariamente. Seleccione la línea de sintaxis exacta; Los argumentos se pasan posicionalmente.
- Los formularios 1–5 utilizan la búsqueda normal y actualizan la lista FindItem/FindCount/ de resultados. Para los formularios 6–14, use la cadena devuelta directamente: el filtrado de caracteres se realiza de forma separada y no promete actualizar estos valores compartidos.
- Para formularios cortos, por defecto la búsqueda es en el mundo, cualquier color, distancia FindDistance, sin recursividad. La cadena "my" es una forma abreviada especial de una mochila con subcontenedores.
- La forma de seis argumentos primero busca un carácter coincidente; En ausencia de un filtro de notoriedad y de un personaje adecuado, la búsqueda de objetos es posible. Los formularios 7–14 combinan candidatos resueltos y aplican filtros adicionales.
- El cambio en el número de argumentos de cinco a seis es especialmente importante: recursivo es reemplazado por notoriedad y el más cercano se convierte en el sexto argumento. El valor 1 en la posición 5 significa recorrido inocente, no recursivo.

<a name="uo-findtype-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-findtype-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.FindType(0x0EED, -1, "backpack");
UO.Print("FindType: " + Convert.ToString(result));
```

<a name="uo-findtype-1-encuentra-oro-en-el-nivel-superior-de-la-mochila-y-procesa-la-falta-de-resultado---guión-directo"></a>
#### 1. Encuentra oro en el nivel superior de la mochila y procesa la falta de resultado - guión directo

**Parámetros y flujo de ejecución:**

- 1: type=0x0EED - buscando oro.
- 2: color=-1 — cualquier hue.
- 3: contenedor="backpack" - solo el contenido directo de tu mochila.
- el oro recibe la cadena serial. La verificación gold="" separa el elemento faltante del elemento encontrado. Info(oro) muestra información; el oro no se mueve.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-2-busque-recursivamente-un-artículo-en-mochilas-cargadas-función-de-script"></a>
#### 2. Busque recursivamente un artículo en mochilas cargadas: función de script

**Parámetros y flujo de ejecución:**

- 1: wantedType contiene graphic 0x0EED.
- 2: -1 elimina el filtro de color.
- 3: "backpack" selecciona el contenedor raíz.
- 4: -1 usa el FindDistance actual.
- 5: recursive=1 permite atravesar subcontenedores; esta es una forma de cinco argumentos. El contenido de una bolsa cerrada que el servidor aún no ha enviado no se carga de esta forma.
- AddObject guarda el serial encontrado con el nombre found_gold solo después de verificar el resultado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var recursive = 1;
    var found = UO.FindType(wantedType, -1, "backpack", -1, recursive);
    if (Truth(found != ""))
    {
        UO.AddObject("found_gold", found);
        UO.Print("Saved object: " + found);
    }
    else
    {
        UO.Print("No matching item in loaded containers");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-3-encuentra-el-personaje-más-cercano-con-una-de-dos-reputaciones-clase-de-escenario"></a>
#### 3. Encuentra el personaje más cercano con una de dos reputaciones: clase de escenario

**Parámetros y flujo de ejecución:**

- 1: body=-1 permite cualquier body.
- 2: color=-1 permite cualquier color.
- 3: "ground" significa objetos del mundo cargados.
- 4: radio=10 limita la distancia a diez celdas.
- 5: reputación="3|6" - atacable o asesino. Es notoriedad, no recursivo.
- 6: más cercano=1 te pide que elijas el más cercano. El filtro de reputación excluye elementos. El ejemplo solo muestra información y no ataca al objetivo.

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
        var body = -1;
        var radius = 10;
        var reputation = "3|6";
        var nearest = 1;
        var found = UO.FindType(body, -1, "ground", radius, reputation, nearest);
        if (Truth(found != ""))
        {
            UO.Print("Matching mobile: " + found);
            UO.Info(found);
        }
        else
        {
            UO.Print("No matching mobile within the radius");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-findtype-4-los-catorce-parámetros-una-mafia-visible-en-vivo-con-un-nombre-adecuado---guión-directo"></a>
#### 4. Los catorce parámetros: una mafia visible en vivo con un nombre adecuado - guión directo

**Parámetros y flujo de ejecución:**

- 1 body=-1 y 2 hue=-1 no limitan el tipo ni el color.
- 3 alcance="ground" - buscar en el mundo; 4 radio=5 - no más de cinco celdas.
- 5 reputación=-1 permite cualquier notoriedad; 6 más cercano=1 selecciona el más cercano.
- 7 maxZ=16 permite diferencias de altura absolutas de hasta 16 unidades.
- 8 mobileOnly=1 excluye elementos; 9 itemOnly=0 no prohíbe mobs.
- 10 includeIgnored=0 conserva el efecto de IgnoreList.
- 11 includeSelf=0 excluye tu personaje.
- 12 aliveOnly=1 y 13 visibleOnly=1 dejan con vida a los candidatos visibles.
- 14 nombres="orc|troll" requiere la subcadena orc o troll en un nombre que el cliente ya conoce. Todos los filtros deben ejecutarse simultáneamente.

```csharp
var body = -1;
var hue = -1;
var scope = "ground";
var radius = 5;
var reputation = -1;
var nearest = 1;
var maxZ = 16;
var mobileOnly = 1;
var itemOnly = 0;
var includeIgnored = 0;
var includeSelf = 0;
var aliveOnly = 1;
var visibleOnly = 1;
var names = "orc|troll";
var found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names);
if (Truth(found == ""))
{
    UO.Print("No loaded mobile satisfies every filter");
}
else
{
    UO.Print("Selected serial: " + found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findtype-5-forma-corta-de-búsqueda-de-mochila-función-de-script"></a>
#### 5. Forma corta de búsqueda de mochila: función de script

**Parámetros y flujo de ejecución:**

- 1 wantedType=0x0EED es oro.
- 2 "my" es una cadena especial de dos argumentos: selecciona una mochila, incluye recursividad y cualquier color. Aquí el segundo argumento no es hue.
- Para el nivel superior, en lugar de "my", pase "backpack"; para el mundo - "ground". El número en la segunda posición, por el contrario, será un filtro de color.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var found = UO.FindType(wantedType, "my");
    if (Truth(found != ""))
    {
        UO.Print("Found in backpack or a loaded subcontainer: " + found);
    }
    else
    {
        UO.Print("Nothing found");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-findtypeex"></a>
## UO.FindTypeEx

[Українська](UO-Topic-search#uo-findtypeex) · [Русский](RU-UO-Topic-search#uo-findtypeex) · [English](EN-UO-Topic-search#uo-findtypeex) · [Deutsch](DE-UO-Topic-search#uo-findtypeex) · [Français](FR-UO-Topic-search#uo-findtypeex) · [Italiano](IT-UO-Topic-search#uo-findtypeex) · [Español](ES-UO-Topic-search#uo-findtypeex) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtypeex) · [日本語](JA-UO-Topic-search#uo-findtypeex) · [한국어](KO-UO-Topic-search#uo-findtypeex)

<a name="uo-findtypeex-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.FindTypeEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

Busca un gráfico y color en un contenedor o en el suelo y devuelve uno encontrado ID.

<a name="uo-findtypeex-parámetros"></a>
### Parámetros

- `ObjType` - Gráfico/body, no elemento serial. 0..65534 - gráficos específicos; -1 o 0xFFFF - cualquiera. Otros negativos int en este cliente también eliminan el filtro.
- `Color` — Tono, no la cantidad de elementos. 0 - objeto sin pintar; -1 o 0xFFFF - cualquier hue. Otros negativos int también eliminan el filtro de color.
- `Container` - Tierra: UO.Ground(), 0, -1, 0xFFFFFFFF o cadena ground. Mochila: cuerda backpack o su serial. Se aceptan decimales/hexadecimales serial y nombre AddObject. my selecciona todo el inventario de su personaje, incluido el equipo y las bolsas adjuntas. Un nombre desconocido provoca un error de secuencia de comandos. Verifique el serial resultante: el 0 explícito selecciona el terreno. Los nombres ground/backpack son más claros que las designaciones numéricas, que difieren entre familias de comandos.
- `InSub` - Obligatorio true/false (1/0). false - contenido directo de un contenedor específico; true – también bolsas anidadas cargadas. Para la Tierra, la recursividad no cambia nada. my ya selecciona todo el equipamiento del personaje.

<a name="uo-findtypeex-valor-devuelto"></a>
### Valor devuelto

int: serial primera coincidencia en orden transversal local; 0 si no hay coincidencias. No graphic, recuento, matriz o bool. ¡Compruebe el resultado! = 0, no el resultado == true o el resultado == 1. Una pila se considera un objeto; Móvil: un objeto y una unidad. El orden no implica cercanía y no está garantizado entre búsquedas.

<a name="uo-findtypeex-comportamiento"></a>
### Comportamiento

- Se necesitan los cuatro argumentos posicionales. No hay argumentos opcionales.
- Earth usa FindDistance y FindVertical de este script, excluye self e incluye el artículo y el móvil apropiados. La búsqueda dentro de un contenedor específico no aplica estos límites de distancia/altura. En ambos casos se excluyen Ignore y los objetos destruidos.
- Antes de anular, se borran FindItem, FindCount, FindFullQuantity y GetFoundItems. Luego se relacionan con esta búsqueda; La búsqueda vacía deja ceros y una matriz vacía. FindFullQuantity resume el máximo (1, Cantidad) de artículos y por 1 para Móvil. FindQuantity lee la cantidad actual FindItem. Guarde GetFoundItems si, después de otra búsqueda, aún necesita la lista anterior.
- El puente atraviesa los elementos cargados una vez y luego el móvil si se selecciona tierra. El tipo, el color y al menos un recipiente deben coincidir. Un objeto se cuenta una vez, incluso si cumple varias condiciones. No hay un recorrido completo repetido del mundo para cada combinación.
- Sólo se leen los datos recibidos por el cliente. Los contenedores no se abren, las celdas del mapa no se cargan, no hay transferencia. Un resultado vacío no prueba que el cofre del servidor esté vacío. Si se necesita un enlace activo, marque Connected: la búsqueda en sí lee el estado local.
- El primer partido local se almacena aquí; un nombre desconocido no cambia la búsqueda a la mochila. Ground también acepta 0; su FindDistance predeterminado 18, máximo 255. Estas son las características de este cliente.

<a name="uo-findtypeex-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-findtypeex-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print("FindTypeEx: " + Convert.ToString(result));
```

<a name="uo-findtypeex-1-contenido-directo-de-la-mochila---guión-directo"></a>
#### 1. Contenido directo de la mochila - guión directo

**Parámetros y flujo de ejecución:**

- 0x0EED - oro, -1 - cualquier hue; backpack/false excluye bolsas anidadas. Las tres líneas generan el primer ID en hexadecimal sin 0x, el número de objetos y la suma de unos. Dos pilas de 20 y 50: objetos 2, unidades 70.

```csharp
var item = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print(Hex(item));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findtypeex-2-función-de-búsqueda-terrestre-a-tiempo-completo-función-de-secuencia-de-comandos"></a>
#### 2. Función de búsqueda terrestre a tiempo completo: función de secuencia de comandos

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

<a name="uo-findtypeex-3-nombre-del-contenedor-y-bolsas-anidadas-clase-de-script"></a>
#### 3. Nombre del contenedor y bolsas anidadas: clase de script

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

---

<a name="uo-findtypesarrayex"></a>
## UO.FindTypesArrayEx

[Українська](UO-Topic-search#uo-findtypesarrayex) · [Русский](RU-UO-Topic-search#uo-findtypesarrayex) · [English](EN-UO-Topic-search#uo-findtypesarrayex) · [Deutsch](DE-UO-Topic-search#uo-findtypesarrayex) · [Français](FR-UO-Topic-search#uo-findtypesarrayex) · [Italiano](IT-UO-Topic-search#uo-findtypesarrayex) · [Español](ES-UO-Topic-search#uo-findtypesarrayex) · [繁體中文](ZH-TW-UO-Topic-search#uo-findtypesarrayex) · [日本語](JA-UO-Topic-search#uo-findtypesarrayex) · [한국어](KO-UO-Topic-search#uo-findtypesarrayex)

<a name="uo-findtypesarrayex-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.FindTypesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

En un recorrido busca diferentes gráficos, colores y contenedores y devuelve el encontrado ID. La lista completa se lee a través de GetFoundItems.

<a name="uo-findtypesarrayex-parámetros"></a>
### Parámetros

- `ObjTypes` - Gráfico/body, no elemento serial. 0..65534 - gráficos específicos; -1 o 0xFFFF - cualquiera. Otros negativos int en este cliente también eliminan el filtro.
- `Colors` — Tono, no la cantidad de elementos. 0 - objeto sin pintar; -1 o 0xFFFF - cualquier hue. Otros negativos int también eliminan el filtro de color.
- `Containers` - Tierra: UO.Ground(), 0, -1, 0xFFFFFFFF o cadena ground. Mochila: cuerda backpack o su serial. Se aceptan decimales/hexadecimales serial y nombre AddObject. my selecciona todo el inventario de su personaje, incluido el equipo y las bolsas adjuntas. Un nombre desconocido provoca un error de secuencia de comandos. Verifique el serial resultante: el 0 explícito selecciona el terreno. Los nombres ground/backpack son más claros que las designaciones numéricas, que difieren entre familias de comandos.
- `InSub` - Obligatorio true/false (1/0). false - contenido directo de un contenedor específico; true – también bolsas anidadas cargadas. Para la Tierra, la recursividad no cambia nada. my ya selecciona todo el equipamiento del personaje.

<a name="uo-findtypesarrayex-valor-devuelto"></a>
### Valor devuelto

int: serial primera coincidencia en orden transversal local; 0 si no hay coincidencias. No graphic, recuento, matriz o bool. ¡Compruebe el resultado! = 0, no el resultado == true o el resultado == 1. Una pila se considera un objeto; Móvil: un objeto y una unidad. El orden no implica cercanía y no está garantizado entre búsquedas.

<a name="uo-findtypesarrayex-comportamiento"></a>
### Comportamiento

- Se pasa la matriz; un valor único también se trata como una matriz de un elemento. declarar los valores de la variable [1] crea índices 0 y 1: complete cada uno. Los tipos y colores son opciones independientes, no pares por índice. Una máscara "cualquiera" en cualquier posición o una matriz vacía de tipos/colores elimina este filtro. Una serie vacía de contenedores selecciona el inventario del personaje. Las repeticiones e intersecciones de contenedores no duplican ID.
- Se necesitan los cuatro argumentos posicionales. No hay argumentos opcionales.
- Earth usa FindDistance y FindVertical de este script, excluye self e incluye el artículo y el móvil apropiados. La búsqueda dentro de un contenedor específico no aplica estos límites de distancia/altura. En ambos casos se excluyen Ignore y los objetos destruidos.
- Antes de anular, se borran FindItem, FindCount, FindFullQuantity y GetFoundItems. Luego se relacionan con esta búsqueda; La búsqueda vacía deja ceros y una matriz vacía. FindFullQuantity resume el máximo (1, Cantidad) de artículos y por 1 para Móvil. FindQuantity lee la cantidad actual FindItem. Guarde GetFoundItems si, después de otra búsqueda, aún necesita la lista anterior.
- El puente atraviesa los elementos cargados una vez y luego el móvil si se selecciona tierra. El tipo, el color y al menos un recipiente deben coincidir. Un objeto se cuenta una vez, incluso si cumple varias condiciones. No hay un recorrido completo repetido del mundo para cada combinación.
- Sólo se leen los datos recibidos por el cliente. Los contenedores no se abren, las celdas del mapa no se cargan, no hay transferencia. Un resultado vacío no prueba que el cofre del servidor esté vacío. Si se necesita un enlace activo, marque Connected: la búsqueda en sí lee el estado local.
- El primer partido local se almacena aquí; un nombre desconocido no cambia la búsqueda a la mochila. Ground también acepta 0; su FindDistance predeterminado 18, máximo 255. Estas son las características de este cliente.

<a name="uo-findtypesarrayex-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-findtypesarrayex-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.FindTypesArrayEx(new[] { 0x0EED }, new[] { -1 }, new[] { "backpack" }, false);
UO.Print("FindTypesArrayEx: " + Convert.ToString(result));
```

<a name="uo-findtypesarrayex-1-dos-gráficos-sobre-el-terreno---guión-directo"></a>
#### 1. Dos gráficos sobre el terreno - guión directo

**Parámetros y flujo de ejecución:**

- los tipos contienen oro 0x0EED y perla negra 0x0F7A; un color=-1 - cualquier hue, uno Ground - tierra. false no cambia nada en la tierra. Se aplican los límites de búsqueda actuales. ID, se genera el número de objetos y la suma de unidades.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0EED;
types[1] = 0x0F7A;
dynamic[] colors = new dynamic[checked((int)(0) + 1)];
colors[0] = -1;
dynamic[] containers = new dynamic[checked((int)(0) + 1)];
containers[0] = UO.Ground();
var first = UO.FindTypesArrayEx(types, colors, containers, false);
UO.Print(Hex(first));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

<a name="uo-findtypesarrayex-2-oro-en-la-mochila-y-en-el-suelo---función-de-guión"></a>
#### 2. Oro en la mochila y en el suelo - función de guión

**Parámetros y flujo de ejecución:**

- tipos - solo oro; colores: cualquiera hue. Contenedores - backpack y tierra; true incluye bolsas anidadas. Se generan objetos/pilas y unidades de ambas áreas y cada objeto se cuenta una vez.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(0) + 1)];
    types[0] = 0x0EED;
    dynamic[] colors = new dynamic[checked((int)(0) + 1)];
    colors[0] = -1;
    dynamic[] containers = new dynamic[checked((int)(1) + 1)];
    containers[0] = "backpack";
    containers[1] = UO.Ground();
    UO.FindTypesArrayEx(types, colors, containers, true);
    UO.Print(Convert.ToString(UO.FindCount()));
    UO.Print(Convert.ToString(UO.FindFullQuantity()));
    return null;
}
```

<a name="uo-findtypesarrayex-3-función-completa-con-lista-de-resultados-clase-de-secuencia-de-comandos"></a>
#### 3. Función completa con lista de resultados: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- SearchTypesIn(contenedor,firstType,secondType) devuelve una matriz<int>, mientras que el comando integrado devuelve un único int ID. La función completa anterior llena las matrices, busca recursivamente y copia inmediatamente GetFoundItems. Main comprueba cada ID almacenado y lo genera.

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
        var items = SearchTypesIn("backpack", 0x0EED, 0x0F7A);
        foreach (var item in items)
        {
            if (Truth(UO.IsObjectExists(item)))
            {
                UO.Print(Hex(item));
            }
        }

        return null;
    }

    dynamic SearchTypesIn(dynamic container, dynamic firstType, dynamic secondType)
    {
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = container;
        UO.FindTypesArrayEx(types, colors, containers, true);
        return UO.GetFoundItems();
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-findvertical"></a>
## UO.FindVertical

[Українська](UO-Topic-search#uo-findvertical) · [Русский](RU-UO-Topic-search#uo-findvertical) · [English](EN-UO-Topic-search#uo-findvertical) · [Deutsch](DE-UO-Topic-search#uo-findvertical) · [Français](FR-UO-Topic-search#uo-findvertical) · [Italiano](IT-UO-Topic-search#uo-findvertical) · [Español](ES-UO-Topic-search#uo-findvertical) · [繁體中文](ZH-TW-UO-Topic-search#uo-findvertical) · [日本語](JA-UO-Topic-search#uo-findvertical) · [한국어](KO-UO-Topic-search#uo-findvertical)

<a name="uo-findvertical-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.FindVertical();
void UO.FindVertical(object? arg0);
```

Lee o modifica la diferencia de altura permitida en la búsqueda predeterminada.

<a name="uo-findvertical-parámetros"></a>
### Parámetros

- `value` - Opcional int. Sin argumento - lectura; valor - configuración. El valor está limitado al rango 0..120; el negativo se convierte en 0 en lugar de sin límite. En el nuevo tiempo de ejecución: 2; el estado restaurado puede contener un valor diferente. El número fraccionario se trunca a cero; Las cadenas numéricas double/0x también son aceptables. Utilice int para evitar la conversión implícita.

<a name="uo-findvertical-valor-devuelto"></a>
### Valor devuelto

Sin argumentos: int - límite actual (diferencia en unidades mundiales Z), no encontrado ID, número de objetos o bool. 0 significa límite cero, no falla. Con valor: void - sin valor; esta no es true/false ni la configuración anterior. Una vez instalado, lea FindVertical() para averiguar el valor almacenado.

<a name="uo-findvertical-comportamiento"></a>
### Comportamiento

- Altura: abs(object.Z - jugador.Z), en ambos sentidos, incluido el borde. Para 0 solo es adecuado el mismo Z. Este no es el número del piso ni el número de celdas horizontales.
- La configuración se almacena en el tiempo de ejecución del script actual; sus procedimientos utilizan un solo valor. Los tiempos de ejecución independientes tienen configuraciones separadas. La lectura y la escritura no activan una búsqueda, no borran FindItem/FindCount/GetFoundItems, envían un paquete, mueven un carácter ni cargan objetos distantes.
- FindTypeEx y FindTypesArrayEx utilizan estos límites cuando buscan en el suelo, pero no dentro del contenedor. Los filtros restantes son type, hue, Ignore y la presencia de un objeto cargado. FindAtCoord ignora ambos límites. En comandos extendidos, la distancia explícita/maxZ puede anular la configuración; -1 en dichos parámetros significa tomar la configuración, en lugar de establecer la configuración en sí en -1. FindList también filtra Z cuando busca contenedores; la excepción de contenedor especificada no se aplica a él.
- Antes de buscar temporalmente, guarde el valor y restáurelo en Finalmente. La instalación no se cancela automáticamente. Finalmente funciona con finalización normal y se detecta un error de script; La parada de emergencia no se puede utilizar como mecanismo de limpieza.

<a name="uo-findvertical-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-findvertical-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.FindVertical();
UO.Print("FindVertical: " + Convert.ToString(result));
```

<a name="uo-findvertical-1-lectura-configuración-y-límite-de-rango-secuencia-de-comandos-directa"></a>
#### 1. Lectura, configuración y límite de rango: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- anterior guarda la configuración actual. value:=10 establece el límite normal; 1000 muestra el límite de 120. Print lee el resultado como una llamada separada sin argumento. Finalmente restaura lo anterior.

```csharp
var previous = UO.FindVertical();
try
{
    UO.FindVertical(10);
    UO.Print(Convert.ToString(UO.FindVertical()));
    UO.FindVertical(1000);
    UO.Print(Convert.ToString(UO.FindVertical()));
}
finally
{
    UO.FindVertical(previous);
}
```

<a name="uo-findvertical-2-búsqueda-temporal-en-el-terreno-función-de-secuencia-de-comandos"></a>
#### 2. Búsqueda temporal en el terreno: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- anterior guarda la configuración del código de llamada. 10 cambia solo FindVertical; el segundo límite sigue siendo el mismo. 0x0EED - gráficos dorados, -1 - cualquiera hue, Container=-1 - mundo, false - sin recursividad de contenedor. identificación - uno serial; != 0 comprueba la disponibilidad. FindCount cuenta objetos/pilas enteras. Finalmente restaura la configuración, no la lista de resultados.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindVertical();
    try
    {
        UO.FindVertical(10);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindVertical(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-findvertical-3-función-completa-countgroundinrange---clase-de-script"></a>
#### 3. Función completa CountGroundInRange - clase de script

**Parámetros y flujo de ejecución:**

- CountGroundInRange(graphic, radio, altura) almacena ambos límites, establece radio=5 y altura=10, busca graphic=0x0EED y devuelve FindCount(). Una pila se considera un objeto. La función completa se proporciona después de Main. Finalmente restablece ambos límites incluso al salir por retorno; el resultado de la búsqueda permanece disponible.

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```

---

<a name="uo-getfindedlist"></a>
## UO.GetFindedList

[Українська](UO-Topic-search#uo-getfindedlist) · [Русский](RU-UO-Topic-search#uo-getfindedlist) · [English](EN-UO-Topic-search#uo-getfindedlist) · [Deutsch](DE-UO-Topic-search#uo-getfindedlist) · [Français](FR-UO-Topic-search#uo-getfindedlist) · [Italiano](IT-UO-Topic-search#uo-getfindedlist) · [Español](ES-UO-Topic-search#uo-getfindedlist) · [繁體中文](ZH-TW-UO-Topic-search#uo-getfindedlist) · [日本語](JA-UO-Topic-search#uo-getfindedlist) · [한국어](KO-UO-Topic-search#uo-getfindedlist)

<a name="uo-getfindedlist-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetFindedList(object? arg0);
```

Crea una copia de la lista ID de la última búsqueda normal.

<a name="uo-getfindedlist-parámetros"></a>
### Parámetros

- `UserList`: argumento de compatibilidad requerido. En la implementación actual, no se completa ni se modifica: la lista se devuelve como resultado del comando. Puedes pasar 0. Para un formulario sin argumentos, utilice GetFoundItems.

<a name="uo-getfindedlist-valor-devuelto"></a>
### Valor devuelto

Array<int> es una matriz separada serial/ID en el último orden de búsqueda. Un Array vacío si no hubo coincidencias. No contiene graphic, hue ni Cantidad. Cambiar la matriz devuelta no edita la lista de búsqueda guardada.

<a name="uo-getfindedlist-comportamiento"></a>
### Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Matriz: matriz con índices que comienzan desde 0. Guárdalo en var, marca ArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: marque Exists(serial) antes de actuar.
- Los datos pertenecen a la última búsqueda normal de este script. FindType con argumentos 1–5, FindTypeEx, Count/CountEx/CountGround reemplaza los resultados. No se requieren comandos avanzados de caracteres filtrados para cambiar esta instantánea.
- Una nueva búsqueda sin coincidencias borra FindItem, FindCount y FindFullQuantity y borra GetFoundItems. La lectura de un resultado por sí sola no desencadena una nueva búsqueda.

<a name="uo-getfindedlist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getfindedlist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFindedList(0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getfindedlist-1-obtener-tamaño-de-lista---script-directo"></a>
#### 1. Obtener tamaño de lista - script directo

**Parámetros y flujo de ejecución:**

- El FindType habitual para el oro en la mochila está prefabricado. UserList=0 no es un parámetro de salida.
- Longitud: número de registros/ID. Esta no es la cantidad de Monto en pilas. La lista vacía da 0.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFindedList(0);
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getfindedlist-2-recorrer-todo-lo-encontrado-id---función-de-script"></a>
#### 2. Recorrer todo lo encontrado ID - función de script

**Parámetros y flujo de ejecución:**

- El FindType habitual para el oro en la mochila está prefabricado. UserList=0 no es un parámetro de salida.
- elementos [i] - numérico serial. Hex se utiliza sólo para salida. El bucle no accede al último índice.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFindedList(0);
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

<a name="uo-getfindedlist-3-verifique-el-primer-registro-antes-de-leer-clase-de-guión"></a>
#### 3. Verifique el primer registro antes de leer: clase de guión

**Parámetros y flujo de ejecución:**

- El FindType habitual para el oro en la mochila está prefabricado. UserList=0 no es un parámetro de salida.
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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFindedList(0);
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

---

<a name="uo-getfounditems"></a>
## UO.GetFoundItems

[Українська](UO-Topic-search#uo-getfounditems) · [Русский](RU-UO-Topic-search#uo-getfounditems) · [English](EN-UO-Topic-search#uo-getfounditems) · [Deutsch](DE-UO-Topic-search#uo-getfounditems) · [Français](FR-UO-Topic-search#uo-getfounditems) · [Italiano](IT-UO-Topic-search#uo-getfounditems) · [Español](ES-UO-Topic-search#uo-getfounditems) · [繁體中文](ZH-TW-UO-Topic-search#uo-getfounditems) · [日本語](JA-UO-Topic-search#uo-getfounditems) · [한국어](KO-UO-Topic-search#uo-getfounditems)

<a name="uo-getfounditems-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetFoundItems();
```

Crea una copia de la lista ID de la última búsqueda normal.

<a name="uo-getfounditems-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getfounditems-valor-devuelto"></a>
### Valor devuelto

Array<int> es una matriz separada serial/ID en el último orden de búsqueda. Un Array vacío si no hubo coincidencias. No contiene graphic, hue ni Cantidad. Cambiar la matriz devuelta no edita la lista de búsqueda guardada.

<a name="uo-getfounditems-comportamiento"></a>
### Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Matriz: matriz con índices que comienzan desde 0. Guárdalo en var, marca ArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: marque Exists(serial) antes de actuar.
- Los datos pertenecen a la última búsqueda normal de este script. FindType con argumentos 1–5, FindTypeEx, Count/CountEx/CountGround reemplaza los resultados. No se requieren comandos avanzados de caracteres filtrados para cambiar esta instantánea.
- Una nueva búsqueda sin coincidencias borra FindItem, FindCount y FindFullQuantity y borra GetFoundItems. La lectura de un resultado por sí sola no desencadena una nueva búsqueda.

<a name="uo-getfounditems-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getfounditems-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
UO.FindType(0x0EED, -1, "backpack");
object? result = UO.GetFoundItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getfounditems-1-obtener-tamaño-de-lista---script-directo"></a>
#### 1. Obtener tamaño de lista - script directo

**Parámetros y flujo de ejecución:**

- El FindType habitual para el oro en la mochila está prefabricado. No hay parámetros.
- Longitud: número de registros/ID. Esta no es la cantidad de Monto en pilas. La lista vacía da 0.

```csharp
var found = UO.FindType(0x0EED, -1, "backpack");
var items = UO.GetFoundItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getfounditems-2-recorrer-todo-lo-encontrado-id---función-de-script"></a>
#### 2. Recorrer todo lo encontrado ID - función de script

**Parámetros y flujo de ejecución:**

- El FindType habitual para el oro en la mochila está prefabricado. No hay parámetros.
- elementos [i] - numérico serial. Hex se utiliza sólo para salida. El bucle no accede al último índice.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindType(0x0EED, -1, "backpack");
    var items = UO.GetFoundItems();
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

<a name="uo-getfounditems-3-verifique-el-primer-registro-antes-de-leer-clase-de-guión"></a>
#### 3. Verifique el primer registro antes de leer: clase de guión

**Parámetros y flujo de ejecución:**

- El FindType habitual para el oro en la mochila está prefabricado. No hay parámetros.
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
        var found = UO.FindType(0x0EED, -1, "backpack");
        var items = UO.GetFoundItems();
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

---

<a name="uo-getignorelist"></a>
## UO.GetIgnoreList

[Українська](UO-Topic-search#uo-getignorelist) · [Русский](RU-UO-Topic-search#uo-getignorelist) · [English](EN-UO-Topic-search#uo-getignorelist) · [Deutsch](DE-UO-Topic-search#uo-getignorelist) · [Français](FR-UO-Topic-search#uo-getignorelist) · [Italiano](IT-UO-Topic-search#uo-getignorelist) · [Español](ES-UO-Topic-search#uo-getignorelist) · [繁體中文](ZH-TW-UO-Topic-search#uo-getignorelist) · [日本語](JA-UO-Topic-search#uo-getignorelist) · [한국어](KO-UO-Topic-search#uo-getignorelist)

<a name="uo-getignorelist-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetIgnoreList();
```

Muestra ID específico agregado al filtro serial a través de Ignore. Ayuda a comprobar qué elementos ya han sido procesados ​​y están excluidos de la investigación. Las reglas nombradas type/hue de AddIgnoreList no están incluidas en esta matriz.

<a name="uo-getignorelist-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getignorelist-valor-devuelto"></a>
### Valor devuelto

Matriz<int> - serial de la lista Ignore en orden ascendente de numérico ID. Matriz vacía cuando la lista está vacía. Es posible que ID ya no exista en el mundo; Estas son reglas de búsqueda, no una lista de elementos visibles.

<a name="uo-getignorelist-comportamiento"></a>
### Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Matriz: matriz con índices que comienzan desde 0. Guárdalo en var, marca ArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: marque Exists(serial) antes de actuar.
- En el cliente, el conjunto pertenece al estado general de los scripts del perfil. La matriz es una copia: IgnoreOff(serial) borra una excepción, IgnoreReset borra todas serial. No desactivan las reglas seleccionadas type/hue; requieren SelectIgnoreList, DeleteIgnoreList o ClearIgnoreList. GetContent/GetEquipment y GetWorldItems sin argumentos no aplican este filtro por sí mismos.

<a name="uo-getignorelist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getignorelist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetIgnoreList();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getignorelist-1-obtener-tamaño-de-lista---script-directo"></a>
#### 1. Obtener tamaño de lista - script directo

**Parámetros y flujo de ejecución:**

- No hay parámetros; Se lee una instantánea de las excepciones serial obvias. Una matriz vacía no significa que falten las reglas nombradas type/hue.
- Longitud: número de registros/ID. Esta no es la cantidad de Monto en pilas. La lista vacía da 0.

```csharp
var items = UO.GetIgnoreList();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getignorelist-2-recorrer-todo-lo-encontrado-id---función-de-script"></a>
#### 2. Recorrer todo lo encontrado ID - función de script

**Parámetros y flujo de ejecución:**

- No hay parámetros; Se lee una instantánea de las excepciones serial obvias. Una matriz vacía no significa que falten las reglas nombradas type/hue.
- elementos [i] - numérico serial. Hex se utiliza sólo para salida. El bucle no accede al último índice.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetIgnoreList();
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

<a name="uo-getignorelist-3-verifique-el-primer-registro-antes-de-leer-clase-de-guión"></a>
#### 3. Verifique el primer registro antes de leer: clase de guión

**Parámetros y flujo de ejecución:**

- No hay parámetros; Se lee una instantánea de las excepciones serial obvias. Una matriz vacía no significa que falten las reglas nombradas type/hue.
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
        var items = UO.GetIgnoreList();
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

---

<a name="uo-getworlditems"></a>
## UO.GetWorldItems

[Українська](UO-Topic-search#uo-getworlditems) · [Русский](RU-UO-Topic-search#uo-getworlditems) · [English](EN-UO-Topic-search#uo-getworlditems) · [Deutsch](DE-UO-Topic-search#uo-getworlditems) · [Français](FR-UO-Topic-search#uo-getworlditems) · [Italiano](IT-UO-Topic-search#uo-getworlditems) · [Español](ES-UO-Topic-search#uo-getworlditems) · [繁體中文](ZH-TW-UO-Topic-search#uo-getworlditems) · [日本語](JA-UO-Topic-search#uo-getworlditems) · [한국어](KO-UO-Topic-search#uo-getworlditems)

<a name="uo-getworlditems-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetWorldItems();
dynamic UO.GetWorldItems(object? arg0);
dynamic UO.GetWorldItems(object? arg0, object? arg1);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.GetWorldItems(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Devuelve una matriz ID de elementos del mundo o el contenedor seleccionado.

<a name="uo-getworlditems-parámetros"></a>
### Parámetros

- `type` - Primer argumento de la forma filtrada: graphic/type, -1 o 0xFFFF - cualquiera. Esto no es serial. Sin todos los argumentos, se utiliza un formulario separado sin filtrado.
- `color` - Tono; predeterminado - 1, cualquier color. 0xFFFF también acepta cualquier hue.
- `distance` — Radio en celdas a lo largo de X/Y. Valor negativo o ausencia de uso FindDistance; 0 significa la misma celda. Para un contenedor, se verifica la distancia al contenedor, no su X/Y interno.
- `container`: predeterminado a tierra. ground, numérico 0/1 y sus cuerdas están rectificadas. backpack, my y numérico -1 son el contenido directo de la mochila. Serie/cadena hexadecimal/alias del contenedor: su contenido directo; self selecciona elementos cuyo padre es un carácter. Un nombre desconocido y una mochila perdida dan un conjunto vacío, no un terreno.
- `nearest` — Predeterminado false. true ordena por distancia y luego por número serial. Para un contenedor, la distancia para todos los resultados es la misma.
- `maxZ` — Diferencia de altura permitida con respecto a self. Valor negativo o ausencia de uso FindVertical; 0 requiere la misma altura. En un contenedor, se toma la altura del propio contenedor.

<a name="uo-getworlditems-valor-devuelto"></a>
### Valor devuelto

Matriz<int> - serial/ID elementos, no type, coordenadas o Cantidad. Una matriz vacía sin coincidencias. GetWorldItems() devuelve todos los elementos cargados fuera de los contenedores sin Ignore/range/height; GetWorldItems(type,...) usa los filtros enumerados y Ignore. NPC/jugadores no están incluidos de ninguna forma.

<a name="uo-getworlditems-comportamiento"></a>
### Comportamiento

- Se leen los datos ya descargados por el cliente. El comando no abre el contenedor, no mueve elementos ni descarga objetos de todo el servidor.
- Matriz: matriz con índices que comienzan desde 0. Guárdalo en var, marca ArrayLength antes de acceder. Los elementos pueden desaparecer del mundo después de tomar una instantánea: marque Exists(serial) antes de actuar.
- La foto FindItem/FindCount/GetFoundItems no cambia. El equipo no abre el contenedor ni revisa las bolsas cerradas.
- Para desactivar las restricciones, -1 no es suficiente: esta es la selección de la configuración actual, no el radio infinito. Especifique la distancia no negativa deseada/maxZ o utilice el formulario sin argumentos para todos los elementos terrestres cargados.

<a name="uo-getworlditems-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getworlditems-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetWorldItems();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getworlditems-1-cuente-todos-los-elementos-terrestres-cargados-guión-directo"></a>
#### 1. Cuente todos los elementos terrestres cargados: guión directo

**Parámetros y flujo de ejecución:**

- Sin parámetros: formulario especial sin filtros.
- El resultado no significa todos los elementos del mapa o del servidor. Ignore no se aplica aquí.

```csharp
var items = UO.GetWorldItems();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getworlditems-2-encuentre-la-pila-más-cercana-del-tipo-y-color-deseado-función-de-script"></a>
#### 2. Encuentre la pila más cercana del tipo y color deseado: función de script

**Parámetros y flujo de ejecución:**

- type=0x0EED — dorado, color=-1 — cualquiera; distancia=5, contenedor=ground, más cercano=true, maxZ=3.
- La primera entrada es el elemento no ignorable que más se acerca; la distancia no controla las paredes ni conlleva accesibilidad.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var items = UO.GetWorldItems(0x0EED, -1, 5, "ground", true, 3);
    if (Truth(ArrayLength(items) > 0))
    {
        var item = items[0];
        if (Truth(UO.Exists(item)))
        {
            UO.Print("Nearest ID: 0x" + Hex(item));
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworlditems-3-contar-el-contenido-directo-de-la-mochila---clase-de-guión"></a>
#### 3. Contar el contenido directo de la mochila - clase de guión

**Parámetros y flujo de ejecución:**

- Cualquier type/color; my selecciona una mochila. La distancia 20 y la diferencia Z 255 se refieren al contenedor. false conserva el orden original.
- Se cuentan los artículos directos, no las unidades apiladas ni el contenido de las bolsas encajadas. Sin mochila, se devuelve un Array vacío.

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
        var items = UO.GetWorldItems(-1, -1, 20, "my", false, 255);
        UO.Print(Convert.ToString(ArrayLength(items)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
