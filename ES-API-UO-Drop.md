[Українська](API-UO-Drop) · [Русский](RU-API-UO-Drop) · [English](EN-API-UO-Drop) · [Deutsch](DE-API-UO-Drop) · [Français](FR-API-UO-Drop) · [Italiano](IT-API-UO-Drop) · [Español](ES-API-UO-Drop) · [繁體中文](ZH-TW-API-UO-Drop) · [日本語](JA-API-UO-Drop) · [한국어](KO-API-UO-Drop)

# UO.Drop

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.Drop(object? arg0);
int UO.Drop(object? arg0, object? arg1);
int UO.Drop(object? arg0, object? arg1, object? arg2);
dynamic UO.Drop(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Realiza una transferencia completa del elemento especificado, por defecto al suelo debajo del personaje.

## Parámetros

- `object` — Serie de un elemento/carácter específico: número, cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nombre guardado AddObject. Esto no es type. El objeto debe estar cargado; marque Exists antes de actuar.
- `ObjID` — Serie de un elemento/carácter específico: número, cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nombre guardado AddObject. Esto no es type. El objeto debe estar cargado; marque Exists antes de actuar.
- `count`: número de unidades dentro de una pila. 0 o un valor negativo significa toda la pila; lo positivo está limitado por la cantidad disponible. NO es la cantidad de pilas lo que limita MassMove. En forma abreviada sin contar es 0.
- `Count`: número de unidades dentro de una pila. 0 o un valor negativo significa toda la pila; lo positivo está limitado por la cantidad disponible. NO es la cantidad de pilas lo que limita MassMove. En forma abreviada sin contar es 0.
- `destination` - Sólo en el formulario con tres argumentos: Serie del contenedor o nombre del conjunto AddObject; backpack/self/my elige una mochila, receiving/catchbag - SetCatchBag, y sin ella una mochila. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus son válidos cuando se resuelven en el contenedor correcto. ground o 0 selecciona explícitamente tierra; -1—el mismo selector de mochila. Un nombre desconocido o no especificado provoca un error antes de capturar el elemento. Sin un argumento de destino, se utiliza la mochila.
- `X` - Sólo en forma de cinco argumentos: destino del mundo X en la Tierra.
- `Y` — Mundo Y para forma de cinco argumentos.
- `Z` — Altura mundial para la forma de cinco argumentos.

## Valor devuelto

int 1—solicitud de transferencia completa aceptada por el cliente; 0 - falló. El formulario compatible con cinco argumentos tiene metadatos de object?, pero en realidad también devuelve int 1/0. Esto no es un reinicio del DragItem tomado anteriormente: use DropItem para ello.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

## Comportamiento

- Se registran formularios con argumentos 1, 2, 3 y 5. No existe ningún formulario con cuatro argumentos.
- Drop(elemento) mueve toda la pila al suelo debajo de ella; Drop(elemento,recuento) especifica unidades; Drop(artículo,recuento,destino) permite contenedor.
- Drop(item,count,X,Y,Z) siempre significa tierra. Para un contenedor con coordenadas gump, utilice MoveItem.
- Se aplican restricciones de elevación, DropCheckCoord y verificación del servidor. El equipo no espera una confirmación de entrega por separado.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Toda la pila está bajo tus pies: un guión directo

**Parámetros y flujo de ejecución:**

- object=botín a través de AddObject, count=0 de forma predeterminada.
- Destino: el punto actual del personaje en el terreno.

```csharp
var ok = UO.Drop("loot");
```

### 2. Cinco unidades en una mochila - función script

**Parámetros y flujo de ejecución:**

- count=5 unidades de una pila; destino=backpack.
- El tercer argumento aquí es un contenedor, no X.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var ok = UO.Drop("loot", 5, "backpack");
    return null;
}
```

### 3. Punto explícito sobre el terreno: clase de escenario

**Parámetros y flujo de ejecución:**

- Reemplace ObjID con su serial; Count=0 pila completa; X/Y/Z=1445/1690/0.
- Para este formulario, el tercer valor es X. El Drag preliminar no es necesario.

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
        var ok = UO.Drop(0x40001234, 0, 1445, 1690, 0);
        return null;
    }
}
```
