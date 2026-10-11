[Українська](UO-Topic-world-geometry) · [Русский](RU-UO-Topic-world-geometry) · [English](EN-UO-Topic-world-geometry) · [Deutsch](DE-UO-Topic-world-geometry) · [Français](FR-UO-Topic-world-geometry) · [Italiano](IT-UO-Topic-world-geometry) · [Español](ES-UO-Topic-world-geometry) · [繁體中文](ZH-TW-UO-Topic-world-geometry) · [日本語](JA-UO-Topic-world-geometry) · [한국어](KO-UO-Topic-world-geometry)

# Mundo y geometría

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

Coordenadas, distancias, línea de visión, capacidad para cruzar el país y datos de mapas. Obtener una ruta se describe por separado en Movimiento.

## Secciones

| Tema | Comandos y explicaciones |
| --- | --- |
| X / Y / Z | [UO.GetX](ES-UO-Topic-world-geometry#uo-getx) · [UO.GetY](ES-UO-Topic-world-geometry#uo-gety) · [UO.GetZ](ES-UO-Topic-world-geometry#uo-getz) |
| Distance | [UO.GetDistance](ES-UO-Topic-world-geometry#uo-getdistance) · [UO.Dist](ES-UO-Topic-world-geometry#uo-dist) |
| LOS | [UO.CheckLOS](ES-UO-Topic-world-geometry#uo-checklos) · [UO.LOSOptions](ES-UO-Topic-world-geometry#uo-losoptions) |
| World Number | [UO.WorldNum](ES-UO-Topic-world-geometry-Part-2#uo-worldnum) |
| World Cells | [UO.GetWorldCell](ES-UO-Topic-world-geometry#uo-getworldcell) · [UO.GetWorldTilesArray](ES-UO-Topic-world-geometry#uo-getworldtilesarray) |
| Passability | [UO.IsWorldCellPassable](ES-UO-Topic-world-geometry#uo-isworldcellpassable) · [UO.GetNextStepZ](ES-UO-Topic-world-geometry#uo-getnextstepz) |
| Surface Z | [UO.GetSurfaceZ](ES-UO-Topic-world-geometry#uo-getsurfacez) |
| Map Cells | [UO.GetMapCell](ES-UO-Topic-world-geometry#uo-getmapcell) |
| Land Tiles | [UO.GetLandTileAt](ES-UO-Topic-world-geometry#uo-getlandtileat) · [UO.GetLandTileData](ES-UO-Topic-world-geometry#uo-getlandtiledata) · [UO.GetLandTilesArray](ES-UO-Topic-world-geometry#uo-getlandtilesarray) · [UO.GetLandTilesArrayEx](ES-UO-Topic-world-geometry#uo-getlandtilesarrayex) |
| Static Tiles | [UO.GetStaticTileAt](ES-UO-Topic-world-geometry#uo-getstatictileat) · [UO.GetStaticTileData](ES-UO-Topic-world-geometry#uo-getstatictiledata) · [UO.GetStaticTiles](ES-UO-Topic-world-geometry#uo-getstatictiles) · [UO.GetStaticTilesArray](ES-UO-Topic-world-geometry#uo-getstatictilesarray) · [UO.GetStaticTilesArrayEx](ES-UO-Topic-world-geometry#uo-getstatictilesarrayex) |
| Tile Flags | [UO.GetTileFlags](ES-UO-Topic-world-geometry#uo-gettileflags) · [UO.ConvertIntegerToFlags](ES-UO-Topic-world-geometry#uo-convertintegertoflags) |
| Tile Height | [UO.GetTileHeight](ES-UO-Topic-world-geometry#uo-gettileheight) |
| Tile Layer | [UO.GetTileLayer](ES-UO-Topic-world-geometry#uo-gettilelayer) |
| Tile Name | [UO.GetTileName](ES-UO-Topic-world-geometry#uo-gettilename) |
| Water Tiles | [UO.IsWaterTile](ES-UO-Topic-world-geometry#uo-iswatertile) |
| Tree Tiles | [UO.IsTreeTile](ES-UO-Topic-world-geometry#uo-istreetile) |
| Mine Tiles | [UO.IsMineTile](ES-UO-Topic-world-geometry#uo-isminetile) |

<a id="все-команды-темы"></a>
## Todos los comandos del tema

### X / Y / Z

[UO.X](ES-UO-Topic-world-geometry-Part-2#uo-x) · [UO.Y](ES-UO-Topic-world-geometry-Part-2#uo-y) · [UO.Z](ES-UO-Topic-world-geometry-Part-2#uo-z) · [UO.GetX](ES-UO-Topic-world-geometry#uo-getx) · [UO.GetY](ES-UO-Topic-world-geometry#uo-gety) · [UO.GetZ](ES-UO-Topic-world-geometry#uo-getz)

### Distancia

[UO.Dist](ES-UO-Topic-world-geometry#uo-dist) · [UO.GetDistance](ES-UO-Topic-world-geometry#uo-getdistance)

### LOS

[UO.CheckLOS](ES-UO-Topic-world-geometry#uo-checklos) · [UO.LOSOptions](ES-UO-Topic-world-geometry#uo-losoptions)

### Número mundial

[UO.WorldNum](ES-UO-Topic-world-geometry-Part-2#uo-worldnum) · [UO.GetWorldNum](ES-UO-Topic-world-geometry#uo-getworldnum)

### Células mundiales / Pasabilidad

[UO.GetWorldCell](ES-UO-Topic-world-geometry#uo-getworldcell) · [UO.GetMapCell](ES-UO-Topic-world-geometry#uo-getmapcell) · [UO.IsWorldCellPassable](ES-UO-Topic-world-geometry#uo-isworldcellpassable) · [UO.GetSurfaceZ](ES-UO-Topic-world-geometry#uo-getsurfacez) · [UO.GetNextStepZ](ES-UO-Topic-world-geometry#uo-getnextstepz) · [UO.GetWorldTilesArray](ES-UO-Topic-world-geometry#uo-getworldtilesarray)

### Azulejos de tierra

[UO.GetLandscapeTile](ES-UO-Topic-world-geometry#uo-getlandscapetile) · [UO.GetLandTileAt](ES-UO-Topic-world-geometry#uo-getlandtileat) · [UO.GetLandTileData](ES-UO-Topic-world-geometry#uo-getlandtiledata) · [UO.GetLandTilesArray](ES-UO-Topic-world-geometry#uo-getlandtilesarray) · [UO.GetLandTilesArrayEx](ES-UO-Topic-world-geometry#uo-getlandtilesarrayex)

### Azulejos estáticos

[UO.GetStaticArt](ES-UO-Topic-world-geometry#uo-getstaticart) · [UO.GetStaticTileAt](ES-UO-Topic-world-geometry#uo-getstatictileat) · [UO.GetStaticTileData](ES-UO-Topic-world-geometry#uo-getstatictiledata) · [UO.GetStaticTiles](ES-UO-Topic-world-geometry#uo-getstatictiles) · [UO.GetStaticTilesArray](ES-UO-Topic-world-geometry#uo-getstatictilesarray) · [UO.GetStaticTilesArrayEx](ES-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [UO.ReadStaticsXY](ES-UO-Topic-world-geometry#uo-readstaticsxy) · [UO.PrivateGetTile](ES-UO-Topic-world-geometry#uo-privategettile) · [UO.GetTileXYM](ES-UO-Topic-world-geometry#uo-gettilexym) · [UO.GetLayerCount](ES-UO-Topic-world-geometry#uo-getlayercount)

### Propiedades del mosaico

[UO.GetTileFlags](ES-UO-Topic-world-geometry#uo-gettileflags) · [UO.GetTileHeight](ES-UO-Topic-world-geometry#uo-gettileheight) · [UO.GetTileLayer](ES-UO-Topic-world-geometry#uo-gettilelayer) · [UO.GetTileName](ES-UO-Topic-world-geometry#uo-gettilename) · [UO.IsWaterTile](ES-UO-Topic-world-geometry#uo-iswatertile) · [UO.IsTreeTile](ES-UO-Topic-world-geometry#uo-istreetile) · [UO.IsMineTile](ES-UO-Topic-world-geometry#uo-isminetile) · [UO.ConvertIntegerToFlags](ES-UO-Topic-world-geometry#uo-convertintegertoflags)

### Estática del cliente

[UO.AddUserStatic](ES-UO-Topic-world-geometry#uo-adduserstatic) · [UO.ClearUserStatics](ES-UO-Topic-world-geometry#uo-clearuserstatics) · [UO.GetUserStatic](ES-UO-Topic-world-geometry#uo-getuserstatic) · [UO.GetUserStatics](ES-UO-Topic-world-geometry#uo-getuserstatics) · [UO.RemoveUserStatic](ES-UO-Topic-world-geometry-Part-2#uo-removeuserstatic) · [UO.UserStaticExists](ES-UO-Topic-world-geometry-Part-2#uo-userstaticexists)

## Ejemplos sobre el tema.

Cada tarjeta de comando tiene varios escenarios independientes: código directo, funciones y clases. A continuación se muestran escenarios breves seleccionados; restricciones y análisis completos están en las cartas.

### UO.GetDistance

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-world-geometry#uo-getdistance)

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### UO.IsWorldCellPassable

[Parámetros, resultado y todos los escenarios](ES-UO-Topic-world-geometry#uo-isworldcellpassable)

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Partes de la referencia

[1](ES-UO-Topic-world-geometry) · [2](ES-UO-Topic-world-geometry-Part-2)

## Referencia completa de comandos

---

<a name="uo-adduserstatic"></a>
## UO.AddUserStatic

[Українська](UO-Topic-world-geometry#uo-adduserstatic) · [Русский](RU-UO-Topic-world-geometry#uo-adduserstatic) · [English](EN-UO-Topic-world-geometry#uo-adduserstatic) · [Deutsch](DE-UO-Topic-world-geometry#uo-adduserstatic) · [Français](FR-UO-Topic-world-geometry#uo-adduserstatic) · [Italiano](IT-UO-Topic-world-geometry#uo-adduserstatic) · [Español](ES-UO-Topic-world-geometry#uo-adduserstatic) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-adduserstatic) · [日本語](JA-UO-Topic-world-geometry#uo-adduserstatic) · [한국어](KO-UO-Topic-world-geometry#uo-adduserstatic)

<a name="uo-adduserstatic-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.AddUserStatic(object? arg0, object? arg1);
int UO.AddUserStatic(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Agrega una entrada estática personalizada al estado del script local. El graphic numérico se utiliza para la verificación de obstáculos locales mediante el buscador de ruta; el objeto no se crea en el servidor. Una llamada de dos argumentos con texto sin numerar conserva los valores heredados y no agrega estática al buscador de ruta.

<a name="uo-adduserstatic-parámetros"></a>
### Parámetros

- `StaticItem`: valor numérico graphic o de texto heredado.
- `WorldNum` - índice de la tarjeta para grabación o estática local.
- `graphic` — ID estático de `0` a `65535`.
- `z` — altura. Cuando se agrega al buscador de rutas, el valor se limita al rango firmado byte.
- `hue` - hue; cuando se agrega, se limita al rango de `0` a `65535`.
- `map` — índice del mapa; para el procesamiento del administrador, el rango está limitado a `0`–`255`.
- `x` — Estática personalizada del Mundo X; int. El administrador acepta coordenadas dentro del mapa cargado actualmente.
- `y` — Estática personalizada del Mundo Y; int. El administrador acepta coordenadas dentro del mapa cargado actualmente.

<a name="uo-adduserstatic-valor-devuelto"></a>
### Valor devuelto

Positivo ID de la entrada creada. Para la forma de seis parámetros, `graphic`, `x`, `y` o `map` negativos, así como `graphic` encima de `65535` dan como resultado `-1`. ID se puede pasar a `UO.UserStaticExists`, `UO.RemoveUserStatic` o usarse para verificar/eliminar un registro heredado. El ID devuelto por sí solo no confirma que la estática será visible o aplicada en el servidor.

<a name="uo-adduserstatic-comportamiento"></a>
### Comportamiento

- - `UO.AddUserStatic('tree', 0)`: dado que `tree` no es un número, guarda un par de valores originales como un registro heredado en el estado de ejecución; Pathfinder no lo usa.
- Una llamada de dos parámetros con el numérico graphic agrega la estática de ese graphic a las coordenadas actuales del personaje, con los `z` y hue `0` del personaje.
- La llamada de seis parámetros agrega una estática con el graphic, las coordenadas, la altitud, el hue y el mapa dados. Pathfinding solo lo tiene en cuenta en el mapa activo y de acuerdo con las banderas graphic en los datos del mosaico del cliente.

Estas entradas son locales para el cliente de script: no crean un objeto de juego, no realizan una solicitud de red ni modifican datos de fragmentos.

<a name="uo-adduserstatic-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-adduserstatic-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-adduserstatic-1-guarde-el-par-como-datos-heredados-el-texto-staticitem-no-crea-un-obstáculo-para-el-buscador-de-caminos---guión-directo"></a>
#### 1. Guarde el par como datos heredados; El texto StaticItem no crea un obstáculo para el buscador de caminos. - guión directo

**Parámetros y flujo de ejecución:**

- Guarde el par como datos heredados; El texto StaticItem no crea un obstáculo para el buscador de caminos.

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

<a name="uo-adduserstatic-2-el-número-graphic-se-agrega-a-la-posición-del-personaje-en-el-mapa-actual---función-de-guión"></a>
#### 2. El número graphic se agrega a la posición del personaje en el mapa actual. - función de guión

**Parámetros y flujo de ejecución:**

- El número graphic se agrega a la posición del personaje en el mapa actual.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

<a name="uo-adduserstatic-3-agregue-explícitamente-graphic-estático-local-a-la-posición-especificada-y-al-mapa-especificado---clase-de-guión"></a>
#### 3. Agregue explícitamente graphic estático local a la posición especificada y al mapa especificado. - clase de guión

**Parámetros y flujo de ejecución:**

- Agregue explícitamente graphic estático local a la posición especificada y al mapa especificado.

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```

---

<a name="uo-checklos"></a>
## UO.CheckLOS

[Українська](UO-Topic-world-geometry#uo-checklos) · [Русский](RU-UO-Topic-world-geometry#uo-checklos) · [English](EN-UO-Topic-world-geometry#uo-checklos) · [Deutsch](DE-UO-Topic-world-geometry#uo-checklos) · [Français](FR-UO-Topic-world-geometry#uo-checklos) · [Italiano](IT-UO-Topic-world-geometry#uo-checklos) · [Español](ES-UO-Topic-world-geometry#uo-checklos) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-checklos) · [日本語](JA-UO-Topic-world-geometry#uo-checklos) · [한국어](KO-UO-Topic-world-geometry#uo-checklos)

<a name="uo-checklos-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.CheckLOS(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Comprueba la transitabilidad local de una línea entre dos puntos del mapa mediante CheckPortableLineOfSight.

<a name="uo-checklos-parámetros"></a>
### Parámetros

- `Xfrom` — Fuente X: 0...65535.
- `Yfrom` — Fuente Y: 0...65535.
- `Zfrom` — Z inicial, int.
- `Xto` - Final X: 0..65535.
- `Yto` - Final Y: 0..65535.
- `Zto` — Z final, int.
- `WorldNum` - 0..255. Un haz de longitud distinta de cero lee solo el _world.Map/World.Map actualmente cargado: a través de CheckWorldStep necesitas WorldNum == _world.MapIndex y un Player.Pathfinder en vivo. Otra faceta no se carga ni se solicita; no hay mapa/personaje/buscatrazos o el paso no está disponible - 0. Excluir X/Y idéntico omite todo el ciclo de celdas: con X/Y en 0..65535, WorldNum en 0..255 y abs(Zfrom-Zto)<=20 devuelve 1 incluso sin una tarjeta cargada o con un número de tarjeta diferente. Esta no es una prueba de geometría o accesibilidad. El resultado es una solución de servidor local, no LOS.

<a name="uo-checklos-valor-devuelto"></a>
### Valor devuelto

int 1 — el rayo local ha alcanzado X/Y y la altura final difiere de Zto en no más de 20; 0: coordenadas, obstáculo o límite de verificación no válidos.

<a name="uo-checklos-comportamiento"></a>
### Comportamiento

- El haz viaja mediante el algoritmo de Bresenham, con un máximo de pasos 4096. En cada celda, se tienen en cuenta BadLocations, CheckWorldStep y la altura devuelta.
- Cuando LosOptions != 0 adicionalmente se usa CheckLosCell; El bit 0x100 comprueba ambos cuadrados laterales de la diagonal. La verificación de geometría local no valida las reglas LOS específicas del servidor y no mueve nada.
- Menor byte (valor & 0xFF) selecciona el algoritmo 1..4; otros valores del menor byte en CheckLosCell usan el algoritmo 3. Los algoritmos 1/2 bloquean Muro e Intransitable, 3 además NoShoot y 4 habilita NoShoot solo con 0x200 y permite obstáculos de ventana solo con 0x400. El bit 0x100 además verifica ambas celdas laterales de cada paso de haz diagonal para cualquier algoritmo seleccionado. value=0 desactiva las comprobaciones adicionales CheckLosCell/diagonal, pero BadLocations y CheckWorldStep permanecen. Por ejemplo, 4+0x100+0x200+0x400 selecciona personalizado con tres indicadores; setter conserva el algoritmo int original, no normalizado.
- Un haz de longitud distinta de cero lee solo el _world.Map/World.Map actualmente cargado: a través de CheckWorldStep necesitas WorldNum == _world.MapIndex y un Player.Pathfinder en vivo. Otra faceta no se carga ni se solicita; no hay mapa/personaje/buscatrazos o el paso no está disponible - 0. Excluir X/Y idéntico omite todo el ciclo de celdas: con X/Y en 0..65535, WorldNum en 0..255 y abs(Zfrom-Zto)<=20 devuelve 1 incluso sin una tarjeta cargada o con un número de tarjeta diferente. Esta no es una prueba de geometría o accesibilidad. El resultado es una solución de servidor local, no LOS.
- CheckLosCell omite el Land/Static/Multi/Item cargado de una celda. Bloques de tierra intransitables con abs(rayZ-land.Z)<=20. Los indicadores Estático/Multi/Elemento solo son válidos en el rango mosaico.Z-2 .. mosaico.Z+max(1,Height)+2; La ventana personalizada permitida se omite hasta que se marca Muro/Intransitable/NoShoot. El haz X/Y utiliza Bresenham, pasos máximos de 4096; Z se toma de las superficies CheckWorldStep, no se interpola a Zto, la tolerancia de altura final es 20.

<a name="uo-checklos-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-checklos-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.CheckLOS(UO.X(), UO.Y(), UO.Z(), UO.X() + 1, UO.Y(), UO.Z(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-checklos-1-línea-en-la-celda-actual---guión-directo"></a>
#### 1. Línea en la celda actual - guión directo

**Parámetros y flujo de ejecución:**

- Puntos idénticos pasan dentro de X/Y/mapa aceptable.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum());
UO.Print(Convert.ToString(visible));
```

<a name="uo-checklos-2-comprobando-celda-adyacente---función-de-script"></a>
#### 2. Comprobando celda adyacente - función de script

**Parámetros y flujo de ejecución:**

- La altura y la permeabilidad de la celda vecina se leen en el mapa local.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var clear = UO.CheckLOS(x, y, z, x + 1, y, z, UO.WorldNum());
    UO.Print(Convert.ToString(clear));
    return null;
}
```

<a name="uo-checklos-3-coordenada-no-válida-clase-de-script"></a>
#### 3. Coordenada no válida: clase de script

**Parámetros y flujo de ejecución:**

- Se rechaza una X negativa con un resultado de 0 sin pasar por el mapa.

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
        var clear = UO.CheckLOS(-1, 0, 0, 0, 0, 0, 0);
        UO.Print(Convert.ToString(clear));
        return null;
    }
}
```

---

<a name="uo-clearuserstatics"></a>
## UO.ClearUserStatics

[Українська](UO-Topic-world-geometry#uo-clearuserstatics) · [Русский](RU-UO-Topic-world-geometry#uo-clearuserstatics) · [English](EN-UO-Topic-world-geometry#uo-clearuserstatics) · [Deutsch](DE-UO-Topic-world-geometry#uo-clearuserstatics) · [Français](FR-UO-Topic-world-geometry#uo-clearuserstatics) · [Italiano](IT-UO-Topic-world-geometry#uo-clearuserstatics) · [Español](ES-UO-Topic-world-geometry#uo-clearuserstatics) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-clearuserstatics) · [日本語](JA-UO-Topic-world-geometry#uo-clearuserstatics) · [한국어](KO-UO-Topic-world-geometry#uo-clearuserstatics)

<a name="uo-clearuserstatics-firmas-de-c"></a>
### Firmas de C#

```csharp
void UO.ClearUserStatics();
```

Elimina todas las entradas de tiempo de ejecución estáticas del usuario y los objetos del administrador estático local.

<a name="uo-clearuserstatics-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-clearuserstatics-valor-devuelto"></a>
### Valor devuelto

void: sin valor de retorno.

<a name="uo-clearuserstatics-comportamiento"></a>
### Comportamiento

- Los objetos State.UserStatics y Manager se borran. Los archivos de mapas cargados y los elementos reales del servidor no se eliminan.

<a name="uo-clearuserstatics-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-clearuserstatics-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El comando es una instrucción independiente. El mensaje anterior indica el inicio de la llamada y no confirma una acción del servidor.

```csharp
UO.Print("Calling UO.ClearUserStatics");
UO.ClearUserStatics();
```

<a name="uo-clearuserstatics-1-estado-claro-guión-directo"></a>
#### 1. Estado claro: guión directo

**Parámetros y flujo de ejecución:**

- Elimina todas las entradas de tiempo de ejecución estáticas del usuario y los objetos del administrador estático local.

```csharp
UO.ClearUserStatics();
```

<a name="uo-clearuserstatics-2-borrar-después-de-la-configuración-función-de-script"></a>
#### 2. Borrar después de la configuración: función de script

**Parámetros y flujo de ejecución:**

- Agregue una estática local en la celda actual y luego elimine todas las estáticas personalizadas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var localStatic = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.WorldNum());
    UO.ClearUserStatics();
    return null;
}
```

<a name="uo-clearuserstatics-3-volver-a-purgar-clase-de-secuencia-de-comandos"></a>
#### 3. Volver a purgar: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Borrar un conjunto vacío es aceptable y no crea una nueva configuración.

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
        UO.ClearUserStatics();
        UO.ClearUserStatics();
        return null;
    }
}
```

---

<a name="uo-convertintegertoflags"></a>
## UO.ConvertIntegerToFlags

[Українська](UO-Topic-world-geometry#uo-convertintegertoflags) · [Русский](RU-UO-Topic-world-geometry#uo-convertintegertoflags) · [English](EN-UO-Topic-world-geometry#uo-convertintegertoflags) · [Deutsch](DE-UO-Topic-world-geometry#uo-convertintegertoflags) · [Français](FR-UO-Topic-world-geometry#uo-convertintegertoflags) · [Italiano](IT-UO-Topic-world-geometry#uo-convertintegertoflags) · [Español](ES-UO-Topic-world-geometry#uo-convertintegertoflags) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-convertintegertoflags) · [日本語](JA-UO-Topic-world-geometry#uo-convertintegertoflags) · [한국어](KO-UO-Topic-world-geometry#uo-convertintegertoflags)

<a name="uo-convertintegertoflags-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.ConvertIntegerToFlags(object? arg0, object? arg1);
```

Analiza una máscara numérica de indicadores de mosaicos en una matriz de nombres de enumeración TileFlag.

<a name="uo-convertintegertoflags-parámetros"></a>
### Parámetros

- `Group` - int: solo 1 o 2 habilitan la conversión; cualquier otro valor da como resultado una matriz vacía.
- `Value`: una máscara que Arg convierte en un int de bit 32 con signo, luego el puente conduce a ulong. Para indicadores de bits 64 altos, este formulario no conserva la máscara completa.

<a name="uo-convertintegertoflags-valor-devuelto"></a>
### Valor devuelto

Matriz de cadenas denominadas distintas de cero TileFlag cuyos bits están completamente presentes en la máscara. La máscara 0 produce una matriz vacía.

<a name="uo-convertintegertoflags-comportamiento"></a>
### Comportamiento

- Los grupos 1 y 2 usan el mismo Enum.GetValues<TileFlag> en lugar de directorios diferentes. Esta es una transformación de máscara local; Tiledata no se solicita.
- El registro API usa object?, pero el despachador Arg(1) envía int. El signo negativo int se extiende cuando se transmite a ulong. GetTileFlags también devuelve solo los bits 32 bajos con la firma int: este par compatible no proporciona el contrato completo de datos de mosaico de 64 bits.

<a name="uo-convertintegertoflags-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-convertintegertoflags-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ConvertIntegerToFlags(1, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-convertintegertoflags-1-máscara-nula---guión-directo"></a>
#### 1. Máscara nula - guión directo

**Parámetros y flujo de ejecución:**

- No hay ningún indicador distinto de cero en la máscara 0.

```csharp
var flags = UO.ConvertIntegerToFlags(1,0);
UO.Print(Convert.ToString(ArrayLength(flags)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-convertintegertoflags-2-máscara-de-bits-bajos-función-de-secuencia-de-comandos"></a>
#### 2. Máscara de bits bajos: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- La matriz contiene los nombres reales TileFlag de la máscara seleccionada.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var flags = UO.ConvertIntegerToFlags(2, 1);
    for (int i = (int)(0); i <= ArrayLength(flags) - 1; i += (int)(1))
    {
        UO.Print(flags[i]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-convertintegertoflags-3-grupo-no-válido-clase-de-secuencia-de-comandos"></a>
#### 3. Grupo no válido: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Este comando no acepta el grupo 0 y devuelve una matriz vacía.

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
        var flags = UO.ConvertIntegerToFlags(0, 1);
        UO.Print(Convert.ToString(ArrayLength(flags)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-dist"></a>
## UO.Dist

[Українська](UO-Topic-world-geometry#uo-dist) · [Русский](RU-UO-Topic-world-geometry#uo-dist) · [English](EN-UO-Topic-world-geometry#uo-dist) · [Deutsch](DE-UO-Topic-world-geometry#uo-dist) · [Français](FR-UO-Topic-world-geometry#uo-dist) · [Italiano](IT-UO-Topic-world-geometry#uo-dist) · [Español](ES-UO-Topic-world-geometry#uo-dist) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-dist) · [日本語](JA-UO-Topic-world-geometry#uo-dist) · [한국어](KO-UO-Topic-world-geometry#uo-dist)

<a name="uo-dist-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.Dist(object? arg0, object? arg1, object? arg2, object? arg3);
```

Calcula la distancia en celdas entre dos puntos del mundo: la mayor de las diferencias absolutas entre X e Y.

<a name="uo-dist-parámetros"></a>
### Parámetros

- `Xfrom` — Coordenada X del punto de partida.
- `Yfrom` — Coordenada Y del punto de partida.
- `Xto`: la coordenada de asignación X.
- `Yto`: la coordenada de asignación Y.

<a name="uo-dist-valor-devuelto"></a>
### Valor devuelto

int — distancia en celdas, no negativa para coordenadas válidas. 0 significa lo mismo XY, 1 - una celda. Esta es una cantidad, no una señal de éxito. Una distancia de comparación separada <= 2 devuelve bool true o false; la distancia en sí sigue siendo int.

<a name="uo-dist-comportamiento"></a>
### Comportamiento

- Calcule solo coordenadas: sin lotes, sin esperas, sin carga de mapas, sin verificación de obstáculos, sin Z, sin mapa mundial. El equipo no busca una ruta transitable y no garantiza la consecución del objetivo. Los puntos deben pertenecer al mismo sistema de coordenadas; Evitar obstáculos puede alargar el camino.
- Se necesitan los cuatro parámetros. Envíe las coordenadas mundiales int en el rango documentado 0...65535. object? en la firma indica un adaptador universal, no el ID del artículo. Estos comandos no tienen valores predeterminados, coordenadas dentro del cofre, quinto Z y sobrecarga con un objeto.
- Fórmula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Cuando reorganizas los puntos, el resultado es el mismo. Esta no es la distancia euclidiana, ni la suma de las diferencias, ni el número de pasos al sortear un obstáculo.

<a name="uo-dist-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-dist-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.Dist(100, 100, 103, 104);
UO.Print("Dist: " + Convert.ToString(result));
```

<a name="uo-dist-1-cálculo-directo---guión-directo"></a>
#### 1. Cálculo directo - guión directo

**Parámetros y flujo de ejecución:**

- De (100,100) a (103,104): las diferencias absolutas son 3 y 4, con un máximo de 4. Principal regresa int 4.
- int — distancia en celdas, no negativa para coordenadas válidas. 0 significa lo mismo XY, 1 - una celda. Esta es una cantidad, no una señal de éxito. Una distancia de comparación separada <= 2 devuelve bool true o false; la distancia en sí sigue siendo int.
- Fórmula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Cuando reorganizas los puntos, el resultado es el mismo. Esta no es la distancia euclidiana, ni la suma de las diferencias, ni el número de pasos al sortear un obstáculo.

```csharp
return UO.Dist(100,100,103,104);
```

<a name="uo-dist-2-comprobar-correctamente-el-resultado-es-función-del-script"></a>
#### 2. Comprobar correctamente el resultado es función del script

**Parámetros y flujo de ejecución:**

- De (100,100) a (101,99) la distancia es 1. Una comparación separada de la distancia<=2 da true=1. Main devuelve "1:1": la primera unidad es la distancia, la segunda es el resultado lógico de la comparación.
- int — distancia en celdas, no negativa para coordenadas válidas. 0 significa lo mismo XY, 1 - una celda. Esta es una cantidad, no una señal de éxito. Una distancia de comparación separada <= 2 devuelve bool true o false; la distancia en sí sigue siendo int.
- Fórmula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Cuando reorganizas los puntos, el resultado es el mismo. Esta no es la distancia euclidiana, ni la suma de las diferencias, ni el número de pasos al sortear un obstáculo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.Dist(100, 100, 101, 99);
    var close = distance <= 2;
    return Convert.ToString(distance) + ":" + Convert.ToString(close);
    return null;
}
```

<a name="uo-dist-3-análisis-completo-del-script-clase-de-script"></a>
#### 3. Análisis completo del script: clase de script

**Parámetros y flujo de ejecución:**

- UO.Dist devuelve 4. RebuildTileDistance calcula las diferencias mediante Abs, las compara y devuelve la mayor, al igual que 4. Principal devuelve "4:4". El asistente se muestra completamente en el ejemplo y no es un comando más del motor.
- int — distancia en celdas, no negativa para coordenadas válidas. 0 significa lo mismo XY, 1 - una celda. Esta es una cantidad, no una señal de éxito. Una distancia de comparación separada <= 2 devuelve bool true o false; la distancia en sí sigue siendo int.
- Fórmula: Max(Abs(Xto-Xfrom), Abs(Yto-Yfrom)). Cuando reorganizas los puntos, el resultado es el mismo. Esta no es la distancia euclidiana, ni la suma de las diferencias, ni el número de pasos al sortear un obstáculo.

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
        var actual = UO.Dist(100, 100, 103, 104);
        var rebuilt = RebuildTileDistance(100, 100, 103, 104);
        return Convert.ToString(actual) + ":" + Convert.ToString(rebuilt);
        return null;
    }

    dynamic RebuildTileDistance(dynamic Xfrom, dynamic Yfrom, dynamic Xto, dynamic Yto)
    {
        var dx = Math.Abs(Xto - Xfrom);
        var dy = Math.Abs(Yto - Yfrom);
        if (Truth(dx > dy))
        {
            return dx;
        }

        return dy;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getdistance"></a>
## UO.GetDistance

[Українська](UO-Topic-world-geometry#uo-getdistance) · [Русский](RU-UO-Topic-world-geometry#uo-getdistance) · [English](EN-UO-Topic-world-geometry#uo-getdistance) · [Deutsch](DE-UO-Topic-world-geometry#uo-getdistance) · [Français](FR-UO-Topic-world-geometry#uo-getdistance) · [Italiano](IT-UO-Topic-world-geometry#uo-getdistance) · [Español](ES-UO-Topic-world-geometry#uo-getdistance) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getdistance) · [日本語](JA-UO-Topic-world-geometry#uo-getdistance) · [한국어](KO-UO-Topic-world-geometry#uo-getdistance)

<a name="uo-getdistance-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetDistance(object? arg0);
int UO.GetDistance(object? arg0, object? arg1);
int UO.GetDistance(object? arg0, object? arg1, object? arg2);
int UO.GetDistance(object? arg0, object? arg1, object? arg2, object? arg3);
```

Mide la distancia en celdas en función de las diferencias máximas X/Y. Esta es una estimación geométrica sin búsqueda de caminos.

<a name="uo-getdistance-parámetros"></a>
### Parámetros

- `id` — Un argumento: serial o el alias del objeto cargado, la distancia a la que desea llegar.
- `ObjID` — Un argumento: serial o el alias del objeto cargado, la distancia a la que desea llegar.
- `x` — Dos argumentos: destino mundial. El comienzo es GetX(self), GetY(self).
- `y` — Dos argumentos: destino mundial. El comienzo es GetX(self), GetY(self).
- `id1` — En forma de tres argumentos, el serial/alias del objeto cuyas coordenadas sirven como origen.
- `x1` — En forma de cuatro argumentos, las coordenadas del origen. No se necesita ningún objeto para este formulario.
- `y1` — En forma de cuatro argumentos, las coordenadas del origen. No se necesita ningún objeto para este formulario.
- `x2` — En formularios con tres/cuatro argumentos, las coordenadas finales. No los confundas con serial del segundo objeto.
- `y2` — En formularios con tres/cuatro argumentos, las coordenadas finales. No los confundas con serial del segundo objeto.

<a name="uo-getdistance-valor-devuelto"></a>
### Valor devuelto

int - max(abs(x2-x1), abs(y2-y1)): horizontal, vertical y diagonal a una celda adyacente tienen una distancia 1. No se tienen en cuenta la altura Z ni los obstáculos. Para la incógnita serial, la forma de un argumento devuelve 0; para un objeto existente en ausencia de un carácter: 65535. Para id1 desconocido, el formulario de tres argumentos usa (0,0), así que verifique Exists(id1) primero.

<a name="uo-getdistance-comportamiento"></a>
### Comportamiento

- La forma de un solo objeto utiliza el centro de rango actual World.RangeSize y la última posición en la cola de pasos de la mafia en movimiento. Durante el movimiento, el resultado puede diferir del cálculo realizado mediante GetX/GetY.
- Los formularios de coordenadas funcionan con números pasados. Para las coordenadas del juego, use el rango 0..65535; Los valores int extremos y el desbordamiento de diferencia no son coordenadas admitidas.
- El equipo no promete que el objetivo sea alcanzable. Para moverse, necesita MoveXY/NewMoveXY y verificar su resultado; Las paredes pueden hacer que el camino sea más largo.

<a name="uo-getdistance-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getdistance-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetDistance("lasttarget");
UO.Print("GetDistance: " + Convert.ToString(result));
```

<a name="uo-getdistance-1-comprobar-el-alcance-hasta-el-objetivo-guión-directo"></a>
#### 1. Comprobar el alcance hasta el objetivo: guión directo

**Parámetros y flujo de ejecución:**

- El objetivo es serial, no type. La comprobación Exists evita que el cero de un objeto desconocido se confunda con un objetivo cercano.
- distancia<=2 comprueba el rango X/Y. La visibilidad y la transitabilidad se comprueban por separado.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.Exists(target)))
{
    var distance = UO.GetDistance(target);
    if (Truth(distance <= 2))
    {
        UO.Print("Target is within two tiles");
    }
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getdistance-2-distancia-entre-dos-puntos---función-de-script"></a>
#### 2. Distancia entre dos puntos - función de script

**Parámetros y flujo de ejecución:**

- x1=100, y1=200, x2=103, y2=204. Las diferencias son 3 y 4.
- El resultado es 4, no 7 ni el euclidiano 5.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var distance = UO.GetDistance(100, 200, 103, 204);
    UO.Print(Convert.ToString(distance));
    return null;
}
```

<a name="uo-getdistance-3-comienza-desde-un-objeto-y-desde-tu-personaje---clase-de-script"></a>
#### 3. Comienza desde un objeto y desde tu personaje - clase de script

**Parámetros y flujo de ejecución:**

- Los dos argumentos x/y usan la posición actual self. Los tres argumentos id1/x2/y2 le permiten especificar explícitamente el objeto inicial.
- En una posición constante, ambas cantidades son iguales a 3. Las coordenadas deben permanecer dentro de los límites del mapa.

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
        var x = UO.GetX() + 3;
        var y = UO.GetY() + 1;
        var fromSelf = UO.GetDistance(x, y);
        var fromObject = UO.GetDistance("self", x, y);
        UO.Print(Convert.ToString(fromSelf) + " / " + Convert.ToString(fromObject));
        return null;
    }
}
```

---

<a name="uo-getlandtileat"></a>
## UO.GetLandTileAt

[Українська](UO-Topic-world-geometry#uo-getlandtileat) · [Русский](RU-UO-Topic-world-geometry#uo-getlandtileat) · [English](EN-UO-Topic-world-geometry#uo-getlandtileat) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlandtileat) · [Français](FR-UO-Topic-world-geometry#uo-getlandtileat) · [Italiano](IT-UO-Topic-world-geometry#uo-getlandtileat) · [Español](ES-UO-Topic-world-geometry#uo-getlandtileat) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlandtileat) · [日本語](JA-UO-Topic-world-geometry#uo-getlandtileat) · [한국어](KO-UO-Topic-world-geometry#uo-getlandtileat)

<a name="uo-getlandtileat-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetLandTileAt(object? arg0, object? arg1);
dynamic UO.GetLandTileAt(object? arg0, object? arg1, object? arg2);
```

Devuelve el registro de terreno extendido de la celda seleccionada.

<a name="uo-getlandtileat-parámetros"></a>
### Parámetros

- `x` — Celda X del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `y` — Celda Y del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `map` — Número de tarjeta. Si este argumento no está presente en el formulario seleccionado, se utiliza el mapa actual. El cliente real sólo lee mosaicos del mapa actualmente cargado.

<a name="uo-getlandtileat-valor-devuelto"></a>
### Valor devuelto

Matriz de campos 11 de un registro; los índices comienzan con 0:

- `[0] kind` — string: "tierra", "estático" o "object".
- `[1] serial` - int: serial elemento dinámico; para tierra/estático es 0.
- `[2] graphic` - int: gráficos type.
- `[3] x`, `[4] y` - int: coordenadas mundiales de la celda.
- `[5] z` - int: la altura de la base en el mundo.
- `[6] hue` - int: color, cerca del suelo 0.
- `[7] flags` - int: bajo 32 bits de indicadores de datos de mosaico.
- `[8] name` - string: nombre de Tiledata.
- `[9] layer` - int: capa de equipo de Tiledata, cerca del suelo 0; no es un índice estático.
- `[10] height` - int: altura graphic desde los datos del mosaico, cerca del suelo 0; no la coordenada Z.

Una matriz vacía `[]` significa que no hay entrada o que hay una tarjeta/celda inaccesible. Para GetStaticTileAt, un índice negativo/demasiado grande también produce `[]`; El desbordamiento del índice no selecciona la entrada de otra persona.

<a name="uo-getlandtileat-comportamiento"></a>
### Comportamiento

- Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin ese mensaje.
- Los índices de matriz comienzan con 0. Marque ArrayLength antes de leer el campo. Z representa la altitud mundial; la capa es la propiedad del equipo de Tiledata y el índice es el número de serie de la entrada de la celda.

<a name="uo-getlandtileat-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getlandtileat-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetLandTileAt(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandtileat-1-lea-type-z-y-capas-por-separado-guión-directo"></a>
#### 1. Lea type, Z y capas por separado: guión directo

**Parámetros y flujo de ejecución:**

- x/y — posición del carácter; la tarjeta se baja y se selecciona automáticamente. Para GetStaticTileAt index=0 significa la primera entrada.
- Los campos [2], [5], [9] tienen significados diferentes; todos se leen solo después de verificar la longitud de 11.

```csharp
var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtileat-2-obtener-nombre-y-altura-graphic---función-de-script"></a>
#### 2. Obtener nombre y altura graphic - función de script

**Parámetros y flujo de ejecución:**

- Se utilizan las mismas coordenadas; GetStaticTileAt lee índice=0.
- mosaico[8] es la cadena del título, mosaico[10] es la dimensión de altura de los datos del mosaico, no la base Z.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtileat-3-preparar-objetivo-por-type-y-coordenadas---clase-de-escenario"></a>
#### 3. Preparar objetivo por type y coordenadas - clase de escenario

**Parámetros y flujo de ejecución:**

- WaitTargetTile recibe graphic, x, y, z de los campos 2…5.
- Esto es sólo una preparación para el próximo objetivo. El ejemplo no activa una herramienta o hechizo. serial=0 para estática no debe pasarse como ID del elemento.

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
        var tile = UO.GetLandTileAt(UO.GetX(), UO.GetY());
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlandtiledata"></a>
## UO.GetLandTileData

[Українська](UO-Topic-world-geometry#uo-getlandtiledata) · [Русский](RU-UO-Topic-world-geometry#uo-getlandtiledata) · [English](EN-UO-Topic-world-geometry#uo-getlandtiledata) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlandtiledata) · [Français](FR-UO-Topic-world-geometry#uo-getlandtiledata) · [Italiano](IT-UO-Topic-world-geometry#uo-getlandtiledata) · [Español](ES-UO-Topic-world-geometry#uo-getlandtiledata) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlandtiledata) · [日本語](JA-UO-Topic-world-geometry#uo-getlandtiledata) · [한국어](KO-UO-Topic-world-geometry#uo-getlandtiledata)

<a name="uo-getlandtiledata-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetLandTileData(object? arg0);
```

Lee el registro de referencia terrestre extendido de Tiledata.

<a name="uo-getlandtiledata-parámetros"></a>
### Parámetros

- `Tile` es una entrada Gráfico/type, no serial ni un índice dentro de una celda. La tabla de terreno la elige el propio nombre del equipo.

<a name="uo-getlandtiledata-valor-devuelto"></a>
### Valor devuelto

Matriz de campos 7 para graphic válido. Todos los campos int excepto el nombre (string):

- `[0] graphic` — graphic/type registros.
- `[1] flags`: bits de bandera 32 de orden inferior.
- `[2] name`: nombre de Tiledata (string).
- `[3] texId` - ID texturas del suelo.
- `[4] wet` — 1 si se instala húmedo, en caso contrario 0.
- `[5] impassable` — 1 si es intransitable, en caso contrario 0.
- `[6] noDiagonal` — 1 si noDiagonal, en caso contrario 0.

Para un graphic no válido no hay propiedades de referencia: se devuelve una matriz corta `[переданный graphic, 0, ""]`. Verifique la extensión completa antes de leer las propiedades. Este no es un registro de Pascal ni una lista de objetos.

<a name="uo-getlandtiledata-comportamiento"></a>
### Comportamiento

- El comando lee datos de mosaicos y no requiere un elemento con ese graphic en el mundo. Las banderas describen el recurso; el resultado no reemplaza una verificación de ruta completa.

<a name="uo-getlandtiledata-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getlandtiledata-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetLandTileData(0x0003);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandtiledata-1-leer-nombre-de-entrada---guión-directo"></a>
#### 1. Leer nombre de entrada - guión directo

**Parámetros y flujo de ejecución:**

- El mosaico es el número graphic de la tabla seleccionada.
- data[2] contiene el nombre. La verificación de longitud separa una entrada completa de una entrada corta de un graphic no válido.

```csharp
var data = UO.GetLandTileData(0x0003);
if (Truth(ArrayLength(data) == 7))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtiledata-2-verificar-indicador-booleano-individual-función-de-secuencia-de-comandos"></a>
#### 2. Verificar indicador booleano individual: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- data[5] es un campo separado e intransitable: 1 (condición cumplida), 0 (condición no cumplida).
- Esta verificación no tiene en cuenta otros objetos en la celda ni las habilidades del personaje.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var data = UO.GetLandTileData(0x0003);
    if (Truth(ArrayLength(data) == 7))
    {
        if (Truth(data[5]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtiledata-3-imprimir-graphic-y-la-máscara-de-bandera-general---clase-de-script"></a>
#### 3. Imprimir graphic y la máscara de bandera general - clase de script

**Parámetros y flujo de ejecución:**

- data[0] repite el graphic transmitido, data[1] es una máscara de bandera general.
- La máscara puede contener varios bits al mismo tiempo; su valor numérico no es serial.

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
        var data = UO.GetLandTileData(0x0003);
        if (Truth(ArrayLength(data) == 7))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlandtilesarray"></a>
## UO.GetLandTilesArray

[Українська](UO-Topic-world-geometry#uo-getlandtilesarray) · [Русский](RU-UO-Topic-world-geometry#uo-getlandtilesarray) · [English](EN-UO-Topic-world-geometry#uo-getlandtilesarray) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlandtilesarray) · [Français](FR-UO-Topic-world-geometry#uo-getlandtilesarray) · [Italiano](IT-UO-Topic-world-geometry#uo-getlandtilesarray) · [Español](ES-UO-Topic-world-geometry#uo-getlandtilesarray) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlandtilesarray) · [日本語](JA-UO-Topic-world-geometry#uo-getlandtilesarray) · [한국어](KO-UO-Topic-world-geometry#uo-getlandtilesarray)

<a name="uo-getlandtilesarray-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetLandTilesArray(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Busca mosaicos de tierra en graphic/type en un rectángulo.

<a name="uo-getlandtilesarray-parámetros"></a>
### Parámetros

- `Xmin` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `Ymin` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `Xmax` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `Ymax` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `WorldNum` — Mapa/faceta 0..255; utilice UO.WorldNum(). Otro mapa muestra una matriz vacía. Si el mapa cambia entre fragmentos, el resultado parcial se descarta.
- `TileType` - Un mosaico graphic/type, generalmente 0..65535; esto no es serial. 0 es exactamente graphic 0, -1 no significa ningún type. Un type que no coincide da un resultado en blanco.

<a name="uo-getlandtilesarray-valor-devuelto"></a>
### Valor devuelto

Matriz de entradas [graphic, X, Y, Z]; todos los campos int. graphic - type de la tierra, Z - su fundamento. No hay coincidencias: matriz vacía. La cantidad es ArrayLength(resultado), no el resultado en sí. Los índices comienzan con 0. Este no es un registro bool, serial o Pascal; no hay un séptimo parámetro de salida.

<a name="uo-getlandtilesarray-comportamiento"></a>
### Comportamiento

- Se leen los datos locales. La búsqueda no cambia FindItem/FindCount y no realiza un movimiento, objetivo o comando de red.
- Orden: X ascendente, dentro de X - Y ascendente. Los registros de una celda conservan el orden del puente; no está ordenado por distancia o altura.
- La búsqueda se procesa en fragmentos de hasta 32 celdas con un presupuesto flexible de aproximadamente 1 ms. La cancelación se comprueba entre raciones. Una celda compleja o una lectura en frío pueden exceder el presupuesto. Es mejor dividir un área grande; El mundo puede cambiar mientras se lee.

<a name="uo-getlandtilesarray-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getlandtilesarray-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetLandTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0003);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandtilesarray-1-buscar-cerca-de-un-personaje---guión-directo"></a>
#### 1. Buscar cerca de un personaje - guión directo

**Parámetros y flujo de ejecución:**

- x/y - posición self, mapa - mapa actual. La región 3×3 incluye los límites. En el ejemplo se transmiten dos type, en forma normal uno. Cambie las muestras para adaptarlas a sus recursos; este es un objeto graphic, no un objeto ID.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetLandTilesArray(x, y, x + 2, y + 2, map, 0x0003);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getlandtilesarray-2-ángulos-reorganizados-y-salida-de-todos-los-campos-función-de-script"></a>
#### 2. Ángulos reorganizados y salida de todos los campos: función de script

**Parámetros y flujo de ejecución:**

- La región 2×2 se transfiere del ángulo mayor al menor. El propio algoritmo normaliza los límites. fila - un registro; PrintTile se declara en su totalidad y solo formatea números, sin mover nada. graphic - type, x/y - coordenadas, z - altura, hue - color. Para terrenos se pasa un condicional hue=0: no hay campo de color en el registro de terrenos.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetLandTilesArray(x + 1, y + 1, x, y, map, 0x0003);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], 0);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtilesarray-3-volver-a-sondear-con-límite-de-reintentos-clase-de-secuencia-de-comandos"></a>
#### 3. Volver a sondear con límite de reintentos: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- No más de tres búsquedas por celda; entre intentos WaitAsync(250). Cada llamada crea un nuevo resultado. La longitud cero significa que no hay coincidencias ahora, en lugar de que el objeto desaparezca permanentemente del servidor.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetLandTilesArray(x, y, x, y, map, 0x0003);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlandtilesarrayex"></a>
## UO.GetLandTilesArrayEx

[Українська](UO-Topic-world-geometry#uo-getlandtilesarrayex) · [Русский](RU-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [English](EN-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [Français](FR-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [Italiano](IT-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [Español](ES-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [日本語](JA-UO-Topic-world-geometry#uo-getlandtilesarrayex) · [한국어](KO-UO-Topic-world-geometry#uo-getlandtilesarrayex)

<a name="uo-getlandtilesarrayex-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetLandTilesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Busca mosaicos de tierra en graphic/type en un rectángulo.

<a name="uo-getlandtilesarrayex-parámetros"></a>
### Parámetros

- `Xmin` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `Ymin` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `Xmax` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `Ymax` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `WorldNum` — Mapa/faceta 0..255; utilice UO.WorldNum(). Otro mapa muestra una matriz vacía. Si el mapa cambia entre fragmentos, el resultado parcial se descarta.
- `TileTypes` — Matriz de números graphic/type; cada type coincidente está activado. Repetir type no duplica las entradas. El escalar también se toma como uno type. Matriz vacía lo significa todo type; una matriz de uno 0 busca solo 0.

<a name="uo-getlandtilesarrayex-valor-devuelto"></a>
### Valor devuelto

Matriz de entradas [graphic, X, Y, Z]; todos los campos int. graphic - type de la tierra, Z - su fundamento. No hay coincidencias: matriz vacía. La cantidad es ArrayLength(resultado), no el resultado en sí. Los índices comienzan con 0. Este no es un registro bool, serial o Pascal; no hay un séptimo parámetro de salida.

<a name="uo-getlandtilesarrayex-comportamiento"></a>
### Comportamiento

- Se leen los datos locales. La búsqueda no cambia FindItem/FindCount y no realiza un movimiento, objetivo o comando de red.
- Orden: X ascendente, dentro de X - Y ascendente. Los registros de una celda conservan el orden del puente; no está ordenado por distancia o altura.
- La búsqueda se procesa en fragmentos de hasta 32 celdas con un presupuesto flexible de aproximadamente 1 ms. La cancelación se comprueba entre raciones. Una celda compleja o una lectura en frío pueden exceder el presupuesto. Es mejor dividir un área grande; El mundo puede cambiar mientras se lee.

<a name="uo-getlandtilesarrayex-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getlandtilesarrayex-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetLandTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0003 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandtilesarrayex-1-buscar-cerca-de-un-personaje---guión-directo"></a>
#### 1. Buscar cerca de un personaje - guión directo

**Parámetros y flujo de ejecución:**

- x/y - posición self, mapa - mapa actual. La región 3×3 incluye los límites. En el ejemplo se transmiten dos type, en forma normal uno. Cambie las muestras para adaptarlas a sus recursos; este es un objeto graphic, no un objeto ID.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0003;
types[1] = 0x0004;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetLandTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getlandtilesarrayex-2-ángulos-reorganizados-y-salida-de-todos-los-campos-función-de-script"></a>
#### 2. Ángulos reorganizados y salida de todos los campos: función de script

**Parámetros y flujo de ejecución:**

- La región 2×2 se transfiere del ángulo mayor al menor. El propio algoritmo normaliza los límites. fila - un registro; PrintTile se declara en su totalidad y solo formatea números, sin mover nada. graphic - type, x/y - coordenadas, z - altura, hue - color. Para terrenos se pasa un condicional hue=0: no hay campo de color en el registro de terrenos.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0003;
    types[1] = 0x0004;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetLandTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], 0);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandtilesarrayex-3-volver-a-sondear-con-límite-de-reintentos-clase-de-secuencia-de-comandos"></a>
#### 3. Volver a sondear con límite de reintentos: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- No más de tres búsquedas por celda; entre intentos WaitAsync(250). Cada llamada crea un nuevo resultado. La longitud cero significa que no hay coincidencias ahora, en lugar de que el objeto desaparezca permanentemente del servidor.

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
        types[0] = 0x0003;
        types[1] = 0x0004;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetLandTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlandscapetile"></a>
## UO.GetLandscapeTile

[Українська](UO-Topic-world-geometry#uo-getlandscapetile) · [Русский](RU-UO-Topic-world-geometry#uo-getlandscapetile) · [English](EN-UO-Topic-world-geometry#uo-getlandscapetile) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlandscapetile) · [Français](FR-UO-Topic-world-geometry#uo-getlandscapetile) · [Italiano](IT-UO-Topic-world-geometry#uo-getlandscapetile) · [Español](ES-UO-Topic-world-geometry#uo-getlandscapetile) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlandscapetile) · [日本語](JA-UO-Topic-world-geometry#uo-getlandscapetile) · [한국어](KO-UO-Topic-world-geometry#uo-getlandscapetile)

<a name="uo-getlandscapetile-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetLandscapeTile(object? arg0, object? arg1, object? arg2);
```

Lee la tierra de una celda de la tarjeta actual.

<a name="uo-getlandscapetile-parámetros"></a>
### Parámetros

- `x` — Celda X del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `y` — Celda Y del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `map` — Número de tarjeta. Si este argumento no está presente en el formulario seleccionado, se utiliza el mapa actual. El cliente real sólo lee mosaicos del mapa actualmente cargado.

<a name="uo-getlandscapetile-valor-devuelto"></a>
### Valor devuelto

Conjunto de tres tierras int: `[0] graphic` - type; `[1] z` — altitud mundial de la tierra; `[2] flags`: bits bajos de 32 de indicadores de datos de mosaico. Si la tarjeta/loseta no está disponible o no hay tierra, se devuelve una matriz vacía `[]`. Este es un registro plano, no una lista de tres mosaicos.

<a name="uo-getlandscapetile-comportamiento"></a>
### Comportamiento

- Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin ese mensaje.
- Los índices de matriz comienzan con 0. Marque ArrayLength antes de leer el campo. Z representa la altitud mundial; la capa es la propiedad del equipo de Tiledata y el índice es el número de serie de la entrada de la celda.

<a name="uo-getlandscapetile-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getlandscapetile-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlandscapetile-1-mostrar-el-terreno-debajo-del-personaje---guión-directo"></a>
#### 1. Mostrar el terreno debajo del personaje - guión directo

**Parámetros y flujo de ejecución:**

- x/y se toman de la posición del personaje; map=WorldNum() selecciona el mapa actual.
- La presencia de tres campos se verifica antes de la indexación; tierra[0] - graphic, tierra[1] - Z.

```csharp
var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(land) >= 3))
{
    UO.Print("Graphic: " + Convert.ToString(land[0]));
    UO.Print("Ground Z: " + Convert.ToString(land[1]));
}
else
{
    UO.Print("Land is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandscapetile-2-comparar-la-altura-de-la-celda-vecina---función-de-script"></a>
#### 2. Comparar la altura de la celda vecina - función de script

**Parámetros y flujo de ejecución:**

- x+1 es una celda vecina, y y el mapa se conservan.
- deltaZ compara terreno y carácter. Esta no es una prueba de pasabilidad: los puentes y la estática se cuentan por separado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        var deltaZ = land[1] - UO.GetZ();
        UO.Print("Ground height difference: " + Convert.ToString(deltaZ));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlandscapetile-3-lea-el-nombre-de-la-tierra-encontrada---clase-de-escenario"></a>
#### 3. Lea el nombre de la tierra encontrada - clase de escenario

**Parámetros y flujo de ejecución:**

- grupo=0 selecciona terreno; tierra[0] — graphic.
- GetTileName devuelve texto, mientras que GetLandscapeTile devuelve una matriz.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var name = UO.GetTileName(0, land[0]);
            UO.Print(name);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getlayercount"></a>
## UO.GetLayerCount

[Українська](UO-Topic-world-geometry#uo-getlayercount) · [Русский](RU-UO-Topic-world-geometry#uo-getlayercount) · [English](EN-UO-Topic-world-geometry#uo-getlayercount) · [Deutsch](DE-UO-Topic-world-geometry#uo-getlayercount) · [Français](FR-UO-Topic-world-geometry#uo-getlayercount) · [Italiano](IT-UO-Topic-world-geometry#uo-getlayercount) · [Español](ES-UO-Topic-world-geometry#uo-getlayercount) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getlayercount) · [日本語](JA-UO-Topic-world-geometry#uo-getlayercount) · [한국어](KO-UO-Topic-world-geometry#uo-getlayercount)

<a name="uo-getlayercount-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetLayerCount(object? arg0, object? arg1, object? arg2);
```

Cuenta registros de geometría no terrestre en una celda.

<a name="uo-getlayercount-parámetros"></a>
### Parámetros

- `X` — Coordenada mundial X de la celda del mapa actual, no la posición en el gump.
- `Y` — Coordenada mundial Y de la celda del mapa actual.
- `WorldNum` — Número de tarjeta/faceta; utilice UO.WorldNum(). Sólo se lee la tarjeta actualmente cargada.

<a name="uo-getlayercount-valor-devuelto"></a>
### Valor devuelto

int — número de triples graphic/Z/hue recibidos por GetStaticTiles. En el cliente actual, se tienen en cuenta Estático, Múltiple y Artículo: varios registros de la misma altura se cuentan por separado. Un cuadrado vacío/otra carta da 0. Este no es el número de capa de equipo, el número de pisos, el número de alturas únicas o bool.

<a name="uo-getlayercount-comportamiento"></a>
### Comportamiento

- El comando lee el mapa local y no activa movimiento ni objetivo. Una celda fuera del tamaño del mapa no se reemplaza por una celda en una columna adyacente.
- La altura de Z, graphic/type, el color de hue, las banderas y la capa de equipo tienen diferentes significados. Nulo graphic o Z=0 pueden ser datos válidos; consulte el formulario de resultados.
- La composición corresponde a ReadStaticsXY, no a GetLayer o ObjAtLayer. Este cliente incluye elementos dinámicos y piezas múltiples.

<a name="uo-getlayercount-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getlayercount-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getlayercount-1-contar-registros-bajo-un-carácter---guión-directo"></a>
#### 1. Contar registros bajo un carácter - guión directo

**Parámetros y flujo de ejecución:**

- recuento: número de registros de celda; 1 significa una entrada, no un éxito lógico.

```csharp
var count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print("Tile records: " + Convert.ToString(count));
```

<a name="uo-getlayercount-2-verificar-celda-adyacente---función-de-script"></a>
#### 2. Verificar celda adyacente - función de script

**Parámetros y flujo de ejecución:**

- La ausencia de registros no prueba el paso de tierra. La presencia de una grabación tampoco prueba que se trate de una pared.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var count = UO.GetLayerCount(x, y, UO.WorldNum());
    if (Truth(count > 0))
    {
        UO.Print("Non-land geometry exists: " + Convert.ToString(count));
    }
    else
    {
        UO.Print("No loaded non-land records");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getlayercount-3-comparar-el-contenido-de-dos-capas-de-mapa-clase-de-secuencia-de-comandos"></a>
#### 3. Comparar el contenido de dos capas de mapa: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Se verifican las celdas actuales y vecinas en el mismo mundo. El número de capas no es su altura o graphic.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int world = UO.WorldNum();
        int land = UO.GetLayerCount(x, y, world);
        int nearby = UO.GetLayerCount(x + 1, y, world);
        UO.Print($"Layers here: {land}; adjacent tile: {nearby}");
        return null;
    }
}
```

---

<a name="uo-getmapcell"></a>
## UO.GetMapCell

[Українська](UO-Topic-world-geometry#uo-getmapcell) · [Русский](RU-UO-Topic-world-geometry#uo-getmapcell) · [English](EN-UO-Topic-world-geometry#uo-getmapcell) · [Deutsch](DE-UO-Topic-world-geometry#uo-getmapcell) · [Français](FR-UO-Topic-world-geometry#uo-getmapcell) · [Italiano](IT-UO-Topic-world-geometry#uo-getmapcell) · [Español](ES-UO-Topic-world-geometry#uo-getmapcell) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getmapcell) · [日本語](JA-UO-Topic-world-geometry#uo-getmapcell) · [한국어](KO-UO-Topic-world-geometry#uo-getmapcell)

<a name="uo-getmapcell-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetMapCell(object? arg0, object? arg1, object? arg2);
```

Lee graphic, altura y banderas de tierra en un cuadrado del mapa.

<a name="uo-getmapcell-parámetros"></a>
### Parámetros

- `X` — Coordenada mundial X de la celda del mapa actual, no la posición en el gump.
- `Y` — Coordenada mundial Y de la celda del mapa actual.
- `WorldNum` — Número de tarjeta/faceta; utilice UO.WorldNum(). Sólo se lee la tarjeta actualmente cargada.

<a name="uo-getmapcell-valor-devuelto"></a>
### Valor devuelto

Conjunto de tres int: [0] graphic/type tierras, [1] tierras de bases mundiales Z, [2] bits menores 32 de banderas de datos de mosaicos. Una celda u otra tarjeta inaccesible da como resultado una matriz vacía. Este no es un registro serial, bool o Pascal; no utilice campos .Tile/.Z. Para conocer la cantidad de campos, llame a ArrayLength(celda).

<a name="uo-getmapcell-comportamiento"></a>
### Comportamiento

- El comando lee el mapa local y no activa movimiento ni objetivo. Una celda fuera del tamaño del mapa no se reemplaza por una celda en una columna adyacente.
- La altura de Z, graphic/type, el color de hue, las banderas y la capa de equipo tienen diferentes significados. Nulo graphic o Z=0 pueden ser datos válidos; consulte el formulario de resultados.

<a name="uo-getmapcell-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getmapcell-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmapcell-1-leer-el-terreno-debajo-del-personaje---guión-directo"></a>
#### 1. Leer el terreno debajo del personaje - guión directo

**Parámetros y flujo de ejecución:**

- X/Y se toman de self, WorldNum es la tarjeta actual. La celda almacena todos los campos de una llamada.
- Los índices comienzan con 0. la celda[1] es la altura, no una señal de una búsqueda exitosa; Se verifica una matriz vacía antes de la indexación.

```csharp
var cell = UO.GetMapCell(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(cell) == 3))
{
    UO.Print("Type: " + Convert.ToString(cell[0]));
    UO.Print("Land Z: " + Convert.ToString(cell[1]));
    UO.Print("Flags: " + Convert.ToString(cell[2]));
}
else
{
    UO.Print("Map cell unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmapcell-2-comparar-dos-celdas-adyacentes---función-de-script"></a>
#### 2. Comparar dos celdas adyacentes - función de script

**Parámetros y flujo de ejecución:**

- La segunda llamada lee el cuadrado del este, ambos usando la misma tarjeta.
- La diferencia de altura del terreno no demuestra la transitabilidad: las paredes, la estática y otros objetos se controlan por separado.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var here = UO.GetMapCell(x, y, map);
    var east = UO.GetMapCell(x + 1, y, map);
    if (Truth(ArrayLength(here) == 3) && Truth(ArrayLength(east) == 3))
    {
        UO.Print("Land difference: " + Convert.ToString(east[1] - here[1]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmapcell-3-comparar-la-base-de-la-tierra-con-la-superficie-promedio---clase-de-script"></a>
#### 3. Comparar la base de la Tierra con la superficie promedio - Clase de script

**Parámetros y flujo de ejecución:**

- GetMapCell lee Land.Z; GetSurfaceZ lee Land.AverageZ.
- Ambos valores son altura. En terrenos inclinados pueden variar; Esta no es la altura del piso de la casa.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var cell = UO.GetMapCell(x, y, map);
        if (Truth(ArrayLength(cell) == 3))
        {
            var average = UO.GetSurfaceZ(x, y, map);
            UO.Print("Base: " + Convert.ToString(cell[1]) + ", average: " + Convert.ToString(average));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getnextstepz"></a>
## UO.GetNextStepZ

[Українська](UO-Topic-world-geometry#uo-getnextstepz) · [Русский](RU-UO-Topic-world-geometry#uo-getnextstepz) · [English](EN-UO-Topic-world-geometry#uo-getnextstepz) · [Deutsch](DE-UO-Topic-world-geometry#uo-getnextstepz) · [Français](FR-UO-Topic-world-geometry#uo-getnextstepz) · [Italiano](IT-UO-Topic-world-geometry#uo-getnextstepz) · [Español](ES-UO-Topic-world-geometry#uo-getnextstepz) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getnextstepz) · [日本語](JA-UO-Topic-world-geometry#uo-getnextstepz) · [한국어](KO-UO-Topic-world-geometry#uo-getnextstepz)

<a name="uo-getnextstepz-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetNextStepZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Calcula la altura estimada del siguiente paso en la dirección especificada.

<a name="uo-getnextstepz-parámetros"></a>
### Parámetros

- `CurrX` — Mundo inicial X, normalmente UO.GetX().
- `CurrY` — Mundo inicial Y, normalmente UO.GetY().
- `DestX` — X destino. Para verificar un paso específico, pase la celda adyacente.
- `DestY` — Y destino; junto con DestX, establece la dirección de un paso, en lugar de la ruta completa.
- `WorldNum` — Número de tarjeta/faceta; utilice UO.WorldNum(). Sólo se lee la tarjeta actualmente cargada.
- `CurrZ` — Altura inicial Z, normalmente UO.GetZ(); El cálculo geométrico utiliza el rango -128...127.

<a name="uo-getnextstepz-valor-devuelto"></a>
### Valor devuelto

int — Z calculado del siguiente paso; 0 y los números negativos son alturas válidas. Cuando un personaje u otra carta 0 está deshabilitada. El método devuelve el componente Z de la verificación incluso si falla; el número en sí no es una confirmación de paso. Para bandera y altura juntas, use IsWorldCellPassable y lea [0]/[1].

<a name="uo-getnextstepz-comportamiento"></a>
### Comportamiento

- El comando lee el mapa local y no activa movimiento ni objetivo. Una celda fuera del tamaño del mapa no se reemplaza por una celda en una columna adyacente.
- La altura de Z, graphic/type, el color de hue, las banderas y la capa de equipo tienen diferentes significados. Nulo graphic o Z=0 pueden ser datos válidos; consulte el formulario de resultados.
- El cálculo no da un paso y no abre la puerta. Comprueba la geometría local; el servidor puede rechazar el movimiento real. Si el puente no devuelve Z, se utiliza CurrZ.

<a name="uo-getnextstepz-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getnextstepz-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetNextStepZ(UO.GetX(), UO.GetY(), UO.GetX() + 1, UO.GetY(), UO.WorldNum(), UO.GetZ());
UO.Print("GetNextStepZ: " + Convert.ToString(result));
```

<a name="uo-getnextstepz-1-descubra-la-altura-estimada-del-escalón-oriental---guión-directo"></a>
#### 1. Descubra la altura estimada del escalón oriental - guión directo

**Parámetros y flujo de ejecución:**

- Seis parámetros: X/Y original, X/Y adyacente, mapa y Z original. nextZ es la altura, no true/false.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
UO.Print("Candidate Z: " + Convert.ToString(nextZ));
```

<a name="uo-getnextstepz-2-viaje-separado-de-la-altitud-real-0---función-de-script"></a>
#### 2. Viaje separado de la altitud real 0 - función de script

**Parámetros y flujo de ejecución:**

- La llamada se realiza sólo cuando existe una conexión conocida. Entre la verificación y la lectura, es posible que se pierda la conexión; Z=0 todavía no es un código de éxito.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(Truth(UO.Connected()) == true))
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ());
        UO.Print("South candidate Z: " + Convert.ToString(z));
    }
    else
    {
        UO.Print("Character disconnected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getnextstepz-3-verifique-el-siguiente-paso-desde-la-altura-actual-clase-de-script"></a>
#### 3. Verifique el siguiente paso desde la altura actual: clase de script

**Parámetros y flujo de ejecución:**

- Las coordenadas de las celdas de origen y de destino se transmiten por separado. El resultado es la altura esperada, incluso con obstrucción; la bandera de paso muestra por separado IsWorldCellPassable.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int z = UO.GetZ();
        int nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
        UO.Print($"Current height: {z}; next-step result: {nextZ}");
        return null;
    }
}
```

---

<a name="uo-getstaticart"></a>
## UO.GetStaticArt

[Українська](UO-Topic-world-geometry#uo-getstaticart) · [Русский](RU-UO-Topic-world-geometry#uo-getstaticart) · [English](EN-UO-Topic-world-geometry#uo-getstaticart) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstaticart) · [Français](FR-UO-Topic-world-geometry#uo-getstaticart) · [Italiano](IT-UO-Topic-world-geometry#uo-getstaticart) · [Español](ES-UO-Topic-world-geometry#uo-getstaticart) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstaticart) · [日本語](JA-UO-Topic-world-geometry#uo-getstaticart) · [한국어](KO-UO-Topic-world-geometry#uo-getstaticart)

<a name="uo-getstaticart-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetStaticArt(object? arg0, object? arg1);
```

Obtiene una única imagen gráfica de los archivos gráficos de Ultima Online instalados y la devuelve a la memoria en formato BMP. Útil para comprobar los recursos del juego, los tamaños de los iconos, leer el color de los píxeles y comparar versiones coloreadas de un elemento. El comando en sí no abre una ventana, no guarda un archivo ni busca elementos en el mundo.

<a name="uo-getstaticart-parámetros"></a>
### Parámetros

- `ObjType` — Gráfico obligatorio/type de la sección de arte estático: entero 0..65535, una cadena con ese número o un nombre almacenado AddType. Por ejemplo, 0x0EED es un arte para una pila de oro. Este no es el serial, la coordenada de mapa/mosaico o el número de animación del cuerpo del elemento. Para obtener el arte de un elemento cargado, pase UO.GetType(item), donde el elemento es su serial. Cuando el número type está fuera de rango, el resultado es una matriz vacía; un nombre de cadena desconocido provoca un error de conversión.
- `Hue` — Valor de color entero obligatorio: 0 — colores originales del arte; un valor positivo es hue de los archivos del cliente. Se aceptan cadenas numéricas, incluido el resultado UO.GetColor(item). El valor está limitado al rango 0..65535: negativo se convierte en 0, demasiado grande se convierte en 65535. Aquí -1 NO significa ningún color. El arte de la bandera PartialHue utiliza coloración parcial; para otros, completo. El resultado de un hue particular depende de la tabla de colores cargada.

<a name="uo-getstaticart-valor-devuelto"></a>
### Valor devuelto

La matriz es una matriz unidimensional int, cada elemento 0..255 representa un byte del archivo BMP completo, comenzando con el encabezado. Indexación con 0. No es bool, ni ID, ni una ruta, ni un objeto de mapa de bits, ni una matriz de colores RGB. Una matriz vacía significa que el número type no es válido, falta el arte o los archivos necesarios del juego no están cargados. Antes de leer el título, marque ArrayLength; la matriz vacía no es igual al número 0.

<a name="uo-getstaticart-comportamiento"></a>
### Comportamiento

- Se requieren exactamente dos argumentos. La lectura se realiza desde los recursos locales del cliente, sin solicitud al servidor. No se requiere la existencia de un objeto en el mundo. Para mobile, un número de GetType significa body; aquí el mismo número aborda una sección de recursos diferente y no proporciona una imagen de la animación del personaje.
- Formato de resultado: 24-bit BMP sin comprimir. Bytes [0]=66 y [1]=77 - BM; [2..5] - tamaño de todo el archivo; [10..13] - el comienzo de los píxeles, ahora 54; [14..17] - tamaño del encabezado DIB, ahora 40; [18..21] - ancho; [22..25] - altura positiva; [26..27] - 1 avión; [28..29] - 24 bit. Los números multibyte se escriben en little endian.
- Cada píxel ocupa tres bytes en el orden B, G, R. Las líneas van de abajo hacia arriba y se rellenan con cero bytes hasta un múltiplo de 4. Longitud de la cadena = Int((ancho * 3 + 3) / 4) * 4. Para las coordenadas x,y desde la esquina superior izquierda, desplazamiento = 54 + (altura - 1 - y) * zancada + x * 3. Verifique los límites y el tamaño de la matriz antes de acceder.
- La transparencia del arte original no se conserva: BMP no contiene alfa aquí. El fondo transparente se vuelve negro y es imposible distinguirlo del píxel negro original por el resultado. La captura de pantalla, la escala de la ventana del juego, la luz, el rango de visibilidad y las coordenadas del objeto no están involucrados.
- Para cada llamada, se genera una matriz de imágenes. Si necesita arte muchas veces, guarde el resultado en una variable y procéselo nuevamente. No llame a cargar/colorear para cada píxel dentro del bucle. Los mismos parámetros y archivos sin cambios dan el mismo resultado; No es necesario que hue diferentes cambien cada píxel, especialmente con PartialHue.
- Un .bmp real necesita una salida binaria de los bytes exactos sin codificación de texto. Un archivo normal.WriteLine o JsonSave no crea BMP. Los ejemplos siguientes procesan la matriz en la memoria y no prometen la presencia de un archivo inexistente.WriteBytes.

<a name="uo-getstaticart-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getstaticart-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetStaticArt(0x0EED, 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstaticart-1-verifique-el-tamaño-del-ícono-antes-de-procesarlo-usted-mismo-secuencia-de-comandos-directa"></a>
#### 1. Verifique el tamaño del ícono antes de procesarlo usted mismo: secuencia de comandos directa

**Parámetros y flujo de ejecución:**

- ObjType=0x0EED selecciona el recurso, Hue=0 deja los colores originales. La matriz se verifica antes de leer las compensaciones 18 y 22. 64 es el límite propio del ejemplo, no un límite de comando.
- ArtSizeField es una función C# definida por el usuario, no un comando UO. Agrega cuatro bytes con pesos 1, 256, 65536, 16777216. El script te ayuda a elegir el tamaño de tu celda; No crea un gump automáticamente.

```csharp
var bmp = UO.GetStaticArt(0x0EED, 0);
if (Truth(ArrayLength(bmp) < 54))
{
    UO.Print("Gold art is unavailable");
    return null;
}
var width = ArtSizeField(bmp, 18);
var height = ArtSizeField(bmp, 22);
if (Truth(width > 64) || Truth(height > 64))
{
    UO.Print("Use a larger cell for this icon");
    return null;
}
UO.Print("Icon fits: " + Convert.ToString(width) + " x " + Convert.ToString(height));

dynamic ArtSizeField(dynamic bytes, dynamic offset)
{
    return bytes[offset] + bytes[offset+1]*256 + bytes[offset+2]*65536 + bytes[offset+3]*16777216;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstaticart-2-calcular-rgb-de-un-píxel-teniendo-en-cuenta-las-líneas-invertidas-bmp---función-de-script"></a>
#### 2. Calcular RGB de un píxel teniendo en cuenta las líneas invertidas BMP - función de script

**Parámetros y flujo de ejecución:**

- GetStaticArt devuelve BMP; ArtPixelRGB es una función de ejemplo independiente para este formato. x=0,y=0 significa el píxel superior izquierdo de la imagen, no las coordenadas mundiales. Se requiere la altura de reemplazo-1-y debido al orden de las líneas de abajo hacia arriba.
- La función devuelve RGB int 0..16777215 y utiliza -1 solo como indicador de la ausencia de un píxel. El negro 0 es un color válido, no false y no es un error. Por lo tanto, la prueba para si rgb < 0 es independiente de si rgb = 0.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var bmp = UO.GetStaticArt(0x0EED, 0);
    var rgb = ArtPixelRGB(bmp, 0, 0);
    if (Truth(rgb < 0))
    {
        UO.Print("No pixel at this position");
        return null;
    }

    if (Truth(rgb == 0))
    {
        UO.Print("Black pixel: may also be the original transparent background");
    }

    return null;
}

dynamic ArtPixelRGB(dynamic bmp, dynamic x, dynamic y)
{
    if (Truth(ArrayLength(bmp) < 54))
    {
        return -1;
    }

    var width = bmp[18] + bmp[19] * 256 + bmp[20] * 65536 + bmp[21] * 16777216;
    var height = bmp[22] + bmp[23] * 256 + bmp[24] * 65536 + bmp[25] * 16777216;
    if (Truth(x < 0) || Truth(y < 0) || Truth(x >= width) || Truth(y >= height))
    {
        return -1;
    }

    var stride = Math.Floor((width * 3 + 3) / 4) * 4;
    var offset = 54 + (height - 1 - y) * stride + x * 3;
    if (Truth(offset + 2 >= ArrayLength(bmp)))
    {
        return -1;
    }

    return bmp[offset + 2] * 65536 + bmp[offset + 1] * 256 + bmp[offset];
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstaticart-3-compara-versiones-originales-y-coloreadas-del-mismo-arte---clase-de-guión"></a>
#### 3. Compara versiones originales y coloreadas del mismo arte - clase de guión

**Parámetros y flujo de ejecución:**

- 0x1F03 — Túnicas gráficas; 0 y 0x0044 son el hue original y seleccionado. El mismo gráfico da las mismas dimensiones. Si el resultado está vacío, la comparación no comienza.
- cambiado cuenta diferentes bytes de canales de color, no objetos o número de píxeles. Un píxel puede cambiar hasta tres bytes. PartialHue, la tabla de colores y los colores originales pueden dejar parte o la totalidad de la imagen igual; Esto no es evidencia de un error del equipo.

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
        var original = UO.GetStaticArt(0x1F03, 0);
        var colored = UO.GetStaticArt(0x1F03, 0x0044);
        var size = ArrayLength(original);
        if (Truth(size < 54) || Truth(size != ArrayLength(colored)))
        {
            UO.Print("Cannot compare these art resources");
            return null;
        }

        var changed = 0;
        for (int offset = (int)(54); offset <= size - 1; offset += (int)(1))
        {
            if (Truth(original[offset] != colored[offset]))
            {
                changed = changed + 1;
            }
        }

        if (Truth(changed == 0))
        {
            UO.Print("This hue did not change the exported bytes");
        }
        else
        {
            UO.Print("Changed color bytes: " + Convert.ToString(changed));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstatictileat"></a>
## UO.GetStaticTileAt

[Українська](UO-Topic-world-geometry#uo-getstatictileat) · [Русский](RU-UO-Topic-world-geometry#uo-getstatictileat) · [English](EN-UO-Topic-world-geometry#uo-getstatictileat) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstatictileat) · [Français](FR-UO-Topic-world-geometry#uo-getstatictileat) · [Italiano](IT-UO-Topic-world-geometry#uo-getstatictileat) · [Español](ES-UO-Topic-world-geometry#uo-getstatictileat) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstatictileat) · [日本語](JA-UO-Topic-world-geometry#uo-getstatictileat) · [한국어](KO-UO-Topic-world-geometry#uo-getstatictileat)

<a name="uo-getstatictileat-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2);
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2, object? arg3);
```

Devuelve un registro extendido de un único registro sobre el suelo de la celda seleccionada.

<a name="uo-getstatictileat-parámetros"></a>
### Parámetros

- `x` — Celda X del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `y` — Celda Y del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `map` — Número de tarjeta. Si este argumento no está presente en el formulario seleccionado, se utiliza el mapa actual. El cliente real sólo lee mosaicos del mapa actualmente cargado.
- `index`: el número de secuencia del registro en los resultados GetStaticTiles, comenzando con 0. Esto no es graphic, ni Z, ni una capa de equipo. En la forma de argumentos 3, el índice ocupa el tercer lugar; en forma de 4 los argumentos se asignan en tercer lugar, el índice en cuarto lugar.

<a name="uo-getstatictileat-valor-devuelto"></a>
### Valor devuelto

Matriz de campos 11 de un registro; los índices comienzan con 0:

- `[0] kind` — string: "tierra", "estático" o "object".
- `[1] serial` - int: serial elemento dinámico; para tierra/estático es 0.
- `[2] graphic` - int: gráficos type.
- `[3] x`, `[4] y` - int: coordenadas mundiales de la celda.
- `[5] z` - int: la altura de la base en el mundo.
- `[6] hue` - int: color, cerca del suelo 0.
- `[7] flags` - int: bajo 32 bits de indicadores de datos de mosaico.
- `[8] name` - string: nombre de Tiledata.
- `[9] layer` - int: capa de equipo de Tiledata, cerca del suelo 0; no es un índice estático.
- `[10] height` - int: altura graphic desde los datos del mosaico, cerca del suelo 0; no la coordenada Z.

Una matriz vacía `[]` significa que no hay entrada o que hay una tarjeta/celda inaccesible. Para GetStaticTileAt, un índice negativo/demasiado grande también produce `[]`; El desbordamiento del índice no selecciona la entrada de otra persona.

<a name="uo-getstatictileat-comportamiento"></a>
### Comportamiento

- Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin ese mensaje.
- Los índices de matriz comienzan con 0. Marque ArrayLength antes de leer el campo. Z representa la altitud mundial; la capa es la propiedad del equipo de Tiledata y el índice es el número de serie de la entrada de la celda.

<a name="uo-getstatictileat-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getstatictileat-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictileat-1-lea-type-z-y-capas-por-separado-guión-directo"></a>
#### 1. Lea type, Z y capas por separado: guión directo

**Parámetros y flujo de ejecución:**

- x/y — posición del carácter; la tarjeta se baja y se selecciona automáticamente. Para GetStaticTileAt index=0 significa la primera entrada.
- Los campos [2], [5], [9] tienen significados diferentes; todos se leen solo después de verificar la longitud de 11.

```csharp
var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictileat-2-obtener-nombre-y-altura-graphic---función-de-script"></a>
#### 2. Obtener nombre y altura graphic - función de script

**Parámetros y flujo de ejecución:**

- Se utilizan las mismas coordenadas; GetStaticTileAt lee índice=0.
- mosaico[8] es la cadena del título, mosaico[10] es la dimensión de altura de los datos del mosaico, no la base Z.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictileat-3-preparar-objetivo-por-type-y-coordenadas---clase-de-escenario"></a>
#### 3. Preparar objetivo por type y coordenadas - clase de escenario

**Parámetros y flujo de ejecución:**

- WaitTargetTile recibe graphic, x, y, z de los campos 2…5.
- Esto es sólo una preparación para el próximo objetivo. El ejemplo no activa una herramienta o hechizo. serial=0 para estática no debe pasarse como ID del elemento.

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
        var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstatictiledata"></a>
## UO.GetStaticTileData

[Українська](UO-Topic-world-geometry#uo-getstatictiledata) · [Русский](RU-UO-Topic-world-geometry#uo-getstatictiledata) · [English](EN-UO-Topic-world-geometry#uo-getstatictiledata) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstatictiledata) · [Français](FR-UO-Topic-world-geometry#uo-getstatictiledata) · [Italiano](IT-UO-Topic-world-geometry#uo-getstatictiledata) · [Español](ES-UO-Topic-world-geometry#uo-getstatictiledata) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstatictiledata) · [日本語](JA-UO-Topic-world-geometry#uo-getstatictiledata) · [한국어](KO-UO-Topic-world-geometry#uo-getstatictiledata)

<a name="uo-getstatictiledata-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetStaticTileData(object? arg0);
```

Lee la entrada de referencia extendida estática graphic de Tiledata.

<a name="uo-getstatictiledata-parámetros"></a>
### Parámetros

- `Tile` es una entrada Gráfico/type, no serial ni un índice dentro de una celda. La tabla estática se selecciona por el propio nombre del comando.

<a name="uo-getstatictiledata-valor-devuelto"></a>
### Valor devuelto

Matriz de campos 17 para graphic válido. Todos los campos int excepto el nombre (string):

- `[0] graphic` — graphic/type registros.
- `[1] flags`: bits de bandera 32 de orden inferior.
- `[2] name`: nombre de Tiledata (string).
- `[3] weight`: peso de los datos del mosaico.
- `[4] layer` — número de capa de equipo.
- `[5] count` es el campo Count de Tiledata, no la cantidad de elementos en el mundo.
- Animaciones `[6] animId` - ID.
- `[7] hue` — hue de Tiledata.
- `[8] lightIndex` — índice de la fuente de luz.
- `[9] height` - altura graphic, no altura mundial Z.
- `[10] wet` — 1 si se instala húmedo, en caso contrario 0.
- `[11] impassable` — 1 si es intransitable, en caso contrario 0.
- `[12] surface` — 1 si es superficie, en caso contrario 0.
- `[13] foliage` — 1 si es follaje, en caso contrario 0.
- `[14] door` — 1 si es puerta, en caso contrario 0.
- `[15] wall` — 1 si es pared, en caso contrario 0.
- `[16] container` — 1 si es contenedor, en caso contrario 0.

Para un graphic no válido no hay propiedades de referencia: se devuelve una matriz corta `[переданный graphic, 0, ""]`. Verifique la extensión completa antes de leer las propiedades. Este no es un registro de Pascal ni una lista de objetos.

<a name="uo-getstatictiledata-comportamiento"></a>
### Comportamiento

- El comando lee datos de mosaicos y no requiere un elemento con ese graphic en el mundo. Las banderas describen el recurso; el resultado no reemplaza una verificación de ruta completa.

<a name="uo-getstatictiledata-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getstatictiledata-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetStaticTileData(0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictiledata-1-leer-nombre-de-entrada---guión-directo"></a>
#### 1. Leer nombre de entrada - guión directo

**Parámetros y flujo de ejecución:**

- El mosaico es el número graphic de la tabla seleccionada.
- data[2] contiene el nombre. La verificación de longitud separa una entrada completa de una entrada corta de un graphic no válido.

```csharp
var data = UO.GetStaticTileData(0x0CCA);
if (Truth(ArrayLength(data) == 17))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictiledata-2-verificar-indicador-booleano-individual-función-de-secuencia-de-comandos"></a>
#### 2. Verificar indicador booleano individual: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- data[11] es un campo separado e intransitable: 1 (condición cumplida), 0 (condición no cumplida).
- Esta verificación no tiene en cuenta otros objetos en la celda ni las habilidades del personaje.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var data = UO.GetStaticTileData(0x0CCA);
    if (Truth(ArrayLength(data) == 17))
    {
        if (Truth(data[11]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictiledata-3-imprimir-graphic-y-la-máscara-de-bandera-general---clase-de-script"></a>
#### 3. Imprimir graphic y la máscara de bandera general - clase de script

**Parámetros y flujo de ejecución:**

- data[0] repite el graphic transmitido, data[1] es una máscara de bandera general.
- La máscara puede contener varios bits al mismo tiempo; su valor numérico no es serial.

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
        var data = UO.GetStaticTileData(0x0CCA);
        if (Truth(ArrayLength(data) == 17))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstatictiles"></a>
## UO.GetStaticTiles

[Українська](UO-Topic-world-geometry#uo-getstatictiles) · [Русский](RU-UO-Topic-world-geometry#uo-getstatictiles) · [English](EN-UO-Topic-world-geometry#uo-getstatictiles) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstatictiles) · [Français](FR-UO-Topic-world-geometry#uo-getstatictiles) · [Italiano](IT-UO-Topic-world-geometry#uo-getstatictiles) · [Español](ES-UO-Topic-world-geometry#uo-getstatictiles) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstatictiles) · [日本語](JA-UO-Topic-world-geometry#uo-getstatictiles) · [한국어](KO-UO-Topic-world-geometry#uo-getstatictiles)

<a name="uo-getstatictiles-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetStaticTiles(object? arg0, object? arg1, object? arg2);
```

Lee entradas sobre el suelo en una celda del mapa actual.

<a name="uo-getstatictiles-parámetros"></a>
### Parámetros

- `x` — Celda X del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `y` — Celda Y del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `map` — Número de tarjeta. Si este argumento no está presente en el formulario seleccionado, se utiliza el mapa actual. El cliente real sólo lee mosaicos del mapa actualmente cargado.

<a name="uo-getstatictiles-valor-devuelto"></a>
### Valor devuelto

La matriz es una secuencia plana de int-triples `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. El número de entradas es igual a la longitud de la matriz / 3. Para la notación i, graphic está en `[i*3]`, Z está en `[i*3+1]`, hue está en `[i*3+2]`. Una matriz vacía significa que no hay entradas o que hay una tarjeta/celda inaccesible. Los números de serie y de capa no se devuelven aquí.

<a name="uo-getstatictiles-comportamiento"></a>
### Comportamiento

- Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin ese mensaje.
- Los índices de matriz comienzan con 0. Marque ArrayLength antes de leer el campo. Z representa la altitud mundial; la capa es la propiedad del equipo de Tiledata y el índice es el número de serie de la entrada de la celda.
- El puente actual enumera elementos estáticos, múltiples y mundiales en la cadena de celdas. El nombre del comando no limita el resultado únicamente a las entradas de statics.mul. El orden de la cadena no garantiza la clasificación Z.

<a name="uo-getstatictiles-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getstatictiles-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictiles-1-contar-registros-de-celdas-guión-directo"></a>
#### 1. Contar registros de celdas: guión directo

**Parámetros y flujo de ejecución:**

- x/y/map selecciona la celda actual.
- La longitud de la matriz es el número de campos. Al dividir por 3 se obtiene el número de entradas.

```csharp
var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
var count = ArrayLength(tiles) / 3;
UO.Print("Tile records: " + Convert.ToString(count));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getstatictiles-2-recorre-graphic-y-la-altura-de-todas-las-entradas-función-de-script"></a>
#### 2. Recorre graphic y la altura de todas las entradas: función de script

**Parámetros y flujo de ejecución:**

- offset es el índice del primer campo del siguiente triple, aumentado en 3.
- La verificación offset+2 protege todo el registro para que no pueda leerse.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
    var offset = 0;
    while (Truth(offset + 2 < ArrayLength(tiles)))
    {
        UO.Print("Type: " + Convert.ToString(tiles[offset]) + ", Z: " + Convert.ToString(tiles[offset + 1]));
        offset = offset + 3;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictiles-3-lea-hue-de-la-primera-entrada---clase-de-script"></a>
#### 3. Lea hue de la primera entrada - clase de script

**Parámetros y flujo de ejecución:**

- x+1 selecciona una celda adyacente.
- mosaicos[2] — color de la primera entrada; Esta no es la tercera ficha.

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
        var tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(tiles) >= 3))
        {
            var hue = tiles[2];
            UO.Print("First tile hue: " + Convert.ToString(hue));
        }
        else
        {
            UO.Print("No tile records");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstatictilesarray"></a>
## UO.GetStaticTilesArray

[Українська](UO-Topic-world-geometry#uo-getstatictilesarray) · [Русский](RU-UO-Topic-world-geometry#uo-getstatictilesarray) · [English](EN-UO-Topic-world-geometry#uo-getstatictilesarray) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstatictilesarray) · [Français](FR-UO-Topic-world-geometry#uo-getstatictilesarray) · [Italiano](IT-UO-Topic-world-geometry#uo-getstatictilesarray) · [Español](ES-UO-Topic-world-geometry#uo-getstatictilesarray) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstatictilesarray) · [日本語](JA-UO-Topic-world-geometry#uo-getstatictilesarray) · [한국어](KO-UO-Topic-world-geometry#uo-getstatictilesarray)

<a name="uo-getstatictilesarray-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetStaticTilesArray(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Busca entradas estáticas/multielementos/elementos por graphic/type en un rectángulo.

<a name="uo-getstatictilesarray-parámetros"></a>
### Parámetros

- `Xmin` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `Ymin` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `Xmax` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `Ymax` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `WorldNum` — Mapa/faceta 0..255; utilice UO.WorldNum(). Otro mapa muestra una matriz vacía. Si el mapa cambia entre fragmentos, el resultado parcial se descarta.
- `TileType` - Un mosaico graphic/type, generalmente 0..65535; esto no es serial. 0 es exactamente graphic 0, -1 no significa ningún type. Un type que no coincide da un resultado en blanco.

<a name="uo-getstatictilesarray-valor-devuelto"></a>
### Valor devuelto

Entradas de matriz [graphic, X, Y, Z, hue]; todos los campos int. graphic - type, Z - base, hue - color. Varias entradas de celda permanecen separadas. No hay coincidencias: matriz vacía. La cantidad es ArrayLength(resultado), no el resultado en sí. Los subíndices comienzan con 0. Este no es un registro bool, serial o Pascal; no hay un séptimo parámetro de salida.

<a name="uo-getstatictilesarray-comportamiento"></a>
### Comportamiento

- Se leen los datos locales. La búsqueda no cambia FindItem/FindCount y no realiza un movimiento, objetivo o comando de red.
- Orden: X ascendente, dentro de X - Y ascendente. Los registros de una celda conservan el orden del puente; no está ordenado por distancia o altura.
- La búsqueda se procesa en fragmentos de hasta 32 celdas con un presupuesto flexible de aproximadamente 1 ms. La cancelación se comprueba entre raciones. Una celda compleja o una lectura en frío pueden exceder el presupuesto. Es mejor dividir un área grande; El mundo puede cambiar mientras se lee.
- La rama Estática del cliente actual incluye Estática, Multi y Elemento desde la celda, incluidos los elementos cargados en el suelo; Fijos y Móviles no están incluidos. Es más amplia que la selección clásica de archivos estáticos únicamente.

<a name="uo-getstatictilesarray-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getstatictilesarray-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetStaticTilesArray(UO.GetX(), UO.GetY(), UO.GetX() + 2, UO.GetY() + 2, UO.WorldNum(), 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictilesarray-1-buscar-cerca-de-un-personaje---guión-directo"></a>
#### 1. Buscar cerca de un personaje - guión directo

**Parámetros y flujo de ejecución:**

- x/y - posición self, mapa - mapa actual. La región 3×3 incluye los límites. En el ejemplo se transmiten dos type, en forma normal uno. Cambie las muestras para adaptarlas a sus recursos; este es un objeto graphic, no un objeto ID.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArray(x, y, x + 2, y + 2, map, 0x0CCA);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getstatictilesarray-2-ángulos-reorganizados-y-salida-de-todos-los-campos-función-de-script"></a>
#### 2. Ángulos reorganizados y salida de todos los campos: función de script

**Parámetros y flujo de ejecución:**

- La región 2×2 se transfiere del ángulo mayor al menor. El propio algoritmo normaliza los límites. fila - un registro; PrintTile se declara en su totalidad y solo formatea números, sin mover nada. graphic - type, x/y - coordenadas, z - altura, hue - color. Para terrenos se pasa un condicional hue=0: no hay campo de color en el registro de terrenos.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArray(x + 1, y + 1, x, y, map, 0x0CCA);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictilesarray-3-volver-a-sondear-con-límite-de-reintentos-clase-de-secuencia-de-comandos"></a>
#### 3. Volver a sondear con límite de reintentos: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- No más de tres búsquedas por celda; entre intentos WaitAsync(250). Cada llamada crea un nuevo resultado. La longitud cero significa que no hay coincidencias ahora, en lugar de que el objeto desaparezca permanentemente del servidor.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArray(x, y, x, y, map, 0x0CCA);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getstatictilesarrayex"></a>
## UO.GetStaticTilesArrayEx

[Українська](UO-Topic-world-geometry#uo-getstatictilesarrayex) · [Русский](RU-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [English](EN-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [Deutsch](DE-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [Français](FR-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [Italiano](IT-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [Español](ES-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [日本語](JA-UO-Topic-world-geometry#uo-getstatictilesarrayex) · [한국어](KO-UO-Topic-world-geometry#uo-getstatictilesarrayex)

<a name="uo-getstatictilesarrayex-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetStaticTilesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Busca entradas estáticas/multielementos/elementos por graphic/type en un rectángulo.

<a name="uo-getstatictilesarrayex-parámetros"></a>
### Parámetros

- `Xmin` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `Ymin` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `Xmax` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `Ymax` — Coordenadas mundiales de dos ángulos, inclusive; 0...65535. Los ángulos reordenados están normalizados. Área no mayor a 1 000 000 celdas; Los límites no válidos provocan un error de secuencia de comandos antes de leer el mapa.
- `WorldNum` — Mapa/faceta 0..255; utilice UO.WorldNum(). Otro mapa muestra una matriz vacía. Si el mapa cambia entre fragmentos, el resultado parcial se descarta.
- `TileTypes` — Matriz de números graphic/type; cada type coincidente está activado. Repetir type no duplica las entradas. El escalar también se toma como uno type. Matriz vacía lo significa todo type; una matriz de uno 0 busca solo 0.

<a name="uo-getstatictilesarrayex-valor-devuelto"></a>
### Valor devuelto

Entradas de matriz [graphic, X, Y, Z, hue]; todos los campos int. graphic - type, Z - base, hue - color. Varias entradas de celda permanecen separadas. No hay coincidencias: matriz vacía. La cantidad es ArrayLength(resultado), no el resultado en sí. Los subíndices comienzan con 0. Este no es un registro bool, serial o Pascal; no hay un séptimo parámetro de salida.

<a name="uo-getstatictilesarrayex-comportamiento"></a>
### Comportamiento

- Se leen los datos locales. La búsqueda no cambia FindItem/FindCount y no realiza un movimiento, objetivo o comando de red.
- Orden: X ascendente, dentro de X - Y ascendente. Los registros de una celda conservan el orden del puente; no está ordenado por distancia o altura.
- La búsqueda se procesa en fragmentos de hasta 32 celdas con un presupuesto flexible de aproximadamente 1 ms. La cancelación se comprueba entre raciones. Una celda compleja o una lectura en frío pueden exceder el presupuesto. Es mejor dividir un área grande; El mundo puede cambiar mientras se lee.
- La rama Estática del cliente actual incluye Estática, Multi y Elemento desde la celda, incluidos los elementos cargados en el suelo; Fijos y Móviles no están incluidos. Es más amplia que la selección clásica de archivos estáticos únicamente.

<a name="uo-getstatictilesarrayex-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getstatictilesarrayex-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetStaticTilesArrayEx(UO.X(), UO.Y(), UO.X() + 1, UO.Y() + 1, UO.WorldNum(), new[] { 0x0CCA });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getstatictilesarrayex-1-buscar-cerca-de-un-personaje---guión-directo"></a>
#### 1. Buscar cerca de un personaje - guión directo

**Parámetros y flujo de ejecución:**

- x/y - posición self, mapa - mapa actual. La región 3×3 incluye los límites. En el ejemplo se transmiten dos type, en forma normal uno. Cambie las muestras para adaptarlas a sus recursos; este es un objeto graphic, no un objeto ID.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0CCA;
types[1] = 0x0CCB;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getstatictilesarrayex-2-ángulos-reorganizados-y-salida-de-todos-los-campos-función-de-script"></a>
#### 2. Ángulos reorganizados y salida de todos los campos: función de script

**Parámetros y flujo de ejecución:**

- La región 2×2 se transfiere del ángulo mayor al menor. El propio algoritmo normaliza los límites. fila - un registro; PrintTile se declara en su totalidad y solo formatea números, sin mover nada. graphic - type, x/y - coordenadas, z - altura, hue - color. Para terrenos se pasa un condicional hue=0: no hay campo de color en el registro de terrenos.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0CCA;
    types[1] = 0x0CCB;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getstatictilesarrayex-3-volver-a-sondear-con-límite-de-reintentos-clase-de-secuencia-de-comandos"></a>
#### 3. Volver a sondear con límite de reintentos: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- No más de tres búsquedas por celda; entre intentos WaitAsync(250). Cada llamada crea un nuevo resultado. La longitud cero significa que no hay coincidencias ahora, en lugar de que el objeto desaparezca permanentemente del servidor.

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
        types[0] = 0x0CCA;
        types[1] = 0x0CCB;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getsurfacez"></a>
## UO.GetSurfaceZ

[Українська](UO-Topic-world-geometry#uo-getsurfacez) · [Русский](RU-UO-Topic-world-geometry#uo-getsurfacez) · [English](EN-UO-Topic-world-geometry#uo-getsurfacez) · [Deutsch](DE-UO-Topic-world-geometry#uo-getsurfacez) · [Français](FR-UO-Topic-world-geometry#uo-getsurfacez) · [Italiano](IT-UO-Topic-world-geometry#uo-getsurfacez) · [Español](ES-UO-Topic-world-geometry#uo-getsurfacez) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getsurfacez) · [日本語](JA-UO-Topic-world-geometry#uo-getsurfacez) · [한국어](KO-UO-Topic-world-geometry#uo-getsurfacez)

<a name="uo-getsurfacez-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetSurfaceZ(object? arg0, object? arg1, object? arg2);
```

Lee la altura promedio de la superficie del suelo en una celda.

<a name="uo-getsurfacez-parámetros"></a>
### Parámetros

- `X` — Coordenada mundial X de la celda del mapa actual, no la posición en el gump.
- `Y` — Coordenada mundial Y de la celda del mapa actual.
- `WorldNum` — Número de tarjeta/faceta; utilice UO.WorldNum(). Sólo se lee la tarjeta actualmente cargada.

<a name="uo-getsurfacez-valor-devuelto"></a>
### Valor devuelto

int: Land.AverageZ, incluida la altura negativa y 0. Si no hay ningún mapa/terreno o el mapa no coincide, se devuelve 0, por lo que este valor no distingue los datos faltantes de la altura real 0. Esto no es bool, el piso o la altura de la estática más cercana.

<a name="uo-getsurfacez-comportamiento"></a>
### Comportamiento

- El comando lee el mapa local y no activa movimiento ni objetivo. Una celda fuera del tamaño del mapa no se reemplaza por una celda en una columna adyacente.
- La altura de Z, graphic/type, el color de hue, las banderas y la capa de equipo tienen diferentes significados. Nulo graphic o Z=0 pueden ser datos válidos; consulte el formulario de resultados.

<a name="uo-getsurfacez-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getsurfacez-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetSurfaceZ(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getsurfacez-1-altura-promedio-bajo-personaje---guión-directo"></a>
#### 1. Altura promedio bajo personaje - guión directo

**Parámetros y flujo de ejecución:**

- Los tres parámetros se relacionan con la celda actual del mapa. z es una altura numérica, no el resultado del movimiento.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var z = UO.GetSurfaceZ(x, y, map);
UO.Print("Average land Z: " + Convert.ToString(z));
```

<a name="uo-getsurfacez-2-verifique-la-disponibilidad-de-terreno-antes-de-leer-función-de-script"></a>
#### 2. Verifique la disponibilidad de terreno antes de leer: función de script

**Parámetros y flujo de ejecución:**

- GetMapCell es necesario para distinguir los datos faltantes de la altura 0. El mapa aún puede cambiar entre dos llamadas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var map = UO.WorldNum();
    var cell = UO.GetMapCell(x, y, map);
    if (Truth(ArrayLength(cell) == 3))
    {
        UO.Print("Average: " + Convert.ToString(UO.GetSurfaceZ(x, y, map)));
    }
    else
    {
        UO.Print("No land data");
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getsurfacez-3-mostrar-cambio-en-la-altura-promedio-hacia-el-este-clase-de-escenario"></a>
#### 3. Mostrar cambio en la altura promedio hacia el este: clase de escenario

**Parámetros y flujo de ejecución:**

- La diferencia muestra la pendiente de la tierra. Este ejemplo no mueve nada y no calcula la ruta.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var a = UO.GetMapCell(x, y, map);
        var b = UO.GetMapCell(x + 1, y, map);
        if (Truth(ArrayLength(a) == 3) && Truth(ArrayLength(b) == 3))
        {
            var difference = UO.GetSurfaceZ(x + 1, y, map) - UO.GetSurfaceZ(x, y, map);
            UO.Print("Average difference: " + Convert.ToString(difference));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettileflags"></a>
## UO.GetTileFlags

[Українська](UO-Topic-world-geometry#uo-gettileflags) · [Русский](RU-UO-Topic-world-geometry#uo-gettileflags) · [English](EN-UO-Topic-world-geometry#uo-gettileflags) · [Deutsch](DE-UO-Topic-world-geometry#uo-gettileflags) · [Français](FR-UO-Topic-world-geometry#uo-gettileflags) · [Italiano](IT-UO-Topic-world-geometry#uo-gettileflags) · [Español](ES-UO-Topic-world-geometry#uo-gettileflags) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gettileflags) · [日本語](JA-UO-Topic-world-geometry#uo-gettileflags) · [한국어](KO-UO-Topic-world-geometry#uo-gettileflags)

<a name="uo-gettileflags-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetTileFlags(object? arg0, object? arg1);
```

Lee la máscara de bits de propiedad graphic de la entrada de datos de mosaico.

<a name="uo-gettileflags-parámetros"></a>
### Parámetros

- `group` - 0 - mesa de tierra; 1 — tabla de estática graphic. La implementación considera cualquier grupo no nulo como una segunda tabla; utilice 0 o 1.
- `tileId`: entradas gráficas/type en mosaicos, generalmente el número entero 0…65535. Este no es el serial de un objeto o un índice de estática dentro de una celda.

<a name="uo-gettileflags-valor-devuelto"></a>
### Valor devuelto

int: bits bajos 32 de indicadores de datos de mosaico. El conjunto de bits más significativo da como resultado un número de signo negativo. 0 significa la ausencia de estas banderas o tileId no válido; Esto no es un signo independiente de error y no es un bool. Se pueden configurar varias propiedades al mismo tiempo.

<a name="uo-gettileflags-comportamiento"></a>
### Comportamiento

- Este comando lee la entrada de referencia graphic; Las coordenadas mundiales no son necesarias. group=0 y group=1 seleccionan tablas diferentes incluso si tileId es el mismo.
- La propiedad se lee de los datos graphic, no del estado actual de un elemento en particular.

<a name="uo-gettileflags-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-gettileflags-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetTileFlags(1, 0x0CCA);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettileflags-1-leer-propiedad-de-estática-conocida-graphic---script-directo"></a>
#### 1. Leer propiedad de estática conocida graphic - script directo

**Parámetros y flujo de ejecución:**

- group=1 selecciona datos de mosaicos estáticos; tileId=0x0CCA - graphic árbol.
- el valor contiene el resultado descrito en la sección Devoluciones; su significado no coincide con serial.

```csharp
var value = UO.GetTileFlags(1, 0x0CCA);
if (Truth((Convert.ToUInt64(value) & 0x40UL) != 0))
{
    UO.Print("Impassable flag is set");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettileflags-2-leer-propiedad-graphic-de-un-elemento-encontrado---función-de-script"></a>
#### 2. Leer propiedad graphic de un elemento encontrado - función de script

**Parámetros y flujo de ejecución:**

- FindType devuelve serial. GetType lo convierte en numérico graphic.
- group=1 se usa para artículos; en tileId graphic se transmite, no el elemento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileFlags(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettileflags-3-leer-la-propiedad-del-terreno-bajo-el-personaje---clase-de-escenario"></a>
#### 3. Leer la propiedad del terreno bajo el personaje - clase de escenario

**Parámetros y flujo de ejecución:**

- Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa actual.
- land[0] contiene tierras graphic. group=0 selecciona datos de mosaicos de terreno. Para GetTileLayer/GetTileHeight el terreno da 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileFlags(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettileheight"></a>
## UO.GetTileHeight

[Українська](UO-Topic-world-geometry#uo-gettileheight) · [Русский](RU-UO-Topic-world-geometry#uo-gettileheight) · [English](EN-UO-Topic-world-geometry#uo-gettileheight) · [Deutsch](DE-UO-Topic-world-geometry#uo-gettileheight) · [Français](FR-UO-Topic-world-geometry#uo-gettileheight) · [Italiano](IT-UO-Topic-world-geometry#uo-gettileheight) · [Español](ES-UO-Topic-world-geometry#uo-gettileheight) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gettileheight) · [日本語](JA-UO-Topic-world-geometry#uo-gettileheight) · [한국어](KO-UO-Topic-world-geometry#uo-gettileheight)

<a name="uo-gettileheight-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetTileHeight(object? arg0, object? arg1);
```

Lee la altura graphic de la entrada de datos del mosaico.

<a name="uo-gettileheight-parámetros"></a>
### Parámetros

- `group` - 0 - mesa de tierra; 1 — tabla de estática graphic. La implementación considera cualquier grupo no nulo como una segunda tabla; utilice 0 o 1.
- `tileId`: entradas gráficas/type en mosaicos, generalmente el número entero 0…65535. Este no es el serial de un objeto o un índice de estática dentro de una celda.

<a name="uo-gettileheight-valor-devuelto"></a>
### Valor devuelto

int es la altura del gráfico en unidades Z de Tiledata. Este es el tamaño de altura del gráfico, no la coordenada mundial de su base Z. Para terreno, entrada faltante o altura cero, se devuelve 0. La altura por sí sola no prueba la capacidad para cruzar el país.

<a name="uo-gettileheight-comportamiento"></a>
### Comportamiento

- Este comando lee la entrada de referencia graphic; Las coordenadas mundiales no son necesarias. group=0 y group=1 seleccionan tablas diferentes incluso si tileId es el mismo.
- La propiedad se lee de los datos graphic, no del estado actual de un elemento en particular.

<a name="uo-gettileheight-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-gettileheight-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetTileHeight(1, 0x0CCA);
UO.Print("GetTileHeight: " + Convert.ToString(result));
```

<a name="uo-gettileheight-1-leer-propiedad-de-estática-conocida-graphic---script-directo"></a>
#### 1. Leer propiedad de estática conocida graphic - script directo

**Parámetros y flujo de ejecución:**

- group=1 selecciona datos de mosaicos estáticos; tileId=0x0CCA - graphic árbol.
- el valor contiene el resultado descrito en la sección Devoluciones; su significado no coincide con serial.

```csharp
var value = UO.GetTileHeight(1, 0x0CCA);
UO.Print("Tiledata height: " + Convert.ToString(value));
```

<a name="uo-gettileheight-2-leer-propiedad-graphic-de-un-elemento-encontrado---función-de-script"></a>
#### 2. Leer propiedad graphic de un elemento encontrado - función de script

**Parámetros y flujo de ejecución:**

- FindType devuelve serial. GetType lo convierte en numérico graphic.
- group=1 se usa para artículos; en tileId graphic se transmite, no el elemento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileHeight(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettileheight-3-leer-la-propiedad-del-terreno-bajo-el-personaje---clase-de-escenario"></a>
#### 3. Leer la propiedad del terreno bajo el personaje - clase de escenario

**Parámetros y flujo de ejecución:**

- Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa actual.
- land[0] contiene tierras graphic. group=0 selecciona datos de mosaicos de terreno. Para GetTileLayer/GetTileHeight el terreno da 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileHeight(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettilelayer"></a>
## UO.GetTileLayer

[Українська](UO-Topic-world-geometry#uo-gettilelayer) · [Русский](RU-UO-Topic-world-geometry#uo-gettilelayer) · [English](EN-UO-Topic-world-geometry#uo-gettilelayer) · [Deutsch](DE-UO-Topic-world-geometry#uo-gettilelayer) · [Français](FR-UO-Topic-world-geometry#uo-gettilelayer) · [Italiano](IT-UO-Topic-world-geometry#uo-gettilelayer) · [Español](ES-UO-Topic-world-geometry#uo-gettilelayer) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gettilelayer) · [日本語](JA-UO-Topic-world-geometry#uo-gettilelayer) · [한국어](KO-UO-Topic-world-geometry#uo-gettilelayer)

<a name="uo-gettilelayer-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetTileLayer(object? arg0, object? arg1);
```

Lee el número de capa de equipo de la entrada de datos del mosaico.

<a name="uo-gettilelayer-parámetros"></a>
### Parámetros

- `group` - 0 - mesa de tierra; 1 — tabla de estática graphic. La implementación considera cualquier grupo no nulo como una segunda tabla; utilice 0 o 1.
- `tileId`: entradas gráficas/type en mosaicos, generalmente el número entero 0…65535. Este no es el serial de un objeto o un índice de estática dentro de una celda.

<a name="uo-gettilelayer-valor-devuelto"></a>
### Valor devuelto

int — número de la capa de equipo graphic: por ejemplo 1=Rhand, 2=Lhand, 21=Backpack. Para una capa básica, faltante o nula, se devuelve 0. Este no es el orden de la estática en una celda, ni en un piso, ni en Z.

<a name="uo-gettilelayer-comportamiento"></a>
### Comportamiento

- Este comando lee la entrada de referencia graphic; Las coordenadas mundiales no son necesarias. group=0 y group=1 seleccionan tablas diferentes incluso si tileId es el mismo.
- La propiedad se lee de los datos graphic, no del estado actual de un elemento en particular.

<a name="uo-gettilelayer-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-gettilelayer-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetTileLayer(1, 0x0CCA);
UO.Print("GetTileLayer: " + Convert.ToString(result));
```

<a name="uo-gettilelayer-1-leer-propiedad-de-estática-conocida-graphic---script-directo"></a>
#### 1. Leer propiedad de estática conocida graphic - script directo

**Parámetros y flujo de ejecución:**

- group=1 selecciona datos de mosaicos estáticos; tileId=0x0CCA - graphic árbol.
- el valor contiene el resultado descrito en la sección Devoluciones; su significado no coincide con serial.

```csharp
var value = UO.GetTileLayer(1, 0x0CCA);
if (Truth(value == 1))
{
    UO.Print("Right-hand graphic");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettilelayer-2-leer-propiedad-graphic-de-un-elemento-encontrado---función-de-script"></a>
#### 2. Leer propiedad graphic de un elemento encontrado - función de script

**Parámetros y flujo de ejecución:**

- FindType devuelve serial. GetType lo convierte en numérico graphic.
- group=1 se usa para artículos; en tileId graphic se transmite, no el elemento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileLayer(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettilelayer-3-leer-la-propiedad-del-terreno-bajo-el-personaje---clase-de-escenario"></a>
#### 3. Leer la propiedad del terreno bajo el personaje - clase de escenario

**Parámetros y flujo de ejecución:**

- Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa actual.
- land[0] contiene tierras graphic. group=0 selecciona datos de mosaicos de terreno. Para GetTileLayer/GetTileHeight el terreno da 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileLayer(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettilename"></a>
## UO.GetTileName

[Українська](UO-Topic-world-geometry#uo-gettilename) · [Русский](RU-UO-Topic-world-geometry#uo-gettilename) · [English](EN-UO-Topic-world-geometry#uo-gettilename) · [Deutsch](DE-UO-Topic-world-geometry#uo-gettilename) · [Français](FR-UO-Topic-world-geometry#uo-gettilename) · [Italiano](IT-UO-Topic-world-geometry#uo-gettilename) · [Español](ES-UO-Topic-world-geometry#uo-gettilename) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gettilename) · [日本語](JA-UO-Topic-world-geometry#uo-gettilename) · [한국어](KO-UO-Topic-world-geometry#uo-gettilename)

<a name="uo-gettilename-firmas-de-c"></a>
### Firmas de C#

```csharp
string UO.GetTileName(object? arg0, object? arg1);
```

Lee el nombre graphic de la entrada de datos del mosaico.

<a name="uo-gettilename-parámetros"></a>
### Parámetros

- `group` - 0 - mesa de tierra; 1 — tabla de estática graphic. La implementación considera cualquier grupo no nulo como una segunda tabla; utilice 0 o 1.
- `tileId`: entradas gráficas/type en mosaicos, generalmente el número entero 0…65535. Este no es el serial de un objeto o un índice de estática dentro de una celda.

<a name="uo-gettilename-valor-devuelto"></a>
### Valor devuelto

string: nombre de los archivos de datos de mosaicos del juego. Una cadena vacía significa un nombre vacío o un tileId no válido. El nombre se toma de los recursos del juego y no se traduce automáticamente al idioma de la interfaz IDE. Este no es el nombre de un elemento específico del servidor.

<a name="uo-gettilename-comportamiento"></a>
### Comportamiento

- Este comando lee la entrada de referencia graphic; Las coordenadas mundiales no son necesarias. group=0 y group=1 seleccionan tablas diferentes incluso si tileId es el mismo.
- La propiedad se lee de los datos graphic, no del estado actual de un elemento en particular.

<a name="uo-gettilename-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-gettilename-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetTileName(1, 0x0CCA);
UO.Print("GetTileName: " + Convert.ToString(result));
```

<a name="uo-gettilename-1-leer-propiedad-de-estática-conocida-graphic---script-directo"></a>
#### 1. Leer propiedad de estática conocida graphic - script directo

**Parámetros y flujo de ejecución:**

- group=1 selecciona datos de mosaicos estáticos; tileId=0x0CCA - graphic árbol.
- el valor contiene el resultado descrito en la sección Devoluciones; su significado no coincide con serial.

```csharp
var value = UO.GetTileName(1, 0x0CCA);
if (Truth(value != ""))
{
    UO.Print(value);
}
else
{
    UO.Print("No tiledata name");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettilename-2-leer-propiedad-graphic-de-un-elemento-encontrado---función-de-script"></a>
#### 2. Leer propiedad graphic de un elemento encontrado - función de script

**Parámetros y flujo de ejecución:**

- FindType devuelve serial. GetType lo convierte en numérico graphic.
- group=1 se usa para artículos; en tileId graphic se transmite, no el elemento.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileName(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gettilename-3-leer-la-propiedad-del-terreno-bajo-el-personaje---clase-de-escenario"></a>
#### 3. Leer la propiedad del terreno bajo el personaje - clase de escenario

**Parámetros y flujo de ejecución:**

- Los dos primeros argumentos GetLandscapeTile son el mundo actual X/Y; el tercero es el mapa actual.
- land[0] contiene tierras graphic. group=0 selecciona datos de mosaicos de terreno. Para GetTileLayer/GetTileHeight el terreno da 0.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var graphic = land[0];
            var value = UO.GetTileName(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gettilexym"></a>
## UO.GetTileXYM

[Українська](UO-Topic-world-geometry#uo-gettilexym) · [Русский](RU-UO-Topic-world-geometry#uo-gettilexym) · [English](EN-UO-Topic-world-geometry#uo-gettilexym) · [Deutsch](DE-UO-Topic-world-geometry#uo-gettilexym) · [Français](FR-UO-Topic-world-geometry#uo-gettilexym) · [Italiano](IT-UO-Topic-world-geometry#uo-gettilexym) · [Español](ES-UO-Topic-world-geometry#uo-gettilexym) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gettilexym) · [日本語](JA-UO-Topic-world-geometry#uo-gettilexym) · [한국어](KO-UO-Topic-world-geometry#uo-gettilexym)

<a name="uo-gettilexym-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetTileXYM(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Lee el graphic ID coincidente de la cadena de objetos de la celda de la tarjeta de juego actualmente cargada.

<a name="uo-gettilexym-parámetros"></a>
### Parámetros

- `x` — Coordenada X celdas, int.
- `y` — Coordenada Y celdas, int.
- `map` — Número de tarjeta; debe coincidir con World.MapIndex y World.Map debe existir.
- `tileStart` — Borde gráfico inferior habilitado.
- `tileEnd`: el borde superior incluido del gráfico. El rango inverso no se reorganiza y no produce coincidencias.
- `uoPath`: el parámetro de compatibilidad se convierte a string, pero el puente actual no lo usa y no carga la otra carpeta de archivos UO.

<a name="uo-gettilexym-valor-devuelto"></a>
### Valor devuelto

Array int con quads planos [graphic,x,y,z,graphic,x,y,z,...]. El error del mapa muestra una matriz vacía y un mensaje; ninguna coincidencia también da como resultado una matriz vacía.

<a name="uo-gettilexym-comportamiento"></a>
### Comportamiento

- Sigue World.Map.GetTile(x,y).TNext y marca tileStart<=Graphic<=tileEnd. Los tipos de objetos no se filtran por separado: es una cadena de celdas, no solo elementos estáticos.
- El comando lee la geometría cargada del cliente. Los datos de otro mapa/faceta no se cargan. El parámetro uoPath no se utiliza para descargar archivos; el número de entradas es igual a la longitud de la matriz/4.

<a name="uo-gettilexym-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-gettilexym-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-gettilexym-1-todos-los-gráficos-de-la-celda-actual-son-un-guión-directo"></a>
#### 1. Todos los gráficos de la celda actual son un guión directo.

**Parámetros y flujo de ejecución:**

- Cada entrada ocupa cuatro int.

```csharp
var tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,"");
UO.Print(Convert.ToString(ArrayLength(tiles)/4));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-gettilexym-2-imprimir-graphic-y-altura---función-de-script"></a>
#### 2. Imprimir graphic y altura - función de script

**Parámetros y flujo de ejecución:**

- Los índices i y i+3 corresponden a graphic yz del mismo registro.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
    for (int i = (int)(0); i <= ArrayLength(tiles) - 1; i += (int)(4))
    {
        UO.Print(Convert.ToString(tiles[i]) + " " + Convert.ToString(tiles[i + 3]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-gettilexym-3-rango-inverso-clase-de-secuencia-de-comandos"></a>
#### 3. Rango inverso: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El rango 100..99 no contiene ningún graphic y produce una matriz vacía.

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
        var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 100, 99, "");
        UO.Print(Convert.ToString(ArrayLength(tiles)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```

---

<a name="uo-getuserstatic"></a>
## UO.GetUserStatic

[Українська](UO-Topic-world-geometry#uo-getuserstatic) · [Русский](RU-UO-Topic-world-geometry#uo-getuserstatic) · [English](EN-UO-Topic-world-geometry#uo-getuserstatic) · [Deutsch](DE-UO-Topic-world-geometry#uo-getuserstatic) · [Français](FR-UO-Topic-world-geometry#uo-getuserstatic) · [Italiano](IT-UO-Topic-world-geometry#uo-getuserstatic) · [Español](ES-UO-Topic-world-geometry#uo-getuserstatic) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getuserstatic) · [日本語](JA-UO-Topic-world-geometry#uo-getuserstatic) · [한국어](KO-UO-Topic-world-geometry#uo-getuserstatic)

<a name="uo-getuserstatic-firmas-de-c"></a>
### Firmas de C#

```csharp
string UO.GetUserStatic(object? arg0);
```

Lee un registro estático de usuario guardado.

<a name="uo-getuserstatic-parámetros"></a>
### Parámetros

- `id` - int ID, obtenido por AddUserStatic; no el graphic/type y no el serial del mundo.

<a name="uo-getuserstatic-valor-devuelto"></a>
### Valor devuelto

string — registro serializado guardado; desconocido ID da una cadena vacía.

<a name="uo-getuserstatic-comportamiento"></a>
### Comportamiento

- state.UserStatics.TryGetValue devuelve la cadena sin analizarla. Notación geométrica - "graphic|x|y|z|hue|map"; Las entradas de texto antiguas pueden ser texto diferente.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

<a name="uo-getuserstatic-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getuserstatic-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetUserStatic(1);
UO.Print("GetUserStatic: " + Convert.ToString(result));
```

<a name="uo-getuserstatic-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee un registro estático de usuario guardado.

```csharp
UO.Print(UO.GetUserStatic(1));
```

<a name="uo-getuserstatic-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- state.UserStatics.TryGetValue devuelve la cadena sin analizarla. Notación geométrica - "graphic|x|y|z|hue|map"; Las entradas de texto antiguas pueden ser texto diferente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getuserstatic-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.GetUserStatic(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getuserstatics"></a>
## UO.GetUserStatics

[Українська](UO-Topic-world-geometry#uo-getuserstatics) · [Русский](RU-UO-Topic-world-geometry#uo-getuserstatics) · [English](EN-UO-Topic-world-geometry#uo-getuserstatics) · [Deutsch](DE-UO-Topic-world-geometry#uo-getuserstatics) · [Français](FR-UO-Topic-world-geometry#uo-getuserstatics) · [Italiano](IT-UO-Topic-world-geometry#uo-getuserstatics) · [Español](ES-UO-Topic-world-geometry#uo-getuserstatics) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getuserstatics) · [日本語](JA-UO-Topic-world-geometry#uo-getuserstatics) · [한국어](KO-UO-Topic-world-geometry#uo-getuserstatics)

<a name="uo-getuserstatics-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetUserStatics();
```

Lee el estado.UserStatics.

<a name="uo-getuserstatics-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getuserstatics-valor-devuelto"></a>
### Valor devuelto

Matriz de cadenas [id, serializedText], ordenadas por id. Cada identificación es int, serializedText - string; un diccionario vacío da una matriz vacía.

<a name="uo-getuserstatics-comportamiento"></a>
### Comportamiento

- Lee el estado.UserStatics. La notación geométrica se almacena como "graphic|x|y|z|hue|map"; las entradas de texto más antiguas AddUserStatic pueden tener un formato diferente. Estas son entradas de usuarios locales, no todos mapas estáticos.
- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

<a name="uo-getuserstatics-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getuserstatics-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetUserStatics();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getuserstatics-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee el estado.UserStatics.

```csharp
var records = UO.GetUserStatics();
UO.Print(UO.GetArrayLength(records));
```

<a name="uo-getuserstatics-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Lee el estado.UserStatics. La notación geométrica se almacena como "graphic|x|y|z|hue|map"; las entradas de texto más antiguas AddUserStatic pueden tener un formato diferente. Estas son entradas de usuarios locales, no todos mapas estáticos.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var records = UO.GetUserStatics();
    if (Truth(UO.GetArrayLength(records) > 0))
    {
        UO.Print(records[0][0]);
        UO.Print(records[0][1]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getuserstatics-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Lee el estado local actual. No hay paquete, objetivo o actualización automática; las lecturas individuales pueden ver diferentes estados.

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
        var before = UO.GetUserStatics();
        UO.Wait(500);
        var after = UO.GetUserStatics();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```

---

<a name="uo-getworldcell"></a>
## UO.GetWorldCell

[Українська](UO-Topic-world-geometry#uo-getworldcell) · [Русский](RU-UO-Topic-world-geometry#uo-getworldcell) · [English](EN-UO-Topic-world-geometry#uo-getworldcell) · [Deutsch](DE-UO-Topic-world-geometry#uo-getworldcell) · [Français](FR-UO-Topic-world-geometry#uo-getworldcell) · [Italiano](IT-UO-Topic-world-geometry#uo-getworldcell) · [Español](ES-UO-Topic-world-geometry#uo-getworldcell) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getworldcell) · [日本語](JA-UO-Topic-world-geometry#uo-getworldcell) · [한국어](KO-UO-Topic-world-geometry#uo-getworldcell)

<a name="uo-getworldcell-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetWorldCell(object? arg0, object? arg1);
dynamic UO.GetWorldCell(object? arg0, object? arg1, object? arg2);
```

Lee registros terrestres extendidos, registros aéreos y elementos mundiales cargados en el área seleccionada.

<a name="uo-getworldcell-parámetros"></a>
### Parámetros

- `x` — Celda X del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `y` — Celda Y del mapa actualmente cargado; coordenada mundial, no posición dentro del gump.
- `map` — Número de tarjeta. Si este argumento no está presente en el formulario seleccionado, se utiliza el mapa actual. El cliente real sólo lee mosaicos del mapa actualmente cargado.

<a name="uo-getworldcell-valor-devuelto"></a>
### Valor devuelto

Conjunto de registros. Cada elemento result[i] tiene el siguiente formato:

Matriz de campos 11 de un registro; los índices comienzan con 0:

- `[0] kind` — string: "tierra", "estático" o "object".
- `[1] serial` - int: serial elemento dinámico; para tierra/estático es 0.
- `[2] graphic` - int: gráficos type.
- `[3] x`, `[4] y` - int: coordenadas mundiales de la celda.
- `[5] z` - int: la altura de la base en el mundo.
- `[6] hue` - int: color, cerca del suelo 0.
- `[7] flags` - int: bajo 32 bits de indicadores de datos de mosaico.
- `[8] name` - string: nombre de Tiledata.
- `[9] layer` - int: capa de equipo de Tiledata, cerca del suelo 0; no es un índice estático.
- `[10] height` - int: altura graphic desde los datos del mosaico, cerca del suelo 0; no la coordenada Z.

ArrayLength(resultado): la cantidad de registros, no la cantidad de celdas ni la cantidad de pasos de ruta. El resultado puede estar vacío. Un x/y puede tener varias entradas con diferente Z. La entrada "object" tiene serial; la entrada "estática" no tiene un serial utilizable.

<a name="uo-getworldcell-comportamiento"></a>
### Comportamiento

- Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin ese mensaje.
- Los índices de matriz comienzan con 0. Marque ArrayLength antes de leer el campo. Z representa la altitud mundial; la capa es la propiedad del equipo de Tiledata y el índice es el número de serie de la entrada de la celda.
- La parte estática usa GetStaticTiles: su selección actual también incluye Multi/Item. Un elemento mundial también puede aparecer como "object" con serial; No trate cada entrada como un elemento único.
- GetWorldTilesArray limita la región de las celdas 1 000 000. Exceder las coordenadas fuera de 0…65535/mapa fuera de 0…255 provoca un error de comando en lugar de una matriz parcial. Para realizar votaciones frecuentes, elija un área pequeña.

<a name="uo-getworldcell-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getworldcell-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetWorldCell(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getworldcell-1-contar-y-enumerar-registros-guión-directo"></a>
#### 1. Contar y enumerar registros: guión directo

**Parámetros y flujo de ejecución:**

- GetWorldCell lee una celda; GetWorldTilesArray en este ejemplo lee el cuadrado 3×3 con los bordes habilitados.
- celdas [i] es una matriz anidada. mosaico[0] - categoría, [2] - graphic, [5] - Z.

```csharp
var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworldcell-2-mostrar-solo-entradas-con-el-elemento-serial---función-de-script"></a>
#### 2. Mostrar solo entradas con el elemento serial - función de script

**Parámetros y flujo de ejecución:**

- El área se selecciona por coordenadas, no por contenedor.
- La verificación kind="object" separa los artículos en serie de tierra/estático; [1] contiene serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworldcell-3-seleccionar-registros-a-la-altura-de-los-caracteres-clase-de-secuencia-de-comandos"></a>
#### 3. Seleccionar registros a la altura de los caracteres: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Tile[5] y GetZ() se comparan en las mismas unidades de altura mundial.
- Igualdad Z filtra la base, pero no significa transitabilidad ni coincidencia de todo el suelo.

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
        var cells = UO.GetWorldCell(UO.GetX(), UO.GetY());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getworldnum"></a>
## UO.GetWorldNum

[Українська](UO-Topic-world-geometry#uo-getworldnum) · [Русский](RU-UO-Topic-world-geometry#uo-getworldnum) · [English](EN-UO-Topic-world-geometry#uo-getworldnum) · [Deutsch](DE-UO-Topic-world-geometry#uo-getworldnum) · [Français](FR-UO-Topic-world-geometry#uo-getworldnum) · [Italiano](IT-UO-Topic-world-geometry#uo-getworldnum) · [Español](ES-UO-Topic-world-geometry#uo-getworldnum) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getworldnum) · [日本語](JA-UO-Topic-world-geometry#uo-getworldnum) · [한국어](KO-UO-Topic-world-geometry#uo-getworldnum)

<a name="uo-getworldnum-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetWorldNum();
```

Lee el número de tarjeta actual del modelo del cliente.

<a name="uo-getworldnum-parámetros"></a>
### Parámetros

No hay parámetros.

<a name="uo-getworldnum-valor-devuelto"></a>
### Valor devuelto

int — índice de la tarjeta actual del cliente, normalmente 0=Felucca, 1=Trammel, 2=Ilshenar, 3=Malas, 4=Tokuno, 5=Ter Mur. El servidor de usuario puede utilizar un juego de tarjetas diferente. 0 es un mapa completo, no una señal de error.

<a name="uo-getworldnum-comportamiento"></a>
### Comportamiento

- Se leen los datos locales ya recibidos. La solicitud no abre el estado y no obliga al servidor a enviar una actualización. Después de la muerte, la transición del mapa o la eliminación de un objeto, los valores pueden cambiar entre dos llamadas.
- Estas son funciones de lectura: al asignar el resultado a una variable se guarda la instantánea. No cambia las características del personaje. Los nombres no distinguen entre mayúsculas y minúsculas; utilice exactamente el formulario que se muestra con el número requerido de argumentos.

<a name="uo-getworldnum-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getworldnum-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetWorldNum();
UO.Print("GetWorldNum: " + Convert.ToString(result));
```

<a name="uo-getworldnum-1-muestra-el-valor-actual-de-tu-personaje---script-directo"></a>
#### 1. Muestra el valor actual de tu personaje - script directo

**Parámetros y flujo de ejecución:**

- La llamada sin argumentos hace referencia a self. El número de tarjeta actual se almacena en valor.
- Convertir.ToString convierte el número que se generará y no cambia el significado del resultado.

```csharp
var value = UO.GetWorldNum();
UO.Print("GetWorldNum: " + Convert.ToString(value));
```

<a name="uo-getworldnum-2-usar-valor-en-la-validación-de-la-aplicación-función-de-secuencia-de-comandos"></a>
#### 2. Usar valor en la validación de la aplicación: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El valor se lee una vez sin ningún argumento. El número de tarjeta actual se utiliza en el cálculo o condición que se muestra.
- Los umbrales numéricos son ejemplos de condiciones de script y no de límites de nuevos clientes. El campo almacena las unidades de servidor y las restricciones descritas anteriormente.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetWorldNum();
    var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), value);
    UO.Print("Land record length: " + Convert.ToString(ArrayLength(land)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getworldnum-3-mira-el-cambio-en-un-segundo---clase-de-guión"></a>
#### 3. Mira el cambio en un segundo - clase de guión

**Parámetros y flujo de ejecución:**

- Ambas llamadas sin argumento leen su valor actual. UO.Wait(1000) da una pausa de milisegundos entre disparos.
- El cambio comparado es el número de la tarjeta actual. Un ejemplo no cambia nada en el mundo y no espera sin cesar. Es posible que se pierdan los eventos ocurridos dentro de este segundo.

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
        var before = UO.GetWorldNum();
        await Delay(1000);
        var after = UO.GetWorldNum();
        if (Truth(before != after))
        {
            UO.Print("Before: " + Convert.ToString(before) + "; after: " + Convert.ToString(after));
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getworldtilesarray"></a>
## UO.GetWorldTilesArray

[Українська](UO-Topic-world-geometry#uo-getworldtilesarray) · [Русский](RU-UO-Topic-world-geometry#uo-getworldtilesarray) · [English](EN-UO-Topic-world-geometry#uo-getworldtilesarray) · [Deutsch](DE-UO-Topic-world-geometry#uo-getworldtilesarray) · [Français](FR-UO-Topic-world-geometry#uo-getworldtilesarray) · [Italiano](IT-UO-Topic-world-geometry#uo-getworldtilesarray) · [Español](ES-UO-Topic-world-geometry#uo-getworldtilesarray) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getworldtilesarray) · [日本語](JA-UO-Topic-world-geometry#uo-getworldtilesarray) · [한국어](KO-UO-Topic-world-geometry#uo-getworldtilesarray)

<a name="uo-getworldtilesarray-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.GetWorldTilesArray(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Lee registros terrestres extendidos, registros aéreos y elementos mundiales cargados en el área seleccionada.

<a name="uo-getworldtilesarray-parámetros"></a>
### Parámetros

- `minX` — El primer borde X del rectángulo, incluido; 0…65535.
- `minY` — El primer borde Y del rectángulo, incluido; 0…65535.
- `maxX` — Segundo límite incluido X; la menor/mayor de las dos X se selecciona automáticamente.
- `maxY` — Segundo límite incluido Y; la menor/mayor de las dos Y se selecciona automáticamente.
- `map` — Número de tarjeta. Si este argumento no está presente en el formulario seleccionado, se utiliza el mapa actual. El cliente real sólo lee mosaicos del mapa actualmente cargado.

<a name="uo-getworldtilesarray-valor-devuelto"></a>
### Valor devuelto

Conjunto de registros. Cada elemento result[i] tiene el siguiente formato:

Matriz de campos 11 de un registro; los índices comienzan con 0:

- `[0] kind` — string: "tierra", "estático" o "object".
- `[1] serial` - int: serial elemento dinámico; para tierra/estático es 0.
- `[2] graphic` - int: gráficos type.
- `[3] x`, `[4] y` - int: coordenadas mundiales de la celda.
- `[5] z` - int: la altura de la base en el mundo.
- `[6] hue` - int: color, cerca del suelo 0.
- `[7] flags` - int: bajo 32 bits de indicadores de datos de mosaico.
- `[8] name` - string: nombre de Tiledata.
- `[9] layer` - int: capa de equipo de Tiledata, cerca del suelo 0; no es un índice estático.
- `[10] height` - int: altura graphic desde los datos del mosaico, cerca del suelo 0; no la coordenada Z.

ArrayLength(resultado): la cantidad de registros, no la cantidad de celdas ni la cantidad de pasos de ruta. El resultado puede estar vacío. Un x/y puede tener varias entradas con diferente Z. La entrada "object" tiene serial; la entrada "estática" no tiene un serial utilizable.

<a name="uo-getworldtilesarray-comportamiento"></a>
### Comportamiento

- Los datos se refieren al mapa actualmente cargado. Otra tarjeta o celda inalcanzable da como resultado una matriz vacía. Las consultas directas en mosaico también pueden informar discrepancias en los mapas; GetWorldCell y GetWorldTilesArray devuelven inmediatamente una matriz vacía sin ese mensaje.
- Los índices de matriz comienzan con 0. Marque ArrayLength antes de leer el campo. Z representa la altitud mundial; la capa es la propiedad del equipo de Tiledata y el índice es el número de serie de la entrada de la celda.
- La parte estática usa GetStaticTiles: su selección actual también incluye Multi/Item. Un elemento mundial también puede aparecer como "object" con serial; No trate cada entrada como un elemento único.
- GetWorldTilesArray limita la región de las celdas 1 000 000. Exceder las coordenadas fuera de 0…65535/mapa fuera de 0…255 provoca un error de comando en lugar de una matriz parcial. Para realizar votaciones frecuentes, elija un área pequeña.

<a name="uo-getworldtilesarray-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getworldtilesarray-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getworldtilesarray-1-contar-y-enumerar-registros-guión-directo"></a>
#### 1. Contar y enumerar registros: guión directo

**Parámetros y flujo de ejecución:**

- GetWorldCell lee una celda; GetWorldTilesArray en este ejemplo lee el cuadrado 3×3 con los bordes habilitados.
- celdas [i] es una matriz anidada. mosaico[0] - categoría, [2] - graphic, [5] - Z.

```csharp
var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworldtilesarray-2-mostrar-solo-entradas-con-el-elemento-serial---función-de-script"></a>
#### 2. Mostrar solo entradas con el elemento serial - función de script

**Parámetros y flujo de ejecución:**

- El área se selecciona por coordenadas, no por contenedor.
- La verificación kind="object" separa los artículos en serie de tierra/estático; [1] contiene serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getworldtilesarray-3-seleccionar-registros-a-la-altura-de-los-caracteres-clase-de-secuencia-de-comandos"></a>
#### 3. Seleccionar registros a la altura de los caracteres: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- Tile[5] y GetZ() se comparan en las mismas unidades de altura mundial.
- Igualdad Z filtra la base, pero no significa transitabilidad ni coincidencia de todo el suelo.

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
        var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getx"></a>
## UO.GetX

[Українська](UO-Topic-world-geometry#uo-getx) · [Русский](RU-UO-Topic-world-geometry#uo-getx) · [English](EN-UO-Topic-world-geometry#uo-getx) · [Deutsch](DE-UO-Topic-world-geometry#uo-getx) · [Français](FR-UO-Topic-world-geometry#uo-getx) · [Italiano](IT-UO-Topic-world-geometry#uo-getx) · [Español](ES-UO-Topic-world-geometry#uo-getx) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getx) · [日本語](JA-UO-Topic-world-geometry#uo-getx) · [한국어](KO-UO-Topic-world-geometry#uo-getx)

<a name="uo-getx-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetX();
int UO.GetX(object? arg0);
```

Lee el campo X del objeto cargado o carácter actual.

<a name="uo-getx-parámetros"></a>
### Parámetros

- `id` es el Serie/ID del objeto, no graphic/type. Número, cadena hexadecimal, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia se verifica mediante Exists. El formulario registrado sin argumentos utiliza self.
- `ObjID` es el Serie/ID del objeto, no graphic/type. Número, cadena hexadecimal, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia se verifica mediante Exists. El formulario registrado sin argumentos utiliza self.

<a name="uo-getx-valor-devuelto"></a>
### Valor devuelto

int es la coordenada X. Para un objeto desconocido, se devuelve 0. El cero también es una coordenada válida. Medido en celdas para objetos del mundo; Estos no son píxeles de la pantalla.

<a name="uo-getx-comportamiento"></a>
### Comportamiento

- Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.
- Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Marque Exists y las condiciones de una acción en particular.
- Para un personaje u objeto en tierra, esta es la coordenada mundial. El artículo dentro del contenedor tiene una posición X/Y dentro del chicle; el comando no los traduce a las coordenadas mundiales del propietario.
- Se lee la coordenada actual del objeto. Los pasos en espera de confirmación no se convierten en cálculos de ruta mediante este comando.

<a name="uo-getx-ejemplo-csx"></a>
### Ejemplo .csx

```csharp
int x = UO.GetX();
UO.Print($"X = {x}");
```

<a name="uo-getx-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getx-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetX();
UO.Print("GetX: " + Convert.ToString(result));
```

<a name="uo-getx-1-lea-su-coordenada---guión-directo"></a>
#### 1. Lea su coordenada - guión directo

**Parámetros y flujo de ejecución:**

- El formulario sin argumento selecciona self, el carácter actual.
- La posición contiene la coordenada X, no serial.

```csharp
var position = UO.GetX();
UO.Print("X: " + Convert.ToString(position));
```

<a name="uo-getx-2-comparar-con-el-carácter-seleccionado---función-de-script"></a>
#### 2. Comparar con el carácter seleccionado - función de script

**Parámetros y flujo de ejecución:**

- lasttarget debe apuntar al personaje o elemento cargado en el suelo.
- delta: diferencia a lo largo de un eje. No es la longitud del recorrido; el valor puede ser negativo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetX(other) - UO.GetX();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getx-3-recuerde-señalar-y-comparar-más-tarde---clase-de-script"></a>
#### 3. Recuerde señalar y comparar más tarde - clase de script

**Parámetros y flujo de ejecución:**

- id="self" es una forma explícita de selección de caracteres. UO.Wait=500 milisegundos.
- La comparación muestra el cambio únicamente en el eje X. Aquí no se tienen en cuenta los cambios en el otro eje ni la rotación.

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
        var before = UO.GetX("self");
        await Delay(500);
        var after = UO.GetX("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-gety"></a>
## UO.GetY

[Українська](UO-Topic-world-geometry#uo-gety) · [Русский](RU-UO-Topic-world-geometry#uo-gety) · [English](EN-UO-Topic-world-geometry#uo-gety) · [Deutsch](DE-UO-Topic-world-geometry#uo-gety) · [Français](FR-UO-Topic-world-geometry#uo-gety) · [Italiano](IT-UO-Topic-world-geometry#uo-gety) · [Español](ES-UO-Topic-world-geometry#uo-gety) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-gety) · [日本語](JA-UO-Topic-world-geometry#uo-gety) · [한국어](KO-UO-Topic-world-geometry#uo-gety)

<a name="uo-gety-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetY();
int UO.GetY(object? arg0);
```

Lee el campo Y del objeto cargado o carácter actual.

<a name="uo-gety-parámetros"></a>
### Parámetros

- `id` es el Serie/ID del objeto, no graphic/type. Número, cadena hexadecimal, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia se verifica mediante Exists. El formulario registrado sin argumentos utiliza self.
- `ObjID` es el Serie/ID del objeto, no graphic/type. Número, cadena hexadecimal, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia se verifica mediante Exists. El formulario registrado sin argumentos utiliza self.

<a name="uo-gety-valor-devuelto"></a>
### Valor devuelto

int es la coordenada Y. Para un objeto desconocido, se devuelve 0. El cero también es una coordenada válida. Medido en celdas para objetos del mundo; Estos no son píxeles de la pantalla.

<a name="uo-gety-comportamiento"></a>
### Comportamiento

- Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.
- Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Marque Exists y las condiciones de una acción en particular.
- Para un personaje u objeto en tierra, esta es la coordenada mundial. El artículo dentro del contenedor tiene una posición X/Y dentro del chicle; el comando no los traduce a las coordenadas mundiales del propietario.
- Se lee la coordenada actual del objeto. Los pasos en espera de confirmación no se convierten en cálculos de ruta mediante este comando.

<a name="uo-gety-ejemplo-csx"></a>
### Ejemplo .csx

```csharp
int y = UO.GetY();
UO.Print($"Y = {y}");
```

<a name="uo-gety-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-gety-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetY();
UO.Print("GetY: " + Convert.ToString(result));
```

<a name="uo-gety-1-lea-su-coordenada---guión-directo"></a>
#### 1. Lea su coordenada - guión directo

**Parámetros y flujo de ejecución:**

- El formulario sin argumento selecciona self, el carácter actual.
- La posición contiene la coordenada Y, no serial.

```csharp
var position = UO.GetY();
UO.Print("Y: " + Convert.ToString(position));
```

<a name="uo-gety-2-comparar-con-el-carácter-seleccionado---función-de-script"></a>
#### 2. Comparar con el carácter seleccionado - función de script

**Parámetros y flujo de ejecución:**

- lasttarget debe apuntar al personaje o elemento cargado en el suelo.
- delta: diferencia a lo largo de un eje. No es la longitud del recorrido; el valor puede ser negativo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetY(other) - UO.GetY();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-gety-3-recuerde-señalar-y-comparar-más-tarde---clase-de-script"></a>
#### 3. Recuerde señalar y comparar más tarde - clase de script

**Parámetros y flujo de ejecución:**

- id="self" es una forma explícita de selección de caracteres. UO.Wait=500 milisegundos.
- La comparación muestra el cambio únicamente en el eje Y. Aquí no se tienen en cuenta los cambios en el otro eje ni la rotación.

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
        var before = UO.GetY("self");
        await Delay(500);
        var after = UO.GetY("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-getz"></a>
## UO.GetZ

[Українська](UO-Topic-world-geometry#uo-getz) · [Русский](RU-UO-Topic-world-geometry#uo-getz) · [English](EN-UO-Topic-world-geometry#uo-getz) · [Deutsch](DE-UO-Topic-world-geometry#uo-getz) · [Français](FR-UO-Topic-world-geometry#uo-getz) · [Italiano](IT-UO-Topic-world-geometry#uo-getz) · [Español](ES-UO-Topic-world-geometry#uo-getz) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-getz) · [日本語](JA-UO-Topic-world-geometry#uo-getz) · [한국어](KO-UO-Topic-world-geometry#uo-getz)

<a name="uo-getz-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.GetZ();
int UO.GetZ(object? arg0);
```

Lee el campo Z del objeto cargado o carácter actual.

<a name="uo-getz-parámetros"></a>
### Parámetros

- `id` es el Serie/ID del objeto, no graphic/type. Número, cadena hexadecimal, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia se verifica mediante Exists. El formulario registrado sin argumentos utiliza self.
- `ObjID` es el Serie/ID del objeto, no graphic/type. Número, cadena hexadecimal, nombre estándar self/backpack/lasttarget/lastobject/lastcontainer/laststatus/finditem/lastcorpse o nombre AddObject. Se debe establecer el alias; La existencia se verifica mediante Exists. El formulario registrado sin argumentos utiliza self.

<a name="uo-getz-valor-devuelto"></a>
### Valor devuelto

int es la altura de Z. Para un objeto desconocido, se devuelve 0. El cero también es una coordenada válida. Height can be negative; Esta no es una capa de equipo ni un índice estático.

<a name="uo-getz-comportamiento"></a>
### Comportamiento

- Se leen los últimos datos ya conocidos por el cliente; la solicitud de actualización no se envía al servidor.
- Un objeto desconocido y una propiedad que aún no se ha recuperado pueden tener un valor nulo/vacío. Marque Exists y las condiciones de una acción en particular.
- Para un personaje u objeto en tierra, esta es la coordenada mundial. El artículo dentro del contenedor tiene una posición X/Y dentro del chicle; el comando no los traduce a las coordenadas mundiales del propietario.
- Se lee la coordenada actual del objeto. Los pasos en espera de confirmación no se convierten en cálculos de ruta mediante este comando.

<a name="uo-getz-ejemplo-csx"></a>
### Ejemplo .csx

```csharp
int z = UO.GetZ();
UO.Print($"Z = {z}");
```

<a name="uo-getz-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-getz-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.GetZ();
UO.Print("GetZ: " + Convert.ToString(result));
```

<a name="uo-getz-1-lea-su-coordenada---guión-directo"></a>
#### 1. Lea su coordenada - guión directo

**Parámetros y flujo de ejecución:**

- El formulario sin argumento selecciona self, el carácter actual.
- La posición contiene la altura de Z, no serial.

```csharp
var position = UO.GetZ();
UO.Print("Z: " + Convert.ToString(position));
```

<a name="uo-getz-2-comparar-con-el-carácter-seleccionado---función-de-script"></a>
#### 2. Comparar con el carácter seleccionado - función de script

**Parámetros y flujo de ejecución:**

- lasttarget debe apuntar al personaje o elemento cargado en el suelo.
- delta: diferencia a lo largo de un eje. No es la longitud del recorrido; el valor puede ser negativo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var other = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(other)))
    {
        var delta = UO.GetZ(other) - UO.GetZ();
        UO.Print("Difference: " + Convert.ToString(delta));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getz-3-recuerde-señalar-y-comparar-más-tarde---clase-de-script"></a>
#### 3. Recuerde señalar y comparar más tarde - clase de script

**Parámetros y flujo de ejecución:**

- id="self" es una forma explícita de selección de caracteres. UO.Wait=500 milisegundos.
- La comparación muestra el cambio únicamente en el eje Z. Aquí no se tienen en cuenta los cambios en el otro eje ni la rotación.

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
        var before = UO.GetZ("self");
        await Delay(500);
        var after = UO.GetZ("self");
        if (Truth(before != after))
        {
            UO.Print("Coordinate changed");
        }

        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-isminetile"></a>
## UO.IsMineTile

[Українська](UO-Topic-world-geometry#uo-isminetile) · [Русский](RU-UO-Topic-world-geometry#uo-isminetile) · [English](EN-UO-Topic-world-geometry#uo-isminetile) · [Deutsch](DE-UO-Topic-world-geometry#uo-isminetile) · [Français](FR-UO-Topic-world-geometry#uo-isminetile) · [Italiano](IT-UO-Topic-world-geometry#uo-isminetile) · [Español](ES-UO-Topic-world-geometry#uo-isminetile) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-isminetile) · [日本語](JA-UO-Topic-world-geometry#uo-isminetile) · [한국어](KO-UO-Topic-world-geometry#uo-isminetile)

<a name="uo-isminetile-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.IsMineTile(object? arg0, object? arg1);
```

Comprueba las características de una celda con los datos del mapa local.

<a name="uo-isminetile-parámetros"></a>
### Parámetros

- `x` — int X celdas de la tarjeta actual; coordenada mundial, no un píxel de pantalla.
- `y` — int Y celdas de la tarjeta actual; coordenada mundial, no un píxel de pantalla.

<a name="uo-isminetile-valor-devuelto"></a>
### Valor devuelto

Indicador numérico int: 1: se encontró un objeto que coincidía con la condición; 0 - no existe tal objeto o la celda/tarjeta es inaccesible.

<a name="uo-isminetile-comportamiento"></a>
### Comportamiento

- AnyTileAt omite la cadena TNext de la celda cargada. Condición IsMineTile: Estática/Multi con StaticFilters.IsRock o un nombre que contenga cueva, montaña o roca, sin distinguir entre mayúsculas y minúsculas.
- La verificación describe los filtros/datos de mosaico locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

<a name="uo-isminetile-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-isminetile-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsMineTile(UO.GetX(), UO.GetY());
UO.Print("IsMineTile: " + Convert.ToString(result));
```

<a name="uo-isminetile-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Comprueba las características de una celda con los datos del mapa local.

```csharp
UO.Print(UO.IsMineTile(UO.GetX(), UO.GetY()));
```

<a name="uo-isminetile-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- AnyTileAt omite la cadena TNext de la celda cargada. Condición IsMineTile: Estática/Multi con StaticFilters.IsRock o un nombre que contenga cueva, montaña o roca, sin distinguir entre mayúsculas y minúsculas.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsMineTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isminetile-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La verificación describe los filtros/datos de mosaico locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsMineTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsMineTile(x, y));
        return null;
    }
}
```

---

<a name="uo-istreetile"></a>
## UO.IsTreeTile

[Українська](UO-Topic-world-geometry#uo-istreetile) · [Русский](RU-UO-Topic-world-geometry#uo-istreetile) · [English](EN-UO-Topic-world-geometry#uo-istreetile) · [Deutsch](DE-UO-Topic-world-geometry#uo-istreetile) · [Français](FR-UO-Topic-world-geometry#uo-istreetile) · [Italiano](IT-UO-Topic-world-geometry#uo-istreetile) · [Español](ES-UO-Topic-world-geometry#uo-istreetile) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-istreetile) · [日本語](JA-UO-Topic-world-geometry#uo-istreetile) · [한국어](KO-UO-Topic-world-geometry#uo-istreetile)

<a name="uo-istreetile-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.IsTreeTile(object? arg0, object? arg1);
```

Comprueba las características de una celda con los datos del mapa local.

<a name="uo-istreetile-parámetros"></a>
### Parámetros

- `x` — int X celdas de la tarjeta actual; coordenada mundial, no un píxel de pantalla.
- `y` — int Y celdas de la tarjeta actual; coordenada mundial, no un píxel de pantalla.

<a name="uo-istreetile-valor-devuelto"></a>
### Valor devuelto

Indicador numérico int: 1: se encontró un objeto que coincidía con la condición; 0 - no existe tal objeto o la celda/tarjeta es inaccesible.

<a name="uo-istreetile-comportamiento"></a>
### Comportamiento

- AnyTileAt omite la cadena TNext de la celda cargada. Condición IsTreeTile: Estática/Multi reconocida por StaticFilters.IsTree.
- La verificación describe los filtros/datos de mosaico locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

<a name="uo-istreetile-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-istreetile-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsTreeTile(UO.GetX(), UO.GetY());
UO.Print("IsTreeTile: " + Convert.ToString(result));
```

<a name="uo-istreetile-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Comprueba las características de una celda con los datos del mapa local.

```csharp
UO.Print(UO.IsTreeTile(UO.GetX(), UO.GetY()));
```

<a name="uo-istreetile-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- AnyTileAt omite la cadena TNext de la celda cargada. Condición IsTreeTile: Estática/Multi reconocida por StaticFilters.IsTree.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsTreeTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-istreetile-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La verificación describe los filtros/datos de mosaico locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsTreeTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsTreeTile(x, y));
        return null;
    }
}
```

---

<a name="uo-iswatertile"></a>
## UO.IsWaterTile

[Українська](UO-Topic-world-geometry#uo-iswatertile) · [Русский](RU-UO-Topic-world-geometry#uo-iswatertile) · [English](EN-UO-Topic-world-geometry#uo-iswatertile) · [Deutsch](DE-UO-Topic-world-geometry#uo-iswatertile) · [Français](FR-UO-Topic-world-geometry#uo-iswatertile) · [Italiano](IT-UO-Topic-world-geometry#uo-iswatertile) · [Español](ES-UO-Topic-world-geometry#uo-iswatertile) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-iswatertile) · [日本語](JA-UO-Topic-world-geometry#uo-iswatertile) · [한국어](KO-UO-Topic-world-geometry#uo-iswatertile)

<a name="uo-iswatertile-firmas-de-c"></a>
### Firmas de C#

```csharp
int UO.IsWaterTile(object? arg0, object? arg1);
```

Comprueba las características de una celda con los datos del mapa local.

<a name="uo-iswatertile-parámetros"></a>
### Parámetros

- `x` — int X celdas de la tarjeta actual; coordenada mundial, no un píxel de pantalla.
- `y` — int Y celdas de la tarjeta actual; coordenada mundial, no un píxel de pantalla.

<a name="uo-iswatertile-valor-devuelto"></a>
### Valor devuelto

Indicador numérico int: 1: se encontró un objeto que coincidía con la condición; 0 - no existe tal objeto o la celda/tarjeta es inaccesible.

<a name="uo-iswatertile-comportamiento"></a>
### Comportamiento

- AnyTileAt omite la cadena TNext de la celda cargada. Condición IsWaterTile: Aterrizar con TileData.IsWet o un objeto con estática válida graphic y bandera IsWet.
- La verificación describe los filtros/datos de mosaico locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

<a name="uo-iswatertile-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-iswatertile-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.IsWaterTile(UO.GetX(), UO.GetY());
UO.Print("IsWaterTile: " + Convert.ToString(result));
```

<a name="uo-iswatertile-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Comprueba las características de una celda con los datos del mapa local.

```csharp
UO.Print(UO.IsWaterTile(UO.GetX(), UO.GetY()));
```

<a name="uo-iswatertile-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- AnyTileAt omite la cadena TNext de la celda cargada. Condición IsWaterTile: Aterrizar con TileData.IsWet o un objeto con estática válida graphic y bandera IsWet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    if (Truth(UO.IsWaterTile(x, y)))
    {
        UO.Print("Local tile predicate matched");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-iswatertile-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La verificación describe los filtros/datos de mosaico locales. No promete la disponibilidad de un recurso minado, capacidad para cruzar el país, alcance o permiso del servidor para minar.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var before = UO.IsWaterTile(x, y);
        UO.Wait(500);
        UO.Print(before = UO.IsWaterTile(x, y));
        return null;
    }
}
```

---

<a name="uo-isworldcellpassable"></a>
## UO.IsWorldCellPassable

[Українська](UO-Topic-world-geometry#uo-isworldcellpassable) · [Русский](RU-UO-Topic-world-geometry#uo-isworldcellpassable) · [English](EN-UO-Topic-world-geometry#uo-isworldcellpassable) · [Deutsch](DE-UO-Topic-world-geometry#uo-isworldcellpassable) · [Français](FR-UO-Topic-world-geometry#uo-isworldcellpassable) · [Italiano](IT-UO-Topic-world-geometry#uo-isworldcellpassable) · [Español](ES-UO-Topic-world-geometry#uo-isworldcellpassable) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-isworldcellpassable) · [日本語](JA-UO-Topic-world-geometry#uo-isworldcellpassable) · [한국어](KO-UO-Topic-world-geometry#uo-isworldcellpassable)

<a name="uo-isworldcellpassable-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.IsWorldCellPassable(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Comprueba una transición a una celda del mundo adyacente y devuelve la bandera transitable junto con la altura.

<a name="uo-isworldcellpassable-parámetros"></a>
### Parámetros

- `CurrX` — Coordenada mundial X obligatoria de la celda de origen. Entero 0..65535 dentro del mapa cargado; esta no es una coordenada gump.
- `CurrY` — Coordenada mundial Y obligatoria de la celda de origen. Entero 0..65535 dentro del mapa cargado; esta no es una coordenada gump.
- `CurrZ` — Altura inicial obligatoria −128...127. Esta es la altura del mundo, no el número del piso. La altura no válida se rechaza y no se recorta.
- `DestX` — Coordenada mundial X obligatoria de la celda objetivo. Entero 0..65535 dentro del mapa cargado; esta no es una coordenada gump.
- `DestY` — Coordenada mundial Y obligatoria de la celda objetivo. Entero 0..65535 dentro del mapa cargado; esta no es una coordenada gump.
- `DestZ` — Entrada obligatoria Z de repuesto, normalmente CurrZ. Esto no es una var: la variable no cambia y no establece el mínimo requerido. Lea la altura calculada del resultado [1]. Este puente siempre vuelve a su altura; el argumento es necesario para la compatibilidad con la forma Pascal.
- `WorldNum` — Número de tarjeta obligatorio: UO.WorldNum(). Sólo se comprueba el mapa actual con dimensiones conocidas; El otro mapa no se carga.

<a name="uo-isworldcellpassable-valor-devuelto"></a>
### Valor devuelto

Conjunto de dos int: [0] - transitabilidad, 1 (condición cumplida), 0 (condición no cumplida); [1] - calculado Z. Sólo el primer elemento es lógico. La matriz en sí no se puede comparar con true. La altura 0/negativa es aceptable; para [0]=0 la altura no prueba la accesibilidad. Rechazar argumentos devuelve [0, CurrZ].

<a name="uo-isworldcellpassable-comportamiento"></a>
### Comportamiento

- Sin movimiento, puertas que se abren, puntos de mira o paquetes de red. Se lee la geometría local existente; el servidor puede posteriormente rechazar el paso. Dos solicitudes pueden ver estados diferentes.
- Se acepta la celda adyacente (la diferencia X/Y no es mayor que 1). Un objetivo más lejano, ir más allá del mapa, ausencia de un personaje/tarjeta y IsDestroyed dar un rechazo antes del cálculo. Para una ruta completa, utilice GetPathArray o NewMoveXY.
- El mismo X/Y válido da [1, CurrZ] sin verificación de colisión: no se necesita ningún paso. Esta no es una prueba de la capacidad de escapar de la jaula. La condición del personaje y las reglas actuales de Pathfinder afectan el paso adyacente; sin geometría cargada puede ser rechazado.

<a name="uo-isworldcellpassable-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-isworldcellpassable-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.IsWorldCellPassable(UO.GetX(), UO.GetY(), UO.GetZ(), UO.GetX() + 1, UO.GetY(), UO.GetZ(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-isworldcellpassable-1-comprueba-la-celda-del-este---guión-directo"></a>
#### 1. Comprueba la celda del este - guión directo

**Parámetros y flujo de ejecución:**

- x/y/z es la posición inicial, x+1/y es la celda adyacente, el sexto parámetro z es la Z de repuesto, el último es la tarjeta actual. El resultado [0] se verifica antes de usar el resultado [1].

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isworldcellpassable-2-leer-z-sin-cambiar-el-argumento-de-entrada---función-de-script"></a>
#### 2. Leer Z sin cambiar el argumento de entrada - función de script

**Parámetros y flujo de ejecución:**

- proposedZ permanece 0 después de llamar. targetZ se toma del resultado[1], no del argumento. En caso de fallo, el ejemplo no hace inferencias sobre la altura.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-isworldcellpassable-3-función-completa-iscellopen---clase-de-script"></a>
#### 3. Función completa IsCellOpen - clase de script

**Parámetros y flujo de ejecución:**

- El asistente completo debajo de Principal acepta la fuente X/Y/Z, el destino X/Y y el mapa. Agrega el sexto argumento requerido y devuelve solo int 1/0, no una matriz. Por tanto, el resultado de IsCellOpen se puede comparar con true. El código no mueve el personaje.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-losoptions"></a>
## UO.LOSOptions

[Українська](UO-Topic-world-geometry#uo-losoptions) · [Русский](RU-UO-Topic-world-geometry#uo-losoptions) · [English](EN-UO-Topic-world-geometry#uo-losoptions) · [Deutsch](DE-UO-Topic-world-geometry#uo-losoptions) · [Français](FR-UO-Topic-world-geometry#uo-losoptions) · [Italiano](IT-UO-Topic-world-geometry#uo-losoptions) · [Español](ES-UO-Topic-world-geometry#uo-losoptions) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-losoptions) · [日本語](JA-UO-Topic-world-geometry#uo-losoptions) · [한국어](KO-UO-Topic-world-geometry#uo-losoptions)

<a name="uo-losoptions-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.LOSOptions();
dynamic UO.LOSOptions(object? arg0);
```

Lee o guarda la máscara de parámetro local LOS tiempo de ejecución.

<a name="uo-losoptions-parámetros"></a>
### Parámetros

- `value` - Opcional int; sin argumento solo lectura. En este hilo, el rango y los bits individuales no se verifican. El menor byte (valor & 0xFF) selecciona el algoritmo 1..4; otros valores del menor byte en CheckLosCell usan el algoritmo 3. Los algoritmos 1/2 bloquean Muro e Intransitable, 3 bloquean adicionalmente NoShoot y 4 habilitan NoShoot solo con 0x200 y permiten obstáculos de ventana solo con 0x400. El bit 0x100 comprueba además ambas celdas laterales de cada paso del haz diagonal para detectar cualquier algoritmo seleccionado. value=0 desactiva las comprobaciones adicionales CheckLosCell/diagonal, pero BadLocations y CheckWorldStep permanecen. Por ejemplo, 4+0x100+0x200+0x400 selecciona personalizado con tres indicadores; setter conserva el algoritmo int original, no normalizado.

<a name="uo-losoptions-valor-devuelto"></a>
### Valor devuelto

int - estado.LosOptions después de una posible escritura. Este es un código/máscara de parámetro, no un bool ni el resultado de una verificación de visibilidad.

<a name="uo-losoptions-comportamiento"></a>
### Comportamiento

- ExecuteClientApiCompatibility asigna estado. LosOptions se le da un argumento y devuelve el mismo campo. La llamada no ejecuta CheckLOS y no verifica las paredes.
- La configuración pertenece al tiempo de ejecución. No garantiza la visibilidad del servidor y no es una forma de sortear obstáculos.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.
- Menor byte (valor & 0xFF) selecciona el algoritmo 1..4; otros valores del menor byte en CheckLosCell usan el algoritmo 3. Los algoritmos 1/2 bloquean Muro e Intransitable, 3 además NoShoot y 4 habilita NoShoot solo con 0x200 y permite obstáculos de ventana solo con 0x400. El bit 0x100 además verifica ambas celdas laterales de cada paso de haz diagonal para cualquier algoritmo seleccionado. value=0 desactiva las comprobaciones adicionales CheckLosCell/diagonal, pero BadLocations y CheckWorldStep permanecen. Por ejemplo, 4+0x100+0x200+0x400 selecciona personalizado con tres indicadores; setter conserva el algoritmo int original, no normalizado.
- Un haz de longitud distinta de cero lee solo el _world.Map/World.Map actualmente cargado: a través de CheckWorldStep necesitas WorldNum == _world.MapIndex y un Player.Pathfinder en vivo. Otra faceta no se carga ni se solicita; no hay mapa/personaje/buscatrazos o el paso no está disponible - 0. Excluir X/Y idéntico omite todo el ciclo de celdas: con X/Y en 0..65535, WorldNum en 0..255 y abs(Zfrom-Zto)<=20 devuelve 1 incluso sin una tarjeta cargada o con un número de tarjeta diferente. Esta no es una prueba de geometría o accesibilidad. El resultado es una solución de servidor local, no LOS.
- CheckLosCell omite el Land/Static/Multi/Item cargado de una celda. Bloques de tierra intransitables con abs(rayZ-land.Z)<=20. Los indicadores Estático/Multi/Elemento solo son válidos en el rango mosaico.Z-2 .. mosaico.Z+max(1,Height)+2; La ventana personalizada permitida se omite hasta que se marca Muro/Intransitable/NoShoot. El haz X/Y utiliza Bresenham, pasos máximos de 4096; Z se toma de las superficies CheckWorldStep, no se interpola a Zto, la tolerancia de altura final es 20.

<a name="uo-losoptions-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-losoptions-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.LOSOptions();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-losoptions-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee o guarda la máscara de parámetro local LOS tiempo de ejecución.

```csharp
UO.Print(UO.LOSOptions());
```

<a name="uo-losoptions-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- ExecuteClientApiCompatibility asigna estado. LosOptions se le da un argumento y devuelve el mismo campo. La llamada no ejecuta CheckLOS y no verifica las paredes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.LOSOptions();
    UO.Print(UO.LOSOptions(0));
    UO.LOSOptions(before);
    return null;
}
```

<a name="uo-losoptions-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- La configuración pertenece al tiempo de ejecución. No garantiza la visibilidad del servidor y no es una forma de sortear obstáculos.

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
        var original = UO.LOSOptions();
        UO.LOSOptions(original);
        UO.Print(Convert.ToString(UO.LOSOptions() == original));
        return null;
    }
}
```

---

<a name="uo-privategettile"></a>
## UO.PrivateGetTile

[Українська](UO-Topic-world-geometry#uo-privategettile) · [Русский](RU-UO-Topic-world-geometry#uo-privategettile) · [English](EN-UO-Topic-world-geometry#uo-privategettile) · [Deutsch](DE-UO-Topic-world-geometry#uo-privategettile) · [Français](FR-UO-Topic-world-geometry#uo-privategettile) · [Italiano](IT-UO-Topic-world-geometry#uo-privategettile) · [Español](ES-UO-Topic-world-geometry#uo-privategettile) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-privategettile) · [日本語](JA-UO-Topic-world-geometry#uo-privategettile) · [한국어](KO-UO-Topic-world-geometry#uo-privategettile)

<a name="uo-privategettile-firmas-de-c"></a>
### Firmas de C#

```csharp
string UO.PrivateGetTile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Busca el primer graphic en el rango dado en la celda local.

<a name="uo-privategettile-parámetros"></a>
### Parámetros

- `x` — coordenadas mundiales int del mapa actual.
- `y` — coordenadas mundiales int del mapa actual.
- `unknown`: el parámetro heredado int se conserva en la sintaxis, pero el puente no lo utiliza.
- `minTile` - int límites inclusivos graphic. El orden no cambia automáticamente; minTile>maxTile no coincide.
- `maxTile` - int límites inclusivos graphic. El orden no cambia automáticamente; minTile>maxTile no coincide.

<a name="uo-privategettile-valor-devuelto"></a>
### Valor devuelto

string "0xXXXX" del primer graphic coincidente; "0x0000": no hay coincidencias o el mapa no está cargado. El graphic=0 real también tiene esta representación.

<a name="uo-privategettile-comportamiento"></a>
### Comportamiento

- PrivateGetTile atraviesa la cadena TNext de todos los objetos de celda en el orden del mapa y compara graphic>=minTile && graphic<=maxTile. Solo Estático no filtra y no tiene en cuenta hue/altura.
- Sin solicitud de Pathfinder/servidor. Para una geometría estructurada precisa, utilice GetWorldCell/ReadStaticsXY. El guardia de una carta faltante devuelve el centinela anterior que no coincidió.

<a name="uo-privategettile-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-privategettile-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
var result = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
UO.Print("PrivateGetTile: " + Convert.ToString(result));
```

<a name="uo-privategettile-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Busca el primer graphic en el rango dado en la celda local.

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

<a name="uo-privategettile-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- PrivateGetTile atraviesa la cadena TNext de todos los objetos de celda en el orden del mapa y compara graphic>=minTile && graphic<=maxTile. Solo Estático no filtra y no tiene en cuenta hue/altura.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

<a name="uo-privategettile-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Sin solicitud de Pathfinder/servidor. Para una geometría estructurada precisa, utilice GetWorldCell/ReadStaticsXY. El guardia de una carta faltante devuelve el centinela anterior que no coincidió.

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
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

---

<a name="uo-readstaticsxy"></a>
## UO.ReadStaticsXY

[Українська](UO-Topic-world-geometry#uo-readstaticsxy) · [Русский](RU-UO-Topic-world-geometry#uo-readstaticsxy) · [English](EN-UO-Topic-world-geometry#uo-readstaticsxy) · [Deutsch](DE-UO-Topic-world-geometry#uo-readstaticsxy) · [Français](FR-UO-Topic-world-geometry#uo-readstaticsxy) · [Italiano](IT-UO-Topic-world-geometry#uo-readstaticsxy) · [Español](ES-UO-Topic-world-geometry#uo-readstaticsxy) · [繁體中文](ZH-TW-UO-Topic-world-geometry#uo-readstaticsxy) · [日本語](JA-UO-Topic-world-geometry#uo-readstaticsxy) · [한국어](KO-UO-Topic-world-geometry#uo-readstaticsxy)

<a name="uo-readstaticsxy-firmas-de-c"></a>
### Firmas de C#

```csharp
dynamic UO.ReadStaticsXY(object? arg0, object? arg1, object? arg2);
```

Lee registros estáticos planos de la tarjeta actual en la celda.

<a name="uo-readstaticsxy-parámetros"></a>
### Parámetros

- `X` — coordenadas mundiales int de la celda.
- `Y` — coordenadas mundiales int de la celda.
- `WorldNum` — número int de la tarjeta actual. Otro mapa no se carga y muestra una matriz vacía.

<a name="uo-readstaticsxy-valor-devuelto"></a>
### Valor devuelto

Matriz int, triples [graphic, Z, hue, graphic, Z, hue, ...]. Sin mapa/no coincide WorldNum es una matriz vacía.

<a name="uo-readstaticsxy-comportamiento"></a>
### Comportamiento

- Puente.GetStaticTiles incluye Estático, Multi y Elemento de la cadena TNext de la celda; La tierra está excluida. Este no es un registro Pascal ni una matriz de registros anidados de tres elementos.
- Número de registros = ArrayLength(resultado)/3. Sólo se leen los datos descargados; no hay solicitudes de geometría desconocida al servidor.

<a name="uo-readstaticsxy-scripts-independientes-de-c"></a>
### Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

<a name="uo-readstaticsxy-ejemplo-sencillo"></a>
#### Ejemplo sencillo

Ejecuta este código en un archivo `.csx` independiente. Los argumentos aparecen en la llamada; sustituye los nombres, seriales y direcciones de ejemplo por los tuyos.

El resultado de una sola llamada se muestra en el diario. Un número no se convierte en `bool`; para un array se muestra su cantidad de elementos.

```csharp
object? result = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-readstaticsxy-1-llamada-directa---guión-directo"></a>
#### 1. Llamada directa - guión directo

**Parámetros y flujo de ejecución:**

- Lee registros estáticos planos de la tarjeta actual en la celda.

```csharp
var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print(UO.GetArrayLength(records) / 3);
```

<a name="uo-readstaticsxy-2-opción-explícita-función-de-script"></a>
#### 2. Opción explícita: función de script

**Parámetros y flujo de ejecución:**

- Puente.GetStaticTiles incluye Estático, Multi y Elemento de la cadena TNext de la celda; La tierra está excluida. Este no es un registro Pascal ni una matriz de registros anidados de tres elementos.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), UO.WorldNum());
    if (Truth(UO.GetArrayLength(records) >= 3))
    {
        UO.Print(records[0]);
        UO.Print(records[1]);
        UO.Print(records[2]);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-readstaticsxy-3-función-auxiliar-completa-clase-de-script"></a>
#### 3. Función auxiliar completa: clase de script

**Parámetros y flujo de ejecución:**

- Número de registros = ArrayLength(resultado)/3. Sólo se leen los datos descargados; no hay solicitudes de geometría desconocida al servidor.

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
        var map = UO.WorldNum();
        var records = UO.ReadStaticsXY(UO.GetX(), UO.GetY(), map);
        var i = 0;
        while (Truth(i + 2 < UO.GetArrayLength(records)))
        {
            UO.Print(Convert.ToString(records[i]) + " " + Convert.ToString(records[i + 1]) + " " + Convert.ToString(records[i + 2]));
            i = i + 3;
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
