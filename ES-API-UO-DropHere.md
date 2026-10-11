[Українська](API-UO-DropHere) · [Русский](RU-API-UO-DropHere) · [English](EN-API-UO-DropHere) · [Deutsch](DE-API-UO-DropHere) · [Français](FR-API-UO-DropHere) · [Italiano](IT-API-UO-DropHere) · [Español](ES-API-UO-DropHere) · [繁體中文](ZH-TW-API-UO-DropHere) · [日本語](JA-API-UO-DropHere) · [한국어](KO-API-UO-DropHere)

# UO.DropHere

[Inicio](ES-Home) · [C#](ES-CSharp-Language-Manual) · [IDE](ES-CSharp-IDE) · [UO API](ES-UO-API-by-Topic) · [A–Z](ES-Runtime-API-Alphabetical-Index) · [Ejemplos](ES-Examples-and-Recipes) · [Idiomas](ES-Languages)

## Firmas de C#

```csharp
int UO.DropHere(object? arg0);
```

Transfiere todo el elemento/pila especificado al suelo en el punto actual del personaje.

## Parámetros

- `object` — Serie de un elemento/carácter específico: número, cadena hexadecimal/decimal, self/backpack/lasttarget/lastobject/lastcontainer/lastcorpse/finditem/laststatus o nombre guardado AddObject. Esto no es type. El objeto debe estar cargado; marque Exists antes de actuar.

## Valor devuelto

int 1 — la solicitud de transferencia fue aceptada por el cliente; 0 - no completado. Esto no es serial ni la confirmación del servidor.

El resultado del comando es una bandera numérica: 1 significa una condición cumplida, 0 significa una condición no cumplida. Después de var resultado = comando(...) verifique si (resultado! = 0) o si (resultado == 0). Guarde el resultado de una llamada: una llamada repetida puede realizar la acción nuevamente o leer el estado que ya cambió.

## Comportamiento

- Se ha registrado un formulario con exactamente un argumento. Para parte de la pila, use Drop(item,count) o MoveItem.
- X/Y/Z se toman del personaje durante la llamada. No se requiere DragItem previo.

## Scripts independientes de C#

Cada ejemplo se puede guardar como un archivo independiente `.csx` y ejecutar en IDE. Las funciones de objeto `UO` y de espera proporcionan el anfitrión de la sesión de juego actual. Reemplace los nombres, coordenadas y direcciones de la demostración serial por los suyos propios.

### 1. Lanzar un elemento conocido: guión directo

**Parámetros y flujo de ejecución:**

- object - serial, reemplazar con real.
- Toda la pila se transfiere al personaje.

```csharp
var ok = UO.DropHere(0x40001234);
```

### 2. Usar nombre guardado: función de secuencia de comandos

**Parámetros y flujo de ejecución:**

- El botín se especifica mediante AddObject.
- Exists verifica la disponibilidad en lugar del permiso del servidor para migrar.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("loot")))
    {
        var ok = UO.DropHere("loot");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Manejar fallas del cliente: clase de secuencia de comandos

**Parámetros y flujo de ejecución:**

- ok — int 1/0.
- Para confirmar el resultado del servidor, verifique la posición y el contenedor del artículo por separado.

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
        var ok = UO.DropHere("loot");
        if (Truth(ok == 0))
        {
            UO.Print("Drop request was not accepted");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
