[Українська](API-UO-WaitTargetObject) · [Русский](RU-API-UO-WaitTargetObject) · [English](EN-API-UO-WaitTargetObject) · [Deutsch](DE-API-UO-WaitTargetObject) · [Français](FR-API-UO-WaitTargetObject) · [Italiano](IT-API-UO-WaitTargetObject) · [Español](ES-API-UO-WaitTargetObject) · [繁體中文](ZH-TW-API-UO-WaitTargetObject) · [日本語](JA-API-UO-WaitTargetObject) · [한국어](KO-API-UO-WaitTargetObject)

# UO.WaitTargetObject

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
void UO.WaitTargetObject(object? arg0);
void UO.WaitTargetObject(object? arg0, object? arg1);
```

Prepara una o dos respuestas serial consecutivas a las vistas del servidor.

## Parámetros

- `id` — Serie/ID de un elemento o carácter, número o cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject o nombre guardado AddObject. Esto no es type. Antes de actuar sobre un objeto con nombre, marque Exists; un alias no resuelto da serial 0. Un solo argumento especifica un objetivo. Las formas numérica y de cadena se actualizan TicksTarget de la misma manera.
- `ObjID` — Serie/ID de un elemento o carácter, número o cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject o nombre guardado AddObject. Esto no es type. Antes de actuar sobre un objeto con nombre, marque Exists; un alias no resuelto da serial 0. Un solo argumento especifica un objetivo. Las formas numérica y de cadena se actualizan TicksTarget de la misma manera.
- `id1` — Serie/ID de un elemento o carácter, número o cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject o nombre guardado AddObject. Esto no es type. Antes de actuar sobre un objeto con nombre, marque Exists; un alias no resuelto da serial 0. El primer objetivo del formulario es con dos líneas.
- `id2` — Serie/ID de un elemento o carácter, número o cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject o nombre guardado AddObject. Esto no es type. Antes de actuar sobre un objeto con nombre, marque Exists; un alias no resuelto da serial 0. El segundo propósito del formulario es de dos líneas; se aplica al siguiente alcance individual.

## Valor devuelto

void: sin valor de retorno. Llame en una línea separada; no lo utilice como true/false, serial o type. ¿Metadatos object? para formularios compatibles no cambia el resultado real void.

## Comportamiento

- El equipo sólo prepara una respuesta: no utiliza el objeto, habilidad o hechizo en sí. El siguiente destino del servidor recibe el destino preparado al procesar la trama del cliente.
- Las llamadas consecutivas forman una cola de clientes común. Los objetos y los objetivos de coordenadas se procesan uno a la vez; Las ventanas de selección local ClientRequest*/Info/container no lo consumen.
- CancelWaitTarget borra la cola. TerminateAll lo limpia por completo; detener un procedimiento que aún se está ejecutando también invalida sus propias respuestas pendientes. Completar un procedimiento corto normalmente no cancela el objetivo preparado.
- Enviar una respuesta no garantiza la acción en el servidor: verifica el alcance, la accesibilidad del objeto, la visibilidad y las reglas de acción. Para controlar, use el resultado del juego e inicie sesión.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Preseleccione usted mismo para una habilidad: guión directo

**Parámetros y flujo de ejecución:**

- id="self" - serial de tu personaje. CancelWaitTarget elimina respuestas preparadas previamente.
- UseSkill solicita una habilidad; la vista de su servidor recibe un objetivo preparado.

```csharp
UO.CancelWaitTarget();
UO.WaitTargetObject("self");
UO.UseSkill("Anatomy");
```

### 2. Seleccionar objeto conocido por serial numérico - función de script

**Parámetros y flujo de ejecución:**

- objectId - ejemplo serial: reemplaza por el tuyo. Esto no es graphic/type.
- Aquí el objetivo acaba de ser preparado. El siguiente paso del script debería llamar a una acción que realmente espera el objetivo.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var objectId = 0x40001234;
    if (Truth(UO.Exists(objectId)))
    {
        UO.WaitTargetObject(objectId);
        UO.Print("Object target prepared");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Dos miras: el primer objeto y el segundo objeto: la clase de script

**Parámetros y flujo de ejecución:**

- El origen y el destino son nombres predefinidos AddObject. GetSerial devuelve filas que coinciden con el formulario id1/id2.
- La primera vista del servidor usa la primera, la segunda, la segunda. Sólo apto para acción con dos miras secuenciales; Elimina un segundo objetivo innecesario antes de realizar otra acción.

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
        var first = UO.GetSerial("source");
        var second = UO.GetSerial("destination");
        if (Truth(UO.Exists(first)) && Truth(UO.Exists(second)))
        {
            UO.CancelWaitTarget();
            UO.WaitTargetObject(first, second);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
