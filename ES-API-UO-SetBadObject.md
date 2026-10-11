[Українська](API-UO-SetBadObject) · [Русский](RU-API-UO-SetBadObject) · [English](EN-API-UO-SetBadObject) · [Deutsch](DE-API-UO-SetBadObject) · [Français](FR-API-UO-SetBadObject) · [Italiano](IT-API-UO-SetBadObject) · [Español](ES-API-UO-SetBadObject) · [繁體中文](ZH-TW-API-UO-SetBadObject) · [日本語](JA-API-UO-SetBadObject) · [한국어](KO-API-UO-SetBadObject)

# UO.SetBadObject

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.SetBadObject(object? arg0, object? arg1, object? arg2);
```

Excluye de las siguientes rutas y consulta las rutas de las celdas alrededor de los objetos del mundo cargados seleccionados por graphic y hue.

## Parámetros

- `ObjType` - Gráfico/type del artículo, 0...65535. 0xFFFF o -1 permite cualquier tipo. Este no es un caso específico de serial.
- `Color` — Tono del elemento, 0...65535. 0xFFFF o -1 permite cualquier color; 0 significa exactamente hue 0.
- `Radius` — Radio en celdas, 0...255 inclusive. 0 excluye una celda de elemento. R excluye el cuadrado max(abs(dx),abs(dy)) <= R a su alrededor, incluidas las celdas diagonales.

## Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no es true/false ni el número de pasos.

## Comportamiento

- Se requieren parámetros. Un rango inadecuado provoca un error de secuencia de comandos en lugar de un truncamiento silencioso del número.
- Las reglas se acumulan en el tiempo de ejecución actual. Las reglas de coincidencia se combinan: el radio más grande se aplica a un elemento. ClearBadObjectList elimina todas estas reglas.
- Se tienen en cuenta los elementos dinámicos cargados con Container=0, incluidas las puertas accesibles al cliente. Este filtro no selecciona los elementos dentro de contenedores, NPC y la estática del mapa. Para caracteres use avoidMobiles, para celdas individuales use SetBadLocation.
- Cuando inicia MoveXY/NewMoveXY/MoveXYZ/PMove o GetPathArray/GetPathArray3D, se crea una instantánea de las reglas y posiciones de los elementos. Otros cambios en el mundo y la lista no cambian esta instantánea; un nuevo lanzamiento recibe nuevos datos.
- El filtro no envía nada al servidor, no fuerza al contenedor cerrado a cargar contenido y no cambia el movimiento manual. Las reglas X/Y no tienen un límite Z separado.
- En un host de cliente normal, estos datos de estado se toman del administrador GetPersistentState y son comunes a los scripts/chat/macros del mismo mundo/perfil, y no pertenecen a un solo script. Otro proceso o un InjectionRuntimeState aparentemente separado tiene un estado diferente. Cargar/borrar un perfil puede reemplazarlo; guardados serial todavía se comparan con el mundo cargado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Omitir objetos de cierto tipo: script directo

**Parámetros y flujo de ejecución:**

- ObjType=0x398C - ejemplo graphic: reemplace con el tipo de obstáculo en su servidor. Color=0xFFFF selecciona cualquier color; Radius=1 elimina un cuadrado 3×3 alrededor de cada elemento coincidente.
- NewMoveXY va cinco celdas hacia el este, con X/Y exacto, a pie, sin devolución de llamada y con tiempo de espera=5000 ms. ok=1 significa lograr el objetivo; 0 no confirma la derivación.

```csharp
UO.SetBadObject(0x398C, 0xFFFF, 1);
var ok = UO.NewMoveXY(UO.GetX() + 5, UO.GetY(), true, 0, false, 0, 5000);
UO.Print(Convert.ToString(ok));
```

### 2. Verificar ruta con color exacto sin movimiento - función de script

**Parámetros y flujo de ejecución:**

- Color=0x0044 selecciona solo ese hue, y Radius=0 excluye solo la celda ocupada por el elemento. ClearBadObjectList elimina las reglas de tipo y color anteriores.
- GetPathArray devuelve las entradas [x,y,z], incluido el origen. Una matriz vacía significa que no existe una ruta completa dadas las restricciones actuales. El personaje permanece en su lugar.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadObjectList();
    UO.SetBadObject(0x398C, 0x0044, 0);
    var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
    UO.Print("Path records: " + Convert.ToString(ArrayLength(path)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Excluir temporalmente celdas de cualquier objeto del mundo - clase de script

**Parámetros y flujo de ejecución:**

- ObjType=-1 y Color=-1 son comodines. Radius=0 excluye las celdas de todos los elementos del mundo cargados, pero no NPC ni el contenido de las bolsas.
- La limpieza se aplica a solicitudes futuras. La ruta ya recibida se guarda; Este es un conjunto de coordenadas, no la ruta activa.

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
        UO.SetBadObject(-1, -1, 0);
        var path = UO.GetPathArray(UO.GetX() + 2, UO.GetY(), true, 0);
        UO.ClearBadObjectList();
        UO.Print(Convert.ToString(ArrayLength(path)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
